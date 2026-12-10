# Exercise 10. Paraboloids

## Question
Compare

$$z = x^2 + y^2$$

and

$$z = x^2 - y^2.$$

For each surface, describe the cross-sections $x = 0$, $y = 0$, and $z = c$, then make a qualitative sketch.

## Solution

### 1. Surface 1: $z = x^2 + y^2$ (Circular / Elliptic Paraboloid — Bowl)

Because $x^2 \ge 0$ and $y^2 \ge 0$, we have $z \ge 0$ everywhere, with equality $z = 0$ if and only if $(x, y) = (0, 0)$. Thus, the entire surface lies in the upper half-space $z \ge 0$ and has a single lowest point (vertex) at $(0, 0, 0)$.

* **Cross-section $x = 0$ ($yz$-plane):**

$$z = y^2$$

  An **upward-opening parabola** in the $yz$-plane with vertex at $(0, 0, 0)$ (lies entirely in $z \ge 0$).

* **Cross-section $y = 0$ ($xz$-plane):**

$$z = x^2$$

  An **upward-opening parabola** in the $xz$-plane with vertex at $(0, 0, 0)$ (lies entirely in $z \ge 0$).

* **Cross-section $z = c$ (horizontal planes):**

$$x^2 + y^2 = c$$

  * For $c > 0$: A **circle** centered at $(0, 0, c)$ with radius $r(c) = \sqrt{c}$, which grows wider as $z = c$ increases.
  * For $c = 0$: A **single lowest point** (the vertex) at $(0, 0, 0)$.
  * For $c < 0$: **Empty set $\varnothing$** (the surface has no points below $z = 0$).

---

### 2. Surface 2: $z = x^2 - y^2$ (Hyperbolic Paraboloid — Saddle Surface)

Here $x^2$ and $y^2$ have opposite signs, so the surface bends upward in the $x$-direction and downward in the $y$-direction around the saddle point $(0, 0, 0)$.

* **Cross-section $x = 0$ ($yz$-plane):**

$$z = -y^2$$

  A **downward-opening parabola** in the $yz$-plane with vertex at $(0, 0, 0)$ (curves downward along the $y$-direction).

* **Cross-section $y = 0$ ($xz$-plane):**

$$z = x^2$$

  An **upward-opening parabola** in the $xz$-plane with vertex at $(0, 0, 0)$ (curves upward along the $x$-direction).

* **Cross-section $z = c$ (horizontal planes):**

$$x^2 - y^2 = c$$

  * For $c > 0$: A **hyperbola** opening along the **$x$-axis** with vertices $(\pm\sqrt{c}, 0, c)$.
  * For $c < 0$: Write $y^2 - x^2 = -c > 0$, giving a **hyperbola** opening along the **$y$-axis** with vertices $(0, \pm\sqrt{-c}, c)$.
  * For $c = 0$: $x^2 - y^2 = 0 \implies y = x$ and $y = -x$, a pair of **intersecting straight lines** through $(0, 0, 0)$ in the $xy$-plane.

---

### 3. Comparison Summary Table

| Feature | $z = x^2 + y^2$ (Elliptic Paraboloid) | $z = x^2 - y^2$ (Hyperbolic Paraboloid) |
| :--- | :--- | :--- |
| **Shape** | Upward-opening bowl ($z \ge 0$) | Saddle surface ($z \in \mathbb{R}$) |
| **Origin $(0, 0, 0)$** | Single lowest point (global minimum) | Saddle point (min along $x$, max along $y$) |
| **Section $x = 0$** | Upward parabola $z = y^2$ | Downward parabola $z = -y^2$ |
| **Section $y = 0$** | Upward parabola $z = x^2$ | Upward parabola $z = x^2$ |
| **Section $z = c > 0$** | Circle $x^2 + y^2 = c$ (radius $\sqrt{c}$) | Hyperbola $x^2 - y^2 = c$ (opens along $x$) |
| **Section $z = 0$** | Single point $(0, 0, 0)$ | Two intersecting lines $y = \pm x$ |
| **Section $z = c < 0$** | Empty set $\varnothing$ | Hyperbola $y^2 - x^2 = -c$ (opens along $y$) |

---

### 4. Qualitative Sketches

#### A. Bowl: $z = x^2 + y^2$ (Entirely in $z \ge 0$, Vertex at $(0, 0, 0)$)

```text
                       z
                       ^
                 .-----'-----.         wider circle at z = c_2 > c_1
               .'      |      '.
              (        |        )
               '.      |      .'
                \'.    |    .'/
                 \ '---'---' /         circle x^2 + y^2 = c_1 > 0
                  \    |    /
                   '.  |  .'
                     '.|.'
   --------------------+--------------------> x, y
                    (0, 0, 0)  <-- single lowest point (nothing below z = 0)
```

#### B. Saddle Surface: $z = x^2 - y^2$ (Upward Along $x$, Downward Along $y$)

```text
                       z
                       ^
         z = x^2       |       z = x^2
       (curves up)     |     (curves up)
           \           |           /
            '.         |         .'
              '.     .-*-.     .'      <-- saddle point at (0, 0, 0)
                '---'  |  '---'
               .'      |      '.
             .'        |        '.
           .'          |          '.
     z = -y^2          |          z = -y^2
   (curves down)       v        (curves down)
```

---

## Conclusion

* **$z = x^2 + y^2$ (Circular/Elliptic Paraboloid):** Lies entirely at $z \ge 0$ with a single lowest point at $(0, 0, 0)$; vertical sections $x = 0$ ($z = y^2$) and $y = 0$ ($z = x^2$) are upward parabolas, and horizontal slices $z = c > 0$ are circles of radius $\sqrt{c}$ widening with height.
* **$z = x^2 - y^2$ (Hyperbolic Paraboloid / Saddle):** Curves upward along $x$ ($z = x^2$ at $y = 0$) and downward along $y$ ($z = -y^2$ at $x = 0$) through the saddle point $(0, 0, 0)$, with horizontal cross-sections switching from $x$-opening hyperbolas ($c > 0$) to intersecting lines $y = \pm x$ ($c = 0$) to $y$-opening hyperbolas ($c < 0$).
