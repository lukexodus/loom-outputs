## Solving One Linear Equation

### Advance Organizer

**Goal.** By the end you can take an equation with one unknown, isolate the unknown, say why each step leaves the answer unchanged, and prove your answer is right.

**Refreshers (one sentence each).**

- *Variables, Powers, and Distribution (ch00.it02):* a letter such as $x$ is a placeholder for a number, and distributing means $a(b + c) = ab + ac$.
- *Rearranging a single equation:* you have already rewritten an equation so a chosen letter stands alone, and here you learn why that works.

**Words used here.**

- An **equation** is two expressions joined by $=$. It claims they have the same value.
- The **unknown** is the letter standing for a number we don't know yet.
- A **solution** is a number that makes the equation true when it replaces the unknown.
- A **linear equation** is one where the unknown is only added, subtracted, multiplied by a number, or divided by a number. It is never raised to a power such as $x^2$.

**Three new ideas.**

1. **Equation as balance.** Both sides hold equal value, like two pans of a scale.
2. **Inverse operations.** Adding and subtracting undo each other, and so do multiplying and dividing.
3. **Check by substitution.** You put your answer back into the original equation to test it.

**Use this procedure when** there is one unknown and it appears only to the first power.

> [!question] Entry Prediction  
> Sam solves $x + 3 = 7$ by "moving the 3 over" and writes $x = 7 + 3$, so $x = 10$.  
> Predict: is $10$ a solution? Whatever you answer, say what Sam's move got wrong.

> [!check]- Answer & Why  
> No. Replace $x$ with $10$ in the original: $10 + 3 = 13$, and $13 \neq 7$. Sam's rewrite looked like a rule, but the rule has a reason. The $3$ is **added** to $x$ on the left, so undoing it means **subtracting** $3$, and that has to happen on both sides. The correct result is $x = 7 - 3 = 4$. The sign flip is not a separate trick. It is what "undo" means. The rest of this unit explains why.

### Conceptual Why + Worked Example

#### Concrete, then picture

A closed box holds an unknown number of pencils. Next to the box sit $3$ loose pencils. Together they balance exactly against a pile of $7$ pencils. To find what is in the box, you could take $3$ pencils off the left pan. The scale would tip, unless you also take $3$ pencils off the right pan. Then the box balances $4$ pencils.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 220" role="img" font-family="sans-serif" font-size="14" fill="none" stroke="currentColor" stroke-width="2">  
<title>(svg_diagram) Balance scale: left pan holds x and 3, right pan holds 7, so x + 3 = 7</title>  
<line x1="60" y1="60" x2="460" y2="60" />  
<line x1="260" y1="60" x2="260" y2="170" />  
<line x1="220" y1="170" x2="300" y2="170" />  
<line x1="60" y1="60" x2="60" y2="150" />  
<line x1="200" y1="60" x2="200" y2="150" />  
<line x1="60" y1="150" x2="200" y2="150" />  
<line x1="320" y1="60" x2="320" y2="150" />  
<line x1="460" y1="60" x2="460" y2="150" />  
<line x1="320" y1="150" x2="460" y2="150" />  
<rect x="75" y="110" width="50" height="40" />  
<text x="100" y="136" text-anchor="middle" stroke="none" fill="currentColor">x</text>  
<rect x="135" y="110" width="50" height="40" />  
<text x="160" y="136" text-anchor="middle" stroke="none" fill="currentColor">3</text>  
<rect x="350" y="110" width="80" height="40" />  
<text x="390" y="136" text-anchor="middle" stroke="none" fill="currentColor">7</text>  
<text x="130" y="176" text-anchor="middle" stroke="none" fill="currentColor">x + 3</text>  
<text x="390" y="176" text-anchor="middle" stroke="none" fill="currentColor">7</text>  
<text x="260" y="208" text-anchor="middle" stroke="none" fill="currentColor">Balanced: x + 3 = 7. Remove 3 from both pans to get x = 4.</text>  
</svg>

#### Abstract: why the steps are safe

The scale rule is the whole idea. **If the pans balance, they still balance after you do the same thing to both.** Adding $5$ to both pans, taking $2$ off both, doubling both, and halving both all keep the balance.

A second fact matters just as much. Each of those moves can be **undone**. Add $5$ and you can later subtract $5$ to return to where you were. Because every step can be undone, no number that was a solution gets lost, and no false solution sneaks in. The new equation and the old one have exactly the same solutions.

Here is what "moving a term across the equals sign" really is:

| Shortcut people say | What actually happened |
| --- | --- |
| $x + 3 = 7 \;\to\; x = 7 - 3$ | Subtract $3$ from **both** sides. On the left, $3 - 3 = 0$, so only $x$ remains. On the right, $7 - 3$ appears. |
| $x - 3 = 7 \;\to\; x = 7 + 3$ | Add $3$ to **both** sides. On the left, $-3 + 3 = 0$. On the right, $7 + 3$ appears. |

The term did not travel. It cancelled on one side and the same operation showed up on the other. The sign "flips" because the **inverse** (opposite) operation was used.

#### Worked Example 1: $3x - 5 = 16$

**Plan.** Building $3x - 5$ from $x$ takes two moves in order: multiply by $3$, then subtract $5$. You undo them in **reverse order**, the way you take off shoes before socks. That means undoing the subtraction first and the multiplication second. This is the order of operations run backwards.

1. **Add $5$ to both sides.**

   $$
   3x - 5 + 5 = 16 + 5 \;\Rightarrow\; 3x = 21
   $$

   *Why:* subtracting $5$ is undone by adding $5$. The left side's $-5 + 5$ is $0$. Doing it to both sides keeps the balance.
2. **Divide both sides by $3$.**

   $$
   \frac{3x}{3} = \frac{21}{3} \;\Rightarrow\; x = 7
   $$

   *Why:* $x$ is multiplied by $3$, and dividing by $3$ undoes that. On the left, $\frac{3}{3} = 1$, leaving $1 \cdot x = x$.
3. **Check by substitution in the original equation.**

   $$
   3(7) - 5 = 21 - 5 = 16 \;\checkmark
   $$

   *Why:* the check uses the **original** equation so that any slip in steps 1 and 2 would show up.

#### Worked Example 2: unknown on both sides, $5x + 4 = 2x + 13$

When the unknown is on both sides, first gather its terms on one side. This is the like-terms idea from ch00.it02.

1. **Subtract $2x$ from both sides.**

   $$
   5x + 4 - 2x = 2x + 13 - 2x \;\Rightarrow\; 3x + 4 = 13
   $$

   *Why:* $5x - 2x$ are like terms and combine to $3x$. On the right, $2x - 2x = 0$.
2. **Subtract $4$ from both sides.** $\;3x = 9$  
   *Why:* it undoes the "$+4$".
3. **Divide both sides by $3$.** $\;x = 3$
4. **Check.** Left side: $5(3) + 4 = 19$. Right side: $2(3) + 13 = 19$. Both sides match. $\checkmark$

#### The procedure as a path

```mermaid
flowchart TD
  A["Start: one equation, one unknown x"] --> B["Simplify each side: distribute, combine like terms"]
  B --> C["Gather x-terms on one side: add or subtract the same x-term on both sides"]
  C --> D["Undo adding or subtracting: do the opposite on both sides"]
  D --> E["Undo multiplying or dividing: do the opposite on every term of both sides"]
  E --> F["Result: x equals a number"]
  F --> G["Check: substitute into the ORIGINAL equation"]
  G -->|"both sides equal"| H["Done: solution confirmed"]
  G -->|"sides differ"| B
```

### Faded Example

Solve $2(x + 4) - 3 = 15$. Steps 1 and 5 are shown. Fill in the blanks for steps 2 to 4.

1. Distribute: $2x + 8 - 3 = 15$
2. Combine like terms: $2x + \_\_\_ = 15$
3. Undo the added number on both sides: $2x = ___$
4. Undo the multiplication on both sides: $x = \_\_\_$
5. Check in the original: $2(___ + 4) - 3 = ___$

> [!question] Fill the blanks  
> Complete steps 2 to 4 and the check. For each step, say which operation you did to **both** sides.

> [!check]- Answer & Why  
> 2. $8 - 3 = 5$, so $2x + 5 = 15$. The numbers $8$ and $-3$ are like terms (plain numbers) and combine.  
> 3. Subtract $5$ from both sides: $2x = 10$. Subtracting undoes the "$+5$".  
> 4. Divide both sides by $2$: $x = 5$. Dividing undoes the multiplication by $2$.  
> 5. Check: $2(5 + 4) - 3 = 2(9) - 3 = 18 - 3 = 15$. $\checkmark$
>
> Distributing first matters because it turns the parentheses into plain terms you can combine. The alternative is to divide by $2$ first, but then every term must be divided, which is easier to get wrong.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| **Operation on one side only** | $x + 3 = 7$, subtract $3$ from the left only, giving $x = 7$. Check: $7 + 3 = 10 \neq 7$. The scale tipped. | Do every operation to **both** sides. |
| **Wrong inverse** | $x + 3 = 7$, add $3$ to both sides, giving $x + 6 = 10$. Nothing was undone. | Pair them: add with subtract, multiply with divide. |
| **Operation skips a term** | $3x + 6 = 15$, divide only $3x$ by $3$, giving $x + 6 = 15$ and $x = 9$. Check: $3(9) + 6 = 33 \neq 15$. | Divide **every** term: $x + 2 = 5$, so $x = 3$. Or undo the $+6$ first. |
| **Negative multiplier** | In $-x = 4$, the unknown is not alone. $-x$ means $-1 \cdot x$. | Divide both sides by $-1$: $x = -4$. |
| **Checking the wrong equation** | Substituting into your rewritten equation hides an earlier slip. | Always substitute into the **original**. |
| **Zero multiplier** | Never divide by $0$, and never multiply both sides by $0$, because that step cannot be undone. If the number multiplying the unknown becomes $0$, this procedure cannot isolate it. | Stop. That case is outside this unit. |
| **Unknown with a power** | In an equation like $x^2 = 9$, the unknown is not only added, subtracted, multiplied, or divided. Undoing a power is not among the inverse operations here. | Outside this unit. This procedure covers first-power unknowns only. |

One more limit: a passing check proves your number works. It does not prove the number was found the **right** way, so a lucky wrong path can still pass. A failing check always means something went wrong.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A (unassisted)  
> Solve $4(x - 2) = 2x + 6$. Show every step, state the operation done to both sides, and check in the original equation.

> [!check]- Answer & Why
>
> 1. Distribute: $4x - 8 = 2x + 6$.
> 2. Subtract $2x$ from both sides: $2x - 8 = 6$. This gathers the unknown on one side.
> 3. Add $8$ to both sides: $2x = 14$. It undoes the "$-8$".
> 4. Divide both sides by $2$: $x = 7$.
> 5. Check: left side $4(7 - 2) = 4 \cdot 5 = 20$. Right side $2(7) + 6 = 20$. $\checkmark$
>
> The order is always: simplify, gather the unknown, undo adding or subtracting, then undo multiplying or dividing.

> [!question] Problem B (transfer to a new setting)  
> Plan A charges 150 pesos plus 5 pesos per text message. Plan B charges 100 pesos plus 7 pesos per text message. Let $t$ be the number of text messages. Write one equation saying the two plans cost the same, solve it, and check it.

> [!check]- Answer & Why  
> Plan A costs $150 + 5t$ and Plan B costs $100 + 7t$. "Same cost" gives:
>
> $$
> 150 + 5t = 100 + 7t
> $$
>
> 1. Subtract $5t$ from both sides: $150 = 100 + 2t$.
> 2. Subtract $100$ from both sides: $50 = 2t$.
> 3. Divide both sides by $2$: $25 = t$, which says the same as $t = 25$.
> 4. Check: Plan A is $150 + 5(25) = 275$ and Plan B is $100 + 7(25) = 275$. $\checkmark$
>
> Nothing about the procedure changed. Only the story is new. Subtracting the **smaller** unknown term ($5t$) keeps the remaining multiplier positive, which avoids a negative multiplier. Subtracting $7t$ instead also works and gives $-2t = -50$.

### Retention Anchors

**Decision triggers**

| If you see... | Do this |
| --- | --- |
| Parentheses | Distribute first, then combine like terms. |
| The unknown on both sides | Subtract one side's unknown term from both sides. |
| A number added to or subtracted from the unknown's term | Do the opposite on both sides. |
| A number multiplying or dividing the unknown | Do the opposite to every term on both sides. |
| A finished answer | Substitute into the **original** equation. |

**Invariants**

- Every step does the same operation to both sides, so the scale stays balanced.
- Every step can be undone, so the solutions never change.
- Undo operations in the reverse of the order they were applied.

**Error traps**

- "Moving" a term means cancelling it on one side and applying the opposite operation on the other. The sign changes because the operation is inverted.
- Dividing or multiplying only some terms.
- Checking in a rewritten equation instead of the original.
- Reading $-x$ as if it were $x$.

**Looking ahead.** The next unit puts equations like these into a picture, so you can see what a solution looks like.
