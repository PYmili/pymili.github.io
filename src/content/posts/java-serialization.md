---
title: "Java 序列化与反序列化"
published: 2026-12-09
description: "整理 Java 序列化与反序列化的概念、Serializable、serialVersionUID、transient 以及反序列化安全问题。"
tags: [Java, 面试, 序列化]
category: "面试笔记"
author: "PYmili"
slug: java-serialization
series: "Java 面试笔记"
seriesOrder: 2
---

## 回答

- **序列化**：将 Java 对象转换为二进制字节流。
- **反序列化**：将字节流还原成 Java 对象。

这样对象就可以用于网络传输或硬盘保存，因为网络和硬盘只认识 0 和 1。

## 追问

### 1. 序列化和反序列化是怎么做的？

序列化时需要实现 `Serializable` 接口。要使用 JDK 默认序列化机制，必须实现此接口。

### 2. 怎么防止某个字段被序列化？

在序列化对象时，可以使用 `transient` 关键字跳过该字段。但反序列化之后，该字段的数据会是默认值（int 类型是 0，对象是 null）。

### 3. 怎么保证序列化对象时稳定？

给需要序列化的对象添加 `serialVersionUID` 字段及对应值。这样即使增删了字段，也能保证序列化和反序列化正常执行。

### 4. 为什么静态变量不会被序列化？

因为静态变量属于类，不属于对象。序列化的操作目标是对象以及对象内部的字段；被 `static` 修饰的字段在内存上属于方法区，不会和对象一起存放在堆内存中。

### 5. 如果未指定 serialVersionUID 会发生什么？

默认情况下会自动生成一个 `serialVersionUID`，根据类名、字段、方法等生成一个 hash 值，通过这个值判断序列化和反序列化的对象是否一致。这就是不指定 `serialVersionUID` 时，增删字段会产生 `InvalidClassException` 异常的原因。

### 6. 哪些场景会用到 Java 序列化机制？

当对象需要进行网络传输或硬盘存储时会用到，例如 Redis 的缓存对象就需要序列化。

### 7. Serializable 接口为什么不需要定义任何方法？

这个接口只是一个标识，用于告诉 JDK 序列化机制该对象需要序列化。真正进行序列化操作的是 `ObjectOutputStream` 和 `ObjectInputStream`。

### 8. 反序列化创建对象和普通 new 创建对象有什么不同？

反序列化是将字节流重新拼接成一个新对象，直接通过字节流中的数据填充新对象；而 `new` 关键字通过构造器创建对象，构造器内部会执行自己的操作。反序列化不会走构造器方法，`new` 会。

### 9. 如何保证序列化后的数据安全？

1. 使用 `transient` 关键字保护敏感字段，例如密码。
2. 尽量使用更安全的序列化机制，如 `Protobuf` 代替 JDK 默认序列化。
3. 不要反序列化不可信的数据，并做好白名单防护。
4. 对需要序列化的数据进行加密。
5. 自定义 `writeObject` 和 `readObject` 方法控制序列化过程。

### 10. 怎么自定义序列化？和 Serializable 的区别是什么？

一般使用 `Externalizable` 进行自定义序列化，通过 `writeExternal` 和 `readExternal` 操作。此时 `Serializable` 的机制不会生效，`transient`、`serialVersionUID` 都需要自己设计，但静态变量仍然不会进入序列化。最大区别是 `Externalizable` 会调用无参构造函数。

### 11. 反序列化漏洞

反序列化会把任意字节还原成对象，在还原过程中，JVM 会自动执行对象中写好的方法。攻击者只需要构造一个非法对象，就能运行恶意代码。

为什么反序列化是 Java 漏洞的重灾区：

1. 反序列化有自动执行的钩子，如 `readObject`。
2. 攻击者可以在字节流里指定一个类，让钩子自动加载。
3. 攻击者可以通过项目中的方法、库形成利用链，隐藏恶意代码。

## 说明

本文问题根据「面试鸭」[Java 基础面试题目-415](https://www.mianshiya.com/bank/1787463103423897602/question/1780933294448209922?tab=bestAnswer) 整理，答案由自己编写。
