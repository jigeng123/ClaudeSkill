---
name: doc-translator
description: 文档中英对照创建工具。当用户需要为文档创建中英文对照版本、翻译技术文档、或者需要关键术语标注中文翻译时使用此技能。
---

# 文档中英对照创建器 (Document Bilingual Creator)

本技能帮助创建文档的中英文对照版本，保留关键术语的中文翻译标注。

## 工作流程

### 1. 分析原文档
- 识别文档类型（Markdown、代码注释、技术文档等）
- 提取关键术语列表
- 确定需要保留的专业术语

### 2. 创建对照格式

使用以下格式之一：

**格式A：段落对照**
```markdown
## 标题 (Title)

[英文段落]

---

[中文翻译]

---

**关键词 (Key Terms):** term1 (术语1), term2 (术语2)
```

**格式B：术语表对照**
```markdown
| English | 中文 (Chinese) | 说明 |
|---------|---------------|------|
| term1   | 术语1         | 说明 |
```

### 3. 关键术语处理

关键名称必须附带中文翻译（括号标注）：
- 技术术语：API (应用程序接口), SDK (软件开发工具包), CLI (命令行工具)
- 概念名词：Skill (技能), Agent (智能体), Repository (仓库)
- 操作指令：Commit (提交), Push (推送), Pull (拉取)

### 4. 输出文件命名

对照文档命名规范：
- 原文件：`README.md`
- 对照版本：`README-zh-CN.md`

## 示例

**输入：**
```markdown
# Agent Skills

Skills are folders that Claude loads to improve task performance.
```

**输出：**
```markdown
# Agent Skills (智能体技能)

Skills (技能) are folders (文件夹) that Claude loads (加载) to improve (提升) task performance (任务性能).

---

## 智能体技能

技能是 Claude 加载的文件夹，用于提升任务执行能力。

**关键术语 (Key Terms):**
- Skill (技能)
- Agent (智能体)
- Repository (仓库)
- Performance (性能)
```

## 输出要求

1. **保留格式**：维持原文档的标题层级、列表、代码块结构
2. **术语一致性**：相同术语在整个文档中使用一致的翻译
3. **可读性**：中英文之间用视觉分隔（如 `---` 或表格）
4. **关键术语表**：长文档末尾附加术语对照表

## 执行步骤

1. 读取原始文档
2. 识别并记录关键术语（建立术语表）
3. 按段落或章节创建对照内容
4. 追加术语表（如适用）
5. 保存为 `<filename>-zh-CN.md`
