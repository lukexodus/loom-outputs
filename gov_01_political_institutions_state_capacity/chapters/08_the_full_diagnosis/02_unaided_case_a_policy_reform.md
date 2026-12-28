## Unaided Case: A Policy Reform

### Advance Organizer

**Goal.** Given a reform you have never seen, forecast whether it will pass and work, then propose one design change.

**Refresher (ch08.it01, Choosing Lenses and Ranking Causes):** try the relevant ways of explaining a case, then rank the causes to find the **binding constraint**, the one that blocks success even if the others are fixed.

**When to use this procedure:** a change has been proposed, its results are not yet known, and someone must decide whether to back it, amend it or wait.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Feasibility forecast** | A before-the-fact judgment of whether a reform will pass and work, with reasons |
| **Loser compensation** | Adding something of value for those the reform hurts, so they prefer the whole package to the status quo |
| **Reform sequencing** | Choosing the order of steps so early steps build the support or ability that later steps need |

All cases and numbers below are invented for practice.

> [!question] Entry Prediction  
> A president proposes replacing fertilizer handed out by provincial governors with phone vouchers sent straight to farmers. Experts agree the design would cut theft. The Senate, where governors have many allies, must approve it.
>
> Will good design be enough for this reform to pass and work? Name what you would check.

> [!check]- Answer & Why  
> No. Good design shows what *could* happen if people cooperate and the system functions. It does not show that the Senate will agree, that dealers will have fertilizer, or that reported results will be honest. Each needs its own check.

### Conceptual Why + Worked Example

A reform can fail in the three ways from *Three Ways a Policy Fails* (ch01.it03): it is never adopted, it is adopted but not delivered, or it backfires. The forecast checks each in turn.

```mermaid
flowchart TD
    A["1. State the change and the status quo"] --> B["2. Pass? Veto players and leader's survival"]
    B --> C["3. Delivered? Chain of steps and agents"]
    C --> D["4. Backfire? Measures and gaming"]
    D --> E["5. Find the binding constraint and change one design feature"]
    E -->|"Run the checks again"| B
```

The loop matters because a change that solves one problem can create another.

#### The case

- **Status quo:** governors buy and distribute all fertilizer. Only 55% of eligible farmers receive it.
- **Proposal:** move 100% of the budget to phone vouchers.
- **Approval:** the president proposes; the lower house and Senate must both pass it.
- **Beliefs:** Senate members accept that vouchers would reduce theft.

#### Step 2: Will it pass?

The pivotal lower-house member prefers 80% of the budget in vouchers. The pivotal Senator prefers 10%. (The pivotal member is the one whose vote makes the majority.)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 165" width="100%" role="img" aria-label="Number line of voucher share showing the win set between 0 and 20 percent, far from the 100 percent proposal">  
<title>Voucher share and the win set (svg_diagram)</title>  
<rect x="60" y="68" width="104" height="24" fill="currentColor" opacity="0.2" />  
<line x1="60" y1="80" x2="580" y2="80" stroke="currentColor" stroke-width="2" />  
<circle cx="60" cy="80" r="6" fill="currentColor" />  
<circle cx="112" cy="80" r="6" fill="currentColor" />  
<circle cx="476" cy="80" r="6" fill="currentColor" />  
<circle cx="580" cy="80" r="6" fill="currentColor" />  
<line x1="164" y1="68" x2="164" y2="92" stroke="currentColor" stroke-width="2" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="112" y="50">Senate 10%</text>  
<text x="476" y="50">Lower house 80%</text>  
<text x="580" y="28">Proposal 100%</text>  
<text x="60" y="115">Status quo 0%</text>  
<text x="164" y="115">20%</text>  
<text x="112" y="145">Shaded: win set</text>  
</g>  
</svg>

- The Senator accepts only what is closer to 10% than 0% is: **above 0% and below 20%**.
- The lower-house member accepts any share above 0% up to 100%.
- The overlap, the **win set** (the zone of agreement from ch02.it03), is above 0% and below 20%.

*Why this step:* the proposal at 100% is outside the win set, so **it fails as written**. Another study on theft would not help, because the Senate already accepts the finding. The obstacle is what governors lose, an incentive problem rather than ignorance.

The president must also *want* to push it (*Will the Leader Back the Reform?*, ch06.it05). Governors help deliver his election coalition. That is effective power that a reading of the constitution alone would miss.

#### Step 3: If passed, will it be delivered?

Each rate is the share who get through that step, among those who got through the step before.

| Step a farmer depends on | Success rate |
| --- | --- |
| Farmer is on the registry | 0.90 |
| Phone receives the voucher | 0.80 |
| Nearby dealer has stock | 0.75 |
| Dealer honors the voucher | 0.90 |

$$
0.90 \times 0.80 \times 0.75 \times 0.90 = 0.486
$$

About **49%** would receive fertilizer, fewer than the 55% who receive it now.

*Why this step:* every farmer must clear *all four* steps, so losses multiply. The weakest link is dealer stock.

#### Step 4: Could it backfire?

If officials are judged on **vouchers redeemed**, dealers could record redemptions without handing over fertilizer. Pair that figure with random visits asking farmers what they received. This guards against Goodhart's Law: a measure used as a target stops being a reliable measure.

#### Step 5: Change the design, then check again

**Binding constraint:** adoption. Nothing can be delivered without a law.

The president could shrink the reform to below 20%, or keep it large and **compensate the losers** with a rural road grant that governors direct. The grant adds a second issue, so the one-line picture is no longer enough. Use a tally of value to the pivotal Senator, on an invented point scale:

| Part of the package | Value |
| --- | --- |
| Loses control of fertilizer buying | −60 |
| Gains goodwill from farmers | +10 |
| Gains the road grant | +60 |
| **Net compared with status quo** | **+10** |

Without the grant the net is −50; with it, +10, so the Senator would vote yes. Assume the president and lower house still prefer the package after paying its cost, and the Senator believes the grant will actually be paid.

**Run the checks again.** Delivery is still 49%, so it is now the main gap. **Sequence the reform:** first recruit and supply dealers while old distribution continues, then switch to vouchers. If dealer stock rises to 0.95:

$$
0.90 \times 0.80 \times 0.95 \times 0.90 \approx 0.62
$$

**Feasibility forecast:** the original bill is very likely to fail. With compensation, passage is plausible. With dealers prepared first, delivery could reach about 62%, above today's 55%. The road grant may itself leak money, so it needs audits too.

### Faded Example

**Case.** A national government wants all business licenses moved from city counters to an online system within one year.

- Today, 60% of applicants get a license within 30 days.
- The governing party holds a disciplined parliamentary majority.
- City clerks, supervised by mayors, must enter old paper records. Some clerks now collect unofficial fees.
- The official target is "licenses issued within 3 days of a *complete* file."

**Step 1, completed:** the change is from counter licensing to online licensing; the comparison is 60% within 30 days.

**Step 2, completed:** passage is likely. Party discipline means parliament rarely acts as a separate block on the government. Mayors cannot veto the law, but they can stall its delivery.

> [!question] Fill in Steps 3 to 5  
> An applicant gets a license within 30 days only if they can file online (0.80), city records have been entered (0.50), and an inspector visits in time (0.90).
>
> 3. What share succeeds, and what is the weakest link?
> 4. How might clerks hit the 3-day target without helping applicants?
> 5. Name the binding constraint and one sequencing change. Recalculate if records reach 0.90.

> [!check]- Answer & Why  
> **3.** $0.80 \times 0.50 \times 0.90 = 0.36$, or 36%, well below today's 60%. Records are the weakest link.
>
> **4.** Clerks can label files "incomplete," so the 3-day clock never starts. This is reclassification. Track days from *first submission* to license, and audit a random sample of files.
>
> **5.** Delivery is binding. Keep counters open, fund and check record entry city by city, and switch each city only after its records pass an audit. Then $0.80 \times 0.90 \times 0.90 \approx 0.65$, or about 65%.
>
> **Why:** the parliamentary majority can pass a deadline, but cannot by itself make records exist. Clerks who lose fees have reason to delay. Record-entry pay could partly compensate them, but it needs checking against actual output. A public agency also cannot simply drop difficult applicants as a firm might drop unprofitable customers.

### Boundary Conditions & Failure Modes

| Where the procedure can break | What to do |
| --- | --- |
| A loser's political survival depends on what the reform removes | Do not assume any payment is large enough |
| The compensation can be cancelled after the vote | Ask why the loser would believe the promise |
| Compensation recreates the original theft | Count the leak as a cost and audit it |
| Delay lets opponents organize or reverse the reform | Weigh preparation time against lost political support |
| Early sites are volunteers with unusual ability | Expect a pilot-to-scale gap |
| Step rates are guesses | Give a range and say the estimate is uncertain |

A forecast states what is likely, not what is certain. Before settling on a binding constraint, apply the rival-lens test: could another explanation, such as lack of capacity instead of resistance, account for the same problem better?

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Hospital payment  
> A federal government wants to raise the share of hospital funding paid per patient treated from **20% today to 70%**. The pivotal member of the national chamber prefers 70%. The pivotal member of the regional chamber, which must also approve, prefers 35%.
>
> Correct payment requires hospital coding (0.80), regional checking (0.75) and on-time treasury payment (0.90). Today, 90% of payments arrive correctly.
>
> Forecast passage and delivery, identify one way the reform could backfire, and propose **one** design change. State what risk remains.

> [!check]- Answer & Why  
> **Passage:** the regional member accepts shares above 20% and below 50%. The national member also accepts that range, so it is the win set. The 70% proposal is likely to fail.
>
> **Delivery:** $0.80 \times 0.75 \times 0.90 = 0.54$. Only about 54% of payments would arrive correctly, against 90% today.
>
> **Backfire:** hospitals may favor easy, profitable patients (cream-skimming) or record patients in higher-paying groups (reclassification).
>
> **One defensible change:** begin below 50%, for example at 40%, to get inside the win set. This solves the immediate passage problem without fixing payment accuracy or gaming. Those risks remain and need coding preparation and audits.
>
> Compensation for regions is also defensible if you explain why its value makes them prefer the package and why they would believe it.

> [!question] Problem 2: Transfer to a ruler and army commanders  
> A ruler stays in power through the support of 12 army commanders. Each controls a border post and keeps part of its fees. Advisers propose a merit-recruited customs service that would greatly raise public revenue.
>
> Forecast what happens and propose one design change.

> [!check]- Answer & Why  
> **Forecast:** full reform is unlikely. It takes private income from the ruler's winning coalition, raising the risk that commanders abandon or remove the ruler. More public revenue does not guarantee the ruler's survival. A law could pass on paper while commanders keep control in practice.
>
> **One defensible change:** sequence it, starting with a new airport customs office that no commander controls. This avoids an immediate loss and builds staff skill and a revenue record.
>
> **Limit:** commanders may still expect to be next and block the first step. Later compensation from new revenue might help, but only if it is valuable and believable enough to replace their income and influence.

### Retention Anchors

**Decision triggers**

- "Experts support it" → ask who can block it and who must carry it out.
- "Someone loses" → ask whether compensation is valuable, believed and affordable.
- "Not ready yet" → ask which step must come first.
- "There is a target" → ask how it could be hit without the real result.

**Invariants**

- Passing a reform and delivering it are separate tests.
- Every required step can reduce delivery.
- Re-run the checks after changing the design.

**Error traps**

- Treating technical quality as a guarantee of adoption or success.
- Assuming the written law shows who holds power in practice.
- Comparing the reform with perfection instead of the status quo.
- Proposing "more training" or "compensation" without saying which constraint it changes.
