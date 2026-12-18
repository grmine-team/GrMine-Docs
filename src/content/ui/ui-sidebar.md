# Sidebar 侧边栏

侧边栏用于页面侧面的辅助导航，常与主内容区配合使用。

## 基础用法

```html
<aside class="gm-sidebar">
  <div class="gm-sidebar-section">
    <div class="gm-sidebar-heading">入门</div>
    <a class="gm-sidebar-item gm-sidebar-item-active">概览</a>
    <a class="gm-sidebar-item">安装</a>
  </div>
  <div class="gm-sidebar-section">
    <div class="gm-sidebar-heading">组件</div>
    <a class="gm-sidebar-item">按钮</a>
    <a class="gm-sidebar-item">卡片</a>
  </div>
</aside>
```

## 子元素

| 类名 | 说明 |
|------|------|
| `gm-sidebar` | 侧边栏容器 |
| `gm-sidebar-section` | 分组容器 |
| `gm-sidebar-heading` | 分组标题 |
| `gm-sidebar-item` | 导航项 |
| `gm-sidebar-item-active` | 激活状态 |

## 暗色模式

暗色模式下侧边栏背景切换为 `--gm-bg-elevated`（`#1c1b19`），右侧边框使用 `--gm-border`；悬停项使用 `--gm-bg-muted`（`#292826`），激活项文字使用 `--gm-accent`（暗色下为 `--gm-accent-400`）。

## 响应式

在 `max-width: 640px` 的视口中，`.gm-sidebar` 默认隐藏（`display: none`）。
