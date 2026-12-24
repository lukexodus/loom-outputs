## Algebra Moves and Function Composition

### Advance Organizer

**Goal.** By the end you can do three things without help:

1. Read a **function** as an input-output rule.
2. Rewrite an expression by **distributing** (multiplying into brackets) or **factoring** (pulling a shared multiplier out), one justified line at a time.
3. Split a rule such as $(3x-5)^2$ into two simpler rules that run one after the other. This is called **composition**.

**Why this matters.** A neural network is a program that passes numbers through many small rules in a row. To read one, you need to see which rule runs first.

**What you bring:**

- **Arithmetic:** you can work with negatives, fractions and decimals, for example $(-5)\cdot(-5)=25$.
- **Linear equations:** you can do the same operation to both sides to isolate a letter.
- **Line graphs:** you can find an input on the x-axis and read its output on the y-axis.

**Notation used here:**

| You see | It means |
| --- | --- |
| $3x$ or $3 \cdot x$ | 3 times $x$ |
| $u^2$, read "u squared" | $u \cdot u$ |
| $\neq$ | is not equal to |
| expression | a piece of math that works out to a value, such as $3x-5$ |
| term | a piece of an expression separated by $+$ or $-$ |

**When to use these moves.** Use them when you want to change how an expression *looks* without changing the value it gives, or when one complicated rule is easier to read as two simple ones.

> [!question] Entry Prediction  
> Commit to an answer for each before reading on.
>
> 1. Is $(2+3)^2$ equal to $2^2+3^2$?
> 2. You have two rules, "double" and "add 1", and the input 4. Does the order change the result?
> 3. Two formulas give the same result for one test number. Are they proven to be the same?

> [!check]- Answer & Why
>
> 1. **No.** $(2+3)^2 = 5\cdot 5 = 25$, but $2^2+3^2 = 4+9=13$. Squaring the total is different from squaring the parts.
> 2. **Yes.** Double then add 1 gives $9$. Add 1 then double gives $10$. The second rule acts on whatever the first one produced.
> 3. **No.** Two different rules can happen to agree at one input. You will see a false formula pass a test below.

### Conceptual Why + Worked Example

#### Part 1: A function is an input-output rule

Take the rule "triple the number, then subtract 5."

| input $x$ | work | output $f(x)$ |
| --- | --- | --- |
| 0 | $3\cdot 0 - 5$ | $-5$ |
| 1 | $3\cdot 1 - 5$ | $-2$ |
| 2 | $3\cdot 2 - 5$ | $1$ |
| 4 | $3\cdot 4 - 5$ | $7$ |

We write this as $f(x) = 3x-5$. The symbol $f(x)$ is read "f of x" and means "the output of rule $f$ for input $x$." It does **not** mean $f$ times $x$. On an x-y graph this rule is a straight line, and reading the line at $x=2$ gives height $1$.

A **function** gives exactly one output for each allowed input. Two different inputs may share an output: squaring sends both $3$ and $-3$ to $9$.

In Python, the same rule is:

```python
def f(x):
    return 3 * x - 5
```

The letter is only a placeholder. $f(x)=3x-5$ and $f(t)=3t-5$ are the same rule.

#### Part 2: Distributing and factoring

Start with numbers. To find $3 \cdot 14$, you can split 14 into $10+4$:

$$
3\cdot(10+4) = 3\cdot 10 + 3\cdot 4 = 30+12 = 42
$$

**Why it works:** three copies of "ten and four" contain three tens *and* three fours. The general form is

$$
a(b+c) = ab + ac
$$

The letters stand for any numbers. Reading the line left to right is **distributing** (also called **expanding**). Reading it right to left is **factoring**. A **factor** is something being multiplied.

| Direction | Start | Result | What happened |
| --- | --- | --- | --- |
| Distribute | $4(3x-5)$ | $12x-20$ | 4 multiplied **both** terms |
| Factor | $12x-20$ | $4(3x-5)$ | the shared 4 was pulled out |
| Distribute a negative | $-5(3x-5)$ | $-15x+25$ | both signs flipped |

An equation that is true for **every** allowed input is called an **identity**. $a(b+c)=ab+ac$ is one.

#### Part 3: Why $(a+b)^2$ is not $a^2+b^2$

Draw a square whose side has length $a+b$, with $a=3$ and $b=2$. Its area is side times side.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 330 315" width="330" role="img" aria-label="Square of side a plus b split into four rectangles (svg_diagram)">  
<title>Square of side a plus b split into four rectangles (svg_diagram)</title>  
<rect x="0" y="0" width="330" height="315" fill="`#ffffff`" />  
<text x="165" y="18" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#111111`">(a + b)² as area (svg_diagram)</text>  
<rect x="60" y="50" width="150" height="150" fill="`#cfe3ff`" stroke="`#111111`" />  
<rect x="210" y="50" width="100" height="150" fill="`#ffe0a3`" stroke="`#111111`" />  
<rect x="60" y="200" width="150" height="100" fill="`#ffe0a3`" stroke="`#111111`" />  
<rect x="210" y="200" width="100" height="100" fill="`#d4efc7`" stroke="`#111111`" />  
<g text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="135" y="40">a = 3</text>  
<text x="260" y="40">b = 2</text>  
<text x="30" y="130">a = 3</text>  
<text x="30" y="255">b = 2</text>  
<text x="135" y="130">a² = 9</text>  
<text x="260" y="130">ab = 6</text>  
<text x="135" y="255">ab = 6</text>  
<text x="260" y="255">b² = 4</text>  
</g>  
</svg>

The big square holds **four** pieces:

$$
(a+b)^2 = a^2 + ab + ab + b^2 = a^2+2ab+b^2
$$

With our numbers, $9+6+6+4=25$. The claim $a^2+b^2$ counts only the blue and green squares, giving $13$. It loses both orange rectangles.

The picture only works for positive lengths. The same result holds for all numbers because it also follows from distributing:

$$
(a+b)(a+b) = a(a+b)+b(a+b) = a^2+ab+ab+b^2
$$

#### Part 4: Composition means one rule feeds another

Define two rules:

- $g(x) = 3x-5$
- $s(u) = u^2$

In $s(g(x))$, work from the inside out, as you do with brackets. $g$ runs first, and its output becomes the input of $s$. So $g$ is the **inner** function and $s$ is the **outer** function.

```mermaid
flowchart TB
  subgraph A["s(g(x)): g first, then s"]
    direction LR
    a1["x = 2"] --> a2["g: 3x − 5"] --> a3["u = 1"] --> a4["s: u · u"] --> a5["output 1"]
  end
  subgraph B["g(s(x)): s first, then g"]
    direction LR
    b1["x = 2"] --> b2["s: x · x"] --> b3["t = 4"] --> b4["g: 3t − 5"] --> b5["output 7"]
  end
```

Same two rules, same input, different outputs:

$$
s(g(x)) = (3x-5)^2 \qquad\qquad g(s(x)) = 3x^2-5
$$

So $f(g(x))$ and $g(f(x))$ are **not** interchangeable in general. The order is part of the rule.

#### Part 5: Complete worked example with $h(x) = (3x-5)^2$

**Step A: split it.** Ask, "If I had a number for $x$, what would I compute last?" You would square. So squaring is the outer rule, and everything inside the bracket is the inner rule.

$$
\text{inner: } u = g(x) = 3x-5 \qquad \text{outer: } s(u)=u^2 \qquad h(x)=s(g(x))
$$

**Step B: expand, one reason per line.**

| Line | Why this is allowed |
| --- | --- |
| $(3x-5)^2$ | start |
| $=(3x-5)(3x-5)$ | meaning of "squared" |
| $=3x(3x-5) - 5(3x-5)$ | distribute: each term of the first bracket multiplies the whole second bracket |
| $=9x^2-15x-15x+25$ | distribute twice; $3x\cdot 3x = 9x^2$ and $(-5)(-5)=+25$ |
| $=9x^2-30x+25$ | factor out $x$: $-15x-15x = (-15-15)x$ |

**Step C: factor it back.** This reverses the lines above.

| Line | Why this is allowed |
| --- | --- |
| $9x^2-30x+25$ | start |
| $=9x^2-15x-15x+25$ | split $-30x$ into two equal parts |
| $=3x(3x-5)-5(3x-5)$ | pull $3x$ from the first pair and $-5$ from the second |
| $=(3x-5)(3x-5)$ | pull out the shared bracket $(3x-5)$ |
| $=(3x-5)^2$ | meaning of "squared" |

The split of $-30x$ worked because we had just seen it during expansion. Finding splits for unfamiliar expressions is a separate skill that this unit does not cover.

**Step D: hunt for mistakes with test numbers.** A **counterexample** is one input where two supposedly equal sides differ.

| $x$ | $(3x-5)^2$ | $9x^2-30x+25$ | wrong claim $9x^2+25$ |
| --- | --- | --- | --- |
| 0 | 25 | 25 | 25 (passes by luck) |
| 2 | 1 | 1 | 61 (disproved) |

**A test number can disprove an identity but never prove it.** The wrong formula passes at $x=0$. What proves the correct formula is the chain of lines in Step B, where every rule holds for all numbers.

Run this cell to check the work:

```python
def g(x):                 # inner rule
    return 3 * x - 5

def s(u):                 # outer rule
    return u * u

def h(x):                 # composition: g first, then s
    return s(g(x))

def expanded(x):
    return 9 * x * x - 30 * x + 25

def wrong(x):
    return 9 * x * x + 25

for x in range(-3, 4):    # whole numbers from -3 to 3
    assert h(x) == expanded(x)

assert wrong(0) == h(0)   # a false formula passes this test
assert wrong(2) != h(2)   # one counterexample disproves it
assert s(g(2)) == 1
assert g(s(2)) == 7       # swapped order, different result
print("all checks passed")
```

### Faded Example

The structure is given. Fill the blanks on paper before opening the answer.

> [!question] Faded A: split, expand, compare for $h(x)=(2x-7)^2$
>
> 1. Inner: $g(x)=$ ____ Outer: $s(u)=$ ____
> 2. $h(x) = (2x-7)(2x-7)$, because of the meaning of "squared."
> 3. = 2x(\text{____}) - 7(\text{____})
> 4. $=$ ____ (four terms)
> 5. $=$ ____ (three terms)
> 6. At $x=1$, the original gives ____ and your expansion gives ____.
> 7. Swapped order: $g(s(x))=$ ____, which at $x=1$ gives ____.

> [!check]- Answer & Why
>
> 1. $g(x)=2x-7$ and $s(u)=u^2$. Squaring is the last thing you would compute, so it is outer.
> 2. Given.
> 3. $2x(2x-7)-7(2x-7)$. Each term of the first bracket multiplies the whole second bracket. The minus stays with the 7.
> 4. $4x^2-14x-14x+49$. The last term is $(-7)(-7)=+49$.
> 5. $4x^2-28x+49$.
> 6. Both give $25$: $(-5)^2=25$ and $4-28+49=25$. This finds no error, but it is not the proof. Lines 2 to 5 are the proof.
> 7. $2x^2-7$, which gives $-5$. Here squaring happens first, so the 2 and the 7 are never squared.

> [!question] Faded B: factor $6x^2+8x$
>
> 1. Largest factor shared by both terms: ____
> 2. 6x^2+8x = \text{____}\cdot 3x + \text{____}\cdot 4
> 3. $=$ ____

> [!check]- Answer & Why
>
> 1. $2x$. The numbers 6 and 8 share 2, and both terms contain an $x$.
> 2. $2x\cdot 3x + 2x\cdot 4$.
> 3. $2x(3x+4)$. To verify, distribute it: you get $6x^2+8x$ back. Pulling out only 2 gives $2(3x^2+4x)$, which is true but not fully factored.

### Boundary Conditions & Failure Modes

| Tempting move | When it breaks | What to do |
| --- | --- | --- |
| $(a+b)^2 = a^2+b^2$ | It holds only when $a=0$ or $b=0$, because the missing part is $2ab$ | Write the bracket twice and distribute |
| $-(x-4) = -x-4$ | The minus must reach both terms | $-(x-4)=-x+4$ |
| $\frac{12}{2+4} = \frac{12}{2}+\frac{12}{4}$ | You cannot split a sum in the bottom of a fraction: the left is 2, the right is 9 | Add the bottom first |
| "Order never matters" | "double, then add 1" differs from "add 1, then double" | Write both compositions and compare |

**Some orders do agree.** "Add 2" and "add 3" give $x+5$ either way. So the accurate statement is that swapping is not *automatically* safe.

**The inner output must be allowed by the outer rule.** Let $g(x)=x-2$ and $r(u)=\frac{1}{u}$. Then $r(g(2))$ asks for $\frac{1}{0}$, which is undefined. The input $2$ is not allowed for this composition.

**Not every Python function is a math function.** This one gives different outputs for the same input because it remembers earlier calls:

```python
total = 0

def add_to_total(x):
    global total          # change the variable defined outside
    total = total + x
    return total

print(add_to_total(5))    # 5
print(add_to_total(5))    # 10
```

**A split is not unique.** $(3x-5)^2$ can also be built as "triple" followed by "subtract 5, then square." Both are correct. The split "$3x-5$, then square" is usually the most readable.

**Not everything factors neatly.** The terms in $3x+5$ share no whole-number factor other than 1.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and work on a blank page.

> [!question] Unassisted Problem  
> Let $k(x)=(5x-2)^2$.
>
> 1. Name an inner and an outer function.
> 2. Expand, giving a reason on every line.
> 3. Test $x=1$. State what the test does and does not show.
> 4. Write the swapped composition and evaluate it at $x=1$.
> 5. Factor $8x^2-12x$ completely.

> [!check]- Answer & Why
>
> 1. Inner $g(x)=5x-2$, outer $s(u)=u^2$, so $k(x)=s(g(x))$.
> 2. The lines are:
>    - $(5x-2)(5x-2)$: meaning of "squared."
>    - $5x(5x-2)-2(5x-2)$: distribute the first bracket over the second.
>    - $25x^2-10x-10x+4$: distribute twice; $(-2)(-2)=+4$.
>    - $25x^2-20x+4$: combine the two $x$ terms by factoring out $x$.
> 3. Both forms give $9$. The test found no error at $x=1$. It does not prove equality; the justified lines do.
> 4. $g(s(x))=5x^2-2$, which gives $3$ at $x=1$. This differs from $9$, so the order matters.
> 5. $4x(2x-3)$. Both terms share $4$ and $x$. Distributing returns $8x^2-12x$.

> [!question] Transfer: a classmate's "proof"  
> A Python function can be handed to another object as an argument, just as a number can. Your classmate writes:
>
> 
>
```python
class Compose:
    def __init__(self, first, second):
        self.first = first
        self.second = second

    def __call__(self, x):
        return self.second(self.first(x))

def double(x):
    return 2 * x

def square(x):
    return x * x

p = Compose(double, square)
q = Compose(square, double)
assert p(0) == q(0)
print("Order does not matter!")
```
>
> 1. Write $p(x)$ and $q(x)$ as formulas.
> 2. The assert passes. Is the printed conclusion justified?
> 3. Write one assert line that exposes the difference.

> [!check]- Answer & Why
>
> 1. `p` runs `double` first: $p(x)=(2x)^2 = 2x\cdot 2x = 4x^2$. `q` runs `square` first: $q(x)=2x^2$.
> 2. **No.** $x=0$ is an input where the two rules happen to agree. One agreeing input cannot prove they agree everywhere.
> 3. `assert p(1) != q(1)` passes, because $4 \neq 2$. That single counterexample disproves "p and q are the same function."
>
> Both objects are called the same way, `p(x)` and `q(x)`. Sharing a way of being called (the **interface**) says nothing about computing the same values.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A number or term in front of a bracket | Multiply it into every term inside |
| All terms sharing a factor | Pull it out, then distribute to check |
| A bracket squared | Write the bracket twice, then distribute |
| A rule inside another rule | Name the inner one, then the outer one; compute inner first |
| A claim that two formulas are equal | Try a few inputs to disprove it; use justified lines to prove it |

**Invariants (things that stay true)**

- A valid algebra move keeps the value the same for every allowed input.
- A function gives one output for each allowed input.
- In $f(g(x))$, $g$ always runs first.

**Error traps**

- $(a+b)^2$ has a middle part, $2ab$.
- A minus sign in front of a bracket affects every term inside.
- Swapping inner and outer usually gives a different rule.
- A passing test means "not disproved yet."
