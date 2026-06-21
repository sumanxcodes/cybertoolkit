# Progress Tracker

Check items off as `validation.md` (test vectors passing) exists for each feature, not just when code is written. Each item should link to its `specs/` folder once started.

## Phase 1 — Encoding, Hashing, Hash Identifier (no backend)
- [ ] Project scaffold (Vite + React + Tailwind, folder structure per `docs/ARCHITECTURE.md`)
- [ ] Operations registry pattern (`registry.js`)
- [ ] Base64 / Base64URL encode-decode
- [ ] Base32 encode-decode
- [ ] Hex / Binary / Decimal conversion table
- [ ] URL encode-decode
- [ ] HTML entity encode-decode
- [ ] ROT13 / ROT47 / Caesar (with brute-force-all-shifts view)
- [ ] Unicode escape/unescape
- [ ] Quoted-printable encode-decode
- [ ] Morse code
- [ ] SHA-1/256/384/512, SHA-3, BLAKE2/3 hashing
- [ ] MD5, CRC32
- [ ] HMAC generator
- [ ] bcrypt / scrypt / Argon2 password hash generator
- [ ] File hashing (drag-and-drop)
- [ ] Hash identifier (pattern-matching)
- [ ] Basic dark-mode UI shell, copy/download buttons

## Phase 2 — Encryption / Decryption
- [ ] AES (CBC / GCM / ECB)
- [ ] DES / 3DES
- [ ] RSA encrypt/decrypt + keypair generator
- [ ] XOR cipher + single-byte brute force
- [ ] Vigenère cipher

## Phase 3 — Analysis Tools
- [ ] Entropy calculator
- [ ] Password strength meter (zxcvbn)
- [ ] String extractor
- [ ] Frequency analysis (with chart)

## Phase 4 — Pipeline & Sharing
- [ ] Operation pipeline/chaining UI
- [ ] Recipe save/share via URL
- [ ] Input/output swap button
- [ ] Format auto-detection

## Phase 5 — Dev Tools
- [ ] JWT decoder/encoder
- [ ] X.509 certificate viewer
- [ ] QR code generator/decoder
- [ ] Diff checker (text/hex)
- [ ] Regex tester with ReDoS warning

## Phase 6 — Network Tools
- [ ] CIDR/subnet calculator (client-side)
- [ ] DNS lookup (client-side via DoH)
- [ ] WHOIS lookup (backend proxy, rate-limited per §6.7)
- [ ] User-agent parser

## Phase 7 — Offline Build & Release Hardening
- [ ] `vite-plugin-singlefile` offline build configured
- [ ] Network tools conditionally excluded from offline build
- [ ] CSP verified (`default-src 'none'` style, no phone-home)
- [ ] SHA-256 checksum + signature published per release
- [ ] License audit automated in CI
- [ ] Accessibility pass (keyboard nav, screen reader, WCAG 2.1 AA contrast)
- [ ] Backend rate-limiting verified on WHOIS proxy
