---
title: Java 包装类型
author: Boyifan
date: 2026-12-29 21:09:12
tags:
---
Java中的基础类型和引用类型

## 什么是基本数据类型？
8 种基本类型及其位数（bit）：
- byte/8
- char/16
- short/16
- int/32
- float/32
- long/64
- double/64
- boolean/~

boolean 只有两个值：true、false，可以使用 1 bit 来存储，但是具体大小没有明确规定。对 boolean 的运算和局部变量会编译为 JVM 的 int 类型，使用 1 来表示 true，0 表示 false。JVM 支持 boolean 数组，用读写 byte 数组的 baload、bastore 指令访问，Oracle 的 JVM 实现中每个元素占 8 位。

例如：
```java
int age = 18;
double price = 99.9;
boolean isStudent = true;
```
这些变量存储的是基础类型的值。
疑问？
Java是面向对象的语言，为什么还需要这些基础数据类型，而不是也设计为对象的形式。
因为基础数据类型比较轻量，直接存储数值，使用起来效率更高。
### 基础类型的局限
基础数据类型不是对象，不能直接当作对象使用。
例如，Java中的集合：
```Java
List<Integer> list = new ArrayList<>();
```
这里只能用Integer，而不是Int：因为Java泛型不支持直接使用基础数据类型。
这就引出了-包装类型

## 什么是包装类型
包装类型（Wrapper Class）是给基础数据类型套上一层对象的包装。
Java 为 8 种基本数据类型分别提供了对应的包装类。
- byte -> Byte
- short -> Short
- int -> Integer
- long -> Long
- float -> Float
- double -> Double
- char -> Char
- boolean -> Boolean

举例：
```Java
int a = 5;
Integer b = 5;
```
二者有什么区别？
- int a：a 是一个基本类型变量，存储整数值。
- Integer b：b 是一个引用类型变量（变量本身不直接存实际数据，而是存指向堆内存中对象的“地址/引用”），引用一个 Integer 对象。

可大致理解为：
```
int：

a
│
└── 10


Integer：

b
│
└── Integer 对象
       │
       └── 10
```
### 为什么要有包装类型？
一：可用于集合与泛型
例如：
```Java
List<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);
```
集合中存储的是 Integer 对象，而不是 int 基本类型。

二：可以使用对象提供的方法
例如：
```Java
String str = "123";

Integer num = Integer.parseInt(str);

System.out.println(num); // 123
```
使用Integer.parseInt() 把字符串转换成 int

三：可以表示null
基础数据类型不能表示 null：
```Java
int a = null; // 编译报错
```
但包装类型可以：
```Java
int a = null; // 正确
```

## 什么是自动装箱（Autoboxing）
自动装箱，就是 Java 自动将基本数据类型转换为对应的包装类型。
例如：
```Java
int a = 10;
Integer b = a;
```
"Integer b = a;"这里左边为Integer，右边为int，为什么能够直接赋值？
因为Java编译器自动进行了类型转换。

这就是自动装箱。
实际上，它相当于：
```Java
int a = 10;
// 自动装箱
Integer b = Integer.valueOf(a);
```
再看几个例子：
```Java
Integer a = 10;
Double b = 3.14;
Boolean c = true;
Character d = 'A';
```
这些都发生了自动装箱。
自动装箱不意味着每次都会创建一个全新的对象。例如，Integer 对于部分常用整数值存在缓存机制。

## 什么是自动拆箱（Unboxing）？
自动拆箱正好与自动装箱相反。

自动拆箱，就是 Java 自动将包装类型转换为对应的基本数据类型。
例如：
```Java
Integer a = 10;
int b = a;
```
这里右边是 Integer，左边是 int。Java 自动帮我们把 Integer 对象转换成 int。
这就叫自动拆箱。
实际上相当于：
```Java
Integer a = 10;
// 自动拆箱
int b = a.intValue();
```

```Java
Integer a = 10;
Integer b = 20;
int c = a + b;

System.out.println(c); // 30
```
这里发生了什么：
1. a 是 Integer。
2. b 是 Integer。
3. 执行 a + b 时，Java 自动将它们拆箱成 int。
4. 执行整数加法。
5. 得到结果 30。


## 自动装箱和拆箱在实际开发中的应用
1. 集合操作
```Java
List<Integer> list = new ArrayList<>();

// 自动装箱
list.add(10);
list.add(20);
list.add(30);

// 自动拆箱
int a = list.get(0);

System.out.println(a); // 10
```

2. 数学运算
```Java
Integer a = 100;
Integer b = 200;

Integer c = a + b;

System.out.println(c); // 300
```

3. 包装类型之间的比较
这里有一个容易踩坑的地方。
```Java
Integer a = 100;
Integer b = 100;

System.out.println(a == b);
```
输出：true

```Java
Integer a = 200;
Integer b = 200;

System.out.println(a == b);
```
输出：false

为什么？

因为 Integer 内部存在一个整数缓存机制。
默认情况下，Integer.valueOf() 会缓存 -128 ~ 127 之间的整数。
所以：
```Java
Integer a = 100;
Integer b = 100;
```
两个变量可能引用同一个缓存对象。

而 200 超出了默认缓存范围，通常会创建不同的对象。

对于包装类型，== 比较的是对象引用是否相同，而不是数值是否相同。因此，比较两个 Integer 的数值是否相等，推荐使用：
```Java
Integer a = 200;
Integer b = 200;
System.out.println(a.equals(b)); // true
```
