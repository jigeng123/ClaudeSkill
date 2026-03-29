# MCP 服务器评估指南 (MCP Server Evaluation Guide)

本文档提供为 MCP 服务器创建全面评估的指导。评估测试 LLM 是否能够有效地使用您的 MCP 服务器，仅通过提供的工具回答现实的、复杂的问题。

---

This document provides guidance on creating comprehensive evaluations for MCP servers. Evaluations test whether LLMs can effectively use your MCP server to answer realistic, complex questions using only the tools provided.

---

## 快速参考 (Quick Reference)

### 评估要求 (Evaluation Requirements)
- 创建 10 个人类可读的问题
- 问题必须是只读的、独立的、非破坏性的
- 每个问题需要多个工具调用（可能数十个）
- 答案必须是单一的、可验证的值
- 答案必须是稳定的（不会随时间改变）

---

- Create 10 human-readable questions
- Questions must be READ-ONLY, INDEPENDENT, NON-DESTRUCTIVE
- Each question requires multiple tool calls (potentially dozens)
- Answers must be single, verifiable values
- Answers must be STABLE (won't change over time)

---

### 输出格式 (Output Format)
```xml
<evaluation>
   <qa_pair>
      <question>Your question here</question>
      <answer>Single verifiable answer</answer>
   </qa_pair>
</evaluation>
```

---

## 评估目的 (Purpose of Evaluations)

MCP 服务器质量的衡量标准不是服务器实现工具的程度如何，而是这些实现（输入/输出模式、文档字符串/描述、功能）能否帮助没有任何其他上下文且只能访问 MCP 服务器的 LLM 回答真实且困难的问题。

---

The measure of quality of an MCP server is NOT how well or comprehensively the server implements tools, but how well these implementations (input/output schemas, docstrings/descriptions, functionality) enable LLMs with no other context and access ONLY to the MCP servers to answer realistic and difficult questions.

---

## 评估概述 (Evaluation Overview)

创建 10 个人类可读的问题，这些问题只需要只读的、独立的、非破坏性的和幂等的操作来回答。每个问题应该是：
- 现实的
- 清晰简洁的
- 明确的
- 复杂的，可能需要数十个工具调用或步骤
- 可以用单一的、可验证的值回答，您可以提前识别

---

Create 10 human-readable questions requiring ONLY READ-ONLY, INDEPENDENT, NON-DESTRUCTIVE, and IDEMPOTENT operations to answer. Each question should be:
- Realistic
- Clear and concise
- Unambiguous
- Complex, requiring potentially dozens of tool calls or steps
- Answerable with a single, verifiable value that you identify in advance

---

## 问题指南 (Question Guidelines)

### 核心要求 (Core Requirements)

1. **问题必须独立**
   - 每个问题不应依赖任何其他问题的答案
   - 不应假设处理另一个问题时进行了先前的写操作

---

1. **Questions MUST be independent**
   - Each question should NOT depend on the answer to any other question
   - Should not assume prior write operations from processing another question

---

2. **问题只需要非破坏性和幂等的工具使用**
   - 不应指示或要求修改状态来得出正确答案

---

2. **Questions MUST require ONLY NON-DESTRUCTIVE AND IDEMPOTENT tool use**
   - Should not instruct or require modifying state to arrive at the correct answer

---

3. **问题必须是现实的、清晰的、简洁的和复杂的**
   - 必须要求另一个 LLM 使用多个（可能数十个）工具或步骤来回答

---

3. **Questions must be REALISTIC, CLEAR, CONCISE, and COMPLEX**
   - Must require another LLM to use multiple (potentially dozens of) tools or steps to answer

---

### 复杂性和深度 (Complexity and Depth)

4. **问题需要深入探索**
   - 考虑需要多个子问题和顺序工具调用的多跳问题
   - 每个步骤都应该受益于在先前问题中找到的信息

---

4. **Questions must require deep exploration**
   - Consider multi-hop questions requiring multiple sub-questions and sequential tool calls
   - Each step should benefit from information found in previous questions

---

5. **问题可能需要大量分页**
   - 可能需要分页浏览多个结果页面
   - 可能需要查询旧数据（1-2 年前的数据）以查找冷门信息
   - 问题必须是困难的

---

5. **Questions may require extensive paging**
   - May need paging through multiple pages of results
   - May require querying old data (1-2 years out-of-date) to find niche information
   - The questions must be DIFFICULT

---

6. **问题需要深入理解**
   - 而不是表面知识
   - 可以将复杂想法表述为需要证据的真/假问题
   - 可以使用多项选择格式，LLM 必须搜索不同假设

---

6. **Questions must require deep understanding**
   - Rather than surface-level knowledge
   - May pose complex ideas as True/False questions requiring evidence
   - May use multiple-choice format where LLM must search different hypotheses

---

7. **问题不能通过简单的关键词搜索解决**
   - 不要在目标内容中包含特定关键词
   - 使用同义词、相关概念或释义
   - 需要多次搜索、分析多个相关项目、提取上下文，然后得出答案

---

7. **Questions must not be solvable with straightforward keyword search**
   - Do not include specific keywords from the target content
   - Use synonyms, related concepts, or paraphrases
   - Require multiple searches, analyzing multiple related items, extracting context, then deriving the answer

---

### 工具测试 (Tool Testing)

8. **问题应该压力测试工具返回值**
   - 可能引出工具返回大型 JSON 对象或列表，使 LLM 不堪重负
   - 应该需要理解多种数据模式：
     - ID 和名称
     - 时间戳和日期时间（月、天、年、秒）
     - 文件 ID、名称、扩展名和 MIME 类型
     - URL、GID 等
   - 应该探测工具返回所有有用数据形式的能力

---

8. **Questions should stress-test tool return values**
   - May elicit tools returning large JSON objects or lists, overwhelming the LLM
   - Should require understanding multiple modalities of data:
     - IDs and names
     - Timestamps and datetimes (months, days, years, seconds)
     - File IDs, names, extensions, and mimetypes
     - URLs, GIDs, etc.
   - Should probe the tool's ability to return all useful forms of data

---

9. **问题应该主要反映真实的人类用例**
   - 人类在 LLM 辅助下会关心的信息检索任务类型

---

9. **Questions should MOSTLY reflect real human use cases**
   - The kinds of information retrieval tasks that HUMANS assisted by an LLM would care about

---

10. **问题可能需要数十个工具调用**
    - 这对上下文有限的 LLM 构成挑战
    - 鼓励 MCP 服务器工具减少返回的信息

---

10. **Questions may require dozens of tool calls**
    - This challenges LLMs with limited context
    - Encourages MCP server tools to reduce information returned

---

11. **包含模糊问题**
    - 可能是模糊的或需要关于调用哪些工具的困难决定
    - 迫使 LLM 可能犯错误或误解
    - 确保尽管存在模糊性，仍然有单一可验证的答案

---

11. **Include ambiguous questions**
    - May be ambiguous OR require difficult decisions on which tools to call
    - Force the LLM to potentially make mistakes or misinterpret
    - Ensure that despite AMBIGUITY, there is STILL A SINGLE VERIFIABLE ANSWER

---

### 稳定性 (Stability)

12. **问题设计应使答案不变**
    - 不要问依赖于"当前状态"的问题，这是动态的
    - 例如，不要计算：
      - 帖子的反应数
      - 线程的回复数
      - 频道的成员数

---

12. **Questions must be designed so the answer DOES NOT CHANGE**
    - Do not ask questions that rely on "current state" which is dynamic
    - For example, do not count:
      - Number of reactions to a post
      - Number of replies to a thread
      - Number of members in a channel

---

13. **不要让 MCP 服务器限制您创建的问题类型**
    - 创建具有挑战性和复杂性的问题
    - 某些问题可能无法用可用的 MCP 服务器工具解决
    - 问题可能需要特定输出格式（datetime vs. epoch time，JSON vs. MARKDOWN）
    - 问题可能需要数十个工具调用才能完成

---

13. **DO NOT let the MCP server RESTRICT the kinds of questions you create**
    - Create challenging and complex questions
    - Some may not be solvable with the available MCP server tools
    - Questions may require specific output formats (datetime vs. epoch time, JSON vs. MARKDOWN)
    - Questions may require dozens of tool calls to complete

---

## 答案指南 (Answer Guidelines)

### 验证 (Verification)

1. **答案必须可通过直接字符串比较验证**
   - 如果答案可以用多种格式重写，请在问题中明确指定输出格式
   - 示例："使用 YYYY/MM/DD 格式。"、"回答 True 或 False。"、"回答 A、B、C 或 D，除此之外不要回答任何内容。"
   - 答案应该是单一的、可验证的值，例如：
     - 用户 ID、用户名、显示名称、名字、姓氏
     - 频道 ID、频道名称
     - 消息 ID、字符串
     - URL、标题
     - 数值
     - 时间戳、日期时间
     - 布尔值（对于真/假问题）
     - 电子邮件地址、电话号码
     - 文件 ID、文件名、文件扩展名
     - 多项选择答案
   - 答案不需要特殊格式或复杂的结构化输出
   - 答案将使用直接字符串比较进行验证

---

1. **Answers must be VERIFIABLE via direct string comparison**
   - If the answer can be re-written in many formats, clearly specify the output format in the QUESTION
   - Examples: "Use YYYY/MM/DD.", "Respond True or False.", "Answer A, B, C, or D and nothing else."
   - Answer should be a single VERIFIABLE value such as:
     - User ID, user name, display name, first name, last name
     - Channel ID, channel name
     - Message ID, string
     - URL, title
     - Numerical quantity
     - Timestamp, datetime
     - Boolean (for True/False questions)
     - Email address, phone number
     - File ID, file name, file extension
     - Multiple choice answer
   - Answers must not require special formatting or complex, structured output
   - Answer will be verified using DIRECT STRING COMPARISON

---

### 可读性 (Readability)

2. **答案通常应优先使用人类可读的格式**
   - 示例：姓名、名字、姓氏、日期时间、文件名、消息字符串、URL、是/否、真/假、A/B/C/D
   - 而不是不透明的 ID（尽管 ID 是可以接受的）
   - 绝大多数答案应该是人类可读的

---

2. **Answers should generally prefer HUMAN-READABLE formats**
   - Examples: names, first name, last name, datetime, file name, message string, URL, yes/no, true/false, a/b/c/d
   - Rather than opaque IDs (though IDs are acceptable)
   - The VAST MAJORITY of answers should be human-readable

---

### 稳定性 (Stability)

3. **答案必须稳定/静止**
   - 查看旧内容（例如已结束的对话、已启动的项目、已回答的问题）
   - 基于"封闭"概念创建问题，这些问题将始终返回相同答案
   - 问题可以考虑固定时间窗口以避免非静止答案
   - 依赖于不太可能改变的上下文
   - 示例：如果查找论文名称，要足够具体以避免与后续发表的论文混淆

---

3. **Answers must be STABLE/STATIONARY**
   - Look at old content (e.g., conversations that have ended, projects that have launched, questions answered)
   - Create QUESTIONS based on "closed" concepts that will always return the same answer
   - Questions may ask to consider a fixed time window to insulate from non-stationary answers
   - Rely on context UNLIKELY to change
   - Example: if finding a paper name, be SPECIFIC enough so answer is not confused with papers published later

---

4. **答案必须清晰且明确**
   - 问题设计必须使答案单一、清晰
   - 答案可以通过使用 MCP 服务器工具来推导

---

4. **Answers must be CLEAR and UNAMBIGUOUS**
   - Questions must be designed so there is a single, clear answer
   - Answer can be derived from using the MCP server tools

---

### 多样性 (Diversity)

5. **答案必须多样化**
   - 答案应该是多种模式和格式的单一可验证值
   - 用户概念：用户 ID、用户名、显示名称、名字、姓氏、邮箱地址、电话号码
   - 频道概念：频道 ID、频道名称、频道主题
   - 消息概念：消息 ID、消息字符串、时间戳、月、日、年

---

5. **Answers must be DIVERSE**
   - Answer should be a single VERIFIABLE value in diverse modalities and formats
   - User concept: user ID, user name, display name, first name, last name, email address, phone number
   - Channel concept: channel ID, channel name, channel topic
   - Message concept: message ID, message string, timestamp, month, day, year

---

6. **答案不能是复杂结构**
   - 不是值列表
   - 不是复杂对象
   - 不是 ID 或字符串列表
   - 不是自然语言文本
   - 除非答案可以使用直接字符串比较直接验证
   - 并且可以真实地重现
   - LLM 以任何其他顺序或格式返回相同列表的可能性很小

---

6. **Answers must NOT be complex structures**
   - Not a list of values
   - Not a complex object
   - Not a list of IDs or strings
   - Not natural language text
   - UNLESS the answer can be straightforwardly verified using DIRECT STRING COMPARISON
   - And can be realistically reproduced
   - It should be unlikely that an LLM would return the same list in any other order or format

---

## 评估流程 (Evaluation Process)

### 步骤 1：文档检查 (Step 1: Documentation Inspection)

阅读目标 API 的文档以了解：
- 可用端点和功能
- 如果存在歧义，从网络获取额外信息
- 尽可能并行化此步骤
- 确保每个子代理只检查文件系统或网络上的文档

---

Read the documentation of the target API to understand:
- Available endpoints and functionality
- If ambiguity exists, fetch additional information from the web
- Parallelize this step AS MUCH AS POSSIBLE
- Ensure each subagent is ONLY examining documentation from the file system or on the web

---

### 步骤 2：工具检查 (Step 2: Tool Inspection)

列出 MCP 服务器中可用的工具：
- 直接检查 MCP 服务器
- 了解输入/输出模式、文档字符串和描述
- 在此阶段不要调用工具本身

---

List the tools available in the MCP server:
- Inspect the MCP server directly
- Understand input/output schemas, docstrings, and descriptions
- WITHOUT calling the tools themselves at this stage

---

### 步骤 3：培养理解 (Step 3: Developing Understanding)

重复步骤 1 和 2，直到您有良好的理解：
- 迭代多次
- 思考您想要创建的任务类型
- 完善您的理解
- 在任何阶段都不应阅读 MCP 服务器实现的代码
- 使用您的直觉和理解来创建合理的、现实的、但非常具有挑战性的任务

---

Repeat steps 1 & 2 until you have a good understanding:
- Iterate multiple times
- Think about the kinds of tasks you want to create
- Refine your understanding
- At NO stage should you READ the code of the MCP server implementation itself
- Use your intuition and understanding to create reasonable, realistic, but VERY challenging tasks

---

### 步骤 4：只读内容检查 (Step 4: Read-Only Content Inspection)

在了解 API 和工具后，使用 MCP 服务器工具：
- 仅使用只读和非破坏性操作检查内容
- 目标：识别用于创建现实问题的特定内容（例如用户、频道、消息、项目、任务）
- 不应调用任何修改状态的工具
- 不会阅读 MCP 服务器实现的代码本身
- 使用单个子代理并行化此步骤，追求独立探索
- 确保每个子代理仅执行只读、非破坏性和幂等操作
- 小心：某些工具可能返回大量数据，这会导致您耗尽上下文
- 进行渐进的、小型的和有针对性的工具调用进行探索
- 在所有工具调用请求中，使用 `limit` 参数限制结果（<10）
- 使用分页

---

After understanding the API and tools, USE the MCP server tools:
- Inspect content using READ-ONLY and NON-DESTRUCTIVE operations ONLY
- Goal: identify specific content (e.g., users, channels, messages, projects, tasks) for creating realistic questions
- Should NOT call any tools that modify state
- Will NOT read the code of the MCP server implementation itself
- Parallelize this step with individual sub-agents pursuing independent explorations
- Ensure each subagent is only performing READ-ONLY, NON-DESTRUCTIVE, and IDEMPOTENT operations
- BE CAREFUL: SOME TOOLS may return LOTS OF DATA which would cause you to run out of CONTEXT
- Make INCREMENTAL, SMALL, AND TARGETED tool calls for exploration
- In all tool call requests, use the `limit` parameter to limit results (<10)
- Use pagination

---

### 步骤 5：任务生成 (Step 5: Task Generation)

在检查内容后，创建 10 个人类可读的问题：
- LLM 应该能够使用 MCP 服务器回答这些问题
- 遵循上述所有问题和答案指南

---

After inspecting the content, create 10 human-readable questions:
- An LLM should be able to answer these with the MCP server
- Follow all question and answer guidelines above

---

## 输出格式 (Output Format)

每个问答对由一个问题和一个答案组成。输出应该是具有以下结构的 XML 文件：

---

Each QA pair consists of a question and an answer. The output should be an XML file with this structure:

---

```xml
<evaluation>
   <qa_pair>
      <question>Find the project created in Q2 2024 with the highest number of completed tasks. What is the project name?</question>
      <answer>Website Redesign</answer>
   </qa_pair>
   <qa_pair>
      <question>Search for issues labeled as "bug" that were closed in March 2024. Which user closed the most issues? Provide their username.</question>
      <answer>sarah_dev</answer>
   </qa_pair>
   <qa_pair>
      <question>Look for pull requests that modified files in the /api directory and were merged between January 1 and January 31, 2024. How many different contributors worked on these PRs?</question>
      <answer>7</answer>
   </qa_pair>
   <qa_pair>
      <question>Find the repository with the most stars that was created before 2023. What is the repository name?</question>
      <answer>data-pipeline</answer>
   </qa_pair>
</evaluation>
```

---

## 评估示例 (Evaluation Examples)

### 好的问题 (Good Questions)

**示例 1：需要深入探索的多跳问题（GitHub MCP）**
```xml
<qa_pair>
   <question>Find the repository that was archived in Q3 2023 and had previously been the most forked project in the organization. What was the primary programming language used in that repository?</question>
   <answer>Python</answer>
</qa_pair>
```

这个问题是好的，因为：
- 需要多次搜索已归档的仓库
- 需要识别归档前 fork 最多的项目
- 需要检查仓库详情以了解语言
- 答案是一个简单的、可验证的值
- 基于不会改变的 historical（封闭）数据

---

**Example 1: Multi-hop question requiring deep exploration (GitHub MCP)**
```xml
<qa_pair>
   <question>Find the repository that was archived in Q3 2023 and had previously been the most forked project in the organization. What was the primary programming language used in that repository?</question>
   <answer>Python</answer>
</qa_pair>
```

This question is good because:
- Requires multiple searches to find archived repositories
- Needs to identify which had the most forks before archival
- Requires examining repository details for the language
- Answer is a simple, verifiable value
- Based on historical (closed) data that won't change

---

**示例 2：在没有关键词匹配的情况下需要理解上下文（项目管理 MCP）**
```xml
<qa_pair>
   <question>Locate the initiative focused on improving customer onboarding that was completed in late 2023. The project lead created a retrospective document after completion. What was the lead's role title at that time?</question>
   <answer>Product Manager</answer>
</qa_pair>
```

这个问题是好的，因为：
- 不使用特定项目名称（"专注于改善客户入职的倡议"）
- 需要从特定时间范围查找已完成的项目
- 需要识别项目负责人及其角色
- 需要从回顾性文档中理解上下文
- 答案是人类可读的且稳定的
- 基于已完成的工作（不会改变）

---

**Example 2: Requires understanding context without keyword matching (Project Management MCP)**
```xml
<qa_pair>
   <question>Locate the initiative focused on improving customer onboarding that was completed in late 2023. The project lead created a retrospective document after completion. What was the lead's role title at that time?</question>
   <answer>Product Manager</answer>
</qa_pair>
```

This question is good because:
- Doesn't use specific project name ("initiative focused on improving customer onboarding")
- Requires finding completed projects from specific timeframe
- Needs to identify the project lead and their role
- Requires understanding context from retrospective documents
- Answer is human-readable and stable
- Based on completed work (won't change)

---

**示例 3：需要多个步骤的复杂聚合（问题跟踪器 MCP）**
```xml
<qa_pair>
   <question>Among all bugs reported in January 2024 that were marked as critical priority, which assignee resolved the highest percentage of their assigned bugs within 48 hours? Provide the assignee's username.</question>
   <answer>alex_eng</answer>
</qa_pair>
```

这个问题是好的，因为：
- 需要按日期、优先级和状态过滤 bug
- 需要按处理人分组并计算解决率
- 需要理解时间戳以确定 48 小时窗口
- 测试分页（可能需要处理很多 bug）
- 答案是单一用户名
- 基于特定时间范围的 historical 数据

---

**Example 3: Complex aggregation requiring multiple steps (Issue Tracker MCP)**
```xml
<qa_pair>
   <question>Among all bugs reported in January 2024 that were marked as critical priority, which assignee resolved the highest percentage of their assigned bugs within 48 hours? Provide the assignee's username.</question>
   <answer>alex_eng</answer>
</qa_pair>
```

This question is good because:
- Requires filtering bugs by date, priority, and status
- Needs to group by assignee and calculate resolution rates
- Requires understanding timestamps to determine 48-hour windows
- Tests pagination (potentially many bugs to process)
- Answer is a single username
- Based on historical data from specific time period

---

**示例 4：需要跨多种数据类型综合（CRM MCP）**
```xml
<qa_pair>
   <question>Find the account that upgraded from the Starter to Enterprise plan in Q4 2023 and had the highest annual contract value. What industry does this account operate in?</question>
   <answer>Healthcare</answer>
</qa_pair>
```

这个问题是好的，因为：
- 需要了解订阅层级变化
- 需要识别特定时间范围内的升级事件
- 需要比较合同价值
- 必须访问账户行业信息
- 答案简单且可验证
- 基于已完成的 historical 交易

---

**Example 4: Requires synthesis across multiple data types (CRM MCP)**
```xml
<qa_pair>
   <question>Find the account that upgraded from the Starter to Enterprise plan in Q4 2023 and had the highest annual contract value. What industry does this account operate in?</question>
   <answer>Healthcare</answer>
</qa_pair>
```

This question is good because:
- Requires understanding subscription tier changes
- Needs to identify upgrade events in specific timeframe
- Requires comparing contract values
- Must access account industry information
- Answer is simple and verifiable
- Based on completed historical transactions

---

### 差的问题 (Poor Questions)

**示例 1：答案随时间变化**
```xml
<qa_pair>
   <question>How many open issues are currently assigned to the engineering team?</question>
   <answer>47</answer>
</qa_pair>
```

这个问题不好，因为：
- 答案会随着问题的创建、关闭或重新分配而改变
- 不是基于稳定/静止的数据
- 依赖于动态的"当前状态"

---

**Example 1: Answer changes over time**
```xml
<qa_pair>
   <question>How many open issues are currently assigned to the engineering team?</question>
   <answer>47</answer>
</qa_pair>
```

This question is poor because:
- The answer will change as issues are created, closed, or reassigned
- Not based on stable/stationary data
- Relies on "current state" which is dynamic

---

**示例 2：太容易通过关键词搜索解决**
```xml
<qa_pair>
   <question>Find the pull request with title "Add authentication feature" and tell me who created it.</question>
   <answer>developer123</answer>
</qa_pair>
```

这个问题不好，因为：
- 可以通过直接搜索确切标题的简单关键词搜索解决
- 不需要深入探索或理解
- 不需要综合或分析

---

**Example 2: Too easy with keyword search**
```xml
<qa_pair>
   <question>Find the pull request with title "Add authentication feature" and tell me who created it.</question>
   <answer>developer123</answer>
</qa_pair>
```

This question is poor because:
- Can be solved with a straightforward keyword search for exact title
- Doesn't require deep exploration or understanding
- No synthesis or analysis needed

---

**示例 3：答案格式模糊**
```xml
<qa_pair>
   <question>List all the repositories that have Python as their primary language.</question>
   <answer>repo1, repo2, repo3, data-pipeline, ml-tools</answer>
</qa_pair>
```

这个问题不好，因为：
- 答案是一个可以任何顺序返回的列表
- 难以通过直接字符串比较验证
- LLM 可能格式不同（JSON 数组、逗号分隔、换行分隔）
- 最好问一个特定的聚合（计数）或最高级（最多星星）

---

**Example 3: Ambiguous answer format**
```xml
<qa_pair>
   <question>List all the repositories that have Python as their primary language.</question>
   <answer>repo1, repo2, repo3, data-pipeline, ml-tools</answer>
</qa_pair>
```

This question is poor because:
- Answer is a list that could be returned in any order
- Difficult to verify with direct string comparison
- LLM might format differently (JSON array, comma-separated, newline-separated)
- Better to ask for a specific aggregate (count) or superlative (most stars)

---

## 验证流程 (Verification Process)

创建评估后：

1. **检查 XML 文件**了解模式
2. **加载每个任务指令** 并行使用 MCP 服务器和工具，通过尝试自己解决任务来识别正确答案
3. **标记任何需要写或破坏性操作的操作**
4. **累积所有正确答案** 并替换文档中任何错误的答案
5. **删除任何需要写或破坏性操作的 `<qa_pair>`**

记住并行化解决任务以避免耗尽上下文，然后在最后累积所有答案并对文件进行更改。

---

After creating evaluations:

1. **Examine the XML file** to understand the schema
2. **Load each task instruction** and in parallel using the MCP server and tools, identify the correct answer by attempting to solve the task YOURSELF
3. **Flag any operations** that require WRITE or DESTRUCTIVE operations
4. **Accumulate all CORRECT answers** and replace any incorrect answers in the document
5. **Remove any `<qa_pair>`** that require WRITE or DESTRUCTIVE operations

Remember to parallelize solving tasks to avoid running out of context, then accumulate all answers and make changes to the file at the end.

---

## 创建高质量评估的技巧 (Tips for Creating Quality Evaluations)

1. **在生成任务前仔细思考和计划**
2. **在有机会的地方并行化** 以加快流程并管理上下文
3. **专注于人类实际想要完成的现实用例**
4. **创建具有挑战性的问题** 以测试 MCP 服务器能力的极限
5. **确保稳定性** 通过使用 historical 数据和封闭概念
6. **通过使用 MCP 服务器工具自己解决问题来验证答案**
7. **根据您在流程中学到的东西进行迭代和完善**

---

1. **Think Hard and Plan Ahead** before generating tasks
2. **Parallelize Where Opportunity Arises** to speed up the process and manage context
3. **Focus on Realistic Use Cases** that humans would actually want to accomplish
4. **Create Challenging Questions** that test the limits of the MCP server's capabilities
5. **Ensure Stability** by using historical data and closed concepts
6. **Verify Answers** by solving the questions yourself using the MCP server tools
7. **Iterate and Refine** based on what you learn during the process

---

## 运行评估 (Running Evaluations)

创建评估文件后，您可以使用提供的评估工具来测试您的 MCP 服务器。

---

After creating your evaluation file, you can use the provided evaluation harness to test your MCP server.

---

### 设置 (Setup)

1. **安装依赖项**

   ```bash
   pip install -r scripts/requirements.txt
   ```

   或手动安装：
   ```bash
   pip install anthropic mcp
   ```

---

1. **Install Dependencies**

   ```bash
   pip install -r scripts/requirements.txt
   ```

   Or install manually:
   ```bash
   pip install anthropic mcp
   ```

---

2. **设置 API 密钥**

   ```bash
   export ANTHROPIC_API_KEY=your_api_key_here
   ```

---

2. **Set API Key**

   ```bash
   export ANTHROPIC_API_KEY=your_api_key_here
   ```

---

## 评估文件格式 (Evaluation File Format)

评估文件使用带有 `<qa_pair>` 元素的 XML 格式：

---

Evaluation files use XML format with `<qa_pair>` elements:

---

```xml
<evaluation>
   <qa_pair>
      <question>Find the project created in Q2 2024 with the highest number of completed tasks. What is the project name?</question>
      <answer>Website Redesign</answer>
   </qa_pair>
   <qa_pair>
      <question>Search for issues labeled as "bug" that were closed in March 2024. Which user closed the most issues? Provide their username.</question>
      <answer>sarah_dev</answer>
   </qa_pair>
</evaluation>
```

---

## 运行评估 (Running Evaluations)

评估脚本（`scripts/evaluation.py`）支持三种传输类型：

**重要：**
- **stdio 传输**：评估脚本自动为您启动和管理 MCP 服务器进程。不要手动运行服务器。
- **sse/http 传输**：在运行评估之前，您必须单独启动 MCP 服务器。脚本连接到指定 URL 上已运行的服务器。

---

The evaluation script (`scripts/evaluation.py`) supports three transport types:

**Important:**
- **stdio transport**: The evaluation script automatically launches and manages the MCP server process for you. Do not run the server manually.
- **sse/http transports**: You must start the MCP server separately before running the evaluation. The script connects to the already-running server at the specified URL.

---

### 1. 本地 STDIO 服务器 (Local STDIO Server)

对于本地运行的 MCP 服务器（脚本自动启动服务器）：

---

For locally-run MCP servers (script launches the server automatically):

---

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_mcp_server.py \
  evaluation.xml
```

带环境变量：
```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_mcp_server.py \
  -e API_KEY=abc123 \
  -e DEBUG=true \
  evaluation.xml
```

---

With environment variables:
```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_mcp_server.py \
  -e API_KEY=abc123 \
  -e DEBUG=true \
  evaluation.xml
```

---

### 2. 服务器发送事件（SSE）(Server-Sent Events (SSE))

对于基于 SSE 的 MCP 服务器（您必须先启动服务器）：

---

For SSE-based MCP servers (you must start the server first):

---

```bash
python scripts/evaluation.py \
  -t sse \
  -u https://example.com/mcp \
  -H "Authorization: Bearer token123" \
  -H "X-Custom-Header: value" \
  evaluation.xml
```

---

### 3. HTTP（可流式 HTTP）(HTTP (Streamable HTTP))

对于基于 HTTP 的 MCP 服务器（您必须先启动服务器）：

---

For HTTP-based MCP servers (you must start the server first):

---

```bash
python scripts/evaluation.py \
  -t http \
  -u https://example.com/mcp \
  -H "Authorization: Bearer token123" \
  evaluation.xml
```

---

## 命令行选项 (Command-Line Options)

```
usage: evaluation.py [-h] [-t {stdio,sse,http}] [-m MODEL] [-c COMMAND]
                     [-a ARGS [ARGS ...]] [-e ENV [ENV ...]] [-u URL]
                     [-H HEADERS [HEADERS ...]] [-o OUTPUT]
                     eval_file

positional arguments:
  eval_file             Path to evaluation XML file

optional arguments:
  -h, --help            Show help message
  -t, --transport       Transport type: stdio, sse, or http (default: stdio)
  -m, --model           Claude model to use (default: claude-3-7-sonnet-20250219)
  -o, --output          Output file for report (default: print to stdout)

stdio options:
  -c, --command         Command to run MCP server (e.g., python, node)
  -a, --args            Arguments for the command (e.g., server.py)
  -e, --env             Environment variables in KEY=VALUE format

sse/http options:
  -u, --url             MCP server URL
  -H, --header          HTTP headers in 'Key: Value' format
```

---

## 输出 (Output)

评估脚本生成详细报告，包括：

- **摘要统计**：
  - 准确率（正确/总数）
  - 平均任务持续时间
  - 平均每任务工具调用次数
  - 总工具调用次数

- **每任务结果**：
  - 提示和预期响应
  - 智能体的实际响应
  - 答案是否正确（/）
  - 持续时间和工具调用详情
  - 智能体对其方法的自述
  - 智能体对其工具的反馈

---

The evaluation script generates a detailed report including:

- **Summary Statistics**:
  - Accuracy (correct/total)
  - Average task duration
  - Average tool calls per task
  - Total tool calls

- **Per-Task Results**:
  - Prompt and expected response
  - Actual response from the agent
  - Whether the answer was correct (/)
  - Duration and tool call details
  - Agent's summary of its approach
  - Agent's feedback on the tools

---

### 保存报告到文件 (Save Report to File)

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_server.py \
  -o evaluation_report.md \
  evaluation.xml
```

---

## 完整示例工作流程 (Complete Example Workflow)

以下是创建和运行评估的完整示例：

---

Here's a complete example of creating and running an evaluation:

---

1. **创建您的评估文件**（`my_evaluation.xml`）：

```xml
<evaluation>
   <qa_pair>
      <question>Find the user who created the most issues in January 2024. What is their username?</question>
      <answer>alice_developer</answer>
   </qa_pair>
   <qa_pair>
      <question>Among all pull requests merged in Q1 2024, which repository had the highest number? Provide the repository name.</question>
      <answer>backend-api</answer>
   </qa_pair>
   <qa_pair>
      <question>Find the project that was completed in December 2023 and had the longest duration from start to finish. How many days did it take?</question>
      <answer>127</answer>
   </qa_pair>
</evaluation>
```

2. **安装依赖项**：

```bash
pip install -r scripts/requirements.txt
export ANTHROPIC_API_KEY=your_api_key
```

3. **运行评估**：

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a github_mcp_server.py \
  -e GITHUB_TOKEN=ghp_xxx \
  -o github_eval_report.md \
  my_evaluation.xml
```

4. **在 `github_eval_report.md` 中查看报告**：
   - 查看哪些问题通过/失败
   - 阅读智能体对其工具的反馈
   - 识别改进领域
   - 迭代您的 MCP 服务器设计

---

1. **Create your evaluation file** (`my_evaluation.xml`):

```xml
<evaluation>
   <qa_pair>
      <question>Find the user who created the most issues in January 2024. What is their username?</question>
      <answer>alice_developer</answer>
   </qa_pair>
   <qa_pair>
      <question>Among all pull requests merged in Q1 2024, which repository had the highest number? Provide the repository name.</question>
      <answer>backend-api</answer>
   </qa_pair>
   <qa_pair>
      <question>Find the project that was completed in December 2023 and had the longest duration from start to finish. How many days did it take?</question>
      <answer>127</answer>
   </qa_pair>
</evaluation>
```

2. **Install dependencies**:

```bash
pip install -r scripts/requirements.txt
export ANTHROPIC_API_KEY=your_api_key
```

3. **Run evaluation**:

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a github_mcp_server.py \
  -e GITHUB_TOKEN=ghp_xxx \
  -o github_eval_report.md \
  my_evaluation.xml
```

4. **Review the report** in `github_eval_report.md` to:
   - See which questions passed/failed
   - Read the agent's feedback on your tools
   - Identify areas for improvement
   - Iterate on your MCP server design

---

## 故障排除 (Troubleshooting)

### 连接错误 (Connection Errors)

如果遇到连接错误：
- **STDIO**：验证命令和参数是否正确
- **SSE/HTTP**：检查 URL 是否可访问以及 headers 是否正确
- 确保任何必需的 API 密钥在环境变量或 headers 中设置

---

If you get connection errors:
- **STDIO**: Verify the command and arguments are correct
- **SSE/HTTP**: Check the URL is accessible and headers are correct
- Ensure any required API keys are set in environment variables or headers

---

### 低准确率 (Low Accuracy)

如果许多评估失败：
- 查看每个任务的智能体反馈
- 检查工具描述是否清晰全面
- 验证输入参数是否有据可查
- 考虑工具是否返回过多或过少的数据
- 确保错误消息是可操作的

---

If many evaluations fail:
- Review the agent's feedback for each task
- Check if tool descriptions are clear and comprehensive
- Verify input parameters are well-documented
- Consider whether tools return too much or too little data
- Ensure error messages are actionable

---

### 超时问题 (Timeout Issues)

如果任务超时：
- 使用更有能力的模型（例如 `claude-3-7-sonnet-20250219`）
- 检查工具是否返回过多数据
- 验证分页是否正常工作
- 考虑简化复杂问题

---

If tasks are timing out:
- Use a more capable model (e.g., `claude-3-7-sonnet-20250219`)
- Check if tools are returning too much data
- Verify pagination is working correctly
- Consider simplifying complex questions
