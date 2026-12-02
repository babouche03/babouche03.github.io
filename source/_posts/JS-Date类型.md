---
title: JS Date类型
date: 2026-12-02 00:47:28
author: Boyifan
tags:
---
## JavaScript 中的 Date 类型详解
Date 是 JavaScript 内置的一个对象，用于处理日期和时间。Date 类型参考了 Java 早期版本中的 java.util.Date。为此，Date 类型将日期
保存为自协调世界时（UTC，Universal Time Coordinated）时间 1970 年 1 月 1 日午夜（零时）至今所
经过的毫秒数。使用这种存储格式， Date 类型可以精确表示 1970 年 1 月 1 日之前及之后 285 616 年的
日期。
要创建日期对象，就使用 new 操作符来调用 Date构造函数：
```javaScript
let now = new Date();
```
在不给 Date 构造函数传参数的情况下，创建的对象将保存当前日期和时间。要基于其他日期和时
间创建日期对象，必须传入其毫秒表示（UNIX 纪元 1970 年 1 月 1 日午夜之后的毫秒数）。ECMAScript
为此提供了两个辅助方法：Date.parse()和 Date.UTC()。
Date.parse()方法接收一个表示日期的字符串参数，尝试将这个字符串转换为表示该日期的毫秒
数
比如，要创建一个表示“2026 年 10 月 27 日”的日期对象，可以使用以下代码：
```javaScript
let someDate = new Date(Date.parse("October 27, 2026"));
```
如果传给 Date.parse()的字符串并不表示日期，则该方法会返回 NaN。如果直接把表示日期的字
符串传给 Date 构造函数，那么 Date 会在后台调用 Date.parse()。换句话说，下面这行代码跟前面
那行代码是等价的：
```javaScript
let someDate = new Date("October 27, 2026");
```
Date.UTC()方法也返回日期的毫秒表示，但使用的是跟 Date.parse()不同的信息来生成这个值。
传给 Date.UTC()的参数是年、零起点月数（1 月是 0，2 月是 1，以此类推） 、日（1~31） 、时（0~23）、
分、秒和毫秒。这些参数中，只有前两个（年和月）是必需的。如果不提供日，那么默认为 1 日。其他
参数的默认值都是 0。
```javaScript
//GMT 时间 2000 年 1 月 1 日零点
let y2k = new Date(Date.UTC(2000, 0));
```
```javaScript
//GMT 时间 2005 年 5 月 5 日下午 5 点 55分 55 秒
let allFivess = new Date(Date.UTC(2005, 4, 5, 17, 55, 55));
```
