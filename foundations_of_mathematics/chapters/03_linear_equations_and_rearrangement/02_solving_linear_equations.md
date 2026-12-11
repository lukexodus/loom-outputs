## Solving Linear Equations

### Advance Organizer

**Goal.** By the end of this unit you can take an equation with one unknown, such as $2(x+4) = 5x - 1$ or $\frac{x-1}{2} + \frac{x}{4} = 4$, and find its solution. You will write a reason beside every line and prove the answer by checking it.

**What "linear" means here.** The unknown $x$ appears only as copies of itself that are multiplied by numbers and added or subtracted, like $3x$ or $-5x$. It is never multiplied by itself.

**What you already have (one-line refreshers).**

- *Moves That Preserve Solutions:* doing the same operation to **both whole sides** of an equation keeps the solution set unchanged.
- *Adding and Subtracting Fractions:* fractions can be combined once they share a common denominator.
- *Multiplying and Dividing Fractions:* multiplying by a reciprocal undoes multiplying by the fraction.

**Three new ideas.**

1. **Undoing operations from the outside in** — remove the *last* operation applied to $x$ first.
2. **Collecting the unknown on one side** — when $x$ appears on both sides, move all the $x$-terms to a single side.
3. **Verification by substitution** — plug the answer into the *original* equation to confirm it.

**Use this procedure when** the equation has one unknown that is never multiplied by itself.

---

> [!question] Entry Prediction  
> You can see that $x = 5$ makes $3x + 5 = 20$ true, because $3\cdot 5 + 5 = 20$. A student "divides both sides by 3" and writes $x + 5 = \frac{20}{3}$.
>
> Substitute $x = 5$ into the student's new equation. Is it still true? What went wrong?

> [!check]- Answer & Why  
> The left side is $5 + 5 = 10$ and the right side is $\frac{20}{3} \approx 6.67$. They are not equal, so the new equation has lost the solution $x=5$.
>
> The student divided only the $3x$ term. Dividing the *whole* left side by 3 gives $\frac{3x+5}{3} = x + \frac{5}{3}$, so the $5$ must be divided too. A move that treats one term differently from the rest of its side is not "the same operation on both sides," and it does not preserve solutions. This is the first trap to avoid in this unit.

---

### Conceptual Why + Worked Example

#### Concrete: a number puzzle

*"I think of a number, multiply it by 3, then add 5. The result is 20. What was my number?"*

You would not guess. You would run the story backwards: take 20, **un**-add 5 to get 15, then **un**-multiply by 3 to get 5. The last thing done is the first thing undone. You take off your shoes before your socks because you put them on in the opposite order.

#### Representational: the same story as a picture

```mermaid
flowchart LR
  subgraph build["How the equation was built (forward)"]
    direction LR
    X["x"] -->|"times 3"| A["3x"]
    A -->|"plus 5"| B["3x + 5"]
    B -->|"equals"| C["20"]
  end
  subgraph undo["How we solve it (backward, outside in)"]
    direction LR
    C2["20"] -->|"minus 5 (undo the LAST step)"| D["15"]
    D -->|"divide by 3 (undo the FIRST step)"| E["x = 5"]
  end
  build --> undo
```

The expression $3x + 5$ is *named by its last operation*, addition, so it is a sum of the terms $3x$ and $5$. That last operation is the outermost layer, and we peel it off first.

#### Abstract: the same steps with a reason on every line

**Worked Example A.** Solve $3x + 5 = 20$.

| Line | Equation | Reason (why this is allowed) |
| --- | --- | --- |
| 1 | $3x + 5 = 20$ | Given. |
| 2 | $3x + 5 - 5 = 20 - 5$ | Subtract $5$ from **both whole sides**. This undoes the outermost operation (adding 5). |
| 3 | $3x = 15$ | Adding the opposite cancels ($5 - 5 = 0$), and $20 - 5 = 15$. |
| 4 | $\frac{3x}{3} = \frac{15}{3}$ | Divide **both whole sides** by $3$. This undoes the remaining operation (multiplying by 3). Division by $3$ is safe because $3 \neq 0$. |
| 5 | $x = 5$ | Division is the inverse of multiplication, so $\frac{3x}{3} = x$. |

**Check by substitution.** Put $x = 5$ into the *original* line 1. Left: $3(5) + 5 = 20$. Right: $20$. They match. ✓

Why check the original and not line 3 or 5? A slip in your own arithmetic could make a later line agree with itself while disagreeing with the problem you were given. Only the original equation is the authority.

---

#### Collecting the unknown, with parentheses

When $x$ appears on both sides, no single "last operation" isolates it. The fix is to use the same-operation-on-both-sides move to *gather* all the $x$-terms on one side. After that, the equation looks like Example A.

**Worked Example B.** Solve $2(x+4) = 5x - 1$.

| Line | Equation | Reason |
| --- | --- | --- |
| 1 | $2(x+4) = 5x - 1$ | Given. |
| 2 | $2x + 8 = 5x - 1$ | Expand: distribution, $2$ times *each* part of the group (the area picture: $2\cdot x$ and $2\cdot 4$). |
| 3 | $2x + 8 - 2x = 5x - 1 - 2x$ | **Collect:** subtract $2x$ from both whole sides, so the $x$-terms end up on one side. I removed the *smaller* $x$-count so the leftover coefficient is positive; removing $5x$ instead also works. |
| 4 | $8 = 3x - 1$ | Combine like terms: $2x - 2x = 0$ on the left, and $5x - 2x = 3x$ on the right. |
| 5 | $8 + 1 = 3x - 1 + 1$ | Add $1$ to both sides (undo the outer subtraction). |
| 6 | $9 = 3x$ | Arithmetic. |
| 7 | $3 = x$, so $x = 3$ | Divide both sides by $3$. Equality is reversible, so we may read it right to left. |

**Check in the original.** Left: $2(3+4) = 2\cdot 7 = 14$. Right: $5(3) - 1 = 14$. ✓

---

#### Fractions: clear them with a common denominator

A fraction is awkward to work with, but multiplying by the common denominator removes it. The least common denominator is the smallest number that every denominator divides into. Multiply **every part of both whole sides** by it.

**Worked Example C.** Solve $\frac{x+1}{2} - \frac{x}{3} = 1$.

| Line | Equation | Reason |
| --- | --- | --- |
| 1 | $\frac{x+1}{2} - \frac{x}{3} = 1$ | Given. The fraction bar groups $x+1$ together. |
| 2 | $6\left(\frac{x+1}{2} - \frac{x}{3}\right) = 6\cdot 1$ | The least common denominator of $2$ and $3$ is $6$. Multiply **both whole sides** by it. |
| 3 | $3(x+1) - 2x = 6$ | Distribute the $6$ to each term: $6\cdot\frac{x+1}{2} = 3(x+1)$ and $6\cdot\frac{x}{3} = 2x$. |
| 4 | $3x + 3 - 2x = 6$ | Expand $3(x+1)$. |
| 5 | $x + 3 = 6$ | Combine like terms: $3x - 2x = x$. |
| 6 | $x = 3$ | Subtract $3$ from both sides. |

**Check.** Left: $\frac{3+1}{2} - \frac{3}{3} = 2 - 1 = 1$. Right: $1$. ✓

---

### Faded Example

Now you fill in the missing pieces. The pattern is the same: clear fractions, expand, combine, undo outside in, check.

> [!question] Faded Example  
> Solve $\dfrac{x-1}{2} + \dfrac{x}{4} = 4$.
>
> 1. The least common denominator of $2$ and $4$ is **___**. Multiply both whole sides by it: $\;\_\_\left(\frac{x-1}{2} + \frac{x}{4}\right) = \_\_\cdot 4$.
> 2. Distribute to each term: $\;\_\_\,(x-1) + \_\_\,x = \_\_$.
> 3. Expand: $\;\_\_$.
> 4. Combine like terms: $\;\_\_$.
> 5. Undo the outermost operation (the subtraction): $\;\_\_$.
> 6. Undo the multiplication by dividing both sides: $\;x = \_\_$.
> 7. Check in the **original** equation: left side $= \_\_$, right side $= \_\_$.

> [!check]- Answer & Why
>
> 1. The LCD is $4$: $\;4\left(\frac{x-1}{2} + \frac{x}{4}\right) = 4\cdot 4$. Both $2$ and $4$ divide into $4$, so every fraction disappears.
> 2. $\;2(x-1) + x = 16$. Here $4\cdot\frac{x-1}{2} = 2(x-1)$ and $4\cdot\frac{x}{4} = x$.
> 3. $\;2x - 2 + x = 16$. The $2$ multiplies *both* $x$ and $-1$.
> 4. $\;3x - 2 = 16$. Like terms: $2x + x = 3x$.
> 5. $\;3x = 18$. Add $2$ to both sides.
> 6. $\;x = 6$. Divide both sides by $3$.
> 7. Left: $\frac{6-1}{2} + \frac{6}{4} = \frac{5}{2} + \frac{3}{2} = \frac{8}{2} = 4$. Right: $4$. ✓
>
> The common mistake is multiplying only the fractions by $4$ and forgetting that the right side must be multiplied by $4$ too. If you had left the right side as $4$, the check would have failed: $\frac{5}{2}+\frac{3}{2}=4$, but your wrong line would have claimed $3x-2=4$.

---

### Boundary Conditions & Failure Modes

The procedure is reliable only when each move is the **same operation applied to every part of both sides**. Substitution is your detector. If a line is wrong, a known solution will stop working in it.

| Failure mode | What it looks like | Why it fails | Repair |
| --- | --- | --- | --- |
| Operating on one term | $3x + 5 = 20 \to x + 5 = \frac{20}{3}$ | Dividing a side by 3 divides *each term* of it. | Write $\frac{3x+5}{3}$, or subtract $5$ first. |
| Operating on one side | $3x + 5 = 20 \to 3x = 20 - 5$ *(no explanation of the right side)* is fine, but $3x + 5 - 5 = 20$ is not | The equation was changed on one side only, so the two sides are no longer equal. | Do it to both sides, and write the operation on both. |
| Partial distribution | $2(x+4) \to 2x + 4$ | The $2$ multiplies *every* part of the group. | $2x + 8$. |
| Dropping the group's sign | $10 - (x - 2) \to 10 - x - 2$ | Subtracting a group means adding the opposite of *each* part. | $10 - x + 2$. |
| Forgetting a side when clearing fractions | $6\left(\frac{x}{2}\right) = 5$ | The right side must also be multiplied by $6$. | $6\left(\frac{x}{2}\right) = 6\cdot 5$. |
| Skipping the check | Stopping at $x = 6$ | A slip anywhere goes unnoticed. | Substitute into the original. |

**Two boundary notes.**

- **Divide only by numbers you can see are not zero**, like $3$. Dividing both sides by something that contains $x$ can be a hidden division by zero, so do not do it here.
- **If every $x$ vanishes** during the collecting step (for instance, you reach something like $4 = 7$), this procedure has not produced a number for $x$. Stop and recheck your lines. What such outcomes mean is the subject of the next unit.

---

### Exit Check (Unassisted Problem & Transfer)

Try each part without looking at the earlier examples. Write a reason beside every line and finish with a check.

> [!question] Exit Check  
> **Problem A (unassisted).** Solve $4(x - 2) + 3 = 2x + 9$ and verify your answer.
>
> **Problem B (transfer: find the error).** A student solves $3(x-2) = x + 6$ like this:
>
| Line | Work |
| --- | --- |
| 1 | $3(x-2) = x + 6$ |
| 2 | $3x - 2 = x + 6$ |
| 3 | $2x - 2 = 6$ |
| 4 | $2x = 8$ |
| 5 | $x = 4$ |
>
> Use substitution to show the answer $x=4$ is wrong, find the first bad line, and give the correct solution.

> [!check]- Answer & Why  
> **Problem A.**
>
> - $4(x-2) + 3 = 2x + 9$. Given.
> - $4x - 8 + 3 = 2x + 9$. Expand: $4$ times *each* part, $4x$ and $-8$.
> - $4x - 5 = 2x + 9$. Combine like terms $-8 + 3 = -5$.
> - $2x - 5 = 9$. Collect: subtract $2x$ from both whole sides.
> - $2x = 14$. Undo the outer subtraction: add $5$ to both sides.
> - $x = 7$. Divide both sides by $2$.
>
> **Check:** Left: $4(7-2)+3 = 4\cdot 5 + 3 = 23$. Right: $2(7)+9 = 23$. ✓
>
> **Problem B.**
>
> - **Substitution test on the original:** Left: $3(4-2) = 3\cdot 2 = 6$. Right: $4 + 6 = 10$. Since $6 \neq 10$, $x=4$ is not a solution.
> - **First bad line:** Line 2. The $3$ was multiplied by $x$ but not by $-2$, so $3(x-2)$ became $3x - 2$ instead of $3x - 6$. Lines 3 to 5 were valid moves, but they were applied to an equation that no longer matched the original.
> - **Correct work:** $3x - 6 = x + 6$, then $2x - 6 = 6$ (subtract $x$ from both sides), then $2x = 12$ (add $6$), then $x = 6$.
> - **Check:** Left: $3(6-2) = 12$. Right: $6 + 6 = 12$. ✓
>
> Notice that every later move in the student's work was valid. One bad line was enough to ruin the answer, and only the check against the *original* equation exposed it.

---

### Retention Anchors

**Decision flow (what to do first).**

```mermaid
flowchart TD
  S["Start: one-unknown linear equation"] --> F{"Any fractions?"}
  F -->|"yes"| F1["Multiply BOTH whole sides by the least common denominator"]
  F -->|"no"| P
  F1 --> P{"Any parentheses?"}
  P -->|"yes"| P1["Expand: multiply EVERY part of the group"]
  P -->|"no"| L
  P1 --> L["Combine like terms on each side"]
  L --> X{"x on both sides?"}
  X -->|"yes"| X1["Collect: add or subtract an x-term on BOTH sides"]
  X -->|"no"| U
  X1 --> U["Undo outside in: last operation first"]
  U --> C["Check in the ORIGINAL equation"]
```

**Decision triggers.**

- *See a fraction bar?* Multiply the whole of each side by the least common denominator.
- *See a group in parentheses?* Expand it before anything else, with a reason on the line.
- *See $x$ on both sides?* Subtract one $x$-term from both sides.
- *Only one $x$ left?* Find the last operation applied to it and undo that one first.

**Invariants (true after every valid line).**

- The solution set has not changed. This is why a true solution stays a solution.
- Each operation was applied to the *whole* of both sides, never to one term only.
- A reason is written beside the line.

**Error traps.**

- Dividing or multiplying one term instead of the whole side.
- Changing only one side of the equation.
- Distributing to the first term of a group only.
- Checking the last line instead of the original equation.

**Looking ahead.** In the next unit, *One, None, or Every Number in Linear Equations and Rearrangement*, you will see what happens when the $x$-terms cancel completely and the procedure no longer lands on a single number.
