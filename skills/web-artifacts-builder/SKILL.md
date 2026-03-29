## Web 产物构建器 (Web Artifacts Builder)

要构建强大的前端 claude.ai 产物，请按照以下步骤：

1. 使用 `scripts/init-artifact.sh` 初始化前端仓库
2. 通过编辑生成的代码开发你的产物
3. 使用 `scripts/bundle-artifact.sh` 将所有代码打包成单个 HTML 文件
4. 向用户展示产物
5. （可选）测试产物

**技术栈**：React 18 + TypeScript + Vite + Parcel（打包）+ Tailwind CSS + shadcn/ui

---

## 设计与风格指南 (Design & Style Guidelines)

非常重要：为了避免通常被称为"AI slop"的问题，避免使用过多的居中布局、紫色渐变、统一圆角和 Inter 字体。

---

## 快速开始 (Quick Start)

### 第 1 步：初始化项目

运行初始化脚本创建一个新的 React 项目：
```bash
bash scripts/init-artifact.sh <project-name>
cd <project-name>
```

这会创建一个完全配置好的项目，包含：
- React + TypeScript（通过 Vite）
- Tailwind CSS 3.4.1 配合 shadcn/ui 主题系统
- 配置好的路径别名（`@/`）
- 预装 40+ 个 shadcn/ui 组件
- 包含所有 Radix UI 依赖
- 配置好的 Parcel 用于打包（通过 .parcelrc）
- Node 18+ 兼容性（自动检测并固定 Vite 版本）

### 第 2 步：开发你的产物

要构建产物，编辑生成的文件。见下面的**常见开发任务**获取指导。

### 第 3 步：打包成单个 HTML 文件

将 React 应用打包成单个 HTML 产物：
```bash
bash scripts/bundle-artifact.sh
```

这会创建 `bundle.html`——一个自包含的产物，所有 JavaScript、CSS 和依赖都内联。这个文件可以直接在 Claude 对话中作为产物分享。

**要求**：你的项目必须在根目录有一个 `index.html`。

**脚本功能**：
- 安装打包依赖（parcel、@parcel/config-default、parcel-resolver-tspaths、html-inline）
- 创建带有路径别名支持的 `.parcelrc` 配置
- 使用 Parcel 构建（无 source maps）
- 使用 html-inline 将所有资源内联到单个 HTML

### 第 4 步：与用户分享产物

最后，在对话中与用户分享打包好的 HTML 文件，这样他们可以将其查看为产物。

### 第 5 步：测试/可视化产物（可选）

注意：这是完全可选的步骤。只在必要或被要求时才执行。

要测试/可视化产物，使用可用工具（包括其他技能或内置工具如 Playwright 或 Puppeteer）。一般来说，避免预先测试产物，因为它会增加请求和看到完成产物之间的延迟。如果被要求或出现问题，之后再测试。

---

## 参考 (Reference)

- **shadcn/ui 组件**：https://ui.shadcn.com/docs/components

---

**关键词 (Key Terms):** web artifacts (Web 产物), React (React), TypeScript (TypeScript), Tailwind CSS (Tailwind CSS), shadcn/ui (shadcn/ui), Vite (Vite), Parcel (Parcel), HTML bundling (HTML 打包), frontend (前端)
