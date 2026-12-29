# regex

[English](README.md) | 简体中文

基于 Thompson NFA 与 PikeVM 的纯 Lin、零依赖、线性时间正则表达式引擎（免疫 ReDoS，无灾难性回溯）。

## 特性

- **线性时间保证**：基于 Thompson NFA 字节码与迭代式 PikeVM 执行，彻底避免指数级灾难性回溯（例如 `(a?){25}a{25}` 匹配 `"a" * 25` 仍在线性时间内完成）。
- **SIMD 预过滤加速**：`src/vm.lin` 使用 `core.simd.U8x16` 对非锚定搜索执行 ASCII 字面量前缀与起始字节范围预过滤。
- **零外部依赖**：纯 Lin（`>=0.22.0`）实现，无外部依赖与 FFI。
- **UTF-8 友好**：按 Unicode 码点匹配，返回的起止偏移始终落在合法 UTF-8 字节边界上；当 `startPos` 越界或位于多字节码点中间时，`FindAt`/`CapturesAt` 返回 `.None`。
- **完整基础语法**：
  - 字面量与转义：`\n`、`\r`、`\t`、`\f`、`\v`、`\0`、`\xHH` 与转义元字符（`\.`、`\*`、`\\` 等）
  - 通配符：`.`（匹配除 `\n` 外任意字符）
  - 字符类：`[a-z]`、`[^...]`、范围、转义与嵌套预定义类（`[\d\s]`、`[^\w]`）
  - 预定义类：`\d`、`\D`、`\w`、`\W`、`\s`、`\S`
  - 量词：`*`、`+`、`?`、`{m}`、`{m,}`、`{m,n}` 及非贪婪 `*?`、`+?`、`??`、`{m}?`、`{m,}?`、`{m,n}?`
  - 分组：捕获组 `(...)` 与非捕获组 `(?:...)`
  - 分支：`|`（最左优先）
  - 锚点：`^`（文本起始）与 `$`（文本结尾）

## 近期变更（`0.1.3`）

- 在 `src/vm.lin` 中新增 SIMD `U8x16` ASCII 前缀与起始字节范围预过滤及边界测试。
- 清零编译告警，包兼容性升级至 Lin `>=0.22.0`。

## 安装

```toml
[dependencies]
"lin-community/regex" = "0.1.3"
```

```bash
lin fetch
```

要求 Lin `>=0.22.0`。零外部依赖。

## 快速示例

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

## 常用接口

- `Compile(pattern: String) -> Result[Regex, RegexError]`：编译正则表达式
- `Escape(literal: String) -> String`：转义正则元字符
- `Regex`：
  - `Pattern(self) -> String`
  - `NumCaptures(self) -> I64`
  - `IsMatch(self, text: String) -> Bool`
  - `Find(self, text: String) -> ?Match`
  - `FindAt(self, text: String, startPos: I64) -> ?Match`
  - `FindAll(self, text: String) -> List[Match]`
  - `Captures(self, text: String) -> ?Capture`
  - `CapturesAt(self, text: String, startPos: I64) -> ?Capture`
  - `CapturesAll(self, text: String) -> List[Capture]`
  - `Replace(self, text: String, replacement: String) -> String`（支持 `$0`、`$1`、`${1}`、`$$`）
  - `ReplaceAll(self, text: String, replacement: String) -> String`
  - `Split(self, text: String) -> List[String]`
  - `SplitN(self, text: String, limit: I64) -> List[String]`
- 类型：`Match`、`Capture`、`RegexError`、`ErrorKind`

## 本地检查

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin bench . --samples 5 --time 200ms
lin publish --dry-run
```

## 许可证

[Apache-2.0](LICENSE)
