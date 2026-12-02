---
title: "向量点乘叉乘与点线位置判断"
description: "整理向量的内积（点乘）、外积（叉乘）几何意义，以及利用叉积与直线方程判断点与直线位置关系的方法。"
date: "2023-12-25T18:34:12+08:00"
topic: "算法基础"
tags: ["计算几何","向量","数学"]
---

## 向量点乘与叉乘

### 1. 向量内积 点乘

![配图](/images/posts/algo-vector-and-geometry/image-01.png)

![配图](/images/posts/algo-vector-and-geometry/image-02.png)

![配图](/images/posts/algo-vector-and-geometry/image-03.webp)

### 2. 向量外积 叉乘

叉乘的结果是向量，而不是标量

![配图](/images/posts/algo-vector-and-geometry/image-04.png)

#### 2.1 叉乘的应用--判断一点是在一直线的左侧还是右侧

叉乘是有方向的，$a \times  b \ne b \times a$  

我们可以设 x1， x2 构成的直线 为 a 向量

假设方向从 x1 到 x2，x1 和 x3 构成 b向量，可以看到如果 x3 是在 左侧，叉乘出的 c 向量向上，如果是在 右侧，叉乘出的 c 向量则向下

![配图](/images/posts/algo-vector-and-geometry/image-05.png)

**重点：**

叉乘的 sinθ 一定是 第一个 向量 到 第二个向量的角度，也就是说，如果 c 向量朝上，那么 这个 sinθ 的值是在 sin1- 180 °之间，换句话说也就是是个正数。

基于这点我们可以判断，如果a 向量 与 b 向量叉乘的结果为正，那么 x3 在 x1 和 x2 构成的这一条直线的左侧，如果为负，则在右侧。

![配图](/images/posts/algo-vector-and-geometry/image-06.png)

## 点与直线位置关系公式总结

设直线由有向线段 $P_1(x_1, y_1) \to P_2(x_2, y_2)$ 确定，待判断点为 $P_3(x_3, y_3)$，令 $\vec{a} = \overrightarrow{P_1P_2} = (x_2 - x_1,\ y_2 - y_1)$，$\vec{b} = \overrightarrow{P_1P_3} = (x_3 - x_1,\ y_3 - y_1)$，其二维叉积为：

$$
\vec{a} \times \vec{b} = (x_2 - x_1)(y_3 - y_1) - (y_2 - y_1)(x_3 - x_1)
$$

- $\vec{a} \times \vec{b} > 0$：点 $P_3$ 在有向直线 $P_1 \to P_2$ 的**左侧**
- $\vec{a} \times \vec{b} = 0$：点 $P_3$ 在直线 $P_1P_2$ **上**（三点共线）
- $\vec{a} \times \vec{b} < 0$：点 $P_3$ 在有向直线 $P_1 \to P_2$ 的**右侧**

若直线以一般式 $Ax + By + C = 0$ 给出，将点 $(x_0, y_0)$ 代入 $f(x_0, y_0) = Ax_0 + By_0 + C$：

- $f(x_0, y_0) = 0$ 表示点在直线上；
- 两点代入同号表示在直线同侧，异号表示在直线异侧；
- 点到直线的距离为 $d = \dfrac{|Ax_0 + By_0 + C|}{\sqrt{A^2 + B^2}}$。
