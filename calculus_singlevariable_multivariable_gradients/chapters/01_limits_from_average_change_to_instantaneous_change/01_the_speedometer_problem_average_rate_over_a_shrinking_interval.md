## The speedometer problem: average rate over a shrinking interval

### Advance Organizer

**Where this fits.** Every tool in this course (derivatives, integrals, partial derivatives, gradients, Jacobians) grows from two moves:

- **Shrink a window until averages settle.** This is this chapter, and this unit is its first step.
- **Add up many small pieces.** This is accumulation, which comes later.

**The problem this unit solves.** A speedometer shows your speed *at one instant*. But speed means distance ÷ time, and a single instant lasts zero seconds. How can a number exist? We answer by experiment first and algebra second.

**Terms we will use (all pre-trained here):**

- $s(t)$ is the distance traveled, in meters, after $t$ seconds. It is a function: one output per input.
- The **window** (interval) $[t,\, t+h]$ runs from time $t$ to time $t+h$. The letter $h$ is the window's length in seconds, and $h>0$.
- The **average rate** over that window is (change in $s$) ÷ (change in time) $= \dfrac{s(t+h)-s(t)}{h}$, with units meters per second (m/s).
- The **secant line** through $(t, s(t))$ and $(t+h, s(t+h))$ has exactly this average rate as its slope.

**Refreshers.** Functions give one output per input (ch00.it01). Binomial squares expand as $(a+b)^2=a^2+2ab+b^2$ (ch00.it03). Slope is rise over run, and a secant's slope is an average rate (ch00.it07).

> [!question] Entry Prediction  
> A ball is dropped. In a simplified model, it has fallen $s(t)=t^2$ meters after $t$ seconds. At $t=3$ it has fallen 9 m, and at $t=4$ it has fallen 16 m, so its average speed over $[3,4]$ is $\frac{16-9}{1}=7$ m/s.
>
> Commit to a guess before reading on:
>
> 1. If you instead average over a shorter window $[3,\,3.1]$, will the average be exactly 7, larger than 7, or smaller than 7?
> 2. What number do you think a speedometer would read at exactly $t=3$?

> [!check]- Answer & Why
>
> 1. **Smaller than 7.** The ball speeds up as it falls. The window $[3,4]$ includes moments late in that second, when the ball is fastest. A shorter window starting at 3 leaves those fast late moments out, so its average drops.
> 2. **About 6 m/s.** This is a guess for now. The next section computes it, and the algebra confirms it. If you guessed a little under 7, you were on the right track.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: build the shrinking-$h$ table by hand

**Worked Example 1.** Find the average speed over $[3,\,3+h]$ for $s(t)=t^2$, with $h=1,\ 0.1,\ 0.01,\ 0.001$.

*Step 1: record the starting position.* $s(3)=3^2=9$ m. This is the same for every row, so compute it once.

*Step 2: for each $h$, find the position at the window's end and subtract.* For $h=0.1$ the end is $t=3.1$:

- $s(3.1)=3.1^2=9.61$ m
- Distance covered: $9.61-9=0.61$ m

*Step 3: divide by the window length.* $\dfrac{0.61\ \text{m}}{0.1\ \text{s}}=6.1$ m/s. We divide because a rate is distance per second, and the window lasted $h$ seconds.

*Step 4: repeat for the other rows.*

| $h$ (s) | $t+h$ | $s(t+h)$ | $s(t+h)-s(3)$ | average rate (m/s) |
| --- | --- | --- | --- | --- |
| 1 | 4 | 16 | 7 | **7** |
| 0.1 | 3.1 | 9.61 | 0.61 | **6.1** |
| 0.01 | 3.01 | 9.0601 | 0.0601 | **6.01** |
| 0.001 | 3.001 | 9.006001 | 0.006001 | **6.001** |

*Step 5: read the pattern.* The averages are 7, 6.1, 6.01, 6.001. Each time $h$ shrinks by a factor of 10, the gap above 6 also shrinks by a factor of 10 (1, 0.1, 0.01, 0.001). The averages are **settling toward 6 m/s**, though no row equals 6.

#### Stage 2 — Representational: the same story as a picture and a flow

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 300" role="img" aria-labelledby="svgt" style="max-width:100%;height:auto">  
 <title id="svgt">Parabola s = t² with two secant lines starting at t = 3 (svg_diagram)</title>  
 <line x1="40" y1="260" x2="420" y2="260" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="260" x2="40" y2="10" stroke="currentColor" stroke-width="1.5" />  
 <text x="400" y="278" font-size="12" fill="currentColor">t (s)</text>  
 <text x="46" y="18" font-size="12" fill="currentColor">s (m)</text>  
 <polyline fill="none" stroke="`#3b82f6`" stroke-width="2.5" points="40,260 80,257 120,248 160,233 200,212 240,185 280,152 320,113 360,68 400,17" />  
 <line x1="240" y1="194" x2="400" y2="26" stroke="`#f97316`" stroke-width="2" />  
 <line x1="240" y1="191" x2="400" y2="35" stroke="`#16a34a`" stroke-width="2" stroke-dasharray="6 4" />  
 <circle cx="280" cy="152" r="4.5" fill="currentColor" />  
 <circle cx="320" cy="113" r="4" fill="`#16a34a`" />  
 <circle cx="360" cy="68" r="4" fill="`#f97316`" />  
 <text x="248" y="278" font-size="12" fill="currentColor">3</text>  
 <text x="328" y="278" font-size="12" fill="currentColor">3.5</text>  
 <text x="368" y="278" font-size="12" fill="currentColor">4</text>  
 <text x="52" y="142" font-size="12" fill="currentColor">(3, 9)</text>  
 <text x="60" y="36" font-size="12" fill="`#f97316`">h = 1 secant: slope 7 m/s</text>  
 <text x="60" y="54" font-size="12" fill="`#16a34a`">h = 0.5 secant: slope 6.5 m/s</text>  
</svg>

Both secants start at the point $(3,9)$ on the curve $s=t^2$. The **shorter** window ($h=0.5$, dashed) gives the **flatter** secant, 6.5 m/s instead of 7 m/s. The two axes use different pixel scales, so compare which line is flatter, not the drawn angles. Shrinking $h$ pivots the second point toward the first, and the secant's slope moves toward one number.

```mermaid
flowchart TD
  A["Pick a moment t and a window length h > 0"] --> B["Window runs from t to t+h"]
  B --> C["Distance covered: s(t+h) - s(t)"]
  C --> D["Divide by h: average speed in m/s"]
  D --> E["Shrink h: 1, 0.1, 0.01, 0.001"]
  E --> F["Averages settle toward ONE number"]
  D --> G["Shortcut: set h = 0 first?"]
  G --> H["0 m divided by 0 s = 0/0: no answer"]
  H --> I["Signal: simplify the expression first"]
  I --> J["Result: 2t + h"]
  J --> F
```

The right-hand branch is the trap. Setting $h=0$ before simplifying leads to $0/0$, which is a dead end. The other path, shrinking $h$ and reading what the averages do, leads somewhere.

#### Stage 3 — Abstract: replace the numbers with a symbol $t$

The table used $t=3$. Does the pattern depend on that choice? **Worked Example 2** repeats the work with $t$ left unspecified.

*Step 1: write the average rate for $s(t)=t^2$.*

$$
\frac{s(t+h)-s(t)}{h}=\frac{(t+h)^2-t^2}{h}
$$

*Step 2: expand the square.* From ch00.it03, $(t+h)^2=t^2+2th+h^2$.

$$
\frac{t^2+2th+h^2-t^2}{h}
$$

*Step 3: combine like terms.* The $t^2$ and $-t^2$ cancel, leaving

$$
\frac{2th+h^2}{h}
$$

*Step 4: find a common factor of the whole numerator.* Both terms contain $h$, so $2th+h^2=h(2t+h)$.

*Step 5: cancel the common **factor** $h$.* This is legal because $h$ multiplies the whole numerator and $h\neq 0$ (every window has positive length).

$$
\frac{h(2t+h)}{h}=2t+h
$$

*Step 6: cross-check with the table.* At $t=3$ the formula gives $6+h$, which equals 7, 6.1, 6.01, 6.001 for $h=1,\,0.1,\,0.01,\,0.001$. These match the table row for row.

**The new idea, stated.** The simplified average $2t+h$ is always exactly $h$ above the number $2t$. As $h$ shrinks, that gap shrinks as far as we like. We say the averages **settle toward $2t$**, and we write

$$
\lim_{h\to 0}\,(2t+h)=2t
$$

read as "the value that $2t+h$ settles toward as $h$ shrinks." The **limit** is the value a quantity settles toward. It is not the quantity's value at $h=0$. We define the **instantaneous speed** at time $t$ as this settling value, so for $s(t)=t^2$ it is $2t$ m/s.

#### Faded examples (you finish the work)

**Faded Example A.** Same recipe, $t=1$. The first row is done: $s(1)=1$, $s(2)=4$, change $=3$, average $=3$ m/s.

> [!question] Complete the rows for $h=0.1,\ 0.01,\ 0.001$ (compute $s(1+h)$, subtract $s(1)=1$, divide by $h$). Then state what the averages settle toward.

> [!check]- Answer & Why
>
| $h$ | $s(1+h)$ | change | average |
| --- | --- | --- | --- |
| 0.1 | 1.21 | 0.21 | 2.1 |
| 0.01 | 1.0201 | 0.0201 | 2.01 |
| 0.001 | 1.002001 | 0.002001 | 2.001 |
>
> The averages 3, 2.1, 2.01, 2.001 settle toward **2 m/s**. This matches $2t+h$ at $t=1$, which is $2+h$. Dividing by $h$ at each row is what turns a tiny distance (0.002001 m) into a rate (2.001 m/s).

**Faded Example B.** Fill the blanks in the symbolic version.

> [!question] $\dfrac{(t+h)^2-t^2}{h}=\dfrac{t^2+\underline{\ \ (a)\ \ }+h^2-t^2}{h}=\dfrac{\underline{\ \ (b)\ \ }}{h}=\underline{\ \ (c)\ \ }$. Fill in (a), (b), (c), and say what the averages settle toward.

> [!check]- Answer & Why  
> (a) $2th$. This is the middle term of the binomial square. (b) $2th+h^2=h(2t+h)$. After the $t^2$ terms cancel, $h$ is a factor of every remaining term. (c) $2t+h$. We cancel the common *factor* $h$, never a common *term*. The averages settle toward $2t$, because the leftover $h$ is exactly the gap, and it shrinks.

---

### First-Principles Mechanism & Misconceptions

**Why $0/0$ is not an answer.** Division undoes multiplication: $a/b=c$ means $b\cdot c=a$.

- $5/0=c$ would need $0\cdot c=5$. No number does that, so $5/0$ has no value.
- $0/0=c$ would need $0\cdot c=0$. Every number works, so there is no unique answer.

At $h=0$ the "average" is $0\ \text{m}\div 0\ \text{s}$. Because that answer is not unique, $0/0$ cannot be the speed. The signal it gives is that the expression is hiding structure, so **simplify first** (here, cancel the factor $h$) and then see what remains.

**Boundary conditions (when this model works, and when it doesn't):**

- **A table suggests; it never proves.** Four rows can't rule out surprises between and beyond them. Picture a contrived rule that gives $6+h$ at $h=1,\,0.1,\,0.01,\,0.001$ but $100$ at every other $h$. Its table would look identical to ours. Only the exact gap $2t+h$ minus $2t$ equals $h$ proves the settling.
- **Never set $h=0$ in the unsimplified fraction.** The result is $0/0$.
- **Units travel with the answer.** Distance in meters over time in seconds gives m/s.
- **Not every quantity settles.** Later units say when it does. Here we have an exact formula showing that it does.

#### Misconception 1: "Instantaneous speed is undefined because no time elapses"

**Predict.**

> [!question] A classmate says: "At exactly $t=3$ no time passes, so $0\text{ m}\div 0\text{ s}$ means the ball has no defined speed at that instant." Using your table, does that argument show there is no instantaneous speed?

> [!check]- Answer & Why (Refute)  
> The classmate is right about one thing: the average over a zero-length window is $0/0$ and means nothing. But the argument slides from "the average over zero time is undefined" to "no speed exists at that instant," and that does not follow.
>
> Our table shows that for every window with $h>0$, the average is a perfectly good number, and those numbers (7, 6.1, 6.01, 6.001) crowd toward 6. A real speedometer works this way too: it measures distance over a tiny window and reports that rate. The reading it gives is the value those averages settle toward, never an average over zero time.

**Repair.** Instantaneous speed at time $t$ is *not* "the average over zero time." It is **the number the averages over shrinking windows settle toward.** That number exists (6 m/s at $t=3$), even though the zero-length window gives $0/0$.

#### Misconception 2: "The limit is what you get by plugging in $h=0$"

**Predict.**

> [!question] Try the plug-in rule on the fraction $\dfrac{(3+h)^2-9}{h}$ at $h=0$. What do you get, and what does that say about the rule?

> [!check]- Answer & Why (Refute)  
> Plugging in gives $\dfrac{(3)^2-9}{0}=\dfrac{0}{0}$, which is no value at all. Yet the table clearly shows the averages settling toward 6. So here is a limit that exists with **no value at $h=0$ whatsoever**. The limit therefore can't be defined as "the value at $h=0$."
>
> After simplifying to $6+h$, it is tempting to set $h=0$ and read off 6. The *reason* 6 is right is the exact gap: $6+h$ is always exactly $h$ above 6, and $h$ shrinks. Later units explain precisely when the plug-in shortcut is safe.

**Repair.** A limit describes what a quantity does as $h$ gets small but still positive. The value at $h=0$ may not exist, so it is never the definition.

#### Bridge to several inputs (preview, not examined here)

The same recipe works when a quantity depends on **two inputs** and you nudge one of them. In machine learning, a **loss** is a single number scoring how wrong a model is, and its inputs are the model's adjustable knobs. In physics, the quantity might be a field's strength depending on position. Take $f(x,y)=x^2+y^2$ at $(x,y)=(3,1)$, where $f=10$.

**Worked step: nudge $x$ by $h$, hold $y=1$.**

$$
\frac{f(3+h,1)-10}{h}=\frac{(9+6h+h^2)+1-10}{h}=\frac{6h+h^2}{h}=6+h\ \longrightarrow\ 6
$$

> [!question] Do the same, nudging $y$ by $h$ while holding $x=3$. Predict which input the value responds to faster, then compute the settling value.

> [!check]- Answer & Why  
> $\dfrac{f(3,1+h)-10}{h}=\dfrac{9+(1+2h+h^2)-10}{h}=\dfrac{2h+h^2}{h}=2+h\longrightarrow 2$. So nudging $x$ changes $f$ about three times as fast as nudging $y$ (rate 6 versus 2). The settled pair $(6,\,2)$, one rate per input, is what later chapters assemble into the **gradient**. When the inputs themselves change with time, these rates combine through the **multivariable chain rule**. Both are built from the single-variable idea you just practiced.

---

### Contrasting Cases

| Case | $s(t)$, moment | Simplified average | Settles toward | What happens at $h=0$ in the *unsimplified* fraction |
| --- | --- | --- | --- | --- |
| Example 1 | $t^2$, $t=3$ | $6+h$ | 6 m/s | $0/0$ |
| Example 2 | $t^2$, $t=1$ | $2+h$ | 2 m/s | $0/0$ |
| Example 3 | $t^2$, $t=0$ (released from rest) | $h$ | 0 m/s | $0/0$ |
| Example 4 | $5t$, $t=3$ (constant speed) | $5$ for every $h$ | 5 m/s | $0/0$ |

*How to read it.* Example 3: $s(h)-s(0)=h^2$, so the average is $\frac{h^2}{h}=h$. A ball released from rest has speed 0 at that instant even though it is about to speed up. Example 4: $\frac{5(t+h)-5t}{h}=\frac{5h}{h}=5$. For constant speed the averages never change, so the settling value equals every average.

**Non-example A: a long-window average.** The average over $[3,6]$ is $\frac{36-9}{3}=9$ m/s. This is a legitimate average, but $h=3$ is not small. It is not the speed at $t=3$. It tells you the typical speed over those three seconds, not the speed at the start of them.

**Non-example B: plugging in $h=0$ first.** For $\frac{(3+h)^2-9}{h}$ at $h=0$ you get $\frac{0}{0}$, which is not 6, not 0, and not any number. This is not an answer. It is a signal to simplify before concluding anything.

---

### Exit Check (Unassisted Production)

> [!question] **1. Mechanism recall.** For $s(t)=t^2$ at $t=2$, build the full table for $h=1,\,0.1,\,0.01,\,0.001$ by hand. Then simplify $\frac{s(2+h)-s(2)}{h}$ symbolically and compare it to your table.

> [!check]- Answer & Why  
> $s(2)=4$. Rows: $h=1$: $s(3)=9$, change 5, average **5**. $h=0.1$: $s(2.1)=4.41$, change 0.41, average **4.1**. $h=0.01$: $s(2.01)=4.0401$, average **4.01**. $h=0.001$: $s(2.001)=4.004001$, average **4.001**. Symbolically: $\frac{(2+h)^2-4}{h}=\frac{4h+h^2}{h}=4+h$, which reproduces 5, 4.1, 4.01, 4.001 exactly. The averages settle toward **4 m/s**. The algebra shows the gap above 4 is exactly $h$, which the table could only suggest.

> [!question] **2. Discrimination.** Which of these statements about the speed at $t=2$ are justified, and what is wrong with each of the others?  
> (i) The averages 5, 4.1, 4.01, 4.001 settle toward 4, so the instantaneous speed is 4 m/s.  
> (ii) The speed at $t=2$ is $0/0$, so it does not exist.  
> (iii) The table never reaches exactly 4, so there is no speed of 4.  
> (iv) The table alone proves the speed is exactly 4.  
> (v) Simplifying gives $4+h$, so the gap above 4 is exactly $h$.

> [!check]- Answer & Why  
> **(i) and (v) are justified.** (ii) confuses the average over a zero-length window ($0/0$, meaningless) with the value the averages settle toward. (iii) mistakes "settling toward" for "reaching": a limit need not be attained by any row. (iv) overclaims: four rows suggest but never prove, and the exact algebra in (v) is what proves it.

> [!question] **3. Novel transfer.** A new motion has $s(t)=t^2+3t$. At $t=2$, compute the average rate for $h=0.1$ by hand. Then simplify $\frac{s(t+h)-s(t)}{h}$ symbolically and state what the averages settle toward at $t=2$.

> [!check]- Answer & Why  
> $s(2)=4+6=10$ and $s(2.1)=4.41+6.3=10.71$, so the average is $\frac{0.71}{0.1}=$ **7.1** m/s. Symbolically: $\frac{(t+h)^2+3(t+h)-t^2-3t}{h}=\frac{2th+h^2+3h}{h}=\frac{h(2t+h+3)}{h}=2t+h+3$. The common factor $h$ cancels, because every term of the numerator contains it. At $t=2$ this is $7+h$, which gives 7.1 at $h=0.1$ (matching the table), so the averages settle toward **7 m/s**. The added $3t$ term contributes a constant 3 m/s, just like Example 4's constant-speed case.

> [!question] **4. Spiral link (ch00.it07).** The secant line through $(3,\,9)$ and $(3.5,\,12.25)$ on $s=t^2$ has slope $\frac{\text{rise}}{\text{run}}$. Compute it, say which window length $h$ it corresponds to, and check it against $6+h$.

> [!check]- Answer & Why  
> Rise $=12.25-9=3.25$ m, run $=3.5-3=0.5$ s, slope $=\frac{3.25}{0.5}=$ **6.5 m/s**. The window is $[3,\,3.5]$, so $h=0.5$. The formula gives $6+0.5=6.5$ ✓. This is the dashed secant in the diagram. A secant's slope *is* an average rate over its window, which is why shrinking the window shrinks the secant toward a single slope.

---

### Retention Anchors

**Lean primitives**

- Average rate over $[t,t+h]$ $=\dfrac{s(t+h)-s(t)}{h}$ (units: m/s), the slope of a secant.
- **Limit** = the value a quantity settles toward as $h$ shrinks. It is not the value at $h=0$.
- For $s(t)=t^2$: $\dfrac{s(t+h)-s(t)}{h}=2t+h$, which settles toward $2t$.

**Causal edges**

- Shorter window $\Rightarrow$ average depends less on later, faster moments $\Rightarrow$ it moves toward the speed at the start.
- Setting $h=0$ gives $0\text{ m}\div 0\text{ s}=0/0$ (any number would "work") $\Rightarrow$ signal to simplify first.
- Cancel the common *factor* $h$ $\Rightarrow$ leftover $2t+h$ $\Rightarrow$ the gap above $2t$ is exactly $h$ $\Rightarrow$ settling is *proved*, not just suggested.
- Same recipe on $f(x,y)$: nudge one input, hold the others $\Rightarrow$ one settled rate per input (preview of the gradient).

**Refuted misconceptions**

- ✗ "Instantaneous speed is undefined because no time elapses." ✓ It is what averages over shrinking windows settle toward; only the zero-length average is $0/0$.
- ✗ "The limit is the value you get by plugging in $h=0$." ✓ The unsimplified average is $0/0$ at $h=0$ and the limit still exists. A table suggests a limit but never proves it.
