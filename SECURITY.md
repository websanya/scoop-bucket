# Security policy

## Reporting a vulnerability

Report security issues only through GitHub Private Vulnerability Reporting, never through public GitHub issues.

- For bucket, manifest, and CI problems, open a private report on `websanya/scoop-bucket` at https://github.com/websanya/scoop-bucket/security/advisories/new.
- For binary problems, open a private report on `websanya/throne-sentinel` at https://github.com/websanya/throne-sentinel/security/advisories/new.

## Archive verification

Every manifest archive is verified against `SHA256SUMS.txt` published with the GitHub Releases of `websanya/throne-sentinel`. The CI audit workflow downloads each release archive and fails closed when its SHA-256 digest does not match the hash pinned in `bucket/throne-sentinel.json`.
