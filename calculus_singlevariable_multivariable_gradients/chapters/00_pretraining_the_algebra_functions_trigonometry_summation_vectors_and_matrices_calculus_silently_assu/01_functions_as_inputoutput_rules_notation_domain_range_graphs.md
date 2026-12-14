## Functions as input-output rules: notation, domain, range, graphs

### Advance Organizer

**Where you are:** Chapter 0, Unit 1 of 54. Calculus studies how outputs change and accumulate. Every later object (derivative, integral, gradient, Jacobian) is a statement about a **function**, so this is the first thing to get exact.

**What you already use** (one-line refreshers):

- **Order of operations:** work inside parentheses first, then powers and roots, then × and ÷, then + and −.
- **Plotting:** the point $(x, y)$ sits $x$ units across and $y$ units up, and negative values go left or down.
- **Code tracing:** you follow a value into a short program and write down what comes out.

**The problem this unit solves:** you need a precise way to say "when *this* goes in, *that* comes out," and to know when a rule cannot run at all.

> [!question] Entry Prediction  
> A rule named $f$ multiplies its input by itself: $f(x) = x^2$.  
> Before reading on, write down the value of $f(3+2)$ and the value of $f(3) + 2$. Are they the same? Give one sentence of reasoning.

> [!check]- Answer & Why  
> $f(3+2) = f(5) = 25$, but $f(3) + 2 = 9 + 2 = 11$.
>
> **Why:** in $f(3+2)$ the 2 is added *before* the rule runs, so it changes what goes in. In $f(3)+2$ it is added *after*, so it only changes what came out.

---

### Concrete-to-Abstract Model

#### 1. A concrete rule

A print shop charges 5 for setup plus 2 per page. Here is that rule as code:

```python
def cost(pages):
    return 2 * pages + 5
```

Trace it for a few inputs:

| Input: pages | Work | Output: cost |
| --- | --- | --- |
| 0 | 2×0 + 5 | 5 |
| 1 | 2×1 + 5 | 7 |
| 3 | 2×3 + 5 | 11 |

Run it with 3 pages today or next week and you get 11. **One input never produces two different answers.**

#### 2. The name and the notation

A **function** is a rule that gives **exactly one output** for each input it accepts.

We write $f(x)$, read "f of x":

- $f$ is the **name** of the rule.
- $x$ is the **input**.
- $f(x)$ is the **output** for that input.

$f(x)$ does **not** mean "f times x."

```mermaid
flowchart LR
    A["input x"] --> B["rule f"]
    B --> C["output f(x)"]
```

The letter $x$ is only a placeholder. The print-shop rule $f(x) = 2x + 5$ really says:

$$
f(\square) = 2 \times \square + 5
$$

Whatever you put in the parentheses goes into **every** box.

| You write | Fill the box | Result |
| --- | --- | --- |
| $f(3)$ | $2(3)+5$ | $11$ |
| $f(-4)$ | $2(-4)+5$ | $-3$ |
| $f(0.5)$ | $2(0.5)+5$ | $6$ |
| $f(a)$ | $2(a)+5$ | $2a+5$ |
| $f(x+h)$ | $2(x+h)+5$ | $2(x+h)+5$ |

In the last row the input is an **expression** (a piece of math built from numbers and letters). Here $h$ is just another number, often a small "nudge" added to $x$. Leave the parentheses as they are.

**Habit:** always wrap the input in parentheses. If $g(x) = x^2$, then $g(-3) = (-3)^2 = 9$. Writing $-3^2$ would mean "square 3, then make it negative," which gives $-9$.

**Allowed:** two inputs may share an output, since $g(3) = 9$ and $g(-3) = 9$. Each input still has only one answer.

#### 3. Domain and range

- The **domain** is the collection of all inputs the rule accepts.
- The **range** is the collection of all outputs the rule actually produces.

For the print shop, the *situation* limits the domain to $0, 1, 2, 3, \ldots$ pages. The range is $5, 7, 9, 11, \ldots$

The cost 8 is not in the range. Solving $2n + 5 = 8$ gives $n = 1.5$, and you cannot print 1.5 pages in this shop.

When you get a **formula with no situation**, the usual convention is that the domain is every **real number** (any number on the number line) for which every step can be carried out.

Some symbols you will need:

| Symbol | Meaning |
| --- | --- |
| $\neq$ | is not equal to |
| $>$ | is greater than |
| $\ge$ | is greater than or equal to ("at least") |
| $\le$ | is less than or equal to ("at most") |
| $\sqrt{9}$ | the **non-negative** number whose square is 9, which is $3$ only |

Two things commonly break a formula:

1. **Division by zero.** If $1 \div 0$ equaled some number $q$, then $q \times 0$ would have to equal 1. But anything times 0 is 0, so no such $q$ exists.
2. **Even root of a negative** (square root, fourth root, and so on). A positive times a positive is positive, a negative times a negative is positive, and $0 \times 0 = 0$. No real number squared gives $-9$.

Odd roots do not have this problem: the cube root of $-8$ is $-2$.

#### 4. The graph

The **graph** of $f$ is the collection of **all points $(x, f(x))$**. The horizontal position is the input, and the height is the output.

Take $r(x) = \sqrt{x-2}$:

| Input $x$ | $2$ | $3$ | $6$ | $11$ |
| --- | --- | --- | --- | --- |
| Output $r(x)$ | $0$ | $1$ | $2$ | $3$ |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 450 260" role="img" aria-label="Graph of r(x) = square root of (x minus 2) (svg_diagram)">  
 <title>Graph of r(x) = √(x − 2): domain and range (svg_diagram)</title>  
 <rect x="0" y="0" width="450" height="260" fill="`#ffffff`" />  
 <rect x="40" y="30" width="64" height="180" fill="`#eeeeee`" />  
 <text x="72" y="60" font-size="11" text-anchor="middle" fill="`#555555`">no graph</text>  
 <text x="72" y="74" font-size="11" text-anchor="middle" fill="`#555555`">here</text>  
 <line x1="40" y1="210" x2="436" y2="210" stroke="`#222222`" stroke-width="1.5" />  
 <line x1="40" y1="210" x2="40" y2="20" stroke="`#222222`" stroke-width="1.5" />  
 <line x1="104" y1="210" x2="432" y2="210" stroke="`#1f6feb`" stroke-width="5" />  
 <line x1="40" y1="210" x2="40" y2="66" stroke="`#d1570a`" stroke-width="5" />  
 <polyline fill="none" stroke="`#222222`" stroke-width="2.5" points="104,210 105.6,200 112,187.5 120,178 136,165 168,146 200,132 232,120 264,109 296,100 328,91 360,83 392,75 424,68" />  
 <g fill="`#222222`">  
 <circle cx="104" cy="210" r="4" /><circle cx="136" cy="165" r="4" /><circle cx="232" cy="120" r="4" /><circle cx="392" cy="75" r="4" />  
 </g>  
 <g font-size="12" fill="`#222222`">  
 <text x="108" y="202">(2, 0)</text><text x="140" y="180">(3, 1)</text><text x="232" y="138">(6, 2)</text><text x="380" y="62">(11, 3)</text>  
 <text x="40" y="226" text-anchor="middle">0</text><text x="104" y="226" text-anchor="middle">2</text><text x="168" y="226" text-anchor="middle">4</text><text x="232" y="226" text-anchor="middle">6</text><text x="296" y="226" text-anchor="middle">8</text><text x="360" y="226" text-anchor="middle">10</text><text x="424" y="226" text-anchor="middle">12</text>  
 <text x="28" y="169" text-anchor="middle">1</text><text x="28" y="124" text-anchor="middle">2</text><text x="28" y="79" text-anchor="middle">3</text>  
 <text x="270" y="248" text-anchor="middle" fill="`#1f6feb`">blue = domain (inputs)</text>  
 <text x="48" y="24" fill="`#d1570a`">orange = range (outputs)</text>  
 </g>  
</svg>

**Read it:** the point $(6, 2)$ says $r(6) = 2$. The curve continues to the right past the edge of the drawing.

**Why the range is every output $\ge 0$,** step by step:

1. A square root is never negative, so no negative output is possible.
2. Pick any target output $b \ge 0$.
3. Choose the input $x = b^2 + 2$.
4. The inside of the root becomes $b^2 + 2 - 2 = b^2$.
5. So $r(x) = \sqrt{b^2} = b$, because $b$ is not negative.

For example, to get output 10, use input $102$. The curve rises slowly, but it reaches every height.

**The invariant** (what stays true every time): **each input in the domain has exactly one output.**

#### Bridge: two inputs (needed for Physics 02 and Machine Learning)

An input can be a **pair** of numbers. A rectangle's area depends on width $w$ and length $L$:

$$
A(w, L) = w \times L
$$

Start at $A(3, 4) = 12$, then nudge one input at a time by $h = 0.1$:

| Nudge | Calculation | Area added | Geometric picture |
| --- | --- | --- | --- |
| width | $A(3+h, 4) = 3.1 \times 4 = 12.4$ | $0.4$ | a thin strip 4 long |
| length | $A(3, 4+h) = 3 \times 4.1 = 12.3$ | $0.3$ | a thin strip 3 long |

The same nudge has a different effect depending on **which input** receives it. A later unit builds the **gradient**, which records this responsiveness for every input. The **chain rule**, also later, tracks it through calculations with several stages. Machine learning uses both to decide how to adjust a model's numbers. You do not need to compute either one yet.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: $f(x) = \dfrac{6}{x-1}$

| Task | Action | Why |
| --- | --- | --- |
| Find $f(4)$ | $6 \div (4-1) = 2$ | Put 4 in the input slot; parentheses first. |
| Find $f(-1)$ | $6 \div (-1-1) = -3$ | A positive divided by a negative is negative. |
| Find $f(x+h)$ | $\dfrac{6}{(x+h)-1}$ | The whole expression $x+h$ replaces $x$. |
| Find the domain | $x - 1 = 0$ gives $x = 1$, so $x \neq 1$ | Only a zero bottom can break this rule. |
| Graph points | $(4, 2)$ and $(-1, -3)$ | Each is (input, output). No point has $x = 1$. |

**Range, step by step:**

1. Can the output be 0? A fraction is 0 only if its top is 0. The top is 6, so no.
2. Pick any target $b \neq 0$ and set $\dfrac{6}{x-1} = b$.
3. Multiply both sides by $x-1$ to get $6 = b(x-1)$.
4. Divide both sides by $b$ to get $\dfrac{6}{b} = x - 1$.
5. Add 1 to get $x = 1 + \dfrac{6}{b}$.

Every nonzero $b$ has an input that produces it, so **the range is all real numbers except 0**. Check with $b = -3$: the input is $1 + (-2) = -1$, which matches the table.

#### Faded example: your turn

> [!question] Complete the blanks for $g(x) = \sqrt{10 - 2x}$
>
> 1. **Given:** $g(3) = \sqrt{10-6} = \sqrt{4} = 2$.
> 2. $g(-3) =$ ____
> 3. $g(x+h) =$ ____
> 4. **Domain:** the inside equals 0 when $x =$ ____. Try one number on each side: $x=0$ gives inside ____, and $x = 6$ gives inside ____. So the domain is ____.
> 5. **Range:** negative outputs are impossible. To produce a target $b \ge 0$, solve $10 - 2x = b^2$, giving $x =$ ____. So the range is ____.

> [!check]- Answer & Why  
> 2. $g(-3) = \sqrt{10+6} = \sqrt{16} = 4$. Subtracting a negative adds.  
> 3. $g(x+h) = \sqrt{10 - 2(x+h)}$. The parentheses keep the 2 multiplying the **whole** input.  
> 4. The inside is 0 at $x = 5$. At $x=0$ it is $10$ (works), and at $x=6$ it is $-2$ (breaks). The domain is $x \le 5$. The value 5 is included because $\sqrt{0} = 0$ is fine.  
> 5. $x = \dfrac{10 - b^2}{2}$. Every $b \ge 0$ has such an input, so the range is all outputs $\ge 0$. For $b = 4$ the input is $-3$, matching step 2.

**When the "one number on each side" method applies:** it works for simple insides like $x - 2$ or $10 - 2x$, which change sign at only one place. More complicated insides need more care.

#### Misconception 1: "$f(x+h)$ means $f(x) + h$"

It looks tempting because the $+h$ sits near the end in both. The order of actions is different:

```mermaid
flowchart TD
    subgraph P["f(x+h): change the input, then apply the rule"]
        direction LR
        a1["x"] --> a2["add h"] --> a3["apply f"] --> a4["f(x+h)"]
    end
    subgraph Q["f(x) + h: apply the rule, then change the output"]
        direction LR
        b1["x"] --> b2["apply f"] --> b3["add h"] --> b4["f(x) + h"]
    end
```

With $k(x) = 3x + 1$, $x = 2$ and $h = 4$:

- $k(x+h) = k(6) = 19$
- $k(x) + h = 7 + 4 = 11$

The nudge of 4 went through the "times 3" step only in the first case.

**Boundary:** a few special rules make the two agree. For $f(x) = x + 5$, both equal $x + h + 5$. That is a property of that particular rule, not of the notation.

#### Misconception 2: "Any equation with $x$ and $y$ makes $y$ a function of $x$"

> [!question] Predict  
> The equation $x^2 + y^2 = 25$ describes points at distance 5 from $(0,0)$, by the Pythagorean theorem. If the input is $x = 3$, what is the output $y$?

> [!check]- Answer & Why  
> $9 + y^2 = 25$, so $y^2 = 16$. Both $y = 4$ **and** $y = -4$ work. One input has two outputs, so this equation does **not** define $y$ as a function of $x$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 300" role="img" aria-label="Circle of radius 5 crossed twice by the vertical line x = 3 (svg_diagram)">  
 <title>Circle: one input, two outputs (svg_diagram)</title>  
 <rect x="0" y="0" width="300" height="300" fill="`#ffffff`" />  
 <line x1="20" y1="150" x2="285" y2="150" stroke="`#222222`" />  
 <line x1="150" y1="15" x2="150" y2="285" stroke="`#222222`" />  
 <circle cx="150" cy="150" r="110" fill="none" stroke="`#222222`" stroke-width="2" />  
 <line x1="216" y1="20" x2="216" y2="280" stroke="`#d1570a`" stroke-width="2" stroke-dasharray="6 4" />  
 <polyline points="150,150 216,62 216,150" fill="none" stroke="`#1f6feb`" stroke-width="2" />  
 <circle cx="216" cy="62" r="5" fill="`#d1570a`" />  
 <circle cx="216" cy="238" r="5" fill="`#d1570a`" />  
 <g font-size="12" fill="`#222222`">  
 <text x="224" y="60">(3, 4)</text>  
 <text x="224" y="248">(3, −4)</text>  
 <text x="221" y="25">x = 3</text>  
 <text x="178" y="100" fill="`#1f6feb`">5</text>  
 <text x="180" y="164" fill="`#1f6feb`">3</text>  
 <text x="220" y="112" fill="`#1f6feb`">4</text>  
 </g>  
</svg>

**Graph test:** a graph shows $y$ as a function of $x$ only if **no vertical line meets it more than once**. A vertical line holds the input fixed, so two hits mean two outputs.

**Boundary:** the top half alone, $y = \sqrt{25 - x^2}$, **is** a function, with inputs from $-5$ to $5$. Some equations do define functions: $y - 2x = 1$ rearranges to $y = 2x + 1$.

---

### Exit Check (Production & Transfer)

Work these on paper with everything above hidden. Open each answer only after writing yours.

> [!question] 1. Explain the cause  
> (a) Why is $y = x^2$ a function of $x$, while $x = y^2$ does not make $y$ a function of $x$?  
> (b) A graph passes through $(2, 7)$ and $(5, 7)$. What are $m(2)$ and $m(5)$? Does this stop $m$ from being a function?

> [!check]- Answer & Why  
> (a) In $y = x^2$, each input gives one product, so one output. Inputs $2$ and $-2$ sharing output $4$ is allowed. In $x = y^2$, the input $x = 4$ allows $y = 2$ and $y = -2$, so one input has two outputs.
>
> (b) $m(2) = 7$ and $m(5) = 7$. It can still be a function, because these are two **different inputs** sharing an output. The rule forbids only one input with two outputs.

> [!question] 2. A new formula  
> Let $q(x) = \dfrac{\sqrt{x+4}}{x-2}$.  
> (a) Find its domain and justify each restriction.  
> (b) Find $q(0)$, $q(5)$ and $q(-4)$, and write each as a graph point.  
> (c) Write $q(x+h)$ and $q(x) + h$.

> [!check]- Answer & Why  
> (a) The root needs $x + 4$ to be non-negative. It is 0 at $x=-4$. Testing $0$ gives $4$ (works) and testing $-5$ gives $-1$ (breaks), so $x \ge -4$. The bottom is zero at $x = 2$, so $x \neq 2$. Both conditions must hold: $x \ge -4$ **and** $x \neq 2$.
>
> (b) $q(0) = \dfrac{2}{-2} = -1$, point $(0,-1)$. $q(5) = \dfrac{3}{3} = 1$, point $(5,1)$. $q(-4) = \dfrac{0}{-6} = 0$, point $(-4, 0)$. A zero on **top** is fine; only a zero on the bottom breaks division.
>
> (c) $q(x+h) = \dfrac{\sqrt{(x+h)+4}}{(x+h)-2}$, so every $x$ is replaced. $q(x) + h = \dfrac{\sqrt{x+4}}{x-2} + h$, so $h$ is added after the rule finishes.

> [!question] 3. Transfer to a situation  
> A wire of length $P$ is bent into a square, so each side is $P \div 4$.  
> (a) Write the enclosed area as $A(P)$.  
> (b) State the domain for the wire, and compare it with the domain of the formula on its own.  
> (c) Compute $A(20+4)$ and $A(20) + 4$, and explain what each one means.

> [!check]- Answer & Why  
> (a) $A(P) = \left(\dfrac{P}{4}\right)^2$, because the area of a square is side times side.
>
> (b) A real square needs $P > 0$. The formula alone accepts every real number, including negatives, since no step breaks. The **situation** adds the restriction.
>
> (c) $A(24) = 6^2 = 36$ is the area after adding 4 units of wire. $A(20) + 4 = 25 + 4 = 29$ is the original area with 4 square units added afterwards. One changes the input (a length), the other changes the output (an area).

**Ready to move on** when you can do all three unaided, including the reasons. If question 2 or 3(b) fails, revisit domain and range. If any $f(x+h)$ step fails, redo the empty-box method.

---

### Retention Anchors

**Core primitives**

| Idea | Meaning |
| --- | --- |
| Function | exactly one output for each accepted input |
| $f(x)$ | the output of rule $f$ at input $x$ |
| Domain | the inputs the rule accepts |
| Range | the outputs the rule actually produces |
| Graph | all the points $(x, f(x))$ |

**Cause-and-effect links**

- Input goes in parentheses → it replaces **every** copy of the variable.
- $+h$ inside the parentheses → the input changes before the rule runs.
- Zero on the bottom, or an even root of a negative → that input is outside the domain.
- A vertical line hits a graph twice → one input has two outputs → not a function of $x$.

**Boundary conditions**

- Two inputs **may** share an output; one input **may not** have two outputs.
- A real-world situation can shrink the domain beyond what the formula requires.
- $\sqrt{\phantom{x}}$ means the non-negative root only.
