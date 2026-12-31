## Unaided Diagnosis: An Unseen PPP Deal

### Advance Organizer

This is Chapter 8 of 9, on **public-private partnerships (PPPs)**: long contracts in which a private company finances, builds and runs a public asset. You will take a deal you have never seen and answer three questions unaided:

1. Who bears each risk?
2. Where is the trap?
3. What can the public lose?

Three earlier ideas carry the work:

- **Debt sizing:** lenders choose the loan size and repayment schedule so that *forecast* cash covers each payment by a target margin.
- **Covenant breach:** when actual cash falls below agreed levels, payouts to owners stop, and at a lower level lenders can take control.
- **Balance-sheet optics:** leaving a deal off the government's reported books does not remove what the government has promised to pay.

In Chapter 1, a toll road came back to the public. Here you learn to spot that route in the contract before it happens. The method extends your unseen capex diagnosis: find the assumption carrying the case, move it, and see what breaks. The new step is to name who pays.

**Terms used throughout**

| Term | Plain meaning |
| --- | --- |
| Project company | A separate company that holds only this project |
| Sponsor | The owner that puts in the equity (the owners' money) |
| Non-recourse debt | Lenders can claim only the project's cash and assets, not the sponsor's |
| CFADS | Cash flow available for debt service: cash left to pay lenders this year |
| Debt service | This year's interest plus loan repayment |
| DSCR | Debt service coverage ratio: CFADS ÷ debt service |
| Lock-up level | DSCR below which owners may not take cash out |
| Default level | DSCR below which lenders may step in |

> [!question] Entry Prediction  
> A toll tunnel must pay its lenders 100 a year. The forecast leaves 160 of cash to do it. The government promises to top up toll revenue if it falls below a floor.
>
> Traffic is already 30% below forecast, and the top-up is being paid. Traffic then falls to 50% below forecast. **Who pays for that extra fall: lenders, sponsor or public?** Write down your answer and your reason.

> [!check]- Answer & Why  
> **The public pays all of the extra fall.** Once revenue is under the floor, each further unit of lost tolls is replaced by one unit of government top-up. The cash reaching the project company stops changing, so neither sponsor nor lenders feel the further decline.
>
> The comfortable-looking forecast ratio of 1.60 told you none of this. The floor clause did.

---

### Concrete-to-Abstract Model

#### The grounded case: Linden Tunnel

All cases here are invented. Figures are millions per year unless stated. To keep the arithmetic visible, ignore tax, working capital and any reserve account (a savings pot for debt payments).

| Term sheet item | Linden Tunnel |
| --- | --- |
| Funding to build 1,000 | 800 non-recourse debt, 200 sponsor equity |
| Construction | Fixed price and date; builder is the sponsor's own affiliate, earning a margin of 120; builder's liability capped at 100 |
| Operation | Operating costs of 60 forecast; actual cost is charged to the project company |
| Revenue | Tolls, forecast at 220 |
| Government floor | Tops toll revenue up to 170 for 15 years |
| Debt service | 100 a year for 15 years |
| Triggers | Lock-up 1.20, default 1.05 |
| Termination | For **any** cause, government repays all outstanding debt |

The presentation slide says: *"DSCR 1.60. Traffic risk transferred to the private sector."*

#### The picture: follow the lost cash

```mermaid
flowchart TD
    E["Pick one bad event"] --> C["Measure the lost cash"]
    C --> K{"Does a clause move the loss?"}
    K -->|"Construction or operating contract"| CT["Contractor or operator, up to its cap"]
    K -->|"Guarantee or public promise"| PU["Public, up to its promise"]
    K -->|"Charges can be raised"| US["Users"]
    K -->|"No clause"| EQ["Sponsor equity takes it first"]
    CT -->|"Loss above the cap"| EQ
    EQ -->|"Equity cash used up"| LD["Lenders"]
    LD -->|"Termination payment or rescue"| PU
```

Read the bottom arrow carefully. A loss can land on lenders and then **move again** to the public.

#### The invariant: every lost unit has an owner

$$
\text{Lost cash} = \text{contractors} + \text{sponsor} + \text{lenders} + \text{public} + \text{users}
$$

Each term is the share of the loss that party absorbs. If your shares do not add up to the lost cash, you have missed a bearer or counted one twice.

#### Three tools

| Tool | What you do | What it catches |
| --- | --- | --- |
| **Risk-bearer trace** | Follow one bad event through the clauses until every lost unit has a named payer and a limit | Headings such as "transferred" that the clauses do not support |
| **Forecast and coverage stress test** | Move the load-bearing forecast to a realistic bad value, recompute CFADS and DSCR, then solve for the value that hits each trigger | Safety that exists only in the base case |
| **Public exposure statement** | State in plain words the trigger, what the public pays, how much, for how long, and what it receives back | Promises hidden because no cash is due today |

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: Linden, step by step

**Step 1: Read the base case, but do not stop there.**

$$
\text{CFADS} = 220 - 60 = 160 \qquad \text{DSCR} = \frac{160}{100} = 1.60
$$

The sponsor receives $160 - 100 = 60$. *Why this is not enough:* the 220 is an assumption, and everything after it inherits its error. Quoting it as 220.4 would add digits, not accuracy.

**Step 2: Stress the forecast.** The case file's reference class (past similar tunnels) shows traffic often arriving 30% below forecast, sometimes 50%. *Why use it:* it is the outside view, which does not depend on the bidder's own optimism.

| Traffic | Tolls | Public top-up | CFADS | DSCR | Sponsor cash before lock-up |
| --- | --- | --- | --- | --- | --- |
| On forecast | 220 | 0 | 160 | 1.60 | 60 |
| 30% low | 154 | 16 | 110 | 1.10 | 10 |
| 50% low | 110 | 60 | 110 | 1.10 | 10 |

At 1.10 the company is below lock-up, so the remaining 10 stays trapped inside it. It is above default, so lenders cannot step in.

**Step 3: Find the break-even traffic falls.** *Why:* this shows how small a miss changes who pays.

- Lock-up starts when revenue is $60 + 1.20 \times 100 = 180$, a fall of about 18%.
- The top-up starts when revenue is 170, a fall of about 23%.
- Traffic alone can never trigger default, because the floor holds DSCR at 1.10 (provided costs stay at 60 and the government pays).

**Step 4: Trace each risk.**

| Risk | First bearer and limit | Who takes the rest |
| --- | --- | --- |
| Building overrun | Builder, up to 100 | Sponsor, then lenders |
| Low traffic | Sponsor, until revenue reaches 170 | **Public** |
| High operating cost | Sponsor, until its spare cash is gone | Lenders; the floor covers revenue, not costs |
| Termination for any cause | Sponsor loses its stake | **Public** repays the debt, so lenders are covered |

Check the 50% case: tolls lost are $220 - 110 = 110$. The sponsor loses $60 - 10 = 50$, the public pays 60, and lenders lose 0. The total is $50 + 60 + 0 = 110$. ✓

The sponsor's headline stake is also overstated as a measure of exposure. It puts in 200 but its affiliate earns 120 building the tunnel, leaving roughly 80 net at risk before any dividends.

**Step 5: State the public exposure.** Scenario weights (a judgment): on forecast 50%, 30% low 35%, 50% low 15%. Assume each path lasts all 15 years.

$$
\text{Expected top-up} = 0.35 \times 16 + 0.15 \times 60 = 14.6
$$

At the case's 6% rate, 1 a year for 15 years is worth about 9.71 today. The expected cost is therefore about **142** today, and the 50%-low path costs about **583**.

> **Public exposure statement:** If tolls fall below 170, the public pays the gap for up to 15 years: 60 a year if traffic is half the forecast, with a present value of about 583. Separately, on termination for any cause it must repay the outstanding debt (up to 800) and takes back a tunnel that may be worth less. These two routes should not simply be added, since termination would change the later top-ups.

**Verdict: revise.** Suppose the government's comparison showed the PPP 90 cheaper than public delivery, having charged the public option for traffic risk but priced this floor at zero. Adding 142 makes the PPP about **52 more expensive**. Revisions to test are a lower floor and a termination payment that leaves lenders with some loss when the operator is at fault.

#### Faded practice: Cedar Bypass

| Item | Value |
| --- | --- |
| Forecast tolls / operating cost | 300 / 90 |
| Debt service | 140 |
| Government floor | Tops revenue up to 240 for 15 years |
| Triggers | Lock-up 1.20, default 1.05 |

Step 1 is done: CFADS is 210, DSCR is 1.50 and the sponsor receives 70.

> [!question] Complete the diagnosis  
> Traffic arrives 35% low. Find (a) the top-up and stressed DSCR, (b) how the lost tolls split between public, sponsor and lenders, and (c) a one-sentence public exposure statement.

> [!check]- Answer & Why  
> **(a)** Tolls are $300 \times 0.65 = 195$, so the top-up is $240 - 195 = 45$. CFADS is $240 - 90 = 150$ and DSCR is $150 / 140 = 1.07$. That is below lock-up and just above default.
>
> **(b)** Lost tolls are 105. The public pays 45. The sponsor's spare cash falls from 70 to 10, a loss of 60. Lenders lose 0. The total is $45 + 60 + 0 = 105$. ✓
>
> **(c)** "At 35% below forecast the public pays 45 a year, for as long as the shortfall lasts within the 15-year floor, to keep the company out of default."
>
> **Why it matters:** without the floor, CFADS would be $195 - 90 = 105$ and DSCR 0.75. Lenders would be 35 short. The floor is what stands between them and that loss.

#### Misconception repair: "A strong base-case coverage ratio shows the risk allocation is sound"

Compare Linden with and without its floor:

| Version | Base DSCR | DSCR at 30% low | Who absorbs the 66 of lost tolls |
| --- | --- | --- | --- |
| With floor | 1.60 | 1.10 | Sponsor 50, public 16 |
| Without floor | 1.60 | 0.94 | Sponsor 60, lenders 6 |

The base ratios are **identical** while the bearers differ. The base case never activates the floor, so it cannot reveal what the floor does. The ratio also reflects a design choice, because lenders size debt to reach a target ratio on the forecast. An inflated forecast can therefore support more debt and still display the target.

Three related traps:

- **"The debt is cheap, so use more of it."** Debt may be cheap because the public stands behind it. The cost has moved into the government's promise.
- **"It is a PPP, so the risk is off the public books."** A promise that pays only if something happens is a **contingent liability**. Accounting may not record it as debt, but the economic exposure remains.
- **"The model is detailed, so the forecast is reliable."** Detail measures how finely you calculated, not whether traffic will arrive.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using numbers, explain why two deals with the same base-case DSCR can leave the public with very different exposure.

> [!check]- Answer & Why  
> Base-case DSCR compares forecast cash with debt service in the world where the forecast comes true. Guarantees, liability caps and termination payments mostly matter when it does not. Two deals can therefore match in the forecast and send a bad outcome to different parties. You find the difference by stressing the forecast and following the loss through the clauses.

> [!question] 2. Diagnose an unseen deal: Northgate Hospital  
> The government pays an **availability payment** (a fee for keeping the building usable, regardless of patient numbers). The proposal says: *"DSCR 1.50; all building and operating risk transferred."*
>
| Item | Term |
| --- | --- |
| Availability payment | 130 a year |
| Forecast operating cost | 40, with actual cost borne by the project company |
| Debt service / outstanding debt | 60 a year / 700 |
| Sponsor equity | 100; sponsor's affiliate built the hospital for a margin of 70 |
| Deductions for unusable space | Capped at 13 a year |
| Builder's liability for defects | Ended 2 years after opening |
| Termination for any cause | Government repays all outstanding debt |
>
> In year 4, a building defect closes wards. The full deduction applies and operating cost rises to 75. **Produce:** (a) stressed DSCR, (b) a trace that adds up, (c) the trap, (d) a public exposure statement.

> [!check]- Answer & Why  
> **(a)** Base CFADS is $130 - 40 = 90$, giving $90/60 = 1.50$. Stressed CFADS is $130 - 13 - 75 = 42$, giving $42/60 = 0.70$.
>
> **(b)** Cash available falls by $90 - 42 = 48$. The sponsor loses its 30 of spare cash and lenders are 18 short: $30 + 18 = 48$. ✓ The builder pays nothing because its liability has ended. The public's payment falls by 13, but it loses the use of the wards, which the deduction may be far too small to make up for.
>
> **(c) The trap:** demand risk really is absent, but that does not make the allocation sound. The sponsor can lose its equity (about 30 net of the building margin) and then has little reason to put in more. Lenders are protected by full repayment on termination, so they have weak reason to police the builder or operator. A hospital is an essential service, so the government cannot simply let it close.
>
> **(d) Public exposure statement:** "If the project company fails and the contract ends, the public must pay up to 700 of outstanding debt and then fix and run a defective hospital. It receives the building and stops paying the availability fee, so the net loss depends on what the building is worth and what repairs and running it cost."
>
> **Verdict: revise.** Options include longer defect liability, a termination payment that reduces what lenders recover when the private side is at fault, and stronger consequences for lost space. Each may raise the price bid, which should be weighed against the risk actually moved.

---

### Retention Anchors

**Core primitives**

- **Risk-bearer trace:** event → lost cash → clause → payer → limit → next payer.
- **Forecast and coverage stress test:** move the key forecast, recompute DSCR and solve for the trigger points.
- **Public exposure statement:** trigger, payment, size, duration and what comes back.

**Causal edges**

- Revenue floor → less cash variation for the project company → more of the downside on the public.
- Full debt repayment on termination → lenders protected → weaker reason for them to test the project.
- Losses exceed equity's capacity → lenders, unless a public clause or rescue moves the loss again.
- Forecast used to size debt → base-case ratio looks comfortable by design.

**Boundary conditions**

- A clause transfers risk only if the named party **can and will pay**. A capped, expired or insolvent contractor passes the loss on.
- Availability payments remove most demand risk from the company, not building, cost, performance or government-payment risk.
- A public promise is not automatically a bad one. It can be worth making if it is priced, affordable and better managed by the government.
- With no guarantee or termination payment, private losses can be real, though an essential service may still draw a public rescue through renegotiation.
