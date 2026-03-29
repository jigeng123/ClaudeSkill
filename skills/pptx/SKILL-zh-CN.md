# PPTX Skill (PPTX技能)

---
name: pptx
description: "Use this skill any time a .pptx file is involved in any way — as input, output, or both. This includes: creating slide decks, pitch decks, or presentations; reading, parsing, or extracting text from any .pptx file (even if the extracted content will be used elsewhere, like in an email or summary); editing, modifying, or updating existing presentations; combining or splitting slide files; working with templates, layouts, speaker notes, or comments. Trigger whenever the user mentions "deck," "slides," "presentation," or references a .pptx filename, regardless of what they plan to do with the content afterward. If a .pptx file needs to be opened, created, or touched, use this skill."
license: Proprietary. LICENSE.txt has complete terms
---

每当.pptx文件以任何方式涉及(作为输入、输出或两者)时，使用此技能。这包括:创建幻灯片、推介文稿或演示文稿;读取、解析或从任何.pptx文件提取文本(即使提取的内容将在其他地方使用，如电子邮件或摘要);编辑、修改或更新现有演示文稿;组合或拆分幻灯片文件;使用模板、布局、演讲者备注或评论。无论用户之后打算对内容做什么，只要用户提到"deck"、"slides"、"presentation"或引用.pptx文件名，就触发此技能。

---

## Quick Reference (快速参考)

| Task (任务) | Guide (指南) |
|------|-------|
| Read/analyze content (读取/分析内容) | `python -m markitdown presentation.pptx` |
| Edit or create from template (编辑或从模板创建) | Read [editing.md](editing.md) |
| Create from scratch (从头创建) | Read [pptxgenjs.md](pptxgenjs.md) |

---

## Reading Content (读取内容)

```bash
# Text extraction (文本提取)
python -m markitdown presentation.pptx

# Visual overview (视觉概览)
python scripts/thumbnail.py presentation.pptx

# Raw XML (原始XML)
python scripts/office/unpack.py presentation.pptx unpacked/
```

---

## Editing Workflow (编辑工作流程)

**Read [editing.md](editing.md) for full details. (阅读[editing.md](editing.md)获取完整详情。)**

1. 使用`thumbnail.py`分析模板
2. Unpack → manipulate slides → edit content → clean → pack (解包 → 操作幻灯片 → 编辑内容 → 清理 → 打包)

1. Analyze template with `thumbnail.py`
2. Unpack → manipulate slides → edit content → clean → pack

---

## Creating from Scratch (从头创建)

**Read [pptxgenjs.md](pptxgenjs.md) for full details. (阅读[pptxgenjs.md](pptxgenjs.md)获取完整详情。)**

当没有模板或参考演示文稿时使用。
Use when no template or reference presentation is available.

---

## Design Ideas (设计理念)

**Don't create boring slides.** Plain bullets on a white background won't impress anyone. Consider ideas from this list for each slide.

**不要创建无聊的幻灯片。** 白色背景上的纯要点不会给任何人留下深刻印象。考虑这个列表中的想法用于每张幻灯片。

### Before Starting (开始之前)

- **选择大胆的、内容相关的颜色调色板**: 调色板应该感觉是为这个主题设计的。如果将您的颜色换成完全不同的演示文稿仍然可以"工作"，那说明您没有做出足够具体的选择。
- **Pick a bold, content-informed color palette**: The palette should feel designed for THIS topic. If swapping your colors into a completely different presentation would still "work," you haven't made specific enough choices.
- **主导而非平等**: 一种颜色应该占主导地位(60-70%的视觉权重)，配合1-2种辅助色调和一种锐利强调色。切勿给所有颜色同等权重。
- **Dominance over equality**: One color should dominate (60-70% visual weight), with 1-2 supporting tones and one sharp accent. Never give all colors equal weight.
- **深/浅对比**: 标题+结论幻灯片使用深色背景，内容使用浅色("三明治"结构)。或者全程使用深色以获得高级感。
- **Dark/light contrast**: Dark backgrounds for title + conclusion slides, light for content ("sandwich" structure). Or commit to dark throughout for a premium feel.
- **Commit to a visual motif**: Pick ONE distinctive element and repeat it — rounded image frames, icons in colored circles, thick single-side borders. Carry it across every slide.
- **确定视觉主题**: 选择一个独特的元素并重复它 - 圆角图像框架、彩色圆形中的图标、粗单边边框。将其贯穿每张幻灯片。

### Color Palettes (颜色调色板)

选择匹配您主题的颜色 - 不要默认使用通用蓝色。使用这些调色板作为灵感:

Choose colors that match your topic — don't default to generic blue. Use these palettes as inspiration:

| Theme (主题) | Primary (主色) | Secondary (次要) | Accent (强调) |
|-------|---------|-----------|--------|
| **Midnight Executive** | `1E2761` (navy/海军蓝) | `CADCFC` (ice blue/冰蓝) | `FFFFFF` (white/白) |
| **Forest & Moss** | `2C5F2D` (forest/森林绿) | `97BC62` (moss/苔藓) | `F5F5F5` (cream/奶油色) |
| **Coral Energy** | `F96167` (coral/珊瑚) | `F9E795` (gold/金色) | `2F3C7E` (navy/海军蓝) |
| **Warm Terracotta** | `B85042` (terracotta/陶土) | `E7E8D1` (sand/沙色) | `A7BEAE` (sage/鼠尾草) |
| **Ocean Gradient** | `065A82` (deep blue/深蓝) | `1C7293` (teal/青色) | `21295C` (midnight/午夜) |
| **Charcoal Minimal** | `36454F` (charcoal/炭灰色) | `F2F2F2` (off-white/米白) | `212121` (black/黑色) |
| **Teal Trust** | `028090` (teal/青色) | `00A896` (seafoam/海泡石) | `02C39A` (mint/薄荷) |
| **Berry & Cream** | `6D2E46` (berry/浆果) | `A26769` (dusty rose/玫瑰灰) | `ECE2D0` (cream/奶油) |
| **Sage Calm** | `84B59F` (sage/鼠尾草) | `69A297` (eucalyptus/桉树) | `50808E` (slate/板岩) |
| **Cherry Bold** | `990011` (cherry/樱桃) | `FCF6F5` (off-white/米白) | `2F3C7E` (navy/海军蓝) |

### For Each Slide (每张幻灯片)

**Every slide needs a visual element** — image, chart, icon, or shape. Text-only slides are forgettable.

**每张幻灯片都需要视觉元素** — 图像、图表、图标或形状。纯文本幻灯片容易被遗忘。

**Layout options (布局选项):**
- Two-column (text left, illustration on right) (双栏(文本在左，插图在右))
- Icon + text rows (icon in colored circle, bold header, description below) (图标+文本行(图标在彩色圆圈中，粗体标题，下方描述))
- 2x2 or 2x3 grid (image on one side, grid of content blocks on other) (2x2或2x3网格(图像在一侧，内容块网格在另一侧))
- Half-bleed image (full left or right side) with content overlay (半出血图像(左或右全侧)带内容叠加)

**Data display (数据展示):**
- Large stat callouts (big numbers 60-72pt with small labels below) (大数字强调(60-72pt大数字，下方小标签))
- Comparison columns (before/after, pros/cons, side-by-side options) (对比列(之前/之后、优缺点、并列选项))
- Timeline or process flow (numbered steps, arrows) (时间线或流程(编号步骤、箭头))

**Visual polish (视觉修饰):**
- Icons in small colored circles next to section headers (小彩色圆圈中的图标在章节标题旁边)
- Italic accent text for key stats or taglines (斜体强调文本用于关键数据或标语)

### Typography (排版)

**Choose an interesting font pairing** — don't default to Arial. Pick a header font with personality and pair it with a clean body font.

**选择有趣的字体搭配** — 不要默认使用Arial。选择有个性的标题字体并配合干净的正文字体。

| Header Font (标题字体) | Body Font (正文字体) |
|-------------|-----------|
| Georgia | Calibri |
| Arial Black | Arial |
| Calibri | Calibri Light |
| Cambria | Calibri |
| Trebuchet MS | Calibri |
| Impact | Arial |
| Palatino | Garamond |
| Consolas | Calibri |

| Element (元素) | Size (大小) |
|---------|------|
| Slide title (幻灯片标题) | 36-44pt bold (粗体) |
| Section header (章节标题) | 20-24pt bold (粗体) |
| Body text (正文) | 14-16pt |
| Captions (说明文字) | 10-12pt muted (柔和) |

### Spacing (间距)

- 0.5" minimum margins (最小边距)
- 0.3-0.5" between content blocks (内容块之间)
- Leave breathing room—don't fill every inch (留出呼吸空间 - 不要填满每寸空间)

### Avoid (Common Mistakes) (避免(常见错误))

- **Don't repeat the same layout** — vary columns, cards, and callouts across slides
- **不要重复相同的布局** — 在幻灯片之间变化列、卡片和强调块
- **Don't center body text** — left-align paragraphs and lists; center only titles
- **不要将正文居中** — 左对齐段落和列表;只将标题居中
- **Don't skimp on size contrast** — titles need 36pt+ to stand out from 14-16pt body
- **不要吝啬大小对比** — 标题需要36pt+才能与14-16pt正文区分开来
- **Don't default to blue** — pick colors that reflect the specific topic
- **不要默认使用蓝色** — 选择反映特定主题的颜色
- **Don't mix spacing randomly** — choose 0.3" or 0.5" gaps and use consistently
- **不要随机混合间距** — 选择0.3"或0.5"间隙并一致使用
- **Don't style one slide and leave the rest plain** — commit fully or keep it simple throughout
- **不要只设计一张幻灯片而让其余的平淡** — 全程投入或保持简单
- **Don't create text-only slides** — add images, icons, charts, or visual elements; avoid plain title + bullets
- **不要创建纯文本幻灯片** — 添加图像、图标、图表或视觉元素;避免纯标题+要点
- **Don't forget text box padding** — when aligning lines or shapes with text edges, set `margin: 0` on the text box or offset the shape to account for padding
- **不要忘记文本框padding** — 当将线条或形状与文本边缘对齐时，在文本框上设置`margin: 0`或偏移形状以考虑padding
- **Don't use low-contrast elements** — icons AND text need strong contrast against the background; avoid light text on light backgrounds or dark text on dark backgrounds
- **不要使用低对比度元素** — 图标和文本都需要与背景形成强烈对比;避免浅色背景上的浅色文本或深色背景上的深色文本
- **NEVER use accent lines under titles** — these are a hallmark of AI-generated slides; use whitespace or background color instead
- **永远不要在标题下使用强调线** — 这些是AI生成幻灯片的标志;改用空白或背景颜色

---

## QA (Required) (质量保证(必需))

**Assume there are problems. Your job is to find them.**

**假设存在问题。你的工作是找到它们。**

Your first render is almost never correct. Approach QA as a bug hunt, not a confirmation step. If you found zero issues on first inspection, you weren't looking hard enough.

您的第一次渲染几乎从来都不正确。将QA作为bug搜索而不是确认步骤。如果您第一次检查时没有发现任何问题，那说明您看得不够仔细。

### Content QA (内容质量保证)

```bash
python -m markitdown output.pptx
```

Check for missing content, typos, wrong order.

检查是否缺少内容、拼写错误、顺序错误。

**When using templates, check for leftover placeholder text: (使用模板时，检查是否留有占位符文本:)**

```bash
python -m markitdown output.pptx | grep -iE "xxxx|lorem|ipsum|this.*(page|slide).*layout"
```

If grep returns results, fix them before declaring success.

如果grep返回结果，在宣布成功之前修复它们。

### Visual QA (视觉质量保证)

**⚠️ USE SUBAGENTS** — even for 2-3 slides. You've been staring at the code and will see what you expect, not what's there. Subagents have fresh eyes.

**⚠️ 使用子代理** — 即使是2-3张幻灯片。您一直盯着代码，会看到您期望的内容，而不是实际内容。子代理有新的视角。

Convert slides to images (see [Converting to Images](#converting-to-images)), then use this prompt:

将幻灯片转换为图像(参见[转换为图像](#converting-to-images))，然后使用此提示:

```
Visually inspect these slides. Assume there are issues — find them.

Look for:
- Overlapping elements (text through shapes, lines through words, stacked elements)
- Text overflow or cut off at edges/box boundaries
- Decorative lines positioned for single-line text but title wrapped to two lines
- Source citations or footers colliding with content above
- Elements too close (< 0.3" gaps) or cards/sections nearly touching
- Uneven gaps (large empty area in one place, cramped in another)
- Insufficient margin from slide edges (< 0.5")
- Columns or similar elements not aligned consistently
- Low-contrast text (e.g., light gray text on cream-colored background)
- Low-contrast icons (e.g., dark icons on dark backgrounds without a contrasting circle)
- Text boxes too narrow causing excessive wrapping
- Leftover placeholder content

For each slide, list issues or areas of concern, even if minor.

Read and analyze these images:
1. /path/to/slide-01.jpg (Expected: [brief description])
2. /path/to/slide-02.jpg (Expected: [brief description])

Report ALL issues found, including minor ones.
```

### Verification Loop (验证循环)

1. Generate slides → Convert to images → Inspect (生成幻灯片 → 转换为图像 → 检查)
2. **List issues found** (if none found, look again more critically) (列出发现的问题(如果没有发现，再仔细看))
3. Fix issues (修复问题)
4. **Re-verify affected slides** — one fix often creates another problem (重新验证受影响的幻灯片 — 一个修复通常会产生另一个问题)
5. Repeat until a full pass reveals no new issues (重复直到完整检查没有发现新问题)

**Do not declare success until you've completed at least one fix-and-verify cycle.**

**在完成至少一个修复-验证循环之前不要宣布成功。**

---

## Converting to Images (转换为图像)

Convert presentations to individual slide images for visual inspection:

将演示文稿转换为单个幻灯片图像以进行视觉检查:

```bash
python scripts/office/soffice.py --headless --convert-to pdf output.pptx
pdftoppm -jpeg -r 150 output.pdf slide
```

This creates `slide-01.jpg`, `slide-02.jpg`, etc.

这会创建`slide-01.jpg`、`slide-02.jpg`等。

To re-render specific slides after fixes:

要在修复后重新渲染特定幻灯片:

```bash
pdftoppm -jpeg -r 150 -f N -l N output.pdf slide-fixed
```

---

## Dependencies (依赖项)

- `pip install "markitdown[pptx]"` - text extraction (文本提取)
- `pip install Pillow` - thumbnail grids (缩略图网格)
- `npm install -g pptxgenjs` - creating from scratch (从头创建)
- LibreOffice (`soffice`) - PDF conversion (auto-configured for sandboxed environments via `scripts/office/soffice.py`) (PDF转换)
- Poppler (`pdftoppm`) - PDF to images (PDF转图像)

---

**关键词 (Key Terms):** PPTX (演示文稿), pptxgenjs (JS库), 模板编辑 (template editing), 幻灯片布局 (slide layouts), 缩略图 (thumbnails), 质量保证 (QA)
