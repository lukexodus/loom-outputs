## What Gets Skipped When Patients Pay?

### Advance Organizer

**Where you are:** Chapter 7, *Why Health Care Is Not a Normal Market*, Unit 47 of 56.

**What you bring:**

- **The free-visit case:** when someone else pays the bill, people tend to use more care (moral hazard).
- **Randomization:** assigning people to groups by chance makes the groups alike on average, so later differences can be credited to what was assigned.

**The problem this solves:** A proposal says, "Make patients pay something and the waste will disappear." By the end you can test that claim by asking how much use falls, *which* care falls, and who is harmed.

> [!question] Entry Prediction  
> A clinic that used to be free starts charging for every visit and medicine. Some of its care helps a lot and some helps very little. Which falls more, and why? Commit to an answer before opening the box.

> [!check]- Answer & Why  
> A tempting answer is "the unhelpful care, because people skip what they don't need." That requires patients to know which care they need, and to act on it. The best randomized evidence found that both kinds fell, by broadly similar proportions. The fee gives a reason to skip *something*, but it carries no information about *what* is safe to skip.

---

### Concrete-to-Abstract Model

#### A grounded case

Ben has three things on his list this month:

1. Blood pressure pills. He feels fine without them.
2. An antibiotic for a common cold. His nose is miserable, but antibiotics do not treat colds.
3. A scan for a week-old backache with no warning signs.

Now each one costs him money. A reasonable guess is that he drops the pills first, because skipping them does not hurt *today*. The thing that would help him most may be the easiest to give up.

#### Words for the bill

**Cost sharing** is the part of a medical bill that the patient pays. It comes in three common forms.

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Deductible** | You pay all costs up to this amount each year, before the insurer starts paying | First $500 |
| **Copayment** | A fixed fee per visit or item | $20 per visit |
| **Coinsurance** | A percentage of the bill | 20% |

**Worked bill.** Your plan has a $500 deductible, then 20\% coinsurance. Your first care this year is an $800 scan.

- You pay the first $500, because the deductible is unmet.
- On the remaining $300 you pay $0.20 \times 300 = \$60$.
- You pay **$560** and the insurer pays **$240**.

Part of any "saving" to an insurer is just cost moved onto patients. Total spending falls only if the care used, or its price, changes.

#### Two more ideas

**Price response of care use** is how much use changes when the patient's price changes. For example, if visits fall from 100 to 80 after a fee, use fell 20%.

**High-value care** gives a large health benefit for what it costs and risks. **Low-value care** gives little or none, or does more harm than good. Value depends on the match between service and patient. A drug with a large absolute risk reduction after a heart attack may offer very little to someone at low baseline risk.

#### The experiment

The RAND Health Insurance Experiment randomly assigned people under 65 to insurance plans, including free care and plans with 25%, 50% or 95% coinsurance. The cost-sharing plans capped yearly out-of-pocket spending, with lower limits for poorer families. [rand](https://www.rand.org/pubs/research_briefs/RB9174.html)

The price response was clear. Compared with free care, spending was about 20% lower at 25% coinsurance and about 30% lower at 95%. This came mainly from people not starting care; once they were in, the cost of an episode changed only modestly. [rand](https://www.rand.org/pubs/research_briefs/RB9174.html)

Which care was dropped? Each figure below is the predicted percentage of adults with at least one episode of that kind of care in a year. The last two columns are calculated from the first two. [rand](https://www.rand.org/pubs/research_briefs/RB9174.html)

| Effectiveness of care | Free | Cost sharing | Absolute drop (points) | Relative drop |
| --- | --- | --- | --- | --- |
| Highly effective: acute (short-term illness) | 28 | 19 | 9 | 32% |
| Highly effective: acute or chronic | 17 | 13 | 4 | 24% |
| Highly effective: chronic (long-term illness) | 13 | 11 | 2 | 15% |
| Quite effective | 23 | 18 | 5 | 22% |
| Less effective | 30 | 19 | 11 | 37% |
| Rarely effective | 11 | 7 | 4 | 36% |
| Rarely effective, self-care works as well | 39 | 29 | 10 | 26% |

The rows are not identical, but there is no clean filter. Highly effective acute care fell about as sharply as rarely effective care. RAND's summary was that effective and less effective services fell in roughly equal proportions. [rand](https://www.rand.org/pubs/research_briefs/RB9174.html)

#### The structure

```mermaid
flowchart TD
    A[Patient pays more at point of care] --> B{Same charge on all care}
    A --> C{Charge matched to value}
    B --> D[Low-value care falls]
    B --> E[High-value care also falls]
    D --> F[Spending down, some harm avoided]
    E --> G[Health risk, mainly for sicker and poorer people]
    C --> H[Little or no charge for high-value care]
    C --> I[Higher charge for low-value care]
    H --> J[Useful care protected]
    I --> K[Waste discouraged]
```

The lower-right branch is a **design goal**, often called *value-based insurance design*. It has to be tested, not assumed.

> **Invariant:** A price changes *how much* care people use. It protects health only if the design also controls *which* care changes, and *for whom*.

#### Why this is not like buying mangoes

| Question | Mangoes | Medical care |
| --- | --- | --- |
| Does a higher price reduce buying? | Usually | Usually |
| Can the buyer easily judge what is being given up? | Often: taste, ripeness | Often not: a silent risk cannot be felt |
| Is buying less a safe sign of less waste? | Reasonably | No |

Care does respond to price, as other goods do. What fails is the assumption that the buyer's cutbacks reveal what was medically worthless.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example (invented numbers)

A clinic adds a flat fee. Clinicians sort its monthly visits by value, using the same rules before and after.

| Visits per month | Before | After |
| --- | --- | --- |
| High-value | 600 | 480 |
| Low-value | 400 | 300 |
| Total | 1,000 | 780 |

The manager announces: "We cut 22% waste."

**Step 1: Find the total drop.** $220/1000 = 22\%$.  
*Why:* this is the price response. It says nothing yet about waste.

**Step 2: Find the drop within each kind.** High-value: $120/600 = 20\%$. Low-value: $100/400 = 25\%$.  
*Why:* each group needs its own denominator to show how hard the fee hit it.

**Step 3: Switch denominators.** Of the 220 lost visits, $120/220 \approx 55\%$ were high-value.  
*Why:* "Which fell faster?" and "What did we mostly lose?" are different questions. Low-value visits fell slightly faster, yet most lost visits were useful ones.

**Verdict:** Use fell 22%. That is not a 22% cut in waste. Before believing the fee caused even the drop in use, you would also want a concurrent control group.

#### Faded example: remove the fee where value is high

The MI-FREEE trial studied people recently discharged after a heart attack. It randomly assigned insurance-plan sponsors to full or usual prescription coverage for key preventive drugs. Full coverage meant no patient charge for them. [acc](https://acc.org/Latest-in-Cardiology/Journal-Scans/2011/11/16/08/44/Full-Coverage-for-Preventive-Medications-After-Myocardial-Infarction)

A first major blood-vessel event, such as another heart attack or a stroke, was a secondary outcome. It occurred in 11.0% with full coverage and 12.8% with usual coverage. [tctmd](https://www.tctmd.com/news/mi-freee-free-post-mi-drugs-reduce-events-costs)

> [!question] Complete steps 2 to 4  
> **Step 1 (done):** Absolute risk reduction $= 12.8 - 11.0 = 1.8$ percentage points over the follow-up period.  
> **Step 2:** Find the relative risk reduction.  
> **Step 3:** Find the number needed to treat. Here, that means the number given full coverage to prevent one first event.  
> **Step 4:** The *primary* (main planned) outcome combined major vessel events with procedures to reopen blocked arteries. Its rates were 17.6 versus 18.8 per 100 person-years, with a hazard ratio of 0.93 (95% confidence interval 0.82 to 1.04). What must your verdict say? [blogs.nejm.org](https://blogs.nejm.org/cardioexchange/2011/11/14/mi-freee-how-much-do-free-medications-really-cost)

> [!check]- Answer & Why  
> **Step 2:** $1.8/12.8 \approx 14\%$. This is a share of the starting risk. It does *not* mean 14 of every 100 patients benefit.
>
> **Step 3:** $100/1.8 \approx 56$. About 56 people need full coverage, over the trial period, for one fewer to have a first event.
>
> **Step 4:** The main planned result was not clearly different from no effect, because the interval includes 1. The secondary result is encouraging but weaker evidence, since looking at several outcomes gives more chances for a lucky finding.
>
> Also, the share of patients taking their drugs reliably rose only 4 to 6 percentage points. Price was one barrier among several. [acc](https://acc.org/Latest-in-Cardiology/Journal-Scans/2011/11/16/08/44/Full-Coverage-for-Preventive-Medications-After-Myocardial-Infarction)

#### Misconception repair

❌ **"Charging patients more makes them drop only unnecessary care."**

✅ **Cost sharing can cut useful care along with low-value care, unless it is designed to tell them apart, and the design works.**

- **A high deductible at a large US firm.** This was not randomized: the firm moved its employees from free care to the new plan. Spending fell 11.8% to 13.8%. People cut potentially valuable care, such as preventive services, as well as potentially wasteful care, such as imaging. They showed no sign of learning to shop for lower prices over two years. [RePEc:oup:qjecon:v:132:y:2017:i:3:p:1261 1318 +2](https://econpapers.repec.org/RePEc:oup:qjecon:v:132:y:2017:i:3:p:1261-1318.)
- **Drug costs for 65-year-olds in the US.** Here birth month acted almost like a lottery for how soon drug costs jumped. People facing the jump sooner used fewer drugs and died more often. High-risk patients cut back more than low-risk patients on the drugs that would help them most. [econpapers.repec.org](https://econpapers.repec.org/RePEc:oup:qjecon:v:139:y:2024:i:4:p:2037-2082.)[nber](https://www.nber.org/index%2ephp/papers/w28439)

**"But RAND found no harm to health."** In general it found none, and that matters: not all extra care under free plans improved health. The exceptions were among the poorest and sickest 6%, where free care did better on blood pressure, vision, dental care and serious symptoms. [rand](https://www.rand.org/pubs/research_briefs/RB9174.html)

For people with high blood pressure, RAND projected about 10% lower mortality with free care. "Projected" means estimated from risk measures, not counted deaths. Recall *Better Number, Better Life?*: a change in a surrogate is weaker evidence than a change in the outcome patients care about. [rand](https://www.rand.org/pubs/research_briefs/RB9174.html)

**Limits of the RAND evidence:**

- Randomization protects the comparison only if people stay in their groups. Later reanalysis (Aron-Dine, Einav and Finkelstein, 2013) noted that families in less generous plans were more likely to decline or leave, which could bias the results.
- The trial ran from the 1970s to 1982. Medicine has changed greatly since, so applying its numbers today is a question of external validity. [rand](https://www.rand.org/pubs/research_briefs/RB9174.html)

**A design warning:** "Make all screening free" is not automatically value-based. Screening does not always save lives. A screening test belongs on the high-value list when its benefits, such as fewer deaths, outweigh false alarms and overdiagnosis in the people offered it.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain to a friend why the same fee on every service can lower spending and still be a poor way to remove waste.

> [!check]- Answer & Why  
> A strong answer links these steps: (1) a fee raises the patient's price, so people use less care; (2) the same fee does not mark which care is useful; (3) patients may not be able to judge this, especially for risks they cannot feel; (4) so useful and low-value care can both fall.
>
> "People are careless" is not needed. Someone short of money can make an understandable choice that still raises their health risk.

> [!question] 2. Judge a new proposal (invented numbers)  
> An insurer adds a $1,000 deductible for everyone. Comparing the year before with the year after:
>
> - Total spending fell 15%.
> - High-value services per 1,000 members fell from 800 to 640.
> - Low-value services per 1,000 members fell from 100 to 85.
> - Average blood pressure did not change.
>
> The insurer says, "We removed waste without harming health." Judge the claim, then propose a better design and test.

> [!check]- Answer & Why  
> **What was cut:** High-value use fell $160/800 = 20\%$. Low-value use fell $15/100 = 15\%$. Of the 175 services lost, $160/175 \approx 91\%$ were high-value. The waste claim is contradicted by the insurer's own figures.
>
> **Why causation is uncertain:** A before-and-after comparison has no concurrent control. Other changes during those years could explain part of the difference.
>
> **Why "no harm" is unsupported:**
>
> - An average can hide harm in sicker or poorer members.
> - Blood pressure is a surrogate and covers only one kind of risk.
> - One year is short for heart attacks, strokes or deaths.
> - No uncertainty range or sample size is given.
>
> **Better design:** Remove or lower charges for clearly high-value care, apply them to clearly low-value services, and limit out-of-pocket costs, especially for low-income and chronically ill members.
>
> **Better test:** Randomly assign plans with concealed allocation and analyze by original assignment. Plan the low-income and chronic-illness subgroups in advance. Track use by value level, patient-important outcomes, and both total and out-of-pocket spending over several years.

---

### Retention Anchors

**Core primitives**

- **Deductible:** what you pay before the insurer starts paying.
- **Copayment:** a fixed fee. **Coinsurance:** a percentage.
- **Price response:** how much use changes when the patient's price changes.
- **High-value versus low-value:** judged by benefit, harm and cost *for that patient*.

**Causal edges**

- Higher patient price → less care used.
- Same charge on everything → useful care can fall along with low-value care.
- Charge matched to value → may protect useful care, if the sorting is sound and people respond.

**Boundary conditions**

- Lower spending is not proof of less waste.
- "No average harm" is not proof that nobody was harmed.
- Effects depend on the size of the charge, spending caps, income, illness and the service.
- Free care is not automatically valuable care.

**Four questions for any cost-sharing proposal:** How much does use fall? Which care falls? Who gives it up? What happens to outcomes patients care about, compared with a fair control group?
