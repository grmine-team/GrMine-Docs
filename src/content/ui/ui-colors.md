# 色彩系统

GrMine UI 采用暖调中性色 + 蓝色强调色的配色方案，兼顾可读性与温度感。颜色通过 CSS 自定义属性定义，并提供语义令牌用于自动适配暗色模式。

## 中性色

暖调灰色（Stone 色阶），用于文字、背景、边框等基础元素：

| 变量 | 色值 | 用途 |
|------|------|------|
| `--gm-neutral-50` | `#fafaf9` | 页面背景（`--gm-bg`） |
| `--gm-neutral-100` | `#f5f5f4` | 弱化背景（`--gm-bg-muted`：表头、斑马纹、悬停） |
| `--gm-neutral-200` | `#e7e5e4` | 默认边框（`--gm-border`：分割线、边框） |
| `--gm-neutral-300` | `#d6d3d1` | 悬停边框（`--gm-border-hover`）、Switch 关闭态轨道 |
| `--gm-neutral-400` | `#a8a29e` | 占位/弱化文字（`--gm-fg-subtle`） |
| `--gm-neutral-500` | `#78716c` | 辅助文字（`--gm-fg-muted`） |
| `--gm-neutral-600` | `#57534e` | 暗色模式 Switch 轨道、暗色斑马纹悬停 |
| `--gm-neutral-700` | `#44403c` | 深灰调色板储备 |
| `--gm-neutral-800` | `#292524` | Tooltip 背景、暗色代码高亮背景 |
| `--gm-neutral-900` | `#1c1917` | 主文字（`--gm-fg`）、暗色模式强调色文字 |

## 语义令牌

组件内部优先使用语义令牌，它们会在暗色模式下自动切换：

| 变量 | 浅色值 | 用途 |
|------|--------|------|
| `--gm-bg` | `#fafaf9` | 页面背景 |
| `--gm-bg-elevated` | `#ffffff` | 卡片、输入框、弹窗等抬升表面背景 |
| `--gm-bg-muted` | `#f5f5f4` | 弱化背景（表头、悬停、斑马纹） |
| `--gm-fg` | `#1c1917` | 正文与标题文字 |
| `--gm-fg-muted` | `#78716c` | 辅助文字 |
| `--gm-fg-subtle` | `#a8a29e` | 占位文字、弱化图标 |
| `--gm-border` | `#e7e5e4` | 默认边框与分割线 |
| `--gm-border-hover` | `#d6d3d1` | 悬停边框 |
| `--gm-accent` | `#0284c7` | 强调色（主按钮背景、链接、激活态） |
| `--gm-accent-hover` | `#0369a1` | 强调色悬停态 |
| `--gm-accent-fg` | `#ffffff` | 强调色上的文字颜色 |

## 强调色

蓝色系，用于交互元素与关键信息：

| 变量 | 色值 | 用途 |
|------|------|------|
| `--gm-accent-50` | `#f0f9ff` | 浅色背景（导航/侧边栏激活项背景、Hero 渐变） |
| `--gm-accent-100` | `#e0f2fe` | 输入框聚焦光环、Primary 徽标背景、头像背景 |
| `--gm-accent-200` | `#bae6fd` | 浅蓝调色板储备 |
| `--gm-accent-300` | `#7dd3fc` | 暗色模式强调色悬停态（`--gm-accent-hover`） |
| `--gm-accent-400` | `#38bdf8` | 暗色模式强调色（`--gm-accent`） |
| `--gm-accent-500` | `#0ea5e9` | 蓝色调色板基准 |
| `--gm-accent-600` | `#0284c7` | 浅色模式强调色（`--gm-accent`，主按钮背景） |
| `--gm-accent-700` | `#0369a1` | 浅色模式强调色悬停态、Primary 徽标/头像文字 |
| `--gm-accent-800` | `#075985` | 深蓝调色板储备 |
| `--gm-accent-900` | `#0c4a6e` | 深蓝调色板储备 |

## 语义色

用于成功、警告、危险、信息等状态，每个语义色包含浅色背景（`-light`）、主色与深色文字（`-dark`）三个令牌：

| 语义 | 主色 | 浅色背景 | 深色文字 |
|------|------|----------|----------|
| 成功 | `--gm-success` `#16a34a` | `--gm-success-light` `#dcfce7` | `--gm-success-dark` `#15803d` |
| 警告 | `--gm-warning` `#ca8a04` | `--gm-warning-light` `#fef9c3` | `--gm-warning-dark` `#a16207` |
| 危险 | `--gm-danger` `#dc2626` | `--gm-danger-light` `#fee2e2` | `--gm-danger-dark` `#b91c1c` |
| 信息 | `--gm-info` `#2563eb` | `--gm-info-light` `#dbeafe` | `--gm-info-dark` `#1d4ed8` |

> 注意：错误/危险状态使用 `--gm-danger`，库中不存在 `--gm-error` 变量。

## 暗色模式

暗色模式通过 `data-theme="dark"` 启用。它不会修改 `--gm-neutral-*` 原始色板，而是覆盖语义令牌与语义色的浅色背景：

| 变量 | 暗色值 |
|------|--------|
| `--gm-bg` | `#111110` |
| `--gm-bg-elevated` | `#1c1b19` |
| `--gm-bg-muted` | `#292826` |
| `--gm-fg` | `#ececea` |
| `--gm-fg-muted` | `#a3a29e` |
| `--gm-fg-subtle` | `#78776f` |
| `--gm-border` | `#333230` |
| `--gm-border-hover` | `#444240` |
| `--gm-accent` | `--gm-accent-400`（`#38bdf8`） |
| `--gm-accent-hover` | `--gm-accent-300`（`#7dd3fc`） |
| `--gm-accent-fg` | `--gm-neutral-900`（`#1c1917`） |
| `--gm-success-light` / `--gm-warning-light` / `--gm-danger-light` / `--gm-info-light` | `#052e16` / `#422006` / `#450a0a` / `#172554` |

## 使用方式

优先使用语义令牌，让颜色随主题自动切换：

```css
.my-element {
  color: var(--gm-fg);
  background-color: var(--gm-bg-elevated);
  border: 1px solid var(--gm-border);
}
```
