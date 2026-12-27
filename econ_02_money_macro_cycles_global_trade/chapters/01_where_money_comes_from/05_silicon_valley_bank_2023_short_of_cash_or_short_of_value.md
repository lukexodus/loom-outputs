## Silicon Valley Bank 2023: Short of Cash or Short of Value?

### Advance Organizer

You already know that a deposit is a bank's promise to pay, and that bank capital is its net worth: what it owns minus what it owes. This unit turns those ideas into a diagnosis. When a bank is in trouble, you will ask two separate questions:

1. **Cash:** Can it pay what is being demanded *right now*?
2. **Value:** Is what it owns worth more than what it owes?

The answers determine which rescue tools can work. The case is Silicon Valley Bank (SVB), a large US bank that served technology companies and failed in March 2023.

> [!question] Entry Prediction  
> SVB had put a large share of its money into bonds issued or backed by the US government and its agencies. A bond is a tradable IOU that promises set payments on set dates. Suppose those payments were certain to arrive.
>
> 1. Could SVB still lose money on these bonds?
> 2. If the Federal Reserve (the "Fed", the US central bank) had lent SVB plenty of cash, would that have repaired any loss?
>
> Write down yes or no for each, with one reason.

> [!check]- Answer & Why
>
> 1. **Yes.** A promise of future money has a *price today*. When interest rates rise, that price falls, even if every payment is still going to be made.
> 2. **No.** A loan adds cash and adds an equal debt. Net worth does not move. It can buy time, but it does not fill a hole.
>
> The rest of the unit shows both results with numbers.

### Intuition to Formalism (Concreteness Fading)

#### Three days in March

- **Wednesday 8 March:** SVB announced it had taken a $1.8 billion loss selling securities to get cash, and planned to raise new capital. ("Securities" here means bonds. "Raising capital" means selling new shares to build up net worth.) [federalreserve](https://www.federalreserve.gov/newsevents/testimony/barr20230328a.htm)
- **Thursday 9 March:** Depositors pulled $42 billion in one day. [sites.nd.edu](https://sites.nd.edu/esims/files/2026/11/slides_svb.pdf)
- **Friday 10 March:** Regulators closed the bank. It had expected more than $100 billion of further withdrawals that day. [forvis](https://www.forvis.com/getmedia/42c4931f-b9fe-435f-ad33-4b2452fa2f60/Takeaways-From-Recent-Bank-Failures.pdf)

Most of this money was not leaving as banknotes. Depositors were sending it to other banks, so SVB had to settle those payments with central-bank reserves or other cash it could get immediately.

#### Step 1: The balance sheet as reported

These are rounded figures for SVB's parent company at the end of 2022, published in late February 2023. [icaew](https://www.icaew.com/insights/viewpoints-on-the-news/2023/mar-2023/chart-of-the-week-silicon-valley-bank)

| Owns (assets) | $ billion | Owes, plus net worth | $ billion |
| --- | --- | --- | --- |
| Cash | 14 | Deposits | 173 |
| Bonds it might sell | 26 | Other borrowing and debts | 23 |
| Bonds it planned to keep to the end | 91 |  |  |
| Loans | 74 | **Net worth** | **16** |
| Other | 7 |  |  |
| **Total** | **212** | **Total** | **212** |

On paper, net worth is $212 - 173 - 23 = 16$.

The accounting rules allowed the two bond groups to be recorded differently. The "might sell" group was shown at current market price. The "keep to the end" group, called **held-to-maturity**, was shown at roughly what SVB had paid. (*Maturity* is the date of the final payment.)

#### Step 2: Worked example, why a safe bond loses value

Take a simplified bond that makes one payment after ten years.

**Buy it when the interest rate is 2%.** You pay $100, and it promises:

$$
100 \times 1.02^{10} = 121.90
$$

*Why:* $100 growing at 2\% a year for ten years reaches $121.90.

**Then the rate on new, similar bonds rises to 5%.** A buyer now asks: how much must I invest today at 5% to get $121.90 in ten years?

$$
\text{Price today} = \frac{121.90}{1.05^{10}} = 74.84
$$

*Why:* Nobody will pay $100 for your bond when about $75 buys the same future payment elsewhere.

**Result:** The promise is unchanged, but the sale price has fallen by about 25%. A bond with only one year left would be $102 / 1.05 = 97.14$, a fall of about 3%. **The longer the wait, the bigger the price drop.**

This is what happened to SVB. The Fed had raised its policy rate steeply from March 2022 to fight fast-rising prices, and SVB held many long-dated bonds.

#### Step 3: Reprice the bonds (the value test)

SVB's $91 billion of held-to-maturity bonds had a market value of only $76.2 billion. The gap of about $15 billion is a **paper loss**: a fall in market price that has not yet been turned into cash by selling. [blogs.cfainstitute.org](https://blogs.cfainstitute.org/?p=25144)

| $ billion | As reported | Bonds at market price |
| --- | --- | --- |
| Total assets | 212 | 197 |
| Minus all debts | 196 | 196 |
| **Net worth** | **16** | **about 1** |

A cushion that looked like $16 billion was about $1 billion at market prices. This was visible before the run to anyone who read the accounts closely.

#### Step 4: Count the cash (the cash test)

Demand on 9 March ($42 billion) was three times the cash SVB had reported at the end of 2022 ($14 billion). The expected demand for both days was about 85% of its deposits. [forvis](https://www.forvis.com/getmedia/42c4931f-b9fe-435f-ad33-4b2452fa2f60/Takeaways-From-Recent-Bank-Failures.pdf)

One reason the run was so large: reportedly about 87% of SVB's deposit dollars were uninsured, meaning no government promise covered them if the bank failed. [youngkim.house.gov](https://youngkim.house.gov/?p=1351)

#### The abstract rule

Two terms now have precise meanings:

- **Solvency** is the value test: assets, honestly valued, are at least as large as debts.

$$
\text{Net worth} = \text{Value of assets} - \text{Debts} \geq 0
$$

- **Liquidity** is the cash test: the bank can get enough cash, in time, to meet what is due.

$$
\text{Cash obtainable in time} \geq \text{Payments demanded}
$$

|  | **Passes value test** | **Fails value test** |
| --- | --- | --- |
| **Passes cash test** | Healthy | **Insolvent** but still paying, for now |
| **Fails cash test** | **Illiquid** only | **Both** |

SVB clearly failed the cash test. On value, it was close to zero at market prices even before forced sales and the loss of its depositors.

> [!question] Faded Example: Harbor Bank (hypothetical)  
> Harbor Bank has cash 10, bonds bought for 60 and now worth 48, and loans worth 40. It owes depositors 100. Withdrawals of 25 are demanded today. All figures are in millions.
>
> - **Given:** Reported net worth is $10 + 60 + 40 - 100 = 10$.
> - **Your step A:** Run the value test at market price.
> - **Your step B:** Run the cash test, before any borrowing or selling.
> - **Your step C:** Name the diagnosis.

> [!check]- Answer & Why
>
> - **A:** $10 + 48 + 40 - 100 = -2$. It fails: the 12 paper loss is larger than the 10 cushion.
> - **B:** Cash of 10 is less than the 25 demanded. It fails.
> - **C:** **Both.** It lacks cash and value. Fixing only the cash would still leave a hole of 2.

### First-Principles Mechanism & Misconceptions

#### Why banks are exposed to the cash problem

A bank promises that deposits can leave at once, while many of its assets pay back over years. Even a solvent bank cannot turn all of them into cash quickly at full value.

A rushed sale, often called a **fire sale**, means accepting a lower price to get cash fast. This can turn a cash problem into a value problem.

**Worked example (hypothetical, millions).** Pine Bank has cash 5, bonds worth 50, loans worth 55 and deposits of 100. Net worth is 10. Depositors demand 20, so it needs 15 more cash.

If a rushed sale fetches only 90% of market value, the bonds it must give up, $X$, satisfy:

$$
0.9X = 15 \quad\Rightarrow\quad X = 16.67
$$

It loses 1.67, and net worth falls to 8.33. With a bigger withdrawal or a deeper discount, the whole cushion could disappear. Each depositor then has a reason to leave before the others, which is the logic of a bank run.

#### Tool 1: Lender of last resort

A **lender of last resort** is an institution, usually the central bank, that lends cash to a bank when others will not. The bank pledges **collateral**: assets the lender can keep if the loan is not repaid.

Pine Bank borrows 15 from the central bank instead of selling:

| Millions | Start | After borrowing | After paying 20 |
| --- | --- | --- | --- |
| Cash | 5 | 20 | 0 |
| Bonds and loans | 105 | 105 | 105 |
| Deposits | 100 | 100 | 80 |
| Central-bank loan | 0 | 15 | 15 |
| **Net worth** | **10** | **10** | **10** |

*Why it works:* The loan supplies cash without a rushed sale, so the cushion survives.

*Why it is limited:* Every dollar lent is also a dollar owed. If net worth started at $-2$, it would stay at $-2$.

A classic guideline, associated with the nineteenth-century writer Walter Bagehot, is to lend freely to **solvent** banks, against good collateral, at a higher-than-normal interest rate. In a real panic, telling solvent from insolvent quickly can be very hard.

#### Tool 2: Deposit insurance

**Deposit insurance** is a promise, backed by a fund or government, to repay depositors up to a limit if their bank fails. The standard US limit is $250,000 per depositor, per bank, for each type of account ownership.

*Why it works:* If your money is covered, you gain little by racing to withdraw it.

*What it leaves unchanged:* The bond is still worth less. Insurance decides **who absorbs a loss**, and it can prevent a panic from adding more losses.

#### What happened that weekend

On Sunday 12 March, US authorities used an emergency legal power to protect all depositors at SVB and Signature Bank, a second bank that failed. This covered amounts above the usual limit. The banks still failed, and shareholders lost their investment. [fdic](https://www.fdic.gov/news/speeches/2023/spmar2923.html)

The FDIC, the US deposit insurer, estimated in May 2023 that SVB's failure would cost its insurance fund $16.1 billion. The cost of covering uninsured deposits was to be recovered through an extra charge on banks. [fdic](https://www.fdic.gov/news/speeches/2023/spmay1723.html)

The Fed also opened a new lending program for other banks, letting them borrow against government-backed securities at face value for up to a year. A bond bought at $100 but now priced at $85 could support a $100 loan. That was unusually generous cash support, but the money still had to be repaid. [banking.senate.gov](https://www.banking.senate.gov/download/03/27/2023/barr-testimony-3-28-23&download=1)

#### The causal chain

```mermaid
flowchart TD
    A["Fed raises interest rates"] --> B["Market price of long bonds falls"]
    B --> C["Value cushion shrinks: a solvency problem"]
    C --> D["Loss on sale and plan to raise capital announced"]
    D --> E["Uninsured depositors run"]
    E --> F["Cash demanded exceeds cash available: a liquidity problem"]
    F --> G["Rushed sales would lock in more losses"]
    G --> C
    H["Lender of last resort"] -. "supplies cash" .-> F
    I["Deposit guarantee"] -. "weakens reason to run" .-> E
```

Neither dotted arrow points to the fall in bond prices. These tools act on cash and on behaviour.

#### Misconception 1: "Safe government bonds mean a bank cannot lose money"

> [!question] Predict  
> A bank buys a government bond for $100 million. The government never misses a payment. Interest rates rise, and the bank must sell the bond next week. Can it get less than $100 million?

> [!check]- Answer & Why  
> **Yes.** **Refute:** "Safe" here means the issuer is very unlikely to default. It does not mean the price today is fixed.
>
> **Repair:** Separate two risks. *Default risk* asks whether the payments will arrive. *Interest-rate risk* asks what those future payments will sell for now. SVB's problem with these bonds was the second.

#### Misconception 2: "Emergency central-bank lending makes an insolvent bank solvent"

> [!question] Predict  
> A bank has assets worth 95 and debts of 100. The central bank lends it 30 in cash. What is its net worth now?

> [!check]- Answer & Why  
> **Still $-5$.** Assets become $95 + 30 = 125$ and debts become $100 + 30 = 130$.
>
> **Refute:** More cash is not more net worth, because the cash came with an equal debt.
>
> **Repair:** Lending fixes timing. A value hole needs a gain in asset value, new money from shareholders that need not be repaid, a transfer from someone else, or losses imposed on those the bank owes.

#### Boundaries of the rule

- **A paper loss can reverse.** If rates fall, bond prices rise. A bond paid in full also returns its promised amount at maturity. Waiting still has a cost, because the bank may have to pay more to keep depositors than the old bond earns.
- **Loan terms matter.** A loan at an unusually cheap rate gives the bank a benefit that can raise its value over time. This is a subsidy, distinct from the cash itself.
- **Valuing a live bank is harder than the table suggests.** Loyal depositors who accept low interest are valuable to a bank, though this value is largely absent from its balance sheet. It disappears if they leave. So whether SVB was insolvent *before* the run depends partly on how much you think that loyalty was worth.

### Contrasting Cases

**Northern Rock, 2007, revisited.** This British mortgage lender relied heavily on borrowing from financial firms. When that funding dried up, it could not easily roll it over (replace old borrowing with new). News that it had sought Bank of England support was followed by depositor queues. The government then guaranteed its deposits, and the bank was later taken into public ownership.

| Case | What started it | Cash test | Value test | What a tool can do |
| --- | --- | --- | --- | --- |
| Northern Rock (2007) | Funding could not be renewed | Failed | Mainly judged solvent at first; this later became much more doubtful | Loan supplies cash; guarantee calms depositors |
| SVB (2023) | Rate rises hit long bonds; uninsured depositors ran | Failed | Near zero at market prices, before further damage | Loan alone buys time but leaves the hole |
| Bank with bad loans and calm, insured depositors (hypothetical) | Borrowers default | Passes for now | Fails | Needs losses dealt with, even with no queue |
| **Non-example:** bank with a small bond paper loss, a large cushion and ample cash (hypothetical) | Rates rise | Passes | Passes | No rescue needed |

The non-example matters: **a paper loss alone is not failure**. Compare its size with net worth, then check whether the bank can be forced to get cash quickly.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain in two or three sentences how a rise in interest rates could help bring down a bank whose bonds never default.

> [!check]- Answer & Why  
> Higher rates lower today's price of the bond's fixed future payments, which shrinks net worth at market value. Depositors who worry about this withdraw. The bank may then have to sell at those lower prices, turning paper losses into realised ones while running short of cash.
>
> A complete answer links **price, net worth, withdrawals and forced sales**.

> [!question] 2. Discrimination  
> Classify each hypothetical bank. Figures are asset value, debts, available cash and cash due today.
>
| Bank | Assets | Debts | Cash | Due |
| --- | --- | --- | --- | --- |
| A | 120 | 100 | 5 | 20 |
| B | 90 | 100 | 30 | 10 |
| C | 92 | 100 | 4 | 25 |

> [!check]- Answer & Why
>
> - **A: illiquid only.** It has net worth of 20 but is 15 short of cash. Lending against good collateral suits this case.
> - **B: insolvent but currently liquid.** It can pay today, yet it is 10 short of covering all its debts.
> - **C: both.** It is 21 short of cash and has net worth of $-8$. A loan could close the cash gap but not the value gap.

> [!question] 3. Novel transfer  
> Meadow Bank (hypothetical) has cash 8, bonds with a market value of 44, loans worth 62 and deposits of 108. Of those deposits, 90 are insured and 18 are not. Uninsured depositors want 14 today.
>
> (a) Diagnose it and say which tool helps.  
> (b) Rates then jump again and the bonds fall to 36. Starting from the original balance sheet, what changes?

> [!check]- Answer & Why  
> **(a)** Net worth is $8 + 44 + 62 - 108 = 6$, so it is solvent. It is 6 short of cash. A central-bank loan of at least 6 against its bonds or loans can cover the gap without a rushed sale. Deposit insurance helps keep the 90 from running but gives no guarantee to the uninsured 18.
>
> **(b)** Net worth is $8 + 36 + 62 - 108 = -2$, so it now fails both tests. A loan can still pay the 14 but leaves the hole of 2. Someone must supply new net worth or bear the loss. Guaranteeing the uninsured deposits could stop their run, but the guarantor would be exposed to the shortfall.

> [!question] 4. Spiral link: what was in the account?  
> In the Northern Rock queues, was each person's deposit sitting in the bank as cash with their name on it? Use your answer to explain why both queues in 2007 and online transfers in 2023 could overwhelm a bank.

> [!check]- Answer & Why  
> **No.** A deposit is the bank's promise to pay. The bank holds much less immediately available cash than it has promised. Withdrawing banknotes uses its cash, and transferring to another bank requires settlement, usually in reserves.
>
> The method of leaving differs, but the problem is the same: many promises are called at once. Online transfers can make this much faster.

### Retention Anchors

**Primitives**

- **Liquidity:** enough cash, in time.
- **Solvency:** assets worth at least as much as debts.
- **Lender of last resort:** lends cash against collateral when others will not.
- **Deposit insurance:** promises repayment of covered deposits if a bank fails.

**Causal edges**

- Rates rise → prices of existing fixed-payment bonds fall → market net worth falls.
- Doubt → withdrawals → cash shortage → rushed sales → larger losses.
- Central-bank loan → more cash and equally more debt → no immediate change in net worth.
- Deposit guarantee → less reason to run → asset losses still have to be borne.

**Refuted misconceptions**

- "No default risk" does **not** mean "no risk of loss".
- "Rescued with cash" does **not** mean "made solvent".

**Diagnostic habit:** First value the assets. Then count the cash. Then ask who is able, and likely, to leave.
