## Chapter 4 Synthesis: Is the Difference Real and Causal?

A difference in your data can come from a true effect, from something that imitates one, or from both at once. This chapter is about telling them apart, and then asking whether the effect is big enough to matter.

### Cross-Unit Mental Model Map

Solid arrows mean "can produce". Dotted arrows mean "helps guard against or judge".

```mermaid
flowchart TD
    T["True causal effect"] --> D["Observed difference"]
    L["Luck"] --> D
    CF["Confounding"] --> D
    RC["Reverse causation"] --> D
    SB["Who got in and who stayed"] --> D
    MB["Unequal measurement"] --> D
    NC["Regression to the mean, recovery, expectation"] --> D

    PV["p-value and confidence interval"] -. "judge" .-> L
    ST["Stratify and adjust: measured factors only"] -. "reduce" .-> CF
    R["Random allocation plus concealment"] -. "balances on average" .-> CF
    TO["Exposure recorded before outcome"] -. "guards against" .-> RC
    ITT["Follow everyone, analyze as assigned"] -. "guards against" .-> SB
    BL["Blinding and identical measurement"] -. "guards against" .-> MB
    CC["Concurrent control group"] -. "accounts for" .-> NC

    D --> J{"Which explanations remain plausible?"}
    J --> CA["Causal judgment"]
    CA --> SZ["Size: absolute difference and both ends of the interval"]
    SZ --> W{"Beyond the smallest worthwhile effect?"}
```

**Reading the map:** closing one path does not close the others. A tiny p-value says nothing about confounding, and a randomized trial can still be unlucky or lose participants.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking... | Use the second when asking... | Failure if you swap them |
| --- | --- | --- | --- |
| **p-value** vs **confidence interval** | How often would luck alone give a gap this big? | Which effect sizes fit the data reasonably well? | Treating a small p as a large effect |
| **Statistically significant** vs **worth having** | Is this hard to square with no effect? | Does the size justify the costs and harms? | Adopting a trivial effect found in a huge study |
| **Relative** vs **absolute difference** | How large is the change as a proportion? | How many fewer (or more) people have the outcome? | A "50% cut" hides a change from 2 in 10,000 to 1 in 10,000 |
| **Chance** vs **bias** | Could random wobble explain it? | Is the comparison tilted systematically? | Enlarging a tilted study and getting a precise wrong answer |
| **Confounder** vs **step in between** | Is it a shared cause or a linked outside factor? | Is it how the exposure produces the outcome? | Adjusting away part of the real effect |
| **Confounding** vs **selection or loss bias** | Do the compared groups differ in other causes of the outcome? | Did entering or leaving the data distort the link? | Fixing age differences while ignoring who dropped out |
| **Regression to the mean** vs **expectation response** | Were people picked at an extreme? | Did attention or belief change how they felt or reported? | Calling all untreated improvement "placebo" |
| **Cohort** vs **case-control** | What happens after exposure? | How did past exposure differ between those with and without the outcome? | Reading a "risk" from a case-control mix the researcher chose |
| **Random sampling** vs **random allocation** | Do the participants represent a population? | Are the compared groups alike apart from chance? | Assuming a randomized trial applies to everyone |
| **Concealment** vs **blinding** | Could anyone foresee the next assignment? | Could knowing the assignment change care, behavior or judging? | Believing an unblinded trial cannot conceal allocation (it can) |

These labels can overlap. A **healthy-user effect** describes who *chooses* a habit, and in a comparison of users with non-users it acts as confounding.

### Interleaved Practice Set

> [!question] 1. The supplement that prevents falls  
> A study of 2,000 adults finds falls in 14% of supplement users and 26% of non-users, with a very small p-value.
>
| Age group | Users who fell | Non-users who fell |
| --- | --- | --- |
| Younger | 80 of 800 | 20 of 200 |
| Older | 60 of 200 | 240 of 800 |
>
> Does the supplement appear to prevent falls? Would 200,000 participants settle it?

> [!check]- Answer & Why  
> **No, these data show no difference once age is compared like with like.**
>
> - Younger: 10% of users fell and 10% of non-users fell.
> - Older: 30% fell in both groups.
>
> Users were mostly younger (800 of 1,000), while non-users were mostly older (800 of 1,000). Age is linked to supplement use and affects falling, so it **confounds** the overall comparison.
>
> The small p-value says luck is a poor explanation for the 14% vs 26% gap. It does not say the supplement caused it. A sample of 200,000 with the same pattern would give a more precise version of the same confounded gap.

> [!question] 2. The trial with the disappearing patients  
> A trial randomizes 1,000 people to a drug and 1,000 to placebo. Heart events occur in 50 and 60 people respectively. In the drug group, 600 took their pills properly, and only 20 of them had events. The company compares those 20 of 600 with the full placebo group and announces a 44% reduction.
>
> The intention-to-treat difference is 1 percentage point fewer events (95% interval: 3 points fewer to 1 point more). The smallest worthwhile benefit is 2 points fewer. What do you conclude?

> [!check]- Answer & Why  
> **The trial cannot yet tell whether the drug gives a worthwhile benefit.**
>
> - The 44% claim compares 3.3% with 6%. It keeps a self-selected set of drug takers but keeps *everyone* on placebo. Randomization no longer protects that comparison.
> - The other 400 in the drug group had 30 events (7.5%). People who keep taking pills may differ in health from those who stop.
> - The fair comparison is 5% vs 6%: a relative reduction of about 17% and an absolute reduction of 1 point.
> - The interval includes a worthwhile benefit (3 points), no effect, and slight harm (1 point). "Not significant" here does **not** mean "proven useless".

> [!question] 3. The back pain app  
> An app enrolls 70 people on a day when their pain is at least 7 out of 10. Six weeks later, the 40 who are still using it report average pain down from 8 to 5 (p < 0.001). The maker says, "Luck is ruled out, so the app works." Give three reasons to disagree, and one better study.

> [!check]- Answer & Why
>
> 1. **Regression to the mean and natural recovery:** people joined at a bad moment, so many would likely improve anyway.
> 2. **Loss to follow-up:** 30 of 70 are missing. Those who felt no better may have quit.
> 3. **Expectation and attention:** pain is self-reported by people who expect help.
>
> The p-value asks whether random wobble could explain a change from the starting score. The causal question is different: **compared with what would have happened anyway?**
>
> **Better study:** recruit with the same pain rule, randomly assign with concealment to the app or a believable comparison app, follow everyone, measure both groups the same way, and analyze as assigned.

> [!question] 4. Tea and a rare stomach disease  
> Researchers recruit 100 people with the disease and 100 without, then ask about past tea drinking. Tea was reported by 20 of the cases and 40 of the controls. The odds ratio is about 0.38 (95% interval 0.20 to 0.71). A headline says, "Only 1 in 3 tea drinkers gets sick, so tea protects you." What is wrong?

> [!check]- Answer & Why
>
> - **"1 in 3" is meaningless as a risk.** It is 20 of 60 *in a sample where the researchers chose to make half the people cases*.
> - **The odds ratio is the right summary:** (20 × 60) ÷ (80 × 40) ≈ 0.38. Because the disease is rare, this approximates the risk ratio. You still need the baseline risk to know the absolute difference.
> - **The interval excludes 1,** so the link is hard to put down to luck alone.
> - **Cause is still open.** Early stomach symptoms may have made people stop drinking tea (reverse causation). Cases may recall diet differently (recall bias). Tea drinkers may differ in smoking, income or other foods (confounding).

### Novel Transfer Challenge

> [!question] The nurse phone-call program  
> A health system identifies the 500 patients with the most hospital admissions last year and offers them regular nurse phone calls. Of these, 300 accept and 200 decline. After a year, 240 of those who accepted are still enrolled.
>
> Hospital records show average yearly admissions:
>
| Group | Year before | Year after |
| --- | --- | --- |
| 240 who stayed in the program | 4.0 | 2.2 |
| 200 who declined | 4.0 | 2.6 |
>
> The director says, "Admissions fell by 1.8 per patient. Expand the program."
>
> 1. How much of that fall can you credit to the calls?
> 2. Design a fairer test.
> 3. Your test finds 0.2 fewer admissions per patient per year (95% interval: 0.5 fewer to 0.1 more). The smallest worthwhile reduction is 0.3. What do you advise?

> [!check]- Answer & Why  
> **1. You cannot pin down the amount from these data.**
>
> - Decliners also fell, by 1.4, without any calls. Patients picked for an extreme year tend to have a less extreme next one.
> - The difference in falls is 1.8 − 1.4 = **0.4**, but even this is not a trustworthy effect. Patients *chose* whether to accept, so motivation or health may differ.
> - The 60 who left are missing. If they were sicker, the program group looks better than it should. If some died, their absence matters even more, because death also ends admissions.
>
> **2. A fairer test**
>
> - Apply the same entry rule to everyone, then get consent.
> - Randomly assign consenting patients to calls or usual care, with concealed allocation.
> - Follow all of them, including those who stop answering, and analyze as assigned.
> - Count admissions from the same records for both groups. Patients will know whether they get calls, but the people judging outcomes can be blinded.
> - Record deaths and possible harms, and set the smallest worthwhile effect before seeing results.
>
> **3. Uncertain, so do not claim success or failure.** The interval runs from a worthwhile benefit (0.5 fewer) through no effect to a slight increase (0.1 more). Reasonable advice is to hold off on full expansion and gather more evidence, for example by enlarging the randomized test. Cost, harms and patient experience should also shape the decision.

**The chapter in one line:** ask what else could have produced the gap, compare with what would have happened anyway, then ask whether both ends of the interval matter to you.
