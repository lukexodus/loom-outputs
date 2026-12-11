## Statements, Quantifiers, and Counterexamples

### Advance Organizer

**Where you are:** Chapter 2 of 18, *Logic: What Makes a Step True*.

**The problem this solves:** In Chapter 1 you wrote a reason beside every line. This unit asks what makes a reason good enough. A rearrangement rule must work for **every** number it claims to cover, not only the ones you happened to try.

**Refresher:** Like terms have the same letter part and combine by adding their coefficients (the number multipliers), and each line of that work gets a reason beside it.

**Default for this unit:** "Number" means any number you have met so far (positive, negative, zero, fractions and decimals), unless a claim names a smaller group.

> [!question] Entry Prediction  
> Here is a claim: **for all numbers $x$, $x^2$ is at least $x$.** (Here $x^2$ means $x \cdot x$.)
>
> You test $x = 0, 1, 2, 10$ and $-3$, and all five pass. Is the claim true? Say how sure you are before opening the answer.

> [!check]- Answer & Why  
> **The claim is false.** Try $x = \tfrac12$. Then $x^2 = \tfrac14$, which is less than $\tfrac12$.
>
> Your five tests told you about those five numbers only. They said nothing about the numbers you skipped, and a failing number was among the skipped ones.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a bag of seven tiles

A bag holds seven numbered tiles. Two people make claims about it:

- **Claim A:** "Every tile in this bag is positive."
- **Claim B:** "There is a tile in this bag greater than 10."

You draw the tiles one at a time.

| Draw | Tile | Claim A | Claim B |
| --- | --- | --- | --- |
| 1 | $4$ | not settled | not settled |
| 2 | $9$ | not settled | not settled |
| 3 | $2$ | not settled | not settled |
| 4 | $15$ | not settled | **true** |
| 5 | $7$ | not settled | true |
| 6 | $6$ | not settled | true |
| 7 | $-1$ | **false** | true |

Claim B was settled by **one good tile**. Claim A survived six draws and was still not settled, then **one bad tile** sank it.

Now take **Claim C:** "There is a tile equal to $0$." It is false, but you only know that after checking **all seven**.

#### Representational: from sentences to statements

A **statement** is a sentence that is either true or false, and not both. Which of the two it is, is its **truth value**.

An **open sentence** has a letter whose value has not been fixed, so it has no truth value yet.

| Sentence | Statement? | Truth value |
| --- | --- | --- |
| $3 + 4 = 7$ | Yes | True |
| $17 \times 23 = 401$ | Yes | False, since the product is $391$ |
| $x + 5$ | No, it is an expression and claims nothing | None |
| "Expand $2(x+1)$." | No, it is a command | None |
| $x + 3 = 7$ | Not yet, it is an open sentence | Depends on $x$ |
| For all numbers $x$, $x + 3 = 7$ | Yes | False (try $x = 0$) |
| There exists a number $x$ with $x + 3 = 7$ | Yes | True (take $x = 4$) |

The last two rows show that an open sentence becomes a statement when you say **how many** numbers you are talking about. Substituting one value, such as $x = (4)$, also turns it into a statement.

#### Abstract: the two quantifiers

A **quantifier** is a phrase that says how many numbers a claim covers.

| Phrase | Symbol | Meaning |
| --- | --- | --- |
| **For all** (for every) | $\forall$ | Each number in the group, with none left out |
| **There exists** | $\exists$ | At least one number in the group (there may be many) |

A **counterexample** to a "for all" claim is a number **from the stated group** that makes the claim false.

The invariant rule:

| Claim type | To show it is **true** | To show it is **false** |
| --- | --- | --- |
| For all | A reason that covers every number | **One** counterexample |
| There exists | **One** example that works | A reason that every number fails |

### First-Principles Mechanism & Misconceptions

#### Why one case can be enough

"For all" is a promise about each number separately. Breaking it once breaks the promise, and no number of successes elsewhere repairs that.

"There exists" promises only that something works somewhere. Showing that one thing delivers the whole promise.

#### Always, sometimes, never

An open sentence can be sorted by asking two questions.

```mermaid
flowchart TD
    A["Open sentence with a stated group of numbers"] --> B{"Is there a number that makes it TRUE?"}
    B -->|"No, and a reason rules out every number"| N["NEVER true"]
    B -->|"Yes, found one"| C{"Is there a number that makes it FALSE?"}
    C -->|"Yes, found one"| S["SOMETIMES true: show both numbers"]
    C -->|"No, and a reason covers every number"| W["ALWAYS true"]
    B -->|"Not found, no reason yet"| U["UNDECIDED: keep working"]
    C -->|"Not found, no reason yet"| U
```

"Undecided" describes what **you** know so far. The statement itself is still true or false.

#### Worked Example 1: $3(x+2) - 6 = 3x$

| Line | Reason |
| --- | --- |
| $3(x+2) - 6$ | Start with the left side |
| $= 3x + 6 - 6$ | Distribution |
| $= 3x + \big(6 + (-6)\big)$ | Subtraction as adding the opposite, then associative property |
| $= 3x + 0$ | A number plus its opposite is $0$ |
| $= 3x$ | Adding $0$ changes nothing |

**Verdict: always true.** Each reason is itself a "for all" fact, so the whole chain works for every value of $x$. That is how you cover infinitely many numbers without testing them one by one.

#### Worked Example 2: $\lvert x \rvert = x$

1. **Look for a true case.** At $x = 5$, $\lvert 5 \rvert = 5$. This rules out "never".
2. **Look for a false case.** At $x = -5$, $\lvert -5 \rvert = 5$, which is not $-5$. This rules out "always". We try a negative because distance from zero cannot be negative.

**Verdict: sometimes true.**

#### Worked Example 3: $x + 1 = x$

1. **Test a few values** to get a feel: $0$, $-1$ and $\tfrac12$ all fail.
2. **Find a reason that covers every number**, because failed tests are not enough. Adding $1$ moves you one step right on the number line, so you always land somewhere other than where you started.

**Verdict: never true.**

#### Faded Example

> [!question] Complete the missing steps  
> Classify $2x + 3x = 5x^2$.
>
> 1. Combine the left side: $2x + 3x = 5x$. Reason: ______
> 2. A value that makes $5x = 5x^2$ true: ______
> 3. A value that makes it false: ______
> 4. Verdict: ______

> [!check]- Answer & Why
>
> 1. **Like terms:** add the coefficients and keep the letter part. This comes from distribution: $(2+3)x$.
> 2. $x = 0$ (both sides are $0$) or $x = 1$ (both sides are $5$).
> 3. $x = 2$: the left side is $10$ and the right side is $20$.
> 4. **Sometimes true.** It cannot be used as a rearrangement step, although two values make it look right.

#### Misconception 1: "Several examples prove it for all numbers"

> [!question] Predict  
> "For all numbers $x$, $2x$ is at least $x$." It passes at $x = 1, 2, 5$ and $100$. Has it been shown true?

> [!check]- Answer & Why  
> **No, and it is false.** At $x = -1$, $2x = -2$, which lies to the left of $-1$ on the number line.
>
> All four tests were positive numbers. Tests of one kind can miss a failure of another kind.

**Refute:** There is no last number, so a list of tests never finishes.

**Repair:** Use tests to **hunt** for a counterexample, and use reasons to establish "always". Failures can hide in a narrow stretch, as in your entry claim.

**Where "$x^2$ is at least $x$" holds and fails (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 670 150" width="100%" role="img">  
 <title>Number line showing that x squared is at least x fails strictly between 0 and 1 (svg_diagram)</title>  
 <line x1="25" y1="75" x2="645" y2="75" stroke="currentColor" stroke-width="2" />  
 <line x1="280" y1="75" x2="390" y2="75" stroke="`#d9480f`" stroke-width="8" />  
 <g stroke="currentColor" stroke-width="2">  
 <line x1="60" y1="68" x2="60" y2="82" />  
 <line x1="170" y1="68" x2="170" y2="82" />  
 <line x1="500" y1="68" x2="500" y2="82" />  
 <line x1="610" y1="68" x2="610" y2="82" />  
 </g>  
 <circle cx="280" cy="75" r="7" fill="white" stroke="`#d9480f`" stroke-width="3" />  
 <circle cx="390" cy="75" r="7" fill="white" stroke="`#d9480f`" stroke-width="3" />  
 <circle cx="335" cy="75" r="5" fill="currentColor" />  
 <g fill="currentColor" font-size="15" text-anchor="middle">  
 <text x="60" y="103">-2</text>  
 <text x="170" y="103">-1</text>  
 <text x="280" y="103">0</text>  
 <text x="390" y="103">1</text>  
 <text x="500" y="103">2</text>  
 <text x="610" y="103">3</text>  
 <text x="150" y="45">holds</text>  
 <text x="520" y="45">holds</text>  
 <text x="335" y="45" fill="`#d9480f`">fails between 0 and 1</text>  
 <text x="335" y="135">x = 1/2 gives 1/4, which is less than 1/2</text>  
 </g>  
</svg>

The cause is that multiplying a positive number by a number between $0$ and $1$ takes only **part** of it. Half of a half is a quarter.

Good first values to try are $0$, $1$, $-1$, $\tfrac12$ and $-\tfrac12$. This is a search habit and not a guarantee.

#### Misconception 2: "A counterexample is only an exception to a true rule"

> [!question] Predict  
> A friend says: "$(a+b)^2 = a^2 + b^2$ for all numbers $a$ and $b$. Your case $a = 1$, $b = 2$ is just an exception." What is the status of the rule?

> [!check]- Answer & Why  
> **The rule is false.** The left side is $3^2 = 9$ and the right side is $1 + 4 = 5$. A "for all" claim has no room for exceptions, because "all" already included this pair.

**Refute:** The area picture of distribution shows what the friend left out.

| $\times$ | $a$ | $b$ |
| --- | --- | --- |
| $a$ | $a^2$ | $ab$ |
| $b$ | $ab$ | $b^2$ |

So $(a+b)^2 = a^2 + 2ab + b^2$. The missing piece is $2ab$, which is not zero whenever both numbers are nonzero. The so-called exception is the usual case.

**Repair:** Write a **new** statement. You can correct the formula to include $2ab$, or narrow the group (for example, "for all $a$, with $b = 0$"). The original statement stays false.

#### Boundary conditions

- **The group matters.** "There exists a whole number $x$ with $2x = 1$" is false, because $x = 0$ gives $0$ and every larger whole number gives at least $2$. Change "whole number" to "number" and it is true, with $x = \tfrac12$.
- **A counterexample must belong to the group.** The value $-1$ cannot disprove a claim about positive numbers only.
- **Undefined values count against "all numbers".** "For all numbers $x$, $\frac{x}{x} = 1$" cannot stand, because at $x = 0$ the left side has no value. "For all **nonzero** numbers $x$" is true.
- **Two letters need a pair.** A counterexample to a claim about $a$ and $b$ gives a value for each.

### Contrasting Cases

| Claim | Verdict | Evidence |
| --- | --- | --- |
| $(ab)^2 = a^2b^2$ | Always | $ab \cdot ab = a \cdot a \cdot b \cdot b$ by the commutative and associative properties |
| $(a+b)^2 = a^2 + b^2$ | Sometimes | True at $a=0, b=5$; false at $a=1, b=2$ |
| $x - 0 = x$ | Always | Subtracting $0$ means no movement |
| $0 - x = x$ | Sometimes | True at $x = 0$; false at $x = 1$ |
| $\lvert x \rvert$ is at least $0$ | Always | A distance cannot be negative |
| $\lvert x \rvert$ is less than $0$ | Never | Same reason |
| **Non-example:** $2(x+4)$ | No verdict | It is an expression, so it claims nothing |

The first two rows look alike. In the first, $a$ and $b$ are **factors** (multiplied parts). In the second, they are **terms** (added parts). Squaring splits across factors, but not across terms in general.

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening each block.

> [!question] 1. Mechanism recall  
> Why can one case show a "for all" claim false, while a hundred passing cases cannot show it true?

> [!check]- Answer & Why  
> The claim promises success for **each** number in the group. One failure breaks that promise. A hundred successes cover only a hundred numbers and leave the rest unchecked, so you need a reason that applies to all of them.

> [!question] 2. Discrimination  
> Sort each as always, sometimes or never true, and give your evidence.
>
> (a) $5x - x = 4x$  
> (b) $5x - x = 5$  
> (c) $x = x + 2$

> [!check]- Answer & Why  
> (a) **Always.** Subtract the coefficients of like terms: $(5-1)x = 4x$. Distribution holds for every number.
>
> (b) **Sometimes.** The left side is $4x$. It is true at $x = \tfrac54$ and false at $x = 0$. One case of each is required.
>
> (c) **Never.** Adding $2$ always moves you two steps right, so $x + 2$ is never at the same position as $x$.

> [!question] 3. Novel transfer  
> A shop says: "For every price, taking 20% off and then adding 20% to the new price gives back the original price." Is this true? Does your verdict change between "all prices including $0$" and "all prices above $0$"?

> [!check]- Answer & Why  
> With original price $p$, the result is $p \times 0.8 \times 1.2 = 0.96p$.
>
> The "for every" claim is **false**: a price of $100$ returns as $96$.
>
> For the open sentence $0.96p = p$: with $0$ allowed, it is **sometimes** true (true at $0$, false at $100$). For prices above $0$, it is **never** true, because $96\%$ of a positive amount is less than the whole amount. The group of numbers is part of the claim.
>
> The 20% added back is taken from a smaller price, so it is a smaller amount than the 20% removed.

> [!question] 4. Spiral link (rearrangement and the ledger)  
> A ledger line reads: $\dfrac{x+6}{2} = x + 3$, reason: "cancel the 2". Accept or reject it? Then say what kind of claim may be used as a reason.

> [!check]- Answer & Why  
> **Reject.** At $x = 2$ the left side is $4$ and the right side is $5$.
>
> The fraction bar groups all of $x + 6$, so both terms are divided by $2$: $\dfrac{x+6}{2} = \dfrac{x}{2} + 3$.
>
> A reason must be an **always-true** claim over the numbers you are using. The line happens to be true at $x = 0$, but "sometimes" does not license a step.

### Retention Anchors

**Primitives**

- **Statement:** a sentence that is true or false, not both.
- **Open sentence:** has an unfixed letter, so no truth value yet.
- **For all ($\forall$):** every number in the group.
- **There exists ($\exists$):** at least one number in the group.
- **Counterexample:** a member of the group that makes a "for all" claim false.

**Causal edges**

- "For all" covers each number → one failure makes it false.
- "There exists" needs one number → one success makes it true.
- True case + false case → **sometimes**.
- Reason covering every number → **always** or **never**.
- Changing the group of numbers → can change the verdict.

**Refuted misconceptions**

- ✗ "Many examples prove it." ✓ Examples cover only the numbers tried.
- ✗ "A counterexample is an exception." ✓ It makes the "for all" claim false.
