# Requirements — Base64 / Base64URL Encode-Decode

Pulled from `docs/REQUIREMENTS.md` §3.1.1. This file should only ever contain the slice relevant to this one feature — link back to the main doc, don't duplicate it wholesale.

## What it does
Encodes text or binary input to Base64 (standard or URL-safe variant); decodes Base64 back to text/hex/binary view.

## Inputs
- Text
- Hex string
- Uploaded file (client-side only — see `agent_docs/security_rules.md`, never uploaded anywhere)

## Outputs
- Encode: Base64 string (standard or URL-safe, user-selectable)
- Decode: raw bytes shown as text and hex side-by-side

## Edge cases / validation
- Invalid Base64 padding → show a clear error message; offer an auto-fix toggle (add `=` padding) rather than silently failing
- Auto-detect and offer to switch between URL-safe and standard variant if decode fails under the selected variant

## Implementation note
Native `btoa`/`atob` mishandle UTF-8/binary input — use `TextEncoder`/`TextDecoder` plus manual byte-array conversion instead. See `docs/ARCHITECTURE.md` for the operations pattern this must follow (pure function, registered in `registry.js`).

## Test vectors required
RFC 4648 Base64 test vectors — see `agent_docs/testing.md`.
