## Big-O from the definition

### Advance Organizer

**Goal.** By the end you can prove that $3n^2+5n+7 = O(n^2)$, and prove that $n^2$ is **not** $O(n)$.

**What you already have:**

- **Growth ladders and the doubling test:** doubling $n$ roughly quadruples an $n^2$-type cost for large $n$.
- **Quantifiers:** "there exists" and "for all" must be read in order, and negating a statement swaps them.
- **Inequalities and thresholds:** a claim may be false for small $n$ and true from some point $n_0$ onward.

**When this procedure applies.** Use it when someone claims that one function grows *no faster than* another, ignoring fixed multipliers and small inputs. The doubling test gave you evidence about growth. This procedure gives you a proof.

Throughout, $n$ is a whole number $0, 1, 2, \dots$, and the functions are never negative (running costs cannot be).

> [!question] Entry Prediction  
> Let $f(n) = 3n^2+5n+7$. Someone claims that $f(n)$ stays at or below $4n^2$.
>
> At $n=1$, $f(1)=15$ but $4n^2=4$. At $n=6$, $f(6)=145$ but $4n^2=144$.
>
> Is the claim hopeless? Predict what happens at $n=7$ and beyond.

> [!check]- Answer & Why  
> It is not hopeless. At $n=7$, $f(7)=189$ and $4\cdot 49=196$, so the inequality now holds, and it keeps holding.
>
> The reason is that the gap $4n^2 - f(n) = n^2-5n-7$ is negative for small $n$, but $n^2$ eventually outgrows $5n+7$. Early failures do not matter if the claim is only required **from some threshold on**.

---

### Conceptual Why + Worked Example

#### Concrete: numbers first

Compare $f(n)=3n^2+5n+7$ with $n^2$ by dividing one by the other.

| $n$ | $f(n)$ | $n^2$ | $f(n)/n^2$ |
| --- | --- | --- | --- |
| 1 | 15 | 1 | 15 |
| 4 | 75 | 16 | about 4.69 |
| 10 | 357 | 100 | 3.57 |
| 100 | 30507 | 10000 | about 3.05 |

The ratio never climbs without limit. It falls toward 3. So some fixed multiple of $n^2$ can sit on top of $f(n)$ for good.

#### Representational: a ceiling that takes over

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 300" width="100%" role="img" aria-label="Threshold plot (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Threshold plot (svg_diagram)</title>  
<path d="M50 20V260H430" fill="none" stroke="currentColor" />  
<g fill="currentColor">  
<text x="50" y="276" text-anchor="middle">1</text><text x="102" y="276" text-anchor="middle">2</text><text x="154" y="276" text-anchor="middle">3</text><text x="206" y="276" text-anchor="middle">4</text><text x="258" y="276" text-anchor="middle">5</text><text x="310" y="276" text-anchor="middle">6</text><text x="362" y="276" text-anchor="middle">7</text><text x="414" y="276" text-anchor="middle">8</text>  
<text x="44" y="194" text-anchor="end">100</text><text x="44" y="124" text-anchor="end">200</text><text x="44" y="54" text-anchor="end">300</text>  
<text x="240" y="294" text-anchor="middle">n</text>  
</g>  
<polyline points="50,249.5 102,239.7 154,225.7 206,207.5 258,185.1 310,158.5 362,127.7 414,92.7" fill="none" stroke="`#2f7ed8`" stroke-width="2.5" />  
<polyline points="50,256.5 102,246 154,228.5 206,204 258,172.5 310,134 362,88.5 414,36" fill="none" stroke="`#d9534f`" stroke-width="2.5" stroke-dasharray="7 4" />  
<line x1="206" y1="40" x2="206" y2="260" stroke="currentColor" stroke-dasharray="3 3" />  
<text x="212" y="52" fill="currentColor">n0 = 4</text>  
<text x="62" y="40" fill="`#2f7ed8`">solid: f(n) = 3n² + 5n + 7</text>  
<text x="62" y="58" fill="`#d9534f`">dashed: ceiling 5n²</text>  
</svg>

To the left of $n_0=4$, the solid curve is on top. From $n_0$ onward, the dashed ceiling stays above it. The picture only *shows* this up to $n=8$; the proof must cover every $n \ge n_0$.

#### Abstract: the definition

$$
f(n)=O(g(n)) \iff \exists\, c>0\;\; \exists\, n_0 \;\; \forall\, n\ge n_0:\;\; f(n)\le c\cdot g(n)
$$

Read it aloud: "there is a multiplier $c$ and a threshold $n_0$ such that, for all $n$ from $n_0$ on, $f(n)$ is at most $c$ times $g(n)$." The notation $O(g(n))$ is said "Big-O of $g$".

The two numbers $c$ and $n_0$ are called **witnesses**: specific values you display to prove a "there exists" claim.

| Part | What it forgives | Why that is wanted |
| --- | --- | --- |
| $c$ | fixed multipliers | a machine 3 times slower should not change the growth class |
| $n_0$ | small inputs | we care about behaviour as $n$ grows large |

#### Two traps in reading it

**Trap 1: "$c$ can depend on $n$."** It cannot. $c$ and $n_0$ are chosen *before* $n$, because their "exists" comes before the "for all". If $c$ could change with $n$, you could pick $c=n$ and "prove" $n^2 \le c\cdot n$. Almost every claim would become true, so the definition would say nothing.

**Trap 2: "the $=$ is ordinary equality."** It is not. $O(n^2)$ is a **set** of functions, and $f(n)=O(n^2)$ means "$f$ is a member of that set", often written $f \in O(n^2)$. Both $3n^2+5n+7 = O(n^2)$ and $n = O(n^2)$ are true, yet $3n^2+5n+7$ does not equal $n$. You also cannot swap the two sides. Big-O states a ceiling, and it need not be the closest possible one.

#### Who chooses what, and when

```mermaid
flowchart TD
    subgraph P["To PROVE f = O(g)"]
        A["You choose c and n0"] --> B["Challenger chooses any n ≥ n0"]
        B --> C["You show f(n) ≤ c·g(n)"]
    end
    subgraph D["To DISPROVE f = O(g)"]
        E["Challenger chooses any c > 0 and n0"] --> F["You choose one n ≥ n0, using c and n0"]
        F --> G["You show f(n) > c·g(n)"]
    end
```

#### Worked Example 1: prove $3n^2+5n+7 = O(n^2)$

**Strategy:** raise every smaller term until it looks like $n^2$, then add.

| Step | Statement | Why |
| --- | --- | --- |
| 1 | Restrict to $n \ge 1$. | Then $1 \le n \le n^2$. |
| 2 | $5n \le 5n^2$ | Multiply $n \le n^2$ by 5, which is positive. |
| 3 | $7 \le 7n^2$ | Multiply $1 \le n^2$ by 7. |
| 4 | $3n^2+5n+7 \le 3n^2+5n^2+7n^2 = 15n^2$ | Replacing terms with larger ones keeps $\le$ true. |

**Conclusion:** take $c=15$, $n_0=1$. For all $n\ge 1$, $f(n)\le 15n^2$. ∎

**Witnesses are not unique.** The pair $c=4$, $n_0=7$ also works. For $n \ge 7$:

$$
n^2 = n\cdot n \ge 7n = 5n+2n \ge 5n+14 \ge 5n+7
$$

Adding $3n^2$ to both ends gives $4n^2 \ge 3n^2+5n+7$. A smaller $c$ needed a later threshold. Any one valid pair completes the proof.

#### Worked Example 2: prove $n^2$ is not $O(n)$

**Step 1: negate the definition.** Each "exists" becomes "for all", each "for all" becomes "exists", and $\le$ becomes $>$:

$$
\forall\, c>0\;\; \forall\, n_0\;\; \exists\, n\ge n_0:\;\; n^2 > c\cdot n
$$

**Step 2: accept arbitrary $c$ and $n_0$.** You do not get to choose them, so the argument must work for any values.

**Step 3: work out what $n$ needs.** For $n>0$, divide $n^2 > cn$ by $n$. The sign does not flip, and you get $n > c$.

**Step 4: choose $n$.** Let $n = \max(n_0,\ \lfloor c\rfloor + 1)$, where $\lfloor c\rfloor$ means $c$ rounded down.

**Step 5: verify.** $n \ge n_0$, and $n > c$, so $n>0$. Multiplying $n>c$ by $n$ gives $n^2 > cn$. ∎

Here $n$ **does** depend on $c$ and $n_0$. That is allowed, because $n$ is now chosen after them.

---

### Faded Example

Fill in each blank before opening the key.

> [!question] Part A: prove $2n^2+9n+4 = O(n^2)$
>
> 1. For $n\ge 1$: $9n \le$ ____ because ____.
> 2. For $n \ge 1$: $4 \le$ ____.
> 3. Adding: $2n^2+9n+4 \le$ ____.
> 4. Witnesses: $c=$ ____, $n_0=$ ____.

> [!check]- Answer & Why
>
> 1. $9n \le 9n^2$, because $n \le n^2$ when $n \ge 1$.
> 2. $4 \le 4n^2$, because $1 \le n^2$.
> 3. $2n^2+9n+4 \le 15n^2$.
> 4. $c=15$, $n_0=1$.
>
> Every replacement made the right side larger or left it equal, so the chain of $\le$ stays valid.

> [!question] Part B: prove $n^3$ is not $O(n^2)$
>
> 1. Negation: for all $c>0$ and $n_0$, there exists $n \ge n_0$ with ____.
> 2. For $n>0$, dividing by $n^2$ shows we need $n>$ ____.
> 3. Choose $n =$ ____.
> 4. Explain why this $n$ finishes the proof.

> [!check]- Answer & Why
>
> 1. $n^3 > c\,n^2$.
> 2. $n > c$.
> 3. $n=\max(n_0, \lfloor c\rfloor+1)$.
> 4. This $n$ is at least $n_0$ and greater than $c$. Multiplying $n>c$ by the positive number $n^2$ gives $n^3 > cn^2$.
>
> Since $c$ and $n_0$ were arbitrary, every possible pair of witnesses is defeated.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| $n_0=0$ with a constant term | $7 \le 7n^2$ is false at $n=0$. | Take $n_0 \ge 1$. |
| $g(n)$ is zero somewhere | $\log_2 1 = 0$, so $3\log_2 n+5 \le c\log_2 n$ fails at $n=1$ for every $c$. | Start at $n_0=2$, where $\log_2 n\ge 1$. Then $c=8$ works. |
| A term is subtracted | Writing $3n^2-5n \le 3n^2-5n^2$ is false: it shrank the right side. | Drop the negative term: $3n^2-5n+7 \le 3n^2+7 \le 10n^2$ for $n\ge1$. |
| One choice of $c$ fails | $c=3$ never works for $3n^2+5n+7$, yet the claim is true. | Try a larger $c$. One failed $c$ disproves nothing. |
| You cannot find witnesses | Being stuck is not a disproof. | Prove the negation: defeat **every** $c$ and $n_0$. |
| You checked many values of $n$ | A finite list does not establish "for all $n \ge n_0$". | Give an inequality argument. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> (a) Prove that $(n+4)^2 = O(n^2)$.
>
> (b) Prove that $\dfrac{n^2}{100}$ is not $O(n)$.

> [!check]- Answer & Why  
> **(a)** For $n\ge 4$, we have $n+4 \le 2n$. Both sides are positive, so squaring keeps the order: $(n+4)^2 \le 4n^2$. Witnesses: $c=4$, $n_0=4$.
>
> Expanding also works: $n^2+8n+16 \le 25n^2$ for $n\ge 1$.
>
> **(b)** Take any $c>0$ and $n_0$. We need $\frac{n^2}{100} > cn$, which for $n>0$ means $n>100c$. Choose $n=\max(n_0, \lfloor 100c\rfloor+1)$. Then $n\ge n_0$ and $n>100c$, so $\frac{n^2}{100}>cn$.
>
> The small factor $\frac{1}{100}$ only delays the point where the inequality breaks. It cannot prevent it.

> [!question] Transfer: a function that switches behaviour  
> Let $T(n)=n^2$ when $n$ is even, and $T(n)=n$ when $n$ is odd.
>
> Is $T(n)=O(n^2)$? Is $T(n)=O(n)$? Prove both answers.

> [!check]- Answer & Why  
> **$T(n)=O(n^2)$ is true.** For $n\ge1$, even inputs give exactly $n^2$, and odd inputs give $n\le n^2$. So $c=1$, $n_0=1$.
>
> **$T(n)=O(n)$ is false.** Take any $c>0$ and $n_0$, and choose $n = 2\cdot\max(n_0, \lfloor c\rfloor+1)$. This $n$ is even, at least $n_0$, and greater than $c$. So $T(n)=n^2>cn$.
>
> Infinitely many odd inputs satisfy $T(n)\le n$, but that is not enough. The definition demands the inequality for **all** $n\ge n_0$, so you may aim your counterexample at the even ones.

---

### Retention Anchors

**Decision triggers**

- "Prove $f=O(g)$": display $c$ and $n_0$, then show the inequality for every $n \ge n_0$.
- "Prove $f$ is not $O(g)$": take arbitrary $c$ and $n_0$, then construct one bad $n\ge n_0$.
- Polynomial with positive terms: take $n\ge1$, raise each term to the highest power, and add the coefficients.

**What always holds**

- The order is $c$, $n_0$, then $n$.
- In a proof, $c$ and $n_0$ are fixed and never mention $n$.
- In a disproof, your $n$ may depend on $c$ and $n_0$.

**Common error traps**

- Reading $=$ as equality instead of membership in a set.
- Treating one failed $c$ as a disproof.
- Making the right side smaller while building a chain of $\le$.
- Forgetting to check that your chosen $n$ is at least $n_0$.
