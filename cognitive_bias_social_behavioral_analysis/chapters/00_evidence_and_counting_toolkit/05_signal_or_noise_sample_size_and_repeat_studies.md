## Signal or Noise: Sample Size and Repeat Studies

### Advance Organizer

You can already compare two proportions and ask whether a confound explains the gap. This unit adds another rival explanation: **luck**.

It matters for pricing tests, stories about group behavior and viral "one study shows" posts. Before asking *why* people behaved differently, ask whether there is a dependable difference to explain.

- **Refresher (Fair Comparisons):** change one thing, keep a comparison condition, and use random assignment to guard against confounds.
- **Refresher (Counting People):** always state the count *and* its denominator, such as 7 of 10.

| New term | Plain meaning |
| --- | --- |
| **Chance variation** | Differences in results that arise from the luck of who was picked and what they happened to do |
| **Sample size** | The number of people (or observations) in each group you measure |
| **Replication** | Running the study again with new people to see whether the result returns |

> [!question] Entry Prediction  
> A snack stall randomly gives 20 shoppers one of two signs, 10 shoppers each. **Suppose the signs truly make no difference**: every shopper has a 50% chance of buying either way.
>
> How often will the two groups still differ by 20 percentage points or more?
>
> (a) Almost never (b) About 1 time in 10 (c) About half the time
>
> Commit to one. Would your answer change with 1,000 shoppers per sign?

> [!check]- Answer & Why  
> **(c), about half the time.** In a group of 10, one person is worth 10 points, so a 20-point gap takes only a difference of two shoppers. Ordinary luck does that easily.
>
> With 1,000 per sign, a 20-point gap would take 200 more buyers in one group than the other. Luck essentially never does that.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: why small groups swing

Imagine 2 shoppers, each with a 50% chance of buying. There are 4 equally likely outcomes, and in 2 of them the group is "all or nothing" (both buy, or neither does).

Now take 4 shoppers. There are $2 \times 2 \times 2 \times 2 = 16$ equally likely outcomes:

| Buyers out of 4 | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Share | 0% | 25% | 50% | 75% | 100% |
| Ways it can happen | 1 | 4 | 6 | 4 | 1 |

"All or nothing" now happens in only 2 of 16 outcomes. With 10 shoppers it is 2 of 1,024.

The reason is that extreme results need nearly everyone's luck to point the same way. Middle results can happen in many more ways, because one person's "yes" offsets another's "no".

#### Representational: how far luck reaches

The figures below come from the same 50% model, with each person deciding independently. They are calculated for you; you do not need to derive them.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 220" role="img" style="max-width:100%">  
<title>Spread of group shares by sample size (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="300" y="18" text-anchor="middle">Where luck puts a group's share when the true chance is 50% (svg_diagram)</text>  
<text x="10" y="62">10 people</text>  
<text x="10" y="107">100 people</text>  
<text x="10" y="152">1,000 people</text>  
<text x="412" y="62">30–70%: 89 in 100</text>  
<text x="412" y="107">40–60%: 96 in 100</text>  
<text x="412" y="152">47–53%: 95 in 100</text>  
<text x="120" y="198" text-anchor="middle">0%</text>  
<text x="220" y="198" text-anchor="middle">25%</text>  
<text x="320" y="198" text-anchor="middle">50%</text>  
<text x="420" y="198" text-anchor="middle">75%</text>  
<text x="520" y="198" text-anchor="middle">100%</text>  
</g>  
<line x1="120" y1="176" x2="520" y2="176" stroke="currentColor" stroke-width="1" />  
<line x1="320" y1="35" x2="320" y2="180" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<rect x="240" y="47" width="160" height="22" fill="`#4a90d9`" />  
<rect x="280" y="92" width="80" height="22" fill="`#4a90d9`" />  
<rect x="308" y="137" width="24" height="22" fill="`#4a90d9`" />  
</svg>

Now compare **two** groups that are treated identically:

| Shoppers per group | How often luck alone creates a gap of 20 points or more |
| --- | --- |
| 10 | About 50 in 100 |
| 100 | Fewer than 1 in 100 |
| 1,000 | Practically never |

One subtlety: large groups do miss the halfway mark by *more people*. A typical miss is about 1 person out of 10, or about 13 people out of 1,000. But 1 of 10 is 10 points, while 13 of 1,000 is only 1.3 points. **The miss in people grows; the miss in share shrinks.**

#### Abstract: the rule

Think of any gap between groups as a sum of three parts:

$$
\text{observed gap} = \text{real effect} + \text{chance gap} + \text{confound gap}
$$

Each part can be zero, and the last two can push either way.

```mermaid
flowchart TD
    R["Real effect of the change"] --> G["Observed gap"]
    C["Chance variation"] --> G
    F["Confound"] --> G
    N["Larger sample size"] -->|"shrinks typical size"| C
    A["Random assignment"] -->|"guards against"| F
    P["Replication"] -->|"rechecks with new luck"| G
```

**Invariant:** *Other things equal, larger groups give steadier proportions. One result is provisional until it is repeated.*

#### Worked Example: does a reward raise effort?

A club randomly splits 20 volunteers. With a small reward, 8 of 10 finish handing out their flyers. Without it, 6 of 10 finish.

1. **Count and convert.** 80% versus 60%. *Why:* proportions make the groups comparable.
2. **State the gap both ways.** 20 percentage points, which is only 2 people. *Why:* "20 points" sounds big; "2 people" shows how fragile it is.
3. **Check the comparison.** Assignment was random. *Why:* this guards against confounds, but it does not remove luck.
4. **Weigh luck.** Groups this small often differ by 2 people with no real effect. *Why:* chance variation is still a live rival explanation.
5. **Give a verdict.** Provisional. The reward *might* help.
6. **Replicate, larger.** New volunteers, 500 per group: 305 finish with the reward (61%) and 315 without (63%).

In groups of 500, luck rarely moves the gap by more than about 6 points. A true 20-point boost should have shown up clearly. The evidence now says the first result very likely overstated the effect. It does **not** show that rewards never work, or even that this one has exactly zero effect.

#### Faded Example: your turn

> [!question] Complete the analysis  
> A stall randomly shows shoppers either a "bundle deal" sign or a plain price sign. The bundle costs the same per item.
>
| Run | Bundle sign | Plain sign |
| --- | --- | --- |
| First | 6 of 10 bought | 3 of 10 bought |
| Repeat 1 | 168 of 400 | 120 of 400 |
| Repeat 2 | 164 of 400 | 124 of 400 |
>
> Find each gap in percentage points. What would you conclude?

> [!check]- Answer & Why  
> Gaps: **30 points** (60% vs 30%), **12 points** (42% vs 30%) and **10 points** (41% vs 31%).
>
> The first run alone was weak evidence, since 3 people made the whole gap. Both large repeats point the same way with similar sizes, so a real effect of roughly 10 to 12 points *for this stall and these shoppers* is well supported. The first run probably had a helpful push from luck.
>
> "The repeat was smaller" does not mean "the repeat failed". In Repeat 1, going from 30% to 42% is 12 percentage points, or a 40% increase.

### First-Principles Mechanism & Misconceptions

**Why luck exists here.** Each shopper's choice depends on many things you did not control: hunger, cash in pocket, hurry. Random assignment gives neither sign a built-in advantage, but a particular split can still put more hungry shoppers on one side. In large groups, such imbalances usually take up a smaller *share* of the group.

#### Misconception 1: "Any gap between two groups is a real effect"

> [!question] Predict  
> You run the *same* sign against itself: 10 shoppers see it in group A and 10 in group B. Will A and B match?

> [!check]- Refute & Repair  
> **Often not.** Both groups of 10 land on exactly the same count less than 1 time in 5 (using the 50% model). The signs are identical, so any gap here cannot be caused by the sign.
>
> **Repair:** ask "How big a gap does luck produce at this sample size?" before asking what caused it.

#### Misconception 2: "A published experiment is settled fact"

> [!question] Predict  
> A team repeats 100 published psychology experiments. Will nearly all the findings come back?

> [!check]- Refute & Repair  
> **No.** The Open Science Collaboration reported such a project in *Science* in 2015. By most of its measures, fewer than half of the findings held up, and effects in the repeats were on average about half the original size.
>
> A published result can be honest and careful and still owe part of its size to luck.
>
> **Repair:** treat publication as "worth checking and using cautiously". Confidence grows with independent repeats. One failed repeat also does not settle the matter, since it has its own luck and may differ in setting.

#### Three boundaries

- **Size does not cure a confound.** A huge unfair comparison gives a very steady answer to the wrong question.
- **People who copy each other are not independent.** If 1,000 shoppers follow the first few, you have much less than 1,000 separate pieces of evidence.
- **Replication has a setting.** A result repeated with students in one city has not yet been shown for retirees elsewhere. Lab findings about shortcuts in judgment need the same care.

Knowing the words "chance variation" also does not protect you. A 70% versus 50% headline can still *feel* convincing. The protection is the action: find the counts, check the comparison and look for repeats.

Finally, count **all** attempts. If 20 stalls try a sign and only the one with a big jump posts about it, that post hides the other 19.

### Contrasting Cases

| Case | What was seen | Main concern | Sensible next step |
| --- | --- | --- | --- |
| **A. Price tag** | ₱99 sells to 7 of 10; ₱100 sells to 5 of 10 | Chance variation | Repeat with many more shoppers |
| **B. Same price tags** | 520 of 1,000 vs 500 of 1,000; a second run gives 495 vs 505 | The 2-point gap did not return | Treat any effect as unshown and probably small here |
| **C. Online vote** | Two identical boards, 1,000 voters each, end 70% and 30%; voters saw the running totals | Copying: early luck may have been passed along | Run many separate boards, some with totals hidden |
| **D. Non-example** | 30% buy on weekdays vs 45% on weekends, 5,000 shoppers each, different signs | Confound (day of week), *not* mainly small size | Randomly assign signs within the same days |

A and B contrast sample size. C shows why a big head count can mislead when people influence one another. D shows that not every doubtful gap is a luck problem.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a group of 1,000 gives a steadier proportion than a group of 10.

> [!check]- Answer & Why  
> In a large group, an extreme share requires a great many individual chance outcomes to lean the same way, which is rare. Lucky and unlucky cases mostly offset each other, and each person is worth only 0.1 point rather than 10.
>
> It is not that luck "takes turns" to even things out. Early swings get diluted as more independent cases arrive.

> [!question] 2. Discrimination  
> Study P: 8 of 10 vs 5 of 10. Study Q: 560 of 1,000 vs 500 of 1,000. Both used random assignment. Which gap is harder to explain by luck?

> [!check]- Answer & Why  
> **Study Q**, even though its gap is smaller (6 points vs 30). Groups of 10 swing widely, so P's gap is only 3 people. Groups of 1,000 are steady enough that 6 points is unusual by luck alone.
>
> "Harder to explain by luck" does not mean "large or important".

> [!question] 3. Novel transfer  
> A viral post says: "The five happiest branches of a coffee chain are all tiny ones. Small branches make customers happier!" Each tiny branch surveyed about 8 people; large branches surveyed hundreds. What would you check?

> [!check]- Answer & Why  
> Look at the **bottom** of the ranking too. Small samples swing both ways, so tiny branches can crowd both the top and the bottom through luck alone.
>
> Then survey again with new customers, and collect more responses per tiny branch. If the same branches stay on top, a real difference becomes more plausible. You would still need to consider confounds such as location and customer type.

> [!question] 4. Spiral link: Fair Comparisons  
> An old poster ran in March: 6,000 of 20,000 people signed up. A new one ran in April: 7,200 of 20,000. A manager says, "With numbers this big, the poster definitely worked." Diagnose.

> [!check]- Answer & Why  
> The rates are 30% and 36%, a 6-point gap. With groups this large, luck is an unlikely explanation. But **month is confounded with poster**: payday timing, holidays or a competitor could differ.
>
> Randomly assign the two posters during the same weeks, then replicate. Sample size deals with chance variation; a fair design deals with confounds.

### Retention Anchors

**Primitives**

- **Chance variation:** gaps produced by luck.
- **Sample size:** how many are in each group.
- **Replication:** a fresh run that tests whether the result returns.

**Causal edges**

- Smaller group → each person is worth more points → wider swings in share.
- Larger independent sample → less chance variation in share (confounds remain).
- Repeated agreement → more confidence, within the settings tested.

**Refuted misconceptions**

- ✗ "A gap means an effect." → Ask what luck can do at this size.
- ✗ "Published means settled." → Look for independent repeats.
- ✗ "Big numbers settle cause." → Check for confounds and copying.
- ✗ "I know about luck, so I won't be fooled." → Check the counts every time.

**One-line habit:** *How many, compared fairly, and has it happened again?*
