---
name: wang-varint
description: "Encode and decode LEB128/ZigZag varints over Wang hex windows."
---

<!-- wang-library-agent-skill:v1 -->
# wang-varint

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-varint`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `0fda53842889b16ff6cd7f33fadef26ba52b81b6` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: bytes. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `varint = { git = "https://github.com/neko233-com/wang-varint", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import varint;`. Do not silently update an existing lock.

## Choose the API

`EncodeUnsigned`, `DecodeUnsigned`, `EncodeSigned`, `DecodeSigned`, `ZigZagEncode`

- Use exact signed/unsigned API and check Result.Ok/Error/Next before consuming subsequent field.

## Boundaries

- Legacy API integer limits must be respected; not full-width arbitrary integer or schema codec.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Varint.test.wang`.
- Example from repo root: `wang test tests/Varint.test.wang --strict -j 1` and `wang test tests/Varint.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
