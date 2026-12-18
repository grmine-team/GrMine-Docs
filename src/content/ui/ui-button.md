# Button 按钮

按钮用于触发操作或提交表单，是界面中最基础的交互元素。

## 基础用法

```html
<button class="gm-btn">基础按钮</button>
<button class="gm-btn gm-btn-primary">主要按钮</button>
<button class="gm-btn gm-btn-secondary">次要按钮</button>
<button class="gm-btn gm-btn-ghost">幽灵按钮</button>
<button class="gm-btn gm-btn-danger">危险按钮</button>
```

> `gm-btn` 是基础类，只提供尺寸、圆角、字体与交互状态，本身为透明背景与透明边框；实际使用时应搭配一个变体类。

## 变体

| 类名 | 说明 |
|------|------|
| `gm-btn` | 基础类，透明背景与透明边框，需搭配变体类 |
| `gm-btn-primary` | 主要按钮，实心强调色背景（`--gm-accent`） |
| `gm-btn-secondary` | 次要按钮，使用 `--gm-bg-elevated` 背景与 `--gm-border` 边框 |
| `gm-btn-ghost` | 幽灵按钮，透明背景、无边框，悬停时出现弱背景与边框 |
| `gm-btn-danger` | 危险按钮，红色实心背景 |

## 尺寸

```html
<button class="gm-btn gm-btn-sm">小按钮</button>
<button class="gm-btn">默认尺寸</button>
<button class="gm-btn gm-btn-lg">大按钮</button>
```

| 修饰符 | 说明 |
|--------|------|
| `gm-btn-sm` | 小尺寸，适合紧凑布局 |
| `gm-btn-lg` | 大尺寸，适合突出操作 |

## 状态

```html
<button class="gm-btn" disabled>禁用状态</button>
```

## 图标按钮

```html
<button class="gm-btn gm-btn-icon gm-btn-primary">+</button>
<button class="gm-btn gm-btn-icon gm-btn-ghost">×</button>
```

| 修饰符 | 说明 |
|--------|------|
| `gm-btn-icon` | 图标按钮，正方形等宽高 |

## 暗色模式

按钮通过语义色彩变量自动适配暗色模式：主按钮背景切换为 `--gm-accent-400`、文字切换为 `--gm-neutral-900`；次要按钮使用深色抬升背景与边框；幽灵按钮保持透明，悬停时使用 `--gm-bg-muted` 与 `--gm-border`。库中没有为幽灵按钮单独定义暗色边框样式。
