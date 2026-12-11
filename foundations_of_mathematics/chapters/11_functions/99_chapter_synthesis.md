## Chapter 11 Synthesis: Functions

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Function: each input gives exactly one output"]
    B["Domain: allowed inputs"]
    C["Range: outputs actually produced"]
    D["Piecewise rule: conditions must not overlap"]
    E["Composition: output of g becomes input of f"]
    F["Composite domain: x allowed by g, and g(x) allowed by f"]
    G["Transformations: change the input side or output side of a parent"]
    H["One-to-one: different inputs give different outputs"]
    I["Inverse: undoes f, last step first"]
    J["Restrict the domain"]

    A -->|"requires knowing which inputs count"| B
    B -->|"inputs fed through the rule produce"| C
    A -->|"allows several formulas if each input has one owner"| D
    D -->|"pool outputs of all pieces"| C
    A -->|"outputs can be fed into another rule"| E
    E -->|"inner output must be legal for outer"| F
    B --> F
    E -->|"composing with shifts and scales gives"| G
    G -->|"moves anchor points, so can move"| C
    G -->|"input-side changes can move"| B
    A -->|"reversing needs one input per output"| H
    H -->|"yes"| I
    H -->|"no"| J
    J -->|"creates a one-to-one piece"| I
    E -->|"verify both compositions give the input back"| I
    C -->|"becomes the domain of the inverse"| I
    B -->|"becomes the range of the inverse"| I
```

**The thread running through the chapter:** "one input, one output" makes $f(x)$ meaningful. Composition chains rules forward, and an inverse runs a rule backward, which works only if no two inputs landed on the same output.

### Side-by-Side Discrimination Table

| Confusable pair | What each means | Quick test | Failure mode |
| --- | --- | --- | --- |
| $f(x-2)$ vs. $f(x)-2$ | Graph moves **right** 2 vs. **down** 2 | Is the $-2$ inside the input slot or outside? | Reading $f(x-2)$ as a left shift |
| $f(g(x))$ vs. $f(x)\cdot g(x)$ | Rules in series vs. two outputs multiplied | Does $g$'s output go **into** $f$? | Multiplying when asked to compose |
| $f(g(x))$ vs. $g(f(x))$ | $g$ acts first vs. $f$ acts first | Find which rule touches $x$ first | Assuming order does not matter |
| $f^{-1}(x)$ vs. $\dfrac{1}{f(x)}$ | Undoes $f$ vs. reciprocal of the output | Does applying it after $f$ return $x$? | Treating $-1$ as a power |
| Vertical vs. horizontal line test | Is it a function? vs. Is it one-to-one? | Repeated input vs. repeated output | Rejecting $x^2$ as "not a function" |
| Domain vs. range | Allowed inputs vs. produced outputs | $x$-axis vs. $y$-axis | Listing excluded inputs as the range |
| $f(x+h)$ vs. $f(x)+f(h)$ | One evaluation vs. two outputs added | Substitute the whole input in parentheses | Distributing $f$ like multiplication |
| Original vs. simplified formula | The chain sets the domain; simplifying may hide limits | What could fail **before** cancelling? | Gaining inputs that were never allowed |

### Interleaved Practice Set

> [!question] Problem 1: The vanishing square root  
> Let $f(x) = x^2 + 1$ and $g(x) = \sqrt{x - 2}$. Find $f(g(x))$, then give its domain and range.

> [!check]- Answer & Why  
> **Compose:** $f(g(x)) = (\sqrt{x-2})^2 + 1 = x - 1$.
>
> **Domain:** $x \ge 2$. The inner rule needs $x - 2 \ge 0$, and $f$ accepts every real number. The simplified form $x - 1$ hides this requirement.
>
> **Range:** $[1, \infty)$.
>
> - *Bound:* if $x \ge 2$, then $x - 1 \ge 1$.
> - *Existence:* for any $y \ge 1$, the input $x = y + 1$ is at least $2$ and produces $y$.

> [!question] Problem 2: Spot both errors  
> A student writes, for $f(x) = 3x - 6$:
>
> 1. $f^{-1}(x) = \dfrac{1}{3x - 6}$
> 2. $f(x - 2) = f(x) - f(2)$
>
> Correct each line and show why the original fails.

> [!check]- Answer & Why  
> **Line 1:** $f$ multiplies by $3$, then subtracts $6$. Undo in reverse order: add $6$, then divide by $3$.
>
> $$
> f^{-1}(x) = \frac{x + 6}{3}
> $$
>
> The student's version fails a test: $f(3) = 3$, so the inverse must send $3$ back to $3$. The reciprocal gives $\frac{1}{3}$.
>
> **Line 2:** $f(x - 2) = 3(x - 2) - 6 = 3x - 12$. But $f(x) - f(2) = (3x - 6) - 0 = 3x - 6$. They differ because $f$ is a rule, not a factor that distributes.
>
> **Graph check:** the $x$-intercept moves from $2$ to $4$, so $f(x-2)$ is a shift right by $2$.

> [!question] Problem 3: Two pieces, one output
>
> $$
> r(x) = \begin{cases} x + 4, & x < 0 \\ x^2, & x \ge 0 \end{cases}
> $$
>
> 1. Find $r(r(-3))$.
> 2. What is the range of $r$?
> 3. Does $r$ have an inverse function? If not, give a restriction that does.

> [!check]- Answer & Why  
> **1.** $r(-3) = 1$ uses the first piece. Then $r(1) = 1$ uses the second. So $r(r(-3)) = 1$. Choose the piece again at every application.
>
> **2.** The first piece produces $(-\infty, 4)$ and the second produces $[0, \infty)$. Pooled, the range is **all real numbers**.
>
> **3.** No. $r(-3) = r(1) = 1$, so the output $1$ cannot be traced back to one input. Restricting to $x \ge 0$ gives $r(x) = x^2$ with inverse $\sqrt{x}$. (Restricting to $x < 0$ also works, with inverse $x - 4$ for $x < 4$.)

> [!question] Problem 4: Move it, then undo it  
> Let $h(x) = 2\sqrt{x + 3} - 4$.
>
> 1. Where does the anchor point $(4, 2)$ of $\sqrt{x}$ land?
> 2. State the domain and range of $h$.
> 3. Find $h^{-1}$, including its domain.

> [!check]- Answer & Why  
> **1.** Shift left $3$ for the input side. Double the output, then subtract $4$. The point $(4, 2)$ moves to $(1, 0)$.
>
> **2.** Domain $[-3, \infty)$ and range $[-4, \infty)$.
>
> **3.** Undo outside in: add $4$, divide by $2$, square, subtract $3$.
>
> $$
> h^{-1}(x) = \left(\frac{x + 4}{2}\right)^2 - 3, \qquad x \ge -4
> $$
>
> The condition $x \ge -4$ is required because it is the range of $h$. Without it, the formula describes a whole parabola, which is not one-to-one.
>
> **Check:** $h^{-1}(0) = 4 - 3 = 1$, which reverses the point $(1, 0)$.

### Novel Transfer Challenge

> [!question] The receipt detective  
> A delivery app charges a base fee by distance $d$ in kilometres:
>
> $$
> F(d) = \begin{cases} 50, & 0 < d \le 2 \\ 50 + 15(d - 2), & d > 2 \end{cases}
> $$
>
> You have a **10% discount** and a **₱20 voucher**. The app applies the discount first, then the voucher.
>
> 1. Would applying the voucher first be better or worse for you?
> 2. Describe the graph of the final price $P(d)$ as a transformation of the graph of $F$.
> 3. A receipt shows ₱106. How far was the delivery?
> 4. Another receipt shows ₱25. How far was that one?

> [!check]- Answer & Why  
> Let $D(c) = 0.9c$ and $V(c) = c - 20$.
>
> **1. Order of composition:**
>
> - Discount first: $V(D(c)) = 0.9c - 20$
> - Voucher first: $D(V(c)) = 0.9c - 18$
>
> Voucher first costs ₱2 **more**, because the discount then shrinks the voucher's value too.
>
> **2. Transformation:** $P(d) = 0.9F(d) - 20$. Compress the graph of $F$ vertically by a factor of $0.9$, then shift it down $20$. Distances do not change, since both changes are on the output side.
>
> **3. Run the chain backward:** undo the voucher first ($106 + 20 = 126$), then the discount ($126 / 0.9 = 140$). Since $140 > 50$, use the second piece: $50 + 15(d - 2) = 140$, so $d = 8$ km.
>
> **4. It cannot be determined.** Undoing gives $F(d) = 50$, which is true for **every** $d$ with $0 < d \le 2$. All we know is that the trip was at most 2 km.
>
> **The big idea:** $P$ is a function (each distance has one price), but it is not one-to-one on $d > 0$ (one price can match many distances). On the restricted domain $d \ge 2$, it can be inverted:
>
> $$
> d = \frac{P + 2}{13.5}, \qquad P \ge 25
> $$
>
> This inverse returns $d = 2$ for ₱25 only because the restriction has already ruled out shorter trips.
