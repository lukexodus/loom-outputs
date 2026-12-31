## Value for Money Versus Balance-Sheet Optics

### Advance Organizer

**Where you are:** this is Chapter 8, on where the risk in a public-private partnership really lands. A **public-private partnership (PPP)** is a long contract in which a private firm finances, builds and runs a public asset, and is paid for it over many years.

**What you bring:**

- **Pricing the public commitment:** promised payments have a present value today, and a guarantee that might be called has a scenario-weighted cost.
- **Optimism bias:** correct a project's own forecast using what happened on similar past projects (the outside view).
- **Project risk, not company risk:** the discount rate follows the risk of the cash flow, not the identity of whoever raised the money.

**The problem this solves:** a minister says, "The PPP saves money, and it stays off the government's books." You need to test the first claim and see why the second is not evidence for it.

> [!question] Entry Prediction  
> A government can get a hospital in one of two ways. It can pay for the building now and then run it, or it can sign a PPP and pay **$48m a year for 25 years**. Using an 8\% discount rate, officials report that the PPP saves $91.1m in present value.
>
> If the rate drops to 4%, will the saving grow, shrink, or reverse? Does "off the books" strengthen the case? Commit to both answers before reading on.

> [!check]- Answer & Why  
> In this case the saving **reverses**. A lower rate makes payments far in the future weigh more today, and the PPP has most of its cost in the future.
>
> "Off the books" adds **nothing**. It describes how the deal is recorded, not how much the public pays.

### Concrete-to-Abstract Model

#### The broken comparison

Here is the ministry's sheet. All amounts include expected inflation (they are **nominal**). Payments fall at the end of each of years 1 to 25, and, to keep things simple, both hospitals open at once.

| Ministry's sheet | Public delivery | PPP |
| --- | --- | --- |
| Build cost today | $300m + 30\% overrun allowance = $390m | none |
| Each year | $20m running cost | $48m payment |
| Present value at 8% | $603.5m | $512.4m |

To get a present value here, multiply the yearly amount by the **sum of the 25 yearly discount factors**: 10.67 at 8%. For the public option that is 390 + 20 × 10.67.

Three things deserve suspicion:

1. The PPP column has **no cost for risks the government keeps**, such as supervising the contract.
2. Past hospitals in this country (our assumed reference class) overran by 20%, not 30%.
3. The rate is 8%, while the government borrows at 4%.

The answer is quoted as "$91.1m", to one decimal place. That precision says nothing about accuracy.

#### Two names for the repair

The **public sector comparator** is the estimated cost of getting the *same service* through ordinary government delivery, including its risks, in present value.

**Value for money** asks which route provides the required service at the lower risk-adjusted present cost, after also weighing any real difference in quality.

$$
\text{Value-for-money gain from PPP} = PV_{\text{public comparator}} - PV_{\text{PPP, including retained costs}}
$$

A positive number favours the PPP. "Equal terms" means the same service, years, price basis (inflation in or out), discount rate and treatment of risk.

#### The structure

```mermaid
flowchart TD
    N["One service need"] --> P["Public comparator: build, run, bear risk"]
    N --> Q["PPP: payments plus costs government keeps"]
    P --> E["Equal terms: same years, rate, price basis"]
    Q --> E
    E --> V{"Which has the lower present cost?"}
    V --> F{"Can future budgets bear the payments?"}
    A["Accounting rulebook"] --> R["On or off the balance sheet"]
    R --> S["Changes what is reported, not what the contract requires"]
```

The **balance sheet** is the official list of what the government owns and owes. Notice that no arrow runs from it into the comparison.

**The invariant:** judge the cash the public pays or may have to pay, on equal terms. Where the obligation is recorded does not enter the sum.

### Worked → Faded Practice + Misconception Repair

#### Worked example: repair the sheet one step at a time

**Step 1: Count retained costs in the PPP.** Supervision and risks the government keeps are estimated at $2m a year.  
PPP = 50 × 10.67 = **$533.7m**. The gain falls from 91.1 to **69.8**.  
*Why:* leaving a cost out of one column is not risk transfer.

**Step 2: Use the evidence for the overrun.** Replace 30% with 20%.  
Public = 360 + 20 × 10.67 = **$573.5m**. The gain falls to **39.8**.  
*Why:* an inflated comparator makes almost any PPP look good.

**Step 3: Fix the rate.** The $48m is a firm government promise, much like repaying its own debt, so we use the 4% government borrowing rate. The sum of discount factors is now 15.62.

| Present cost | at 8% | at 4% |
| --- | --- | --- |
| Public comparator | $573.5m | $672.4m |
| PPP | $533.7m | $781.1m |
| **PPP gain** | **+$39.8m** | **−$108.7m** |

*Why it flips:* the public route pays much of its cost today, which no discount rate can shrink. The PPP pays later, so a higher rate shrinks more of its cost.

This is the **discount-rate tilt**: the choice of rate favours one option because the two pay at different times.

**Step 4: Reverse-solve.** The two options tie at a rate of about **6.7%**. At 4%, the PPP wins only if public delivery carries $108.7m more risk cost than assumed. That means a total overrun allowance of about **56%**, against 20% in the evidence.

**Step 5: Give balance-sheet status zero weight.** **Verdict: revise.** On these inputs the PPP does not show value for money. It would need a lower payment or evidence of benefits worth more than the gap.

#### How sure can we be about the rate?

The right rate is debated, and official methods differ. In a 2018 Australian account, one rail project used 3.09% for its public comparator and 5.7% for the private side. So show the result at several rates and state where it flips. [sydney](https://www.sydney.edu.au/business/news-and-events/news/2018/05/15/pitfalls-for-private-financing.html)

Match inflation too. In the UK, the official rate for judging these deals was 6.09%, while actual government borrowing cost about 2–2.5%. That 6.09% is a nominal rate: a 3.5% real rate combined with 2.5% inflation, since 1.035 × 1.025 ≈ 1.0609. Nominal payments need a nominal rate. Matching them is necessary, but it does not settle *which* nominal rate is right. [sydney](https://www.sydney.edu.au/business/news-and-events/news/2018/05/15/pitfalls-for-private-financing.html)

> [!question] Faded practice: your turn  
> A school can be built publicly for $200m today, with a 25\% overrun allowance from past projects, then run for $10m a year. A PPP charges $30m a year, and the government keeps $1m a year of costs. The term is 25 years.
>
> **Done for you:** public comparator at 4% = 250 + 10 × 15.62 = $406.2m.
>
> **You do:** (a) the PPP's cost at 4% and its gain; (b) both at 8% (factor 10.67); (c) a verdict if the sponsor adds, "It is also off balance sheet."

> [!check]- Answer & Why  
> (a) PPP = 31 × 15.62 = **$484.3m**. Gain = **−$78.1m**. Include the $1m the government keeps.
>
> (b) Public = **$356.7m**, PPP = **$330.9m**, gain = **+$25.8m**.
>
> (c) **Do not approve on this evidence.** The win depends on the rate, with a tie just under 6.8%, and at the borrowing rate the PPP loses. The accounting remark changes neither column.

#### Misconception repair: "Off the balance sheet means affordable and good value"

**Accounting classification** is where a rulebook records the asset and debt. **Economic exposure** is what the public actually pays, or could be forced to pay.

For our hospital, suppose the rulebook records no government debt. The government still owes $48m a year, worth about **$749.9m** today at 4%.

Risk can also come home. Suppose there is a 10% chance that the operator fails and a rescue costs $200m in year 10, on top of the costs already counted:

$$
0.10 \times \frac{200}{1.04^{10}} \approx 13.5
$$

That is about **$13.5m** of extra expected present cost. A hospital cannot simply close, so signing a PPP does not move all the risk away from the public.

Rulebooks also differ. European statistical rules focus largely on who bears risks and rewards, while the international public-sector accounting standard IPSAS 32 focuses on who controls the asset and its service. The same contract need not be treated alike under both.

Chasing the label can even cost value. A UK parliamentary committee reported that the Treasury was cutting the public share of certain contract savings from 50% to 33% to keep deals off balance sheet, and had recognised that this would hurt value for money. [publications.parliament.uk](https://publications.parliament.uk/pa/cm201719/cmselect/cmpubacc/894/89407.htm)

**Affordability is a third question.** Even a PPP that wins the comparison may carry yearly payments that future health budgets cannot bear.

**A related trap: "Private debt is cheap, so private finance is cheap."** Lenders accept a lower return than owners because owners absorb losses first. The payment has to reward both, and the private mix usually costs more than government borrowing. That extra cost is worth paying only if better delivery or real risk transfer is worth more.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain why a higher discount rate tends to flatter a PPP, and why off-balance-sheet status cannot rescue a weak comparison.

> [!check]- Answer & Why  
> A PPP usually moves payments into the future, and a higher rate shrinks distant payments more than the public route's early build cost. Balance-sheet status changes what is reported, but it lowers no payment and removes no risk by itself.

> [!question] 2. Apply it to a new deal  
> A water plant costs $400m to build publicly (already risk-adjusted) and $15m a year to run. The PPP charges $50m a year. The term is 25 years, and the government borrows at 4%.
>
> An analyst discounts the public costs at 4% and the PPP payments at 8%, "because 8% is what the private firm's money costs," and reports a PPP gain of $100.6m.
>
> Officials then propose cutting the government's share of any refinancing gain (the saving from later replacing loans with cheaper ones) from 50% to 20%, to keep the deal off balance sheet. The expected total gain is worth $40m today.
>
> Diagnose both moves and give a verdict.

> [!check]- Answer & Why  
> **Rate error:** the government's $50m promise is just as firm whatever the private firm pays for its money. At 4% on both sides:
>
> - Public: 400 + 15 × 15.62 = **$634.3m**
> - PPP: 50 × 15.62 = **$781.1m**
> - PPP gain: **−$146.8m**
>
> The reported saving came from discounting only one side at a higher rate.
>
> **Optics trade:** the government's expected share falls from $20m to $8m, so it gives up **$12m** to improve a label.
>
> **Verdict: reject in its current form.** Restore the gain share and reprice the payment, or deliver publicly. To overturn this, the sponsor would need evidence of extra risk or quality benefits larger than the gap. Affordability still needs its own check.

### Retention Anchors

**Core primitives**

- **Public sector comparator:** the same service delivered by government, risk-adjusted, in present value.
- **Value for money:** the better risk-adjusted cost and quality on equal terms.
- **Discount-rate tilt:** a rate choice that favours one option because of when it pays.
- **Classification versus exposure:** how a deal is recorded versus what the public pays or may pay.

**Causal edges**

- Higher rate → distant PPP payments shrink → PPP tends to look better.
- Inflated public risk allowance → inflated comparator → false PPP gain.
- Omitted retained costs → PPP looks cheaper than it is.
- Designing for off-balance-sheet status → contract terms may worsen.

**Boundary conditions**

- A higher rate helps the PPP when its costs fall later than the public route's. Check the timing in each deal.
- A PPP can offer value for money when its gains in risk bearing, delivery or quality outweigh its extra financing cost.
- Off-balance-sheet status is not proof of bad value either. It is simply not evidence.
- Value for money does not establish affordability.
