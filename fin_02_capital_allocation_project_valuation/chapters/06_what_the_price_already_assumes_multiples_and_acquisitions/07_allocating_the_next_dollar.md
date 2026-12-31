## Allocating the Next Dollar

### Advance Organizer

You can already value a project, an acquisition and a financing choice. This unit puts them on **one yardstick** to answer a practical question: a firm has **surplus cash** (money left after its day-to-day needs are covered), so where should it go?

Three refreshers:

- **Value drivers and fade:** growth adds value only when new capital earns more than the required return, and competition tends to wear that excess away.
- **WACC (the blended required return on debt and equity):** cheap debt does not keep lowering it, because more debt raises both owners' risk and expected distress costs.
- **Acquisitions:** buyer's gain = standalone value + synergies − integration costs − price.

All companies and figures below are invented for teaching.

> [!question] Entry Prediction  
> Tala Foods has ₱600m of surplus cash and 100m shares. You estimate all its shares, cash included, are **worth** ₱5,000m, or ₱50 each. The market price is ₱75.
>
> The finance chief proposes a **share buyback**, where the company buys its own shares from whoever will sell, and those shares stop counting. His memo says: "Earnings per share rises from ₱4.00 to ₱4.15, so shareholders gain."
>
> Do the shareholders who **keep** their shares gain or lose?

> [!check]- Answer & Why  
> **They lose.** ₱600m buys 8m shares at ₱75. What remains is ₱4,400m of worth spread over 92m shares, or **₱47.83** each, down from ₱50.
>
> Earnings per share still rises. Say earnings are ₱400m, including ₱18m of after-tax interest on the cash (3%). After the buyback it is ₱382m ÷ 92m = ₱4.15. The memo measured a mechanical ratio, not value.

### Intuition to Formalism

#### Concrete: the competing uses

| Use | What the peso does | What it is worth |
| --- | --- | --- |
| **Reinvest** | Builds something inside the firm | Present value of the added cash flows |
| **Acquire** | Buys another business | Standalone value + synergies − integration costs |
| **Repay debt** | Cancels a fixed promised claim early | Payments avoided, plus or minus side effects |
| **Return: dividend** | Pays cash to every share equally | The cash itself, now in owners' hands |
| **Return: buyback** | Pays cash to owners who choose to sell | Depends on price compared with worth |

Holding the cash is the do-nothing baseline. The common yardstick is:

$$
\text{value added per peso} = \frac{\text{value received} - \text{cash paid}}{\text{cash paid}}
$$

Above zero, the use adds value for the owners who stay. At zero, it swaps a peso for a peso. Below zero, it destroys value.

#### Worked Example, Step 1: reinvest

Tala can spend ₱250m on a new production line that earns ₱45m a year after tax (18%). The return required for its risk is 12%. Assume no growth, and that this ₱45m is also the free cash flow.

**The broken model** assumes 18% lasts forever: value = 45 ÷ 0.12 = ₱375m, a gain of ₱125m.

**The repair** assumes rivals catch up after 10 years, and the line then earns just 12% (₱30m a year):

- A permanent ₱30m is worth 30 ÷ 0.12 = ₱250m.
- The extra ₱15m for 10 years is worth 15 × 5.650 = ₱85m. Here 5.650 is the sum of the ten yearly discount factors at 12%.
- Value is ₱335m, so the gain is **₱85m, or +0.34 per peso**.

Tala can also spend ₱150m on new stores earning 9%. They are worth 13.5 ÷ 0.12 = ₱112.5m, a gain of **−₱37.5m, or −0.25 per peso**.

#### Step 2: acquire

A target costs ₱390m. Its standalone value is ₱300m, synergies are worth ₱90m today, and integration costs are worth ₱30m today.

$$
300 + 90 - 30 - 390 = -30
$$

That is **−0.08 per peso**. The synergies are real, but the premium hands more than all of their net value to the seller.

#### Step 3: repay debt

Tala has a ₱200m loan at 8%, which is also today's borrowing rate. Avoiding ₱16m of interest a year, discounted at 8%, is worth 16 ÷ 0.08 = ₱200m. You pay ₱200m and receive ₱200m.

What can move this away from zero are the side effects:

- You **lose** some tax shield, the tax saved because interest is deductible.
- You **gain** from lower expected distress costs.

Tala's debt is moderate, so assume these roughly cancel: **about 0 per peso**.

Two shortcuts fail here. "Debt is cheaper than equity, so never repay" ignores that debt makes the owners' claim riskier and raises their required return. "Repaying earns only 8%, below our 12%, so it destroys value" compares a safer use with a riskier project's rate. Each use needs a rate matched to **its own** risk.

#### Step 4: return it

A **dividend** of ₱600m is ₱6 a share. A share worth ₱50 becomes ₱44 of company plus ₱6 in hand. The gain is **zero**, before personal taxes and any market reaction.

A **buyback** depends on the price paid. With worth at ₱50:

| Price paid | Shares bought | Shares left | Worth per remaining share | Gain per peso, to stayers |
| --- | --- | --- | --- | --- |
| ₱40 | 15m | 85m | 4,400 ÷ 85 = **₱51.76** | +0.25 |
| ₱50 | 12m | 88m | 4,400 ÷ 88 = **₱50.00** | 0 |
| ₱75 | 8m | 92m | 4,400 ÷ 92 = **₱47.83** | −0.33 |

#### Abstract: the invariant rules

Let $W$ be estimated worth per share and $P$ the price paid. For stayers:

$$
\text{buyback gain per peso} = \frac{W}{P} - 1
$$

**Buyback value depends on price versus worth.** The sign flips exactly at $P = W$.

**Retain only what can earn its cost.** Keep a peso only if what it buys is worth at least a peso, at the required return matched to its risk. Otherwise return it.

Warren Buffett's Berkshire Hathaway published a related check in its owners' manual: retained money should, over time, produce at least as much market value as the amount kept. He significantly revised the test after 2009, so treat market price as a noisy scorekeeper. (I checked this through a secondary source quoting the manual, not the manual itself.) [rationalwalk](https://rationalwalk.com/?p=13422)

#### Representational: the decision flow

```mermaid
flowchart TD
    S["Surplus cash"] --> D{"Is debt service in danger?"}
    D -- "Yes" --> R["Repay until safe"]
    D -- "No" --> C["Score each use: value added per peso"]
    R --> C
    C --> T{"Best remaining use above zero?"}
    T -- "Yes" --> F["Fund it, then rescore the rest"]
    F --> T
    T -- "No" --> V["Return the rest, or keep it for a named need"]
```

#### Tala's ranking

| Rank at ₱40 | Use | Per peso | Evidence that would change its place |
| --- | --- | --- | --- |
| 1 | Production line | +0.34 | Excess returns lasting 6 years or fewer would put it below the buyback |
| 2 | Buyback | +0.25 | A higher price or a lower estimate of worth |
| 3 | Repay or dividend | about 0 | Shaky operating profit would move repayment up, possibly to first |
| 4 | Acquisition | −0.08 | A price below ₱360m, or synergies worth over ₱120m |
| 5 | New stores | −0.25 | Credible proof of a return above 12% |

**Decision at ₱40:** put ₱250m into the line and ₱350m into the buyback. Worth per remaining share becomes (5,000 + 85 − 350) ÷ 91.25 = **₱51.89**.

**Decision at ₱75:** still build the line. Pay out the other ₱350m as a dividend, or repay debt if safety calls for it. The buyback drops to last.

### First-Principles Mechanism & Misconceptions

#### Why price decides a buyback

A buyback splits the owners into those who leave and those who stay. Pay more than worth, and leavers take more than their share. Pay less, and stayers collect the difference.

At ₱75, sellers receive ₱25 extra on 8m shares, which is **₱200m**. Stayers lose ₱2.17 on 92m shares, which is also **₱200m**.

So even a cheap buyback mainly **transfers** value from sellers to stayers. A good project **creates** value. Keep those apart when you report a ranking.

**Boundary conditions.** The simple rule leaves out taxes, transaction costs, price movement while buying, and what the announcement tells the market. Any of these can matter, especially when $P$ is close to $W$.

#### "Worth ₱50.00" is not a measurement

A precise DCF (discounted cash flow valuation) is not necessarily an accurate one. Suppose a reasonable swing in one input puts worth anywhere from ₱42 to ₱60:

- At ₱40, the buyback adds value across the whole range.
- At ₱75, it destroys value across the whole range.
- At ₱50, the answer depends on the input, so do not claim a confident ranking.

#### Misconception 1: buybacks always create value

- **Predict:** "Fewer shares means each one is worth more."
- **Refute:** the company also has less cash. At ₱75, the share count fell and worth per share fell too.
- **Repair:** compare price with worth, then compare the buyback with every other use. Buffett's condition for continuing owners was likewise a purchase price below intrinsic value, meaning estimated true worth. [livewiremarkets](https://livewiremarkets.com/wires/highlights-from-buffett-s-2017-letter)

#### Misconception 2: returning cash is an admission of failure

> [!question] Predict before you refute  
> Suppose Tala could put all ₱600m into stores earning 9%. Earnings would rise. Is that better than paying it out?

> [!check]- Answer & Why  
> **No.** Stores add ₱54m a year and replace ₱18m of interest, so earnings rise from ₱400m to ₱436m. Yet the stores are worth only 54 ÷ 0.12 = ₱450m. Spending ₱600m to get ₱450m destroys **₱150m**.
>
> This is the chain that grew itself poorer: visible growth, lower value. Returning cash that cannot earn its cost is good management. It admits a limit on **good opportunities**, which is not the same as a failure to run the business.

### Contrasting Cases

|  | Young water-refilling chain | Mature cement maker | Indebted shipping firm |
| --- | --- | --- | --- |
| **Facts** | New outlets earn 25% against 14% required; more sites than cash | New plants earn 10% against 12%; price ₱20, worth ₱30 | Operating profit swings; large fixed debt payments; shares look cheap |
| **First use** | Reinvest | Buyback (+0.50 per peso) | Repay debt |
| **Why** | Retention earns its cost | Expansion fails; shares are cheap | A buyback would drain the cushion against distress |
| **What flips it** | Returns on new sites fade below 14% | Price rises above ₱30 | Debt becomes safely covered |

**Non-example:** "We buy back to offset new shares issued to employees." This gives a share-count reason, not a value reason. Buffett rejected it as sufficient on its own, holding that continuing owners are harmed unless the price is below worth. [rpc.cfainstitute.org](https://rpc.cfainstitute.org/comment/reply/node/135871/field_comments)

### Faded Example

Bayani Logistics has ₱300m surplus and 50m shares. All shares are worth ₱2,000m including cash (₱40 each), and the price is ₱32.

- A warehouse costs ₱100m and is worth ₱135m, with fade already included.
- An acquisition costs ₱200m: standalone ₱150m, synergies ₱60m, integration ₱20m.
- Repaying debt is worth about zero.

**Step 1, done for you:** the warehouse adds (135 − 100) ÷ 100 = **+0.35 per peso**.

> [!question] Your turn  
> Score the acquisition and the buyback. Allocate the ₱300m. Then find the worth per remaining share.

> [!check]- Answer & Why
>
> - **Acquisition:** 150 + 60 − 20 − 200 = −₱10m, or **−0.05**. Reject it.
> - **Buyback:** 40 ÷ 32 − 1 = **+0.25**.
> - **Allocation:** ₱100m to the warehouse, then ₱200m to the buyback.
> - **Per share:** ₱200m buys 6.25m shares, leaving 43.75m. (2,000 + 35 − 200) ÷ 43.75 = **₱41.94**.
>
> The warehouse goes first because it adds more per peso. It is limited in size, so the buyback takes the rest.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why can a buyback raise earnings per share while hurting the owners who stay?

> [!check]- Answer & Why  
> Earnings per share rises when the earnings given up on the cash are small relative to the fall in share count. That test says nothing about whether each share bought was worth its price. If price exceeds worth, sellers take more than their share and stayers fund the excess.

> [!question] 2. Discrimination  
> Which creates new value, which transfers it, and which does neither?  
> (a) A ₱100m dividend  
> (b) A ₱100m buyback at a price equal to 80% of worth  
> (c) A ₱100m project worth ₱120m
>
> Ignore taxes and market signals.

> [!check]- Answer & Why
>
> - **(a) Neither:** cash moves from the company to its owners, peso for peso.
> - **(b) Transfer:** stayers gain 100 × (1 ÷ 0.8 − 1) = ₱25m, at the sellers' expense.
> - **(c) Creation:** ₱20m of value exists that did not before.

> [!question] 3. Novel transfer  
> Isla Builders has ₱800m surplus.
>
> - A toll-road concession (the right to run the road and collect tolls for a set period) needs all ₱800m. The bid team values it at ₱960m. Adjusting for how similar traffic forecasts performed gives ₱760m.
> - A ₱500m loan is under strain from swinging operating profit. Repaying it adds a net ₱30m through side effects.
> - Shares trade at 1.2 times estimated worth.
> - The bid team adds: "If traffic disappoints, the government will rescue it."
>
> Allocate the cash and state what evidence would change your answer.

> [!check]- Answer & Why  
> **Repay ₱500m and pay a ₱300m dividend.**
>
> - **Repayment:** +30 ÷ 500 = +0.06.
> - **Dividend:** 0.
> - **Concession:** (760 − 800) ÷ 800 = −0.05.
> - **Buyback:** 1 ÷ 1.2 − 1 = −0.17.
>
> **What would change it:** the concession uses all the cash, so compare total gains. It must beat repayment's ₱30m, which requires a defensible value **above ₱830m**. Better traffic evidence could do that. You would also need to recheck whether the unpaid loan stays safe.
>
> **The rescue claim** is not a contracted cash flow. Even if a rescue happens, the risk has not vanished. Some of its cost has moved to the public.

> [!question] 4. Spiral link  
> You have ₱400m and three projects that cannot be split:
>
| Project | Cost | Value added |
| --- | --- | --- |
| A | ₱300m | ₱75m |
| B | ₱200m | ₱44m |
| C | ₱200m | ₱40m |
>
> Which do you fund? Why is ranking per peso not enough?

> [!check]- Answer & Why  
> Per peso, A leads (0.25, then 0.22 and 0.20). Funding A leaves ₱100m, which fits nothing, for a total of ₱75m. **B plus C** uses all ₱400m and adds **₱84m**.
>
> When projects are indivisible, compare feasible combinations by total value added. Any leftover cash still need not be spent on a value-destroying project.

### Retention Anchors

**Primitives**

- Surplus cash has competing uses: reinvest, acquire, repay or return.
- One yardstick: value added per peso, at a rate matched to each use's risk.
- Buyback gain to stayers: $W/P - 1$.

**Causal edges**

- Return on new capital above required return → retaining can add value.
- Price above worth → buyback moves wealth from stayers to sellers.
- Fragile debt cover → repayment rises in the ranking.
- New evidence on returns, price, synergies or risk → rescore.

**Refuted**

- ✗ "Buybacks always create value." Price decides.
- ✗ "Higher earnings per share proves a gain." It can rise while worth falls.
- ✗ "Returning cash means failure." Keeping cash that cannot earn its cost is the error.
- ✗ "A precise valuation settles the ranking." Test whether the ranking survives a reasonable swing.

**Next:** you will diagnose an unseen corporate valuation unaided, finding what its price already assumes.
