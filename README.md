# regex

Pure-Lin, zero-dependency, linear-time regular expression engine powered by Thompson NFA and PikeVM (ReDoS-proof, no catastrophic backtracking).

基于 Thompson NFA 与 PikeVM 的纯 Lin、零依赖、线性时间正则表达式引擎（免疫 ReDoS，无灾难性回溯）。

[English](#english) | [简体中文](#简体中文)

---

## English

### Features

- **Linear-Time Guarantee**: Thompson NFA bytecode compiled and executed on an iterative PikeVM — immune to catastrophic backtracking (e.g. `(a?){25}a{25}` on `"a" * 25` finishes in linear time).
- **Zero Dependencies**: Pure Lin (`0.20.0+`), no external packages or FFI bindings.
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

### Quick Example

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

### Public API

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

### Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin bench . --samples 5 --time 200ms
lin publish --dry-run
```

---

## 简体中文

### 特性

- **线性时间保证**：基于 Thompson NFA 字节码与迭代式 PikeVM 执行，彻底避免指数级灾难性回溯（免疫 ReDoS）。
- **零外部依赖**：纯 Lin（`0.20.0+`）实现，无外部依赖与 FFI。
- **UTF-8 友好**：按 Unicode 码点匹配，返回的起止偏移始终落在合法 UTF-8 字节边界上。
- **完整基础语法**：字面量与转义、`.`、字符类 `[a-z]`/`[^...]`、预定义类 `\d`/`\D`/`\w`/`\W`/`\s`/`\S`、贪婪与非贪婪量词 `*`/`+`/`?`/`{m,n}`/`*?`/`+?`/`??`/`{m,n}?`、捕获组 `(...)` 与非捕获组 `(?:...)`、分支 `|` 与锚点 `^`/`$`。

### 常用接口

- `Compile(pattern: String) -> Result[Regex, RegexError]`：编译正则表达式
- `Escape(literal: String) -> String`：转义正则元字符
- `Regex.IsMatch` / `Find` / `FindAt` / `FindAll`：匹配判断与查找
- `Regex.Captures` / `CapturesAt` / `CapturesAll`：提取完整匹配与捕获分组
- `Regex.Replace` / `ReplaceAll`：替换匹配项（支持 `$0`、`$1`、`${1}`、`$$`）
- `Regex.Split` / `SplitN`：按正则切分字符串

### 本地检查

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin bench . --samples 5 --time 200ms
lin publish --dry-run
```

## License

[Apache-2.0](LICENSE)
