## Events, Conditioning and Independence

### Advance Organizer

**Where this fits:** You can already replay random draws with a seed and use the fraction of draws where something happens to estimate how likely it is. This unit adds the next question: **how does that likelihood change once you learn something else?** The next unit, on random variables (numbers produced by chance), builds on it.

**The problem it solves:** "90% of scam emails get flagged" and "90% of flagged emails are scams" sound alike but are different claims. Confusing them leads to badly wrong conclusions from correct numbers.

**Three ideas, in order:**

1. The probability of an event
2. Conditional probability, read from a table of counts
3. Independence

**Two quick refreshers**

- **Replayable randomness:** a seed fixes the sequence of pseudo-random draws, so the same code with the same seed and the same setup gives the same result.
- **Same number, three forms:** $\frac{1}{5} = 0.2 = 20\%$.

**Scope:** here you count exactly from tables and use one simulation to check the counting. Later tools for judging evidence, including p-values and the problem of testing many claims at once, are left for later units. The direction mix-up you fix here is also behind a very common p-value mistake.

---

> [!question] Entry Prediction  
> Out of 1,000 emails, 20 are scams. A filter flags 90% of the scams. It also wrongly flags 10% of the normal emails.
>
> An email has been flagged. What is the chance it is a scam: about **90%**, about **50%**, or about **15%**? Write down your choice and one reason.

> [!check]- Answer & Why  
> **About 15%.** The filter flags 18 scams, but also 98 normal emails. So only 18 of the 116 flagged emails are scams.
>
> The 90% describes what happens **to scams**. The question asks what is inside **the flagged pile**. If you chose 90%, you read the statement in the reverse direction, which is the main trap this unit fixes.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

Picture 1,000 emails printed on cards in a box. You pull out one card, with every card equally likely.

- An **outcome** is one possible result of the draw: here, one particular card. There are 1,000 outcomes.
- An **event** is a yes/no question about the outcome, such as "is it a scam?" The event consists of all outcomes where the answer is yes.
- The **probability** of an event is the fraction of equally likely outcomes that belong to it.

So $P(\text{scam}) = \frac{20}{1000} = 0.02$. Read $P(\ldots)$ as "the probability of".

#### Step 2: Worked example, building the picture

**Move 1. Start with 1,000 emails.**  
*Why:* whole emails are easier to reason about than percentages of percentages.

**Move 2. Split by what the email really is:** 20 scam, 980 normal.  
*Why:* this fixes the size of each group before the filter does anything.

**Move 3. Apply each flag rate to its own group.**  
Scams flagged: $90\% \times 20 = 18$. Normal emails flagged: $10\% \times 980 = 98$.  
*Why:* each percentage is a share of one particular group, not of all 1,000.

```mermaid
flowchart TD
    T["1,000 emails"] --> S["20 scam"]
    T --> N["980 normal"]
    S --> SF["18 scam and flagged"]
    S --> SP["2 scam and passed"]
    N --> NF["98 normal and flagged"]
    N --> NP["882 normal and passed"]
    SF --> F["Flagged pile: 116"]
    NF --> F
```

The flagged pile is fed from **two** sources, and most of it comes from the normal emails.

**Move 4. Record the same counts in a table and add up the totals.** A table of whole-number counts like this is called a **natural-frequency table**.

|  | Flagged | Passed | Total |
| --- | --- | --- | --- |
| **Scam** | 18 | 2 | 20 |
| **Normal** | 98 | 882 | 980 |
| **Total** | 116 | 884 | 1,000 |

*Why:* rows answer "what is it really?" and columns answer "what did the filter do?" Every question below is one cell or total divided by another.

**Move 5. Read three kinds of probability.**

| Question in words | Which emails do you look among? | Calculation |
| --- | --- | --- |
| Chance an email is flagged | all 1,000 | $116/1000 = 0.116$ |
| Chance it is scam **and** flagged | all 1,000 | $18/1000 = 0.018$ |
| Chance it is flagged, **given** it is a scam | only the 20 scams | $18/20 = 0.90$ |
| Chance it is a scam, **given** it is flagged | only the 116 flagged | $18/116 \approx 0.155$ |

**"Given"** means "we already know this, so keep only the outcomes where it is true." This is **conditional probability**, written with a vertical bar:

$$
P(\text{scam} \mid \text{flagged}) = \frac{18}{116} \approx 0.155
$$

The event **after** the bar is what you know. It decides the bottom number of the fraction.

#### Step 3: The general rule

Let $A$ and $B$ stand for any two events.

$$
P(A \mid B) = \frac{\text{count of } (A \text{ and } B)}{\text{count of } B} = \frac{P(A \text{ and } B)}{P(B)}
$$

The second form is the first with both top and bottom divided by the total number of outcomes. The rule needs $P(B) > 0$: you cannot take a share of an empty pile.

Two companion facts:

- $P(\text{not } A) = 1 - P(A)$, because every outcome is either in $A$ or not.
- Every probability lies from 0 (never) to 1 (always).

#### Step 4: Independence

Before you knew anything, $P(\text{scam}) = 0.02$. After learning "flagged", it became about $0.155$, nearly 8 times as large. Knowing $B$ changed the probability of $A$, so these events are **dependent**.

Two events are **independent** when knowing one leaves the probability of the other unchanged:

$$
P(A \mid B) = P(A) \qquad (\text{when } P(B) > 0)
$$

Rearranging the conditional rule gives $P(A \text{ and } B) = P(A \mid B) \times P(B)$. If $P(A \mid B)$ equals $P(A)$, this becomes an equivalent test:

$$
P(A \text{ and } B) = P(A) \times P(B)
$$

In the picture below, each square holds all outcomes, so area is probability. The left column is where $B$ happens. The dark part is where $A$ happens.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" width="100%" role="img" aria-label="Dependent and independent events shown as areas (svg_diagram)">  
 <title>Dependence and independence as area (svg_diagram)</title>  
 <rect x="0" y="0" width="640" height="320" fill="`#ffffff`" />  
 <text x="160" y="28" text-anchor="middle" font-size="16" fill="`#111111`">Dependent (svg_diagram)</text>  
 <text x="480" y="28" text-anchor="middle" font-size="16" fill="`#111111`">Independent</text>  
 <rect x="60" y="70" width="200" height="200" fill="`#e8eef7`" stroke="`#111111`" />  
 <rect x="60" y="120" width="80" height="150" fill="`#2f5d9b`" />  
 <rect x="140" y="220" width="120" height="50" fill="`#2f5d9b`" />  
 <line x1="140" y1="70" x2="140" y2="270" stroke="`#111111`" stroke-width="2" />  
 <text x="100" y="60" text-anchor="middle" font-size="13" fill="`#111111`">B</text>  
 <text x="200" y="60" text-anchor="middle" font-size="13" fill="`#111111`">not B</text>  
 <text x="100" y="200" text-anchor="middle" font-size="13" fill="`#ffffff`">A: 75%</text>  
 <text x="200" y="250" text-anchor="middle" font-size="13" fill="`#ffffff`">A: 25%</text>  
 <text x="160" y="295" text-anchor="middle" font-size="13" fill="`#111111`">Overall A: 45%, but 75% inside B</text>  
 <rect x="380" y="70" width="200" height="200" fill="`#e8eef7`" stroke="`#111111`" />  
 <rect x="380" y="180" width="200" height="90" fill="`#2f5d9b`" />  
 <line x1="460" y1="70" x2="460" y2="270" stroke="`#ffffff`" stroke-width="2" />  
 <line x1="460" y1="70" x2="460" y2="180" stroke="`#111111`" stroke-width="2" />  
 <text x="420" y="60" text-anchor="middle" font-size="13" fill="`#111111`">B</text>  
 <text x="520" y="60" text-anchor="middle" font-size="13" fill="`#111111`">not B</text>  
 <text x="420" y="230" text-anchor="middle" font-size="13" fill="`#ffffff`">A: 45%</text>  
 <text x="520" y="230" text-anchor="middle" font-size="13" fill="`#ffffff`">A: 45%</text>  
 <text x="480" y="295" text-anchor="middle" font-size="13" fill="`#111111`">Overall A: 45%, and 45% inside B</text>  
</svg>

Independence looks like a **level line**: the share of $A$ is the same inside $B$, outside $B$ and overall.

---

#### Faded Example: your turn to finish

An app has 500 users. 200 use dark mode and 300 use light mode. In **each** group, 30% clicked a button.

|  | Clicked | Did not click | Total |
| --- | --- | --- | --- |
| **Dark** | 60 | ? | 200 |
| **Light** | ? | ? | 300 |
| **Total** | ? | ? | 500 |

> [!question] Complete the steps  
> Step 1 is done for you: dark-mode clickers $= 30\% \times 200 = 60$.
>
> 2. Fill the five missing cells.
> 3. Find $P(\text{click})$ and $P(\text{click} \mid \text{dark})$.
> 4. Find $P(\text{dark} \mid \text{click})$ and $P(\text{dark})$.
> 5. Are clicking and dark mode independent? Are the two conditional probabilities equal?

> [!check]- Answer & Why
>
|  | Clicked | Did not click | Total |
| --- | --- | --- | --- |
| **Dark** | 60 | 140 | 200 |
| **Light** | 90 | 210 | 300 |
| **Total** | 150 | 350 | 500 |
>
> - $P(\text{click}) = 150/500 = 0.30$ and $P(\text{click} \mid \text{dark}) = 60/200 = 0.30$.
> - $P(\text{dark} \mid \text{click}) = 60/150 = 0.40$ and $P(\text{dark}) = 200/500 = 0.40$.
>
> **Independent**, because knowing one does not move the probability of the other, in either direction.
>
> The two conditionals are still **not equal** (0.30 and 0.40). Independence says each conditional matches its *own* starting probability. It does not say the two directions match each other.

---

### First-Principles Mechanism & Misconceptions

#### Why conditioning works

Learning that $B$ happened rules out every outcome where $B$ did not happen. The remaining outcomes were equally likely before, and nothing favors one over another now. So you count again **inside the survivors**. Conditioning changes the bottom of the fraction from "everything" to "$B$".

#### Run it: counting versus simulating

The table gives exact answers. This script reaches them another way, by drawing emails many times. Read it and run it. `randrange(1000)` gives a whole number from 0 to 999, and `i < 20` is either `True` or `False`.

```python
import random

random.seed(7)

def draw_email():
    i = random.randrange(1000)      # one of 1000 equally likely emails
    scam = i < 20                   # emails 0 to 19 are scams
    if scam:
        flagged = i < 18            # 18 scams are flagged
    else:
        flagged = i < 118           # emails 20 to 117: 98 flagged normals
    return scam, flagged            # hands back two answers

draws = 100000
n_scam = 0
n_flag = 0
n_both = 0

for k in range(draws):
    scam, flagged = draw_email()
    if scam:
        n_scam = n_scam + 1
    if flagged:
        n_flag = n_flag + 1
    if scam and flagged:
        n_both = n_both + 1

print("P(scam)        ", n_scam / draws)
print("P(flag | scam) ", n_both / n_scam)
print("P(scam | flag) ", n_both / n_flag)
```

> [!question] Predict before running  
> The last two lines have the same top number, `n_both`. Why will they print very different values? Which printed value do you expect to land nearest to what?

> [!check]- Answer & Why  
> They divide by different counts. About 2,000 draws are scams, while about 11,600 are flagged.
>
> Expect values close to **0.02**, **0.90** and **0.155**. They are estimates, so they will not match exactly. The line $P(\text{flag} \mid \text{scam})$ can wobble more than the others because it rests on only about 2,000 relevant draws, not all 100,000.

#### Misconception 1: "$P(A \mid B)$ is the same as $P(B \mid A)$"

> [!question] Predict  
> Nearly every professional basketball player is taller than average. Does it follow that nearly every taller-than-average person is a professional basketball player?

> [!check]- Answer & Why  
> **No.** **Refute:** professional players are a tiny group, while taller-than-average people are a huge one. The overlap is nearly all of the first group and almost none of the second.
>
> **Repair:** say the bottom group aloud. "Among **players**, the share who are tall" differs from "among **tall people**, the share who play."

Both directions share a top number, the overlap. Their bottom numbers differ:

$$
P(A \mid B) = \frac{P(A \text{ and } B)}{P(B)} \qquad P(B \mid A) = \frac{P(A \text{ and } B)}{P(A)}
$$

**Boundary condition:** with both events having probability above 0, the two directions are equal only if $P(A) = P(B)$, or if the events never overlap (both directions are then 0).

#### Misconception 2: "Mutually exclusive events are independent"

**Mutually exclusive** means the two events can never both happen on the same draw.

> [!question] Predict  
> Roll a fair six-sided die once. $A$ = "shows 1" and $B$ = "shows 6". The events do not overlap. Are they independent?

> [!check]- Answer & Why  
> **No.** **Refute:** $P(A) = 1/6$, but $P(A \mid B) = 0$. Once you know the die shows 6, a 1 is impossible.
>
> **Repair:** "separate" is not the same as "unrelated". If two events exclude each other, learning one tells you a great deal about the other.
>
> The product test agrees: $P(A \text{ and } B) = 0$, but $P(A) \times P(B) = 1/36$.

**Boundary condition:** two mutually exclusive events that **both have probability above 0** are never independent.

#### Where these tools stop

- **Counting needs equally likely outcomes.** "Scam or normal" gives two possibilities, but that does not make each 50%.
- **Real counts wobble.** For observed data, two shares will seldom match exactly. A small gap alone does not prove that the underlying events are dependent. Judging the size of a gap needs later tools.
- **Dependence is not cause.** A flag makes "scam" more probable, but flagging an email does not turn it into a scam.
- **Rates belong to their setting.** If scams became more common, $P(\text{scam} \mid \text{flagged})$ would rise even with the same two flag rates.

---

### Contrasting Cases

Draw one card from a standard 52-card deck. It has 4 suits (including hearts) with 13 cards each. Each suit has one Jack, one Queen and one King, called **face cards**. In every case below, $A$ = "King".

| Case | $B$ | $P(A)$ | $P(A \mid B)$ | Can both happen? | Verdict |
| --- | --- | --- | --- | --- | --- |
| 1 | Heart | $4/52 = 1/13$ | $1/13$ | Yes (King of hearts) | **Independent** |
| 2 | Face card | $1/13$ | $4/12 = 1/3$ | Yes (every King) | **Dependent:** $B$ raises $A$ |
| 3 (non-example) | Queen | $1/13$ | $0$ | No | **Exclusive, so dependent** |

**What to notice**

- Cases 1 and 2 both have overlap, yet only case 1 is independent. Overlap alone decides nothing.
- Case 3 has no overlap and is strongly dependent.
- In case 2, $P(\text{King} \mid \text{Face}) = 1/3$, while $P(\text{Face} \mid \text{King}) = 1$.

---

### Exit Check (Unassisted Production)

Close the material above and answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> In your own words, explain what "given $B$" does to a count, and why reversing the direction can change the answer.

> [!check]- Answer & Why  
> "Given $B$" removes all outcomes outside $B$, so $B$'s count becomes the bottom of the fraction. The top is the overlap of $A$ and $B$.
>
> Reversing the direction keeps the same overlap but makes $A$'s count the bottom. If $A$ and $B$ have different sizes and do overlap, the answers differ. An answer that mentions only "the order matters" is incomplete: name the change in the bottom group.

> [!question] 2. Discrimination  
> Roll a fair die once. $A$ = "even". Classify each $B$ as independent of $A$, dependent with overlap, or mutually exclusive with $A$:
>
> (i) $B$ = "4 or less"  
> (ii) $B$ = "greater than 3"  
> (iii) $B$ = "shows 1 or 3"

> [!check]- Answer & Why  
> Start with $P(A) = 3/6 = 1/2$.
>
> - **(i) Independent.** Within {1, 2, 3, 4}, the even results are {2, 4}, so $P(A \mid B) = 1/2$. Nothing changed.
> - **(ii) Dependent with overlap.** Within {4, 5, 6}, the even results are {4, 6}, so $P(A \mid B) = 2/3$.
> - **(iii) Mutually exclusive, hence dependent.** Neither 1 nor 3 is even, so $P(A \mid B) = 0$.

> [!question] 3. Novel transfer  
> A factory checks 2,000 parts, of which 100 are cracked. A scanner beeps for 95% of cracked parts and for 10% of sound parts.
>
> A manager says, "A beeping part is 95% likely to be cracked."
>
> Build the table, test the claim, decide whether "beep" and "cracked" are independent, and state what the evidence does support.

> [!check]- Answer & Why
>
|  | Beep | Quiet | Total |
| --- | --- | --- | --- |
| **Cracked** | 95 | 5 | 100 |
| **Sound** | 190 | 1,710 | 1,900 |
| **Total** | 285 | 1,715 | 2,000 |
>
> $P(\text{cracked} \mid \text{beep}) = 95/285 = 1/3$. The manager quoted $P(\text{beep} \mid \text{cracked}) = 0.95$, the reverse direction.
>
> The events are **dependent**, because $P(\text{cracked}) = 0.05$ but $P(\text{cracked} \mid \text{beep}) \approx 0.33$.
>
> **Supported:** for parts like these, a beep raises the chance of a crack from 5% to about 33%, so beeping parts are worth inspecting. **Not supported:** that a particular beeping part is certainly cracked, or that the same figure holds where cracks are rarer or more common.

> [!question] 4. Derive it  
> $A$ and $B$ are independent, $P(B) = 0.4$ and $P(A \text{ and } B) = 0.1$. Find $P(A)$, $P(A \mid B)$ and $P(A \mid \text{not } B)$.

> [!check]- Answer & Why  
> Independence gives $0.1 = P(A) \times 0.4$, so $P(A) = 0.25$.
>
> $P(A \mid B) = 0.25$, since knowing $B$ changes nothing.
>
> $P(A \mid \text{not } B)$: the part of $A$ outside $B$ is $0.25 - 0.1 = 0.15$, and $P(\text{not } B) = 0.6$. So the answer is $0.15/0.6 = 0.25$. This is the level line from the area picture.

> [!question] 5. Spiral link: randomness you can replay  
> For the email script:
>
> (a) What happens if you run it twice unchanged?  
> (b) What changes if the seed becomes 8?  
> (c) What could go wrong if `draws` were only 50?

> [!check]- Answer & Why  
> **(a)** In the same Python setup, the output repeats exactly, because the seed fixes the sequence of draws.
>
> **(b)** The estimates will generally shift, but the table's exact probabilities stay the same. A new seed changes which emails are drawn, not what is in the box.
>
> **(c)** Only about 1 scam is expected in 50 draws, so $P(\text{flag} \mid \text{scam})$ could be far from 0.90. With no scams at all, `n_scam` is 0 and the script stops with a divide-by-zero error: there is no group to take a share of.

---

### Retention Anchors

**Primitives**

- **Event:** a yes/no question about a chance outcome.
- **Probability by counting:** outcomes in the event ÷ all equally likely outcomes.
- **Conditional probability:** $P(A \mid B)$ = overlap ÷ $B$.
- **Independence:** $P(A \mid B) = P(A)$, or equivalently $P(A \text{ and } B) = P(A) \times P(B)$.

**Causal edges**

- Learn $B$ → discard outcomes outside $B$ → the bottom of the fraction changes.
- Same overlap + different bottom group → the two directions can differ.
- Knowing $B$ moves the probability of $A$ → dependent.
- Rare event + some false alarms → most alarms can be false.

**Refuted**

- ✗ "$P(A \mid B) = P(B \mid A)$." Ask: **among whom?**
- ✗ "No overlap means independent." With both probabilities above 0, no overlap means **dependent**.

**One-line habit:** fill the table, name the bottom group, then compare with the starting probability.
