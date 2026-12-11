## Sequences

### Advance Organizer

**Where this fits.** This chapter is about lists of numbers that follow a pattern: how to name them, add them up, and prove things about them. Before you can add up a long list of numbers (the next unit), you need an exact way to say "the number in position 7" and "the rule that makes the list."

**The problem this solves.** Suppose a pattern starts 5, 8, 11, 14, … and someone asks for the 50th number. Writing out all 50 is slow and error-prone. A good rule jumps straight to position 50.

**Three things you already own** (each in one sentence):

- **Function** (ch11): a rule that gives exactly one output for each input.
- **Slope** (ch05): how much the output changes for each 1-unit step of the input.
- **Exponential growth** (ch13): a quantity multiplied by the same factor at every step.

A sequence is a function whose inputs are the counting numbers 1, 2, 3, … Slope will describe one family of sequences, and exponential growth will describe the other.

> [!question] Entry Prediction  
> A theater's first row has 5 seats, and every row behind it has 3 more seats than the row in front. Without listing every row, predict how many seats are in row 50, and describe in one sentence how you got it.
>
> > [!check]- Answer & Why  
> > Row 50 has $5 + 3\cdot 49 = 152$ seats. From row 1 to row 50 there are 49 steps, not 50, and each step adds 3. If you guessed $5 + 3\cdot 50 = 155$, you counted one step too many. That "off by one" is the main thing to understand in this unit.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the theater

Rows are numbered 1, 2, 3, …, and each row has a seat count. Each row number gets exactly one seat count, which is the function idea.

#### Representational: two ways to read the same table

| Row number $n$ | Seats | Built from the **previous row** | Built from the **row number** |
| --- | --- | --- | --- |
| 1 | 5 | (starting value) | $5 + 3\cdot 0$ |
| 2 | 8 | $5 + 3$ | $5 + 3\cdot 1$ |
| 3 | 11 | $8 + 3$ | $5 + 3\cdot 2$ |
| 4 | 14 | $11 + 3$ | $5 + 3\cdot 3$ |
| $n$ | ? | previous row $+\,3$ | $5 + 3(n-1)$ |

Read the last two columns as two different routes to the same number.

```mermaid
flowchart LR
  A["a_1 (start)"] -->|"one step"| B["a_2"]
  B -->|"one step"| C["a_3"]
  C -->|"one step"| D["..."]
  D -->|"one step"| E["a_n"]
  A -.->|"explicit rule: all n-1 steps at once"| E
```

The solid arrows are the **recursive** route, one step at a time. The dotted arrow is the **explicit** route, which jumps over the middle.

#### Abstract: the invariant rules

- A **sequence** is a function whose inputs are the position numbers $n = 1, 2, 3, \dots$. The output at position $n$ is written $a_n$ (read "a sub n") and is called the **term** at position $n$. This unit starts counting at $n=1$. Some books start at 0, so check the starting position of any rule you meet.
- The input $n$ is called the **index**: it is the position number. The output $a_n$ is the value sitting in that position.
- An **explicit rule** is a formula that gives $a_n$ using only $n$. Example: $a_n = 3n + 2$. You can compute $a_{50}$ directly, with no earlier terms needed.
- A **recursive rule** has two parts: a starting value, and a rule that builds each term from the term before it. Example: $a_1 = 5$ and $a_n = a_{n-1} + 3$ for $n \ge 2$. You need both parts, because without the starting value the pattern could begin anywhere.

#### The two families you can convert

|  | Constant change | Constant multiplier |
| --- | --- | --- |
| **Name** | Arithmetic | Geometric |
| **Step** | add the same number $d$ ("common difference") | multiply by the same number $r$ ("common ratio") |
| **Recursive** | $a_1$ given, $a_n = a_{n-1} + d$ | $a_1$ given, $a_n = r\,a_{n-1}$ |
| **Explicit** | $a_n = a_1 + (n-1)\,d$ | $a_n = a_1\, r^{\,n-1}$ |
| **Old idea** | slope | growth factor |

The $n-1$ appears because going from position 1 to position $n$ takes $n-1$ steps. Check that $a_1 + (n-1)d$ gives $a_1$ at $n=1$ (zero steps taken).

---

### First-Principles Mechanism & Misconceptions

#### Why each route exists

- **Recursive** describes the *process*: how one term leads to the next. It is natural to state, but slow to use. To get $a_{50}$ you must compute $a_{49}$ first, and so on back to the start.
- **Explicit** describes the *position*: it answers "what is in position $n$?" directly. For arithmetic and geometric patterns, the explicit rule is just "start, then take $n-1$ steps of the same size."

#### Boundary conditions

- Both rules need to know where counting starts. Using $a_1$ as the start, the number of steps to reach position $n$ is $n-1$.
- If $d = 0$ or $r = 1$, the sequence is constant. That is allowed.
- If $r$ is negative, the terms alternate between positive and negative, because each multiplication flips the sign.
- Some patterns are easy as a recursive rule but awkward as an explicit formula. This unit converts only the arithmetic and geometric cases.

#### Worked Example 1 (arithmetic)

**Task:** For $20, 17, 14, 11, \dots$ find a recursive rule, an explicit rule, and the 40th term.

1. **Test for the family.** $17-20=-3$, $14-17=-3$, $11-14=-3$. The change is the same every step, so it is arithmetic with $d=-3$. *Why this test:* a constant step is exactly the "constant slope" idea.
2. **Recursive rule.** $a_1 = 20$ and $a_n = a_{n-1} - 3$ for $n\ge 2$. *Why:* the start is the first listed value, and each term is the previous one plus $d$.
3. **Explicit rule.** $a_n = 20 + (n-1)(-3) = 23 - 3n$. *Why:* from position 1 to position $n$ there are $n-1$ steps of $-3$. Check: $a_1 = 23-3 = 20$ ✓ and $a_4 = 23-12 = 11$ ✓.
4. **40th term.** $a_{40} = 23 - 120 = -97$. *Why this is better than recursion:* the recursive route would need all 39 earlier terms.

Notice that the coefficient of $n$ in $23-3n$ is $-3$, the same as the step size, just as a slope would be.

#### Worked Example 2 (geometric)

**Task:** For $3, 6, 12, 24, \dots$ find both rules and the 8th term.

1. **Test for the family.** $6/3 = 2$, $12/6=2$, $24/12=2$. The multiplier is constant, so it is geometric with $r=2$. *Why divide:* a constant *difference* shows up by subtracting, and a constant *multiplier* shows up by dividing.
2. **Recursive rule.** $a_1 = 3$ and $a_n = 2\,a_{n-1}$ for $n \ge 2$.
3. **Explicit rule.** $a_n = 3\cdot 2^{\,n-1}$. *Why:* position $n$ is $n-1$ multiplications by 2 away from the start. Check: $a_4 = 3\cdot 2^3 = 24$ ✓.
4. **8th term.** $a_8 = 3\cdot 2^7 = 3\cdot 128 = 384$.

#### Faded Example A (you complete the arithmetic steps)

> [!question] Faded Step A1  
> A sequence has $a_1 = 7$ and $a_n = a_{n-1} + 4$. What is $d$, and what is the explicit rule in the form $a_n = a_1 + (n-1)d$, simplified to $a_n = (\text{something})\,n + (\text{something})$?
>
> > [!check]- Answer & Why  
> > $d = 4$, because the rule adds 4 each step. Then $a_n = 7 + (n-1)\cdot 4 = 7 + 4n - 4 = 4n + 3$. You distribute the 4 over $(n-1)$, then combine the plain numbers $7-4=3$.

> [!question] Faded Step A2  
> Use your explicit rule to find $a_{30}$, then check the rule against $a_1$.
>
> > [!check]- Answer & Why  
> > $a_{30} = 4\cdot 30 + 3 = 123$. Check: $a_1 = 4\cdot 1 + 3 = 7$ ✓. Checking position 1 catches the most common mistake, which is using $n$ steps instead of $n-1$.

#### Faded Example B (you complete more of the geometric steps)

> [!question] Faded Step B1  
> The sequence is $81, 27, 9, 3, \dots$ Find $r$ and write the recursive rule.
>
> > [!check]- Answer & Why  
> > $r = 27/81 = 1/3$. You can confirm with $9/27 = 1/3$ and $3/9 = 1/3$. Recursive rule: $a_1 = 81$ and $a_n = \tfrac13\, a_{n-1}$. A multiplier below 1 makes the terms shrink.

> [!question] Faded Step B2  
> Write the explicit rule and find $a_6$.
>
> > [!check]- Answer & Why  
> > $a_n = 81\left(\tfrac13\right)^{n-1}$. Then $a_6 = 81\cdot\left(\tfrac13\right)^5 = 81/243 = \tfrac13$. Sanity check by listing: $81, 27, 9, 3, 1, \tfrac13$, so the 6th term is $\tfrac13$ ✓.

#### Misconception: "the index $n$ and the term $a_n$ are the same thing"

> [!question] Predict  
> For the sequence $5, 8, 11, 14, \dots$ with $a_n = 3n+2$, a student says "$a_4$ is just 4." Predict whether that is right, and what $a_4$ actually is.
>
> > [!check]- Answer & Why  
> > It is wrong. Position 4 holds the value $a_4 = 3\cdot 4 + 2 = 14$.

**Refute.** The index $n$ is a *position* (an input). The term $a_n$ is the *value in that position* (an output). They match only in the special sequence $1, 2, 3, 4, \dots$ where the value equals the position, which is a coincidence and not a rule. Reading $a_n$ as "$n$" is like reading a function value $f(4)$ as "4."

**Repair.** A related slip is confusing $a_{n-1}$ with $a_n - 1$. In $5, 8, 11, 14, \dots$ take $n=3$:

- $a_{n-1} = a_2 = 8$ (the term *in position 2*, the previous term).
- $a_n - 1 = a_3 - 1 = 11 - 1 = 10$ (the term in position 3, minus 1).

The subscript is a position and the arithmetic outside the letter acts on the value. Whenever you see a subscript, say to yourself, "position, then value."

---

### Contrasting Cases

| List | Differences | Ratios | Family | Explicit rule | Recursive rule |
| --- | --- | --- | --- | --- | --- |
| $2, 5, 8, 11, \dots$ | $3, 3, 3$ | $2.5,\ 1.6,\ \dots$ | Arithmetic, $d=3$ | $a_n = 3n-1$ | $a_1=2,\ a_n=a_{n-1}+3$ |
| $2, 6, 18, 54, \dots$ | $4, 12, 36$ | $3, 3, 3$ | Geometric, $r=3$ | $a_n = 2\cdot 3^{\,n-1}$ | $a_1=2,\ a_n=3a_{n-1}$ |
| $2, -6, 18, -54, \dots$ | $-8, 24, -72$ | $-3,-3,-3$ | Geometric, $r=-3$ | $a_n = 2(-3)^{n-1}$ | $a_1=2,\ a_n=-3a_{n-1}$ |
| **Non-example:** $1, 4, 9, 16, \dots$ | $3, 5, 7$ | $4,\ 2.25,\ \dots$ | **Neither** | $a_n = n^2$ | not in this unit's forms |

**What the contrast shows.**

- Rows 1 and 2 use the same starting value but different *kinds* of step. Adding grows steadily, and multiplying grows faster and faster.
- Row 3 shows that a negative ratio alternates signs without breaking the pattern.
- The non-example is still a perfectly good sequence, because every position has one value. But neither differences nor ratios are constant, so the formulas $a_1+(n-1)d$ and $a_1 r^{n-1}$ do **not** apply. Always run the difference test and the ratio test before choosing a formula.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why is the exponent in $a_n = a_1 r^{\,n-1}$ equal to $n-1$ and not $n$? Answer in one or two sentences.
>
> > [!check]- Answer & Why  
> > Position 1 is the starting value with no multiplications applied. Reaching position $n$ takes $n-1$ multiplications by $r$, so the exponent counts steps, not positions. Check: at $n=1$ the exponent is 0 and $r^0=1$, which leaves $a_1$ unchanged.

> [!question] 2. Discrimination  
> Classify each list as arithmetic, geometric, or neither, and give your reason: (i) $6, 12, 18, 24, \dots$ (ii) $6, 12, 24, 48, \dots$ (iii) $6, 12, 20, 30, \dots$
>
> > [!check]- Answer & Why  
> > (i) Arithmetic, since the differences are all 6. (ii) Geometric, since the ratios are all 2. (iii) Neither: the differences are $6, 8, 10$ and the ratios are $2$ and $\tfrac53$. Testing both ways is what rules out the third list.

> [!question] 3. Novel transfer  
> A ball is dropped, and its first bounce reaches 200 cm. Each later bounce reaches 60% of the previous bounce's height. (a) Write the recursive and explicit rules for the height $a_n$ of bounce $n$. (b) Find the height of bounce 4.
>
> > [!check]- Answer & Why  
> > (a) "60% of the previous" is multiplying by $0.6$ each time, so it is geometric with $r = 0.6$. Recursive: $a_1 = 200$ and $a_n = 0.6\,a_{n-1}$. Explicit: $a_n = 200\,(0.6)^{n-1}$. (b) $a_4 = 200\,(0.6)^3 = 200\cdot 0.216 = 43.2$ cm. Check by stepping: $200 \to 120 \to 72 \to 43.2$ ✓. The percent-as-a-multiplier idea from earlier is what turns the words into $r$.

> [!question] 4. Spiral link (slope and exponential growth)  
> (a) The points for $5, 8, 11, 14$ are $(1,5), (2,8), (3,11), (4,14)$. What is the slope of the line through them, and how does it relate to $d$? (b) The sequence $1000, 1050, 1102.5, \dots$ grows 5% per step. Write $a_n$, and say how it relates to the exponential function $f(x) = 1000\cdot 1.05^{x}$.
>
> > [!check]- Answer & Why  
> > (a) Slope $= \dfrac{8-5}{2-1} = 3$, which equals $d$. An arithmetic sequence is a linear function looked at only at whole-number inputs, so the common difference is the slope. (b) The ratio is $1.05$, so $a_n = 1000\,(1.05)^{n-1}$. This equals $f(n-1)$, because position 1 is the *initial value* at $x=0$. So the growth factor of the exponential is the common ratio, and the exponent is shifted by one because sequences start counting at $n=1$.

---

### Retention Anchors

**Primitives**

- A sequence is a function whose inputs are the positions $n=1,2,3,\dots$. The output $a_n$ is the term.
- An explicit rule gives $a_n$ from $n$ alone. A recursive rule gives a starting value plus a way to build each term from the previous one.
- Arithmetic: $a_n = a_1+(n-1)d$ and $a_n=a_{n-1}+d$. Geometric: $a_n=a_1r^{\,n-1}$ and $a_n=r\,a_{n-1}$.

**Causal edges**

- Position $n$ is $n-1$ steps from position 1, which explains the $n-1$ in both formulas.
- A constant difference means a constant slope, so arithmetic sequences are linear functions at whole numbers.
- A constant ratio is the exponential growth factor, so geometric sequences are exponential functions at whole numbers.
- Recursive is easy to state but slow to use. Explicit is a direct jump.

**Refuted misconceptions**

- The index $n$ is *not* the term $a_n$: position and value are different things.
- $a_{n-1}$ is the previous term, *not* $a_n - 1$.
- Test both differences and ratios before choosing a formula, because some sequences are neither arithmetic nor geometric.
