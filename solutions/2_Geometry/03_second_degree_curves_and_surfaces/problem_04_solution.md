# Exercise 4. Parabola

## Question
For

$$y^2 = 12x,$$

identify the vertex, axis of symmetry, and opening direction. Find points on the parabola for $x = 3$ and use them to make a sketch.

## Solution

### 1. Vertex, Axis of Symmetry, and Opening Direction
Compare the given equation with the canonical form of a horizontal parabola with vertex at the origin:

$$y^2 = 4px$$

Matching coefficients gives $4p = 12 \implies p = 3 > 0$.

* **Vertex:** $(0, 0)$ (since setting $x = 0$ gives $y^2 = 0 \implies y = 0$, this is the unique point where the parabola meets the $x$-axis and $y$-axis).
* **Axis of symmetry:** The horizontal **$x$-axis** ($y = 0$), because replacing $y$ with $-y$ leaves $(-y)^2 = y^2 = 12x$ unchanged.
* **Opening direction:** Opens to the **right** (along the positive $x$-axis, $x \ge 0$), since $y^2 \ge 0$ requires $12x \ge 0 \implies x \ge 0$ (and $p = 3 > 0$).

---

### 2. Points on the Parabola for $x = 3$
Substitute $x = 3$ into $y^2 = 12x$:

$$y^2 = 12(3) = 36 \implies y = \pm\sqrt{36} = \pm 6$$

Thus, the two symmetric points on the parabola at $x = 3$ are:

$$(3, 6) \quad \text{and} \quad (3, -6)$$

> **Additional check:** At $x = 0$ we recover the vertex $(0, 0)$, and at $x = \frac{3}{4}$ we get $(0.75, \pm 3)$.

---

### 3. Qualitative Sketch

```text
                       y
                       ^
                       |               .-' * (3, 6)
                       |            .-'
                       |         .-'
                       |      .-'
                       |    .'
                       |  .'
   --------------------+--*--------------------------> x
                       | (0,0)
                       |  '.
                       |    '.
                       |      '-.
                       |         '-.
                       |            '-.
                       |               '-. * (3, -6)
```

---

## Summary Table

| Feature | Value / Description |
| :--- | :--- |
| **Canonical form** | $y^2 = 4px$ with $p = 3$ |
| **Vertex** | $(0, 0)$ |
| **Axis of symmetry** | $x$-axis ($y = 0$) |
| **Opening direction** | Right ($x \ge 0$) |
| **Points at $x = 3$** | $(3, 6)$ and $(3, -6)$ |
