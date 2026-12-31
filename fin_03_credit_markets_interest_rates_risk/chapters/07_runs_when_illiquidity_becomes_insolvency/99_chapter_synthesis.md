## Chapter 7 Synthesis: Runs: When Illiquidity Becomes Insolvency

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    MT["Maturity transformation:<br/>short money, long assets"] --> EXP["Exposure to early demands"]
    FCFS["First come, first served"] --> FIRST["Reason to leave first"]
    UNC["Uncertainty about asset quality"] --> DOUBT["Shared doubt"]
    SIG["Trigger signal"] --> DOUBT
    DOUBT --> FIRST
    EXP --> OUT
    FIRST --> OUT["Exit: withdrawals, non-renewal,<br/>higher haircuts, fund redemptions"]
    SPEED["Connected holders and fast transfers"] --> OUT
    OUT --> GAP{"Demands exceed<br/>available cash?"}
    GAP -->|No| PAY["Pay from cash:<br/>equity unchanged"]
    GAP -->|Yes| SALE["Forced sale at a discount"]
    SALE --> LOSS["Fire-sale loss reduces equity"]
    LOSS --> INS{"Losses exceed<br/>equity?"}
    INS -->|Yes| BROKE["Insolvency"]
    LOSS --> DOUBT
    BROKE --> DOUBT
    OUT -->|"money fund redemptions"| SPILL["Less lending to issuers:<br/>their cash gap"]

    LEND["Emergency lending:<br/>cash plus equal debt"] -.->|"reduces forced sales"| SALE
    INSUR["Credible insurance"] -.->|"reduces the rush"| FIRST
    CAP["New equity"] -.->|"adds cash and loss buffer"| LOSS
    GATE["Gate: delays exits"] -.->|"if expected, speeds the rush"| FIRST
```

Read the chart as a **loop**. A run can start with doubt, raise cash through sales, destroy equity, and so justify more doubt.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A: Illiquidity / B: Insolvency** | Cash cannot arrive in time without giving up much value | Assets, at the prices you must actually accept, do not cover debts | You treat a cash shortage as harmless, or try to fill a capital hole with a loan |
| **A: Loss already in market price / B: Extra fire-sale discount** | Rates or credit news have already lowered the asset's value | Selling fast or in size lowers the price further | You count one loss twice or miss the second |
| **A: Cash needed, $W-C$ / B: Assets to sell, $(W-C)/(1-d)$** | Measuring the cash gap | Measuring the value you must give up to fill it | You sell too little and understate the loss |
| **A: Cash horizon / B: Solvency verdict** | Asking *when* cash is due and can arrive | Asking *what equity remains* at those sale prices | "Plenty of assets" hides a missed due date |
| **A: Deposit withdrawal / B: Haircut increase** | A lender takes money back | A lender stays but lends less against the same collateral | You miss a run because the loan was renewed |
| **A: Trigger / B: Vulnerability** | Explaining why people act *now* | Explaining why their leaving can break the firm | You blame the news and ignore the funding structure |
| **A: Emergency loan / B: New equity** | Assets would cover debts if forced sales were avoided | There is a loss that needs someone to absorb it | Early leavers are paid while the gap falls on those who stay |
| **A: Deposit insurance / B: Redemption gate** | The aim is to remove covered holders' reason to rush | The aim is to buy time by restricting exit | An expected gate can start the run sooner |

### Interleaved Practice Set

For each case, decide which tools you need before calculating. Discounts are measured from current market value.

> [!question] **Problem 1: The 10% quote**  
> A bank has cash of 10 and bonds worth 90. It owes depositors 88 and owes 4 on a hedge margin call due today. Equity is 8, with the hedge loss already recorded.
>
> The first 30 of bonds (market value) can be sold at a 10% discount. Further sales take a 25% discount. After bad news, 50 of uninsured deposits could leave today.
>
> 1. What is the largest withdrawal the bank can pay without negative equity?
> 2. What happens if 30 leaves? If all 50 leave?

> [!check]- Answer & Why  
> **Threshold.** Work through the price slices, counting all cash that goes out.
>
> - Cash plus the first sale provides $10 + 30(0.90) = 37$.
> - The first sale loses 3, leaving equity of 5.
> - Total outflows can reach $37 + 5\times\frac{0.75}{0.25} = 52$.
> - The margin call uses 4, so the withdrawal threshold is **48**.
>
> **If 30 leaves:** total outflow is 34. The bank raises 24 by selling about 26.67 of bonds, loses about 2.67 and keeps equity of about **5.33**.
>
> **If 50 leaves:** total outflow is 54. The loss is about 8.67, so equity is about **−0.67**. The bank is insolvent.
>
> **Why it matters:** applying 10% to every sale gives a threshold of 78 and wrongly says the bank survives. The margin call also takes 4 of the room for withdrawals.

> [!question] **Problem 2: Nobody withdrew**  
> A dealer borrows overnight against securities worth 200. The haircut is 2%, so it borrows 196. It also has cash of 6, separate unpledged bonds worth 50 that sell at a 10% discount, and equity of 5.
>
> The lender agrees to renew, but raises the haircut to 20%.
>
> 1. Is this a run? Does the dealer survive?
> 2. At what haircut does it break?

> [!check]- Answer & Why  
> **It is a haircut run.** Borrowing falls from 196 to 160, so the dealer must find 36 even though the lender stayed.
>
> Cash covers 6. To raise the other 30, it sells $30/0.90 = 33.33$ of unpledged bonds. It loses 3.33 and keeps equity of **1.67**, so it survives this round.
>
> **Break point.** The largest cash gap it can absorb is
>
> $$
> 6 + 5\times\frac{0.90}{0.10} = 51
> $$
>
> Set $200(h-0.02)=51$, giving $h = 27.5\%$. At that point all 50 of unpledged bonds are sold and equity is zero. A higher haircut breaks it.
>
> **Why it matters:** survival now does not mean safety. Its remaining buffer is much smaller if doubt raises the haircut again.

> [!question] **Problem 3: The calm-looking fund**  
> A money fund has 1,000 shares and assets worth 990, but redeems at 1.00 per share. All redemptions below can be paid from cash without sale losses.
>
> 1. What is each remaining share worth after 200 shares redeem, and after another 400 redeem?
> 2. Management announces that exits will be blocked if cash falls below a stated level. Does this solve the problem?
> 3. Why might a company that never invested in the fund still be hurt?

> [!check]- Answer & Why
>
> 1. After 200 redeem: $790/800 = 0.9875$. After another 400: $390/400 = 0.975$. The original shortfall of 10 is concentrated on fewer holders.
> 2. **No.** A gate changes when people can leave, not what the assets are worth. If holders expect it, they have another reason to leave before it shuts.
> 3. The company may rely on the fund to buy its short-term IOUs. If the fund keeps cash to meet redemptions and stops buying, the company faces its own funding gap.
>
> **Why it matters:** having enough cash to pay leavers does not make the payout fair to stayers.

> [!question] **Problem 4: Three offers**  
> A firm has cash of 5 and assets worth 95. It owes 30 today, 30 in 30 days and 34 much later. Equity is 6. Selling today takes a 20% discount, as does selling in 2 days. Selling in 30 days takes a 4% discount.
>
> Choose the cheapest offer that works:
>
> - **A:** Lend 25 today, repay in 30 days, fee 1.
> - **B:** Lend 25 today, repay in 2 days, fee 0.2.
> - **C:** Investors buy 5 of new equity today, at an estimated cost of 3 to current owners.
>
> Assume enough collateral for either loan.

> [!check]- Answer & Why  
> **Without help:** raising 25 today requires selling 31.25. The loss of 6.25 exceeds equity of 6.
>
| Offer | Cash today? | Later result | Verdict |
| --- | --- | --- | --- |
| A | Yes | On day 30, raises 56. Loss about 2.33 plus fee 1, equity about **2.67** | Passes |
| B | Yes | On day 2, raises 25.2 at 20% off. Loss 6.3 plus fee 0.2, equity **−0.5** | Fails |
| C | Yes | Sells 25 today and 31.25 on day 30. Equity **4.75** | Passes |
>
> **Choose A:** it costs 1, compared with 3 for C. B is cheaper but only moves the deadline to a date when prices are still bad.
>
> **Why it matters:** A works because its term lasts until assets can be sold at a smaller discount. The loan itself adds no equity.

### Novel Transfer Challenge

> [!question] **The one-dollar token**  
> An online token promises redemption for 1 dollar at any hour. There are 1,000 tokens. The issuer holds 150 of cash and 870 of government bonds at market value, for reported equity of 20. The bonds can be sold immediately at a 5% discount.
>
> News breaks that 50 of the cash is stuck at a failed bank. It is unavailable today, and eventual recovery could be anywhere from 0 to 50. Large holders own 600 tokens and can redeem within minutes.
>
> 1. Run the **Doubt, Exit, Crowd** test.
> 2. Find the run threshold if the 50 is fully recovered later, and the verdict if it is entirely lost.
> 3. Compare two remedies: a 500 loan against the bonds, or a sponsor adding 60 of new equity in cash.

> [!check]- Answer & Why  
> **1. Doubt, Exit, Crowd**
>
> - **Doubt:** believable equity ranges from −30 to 20.
> - **Exit:** tokens can be redeemed at any hour.
> - **Crowd:** 600 tokens sit with holders able to move quickly.
>
> Only 100 of cash is available. If all 600 leave, the fire-sale loss is
>
> $$
> (600-100)\times\frac{0.05}{0.95}\approx 26.32
> $$
>
> This exceeds even the best-case equity of 20.
>
> **2. Two cases**
>
> - **Full recovery:** $W^* = 100 + 20\times\frac{0.95}{0.05} = 480$. The frozen 50 counts toward equity but not toward cash today.
> - **Total loss:** equity is already $20-50=-30$. It is insolvent before anyone redeems.
>
> **3. Remedies**
>
> - **Loan:** if the 50 is recovered, a loan at a fair price can prevent the fire sale. If it is lost, early redeemers are paid in full while later holders and creditors carry the gap.
> - **New equity:** even with total loss, equity becomes $-30+60=30$ and cash becomes 160. If all 600 leave, the sale loss is about 23.16, leaving equity of about **6.84**. It passes both tests.
>
> Under the uncertainty given, **new equity is the remedy that works across the whole range**. A sponsor's promise helps only if holders believe it and the cash arrives in time.
>
> **Transfer lesson:** this has no teller or branch, and safe-looking government bonds back much of it. The same loop still applies: an on-demand claim, doubt, limited cash, discounted sales and a thin equity buffer.
