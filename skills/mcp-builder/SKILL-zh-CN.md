# MCP 服务器开发指南 (MCP Server Development Guide)

本指南帮助创建高质量的 MCP（Model Context Protocol，模型上下文协议）服务器，使大型语言模型能够通过设计良好的工具与外部服务进行交互。MCP 服务器的质量衡量标准是它能否有效地帮助 LLM 完成真实世界的任务。

---

This guide helps you create high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. The quality of an MCP server is measured by how well it enables LLMs to accomplish real-world tasks.

---

**关键词 (Key Terms):** MCP Server (MCP 服务器), Model Context Protocol (模型上下文协议), LLM (大型语言模型), FastMCP (Python FastMCP 框架), TypeScript SDK (TypeScript SDK)

---

## 概述 (Overview)

创建 MCP（Model Context Protocol，模型上下文协议）服务器，使大型语言模型能够通过设计良好的工具与外部服务进行交互。MCP 服务器的质量取决于这些实现（输入/输出模式、文档字符串/描述、功能）能否帮助没有任何其他上下文且只能访问 MCP 服务器的 LLM 回答真实且复杂的问题。

---

Create MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. The quality of an MCP server is measured by how well these implementations (input/output schemas, docstrings/descriptions, functionality) enable LLMs with no other context and access ONLY to the MCP servers to answer realistic and difficult questions.

---

## 流程 (Process)

### 高级工作流程 (High-Level Workflow)

创建高质量的 MCP 服务器涉及四个主要阶段：

---

Creating a high-quality MCP server involves four main phases:

---

### 阶段 1：深入研究和规划 (Phase 1: Deep Research and Planning)

#### 1.1 理解现代 MCP 设计 (Understand Modern MCP Design)

**API 覆盖范围与工作流工具的平衡：**
在全面的 API 端点覆盖和专门的工作流工具之间取得平衡。工作流工具在特定任务中可能更方便，而全面覆盖则为智能体提供了组合操作的灵活性。性能因客户端而异——某些客户端受益于组合基本工具的代码执行，而其他客户端则更适合使用高级工作流。当不确定时，优先考虑全面的 API 覆盖。

---

**API Coverage vs. Workflow Tools:**
Balance comprehensive API endpoint coverage with specialized workflow tools. Workflow tools can be more convenient for specific tasks, while comprehensive coverage gives agents flexibility to compose operations. Performance varies by client—some clients benefit from code execution that combines basic tools, while others work better with higher-level workflows. When uncertain, prioritize comprehensive API coverage.

---

**工具命名和可发现性：**
清晰、描述性的工具名称帮助智能体快速找到正确的工具。使用一致的前缀（例如 `github_create_issue`、`github_list_repos`）和面向操作的命名。

---

**Tool Naming and Discoverability:**
Clear, descriptive tool names help agents find the right tools quickly. Use consistent prefixes (e.g., `github_create_issue`, `github_list_repos`) and action-oriented naming.

---

**上下文管理：**
智能体受益于简洁的工具描述以及过滤/分页结果的能力。设计返回专注且相关数据的工具。某些客户端支持代码执行，可以帮助智能体高效地过滤和处理数据。

---

**Context Management:**
Agents benefit from concise tool descriptions and the ability to filter/paginate results. Design tools that return focused, relevant data. Some clients support code execution which can help agents filter and process data efficiently.

---

**可操作的错误消息：**
错误消息应通过具体建议和后续步骤引导智能体找到解决方案。

---

**Actionable Error Messages:**
Error messages should guide agents toward solutions with specific suggestions and next steps.

---

#### 1.2 学习 MCP 协议文档 (Study MCP Protocol Documentation)

**导航 MCP 规范：**

首先从站点地图开始查找相关页面：`https://modelcontextprotocol.io/sitemap.xml`

然后使用 `.md` 后缀获取特定页面的 markdown 格式（例如 `https://modelcontextprotocol.io/specification/draft.md`）。

---

**Navigate the MCP specification:**

Start with the sitemap to find relevant pages: `https://modelcontextprotocol.io/sitemap.xml`

Then fetch specific pages with `.md` suffix for markdown format (e.g., `https://modelcontextprotocol.io/specification/draft.md`).

---

需要查看的关键页面：
- 规范概述和架构
- 传输机制（可流式 HTTP、stdio）
- 工具、资源和提示定义

---

Key pages to review:
- Specification overview and architecture
- Transport mechanisms (streamable HTTP, stdio)
- Tool, resource, and prompt definitions

---

#### 1.3 学习框架文档 (Study Framework Documentation)

**推荐技术栈：**
- **语言**：TypeScript（高质量的 SDK 支持，在多种执行环境中兼容性良好，如 MCPB。此外，AI 模型擅长生成 TypeScript 代码受益于其广泛使用、静态类型和良好的 linting 工具）
- **传输**：远程服务器使用可流式 HTTP，使用无状态 JSON（更易于扩展和维护，与有状态会话和流式响应相对）。本地服务器使用 stdio。

---

**Recommended stack:**
- **Language**: TypeScript (high-quality SDK support and good compatibility in many execution environments e.g. MCPB. Plus AI models are good at generating TypeScript code, benefiting from its broad usage, static typing and good linting tools)
- **Transport**: Streamable HTTP for remote servers, using stateless JSON (simpler to scale and maintain, as opposed to stateful sessions and streaming responses). stdio for local servers.

---

**加载框架文档：**

- **MCP 最佳实践**：[查看最佳实践](./reference/mcp_best_practices.md) - 核心指南

---

**Load framework documentation:**

- **MCP Best Practices**: [View Best Practices](./reference/mcp_best_practices.md) - Core guidelines

---

**对于 TypeScript（推荐）：**
- **TypeScript SDK**：使用 WebFetch 加载 `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`
- [TypeScript 指南](./reference/node_mcp_server.md) - TypeScript 模式和示例

---

**For TypeScript (recommended):**
- **TypeScript SDK**: Use WebFetch to load `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`
- [TypeScript Guide](./reference/node_mcp_server.md) - TypeScript patterns and examples

---

**对于 Python：**
- **Python SDK**：使用 WebFetch 加载 `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`
- [Python 指南](./reference/python_mcp_server.md) - Python 模式和示例

---

**For Python:**
- **Python SDK**: Use WebFetch to load `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`
- [Python Guide](./reference/python_mcp_server.md) - Python patterns and examples

---

#### 1.4 规划您的实现 (Plan Your Implementation)

**理解 API：**
查看服务的 API 文档以识别关键端点、身份验证要求和数据模型。根据需要使用网络搜索和 WebFetch。

---

**Understand the API:**
Review the service's API documentation to identify key endpoints, authentication requirements, and data models. Use web search and WebFetch as needed.

---

**工具选择：**
优先考虑全面的 API 覆盖。列出要实现的端点，从最常见的操作开始。

---

**Tool Selection:**
Prioritize comprehensive API coverage. List endpoints to implement, starting with the most common operations.

---

### 阶段 2：实现 (Phase 2: Implementation)

#### 2.1 设置项目结构 (Set Up Project Structure)

请参阅特定语言指南了解项目设置：
- [TypeScript 指南](./reference/node_mcp_server.md) - 项目结构、package.json、tsconfig.json
- [Python 指南](./reference/python_mcp_server.md) - 模块组织、依赖项

---

See language-specific guides for project setup:
- [TypeScript Guide](./reference/node_mcp_server.md) - Project structure, package.json, tsconfig.json
- [Python Guide](./reference/python_mcp_server.md) - Module organization, dependencies

---

#### 2.2 实现核心基础设施 (Implement Core Infrastructure)

创建共享工具：
- 带身份验证的 API 客户端
- 错误处理助手
- 响应格式化（JSON/Markdown）
- 分页支持

---

Create shared utilities:
- API client with authentication
- Error handling helpers
- Response formatting (JSON/Markdown)
- Pagination support

---

#### 2.3 实现工具 (Implement Tools)

对于每个工具：

**输入模式：**
- 使用 Zod（TypeScript）或 Pydantic（Python）
- 包含约束和清晰描述
- 在字段描述中添加示例

---

**Input Schema:**
- Use Zod (TypeScript) or Pydantic (Python)
- Include constraints and clear descriptions
- Add examples in field descriptions

---

**输出模式：**
- 尽可能定义 `outputSchema` 以获取结构化数据
- 在工具响应中使用 `structuredContent`（TypeScript SDK 功能）
- 帮助客户端理解和处理工具输出

---

**Output Schema:**
- Define `outputSchema` where possible for structured data
- Use `structuredContent` in tool responses (TypeScript SDK feature)
- Helps clients understand and process tool outputs

---

**工具描述：**
- 功能简明摘要
- 参数描述
- 返回类型模式

---

**Tool Description:**
- Concise summary of functionality
- Parameter descriptions
- Return type schema

---

**实现：**
- I/O 操作使用 async/await
- 带可操作消息的正确错误处理
- 在适用处支持分页
- 使用现代 SDK 时同时返回文本内容和结构化数据

---

**Implementation:**
- Async/await for I/O operations
- Proper error handling with actionable messages
- Support pagination where applicable
- Return both text content and structured data when using modern SDKs

---

**注解：**
- `readOnlyHint`：true/false
- `destructiveHint`：true/false
- `idempotentHint`：true/false
- `openWorldHint`：true/false

---

**Annotations:**
- `readOnlyHint`: true/false
- `destructiveHint`: true/false
- `idempotentHint`: true/false
- `openWorldHint`: true/false

---

### 阶段 3：审查和测试 (Phase 3: Review and Test)

#### 3.1 代码质量 (Code Quality)

审查以下内容：
- 无重复代码（DRY 原则）
- 一致的错误处理
- 完整的类型覆盖
- 清晰的工具描述

---

Review for:
- No duplicated code (DRY principle)
- Consistent error handling
- Full type coverage
- Clear tool descriptions

---

#### 3.2 构建和测试 (Build and Test)

**TypeScript：**
- 运行 `npm run build` 验证编译
- 使用 MCP Inspector 测试：`npx @modelcontextprotocol/inspector`

---

**TypeScript:**
- Run `npm run build` to verify compilation
- Test with MCP Inspector: `npx @modelcontextprotocol/inspector`

---

**Python：**
- 验证语法：`python -m py_compile your_server.py`
- 使用 MCP Inspector 测试

---

**Python:**
- Verify syntax: `python -m py_compile your_server.py`
- Test with MCP Inspector

---

请参阅特定语言指南了解详细的测试方法和质量检查清单。

---

See language-specific guides for detailed testing approaches and quality checklists.

---

### 阶段 4：创建评估 (Phase 4: Create Evaluations)

在实现 MCP 服务器后，创建全面的评估以测试其有效性。

---

After implementing your MCP server, create comprehensive evaluations to test its effectiveness.

---

**加载[评估指南](./reference/evaluation.md)获取完整的评估指南。**

---

**Load [Evaluation Guide](./reference/evaluation.md) for complete evaluation guidelines.**

---

#### 4.1 理解评估目的 (Understand Evaluation Purpose)

使用评估来测试 LLM 是否能够有效地使用您的 MCP 服务器回答现实的、复杂的问题。

---

Use evaluations to test whether LLMs can effectively use your MCP server to answer realistic, complex questions.

---

#### 4.2 创建 10 个评估问题 (Create 10 Evaluation Questions)

要创建有效的评估，请按照评估指南中概述的流程进行：

1. **工具检查**：列出可用工具并了解其功能
2. **内容探索**：使用只读操作探索可用数据
3. **问题生成**：创建 10 个复杂的、现实的问题
4. **答案验证**：自己解决每个问题以验证答案

---

To create effective evaluations, follow the process outlined in the evaluation guide:

1. **Tool Inspection**: List available tools and understand their capabilities
2. **Content Exploration**: Use READ-ONLY operations to explore available data
3. **Question Generation**: Create 10 complex, realistic questions
4. **Answer Verification**: Solve each question yourself to verify answers

---

#### 4.3 评估要求 (Evaluation Requirements)

确保每个问题：
- **独立**：不依赖其他问题
- **只读**：只需要非破坏性操作
- **复杂**：需要多个工具调用和深入探索
- **现实**：基于人类会关心的真实用例
- **可验证**：可通过字符串比较验证的单一、明确答案
- **稳定**：答案不会随时间变化

---

Ensure each question is:
- **Independent**: Not dependent on other questions
- **Read-only**: Only non-destructive operations required
- **Complex**: Requiring multiple tool calls and deep exploration
- **Realistic**: Based on real use cases humans would care about
- **Verifiable**: Single, clear answer that can be verified by string comparison
- **Stable**: Answer won't change over time

---

#### 4.4 输出格式 (Output Format)

使用以下结构创建 XML 文件：

```xml
<evaluation>
  <qa_pair>
    <question>Find discussions about AI model launches with animal codenames. One model needed a specific safety designation that uses the format ASL-X. What number X was being determined for the model named after a spotted wild cat?</question>
    <answer>3</answer>
  </qa_pair>
<!-- More qa_pairs... -->
</evaluation>
```

---

Create an XML file with this structure:

```xml
<evaluation>
  <qa_pair>
    <question>Find discussions about AI model launches with animal codenames. One model needed a specific safety designation that uses the format ASL-X. What number X was being determined for the model named after a spotted wild cat?</question>
    <answer>3</answer>
  </qa_pair>
<!-- More qa_pairs... -->
</evaluation>
```

---

## 参考文件 (Reference Files)

## 文档库 (Documentation Library)

在开发过程中根据需要加载这些资源：

---

Load these resources as needed during development:

---

### 核心 MCP 文档（首先加载）(Core MCP Documentation (Load First))

- **MCP 协议**：从 `https://modelcontextprotocol.io/sitemap.xml` 的站点地图开始，然后使用 `.md` 后缀获取特定页面
- [MCP 最佳实践](./reference/mcp_best_practices.md) - 通用 MCP 指南，包括：
  - 服务器和工具命名约定
  - 响应格式指南（JSON vs Markdown）
  - 分页最佳实践
  - 传输选择（可流式 HTTP vs stdio）
  - 安全和错误处理标准

---

- **MCP Protocol**: Start with sitemap at `https://modelcontextprotocol.io/sitemap.xml`, then fetch specific pages with `.md` suffix
- [MCP Best Practices](./reference/mcp_best_practices.md) - Universal MCP guidelines including:
  - Server and tool naming conventions
  - Response format guidelines (JSON vs Markdown)
  - Pagination best practices
  - Transport selection (streamable HTTP vs stdio)
  - Security and error handling standards

---

### SDK 文档（在阶段 1/2 期间加载）(SDK Documentation (Load During Phase 1/2))

- **Python SDK**：从 `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md` 获取
- **TypeScript SDK**：从 `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md` 获取

---

- **Python SDK**: Fetch from `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`
- **TypeScript SDK**: Fetch from `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`

---

### 特定语言实现指南（在阶段 2 期间加载）(Language-Specific Implementation Guides (Load During Phase 2))

- [Python 实现指南](./reference/python_mcp_server.md) - 完整的 Python/FastMCP 指南，包括：
  - 服务器初始化模式
  - Pydantic 模型示例
  - 使用 `@mcp.tool` 的工具注册
  - 完整的工作示例
  - 质量检查清单

---

- [Python Implementation Guide](./reference/python_mcp_server.md) - Complete Python/FastMCP guide with:
  - Server initialization patterns
  - Pydantic model examples
  - Tool registration with `@mcp.tool`
  - Complete working examples
  - Quality checklist

---

- [TypeScript 实现指南](./reference/node_mcp_server.md) - 完整的 TypeScript 指南，包括：
  - 项目结构
  - Zod 模式模式
  - 使用 `server.registerTool` 的工具注册
  - 完整的工作示例
  - 质量检查清单

---

- [TypeScript Implementation Guide](./reference/node_mcp_server.md) - Complete TypeScript guide with:
  - Project structure
  - Zod schema patterns
  - Tool registration with `server.registerTool`
  - Complete working examples
  - Quality checklist

---

### 评估指南（在阶段 4 期间加载）(Evaluation Guide (Load During Phase 4))

- [评估指南](./reference/evaluation.md) - 完整的评估创建指南，包括：
  - 问题创建指南
  - 答案验证策略
  - XML 格式规范
  - 示例问题和答案
  - 使用提供的脚本运行评估

---

- [Evaluation Guide](./reference/evaluation.md) - Complete evaluation creation guide with:
  - Question creation guidelines
  - Answer verification strategies
  - XML format specifications
  - Example questions and answers
  - Running an evaluation with the provided scripts
