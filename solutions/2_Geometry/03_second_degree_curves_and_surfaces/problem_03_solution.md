# Exercise 3. Ellipse

## Question
For

$$
\frac{x^2}{25} + \frac{y^2}{9} = 1,
$$

find the semiaxis lengths, the intercepts with the coordinate axes, and make a sketch. Explain along which axis the ellipse is more stretched and how this is visible in the equation.

## Solution

### 1. Semiaxis Lengths
Compare the given equation with the canonical equation of an ellipse centered at the origin $(0, 0)$:

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1
$$

Matching the denominators gives:

* **Semiaxis along the $x$-axis:**

$$
a^2 = 25 \implies a = \sqrt{25} = 5
$$

* **Semiaxis along the $y$-axis:**

$$
b^2 = 9 \implies b = \sqrt{9} = 3
$$

Thus, the **major semiaxis** has length $a = 5$ (full horizontal width $2a = 10$) and the **minor semiaxis** has length $b = 3$ (full vertical height $2b = 6$).

---

### 2. Intercepts With the Coordinate Axes

* **Intercepts with the $x$-axis (set $y = 0$):**

$$
\frac{x^2}{25} + \frac{0^2}{9} = 1 \implies x^2 = 25 \implies x = \pm 5
$$

The $x$-intercepts are **$(5, 0)$** and **$(-5, 0)$**.

* **Intercepts with the $y$-axis (set $x = 0$):**

$$
\frac{0^2}{25} + \frac{y^2}{9} = 1 \implies y^2 = 9 \implies y = \pm 3
$$

The $y$-intercepts are **$(0, 3)$** and **$(0, -3)$**.

> **Geometric note:** The foci lie on the major axis at $F_1 = (-4, 0)$ and $F_2 = (4, 0)$, since $c = \sqrt{a^2 - b^2} = \sqrt{25 - 9} = 4$.

---

### 3. Direction of Stretching and How It Appears in the Equation

* **Axis of greater stretch:** The ellipse is more stretched **horizontally, along the $x$-axis**.
* **How this is visible directly from the equation:**
  1. **Larger denominator under $x^2$:** In $\frac{x^2}{25} + \frac{y^2}{9} = 1$, the denominator under $x^2$ ($25$) is strictly greater than the denominator under $y^2$ ($9$), so $a = 5 > b = 3$.
  2. **Scaling interpretation:** Because $\frac{x^2}{25} = \left(\frac{x}{5}\right)^2$ and $\frac{y^2}{9} = \left(\frac{y}{3}\right)^2$, the ellipse is obtained from the unit circle $u^2 + v^2 = 1$ by stretching the $x$-coordinate by a factor of $5$ and the $y$-coordinate by a factor of $3$. A larger divisor allows $x$ to vary over a wider interval ($[-5, 5]$) than $y$ ($[-3, 3]$).

---

### 4. Sketch

```text
               y
               ^
               |     (0, 3)
               |   . - ~ - .
               | /           \
(-5, 0) -------+------+------+-------> x
               | \   (0,0)   /  (5, 0)
               |   ` - _ - '
               |    (0, -3)
```

---

## Conclusion

* **Semiaxis lengths:** $a = 5$ (along the $x$-axis) and $b = 3$ (along the $y$-axis).
* **Coordinate intercepts:** $x$-intercepts at $(\pm 5, 0)$ and $y$-intercepts at $(0, \pm 3)$.
* **Orientation:** The ellipse is stretched further along the **$x$-axis** because the denominator under $x^2$ ($25$) is larger than the denominator under $y^2$ ($9$).
