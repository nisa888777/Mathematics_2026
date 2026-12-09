# Exercise 15. Recognition and Sketch Without a Given Name

## Question
Consider the two equations:

$$4x^2 + 9y^2 - 8x + 36y + 4 = 0,$$

$$4x^2 + y^2 = z^2.$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z = c$ and the cross-sections by the planes $x = 0$ and $y = 0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Solution

### 1. First Equation: $4x^2 + 9y^2 - 8x + 36y + 4 = 0$

#### A. Reduction to Canonical Form
Group the $x$-terms and $y$-terms, move the constant term to the right-hand side, and factor out $4$ and $9$:

$$4(x^2 - 2x) + 9(y^2 + 4y) = -4$$

Complete the square inside each set of parentheses:
* For $x^2 - 2x$: $\left(\frac{-2}{2}\right)^2 = (-1)^2 = 1$ (adds $4 \cdot 1 = 4$ to the right-hand side).
* For $y^2 + 4y$: $\left(\frac{4}{2}\right)^2 = 2^2 = 4$ (adds $9 \cdot 4 = 36$ to the right-hand side).

$$4(x^2 - 2x + 1) + 9(y^2 + 4y + 4) = -4 + 4 + 36$$

$$4(x - 1)^2 + 9(y + 2)^2 = 36$$

Divide both sides by $36$ to get the canonical form:

$$\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1$$

#### B. Curve Recognition and Key Features
* **Curve type:** **Shifted ellipse** in the $xy$-plane.
* **Center:** $C = (1, -2)$.
* **Semiaxis lengths:**
  * Along $x$: $a^2 = 9 \implies a = 3$ (major semiaxis).
  * Along $y$: $b^2 = 4 \implies b = 2$ (minor semiaxis).
* **Major and minor axes:** Because $a = 3 > b = 2$, the major axis is **horizontal** along the line $y = -2$ (length $2a = 6$), and the minor axis is **vertical** along the line $x = 1$ (length $2b = 4$).
* **Vertices and co-vertices:**
  * Major vertices (at distance $a = 3$ left and right of $(1, -2)$): $(4, -2)$ and $(-2, -2)$.
  * Minor co-vertices (at distance $b = 2$ up and down from $(1, -2)$): $(1, 0)$ and $(1, -4)$.

#### C. Qualitative Sketch of the Shifted Ellipse

```text
               y
               ^
               |         (1, 0)
               |           *
               |        .-' '-.
   (-2, -2)    |      .'       '.     (4, -2)
   ---*--------+-----*----*------*------> x
               |      '.  |  (1,-2)
               |        '-.|.-'
               |           *
               |         (1, -4)
```

---

### 2. Second Equation: $4x^2 + y^2 = z^2$

#### A. Cross-Sections and Axis Scales
* **Horizontal cross-sections $z = c$:**
  Substitute $z = c$ into the equation:

$$4x^2 + y^2 = c^2$$

  * For $c = 0$: $4x^2 + y^2 = 0 \implies (x, y) = (0, 0)$, giving the **single point** $(0, 0, 0)$.
  * For $c \neq 0$: Divide by $c^2$ to write in canonical ellipse form:

$$\frac{x^2}{\left(\frac{\vert{}c\vert{}}{2}\right)^2} + \frac{y^2}{c^2} = 1$$

    Each slice at height $z = c$ is an **ellipse** centered at $(0, 0, c)$ with semiaxes:

$$a(c) = \frac{\vert{}c\vert{}}{2} \quad (\text{along } x), \qquad b(c) = \vert{}c\vert{} \quad (\text{along } y)$$

    **Scale difference:** Since $b(c) = 2a(c)$, every elliptical cross-section has **twice the semiaxis along $y$ as along $x$** (elongated along the $y$-direction, with aspect ratio $2 : 1$ in $y$ vs. $x$). Both semiaxes grow linearly with $\vert{}c\vert{}$.

* **Vertical cross-section $x = 0$ ($yz$-plane):**
  Substitute $x = 0$:

$$y^2 = z^2 \implies y = z \quad \text{and} \quad y = -z$$

  This gives **two intersecting straight lines** through $(0, 0, 0)$ in the $yz$-plane at slopes $\pm 1$ (angles $\pm 45^\circ$ from the $z$-axis).

* **Vertical cross-section $y = 0$ ($xz$-plane):**
  Substitute $y = 0$:

$$4x^2 = z^2 \implies \vert{}z\vert{} = 2\vert{}x\vert{} \implies z = 2x \quad \text{and} \quad z = -2x$$

  This gives **two intersecting straight lines** through $(0, 0, 0)$ in the $xz$-plane with steeper slopes $\pm 2$ (because the coefficient $4$ on $x^2$ compresses the horizontal scale along $x$ by a factor of $2$ relative to $y$).

#### B. Identification of the Surface
Because horizontal slices $z = c$ ($c \neq 0$) are **ellipses** with semiaxes proportional to $\vert{}c\vert{}$ (shrinking to a point $(0, 0, 0)$ at $z = 0$) and vertical sections through the $z$-axis are **pairs of intersecting lines**, the surface is an **elliptic cone** with vertex at the origin $(0, 0, 0)$ and axis of symmetry along the **$z$-axis**, wider along $y$ than along $x$.

#### C. Qualitative Sketches of the Surface

```text
   In yz-plane (x = 0, slope +-1)      In xz-plane (y = 0, slope +-2)
               z                                   z
               ^                                   ^
               |   \           /                   |    \         /
               |    \         /                    |     \       /
               |     \       /                     |      \     /
               +------\-----/---> y                +-------\---/---> x
               |       \   /                       |        \ /
               |        \ /                        |         X
               |         X                         |        / \
               |        / \                        |       /   \
               |       /   \                       |      /     \
```

---

## Conclusion

* **First equation ($4x^2 + 9y^2 - 8x + 36y + 4 = 0$):** Canonical form is $\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1$, an ellipse centered at $(1, -2)$ with semiaxes $a = 3$ (horizontal) and $b = 2$ (vertical), vertices at $(4, -2)$ and $(-2, -2)$, and co-vertices at $(1, 0)$ and $(1, -4)$.
* **Second equation ($4x^2 + y^2 = z^2$):** Horizontal slices $z = c$ ($c \neq 0$) are ellipses $\frac{x^2}{(|c|/2)^2} + \frac{y^2}{c^2} = 1$ (twice as wide along $y$ as along $x$, and a single point at $z = 0$), while $x = 0$ gives $y = \pm z$ and $y = 0$ gives $z = \pm 2x$; this identifies an **elliptic cone** centered on the $z$-axis with vertex at $(0, 0, 0)$.
