# Security Policy

## Reporting a Vulnerability

If you discover a security issue in any **Appx** desktop application or on **`https://www.appx.ae`**, please report it privately instead of opening a public issue:

- **Email:** `walidriachy@outlook.com` (subject: `[Security] <App Name>`)
- **Include:** Steps to reproduce, affected OS/version, and potential impact
- **Response target:** Initial acknowledgement within 48 hours

## Verification & Integrity

- Official installers are distributed exclusively via **[appx.ae](https://www.appx.ae)** and official release repositories.
- Every release ships with `SHA256SUMS.txt` so users can verify download integrity before installing.
- Paid desktop apps verify entitlements locally using **Ed25519 (`EdDSA`)** signed tokens issued by `https://www.appx.ae`.
