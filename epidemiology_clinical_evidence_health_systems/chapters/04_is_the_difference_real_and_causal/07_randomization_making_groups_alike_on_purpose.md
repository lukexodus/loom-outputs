## Randomization: Making Groups Alike on Purpose

### Advance Organizer

You are in the part of the course that asks whether a difference between groups is real and **caused** by the treatment. Your refresher from the last unit: a study design is a machine for comparing groups, and the comparison is only as fair as the way the groups were formed.

The problem is this. If people who take a pill differ from people who don't in *other* ways too, such as smoking, income or how sick they already are, you cannot tell whether the pill or those other things made the difference. In the coffee-and-smoking unit, you met these as **confounders**: third factors tangled up with both the exposure and the outcome.

This unit adds four tools:

| Tool | Plain meaning | When it acts |
| --- | --- | --- |
| **Random allocation** | Chance alone decides who goes in which group | Forming the groups |
| **Allocation concealment** | Nobody can see the next assignment in advance | While people are joining |
| **Blinding** | People don't know who got which treatment | After assignment |
| **Intention-to-treat** | Everyone is counted in the group they were assigned to | Analyzing results |

Here a **trial** means a study in which the researchers assign the treatment instead of just watching what people choose.

> [!question] Entry Prediction  
> Researchers want two groups that are alike in *every* way that affects heart attacks, including things nobody has thought to measure. Which method can do this?
>
> (a) An expert doctor carefully matches the groups on age, weight and smoking.  
> (b) Patients pick the group they prefer.  
> (c) A coin flip decides each patient's group.

> [!check]- Answer & Why  
> **(c).** The doctor can balance only what she measures and thinks to match. Patients' choices are tied to their habits, worries and health. A coin knows nothing about anyone, so it has no way to favor one group with any trait, measured or not. It balances them *on average*, not perfectly every time.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a pill that does nothing

The numbers here are invented. A clinic has 2,000 adults, and 600 of them smoke. Over 5 years, heart attacks happen to 20% of smokers and 10% of non-smokers. A new pill has **no effect at all**.

**If patients choose**, suppose health-minded people, who smoke less, tend to take the pill:

|  | Smokers | Non-smokers | Heart attacks | Risk |
| --- | --- | --- | --- | --- |
| Chose pill (1,000) | 150 | 850 | 30 + 85 = 115 | 11.5% |
| Chose no pill (1,000) | 450 | 550 | 90 + 55 = 145 | 14.5% |

The useless pill appears to cut risk by 3 percentage points. As a headline: "Pill cuts heart attacks by 21%!" ($3 / 14.5 \approx 0.21$).

**If a coin decides**, each smoker has the same chance of landing in either group, so we expect about 300 smokers in each:

|  | Smokers | Non-smokers | Heart attacks | Risk |
| --- | --- | --- | --- | --- |
| Coin said pill (1,000) | 300 | 700 | 60 + 70 = 130 | 13.0% |
| Coin said no pill (1,000) | 300 | 700 | 60 + 70 = 130 | 13.0% |

The fake benefit disappears.

#### Representational: which arrow gets cut

```mermaid
flowchart LR
    subgraph A["People choose"]
        H1["Smoking, stress, genes"] --> C1["Who takes the pill"]
        H1 --> O1["Heart attack"]
        C1 -.->|"pill effect?"| O1
    end
    subgraph B["Coin chooses"]
        K["Coin flip"] --> C2["Who takes the pill"]
        H2["Smoking, stress, genes"] --> O2["Heart attack"]
        C2 -.->|"pill effect?"| O2
    end
```

In the left picture, hidden traits push on both the choice and the outcome. In the right picture, the coin has **replaced** whatever used to drive the choice. Smoking still causes heart attacks, but it no longer steers anyone into a group.

#### Abstract: the invariant rule

> **Random allocation** means each participant's group is set by a chance process that nothing about the person can influence. So no trait, known or unknown, is *systematically* more common in one group. Any starting difference that remains is due to chance.

---

### First-Principles Mechanism & Misconceptions

#### "On average" is doing real work

A real coin will not give exactly 300 smokers per group. It might give 309 and 291. With 1,000 people per group, the count in one group will usually land within about 25 of 300.

Small trials are shakier. With 20 people, 6 of them smokers, split 10 and 10, there is about a 1 in 7 chance of a split of 5 smokers to 1, or even worse. The coin was fair; the groups still came out lopsided.

So randomization turns **built-in** differences into **chance** differences. Chance differences shrink, as a share of the group, when the sample grows. Your p-values and confidence intervals exist to judge how much chance could explain.

#### Misconception 1: "Randomized means participants were randomly picked from the public"

**Predict:** A trial enrolls 800 volunteers from one hospital and assigns them by computer. Is it randomized?

**Refute:** Yes. Two different chance processes get confused here:

|  | Random **sampling** | Random **allocation** |
| --- | --- | --- |
| Question it answers | Who gets into the study? | Which group does each participant join? |
| What it helps with | Study people resemble a larger population | Groups resemble **each other** |

**Repair:** A randomized trial can use unusual volunteers and still compare them fairly. Whether the same effect holds in people unlike those volunteers is a separate question.

#### The peeking problem: allocation concealment

A random list is useless if the person enrolling patients can read it. Suppose a nurse sees that the next slot is "new drug". A frail patient arrives, and she thinks, "not for him", so she sends him away and waits for a sturdier one. Each step feels kind, but the new-drug group is now healthier before anyone swallows a pill.

**Allocation concealment** means that whoever enrolls people cannot know or guess the next assignment until the person is firmly in the study. A common method is a central computer that reveals the group only after the patient is registered.

Alternating patients, using odd and even birth dates, or posting the list on a wall all fail, because the next assignment is predictable. Research looking back over many trials has found that poorly concealed ones tended to report larger benefits on average.

#### After the flip: blinding

The groups start alike, but knowledge can push them apart. **Blinding** keeps people from knowing who received what. The control group may get a **placebo**, a dummy pill that looks the same.

| Who is kept unaware | What it prevents |
| --- | --- |
| Patients | Different expectations, habits or reporting of symptoms |
| Doctors and nurses | Extra attention or extra treatments for one group |
| Outcome judges | Reading a borderline result in the hoped-for direction |

Concealment protects **who enters each group**. Blinding protects **what happens and what gets recorded afterward**. Blinding is sometimes impossible (you know whether you had surgery), and it matters most for judged outcomes such as pain. It matters less for death, which is hard to misread.

#### Misconception 2: "Dropping people who didn't follow instructions gives a truer result"

**Predict:** In a trial, some patients stop taking their pills. Would removing them show the drug's real effect more clearly?

**Refute:** The Coronary Drug Project tested a cholesterol-lowering drug, clofibrate, against placebo in men who had had a heart attack (results on adherence published in 1980). Five-year death rates:

|  | Drug group | Placebo group |
| --- | --- | --- |
| **Everyone, as assigned** | 20.0% | 20.9% |
| Took at least 80% of pills | 15.0% | 15.1% |
| Took less than 80% | 24.6% | 28.3% |

Men who faithfully took the **dummy pill** died far less often than men who didn't. The dummy pill cannot explain that. Faithful pill-takers were a different kind of patient, perhaps healthier to begin with or more careful in other ways.

Comparing faithful drug-takers (15.0%) with the whole placebo group (20.9%) would have produced a false benefit of about 28% in relative terms.

**Repair:** **Intention-to-treat analysis** counts every person in the group chance assigned them to, whether or not they followed through. Choosing to stop happens *after* the flip and is not random, so removing people for it puts self-selection back in.

#### What breaks, and what guards it

```mermaid
flowchart TD
    J["Person agrees to join"] --> R["Chance assigns a group"]
    R --> T["New treatment"]
    R --> C["Control"]
    T --> F["Follow everyone and record outcomes"]
    C --> F
    F --> A["Compare groups as assigned"]
    P["Risk: enroller peeks. Guard: concealment"] -.-> J
    K["Risk: knowledge changes behavior or judging. Guard: blinding"] -.-> F
    D["Risk: non-followers removed. Guard: intention-to-treat"] -.-> A
```

**Boundaries to remember.** Intention-to-treat answers, "What happens if we *prescribe* this?" If a drug truly works and many people skip it, this estimate will usually be smaller than the effect of actually taking it. It also needs outcomes for everyone: people who stop the pill must still be followed. If they vanish (**loss to follow-up**), no analysis method can fully restore the balance.

---

### Worked Example, Then Your Turn

#### Worked: a stroke-prevention pill over 3 years (invented numbers)

|  | Kept taking | Stopped | Everyone |
| --- | --- | --- | --- |
| Assigned pill | 40 strokes / 800 | 30 strokes / 200 | 70 / 1,000 |
| Assigned placebo | 56 strokes / 800 | 34 strokes / 200 | 90 / 1,000 |

1. **Use the groups as assigned**, because only those were formed by chance: 7.0% versus 9.0%.
2. **Absolute risk reduction:** $9.0 - 7.0 = 2.0$ percentage points.
3. **Relative risk reduction:** $2.0 / 9.0 \approx 22\%$. This is not each person's personal 22-point benefit.
4. **Number needed to treat:** $1 / 0.02 = 50$ people prescribed the pill for 3 years to prevent one stroke.
5. **Check chance:** the 95% confidence interval for the difference is about $-0.4$ to $+4.4$ points. A fair design has not ruled out that chance produced this gap.
6. **See what dropping would do:** removing only the pill group's stoppers gives $40/800 = 5.0\%$ against 9.0%. The apparent benefit doubles to 4.0 points, with no new evidence.

Removing stoppers from *both* groups is not safe either. People may quit a real pill (side effects, say) for different reasons than they quit a dummy, so those remaining may no longer match.

#### Faded: a screening invitation

Invented numbers: 20,000 adults are randomly split. Half are invited to screening and half are not. Deaths **from the disease** over 10 years:

| Group | People | Disease deaths |
| --- | --- | --- |
| Invited and attended | 5,000 | 10 |
| Invited, did not attend | 5,000 | 30 |
| Not invited | 10,000 | 40 |

A leaflet says: "Screening halves your risk of dying: 2 per 1,000 among those screened versus 4 per 1,000 among those not invited."

> [!question] Complete the analysis
>
> 1. Which two groups should be compared?
> 2. What is each group's death rate per 1,000?
> 3. Why did attenders look so good?

> [!check]- Answer & Why
>
> 1. **Everyone invited** versus **everyone not invited**, because chance formed those two groups. Attending was a personal choice.
> 2. Invited: $(10 + 30) / 10{,}000 = 4$ per 1,000. Not invited: $40 / 10{,}000 = 4$ per 1,000. **No difference.**
> 3. The **healthy-user effect**: here, people who attended were at lower risk than those who stayed away. Attenders' 2 and non-attenders' 6 per 1,000 average out to the same 4 seen without any invitation.
>
> These invented figures do not show that screening never works. They show that "screened people die less often" cannot by itself show that screening saves lives.

---

### Contrasting Cases

| Case | Random allocation? | Concealed? | Blinded? | Verdict |
| --- | --- | --- | --- | --- |
| **A.** Drug vs identical placebo, central computer, all counted as assigned | Yes | Yes | Yes | Strong protection against built-in differences |
| **B.** Knee surgery vs exercise therapy, central computer, outcome judge unaware of group | Yes | Yes | Partly: patients know | Fair groups, but self-reported pain can still be swayed by expectation |
| **C. Non-example:** Monday patients get the new drug, Tuesday patients the old one | No | No | Unstated | Predictable, and Monday patients may differ |
| **D. Non-example:** 5,000 randomly chosen residents are surveyed about coffee and health | No (random **sampling** only) | Does not apply | Does not apply | Coffee drinkers still chose coffee, so confounding remains |

B and C differ in an important way. B has a weakness **after** fair groups were formed. C never formed fair groups at all.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, why can a coin flip balance a trait that no one has discovered yet? What can it *not* promise?

> [!check]- Answer & Why  
> The coin's result does not depend on anything about the person, so an undiscovered trait has the same chance of landing in either group. Balancing does not require measuring. It cannot promise exact balance in any single trial, especially a small one, and it does not by itself protect against peeking, different treatment afterward, or removal of participants.

> [!question] 2. Discrimination  
> Name the broken safeguard in each.
>
> (a) Envelopes are thin enough to read against a lamp, and the doctor checks before enrolling.  
> (b) The person scoring patients' walking ability knows who got the new drug.  
> (c) Patients who quit because of nausea are removed from the results.

> [!check]- Answer & Why  
> (a) **Allocation concealment:** the doctor can steer who enters which group. (b) **Blinding** of the outcome judge: hopes can tilt borderline scores. (c) **Intention-to-treat:** those removed were not removed by chance, and nausea may be caused by the drug itself.

> [!question] 3. Novel transfer  
> A city has 4,000 applicants for 2,000 free health insurance places and draws a lottery. Only 1,200 winners finish the paperwork. An analyst compares those 1,200 with the 2,000 losers and finds that the insured visit clinics more. What is wrong, what should be compared, and can this study be blinded?

> [!check]- Answer & Why  
> The lottery made **all 2,000 winners** comparable with all 2,000 losers. The 1,200 who finished paperwork selected themselves and may be sicker (more reason to enroll) or better organized. Compare all winners with all losers. That measures the effect of **winning the offer**, which will usually be smaller than the effect of being insured, since 800 winners never enrolled. People know whether they have insurance, so they cannot be blinded. Oregon used a real lottery for limited public insurance places in 2008, which let researchers study coverage this way.

> [!question] 4. Spiral link: coffee, smoking and natural recovery  
> (a) How would random allocation handle the smoking confounder in a coffee study?  
> (b) People join a back-pain trial when their pain is at its worst. Why doesn't natural improvement fool a randomized comparison?

> [!check]- Answer & Why  
> (a) Chance, not personal habit, would decide who drinks coffee, so smokers would be spread similarly across groups. This assumes people actually follow their assignment enough for the groups to differ in coffee drinking.  
> (b) Both groups were recruited at a bad moment, so both should show similar **regression to the mean** and natural recovery. The *difference between groups* largely cancels them. Looking at one group's before-and-after change would not.

> [!question] 5. Spiral link: count deaths  
> A randomized screening trial reports that patients diagnosed in the screened group survive longer after diagnosis. Why is this still not proof of benefit?

> [!check]- Answer & Why  
> Screening can move the diagnosis earlier without moving the death (**lead-time bias**), and can find slow or harmless disease (**length-time bias** and **overdiagnosis**). "Diagnosed patients" is also a group formed after assignment. Count deaths among **everyone assigned**, starting the clock at assignment. Randomizing the groups does not repair a badly chosen measure.

---

### Retention Anchors

**Primitives**

- **Random allocation:** chance alone sets the group.
- **Allocation concealment:** no one sees the next assignment coming.
- **Blinding:** no knowledge of who got what, so it cannot shape care, behavior or judging.
- **Intention-to-treat:** analyze as assigned.

**Causal edges**

- Coin replaces choice → traits no longer steer group membership → confounding is removed on average.
- Larger sample → smaller chance imbalance, as a share of the group.
- Peeking → steering → unequal groups at the start.
- Removing non-followers → self-selection returns → comparison is no longer randomized.

**Refuted misconceptions**

- ✗ "Randomized means randomly sampled from the public." ✓ It means randomly **assigned** to groups.
- ✗ "Dropping non-followers gives the truer answer." ✓ It can create a benefit that isn't there.
- ✗ "Randomized means nothing can go wrong." ✓ Chance imbalance, missing outcomes and poor measures remain.

**One-line test for any trial:** Could anyone **choose**, **peek** or **drop** their way into a difference?
