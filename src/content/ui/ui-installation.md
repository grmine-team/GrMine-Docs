# 安装

GrMine UI 目前不提供 npm 包或公共 CDN，样式文件托管在 GitHub 仓库 [grmine-team/GrMine-Docs](https://github.com/grmine-team/GrMine-Docs) 的 `src/lib/grmine-ui.css`。

## 获取样式文件

### 直接下载

打开 [grmine-ui.css](https://github.com/grmine-team/GrMine-Docs/blob/master/src/lib/grmine-ui.css)，点击 Raw 或下载按钮，保存为 `grmine-ui.css` 后放入项目目录。

### 克隆仓库

```bash
git clone https://github.com/grmine-team/GrMine-Docs.git
```

然后将仓库中的 `src/lib/grmine-ui.css` 复制到自己的项目中。

## 引入样式

在 HTML 中引入：

```html
<link rel="stylesheet" href="/path/to/grmine-ui.css" />
```

或在项目入口文件中引入：

```js
import './lib/grmine-ui.css';
```

## 环境要求

GrMine UI 是纯 CSS 库，无 JavaScript 依赖。样式使用了 CSS 自定义属性、Flexbox `gap`、`inset`、`:focus-visible` 和 `backdrop-filter` 等特性，建议使用以下浏览器版本：

- Chrome 87+
- Firefox 103+
- Safari 15.4+
- Edge 87+

## 验证安装

引入样式后，使用以下代码验证是否正常工作：

```html
<button class="gm-btn gm-btn-primary">Hello GrMine</button>
```

若按钮显示为带圆角的蓝色按钮，说明安装成功。
