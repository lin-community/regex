# regex

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency, linear-time regular expression engine powered by Thompson NFA and PikeVM (ReDoS-proof, no catastrophic backtracking).

## Features

- **Linear-Time Guarantee**: Thompson NFA bytecode compiled and executed on an iterative PikeVM — immune to catastrophic backtracking (e.g. `(a?){25}a{25}` on `"a" * 25` finishes in linear time).
- **Bounded Eager/Lazy DFA + Two-Stage PikeVM**: Non-anchored ASCII-eligible patterns run through a bounded precompiled eager/lazy DFA (`src/dfa.lin`) with batched `@NoGC` span extraction, and capture/replace paths use a two-stage DFA -> bounded reusable-state PikeVM (`ExecSlotsWindowReuse`) over each matched window while preserving strict linear-time ReDoS safety.
- **SIMD Prefilters**: `src/dfa.lin` accelerates unanchored search with 64-byte `Min`-reduced `core.simd.U8x16` ASCII literal prefilters (20+ GB/s on literal misses) and compact 16-byte SIMD start-byte-range prefilters.
- **Zero-Allocation APIs**: `FindSpan`, `FindSpanAt`, `FindAllSpansInto`, `Count`, `ReplaceAllInto`, and `EscapeInto` reuse caller buffers with zero per-match string allocations.
- **Zero Dependencies**: Pure Lin (`>=0.22.0-rc.1`), no external packages or FFI bindings.
- **UTF-8 Aware**: Matches Unicode code points cleanly and returns valid UTF-8 byte offsets; `FindAt`/`CapturesAt` return `.None` when `startPos` is out of range or splits a multi-byte code point.
- **Syntax Support**:
  - Literals & escapes: `\n`, `\r`, `\t`, `\f`, `\v`, `\0`, `\xHH`, escaped metacharacters (`\.`, `\*`, `\\`, etc.)
  - Wildcard: `.` (any character except `\n`)
  - Character classes: `[a-z]`, `[^...]`, ranges, escapes, and nested predefined classes (`[\d\s]`, `[^\w]`)
  - Predefined classes: `\d`, `\D`, `\w`, `\W`, `\s`, `\S`
  - Quantifiers: `*`, `+`, `?`, `{m}`, `{m,}`, `{m,n}` and non-greedy `*?`, `+?`, `??`, `{m}?`, `{m,}?`, `{m,n}?`
  - Groups: capturing `(...)` and non-capturing `(?:...)`
  - Alternation: `|` (leftmost-first priority)
  - Anchors: `^` (start of text) and `$` (end of text)

## Recent Changes (`0.1.6`)

- **Two-Stage DFA -> Bounded Reusable PikeVM**: `Captures`, `CapturesAt`, `CapturesAll`, `Replace`, and `ReplaceAll`/`ReplaceAllInto` locate match windows via SIMD/DFA and execute a bounded anchored PikeVM strictly inside `[start, end]` reusing a single `VmState` (**21.8×** faster `CapturesAll`, **22.1×–37.2×** faster `ReplaceAll` / `ReplaceAllInto`).
- **64-Byte `Min`-Reduced SIMD Prefilter & Batched `@NoGC` DFA**: Single-`EqMask` 64-byte SIMD literal prefilter (**1.94×** faster literal miss scanning, up to **20+ GB/s**), exact ASCII literal fast path, and batched 64-span `@NoGC` DFA scanning (`DfaFindBatchEager`, `DfaCountEager`).
- **Zero-Allocation APIs (`0 breaking`)**: Added `Span` (`Len`, `IsEmpty`), `FindSpan`, `FindSpanAt`, `FindAllSpansInto`, `Count`, `ReplaceAllInto`, and `EscapeInto`.

## Benchmarks

Apple Silicon (`aarch64-macos`), `Lin 0.22.0-rc.1` (`--opt speed`), 143,250 B mixed server log corpus (2,000 lines, 250 matching lines):

| Workload | `regex 0.1.5` | `regex 0.1.6` | Speedup | Go `1.27.5` `regexp` | Python `3.15` `re` |
| --- | ---: | ---: | ---: | ---: | ---: |
| `IsMatch` (literal miss) | 12.47 us | **6.42 us** | **1.94×** | 14.96 us | 21.52 us |
| `FindAll` (literal) | 55.15 us | **41.30 us** | **1.34×** | 111.65 us | 38.01 us |
| `FindAll` (date) | 123.05 us | **123.30 us** *(SpansInto 121.8 us, Count **92.7 us**)* | **1.33×** *(Count)* | 1,906.83 us | 808.32 us |
| `CapturesAll` (date) | 11,083.35 us | **508.13 us** | **21.8×** | 2,114.43 us | 812.12 us |
| `ReplaceAll` (date, `$3/$2/$1`) | 11,272.45 us | **509.60 us** *(Into **489.9 us**)* | **22.1×** | 2,145.21 us | 824.87 us |
| `ReplaceAll` (literal, plain) | 1,787.20 us | **59.20 us** *(Into **48.1 us**)* | **30.2×** *(37.2× Into)* | 152.08 us | 48.53 us |
| `FindAll` (email) | 375.25 us | **301.60 us** | **1.24×** | 2,458.46 us | 1,112.21 us |

## Installation

```toml
[dependencies]
"lin-community/regex" = "0.1.6"
```

```bash
lin fetch
```

Requires Lin `>=0.22.0-rc.1`. Zero external dependencies.

## Quick Example

```lin
import regex

fun Main() {
	match regex.Compile("(\\d{4})-(\\d{2})-(\\d{2})") {
		.Err(err) => Println("compile error: ${err.ToString()}")
		.Ok(re) => {
			if re.IsMatch("Date: 2026-12-19") {
				match re.Captures("Date: 2026-12-19") {
					.Some(cap) => {
						Println(cap.Full().text) // "2026-12-19"
						match cap.Get(1) {
							.Some(y) => Println("year=${y.text}") // "year=2026"
							.None => {}
						}
					}
					.None => {}
				}
			}

			let swapped = re.ReplaceAll("2026-12-19", "$3/$2/$1") // "19/12/2026"
			Println(swapped)
		}
	}
}
```

## Public API

- `Compile(pattern: String) -> Result[Regex, RegexError]`
- `Escape(literal: String) -> String`
- `EscapeInto(literal: String, dst: List[U8]) -> I64`
- `Regex`:
  - `Pattern(self) -> String`
  - `NumCaptures(self) -> I64`
  - `IsMatch(self, text: String) -> Bool`
  - `Find(self, text: String) -> ?Match`
  - `FindAt(self, text: String, startPos: I64) -> ?Match`
  - `FindSpan(self, text: String) -> ?Span`
  - `FindSpanAt(self, text: String, startPos: I64) -> ?Span`
  - `FindAll(self, text: String) -> List[Match]`
  - `FindAllSpansInto(self, text: String, dst: List[Span]) -> I64`
  - `Count(self, text: String) -> I64`
  - `Captures(self, text: String) -> ?Capture`
  - `CapturesAt(self, text: String, startPos: I64) -> ?Capture`
  - `CapturesAll(self, text: String) -> List[Capture]`
  - `Replace(self, text: String, replacement: String) -> String` (supports `$0`, `$1`, `${1}`, `$$`)
  - `ReplaceAll(self, text: String, replacement: String) -> String`
  - `ReplaceAllInto(self, text: String, replacement: String, dst: List[U8]) -> I64`
  - `Split(self, text: String) -> List[String]`
  - `SplitN(self, text: String, limit: I64) -> List[String]`
- Types: `Span`, `Match`, `Capture`, `RegexError`, `ErrorKind`

## Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin bench . --samples 5 --time 200ms
lin publish --dry-run
```

## License

[Apache-2.0](LICENSE)
