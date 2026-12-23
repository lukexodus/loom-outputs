## Probability, Conditioning and Independence

### Advance Organizer

**Where you are:** Chapter 0, unit 14. You can already count, divide and work with NumPy arrays. This unit adds the rules for reasoning under uncertainty.

**Refreshers:**

- A fraction such as 30/80 means "30 out of 80".
- From ch00.it06: `axis` picks the direction NumPy adds along, and broadcasting stretches a length-1 dimension to match a longer one.

**The problem solved:** you see a clue (an email contains a link) and want to know how likely something is (the email is spam). The clue changes which cases you should count.

> [!question] Entry Prediction  
> In a pile of emails, 75% of the spam emails contain a link. You pick an email and it contains a link. How likely is it to be spam: 75%, more than 75%, less than 75%, or impossible to say?
>
> Write down your choice and one reason before opening the answer.

> [!check]- Answer & Why  
> **Impossible to say** from that number alone. The 75% describes links *among spam*. The question asks about spam *among emails with links*. To answer it you also need to know how much spam there is and how often other emails contain links.

### Concrete-to-Abstract Model

#### A grounded case: 200 emails

|  | Has link | No link | **Total** |
| --- | --- | --- | --- |
| **Spam** | 30 | 10 | **40** |
| **Not spam** | 50 | 110 | **160** |
| **Total** | **80** | **120** | **200** |

This is a **2×2 count table**: two yes/no questions, and a count for each of the four combinations.

Now run an experiment: pick one of the 200 emails at random, with every email equally likely.

#### Sample space and event

- An **outcome** is one possible result, here one particular email.
- The **sample space** is the set of all possible outcomes, here all 200 emails.
- An **event** is a collection of outcomes from the sample space. Let $S$ be "the email is spam" and $L$ be "the email has a link".
- The **probability** of an event, written $P$, is a number from 0 to 1. When all outcomes are equally likely:

$$
P(A)=\frac{\text{number of outcomes in }A}{\text{number of outcomes in the sample space}}
$$

So $P(S)=40/200=0.2$ and $P(L)=80/200=0.4$.

Two pieces of notation:

- $A\cap B$ means "$A$ **and** $B$ both happen". Its probability is called the **joint probability**: $P(S\cap L)=30/200=0.15$.
- "not $A$" means every outcome outside $A$, so $P(\text{not }A)=1-P(A)$.

**Boundary:** counting outcomes gives probabilities only when the outcomes are equally likely. If some emails were picked more often than others, this formula would be wrong.

#### Conditional probability

Someone tells you the chosen email has a link. The 120 emails without links are now ruled out. Only 80 candidates remain, and 30 of them are spam:

$$
P(S\mid L)=\frac{30}{80}=0.375
$$

Read $\mid$ as "**given that**". This is a **conditional probability**: the probability of one event once you know another happened. Divide the top and bottom by 200 to get the general rule:

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)},\qquad \text{only when }P(B)>0
$$

If $P(B)=0$, the formula asks you to divide by zero. There are no cases of $B$ to look among, so $P(A\mid B)$ is **undefined**. It is not 0.

#### Structural diagram: two paths lead to "link"

```mermaid
flowchart TD
    E["All 200 emails"] -->|"0.2"| S["Spam: 40"]
    E -->|"0.8"| N["Not spam: 160"]
    S -->|"0.75 given spam"| SL["Spam and link: 30"]
    S -->|"0.25 given spam"| SX["Spam, no link: 10"]
    N -->|"0.3125 given not spam"| NL["Not spam and link: 50"]
    N -->|"0.6875 given not spam"| NX["Not spam, no link: 110"]
```

**Invariants** (statements that stay true in any such tree):

1. **Multiply along a path** to get a joint probability: $0.2\times0.75=0.15$.
2. **Add across paths** that end in the same event: $P(L)=0.15+0.25=0.4$.
3. The four end probabilities add to 1.

In symbols, rule 1 is the conditional probability formula rearranged:

$$
P(A\cap B)=P(B\mid A)\,P(A)
$$

#### Bayes' rule: reversing the condition

"$A$ and $B$" is the same event as "$B$ and $A$", so it can be built in either order:

$$
P(A\mid B)\,P(B)=P(A\cap B)=P(B\mid A)\,P(A)
$$

Divide both sides by $P(B)$, which must be above 0. Also take $P(A)>0$ so that $P(B\mid A)$ is defined:

$$
\boxed{P(A\mid B)=\frac{P(B\mid A)\,P(A)}{P(B)}}
$$

This is **Bayes' rule**. It turns "link given spam" into "spam given link". When you don't know $P(B)$ directly, add the two paths (this needs $0<P(A)<1$):

$$
P(B)=P(B\mid A)\,P(A)+P(B\mid \text{not }A)\,P(\text{not }A)
$$

#### Independence

Events $A$ and $B$ are **independent** when

$$
P(A\cap B)=P(A)\,P(B)
$$

If $P(B)>0$, divide both sides by $P(B)$ to get $P(A\mid B)=P(A)$. In words: learning that $B$ happened does not change the probability of $A$.

For spam and links, $P(S)\,P(L)=0.2\times0.4=0.08$, but $P(S\cap L)=0.15$. They are **dependent** (not independent). Assuming independence here would give a joint probability a little over half the true value.

### Worked → Faded Practice + Misconception Repair

#### Worked example: from table to answer, then simulate

**Question:** an email has a link. What is the probability that it is spam?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Start with how common spam is | $P(S)=40/200=0.2$ | Before seeing any clue, this is all you know. |
| 2. Ask how often each group shows the clue | $P(L\mid S)=0.75$, $P(L\mid\text{not }S)=0.3125$ | A clue is informative when the two groups show it at different rates. |
| 3. Find how often the clue appears at all | $P(L)=0.75(0.2)+0.3125(0.8)=0.4$ | A link can arrive by either path, so add both. |
| 4. Keep the spam share of that total | $P(S\mid L)=0.15/0.4=0.375$ | Among all the ways to see a link, this is the fraction that is spam. |

The link raised the probability of spam from 0.2 to 0.375. That is a real increase, but the email is still more likely not to be spam.

#### See both directions in NumPy

```python
import numpy as np

table = np.array([[30, 10],      # spam:     link, no link
                  [50, 110]])    # not spam: link, no link

by_row = table / table.sum(axis=1, keepdims=True)  # divisor shape (2, 1)
by_col = table / table.sum(axis=0, keepdims=True)  # divisor shape (1, 2)

print(by_row[0, 0])   # P(link | spam) = 0.75
print(by_col[0, 0])   # P(spam | link) = 0.375
```

Both lines start from the same 30 emails. `axis=1` divides by the row total (all spam). `axis=0` divides by the column total (all with links). **The condition is whatever total you divide by.**

#### Confirm by simulation

A **simulation** repeats the random experiment many times and measures how often each event occurs.

```python
import numpy as np

def conditional(a, b):
    """Fraction of trials with a, among trials with b. None if b never happened."""
    if b.sum() == 0:
        return None
    return (a & b).sum() / b.sum()

# One True/False entry per email, in matching order
is_spam  = np.array([True]*40 + [False]*160)
has_link = np.array([True]*30 + [False]*10 + [True]*50 + [False]*110)

rng = np.random.default_rng(0)
picks = rng.integers(0, 200, size=100_000)  # email positions 0..199
s = is_spam[picks]                          # look up each picked email
l = has_link[picks]

joint = (s & l).mean()   # & means "and"; mean of True/False = fraction True
assert abs(joint - 0.15) < 0.01
assert abs(conditional(s, l) - 0.375) < 0.01
assert abs(conditional(l, s) - 0.75) < 0.01
```

With this seed, the three results come out near 0.151, 0.376 and 0.751. They are close to the exact values but not equal, because a finite number of random picks wobbles. The simulation is a check on your arithmetic, not a proof.

#### Faded practice: factory parts

A factory has 500 parts. Machine $A$ made 300, of which 12 are defective. Machine $B$ made 200, of which 18 are defective. You pick one part, all equally likely. Let $D$ be "defective".

- **Step 1 (done):** $P(A)=300/500=0.6$.
- **Step 2 (done):** $P(D\mid A)=12/300=0.04$ and $P(D\mid B)=18/200=0.09$.

> [!question] Your steps  
> 3. Find $P(D)$ by adding the two paths.  
> 4. The part is defective. Find $P(A\mid D)$ with Bayes' rule.  
> 5. Are $A$ and $D$ independent? Show the comparison.

> [!check]- Answer & Why  
> 3. $P(D)=0.04(0.6)+0.09(0.4)=0.024+0.036=0.06$. A defect can come from either machine, so both paths count.  
> 4. $P(A\mid D)=0.024/0.06=0.4$. The table check agrees: 12 of the 30 defective parts came from $A$.  
> 5. $P(A\cap D)=0.024$, while $P(A)P(D)=0.6\times0.06=0.036$. They differ, so the events are dependent. Learning that a part is defective lowers the probability of machine $A$ from 0.6 to 0.4.

#### Misconception 1: "$P(A\mid B)$ is the same as $P(B\mid A)$"

**Counterexample:** $P(L\mid S)=0.75$ but $P(S\mid L)=0.375$. The top count (30) is shared, but the bottom counts differ (40 spam emails versus 80 emails with links).

The two are equal only in special cases: when $P(A)=P(B)$, or when $A$ and $B$ never happen together. Both need to be above 0 for the two conditionals to exist.

#### Misconception 2: "Independent means mutually exclusive"

**Mutually exclusive** events cannot both happen: $P(A\cap B)=0$. "Spam" and "not spam" are an example.

Check them for independence: $P(S\cap \text{not }S)=0$, but $P(S)\,P(\text{not }S)=0.2\times0.8=0.16$. They are **strongly dependent**: learning that one happened tells you the other did not.

In general, if $P(A)>0$ and $P(B)>0$, mutually exclusive events cannot be independent, since $0\neq P(A)P(B)$.

#### What independence looks like

Suppose 50 of the 200 emails arrived on a weekend ($W$), and 10 of those 50 are spam. Then $P(S\mid W)=10/50=0.2=P(S)$. Weekend and spam overlap, yet knowing $W$ leaves the probability of spam unchanged.

This is established for these 200 emails by counting. Claiming it for next month's mail would be an assumption that needs its own justification.

### Exit Check (Production & Transfer)

Work these without looking back.

> [!question] 1. Explain the cause  
> A fraud alarm rings for most frauds. Explain why most of its alarms can still be false.

> [!check]- Answer & Why  
> "Rings, given fraud" is measured only among frauds. "Fraud, given rings" is measured among all alarms, including false ones from legitimate payments. If legitimate payments vastly outnumber frauds, even a small false-alarm rate produces more false alarms than true ones. How common fraud is, $P(\text{fraud})$, controls the reversal.

> [!question] 2. Apply it and verify it  
> Of 10,000 payments, 1% are fraud. An alarm rings for 90% of frauds and for 5% of legitimate payments.
>
> - Build the 2×2 count table.
> - Compute the joint probability of fraud and alarm, $P(\text{alarm})$, and $P(\text{fraud}\mid\text{alarm})$.
> - Write a simulation from scratch that confirms $P(\text{fraud}\mid\text{alarm})$.

> [!check]- Answer & Why
>
|  | Alarm | No alarm | Total |
| --- | --- | --- | --- |
| Fraud | 90 | 10 | 100 |
| Legitimate | 495 | 9,405 | 9,900 |
| Total | 585 | 9,415 | 10,000 |
>
> Joint: $90/10000=0.009$. Alarm: $585/10000=0.0585$. So $P(\text{fraud}\mid\text{alarm})=90/585=2/13\approx0.154$.
>
> 
>
```python
import numpy as np

fraud = np.array([True]*100 + [False]*9900)
alarm = np.array([True]*90 + [False]*10 + [True]*495 + [False]*9405)

rng = np.random.default_rng(0)
picks = rng.integers(0, 10_000, size=200_000)
f, a = fraud[picks], alarm[picks]

assert a.sum() > 0   # the condition must have occurred
estimate = (f & a).sum() / a.sum()
assert abs(estimate - 2/13) < 0.015
```
>
> **Why:** about 85% of alarms are false because the 5% rate applies to a group 99 times larger than the fraud group.

> [!question] 3. Find the limits  
> (a) A second alarm also rings falsely on 5% of legitimate payments. A colleague says both ring falsely on $0.05\times0.05=0.25\%$. Is that justified?  
> (b) A third alarm has never rung. What is $P(\text{fraud}\mid\text{third alarm rings})$ in your records?

> [!check]- Answer & Why  
> (a) **Not from this information.** Multiplying assumes the two alarms are independent among legitimate payments. If both react to the same thing, such as a large amount, they tend to ring together. If they are identical, both ring on 5%, which is 20 times the claimed figure. You need the count of legitimate payments where both rang.
>
> (b) **Undefined.** The recorded proportion for the condition is 0, so there are no cases to divide by. Reporting 0 would wrongly say "these alarms are never fraud".

### Retention Anchors

**Core primitives**

- **Sample space:** all possible outcomes. **Event:** a collection of them.
- **Conditional probability:** $P(A\mid B)=P(A\cap B)/P(B)$.
- **Independence:** $P(A\cap B)=P(A)\,P(B)$.
- **Bayes' rule:** $P(A\mid B)=P(B\mid A)\,P(A)/P(B)$.

**Causal edges**

- Knowing $B$ → discard outcomes outside $B$ → the denominator changes.
- Multiply along a path → joint probability. Add paths → total probability of the clue.
- Rare event plus some false alarms → many alarms can be false, even with a high catch rate.

**Boundary conditions**

- $P(B)=0$ → $P(A\mid B)$ is undefined.
- Counting outcomes needs equally likely outcomes.
- Independence must be shown from counts or argued from how the data arise. Never multiply by default.
- Mutually exclusive events with positive probabilities are never independent.

**Next:** Random Variables and Distributions, which attaches numbers to outcomes.
