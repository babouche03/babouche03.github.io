---
title: commonJS与ES Module
author: Boyifan
date: 2026-12-18 17:14:26
tags:
---
## CommonJS 与 ES Module

模块化解决的是三件事：**隔离作用域、组织代码、管理依赖**。JavaScript 历史上先后有两种主流方案：Node.js 用的 CommonJS（CJS），和语言标准自带的 ES Module（ESM）。两者写法相似，但底层机制不同。

### 一、CommonJS

CommonJS 是 Node.js 早期的模块规范，核心就四个东西：`require`、`module.exports`、`exports`、模块缓存。

#### 导出

```javaScript
// math.js
const add = (a, b) => a + b;

module.exports = {
  add,
  pi: 3.14,
};
```

也可以用 `exports`：

```javaScript
exports.add = (a, b) => a + b;
exports.pi = 3.14;
```

注意：`exports` 只是 `module.exports` 的初始引用，**重新赋值 `exports` 不会被导出**。

```javaScript
exports = { add };       // 错误，导出对象没有变
module.exports = { add }; // 正确
```

#### 导入

```javaScript
const math = require("./math");
console.log(math.add(1, 2));

const { add, pi } = require("./math");
```

#### 核心特点

- **运行时加载**：`require` 是一个普通的函数调用，执行到哪一行才加载哪个模块。
- **同步加载**：加载完成才继续执行，所以适合服务端本地文件，不适合浏览器直接加载网络模块。
- **值拷贝**：`require` 拿到的是导出对象当时的引用 / 值，之后模块内部变量变化不会反映到已导入的值。对对象属性而言，由于共享同一对象，属性变化可见。
- **模块缓存**：同一个模块只执行一次，结果缓存在 `require.cache`，重复 `require` 拿到同一份导出。
- **动态性**：路径可以拼接变量，`require` 可以写在 `if` 里。

```javaScript
const name = "math";
const math = require(`./${name}`); // 合法
```

### 二、ES Module

ESM 是 ECMAScript 官方标准，也是现代浏览器和 Node.js 支持的模块方案。

#### 导出

```javaScript
// math.js
export const add = (a, b) => a + b;
export const pi = 3.14;

const multiply = (a, b) => a * b;
export default multiply;
```

也可以统一导出：

```javaScript
const add = (a, b) => a + b;
const pi = 3.14;

export { add, pi };
```

#### 导入

```javaScript
import multiply, { add, pi } from "./math.js";
import * as math from "./math.js";

console.log(add(1, 2));
console.log(math.pi);
```

#### 核心特点

- **编译时静态解析**：`import` / `export` 只能写在模块顶层，路径必须是静态字符串，不能拼接变量。
- **静态结构带来的好处**：打包工具可以提前分析依赖、做 tree-shaking、检测未导出 / 未使用的内容。
- **实时绑定（live binding）**：导入的不是值拷贝，而是对导出变量的实时引用。导出方变量变化，导入方能拿到最新值。
- **严格模式**：ESM 自动启用严格模式，顶层 `this` 是 `undefined`。
- **异步加载**：浏览器中通过 `<script type="module">` 异步加载，模块脚本默认延迟执行。
- **只读引用**：导入的绑定是只读的，不能在导入方重新赋值。

实时绑定示例：

```javaScript
// counter.js
export let count = 0;

export function increment() {
  count++;
}
```

```javaScript
// main.js
import { count, increment } from "./counter.js";

console.log(count); // 0
increment();
console.log(count); // 1（CJS 里通常还是 0）
```

### 三、核心区别对比

| 对比项 | CommonJS | ES Module |
| --- | --- | --- |
| 出现背景 | Node.js 社区规范 | ECMAScript 语言标准 |
| 语法 | `require` / `module.exports` | `import` / `export` |
| 加载时机 | 运行时 | 编译时（静态解析） |
| 加载方式 | 同步 | 异步（浏览器） |
| 导出内容 | 值拷贝 / 对象引用 | 实时绑定 |
| 是否支持动态路径 | 支持 | 静态 `import` 不支持，可用动态 `import()` |
| 顶层 `this` | `module.exports` | `undefined` |
| 严格模式 | 默认不开启 | 自动开启 |
| 循环依赖 | 返回已执行部分的导出，可能拿到不完整对象 | 依靠实时绑定，行为更可预测 |
| Tree-shaking | 较难 | 容易 |

### 四、循环依赖时的差异

**CommonJS**：模块执行到一半被 require，会返回当前已经赋值的部分。

```javaScript
// a.js
exports.done = false;
const b = require("./b.js");
exports.done = true;

// b.js
const a = require("./a.js");
console.log(a.done); // false（a 还没执行完）
```

**ESM**：会先建立好导入导出映射，再执行代码；访问未初始化的变量会报错，而不是拿到 `undefined`。

```javaScript
// a.js
import { b } from "./b.js";
export const a = "a";

// b.js
import { a } from "./a.js";
console.log(a); // ReferenceError：初始化前访问
```

### 五、在 Node.js 中的使用

Node.js 对两种模块的判定：

- 文件后缀：`.mjs` 强制 ESM，`.cjs` 强制 CJS，`.js` 看 `package.json` 的 `type` 字段；
- `"type": "module"` → `.js` 当作 ESM；
- `"type": "commonjs"` 或未设置 → `.js` 当作 CJS。

```json
{
  "type": "module"
}
```

ESM 中的动态导入：

```javaScript
const path = "./math.js";
const math = await import(path);
```

CommonJS 中加载 ESM 需要用动态 `import()`；ESM 中可以导入 CommonJS，但默认导出和具名导出的对应关系受 Node 规则限制，实际项目建议统一用一种规范。

### 六、浏览器中的使用

```html
<script type="module" src="./main.js"></script>
```

要点：

- 必须写 `type="module"`；
- 模块脚本默认 `defer`，不会阻塞 HTML 解析；
- 模块内自动严格模式；
- 每个模块只执行一次，跨模块共享同一实例；
- 本地文件直接打开可能受 CORS 限制，需要本地服务器。

### 七、如何选择

- **新项目 / 现代前端**：优先 ES Module，标准和工具链支持最好。
- **Node.js 老项目 / 需要大量同步动态加载**：可以继续 CommonJS。
- **同一项目**：尽量统一，避免混用导致的导入导出语义混乱。
- **需要按条件或运行时动态加载**：两种方案都可以用 `import()` 动态导入。

一句话总结：**CommonJS 是运行时同步加载的值拷贝模型，ES Module 是编译时静态解析的实时绑定模型；前者灵活适合 Node 生态早期，后者规范、可优化，是现代 JavaScript 的标准方案。**
