# Tooltip 工具提示

工具提示用于在悬停时展示简短辅助信息，不占用页面空间。

## 基础用法

```html
<span class="gm-tooltip-wrapper">
  悬停查看
  <span class="gm-tooltip">这是一条提示</span>
</span>
```

## 搭配按钮

```html
<span class="gm-tooltip-wrapper">
  <button class="gm-btn gm-btn-icon gm-btn-primary">+</button>
  <span class="gm-tooltip">新建项目</span>
</span>
```

## 子元素

| 类名 | 说明 |
|------|------|
| `gm-tooltip-wrapper` | 包裹容器，已设置 `position: relative` 与 `display: inline-flex` |
| `gm-tooltip` | 提示框，绝对定位于上方居中，默认透明度为 0 |

## 设计细节

- 仅支持悬停显示：`.gm-tooltip-wrapper:hover .gm-tooltip` 将透明度过渡为 1；库未提供 `:focus` 或 `:focus-within` 规则
- 提示框出现时有 120ms 的透明度过渡
- 提示框下方通过 `::after` 绘制指向触发元素的三角箭头
- 提示框设置了 `white-space: nowrap`，不会自动换行，也没有最大宽度限制；需要换行时请自行覆盖 `white-space` 与 `max-width`
- 提示框设置了 `pointer-events: none`，不会拦截鼠标事件

## 暗色模式

提示框背景固定使用 `--gm-neutral-800`（`#292524`），文字为 `#ffffff`；库没有为 Tooltip 定义暗色模式覆盖规则。
