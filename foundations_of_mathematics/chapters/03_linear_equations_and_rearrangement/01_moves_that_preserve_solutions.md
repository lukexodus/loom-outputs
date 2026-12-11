## Moves That Preserve Solutions

### Advance Organizer

**Where this fits.** Chapter 3 is about rearranging equations until an unknown number is isolated. Every rearrangement is a *move*: a step that rewrites one equation as another. This unit asks one question about any move: **does the new equation have the same solutions as the old one?**

**The problem it solves.** In calculus and probability you will rearrange equations constantly. A careless move can silently throw away a correct answer or invent a false one. Neither mistake shows up in the final line, so you need a way to judge moves before you make them.

**Refresher (ch02.it03).** The *solution set* of an equation is the collection of all numbers that make it true when put in place of the variable. Two equations with the same solution set are *equivalent*.

**New ideas this unit adds:**

1. Same operation on both sides
2. Reversible versus irreversible moves
3. Hidden division by zero

> [!question] Entry Prediction  
> You know that $x = 3$. A student squares both sides (a power, meaning repeated multiplication) and writes $x^2 = 9$. The student did the same thing to both sides. **Predict:** does $x^2 = 9$ have exactly the same solutions as $x = 3$? If not, name a number that shows the difference.
>
> > [!check]- Answer & Why  
> > No. The number $-3$ makes $x^2 = 9$ true, because $(-3)(-3) = 9$ by the sign rules. It does not make $x = 3$ true. Squaring both sides *added* a solution. Squaring sends both $3$ and $-3$ to $9$, so once you reach $9$ you cannot tell which one you started from. "I did the same thing to both sides" is therefore not enough to guarantee a safe move. The rest of the unit explains what else is needed.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a balance scale

A sealed box of unknown weight $x$ grams and a $4$ g weight sit on the left pan. A $9$ g weight sits on the right pan. The scale balances, which is the equation $x + 4 = 9$.

- Take $4$ g off *both* pans. The scale still balances, and the box alone matches $5$ g.
- Take $4$ g off *only one* pan. The scale tips, so you have changed the situation.
- Put the $4$ g back on both pans. You return to the original setup, so the step could be undone.

Two things make this move trustworthy. The *same* change was made on both sides, and it can be *undone*.

#### Representational: tracking solution sets

Each row below is one move. The columns show the solution set before and after, and the relationship between them.

| Before ($A$) | Move | After ($B$) | Solutions of $A$ | Solutions of $B$ | Result |
| --- | --- | --- | --- | --- | --- |
| $x + 4 = 9$ | add $-4$ to both sides | $x = 5$ | $\{5\}$ | $\{5\}$ | **keeps** |
| $x = 3$ | square both sides | $x^2 = 9$ | $\{3\}$ | $\{3, -3\}$ | **adds** $-3$ |
| $x = 3$ | multiply both sides by $0$ | $0\cdot x = 0\cdot 3$ | $\{3\}$ | every number | **adds** many |
| $x^2 = 3x$ | divide both sides by $x$ | $x = 3$ | contains $0$ and $3$ | $\{3\}$ | **loses** $0$ |

*Check the last row.* At $x = 0$, the left side is $0^2 = 0$ and the right side is $3\cdot 0 = 0$, so $0$ is a solution of $x^2 = 3x$. It is not a solution of $x = 3$.

#### Abstract: the invariant rule

Write a move as turning equation $A$ into equation $B$. Two separate promises can hold or fail:

- **No loss** ($A \Rightarrow B$): every solution of $A$ is still a solution of $B$.
- **No extras** ($B \Rightarrow A$): every solution of $B$ was already a solution of $A$.

If both hold, then $A \Leftrightarrow B$ (ch02.it02: "if and only if"). The move is **reversible** and the solution set is unchanged. If only one holds, the move is **irreversible**, because the converse fails.

> [!question] Quick Discrimination  
> In the table, the "adds" rows break one promise and the "loses" row breaks the other. Which promise does each break?
>
> > [!check]- Answer & Why  
> > "Adds" breaks **no extras** ($B \Rightarrow A$ fails). For example, $-3$ solves $B$ but not $A$. "Loses" breaks **no loss** ($A \Rightarrow B$ fails). For example, $0$ solves $A$ but not $B$. Each failure is the converse of the other direction of the same implication.

### First-Principles Mechanism & Misconceptions

#### Why "same operation on both sides" works

The left side and right side of $A$ are two names for one number whenever the variable is a solution. Do any operation to that one number and you get one answer. So the results on the two sides are still equal. This is **same operation on both sides**: apply the identical operation to the whole left side and the whole right side.

That gives the **no-loss** promise, with one condition. The operation must actually produce a number at the solution. If it breaks there, the argument fails.

#### Why a move can still fail

```mermaid
flowchart TD
  A["Move: equation A becomes B"] --> Q1{"Same operation applied to the whole of both sides?"}
  Q1 -- "No" --> N["Not a legal move: it changes the equation"]
  Q1 -- "Yes" --> Q2{"Is the operation defined at every number that solves A?"}
  Q2 -- "No: dividing by something that can be 0" --> L["Can LOSE solutions"]
  Q2 -- "Yes" --> Q3{"Can a defined same-operation move take B back to A?"}
  Q3 -- "No: squaring, multiplying by something that can be 0" --> D["Can ADD solutions"]
  Q3 -- "Yes" --> K["KEEPS the solution set"]
```

- **Losing** happens when the operation is undefined at some solution. Dividing by $0$ is undefined, so any solution that makes the divisor $0$ is lost. When the divisor contains the unknown, this is **hidden division by zero**. The divisor looks harmless, but for some numbers it equals $0$.
- **Adding** happens when the operation destroys information. Multiplying by $0$ turns every number into $0$. Squaring turns both $3$ and $-3$ into $9$. Nothing can map back.
- **Keeping** happens for operations that are defined everywhere and can be undone. Adding $c$ is undone by adding $-c$ (the opposite). Multiplying by a number $c$ with a reciprocal is undone by multiplying by $\frac{1}{c}$. Zero has no reciprocal, which is why multiplying by $0$ cannot be undone.

#### Misconception 1: "Moving a term across and flipping its sign needs no justification"

> [!question] Predict  
> A student solves $3x = 12$ by "moving the $3$ across and flipping its sign," writing $x = 12 - 3 = 9$. Is $9$ a solution of $3x = 12$? What does this say about the shortcut?
>
> > [!check]- Answer & Why  
> > Put in $9$: $3\cdot 9 = 27$, not $12$, so $9$ is not a solution. The phrase "move across and flip the sign" is a pattern with no reason of its own, so it stretches to places where it does not belong. The correct move is to multiply both sides by the reciprocal $\frac{1}{3}$, giving $x = 4$. Check: $3\cdot 4 = 12$.

**Repair.** For $x - 7 = 2$, the move that "sends the $7$ across" is really *add $7$ to both sides*. On the left, $-7 + 7 = 0$ by inverses. Zero changes nothing in a sum, so only $x$ remains. The sign flip is a side effect of adding the opposite, not a law. Always name the operation applied to both sides.

#### Misconception 2: "Dividing both sides by $x$ is always safe"

> [!question] Predict  
> Is $0$ a solution of $x^2 = 3x$? After dividing both sides by $x$ you get $x = 3$. Is $0$ a solution of that? What happened?
>
> > [!check]- Answer & Why  
> > Yes, $0$ solves $x^2 = 3x$, since $0 = 0$. No, it does not solve $x = 3$. Dividing by $x$ means dividing by $0$ at $x = 0$, which is undefined. The move silently discarded the solution $0$.

**Repair.** Treat division by an expression containing the unknown as dangerous. Recognizing the danger is the skill for this unit.

### Worked Example (Full Reasoning)

**Problem.** Solve $-2x = 10$, writing a reason beside every line. Then classify the move.

| Line | Reason |
| --- | --- |
| $-2x = 10$ | given |
| $\dfrac{-2x}{-2} = \dfrac{10}{-2}$ | same operation on both sides: divide by $-2$, a nonzero number, so it is defined |
| $x = -5$ | the left is $x$ because $\frac{-2}{-2}=1$; the right is $-5$ because a positive divided by a negative is negative |

**Why this move keeps solutions.**

- *No loss:* dividing by the fixed number $-2$ is defined for every possible $x$.
- *No extras:* multiplying both sides of $x = -5$ by $-2$ returns $-2x = 10$ (negative times negative is positive on the left check: $-2\cdot(-5)=10$). Because the move can be undone, both solution sets are $\{-5\}$.

### Faded Examples (You Complete the Reasoning)

> [!question] Faded 1  
> Solve $x - 7 = 2$. Fill in the blanks.  
> Line 2: $(x - 7) + \underline{\ \ \ } = 2 + \underline{\ \ \ }$ (reason: ______).  
> Line 3: $x = \underline{\ \ \ }$.  
> Is the move reversible? Name the move that undoes it.
>
> > [!check]- Answer & Why  
> > Add $7$ to both sides (the same operation on both sides). The left becomes $x + (-7 + 7) = x + 0 = x$ by inverses and zero as the additive identity, and the right becomes $9$. So $x = 9$. The move is reversible: add $-7$ to both sides of $x = 9$ to return to $x - 7 = 2$. Both equations have solution set $\{9\}$.

> [!question] Faded 2  
> A student multiplies both sides of $x - 4 = 2$ by $x - 1$, getting $(x-4)(x-1) = 2(x-1)$. Does this keep, lose, or add solutions? Name a number that proves it.
>
> > [!check]- Answer & Why  
> > It **adds** a solution. At $x = 1$, the new equation reads $(-3)(0) = 2(0)$, which is $0 = 0$, true. But $x = 1$ does not solve $x - 4 = 2$, since $1 - 4 = -3$. Multiplying by $x - 1$ multiplies by $0$ at $x = 1$, which cannot be undone.

### Contrasting Cases

| Case | Start | Move | Result | Verdict | Why |
| --- | --- | --- | --- | --- | --- |
| 1 | $x - 5 = 2$ | add $5$ to both sides | $x = 7$ | **keeps** | defined everywhere, undone by adding $-5$ |
| 2 | $\frac{1}{3}x = 4$ | multiply both sides by $3$ | $x = 12$ | **keeps** | $3$ has reciprocal $\frac13$, so it can be undone |
| 3 | $x = 3$ | square both sides | $x^2 = 9$ | **adds** $-3$ | $3$ and $-3$ both map to $9$ |
| 4 | $x(x-3) = 2(x-3)$ | divide both sides by $x - 3$ | $x = 2$ | **loses** $3$ | at $x = 3$ the divisor is $0$ |
| **Non-example** | $x - 5 = 2$ | add $5$ to the **left side only** | $x = 2$ | **not a legal move** | not the same operation on both sides |

**What to notice.**

- Cases 1 and 2 use operations that are defined everywhere and reversible.
- Case 3 is defined everywhere but not reversible.
- Case 4 is a hidden division by zero. In the original equation, $x = 3$ gives $0 = 0$, and $x = 2$ gives $-2 = -2$, so both are solutions. The result $x = 2$ contains only one of them.
- The non-example changes the equation itself. The original has solution $7$ and the new one has solution $2$.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in your own words why applying the same operation to both sides guarantees that no solution is lost (as long as the operation is defined at that solution).
>
> > [!check]- Answer & Why  
> > At a solution, the two sides are equal, so they are two names for one number. Doing the same operation to that one number gives one result, so the two new sides are still equal. The solution therefore still works. The "defined" condition matters because an undefined operation (such as dividing by $0$) gives no result for the argument to use.

> [!question] 2. Discrimination  
> Classify each move as **keeps**, **loses**, or **adds**, and name the test number or reason. (a) From $x + 6 = 1$, add $-6$ to both sides. (b) From $x = 4$, multiply both sides by $x - 2$. (c) From $x^2 = 5x$, divide both sides by $x$. (d) From $x = 2$, multiply both sides by $-1$.
>
> > [!check]- Answer & Why  
> > (a) **Keeps.** Adding is always defined and is undone by adding $6$. (b) **Adds.** At $x = 2$ the new equation reads $2\cdot 0 = 4\cdot 0$, true, but $2 \ne 4$. (c) **Loses.** $x = 0$ solves $x^2 = 5x$ ($0 = 0$) but is not a solution of $x = 5$, because the division by $x$ is undefined at $0$. (d) **Keeps.** $-1$ is defined and can be undone by multiplying by $-1$ again, since $(-1)(-1) = 1$ (sign rules, ch00.it03).

> [!question] 3. Novel transfer  
> A student divides both sides of $(x-1)(x+2) = 4(x-1)$ by $x - 1$ and concludes $x + 2 = 4$, so $x = 2$. Which solution is lost? Show it satisfies the original equation.
>
> > [!check]- Answer & Why  
> > The lost solution is $x = 1$. In the original, the left side is $(0)(3) = 0$ and the right side is $4\cdot 0 = 0$, so $0 = 0$ is true. The division by $x - 1$ is a hidden division by zero at exactly $x = 1$. As a bonus, $x = 2$ is also a solution: $(1)(4) = 4$ and $4(1) = 4$.

> [!question] 4. Spiral link (ch02.it02, ch02.it03)  
> Dividing $x^2 = 3x$ by $x$ gives $x = 3$. Which implication is true between the two equations, $A \Rightarrow B$ or $B \Rightarrow A$? Which is its converse, and does the converse hold? What does this say about their solution sets?
>
> > [!check]- Answer & Why  
> > $B \Rightarrow A$ is true: if $x = 3$, multiplying both sides by $x$ gives $x^2 = 3x$, since multiplying by $x$ is defined everywhere. The converse, $A \Rightarrow B$, fails: $x = 0$ satisfies $A$ but not $B$. The implication holds in only one direction, so there is no "if and only if." The equations are not equivalent, because their solution sets differ.

### Retention Anchors

**Lean primitives**

- A *move* turns equation $A$ into equation $B$.
- Same operation on both sides: apply the identical operation to each whole side.
- Reversible move means $A \Leftrightarrow B$ (same solution set). Irreversible means only one direction of implication holds.

**Causal edges**

- Equal sides are two names for one number, so the same operation keeps them equal, which gives **no loss**.
- An operation undefined at a solution (division by $0$) breaks that argument, which causes **loss** (hidden division by zero).
- An operation that cannot be undone (multiplying by $0$, squaring) breaks the way back, which causes **extras**.

**Refuted misconceptions**

- "Move across and flip the sign" has no justification of its own. It is shorthand for adding the opposite to both sides.
- "Dividing by $x$ is always safe" is false. It can lose the solution $x = 0$ because of a hidden division by zero.

**Quick test for any move:** ask whether it is the same operation on both sides, whether it is defined at every solution, and whether it can be undone.
