## Chapter 0 Synthesis: Ground Floor: Trade, Claims, Time, and Percentages

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Trade: something delivered or paid"] --> P{"Is one side still only promised?"}
    P -->|"Delivered, not yet paid"| R["Customer owes money: an asset"]
    P -->|"Paid, not yet delivered"| D["Business owes goods or service: a liability"]

    F["Who funds the business?"] --> L["Lender: agreed repayment"]
    F --> O["Owner: keeps what is left"]
    L --> C["Cash comes in: an asset"]
    L --> B["Repayment promise: a liability"]
    O --> C
    D --> C

    R --> A["Assets"]
    C --> A
    B --> Li["Liabilities"]
    D --> Li
    A --> E["Equity = Assets - Liabilities"]
    Li --> E

    E --> S["Snapshot: position on one date"]
    S --> Y["Span: what moved between two dates"]
    Y --> K["Tally: opening + increases - decreases = closing"]
    K --> S2["Next snapshot: closing becomes next opening"]

    S --> M["Compare with percentages and ratios"]
    Y --> M
    M --> Q["Ask: of what, over which period, per which unit?"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Money received **B:** Money earned | You are tracking what came in, from any source | You have delivered the goods or service, paid or not | A loan or an advance payment looks like success |
| **A:** Customer owes the business **B:** Business owes the customer | Delivery came first | Payment came first | An obligation gets counted as something owned |
| **A:** Lender **B:** Owner | The provider is due an agreed repayment | The provider gets what remains | You misjudge who absorbs a loss first |
| **A:** Equity **B:** Cash | You want the owner's leftover claim | You want the money on hand | You assume the owner can withdraw value tied up in equipment |
| **A:** Repaying borrowed money **B:** Paying interest not yet listed as owed | Cash and debt both fall, equity is unchanged | Cash falls with no matching debt, equity falls | Every payment to a lender looks like a loss |
| **A:** Snapshot **B:** Span | The question is "how much on this date?" | The question is "how much from start to end?" | A closing balance is read as the period's activity |
| **A:** Net change **B:** Total movements | You want closing minus opening | You want everything that went in and out | A steady balance hides heavy activity |
| **A:** Percentage points **B:** Percent change | You subtract one percentage from another | You measure that gap against the old percentage | A move from 16% to 20% is reported as "up 4%" |
| **A:** Total growth **B:** Per-unit growth | You want the size of the whole | You want what happened for each customer or item | More customers hide less money from each one |

### Interleaved Practice Set

> [!question] Problem 1: The busy month  
> On 1 May a repair shop has cash of 4,000, tools worth 10,000 and a loan of 5,000. During May:
>
> 1. It borrows 6,000.
> 2. A customer pays 2,000 in advance for work to be done in June.
> 3. It finishes a repair for 1,500, to be paid in June.
> 4. It repays 3,000 of the borrowed amount.
> 5. It pays 500 of interest that was not already listed as owed.
>
> Assume nothing else changes and the repair used no materials. Find cash, assets, liabilities and equity on 31 May. Why did cash and equity change by different amounts?

> [!check]- Answer & Why  
> **Cash:** $4{,}000 + 6{,}000 + 2{,}000 - 3{,}000 - 500 = 8{,}500$
>
> **Assets:** cash 8,500 + tools 10,000 + owed by customer 1,500 = **20,000**
>
> **Liabilities:** loan $(5{,}000 + 6{,}000 - 3{,}000) = 8{,}000$, plus 2,000 of work owed = **10,000**
>
> **Equity:** $20{,}000 - 10{,}000 = 10{,}000$
>
> Cash rose by 4,500, but equity rose by only 1,000 (from 9,000). Borrowing, repaying and the advance move assets and liabilities together. Only the finished repair (+1,500) and the interest (−500) change equity here.

> [!question] Problem 2: The missing line  
> A shop's cash tally for January to June reads:
>
| Line | Amount |
| --- | --- |
| Opening cash | 12,000 |
| Received from customers | 45,000 |
| Paid to suppliers | (30,000) |
| New loan | ? |
| Paid for equipment | (18,000) |
| Closing cash | 19,000 |
>
> (a) Find the loan. (b) By what percent did cash change? (c) What would that percent be without the loan, with everything else the same? (d) Customer receipts for July to December are 54,000. What was the growth over the first half?

> [!check]- Answer & Why  
> **(a)** $12{,}000 + 45{,}000 - 30{,}000 + \text{loan} - 18{,}000 = 19{,}000$, so the loan is **10,000**.
>
> **(b)** $(19{,}000 - 12{,}000) \div 12{,}000 \approx$ **58.3% rise**.
>
> **(c)** Cash would close at 9,000, a **25% fall**. The loan reverses the direction of the story.
>
> **(d)** $(54{,}000 - 45{,}000) \div 45{,}000 =$ **20%**. Both spans are six months, so the comparison is like for like. It describes money received, which is not necessarily money earned.

> [!question] Problem 3: The growing gym  
> A gym received 120,000 from members in Year 1 and had 400 members. In Year 2 it received 150,000 and had 600 members. Of the Year 2 money, 30,000 is payment in advance for Year 3. No other advance payments or unpaid fees exist.
>
> The manager says, "We grew 25%." What would you add?

> [!check]- Answer & Why  
> The 25% is correct for **money received**: $30{,}000 \div 120{,}000$.
>
> But only $150{,}000 - 30{,}000 = 120{,}000$ relates to Year 2 service, the **same as Year 1**.
>
> Per member, the amount for that year's service fell from $120{,}000 \div 400 = 300$ to $120{,}000 \div 600 = 200$. That is a fall of **33.3%**, while membership rose 50%.
>
> The other 30,000 is real cash, but on 31 December of Year 2 it comes with a liability to provide service.

> [!question] Problem 4: The flooded storeroom  
> A business has assets of 80,000 and liabilities of 48,000. A flood destroys assets equal to 10% of the total. Nothing is insured.
>
> (a) By what percent does equity fall? (b) How do liabilities as a share of assets change, in points and in percent? (c) What percent rise in equity would restore it?

> [!check]- Answer & Why  
> **(a)** Assets become 72,000. Equity goes from 32,000 to 24,000, a **25% fall**. The 10% loss is measured against all assets, but the owner absorbs it against a smaller base.
>
> **(b)** The share goes from $48 \div 80 = 60\%$ to $48 \div 72 \approx 66.7\%$. That is about **6.7 points**, or about **11.1%**. The debt itself did not change.
>
> **(c)** $0.25 \div (1 - 0.25) \approx$ **33.3%**, which is $8{,}000 \div 24{,}000$.

### Novel Transfer Challenge

> [!question] The boat tour pitch  
> A boat tour operator asks you to put in money as a part-owner: "Cash is up 50% and we carried more passengers. We are thriving."
>
> **On 31 December, Year 1:** cash 40,000, boat 100,000, loan 50,000, no advance payments.
>
> **Year 2 cash tally:**
>
| Line | Amount |
| --- | --- |
| Opening cash | 40,000 |
| Received from customers | 96,000 |
| New loan | 30,000 |
| Running costs | ? |
| Loan repaid | (10,000) |
| Interest paid | (8,000) |
| Closing cash | 60,000 |
>
> **Other facts:**
>
> - Of the 96,000, 24,000 is for Year 3 trips.
> - The boat was damaged and is worth 75,000 on 31 December, Year 2.
> - Year 1 receipts were 80,000, all for Year 1 trips.
> - Passengers carried rose from 1,000 to 1,200.
> - Interest was not listed as owed beforehand, and there are no other unpaid amounts.
>
> Test the claim. What happened to the owner's share, and what would you ask before investing?

> [!check]- Answer & Why  
> **1. Fill the blank.**  
> $40{,}000 + 96{,}000 + 30{,}000 - \text{costs} - 10{,}000 - 8{,}000 = 60{,}000$, so running costs are **88,000**.
>
> **2. Explain the cash.** The 50% rise is real. However, net new borrowing supplied 20,000 and advance payments supplied 24,000. Without both, and with everything else the same, cash would have closed at 16,000.
>
> **3. Compare the snapshots.**
>
| 31 December | Year 1 | Year 2 |
| --- | --- | --- |
| Assets | 140,000 | 135,000 |
| Liabilities | 50,000 | 94,000 |
| **Equity** | **90,000** | **41,000** |
>
> Equity fell 49,000, or about **54.4%**.
>
> **4. Check the bridge.** Money for Year 2 trips (72,000) − running costs (88,000) − interest (8,000) − boat damage (25,000) = **−49,000**. This matches the snapshots.
>
> **5. Look per unit.** Money for that year's trips fell from 80 to 60 per passenger, down **25%**, even though passengers rose 20%.
>
> **6. Judge the claim.** "More passengers" is true and "cash is up" is true, but "thriving" is not supported. Even before the boat damage, Year 2 trips brought in less than running costs and interest.
>
> **Questions to ask:** Why did the amount per passenger fall? When is the 70,000 loan due? What will the Year 3 trips cost to run? Is the boat damage repairable, and at what price? What share would your money buy, remembering that lenders are paid ahead of owners?
