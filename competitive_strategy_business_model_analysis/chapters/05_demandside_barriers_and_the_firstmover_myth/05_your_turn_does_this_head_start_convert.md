## Your Turn: Does This Head Start Convert?

### Advance Organizer

**Goal.** You will read a "we were first" pitch and either name what would turn the lead into lasting profit or show that nothing does. You will also say which retention figures would change your verdict.

**What you already have.** The mattress and razor shakeout showed that when launching is easy and customer access is rented, followers bid up the cost of winning customers and early arrival protects little.

**When to use this procedure.** Use it whenever a lead in time or size is offered as proof of safety: "first in the category," "biggest user base," "two years ahead."

Two new tools appear here:

- **Conversion-mechanism test:** a check for a specific cause that turns a head start into a barrier, meaning something that makes copying you or taking your customers unprofitable.
- **Retention evidence:** figures showing whether customers stay and keep paying, especially when they have somewhere else to go.

> [!question] Entry Prediction  
> Two invented firms are each first in their category.
>
> - **A:** a recipe app with 2,000,000 free sign-ups.
> - **B:** bookkeeping software with 8,000 paying cafés, each storing years of records in it.
>
> A well-funded follower arrives. Which lead is more likely to hold, and what would a hasty reader get wrong?

> [!check]- Answer & Why  
> **B is more likely to hold.** A café that leaves must move its records and retrain staff, so the follower has to overcome that cost. A recipe user can try a second app tonight and lose little.
>
> The hasty mistake is to rank them by user count. A count shows that people arrived, not that leaving is costly. B's advantage is still only a candidate until we see whether cafés stay when offered an alternative.

---

### Conceptual Why + Worked Example

#### Start with two real early leaders

|  | Amazon Web Services (rented computing) | Groupon (daily deal offers) |
| --- | --- | --- |
| Early position | Began renting storage and computing in 2006, ahead of its large rivals | Launched in 2008 and gathered a very large email audience quickly |
| Cost for a customer to leave | Often high: software built around its services must be rewritten and retested | Very low: a shopper could also take a rival's emails |
| What a follower could do | Compete hard, especially for new projects, but moving existing ones is slow | Send similar offers to the same shoppers and pitch the same merchants |
| Outcome | Remained a large and highly profitable business | Many imitators appeared; after its 2011 share listing, the price fell far below the starting level |

[Inference] Tying each outcome mainly to the cost of leaving is an interpretation. Other forces, including AWS's economies of scale, also mattered.

This refutes a tempting idea: **a large early user count does not prove lock-in.** You saw the same with Friendster and AltaVista. Many people used them, then went elsewhere.

#### Why a count misleads

A **cumulative** sign-up count adds everyone who ever joined. It cannot go down, even if most of them have left.

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![Two buckets hold water at the same height. One leaks slightly; the other leaks heavily and needs a much stronger tap to stay full.](Attachments/ch05_it05_v1.jpg)
*Equal water levels can hide very different leaks.*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

In the picture, **new sign-ups** pour in, **active customers** are the water, and the leaks are churn. The **same level** can sit above a **small leak** or **large leaks**. The analogy breaks in one place: water does not compare offers. A customer leak can suddenly widen when a rival shows up.

#### The procedure

```mermaid
flowchart TD
    A["Pitch: we were first"] --> B["1. Name the real lead"]
    B --> C{"2. Does the lead feed<br/>a barrier?"}
    C -- "No" --> N["Head start only"]
    C -- "Yes" --> D{"3. Can a funded follower<br/>beat it at a profit?"}
    D -- "Yes" --> N
    D -- "No" --> E["Provisional moat"]
    E --> F["4. State what evidence<br/>would change the verdict"]
    N --> F
```

**Step 1. Name the real lead.** Count what produces money or lowers cost: paying customers, filled delivery routes, a scarce licence. *Why:* sign-ups and downloads may produce neither.

**Step 2. Name the mechanism, or write "none."** *Why:* being first is a date, and a date does not stop anyone.

| Candidate mechanism | It counts only if... |
| --- | --- |
| Switching cost | customers build up something they lose by leaving |
| Economies of scale or local density | a follower cannot reach a similar cost per unit in this market |
| Cornered resource or regulatory barrier | the early firm secured something followers cannot get on equal terms |
| Process power or learning curve | the know-how is hard to copy and does not leak |
| Brand premium | buyers pay more for the name, not merely recognize it |

"We execute better" is not on the list. Operational effectiveness (doing the same activities well) can be real and valuable, but rivals can often copy it.

**Step 3. Price the follower's attack.** For switching costs, let $S$ be what the follower must give a customer to cover the cost of moving. Compare the follower's spend with the customer lifetime value (CLV) it would gain:

$$
\text{barrier holds if}\quad \text{CAC} + S > \text{CLV}
$$

CAC is customer acquisition cost. *Why:* a sensible follower attacks when winning a customer earns more than it costs.

**Step 4. State the evidence that would change your verdict.** *Why:* this makes your claim falsifiable, so it can be proved wrong.

#### What counts as retention evidence

| Figure | What it can tell you |
| --- | --- |
| Total sign-ups | Reach only; nothing about staying |
| Active customers today | Current size; fast recruiting can hide heavy losses |
| Retention by **cohort** (customers who joined in the same month) | How many are still paying after, say, 12 months |
| Retention after discounts end | Whether they stay at full price |
| Retention where a rival is selling, compared with where none is | Whether they stay when they have a real choice |

The last row is the sharpest test. Low churn with no rival is consistent with lock-in but does not establish it.

#### Worked example: ClinicBook (invented)

> *"We are the first booking and records software for small dental clinics. 1,200 clinics have signed up. No one can catch us."*

**Given:**

- Of the 1,200 sign-ups, 720 clinics pay today.
- 240 of them have loaded patient records; monthly churn is 1.5%.
- The other 480 use only the calendar; monthly churn is 6%.
- Each paying clinic contributes $70 a month.
- A follower's CAC is $900.
- Moving records and retraining costs a clinic about $4,500. Moving a calendar costs about $100.
- No rival is selling yet.

**Step 1: the lead.** It is 720 paying clinics, not 1,200. *Rationale:* clinics that are not paying supply no profit to defend.

**Step 2: the mechanism.** Switching cost, but the two groups differ. Records create it; a bare calendar barely does. *Rationale:* test each kind of customer separately, because an average would hide the difference.

**Step 3: the follower's attack.** Average lifetime is $1 / \text{monthly churn}$. Assume the follower earns the same $70 and keeps each clinic just as long.

|  | Records clinics | Calendar-only clinics |
| --- | --- | --- |
| Lifetime | $1/0.015 \approx 66.7$ months | $1/0.06 \approx 16.7$ months |
| CLV | $\approx$ $4,667 | $\approx$ $1,167 |
| CAC + $S$ | $900 + $4,500 = $5,400 | $900 + $100 = $1,000 |
| Follower's result | loses about $733 | gains about $167 |

*Rationale:* the follower can profitably take calendar clinics but not records clinics. This simple version ignores that later money is worth less than money today, which would make attacking even less attractive.

**Step 4: what would change the verdict.** Today's churn implies 12-month retention of about 83% for records clinics ($0.985^{12}$) and 48% for calendar clinics ($0.94^{12}$). Once a rival sells:

- If records clinics stay near 83% where the rival is active, confidence in the moat rises.
- If their retention falls well below that, especially toward 48%, the switching cost is weaker than claimed and the verdict flips.

**Verdict:** a provisional switching-cost moat around **240 clinics**, which is 20% of the advertised 1,200. The rest is a head start that has not converted.

---

### Faded Example

**FreshBox (invented):** *"First meal-kit subscription in our city. 300,000 sign-ups and everyone knows our name."*

**Given:**

- 60,000 people pay today. Monthly churn at full price is 12%.
- Each contributes $18 a month.
- A follower's CAC is $90. Cancelling and joining a rival costs a customer about $5 of effort.
- Delivery routes reach efficient density at about 5,000 customers per firm.
- Buyers say they would pay nothing extra for the FreshBox name.

> [!question] Fill in the missing steps  
> **Step 1 (done):** the lead is 60,000 paying customers, not 300,000 sign-ups.
>
> **Step 2:** check switching cost, local density and brand premium. Does any qualify? ______
>
> **Step 3:** lifetime = ______, CLV = ______, follower's CAC + $S$ = ______. Does it pay to attack? ______
>
> **Step 4:** which retention figure would make you reconsider? ______

> [!check]- Answer & Why  
> **Step 2: none qualifies on these facts.** Moving costs only $5. A follower needs about 5,000 customers for efficient routes, a small number beside a market already supplying 60,000 to one firm. The name is recognized but earns no extra willingness to pay.
>
> **Step 3:** lifetime $= 1/0.12 \approx 8.3$ months. CLV $\approx 18 \times 8.3$, or about $150. The follower spends $90 + $5 = $95 and gains about $55 per customer. Attacking pays.
>
> **Step 4:** compare full-price cohort retention in districts where a rival is selling with districts where none is. If customers stay just as well despite a comparable, actively marketed offer, something is holding them that you have not identified. Reopen Step 2 and find it.
>
> **Verdict:** head start only. Raising the sign-up count to 600,000 would not change it.

---

### Boundary Conditions & Failure Modes

| Where the test can fail | Why | What to do |
| --- | --- | --- |
| The follower shrinks $S$ | An import tool or free setup can dismantle the barrier | Recalculate with the new $S$ |
| The follower's product is much better | Its extra benefit can exceed the cost of moving | Count that benefit against $S$ |
| Long contracts | Customers cannot leave yet, so churn looks low | Measure retention at renewal |
| Committed customers set up more | Their loyalty may cause the setup, not the reverse | Compare similar customers, including their behavior when a rival appears |
| No rival yet | Staying has not been tested | Call the moat "unproven" |
| Barrier is a licence or scarce asset | Customers may come once and still have no other seller | Examine access to the asset, not mainly churn |

A moat also does not guarantee a profit. If winning customers costs *you* more than they are worth, locking them in does not rescue the business model.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: PayRun (invented)  
> *"First payroll software for small shops. We own this market."*
>
> PayRun has 5,000 paying shops, 2% monthly churn and $30 monthly contribution per shop. A follower's CAC is $400. Changing payroll software costs a shop about $1,500.
>
> A follower then offers data import and setup help that cut the shop's cost to $500. The help is already included in its CAC.
>
> Give the verdict before and after the offer, and name the retention figures you would watch.

> [!check]- Answer & Why  
> **Lead:** 5,000 paying shops. **Mechanism:** switching cost.
>
> Lifetime is $1/0.02 = 50$ months, so CLV is $30 \times 50 =$ $1,500, assuming the follower earns and retains as much.
>
> **Before:** the follower spends $400 + $1,500 = $1,900 and loses $400 per shop. The barrier holds.
>
> **After:** it spends $400 + $500 = $900 and gains $600. The barrier breaks. It needed $S$ above $1,100 to hold.
>
> **Evidence:** compare cohort retention for shops that have received the offer with similar shops that have not. Today's baseline is about 78% after 12 months ($0.98^{12}$). Also look at *when* shops leave. Payroll changes may cluster at year-end, so calm mid-year figures could mislead. If offered shops still stay at the baseline rate, the $500 estimate or your picture of the mechanism needs revisiting.

> [!question] Transfer: Island Ferry (invented)  
> A firm was first to run ferries to a small island. It holds the only operating licence for the only dock, valid for 15 more years. Most riders are tourists who never return.
>
> Does the head start convert? What would change your answer?

> [!check]- Answer & Why  
> **Yes, provisionally.** The lead converts through a regulatory barrier and a cornered resource: access to the only dock. A rival cannot serve riders without it, so tourists not returning does not show that a competitor is taking them.
>
> **What would change it:** approval of a second operator or dock, loss of the licence, a bridge or other substitute, or a cap on fares. A sharp rise in the price of renewing the licence could also move the value from the ferry firm to whoever grants it.
>
> **Why this matters:** retention figures help most when the claimed barrier depends on customers staying. Always identify the mechanism before choosing the evidence.

---

### Retention Anchors

**Decision triggers**

- "We were first" → ask, "What now stops a follower?"
- "We have millions of users" → ask how many pay and how many from each cohort stay.
- "Churn is low" → ask whether they had a real alternative and were free to leave.

**Invariants**

- A head start is a lead, not a barrier.
- A barrier needs a named cause and a follower who cannot profitably overcome it.
- "None" is a valid answer to the mechanism question.
- A verdict should state what evidence would change it.

**Error traps**

- Treating cumulative sign-ups as current customers.
- Treating recognition as willingness to pay.
- Averaging locked-in and free-to-leave customers together.
- Assuming today's switching cost survives the follower's next offer.
