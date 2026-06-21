# Code Conventions

## Operations (`/src/operations/**`)
- Every operation is a **pure function**: `(input, params) => output`. No DOM access, no side effects, no `console.log` left in committed code.
- Each operation file exports a default function plus a metadata object registered in `registry.js`:
  ```js
  export const meta = {
    id: 'base64-encode',
    category: 'encoding',
    label: 'Base64 Encode',
    inputType: 'text',
    outputType: 'text',
    params: [] // param schema if any (e.g., key, mode, shift)
  };
  ```
- One operation per file. Don't bundle encode+decode into a single function with a mode flag if they're conceptually distinct — keep `base64Encode.js` and `base64Decode.js` separate, both registered.

## Naming
- Files: `camelCase.js` for operation logic, `PascalCase.jsx` for React components.
- Operation `id` values in the registry: `kebab-case`, prefixed by category where ambiguous (`aes-encrypt`, not just `encrypt`).

## Error handling
- Operations should throw a typed error (e.g., `new OperationError('Invalid Base64 padding')`) rather than returning `null`/`undefined` on bad input — the UI layer catches and displays this, never silently swallows it.

## Output rendering — hard rule
- Never use `innerHTML` or `dangerouslySetInnerHTML` for operation output. React's default text-node rendering only. See `security_rules.md`.

## Heavy operations
- Anything expected to take >100ms on typical input (Argon2, large file hashing, RSA keygen, brute-force XOR) must be written so it can run inside a Web Worker without modification — keep DOM/UI concerns entirely out of the operation function itself.

## Comments
- Don't restate what the code does. Comment *why* a non-obvious choice was made (e.g., why a specific padding scheme, why a manual byte-array conversion instead of `btoa`/`atob`).
