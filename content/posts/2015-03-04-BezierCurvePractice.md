---
title: "Bézier Curve Practice"
date: 2015-03-04 14:11:48
slug: "BezierCurvePractice"
author: "haoxiqiang"
tags: ["android", "graphics"]
categories: ["Android"]
ShowToc: true
TocOpen: false
---

贝塞尔曲线（Bézier curve）被广泛应用于计算机图形学中，用于为平滑曲线建立模型。它以法国工程师 Pierre Bézier（雷诺汽车公司）和 Paul de Casteljau（雪铁龙汽车公司）命名，两人在 1960 年代独立开发了这一曲线表示方法。

![三阶贝塞尔曲线及其控制点](/images/Bézier_3_big.svg.png)

![三阶贝塞尔曲线生成动画](/images/Bézier_3_big.gif)

<!--more-->

## 数学定义

给定控制点 `P0`、`P1`、…、`Pn`，贝塞尔曲线由向量函数 `B(t)` 描述，参数 `t` 的取值范围为 `[0, 1]`。通用的 n 阶贝塞尔曲线公式为：

<p><strong><var>B</var></strong>(<var>t</var>) = ∑<sub><var>i</var> = 0</sub><sup><var>n</var></sup> <var>C</var>(<var>n</var>, <var>i</var>) <var>t</var><sup><var>i</var></sup>(1 − <var>t</var>)<sup><var>n</var> − <var>i</var></sup> <strong><var>P</var></strong><sub><var>i</var></sub>, <var>t</var> ∈ [0, 1]</p>

其中，<var>C</var>(<var>n</var>, <var>i</var>) 表示二项式系数。

## 常用阶数

### 一阶(线性)贝塞尔曲线

两个控制点 `P0` 和 `P1` 确定了一条线段：

<p><strong><var>B</var></strong>(<var>t</var>) = <strong><var>P</var></strong><sub>0</sub> + (<strong><var>P</var></strong><sub>1</sub> − <strong><var>P</var></strong><sub>0</sub>)<var>t</var> = (1 − <var>t</var>) <strong><var>P</var></strong><sub>0</sub> + <var>t</var><strong><var>P</var></strong><sub>1</sub>, <var>t</var> ∈ [0, 1]</p>

```java
private float getLinearBezier(float t, float p0, float p1) {
    return (1 - t) * p0 + t * p1;
}
```

### 二阶(二次)贝塞尔曲线

三个控制点 `P0`、`P1`、`P2`：

<p><strong><var>B</var></strong>(<var>t</var>) = (1 − <var>t</var>)<sup>2</sup> <strong><var>P</var></strong><sub>0</sub> + 2<var>t</var>(1 − <var>t</var>) <strong><var>P</var></strong><sub>1</sub> + <var>t</var><sup>2</sup> <strong><var>P</var></strong><sub>2</sub>, <var>t</var> ∈ [0, 1]</p>

### 三阶(三次)贝塞尔曲线

四个控制点 `P0`、`P1`、`P2`、`P3`，也是实际应用中最常见的：

<p><strong><var>B</var></strong>(<var>t</var>) = (1 − <var>t</var>)<sup>3</sup> <strong><var>P</var></strong><sub>0</sub> + 3<var>t</var>(1 − <var>t</var>)<sup>2</sup> <strong><var>P</var></strong><sub>1</sub> + 3<var>t</var><sup>2</sup>(1 − <var>t</var>) <strong><var>P</var></strong><sub>2</sub> + <var>t</var><sup>3</sup> <strong><var>P</var></strong><sub>3</sub>, <var>t</var> ∈ [0, 1]</p>

## 关键性质

- **端点插值**：曲线始终经过第一个和最后一个控制点，`B(0) = P0`，`B(1) = Pn`
- **切线性质**：曲线在起点处与 `P0->P1` 相切，在终点处与 `Pn-1->Pn` 相切
- **凸包性质**：整个曲线位于其控制点的凸包（convex hull）之内
- **仿射不变性**：对控制点做仿射变换（平移、旋转、缩放）后再生成曲线，等价于对曲线本身做相同变换
- **细分性**：一条贝塞尔曲线可以被分割为两条同阶的贝塞尔曲线（de Casteljau 算法）

## 在 Android 中的应用

在 Android 中，贝塞尔曲线常用于：

- **自定义插值器**：通过贝塞尔曲线定义动画的变化速率
- **路径动画**：使用 `Path` 类的 `quadTo()`（二次）和 `cubicTo()`（三次）方法创建曲线路径
- **手势轨迹**：通过 `GestureOverlayView` 或自定义 View 绘制触摸轨迹
- **矢量图形**：在 VectorDrawable 中定义曲线形状

```java
// Android Path 中使用三次贝塞尔曲线
Path path = new Path();
path.moveTo(startX, startY);
path.cubicTo(control1X, control1Y, control2X, control2Y, endX, endY);

// 使用二次贝塞尔曲线
path.quadTo(controlX, controlY, endX, endY);
```

## 参考

- [Bézier Curve — Wolfram MathWorld](https://mathworld.wolfram.com/BezierCurve.html)
- [Bézier curve — Wikipedia](https://en.wikipedia.org/wiki/B%C3%A9zier_curve)
- [Path API Reference — Android Developers](https://developer.android.com/reference/android/graphics/Path)
- [VectorDrawable — Android Developers](https://developer.android.com/reference/android/graphics/drawable/VectorDrawable)
- [de Casteljau's algorithm — Wikipedia](https://en.wikipedia.org/wiki/De_Casteljau%27s_algorithm)
