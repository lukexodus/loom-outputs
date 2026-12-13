## Direct proof, counterexample, contradiction

### Advance Organizer

**Goal.** By the end of this unit you can do three things:

1. Write a proof that covers *every* case of a claim.
2. Kill a false "for every" claim with one well-chosen example.
3. Set up a proof that begins by assuming the opposite of what you want.

**Two refreshers you already own.**

- **Quantifiers and implication (ch00.it01).** A "for all" claim is false the moment one exception exists. An implication "if $P$ then $Q$" is broken only by a case where $P$ is true and $Q$ is false. We call $P$ the **hypothesis** (the "if" part) and $Q$ the **conclusion** (the "then" part).
- **Integer tools (ch00.it05).** Dividing an integer by 2 leaves remainder 0 or 1, never both. Remainder 0 means **even**, which we write as $n = 2k$ for some integer $k$. Remainder 1 means **odd**, written $n = 2k+1$.

**When this applies.** Use it whenever a statement says "for every…" and you need to decide whether you can rely on it. That is exactly the situation when you say an algorithm "always works".

**What "proof" means here.** A proof is a chain of steps. Each step is justified by a definition, by something already established, or by a rule of algebra. A skeptical reader can check every link and has no room to ask "but what about…?".

> [!question] Entry Prediction  
> Someone claims: "For every positive integer $n$, the number $n^2 + n + 41$ is prime." (A **prime** is an integer greater than 1 whose only positive divisors are 1 and itself.) You test $n = 1, 2, 3, 4, 5$ and get $43, 47, 53, 61, 71$, all prime. Does this show the claim is true? If not, what would you do next?
>
> > [!check]- Answer & Why  
> > No. Five successes say nothing about the infinitely many untested values of $n$. A "for all" claim is a promise about every case, so a pile of agreeing cases can never complete it. The cheapest next move is to look for one failing case. Try $n = 40$: $40^2 + 40 + 41 = 1600 + 81 = 1681 = 41 \cdot 41$, which is not prime. One failure ends the claim, however many successes came before.

### Conceptual Why + Worked Example: Direct Proof

**Why it works.** A claim like "all even integers have property X" covers infinitely many integers, so you cannot check them one by one. Instead you pick an **arbitrary** object, meaning one about which you assume only the hypothesis and nothing extra. Whatever you derive for it must hold for every object that fits the hypothesis. A **direct proof** has four moves:

1. Name arbitrary objects and assume the hypothesis.
2. Unpack definitions into algebra.
3. Do the algebra.
4. Repackage the result into the definition that the conclusion names.

**Claim.** For all integers $a$ and $b$: if $a$ and $b$ are even, then $a + b$ is even.

| Step | What we write | Why this step is legal |
| --- | --- | --- |
| 1 | Let $a, b$ be arbitrary even integers. | Assume only the hypothesis. "Arbitrary" means the argument cannot lean on any special value. |
| 2 | Then $a = 2j$ and $b = 2k$ for some integers $j, k$. | This is the definition of even. We use two different letters because $a$ and $b$ may differ. Using one letter $k$ for both would prove the claim only when $a = b$. |
| 3 | So $a + b = 2j + 2k = 2(j + k)$. | Factoring out the 2, which is algebra. |
| 4 | $j + k$ is an integer. | Adding two integers gives an integer. |
| 5 | So $a + b = 2m$ with $m = j + k$ an integer, which is the definition of even. $\blacksquare$ | We have rebuilt the conclusion's definition. The $\blacksquare$ mark says "proof finished". |

**Refuting the second misconception.** Suppose you began with "Suppose $a + b = 2m$…". You would have **assumed the conclusion**, which is the very thing to be shown. Everything after that point could be perfectly valid algebra and still prove nothing, because the argument is circular. A legal proof starts from the hypothesis and ends at the conclusion, never the reverse.

### Conceptual Why + Worked Example: Counterexample

**Why it works.** The negation of "for all $n$, if $P(n)$ then $Q(n)$" is "there exists an $n$ with $P(n)$ true **and** $Q(n)$ false". That is the negation rule for quantifiers you already know, combined with the fact that an implication fails only when its hypothesis is true and its conclusion false. So refuting a "for all" claim takes exactly one **witness**: a specific value that satisfies the hypothesis and violates the conclusion.

**Claim to test.** For every integer $n$: if $n$ is divisible by 4 and by 6, then $n$ is divisible by 24.

1. **Search for a hypothesis-satisfier.** The numbers divisible by both 4 and 6 are the multiples of 12: $12, 24, 36, \dots$. *Why:* a witness is useless unless it passes the "if" part.
2. **Try the smallest one, $n = 12$.** It is divisible by 4 because $12 = 4 \cdot 3$, and by 6 because $12 = 6 \cdot 2$. The hypothesis holds.
3. **Test the conclusion.** $12 / 24 = 0.5$ is not an integer, so 12 is not divisible by 24. The conclusion fails.
4. **State the verdict.** $n = 12$ is a counterexample, so the claim is false. *Why this is enough:* one verified witness proves "there exists a failure", which is the exact negation of the claim.

> [!question] Check your understanding  
> Would $n = 5$ be a valid counterexample to the claim above?
>
> > [!check]- Answer & Why  
> > No. The number 5 is not divisible by 4, so the hypothesis is false, and an implication with a false hypothesis is not broken. A counterexample must make the hypothesis true and the conclusion false.

### Conceptual Why + Worked Example: Proof by Contradiction

**Why it works.** Suppose you want to prove statement $S$. You temporarily assume $S$ is false, then reason with valid steps until you reach something impossible, such as "a number is both even and odd". Every step was valid, so the only suspect is the assumption you started with. It must be false, so $S$ is true. Note that you assume the opposite of $S$ as a *whole*. For an implication, that means the hypothesis holds and the conclusion fails.

**Claim.** For every integer $n$: if $n^2$ is even, then $n$ is even.

1. **Assume the opposite.** Suppose some integer $n$ has $n^2$ even but $n$ not even. *Why this form:* we assume the hypothesis is true and the conclusion is false.
2. **Translate.** Not even means odd, because the remainder on dividing by 2 is 0 or 1, never anything else. So $n = 2k + 1$ for some integer $k$.
3. **Compute.** $n^2 = (2k+1)^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$.
4. **Read the result.** Since $2k^2 + 2k$ is an integer, $n^2$ has the form $2m + 1$, so $n^2$ is odd.
5. **Find the clash.** We assumed $n^2$ is even, yet we derived that it is odd, and no integer is both. This is a contradiction.
6. **Conclude.** The assumption was impossible, so the claim holds. $\blacksquare$

**Why not go direct?** From "$n^2 = 2m$" you cannot easily extract a fact about $n$ itself. Assuming the opposite hands you a usable extra fact, "$n = 2k+1$". Contradiction is most useful when the conclusion is hard to build from the hypothesis but its opposite unpacks cleanly.

### Faded Example

**Claim.** There are no integers $a$ and $b$ with $4a + 6b = 15$.

> [!question] Fill in the four blanks (A) to (D)  
> Suppose, for contradiction, that integers $a, b$ exist with $4a + 6b = 15$.
>
> 1. Factor the left side: $4a + 6b = 2\,\big(\,\text{(A)}\,\big)$.
> 2. The expression in (A) is an integer because (B).
> 3. Therefore the left side is (C), while 15 is (D).
> 4. No integer is both even and odd, so we have a contradiction. The assumption is false and the claim holds.
>
> > [!check]- Answer & Why  
> > **(A)** $2a + 3b$, since $4a = 2 \cdot 2a$ and $6b = 2 \cdot 3b$.  
> > **(B)** Integers are closed under multiplication and addition, so $2a + 3b$ is an integer when $a$ and $b$ are.  
> > **(C)** Even, because it has the form $2 \cdot (\text{integer})$.  
> > **(D)** Odd, because $15 = 2 \cdot 7 + 1$.
> >
> > The key move is turning "the equation has a solution" into a parity statement. The left side is forced to be even for *every* choice of integers, so it can never equal an odd number. The contradiction comes from the assumption, not from a mistake elsewhere.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| Testing examples to support a "for all" claim | Examples cannot cover infinitely many cases. **Exception:** if the claim covers only a small finite list, such as "for $n \in \{1,2,3\}$", checking all of them *is* a proof. | Use an arbitrary object, or find a counterexample. |
| Starting from the conclusion | The proof is circular. | Begin with the hypothesis, and end with the conclusion's definition. |
| Same letter for two quantities | You prove only the special case where they are equal. | Use $j$ and $k$ for independent integers. |
| "Counterexample" that fails the hypothesis | Fails the "if" part, so the implication is not broken. | Check *both*: hypothesis true, conclusion false. |
| Using an example for a "there exists" claim | Here the logic reverses. One example **does** prove "there exists", but it never proves "for all". | Match the tool to the quantifier. |
| Mis-negating in a contradiction | The negation of "$x > 0$" is "$x \le 0$", not "$x < 0$". The negation of "for all" is "there exists a failure". | Negate the whole statement carefully, as in ch00.it01. |
| Proving the converse by accident | "If $n$ is even then $n^2$ is even" differs from "if $n^2$ is even then $n$ is even". | Say which statement you are proving before the first step. |
| Absurdity that doesn't depend on the assumption | If you would reach it even without the assumption, there is a hidden error in your steps. | Make sure the assumption is actually used. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted)  
> Prove: for all integers $a$ and $b$, if $a$ and $b$ are odd, then $ab$ is odd. Use a direct proof.
>
> > [!check]- Answer & Why  
> > Let $a, b$ be arbitrary odd integers. Then $a = 2j + 1$ and $b = 2k + 1$ for integers $j, k$. Multiplying gives $ab = (2j+1)(2k+1) = 4jk + 2j + 2k + 1 = 2(2jk + j + k) + 1$. Since $2jk + j + k$ is an integer, $ab$ has the form $2m + 1$, so it is odd. $\blacksquare$
> >
> > The structure matches the worked example: assume the hypothesis, unpack with *separate* letters, expand and factor, then match the definition of the conclusion. Checking $3 \cdot 5 = 15$ would not have been a proof.

> [!question] Problem 2 (transfer)  
> Someone claims: "For all integers $a$ and $b$, if $a^2 = b^2$ then $a = b$." Decide whether it is true. If false, give a counterexample and verify both parts. If true, name the proof technique you would use.
>
> > [!check]- Answer & Why  
> > The claim is false. Take $a = 2$ and $b = -2$. The hypothesis holds because $a^2 = 4 = b^2$. The conclusion fails because $2 \ne -2$. This is a valid witness because it satisfies the "if" part and breaks the "then" part. A positive-only mindset hides this failure, which is why the claim feels true. The whole claim is refuted by one value, with no need to examine other cases.

### Retention Anchors

```mermaid
flowchart TD
  A[Claim to settle] --> B{Does it say for all or for every?}
  B -->|You suspect it is false| C[Search for one witness]
  C --> D[Hypothesis true and conclusion false: claim refuted]
  B -->|You suspect it is true| E[Take arbitrary objects and assume the hypothesis]
  E --> F{Can you unpack definitions and reach the conclusion forward?}
  F -->|Yes| G[Direct proof]
  F -->|No, conclusion hard to build| H[Assume the opposite and derive an impossibility]
  H --> I[Proof by contradiction]
```

**Decision triggers**

- "For every…" and you doubt it: **hunt for one witness**.
- "For every…" and you believe it: **arbitrary objects, assume hypothesis, unpack, algebra, repackage**.
- Conclusion says "no", "not", or "there is no…", or is hard to build: **assume the opposite and look for a clash**.

**Invariants to keep**

- Every step must be justified by a definition, an established fact, or algebra.
- A counterexample must satisfy the hypothesis *and* violate the conclusion.
- In a contradiction proof, the impossible result must come *from* the assumption.

**Common error traps**

- Examples feel like proof, but they never prove a "for all" claim.
- Writing the conclusion on the first line.
- Reusing one letter for two independent quantities.
- Negating "$>$" as "$<$" instead of "$\le$".
