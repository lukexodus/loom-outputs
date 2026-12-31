## Sunk, Opportunity and Spillover Cash

### Advance Organizer

A **business case** is a document, usually with a spreadsheet, that argues for spending money on a project. In the previous unit you learned that only **incremental cash flow** counts: the firm's cash *with* the project minus its cash *without* it, where "without" is an honest do-nothing baseline.

This unit applies that test to three kinds of line that often fool people:

| New idea | Plain meaning | Typical error |
| --- | --- | --- |
| **Sunk cost** | Money already spent or unavoidably owed, whatever you decide now | Counting it |
| **Opportunity cost of an owned resource** | Cash you give up because the project takes something you already have | Leaving it out |
| **Cannibalization and spillovers** | Changes the project causes to cash elsewhere in the firm | Forgetting to look |

In the wider course, this is the step that decides *which numbers enter* a valuation. Correct discounting cannot rescue the wrong cash lines.

---

> [!question] Entry Prediction  
> Harbor Foods (a made-up firm) wants to launch frozen meals. All cash is after tax, the required return is 10% a year, and nothing after Year 4 is counted.
>
| Analyst's line | Today | Each of Years 1–4 |
| --- | --- | --- |
| Market study, paid last March | −$200,000 |  |
| New freezing equipment | −$1,000,000 |  |
| Cash from frozen meals |  | +$500,000 |
| Firm's own empty warehouse | $0 | $0 |
>
> The analyst reports a **net present value** (NPV: today's value of the future cash, minus today's price) of **+$385,000**.
>
> You also learn that a tenant would rent the warehouse for $150,000 a year. Some buyers of Harbor's chilled meals would switch to frozen, losing $100,000 a year. Frozen-meal buyers would add $30,000 a year of cash from Harbor's sauces.
>
> **Commit now:** after fixing the model, is the NPV higher, about the same, lower but positive, or negative?

> [!check]- Answer & Why  
> **Negative, about −$112,000.** One fix helps the project (the study comes out). Two fixes hurt it much more (lost rent and lost chilled-meal cash), and the sauce sales only partly offset them. The analyst's arithmetic was fine. The choice of lines was wrong, so a precise-looking $385,000 pointed to the wrong decision.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two versions of the future

Picture Harbor Foods twice. In one version it launches frozen meals. In the other it does not.

- In **both** versions, the $200,000 study was paid last March. No decision today brings it back.
- Only in the version **without** frozen meals does a tenant pay rent for the warehouse.
- The chilled and sauce businesses exist in both versions, but they earn **different amounts**.

#### Representational: the two-world ledger

Figures are in thousands of dollars. "Today" lines happen once; "yearly" lines repeat in Years 1–4.

| Line | With project | Without project | With − Without | Verdict |
| --- | --- | --- | --- | --- |
| Study (already paid) | −200 | −200 | **0** | Exclude: sunk |
| Equipment (today) | −1,000 | 0 | **−1,000** | Include |
| Frozen meals (yearly) | +500 | 0 | **+500** | Include |
| Warehouse rent (yearly) | 0 | +150 | **−150** | Include: opportunity cost |
| Chilled meals (yearly) | +800 | +900 | **−100** | Include: cannibalization |
| Sauces (yearly) | +230 | +200 | **+30** | Include: helpful spillover |

```mermaid
flowchart TD
    A["One line of the business case"] --> B{"Does the firm's total cash differ<br/>WITH the project vs WITHOUT it?"}
    B -- No --> C["EXCLUDE"]
    C --> C1["Spent or owed either way:<br/>sunk cost"]
    C --> C2["Future cash that happens either way"]
    B -- Yes --> D["INCLUDE only the difference"]
    D --> D1["The project's own cash"]
    D --> D2["Best other use given up:<br/>opportunity cost"]
    D --> D3["Cash elsewhere in the firm:<br/>cannibalization or helpful spillover"]
```

#### Abstract: the invariant rule

$$
\text{Incremental cash}_t = \text{Whole-firm cash with}_t - \text{Whole-firm cash without}_t
$$

Here $t$ is the year. The key words are **whole firm**. The boundary of the analysis is not the project's own budget, its building or its department.

---

#### Worked example: rebuilding Harbor's case

**Step 1. Remove the sunk study.**  
*Why:* it is identical in both worlds, so it cancels. Today's cash becomes −$1,000,000.

**Step 2. Charge the forgone rent, −$150,000 a year.**  
*Why:* no invoice arrives, but Harbor ends each year with $150,000 less than it otherwise would.

**Step 3. Add both spillovers, −$100,000 and +$30,000 a year.**  
*Why:* shareholders own the whole firm, including the chilled and sauce businesses.

**Step 4. Total the yearly cash.**

$$
500{,}000 - 150{,}000 - 100{,}000 + 30{,}000 = 280{,}000
$$

**Step 5. Discount it.** The **discount factors** (today's value of $1 received in each year) at 10% are 0.909, 0.826, 0.751 and 0.683. The yearly cash is the same each time, so you can add the factors first: their sum is about 3.170.

$$
\text{NPV} = 280{,}000 \times 3.170 - 1{,}000{,}000 \approx -112{,}000
$$

**Decision:** reject the project as proposed.

The bridge from the analyst's answer to yours, with each yearly item converted to today's value:

| Step | Change to NPV | Running NPV |
| --- | --- | --- |
| Analyst's figure |  | +$385,000 |
| Remove study | +$200,000 | +$585,000 |
| Charge forgone rent | −$475,000 | +$110,000 |
| Charge lost chilled cash | −$317,000 | −$207,000 |
| Add sauce cash | +$95,000 | **−$112,000** |

---

#### Faded example: your turn to finish

Northside Bakery may open a café in a room it owns above its shop. The rate is 10%, the life is 3 years, and the discount factors sum to about 2.487.

| Line | Amount | Verdict |
| --- | --- | --- |
| Architect's drawings, already paid | $8,000 | **Exclude**: same in both worlds |
| Fit-out today | $60,000 | **Include**: spent only with the café |
| Café cash, yearly | +$45,000 | **Include** |
| Room is now rented to a dentist, yearly | $12,000 | *You decide* |
| Shop customers move to the café, yearly shop cash lost | $6,000 | *You decide* |

> [!question] Complete the case  
> Give the verdict and sign for the last two lines. Then find the yearly incremental cash and the NPV.

> [!check]- Answer & Why
>
> - **Rent: include as −$12,000.** The café ends rent the firm would otherwise receive.
> - **Lost shop cash: include as −$6,000.** The café causes this loss inside the same firm.
> - **Yearly cash:** $45{,}000 - 12{,}000 - 6{,}000 = 27{,}000$
> - **NPV:** $27{,}000 \times 2.487 - 60{,}000 \approx +7{,}100$
>
> Accept. A sloppy version (drawings counted, rent and lost sales ignored) would show about +$43,900. The decision survives, but the cushion is far thinner. Correcting a model does not always reverse the answer.

---

### First-Principles Mechanism & Misconceptions

#### Why the rule works

A decision can only change what has not yet been settled. Its worth is therefore the **difference** it makes. Anything identical on both sides of the choice subtracts to zero, however large or painful it is. Anything that differs counts, even if no payment is ever recorded under the project's name.

#### Misconception 1: "The project must earn back the study"

> [!question] Predict  
> Suppose that, ignoring the $200,000 study, a project has an NPV of +$150,000. It cannot "earn back" the study. Accept or reject?

> [!check]- Answer & Why  
> **Accept.**
>
| Choice | Study | Project | Firm's position |
| --- | --- | --- | --- |
| Reject | −$200,000 | $0 | −$200,000 |
| Accept | −$200,000 | +$150,000 | **−$50,000** |
>
> **Refutation:** rejecting does not recover the study. It only throws away $150,000 of value on top of it.
>
> **Repair:** ask, "Can any choice I make now change this cash?" If not, leave it out. The study may show that money was spent badly, which is a fair review question, but it is not an input to today's decision.

**Where the boundary lies.** Before the study is ordered, its fee *can* still be avoided, so it counts in the decision to order it. After the firm is bound to pay, it is sunk, even if the bill has not yet been paid. If part of a fee can still be cancelled, that part is not sunk.

#### Misconception 2: "We own the building, so it is free"

> [!question] Predict  
> Two firms run the identical project for four years. One rents a warehouse for $150,000 a year. The other owns an identical one that a tenant would rent for $150,000. Is the project worth more to the owner?

> [!check]- Answer & Why  
> **No.** The renter *pays* $150,000 a year. The owner *gives up* $150,000 a year. Each is that much poorer than without the project.
>
> **Refutation:** ownership gives the firm a valuable asset. It does not make using the asset on this project costless.
>
> **Repair:** ask, "What is the best thing we would do with this resource if the project did not exist?" Charge that.

Three boundary conditions:

- **No other use, no charge.** If nobody would rent or buy the space and the firm has no use for it, its opportunity cost is zero.
- **Best alternative only.** If the space could be rented *or* used for storage, charge the more valuable one, not both.
- **Original price is irrelevant.** What Harbor paid for the warehouse years ago is sunk. What it gives up from now on is not.

---

### Contrasting Cases

#### Case A: the takeover that "has to close"

A buyer has spent $3 million on **due diligence** (investigating a company before buying it). The target is worth $80 million on its own, plus $15 million of synergies to this buyer. The seller asks $100 million.

- Walk away: the buyer is down $3 million.
- Buy: down $3 million, plus $5 million more (paying $100 million for $95 million of value), so **$8 million**.

The $3 million is sunk. "We've come too far to stop" turns it into a reason to destroy more value.

#### Case B: the same trap in a road concession, with a twist

A bidder has spent $5 million preparing a toll-road bid and has won. A revised traffic forecast now values the future cash at $180 million, against $200 million of required investment.

| Situation | Sign (from today) | Walk away (from today) | Better choice |
| --- | --- | --- | --- |
| No penalty for withdrawing | −$20m | $0 | Walk away |
| $25m deposit lost on withdrawal | −$20m | −$25m | Sign |

The $5 million is excluded from both rows. The deposit is *not* sunk in the second row, because the decision still determines whether it is lost.

#### Case C: "free" public land

A government gives a road concession land it could otherwise lease for $2 million a year. The new road also draws drivers from a government-owned toll bridge, cutting its cash by $3 million a year.

The announcement says "no cost to taxpayers." With versus without, the public side is giving up $5 million a year: $2 million of opportunity cost and $3 million of cannibalization. Any benefits of the road must be weighed against this.

#### Non-examples: looks relevant, but is not

| Line | Why it is excluded |
| --- | --- |
| Frozen meals are assigned $40,000 a year of the existing chief executive's salary | The salary is paid either way. Reassigning it between departments changes no cash. It is not sunk, since it lies in the future, but the difference is zero. |
| A rival will launch frozen meals regardless, cutting Harbor's chilled cash from $900,000 to $800,000 even without Harbor's project | If chilled cash is $800,000 in both worlds, Harbor's project causes no cannibalization. |

The second line matters: the "without" world is **not** automatically today's figures carried forward.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a paid study is excluded but unpaid, forgone rent is included. Use one test for both.

> [!check]- Answer & Why  
> The test is whether whole-firm cash differs with versus without the project. The study is spent in both worlds, so the difference is zero. The rent arrives only in the world without the project, so taking the space lowers cash. Whether a payment was made *for the project* does not decide it.

> [!question] 2. Discrimination  
> Include or exclude? Give the sign where included.
>
> - (a) $90,000 of patent research paid last year
> - (b) A $40,000 consultant fee, not yet paid, but owed whether or not you proceed
> - (c) A spare machine the project would use, which could otherwise be leased out for $25,000 a year
> - (d) A share of existing head-office rent assigned to the project
> - (e) A new razor handle that raises the firm's blade-sale cash by $70,000 a year

> [!check]- Answer & Why
>
> - (a) **Exclude.** Already spent: sunk.
> - (b) **Exclude.** Unpaid but unavoidable, so it is the same in both worlds.
> - (c) **Include, −$25,000 a year.** Forgone lease cash.
> - (d) **Exclude.** The firm pays the same rent either way.
> - (e) **Include, +$70,000 a year.** A spillover can help.

> [!question] 3. Novel transfer  
> A hotel may replace its car park with a conference hall. Use 10%, 3 years (factors sum to 2.487), and count nothing later.
>
> - Feasibility study already paid: $50,000
> - Hall cost today: $900,000
> - Hall cash: $400,000 a year
> - The car park could keep earning $90,000 a year, or be leased for $70,000 a year
> - Conference guests add $40,000 a year of restaurant cash
> - With the hall, small meeting-room cash falls by $60,000 a year. Without it, a new rival would still cut that cash by $45,000 a year.
>
> The analyst counts only the study, hall cost and hall cash, and reports +$45,000. Rebuild the NPV and decide.

> [!check]- Answer & Why
>
| Item | Yearly cash | Reason |
| --- | --- | --- |
| Hall | +$400,000 | Exists only with the project |
| Car park | −$90,000 | Best alternative only, not $160,000 |
| Restaurant | +$40,000 | Helpful spillover |
| Meeting rooms | −$15,000 | Only the extra loss: $60,000 − $45,000 |
| **Total** | **+$335,000** |  |
>
> The study is excluded as sunk.
>
> $$
> \text{NPV} = 335{,}000 \times 2.487 - 900{,}000 \approx -67{,}000
> $$
>
> **Reject.** The analyst's positive figure came from the wrong set of lines.

> [!question] 4. Spiral link: a dollar later is worth less  
> A colleague fixes Harbor's warehouse omission by charging $4 \times 150{,}000 = 600{,}000$ today. What is wrong? Should you also add a yearly "interest on our money" line?

> [!check]- Answer & Why  
> The rent would arrive over four years, and later dollars are worth less today. The correct present value of the charge is $150{,}000 \times 3.170 \approx 475{,}000$, so the colleague overstates it by about $125,000.
>
> Do **not** add an interest line. The return given up on the money is already in the 10% discount rate, so adding it again counts it twice. The warehouse is different: its forgone rent is not in that rate, so it must appear as a cash line.

---

### Retention Anchors

**Primitives**

- **Sunk cost:** spent or unavoidably owed regardless of the decision. Exclude it.
- **Opportunity cost of an owned resource:** cash from its best alternative use. Charge it.
- **Cannibalization and spillovers:** changes to other cash in the firm, down or up. Include only what the project causes.

**Causal edges**

- Same cash in both worlds → cancels → excluded.
- Project takes a usable resource → alternative cash disappears → charged.
- Project changes customer behaviour → other products' cash changes → counted.
- Wrong lines → precise but wrong NPV → possibly the wrong decision.

**Refuted**

- ✗ "The project must recover the study." Rejecting recovers nothing.
- ✗ "We own it, so it is free." Using it gives up whatever else it could earn.

**One question to carry:** *What cash is different because we said yes?*
