# 间距系统

GrMine UI 基于 4px 基础网格构建间距系统，确保视觉节奏的一致性。

## 间距变量

| 变量 | 值 | 用途 |
|------|-----|------|
| `--gm-space-0` | 0 | 无间距 |
| `--gm-space-1` | 0.25rem (4px) | 图标与文字间距 |
| `--gm-space-2` | 0.5rem (8px) | 紧凑内边距 |
| `--gm-space-3` | 0.75rem (12px) | 组件内边距 |
| `--gm-space-4` | 1rem (16px) | 标准内边距 |
| `--gm-space-5` | 1.25rem (20px) | 区块间距 |
| `--gm-space-6` | 1.5rem (24px) | 大区块间距 |
| `--gm-space-8` | 2rem (32px) | 分区间距 |
| `--gm-space-10` | 2.5rem (40px) | 页面级间距 |
| `--gm-space-12` | 3rem (48px) | 大分区间距 |
| `--gm-space-16` | 4rem (64px) | 页面留白 |
| `--gm-space-20` | 5rem (80px) | 大页面留白 |

## 使用原则

- **组件内部**：使用 `--gm-space-2` 至 `--gm-space-4`
- **组件之间**：使用 `--gm-space-4` 至 `--gm-space-6`
- **区块之间**：使用 `--gm-space-8` 至 `--gm-space-12`
- **页面级留白**：使用 `--gm-space-12` 至 `--gm-space-20`

## 间距工具类

GrMine UI 提供以下基于间距变量的工具类：

- 内边距：`gm-p-0`、`gm-p-2`、`gm-p-4`、`gm-p-6`、`gm-p-8`
- 上外边距：`gm-mt-0`、`gm-mt-1`、`gm-mt-2`、`gm-mt-4`、`gm-mt-6`、`gm-mt-8`
- 下外边距：`gm-mb-0`、`gm-mb-1`、`gm-mb-2`、`gm-mb-4`、`gm-mb-6`、`gm-mb-8`
- 自动左右外边距：`gm-ml-auto`、`gm-mr-auto`

```html
<div class="gm-p-4">内边距 16px</div>
<div class="gm-mt-6">上外边距 24px</div>
```

需要单独设置某一方向的内边距时，可直接使用间距变量：

```css
.example {
  padding-left: var(--gm-space-3);
  padding-top: var(--gm-space-2);
}
```

## 使用示例

```css
.card {
  padding: var(--gm-space-4);
  margin-bottom: var(--gm-space-6);
  gap: var(--gm-space-3);
}
```

遵循间距系统，让界面保持一致的呼吸感——这正是間（Ma）的体现。
