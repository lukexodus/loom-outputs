## Capstone: Unseen Claims, No Scaffolds

### Advance Organizer

**Goal.** You will be handed health claims in no particular order, with no label saying which tool to use. For each one you will choose the analysis, compute the number that matters, and write a verdict that says what it depends on.

**What you bring.** Each earlier audit supplies one instrument.

| Earlier unit | One-line refresher |
| --- | --- |
| Auditing a Test Advertisement | Build the two-way table and ask what a result means for *this* person. |
| The Screening Ledger | Count benefits and harms for the same number of people screened. |
| Audit an Unseen Study | Check the comparison, bias, chance, and whether the outcome matters to patients. |
| Judge an Outbreak Dashboard | Ask how and when each count was produced. |
| Audit a Financing Proposal | Trace who pays, who decides, and who changes behavior. |

**Two new ideas.**

- **Matching the analysis to the claim** means choosing your tool from *what the sentence asserts*, not from its topic. "This screening test is accurate" and "this screening saves lives" share a topic but need different evidence.
- A **calibrated verdict with stated assumptions** is a judgment no stronger and no weaker than the evidence, with the conditions it rests on written down.

**When this applies.** Use it whenever a claim asks you to believe or do something about health. All cases and numbers below are invented for practice.

> [!question] Entry Prediction  
> Reviewer A uses one checklist for every claim: "Randomized? Blinded? Unlikely to be chance?" Reviewer B rejects any claim that has a flaw.
>
> Both now face this advertisement: "Our test is 99% accurate, so a positive result means you almost certainly have the disease." Where does each reviewer go wrong?

> [!check]- Answer & Why  
> **Reviewer A asks questions that miss the problem.** The accuracy figures could be perfectly measured and the conclusion still false. What a positive result means also depends on how common the disease is in the people tested.
>
> **Reviewer B may reach the right answer here for no useful reason.** Nearly every study has some flaw, so "reject if flawed" rejects true claims along with false ones. It cannot tell you what to do.
>
> A good reviewer asks which flaw would change *this* conclusion, and by how much.

### Conceptual Why + Worked Example

#### Why one checklist fails

Different claims break in different places.

| The claim says | It usually breaks on | Deciding quantity |
| --- | --- | --- |
| "This result means you have (or lack) it" | Ignoring how common the condition is | Predictive value: the share of results that are correct |
| "Doing X changes outcome Y" | An unfair comparison, or a ratio with no starting risk | Absolute difference per 1,000 |
| "It is spreading (or fading)" | Late or uneven counting | $R$: average new infections caused by each case |
| "This policy will save money or improve care" | Forgetting that people respond to it | Net change after responses, and who bears it |

```mermaid
flowchart TD
    A["Restate the claim: who, compared with what, which outcome, by when"] --> B{"What does it assert?"}
    B -->|"A result means something"| C["Test table and pre-test probability"]
    B -->|"An action changes an outcome"| D["Head counts in each group and study design"]
    B -->|"Spread is rising or falling"| E["Onset dates, completeness, testing effort, R"]
    B -->|"A policy changes cost or care"| F["Who pays, who decides, who adapts"]
    C --> G["Verdict, key number, assumptions, what would flip it"]
    D --> G
    E --> G
    F --> G
    G -->|"Another claim left in the sentence"| A
```

The loop at the bottom matters because one sentence often holds two or three claims, and each needs its own verdict.

#### The verdict scale

| Verdict | Meaning |
| --- | --- |
| **Supported** | The evidence shows it, and plausible changes in assumptions do not overturn it. |
| **Supported with limits** | It holds for certain people, outcomes, or conditions. |
| **Unsettled** | The evidence cannot yet separate yes from no. |
| **Not supported** | The evidence offered does not establish it, or points against it. |

"Not supported" does not automatically mean "false". To test how sturdy a verdict is, find the **flip point**: the value of a key assumption at which your answer would reverse.

#### Worked claim 1

> "New cases fell from 80 to 30. The outbreak is over. Lift the measures."

Cases are grouped by the date symptoms began, in 5-day blocks. About 5 days separate one infection from the next one it causes (the **generation interval**). Testing effort has not changed. Past experience shows that only 25% of cases from the newest block have been reported by this point. Older blocks are treated as complete.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 290" width="100%" role="img">  
<title>Cases by symptom-onset date, with reporting delay (svg_diagram)</title>  
<line x1="50" y1="230" x2="480" y2="230" stroke="#888" stroke-width="2" />  
<rect x="70" y="200" width="70" height="30" fill="`#4a7fb5`" />  
<rect x="170" y="170" width="70" height="60" fill="`#4a7fb5`" />  
<rect x="270" y="110" width="70" height="120" fill="`#4a7fb5`" />  
<rect x="370" y="185" width="70" height="45" fill="`#4a7fb5`" />  
<rect x="370" y="50" width="70" height="135" fill="none" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="6 4" />  
<g font-size="13" text-anchor="middle" fill="currentColor">  
<text x="105" y="193">20</text>  
<text x="205" y="163">40</text>  
<text x="305" y="103">80</text>  
<text x="405" y="177">30 so far</text>  
<text x="405" y="40">about 120 expected</text>  
<text x="105" y="248">Days 1–5</text>  
<text x="205" y="248">Days 6–10</text>  
<text x="305" y="248">Days 11–15</text>  
<text x="405" y="248">Days 16–20</text>  
<text x="260" y="276">Date symptoms began</text>  
</g>  
</svg>

| Step | Work | Why this step |
| --- | --- | --- |
| Sort | A claim about spread | So timing and counting come first. |
| Correct for delay | $30 / 0.25 = 120$ | The newest bar is unfinished. |
| Estimate $R$ | $120 / 80 = 1.5$ | Each block is about one generation, so the block ratio approximates cases caused per case. |
| Compare | Earlier ratios were $40/20 = 2$ and $80/40 = 2$ | Spread has slowed but remains above the threshold of 1. |
| Flip point | $30 / c = 80$, so $c = 0.375$ | The estimate shows decline only if more than 37.5% of newest cases are already reported. |

**Verdict: Not supported.** The estimated $R$ is about 1.5. This assumes 25% reporting completeness, unchanged testing, and a 5-day generation interval. It would change if completeness proved to be above 37.5%.

This extends *R: How Many Does Each Case Infect?*: an $R$ estimate is only as good as the counts that go into it.

#### Worked claim 2

> "New pill cuts stroke risk by 25%. Everyone should take it."

A trial assigned 20,000 adults at random, 10,000 per group, for 5 years. Group assignment was concealed, participants and assessors did not know who got what (**blinding**), everyone was analyzed in their assigned group, and the outcomes were registered in advance. The maker paid for it.

| Per 10,000 over 5 years | Placebo (dummy pill) | New pill | Difference |
| --- | --- | --- | --- |
| Stroke | 200 | 150 | 50 fewer |
| Serious bleeding | 30 | 60 | 30 more |

1. **Sort:** an action changes an outcome, so compare head counts.
2. **Benefit:** 50 per 10,000 is 5 per 1,000. The **number needed to treat** (how many take it for one to benefit) is $10{,}000/50 = 200$.
3. **Harm:** 3 extra serious bleeds per 1,000, or one per about 333 people.
4. **Chance:** the risk ratio is 0.75, with a 95% confidence interval (the range reasonably compatible with the data) of about 0.61 to 0.93. It excludes 1, which would mean no effect.
5. **Funding:** company payment is a reason to check the safeguards. Here they are strong, so funding alone does not justify rejection.
6. **Who benefits:** "everyone" is a second claim. Loop back.

As in *"Cuts Your Risk in Half!"*, the same 25% means different head counts at different starting risks. Assume the relative benefit stays at 25% and the extra bleeding stays at 3 per 1,000.

| 5-year stroke risk without pill | Strokes prevented per 1,000 | Extra bleeds per 1,000 |
| --- | --- | --- |
| 10% | 25 | 3 |
| 2% (trial) | 5 | 3 |
| 0.5% | 1.25 | 3 |

The counts balance when $0.25 \times \text{risk} = 0.003$, a risk of 1.2%. This is a balance of *event counts* only: a disabling stroke and a treatable bleed may not deserve equal weight.

**Verdict on "cuts stroke risk": Supported** for adults like those in the trial. **Verdict on "everyone should take it": Not supported.** Personal benefit depends on starting risk, bleeding risk, and how the person values each outcome.

#### Worked claim 3

> "Make clinic visits free. People will come early, and total health spending will fall."

A plan has 1,000 members. A visit costs $40: the patient pays $10 (the **copayment**) and the plan pays $30. Members make 3,000 visits a year. The proposer expects 30\% more visits and 10 fewer hospital admissions, each costing $2,000 and paid fully by the plan.

| Yearly change | Calculation | Amount |
| --- | --- | --- |
| Visit spending | $(3{,}900 - 3{,}000) \times 40$ | +$36,000 |
| Hospital spending | $10 \times 2{,}000$ saved | −$20,000 |
| **Total spending** | $36{,}000 - 20{,}000$ | **+$16,000** |
| Patients' copayments | $3{,}000 \times 10$ removed | −$30,000 |
| **Plan's spending** | $16{,}000 + 30{,}000$ | **+$46,000** |

**Why trace responses?** *The Free-Visit Case* showed that use changes when someone else pays. This is **moral hazard**: a response to being covered, not a moral failing.

Healthcare also differs from ordinary shopping. Patients often rely on a clinician to say what they need, and a clinic paid per visit gains from recommending more of them.

**Flip point:** $36{,}000 / 2{,}000 = 18$ avoided admissions would be needed just to break even.

**Verdict on "total spending falls": Not supported**, given 30% more visits, an unchanged price, and 10 avoided admissions.

This does **not** show that free visits are a bad policy. They may bring valuable care to people who were priced out. That is a separate claim about health and fairness, and it is **Unsettled** on these figures.

### Faded Example

> "Our 99% accurate blood test saves lives. Five-year survival is 90% for cancers found by screening and 50% for cancers found from symptoms."

The test detects 99% of people with the cancer (**sensitivity**) and correctly clears 99% without it (**specificity**). The cancer is present in 2 per 1,000 people screened.

A randomized trial followed 10,000 people per group for 10 years:

| Per 10,000 | Screening offered | Not offered |
| --- | --- | --- |
| Diagnosed with this cancer | 80 | 55 |
| Died of this cancer | 30 | 31 |
| Died of any cause | 900 | 900 |

> [!question] Fill the missing steps
>
> 1. Sort: how many claims are here, and of which types?
> 2. Per 100,000 screened once: 200 have cancer, so true positives = 198. False positives = ____. Share of positives that are correct = ____.
> 3. The survival comparison misleads because ____.
> 4. Extra diagnoses per 10,000 = ____. Difference in cancer deaths = ____.
> 5. Write a verdict for each claim, with assumptions.

> [!check]- Answer & Why
>
> 1. **Three claims:** an accuracy claim (test table), a survival claim and a lives-saved claim (effect of an action).
> 2. There are 99,800 people without cancer, and 1% test positive: **998** false positives. The share correct is $198/(198+998) \approx$ **17%**. As in *A "99% Accurate" Test That Is Usually Wrong*, the large healthy group produces most positives.
> 3. Survival is timed from diagnosis. Earlier diagnosis starts the clock sooner even if death comes on the same day (**lead-time bias**). Screening also tends to catch slower cancers (**length-time bias**) and some that would never have caused harm (**overdiagnosis**).
> 4. **25** extra diagnoses, only **1** fewer cancer death, and no visible change in deaths from any cause.
> 5. **"A positive means you have it": Not supported** (about 17%, at this prevalence and accuracy). **"Survival shows benefit": Not supported.** **"Saves lives": Not supported** by this trial. A very small benefit cannot be ruled out with so few cancer deaths. Larger or longer randomized evidence showing fewer deaths could change this.
>
> Screening does not automatically save lives. It can add diagnoses, follow-up procedures, and treatment without a demonstrated reduction in death.

### Boundary Conditions & Failure Modes

| Where the procedure strains | What goes wrong | What to do |
| --- | --- | --- |
| A needed number is missing | You invent it without noticing | Name it and answer "Unsettled", or show a range. |
| Outbreak counts are small, or a few people cause most infections (**superspreading**) | Block ratios swing widely | Use longer windows and trace where clusters began. |
| Testing or reporting rules changed | Counts move without infections moving | Do not compare the raw counts. |
| New group differs greatly from the study group | The relative effect may not carry over | State the constant-effect assumption or decline to transfer it. |
| Two tests share the same source of error | A repeat looks like confirmation | Confirm with an independent method. |
| Policy responses are unknown | A precise total gives false confidence | Show the flip point and monitor after launch. |
| The dispute is about values | Arithmetic cannot say who should bear a cost | Report who gains and loses, separately from the evidence. |
| Action is urgent | Waiting for certainty is also a choice | Say "Unsettled", then weigh the cost of acting wrongly against delaying. |

The most common failure is **correct arithmetic on the wrong claim**. A carefully computed predictive value says nothing about whether a screening program reduces deaths.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: four claims  
> For each, choose the analysis, compute, and write a calibrated verdict.
>
> **W.** "Cases doubled, so infections doubled." Week 1: 2,000 tests, 100 positive. Week 2: 8,000 tests, 200 positive.
>
> **X.** "Paying each clinic a fixed amount per patient will cut spending with no loss of quality." Now: 1,000 patients, 5,000 visits a year at $50 each. Proposed: $220 per patient per year. Hospitals are paid separately, about $1,500 per referral.
>
> **Y.** "This vitamin prevents 40% of heart attacks."
>
| Group | Vitamin users: heart attacks / people | Non-users: heart attacks / people |
| --- | --- | --- |
| Exercisers | 40 / 4,000 | 10 / 1,000 |
| Non-exercisers | 20 / 1,000 | 90 / 4,000 |
>
> **Z.** "Positive means you very likely have it; negative means you are clear." A rapid test has 80% sensitivity and 98% specificity. Among patients with symptoms at this clinic, 30% have the infection.

> [!check]- Answer & Why  
> **W: outbreak claim.** Testing quadrupled while **positivity** (share of tests that are positive) fell from 5% to 2.5%.  
> **Verdict: Not supported** that infections doubled. Whether they rose or fell is **Unsettled**, because the people tested may have changed. A repeated random sample or consistent hospital admission data would help.
>
> **X: financing claim.** Current payment is $5{,}000 \times 50 = 250{,}000$ dollars. The fixed payment totals $220,000, a $30,000 saving on the clinic bill. But $30{,}000/1{,}500 = 20$ extra hospital referrals would erase it. Clinics may also skimp on visits or avoid sicker patients.  
> **Verdict:** a lower clinic payment is **Supported** by the contract terms. Lower total spending with equal quality is **Unsettled**. Track referrals, outcomes, and who gets turned away, and pay more for sicker patients (**risk adjustment**).
>
> **Y: effect claim from observed, not assigned, behavior.** Overall risk is $60/5{,}000 = 12$ versus $100/5{,}000 = 20$ per 1,000, a ratio of 0.60. Among exercisers it is 10 versus 10 (ratio 1.0). Among non-exercisers it is 20 versus 22.5 (ratio about 0.89). Exercise is linked to both vitamin use and heart attacks, so it **confounds** the comparison.  
> **Verdict: Not supported** that the vitamin prevents 40%. A smaller effect is **Unsettled**, and other confounders may remain. A randomized trial would help.
>
> **Z: test claim.** Per 1,000: 240 true positives, 60 missed cases, 14 false positives, 686 true negatives. A positive is correct in $240/254 \approx 94\%$. A negative is correct in $686/746 \approx 92\%$.  
> **Verdict:** "positive means very likely" is **Supported** in this setting. "Negative means clear" is **Supported with limits**: about 8 in 100 negatives are still infected.
>
> Notice that Z largely holds up. Skepticism means measuring a claim, and sometimes the measurement favors it.

> [!question] Transfer: a novel mixed proposal  
> A factory has 10,000 workers, of whom 1% are currently infected, and $R = 1.4$. A vendor paid per test says: "Test everyone weekly. It will stop the outbreak, and anyone positive is infected."
>
> Assume each weekly round detects 80% of infected workers, specificity is 98%, and isolation prevents half of a detected worker's onward spread.
>
> Judge the proposal. Include a flip point and say what happens when infection becomes rare.

> [!check]- Answer & Why  
> **Split it:** a test claim, a transmission claim, and an incentive problem.
>
> **Positives:** there are 100 infected workers, giving 80 true positives. Of 9,900 uninfected, 2% give 198 false positives. Only $80/278 \approx 29\%$ of positives are correct.
>
> **Transmission:** the fraction of spread removed is $0.8 \times 0.5 = 0.4$, so $R = 1.4 \times (1 - 0.4) = 0.84$.
>
> **Flip point:** $1.4 \times (1 - 0.8x) = 1$ gives $x \approx 0.36$. Isolation must prevent at least about 36% of a detected worker's onward spread.
>
> **Rare infection:** at 0.1% infected, there are about 8 true positives and 200 false positives, so only about 4% of positives are correct.
>
> **Verdicts:** "Positive means infected" is **Not supported**. "Testing will stop the outbreak" is **Supported with limits**: it requires participation, fast results, real isolation, and no large source of new infections from outside.
>
> **Design response:** confirm positives with an independent method, support isolated workers (lost pay discourages testing and isolation), and set a stopping rule in advance. The vendor earns more from more tests, which is a reason for independent review, not automatic rejection. Compare the cost with other uses of the same money, such as better ventilation or paid sick leave.

### Retention Anchors

**Decision triggers**

| When you see | Reach for |
| --- | --- |
| "Accurate", "positive", "detects" | How common is it? Build the table. |
| "Cuts", "raises", "prevents", a percentage | Head counts per 1,000, time span, comparison group |
| "Screening saves lives", "survival improved" | Deaths in randomized groups, plus harms |
| "Surging", "falling", "over" | Onset dates, completeness, testing effort, $R$ |
| "Free", "saves money", "pays for performance" | Who pays, who decides, who adapts, who loses |

**Invariants**

- The claim chooses the analysis.
- A relative effect needs a starting risk before it says anything about personal benefit.
- A predictive value belongs to a test *in a particular population*.
- A verdict needs a rating, a number, assumptions, and something that would change it.

**Error traps**

- Running the same checklist on every claim.
- Treating any flaw as fatal.
- Reading longer survival after diagnosis as fewer deaths.
- Treating an unfinished outbreak count as a decline.
- Expecting patients, clinicians, and insurers to behave as they did before the rules changed.
- Turning a verdict about one claim into a verdict about a whole policy.

Across all 56 units, one habit carries the most weight: ask **"compared with what, for whom, over how long, and what would change my mind?"**
