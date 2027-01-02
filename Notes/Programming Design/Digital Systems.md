---
order: 2
status: done
prereq: []
sources:
  - "[[pd_week03_digital_systems.pdf]]"
publish: true
---

**Source Slide: [[pd_week03_digital_systems.pdf]]**

> [!info] How to Read This Note
> Slide quotes follow the PDF++ palette.
> - <span style="color:#086ddd">■</span> **Idea / Definition:** `note` (blue)
> - <span style="color:#bb61e5">■</span> **Solution / Key Idea:** `important` (purple)
> - <span style="color:#ea5252">■</span> **Issue / Limitation:** `red` (red)
> - <span style="color:#ffd000">■</span> **Fact / Result:** `yellow` (yellow)
>
> Each quote links to the exact highlighted range in its source. Teal Supplement blocks hold content outside the course material.

---

A *bit* is a binary digit, which is either `0` or `1`. Computers store only bits, so every number and every character needs a representation in bits.

# 1. Number Systems

## 1.1 The Base-$r$ System

> [!PDF|note] [[pd_week03_digital_systems.pdf#page=5&selection=23,0,82,12&color=note|pd_week03_digital_systems, p.5]]
> > *A number $X$ in a **base-$r$ system** is represented as $X = (a_n a_{n-1} \cdots a_1 a_0 . a_{-1} a_{-2} \cdots a_{-m})_r$. Its value in the base-10 system is the sum of every digit times its power of $r$.*

Here $r \geq 2$ is an integer, and every digit $a_i \in \{0, 1, \dots, r - 1\}$ has an integer index $i$ from $-m$ to $n$. The *radix point* separates the two parts below.

$$X = \underbrace{a_n r^n + \cdots + a_1 r + a_0}_{\text{integer part } X_I} + \underbrace{a_{-1} r^{-1} + \cdots + a_{-m} r^{-m}}_{\text{fraction part } X_F}$$

> [!PDF|note] [[pd_week03_digital_systems.pdf#page=4&selection=151,0,191,2&color=note|pd_week03_digital_systems, p.4]]
> > - *Each $a_i$ is a **coefficient**, and $r$ is the **base** or **radix**.*
> > - *The leftmost digit is the most significant bit (**MSB**).*
> > - *The rightmost digit is the least significant bit (**LSB**).*

| System | $r$ | Digits | The value $153$ |
|---|---|---|---|
| **Binary** | $2$ | `0`, `1` | $(10011001)_2$ |
| **Octal** | $8$ | `0` to `7` | $(231)_8$ |
| **Decimal** | $10$ | `0` to `9` | $(153)_{10}$ |
| **Hexadecimal** | $16$ | `0` to `9`, then `A` to `F` for $10$ to $15$ | $(99)_{16}$ |

## 1.2 From Base 10 to Base $r$

> [!PDF|important] [[pd_week03_digital_systems.pdf#page=6&selection=32,0,49,1&color=important|pd_week03_digital_systems, p.6]]
> > *A conversion from base $r$ to base $s$ is done by **repeated division for integers** and **repeated multiplication for fractions**.*

By hand, a number in another base is first converted to base 10, because the arithmetic is easiest there.

> [!example] Converting $(153.513)_{10}$ to Octal
> The integer part is divided by $8$ until the quotient is $0$.
>
> | Division | Quotient | Remainder | Digit |
> |---|---|---|---|
> | $153 \div 8$ | $19$ | $1$ | $a_0$ |
> | $19 \div 8$ | $2$ | $3$ | $a_1$ |
> | $2 \div 8$ | $0$ | $2$ | $a_2$ |
>
> The fraction part is multiplied by $8$, and only the new fraction part enters the next round.
>
> | Multiplication | Integer part | New fraction part | Digit |
> |---|---|---|---|
> | $0.513 \times 8 = 4.104$ | $4$ | $0.104$ | $a_{-1}$ |
> | $0.104 \times 8 = 0.832$ | $0$ | $0.832$ | $a_{-2}$ |
> | $0.832 \times 8 = 6.656$ | $6$ | $0.656$ | $a_{-3}$ |
> | $0.656 \times 8 = 5.248$ | $5$ | $0.248$ | $a_{-4}$ |
>
> Together, $(153.513)_{10} \approx (231.4065)_8$, where the digits after $a_{-4}$ are neglected.

> [!warning] The Two Parts Are Read in Opposite Directions
> Division gives the digit next to the radix point first, so the remainders are read from **bottom to top**. Multiplication also starts next to the radix point, so the integer parts are read from **top to bottom**.

> [!note]- Proof: Why the Remainders and the Integer Parts Are the Digits
> **Integer part.** Factoring $r$ out of every term except $a_0$ gives
>
> $$X_I = r \, (\underbrace{a_n r^{n-1} + \cdots + a_2 r + a_1}_{\text{quotient}}) + \underbrace{a_0}_{\text{remainder}}.$$
>
> Since $0 \leq a_0 < r$, the remainder is $a_0$. The quotient has the same form, so dividing it by $r$ gives $a_1$, and so on.
>
> **Fraction part.** Multiplying by $r$ gives
>
> $$X_F \, r = \underbrace{a_{-1}}_{\text{integer part}} + \underbrace{a_{-2} r^{-1} + \cdots + a_{-m} r^{-m+1}}_{\text{new fraction part}}.$$
>
> Each digit is at most $r - 1$, so the geometric series bounds the new fraction part by
>
> $$(r - 1)(r^{-1} + \cdots + r^{-m+1}) = 1 - r^{-m+1} < 1.$$
>
> So the integer part is exactly $a_{-1}$, and the same step on the new fraction part gives $a_{-2}$.

> [!supplement] Supplement: Why `0.1` Is Never Exact in Binary
> Repeated multiplication may never reach $0$, so a short decimal fraction can need infinitely many bits. For $0.1$, the fraction part $0.2$ returns after four more rounds.
>
> | Round | Multiplication | Bit |
> |---|---|---|
> | 1 | $0.1 \times 2 = 0.2$ | `0` |
> | 2 | $0.2 \times 2 = 0.4$ | `0` |
> | 3 | $0.4 \times 2 = 0.8$ | `0` |
> | 4 | $0.8 \times 2 = 1.6$ | `1` |
> | 5 | $0.6 \times 2 = 1.2$ | `1` |
>
> The bits `0011` therefore repeat forever, and $(0.1)_{10} = (0.0\overline{0011})_2$. A computer keeps only some of them, which is why a loop counter should be an integer (see [[Selection and Repetition#5. Repetition|Selection and Repetition]]).

## 1.3 Between Base $2^i$ and Base $2^j$

> [!PDF|important] [[pd_week03_digital_systems.pdf#page=12&selection=27,0,41,25&color=important|pd_week03_digital_systems, p.12]]
> > *Conversion between **base $2^i$ and base $2^j$** can be done more quickly.*

One octal digit stands for exactly three bits and one hexadecimal digit for exactly four bits, because $8 = 2^3$ and $16 = 2^4$. So the bits only need to be grouped, starting **from the radix point**.

| From | Grouped bits | To |
|---|---|---|
| $(10111010011)_2$ | `10 111 010 011` | $(2723)_8$ |
| $(10111010011)_2$ | `101 1101 0011` | $(5D3)_{16}$ |
| $(12A7F)_{16}$ | `0001 0010 1010 0111 1111` | $(10010101001111111)_2$ |
| $(10010101001111111)_2$ | `10 010 101 001 111 111` | $(225177)_8$ |

Octal and hexadecimal convert into each other through binary, as the last two rows show. Hexadecimal is also the short form for memory addresses, such as `0x22fd4c` in [[Selection and Repetition#2.2 Variables|Selection and Repetition]], where `0x` marks base 16.

---
# 2. Negative Numbers

## 2.1 Turning Subtraction into Addition

> [!PDF|red] [[pd_week03_digital_systems.pdf#page=15&selection=19,0,38,1&color=red|pd_week03_digital_systems, p.15]]
> > *In our mind, **subtraction** appears to take a different approach from **addition**. This difference will complicate the design of a logical circuit.*

> [!PDF|important] [[pd_week03_digital_systems.pdf#page=15&selection=42,0,59,1&color=important|pd_week03_digital_systems, p.15]]
> > *The problem can be solved if we can represent "negative" numbers so that subtraction becomes **addition to a negative number**.*

For example, $9 - 13$ becomes $9 + (-13)$. But how can $-13$ be written with only `0` and `1`?

From here on, $n$ is the fixed **number of digits**, so a number is written as $a_{n-1} \cdots a_0$. All examples use $n = 8$ bits unless they show another length.

## 2.2 Signed Magnitude

In *signed magnitude*, the first bit is the sign and the other bits are the absolute value. So $9$ is `00001001` and $-9$ is `10001001`.

> [!PDF|yellow] [[pd_week03_digital_systems.pdf#page=16&selection=49,0,55,12&color=yellow|pd_week03_digital_systems, p.16]]
> > *All positive numbers begin with `0`, and all negative numbers begin with `1`.*

> [!PDF|red] [[pd_week03_digital_systems.pdf#page=18&selection=45,0,62,1&color=red|pd_week03_digital_systems, p.18]]
> > *To perform arithmetic operations on signed-magnitude numbers, we need to compare the signs and the magnitudes, and then perform either addition or subtraction. So **this does not simplify the problem**.*

For $9 + (-13)$, the signs differ, so the machine must still calculate $13 - 9$ and attach the sign of $-13$.

## 2.3 Complements

> [!PDF|note] [[pd_week03_digital_systems.pdf#page=19&selection=48,0,77,1&color=note|pd_week03_digital_systems, p.19]]
> > *The **$(r-1)$'s complement** of an $n$-digit number $X$ is $(r^n - 1) - X$.*

> [!PDF|note] [[pd_week03_digital_systems.pdf#page=21&selection=20,0,60,1&color=note|pd_week03_digital_systems, p.21]]
> > *The **$r$'s complement** of an $n$-digit number $X$ is $r^n - X$ if $X \neq 0$, and $0$ if $X = 0$.*

For $X \neq 0$, the $r$'s complement is therefore the $(r-1)$'s complement plus $1$.

| Base | $X$ | $(r-1)$'s complement | $r$'s complement |
|---|---|---|---|
| $10$ | `546700` | `453299` | `453300` |
| $10$ | `012398` | `987601` | `987602` |
| $2$ | `01011000` | `10100111` | `10101000` |
| $2$ | `0110111` | `1001000` | `1001001` |

> [!tip] Binary Complements Without Subtraction
> - **1's complement.** Flip every bit, because $2^n - 1$ is `11...1` and no digit needs a borrow.
> - **2's complement.** Copy the bits from the right up to and including the first `1`, and then flip the rest. For example, `1101100` becomes `0010100`.

> [!PDF|important] [[pd_week03_digital_systems.pdf#page=21&selection=139,0,154,1&color=important|pd_week03_digital_systems, p.21]]
> > *To compute the complement of a number with a radix point:*
> > 1. *__Remove the radix point__.*
> > 2. *Compute the complement of the new number.*
> > 3. *__Restore the radix point__.*

For `01101.101`, the 1's complement is `10010.010` and the 2's complement is `10010.011`.

> [!PDF|yellow] [[pd_week03_digital_systems.pdf#page=23&selection=19,0,26,1&color=yellow|pd_week03_digital_systems, p.23]]
> > *The complement of the complement of $X$ is $X$.*

> [!note] Proof
> - **$(r-1)$'s complement.** $(r^n - 1) - \big((r^n - 1) - X\big) = X$.
> - **$r$'s complement.** $r^n - (r^n - X) = X$ for $X \neq 0$. For $X = 0$, the complement is defined as $0$.

So a complement behaves like a minus sign, because applying it twice changes nothing.

> [!supplement] Supplement: Complements on a Number Circle
> Modulo arithmetic shows why adding a complement is the same as subtracting. Two integers $a$ and $b$ are *congruent modulo $M$*, written $a \equiv b \pmod{M}$, if $a - b$ is a multiple of the positive integer $M$.
>
> An $n$-bit machine keeps only $n$ bits, so it counts modulo $M = 2^n$ and returns to $0$ after $2^n - 1$, like a clock. The circle below shows $n = 4$ and $M = 16$.
>
> ![[pd_week03-NumberCircle.png|420]]
>
> From $5$, moving $3$ steps back and moving $13$ steps forward both end at $2$. So $-3 \equiv 13 \pmod{16}$, and `1101` is the pattern of $-3$.
>
> | $M$ | Subtraction | Adding the complement |
> |---|---|---|
> | $12$, a clock | $9 - 4 = 5$ | $9 + 8 = 17 \equiv 5$ |
> | $16$, for 4 bits | $5 - 3 = 2$ | $5 + 13 = 18 \equiv 2$ |
> | $256$, for 8 bits | $13 - 9 = 4$ | $13 + 247 = 260 \equiv 4$ |
>
> In general, $-X \equiv 2^n - X \pmod{2^n}$, and the right side is the 2's complement of $X$. The 1's complement works in the same way with $M = 2^n - 1$. This view explains the rules in the next sections.
>
> | Rule | Modulo view |
> |---|---|
> | 2's complement ignores the carry out and has one zero | $2^n \equiv 0 \pmod{2^n}$ |
> | 1's complement adds the carry out to the result | $2^n \equiv 1 \pmod{2^n - 1}$ |
> | 1's complement has two zeros | $2^n - 1 \equiv 0 \pmod{2^n - 1}$ |
> | $64 + 96$ gives $-96$ in 8 bits | $160 \equiv -96 \pmod{256}$ |

## 2.4 Three Representations of Signed Numbers

A positive number looks the same in all three systems, and only the pattern of $-X$ differs.

| Value | Signed magnitude | Signed 1's complement | Signed 2's complement |
|---|---|---|---|
| $127$ | `01111111` | `01111111` | `01111111` |
| $9$ | `00001001` | `00001001` | `00001001` |
| $0$ | `00000000` | `00000000` | `00000000` |
| $-0$ | `10000000` | `11111111` | Same as $0$ |
| $-9$ | `10001001` | `11110110` | `11110111` |
| $-127$ | `11111111` | `10000000` | `10000001` |
| $-128$ | Not possible | Not possible | `10000000` |
| Range for $n$ bits | $-2^{n-1} + 1$ to $2^{n-1} - 1$ | $-2^{n-1} + 1$ to $2^{n-1} - 1$ | $-2^{n-1}$ to $2^{n-1} - 1$ |

The first bit still shows the sign in every system. The 2's complement has only one zero, so the free pattern `10000000` can represent one more negative number.

> [!supplement] Supplement: Reading a 2's-Complement Pattern Directly
> A negative pattern can be read without computing its complement, because only the first bit has a negative weight.
>
> $$X = \underbrace{-a_{n-1} 2^{n-1}}_{\text{sign bit}} + \underbrace{a_{n-2} 2^{n-2} + \cdots + a_1 2 + a_0}_{\text{other bits}}$$
>
> | Pattern | Calculation | Value |
> |---|---|---|
> | `11110111` | $-128 + 64 + 32 + 16 + 4 + 2 + 1$ | $-9$ |
> | `10000000` | $-128$ | $-128$ |
>
> The second row explains why `10000000` is $-128$, although $+128$ has no 8-bit pattern.

---
# 3. Subtraction with Complements

Assume that $X, Y > 0$. Assume also that the true result is in the range of $n$ bits. A *carry out* is a `1` that leaves the $n$-bit result on the left side, and its weight is $2^n$.

## 3.1 With the 1's Complement

> [!PDF|important] [[pd_week03_digital_systems.pdf#page=26&selection=97,0,174,14&color=important|pd_week03_digital_systems, p.26]]
> > *For $-X + Y$ with $X < Y$, there will be **a carry**. To obtain $Y - X$, we discard the carry and **add $1$** to the result.*

This step is the *end-around carry*, and $-X + (-Y)$ needs it too.

| Case | Sum of the patterns | Carry out | Final result |
|---|---|---|---|
| $X + Y$ | $X + Y$ | No | $X + Y$ |
| $-X + Y$ with $X \geq Y$ | $(2^n - 1) - (X - Y)$ | No | 1's complement of $X - Y$ |
| $-X + Y$ with $X < Y$ | $2^n + (Y - X) - 1$ | Yes, so add $1$ | $Y - X$ |
| $-X + (-Y)$ | $2^n + \big((2^n - 1) - (X + Y)\big) - 1$ | Yes, so add $1$ | 1's complement of $X + Y$ |

After $2^n$ is discarded, both sums with a carry are too small by exactly $1$, so adding $1$ repairs them.

> [!example] $-9 + 13$ and $-9 - 13$ with the 1's Complement
>
> ```text
>     11110110   -9             11110110   -9
>   + 00001101   +13          + 11110010   -13
>   ----------                ----------
>   1 00000011                1 11101000
>   +        1                +        1
>   ----------                ----------
>     00000100   +4             11101001   -22
> ```

## 3.2 With the 2's Complement

> [!PDF|important] [[pd_week03_digital_systems.pdf#page=31&selection=41,0,150,1&color=important|pd_week03_digital_systems, p.31]]
> > *For $-X + Y$, the sum of the patterns is $2^n - (X - Y)$.*
> > - *Case $X > Y$: there will be no carry out, and the result is the 2's complement of $X - Y$.*
> > - *Case $X \leq Y$: there will be a carry out, and the result after discarding it is $Y - X$.*

> [!PDF|important] [[pd_week03_digital_systems.pdf#page=32&selection=33,0,106,1&color=important|pd_week03_digital_systems, p.32]]
> > *For $-X + (-Y)$, there will be a carry out, and the result after discarding it is the 2's complement of $X + Y$.*

No extra $1$ is needed, because $-X$ is stored as $2^n - X$ and discarding the carry removes exactly $2^n$. So one rule covers every case, which is to **add the patterns and ignore the carry out**.

| Calculation | Patterns | Carry out | Result |
|---|---|---|---|
| $9 + 13$ | `00001001 + 00001101` | `0` | `00010110`, which is $22$ |
| $9 - 13$ | `00001001 + 11110011` | `0` | `11111100`, which is $-4$ |
| $-9 + 13$ | `11110111 + 00001101` | `1` | `00000100`, which is $4$ |
| $-9 - 13$ | `11110111 + 11110011` | `1` | `11101010`, which is $-22$ |

## 3.3 Comparison of the Three Systems

> [!PDF|yellow] [[pd_week03_digital_systems.pdf#page=33&selection=19,0,58,23&color=yellow|pd_week03_digital_systems, p.33]]
> > - *Signed magnitude is useful in ordinary arithmetic, but **awkward in computer arithmetic**.*
> > - *Signed 1's complement was used in old computers, but is now seldom used.*
> > - *Signed 2's complement is **used in most computers**.*

| System | Zeros | How to add two numbers |
|---|---|---|
| Signed magnitude | 2 | Compare the signs and magnitudes, then add or subtract |
| Signed 1's complement | 2 | Add, then add the carry out to the result |
| Signed 2's complement | 1 | Add, then ignore the carry out |

---
# 4. Overflow

> [!PDF|red] [[pd_week03_digital_systems.pdf#page=36&selection=19,0,63,11&color=red|pd_week03_digital_systems, p.36]]
> > *With 8 bits, we can represent only $-128$ to $+127$, so the results of $64 + 96$ and $-64 - 96$ cannot be represented. This problem is called **overflow**.*

| Calculation | Patterns | Carry out | 8-bit result | True result |
|---|---|---|---|---|
| $64 + 96$ | `01000000 + 01100000` | `0` | `10100000`, which is $-96$ | $160$ |
| $-64 - 96$ | `11000000 + 10100000` | `1` | `01100000`, which is $96$ | $-160$ |

Each wrong result differs from the true one by exactly $2^8 = 256$, which is the number of 8-bit patterns.

> [!PDF|yellow] [[pd_week03_digital_systems.pdf#page=36&selection=67,0,163,9&color=yellow|pd_week03_digital_systems, p.36]]
> > *When adding two $n$-bit numbers $X$ and $Y$ (including the sign bit), **overflow** occurs in two cases.*
> > - *$X, Y \geq 0$ and $X + Y > 2^{n-1} - 1$.*
> > - *$X, Y < 0$ and $X + Y < -2^{n-1}$.*
> >
> > *Overflow cannot occur if one of them is positive and the other is negative.*

> [!note] Proof: No Overflow with Different Signs
> Assume that $Y < 0 \leq X$. Then $Y \leq X + Y < X$, so the sum lies between two numbers that are both in the range.

> [!PDF|important] [[pd_week03_digital_systems.pdf#page=37&selection=19,0,21,68&color=important|pd_week03_digital_systems, p.37]]
> > *Overflow can be detected by examining the most significant bit of the result.*

If $X$ and $Y$ have the same sign bit but the result has the other one, overflow has occurred.

> [!warning] A Carry Out Is Not an Overflow
> The carry out says nothing about overflow in 2's complement.
>
> | Calculation | Carry out | Overflow |
> |---|---|---|
> | $-9 + 13$ | `1` | No |
> | $64 + 96$ | `0` | Yes |
> | $-64 - 96$ | `1` | Yes |

> [!warning] Keep All $n$ Bits After Discarding the Carry
> The 9-bit sum of $-64 - 96$ is `101100000`, and only its first bit is discarded. The result is `01100000`, which is $96$. Dropping one more `0` at the end gives `0110000`, which is $48$ and wrong.

The integer types of C++ have a fixed number of bits, so they can overflow too (see [[Variables and Arrays]]).

---
# 5. Binary Codes

## 5.1 How Many Bits Are Needed

> [!PDF|note] [[pd_week03_digital_systems.pdf#page=38&selection=19,0,19,65&color=note|pd_week03_digital_systems, p.38]]
> > *Binary codes can be established for any set of discrete elements.*

For example, two bits can name white as `00`, red as `01`, blue as `10` and black as `11`.

> [!PDF|important] [[pd_week03_digital_systems.pdf#page=38&selection=23,0,49,5&color=important|pd_week03_digital_systems, p.38]]
> > *Using $n$ bits, we can represent at most $2^n$ distinct elements. So, to represent $m$ distinct objects, we need at least $\lceil \log_2 m \rceil$ bits.*

The ten digits `0` to `9` need $\lceil \log_2 10 \rceil = 4$ bits, because $2^3 = 8$ patterns are too few.

## 5.2 ASCII

> [!PDF|note] [[pd_week03_digital_systems.pdf#page=39&selection=19,0,40,38&color=note|pd_week03_digital_systems, p.39]]
> > *__ASCII__ (American Standard Code for Information Interchange) originally used 7 bits to code 128 characters. Because most digital systems handle 8 bits (a byte) more efficiently, an 8-bit version has also been developed.*

| Codes | Characters |
|---|---|
| 0 to 31, and 127 | 33 non-printing characters, such as the newline `\n` with code 10 |
| 32 | Space |
| 48 to 57 | `0` to `9` |
| 65 to 90 | `A` to `Z` |
| 97 to 122 | `a` to `z` |
| The other codes from 33 to 126 | Punctuation and symbols |

The codes 32 to 126 are the 95 printable characters. A digit character is not its value, since the character `0` has the code 48.

## 5.3 Error Detection with a Parity Bit

> [!PDF|note] [[pd_week03_digital_systems.pdf#page=40&selection=21,0,30,1&color=note|pd_week03_digital_systems, p.40]]
> > *An **error-detecting code** is a binary code that can detect errors during data transmission. The most common way to achieve this is by means of a **parity bit**.*

> [!PDF|note] [[pd_week03_digital_systems.pdf#page=40&selection=34,0,45,1&color=note|pd_week03_digital_systems, p.40]]
> > *A parity bit is an extra bit included in a binary code to make the total number of 1's transmitted either odd (**odd parity**) or even (**even parity**).*

| Message | Number of 1's | Odd parity bit | Even parity bit |
|---|---|---|---|
| `0010` | 1 | `0` | `1` |
| `0110` | 2 | `1` | `0` |
| `1110` | 3 | `0` | `1` |
| `1010` | 2 | `1` | `0` |

The transmitter generates the parity bit, and the receiver counts the 1's again.

```mermaid
flowchart TD
    A["Source"] -->|"message"| B["Parity Generator"]
    A -->|"message"| C["Parity Detector"]
    B -->|"parity bit"| C
    C -->|"parity<br>matches"| D["Destination"]
    C -->|"parity<br>differs"| E["Error"]
```

> [!supplement] Supplement: What a Parity Bit Cannot Do
> A parity bit misses some errors, because it only shows whether the number of flipped bits is odd. With even parity, `0110` is sent as `0110 0`.
>
> | Received | Flipped bits | Number of 1's | Detected? |
> |---|---|---|---|
> | `0100 0` | 1 | 1 | Yes |
> | `0101 0` | 2 | 2 | No |
>
> Even a detected error cannot be corrected, because the parity bit does not show which bit is wrong.

---
# Key Takeaways

1. The value of a base-$r$ number is the sum of each digit times its power of $r$.
2. Repeated division gives the integer digits from the right. Repeated multiplication gives the fraction digits from the left.
3. One octal digit is three bits, and one hexadecimal digit is four bits.
4. Complements turn subtraction into addition, so one adding circuit is enough.
5. In 2's complement, $-X$ is stored as $2^n - X$, and the carry out is ignored.
6. With $n$ bits, 2's complement covers $-2^{n-1}$ to $2^{n-1} - 1$ and has only one zero.
7. Overflow occurs when two numbers with the same sign give a result with the other sign.
8. A code for $m$ objects needs at least $\lceil \log_2 m \rceil$ bits, and one parity bit detects a single flipped bit.
