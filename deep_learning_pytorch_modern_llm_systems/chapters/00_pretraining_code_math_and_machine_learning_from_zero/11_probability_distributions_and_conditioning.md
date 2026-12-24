## Probability Distributions and Conditioning

### Advance Organizer

A **large language model (LLM)** is a program that generates text by repeatedly answering one question: *given the words so far, how likely is each possible next word?* This unit gives you the arithmetic behind that question, using nothing but counting and fractions.

You will learn four ideas:

| Idea | Question it answers |
| --- | --- |
| Discrete distribution | How likely is each item on a list of possibilities? |
| Conditional probability and independence | Does knowing one thing change the odds of another? |
| Chain rule of probability | How likely is a whole phrase, built word by word? |
| Expectation | What is the long-run average of a number that varies? |

**Refresher (ch00.it05):** $\sum_i x_i$ means "add up $x_i$ for every index $i$", and a mean is that sum divided by the number of items.

One simplification holds throughout: we treat one word as one unit of text. Real LLMs use **tokens**, which can be whole words or pieces of words.

---

> [!question] Entry Prediction  
> Commit to an answer before reading on.
>
> 1. Is "the fraction of *the* phrases whose next word is *cat*" the same number as "the fraction of *cat* phrases that start with *the*"?
> 2. Out of 10 replies, 6 are 1 word long, 1 is 2 words long, and 3 are 10 words long. What is the average length? Does any reply have that length?

> [!check]- Answer & Why
>
> 1. **Not in general.** Both count the same overlap (*the cat*), but they divide by different totals: all *the* phrases versus all *cat* phrases.
> 2. **3.8 words, and no reply has that length.** $(6\cdot1 + 1\cdot2 + 3\cdot10)/10 = 3.8$. An average is a balance point of the numbers, so it need not be one of them.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete pile of phrases

Here is our entire **corpus** (a collection of text): 20 phrases, each 3 words long.

| Phrase | Count | Phrase | Count |
| --- | --- | --- | --- |
| the cat sat | 4 | a cat sat | 1 |
| the cat ran | 2 | a cat ran | 1 |
| the dog sat | 1 | a dog sat | 2 |
| the dog ran | 3 | a dog ran | 6 |

The experiment is: **pick one of the 20 phrases at random, each equally likely.**

- An **outcome** is one possible result, such as getting *the cat sat*.
- An **event** is a set of outcomes you care about, such as "the first word is *the*".
- The **probability** of an event, written $P(\text{event})$, is here the matching count divided by 20.

A **discrete distribution** is a list of separate outcomes, each with a probability, where:

1. every probability is between 0 and 1, and
2. all the probabilities add to exactly 1.

The 8 phrases with their counts divided by 20 form a discrete distribution.

#### Step 2: The count table

Ignore the third word for now and tally only the first two.

| Count | second = cat | second = dog | **Row total** |
| --- | --- | --- | --- |
| **first = the** | 6 | 4 | **10** |
| **first = a** | 2 | 8 | **10** |
| **Column total** | **8** | **12** | **20** |

Two kinds of probability are visible here:

- A **joint** probability is the chance that two things are both true. It uses an inner cell: $P(\text{the}, \text{cat}) = 6/20 = 0.3$. The comma means "and".
- A **marginal** probability is the chance of one thing, ignoring the other. It uses a total written in the margin: $P(\text{the}) = 10/20 = 0.5$.

A marginal is a sum of joints:

$$
P(\text{the}) = P(\text{the},\text{cat}) + P(\text{the},\text{dog}) = 0.3 + 0.2 = 0.5
$$

Here and below, *the* and *a* refer to the first word, and *cat* and *dog* to the second.

#### Step 3: Conditioning means shrinking the world

**Worked Example 1.** You are told the first word is *the*. How likely is *cat* to come second?

| Step | Action | Why |
| --- | --- | --- |
| 1 | Keep only the *the* row: 10 phrases | The *a* phrases are now ruled out |
| 2 | Count *cat* inside that row: 6 | Only surviving phrases can match |
| 3 | Divide: $6/10 = 0.6$ | The row is the new whole, so it must total 1 |

This is a **conditional probability**, written $P(\text{cat} \mid \text{the})$ and read "probability of *cat* **given** *the*". The thing after the bar is what you already know.

Dividing the top and bottom by 20 gives the same answer using probabilities:

$$
P(\text{cat}\mid\text{the}) = \frac{6/20}{10/20} = \frac{P(\text{the},\text{cat})}{P(\text{the})} = \frac{0.3}{0.5} = 0.6
$$

The other entry in that row is $P(\text{dog}\mid\text{the}) = 4/10 = 0.4$. Since $0.6 + 0.4 = 1$, a conditional probability table row is itself a distribution.

#### Step 4: Building a phrase one word at a time

The same corpus drawn as a tree. Each branch is labeled with the probability of that word **given the path so far**.

```mermaid
flowchart LR
    S(["start"]) -->|"the 10/20"| T["the"]
    S -->|"a 10/20"| A["a"]
    T -->|"cat 6/10"| TC["the cat"]
    T -->|"dog 4/10"| TD["the dog"]
    A -->|"cat 2/10"| AC["a cat"]
    A -->|"dog 8/10"| AD["a dog"]
    TC -->|"sat 4/6"| L1["the cat sat = 0.20"]
    TC -->|"ran 2/6"| L2["the cat ran = 0.10"]
    TD -->|"sat 1/4"| L3["the dog sat = 0.05"]
    TD -->|"ran 3/4"| L4["the dog ran = 0.15"]
    AC -->|"sat 1/2"| L5["a cat sat = 0.05"]
    AC -->|"ran 1/2"| L6["a cat ran = 0.05"]
    AD -->|"sat 2/8"| L7["a dog sat = 0.10"]
    AD -->|"ran 6/8"| L8["a dog ran = 0.30"]
```

**Worked Example 2.** Find $P(\text{the cat sat})$ by walking one path.

| Step | Factor | Value | Why this factor |
| --- | --- | --- | --- |
| 1 | $P(\text{the})$ | $10/20$ | Nothing is known yet |
| 2 | $P(\text{cat}\mid\text{the})$ | $6/10$ | We now know word 1 |
| 3 | $P(\text{sat}\mid\text{the},\text{cat})$ | $4/6$ | We now know words 1 and 2 |

$$
\frac{10}{20}\cdot\frac{6}{10}\cdot\frac{4}{6} = \frac{4}{20} = 0.2
$$

This matches the direct count of 4 phrases out of 20. The method is the **chain rule of probability**.

> [!question] Faded Example 1  
> Factor $P(\text{a dog ran})$. The first factor is done for you.
>
> $P(\text{a}) = 10/20$, then $P(\_\_\mid\_\_) = \_\_$, then $P(\_\_\mid\_\_,\_\_) = \_\_$. Multiply, then check against the raw count.

> [!check]- Answer & Why
>
> $$
> P(\text{a})\cdot P(\text{dog}\mid\text{a})\cdot P(\text{ran}\mid\text{a},\text{dog}) = \frac{10}{20}\cdot\frac{8}{10}\cdot\frac{6}{8} = \frac{6}{20} = 0.3
> $$
>
> **Why:** each denominator is the number of phrases that survived the earlier words: first all 20, then the 10 starting with *a*, then the 8 starting with *a dog*. The raw count of *a dog ran* is 6, so the check passes.

#### Step 5: Expectation, a weighted average

Words cannot be averaged, but numbers attached to outcomes can. A **random variable** is a rule that gives each outcome a number (a function, in the input-output sense you know).

**Worked Example 3.** Let $X$ be the length of a reply, using the 10 replies from the Entry Prediction.

| Value $x$ | Count | $P(X=x)$ | $x \cdot P(X=x)$ |
| --- | --- | --- | --- |
| 1 | 6 | 0.6 | 0.6 |
| 2 | 1 | 0.1 | 0.2 |
| 10 | 3 | 0.3 | 3.0 |
| **Total** | 10 | 1.0 | **3.8** |

The **expectation** (or expected value), written $E[X]$, multiplies each value by its probability and adds:

$$
E[X] = \sum_x x \cdot P(X = x)
$$

**Why this is the familiar mean:** adding all 10 lengths one by one means adding 1 six times, 2 once, and 10 three times. Dividing by 10 turns those repeat counts into the probabilities.

> [!question] Faded Example 2  
> Suppose the counts change to: 5 replies of 1 word, 3 of 2 words, 2 of 10 words. Complete: $E[X] = 1\cdot\_\_ + 2\cdot\_\_ + 10\cdot\_\_ = \_\_$

> [!check]- Answer & Why  
> $E[X] = 1(0.5) + 2(0.3) + 10(0.2) = 3.1$.
>
> **Why:** the values stayed the same but their weights moved. Less weight on the value 10 pulls the average down.

#### Step 6: The abstract rules

| Rule | Formula | Condition |
| --- | --- | --- |
| Distribution | $0 \le P(x) \le 1$ and $\sum_x P(x) = 1$ | Outcomes do not overlap and none is missing |
| Marginal | $P(x) = \sum_y P(x,y)$ | $y$ runs over every possibility |
| Conditional | $P(A\mid B) = \dfrac{P(A,B)}{P(B)}$ | $P(B) > 0$ |
| Independence | $P(A,B) = P(A)\,P(B)$ | This equation is the definition |
| Chain rule | $P(w_1,w_2,w_3) = P(w_1)\,P(w_2\mid w_1)\,P(w_3\mid w_1,w_2)$ | Every "given" part has probability above 0 |
| Expectation | $E[X] = \sum_x x\,P(X=x)$ | $X$ is a number |

Two events are **independent** when knowing one does not change the probability of the other: $P(A\mid B) = P(A)$, when $P(B)>0$.

#### Run it

A Python **dictionary** is a lookup table that stores a value under each key. Here the key is a phrase and the value is its count. `counts.items()` hands the loop one key and value at a time.

```python
import math

counts = {
    ("the", "cat", "sat"): 4, ("the", "cat", "ran"): 2,
    ("the", "dog", "sat"): 1, ("the", "dog", "ran"): 3,
    ("a",   "cat", "sat"): 1, ("a",   "cat", "ran"): 1,
    ("a",   "dog", "sat"): 2, ("a",   "dog", "ran"): 6,
}

def count(first=None, second=None, third=None):
    """Add up phrases matching the words given. None means 'any word'."""
    total = 0
    for (w1, w2, w3), n in counts.items():
        if first in (None, w1) and second in (None, w2) and third in (None, w3):
            total += n
    return total

p1 = count("the") / count()
p2 = count("the", "cat") / count("the")
p3 = count("the", "cat", "sat") / count("the", "cat")
p_phrase = p1 * p2 * p3
print(p1, p2, p3, p_phrase)

assert count() == 20
assert math.isclose(p_phrase, count("the", "cat", "sat") / count())
assert math.isclose(count("the", "cat") / count(second="cat"), 0.75)
```

It prints `0.5 0.6 0.6666666666666666 0.19999999999999998`. The last value is 0.2 with floating-point rounding, which is why the test uses `math.isclose` instead of `==`.

---

### First-Principles Mechanism & Misconceptions

#### Why conditioning divides

Learning that $B$ happened removes every outcome outside $B$. The survivors keep their proportions to one another, but their probabilities now add to only $P(B)$. Dividing by $P(B)$ rescales them to add to 1 again.

#### Why the chain rule works

Write each factor as a fraction of counts, and the middle counts cancel:

$$
\frac{n(\text{the})}{20}\cdot\frac{n(\text{the cat})}{n(\text{the})}\cdot\frac{n(\text{the cat sat})}{n(\text{the cat})} = \frac{n(\text{the cat sat})}{20}
$$

No independence is assumed. This is also **not** the chain rule from calculus: that one differentiates composed functions, while this one factors a joint probability. They share only a name.

#### Misconception 1: "$P(A\mid B)$ equals $P(B\mid A)$"

> [!question] Predict  
> Using the count table, is $P(\text{the}\mid\text{cat})$ equal to $P(\text{cat}\mid\text{the}) = 0.6$?

> [!check]- Answer & Why  
> **Refute:** $P(\text{the}\mid\text{cat}) = 6/8 = 0.75$, not 0.6.
>
> **Why:** the top of both fractions is the same 6 phrases. The bottoms differ: the *cat* **column** has 8 phrases, while the *the* **row** has 10.
>
> **Repair:** say the denominator aloud: "out of all the ___ phrases". The word after the bar fills the blank. The two directions are linked by the joint:
>
> $$
> P(A\mid B)\,P(B) = P(A,B) = P(B\mid A)\,P(A)
> $$
>
> So when $P(A,B)>0$, they are equal only if $P(A) = P(B)$.

#### Misconception 2: "The expected value is the most likely outcome"

> [!question] Predict  
> In Worked Example 3, $E[X] = 3.8$. What length should you bet on for a single reply?

> [!check]- Answer & Why  
> **Refute:** bet on **1**, which has probability 0.6. A length of 3.8 has probability 0.
>
> **Why:** the expectation weighs *how far out* each value is as well as how often it occurs. The 3 long replies contribute 3.0 of the 3.8.
>
> **Repair:** "most likely" asks which single value has the biggest probability. "Expected" asks for the long-run average per reply. They can coincide, but nothing forces them to.

#### Boundary conditions: where this breaks

**Unseen events get probability zero.** The phrase *the cat slept* never appears, so counting gives $P = 0/20 = 0$. That means "not in this corpus", which is different from "impossible in English". One zero factor also makes the whole chain-rule product zero.

**Conditioning on an unseen event is undefined.** For $P(\text{sat}\mid\text{a},\text{cow})$, the count of *a cow* is 0, so you would compute $0/0$. Python raises `ZeroDivisionError`.

**Long products underflow.** Multiplying thousands of numbers below 1 can round to 0.0 on a computer. Since log turns products into sums, programs add log probabilities instead:

$$
\ln(0.5) + \ln(0.6) + \ln(4/6) \approx -0.693 - 0.511 - 0.405 = -1.609 \approx \ln(0.2)
$$

This does not rescue a true zero, because $\ln 0$ is not a finite number.

---

### Contrasting Cases

#### Cases A and B: same margins, different dependence

| **A: dependent** | cat | dog | total |
| --- | --- | --- | --- |
| the | 6 | 4 | 10 |
| a | 2 | 8 | 10 |
| total | 8 | 12 | 20 |

| **B: independent** | cat | dog | total |
| --- | --- | --- | --- |
| the | 4 | 6 | 10 |
| a | 4 | 6 | 10 |
| total | 8 | 12 | 20 |

| Check | A | B |
| --- | --- | --- |
| $P(\text{cat})$ | 0.4 | 0.4 |
| $P(\text{cat}\mid\text{the})$ | 0.6 | 0.4 |
| $P(\text{cat}\mid\text{a})$ | 0.2 | 0.4 |
| $P(\text{the},\text{cat})$ vs $P(\text{the})P(\text{cat}) = 0.2$ | 0.3, differs | 0.2, matches |

The margins are identical, so **margins alone cannot tell you the joint**. In B, all four cells equal the product of their margins.

Pretending that language is like B is costly. In our corpus, $P(\text{third} = \text{sat}) = 8/20$, so multiplying three marginals gives $0.5 \times 0.4 \times 0.4 = 0.08$ for *the cat sat*. The true value is 0.2.

#### Case C: a lopsided pair of conditionals

Here are 1,000 pairs of neighboring words from a different invented corpus.

| Count | next = York | next ≠ York | total |
| --- | --- | --- | --- |
| first = New | 30 | 70 | 100 |
| first ≠ New | 2 | 898 | 900 |
| total | 32 | 968 | 1000 |

$P(\text{York}\mid\text{New}) = 30/100 = 0.30$, but $P(\text{New}\mid\text{York}) = 30/32 \approx 0.94$. Many words can follow *New*, while few words come before *York*.

#### Non-example: adding across different conditions

From table A, $P(\text{cat}\mid\text{the}) + P(\text{cat}\mid\text{a}) = 0.6 + 0.2 = 0.8$.

This is **not** a distribution, and the 0.8 is not the probability of *cat*. Each term uses a different "whole". To recover $P(\text{cat})$, weight each by how often its condition occurs: $0.6(0.5) + 0.2(0.5) = 0.4$.

---

### Exit Check (Unassisted Production)

Answer on paper or in code before opening any key.

> [!question] 1. Mechanism recall  
> Without looking back, explain why $P(w_1)\,P(w_2\mid w_1)\,P(w_3\mid w_1,w_2)$ equals $P(w_1,w_2,w_3)$. Does it require the words to be independent?

> [!check]- Answer & Why  
> Each factor is a count of survivors divided by the previous count of survivors. The intermediate counts cancel, leaving the count of the full phrase over the total. Independence is **not** required, because each factor conditions on everything before it.

> [!question] 2. Discrimination  
> Using the 20-phrase corpus: among phrases **ending in *ran***, what fraction start with *a*? Write it in $P(\cdot\mid\cdot)$ notation. Then compute the reverse conditional.

> [!check]- Answer & Why
>
> $$
> P(w_1=\text{a}\mid w_3=\text{ran}) = \frac{1+6}{2+3+1+6} = \frac{7}{12}
> $$
>
>
>
> $$
> P(w_3=\text{ran}\mid w_1=\text{a}) = \frac{7}{10}
> $$
>
> **Why:** the same 7 phrases are on top. "Among phrases ending in *ran*" names the condition, so it sets the denominator to 12.

> [!question] 3. Novel transfer: email
>
| Count | contains "free" | no "free" | total |
| --- | --- | --- | --- |
| spam | 18 | 12 | 30 |
| not spam | 7 | 63 | 70 |
| total | 25 | 75 | 100 |
>
> Compute $P(\text{spam},\text{free})$, $P(\text{spam})$, $P(\text{free}\mid\text{spam})$, and $P(\text{spam}\mid\text{free})$. Are "spam" and "contains free" independent?

> [!check]- Answer & Why
>
> - $P(\text{spam},\text{free}) = 18/100 = 0.18$
> - $P(\text{spam}) = 30/100 = 0.30$
> - $P(\text{free}\mid\text{spam}) = 18/30 = 0.60$
> - $P(\text{spam}\mid\text{free}) = 18/25 = 0.72$
>
> **Not independent:** $P(\text{spam})\,P(\text{free}) = 0.30 \times 0.25 = 0.075$, which differs from 0.18. Seeing "free" raises the probability of spam from 0.30 to 0.72.

> [!question] 4. Novel transfer: expectation  
> A search tool returns 0 useful pages with probability 0.5, 1 with probability 0.2, and 4 with probability 0.3. Find the expected number and the most likely number.

> [!check]- Answer & Why  
> $E[X] = 0(0.5) + 1(0.2) + 4(0.3) = 1.4$. The most likely number is **0**.
>
> **Why:** the expectation is the long-run average per search. The most likely value is the one with the largest probability. 1.4 pages can never be returned by a single search.

> [!question] 5. Spiral link (ch00.it05)  
> For the values 2, 2, 2, 5, 5, 9, 9, 9, compute the mean as $\frac{1}{n}\sum_{i=1}^{n} x_i$. Then compute it as $\sum_x x\,P(x)$. Which index runs over what in each sum?

> [!check]- Answer & Why  
> Item by item: $43/8 = 5.375$.
>
> By distinct value: $2\cdot\frac{3}{8} + 5\cdot\frac{2}{8} + 9\cdot\frac{3}{8} = \frac{43}{8}$.
>
> **Why they match:** the first sum runs over the 8 **items** $i$. The second runs over the 3 **distinct values** $x$, after grouping repeated items into weights.

> [!question] 6. Boundary  
> A program counts phrases and reports $P(\text{a dog slept}) = 0$. A teammate says, "So that sentence is impossible." Respond.

> [!check]- Answer & Why  
> The zero only says the phrase is absent from these 20 phrases. *A dog slept* is ordinary English. Raw counting cannot give any probability above zero to something it never saw. Later chapters replace the lookup table with methods that can score unseen phrases.

> [!question] 7. Code production  
> Write `expectation(dist)`, where `dist` is a dictionary mapping each numeric value to its probability. It should reject probabilities that do not add to 1. Add one `assert` self-test. (`dist.values()` gives all the stored probabilities.)

> [!check]- Answer & Why
>
> 
>
```python
import math

def expectation(dist):
    assert math.isclose(sum(dist.values()), 1.0)
    total = 0.0
    for value, prob in dist.items():
        total += value * prob
    return total

assert math.isclose(expectation({1: 0.6, 2: 0.1, 10: 0.3}), 3.8)
```
>
> **Why:** the first check enforces the definition of a distribution. The accumulator is $\sum_x x\,P(x)$ written as a loop. `math.isclose` allows for rounding. This check does not catch negative probabilities, so a stricter version would also test that each one is at least 0.

---

### Retention Anchors

**Primitives**

- Distribution: non-overlapping outcomes with probabilities that add to 1.
- Joint = both (inner cell). Marginal = one, ignoring the other (margin total).
- Conditional = shrink to what you know, then rescale: $P(A\mid B) = P(A,B)/P(B)$.
- Independent: $P(A,B) = P(A)\,P(B)$.
- Expectation: values weighted by their probabilities.

**Causal edges**

- New knowledge removes outcomes → the denominator changes → the probability can change.
- Intermediate counts cancel → a phrase's probability factors word by word.
- Repeated values group into weights → the mean becomes $\sum_x x\,P(x)$.
- Event never counted → probability 0 → the whole product is 0.

**Refuted misconceptions**

- ✗ $P(A\mid B) = P(B\mid A)$ in general. ✓ Same overlap, possibly different denominators.
- ✗ Expected value = most likely value. ✓ It is a weighted average and may never occur.
