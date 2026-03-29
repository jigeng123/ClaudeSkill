# PDF Forms Guide (PDF表单填写指南)

**CRITICAL: You MUST complete these steps in order. Do not skip ahead to writing code.**

**重要提示: 必须按顺序完成这些步骤。不要跳到编写代码的步骤。**

如果您需要填写PDF表单，首先检查PDF是否具有可填写的表单字段。从本文件目录运行此脚本:
`python scripts/check_fillable_fields <file.pdf>`，然后根据结果转到"可填写字段"或"非可填写字段"部分，并遵循相应说明。

If you need to fill out a PDF form, first check to see if the PDF has fillable form fields. Run this script from this file's directory:
 `python scripts/check_fillable_fields <file.pdf>`, and depending on the result go to either the "Fillable fields" or "Non-fillable fields" and follow those instructions.

---

# Fillable fields (可填写字段)

如果PDF具有可填写的表单字段:
If the PDF has fillable form fields:
- 从本文件目录运行此脚本: `python scripts/extract_form_field_info.py <input.pdf> <field_info.json>`。它将创建一个JSON文件，包含以下格式的字段列表:
- Run this script from this file's directory: `python scripts/extract_form_field_info.py <input.pdf> <field_info.json>`. It will create a JSON file with a list of fields in this format:
```
[
  {
    "field_id": (字段的唯一ID),
    "page": (页码，从1开始),
    "rect": ([左、下、右、上]边界框，PDF坐标，y=0在页面底部),
    "type": ("text", "checkbox", "radio_group", or "choice"),
  },
  // 复选框具有"checked_value"和"unchecked_value"属性:
  // Checkboxes have "checked_value" and "unchecked_value" properties:
  {
    "field_id": (字段的唯一ID),
    "page": (页码，从1开始),
    "type": "checkbox",
    "checked_value": (将此值设置为字段以勾选复选框),
    "unchecked_value": (将此值设置为字段以取消勾选复选框),
  },
  // 单选按钮组具有"radio_options"列表，包含可能的选项:
  // Radio groups have a "radio_options" list with the possible choices.
  {
    "field_id": (字段的唯一ID),
    "page": (页码，从1开始),
    "type": "radio_group",
    "radio_options": [
      {
        "value": (将此值设置为字段以选择此单选选项),
        "rect": (此选项的单选按钮边界框)
      },
      // 其他单选选项
    ]
  },
  // 多选字段具有"choice_options"列表，包含可能的选项:
  // Multiple choice fields have a "choice_options" list with the possible choices:
  {
    "field_id": (字段的唯一ID),
    "page": (页码，从1开始),
    "type": "choice",
    "choice_options": [
      {
        "value": (将此值设置为字段以选择此选项),
        "text": (选项的显示文本)
      },
      // 其他选择选项
    ],
  }
]
```
- 使用此脚本将PDF转换为PNG(每页一张图像)(从本文件目录运行):
- Convert the PDF to PNGs (one image for each page) with this script (run from this file's directory):
`python scripts/convert_pdf_to_images.py <file.pdf> <output_directory>`
然后分析图像以确定每个表单字段的用途(确保将PDF坐标边界框转换为图像坐标)。
Then analyze the images to determine the purpose of each form field (make sure to convert the bounding box PDF coordinates to image coordinates).
- 在此格式的`field_values.json`文件中创建要为每个字段输入的值:
- Create a `field_values.json` file in this format with the values to be entered for each field:
```
[
  {
    "field_id": "last_name", // 必须与`extract_form_field_info.py`中的field_id匹配
    "description": "用户的姓",
    "page": 1, // 必须与field_info.json中的"page"值匹配
    "value": "Simpson"
  },
  {
    "field_id": "Checkbox12",
    "description": "如果用户年满18岁或以上则勾选此复选框",
    "page": 1,
    "value": "/On" // 如果这是复选框，使用其"checked_value"值来勾选。如果是单选按钮组，使用"radio_options"中"value"值之一。
  },
  // 更多字段
]
```
- 从本文件目录运行`fill_fillable_fields.py`脚本以创建填写后的PDF:
- Run the `fill_fillable_fields.py` script from this file's directory to create a filled-in PDF:
`python scripts/fill_fillable_fields.py <input pdf> <field_values.json> <output pdf>`
此脚本将验证您提供的字段ID和值是否有效;如果打印错误消息，请更正相应字段并重试。
This script will verify that the field IDs and values you provide are valid; if it prints error messages, correct the appropriate fields and try again.

---

# Non-fillable fields (非可填写字段)

如果PDF没有可填写的表单字段，您将添加文本注释。首先尝试从PDF结构中提取坐标(更准确)，然后如果需要可回退到视觉估算。

If the PDF doesn't have fillable form fields, you'll add text annotations. First try to extract coordinates from the PDF structure (more accurate), then fall back to visual estimation if needed.

## Step 1: Try Structure Extraction First (步骤1:首先尝试结构提取)

运行此脚本提取具有精确PDF坐标的文本标签、行和复选框:
Run this script to extract text labels, lines, and checkboxes with their exact PDF coordinates:
`python scripts/extract_form_structure.py <input.pdf> form_structure.json`

这会创建一个包含以下内容的JSON文件:
This creates a JSON file containing:
- **labels**: 每个文本元素及其精确坐标(x0, top, x1, bottom，单位为PDF点)
- **lines**: 定义行边界的水平线
- **checkboxes**: 作为复选框的小方形矩形(带有中心坐标)
- **row_boundaries**: 根据水平线计算的行顶部/底部位置

- **labels**: Every text element with exact coordinates (x0, top, x1, bottom in PDF points)
- **lines**: Horizontal lines that define row boundaries
- **checkboxes**: Small square rectangles that are checkboxes (with center coordinates)
- **row_boundaries**: Row top/bottom positions calculated from horizontal lines

**检查结果**: 如果`form_structure.json`有有意义的标签(与表单字段对应的文本元素)，使用**方法A:基于结构的坐标**。如果PDF是扫描/基于图像的且标签很少或没有标签，使用**方法B:视觉估算**。

**Check the results**: If `form_structure.json` has meaningful labels (text elements that correspond to form fields), use **Approach A: Structure-Based Coordinates**. If the PDF is scanned/image-based and has few or no labels, use **Approach B: Visual Estimation**.

---

## Approach A: Structure-Based Coordinates (Preferred) (方法A:基于结构的坐标(首选))

当`extract_form_structure.py`在PDF中找到文本标签时使用此方法。
Use this when `extract_form_structure.py` found text labels in the PDF.

### A.1: Analyze the Structure (A.1:分析结构)

阅读form_structure.json并识别:
Read form_structure.json and identify:

1. **标签组**: 组成单个标签的相邻文本元素(例如，"Last" + "Name")
2. **行结构**: 具有相似`top`值的标签在同一行
3. **字段列**: 条目区域在标签结束后开始(x0 = label.x1 + 间隙)
4. **复选框**: 直接使用结构中的复选框坐标

1. **Label groups**: Adjacent text elements that form a single label (e.g., "Last" + "Name")
2. **Row structure**: Labels with similar `top` values are in the same row
3. **Field columns**: Entry areas start after label ends (x0 = label.x1 + gap)
4. **Checkboxes**: Use the checkbox coordinates directly from the structure

**坐标系统**: PDF坐标，其中y=0在页面顶部，y向下增加。
**Coordinate system**: PDF coordinates where y=0 is at TOP of page, y increases downward.

### A.2: Check for Missing Elements (A.2:检查缺失元素)

结构提取可能无法检测到所有表单元素。常见情况:
The structure extraction may not detect all form elements. Common cases:
- **圆形复选框**: 只有方形矩形被检测为复选框
- **复杂图形**: 装饰元素或非标准表单控件
- **褪色或浅色元素**: 可能无法提取

- **Circular checkboxes**: Only square rectangles are detected as checkboxes
- **Complex graphics**: Decorative elements or non-standard form controls
- **Faded or light-colored elements**: May not be extracted

如果您在PDF图像中看到不在form_structure.json中的表单字段，需要对那些特定字段使用**视觉分析**(见下文"混合方法")。
If you see form fields in the PDF images that aren't in form_structure.json, you'll need to use **visual analysis** for those specific fields (see "Hybrid Approach" below).

### A.3: Create fields.json with PDF Coordinates (A.3:使用PDF坐标创建fields.json)

对于每个字段，根据提取的结构计算输入坐标:
For each field, calculate entry coordinates from the extracted structure:

**文本字段:**
**Text fields:**
- 条目x0 = 标签x1 + 5(标签后的小间隙)
- 条目x1 = 下一个标签的x0，或行边界
- 条目顶部 = 与标签顶部相同
- 条目底部 = 下方行边界线，或标签底部+行高

- entry x0 = label x1 + 5 (small gap after label)
- entry x1 = next label's x0, or row boundary
- entry top = same as label top
- entry bottom = row boundary line below, or label bottom + row_height

**复选框:**
**Checkboxes:**
- 直接使用form_structure.json中的复选框矩形坐标
- entry_bounding_box = [checkbox.x0, checkbox.top, checkbox.x1, checkbox.bottom]

- Use the checkbox rectangle coordinates directly from form_structure.json
- entry_bounding_box = [checkbox.x0, checkbox.top, checkbox.x1, checkbox.bottom]

使用`pdf_width`和`pdf_height`(表示PDF坐标)创建fields.json:
Create fields.json using `pdf_width` and `pdf_height` (signals PDF coordinates):
```json
{
  "pages": [
    {"page_number": 1, "pdf_width": 612, "pdf_height": 792}
  ],
  "form_fields": [
    {
      "page_number": 1,
      "description": "姓名字段",
      "field_label": "Last Name",
      "label_bounding_box": [43, 63, 87, 73],
      "entry_bounding_box": [92, 63, 260, 79],
      "entry_text": {"text": "Smith", "font_size": 10}
    },
    {
      "page_number": 1,
      "description": "美国公民是复选框",
      "field_label": "Yes",
      "label_bounding_box": [260, 200, 280, 210],
      "entry_bounding_box": [285, 197, 292, 205],
      "entry_text": {"text": "X"}
    }
  ]
}
```

**重要**: 使用`pdf_width`/`pdf_height`和直接从form_structure.json获取的坐标。
**Important**: Use `pdf_width`/`pdf_height` and coordinates directly from form_structure.json.

### A.4: Validate Bounding Boxes (A.4:验证边界框)

填写前，检查边界框是否有错误:
Before filling, check your bounding boxes for errors:
`python scripts/check_bounding_boxes.py fields.json`

这会检查是否有过界边界框(会导致文本重叠)和太小的输入框(无法容纳字体大小)。在填写前修复任何报告的错误。
This checks for intersecting bounding boxes and entry boxes that are too small for the font size. Fix any reported errors before filling.

---

## Approach B: Visual Estimation (Fallback) (方法B:视觉估算(回退))

当PDF是扫描/基于图像的且结构提取没有找到可用的文本标签时使用此方法(例如，所有文本显示为"(cid:X)"模式)。
Use this when the PDF is scanned/image-based and structure extraction found no usable text labels (e.g., all text shows as "(cid:X)" patterns).

### B.1: Convert PDF to Images (B.1:将PDF转换为图像)

`python scripts/convert_pdf_to_images.py <input.pdf> <images_dir/>`

### B.2: Initial Field Identification (B.2:初始字段识别)

检查每页图像以识别表单部分并获取字段位置的大致估计:
Examine each page image to identify form sections and get **rough estimates** of field locations:
- 表单字段标签及其大致位置
- 输入区域(线条、框或用于文本输入的空白空间)
- 复选框及其大致位置

- Form field labels and their approximate positions
- Entry areas (lines, boxes, or blank spaces for text input)
- Checkboxes and their approximate locations

对于每个字段，记下大致像素坐标(暂时不需要精确)。
For each field, note approximate pixel coordinates (they don't need to be precise yet).

### B.3: Zoom Refinement (CRITICAL for accuracy) (B.3:放大细化(精确度的关键))

对于每个字段，围绕估计位置裁剪一个区域以精确细化坐标。
For each field, crop a region around the estimated position to refine coordinates precisely.

**使用ImageMagick创建放大裁剪:**
**Create a zoomed crop using ImageMagick:**
```bash
magick <page_image> -crop <width>x<height>+<x>+<y> +repage <crop_output.png>
```

其中:
Where:
- `<x>, <y>` = 裁剪区域左上角(使用您的粗略估计减去padding)
- `<width>, <height>` = 裁剪区域大小(字段区域每边约50px padding)

- `<x>, <y>` = top-left corner of crop region (use your rough estimate minus padding)
- `<width>, <height>` = size of crop region (field area plus ~50px padding on each side)

**示例:** 细化"Name"字段，估计在(100, 150)附近:
**Example:** To refine a "Name" field estimated around (100, 150):
```bash
magick images_dir/page_1.png -crop 300x80+50+120 +repage crops/name_field.png
```

(注意:如果`magick`命令不可用，尝试使用相同参数的`convert`。)
(Note: if the `magick` command isn't available, try `convert` with the same arguments).

**检查裁剪图像**以确定精确坐标:
**Examine the cropped image** to determine precise coordinates:
1. 识别输入区域开始的确切像素位置(在标签之后)
2. 识别输入区域结束的位置(在下一字段或边缘之前)
3. 识别输入线条/框的顶部和底部

1. Identify the exact pixel where the entry area begins (after the label)
2. Identify where the entry area ends (before next field or edge)
3. Identify the top and bottom of the entry line/box

**将裁剪坐标转换回完整图像坐标:**
**Convert crop coordinates back to full image coordinates:**
- full_x = crop_x + crop_offset_x
- full_y = crop_y + crop_offset_y

示例:如果裁剪从(50, 120)开始，裁剪内输入框从(52, 18)开始:
Example: If the crop started at (50, 120) and the entry box starts at (52, 18) within the crop:
- entry_x0 = 52 + 50 = 102
- entry_top = 18 + 120 = 138

**对每个字段重复**，可能时将附近字段分组到单个裁剪中。
**Repeat for each field**, grouping nearby fields into single crops when possible.

### B.4: Create fields.json with Refined Coordinates (B.4:使用细化坐标创建fields.json)

使用`image_width`和`image_height`(表示图像坐标)创建fields.json:
Create fields.json using `image_width` and `image_height` (signals image coordinates):
```json
{
  "pages": [
    {"page_number": 1, "image_width": 1700, "image_height": 2200}
  ],
  "form_fields": [
    {
      "page_number": 1,
      "description": "姓名字段",
      "field_label": "Last Name",
      "label_bounding_box": [120, 175, 242, 198],
      "entry_bounding_box": [255, 175, 720, 218],
      "entry_text": {"text": "Smith", "font_size": 10}
    }
  ]
}
```

**重要**: 使用`image_width`/`image_height`和从缩放分析得出的细化像素坐标。
**Important**: Use `image_width`/`image_height` and the refined pixel coordinates from the zoom analysis.

### B.5: Validate Bounding Boxes (B.5:验证边界框)

填写前，检查边界框是否有错误:
Before filling, check your bounding boxes for errors:
`python scripts/check_bounding_boxes.py fields.json`

这会检查是否有过界边界框(会导致文本重叠)和太小的输入框。在填写前修复任何报告的错误。
This checks for intersecting bounding boxes and entry boxes that are too small for the font size. Fix any reported errors before filling.

---

## Hybrid Approach: Structure + Visual (混合方法:结构+视觉)

当结构提取适用于大多数字段但遗漏某些元素时使用此方法(例如，圆形复选框、不寻常的表单控件)。
Use this when structure extraction works for most fields but misses some elements (e.g., circular checkboxes, unusual form controls).

1. **使用方法A**处理在form_structure.json中检测到的字段
2. **将PDF转换为图像**进行视觉分析以处理缺失的字段
3. **使用缩放细化**(来自方法B)处理缺失的字段
4. **合并坐标**: 对于来自结构提取的字段，使用`pdf_width`/`pdf_height`。对于视觉估计的字段，必须将图像坐标转换为PDF坐标:
   - pdf_x = image_x * (pdf_width / image_width)
   - pdf_y = image_y * (pdf_height / image_height)
5. **使用单一坐标系统**在fields.json中 - 使用`pdf_width`/`pdf_height`全部转换为PDF坐标

1. **Use Approach A** for fields that were detected in form_structure.json
2. **Convert PDF to images** for visual analysis of missing fields
3. **Use zoom refinement** (from Approach B) for the missing fields
4. **Combine coordinates**: For fields from structure extraction, use `pdf_width`/`pdf_height`. For visually-estimated fields, you must convert image coordinates to PDF coordinates:
   - pdf_x = image_x * (pdf_width / image_width)
   - pdf_y = image_y * (pdf_height / image_height)
5. **Use a single coordinate system** in fields.json - convert all to PDF coordinates with `pdf_width`/`pdf_height`

---

## Step 2: Validate Before Filling (步骤2:填写前验证)

**填写前始终验证边界框:**
**Always validate bounding boxes before filling:**
`python scripts/check_bounding_boxes.py fields.json`

这会检查:
This checks for:
- 相交的边界框(会导致文本重叠)
- 对于指定字体大小太小的输入框

- Intersecting bounding boxes (which would cause overlapping text)
- Entry boxes that are too small for the specified font size

在继续之前修复fields.json中的任何报告的错误。
Fix any reported errors in fields.json before proceeding.

## Step 3: Fill the Form (步骤3:填写表单)

填写脚本自动检测坐标系统并处理转换:
The fill script auto-detects the coordinate system and handles conversion:
`python scripts/fill_pdf_form_with_annotations.py <input.pdf> fields.json <output.pdf>`

## Step 4: Verify Output (步骤4:验证输出)

将填写的PDF转换为图像并验证文本位置:
Convert the filled PDF to images and verify text placement:
`python scripts/convert_pdf_to_images.py <output.pdf> <verify_images/>`

如果文本位置不正确:
If text is mispositioned:
- **方法A**: 检查您是否使用来自form_structure.json的PDF坐标与`pdf_width`/`pdf_height`
- **方法B**: 检查图像尺寸是否匹配以及坐标是否准确
- **混合方法**: 确保视觉估计字段的坐标转换正确

- **Approach A**: Check that you're using PDF coordinates from form_structure.json with `pdf_width`/`pdf_height`
- **Approach B**: Check that image dimensions match and coordinates are accurate pixels
- **Hybrid**: Ensure coordinate conversions are correct for visually-estimated fields

---

**关键词 (Key Terms):** PDF表单 (PDF forms), 可填写字段 (fillable fields), 文本注释 (text annotations), 边界框 (bounding box), 坐标转换 (coordinate conversion), 表单填写 (form filling)
