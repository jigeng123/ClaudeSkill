# Editing Presentations (编辑演示文稿)

## Template-Based Workflow (基于模板的工作流程)

When using an existing presentation as a template: (当使用现有演示文稿作为模板时:)

1. **Analyze existing slides (分析现有幻灯片)**:
   ```bash
   python scripts/thumbnail.py template.pptx
   python -m markitdown template.pptx
   ```
   查看`thumbnails.jpg`以了解布局，并查看markitdown输出以了解占位符文本。
   Review `thumbnails.jpg` to see layouts, and markitdown output to see placeholder text.

2. **Plan slide mapping (规划幻灯片映射)**: For each content section, choose a template slide. (对于每个内容部分，选择模板幻灯片。)

   ⚠️ **USE VARIED LAYOUTS** — monotonous presentations are a common failure mode. Don't default to basic title + bullet slides. Actively seek out: (使用多样化的布局 — 单调的演示文稿是常见的失败模式。不要默认使用基本标题+要点幻灯片。积极寻找:)
   - Multi-column layouts (2-column, 3-column) (多列布局(2列、3列))
   - Image + text combinations (图像+文本组合)
   - Full-bleed images with text overlay (带文本叠加的全出血图像)
   - Quote or callout slides (引用或强调幻灯片)
   - Section dividers (章节分隔符)
   - Stat/number callouts (数据/数字强调)
   - Icon grids or icon + text rows (图标网格或图标+文本行)

   **Avoid (避免):** Repeating the same text-heavy layout for every slide. (每张幻灯片重复相同的文本密集布局。)

   Match content type to layout style (e.g., key points → bullet slide, team info → multi-column, testimonials → quote slide). (将内容类型与布局样式匹配(例如，关键点 → 要点幻灯片，团队信息 → 多列，推荐 → 引用幻灯片)。)

3. **Unpack (解包)**: `python scripts/office/unpack.py template.pptx unpacked/`

4. **Build presentation (构建演示文稿)** (do this yourself, not with subagents / 自己完成，不要使用子代理):
   - Delete unwanted slides (remove from `<p:sldIdLst>`) (删除不需要的幻灯片(从`<p:sldIdLst>`中删除))
   - Duplicate slides you want to reuse (`add_slide.py`) (复制要重用的幻灯片(`add_slide.py`))
   - Reorder slides in `<p:sldIdLst>` (在`<p:sldIdLst>`中重新排序幻灯片)
   - **Complete all structural changes before step 5 (在步骤5之前完成所有结构更改)**

5. **Edit content (编辑内容)**: Update text in each `slide{N}.xml`. (更新每个`slide{N}.xml`中的文本。)
   **Use subagents here if available** — slides are separate XML files, so subagents can edit in parallel. (如果可用，请在此使用子代理 — 幻灯片是单独的XML文件，因此子代理可以并行编辑。)

6. **Clean (清理)**: `python scripts/clean.py unpacked/`

7. **Pack (打包)**: `python scripts/office/pack.py unpacked/ output.pptx --original template.pptx`

---

## Scripts (脚本)

| Script (脚本) | Purpose (用途) |
|--------|---------|
| `unpack.py` | Extract and pretty-print PPTX (提取并格式化PPTX) |
| `add_slide.py` | Duplicate slide or create from layout (复制幻灯片或从布局创建) |
| `clean.py` | Remove orphaned files (删除孤立文件) |
| `pack.py` | Repack with validation (重新打包并进行验证) |
| `thumbnail.py` | Create visual grid of slides (创建幻灯片视觉网格) |

### unpack.py

```bash
python scripts/office/unpack.py input.pptx unpacked/
```

Extracts PPTX, pretty-prints XML, escapes smart quotes. (提取PPTX，格式化XML，转义智能引号。)

### add_slide.py

```bash
python scripts/add_slide.py unpacked/ slide2.xml      # Duplicate slide (复制幻灯片)
python scripts/add_slide.py unpacked/ slideLayout2.xml # From layout (从布局)
```

Prints `<p:sldId>` to add to `<p:sldIdLst>` at desired position. (打印`<p:sldId>`以添加到所需位置的`<p:sldIdLst>`。)

### clean.py

```bash
python scripts/clean.py unpacked/
```

Removes slides not in `<p:sldIdLst>`, unreferenced media, orphaned rels. (删除不在`<p:sldIdLst>`中的幻灯片、未引用的媒体、孤立的rels。)

### pack.py

```bash
python scripts/office/pack.py unpacked/ output.pptx --original input.pptx
```

Validates, repairs, condenses XML, re-encodes smart quotes. (验证、修复、压缩XML，重新编码智能引号。)

### thumbnail.py

```bash
python scripts/thumbnail.py input.pptx [output_prefix] [--cols N]
```

Creates `thumbnails.jpg` with slide filenames as labels. Default 3 columns, max 12 per grid. (创建以幻灯片文件名为标签的`thumbnails.jpg`。默认3列，每网格最多12张。)

**Use for template analysis only** (choosing layouts). For visual QA, use `soffice` + `pdftoppm` to create full-resolution individual slide images—see SKILL.md. (仅用于模板分析(选择布局)。对于视觉QA，使用`soffice` + `pdftoppm`创建全分辨率单个幻灯片图像—参见SKILL.md。)

---

## Slide Operations (幻灯片操作)

Slide order is in `ppt/presentation.xml` → `<p:sldIdLst>`. (幻灯片顺序在`ppt/presentation.xml` → `<p:sldIdLst>`中。)

**Reorder (重新排序)**: Rearrange `<p:sldId>` elements. (重新排列`<p:sldId>`元素。)

**Delete (删除)**: Remove `<p:sldId>`, then run `clean.py`. (删除`<p:sldId>`，然后运行`clean.py`。)

**Add (添加)**: Use `add_slide.py`. Never manually copy slide files—the script handles notes references, Content_Types.xml, and relationship IDs that manual copying misses. (使用`add_slide.py`。切勿手动复制幻灯片文件 — 脚本处理笔记引用、Content_Types.xml和手动复制会遗漏的关系ID。)

---

## Editing Content (编辑内容)

**Subagents (子代理):** If available, use them here (after completing step 4). Each slide is a separate XML file, so subagents can edit in parallel. In your prompt to subagents, include: (如果可用，请在此使用它们(完成步骤4后)。每张幻灯片是一个单独的XML文件，因此子代理可以并行编辑。在给子代理的提示中包括:)

- The slide file path(s) to edit (要编辑的幻灯片文件路径)
- **"Use the Edit tool for all changes" (对所有更改使用Edit工具)**
- The formatting rules and common pitfalls below (下面的格式规则和常见陷阱)

For each slide (对于每张幻灯片):
1. Read the slide's XML (读取幻灯片的XML)
2. Identify ALL placeholder content—text, images, charts, icons, captions (识别所有占位符内容 — 文本、图像、图表、图标、说明文字)
3. Replace each placeholder with final content (将每个占位符替换为最终内容)

**Use the Edit tool, not sed or Python scripts.** The Edit tool forces specificity about what to replace and where, yielding better reliability. (使用Edit工具，而不是sed或Python脚本。Edit工具强制明确要替换的内容和位置，从而获得更好的可靠性。)

### Formatting Rules (格式规则)

- **Bold all headers, subheadings, and inline labels (所有标题、副标题和内联标签加粗)**: Use `b="1"` on `<a:rPr>`. This includes: (在`<a:rPr>`上使用`b="1"`。这包括:)
  - Slide titles (幻灯片标题)
  - Section headers within a slide (幻灯片内的章节标题)
  - Inline labels like (例如内联标签，如): "Status:", "Description:" at the start of a line (在一行的开头)
- **Never use unicode bullets (•) (永远不要使用unicode项目符号(•))**: Use proper list formatting with `<a:buChar>` or `<a:buAutoNum>`
- **Bullet consistency (项目符号一致性)**: Let bullets inherit from the layout. Only specify `<a:buChar>` or `<a:buNone>`. (让项目符号继承自布局。只指定`<a:buChar>`或`<a:buNone>`。)

---

## Common Pitfalls (常见陷阱)

### Template Adaptation (模板适配)

当源内容比模板的项目少时:
When source content has fewer items than the template:
- **Remove excess elements entirely** (images, shapes, text boxes), don't just clear text (完全删除多余元素(图像、形状、文本框)，而不仅仅是清除文本)
- Check for orphaned visuals after clearing text content (清除文本内容后检查孤立的视觉效果)
- Run visual QA to catch mismatched counts (运行视觉QA以发现不匹配的数量)

当用不同长度的内容替换文本时:
When replacing text with different length content:
- **Shorter replacements**: Usually safe (较短的替换:通常安全)
- **Longer replacements**: May overflow or wrap unexpectedly (较长的替换:可能会溢出或意外换行)
- Test with visual QA after text changes (文本更改后用视觉QA测试)
- Consider truncating or splitting content to fit the template's design constraints (考虑截断或拆分内容以适应模板的设计约束)

**Template slots ≠ Source items (模板槽 ≠ 源项目)**: If template has 4 team members but source has 3 users, delete the 4th member's entire group (image + text boxes), not just the text. (如果模板有4个团队成员但源有3个用户，则删除第4个成员的整个组(图像+文本框)，而不仅仅是文本。)

### Multi-Item Content (多项目内容)

如果源有多个项目(编号列表、多个部分)，为每个创建单独的`<a:p>`元素 — 永远不要将多个项目连接成一个字符串。
If source has multiple items (numbered lists, multiple sections), create separate `<a:p>` elements for each — **never concatenate into one string**.

**❌ WRONG** — all items in one paragraph: (所有项目在一个段落中:)
```xml
<a:p>
  <a:r><a:rPr .../><a:t>Step 1: Do the first thing. Step 2: Do the second thing.</a:t></a:r>
</a:p>
```

**✅ CORRECT** — separate paragraphs with bold headers: (正确的 — 带粗体标题的单独段落:)
```xml
<a:p>
  <a:pPr algn="l"><a:lnSpc><a:spcPts val="3919"/></a:lnSpc></a:pPr>
  <a:r><a:rPr lang="en-US" sz="2799" b="1" .../><a:t>Step 1</a:t></a:r>
</a:p>
<a:p>
  <a:pPr algn="l"><a:lnSpc><a:spcPts val="3919"/></a:lnSpc></a:pPr>
  <a:r><a:rPr lang="en-US" sz="2799" .../><a:t>Do the first thing.</a:t></a:r>
</a:p>
<a:p>
  <a:pPr algn="l"><a:lnSpc><a:spcPts val="3919"/></a:lnSpc></a:pPr>
  <a:r><a:rPr lang="en-US" sz="2799" b="1" .../><a:t>Step 2</a:t></a:r>
</a:p>
<!-- continue pattern -->
```

Copy `<a:pPr>` from the original paragraph to preserve line spacing. Use `b="1"` on headers. (从原始段落复制`<a:pPr>`以保留行距。在标题上使用`b="1"`。)

### Smart Quotes (智能引号)

Handled automatically by unpack/pack. But the Edit tool converts smart quotes to ASCII. (由解包/打包自动处理。但Edit工具将智能引号转换为ASCII。)

**When adding new text with quotes, use XML entities: (当添加带引号的新文本时，使用XML实体:)**

```xml
<a:t>the &#x201C;Agreement&#x201D;</a:t>
```

| Character (字符) | Name (名称) | Unicode | XML Entity (XML实体) |
|-----------|------|---------|------------|
| `"` | Left double quote (左双引号) | U+201C | `&#x201C;` |
| `"` | Right double quote (右双引号) | U+201D | `&#x201D;` |
| `'` | Left single quote (左单引号) | U+2018 | `&#x2018;` |
| `'` | Right single quote (右单引号) | U+2019 | `&#x2019;` |

### Other (其他)

- **Whitespace (空白)**: Use `xml:space="preserve"` on `<a:t>` with leading/trailing spaces (在带有前导/尾随空格的`<a:t>`上使用`xml:space="preserve"`)
- **XML parsing (XML解析)**: Use `defusedxml.minidom`, not `xml.etree.ElementTree` (corrupts namespaces) (使用`defusedxml.minidom`，而不是`xml.etree.ElementTree`(会破坏命名空间))

---

**关键词 (Key Terms):** 演示文稿编辑 (presentation editing), 模板 (template), XML编辑 (XML editing), 占位符 (placeholder), 幻灯片操作 (slide operations), 智能引号 (smart quotes)
