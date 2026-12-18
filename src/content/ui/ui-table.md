# Table 表格

表格用于展示结构化数据，提供悬停高亮、斑马纹与横向滚动容器。

## 基础用法

```html
<div class="gm-table-wrapper">
  <table class="gm-table">
    <thead>
      <tr>
        <th>姓名</th>
        <th>角色</th>
        <th>状态</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>张三</td>
        <td>管理员</td>
        <td><span class="gm-badge gm-badge-success">活跃</span></td>
      </tr>
      <tr>
        <td>李四</td>
        <td>编辑</td>
        <td><span class="gm-badge gm-badge-default">离线</span></td>
      </tr>
    </tbody>
  </table>
</div>
```

## 条纹表格

```html
<div class="gm-table-wrapper">
  <table class="gm-table gm-table-striped">
    <!-- ... -->
  </table>
</div>
```

## 变体

| 类名 | 说明 |
|------|------|
| `gm-table` | 默认表格，带水平分割线与悬停高亮 |
| `gm-table-striped` | 斑马纹表格，交替行背景 |
| `gm-table-wrapper` | 表格外层容器，提供边框、圆角与横向滚动 |

## 暗色模式

暗色模式下表格本身不设置背景色（单元格透明，继承页面背景），水平分割线与外层边框使用 `--gm-border`（暗色下为 `#333230`）；普通行悬停使用 `--gm-bg-muted`（`#292826`）；斑马纹的偶数行使用 `--gm-bg-muted`，悬停时使用 `--gm-neutral-600`（`#57534e`）。
