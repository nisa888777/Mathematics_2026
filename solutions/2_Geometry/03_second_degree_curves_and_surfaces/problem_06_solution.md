# Exercise 6. Shifted Ellipse

## Question
Reduce

$$
4x^2 + 9y^2 - 16x + 18y - 11 = 0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

### 1. Reduce to Canonical Form by Completing the Square
Start with the general equation of the ellipse:

$$
4x^2 + 9y^2 - 16x + 18y - 11 = 0
$$

Group the $x$-terms and $y$-terms together, move the constant term to the right-hand side, and factor out the leading coefficients $4$ and $9$:

$$
4(x^2 - 4x) + 9(y^2 + 2y) = 11
$$

Complete the square inside each parentheses:
* For $x^2 - 4x$, add $\left(\frac{-4}{2}\right)^2 = (-2)^2 = 4$ inside the parentheses (which adds $4 \cdot 4 = 16$ to the right-hand side).
* For $y^2 + 2y$, add $\left(\frac{2}{2}\right)^2 = 1^2 = 1$ inside the parentheses (which adds $9 \cdot 1 = 9$ to the right-hand side).

$$
4(x^2 - 4x + 4) + 9(y^2 + 2y + 1) = 11 + 16 + 9
$$

Rewrite each quadratic as a squared binomial:

$$
4(x - 2)^2 + 9(y + 1)^2 = 36
$$

Divide both sides by $36$ to obtain the **canonical form** $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$:

$$
\frac{4(x - 2)^2}{36} + \frac{9(y + 1)^2}{36} = 1 \implies \frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1
$$

---

### 2. Center and Semiaxis Lengths
Comparing $\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$ with the standard shifted ellipse equation $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$:

* **Center:**

$$
C = (h, k) = (2, -1)
$$

* **Semiaxis along the $x$-direction (major semiaxis):**

$$
a^2 = 9 \implies a = \sqrt{9} = 3
$$

* **Semiaxis along the $y$-direction (minor semiaxis):**

$$
b^2 = 4 \implies b = \sqrt{4} = 2
$$

> **Orientation note:** Since $a = 3 > b = 2$, the major axis is horizontal along the line $y = -1$.

---

### 3. Center Substitution Check
Let $F(x, y) = 4x^2 + 9y^2 - 16x + 18y - 11$ denote the left-hand side of the original equation. From our completing-the-square identity, we have the exact algebraic equivalence:

$$
F(x, y) = 4(x - 2)^2 + 9(y + 1)^2 - 36 = 36\left(\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} - 1\right)
$$

Substitute the center coordinates $(x, y) = (2, -1)$ directly into the original left-hand side $F(x, y)$:

$$
F(2, -1) = 4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11
$$

$$
F(2, -1) = 4(4) + 9(1) - 32 - 18 - 11 = 16 + 9 - 32 - 18 - 11 = -36
$$

**Why this value is consistent with the canonical form:**
1. At the center $(x, y) = (2, -1)$, both squared terms $(x - 2)^2$ and $(y + 1)^2$ vanish, so the canonical left-hand side evaluates to $\frac{(2 - 2)^2}{9} + \frac{(-1 + 1)^2}{4} = 0$ rather than $1$ (confirming that the center lies strictly inside the ellipse, not on it).
2. In the unscaled shifted form $4(x - 2)^2 + 9(y + 1)^2 = 36$, moving $36$ back to the left gives $4(x - 2)^2 + 9(y + 1)^2 - 36 = 0$, whose minimum value occurs precisely at the center $(2, -1)$ and equals **$-36$** — matching $F(2, -1) = -36$ exactly. $\checkmark$

---

## Conclusion

* **Canonical form:** $\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$
* **Center:** $C = (2, -1)$
* **Semiaxis lengths:** $a = 3$ (horizontal) and $b = 2$ (vertical)
* **Center check:** Substituting $(2, -1)$ into the original left-hand side yields $-36$, which matches $4(2 - 2)^2 + 9(-1 + 1)^2 - 36 = -36$ and corresponds to $0 - 1 = -1$ in normalized canonical units.
