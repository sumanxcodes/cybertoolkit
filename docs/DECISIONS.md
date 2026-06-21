# Decision Log

One entry per settled decision. Check here before re-litigating something — if it's listed, it's settled unless explicitly reopened with a new entry explaining why.

Format: **Decision** — Rationale — Date — Reference

---

**#1 — No user accounts, fully stateless app for v1**
Rationale: core privacy promise of the tool is that secrets never leave the browser; accounts would require a backend, auth, and session data that undermines that. Recipe-sharing via URL covers the "save my workflow" need without identity.
Date: 2026-06-21 · Ref: REQUIREMENTS.md §7.1

**#2 — Web Crypto API preferred over `crypto-js` wherever both support an algorithm**
Rationale: Web Crypto is audited, hardware-accelerated, and ships with the browser (no bundle size cost). `crypto-js` is the fallback only for algorithms Web Crypto deliberately excludes (MD5, DES, ECB mode, etc).
Date: 2026-06-21 · Ref: REQUIREMENTS.md §2.2

**#3 — Project license: Apache 2.0**
Rationale: includes an explicit patent grant, relevant given the crypto/security subject matter. Matches CyberChef's own licensing choice as reasonable precedent for this category of tool.
Date: 2026-06-21 · Ref: REQUIREMENTS.md §6.5

**#4 — `node-forge` used under its BSD-3-Clause license terms, not GPL**
Rationale: `node-forge` is dual-licensed; using it under GPL terms would propagate copyleft obligations to this project, conflicting with decision #3.
Date: 2026-06-21 · Ref: REQUIREMENTS.md §6.5

**#5 — DNS lookups via client-side DNS-over-HTTPS, no backend needed**
Rationale: avoids standing up backend infrastructure for a feature that a direct `fetch()` to a DoH resolver (e.g., Cloudflare's `1.1.1.1/dns-query`) can satisfy entirely client-side.
Date: 2026-06-21 · Ref: REQUIREMENTS.md §3.7.2

**#6 — WHOIS is the only feature requiring backend infrastructure**
Rationale: WHOIS protocol isn't reachable from browser JS (no consistent CORS-friendly public API). Keep backend surface area to this one proxy endpoint, hardened per §6.7.
Date: 2026-06-21 · Ref: REQUIREMENTS.md §3.7.3, §6.7

**#7 — Offline build excludes network-dependent tools (DNS/WHOIS)**
Rationale: the single-file offline build (Phase 7) must have zero outbound network calls by design; these two tools are conditionally hidden in that build via a build-time flag.
Date: 2026-06-21 · Ref: REQUIREMENTS.md §4.7.1

---

<!-- Add new entries above this line, most recent at the bottom of its addition but keep numbering sequential -->
