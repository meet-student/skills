# JS 参考（移动端）

该文档为 `js.md` 的 Skill 内引用整理版，覆盖移动端常见交互与兼容修复。

## 目录

- [1. 点击延迟与点击穿透](#1-点击延迟与点击穿透)
- [2. 弹窗滑动穿透（body 锁定）](#2-弹窗滑动穿透body-锁定)
- [3. BFCache 往返刷新](#3-bfcache-往返刷新)
- [4. iOS 日期解析兼容](#4-ios-日期解析兼容)
- [5. 输入与键盘相关修复](#5-输入与键盘相关修复)
- [6. 实用交互能力](#6-实用交互能力)
- [7. 媒体自动播放](#7-媒体自动播放)
- [使用建议](#使用建议)

## 1. 点击延迟与点击穿透

- 优先使用现代事件模型（Pointer Events / `touch-action`）。
- 旧环境可按需接入 fastclick 类方案。

```js
import FastClick from "fastclick";
FastClick.attach(document.body);
```

## 2. 弹窗滑动穿透（body 锁定）

### 样式

```css
body.static {
  position: fixed;
  left: 0;
  width: 100%;
}
```

### 逻辑

```js
const body = document.body;
let savedTop = 0;

function openModal() {
  savedTop = document.scrollingElement.scrollTop || 0;
  body.classList.add("static");
  body.style.top = `-${savedTop}px`;
}

function closeModal() {
  body.classList.remove("static");
  body.style.top = "";
  document.scrollingElement.scrollTo(0, savedTop);
}
```

## 3. BFCache 往返刷新

页面在前进/后退时可能走 BFCache，不会重新执行初始化逻辑。

```js
window.addEventListener("pageshow", (e) => {
  if (e.persisted) location.reload();
});
```

## 4. iOS 日期解析兼容

Safari 对 `YYYY-MM-DD HH:mm:ss` 兼容差，建议转为 `/`：

```js
const date = "2019-03-31 21:30:00";
const parsed = new Date(date.replace(/-/g, "/"));
```

## 5. 输入与键盘相关修复

### 输入监听

输入法场景中优先使用 `input` 事件，不依赖 `keyup`。

```js
const input = document.getElementById("input");
input.addEventListener("input", (e) => {
  console.log(e.target.value);
});
```

### 键盘导致页面高度坍塌

```js
const input = document.getElementById("input");
let scrollTop = 0;

input.addEventListener("focus", () => {
  scrollTop = document.scrollingElement.scrollTop;
});

input.addEventListener("blur", () => {
  document.scrollingElement.scrollTo(0, scrollTop);
});
```

## 6. 实用交互能力

### 回到顶部（平滑滚动）

```js
document.body.scrollIntoView({ behavior: "smooth" });
```

### 懒加载/触底加载（IntersectionObserver）

```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      // 执行懒加载或触底请求
    }
  });
});
```

## 7. 媒体自动播放

### 直接触发

```js
audio.play();
video.play();
```

### 微信容器触发

```js
document.addEventListener("WeixinJSBridgeReady", () => {
  audio.play();
  video.play();
});
```

### 首次用户手势触发（iOS 常见要求）

```js
document.body.addEventListener("touchstart", () => {
  audio.play();
  video.play();
}, { once: true });
```

## 使用建议

1. 滚动锁定、BFCache、键盘回弹属于高风险项，改后必须实机验证。
2. 同一问题优先选一个策略，避免多个策略互相覆盖。
3. 事件监听注意解绑时机，避免内存泄漏或重复触发。
