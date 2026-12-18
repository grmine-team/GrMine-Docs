# 排版

GrMine UI 的排版系统追求清晰层级与舒适阅读体验。

## 字体族

| 用途 | 字体 | CSS 变量 |
|------|------|----------|
| 标题 | Outfit | `--gm-font-heading` |
| 正文 | IBM Plex Sans | `--gm-font-sans` |
| 代码 | JetBrains Mono | `--gm-font-mono` |

字体栈定义：

```css
:root {
  --gm-font-sans: 'IBM Plex Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --gm-font-heading: 'Outfit', 'IBM Plex Sans', sans-serif;
  --gm-font-mono: 'JetBrains Mono', 'Fira Code', 'Cascadia Code', monospace;
}
```

## 字号层级

| 变量 | 大小 | 用途 |
|------|------|------|
| `--gm-text-xs` | 0.75rem (12px) | 辅助标注 |
| `--gm-text-sm` | 0.875rem (14px) | 次要文字 |
| `--gm-text-base` | 1rem (16px) | 正文 |
| `--gm-text-lg` | 1.125rem (18px) | 小标题 |
| `--gm-text-xl` | 1.25rem (20px) | 区块标题 |
| `--gm-text-2xl` | 1.5rem (24px) | 页面标题 |
| `--gm-text-3xl` | 1.875rem (30px) | 大标题 |
| `--gm-text-4xl` | 2.25rem (36px) | 展示标题 |

## 行高

| 变量 | 值 | 适用 |
|------|-----|------|
| `--gm-leading-tight` | 1.25 | 标题 |
| `--gm-leading-normal` | 1.5 | 正文 |
| `--gm-leading-relaxed` | 1.75 | 长文阅读 |

## 字距

| 变量 | 值 | 适用 |
|------|-----|------|
| `--gm-tracking-tight` | -0.03em | 标题 |
| `--gm-tracking-normal` | 0 | 正文 |
| `--gm-tracking-wide` | 0.025em | 徽标、侧边栏分组标题 |
| `--gm-tracking-wider` | 0.05em | 宽字距场景 |

## 字重

CSS 中没有定义字重变量，组件直接使用数值字重：

| 字重 | 值 | 用途 |
|------|-----|------|
| 常规 | 400 | 正文 |
| 中等 | 500 | 标签、按钮、表头、导航项 |
| 半粗 | 600 | 标题、徽标 |

## 排版类

| 类名 | 说明 |
|------|------|
| `gm-h1` ~ `gm-h6` | 标题样式（标题字体、字重 600、紧凑行高）；字号依次为 2.25rem、1.875rem、1.5rem、1.25rem、1.125rem、1rem（`gm-h6` 字重为 500） |
| `gm-text-xs` / `gm-text-sm` / `gm-text-base` / `gm-text-lg` | 字号工具类 |
| `gm-text-muted` / `gm-text-subtle` | 辅助文字 / 弱化文字颜色 |
| `gm-font-mono` | 等宽字体 |
| `gm-prose` | 富文本容器，为段落、列表设置间距与列表符号 |

## 使用示例

```html
<h1 class="gm-h1">页面标题</h1>
<p class="gm-text-base gm-text-muted">正文内容</p>
<code class="gm-font-mono gm-text-sm">const x = 1;</code>
```
