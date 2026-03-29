# Anthropic 品牌风格 (Anthropic Brand Styling)

## 概述 (Overview)

要访问 Anthropic 官方品牌标识和风格资源，请使用此技能。

---

**关键词 (Key Terms):** branding (品牌), corporate identity (企业标识), visual identity (视觉标识), post-processing (后处理), styling (样式), brand colors (品牌颜色), typography (字体排版), Anthropic brand (Anthropic 品牌), visual formatting (视觉格式化), visual design (视觉设计)

---

## 品牌指南 (Brand Guidelines)

### 颜色 (Colors)

**主要颜色：**

- 深色：`#141413` - 主要文本和深色背景
- 浅色：`#faf9f5` - 浅色背景和深色上的文本
- 中灰：`#b0aea5` - 次要元素
- 浅灰：`#e8e6dc` - 微妙的背景

**强调颜色：**

- 橙色：`#d97757` - 主要强调
- 蓝色：`#6a9bcc` - 次要强调
- 绿色：`#788c5d` - 第三强调

---

### 字体排版 (Typography)

- **标题**：Poppins（备用 Arial）
- **正文**：Lora（备用 Georgia）
- **注意**：字体应该预装在您的环境中以获得最佳效果

---

## 功能 (Features)

### 智能字体应用 (Smart Font Application)

- 将 Poppins 字体应用于标题（24pt 及更大）
- 将 Lora 字体应用于正文
- 如果自定义字体不可用，自动回退到 Arial/Georgia
- 在所有系统中保持可读性

### 文本样式 (Text Styling)

- 标题（24pt+）：Poppins 字体
- 正文：Lora 字体
- 基于背景的智能颜色选择
- 保持文本层次结构和格式

### 形状和强调颜色 (Shape and Accent Colors)

- 非文本形状使用强调颜色
- 循环使用橙色、蓝色和绿色强调
- 在保持品牌一致性的同时维持视觉趣味

---

## 技术细节 (Technical Details)

### 字体管理 (Font Management)

- 尽可能使用系统安装的 Poppins 和 Lora 字体
- 提供到 Arial（标题）和 Georgia（正文）的自动回退
- 无需字体安装——使用现有系统字体
- 为获得最佳效果，在您的环境中预安装 Poppins 和 Lora 字体

### 颜色应用 (Color Application)

- 使用 RGB 颜色值进行精确品牌匹配
- 通过 python-pptx 的 RGBColor 类应用
- 在不同系统中保持颜色保真度

---

**关键词 (Key Terms):** brand colors (品牌颜色), typography (字体排版), Poppins font (Poppins 字体), Lora font (Lora 字体), RGBColor, color palette (调色板), visual identity (视觉标识)
