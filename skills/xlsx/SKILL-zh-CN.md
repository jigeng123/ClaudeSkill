# XLSX Skill (XLSX技能)

---
name: xlsx
description: "Use this skill any time a spreadsheet file is the primary input or output. This means any task where the user wants to: open, read, edit, or fix an existing .xlsx, .xlsm, .csv, or .tsv file (e.g., adding columns, computing formulas, formatting, charting, cleaning messy data); create a new spreadsheet from scratch or from other data sources; or convert between tabular file formats. Trigger especially when the user references a spreadsheet file by name or path — even casually (like "the xlsx in my downloads") — and wants something done to it or produced from it. Also trigger for cleaning or restructuring messy tabular data files (malformed rows, misplaced headers, junk data) into proper spreadsheets. The deliverable must be a spreadsheet file. Do NOT trigger when the primary deliverable is a Word document, HTML report, standalone Python script, database pipeline, or Google Sheets API integration, even if tabular data is involved."
license: Proprietary. LICENSE.txt has complete terms
---

每当电子表格文件是主要输入或输出时，使用此技能。这意味着用户想要:打开、读取、编辑或修复现有的.xlsx、.xlsm、.csv或.tsv文件(例如，添加列、计算公式、格式化、制图、清理脏数据);从零开始或从其他数据源创建新的电子表格;或在表格文件格式之间进行转换。当用户按名称或路径引用电子表格文件时特别触发 — 即使是随意提及(如"我下载中的xlsx")，并且想要对其进行处理或生成内容。也用于将混乱的表格数据文件(格式错误的行、放错位置的标题、垃圾数据)清理或重组为正确的电子表格。交付物必须是电子表格文件。当主要交付物是Word文档、HTML报告、独立的Python脚本、数据库管道或Google Sheets API集成时，即使涉及表格数据，也不要触发。

---

# Requirements for Outputs (输出要求)

## All Excel files (所有Excel文件)

### Professional Font (专业字体)
- 使用一致的专业字体(例如Arial、Times New Roman)用于所有交付物，除非用户另有指示
- Use a consistent, professional font (e.g., Arial, Times New Roman) for all deliverables unless otherwise instructed by the user

### Zero Formula Errors (零公式错误)
- 每个Excel模型必须以零公式错误(#REF!、#DIV/0!、#VALUE!、#N/A、#NAME?)交付
- Every Excel model MUST be delivered with ZERO formula errors (#REF!, #DIV/0!, #VALUE!, #N/A, #NAME?)

### Preserve Existing Templates (when updating templates) (保留现有模板(更新模板时))
- 在修改文件时学习和精确匹配现有格式、样式和约定
- Study and EXACTLY match existing format, style, and conventions when modifying files
- 切勿对具有既定模式的文件强制实施标准化格式
- Never impose standardized formatting on files with established patterns
- 现有模板约定始终优先于这些指南
- Existing template conventions ALWAYS override these guidelines

## Financial models (财务模型)

### Color Coding Standards (颜色编码标准)

Unless otherwise stated by the user or existing template (除非用户或现有模板另有说明)

#### Industry-Standard Color Conventions (行业标准颜色约定)
- **Blue text (RGB: 0,0,255)**: Hardcoded inputs, and numbers users will change for scenarios (蓝色文本:硬编码输入，以及用户将更改的数字以进行场景分析)
- **Black text (RGB: 0,0,0)**: ALL formulas and calculations (黑色文本:所有公式和计算)
- **Green text (RGB: 0,128,0)**: Links pulling from other worksheets within same workbook (绿色文本:从同一工作簿中的其他工作表拉取的链接)
- **Red text (RGB: 255,0,0)**: External links to other files (红色文本:到其他文件的外部链接)
- **Yellow background (RGB: 255,255,0)**: Key assumptions needing attention or cells that need to be updated (黄色背景:需要关注的关键假设或需要更新的单元格)

### Number Formatting Standards (数字格式标准)

#### Required Format Rules (必需格式规则)
- **Years (年份)**: Format as text strings (e.g., "2024" not "2,024") (格式化为文本字符串(例如"2024"而不是"2,024"))
- **Currency (货币)**: Use $#,##0 format; ALWAYS specify units in headers ("Revenue ($mm)") (使用$#,##0格式;始终在标题中指定单位("收入($mm)"))
- **Zeros (零)**: Use number formatting to make all zeros "-", including percentages (e.g., "$#,##0;($#,##0);-") (使用数字格式使所有零显示为"-"，包括百分比(例如"$#,##0;($#,##0);-"))
- **Percentages (百分比)**: Default to 0.0% format (one decimal) (默认为0.0%格式(一位小数))
- **Multiples (倍数)**: Format as 0.0x for valuation multiples (EV/EBITDA, P/E) (格式化为0.0x用于估值倍数(EV/EBITDA、P/E))
- **Negative numbers (负数)**: Use parentheses (123) not minus -123 (使用括号(123)而不是减号-123)

### Formula Construction Rules (公式构建规则)

#### Assumptions Placement (假设放置)
- 将所有假设(增长率、利润率、倍数等)放在单独的假设单元格中
- Place ALL assumptions (growth rates, margins, multiples, etc.) in separate assumption cells
- 在公式中使用单元格引用而不是硬编码值
- Use cell references instead of hardcoded values in formulas
- 示例: 使用 =B5*(1+$B$6) 而不是 =B5*1.05
- Example: Use =B5*(1+$B$6) instead of =B5*1.05

#### Formula Error Prevention (公式错误预防)
- 验证所有单元格引用都正确
- Verify all cell references are correct
- 检查范围内的±1错误
- Check for off-by-one errors in ranges
- 确保所有预测期间的公式一致
- Ensure consistent formulas across all projection periods
- 用边缘情况测试(零值、负数)
- Test with edge cases (zero values, negative numbers)
- 验证没有意外的循环引用
- Verify no unintended circular references

#### Documentation Requirements for Hardcodes (硬编码文档要求)
- Comment or in cells beside (if end of table). Format: "Source: [System/Document], [Date], [Specific Reference], [URL if applicable]" (注释或在单元格旁边(如果是在表格末尾)。格式:"Source: [System/Document], [Date], [Specific Reference], [URL if applicable]")
- 示例:
- Examples:
  - "Source: Company 10-K, FY2024, Page 45, Revenue Note, [SEC EDGAR URL]"
  - "Source: Company 10-Q, Q2 2025, Exhibit 99.1, [SEC EDGAR URL]"
  - "Source: Bloomberg Terminal, 8/15/2025, AAPL US Equity"
  - "Source: FactSet, 8/20/2025, Consensus Estimates Screen"

---

# XLSX creation, editing, and analysis (XLSX创建、编辑和分析)

## Overview (概述)

用户可能要求您创建、编辑或分析xlsx文件的内容。您有不同的工具和工作流程可用于不同的任务。

A user may ask you to create, edit, or analyze the contents of an .xlsx file. You have different tools and workflows available for different tasks.

## Important Requirements (重要要求)

**LibreOffice Required for Formula Recalculation (LibreOffice是公式重新计算所必需的)**: You can assume LibreOffice is installed for recalculating formula values using the `scripts/recalc.py` script. The script automatically configures LibreOffice on first run, including in sandboxed environments where Unix sockets are restricted (handled by `scripts/office/soffice.py`) (您可以假设LibreOffice已安装，用于使用`scripts/recalc.py`脚本重新计算公式值。该脚本在首次运行时自动配置LibreOffice，包括在Unix套接字受限的沙盒环境中(由`scripts/office/soffice.py`处理))

## Reading and analyzing data (读取和分析数据)

### Data analysis with pandas (使用pandas进行数据分析)

For data analysis, visualization, and basic operations, use **pandas** which provides powerful data manipulation capabilities: (对于数据分析、可视化和基本操作，使用**pandas**，它提供强大的数据操作能力:)

```python
import pandas as pd

# Read Excel (读取Excel)
df = pd.read_excel('file.xlsx')  # Default: first sheet (默认:第一张工作表)
all_sheets = pd.read_excel('file.xlsx', sheet_name=None)  # All sheets as dict (所有工作表作为字典)

# Analyze (分析)
df.head()      # Preview data (预览数据)
df.info()      # Column info (列信息)
df.describe()  # Statistics (统计)

# Write Excel (写入Excel)
df.to_excel('output.xlsx', index=False)
```

## Excel File Workflows (Excel文件工作流程)

## CRITICAL: Use Formulas, Not Hardcoded Values (关键:使用公式，而不是硬编码值)

**Always use Excel formulas instead of calculating values in Python and hardcoding them.** This ensures the spreadsheet remains dynamic and updateable. (始终使用Excel公式，而不是在Python中计算值并硬编码它们。这确保电子表格保持动态和可更新性。)

### ❌ WRONG - Hardcoding Calculated Values (错误的 - 硬编码计算值)
```python
# Bad: Calculating in Python and hardcoding result (坏的:在Python中计算并硬编码结果)
total = df['Sales'].sum()
sheet['B10'] = total  # Hardcodes 5000 (硬编码5000)

# Bad: Computing growth rate in Python (坏的:在Python中计算增长率)
growth = (df.iloc[-1]['Revenue'] - df.iloc[0]['Revenue']) / df.iloc[0]['Revenue']
sheet['C5'] = growth  # Hardcodes 0.15 (硬编码0.15)

# Bad: Python calculation for average (坏的:Python计算平均值)
avg = sum(values) / len(values)
sheet['D20'] = avg  # Hardcodes 42.5 (硬编码42.5)
```

### ✅ CORRECT - Using Excel Formulas (正确的 - 使用Excel公式)
```python
# Good: Let Excel calculate the sum (好的:让Excel计算总和)
sheet['B10'] = '=SUM(B2:B9)'

# Good: Growth rate as Excel formula (好的:增长率为Excel公式)
sheet['C5'] = '=(C4-C2)/C2'

# Good: Average using Excel function (好的:使用Excel函数计算平均值)
sheet['D20'] = '=AVERAGE(D2:D19)'
```

This applies to ALL calculations - totals, percentages, ratios, differences, etc. The spreadsheet should be able to recalculate when source data changes. (这适用于所有计算 - 总计、百分比、比率、差异等。当源数据更改时，电子表格应该能够重新计算。)

## Common Workflow (常见工作流程)
1. **Choose tool (选择工具)**: pandas for data, openpyxl for formulas/formatting (用于数据，用于公式/格式)
2. **Create/Load (创建/加载)**: Create new workbook or load existing file (创建新工作簿或加载现有文件)
3. **Modify (修改)**: Add/edit data, formulas, and formatting (添加/编辑数据、公式和格式)
4. **Save (保存)**: Write to file (写入文件)
5. **Recalculate formulas (MANDATORY IF USING FORMULAS) (重新计算公式(如果使用公式则是必需的))**: Use the scripts/recalc.py script (使用scripts/recalc.py脚本)
   ```bash
   python scripts/recalc.py output.xlsx
   ```
6. **Verify and fix any errors (验证并修复任何错误)**:
   - 脚本返回带有错误详情的JSON
   - The script returns JSON with error details
   - 如果`status`是`errors_found`，检查`error_summary`以获取特定错误类型和位置
   - If `status` is `errors_found`, check `error_summary` for specific error types and locations
   - 修复识别的错误并重新计算
   - Fix the identified errors and recalculate again
   - 常见错误修复:
   - Common errors to fix:
     - `#REF!`: Invalid cell references (无效的单元格引用)
     - `#DIV/0!`: Division by zero (除以零)
     - `#VALUE!`: Wrong data type in formula (公式中的错误数据类型)
     - `#NAME?`: Unrecognized formula name (无法识别的公式名称)

### Creating new Excel files (创建新的Excel文件)

```python
# Using openpyxl for formulas and formatting (使用openpyxl进行公式和格式化)
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment

wb = Workbook()
sheet = wb.active

# Add data (添加数据)
sheet['A1'] = 'Hello'
sheet['B1'] = 'World'
sheet.append(['Row', 'of', 'data'])

# Add formula (添加公式)
sheet['B2'] = '=SUM(A1:A10)'

# Formatting (格式化)
sheet['A1'].font = Font(bold=True, color='FF0000')
sheet['A1'].fill = PatternFill('solid', start_color='FFFF00')
sheet['A1'].alignment = Alignment(horizontal='center')

# Column width (列宽)
sheet.column_dimensions['A'].width = 20

wb.save('output.xlsx')
```

### Editing existing Excel files (编辑现有Excel文件)

```python
# Using openpyxl to preserve formulas and formatting (使用openpyxl保留公式和格式化)
from openpyxl import load_workbook

# Load existing file (加载现有文件)
wb = load_workbook('existing.xlsx')
sheet = wb.active  # or wb['SheetName'] for specific sheet (或wb['SheetName']用于特定工作表)

# Working with multiple sheets (处理多张工作表)
for sheet_name in wb.sheetnames:
    sheet = wb[sheet_name]
    print(f"Sheet: {sheet_name}")

# Modify cells (修改单元格)
sheet['A1'] = 'New Value'
sheet.insert_rows(2)  # Insert row at position 2 (在位置2插入行)
sheet.delete_cols(3)  # Delete column 3 (删除第3列)

# Add new sheet (添加新工作表)
new_sheet = wb.create_sheet('NewSheet')
new_sheet['A1'] = 'Data'

wb.save('modified.xlsx')
```

## Recalculating formulas (重新计算公式)

Excel files created or modified by openpyxl contain formulas as strings but not calculated values. Use the provided `scripts/recalc.py` script to recalculate formulas: (openpyxl创建或修改的Excel文件包含字符串形式的公式，但没有计算值。使用提供的`scripts/recalc.py`脚本重新计算公式:)

```bash
python scripts/recalc.py <excel_file> [timeout_seconds]
```

Example: (示例:)
```bash
python scripts/recalc.py output.xlsx 30
```

The script: (该脚本:)
- 自动设置LibreOffice宏在首次运行时
- Automatically sets up LibreOffice macro on first run
- 重新计算所有工作表中的所有公式
- Recalculates all formulas in all sheets
- 扫描所有单元格中的Excel错误(#REF!、#DIV/0!等)
- Scans ALL cells for Excel errors (#REF!, #DIV/0!, etc.)
- 返回带有详细错误位置和计数的JSON
- Returns JSON with detailed error locations and counts
- 在Linux和macOS上都能工作
- Works on both Linux and macOS

## Formula Verification Checklist (公式验证清单)

Quick checks to ensure formulas work correctly: (快速检查以确保公式正常工作:)

### Essential Verification (基本验证)
- [ ] **Test 2-3 sample references**: Verify they pull correct values before building full model (**测试2-3个样本引用**: 在构建完整模型之前验证它们获取正确的值)
- [ ] **Column mapping**: Confirm Excel columns match (e.g., column 64 = BL, not BK) (**列映射**: 确认Excel列匹配(例如，第64列=BL，而不是BK))
- [ ] **Row offset**: Remember Excel rows are 1-indexed (DataFrame row 5 = Excel row 6) (**行偏移**: 记住Excel行是1索引的(DataFrame行5 = Excel行6))

### Common Pitfalls (常见陷阱)
- [ ] **NaN handling**: Check for null values with `pd.notna()` (**NaN处理**: 使用`pd.notna()`检查空值)
- [ ] **Far-right columns**: FY data often in columns 50+ (**最右边的列**: FY数据通常在第50列以上)
- [ ] **Multiple matches**: Search all occurrences, not just first (**多个匹配**: 搜索所有出现，而不仅仅是第一个)
- [ ] **Division by zero**: Check denominators before using `/` in formulas (#DIV/0!) (**除以零**: 在公式中使用`/`之前检查分母)
- [ ] **Wrong references**: Verify all cell references point to intended cells (#REF!) (**错误的引用**: 验证所有单元格引用指向预期的单元格)
- [ ] **Cross-sheet references**: Use correct format (Sheet1!A1) for linking sheets (**跨工作表引用**: 使用正确格式(Sheet1!A1)链接工作表)

### Formula Testing Strategy (公式测试策略)
- [ ] **Start small**: Test formulas on 2-3 cells before applying broadly (**从小开始**: 在广泛应用之前在2-3个单元格上测试公式)
- [ ] **Verify dependencies**: Check all cells referenced in formulas exist (**验证依赖项**: 检查公式中引用的所有单元格是否存在)
- [ ] **Test edge cases**: Include zero, negative, and very large values (**测试边缘情况**: 包括零、负数和非常大的值)

### Interpreting scripts/recalc.py Output (解释scripts/recalc.py输出)
The script returns JSON with error details: (脚本返回带有错误详情的JSON:)
```json
{
  "status": "success",           // or "errors_found"
  "total_errors": 0,              // Total error count (总错误数)
  "total_formulas": 42,           // Number of formulas in file (文件中的公式数)
  "error_summary": {              // Only present if errors found (仅在发现错误时存在)
    "#REF!": {
      "count": 2,
      "locations": ["Sheet1!B5", "Sheet1!C10"]
    }
  }
}
```

## Best Practices (最佳实践)

### Library Selection (库选择)
- **pandas**: Best for data analysis, bulk operations, and simple data export (最适合数据分析、批量操作和简单数据导出)
- **openpyxl**: Best for complex formatting, formulas, and Excel-specific features (最适合复杂格式化、公式和Excel特定功能)

### Working with openpyxl (使用openpyxl)
- Cell indices are 1-based (row=1, column=1 refers to cell A1) (单元格索引是1索引的(row=1, column=1指的是单元格A1))
- Use `data_only=True` to read calculated values: `load_workbook('file.xlsx', data_only=True)` (使用`data_only=True`读取计算值)
- **Warning**: If opened with `data_only=True` and saved, formulas are replaced with values and permanently lost (**警告**: 如果使用`data_only=True`打开并保存，公式将替换为值并永久丢失)
- For large files: Use `read_only=True` for reading or `write_only=True` for writing (对于大文件: 读取使用`read_only=True`，写入使用`write_only=True`)
- Formulas are preserved but not evaluated - use scripts/recalc.py to update values (公式被保留但不会被计算 — 使用scripts/recalc.py更新值)

### Working with pandas (使用pandas)
- Specify data types to avoid inference issues: `pd.read_excel('file.xlsx', dtype={'id': str})` (指定数据类型以避免推断问题)
- For large files, read specific columns: `pd.read_excel('file.xlsx', usecols=['A', 'C', 'E'])` (对于大文件，读取特定列)
- Handle dates properly: `pd.read_excel('file.xlsx', parse_dates=['date_column'])` (正确处理日期)

## Code Style Guidelines (代码风格指南)
**IMPORTANT**: When generating Python code for Excel operations: (**重要**: 生成Excel操作的Python代码时:)

- Write minimal, concise Python code without unnecessary comments (编写最小化、简洁的Python代码，不必要的注释)
- Avoid verbose variable names and redundant operations (避免冗长的变量名和冗余操作)
- Avoid unnecessary print statements (避免不必要的print语句)

**For Excel files themselves (对于Excel文件本身)**:
- Add comments to cells with complex formulas or important assumptions (为具有复杂公式或重要假设的单元格添加注释)
- Document data sources for hardcoded values (记录硬编码值的数据源)
- Include notes for key calculations and model sections (为关键计算和模型部分包含注释)

---

**关键词 (Key Terms):** XLSX (电子表格), pandas (数据分析), openpyxl (公式和格式化), 财务模型 (financial modeling), 公式验证 (formula verification), LibreOffice (公式重新计算)
