## One, None, or Every Number

### Advance Organizer

In the last unit you solved linear equations by doing the same operation to both sides until $x$ stood alone, then checked by substituting. Every equation so far had a tidy ending like $x = 4$. This unit asks what happens when the ending is not like that: when the $x$'s **vanish** and you are left with something like $0 = 0$ or $0 = 5$.

The problem this solves is interpretation. Without it, a learner who reaches $0 = 0$ either panics or writes $x = 0$, and both are wrong. By the end you will be able to predict, before doing much work, whether an equation has **one** solution, **none**, or **every number**, and say why.

Three new names are used here:

- **Conditional equation:** an equation that is true for some numbers but not all of them. Everything you solved last unit was conditional.
- **Identity (as a kind of equation):** an equation true for *every* number. This is a different use of the word from the *identity elements* $0$ (for adding) and $1$ (for multiplying). Context will always tell you which is meant.
- **Contradiction:** an equation true for *no* number.

### Entry Prediction

> [!question] Entry Prediction  
> Take $2(x+3) = 2x + 6$. Without solving it, try $x = 0$, $x = 1$, and $x = 10$ in both sides. Then predict: if you solve it by the usual method, what do you think the ending looks like? (a) $x = $ some single number, (b) a false statement such as $0 = 5$, (c) a true statement with no $x$ left, such as $0 = 0$.

> [!check]- Answer & Why  
> The answer is (c). At $x=0$ both sides are $6$, at $x=1$ both are $8$, and at $x=10$ both are $26$. Both sides match every time, which suggests they are the same quantity written two ways. Distribution (expanding) confirms it: $2(x+3)$ becomes $2x + 6$, which is already the right side. Solving will therefore leave a true statement with no $x$ in it.

### Intuition to Formalism (Concreteness Fading)

**Concrete: just try numbers.** Substitute $x = 0, 1, 2, 3$ into three equations and see where the two sides agree.

**Representational: a table.** Each cell shows left side / right side.

| $x$ | $3x + 2 = 11$ | $2(x+3) = 2x+6$ | $x + 4 = x + 9$ |
| --- | --- | --- | --- |
| 0 | 2 / 11 ✗ | 6 / 6 ✓ | 4 / 9 ✗ |
| 1 | 5 / 11 ✗ | 8 / 8 ✓ | 5 / 10 ✗ |
| 2 | 8 / 11 ✗ | 10 / 10 ✓ | 6 / 11 ✗ |
| 3 | 11 / 11 ✓ | 12 / 12 ✓ | 7 / 12 ✗ |

The columns behave differently:

- **First column:** matches only at $x = 3$ (conditional).
- **Second column:** matches everywhere (identity).
- **Third column:** the right side is always $5$ more than the left, so it never matches (contradiction).

**Abstract: the invariant rule.** Solving uses only reversible moves, so each step gives an *equivalent equation*, one with the same solution set. The final equation therefore has the same solution set as the original, and you can read the answer off its ending:

```mermaid
flowchart TD
  A["Start: an equation in x"] --> B["Apply reversible moves: expand, combine like terms, same operation on both sides"]
  B --> C{"Does x survive?"}
  C -->|"Yes, e.g. 3x = 12"| D["Divide: x = 4. ONE solution (conditional)"]
  C -->|"No, x cancels"| E{"What is left? A statement about plain numbers"}
  E -->|"True, e.g. 0 = 0"| F["EVERY number is a solution (identity)"]
  E -->|"False, e.g. 0 = 5"| G["NO number is a solution (contradiction)"]
```

### Worked Examples

**Example 1 (conditional): $5x - 3 = 2x + 9$**

1. Subtract $2x$ from both sides: $3x - 3 = 9$. *(Same operation on both sides, collecting the unknown on one side.)*
2. Add $3$ to both sides: $3x = 12$. *(Undoing the outermost operation first.)*
3. Divide both sides by $3$: $x = 4$. *(Division undoes multiplication.)*
4. Check: left $5\cdot 4 - 3 = 17$, right $2\cdot 4 + 9 = 17$. ✓

Solution set: $\{4\}$. The $x$ survived, so one number is selected.

**Example 2 (identity): $4(x+1) - 2x = 2x + 4$**

1. Expand: $4x + 4 - 2x = 2x + 4$. *(Distribution.)*
2. Combine like terms on the left: $2x + 4 = 2x + 4$. *(Coefficients: $4x - 2x = 2x$.)*
3. Subtract $2x$ from both sides: $4 = 4$. *(Same operation on both sides.)*

The $x$ is gone, and what remains is a true statement about plain numbers. Each step was reversible, so the original equation is true exactly when $4 = 4$ is true. That statement is true no matter what $x$ is, so **every number** is a solution.

**Example 3 (contradiction): $3(x-1) = 3x + 2$**

1. Expand: $3x - 3 = 3x + 2$.
2. Subtract $3x$ from both sides: $-3 = 2$.

The ending is false, and no choice of $x$ can change that. The original is true exactly when $-3 = 2$ is true, so **no number** is a solution. The solution set is empty, written $\varnothing$ ("the empty set", a set with nothing in it).

**Why the $x$ vanished.** In Example 2 both sides carried the same $x$-part ($2x$). In Example 3 both carried $3x$. Subtracting that shared part removes $x$ from both sides at once. What is left is a comparison of two plain numbers: equal gives an identity, unequal gives a contradiction.

### Your Turn (Faded Examples)

> [!question]  
> Finish this one: $2(x+5) = 2x + 7$. Step 1 (given): expand to get $2x + 10 = 2x + 7$. Now complete it, and say which of the three kinds it is.

> [!check]- Answer & Why  
> Subtract $2x$ from both sides to get $10 = 7$. This is false regardless of $x$, so the equation is a **contradiction** with solution set $\varnothing$. The shared $2x$ cancels, and the constants $10$ and $7$ disagree.

> [!question]  
> Solve and classify: $6x - 4 = 2(3x - 2)$. Only the first hint is given: expand the right side.

> [!check]- Answer & Why  
> Expanding gives $6x - 4 = 6x - 4$. The two sides are already identical; subtracting $6x$ gives $-4 = -4$, which is true. This is an **identity**, and every number is a solution. Test $x = 5$ as a sanity check: $26 = 26$ ✓.

> [!question]  
> Solve and classify with no hints: $7x + 1 = 4x + 13$.

> [!check]- Answer & Why  
> Subtract $4x$ to get $3x + 1 = 13$. Subtract $1$ to get $3x = 12$. Divide by $3$ to get $x = 4$. The $x$-parts ($7x$ and $4x$) differ, so $x$ survives and exactly one number works. This is **conditional**. Check: $29 = 29$ ✓.

### First-Principles Mechanism & Misconceptions

**The causal chain.** Collecting the unknown leaves something of the form "(some number) times $x$ equals (some number)":

- **Different $x$-parts** (like $7x$ and $4x$): you get $3x = 12$. The $x$ has a nonzero multiplier, so dividing undoes it and gives one answer.
- **Same $x$-parts**: they cancel, and the multiplier on $x$ becomes $0$. You are left with $0\cdot x = 0$ or $0\cdot x = 5$.

Since $0$ times *any* number is $0$, $0 \cdot x = 0$ is true for every $x$, and $0 \cdot x = 5$ is true for none. You cannot "divide by $0$ to isolate $x$", because division by zero is undefined. That is exactly why these endings do not look like $x = \text{number}$.

**Boundary condition: only reversible moves count.** Start from $x = 3$, which has solution set $\{3\}$. Multiply both sides by $0$ to get $0 \cdot x = 0 \cdot 3$, so $0 = 0$. That looks like an identity, but the original has only one solution. The problem is that multiplying by $0$ cannot be undone, since dividing back by $0$ is undefined. Treat $0 = 0$ as "every number" only when every move you made was reversible.

**Misconception 1: "$0 = 0$ means $x = 0$."**

> [!question]  
> *Predict.* A learner solves $2(x+3) = 2x + 6$, reaches $0 = 0$, and writes "$x = 0$." Test $x = 1$ in the original equation. What do you find, and what does it say about the learner's claim?

> [!check]- Answer & Why  
> *Refute.* At $x = 1$ the sides are $8$ and $8$, so $x = 1$ works too. If $x = 0$ were the only solution, $x = 1$ would fail. The statement $0 = 0$ contains no $x$, so it cannot tell you the value of $x$. *Repair.* Read $0 = 0$ as "this is true whatever $x$ is," so the solution set is every number.

**Misconception 2: "Every equation has exactly one solution."**

> [!question]  
> *Predict.* A classmate says every equation you can solve ends in $x = $ a number. Which equations from this unit are counterexamples, and why does one equation suffice?

> [!check]- Answer & Why  
> *Refute.* $x + 4 = x + 9$ has none and $2(x+3) = 2x + 6$ has every number. A claim about *all* equations is refuted by a single counterexample. *Repair.* Say instead: "an equation of this kind has one solution, none, or every number, and the ending tells me which."

### Contrasting Cases

| Equation | Ending after solving | Solution set | Kind |
| --- | --- | --- | --- |
| $2x + 1 = 2x + 5$ | $1 = 5$ (false) | $\varnothing$ | Contradiction |
| $2x + 1 = 2x + 1$ | $1 = 1$ (true) | every number | Identity |
| $2x + 1 = 5x - 8$ | $9 = 3x$, so $x = 3$ | $\{3\}$ | Conditional |
| $2(x + 3)$ (**non-example**) | no equals sign | none to find | An expression, not an equation |

The first two rows differ by a single digit on the right, yet one has no solutions and the other has all of them. The third has different $x$-parts, so $x$ survives. The non-example is a trap: an expression has no solution set, because there is nothing to be true or false. You can only simplify it or substitute into it.

### Exit Check (Unassisted Production)

> [!question]  
> **Mechanism recall.** Explain in two or three sentences why the $x$ disappears in some equations, and why that makes the ending a statement about plain numbers.

> [!check]- Answer & Why  
> When both sides have the same $x$-part after combining like terms, subtracting it from both sides removes $x$ from both at once. Only constants remain, and the statement is true or false regardless of $x$. Because every move was reversible, the original equation has the same truth for each $x$ as that final statement.

> [!question]  
> **Discrimination.** Classify each as conditional, identity, or contradiction: (a) $3(x+1) - x = 2x + 5$ (b) $5(x - 2) + x = 6x - 10$ (c) $7x - 3 = 4x + 9$.

> [!check]- Answer & Why  
> (a) $3x + 3 - x = 2x + 3$, so $2x + 3 = 2x + 5$ and $3 = 5$ is false: **contradiction**. (b) $5x - 10 + x = 6x - 10$, so $6x - 10 = 6x - 10$ and the sides are identical: **identity**. (c) $3x = 12$, so $x = 4$: **conditional**. In (a) and (b) the $x$-parts match, so $x$ cancels. In (c) they differ ($7x$ versus $4x$), so $x$ survives.

> [!question]  
> **Novel transfer.** A learner solves $4x + 6 = 2(2x + 3)$ and reaches $0 = 0$. A second learner solves $x = 3$ by multiplying both sides by $0$ and reaches $0 = 0$. Both say "every number works." Who is right, and what is the difference?

> [!check]- Answer & Why  
> Only the first is right. For $4x + 6 = 2(2x+3)$, every move (expanding, subtracting $4x$) is reversible, so $0 = 0$ truly reflects an identity. The second learner multiplied by $0$, which cannot be undone, so the final equation is no longer equivalent to $x = 3$. That equation has solution set $\{3\}$, not every number.

> [!question]  
> **Spiral link (statements, quantifiers, solution sets).** (a) Write the claim "$2(x+3) = 2x + 6$ is an identity" as a "for all" statement. (b) Why does checking $x = 0, 1, 2$ not prove it? (c) Give a counterexample to the statement "$3x + 2 = 11$ is true for all $x$."

> [!check]- Answer & Why  
> (a) "For all numbers $x$, $2(x+3) = 2x + 6$." Equivalently, the solution set is every number. (b) Three matches do not rule out a failure elsewhere. Only reasoning about an *arbitrary* $x$ (here, distribution) proves it for all of them. (c) $x = 0$ gives $2 \ne 11$, and one failing value is enough to refute a "for all" claim. A conditional equation is a "there exists" claim ("some $x$ works"), and a contradiction says "there does not exist an $x$ that works."

### Retention Anchors

- **Three outcomes:** conditional (one solution), identity (every number), contradiction (no number).
- **Causal edge:** same $x$-parts on both sides, so $x$ cancels, so the ending compares plain numbers. True means every number, false means none.
- **Causal edge:** different $x$-parts mean $x$ survives, so you divide and get one solution.
- **Why no "$x = $" appears:** the multiplier on $x$ becomes $0$, and $0 \cdot x$ is always $0$, so there is nothing to divide by.
- **Safety condition:** trust the ending only if every move was reversible. Multiplying by $0$ is not.
- **Refuted:** "$0 = 0$ means $x = 0$." It means true for every $x$.
- **Refuted:** "Every equation has exactly one solution." A single counterexample ($x+4 = x+9$) refutes it.
- **Vocabulary guard:** an *identity equation* (true for all $x$) is not the same thing as the *identity elements* $0$ and $1$.
