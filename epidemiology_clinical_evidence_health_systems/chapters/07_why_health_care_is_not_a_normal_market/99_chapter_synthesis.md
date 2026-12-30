## Chapter 7 Synthesis: Why Health Care Is Not a Normal Market

**The chapter in one line:** bills are lopsided, so people share them. Sharing changes who pays, who joins and what gets used, while the buyer often cannot judge, wait or switch.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["A few people have very large bills"] --> B["Risk pooling: many pay in"]
    B --> C["Break-even premium: expected bills ÷ members"]
    B --> D["Third-party payment: lower price at the door"]
    D --> E["Moral hazard: use tends to rise"]
    E --> F["Total expected bills"]
    F --> C

    G["Cost sharing: deductible, copayment, coinsurance"] -->|"raises patient price"| H["Less use, both high-value and low-value"]
    H -->|"can lower"| F

    I["Voluntary joining with hidden or unpriced risk"] --> J["Adverse selection: low-cost people leave"]
    C -->|"higher price"| J
    J -->|"average cost of stayers rises"| C
    K["Penalty or subsidy"] -.->|"helps people stay"| J
    S["Risk adjustment"] -.->|"narrows price gaps between plans"| C

    L["Buyer cannot judge the need"] --> M["Relies on the seller's advice"]
    M -->|"if the seller gains"| N["Supplier-induced demand"]
    N --> F

    O["Buyer cannot wait, or has few rivals to choose"] --> P["Provider market power"]
    P -->|"higher prices or lower quality"| Q["Worse deal for payers and patients"]
    P -->|"higher prices"| F

    R["Spillover to outsiders"] --> T["Too little or too much is bought"]

    L -.->|"Judge"| U["Market test"]
    O -.->|"Wait and Switch"| U
    D -.->|"Pay"| U
    R -.->|"Spill"| U
```

### Side-by-Side Discrimination Table

| Confusable pair | Think of the first when... | Think of the second when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Adverse selection** vs **moral hazard** | *Who joins or stays* differs by risk | *What people do* changes because someone else pays | You add a copayment when the real problem is healthy people leaving |
| **Moral hazard** vs **supplier-induced demand** | The patient's lower price drives extra use | The seller's advice drives extra use | You charge patients for choices their adviser is steering |
| **Information asymmetry** vs **supplier-induced demand** | One side simply knows more | That gap is used to shift purchases beyond what an informed buyer would choose | You treat every expert adviser as dishonest |
| **Risk pooling** vs **risk adjustment** | Members share each other's bills | Money is shifted to plans that drew sicker members | You expect pooling inside each plan to even out differences *between* plans |
| **Penalty** vs **subsidy** | Leaving becomes more costly | Staying becomes cheaper | You forget that the two can put the cost on different people |
| **Urgent need** vs **provider market power** | The buyer cannot delay or easily refuse | The provider faces few alternatives | You add rival providers and expect an unconscious patient to shop |
| **Lower spending** vs **less waste** | The total bill fell | Care with little benefit for its harm and cost fell | You count skipped needed care as a success |

### Interleaved Practice Set

All numbers are made-up teaching examples.

> [!question] Problem 1: The expensive free visit  
> A pool has 1,000 members. Each year 20 of them have a $50,000 hospital bill. Members also make 2,000 clinic visits at $150 each. The pool then makes visits free, and visits rise to 2,600.
>
> A board member says, "The increase is pure waste. Put a $1,500 yearly deductible on everything."
>
> Find both break-even premiums (before and after free visits), then judge the claim and the proposal.

> [!check]- Answer & Why  
> **Before:** $1,000,000 hospital + $300,000 visits = $1,300,000, or **$1,300 per member**.
>
> **After:** $1,000,000 + $390,000 = $1,390,000, or **$1,390 per member**.
>
> - The $90 rise is consistent with moral hazard, if nothing else changed. It does not show that the extra 600 visits were waste. Some may be needed care that was once skipped.
> - A $1,500 deductible would make most members pay the full price of their visits, so useful and low-value visits could both fall.
> - It would do much less to the biggest costs. If hospital cases stay the same, the pool still pays $48,500 for each of 20 cases, or $970,000.
> - **Better test:** ask how much use falls, which care falls, who gives it up and what happens to health.

> [!question] Problem 2: Who is left?  
> A voluntary plan charges everyone the same break-even premium. People stay if their price is within their limit.
>
| Group | People | Expected bill each | Limit |
| --- | --- | --- | --- |
| Low risk | 600 | $1,000 | $2,000 |
| Medium risk | 300 | $4,000 | $5,000 |
| High risk | 100 | $12,000 | $14,000 |
>
> (a) What happens over successive years? (b) What equal subsidy per person would keep everyone in, and who pays for it?

> [!check]- Answer & Why  
> **(a)**
>
> - Year 1: $3,000,000 ÷ 1,000 = **$3,000**. Low-risk people leave.
> - Year 2: $2,400,000 ÷ 400 = **$6,000**. Medium-risk people leave.
> - Year 3: $1,200,000 ÷ 100 = **$12,000**. High-risk people stay.
>
> This is adverse selection. The spiral stops with 100 members.
>
> **(b)** A **$1,000** subsidy cuts the $3,000 price to $2,000, so all three groups stay. It costs $1,000 × 1,000 = **$1,000,000**, paid from the public budget (or another funder).
>
> Low-risk members still pay $1,000 more than their expected bill. That extra helps cover sicker members. This assumes bills do not change.

> [!question] Problem 3: Twelve sessions  
> Rosa has a sore shoulder. Her clinic owns a physiotherapy unit and advises 12 sessions. Her insurer pays the full cost, and Rosa agrees at once. Is this moral hazard, supplier-induced demand, or neither? What would help you tell?

> [!check]- Answer & Why  
> **You cannot tell yet.** Twelve sessions may be exactly what she needs.
>
> - **Moral hazard** fits if she accepts care she would have declined had she paid.
> - **Supplier-induced demand** fits if the clinic's gain pushes the advice beyond what an informed patient would choose.
> - Both can happen together.
>
> **Useful checks:** an opinion from someone who earns nothing from the sessions, and a comparison of advice and results for similar patients at clinics without their own unit.
>
> A copayment might reduce her use, but it would not tell her whether she needs the sessions.

> [!question] Problem 4: One rule for two services  
> A remote town has one hospital. The council proposes posted prices and 20% coinsurance for both (a) emergency heart attack care and (b) a vaccine against a contagious disease. Apply **Judge, Wait, Switch, Pay, Spill**. Will one rule work for both?

> [!check]- Answer & Why
>
| Test | Heart attack care | Vaccine |
| --- | --- | --- |
| Judge | Very hard for the patient | Possible with good information |
| Wait | No | Often somewhat |
| Switch | No practical choice | Few or no choices here |
| Pay | 20% may be a very large sum | A smaller fee may still deter |
| Spill | Not the main issue | Protection can extend to others |
>
> **One rule fits poorly.** In an emergency, coinsurance mostly shifts cost to the sick and can do little to create shopping. For the vaccine, a charge can reduce uptake of something already likely to be underbought because of its helpful spillover. A low or zero patient price for the vaccine makes more sense.
>
> Posted prices do not add rivals or time.

### Novel Transfer Challenge

> [!question] The dairy cooperative  
> Farmers in a valley start a voluntary insurance fund for 500 cows. They expect 25 serious illnesses a year at $8,000 each.
>
> The rules are:
>
> - One price per cow, and any cow can be added at any time.
> - Vet visits and treatment are free to the farmer.
> - The valley's only vet decides treatment and is paid for each one.
> - Farmers pay the full price of a vaccine against a contagious cattle disease.
>
> Find the break-even premium per cow. Then identify the weak points, suggest a fix for each and say what the fix costs or risks.

> [!check]- Answer & Why  
> **Premium:** 25 × $8,000 = $200,000, and $200,000 ÷ 500 = **$400 per cow**. This covers expected bills only.
>
| Weak point | Concept | Possible fix | Cost or risk |
| --- | --- | --- | --- |
| Farmers can add a cow once it looks sick | Adverse selection | Fixed sign-up dates or whole-herd enrolment | Some farmers may not join |
| Free visits and treatment | Moral hazard | Small charge for lower-value services | Sick cows may be seen late |
| Vet advises and earns per treatment | Information asymmetry, possible induced demand | Treatment guidelines and spot checks by another vet | Checking costs money |
| Only one vet | Market power | Agreed fee schedule or access to an outside vet | The vet may leave, or travel may be costly |
| Vaccine paid fully by each farmer | Helpful spillover | Fund pays part or all of it | Premiums or outside funding must rise |
| Disease can hit many herds at once | Shared shock | Reserves or backup insurance for the fund | Higher premiums now |
>
> **Why the shared shock matters:** if an outbreak made 150 cows seriously ill at $8,000 each, bills would be $1,200,000, or $2,400 per cow. That is six times the premium. Adding more cows from the same valley would not remove this danger.
>
> **The key link:** the fixes interact. A visit charge meant to limit low-value use could delay reporting of a contagious illness and spread it. Keep visits for suspected contagious disease free.
