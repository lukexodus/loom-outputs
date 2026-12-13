## Algebra II: inequalities, bounds, thresholds

### Advance Organizer

**Goal.** By the end you can:

1. Rearrange an inequality without breaking it.
2. Show that $3n^2+5n \le 8n^2$ for every $n \ge 1$.
3. Find the point after which $n^2 \ge 100n$ stays true, and write "eventually true" precisely.

**What you already have.**

- **Quantifiers (ch00.it01):** "for all" claims every case, "there exists" claims at least one, and one failing case makes a "for all" claim false.
- **Multi-step rewriting (ch00.it06):** change an expression one justified step at a time.

**When this applies.** Use it when you need to know that one quantity stays below another, such as the step counts of two programs, and the exact values matter less than which is bigger.

**Convention for this unit.** $n$ is a whole number $0, 1, 2, \dots$, and $n^2$ is short for $n \cdot n$.

> [!question] Entry Prediction  
> Decide before reading on.
>
> 1. We know $2 < 5$. Multiply both sides by $-3$. Does $<$ still hold?
> 2. The claim $100n \ge n^2$ is true for $n = 1, 2, 10$ and $50$. Must it be true for every larger $n$?

> [!check]- Answer & Why
>
> 1. No. The results are $-6$ and $-15$, and $-6 > -15$. The direction flips.
> 2. No. At $n = 101$ the left side is $10100$ and the right side is $10201$, so the claim is false. Checking some values tells you about those values only.

### Conceptual Why + Worked Example

#### Part 1: Inequality rules

We need these rules first, because every bound later is built from them.

An **inequality** compares two quantities. $a < b$ means "$a$ is less than $b$". $a \le b$ means "$a$ is less than or equal to $b$".

A useful way to test $a \le b$ is to look at the **gap** $b - a$. The statement is true exactly when the gap is zero or positive.

Start concretely with $2 < 5$. Multiplying by $-1$ reflects both numbers to the other side of zero.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 180" width="100%" role="img">  
<title>Multiplying by -1 mirrors the number line (svg_diagram)</title>  
<text x="300" y="16" text-anchor="middle" font-size="14" fill="currentColor">Multiplying by −1 mirrors the number line (svg_diagram)</text>  
<line x1="30" y1="110" x2="570" y2="110" stroke="currentColor" stroke-width="2" />  
<path d="M520 102 Q300 -5 80 102" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#flipArrow)" />  
<path d="M388 102 Q300 55 212 102" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#flipArrow)" />  
<line x1="300" y1="103" x2="300" y2="117" stroke="currentColor" stroke-width="2" />  
<circle cx="388" cy="110" r="6" fill="currentColor" />  
<circle cx="520" cy="110" r="6" fill="currentColor" />  
<circle cx="212" cy="110" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="80" cy="110" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<g font-size="14" fill="currentColor" text-anchor="middle">  
<text x="80" y="135">−5</text>  
<text x="212" y="135">−2</text>  
<text x="300" y="135">0</text>  
<text x="388" y="135">2</text>  
<text x="520" y="135">5</text>  
<text x="454" y="165">before: 2 is left of 5</text>  
<text x="146" y="165">after: −5 is left of −2</text>  
</g>  
</svg>

The number that was further right ends up further left. That is the **sign flip**.

Here are the general rules, starting from $a \le b$.

| Operation | Result | Why (look at the gap) |
| --- | --- | --- |
| Add or subtract any $c$ | $a+c \le b+c$ | The gap is unchanged |
| Multiply or divide by $c > 0$ | $ac \le bc$ (for division, $a/c \le b/c$) | A positive number times the gap is not negative |
| Multiply or divide by $c < 0$ | $ac \ge bc$ (for division, $a/c \ge b/c$) | A negative number times the gap is not positive |
| Multiply by $0$ | both sides become $0$ | The comparison is lost, and dividing by $0$ is not allowed |

Two more rules let you combine inequalities:

- **Chaining:** if $a \le b$ and $b \le c$, then $a \le c$. The two gaps add up to the total gap.
- **Adding:** if $a \le b$ and $c \le d$, then $a + c \le b + d$. Again, two non-negative gaps add.

> [!question] Checkpoint 1  
> Find all $x$ (any integer, including negatives) with $-4x + 3 \le 23$. Say why each step is allowed.

> [!check]- Answer & Why  
> Subtract $3$ from both sides: $-4x \le 20$. Subtracting keeps the direction.
>
> Divide by $-4$: $x \ge -5$. Dividing by a negative number flips the direction.
>
> Spot test: $x = 0$ gives $3 \le 23$ (true). $x = -6$ gives $27 \le 23$ (false). Both agree with $x \ge -5$.

#### Part 2: Bounding by something simpler

**Concrete start.** Two items cost 48 and 97. Without adding exactly, you know the total is at most $50 + 100 = 150$. You replaced each price with an easier number that is at least as big.

An **upper bound** is something guaranteed to be at least as large as your quantity. A **lower bound** is guaranteed to be at most as large. To build a simpler upper bound for a sum, replace each messy **term** (each piece being added) with something simpler that is **no smaller**.

**Worked example.** Show that $3n^2 + 5n \le 8n^2$ for every $n \ge 1$.

First look at some values:

| $n$ | $3n^2+5n$ | $8n^2$ |
| --- | --- | --- |
| 1 | 8 | 8 |
| 2 | 22 | 32 |
| 3 | 42 | 72 |

The table suggests the claim but covers only three values. The following steps cover all of them.

| Step | Statement | Why this step |
| --- | --- | --- |
| 1 | $n \ge 1$ | This is the fact we are given |
| 2 | $n^2 \ge n$ | Multiply by $n$, which is positive, so the direction stays |
| 3 | $5n \le 5n^2$ | Multiply $n \le n^2$ by $5$, to match the term we want to replace |
| 4 | $3n^2 + 5n \le 3n^2 + 5n^2$ | Add $3n^2$ to both sides |
| 5 | $3n^2 + 5n \le 8n^2$ | Combine like terms |

The only thing we used about $n$ was $n \ge 1$. So the argument works for **every** such $n$.

The strategy was to turn the smaller kind of term ($n$) into the bigger kind ($n^2$), so that the terms could be combined.

#### Part 3: Thresholds and "eventually"

Some claims are false at first and true later. Compare $n^2$ with $100n$:

| $n$ | $n^2$ | $100n$ | Is $n^2 \ge 100n$? |
| --- | --- | --- | --- |
| 0 | 0 | 0 | yes |
| 1 | 1 | 100 | no |
| 99 | 9801 | 9900 | no |
| 100 | 10000 | 10000 | yes |
| 101 | 10201 | 10100 | yes |

A **threshold**, written $n_0$ (read "n-zero"), is a starting point from which a claim holds every time.

**Worked example.** Find the smallest threshold for $n^2 \ge 100n$.

| Step | Statement | Why this step |
| --- | --- | --- |
| 1 | $n^2 - 100n \ge 0$ | Subtract $100n$, so we compare with zero |
| 2 | $n(n - 100) \ge 0$ | Factor out $n$ |
| 3 | $n - 100 \ge 0$ | For $n \ge 1$, dividing by positive $n$ keeps the direction |
| 4 | $n \ge 100$ | Add $100$ |

Each step can also be run backwards. So for $n \ge 1$, the claim is true **exactly** when $n \ge 100$. The smallest threshold is $n_0 = 100$.

Notice that $n = 0$ also makes the claim true, yet $0$ is not a threshold, because the claim fails at $1$. A threshold requires truth **from there on**.

#### Writing "eventually true" with quantifiers

Let $P(n)$ stand for any claim about $n$ that is either true or false. "$P$ is **eventually true**" means:

$$
\exists n_0 \;\; \forall n \ge n_0 : \; P(n)
$$

In words: there exists a starting point such that, for all $n$ from there on, the claim holds.

- You need only **one** working $n_0$. For $n^2 \ge 100n$, the value $1000$ also works, although it is not the smallest.
- The order matters (ch00.it01). The statement "$\forall n_0 \; \exists n \ge n_0 : P(n)$" says only that the claim keeps coming back. "$n \bmod 2 = 0$" keeps coming back, but it is not eventually true, since odd numbers never stop appearing.
- The negation, "not eventually true", is $\forall n_0 \; \exists n \ge n_0 : \text{not } P(n)$. However late you start, a failure still lies at or beyond that point.

The procedure as a whole:

```mermaid
flowchart TD
    A["Goal: left side ≤ right side from some point on"] --> B["Rewrite or bound one step at a time"]
    B --> C{"Multiplying or dividing?"}
    C -->|"by a positive"| D["Keep direction"]
    C -->|"by a negative"| E["Flip direction"]
    C -->|"sign unknown"| F["Restrict n until the sign is known"]
    F --> C
    D --> G["Reach a condition that holds for all n ≥ n0"]
    E --> G
    B -->|"no multiplying needed"| G
    G --> H["Check that the steps lead from n ≥ n0 to the goal"]
```

### Faded Example

Fill in the blanks yourself before opening each answer.

> [!question] Faded 1: bounding  
> Show that $2n^2 + 7n + 4 \le 13n^2$ for every $n \ge 1$.
>
> 1. From $n \ge 1$ we get $n \le n^2$, so $7n \le$ ______.
> 2. Also $1 \le n$ and $n \le n^2$, so by ______ we get $1 \le n^2$. Therefore $4 \le$ ______.
> 3. Add the pieces: $2n^2 + 7n + 4 \le$ ______ $=$ ______.

> [!check]- Answer & Why
>
> 1. $7n^2$. Multiplying by the positive number $7$ keeps the direction.
> 2. **Chaining**, then $4 \le 4n^2$. A constant can also be raised to an $n^2$ term.
> 3. $2n^2 + 7n^2 + 4n^2 = 13n^2$. Every replacement made the left side the same or bigger, which is the right direction for an upper bound.

> [!question] Faded 2: threshold  
> Find the smallest $n_0$ such that $3n^2 + 5n \le 4n^2$ for all $n \ge n_0$.
>
> 1. Subtract $3n^2$: ______.
> 2. For $n \ge 1$, divide by $n$: ______. The direction is ______ because ______.
> 3. So $n_0 =$ ______.

> [!check]- Answer & Why
>
> 1. $5n \le n^2$.
> 2. $5 \le n$. The direction is unchanged because $n$ is positive.
> 3. $n_0 = 5$. At $n = 5$ both sides equal $100$. At $n = 4$ we get $68 \le 64$, which is false, so no smaller threshold works.
>
> A tighter right side ($4n^2$ instead of $8n^2$) needed a later starting point.

### Boundary Conditions & Failure Modes

**1. Multiplying by something whose sign can change.** Start with $3 \le 5$ and multiply by $n - 10$. At $n = 4$ this would claim $-18 \le -30$, which is false. The expression $n-10$ is negative below $10$, zero at $10$ and positive above it. Establish the sign first.

**2. Bounding in the wrong direction.** To prove "left $\le$ right", you may make the left side bigger and then show the bigger thing still fits. Making it smaller proves nothing. For example, $5 + 10 \le 8$ is false, even though dropping the $10$ leaves the true statement $5 \le 8$.

**3. A bound that is too generous.** In Faded 2, replacing $5n$ with $5n^2$ gives $8n^2$, which does not fit under $4n^2$. That attempt fails, but the claim is still true from $5$ on. A failed bound does not show a claim is false. Try a sharper bound or a later threshold.

**4. Subtracting inequalities.** You may add them, but not subtract them. We have $5 \le 6$ and $1 \le 4$, yet $5 - 1 \le 6 - 4$ says $4 \le 2$, which is false.

**5. Trusting small values.** $100n \ge n^2$ holds for every $n$ from $0$ to $100$ and then fails from $101$ on. A table can expose a failure or suggest a pattern, but it cannot cover all $n$.

### Exit Check (Unassisted Problem & Transfer)

Try these without looking back. Move on when you can solve them **and** explain each step.

> [!question] Unassisted problem  
> (a) Show that $4n^2 + 9n + 2 \le 15n^2$ for every $n \ge 1$.  
> (b) Find the smallest $n_0$ such that $5n^2 + 12n \le 6n^2$ for all $n \ge n_0$.

> [!check]- Answer & Why  
> (a) Since $n \ge 1$, we have $n \le n^2$ and $1 \le n^2$. So $9n \le 9n^2$ and $2 \le 2n^2$. Adding gives $4n^2 + 9n + 2 \le 15n^2$.
>
> (b) Subtract $5n^2$ to get $12n \le n^2$. For $n \ge 1$, divide by $n$ to get $12 \le n$. So $n_0 = 12$. At $n = 11$ the claim reads $737 \le 726$, which is false.

> [!question] Transfer: a new situation  
> Program A takes $50n + 200$ steps and Program B takes $n^2$ steps.  
> (a) Write "A eventually takes no more steps than B" with quantifiers.  
> (b) Prove it by giving a threshold that works. It need not be the smallest.  
> (c) Is the reverse, $n^2 \le 50n + 200$, eventually true? Justify your answer.

> [!check]- Answer & Why  
> (a) $\exists n_0 \; \forall n \ge n_0 : 50n + 200 \le n^2$.
>
> (b) For $n \ge 1$, $200 \le 200n$, so $50n + 200 \le 250n$. If also $n \ge 250$, multiplying by $n$ gives $250n \le n^2$. Chaining gives $50n+200 \le n^2$, so $n_0 = 250$ works.
>
> The smallest threshold is actually $54$. Rewrite the claim as $n(n-50) \ge 200$. At $53$ the left side is $159$, and at $54$ it is $216$. Beyond that both factors keep growing. A simple bound gave a later threshold, which is still a valid proof.
>
> (c) No. Take any $n_0$ and choose $n = n_0 + 250$. Then $n \ge n_0$ and $n \ge 250$. By (b), $50n + 200 \le n^2$. Equality would need $n(n-50) = 200$, but here the left side is at least $250 \cdot 200$. So $n^2 > 50n + 200$. This is the negation: failures exist beyond every starting point.

### Retention Anchors

**Decision triggers**

- "Show $\le$ for all $n \ge 1$" with mixed terms: raise the smaller terms to the biggest kind, then combine.
- "Find where it starts being true": move everything to one side, factor, and check signs.
- "Eventually": name one $n_0$, then argue for every $n \ge n_0$.

**Invariants (always true)**

- Adding the same number to both sides keeps the direction.
- Multiplying or dividing by a positive number keeps it, and by a negative number flips it.
- In an upper-bound chain, every replacement is the same size or bigger.

**Error traps**

- Dividing by a letter before knowing its sign, or when it could be $0$.
- Treating the first true value as the threshold.
- Treating a few checked values as a proof.
- Reading a failed bound as a false claim.
