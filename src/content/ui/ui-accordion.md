# Accordion 手风琴

手风琴用于折叠/展开内容区域，节省页面空间，适合 FAQ、设置项等场景。

## 基础用法

```html
<div class="gm-accordion">
  <div class="gm-accordion-item">
    <button class="gm-accordion-trigger">
      什么是 GrMine UI？
      <span class="gm-accordion-icon">▼</span>
    </button>
    <div class="gm-accordion-content" hidden>
      GrMine UI 是一款追求精致极简的 CSS 组件库。
    </div>
  </div>
  <div class="gm-accordion-item gm-accordion-item-open">
    <button class="gm-accordion-trigger">
      如何安装？
      <span class="gm-accordion-icon">▼</span>
    </button>
    <div class="gm-accordion-content">
      从 GitHub 仓库下载 `grmine-ui.css` 并引入即可。
    </div>
  </div>
</div>
```

## 子元素

| 类名 | 说明 |
|------|------|
| `gm-accordion` | 手风琴容器 |
| `gm-accordion-item` | 单个折叠项 |
| `gm-accordion-trigger` | 折叠项触发按钮 |
| `gm-accordion-icon` | 展开指示图标（展开时旋转 180°） |
| `gm-accordion-content` | 折叠项内容 |
| `gm-accordion-item-open` | 展开状态 |

## 注意事项

- 内容显隐由 `.gm-accordion-content` 的 `hidden` 属性控制（库内置 `.gm-accordion-content[hidden] { display: none }` 规则）
- 在 `.gm-accordion-item` 上添加 `gm-accordion-item-open` 只会让 `.gm-accordion-icon` 旋转 180°，不会自动隐藏或显示内容；展开时应同时移除内容元素的 `hidden` 属性
- 展开/折叠交互需配合 JavaScript 切换 `hidden` 属性与 `gm-accordion-item-open` 类名

## 暗色模式

手风琴容器本身不设置背景色，暗色模式下边框通过 `--gm-border` 自动适配；触发按钮悬停使用 `--gm-bg-muted`（`#292826`），文字与图标分别使用 `--gm-fg`、`--gm-fg-muted` 的暗色值。
