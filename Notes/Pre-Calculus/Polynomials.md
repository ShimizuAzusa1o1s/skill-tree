---
order: 2
status: done
prereq:
  - "[[Functions]]"
sources:
  - "[[precalc_ch02_polynomials.pdf]]"
publish: true
---

**Source Slide: [[precalc_ch02_polynomials.pdf]]**

> [!info] How to Read This Note
> Slide quotes follow the PDF++ palette.
> - <span style="color:#086ddd">■</span> **Idea / Definition:** `note` (blue)
> - <span style="color:#bb61e5">■</span> **Solution / Key Idea:** `important` (purple)
> - <span style="color:#ea5252">■</span> **Issue / Limitation:** `red` (red)
> - <span style="color:#ffd000">■</span> **Fact / Result:** `yellow` (yellow)
>
> Each quote links to the exact highlighted range in its source. Teal Supplement blocks hold content outside the course material.

---

This note builds the graph of a polynomial step by step, starting from the general form in [[Functions#2.1 Polynomial Functions]].

$$f(x) = a_n x^n + a_{n-1} x^{n-1} + \cdots + a_1 x + a_0, \qquad a_0, \dots, a_n \in \mathbb{R},\ a_n \neq 0$$

# 1. Linear Functions

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=1&selection=62,5,77,16&color=note|precalc_ch02_polynomials, p.1]]
> > *Polynomials with degree one, $f(x) = ax + b$, are also called **linear functions**.*

## 1.1 Slope and Intercept

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=1&selection=228,0,310,1&color=note|precalc_ch02_polynomials, p.1]]
> > *Consider two points on the graph of $f(x)$, say, $(x_1, f(x_1))$ and $(x_2, f(x_2))$. Then $x_2 - x_1$ is the difference of their $x$ coordinates, which is denoted by $\Delta x$. And $f(x_2) - f(x_1)$ is the difference of their $y$ coordinates, which is denoted by $\Delta y$.*

The ratio of $\Delta y$ to $\Delta x$ is the same for any two points, so the graph is a straight line.

$$\frac{\Delta y}{\Delta x} = \frac{(ax_2 + b) - (ax_1 + b)}{x_2 - x_1} = a$$

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=1&selection=332,0,372,52&color=important|precalc_ch02_polynomials, p.1]]
> > *Imagine that we are moving along the graph $y = f(x) = ax + b$. When we have $\Delta x$ horizontal displacement, the vertical displacement is always $\Delta y = a \cdot \Delta x$. This means that the **steepness** of the graph is the same everywhere.*

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=2&selection=6,0,33,1&color=note|precalc_ch02_polynomials, p.2]]
> > *Since the value $a = \Delta y / \Delta x$ describes the steepness of this line, we call it the **slope** of the line $y = ax + b$.*

> [!PDF|yellow] [[precalc_ch02_polynomials.pdf#page=2&selection=62,0,118,19&color=yellow|precalc_ch02_polynomials, p.2]]
> > - *If $a > 0$, $y = ax + b$ is **uphill**, and $y$ increases when $x$ increases.*
> > - *If $a < 0$, $y = ax + b$ is **downhill**, and $y$ decreases when $x$ increases.*
> > - *Larger $|a|$ gives a steeper line.*

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=2&selection=37,10,60,34&color=note|precalc_ch02_polynomials, p.2]]
> > *Vectors connecting any two points on the line $y = ax + b$ are parallel to $(1, a)$. Thus, we say that $(1, a)$ is a **direction vector** of the line.*

The constant $b$ is a vertical translation, as in [[Functions#4.1 Translations]].

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=2&selection=211,7,271,1&color=important|precalc_ch02_polynomials, p.2]]
> > - *If $b > 0$, we shift the line $y = ax$ upward by $b$ units and obtain the line $y = ax + b$.*
> > - *If $b < 0$, we shift the line $y = ax$ downward by $|b|$ units and obtain the line $y = ax + b$.*

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=2&selection=295,5,318,11&color=note|precalc_ch02_polynomials, p.2]]
> > *The line $y = ax + b$ passes the point $(0, b)$. Hence $b$ is called the **$y$ intercept** of the line.*

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=2&selection=446,0,472,10&color=important|precalc_ch02_polynomials, p.2]]
> > *The graph of a linear function $f(x) = ax + b$ is a line with slope $a$ and $b$ as its $y$ intercept.*

## 1.2 Equations of Lines

| Given                                             | Form          | Equation                                         |
| ------------------------------------------------- | ------------- | ------------------------------------------------ |
| Slope $m$, point $(x_0, y_0)$                     | Point-slope   | $y = y_0 + m(x - x_0)$                           |
| Points $(x_1, y_1)$, $(x_2, y_2)$, $x_1 \neq x_2$ | Two-point     | $y = y_1 + \frac{y_2 - y_1}{x_2 - x_1}(x - x_1)$ |
| Normal vector $(A, B)$, point $(x_0, y_0)$        | Point-normal  | $A(x - x_0) + B(y - y_0) = 0$                    |
| Points $(x_1, y_1)$, $(x_1, y_2)$                 | Vertical line | $x = x_1$                                        |

### Point-Slope Form

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=3&selection=26,0,39,11&color=note|precalc_ch02_polynomials, p.3]]
> > *If the slope, $m$, and a point on the line, $(x_0, y_0)$, are given, then the line is uniquely determined.*

Any other point $(x, y)$ on the line satisfies:
$$
\frac{y - y_0}{x - x_0} = m
$$
Multiplying by $x - x_0$ gives the equation.

### Two-Point Form

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=3&selection=346,0,423,1&color=important|precalc_ch02_polynomials, p.3]]
> > *A line can be determined by any two points on it, say, $(x_1, y_1)$ and $(x_2, y_2)$. From these two points, we can derive the slope of the line, which is $\Delta y / \Delta x = (y_2 - y_1)/(x_2 - x_1)$. Thus, the line passes the point $(x_1, y_1)$ with slope $(y_2 - y_1)/(x_2 - x_1)$.*

This is the point-slope form with a computed slope, so it fails when $x_1 = x_2$.

> [!PDF|red] [[precalc_ch02_polynomials.pdf#page=4&selection=110,0,192,1&color=red|precalc_ch02_polynomials, p.4]]
> > *If a line passes two points $(x_1, y_1)$ and $(x_2, y_2)$ with the same $x$ coordinates, i.e., $x_1 = x_2$, then the two-point equation $y = y_1 + \frac{y_2 - y_1}{x_2 - x_1}(x - x_1)$ makes no sense, since the denominator $x_2 - x_1$ is $0$.*

> [!PDF|yellow] [[precalc_ch02_polynomials.pdf#page=4&selection=194,0,244,1&color=yellow|precalc_ch02_polynomials, p.4]]
> > *This is the only case in which a line is not the graph of a linear function. In fact, the line containing points $(x_1, y_1)$ and $(x_1, y_2)$ is **vertical** with fixed $x$ coordinate, and hence its equation is $x = x_1$.*

> [!PDF|red] [[precalc_ch02_polynomials.pdf#page=4&selection=252,6,263,1&color=red|precalc_ch02_polynomials, p.4]]
> > *It is impossible to compute the slope of a vertical line, since $\Delta x = 0$ for any two points on the line. We say that its slope is **infinity**, which is denoted by $\infty$.*

### Point-Normal Form

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=4&selection=326,0,349,23&color=note|precalc_ch02_polynomials, p.4]]
> > *Sometimes we are given a normal vector, $\mathbf{n} = (a, b)$, and a point, $(x_0, y_0)$, of a line. The normal vector $\mathbf{n}$ has the property that it is perpendicular to any vector connecting two points on the line.*

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=4&selection=351,6,422,1&color=important|precalc_ch02_polynomials, p.4]]
> > *If $(x, y)$ is a point on the line, then $\mathbf{n} = (a, b)$ is normal to the vector $(x - x_0, y - y_0)$. This means that $\mathbf{n} \cdot (x - x_0, y - y_0) = a(x - x_0) + b(y - y_0) = 0$.*

This form never divides, so it also covers vertical lines.

> [!tip] Read the Normal Vector
> The line $Ax + By = C$ has the normal vector $(A, B)$.

## 1.3 Orthogonal Lines

*Orthogonal* lines meet at a right angle.

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=5&selection=456,0,500,1&color=important|precalc_ch02_polynomials, p.5]]
> > *Lines $y = m_1 x + b_1$ and $y = m_2 x + b_2$ are orthogonal if and only if $m_1 \cdot m_2 = -1$.*

> [!note] Proof
> The two lines have the direction vectors $(1, m_1)$ and $(1, m_2)$, which are perpendicular exactly when their inner product is $0$.
> $$(1, m_1) \cdot (1, m_2) = 1 + m_1 m_2 = 0 \iff m_1 m_2 = -1$$

---
# 2. Quadratic Functions

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=6&selection=45,25,70,19&color=note|precalc_ch02_polynomials, p.6]]
> > *Polynomials with degree 2, $f(x) = ax^2 + bx + c$, are also called **quadratic functions**.*

Here, $a, b, c \in \mathbb{R}$ and $a \neq 0$. Both the turning point and the roots of $f$ can be found by **completing the square**.

## 2.1 Parabola and Vertex Form

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=6&selection=179,32,239,6&color=note|precalc_ch02_polynomials, p.6]]
> > *For $a > 0$, $f(x) = ax^2 \geq 0$, and $f$ obtains its minimum value $0$ at $x = 0$. Thus $(0, 0)$ is the lowest point and the **vertex** of the graph. Moreover, the curve $y = f(x) = ax^2$ is symmetric with respect to the $y$-axis.*

> [!PDF|yellow] [[precalc_ch02_polynomials.pdf#page=6&selection=264,22,317,10&color=yellow|precalc_ch02_polynomials, p.6]]
> > *For $a < 0$, the graph of $f(x) = ax^2$ is below the $x$-axis, symmetric with respect to the $y$-axis, and with the vertex (the highest point) at $(0, 0)$. For larger $|a|$, the graph is steeper with a narrower opening, because $|f(x)|$ grows faster as $|x|$ increases.*

The curve is an *open upward parabola* for $a > 0$ and an *open downward parabola* for $a < 0$.

Every other parabola is a translation of $y = ax^2$ and can be written in the *vertex form* $f(x) = a(x - h)^2 + k$, with $h, k \in \mathbb{R}$.

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=6&selection=349,15,429,1&color=important|precalc_ch02_polynomials, p.6]]
> > *If both $h, k$ are positive, the graph of $f(x) = a(x - h)^2 + k$ is obtained by shifting the graph of $ax^2$ horizontally $h$ units to the right and then vertically $k$ units upward. Thus the curve $y = a(x - h)^2 + k$ has the vertex $(h, k)$ and is symmetric with respect to the line $x = h$.*

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=6&selection=429,13,479,12&color=note|precalc_ch02_polynomials, p.6]]
> > *If $h < 0$ and $k > 0$, the graph of $f(x) = a(x - h)^2 + k$ is obtained by shifting the graph of $ax^2$ horizontally $|h|$ units to the left and then vertically $k$ units upward.*

In the same way, $k < 0$ shifts the graph down by $|k|$ units, so the vertex is always $(h, k)$.

## 2.2 Completing the Square

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=7&selection=310,19,314,22&color=important|precalc_ch02_polynomials, p.7]]
> > *Every quadratic function can be converted into the vertex form by a method called **Completing the Square**.*

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=8&selection=57,0,310,1&color=important|precalc_ch02_polynomials, p.8]]
> > 1. *Factor out the coefficient $a$ of the quadratic function $ax^2 + bx + c$.*
> > 2. *Write the monic quadratic function $x^2 + \frac{b}{a}x + \frac{c}{a}$ as the sum of $\left(x + \frac{b}{2a}\right)^2$ and the constant $\frac{c}{a} - \left(\frac{b}{2a}\right)^2$. It is convenient to memorize that the constant term inside the square, $\frac{b}{2a}$, is **half of the coefficient** of $x$, $\frac{b}{a}$.*
> > 3. *Multiply the result from Step 2 with $a$.*

*Monic* means that the coefficient of the highest power is $1$.

$$\begin{aligned}
ax^2 + bx + c &= a\left[x^2 + \frac{b}{a}x + \frac{c}{a}\right] && \text{factor out } a \\
&= a\left[\left(x + \frac{b}{2a}\right)^2 + \frac{c}{a} - \left(\frac{b}{2a}\right)^2\right] && \text{complete the square} \\
&= a\Big(x - \underbrace{\left(-\frac{b}{2a}\right)}_{h}\Big)^2 + \underbrace{\frac{4ac - b^2}{4a}}_{k} && \text{multiply by } a
\end{aligned}$$

> [!example] Two Conversions
>
> | Step | $2x^2 - 8x + 5$ | $-x^2 + 3x + 1$ |
> |---|---|---|
> | 1 | $2\left[x^2 - 4x + \frac{5}{2}\right]$ | $-\left[x^2 - 3x - 1\right]$ |
> | 2 | $2\left[(x - 2)^2 + \frac{5}{2} - 4\right]$ | $-\left[\left(x - \frac{3}{2}\right)^2 - 1 - \frac{9}{4}\right]$ |
> | 3 | $2(x - 2)^2 - 3$ | $-\left(x - \frac{3}{2}\right)^2 + \frac{13}{4}$ |
> | Vertex | $(2, -3)$, lowest | $\left(\frac{3}{2}, \frac{13}{4}\right)$, highest |

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=9&selection=232,2,309,47&color=important|precalc_ch02_polynomials, p.9]]
> > *The graph of $f(x) = ax^2 + bx + c$, $a \neq 0$, has the following properties.*
> > 1. *The graph is a translation of the parabola $y = ax^2$. If $a > 0$, it is an open upward parabola. If $a < 0$, it is open downward. For larger $|a|$, the opening of the graph is narrower.*
> > 2. *The point $\left(-\frac{b}{2a}, \frac{4ac - b^2}{4a}\right)$ is the vertex of the graph. If $a > 0$, the vertex is the lowest point. If $a < 0$, the vertex is the highest point.*
> > 3. *The graph is symmetric with respect to the line $x = -\frac{b}{2a}$.*

So the vertex gives the minimum of $f$ for $a > 0$ and the maximum for $a < 0$.

## 2.3 Roots and the Discriminant

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=10&selection=10,0,64,1&color=note|precalc_ch02_polynomials, p.10]]
> > *We say that $\gamma$ is a **root** of the quadratic function $f(x) = ax^2 + bx + c$ if $f(\gamma) = 0$. Therefore, if $\gamma$ is a root of $f$, then the graph of $f$ intersects the $x$-axis at the point $(\gamma, 0)$.*

Assume $b^2 - 4ac \geq 0$. Then the vertex form can be solved for $x$.

$$\begin{aligned}
\left(x + \frac{b}{2a}\right)^2 &= \frac{b^2 - 4ac}{4a^2} && \text{isolate the square} \\
x &= \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} && \text{take the square root and subtract } \tfrac{b}{2a}
\end{aligned}$$

This is the **root formula**. For $b^2 - 4ac < 0$, no real root exists, because a real square is never negative.

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=10&selection=522,0,559,1&color=note|precalc_ch02_polynomials, p.10]]
> > *Since the sign of $b^2 - 4ac$ determines the number of roots of $ax^2 + bx + c$, we give it a special name, the **discriminant** of $f$, and denote it by $D$.*

| $D = b^2 - 4ac$ | Real roots                   | Graph and $x$-axis        |
| --------------- | ---------------------------- | ------------------------- |
| $D > 0$         | $\frac{-b \pm \sqrt{D}}{2a}$ | Meets the axis twice      |
| $D = 0$         | $-\frac{b}{2a}$              | **Tangent** at the vertex |
| $D < 0$         | None                         | Stays on one side         |

![[precalc_ch02-DiscriminantCases.png|700]]

---
# 3. Factorization of Polynomials

## 3.1 When Is a Factorization Complete?

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=12&selection=10,0,24,16&color=note|precalc_ch02_polynomials, p.12]]
> > *To factorize a polynomial, we need to find its **factors**, which are polynomials with lower degrees that can **divide** the given one.*

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=12&selection=51,14,59,63&color=note|precalc_ch02_polynomials, p.12]]
> > *We say that a polynomial is **irreducible** if it cannot be factored into a product of two non-constant polynomials.*

> [!question] Do Complex Roots Count?
> **No**, because the factors in this note may only have **real** coefficients. For example, $x^2 + 1$ has the complex roots $\pm i$, but $x - i$ and $x + i$ are not real factors. So $x^2 + 1$ is irreducible here.
>
> | Allowed coefficients | $x^2 + 1$ | Irreducible polynomials |
> |---|---|---|
> | Real (this note) | Irreducible | Linear, and quadratic with $b^2 - 4ac < 0$ |
> | Complex | $(x - i)(x + i)$ | Linear only |

A factorization is complete when every factor is irreducible. The two quotes below give the complex case and the real case.

> [!PDF|yellow] [[precalc_ch02_polynomials.pdf#page=12&selection=63,40,81,14&color=yellow|precalc_ch02_polynomials, p.12]]
> > *The **Fundamental Theorem of Algebra** says that every degree $n$ polynomial with complex coefficients has, counted with multiplicity, exactly $n$ complex roots.*

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=12&selection=564,0,597,1&color=important|precalc_ch02_polynomials, p.12]]
> > *Polynomials with real coefficients can be factored as a product of factors with real coefficients, which are linear functions, $ax + b$, or **irreducible quadratic** functions, $ax^2 + bx + c$ where $b^2 - 4ac < 0$.*

The complex roots of a real polynomial come in pairs $s \pm ti$, with $s, t \in \mathbb{R}$ and $t \neq 0$. Each pair combines into one irreducible quadratic.

$$\big(x - (s + ti)\big)\big(x - (s - ti)\big) = x^2 - 2sx + s^2 + t^2$$

## 3.2 Roots and Linear Factors

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=12&selection=150,0,180,1&color=important|precalc_ch02_polynomials, p.12]]
> > *A linear function $x - x_0$ is a **factor** of a polynomial $f(x)$ if and only if $x_0$ is a **root** of $f$.*

> [!note] Proof
> Dividing $f(x)$ by $x - x_0$ gives a quotient polynomial $Q(x)$ and a constant remainder $R \in \mathbb{R}$.
> $$f(x) = (x - x_0)\,Q(x) + R \quad\Longrightarrow\quad f(x_0) = R$$
> So the remainder is $0$, and $x - x_0$ divides $f$, exactly when $f(x_0) = 0$.

## 3.3 Quadratic Polynomials

The sign of $D$ is checked first, because a quadratic with $D < 0$ is irreducible.

> [!warning] $D = 0$ Also Factors
> $f(x) = a\left(x + \frac{b}{2a}\right)^2$ has two equal linear factors. For example, $x^2 + 4x + 4 = (x + 2)^2$.

### Cross Method

The *cross method* searches for integers $p_1, p_2, q_1, q_2$.

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=13&selection=324,0,491,1&color=important|precalc_ch02_polynomials, p.13]]
> > 1. *Factorize coefficients $a$ and $c$, say $a = p_1 p_2$, $c = q_1 q_2$.*
> > 2. *Arrange these factors in two columns. Draw cross lines and do multiplication, $p_1 q_2$ and $p_2 q_1$.*
> > 3. *Check whether $p_1 q_2 + p_2 q_1 = b$. If $p_1 q_2 + p_2 q_1 = b$, then $ax^2 + bx + c = (p_1 x + q_1)(p_2 x + q_2)$. If $p_1 q_2 + p_2 q_1 \neq b$, then try other factors of $a$ and $c$.*

> [!example] Factorize $-2x^2 + 5x + 12$
>
> | Attempt | $p_1, p_2$ | $q_1, q_2$ | $p_1 q_2 + p_2 q_1$ | Equals $5$? |
> |---|---|---|---|---|
> | 1 | $-1, 2$ | $6, 2$ | $-2 + 12 = 10$ | No |
> | 2 | $-1, 2$ | $4, 3$ | $-3 + 8 = 5$ | Yes |
>
> So $-2x^2 + 5x + 12 = (-x + 4)(2x + 3)$.

> [!PDF|red] [[precalc_ch02_polynomials.pdf#page=14&selection=184,11,186,6&color=red|precalc_ch02_polynomials, p.14]]
> > *If the polynomial or its factors have non-integer coefficients, the cross method fails.*

### Root Formula

The root formula works whenever $D \geq 0$, with the coefficient $a$ kept in front.

$$f(x) = a\left(x - \frac{-b + \sqrt{D}}{2a}\right)\left(x - \frac{-b - \sqrt{D}}{2a}\right)$$

> [!example] Factorize $2x^2 - \sqrt{3}\,x - 1$
> The discriminant is $D = 3 + 8 = 11$, so both roots are real.
> $$2x^2 - \sqrt{3}\,x - 1 = 2\left(x - \frac{\sqrt{3} + \sqrt{11}}{4}\right)\left(x - \frac{\sqrt{3} - \sqrt{11}}{4}\right)$$

## 3.4 Polynomials of Higher Degree

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=14&selection=574,73,578,23&color=important|precalc_ch02_polynomials, p.14]]
> > *The best strategy is to find obvious factors first. Divide the polynomial by the obvious factor. Then turn to factorize the quotient.*

```mermaid
flowchart TD
    A{"Degree<br>of f?"} -->|"≥ 3"| H["Find One Factor,<br>Then Divide"]
    H -->|"repeat"| A
    A -->|"1"| L["Linear,<br>Stop"]
    A -->|"2"| D{"Sign<br>of D?"}
    D -->|"D ≥ 0"| C["Two Linear<br>Factors, Stop"]
    D -->|"D < 0"| I["Irreducible<br>Quadratic, Stop"]
    classDef stop fill:#d6e9fb,stroke:#086ddd,color:#000
    class L,I,C stop
```

The first factor usually comes from $f(\pm 1)$, from grouping, or from an identity in [[#3.5 Special Identities]].

### Check $f(1)$ and $f(-1)$

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=15&selection=130,6,223,1&color=important|precalc_ch02_polynomials, p.15]]
> > *If the sum of coefficients of $f$ is $0$, then $x - 1$ is a factor of $f$. Similarly, $f(-1) = (-1)^n a_n + (-1)^{n-1} a_{n-1} + \cdots - a_1 + a_0$ is the **alternating sum** of coefficients. If $a_0 - a_1 + \cdots + (-1)^n a_n = 0$, then $x + 1$ is a factor of $f$.*

> [!supplement]- Supplement: Fast Division by $x - \gamma$
> *Synthetic division* divides by $x - \gamma$ with the coefficients only. Each layer removes one factor, and its result row is the input of the next layer.
>
> 1. Write $\gamma$ on the left and the coefficients on the right, with $0$ for a missing power.
> 2. Bring down the first coefficient.
> 3. Multiply the newest result by $\gamma$, write the product under the next coefficient, and add the column.
> 4. Repeat step 3 to the end. The boxed number is the remainder.
>
> The example factorizes $x^3 + 2x^2 - x - 2$ with $\gamma = 1$ and then $\gamma = -1$.
> $$\begin{array}{r|rrrr}
> 1 & 1 & 2 & -1 & -2 \\
>  & & 1 & 3 & 2 \\ \hline
> -1 & 1 & 3 & 2 & \boxed{0} \\
>  & & -1 & -2 & \\ \hline
>  & 1 & 2 & \boxed{0} &
> \end{array}$$
>
> | Layer | Result row | Factorization so far |
> |---|---|---|
> | 1 | $1, 3, 2$ | $(x - 1)(x^2 + 3x + 2)$ |
> | 2 | $1, 2$ | $(x - 1)(x + 1)(x + 2)$ |

### Factor by Grouping

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=15&selection=554,0,554,74&color=note|precalc_ch02_polynomials, p.15]]
> > *Try to find patterns and group similar terms so that we can find a factor.*

> [!example] Group Until a Common Factor Appears
> - $x^3 + 2x^2 + x + 2 = x^2(x + 2) + (x + 2) = (x^2 + 1)(x + 2)$.
> - $x^4 + x^3 + 2x^2 + x + 1 = x^2(x^2 + x + 1) + (x^2 + x + 1) = (x^2 + 1)(x^2 + x + 1)$. This one splits $2x^2$ into $x^2 + x^2$.

## 3.5 Special Identities

These identities hold for all $u, v \in \mathbb{R}$ and are worth learning by heart.

| Name | Identity |
|---|---|
| Square of a sum | $(u + v)^2 = u^2 + 2uv + v^2$ |
| Cube of a sum | $(u + v)^3 = u^3 + 3u^2 v + 3uv^2 + v^3$ |
| Difference of squares | $u^2 - v^2 = (u - v)(u + v)$ |
| Difference of cubes | $u^3 - v^3 = (u - v)(u^2 + uv + v^2)$ |
| Sum of cubes | $u^3 + v^3 = (u + v)(u^2 - uv + v^2)$ |
| Difference of $n$th powers | $u^n - v^n = (u - v)(u^{n-1} + u^{n-2} v + \cdots + v^{n-1})$ |

For a difference such as $(u - v)^2$, replace $v$ with $-v$.

### Binomial Expansion

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=16&selection=502,0,526,19&color=note|precalc_ch02_polynomials, p.16]]
> > *Identities regarding $(x + a)^2$ and $(x + a)^3$ are called **binomial expansions**.*

The general rule holds for every positive integer $n$.

$$(u + v)^n = \sum_{j=0}^{n} \binom{n}{j} u^{n-j} v^j, \qquad \binom{n}{j} := \frac{n!}{j!\,(n - j)!}$$

> [!example] Two Quotients for Calculus
> $$\frac{(x + \delta)^2 - x^2}{\delta} = 2x + \delta, \qquad \frac{(x - \delta)^3 - x^3}{\delta} = -3x^2 + 3x\delta - \delta^2$$
> Here, $\delta \neq 0$ is a small step. The terms without $\delta$ cancel, so $\delta$ divides the numerator. [[Differentiation]] uses this form and lets $\delta$ go to $0$.

### Combining Identities

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=17&selection=698,0,700,42&color=important|precalc_ch02_polynomials, p.17]]
> > *Instead of combining the highest two terms in a square, here we absorb the highest and the constant term in a square.*

> [!example] Three Polynomials in Powers of $x$
> - $x^4 - 4 = (x^2 - 2)(x^2 + 2) = (x - \sqrt{2})(x + \sqrt{2})(x^2 + 2)$.
> - $x^4 + 1 = (x^2 + 1)^2 - 2x^2 = (x^2 + 1 - \sqrt{2}\,x)(x^2 + 1 + \sqrt{2}\,x)$. This one uses the quote above.
> - $1 - x^6 = (1 - x^3)(1 + x^3) = (1 - x)(1 + x + x^2)(1 + x)(1 - x + x^2)$.

> [!warning] No Real Roots Does Not Mean Irreducible
> A polynomial without real roots is always irreducible only for degree 2. For example, $x^4 + 1$ has no real root but still splits into two quadratics.

---
# 4. Roots of Polynomials

## 4.1 Real Roots and Multiplicity

Only the **linear** factors give real roots, because an irreducible quadratic is never $0$. Each factor $ax + b$ gives the root $-\frac{b}{a}$.

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=18&selection=576,0,641,12&color=note|precalc_ch02_polynomials, p.18]]
> > *If a linear factor $a_i x + b_i$ is repeated $k_i$ times, i.e., $(a_i x + b_i)^{k_i}$ is a factor of $f$ but $(a_i x + b_i)^{k_i + 1}$ cannot divide $f$, then the real root $-\frac{b_i}{a_i}$ is said to be with **multiplicity** $k_i$.*

> [!example] Read the Roots from the Factors
>
> | $f(x)$ | Factorization | Real roots |
> |---|---|---|
> | $1 - x^6$ | $(1 - x)(1 + x)(x^2 + x + 1)(x^2 - x + 1)$ | $1$, $-1$ |
> | $x^4 + x^3 + 2x^2 + x + 1$ | $(x^2 + 1)(x^2 + x + 1)$ | None |
> | $x^5 + 4x^4 + 4x^3$ | $x^3(x + 2)^2$ | $0$ (multiplicity 3), $-2$ (multiplicity 2) |

## 4.2 Solving Polynomial Equations

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=20&selection=293,23,320,1&color=important|precalc_ch02_polynomials, p.20]]
> > *Finding solutions of the equation $p(x) = q(x)$ is equivalent to finding roots of the polynomial $p(x) - q(x)$.*

> [!example] Solve $x^3 - 3x^2 + x - 1 = -2$
> Moving all terms to the left gives $x^3 - 3x^2 + x + 1 = 0$, whose coefficients sum to $0$. So $x - 1$ is a factor.
> $$(x - 1)(x^2 - 2x - 1) = 0 \quad\Longrightarrow\quad x = 1 \text{ or } x = 1 \pm \sqrt{2}$$

> [!PDF|red] [[precalc_ch02_polynomials.pdf#page=20&selection=237,6,252,86&color=red|precalc_ch02_polynomials, p.20]]
> > *When you solve an equation $p(x) = q(x)$, be aware that you shall not carelessly cancel non-constant common factors of both sides, although you might be tempted to "simplify" the equation!*

> [!example] Solve $-x^3 + 2x^2 = 3x^2$
> - **Wrong.** Cancelling $x^2$ gives $-x + 2 = 3$, so $x = -1$, and the solution $x = 0$ is lost.
> - **Right.** Moving all terms to one side gives $-x^2(x + 1) = 0$, so $x = -1$ or $x = 0$.

At $x = 0$, cancelling $x^2$ is a division by $0$, which is the same trap as in [[Functions#3.2 Simplifying Can Change the Domain]].

> [!supplement] Supplement: When Is Cancelling Safe?
> A factor with no real root is always safe, such as $x^2 + 1$. "Irreducible" alone is not enough, because the linear factor $x$ is irreducible and has the root $0$.

---
# 5. Signs of Polynomials

## 5.1 The Sign Table

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=20&selection=390,47,394,43&color=note|precalc_ch02_polynomials, p.20]]
> > *Roots of a polynomial divide the real line into several intervals. Factors of the polynomial may change signs at these roots, but they keep the same signs on each of the intervals.*

A *sign table* lists the sign of each factor on each interval.

1. Factorize $f$. Make each leading coefficient positive, and collect the factors $-1$.
2. Cut the real line at the real roots.
3. Write the sign of each factor. For $a > 0$, $ax + b$ is negative left of its root and positive right of it.
4. Multiply the signs in each column.

> [!PDF|yellow] [[precalc_ch02_polynomials.pdf#page=21&selection=4,0,25,21&color=yellow|precalc_ch02_polynomials, p.21]]
> > *Since the irreducible factor $ax^2 + bx + c$ is always positive, it does not affect the sign of $f(x)$, and we can ignore it.*

> [!example] Signs of $x^3 + 2x^2 - x - 2 = (x - 1)(x + 1)(x + 2)$
>
> | | $(-\infty, -2)$ | $(-2, -1)$ | $(-1, 1)$ | $(1, \infty)$ |
> |---|---|---|---|---|
> | $x - 1$ | $-$ | $-$ | $-$ | $+$ |
> | $x + 1$ | $-$ | $-$ | $+$ | $+$ |
> | $x + 2$ | $-$ | $+$ | $+$ | $+$ |
> | $f(x)$ | $-$ | $+$ | $-$ | $+$ |

## 5.2 Repeated Factors

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=22&selection=579,0,645,15&color=important|precalc_ch02_polynomials, p.22]]
> > *A linear factor $ax + b$ with $a > 0$ may repeat $n$ times. If $n$ is even, then $(ax + b)^n > 0$ for all $x \neq -\frac{b}{a}$. Note that in this case, $(ax + b)^n$ does **NOT** change signs at $-\frac{b}{a}$.*

| Multiplicity of the root | Sign of $f$ | Graph |
|---|---|---|
| Odd | Changes | Crosses the $x$-axis |
| Even | Stays | Touches the $x$-axis and turns back |

> [!example] Signs of $x^5 + 4x^4 + 4x^3 = x^3(x + 2)^2$
>
> | | $(-\infty, -2)$ | $(-2, 0)$ | $(0, \infty)$ |
> |---|---|---|---|
> | $x^3$ | $-$ | $-$ | $+$ |
> | $(x + 2)^2$ | $+$ | $+$ | $+$ |
> | $f(x)$ | $-$ | $-$ | $+$ |

![[precalc_ch02-RootMultiplicity.png|560]]

The graph touches the axis at $-2$ and crosses it at $0$.

> [!supplement] Supplement: Quick Check from Right to Left
> To the right of the largest root, $f$ has the sign of $a_n$. Moving left from there, the sign flips only at roots with odd multiplicity.

---
# 6. Graphs of Polynomials

## 6.1 Between the Roots

> [!PDF|note] [[precalc_ch02_polynomials.pdf#page=24&selection=26,0,63,1&color=note|precalc_ch02_polynomials, p.24]]
> > *Since $f(\gamma) = 0$ if and only if $\gamma$ is a root of $f$, the graph $y = f(x)$ intersects the $x$-axis at the roots of $f$.*

Between two neighboring roots, the graph stays on one side of the axis, but it can turn more than once.

> [!PDF|red] [[precalc_ch02_polynomials.pdf#page=24&selection=633,37,637,78&color=red|precalc_ch02_polynomials, p.24]]
> > *A polynomial may increase and decrease several times between two adjacent roots. In addition, we cannot tell where a polynomial obtains its maximum (minimum) value and changes its trend of increasing or decreasing.*

> [!example] Two Peaks Between Two Roots
> The function $-x^4 + 4x^2 + 5 = -(x^2 + 1)(x - \sqrt{5})(x + \sqrt{5})$ has only the real roots $\pm\sqrt{5}$, but its graph goes up and down **twice** between them.

> [!supplement] Supplement: Find the Peaks Without Calculus
> Completing the square in $x^2$ gives $-(x^2 - 2)^2 + 9$, so the maximum is $9$, at $x = \pm\sqrt{2}$.

[[Curve Sketching]] finds turning points with derivatives.

## 6.2 End Behavior

The *end behavior* of $f$ is its trend when $|x|$ grows without bound. It follows from dividing $f(x)$ by its leading term.

$$\frac{f(x)}{a_n x^n} = 1 + \underbrace{\frac{a_{n-1}}{a_n} \cdot \frac{1}{x} + \cdots + \frac{a_0}{a_n} \cdot \frac{1}{x^n}}_{\text{close to } 0 \text{ when } |x| \text{ is large}}$$

> [!PDF|important] [[precalc_ch02_polynomials.pdf#page=24&selection=883,2,906,14&color=important|precalc_ch02_polynomials, p.24]]
> > *$f(x)$ behaves like $a_n x^n$ when $|x|$ is very large.*

> [!PDF|yellow] [[precalc_ch02_polynomials.pdf#page=25&selection=130,0,199,15&color=yellow|precalc_ch02_polynomials, p.25]]
> > *Therefore, a polynomial $f(x) = a_n x^n + a_{n-1} x^{n-1} + \cdots + a_1 x + a_0$, with $a_n \neq 0$ and $n \geq 1$, is either large (positive) or large negative when $|x|$ is large, depending on the sign of $a_n$ and whether $n$ is even or odd.*

| Degree $n$ | $a_n$ | Left end | Right end |
|---|---|---|---|
| Even | $a_n > 0$ | Up | Up |
| Even | $a_n < 0$ | Down | Down |
| Odd | $a_n > 0$ | Down | Up |
| Odd | $a_n < 0$ | Up | Down |

![[precalc_ch02-EndBehavior.png|640]]

> [!supplement] Supplement: What Does "Behaves Like" Mean?
> It means that the **ratio** of $f(x)$ to $a_n x^n$ approaches $1$. It does not mean that the two graphs get close to each other. The table compares $f(x) = x^3 + 2x^2 - x - 2$ with its leading term $x^3$.
>
> | $x$ | $f(x)$ | $x^3$ | Ratio $f(x) / x^3$ | Difference $f(x) - x^3$ |
> |---|---|---|---|---|
> | $10$ | $1188$ | $1000$ | $1.188$ | $188$ |
> | $100$ | $1019898$ | $1000000$ | $\approx 1.020$ | $19898$ |
> | $1000$ | $1001998998$ | $1000000000$ | $\approx 1.002$ | $1998998$ |
>
> The difference keeps growing, but it becomes tiny **compared with** $x^3$. So for large $|x|$, the lower terms cannot change the sign of $f(x)$, and the leading term alone decides both ends.

## 6.3 Sketching a Polynomial

1. Factorize $f$.
2. Mark the real roots with their multiplicities.
3. Build the sign table.
4. Find both ends from $a_n x^n$.
5. Mark the $y$ intercept $a_0$.
6. Draw a smooth curve. Cross the axis at odd multiplicity, and touch it at even multiplicity.

> [!example] Two Sketches
>
> | Step | $x^3 + 2x^2 - x - 2$ | $-x^4 + 4x^2 + 5$ |
> |---|---|---|
> | Factors | $(x - 1)(x + 1)(x + 2)$ | $-(x^2 + 1)(x - \sqrt{5})(x + \sqrt{5})$ |
> | Real roots | $-2, -1, 1$ | $-\sqrt{5}, \sqrt{5}$ |
> | Signs, left to right | $-, +, -, +$ | $-, +, -$ |
> | Left end, right end | Down, up | Down, down |
> | $y$ intercept | $-2$ | $5$ |

[[Rational Functions]] applies the same steps to a quotient of polynomials.

---
# Key Takeaways

1. The slope is $\frac{\Delta y}{\Delta x}$. Orthogonal lines satisfy $m_1 m_2 = -1$.
2. **Completing the square** gives $a(x - h)^2 + k$ with the vertex $(h, k)$ and $h = -\frac{b}{2a}$.
3. $D = b^2 - 4ac$ counts the real roots, with two for $D > 0$, one for $D = 0$ and none for $D < 0$.
4. $x - \gamma$ is a factor of $f$ **if and only if** $f(\gamma) = 0$.
5. Every real polynomial splits into linear factors and irreducible quadratics, which are found one factor at a time.
6. In an equation, move all terms to one side instead of cancelling a non-constant factor.
7. The sign of $f$ changes only at roots with odd multiplicity.
8. The leading term $a_n x^n$ alone decides both ends of the graph.
