# Exercise 14. Cone and Cylinder

## Question
Compare

$$x^2 + y^2 = z^2$$

and

$$x^2 + y^2 = 4.$$

For each surface, describe the cross-sections $z = c$, $x = 0$, and $y = 0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

## Solution

### 1. Surface 1: $x^2 + y^2 = z^2$ (Right Circular Cone)
This equation defines a **double right circular cone** with vertex at the origin $(0, 0, 0)$ and axis of symmetry along the $z$-axis.

* **Cross-section $z = c$ (horizontal planes):**

$$x^2 + y^2 = c^2$$

  * For $c \neq 0$: A **circle** centered at $(0, 0, c)$ with radius $r_1(c) = \vert{}c\vert{}$.
  * For $c = 0$: A **single point** (the apex/vertex) at $(0, 0, 0)$ with radius $r_1(0) = 0$.

* **Cross-section $x = 0$ ($yz$-plane):**

$$y^2 = z^2 \iff (y - z)(y + z) = 0 \implies y = z \quad \text{and} \quad y = -z$$

  A pair of **intersecting straight lines** through the origin in the $yz$-plane.

* **Cross-section $y = 0$ ($xz$-plane):**

$$x^2 = z^2 \iff (x - z)(x + z) = 0 \implies x = z \quad \text{and} \quad x = -z$$

  A pair of **intersecting straight lines** through the origin in the $xz$-plane.

---

### 2. Surface 2: $x^2 + y^2 = 4$ (Right Circular Cylinder)
This equation defines a **right circular cylinder** whose axis of symmetry is the **$z$-axis**, with radius $R = \sqrt{4} = 2$ extending infinitely along $z \in \mathbb{R}$.

* **Cross-section $z = c$ (horizontal planes, for every $c \in \mathbb{R}$):**

$$x^2 + y^2 = 4$$

  A **circle** of constant radius $r_2(c) = 2$ centered at $(0, 0, c)$ in every horizontal plane $z = c$.

* **Cross-section $x = 0$ ($yz$-plane):**

$$y^2 = 4 \implies y = 2 \quad \text{and} \quad y = -2$$

  A pair of **parallel straight lines** parallel to the $z$-axis in the $yz$-plane.

* **Cross-section $y = 0$ ($xz$-plane):**

$$x^2 = 4 \implies x = 2 \quad \text{and} \quad x = -2$$

  A pair of **parallel straight lines** parallel to the $z$-axis in the $xz$-plane.

---

### 3. Why the Radius Depends on $z$ for the Cone but Is Constant for the Cylinder

* **Why the cone's radius depends on $z$ ($r_1(c) = \vert{}c\vert{}$):** In $x^2 + y^2 = z^2$, the variable $z$ appears explicitly on the right-hand side. Setting $z = c$ forces $x^2 + y^2 = c^2$, so the horizontal radius is $r_1(c) = \vert{}c\vert{}$. Moving away from $z = 0$ changes the height $\vert{}c\vert{}$ and therefore scales the circle linearly ($r_1(0) = 0$, $r_1(\pm 1) = 1$, $r_1(\pm 2) = 2$, $\dots$).
* **Why the cylinder's radius is constant ($r_2(c) = 2$):** The equation $x^2 + y^2 = 4$ is **independent of $z$** ($z$ does not appear in the equation). For any choice of $z = c$, the condition on $(x, y)$ remains unchanged as $x^2 + y^2 = 4$, giving a circle of fixed radius $r_2(c) = 2$ at every height $z$.

---

### 4. Summary Table

| Cross-Section | Cone: $x^2 + y^2 = z^2$ | Cylinder: $x^2 + y^2 = 4$ |
| :--- | :--- | :--- |
| **$z = c$** ($c \neq 0$) | Circle of radius $r_1(c) = \Vert{}c\Vert{}$ | Circle of constant radius $r_2(c) = 2$ |
| **$z = 0$** | Single point $(0, 0, 0)$ (apex) | Circle of radius $2$, center $(0, 0, 0)$ |
| **$x = 0$** ($yz$-plane) | Two intersecting lines $y = \pm z$ | Two parallel lines $y = 2$ and $y = -2$ |
| **$y = 0$** ($xz$-plane) | Two intersecting lines $x = \pm z$ | Two parallel lines $x = 2$ and $x = -2$ |

---

### 5. Sketches

#### A. Cone: $x^2 + y^2 = z^2$

```text
               z
               ^
               |   \           /   r(c) = |c| grows with |z|
               |    \         /
               |     \       /
               +------\-----/------> y
               |       \   /       apex at (0, 0, 0)
               |        \ /
               |         X
               |        / \
               |       /   \
```

#### B. Cylinder: $x^2 + y^2 = 4$

```text
               z
               ^
               |     |       |
               |     |       |     fixed radius r = 2
               |     |       |     for every height z
               +-----(-------+-----)---> y
               |     |   |   |
               |     |   0   |
               |     |       |
               |     |       |
```

---

## Conclusion

* **Cone ($x^2 + y^2 = z^2$):** Horizontal sections $z = c$ are circles of radius $r_1(c) = |c|$ (a point at $z = 0$), while $x = 0$ and $y = 0$ give intersecting line pairs $y = \pm z$ and $x = \pm z$; the radius depends on $z$ because $z^2$ sets $x^2 + y^2 = c^2$.
* **Cylinder ($x^2 + y^2 = 4$):** Horizontal sections $z = c$ are circles of constant radius $r_2(c) = 2$ for all $c$, while $x = 0$ and $y = 0$ give parallel line pairs $y = \pm 2$ and $x = \pm 2$; the radius is constant because $z$ does not appear in the equation.
