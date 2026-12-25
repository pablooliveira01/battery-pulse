# Security & Privacy Reporting Policy

Battery Pulse is designed as a **local-first, zero-cloud** smartwatch application. Even though the app does not operate backend servers or user accounts, we take security and privacy reports seriously—especially around local storage integrity, webhook handling, and diagnostic prompt sanitization.

---

## Supported Versions

| Version | Supported |
| --- | --- |
| `1.0.x` | Yes |

---

## Reporting a Vulnerability or Privacy Concern

**Please do not report security or privacy vulnerabilities through public GitHub issues.**

If you discover a potential security issue (for example: credential leakage in diagnostic output, unsafe URL/header handling in the optional webhook integration, or unexpected network activity):

1. Send a private report to **`pabloagmo1@gmail.com`** with the subject line: `[Battery Pulse Security] <short summary>`.
2. Include:
   - App version and smartwatch model / Zepp OS version
   - Phone OS (Android / iOS) and Zepp App version
   - Clear reproduction steps or observed behavior
   - Any relevant sanitized logs (please **never** include real webhook tokens, private URLs, or personal secrets)

### What to Expect
- **Acknowledgment:** Within 72 hours of receiving your report.
- **Assessment & Fix:** Confirmed issues are prioritized for the next maintenance release, with transparent notes in [`CHANGELOG.md`](CHANGELOG.md).

---

## Security Architecture Highlights
- **Zero Cloud by Default:** No outbound network requests are made unless the user explicitly enables and configures the optional HTTPS Webhook in **Settings**.
- **Strict Header & URL Validation:** Webhook URLs are validated strictly for `http://` or `https://` without whitespace or control characters, and CRLF injection characters are stripped from authentication headers.
- **Secret-Free AI Diagnostics:** The built-in AI diagnostic prompt generator automatically strips webhook URLs, Bearer tokens, and custom headers before presenting text to copy.
