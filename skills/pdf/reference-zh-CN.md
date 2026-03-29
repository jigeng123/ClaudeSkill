# PDF Processing Advanced Reference (PDF处理高级参考)

本文档包含高级PDF处理功能、详细示例以及主技能说明中未涵盖的其他库。

This document contains advanced PDF processing features, detailed examples, and additional libraries not covered in the main skill instructions.

---

## pypdfium2 Library (Apache/BSD License) (pypdfium2库)

### Overview (概述)

pypdfium2是PDFium(Chromium的PDF库)的Python绑定。它非常适合快速PDF渲染、图像生成，并作为PyMuPDF的替代品。

pypdfium2 is a Python binding for PDFium (Chromium's PDF library). It's excellent for fast PDF rendering, image generation, and serves as a PyMuPDF replacement.

### Render PDF to Images (将PDF渲染为图像)
```python
import pypdfium2 as pdfium
from PIL import Image

# Load PDF (加载PDF)
pdf = pdfium.PdfDocument("document.pdf")

# Render page to image (将页面渲染为图像)
page = pdf[0]  # First page (第一页)
bitmap = page.render(
    scale=2.0,  # Higher resolution (更高分辨率)
    rotation=0  # No rotation (无旋转)
)

# Convert to PIL Image (转换为PIL图像)
img = bitmap.to_pil()
img.save("page_1.png", "PNG")

# Process multiple pages (处理多个页面)
for i, page in enumerate(pdf):
    bitmap = page.render(scale=1.5)
    img = bitmap.to_pil()
    img.save(f"page_{i+1}.jpg", "JPEG", quality=90)
```

### Extract Text with pypdfium2 (使用pypdfium2提取文本)
```python
import pypdfium2 as pdfium

pdf = pdfium.PdfDocument("document.pdf")
for i, page in enumerate(pdf):
    text = page.get_text()
    print(f"Page {i+1} text length: {len(text)} chars")
```

---

## JavaScript Libraries (JavaScript库)

### pdf-lib (MIT License)

pdf-lib是一个强大的JavaScript库，用于在任何JavaScript环境中创建和修改PDF文档。

pdf-lib is a powerful JavaScript library for creating and modifying PDF documents in any JavaScript environment.

#### Load and Manipulate Existing PDF (加载和操作现有PDF)
```javascript
import { PDFDocument } from 'pdf-lib';
import fs from 'fs';

async function manipulatePDF() {
    // Load existing PDF (加载现有PDF)
    const existingPdfBytes = fs.readFileSync('input.pdf');
    const pdfDoc = await PDFDocument.load(existingPdfBytes);

    // Get page count (获取页数)
    const pageCount = pdfDoc.getPageCount();
    console.log(`Document has ${pageCount} pages`);

    // Add new page (添加新页面)
    const newPage = pdfDoc.addPage([600, 400]);
    newPage.drawText('Added by pdf-lib', {
        x: 100,
        y: 300,
        size: 16
    });

    // Save modified PDF (保存修改后的PDF)
    const pdfBytes = await pdfDoc.save();
    fs.writeFileSync('modified.pdf', pdfBytes);
}
```

#### Create Complex PDFs from Scratch (从头创建复杂PDF)
```javascript
import { PDFDocument, rgb, StandardFonts } from 'pdf-lib';
import fs from 'fs';

async function createPDF() {
    const pdfDoc = await PDFDocument.create();

    // Add fonts (添加字体)
    const helveticaFont = await pdfDoc.embedFont(StandardFonts.Helvetica);
    const helveticaBold = await pdfDoc.embedFont(StandardFonts.HelveticaBold);

    // Add page (添加页面)
    const page = pdfDoc.addPage([595, 842]); // A4 size (A4大小)
    const { width, height } = page.getSize();

    // Add text with styling (添加带样式的文本)
    page.drawText('Invoice #12345', {
        x: 50,
        y: height - 50,
        size: 18,
        font: helveticaBold,
        color: rgb(0.2, 0.2, 0.8)
    });

    // Add rectangle (header background) (添加矩形(标题背景))
    page.drawRectangle({
        x: 40,
        y: height - 100,
        width: width - 80,
        height: 30,
        color: rgb(0.9, 0.9, 0.9)
    });

    // Add table-like content (添加表格内容)
    const items = [
        ['Item', 'Qty', 'Price', 'Total'],
        ['Widget', '2', '$50', '$100'],
        ['Gadget', '1', '$75', '$75']
    ];

    let yPos = height - 150;
    items.forEach(row => {
        let xPos = 50;
        row.forEach(cell => {
            page.drawText(cell, {
                x: xPos,
                y: yPos,
                size: 12,
                font: helveticaFont
            });
            xPos += 120;
        });
        yPos -= 25;
    });

    const pdfBytes = await pdfDoc.save();
    fs.writeFileSync('created.pdf', pdfBytes);
}
```

#### Advanced Merge and Split Operations (高级合并和拆分操作)
```javascript
import { PDFDocument } from 'pdf-lib';
import fs from 'fs';

async function mergePDFs() {
    // Create new document (创建新文档)
    const mergedPdf = await PDFDocument.create();

    // Load source PDFs (加载源PDF)
    const pdf1Bytes = fs.readFileSync('doc1.pdf');
    const pdf2Bytes = fs.readFileSync('doc2.pdf');

    const pdf1 = await PDFDocument.load(pdf1Bytes);
    const pdf2 = await PDFDocument.load(pdf2Bytes);

    // Copy pages from first PDF (从第一个PDF复制页面)
    const pdf1Pages = await mergedPdf.copyPages(pdf1, pdf1.getPageIndices());
    pdf1Pages.forEach(page => mergedPdf.addPage(page));

    // Copy specific pages from second PDF (pages 0, 2, 4) (从第二个PDF复制特定页面(页面0, 2, 4))
    const pdf2Pages = await mergedPdf.copyPages(pdf2, [0, 2, 4]);
    pdf2Pages.forEach(page => mergedPdf.addPage(page));

    const mergedPdfBytes = await mergedPdf.save();
    fs.writeFileSync('merged.pdf', mergedPdfBytes);
}
```

### pdfjs-dist (Apache License)

PDF.js是Mozilla的JavaScript库，用于在浏览器中渲染PDF。

PDF.js is Mozilla's JavaScript library for rendering PDFs in the browser.

#### Basic PDF Loading and Rendering (基本PDF加载和渲染)
```javascript
import * as pdfjsLib from 'pdfjs-dist';

// Configure worker (important for performance) (配置worker(对性能很重要))
pdfjsLib.GlobalWorkerOptions.workerSrc = './pdf.worker.js';

async function renderPDF() {
    // Load PDF (加载PDF)
    const loadingTask = pdfjsLib.getDocument('document.pdf');
    const pdf = await loadingTask.promise;

    console.log(`Loaded PDF with ${pdf.numPages} pages`);

    // Get first page (获取第一页)
    const page = await pdf.getPage(1);
    const viewport = page.getViewport({ scale: 1.5 });

    // Render to canvas (渲染到canvas)
    const canvas = document.createElement('canvas');
    const context = canvas.getContext('2d');
    canvas.height = viewport.height;
    canvas.width = viewport.width;

    const renderContext = {
        canvasContext: context,
        viewport: viewport
    };

    await page.render(renderContext).promise;
    document.body.appendChild(canvas);
}
```

#### Extract Text with Coordinates (提取带坐标的文本)
```javascript
import * as pdfjsLib from 'pdfjs-dist';

async function extractText() {
    const loadingTask = pdfjsLib.getDocument('document.pdf');
    const pdf = await loadingTask.promise;

    let fullText = '';

    // Extract text from all pages (从所有页面提取文本)
    for (let i = 1; i <= pdf.numPages; i++) {
        const page = await pdf.getPage(i);
        const textContent = await page.getTextContent();

        const pageText = textContent.items
            .map(item => item.str)
            .join(' ');

        fullText += `\n--- Page ${i} ---\n${pageText}`;

        // Get text with coordinates for advanced processing (获取带坐标的文本以进行高级处理)
        const textWithCoords = textContent.items.map(item => ({
            text: item.str,
            x: item.transform[4],
            y: item.transform[5],
            width: item.width,
            height: item.height
        }));
    }

    console.log(fullText);
    return fullText;
}
```

#### Extract Annotations and Forms (提取注释和表单)
```javascript
import * as pdfjsLib from 'pdfjs-dist';

async function extractAnnotations() {
    const loadingTask = pdfjsLib.getDocument('annotated.pdf');
    const pdf = await loadingTask.promise;

    for (let i = 1; i <= pdf.numPages; i++) {
        const page = await pdf.getPage(i);
        const annotations = await page.getAnnotations();

        annotations.forEach(annotation => {
            console.log(`Annotation type: ${annotation.subtype}`);
            console.log(`Content: ${annotation.contents}`);
            console.log(`Coordinates: ${JSON.stringify(annotation.rect)}`);
        });
    }
}
```

---

## Advanced Command-Line Operations (高级命令行操作)

### poppler-utils Advanced Features (poppler-utils高级功能)

#### Extract Text with Bounding Box Coordinates (使用边界框坐标提取文本)
```bash
# Extract text with bounding box coordinates (essential for structured data)
# (提取带边界框坐标的文本(对结构化数据至关重要))
pdftotext -bbox-layout document.pdf output.xml

# The XML output contains precise coordinates for each text element
# (XML输出包含每个文本元素的精确坐标)
```

#### Advanced Image Conversion (高级图像转换)
```bash
# Convert to PNG images with specific resolution (转换为特定分辨率的PNG图像)
pdftoppm -png -r 300 document.pdf output_prefix

# Convert specific page range with high resolution (转换特定页面范围为高分辨率)
pdftoppm -png -r 600 -f 1 -l 3 document.pdf high_res_pages

# Convert to JPEG with quality setting (转换为JPEG并设置质量)
pdftoppm -jpeg -jpegopt quality=85 -r 200 document.pdf jpeg_output
```

#### Extract Embedded Images (提取嵌入图像)
```bash
# Extract all embedded images with metadata (提取所有嵌入图像及元数据)
pdfimages -j -p document.pdf page_images

# List image info without extracting (列出图像信息但不提取)
pdfimages -list document.pdf

# Extract images in their original format (以其原始格式提取图像)
pdfimages -all document.pdf images/img
```

### qpdf Advanced Features (qpdf高级功能)

#### Complex Page Manipulation (复杂页面操作)
```bash
# Split PDF into groups of pages (将PDF拆分为页面组)
qpdf --split-pages=3 input.pdf output_group_%02d.pdf

# Extract specific pages with complex ranges (提取具有复杂范围的特定页面)
qpdf input.pdf --pages input.pdf 1,3-5,8,10-end -- extracted.pdf

# Merge specific pages from multiple PDFs (从多个PDF合并特定页面)
qpdf --empty --pages doc1.pdf 1-3 doc2.pdf 5-7 doc3.pdf 2,4 -- combined.pdf
```

#### PDF Optimization and Repair (PDF优化和修复)
```bash
# Optimize PDF for web (linearize for streaming) (为Web优化PDF(流式线性化))
qpdf --linearize input.pdf optimized.pdf

# Remove unused objects and compress (删除未使用的对象并压缩)
qpdf --optimize-level=all input.pdf compressed.pdf

# Attempt to repair corrupted PDF structure (尝试修复损坏的PDF结构)
qpdf --check input.pdf
qpdf --fix-qdf damaged.pdf repaired.pdf

# Show detailed PDF structure for debugging (显示详细PDF结构以进行调试)
qpdf --show-all-pages input.pdf > structure.txt
```

#### Advanced Encryption (高级加密)
```bash
# Add password protection with specific permissions (添加具有特定权限的密码保护)
qpdf --encrypt user_pass owner_pass 256 --print=none --modify=none -- input.pdf encrypted.pdf

# Check encryption status (检查加密状态)
qpdf --show-encryption encrypted.pdf

# Remove password protection (requires password) (移除密码保护(需要密码))
qpdf --password=secret123 --decrypt encrypted.pdf decrypted.pdf
```

---

## Advanced Python Techniques (高级Python技术)

### pdfplumber Advanced Features (pdfplumber高级功能)

#### Extract Text with Precise Coordinates (提取带精确坐标的文本)
```python
import pdfplumber

with pdfplumber.open("document.pdf") as pdf:
    page = pdf.pages[0]

    # Extract all text with coordinates (提取所有带坐标的文本)
    chars = page.chars
    for char in chars[:10]:  # First 10 characters (前10个字符)
        print(f"Char: '{char['text']}' at x:{char['x0']:.1f} y:{char['y0']:.1f}")

    # Extract text by bounding box (left, top, right, bottom) (按边界框提取文本(左、上、右、下))
    bbox_text = page.within_bbox((100, 100, 400, 200)).extract_text()
```

#### Advanced Table Extraction with Custom Settings (使用自定义设置的高级表格提取)
```python
import pdfplumber
import pandas as pd

with pdfplumber.open("complex_table.pdf") as pdf:
    page = pdf.pages[0]

    # Extract tables with custom settings for complex layouts
    # (使用自定义设置提取复杂布局的表格)
    table_settings = {
        "vertical_strategy": "lines",
        "horizontal_strategy": "lines",
        "snap_tolerance": 3,
        "intersection_tolerance": 15
    }
    tables = page.extract_tables(table_settings)

    # Visual debugging for table extraction (表格提取的视觉调试)
    img = page.to_image(resolution=150)
    img.save("debug_layout.png")
```

### reportlab Advanced Features (reportlab高级功能)

#### Create Professional Reports with Tables (使用表格创建专业报告)
```python
from reportlab.platypus import SimpleDocTemplate, Table, TableStyle, Paragraph
from reportlab.lib.styles import getSampleStyleSheet
from reportlab.lib import colors

# Sample data (示例数据)
data = [
    ['Product', 'Q1', 'Q2', 'Q3', 'Q4'],
    ['Widgets', '120', '135', '142', '158'],
    ['Gadgets', '85', '92', '98', '105']
]

# Create PDF with table (创建带表格的PDF)
doc = SimpleDocTemplate("report.pdf")
elements = []

# Add title (添加标题)
styles = getSampleStyleSheet()
title = Paragraph("Quarterly Sales Report", styles['Title'])
elements.append(title)

# Add table with advanced styling (添加带高级样式的表格)
table = Table(data)
table.setStyle(TableStyle([
    ('BACKGROUND', (0, 0), (-1, 0), colors.grey),
    ('TEXTCOLOR', (0, 0), (-1, 0), colors.whitesmoke),
    ('ALIGN', (0, 0), (-1, -1), 'CENTER'),
    ('FONTNAME', (0, 0), (-1, 0), 'Helvetica-Bold'),
    ('FONTSIZE', (0, 0), (-1, 0), 14),
    ('BOTTOMPADDING', (0, 0), (-1, 0), 12),
    ('BACKGROUND', (0, 1), (-1, -1), colors.beige),
    ('GRID', (0, 0), (-1, -1), 1, colors.black)
]))
elements.append(table)

doc.build(elements)
```

---

## Complex Workflows (复杂工作流程)

### Extract Figures/Images from PDF (从PDF提取图表/图像)

#### Method 1: Using pdfimages (fastest) (方法1:使用pdfimages(最快))
```bash
# Extract all images with original quality (以原始质量提取所有图像)
pdfimages -all document.pdf images/img
```

#### Method 2: Using pypdfium2 + Image Processing (方法2:使用pypdfium2 +图像处理)
```python
import pypdfium2 as pdfium
from PIL import Image
import numpy as np

def extract_figures(pdf_path, output_dir):
    pdf = pdfium.PdfDocument(pdf_path)

    for page_num, page in enumerate(pdf):
        # Render high-resolution page (渲染高分辨率页面)
        bitmap = page.render(scale=3.0)
        img = bitmap.to_pil()

        # Convert to numpy for processing (转换为numpy进行处理)
        img_array = np.array(img)

        # Simple figure detection (non-white regions) (简单图形检测(非白色区域))
        mask = np.any(img_array != [255, 255, 255], axis=2)

        # Find contours and extract bounding boxes
        # (This is simplified - real implementation would need more sophisticated detection)
        # (查找轮廓并提取边界框(这是简化版本-实际实现需要更复杂的检测))

        # Save detected figures (保存检测到的图形)
        # ... implementation depends on specific needs
```

### Batch PDF Processing with Error Handling (带错误处理的批量PDF处理)
```python
import os
import glob
from pypdf import PdfReader, PdfWriter
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def batch_process_pdfs(input_dir, operation='merge'):
    pdf_files = glob.glob(os.path.join(input_dir, "*.pdf"))

    if operation == 'merge':
        writer = PdfWriter()
        for pdf_file in pdf_files:
            try:
                reader = PdfReader(pdf_file)
                for page in reader.pages:
                    writer.add_page(page)
                logger.info(f"Processed: {pdf_file}")
            except Exception as e:
                logger.error(f"Failed to process {pdf_file}: {e}")
                continue

        with open("batch_merged.pdf", "wb") as output:
            writer.write(output)

    elif operation == 'extract_text':
        for pdf_file in pdf_files:
            try:
                reader = PdfReader(pdf_file)
                text = ""
                for page in reader.pages:
                    text += page.extract_text()

                output_file = pdf_file.replace('.pdf', '.txt')
                with open(output_file, 'w', encoding='utf-8') as f:
                    f.write(text)
                logger.info(f"Extracted text from: {pdf_file}")

            except Exception as e:
                logger.error(f"Failed to extract text from {pdf_file}: {e}")
                continue
```

### Advanced PDF Cropping (高级PDF裁剪)
```python
from pypdf import PdfWriter, PdfReader

reader = PdfReader("input.pdf")
writer = PdfWriter()

# Crop page (left, bottom, right, top in points) (裁剪页面(左、下、右、上，单位为点))
page = reader.pages[0]
page.mediabox.left = 50
page.mediabox.bottom = 50
page.mediabox.right = 550
page.mediabox.top = 750

writer.add_page(page)
with open("cropped.pdf", "wb") as output:
    writer.write(output)
```

---

## Performance Optimization Tips (性能优化技巧)

### 1. For Large PDFs (大型PDF)
- 使用流式方法而不是将整个PDF加载到内存中
- 使用`qpdf --split-pages`拆分大文件
- 使用pypdfium2单独处理页面

- Use streaming approaches instead of loading entire PDF in memory
- Use `qpdf --split-pages` for splitting large files
- Process pages individually with pypdfium2

### 2. For Text Extraction (文本提取)
- `pdftotext -bbox-layout`是最快的纯文本提取方式
- 对结构化数据和表格使用pdfplumber
- 对于非常大的文档，避免`pypdf.extract_text()`

- `pdftotext -bbox-layout` is fastest for plain text extraction
- Use pdfplumber for structured data and tables
- Avoid `pypdf.extract_text()` for very large documents

### 3. For Image Extraction (图像提取)
- `pdfimages`比渲染页面快得多
- 预览时使用低分辨率，最终输出使用高分辨率

- `pdfimages` is much faster than rendering pages
- Use low resolution for previews, high resolution for final output

### 4. For Form Filling (表单填写)
- pdf-lib比大多数替代方案更好地维护表单结构
- 处理前预先验证表单字段

- pdf-lib maintains form structure better than most alternatives
- Pre-validate form fields before processing

### 5. Memory Management (内存管理)
```python
# Process PDFs in chunks (分块处理PDF)
def process_large_pdf(pdf_path, chunk_size=10):
    reader = PdfReader(pdf_path)
    total_pages = len(reader.pages)

    for start_idx in range(0, total_pages, chunk_size):
        end_idx = min(start_idx + chunk_size, total_pages)
        writer = PdfWriter()

        for i in range(start_idx, end_idx):
            writer.add_page(reader.pages[i])

        # Process chunk (处理块)
        with open(f"chunk_{start_idx//chunk_size}.pdf", "wb") as output:
            writer.write(output)
```

---

## Troubleshooting Common Issues (常见问题故障排除)

### Encrypted PDFs (加密PDF)
```python
# Handle password-protected PDFs (处理密码保护的PDF)
from pypdf import PdfReader

try:
    reader = PdfReader("encrypted.pdf")
    if reader.is_encrypted:
        reader.decrypt("password")
except Exception as e:
    print(f"Failed to decrypt: {e}")
```

### Corrupted PDFs (损坏的PDF)
```bash
# Use qpdf to repair (使用qpdf修复)
qpdf --check corrupted.pdf
qpdf --replace-input corrupted.pdf
```

### Text Extraction Issues (文本提取问题)
```python
# Fallback to OCR for scanned PDFs (对扫描PDF使用OCR回退)
import pytesseract
from pdf2image import convert_from_path

def extract_text_with_ocr(pdf_path):
    images = convert_from_path(pdf_path)
    text = ""
    for i, image in enumerate(images):
        text += pytesseract.image_to_string(image)
    return text
```

---

## License Information (许可证信息)

- **pypdf**: BSD License
- **pdfplumber**: MIT License
- **pypdfium2**: Apache/BSD License
- **reportlab**: BSD License
- **poppler-utils**: GPL-2 License
- **qpdf**: Apache License
- **pdf-lib**: MIT License
- **pdfjs-dist**: Apache License

---

**关键词 (Key Terms):** pypdfium2 (PDF渲染), pdf-lib (JavaScript PDF), pdfjs-dist (浏览器PDF), poppler-utils (PDF工具), qpdf (PDF操作), pdfplumber (表格提取), reportlab (PDF创建), 批处理 (batch processing), OCR (光学字符识别)
