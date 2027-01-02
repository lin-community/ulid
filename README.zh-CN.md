# ulid

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言（`>=0.22.0`）的纯 Lin 字典序可排序 [ULID](https://github.com/ulid/spec)（含单调生成器）与 URL 安全 [NanoID](https://github.com/ai/nanoid) 生成器。

## 功能特性

- **规范 128 位 ULID**：48 位大端序毫秒时间戳（`bytes[0..6]`）+ 80 位随机性（`bytes[6..16]`），编码为 26 字符的 Crockford Base32 字符串（`0123456789ABCDEFGHJKMNPQRSTVWXYZ`）。
- **大小写不敏感的 ULID 解析器与校验器**：`Parse` 与 `IsValid` 接受大小写 Crockford Base32（按 ULID 规范排除 `I`、`L`、`O`、`U`）并拒绝 128 位溢出（首字符 `> '7'`）。
- **单调 ULID 生成器（`Monotonic`）**：通过 80 位大端序递增，在同一毫秒内（或时钟回拨时）保证严格递增的 ULID，80 位熵溢出时返回 `UlidError`（`.EntropyExhausted`）。
- **无偏 NanoID 生成器**：使用掩码拒绝采样实现零模偏差的 21 字符 URL 安全 ID（`NanoId`），并支持自定义长度与自定义字符表（`1..=255` 个符号，ASCII 或 Unicode）。
- **无损 UUID 与 RFC 9562 UUIDv7 互转**：提供覆盖全部 `2^128` 值的无损 128 位双向映射（`ToUuidBytes` / `ToUuidString` / `FromUuidBytes` / `FromUuidString`），以及保留 48 位时间戳与 74 位随机数的严格 RFC 9562 UUIDv7 互操作辅助函数（`GenerateUuidV7`、`IsUuidV7`、`ToUuidV7Bytes`、`ToUuidV7Checked`、`ToUuidV7String`、`FromUuidV7Bytes`、`FromUuidV7String`）。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/ulid" = "^0.2.5"
```

```bash
lin fetch
```

## 使用示例

### ULID 与单调生成器

```lin
import std.rand
import ulid

pub fun Main() -> I64 {
	// 从系统时钟生成新的 ULID
	let id = ulid.New()
	Println("ULID: ${id.ToString()}")

	// 解析并校验规范的 26 字符 ULID（大小写不敏感）
	let parsed = match ulid.Parse("01arz3ndektsv4rrffq69g5fav") {
		.Ok(u) => u
		.Err(_) => return 1
	}
	Println("Canonical: ${parsed.ToString()}")
	// Canonical: 01ARZ3NDEKTSV4RRFFQ69G5FAV

	// 同一毫秒内严格单调递增的 ULID
	var mono = ulid.Monotonic.Default()
	let a = match mono.NextAt(1700000000000u64) {
		.Ok(u) => u
		.Err(_) => return 1
	}
	let b = match mono.NextAt(1700000000000u64) {
		.Ok(u) => u
		.Err(_) => return 1
	}
	// 保证：a.Compare(b) == -1 && a.ToString() < b.ToString()
	Println("${a.ToString()} < ${b.ToString()}")

	// URL 安全 21 字符 NanoID 与自定义字符表 NanoID
	let shortId = ulid.NanoId()
	var rng = rand.Rng.New()
	let hexId = match ulid.NanoIdCustom("0123456789abcdef", 16, var rng) {
		.Ok(s) => s
		.Err(_) => return 1
	}
	Println("NanoID: ${shortId}, Hex: ${hexId}")
	0
}
```

## 公开 API

- **错误类型**：`UlidErrorKind`（`InvalidInput`、`InvalidLength`、`InvalidCharacter`、`Overflow`、`EntropyExhausted`）、`UlidError`（`kind`、`message`、`New(kind, message)`、`Eq`、`ToString`）
- **ULID 类型与常量**：`Ulid`、`MAX_TIME_MS`、`ENCODED_LEN`、`CROCKFORD_ALPHABET`
- **ULID 函数**：`New()`、`Generate(unixMs, var rng)`、`GenerateWith(unixMs, nextU64)`、`FromTime(unixMs, var rng)`、`FromEntropy(unixMs, entropy)`、`FromBytes(bytes)`、`Zero()`、`Max()`、`Parse(s)`、`IsValid(s)`
- **ULID 方法**：`ToString()`、`TimestampMs()`、`RandomBytes()`、`Compare(other)`、`Equals(other)`、`IsZero()`
- **单调生成器**：`Monotonic.Default()`、`Monotonic.New(seed)`、`Monotonic.WithRng(rng)`、`Monotonic.WithLast(seed, last)`、`Monotonic.WithLastRng(rng, last)`、`mono.Next()`、`mono.NextAt(unixMs)`
- **NanoID**：`DEFAULT_ALPHABET`、`DEFAULT_SIZE`、`NanoId()`、`NanoIdWithSize(size)`、`NanoIdWithRng(size, var rng)`、`NanoIdCustom(alphabet, size, var rng)`、`NanoIdCustomWith(alphabet, size, nextU64)`
- **UUID / RFC 9562 UUIDv7 互转**：`FromUuidBytes(bytes)`、`FromUuidString(s)`、`FromUuidV7Bytes(bytes)`、`FromUuidV7String(s)`、`GenerateUuidV7(unixMs, var rng)`、`ToUuidBytes()`、`ToUuidString()`、`IsUuidV7()`、`ToUuidV7Bytes()`、`ToUuidV7Checked()`、`ToUuidV7String()`

## 性能基准（Performance Benchmarks）

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，Apple Silicon，全部源码 **`0 unsafe`**）下执行 `lin bench --opt speed --samples 5 --time 300ms .` 实测（`0.2.2` vs `0.2.3`）：

| 基准测试 | `0.2.2` 中位数（`B/op`, `allocs`） | `0.2.3` 中位数（`B/op`, `allocs`） | 提速 |
| --- | ---: | ---: | ---: |
| `BenchNanoId21` | `577.9 ns`（`144 B`, `5`） | **`145.9 ns`**（`32 B`, `1`） | **3.96x** |
| `BenchUlidParse` | `76.6 ns`（`0 B`, `0`） | **`46.9 ns`**（`0 B`, `0`） | **1.63x** |
| `BenchUlidMonotonicNextAt` | `40.4 ns`（`0 B`, `0`） | **`25.3 ns`**（`0 B`, `0`） | **1.60x** |
| `BenchUlidGenerate` | `18.1 ns`（`0 B`, `0`） | **`13.8 ns`**（`0 B`, `0`） | **1.31x** |
| `BenchUlidToString` | `90.3 ns`（`32 B`, `1`） | **`84.5 ns`**（`32 B`, `1`） | **1.07x** |

## 许可证

Apache-2.0
