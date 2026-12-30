## Chapter 5 Synthesis: Auditing the Evidence

The chapter asks one question in several ways: **does this evidence support this decision, for these people?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Frame the question<br/>who, what, versus what, which outcome"]
    I["Incentives and interests<br/>excitement, payment, who gains"]
    L["Many looks<br/>at outcomes and subgroups"]
    C["Chance hits"]
    F["Result-dependent reporting"]
    R["Pre-registration"]
    S["Surrogate or composite<br/>in place of what patients feel"]
    V["Visible evidence"]
    P["Systematic review<br/>and meta-analysis"]
    T["Certainty for each<br/>patient-important outcome"]
    B["Baseline risk<br/>of the named group"]
    A["Absolute benefits and harms"]
    D["Decision"]

    Q -->|sets the rules for| P
    L -->|gives luck more chances| C
    C -->|gets picked out by| F
    I -->|can encourage| F
    I -->|can reward moving| S
    R -->|makes gaps detectable in| F
    F -->|tilts| V
    V -->|feeds| P
    P -->|combines but does not repair bias| T
    S -->|can weaken| T
    P -->|gives estimate and range| A
    B -->|turns a ratio into| A
    T --> D
    A --> D
```

**How to read it:** problems that enter early, such as lucky hits or missing studies, are carried forward. Pooling the studies later does not remove them.

### Side-by-Side Discrimination Table

| Confusable pair | First idea: when it applies | Second idea: when it applies | Failure mode |
| --- | --- | --- | --- |
| **Surrogate** vs **patient-important outcome** | A stand-in was measured, such as a blood marker | Something the person lives through was measured, such as a stroke | Assuming a better marker means a better life |
| **Composite** vs **its components** | Summarising several events as one count | Finding out *which* events changed | Reading "fewer events" as "fewer deaths" |
| **Relative** vs **absolute change** | Comparing risks as a ratio or percentage drop | Saying how many people out of 1,000 are affected | A large percentage hides a small benefit |
| **Planned** vs **after-the-fact analysis** | The question was fixed before the results were seen | The question was chosen after looking | Treating a lucky subgroup as a confirmed finding |
| **Publication bias** vs **selective outcome reporting** | A whole study is missing because of its result | A study appears, but some outcomes are missing or swapped | Checking that all trials appear, but not what each promised to measure |
| **Random variation** vs **bias** | Luck scatters results; more data narrows the range | A flaw pushes results one way; more of the same data keeps the push | Thinking a huge study must be unbiased |
| **Systematic review** vs **meta-analysis** | Finding and checking studies by preset rules | Combining their numbers into one estimate | Trusting a pooled number from poorly chosen studies |
| **Size of effect** vs **certainty** | Asking how much changed | Asking how confident we are in that estimate | Treating a big effect as a sure one |
| **"Not shown"** vs **"shown to have no effect"** | The range still allows a meaningful benefit or harm | The range is narrow enough to rule out effects that matter | Dropping a treatment, or calling it harmless, on thin data |

### Interleaved Practice Set

> [!question] 1. The 30% headline  
> A company-funded trial reports "30% fewer heart events" with a new pill. Events per 1,000 people over 3 years (assume nobody had more than one):
>
| Event | Usual care | New pill |
| --- | --- | --- |
| Death | 20 | 20 |
| Heart attack | 20 | 19 |
| Chest pain visit | 60 | 31 |
| **Total** | **100** | **70** |
>
> What would you tell a patient? What else would you check?

> [!check]- Answer & Why
>
> - **Absolute effect:** 30 fewer events per 1,000 over 3 years. Of those, 29 are chest pain visits and 1 is a heart attack. Deaths did not differ.
> - **Plain version:** "In this trial, the pill mainly reduced visits for chest pain. It did not show that you would live longer."
> - **Careful wording:** "Not shown" to reduce deaths is different from proven to have no effect on them. You would need the range.
> - **Check:** Was this composite the registered primary outcome? Were all trials of the pill reported? What harms occurred, per 1,000, over the same 3 years?
> - **Funding:** It is a reason to look harder, not proof that the result is false.
>
> **Why:** A composite can be driven by its commonest part.

> [!question] 2. The lucky group  
> A sleep app shows no clear overall benefit. The researchers then test 20 subgroups and announce that it "works for people over 50 who live alone", using the 5% bar.
>
> If the app truly did nothing and the 20 tests were independent, how many false hits would you expect, and what is the chance of at least one? What would settle the claim?

> [!check]- Answer & Why
>
> - **Expected false hits:** $20 \times 0.05 = 1$
> - **Chance of at least one:** $1 - 0.95^{20} \approx 0.64$, or about 64%
> - **Meaning:** One "success" is about what luck alone would produce on average. Real subgroups often overlap, so the tests are not fully independent and 64% is only a guide.
> - **What settles it:** A new study that names this group and outcome in advance, registered before anyone joins.
>
> **Why:** The bullseye was painted after the throw. This does not prove the app fails in that group. It means the finding is a lead to test.

> [!question] 3. Ten trials, one narrow range  
> A meta-analysis pools 10 published trials of a diabetes drug. Blood sugar falls, and the range around the estimate is narrow. A registry shows that 18 trials were completed. None of the 10 published trials measured strokes or kidney failure.
>
> How certain are you that the drug helps patients?

> [!check]- Answer & Why  
> Not very certain, for two separate reasons.
>
> - **Missing studies:** 8 of 18 completed trials are not visible. If publication depended on results, the pooled effect may be too favourable. We do not know what those 8 found, so search for their results.
> - **Wrong kind of outcome:** Blood sugar is a surrogate. The pooled trials do not show whether people have fewer strokes or less kidney failure.
>
> **Why:** A narrow range describes precision among the results that were combined. It cannot account for what was left out or never measured.

> [!question] 4. Same pill, two neighbours  
> A trial finds that a drug lowers the risk of a heart attack by 20% over 10 years. It also causes 8 extra serious stomach bleeds per 1,000 people over that time.
>
> Ana's 10-year heart attack risk without the drug is 200 in 1,000. Ben's is 50 in 1,000. Compare what each can expect.

> [!check]- Answer & Why  
> Assume the 20% reduction and the bleeding risk apply to both.
>
| Per 1,000 over 10 years | People like Ana | People like Ben |
| --- | --- | --- |
| Heart attacks without drug | 200 | 50 |
| Heart attacks with drug | 160 | 40 |
| **Heart attacks prevented** | **40** | **10** |
| **Extra serious bleeds** | **8** | **8** |
>
> The trade-off is much more favourable for Ana. For Ben it is close, and his own view of the two harms matters more.
>
> **Why:** The same ratio gives a different absolute benefit at a different baseline risk. Check too whether people like Ana and Ben were in the trial.

### Novel Transfer Challenge

> [!question] The town screening proposal  
> A town is offered a yearly blood test to detect a slow-growing disease in everyone aged 40 and over. Clinics would earn a bonus for each person tested. The seller says:
>
> 1. "Five-year survival after diagnosis rises from 40% to 80%."
> 2. "The test catches 90% of cases and correctly clears 95% of people without the disease."
>
> You also find one randomised trial, in people aged 60 to 75 in another country. Deaths from the disease over 10 years were 4 per 1,000 with screening and 5 per 1,000 without. The 95% range for the difference runs from 3 fewer to 1 more per 1,000. In that age group, about 1 in 100 have the disease when tested.
>
> **Your task:** Write five lines: Question, Absolute effect, Uncertainty, Threats, Decision. Also work out what share of positive tests are real in people aged 60 to 75.

> [!check]- Answer & Why  
> **Share of positive tests that are real**, per 10,000 people aged 60 to 75:
>
> - 100 have the disease, and the test catches **90** of them.
> - 9,900 do not, and 5% of them, or **495**, test positive anyway.
> - $90 / (90 + 495) = 90 / 585 \approx 15\%$
>
> About 85 of every 100 positive results would be false alarms. With a lower chance of disease, as expected in younger adults, the share of real positives would be lower still.
>
> **The five lines**
>
> - **Question:** In this town's adults aged 40 and over, does yearly testing, compared with no screening, reduce deaths enough to justify its harms and costs?
> - **Absolute effect:** In the trial, 1 fewer disease death per 1,000 people aged 60 to 75 over 10 years.
> - **Uncertainty:** The range includes 3 fewer deaths and also 1 more. A benefit is not established, and it is not ruled out.
> - **Threats:**
>   - Survival can rise just because disease is found earlier, even if nobody dies later than they would have.
>   - The trial covered a different country and older people.
>   - A per-test bonus rewards testing, whether or not anyone benefits.
>   - The seller gains from a yes.
>   - One trial may not be the whole picture, so search registries and reviews.
> - **Decision:** Do not fund yearly testing for everyone aged 40 and over on this evidence. Ask for a systematic review, including harms. If the town still wants to study it, run an evaluated pilot in ages 60 to 75 with informed consent, follow-up testing for positives, and tracking of deaths and harms. Drop the per-test bonus.
>
> **Why:** A good-sounding survival figure and a good-sounding accuracy figure do not answer whether fewer people die. The verdict also belongs to a named group, so a result in ages 60 to 75 does not transfer automatically to age 40.

**One habit to keep:** before you accept a claim, ask *who, compared with what, which outcome, how many out of 1,000, and what might be missing?*
