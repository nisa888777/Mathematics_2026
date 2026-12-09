# Exercise 10. Paraboloids

## Question
Compare

$$z = x^2 + y^2$$

and

$$z = x^2 - y^2.$$

For each surface, describe the cross-sections $x = 0$, $y = 0$, and $z = c$, then make a qualitative sketch.

## Solution

### 1. Surface 1: $z = x^2 + y^2$ (Circular / Elliptic Paraboloid)
This surface is a **paraboloid of revolution** (a special case of an elliptic paraboloid) with vertex at the origin $(0, 0, 0)$ and axis of symmetry along the positive $z$-axis ($z \ge 0$).

* **Cross-section $x = 0$ ($yz$-plane):**

$$z = 0^2 + y^2 = y^2$$

  A parabola in the $yz$-plane opening **upward** with vertex at $(0, 0, 0)$.

* **Cross-section $y = 0$ ($xz$-plane):**

$$z = x^2 + 0^2 = x^2$$

  A parabola in the $xz$-plane opening **upward** with vertex at $(0, 0, 0)$.

* **Cross-section $z = c$ (horizontal planes):**

$$x^2 + y^2 = c$$

  * For $c > 0$: A **circle** centered at $(0, 0, c)$ with radius $r = \sqrt{c}$, which grows wider as $c$ increases.
  * For $c = 0$: A **single point** (the vertex) at $(0, 0, 0)$.
  * For $c < 0$: **Empty** (no real points), since $x^2 + y^2 \ge 0$ for all $(x, y) \in \mathbb{R}^2$.

---

### 2. Surface 2: $z = x^2 - y^2$ (Hyperbolic Paraboloid / Saddle Surface)
This surface is a **hyperbolic paraboloid** (saddle surface) passing through the origin $(0, 0, 0)$, bending upward along the $x$-direction and downward along the $y$-direction, with no global minimum or maximum.

* **Cross-section $x = 0$ ($yz$-plane):**

$$z = 0^2 - y^2 = -y^2$$

  A parabola in the $yz$-plane opening **downward** with vertex at $(0, 0, 0)$.

* **Cross-section $y = 0$ ($xz$-plane):**

$$z = x^2 - 0^2 = x^2$$

  A parabola in the $xz$-plane opening **upward** with vertex at $(0, 0, 0)$.

* **Cross-section $z = c$ (horizontal planes):**

$$x^2 - y^2 = c$$

  * For $c > 0$: A **hyperbola** opening along the **$x$-axis** (transverse axis along $x$, vertices at $(\pm\sqrt{c}, 0, c)$, asymptotes $y = \pm x$ in the plane $z = c$).
  * For $c < 0$: A **hyperbola** opening along the **$y$-axis** (since $y^2 - x^2 = \vert{}c\vert{}$, transverse axis along $y$, vertices at $(0, \pm\sqrt{\vert{}c\vert{}}, c)$, asymptotes $y = \pm x$ in the plane $z = c$).
  * For $c = 0$: A **degenerate hyperbola** consisting of two intersecting straight lines in the $xy$-plane:

$$x^2 - y^2 = 0 \iff (x - y)(x + y) = 0 \implies y = x \quad \text{and} \quad y = -x$$

---

### 3. Side-by-Side Comparison of Cross-Sections

| Cross-Section | $z = x^2 + y^2$ (Elliptic / Circular) | $z = x^2 - y^2$ (Hyperbolic / Saddle) |
| :--- | :--- | :--- |
| **$x = 0$** | Upward parabola $z = y^2$ | Downward parabola $z = -y^2$ |
| **$y = 0$** | Upward parabola $z = x^2$ | Upward parabola $z = x^2$ |
| **$z = c > 0$** | Circle $x^2 + y^2 = c$ of radius $\sqrt{c}$ | Hyperbola $x^2 - y^2 = c$ opening in $x$ |
| **$z = 0$** | Single point $(0, 0, 0)$ | Two crossing lines $y = \pm x$ ($z = 0$) |
| **$z = c < 0$** | Empty set (no real points) | Hyperbola $y^2 - x^2 = -c$ opening in $y$ |

---

### 4. Qualitative Sketches

#### A. Circular / Elliptic Paraboloid: $z = x^2 + y^2$

```text
               z
               ^
               |   .           .
               |    \         /
               |     `-.___.-'   <- circle at z = c > 0 (r = sqrt(c))
               |      /     \
               |     /       \
               |    /         \
               +---/-----------+---> y
                  / (0,0,0)     \
                 /               \
                v
               x
```

#### B. Hyperbolic Paraboloid (Saddle): $z = x^2 - y^2$

```text
               z
               ^        . (upward along x)
               |       /|
               |      / |
        (down  |     /  |   (down
         along |    /   |    along
          -y)  +---/----+---> y
                \ /    /
                 X    /  (upward along +x)
                / \  /
               v   \/
               x   (crossing lines y = +-x at z = 0)
```

---

## Conclusion

* **$z = x^2 + y^2$:** Both principal vertical sections ($x = 0$ and $y = 0$) open **upward** ($z = y^2$ and $z = x^2$), and horizontal slices $z = c$ are **circles** of radius $\sqrt{c}$ for $c > 0$, a single point at $c = 0$, and empty for $c < 0$.
* **$z = x^2 - y^2$:** The section $x = 0$ opens **downward** ($z = -y^2$) while $y = 0$ opens **upward** ($z = x^2$), producing a saddle shape whose horizontal slices $z = c$ are **hyperbolas** opening along $x$ for $c > 0$, two intersecting lines $y = \pm x$ at $c = 0$, and **hyperbolas** opening along $y$ for $c < 0$.
