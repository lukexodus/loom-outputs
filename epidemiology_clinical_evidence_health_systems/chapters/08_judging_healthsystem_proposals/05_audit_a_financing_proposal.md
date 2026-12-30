## Audit a Financing Proposal

### Advance Organizer

**Goal.** Given a plan you have never seen, you will work out how people will react to it, who gains, who pays, and what evidence would change your judgment.

**When to use this.** Use it whenever a plan changes **who pays, who gets paid, what they are paid for, or what something costs at the point of care**.

**What you already have:**

- **Gaming the Target:** when a reward is tied to a number, people may improve the number without improving health.
- **Who Pays, Who Provides, Who Waits?:** care can be paid for through taxes, insurance or your own pocket, and limited by price, queue or rule.
- **What Does the Extra Health Cost?:** compare extra cost with extra health, and remember that money spent here cannot be spent elsewhere.

> [!question] Entry Prediction  
> A clinic has 100 appointment slots a day. At a small fee, it gets 100 requests a day. A new law says: "So that sick people see a doctor sooner, all visits are now free." Requests rise to 140, and the number of slots stays the same.
>
> Will sick people see a doctor sooner?

> [!check]- Answer & Why  
> **Not necessarily.** At least 40 requests a day now cannot be met that day. Under first come, first served, a seriously ill person who was always willing to pay now competes with 40 extra requests.
>
> Some sick people who stayed away because of the fee may now get care, which is a real gain. The overall result depends on who the new visitors are, how the queue is ordered and whether slots can grow.
>
> The law's **goal** told you what to measure. It did not tell you what will happen.

### Conceptual Why + Worked Example

A plan does not act on health directly. It changes a **money rule** or an access rule. People then respond to that rule, and their responses produce the result.

Three tools capture this:

- A **stakeholder adaptation trace** follows how each affected group is likely to change its behavior under the new rule. (A *stakeholder* is anyone with something to gain or lose.)
- The **distributional effect** is how gains and burdens are split between groups, not just their total.
- **Verdict-changing evidence** is a specific observation that could really be made and would reverse your judgment.

The procedure has five moves:

| Move | Ask | Why it works |
| --- | --- | --- |
| 1. **Rule** | Who now pays whom, for what? | Removes the slogan and exposes the incentive |
| 2. **Size** | How much health changes, per 1,000 people? | A large bill for a small gain differs from a large gain |
| 3. **Trace** | How will patients, providers, insurers and funders adapt? | Their responses create the side effects |
| 4. **Split** | Who gains, and who pays in money, time or harm? | A good total can hide a bad split |
| 5. **Flip** | What observation would reverse my judgment? | Keeps the judgment open to being wrong |

#### The proposal

> "Saving Lives Early: the health ministry will pay private clinics $20 for every blood test for Cancer X given to adults 50 and over. It is free to patients. Screening cuts Cancer X deaths by 20%!"

Cancer X and all the figures here are invented for practice.

#### Move 1: Rule

The ministry pays clinics **per test**. Patients pay nothing for the test. The announcement says nothing about who pays for follow-up.

*Why this matters:* "saving lives" is not something a clinic gets paid for. A test is.

#### Move 2: Size

Suppose the supporting trial screened people every 2 years and followed them for 10 years. Cancer X deaths fell from 5 to 4 per 1,000. Deaths from all causes showed no clear difference.

- Relative reduction: 1 out of 5, or 20%.
- Absolute reduction: **1 per 1,000** over 10 years.
- Number needed to screen: **1,000**.

So of 1,000 people screened, 995 would not have died of Cancer X anyway, 4 die of it despite screening, and 1 death from it is prevented. "20% fewer" does **not** mean your own risk falls by 20 percentage points.

An unclear all-cause result is not proof of no benefit, because such a small change is hard to detect. It does mean a gain in overall survival has not been shown.

Now check what one round of testing does. Assume 1% of this age group have the cancer, sensitivity is 90% and specificity is 90%.

| Per 10,000 tested | Test positive | Test negative | Total |
| --- | --- | --- | --- |
| Have Cancer X | 90 | 10 | 100 |
| Do not have it | 990 | 8,910 | 9,900 |
| **Total** | **1,080** | **8,920** | **10,000** |

The positive predictive value is $90/1{,}080 \approx 8\%$. About **11 of every 12 positives are false alarms**, and each may lead to a biopsy (removing a small piece of tissue to examine), with its own worry and risk.

#### Move 3: Trace

For each group, ask: **what became cheaper or more rewarding, what will they do, and what happens next?**

| Group | Likely response | What follows |
| --- | --- | --- |
| **Patients** | Free test plus a bold headline means more requests, including from low-risk worriers. Those far away still face travel and lost pay | Uneven uptake |
| **Providers** | Clinics earn by volume, so they test more often and stretch the age limit. Explaining harms earns nothing | More false alarms |
| **Insurers** | If they cover biopsies, their costs rise, so they may raise premiums or charge copayments for follow-up | Some positives never get followed up |
| **Funder** | The budget strains, so it may cap tests or cut elsewhere. It may also advertise "tests done" as success | The count replaces the health goal |

Stretching the age limit matters. If only 0.2% of under-50s have the cancer, 10,000 tests give 18 true positives and 998 false ones. The predictive value falls to about **2%**.

```mermaid
flowchart TD
    R["New rule: free test, clinic paid per test"] --> P["Patients ask for more tests"]
    R --> C["Clinics promote more tests"]
    P --> T["Tests performed"]
    C --> T
    T --> F["Positives, mostly false alarms"]
    T --> D["More diagnoses, some overdiagnosed"]
    D --> S["Stories that screening saved me"]
    S -->|"reinforcing loop"| P
    F --> H["Follow-up cost and hospital queue"]
    H --> O["Other patients wait longer"]
    H --> B["Budget strain"]
    B --> L["Caps or cuts"]
    L -.->|"balancing loop: fewer tests"| T
```

Notice the reinforcing loop. An overdiagnosed person (one treated for a cancer that would never have harmed them) may sincerely believe the test saved their life. **Popularity can grow even when some of the "successes" are harms.**

#### Move 4: Split

Suppose 1,000,000 adults are eligible: 600,000 urban and 400,000 rural. Expected uptake is 60% urban and 20% rural. Follow-up of a positive costs $300. Assume cancer is equally common in both places.

| One round | Calculation | Result |
| --- | --- | --- |
| Urban tests | $600{,}000 \times 0.60$ | 360,000 |
| Rural tests | $400{,}000 \times 0.20$ | 80,000 |
| Test payments | $440{,}000 \times 20$ | $8.8 million |
| Positives | $440{,}000 \times 0.108$ | 47,520 |
| Follow-up | $47{,}520 \times 300$ | about $14.3 million |
| **Total** |  | **about $23.1 million** |

Follow-up costs **more than the tests**, although the announcement never mentioned it.

Urban residents are 60% of the people but receive $360/440 \approx 82\%$ of the tests.

| Group | Gains | Bears |
| --- | --- | --- |
| The 1 in 1,000 whose cancer death is prevented | Longer life | Testing burden |
| Other people screened | Reassurance, for some | False alarms, biopsies, overtreatment |
| Clinics | Payment per test | Little financial risk |
| Rural taxpayers | A small share of the benefit | Taxes that fund mostly urban testing |
| Other hospital patients | Nothing | Longer waits |

Over five rounds, the cost is roughly $115 million. If the trial result carries over to 440,000 people, about 440 Cancer X deaths are prevented, roughly $260,000 each. This simplification assumes every round resembles the first. The ministry should compare it with what that money could buy elsewhere.

#### Move 5: Flip

**Judgment for now:** do not fund the plan as written. The gain is small in absolute terms, payment rewards volume, follow-up is unplanned and access is uneven.

**What would change it:**

- **A better test.** At 99% specificity, with the same sensitivity, false positives fall from 990 to 99 per 10,000. Predictive value rises to $90/189 \approx 48\%$.
- **A better design that works in a pilot.** Follow-up is funded, the age limit is audited, and rural uptake comes close to urban uptake.
- **Stronger benefit evidence.** A well-run randomized trial shows a larger benefit, or a clearly favorable balance of benefits and harms.

"More research is needed" does not count. It names no observation and no decision that would change.

### Faded Example

> "No one will be refused health insurance for being sick. Every adult pays the same premium, and buying is voluntary."

Per 1,000 adults:

- 800 are lower-cost, with expected care of $200 a year each. They buy only if the premium is $400 or less.
- 200 are higher-cost, with expected care of $2,000 a year each. They buy at any premium up to $2,500.

Ignore insurer overhead and profit.

**Move 1, Rule (done):** insurers must accept everyone at one price, while each person chooses whether to buy.

**Move 2, Size (started):** if everyone bought, the break-even premium would be

$$
\frac{800(200)+200(2{,}000)}{1{,}000}=560
$$

> [!question] Complete Moves 3 to 5
>
> 1. Who buys at $560, and what is the next break-even premium?
> 2. Name one likely response each from insurers, providers and the funder.
> 3. If everyone had bought at $560, who would have subsidized whom? What happens to that transfer?
> 4. What subsidy would keep everyone in at $400? What evidence would change your judgment?

> [!check]- Answer & Why  
> **1. The pool unravels.** $560 is above $400, so the 800 lower-cost people leave. The remaining 200 need a premium of $2,000. This is the premium death spiral: the price depends on who stays, and who stays depends on the price.
>
> **2. Adaptation:**
>
> - *Insurers* may design plans that sick people avoid, such as ones with few specialists. They cannot refuse people openly, so selection moves into plan design.
> - *Providers* may see more uninsured patients who delay care or cannot pay.
> - *The funder* faces pressure to add subsidies, a mandate (a requirement to buy) or risk adjustment (moving money toward insurers with sicker members).
>
> **3. The split:** at $560, each lower-cost person pays $360 above expected cost, and each higher-cost person receives $1,440 above premium. Both totals equal $288,000. After unraveling, that transfer disappears. Sick people are not refused, but they pay their own full expected cost.
>
> **4. Subsidy:** premiums of $400 from 1,000 people raise $400,000 against $560,000 in costs. The gap is **$160,000**, or $160 per adult, paid by whoever funds the subsidy.
>
> **Flip:** if real buying data showed that nearly all lower-cost people stay at about $560 over several years, the unraveling prediction would be wrong for this population. People may pay well above expected cost to be protected from a large bill.

### Boundary Conditions & Failure Modes

#### "Patients will shop, so prices will remove waste"

A normal shopping market assumes that buyers can judge quality, compare prices and walk away. Illness often breaks all three. The provider knows more than the patient, and urgent care cannot wait.

The RAND Health Insurance Experiment, a US randomized study of people below retirement age run in the 1970s and early 1980s, tested this. Charging patients part of the cost reduced use of care, but it cut effective and less effective services about equally. Health harm appeared only among the sickest and poorest. A price can reduce care without sorting good care from waste. How large these effects would be in another time or country is less certain. [cbo](https://www.cbo.gov/budget-options/2013/44895)[rand](https://www.rand.org/health/projects/HIE-40.html)

#### Where the procedure can fail

| Failure | What goes wrong | Repair |
| --- | --- | --- |
| Treating a trace as proof | A plausible response may be tiny or absent | Label it a prediction and look for data |
| Assuming everyone chases money | Professional duty, habit and rules also shape behavior | Ask how strong the incentive is and what restrains it |
| Ignoring capacity | More demand may produce queues, not more care | Count staff, beds and slots |
| Stopping after one response | The second response can reverse the first | Follow the loop at least one more step |
| Seeing only harms | Adaptation can help, as when clinics add evening hours | Trace gains with equal care |
| Using one average | A group can lose while the total improves | Split by health, income and location |

Intentions still matter: they say what the plan should be **measured against**. They cannot show that it will get there.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> "To reward keeping people healthy, clinics will no longer be paid per visit. They will receive $100 a year for each person they register."
>
> A town has 8,000 healthy people, each costing a clinic $60 a year to serve, and 2,000 people with long-term illness, each costing $300. Clinics may choose whom to register.
>
> Audit the plan using all five moves.

> [!check]- Answer & Why  
> **Rule:** a clinic gets a fixed $100 per registered person, whatever care that person uses. This is capitation.
>
> **Size:** no health benefit has been shown. The money is as follows.
>
| Who is registered | Income | Cost | Result |
| --- | --- | --- | --- |
| Everyone | $1,000,000 | $1,080,000 | $80,000 loss |
| Healthy only | $800,000 | $480,000 | $320,000 surplus |
>
> **Trace:**
>
> - *Clinics* gain by avoiding ill people (risk selection), and may shorten visits or refer costly patients elsewhere. They also have a reason to prevent illness if patients stay registered long enough.
> - *Patients* with long-term illness may struggle to register or may go to hospital emergency rooms.
> - *Insurers*, if they are the ones paying, gain predictable clinic costs but may pay for more referrals.
> - *The funder* gets a predictable clinic bill, but costs can shift to hospitals.
>
> **Split:** clinics and possibly healthy people gain. Ill people lose access, and whoever funds hospitals pays for the shifted care.
>
> **Judgment for now:** reject open selection with a flat payment. Require clinics to accept applicants and pay more for people with higher expected costs. Paying exactly $60 and $300 would total $1,080,000, so the current budget is also $80,000 short.
>
> **Flip:** support a revised plan if a pilot with a comparison area shows that ill people register and get needed visits as readily as before, without a rise in avoidable hospital use.

> [!question] Transfer: An Outbreak Bonus  
> "To beat a mosquito-borne fever, any district that cuts reported cases by 20% will get extra funding."
>
> District A ran 5,000 tests last outbreak season and found 500 cases. This season it ran 2,500 tests and found 350.
>
> Should it get the bonus? Explain who adapts, who gains or loses, and what would change your judgment.

> [!check]- Answer & Why  
> **The headline:** reported cases fell from 500 to 350, a 30% drop. The district meets the target.
>
> **The problem:** testing halved, while test positivity rose from 10% to 14%. The lower count may reflect less testing, and the outbreak may even be worse. These figures cannot settle which.
>
> **Trace:** districts may test less or report late. Clinics may be encouraged to record "fever" without testing. Patients who see low figures may take fewer precautions. The funder may believe the program works and keep paying. National insurers or hospital budgets may carry the cost of missed or late cases.
>
> **Split:** districts that look successful gain money. Honest, active testers may lose it, and residents bear the risk of a hidden outbreak.
>
> **Judgment for now:** do not pay on reported counts.
>
> **Flip:** pay if independent checks show a true decline, for example steady testing access, falling positivity and fewer hospital admissions for severe fever, compared with similar districts over the same season.
>
> **Why this is the same skill:** no price to patients changed, but money was attached to a number. You still traced who could change that number.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "Free" | Ask about capacity, extra demand and who pays |
| "Paid per test, visit or procedure" | Trace rising volume |
| "Fixed payment per person" | Trace skimped care and avoiding costly patients |
| "Voluntary, same price for all" | Ask who leaves the pool |
| "Bonus for hitting a number" | Ask how the number could improve without health improving |
| "Cuts deaths by X%" | Find the baseline and convert to per 1,000 |

**Invariants**

- **Rule, Size, Trace, Split, Flip.**
- Every payment has a source, and every limited resource has another possible use.
- A trace predicts direction. Evidence is needed for size.

**Error traps**

- "The goal is good, so the plan is good."
- "Screening finds disease early, so it must save lives."
- "20% lower risk means I gain 20 percentage points."
- "Patients will shop for care the way they shop for groceries."
- "The reported number fell, so health improved."
