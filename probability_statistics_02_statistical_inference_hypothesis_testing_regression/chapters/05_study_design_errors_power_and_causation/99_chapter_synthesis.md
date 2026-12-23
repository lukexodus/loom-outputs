## Chapter 5 Synthesis: Study Design: Errors, Power and Causation

*All scenarios and numbers in this sheet are invented for practice. They are not real study results.*

### Cross-Unit Mental Model Map

First, check that you can say these in your own words:

- **Null hypothesis ($H_0$):** the "nothing is going on" claim.
- **α:** the false-alarm rate your rule allows when $H_0$ and the test's assumptions hold.
- **Power:** the chance your rule detects a particular assumed real effect.
- **p-value:** how often a result at least this extreme would occur if $H_0$ and the test's assumptions held.
- **Interval:** a range of effect sizes reasonably compatible with the data.
- **$n$:** the amount of data, counted in independent units.

```mermaid
flowchart TD
    Q["Question and smallest effect worth finding"] --> PLAN["Analysis plan written first"]
    PLAN --> SAMPLE["Random sampling: who is studied"]
    PLAN --> ASSIGN["Random assignment: who gets treatment"]
    PLAN --> SIZE["Sample size n"]
    SAMPLE --> GEN["Generalization to a population"]
    BLOCK["Blocking or pairing"] --> ASSIGN
    BLOCK --> NOISE["Less noise when block members are alike"]
    ASSIGN --> CAUSE["Support for cause and effect"]
    ASSIGN --> MIRROR["Analysis mirrors the design"]
    MIRROR --> ALPHA["False alarm rate matches alpha"]
    PLAN -->|"rule actually followed"| ALPHA
    SIZE --> POWER["Power: fewer misses"]
    NOISE --> POWER
    EFFECT["Larger real effect"] --> POWER
    CUT["Stricter cutoff"] -->|"fewer false alarms"| ALPHA
    CUT -->|"more misses at fixed n"| POWER
    BIAS["Confounding, selection or selective dropout"] -.->|"undermines"| CAUSE
    BIAS -.->|"can undermine"| GEN
    ALPHA --> END["Conclusion"]
    POWER --> END
    CAUSE --> END
    GEN --> END
```

Read it as three separate questions. **Could this be noise? Could I have missed something? Is the comparison fair, and for whom?** A good answer to one does not answer the others.

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Think A when | Think B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Type I** vs **Type II error** | You rejected, but nothing is there | You did not reject, but something is there | You guard against one and ignore the other |
| **α** vs **p-value** | Choosing the rule before data | Describing how surprising these data are under $H_0$ | Treating either as the chance your conclusion is wrong |
| **Not significant** vs **no worthwhile effect** | The test did not reject | The whole interval lies inside the range too small to matter | An inconclusive study is reported as "it does not work" |
| **Random sampling** vs **random assignment** | Asking "who does this apply to?" | Asking "did the treatment cause it?" | Claiming cause from a survey, or broad reach from a narrow experiment |
| **More data** vs **better design** | The problem is random noise | The problem is bias | A very precise wrong answer |
| **Blocking** vs **stratifying afterwards** | You can group units before assigning treatment | The data already exist and you split by a suspected common cause | Believing an after-the-fact split gives the protection of randomization |
| **Common cause** vs **middle step** vs **common effect** | Stratify on a common cause | For the total effect, leave a middle step alone; do not filter on a common effect | "Adjusting" removes real effect or creates a false link |
| **Planned** vs **exploratory** | The rule was fixed before seeing results | The idea came from the results | A lead is presented as a tested finding |

### Interleaved Practice Set

Before opening each answer, say which question is at stake: noise, misses, or fairness.

> [!question] Practice 1: The "failed" route  
> A courier firm planned a randomized comparison of two routes, aiming to detect a 10-minute saving, with 16 delivery runs per route. The result was not significant. The interval for minutes saved was $-2$ to $10$.
>
> Managers now say a 5-minute saving would be worth having. One proposes: "Add a few runs at a time and retest until it is significant."
>
> 1. What does the first study show?
> 2. What is wrong with the proposal?
> 3. Roughly how many runs would a new study need to detect 5 minutes?

> [!check]- Answer & Why
>
> 1. It is **inconclusive**. The interval includes zero, and it also includes savings of 5 minutes or more. A miss is possible, but we cannot tell whether one happened.
> 2. Testing repeatedly and stopping at the first significant result gives noise several chances to cross the line. The false-alarm rate is then higher than the advertised α.
> 3. Halving the target effect needs about **four times** the data: about $4 \times 16 = 64$ runs per route, or **128 in total**. This assumes the same spread, α, test and desired power.
>
> Write the new plan before collecting the new data.

> [!question] Practice 2: Five runners, two soles  
> Each of 5 runners wears one shoe with a new sole and one with the old sole. A coin decides which foot gets the new one. Wear saved by the new sole (old minus new, in mm) is: $3, 5, 2, 4, 6$.
>
> The plan is a two-sided test at $\alpha = 0.05$ that randomly flips the signs of the differences.
>
> 1. Why flip signs instead of shuffling all 10 shoes?
> 2. What is the p-value?
> 3. What would the power of this design be?

> [!check]- Answer & Why
>
> 1. The coin only swapped soles **within** a runner. Swapping the two labels reverses the sign of that runner's difference. The analysis should mirror this.
> 2. There are $2^5 = 32$ equally likely sign patterns under the null hypothesis that the sole makes no difference. Only two (all positive, all negative) give a mean as far from zero as the observed 4 mm. So $p = 2/32 = 0.0625$.
> 3. **Zero.** Even the most extreme possible result gives $p = 0.0625$, so this rule can never reject at 0.05, however good the new sole is.
>
> A larger effect usually raises power, but it cannot rescue a test that has no possible rejecting outcome. With 6 runners, the smallest possible p-value is $2/64 \approx 0.031$.

> [!question] Practice 3: Does tutoring hurt?  
> Students chose whether to join tutoring. Preparation level was measured beforehand.
>
| Preparation | Tutored: passed | Not tutored: passed |
| --- | --- | --- |
| Weak | 48 of 80 | 10 of 20 |
| Strong | 18 of 20 | 64 of 80 |
>
> 1. Compare the overall pass rates, then the rates within each group.
> 2. Which comparison is more useful for judging tutoring?
> 3. Would 100 times more students settle cause and effect?

> [!check]- Answer & Why
>
> 1. Overall, tutored students passed at $66/100 = 66\%$ and others at $74/100 = 74\%$. Within the weak group it is $60\%$ vs $50\%$. Within the strong group it is $90\%$ vs $80\%$. Tutoring looks worse in total and better in both groups.
> 2. The **within-group** comparison. Preparation affects who joins and who passes, so it is a common cause. Most tutored students started weak.
> 3. **No.** Motivation or another unmeasured trait could still differ. More data shrinks noise but keeps the same design bias. Randomly assigning tutoring would address this.

> [!question] Practice 4: The more powerful rule?  
> An analyst simulates two rules, 1,000 experiments per world. Rule A tests once at the end. Rule B tests five times at equal steps and stops at the first $p < 0.05$. Both have the same maximum $n$.
>
| Simulated world | Rule A rejects | Rule B rejects |
| --- | --- | --- |
| No effect | 52 | 141 |
| Assumed real effect | 600 | 720 |
>
> The analyst says, "B is better because it has more power." Do you agree?

> [!check]- Answer & Why  
> **Not as a fair comparison.** Rule A's false-alarm rate is about $5.2\%$, close to the intended $5\%$. Rule B's is about $14.1\%$.
>
> B's power ($72\%$ vs $60\%$) is bought partly by accepting many more false alarms. Early stopping is possible, but the cutoffs must be planned so that the **whole procedure** has the intended α. Then compare power again.

### Novel Transfer Challenge

> [!question] The fish farm  
> A farm has 12 tanks arranged as 6 neighboring pairs. A coin decides which tank in each pair gets a new feed. Each tank starts with 500 fish. The plan is a two-sided paired test on the **average fish weight in each tank** at the end.
>
> At the end:
>
> - Each new-feed tank has 350 survivors averaging 1.08 kg.
> - Each old-feed tank has 475 survivors averaging 1.00 kg.
> - The analyst wants to treat every fish as a separate data point.
> - The analyst also wants to report only the warm tank pairs, where the weight gap looked largest.
>
> The sales team writes: "Proven on thousands of fish: our feed grows bigger fish on any farm."
>
> Find the problems and write what you can honestly say.

> [!check]- Answer & Why  
> **1. Wrong unit of analysis.** Feed was assigned to **tanks**, not individual fish. The test should use the 6 paired differences. Counting each fish would ignore shared tank conditions and could badly overstate the certainty.
>
> **2. Survivors are a filtered group.** Feed was randomized at the start, but survival differed afterwards. If the new feed mainly lost weaker, smaller fish, survivors would look heavier even with no gain in growth. This is a possible explanation, not something these numbers establish.
>
> In arrow form: feed → survival ← hardiness → weight. Looking only at survivors filters on a common effect. The planned outcome did not protect against this flaw.
>
> **3. "Bigger" hides a worse total.** Per tank:
>
> - New feed: $350 \times 1.08 = 378$ kg
> - Old feed: $475 \times 1.00 = 475$ kg
>
> The new-feed tanks ended with about $20\%$ less total fish weight. Since this measure was chosen after seeing the data, label it **exploratory**. The survival gap is still a serious warning that should be reported and studied.
>
> **4. Warm pairs only** is also exploratory. It may suggest a new study about temperature, but it is not a planned finding.
>
> **5. "Any farm" is unsupported.** Random assignment supports cause and effect within this experiment. It does not show that the result carries over to other farms, seasons or fish.
>
> **An honest statement:** "In this trial, tanks on the new feed had fewer survivors. The survivors were heavier on average, but this does not show that the feed improves growth. Total fish weight was lower in an after-the-fact comparison. A new planned study should measure survival and total weight."

**Ready to move on?** You should be able to explain, without looking, why a study can have a small p-value and still give an unfair answer.
