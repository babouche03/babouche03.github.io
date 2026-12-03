---
title: JS Map VS Weakmap
author: Boyifan
date: 2026-12-04 00:18:57
tags:
---
## JavaScript 中的 Map 与 WeakMap

`Map` 和 `WeakMap` 都是 ES6 引入的键值对集合。它们与普通对象 `Object` 最大的区别是：**键不限于字符串**，可以是任意类型（包括对象）。两者名字相近，但设计目标和使用场景差异很大。

### 一、Map

`Map` 是一个可迭代、有序的键值对集合，键可以是任意类型。

```javaScript
const map = new Map();
const objKey = { id: 1 };

map.set("name", "Boyifan");
map.set(objKey, "对象作为键");
map.set(1, "数字作为键");

console.log(map.get("name")); // "Boyifan"
console.log(map.has(objKey)); // true
console.log(map.size);        // 3
```

常用方法：

| 方法 / 属性 | 作用 |
| --- | --- |
| `set(key, value)` | 添加或更新键值对，返回 Map 自身 |
| `get(key)` | 读取值，不存在返回 `undefined` |
| `has(key)` | 判断键是否存在 |
| `delete(key)` | 删除指定键，返回布尔值 |
| `clear()` | 清空所有键值对 |
| `size` | 键值对数量 |

遍历方式：

```javaScript
const map = new Map([
  ["a", 1],
  ["b", 2],
]);

for (const [key, value] of map) {
  console.log(key, value);
}

map.forEach((value, key) => console.log(key, value));
```

`Map` 会保留插入顺序，因此遍历顺序是稳定的。键的比较遵循 **SameValueZero** 规则（类似 `===`，但 `NaN` 等于 `NaN`）。

### 二、WeakMap

`WeakMap` 也是键值对集合，但它的键**必须是对象**（或非全局的 Symbol），并且对键是**弱引用**。

```javaScript
const weak = new WeakMap();
const key = { id: 1 };

weak.set(key, "元数据");
console.log(weak.get(key)); // "元数据"
```

它只有 `set`、`get`、`has`、`delete` 四个方法，**没有** `size`、`clear`，也**不可遍历**。这些限制正是为了实现弱引用：如果允许遍历，就无法确定哪些键已被垃圾回收。

### 三、核心区别

| 对比项 | Map | WeakMap |
| --- | --- | --- |
| 键的类型 | 任意类型 | 只能是对象 / 非全局 Symbol |
| 引用强度 | 强引用 | 弱引用 |
| 是否可枚举 | 是，可 `for...of`、`forEach` | 否，不可遍历 |
| `size` 属性 | 有 | 无 |
| `clear()` 方法 | 有 | 无 |
| 垃圾回收 | 键被外部引用时不会回收 | 键没有其他引用时可被回收，条目自动移除 |
| 使用场景 | 通用键值存储、需要遍历 | 给对象附加数据、缓存、私有数据 |

### 四、弱引用到底意味着什么

`Map` 持有对键的强引用：只要 Map 存在，键对象就不会被垃圾回收。

```javaScript
let map = new Map();
let key = {};
map.set(key, "data");
key = null; // 键对象仍被 map 引用，不会被回收
```

而 `WeakMap` 不影响垃圾回收：

```javaScript
let weak = new WeakMap();
let key = {};
weak.set(key, "data");
key = null; // 没有其他引用了，键和对应值可以被回收
```

这正是 `WeakMap` 能避免内存泄漏的关键。

### 五、使用场景

**Map 适合：**

- 需要保存任意类型的键；
- 需要知道集合大小（`size`）；
- 需要遍历所有键值对；
- 需要频繁增删键值对；
- 需要用对象作为键，同时希望数据生命周期可控。

```javaScript
const cache = new Map();

function getUser(id) {
  if (cache.has(id)) return cache.get(id);
  const user = { id, name: `user-${id}` };
  cache.set(id, user);
  return user;
}
```

**WeakMap 适合：**

- 给对象“附加”数据，但不希望影响该对象的回收；
- 缓存对象计算结果，且缓存应随对象一起消失；
- 模拟对象的私有属性；
- 在库 / 框架中为 DOM 节点、组件实例保存内部状态。

```javaScript
const meta = new WeakMap();

function attachMeta(element) {
  meta.set(element, { clicks: 0 });
}

attachMeta(domNode);
// domNode 被移除且无引用后，对应数据自动可回收
```

用 WeakMap 实现私有数据：

```javaScript
const _data = new WeakMap();

class Counter {
  constructor() {
    _data.set(this, { count: 0 });
  }

  increment() {
    const state = _data.get(this);
    state.count += 1;
  }

  get count() {
    return _data.get(this).count;
  }
}
```
