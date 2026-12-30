## Painting the Bullseye After Throwing

### Advance Organizer

**Where you are:** Chapter 5, Auditing the Evidence. You already ask of any single result, "Could luck have done this?"

**Two quick refreshers:**

- **Ranges, not points:** a study's result is an estimate with a confidence interval around it, and fewer people means a wider range.
- **Adding versus multiplying:** chances that repeat across independent tries are combined by multiplying, not by adding up percentages.

**Problem this unit solves:** a study finds nothing overall, then announces that the treatment works wonderfully in one particular group. How much should you believe it?

> [!question] Entry Prediction  
> A completely useless supplement is tested separately in 20 different groups of people. A group's result is called a "hit" if its p-value is below 0.05.
>
> How many hits do you expect? What is the chance of **at least one**: about 5%, 64%, or 100%? Commit to both answers before opening.

> [!check]- Answer & Why  
> **One hit on average, and about a 64% chance of at least one.** In a no-effect world, each test still has a 5% chance of looking surprising by luck. Twenty tries at 5% average $20 \times 0.05 = 1$ hit. That average is not a guarantee: some sets of 20 give none, others give two or three.

### Concrete-to-Abstract Model

#### Concrete: the dart thrower

Someone throws darts at a blank wall. Afterwards they find three that landed close together, paint a target around them, and announce, "Look at my aim!"

<!-- tapestry-visual:start id=ch05.it02.v1 -->
![A person paints a bullseye around three clustered darts on a wall while many other darts lie scattered outside it.](Attachments/ch05_it02_v1.jpg)
*The darts came first; the target was drawn to fit them.*
<!-- tapestry-visual:end id=ch05.it02.v1 -->

The picture maps onto research like this:

| On the wall | In a study |
| --- | --- |
| Each dart | Each comparison that was checked |
| A tight cluster | A striking result in one group |
| Painting the target afterwards | Choosing what to headline after seeing the data |
| The ignored darts | All the comparisons that showed nothing |

**Where the analogy breaks:** the painter knows they are cheating, while researchers can do this honestly, simply by getting curious about an odd pattern. Also, a study cluster *might* reflect something real. You find out by painting the target first and throwing again.

#### Representational: count the looks

```mermaid
flowchart TD
    A["One useless treatment"] --> B["Results sliced into 20 groups"]
    B --> C["On average 19 look unremarkable"]
    B --> D["On average 1 crosses the 5% bar by luck"]
    D --> E["Chosen AFTER looking"]
    E --> F["Headline: it works for this group!"]
```

This is **multiple comparisons**: the more separate questions you ask of data, the more chances luck has to produce an impressive-looking answer.

#### Abstract: why the chance is 64%

Assume the 20 tests are **independent**, meaning one test's luck tells you nothing about another's.

- Chance one test stays quiet: $0.95$
- Chance all 20 stay quiet: $0.95^{20} \approx 0.36$
- Chance at least one hits: $1 - 0.36 = 0.64$

| Looks at a useless treatment | Average false hits | Chance of at least one |
| --- | --- | --- |
| 1 | 0.05 | 5% |
| 5 | 0.25 | about 23% |
| 10 | 0.5 | about 40% |
| 20 | 1 | about 64% |
| 40 | 2 | about 87% |

**The invariant (the rule that carries across cases):** a surprising result means less when it was the best of many tries.

**Boundary:** real subgroups often overlap (men, smokers, people over 65), so their tests share luck. The 64% figure then no longer holds exactly. The average of one false hit per 20 no-effect tests still does.

### Worked → Faded Practice + Misconception Repair

#### A real demonstration

A large heart attack trial called ISIS-2 showed that aspirin reduced deaths. Its authors then split patients by astrological birth sign. For Gemini and Libra, aspirin seemed to raise deaths slightly (by 9%, a difference compatible with chance), while for all other signs it appeared to cut them by 28%. [sheu](https://www.sheu.org.uk/content/astrology-aspirin-and-your-heart)

Nobody should withhold aspirin from a Libra. The two signs were also picked out after checking which signs looked least promising, and then lumped together. That is a **subgroup mirage**: a group that appears to respond differently only because of how the data happened to fall and how the group was picked. A mirage can invent a benefit, or hide one. [nature](https://www.nature.com/articles/bjc201179)

#### Worked example (invented numbers)

> **Headline:** "New pill cuts heart attack risk by 44% in left-handed people!"

The trial had 2,000 people on the pill and 2,000 on placebo (a dummy pill), followed for one year.

| Group | Pill: heart attacks | Placebo: heart attacks |
| --- | --- | --- |
| Everyone | 160 of 2,000 (8%) | 160 of 2,000 (8%) |
| Left-handed only | 20 of 400 (5%) | 36 of 400 (9%) |

The left-handed result has $p \approx 0.03$. It was one of 20 subgroups examined.

1. **Start with everyone.** The risks are 8% and 8%. *Why:* this is the main question and uses the most people.
2. **Translate the headline.** The absolute difference is $9 - 5 = 4$ percentage points, and $4 \div 9 \approx 44\%$. *Why:* you need to know what is being claimed in both framings.
3. **Count the looks.** With 20 subgroups, about one false hit is expected. *Why:* finding one is unremarkable even if the pill does nothing.
4. **Ask when the group was chosen.** It was noticed after the results were in. *Why:* reporting one test chosen this way is really reporting the winner of 20.
5. **Check the rest.** Among the other 1,600 people on each side, there were 140 heart attacks on the pill and 124 on placebo. *Why:* the overall tie means the left-handers' apparent gain is offset elsewhere.
6. **Verdict.** This is a lead. Do not quote "1 in 25 left-handers benefits" as established fact. Test it in new left-handed patients.

This is the difference between the two kinds of analysis:

- A **planned analysis** is a question written down, with its reason, before anyone sees the results.
- An **after-the-fact analysis** is a question suggested by the results themselves.

Planned does not mean true, especially if 20 questions were planned. After-the-fact does not mean false. It means the same data cannot both suggest an idea and confirm it.

#### Why surprise deserves a bigger discount

Recall the "99% accurate" test: when the condition is rare, many positives are false. Hunches work the same way.

Suppose, for illustration, that only 20 of every 1,000 surprise subgroup ideas are real, and a study flags 80% of real ones.

| 1,000 surprise ideas | Truly real | Not real | Total |
| --- | --- | --- | --- |
| Flagged as a hit | 16 | 49 | 65 |
| Not flagged | 4 | 931 | 935 |
| Total | 20 | 980 | 1,000 |

Only $16 \div 65$, about **25%**, of the hits are real. A 5% threshold does **not** mean a hit is 95% likely to be true. Small subgroups usually catch real effects less reliably than 80%, which makes this worse.

#### Faded practice

A sleep tablet shows no benefit overall. The team then checks 12 subgroups and reports that vegetarians slept better ($p = 0.04$).

1. Overall result: no benefit detected.
2. Claim: a benefit in vegetarians only.
3. **You:** how many false hits are expected if the tablet does nothing, and what is the chance of at least one? Assume independence.
4. **You:** give a verdict and the next step.

> [!check]- Answer & Why  
> **Step 3:** $12 \times 0.05 = 0.6$ expected false hits. The chance of at least one is $1 - 0.95^{12} \approx 1 - 0.54 = 46\%$. Luck alone produces something to headline nearly half the time.
>
> **Step 4:** treat it as a lead. The group was singled out after looking. Run a new study in vegetarians, with that question and its measure of sleep written down beforehand.

#### Misconception repair

**"A striking subgroup result is a discovery."** It is a candidate for testing. A large effect is *easier* to get by luck in a small group, because small samples swing more widely.

**"But there's a good biological explanation."** A plausible reason raises your starting belief somewhat. But people can invent explanations for almost any pattern once they have seen it. An explanation stated beforehand carries more weight.

**"20 tests × 5% = 100%, so a false hit is certain."** The multiplication gives the *average number* of hits (1), not the chance of getting any (about 64%).

One partial repair is to **demand a stricter bar when asking many questions**. For 20 tests, requiring $p < 0.05 \div 20 = 0.0025$ brings the chance of any false hit back to about 5%, if the tests are independent. The left-handed result ($p \approx 0.03$) would not pass. The cost is that real but modest effects become easier to miss.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says, "p was below 0.05, so it isn't luck." The result was the best of 20 subgroups. Explain in two or three sentences what is wrong.

> [!check]- Answer & Why  
> The 5% figure describes how often **one** test, in a no-effect world, produces a result at least that surprising. Picking the best of 20 gives luck 20 chances, so under independence something crosses the bar about 64% of the time. The p-value of the winner ignores the contest it won.

> [!question] 2. Transfer to a health-financing proposal  
> A city health office removes clinic fees in a trial program. Overall hospital admissions do not change detectably. Staff then examine 25 age and sex groups and find that admissions among women aged 50–59 fell from 10 to 7 per 1,000 per year ($p = 0.04$). They propose expanding the program because it "cuts admissions by 30%." What do you conclude?

> [!check]- Answer & Why
>
> - **Size:** 30% relative is 3 fewer admissions per 1,000 women per year in that group.
> - **Looks:** $25 \times 0.05 = 1.25$ false hits expected. If independent, the chance of at least one is $1 - 0.95^{25} \approx 72\%$.
> - **Timing:** the group was chosen after seeing the results.
> - **Verdict:** this does not yet support the claim that the program cuts admissions. Write down the women 50–59 question in advance and test it in new data, with a concurrent comparison group.
>
> This does not show that removing fees is useless. Other goals, such as people getting care they had been putting off, need their own planned measures.

### Retention Anchors

**Core primitives**

- **Multiple comparisons:** more looks give luck more chances.
- **Planned vs after-the-fact:** was the target painted before or after the throw?
- **Subgroup mirage:** an apparent group difference produced by chance and selection.

**Causal edges**

- Many tests → expected false hits $=$ number of no-effect tests $\times$ threshold.
- Independent tests → chance of at least one false hit $= 1 - 0.95^{n}$ at the 5% bar.
- Small subgroup → wider range → bigger lucky swings.
- Long-shot idea → larger share of hits are false.

**Boundary conditions**

- "1 in 20" assumes the effects tested really are absent.
- "64%" also assumes independent tests.
- A surprising subgroup may be real. Fresh data with the question fixed in advance is how you find out.

**Your three audit questions:** How many looks were there? When was this one chosen? Has it held up in new data?
