## After the Coin Flip: Quitters and Rule-Breakers

### Advance Organizer

**Where you are:** Chapter 7, Randomized Trials and A/B Tests, Unit 42 of 56.

**What you bring:**

- **Let a Coin Choose:** random assignment cuts the arrows from people's traits into their group, so hidden traits balance on average.
- **The Dieters Who Quit:** if dropout differs between groups, comparing only the people who finished can mislead.

**The problem:** A coin decides which group people are *put in*. It does not control what they *do* next. Some skip the pill, close the tutorial, or get the other group's treatment. What should the analyst do with them?

> [!question] Entry Prediction  
> In a large trial, men with heart disease were randomly given either a real drug or a **placebo** (a dummy pill with no active ingredient). Look only at the dummy group. Some men took most of their dummy pills, and others did not. Over five years, what do you predict?
>
> A. Both kinds of men died at about the same rate, because the pill does nothing.  
> B. The faithful pill-takers died less often.  
> C. The faithful pill-takers died more often.

> [!check]- Answer & Why  
> **B.** This was the Coronary Drug Project, published in 1980. It counted a man as faithful if he took at least 80% of his pills. Among men on the dummy, five-year death rates were 15.1% for the faithful and 28.3% for the rest.  
> [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/6999345/)  
> Swallowing more of an inert pill is very unlikely to be what saved them. A more believable story is that **the kind of man who keeps taking his pills already differs** from the kind who stops, perhaps in general health or other habits. If you chose A, you assumed that "took it" and "didn't take it" are comparable groups. No coin made those two groups. The men made them.

### Concrete-to-Abstract Model

#### The case: a tablet that does nothing

The numbers here are invented so that we can see the hidden truth.

A coin splits 2,000 people into a tablet group and a dummy group. Each group gets 600 sturdy and 400 frail people. Over a year, 10% of sturdy people and 30% of frail people visit a hospital, **whichever group they are in**.

The tablet tastes awful and upsets weak stomachs. Half of the frail people in the tablet group stop taking it. To keep things simple, everyone in the dummy group keeps going.

| Group | Sturdy visits | Frail visits | All visits |
| --- | --- | --- | --- |
| Dummy, everyone | 60 of 600 | 120 of 400 | 180 of 1,000 = **18%** |
| Tablet, everyone assigned | 60 of 600 | 120 of 400 | 180 of 1,000 = **18%** |
| Tablet, followers only | 60 of 600 | 60 of 200 | 120 of 800 = **15%** |
| Tablet, quitters | none | 60 of 200 | 60 of 200 = **30%** |

Drop the quitters and a useless tablet appears to cut hospital visits from 18% to 15%. Nothing happened to anyone's health. You removed 200 frail people from one side only.

#### Name what happened

**Non-compliance** means a person does not do what their assigned group called for. It runs both ways: assigned the treatment but not taking it, or assigned the comparison group but getting the treatment anyway.

It differs from **attrition** (dropout). A quitter in attrition is missing from your results. A rule-breaker may still be fully measurable: you can still find out whether they visited a hospital.

#### The picture

```mermaid
flowchart LR
    C(["Coin flip"]) --> A["Assigned group"]
    A --> T["Actually takes it"]
    H["Frailty (unseen)"] --> T
    H --> Y["Hospital visit"]
    T -. "only if the tablet works" .-> Y
    T --> F{{"Filter: keep followers only"}}
```

Read the arrows:

- Only the coin points into **Assigned group**. Comparing assigned groups is a fair test.
- Two things point into **Actually takes it**: the assignment and frailty. That makes it a **collider** (a shared effect of two causes).
- Keeping only followers selects on that collider. Among the people left, being in the tablet group is now linked with being less frail.

**Post-assignment filtering breaks randomization.** This means that removing or regrouping people based on anything that happens *after* the coin flip throws away the coin's guarantee. The hidden traits the coin balanced can come back as confounders.

#### The fix

**Analyze as assigned**, usually called **intention-to-treat**: count every person in the group the coin gave them, whatever they did afterward. In the table, that is 18% against 18%, which is the truth here.

> **The invariant:** The coin makes the *assigned* groups comparable. It makes no promise about any group that people's own behavior helped to build.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the answer flips

Keep the same people, but now let the tablet be slightly **harmful**: it adds 2 percentage points of risk to anyone who keeps taking it. Quitters get no harm. Treat the percentages as long-run risks, with luck set aside.

**Step 1. Count the dummy group.**  
$60 + 120 = 180$ visits out of 1,000, so 18%.  
*Why:* this shows what happens without the tablet.

**Step 2. Count everyone assigned the tablet.**

| Who | People | Risk | Visits |
| --- | --- | --- | --- |
| Sturdy, took it | 600 | 12% | 72 |
| Frail, took it | 200 | 32% | 64 |
| Frail, quit | 200 | 30% | 60 |
| **All assigned** | **1,000** |  | **196 = 19.6%** |

*Why:* quitters stay in, so both groups still have the same 600/400 mix the coin gave them.

**Step 3. Compare as assigned.**  
19.6% − 18% = **1.6 points more visits**. The harm shows up.  
*Why it is below 2:* 200 of the 1,000 never got the harm, which waters down the gap.

**Step 4. Now see what dropping quitters does.**  
Followers have $72 + 64 = 136$ visits out of 800, or 17%. Against 18%, the harmful tablet looks **helpful**.  
*Why:* the followers are 3/4 sturdy, while the dummy group is only 3/5 sturdy. This is unequal case mix.

**Step 5. Check inside each slice.**  
Sturdy: 12% against 10%. Frail: 32% against 30%. The tablet is worse in **both** slices yet better when pooled, which is Simpson's paradox.  
*Why this check is not enough in real life:* we could slice by frailty only because this invented story lets us see it.

Regrouping people by what they actually took (reports call this **as-treated**) does even worse. The 800 takers have 17% visits. The 1,200 non-takers, made of the dummy group plus the quitters, have $240/1200 = 20\%$. The harmful tablet now seems to help by 3 points.

#### Faded practice: the tutorial test

An **A/B test** (a randomized trial run on a product) assigns 10,000 new app users by coin: 5,000 are shown a tutorial and 5,000 are not. The report says, "Users who finished the tutorial came back more often: 60% versus 40%!"

| Group | Users | Came back next week |
| --- | --- | --- |
| No tutorial | 5,000 | 2,000 |
| Tutorial assigned, finished | 3,000 | 1,800 |
| Tutorial assigned, skipped | 2,000 | 200 |

> [!question] Faded Step  
> **Given:** the report compared $1800/3000 = 60\%$ with $2000/5000 = 40\%$.
>
> 1. Which people did it remove, and did the removal happen before or after the coin flip?
> 2. Compute the as-assigned comparison: ___ % against ___ %.
> 3. What may you conclude about showing the tutorial?

> [!check]- Answer & Why
>
> 1. It removed the 2,000 skippers, **after** the flip, and only from the tutorial group. The no-tutorial group still contains the people who *would have* skipped.
> 2. $(1800 + 200)/5000 = 40\%$ against **40%**.
> 3. This test shows **no gain from showing the tutorial**. The 60% figure is well explained by keener users both finishing tutorials and coming back. That does not prove the tutorial does nothing for any individual: it could help some people and hurt others. It does mean the report's causal claim does not hold.

#### Misconception repair

**"Excluding people who did not follow instructions gives the purest test."**

It sounds right because you want to test the *tablet*, and quitters barely got it. But a causal test needs two things: a difference in treatment **and** groups that would otherwise match. Filtering makes the treatment difference cleaner while damaging the match.

Three tempting rescues also fail:

| Tempting thought | Why it fails |
| --- | --- |
| "Followers did better, so following caused it." | An association among self-made groups can come entirely from a common cause. |
| "The p-value is tiny, so it's real." | A tiny p-value says luck alone is a poor explanation. It does not say which cause is at work. In the 1980 trial, the dummy-group gap had a p-value of about 0.00000000000000047, and it still was no evidence that dummy pills save lives. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/6999345/) |
| "A bigger study will fix it." | Run the worked example with 100 times as many people. Followers still show 17% against 18%. You get the same wrong answer with a smaller luck margin. |

Also, a small p-value from a fair as-assigned comparison still does not make a claim certain. False positives happen, especially when the idea was a long shot or many comparisons were tried.

#### Which way does the bias lean?

Think back to **Vitamin Fans and Sicker Patients**: ask who ends up taking the treatment.

| Who stops or switches | Followers-only tends to make the treatment look |
| --- | --- |
| Frailer people stop the treatment | Better than it is (healthy-user pattern) |
| People who feel recovered stop, sicker ones continue | Worse than it is |
| Worsening people in the comparison group switch to treatment | Worse, if you regroup by what they got (sicker people get treated) |

These are predictions about direction, assuming the other group is not filtered in the same way. Real studies can have several of these at once.

### Exit Check (Production & Transfer)

> [!question] Explain It  
> A friend says, "Those people never took the pill. Keeping them in is silly." Reply in two or three sentences, using the words **coin** and **after**.

> [!check]- Answer & Why  
> A good answer: "The **coin** made the two assigned groups match on average, including on traits we can't see. Who keeps taking the pill is decided **after** the flip and may depend on those traits, so removing non-takers can leave two groups that no longer match."
>
> The key link is *filter on behavior → behavior depends on a trait → trait affects the outcome*. "It reduces the sample size" misses the point, since a huge filtered sample can still be biased.

> [!question] New Case  
> Patients with a heart problem are assigned by coin to surgery or medicine, 2,000 each. Everyone assigned surgery has it. In the medicine group, 500 get worse and are moved to surgery. Every patient is followed for two years.
>
| Group | Patients | Bad outcomes |
| --- | --- | --- |
| Assigned surgery | 2,000 | 300 |
| Assigned medicine, stayed on it | 1,500 | 200 |
| Assigned medicine, moved to surgery | 500 | 200 |
>
> A headline says: "Medicine beats surgery: 13% bad outcomes against 20%." The 20% counts everyone who had surgery. Does the claim hold? What would you report instead?

> [!check]- Answer & Why  
> **The claim does not hold.** The headline regrouped people by treatment received:
>
> - Surgery: $(300 + 200)/2500 = 20\%$
> - Medicine: $200/1500$, about 13%
>
> The patients who were getting worse were moved **out of** medicine and **into** surgery. That flatters medicine and burdens surgery.
>
> **As assigned:** surgery $300/2000 = 15\%$, medicine $(200 + 200)/2000 = 20\%$. Being assigned to surgery led to fewer bad outcomes, by 5 percentage points. The rough luck margin for 2,000 people is about 2 points, so luck is an unlikely explanation for a gap this size.
>
> **Say it precisely:** this compares "start with surgery" against "start with medicine, and switch if needed." It is not a comparison of surgery for all against medicine with no surgery ever.
>
> Deleting the switchers would not help either. It would give 15% against 13% and again favor medicine, because the worst-off patients vanish from one side only.

### Retention Anchors

**Core ideas**

- **Non-compliance:** people do not do what their assigned group called for.
- **Intention-to-treat:** analyze everyone as assigned.
- **Post-assignment filtering:** removing or regrouping by later behavior can undo randomization.

**Causal edges**

- Coin → assigned group, with nothing else pointing in.
- Assigned group → what people actually do ← hidden traits → outcome.
- Selecting on "what people actually do" links the assigned group to those hidden traits.

**Boundary conditions**

- **It answers a specific question.** As-assigned analysis estimates the effect of being *assigned* (offered, told, shown). It does not by itself give the effect of actually taking the treatment.
- **Watering down cuts both ways.** Heavy non-compliance can shrink real benefits *and real harms* and lower the study's power. "No difference" is then weak reassurance.
- **You still need outcomes.** If quitters also vanish from the records, you are back to the attrition problem, and keeping their names in a group does not restore their data.
- **Filtering is not always biased, but it is no longer protected.** Selecting on something fixed *before* the flip, such as age at sign-up, keeps a randomized comparison within that slice. Trying many slices still raises the chance of a false alarm.
- **Adjustment is not a coin.** Headlines that say a study "controlled for" traits (often using a method called regression) hold only *listed, measured* traits fixed. In the 1980 trial, adjusting for 40 starting characteristics still left a 9.4-point gap between faithful and unfaithful dummy takers. A later re-analysis also used information gathered during follow-up and newer methods, and shrank the gap to 2.5 points (95% range: −2.1 to 7.0). So careful adjustment can help a great deal, but its success depends on having measured the right things, which the data alone cannot promise. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC4942353)
