> **注意 (Note):** 本仓库包含 Anthropic 的 Claude 技能（Skills）实现。关于智能体技能（Agent Skills）标准，请参阅 [agentskills.io](http://agentskills.io)。

# Skills (技能)

Skills (技能) are folders (文件夹) of instructions (指令), scripts (脚本), and resources (资源) that Claude loads (加载) dynamically (动态地) to improve performance (性能) on specialized tasks (专业任务). Skills teach (教) Claude how to complete specific tasks (具体任务) in a repeatable way (可重复的方式), whether that's creating documents (创建文档) with your company's brand guidelines (品牌指南), analyzing data (分析数据) using your organization's specific workflows (特定工作流), or automating personal tasks (自动化个人任务).

更多信息，请查看：
- [什么是技能？(What are skills?)](https://support.claude.com/en/articles/12512176-what-are-skills)
- [在 Claude 中使用技能 (Using skills in Claude)](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [如何创建自定义技能 (How to create custom skills)](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [用智能体技能为现实世界赋能 (Equipping agents for the real world with Agent Skills)](https://anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)

---

## 关于本仓库 (About This Repository)

本仓库包含展示 Claude 技能系统可能性的技能。这些技能涵盖创意应用（艺术、音乐、设计）、技术任务（网络应用测试、MCP 服务器生成）到企业工作流（沟通、品牌等）。

Each skill (每个技能) is self-contained (自包含的) in its own folder (独立文件夹) with a `SKILL.md` file (文件) containing the instructions (指令) and metadata (元数据) that Claude uses (使用). 浏览这些技能以获取灵感 (获取灵感)，了解不同的模式和 approaches (方法)。

本仓库中的许多技能是开源的（Apache 2.0）。我们还包含了为 [Claude 的文档功能](https://www.anthropic.com/news/create-files) 提供支持的文档创建和编辑技能，源代码位于 [`skills/docx`](./skills/docx)、[`skills/pdf`](./skills/pdf)、[`skills/pptx`](./skills/pptx) 和 [`skills/xlsx`](./skills/xlsx) 子文件夹中。这些是源可用（source-available）而非开源，但我们希望与开发者分享这些作为复杂技能的参考，这些技能在生产级 AI 应用中被积极使用。

---

## 免责声明 (Disclaimer)

**这些技能仅供演示和教育目的。** 虽然 Claude 可能会提供其中一些功能，但您从 Claude 获得的实现和行为可能与这些技能中显示的不同。这些技能旨在说明模式和可能性。在依赖技能完成关键任务之前，请务必在您自己的环境中彻底测试。

---

## 技能集 (Skill Sets)

- [./skills](./skills)：创意与设计、开发与技术、企业与沟通以及文档技能示例
- [./spec](./spec)：智能体技能规范
- [./template](./template)：技能模板

---

# 在 Claude Code、Claude.ai 和 API 中尝试 (Try in Claude Code, Claude.ai, and the API)

## Claude Code

您可以通过在 Claude Code 中运行以下命令将此仓库注册为 Claude Code 插件市场：

```bash
/plugin marketplace add anthropics/skills
```

然后，要安装特定的技能集：
1. 选择 `Browse and install plugins`（浏览并安装插件）
2. 选择 `anthropic-agent-skills`
3. 选择 `document-skills` 或 `example-skills`
4. 选择 `Install now`（立即安装）

或者，直接安装任一插件：
```bash
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

安装插件后，您只需提及即可使用技能。例如，如果您从市场安装了 `document-skills` 插件，您可以要求 Claude Code 执行："Use the PDF skill to extract the form fields from `path/to/some-file.pdf`"（使用 PDF 技能从 `path/to/some-file.pdf` 提取表单字段）

## Claude.ai

这些示例技能都已提供给 Claude.ai 的付费计划。

要使用本仓库中的任何技能或上传自定义技能，请参阅 [在 Claude 中使用技能](https://support.claude.com/en/articles/12512180-using-skills-in-claude#h_a4222fa77b) 中的说明。

## Claude API

您可以通过 Claude API 使用 Anthropic 的预构建技能并上传自定义技能。请参阅 [技能 API 快速入门](https://docs.claude.com/en/api/skills-guide#creating-a-skill) 了解更多。

---

# 创建基础技能 (Creating a Basic Skill)

技能创建非常简单 —— 只需一个包含 `SKILL.md` 文件的文件夹，其中包含 YAML 前言元数据（frontmatter）和指令。您可以使用本仓库中的 **template-skill** 作为起点：

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Add your instructions here that Claude will follow when this skill is active]

## Examples
- Example usage 1
- Example usage 2

## Guidelines
- Guideline 1
- Guideline 2
```

前言元数据只需要两个字段：
- `name` - 技能的唯一标识符（小写，空格用连字符）
- `description` - 技能功能及使用时机的完整描述

下方的 markdown 内容包含 Claude 将遵循的指令、示例和指南。更多详细信息，请参阅[如何创建自定义技能](https://support.claude.com/en/articles/12512198-creating-custom-skills)。

---

# 合作伙伴技能 (Partner Skills)

技能是教 Claude 如何更好地使用特定软件的好方法。当我们看到来自合作伙伴的出色示例技能时，我们可能会在此突出展示其中一些：

- **Notion** - [Notion Skills for Claude](https://www.notion.so/notiondevs/Notion-Skills-for-Claude-28da4445d27180c7af1df7d8615723d0)

---

## 关键术语表 (Key Terms)

| English | 中文 (Chinese) | 说明 |
|---------|---------------|------|
| Skills (技能) | 技能 | 动态加载以提升专业任务性能的文件夹 |
| Agent (智能体) | 智能体 | Claude AI 代理 |
| Repository (仓库) | 仓库 | 存储代码和资源的目录 |
| Plugin (插件) | 插件 | 扩展功能的软件组件 |
| Marketplace (市场) | 市场 | 插件和技能的分发平台 |
| API | 应用程序接口 | 应用程序编程接口 |
| SDK | 软件开发工具包 | Software Development Kit |
| Document (文档) | 文档 | 文字内容或文件 |
| Frontmatter (前言元数据) | 前言元数据 | Markdown 文件开头的 YAML 元数据 |
| Instructions (指令) | 指令 | 给 Claude 的指导说明 |
| Guidelines (指南) | 指南 | 最佳实践和规则 |
| Patterns (模式) | 模式 | 可复用的解决方案结构 |
| Enterprise (企业) | 企业 | 大型组织或商业实体 |
| Workflows (工作流) | 工作流 | 完成特定任务的过程 |
| Brand Guidelines (品牌指南) | 品牌指南 | 公司视觉识别规范 |
| Web Apps (网络应用) | 网络应用 | 基于浏览器的应用程序 |
| Testing (测试) | 测试 | 验证功能正确性的过程 |
| MCP Server (MCP服务器) | MCP服务器 | Model Context Protocol 服务器 |
| Communications (沟通) | 沟通 | 信息交流 |
| Source-available (源可用) | 源可用 | 可获取源代码但有使用限制 |
| Open Source (开源) | 开源 | 开放源代码许可 |
| Implementation (实现) | 实现 | 具体代码和功能 |
| Behavior (行为) | 行为 | 软件的功能表现 |
| Demonstration (演示) | 演示 | 展示和说明 |
| Educational Purposes (教育目的) | 教育目的 | 学习和培训用途 |
| Specification (规范) | 规范 | 详细的技术说明文档 |
| Template (模板) | 模板 | 可复用的基础结构 |
| Custom Skills (自定义技能) | 自定义技能 | 用户自己创建的技能 |
| Paid Plans (付费计划) | 付费计划 | 收费订阅服务级别 |
| Partner Skills (合作伙伴技能) | 合作伙伴技能 | 第三方合作伙伴创建的技能 |
