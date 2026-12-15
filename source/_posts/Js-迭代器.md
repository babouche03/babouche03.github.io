---
title: Js 迭代器
author: Boyifan
date: 2026-12-15 22:25:10
tags:
---
## JS 迭代器
迭代的英文“iteration”源自拉丁文 itero，意思是“重复”或“再来”。在软件开发领域，“迭代”
的意思是按照顺序反复多次执行一段程序，通常会有明确的终止条件。 ECMAScript 6 规范新增了两个高
级特性：迭代器和生成器。使用这两个特性，能够更清晰、高效、方便地实现迭代。

迭代器就是**一个能一个一个吐出数据的对象**。它的核心只有一个方法：`next()`。

每次调用 `next()`，返回一个对象：

- `{ value: 数据, done: false }`：还有数据；
- `{ value: undefined, done: true }`：吐完了。

### 一、手写一个迭代器

```javaScript
function createIterator(arr) {
  let index = 0;

  return {
    next() {
      if (index < arr.length) {
        return { value: arr[index++], done: false };
      }
      return { value: undefined, done: true };
    },
  };
}

const it = createIterator(["a", "b", "c"]);

console.log(it.next()); // { value: "a", done: false }
console.log(it.next()); // { value: "b", done: false }
console.log(it.next()); // { value: "c", done: false }
console.log(it.next()); // { value: undefined, done: true }
```

### 二、可迭代对象

一个对象只要实现了 `Symbol.iterator` 方法，并且这个方法返回一个迭代器，它就是**可迭代对象**，就可以用 `for...of`。

```javaScript
const iterable = {
  names: ["张三", "李四", "王五"],

  [Symbol.iterator]() {
    let index = 0;
    const names = this.names;

    return {
      next() {
        if (index < names.length) {
          return { value: names[index++], done: false };
        }
        return { value: undefined, done: true };
      },
    };
  },
};

for (const name of iterable) {
  console.log(name);
}
```

`for...of` 做的事很简单：拿到 `Symbol.iterator` 返回的迭代器，不停调用 `next()`，直到 `done` 为 `true`。

### 三、哪些东西天生可迭代

- 数组 `Array`
- 字符串 `String`
- `Map`、`Set`
- `arguments`
- NodeList
- Generator 返回的对象

```javaScript
for (const ch of "abc") {
  console.log(ch); // a b c
}

for (const [key, value] of new Map([["a", 1], ["b", 2]])) {
  console.log(key, value);
}
```

### 四、迭代器还能用在哪

凡是“按顺序逐个取值”的地方，底层基本都用了迭代器：

```javaScript
const arr = [1, 2, 3];

const copy = [...arr];           // 展开
const [first, second] = arr;     // 解构
const set = new Set(arr);        // 构造集合
```

### 五、生成器：写迭代器的偷懒方式

手写 `next()` 比较繁琐，可以用生成器函数 `function*`。它会自动返回一个迭代器，遇到 `yield` 就暂停并吐出一个值。

```javaScript
function* createIterator(items) {
  for (const item of items) {
    yield item;
  }
}

const it = createIterator(["a", "b", "c"]);

console.log(it.next()); // { value: "a", done: false }
console.log(it.next()); // { value: "b", done: false }
console.log(it.next()); // { value: "c", done: false }
console.log(it.next()); // { value: undefined, done: true }
```

也可以做无限迭代器：

```javaScript
function* counter() {
  let n = 1;
  while (true) {
    yield n++;
  }
}

const c = counter();
console.log(c.next().value); // 1
console.log(c.next().value); // 2
console.log(c.next().value); // 3
```

### 六、迭代器 vs 可迭代对象

| 概念 | 特点 |
| --- | --- |
| 迭代器 | 有 `next()` 方法的对象 |
| 可迭代对象 | 有 `Symbol.iterator` 方法，返回一个迭代器 |

简单记：**迭代器负责“取下一个”，可迭代对象负责“能被遍历”。**

### 七、总结

- 迭代器的核心是 `next()` 返回 `{ value, done }`。
- 实现了 `Symbol.iterator` 的对象可以被 `for...of` 遍历。
- 生成器 `function*` + `yield` 是创建迭代器最简单的方式。
- 展开、解构、`for...of`、`new Set()` 等都依赖迭代器。
