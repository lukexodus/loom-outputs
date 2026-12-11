## Conditional Probability

### Advance Organizer

In **Probability from Counting**, you computed the chance of an event $E$ as favorable outcomes over all outcomes, assuming every outcome in the sample space $S$ is equally likely:

$$
P(E)=\frac{n(E)}{n(S)}
$$

Here $n(E)$ means "the number of outcomes in $E$".

This unit answers the next question: **what happens to a probability when you learn something?** The updated number is called a **conditional probability**: the probability of one event, *given* that another is known to have happened.

| You already have | This unit adds | What it lets you do |
| --- | --- | --- |
| Sample space and events | Conditioning as a smaller sample space | Use new information |
| A fraction of a fraction | Multiplication rule | Chain stages together |
| If and only if | Independence | Test whether information matters |
| Rearranging equations | Bayes' rule | Reverse the direction of a condition |

The next unit attaches numbers to outcomes and keeps using these trees and tables.

> [!question] Entry Prediction  
> A scanner checks floor tiles. Only 1% of tiles are cracked. The scanner **flags** (marks as suspicious) 90% of cracked tiles, but it also flags 10% of good tiles.
>
> A tile has just been flagged. Is the chance that it is cracked closest to **90%**, **50%**, or **10%**? Commit to one and write down your reason.

> [!check]- Answer & Why  
> Closest to **10%**. The exact value is $\frac{1}{12}\approx 8.3\%$.
>
> The 90% describes flags *among cracked tiles*. The question asks about cracked tiles *among flagged ones*. Good tiles are so numerous that their 10% false alarms outnumber the real cracks. You will build this calculation under Bayes' rule below.

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: shrinking the sample space

A group has 50 students. One is picked at random, each equally likely.

|  | Plays drums ($D$) | No drums | Total |
| --- | --- | --- | --- |
| **In band** ($B$) | 3 | 9 | 12 |
| **Not in band** | 1 | 37 | 38 |
| **Total** | 4 | 46 | 50 |

Before you know anything, $P(B)=\frac{12}{50}$.

Now you are told that **the chosen student plays drums**. The 46 non-drummers are no longer possible. Your sample space has shrunk to the 4 students in the drums column, and 3 of them are in band:

$$
P(B\mid D)=\frac{3}{4}
$$

Read $P(B\mid D)$ as "the probability of $B$ **given** $D$". The vertical bar separates the event you are asking about (left) from what you already know (right). It is not division or absolute value.

Reverse it. If you are told the student is in band, you keep only the band **row**:

$$
P(D\mid B)=\frac{3}{12}=\frac{1}{4}
$$

Both fractions count the same 3 students on top. They differ because they are fractions **of different groups**.

#### 2. Abstract: the invariant rule

The symbol $A\cap B$ (the intersection) means "both $A$ and $B$". Among equally likely outcomes:

$$
\begin{aligned}
P(A\mid B)&=\frac{n(A\cap B)}{n(B)} && \text{count only inside } B\\[4pt]
&=\frac{n(A\cap B)/n(S)}{n(B)/n(S)} && \text{multiply by 1, so the value is unchanged}\\[4pt]
&=\frac{P(A\cap B)}{P(B)} && \text{probability from counting}
\end{aligned}
$$

The last line is also used as the **definition** when outcomes are not equally likely:

$$
\boxed{P(A\mid B)=\frac{P(A\cap B)}{P(B)},\qquad P(B)>0}
$$

The condition $P(B)>0$ prevents division by zero. In the counting picture, you cannot take a fraction of an empty group.

#### 3. The multiplication rule

Multiply both sides of the definition by $P(B)$:

$$
P(A\cap B)=P(B)\,P(A\mid B)
$$

Swapping the names of the two events gives a second route, provided $P(A)>0$:

$$
P(A\cap B)=P(A)\,P(B\mid A)
$$

This is the **multiplication rule**. In words: take the fraction of the time the first thing happens, then take the fraction *of that* in which the second also happens.

#### Worked example: a tree

A bag holds 3 red and 2 blue marbles. You draw two at random, one after the other, **without replacement** (the first marble stays out).

A **tree diagram** shows one split per stage. Each branch after the first carries a *conditional* probability.

```mermaid
flowchart LR
    S(["Start: 3 red, 2 blue"]) -->|"3/5"| R1["1st red"]
    S -->|"2/5"| B1["1st blue"]
    R1 -->|"2/4"| RR["red then red = 6/20"]
    R1 -->|"2/4"| RB["red then blue = 6/20"]
    B1 -->|"3/4"| BR["blue then red = 6/20"]
    B1 -->|"1/4"| BB["blue then blue = 2/20"]
```

Let $R_1$ be "first is red" and $R_2$ be "second is red".

**Step 1: both red.** Multiply along one path.

$$
P(R_1\cap R_2)=P(R_1)\,P(R_2\mid R_1)=\frac35\cdot\frac24=\frac{3}{10}
$$

*Why:* after one red leaves, 2 of the remaining 4 marbles are red.

**Step 2: second red.** Add the two paths that end in red.

$$
P(R_2)=\frac{6}{20}+\frac{6}{20}=\frac35
$$

*Why:* the paths cannot both happen, so the addition rule has no overlap to subtract.

**Step 3: first red, given second red.**

$$
P(R_1\mid R_2)=\frac{P(R_1\cap R_2)}{P(R_2)}=\frac{3/10}{3/5}=\frac12
$$

*Why:* keep only the outcomes where the second is red, then ask what share of them started red. A later draw cannot *cause* an earlier one, but it can still give **information** about it.

**Check by counting:** $\dfrac{\binom32}{\binom52}=\dfrac{3}{10}$, which matches Step 1.

> [!question] Faded Example 1  
> A bag holds 4 green and 2 yellow marbles. Draw two without replacement. Let $G_1$ and $G_2$ mean "first green" and "second green". Fill each blank and give a reason.
>
> 1. $P(G_1\cap G_2)=\frac46\cdot\underline{\quad}=\underline{\quad}$
> 2. $P(G_2)=P(G_1\cap G_2)+\frac26\cdot\underline{\quad}=\underline{\quad}$
> 3. $P(G_1\mid G_2)=\underline{\quad}$

> [!check]- Answer & Why
>
> 1. $\frac46\cdot\frac35=\frac25$. After a green is removed, 3 of 5 marbles are green.
> 2. $\frac25+\frac26\cdot\frac45=\frac25+\frac4{15}=\frac23$. The second marble can be green after a green *or* after a yellow, and these cases do not overlap.
> 3. $\dfrac{2/5}{2/3}=\dfrac35$. Divide the "both" probability by the probability of what you were told.

#### 4. Independence: information that changes nothing

Events $A$ and $B$ are **independent** when

$$
\boxed{P(A\cap B)=P(A)\,P(B)}
$$

When $P(B)>0$, this is true **if and only if** $P(A\mid B)=P(A)$. Both directions need a proof:

| Direction | Chain | Reason |
| --- | --- | --- |
| Product rule $\Rightarrow$ no change | $P(A\mid B)=\dfrac{P(A)P(B)}{P(B)}=P(A)$ | Substitute, then cancel the nonzero factor $P(B)$ |
| No change $\Rightarrow$ product rule | $P(A\cap B)=P(B)P(A\mid B)=P(B)P(A)$ | Multiplication rule, then substitute |

**Worked example.** Draw one card from a standard deck (52 cards, 4 suits of 13, one ace in each suit). Let $A$ be "ace" and $H$ be "heart".

- $P(A)=\frac{4}{52}=\frac1{13}$, since there are 4 aces.
- $P(H)=\frac{13}{52}=\frac14$, since there are 13 hearts.
- $P(A\cap H)=\frac1{52}$, since only one card is the ace of hearts.
- $\frac1{13}\cdot\frac14=\frac1{52}$, so the events are **independent**. Learning "heart" leaves the chance of an ace at $\frac1{13}$.

> [!question] Faded Example 2  
> From the same deck, let $F$ be "face card" (jack, queen, or king; 3 per suit) and $R$ be "red card" (26 cards). Find $P(F)$, $P(F\mid R)$, and decide whether they are independent.

> [!check]- Answer & Why  
> $P(F)=\frac{12}{52}=\frac3{13}$. Among the 26 red cards, 6 are face cards, so $P(F\mid R)=\frac6{26}=\frac3{13}$.
>
> The two values are equal, so $F$ and $R$ are **independent**. Red cards contain the same *proportion* of face cards as the whole deck, even though the events overlap.

#### 5. Bayes' rule: reversing the condition

You often know $P(B\mid A)$ but want $P(A\mid B)$. Assume $P(A)>0$ and $P(B)>0$.

$$
\begin{aligned}
P(B)\,P(A\mid B)&=P(A)\,P(B\mid A) && \text{both equal } P(A\cap B)\\[4pt]
P(A\mid B)&=\frac{P(B\mid A)\,P(A)}{P(B)} && \text{divide both sides by } P(B)\ne0
\end{aligned}
$$

The second line is **Bayes' rule**.

Often $P(B)$ is not handed to you. Write $A^c$ for "not $A$" (the complement). $B$ happens either with $A$ or without it, so add those two non-overlapping paths (here $0<P(A)<1$):

$$
P(B)=P(B\mid A)\,P(A)+P(B\mid A^c)\,P(A^c)
$$

#### Worked example: the scanner

The **base rate** is how common something is before any test: here, 1% of tiles are cracked. Picture 1000 tiles split in exactly the stated proportions.

|  | Flagged | Not flagged | Total |
| --- | --- | --- | --- |
| **Cracked** | 9 | 1 | 10 |
| **Good** | 99 | 891 | 990 |
| **Total** | 108 | 892 | 1000 |

- 10 cracked tiles, because 1% of 1000 is 10.
- 9 of those are flagged, because 90% of 10 is 9.
- 99 good tiles are flagged, because 10% of 990 is 99.
- Keep only the flagged column: $\dfrac{9}{108}=\dfrac1{12}$.

Bayes' rule gives the same result, with $C$ for cracked and $F$ for flagged:

$$
P(C\mid F)=\frac{(0.9)(0.01)}{(0.9)(0.01)+(0.1)(0.99)}=\frac{0.009}{0.108}=\frac1{12}
$$

> [!question] Faded Example 3  
> Keep the same scanner, but use a batch where **10%** of tiles are cracked. For 1000 tiles, find the flagged cracked count, the flagged good count, and $P(C\mid F)$.

> [!check]- Answer & Why  
> There are 100 cracked tiles, so 90 are flagged. There are 900 good tiles, so 90 are flagged. Therefore $P(C\mid F)=\frac{90}{90+90}=\frac12$.
>
> The scanner did not change; the base rate did. $P(F\mid C)$ is still 0.9, while $P(C\mid F)$ rose from $\frac1{12}$ to $\frac12$.

### First-Principles Mechanism & Misconceptions

**Why conditioning divides.** Learning $B$ removes every outcome outside $B$. The surviving probabilities keep their relative sizes, but their total is only $P(B)$. Dividing by $P(B)$ rescales that total to 1:

$$
P(B\mid B)=\frac{P(B)}{P(B)}=1
$$

**Boundary conditions:**

- If $P(B)=0$, the formula above does not define $P(A\mid B)$.
- With the condition held fixed, the complement rule works: $P(A^c\mid B)=1-P(A\mid B)$.
- Changing the condition is different. In the band table, $1-P(B\mid D)=\frac14$, but $P(B\mid D^c)=\frac{9}{46}$.

#### Misconception 1: "$P(A\mid B)=P(B\mid A)$"

> [!question] Predict  
> Is $P(\text{has four legs}\mid\text{is a dog})$ equal to $P(\text{is a dog}\mid\text{has four legs})$? Explain using denominators.

> [!check]- Answer & Why  
> **No.** The first is a fraction of all dogs, and it is close to 1. The second is a fraction of all four-legged animals, many of which are not dogs.

**Refute.** The scanner gives $P(F\mid C)=0.9$ and $P(C\mid F)=\frac1{12}$.

**Repair.** The numerators match, but the denominators are $P(A)$ and $P(B)$. Let $x=P(A\cap B)$, with both denominators positive:

$$
\begin{aligned}
\frac{x}{P(B)}&=\frac{x}{P(A)} && \text{suppose the two are equal}\\
x\,P(A)&=x\,P(B) && \text{multiply both sides by } P(A)P(B)\ne0\\
x\,\big(P(A)-P(B)\big)&=0 && \text{subtract, then factor}\\
x=0\ \text{ or }\ P(A)&=P(B) && \text{zero product property}
\end{aligned}
$$

Every step is reversible, so the two directions are equal **exactly** in those two cases. Before computing, say the denominator aloud: "among the ___".

#### Misconception 2: "Mutually exclusive events are independent"

**Mutually exclusive** events cannot both happen: they share no outcomes.

> [!question] Predict  
> Roll one fair die. "Roll a 2" and "roll a 5" cannot both happen. If you learn the roll was a 5, does the probability of a 2 stay the same?

> [!check]- Answer & Why  
> **No.** It drops from $\frac16$ to $0$. The information changes the probability as much as it possibly can downward, so the events are dependent.

**Refute.** $P(\text{2 and 5})=0$, but $P(2)\,P(5)=\frac1{36}$.

**Repair.** "Exclusive" is about **overlap**: is $A\cap B$ empty? "Independent" is about **proportion**: is the share of $A$ inside $B$ the same as its share overall?

If $P(A)>0$ and $P(B)>0$, exclusive events are *never* independent, because $0\ne P(A)P(B)$. The only exception involves an event of probability 0, where both sides of the product rule are 0.

### Contrasting Cases

Roll one fair die and keep $A=\{2,4,6\}$ (even). Only the second event changes.

|  | Case 1 | Case 2 | Non-example of independence |
| --- | --- | --- | --- |
| Event $B$ | $\{1,2,3,4\}$ | $\{1,2,3\}$ | $\{1,3\}$ |
| $A\cap B$ | $\{2,4\}$ | $\{2\}$ | none |
| $P(A\mid B)$ | $\frac12$ | $\frac13$ | $0$ |
| $P(A)$ | $\frac12$ | $\frac12$ | $\frac12$ |
| $P(B\mid A)$ | $\frac23$ | $\frac13$ | $0$ |
| Verdict | Independent | Dependent, overlapping | Dependent, mutually exclusive |

Notice two things:

- **Case 1:** the events are independent, yet $P(A\mid B)\ne P(B\mid A)$. Independence says $P(A\mid B)=P(A)$, which is a different statement.
- **Case 2:** the two directions agree only because $P(A)=P(B)=\frac12$.

**Drawing with or without replacement** gives another contrast. With 3 red and 2 blue marbles, putting the first one back gives $P(R_2\mid R_1)=\frac35=P(R_2)$, so the draws are independent. Keeping it out gives $\frac12\ne\frac35$, so they are dependent.

### Exit Check (Unassisted Production)

Close the material above. Write a reason beside each line.

> [!question] 1. Mechanism recall  
> Explain why $P(B)$ is the denominator of $P(A\mid B)$. Then derive Bayes' rule from that definition.

> [!check]- Answer & Why  
> Once $B$ is known, only outcomes in $B$ remain, so $B$ is the new whole. Dividing by $P(B)$ makes that whole equal to 1.
>
> By definition, $P(A\mid B)=\frac{P(A\cap B)}{P(B)}$ and $P(B\mid A)=\frac{P(A\cap B)}{P(A)}$. Rearranging the second gives $P(A\cap B)=P(B\mid A)P(A)$. Substitute into the first:
>
> $$
> P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)},\qquad P(A),P(B)>0
> $$

> [!question] 2. Discrimination  
> Roll two fair dice, one first and one second. Let $A$ be "first die is 6", $B$ be "sum is 7", and $C$ be "sum is 12". Classify the pairs $(A,B)$, $(A,C)$, and $(B,C)$ as independent or dependent, and say which are mutually exclusive.

> [!check]- Answer & Why  
> There are 36 equally likely ordered pairs, with $P(A)=\frac16$, $P(B)=\frac6{36}$, and $P(C)=\frac1{36}$.
>
> - $(A,B)$: the overlap is $(6,1)$, with probability $\frac1{36}=\frac16\cdot\frac16$. **Independent**, not exclusive.
> - $(A,C)$: the overlap is $(6,6)$, with probability $\frac1{36}\ne\frac1{216}$. **Dependent**, not exclusive.
> - $(B,C)$: a sum cannot be both 7 and 12. **Exclusive**, therefore **dependent**, since both have positive probability.

> [!question] 3. Rearrange and solve  
> Given $P(A)=0.5$, $P(B)=0.4$, and $P(A\text{ or }B)=0.7$, find $P(A\mid B)$ and $P(B\mid A)$. Are $A$ and $B$ independent?

> [!check]- Answer & Why  
> The addition rule gives $0.7=0.5+0.4-P(A\cap B)$, so $P(A\cap B)=0.2$.
>
> Then $P(A\mid B)=\frac{0.2}{0.4}=0.5$ and $P(B\mid A)=\frac{0.2}{0.5}=0.4$. Since $(0.5)(0.4)=0.2$, the events are **independent**. The two conditionals still differ because $P(A)\ne P(B)$.

> [!question] 4. Novel transfer  
> Machine X makes 60% of a factory's bolts, and 2% of its bolts are defective. Machine Y makes the other 40%, and 5% of its bolts are defective. A randomly chosen bolt is defective. What is the probability it came from Y? Draw a tree or table first.

> [!check]- Answer & Why  
> Let $D$ be "defective". The two paths to $D$ are:
>
> - through X: $(0.6)(0.02)=0.012$
> - through Y: $(0.4)(0.05)=0.020$
>
> So $P(D)=0.032$, and $P(Y\mid D)=\frac{0.020}{0.032}=\frac58$.
>
> Y makes fewer bolts but supplies most of the defects. Note that $P(D\mid Y)=0.05$ answers a different question.

> [!question] 5. Spiral link: implication and converse  
> In a finite collection of equally likely shapes containing squares, non-square rectangles, and triangles, what is $P(\text{rectangle}\mid\text{square})$? Must $P(\text{square}\mid\text{rectangle})$ equal it? What does the contrapositive say in probability form?

> [!check]- Answer & Why  
> $P(\text{rectangle}\mid\text{square})=1$, matching "if square, then rectangle".
>
> The reverse need **not** be 1: the non-square rectangles are counterexamples to the converse.
>
> The contrapositive, "if not a rectangle, then not a square", gives $P(\text{not square}\mid\text{not rectangle})=1$. Every non-rectangle (here, every triangle) is a non-square. The contrapositive preserves the implication; the converse does not.

### Retention Anchors

**Lean primitives**

- **Condition:** $P(A\mid B)=\dfrac{P(A\cap B)}{P(B)}$, with $P(B)>0$.
- **Multiply:** $P(A\cap B)=P(B)\,P(A\mid B)$.
- **Independent:** $P(A\cap B)=P(A)\,P(B)$.
- **Bayes:** $P(A\mid B)=\dfrac{P(B\mid A)\,P(A)}{P(B)}$, with $P(A),P(B)>0$.

**Causal edges**

- Learn $B$ → discard outcomes outside $B$ → divide by $P(B)$.
- Follow a tree path → multiply. Combine separate paths → add.
- Same overlap, different denominator → the two directions can differ.
- Rare condition and common false alarms → a flag may still usually be wrong.

**Refuted misconceptions**

- ✗ $P(A\mid B)=P(B\mid A)$ in general. ✓ Ask "among which group?"
- ✗ Mutually exclusive means independent. ✓ With positive probabilities, exclusive events are dependent.
