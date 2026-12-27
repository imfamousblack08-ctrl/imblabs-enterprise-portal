# Security Policy — IMB Labs Enterprise Control Plane

## Architecture Security Guarantees
- **Fail-Closed Defaults**: Missing tenant context, unsigned MCP tool calls, invalid signatures, non-HTTPS/private-IP webhooks, and sub-cent monetary payloads are rejected deterministically.
- **Zero-Trust Secret Handling**: Administrative API keys are never embedded in browser bundles or public repositories.
- **Tamper-Evident Auditability**: Every allow and deny decision is hash-chained (SHA-256) and anchored via binary Merkle transparency receipts.

## Reporting a Vulnerability
Report security issues privately to `imfamousblack08@gmail.com` with reproduction steps and impact scope. Do not disclose vulnerabilities publicly prior to coordinated remediation.
