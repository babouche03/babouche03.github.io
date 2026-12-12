---
title: HTML5 canvas
author: Boyifan
date: 2026-12-12 22:32:47
tags:
---
## HTML5 Canvas 技术博客

`<canvas>` 是 HTML5 提供的绘图容器，通过 JavaScript 在其中绘制图形、文字、图像甚至逐像素处理。它常用于图表、游戏、图像编辑、动画和数据可视化。

### 一、Canvas 是什么

Canvas 本质上是一块**位图画布**：

- 你通过脚本向画布“像素”上绘制内容；
- 绘制完成后，画面就变成像素，不保留图形对象结构；
- 与 SVG 不同，SVG 是矢量、保留 DOM 节点，每个图形都可单独操作和绑定事件。

| 对比项 | Canvas | SVG |
| --- | --- | --- |
| 图形模型 | 位图（像素） | 矢量（DOM 节点） |
| 缩放 | 可能失真（除非高 DPI 处理） | 无损缩放 |
| 事件 | 需要自己命中检测 | 每个元素可直接绑定 |
| 性能 | 大量图形 / 逐帧动画更优 | 大量节点时开销高 |
| 适用 | 游戏、动画、图像处理、大数据可视化 | 图标、可交互图表、地图 |

选择原则：**需要频繁重绘或大量图形 → Canvas；需要精细交互、可访问性、无损缩放 → SVG。**

### 二、基本使用

```html
<canvas id="myCanvas" width="600" height="400"></canvas>
```

```javaScript
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");
```

要点：

- `width` / `height` 是画布像素尺寸，**不是** CSS 尺寸；CSS 只决定显示大小；
- 不写尺寸时默认 `300 x 150`；
- 只能通过 `getContext` 获取绘图上下文，2D 是最常用的 `"2d"`，还有 `"webgl"` 等；
- Canvas 内容不会被屏幕阅读器识别，需要提供替代文本或语义化描述。

#### 高清屏处理

在 `devicePixelRatio > 1` 的屏幕上，直接绘制会模糊。做法是放大画布像素尺寸，再用 CSS 保持显示尺寸：

```javaScript
const dpr = window.devicePixelRatio || 1;
const rect = canvas.getBoundingClientRect();

canvas.width = rect.width * dpr;
canvas.height = rect.height * dpr;
canvas.style.width = rect.width + "px";
canvas.style.height = rect.height + "px";

ctx.scale(dpr, dpr);
```

之后按 CSS 像素坐标绘制即可。

### 三、绘制基本图形

#### 矩形

```javaScript
ctx.fillStyle = "#4f8cff";
ctx.fillRect(20, 20, 120, 80);

ctx.strokeStyle = "#333";
ctx.lineWidth = 2;
ctx.strokeRect(20, 20, 120, 80);

ctx.clearRect(0, 0, 100, 100);
```

#### 路径与线条

绘制任意形状都遵循：`beginPath()` → 描述路径 → `fill()` / `stroke()`。

```javaScript
ctx.beginPath();
ctx.moveTo(20, 20);
ctx.lineTo(200, 20);
ctx.lineTo(110, 150);
ctx.closePath();

ctx.fillStyle = "#ffd166";
ctx.fill();
ctx.stroke();
```

#### 圆与圆弧

```javaScript
ctx.beginPath();
ctx.arc(150, 150, 60, 0, Math.PI * 2);
ctx.fill();
```

`arc(x, y, radius, startAngle, endAngle, anticlockwise)` 的角度使用弧度。


### 四、样式与颜色

```javaScript
ctx.fillStyle = "rgba(255, 0, 0, 0.5)";
ctx.strokeStyle = "hsl(210, 80%, 50%)";
ctx.lineWidth = 4;
ctx.lineCap = "round";
ctx.lineJoin = "round";
```

常用属性：

| 属性 | 作用 |
| --- | --- |
| `fillStyle` | 填充颜色 / 渐变 / 图案 |
| `strokeStyle` | 描边颜色 / 渐变 / 图案 |
| `lineWidth` | 线宽 |
| `lineCap` | 线端样式（butt / round / square） |
| `lineJoin` | 拐角样式（miter / round / bevel） |
| `globalAlpha` | 全局透明度（0~1） |

渐变：

```javaScript
const gradient = ctx.createLinearGradient(0, 0, 300, 0);
gradient.addColorStop(0, "#4f8cff");
gradient.addColorStop(1, "#a855f7");

ctx.fillStyle = gradient;
ctx.fillRect(0, 0, 300, 120);
```

### 五、绘制文字

```javaScript
ctx.font = "bold 24px sans-serif";
ctx.fillStyle = "#222";
ctx.textAlign = "center";
ctx.textBaseline = "middle";
ctx.fillText("Hello Canvas", 300, 40);

ctx.strokeText("描边文字", 300, 80);
```

测量文字宽度：

```javaScript
const width = ctx.measureText("Hello Canvas").width;
```

### 六、绘制图像

```javaScript
const img = new Image();
img.src = "/images/photo.jpg";

img.onload = () => {
  ctx.drawImage(img, 20, 20);
  ctx.drawImage(img, 20, 20, 200, 120);
  ctx.drawImage(img, 50, 50, 100, 100, 300, 20, 200, 200);
};
```

`drawImage` 有三种重载：原图绘制、缩放绘制、裁剪后绘制。

### 七、变换

Canvas 使用类似矩阵变换的坐标系：

```javaScript
ctx.translate(150, 150);
ctx.rotate(Math.PI / 4);
ctx.scale(1.5, 1.5);

ctx.fillRect(-50, -50, 100, 100);
```

变换会累积，务必配合 `save()` / `restore()` 隔离状态：

```javaScript
ctx.save();
ctx.translate(100, 100);
ctx.rotate(0.5);
ctx.fillRect(0, 0, 80, 80);
ctx.restore();
```

`save` 保存的是当前绘图状态（样式、变换、裁剪等），`restore` 恢复到上一次保存的状态。

### 八、动画

动画的通用模式是：**每帧清空 → 更新状态 → 重新绘制**，用 `requestAnimationFrame` 驱动。

```javaScript
let x = 0;

function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  ctx.beginPath();
  ctx.arc(x, 100, 20, 0, Math.PI * 2);
  ctx.fillStyle = "#4f8cff";
  ctx.fill();

  x = (x + 2) % canvas.width;
  requestAnimationFrame(draw);
}

requestAnimationFrame(draw);
```

要点：

- 使用 `requestAnimationFrame` 而不是 `setInterval`，它会与屏幕刷新同步，并在后台标签页暂停；
- 每帧用 `clearRect` 或重绘背景，否则会叠加残影；
- 动画逻辑尽量复用对象和路径，避免每帧大量创建。

### 九、像素操作

通过 `getImageData` / `putImageData` 可以逐像素处理，适合滤镜、图像分析等。

```javaScript
const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
const data = imageData.data;

for (let i = 0; i < data.length; i += 4) {
  const gray = (data[i] + data[i + 1] + data[i + 2]) / 3;
  data[i] = data[i + 1] = data[i + 2] = gray;
}

ctx.putImageData(imageData, 0, 0);
```

注意：`ImageData` 数据量可能很大，频繁调用会影响性能；跨域图像读取还会触发安全限制。

### 十、事件与交互

Canvas 是单个 DOM 元素，内部图形没有独立事件。常见做法是监听 canvas 事件，再根据坐标做命中检测。

```javaScript
canvas.addEventListener("click", (event) => {
  const rect = canvas.getBoundingClientRect();
  const x = event.clientX - rect.left;
  const y = event.clientY - rect.top;

  if (x > 20 && x < 140 && y > 20 && y < 100) {
    console.log("点中了矩形");
  }
});
```

复杂场景可维护一个图形列表，配合 `isPointInPath()` 或自己计算边界。

### 十一、性能建议

1. **减少状态切换**：批量绘制相同样式的内容。
2. **离屏 Canvas**：复杂 / 静态图形先绘制到离屏 canvas，再整体贴图。
3. **分层绘制**：背景、动态元素分开画布，减少重绘范围。
4. **避免每帧创建对象**，复用路径和临时变量。
5. **按需清屏**：只清空发生变化的区域。
6. **高 DPI 正确处理**，避免模糊和额外缩放开销。

离屏示例：

```javaScript
const off = document.createElement("canvas");
off.width = 200;
off.height = 200;
const offCtx = off.getContext("2d");

offCtx.fillStyle = "#eee";
offCtx.fillRect(0, 0, 200, 200);

ctx.drawImage(off, 100, 100);
```

### 十二、小结

- Canvas 是基于像素的即时绘制画布，适合动画、游戏、图像处理和大量图形。
- 绘制流程：获取上下文 → 设置样式 → 描述路径 / 绘制 → 填充或描边。
- `save` / `restore` 管理状态，`requestAnimationFrame` 驱动动画。
- 高清屏、性能优化和事件命中检测是实际项目中的关键细节。

一句话总结：**Canvas 把“画”的权力交给 JavaScript，理解坐标系、状态栈和逐帧重绘，就能画出任何你想要的东西。**
