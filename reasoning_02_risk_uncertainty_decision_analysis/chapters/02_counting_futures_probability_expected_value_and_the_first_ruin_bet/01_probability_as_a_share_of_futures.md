## Probability as a Share of Futures

### Advance Organizer

A risk memo says, "There is a 70% chance the port strike ends before Friday." What exactly is being claimed, and what is it saying about the other possibility?

| You already have | This unit adds | What it lets you do |
| --- | --- | --- |
| "Out of how many?" | A share of possible **futures** | Read a chance as a count |
| Decision trees | Numbers on the chance branches | See how much room each branch gets |
| Known versus contested chances | Where a number comes from | Ask how far to trust it |

**Refreshers.** A proportion is a part out of a whole, such as 7 out of 10. In a decision tree, a square marks a choice we control, a circle marks a chance event we do not control, and each path ends at a leaf showing a consequence.

A **probability** is a number from 0 to 1 (equally, 0% to 100%) that says how likely something is. This unit gives that number a picture you can count.

> [!question] Entry Prediction  
> A forecaster says there is a 70% chance of rain tomorrow. Tomorrow stays dry. Which is it?
>
> - **A.** She was wrong.
> - **B.** She was right.
> - **C.** This one day cannot settle it.
>
> Commit to a letter and one reason before opening the answer.

> [!check]- Answer & Why  
> **C.** "70% chance of rain" also says there is a 30% chance of a dry day. A dry day is something her statement allowed for. It does not prove her number was good either, since someone who said 40% also allowed for a dry day.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Something you can repeat

A bag holds 10 tokens: 7 blue and 3 red. You make a random draw, record the colour, put the token back, shake the bag and draw again. This program imitates that:

```python
import random

tally = 0
for trial in range(1, 10001):
    if random.random() < 0.70:      # counts as "blue"
        tally = tally + 1
    if trial in (10, 100, 1000, 10000):
        print(trial, tally / trial)
```

An illustrative run (yours will differ):

| Draws so far | Blue draws | Share blue |
| --- | --- | --- |
| 10 | 5 | 0.50 |
| 100 | 74 | 0.74 |
| 1,000 | 689 | 0.689 |
| 10,000 | 7,018 | 0.7018 |

Short stretches can land well away from 0.70. As the run gets long, the share settles close to it. That settled share is the **long-run proportion**, the first meaning of probability. It applies when the same setup can be run again and again.

#### Step 2: Something that happens once

The port strike will either end before this Friday or it will not. You cannot rerun this week 10,000 times.

Here the 70% is a **degree of belief**: how strongly the information available now supports the event. To make it concrete, compare it with the bag. Saying "70% the strike ends" means you would be just as willing to bet on the strike ending as on drawing blue from a bag with 70 blue tokens out of 100.

So picture **100 imagined futures**, all consistent with what you know today. In 70 of them the strike has ended by Friday. These futures are a thinking tool, not 100 events that will occur.

#### Step 3: Draw it

Take the rain forecast: 70 of 100 imagined tomorrows are rainy.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" width="520" role="img" aria-label="Grid of 100 futures, 70 with rain and 30 without (svg_diagram)">  
<title>100 futures: 70 with rain, 30 without (svg_diagram)</title>  
<rect width="520" height="300" fill="`#ffffff`" />  
<text x="20" y="26" font-family="sans-serif" font-size="14" fill="`#111111`">100 imagined tomorrows (svg_diagram)</text>  
<rect x="20" y="40" width="240" height="168" fill="`#2b6cb0`" />  
<rect x="20" y="208" width="240" height="72" fill="`#f6ad55`" />  
<path d="M20 40H260M20 64H260M20 88H260M20 112H260M20 136H260M20 160H260M20 184H260M20 208H260M20 232H260M20 256H260M20 280H260M20 40V280M44 40V280M68 40V280M92 40V280M116 40V280M140 40V280M164 40V280M188 40V280M212 40V280M236 40V280M260 40V280" stroke="`#ffffff`" stroke-width="2" fill="none" />  
<text x="280" y="115" font-family="sans-serif" font-size="14" fill="`#111111`">Blue: 70 squares, rain</text>  
<text x="280" y="137" font-family="sans-serif" font-size="14" fill="`#111111`">70 out of 100 = 0.70</text>  
<text x="280" y="240" font-family="sans-serif" font-size="14" fill="`#111111`">Orange: the other 30, no rain</text>  
<text x="280" y="262" font-family="sans-serif" font-size="14" fill="`#111111`">30 out of 100 = 0.30</text>  
</svg>

Every square is coloured once. None is both colours and none is blank. Where a square sits in the grid means nothing; only the count matters.

The same numbers go on the chance branches of a tree. Suppose you are choosing where to hold a school fair:

```mermaid
flowchart LR
    D["Where to hold the fair?"]
    D -->|"outdoors"| C1(("Rain?"))
    D -->|"in the hall"| C2(("Rain?"))
    C1 -->|"rain: 70 of 100"| L1["Soaked stalls"]
    C1 -->|"no rain: 30 of 100"| L2["Big crowd in the sun"]
    C2 -->|"rain: 70 of 100"| L3["Dry but cramped"]
    C2 -->|"no rain: 30 of 100"| L4["Cramped on a fine day"]
```

Your choice changes the consequences. In this tree it does not change the chance of rain.

#### Step 4: The rule

Write $P(A)$ for "the probability of $A$", where $A$ is some event. In 100 futures, $A$ happens in $100 \times P(A)$ of them. Every remaining future is one where $A$ does not happen. This gives the **complement rule**:

$$
P(\text{not } A) = 1 - P(A)
$$

"Not $A$" is called the **complement** of $A$: everything else. For rain, $1 - 0.70 = 0.30$.

| Percent | Decimal | Fraction | Futures with $A$ | Futures with not $A$ |
| --- | --- | --- | --- | --- |
| 70% | 0.70 | 7/10 | 70 of 100 | 30 of 100 |
| 25% | 0.25 | 1/4 | 25 of 100 | 75 of 100 |
| 100% | 1 | 1/1 | 100 of 100 | none |

#### Worked example: a flood wall memo

The memo reads: "There is a 92% chance the flood wall holds."

| Step | Action | Why this step |
| --- | --- | --- |
| 1. Sharpen the event | "No river water gets past the wall between 1 June and 30 November this year" | Each future must be clearly yes or no |
| 2. Count futures with it | 92 of 100 imagined seasons | A share becomes something you can picture |
| 3. Count the rest | $100 - 92 = 8$ | Each season is in one group or the other |
| 4. Open up "the rest" | Water over the top, a breach, a gate left open, causes nobody has listed | "Not holding" covers every way of failing |
| 5. Name the kind of number | A degree of belief about one particular season | It rests on evidence and assumptions you can question |

**Plain reading:** "On current evidence, water gets past the wall in 8 of 100 seasons like the one ahead." The reassuring "92%" and the worrying "8 in 100" are the same claim.

> [!question] Faded Example 1  
> A memo says: "Probability 0.85 that the new payroll system is working for all staff by 1 March."  
> Steps 1 and 2 are done: the event is sharp, and it happens in 85 of 100 futures. Complete steps 3 and 4.

> [!check]- Answer & Why  
> **Step 3:** $100 - 85 = 15$ futures, so the probability is 0.15.
>
> **Step 4:** The 15 include every way of missing the target: a late launch, a launch that pays only some staff, a cancelled project. "It launches a week late" is only one part of the rest.

> [!question] Faded Example 2  
> A memo says: "There is a 0.4% chance this dam fails next year." Choose a suitable number of imagined futures, then count both groups.

> [!check]- Answer & Why  
> Use **1,000** futures: the dam fails in 4 and does not fail in 996.
>
> With 100 futures you would get 0.4 of a future, which is hard to picture and easy to round down to "never". The rule is unchanged: $1 - 0.004 = 0.996$. Only the size of the imagined crowd changes.

### First-Principles Mechanism & Misconceptions

#### Why the rule works

The two branches "$A$" and "not $A$" cover every case exactly once. So their counts must fill all 100 futures, with no overlap and no gap. Knowing one count fixes the other.

This applies to degrees of belief too. If you say 0.70 for rain and 0.50 for no rain, you have described 120 futures out of 100. Beliefs may differ between people, but each person's numbers must fit together.

#### Where care is needed

- **The complement is everything else.** For "the shipment arrives on time", the complement is not just "it arrives late". It may be lost, seized or never sent. Naming only "late" creates a missing branch.
- **The event needs a clear line.** "The project goes well" cannot be counted, because people will disagree about which futures belong.
- **The picture does not improve the evidence.** A grid of 100 squares looks equally crisp for a well-tested die and for a guess about a new technology. With well-founded chances the number can carry weight. Under deep uncertainty, or with model error, the true share may be very different, and you should say so.

#### Misconception: "70% was forecast, it didn't happen, so the forecast was wrong"

> [!question] Predict  
> An analyst writes: "70% chance the strike ends before Friday." The company plans on it. The strike continues. A manager says, "Your forecast was wrong." Do you agree? What would you need to check?

> [!check]- Answer & Why  
> **Not on this evidence alone.** The forecast placed the continuing strike in 30 of 100 futures. Work through the refutation and repair below.

**Refute.** Draw one token from a bag with 70 blue and 30 red, and get red. The bag did not have the wrong contents. You drew one of the 30. A red draw is less likely than a blue one, but far from impossible.

**Repair.** Replace "Did it happen?" with "Was 70 a reasonable share, given the information available at the time?" This keeps decision quality and outcome quality apart. You can challenge the number in two ways:

1. **Check the evidence used then.** If the union had already publicly refused all talks and the analyst missed it, 70% was poorly founded, whatever happened afterwards.
2. **Check many such calls.** Collect many occasions when this analyst said 70%. If those events happened in only about 40 of 100 cases, the numbers are misleading.

One exception: a claim of 100% or 0% leaves no futures for the other result. A single contrary case shows it was wrong.

**The opposite mistake** is reading 70% as "it will happen". That erases 30 futures. The manager should have asked, before Friday, "What do we do if the strike continues?"

### Contrasting Cases

| Statement | What kind of number? | What are the "100"? | What does the other 30 or so mean? |
| --- | --- | --- | --- |
| A fair die shows 1, 2, 3 or 4 with probability 2/3 | Long-run proportion | Many rolls, per hundred | About 33 in 100 rolls show 5 or 6 |
| 0.70 chance a rival launches a competing product this year | Degree of belief | Imagined versions of this year | 30 futures with no launch this year |
| **Non-example:** 70% of residents support a flood levy | Share of people who exist now | Residents, per hundred | 30 residents per hundred do not support it |
| **Non-example:** Sales are forecast to rise 70% | Percentage change (multiplier 1.7) | No count of 100 cases | There is no "30% left over" |

The third row is the tricky one. Counting the rest works for residents, but 70% support is **not** a 70% chance the levy passes. If the support figure is accurate, everyone votes accordingly and a simple majority is enough, passing could be close to certain. Always ask: 70 out of 100 *what*?

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain to a colleague why $P(\text{not } A) = 1 - P(A)$. Use 100 futures.

> [!check]- Answer & Why  
> Each of the 100 futures either has $A$ or does not, never both and never neither. So after counting the futures with $A$, all the others belong to "not $A$". Dividing both counts by 100 gives shares that total 1. The key is that "not $A$" means everything else.

> [!question] 2. Discrimination  
> Which of these is impossible?
>
> - **X.** One analyst: 0.6 that a bill passes this session, 0.4 that it does not.
> - **Y.** One analyst: 0.6 that it passes, 0.3 that it does not.
> - **Z.** One analyst says 0.6 that it passes; another says 0.45.

> [!check]- Answer & Why  
> **Only Y.** It accounts for 90 of 100 futures and leaves 10 where the bill neither passes nor fails to pass, which cannot happen. X fits the complement rule. Z is a disagreement between two people's degrees of belief. They may have different information or judge it differently, and at least one may be poorly founded, but neither contradicts themselves.

> [!question] 3. Novel transfer  
> A hospital memo states: "The backup generator has a 99.2% chance of starting when the power fails." Restate it as counts, say what the complement contains, and judge this: "It failed to start last night, so the memo was false."

> [!check]- Answer & Why  
> In 1,000 imagined power cuts, it starts in **992** and does not start in **8**.
>
> The 8 include every way of not starting: no fuel, a flat battery, a faulty switch, unlisted causes.
>
> One failure does not prove the figure false, because the memo allowed for failure. It is a reason to check the evidence: was the generator tested, fuelled and maintained as the estimate assumed? The hospital should also have a plan for the 8, because the consequence is severe.

> [!question] 4. Spiral link: proportions and percentage change  
> An upgrade cuts the chance of a delay from 0.30 to 0.15. A summary says, "Delay risk is halved, so the chance of being on time has doubled." Is that right?

> [!check]- Answer & Why  
> **No.** The on-time chance is the complement: it moves from $1 - 0.30 = 0.70$ to $1 - 0.15 = 0.85$. As a multiplier that is $0.85 / 0.70 \approx 1.21$, about a 21% rise. Halving one share moves 15 futures across. It does not double the other group.

> [!question] 5. Spiral link: missing branches  
> A tree for a drug application shows "approved: 60 of 100" and "rejected: 25 of 100". What is wrong, and what should you ask?

> [!check]- Answer & Why  
> Only 85 futures are accounted for. $100 - 60 - 25 = 15$ are missing. Ask what happens in them, such as a delayed decision or a request for more data, or whether one of the two numbers is mistaken. Do not quietly fold the 15 into "rejected". Knowing the size of the gap does not tell you what is in it.

### Retention Anchors

**Primitives**

- **Long-run proportion:** the share a repeatable setup settles toward over many runs.
- **Degree of belief:** how strongly current evidence supports an event, pictured as a share of imagined futures.
- **Complement rule:** $P(\text{not } A) = 1 - P(A)$.

**Causal edges**

- Sharp event → every future is clearly yes or no → you can count.
- Every future is in exactly one group → one count fixes the other.
- Vague or narrowed complement → missing branches.
- Weak evidence → shaky number, however tidy the grid.

**Refuted**

- "70% and it didn't happen, so it was wrong." The other 30 futures were part of the claim.
- "70% means it will happen." Plan for the rest.
- "Any 70% is a chance." Ask: 70 out of 100 *what*?

**One-line habit:** When you hear "70%", say "70 futures where it does, 30 where it doesn't," then ask what is in the 30.
