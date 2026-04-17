---
name: mobile-web-adaptation
description: 使用 HTML/CSS/JS 最佳实践构建或改造移动端友好的网页，覆盖响应式布局、触控交互、滚动行为、键盘与输入处理以及浏览器兼容细节。适用于用户提出移动端适配、H5 响应式改造、移动端兼容修复、viewport/meta 配置、触摸/滚动问题修复、iOS Safari 兼容优化，或提升现有网页移动端体验的场景。
---

# 移动端 Web 适配

## 目标

为基于 HTML/CSS/JS 的网页交付可上线的移动端适配，优先保证：

1. 常见移动端宽度下布局稳定
2. 触控、输入与滚动交互可靠
3. iOS Safari 与内嵌 WebView 兼容
4. 变更最小且易维护，验证路径清晰

## 需收集信息

在改动前收集或推断以下信息：

- 目标页面/组件与当前断点
- 设计稿基准宽度（通常 750 或 375）
- 仅移动端适配，还是移动端 + 桌面端共存
- 已知问题（如点击延迟、背景滚动穿透、键盘导致页面塌陷）
- 运行容器（Safari、微信 WebView、Hybrid WebView、Android 浏览器）

若关键信息缺失，使用安全默认值继续，并明确记录假设。

## 默认策略

按以下顺序执行：

1. 建立移动端基础层（`viewport`、基础样式、可缩放单位）
2. 完成布局适配（`rem` 或流式布局、媒体查询、溢出处理）
3. 修复交互问题（触摸反馈、点击/滚动穿透、点击行为）
4. 修复输入与键盘问题（输入模式、iOS 日期解析、键盘回弹）
5. 加平台专项防护（Safari/WebView 特性）
6. 至少在 iOS Safari 与 Android Chrome 视口下验证

## 基础规则

除非项目规范另有约束，否则应用以下规则：

- 添加移动端视口设置：
  - `width=device-width, initial-scale=1`
  - 仅在产品明确要求时禁用缩放
- 保持字体渲染稳定：
  - `text-size-adjust: 100%`
- 需要时关闭点击高亮：
  - `-webkit-tap-highlight-color: transparent`
- 在滚动容器中启用 iOS 平滑滚动：
  - `-webkit-overflow-scrolling: touch`
- 需要时阻断滚动链传播：
  - `overscroll-behavior: contain`

## 布局决策树

每个页面优先采用一种主布局模式：

1. **设计稿驱动的 H5 页面**
   - 750 设计稿优先使用 `rem`：`html { font-size: calc(100vw / 7.5); }`
   - 必要时对大屏增加上限控制
2. **内容/产品型页面**
   - 优先采用流式布局 + flex/grid + `clamp()` 字体策略
3. **移动端与桌面端混合页面**
   - 保持桌面样式为默认
   - 在 `max-width` 媒体查询中增加移动端覆盖样式

若 `rem` 导致边缘误差，优先局部补丁（明确尺寸或弹性约束），避免整套重写。

## 交互修复模式

按问题症状选择方案：

- **点击延迟 / 点击反馈不一致**
  - 优先使用 Pointer Events 或 `touch-action`
  - 仅在旧环境确有需要时引入 fast-click 类兼容方案
- **弹窗滚动穿透**
  - 使用 fixed + 保存 `scrollTop` 的方式锁定 `body`
  - 关闭弹窗后恢复原滚动位置
- **长按菜单 / 文本选择冲突**
  - 将 `user-select: none` 和 `-webkit-touch-callout: none` 限定在非输入区域
  - 对 `input` / `textarea` 重新开启可选中
- **移动端 hover/active 行为不一致**
  - 避免仅依赖 hover 的交互提示
  - 确保可点击元素有可见 `:active` 反馈

## 输入与数据安全

- 使用语义化输入类型：
  - `type="tel"` 适用于电话类输入
  - `inputmode="numeric"` 用于明确数字键盘意图
- 仅对严格输入字段关闭自动大写/自动纠正
- iOS 日期解析前，将 `YYYY-MM-DD HH:mm:ss` 转换为斜杠格式后再构造 `Date`
- 涉及输入法兼容时，用 `input` 事件替代基于 `keyup` 的变更监听

## 浏览器与 WebView 兼容

按运行环境需要启用：

- 增加 `format-detection`，关闭自动电话/邮箱识别
- 遇到前进后退缓存问题时，用 `pageshow` + `persisted` 处理
- 内嵌浏览器自动播放媒体时，需等待平台就绪并绑定首次用户手势

仅在目标环境需要时再添加浏览器专属 meta/配置。

## 输出约定

完成实现时需输出：

1. 改了什么（文件 + 关键适配项）
2. 为什么改（问题与方案映射）
3. 做了哪些验证（视口/设备/场景）
4. 剩余风险与后续建议

使用以下简洁清单格式：

```markdown
移动端适配清单：
- [x] 已完成 viewport 与基础移动端配置
- [x] 已完成目标断点下的响应式布局验证
- [x] 已完成触控交互验证
- [x] 已完成滚动锁定 / overscroll 行为验证
- [x] 已完成输入与键盘行为验证
- [x] 已完成 iOS Safari/WebView 边界场景验证
```

## 参考文件

- 主题映射请阅读 [references/source-index.md](references/source-index.md)
- 详细片段与流程请阅读 [references/mobile-playbook.md](references/mobile-playbook.md)
- HTML 分类参考请阅读 [references/html-reference.md](references/html-reference.md)
- CSS 分类参考请阅读 [references/css-reference.md](references/css-reference.md)
- JS 分类参考请阅读 [references/js-reference.md](references/js-reference.md)
