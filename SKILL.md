---
name: link-poster
description: 给一个链接生成同风格推广海报（HTML + 一键下载 PNG）。触发词："做海报"、"生成海报"、"推广海报"、"/poster"
---

# Link Poster — 链接一键生成同风格推广海报

把任意网页链接变成一张风格统一的推广海报。自动抓取页面的视觉语言（配色、字体、氛围），生成可下载的高清 PNG。

## 触发词

- "做海报"
- "生成海报"
- "推广海报"
- "给这个链接做张海报"
- "/poster"

## 输入

用户提供：

| 参数 | 必须 | 说明 |
|------|------|------|
| **URL** | 是 | 目标网页链接 |
| **二维码链接** | 否 | 二维码指向的地址，默认等于 URL |
| **尺寸** | 否 | 海报尺寸，默认 750×1334（手机竖屏） |

## 工作流程

```
抓取页面 → 提取风格 → 设计布局 → 生成 HTML → 浏览器预览
```

---

### Step 1：抓取页面源码

1. 用 `WebFetch` 获取目标 URL 的页面内容（提取视觉风格描述）
2. 如果 WebFetch 失败（404 等），尝试：
   - GitHub Pages 项目：通过 GitHub API (`api.github.com/repos/{owner}/{repo}/contents/`) 获取仓库文件列表，再用 `raw.githubusercontent.com` 读取 `index.html` 和 CSS 文件
   - 其他站点：用 `curl` 抓取 HTML 源码
3. 获取目标页面的 **HTML** 和 **CSS** 全文

### Step 2：提取视觉风格

从源码中提取以下设计要素：

| 要素 | 提取方式 |
|------|----------|
| **配色方案** | CSS 变量 (`:root`)、`background`、`color` 属性，提取 5-8 个核心色值 |
| **字体** | `font-family`、Google Fonts `@import` / `<link>` |
| **氛围关键词** | 根据配色判断：暗色=科技/神秘、亮色=清新/活力、暖色=温馨/复古 |
| **核心文案** | 页面标题 (`<title>`)、`<h1>`、副标题、Tagline、描述文本 |
| **视觉元素** | 圆角/直角、边框风格、阴影强度、动画类型 |
| **图标/图片** | 页面用到的关键图片 URL（如 logo、背景图） |

### Step 3：设计海报布局

基于提取的风格，设计海报结构（从上到下）：

```
┌──────────────────────────┐
│  装饰元素（氛围层）         │  ← 星空/渐变/纹理等，匹配页面氛围
│                          │
│      主标题               │  ← 页面 h1 或 title，放大加强
│      副标题               │  ← 英文名/slogan
│                          │
│      ─── 分隔线 ───       │
│                          │
│      核心标语              │  ← 页面描述/tagline
│      风格装饰文字          │  ← 可选，系统提示风格等
│                          │
│      [  行动按钮  ]       │  ← "扫码体验" 等
│                          │
│       ┌─────────┐        │
│       │ QR Code │        │  ← 二维码
│       └─────────┘        │
│      SCAN TO PLAY        │
│                          │
└──────────────────────────┘
```

**布局规则**：

- 标题区占上部 1/3，留足呼吸空间
- 二维码区固定在下部，`margin-top: auto` 自动推底
- **海报底部不放任何文字/链接/水印**，二维码 + SCAN TO PLAY 标签之后留干净的空白
- 整体 `max-width` 匹配目标页面的内容宽度感

### Step 4：生成 HTML 海报文件

生成一个**单文件** HTML，包含：

#### 4.1 样式要求

- **完全复用**目标页面的 CSS 变量和配色（直接搬 `:root` 变量）
- **复用**目标页面的字体（搬 Google Fonts link 或 `@import`）
- 海报容器固定尺寸（默认 `width: 750px; height: 1334px`）
- 所有装饰元素用纯 CSS 实现（渐变、伪元素、`box-shadow`），不依赖外部图片
- 可加入轻量动画（扫光线、闪烁星星等），增强视觉吸引力

#### 4.2 二维码

使用公共 QR API 生成：
```
https://api.qrserver.com/v1/create-qr-code/?size=300x300&data={encodedURL}
```

#### 4.3 下载按钮（必须包含）

页面右上角放一个**固定定位**的下载按钮：

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
```

```javascript
document.getElementById('downloadBtn').addEventListener('click', () => {
  const btn = document.getElementById('downloadBtn');
  btn.textContent = 'RENDERING...';
  btn.style.pointerEvents = 'none';
  html2canvas(document.getElementById('poster'), {
    scale: 2,
    useCORS: true,
    backgroundColor: '<背景色>',
    width: <海报宽度>,
    height: <海报高度>,
  }).then(canvas => {
    const link = document.createElement('a');
    link.download = '<项目名>-poster.png';
    link.href = canvas.toDataURL('image/png');
    link.click();
    btn.textContent = 'DOWNLOAD PNG';
    btn.style.pointerEvents = '';
  });
});
```

下载按钮本身**不在海报容器内**，避免被截图截入。样式参考：
```css
.download-btn {
  position: fixed;
  top: 24px;
  right: 24px;
  z-index: 999;
  /* 使用页面的 accent 色 */
}
```

#### 4.4 输出路径

- 文件保存到**用户当前工作目录**，命名为 `poster.html`
- 用 `open poster.html` 在浏览器中预览

### Step 5：预览与交付

1. 用 `open` 命令在浏览器中打开生成的 HTML
2. 告知用户：
   - 右上角 **DOWNLOAD PNG** 按钮可下载 2x 高清图片
   - 海报尺寸和主要设计元素
   - 询问是否需要调整

## 风格适配策略

根据目标页面的不同风格，自动调整装饰方案：

| 页面风格 | 背景处理 | 装饰元素 | 字体偏好 |
|----------|----------|----------|----------|
| **暗色科技** | 深色纯色 + 星点/粒子 | 扫光线、发光边框、等宽字体装饰 | 衬线 + 等宽 |
| **明亮清新** | 浅色渐变 / 白底 | 圆角卡片、柔和阴影、渐变色块 | 无衬线圆体 |
| **复古文艺** | 纸张纹理色 / 暖色调 | 分割线、花纹边框、书法字体 | 衬线宋体 |
| **极简商务** | 纯白/纯黑 | 大量留白、细线条、对比色点缀 | 无衬线黑体 |
| **游戏/娱乐** | 渐变或场景化背景 | 主题相关剪影、粒子效果、霓虹感 | 特殊显示字体 |

## 注意事项

- 海报是**纯 HTML/CSS**，不依赖任何本地图片资源
- 唯一的外部依赖：Google Fonts CDN + QR API + html2canvas CDN
- 下载按钮是**固定定位**在页面上，不属于海报内容区
- 如果页面有明显的 logo 图片 URL，可以在海报中用 `<img>` 引用（设置 `crossorigin`）
- 二维码容器用白色背景 + 圆角，确保在任何深色/浅色海报上都可扫描
