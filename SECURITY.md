# Security Policy

## Reporting a vulnerability

Do not open a public issue.

Email security@svg-everywhere.js.org (placeholder) with:

- Description
- Steps to reproduce
- Potential impact
- Suggested fix

## Response timeline

- Acknowledgment: within 24 hours
- Fix for critical issues: within 7 days
- CVE assignment: if applicable
- Credit in CHANGELOG.md

## Threat model

Client-side app, no server. But a malicious SVG or PNG is a real attack vector.
18 security measures defend against:

- Inline script injection (script tag, on* handlers, javascript: URLs)
- foreignObject and iframe smuggling
- MIME sniffing and clickjacking
- localStorage poisoning
- ClipboardItem abuse
- Auto-triggered downloads
- Forged PNG tEXt chunk names
- Stripped attribution from derived works

Full list: FEATURES.md section 9.

## Security headers

Content-Security-Policy: default-src 'self'; object-src 'none'; frame-ancestors 'self'
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
