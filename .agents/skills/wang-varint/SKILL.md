---
name: wang-varint
description: "Encode and decode LEB128/ZigZag varints over Wang hex windows."
---

<!-- wang-library-agent-skill:v1 -->
# wang-varint

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-varint`, manifest version `0.2.0`, entry `src/Varint.wang`.
- Source revision: `0fda53842889b16ff6cd7f33fadef26ba52b81b6` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency alias: ByteCodec (exact reviewed lock e5fda831df8bcdfb8f518cdf58fb2223ad042fce). Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Varint.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Varint = { git = "https://github.com/neko233-com/wang-varint", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Varint;`. Do not silently update an existing lock.

## Choose the API

- `EncodeUnsigned(uint64) -> string`, `DecodeUnsigned(hex, bytePos) -> UnsignedVarintResult` (`Value:uint64`, `Ok`, `Next`, `Error`).
- `ZigZagEncode(int64) -> uint64`, `ZigZagDecode(uint64) -> int64`.
- `EncodeSigned(int64) -> string`, `DecodeSigned(hex, bytePos) -> VarintResult` (`Value:int64`).
- Version 0.2 changes the unsigned/result API to the actual uint64 wire domain, including UINT64_MAX and both signed64 extrema. Use a checked nonnegative cast when migrating an old signed input.
- Canonical shortest encoding only, maximum ten bytes and tenth byte ≤1. Reject negative/beyond-end offsets, odd hex length, malformed consumed bytes, truncation, overflow and overlong zero groups. On error `Next` remains the original cursor and `Value=0`; do not read it without `Ok`. Offset at end is truncated. Trailing unconsumed bytes are not validated; the cursor decoder does not rescan the entire stream.

## Boundaries

- No cryptographic guarantees or legacy lowercase import fallback.

## Local validation

- Start with `CWANG=0 wang check .`; run only the affected existing test group(s): `tests/Varint.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Varint.test.wang --strict -j 1` and `CWANG=0 wang test tests/Varint.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Actual version 0.2 source SHA256 `f9247a4e806f0df1749bac8047be48d15cf5eef41eba1af1f7bb774d20be128d`, exact compiler b7c9c8a64b3e59d69c2d40139d49d520bb4056db38e4ac94c7d5b29cd414964b; strict root+test and primary VM3/3 (old vectors and new boundaries). Earlier source revision above is historical catalog provenance; do not treat it as this result.
