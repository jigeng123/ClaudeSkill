# PptxGenJS Tutorial (PptxGenJS教程)

## Setup & Basic Structure (设置和基本结构)

```javascript
const pptxgen = require("pptxgenjs");

let pres = new pptxgen();
pres.layout = 'LAYOUT_16x9';  // or 'LAYOUT_16x10', 'LAYOUT_4x3', 'LAYOUT_WIDE'
pres.author = 'Your Name';
pres.title = 'Presentation Title';

let slide = pres.addSlide();
slide.addText("Hello World!", { x: 0.5, y: 0.5, fontSize: 36, color: "363636" });

pres.writeFile({ fileName: "Presentation.pptx" });
```

---

## Layout Dimensions (布局尺寸)

Slide dimensions (coordinates in inches): (幻灯片尺寸(坐标单位:英寸):)
- `LAYOUT_16x9`: 10" × 5.625" (default/默认)
- `LAYOUT_16x10`: 10" × 6.25"
- `LAYOUT_4x3`: 10" × 7.5"
- `LAYOUT_WIDE`: 13.3" × 7.5"

---

## Text & Formatting (文本和格式)

```javascript
// Basic text (基本文本)
slide.addText("Simple Text", {
  x: 1, y: 1, w: 8, h: 2, fontSize: 24, fontFace: "Arial",
  color: "363636", bold: true, align: "center", valign: "middle"
});

// Character spacing (use charSpacing, not letterSpacing which is silently ignored)
// (字符间距(使用charSpacing，而不是letterSpacing，后者会被静默忽略))
slide.addText("SPACED TEXT", { x: 1, y: 1, w: 8, h: 1, charSpacing: 6 });

// Rich text arrays (富文本数组)
slide.addText([
  { text: "Bold ", options: { bold: true } },
  { text: "Italic ", options: { italic: true } }
], { x: 1, y: 3, w: 8, h: 1 });

// Multi-line text (requires breakLine: true) (多行文本(需要breakLine: true))
slide.addText([
  { text: "Line 1", options: { breakLine: true } },
  { text: "Line 2", options: { breakLine: true } },
  { text: "Line 3" }  // Last item doesn't need breakLine (最后一项不需要breakLine)
], { x: 0.5, y: 0.5, w: 8, h: 2 });

// Text box margin (internal padding) (文本框边距(内部padding))
slide.addText("Title", {
  x: 0.5, y: 0.3, w: 9, h: 0.6,
  margin: 0  // Use 0 when aligning text with other elements like shapes or icons
             // (在与形状或图标等元素对齐时使用0)
});
```

**Tip:** Text boxes have internal margin by default. Set `margin: 0` when you need text to align precisely with shapes, lines, or icons at the same x-position. (提示:文本框默认有内部边距。当需要文本与相同x位置的形状、线条或图标精确对齐时，设置`margin: 0`。)

---

## Lists & Bullets (列表和项目符号)

```javascript
// ✅ CORRECT: Multiple bullets (正确的:多个项目符号)
slide.addText([
  { text: "First item", options: { bullet: true, breakLine: true } },
  { text: "Second item", options: { bullet: true, breakLine: true } },
  { text: "Third item", options: { bullet: true } }
], { x: 0.5, y: 0.5, w: 8, h: 3 });

// ❌ WRONG: Never use unicode bullets (错误的:永远不要使用unicode项目符号)
slide.addText("• First item", { ... });  // Creates double bullets (创建双项目符号)

// Sub-items and numbered lists (子项和编号列表)
{ text: "Sub-item", options: { bullet: true, indentLevel: 1 } }
{ text: "First", options: { bullet: { type: "number" }, breakLine: true } }
```

---

## Shapes (形状)

```javascript
slide.addShape(pres.shapes.RECTANGLE, {
  x: 0.5, y: 0.8, w: 1.5, h: 3.0,
  fill: { color: "FF0000" }, line: { color: "000000", width: 2 }
});

slide.addShape(pres.shapes.OVAL, { x: 4, y: 1, w: 2, h: 2, fill: { color: "0000FF" } });

slide.addShape(pres.shapes.LINE, {
  x: 1, y: 3, w: 5, h: 0, line: { color: "FF0000", width: 3, dashType: "dash" }
});

// With transparency (带透明度)
slide.addShape(pres.shapes.RECTANGLE, {
  x: 1, y: 1, w: 3, h: 2,
  fill: { color: "0088CC", transparency: 50 }
});

// Rounded rectangle (rectRadius only works with ROUNDED_RECTANGLE, not RECTANGLE)
// (圆角矩形(rectRadius仅适用于ROUNDED_RECTANGLE，不适用于RECTANGLE))
// ⚠️ Don't pair with rectangular accent overlays — they won't cover rounded corners. Use RECTANGLE instead.
// (⚠️不要与矩形强调叠加配对 — 它们不会覆盖圆角。请改用RECTANGLE。)
slide.addShape(pres.shapes.ROUNDED_RECTANGLE, {
  x: 1, y: 1, w: 3, h: 2,
  fill: { color: "FFFFFF" }, rectRadius: 0.1
});

// With shadow (带阴影)
slide.addShape(pres.shapes.RECTANGLE, {
  x: 1, y: 1, w: 3, h: 2,
  fill: { color: "FFFFFF" },
  shadow: { type: "outer", color: "000000", blur: 6, offset: 2, angle: 135, opacity: 0.15 }
});
```

Shadow options: (阴影选项:)

| Property (属性) | Type (类型) | Range (范围) | Notes (备注) |
|----------|------|-------|-------|
| `type` | string | `"outer"`, `"inner"` | |
| `color` | string | 6-char hex (e.g. `"000000"`) | No `#` prefix, no 8-char hex — see Common Pitfalls (无`#`前缀，无8字符十六进制 — 参见常见陷阱) |
| `blur` | number | 0-100 pt | |
| `offset` | number | 0-200 pt | **Must be non-negative** — negative values corrupt the file (**必须为非负值** — 负值会损坏文件) |
| `angle` | number | 0-359 degrees | Direction the shadow falls (135 = bottom-right, 270 = upward) (阴影落下的方向(135 = 右下，270 = 向上)) |
| `opacity` | number | 0.0-1.0 | Use this for transparency, never encode in color string (使用此属性进行透明度，永远不要在颜色字符串中编码) |

To cast a shadow upward (e.g. on a footer bar), use `angle: 270` with a positive offset — do **not** use a negative offset. (要向上投射阴影(例如在页脚栏上)，使用`angle: 270`配合正偏移 — **不要**使用负偏移。)

**Note**: Gradient fills are not natively supported. Use a gradient image as a background instead. (注意:渐变填充不受原生支持。请改用渐变图像作为背景。)

---

## Images (图像)

### Image Sources (图像来源)

```javascript
// From file path (从文件路径)
slide.addImage({ path: "images/chart.png", x: 1, y: 1, w: 5, h: 3 });

// From URL (从URL)
slide.addImage({ path: "https://example.com/image.jpg", x: 1, y: 1, w: 5, h: 3 });

// From base64 (faster, no file I/O) (从base64(更快，无文件I/O))
slide.addImage({ data: "image/png;base64,iVBORw0KGgo...", x: 1, y: 1, w: 5, h: 3 });
```

### Image Options (图像选项)

```javascript
slide.addImage({
  path: "image.png",
  x: 1, y: 1, w: 5, h: 3,
  rotate: 45,              // 0-359 degrees (0-359度)
  rounding: true,          // Circular crop (圆形裁剪)
  transparency: 50,        // 0-100
  flipH: true,             // Horizontal flip (水平翻转)
  flipV: false,            // Vertical flip (垂直翻转)
  altText: "Description",  // Accessibility (无障碍)
  hyperlink: { url: "https://example.com" }
});
```

### Image Sizing Modes (图像尺寸模式)

```javascript
// Contain - fit inside, preserve ratio (包含 - 适配内部，保持比例)
{ sizing: { type: 'contain', w: 4, h: 3 } }

// Cover - fill area, preserve ratio (may crop) (覆盖 - 填充区域，保持比例(可能会裁剪))
{ sizing: { type: 'cover', w: 4, h: 3 } }

// Crop - cut specific portion (裁剪 - 裁剪特定部分)
{ sizing: { type: 'crop', x: 0.5, y: 0.5, w: 2, h: 2 } }
```

### Calculate Dimensions (preserve aspect ratio) (计算尺寸(保持宽高比))

```javascript
const origWidth = 1978, origHeight = 923, maxHeight = 3.0;
const calcWidth = maxHeight * (origWidth / origHeight);
const centerX = (10 - calcWidth) / 2;

slide.addImage({ path: "image.png", x: centerX, y: 1.2, w: calcWidth, h: maxHeight });
```

### Supported Formats (支持的格式)

- **Standard (标准)**: PNG, JPG, GIF (animated GIFs work in Microsoft 365)
- **SVG**: Works in modern PowerPoint/Microsoft 365

---

## Icons (图标)

Use react-icons to generate SVG icons, then rasterize to PNG for universal compatibility. (使用react-icons生成SVG图标，然后栅格化为PNG以获得通用兼容性。)

### Setup (设置)

```javascript
const React = require("react");
const ReactDOMServer = require("react-dom/server");
const sharp = require("sharp");
const { FaCheckCircle, FaChartLine } = require("react-icons/fa");

function renderIconSvg(IconComponent, color = "#000000", size = 256) {
  return ReactDOMServer.renderToStaticMarkup(
    React.createElement(IconComponent, { color, size: String(size) })
  );
}

async function iconToBase64Png(IconComponent, color, size = 256) {
  const svg = renderIconSvg(IconComponent, color, size);
  const pngBuffer = await sharp(Buffer.from(svg)).png().toBuffer();
  return "image/png;base64," + pngBuffer.toString("base64");
}
```

### Add Icon to Slide (将图标添加到幻灯片)

```javascript
const iconData = await iconToBase64Png(FaCheckCircle, "#4472C4", 256);

slide.addImage({
  data: iconData,
  x: 1, y: 1, w: 0.5, h: 0.5  // Size in inches (尺寸(英寸))
});
```

**Note**: Use size 256 or higher for crisp icons. The size parameter controls the rasterization resolution, not the display size on the slide (which is set by `w` and `h` in inches). (注意:使用256或更高的尺寸以获得清晰图标。size参数控制栅格化分辨率，而不是幻灯片上的显示尺寸(由`w`和`h`以英寸设置)。)

### Icon Libraries (图标库)

Install: `npm install -g react-icons react react-dom sharp` (安装:)

Popular icon sets in react-icons: (react-icons中的流行图标集:)
- `react-icons/fa` - Font Awesome
- `react-icons/md` - Material Design
- `react-icons/hi` - Heroicons
- `react-icons/bi` - Bootstrap Icons

---

## Slide Backgrounds (幻灯片背景)

```javascript
// Solid color (纯色)
slide.background = { color: "F1F1F1" };

// Color with transparency (带透明度的颜色)
slide.background = { color: "FF3399", transparency: 50 };

// Image from URL (来自URL的图像)
slide.background = { path: "https://example.com/bg.jpg" };

// Image from base64 (来自base64的图像)
slide.background = { data: "image/png;base64,iVBORw0KGgo..." };
```

---

## Tables (表格)

```javascript
slide.addTable([
  ["Header 1", "Header 2"],
  ["Cell 1", "Cell 2"]
], {
  x: 1, y: 1, w: 8, h: 2,
  border: { pt: 1, color: "999999" }, fill: { color: "F1F1F1" }
});

// Advanced with merged cells (带合并单元格的高级功能)
let tableData = [
  [{ text: "Header", options: { fill: { color: "6699CC" }, color: "FFFFFF", bold: true } }, "Cell"],
  [{ text: "Merged", options: { colspan: 2 } }]
];
slide.addTable(tableData, { x: 1, y: 3.5, w: 8, colW: [4, 4] });
```

---

## Charts (图表)

```javascript
// Bar chart (条形图)
slide.addChart(pres.charts.BAR, [{
  name: "Sales", labels: ["Q1", "Q2", "Q3", "Q4"], values: [4500, 5500, 6200, 7100]
}], {
  x: 0.5, y: 0.6, w: 6, h: 3, barDir: 'col',
  showTitle: true, title: 'Quarterly Sales'
});

// Line chart (折线图)
slide.addChart(pres.charts.LINE, [{
  name: "Temp", labels: ["Jan", "Feb", "Mar"], values: [32, 35, 42]
}], { x: 0.5, y: 4, w: 6, h: 3, lineSize: 3, lineSmooth: true });

// Pie chart (饼图)
slide.addChart(pres.charts.PIE, [{
  name: "Share", labels: ["A", "B", "Other"], values: [35, 45, 20]
}], { x: 7, y: 1, w: 5, h: 4, showPercent: true });
```

### Better-Looking Charts (更美观的图表)

Default charts look dated. Apply these options for a modern, clean appearance: (默认图表看起来过时了。应用这些选项以获得现代、干净的外观:)

```javascript
slide.addChart(pres.charts.BAR, chartData, {
  x: 0.5, y: 1, w: 9, h: 4, barDir: "col",

  // Custom colors (match your presentation palette) (自定义颜色(匹配您的演示文稿调色板))
  chartColors: ["0D9488", "14B8A6", "5EEAD4"],

  // Clean background (干净背景)
  chartArea: { fill: { color: "FFFFFF" }, roundedCorners: true },

  // Muted axis labels (柔和的轴标签)
  catAxisLabelColor: "64748B",
  valAxisLabelColor: "64748B",

  // Subtle grid (value axis only) (细微网格(仅值轴))
  valGridLine: { color: "E2E8F0", size: 0.5 },
  catGridLine: { style: "none" },

  // Data labels on bars (条形上的数据标签)
  showValue: true,
  dataLabelPosition: "outEnd",
  dataLabelColor: "1E293B",

  // Hide legend for single series (隐藏单系列的图例)
  showLegend: false,
});
```

**Key styling options: (关键样式选项:)**
- `chartColors: [...]` - hex colors for series/segments (系列/段的十六进制颜色)
- `chartArea: { fill, border, roundedCorners }` - chart background (图表背景)
- `catGridLine/valGridLine: { color, style, size }` - grid lines (`style: "none"` to hide) (网格线(设置`style: "none"`以隐藏))
- `lineSmooth: true` - curved lines (line charts) (曲线(折线图))
- `legendPos: "r"` - legend position: "b", "t", "l", "r", "tr" (图例位置)

---

## Slide Masters (幻灯片母版)

```javascript
pres.defineSlideMaster({
  title: 'TITLE_SLIDE', background: { color: '283A5E' },
  objects: [{
    placeholder: { options: { name: 'title', type: 'title', x: 1, y: 2, w: 8, h: 2 } }
  }]
});

let titleSlide = pres.addSlide({ masterName: "TITLE_SLIDE" });
titleSlide.addText("My Title", { placeholder: "title" });
```

---

## Common Pitfalls (常见陷阱)

⚠️ These issues cause file corruption, visual bugs, or broken output. Avoid them. (⚠️这些问题会导致文件损坏、视觉错误或输出错误。避免它们。)

1. **NEVER use "#" with hex colors** - causes file corruption (永远不要在十六进制颜色前加"#"-会导致文件损坏)
   ```javascript
   color: "FF0000"      // ✅ CORRECT (正确)
   color: "#FF0000"     // ❌ WRONG (错误)
   ```

2. **NEVER encode opacity in hex color strings** - 8-char colors (e.g., `"00000020"`) corrupt the file. Use the `opacity` property instead. (永远不要在十六进制颜色字符串中编码不透明度 — 8字符颜色(例如`"00000020"`)会损坏文件。请改用`opacity`属性。)
   ```javascript
   shadow: { type: "outer", blur: 6, offset: 2, color: "00000020" }          // ❌ CORRUPTS FILE (损坏文件)
   shadow: { type: "outer", blur: 6, offset: 2, color: "000000", opacity: 0.12 }  // ✅ CORRECT (正确)
   ```

3. **Use `bullet: true`** - NEVER unicode symbols like "•" (creates double bullets) (使用`bullet: true` — 永远不要使用unicode符号如"•"(会创建双项目符号))

4. **Use `breakLine: true`** between array items or text runs together (在数组项之间或文本运行时使用`breakLine: true`)

5. **Avoid `lineSpacing` with bullets** - causes excessive gaps; use `paraSpaceAfter` instead (避免将`lineSpacing`与项目符号一起使用 — 会导致过多间隙;请改用`paraSpaceAfter`)

6. **Each presentation needs fresh instance** - don't reuse `pptxgen()` objects (每个演示文稿需要新实例 — 不要重用`pptxgen()`对象)

7. **NEVER reuse option objects across calls** - PptxGenJS mutates objects in-place (e.g. converting shadow values to EMU). Sharing one object between multiple calls corrupts the second shape. (永远不要在调用之间重用选项对象 — PptxGenJS会就地改变对象(例如将阴影值转换为EMU)。在多个调用之间共享一个对象会损坏第二个形状。)
   ```javascript
   const shadow = { type: "outer", blur: 6, offset: 2, color: "000000", opacity: 0.15 };
   slide.addShape(pres.shapes.RECTANGLE, { shadow, ... });  // ❌ second call gets already-converted values (第二次调用获取已转换的值)
   slide.addShape(pres.shapes.RECTANGLE, { shadow, ... });

   const makeShadow = () => ({ type: "outer", blur: 6, offset: 2, color: "000000", opacity: 0.15 });
   slide.addShape(pres.shapes.RECTANGLE, { shadow: makeShadow(), ... });  // ✅ fresh object each time (每次新对象)
   slide.addShape(pres.shapes.RECTANGLE, { shadow: makeShadow(), ... });
   ```

8. **Don't use `ROUNDED_RECTANGLE` with accent borders** - rectangular overlay bars won't cover rounded corners. Use `RECTANGLE` instead. (不要将`ROUNDED_RECTANGLE`与强调边框一起使用 — 矩形叠加条不会覆盖圆角。请改用`RECTANGLE`。)
   ```javascript
   // ❌ WRONG: Accent bar doesn't cover rounded corners (错误:强调条不覆盖圆角)
   slide.addShape(pres.shapes.ROUNDED_RECTANGLE, { x: 1, y: 1, w: 3, h: 1.5, fill: { color: "FFFFFF" } });
   slide.addShape(pres.shapes.RECTANGLE, { x: 1, y: 1, w: 0.08, h: 1.5, fill: { color: "0891B2" } });

   // ✅ CORRECT: Use RECTANGLE for clean alignment (正确:使用RECTANGLE以获得干净的对齐)
   slide.addShape(pres.shapes.RECTANGLE, { x: 1, y: 1, w: 3, h: 1.5, fill: { color: "FFFFFF" } });
   slide.addShape(pres.shapes.RECTANGLE, { x: 1, y: 1, w: 0.08, h: 1.5, fill: { color: "0891B2" } });
   ```

---

## Quick Reference (快速参考)

- **Shapes**: RECTANGLE, OVAL, LINE, ROUNDED_RECTANGLE
- **Charts**: BAR, LINE, PIE, DOUGHNUT, SCATTER, BUBBLE, RADAR
- **Layouts**: LAYOUT_16x9 (10"×5.625"), LAYOUT_16x10, LAYOUT_4x3, LAYOUT_WIDE
- **Alignment**: "left", "center", "right"
- **Chart data labels**: "outEnd", "inEnd", "center"

---

**关键词 (Key Terms):** PptxGenJS (JavaScript PowerPoint库), 演示文稿创建 (presentation creation), 图表 (charts), 形状 (shapes), 图像 (images), 图标 (icons)
