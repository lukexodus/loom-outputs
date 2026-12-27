## Chapter 6 Synthesis: Hidden Information

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    H["Hidden information:<br/>one side cannot see something that matters"]
    H --> T["Hidden TYPE<br/>quality or risk already there"]
    H --> A["Hidden ACTION<br/>choice made after the deal"]

    T --> P["One price or premium<br/>for different types"]
    P --> S["Adverse selection:<br/>good items or low-risk people leave"]
    S --> W["Average worsens,<br/>price moves against those left"]
    W -->|"may repeat"| S
    W --> D["Useful trades can disappear<br/>(deadweight loss)"]

    A --> M["Moral hazard:<br/>protection weakens care"]
    M --> L["More expected loss,<br/>higher break-even premium"]
    L -.->|"can push low-risk out"| S

    SG["Signal: informed side acts"] -.->|"can reveal"| T
    SC["Screen: uninformed side<br/>offers a menu"] -.->|"can reveal"| T
    CE["Certification:<br/>outsider checks"] -.->|"can reveal"| T
    RE["Reputation:<br/>future business at risk"] -.->|"informs buyers"| T
    RE -.->|"disciplines"| A
    MA["Mandate or pooling rule"] -.->|"limits exit"| S
    DM["Deductible or monitoring"] -.->|"restores care"| M

    SG --> X["Test every fix:<br/>can it be faked, who is shut out,<br/>what does it cost?"]
    SC --> X
    CE --> X
    RE --> X
    MA --> X
    DM --> X
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode to watch |
| --- | --- | --- | --- |
| **A: Adverse selection** vs **B: Moral hazard** | The question is *who joins or stays* | The question is *what they do after the deal* | A costly pool can show both, so a higher average bill alone does not tell you which |
| **A: Market unraveling** vs **B: Premium spiral** | Sellers know quality, so the price buyers offer falls and better items leave | Buyers of insurance know their risk, so the premium rises and lower-risk members leave | Assuming either must run to total collapse. It can stop at a price that still works |
| **A: Signal** vs **B: Screen** | The side that *knows* takes a costly action | The side that *does not know* designs choices | A signal fails if copying pays. A screen may give one type a worse deal |
| **A: Separating** vs **B: Pooling** | Different types choose differently, so choice reveals type | Different types choose the same, so choice reveals nothing | Calling something a signal just because it is expensive |
| **A: Reputation** vs **B: Certification** | Repeat business and discoverable faults give the seller something to lose | Buyers need assurance before they can learn from experience | Sellers reset bad records, or the checker wants to please whoever pays |
| **A: Mandate** vs **B: Deductible** | The problem is low-risk people leaving | The problem is insured people taking less care | A mandate does not create care. A deductible can also serve as a screen, so ask what job it is doing |

### Interleaved Practice Set

> [!question] 1. The phone-cover plan  
> An insurer sells one phone repair plan. There are 100 careful owners (expected yearly repair bill $20, will pay at most $30) and 100 clumsy owners (expected bill $100, will pay at most $120). There are no running costs.
>
> a) The insurer charges the average bill of everyone. What happens?
>
> b) Once insured, clumsy owners stop using phone cases, and their expected bill rises to $130. Their maximum payment stays $120. What happens now?
>
> c) With a $40 deductible, they keep using cases. The insurer's expected bill is $80 per member, and they will pay at most $90 for this thinner plan. Does the market work?

> [!check]- Answer & Why  
> a) The average is (20 + 100) / 2 = **$60**. Careful owners leave because $60 is more than $30. The premium rises to **$100**, which clumsy owners will pay. The spiral stops there. This is **adverse selection**. Careful owners' trades were worth making ($30 value against $20 cost), so $10 × 100 = **$1,000** of gains is lost.
>
> b) The break-even premium becomes $130, above the $120 maximum. **The market disappears.** The new problem is **moral hazard**: the same members behave differently after buying.
>
> c) Yes. A premium from $80 to $90 covers costs and attracts buyers. Members give up some protection, but keeping part of the loss restores a reason to take care.

> [!question] 2. The warranty that stopped talking  
> Buyers pay $80 more for a used laptop with a warranty. Offering it costs a seller of good laptops $30 and a seller of bad laptops $120.
>
> a) Does the warranty reveal quality?
>
> b) Sellers discover they can close their accounts, reopen under new names and dodge most claims. The bad seller's cost falls to $40. What changes?

> [!check]- Answer & Why  
> a) Yes. The $80 reward is above the good seller's $30 cost and below the bad seller's $120 cost. Good sellers offer it and bad sellers do not: **separating**.
>
> b) Bad sellers now gain $80 − $40 = $40 by copying. Both types offer the warranty: **pooling**. Buyers who learn this will discount it, and good sellers may leave. A signal that depends on future penalties fails when the seller can walk away from them.

> [!question] 3. Name the gap, then the tool  
> For each case, say what is hidden and what tool is at work or needed.
>
> a) A courier on a flat day rate may or may not handle parcels carefully.
>
> b) A lender offers a low rate if you pledge your motorbike, or a higher rate with nothing pledged.
>
> c) A welder spends months of evenings preparing for a hard trade exam to show employers her skill.
>
> d) A health plan attracts many people who already expect large bills.

> [!check]- Answer & Why  
> a) **Hidden action**, so moral hazard. Use some monitoring, or make pay depend partly on damage. Charging for damage also puts bad-luck risk on the courier.
>
> b) **Hidden type** (repayment risk), tackled by a **screen**. The lender designs the menu. It works only if safer and riskier borrowers choose differently, and safe borrowers with nothing to pledge may get worse terms.
>
> c) **Hidden type**, tackled by a **signal** carried by a **certificate**. She takes the costly action and an outsider vouches for the result. It separates only if copying costs less-skilled welders more than it gains them.
>
> d) **Hidden type** (risk), so adverse selection. The key fact is who joins, not a change in behaviour afterwards.

> [!question] 4. The 95% pass rate  
> A tutoring centre advertises that 95% of its students pass. It turns away weak applicants and drills only past exam questions. What does the number tell parents, and how would you improve it?

> [!check]- Answer & Why  
> It tells them that *admitted* students often pass. It does not show how much the centre helped. Two ways to game it are visible: **choosing students** likely to pass anyway, and **narrowing teaching** to what is measured.
>
> A better report shows improvement from a starting test, together with the number of applicants refused and students who dropped out. It costs more to collect and can still be gamed, for example by encouraging low scores on the starting test. An independent tester would reduce that risk, at a further cost.

### Novel Transfer Challenge

> [!question] The rooftop solar puzzle  
> Homeowners cannot tell careful solar installers from sloppy ones, and faults take years to appear.
>
|  | Careful firm | Sloppy firm |
| --- | --- | --- |
| Cost of doing a job | $5,000 | $3,000 |
| Value of the job to a homeowner | $6,000 | $3,500 |
>
> Half the firms are of each kind.
>
> a) With no information, buyers will pay at most the average value. Who stays?
>
> b) A platform proposes star ratings collected one week after installation. Would this help?
>
> c) Suppose warranted jobs sell for $5,500 and unwarranted jobs for $3,300. A warranty is expected to cost careful firms $200 and sloppy firms $2,000. Does it separate them?
>
> d) A stronger warranty, backed by a deposit held by a third party, costs careful firms $300 and sloppy firms $2,600, including all costs of the deposit. Does this work, and is it worth it?

> [!check]- Answer & Why  
> a) The average value is (6,000 + 3,500) / 2 = **$4,750**, below the careful firm's $5,000 cost. Careful firms leave. Buyers then expect sloppy work and pay at most $3,500. Each careful job that does not happen loses $1,000 of possible gain.
>
> b) Very little. The faults are not yet visible, so the rating may reward politeness and tidy panels. Reputation needs faults to be discovered and a seller who still has future business to lose.
>
> c) **No.** A sloppy firm earns 5,500 − 3,000 − 2,000 = **$500** by copying, compared with 3,300 − 3,000 = $300 without the warranty. The extra revenue of $2,200 exceeds its $2,000 warranty cost.
>
> d) **Yes, under these numbers.** A sloppy firm would earn 5,500 − 3,000 − 2,600 = **−$100** by copying, so it stays unwarranted and earns $300. A careful firm earns 5,500 − 5,000 − 300 = **$200**, so it returns. The $300 warranty cost is less than the $1,000 gain rescued per careful job. The deposit matters because closing the firm no longer erases the promise.
>
> Two checks remain. Who decides whether a fault is covered? Can small careful firms afford the deposit? Also, if care is a choice rather than a fixed type, a warranty can reduce **moral hazard** too, because cutting corners now costs the installer.
