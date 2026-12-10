# Exercise 10. A Polynomial Through Three Points

## Question
Find a polynomial $p(x) = ax^2 + bx + c$ whose graph passes through $(0, 1)$, $(1, 3)$, and $(2, 9)$. Reduce the problem to a system of equations and check the result by substituting all three points.

## Solution

### 1. Reducing to a System of Equations
Substitute each given point $(x, p(x))$ into $p(x) = ax^2 + bx + c$:

* For $(0, 1)$:
  $$a(0)^2 + b(0) + c = 1 \implies c = 1$$

* For $(1, 3)$:
  $$a(1)^2 + b(1) + c = 3 \implies a + b + c = 3$$

* For $(2, 9)$:
  $$a(2)^2 + b(2) + c = 9 \implies 4a + 2b + c = 9$$

This reduces the problem to the following system of linear equations:

$$\begin{cases}
c = 1 \\
a + b + c = 3 \\
4a + 2b + c = 9
\end{cases}$$

---

### 2. Solving the System

Substitute $c = 1$ into the second and third equations:

* From the second equation:
  $$a + b + 1 = 3 \implies a + b = 2 \quad \text{(Equation 1)}$$

* From the third equation:
  $$4a + 2b + 1 = 9 \implies 4a + 2b = 8$$
  Dividing both sides by $2$ gives:
  $$2a + b = 4 \quad \text{(Equation 2)}$$

Subtract Equation 1 from Equation 2:

$$(2a + b) - (a + b) = 4 - 2 \implies a = 2$$

Substitute $a = 2$ back into Equation 1:

$$2 + b = 2 \implies b = 0$$

Thus, the coefficients are:

$$a = 2, \qquad b = 0, \qquad c = 1$$

---

### 3. Polynomial and Verification

Substituting $a = 2$, $b = 0$, and $c = 1$ into $p(x) = ax^2 + bx + c$ gives:

$$p(x) = 2x^2 + 1$$

**Check by substituting all three points:**
* At $x = 0$: $p(0) = 2(0)^2 + 1 = 1 \implies (0, 1)$
* At $x = 1$: $p(1) = 2(1)^2 + 1 = 3 \implies (1, 3)$
* At $x = 2$: $p(2) = 2(2)^2 + 1 = 9 \implies (2, 9)$

## Conclusion
The polynomial passing through $(0, 1)$, $(1, 3)$, and $(2, 9)$ is $p(x) = 2x^2 + 1$ (with $a = 2$, $b = 0$, and $c = 1$).
