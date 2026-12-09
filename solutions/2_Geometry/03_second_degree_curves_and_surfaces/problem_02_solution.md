# Exercise 2. Circle by Completing the Square

## Question
Reduce

$$
x^2 + y^2 - 6x + 4y - 3 = 0
$$

to canonical form. Find the center and radius, then substitute two simple points from the circle into both forms of the equation.

## Solution

### 1. Reduce to Canonical Form by Completing the Square
Start with the general equation of the circle:

$$
x^2 + y^2 - 6x + 4y - 3 = 0
$$

Group the $x$-terms and $y$-terms together, and move the constant term to the right-hand side:

$$
(x^2 - 6x) + (y^2 + 4y) = 3
$$

Complete the square for each variable by adding $\left(\frac{-6}{2}\right)^2 = (-3)^2 = 9$ for $x$ and $\left(\frac{4}{2}\right)^2 = 2^2 = 4$ for $y$ to both sides:

$$
(x^2 - 6x + 9) + (y^2 + 4y + 4) = 3 + 9 + 4
$$

Rewrite each trinomial as a squared binomial to obtain the **canonical form** $(x - h)^2 + (y - k)^2 = r^2$:

$$
(x - 3)^2 + (y + 2)^2 = 16
$$

---

### 2. Center and Radius
Comparing $(x - 3)^2 + (y + 2)^2 = 16$ with the standard circle equation $(x - h)^2 + (y - k)^2 = r^2$:

* **Center:** $C = (h, k) = (3, -2)$
* **Radius:** $r = \sqrt{16} = 4$

---

### 3. Verification With Two Simple Points on the Circle
Moving $r = 4$ units horizontally or vertically from the center $(3, -2)$ gives simple integer points on the circle:

* **Point 1:** $P_1 = (3 + 4, \, -2) = (7, -2)$
* **Point 2:** $P_2 = (3, \, -2 + 4) = (3, 2)$

#### Check Point 1: $P_1 = (7, -2)$
* **In canonical form $(x - 3)^2 + (y + 2)^2 = 16$:**

$$
(7 - 3)^2 + (-2 + 2)^2 = 4^2 + 0^2 = 16 \quad \checkmark
$$

* **In general form $x^2 + y^2 - 6x + 4y - 3 = 0$:**

$$
7^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 49 + 4 - 42 - 8 - 3 = 0 \quad \checkmark
$$

#### Check Point 2: $P_2 = (3, 2)$
* **In canonical form $(x - 3)^2 + (y + 2)^2 = 16$:**

$$
(3 - 3)^2 + (2 + 2)^2 = 0^2 + 4^2 = 16 \quad \checkmark
$$

* **In general form $x^2 + y^2 - 6x + 4y - 3 = 0$:**

$$
3^2 + 2^2 - 6(3) + 4(2) - 3 = 9 + 4 - 18 + 8 - 3 = 0 \quad \checkmark
$$

---

## Conclusion

* **Canonical equation:** $(x - 3)^2 + (y + 2)^2 = 16$
* **Center and radius:** Center $C = (3, -2)$, radius $r = 4$
* **Point verification:** Both $P_1 = (7, -2)$ and $P_2 = (3, 2)$ satisfy both the canonical and general equations of the circle.
