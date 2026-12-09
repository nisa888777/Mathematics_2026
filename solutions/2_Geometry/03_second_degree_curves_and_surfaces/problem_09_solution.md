# Exercise 9. Ellipsoid and Its Cross-Sections

## Question
Consider

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{z^2}{16} = 1.
$$

Give the semiaxis lengths, describe the cross-section $z = 0$, and explain how the cross-sections $z = c$ change for $|c| < 4$.

## Solution

### 1. Semiaxis Lengths
Compare the given surface equation with the canonical equation of an ellipsoid centered at the origin $(0, 0, 0)$:

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c_{\text{axis}}^2} = 1
$$

Matching the denominators gives the three semiaxis lengths:

* **Semiaxis along the $x$-axis:**

$$
a^2 = 9 \implies a = \sqrt{9} = 3
$$

* **Semiaxis along the $y$-axis:**

$$
b^2 = 4 \implies b = \sqrt{4} = 2
$$

* **Semiaxis along the $z$-axis:**

$$
c_{\text{axis}}^2 = 16 \implies c_{\text{axis}} = \sqrt{16} = 4
$$

Because $c_{\text{axis}} = 4$ is the largest semiaxis, the ellipsoid is longest along the **$z$-axis** (spanning $z \in [-4, 4]$, $x \in [-3, 3]$, and $y \in [-2, 2]$).

---

### 2. Cross-Section at $z = 0$
Substitute $z = 0$ into the ellipsoid equation:

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{0^2}{16} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1
$$

* **Shape:** In the $xy$-plane ($z = 0$), this is an **ellipse centered at $(0, 0, 0)$**.
* **Dimensions:** Horizontal semiaxis $a_0 = 3$ along the $x$-axis with intercepts at $(3, 0, 0)$ and $(-3, 0, 0)$, and vertical semiaxis $b_0 = 2$ along the $y$-axis with intercepts at $(0, 2, 0)$ and $(0, -2, 0)$.
* **Role in the ellipsoid:** Because $z = 0$ passes right through the center, it gives the **largest** horizontal elliptical cross-section of the ellipsoid.

---

### 3. How the Cross-Sections $z = c$ Change for $|c| < 4$
Substitute $z = c$ (with $|c| < 4$, so $c^2 < 16$ and $1 - \frac{c^2}{16} > 0$) into the surface equation:

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{c^2}{16} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16} = \frac{16 - c^2}{16}
$$

Divide both sides by $1 - \frac{c^2}{16} > 0$ to write the cross-section in canonical ellipse form:

$$
\frac{x^2}{\left(3\sqrt{1 - \frac{c^2}{16}}\right)^2} + \frac{y^2}{\left(2\sqrt{1 - \frac{c^2}{16}}\right)^2} = 1
$$

Let $s(c) = \sqrt{1 - \frac{c^2}{16}}$ be the common scaling factor for both semiaxes:

* **Semiaxis along $x$:** $a(c) = 3\sqrt{1 - \frac{c^2}{16}}$
* **Semiaxis along $y$:** $b(c) = 2\sqrt{1 - \frac{c^2}{16}}$

From these expressions, the cross-sections for $|c| < 4$ behave as follows:

1. **Every cross-section is a similar ellipse:** For every $|c| < 4$, the intersection with the plane $z = c$ is an ellipse centered at $(0, 0, c)$ with the **same aspect ratio** $\frac{a(c)}{b(c)} = \frac{3}{2}$ as the central ellipse at $z = 0$.
2. **Maximum size at $c = 0$ and shrinking as $|c|$ increases:** As $|c|$ increases from $0$ toward $4$, $\frac{c^2}{16}$ increases toward $1$, so $s(c) = \sqrt{1 - \frac{c^2}{16}}$ decreases strictly from $1$ down toward $0$. Thus, both $a(c)$ and $b(c)$ shrink smoothly as the plane moves away from $z = 0$ toward the top ($z = 4$) or bottom ($z = -4$).
3. **Symmetry in $\pm c$:** Because $(-c)^2 = c^2$, the cross-sections at $z = c$ and $z = -c$ are congruent ellipses of identical size.
4. **Boundary behavior ($|c| \to 4^-$):** As $|c| \to 4^-$, $s(c) \to 0^+$ and the ellipse contracts to a single point: $(0, 0, 4)$ when $c = 4$, or $(0, 0, -4)$ when $c = -4$. (For $|c| > 4$, $1 - \frac{c^2}{16} < 0$, so there is no real cross-section.)

---

## Conclusion

* **Semiaxis lengths:** $a = 3$ (along $x$), $b = 2$ (along $y$), and $c_{\text{axis}} = 4$ (along $z$).
* **Cross-section at $z = 0$:** The ellipse $\frac{x^2}{9} + \frac{y^2}{4} = 1$ with semiaxes $3$ and $2$.
* **Behavior for $|c| < 4$:** Each plane $z = c$ cuts the ellipsoid in a similar ellipse $\frac{x^2}{a(c)^2} + \frac{y^2}{b(c)^2} = 1$ with $a(c) = 3\sqrt{1 - \frac{c^2}{16}}$ and $b(c) = 2\sqrt{1 - \frac{c^2}{16}}$, which has maximum size at $c = 0$, matches for $\pm c$, and shrinks to a point as $|c| \to 4$.
