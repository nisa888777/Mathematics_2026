# Exercise 13. Intersection of a Sphere and a Plane

## Question
Given the sphere

$$x^2 + y^2 + z^2 = 25$$

and the plane $z = 3$, find the equation of the intersection curve and its radius. Then describe what happens for $z = c$ depending on $c$.

## Solution

### 1. Sphere Geometry and Intersection With the Plane $z = 3$
The given equation $x^2 + y^2 + z^2 = 25$ represents a **sphere centered at the origin** $(0, 0, 0)$ with radius $R = \sqrt{25} = 5$ (spanning $z \in [-5, 5]$).

Substitute $z = 3$ into the sphere equation:

$$x^2 + y^2 + 3^2 = 25 \implies x^2 + y^2 + 9 = 25 \implies x^2 + y^2 = 16$$

* **Equation of the intersection curve:**

$$x^2 + y^2 = 16 \quad \text{in the plane } z = 3$$

* **Radius of the intersection circle:**

$$r = \sqrt{16} = 4$$

This intersection is a **circle** of radius $r = 4$ centered at $(0, 0, 3)$ lying in the horizontal plane $z = 3$.

---

### 2. General Case: Intersection With the Plane $z = c$ Depending on $c$
Substitute $z = c$ into $x^2 + y^2 + z^2 = 25$:

$$x^2 + y^2 + c^2 = 25 \implies x^2 + y^2 = 25 - c^2$$

Because $x^2 + y^2 \ge 0$ for all real $(x, y) \in \mathbb{R}^2$, the geometry of the intersection depends on the sign of $25 - c^2$:

1. **$\vert{}c\vert{} < 5$ (i.e., $-5 < c < 5$ — Proper Circle):**
   Here $25 - c^2 > 0$, so the plane slices strictly through the interior of the sphere. The intersection is a **circle** centered at $(0, 0, c)$ in the plane $z = c$ with radius:

$$r(c) = \sqrt{25 - c^2}$$

   * The radius reaches its **maximum** $r(0) = 5$ at the equator $z = 0$ ($x^2 + y^2 = 25$).
   * As $\vert{}c\vert{}$ increases toward $5$, $r(c) = \sqrt{25 - c^2}$ decreases smoothly toward $0$ (symmetric for $+c$ and $-c$).

2. **$\vert{}c\vert{} = 5$ (i.e., $c = 5$ or $c = -5$ — Tangent Point):**
   Here $25 - c^2 = 0$, so $x^2 + y^2 = 0 \implies (x, y) = (0, 0)$. The plane is **tangent** to the sphere and intersects it at a **single point** (radius $r(\pm 5) = 0$):
   * At $c = 5$: the north pole $(0, 0, 5)$.
   * At $c = -5$: the south pole $(0, 0, -5)$.

3. **$\vert{}c\vert{} > 5$ (i.e., $c > 5$ or $c < -5$ — Empty Intersection):**
   Here $25 - c^2 < 0$, so there are **no real solutions** to $x^2 + y^2 = 25 - c^2$. The plane lies completely above ($z > 5$) or below ($z < -5$) the sphere, so the intersection is the **empty set** $\varnothing$ (no real points).

---

### 3. Summary Table for $z = c$

| Condition on $c$ | Value of $25 - c^2$ | Intersection Geometry | Radius $r(c)$ |
| :--- | :--- | :--- | :--- |
| $\vert{}c\vert{} > 5$ | Negative ($< 0$) | **Empty set** $\varnothing$ (no real points) | Does not exist |
| $\vert{}c\vert{} = 5$ ($c = \pm 5$) | Zero ($= 0$) | **Single point** $(0, 0, \pm 5)$ (tangent plane) | $r(\pm 5) = 0$ |
| $0 < \vert{}c\vert{} < 5$ | Positive ($> 0$) | **Circle** in $z = c$ centered at $(0, 0, c)$ | $r(c) = \sqrt{25 - c^2}$ |
| $c = 0$ | $25$ (maximum) | **Great circle** in $z = 0$ centered at $(0, 0, 0)$ | $r(0) = 5$ |

---

### 4. Sketch

```text
               z
               ^
               |         * (0, 0, 5)  <- tangent point at z = 5
               |       .' '.
               |      /     \
    z = 3 -----+-----(-------)-----> y  circle: x^2 + y^2 = 16, r = 4
               |     |   |   |
               |     |   0   |          equator at z = 0: r = 5
               |      \     /
               |       '. .'
               |         * (0, 0, -5) <- tangent point at z = -5
```

---

## Conclusion

* **Intersection with $z = 3$:** The curve is the circle $x^2 + y^2 = 16$ (in the plane $z = 3$, centered at $(0, 0, 3)$) with radius **$r = 4$**.
* **Dependence on $c$ for $z = c$:** For **$|c| < 5$**, the intersection is a circle $x^2 + y^2 = 25 - c^2$ of radius **$r(c) = \sqrt{25 - c^2}$** (largest at $c = 0$ with $r = 5$); for **$|c| = 5$**, it reduces to a **single tangent point** $(0, 0, \pm 5)$ with radius $0$; and for **$|c| > 5$**, the intersection is **empty** ($\varnothing$).
