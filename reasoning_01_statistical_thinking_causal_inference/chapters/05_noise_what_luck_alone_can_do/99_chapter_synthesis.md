## Chapter 5 Synthesis: Noise: What Luck Alone Can Do

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Source with a true value"] --> D["Draw or collection process"]
    D --> E["Estimate from the cases you saw"]

    L["Luck of the draw"] --> N["Noise: random scatter"]
    C["Number of cases, n"] -->|"more cases, less scatter in shares"| N
    N --> E

    F["Selection filter"] --> B["Bias: a tilt that tends to repeat"]
    K["Confounder"] -->|"tilts causal comparisons"| B
    B --> E

    N -->|"small groups swing more"| X["Extreme rates at both ends"]
    X --> P["Cases picked for being extreme"]
    P -->|"new luck is fresh"| R["Regression to the mean"]

    E --> Q{"Could luck alone produce this gap?"}
    R --> G["Compare with equally extreme untreated cases"]
    G --> Q
    Q -->|"Yes, easily"| U["Cause still unclear"]
    Q -->|"Rarely"| V["Look for a reason: effect, bias or confounder"]
```

The short version is **miss = tilt + scatter**. More cases mainly shrink the scatter. Better collection and fairer comparisons deal with the tilt.

### Side-by-Side Discrimination Table

| Confusable pair | Think of the first when... | Think of the second when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Noise** vs **bias** | Results bounce around from one fresh draw to the next | The method keeps leaning the same way | Collecting more data through the same leaky filter |
| **Precision** vs **accuracy** | You ask whether repeated results are close to each other | You ask whether results are close to the truth | Trusting a tight margin around a wrong answer |
| **Gap in counts** vs **gap in shares** | You subtract one total from another (typical luck grows like $\sqrt{n}$) | You compare percentages (luck shrinks like $1/\sqrt{n}$) | Believing luck must "even out" the counts |
| **Highest or lowest rank** vs **surprising result** | You only know the order of the rates | You know each rate *and* how many cases it rests on | Praising or blaming tiny groups for luck |
| **Regression to the mean** vs **treatment effect** | Extreme cases drift back, even without help | Helped cases improve *more* than equally extreme unhelped ones | Giving the treatment credit for the whole rebound |
| **Selection filter** vs **confounder** | *Which cases got into your data* is tilted | A *common cause* affects both the treatment and the outcome | Applying the wrong fix |

### Interleaved Practice Set

> [!question] 1. The coffee chain  
> A chain has many branches, and 60% of all its ratings are five stars. Last month:
>
> - Branch A got 36% five stars from 25 ratings.
> - Branch B got 52% five stars from 400 ratings.
>
> (a) Which result is more surprising?  
> (b) Branch A was coached because of its score, and next month it reached 56%. Did coaching work?

> [!check]- Answer & Why  
> **(a) Branch B**, even though Branch A has the lower rate.
>
> - A's rough luck margin is $1/\sqrt{25} = 20$ points. It missed 60% by 24 points, or **1.2 margins**.
> - B's margin is $1/\sqrt{400} = 5$ points. It missed by 8 points, or **1.6 margins**.
>
> Both deserve a look, but neither is proven to be worse. With many branches, a few can land outside the margin by luck.
>
> **(b) We can't tell.** A was picked for an extreme score, so we would expect it to drift toward its usual level even with no coaching. Compare it with equally low, similar-sized branches that were not coached.

> [!question] 2. Two polls  
> A town is debating a bike lane. A voluntary online poll of 40,000 people shows 70% support. A random poll of 400 residents, with nearly everyone responding, shows 52%. A councillor says, "The online poll is 100 times bigger, so use it." Do you agree?

> [!check]- Answer & Why  
> **No.** The online poll lets people select themselves, perhaps mostly those who care strongly about bike lanes. Its large size cannot remove that filter, and the $1/\sqrt{n}$ margin does not describe its possible error.
>
> The random poll is noisier, with a margin of about 5 points (roughly 47% to 57%). It is the better estimate, but it **cannot settle whether a majority supports the lane**.
>
> To narrow the margin to about 2.5 points, randomly sample about **1,600** residents.

> [!question] 3. Tutoring the lowest scorers  
> The 60 lowest scorers on a test are split **at random** into two groups of 30. Both start with an average of 52. After a term, the tutored group averages 63 and the untutored group averages 59.
>
> A computer then shuffles the 60 score changes into two groups many times. A gap of 4 points or more, in either direction, appears 22 times in 100. What can you conclude?

> [!check]- Answer & Why
>
> - The tutored group rose 11 points, but the untutored group also rose **7 points**. That rise might reflect regression to the mean, a term of ordinary learning or familiarity with the test.
> - The extra rise with tutoring is $11 - 7 = 4$ points.
> - Luck in the random split produces a gap that large fairly often (22 times in 100).
>
> So the study **has not clearly shown** that tutoring works. It also has not shown that tutoring does nothing. A larger randomized study could measure the effect more precisely.
>
> Notice that $1/\sqrt{n}$ was not used here. That shortcut is for percentages, not average test scores.

> [!question] 4. Two coin experiments  
> Ana gets 60 heads in 100 flips. Ben gets 5,100 heads in 10,000 flips. Ben says, "My heads-minus-tails gap is ten times yours, so my evidence of an unfair coin is much stronger." Is he right?

> [!check]- Answer & Why  
> **No.** Compare each gap with the typical luck for that number of flips.
>
|  | Heads minus tails | Typical wiggle, $\sqrt{n}$ | Size of the gap |
| --- | --- | --- | --- |
| Ana | 20 | 10 | 2 wiggles |
| Ben | 200 | 100 | 2 wiggles |
>
> Their results are **about equally surprising** for a fair coin.
>
> If Ben kept getting 51% heads over 1,000,000 flips, the gap would be 20,000 against a typical wiggle of 1,000. That would be very hard to blame on luck. A small difference in share can be convincing when there are enough cases.

### Novel Transfer Challenge

> [!question] The beekeepers' miracle feed  
> Beekeepers report their winter hive losses on a voluntary online form. The average loss is 30%. An association picks the 10 apiaries with the highest loss rates, each with about 5 hives, and gives them a new feed.
>
> The next winter, **6 of the 10** send in reports. Their average loss has fallen from 70% to 30%. The newsletter announces, "New feed cuts losses by more than half!"
>
> Give at least three reasons to doubt the headline, then design a better test.

> [!check]- Answer & Why  
> **Reasons for doubt**
>
> 1. **Tiny groups:** with about 5 hives, one hive changes an apiary's loss rate by 20 points. Extreme rates can easily happen by luck.
> 2. **Regression to the mean:** the apiaries were picked *because* their losses were extreme. A fall toward 30% could happen with no new feed.
> 3. **Missing reports:** 4 apiaries disappeared. If keepers with heavy losses quit or stayed silent, the remaining six would look better than the full group.
> 4. **Unfair before-and-after:** the first average covers 10 apiaries, while the second covers only 6.
> 5. **No comparison:** a milder winter could have reduced losses everywhere.
>
> **A better test**
>
> - Enroll many high-loss apiaries *before* giving any feed.
> - **Randomly** assign half to the new feed and half to the usual care.
> - Follow both groups through the same winter and chase every report, including reports from keepers who quit.
> - Compare the two groups, then ask: *"If the feed did nothing and we dealt again, how often would we see a gap this large?"*
>
> **A subtle point:** hives in the same apiary share weather and disease, so they are not independent draws. Counting every hive as a separate case in $1/\sqrt{n}$ would likely make the result look more certain than it is. Adding more apiaries helps more than adding hives to the same few.
>
> **Verdict:** the feed might work, but this evidence cannot show it.

**Four questions to carry out of this chapter:**

1. Out of how many?
2. How far could luck move it?
3. Which way could the method lean?
4. Were these cases picked for being extreme?
