# Exercise 7. Classifying a Second-Degree Equation

## Question
Determine the type of object described by:

1. $4x^2 + 9y^2 = 36$,
2. $x^2 - y^2 = 1$,
3. $x^2 - 4y = 0$,
4. $x^2 + y^2 + 1 = 0$.

In the last case, explain why there are no real points.

## Solution

### 1. $4x^2 + 9y^2 = 36$ — Ellipse
Divide both sides by $36$ to put the equation into canonical form:

$$
\frac{4x^2}{36} + \frac{9y^2}{36} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1
$$

* **Object type:** **Ellipse** centered at $(0, 0)$.
* **Why:** Both $x^2$ and $y^2$ appear with the **same sign** (both positive), the right-hand side is positive ($1$), and the denominators $9$ and $4$ are **unequal**.
* **Key parameters:** Horizontal major semiaxis $a = \sqrt{9} = 3$ and vertical minor semiaxis $b = \sqrt{4} = 2$, with intercepts at $(\pm 3, 0)$ and $(0, \pm 2)$.

---

### 2. $x^2 - y^2 = 1$ — Equilateral (Rectangular) Hyperbola
Write in standard canonical form:

$$
\frac{x^2}{1^2} - \frac{y^2}{1^2} = 1
$$

* **Object type:** **Hyperbola** (specifically, an equilateral/rectangular hyperbola) centered at $(0, 0)$.
* **Why:** Both $x^2$ and $y^2$ appear with **opposite signs** ($+$ on $x^2$, $-$ on $y^2$) and a positive constant ($1$) on the right-hand side.
* **Key parameters:** Transverse and conjugate semiaxes $a = b = 1$, vertices at $(\pm 1, 0)$, and perpendicular asymptotes $y = \pm x$.

---

### 3. $x^2 - 4y = 0$ — Parabola
Isolate the squared variable to match the standard vertical parabola form $x^2 = 4py$:

$$
x^2 = 4y
$$

* **Object type:** **Parabola** with vertex at $(0, 0)$.
* **Why:** Only **one variable** ($x$) is squared ($x^2$), while the other variable ($y$) is **linear** (degree $1$).
* **Key parameters:** Comparing $x^2 = 4y$ with $x^2 = 4px$ gives $4p = 4 \implies p = 1 > 0$. The parabola is symmetric about the $y$-axis ($x = 0$) and opens **upward** ($y = \frac{1}{4}x^2 \ge 0$), with focus at $(0, 1)$ and directrix $y = -1$.

---

### 4. $x^2 + y^2 + 1 = 0$ — Empty Set (No Real Points / Imaginary Circle)
Rewrite the equation by isolating the constant term:

$$
x^2 + y^2 = -1
$$

* **Object type:** **Empty set** $\varnothing$ in the real plane $\mathbb{R}^2$ (often referred to as an *imaginary circle*).
* **Explanation of why there are no real points:**
  1. For every real number $x \in \mathbb{R}$, its square is non-negative: $x^2 \ge 0$.
  2. For every real number $y \in \mathbb{R}$, its square is also non-negative: $y^2 \ge 0$.
  3. Therefore, for any pair of real coordinates $(x, y) \in \mathbb{R}^2$, their sum satisfies:

$$
x^2 + y^2 \ge 0
$$

Because $x^2 + y^2 \ge 0 > -1$, the left-hand side can never equal $-1$ (equivalently, $x^2 + y^2 + 1 \ge 1 > 0$ for all real $x, y$). Hence, no point $(x, y) \in \mathbb{R}^2$ satisfies the equation.

---

## Summary Table

| Equation | Canonical Form | Geometric Object | Defining Reason |
| :--- | :--- | :--- | :--- |
| $4x^2 + 9y^2 = 36$ | $\frac{x^2}{9} + \frac{y^2}{4} = 1$ | **Ellipse** | Same sign on $x^2, y^2$, unequal denominators, RHS $> 0$ |
| $x^2 - y^2 = 1$ | $\frac{x^2}{1} - \frac{y^2}{1} = 1$ | **Hyperbola** | Opposite signs on $x^2$ and $y^2$, RHS $> 0$ |
| $x^2 - 4y = 0$ | $x^2 = 4y$ | **Parabola** | One squared term ($x^2$) and one linear term ($y$) |
| $x^2 + y^2 + 1 = 0$ | $x^2 + y^2 = -1$ | **Empty set** (no real points) | $x^2 + y^2 \ge 0$ for all $(x, y) \in \mathbb{R}^2$, cannot equal $-1$ |
