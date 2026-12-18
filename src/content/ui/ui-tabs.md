# Tabs 标签页

标签页用于在同一区域切换不同内容视图，减少页面跳转。

## 基础用法

```html
<div class="gm-tabs">
  <div class="gm-tabs-list">
    <button class="gm-tab gm-tab-active">概览</button>
    <button class="gm-tab">详情</button>
    <button class="gm-tab">设置</button>
  </div>
  <div class="gm-tab-panel">
    当前标签页的内容
  </div>
</div>
```

## 胶囊样式

```html
<div class="gm-tabs gm-tabs-pills">
  <div class="gm-tabs-list">
    <button class="gm-tab gm-tab-active">日</button>
    <button class="gm-tab">周</button>
    <button class="gm-tab">月</button>
  </div>
</div>
```

## 变体

| 类名 | 说明 |
|------|------|
| `gm-tabs` | 默认标签页，底部下划线指示 |
| `gm-tabs-pills` | 胶囊标签页，激活项带背景色 |

## 子元素

| 类名 | 说明 |
|------|------|
| `gm-tabs-list` | 标签列表容器 |
| `gm-tab` | 单个标签 |
| `gm-tab-active` | 激活标签 |
| `gm-tab-panel` | 内容面板 |

## 暗色模式

暗色模式下标签文字自动适配为浅色，激活项的文字与底部下划线使用 `--gm-accent`（暗色下为 `--gm-accent-400`）；胶囊样式激活项的背景使用 `--gm-bg-elevated`（暗色下为 `#1c1b19`）并带 `--gm-shadow-xs`，而不是强调色背景。

> 面板显隐可配合 `hidden` 属性：`.gm-tab-panel[hidden]` 会应用 `display: none`。
