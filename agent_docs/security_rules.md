# Security Rules

Reference: `docs/REQUIREMENTS.md` §6.3, §2.4. These are hard rules — flag to the human rather than working around them if a feature seems to need an exception.

## Output rendering (XSS prevention)
- **Never** render decoded or user-supplied content via `innerHTML`, `dangerouslySetInnerHTML`, or any equivalent raw-HTML-injection mechanism. This applies even to content that "looks safe" — HTML entity decoder output, regex match highlighting, JWT payload display, certificate fields, string-extractor results, all of it.
- The one narrow exception (HTML entity *encode* direction showing a rendered preview, if ever built) must use a sandboxed `<iframe sandbox>` with no `allow-scripts` — never inline in the main DOM. Flag this to the human before implementing even the sandboxed version.
- Site-wide CSP: `script-src 'self'`, no `unsafe-inline`, no `unsafe-eval`. Don't weaken this to make a feature easier to build.

## Privacy / data flow
- No operation in `/src/operations` may make a network request. If a feature seems to need one, stop and check `docs/DECISIONS.md` #6 — only the WHOIS proxy is allowed backend communication, and that's a separate, explicitly scoped module.
- No analytics, telemetry, or "phone home" behavior anywhere, including the offline build. Verify via network tab before considering a feature done.
- File hashing/processing happens via `FileReader`/`ArrayBuffer` in-browser. Never upload a file the user is hashing or inspecting.

## RSA / key generation
- Always show a warning in the UI when generating keys below 2048-bit, or when offering legacy padding (PKCS#1 v1.5) — these are for education/testing, not real-world key generation. Don't silently default to weak parameters.

## Legacy/weak algorithms (ECB mode, DES, MD5, etc.)
- Must be visibly labeled in the UI as legacy/weak/educational. Don't present them with equal visual weight to recommended modern options.
