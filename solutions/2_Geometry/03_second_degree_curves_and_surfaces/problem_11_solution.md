# Exercise 11. Two Similar Surfaces

## Question
Compare

$$x^2 + y^2 - z^2 = 1$$

and

$$x^2 + y^2 - z^2 = -1.$$

For several values $z = c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

### 1. Surface 1: $x^2 + y^2 - z^2 = 1$ (Hyperboloid of One Sheet)
Set $z = c$ in the equation:

$$x^2 + y^2 - c^2 = 1 \implies x^2 + y^2 = 1 + c^2$$

Since $1 + c^2 \ge 1 > 0$ for **every real number $c \in \mathbb{R}$**:
* A real cross-section **exists for all $z = c$**.
* Each cross-section is a **circle** centered at $(0, 0, c)$ with radius:

$$r_1(c) = \sqrt{1 + c^2}$$

Sample values of $z = c$:
* At $c = -2$: $x^2 + y^2 = 5 \implies$ circle of radius $r_1(-2) = \sqrt{5} \approx 2.24$.
* At $c = -1$: $x^2 + y^2 = 2 \implies$ circle of radius $r_1(-1) = \sqrt{2} \approx 1.41$.
* At $c = 0$: $x^2 + y^2 = 1 \implies$ **minimum** circle of radius $r_1(0) = 1$ (the neck / throat).
* At $c = 1$: $x^2 + y^2 = 2 \implies$ circle of radius $r_1(1) = \sqrt{2} \approx 1.41$.
* At $c = 2$: $x^2 + y^2 = 5 \implies$ circle of radius $r_1(2) = \sqrt{5} \approx 2.24$.

---

### 2. Surface 2: $x^2 + y^2 - z^2 = -1$ (Hyperboloid of Two Sheets)
Set $z = c$ in the equation:

$$x^2 + y^2 - c^2 = -1 \implies x^2 + y^2 = c^2 - 1$$

A real circle exists if and only if $c^2 - 1 \ge 0 \iff \vert{}c\vert{} \ge 1$:
* For $\vert{}c\vert{} < 1$ (i.e., $-1 < c < 1$): $c^2 - 1 < 0$, so **no real cross-section exists** (the gap between the two sheets).
* For $\vert{}c\vert{} = 1$ (i.e., $c = 1$ or $c = -1$): $c^2 - 1 = 0$, so the cross-section degenerates to a **single point** (radius $r_2(\pm 1) = 0$): $(0, 0, 1)$ and $(0, 0, -1)$.
* For $\vert{}c\vert{} > 1$: $c^2 - 1 > 0$, so the cross-section is a **circle** centered at $(0, 0, c)$ with radius:

$$r_2(c) = \sqrt{c^2 - 1}$$

Sample values of $z = c$:
* At $c = -2$: $x^2 + y^2 = 3 \implies$ circle of radius $r_2(-2) = \sqrt{3} \approx 1.73$.
* At $c = -1$: $x^2 + y^2 = 0 \implies$ single point $(0, 0, -1)$ with radius $r_2(-1) = 0$.
* At $c = 0$: $x^2 + y^2 = -1 \implies$ **does not exist** (no real points).
* At $c = 1$: $x^2 + y^2 = 0 \implies$ single point $(0, 0, 1)$ with radius $r_2(1) = 0$.
* At $c = 2$: $x^2 + y^2 = 3 \implies$ circle of radius $r_2(2) = \sqrt{3} \approx 1.73$.

---

### 3. Cross-Section Table at Selected Heights $z = c$

| Plane $z = c$ | $x^2 + y^2 - z^2 = 1$ (One Sheet) | $x^2 + y^2 - z^2 = -1$ (Two Sheets) |
| :--- | :--- | :--- |
| $z = -2$ | Exists: circle, $r_1(-2) = \sqrt{5}$ | Exists: circle, $r_2(-2) = \sqrt{3}$ |
| $z = -1$ | Exists: circle, $r_1(-1) = \sqrt{2}$ | Exists: point $(0, 0, -1)$, $r_2(-1) = 0$ |
| $z = 0$ | Exists: neck circle, $r_1(0) = 1$ | **Does not exist** ($x^2 + y^2 = -1$) |
| $z = 1$ | Exists: circle, $r_1(1) = \sqrt{2}$ | Exists: point $(0, 0, 1)$, $r_2(1) = 0$ |
| $z = 2$ | Exists: circle, $r_1(2) = \sqrt{5}$ | Exists: circle, $r_2(2) = \sqrt{3}$ |

---

### 4. Qualitative Difference Between the Surfaces
Although both equations differ only by the sign of the right-hand side ($+1$ vs. $-1$), their global shapes are qualitatively very different:

1. **Connectedness (one connected piece vs. two disconnected sheets):**
   * $x^2 + y^2 - z^2 = 1$ forms a **single connected surface** (a hyperboloid of one sheet). Any two points on it can be joined by a continuous path lying on the surface.
   * $x^2 + y^2 - z^2 = -1$ splits into **two separate, disconnected sheets** (a hyperboloid of two sheets): an upper sheet with $z \ge 1$ and a lower sheet with $z \le -1$, separated by the open slab $-1 < z < 1$.
2. **Behavior near $z = 0$:**
   * At $z = 0$, the one-sheet hyperboloid has its **smallest nonzero radius** $r_1(0) = 1$ (a narrow waist/neck), whereas the two-sheet hyperboloid has **no points at all** in the horizontal plane $z = 0$.
3. **Asymptotic cone ($\vert{}z\vert{} \to \infty$):**
   * Far from the origin ($\vert{}z\vert{} \to \infty$), $\frac{1}{z^2} \to 0$, so both $\sqrt{1 + z^2}$ and $\sqrt{z^2 - 1}$ approach $\vert{}z\vert{}$. Both surfaces flare outward and approach the same asymptotic circular cone $x^2 + y^2 = z^2$.

---

### 5. Sketches

#### A. One Sheet: $x^2 + y^2 - z^2 = 1$

```text
               z
               ^
               |   \           /
               |    \         /   r(c) = sqrt(1 + c^2)
               |     |       |
               +-----(-------+-----)---> y
               |     |  (0,0)|    |    neck at z = 0: r(0) = 1
               |     |       |
               |    /         \
               |   /           \
```

#### B. Two Sheets: $x^2 + y^2 - z^2 = -1$

```text
               z
               ^
               |     \       /    upper sheet (z >= 1)
               |      \     /
               |       \   /
               |        \ /
               |         *  (0, 0, 1)
               +---------+---------> y
               |   no real cross-section for -1 < z < 1
               |         *  (0, 0, -1)
               |        / \
               |       /   \
               |      /     \
               |     /       \    lower sheet (z <= -1)
```

---

## Conclusion

* **One sheet ($x^2 + y^2 - z^2 = 1$):** Horizontal slices $z = c$ exist for **all real $c$** as circles of radius $r_1(c) = \sqrt{1 + c^2}$, reaching a minimum radius of $1$ at $z = 0$ and forming a single connected surface.
* **Two sheets ($x^2 + y^2 - z^2 = -1$):** Horizontal slices $z = c$ exist only for **$|c| \ge 1$**, giving points at $z = \pm 1$ ($r_2(\pm 1) = 0$) and circles of radius $r_2(c) = \sqrt{c^2 - 1}$ for $|c| > 1$, with no real points in $-1 < z < 1$ and two disconnected sheets.
