# 来源索引

该 Skill 基于项目现有知识库构建，按 `html.md` / `css.md` / `js.md` 三个分类拆分引用。
为便于在 Skill 内稳定获取上下文，已在 `references/` 下提供对应镜像整理版：

- `references/html-reference.md`
- `references/css-reference.md`
- `references/js-reference.md`

## 分类引用

### `html.md`

- 移动端 `meta` 配置（`viewport`、`format-detection`、缓存与 Safari 相关配置）
- 系统能力调用（电话、短信、邮件、相册/文件、URL Scheme 唤醒原生应用）
- 输入行为控制（数字键盘、自动大写与自动纠正开关）
- 移动浏览器特性处理（`:active` 与 `:hover` 行为修正）

### `css.md`

- 响应式布局方案（`rem` 适配、媒体查询断点、横竖屏）
- 滚动体验优化（弹性滚动、滚动传播控制、滚动条抖动处理）
- 触控交互优化（禁用高亮、禁用长按、可点击元素修复）
- 渲染与视觉细节（动画闪屏修复、硬件加速、1px 边框、文本溢出）

### `js.md`

- 点击/滑动穿透处理（点击延迟、弹窗期间背景滚动锁定）
- 页面往返与缓存处理（`pageshow`、BFCache 场景）
- iOS 兼容性修复（日期解析、输入监听、键盘导致的高度坍塌）
- 常见交互能力（回到顶部、懒加载、媒体自动播放、扫码识别优化）

## 快速选型映射

### HTML 适用主题

- 视口与缩放控制
- `format-detection` 自动识别控制
- 输入框属性（`autocapitalize`、`autocorrect`、`type`、`accept`）
- URL Scheme 拉起原生应用
- Safari/第三方浏览器特定 `meta`

### CSS 适用主题

- `rem` 与断点适配
- 横竖屏媒体查询
- 滚动与 overscroll 控制
- 触控高亮与长按行为
- 占位符样式、1px 边框、文本溢出
- GPU 加速与动画稳定性

### JS 适用主题

- 点击延迟与触控事件
- 弹窗滚动穿透与 body 锁定
- `pageshow` 与 BFCache 刷新策略
- iOS 日期解析兼容
- 键盘相关回弹与输入事件兼容
- `IntersectionObserver` 懒加载与触底加载

## 使用规则

1. 先按症状定位到分类（HTML/CSS/JS），再选最小可用方案。
2. 避免一次性全量套用片段，只改与问题直接相关的部分。
3. 保持与目标代码库现有命名和风格一致。
4. 每完成一组改动即回归验证，不要等到全部改完才测试。

## 建议读取顺序

1. 先读 `references/source-index.md` 做问题归类。
2. 再读 `references/mobile-playbook.md` 获取通用流程和验证矩阵。
3. 最后按问题类型读取 `references/html-reference.md`、`references/css-reference.md`、`references/js-reference.md` 中的对应章节。
