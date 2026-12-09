# Exercise 12. Recognizing a Surface from Cross-Sections

## Question
A certain surface has the following properties:

* the cross-section $z = 0$ is a point,
* for $z > 0$, the cross-sections $z = \text{const}$ are circles with increasing radius,
* vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

### 1. Proposed Equation
A simple and canonical equation satisfying all three conditions is the circular paraboloid:

$$
z = x^2 + y^2
$$

> **Generalization note:** Any equation of the form $z = k(x^2 + y^2)$ with $k > 0$ satisfies all three properties, and setting $k = 1$ gives the simplest standard form.

---

### 2. Justification of Each Property

#### Property 1: The Cross-Section $z = 0$ Is a Point
Substitute $z = 0$ into $z = x^2 + y^2$:

$$
x^2 + y^2 = 0
$$

Since $x^2 \ge 0$ and $y^2 \ge 0$ for all real $x, y \in \mathbb{R}$, their sum equals $0$ if and only if both $x = 0$ and $y = 0$. Thus, the cross-section at $z = 0$ is the single point **$(0, 0, 0)$**.

#### Property 2: For $z > 0$, Cross-Sections $z = c$ Are Circles With Increasing Radius
Let $z = c$ with $c > 0$:

$$
x^2 + y^2 = c
$$

* In each horizontal plane $z = c$ ($c > 0$), this is a **circle** centered on the $Oz$ axis at $(0, 0, c)$ with radius:

$$
r(c) = \sqrt{c}
$$

* Because $\frac{dr}{dc} = \frac{1}{2\sqrt{c}} > 0$ (or simply because $0 < c_1 < c_2 \implies \sqrt{c_1} < \sqrt{c_2}$), the radius $r(c) = \sqrt{c}$ **strictly increases** as $c$ increases for $z > 0$.

#### Property 3: Vertical Cross-Sections Through the $Oz$ Axis Are Parabolas
Any vertical plane passing through the $Oz$ axis can be parameterized by a fixed angle $\theta \in [0, 2\pi)$ using polar coordinates in the $xy$-plane:

$$
x = \rho\cos\theta, \qquad y = \rho\sin\theta, \qquad \rho \in \mathbb{R}
$$

Substituting these into $z = x^2 + y^2$ gives:

$$
z = \rho^2\cos^2\theta + \rho^2\sin^2\theta = \rho^2(\cos^2\theta + \sin^2\theta) = \rho^2
$$

In this vertical plane (with signed radial coordinate $\rho$ along the horizontal direction and $z$ along the vertical axis), the intersection has the equation **$z = \rho^2$**, which is a **parabola** opening upward with vertex at the origin. (In particular, for $\theta = 0$ we get $z = x^2$, and for $\theta = \frac{\pi}{2}$ we get $z = y^2$.)

---

### 3. Qualitative Sketch

```text
               z
               ^
               |   .           .
               |    \         /
               |     `-.___.-'   circle at z = c > 0, radius r = sqrt(c)
               |      /     \
               |     /       \
               |    /         \
               +---/-----------+---> y
                  / *(0,0,0)    \   (single point at z = 0;
                 /               \   parabolic profile in vertical planes)
                v
               x
```

---

## Conclusion

* **Proposed equation:** $z = x^2 + y^2$.
* **Cross-section at $z = 0$:** Gives $x^2 + y^2 = 0$, which holds only at the single point $(0, 0, 0)$.
* **Horizontal sections ($z = c > 0$):** Give $x^2 + y^2 = c$, representing circles of radius $r(c) = \sqrt{c}$ that increase with $c$.
* **Vertical sections through $Oz$:** Give $z = \rho^2$ (with $x = \rho\cos\theta$, $y = \rho\sin\theta$), which are parabolas in every vertical plane through the $z$-axis.
