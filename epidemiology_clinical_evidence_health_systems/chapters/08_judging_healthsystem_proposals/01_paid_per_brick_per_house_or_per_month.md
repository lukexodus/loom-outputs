## Paid per Brick, per House, or per Month

### Advance Organizer

In *When the Seller Also Says What You Need*, you saw that a patient often relies on the seller's advice about what to buy. This unit asks the next question: **what does the way the seller is paid tug that advice towards?**

It belongs to the part of the course about judging health-system proposals. Many proposals say some version of "pay doctors differently and care will get better or cheaper". You will learn to predict, for each way of paying, whether it pulls towards **doing more**, **doing less** or **preferring healthier patients**.

Two words to start:

- A **provider** is whoever delivers care: a doctor, a clinic or a hospital.
- A **pull** is the direction in which money or effort tugs a choice. It does not force anyone.

> [!question] Entry Prediction  
> A clinic has been paid $20 for every visit. From January it gets $60 per registered person per year, however often that person comes. The doctors and patients are the same.
>
> Write down two predictions. Which way is the number of visits pulled? Which *new* patients is the clinic now keenest to register?
>
> > [!check]- Answer & Why  
> > **Visits are pulled down, and healthier people become more attractive.** Before, each visit brought in money. Now each visit uses up staff time and supplies while income stays the same. A person who rarely comes brings the same $60 as a person who comes every month.
> >
> > If you predicted "no change, because doctors care about patients", note that care and ethics do limit the pull. They do not reverse its direction.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Three builders

Three builders work under three pay rules. The first is paid for **every brick**, and the wall grows thicker than it needs to be. The second gets **one fixed price per house**, and the cheapest materials and shortcuts start to look attractive. The third is paid **by the month**, and nothing about today's output changes today's pay, so the site is unhurried.

<!-- tapestry-visual:start id=ch08.it01.v1 -->
![Three building sites: a builder paid per brick makes an oversized wall, a builder paid per house leaves gaps and a crooked door, and a builder paid per month works unhurriedly on a half-built house.](Attachments/ch08_it01_v1.jpg)
*Three pay rules, three tugs: more pieces, cheaper jobs, or no hurry.*
<!-- tapestry-visual:end id=ch08.it01.v1 -->

How the picture maps to health care:

| Builder | Health care | Name |
| --- | --- | --- |
| Paid per brick | Paid for each visit, test or procedure | **Fee-for-service** |
| Paid a fixed price per house | Paid a fixed amount for each person registered, per month or year | **Capitation** ("per head") |
| Paid per month | Paid a fixed wage for working time | **Salary** |

A fourth method applies to whole organisations. A **global budget** is one fixed total, given to a hospital or health service, to cover all its care for a period. Picture a building firm handed one sum for the whole year's work.

**Where the picture breaks:**

- A house gets finished, but a person's health never does. Capitation is paid for each name on the list in each period, whether that person is well or ill. It is not a price for a completed job.
- A home owner can often see a thin wall. A patient may not be able to tell that a useful test was skipped, or that a scan was unnecessary.

#### Step 2: Put numbers on it (worked example)

Each visit costs a clinic $8 in supplies and staff time. A healthy person needs 2 visits a year. A person with a long-term illness needs 10.

**Fee-for-service, $20 per visit**

1. One more visit brings $20 and costs $8, leaving $20-8=12$ dollars. *Why it matters: extra work adds money, so the pull is to do more.*
2. The healthy person leaves $2 \times 12 = 24$ dollars a year.
3. The ill person leaves $10 \times 12 = 120$ dollars. *Why it matters: more illness means more paid work, so there is no money reason to avoid ill people.*

**Capitation, $60 per person per year**

1. One more visit brings $0 and costs $8, leaving $-8$ dollars. *Why it matters: the pull is to do less.*
2. The healthy person leaves $60-(2 \times 8)=44$ dollars.
3. The ill person leaves $60-(10 \times 8)=-20$ dollars. *Why it matters: the clinic loses money on this person, so it gains by having healthier people on its list.*

| Clinic's result per year | Fee-for-service | Capitation |
| --- | --- | --- |
| One extra visit | gains $12 | loses $8 |
| Healthy person | gains $24 | gains $44 |
| Ill person | gains $120 | loses $20 |

#### Step 3: Your turn (faded example)

> [!question] Salary  
> A doctor earns $6,000 a month whatever she does. Fill in three things for one extra visit and one extra ill patient: change in pay, change in work, and the pull.
>
> > [!check]- Answer & Why  
> > **Pay changes by $0. Work goes up.** An ill patient means about 10 visits a year against 2 for a healthy one, for the same wage. The pull is **to do less** and **to prefer healthier, simpler patients**. What the doctor saves is time and effort, not money.

> [!question] Global budget  
> A hospital gets $600,000 for the year. A routine admission costs it $1,000 and a complex one $4,000. It has planned for 400 routine and 50 complex admissions. What happens if one more complex patient arrives?
>
> > [!check]- Answer & Why  
> > The plan already uses the whole budget: $400 \times 1{,}000 + 50 \times 4{,}000 = 600{,}000$. One more complex patient adds $0 of income and $4,000 of cost, the same cost as four routine admissions. The pull is **to treat fewer or do less per patient**, **to prefer cheaper, healthier patients**, and to send costly ones elsewhere.

#### Step 4: The general rule

For any pay rule, ask two questions.

$$
\text{provider's gain from one more} = \text{extra pay} - \text{extra cost or effort}
$$

1. **One more service:** is the result positive (pull to do more) or negative (pull to do less)?
2. **One more ill person:** is that person worth more or less to the provider than a healthy one?

```mermaid
flowchart TD
    A["Provider does one more service"] --> B{"Does extra pay exceed extra cost?"}
    B -->|"Yes: fee-for-service with a generous fee"| C["Pull to do MORE"]
    B -->|"No: capitation, salary, global budget"| D["Extra work is a burden"]
    D --> E["Pull to do LESS"]
    D --> F["Pull to prefer HEALTHIER patients"]
    D --> G["Pull to pass costly work to others"]
```

### First-Principles Mechanism & Misconceptions

#### Why the pay rule matters

A pay rule decides **who carries the cost of the next service**. Under fee-for-service, whoever pays the bill carries it, and the provider earns from it. Under the three fixed methods, the provider or its staff absorb it in money or time.

In an ordinary shop, paying per item is usually kept in check by an informed buyer who can walk away. In health care that check is weak, because the seller also advises. This creates room for **supplier-induced demand** (the provider's advice raising how much gets bought). Fixed pay removes the money reason to oversell, but the patient still cannot easily see what was left out.

#### What the evidence shows

A Cochrane review (a structured summary of studies) of primary care doctors found only four studies, covering 640 doctors and over 6,400 patients. Compared with capitation, fee-for-service gave more visits, specialist visits and tests, but fewer hospital referrals and repeat prescriptions. [Inference] The last part fits the idea that capitated doctors pass more work to others. [cochrane](https://www.cochrane.org/evidence/CD002215_some-evidence-suggest-way-which-primary-care-physicians-are-paid-may-affect-their-clinical-behaviour)

Compared with salary, fee-for-service gave more visits and better continuity of care, yet patients were less satisfied with access to their doctor. [cochrane](https://www.cochrane.org/ru/node/10838)

Treat this as limited support. The review dates from 2000, and its authors noted that it is unknown how far the findings apply elsewhere. It also found no evidence on patients' health. More visits is not the same as better health. [cochrane](https://www.cochrane.org/evidence/CD002215_some-evidence-suggest-way-which-primary-care-physicians-are-paid-may-affect-their-clinical-behaviour)[cochrane](https://www.cochrane.org/ru/node/10838)

#### When the prediction weakens or changes

- **A fee below cost** pulls a fee-for-service provider to do *less* of that service.
- **Patients who can leave** push back on skimping, because a lost name is lost income under capitation. This is a balancing loop, and it works only if patients notice and have somewhere to go.
- **Long stays on one list** can favour prevention under capitation: illness avoided now means fewer costly visits later.
- **Risk adjustment** can pay more for people likely to need more. At $60 for a healthy person and $120 for an ill one, the clinic gains $60-16=44$ and $120-80=40$ dollars. The pull towards healthy people nearly vanishes. One extra visit still loses $8.

#### Misconception: "Salary or capitation takes the incentive problem away"

> [!question] Predict  
> A reformer says: "Our doctors will no longer earn more by ordering more, so money will no longer distort care." Do you agree? Say why before opening.
>
> > [!check]- Answer & Why  
> > **Refute:** removing the reward for doing more does not make pay neutral. Under capitation, each extra visit is a cost and each ill person may be a loss. Under salary, each is extra work for the same wage.
> >
> > **Repair:** every pay rule has a pull. Fee-for-service risks **too much**. Fixed pay risks **too little** and **avoiding the people who need most**. A proposal has to say how it will watch for the new problem, not only how it ends the old one.

### Contrasting Cases

#### Same pull, different value of care

| Situation | Fee-for-service | Capitation or salary |
| --- | --- | --- |
| A scan unlikely to help a mild, recent backache (low-value) | Pull to order it | Pull to skip it: helpful |
| A follow-up check for very high blood pressure (high-value) | Pull to book it: helpful | Pull to skimp on it: harmful |

The pay rule does not know which care is useful. Each method helps in one row and hurts in the other.

#### A screening case

A clinic screens 1,000 people, and 90 of them get a false alarm (a positive result without the disease). Each then needs a follow-up test.

- **Fee-for-service:** 90 follow-ups are 90 more billable services.
- **Fixed pay:** 90 follow-ups are 90 extra costs or tasks.

Neither fact tells you whether the screening prevents any deaths. That still needs evidence on deaths, weighed against the harms of false alarms and overdiagnosis. A rise in paid screens is not proof of lives saved.

#### Non-examples: check who is paid, and how

- A patient's **copayment** rises from $0 to $10. This changes the price the *patient* faces. It does not change the provider's pay rule.
- A family pays an insurer a fixed sum each month, and the insurer pays the doctor for every visit. The fixed monthly sum looks like capitation, but **the doctor is on fee-for-service**.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism  
> Without looking back, explain why capitation can pull towards both less care and healthier patients.
>
> > [!check]- Answer & Why  
> > Income is fixed per person, while each service costs the provider something. Doing less keeps more of the fixed sum. People who need little leave more of it over than people who need much. Both pulls come from the same source: **the provider now carries the cost of the next service**.

> [!question] 2. Discrimination  
> Name each method and its main pull.  
> (a) A dentist is paid for each filling.  
> (b) A dentist is paid yearly for each child registered.  
> (c) A dental hospital gets one total for the year.
>
> > [!check]- Answer & Why  
> > **(a) Fee-for-service:** more fillings, if the fee exceeds the cost.  
> > **(b) Capitation:** register many children, ideally with healthy teeth, and do less per child.  
> > **(c) Global budget:** stay within the total by limiting work, favouring cheaper cases or sending costly ones elsewhere.
> >
> > The test between (b) and (c) is whether income rises when **one more person registers**. It does under capitation. It does not under a fixed total.

> [!question] 3. Transfer  
> A proposal reports: "After we moved to capitation, hospital admissions fell by 38%." Per 1,000 registered people:
>
|  | People with long-term illness | Their admissions | Other people | Their admissions |
| --- | --- | --- | --- | --- |
| Before | 200 | 32 | 800 | 8 |
| After | 100 | 16 | 900 | 9 |
>
> Judge the claim.
>
> > [!check]- Answer & Why  
> > Total admissions fell from 40 to 25 per 1,000, which is 15 fewer, or about 38%. But **within each group nothing changed**. Ill people were admitted at 160 per 1,000 both times, and others at 10 per 1,000 both times.
> >
> > The whole fall comes from having fewer ill people on the list. That is what you would expect if the clinic gained by preferring healthier people. The table alone does not show *why* they left or were not registered. It does show that the headline is no evidence of better care. Ask where the other ill people went.

> [!question] 4. Link back  
> A clinic moves from fee-for-service to capitation. What happens to the money motive for supplier-induced demand, and to the patient's information gap?
>
> > [!check]- Answer & Why  
> > The money motive for extra services **largely disappears**, because they no longer earn anything. The information gap **remains**. The provider still knows more than the patient, and now that gap can hide *too little* care. Changing the incentive does not make the patient an informed buyer.

### Retention Anchors

**Primitives**

- **Fee-for-service:** paid per service.
- **Capitation:** paid per registered person per period.
- **Salary:** paid for working time.
- **Global budget:** one fixed total for an organisation for a period.

**Causal edges**

- Each service adds more pay than cost → pull to do more.
- Pay fixed, service costly → pull to do less.
- Pay fixed, needs differ → pull towards healthier people.
- Higher payment for greater need → weaker preference for the healthy, but the pull to skimp remains.

**Refuted**

- "Salary and capitation have no incentive problems." They swap one set of risks for another.
- "More paid care means more health." Services counted are not outcomes gained.
- "The patient will police it like any shopper." The information gap limits that under every method.
