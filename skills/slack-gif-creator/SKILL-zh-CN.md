---
name: slack-gif-creator
description: Knowledge and utilities for creating animated GIFs optimized for Slack. Provides constraints, validation tools, and animation concepts. Use when users request animated GIFs for Slack like "make me a GIF of X doing Y for Slack."
license: Complete terms in LICENSE.txt
---

## Slack GIF 创建器 (Slack GIF Creator)

一套为 Slack 优化创建动画 GIF 的工具和知识库。

---

## Slack GIF 创建器 (Slack GIF Creator)

A toolkit providing utilities and knowledge for creating animated GIFs optimized for Slack.

---

## Slack 要求 (Slack Requirements)

**尺寸规格：**
- 表情 GIF：128x128（推荐）
- 消息 GIF：480x480

**参数：**
- 帧率：10-30（越低文件越小）
- 颜色数：48-128（越少文件越小）
- 时长：表情 GIF 建议控制在 3 秒以内

---

## Slack 要求 (Slack Requirements)

**Dimensions:**
- Emoji GIFs: 128x128 (recommended)
- Message GIFs: 480x480

**Parameters:**
- FPS: 10-30 (lower is smaller file size)
- Colors: 48-128 (fewer = smaller file size)
- Duration: Keep under 3 seconds for emoji GIFs

---

## 核心工作流程 (Core Workflow)

```python
from core.gif_builder import GIFBuilder
from PIL import Image, ImageDraw

# 1. 创建构建器
builder = GIFBuilder(width=128, height=128, fps=10)

# 2. 生成帧
for i in range(12):
    frame = Image.new('RGB', (128, 128), (240, 248, 255))
    draw = ImageDraw.Draw(frame)

    # 使用 PIL 图元绘制动画
    #（圆形、多边形、直线等）

    builder.add_frame(frame)

# 3. 保存并优化
builder.save('output.gif', num_colors=48, optimize_for_emoji=True)
```

---

## 核心工作流程 (Core Workflow)

```python
from core.gif_builder import GIFBuilder
from PIL import Image, ImageDraw

# 1. Create builder
builder = GIFBuilder(width=128, height=128, fps=10)

# 2. Generate frames
for i in range(12):
    frame = Image.new('RGB', (128, 128), (240, 248, 255))
    draw = ImageDraw.Draw(frame)

    # Draw your animation using PIL primitives
    # (circles, polygons, lines, etc.)

    builder.add_frame(frame)

# 3. Save with optimization
builder.save('output.gif', num_colors=48, optimize_for_emoji=True)
```

---

## 绘制图形 (Drawing Graphics)

### 处理用户上传的图片 (Working with User-Uploaded Images)

如果用户上传了图片，考虑他们是否想要：
- **直接使用**（例如："动画化这个"、"把这个分成帧"）
- **作为参考**（例如："做类似的东西"）

使用 PIL 加载和处理图片：
```python
from PIL import Image

uploaded = Image.open('file.png')
# 直接使用，或仅作为颜色/风格的参考
```

---

### 处理用户上传的图片 (Working with User-Uploaded Images)

If a user uploads an image, consider whether they want to:
- **Use it directly** (e.g., "animate this", "split this into frames")
- **Use it as inspiration** (e.g., "make something like this")

Load and work with images using PIL:
```python
from PIL import Image

uploaded = Image.open('file.png')
# Use directly, or just as reference for colors/style
```

---

### 从零开始绘制 (Drawing from Scratch)

从零开始绘制图形时，使用 PIL ImageDraw 图元：

```python
from PIL import ImageDraw

draw = ImageDraw.Draw(frame)

# 圆形/椭圆
draw.ellipse([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)

# 星星、三角形、任意多边形
points = [(x1, y1), (x2, y2), (x3, y3), ...]
draw.polygon(points, fill=(r, g, b), outline=(r, g, b), width=3)

# 直线
draw.line([(x1, y1), (x2, y2)], fill=(r, g, b), width=5)

# 矩形
draw.rectangle([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)
```

**不要使用：** 表情符号字体（跨平台不可靠）或假设此技能中预置了图形。

---

### 从零开始绘制 (Drawing from Scratch)

When drawing graphics from scratch, use PIL ImageDraw primitives:

```python
from PIL import ImageDraw

draw = ImageDraw.Draw(frame)

# Circles/ovals
draw.ellipse([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)

# Stars, triangles, any polygon
points = [(x1, y1), (x2, y2), (x3, y3), ...]
draw.polygon(points, fill=(r, g, b), outline=(r, g, b), width=3)

# Lines
draw.line([(x1, y1), (x2, y2)], fill=(r, g, b), width=5)

# Rectangles
draw.rectangle([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)
```

**Don't use:** Emoji fonts (unreliable across platforms) or assume pre-packaged graphics exist in this skill.

---

### 让图形更好看 (Making Graphics Look Good)

图形应该看起来精致且有创意，而不是基础的。以下是实现方法：

**使用更粗的线条** - 轮廓和直线始终设置 `width=2` 或更高。细线条（width=1）看起来卡顿且不专业。

**添加视觉深度：**
- 使用渐变作为背景（`create_gradient_background`）
- 多层叠加形状以增加复杂度（例如：带有内部小星星的星星）

**让形状更有趣：**
- 不要只画一个普通的圆——添加高光、圆环或图案
- 星星可以有光晕（在后面画更大、半透明的版本）
- 组合多个形状（星星 + 闪光、圆形 + 圆环）

**注意颜色搭配：**
- 使用鲜艳、互补的颜色
- 添加对比度（浅色形状用深色轮廓，深色形状用浅色轮廓）
- 考虑整体构图

**对于复杂形状**（心形、雪花等）：
- 使用多边形和椭圆的组合
- 仔细计算点以保持对称性
- 添加细节（心形可以有高光线，雪花可以有复杂的分支）

要富有创意且注重细节！一个好的 Slack GIF 应该看起来精致，而不是占位符图形。

---

### 让图形更好看 (Making Graphics Look Good)

Graphics should look polished and creative, not basic. Here's how:

**Use thicker lines** - Always set `width=2` or higher for outlines and lines. Thin lines (width=1) look choppy and amateurish.

**Add visual depth:**
- Use gradients for backgrounds (`create_gradient_background`)
- Layer multiple shapes for complexity (e.g., a star with a smaller star inside)

**Make shapes more interesting:**
- Don't just draw a plain circle - add highlights, rings, or patterns
- Stars can have glows (draw larger, semi-transparent versions behind)
- Combine multiple shapes (stars + sparkles, circles + rings)

**Pay attention to colors:**
- Use vibrant, complementary colors
- Add contrast (dark outlines on light shapes, light outlines on dark shapes)
- Consider the overall composition

**For complex shapes** (hearts, snowflakes, etc.):
- Use combinations of polygons and ellipses
- Calculate points carefully for symmetry
- Add details (a heart can have a highlight curve, snowflakes have intricate branches)

Be creative and detailed! A good Slack GIF should look polished, not like placeholder graphics.

---

## 可用工具 (Available Utilities)

### GIFBuilder (`core.gif_builder`)
组装帧并为 Slack 优化：
```python
builder = GIFBuilder(width=128, height=128, fps=10)
builder.add_frame(frame)  # 添加 PIL Image
builder.add_frames(frames)  # 添加帧列表
builder.save('out.gif', num_colors=48, optimize_for_emoji=True, remove_duplicates=True)
```

---

### GIFBuilder (`core.gif_builder`)
Assembles frames and optimizes for Slack:
```python
builder = GIFBuilder(width=128, height=128, fps=10)
builder.add_frame(frame)  # Add PIL Image
builder.add_frames(frames)  # Add list of frames
builder.save('out.gif', num_colors=48, optimize_for_emoji=True, remove_duplicates=True)
```

---

### 验证器 (`core.validators`)
检查 GIF 是否符合 Slack 要求：
```python
from core.validators import validate_gif, is_slack_ready

# 详细验证
passes, info = validate_gif('my.gif', is_emoji=True, verbose=True)

# 快速检查
if is_slack_ready('my.gif'):
    print("Ready!")
```

---

### Validators (`core.validators`)
Check if GIF meets Slack requirements:
```python
from core.validators import validate_gif, is_slack_ready

# Detailed validation
passes, info = validate_gif('my.gif', is_emoji=True, verbose=True)

# Quick check
if is_slack_ready('my.gif'):
    print("Ready!")
```

---

### 缓动函数 (`core.easing`)
平滑运动而非线性运动：
```python
from core.easing import interpolate

# 从 0.0 到 1.0 的进度
t = i / (num_frames - 1)

# 应用缓动
y = interpolate(start=0, end=400, t=t, easing='ease_out')

# 可用选项：linear, ease_in, ease_out, ease_in_out,
#           bounce_out, elastic_out, back_out
```

---

### Easing Functions (`core.easing`)
Smooth motion instead of linear:
```python
from core.easing import interpolate

# Progress from 0.0 to 1.0
t = i / (num_frames - 1)

# Apply easing
y = interpolate(start=0, end=400, t=t, easing='ease_out')

# Available: linear, ease_in, ease_out, ease_in_out,
#           bounce_out, elastic_out, back_out
```

---

### 帧辅助函数 (`core.frame_composer`)
常用需求的便捷函数：
```python
from core.frame_composer import (
    create_blank_frame,         # 纯色背景
    create_gradient_background,  # 垂直渐变
    draw_circle,                # 圆形辅助函数
    draw_text,                  # 简单文本渲染
    draw_star                   # 五角星
)
```

---

### Frame Helpers (`core.frame_composer`)
Convenience functions for common needs:
```python
from core.frame_composer import (
    create_blank_frame,         # Solid color background
    create_gradient_background,  # Vertical gradient
    draw_circle,                # Helper for circles
    draw_text,                  # Simple text rendering
    draw_star                   # 5-pointed star
)
```

---

## 动画概念 (Animation Concepts)

### 抖动/振动 (Shake/Vibrate)
使用振荡偏移对象位置：
- 使用 `math.sin()` 或 `math.cos()` 配合帧索引
- 添加小的随机变化以获得自然感
- 应用于 x 和/或 y 位置

---

### 抖动/振动 (Shake/Vibrate)
Offset object position with oscillation:
- Use `math.sin()` or `math.cos()` with frame index
- Add small random variations for natural feel
- Apply to x and/or y position

---

### 脉冲/心跳 (Pulse/Heartbeat)
有节奏地缩放对象大小：
- 使用 `math.sin(t * frequency * 2 * math.pi)` 实现平滑脉冲
- 心跳效果：两个快速脉冲然后暂停（调整正弦波）
- 在基础大小的 0.8 到 1.2 之间缩放

---

### 脉冲/心跳 (Pulse/Heartbeat)
Scale object size rhythmically:
- Use `math.sin(t * frequency * 2 * math.pi)` for smooth pulse
- For heartbeat: two quick pulses then pause (adjust sine wave)
- Scale between 0.8 and 1.2 of base size

---

### 弹跳 (Bounce)
对象下落并弹跳：
- 使用 `interpolate()` 配合 `easing='bounce_out'` 实现落地
- 使用 `easing='ease_in'` 实现下落（加速）
- 通过每帧增加 y 速度来模拟重力

---

### 弹跳 (Bounce)
Object falls and bounces:
- Use `interpolate()` with `easing='bounce_out'` for landing
- Use `easing='ease_in'` for falling (accelerating)
- Apply gravity by increasing y velocity each frame

---

### 旋转 (Spin/Rotate)
绕中心旋转对象：
- PIL：`image.rotate(angle, resample=Image.BICUBIC)`
- 晃动效果：使用正弦波而非线性变化来控制角度

---

### 旋转 (Spin/Rotate)
Rotate object around center:
- PIL: `image.rotate(angle, resample=Image.BICUBIC)`
- For wobble: use sine wave for angle instead of linear

---

### 淡入/淡出 (Fade In/Out)
逐渐出现或消失：
- 创建 RGBA 图像，调整 alpha 通道
- 或使用 `Image.blend(image1, image2, alpha)`
- 淡入：alpha 从 0 到 1
- 淡出：alpha 从 1 到 0

---

### 淡入/淡出 (Fade In/Out)
Gradually appear or disappear:
- Create RGBA image, adjust alpha channel
- Or use `Image.blend(image1, image2, alpha)`
- Fade in: alpha from 0 to 1
- Fade out: alpha from 1 to 0

---

### 滑动 (Slide)
将对象从屏幕外移动到位置：
- 起始位置：画布边界外
- 结束位置：目标位置
- 使用 `interpolate()` 配合 `easing='ease_out'` 实现平滑停止
- 超越效果：使用 `easing='back_out'`

---

### 滑动 (Slide)
Move object from off-screen to position:
- Start position: outside frame bounds
- End position: target location
- Use `interpolate()` with `easing='ease_out'` for smooth stop
- For overshoot: use `easing='back_out'`

---

### 缩放 (Zoom)
缩放和定位以实现缩放效果：
- 放大：从 0.1 到 2.0 缩放，裁剪中心
- 缩小：从 2.0 到 1.0 缩放
- 可添加运动模糊以增强戏剧效果（PIL 滤镜）

---

### 缩放 (Zoom)
Scale and position for zoom effect:
- Zoom in: scale from 0.1 to 2.0, crop center
- Zoom out: scale from 2.0 to 1.0
- Can add motion blur for drama (PIL filter)

---

### 爆炸/粒子爆发 (Explode/Particle Burst)
创建向外辐射的粒子：
- 生成具有随机角度和速度的粒子
- 更新每个粒子：`x += vx`，`y += vy`
- 添加重力：`vy += gravity_constant`
- 粒子随时间淡出（减少 alpha）

---

### 爆炸/粒子爆发 (Explode/Particle Burst)
Create particles radiating outward:
- Generate particles with random angles and velocities
- Update each particle: `x += vx`, `y += vy`
- Add gravity: `vy += gravity_constant`
- Fade out particles over time (reduce alpha)

---

## 优化策略 (Optimization Strategies)

仅在需要减小文件大小时，实施以下几种方法：

1. **减少帧数** - 降低帧率（20 改为 10）或缩短时长
2. **减少颜色数** - `num_colors=48` 而不是 128
3. **减小尺寸** - 128x128 而不是 480x480
4. **去除重复帧** - `remove_duplicates=True`
5. **表情模式** - `optimize_for_emoji=True` 自动优化

```python
# 表情 GIF 的最大优化
builder.save(
    'emoji.gif',
    num_colors=48,
    optimize_for_emoji=True,
    remove_duplicates=True
)
```

---

## 优化策略 (Optimization Strategies)

Only when asked to make the file size smaller, implement a few of the following methods:

1. **Fewer frames** - Lower FPS (10 instead of 20) or shorter duration
2. **Fewer colors** - `num_colors=48` instead of 128
3. **Smaller dimensions** - 128x128 instead of 480x480
4. **Remove duplicates** - `remove_duplicates=True` in save()
5. **Emoji mode** - `optimize_for_emoji=True` auto-optimizes

```python
# Maximum optimization for emoji
builder.save(
    'emoji.gif',
    num_colors=48,
    optimize_for_emoji=True,
    remove_duplicates=True
)
```

---

## 设计理念 (Philosophy)

此技能提供：
- **知识**：Slack 的要求和动画概念
- **工具**：GIFBuilder、验证器、缓动函数
- **灵活性**：使用 PIL 图元创建动画逻辑

此技能不提供：
- 死板的动画模板或预制函数
- 表情符号字体渲染（跨平台不可靠）
- 技能中预置的图形库

**关于用户上传的说明**：此技能不包含预制图形，但如果用户上传图片，可以使用 PIL 加载和处理——根据他们的请求判断是想直接使用还是仅作为参考。

要有创意！组合概念（弹跳 + 旋转、脉冲 + 滑动等）并充分发挥 PIL 的能力。

---

## 设计理念 (Philosophy)

This skill provides:
- **Knowledge**: Slack's requirements and animation concepts
- **Utilities**: GIFBuilder, validators, easing functions
- **Flexibility**: Create the animation logic using PIL primitives

It does NOT provide:
- Rigid animation templates or pre-made functions
- Emoji font rendering (unreliable across platforms)
- A library of pre-packaged graphics built into the skill

**Note on user uploads**: This skill doesn't include pre-built graphics, but if a user uploads an image, use PIL to load and work with it - interpret based on their request whether they want it used directly or just as inspiration.

Be creative! Combine concepts (bouncing + rotating, pulsing + sliding, etc.) and use PIL's full capabilities.

---

## 依赖项 (Dependencies)

```bash
pip install pillow imageio numpy
```

---

## 依赖项 (Dependencies)

```bash
pip install pillow imageio numpy
```

---

**关键词 (Key Terms):** Slack GIF (Slack动态图), animated GIF (动画GIF), GIF creation (GIF创建), emoji GIF (表情GIF), PIL (PIL图像库), animation concepts (动画概念), GIF optimization (GIF优化), FPS (帧率), easing (缓动), frame (帧)
