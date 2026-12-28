## Chapter 3 Synthesis: Contracts as Risk-Allocation Machines

### Cross-Unit Mental Model Map

Read every clause as moving a risk, which changes behavior, but only as far as the law and the money allow.

```mermaid
flowchart TD
    A["Something can go wrong"] --> B{"Does the contract speak to it?"}
    B -->|No| C["Default rule fills the gap"]
    B -->|Yes| D["Clause places the risk"]
    D --> E["Force majeure: excuses performance"]
    D --> F["Warranty or disclaimer: gives or refuses a promise"]
    D --> G["Indemnity, cap, carve-out: moves the bill"]
    D --> H["Pre-agreed damages: prices breach"]
    E --> I{"Will the law back it?"}
    F --> I
    G --> I
    H --> I
    I -->|"Mandatory rule applies"| J["Clause cut back or defeated"]
    I -->|Yes| K["Legal allocation"]
    C --> K
    J --> K
    J -.->|"Reader still believes it"| L["Bluff effect"]
    K --> M["Remedy: what can be claimed"]
    M --> N["Collection: what is actually paid"]
    N --> O["Real stake of each side"]
    L --> O
    O --> P["Care, breach, or renegotiation"]
    O --> Q["Who chooses to sign up"]
    P --> A
    Q --> A
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A:** Default rule **B:** Mandatory rule | The parties may replace it | Agreement cannot override it | Assuming that anything signed is binding |
| **A:** Force majeure **B:** Liability cap | An event may **excuse performance** | Money is owed but **limited in amount** | Using a cap analysis before asking whether there is any liability |
| **A:** Warranty **B:** Disclaimer | A promise is **given** | A promise is **refused** | Excusing a broken warranty because the seller was careful |
| **A:** Indemnity **B:** Cap | Deciding who must cover a bill | Deciding how much can be demanded | Treating a promise to pay as money in hand |
| **A:** Carve-out **B:** Mandatory rule | The **contract** takes a loss outside the cap | The **law** overrides the contract | Thinking every serious loss is automatically uncapped |
| **A:** Moral hazard **B:** Adverse selection | Protection changes what people **do** | Protection changes **who joins** | Expecting a deductible to solve both equally well |
| **A:** Deductible **B:** Cap | The protected person pays the **first** slice | The protected person bears what is **above** the limit | Mixing up which end of the loss stays with you |
| **A:** Damages **B:** Specific performance | Money can buy a reasonable substitute | No real substitute exists | Assuming delivery will always be ordered |
| **A:** Pre-agreed damages **B:** Penalty | The sum is proportionate to the loss or interest at stake | The sum is excessive against it | Calling any large sum a penalty |
| **A:** Unfair term **B:** Bluff clause | Asking whether the law will back it | Asking whether people obey it anyway | Assuming a weak clause is a harmless one |

### Interleaved Practice Set

> [!question] Problem 1: The Convenient Flood  
> A seller agrees to deliver one batch of tiles for ₱200,000. Nothing has been paid. The force majeure clause excuses "flood damaging the seller's premises, if notice is given within 2 days."
>
> A flood closes a nearby road for one day, but the premises stay dry. That week, another buyer offers ₱260,000, and the seller takes it, blaming the flood. The first buyer pays ₱240,000 for replacement tiles and loses another ₱15,000 from the delay. It saves nothing. The seller's cost is the same whichever buyer gets the batch.
>
> 1. Is the seller excused?
> 2. Does breaching pay if full damages are paid?
> 3. What changes if the seller expects only a 50% chance of having to pay?

> [!check]- Answer & Why
>
> 1. **No, on these facts.** A flood happened, but it did not damage the premises. The listed event did not occur, whether or not notice was given.
> 2. Damages are $D = (240{,}000 - 200{,}000) + 15{,}000 - 0 = 55{,}000$. Breach pays if $N > K + D$. Since $260{,}000 > 255{,}000$, it pays by **₱5,000**, even after the buyer's full loss is covered.
> 3. Expected damages fall to ₱27,500, so the break-even offer falls to ₱227,500. The seller would now breach for some offers that do **not** cover the buyer's full loss.
>
> **Why it matters:** the flood excuse can fail legally and still work practically if it discourages the buyer from claiming.

> [!question] Problem 2: "Don't Worry, the Rigger Pays"  
> A venue hires a lighting rigger. The rigger promises to indemnify the venue for all guest injury claims connected with the event, including those partly caused by the venue. Liability is capped at ₱2,000,000, but personal injury is carved out of the cap.
>
> A possible injury bill is ₱3,000,000, and the rigger can pay at most ₱1,200,000. A stage inspection costs the venue ₱40,000 and cuts the chance of that accident from 5% to 2%. Assume the indemnity is valid and applies either way, and the venue weighs only expected money.
>
> Should the venue inspect? Would your answer change if the rigger could pay ₱2,500,000?

> [!check]- Answer & Why  
> The carve-out means the rigger **owes** the full ₱3,000,000, but the venue can collect only ₱1,200,000. Its real stake is ₱1,800,000.
>
> Inspection is worth $0.03 \times 1{,}800{,}000 = 54{,}000$, which exceeds ₱40,000. **Inspect.**
>
> If the rigger can pay ₱2,500,000, the stake is ₱500,000 and inspection is worth only ₱15,000. On money alone, the venue **skips it**.
>
> **Why:** better protection for the venue can mean worse protection for guests. The tipping point is a stake of about ₱1.33 million. A checkable inspection duty could keep care in place even when the venue is well covered. In a real dispute, also check whether the law allows the indemnity to cover the venue's own fault.

> [!question] Problem 3: The Cancelled Wedding  
> A couple books a photographer for ₱100,000 and pays a ₱30,000 "non-refundable deposit." The contract says that on cancellation, the photographer keeps the deposit **and** the couple must pay the ₱70,000 balance.
>
> They cancel ten months early. The photographer soon rebooks the date at the same price, after ₱2,000 in extra costs. She could only have taken one booking that day.
>
> 1. How would you assess the clause under Philippine law?
> 2. What if they cancel two days before and the date cannot be rebooked?
> 3. Why might the clause succeed even if it is legally weak?

> [!check]- Answer & Why
>
> 1. The clause lets her receive ₱100,000 from the couple plus a new booking, against an apparent extra loss of about ₱2,000. That is a strong case for **reduction** as excessive. Reduction does not guarantee a figure of exactly ₱2,000.
> 2. The case for keeping a substantial sum is much stronger because the booking is likely lost. Still compare the total with her actual interest, including any costs she saves by not doing the work.
> 3. The couple may believe it and find a challenge too costly. They might pay, or keep a booking neither side really benefits from. That is the **bluff effect**.
>
> **Common miss:** the label "non-refundable" does not settle the question.

> [!question] Problem 4: The Phone Protection Plan  
> A shop sells new phones and offers an optional plan that replaces a dropped phone for free. A replacement costs the shop ₱10,000. Half the buyers are careful (5% chance of breakage) and half are clumsy (30%). A careful buyer will pay at most ₱900 for the plan. Ignore administrative costs.
>
> 1. What happens if the shop charges the average expected cost?
> 2. Would a ₱4,000 deductible fix the problem?
> 3. The receipt also says "No return, no exchange." A new phone turns out to have a defective speaker. Does the buyer need the plan?

> [!check]- Answer & Why
>
> 1. The average fee is $0.175 \times 10{,}000 = 1{,}750$. Careful buyers leave, mostly clumsy buyers remain, and the break-even fee rises toward ₱3,000. This is **adverse selection**.
> 2. It **helps but does not fully fix it**. The shop now pays ₱6,000 per claim, so the pooled fee is $0.175 \times 6{,}000 = 1{,}050$, holding breakage rates fixed. Careful buyers now get less cover (expected payout ₱300), so they still have reason to stay out. The deductible does restore a personal reason not to drop the phone, which addresses **moral hazard**.
> 3. **No.** A factory or hidden defect is a different risk from accidental drops. The sign cannot remove the buyer's mandatory protection for defective goods, though it may still discourage a complaint.

### Novel Transfer Challenge

> [!question] The Clinic's Vaccine Fridge  
> A rural clinic rents a solar vaccine fridge for ₱5,000 a month. The contract says:
>
> - **A.** The fridge will stay at a safe temperature for 48 hours without grid power.
> - **B.** The vendor is not liable for failures caused by a typhoon, if it notifies the clinic within 6 hours.
> - **C.** Total liability is limited to the last three months' fees.
> - **D.** If the clinic ends early, all remaining fees are immediately due.
>
> A typhoon cuts grid power for 30 hours. The battery dies after 10 hours because the vendor skipped maintenance. The vendor sends notice after 2 hours. Vaccines worth ₱400,000 spoil. With 20 months left, the clinic wants to switch to a rival charging ₱4,000.
>
> Yearly maintenance costs the vendor ₱3,000 and cuts the yearly chance of such a loss from 10% to 2%.
>
> **Work out:** (1) whether the vendor is excused, (2) who bears the spoilage, (3) why maintenance was skipped, (4) what to ask about leaving, and (5) one redesign.

> [!check]- Answer & Why  
> **1. Excuse.** The promise of 48 hours was broken. Notice was timely, but that meets only one condition. The vendor must also show the typhoon **caused the failure**. The clinic has a strong argument that neglect caused it, since backup power exists for exactly this kind of outage.
>
> **2. Spoilage.** If the cap holds, the clinic claims at most ₱15,000 and bears at least **₱385,000**. It bears more if the vendor cannot pay. Check whether the wording and mandatory law allow the cap to protect this degree of neglect.
>
> **3. Incentives.** With a ₱15,000 stake, maintenance is worth $0.08 \times 15{,}000 = 1{,}200$, less than its ₱3,000 cost. With a ₱400,000 stake, it is worth ₱32,000. The cap can explain the neglect on money grounds, although the facts do not prove the vendor's actual motive.
>
> **4. Leaving.** Ask first whether the vendor's breach is serious enough to let the clinic **end the contract without the fee**. If not, clause D demands ₱100,000, against ₱20,000 in savings from switching. Compare that sum with the vendor's real loss, including costs it saves and whether it can rent the fridge elsewhere. An excessive sum may be reduced. The clinic should not assume it will be, or stop paying without advice.
>
> **5. Redesign.** Require maintenance with records the clinic can check, and carve losses from missed maintenance out of the cap (or set a much higher cap). Back that promise with insurance. Give the clinic an alarm and a duty to move vaccines where it reasonably can, so both sides have a reason to prevent the loss.
>
> **The chain:** broken warranty → excuse tested → cap limits the claim → vendor's stake is too small → care falls → exit fee may keep the clinic tied to the risk.
