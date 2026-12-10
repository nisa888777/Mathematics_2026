# Exercise 1. Recognizing Curves from Canonical Form

## Question
Recognize the curves

$$x^2 + y^2 = 9,$$

$$\frac{x^2}{16} + \frac{y^2}{9} = 1,$$

$$y^2 = 8x,$$

$$\frac{x^2}{9} - \frac{y^2}{4} = 1.$$

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

## Solution

### 1. Curve 1: $x^2 + y^2 = 9$ (Circle)

#### A. Recognition From the Equation
* Both $x^2$ and $y^2$ appear with **equal positive coefficients** ($1$ and $1$), no $xy$ cross-term, and a positive constant $9 > 0$ on the right-hand side.
* Comparing with the canonical circle equation $x^2 + y^2 = r^2$ gives $r^2 = 9 \implies r = 3$.

#### B. Key Features
* **Curve type:** **Circle** centered at the origin.
* **Center:** $(0, 0)$.
* **Radius:** $r = 3$.
* **Axis intercepts:**
  * $x$-intercepts: $(-3, 0)$ and $(3, 0)$.
  * $y$-intercepts: $(0, 3)$ and $(0, -3)$.

#### C. Qualitative Sketch

```text
                       y
                       ^
                       | (0, 3)
                   .-''*''-.
                 .'    |    '.
                /      |      \
     (-3, 0)   |       |       |   (3, 0)
   -----*------+-------+-------+------*-----> x
                \      | (0,0) /
                 '.    |    .'
                   '-..*..-'
                       | (0, -3)
```

---

### 2. Curve 2: $\frac{x^2}{16} + \frac{y^2}{9} = 1$ (Horizontal Ellipse)

#### A. Recognition From the Equation
* Both $x^2$ and $y^2$ appear with **unequal positive coefficients** ($\frac{1}{16}$ and $\frac{1}{9}$), summed to $1$.
* Comparing with $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ gives $a^2 = 16 \implies a = 4$ and $b^2 = 9 \implies b = 3$. Because $a > b$, the ellipse is elongated horizontally along the $x$-axis.

#### B. Key Features
* **Curve type:** **Ellipse** centered at the origin, elongated along the $x$-axis.
* **Center:** $(0, 0)$.
* **Semiaxes:** Major semiaxis $a = 4$ (along $x$), minor semiaxis $b = 3$ (along $y$).
* **Vertices and co-vertices (axis intercepts):**
  * Major vertices ($x$-intercepts): $(-4, 0)$ and $(4, 0)$.
  * Minor co-vertices ($y$-intercepts): $(0, 3)$ and $(0, -3)$.
* **Foci:** $c = \sqrt{a^2 - b^2} = \sqrt{16 - 9} = \sqrt{7}$, located at $(-\sqrt{7}, 0)$ and $(\sqrt{7}, 0)$.

#### C. Qualitative Sketch

```text
                         y
                         ^
                         | (0, 3)
                    .----*----.
                 .-'     |     '-.
               .'        |        '.
   (-4, 0)    |          |          |    (4, 0)
   ----*------+----------+----------+-------*----> x
               '.        | (0,0)  .'
                 '-.     |     .-'
                    '----*----'
                         | (0, -3)
```

---

### 3. Curve 3: $y^2 = 8x$ (Parabola Opening Right)

#### A. Recognition From the Equation
* One variable ($y$) is **squared** ($y^2$) while the other variable ($x$) appears **linearly** ($8x$) with a positive coefficient $8 > 0$.
* Comparing with the canonical right-opening parabola $y^2 = 4px$ gives $4p = 8 \implies p = 2 > 0$.

#### B. Key Features
* **Curve type:** **Parabola** opening to the **right** ($x \ge 0$).
* **Vertex:** $(0, 0)$ (the unique point where the curve meets the coordinate axes).
* **Axis of symmetry:** The $x$-axis ($y = 0$).
* **Focus and directrix:** Focus at $(p, 0) = (2, 0)$; directrix is the vertical line $x = -2$.
* **Symmetric reference points:** At $x = 2$, $y^2 = 16 \implies (2, 4)$ and $(2, -4)$.

#### C. Qualitative Sketch

```text
                   y
                   ^
                   |           .-'  (2, 4)
                   |        .-'
                   |     .-'
                   |   .'
   ----------------+--*--------------------> x
                   | (0,0)
                   |   '.
                   |     '-.
                   |        '-.
                   |           '-.  (2, -4)
```

---

### 4. Curve 4: $\frac{x^2}{9} - \frac{y^2}{4} = 1$ (Horizontal Hyperbola)

#### A. Recognition From the Equation
* Both $x^2$ and $y^2$ appear with **opposite signs** ($+\frac{x^2}{9}$ and $-\frac{y^2}{4}$) equal to $1$.
* Comparing with $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ gives $a^2 = 9 \implies a = 3$ and $b^2 = 4 \implies b = 2$. Because the $x^2$ term is positive, the two branches open left and right along the $x$-axis ($\vert{}x\vert{} \ge 3$).

#### B. Key Features
* **Curve type:** **Hyperbola** with two symmetric branches opening left ($x \le -3$) and right ($x \ge 3$).
* **Center:** $(0, 0)$.
* **Transverse and conjugate semiaxes:** $a = 3$ (along $x$), $b = 2$ (along $y$).
* **Vertices ($x$-intercepts):** $(-3, 0)$ and $(3, 0)$ (no $y$-intercepts, since $x = 0 \implies -\frac{y^2}{4} = 1$ has no real solutions).
* **Foci:** $c = \sqrt{a^2 + b^2} = \sqrt{9 + 4} = \sqrt{13}$, located at $(-\sqrt{13}, 0)$ and $(\sqrt{13}, 0)$.
* **Asymptotes:** Two straight lines passing through $(0, 0)$:

$$y = \pm\frac{b}{a}x = \pm\frac{2}{3}x$$

#### C. Qualitative Sketch

```text
                         y
          asymptote      ^      asymptote
          y = -2x/3 \    |    / y = 2x/3
              \      \   |   /      /
               '.     \  |  /     .'
                 \     \ | /     /
     (-3, 0)      |     \|/     |      (3, 0)
   -----*---------+------+------+---------*-----> x
   (left branch)  |     /|\     |  (right branch)
                 /     / | \     \
               .'     /  |  \     '.
              /      /   |   \      \
                    /    |    \
```

---

## Summary Table

| Equation | Curve Type | Center / Vertex | Key Scale Parameters | Intercepts / Asymptotes |
| :--- | :--- | :--- | :--- | :--- |
| $x^2 + y^2 = 9$ | Circle | Center $(0, 0)$ | Radius $r = 3$ | $(\pm 3, 0)$, $(0, \pm 3)$ |
| $\frac{x^2}{16} + \frac{y^2}{9} = 1$ | Ellipse (horizontal) | Center $(0, 0)$ | Semiaxes $a = 4$, $b = 3$ | $(\pm 4, 0)$, $(0, \pm 3)$ |
| $y^2 = 8x$ | Parabola (opens right) | Vertex $(0, 0)$ | Focal parameter $p = 2$ | Meets axes only at $(0, 0)$ |
| $\frac{x^2}{9} - \frac{y^2}{4} = 1$ | Hyperbola (horizontal) | Center $(0, 0)$ | Semiaxes $a = 3$, $b = 2$ | Vertices $(\pm 3, 0)$; asymptotes $y = \pm\frac{2}{3}x$ |
