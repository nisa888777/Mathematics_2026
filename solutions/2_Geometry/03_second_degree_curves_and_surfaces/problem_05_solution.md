# Exercise 5. Hyperbola and Asymptotes

## Question
For

$$\frac{x^2}{16} - \frac{y^2}{9} = 1,$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

### 1. Intercepts With the $x$-Axis
Compare the given equation with the canonical horizontal hyperbola centered at $(0, 0)$:

$$\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$$

Here $a^2 = 16 \implies a = 4$ and $b^2 = 9 \implies b = 3$.

To find the $x$-intercepts, set $y = 0$:

$$\frac{x^2}{16} - \frac{0^2}{9} = 1 \implies x^2 = 16 \implies x = \pm 4$$

* **$x$-intercepts (vertices):** **$(-4, 0)$** and **$(4, 0)$**.
* **Domain restriction:** Because $\frac{x^2}{16} = 1 + \frac{y^2}{9} \ge 1$, we have $x^2 \ge 16$, so the two branches lie strictly in the regions **$x \le -4$** (left branch) and **$x \ge 4$** (right branch), with no points in the strip $-4 < x < 4$ (and therefore no $y$-intercepts).

---

### 2. Equations of the Asymptotes
Replace the constant $1$ on the right-hand side with $0$ (or apply $y = \pm\frac{b}{a}x$):

$$\frac{x^2}{16} - \frac{y^2}{9} = 0 \implies \frac{y^2}{9} = \frac{x^2}{16} \implies y^2 = \frac{9}{16}x^2$$

Taking square roots gives the two asymptote lines passing through the center $(0, 0)$:

$$y = \frac{3}{4}x \quad \text{and} \quad y = -\frac{3}{4}x$$

---

### 3. Why the Asymptotes Describe the Behavior Far From the Center
Solve $\frac{x^2}{16} - \frac{y^2}{9} = 1$ explicitly for $y$ when $\vert{}x\vert{} \ge 4$:

$$\frac{y^2}{9} = \frac{x^2}{16} - 1 = \frac{x^2}{16}\left(1 - \frac{16}{x^2}\right)$$

$$y = \pm\frac{3}{4}\vert{}x\vert{}\sqrt{1 - \frac{16}{x^2}}$$

As $\vert{}x\vert{} \to \infty$ (far from the center `(0, 0)`):
1. The ratio $\frac{16}{x^2} \to 0$, so $\sqrt{1 - \frac{16}{x^2}} \to 1$.
2. Even more precisely, taking the difference between the curve and the line $y = \pm\frac{3}{4}x$ in the first quadrant ($x \ge 4$, $y \ge 0$):

$$\frac{3}{4}x - y = \frac{3}{4}\left(x - \sqrt{x^2 - 16}\right) = \frac{3}{4}\cdot\frac{16}{x + \sqrt{x^2 - 16}} = \frac{12}{x + \sqrt{x^2 - 16}} \xrightarrow{x \to \infty} 0$$

Thus, the vertical distance between the hyperbola branches and the straight lines $y = \pm\frac{3}{4}x$ shrinks to $0$ as $\vert{}x\vert{} \to \infty$, meaning the hyperbola approaches its asymptotes arbitrarily closely far from the origin (while always remaining strictly inside the wedge $\vert{}y\vert{} < \frac{3}{4}\vert{}x\vert{}$).

---

### 4. Qualitative Sketch

```text
                           y
         asymptote         ^         asymptote
         y = -3x/4   \     |     /   y = 3x/4
           \          \    |    /          /
            '.         \   |   /         .'
              \         \  |  /         /
               '.        \ | /        .'
       (-4, 0)   |        \|/        |   (4, 0)
   -------*------+---------+---------+------*-------> x
    left branch  |        /|\        |  right branch
     (x <= -4)  /        / | \        \  (x >= 4)
              .'        /  |  \        '.
             /         /   |   \         \
            .'        /    |    \        '.
           /         /     |     \         \
```

> **Sketch guide:** The straight diagonal lines `\` and `/` meeting at `(0, 0)` are the asymptotes $y = \pm\frac{3}{4}x$, while the two outer curved arcs passing through the vertices `(-4, 0)` and `(4, 0)` in $x \le -4$ and $x \ge 4$ are the hyperbola branches bending outward toward those asymptotes.

---

## Summary Table

| Feature | Value / Description |
| :--- | :--- |
| **Center** | $(0, 0)$ |
| **Semiaxes** | $a = 4$ (transverse, along $x$), $b = 3$ (conjugate, along $y$) |
| **$x$-intercepts (vertices)** | $(-4, 0)$ and $(4, 0)$ |
| **Regions of branches** | $x \le -4$ (left branch) and $x \ge 4$ (right branch) |
| **Asymptotes** | $y = \frac{3}{4}x$ and $y = -\frac{3}{4}x$ |
