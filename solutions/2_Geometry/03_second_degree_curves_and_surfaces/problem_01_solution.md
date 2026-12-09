# Exercise 1. Recognizing Curves from Canonical Form

## Question
Recognize the curves

$$x^2 + y^2 = 9,$$

$$\frac{x^2}{16} + \frac{y^2}{9} = 1,$$

$$y^2 = 8x,$$

$$\frac{x^2}{9} - \frac{y^2}{4} = 1.$$

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

## Solution

### 1. Circle: $x^2 + y^2 = 9$
* **How to recognize the type of curve:** Both $x$ and $y$ are squared ($x^2$ and $y^2$) with the **same sign** (both $+$) and **equal coefficients** ($1$ after dividing by $9$ gives $\frac{x^2}{3^2} + \frac{y^2}{3^2} = 1$), with a positive right-hand side.
* **Key features:**
  * **Center:** $(0, 0)$
  * **Radius:** $r = 3$
  * **Intercepts:** $(\pm 3, 0)$ on the $x$-axis and $(0, \pm 3)$ on the $y$-axis
  * **Symmetry:** Symmetric about the $x$-axis, $y$-axis, and origin
* **Sketch:**

```text
          y
          ^
          |   (0, 3)
          |  .-~~~-.
          | /       \
(-3, 0) --+---------+--> x
          | \       /
          |  `-___-'
          |  (0, -3)
```

### 2. Ellipse: $\frac{x^2}{16} + \frac{y^2}{9} = 1$
* **How to recognize the type of curve:** Both $x^2$ and $y^2$ appear with the **same sign** ($+$), the right-hand side is $1$, and the denominators $16$ and $9$ are **positive and unequal**.
* **Key features:**
  * **Center:** $(0, 0)$
  * **Semi-axes:** $a = 4$ along the $x$-axis (major semi-axis) and $b = 3$ along the $y$-axis (minor semi-axis)
  * **Vertices & intercepts:** Major vertices at $(\pm 4, 0)$, minor vertices at $(0, \pm 3)$
  * **Foci:** $c = \sqrt{16 - 9} = \sqrt{7}$, located at $(\pm\sqrt{7}, 0)$
  * **Symmetry:** Symmetric about both axes and the origin
* **Sketch:**

```text
            y
            ^
            |   (0, 3)
            |  .-~~~-.
            | /       \
(-4, 0) ----+---------+----> x
            | \       /
            |  `-___-'
            |  (0, -3)
```

### 3. Parabola: $y^2 = 8x$
* **How to recognize the type of curve:** Only **one variable** ($y$) is squared ($y^2$), while the other variable ($x$) is **linear** (first power). Comparing with $y^2 = 4px$ gives $4p = 8 \implies p = 2$.
* **Key features:**
  * **Vertex:** $(0, 0)$
  * **Axis of symmetry & opening:** Symmetric about the $x$-axis ($y = 0$), opening to the **right** ($x \ge 0$) since $p = 2 > 0$
  * **Focus:** $(2, 0)$
  * **Directrix:** $x = -2$
  * **Sample points:** $(2, 4)$ and $(2, -4)$
* **Sketch:**

```text
     y
     ^        / (2, 4)
     |       /
  x  |      |
 =-2 +------+----> x
     |      |
     |       \
     |        \ (2, -4)
```

### 4. Hyperbola: $\frac{x^2}{9} - \frac{y^2}{4} = 1$
* **How to recognize the type of curve:** Both $x^2$ and $y^2$ are squared with **opposite signs** ($+$ on $\frac{x^2}{9}$ and $-$ on $\frac{y^2}{4}$) and a positive right-hand side ($1$).
* **Key features:**
  * **Center:** $(0, 0)$
  * **Parameters:** $a = 3$ (transverse axis along $x$) and $b = 2$ (conjugate axis along $y$)
  * **Vertices:** $(\pm 3, 0)$ (no $y$-intercepts)
  * **Foci:** $c = \sqrt{9 + 4} = \sqrt{13}$, located at $(\pm\sqrt{13}, 0)$
  * **Asymptotes:** $y = \pm\frac{2}{3}x$
* **Sketch:**

```text
       \           /
        \         /
   (-3,0)\  (0,0)/ (3,0)
  --------+-----+--------> x
         /       \
        /         \
       /           \
```

## Summary Comparison

| Equation | Curve Type | Defining Equation Clues | Key Geometric Features |
| :--- | :--- | :--- | :--- |
| $x^2 + y^2 = 9$ | Circle | Equal coefficients ($1$) and same sign on $x^2, y^2$; positive RHS | Center $(0, 0)$, radius $r = 3$ |
| $\frac{x^2}{16} + \frac{y^2}{9} = 1$ | Ellipse | Same sign on $x^2, y^2$, unequal positive denominators, RHS $= 1$ | Center $(0, 0)$, semi-axes $a = 4, b = 3$, foci $(\pm\sqrt{7}, 0)$ |
| $y^2 = 8x$ | Parabola | One squared term ($y^2$) and one linear term ($x$) | Vertex $(0, 0)$, opens right ($p = 2$), focus $(2, 0)$, directrix $x = -2$ |
| $\frac{x^2}{9} - \frac{y^2}{4} = 1$ | Hyperbola | Opposite signs on $x^2$ and $y^2$, RHS $= 1$ | Center $(0, 0)$, vertices $(\pm 3, 0)$, foci $(\pm\sqrt{13}, 0)$, asymptotes $y = \pm\frac{2}{3}x$ |
