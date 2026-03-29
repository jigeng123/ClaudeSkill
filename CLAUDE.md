# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在本仓库中工作时提供指导。

## 仓库概述

这是 Anthropic 的官方 **Agent Skills（智能体技能）** 仓库。技能（Skills）是由指令（SKILL.md）和资源文件组成的文件夹，Claude 会动态加载它们以提升特定任务的执行能力。

规范参考：[agentskills.io](http://agentskills.io)

## 目录结构

```
.claude-plugin/
  marketplace.json     # 插件市场配置

skills/               # 所有技能
  ├── algorithmic-art/    # 使用 p5.js 生成艺术
  ├── brand-guidelines/   # 品牌设计指南-使用claude风格构建产品的设计指南
  ├── canvas-design/      # 美术设计
  ├── claude-api/         # Claude API/SDK 文档构建LLM模型
  │   ├── csharp/
  │   ├── curl/
  │   ├── go/
  │   ├── java/
  │   ├── php/
  │   ├── python/          # Python: agent-sdk/, claude-api/
  │   ├── ruby/
  │   ├── shared/          # 共享: error-codes, models, prompt-caching 等
  │   └── typescript/      # TypeScript: agent-sdk/, claude-api/
  ├── doc-coauthoring/     # 文档协作
  ├── docx/                # Word 文档处理
  ├── frontend-design/     # 前端设计
  ├── internal-comms/      # 内部沟通
  ├── mcp-builder/         # MCP 服务器构建
  ├── pdf/                 # PDF 处理
  ├── pptx/                # PowerPoint 处理
  ├── skill-creator/       # 技能创建与评估
  ├── slack-gif-creator/   # Slack GIF 创建
  ├── theme-factory/       # 主题生成
  ├── webapp-testing/      # Web 应用测试
  ├── web-artifacts-builder/ # Web 产物构建
  └── xlsx/                # Excel 处理

spec/
  agent-skills-spec.md     # Agent Skills 规范 - 现已移至 agentskills.io

template/
  SKILL.md                 # 技能模板
```

## 技能结构

每个技能是一个文件夹，包含：
- **SKILL.md**（必需）- YAML 头信息 + markdown 指令
  - `name` - 唯一标识符（小写，用连字符）
  - `description` - 触发时机 + 功能描述
  - 正文 - 给 Claude 的指令
- **资源文件**（可选）：
  - `scripts/` - 确定性任务的脚本
  - `references/` - 按需加载的文档
  - `templates/` - 输出模板
  - `examples/` - 示例

## 核心技能

### skill-creator
最复杂的技能 - 负责创建新技能和迭代改进：
- 起草 → 测试（使用评估查看器）→ 评审 → 改进 循环
- 使用子代理并行运行评估
- 包含评分、基准测试和描述优化
- 详细工作流程见 `skills/skill-creator/SKILL.md`

### document-skills（xlsx, docx, pptx, pdf）
这些是源代码可用的（而非开源）技能，为 Claude 的文档处理能力提供支持。是带有 schema 和脚本的复杂技能参考实现。

### claude-api
多语言 SDK 文档（Python, TypeScript, Go, Java, C#, PHP, Ruby, curl）。组织为：
- 根目录 SKILL.md 用于概览
- 语言特定子目录含参考文档

### mcp-builder
构建 MCP（Model Context Protocol）服务器。含 Python 和 Node.js 实现的参考材料。

## 插件系统

`.claude-plugin/marketplace.json` 定义技能包：
- `document-skills` - Excel、Word、PowerPoint、PDF
- `example-skills` - 创意、设计和技术示例
- `claude-api` - API/SDK 文档

在 Claude Code 中安装：
```
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

## 常用操作

这是文档/代码仓库，无构建命令。常用操作：

- **创建新技能**：使用 `skill-creator` 技能引导流程
- **测试技能**：遵循 `skill-creator/SKILL.md` 中的评估工作流程
- **打包技能**：`python -m scripts.package_skill <path/to/skill-folder>`
