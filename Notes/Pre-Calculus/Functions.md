---
order: 1
status: done
prereq: []
sources:
  - "[[precalc_ch01_introduction_to_functions.pdf]]"
publish: true
---

**Source Slide: [[precalc_ch01_introduction_to_functions.pdf]]**

> [!info] How to Read This Note
> Slide quotes follow the PDF++ palette.
> - <span style="color:#086ddd">■</span> **Idea / Definition:** `note` (blue)
> - <span style="color:#bb61e5">■</span> **Solution / Key Idea:** `important` (purple)
> - <span style="color:#ea5252">■</span> **Issue / Limitation:** `red` (red)
> - <span style="color:#ffd000">■</span> **Fact / Result:** `yellow` (yellow)
>
> Each quote links to the exact highlighted range in its source.

---

# 1. Basic Definition of Functions

## 1.1 Function, Domain, Codomain, Range

A **function** is the basic object of calculus. Every later skill in this course studies one family of functions.

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=1&selection=77,2,110,1&color=note|precalc_ch01_introduction_to_functions, p.1]]
> > *A function $f$ from $D$ to $E$ is a rule that assigns to each element $x$ in a set $D$ exactly one element, called $f(x)$, in a set $E$.*

The key words are **exactly one**. An input can never give two outputs. Two inputs can give the same output, though.

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=1&selection=114,0,158,1&color=note|precalc_ch01_introduction_to_functions, p.1]]
> > - *The set $D$ is called the domain (定義域) of $f$. It contains the inputs of the function $f$.*
> > - *The set $E$ is called the codomain (對應域) of $f$. It contains the possible outputs of the function $f$.*

We write $f : D \to E$ to say that $f$ is a function from the domain $D$ to the codomain $E$ ([[precalc_ch01_introduction_to_functions.pdf#page=1|p.1]]).

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=1&selection=191,0,212,62&color=note|precalc_ch01_introduction_to_functions, p.1]]
> > *The range (值域) is the set of elements $y$ in the codomain such that some $x$ in the domain gives $f(x) = y$. It can be thought of as the actual outcomes of the function.*

The codomain is the set of **allowed** outputs. The range is the set of outputs that **really occur**. So the range is always a subset of the codomain.

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=1&selection=214,0,253,2&color=note|precalc_ch01_introduction_to_functions, p.1]]
> > *We use $x$ to denote the elements in the domain. This variable is called the independent variable (自變數). The outcome $y = f(x)$ changes when $x$ changes. This variable is called the dependent variable (應變數).*

```mermaid
flowchart LR
    subgraph D["Domain D"]
        direction TB
        x1["x₁"]
        x2["x₂"]
        x3["x₃"]
    end
    subgraph E["Codomain E"]
        direction TB
        y1["y₁ · in range"]
        y2["y₂ · in range"]
        y3["y₃ · not in range"]
    end
    x1 --> y1
    x2 --> y1
    x3 --> y2
    classDef range fill:#d6e9fb,stroke:#086ddd,color:#000
    classDef outside fill:#f2f2f2,stroke:#999,stroke-dasharray:4 3,color:#555
    class y1,y2 range
    class y3 outside
```

> [!note] Reading the Diagram
> Each input has exactly one arrow. Two inputs may share an output ($x_1$ and $x_2$ both give $y_1$). The outputs with a solid edge form the range. The dashed output $y_3$ is in the codomain but not in the range.

## 1.2 Finding Domain and Range

To find the **domain**, ask which inputs make the rule meaningful. To find the **range**, solve $y = f(x)$ for $x$. Then ask which $y$ give a valid $x$.

> [!example]- Three Domain and Range Examples
>
> | $f(x)$ | Domain | Range | Reason |
> |---|---|---|---|
> | $2x$ | $\mathbb{R}$ | $\mathbb{R}$ | Any $y$ comes from $x = \frac{y}{2}$. |
> | $\frac{1}{x-1}$ | $\{x \in \mathbb{R} \mid x \neq 1\}$ | $\{y \in \mathbb{R} \mid y \neq 0\}$ | Solve to get $x = \frac{1}{y} + 1$, which needs $y \neq 0$. |
> | $\sqrt{x}$ | $\{x \in \mathbb{R} \mid x \geq 0\}$ | $\{y \in \mathbb{R} \mid y \geq 0\}$ | A square root needs a non-negative input and gives a non-negative output. |
>
> ([[precalc_ch01_introduction_to_functions.pdf#page=1|precalc_ch01_introduction_to_functions, p.1]])

> [!PDF|red] [[precalc_ch01_introduction_to_functions.pdf#page=1&selection=333,15,358,1&color=red|precalc_ch01_introduction_to_functions, p.1]]
> > *The denominator cannot be zero. Every number except $1$ can be put in the place of $x$. The domain is $\{x \in \mathbb{R} \mid x \neq 1\}$.*

Two restrictions appear again and again in this course.

1. A **denominator** cannot be $0$.
2. A **square root** (or any even root) needs an input $\geq 0$.

Later, a third restriction joins them. A **logarithm** needs an input $> 0$ (see [[#2.3 Exponential and Logarithmic Functions]]).

> [!PDF|yellow] [[precalc_ch01_introduction_to_functions.pdf#page=1&selection=487,54,491,30&color=yellow|precalc_ch01_introduction_to_functions, p.1]]
> > *For now, we usually use the real numbers ($\mathbb{R}$) or part of them as the domain.*

Intervals are the usual way to write "part of $\mathbb{R}$" ([[precalc_ch01_introduction_to_functions.pdf#page=2|p.2]]).

| Notation | Set | Endpoints |
|---|---|---|
| Open interval $(a, b)$ | $\{x \in \mathbb{R} \mid a < x < b\}$ | Not included |
| Closed interval $[a, b]$ | $\{x \in \mathbb{R} \mid a \leq x \leq b\}$ | Included |

> [!note] Other Domains Later in Calculus
> A multivariable function can have the domain $\mathbb{R}^2$ or $\mathbb{R}^3$. A vector-valued function can have the codomain $\mathbb{R}^2$ or $\mathbb{R}^3$. In this course, the domain is a subset of $\mathbb{R}$ and the codomain is $\mathbb{R}$ ([[precalc_ch01_introduction_to_functions.pdf#page=2|p.2]]).

## 1.3 Graph of a Function

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=2&selection=132,0,163,1&color=note|precalc_ch01_introduction_to_functions, p.2]]
> > *The graph of a function $f(x)$ is the set $\{(x, f(x)) \mid x \in \mathbb{R}\} \subseteq \mathbb{R}^2$.*

> [!note] Graph Over the Domain
> The set should run over the domain of $f$, not all of $\mathbb{R}$. For $f(x) = \sqrt{x}$, the graph has no points with $x < 0$. This correction is outside the course material.

A function gives exactly one output for each input. So a vertical line can meet the graph at most once.

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=2&selection=184,0,184,65&color=important|precalc_ch01_introduction_to_functions, p.2]]
> > *Vertical Line Test. Every vertical line should only intersect the graph at most once.*

A circle $x^2 + y^2 = 1$ fails this test. The line $x = 0$ meets it at $(0, 1)$ and $(0, -1)$. So a circle is not the graph of a function.

To plot a graph by hand, follow these steps.

1. Pick several values of $x$, including negative ones.
2. Compute $f(x)$ for each value. Record the points $(x, f(x))$ in a table.
3. Plot the points and connect them with a smooth curve.

> [!example]- Plotting $f(x) = x^2$
>
> | $x$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
> |---|---|---|---|---|---|---|---|
> | $f(x)$ | $9$ | $4$ | $1$ | $0$ | $1$ | $4$ | $9$ |
>
> The points form a parabola that opens upward, with its lowest point at $(0, 0)$ ([[precalc_ch01_introduction_to_functions.pdf#page=2|Figure 1.1, p.2]]).

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=3&selection=155,17,171,2&color=note|precalc_ch01_introduction_to_functions, p.3]]
> > *The function $f(x) = 1$ satisfies the requirement of a function. For every element in the domain, it assigns exactly one value (always $1$) in the codomain. Such a function is called a constant function (常數函數).*

The graph of a constant function is a horizontal line ([[precalc_ch01_introduction_to_functions.pdf#page=3|Figure 1.2, p.3]]).

---
# 2. Some Functions We Use Frequently

This section lists the **elementary functions** with their domains. Each family gets its own skill note later in this course.

## 2.1 Polynomial Functions

A *polynomial function* has the form

$$f(x) = a_n x^n + a_{n-1} x^{n-1} + \cdots + a_2 x^2 + a_1 x + a_0 .$$

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=3&selection=296,0,331,1&color=note|precalc_ch01_introduction_to_functions, p.3]]
> > *If $a_n \neq 0$, the number $n$ is called the degree (次數) of the function $f(x)$.*

> [!PDF|yellow] [[precalc_ch01_introduction_to_functions.pdf#page=3&selection=380,0,389,1&color=yellow|precalc_ch01_introduction_to_functions, p.3]]
> > *We can put any real number $x$ into a polynomial function. The domain of any polynomial function is $\mathbb{R}$.*

The earlier examples are polynomials. The function $x^2$ has degree $2$ with $a_2 = 1$, $a_1 = 0$, $a_0 = 0$. The constant function $1$ has degree $0$ ([[precalc_ch01_introduction_to_functions.pdf#page=3|p.3]]). See [[Polynomials]] for the full treatment.

## 2.2 Trigonometric Functions

The trigonometric functions start as ratios of sides in a right triangle. Then their definition extends to almost all real numbers.

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=4&selection=56,23,64,13&color=note|precalc_ch01_introduction_to_functions, p.4]]
> > *We usually use the radian (弧度) as the unit of the angle.*

The table gives each domain and set of zeros ([[precalc_ch01_introduction_to_functions.pdf#page=4|p.4]]). Here $\mathbb{Z}$ is the set of all integers, and $\varnothing$ is the empty set.

| $f(x)$ | Domain of $f(x)$ | Set of zeros of $f(x)$ |
|---|---|---|
| $\sin x$ | $\mathbb{R}$ | $\{k\pi \mid k \in \mathbb{Z}\}$ |
| $\cos x$ | $\mathbb{R}$ | $\{(k + \frac{1}{2})\pi \mid k \in \mathbb{Z}\}$ |
| $\tan x$ | $\mathbb{R} - \{(k + \frac{1}{2})\pi \mid k \in \mathbb{Z}\}$ | $\{k\pi \mid k \in \mathbb{Z}\}$ |
| $\cot x$ | $\mathbb{R} - \{k\pi \mid k \in \mathbb{Z}\}$ | $\{(k + \frac{1}{2})\pi \mid k \in \mathbb{Z}\}$ |
| $\sec x$ | $\mathbb{R} - \{(k + \frac{1}{2})\pi \mid k \in \mathbb{Z}\}$ | $\varnothing$ |
| $\csc x$ | $\mathbb{R} - \{k\pi \mid k \in \mathbb{Z}\}$ | $\varnothing$ |

> [!tip] Pattern to Spot
> $\tan x = \frac{\sin x}{\cos x}$ and $\sec x = \frac{1}{\cos x}$. Both are undefined where $\cos x = 0$. In the same way, $\cot x$ and $\csc x$ are undefined where $\sin x = 0$. The zeros of a quotient are the zeros of its numerator.

The graphs of all six functions are in [[precalc_ch01_introduction_to_functions.pdf#page=4|Figure 2.1, p.4]]. See [[Trigonometry]] for their properties.

## 2.3 Exponential and Logarithmic Functions

For a number $a > 0$ and a positive integer $k$, the power $a^k$ is a product of $k$ copies of $a$.

$$a^k = \underbrace{a \cdot a \cdots a \cdot a}_{k \text{ times}}$$

The definition then extends from positive integers to all real numbers.

> [!PDF|yellow] [[precalc_ch01_introduction_to_functions.pdf#page=5&selection=91,2,123,1&color=yellow|precalc_ch01_introduction_to_functions, p.5]]
> > *For all $a > 0$, $a \neq 1$, the domain of the function $f(x) = a^x$ is the set of all real numbers $\mathbb{R}$. The range is the set of all positive numbers $\{x \in \mathbb{R} \mid x > 0\}$.*

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=5&selection=192,2,210,1&color=note|precalc_ch01_introduction_to_functions, p.5]]
> > *The logarithmic function $\log_a(x)$ with base $a$ is defined as the inverse of the function $a^x$.*

> [!PDF|yellow] [[precalc_ch01_introduction_to_functions.pdf#page=5&selection=210,2,244,1&color=yellow|precalc_ch01_introduction_to_functions, p.5]]
> > *If we omit the subscript $a$, we mean the logarithmic function with base $10$. The domain of $f(x) = \log_a(x)$ is the set of all positive numbers $\{x \mid x > 0\}$, and the range is $\mathbb{R}$. They are obtained by interchanging the domain and range of $a^x$.*

Swapping domain and range is the general rule for an **inverse function** (see [[#6. Inverse Functions]]). The graphs are in [[precalc_ch01_introduction_to_functions.pdf#page=5|Figures 2.2 and 2.3, p.5]]. See [[Exponential and Logarithmic Functions]] for details.

| Function | Domain | Range |
|---|---|---|
| $a^x$ ($a > 0$, $a \neq 1$) | $\mathbb{R}$ | $(0, \infty)$ |
| $\log_a x$ ($a > 0$, $a \neq 1$) | $(0, \infty)$ | $\mathbb{R}$ |

## 2.4 Piecewise Defined Functions

A function only needs one output for each input. Nothing forces one formula for the whole domain.

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=6&selection=12,81,16,5&color=important|precalc_ch01_introduction_to_functions, p.6]]
> > *We can separate the domain into several parts and define the rule of the function in each part.*

To evaluate a *piecewise defined function*, follow these steps.

1. Check which part of the domain contains $x$.
2. Apply the rule for that part.

> [!example] The Absolute Value Function
> The *absolute value function* (絕對值函數) splits $\mathbb{R}$ into two parts.
> $$f(x) = |x| = \begin{cases} x, & x \geq 0, \\ -x, & x < 0. \end{cases}$$
> To compute $f(-3)$, note that $-3 < 0$. So $f(-3) = -(-3) = 3$ ([[precalc_ch01_introduction_to_functions.pdf#page=6|Figure 2.4, p.6]]).

The domain can also split into infinitely many parts.

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=6&selection=230,0,249,1&color=note|precalc_ch01_introduction_to_functions, p.6]]
> > *Define the floor function $f(x) = [x]$ to be the greatest integer (整數) which is less than or equal to $x$.*

$$f(x) = [x] = \begin{cases} \quad \vdots \\ 0, & 0 \leq x < 1, \\ 1, & 1 \leq x < 2, \\ \quad \vdots \\ k, & k \leq x < k + 1. \end{cases}$$

The graph is a staircase ([[precalc_ch01_introduction_to_functions.pdf#page=6|Figure 2.5, p.6]]). Each step includes its left endpoint and excludes its right endpoint.

> [!warning] Floor of a Negative Number
> $[-1.5] = -2$, not $-1$. The floor rounds **down** toward $-\infty$, not toward $0$.

> [!warning] Step Function Typo
> Exercise 2.2 defines $H(x) = 0$ for $x < 0$ and $H(x) = 1$ for $x \geq 1$ ([[precalc_ch01_introduction_to_functions.pdf#page=6|p.6]]). This rule leaves $0 \leq x < 1$ undefined. The intended second case is $x \geq 0$.

---
# 3. Arithmetic on Functions

Two functions $f$ and $g$ can build new functions. The rule is usually easy. The **domain** is where the care goes.

## 3.1 Addition, Subtraction, Multiplication, Division

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=7&selection=30,0,81,1&color=note|precalc_ch01_introduction_to_functions, p.7]]
> > *Assume the domains of $f$ and $g$ are $\mathbb{R}$. We can define a new function $f + g$ with domain $\mathbb{R}$ and codomain $\mathbb{R}$. It is defined as $(f + g)(x) = f(x) + g(x)$.*

The two sides look alike but mean different things. The left side names a **new function** $f + g$. The right side adds two **numbers** $f(x)$ and $g(x)$. That sum is the value the new function assigns to $x$.

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=7&selection=225,0,243,1&color=important|precalc_ch01_introduction_to_functions, p.7]]
> > *The domain of the function $f + g$ is $D_f \cap D_g$.*

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=7&selection=297,0,319,1&color=note|precalc_ch01_introduction_to_functions, p.7]]
> > *$f$ and $g$ need to be defined at $x$. This means $x$ should be in the domain of $f$ and the domain of $g$.*

Subtraction and multiplication follow the same rule ([[precalc_ch01_introduction_to_functions.pdf#page=7|p.7]]). Division adds one more restriction.

> [!PDF|red] [[precalc_ch01_introduction_to_functions.pdf#page=8&selection=230,0,247,1&color=red|precalc_ch01_introduction_to_functions, p.8]]
> > *Since we cannot divide by zero, we cannot compute $f(x)/g(x)$ when $g(x) = 0$.*

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=8&selection=254,0,286,1&color=important|precalc_ch01_introduction_to_functions, p.8]]
> > *The domain of the function $f/g$ is $(D_f \cap D_g) - \{x \in \mathbb{R} \mid g(x) = 0\}$.*

| New function | Rule | Domain |
|---|---|---|
| $f + g$ | $f(x) + g(x)$ | $D_f \cap D_g$ |
| $f - g$ | $f(x) - g(x)$ | $D_f \cap D_g$ |
| $fg$ | $f(x) \cdot g(x)$ | $D_f \cap D_g$ |
| $f/g$ | $\frac{f(x)}{g(x)}$ | $(D_f \cap D_g) - \{x \mid g(x) = 0\}$ |

> [!example] Domain of $\sqrt{x} + 2^x$
> The domain of $\sqrt{x}$ is $\{x \mid x \geq 0\}$. The domain of $2^x$ is $\mathbb{R}$. The domain of the sum is $\{x \mid x \geq 0\} \cap \mathbb{R} = \{x \mid x \geq 0\}$ ([[precalc_ch01_introduction_to_functions.pdf#page=7|p.7]]).

> [!example] Domain of $f - g$ and $fg$ with $f(x) = \sqrt{x}$, $g(x) = \log(4 - x)$
> The square root needs $x \geq 0$. The logarithm needs $4 - x > 0$, so $x < 4$. Both $f - g$ and $fg$ have the domain $\{x \in \mathbb{R} \mid 0 \leq x < 4\}$ ([[precalc_ch01_introduction_to_functions.pdf#page=8|p.8]]).

## 3.2 Simplifying Can Change the Domain

Compare $f(x) = \frac{x^2 - 4}{x - 2}$ with $g(x) = x + 2$. The numerator factors as $(x - 2)(x + 2)$. So it is tempting to call them the same function.

> [!PDF|red] [[precalc_ch01_introduction_to_functions.pdf#page=8&selection=636,2,662,1&color=red|precalc_ch01_introduction_to_functions, p.8]]
> > *When $x = 2$, $f(x)$ is not defined, and $g(x) = 2 + 2 = 4$. Their graphs are almost the same except at $x = 2$.*

So $f$ has the domain $\{x \mid x \neq 2\}$, and $g$ has the domain $\mathbb{R}$. The graph of $f$ is the line $y = x + 2$ with a hole at $(2, 4)$ ([[precalc_ch01_introduction_to_functions.pdf#page=8|Figures 3.1 and 3.2, p.8]]).

> [!warning] Find the Domain Before You Simplify
> Cancelling a factor $x - 2$ divides by $x - 2$. That step is only valid when $x \neq 2$. Always read the domain from the original formula. [[Rational Functions]] uses this idea for holes in graphs.

## 3.3 Composition of Functions

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=9&selection=26,0,70,1&color=note|precalc_ch01_introduction_to_functions, p.9]]
> > *The composition (合成) of functions $f$ and $g$ is written as $f \circ g$. The rule to assign a number to a given $x$ is $(f \circ g)(x) = f(g(x))$.*

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=9&selection=72,0,109,1&color=note|precalc_ch01_introduction_to_functions, p.9]]
> > *We use $g$ on $x$ first and use $f$ on the outcome $g(x)$. Here, $f$ is called the outer function and $g$ is called the inner function.*

```mermaid
flowchart LR
    x["x"] -->|"inner g"| gx["g(x)"] -->|"outer f"| fgx["f(g(x))"]
```

Read $f \circ g$ from **right to left**. The function written last runs first.

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=9&selection=109,2,130,1&color=important|precalc_ch01_introduction_to_functions, p.9]]
> > *The domain of a composite function is the set of $x$ in the domain of $g$ such that $g(x)$ is in the domain of $f$.*

> [!PDF|red] [[precalc_ch01_introduction_to_functions.pdf#page=9&selection=402,0,420,26&color=red|precalc_ch01_introduction_to_functions, p.9]]
> > *For the composition, the order we compute is important. Usually $f \circ g$ and $g \circ f$ are not the same function.*

> [!example] $f(x) = x + 2$ and $g(x) = x^2$
> - $(f \circ g)(1) = f(g(1)) = f(1) = 3$.
> - $(g \circ f)(1) = g(f(1)) = g(3) = 9$.
>
> In general, $(f \circ g)(x) = x^2 + 2$ and $(g \circ f)(x) = (x + 2)^2$.
>
> | $x$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
> |---|---|---|---|---|---|---|---|
> | $(f \circ g)(x)$ | $11$ | $6$ | $3$ | $2$ | $3$ | $6$ | $11$ |
> | $(g \circ f)(x)$ | $1$ | $0$ | $1$ | $4$ | $9$ | $16$ | $25$ |
>
> ([[precalc_ch01_introduction_to_functions.pdf#page=9|Figure 3.3, p.9]])

> [!example] Domain of $\sqrt{x^2 - 1}$
> Write it as $f \circ g$ with $f(x) = \sqrt{x}$ and $g(x) = x^2 - 1$. The inner $g$ accepts any real $x$. The outer $f$ needs $g(x) = x^2 - 1 \geq 0$. So the domain is $\{x \in \mathbb{R} \mid x \geq 1\} \cup \{x \in \mathbb{R} \mid x \leq -1\}$ ([[precalc_ch01_introduction_to_functions.pdf#page=9|p.9]]).

## 3.4 Decomposing a Function

A complicated function is often a chain of basic functions. Breaking it apart tells you its domain. Later, the chain rule in calculus differentiates it link by link.

> [!example] Decomposing $\sqrt{\log \tan x}$
> Peel the functions from the outside in.
> 1. The outermost function is $f_1(x) = \sqrt{x}$.
> 2. Inside it is $f_2(x) = \log x$.
> 3. The innermost function is $f_3(x) = \tan x$.
>
> So $\sqrt{\log \tan x} = (f_1 \circ f_2 \circ f_3)(x)$ ([[precalc_ch01_introduction_to_functions.pdf#page=10|p.10]]).

> [!PDF|yellow] [[precalc_ch01_introduction_to_functions.pdf#page=10&selection=217,2,219,53&color=yellow|precalc_ch01_introduction_to_functions, p.10]]
> > *We can analyse the composition structure from the inside or the outside and obtain the same sequence of basic functions.*

---
# 4. Transformation of Functions

A transformation moves or stretches a known graph. Each one changes the formula in a fixed way. The trick is to ask where a **new** point $(x, y)$ came from on the **old** graph.

## 4.1 Translations

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=10&selection=358,7,368,28&color=note|precalc_ch01_introduction_to_functions, p.10]]
> > *To move the graph up by $h$ units, we increase the $y$ value by $h$, and we obtain the new function $y = f(x) + h$.*

A negative $h$ moves the graph down by $|h|$ units ([[precalc_ch01_introduction_to_functions.pdf#page=10|p.10]]).

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=10&selection=486,0,553,1&color=important|precalc_ch01_introduction_to_functions, p.10]]
> > *If $(x, y)$ is on the new graph, translate it to the left by $k$ units. The point $(x - k, y)$ lies on the old graph $y = f(x)$. Hence, it satisfies $y = f(x - k)$.*

So moving **right** by $k$ replaces $x$ with $x - k$. The minus sign surprises many students. Think of it this way. The new graph must reach each old height $k$ units later.

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=11&selection=25,2,36,7&color=note|precalc_ch01_introduction_to_functions, p.11]]
> > *We can think of "moving to the left by $k$ units" as "moving to the right by $-k$ units".*

> [!PDF|yellow] [[precalc_ch01_introduction_to_functions.pdf#page=11&selection=136,0,138,23&color=yellow|precalc_ch01_introduction_to_functions, p.11]]
> > *Since the translation preserves the shape of a function, it will be used very often in calculus.*

> [!example] Translate $f(x) = x^2$ by $(2, 1)$
> 1. Move right $2$ units. Replace $x$ with $x - 2$.
> 2. Move up $1$ unit. Add $1$ to the function.
>
> The result is $\bar f(x) = (x - 2)^2 + 1 = x^2 - 4x + 5$ ([[precalc_ch01_introduction_to_functions.pdf#page=11|p.11]]).

> [!example] Move $f(x) = |x|$ Left 1 and Down 2
> Moving left $1$ is moving right by $-1$, so replace $x$ with $x + 1$. Moving down $2$ adds $-2$. The result is $\bar f(x) = |x + 1| - 2$ ([[precalc_ch01_introduction_to_functions.pdf#page=11|p.11]]).

## 4.2 Scaling

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=12&selection=58,46,100,1&color=important|precalc_ch01_introduction_to_functions, p.12]]
> > *To make the graph $a$ times wider, note that if $(x, y)$ is on the new graph, $(x/a, y)$ is on the old graph. Putting $(x/a, y)$ in the equation $y = f(x)$, we obtain $y = f(x/a)$.*

When $a > 1$ the graph **expands**. When $0 < a < 1$ the graph **shrinks** ([[precalc_ch01_introduction_to_functions.pdf#page=12|p.12]]). In both cases we say "scale the graph by factor $a$".

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=12&selection=155,0,218,1&color=important|precalc_ch01_introduction_to_functions, p.12]]
> > *To scale in the $y$-direction by $b$, note that if $(x, y)$ is on the new graph, $(x, y/b)$ is on the old graph. We obtain $y/b = f(x)$, or equivalently $y = b \cdot f(x)$. This is the same as multiplying the function by $b$.*

> [!warning] The Two Directions Work Oppositely
> A $y$-scale by $b$ **multiplies** the output by $b$. An $x$-scale by $a$ **divides** the input by $a$. So scaling by $\frac{1}{2}$ in the $x$-direction replaces $x$ with $2x$.

> [!PDF|red] [[precalc_ch01_introduction_to_functions.pdf#page=12&selection=301,0,301,64&color=red|precalc_ch01_introduction_to_functions, p.12]]
> > *We need to be careful about the order of translation and scaling.*

> [!example] Order Matters for $f(x) = |x|$
>
> | Order | Step 1 | Step 2 | Result |
> |---|---|---|---|
> | Translate right $2$, then scale $x$ by $\frac{1}{2}$ | $\lvert x - 2\rvert$ | replace $x$ with $2x$ | $\lvert 2x - 2\rvert$ |
> | Scale $x$ by $\frac{1}{2}$, then translate right $2$ | $\lvert 2x\rvert$ | replace $x$ with $x - 2$ | $\lvert 2x - 4\rvert$ |
>
> Each step replaces the **bare** $x$ in the current formula. So the second step acts on everything the first step built ([[precalc_ch01_introduction_to_functions.pdf#page=12|p.12]]).

> [!example] Scale $\sin x$ by $\frac{1}{2}$ in $x$ and by $3$ in $y$
> Replace $x$ with $\frac{x}{1/2} = 2x$. Then multiply by $3$. The result is $\bar f(x) = 3\sin(2x)$.
> ([[precalc_ch01_introduction_to_functions.pdf#page=13&selection=93,2,95,32&color=yellow|precalc_ch01_introduction_to_functions, p.13]])
> > *It has a higher frequency and a higher amplitude than the original function.*

## 4.3 Reflection

Reflection uses the same "where did the point come from" idea ([[precalc_ch01_introduction_to_functions.pdf#page=13|p.13]]).

| Reflect with respect to | New point $(x, y)$ came from | New function |
|---|---|---|
| $x$-axis | $(x, -y)$ | $y = -f(x)$ |
| $y$-axis | $(-x, y)$ | $y = f(-x)$ |
| Origin | $(-x, -y)$ | $y = -f(-x)$ |

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=13&selection=482,21,494,1&color=note|precalc_ch01_introduction_to_functions, p.13]]
> > *Reflection with respect to the $y$-axis is done by allowing the scaling factor in the $x$-direction to be $-1$. Similarly, reflection with respect to the $x$-axis is done by allowing the scaling factor in the $y$-direction to be $-1$.*

> [!example] Reflect $f(x) = \frac{x}{2} + 1$
> - In the $x$-axis, multiply by $-1$. The result is $\bar f(x) = -\frac{x}{2} - 1$.
> - In the $y$-axis, replace $x$ with $-x$. The result is $\tilde f(x) = -\frac{x}{2} + 1$.
>
> ([[precalc_ch01_introduction_to_functions.pdf#page=14|p.14]])

## 4.4 Summary of Transformations

| Transformation | Replace | New function |
|---|---|---|
| Up by $h$ | $y \to y - h$ | $f(x) + h$ |
| Right by $k$ | $x \to x - k$ | $f(x - k)$ |
| Scale $x$ by $a > 0$ | $x \to x/a$ | $f(x/a)$ |
| Scale $y$ by $b > 0$ | $y \to y/b$ | $b \cdot f(x)$ |
| Reflect in $x$-axis | $y \to -y$ | $-f(x)$ |
| Reflect in $y$-axis | $x \to -x$ | $f(-x)$ |
| Reflect in origin | $x \to -x$, $y \to -y$ | $-f(-x)$ |

> [!important] One Rule Behind the Table
> A change **inside** $f(\cdot)$ acts on $x$ and runs backward. A change **outside** $f(\cdot)$ acts on $y$ and runs forward.

---
# 5. Some Special Kinds of Functions

Some functions stay the same after a translation or a reflection. Others have special input-output patterns. Each pattern gets a name.

## 5.1 Periodic Functions

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=15&selection=11,0,59,1&color=note|precalc_ch01_introduction_to_functions, p.15]]
> > *If a function $f : \mathbb{R} \to \mathbb{R}$ satisfies $f(x) = f(x - T)$ for every $x$, the function $f$ is a periodic function (週期函數) with period $T$.*

In words, translating the graph right by $T$ gives the same graph.

> [!PDF|yellow] [[precalc_ch01_introduction_to_functions.pdf#page=15&selection=69,0,93,1&color=yellow|precalc_ch01_introduction_to_functions, p.15]]
> > - *$\sin x$ and $\cos x$ are periodic with period $2\pi$.*
> > - *$\tan x$ is periodic with period $\pi$.*

The graphs are in [[precalc_ch01_introduction_to_functions.pdf#page=15|p.15]].

## 5.2 Even and Odd Functions

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=15&selection=323,0,371,1&color=note|precalc_ch01_introduction_to_functions, p.15]]
> > 1. *A function is even if the graph remains the same after reflection with respect to the $y$-axis. This is equivalent to $f(x) = f(-x)$.*
> > 2. *A function is odd if the graph remains the same after reflection with respect to the origin. This is equivalent to $f(x) = -f(-x)$.*

To test a function, replace $x$ with $-x$ and simplify.

> [!example] Test $|x|$, $x^2$, $x^3$
>
> | $f(x)$ | $f(-x)$ | Type |
> |---|---|---|
> | $\lvert x\rvert$ | $\lvert -x\rvert = \lvert x\rvert$ | Even |
> | $x^2$ | $(-x)^2 = x^2$ | Even |
> | $x^3$ | $(-x)^3 = -x^3$ | Odd |
>
> ([[precalc_ch01_introduction_to_functions.pdf#page=16|p.16]])

> [!PDF|yellow] [[precalc_ch01_introduction_to_functions.pdf#page=16&selection=278,40,298,18&color=yellow|precalc_ch01_introduction_to_functions, p.16]]
> > *The function $x^k$ is even if $k$ is an even integer. The function $x^k$ is odd if $k$ is an odd integer.*

This rule explains the names **even** and **odd**.

> [!warning] Most Functions Are Neither
> $f(x) = x + 1$ is neither even nor odd. Here $f(-x) = -x + 1$, which equals neither $f(x)$ nor $-f(x)$. This example is outside the course material.

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=16&selection=300,32,332,1&color=important|precalc_ch01_introduction_to_functions, p.16]]
> > *For a function $f$ defined on $\mathbb{R}$, we can always find an even function $f_{\text{even}}$ and an odd function $f_{\text{odd}}$ such that $f = f_{\text{even}} + f_{\text{odd}}$.*

$$f_{\text{even}}(x) = \frac{1}{2}\big(f(x) + f(-x)\big), \qquad f_{\text{odd}}(x) = \frac{1}{2}\big(f(x) - f(-x)\big).$$

> [!example] Split $f(x) = 2^x$
> $$f_{\text{even}}(x) = \frac{1}{2}\left(2^x + 2^{-x}\right), \qquad f_{\text{odd}}(x) = \frac{1}{2}\left(2^x - 2^{-x}\right).$$
> Their sum is $2^x$. The even part is symmetric in the $y$-axis. The odd part is symmetric in the origin ([[precalc_ch01_introduction_to_functions.pdf#page=16|p.16]]).

## 5.3 One-to-One and Onto Functions

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=17&selection=15,0,60,1&color=note|precalc_ch01_introduction_to_functions, p.17]]
> > *If no two different $x$ correspond to the same $y$, the function is called injective, or one-to-one (一對一). To be more precise, $f(x_1) = f(x_2)$ implies $x_1 = x_2$.*

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=17&selection=68,0,68,85&color=important|precalc_ch01_introduction_to_functions, p.17]]
> > *Horizontal Line Test. If every horizontal line intersects the graph at most once, the function is injective.*

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=17&selection=81,0,83,85&color=note|precalc_ch01_introduction_to_functions, p.17]]
> > *The vertical line test must be satisfied by any graph of a function. The horizontal line test only needs to be satisfied by one-to-one functions.*

| Test | Line | Passing means |
|---|---|---|
| Vertical line test | $x = c$ | The graph is a function. |
| Horizontal line test | $y = c$ | The function is one-to-one. |

To prove "not one-to-one", find two different inputs with the same output. To prove "one-to-one", solve $y_0 = f(x)$ and show that only one $x$ exists.

> [!example] One-to-One or Not
> - $f(x) = x^2$ is **not** one-to-one. Here $f(1) = f(-1) = 1$. The line $y = 1$ meets the graph twice ([[precalc_ch01_introduction_to_functions.pdf#page=17|Figure 5.1, p.17]]).
> - $f(x) = 2x + 1$ is one-to-one. The equation $y_0 = 2x + 1$ has the single solution $x = \frac{y_0 - 1}{2}$ ([[precalc_ch01_introduction_to_functions.pdf#page=17|Figure 5.2, p.17]]).

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=17&selection=348,0,371,2&color=note|precalc_ch01_introduction_to_functions, p.17]]
> > *If every $y$ in the codomain is an outcome of the function $f$, the function $f$ is called surjective, or onto (映成).*

Onto means the range equals the codomain.

> [!example] Onto or Not, with $f : \mathbb{R} \to \mathbb{R}$
> - $f(x) = x^3$ is onto. For any $y$, set $x = \sqrt[3]{y}$. The cube root works on every real number.
> - $f(x) = x^2$ is not onto. No real $x$ gives $x^2 = -1$.
>
> ([[precalc_ch01_introduction_to_functions.pdf#page=17|p.17]])

> [!PDF|red] [[precalc_ch01_introduction_to_functions.pdf#page=17&selection=528,0,550,17&color=red|precalc_ch01_introduction_to_functions, p.17]]
> > *The square of any real number is non-negative. If $y = -1$, it is impossible to find a real number $x$ such that $x^2 = y$. It is not onto.*

> [!note] Non-Negative, Not Positive
> The square of a real number is **non-negative**, not positive, because $0^2 = 0$.

## 5.4 Increasing and Decreasing Functions

An *increasing function* preserves the order of the inputs. A *decreasing function* reverses it.

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=18&selection=36,0,96,34&color=note|precalc_ch01_introduction_to_functions, p.18]]
> > - *If $f(x_1) \leq f(x_2)$ for all $x_1 < x_2$, $f$ is an increasing function.*
> > - *If $f(x_1) < f(x_2)$ for all $x_1 < x_2$, $f$ is a strictly increasing function.*

> [!PDF|note] [[precalc_ch01_introduction_to_functions.pdf#page=18&selection=124,0,184,34&color=note|precalc_ch01_introduction_to_functions, p.18]]
> > - *If $f(x_1) \geq f(x_2)$ for all $x_1 < x_2$, $f$ is a decreasing function.*
> > - *If $f(x_1) > f(x_2)$ for all $x_1 < x_2$, $f$ is a strictly decreasing function.*

The difference is the equal sign. A constant function is increasing and decreasing at once, but not strictly.

> [!PDF|yellow] [[precalc_ch01_introduction_to_functions.pdf#page=18&selection=188,0,205,33&color=yellow|precalc_ch01_introduction_to_functions, p.18]]
> > *If $a > 1$, the exponential function $a^x$ and the logarithmic function $\log_a x$ are strictly increasing functions.*

> [!PDF|yellow] [[precalc_ch01_introduction_to_functions.pdf#page=18&selection=262,19,283,33&color=yellow|precalc_ch01_introduction_to_functions, p.18]]
> > *If $0 < a < 1$, the exponential function $a^x$ and the logarithmic function $\log_a x$ are strictly decreasing functions.*

A strictly monotonic function is always one-to-one. Two different inputs are ordered, so their outputs are ordered too. This link is outside the course material, but it explains the next section.

---
# 6. Inverse Functions

## 6.1 Inverse for One-to-One Functions

An *inverse function* runs a function backward. It takes an output $y$ and returns the input $x$ that produced it.

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=19&selection=113,0,125,30&color=important|precalc_ch01_introduction_to_functions, p.19]]
> > *By the definition of a function, for each $y$ only one $x$ is assigned to this $y$. The function should be one-to-one.*

The inverse of $f$ is written $f^{-1}$ ([[precalc_ch01_introduction_to_functions.pdf#page=19|p.19]]).

> [!warning] $f^{-1}$ Is Not a Reciprocal
> $f^{-1}(x)$ means the inverse function. It is not $\frac{1}{f(x)}$. This notation note is outside the course material.

> [!example] Inverse of $f(x) = x + 1$
> Solve $y = x + 1$ for $x$. The result is $x = y - 1$, so $f^{-1}(y) = y - 1$. Rename the variable to get $f^{-1}(x) = x - 1$ ([[precalc_ch01_introduction_to_functions.pdf#page=19|p.19]]).

## 6.2 Inverse for General Functions

A function that is not one-to-one has no inverse on its whole domain.

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=19&selection=308,25,310,48&color=important|precalc_ch01_introduction_to_functions, p.19]]
> > *However, we can choose a smaller domain such that the function is one-to-one, and we can find the inverse function.*

> [!example] Inverses of $f(x) = x^2$
>
> | Restricted domain | Range | Inverse |
> |---|---|---|
> | $\{x \mid x \geq 0\}$ | $\{y \mid y \geq 0\}$ | $f^{-1}(x) = \sqrt{x}$ |
> | $\{x \mid x \leq 0\}$ | $\{y \mid y \geq 0\}$ | $f^{-1}(x) = -\sqrt{x}$ |
>
> ([[precalc_ch01_introduction_to_functions.pdf#page=19|p.19]])

> [!PDF|red] [[precalc_ch01_introduction_to_functions.pdf#page=19&selection=569,0,582,15&color=red|precalc_ch01_introduction_to_functions, p.19]]
> > *The function $f(x) = x^2$ does not have an inverse since it is not one-to-one.*

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=19&selection=582,25,619,43&color=important|precalc_ch01_introduction_to_functions, p.19]]
> > *If we restrict it to the set $\{x \in \mathbb{R} \mid x \geq 0\}$ or $\{x \in \mathbb{R} \mid x \leq 0\}$, it becomes one-to-one and it has an inverse.*

The common shorthand $f^{-1}(x) = \sqrt{x}$ silently picks the first restriction. The same holds for any even power such as $x^4$ and $x^6$ ([[precalc_ch01_introduction_to_functions.pdf#page=19|p.19]]).

## 6.3 Constructing an Inverse Function

> [!PDF|important] [[precalc_ch01_introduction_to_functions.pdf#page=20&selection=12,0,56,1&color=important|precalc_ch01_introduction_to_functions, p.20]]
> > 1. *Choose the domain such that the function is one-to-one on this domain.*
> > 2. *Determine the range corresponding to the new domain. For any $y$ in the range, we can find the $x$. This will be the domain of the inverse function.*
> > 3. *Solve $x$ in terms of $y$ to obtain the function.*
> > 4. *Usually, we swap the variables $x$ and $y$ to make $x$ the independent variable and write the function as $f^{-1}(x)$.*

```mermaid
flowchart LR
    A["Restrict domain<br>so f is one-to-one"] --> B["Find the range<br>= domain of f⁻¹"]
    B --> C["Solve y = f(x)<br>for x"]
    C --> D["Swap x and y<br>write f⁻¹(x)"]
```

The domain and range trade places. The domain of $f^{-1}$ is the range of $f$. The range of $f^{-1}$ is the domain of $f$.

> [!example] Inverses of $x^k$ and $a^x$
>
> | $f(x)$ | Condition | Inverse | Domain of $f^{-1}$ |
> |---|---|---|---|
> | $x^k$ | $k$ odd | $f^{-1}(x) = \sqrt[k]{x}$ | $\mathbb{R}$ |
> | $x^k$ | $k$ even, restrict to $x \geq 0$ | $f^{-1}(x) = \sqrt[k]{x}$ | $\{x \mid x \geq 0\}$ |
> | $a^x$ | $a > 0$, $a \neq 1$ | $f^{-1}(x) = \log_a x$ | $\{x \mid x > 0\}$ |
>
> ([[precalc_ch01_introduction_to_functions.pdf#page=20|p.20]])

> [!PDF|yellow] [[precalc_ch01_introduction_to_functions.pdf#page=20&selection=335,2,337,82&color=yellow|precalc_ch01_introduction_to_functions, p.20]]
> > *For the inverse function, the domain is the new range and the range is the new domain.*

[[Root Functions]] and [[Exponential and Logarithmic Functions]] build on these two inverses.

---
# Practice Questions

Each question is an exercise from the chapter. Claude worked out the answers, so they are outside the course material.

> [!question]- Exercise 2.2.2. Piecewise Form of $\sqrt{x^2}$
> Write $f(x) = \sqrt{x^2}$ as a piecewise function.
>
> The domain is $\mathbb{R}$, because $x^2 \geq 0$ for every $x$. The square root returns the non-negative root. So $\sqrt{x^2} = |x|$, which is $x$ for $x \geq 0$ and $-x$ for $x < 0$.

> [!question]- Exercise 3.1.1. Domain of a Product
> Find the domain of $f(x) = 3^x \cdot \sqrt{x^2 - 4}$.
>
> The factor $3^x$ accepts every real $x$. The square root needs $x^2 - 4 \geq 0$. So the domain is $\{x \mid x \leq -2\} \cup \{x \mid x \geq 2\}$.

> [!question]- Exercise 3.2.1. Domain of $\log(\log x)$
> Find the domain of $f \circ g$ with $f(x) = g(x) = \log x$.
>
> The inner $\log x$ needs $x > 0$. The outer $\log$ needs $\log x > 0$, so $x > 1$. The domain is $\{x \mid x > 1\}$.

> [!question]- Exercise 4.1.1. Translate a Quadratic
> Move the graph of $f(x) = 2x^2 + 5x + 2$ right by $2$ units.
>
> Replace $x$ with $x - 2$.
> $$f(x - 2) = 2(x - 2)^2 + 5(x - 2) + 2 = 2x^2 - 3x.$$

> [!question]- Exercise 4.3.1. Reflect the Sine Function
> Reflect $\sin x$ in the $x$-axis and in the $y$-axis. Compare the results.
>
> The $x$-axis reflection gives $-\sin x$. The $y$-axis reflection gives $\sin(-x) = -\sin x$. The two results are equal, because $\sin x$ is odd.

> [!question]- Exercise 5.1. Period of $x - [x]$
> Find the period of $f(x) = x - [x]$.
>
> The period is $1$. For any integer shift, $[x - 1] = [x] - 1$. So $f(x - 1) = (x - 1) - ([x] - 1) = f(x)$.

> [!question]- Exercise 5.2. Is the Floor Function Increasing?
> Is $[x]$ increasing? Is it strictly increasing?
>
> It is increasing. If $x_1 < x_2$, then $[x_1] \leq [x_2]$. It is not strictly increasing. For example, $[0.2] = [0.5] = 0$.

> [!question]- Exercise 6.1.3. Inverse of a Rational Function
> Find the domain, range and inverse of $f(x) = \frac{2x - 1}{x + 3}$.
>
> 1. The domain is $\{x \mid x \neq -3\}$.
> 2. Solve $y = \frac{2x - 1}{x + 3}$ for $x$. This gives $x = \frac{3y + 1}{2 - y}$, which needs $y \neq 2$. So the range is $\{y \mid y \neq 2\}$.
> 3. Swap the variables. The inverse is $f^{-1}(x) = \frac{3x + 1}{2 - x}$.
> 4. The domain of $f^{-1}$ is $\{x \mid x \neq 2\}$. Its range is $\{y \mid y \neq -3\}$.

---
# Key Takeaways

1. A function assigns **exactly one** output to each input. The vertical line test checks this on a graph.
2. The codomain lists the allowed outputs. The range lists the outputs that really occur.
3. For $f \pm g$ and $fg$, the domain is $D_f \cap D_g$. For $f/g$, also remove the zeros of $g$.
4. $(f \circ g)(x) = f(g(x))$ runs $g$ first. The order matters, and $f \circ g \neq g \circ f$ in general.
5. A change inside $f(\cdot)$ acts on $x$ backward. A change outside acts on $y$ forward. The order of transformations matters.
6. Even means $f(-x) = f(x)$. Odd means $f(-x) = -f(x)$. Every $f$ on $\mathbb{R}$ splits into an even part plus an odd part.
7. Only a one-to-one function has an inverse. Restrict the domain first, and the domain and range then trade places.
