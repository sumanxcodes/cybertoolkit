# Plan — Base64 / Base64URL Encode-Decode

> This file is drafted by the agent and reviewed/approved by the human BEFORE implementation starts. Leave it empty until you actually begin this feature — this is a template showing the expected shape.

## Approach
We will implement Base64 encode and decode as pure functions operating on byte arrays (`Uint8Array`). Native browser functions like `btoa()` and `atob()` are not suitable because they operate on Latin1 strings and throw errors when encountering characters outside that range (like UTF-8 emojis or certain binary sequences). 

To solve this:
1. **Encode**: We will convert textual input into a `Uint8Array` using `TextEncoder` (or accept raw `Uint8Array`s directly for files). We then process the bytes in 3-byte chunks, mapping them to 4 Base64 characters.
2. **Decode**: We parse the Base64 string back into a `Uint8Array`. For text viewing, we use `TextDecoder` to interpret the bytes as UTF-8 safely.
3. **URL-Safe Variant**: We will pass a parameter to dictate the alphabet used (swapping `+` and `/` for `-` and `_`, and optionally omitting `=` padding).
4. **Padding Auto-fix**: When decoding, if the string length is not a multiple of 4, we will append `=` as an auto-fix step before throwing an error.

## Files to create/modify
- `/src/operations/encoding/base64Encode.js` — new pure function for encoding
- `/src/operations/encoding/base64Decode.js` — new pure function for decoding
- `/src/operations/registry.js` — modify to register the two new operations
- `/tests/vectors/base64.test.js` — new, containing RFC 4648 test vectors

## Open questions for the human
- Do you prefer separating the operations into `base64Encode.js` and `base64Decode.js`, or keeping them together in a single `base64.js` module? The plan assumes splitting them to keep the file structure modular, matching the example in the template.

## Concepts worth explaining (for the learning log)
- **Why `btoa()` is fragile:** JavaScript strings are stored as UTF-16, but Base64 is an encoding over raw bytes. `btoa()` blindly treats each JS character code as a raw byte, meaning any character code > 255 (most non-English characters) causes a crash.
- **URL-safe Base64:** Why do we need a second variant? Standard Base64 uses `+` (which means space in query strings) and `/` (which acts as a path separator). Swapping them to `-` and `_` avoids breaking URLs when passing encoded data.
