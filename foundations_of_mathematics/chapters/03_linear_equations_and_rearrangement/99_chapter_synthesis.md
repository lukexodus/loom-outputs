## Chapter 3 Synthesis: Linear Equations and Rearrangement

This chapter rests on one idea: **an equation says two expressions are the same amount, and a reversible move keeps its solutions unchanged.** Solving, rearranging and word problems all use that idea.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  W["Story: give each letter a meaning and a unit"] --> E["Equation: two expressions for the same amount"]
  E --> M["Reversible moves: same operation on both whole sides, defined everywhere needed"]
  M --> P["Solution set stays the same"]
  P --> Q{"Solving for a number or for a letter?"}
  Q -->|"number"| S["Simplify and collect the x-terms"]
  Q -->|"letter"| R["Treat other letters as fixed numbers; collect and factor out the target"]
  S --> K{"Is the multiplier on the unknown zero?"}
  R --> K
  K -->|"no"| O["Divide by it: one solution"]
  K -->|"yes, ending is true"| I["Identity: every number works"]
  K -->|"yes, ending is false"| N["Contradiction: no number works"]
  O --> C["Check the original equation, then reread the story"]
  I --> C
  N --> C
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or read A when | Use or read B when | Failure mode |
| --- | --- | --- | --- |
| **A:** Rewrite one side. **B:** Operate on both sides | You expand or combine like terms, so that side's value is unchanged | You add, subtract, multiply or divide to change the value | Adding 5 to one side only |
| **A:** Reversible move. **B:** Irreversible move | Adding or subtracting, or multiplying or dividing by a nonzero number | Multiplying by 0 or squaring | Gaining false "solutions" |
| **A:** Divide by a number. **B:** Divide by a letter or group | The divisor is known to be nonzero | The divisor could be 0, so state a condition or treat that case separately | Losing a solution or an important case |
| **A:** $x = 0$. **B:** $0 = 0$ | One number, zero, is the solution | $x$ has cancelled from a reversible chain, so every number works | Reading "$0 = 0$" as "$x$ is zero" |
| **A:** Identity. **B:** Contradiction | $x$ cancels and the statement is true | $x$ cancels and the statement is false | Deciding from the cancelling alone |
| **A:** Collect terms. **B:** Factor out the target | Number multipliers combine directly: $5x - 2x = 3x$ | Letter multipliers differ: $ax - bx = (a-b)x$ | Leaving the target on both sides |
| **A:** "5 less than $n$." **B:** "5 minus $n$" | You start at $n$ and take away 5: $n - 5$ | You start at 5 and take away $n$: $5 - n$ | Copying the word order |
| **A:** Check the equation. **B:** Reread the story | You want to catch solving errors | You want to catch translation errors or impossible answers | A correct solution to the wrong equation |

### Interleaved Practice Set

Before each problem, decide what kind of situation it is. Then choose your move.

> [!question] Problem 1: The suspicious shortcut  
> Sam solves $3x = 7x$ by dividing both sides by $x$. He gets $3 = 7$ and says there is no solution. Is he right?

> [!check]- Answer & Why  
> **No. The solution is $x = 0$.**
>
> Subtract $3x$ from both sides: $0 = 4x$. Divide both sides by 4: $x = 0$.
>
> Check: $3(0) = 7(0)$, so $0 = 0$.
>
> Dividing by $x$ assumed that $x \ne 0$. That assumption removed the only solution.

> [!question] Problem 2: The missing money  
> Ana spends one third of her money on a book, then $40 on lunch. She has half of her original money left. How much did she start with?

> [!check]- Answer & Why  
> **She started with $240.**
>
> Let $m$ be her starting money in dollars.
>
> $$
> m - \frac{m}{3} - 40 = \frac{m}{2}
> $$
>
> Multiply both whole sides by 6: $6m - 2m - 240 = 3m$.
>
> Combine like terms: $4m - 240 = 3m$.
>
> Subtract $3m$ and add 240 on both sides: $m = 240$.
>
> Story check: the book costs $80 and lunch costs $40. That leaves $120, which is half of $240.

> [!question] Problem 3: Choose the ending  
> In $3(2x - 4) = 6x + k$, which value of $k$ makes every number a solution? What happens for other values of $k$? Can there ever be exactly one solution?

> [!check]- Answer & Why  
> Expand: $6x - 12 = 6x + k$. Subtract $6x$ from both sides: $-12 = k$.
>
> - If $k = -12$, the statement is true, so **every number** is a solution.
> - If $k \ne -12$, the statement is false, so there is **no solution**.
> - There is **never exactly one solution**, because the $x$-parts always match and cancel.

> [!question] Problem 4: Solve with letters  
> Solve $ax + 7 = 2x + c$ for $x$. Cover every possible case.

> [!check]- Answer & Why  
> Subtract $2x$ and 7 from both sides: $ax - 2x = c - 7$.
>
> Factor out the target: $(a - 2)x = c - 7$.
>
> - If $a \ne 2$: $x = \dfrac{c-7}{a-2}$, which is **one solution**.
> - If $a = 2$ and $c = 7$: $0 = 0$, so **every number** works.
> - If $a = 2$ and $c \ne 7$: the equation says $0 = c - 7$, which is false, so **no number** works.
>
> Number test: $a = 5$ and $c = 16$ give $x = 3$. In the original, $5(3) + 7 = 22$ and $2(3) + 16 = 22$.

### Novel Transfer Challenge

> [!question] Two print shops  
> Shop A charges a setup fee of $F$ dollars plus $p$ dollars per page. Shop B charges a setup fee of $G$ dollars plus $q$ dollars per page.
>
> 1. Find a formula for the number of pages $n$ at which both shops cost the same. State any condition.
> 2. Use it when $F = 50$, $p = 3$, $G = 110$ and $q = 1.5$.
> 3. Keep everything the same except $G = 100$. What does your answer mean for a real print order?
> 4. What happens if the two shops charge the same price per page?

> [!check]- Answer & Why  
> **1. Formula.** Both sides measure total cost in dollars:
>
> $$
> F + pn = G + qn
> $$
>
> Collect and factor: $(p - q)n = G - F$. So
>
> $$
> n = \frac{G - F}{p - q}, \quad p \ne q
> $$
>
> **2.** $n = \dfrac{110 - 50}{3 - 1.5} = 40$ pages. Check: $50 + 3(40) = 170$ and $110 + 1.5(40) = 170$.
>
> **3.** $n = \dfrac{50}{1.5} = 33\tfrac{1}{3}$. This solves the equation, but you cannot order a third of a page. **No whole number of pages gives equal costs.**
>
> - At 33 pages, A costs $149 and B costs $149.50, so A is cheaper.
> - At 34 pages, A costs $152 and B costs $151, so B is cheaper.
>
> **4.** If $p = q$, you cannot divide by $p - q$. Go back to the equation, where subtracting $pn$ from both sides gives $F = G$.
>
> - Equal fees: the shops cost the same for **every page count**.
> - Different fees: they **never** cost the same.
>
> "Every page count" means every whole number from 0 upward, because the story limits what $n$ can be.
