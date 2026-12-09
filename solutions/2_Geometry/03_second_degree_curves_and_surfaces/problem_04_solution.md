# Exercise 4. Parabola

## Question
For

$$y^2 = 12x,$$

identify the vertex, axis of symmetry, and opening direction. Find points on the parabola for $x = 3$ and use them to make a sketch.

## Solution

### 1. Vertex, Axis of Symmetry, and Opening Direction
Compare the given equation with the standard canonical equation of a horizontal parabola:

$$y^2 = 4px$$

Matching coefficients gives $4p = 12 \implies p = 3$.

* **Vertex:** Setting $x = 0$ gives $y^2 = 0 \implies y = 0$, so the vertex is at the origin:

$$V = (0, 0)$$

* **Axis of symmetry:** Because $y$ appears only squared ($y^2 = (-y)^2$), replacing $y$ with $-y$ leaves the equation unchanged. Therefore, the parabola is symmetric about the **$x$-axis**, whose equation is:

$$y = 0$$

* **Opening direction:** Since $y^2 \ge 0$ for all real $y$, we must have $12x \ge 0 \implies x \ge 0$ (equivalently, $p = 3 > 0$). Thus, the parabola opens **to the right** (in the positive $x$-direction).

> **Focus and directrix (extra geometric check):** The focus is at $F = (p, 0) = (3, 0)$ and the directrix is the vertical line $x = -p = -3$.

---

### 2. Points on the Parabola for $x = 3$
Substitute $x = 3$ into $y^2 = 12x$:

$$y^2 = 12(3) = 36 \implies y = \pm\sqrt{36} = \pm 6$$

This yields two symmetric points on the parabola, which are also the endpoints of the latus rectum passing through the focus $F = (3, 0)$:

* **Upper point:** $P_1 = (3, 6)$
* **Lower point:** $P_2 = (3, -6)$

**Verification in $y^2 = 12x$:**
* For $(3, 6)$: $6^2 = 36 = 12(3)$ $\checkmark$
* For $(3, -6)$: $(-6)^2 = 36 = 12(3)$ $\checkmark$

---

### 3. Sketch
Plot the vertex $V = (0, 0)$ and guide the curve smoothly through $P_1 = (3, 6)$ and $P_2 = (3, -6)$, symmetric about the $x$-axis:

```text
          y
          ^
          |         . (3, 6)
          |       .
          |     .
          |   .
          |  .
  --------+--+------+--------> x
        (0,0)|    (3,0)
          |  .
          |   .
          |     .
          |       .
          |         . (3, -6)
```

---

## Conclusion

* **Vertex:** $(0, 0)$
* **Axis of symmetry:** The $x$-axis ($y = 0$)
* **Opening direction:** To the right ($x \ge 0$, since $p = 3 > 0$)
* **Points at $x = 3$:** $(3, 6)$ and $(3, -6)$
