# CVE-2026-95858: CircleCI MCP Server Unauthenticated Remote Transport Exposure (Host/Origin Bypass)

> **Executive Summary:** `@circleci/mcp-server-circleci` versions `0.16.1` through `0.19.1` contain a critical authentication bypass when deployed in the opt-in shared-token mode (`REQUIRE_REQUEST_TOKEN=false`). Because the remote Streamable HTTP/SSE transport binds to `0.0.0.0` by default and relies solely on spoofable `Host`/`Origin` headers intended to stop browser DNS rebinding, any unauthenticated non-browser client on a reachable network can send `Host: localhost` (with no `Origin` header) to invoke tools using the server's stored CircleCI Personal API Token—potentially running arbitrary pipeline YAML and accessing CI secrets and OIDC identities.

---

## 1. Metadata

| Field | Value |
| :--- | :--- |
| **CVE ID** | `CVE-2026-95858` |
| **GHSA ID** | `GHSA-xv5j-cwgj-22r4` |
| **CVSS 4.0** | `9.0 (Critical)` |
| **EPSS (as of 2026-12-14)** | `0.008` (58th percentile) |
| **Affected Package** | `@circleci/mcp-server-circleci` |
| **Affected Versions** | `0.16.1` – `0.19.1` |
| **Fixed Version** | `0.19.2` |
| **Precondition** | Remote HTTP/SSE transport enabled with `REQUIRE_REQUEST_TOKEN=false` (shared-token mode) |
| **Published** | `2026-12-11` |
| **Last Reviewed** | `2026-12-21` |

---

## 2. Root Cause & Trust Boundary Failure

The flaw is a textbook mismatch between **browser-era CSRF/DNS-rebinding defenses** and **non-browser AI agent / API communication**.

1. **Ambient Credential Storage:** In `REQUIRE_REQUEST_TOKEN=false` mode, the organization's CircleCI Personal API Token resides on the MCP server, and callers do not present any credential. This design assumes strict network isolation.
2. **Unsafe Default Bind (`0.0.0.0`):** Nothing enforced local-only reachability; the remote Streamable HTTP/SSE transport bound to `0.0.0.0` by default instead of `127.0.0.1`.
3. **Spoofable Header Check on `/mcp`:** The sole network-facing guard introduced in `0.17.0` validated `Host` and `Origin` headers to mitigate browser-based DNS rebinding.
4. **Non-Browser Bypass:** While browsers restrict scripts from forging `Host` and `Origin` headers, non-browser clients (`curl`, Python scripts, lateral-movement tooling, or rogue AI agents) have full control over HTTP headers. Sending `Host: localhost` with no `Origin` header completely satisfies the validation logic.

```text
[Network-Adjacent Attacker / Non-Browser Client]
        │
        │  HTTP POST /mcp
        │  Host: localhost  (No Origin header)
        ▼
[MCP Server bound to 0.0.0.0]  ──► Host/Origin check PASSES
        │
        │  Uses stored org CircleCI Personal API Token
        ▼
[CircleCI API / CI/CD Pipeline] ──► Pipeline YAML execution, secrets & OIDC exposure
