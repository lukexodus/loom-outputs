## Triggers: Why This Run, Why Now

### Advance Organizer

**Where this fits.** In *The Bank That Bought Safe Bonds*, bonds that would repay in full still left a bank exposed. This unit asks why depositors run on one particular day, and how fast.

- **Hidden losses refresher:** a bond carried on the books at its old cost can be worth much less if sold today.
- **Fire-sale threshold refresher:** past a critical level of withdrawals, selling assets cheaply to pay depositors destroys all the bank's equity.

**The problem it solves.** Given an unfamiliar bank, you should be able to say *which announcement* could start a run, and whether anyone would have time to stop it.

> [!question] Entry Prediction  
> Harbor Bank has large bond losses, published in a footnote three months ago. Nobody reacted. Most of its deposits are uninsured money from firms that know each other.
>
> 1. Which news is most likely to start a run?
>    - A. The same footnote appears again in the annual report.
>    - B. "We sold bonds at a loss and will sell new shares to fill the gap."
>    - C. "Quarterly profit fell 5%."
> 2. If a run starts, will management have weeks, days or hours?

> [!check]- Answer & Why  
> **B, with possibly only hours to a few days.** B may reveal little new loss, but it says the bank *needs cash and capital now*. It also gives everyone the same reason to look on the same day. A repeats a known fact without any sign of urgency. C is bad news, but by itself it gives little reason to doubt that deposits will be repaid.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: Silicon Valley Bank (SVB), March 2023

Interest rates rose sharply in 2022, so SVB's long-term bonds lost market value. Its customers were mostly young technology firms and the investors who fund them (**venture capital** firms).

| When | What was true or announced |
| --- | --- |
| End of 2022 | About $15 billion of unrealized loss on held-to-maturity bonds, against about $16 billion of equity. This was already public. |
| End of 2022 | About 94% of deposits were uninsured. |
| Wed 8 March | SVB announced it had sold about $21 billion of *other* bonds at an after-tax loss of about $1.8 billion, and planned to sell about $2.25 billion of new shares. |
| Thu 9 March | About $42 billion was withdrawn, roughly a quarter of all deposits. |
| Fri 10 March | Over $100 billion more was expected to leave. Regulators closed the bank. |

The bonds sold on 8 March were already carried at market value. The announcement's force came less from a new loss than from what it **signalled**: the bank needed cash and new capital.

A **run trigger signal** is public news (or a rumor) that leads many depositors to act at about the same time. It makes them doubt the bank can repay, expect others to leave, or both.

#### Worked example: Cedar Bank ($ millions)

|  | On the books | At today's market value |
| --- | --- | --- |
| Cash | 15 | 15 |
| Bonds | 85 | 79 |
| Uninsured deposits | 60 | 60 |
| Insured deposits | 30 | 30 |
| **Equity** | **10** | **4** |

Rates rose 2 percentage points and Cedar's bonds have a modified duration of about 3.5. The price fall is therefore about $3.5 \times 2\% = 7\%$, or roughly 6.

Assume a fire-sale discount $d = 10\%$: each bond worth 1.00 today raises only 0.90 in a rushed sale.

**Step 1: How much can leave before equity is gone?** *Why: this is the line that turns a cash problem into a solvency problem.*

To raise 0.90 of cash, Cedar gives up 1.00 of bonds and loses 0.10. So each dollar raised by sales costs $d/(1-d) = 1/9$ of a dollar of equity. Cash of 15 is free to use, and equity of 4 covers $4 \times 9 = 36$ of sales proceeds.

$$
\text{critical withdrawal level} = 15 + 36 = 51
$$

**Step 2: How much money is likely to run?** *Why: a threshold only matters if enough money can reach it.* Uninsured deposits are 60, which exceeds 51.

**Step 3: What does a full run do?** *Why: to see whether fear can make itself true.* Raising $60 - 15 = 45$ loses $45/9 = 5$. Equity goes from $+4$ to $-1$.

Cedar was solvent if everyone stayed, and insolvent if the uninsured left.

**Step 4: What belief starts it?** *Why: depositors act on what they think equity is.* To survive all 60 leaving, Cedar needs equity of

$$
(60 - 15) \times \tfrac{1}{9} = 5
$$

A signal is dangerous if it makes depositors think equity **could be below 5**.

#### The second ingredient: not knowing

Depositors cannot inspect every asset. **Uncertainty about asset quality** means they see a *range* of possible values, and the bad end of that range can be enough.

Take a firm with $10,000,000 uninsured. Suppose moving it costs $500, and staying carries a 5% chance of a 20% loss.

$$
\text{expected loss from staying} = 0.05 \times 0.20 \times 10{,}000{,}000 = 100{,}000
$$

Leaving costs $500, while staying has an expected cost of $100,000. The firm does not need to believe failure is likely. It only needs to be unable to rule it out. A fully insured depositor, expecting no loss, has far less reason to move.

#### The third ingredient: speed

**Run speed** is how much money leaves per unit of time. Suppose Cedar's managers need 48 hours to find new investors, and 8 leaves every hour.

| Hour | Total withdrawn | Equity left | State |
| --- | --- | --- | --- |
| 1 | 8 | 4.00 | Paying from cash |
| 2 | 16 | 3.89 | Cash gone, sales begin |
| 4 | 32 | 2.11 | Losses mounting |
| 6 | 48 | 0.33 | Almost no equity |
| 7 | 56 | −0.56 | **Insolvent** |

The 48-hour rescue plan is 41 hours too late.

#### Representational: the loop

```mermaid
flowchart TD
    S["Trigger signal"] --> B["Depositors lower the worst value they think possible"]
    S --> O["Depositors expect others to leave"]
    H["Hidden losses and unclear asset quality"] --> B
    B --> W["Uninsured money withdraws"]
    O --> W
    N["Connected depositors and fast transfers"] -->|raise run speed| W
    W --> F["Cash runs out and assets are sold cheaply"]
    F --> E["Equity falls"]
    E -->|confirms the fear| B
```

#### Abstract: the Doubt, Exit, Crowd rule

Let $R$ be the money likely to run, $C$ cash, and $d$ the fire-sale discount. The equity needed to survive all of $R$ leaving is

$$
E_{\text{needed}} = (R - C)\times\frac{d}{1-d}
$$

To predict a trigger, ask three questions:

1. **Doubt:** could this news make depositors believe equity might be below $E_{\text{needed}}$?
2. **Exit:** is there much money that stands to lose and can leave quickly?
3. **Crowd:** will its owners hear the news together and watch one another?

Three yes answers mean high run risk. This is a screening rule, not a guarantee of what people will do.

> [!question] Faded Example: Lakeside Bank  
> Cash 20. Bonds are on the books at 100 and worth 94 today. Deposits are 110, of which 44 are uninsured and connected. $d = 20\%$.
>
> **Given:** market-value equity is $20 + 94 - 110 = 4$.
>
> **You complete:** (a) find $E_{\text{needed}}$; (b) pick the most dangerous announcement:
>
> - A. "We are renovating our branches."
> - B. "We are selling bonds to meet withdrawals and looking for new investors."
> - C. "We reduced office supply costs."

> [!check]- Answer & Why  
> (a) $(44-20)\times 0.20/0.80 = 6$. Equity of 4 is below 6, so a run by all 44 would leave Lakeside insolvent.
>
> (b) **B.** It points to the losses (Doubt), tells depositors that others are already leaving (Crowd), and reaches a bank with 44 of runnable money (Exit). A and C change no belief about repayment.

---

### First-Principles Mechanism & Misconceptions

**Why can old information start a run?** Public is not the same as noticed. And even a depositor who noticed may wait while believing that others will wait. A vivid announcement changes what each person thinks *everyone else* is now looking at. Under first-come, first-served payout, that matters because being early is valuable.

**Boundary conditions.** Under the simple assumptions used here (known $R$ and $d$):

- If equity certainly exceeds $E_{\text{needed}}$, a run by $R$ cannot by itself make the bank insolvent.
- If equity is below zero before anyone leaves, the bank is already insolvent. The run only exposes it and changes who gets paid.
- In between, beliefs can decide the outcome.

In real panics, $d$ can worsen as sales grow (price impact), and more money may run than expected. Both make the safe zone smaller.

#### Misconception: "A run builds slowly, so we can respond once it starts."

> [!question] Predict  
> A bank plans to raise new capital "if withdrawals become serious." What assumption could break this plan?

> [!check]- Answer & Why  
> It assumes the time needed to raise capital is shorter than the time the run takes to cross the threshold. Cedar needed 48 hours but crossed it in 7.

**Refute.** Washington Mutual lost about $16.7 billion over roughly 10 days in 2008. SVB lost about $42 billion in **one day** in 2023. A Federal Reserve review of SVB pointed to its concentrated, connected depositors, social media and fast banking technology.

**Repair.** Defences must exist *before* the signal: more usable cash, less flighty money, smaller exposure to losses, and capital raised before it is urgently needed. Not every outflow is this fast. Scattered, insured, inactive depositors often leave slowly, if at all.

#### Misconception: "It was only illiquid, not insolvent."

Cedar could raise enough cash to pay all 60. Doing so left it with bonds worth 29 to cover 30 of remaining deposits. The method of getting liquidity destroyed solvency. During a panic, you cannot judge one without the other.

---

### Contrasting Cases

| Case | Doubt | Exit | Crowd | Prediction |
| --- | --- | --- | --- | --- |
| **A. SVB-like:** large rate losses, sale announced | High | Mostly uninsured | Tightly connected | Fast run |
| **B. Town bank:** similar losses relative to equity, small insured savers | Losses are real | Little money at risk | Weakly connected | Run unlikely; possible slow drain |
| **C. AAA holdings:** news that the underlying loans are failing | Value hard to judge | Large uninsured firms | Same industry | Run risk high |
| **D. Rate-hedged bank:** news that its main borrowers are in trouble | Credit losses uncertain | Large uninsured firms | Connected | Run risk high despite the hedge |
| **Non-example:** profit dips at a bank whose equity far exceeds $E_{\text{needed}}$ | Low | Some | Some | Bad news, not a likely trigger |

**Why C matters:** AAA does not mean "no severe loss." A top-rated slice of a loan pool relies on assumptions about how many borrowers fail together. If a common shock breaks those assumptions, losses can pass the slice's attachment point and then rise steeply.

**Why D matters:** an interest-rate swap can offset losses from rising rates. It does not repay a failed loan. The hedge also carries its own risks, such as the other party failing or a sudden need to post cash. Hedging changes risk; it does not remove all of it.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how an announcement containing little new information can make a solvent bank insolvent. Use at least four causal links.

> [!check]- Answer & Why  
> The announcement draws attention to a loss or a need for cash. Each uninsured depositor doubts repayment and expects others to leave. Early withdrawal becomes the safer choice. Withdrawals use up cash and force cheap sales. Those sales create losses that consume equity, which confirms the fear.

> [!question] 2. Discrimination  
> Two banks announce the same loss. In each, deposits and equity are the same size. Bank P has thousands of insured households. Bank Q has 40 uninsured firms funded by the same investors. Which is more exposed to a fast run, and why is the loss size not enough to decide?

> [!check]- Answer & Why  
> **Bank Q.** It has money that stands to lose (Exit) and a small, connected group that can act together (Crowd). The loss helps create Doubt, but run risk also depends on who holds the deposits and how they learn what others are doing.

> [!question] 3. Novel transfer: Orchard Bank  
> At market value: cash 30, securities and loans 150, uninsured deposits 80 (mostly commercial property firms), insured deposits 91, equity 9. Assume $d = 10\%$. Part of the securities are AAA slices of office-building loan pools.
>
> (a) Are today's known values enough for a run by all 80 to cause insolvency?  
> (b) Name an announcement that could start a run, and justify it with numbers.

> [!check]- Answer & Why  
> (a) $E_{\text{needed}} = (80-30)\times\frac{1}{9} \approx 5.6$. Equity is 9, so **not on known values**.
>
> (b) For example: "Office buildings backing many loan pools have fallen sharply in value." Depositors only need to think an extra loss above about $9 - 5.6 = 3.4$ is possible. The AAA slices are hard to value and can suffer cliff losses. The depositors also share the property exposure, so they are likely to notice together.
>
> An announcement that clearly showed the possible loss was below 3.4 would weaken the case for running, if depositors believed it.

> [!question] 4. Spiral link  
> "SVB's bonds were safe because they would repay in full at maturity." What is right about this, what is missing, and how does the difference between sticky and flighty money settle it?

> [!check]- Answer & Why  
> It is right about **repayment value**, assuming no default. It misses **market value**, which matters if bonds must be sold or borrowed against before maturity. Sticky deposits can let a bank wait for repayment. Flighty deposits can demand cash first, turning an unrealized loss into a realized one.

---

### Retention Anchors

**Primitives**

- **Run trigger signal:** news that gets many depositors to act together.
- **Uncertainty about asset quality:** depositors cannot rule out the bad end of the value range.
- **Run speed:** money leaving per unit of time.

**Causal edges**

- Signal → doubt and expected withdrawals → uninsured money leaves.
- Withdrawals beyond cash → cheap sales → lower equity → more doubt.
- Connected depositors and fast transfers → higher run speed → less time to respond.

**The test:** Doubt, Exit, Crowd. Compare believable equity with $(R-C)\,d/(1-d)$.

**Refuted**

- "We can respond once it starts." The run may cross the threshold first.
- "Illiquid is separate from insolvent." In a panic, raising cash can destroy equity.
- "AAA means little tail risk." A top-rated slice can still suffer a cliff loss.
- "Hedged means safe." A hedge covers particular risks and can bring others.
