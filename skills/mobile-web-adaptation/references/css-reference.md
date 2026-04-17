# CSS 参考（移动端）

该文档为 `css.md` 的 Skill 内引用整理版，聚焦移动端适配高频策略。

## 目录

- [1. 布局适配](#1-布局适配)
- [2. 横竖屏与滚动体验](#2-横竖屏与滚动体验)
- [3. 触控交互优化](#3-触控交互优化)
- [4. 字体与输入细节](#4-字体与输入细节)
- [5. 渲染优化](#5-渲染优化)
- [6. 常用样式模式](#6-常用样式模式)
- [使用建议](#使用建议)

## 1. 布局适配

### `rem` 方案（750 设计稿）

```css
html {
  font-size: calc(100vw / 7.5);
}
```

### 断点限制（移动端与桌面共存）

```css
@media screen and (max-width: 1024px) {
  html {
    font-size: calc(100vw / 7.5);
  }
}
```

### 背景自适应避免缝隙

```css
.elem {
  background: url("bg.jpg") no-repeat center/100% 100%;
}
```

## 2. 横竖屏与滚动体验

### 横竖屏监听

```css
@media all and (orientation: portrait) {}
@media all and (orientation: landscape) {}
```

### iOS 弹性滚动

```css
.scroll-area {
  overflow: auto;
  -webkit-overflow-scrolling: touch;
}
```

### 阻止滚动传播

```css
.scroll-area {
  overscroll-behavior: contain;
}
```

### 减少滚动条引起的布局抖动

```css
body {
  padding-right: calc(100vw - 100%);
}
```

## 3. 触控交互优化

### 禁止高亮

```css
* {
  -webkit-tap-highlight-color: transparent;
}
```

### 禁止长按与文本选择（需谨慎）

```css
.non-selectable {
  user-select: none;
  -webkit-touch-callout: none;
}

input,
textarea {
  user-select: auto;
}
```

### 修复部分 iOS 点击无效

```css
.clickable-fix {
  cursor: pointer;
}
```

## 4. 字体与输入细节

### 禁止系统字体自动调整

```css
* {
  text-size-adjust: 100%;
}
```

### 占位符样式

```css
input::-webkit-input-placeholder {
  color: #66f;
}
```

### 输入文本垂直对齐

```css
input {
  line-height: normal;
}
```

## 5. 渲染优化

### 动画闪屏修复（3D 上下文）

```css
.anim-wrap {
  perspective: 1000;
  backface-visibility: hidden;
  transform-style: preserve-3d;
}
```

### 硬件加速

```css
.gpu {
  transform: translate3d(0, 0, 0);
}
```

## 6. 常用样式模式

### 1px 边框（高分屏）

```css
.hairline {
  position: relative;
}
.hairline::after {
  content: "";
  position: absolute;
  left: 0;
  top: 0;
  width: 200%;
  height: 200%;
  border: 1px solid #f66;
  transform: scale(.5);
  transform-origin: left top;
}
```

### 文本溢出

```css
.sl-ellipsis {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.ml-ellipsis {
  display: -webkit-box;
  overflow: hidden;
  text-overflow: ellipsis;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
}
```

## 使用建议

1. 先定布局体系（`rem` 或流式），再补交互与渲染细节。
2. 仅在需要时使用全局通配选择器，避免副作用扩大。
3. 与 JS 联动处理滚动/键盘问题时，优先保证可回滚。
