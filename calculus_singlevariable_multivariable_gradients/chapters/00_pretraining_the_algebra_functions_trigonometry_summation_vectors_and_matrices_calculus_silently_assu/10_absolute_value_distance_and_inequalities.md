## Absolute value, distance, and inequalities

### Advance Organizer

**Where you are:** Chapter 0, unit 10 of 54. You are still building the tools that calculus uses without explaining them.

**What you already have:** A function is a rule that gives exactly one output for each input, and you can rearrange a linear equation to isolate an unknown.

**The problem this unit solves:** Calculus keeps asking "how close?" Phrases such as "$x$ is near 7" or "the error is small" are too vague to calculate with. You will learn to:

1. measure closeness as a **distance**,
2. turn a closeness statement into a **range of allowed numbers**,
3. split an **allowed error** (called a **tolerance**) between two sources of error.

The third skill matters later, when one result depends on two inputs and each input is slightly wrong.

> [!question] Entry Prediction  
> Commit to an answer for both before reading on.
>
> 1. Take $a = 7$ and $b = -4$. The bars $|\ |$ mean "size, ignoring the sign". Is $|a+b|$ equal to $|a| + |b|$?
> 2. To solve $-2x < 6$, a student divides both sides by $-2$ and writes $x < -3$. Test $x = -5$ in the original statement. Is the student right?

> [!check]- Answer & Why
>
> 1. **No.** $|7 + (-4)| = |3| = 3$, but $|7| + |-4| = 7 + 4 = 11$. The two numbers pull in opposite directions, so they partly cancel.
> 2. **No.** $x=-5$ fits the student's claim $x<-3$, yet $-2(-5) = 10$, and $10 < 6$ is false. The correct answer is $x > -3$. Dividing by a negative number reverses the order, as shown below.

---

### Concrete-to-Abstract Model

#### 1. Absolute value is distance

Picture a straight road with kilometre posts. From post 3 to post 8 is 5 km. From post 8 back to post 3 is also 5 km. Distance is never negative.

The **absolute value** $|n|$ is the distance from $n$ to 0:

$$
|n| = \begin{cases} n & \text{if } n \ge 0 \\ -n & \text{if } n < 0 \end{cases}
$$

In the second line, $-n$ means "the opposite of $n$". If $n=-4$, then $-n = 4$, which is positive.

The distance between two numbers $a$ and $b$ is $|a-b|$:

$$
|3-8| = |-5| = 5 \qquad |8-3| = |5| = 5
$$

A plus sign hides a subtraction: $|x+4| = |x-(-4)|$, so it is the distance from $x$ to $-4$.

#### 2. "Close to" becomes a range

Read $|x-7| < 2$ aloud as "the distance from $x$ to 7 is less than 2". Walk 2 units each way from 7.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 130" role="img" style="max-width:100%;height:auto">  
<title>Numbers within 2 of 7 (svg_diagram)</title>  
<text x="300" y="16" text-anchor="middle" font-size="14" fill="currentColor">Numbers within 2 of 7 (svg_diagram)</text>  
<line x1="20" y1="70" x2="164" y2="70" stroke="currentColor" stroke-width="2" />  
<line x1="176" y1="70" x2="424" y2="70" stroke="`#3b82f6`" stroke-width="7" />  
<line x1="436" y1="70" x2="580" y2="70" stroke="currentColor" stroke-width="2" />  
<circle cx="170" cy="70" r="6" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<circle cx="430" cy="70" r="6" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<circle cx="300" cy="70" r="5" fill="currentColor" />  
<path d="M170 48 L170 42 L296 42 L296 48 M304 48 L304 42 L430 42 L430 48" fill="none" stroke="currentColor" />  
<text x="233" y="36" text-anchor="middle" font-size="13" fill="currentColor">2 units</text>  
<text x="367" y="36" text-anchor="middle" font-size="13" fill="currentColor">2 units</text>  
<g font-size="14" text-anchor="middle" fill="currentColor"><text x="40" y="100">3</text><text x="105" y="100">4</text><text x="170" y="100">5</text><text x="235" y="100">6</text><text x="300" y="100">7</text><text x="365" y="100">8</text><text x="430" y="100">9</text><text x="495" y="100">10</text><text x="560" y="100">11</text></g>  
<text x="300" y="123" text-anchor="middle" font-size="12" fill="currentColor">Hollow circles: 5 and 9 are not included</text>  
</svg>

So $x$ lies between 5 and 9, written $5 < x < 9$. This chain means **both** $5<x$ **and** $x<9$.

#### 3. Interval notation

An **interval** is an unbroken stretch of the number line. Its **endpoints** are the numbers where it starts and stops.

| Inequality | Interval | Meaning of the brackets |
| --- | --- | --- |
| $5 < x < 9$ | $(5, 9)$ | round: both endpoints left out |
| $5 \le x \le 9$ | $[5, 9]$ | square: both endpoints included |
| $5 \le x < 9$ | $[5, 9)$ | one included, one left out |
| $x > 9$ | $(9, \infty)$ | continues rightward without end |
| $x \le 5$ | $(-\infty, 5]$ | continues leftward without end |

The symbol $\le$ means "less than or equal to". The symbol $\infty$ ("infinity") is not a number, so it always gets a round bracket. Here $(5,9)$ means an interval, not a point on a graph.

#### 4. What you may do to an inequality

An **inequality** is a statement that compares sizes using $<, >, \le$ or $\ge$. On a number line, $p<q$ means $p$ is to the left of $q$.

| Action on both sides | Picture | Direction of the symbol |
| --- | --- | --- |
| Add or subtract any number | slide both points together | stays |
| Multiply or divide by a positive number | stretch or shrink from 0 | stays |
| Multiply or divide by a negative number | mirror through 0 | **flips** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 150" role="img" style="max-width:100%;height:auto">  
<title>Multiplying by negative one mirrors the order (svg_diagram)</title>  
<text x="300" y="16" text-anchor="middle" font-size="14" fill="currentColor">Multiplying by −1 mirrors the order (svg_diagram)</text>  
<line x1="20" y1="90" x2="580" y2="90" stroke="currentColor" stroke-width="2" />  
<line x1="300" y1="30" x2="300" y2="105" stroke="currentColor" stroke-dasharray="4 4" />  
<path d="M390 90 Q300 40 210 90" fill="none" stroke="`#f97316`" stroke-width="2" />  
<path d="M525 90 Q300 -10 75 90" fill="none" stroke="`#f97316`" stroke-width="2" />  
<circle cx="390" cy="90" r="6" fill="`#3b82f6`" /><circle cx="525" cy="90" r="6" fill="`#3b82f6`" />  
<circle cx="210" cy="90" r="6" fill="`#f97316`" /><circle cx="75" cy="90" r="6" fill="`#f97316`" />  
<g font-size="14" text-anchor="middle" fill="currentColor"><text x="75" y="115">−5</text><text x="210" y="115">−2</text><text x="300" y="120">0</text><text x="390" y="115">2</text><text x="525" y="115">5</text></g>  
<text x="150" y="142" text-anchor="middle" font-size="13" fill="currentColor">after: −2 is right of −5</text>  
<text x="450" y="142" text-anchor="middle" font-size="13" fill="currentColor">before: 2 is left of 5</text>  
</svg>

**Why it flips, in algebra.** Start with $p<q$.

1. This says the gap $q-p$ is positive.
2. Multiply that gap by a negative number $-k$ (where $k>0$). Negative times positive is negative: $-k(q-p) < 0$.
3. Expand: $-kq + kp < 0$.
4. Add $kq$ to both sides: $kp < kq$. This is the positive-multiplier result, still unflipped.
5. To see what happened to $-kp$ and $-kq$, go back to line 3 and write it as $(-kq) - (-kp) < 0$.
6. Therefore $-kq < -kp$, which is the same as $-kp > -kq$. The symbol has flipped.

#### 5. Proving the range rule

The picture suggested a general rule. Here $\delta$ (the Greek letter "delta") is just a name for a positive number.

$$
|x-a| < \delta \quad\text{means exactly}\quad a-\delta < x < a+\delta
$$

Let $d = x-a$. First show that $|d|<\delta$ and $-\delta<d<\delta$ say the same thing.

| Case | Starting from $\lvert d\rvert<\delta$ | Starting from $-\delta<d<\delta$ |
| --- | --- | --- |
| $d \ge 0$ | $\lvert d\rvert = d$, so $d<\delta$. Also $d \ge 0 > -\delta$. | $\lvert d\rvert = d < \delta$. |
| $d < 0$ | $\lvert d\rvert = -d$, so $-d<\delta$. Flip: $d>-\delta$. Also $d<0<\delta$. | $\lvert d\rvert = -d$. Flip $-\delta<d$ to get $\delta>-d$. |

Now replace $d$ with $x-a$, giving $-\delta < x-a < \delta$. Add $a$ to all three parts:

$$
a-\delta < x < a+\delta
$$

The same argument works with $\le$ in place of $<$.

#### 6. The triangle inequality

Walk 7 units right, then 4 units left.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 160" role="img" style="max-width:100%;height:auto">  
<title>Opposite moves partly cancel (svg_diagram)</title>  
<text x="300" y="16" text-anchor="middle" font-size="14" fill="currentColor">Opposite moves partly cancel (svg_diagram)</text>  
<line x1="40" y1="45" x2="485" y2="45" stroke="`#3b82f6`" stroke-width="4" />  
<polygon points="495,45 481,38 481,52" fill="`#3b82f6`" />  
<text x="265" y="38" text-anchor="middle" font-size="13" fill="currentColor">first move: a = 7</text>  
<line x1="495" y1="72" x2="245" y2="72" stroke="`#f97316`" stroke-width="4" />  
<polygon points="235,72 249,65 249,79" fill="`#f97316`" />  
<text x="365" y="66" text-anchor="middle" font-size="13" fill="currentColor">second move: b = −4</text>  
<line x1="20" y1="100" x2="580" y2="100" stroke="currentColor" stroke-width="2" />  
<circle cx="40" cy="100" r="5" fill="currentColor" /><circle cx="235" cy="100" r="5" fill="currentColor" /><circle cx="495" cy="100" r="5" fill="currentColor" />  
<g font-size="14" text-anchor="middle" fill="currentColor"><text x="40" y="120">0</text><text x="235" y="120">3</text><text x="495" y="120">7</text></g>  
<path d="M40 128 L40 134 L235 134 L235 128" fill="none" stroke="currentColor" />  
<text x="138" y="152" text-anchor="middle" font-size="13" fill="currentColor">end distance from 0 is 3; total walked is 11</text>  
</svg>

You can never end **farther** from the start than the total distance you walked. That is the claim:

$$
|a+b| \le |a| + |b|
$$

It is called the **triangle inequality** after a related fact: one side of a triangle is no longer than the other two combined.

**Derivation.**

1. Every number is either its absolute value or the opposite of it, so $-|a| \le a \le |a|$. For $a=-4$, this reads $-4 \le -4 \le 4$.
2. The same holds for $b$: $-|b| \le b \le |b|$.
3. You may add inequalities that point the same way. If $p\le q$ and $r \le s$, then $p+r \le q+r \le q+s$.
4. Add lines 1 and 2:

$$
-(|a|+|b|) \;\le\; a+b \;\le\; |a|+|b|
$$

5. This has the form $-\delta \le d \le \delta$, with $d=a+b$ and $\delta = |a|+|b|$. By the range rule from step 5 of this section:

$$
|a+b| \le |a|+|b|
$$

**The invariant** (the thing that stays true for all numbers $a$ and $b$): the size of a sum is **at most** the sum of the sizes.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example A: solve $|5-2x| < 3$

| Step | Line | Why |
| --- | --- | --- |
| 1 | $-3 < 5-2x < 3$ | The quantity $5-2x$ is less than 3 away from 0. |
| 2 | $-8 < -2x < -2$ | Subtract 5 from all three parts. Sliding keeps the order. |
| 3 | $4 > x > 1$ | Divide all parts by $-2$. **Both** symbols flip. |
| 4 | $(1, 4)$ | Rewrite from smallest to largest: $1<x<4$. |

**Check with numbers.** $x=2$ gives $|1| = 1 < 3$, which is true. $x=0$ gives $|5|=5<3$, which is false, as it should be. $x=4$ gives $|-3| = 3 < 3$, which is false, so the endpoint is left out.

#### Faded example A: you finish it

> [!question] Fill the blanks: solve $|3x+6| \le 9$
>
> $$
> \underline{\quad} \le 3x+6 \le \underline{\quad}
> $$
>
>
>
> $$
> \underline{\quad} \le 3x \le \underline{\quad}
> $$
>
>
>
> $$
> \underline{\quad} \le x \le \underline{\quad}
> $$
>
> Write the interval. Do any symbols flip?

> [!check]- Answer & Why  
> $-9 \le 3x+6 \le 9$, then $-15 \le 3x \le 3$, then $-5 \le x \le 1$. The interval is $[-5, 1]$.
>
> No symbol flips, because you divided by **positive** 3. The brackets are square because $\le$ allows the distance to equal 9. Check: $x=-5$ gives $|-9| = 9$.

> [!question] Faded one step further  
> Solve $3 - 4x > 11$. Write each line and its reason, then give the interval.

> [!check]- Answer & Why  
> Subtract 3: $-4x > 8$. Divide by $-4$ and flip: $x < -2$. The interval is $(-\infty, -2)$.
>
> Check: $x=-3$ gives $15 > 11$, which is true. $x = 0$ gives $3>11$, which is false.

#### "Less than" and "greater than" have different shapes

```mermaid
flowchart TD
  A["Absolute value of an expression compared with a positive number r"] --> B{"Which comparison?"}
  B -->|"less than"| C["Inside: expression is between -r and r"]
  B -->|"greater than"| D["Outside: expression is below -r OR above r"]
  C --> E["One interval"]
  D --> F["Two separate pieces"]
```

For example, $|x-7|>2$ means $x<5$ **or** $x>9$. It is written $(-\infty,5) \cup (9,\infty)$, where $\cup$ means "together with".

#### Worked example B: a tolerance budget

Two blocks are stacked. Each should be 10 mm tall, and each may be off by at most 0.05 mm. How far can the stack be from 20 mm?

| Step | Line | Why |
| --- | --- | --- |
| 1 | $u = \text{first} - 10,\; v = \text{second} - 10$ | Name the two errors. |
| 2 | $\lvert u\rvert \le 0.05,\; \lvert v\rvert \le 0.05$ | This states the allowed error for each block. |
| 3 | $\text{stack} - 20 = u+v$ | The stack's error is the two errors added. |
| 4 | $\lvert u+v\rvert \le \lvert u\rvert + \lvert v\rvert$ | Triangle inequality. |
| 5 | $\lvert u+v\rvert \le 0.05 + 0.05 = 0.1$ | Replace each size by its largest allowed value. |

So the stack lies in $[19.9,\ 20.1]$. The number 0.1 is an **upper bound**: the error cannot exceed it. The actual error may be much smaller. With $u = 0.04$ and $v=-0.03$, the stack is off by only 0.01.

#### Faded example B

> [!question] Share out the budget  
> You need $|u+v| < 0.6$. You already know $|u| < 0.25$. What condition on $|v|$ **guarantees** success? Complete:
>
> $$
|u+v| \le \underline{\qquad} < 0.25 + \underline{\quad} = 0.6
> $$

> [!check]- Answer & Why  
> Require $|v| < 0.35$:
>
> $$
|u+v| \le |u|+|v| < 0.25+0.35 = 0.6
> $$
>
> The budget does not need to be split equally. The two shares only need to add to no more than the total.

#### Misconception repair

**Misconception 1: "$|a+b| = |a|+|b|$."**

| $a$ | $b$ | $\lvert a+b\rvert$ | $\lvert a\rvert+\lvert b\rvert$ | Equal? |
| --- | --- | --- | --- | --- |
| 7 | 4 | 11 | 11 | yes |
| $-7$ | $-4$ | 11 | 11 | yes |
| 7 | $-4$ | 3 | 11 | **no** |

Equality holds when both numbers have the same sign, or when one is zero. Opposite signs cause cancelling, so the left side is strictly smaller. Write $\le$ unless you know the signs.

**Misconception 2: "Multiplying by a negative keeps the direction."**  
The statement $2<5$ is true. Keeping the symbol would give $-2<-5$, which is false. The correct result is $-2 > -5$.

**Where the rules break:**

- **Multiplier of unknown sign.** You cannot multiply $\frac{1}{x} < 1$ by $x$ in one step. The value $x=-1$ satisfies the original, since $-1<1$. The careless result $1 < x$ loses it. Treat $x>0$ and $x<0$ as separate cases.
- **Multiplying by zero.** This turns $2<5$ into $0<0$, which is false.
- **Zero or negative distance.** $|x-a| < 0$ has no solutions, because a distance cannot be negative.

---

### Exit Check (Production & Transfer)

Work all four on paper with the text above hidden. Move on only when you can give both the answer and the reason.

> [!question] 1. Solve $|2x-6| < 4$  
> Give the inequality steps and the interval. Then explain what the answer means as a distance from some number.

> [!check]- Answer & Why  
> $-4 < 2x-6 < 4$. Add 6: $2 < 2x < 10$. Divide by positive 2: $1<x<5$. The interval is $(1,5)$.
>
> Distance meaning: $2x-6 = 2(x-3)$. Doubling a number doubles its distance from 0, so $|2x-6| = 2|x-3|$. The condition becomes $|x-3|<2$: all numbers less than 2 away from 3. The endpoints are left out because there the distance equals 4 exactly.

> [!question] 2. Explain the flip  
> A classmate solves $-3x \ge 12$ and gets $x \ge -4$. Give the correct answer, a number that exposes the mistake, and the reason in your own words.

> [!check]- Answer & Why  
> The correct answer is $x \le -4$, or $(-\infty,-4]$.
>
> The value $x=0$ fits the classmate's answer, but $0 \ge 12$ is false. Dividing by $-3$ mirrors both sides through 0. A mirror swaps which number is on the right, so the symbol must reverse.

> [!question] 3. Prove the half-and-half budget  
> Let $\varepsilon$ (the Greek letter "epsilon") be any positive number. Suppose $|u| < \varepsilon/2$ and $|v| < \varepsilon/2$. Show that $|u+v| < \varepsilon$, giving a reason for each symbol. Does it work in reverse: if $|u+v|<\varepsilon$, must each size be below $\varepsilon/2$?

> [!check]- Answer & Why
>
> $$
|u+v| \;\le\; |u|+|v| \;<\; \frac{\varepsilon}{2}+\frac{\varepsilon}{2} \;=\; \varepsilon
> $$
>
> - The $\le$ is the triangle inequality. It cannot be replaced by $=$, since $u$ and $v$ may partly cancel.
> - The $<$ comes from adding the two given inequalities.
> - The $=$ is ordinary fraction addition.
>
> Because $\varepsilon$ could be any positive number, this works for every tolerance, however tiny.
>
> **The reverse is false.** Take $u=100$, $v=-100$. Then $|u+v| = 0$, yet each error is huge. The condition on the parts is enough to guarantee the result, but the result does not require it.

> [!question] 4. New situation: errors under subtraction  
> A reading $A$ is within 0.02 of 5. A reading $B$ is within 0.03 of 8. Find an interval that must contain $A-B$. Do the errors subtract to 0.01?

> [!check]- Answer & Why  
> Let $u = A-5$ and $v = B-8$, so $|u|\le 0.02$ and $|v| \le 0.03$. Then $(A-B)-(-3) = u - v$. Therefore
>
> $$
|u-v| = |u+(-v)| \le |u| + |-v| = |u|+|v| \le 0.05
> $$
>
> So $A-B$ lies in $[-3.05,\ -2.95]$.
>
> The errors do **not** subtract to 0.01. They can point in opposite directions: $A = 5.02$ and $B = 7.97$ give $A-B=-2.95$. Mirroring $v$ leaves its size unchanged, so the worst-case sizes still add.

---

### Retention Anchors

**Core primitives**

- $|a-b|$ is the distance between $a$ and $b$.
- For $\delta>0$: $|x-a|<\delta$ means $a-\delta<x<a+\delta$, the interval $(a-\delta, a+\delta)$.
- Round brackets leave an endpoint out, and square brackets include it.
- $|a+b| \le |a|+|b|$.

**Cause and effect**

- Multiplying by a negative mirrors the number line, so the order reverses.
- Errors in opposite directions cancel, so a sum can be smaller than the total of the sizes.
- Limiting each error limits the combined error: $\varepsilon/2 + \varepsilon/2 = \varepsilon$.

**Boundary conditions**

- The triangle inequality gives an upper bound, not the actual value.
- "Less than" gives one interval, while "greater than" gives two pieces.
- Know the sign of a multiplier before you multiply an inequality by it.
