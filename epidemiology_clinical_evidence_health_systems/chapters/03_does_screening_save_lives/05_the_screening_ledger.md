## The Screening Ledger

### Advance Organizer

**Goal.** Given any proposal to screen people who feel well, you will write down what happens to 1,000 of them, good and bad, and say which crowds make the deal better or worse.

**What you bring.**

- *Count Deaths, Not Survival:* judge screening by whether fewer screened people die, not by how long they live after diagnosis.
- *Auditing a Test Advertisement:* an accuracy claim means little until you know sensitivity, specificity and how common the disease is.

**When to use this.** Use it when a test is offered to people **without symptoms**: a mailed kit, a workplace scan, a pharmacy "health check" or a national program.

> [!question] Entry Prediction  
> A free scan "cuts deaths from Cancer Q by 20%." Without screening, 10 of every 1,000 people your age die of Cancer Q over 10 years.
>
> 1. If 1,000 people are screened, how many are saved from dying of it?
> 2. Which group is probably biggest: people saved, people given a false alarm, or people treated for a cancer that would never have hurt them?
> 3. If the scan is free, what can it still cost?

> [!check]- Answer & Why
>
> 1. **About 2.** The 20% applies to the 10 who would have died, not to all 1,000: $10 \times 0.20 = 2$. Reading "20%" as 200 people confuses relative risk reduction with personal benefit.
> 2. **False alarms, usually by a wide margin.** Nearly everyone screened is free of the disease, so even a small error rate among them produces many people.
> 3. Worry, repeat tests, tissue samples, complications and unneeded treatment. The price of the test is only the first cost.

---

### Conceptual Why + Worked Example

#### Why a ledger?

A screening advertisement reports one side of the account. A **benefit-harm ledger** is a table that puts the gains and the harms side by side, for the **same people**, over the **same time**, in the **same unit** (per 1,000).

The harms arrive as a chain. A **follow-up cascade** is the series of steps set off by an abnormal result: a repeat scan, then perhaps a *biopsy* (removing a small piece of tissue to examine), then perhaps a complication or treatment. Each step feels reasonable once the previous one has happened.

This is also why screening is not ordinary shopping. In a shop, you can compare and walk away. After "we found a spot," walking away is much harder, and you may not know enough to judge whether the next test is needed.

#### The case

A city proposes yearly scans for Cancer Q. These are invented teaching numbers from a comparison of screened and unscreened people aged 60, with 5 yearly scans and 10 years of follow-up.

| Per 1,000 people | Not screened | Screened |
| --- | --- | --- |
| Die of Cancer Q | 10 | 8 |
| Diagnosed with Cancer Q | 20 | 24 |
| Had at least one false alarm | 0 | 200 |

Of the 200 falsely alarmed, 30 had a biopsy, and 2 of those had a serious complication such as major bleeding.

#### Step 1: Write the header

*People aged 60; 5 yearly scans; counted over 10 years; compared with no screening.*

**Why:** every number below depends on these four facts. Change one and you have a different ledger.

#### Step 2: Enter the benefit as an absolute difference

$$
10 - 8 = 2 \text{ deaths from Cancer Q averted per 1,000}
$$

The number needed to screen is $1000 / 2 = 500$.

**Why:** the "20% fewer deaths" headline is true, but only the difference tells you how many people it touches. Also check all-cause mortality, to see whether harms or other deaths are hiding behind the disease-specific figure.

#### Step 3: Enter the false alarms

A *false alarm* here means a false positive. If specificity is 95% per scan and almost all 1,000 are healthy, one round gives about $1000 \times 0.05 = 50$ false alarms. Over five rounds, 200 different people had at least one.

**Why not $5 \times 50 = 250$?** Errors can be shared across rounds: the same harmless scar can flag the same person again. Use the measured total over all rounds when you have it.

#### Step 4: Follow the cascade

```mermaid
flowchart TD
    A["1,000 people, 5 yearly scans"] --> B["200 get a false alarm"]
    B --> C["Repeat tests and worry"]
    C --> D["30 have a biopsy"]
    D --> E["2 have a serious complication"]
    A --> F["24 are diagnosed with Cancer Q"]
    F --> G["4 overdiagnosed: treated, cannot benefit"]
    F --> H["10 would survive it either way"]
    F --> I["8 die of it despite screening"]
    F --> J["2 are saved by screening"]
```

**Why follow the branches:** a false alarm is not one event. It can end in a physical injury to someone who never had the disease.

#### Step 5: Enter overdiagnosis

$$
24 - 20 = 4 \text{ overdiagnosed per 1,000}
$$

**Why:** overdiagnosis means finding disease that would never have caused harm. The extra diagnoses in the screened group estimate it, provided follow-up is long enough for the unscreened group's cancers to show up. Treating these 4 is overtreatment: all of the risk, none of the gain. None of them can tell, and each may believe screening saved their life.

#### Step 6: Assemble the ledger

| Per 1,000 screened | Count | Per 1 death averted |
| --- | --- | --- |
| **Gain:** deaths from Cancer Q averted | 2 | 1 |
| Harm: people with a false alarm | 200 | 100 |
| Harm: biopsies without cancer | 30 | 15 |
| Harm: serious complications | 2 | 1 |
| Harm: overdiagnosed and treated | 4 | 2 |

Do not add these into one score. A death, a week of worry and a needless operation are not equal units. The ledger **counts**; people still have to **weigh**.

#### Step 7: Change the crowd

Assume the 20% relative reduction and the 200 false alarms stay about the same. Both are assumptions to check.

| Crowd | Baseline deaths per 1,000 | Deaths averted | False alarms per death averted |
| --- | --- | --- | --- |
| Low risk | 2 | 0.4 | 500 |
| Original | 10 | 2 | 100 |
| High risk | 50 | 10 | 20 |

**Why it tilts:** the gain can only come from people who were going to die of the disease, while false alarms come from everyone else. This extends *Same Test, Different Crowd*: the base rate changes what a positive result means, and also whether the whole program is worth running.

Age and frailty matter too. The gain takes years to arrive, so someone likely to die soon of something else has less to win and is more likely to be overdiagnosed.

#### Step 8: Apply the criteria for a worthwhile program

**Criteria for a worthwhile program** are the conditions to meet before screening is offered widely. Wilson and Jungner set out ten for the World Health Organization in 1968. These five questions condense and update them:

1. **Problem:** Is the disease serious and common enough in this crowd?
2. **Window:** Is there a detectable stage where earlier treatment works better than later treatment?
3. **Test:** Is it accurate, safe and acceptable enough?
4. **Follow-through:** Can every positive result get confirmation and treatment, with agreed rules for whom to treat?
5. **Balance:** Is there good evidence of fewer deaths, do the gains justify the harms, and is this a sensible use of money and staff over the long run?

For Cancer Q, a "yes" to questions 2 and 5 rests on the 2 averted deaths. Questions 1, 3, 4 and the cost part of 5 still need local facts.

---

### Two Real Ledgers

The misleading statistics you have studied do **not** mean screening never works. It also does not always work.

**One that showed a benefit.** A large US lung cancer trial gave heavy smokers aged 55–74 three yearly low-dose CT scans (a detailed X-ray scan) and compared them with people given ordinary chest X-rays. [cancer](https://www.cancer.gov/types/lung/research/nlst-qa)

- Screening 320 people with CT prevented one lung cancer death, which is about 3 per 1,000. [nlm.nih.gov](https://https.ncbi.nlm.nih.gov/books/NBK65827.8/)
- About 39% of the CT group had at least one positive scan, and about 96% of positive results were false alarms. [cancer](https://www.cancer.gov/types/lung/research/nlst-qa)
- About 1.8% of those without lung cancer had an invasive procedure (one that enters the body), roughly 18 per 1,000. [nlm.nih.gov](https://https.ncbi.nlm.nih.gov/books/NBK65827.8/)
- An early analysis put overdiagnosis at 1.38 cases for every death prevented, roughly 4 per 1,000. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC4040004)

**One that did not.** A UK trial of about 200,000 women tested yearly ovarian cancer screening against no screening. One method found cancers earlier, yet neither method reduced deaths. The benefit line reads zero shown, so the harms have nothing to be traded against. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC8192829)[ucl](https://www.ucl.ac.uk/news/2021/may/screening-ovarian-cancer-did-not-reduce-deaths)

**Same test, different crowd, real data.** A later analysis of the lung trial sorted participants by risk. The number screened per death avoided was 5,276 in the lowest-risk group and 161 in the highest, and false alarms per death avoided fell from 1,648 to 65. [nlm.nih.gov](https://https.ncbi.nlm.nih.gov/books/NBK65827.3/)

---

### Faded Example

> [!question] Complete the ledger  
> A program screens 4,000 adults aged 55 and compares them with 4,000 unscreened adults for 10 years.
>
| Count among 4,000 | Not screened | Screened |
| --- | --- | --- |
| Deaths from the disease | 24 | 20 |
| Diagnoses | 72 | 100 |
| People with a false alarm | 0 | 600 |
| Biopsies without disease | 0 | 100 |
>
> **Step 1 (done):** age 55, 10 years, versus no screening. The source does not say how many screening rounds there were, so that is a gap to report.
>
> **Step 2 (done):** $(24 - 20) / 4 = 1$ death averted per 1,000.
>
> **Step 3:** False alarms per 1,000 = ?
>
> **Step 4:** Needless biopsies per 1,000 = ?
>
> **Step 5:** Overdiagnoses per 1,000 = ?
>
> **Step 6:** The leaflet says "17% fewer deaths." Write one honest sentence to replace it.

> [!check]- Answer & Why  
> **Step 3:** $600 / 4 = 150$. Divide by 4 so every row uses the same 1,000 people.
>
> **Step 4:** $100 / 4 = 25$. These people carry procedure risk with no disease to find.
>
> **Step 5:** $(100 - 72) / 4 = 7$. Extra diagnoses that do not go away with follow-up estimate overdiagnosis.
>
> **Step 6:** "Over 10 years, per 1,000 people screened, about 1 fewer dies of this disease, 150 have a false alarm, 25 have a needless biopsy and about 7 are diagnosed with something that would never have harmed them."
>
> The 17% is correct ($4/24$), but it hides both the small absolute gain and every harm.

---

### Boundary Conditions & Failure Modes

| Where the ledger can fail | What goes wrong | What to do |
| --- | --- | --- |
| The person has symptoms | A new lump or unexplained bleeding calls for diagnosis, not population screening arithmetic | See a clinician |
| Borrowed evidence | A result from one age, risk group or test may not hold in another | Say the transfer is an assumption |
| Short follow-up | Early extra diagnoses can overstate overdiagnosis | Check how long both groups were followed |
| Rare deaths, too few people | Random variation can hide or exaggerate a benefit | Look at sample size |
| Weak follow-through | People get alarms but cannot get confirmation or treatment | Do not assume the trial's benefit |
| Missing rows | A source reports gains and no harms | Write "unknown," never zero |

The follow-up warning is real. In the lung trial, longer follow-up lowered the overdiagnosis estimate to 3.1% from 18% of screen-detected cancers, while the benefit held at about the same size. [acr](https://acr.org/Advocacy-and-Economics/Voice-of-Radiology-Blog/2019/07/11/20/36/Reducing-Lung-Cancer-Deaths-with-Low-Dose-CT)

**Watch the incentives.** A seller paid per scan and per follow-up procedure earns more from a longer cascade. Meanwhile, people who were overdiagnosed may praise the program, which raises demand, which finds more cases: a reinforcing loop that can grow without any extra lives saved.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: build the whole ledger  
> A one-time test is proposed for people aged 65. Per 1,000:
>
> - 20 have detectable disease. Sensitivity is 90% and specificity is 90%.
> - Every positive result gets a biopsy. Among people without disease, 1 in 49 biopsies causes a serious complication.
> - Without screening, 8 die of the disease within 10 years. Screening cuts this by 25%.
> - Over 10 years, 31 are diagnosed with screening and 25 without.
>
> Build the ledger per 1,000, then express each harm per death averted. What is the positive predictive value?

> [!check]- Answer & Why
>
| Per 1,000 | Working | Count | Per death averted |
| --- | --- | --- | --- |
| Deaths averted | $8 \times 0.25$ | 2 | 1 |
| False alarms | $980 \times 0.10$ | 98 | 49 |
| Needless biopsies | every false alarm | 98 | 49 |
| Serious complications | $98 / 49$ | 2 | 1 |
| Overdiagnoses | $31 - 25$ | 6 | 3 |
>
> True positives are $20 \times 0.90 = 18$, so the positive predictive value is $18 / (18 + 98) \approx 16\%$.
>
> **Why it matters:** most positive results are wrong, and there is one serious complication in a disease-free person for each death averted. That does not settle the question alone. A confirmatory test before biopsy could shrink the cascade, though it might also miss some true cases.

> [!question] Transfer: a financing proposal  
> An insurer now wants to offer the same test to everyone aged 30, paying clinics per test and per biopsy. At 30, only 1 per 1,000 has detectable disease, and 0.4 per 1,000 would die of it within 10 years. The proposal says: "Proven to cut deaths by 25%."
>
> What does the ledger suggest, which criteria fail or remain open, and what is wrong with the payment design?

> [!check]- Answer & Why  
> **Benefit:** even if 25% carries over, $0.4 \times 0.25 = 0.1$ deaths averted per 1,000, or 1 per 10,000 screened.
>
> **False alarms:** $999 \times 0.10 \approx 100$ per 1,000, or about **1,000 per death averted**, compared with 49 at age 65. The same test is a far worse deal in this crowd.
>
> **Criteria:** the disease is much less important a problem at this age. The 25% was not shown in 30-year-olds, so balance is unproven. Overdiagnosis at 30 is unknown and must not be entered as zero.
>
> **Incentives:** clinics earn from every test and biopsy, whether or not anyone benefits. Patients facing a positive result are poorly placed to refuse. A sounder design would limit coverage to groups with evidence of net benefit, require confirmation before biopsy and report complications and deaths, not just cases found.

---

### Retention Anchors

**Decision triggers**

- "Catch it early" → ask: *fewer deaths, in whom, compared with what?*
- "X% fewer deaths" → find the baseline and convert to per 1,000.
- "Free screening" → trace the cascade.
- "Offer it to everyone" → redo the ledger for the low-risk crowd.

**Invariants**

- Same people, same time span, same denominator on every row.
- The gain comes from those who would have died of the disease. False alarms come from those without it.
- A benefit must be shown, not inferred from earlier detection.

**Error traps**

- Treating relative risk reduction as your personal chance of being saved.
- Counting the test price as the only cost.
- Entering unreported harms as zero.
- Concluding that all screening saves lives, or that none does. Some programs, such as cervical and bowel cancer screening in suitable age groups, have good evidence of benefit. Run the ledger for each test and each crowd.
