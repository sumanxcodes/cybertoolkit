# Testing — Test Vector Requirement

Reference: `docs/REQUIREMENTS.md` §6.2. This is a hard gate, not a nice-to-have — a silently wrong hash/cipher implementation is worse than the feature not existing.

## Rule
No cryptographic or encoding operation is marked "done" in `PROGRESS.md` until it has a passing test file in `/tests/vectors/` using **published, authoritative test vectors** — not self-generated examples.

## Where to get vectors, per operation type
| Operation type | Source |
|---|---|
| SHA-1/2/3 hashing | NIST CAVP test vectors |
| MD5 / CRC32 | Published reference test vectors (RFC 1321 for MD5) |
| AES (CBC/GCM) | NIST FIPS-197 / SP 800-38A test vectors |
| HMAC | RFC 2104 / RFC 4231 |
| RSA | NIST CAVP RSA test vectors (known keypair + known ciphertext) |
| bcrypt / scrypt / Argon2 | Reference implementation test vectors from each algorithm's own RFC/spec |
| Base64 / Base32 / Hex | RFC 4648 test vectors |
| JWT | RFC 7519 example tokens with known signatures |

## Test file format
One file per operation in `/tests/vectors/`, named to match the operation id (e.g., `aes-encrypt.test.js`). Each test:
1. States the vector source (URL or RFC/spec number) in a comment at the top of the file.
2. Runs the operation against known input.
3. Asserts exact match against the known expected output.

## Process
- Run the full vector suite in CI on every commit.
- When implementing a new operation, write the test file **before or alongside** the implementation, not after — this also doubles as a spec for what "correct" looks like while you're learning the algorithm.
- When recording results in `specs/<feature>/validation.md`, paste the actual test runner output (pass/fail + values), not a summary claim.
