# Architecture Reference

Condensed from `docs/REQUIREMENTS.md` §2. This file is for quick agent lookup — the full rationale lives in REQUIREMENTS.md, link there for "why."

## Stack
| Layer | Choice |
|---|---|
| Frontend framework | React (Vite) |
| Styling | Tailwind CSS |
| State management | React Context or Zustand |
| Core crypto (hashing, AES, HMAC) | Web Crypto API (`SubtleCrypto`) — always prefer this first |
| Legacy/extended crypto (MD5, DES, RC4, ECB mode) | `crypto-js` — only for algorithms Web Crypto deliberately excludes |
| RSA / X.509 certs | `node-forge` (use under BSD terms, not GPL — see `docs/DECISIONS.md` #4) |
| JWT | `jose` |
| QR codes | `qrcode` (generate) / `jsQR` (decode) |
| Password hashing | `bcryptjs`, `scrypt-js`, `argon2-browser` (WASM, run in a Web Worker) |
| Big integers | native `BigInt` |
| Routing | React Router |
| Offline build packaging | `vite-plugin-singlefile` |
| Backend (Phase 6 only) | FastAPI or Express — thin proxy only, no business logic |

## Folder structure
```
/src
  /operations          # pure functions only — no DOM access, worker-compatible by design
    /encoding
    /hashing
    /encryption
    /analysis
    registry.js         # central metadata registry — category, input/output type, param schema
  /components
  /pages
  /lib
    recipeEncoder.js     # pipeline → URL serialization
    fileReader.js
/tests
  /vectors               # one file per operation, run in CI — see agent_docs/testing.md
```

## Core architectural rule
Every operation is a pure function: `(input, params) => output`. No exceptions. This is what makes the pipeline/chaining feature (Phase 4), Web Worker offload (REQUIREMENTS.md §6.1), and test-vector validation (§6.2) all possible without rewriting operation logic later.

## Browser support floor
Last 2 major versions of Chrome, Firefox, Edge, Safari. No IE11. See `docs/REQUIREMENTS.md` §6.4 and §7.3.

## What requires a backend (and only this)
WHOIS lookup (§3.7.3). DNS can stay client-side via DNS-over-HTTPS. Everything else is fully client-side, including the offline single-file build.
