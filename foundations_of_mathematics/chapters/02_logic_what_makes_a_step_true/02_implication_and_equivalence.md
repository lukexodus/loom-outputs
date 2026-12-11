## Implication and Equivalence

### Advance Organizer

In the last unit you learned that a **statement** is a sentence that is either true or false, that "for all" claims are broken by a single **counterexample**, and that "there exists" claims need only one example. This unit looks at statements built from two smaller statements joined by **if... then...**. In algebra, almost every step you write is secretly an if-then claim: *if* this line is true, *then* the next line is true.

The trouble is that if-then claims point in a **direction**. "If $x = 3$, then $x^2 = 9$" is true, but turning it around to "if $x^2 = 9$, then $x = 3$" is false. Later, when you solve equations and justify each line, you will need to know which way each arrow points. If you read an arrow backwards, you lose answers or invent false ones.

This unit gives you three tools:

| Tool | What it does | Symbol |
| --- | --- | --- |
| **If-then implication** | Claims that one statement guarantees another | $P \Rightarrow Q$ |
| **Converse and contrapositive** | Two ways to rearrange an implication. One can change the truth; the other never does. | $Q \Rightarrow P$, $\text{not } Q \Rightarrow \text{not } P$ |
| **If and only if** | Claims the guarantee runs both ways | $P \Leftrightarrow Q$ |

Here $P$ and $Q$ are placeholders for whole statements, such as "$x = 3$", just as $x$ is a placeholder for a number.

> [!question] Entry Prediction  
> Commit to an answer before reading on.  
> (a) "If $x = 3$, then $x^2 = 9$." True for every number $x$, or not?  
> (b) "If $x^2 = 9$, then $x = 3$." True for every number $x$, or not?  
> (c) Do (a) and (b) say the same thing in a different order?

> [!check]- Answer & Why  
> (a) **True.** Put 3 in place of $x$ with parentheses: $(3)^2 = 3 \cdot 3 = 9$. Whenever $x$ is 3, the square is forced to be 9.  
> (b) **False.** Look for a counterexample, a number where the "if" part is true and the "then" part is false. Try $x = -3$: by the sign rules, $(-3)^2 = (-3)(-3) = 9$, so the if-part holds. But $-3 \neq 3$, so the then-part fails. One counterexample breaks a "for all" claim.  
> (c) **No.** They use the same two pieces in opposite roles, and one is true while the other is false. If you predicted "same thing," you hold the misconception this unit is built to repair.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a promise)

A parent says: *"If you finish your homework, then I will take you to the park."* When has the parent **broken** the promise?

- Homework done, park visit: promise kept.
- Homework done, **no** park visit: **promise broken.**
- Homework not done, park visit anyway: not broken. The promise said nothing about this case.
- Homework not done, no park: not broken.

The promise fails in **exactly one** situation: the "if" part happened and the "then" part did not.

#### Stage 2: Representational (truth table)

Call the "if" part $P$ and the "then" part $Q$. A **truth table** lists every combination of true (T) and false (F):

| $P$ (if-part) | $Q$ (then-part) | "If $P$ then $Q$" | Promise reading |
| --- | --- | --- | --- |
| T | T | **T** | kept |
| T | F | **F** | broken |
| F | T | **T** | not tested |
| F | F | **T** | not tested |

The last two rows surprise many learners. When the if-part is false, the implication made no demand, so it counts as true. It was never caught lying.

#### Stage 3: Abstract (the invariant rule)

> **If-then implication.** $P \Rightarrow Q$ (read "$P$ implies $Q$" or "if $P$ then $Q$") is false only when $P$ is true and $Q$ is false. In every other case it is true.

When the statements contain a variable, the claim covers **every** value: "if $x = 3$ then $x^2 = 9$" means "for all $x$, if $x = 3$ then $x^2 = 9$." So a counterexample to an if-then claim is exactly a value that lands in the broken row, with the if-part true and the then-part false.

---

### First-Principles Mechanism & Misconceptions

#### Why direction matters: a picture of "inside"

Think of each statement as marking the numbers that make it true. $P \Rightarrow Q$ says: **every number that makes $P$ true also makes $Q$ true.** In a picture, the $P$-region sits **inside** the $Q$-region.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 220" role="img">  
<title>(svg_diagram) Region for x = 3 sits inside region for x squared = 9</title>  
<rect x="5" y="5" width="450" height="210" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="15" y="25" font-size="13" fill="currentColor">All numbers</text>  
<ellipse cx="230" cy="115" rx="170" ry="75" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="150" y="58" font-size="13" fill="currentColor">Q-region: x² = 9 is true</text>  
<circle cx="290" cy="125" r="35" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="5,3" />  
<text x="255" y="178" font-size="12" fill="currentColor">P-region: x = 3</text>  
<circle cx="290" cy="125" r="4" fill="currentColor" />  
<text x="298" y="129" font-size="13" fill="currentColor">3</text>  
<circle cx="150" cy="125" r="4" fill="currentColor" />  
<text x="158" y="129" font-size="13" fill="currentColor">−3</text>  
<text x="400" y="205" font-size="12" fill="currentColor" text-anchor="end">−3 is in Q but not in P</text>  
</svg>

- **Original, $P \Rightarrow Q$:** "If $x = 3$, then $x^2 = 9$." The small region is inside the big one, so the claim is **true**.
- **Converse, $Q \Rightarrow P$:** swap the two parts: "If $x^2 = 9$, then $x = 3$." This would need the big region inside the small one. The point $-3$ sits in the big region but outside the small one, so the claim is **false**.
- **Contrapositive, $\text{not } Q \Rightarrow \text{not } P$:** swap the parts *and* negate both: "If $x^2 \neq 9$, then $x \neq 3$." A number **outside** the big region must be outside the small region too, because the small region is inside the big one. So the claim is **true**.

**Causal reason the contrapositive always matches the original:** suppose $P \Rightarrow Q$ holds and $Q$ is false. Could $P$ be true? If it were, $P$ would force $Q$ to be true, which contradicts $Q$ being false. So $P$ must be false. Both versions forbid exactly the same situation: $P$ true while $Q$ is false.

#### Misconception: Predict → Refute → Repair

> [!question] Predict  
> A classmate says: "A statement and its converse are the same claim. Only the word order changed." Predict whether this holds for "If a whole number is a multiple of 10, then its last digit is 0."

> [!check]- Answer & Why  
> Here it *happens* to work. A multiple of 10 ends in 0 by place value, and a whole number ending in 0 is (tens part) × 10, so it is a multiple of 10. Both directions are true. One agreeing case does not prove the classmate's general rule, though, just as one example cannot prove a "for all" claim.

**Refute.** Take the original "If $x = 3$, then $x^2 = 9$" (true) and its converse "If $x^2 = 9$, then $x = 3$" (false, since $x = -3$ breaks it). Two claims with **different truth values** cannot be the same claim. The rule "converse = original" therefore has a counterexample and is false.

**Repair.** The converse **swaps the roles**: what was the guarantee becomes the requirement. Region-wise, "$P$ inside $Q$" says nothing about whether $Q$ is inside $P$. The rearrangement that is always safe is the **contrapositive**, which swaps the parts *and* negates both.

#### If and only if

When **both** directions are true, the two regions are the same region. We write $P \Leftrightarrow Q$, read "$P$ if and only if $Q$" (often shortened to "iff").

The name packs two claims together:

- "$P$ **if** $Q$" means $Q \Rightarrow P$.
- "$P$ **only if** $Q$" means $P$ can happen only when $Q$ does, which is $P \Rightarrow Q$.

Example: "$|x| = 0$ if and only if $x = 0$." Absolute value is distance from zero, and the only number at distance 0 from zero is 0 itself. Both directions hold.

```mermaid
flowchart LR
  A["Original: if P then Q"] <-->|"always the same truth value"| C["Contrapositive: if not Q then not P"]
  A -.->|"swap parts: truth CAN differ"| B["Converse: if Q then P"]
  A --> D{"Original AND converse both true?"}
  B --> D
  D -->|"yes"| E["P if and only if Q"]
  D -->|"no"| F["Only one direction holds"]
```

---

### Contrasting Cases

#### Worked Example (every step justified)

**Claim:** "If a whole number is a multiple of 6, then it is a multiple of 3."

1. **Name the parts.** The if-part is "$n$ is a multiple of 6." The then-part is "$n$ is a multiple of 3." *Reason:* you have to know which part is the guarantee before you test anything.
2. **Test the original.** A multiple of 6 is $6k$ for some whole number $k$, and $6k = 3 \cdot (2k)$ by the associative property. So it is a multiple of 3. **True.** *Reason:* the factor 3 sits inside 6, so every multiple of 6 inherits it.
3. **Form and test the converse.** The converse is "If $n$ is a multiple of 3, then it is a multiple of 6." Try 9: it is a multiple of 3, but $9 \div 6$ is not a whole number. **False.** *Reason:* 9 lands in the broken row, with the if-part true and the then-part false.
4. **Form the contrapositive.** It reads "If $n$ is not a multiple of 3, then it is not a multiple of 6." It is **true**, matching the original. *Reason:* the contrapositive always shares the original's truth value.
5. **Verdict.** Only one direction holds, so this is **not** an "if and only if."

#### Faded Example

> [!question] Complete the missing steps  
> **Claim:** "If $x > 5$, then $x > 2$."
>
> 1. Original: true, because any number to the right of 5 on the number line is also to the right of 2.
> 2. Converse: ______ . True or false? Give a reason.
> 3. Contrapositive: ______ . True or false?
> 4. Is "$x > 5$ if and only if $x > 2$" true?

> [!check]- Answer & Why  
> 2. "If $x > 2$, then $x > 5$." **False.** Counterexample: $x = 3$ is greater than 2 but not greater than 5.  
> 3. "If $x$ is not greater than 2, then $x$ is not greater than 5." In other words, if $x \le 2$, then $x \le 5$. **True.** Anything at or left of 2 is also left of 5, and the contrapositive always matches the original.  
> 4. **False.** An "iff" needs both directions, and the converse failed at $x = 3$.

#### Side-by-side comparison

| Statement | Original | Converse | Classification |
| --- | --- | --- | --- |
| If $x = 3$, then $x^2 = 9$ | T | F ($x=-3$) | One direction only |
| If $n$ is a multiple of 10, then $n$ ends in 0 | T | T | **If and only if** |
| If $x$ is positive, then $-x$ is negative | T | T | **If and only if** (opposites sit on opposite sides of 0) |
| **Non-example:** If $\lvert x\rvert = 4$, then $x = 4$ | **F** ($x = -4$) | T | The original itself fails, so it does not justify a step at all |

The non-example shows that rearranging is not the only danger. Some if-then claims are false from the start, and a counterexample finds them.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In which single situation is "if $P$ then $Q$" false? Explain using the region picture why the contrapositive can never disagree with the original.

> [!check]- Answer & Why  
> It is false only when $P$ is true and $Q$ is false. In the region picture, $P \Rightarrow Q$ means the $P$-region is inside the $Q$-region. Anything outside the $Q$-region ("not $Q$") must then also be outside the $P$-region ("not $P$"), which is exactly the contrapositive. Both claims rule out the same thing: a point inside $P$ but outside $Q$.

> [!question] 2. Discrimination  
> The original is "If a fraction $\frac{a}{b}$ (with $b \neq 0$) equals 0, then $a = 0$." Which of these **must** share its truth value?  
> (A) If $a = 0$, then $\frac{a}{b} = 0$.  
> (B) If $a \neq 0$, then $\frac{a}{b} \neq 0$.

> [!check]- Answer & Why  
> **(B)** is the contrapositive (swap the parts and negate both), so it always shares the original's truth value. **(A)** is the converse, which in general *can* differ. Here (A) also happens to be true, since $0$ copies of $\frac{1}{b}$ is 0, so the full statement is an "iff." Notice that you only learn this by checking (A) separately. Being the converse does not make it true automatically.

> [!question] 3. Novel transfer  
> "If two whole numbers have a greatest common factor of 1, then at least one of them is prime." Decide whether the original is true, and use a counterexample where one applies.

> [!check]- Answer & Why  
> **False.** We need numbers that make the if-part true and the then-part false. Take 8 and 9: their prime factorizations $2^3$ and $3^2$ share no prime, so their GCF is 1, yet neither is prime. Since the original already fails, its contrapositive fails too. They always share a truth value.

> [!question] 4. Spiral link (counterexamples from ch02.it01)  
> For the claim "for all $x$, if $x^2 = 9$ then $x = 3$," does $x = 5$ count as a counterexample? Does $x = -3$?

> [!check]- Answer & Why  
> $x = 5$: **no.** $5^2 = 25$, so the if-part is false, and a false if-part puts us in a "not tested" row where the implication is true. $x = -3$: **yes.** $(-3)^2 = 9$ makes the if-part true, while $-3 \neq 3$ makes the then-part false. A counterexample to an if-then claim must make the if-part true and the then-part false.

---

### Retention Anchors

**Lean primitives**

- $P \Rightarrow Q$ is false only when $P$ is true and $Q$ is false.
- Converse: $Q \Rightarrow P$ (swap). Contrapositive: $\text{not } Q \Rightarrow \text{not } P$ (swap and negate).
- $P \Leftrightarrow Q$ means both $P \Rightarrow Q$ and $Q \Rightarrow P$. "If" gives one direction and "only if" gives the other.

**Causal edges**

- $P \Rightarrow Q$ corresponds to the $P$-region sitting inside the $Q$-region. Because of this, the original and the contrapositive always agree.
- The converse would need $Q$ inside $P$, which is a separate fact. Because of this, the original and the converse can disagree.
- A counterexample to an if-then claim lands in the broken row: if-part true, then-part false.

**Refuted misconception**

- ✗ "A statement and its converse say the same thing."
- ✓ "If $x = 3$ then $x^2 = 9$" is true, but its converse is false because of $x = -3$. To get both directions, you have to check the converse separately.

*Coming next (ch02.it03):* these direction arrows are applied to statements about equality.
