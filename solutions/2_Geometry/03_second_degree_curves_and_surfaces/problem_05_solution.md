# Exercise 5. Hyperbola and Asymptotes

## Question
For

$$\frac{x^2}{16} - \frac{y^2}{9} = 1,$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

### 1. Intercepts With the $x$-Axis
Compare the given equation with the standard canonical equation of a horizontal hyperbola centered at $(0, 0)$:

$$\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$$

Here $a^2 = 16 \implies a = 4$ and $b^2 = 9 \implies b = 3$.

To find the $x$-intercepts (the vertices of the hyperbola), set $y = 0$:

$$\frac{x^2}{16} - \frac{0^2}{9} = 1 \implies \frac{x^2}{16} = 1 \implies x^2 = 16 \implies x = \pm 4$$

* **$x$-intercepts (vertices):** **$(4, 0)$** and **$(-4, 0)$**.
* **$y$-intercept check:** Setting $x = 0$ gives $-\frac{y^2}{9} = 1$, which has no real solution, so the curve does not intersect the $y$-axis and consists of two separate branches in the regions $x \le -4$ and $x \ge 4$.

---

### 2. Equations of the Asymptotes
Replacing the constant $1$ on the right-hand side with $0$ gives the degenerate pair of asymptote lines:

$$\frac{x^2}{16} - \frac{y^2}{9} = 0 \iff \left(\frac{x}{4} - \frac{y}{3}\right)\left(\frac{x}{4} + \frac{y}{3}\right) = 0$$

Solving for $y$ yields the two **asymptotes**:

$$y = \frac{3}{4}x \qquad \text{and} \qquad y = -\frac{3}{4}x$$

> **Central box guide:** Both asymptotes are the extended diagonals of the central rectangle bounded by $x = \pm 4$ and $y = \pm 3$.

---

### 3. Why the Asymptotes Describe Behavior Far From the Center
Solve the hyperbola equation explicitly for $y$ in terms of $x$ (for $\vert{}x\vert{} \ge 4$):

$$\frac{y^2}{9} = \frac{x^2}{16} - 1 \implies y = \pm \frac{3}{4}\sqrt{x^2 - 16} = \pm \frac{3}{4}\vert{}x\vert{}\sqrt{1 - \frac{16}{x^2}}$$

As the point moves **far from the center** ($\vert{}x\vert{} \to \infty$):

1. **Vanishing constant term:** In $\frac{x^2}{16} - \frac{y^2}{9} = 1$, the terms $\frac{x^2}{16}$ and $\frac{y^2}{9}$ grow arbitrarily large, while the constant $1$ becomes negligible in comparison, so $\frac{x^2}{16} - \frac{y^2}{9} \approx 0$.
2. **Convergence of the vertical gap:** Since $\frac{16}{x^2} \to 0$ as $\vert{}x\vert{} \to \infty$, we have $\sqrt{1 - \frac{16}{x^2}} \to 1$. Even more precisely, the vertical distance between a branch of the hyperbola and its corresponding asymptote is:

$$\left\vert{}\frac{3}{4}\vert{}x\vert{} - \frac{3}{4}\sqrt{x^2 - 16}\right\vert{} = \frac{3}{4}\left(\vert{}x\vert{} - \sqrt{x^2 - 16}\right) = \frac{3}{4} \cdot \frac{16}{\vert{}x\vert{} + \sqrt{x^2 - 16}} = \frac{12}{\vert{}x\vert{} + \sqrt{x^2 - 16}} \xrightarrow{\vert{}x\vert{} \to \infty} 0$$

Because this vertical separation shrinks to $0$ like $\frac{6}{\vert{}x\vert{}}$, the hyperbola approaches the straight lines $y = \pm\frac{3}{4}x$ arbitrarily closely at large distances from the origin.

---

### 4. Sketch
The two branches start vertically at the vertices $(-4, 0)$ and $(4, 0)$ and hug the dashed asymptotes $y = \pm\frac{3}{4}x$ as $\vert{}x\vert{}$ increases:

```text
               y
         \     ^     /   y = (3/4)x
          \    |    /
           \   |   /
    (-4, 0) \  |  / (4, 0)
  -----------+---+-----------> x
            /  |  \
           /   |   \
          /    |    \
         /     |     \   y = -(3/4)x
```

---

## Conclusion

* **$x$-intercepts (vertices):** $(-4, 0)$ and $(4, 0)$ (no $y$-intercepts).
* **Asymptotes:** $y = \frac{3}{4}x$ and $y = -\frac{3}{4}x$.
* **Far-field behavior:** Far from the origin ($|x| \to \infty$), the constant $1$ in $\frac{x^2}{16} - \frac{y^2}{9} = 1$ becomes negligible relative to $\frac{x^2}{16}$ and $\frac{y^2}{9}$, and the vertical distance $\frac{12}{|x| + \sqrt{x^2 - 16}}$ to the lines $y = \pm\frac{3}{4}x$ approaches $0$.
