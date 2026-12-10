# Exercise 3. Ellipse

## Question
For

$$\frac{x^2}{25} + \frac{y^2}{9} = 1,$$

find the semiaxis lengths, the intercepts with the coordinate axes, and make a sketch. Explain along which axis the ellipse is more stretched and how this is visible in the equation.

## Solution

### 1. Semiaxis Lengths
Compare the given equation with the canonical equation of an ellipse centered at the origin $(0, 0)$:

$$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$$

Matching the denominators gives:
* Along the $x$-axis: $a^2 = 25 \implies a = \sqrt{25} = 5$ (**major semiaxis**).
* Along the $y$-axis: $b^2 = 9 \implies b = \sqrt{9} = 3$ (**minor semiaxis**).

---

### 2. Intercepts With the Coordinate Axes

* **$x$-intercepts (set $y = 0$):**

$$\frac{x^2}{25} + \frac{0^2}{9} = 1 \implies x^2 = 25 \implies x = \pm 5$$

  The $x$-intercepts (major vertices) are **$(-5, 0)$** and **$(5, 0)$**.

* **$y$-intercepts (set $x = 0$):**

$$\frac{0^2}{25} + \frac{y^2}{9} = 1 \implies y^2 = 9 \implies y = \pm 3$$

  The $y$-intercepts (minor co-vertices) are **$(0, 3)$** and **$(0, -3)$**.

---

### 3. Direction of Greater Stretch and How It Is Visible in the Equation
* **Direction of stretch:** The ellipse is more stretched along the **horizontal $x$-axis** than along the vertical $y$-axis (total width $2a = 10$ along $x$, versus total height $2b = 6$ along $y$).
* **How this is visible in the equation:**
  1. **Comparison of denominators:** The denominator under $x^2$ ($25$) is strictly larger than the denominator under $y^2$ ($9$), so $a = \sqrt{25} = 5 > b = \sqrt{9} = 3$.
  2. **Geometric interpretation:** Because $x^2$ is divided by a larger number ($25$ vs. $9$), $\vert{}x\vert{}$ can reach $5$ before $\frac{x^2}{25}$ reaches $1$ (when $y = 0$), whereas $\vert{}y\vert{}$ only reaches $3$ before $\frac{y^2}{9}$ reaches $1$ (when $x = 0$).

---

### 4. Qualitative Sketch

```text
                           y
                           ^
                           | (0, 3)
                     .-----*-----.
                  .-'      |      '-.
                .'         |         '.
    (-5, 0)    |           |           |    (5, 0)
   -----*------+-----------+-----------+-------*-----> x
                '.         | (0,0)   .'
                  '-.      |      .-'
                     '-----*-----'
                           | (0, -3)
```

---

## Summary Table

| Feature | Value / Description |
| :--- | :--- |
| **Center** | $(0, 0)$ |
| **Horizontal semiaxis ($x$)** | $a = 5$ (major semiaxis) |
| **Vertical semiaxis ($y$)** | $b = 3$ (minor semiaxis) |
| **$x$-intercepts** | $(-5, 0)$ and $(5, 0)$ |
| **$y$-intercepts** | $(0, 3)$ and $(0, -3)$ |
| **More stretched axis** | Horizontal $x$-axis (since $25 > 9 \implies a = 5 > b = 3$) |
