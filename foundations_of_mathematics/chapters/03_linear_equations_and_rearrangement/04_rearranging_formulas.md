## Rearranging Formulas

### Advance Organizer

**Goal:** Take a formula that contains several letters, pick one letter, and get it alone on one side. Then state when the result is valid.

**What you already know (ch03.it02):** To solve a linear equation, you do the same operation to both sides, undo operations from the outside in, and check by substituting your answer.

**New words, explained now:**

- A **formula** is an equation that ties several letters together, such as $v = u + at$.
- The **target** is the one letter you want alone.
- **Other letters as fixed numbers:** while you work, treat every non-target letter as a number that is fixed but unknown, just like the $3$ and $2$ in $11 = 3 + 2t$. They are not a second thing to solve for.

**Use this procedure when** you need one letter of a formula expressed using the others, so you can later plug numbers in or compare formulas.

> [!question] Entry Prediction  
> A formula says $A = P + Prt$. A student wants $P$ alone and subtracts $Prt$ from both sides, writing $P = A - Prt$.  
> Suppose you know $A = 110$, $r = 0.10$, $t = 1$. Can you use the student's answer to find $P$? What is wrong with it?
>
> > [!check]- Answer & Why  
> > No. The right side contains $P$ again, so you would need $P$ to find $P$. The subtraction was a legal move, because the same operation was done to both sides. But it did not isolate the target. The target is isolated only when it appears on **one side and nowhere on the other**. The fix is in the second worked example below.

---

### Conceptual Why + Worked Example

**Why the steps work.** Each step is a move that preserves solutions (ch03.it01). Doing the same thing to both sides keeps the equation true. Fixed letters behave exactly like numbers, so every rule you know about numbers applies to them. The only new danger is dividing by a letter, because that letter might stand for $0$. Division by zero is undefined, so dividing by a letter is allowed only when that letter is not zero. We write $a \ne 0$ for "$a$ is any number except zero." This is a **nonzero-divisor condition**.

**Worked Example 1: solve $v = u + at$ for $t$.**

*Concrete first.* With numbers: $11 = 3 + 2t$. Subtract $3$, getting $8 = 2t$. Divide by $2$, getting $t = 4$.

*Now the same moves with letters:*

| Step | Equation | Reason |
| --- | --- | --- |
| 1 | $v = u + at$ | Given |
| 2 | $v - u = at$ | Subtract $u$ from both sides. The outermost operation touching $at$ is the addition of $u$, so we undo it first. |
| 3 | $\dfrac{v-u}{a} = t$ | Divide both sides by $a$, which undoes "multiply by $a$". This is legal only if $a \ne 0$. |
| 4 | $t = \dfrac{v-u}{a}$, with $a \ne 0$ | Equality is reversible, so we may swap sides. We record the condition with the answer. |

*Verify by substitution:* with $u = 3$, $a = 2$, $v = 11$, the formula gives $\frac{11-3}{2} = 4$ ✓. With letters: $u + a\cdot\frac{v-u}{a} = u + (v-u) = v$ ✓.

*Why the condition matters:* if $a = 0$, the original reads $v = u + 0\cdot t$, so $t$ vanishes and the formula says nothing about it. No answer for $t$ exists to find.

---

**Worked Example 2: solve $A = P + Prt$ for $P$ (the target appears twice).**

*Representational idea:* $P$ is hidden in two terms, so subtracting one term cannot clear it. Instead, gather $P$ into **one** place by factoring out the repeated target. This is the distributive property (ch01.it04) run backwards: $P + Prt = P\cdot 1 + P\cdot rt = P(1 + rt)$.

| Step | Equation | Reason |
| --- | --- | --- |
| 1 | $A = P + Prt$ | Given |
| 2 | $A = P(1 + rt)$ | Factor out the common factor $P$ (distribution in reverse) |
| 3 | $\dfrac{A}{1+rt} = P$ | Divide both sides by $(1+rt)$. Legal only if $1 + rt \ne 0$. |
| 4 | $P = \dfrac{A}{1+rt}$, with $1 + rt \ne 0$ | Swap sides and state the condition |

*Verify:* with $A = 110$, $r = 0.10$, $t = 1$: $P = \frac{110}{1.1} = 100$. Check in the original: $100 + 100(0.10)(1) = 110$ ✓.

*Why the condition:* the divisor here is the whole group $1 + rt$, not a single letter. If $rt = -1$, then $1 + rt = 0$ and step 2 says $A = P\cdot 0 = 0$, which holds for every $P$ (when $A = 0$) or for none (otherwise).

```mermaid
flowchart TD
    A["Mark the target letter"] --> B{"Does the target appear in more than one term?"}
    B -- "Yes" --> C["Collect all target terms on one side, everything else on the other"]
    C --> D["Factor the target out as a common factor"]
    B -- "No" --> E["Undo operations around the target, outside in"]
    D --> F["Divide by the group multiplying the target"]
    E --> F
    F --> G["State: divisor is not 0"]
    G --> H["Verify with numbers"]
```

---

### Faded Example

Solve $ax + b = cx + d$ for $x$. Fill in each blank, then open the answer.

| Step | Equation | Reason |
| --- | --- | --- |
| 1 | $ax + b = cx + d$ | Given |
| 2 | $ax - cx + b = d$ | Subtract ___ from both sides |
| 3 | $ax - cx = d - b$ | Subtract ___ from both sides |
| 4 | $x(\_\_\_) = d - b$ | Factor out ___ |
| 5 | $x = \_\_\_$ | Divide both sides by ___, valid only if ___ |

> [!question] Fill the blanks  
> Complete steps 2 to 5, including the condition. Then test your result with $a = 5$, $b = 1$, $c = 2$, $d = 10$.
>
> > [!check]- Answer & Why
> >
> > - Step 2: subtract $cx$. Step 3: subtract $b$. These bring every $x$-term to the left and every other term to the right.
> > - Step 4: $x(a - c) = d - b$, factoring out the repeated target $x$.
> > - Step 5: $x = \dfrac{d-b}{a-c}$, valid only if $a - c \ne 0$, i.e. $a \ne c$.
> >
> > Test: $x = \frac{10-1}{5-2} = 3$. In the original, $5(3)+1 = 16$ and $2(3)+10 = 16$ ✓.  
> > The target stays on one side only, so the answer is usable.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Divisor could be $0$ | The step is undefined, so the "answer" may not exist | Write the condition beside the answer, e.g. $a \ne 0$ |
| Target in two or more terms | Subtracting one term leaves the target on both sides | Collect, then factor the target out |
| The factored group equals $0$ | The equation stops involving the target: no solution at all, or every number works | Examine that case separately. In the faded example, if $a = c$ the equation becomes $b = d$. If $b \ne d$ it is a contradiction. If $b = d$ it is an identity. |
| Splitting a sum over a letter | Writing $\dfrac{a+b}{a} = b$ is false | Counterexample: $a = 2$, $b = 3$ gives $\frac{5}{2} \ne 3$. Correctly, $\dfrac{a+b}{a} = \dfrac{a}{a} + \dfrac{b}{a} = 1 + \dfrac{b}{a}$. |
| Dividing only one term | Dividing just one term by $a$ changes the equation | Divide **every** term, or the whole side |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Solve $ab = c + a$ for $a$. Show a reason beside every line and state the condition.
>
> > [!check]- Answer & Why
> >
> > | Equation | Reason |
> > | --- | --- |
> > | $ab = c + a$ | Given |
> > | $ab - a = c$ | Subtract $a$ so every $a$-term is on the left |
> > | $a(b - 1) = c$ | Factor out the repeated target $a$ |
> > | $a = \dfrac{c}{b-1}$, with $b \ne 1$ | Divide both sides by $b-1$ |
> >
> > Check: $b = 3$, $c = 4$. The original is $3a = 4 + a$, so $2a = 4$ and $a = 2$. The formula gives $\frac{4}{2} = 2$ ✓. If $b = 1$, the original becomes $a = c + a$. That is a contradiction when $c \ne 0$ and an identity when $c = 0$, so the formula does not apply.

> [!question] Transfer  
> Now solve the same equation, $ab = c + a$, for $b$. A classmate writes $b = \dfrac{c + a}{a} = c$. Find the error and give the correct result with its condition.
>
> > [!check]- Answer & Why  
> > Divide both sides by $a$ (legal only if $a \ne 0$): $b = \dfrac{c+a}{a}$. This is correct. The classmate's last step wrongly "cancelled" $a$ across an addition, the same mistake as $\frac{a+b}{a} = b$. Division distributes over both terms: $\dfrac{c+a}{a} = \dfrac{c}{a} + 1$.  
> > Test with $c = 4$, $a = 2$: $b = \frac{6}{2} = 3$, and $\frac{4}{2}+1 = 3$ ✓. The classmate's $b = c = 4$ fails, since $2\cdot 4 = 8 \ne 4 + 2$.  
> > Final: $b = \dfrac{c}{a} + 1$, with $a \ne 0$. The target is $b$ here, so only one letter of the group changes roles.

---

### Retention Anchors

**Decision triggers**

- See the target in more than one term → collect, then **factor it out**.
- About to divide by a letter or a group → write "divisor $\ne 0$" beside it.
- Finished → ask: is the target missing from the other side?

**Invariants**

- Every move is the same operation on both sides, so equality is preserved.
- Non-target letters are fixed numbers throughout.
- Always verify with concrete numbers.

**Error traps**

- Target left on both sides (e.g. $P = A - Prt$).
- "Cancelling" across a sum: $\frac{a+b}{a} \ne b$. The correct split is $1 + \frac{b}{a}$.
- Dropping the condition, or dividing by an expression that could be $0$.
