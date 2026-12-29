# regex

[English](README.md) | 简体中文

基于 Thompson NFA 与 PikeVM 的纯 Lin、零依赖、线性时间正则表达式引擎（免疫 ReDoS，无灾难性回溯）。

## 特性

- **线性时间保证**：基于 Thompson NFA 字节码与迭代式 PikeVM 执行，彻底避免指数级灾难性回溯（例如 `(a?){25}a{25}` 匹配 `"a" * 25` 仍在线性时间内完成）。
- **有界预编译/懒加载 DFA + 两阶段 PikeVM**：对非锚定 ASCII 模式优先执行有界 DFA（`src/dfa.lin`）与批量 `@NoGC` 区间扫描；捕获与替换路径通过两阶段 DFA 定位窗口 + 复用 `VmState` 的有界 PikeVM（`ExecSlotsWindowReuse`）仅在 `[start, end]` 内提取捕获组，全程保持严格线性时间防 ReDoS。
- **SIMD 预过滤加速**：`src/dfa.lin` 采用 64 字节 `Min` 归约 `core.simd.U8x16` ASCII 字面量预过滤（未命中扫描达 20+ GB/s）与紧凑 16 字节 SIMD 起始字节范围预过滤。
- **零分配复用接口**：提供 `FindSpan`、`FindSpanAt`、`FindAllSpansInto`、`Count`、`ReplaceAllInto` 与 `EscapeInto`，支持复用调用方缓冲区且无逐匹配字符串分配。
- **零外部依赖**：纯 Lin（`>=0.22.0-rc.1`）实现，无外部依赖与 FFI。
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

## 近期变更（`0.1.6`）

- **两阶段 DFA -> 复用状态有界 PikeVM**：`Captures`、`CapturesAt`、`CapturesAll`、`Replace` 与 `ReplaceAll`/`ReplaceAllInto` 先通过 SIMD/DFA 定位精确窗口，再在 `[start, end]` 内复用单个 `VmState` 提取子捕获组（`CapturesAll` 提速 **21.8×**，`ReplaceAll`/`ReplaceAllInto` 提速 **22.1×–37.2×**）。
- **64 字节 `Min` 归约 SIMD 预过滤与批量 `@NoGC` DFA**：单 `EqMask` 64 字节字面量预过滤（未命中扫描提速 **1.94×**，高达 **20+ GB/s**）、纯字面量直通路径与 64 匹配分批 `@NoGC` DFA 扫描（`DfaFindBatchEager`、`DfaCountEager`）。
- **零分配接口（`0 breaking`）**：新增 `Span`（`Len`、`IsEmpty`）、`FindSpan`、`FindSpanAt`、`FindAllSpansInto`、`Count`、`ReplaceAllInto` 与 `EscapeInto`。

## 性能基准

Apple Silicon（`aarch64-macos`），`Lin 0.22.0-rc.1`（`--opt speed`），143,250 B 混合服务日志语料（2,000 行，250 行命中）：

| 场景 | `regex 0.1.5` | `regex 0.1.6` | 加速比 | Go `1.27.5` `regexp` | Python `3.15` `re` |
| --- | ---: | ---: | ---: | ---: | ---: |
| `IsMatch`（字面量未命中） | 12.47 us | **6.42 us** | **1.94×** | 14.96 us | 21.52 us |
| `FindAll`（字面量） | 55.15 us | **41.30 us** | **1.34×** | 111.65 us | 38.01 us |
| `FindAll`（日期） | 123.05 us | **123.30 us** *（SpansInto 121.8 us，Count **92.7 us**）* | **1.33×** *（Count）* | 1,906.83 us | 808.32 us |
| `CapturesAll`（日期） | 11,083.35 us | **508.13 us** | **21.8×** | 2,114.43 us | 812.12 us |
| `ReplaceAll`（日期，`$3/$2/$1`） | 11,272.45 us | **509.60 us** *（Into **489.9 us**）* | **22.1×** | 2,145.21 us | 824.87 us |
| `ReplaceAll`（字面量纯替换） | 1,787.20 us | **59.20 us** *（Into **48.1 us**）* | **30.2×** *（Into 37.2×）* | 152.08 us | 48.53 us |
| `FindAll`（邮箱） | 375.25 us | **301.60 us** | **1.24×** | 2,458.46 us | 1,112.21 us |

## 安装

```toml
[dependencies]
"lin-community/regex" = "0.1.6"
```

```bash
lin fetch
```

要求 Lin `>=0.22.0-rc.1`。零外部依赖。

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
- `EscapeInto(literal: String, dst: List[U8]) -> I64`：将转义结果追加写入缓冲区
- `Regex`：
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
  - `Replace(self, text: String, replacement: String) -> String`（支持 `$0`、`$1`、`${1}`、`$$`）
  - `ReplaceAll(self, text: String, replacement: String) -> String`
  - `ReplaceAllInto(self, text: String, replacement: String, dst: List[U8]) -> I64`
  - `Split(self, text: String) -> List[String]`
  - `SplitN(self, text: String, limit: I64) -> List[String]`
- 类型：`Span`、`Match`、`Capture`、`RegexError`、`ErrorKind`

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
