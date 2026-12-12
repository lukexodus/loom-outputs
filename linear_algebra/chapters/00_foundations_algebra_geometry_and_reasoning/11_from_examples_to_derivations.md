## From Examples to Derivations

### Advance Organizer

**Where this fits.** Chapter 0 has covered the tools: arithmetic, equations, graphs, powers, and the distributive property. Every chapter after this one asks you to *derive* results rather than memorize them. This unit teaches the rules of that game: how to show a statement is always true, and how to show it is false.

**What problem it solves.** You will often meet a rule that "seems to work." Linear algebra has many rules that look plausible and are wrong. For example, some ways of multiplying behave differently depending on the order you multiply in. You need two dependable moves:

| Your goal | The tool | Size of the job |
| --- | --- | --- |
| Show a claim is true for **every** case | A **general argument with symbols**: a chain of lines, each one justified | One argument covers infinitely many cases |
| Show a claim is **false** | A **counterexample**: one specific case where the claim fails | One case is enough |

**Two vocabulary words before we start** (pre-training):

- **Claim**: a statement that is either true or false, such as "$(a+b)^2 = a^2 + b^2$ for all numbers $a, b$."
- **Integer**: a whole number that may be positive, negative, or zero ($\dots,-2,-1,0,1,2,\dots$). In this unit, "number" means any number you already know how to compute with, including fractions, unless the text says "integer."

> [!question] Entry Prediction  
> Consider the claim: *"For every positive integer $n$, the number $n^2 - n + 41$ is prime."* (A **prime** is an integer greater than 1 whose only positive divisors are 1 and itself, such as 2, 3, 5, 7, 41.)
>
> Someone checks $n = 1, 2, 3, \dots, 40$. Every single result is prime. Before reading on, commit to one answer: (A) the claim is now proven, (B) the claim is very likely true but not proven, or (C) we cannot tell yet.

> [!check]- Answer & Why  
> **(C), and the claim is in fact false.** Try $n = 41$:
>
> $$
> 41^2 - 41 + 41 = 41^2 = 41 \times 41 = 1681.
> $$
>
> Since $1681 = 41 \times 41$, it has a divisor other than 1 and itself, so it is not prime. Forty successes did not prove the claim, and one failure disproved it. The claim speaks about *infinitely many* values of $n$, and forty checks leave infinitely many unchecked. If you chose (B), notice that a long run of successes *feels* like evidence, but it can never close the gap. This lopsidedness is the core of the unit: confirming a claim takes an argument that covers every case, while refuting it takes only one case.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete. Testing a tempting rule

A student "simplifies" $(a+b)^2$ to $a^2 + b^2$. We can test this with actual numbers:

| $a$ | $b$ | $(a+b)^2$ | $a^2 + b^2$ | Equal? |
| --- | --- | --- | --- | --- |
| 0 | 5 | $25$ | $0 + 25 = 25$ | ✓ |
| 3 | 0 | $9$ | $9 + 0 = 9$ | ✓ |
| 1 | 1 | $4$ | $1 + 1 = 2$ | ✗ |
| 2 | 3 | $25$ | $4 + 9 = 13$ | ✗ |

The first two rows "work" only because one of the numbers is zero. The third row is a **counterexample**: specific values that satisfy the claim's setup but make its conclusion false. That single row settles it. The rule $(a+b)^2 = a^2 + b^2$ is false as a general rule.

#### Stage 2: Representational. Why the rule fails, seen as area

The area model below shows a square of side $a + b$ (the area of a rectangle is width times height). It splits into four rectangles, not two.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 240" role="img" aria-labelledby="t1"><title id="t1">(svg_diagram) Area model: a square of side a+b splits into a², ab, ab, b²</title><rect x="40" y="20" width="120" height="120" fill="none" stroke="currentColor" stroke-width="2" /><rect x="160" y="20" width="80" height="120" fill="none" stroke="currentColor" stroke-width="2" /><rect x="40" y="140" width="120" height="80" fill="none" stroke="currentColor" stroke-width="2" /><rect x="160" y="140" width="80" height="80" fill="none" stroke="currentColor" stroke-width="2" /><text x="100" y="85" text-anchor="middle" font-size="18" fill="currentColor">a²</text><text x="200" y="85" text-anchor="middle" font-size="18" fill="currentColor">ab</text><text x="100" y="185" text-anchor="middle" font-size="18" fill="currentColor">ab</text><text x="200" y="185" text-anchor="middle" font-size="18" fill="currentColor">b²</text><text x="100" y="14" text-anchor="middle" font-size="14" fill="currentColor">a</text><text x="200" y="14" text-anchor="middle" font-size="14" fill="currentColor">b</text><text x="28" y="85" text-anchor="middle" font-size="14" fill="currentColor">a</text><text x="28" y="185" text-anchor="middle" font-size="14" fill="currentColor">b</text></svg>

The wrong rule keeps only the two corner squares ($a^2$ and $b^2$) and forgets the two $ab$ rectangles. When $a = 0$ or $b = 0$, those rectangles have zero area, which is exactly why the first two rows of the table "worked."

#### Stage 3: Abstract. A general argument with symbols

The picture suggests the correct rule. Now we **derive** it for *all* numbers at once, writing a reason beside every line:

| Line | Statement | Justification |
| --- | --- | --- |
| 1 | $(a+b)^2 = (a+b)(a+b)$ | **Definition** of squaring: $x^2$ means $x \cdot x$ |
| 2 | $= a(a+b) + b(a+b)$ | Distributive property (distribute the second factor over $a + b$) |
| 3 | $= a^2 + ab + ba + b^2$ | Distributive property again, and $a \cdot a = a^2$ by definition |
| 4 | $= a^2 + 2ab + b^2$ | $ba = ab$ (the order of multiplying does not matter), then combine like terms |

Because $a$ and $b$ are **placeholders** for any numbers, this single argument covers every case. No table could do that.

---

### Intuition to Formalism, continued: Definitions vs. Consequences

Look at the justifications in the table above. They come in two kinds:

- A **definition** is an agreement about what a word or symbol *means*. It is not proven. It is chosen. Example: "$x^2$ means $x \cdot x$."
- A **consequence** is a statement that *follows* from definitions and already-accepted rules by a justified chain of lines. It must be proven. Example: "$(a+b)^2 = a^2 + 2ab + b^2$."

**Definition used next.** An integer $n$ is **even** if it can be written as $n = 2k$ for some integer $k$. It is **odd** if it can be written as $n = 2k + 1$ for some integer $k$.

#### Worked Example 1: Prove "the sum of two even integers is even"

*Causal plan:* The goal is "even," and the definition of even is "equals $2 \times$ (an integer)." So the argument must end in the form $2 \times (\text{integer})$.

| Line | Statement | Justification |
| --- | --- | --- |
| 1 | Let $m$ and $n$ be any even integers. | Setup. "Any" means we do not pick numbers, so the argument covers them all. |
| 2 | $m = 2j$ and $n = 2k$ for some integers $j, k$ | Definition of even. Two different letters are needed, because $m$ and $n$ need not be equal. |
| 3 | $m + n = 2j + 2k$ | Substitute line 2 into $m + n$ |
| 4 | $= 2(j + k)$ | Distributive property, used in reverse (factoring out 2) |
| 5 | $j + k$ is an integer | Adding two integers gives an integer |
| 6 | So $m + n$ is even. | Lines 4–5 match the definition of even exactly |

**A common slip:** writing $m = 2k$ and $n = 2k$ with the *same* $k$. That quietly assumes $m = n$, so the argument would cover only pairs like $6 + 6$, not $6 + 10$.

#### Worked Example 2: Disprove "the sum of two odd integers is odd"

*Causal plan:* To disprove an "every case" claim, find one case that meets the setup (both numbers odd) and breaks the conclusion.

- Choose $1$ and $3$. Both are odd, since $1 = 2(0) + 1$ and $3 = 2(1) + 1$.
- Their sum is $1 + 3 = 4 = 2(2)$, which is even, not odd.
- Therefore the claim is false. One case is a complete disproof.

---

### First-Principles Mechanism & Misconceptions

#### Why the lopsidedness exists

A claim like "for every integer $n$, …" is really infinitely many claims bundled together: one for $n = 1$, one for $n = 2$, and so on. Checking examples confirms some members of the bundle and leaves infinitely many unchecked. A symbolic argument works on a *placeholder*, which stands for all members at once. A single false member makes the bundle false, because "every" allows no exceptions.

```mermaid
flowchart TD
    C["Claim: for EVERY case in a set, P holds"] --> Q{"Is the set finite and small?"}
    Q -- "Yes" --> E["Check every case: a complete proof by exhaustion"]
    Q -- "No (infinitely many)" --> D{"Which do you want to show?"}
    D -- "True" --> G["General argument on placeholders, every line justified"]
    D -- "False" --> X["ONE counterexample: meets the setup, breaks the conclusion"]
    G -. "examples can suggest the argument, never replace it" .-> X
```

**Boundary condition.** If a claim covers only a few cases, for example "for $n = 1, 2, 3$, $n^2 < 10$," then checking all three cases *is* a full proof ($1, 4, 9$). Checking examples fails only when cases remain unchecked.

#### Misconception 1: "A few working examples prove a rule." [Inference: common novice pattern]

> [!question] Predict  
> A student checks $2n + 1$ for $n = 1, 2, 3$, gets $3, 5, 7$ (all prime), and concludes "$2n + 1$ is always prime." Is the conclusion justified? If not, how would you settle it?

> [!check]- Answer & Why  
> **Refute:** Try $n = 4$: $2(4) + 1 = 9 = 3 \times 3$, which is not prime. Three successes said nothing about $n = 4$.
>
> **Repair:** Treat examples as *ways to generate guesses*, not as proof. To keep a guess, write a general argument. To kill it, hunt for a counterexample. Good places to hunt are $0$, $1$, negative numbers, fractions, and values that line up with a constant in the formula, the way $n = 41$ did in the entry prediction.

#### If-then statements and their converses

An **if-then statement** "if $A$, then $B$" has a **hypothesis** $A$ (the "if" part, the setup) and a **conclusion** $B$ (the "then" part). It promises that whenever $A$ holds, $B$ holds too. Its **converse** swaps the two parts: "if $B$, then $A$." The converse is a *different claim* and needs its own argument.

| Statement | Converse | Is the converse true? |
| --- | --- | --- |
| If $x = 3$, then $x^2 = 9$. | If $x^2 = 9$, then $x = 3$. | **False.** Counterexample: $x = -3$. |
| If a shape is a square, then it is a rectangle. | If a shape is a rectangle, then it is a square. | **False.** Counterexample: a $2 \times 5$ rectangle. |
| If a triangle has a right angle with legs $a, b$ and hypotenuse $c$, then $a^2 + b^2 = c^2$. | If a triangle's sides satisfy $a^2 + b^2 = c^2$, then it has a right angle opposite $c$. | **True.** But this is a separate theorem with its own proof. Its truth does not follow from the original. |

The nested sets below show why a converse can fail: every square is a rectangle, but not every rectangle is a square.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 170" role="img" aria-labelledby="t2"><title id="t2">(svg_diagram) Squares sit inside rectangles; the arrow runs only one way</title><ellipse cx="150" cy="85" rx="135" ry="72" fill="none" stroke="currentColor" stroke-width="2" /><ellipse cx="110" cy="95" rx="55" ry="35" fill="none" stroke="currentColor" stroke-width="2" /><text x="110" y="100" text-anchor="middle" font-size="14" fill="currentColor">squares</text><text x="210" y="45" text-anchor="middle" font-size="14" fill="currentColor">rectangles</text><text x="225" y="110" text-anchor="middle" font-size="12" fill="currentColor">2×5 lives here:</text><text x="225" y="126" text-anchor="middle" font-size="12" fill="currentColor">rectangle, not square</text></svg>

#### Misconception 2: "If 'A implies B' is true, then 'B implies A' is true." [Inference: common novice pattern]

> [!question] Predict  
> True statement: "If $n$ is divisible by 6, then $n$ is divisible by 3." (Here "divisible by 3" means $n = 3k$ for some integer $k$.) Does it follow that every number divisible by 3 is divisible by 6?

> [!check]- Answer & Why  
> **Refute:** $n = 9 = 3 \times 3$ is divisible by 3. But $9 \div 6 = 1.5$ is not an integer, so 9 is not divisible by 6. The converse is false.
>
> **Repair:** Before using any "if-then," say out loud which side is the hypothesis. The original statement only guarantees the trip *from* "divisible by 6" *to* "divisible by 3." The "divisible by 3" group is larger, like the rectangles in the diagram above.

---

### Contrasting Cases

| Case | What was done | Valid? | Why |
| --- | --- | --- | --- |
| **A.** General argument | Let $m = 2j$ and $n = 2k$; then $mn = 4jk = 2(2jk)$, so the product of two evens is even. | ✓ Proof | Placeholders cover every even pair, and every line has a reason. |
| **B.** Counterexample | To refute "$x^2 > x$ for every number $x$," use $x = \tfrac12$: $\tfrac14 > \tfrac12$ is false. | ✓ Disproof | $\tfrac12$ is a number (it meets the setup), and the conclusion fails. |
| **C.** Non-example: proof by examples | "$n^2 + n$ is even: $2, 6, 12, 20$… all even, so it's always even." | ✗ Not a proof | The claim happens to be *true*, but this is not why. Proof: $n^2 + n = n(n+1)$, and one of two neighboring integers is even. |
| **D.** Non-example: fake counterexample | To refute "if $n$ is even, then $n^2$ is divisible by 4," someone offers $n = 3$, since $9$ is not divisible by 4. | ✗ Not a counterexample | $3$ is odd, so it does not meet the hypothesis. A counterexample must satisfy the "if" part and break the "then" part. (The claim is true: $(2k)^2 = 4k^2$.) |
| **E.** Non-example: converse swap | "If $x = 4$ then $x^2 = 16$; so $x^2 = 16$ means $x = 4$." | ✗ Invalid step | The converse was assumed, not proven. $x = -4$ breaks it. |

Cases C and D share a lesson: a claim can be true while the reasoning offered for it is broken. Judge the reasoning, not just the verdict.

---

### Faded Practice: Worked to Unassisted

> [!question] Faded Example 1 (two lines removed)  
> Prove that $(a+b)(a-b) = a^2 - b^2$ for all numbers $a, b$. Fill in lines 2 and 3, each with its justification.
>
> 1. $(a+b)(a-b)$: start from the left side.
> 2. $= \;?$ (justification: ?)
> 3. $= \;?$ (justification: ?)
> 4. $= a^2 - b^2$: the terms $-ab$ and $+ab$ cancel (combine like terms).

> [!check]- Answer & Why  
> 2. $= a(a-b) + b(a-b)$ by the distributive property, distributing $(a-b)$ over $a + b$.  
> 3. $= a^2 - ab + ba - b^2$ by the distributive property again, with $a \cdot a = a^2$ and $b \cdot b = b^2$ by the definition of squaring. Then $ba = ab$, because the order of multiplying does not matter. That is what lets line 4 cancel the middle terms. If you skipped writing $ba = ab$, you used a fact without naming it, and every line should be traceable.

> [!question] Faded Example 2 (only the plan given)  
> Prove: *the product of two odd integers is odd.* Plan: write each odd integer using the definition (use two different letters), multiply, then rearrange into the form $2(\text{integer}) + 1$.

> [!check]- Answer & Why  
> Let $m = 2j + 1$ and $n = 2k + 1$ (definition of odd).
>
> $$
> mn = (2j+1)(2k+1) = 4jk + 2j + 2k + 1 \quad \text{(distributive property, twice)}
> $$
>
>
>
> $$
> = 2(2jk + j + k) + 1 \quad \text{(factor 2 out of the first three terms)}
> $$
>
> Since $2jk + j + k$ is an integer, $mn$ matches the definition of odd. The planned target form, decided *before* computing, is what guided the factoring step.

> [!question] Unassisted  
> Decide whether this claim is true or false, then prove or disprove it: *"For all numbers $a$ and $b$, $\sqrt{a^2 + b^2} = a + b$."*

> [!check]- Answer & Why  
> **False.** Take $a = 3$ and $b = 4$: $\sqrt{9 + 16} = \sqrt{25} = 5$, but $a + b = 7$. Geometrically, $\sqrt{a^2 + b^2}$ is the hypotenuse of a right triangle with legs $a$ and $b$ (Pythagorean theorem). The rule would say the hypotenuse equals the two legs laid end to end, which is the long way around the corner. Like the $(a+b)^2$ error, it works only when $a = 0$ or $b = 0$ (and, with $\sqrt{\phantom{x}}$, only for non-negative values).

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why one counterexample can disprove a claim about all integers, while one thousand confirming examples cannot prove it.

> [!check]- Answer & Why  
> A claim about all integers is a bundle of infinitely many individual claims, and "all" allows no exceptions. One failing case makes the bundle false. A thousand confirmed cases still leave infinitely many unchecked, and any of them might fail, as $n = 41$ did. Only an argument on a placeholder covers every case at once.

> [!question] 2. Discrimination: definition or consequence?  
> Label each statement as a **definition** or a **consequence**, and say what you would need to prove the consequences.  
> (a) $a^3$ means $a \cdot a \cdot a$.  
> (b) $a^2 \cdot a^3 = a^5$.  
> (c) An integer is odd if it equals $2k + 1$ for some integer $k$.  
> (d) The square of an odd integer is odd.

> [!check]- Answer & Why  
> (a) Definition: an agreement about notation. (c) Definition: an agreement about what "odd" means.  
> (b) Consequence. Unpack it using definition (a): $(a \cdot a)(a \cdot a \cdot a)$ has five factors of $a$, which is $a^5$ by definition.  
> (d) Consequence. Write $(2k+1)^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$, which is odd by definition (c).  
> Test for telling them apart: if asking "why is this true?" has the answer "because we agreed that is what it means," it is a definition.

> [!question] 3. Discrimination: valid counterexample?  
> To refute "If $x > 2$, then $x^2 > 4$," a student offers $x = -3$, noting $(-3)^2 = 9$. Is this a counterexample? Then state the converse of the claim and decide whether the converse is true.

> [!check]- Answer & Why  
> **Not a counterexample.** $-3$ is not greater than 2, so it fails the hypothesis. The original claim is in fact true for every $x > 2$.  
> **Converse:** "If $x^2 > 4$, then $x > 2$." This is **false**, and $x = -3$ *is* a counterexample to the converse: it meets the converse's hypothesis ($9 > 4$) and breaks its conclusion ($-3 > 2$ is false). The same number can be useless against one claim and decisive against its converse.

> [!question] 4. Novel transfer  
> Decide whether each claim is true or false. Prove the true one with a justified line-by-line argument, and disprove the false one with one specific case.  
> (a) For every integer $n$, $n^2 - n$ is even.  
> (b) For all positive numbers $a, b$, $\dfrac{1}{a+b} = \dfrac{1}{a} + \dfrac{1}{b}$.

> [!check]- Answer & Why  
> (a) **True.** $n^2 - n = n(n-1)$ (factor out $n$). The numbers $n - 1$ and $n$ are neighboring integers, so one of them is even. If $n$ is even, $n = 2k$ and the product is $2\big(k(n-1)\big)$. If $n - 1$ is even, $n - 1 = 2k$ and the product is $2(nk)$. Either way the product has the form $2 \times (\text{integer})$, so it is even. This splits the argument into two cases, and each case still uses placeholders.  
> (b) **False.** Take $a = b = 1$: the left side is $\tfrac12$, the right side is $1 + 1 = 2$. Like $(a+b)^2 \ne a^2 + b^2$, this is a "distribute over everything" error. The distributive property is a rule about *multiplication* over addition, and it says nothing about reciprocals or squares.

> [!question] 5. Spiral link (ch00.it02 and ch00.it03)  
> Solve $2(x + 3) = 14$, writing a justification beside every line. Then answer: the solving chain proves "if $2(x+3) = 14$, then $x = 4$." Which direction does checking by substitution prove, and why is it worth doing?

> [!check]- Answer & Why  
> $2x + 6 = 14$ (distributive property, ch00.it02). Then $2x = 8$ (subtract 6 from both sides: inverse operation, equation as balance, ch00.it03). Then $x = 4$ (divide both sides by 2).  
> Substitution, $2(4 + 3) = 2 \cdot 7 = 14$ ✓, proves the **converse**: "if $x = 4$, then $2(x+3) = 14$." For steps that can be undone, like adding, subtracting, or dividing by a non-zero number, the converse comes for free. Some steps cannot be undone. Squaring both sides is one: $x = 3$ gives $x^2 = 9$, but going back from $x^2 = 9$ also allows $-3$. So the substitution check confirms the trip back, which the solving chain alone does not guarantee.

---

### Retention Anchors

**Primitives**

- **Definition:** an agreed meaning, chosen rather than proven (e.g., even means $2k$, and $x^2$ means $x \cdot x$).
- **Consequence:** follows from definitions and accepted rules through a chain of lines, each with a stated reason.
- **General argument:** works on placeholders, so one argument covers every case. Use a new letter for each independent quantity.
- **Counterexample:** one specific case that *meets the hypothesis* and *breaks the conclusion*.
- **If $A$ then $B$:** $A$ is the hypothesis, $B$ the conclusion. The **converse** is "if $B$ then $A$," a separate claim.

**Causal edges**

- "Every" allows no exceptions → one failure is enough to disprove.
- Infinitely many cases → finite checking is never enough → a placeholder argument is needed.
- Finitely many cases → checking all of them is a complete proof.
- Squaring is not reversible ($\pm$) → its converse direction can fail → check by substitution.

**Refuted misconceptions**

- ✗ "It worked for many examples, so it's true." Counterexamples: $n^2 - n + 41$ at $n = 41$, and $2n + 1$ at $n = 4$.
- ✗ "If $A \Rightarrow B$, then $B \Rightarrow A$." Counterexamples: $x^2 = 9$ with $x = -3$, and 9 divisible by 3 but not by 6.
- ✗ "$(a+b)^2 = a^2 + b^2$." Correct form: $a^2 + 2ab + b^2$ (the area model shows the two missing $ab$ rectangles).
