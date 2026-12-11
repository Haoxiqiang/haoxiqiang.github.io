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

Bézier curves are widely used in computer graphics to model smooth curves. They were independently developed by French engineers Pierre Bézier (Renault) and Paul de Casteljau (Citroën) in the 1960s.

![Cubic Bézier curve and its control points](/images/Bézier_3_big.svg.png)

![Animation of a cubic Bézier curve being traced](/images/Bézier_3_big.gif)

<!--more-->

## Mathematical Definition

A Bézier curve is defined by a vector function `B(t)` determined by control points `P0, P1, ..., Pn`, with parameter `t` in `[0, 1]`. The general formula of degree n is:

<p><strong><var>B</var></strong>(<var>t</var>) = ∑<sub><var>i</var> = 0</sub><sup><var>n</var></sup> <var>C</var>(<var>n</var>, <var>i</var>) <var>t</var><sup><var>i</var></sup>(1 − <var>t</var>)<sup><var>n</var> − <var>i</var></sup> <strong><var>P</var></strong><sub><var>i</var></sub>, <var>t</var> ∈ [0, 1]</p>

Here, <var>C</var>(<var>n</var>, <var>i</var>) is the binomial coefficient.

## Common Degrees

### Linear (1st degree) Bézier Curve

Two control points `P0` and `P1` — simply a straight line between them:

<p><strong><var>B</var></strong>(<var>t</var>) = <strong><var>P</var></strong><sub>0</sub> + (<strong><var>P</var></strong><sub>1</sub> − <strong><var>P</var></strong><sub>0</sub>)<var>t</var> = (1 − <var>t</var>) <strong><var>P</var></strong><sub>0</sub> + <var>t</var><strong><var>P</var></strong><sub>1</sub>, <var>t</var> ∈ [0, 1]</p>

```java
private float getLinearBezier(float t, float p0, float p1) {
    return (1 - t) * p0 + t * p1;
}
```

### Quadratic (2nd degree) Bézier Curve

Three control points `P0, P1, P2`:

<p><strong><var>B</var></strong>(<var>t</var>) = (1 − <var>t</var>)<sup>2</sup> <strong><var>P</var></strong><sub>0</sub> + 2<var>t</var>(1 − <var>t</var>) <strong><var>P</var></strong><sub>1</sub> + <var>t</var><sup>2</sup> <strong><var>P</var></strong><sub>2</sub>, <var>t</var> ∈ [0, 1]</p>

### Cubic (3rd degree) Bézier Curve

Cubic Bézier curves use four control points (`P0`, `P1`, `P2`, and `P3`). This degree is the most common in practice.

<p><strong><var>B</var></strong>(<var>t</var>) = (1 − <var>t</var>)<sup>3</sup> <strong><var>P</var></strong><sub>0</sub> + 3<var>t</var>(1 − <var>t</var>)<sup>2</sup> <strong><var>P</var></strong><sub>1</sub> + 3<var>t</var><sup>2</sup>(1 − <var>t</var>) <strong><var>P</var></strong><sub>2</sub> + <var>t</var><sup>3</sup> <strong><var>P</var></strong><sub>3</sub>, <var>t</var> ∈ [0, 1]</p>

## Key Properties

- **Endpoint interpolation**: The curve always passes through the first and last control points: `B(0) = P0`, `B(1) = Pn`
- **Tangent property**: The curve is tangent to `P0->P1` at the start and `Pn-1->Pn` at the end
- **Convex hull property**: The entire curve lies within the convex hull of its control points
- **Affine invariance**: Applying affine transformations (translation, rotation, scaling) to control points is equivalent to transforming the curve itself
- **Subdivision**: A Bézier curve can be split into two curves of the same degree (via de Casteljau's algorithm)

## Usage in Android

In Android, Bézier curves are commonly used for:

- **Custom interpolators**: Define animation curves via Bézier control points
- **Path animations**: Use `Path.quadTo()` (quadratic) and `Path.cubicTo()` (cubic) for curved paths
- **Gesture tracking**: Draw touch trajectories in custom Views
- **Vector graphics**: Define curved shapes in VectorDrawable resources

```java
// Cubic Bézier curve in Android Path
Path path = new Path();
path.moveTo(startX, startY);
path.cubicTo(control1X, control1Y, control2X, control2Y, endX, endY);

// Quadratic Bézier curve
path.quadTo(controlX, controlY, endX, endY);
```

## References

- [Bézier Curve — Wolfram MathWorld](https://mathworld.wolfram.com/BezierCurve.html)
- [Bézier curve — Wikipedia](https://en.wikipedia.org/wiki/B%C3%A9zier_curve)
- [Path API Reference — Android Developers](https://developer.android.com/reference/android/graphics/Path)
- [VectorDrawable — Android Developers](https://developer.android.com/reference/android/graphics/drawable/VectorDrawable)
- [de Casteljau's algorithm — Wikipedia](https://en.wikipedia.org/wiki/De_Casteljau%27s_algorithm)
