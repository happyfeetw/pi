> Pi 可以创建提示词模板。你可以让它根据自己的工作流构建一个。

# 提示词模板

提示词模板是可以展开为完整提示词的 Markdown 片段。在编辑器中输入 `/name` 即可调用模板，其中 `name` 是去掉 `.md` 后缀的文件名。

## 位置

Pi 从以下位置加载提示词模板：

- 全局：`~/.pi/agent/prompts/*.md`
- 项目：`.pi/prompts/*.md`（仅在项目获得信任后）
- 包：`prompts/` 目录，或 `package.json` 中的 `pi.prompts` 条目
- 设置：`prompts` 数组中列出的文件或目录
- CLI：`--prompt-template <path>`（可重复指定）

使用 `--no-prompt-templates` 可禁用自动发现。

## 格式

```markdown
---
description: Review staged git changes
---
Review the staged changes (`git diff --cached`). Focus on:
- Bugs and logic errors
- Security issues
- Error handling gaps
```

- 文件名会成为命令名。例如，`review.md` 对应 `/review`。
- `description` 可选。未填写时，Pi 会使用第一个非空行。
- `argument-hint` 可选。设置后，自动补全下拉列表会在说明文字前显示该提示。

### 参数提示

在 frontmatter（文档前置元数据）中使用 `argument-hint`，可在自动补全中显示预期参数。必填参数使用 `<尖括号>`，可选参数使用 `[方括号]`：

```markdown
---
description: Review PRs from URLs with structured issue and code analysis
argument-hint: "<PR-URL>"
---
```

在自动补全下拉列表中会显示为：

```
→ pr   <PR-URL>       — Review PRs from URLs with structured issue and code analysis
  is   <issue>        — Analyze GitHub issues (bugs or feature requests)
  wr   [instructions] — Finish the current task end-to-end
  cl   — Audit changelog entries before release
```

## 使用

在编辑器中输入 `/`，再输入模板名称。自动补全会显示可用模板及其说明。

```
/review                           # Expands review.md
/component Button                 # Expands with argument
/component Button "click handler" # Multiple arguments
```

## 参数

模板支持位置参数、默认值和简单切片：

- `$1`、`$2` 等：位置参数
- `$@` 或 `$ARGUMENTS`：拼接后的所有参数
- `${1:-default}`：参数 1 存在且非空时使用参数 1，否则使用 `default`
- `${@:-default}` 或 `${ARGUMENTS:-default}`：存在非空参数时使用所有参数，否则使用 `default`
- `${@:N}`：从第 N 个参数开始的所有参数（从 1 计数）
- `${@:N:L}`：从第 N 个参数开始取 `L` 个参数

示例：

```markdown
---
description: Create a component
---
Create a React component named $1 with features: $@
```

默认值适合处理可选参数：

```markdown
Summarize the current state in ${1:-7} bullet points.
```

用法：`/component Button "onClick handler" "disabled support"`

## 加载规则

- Pi 不会递归查找 `prompts/` 中的模板。
- 如果需要使用子目录中的模板，请在 `prompts` 设置或包清单中显式添加。
