# wang-varint

[English](README.md) | 简体中文

基于 `wang-bytes` 的 LEB128 无符号变长整数与 ZigZag 有符号变长整数编解码（十六进制字节窗口）。

## API

- `EncodeUnsigned(uint64) -> string`、`DecodeUnsigned(hex, bytePos) -> UnsignedVarintResult`（`Value:uint64`）。
- `ZigZagEncode(int64) -> uint64`、`ZigZagDecode(uint64) -> int64`；有符号接口返回 `VarintResult`（`Value:int64`）。
- 0.2 更正无符号 API，完整支持 uint64 及 int64 极值；旧有符号输入需先验证非负再转换。只接受最短 LEB128，最多10字节、第10字节≤1。拒绝负/越界偏移、奇数长度、已消费的非法十六进制、截断、溢出及非规范编码；失败 Next 保持原始游标，Value=0，必须先检查 Ok。未消费后缀不验证。

## 依赖示例

```toml
[dependencies]
ByteCodec = { git = "https://github.com/neko233-com/wang-bytes", branch = "main" }
Varint = { git = "https://github.com/neko233-com/wang-varint", branch = "main" }
```

## 测试

```bash
CWANG=0 wang test tests/Varint.test.wang
CWANG=0 wang test --native tests/Varint.test.wang
```

规范导入名为 `Varint` 与 `ByteCodec`；锁定已验证依赖 e5fda831df8bcdfb8f518cdf58fb2223ad042fce。发行包身份不变，main 版本 0.2.0；旧标签未修改。实际 Mac CWANG=0 b7c9 编译器严格检查和 3/3 VM 测试通过，未新增原生或跨平台证明。
