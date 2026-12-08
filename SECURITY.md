# Security Policy

## Reporting a vulnerability

If you discover a security issue in any `hhxx6666` repository (such as unsafe path handling, credential leakage in reports, local bridge origin bypass, or command injection):

- **Do not** open a public Issue containing exploit details or sensitive data.
- Report it privately via **GitHub Private Vulnerability Reporting** under the repository's **Security → Advisories → Report a vulnerability** tab (if enabled), or open a brief Issue asking for a private contact channel without disclosing sensitive details.

## Security baseline across repositories

- Local web servers and bridges bind strictly to `127.0.0.1` (loopback) and enforce `Host`/`Origin` and bearer-token checks where applicable.
- Reports and exports are sanitized so API keys, credentials, and raw private backups are never written to output files.
- Containerized workflows pin images by `@sha256` digest and run without publishing host ports.
