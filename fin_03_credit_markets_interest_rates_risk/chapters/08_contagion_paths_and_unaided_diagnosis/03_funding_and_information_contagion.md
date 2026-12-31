## Funding and Information Contagion

> **[Inference] This label covers the whole unit.** It mixes cited history, made-up teaching numbers (marked "made up"), and explanations and ranking rules that I built as teaching models. The rules are not tested forecasting tools.

### Advance Organizer

You already have two ways for one failure to hurt another firm:

| Path | What links A to B | Question to ask |
| --- | --- | --- |
| Exposure network | A owes B money | How much does B lose if A does not pay? |
| Shared assets | Both hold the same things | Do A's forced sales cut B's asset prices? |
| **This unit** | **B looks like A** | **Will B's funders leave anyway?** |

**The problem it solves:** one institution has just failed, and you must say who is likely to lose funding next.

We need three earlier ideas first, because today's idea is built from them:

- **Triggers (ch07.it03):** a run starts when a signal makes funders expect others to leave.
- **Repo and money funds (ch07.it04):** a short-term lender can "run" by not renewing a loan, or by demanding a bigger **haircut** (the slice of the collateral's value it will not lend against).
- **Shared assets (ch08.it02):** firms with no contract can still damage each other through the prices of assets both hold.

### Entry Prediction

> [!question] Who loses funding first? (made up)  
> Bank A fails on Friday. Rising rates had cut the value of its long-term bonds. Most of its deposits were **uninsured** (above the government guarantee limit) and came from technology firms.
>
| Bank | Loss in bond value not yet booked | Uninsured share | Other facts | Lent to A? |
| --- | --- | --- | --- | --- |
| B | Large | 80% | Technology clients | No |
| C | Large | 15% | Household clients | No |
| D | Small | 75% | Same city as A | No |
| E | Small | 20% | Household clients | Yes, 1% of E's assets |
>
> Rank B, C, D and E from most to least likely to lose funding. Write down your reason before opening the answer.

> [!check]- Answer & Why  
> **B, then D, then C, then E.**
>
> - B resembles A in the loss, the funding and the clients.
> - D has little bond loss, but its depositors can leave fast and it shares visible features with A.
> - C has the loss, but most of its deposits are guaranteed, so depositors have less reason to hurry.
> - E is the only one with a direct loss from A, yet it ranks last. A 1% loan is small and its funding is steady.
>
> If you put E first, you followed the contracts. Funders also follow resemblance.

### Intuition to Formalism

#### Concrete: US regional banks, 2023

Start with a rate shock. The Federal Reserve began raising rates quickly in March 2022. Higher rates lower the market value of long-term, fixed-rate bonds and loans. [libertystreeteconomics.newyorkfed.org](https://libertystreeteconomics.newyorkfed.org/?p=28971)

- On March 8, 2023, Silicon Valley Bank (SVB) disclosed a $1.8 billion loss on securities it sold to raise cash, and a plan to raise capital. [federalreserve](https://www.federalreserve.gov/newsevents/testimony/barr20230328a.htm)
- More than $40 billion of deposits left on March 9, and authorities closed the bank on March 10. [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-key-takeaways.htm)
- Signature Bank was closed on March 12. [fdic](https://www.fdic.gov/news/speeches/2023/spmar2923.html)

Then attention turned to **First Republic**:

- Like SVB, it had many uninsured deposits and a large gap between what its loans were worth in the market and their value on the books. [ernst.senate.gov](https://www.ernst.senate.gov/download/first-republic-bank?download=1)
- Depositors withdrew more than $100 billion in the first quarter. [Al Jazeera](https://www.aljazeera.com/economy/2023/4/26/first-republic-shares-hit-record-low-after-depositors-pull-100bn)
- It was closed on May 1. The FDIC, the US deposit insurer, traced the failure to lost market and depositor confidence after SVB and Signature failed. [fdicoig](https://fdicoig.gov/news/summary-announcements/material-loss-review-first-republic-bank)[fdic](https://www.fdic.gov/news/press-releases/2023/pr23073.html)

At the end of 2022, the uninsured shares were 94% at SVB, nearly 90% at Signature and about 68% at First Republic. [banking.senate.gov](https://www.banking.senate.gov/download/podsiadly-testimony-9-10-25&download=1)

Three new names describe what happened:

| Term | Plain meaning | Everyday picture |
| --- | --- | --- |
| **Guilt by similarity** | Funders suspect a firm because it shares visible features with a failed one, before knowing whether it shares the loss | One stall causes food poisoning, and people avoid every stall selling that dish |
| **Funding freeze** | Funders stop renewing or supplying money to the suspect group, or only do so on far harsher terms | Nobody buys from those stalls today |
| **Flight to safety** | The money moves to places seen as safer | Everyone queues at a well-known chain |

The food picture breaks in one place. Avoiding a stall does not make its food worse, but withdrawing from a bank **can make the bank worse**, as the worked example shows.

#### Representational: the causal picture

```mermaid
flowchart TD
    F["Firm A fails"] --> S["Funders notice A's visible features"]
    S --> L["Guilt by similarity: who else has them?"]
    L --> Z["Funding freeze on look-alikes"]
    Z --> H["Flight to safety: money moves elsewhere"]
    Z --> C["Look-alike uses up cash"]
    C --> FS["Sells assets below book value"]
    FS --> E["Equity shrinks"]
    E -->|"suspicion now looks justified"| Z
```

#### Abstract: the three-question screen

**[Inference]** To rank firms after a failure, ask these in order:

1. **Resemblance:** how many of the failure's "headline features" (the ones people are talking about) does this firm visibly share?
2. **Runnability:** what share of its funding can leave quickly?
3. **Cover:** can its cash and easily sold assets meet what leaves, and does equity survive the sales?

Questions 1 and 2 estimate the **pressure**. Question 3 estimates **survival**. As a rough row rule:

$$
\text{look-alike pressure} = \text{shared features} \times \text{runnable share}
$$

In the entry prediction, count three features for B (loss, uninsured funding, clients), two for D (uninsured funding, city), one for C (loss) and none for E. Using the uninsured share as the runnable share gives B $= 2.40$, D $= 1.50$, C $= 0.15$ and E $= 0$. Check E's direct loan separately, as ordinary exposure.

#### Worked example: Bank B (made up)

| Assets |  | Funding |  |
| --- | --- | --- | --- |
| Cash | 10 | Insured deposits | 32 |
| Bonds (book 30, market 24) | 30 | Uninsured deposits | 60 |
| Loans | 60 | Equity | 8 |
| **Total** | **100** | **Total** | **100** |

B has lent nothing to A. Assume B uses cash first, then sells bonds at $24/30 = 0.8$ of book value, then sells loans at 0.8 of book value. Each sale turns a price gap into a booked loss.

**Step 1: check B before the panic.** Reported equity is 8. Subtracting the unbooked bond loss of 6 leaves 2. *Why:* B is solvent, but thinly so once you use market prices.

**Step 2: 20 leaves.** Cash covers 10. Raising the other 10 means selling $10/0.8 = 12.5$ of bonds, a loss of 2.5. Equity is 5.5. *Why:* the loss becomes real only for what B sells.

**Step 3: 34 leaves.** Cash gives 10 and all the bonds give 24. The loss is 6 and equity is 2.

**Step 4: find the breaking point.** Equity has 2 left. Selling loans to raise $x$ means selling $x/0.8$ of book value, so the loss is $x/0.8 - x = 0.25x$.

$$
0.25x = 2 \quad\Rightarrow\quad x = 8
$$

The **critical withdrawal level** is $10 + 24 + 8 = 42$. Beyond it, B is insolvent (liabilities exceed assets).

B lost nothing from A. Its own funders' exit turned a cash problem into a solvency problem.

#### Faded example: Bank D (made up)

> [!question] Finish the calculation  
> D has cash 25, bonds with book value 20 and market value 18, and loans 55. It has insured deposits 20, uninsured deposits 72 and equity 8. Suppose 43 leaves.
>
> 1. Cash used = ?
> 2. Book value of bonds sold = ?
> 3. Booked loss = ?
> 4. Equity left = ? Would B survive the same 43?

> [!check]- Answer & Why
>
> 1. Cash used is **25**, leaving 18 to raise.
> 2. Bonds sell at $18/20 = 0.9$, so D sells $18/0.9 =$ **20**, which is all of them.
> 3. The loss is $20 - 18 =$ **2**.
> 4. Equity is $8 - 2 =$ **6**, so D survives.
>
> B does not. Beyond cash and bonds (34), it must raise 9 from loans, losing $0.25 \times 9 = 2.25$. Equity becomes $2 - 2.25 = -0.25$.
>
> **Why:** resemblance can put both banks under attack. Cash and asset losses decide which one survives it.

### First-Principles Mechanism & Misconceptions

#### Why would a sensible funder leave a firm that may be fine?

**Funders cannot inspect every balance sheet overnight.** Visible features stand in for facts they do not have.

**Leaving is cheap and staying can be expensive (made up).** You hold an uninsured deposit of 100. If the bank fails, you lose 30. Moving costs you 0.1. With $p$ as the probability of failure, leaving is worthwhile when:

$$
p \times 30 > 0.1 \quad\Rightarrow\quad p > 0.33\%
$$

So even a small doubt can justify moving. This simple model ignores the hassle of changing payroll, loans and other services.

**Others' exits change your odds.** Once you expect others to leave, $p$ rises. First-come, first-served payout then rewards moving early. This is the self-fulfilling run you already know.

#### Where does the money go?

In 2023, one visible destination was large banks. A study by Federal Reserve-linked economists found that, in the period ending March 15, large-bank deposit growth beat regional-bank growth by a record margin. [law.nyu.edu](https://www.law.nyu.edu/sites/default/files/CDR%20deposits.pdf)

Safe assets moved too: the two-year US Treasury yield fell by more than half a percentage point in a sharp move reported on March 14. Falling yields mean rising prices. [Axios](https://www.axios.com/2023/03/14/short-term-treasury-yields-crash-after-silicon-valley-bank-failure)

**[Inference]** Do not read every such move as flight to safety. Changed expectations about Federal Reserve policy can also move Treasury yields. Some banks also said their outflows may partly reflect customers seeking higher interest rates. [NBC News](https://www.nbcnews.com/business/business-news/first-republic-banks-stock-falls-nearly-50-reporting-exodus-deposits-rcna81322)

#### When does resemblance matter less?

**[Inference]** The pressure should be weaker when:

- deposits are insured, or funding cannot be withdrawn for years;
- a large cash buffer is visible to funders;
- a credible guarantee or emergency loan against collateral is available.

In 2023, authorities guaranteed all deposits at SVB and Signature, and the Federal Reserve created an emergency lending program for banks on March 12. First Republic still failed, so these steps did not protect every look-alike. Such rescues also carry **moral hazard**: people may take less care if they expect to be saved. [banking.senate.gov](https://www.banking.senate.gov/download/03/27/2023/barr-testimony-3-28-23&download=1)[gao](https://gao.gov/products/gao-23-106736)

#### Misconception 1: "Markets only leave firms that share the failed firm's losses"

> [!question] Predict  
> B has no claim on A, and none of A's sales have moved B's asset prices. Can A's failure still sink B?

> [!check]- Answer & Why  
> **Refute:** yes. In the worked example, B fails once more than 42 leaves, with no loss from A.
>
> **Repair:** funders act on what they *fear* a firm has, based on what they can *see*. Real shared weaknesses make this worse, but proof of a shared loss is not needed to start a withdrawal.

#### Misconception 2: "Illiquidity and insolvency are separate problems"

In calm markets, you can describe them separately: not enough cash now, versus assets worth less than debts. In a panic, raising cash forces sales, sales create losses, and losses justify more withdrawals. B was solvent at 34 withdrawn and insolvent past 42.

#### Misconception 3: "AAA means low tail risk, so funding is safe"

AAA is a rating agency's opinion about credit risk. It does not promise that lenders will keep lending, and securitized AAA slices can still face **cliff losses** when many loans default together.

**Made up:** a fund holds 100 of AAA bonds using 98 of repo borrowing and 2 of its own money (a 2% haircut). A look-alike holder fails and lenders raise the haircut to 20%. The fund can now borrow only 80 against those bonds, so it must find **18 in cash**. If it has none, its 2 of own money supports only $2/0.2 = 10$ of bonds.

#### Misconception 4: "A hedged firm is safe"

Suppose an earlier rate hedge had halved B's bond loss from 6 to 3, counting the hedge gain. The bonds plus hedge now raise 27, and equity can absorb 5 of loan-sale losses. The critical level rises from 42 to $10 + 27 + 20 = 57$. That helps a lot, but B still fails if all 60 of uninsured deposits leave.

A rate hedge targets rate losses. It does not make depositors stay, and it can itself need cash for margin calls.

### Contrasting Cases

| Case | What happens | Guilt by similarity? | Why |
| --- | --- | --- | --- |
| 1. First Republic, 2023 | Funding leaves a bank with features like SVB's | **Yes** | Resemblance drew funders' attention; its own weaknesses mattered too |
| 2. Repo haircuts jump on one family of AAA bonds (made up) | Every holder must find cash | **Yes** | Suspicion attaches to the collateral's type |
| 3. A lender loses because a failed bank does not repay it | Its equity falls | **No** | This is direct exposure |
| 4. A fire sale lowers the price of bonds another firm holds | Its asset values fall | **No** | This is shared-asset contagion |
| 5. Deposits drift away because money funds pay more (made up, with no failure or doubt) | Funding slowly shrinks | **No** | This is price shopping |

**[Inference] Discrimination test:** imagine removing every contract and shared price effect between A and B. If B would *still* lose funding because of what A's failure made people suspect, similarity is at work. Real cases can involve several paths at once.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Explain in three or four sentences how a failure can sink a firm that had no loss from it.

> [!check]- Answer & Why  
> Funders see features shared with the failed firm and cannot quickly verify the difference. Leaving early is cheap compared with being trapped, so they withdraw or stop renewing. The firm uses cash, then sells assets below book value. Those losses can push it into insolvency and seem to confirm the suspicion.

> [!question] 2. Discrimination  
> After a property lender fails, which path is each of these?
>
> - (a) An insurer had lent it money.
> - (b) A second lender holds no claim and no similar traded assets, but its short-term lenders refuse to renew because it also finances offices.
> - (c) A pension fund's bonds fall in price because the failed lender dumped the same bonds.

> [!check]- Answer & Why
>
> - (a) **Direct exposure:** the loss travels through a contract.
> - (b) **Guilt by similarity**, producing a funding freeze: only resemblance links them.
> - (c) **Shared assets:** the loss travels through a price.

> [!question] 3. Novel transfer: rank and calculate (made up)  
> Lender F, which financed office buildings with 30-day borrowing, fails.
>
| Firm | Lends on | 30-day borrowing per 100 of assets |
| --- | --- | --- |
| G | Offices | 50 |
| H | Offices | 5 (the rest of its debt lasts 7 years) |
| I | Farm equipment | 50, with cash equal to 60% of it |
>
> (a) Rank the pressure. (b) G has cash 5, loans 95, 30-day debt 50, long-term debt 40 and equity 10. Its loans sell at 0.75 of book value. How much non-renewal can G survive?

> [!check]- Answer & Why  
> **(a) G, I, H.** The screen gives G $= 2 \times 0.50 = 1.0$, I $= 1 \times 0.50 = 0.5$ and H $= 1 \times 0.05 = 0.05$. I also has a large cash buffer. H could still struggle later, when its long debt needs refinancing.
>
> **(b) 35.** Cash covers 5. Raising $x$ from loans means selling $x/0.75$, a loss of $x/3$. Setting $x/3 = 10$ gives $x = 30$. The total is $5 + 30 = 35$, short of the 50 that could leave.

> [!question] 4. Novel transfer: bond portfolio (made up)  
> A portfolio is 60% Treasuries and 40% bonds of a look-alike lender. Both have modified duration 4, and the lender bonds have spread duration 4. In a flight to safety, Treasury yields fall 0.40 percentage points and the lender's **spread** (extra yield over Treasuries) widens 1.50 points. Estimate the portfolio's price change.

> [!check]- Answer & Why
>
> - Treasuries: $-4 \times (-0.40\%) = +1.6\%$.
> - Lender bonds: their yield changes by $-0.40 + 1.50 = +1.10$ points, giving $-4.4\%$.
> - Portfolio: $0.6(1.6\%) + 0.4(-4.4\%) = -0.8\%$.
>
> **Why:** falling safe yields help both holdings, but the spread loss on the suspect name more than cancels the gain. This is a first-order estimate that ignores convexity.

> [!question] 5. Spiral link: triggers and repo  
> A dealer borrows against 200 of bonds. After a similar dealer fails, the haircut rises from 3% to 15%. How much cash is needed? What is the "why now" signal?

> [!check]- Answer & Why  
> Borrowing falls from $200 \times 0.97 = 194$ to $200 \times 0.85 = 170$, so the dealer needs **24**. The signal is the look-alike's failure. No depositor queue is needed, because the lender runs by changing its terms.

**Ready to move on?** You should be able to rank unfamiliar firms, give a reason for each rank, and separate *pressure* from *survival*. If the ranking was hard, revisit the three-question screen. If the arithmetic was hard, redo Bank B from step 2.

### Retention Anchors

**Primitives**

- **Guilt by similarity:** suspicion based on visible resemblance.
- **Funding freeze:** money stops arriving or renewing for the suspect group.
- **Flight to safety:** money moves toward what seems safer.

**Causal edges**

- Failure → visible features become warning signs → look-alikes lose funding.
- Funding loss → forced sales → booked losses → weaker solvency → more funding loss.
- **[Inference]** Resemblance and runnability shape the pressure; cash and loss-absorbing equity shape survival.

**Refuted**

- "No shared loss means no danger."
- "Illiquid and insolvent stay separate in a panic."
- "AAA means safe to fund."
- "Hedged means risk-free."
