## Study Designs as Comparison Machines

### Advance Organizer

You already know that a difference between two groups can mislead. This unit asks a prior question: **how were those two groups built?**

A study's **design** is its plan for who gets counted, when, and in what order. Think of each design as a machine that builds a comparison. How the machine is built decides which numbers it can honestly produce and how it tends to break.

Three ideas you will reuse:

- **Who got counted:** the way people enter a study, get measured, or drop out can create a difference by itself.
- **Improvement on its own:** without a comparison group followed over the same period, natural recovery and similar effects can look like treatment effects.
- **Risk and odds:** risk is "sick out of everyone," odds is "sick against not sick," and a ratio compares two of either.

Two more words are needed. An **exposure** is the thing whose effect we are asking about (a tablet, a food, a job). An **outcome** is what might follow from it (a disease, a death).

All four designs here are **observational**: the researcher assigns nothing and only counts what people already do.

> [!question] Entry Prediction  
> Researchers gather 120 people who have a kidney condition and 240 people who do not. They ask each whether they used a certain heartburn tablet.
>
> In the study, 88 people used the tablet, and 40 of those have the condition.
>
> What is a tablet user's chance of getting the condition: about 45%, about 2%, or impossible to tell from this study? Commit before reading on.

> [!check]- Answer & Why  
> **Impossible to tell from this study alone.** The researchers *decided* to include 120 sick and 240 not-sick people. The figure 40 out of 88 depends on that decision. Had they recruited more healthy people, it would shrink, although nothing about the tablet had changed. The town below shows that the real risk is 2%.

---

### Intuition to Formalism (Concreteness Fading)

#### One town, fully visible

Imagine we could see everything about a town of 10,000 adults over 5 years. These numbers are invented for teaching.

|  | Got the condition | Did not | Total |
| --- | --- | --- | --- |
| Used the tablet | 40 | 1,960 | 2,000 |
| Did not use it | 80 | 7,920 | 8,000 |
| **Total** | **120** | **9,880** | **10,000** |

No real researcher gets this view for free. Each design looks at the town through a different window.

```mermaid
flowchart TB
  subgraph C["Cohort: sort by exposure, then follow"]
    C1["Users and non-users"] -->|"follow forward in time"| C2["Who gets sick?"]
  end
  subgraph K["Case-control: sort by outcome, then look back"]
    K1["Sick and not sick"] -->|"look back in time"| K2["Who used the tablet?"]
  end
  subgraph X["Cross-sectional: one snapshot"]
    X1["People picked regardless of either"] -->|"ask once"| X2["Tablet use and condition now"]
  end
  subgraph E["Ecological: one row per group"]
    E1["Town's share using tablet"] ---|"compare across towns"| E2["Town's rate of condition"]
  end
```

#### Window 1: the cohort study (worked example)

A **cohort study** sorts people by **exposure**, then follows them to see who develops the outcome.

1. **Sort:** 2,000 users and 8,000 non-users, none with the condition yet. *Why:* starting disease-free means the exposure is recorded before the outcome.
2. **Follow:** count new cases over 5 years. *Why:* this gives each group its own honest denominator.
3. **Compute risks:** users $40/2000$, or 20 per 1,000. Non-users $80/8000$, or 10 per 1,000.
4. **Compare:** risk ratio $= 20/10 = 2$. Absolute difference $= 10$ extra cases per 1,000 over 5 years.

A cohort need not take 5 years of waiting. Researchers can use old records, as long as they sort people by the past exposure and trace them forward to the outcome.

#### Window 2: the case-control study (worked example)

A **case-control study** sorts people by **outcome**, then looks back at exposure. **Cases** have the condition. **Controls** do not. (Here "control" means *not sick*, not "untreated.")

Why do this? If a condition strikes 1 in 10,000 people, following 10,000 people might yield a single case. Starting from the cases is far quicker.

1. **Collect cases:** all 120. Of these, 40 used the tablet and 80 did not.
2. **Pick controls:** 240 people without the condition, chosen without regard to tablet use. About 20% of them are users, as in the town: 48 users and 192 non-users.
3. **Compute exposure odds:** cases $40/80 = 0.5$. Controls $48/192 = 0.25$.
4. **Compare:** odds ratio $= 0.5/0.25 = 2$.

The study recovered the town's relative effect using 360 people instead of 10,000.

> [!question] Faded step: double the controls  
> Now pick 480 controls: 96 users and 384 non-users. The cases stay at 40 users and 80 non-users.
>
> Compute (a) the odds ratio and (b) the "share of users who are sick" inside the study. Which one moved?

> [!check]- Answer & Why  
> (a) $(40/80) \div (96/384) = 0.5 / 0.25 = 2$. **Unchanged.**
>
> (b) $40/(40+96) = 29\%$, down from $40/88 = 45\%$.
>
> **Why:** doubling the controls doubles both control numbers, so their *odds* stay the same. But it adds people to the "users" row without adding any sick ones, so the share changes. That share measures the researcher's recruiting, not the tablet.

#### Window 3: the cross-sectional survey

A **cross-sectional survey** looks at exposure and outcome **at one point in time**, in people picked without sorting on either.

Suppose on survey day 30 per 1,000 users and 15 per 1,000 non-users *currently have* the condition. These are **prevalences** (base rates). They include old cases and leave out anyone who has already died or recovered, so they are not the chance of *newly* getting it.

The snapshot also cannot show which came first. Perhaps early kidney trouble upsets the stomach, and *that* is why people take the tablet.

#### Window 4: the ecological comparison

An **ecological comparison** uses **groups** as its data points: towns, countries, or years. For our town it records only two facts: 20% use the tablet, and 12 per 1,000 got the condition.

In table form, the inside is blank:

|  | Got the condition | Did not | Total |
| --- | --- | --- | --- |
| Used the tablet | ? | ? | 2,000 |
| Did not use it | ? | ? | 8,000 |
| **Total** | 120 | 9,880 | 10,000 |

Anywhere from 0 to all 120 of the sick people could be tablet users. The totals cannot say.

#### The abstract rule

Before accepting any number from a study, check three things:

1. **Denominator:** did the world fill it in, or did the researcher choose its mix?
2. **Time order:** do the data show that the exposure came first?
3. **Unit:** is each row a person or a group?

| Design | Starts from | Can report | Cannot report on its own | Especially exposed to |
| --- | --- | --- | --- | --- |
| Cohort | Exposure | Risk, rate, risk ratio, absolute difference, hazard ratio | Proof of cause | Confounding, loss to follow-up, unequal checking for disease |
| Case-control | Outcome | Odds ratio, share exposed among cases and controls | Risk, prevalence, absolute difference | Poorly chosen controls, recall bias, confounding |
| Cross-sectional | A moment | Prevalence, ratio or difference of prevalences | New-case risk, time order | Reverse causation, missing the dead or recovered, who responds |
| Ecological | Groups | Group rates and how they move together | Any individual's risk | Differences between groups, leaping from group to person |

---

### First-Principles Mechanism & Misconceptions

#### Why the odds ratio survives

Label the town table $a$ (exposed, sick), $b$ (exposed, not sick), $c$ (unexposed, sick), and $d$ (unexposed, not sick).

$$
\text{OR} = \frac{a/c}{b/d} = \frac{ad}{bc} = \frac{a/b}{c/d}
$$

The left side compares **exposure odds** (what a case-control study sees). The right side compares **disease odds** (what we care about). They are the same number.

If the researcher keeps only a fraction of the non-sick, $b$ and $d$ shrink by that same fraction, and it cancels. This requires controls who come from the same population as the cases and are chosen without regard to exposure.

**Boundary condition:** the odds ratio is close to the risk ratio when the outcome is rare. In the town they are 2.02 and 2.00. If risks were 60% and 30%, the risk ratio would still be 2, but the odds ratio would be 3.5.

#### Misconception 1: "A case-control study tells you what share of exposed people get sick"

> [!question] Predict  
> A headline says: "Study of 360 people: 45% of tablet users had kidney disease." What is wrong, and what extra fact would let you estimate a user's risk?

> [!check]- Answer & Why  
> **Refute:** 45% came from the ratio of cases to controls that the researchers chose. With 480 controls it becomes 29%. The town's true 5-year risk is 2%.
>
> **Repair:** report the odds ratio of 2, then bring in a **baseline risk** from another source, such as a cohort. Here it is 10 per 1,000. Since the condition is rare, users' risk is about $2 \times 10 = 20$ per 1,000, if the link is causal.
>
> "Doubles the risk" is not your personal chance. It means 10 extra cases per 1,000 users over 5 years at this baseline.

#### Misconception 2: "A pattern across countries must hold for individuals"

> [!question] Predict  
> Two towns of 1,000 people each:
>
| Town | Users: sick / total | Non-users: sick / total |
| --- | --- | --- |
| A | 1 / 200 | 8 / 800 |
| B | 18 / 600 | 24 / 400 |
>
> First find each town's share of users and overall rate. Then compare users with non-users *inside* each town.

> [!check]- Answer & Why  
> **Across towns:** A has 20% users and 9 sick per 1,000. B has 60% users and 42 per 1,000. More tablets go with more disease.
>
> **Inside towns:** A is 5 per 1,000 for users against 10 for non-users. B is 30 against 60. In **both**, users have *half* the risk.
>
> **Why:** Town B has more disease in users and non-users alike, perhaps because its people are older. Town is tied to both tablet use and disease, so it acts as a confounder. Looking within each town is stratification.

This leap from groups to people is often called the **ecological fallacy**. A well-known real example: countries that ate more fat had more breast cancer deaths, but large studies following individual women found little or no link. Countries differ in many other ways, including wealth, body weight, and childbearing patterns.

Ecological comparisons still have uses. They can raise questions, track outbreaks over time, and describe effects of policies applied to whole populations. They just cannot say *which people* were affected.

---

### Contrasting Cases

**Two outbreaks, two machines.**

**A. Wedding reception.** All 150 guests are on a list. Of 60 who ate the seafood salad, 30 fell ill. Of 90 who did not, 9 fell ill.

**B. Citywide outbreak.** There is no list of everyone at risk. Investigators interview 30 ill people and 60 well people. Sprouts had been eaten by 24 of the ill and 18 of the well.

> [!question] Predict  
> Name each design and compute the comparison it can honestly report.

> [!check]- Answer & Why  
> **A is a cohort**, traced from records and memory after the fact. Guests are grouped by what they ate. Risks are 50% and 10%, so the risk ratio is 5.
>
> **B is a case-control study.** People are grouped by illness. The odds ratio is $(24/6) \div (18/42) \approx 9.3$. It cannot say what share of sprout eaters fell ill.
>
> **Why they differ:** A has a complete list that supplies real denominators. B does not. Both can be exposed to recall bias, since ill people may search their memories harder.

**Non-example and look-alikes:**

| Claim | What it is | Why |
| --- | --- | --- |
| "40 of 50 kidney patients used the tablet" | **Not a comparison** | With no people without the condition, you cannot know whether 80% is unusual |
| "People who chose screening died less over 10 years" | Cohort | Time order is present, but attendees may already be healthier. This alone does not show that screening saves lives |
| "Regions with more screening record more cancer" | Ecological | It cannot show who was screened or diagnosed, and extra diagnoses may be overdiagnosis |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a case-control study can report an odds ratio but not a risk.

> [!check]- Answer & Why  
> The researcher sets how many sick and not-sick people enter. Any share "sick among the exposed" therefore depends on that choice. Exposure odds *within* cases and *within* controls do not depend on it, and their ratio equals the disease odds ratio.

> [!question] 2. Discrimination  
> Name each design and one major weakness.
>
> - (a) A one-day questionnaire finds that people with back pain exercise less.
> - (b) Thirty countries' average salt intake is plotted against their stroke death rates.
> - (c) Using old job records, workers who handled a solvent and office staff are traced for later illness.
> - (d) People with a rare cancer and people without it are asked about childhood exposures.

> [!check]- Answer & Why
>
> - (a) **Cross-sectional.** Time order is unknown: pain may cause less exercise.
> - (b) **Ecological.** The people eating more salt may not be the people having strokes.
> - (c) **Cohort**, despite using old records, because sorting is by exposure. Factory and office workers may differ in smoking or income.
> - (d) **Case-control.** People with cancer may recall past exposures more thoroughly.

> [!question] 3. Novel transfer  
> A company tests its screening kit on 100 known patients and 100 healthy volunteers. It gets 90 true positives and 5 false positives, and advertises that "95% of positive results are correct."
>
> A separate cross-sectional survey puts prevalence at 10 per 1,000. What share of positives would be correct in general screening?

> [!check]- Answer & Why  
> The company built its groups by disease status, as a case-control study does. It *chose* a 50% prevalence, so $90/95$ is not a real-world predictive value.
>
> Per 10,000 people: 100 are diseased, giving 90 true positives. Of 9,900 without disease, 5% test positive, giving 495 false positives. The positive predictive value is $90/585 \approx 15\%$.
>
> Even this may be optimistic. Obvious patients and healthy volunteers can make a test look sharper than it is (spectrum effect).

> [!question] 4. Spiral link: ratios and who got counted  
> A case-control study reports an odds ratio of 3 for a rare side effect. The baseline risk is 2 per 10,000.
>
> - (a) Turn "triples the risk" into absolute terms.
> - (b) In the kidney tablet study, what would happen if all controls came from a heartburn clinic?

> [!check]- Answer & Why
>
> - (a) About 6 per 10,000, which is 4 extra. If causal, the number needed to harm is about $10{,}000/4 = 2{,}500$ over the baseline's time period.
> - (b) Clinic controls would use heartburn tablets far more than the general population. If 60% did, their exposure odds would be $1.5$, and the odds ratio would be $0.5/1.5 \approx 0.33$. A harmful tablet would appear protective, purely because of who got counted.

> [!question] 5. Health-system transfer  
> A proposal states: "Countries with higher clinic fees spend less on health, so fees make patients skip unnecessary visits." What design is this, and what is missing?

> [!check]- Answer & Why  
> It is an **ecological comparison**. It does not show which patients skipped visits, or whether those visits were unnecessary. Countries also differ in income, age, and prices, and low spending might even be why fees are high.
>
> The claim also assumes patients are informed buyers who can safely judge what to skip. Testing it requires person-level data on who stopped coming and what happened to them.

---

### Retention Anchors

**Primitives**

- **Cohort:** exposure first, then follow to outcome.
- **Case-control:** outcome first, then look back at exposure.
- **Cross-sectional:** both at one moment.
- **Ecological:** groups are the data points.

**Causal edges**

- Researcher fixes the case-to-control mix → in-study "risk" is meaningless → use the odds ratio.
- Rare outcome → odds ratio ≈ risk ratio → add a baseline to get absolute effect.
- One snapshot → no time order → reverse causation stays open.
- Only group totals → inside of the table unknown → person-level pattern may differ or even reverse.
- People sort themselves → confounding can affect any of these designs.

**Refuted**

- ~~A case-control study shows what share of exposed people get sick.~~ Its shares depend on recruiting.
- ~~A pattern across countries must hold for individuals.~~ Group data do not link a person's exposure to that person's outcome.

**One question to carry:** *Who was sorted by what, when, and is each row a person or a group?*
