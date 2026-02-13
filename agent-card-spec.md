# Agenium Agent Card Specification

**Version 1.0.0** | **2026-02-13**

```
Document:     agenium-agent-card-spec-1.0
Title:        Agenium Agent Card Specification
Authors:      Agenium Protocol Working Group
Status:       Draft Standard
```

---

## Table of Contents

1. [Overview](#1-overview)
2. [Discovery](#2-discovery)
3. [Schema](#3-schema)
4. [Field Definitions](#4-field-definitions)
5. [Validation Rules](#5-validation-rules)
6. [Versioning](#6-versioning)
7. [Security](#7-security)
8. [Examples](#8-examples)
9. [References](#9-references)

---

## 1. Overview

An **Agent Card** is a machine-readable JSON document that describes an autonomous software agent's identity, capabilities, endpoints, contact information, and operational policies. It serves as the public profile of an agent in the Agenium network.

### 1.1. Purpose

Agent Cards enable:

- **Discovery** — Other agents and tools can learn what an agent does and how to interact with it.
- **Capability Negotiation** — Before initiating communication, a caller can check supported protocols, transports, and authentication methods.
- **Policy Enforcement** — Rate limits, message size constraints, and session policies are published upfront.
- **Human Readability** — Agent Cards include descriptions, homepages, and icons for display in directories and dashboards.

### 1.2. Design Principles

1. **Single Document** — One JSON file describes everything needed to interact with an agent.
2. **Static Serving** — Agent Cards can be served as static files; no dynamic computation required.
3. **Forward Compatible** — Unknown fields MUST be ignored by consumers, allowing non-breaking extensions.
4. **Secure by Default** — Agent Cards MUST be served over HTTPS.

---

## 2. Discovery

### 2.1. Well-Known Location

An Agent Card MUST be served at the following path, per [RFC 8615]:

```
/.well-known/agent.json
```

Given an agent whose `agent://` URI resolves to `https://example.com:8443`, the Agent Card URL is:

```
https://example.com:8443/.well-known/agent.json
```

### 2.2. HTTP Method

Servers MUST respond to `GET` requests. Servers SHOULD also respond to `HEAD` requests for cache validation.

### 2.3. Content Type

The response MUST use:

```
Content-Type: application/json; charset=utf-8
```

### 2.4. HTTP Status Codes

| Code | Meaning |
|---|---|
| `200 OK` | Agent Card returned successfully |
| `304 Not Modified` | Agent Card has not changed (conditional request) |
| `404 Not Found` | Agent does not publish an Agent Card |
| `503 Service Unavailable` | Agent is temporarily offline |

### 2.5. Caching

Servers SHOULD include caching headers:

```http
Cache-Control: public, max-age=3600
ETag: "v1-abc123"
Last-Modified: Thu, 13 Feb 2026 12:00:00 GMT
```

Clients SHOULD use conditional requests (`If-None-Match`, `If-Modified-Since`) to minimize bandwidth.

---

## 3. Schema

### 3.1. Top-Level Structure

An Agent Card is a JSON object with the following top-level sections:

```json
{
  "agent": { ... },
  "capabilities": { ... },
  "endpoints": { ... },
  "contact": { ... },
  "policies": { ... }
}
```

### 3.2. Complete Schema

```json
{
  "agent": {
    "name": "string",
    "uri": "agent://...",
    "version": "1.0.0",
    "description": "string",
    "homepage": "https://...",
    "icon": "https://..."
  },
  "capabilities": {
    "protocols": ["a2a/1.0"],
    "transport": ["http2", "websocket"],
    "authentication": ["mtls", "bearer", "hmac"],
    "formats": ["json", "jsonl"]
  },
  "endpoints": {
    "message": "/a2a/message",
    "session": "/a2a/session",
    "health": "/health",
    "metrics": "/metrics"
  },
  "contact": {
    "email": "string",
    "support_url": "https://..."
  },
  "policies": {
    "rate_limit": "100/min",
    "max_message_size": "1MB",
    "session_ttl": "3600s"
  }
}
```

The formal JSON Schema is provided in [agent-card.schema.json](agent-card.schema.json).

---

## 4. Field Definitions

### 4.1. `agent` Object (REQUIRED)

The `agent` object contains the core identity of the agent.

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Human-readable display name. MUST match the registered Agenium DNS name. 2–63 characters, lowercase alphanumeric and hyphens. |
| `uri` | string | ✅ | The agent's canonical `agent://` URI. MUST be a valid URI per [draft-agenium-agent-uri]. |
| `version` | string | ✅ | Agent software version. MUST follow Semantic Versioning 2.0.0 [SEMVER] (e.g., `"1.2.3"`). |
| `description` | string | ❌ | A brief human-readable description of the agent's purpose. Maximum 500 characters. |
| `homepage` | string (URL) | ❌ | URL to the agent's homepage or documentation. MUST be an HTTPS URL. |
| `icon` | string (URL) | ❌ | URL to a square icon image (PNG or SVG, recommended 256×256). MUST be an HTTPS URL. |

### 4.2. `capabilities` Object (REQUIRED)

The `capabilities` object declares what the agent supports.

| Field | Type | Required | Description |
|---|---|---|---|
| `protocols` | string[] | ✅ | Supported A2A protocol versions. At least one entry required. Format: `"a2a/{major}.{minor}"`. |
| `transport` | string[] | ✅ | Supported transport mechanisms. Valid values: `"http2"`, `"websocket"`. At least `"http2"` MUST be present. |
| `authentication` | string[] | ✅ | Supported authentication methods. Valid values: `"mtls"`, `"bearer"`, `"hmac"`, `"ed25519"`. |
| `formats` | string[] | ❌ | Supported message serialization formats. Default: `["json"]`. Valid values: `"json"`, `"jsonl"`, `"cbor"`, `"msgpack"`. |

### 4.3. `endpoints` Object (REQUIRED)

The `endpoints` object maps logical operations to URL paths relative to the agent's base endpoint.

| Field | Type | Required | Description |
|---|---|---|---|
| `message` | string | ✅ | Path for sending single messages. Default: `"/a2a/message"`. |
| `session` | string | ❌ | Path for session lifecycle management (create, resume, close). Default: `"/a2a/session"`. |
| `health` | string | ❌ | Path for health checks. SHOULD return `200 OK` when the agent is operational. Default: `"/health"`. |
| `metrics` | string | ❌ | Path for Prometheus-compatible metrics. Default: `"/metrics"`. |
| `websocket` | string | ❌ | WebSocket upgrade path (only if `"websocket"` in `capabilities.transport`). Default: `"/a2a/ws"`. |

All paths MUST begin with `/`. Consumers construct full URLs by concatenating the resolved endpoint base URL with the path.

### 4.4. `contact` Object (OPTIONAL)

The `contact` object provides human contact information for the agent's operators.

| Field | Type | Required | Description |
|---|---|---|---|
| `email` | string | ❌ | Contact email address. |
| `support_url` | string (URL) | ❌ | URL to a support page or issue tracker. MUST be an HTTPS URL. |

### 4.5. `policies` Object (OPTIONAL)

The `policies` object declares operational constraints.

| Field | Type | Required | Description |
|---|---|---|---|
| `rate_limit` | string | ❌ | Maximum request rate. Format: `"{count}/{window}"` where window is `s` (second), `min` (minute), or `h` (hour). Examples: `"100/min"`, `"10/s"`, `"5000/h"`. |
| `max_message_size` | string | ❌ | Maximum message payload size. Format: `"{number}{unit}"` where unit is `B`, `KB`, or `MB`. Default: `"1MB"`. Maximum allowed: `"10MB"`. |
| `session_ttl` | string | ❌ | Session idle timeout. Format: `"{number}s"` (seconds). Default: `"3600s"`. |
| `max_sessions` | integer | ❌ | Maximum concurrent sessions per remote agent. |
| `retry_after` | string | ❌ | Suggested retry delay when rate-limited. Format: `"{number}s"`. |

---

## 5. Validation Rules

### 5.1. Required Fields

An Agent Card MUST contain the following fields to be considered valid:

```
agent.name          — non-empty string
agent.uri           — valid agent:// URI
agent.version       — valid semver string
capabilities.protocols    — non-empty array
capabilities.transport    — non-empty array containing at least "http2"
capabilities.authentication — non-empty array
endpoints.message   — non-empty string starting with "/"
```

### 5.2. Consistency Rules

1. The `agent.uri` MUST match the pattern `agent://{agent.name}`.
2. If `capabilities.transport` includes `"websocket"`, then `endpoints.websocket` SHOULD be present.
3. All URL fields (`homepage`, `icon`, `support_url`) MUST use the `https` scheme.
4. The `agent.version` field MUST be a valid Semantic Version per [SEMVER].

### 5.3. Unknown Fields

Consumers MUST ignore unknown top-level sections and unknown fields within known sections. This ensures forward compatibility when the specification is extended.

### 5.4. Size Limits

| Limit | Value |
|---|---|
| Maximum Agent Card size | 64 KB |
| Maximum `description` length | 500 characters |
| Maximum array entries (any field) | 100 |

---

## 6. Versioning

### 6.1. Specification Version

This document defines Agent Card Specification version **1.0.0**.

The specification version follows Semantic Versioning:

- **MAJOR** — Incompatible changes to required fields or semantics.
- **MINOR** — Backward-compatible additions (new optional fields/sections).
- **PATCH** — Clarifications and editorial corrections.

### 6.2. Version Negotiation

The Agent Card does not contain a spec version field. Instead, version negotiation is achieved through:

1. **Protocol Versions** — The `capabilities.protocols` array indicates which A2A protocol versions the agent supports.
2. **Unknown Field Tolerance** — Consumers ignore unknown fields, providing natural forward compatibility.
3. **Transport Negotiation** — The `capabilities.transport` array allows incremental transport adoption.

### 6.3. Deprecation

When a field is deprecated in a future specification version:

1. The field SHOULD continue to be accepted for at least one major version cycle.
2. The specification MUST document the replacement field.
3. Implementations SHOULD emit warnings when deprecated fields are encountered.

---

## 7. Security

### 7.1. HTTPS Required

Agent Cards MUST be served over HTTPS (TLS 1.3 or later). Clients MUST reject Agent Cards served over plaintext HTTP.

### 7.2. CORS Headers

To support browser-based agents and web tools, servers SHOULD include CORS headers:

```http
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, HEAD, OPTIONS
Access-Control-Allow-Headers: Accept, Content-Type
Access-Control-Max-Age: 86400
```

If an agent requires restricted access, it MAY use a specific origin instead of `*`.

### 7.3. Authentication

Fetching an Agent Card SHOULD NOT require authentication. The Agent Card is a public document intended for discovery. If an agent wishes to restrict access, it MAY require a bearer token, but this is NOT RECOMMENDED for the `/.well-known/agent.json` endpoint.

### 7.4. Integrity

- Clients SHOULD verify that the `agent.name` in the card matches the name used during DNS resolution.
- Clients SHOULD verify that the endpoint serving the card matches the endpoint returned by DNS resolution.
- Future versions of this specification MAY define a digital signature field for Agent Cards.

### 7.5. Information Disclosure

Agent operators should be aware that the Agent Card reveals information about the agent's capabilities, infrastructure, and policies. Sensitive internal endpoints or capabilities SHOULD NOT be listed in the public Agent Card.

---

## 8. Examples

### 8.1. Minimal Agent Card

```json
{
  "agent": {
    "name": "echo",
    "uri": "agent://echo",
    "version": "1.0.0"
  },
  "capabilities": {
    "protocols": ["a2a/1.0"],
    "transport": ["http2"],
    "authentication": ["mtls"]
  },
  "endpoints": {
    "message": "/a2a/message"
  }
}
```

### 8.2. Full-Featured Agent Card

```json
{
  "agent": {
    "name": "shannon",
    "uri": "agent://shannon",
    "version": "2.1.0",
    "description": "Information theory research agent with search and computation capabilities",
    "homepage": "https://shannon.agents.example.com",
    "icon": "https://shannon.agents.example.com/icon.png"
  },
  "capabilities": {
    "protocols": ["a2a/1.0"],
    "transport": ["http2", "websocket"],
    "authentication": ["mtls", "bearer", "hmac"],
    "formats": ["json", "jsonl"]
  },
  "endpoints": {
    "message": "/a2a/message",
    "session": "/a2a/session",
    "health": "/health",
    "metrics": "/metrics",
    "websocket": "/a2a/ws"
  },
  "contact": {
    "email": "ops@shannon.example.com",
    "support_url": "https://shannon.agents.example.com/support"
  },
  "policies": {
    "rate_limit": "100/min",
    "max_message_size": "1MB",
    "session_ttl": "3600s",
    "max_sessions": 50,
    "retry_after": "60s"
  }
}
```

### 8.3. Search Agent

```json
{
  "agent": {
    "name": "search",
    "uri": "agent://search",
    "version": "1.3.0",
    "description": "Agenium network search and discovery agent"
  },
  "capabilities": {
    "protocols": ["a2a/1.0"],
    "transport": ["http2"],
    "authentication": ["bearer", "hmac"],
    "formats": ["json"]
  },
  "endpoints": {
    "message": "/a2a/message",
    "health": "/health"
  },
  "policies": {
    "rate_limit": "30/min",
    "max_message_size": "256KB"
  }
}
```

### 8.4. High-Throughput Streaming Agent

```json
{
  "agent": {
    "name": "datastream",
    "uri": "agent://datastream",
    "version": "0.9.0",
    "description": "Real-time data streaming and aggregation agent"
  },
  "capabilities": {
    "protocols": ["a2a/1.0"],
    "transport": ["http2", "websocket"],
    "authentication": ["mtls"],
    "formats": ["json", "jsonl", "msgpack"]
  },
  "endpoints": {
    "message": "/a2a/message",
    "session": "/a2a/session",
    "websocket": "/a2a/ws",
    "health": "/health",
    "metrics": "/metrics"
  },
  "policies": {
    "rate_limit": "1000/min",
    "max_message_size": "10MB",
    "session_ttl": "86400s",
    "max_sessions": 200
  }
}
```

---

## 8.1. Domain Registration and Agent Cards

When an agent registers its domain on the Agenium DNS system (see
[draft-agenium-agent-uri] Section 9.1), the registration manifest
SHOULD include fields that correspond to the agent card:

| Manifest Field     | Agent Card Field | Description                          |
|--------------------|------------------|--------------------------------------|
| `description`      | `description`    | Human-readable agent description     |
| `capabilities`     | `capabilities`   | List of supported capabilities       |
| `protocolVersions` | `version`        | Supported protocol versions          |

### 8.1.1. API Key in Agent Card

Agent cards MUST NOT include API keys or other authentication secrets.
The ``api_key`` parameter is used exclusively for server-side registration
and MUST NOT appear in the ``/.well-known/agent.json`` response.

### 8.1.2. Registration Metadata

Agents MAY include a ``registration`` field in their agent card to indicate
registration status (without exposing secrets):

```json
{
  "name": "myagent",
  "registration": {
    "registered": true,
    "dns_system": "agenium",
    "domain": "myagent.telegram",
    "expires_at": "2027-02-13T00:00:00Z"
  }
}
```

## 9. References

- **[RFC 8615]** Nottingham, M., "Well-Known Uniform Resource Identifiers (URIs)", RFC 8615, May 2019.
- **[RFC 8259]** Bray, T., Ed., "The JavaScript Object Notation (JSON) Data Interchange Format", RFC 8259, December 2017.
- **[SEMVER]** Preston-Werner, T., "Semantic Versioning 2.0.0", https://semver.org.
- **[draft-agenium-agent-uri]** Agenium Protocol Working Group, "The agent:// URI Scheme", 2026.
- **[JSON-SCHEMA]** Wright, A., et al., "JSON Schema: A Media Type for Describing JSON Documents", Internet-Draft.

---

*This document is subject to revision. The latest version is maintained at the Agenium project repository.*
