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
```

---

## 3. Blast Radius & Impact

If the MCP server is reachable across a developer LAN, shared Kubernetes namespace, VPC subnet, or misconfigured ingress:

* **Unauthenticated CI/CD Tool Execution:** Attackers can call exposed MCP tools without presenting credentials.
* **Arbitrary Code Execution in CI:** Submitting or triggering pipeline YAML runs attacker-controlled code inside CI runners.
* **Secret & Identity Theft:** Access to CI environment variables, deployment credentials, and cloud **OIDC federated identities** attached to pipelines.
* **Supply-Chain Pivot:** Compromised pipelines can poison build artifacts, container images, or production deployments downstream.

---

## 4. Verification & Exposure Check (Defensive)

Run these checks **only against your own internal infrastructure** to confirm whether an instance is exposed:

1. **Check Package Version:**
   Verify deployed `@circleci/mcp-server-circleci` instances are upgraded to `0.19.2` or later.
2. **Audit Runtime Configuration:**
   Confirm whether `REQUIRE_REQUEST_TOKEN=false` is set and inspect which interface the process is listening on (`ss -tulpn` or `lsof -i -P -n`).
3. **Check Network Reachability:**
   From a separate host in the same subnet/namespace (not localhost), test whether the `/mcp` port accepts TCP connections. If it accepts connections on a non-loopback interface without TLS and mutual authentication, treat it as exposed.

---

## 5. Remediation & Defensive Priorities

1. **Upgrade immediately** to `@circleci/mcp-server-circleci` **`0.19.2`**.
2. **Bind to Loopback by Default:** Configure remote MCP transports to bind to `127.0.0.1` unless TLS and strong caller authentication sit directly in front of the service.
3. **Eliminate Shared-Token Mode Where Possible:** Require per-caller credentials (`REQUIRE_REQUEST_TOKEN=true`) with narrow least-privilege scopes and short token lifetimes.
4. **Enforce Network Segmentation:** Restrict ingress to `/mcp` using host firewalls, security groups, Kubernetes `NetworkPolicy`, or Zero Trust proxies.
5. **Post-Exposure Incident Response:** If an instance was reachable on `0.0.0.0` in shared-token mode:
   * Review CircleCI pipeline execution history for unauthorized triggers or modified YAML.
   * Rotate the CircleCI Personal API Token and any CI secrets accessible to affected projects.
   * Audit cloud IAM / OIDC trust policies and recent federated sessions.

---

## 6. Architectural Takeaway

> **A `Host` header is not an identity. `localhost` is not a trust boundary.**
> Treat remote MCP servers like privileged CI/CD control planes—not local browser widgets.

---

## 7. Sources & References

* **CircleCI Security Advisory (`GHSA-xv5j-cwgj-22r4`):** https://github.com/CircleCI-Public/mcp-server-circleci/security/advisories/GHSA-xv5j-cwgj-22r4
* **NVD Entry (`CVE-2026-95858`):** https://nvd.nist.gov/vuln/detail/CVE-2026-95858

`#MCPSecurity` `#AISecurity` `#DevSecOps` `#CloudSecurity`
````[cite: 1]
