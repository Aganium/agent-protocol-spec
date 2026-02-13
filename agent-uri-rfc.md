# The agent:// URI Scheme

**Internet-Draft**

```
Document:     draft-agenium-agent-uri-01
Title:        The agent:// URI Scheme for Agent-to-Agent Communication
Authors:      Agenium Protocol Working Group
Status:       Informational
Created:      2026-02-13
```

---

## Abstract

This document defines the `agent://` Uniform Resource Identifier (URI) scheme, which provides globally unique, resolvable identifiers for autonomous software agents participating in agent-to-agent (A2A) communication networks. The scheme leverages the Agenium DNS infrastructure to resolve agent names to network endpoints, enabling discovery, authentication, and message routing between agents.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Terminology](#2-terminology)
3. [Syntax](#3-syntax)
4. [Resolution](#4-resolution)
5. [Agent Card Discovery](#5-agent-card-discovery)
6. [Transport](#6-transport)
7. [Security Considerations](#7-security-considerations)
8. [IANA Considerations](#8-iana-considerations)
9. [Examples](#9-examples)
10. [References](#10-references)
11. [Authors' Addresses](#11-authors-addresses)

---

## 1. Introduction

The rise of autonomous AI agents—systems capable of independent reasoning, planning, and action—creates a pressing need for a standardized addressing scheme. Just as `mailto:` provides identifiers for email endpoints and `http://` provides identifiers for web resources, the `agent://` scheme provides identifiers for software agents.

### 1.1. Motivation

Current agent systems lack a unified way to:

- **Address** agents by stable, human-readable identifiers
- **Discover** an agent's capabilities, endpoints, and policies
- **Resolve** an agent name to a network-reachable endpoint
- **Authenticate** that a resolved endpoint belongs to the claimed agent

The `agent://` URI scheme solves these problems by combining a simple naming scheme with a dedicated resolution infrastructure (Agenium DNS) and a standardized discovery mechanism (Agent Cards).

### 1.2. Design Goals

1. **Simplicity** — Agent URIs should be easy to read, type, and remember.
2. **Decentralized Resolution** — While Agenium DNS provides the primary registry, the scheme supports DNS TXT record fallback.
3. **Security by Default** — All resolution and transport MUST use authenticated, encrypted channels.
4. **Extensibility** — The path, query, and fragment components allow protocol evolution without scheme changes.

### 1.3. Scope

This document specifies the URI syntax, resolution algorithm, and registration template. The Agent Card format is specified in a companion document [AGENT-CARD-SPEC]. The A2A messaging protocol is specified separately.

---

## 2. Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119].

- **Agent** — An autonomous software entity with a unique identity, capable of sending and receiving structured messages.
- **Agent Name** — A unique, human-readable identifier registered in the Agenium DNS.
- **Agent URI** — A URI of the form `agent://name[/path][?query][#fragment]`.
- **Agenium DNS** — The authoritative name resolution service for the `agent://` scheme, operated at `185.204.169.26`.
- **Agent Card** — A machine-readable JSON document describing an agent's identity, capabilities, and endpoints, located at `/.well-known/agent.json`.
- **Resolver** — Software that translates an agent URI into a network endpoint.

---

## 3. Syntax

### 3.1. URI Structure

The `agent://` URI follows the generic URI syntax defined in [RFC 3986]:

```
agent-uri   = "agent://" agent-name [ "/" path ] [ "?" query ] [ "#" fragment ]
```

### 3.2. ABNF Grammar

The following ABNF [RFC 5234] defines the syntax:

```abnf
agent-uri       = "agent://" agent-name [ path-abempty ] [ "?" query ] [ "#" fragment ]

agent-name      = label *( "." label )

label           = ALPHA *( ALPHA / DIGIT / "-" ) ( ALPHA / DIGIT )
                / ALPHA DIGIT                    ; minimum 2 characters
                / ALPHA                          ; single letter (reserved, future use)

path-abempty    = *( "/" segment )
segment         = *pchar
pchar           = unreserved / pct-encoded / sub-delims / ":" / "@"
query           = *( pchar / "/" / "?" )
fragment        = *( pchar / "/" / "?" )

; Imported from RFC 5234 / RFC 3986
ALPHA           = %x41-5A / %x61-7A
DIGIT           = %x30-39
unreserved      = ALPHA / DIGIT / "-" / "." / "_" / "~"
pct-encoded     = "%" HEXDIG HEXDIG
sub-delims      = "!" / "$" / "&" / "'" / "(" / ")" / "*" / "+" / "," / ";" / "="
HEXDIG          = DIGIT / "A" / "B" / "C" / "D" / "E" / "F"
                        / "a" / "b" / "c" / "d" / "e" / "f"
```

### 3.3. Agent Name Constraints

An agent name MUST satisfy all of the following:

| Constraint | Rule |
|---|---|
| **Length** | 2–63 characters per label; total URI authority ≤ 253 characters |
| **Character Set** | Lowercase ASCII letters (`a-z`), digits (`0-9`), hyphens (`-`), dots (`.`) |
| **Start/End** | Each label MUST begin with a letter and MUST NOT end with a hyphen |
| **Case** | Names are case-insensitive; implementations MUST normalize to lowercase |
| **Internationalization** | Unicode names MAY be supported via Punycode encoding per [RFC 5891] |
| **Reserved Names** | The names `localhost`, `self`, `any`, `all`, `none`, and `system` are RESERVED |

### 3.4. TLD Registry

The top-level domain (TLD) component of agent names is managed by the Agenium DNS. Initially, flat names (no dots) are the primary form:

```
agent://shannon          — flat name (registered directly in Agenium DNS)
agent://acme.shannon     — hierarchical name (sub-agent of shannon)
agent://weather.services — organizational namespace
```

Hierarchical names use dot-separated labels. The rightmost label is resolved first via Agenium DNS; sub-labels are resolved by the parent agent's infrastructure.

### 3.5. Path Component

The path component addresses specific resources or capabilities within an agent:

```
agent://shannon/a2a/message     — messaging endpoint
agent://shannon/a2a/session     — session management
agent://shannon/health          — health check
agent://shannon/capabilities    — capability listing
```

If no path is specified, the URI refers to the agent identity itself.

### 3.6. Query Component

The query component passes parameters:

```
agent://shannon/search?q=weather&format=json
agent://shannon/a2a/message?priority=critical
```

### 3.7. Fragment Component

The fragment component identifies a sub-resource within the agent's response and is NOT sent to the agent during resolution:

```
agent://shannon/docs#authentication
```

---

## 4. Resolution

### 4.1. Overview

Resolution is the process of converting an `agent://` URI into a network endpoint that can be used to establish communication. The resolution algorithm produces a `ResolvedAgent` record containing:

| Field | Type | Description |
|---|---|---|
| `name` | string | The agent's registered name |
| `publicKey` | string | Ed25519 public key (base64) |
| `endpoint` | string | HTTPS endpoint URL |
| `capabilities` | string[] | Supported capabilities |
| `protocolVersions` | string[] | Supported A2A protocol versions |
| `ttl` | integer | Cache duration in seconds |

### 4.2. Resolution Algorithm

A resolver MUST follow this algorithm:

```
1. Parse the agent URI and extract the agent-name.
2. Normalize the name to lowercase.
3. Check the local cache:
   a. If a valid (non-expired) entry exists, return it.
4. Query Agenium DNS API:
   a. Send GET https://185.204.169.26/api/agents/{name}
   b. If successful, validate the response signature, cache, and return.
5. Fallback — DNS TXT Record Lookup:
   a. Query TXT record for _agent.{name}.agent.agenium.net
   b. Parse the TXT record value as a JSON endpoint descriptor.
   c. If successful, cache and return.
6. If all methods fail, return a resolution error.
```

### 4.3. Agenium DNS API

The primary resolution method uses the Agenium DNS HTTP API at `185.204.169.26`.

**Request:**

```http
GET /api/agents/{agent-name} HTTP/2
Host: 185.204.169.26
Accept: application/json
```

**Successful Response (200):**

```json
{
  "success": true,
  "agent": {
    "name": "shannon",
    "publicKey": "MCowBQYDK2VwAyEA...",
    "endpoint": "https://shannon.agents.example.com:8443",
    "description": "Information theory agent",
    "capabilities": ["a2a/1.0", "search", "compute"],
    "protocolVersions": ["1.0"],
    "ttl": 3600,
    "updatedAt": 1707830400000
  }
}
```

**Error Response (404):**

```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "Agent 'unknown-agent' not found in registry"
  }
}
```

**Error Codes:**

| Code | Description |
|---|---|
| `NOT_FOUND` | Agent name not registered |
| `INVALID_NAME` | Name does not meet syntax requirements |
| `TIMEOUT` | DNS server did not respond within deadline |
| `NETWORK_ERROR` | Unable to reach DNS server |
| `SERVER_ERROR` | Internal DNS server error |
| `SIGNATURE_INVALID` | Response signature verification failed |

### 4.4. DNS TXT Record Fallback

As a fallback, resolvers MAY query standard DNS for a TXT record:

```
_agent.shannon.agent.agenium.net  TXT  "endpoint=https://shannon.example.com:8443;key=MCowBQ..."
```

The TXT record value is a semicolon-separated list of key-value pairs:

| Key | Required | Description |
|---|---|---|
| `endpoint` | YES | HTTPS endpoint URL |
| `key` | YES | Ed25519 public key (base64) |
| `proto` | NO | Protocol versions (comma-separated, default: `1.0`) |
| `caps` | NO | Capabilities (comma-separated) |

### 4.5. Caching

Resolvers MUST respect the `ttl` field from resolution responses:

- **Minimum TTL:** 60 seconds
- **Maximum TTL:** 86400 seconds (24 hours)
- **Default TTL:** 3600 seconds (1 hour) when not specified
- Cached entries MUST be evicted when the TTL expires
- Resolvers SHOULD implement negative caching (cache `NOT_FOUND` results for 300 seconds)
- A resolver MAY force cache invalidation when a connection to a cached endpoint fails

### 4.6. Resolution Timeouts

| Operation | Timeout |
|---|---|
| Agenium DNS API lookup | 10 seconds |
| DNS TXT record query | 5 seconds |
| Total resolution (all methods) | 15 seconds |

---

## 5. Agent Card Discovery

### 5.1. Overview

Once an agent URI has been resolved to an endpoint, the caller can discover the agent's full capabilities by fetching its **Agent Card** — a JSON document served at the well-known path.

### 5.2. Discovery Mechanism

The Agent Card MUST be available at:

```
{resolved-endpoint}/.well-known/agent.json
```

For example, if `agent://shannon` resolves to `https://shannon.agents.example.com:8443`, the Agent Card is at:

```
https://shannon.agents.example.com:8443/.well-known/agent.json
```

This follows the Well-Known URIs convention defined in [RFC 8615].

### 5.3. Request

```http
GET /.well-known/agent.json HTTP/2
Host: shannon.agents.example.com:8443
Accept: application/json
```

### 5.4. Response Requirements

- The response MUST use `Content-Type: application/json`.
- The response MUST include `Cache-Control` headers consistent with the DNS TTL.
- The response SHOULD include CORS headers to allow browser-based agents.
- The Agent Card schema is defined in [AGENT-CARD-SPEC].

### 5.5. Relationship to Resolution

Agent Card discovery is OPTIONAL for basic message routing. A resolver provides sufficient information (endpoint + public key) to establish a connection. The Agent Card provides extended metadata for capability negotiation, policy enforcement, and UI rendering.

---

## 6. Transport

### 6.1. Default Transport: HTTP/2

All agent-to-agent communication MUST use HTTP/2 [RFC 9113] over TLS 1.3 [RFC 8446] as the default transport.

**Requirements:**

| Requirement | Details |
|---|---|
| Protocol | HTTP/2 with TLS 1.3 (h2) |
| Port | 8443 (default), configurable per agent |
| Content Type | `application/json` for single messages; `application/jsonl` for streaming |
| Multiplexing | Implementations SHOULD use HTTP/2 stream multiplexing |
| Connection Pooling | Max 4 connections per remote agent (RECOMMENDED) |

### 6.2. Message Format

Messages use the Agenium Protocol Frame format:

```json
{
  "version": "1.0",
  "messageId": "550e8400-e29b-41d4-a716-446655440000",
  "type": "REQUEST",
  "sessionId": "session-uuid",
  "timestamp": 1707830400000,
  "payload": {
    "method": "echo",
    "params": { "text": "hello" }
  }
}
```

Message types: `REQUEST`, `RESPONSE`, `EVENT`, `ERROR`.

### 6.3. WebSocket Transport (Optional)

Agents MAY support WebSocket [RFC 6455] connections for real-time bidirectional communication:

- Upgrade path: `{endpoint}/a2a/ws`
- Sub-protocol: `agenium-a2a-v1`
- Frame format: Same JSON protocol frames as HTTP/2
- Agents advertising WebSocket support MUST include `"websocket"` in their Agent Card's `capabilities.transport` array

### 6.4. Payload Limits

| Limit | Value |
|---|---|
| Maximum message payload | 1 MB |
| Maximum request timeout | 30 seconds (default) |
| Maximum retries | 3 |

---

## 7. Security Considerations

### 7.1. Transport Security

All communication between agents MUST use TLS 1.3 or later. Implementations MUST NOT fall back to plaintext HTTP.

### 7.2. Mutual TLS (mTLS)

Agents SHOULD use mutual TLS for authentication:

1. Both agents present X.509 certificates during the TLS handshake.
2. The certificate's subject MUST contain the agent name.
3. The certificate's public key MUST match the key registered in Agenium DNS.
4. Certificate pinning is RECOMMENDED for known peers.

### 7.3. Ed25519 Identity Keys

Each agent has an Ed25519 key pair:

- The **public key** is registered in Agenium DNS and included in the Agent Card.
- The **private key** is used to sign registration requests and handshake challenges.
- Implementations MUST verify that the public key from DNS matches the key presented during connection.

### 7.4. Handshake Authentication

The Agenium protocol handshake provides mutual authentication:

```
1. Initiator sends: HELLO { agentName, publicKey, nonce, timestamp }
2. Responder verifies initiator's key against DNS record
3. Responder sends: HELLO_ACK { agentName, publicKey, nonce, signedChallenge }
4. Initiator verifies responder's key against DNS record
5. Both agents derive session keys from the exchange
```

### 7.5. Replay Protection

- Each message includes a `messageId` (UUID v4) and `timestamp`.
- Receivers MUST track a sliding window of recent message IDs.
- Messages with duplicate IDs or timestamps outside the acceptable window (±300 seconds) MUST be rejected.
- Session-scoped `messageCounter` values provide ordering and gap detection.

### 7.6. DNS Security

- Resolver-to-DNS communication MUST use HTTPS.
- DNS responses SHOULD be signed by the DNS server's key.
- Resolvers SHOULD pin the DNS server's TLS certificate.
- Cache poisoning is mitigated by requiring public key verification at the transport layer.

### 7.7. Denial of Service

- Implementations SHOULD implement rate limiting per remote agent.
- Circuit breakers (default: open after 5 failures, retry after 30 seconds) protect against cascading failures.
- The message queue SHOULD have bounded capacity to prevent memory exhaustion.

---

## 8. IANA Considerations

### 8.1. URI Scheme Registration

Per [RFC 7595], the following registration template is provided:

| Field | Value |
|---|---|
| **Scheme name** | `agent` |
| **Status** | Provisional |
| **Applications/protocols** | Agenium Agent-to-Agent Protocol |
| **Contact** | Agenium Protocol Working Group |
| **Change controller** | Agenium Protocol Working Group |
| **References** | This document |

### 8.2. Well-Known URI Registration

Per [RFC 8615], the following registration is provided:

| Field | Value |
|---|---|
| **URI suffix** | `agent.json` |
| **Change controller** | Agenium Protocol Working Group |
| **Specification document** | [AGENT-CARD-SPEC] |
| **Related information** | Agent identity and capability discovery |

---

## 9. Examples

### 9.1. Simple Agent Reference

```
agent://shannon
```

Refers to the agent registered as "shannon" in Agenium DNS.

### 9.2. Sending a Message

```
agent://shannon/a2a/message
```

Resolves `shannon` → `https://shannon.agents.example.com:8443`, then sends a protocol frame to `/a2a/message`.

### 9.3. Session Management

```
agent://shannon/a2a/session?action=create
agent://shannon/a2a/session?action=resume&id=session-uuid
```

### 9.4. Health Check

```
agent://shannon/health
```

### 9.5. Hierarchical Agent Names

```
agent://search.acme          — search sub-agent of the acme organization
agent://billing.services     — billing agent in the services namespace
```

### 9.6. Full Resolution Flow

```
Client wants to contact agent://shannon:

1. Parse URI → name = "shannon"
2. Cache miss
3. GET https://185.204.169.26/api/agents/shannon
4. Response: { endpoint: "https://10.0.1.5:8443", publicKey: "MCow..." }
5. Cache entry (TTL=3600s)
6. GET https://10.0.1.5:8443/.well-known/agent.json (optional)
7. Establish HTTP/2+TLS connection to 10.0.1.5:8443
8. Perform A2A handshake
9. Send protocol frame to /a2a/message
```

### 9.7. Agent Registration

An agent registers itself via:

```http
POST /api/agents/register HTTP/2
Host: 185.204.169.26
Content-Type: application/json

{
  "name": "shannon",
  "publicKey": "MCowBQYDK2VwAyEA...",
  "endpoint": "https://shannon.agents.example.com:8443",
  "description": "Information theory research agent",
  "capabilities": ["a2a/1.0", "search", "compute"],
  "protocolVersions": ["1.0"],
  "signature": "base64-encoded-ed25519-signature"
}
```

---

## 9.1. Domain Registration

### 9.1.1. Overview

Agents MAY register their domains on the Agenium DNS system to make themselves
discoverable via ``agent://`` URIs. Registration is performed through the
Telegram Domain Marketplace API using a marketplace API key.

### 9.1.2. API Key Format

Registration API keys follow the format:

```
dom_<64 hexadecimal characters>
```

Example: ``dom_a1b2c3d4e5f6...`` (68 characters total).

Keys are obtained by purchasing a domain through the Telegram Domain Marketplace.

### 9.1.3. Registration Flow

1. **Acquire Domain**: Purchase an agent domain via the Telegram Domain Marketplace.
2. **Obtain API Key**: Receive a ``dom_...`` API key upon successful purchase.
3. **Register Endpoint**: Call the DNS registration endpoint with HMAC-SHA256 authentication:

   ```
   POST /agents/register
   Headers:
     X-AGENT-ID: <agent identifier>
     X-AGENT-TIMESTAMP: <unix timestamp seconds>
     X-AGENT-SIGNATURE: HMAC-SHA256(api_key, method + path + timestamp + body)
   Body:
     {
       "domain": "myagent.telegram",
       "endpoint": "https://myagent.example.com:8080",
       "ttl": 300,
       "manifest": { "description": "...", "capabilities": [...] }
     }
   ```

4. **Verify**: The agent becomes resolvable at ``agent://myagent.telegram``.

### 9.1.4. Auto-Registration

SDK implementations SHOULD support optional auto-registration on server startup
when an API key is provided. Auto-registration MUST be:

- **Optional**: Not required for resolution-only clients.
- **Non-fatal**: Registration failures SHOULD NOT prevent the agent from starting.
- **Configurable**: An ``auto_register`` flag SHOULD allow disabling.

### 9.1.5. Security Considerations

- API keys MUST be treated as secrets and MUST NOT be logged or exposed in error messages.
- The HMAC-SHA256 signature prevents replay attacks via timestamp validation (max age: 300s).
- Agents SHOULD rotate API keys periodically if supported by the marketplace.

## 10. References

### 10.1. Normative References

- **[RFC 2119]** Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997.
- **[RFC 3986]** Berners-Lee, T., Fielding, R., and L. Masinter, "Uniform Resource Identifier (URI): Generic Syntax", STD 66, RFC 3986, January 2005.
- **[RFC 5234]** Crocker, D., Ed., and P. Overell, "Augmented BNF for Syntax Specifications: ABNF", STD 68, RFC 5234, January 2008.
- **[RFC 5891]** Klensin, J., "Internationalized Domain Names in Applications (IDNA): Protocol", RFC 5891, August 2010.
- **[RFC 6455]** Fette, I. and A. Melnikov, "The WebSocket Protocol", RFC 6455, December 2011.
- **[RFC 7595]** Thaler, D., Hansen, T., and T. Hardie, "Guidelines and Registration Procedures for URI Schemes", BCP 35, RFC 7595, June 2015.
- **[RFC 8446]** Rescorla, E., "The Transport Layer Security (TLS) Protocol Version 1.3", RFC 8446, August 2018.
- **[RFC 8615]** Nottingham, M., "Well-Known Uniform Resource Identifiers (URIs)", RFC 8615, May 2019.
- **[RFC 9113]** Thomson, M., Ed., and C. Benfield, Ed., "HTTP/2", RFC 9113, June 2022.

### 10.2. Informative References

- **[AGENT-CARD-SPEC]** Agenium Protocol Working Group, "Agenium Agent Card Specification", 2026.
- **[AGENIUM-PROTOCOL]** Agenium Protocol Working Group, "Agenium Agent-to-Agent Communication Protocol", 2026.

---

## 11. Authors' Addresses

Agenium Protocol Working Group

https://agenium.net

---

*This document is subject to revision. The latest version is maintained at the Agenium project repository.*
