---
order: 1
status: done
prereq: []
sources:
  - "[[pd_week01_introduction.pdf]]"
  - "[[pd_week02_selection_and_repetition.pdf]]"
publish: true
---

**Source Slide**:
- **[[pd_week01_introduction.pdf]]**
- **[[pd_week02_selection_and_repetition.pdf]]**

> [!info] How to Read This Note
> Slide quotes follow the PDF++ palette.
> - <span style="color:#086ddd">■</span> **Idea / Definition:** `note` (blue)
> - <span style="color:#bb61e5">■</span> **Solution / Key Idea:** `important` (purple)
> - <span style="color:#ea5252">■</span> **Issue / Limitation:** `red` (red)
> - <span style="color:#ffd000">■</span> **Fact / Result:** `yellow` (yellow)
>
> Each quote links to the exact highlighted range in its source. Teal Supplement blocks hold content outside the course material.

---

A program normally runs its statements from top to bottom. **Selection** decides whether a group of statements runs, and **repetition** decides how many times it runs.

# 1. The Structure of a C++ Program

## 1.1 Programs and Compilers

> [!PDF|note] [[pd_week01_introduction.pdf#page=3&selection=21,0,39,38&color=note|pd_week01_introduction, p.3]]
> > *A **computer program**, also known as **software**, is a structured combination of data and instructions used to operate a computer to produce a specific result.*

> [!PDF|note] [[pd_week01_introduction.pdf#page=4&selection=41,0,49,67&color=note|pd_week01_introduction, p.4]]
> > - *Machine and assembly languages control the hardware directly, but they are hard to read and program.*
> > - *High-level languages are easy to read and program, but they need a "translator."*

C++ is a high-level language, and its translator is the **compiler**.

> [!PDF|important] [[pd_week01_introduction.pdf#page=4&selection=77,0,91,20&color=important|pd_week01_introduction, p.4]]
> > *A **compiler** translates C++ programs into assembly programs, while an **interpreter** may be used for other high-level programs.*

## 1.2 A First Program

```cpp
#include <iostream>
using namespace std;

int main() {
  cout << "Hello World! \n";
  return 0;
}
```

| Part | Code | Role |
|---|---|---|
| Preprocessor | `#include <iostream>` | Brings in `cout` and `cin` |
| Namespace | `using namespace std;` | Lets `cout` stand for `std::cout` |
| Main function block | `int main() { ... }` | Holds the statements to run |
| Statements | `cout << ...;` and `return 0;` | Print the text, then end the program |

> [!PDF|important] [[pd_week01_introduction.pdf#page=10&selection=19,0,36,31&color=important|pd_week01_introduction, p.10]]
> > *A C++ program always runs from the first line of "**the main function block**" to the last line. This function is named `main()`, and one program has only one.*

> [!PDF|note] [[pd_week01_introduction.pdf#page=10&selection=40,0,45,1&color=note|pd_week01_introduction, p.10]]
> > *A pair of braces (curly brackets) defines a **block**.*

> [!PDF|important] [[pd_week01_introduction.pdf#page=11&selection=43,0,49,2&color=important|pd_week01_introduction, p.11]]
> > *Each C++ statement is ended with a **semicolon** (`;`).*

> [!PDF|note] [[pd_week01_introduction.pdf#page=8&selection=43,0,51,9&color=note|pd_week01_introduction, p.8]]
> > *Some words are C++ **reserved words** (**keywords**), which serve for special purposes.*

| Group | Reserved words | Purpose |
|---|---|---|
| Data types | `bool`, `char`, `short`, `int`, `long`, `unsigned`, `float`, `double` | Declare the type of a variable |
| Boolean values | `true`, `false` | Name the two results of a condition |
| Selection | `if`, `else`, `switch`, `case`, `default` | Choose which statements run |
| Repetition | `while`, `do`, `for` | Run statements again |
| Jumps | `break`, `continue`, `return` | Leave a block, skip to the next round, or end a function |
| Namespaces | `using`, `namespace` | Say where a name comes from |

## 1.3 Header Files

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=4&selection=19,0,56,31&color=note|pd_week02_selection_and_repetition, p.4]]
> > *__Preprocessor__ commands, which begin with `#`, perform some actions **before** the compiler does the translation. The `include` command includes a **header** file, which contains **definitions** of common variables and functions.*

> [!PDF|important] [[pd_week02_selection_and_repetition.pdf#page=5&selection=25,0,61,10&color=important|pd_week02_selection_and_repetition, p.5]]
> > *`iostream` is the part of the C++ **standard library** that provides data input and output, e.g., `cout` and `cin`. Before the compilation, the compiler looks for the `iostream` header file and **copies** its code to replace this line.*

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=6&selection=49,0,55,30&color=note|pd_week02_selection_and_repetition, p.6]]
> > *We may define our own variables and functions in **self-defined header files** and include them by ourselves.*

| Header file | Form |
|---|---|
| Standard library | `#include <iostream>` |
| Self-defined | `#include "C:\myHeader.h"` |

An `#include` line is a preprocessor command and not a statement, so it has no semicolon. [[C++ Strings, Streams, and Headers]] covers self-defined header files.

## 1.4 Namespaces

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=8&selection=20,0,51,3&color=note|pd_week02_selection_and_repetition, p.8]]
> > *A C++ **namespace** is a **collection** (space) of **names** for variables, functions, objects, etc. All items defined in the C++ standard library, such as `cout` and `cin`, are in the namespace `std`.*

A namespace works like the district in an address, which is needed only when two roads share a name.

> [!supplement] Supplement: Why a Namespace Matters
> A namespace lets two parts of a program use the same name for different things. Below, both parts define a function `sum`, which is a named group of statements (see [[Functions in C]]).
>
> ```cpp
> namespace math {
> int sum(int a, int b) { return a + b; }
> }  // namespace math
>
> namespace shop {
> int sum(int price, int count) { return price * count; }
> }  // namespace shop
> ```
>
> | Code | Result |
> |---|---|
> | `math::sum(2, 3)` | `5` |
> | `shop::sum(2, 3)` | `6` |
> | Both functions without a namespace | Error, because `sum` is defined twice |
> | `sum(2, 3)` after opening both namespaces | Error, because the call is ambiguous |
>
> The last row shows the risk of `using namespace`, which brings in every name at once.

| Way to reach `cout`                                           | Code                                |
| ------------------------------------------------------------- | ----------------------------------- |
| Open the namespace once                                       | `using namespace std;`, then `cout` |
| Name it each time with the **scope resolution operator** `::` | `std::cout`                         |

---
# 2. Output, Variables and Input

## 2.1 Output with `cout`

> [!PDF|note] [[pd_week01_introduction.pdf#page=12&selection=23,0,45,33&color=note|pd_week01_introduction, p.12]]
> > - *`cout` is a pre-defined object for "**console output**". It sends the data passed to it to the standard display device, typically a computer screen.*
> > - *The **insertion operator** `<<` marks the direction of data flow.*

Characters within double quotation marks form a *string*. Several pieces of data can be chained with `<<` in one statement.

> [!PDF|note] [[pd_week01_introduction.pdf#page=13&selection=29,0,55,38&color=note|pd_week01_introduction, p.13]]
> > *In C++, the symbol "`\`" starts an **escape sequence**, which represents a "special character" that does not exist on the keyboard. For example, the **newline character** `\n` means "changing to a new line".*

| Escape sequence | Effect | Escape sequence | Effect |
|---|---|---|---|
| `\n` | New line | `\\` | Backslash |
| `\t` | Horizontal tab | `\'` | Single quotation mark |
| `\b` | Backspace | `\"` | Double quotation mark |
| `\a` | Alert sound | | |

## 2.2 Variables

> [!PDF|note] [[pd_week01_introduction.pdf#page=19&selection=19,0,27,7&color=note|pd_week01_introduction, p.19]]
> > *A **variable** is a container that stores a value. Once it is declared, the system allocates a **memory space** for it.*

> [!PDF|note] [[pd_week01_introduction.pdf#page=19&selection=35,0,46,66&color=note|pd_week01_introduction, p.19]]
> > *In C++, each variable must have a **data type**, which tells the system how to allocate memory spaces and how to interpret the 0s and 1s stored there.*

Every variable has four attributes, and the program uses the name so that nobody has to remember the address.

| Type | Name | Value | Address |
|---|---|---|---|
| `int` | `my_int` | `10` | `0x22fd4c` |

C++ has ten basic data types. Their byte counts depend on the compiler, and [[Variables and Arrays]] covers the types in detail.

| Category | Types with their bytes |
|---|---|
| Integers | `bool` (1), `char` (1), `short` (2), `int` (4), `long` (4) |
| Unsigned integers | `unsigned short` (2), `unsigned int` (4), `unsigned long` (4) |
| Fractional numbers | `float` (4), `double` (8) |

### Declaration and Initialization

```cpp
int my_int;        // declaration
my_int = 10;       // assignment
int your_int = 5;  // initialization
int a = 1, b = 2;  // two variables of the same type
```

> [!PDF|note] [[pd_week01_introduction.pdf#page=24&selection=67,0,73,22&color=note|pd_week01_introduction, p.24]]
> > *The assignment is called **initialization** if it is done with declaration.*

> [!PDF|red] [[pd_week01_introduction.pdf#page=24&selection=77,0,85,25&color=red|pd_week01_introduction, p.24]]
> > *Without initialization, the variable may be of **any value** (depending on what was left since the last time this space was used)!*

> [!PDF|important] [[pd_week01_introduction.pdf#page=26&selection=79,0,81,36&color=important|pd_week01_introduction, p.26]]
> > *__Always__ initialize your variables (e.g., to 0).*

> [!PDF|yellow] [[pd_week01_introduction.pdf#page=26&selection=50,0,75,1&color=yellow|pd_week01_introduction, p.26]]
> > *A variable's name consists of a consecutive sequence of letters, digits, and the underline symbol "`_`".*
> > - *It cannot begin with a number.*
> > - *It cannot be the same as a C++ **keyword**.*
> > - *It (and the whole C++ world) is **case-sensitive**.*

## 2.3 Assignment and Arithmetic

> [!PDF|note] [[pd_week01_introduction.pdf#page=25&selection=53,0,55,44&color=note|pd_week01_introduction, p.25]]
> > *An **operator** does three things.*
> > 1. *It takes one or a few **operands** as inputs.*
> > 2. *It makes some things happen to them.*
> > 3. *It returns a value.*

> [!PDF|important] [[pd_week01_introduction.pdf#page=25&selection=59,0,90,16&color=important|pd_week01_introduction, p.25]]
> > *For the assignment operation:*
> > - *The two operands are **a variable** (the "l-value") and **a value** (the "r-value").*
> > - *The variable's value will **become the given value**.*
> > - *The **assigned value** will be returned.*

So an assignment is read as "becomes", and the right side is always processed first. The steps below show `num1 = num1 - 1` when `num1` is `13`.

| Step | What the machine does | Value |
|---|---|---|
| 1 | Reads `num1` from its memory space | `13` |
| 2 | Calculates `num1 - 1` in a temporary space without a name | `12` |
| 3 | Stores the result in `num1`, which replaces `13` | `12` |
| 4 | Returns the assigned value, which nothing uses here | `12` |

The same idea holds for `cout << num1 + num2;`, where the calculation comes before the output.

> [!PDF|yellow] [[pd_week01_introduction.pdf#page=27&selection=41,0,60,1&color=yellow|pd_week01_introduction, p.27]]
> > 1. *`num1 + num2` is an addition operation, whose sum is **returned** to the program.*
> > 2. *That returned value is then sent to `cout` through `<<`.*

| Operator               | `+`  | `-`      | `*`      | `/`    | `%`                   |
| ---------------------- | ---- | -------- | -------- | ------ | --------------------- |
| Meaning                | Add  | Subtract | Multiply | Divide | *Modulus* (remainder) |
| Value for `13` and `4` | `17` | `9`      | `52`     | `3`    | `1`                   |

> [!PDF|red] [[pd_week01_introduction.pdf#page=33&selection=37,0,43,14&color=red|pd_week01_introduction, p.33]]
> > *If the inputs of the division operation are both integers, the output will be **truncated** to an integer.*

## 2.4 Input with `cin`

> [!PDF|note] [[pd_week01_introduction.pdf#page=18&selection=31,0,59,1&color=note|pd_week01_introduction, p.18]]
> > *The object `cin` accepts data **input** (by the user or other programs) from the console input, typically the keyboard. To use `cin`, we first need to prepare a "**container**" for the input data, which is a **variable**.*

```cpp
int num1 = 0, num2 = 0;
cout << "Please enter two numbers: ";  // a prompt for the user
cin >> num1 >> num2;
cout << "The sum is " << num1 + num2;
```

The *extraction operator* `>>` sends data from `cin` into a variable. The arrow shows the data flow, so `cout` only works with `<<` and `cin` only works with `>>`.

> [!PDF|note] [[pd_week01_introduction.pdf#page=36&selection=60,0,78,11&color=note|pd_week01_introduction, p.36]]
> > - *The input stream is split into multiple pieces by "enter" and white spaces.*
> > - *Different pieces are sent to different variables.*
> > - *If there are fewer variables than pieces, the remaining pieces wait in an **input buffer** for future `cin` operations.*

> [!supplement]- Supplement: What Does the Program Print for the Input `1.3 4`?
> It prints `The sum is 1`, because an `int` cannot take a fraction. The first `>>` reads `1` and stops at the dot. The second `>>` then meets `.3`, so it fails and sets `num2` to `0`.

---
# 3. Conditions

A *condition* is an operation that returns a Boolean value. Every selection and every loop below depends on one.

## 3.1 Comparison Operators

> [!PDF|note] [[pd_week01_introduction.pdf#page=40&selection=19,0,34,22&color=note|pd_week01_introduction, p.40]]
> > *The operator in `a == b` checks whether its two sides are **equal**. It returns a **Boolean** value, which is true (non-zero) or false (zero).*

The other comparison operators are `!=`, `>`, `<`, `>=` and `<=`.

> [!PDF|red] [[pd_week01_introduction.pdf#page=40&selection=38,0,73,17&color=red|pd_week01_introduction, p.40]]
> > *The operators in `a = 20` and `a == 20` are different!*
> > - *`a = 20` assigns 20 to `a` and then returns the value 20.*
> > - *`a == 20` checks whether `a` equals 20 and then returns **true** or **false**.*

> [!example] Three Conditions After `int a = 0;`
>
> | Code | Returned value | Runs the block? | `a` afterwards |
> |---|---|---|---|
> | `if (a == 1)` | `false` | No | `0` |
> | `if (a = 1)` | `1`, which is true | Yes | `1` |
> | `if (a = 0)` | `0`, which is false | No | `0` |
>
> The compiler accepts all three, so writing `a = 1` for `a == 1` is a logic error (see [[#7.1 Syntax Errors and Logic Errors]]).

## 3.2 Logical Operators

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=24&selection=30,0,34,48&color=note|pd_week02_selection_and_repetition, p.24]]
> > *The "and" operator `&&` returns true if **both** conditions are true, and false otherwise.*

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=26&selection=19,0,25,27&color=note|pd_week02_selection_and_repetition, p.26]]
> > *The "or" operator `||` returns true if **at least** one of the two conditions is true, and false otherwise.*

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=27&selection=17,0,21,17&color=note|pd_week02_selection_and_repetition, p.27]]
> > *The "not" operator `!` returns the **opposite** of the condition.*

> [!PDF|red] [[pd_week02_selection_and_repetition.pdf#page=25&selection=37,0,45,28&color=red|pd_week02_selection_and_repetition, p.25]]
> > *Each of the two conditions must be complete by itself, and they can be combined only with a logical operator.*

> [!warning] Testing Whether `a` Is Between 10 and 20
>
> | Condition | Result |
> |---|---|
> | `a >= 10 && a <= 20` | Correct |
> | `a >= 10 && <= 20` | The compiler rejects it |
> | `10 <= a <= 20` | It compiles, but it is **always true** |
>
> In the last row, `10 <= a` returns `1` or `0` first, and both are at most `20`.

## 3.3 Order of Evaluation

> [!PDF|important] [[pd_week02_selection_and_repetition.pdf#page=28&selection=19,0,46,38&color=important|pd_week02_selection_and_repetition, p.28]]
> > *The `&&` and `||` operators both **associate** the two conditions **from left to right**. If evaluating the first one is enough, the second one is not evaluated at all.*

This is *short-circuit evaluation*. The first condition is enough when it is false for `&&` or true for `||`.

> [!example] Is `b` Assigned After `int a = 0, b = 0;`?
>
> | Condition | First part | Second part | `b` afterwards |
> |---|---|---|---|
> | `(a > 10) && (b = 1)` | False | Skipped | `0` |
> | `(a > 10) \|\| (b = 5)` | False | Evaluated | `5` |

> [!PDF|important] [[pd_week02_selection_and_repetition.pdf#page=28&selection=54,0,58,19&color=important|pd_week02_selection_and_repetition, p.28]]
> > *There is a **precedence** rule for operators.*

> [!supplement] Supplement: Why Parentheses Are Safer
> Parentheses are safer because a wrong guess about precedence usually still compiles, so it becomes a hidden logic error. They also show the intended order to the reader.
>
> | Written | The compiler reads | Probably meant |
> |---|---|---|
> | `!a > 5` | `(!a) > 5`, which is always false | `!(a > 5)` |
> | `p \|\| q && r` | `p \|\| (q && r)` | `(p \|\| q) && r` |

---
# 4. Selection

## 4.1 `if` and `if`-`else`

> [!PDF|note] [[pd_week01_introduction.pdf#page=39&selection=25,0,53,1&color=note|pd_week01_introduction, p.39]]
> > *We use the `if` statement to control the sequence of executions. If the condition returns **true**, the statements are done sequentially. Otherwise, they are skipped.*

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=11&selection=39,0,94,1&color=note|pd_week02_selection_and_repetition, p.11]]
> > *The `if`-`else` statement does different sets of statements, depending on the condition.*
> > - *If the condition returns **true**, do statements 1.*
> > - *If the condition returns **false**, do statements 2.*
> > - *An `else` must have an associated `if`!*

The program below charges 2% on income up to 10000 and 8% on the part above it.

```cpp
if (income <= 10000)
  tax = 0.02 * income;
else
  tax = 0.08 * (income - 10000) + 200;
```

Replacing `else` with `if (income > 10000)` gives the same tax. However, `else` is better, because it needs no second check and leaves no case out.

> [!PDF|important] [[pd_week01_introduction.pdf#page=42&selection=45,0,53,33&color=important|pd_week01_introduction, p.42]]
> > *We may drop `{ }` if, and only if, there is **only one** statement under the `if` statement.*

> [!question]- What Does This Program Print?
> ```cpp
> int a = 0;
> if (a == 1)
>   cout << "he";
>   cout << "re!";
> ```
> It prints `re!`. Without `{ }`, only the first statement belongs to the `if`, and the indentation has no effect.

## 4.2 Nested `if`-`else`

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=13&selection=17,0,37,6&color=note|pd_week02_selection_and_repetition, p.13]]
> > *An `if` or an `if`-`else` statement can be **nested** in an `if` block.*

It can also be nested in an `else` block. The program below finds the smallest of `a`, `b` and `c`.

```cpp
int min = c;
if (a <= b) {
  if (a <= c)
    min = a;
} else {
  if (b <= c)
    min = b;
}
```

> [!PDF|red] [[pd_week02_selection_and_repetition.pdf#page=19&selection=23,0,33,1&color=red|pd_week02_selection_and_repetition, p.19]]
> > *When we drop `{ }`, our programs may be grammatically ambiguous, which is called **the dangling problem** in the field of Programming Languages.*

> [!PDF|important] [[pd_week02_selection_and_repetition.pdf#page=19&selection=37,0,56,2&color=important|pd_week02_selection_and_repetition, p.19]]
> > *To handle this, C++ defines that "one `else` will be paired to the **closest** `if` that has **not** been paired with an `else`."*

> [!question]- May We Drop the Two Pairs of `{ }` Above?
> **No**, because the first `else` would then pair with `if (a <= c)` instead of `if (a <= b)`. For `a = 2`, `b = 1` and `c = 3`, the whole structure is skipped, and `min` wrongly stays `3`.
>
> Dropping them is safe only if every inner `if` has its own `else`.

## 4.3 `else`-`if`

> [!PDF|important] [[pd_week02_selection_and_repetition.pdf#page=21&selection=25,0,66,15&color=important|pd_week02_selection_and_repetition, p.21]]
> > *An `else`-`if` statement is generated by using two nested `if`-`else` statements. It is not logically necessary, but it greatly enhances the **readability** of a program that responds to more than three conditions.*

```cpp
if (a < 10)
  cout << "a < 10.";
else if (a > 10)
  cout << "a > 10.";
else
  cout << "a == 10.";
```

The conditions are checked from top to bottom, and only the block of the first true condition runs.

## 4.4 The Ternary Operator

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=16&selection=69,0,77,11&color=note|pd_week02_selection_and_repetition, p.16]]
> > *The syntax of the **ternary if operator** is `condition ? operation A : operation B`.*

It does operation A if the condition is true and operation B otherwise. This suits a short choice, such as `min = (a <= c ? a : c);`.

> [!PDF|red] [[pd_week02_selection_and_repetition.pdf#page=17&selection=33,0,36,2&color=red|pd_week02_selection_and_repetition, p.17]]
> > *Ternary if operators can also be nested, but this is **not suggested**.*

## 4.5 `switch`-`case`

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=30&selection=17,0,33,29&color=note|pd_week02_selection_and_repetition, p.30]]
> > *The `switch`-`case` statement is the second way of implementing a selection. It is particularly useful for responding to **multiple** values of a single operation.*

The program below finds `d`, the number of days in month `m` of year `y`.

```cpp
switch (m) {
  case 1:
  case 3:
  case 5:
  case 7:
  case 8:
  case 10:
  case 12:
    d = 31;
    break;
  case 4:
  case 6:
  case 9:
  case 11:
    d = 30;
    break;
  case 2:
    if ((y % 400 == 0) || (y % 4 == 0 && y % 100 != 0))
      d = 29;
    else
      d = 28;
    break;
  default:
    d = 0;  // m is not a valid month
}
```

> [!PDF|red] [[pd_week02_selection_and_repetition.pdf#page=30&selection=48,0,51,1&color=red|pd_week02_selection_and_repetition, p.30]]
> > *The operation in `switch ( )` must return an **integer**.*

A `char` also works, because it belongs to the integer types.

> [!PDF|red] [[pd_week02_selection_and_repetition.pdf#page=31&selection=66,0,76,27&color=red|pd_week02_selection_and_repetition, p.31]]
> > *Restrictions on the values after `case`:*
> > - *They cannot be (non-constant) variables.*
> > - *They must be different integers.*

> [!PDF|important] [[pd_week02_selection_and_repetition.pdf#page=31&selection=47,0,62,32&color=important|pd_week02_selection_and_repetition, p.31]]
> > *A `break` marks **the end of a block**, and it is optional in the last section.*

Without a `break`, the execution continues into the next `case`. This is useful for cases that share statements, such as the seven months with 31 days. In other places, it is a mistake.

> [!question]- What Does This Program Print for `a = 10`?
> ```cpp
> switch (a) {
>   case 10:
>     cout << "ten";
>   case 6:
>     cout << "six";
>     break;
> }
> ```
> It prints `tensix`, because no `break` ends the block of `case 10`.

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=33&selection=23,0,35,13&color=note|pd_week02_selection_and_repetition, p.33]]
> > *The `default` block will be executed if no `case` value matches the operation's return value.*

| Statement | Best for |
|---|---|
| `if`-`else` | One condition with two outcomes |
| `else`-`if` | Several conditions, including ranges |
| `? :` | One short choice between two values |
| `switch`-`case` | Many fixed integer values of one operation |

---
# 5. Repetition

## 5.1 `while`

> [!PDF|note] [[pd_week01_introduction.pdf#page=43&selection=25,0,54,6&color=note|pd_week01_introduction, p.43]]
> > *We use the `while` statement to **repeat** several statements. If the condition returns **true**, do the statements sequentially and then go back to check the condition again.*

```cpp
int sum = 0;
int i = 1;
while (i <= 100) {
  sum = sum + i;
  i = i + 1;
}
```

The variable `i` is a *loop counter*. This loop calculates $1 + 2 + \cdots + 100 = 5050$.

| `i` at the check | `i <= 100` | `sum` after the round |
|---|---|---|
| `1` | True | `1` |
| `2` | True | `3` |
| `3` | True | `6` |
| ... | ... | ... |
| `100` | True | `5050` |
| `101` | False | The loop ends |

## 5.2 Updating a Counter

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=42&selection=35,0,58,1&color=note|pd_week02_selection_and_repetition, p.42]]
> > - *`i++` returns the value of `i`, and then increments `i`.*
> > - *`++i` increments `i`, and then returns the incremented value of `i`.*

The same holds for `i--` and `--i`. The order matters only when the returned value is used. For a plain update, Google style prefers `++i`, so the loops in this note use it.

| After `a = 5;` | `a` | `b` |
|---|---|---|
| `b = a++;` | `6` | `5` |
| `b = ++a;` | `6` | `6` |

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=43&selection=42,0,98,2&color=note|pd_week02_selection_and_repetition, p.43]]
> > *For each of the five arithmetic operators, there is a corresponding **self-assignment operator**. For example, `a *= b - 2` means `a = a * (b - 2)` (not `a = a * b - 2`).*

| Short form | `a += b` | `a -= b` | `a *= b` | `a /= b` | `a %= b` |
|---|---|---|---|---|---|
| Meaning | `a = a + b` | `a = a - b` | `a = a * b` | `a = a / b` | `a = a % b` |

> [!PDF|yellow] [[pd_week02_selection_and_repetition.pdf#page=43&selection=102,0,113,6&color=yellow|pd_week02_selection_and_repetition, p.43]]
> > *Typically `a += b` is **faster** than `a = a + b`, etc.*

> [!supplement] Supplement: Is `a += b` Still Faster?
> For an `int`, this claim is out of date. The compiler `g++` 13 produces the same assembly code for both forms, and also for `i++` and `i = i + 1`. So the short form is chosen because it is easier to read.

> [!warning] Do Not Join These Operators
> The statement `a = b+++++c` does not compile, because the compiler reads it as `b++ ++ + c`. Three separate statements, `c++; a = b + c; b++;`, are clear.

## 5.3 `do`-`while`

> [!PDF|red] [[pd_week02_selection_and_repetition.pdf#page=44&selection=17,0,33,15&color=red|pd_week02_selection_and_repetition, p.44]]
> > *When we validate a user input with a `while` statement, a set of the same code must be written twice, so **inconsistency** may arise.*

A `do`-`while` statement runs its block first and checks the condition afterwards, so the code is written once.

```cpp
int exit = 0;
do {
  // do something
  cout << "Press 1 to exit: ";
  cin >> exit;
} while (exit != 1);
```

> [!PDF|important] [[pd_week02_selection_and_repetition.pdf#page=45&selection=25,0,42,10&color=important|pd_week02_selection_and_repetition, p.45]]
> > *Statements in a `do`-`while` loop are always executed **at least once**, and the **semicolon** is needed.*

The semicolon is needed because the statement ends with the condition and not with a block.

## 5.4 `for`

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=48&selection=36,0,56,39&color=note|pd_week02_selection_and_repetition, p.48]]
> > - *`init`: Initialize a **counter variable** here.*
> > - *`cond`: Set up the condition on the counter variable for the loop to continue.*
> > - *`some`: Modify (mostly increment or decrement) the counter variable.*
> > - *`statements`: The things that we really want to do.*

```cpp
for (init; cond; some) {
  statements
}
```

The `init` part runs once. Then each round checks `cond`, runs `statements` and runs `some`.

```mermaid
flowchart TD
    A["init"] -->|"start"| B{"cond"}
    B -->|"true"| C["statements"]
    C -->|"then"| D["some"]
    D -->|"next round"| B
    B -->|"false"| E["End"]
```

The sum from 1 to 100 becomes shorter, because everything about the counter is in one line.

```cpp
int sum = 0;
for (int i = 1; i <= 100; ++i)
  sum = sum + i;
```

> [!PDF|red] [[pd_week02_selection_and_repetition.pdf#page=51&selection=64,0,72,5&color=red|pd_week02_selection_and_repetition, p.51]]
> > *A counter may be a fractional number, but this is not recommended. Use **integers** only!*

A fraction such as `0.1` is not stored exactly, so a check such as `x != 1` may never become false. See [[Variables and Arrays]].

### Multiple Counters

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=50&selection=33,0,51,46&color=note|pd_week02_selection_and_repetition, p.50]]
> > *You may initialize, check and modify **multiple** counters at the same time, with "`,`" separating the operations.*

```cpp
for (int i = 0, j = 0; i < 10 && j > -5; ++i, --j)
  cout << i << " " << j << "\n";
```

> [!warning] A Comma Is Not "And"
> In the condition `i < 10, j > -5`, both parts are evaluated, but only the **last** part decides whether the loop continues. The order `j > -5, i < 10` therefore gives 10 rounds instead of 5. Joining the conditions with `&&` avoids this problem.

### Which Loop to Use

> [!PDF|important] [[pd_week02_selection_and_repetition.pdf#page=51&selection=19,0,26,52&color=important|pd_week02_selection_and_repetition, p.51]]
> > *When you need to execute a loop for **a fixed number of iterations**, use a `for` statement with a counter declared only for the loop.*

| Loop | Number of rounds | Checks the condition |
|---|---|---|
| `for` | Known before the loop | Before each round |
| `while` | Unknown, may be 0 | Before each round |
| `do`-`while` | Unknown, at least 1 | After each round |

## 5.5 Nested Loops

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=56&selection=32,0,42,5&color=note|pd_week02_selection_and_repetition, p.56]]
> > *Nested loops are not always necessary, but they can be helpful, particularly when we need to handle a **multi-dimensional** case.*

```cpp
for (int x = 1; x <= 3; ++x) {
  for (int y = 1; y <= 3; ++y)
    cout << "(" << x << ", " << y << ") ";
  cout << "\n";
}
```

For each `x`, the inner loop runs all its rounds and prints one row.

```text
(1, 1) (1, 2) (1, 3)
(2, 1) (2, 2) (2, 3)
(3, 1) (3, 2) (3, 3)
```

## 5.6 Infinite Loops

> [!PDF|red] [[pd_week02_selection_and_repetition.pdf#page=57&selection=19,0,35,50&color=red|pd_week02_selection_and_repetition, p.57]]
> > - *An infinite loop is a loop that does not terminate.*
> > - *In many cases, it is a **logical error** made by the programmer, so check your program.*
> > - *When your program does not stop, press `<Ctrl + C>`.*

Both `while (true)` and `for (;;)` are infinite, because their conditions never become false.

> [!supplement] Supplement: What `Ctrl + C` Does to an Infinite Loop
> In the console, `Ctrl + C` does not copy text. It asks the operating system to interrupt the running program, which ends the program at once.
>
> This is needed because an infinite loop never ends by itself. The statements after the loop never run, and the loop itself must still be corrected in the code.

## 5.7 `break` and `continue`

> [!PDF|important] [[pd_week02_selection_and_repetition.pdf#page=58&selection=23,0,42,1&color=important|pd_week02_selection_and_repetition, p.58]]
> > - *A `break` statement brings us to **exit the loop** immediately.*
> > - *When `continue` is executed, statements after it in the loop are **skipped**.*

A `break` can end an intentional infinite loop, which is another way to avoid writing the input code twice.

```cpp
int exit = 0;
while (true) {
  // do something
  cout << "Press 1 to exit: ";
  cin >> exit;
  if (exit == 1)
    break;
}
```

The next loop uses `continue` to print the integers from 1 to 100 except the multiples of 10.

```cpp
for (int a = 1; a <= 100; ++a) {
  if (a % 10 == 0)
    continue;
  cout << a << " ";
}
```

> [!warning] Where Does `continue` Jump To?
> In a `for` loop, `continue` runs `some` first and then checks `cond`. In a `while` loop, it goes directly to the condition. So if the counter update comes after `continue`, it is skipped, and the loop may never end.

> [!PDF|important] [[pd_week02_selection_and_repetition.pdf#page=59&selection=23,0,36,1&color=important|pd_week02_selection_and_repetition, p.59]]
> > *The effect of `break` and `continue` is just on **the current level**.*

> [!question]- What Does the Last Line Print?
> ```cpp
> int a = 0, b = 0;
> while (a <= 10) {
>   while (b <= 10) {
>     if (b == 5)
>       break;
>     cout << a * b << "\n";
>     ++b;
>   }
>   ++a;
> }
> cout << a << "\n";
> ```
> It prints `11`. The `break` leaves only the inner loop, so the outer loop still runs until `a` is `11`.
>
> Before that, the program prints `0` five times. Since `b` is never reset, it stays `5`, and the inner loop prints nothing after the first outer round.

> [!PDF|red] [[pd_week02_selection_and_repetition.pdf#page=61&selection=23,0,38,49&color=red|pd_week02_selection_and_repetition, p.61]]
> > *Using `break` gives a loop **multiple exits**, so it becomes harder to track the flow of a program and to know the state after the loop.*

---
# 6. Scope of Variables

> [!PDF|note] [[pd_week02_selection_and_repetition.pdf#page=52&selection=19,0,43,18&color=note|pd_week02_selection_and_repetition, p.52]]
> > *The **scope** (or life cycle) of a variable is where it is "alive" and can be accessed. All the variables you have seen so far live **only in the block** in which they are declared.*

A counter declared in `for ( )` lives only in that loop.

```cpp
for (int i = 0; i < 10; ++i)
  cout << i << " ";
i = 20;  // error, because i is no longer alive
```

> [!PDF|red] [[pd_week02_selection_and_repetition.pdf#page=53&selection=193,0,202,1&color=red|pd_week02_selection_and_repetition, p.53]]
> > *Two variables declared in the **same level** cannot have the same name.*

> [!PDF|important] [[pd_week02_selection_and_repetition.pdf#page=53&selection=170,0,189,18&color=important|pd_week02_selection_and_repetition, p.53]]
> > *This is a good reason to use `for`: all **loops at the same level** may use the **same name** for loop counters.*

> [!question]- What If Two Loops Share One Counter?
> ```cpp
> int i = 0;
> for (; i < 10; ++i)
>   cout << i << " ";
> for (; i < 10; ++i)
>   cout << i << " ";
> ```
> The second loop prints nothing, because `i` is already `10` when it starts.

> [!PDF|important] [[pd_week02_selection_and_repetition.pdf#page=54&selection=19,0,40,11&color=important|pd_week02_selection_and_repetition, p.54]]
> > - *A variable of an existing name is allowed to be declared in an **inner block**.*
> > - *After that, the new variable "**replaces**" the original one in the inner block.*
> > - *The life of the new variable ends when the inner block ends.*

```cpp
int a = 0;
if (a == 0) {
  cout << a << "\n";  // 0
  int a = 10;
  cout << a << "\n";  // 10
}
cout << a << "\n";  // 0
```

The two variables named `a` use different memory spaces, so the outer one keeps its value.

---
# 7. Errors and Style

## 7.1 Syntax Errors and Logic Errors

> [!PDF|note] [[pd_week01_introduction.pdf#page=45&selection=19,0,48,1&color=note|pd_week01_introduction, p.45]]
> > - *A **syntax error** occurs when the program does not follow the standard of the programming language. The compiler detects it.*
> > - *A **logic error** occurs when the program does not run as the programmer expects. Programmers must detect it by themselves, which is called **debugging**.*

> [!PDF|red] [[pd_week01_introduction.pdf#page=51&selection=36,0,45,1&color=red|pd_week01_introduction, p.51]]
> > *A **runtime error** is one kind of logic error, in which the program **cannot terminate as we expect**.*

> [!PDF|red] [[pd_week01_introduction.pdf#page=53&selection=27,0,37,40&color=red|pd_week01_introduction, p.53]]
> > *A **wrong answer** is one kind of logic error, in which the outcome is incorrect.*

Every error leads back to editing, and a wrong answer usually takes the most time to fix.

```mermaid
flowchart TD
    A["Edit"] -->|"source<br>code"| B["Compile"]
    B -->|"syntax<br>error"| A
    B -->|"program"| C["Execute"]
    C -->|"runtime<br>error"| A
    C -->|"outcome"| D["Check the Answer"]
    D -->|"wrong<br>answer"| A
    D -->|"correct"| E["Next Program"]
```

## 7.2 Programming Style

> [!PDF|yellow] [[pd_week01_introduction.pdf#page=56&selection=23,0,29,41&color=yellow|pd_week01_introduction, p.56]]
> > *White spaces, tabs, and new lines do not affect the compilation and execution of a C++ program, except in strings and preprocessor commands.*

So the format exists only for the people who read the program.

> [!PDF|important] [[pd_week01_introduction.pdf#page=57&selection=33,0,57,15&color=important|pd_week01_introduction, p.57]]
> > - *Start a new line after each semicolon.*
> > - *Align paired braces vertically.*
> > - *Indent blocks according to their levels.*
> > - *Give variables understandable names.*
> > - *Declare related variables in the same line.*
> > - *Add proper white spaces and empty lines.*
> > - *Write comments.*

> [!supplement] Supplement: The Google C++ Style in This Note
> The code in this note follows the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html), which differs from the course in four points.
>
> | Topic | Course | Google |
> |---|---|---|
> | Opening brace | On its own line | At the end of the line, as in `if (a <= b) {` |
> | `if`-`else` with one statement | May drop `{ }` | Needs `{ }`, but this note follows the course |
> | Variable names | `yardToInch` | `yard_to_inch` |
> | `using namespace std;` | Used in every program | Not allowed, but this note keeps it for short code |

> [!PDF|note] [[pd_week01_introduction.pdf#page=62&selection=19,0,25,36&color=note|pd_week01_introduction, p.62]]
> > *__Comments__ are programmers' **notes** and will be ignored by the compiler.*

A comment is either the rest of a line after `//` or everything between `/*` and `*/`.

---
# Key Takeaways

1. A C++ program runs the statements of `main()` in order, and each statement ends with a semicolon.
2. A variable needs a data type, and it must always be initialized.
3. `a = b` assigns and returns the value, while `a == b` compares. Both are valid in a condition.
4. `&&` and `||` skip the second condition if the first one is enough.
5. An `else` pairs with the closest unpaired `if`, so `{ }` should be kept in nested structures.
6. A `switch` compares one integer with fixed values, and a missing `break` runs the next `case` too.
7. `for` suits a known number of rounds, `while` an unknown number, and `do`-`while` at least one round.
8. `break` leaves the current loop, and `continue` skips to its next round.
9. A variable lives only in the block where it is declared.
