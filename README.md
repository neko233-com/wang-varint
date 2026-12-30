# wang-varint

English | [简体中文](README-CN.md)

LEB128 unsigned varint and ZigZag signed varint over hex byte windows, built on `wang-bytes`.

## API

- `EncodeUnsigned(uint64) -> string`, `DecodeUnsigned(hex, bytePos) -> UnsignedVarintResult` (`Value:uint64`, `Ok`, `Next`, `Error`).
- `ZigZagEncode(int64) -> uint64`, `ZigZagDecode(uint64) -> int64`.
- `EncodeSigned(int64) -> string`, `DecodeSigned(hex, bytePos) -> VarintResult` (`Value:int64`).
- Version 0.2 changes the unsigned/result API to the actual uint64 wire domain, including UINT64_MAX and both signed64 extrema. Use a checked nonnegative cast when migrating an old signed input.
- Canonical shortest encoding only, maximum ten bytes and tenth byte ≤1. Reject negative/beyond-end offsets, odd hex length, malformed consumed bytes, truncation, overflow and overlong zero groups. On error `Next` remains the original cursor and `Value=0`; do not read it without `Ok`. Offset at end is truncated. Trailing unconsumed bytes are not validated; the cursor decoder does not rescan the entire stream.

## Dependency example

```toml
[dependencies]
ByteCodec = { git = "https://github.com/neko233-com/wang-bytes", branch = "main" }
Varint = { git = "https://github.com/neko233-com/wang-varint", branch = "main" }
```

## Test

```bash
CWANG=0 wang test tests/Varint.test.wang
CWANG=0 wang test --native tests/Varint.test.wang
```

Canonical dependency imports are exact `Varint` and `ByteCodec`; retain a reviewed lock pinned to ByteCodec `e5fda831df8bcdfb8f518cdf58fb2223ad042fce`. Package distribution identity unchanged, version 0.2.0 on main; older tags unchanged. Actual Mac primary CWANG=0 b7c9c8a64b3e59d69c2d40139d49d520bb4056db38e4ac94c7d5b29cd414964b: strict package and test source, 3/3 VM tests. No new native/platform proof.
