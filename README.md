# regex

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency, linear-time regular expression engine powered by Thompson NFA and PikeVM (ReDoS-proof, no catastrophic backtracking).

## Features

- **Linear-Time Guarantee**: Thompson NFA bytecode compiled and executed on an iterative PikeVM — immune to catastrophic backtracking (e.g. `(a?){25}a{25}` on `"a" * 25` finishes in linear time).
- **SIMD Prefilters**: `src/vm.lin` accelerates unanchored search with `core.simd.U8x16` ASCII literal prefix and start-byte-range prefilters.
- **Zero Dependencies**: Pure Lin (`>=0.22.0`), no external packages or FFI bindings.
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

## Recent Changes (`0.1.3`)

- Added SIMD `U8x16` ASCII prefix and start-byte-range prefilters in `src/vm.lin` with boundary tests.
- Cleared compiler warnings and upgraded package compatibility to Lin `>=0.22.0`.

## Installation

```toml
[dependencies]
"lin-community/regex" = "0.1.3"
```

```bash
lin fetch
```

Requires Lin `>=0.22.0`. Zero external dependencies.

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
- `Regex`:
  - `Pattern(self) -> String`
  - `NumCaptures(self) -> I64`
  - `IsMatch(self, text: String) -> Bool`
  - `Find(self, text: String) -> ?Match`
  - `FindAt(self, text: String, startPos: I64) -> ?Match`
  - `FindAll(self, text: String) -> List[Match]`
  - `Captures(self, text: String) -> ?Capture`
  - `CapturesAt(self, text: String, startPos: I64) -> ?Capture`
  - `CapturesAll(self, text: String) -> List[Capture]`
  - `Replace(self, text: String, replacement: String) -> String` (supports `$0`, `$1`, `${1}`, `$$`)
  - `ReplaceAll(self, text: String, replacement: String) -> String`
  - `Split(self, text: String) -> List[String]`
  - `SplitN(self, text: String, limit: I64) -> List[String]`
- Types: `Match`, `Capture`, `RegexError`, `ErrorKind`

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
