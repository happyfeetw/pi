> Pi 可以创建技能。你可以让它根据自己的使用场景构建一个。

# 技能

技能是由智能体按需加载的独立能力包。它可以针对特定任务提供专门的工作流、环境配置说明、辅助脚本和参考文档。

Pi 实现了 [Agent Skills 标准](https://agentskills.io/specification)。大多数不符合标准的情况只会产生警告，Pi 仍会尽量加载。标准不允许技能名称与上级目录名不同，但 Pi 允许这样做，因为多个智能体框架共享技能目录时，标准中的这一限制并不合理。

## 目录

- [存放位置](#存放位置)
- [技能如何工作](#技能如何工作)
- [技能命令](#技能命令)
- [技能结构](#技能结构)
- [Frontmatter](#frontmatter)
- [校验](#校验)
- [示例](#示例)
- [技能仓库](#技能仓库)

## 存放位置

> **安全提示：** 技能可以指示模型执行任何操作，也可能包含由模型调用的可执行代码。使用前请审查技能内容。

Pi 从以下位置加载技能：

- 全局：
  - `~/.pi/agent/skills/`
  - `~/.agents/skills/`
- 项目（仅在项目获得信任后）：
  - `.pi/skills/`
  - `cwd` 及其上级目录中的 `.agents/skills/`（在 Git 仓库中最多查找到仓库根目录，否则查找到文件系统根目录）
- 包：`skills/` 目录，或 `package.json` 中的 `pi.skills` 条目
- 设置：`skills` 数组中列出的文件或目录
- CLI：`--skill <path>`（可重复指定；即使使用 `--no-skills`，这些路径仍会追加加载）

发现规则：

- 在 `~/.pi/agent/skills/` 和 `.pi/skills/` 中，根目录下的 `.md` 文件只有在包含有效技能 frontmatter 且 `description` 非空时，才会识别为独立技能
- 在所有技能位置中，Pi 都会递归发现包含 `SKILL.md` 的目录
- 在 `~/.agents/skills/` 和项目级 `.agents/skills/` 中，根目录下的 `.md` 文件会被忽略；分组目录中的嵌套 `.md` 文件如果声明了技能 frontmatter，则会被发现
- 除 `SKILL.md` 外，根目录中看起来不像技能的 Markdown 文件会被静默忽略

使用 `--no-skills` 可禁用自动发现（通过 `--skill` 显式指定的路径仍会加载）。

### 使用其他智能体框架的技能

如需使用 Claude Code 或 OpenAI Codex 的技能，请将相应目录加入设置：

```json
{
  "skills": [
    "~/.claude/skills",
    "~/.codex/skills"
  ]
}
```

如果要使用项目级 Claude Code 技能，请在 `.pi/settings.json` 中添加：

```json
{
  "skills": ["../.claude/skills"]
}
```

## 技能如何工作

1. Pi 启动时扫描技能位置，提取名称和说明
2. 系统提示词按照[规范](https://agentskills.io/integrate-skills)，以 XML 格式列出可用技能
3. 当任务与某项技能匹配时，智能体使用 `read` 加载完整的 `SKILL.md`（模型不一定总会主动加载；可以通过提示词或 `/skill:name` 强制触发）
4. 智能体遵循技能说明，并通过相对路径引用脚本和资源

这是一种渐进式披露机制：技能说明始终位于上下文中，完整指令只在需要时加载。

## 技能命令

技能会注册为 `/skill:name` 命令：

```bash
/skill:brave-search           # Load and execute the skill
/skill:pdf-tools extract      # Load skill with arguments
```

命令后的参数会以 `User: <args>` 的形式追加到技能内容中。

可以在交互模式的 `/settings` 中，或在 `settings.json` 中启用或禁用技能命令：

```json
{
  "enableSkillCommands": true
}
```

## 技能结构

一个技能就是包含 `SKILL.md` 的目录，其他内容没有固定限制。

```
my-skill/
├── SKILL.md              # Required: frontmatter + instructions
├── scripts/              # Helper scripts
│   └── process.sh
├── references/           # Detailed docs loaded on-demand
│   └── api-reference.md
└── assets/
    └── template.json
```

### SKILL.md 格式

````markdown
---
name: my-skill
description: What this skill does and when to use it. Be specific.
---

# My Skill

## Setup

Run once before first use:
```bash
cd /path/to/skill && npm install
```

## Usage

```bash
./scripts/process.sh <input>
```
````

应使用相对于技能目录的路径：

```markdown
See [the reference guide](references/REFERENCE.md) for details.
```

## Frontmatter

根据 [Agent Skills 规范](https://agentskills.io/specification#frontmatter-required)：

| 字段 | 必填 | 说明 |
|-------|----------|-------------|
| `name` | 是 | 最长 64 个字符，只能包含小写字母 a-z、数字 0-9 和连字符。与标准不同，Pi 不要求它与上级目录同名，因为多个智能体框架共享技能目录时，这项标准要求并不合理。 |
| `description` | 是 | 最长 1024 个字符，说明技能的作用及适用场景。 |
| `license` | 否 | 许可证名称，或对包内许可证文件的引用。 |
| `compatibility` | 否 | 最长 500 个字符，说明环境要求。 |
| `metadata` | 否 | 任意键值映射。 |
| `allowed-tools` | 否 | 以空格分隔的预批准工具列表（实验性）。 |
| `disable-model-invocation` | 否 | 设为 `true` 时，不在系统提示词中显示该技能，用户必须使用 `/skill:name` 调用。 |

### 名称规则

- 长度为 1 至 64 个字符
- 只能包含小写字母、数字和连字符
- 不能以连字符开头或结尾
- 不能包含连续连字符

Pi 不要求名称与上级目录一致。Agent Skills 标准有此要求，但多个工具共享技能目录时，这一限制并不合理。

有效：`pdf-processing`、`data-analysis`、`code-review`

无效：`PDF-Processing`、`-pdf`、`pdf--processing`

### Description 编写建议

技能说明决定了智能体何时加载该技能，因此应当写得具体。

较好的写法：

```yaml
description: Extracts text and tables from PDF files, fills PDF forms, and merges multiple PDFs. Use when working with PDF documents.
```

较差的写法：

```yaml
description: Helps with PDFs.
```

## 校验

Pi 会按照 Agent Skills 标准校验技能。以下多数问题只会产生警告，技能仍会加载：

- 名称超过 64 个字符或包含无效字符
- 名称以连字符开头或结尾，或包含连续连字符
- 说明超过 1024 个字符

未知的 frontmatter 字段会被忽略。

已声明但缺少 description 的技能不会加载。格式错误的 `SKILL.md`，以及缺少 description 的 `SKILL.md`，会产生警告且不会加载。其他没有有效技能 frontmatter 的 Markdown 文件会被忽略。

如果不同位置出现同名技能，Pi 会发出警告，并保留最先发现的技能。

## 示例

```
brave-search/
├── SKILL.md
├── search.js
└── content.js
```

**SKILL.md：**

````markdown
---
name: brave-search
description: Web search and content extraction via Brave Search API. Use for searching documentation, facts, or any web content.
---

# Brave Search

## Setup

```bash
cd /path/to/brave-search && npm install
```

## Search

```bash
./search.js "query"              # Basic search
./search.js "query" --content    # Include page content
```

## Extract Page Content

```bash
./content.js https://example.com
```
````

## 技能仓库

- [Anthropic Skills](https://github.com/anthropics/skills)——文档处理（docx、pdf、pptx、xlsx）和 Web 开发
- [Pi Skills](https://github.com/badlogic/pi-skills)——Web 搜索、浏览器自动化、Google API 和转录
