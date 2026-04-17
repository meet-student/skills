# HTML 参考（移动端）

该文档为 `html.md` 的 Skill 内引用整理版，按“问题 -> 方案”组织，便于快速检索。

## 1. 系统能力调用

- 电话：`<a href="tel:10086">`
- 短信：`<a href="sms:10086">`
- 邮件：`<a href="mailto:name@example.com">`
- 选择图片：`<input type="file" accept="image/*">`
- 选择视频：`<input type="file" accept="video/*">`
- 多文件：`<input type="file" multiple>`

## 2. 自动识别控制

```html
<meta name="format-detection" content="telephone=no">
<meta name="format-detection" content="email=no">
<meta name="format-detection" content="telephone=no, email=no">
```

## 3. 移动输入行为

- 数字键盘（电话样式）：`<input type="tel">`
- 数字键盘（纯数字）：`<input type="number" pattern="\d*">`
- 禁止自动大写/自动纠正：

```html
<input autocapitalize="off" autocorrect="off">
```

## 4. URL Scheme 唤醒原生应用

- 基础格式：`scheme://[path][?query]`
- 示例：
  - `weixin://`
  - `alipays://`
  - `alipays://platformapi/startapp?saId=10000007`

使用前提：目标 App 已安装，且当前浏览器未拦截该行为。

## 5. 视口与缓存

- 推荐移动端视口：

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

- 需要强制禁缩放时（仅在产品明确要求）：

```html
<meta name="viewport" content="width=device-width, user-scalable=no, initial-scale=1, minimum-scale=1, maximum-scale=1">
```

- 禁止缓存（谨慎使用）：

```html
<meta http-equiv="Cache-Control" content="no-cache">
```

## 6. Safari 与其他浏览器配置

### Safari 相关

```html
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black">
<link rel="apple-touch-startup-image" href="startup.jpg" media="(device-width: 375px)">
<link rel="apple-touch-icon" sizes="76x76" href="icon.jpg">
<link rel="apple-touch-icon-precomposed" href="icon.jpg">
```

### QQ/UC/360 历史配置

```html
<meta name="x5-orientation" content="portrait">
<meta name="x5-fullscreen" content="true">
<meta name="x5-page-mode" content="app">
<meta name="screen-orientation" content="portrait">
<meta name="full-screen" content="yes">
<meta name="browsermode" content="application">
<meta name="renderer" content="webkit">
```

## 7. `:active` / `:hover` 行为修正

部分移动端可通过在 `body` 上注册空触摸事件激活 `:active`：

```html
<body ontouchstart></body>
```

## 使用建议

1. 先加基础视口与 `format-detection`，再按问题最小化补充。
2. 浏览器私有 `meta` 只在目标环境需要时启用。
3. URL Scheme 需和客户端约定并在目标容器实机验证。
