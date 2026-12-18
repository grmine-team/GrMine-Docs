# Modal 模态框

模态框用于在当前页面上层展示内容，要求用户进行交互后才能返回主界面。

## 基础用法

```html
<!-- 遮罩层 -->
<div class="gm-modal-overlay">
  <!-- 对话框 -->
  <div class="gm-modal">
    <div class="gm-modal-header">
      <h3 class="gm-modal-title">确认操作</h3>
      <button class="gm-modal-close">×</button>
    </div>
    <div class="gm-modal-body">
      确定要删除此项目吗？此操作不可撤销。
    </div>
    <div class="gm-modal-footer">
      <button class="gm-btn gm-btn-ghost">取消</button>
      <button class="gm-btn gm-btn-danger">删除</button>
    </div>
  </div>
</div>
```

## 子元素

| 类名 | 说明 |
|------|------|
| `gm-modal-overlay` | 遮罩层，固定定位覆盖全屏 |
| `gm-modal` | 对话框主体 |
| `gm-modal-header` | 头部区域 |
| `gm-modal-title` | 标题 |
| `gm-modal-close` | 关闭按钮 |
| `gm-modal-body` | 内容区域 |
| `gm-modal-footer` | 底部操作区 |

## 注意事项

- 组件库只提供样式，未提供显隐辅助类或 JavaScript 逻辑；需自行控制渲染或切换自定义显示类（`.gm-modal-overlay` 使用 `display: flex`，仅添加 `hidden` 属性不会覆盖该声明）
- 点击遮罩层关闭需要自行绑定事件
- 打开模态框时建议锁定页面滚动（`document.body.style.overflow = 'hidden'`）
- 对话框默认 `max-width: 28rem`、`max-height: 85vh`，内容区 `.gm-modal-body` 可纵向滚动
- 打开时自带遮罩淡入与对话框弹入动画

## 暗色模式

暗色模式下对话框背景切换为 `--gm-bg-elevated`（`#1c1b19`），边框与阴影适配暗色令牌；遮罩层没有单独的暗色覆盖，仍使用 `rgba(0, 0, 0, 0.4)`。
