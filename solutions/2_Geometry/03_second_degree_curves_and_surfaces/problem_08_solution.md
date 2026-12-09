# Exercise 8. Sphere

## Question
Reduce

$$
x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0
$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

## Solution

### 1. Reduce to Canonical Form by Completing the Square
Start with the general equation of the sphere in $\mathbb{R}^3$:

$$
x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0
$$

Group the $x$-terms, $y$-terms, and $z$-terms together, and move the constant term $-2$ to the right-hand side:

$$
(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) = 2
$$

Complete the square for each variable by adding to both sides:
* For $x$: $\left(\frac{-4}{2}\right)^2 = (-2)^2 = 4$
* For $y$: $\left(\frac{2}{2}\right)^2 = 1^2 = 1$
* For $z$: $\left(\frac{-6}{2}\right)^2 = (-3)^2 = 9$

$$
(x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) = 2 + 4 + 1 + 9
$$

Rewrite each trinomial as a squared binomial to obtain the **canonical form** $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = R^2$:

$$
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16
$$

---

### 2. Center and Radius
Comparing $(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16$ with the standard sphere equation $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = R^2$:

* **Center:** $C = (x_0, y_0, z_0) = (2, -1, 3)$
* **Radius:** $R = \sqrt{16} = 4$

---

### 3. Two Points on the Sphere and Verification
Stepping $R = 4$ units from the center $C = (2, -1, 3)$ along the $x$-direction and $y$-direction gives two simple points on the sphere:

* **Point 1:** $A = (2 + 4, \, -1, \, 3) = (6, -1, 3)$
* **Point 2:** $B = (2, \, -1 + 4, \, 3) = (2, 3, 3)$

#### Check Point 1: $A = (6, -1, 3)$
* **In canonical form $(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16$:**

$$
(6 - 2)^2 + (-1 + 1)^2 + (3 - 3)^2 = 4^2 + 0^2 + 0^2 = 16 \quad \checkmark
$$

* **In general form $x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0$:**

$$
6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2 = 36 + 1 + 9 - 24 - 2 - 18 - 2 = 0 \quad \checkmark
$$

#### Check Point 2: $B = (2, 3, 3)$
* **In canonical form $(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16$:**

$$
(2 - 2)^2 + (3 + 1)^2 + (3 - 3)^2 = 0^2 + 4^2 + 0^2 = 16 \quad \checkmark
$$

* **In general form $x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0$:**

$$
2^2 + 3^2 + 3^2 - 4(2) + 2(3) - 6(3) - 2 = 4 + 9 + 9 - 8 + 6 - 18 - 2 = 0 \quad \checkmark
$$

---

## Conclusion

* **Canonical equation:** $(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16$
* **Center and radius:** Center $C = (2, -1, 3)$, radius $R = 4$
* **Sample points on the sphere:** $A = (6, -1, 3)$ and $B = (2, 3, 3)$ both satisfy the canonical and general equations.
