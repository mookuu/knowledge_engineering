# VS Code Python 代码片段（User Snippets）

> **适用**：Visual Studio Code（Windows）。本机实测日期：2026-11-28，VS Code 1.148.0、Python 扩展 2026.10.0、Pylance 2026.4.1。
> **目标**：让 Python 也像 Java 的 `psvm` 一样，输入前缀即可弹出模板、一键补全。
> **定位**：专讲「代码片段怎么配、怎么用」；通用快捷键见 [vscode_shortcuts_windows.md](vscode_shortcuts_windows.md)。

---

## 一、背景：为什么 Java 有 `psvm`，Python 没有

`psvm` 不是 VS Code 内置的，而是 `redhat.java` 扩展把 18 条 Java code template（`psvm`、`sysout`、`fori`、`foreach`…，见 `redhat.java-*/snippets/server.json`）交给 Java 语言服务器，由补全列表弹出。

Python 侧则没有这一层：

| 组件 | 是否提供代码片段 |
| --- | --- |
| `ms-python.python` | 否（`contributes.snippets` 为空） |
| Pylance | 否（只有普通补全：函数名、参数提示） |
| Jupyter 扩展 | 仅 notebook 内 2 条「添加代码单元 / Markdown 单元」 |

所以在 `.py` 里看到的所谓「部分可用」只是 Pylance 的普通补全，没有模板弹窗。正确做法是配置**用户代码片段（User Snippets）**。

---

## 二、配置文件位置

| 级别 | 路径 | 特点 |
| --- | --- | --- |
| 用户级 | `%APPDATA%\Code\User\snippets\python.json` | 全局生效，所有项目通用 |
| 项目级 | `<项目>\.vscode\*.code-snippets` | 可提交进仓库，多机/团队共享 |

本机实际路径：`C:\Users\moku\AppData\Roaming\Code\User\snippets\python.json`。

新建或编辑入口：命令面板（`Ctrl+Shift+P`）→ **Snippets: Configure Snippets** → 选 **python**（或直接编辑上面的文件）。

> 片段文件按文件名（语言 ID）决定作用范围：`python.json` 只对 Python 生效。

---

## 三、本机已配置内容

### 3.1 片段清单

| 前缀 | 插入内容 |
| --- | --- |
| `psmain` / `pymain` | `def main()` + `if __name__ == "__main__": main()`，对应 Java 的 `psvm` |
| `ifmain` | 只插入入口守卫 |
| `pdef` / `defn` | `def` + 类型注解 + docstring |
| `pclass` | `class` + docstring + `__init__` |
| `pinit` | `__init__(self)` |
| `fori` | `for i in range(n):` |
| `withopen` | `with open(..., encoding="utf-8") as f:` |
| `tryexc` | `try/except` 骨架 |

### 3.2 配套设置（用户 settings.json）

```jsonc
"editor.snippetSuggestions": "top",    // 片段排在普通补全前面
"editor.tabCompletion": "onlySnippets" // 只有片段能被 Tab 接受，像 psvm 一样一键插入
```

`onlySnippets` 的副作用：补全列表里的普通词条不再被 Tab 接受（仍可用 Enter），Tab 只用于插入片段，从而避免误触、保留缩进习惯。

### 3.3 完整片段文件

```json
{
	"Python 入口：main() + if __name__": {
		"prefix": ["psmain", "pymain"],
		"body": [
			"def main() -> None:",
			"    ${1:pass}$0",
			"",
			"",
			"if __name__ == \"__main__\":",
			"    main()"
		],
		"description": "定义 main() 并添加 if __name__ == '__main__' 入口，对应 Java 的 psvm"
	},
	"if __name__ == '__main__' 守卫": {
		"prefix": "ifmain",
		"body": [
			"if __name__ == \"__main__\":",
			"    $0"
		],
		"description": "只插入入口守卫，main() 已存在时用"
	},
	"函数定义（类型注解 + docstring）": {
		"prefix": ["pdef", "defn"],
		"body": [
			"def ${1:function_name}(${2}) -> ${3:None}:",
			"    \"\"\"${4:简要说明}\"\"\"",
			"    $0"
		],
		"description": "def + 返回类型注解 + docstring"
	},
	"类定义（含 __init__）": {
		"prefix": "pclass",
		"body": [
			"class ${1:ClassName}:",
			"    \"\"\"${2:简要说明}\"\"\"",
			"",
			"    def __init__(self${3}) -> None:",
			"        $0"
		],
		"description": "class + docstring + __init__"
	},
	"__init__ 方法": {
		"prefix": "pinit",
		"body": [
			"def __init__(self${1}) -> None:",
			"    $0"
		],
		"description": "带 self 和返回注解的 __init__"
	},
	"for i in range(n)": {
		"prefix": "fori",
		"body": [
			"for ${1:i} in range(${2:n}):",
			"    $0"
		],
		"description": "for + range 循环骨架"
	},
	"with open(...)": {
		"prefix": "withopen",
		"body": [
			"with open(${1:path}, encoding=\"utf-8\") as f:",
			"    $0"
		],
		"description": "with open 文件读写骨架"
	},
	"try / except": {
		"prefix": "tryexc",
		"body": [
			"try:",
			"    ${1:pass}",
			"except ${2:Exception} as exc:",
			"    $0"
		],
		"description": "try/except 骨架"
	}
}
```

---

## 四、使用方式

1. 在 `.py` 文件中输入前缀（如 `psmain`），补全列表弹出带 `{}` 图标的片段；
2. 按 **Tab** 直接插入；没弹出就 `Ctrl+Space` 强制唤起，或直接按 **Enter**；
3. 插入后按 Tab 在 `${1:...}` 占位符之间跳转，最后落在 `$0`（自定义光标位置）。

示例：输入 `psmain` → Tab 得到

```python
def main() -> None:
    pass


if __name__ == "__main__":
    main()
```

此时光标停在 `pass` 上，直接改写即可。

---

## 五、新增或修改片段

条目格式（JSON，不支持注释）：

```json
"片段名（列表里显示的标题）": {
  "prefix": "触发词，也可写数组如 [\"psmain\", \"pymain\"]",
  "body": ["第一行", "    ${1:占位符}$0"],
  "description": "列表里显示的说明"
}
```

占位符规则：

| 写法 | 含义 |
| --- | --- |
| `${1:name}` | 第 1 个可编辑位置，选中默认文本 `name` |
| `$0` | 接受全部占位符后光标最终停留处 |
| `${TM_FILENAME}` 等 | 变量（文件名、日期等），按 Tab 会展开 |

保存后片段文件一般热加载；不生效时执行一次 **Developer: Reload Window**。

---

## 六、注意事项

- 前缀尽量选与 Python 关键字不冲突的短词（`for`、`if` 本身已是关键字，做前缀会打架）；本机统一用 `p` 前缀或双词前缀。
- `editor.tabCompletion: "onlySnippets"` 只影响 Tab 键对补全列表的行为；`editor.acceptSuggestionOnEnter` 默认 `on`，Enter 仍可接受普通补全。
- 换机器/重装系统时，把 `python.json` 复制回 `%APPDATA%\Code\User\snippets\` 即可恢复；若要跨机同步，可改放到项目 `.vscode\python.code-snippets` 并提交仓库。
- 若希望团队共用，项目级片段文件与用户级片段可同时存在，同名前缀时项目级优先。
