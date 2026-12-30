## Gaming the Target

> **[Inference] This label covers the whole unit, because parts of it are reasoned rather than verified.** The clinic and hospital examples use invented numbers. Predictions about how a provider *might* respond are reasoning, not proof that anyone did it. Real-world study findings carry citations.

### Advance Organizer

You are in **Judging Health-System Proposals**. The last unit asked what a payment method pushes a provider to do. This one asks what happens when money or reputation is tied to a **score**.

We need four earlier ideas first, because the new material is built from them:

| You already know | One-line refresher | Why we need it now |
| --- | --- | --- |
| Payment methods | Fee-for-service pays per service, capitation per person per period, salary per time worked, and a global budget gives one total sum. | The new designs modify these. |
| Surrogate endpoint | A stand-in measure (a blood pressure reading) for what patients care about (fewer strokes). | Most scores are stand-ins. |
| Incentive and loops | People respond to rewards, and responses feed back into the system. | Gaming is such a response. |
| Proportion | A score is often part ÷ whole. | Either number can be changed. |

**Your learning arc:** "Is this number a good stand-in for health?" becomes "Is it *still* a good stand-in once someone is paid to move it?"

> [!question] Entry Prediction  
> A hospital earns a bonus if fewer than 4 in 100 heart-surgery patients die within 30 days. Its rate falls from 5 to 3 in 100. Does this show care improved? Name one other explanation before reading on.

> [!check]- Answer & Why  
> No, not by itself. **[Inference]** The hospital might be operating on fewer very sick people. The deaths per 100 *operated on* would fall even if no individual's chance of survival changed, and people turned away might do worse.

---

### Intuition to Formalism

#### Concrete: one clinic, four ways to earn a bonus

A clinic has 200 patients with high blood pressure, and 100 have it under control (50%). It gets a bonus for reaching **60%** (invented numbers).

| Route | What the clinic does | Score | Are patients healthier? |
| --- | --- | --- | --- |
| A | Helps 20 more patients truly control it | 120/200 = 60% | Yes, if control is real and lasting |
| B | Drops 34 hard-to-control patients from its list | 100/166 = 60.2% | No |
| C | Retakes borderline readings until 20 more "pass" | 120/200 = 60% | No |
| D | Signs up 50 new people who are already controlled | 150/250 = 60% | No |

**Why 34 in route B?** Let $x$ be the number dropped. You need $100/(200-x) = 0.60$, so $x$ is about 33.3. People come whole, so 34.

All four routes earn the same bonus. **The score alone cannot tell you which one happened.**

#### Representation: the four doors

```mermaid
flowchart TD
    M["Reward tied to a score"] --> E["Provider seeks an affordable way to raise it"]
    E --> D1["Door 1: improve health"]
    E --> D2["Door 2: change who is counted"]
    E --> D3["Door 3: change what is recorded"]
    E --> D4["Door 4: shift effort or timing"]
    D1 --> S["Score rises"]
    D2 --> S
    D3 --> S
    D4 --> S
    D1 --> G["Patients benefit"]
    S -->|"reward reinforces the method used"| E
    A["Independent checks"] -.->|"restrain shortcuts"| D2
    A -.->|"restrain shortcuts"| D3
    A -.->|"restrain shortcuts"| D4
```

Door 4 means doing what is watched while neglecting what is not, or pushing a bad event just past the counting deadline.

#### Abstract: the rule

$$
\text{score} = \frac{\text{patients counted as successes}}{\text{patients counted}}
$$

**Target gaming** means raising the score without the matching gain in health. **Goodhart's law** is the general warning about it. It traces to economist Charles Goodhart's 1975 paper on UK monetary policy, and anthropologist Marilyn Strathern later broadened the wording: once a measure becomes a goal, it tends to stop measuring well. [centralbanking](https://www.centralbanking.com/7807336)

One form of door 3 is **upcoding**: recording a patient as sicker or more complex than before, so that payment or the score improves. **[Inference]** This can range from more complete record-keeping to outright fraud, so a change in coding alone does not prove dishonesty.

> [!question] Checkpoint 1  
> A clinic is paid a bonus for the share of diabetes patients who had a foot exam recorded. Which door is this? A nurse ticks "done" without looking at the feet.

> [!check]- Answer & Why  
> **Door 3.** The record changed but the care did not. The score measures *ticks*, which were meant to stand for exams, which were meant to stand for fewer foot injuries. Each link in that chain can break.

---

### Two New Payment Designs

#### Pay-for-performance

**Pay-for-performance** adds a bonus or penalty, based on measured results, on top of a provider's usual payment.

#### Bundled payment

**Bundled payment** is one fixed price for a whole **episode**: all the care for one event, such as a hip replacement plus a set recovery period.

| Design | Unit paid | **[Inference]** Tempting shortcut |
| --- | --- | --- |
| Fee-for-service | Each service | Do more services |
| Bundled payment | Each episode | Skimp inside it, pick easy cases, push costs outside it |
| Capitation | Each person per period | Skimp, pick healthy people |

#### Worked example: the hip bundle

The bundle pays $10,500. The hospital's average cost per patient is:

| Item | Cost | Reasoning |
| --- | --- | --- |
| Surgery and stay | $7,000 | Every patient has it |
| Rehabilitation facility | $2,500 | Every patient goes |
| Readmissions | $500 | 10 in 100 return at $5,000 each, so $0.10 \times 5000$ |
| **Total** | **$10,000** | **Margin: $500** |

Now compare two patients. A fit one costs $9,000, so the hospital **gains** $1,500. A frail one costs $16,000, so it **loses** $5,500. **[Inference]** A fixed price therefore rewards attracting the first and avoiding the second.

> [!question] Faded example: you finish it  
> The hospital replaces the facility with $1,000 of home therapy. Readmissions rise from 10 to 14 in 100. Surgery and stay remain $7,000, readmission still costs $5,000, and the bundle is $10,500.
>
> 1. New average cost?
> 2. New margin?
> 3. Who is better off?

> [!check]- Answer & Why
>
> 1. $7000 + 1000 + (0.14 \times 5000) = 8700$, so **$8,700**.
> 2. $10500 - 8700 = 1800$, so **$1,800**, up from $500.
> 3. The hospital earns more while 4 more patients per 100 are readmitted. The $1,500 rehabilitation saving outweighs the $200 rise in average readmission cost.
>
> Home therapy is not bad in itself. If readmissions had stayed at 10, this could be a real saving. **The money result cannot tell you which; you need the patient outcomes.**

**Real evidence shows bundles need not fail.** In a Medicare trial (US insurance mainly for older people) with areas chosen at random, spending per hip or knee replacement was $812 (3.1%) lower over the first two years, without more complications. That figure is before bonuses, penalties and administrative costs. The study also found no significant effect on the share of high-risk patients operated on. [hsph.harvard.edu](https://hsph.harvard.edu/news/medicares-bundled-payment-experiment-for-joint-replacements-shows-moderate-savings/)[core](https://core.ac.uk/download/212868163.pdf)

---

### Risk Selection

**Risk selection** means an insurer or provider seeks people who are cheap or score-friendly and avoids those who are not.

Do not confuse it with **adverse selection**:

|  | Who is choosing? | Typical direction |
| --- | --- | --- |
| Adverse selection | The **buyer**, who knows their own risk | Sicker people seek more insurance |
| Risk selection | The **seller or provider** | Healthier people are sought |

#### The partial fix, and its weak point

You met **risk adjustment** with insurers. Here it means expecting more deaths or costs from sicker patients, so that treating them is not punished.

**Worked example.** A hospital has 8 deaths and 8 expected deaths.

1. Observed ÷ expected = $8/8 = 1.0$, which is average.
2. Staff now record more illnesses for the same patients, so expected deaths become 10.
3. The ratio becomes $8/10 = 0.8$, or "20% better than expected."
4. Deaths prevented: **zero**.

Risk adjustment can shrink the reward for door 2 while creating a reward for door 3.

**Real case.** New York and Pennsylvania published heart-surgery "report cards." One study found surgery shifted toward healthier patients and away from sicker ones. It also found a benefit: more of the sicker patients went to teaching hospitals. On balance, the authors concluded there were higher resource use and worse outcomes, especially for sicker patients. [nber](https://www.nber.org/index%2Ephp/digest/jan02/health-care-report-cards-may-fail-patients)[kellogg.northwestern.edu](https://www.kellogg.northwestern.edu/academics-research/research/detail/2003/is-more-information-better-the-effects-of-report-cards/?p=1)

> [!question] Checkpoint 2  
> A plan paid by capitation holds its sign-up events on the fourth floor of a building with no lift. Adverse or risk selection?

> [!check]- Answer & Why  
> **Risk selection.** The *plan* is shaping who joins. **[Inference]** People who can climb four floors are likely healthier on average, while the payment per person may not fall to match.

---

### First-Principles Mechanism and the Big Misconception

**Why gaming happens:** health is hard to observe, so the payer pays for a stand-in. A gap opens between the stand-in and health. **[Inference]** When a shortcut through that gap is cheaper than real improvement, the reward pulls effort toward it.

#### Predict, refute, repair

> [!question] Predict  
> "If we pay hospitals for measured quality, patients will get better care." True, false, or unproven?

> [!check]- Answer & Why  
> **False as a guarantee.** It *can* help, but payment alone does not ensure it. The two cases below show different problems.

**Refute, case 1: little happens.** A six-year US hospital bonus program (Premier) was compared with non-participants. 30-day death rates did not differ (11.82% against 11.74%). Hospitals joined voluntarily, so this was not a randomized test. A co-author noted that the incentives were small and outcomes were not the main focus. [the-hospitalist](https://the-hospitalist.org/hospitalist/article/125143/itl-physician-reviews-hm-relevant-research/4)[hsph.harvard.edu](https://www.hsph.harvard.edu/news/press-releases/pay-for-performance-patient-outcomes/)

**Refute, case 2: the score may overstate the gain.** A US program penalized hospitals for high readmission rates. An **observation stay** (watched in hospital without formal admission) does not count in those rates. A 2022 analysis found that counting these stays shrank the drop for targeted conditions from 1.48 to 0.66 percentage points. That is from about 15 fewer per 1,000 to about 7. [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9672971/)[nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/PMC9672971)

This is disputed. A 2016 study did not find that observation stays accounted for the decline. A separate analysis reported that allowing for a change in coding cut the decline by 48 percent. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/26910198/)[scholars.harvard.edu](https://cutler.scholars.harvard.edu/resource/pdf-96)

**Repair:** "Paying for a measure changes behavior *around the measure*. Whether health improves must be checked separately."

#### Boundary conditions

**[Inference]** Gaming is not inevitable. Use this table as questions to ask, not as a guarantee:

| Gaming is easier when | Gaming is harder when |
| --- | --- |
| The provider chooses patients | Patients are assigned and all are counted |
| The provider records its own success | Someone independent verifies |
| The score is far from real health | A patient-important outcome is tracked too |
| A single cutoff decides all the money | Reward rises gradually with improvement |

---

### Contrasting Cases

**[Inference]** These three scenarios are invented.

|  | A: Survival bonus | B: Member drive | C: Non-example |
| --- | --- | --- | --- |
| Setup | Bonus for higher 5-year cancer survival | Capitated clinic advertises only at marathons | Bonus for blood pressure control |
| Response | Screens to diagnose earlier | Enrolls mostly fit people | Adds nurse follow-up for all assigned patients |
| What moves | Survival from diagnosis | Cost per member | Independently checked readings |
| Problem | Lead time can raise survival with no later death | Risk selection | Not gaming on this evidence |
| Check | Disease-specific and all-cause death rates | Who joined, and who left or was refused? | Do strokes fall versus a comparison group? |

Case A shows why **more screening and longer measured survival do not by themselves mean lives saved**. Case C shows that a rising score is not automatically suspicious.

#### Your routine for any scored proposal

1. What exactly is on the top and bottom of the score?
2. For each of doors 2 to 4, what is the cheapest route?
3. Which important thing is not being counted?
4. What independent check and comparison group would reveal real improvement?

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, why can a score rise while nobody gets healthier?

> [!check]- Answer & Why  
> The score only stands in for health. Changing who is counted, what is recorded, or where effort and timing go can move the stand-in without moving health. A reward gives a reason to do so.

> [!question] 2. Discrimination  
> Label each: target gaming by recording, risk selection, adverse selection, or none of these.
>
> - (a) People expecting surgery buy the most generous plan.
> - (b) A surgeon paid on death rates declines frail patients.
> - (c) A hospital relabels "cough" as "pneumonia with complications" to get a higher payment.
> - (d) A clinic's infections fall after staff start washing hands, confirmed by outside testing.

> [!check]- Answer & Why
>
> - (a) **Adverse selection**: the buyer chooses using knowledge of their own risk.
> - (b) **Risk selection**: the provider chooses whom to treat.
> - (c) **Gaming by recording (upcoding)**, assuming the patient's condition did not justify the new label.
> - (d) **None**: care changed and an outside check supports the result. A comparison group would strengthen the claim that handwashing caused it.

> [!question] 3. Novel transfer  
> A health agency pays clinics a bonus if at least 90% of tuberculosis patients *who start treatment there* finish it successfully. List three cheap ways to hit this without curing more people, and one safeguard.

> [!check]- Answer & Why  
> **[Inference]** Possible routes:
>
> - Avoid starting patients who seem likely to drop out (door 2).
> - Send hard cases elsewhere before they are registered (door 2).
> - Record treatment as finished without checking (door 3).
>
> A safeguard is to count **everyone diagnosed** in the clinic's area and verify a random sample of "successes." This works like intention-to-treat: people cannot quietly vanish from the bottom of the fraction. It reduces the openings but does not remove them, since a clinic could still under-record diagnoses.

> [!question] 4. Spiral link  
> A headline says: "Bonus scheme cuts readmissions 25%!" The rate went from 20 to 15 per 100. State the absolute change. Then say why this, even if accurately recorded, may not show patients are better off.

> [!check]- Answer & Why  
> The absolute drop is **5 per 100**; 25% is the relative drop ($5/20$). Readmission is a stand-in. **[Inference]** Some patients who needed to return may have been kept out, so check deaths, emergency and observation visits, and patient mix. Without a comparison group, the fall might also have happened anyway. The reward can also feed a reinforcing loop: if relabelling earns money, relabelling is likely to spread unless a check pushes back.

---

### Retention Anchors

**Primitives**

- **Pay-for-performance:** money added or removed according to a score.
- **Bundled payment:** one price for a whole episode.
- **Target gaming (Goodhart):** the score improves without matching health gain.
- **Risk selection:** the provider or insurer picks favorable people.

**Causal edges**

- Reward on a stand-in → effort toward moving the stand-in.
- Fixed price → reason to save, which may come from better care, less care, or easier patients.
- Risk adjustment → less reason to avoid the sick, but more reason to record sickness.

**Refuted misconceptions**

- "Paying for quality guarantees quality." It does not.
- "A better score means healthier patients." Check who was counted, what was recorded and what was left out.
- "Longer survival after screening means lives saved." Check death rates.

**One line to keep:** When money follows a number, ask for the cheapest way to move the number.
