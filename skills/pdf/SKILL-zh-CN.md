# PDF Processing Guide (PDF处理指南)

本指南涵盖使用Python库和命令行工具进行的基本PDF处理操作。如需高级功能、JavaScript库和详细示例，请参阅REFERENCE.md。如需填写PDF表单，请阅读FORMS.md并遵循其说明。

This guide covers essential PDF processing operations using Python libraries and command-line tools. For advanced features, JavaScript libraries, and detailed examples, see REFERENCE.md. If you need to fill out a PDF form, read FORMS.md and follow its instructions.

---

## Overview (概述)

本指南涵盖使用Python库和命令行工具进行的基本PDF处理操作。如需高级功能、JavaScript库和详细示例，请参阅REFERENCE.md。如需填写PDF表单，请阅读FORMS.md并遵循其说明。

This guide covers essential PDF processing operations using Python libraries and command-line tools. For advanced features, JavaScript libraries, and detailed examples, see REFERENCE.md. If you need to fill out a PDF form, read FORMS.md and follow its instructions.

---

## Quick Start (快速开始)

```python
from pypdf import PdfReader, PdfWriter

# Read a PDF (读取PDF)
reader = PdfReader("document.pdf")
print(f"Pages: {len(reader.pages)}")

# Extract text (提取文本)
text = ""
for page in reader.pages:
    text += page.extract_text()
```

---

## Python Libraries (Python库)

### pypdf - Basic Operations (基本操作)

#### Merge PDFs (合并PDF)
```python
from pypdf import PdfWriter, PdfReader

writer = PdfWriter()
for pdf_file in ["doc1.pdf", "doc2.pdf", "doc3.pdf"]:
    reader = PdfReader(pdf_file)
    for page in reader.pages:
        writer.add_page(page)

with open("merged.pdf", "wb") as output:
    writer.write(output)
```

#### Split PDF (拆分PDF)
```python
reader = PdfReader("input.pdf")
for i, page in enumerate(reader.pages):
    writer = PdfWriter()
    writer.add_page(page)
    with open(f"page_{i+1}.pdf", "wb") as output:
        writer.write(output)
```

#### Extract Metadata (提取元数据)
```python
reader = PdfReader("document.pdf")
meta = reader.metadata
print(f"Title: {meta.title}")
print(f"Author: {meta.author}")
print(f"Subject: {meta.subject}")
print(f"Creator: {meta.creator}")
```

#### Rotate Pages (旋转页面)
```python
reader = PdfReader("input.pdf")
writer = PdfWriter()

page = reader.pages[0]
page.rotate(90)  # Rotate 90 degrees clockwise (顺时针旋转90度)
writer.add_page(page)

with open("rotated.pdf", "wb") as output:
    writer.write(output)
```

### pdfplumber - Text and Table Extraction (文本和表格提取)

#### Extract Text with Layout (提取保持布局的文本)
```python
import pdfplumber

with pdfplumber.open("document.pdf") as pdf:
    for page in pdf.pages:
        text = page.extract_text()
        print(text)
```

#### Extract Tables (提取表格)
```python
with pdfplumber.open("document.pdf") as pdf:
    for i, page in enumerate(pdf.pages):
        tables = page.extract_tables()
        for j, table in enumerate(tables):
            print(f"Table {j+1} on page {i+1}:")
            for row in table:
                print(row)
```

#### Advanced Table Extraction (高级表格提取)
```python
import pandas as pd

with pdfplumber.open("document.pdf") as pdf:
    all_tables = []
    for page in pdf.pages:
        tables = page.extract_tables()
        for table in tables:
            if table:  # Check if table is not empty (检查表格是否为空)
                df = pd.DataFrame(table[1:], columns=table[0])
                all_tables.append(df)

# Combine all tables (合并所有表格)
if all_tables:
    combined_df = pd.concat(all_tables, ignore_index=True)
    combined_df.to_excel("extracted_tables.xlsx", index=False)
```

### reportlab - Create PDFs (创建PDF)

#### Basic PDF Creation (基本PDF创建)
```python
from reportlab.lib.pagesizes import letter
from reportlab.pdfgen import canvas

c = canvas.Canvas("hello.pdf", pagesize=letter)
width, height = letter

# Add text (添加文本)
c.drawString(100, height - 100, "Hello World!")
c.drawString(100, height - 120, "This is a PDF created with reportlab")

# Add a line (添加线条)
c.line(100, height - 140, 400, height - 140)

# Save (保存)
c.save()
```

#### Create PDF with Multiple Pages (创建多页PDF)
```python
from reportlab.lib.pagesizes import letter
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, PageBreak
from reportlab.lib.styles import getSampleStyleSheet

doc = SimpleDocTemplate("report.pdf", pagesize=letter)
styles = getSampleStyleSheet()
story = []

# Add content (添加内容)
title = Paragraph("Report Title", styles['Title'])
story.append(title)
story.append(Spacer(1, 12))

body = Paragraph("This is the body of the report. " * 20, styles['Normal'])
story.append(body)
story.append(PageBreak())

# Page 2 (第2页)
story.append(Paragraph("Page 2", styles['Heading1']))
story.append(Paragraph("Content for page 2", styles['Normal']))

# Build PDF (构建PDF)
doc.build(story)
```

#### Subscripts and Superscripts (下标和上标)

**重要提示**: 切勿在ReportLab PDF中使用Unicode下标/上标字符(₀₁₂₃₄₅₆₇₈₉, ⁰¹²³⁴⁵⁶⁷⁸⁹)。内置字体不包含这些字形，会导致它们渲染为纯黑色方块。

**IMPORTANT**: Never use Unicode subscript/superscript characters (₀₁₂₃₄₅₆₇₈₉, ⁰¹²³⁴⁵⁶⁷⁸⁹) in ReportLab PDFs. The built-in fonts do not include these glyphs, causing them to render as solid black boxes.

请改用ReportLab的XML标记标签:

Instead, use ReportLab's XML markup tags in Paragraph objects:
```python
from reportlab.platypus import Paragraph
from reportlab.lib.styles import getSampleStyleSheet

styles = getSampleStyleSheet()

# Subscripts: use <sub> tag (下标:使用<sub>标签)
chemical = Paragraph("H<sub>2</sub>O", styles['Normal'])

# Superscripts: use <super> tag (上标:使用<super>标签)
squared = Paragraph("x<super>2</super> + y<super>2</super>", styles['Normal'])
```

对于Canvas绘制的文本(不是Paragraph对象)，手动调整字体大小和位置，而不是使用Unicode下标/上标。

For canvas-drawn text (not Paragraph objects), manually adjust font the size and position rather than using Unicode subscripts/superscripts.

---

## Command-Line Tools (命令行工具)

### pdftotext (poppler-utils)
```bash
# Extract text (提取文本)
pdftotext input.pdf output.txt

# Extract text preserving layout (提取保持布局的文本)
pdftotext -layout input.pdf output.txt

# Extract specific pages (提取特定页面)
pdftotext -f 1 -l 5 input.pdf output.txt  # Pages 1-5 (第1-5页)
```

### qpdf
```bash
# Merge PDFs (合并PDF)
qpdf --empty --pages file1.pdf file2.pdf -- merged.pdf

# Split pages (拆分页面)
qpdf input.pdf --pages . 1-5 -- pages1-5.pdf
qpdf input.pdf --pages . 6-10 -- pages6-10.pdf

# Rotate pages (旋转页面)
qpdf input.pdf output.pdf --rotate=+90:1  # Rotate page 1 by 90 degrees (将第1页旋转90度)

# Remove password (移除密码)
qpdf --password=mypassword --decrypt encrypted.pdf decrypted.pdf
```

### pdftk (if available) (如可用)
```bash
# Merge (合并)
pdftk file1.pdf file2.pdf cat output merged.pdf

# Split (拆分)
pdftk input.pdf burst

# Rotate (旋转)
pdftk input.pdf rotate 1east output rotated.pdf
```

---

## Common Tasks (常见任务)

### Extract Text from Scanned PDFs (从扫描PDF提取文本)
```python
# Requires: pip install pytesseract pdf2image
import pytesseract
from pdf2image import convert_from_path

# Convert PDF to images (将PDF转换为图像)
images = convert_from_path('scanned.pdf')

# OCR each page (对每页进行OCR)
text = ""
for i, image in enumerate(images):
    text += f"Page {i+1}:\n"
    text += pytesseract.image_to_string(image)
    text += "\n\n"

print(text)
```

### Add Watermark (添加水印)
```python
from pypdf import PdfReader, PdfWriter

# Create watermark (or load existing) (创建水印或加载现有水印)
watermark = PdfReader("watermark.pdf").pages[0]

# Apply to all pages (应用到所有页面)
reader = PdfReader("document.pdf")
writer = PdfWriter()

for page in reader.pages:
    page.merge_page(watermark)
    writer.add_page(page)

with open("watermarked.pdf", "wb") as output:
    writer.write(output)
```

### Extract Images (提取图像)
```bash
# Using pdfimages (poppler-utils)
pdfimages -j input.pdf output_prefix

# This extracts all images as output_prefix-000.jpg, output_prefix-001.jpg, etc.
# (这将所有图像提取为output_prefix-000.jpg、output_prefix-001.jpg等)
```

### Password Protection (密码保护)
```python
from pypdf import PdfReader, PdfWriter

reader = PdfReader("input.pdf")
writer = PdfWriter()

for page in reader.pages:
    writer.add_page(page)

# Add password (添加密码)
writer.encrypt("userpassword", "ownerpassword")

with open("encrypted.pdf", "wb") as output:
    writer.write(output)
```

---

## Quick Reference (快速参考)

| Task (任务) | Best Tool (最佳工具) | Command/Code (命令/代码) |
|-------------|---------------------|--------------------------|
| Merge PDFs (合并PDF) | pypdf | `writer.add_page(page)` |
| Split PDFs (拆分PDF) | pypdf | One page per file (每文件一页) |
| Extract text (提取文本) | pdfplumber | `page.extract_text()` |
| Extract tables (提取表格) | pdfplumber | `page.extract_tables()` |
| Create PDFs (创建PDF) | reportlab | Canvas or Platypus |
| Command line merge (命令行合并) | qpdf | `qpdf --empty --pages ...` |
| OCR scanned PDFs (扫描PDF的OCR) | pytesseract | Convert to image first (先转换为图像) |
| Fill PDF forms (填写PDF表单) | pdf-lib or pypdf (见FORMS.md) | See FORMS.md (见FORMS.md) |

---

## Next Steps (后续步骤)

- 如需高级pypdfium2用法，请参阅REFERENCE.md
- For JavaScript libraries (pdf-lib), see REFERENCE.md
- 如需填写PDF表单，请遵循FORMS.md中的说明
- If you need to fill out a PDF form, follow the instructions in FORMS.md
- 如需故障排除指南，请参阅REFERENCE.md
- For troubleshooting guides, see REFERENCE.md

---

**关键词 (Key Terms):** PDF处理 (PDF processing), pypdf (Python PDF库), pdfplumber (PDF表格提取), reportlab (PDF创建), pdftotext (文本提取), qpdf (PDF操作), 表单填写 (form filling)
