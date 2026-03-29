# Web Application Testing (Web 应用测试)

To test local web applications, write native Python Playwright scripts.

使用 Playwright 编写原生 Python 脚本测试本地 Web 应用程序。

---

**Helper Scripts Available (可用的辅助脚本)**:
- `scripts/with_server.py` - Manages server lifecycle (supports multiple servers)
- `scripts/with_server.py` - 管理服务器生命周期（支持多个服务器）

---

**Always run scripts with `--help` first** to see usage. DO NOT read the source until you try running the script first and find that a customized solution is absolutely necessary. These scripts can be very large and thus pollute your context window. They exist to be called directly as black-box scripts rather than ingested into your context window.

**始终首先运行带有 `--help` 的脚本**以查看用法。在首先尝试运行脚本并发现定制的解决方案绝对必要之前，不要阅读源代码。这些脚本可能非常大，因此会污染您的上下文窗口。它们存在是为了被直接调用作为黑盒脚本，而不是被摄入到您的上下文窗口中。

---

## Decision Tree: Choosing Your Approach (决策树：选择您的方法)

```
User task → Is it static HTML?
    ├─ Yes → Read HTML file directly to identify selectors
    │         ├─ Success → Write Playwright script using selectors
    │         └─ Fails/Incomplete → Treat as dynamic (below)
    │
    └─ No (dynamic webapp) → Is the server already running?
        ├─ No → Run: python scripts/with_server.py --help
        │        Then use the helper + write simplified Playwright script
        │
        └─ Yes → Reconnaissance-then-action:
            1. Navigate and wait for networkidle
            2. Take screenshot or inspect DOM
            3. Identify selectors from rendered state
            4. Execute actions with discovered selectors
```

---

```
用户任务 → 是静态 HTML 吗？
    ├─ 是 → 直接读取 HTML 文件以识别选择器
    │         ├─ 成功 → 使用选择器编写 Playwright 脚本
    │         └─ 失败/不完整 → 按动态处理（如下）
    │
    └─ 否（动态 webapp）→ 服务器已经在运行了吗？
        ├─ 否 → 运行：python scripts/with_server.py --help
        │        然后使用辅助工具 + 编写简化的 Playwright 脚本
        │
        └─ 是 → 侦察然后行动：
            1. 导航并等待 networkidle
            2. 截图或检查 DOM
            3. 从渲染状态识别选择器
            4. 使用发现的选择器执行操作
```

---

## Example: Using with_server.py (示例：使用 with_server.py)

To start a server, run `--help` first, then use the helper:

要启动服务器，首先运行 `--help`，然后使用辅助工具：

---

**Single server (单个服务器)**:
```bash
python scripts/with_server.py --server "npm run dev" --port 5173 -- python your_automation.py
```

**Multiple servers (e.g., backend + frontend) (多个服务器，例如后端 + 前端)**:
```bash
python scripts/with_server.py \
  --server "cd backend && python server.py" --port 3000 \
  --server "cd frontend && npm run dev" --port 5173 \
  -- python your_automation.py
```

---

To create an automation script, include only Playwright logic (servers are managed automatically):

要创建自动化脚本，只需包含 Playwright 逻辑（服务器自动管理）：

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True) # Always launch chromium in headless mode (始终以无头模式启动 chromium)
    page = browser.new_page()
    page.goto('http://localhost:5173') # Server already running and ready (服务器已运行并准备就绪)
    page.wait_for_load_state('networkidle') # CRITICAL: Wait for JS to execute (关键：等待 JS 执行)
    # ... your automation logic (您的自动化逻辑)
    browser.close()
```

---

## Reconnaissance-Then-Action Pattern (侦察然后行动模式)

1. **Inspect rendered DOM (检查渲染的 DOM)**:
   ```python
   page.screenshot(path='/tmp/inspect.png', full_page=True)
   content = page.content()
   page.locator('button').all()
   ```

2. **Identify selectors** from inspection results (从检查结果中识别选择器)

3. **Execute actions** using discovered selectors (使用发现的选择器执行操作)

---

## Common Pitfall (常见陷阱)

Do NOT inspect the DOM before waiting for `networkidle` on dynamic apps
DO wait for `page.wait_for_load_state('networkidle')` before inspection

在动态应用上等待 `networkidle` 之前不要检查 DOM
在检查之前一定要等待 `page.wait_for_load_state('networkidle')`

---

## Best Practices (最佳实践)

- **Use bundled scripts as black boxes** - To accomplish a task, consider whether one of the scripts available in `scripts/` can help. These scripts handle common, complex workflows reliably without cluttering the context window. Use `--help` to see usage, then invoke directly.
- **使用打包脚本作为黑盒** - 为了完成任务，考虑 `scripts/` 中可用的脚本是否可以提供帮助。这些脚本可靠地处理常见、复杂的工作流，而不会弄乱上下文窗口。使用 `--help` 查看用法，然后直接调用。

- Use `sync_playwright()` for synchronous scripts (对同步脚本使用 `sync_playwright()`)
- Always close the browser when done (完成后始终关闭浏览器)
- Use descriptive selectors: `text=`, `role=`, CSS selectors, or IDs (使用描述性选择器：`text=`、`role=`、CSS 选择器或 ID)
- Add appropriate waits: `page.wait_for_selector()` or `page.wait_for_timeout()` (添加适当的等待：`page.wait_for_selector()` 或 `page.wait_for_timeout()`)

---

## Reference Files (参考文件)

- **examples/** - Examples showing common patterns (显示常见模式的示例):
  - `element_discovery.py` - Discovering buttons, links, and inputs on a page (发现页面上的按钮、链接和输入)
  - `static_html_automation.py` - Using file:// URLs for local HTML (使用 file:// URL 处理本地 HTML)
  - `console_logging.py` - Capturing console logs during automation (在自动化期间捕获控制台日志)

---

**关键词 (Key Terms):** Playwright (Playwright 浏览器自动化框架), headless mode (无头模式), networkidle (网络空闲状态), DOM inspection (DOM 检查), selector (选择器), with_server.py (服务器管理辅助脚本)
