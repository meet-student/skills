# 移动端适配实战手册

当任务需要超出 `SKILL.md` 的实现细节时，使用本手册。

## 目录

- [1) 基线代码片段集](#1-基线代码片段集)
- [2) 弹窗防穿透模式](#2-弹窗防穿透模式)
- [3) iOS 日期解析安全处理](#3-ios-日期解析安全处理)
- [4) BFCache 刷新策略](#4-bfcache-刷新策略)
- [5) 输入行为保护](#5-输入行为保护)
- [6) 响应式验证矩阵](#6-响应式验证矩阵)
- [7) 最小改动原则](#7-最小改动原则)

## 1) 基线代码片段集

按需选用，避免机械全量套用。

### HTML 基线

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="format-detection" content="telephone=no, email=no">
```

### CSS 基线

```css
html {
  font-size: calc(100vw / 7.5); /* 750 设计稿 */
}

@media (min-width: 1024px) {
  html {
    font-size: 80px; /* 大屏字体上限 */
  }
}

* {
  -webkit-tap-highlight-color: transparent;
  text-size-adjust: 100%;
}
```

### 滚动容器基线

```css
.scroll-area {
  overflow: auto;
  -webkit-overflow-scrolling: touch;
  overscroll-behavior: contain;
}
```

## 2) 弹窗防穿透模式

```css
body.__lock-scroll {
  position: fixed;
  left: 0;
  width: 100%;
}
```

```js
let __savedScrollTop = 0;

export function lockBodyScroll() {
  __savedScrollTop = document.scrollingElement.scrollTop || 0;
  document.body.classList.add("__lock-scroll");
  document.body.style.top = `-${__savedScrollTop}px`;
}

export function unlockBodyScroll() {
  document.body.classList.remove("__lock-scroll");
  document.body.style.top = "";
  document.scrollingElement.scrollTo(0, __savedScrollTop);
}
```

## 3) iOS 日期解析安全处理

```js
export function parseMobileSafeDate(raw) {
  if (typeof raw !== "string") return new Date(raw);
  return new Date(raw.replace(/-/g, "/"));
}
```

## 4) BFCache 刷新策略

```js
window.addEventListener("pageshow", (e) => {
  if (e.persisted) {
    window.location.reload();
  }
});
```

仅当确认页面在前进/后退时状态异常时使用。

## 5) 输入行为保护

```html
<input type="text" autocapitalize="off" autocorrect="off">
<input type="tel" inputmode="numeric" pattern="[0-9]*">
```

```js
const input = document.querySelector("#search");
input.addEventListener("input", (e) => {
  // 对输入法友好的更新逻辑
  console.log(e.target.value);
});
```

## 6) 响应式验证矩阵

至少验证以下视口：

- 320 x 568（小屏 iPhone）
- 375 x 812（主流 iPhone 基线）
- 390 x 844 / 393 x 852（较新 iPhone/Android）
- 414 x 896（大屏手机）
- 768 x 1024（若支持平板则验证竖屏）

测试场景：

1. 首屏渲染与安全区间距
2. 点击热区与按压反馈状态
3. 弹窗开关与背景滚动锁定
4. 页面底部输入框的键盘开关
5. 前进/后退后的页面状态
6. 长内容滚动与嵌套滚动区域

## 7) 最小改动原则

1. 优先局部修复，避免全局重构。
2. 除非现有布局不可维护，否则不替换整套布局体系。
3. 浏览器特定代码要隔离并就地标注用途。
4. 如新增工具函数，保持纯函数与可复用性。
