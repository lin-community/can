# can

Pure [Lin](https://github.com/linlang-dev/lin) CAN 2.0A (11-bit), CAN 2.0B (29-bit), and CAN-FD (`0..64 B`) frame codec with zero-allocation `@NoGC` signal bit-packing (`Intel @1` / `Motorola @0`) and a Vector DBC (`BO_`/`SG_`) parser.

[中文文档](README.zh-CN.md)

## Features

- **Zero dependencies & pure Lin** — no FFI, no `unsafe`, no OS or IO dependencies.
- **`@NoGC` frame & signal cores** — `src/frame.lin` and `src/signal.lin` compile under `@file:NoGC` with `0 B/op` and `0 allocs/op` verified by `lin bench`.
- **CAN 2.0A / 2.0B / CAN-FD** — exact `DlcToLen` / `LenToDlc` (`0..15 <-> 0..64 B`), ID/length validation, and deterministic 8-byte header + payload wire encoding (`EncodeCanFrame` / `DecodeCanFrame`).
- **Intel (`@1`) & Motorola (`@0`) bit packing** — byte-chunked `ExtractSignalRaw` / `InsertSignalRaw` for widths `1..64` bits (signed two's-complement & unsigned), plus `RawToPhysical` / `PhysicalToRaw`.
- **Vector DBC parser** — flat-arena `DbcFile` storing contiguous `DbcSignal` slices with O(1) frame ID lookup, pre-allocation `CanLimits`, CRLF/LF support, and 1-based line numbers on syntax errors.

## Quick Start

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

## Public API Overview

- **Errors & Limits** (`src/errors.lin`): `CanErrorKind` (`InvalidId`, `InvalidDlc`, `OutOfBounds`, `DbcSyntax`, `LimitExceeded`), `CanError`, `CanLimits` (`maxDbcBytes = 4194304`, `maxMessages = 4096`, `maxSignals = 32768`).
- **Frames** (`src/frame.lin`, `@file:NoGC`): `CanFrame`, `CanFrame.New`, `CanFrame.NewFd`, `CanFrame.Validate`, `CanFrame.Dlc`, `DlcToLen`, `LenToDlc`, `IsValidFrameId`, `IsValidFrameLen`, `EncodeCanFrame`, `DecodeCanFrame`.
- **Signals** (`src/signal.lin`, `@file:NoGC`): `ByteOrder` (`LittleEndian`, `BigEndian`), `BitMask`, `SignalFitsFrame`, `ExtractSignalRaw`, `InsertSignalRaw`, `SignExtend`, `RawToPhysical`, `PhysicalToRaw`.
- **DBC** (`src/dbc.lin`, `src/dbc_parse.lin`): `DbcMessage`, `DbcSignal`, `DecodedSignal`, `DbcFile`, `ParseDbc`, `ParseDbcWithLimits`, `DbcFile.DecodeFrame`, `DbcFile.DecodeFrameInto`, `DbcFile.EncodeSignal`, `DbcFile.NewFrameForMessage`, `DbcFile.FindMessage`, `DbcFile.FindMessageByName`, `DbcFile.MessageSignals`.

## Performance Baselines

Measured with `lin bench --opt speed --time 100ms --samples 5 .` (`lin 0.22.0`, `aarch64-macos`, `warmup=50ms`, `0.1.5`):

| Benchmark | `0.1.5` Median | `vs pre_opt` (`0.1.4`) | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchDecodeIntelSignal` | **`49.4 ns`** | **`-3.1%`** | `154.4 MB/s` | **`0 B`** | **`0`** |
| `BenchDecodeMotorolaSignal` | **`52.1 ns`** | **`-6.1%`** | `146.3 MB/s` | **`0 B`** | **`0`** |
| `BenchEncodeCanFd64` | **`32.3 ns`** | **`-12.0%`** | `2.08 GB/s` | **`0 B`** | **`0`** |
| `BenchParseDbc100Msgs` | **`184.1 us`** | **`-7.6%`** | `92.3 MB/s` | `54.3 KB` | `12` |

## Known Limitations

- The initial DBC parser does not implement multiplexed signal semantics (`M`/`m0` indicators) or full `VAL_` value-description enum lookup tables. Multiplexer tokens inside `SG_` lines are rejected with `DbcSyntax`.
- No Linux SocketCAN kernel driver bindings are included; pair with your own transport or future hardware driver layer.
- `EncodeSignal` expects the caller-supplied `CanFrame` to match the target message's ID and extended flag (use `DbcFile.NewFrameForMessage` for convenience).
- On targets without GC (`lin check --bare`), `src/dbc.lin`, `src/dbc_parse.lin`, and `CanError.ToString` are gated with `BuildTarget.HAS_GC`, while `src/frame.lin` and `src/signal.lin` remain fully available under `@file:NoGC`.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --bare --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin bench --opt speed --samples 5 --time 100ms .
```

## License

[Apache-2.0](LICENSE)
