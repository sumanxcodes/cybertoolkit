# CyberToolkit — Product Requirements & Architecture Document

**Version:** 1.0
**Status:** Draft for build
**Type:** Client-side-first security utility web app ("CyberChef-lite")

---

## 1. Product Overview

### 1.1 Purpose
A single-page web application providing encoding, decoding, hashing, encryption, and cryptanalysis utilities for developers, security practitioners, students, and CTF players. The product prioritizes **client-side execution** so sensitive input (keys, secrets, hashes) never leaves the user's browser unless a feature explicitly requires a network call (e.g., WHOIS/DNS).

### 1.2 Target Users
- Security engineers / pentesters needing quick encode-decode-hash utilities
- Developers debugging JWTs, certs, encodings
- CTF players doing classical cipher / XOR brute-forcing
- Students learning cryptography fundamentals

### 1.3 Design Principles
1. **Privacy by default** — no input/output data sent to a server unless unavoidable, and that's clearly labeled in the UI.
2. **Instant feedback** — live transformation as the user types, no "Submit" button for core operations.
3. **Composability** — operations can be chained into a pipeline (stretch goal, but architecture should support it from day one).
4. **Transparency** — every cryptographic operation labels its parameters (mode, IV, key length) so output is reproducible and auditable.
5. **No false security promises** — clearly mark legacy/weak algorithms (MD5, DES, ECB mode) as "educational/legacy" in the UI, not silently allow naive use without context.

---

## 2. Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────┐
│                Browser (Client)               │
│                                               │
│  ┌─────────────┐   ┌────────────────────┐   │
│  │   UI Layer   │   │  Operations Engine  │   │
│  │  (React)     │←→ │  (pure JS modules)  │   │
│  └─────────────┘   └────────────────────┘   │
│         │                    │                │
│         │           ┌────────┴────────┐       │
│         │           │  Crypto Libraries │       │
│         │           │  (Web Crypto API, │       │
│         │           │   crypto-js, etc) │       │
│         │           └───────────────────┘       │
│         │                                       │
│  ┌──────┴───────────────────────────────┐      │
│  │ URL State / Recipe Encoder            │      │
│  │ (for shareable links, no server)      │      │
│  └────────────────────────────────────────┘      │
└──────────────────┬────────────────────────────┘
                    │ (only for network-dependent tools)
                    ▼
        ┌───────────────────────┐
        │  Lightweight Backend   │
        │  (FastAPI or Express)  │
        │  - DNS/WHOIS proxy     │
        │  - Recipe-share store  │
        │    (optional, KV only) │
        └───────────────────────┘
```

### 2.2 Stack Recommendation

| Layer | Technology | Rationale |
|---|---|---|
| Frontend framework | React (Vite) | Fast dev loop, component reuse across tool modules |
| Styling | Tailwind CSS | Quick to build consistent dark-mode-first UI |
| State management | React Context or Zustand | Pipeline state shared across operation chain — lightweight, no need for Redux |
| Core crypto (hashing, AES, HMAC) | **Web Crypto API** (`SubtleCrypto`, native browser API) | Audited, hardware-accelerated, no extra bundle size |
| Extended crypto (legacy algos not in Web Crypto: MD5, DES, RC4, Blowfish) | `crypto-js` | Covers legacy/educational algorithms Web Crypto deliberately excludes |
| RSA / X.509 cert parsing | `node-forge` or `jsrsasign` | Needed for keypair gen, PEM/DER parsing, signature verification |
| JWT handling | `jose` (or hand-rolled using Web Crypto) | Standards-compliant decode/verify |
| QR codes | `qrcode` (generate) + `jsQR` (decode from image) | Lightweight, no backend needed |
| Big integer math (for RSA, custom ciphers) | `big-integer` or native `BigInt` | Needed for RSA key operations |
| Routing | React Router | One route per tool, deep-linkable |
| Offline build packaging | `vite-plugin-singlefile` | Inlines all JS/CSS/assets into one downloadable `.html` file for fully offline, air-gapped use (see §4.7) |
| Backend (optional, only for network tools) | FastAPI (Python) or Express (Node) | Thin proxy layer only — no business logic, no data persistence of user input |
| Hosting | Static hosting (Vercel/Netlify/Cloudflare Pages) for frontend; serverless function for backend proxy calls | Matches the "mostly static, occasionally networked" shape of the app |
| Recipe sharing storage (optional) | Cloudflare KV / Redis, keyed by short hash of the recipe JSON | Only stores the **operation chain**, never user input/output |

### 2.3 Module Structure (Frontend)

```
/src
  /operations          # Pure functions, no UI — the "engine"
    /encoding
      base64.js
      hex.js
      url.js
      ...
    /hashing
      md5.js
      sha.js
      hmac.js
      ...
    /encryption
      aes.js
      rsa.js
      xor.js
      ...
    /analysis
      entropy.js
      frequency.js
      ...
    registry.js       # Central list of all operations w/ metadata (name, category, input/output types)
  /components
    OperationPanel.jsx
    PipelineBuilder.jsx
    InputOutputPane.jsx
    HashIdentifier.jsx
  /pages
    EncodingPage.jsx
    HashingPage.jsx
    EncryptionPage.jsx
    AnalysisPage.jsx
    DevToolsPage.jsx
  /lib
    recipeEncoder.js   # Serializes pipeline to/from URL query string
    fileReader.js       # Client-side file → ArrayBuffer handling for file hashing
```

**Key architectural decision:** every operation in `/operations` is a **pure function** with a consistent signature: `(input, params) => output`, registered in `registry.js` with metadata (category, input type, output type, param schema). This is what makes the pipeline/chaining feature possible later without a rewrite — the UI just iterates the registry rather than hardcoding each tool's logic.

### 2.4 Security & Privacy Architecture Notes
- All crypto operations run in-browser; nothing is logged or transmitted.
- For file hashing, use the `File` API + `FileReader` → process as `ArrayBuffer` directly in-browser; never upload the file.
- For the optional backend (WHOIS/DNS), the proxy must be **stateless** — no request logging of query content beyond standard ephemeral access logs, disclosed in a privacy note in the UI.
- RSA key generation should warn users that for any real-world use they should use vetted, audited tools — this app is for learning/testing, not production key generation.
- Content Security Policy (CSP) headers should restrict the app from making any unexpected outbound network calls, reinforcing the "your data stays local" promise.

---

## 3. Feature Specification

Each feature below lists: **what it does**, **inputs**, **outputs**, **edge cases / validation**, and **library/implementation note**.

---

### 3.1 Encoding / Decoding Module

#### 3.1.1 Base64 / Base64URL
- **Does:** Encodes text or binary input to Base64 standard or URL-safe variant; decodes back to text/hex/binary view.
- **Input:** Text, hex string, or uploaded file (client-side only).
- **Output:** Base64 string (encode) or raw bytes shown as text/hex (decode).
- **Edge cases:** Invalid Base64 padding → show clear error, attempt auto-fix (add `=` padding) with a toggle. Detect and offer URL-safe vs standard variant automatically.
- **Implementation:** Native `btoa`/`atob` won't handle UTF-8/binary correctly — use `TextEncoder`/`TextDecoder` + manual byte-array conversion.

#### 3.1.2 Base32
- **Does:** RFC 4648 Base32 encode/decode.
- **Input:** Text or hex.
- **Output:** Base32 string or decoded bytes.
- **Edge cases:** Case-insensitivity on decode; reject invalid charset with a specific error message.

#### 3.1.3 Hex / Binary / Decimal (Base conversion)
- **Does:** Converts between ASCII text, hexadecimal, binary (0/1), and decimal byte representations.
- **Input:** Any of the four formats, auto-detected.
- **Output:** All four shown simultaneously in a table view (nice differentiator from single-conversion tools).
- **Edge cases:** Non-printable byte values in ASCII output should render as `.` or hex escape, not break the layout.

#### 3.1.4 URL Encode/Decode
- **Does:** `encodeURIComponent`/`decodeURIComponent` plus a "full URL encode" mode (encodes reserved characters too, like `encodeURI` doesn't).
- **Edge cases:** Double-encoding detection — warn if input looks already-encoded.

#### 3.1.5 HTML Entity Encode/Decode
- **Does:** Converts `<`, `>`, `&`, quotes, etc. to/from named and numeric entities.
- **Edge cases:** Support both named (`&amp;`) and numeric (`&#38;`/`&#x26;`) entity decoding.

#### 3.1.6 ROT13 / ROT47 / Caesar Cipher
- **Does:** Classic substitution shift ciphers.
- **Input:** Text + shift amount (Caesar); ROT13/47 are fixed-shift presets.
- **Output:** Shifted text, plus a **"brute force all shifts" view** showing all 25 (or 94 for ROT47) possible outputs at once — critical for CTF use.
- **Edge cases:** Preserve case and non-alphabetic characters by default, with a toggle to disable.

#### 3.1.7 Unicode Escape/Unescape
- **Does:** Converts text to `\uXXXX` escape sequences and back.

#### 3.1.8 Quoted-Printable Encode/Decode
- **Does:** MIME quoted-printable transformation, common in email/legacy data.

#### 3.1.9 Morse Code
- **Does:** Text ↔ Morse code (dots/dashes), with adjustable separator (space/slash).
- **Edge cases:** Unsupported characters flagged individually rather than failing the whole conversion.

---

### 3.2 Hashing Module

#### 3.2.1 Standard Hash Functions (MD5, SHA-1, SHA-256, SHA-384, SHA-512, SHA-3, BLAKE2/3)
- **Does:** Computes hash digest of text or file input.
- **Input:** Text, hex, or file (drag-and-drop).
- **Output:** Hex digest (lowercase/uppercase toggle) + Base64 digest.
- **Edge cases:** Large file performance — stream/chunk the file rather than loading the full digest computation synchronously; show a progress indicator for files >50MB.
- **Implementation:** SHA family via Web Crypto API (`crypto.subtle.digest`); MD5/BLAKE2/3 via `crypto-js`/`blakejs` since Web Crypto excludes them.

#### 3.2.2 CRC32
- **Does:** Computes CRC32 checksum (common for quick integrity checks, not security).
- **Note in UI:** Explicitly label as "not cryptographically secure" since this is a common confusion point.

#### 3.2.3 HMAC Generator
- **Does:** Computes HMAC using a chosen hash algorithm + secret key.
- **Input:** Message, key, algorithm selector (SHA-256 default).
- **Output:** Hex/Base64 HMAC digest.
- **Implementation:** `crypto.subtle.importKey` + `crypto.subtle.sign('HMAC', ...)`.

#### 3.2.4 Password Hash Generator (bcrypt / scrypt / Argon2)
- **Does:** Generates salted password hashes with configurable cost parameters, for testing auth systems.
- **Input:** Password, algorithm, cost factor (rounds/memory/iterations depending on algo), optional manual salt.
- **Output:** Full hash string in standard format (e.g., `$2b$12$...` for bcrypt).
- **Edge cases:** Warn when cost parameters are below recommended minimums (e.g., bcrypt rounds <10).
- **Implementation:** `bcryptjs` (pure JS, client-side), `scrypt-js`, `argon2-browser` (WASM-based).

#### 3.2.5 File Hashing
- **Does:** Drag-and-drop a file, computes one or more hash digests without uploading it anywhere.
- **Output:** Digest values for all selected algorithms, copyable, with file metadata (name, size) shown for reference.

---

### 3.3 Hash Identifier Module

#### 3.3.1 Algorithm Detection
- **Does:** Takes a hash string and identifies likely algorithm(s) based on length, character set, and structural patterns (e.g., presence of `$` delimiters for bcrypt/Argon2 formats).
- **Input:** Raw hash string.
- **Output:** Ranked list of possible algorithms with confidence indicator, since many hash lengths are ambiguous (e.g., 32 hex chars = MD5, NTLM, or MD4 — all equally likely from length alone).
- **Logic detail:**
  - 32 hex chars → MD5 / NTLM / MD4 (list all, note disambiguation requires context)
  - 40 hex chars → SHA-1 / RIPEMD-160
  - 64 hex chars → SHA-256 / SHA3-256 / BLAKE2s
  - `$2a$`/`$2b$`/`$2y$` prefix → bcrypt (high confidence, structured format)
  - `$argon2id$`/`$argon2i$` prefix → Argon2 (high confidence)
  - `$6$` prefix → SHA-512 crypt (Linux `/etc/shadow` format)
- **UX:** Provide a "verify against known plaintext" shortcut linking directly into the Hashing module with the algorithm pre-selected.

---

### 3.4 Encryption / Decryption Module

#### 3.4.1 AES (CBC / GCM / ECB modes)
- **Does:** Symmetric encryption/decryption with user-supplied key and IV/nonce.
- **Input:** Plaintext/ciphertext, key (with key-size validation: 128/192/256-bit), IV (auto-generate option), mode selector.
- **Output:** Ciphertext in hex or Base64; for GCM, also output the authentication tag separately.
- **Edge cases:** ECB mode should display a persistent warning badge ("ECB leaks data patterns — not recommended") since it's included for educational comparison, not real use. Reject key lengths that don't match a valid AES key size.
- **Implementation:** Web Crypto API (`crypto.subtle.encrypt`/`decrypt` with `AES-CBC`/`AES-GCM`); ECB isn't supported by Web Crypto, so use `crypto-js` for that mode specifically, clearly labeled.

#### 3.4.2 DES / 3DES
- **Does:** Legacy symmetric cipher support, for educational/legacy-system interop demos.
- **UI label:** "Legacy — broken/weak, included for compatibility and learning only."
- **Implementation:** `crypto-js`.

#### 3.4.3 RSA Encrypt/Decrypt + Keypair Generator
- **Does:** Generates RSA keypairs (educational key sizes: 512/1024/2048-bit, with a warning on sub-2048 sizes), encrypts/decrypts small payloads, supports PKCS#1 v1.5 and OAEP padding.
- **Input:** Plaintext (size-limited based on key size), public/private key (PEM format) or generate new.
- **Output:** Ciphertext (Base64), generated keypair in PEM format (downloadable).
- **Edge cases:** Validate plaintext doesn't exceed max payload size for chosen key size + padding scheme; show the max size dynamically.
- **Implementation:** Web Crypto API supports RSA-OAEP natively; `node-forge` for PKCS#1 v1.5 since Web Crypto deliberately excludes it for security reasons (educational mode only).

#### 3.4.4 XOR Cipher
- **Does:** XORs input against a repeating key.
- **Input:** Text/hex input, key (text or hex).
- **Output:** XOR result in hex.
- **Special mode — Single-byte XOR brute force:** Tries all 256 possible single-byte keys against the input and scores each result by English-text likelihood (character frequency analysis), surfacing the most probable plaintext first. This is a high-value CTF feature.
- **Implementation:** Pure JS, no library needed.

#### 3.4.5 Vigenère Cipher
- **Does:** Classic polyalphabetic substitution cipher encode/decode.
- **Input:** Text, keyword.
- **Output:** Encoded/decoded text.
- **Edge cases:** Non-alphabetic characters pass through unchanged by default (toggle to strip them).

---

### 3.5 Developer Tools Module

#### 3.5.1 JWT Decoder/Encoder
- **Does:** Decodes JWT header and payload (no verification needed to view), and verifies signature if a secret/public key is supplied. Can also construct/sign a new JWT.
- **Input:** JWT string (decode) or header/payload JSON + secret/key + algorithm (encode).
- **Output:** Formatted JSON for header/payload, signature validity status (✅/❌), expiry status check (flags expired tokens).
- **Edge cases:** Support both HMAC (HS256/384/512) and RSA/ECDSA (RS256/ES256) signing algorithms; warn clearly if `alg: none` is detected (a known JWT vulnerability class) rather than silently accepting it.
- **Implementation:** `jose` library, or hand-rolled decode via `atob` on the three dot-separated segments.

#### 3.5.2 X.509 Certificate Viewer
- **Does:** Parses PEM/DER certificate files and displays structured fields.
- **Input:** Pasted PEM text or uploaded `.crt`/`.pem`/`.der` file.
- **Output:** Subject, Issuer, validity dates (with expired/expiring-soon flags), serial number, public key info, SANs, signature algorithm.
- **Implementation:** `node-forge` or `@peculiar/x509`.

#### 3.5.3 QR Code Generator/Decoder
- **Does:** Generates QR code from text input; decodes QR code from uploaded image.
- **Output:** Downloadable PNG/SVG (generate); decoded text (decode).
- **Implementation:** `qrcode` for generation, `jsQR` (reads from canvas/image data) for decoding.

#### 3.5.4 Diff Checker (Text / Hex)
- **Does:** Side-by-side or inline diff between two text or hex blobs.
- **Output:** Highlighted additions/deletions/changes.
- **Implementation:** `diff` (jsdiff library), with a hex-mode wrapper that diffs byte-pairs.

#### 3.5.5 Regex Tester (Security-Focused)
- **Does:** Standard regex match/replace tester, plus a **ReDoS risk warning** that flags patterns prone to catastrophic backtracking (e.g., nested quantifiers like `(a+)+`).
- **Output:** Match results highlighted in input text, capture groups listed, ReDoS warning badge if risky pattern detected.
- **Implementation:** Native JS regex engine; ReDoS detection via a pattern-based heuristic check (can use `safe-regex` library as a starting point).

---

### 3.6 Analysis Tools Module

#### 3.6.1 Entropy Calculator
- **Does:** Computes Shannon entropy of input data (text/hex/file), useful for spotting compressed/encrypted/random data vs. structured data.
- **Output:** Entropy value (bits/byte), with a simple interpretive scale (e.g., "low / typical text / high — likely compressed or encrypted").
- **Implementation:** Pure JS, standard Shannon entropy formula over byte frequency distribution.

#### 3.6.2 Password Strength Meter
- **Does:** Evaluates password strength beyond naive length/character-class rules — checks against common password patterns, dictionary words, keyboard walks, predictable substitutions.
- **Output:** Strength score, estimated crack time, specific feedback (e.g., "this is a common password with numbers appended").
- **Implementation:** `zxcvbn` (or the lighter `zxcvbn-ts`) — this is the de facto standard for realistic password strength estimation.

#### 3.6.3 String Extractor
- **Does:** Pulls printable ASCII/Unicode strings from a pasted binary/hex blob (like the Unix `strings` command).
- **Input:** Hex or raw binary (file upload).
- **Output:** List of extracted strings, with a minimum-length filter control.
- **Implementation:** Pure JS — scan byte array for runs of printable characters above a threshold length.

#### 3.6.4 Frequency Analysis
- **Does:** Character frequency distribution chart for input text — the classic tool for cracking substitution/Caesar ciphers.
- **Output:** Bar chart of letter frequencies vs. standard English letter-frequency reference overlay, to visually spot the shift.
- **Implementation:** Pure JS computation + a lightweight chart library (`recharts` or `chart.js`).

---

### 3.7 Network/Recon-Lite Module (backend-dependent, scoped carefully)

#### 3.7.1 CIDR / Subnet Calculator
- **Does:** Given an IP + CIDR notation, computes network address, broadcast address, usable host range, subnet mask.
- **Implementation:** Pure JS, no backend needed.

#### 3.7.2 DNS Lookup
- **Does:** Resolves A/AAAA/MX/TXT/NS records for a domain.
- **Backend need:** Yes — browsers can't do raw DNS queries. Proxy through a backend endpoint calling a DNS-over-HTTPS resolver (e.g., Cloudflare's `1.1.1.1/dns-query` API) — this can actually be called directly client-side via `fetch`, avoiding a custom backend entirely.
- **Implementation note:** Use DoH JSON API directly from the frontend — no custom backend required for this one.

#### 3.7.3 WHOIS Lookup
- **Does:** Domain registration lookup.
- **Backend need:** Yes — WHOIS protocol isn't accessible from browser JS (no CORS-friendly public API consistently). Requires the lightweight backend proxy.
- **Implementation:** Backend calls a WHOIS library/service, returns parsed JSON to frontend; no logging of queried domains beyond standard access logs.

#### 3.7.4 User-Agent Parser
- **Does:** Parses a UA string into browser, OS, device type.
- **Implementation:** `ua-parser-js`, pure client-side.

---

## 4. Cross-Cutting Features

### 4.1 Operation Pipeline / Chaining (Stretch Goal, Architected for from Day One)
- **Does:** Lets users stack multiple operations in sequence (e.g., Base64 Decode → XOR Decrypt → UTF-8 Output), with each step's output feeding the next step's input.
- **UI:** Drag-and-drop ordered list of operations, each with its own collapsible parameter panel; live preview of output at each stage.
- **Implementation:** Enabled by the pure-function operation registry described in §2.3 — the pipeline runner is just a `reduce()` over the operation list.

### 4.2 Recipe Save/Share
- **Does:** Encodes the current operation chain (not the input/output data) into the URL as a query parameter, so users can share a "recipe" link.
- **Implementation:** Serialize operation list + params as JSON, compress (e.g., `lz-string`), encode into URL. No backend storage required for this version; optional backend KV store only if recipe complexity exceeds reasonable URL length.

### 4.3 Input/Output Swap
- **Does:** One-click button to move the current output into the input field, for quick iterative decoding (common in CTF workflows).

### 4.4 Format Auto-Detection
- **Does:** Inspects pasted input and suggests likely format/operations (e.g., detects Base64 charset, JWT's three-dot-segment structure, hex string patterns) and surfaces a "Did you mean...?" suggestion.

### 4.5 Dark Mode / Theme
- **Does:** Dark mode as default (matches target audience expectation), with light mode toggle. Monospace font for all input/output panes.

### 4.6 Copy/Download Output
- **Does:** Every output pane has copy-to-clipboard and download-as-file buttons.

### 4.7 Downloadable Offline / Local Build (CyberChef-style)
- **Does:** Provides a "Download App" button on the site that produces a **single self-contained HTML file** (or a small zip) the user can save and run entirely offline — no server, no internet connection, just double-click and open in a browser. This is the single biggest trust feature for a security tool: practitioners regularly need to use this kind of utility on air-gapped machines, in client environments with no internet access, or simply don't want sensitive input ever touching a network at all, even hypothetically.
- **Why this matters for this app specifically:** since every operation in §2.3 is already a pure client-side function with no backend dependency (except the optional WHOIS/DNS tools in §3.7, which must be excluded or stubbed out in the offline build), this app is unusually well-suited to ship as a fully offline artifact compared to typical web apps.

#### 4.7.1 Requirements
- **Single-file output:** All JS, CSS, fonts, and icons inlined into one `.html` file — no external requests of any kind once loaded (matches CyberChef's actual distribution model).
- **Feature parity minus network tools:** Everything in §3.1–3.6 and §4.1–4.6 must work fully offline. Network-dependent tools (§3.7.2 DNS, §3.7.3 WHOIS) must be **conditionally hidden or clearly disabled** in the offline build with a tooltip explaining why ("requires internet connection — not available in offline build").
- **Versioned releases:** Each downloadable build is tagged with a version number and build date, shown in the UI footer, so users on air-gapped systems know how stale their copy is and can compare against the latest GitHub release.
- **No phone-home behavior:** The offline build must not attempt update checks, analytics, telemetry, or any network call on load — verify via CSP (`default-src 'none'`) and a manual network-tab check before each release.
- **Integrity verification:** Publish a SHA-256 checksum (and ideally a GPG signature) alongside each downloadable build so users can verify the file wasn't tampered with before running it on a sensitive machine — a real expectation in this tool's user base.

#### 4.7.2 Implementation Approach
- **Build tooling:** Use `vite-plugin-singlefile` (or equivalent) added as a second Vite build target alongside the normal multi-file production build. This inlines all JS/CSS into one HTML file with no code changes needed to the app itself.
- **Two build outputs from one codebase:**
  - `npm run build` → standard hosted multi-file build (for the live website)
  - `npm run build:offline` → single-file build with network-tool routes excluded via a build-time flag (e.g., `import.meta.env.VITE_OFFLINE=true` conditionally hiding §3.7.2/3.7.3 from the router and nav)
- **Distribution:**
  - Host the offline `.html` file as a downloadable asset directly from the site (e.g., `/downloads/cybertoolkit-v1.2.0-offline.html`)
  - Also publish it as a GitHub Releases asset, so technically-minded users can verify provenance via the repo's commit history and release tags rather than trusting the download link alone
- **Size consideration:** Inlining libraries like `node-forge`, `crypto-js`, and `argon2-browser` (WASM) into one file can get large (several MB). This is acceptable for this use case (a one-time download, not a page users reload often) but worth monitoring — consider lazy-loading rarely-used heavy modules (e.g., Argon2 WASM) as inlined-but-deferred `<script>` blocks so initial parse time stays reasonable.
- **Testing requirement:** Before each release, the offline build must be tested by opening the file directly via `file://` protocol (not `localhost`) with network access fully disabled at the OS level, since some browser APIs behave differently under `file://` (e.g., certain Web Crypto and clipboard permissions) than under `http://`.

#### 4.7.3 Edge Cases
- `crypto.subtle` (Web Crypto API) requires a **secure context** — this is satisfied under `file://` in all major browsers, but should be explicitly verified per-browser (Chrome, Firefox, Safari, Edge) since this is the app's core dependency and a silent failure here would break most of the tool.
- Clipboard API (`navigator.clipboard`) may have restricted permissions under `file://` in some browsers — provide a manual "select all to copy" fallback in the output pane if the Clipboard API call fails.
- File drag-and-drop (for file hashing, cert viewing) must be re-verified under `file://` since some browsers sandbox local file handling differently than served content.

---

## 5. Build Phases

| Phase | Scope | Backend needed? |
|---|---|---|
| **Phase 1 — MVP** | Encoding/decoding (3.1), Hashing (3.2), Hash Identifier (3.3) | No |
| **Phase 2** | Encryption/decryption (3.4) | No |
| **Phase 3** | Analysis tools (3.6) | No |
| **Phase 4** | Pipeline/chaining (4.1), Recipe sharing (4.2) | No |
| **Phase 5** | Dev tools (3.5) | No |
| **Phase 6** | Network tools (3.7) | Yes (WHOIS only; DNS can stay client-side via DoH) |
| **Phase 7** | Offline/local downloadable build (4.7) | No — should be added *after* Phase 6 so network tools exist to be explicitly excluded, but can be pulled earlier since the rest of the app is already offline-capable by design |

---

## 6. Engineering Considerations (Critical, Non-Functional Requirements)

These are cross-cutting technical requirements that aren't user-facing "features" but are critical to the tool actually being correct, safe, and usable in practice. They should be treated as build blockers for the relevant phases, not nice-to-haves.

### 6.1 Web Workers for Heavy Operations
- **Problem:** Several operations are CPU-intensive enough to freeze the main thread, which is especially bad in a single-page app where freezing the thread locks the entire UI, not just one panel.
- **Operations requiring Web Worker offload:**
  - Argon2 password hashing (§3.2.4) — WASM-based, can take seconds at realistic cost parameters
  - Large file hashing (§3.2.5) — files in the hundreds of MB range
  - RSA keypair generation (§3.4.3) — especially at 2048+ bit sizes
  - Single-byte XOR brute force (§3.4.4) and any future multi-byte brute-force additions
  - Entropy/frequency analysis (§3.6.1, §3.6.4) on large inputs
- **Requirement:** Any operation expected to take >100ms on typical input must run in a dedicated Web Worker, with the main thread showing a non-blocking progress indicator and a cancel button.
- **Implementation note:** Structure `/operations` functions to be worker-compatible from the start (no direct DOM access inside operation logic — already satisfied by the pure-function design in §2.3), so wiring them into a worker pool later doesn't require rewriting operation logic, only the calling layer.

### 6.2 Correctness Testing — Cryptographic Test Vectors
- **Problem:** For a tool whose entire value proposition is trustworthy crypto output, a silently incorrect hash or cipher implementation is a worse failure mode than the app not working at all — users may unknowingly rely on wrong output for security-relevant decisions (e.g., verifying a file integrity hash, or confirming a JWT signature).
- **Requirement:** Every cryptographic and encoding operation must be validated against published, authoritative test vectors before being marked production-ready:
  - **Hashing:** NIST CAVP test vectors for SHA-1/2/3; published MD5/CRC32 test vectors
  - **AES:** NIST AES test vectors (FIPS-197 / SP 800-38A for CBC/GCM modes)
  - **HMAC:** RFC 2104 / RFC 4231 test vectors
  - **RSA:** NIST CAVP RSA test vectors, including known keypairs with known ciphertext for fixed padding schemes
  - **bcrypt/scrypt/Argon2:** reference implementation test vectors from each algorithm's RFC/spec
  - **Base64/Base32/Hex etc.:** RFC 4648 test vectors
  - **JWT:** RFC 7519 example tokens with known signatures
- **Process:** Maintain a `/tests/vectors` directory with one test file per operation, run in CI on every commit. No operation ships to production without a passing vector test. This is the single highest-leverage trust-building step for the whole project.

### 6.3 Output Sanitization (XSS Prevention)
- **Problem:** Several features render arbitrary user-supplied or decoded content directly into the UI — HTML entity decoder (§3.1.5), regex tester match highlighting (§3.5.5), string extractor results (§3.6.3), and decoded JWT/cert fields (§3.5.1, §3.5.2). If any decoded content is inserted via `innerHTML` or `dangerouslySetInnerHTML` instead of safe text rendering, the tool itself becomes a self-XSS vector — a user pastes in attacker-controlled data (e.g., a malicious JWT payload or HTML-entity-encoded payload) and it executes in their own browser context.
- **Requirement (hard rule, no exceptions):** All output rendering uses safe text insertion (React's default text-node rendering, or explicit `textContent`, never raw HTML injection) regardless of content source. The one legitimate exception is the HTML entity *encode* direction showing a "preview" of rendered HTML — if this is ever offered, it must run inside a sandboxed `<iframe>` with `sandbox` attribute and no `allow-scripts`, never inline in the main DOM.
- **Additional hardening:** Apply a strict Content Security Policy (`script-src 'self'`, no `unsafe-inline`, no `unsafe-eval`) site-wide, which also acts as a defense-in-depth backstop if a sanitization bug ever slips through review.

### 6.4 Browser & Runtime Compatibility Matrix
- **Problem:** Core dependencies (Web Crypto API, native `BigInt`, WASM for Argon2) don't have fully uniform support across all browser versions, and this matters more than usual here because the offline build (§4.7) may run on locked-down or outdated corporate/air-gapped machines where "just try a different browser" isn't a realistic fallback.
- **Requirement:** Define and publish a minimum supported browser list before launch — recommended floor: last 2 major versions of Chrome, Firefox, Edge, and Safari, all of which have stable Web Crypto, BigInt, and WASM support as of 2026.
- **Testing requirement:** Run the full test suite (§6.2) and a manual smoke test pass against each browser in the support matrix before every release, with extra attention to the offline `.html` build opened via `file://` protocol (per §4.7.2), since secure-context and permission behavior can differ from `https://`-served content even within the same browser version.
- **Graceful degradation:** If a required API (e.g., `crypto.subtle`) is unavailable, show a clear in-app banner naming the missing capability and the minimum browser version needed, rather than letting individual tools fail silently or throw unhandled errors.

### 6.5 Licensing
- **Problem:** No project license has been chosen yet, and the dependency list in §2.2 hasn't been audited for license compatibility. This matters in two directions: (1) what license governs the project itself, and (2) whether any bundled dependency imposes obligations (e.g., copyleft) that conflict with how the project intends to distribute the offline build in §4.7.
- **Decision: MIT or Apache 2.0 for the project itself.** Apache 2.0 is the more defensible default for a security tool specifically, since it includes an explicit patent grant — relevant given the crypto/security subject matter — and matches CyberChef's own licensing choice, which is a reasonable precedent for this category of tool.
- **Dependency audit requirement before each release:**
  - `crypto-js` — MIT, no issue
  - `node-forge` — BSD-3-Clause / GPL dual-licensed — **use under the BSD terms explicitly**, not GPL, to avoid copyleft obligations propagating to the project
  - `jose` — MIT, no issue
  - `qrcode` / `jsQR` — MIT/Apache, no issue
  - `bcryptjs` — MIT, no issue
  - `argon2-browser` — verify license at integration time (varies by WASM build source); confirm it isn't GPL-bound before shipping in the offline single-file build, since that's the distribution mode most likely to trigger copyleft "distribution" obligations
  - `zxcvbn` (or `zxcvbn-ts`) — MIT, no issue
- **Process:** Run an automated license-checker (`license-checker` npm package or similar) in CI, failing the build if any new dependency introduces a GPL/AGPL/copyleft license not already reviewed and explicitly allow-listed.
- **Attribution:** Publish a `THIRD_PARTY_NOTICES.md` listing all bundled library licenses, especially important for the offline single-file build (§4.7) since that file is the actual distributed artifact containing all the bundled code.

### 6.6 Accessibility (a11y)
- **Problem:** No keyboard navigation or screen reader requirements were specified, despite this audience relying heavily on keyboard-driven workflows (the recipe pipeline in §4.1, rapid tool-switching, copy/paste-heavy operations). This is a real usability gap for this specific user base, not just a generic compliance checkbox.
- **Requirements:**
  - **Full keyboard operability:** every interactive element (operation selector, parameter inputs, pipeline drag-and-drop reordering, copy/download buttons) must be reachable and operable via keyboard alone — `Tab`/`Shift+Tab` navigation, `Enter`/`Space` activation, and arrow-key reordering as a keyboard-accessible alternative to drag-and-drop in the pipeline builder (§4.1).
  - **Screen reader support:** semantic HTML and ARIA labels on all custom components (especially the pipeline builder and the operation registry dropdown, which are the least "standard HTML" parts of the UI). Live regions (`aria-live="polite"`) on output panes so screen reader users are notified when transformation output updates, since output is live-updating without an explicit submit action (per §1.3's "instant feedback" principle) — this needs an accessible equivalent for non-visual use.
  - **Color contrast:** dark mode (default per §4.5) and light mode both meet WCAG 2.1 AA contrast ratios (4.5:1 for normal text), checked explicitly since dark-themed developer-tool UIs commonly under-contrast secondary/muted text.
  - **Focus indicators:** visible focus outlines on all interactive elements — don't rely on browser defaults alone, since many CSS resets accidentally strip them, and don't suppress them for aesthetic reasons.
  - **Reduced motion:** respect `prefers-reduced-motion` for any pipeline drag animations or transition effects.
- **Target standard:** WCAG 2.1 Level AA as the baseline bar, tested with at least one screen reader (NVDA or VoiceOver) and full keyboard-only pass before each major release.

### 6.7 Backend Abuse Prevention
- **Problem:** The WHOIS/DNS proxy (§3.7.2–3.7.3) is the one piece of backend infrastructure in this project, and as currently specified it has no rate-limiting or abuse-prevention controls. An unprotected proxy endpoint is a known target for being hammered by automated traffic or repurposed as a free open relay/scanning proxy by unrelated third parties, which creates cost, abuse, and potential blocklisting exposure for the hosting domain.
- **Requirements:**
  - **Rate limiting:** per-IP rate limit on the proxy endpoints (e.g., a sliding window limit such as 20 requests/minute per IP), returning HTTP 429 with a `Retry-After` header when exceeded.
  - **No open-ended query passthrough:** validate and constrain inputs server-side (e.g., reject obviously malformed domains, enforce a max query length) rather than passing raw user input directly into the WHOIS/DNS client library, which also reduces injection-style risk in the backend.
  - **Timeout enforcement:** hard timeout (e.g., 5s) on upstream WHOIS/DNS calls so a slow or unresponsive upstream can't tie up backend resources.
  - **No request logging of query content beyond ephemeral access logs** (already specified in §2.4 and §7.2) — abuse detection should rely on rate/volume patterns, not content inspection, to stay consistent with the project's privacy posture.
  - **Consider a CAPTCHA or proof-of-work challenge** only if rate limiting alone proves insufficient in practice — avoid adding this by default, since it adds friction for the legitimate use case and isn't justified until real abuse is observed.
- **Scope reminder:** Since DNS lookups can be done via direct client-side DoH calls (per §3.7.2's implementation note), only the WHOIS endpoint strictly requires this backend hardening — keep the backend surface area as small as possible.

---

## 7. Scoping Decisions

These were previously open questions — resolved below with rationale, so they're locked in for the build rather than left ambiguous.

### 7.1 User Accounts / Saved Recipe History
**Decision: No accounts. Stay fully anonymous and stateless for v1.**
- **Rationale:** This is consistent with the core privacy promise in §1.3 ("no input/output data sent to a server unless unavoidable"). Adding accounts means adding a database, auth flow, password storage, session management, and — most importantly — a reason for users to second-guess whether their pasted secrets/keys are being associated with an identity. For a tool whose target audience is security-conscious by definition, that trade-off isn't worth it.
- **What replaces accounts:** The recipe-sharing mechanism in §4.2 already covers the "save my workflow" need without identity — operation chains are encoded directly into a shareable URL, no login required.
- **Revisit condition:** If usage data later shows strong demand for persistent recipe libraries across sessions/devices, the lowest-risk path is **local-only persistence** (browser `IndexedDB`, not a server) before ever introducing server-side accounts. This preserves the stateless-server property even while adding personalization.

### 7.2 Compliance / Export Control
**Decision: Add an explicit export-control disclaimer; no code changes required, but it affects distribution practices.**
- **Background:** Publicly distributing software containing encryption functionality can fall under export control regimes in some jurisdictions — most notably the U.S. Export Administration Regulations (EAR). In practice, **open-source, publicly-available encryption software is generally treated as exempt** under both EAR (the "publicly available" / open-source carve-out, formalized after the 2021 EAR updates) and the U.S. mass-market software exception, provided the source is genuinely public (e.g., on GitHub) and not distributed to embargoed countries or restricted parties.
- **Practical requirements for this project:**
  - Keep the source code public (GitHub) — this is what qualifies for the open-source exemption in most relevant jurisdictions, and is already the assumed distribution model for the offline build in §4.7.
  - Add a brief **NOTICE / EXPORT_COMPLIANCE.md** file to the repo stating the software includes open-source encryption functionality and is distributed publicly, citing the relevant exemption basis.
  - Do not knowingly distribute to, or host download infrastructure that specifically targets, sanctioned/embargoed jurisdictions or denied parties lists.
  - This is **informational scoping, not legal advice** — if this project is ever distributed commercially, bundled into a paid product, or hosted by an organization with existing export-control obligations, get an actual legal/export-control review before launch. The guidance above only describes the general open-source exemption pathway, not a guarantee of compliance for every use case.
- **Other compliance notes:**
  - No GDPR/CCPA data-processing obligations arise from the core tool itself, since v1 is stateless with no accounts (per §7.1) and no logging of user input server-side (per §2.4).
  - If the WHOIS/DNS proxy (§3.7.2–3.7.3) is added, standard web server access logs (IP, timestamp, requested domain) should be retained for the shortest practical period and disclosed in a short privacy note, since that's the one place real network requests touch a server you control.

### 7.3 Target Browser Support Floor
**Decision: Confirmed — no IE11 or other legacy browser support. Modern evergreen browsers only.**
- This is already specified concretely in §6.4: last 2 major versions of Chrome, Firefox, Edge, and Safari.
- **Explicit confirmation on IE11:** IE11 is excluded and out of scope entirely — it lacks Web Crypto API support, native `BigInt`, ES modules, and WASM in any usable form, all of which are load-bearing dependencies for this app (§2.2). Supporting it would mean either dropping core features or maintaining a parallel polyfill-heavy codepath for a browser that reached end-of-support from Microsoft in 2022. Not a reasonable trade-off for a security tool aimed at a technical audience.
- **Mobile browsers:** Treated as supported-but-secondary — the tool should be responsive and functional on mobile Safari/Chrome, but the primary design target is desktop, since the core workflows (pasting large blobs, multi-step pipelines, file drag-and-drop) are inherently desktop-oriented tasks.

---

## 8. Remaining Open Questions
- None outstanding from initial scoping. Future open questions should be appended here as the build progresses.
