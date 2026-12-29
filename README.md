# ulid

English | [简体中文](README.zh-CN.md)

Pure-Lin lexicographically sortable [ULID](https://github.com/ulid/spec) (with monotonic generator) and URL-safe [NanoID](https://github.com/ai/nanoid) generator for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0`).

## Features

- **Canonical 128-bit ULID**: 48-bit big-endian millisecond timestamp (`bytes[0..6]`) + 80-bit randomness (`bytes[6..16]`), encoded as a 26-character Crockford's Base32 string (`0123456789ABCDEFGHJKMNPQRSTVWXYZ`).
- **Case-insensitive ULID parser & validator**: `Parse` and `IsValid` accept uppercase and lowercase Crockford Base32 (`I`, `L`, `O`, `U` excluded per the ULID specification) and reject 128-bit overflow (first character `> '7'`).
- **Monotonic ULID generator (`Monotonic`)**: strictly increasing ULIDs within the same millisecond (or across backward clock drift) via 80-bit big-endian increment, returning `UlidError` (`.EntropyExhausted`) on 80-bit entropy overflow.
- **Unbiased NanoID generator**: 21-character URL-safe IDs (`NanoId`) as well as custom sizes and custom alphabets (`1..=255` symbols, ASCII or Unicode) using bitmask rejection sampling with zero modulo bias.
- **Lossless UUID & RFC 9562 UUIDv7 conversion**: exact 128-bit bidirectional mapping over all `2^128` values (`ToUuidBytes` / `ToUuidString` / `FromUuidBytes` / `FromUuidString`), plus RFC 9562 UUIDv7 interoperability preserving the 48-bit timestamp and 74 random bits (`GenerateUuidV7`, `IsUuidV7`, `ToUuidV7Bytes`, `ToUuidV7Checked`, `ToUuidV7String`, `FromUuidV7Bytes`, `FromUuidV7String`).

## Installation

```toml
[dependencies]
"lin-community/ulid" = "0.2.1"
```

```bash
lin fetch
```

## Usage

### ULID & Monotonic Generator

```lin
import std.rand
import ulid

pub fun Main() -> I64 {
	// Generate a fresh ULID from the system clock
	let id = ulid.New()
	Println("ULID: ${id.ToString()}")

	// Parse & validate a canonical 26-char ULID (case-insensitive)
	let parsed = match ulid.Parse("01arz3ndektsv4rrffq69g5fav") {
		.Ok(u) => u
		.Err(_) => return 1
	}
	Println("Canonical: ${parsed.ToString()}")
	// Canonical: 01ARZ3NDEKTSV4RRFFQ69G5FAV

	// Strictly monotonic ULIDs within the same millisecond
	var mono = ulid.Monotonic.Default()
	let a = match mono.NextAt(1700000000000u64) {
		.Ok(u) => u
		.Err(_) => return 1
	}
	let b = match mono.NextAt(1700000000000u64) {
		.Ok(u) => u
		.Err(_) => return 1
	}
	// Guaranteed: a.Compare(b) == -1 && a.ToString() < b.ToString()
	Println("${a.ToString()} < ${b.ToString()}")

	// URL-safe 21-char NanoID and custom-alphabet NanoID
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

## Public API

- **Error Types**: `UlidErrorKind` (`InvalidInput`, `InvalidLength`, `InvalidCharacter`, `Overflow`, `EntropyExhausted`), `UlidError` (`kind`, `message`, `New(kind, message)`, `Eq`, `ToString`)
- **ULID Types & Constants**: `Ulid`, `MAX_TIME_MS`, `ENCODED_LEN`, `CROCKFORD_ALPHABET`
- **ULID Functions**: `New()`, `Generate(unixMs, var rng)`, `GenerateWith(unixMs, nextU64)`, `FromTime(unixMs, var rng)`, `FromEntropy(unixMs, entropy)`, `FromBytes(bytes)`, `Zero()`, `Max()`, `Parse(s)`, `IsValid(s)`
- **ULID Methods**: `ToString()`, `TimestampMs()`, `RandomBytes()`, `Compare(other)`, `Equals(other)`, `IsZero()`
- **Monotonic Generator**: `Monotonic.Default()`, `Monotonic.New(seed)`, `Monotonic.WithRng(rng)`, `Monotonic.WithLast(seed, last)`, `Monotonic.WithLastRng(rng, last)`, `mono.Next()`, `mono.NextAt(unixMs)`
- **NanoID**: `DEFAULT_ALPHABET`, `DEFAULT_SIZE`, `NanoId()`, `NanoIdWithSize(size)`, `NanoIdWithRng(size, var rng)`, `NanoIdCustom(alphabet, size, var rng)`, `NanoIdCustomWith(alphabet, size, nextU64)`
- **UUID / RFC 9562 UUIDv7 Interop**: `FromUuidBytes(bytes)`, `FromUuidString(s)`, `FromUuidV7Bytes(bytes)`, `FromUuidV7String(s)`, `GenerateUuidV7(unixMs, var rng)`, `ToUuidBytes()`, `ToUuidString()`, `IsUuidV7()`, `ToUuidV7Bytes()`, `ToUuidV7Checked()`, `ToUuidV7String()`

## License

Apache-2.0
