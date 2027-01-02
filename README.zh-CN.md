# can

纯 [Lin](https://github.com/linlang-dev/lin) 实现的 CAN 2.0A（11 位）、CAN 2.0B（29 位）与 CAN-FD（`0..64 B`）帧编解码库，内置零堆分配 `@NoGC` 信号位操作核（支持 **Intel `@1`** 与 **Motorola `@0`**）以及 Vector DBC（`BO_`/`SG_`）文本解析器。

[English README](README.md)

## 核心特性

- **零依赖纯 Lin**：不含任何 FFI、`unsafe`、操作系统或 IO 依赖。
- **`@NoGC` 帧与信号核心**：`src/frame.lin` 与 `src/signal.lin` 标注 `@file:NoGC`，热路径实测 `0 B/op`、`0 allocs/op`。
- **完整 CAN 2.0A / 2.0B / CAN-FD 支持**：精确 `DlcToLen` / `LenToDlc`（`0..15 ↔ 0..64 B`）、ID 与载荷长度校验，以及定长 8 字节头 + 载荷线格式编解码（`EncodeCanFrame` / `DecodeCanFrame`）。
- **Intel（`@1`）与 Motorola（`@0`）位打包**：按字节分块的高效 `ExtractSignalRaw` / `InsertSignalRaw`（支持 `1..64` 位宽、有符号二补码与无符号），以及物理值双向换算（`RawToPhysical` / `PhysicalToRaw`）。
- **扁平 Arena DBC 解析器**：`DbcFile` 将所有 `DbcSignal` 连续平铺存储并维护 O(1) 帧 ID 索引，内置分配前 `CanLimits` 预算检查，兼容 LF / CRLF 行尾，语法错误携带 1-based 行号。

## 快速上手

```lin
import can

let dbcSrc = "BO_ 256 EngineData: 8 ECM\n" +
	" SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16383.75] \"rpm\" ABS\n" +
	" SG_ CoolantTemp : 39|8@0- (1,-40) [-168|87] \"deg C\" ABS\n"

let dbc = match can.ParseDbc(dbcSrc) {
	.Ok(d) => d
	.Err(e) => panic(e.ToString())
}

var frame = match dbc.NewFrameForMessage(256u32, false) {
	.Ok(f) => f
	.Err(e) => panic(e.ToString())
}

let _ = dbc.EncodeSignal(256u32, false, "EngineSpeed", 3456.25, var frame)
let _ = dbc.EncodeSignal(256u32, false, "CoolantTemp", -12.0, var frame)

match dbc.DecodeFrame(frame) {
	.Ok(signals) => {
		// signals[0]: EngineSpeed = 3456.25 rpm
		// signals[1]: CoolantTemp = -12.0 deg C
	}
	.Err(e) => panic(e.ToString())
}
```

## 公开 API 概览

- **错误与预算限制**（`src/errors.lin`）：`CanErrorKind`（`InvalidId`、`InvalidDlc`、`OutOfBounds`、`DbcSyntax`、`LimitExceeded`）、`CanError`、`CanLimits`（`maxDbcBytes = 4194304`、`maxMessages = 4096`、`maxSignals = 32768`）。
- **帧与 DLC**（`src/frame.lin`，`@file:NoGC`）：`CanFrame`、`CanFrame.New`、`CanFrame.NewFd`、`CanFrame.Validate`、`CanFrame.Dlc`、`DlcToLen`、`LenToDlc`、`IsValidFrameId`、`IsValidFrameLen`、`EncodeCanFrame`、`DecodeCanFrame`。
- **信号位操作与换算**（`src/signal.lin`，`@file:NoGC`）：`ByteOrder`（`LittleEndian`、`BigEndian`）、`BitMask`、`SignalFitsFrame`、`ExtractSignalRaw`、`InsertSignalRaw`、`SignExtend`、`RawToPhysical`、`PhysicalToRaw`。
- **DBC 解析与编解码**（`src/dbc.lin`、`src/dbc_parse.lin`）：`DbcMessage`、`DbcSignal`、`DecodedSignal`、`DbcFile`、`ParseDbc`、`ParseDbcWithLimits`、`DbcFile.DecodeFrame`、`DbcFile.DecodeFrameInto`、`DbcFile.EncodeSignal`、`DbcFile.NewFrameForMessage`、`DbcFile.FindMessage`、`DbcFile.FindMessageByName`、`DbcFile.MessageSignals`。

## 性能基线

基于 `lin bench --opt speed --time 100ms --samples 5 .` 实测（`lin 0.22.0`，`aarch64-macos`，`warmup=50ms`，`0.1.5`）：

| 基准用例 | `0.1.5` 中位数 | 相对 `pre_opt`（`0.1.4`） | 吞吐 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchDecodeIntelSignal` | **`49.4 ns`** | **`-3.1%`** | `154.4 MB/s` | **`0 B`** | **`0`** |
| `BenchDecodeMotorolaSignal` | **`52.1 ns`** | **`-6.1%`** | `146.3 MB/s` | **`0 B`** | **`0`** |
| `BenchEncodeCanFd64` | **`32.3 ns`** | **`-12.0%`** | `2.08 GB/s` | **`0 B`** | **`0`** |
| `BenchParseDbc100Msgs` | **`184.1 us`** | **`-7.6%`** | `92.3 MB/s` | `54.3 KB` | `12` |

## 已知限制

- 首版 DBC 解析器不含多路复用信号语义（`M`/`m0`）及 `VAL_` 枚举描述表；`SG_` 行中的多路复用标记会以 `DbcSyntax` 拒绝。
- 不含 Linux SocketCAN 内核驱动绑定。
- `EncodeSignal` 假设调用方传入的 `CanFrame` 已匹配目标报文的 ID 与扩展帧标志（推荐使用 `DbcFile.NewFrameForMessage` 构造）。
- 在无 GC 目标（`lin check --bare`）下，`src/dbc.lin`、`src/dbc_parse.lin` 与 `CanError.ToString` 通过 `BuildTarget.HAS_GC` 门控，`src/frame.lin` 与 `src/signal.lin` 保持 `@file:NoGC` 完整可用。

## 本地验证

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --bare --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin bench --opt speed --samples 5 --time 100ms .
```

## 许可证

[Apache-2.0](LICENSE)
