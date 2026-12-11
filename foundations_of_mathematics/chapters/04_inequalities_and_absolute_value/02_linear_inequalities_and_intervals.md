## Linear Inequalities and Intervals

### Advance Organizer

**Goal.** You will solve a *linear inequality*, meaning a condition like $2x + 3 < 9$ where the unknown $x$ appears only by itself (never squared). You will also join two conditions with "and" or "or," and write every answer three ways: as symbols, as a picture on the number line, and in *interval notation* (a short bracket code introduced below).

**Refreshers from earlier units.**

- *Order and Inequality Moves:* adding or subtracting the same number on every part keeps the order. Multiplying or dividing by a negative number reverses it.
- *Solving Linear Equations:* undo operations from the outside in, then verify by substitution.

**When this procedure applies.** A question asks "which numbers make this true?" and the condition uses one of these symbols:

| Symbol | Read as | Is the boundary number itself a solution? |
| --- | --- | --- |
| $<$ | less than | No |
| $\le$ | less than or equal to | Yes |
| $>$ | greater than | No |
| $\ge$ | greater than or equal to | Yes |

> [!question] Entry Prediction  
> A classmate solves $-3x + 2 < 11$ and reports "$x < -3$." Before solving it yourself, test $x = 0$ and $x = -5$ in the *original* inequality. Is the classmate right? Also predict how many numbers satisfy the inequality: one, a few, or something else?

> [!check]- Answer & Why  
> The classmate is wrong. For $x = 0$: $-3(0) + 2 = 2$, and $2 < 11$ is true, yet $0 < -3$ is false, so the classmate's answer misses a real solution. For $x = -5$: $-3(-5) + 2 = 17$, and $17 < 11$ is false, yet $-5 < -3$ is true, so the classmate's answer includes a number that fails. The classmate forgot to reverse the symbol when dividing by $-3$: from $-3x < 9$ the correct step gives $x > -3$. The numbers that work form a whole stretch of the number line, infinitely many, not a single answer. An equation usually pins down one number; an inequality describes a region.

### Conceptual Why + Worked Example

#### Why the moves are safe, and why one move reverses

A solution set (the collection of all numbers that make a statement true) is preserved by a step when the new inequality has exactly the same solutions as the old one. Two kinds of steps do this:

1. **Add or subtract the same number on every part.** This slides everything along the number line by the same distance, so no position swaps.
2. **Multiply or divide by the same positive number.** This stretches or shrinks distances from zero but keeps left-to-right order.

Multiplying or dividing by a **negative** number also flips each point to its opposite, across zero. Since $2 < 5$ ($2$ sits left of $5$), their opposites satisfy $-2 > -5$ ($-2$ now sits right of $-5$). The left-right order swaps, so the symbol must swap too.

#### Interval notation and endpoints

An *interval* is a solution set that forms one unbroken stretch of the number line. An *endpoint* is a number where the stretch stops. In the picture, an **open circle** means the endpoint is not included, and a **filled circle** means it is. In interval notation, a **parenthesis** $($ or $)$ means not included, and a **bracket** $[$ or $]$ means included.

| Statement | Number line | Interval |
| --- | --- | --- |
| $x > -3$ | open circle at $-3$, shaded right | $(-3, \infty)$ |
| $x \le 3$ | filled circle at $3$, shaded left | $(-\infty, 3]$ |
| $-2 < x \le 3$ | open at $-2$, filled at $3$, shaded between | $(-2, 3]$ |

The symbol $\infty$ ("infinity") is not a number. It means "the stretch never ends in this direction," so it always gets a parenthesis. Here the parentheses mean "endpoint excluded" and nothing more.

#### Worked Example 1: a single inequality

Solve $7 - 2x \ge 1$.

1. **Subtract $7$ from both sides:** $-2x \ge -6$. *Why:* the outermost operation on $x$ is "add $7$," so undo it first, as in equations. Subtracting keeps the symbol.
2. **Divide both sides by $-2$ and reverse the symbol:** $x \le 3$. *Why:* $-2$ is negative, so order flips: $\ge$ becomes $\le$.
3. **Verify:** $x = 3$ gives $7 - 6 = 1 \ge 1$ (true, so the endpoint belongs). $x = 0$ gives $7 \ge 1$ (true). $x = 4$ gives $-1 \ge 1$ (false, correctly excluded).
4. **Write it three ways:** "$x \le 3$"; a filled circle at $3$ shaded leftward; $(-\infty, 3]$.

#### Worked Example 2: "and" (a chain)

Solve $-1 < 2x + 3 \le 9$.

This chain is shorthand for two statements that must **both** hold: $-1 < 2x + 3$ **and** $2x + 3 \le 9$. The middle piece is shared, so every move must be applied to **all three parts**.

1. **Subtract $3$ from all parts:** $-4 < 2x \le 6$.
2. **Divide all parts by $2$** (positive, so no reversal): $-2 < x \le 3$.
3. **Verify:** $x = 3$ gives $9$, and $-1 < 9 \le 9$ is true. $x = -2$ gives $-1$, and $-1 < -1$ is false. $x = 0$ gives $3$ (true).
4. **Interval:** $(-2, 3]$.

"And" means the overlap of the two conditions:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 490 200" role="img" aria-label="Number lines showing x greater than negative 2, x at most 3, and their overlap" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>(svg_diagram) "And" means overlap: x &gt; −2 and x ≤ 3</title>  
<text x="20" y="22" fill="currentColor">x &gt; −2</text>  
<g transform="translate(0 40)"><g><line x1="20" y1="0" x2="462" y2="0" stroke="currentColor" stroke-width="1.5" /><line x1="40" y1="-4" x2="40" y2="4" stroke="currentColor" /><line x1="80" y1="-4" x2="80" y2="4" stroke="currentColor" /><line x1="120" y1="-4" x2="120" y2="4" stroke="currentColor" /><line x1="160" y1="-4" x2="160" y2="4" stroke="currentColor" /><line x1="200" y1="-4" x2="200" y2="4" stroke="currentColor" /><line x1="240" y1="-4" x2="240" y2="4" stroke="currentColor" /><line x1="280" y1="-4" x2="280" y2="4" stroke="currentColor" /><line x1="320" y1="-4" x2="320" y2="4" stroke="currentColor" /><line x1="360" y1="-4" x2="360" y2="4" stroke="currentColor" /><line x1="400" y1="-4" x2="400" y2="4" stroke="currentColor" /><line x1="440" y1="-4" x2="440" y2="4" stroke="currentColor" /><text x="40" y="20" text-anchor="middle" fill="currentColor">−4</text><text x="80" y="20" text-anchor="middle" fill="currentColor">−3</text><text x="120" y="20" text-anchor="middle" fill="currentColor">−2</text><text x="160" y="20" text-anchor="middle" fill="currentColor">−1</text><text x="200" y="20" text-anchor="middle" fill="currentColor">0</text><text x="240" y="20" text-anchor="middle" fill="currentColor">1</text><text x="280" y="20" text-anchor="middle" fill="currentColor">2</text><text x="320" y="20" text-anchor="middle" fill="currentColor">3</text><text x="360" y="20" text-anchor="middle" fill="currentColor">4</text><text x="400" y="20" text-anchor="middle" fill="currentColor">5</text><text x="440" y="20" text-anchor="middle" fill="currentColor">6</text></g></g><line x1="126" y1="40" x2="466" y2="40" stroke="`#2f6fdb`" stroke-width="6" stroke-opacity="0.6" />  
<polygon points="466,34 478,40 466,46" fill="`#2f6fdb`" fill-opacity="0.6" />  
<circle cx="120" cy="40" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="20" y="82" fill="currentColor">x ≤ 3</text>  
<g transform="translate(0 100)"><g><line x1="20" y1="0" x2="462" y2="0" stroke="currentColor" stroke-width="1.5" /><line x1="40" y1="-4" x2="40" y2="4" stroke="currentColor" /><line x1="80" y1="-4" x2="80" y2="4" stroke="currentColor" /><line x1="120" y1="-4" x2="120" y2="4" stroke="currentColor" /><line x1="160" y1="-4" x2="160" y2="4" stroke="currentColor" /><line x1="200" y1="-4" x2="200" y2="4" stroke="currentColor" /><line x1="240" y1="-4" x2="240" y2="4" stroke="currentColor" /><line x1="280" y1="-4" x2="280" y2="4" stroke="currentColor" /><line x1="320" y1="-4" x2="320" y2="4" stroke="currentColor" /><line x1="360" y1="-4" x2="360" y2="4" stroke="currentColor" /><line x1="400" y1="-4" x2="400" y2="4" stroke="currentColor" /><line x1="440" y1="-4" x2="440" y2="4" stroke="currentColor" /><text x="40" y="20" text-anchor="middle" fill="currentColor">−4</text><text x="80" y="20" text-anchor="middle" fill="currentColor">−3</text><text x="120" y="20" text-anchor="middle" fill="currentColor">−2</text><text x="160" y="20" text-anchor="middle" fill="currentColor">−1</text><text x="200" y="20" text-anchor="middle" fill="currentColor">0</text><text x="240" y="20" text-anchor="middle" fill="currentColor">1</text><text x="280" y="20" text-anchor="middle" fill="currentColor">2</text><text x="320" y="20" text-anchor="middle" fill="currentColor">3</text><text x="360" y="20" text-anchor="middle" fill="currentColor">4</text><text x="400" y="20" text-anchor="middle" fill="currentColor">5</text><text x="440" y="20" text-anchor="middle" fill="currentColor">6</text></g></g><line x1="20" y1="100" x2="320" y2="100" stroke="`#2f6fdb`" stroke-width="6" stroke-opacity="0.6" />  
<polygon points="20,94 8,100 20,106" fill="`#2f6fdb`" fill-opacity="0.6" />  
<circle cx="320" cy="100" r="6" fill="currentColor" />  
<text x="20" y="142" fill="currentColor">both: −2 &lt; x ≤ 3</text>  
<g transform="translate(0 160)"><g><line x1="20" y1="0" x2="462" y2="0" stroke="currentColor" stroke-width="1.5" /><line x1="40" y1="-4" x2="40" y2="4" stroke="currentColor" /><line x1="80" y1="-4" x2="80" y2="4" stroke="currentColor" /><line x1="120" y1="-4" x2="120" y2="4" stroke="currentColor" /><line x1="160" y1="-4" x2="160" y2="4" stroke="currentColor" /><line x1="200" y1="-4" x2="200" y2="4" stroke="currentColor" /><line x1="240" y1="-4" x2="240" y2="4" stroke="currentColor" /><line x1="280" y1="-4" x2="280" y2="4" stroke="currentColor" /><line x1="320" y1="-4" x2="320" y2="4" stroke="currentColor" /><line x1="360" y1="-4" x2="360" y2="4" stroke="currentColor" /><line x1="400" y1="-4" x2="400" y2="4" stroke="currentColor" /><line x1="440" y1="-4" x2="440" y2="4" stroke="currentColor" /><text x="40" y="20" text-anchor="middle" fill="currentColor">−4</text><text x="80" y="20" text-anchor="middle" fill="currentColor">−3</text><text x="120" y="20" text-anchor="middle" fill="currentColor">−2</text><text x="160" y="20" text-anchor="middle" fill="currentColor">−1</text><text x="200" y="20" text-anchor="middle" fill="currentColor">0</text><text x="240" y="20" text-anchor="middle" fill="currentColor">1</text><text x="280" y="20" text-anchor="middle" fill="currentColor">2</text><text x="320" y="20" text-anchor="middle" fill="currentColor">3</text><text x="360" y="20" text-anchor="middle" fill="currentColor">4</text><text x="400" y="20" text-anchor="middle" fill="currentColor">5</text><text x="440" y="20" text-anchor="middle" fill="currentColor">6</text></g></g><line x1="126" y1="160" x2="320" y2="160" stroke="`#2f6fdb`" stroke-width="6" stroke-opacity="0.9" />  
<circle cx="120" cy="160" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="320" cy="160" r="6" fill="currentColor" />  
</svg>

#### Worked Example 3: "or" (two separate pieces)

Solve $3x - 1 < -7$ **or** $2x + 1 \ge 9$.

"Or" means a number qualifies if it satisfies **at least one** condition. The two conditions share nothing, so solve each on its own.

1. **First condition:** add $1$: $3x < -6$. Divide by $3$ (positive): $x < -2$.
2. **Second condition:** subtract $1$: $2x \ge 8$. Divide by $2$: $x \ge 4$.
3. **Combine:** the solution set is every number satisfying either one. In interval notation, join the two pieces with the symbol $\cup$ ("joined with"): $(-\infty, -2) \cup [4, \infty)$.
4. **Verify:** $x = -3$ gives $-10 < -7$ (true). $x = 4$ gives $9 \ge 9$ (true). $x = 0$ gives $-1 < -7$ (false) and $1 \ge 9$ (false), so $0$ is correctly excluded.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 490 200" role="img" aria-label="Number lines showing x less than negative 2, x at least 4, and the two pieces joined by or" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>(svg_diagram) "Or" means joined pieces: x &lt; −2 or x ≥ 4</title>  
<text x="20" y="22" fill="currentColor">x &lt; −2</text>  
<g transform="translate(0 40)"><g><line x1="20" y1="0" x2="462" y2="0" stroke="currentColor" stroke-width="1.5" /><line x1="40" y1="-4" x2="40" y2="4" stroke="currentColor" /><line x1="80" y1="-4" x2="80" y2="4" stroke="currentColor" /><line x1="120" y1="-4" x2="120" y2="4" stroke="currentColor" /><line x1="160" y1="-4" x2="160" y2="4" stroke="currentColor" /><line x1="200" y1="-4" x2="200" y2="4" stroke="currentColor" /><line x1="240" y1="-4" x2="240" y2="4" stroke="currentColor" /><line x1="280" y1="-4" x2="280" y2="4" stroke="currentColor" /><line x1="320" y1="-4" x2="320" y2="4" stroke="currentColor" /><line x1="360" y1="-4" x2="360" y2="4" stroke="currentColor" /><line x1="400" y1="-4" x2="400" y2="4" stroke="currentColor" /><line x1="440" y1="-4" x2="440" y2="4" stroke="currentColor" /><text x="40" y="20" text-anchor="middle" fill="currentColor">−4</text><text x="80" y="20" text-anchor="middle" fill="currentColor">−3</text><text x="120" y="20" text-anchor="middle" fill="currentColor">−2</text><text x="160" y="20" text-anchor="middle" fill="currentColor">−1</text><text x="200" y="20" text-anchor="middle" fill="currentColor">0</text><text x="240" y="20" text-anchor="middle" fill="currentColor">1</text><text x="280" y="20" text-anchor="middle" fill="currentColor">2</text><text x="320" y="20" text-anchor="middle" fill="currentColor">3</text><text x="360" y="20" text-anchor="middle" fill="currentColor">4</text><text x="400" y="20" text-anchor="middle" fill="currentColor">5</text><text x="440" y="20" text-anchor="middle" fill="currentColor">6</text></g></g><line x1="20" y1="40" x2="114" y2="40" stroke="`#2f6fdb`" stroke-width="6" stroke-opacity="0.6" />  
<polygon points="20,34 8,40 20,46" fill="`#2f6fdb`" fill-opacity="0.6" />  
<circle cx="120" cy="40" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="20" y="82" fill="currentColor">x ≥ 4</text>  
<g transform="translate(0 100)"><g><line x1="20" y1="0" x2="462" y2="0" stroke="currentColor" stroke-width="1.5" /><line x1="40" y1="-4" x2="40" y2="4" stroke="currentColor" /><line x1="80" y1="-4" x2="80" y2="4" stroke="currentColor" /><line x1="120" y1="-4" x2="120" y2="4" stroke="currentColor" /><line x1="160" y1="-4" x2="160" y2="4" stroke="currentColor" /><line x1="200" y1="-4" x2="200" y2="4" stroke="currentColor" /><line x1="240" y1="-4" x2="240" y2="4" stroke="currentColor" /><line x1="280" y1="-4" x2="280" y2="4" stroke="currentColor" /><line x1="320" y1="-4" x2="320" y2="4" stroke="currentColor" /><line x1="360" y1="-4" x2="360" y2="4" stroke="currentColor" /><line x1="400" y1="-4" x2="400" y2="4" stroke="currentColor" /><line x1="440" y1="-4" x2="440" y2="4" stroke="currentColor" /><text x="40" y="20" text-anchor="middle" fill="currentColor">−4</text><text x="80" y="20" text-anchor="middle" fill="currentColor">−3</text><text x="120" y="20" text-anchor="middle" fill="currentColor">−2</text><text x="160" y="20" text-anchor="middle" fill="currentColor">−1</text><text x="200" y="20" text-anchor="middle" fill="currentColor">0</text><text x="240" y="20" text-anchor="middle" fill="currentColor">1</text><text x="280" y="20" text-anchor="middle" fill="currentColor">2</text><text x="320" y="20" text-anchor="middle" fill="currentColor">3</text><text x="360" y="20" text-anchor="middle" fill="currentColor">4</text><text x="400" y="20" text-anchor="middle" fill="currentColor">5</text><text x="440" y="20" text-anchor="middle" fill="currentColor">6</text></g></g><line x1="360" y1="100" x2="466" y2="100" stroke="`#2f6fdb`" stroke-width="6" stroke-opacity="0.6" />  
<polygon points="466,94 478,100 466,106" fill="`#2f6fdb`" fill-opacity="0.6" />  
<circle cx="360" cy="100" r="6" fill="currentColor" />  
<text x="20" y="142" fill="currentColor">either one</text>  
<g transform="translate(0 160)"><g><line x1="20" y1="0" x2="462" y2="0" stroke="currentColor" stroke-width="1.5" /><line x1="40" y1="-4" x2="40" y2="4" stroke="currentColor" /><line x1="80" y1="-4" x2="80" y2="4" stroke="currentColor" /><line x1="120" y1="-4" x2="120" y2="4" stroke="currentColor" /><line x1="160" y1="-4" x2="160" y2="4" stroke="currentColor" /><line x1="200" y1="-4" x2="200" y2="4" stroke="currentColor" /><line x1="240" y1="-4" x2="240" y2="4" stroke="currentColor" /><line x1="280" y1="-4" x2="280" y2="4" stroke="currentColor" /><line x1="320" y1="-4" x2="320" y2="4" stroke="currentColor" /><line x1="360" y1="-4" x2="360" y2="4" stroke="currentColor" /><line x1="400" y1="-4" x2="400" y2="4" stroke="currentColor" /><line x1="440" y1="-4" x2="440" y2="4" stroke="currentColor" /><text x="40" y="20" text-anchor="middle" fill="currentColor">−4</text><text x="80" y="20" text-anchor="middle" fill="currentColor">−3</text><text x="120" y="20" text-anchor="middle" fill="currentColor">−2</text><text x="160" y="20" text-anchor="middle" fill="currentColor">−1</text><text x="200" y="20" text-anchor="middle" fill="currentColor">0</text><text x="240" y="20" text-anchor="middle" fill="currentColor">1</text><text x="280" y="20" text-anchor="middle" fill="currentColor">2</text><text x="320" y="20" text-anchor="middle" fill="currentColor">3</text><text x="360" y="20" text-anchor="middle" fill="currentColor">4</text><text x="400" y="20" text-anchor="middle" fill="currentColor">5</text><text x="440" y="20" text-anchor="middle" fill="currentColor">6</text></g></g><line x1="20" y1="160" x2="114" y2="160" stroke="`#2f6fdb`" stroke-width="6" stroke-opacity="0.9" />  
<polygon points="20,154 8,160 20,166" fill="`#2f6fdb`" fill-opacity="0.9" />  
<circle cx="120" cy="160" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="360" y1="160" x2="466" y2="160" stroke="`#2f6fdb`" stroke-width="6" stroke-opacity="0.9" />  
<polygon points="466,154 478,160 466,166" fill="`#2f6fdb`" fill-opacity="0.9" />  
<circle cx="360" cy="160" r="6" fill="currentColor" />  
</svg>

> [!question] Why can't "or" be squeezed into a chain?  
> A tempting write-up of "$x < 2$ or $x > 5$" is $2 > x > 5$. Test $x = 7$ and $x = 0$, which both satisfy the original "or." Does either survive in the chain?

> [!check]- Answer & Why  
> A chain always means "and," with the middle piece linking both ends. $2 > x > 5$ would force $2 > 5$, which is false no matter what $x$ is, so it describes **no** numbers. Yet $x = 7$ satisfies $x > 5$, and $x = 0$ satisfies $x < 2$. Both are real solutions of the "or." A chain works only when the pieces overlap, as in $-2 < x \le 3$. Two pieces pointing away from each other must stay as two separate statements, joined by "or" or by $\cup$.

### Faded Example

Solve $-7 \le 5 - 2x < 3$ and write the answer in interval notation. Try to fill each blank before opening the answer.

> [!question] Complete the steps
>
> 1. Subtract ___ from all three parts: ___ $\le -2x <$ ___.
> 2. Divide all three parts by $-2$. The symbols must ___, giving ___ $\ge x >$ ___.
> 3. Rewrite with the smaller number on the left.
> 4. Write the interval, and test $x = 6$ and $x = 1$ in the original.

> [!check]- Answer & Why
>
> 1. Subtract $5$ from all parts: $-12 \le -2x < -2$. The outermost operation on $x$ is "subtract from $5$," so remove the $5$ first.
> 2. Dividing by $-2$ (negative) reverses **both** symbols: $6 \ge x > 1$. Reversing only one would break the chain, because both original comparisons flip order.
> 3. Reading from the right end: $1 < x \le 6$. This says "$x$ is above $1$ and at most $6$."
> 4. Interval: $(1, 6]$. Test $x = 6$: $5 - 12 = -7$, and $-7 \le -7 < 3$ is true (so $6$ is included). Test $x = 1$: $5 - 2 = 3$, and $3 < 3$ is false (so $1$ is excluded). The parenthesis at $1$ and the bracket at $6$ match these tests.

### Boundary Conditions & Failure Modes

| Situation | What happens | Why |
| --- | --- | --- |
| The unknown cancels: $3x + 1 < 3x + 5$ | Reduces to $1 < 5$, which is always true. **Every** number works: $(-\infty, \infty)$. | No condition remains on $x$. Compare an identity in equations. |
| The unknown cancels: $3x + 1 > 3x + 5$ | Reduces to $1 > 5$, which is false. **No** number works (the solution set is empty). | Compare a contradiction in equations. |
| "And" with no overlap: $x < 1$ and $x > 4$ | No number is both below $1$ and above $4$. The solution set is empty. | "And" demands the overlap, and there is none. |
| Both ends equal: $2 \le x \le 2$ | Exactly one number, $x = 2$. | An inequality *can* have a single answer, but only in a special case like this. |
| Chain with the wrong direction: $5 < x < 2$ | Describes nothing, since $5 < 2$ is false. | Smaller number must be on the left of a chain. |
| Dividing by a letter: $ax < 6$ | **Stop.** You cannot tell whether to reverse the symbol, and if $a$ could be $0$ you would be dividing by zero. | The reversal rule needs a known sign, and division by zero is undefined. This unit divides only by known numbers. |
| Real-world limits | Algebra may allow answers that make no sense (such as a negative distance). | Always run a reasonableness check against the situation. |

Two notation traps remain. A bracket is never used next to $\infty$, because "no end" has no last number to include. And $(2, 5)$ in this unit always means "every number between $2$ and $5$, endpoints excluded," never a pair of separate numbers.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> (a) Solve $4 - 5x > 24$. Give the inequality, the number line description, and interval notation.
>
> (b) Solve $2x + 1 < -3$ **or** $5 - x \le 1$. Give the answer in interval notation and verify with one number from each piece and one number outside.

> [!check]- Answer & Why  
> **(a)** Subtract $4$: $-5x > 20$. Divide by $-5$ and reverse: $x < -4$. Open circle at $-4$, shaded left; $(-\infty, -4)$. Check: $x = -5$ gives $4 + 25 = 29 > 24$ (true); $x = -4$ gives $24 > 24$ (false, so the open circle is right).
>
> **(b)** First: $2x < -4$, so $x < -2$. Second: $-x \le -4$; multiply or divide by $-1$ and reverse, so $x \ge 4$. The pieces point away from each other, so the answer is $(-\infty, -2) \cup [4, \infty)$. Checks: $x = -3$ gives $-5 < -3$ (true). $x = 4$ gives $1 \le 1$ (true). $x = 0$ gives $1 < -3$ (false) and $5 \le 1$ (false), so $0$ is correctly outside. Writing this as a single chain would be wrong for the reason shown earlier.

> [!question] Transfer: a situation with a built-in limit  
> A taxi charges a flat $3 plus $2 for each kilometre. Your budget is at most $15. Let $x$ be the distance in kilometres. Write the inequality, solve it, and give the interval of distances that makes sense for the situation.

> [!check]- Answer & Why  
> The cost is $3 + 2x$, and "at most $15" gives $3 + 2x \le 15$. Subtract $3$: $2x \le 12$. Divide by $2$: $x \le 6$. Algebra alone gives $(-\infty, 6]$, but a distance cannot be negative, so the situation adds a second condition, $x \ge 0$. "And" means overlap: $0 \le x \le 6$, which is $[0, 6]$ kilometres. The endpoint $6$ is included because spending exactly $15 is allowed; the endpoint $0$ is included because a zero-distance ride is still the $\$3$ flat charge. This is the reasonableness check from earlier units applied to a solution set instead of a single number.

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A symbol among $<, \le, >, \ge$ | Solve like an equation, outside in, and expect a *region* of answers |
| Multiply or divide by a **negative** | Reverse every symbol in the statement |
| A chain $a < \text{expr} < b$ | Apply every move to all three parts |
| Two conditions joined by **or** | Solve each separately; never merge into a chain |
| Two conditions joined by **and** | Find the overlap |
| Endpoint included? | Filled circle and bracket if $\le$ or $\ge$; open circle and parenthesis if $<$ or $>$ |

**Invariants**

- Adding or subtracting the same number to every part never changes a symbol.
- Every answer can be written three ways (symbols, picture, interval), and each must agree with the others.
- Verification by testing a number inside the set, one at each endpoint, and one outside catches almost every slip.

**Common error traps**

- Forgetting to reverse the symbol after dividing by a negative.
- Writing an "or" answer as a chain, such as $2 > x > 5$.
- Using a bracket next to $\infty$.
- Believing an inequality has one answer, when it usually has infinitely many.
- Forgetting a real-world restriction that adds an "and" condition.

**Looking ahead.** The next unit, *Absolute Value as Distance in Inequalities and Absolute Value*, builds on interval pictures like these to describe numbers by how far they sit from a chosen point.
