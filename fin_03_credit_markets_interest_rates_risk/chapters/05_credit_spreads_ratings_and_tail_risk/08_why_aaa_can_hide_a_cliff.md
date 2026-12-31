## Why AAA Can Hide a Cliff

### Advance Organizer

**Where you are.** A lender can pool many loans and slice the losses so that the top slice looks extremely safe. This unit asks what that safety depends on.

**Two refreshers.**

- A **rating** is a letter ranking credit risk (chance of default or expected loss, depending on the agency). It does not measure price swings or ease of selling.
- **Tranching** cuts a pool's losses into ordered slices, so a senior slice loses nothing until the slices below it are used up.

**The problem.** Two securities can carry the same letter and fail in very different ways. One loses money here and there, in good years and bad. The other loses nothing for years, then a great deal, just when banks, lenders and markets are already in trouble.

This happened at scale. The US Financial Crisis Inquiry Commission reported that 83% of the mortgage securities Moody's rated triple-A in 2006 were later downgraded. A downgrade is not the same as a cash loss, but it showed that the top letter had rested on assumptions that did not hold.

**Three words used below.**

- A **state** is a kind of year, here either *calm* or *crisis*.
- **Pool loss** is the share of all money lent that is lost.
- A **model** is the set of assumptions used to calculate the risk.

> [!question] Entry Prediction  
> A pool holds 100 loans of $1 million each. Each has a 10% chance of default in a year, and half the money is lost on each default. A senior slice loses only if the pool loses **more than 15%**, which takes more than 30 defaults.
>
> First the model assumes defaults are unrelated. Then you learn they share a common cause: a crisis in 1 year out of 20. Each loan's *average* chance of default is still 10%.
>
> Predict: (a) does the average pool loss change? (b) Does the chance that the senior slice is hit stay about the same, double, or grow far more?

> [!check]- Answer & Why  
> (a) No. It is 10% × 50% = 5% both times.
>
> (b) It grows far more: from about 6 in 1,000,000,000 to about 5 in 100, roughly 8 million times larger. The average did not move. What changed is whether bad luck arrives **one loan at a time** or **all together**.

---

### Intuition to Formalism

#### Step 1: Concrete scene

Picture the 100 loans as 100 local shops.

- **Unrelated troubles:** one owner falls ill, another has a fire. About 10 fail each year. Thirty-one failing at once would be an extraordinary run of bad luck.
- **Shared cause:** all the shops depend on one large factory. In most years slightly fewer than 10 fail. In the year the factory closes, nearly half fail.

The shops, the loans and the slicing are the same. Only the way failures travel together is different.

#### Step 2: Worked example, changing only the correlation assumption

We keep fixed the average default chance (10%), the loss per default (50%) and the slices.

**(1) Set up the two states.** Crisis years are 5% of years. Let calm-year default chance be 8% and crisis-year chance be 48%. Check the average:

$$
0.95 \times 8\% + 0.05 \times 48\% = 7.6\% + 2.4\% = 10\%
$$

*Why check?* If the average moved, we could not say that correlation caused the difference.

**(2) Find the pool loss in each state.** For hand calculation, use the average number of defaults in each state.

| State | Defaults out of 100 | Pool loss |
| --- | --- | --- |
| Unrelated model, any typical year | 10 | 5% |
| Shared-cause model, calm | 8 | 4% |
| Shared-cause model, crisis | 48 | 24% |

*Why split by state?* The shared cause moves every loan's chance at once, so each state has its own pool loss.

**(3) Run the loss down the waterfall.**

| Slice (share of pool) | Calm: 4% loss | Crisis: 24% loss |
| --- | --- | --- |
| Junior, 0–5% | 4 of 5 lost | 5 of 5 lost |
| Mezzanine (middle), 5–15% | 0 | 10 of 10 lost |
| **Senior, 15–25%** (rated AAA) | **0** | **9 of 10 lost (90%)** |
| Top, 25–100% | 0 | 0 |

*Why in this order?* Each slice takes losses only after everything beneath it is gone.

**(4) Average over the states.** The senior slice's expected loss is $0.95 \times 0 + 0.05 \times 9 = 0.45$ million on 10 million, or **4.5%** a year. Under the unrelated model it was almost zero.

**(5) Count how often it is hit.** Counting the year-to-year scatter in defaults (calculated for you):

| Model | Chance the senior slice loses anything |
| --- | --- |
| Unrelated defaults | about 0.0000006% |
| Shared cause | about 5% (nearly every crisis year) |

The rating was built on the first row. The investor lives in the second.

#### Step 3: Picture the cliff

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" role="img" aria-label="Tranche loss against pool loss: a thin senior slice rises steeply after 15 percent, a wide one rises gently">  
<title>Cliff loss: same starting point, different thickness (svg_diagram)</title>  
<rect width="640" height="380" fill="`#ffffff`" />  
<text x="320" y="20" text-anchor="middle" font-size="14" font-weight="bold" fill="`#111111`">Cliff loss: same starting point, different thickness (svg_diagram)</text>  
<line x1="70" y1="320" x2="600" y2="320" stroke="`#333333`" stroke-width="1.5" />  
<line x1="70" y1="320" x2="70" y2="40" stroke="`#333333`" stroke-width="1.5" />  
<line x1="140.7" y1="320" x2="140.7" y2="40" stroke="`#2a7f62`" stroke-dasharray="4 4" />  
<line x1="335" y1="320" x2="335" y2="40" stroke="`#777777`" stroke-dasharray="4 4" />  
<line x1="494" y1="320" x2="494" y2="40" stroke="`#b33a3a`" stroke-dasharray="4 4" />  
<polyline points="70,320 335,320 511.7,40 600,40" fill="none" stroke="`#b33a3a`" stroke-width="3" />  
<polyline points="70,320 335,320 600,270.6" fill="none" stroke="`#1f5fa8`" stroke-width="3" />  
<circle cx="494" cy="68" r="5" fill="`#b33a3a`" />  
<circle cx="494" cy="290.4" r="5" fill="`#1f5fa8`" />  
<text x="145" y="55" font-size="12" fill="`#2a7f62`">calm: 4%</text>  
<text x="330" y="55" font-size="12" text-anchor="end" fill="`#555555`">losses start: 15%</text>  
<text x="488" y="72" font-size="12" text-anchor="end" fill="`#b33a3a`">thin slice 15–25%: 90% lost</text>  
<text x="488" y="280" font-size="12" text-anchor="end" fill="`#1f5fa8`">wide slice 15–100%: 11% lost</text>  
<text x="499" y="313" font-size="12" fill="`#b33a3a`">crisis: 24%</text>  
<text x="70" y="338" font-size="12" text-anchor="middle" fill="`#111111`">0</text>  
<text x="335" y="338" font-size="12" text-anchor="middle" fill="`#111111`">15</text>  
<text x="600" y="338" font-size="12" text-anchor="middle" fill="`#111111`">30</text>  
<text x="335" y="362" font-size="13" text-anchor="middle" fill="`#111111`">Pool loss (%)</text>  
<text x="62" y="324" font-size="12" text-anchor="end" fill="`#111111`">0</text>  
<text x="62" y="184" font-size="12" text-anchor="end" fill="`#111111`">50</text>  
<text x="62" y="44" font-size="12" text-anchor="end" fill="`#111111`">100</text>  
<text x="20" y="180" font-size="13" text-anchor="middle" transform="rotate(-90 20 180)" fill="`#111111`">Share of slice lost (%)</text>  
</svg>

The flat line is why the slice looks safe. The steep line is why it is not.

#### Step 4: The abstract rule

Let $L$ be the pool loss, $A$ the **attachment point** (where the slice starts losing) and $D$ the **detachment point** (where it is used up). The share of the slice lost is

$$
\frac{L - A}{D - A}
$$

read as 0 if the result is below 0, and as 1 if it is above 1.

Three named ideas follow.

- **Cliff loss:** a slice loses nothing up to $A$, then loses very quickly. In a slice 10 points thick, each extra 1 point of pool loss destroys 10% of the slice.
- **Correlation-assumption risk:** the danger that you have assumed the wrong degree of "failing together". Each loan's default chance can be right while the slice's risk is badly wrong.
- **Crisis-state loss concentration:** how much of a security's expected loss falls in crisis years. For our senior slice it is **100%**.

#### Faded example: your turn

> [!question] Complete the missing steps  
> Same pool and slices. Now a crisis occurs in **10%** of years, and the calm default chance is **6%**. The average stays 10%.
>
> 1. Solve for the crisis default chance $k$: $0.90 \times 6\% + 0.10 \times k = 10\%$
> 2. Find the pool loss in each state.
> 3. Find the share of the 15–25% slice lost in each state.
> 4. Find its expected loss.

> [!check]- Answer & Why
>
> 1. $5.4\% + 0.10k = 10\%$, so $k = 46\%$. Fewer failures in calm years must be balanced by more in crisis years.
> 2. Calm: $6\% \times 50\% = 3\%$. Crisis: $46\% \times 50\% = 23\%$.
> 3. Calm: 0, since 3% is below 15%. Crisis: $(23-15)/10 = 80\%$.
> 4. $0.90 \times 0 + 0.10 \times 80\% = 8\%$.
>
> All of that expected loss sits in crisis years.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

1. **Unrelated failures offset each other.** Bad luck at one shop is matched by good luck at another, so the total stays near its average. A slice far above that average is rarely reached.
2. **A shared cause removes the offsetting.** Adding more loans does not help if the same factory sits behind all of them.
3. **A thin slice turns a jump in pool loss into a much bigger jump in slice loss.**
4. **The timing compounds it.** The event that breaks the slice also weakens its owners and their lenders.

```mermaid
flowchart TD
    S["Shared shock: crisis state"] --> P["Many defaults together"]
    P --> A["Pool loss passes attachment point"]
    A --> T["Senior slice loses heavily"]
    T --> E["Leveraged holder's equity shrinks"]
    S --> F["Lenders turn cautious everywhere"]
    E --> H["Higher haircuts and withdrawn funding"]
    F --> H
    H --> V["Forced sales push prices down"]
    V --> E
```

#### How much the assumption matters

Average pool loss is 5% in every row. Crisis years remain 5% of years.

| Assumed crisis default chance | Calm default chance | Crisis pool loss | Senior slice lost in a crisis |
| --- | --- | --- | --- |
| 10% (no shared cause) | 10% | 5% | 0% |
| 29% | 9% | 14.5% | 0% |
| 38.5% | 8.5% | 19.25% | 42.5% |
| 48% | 8% | 24% | 90% |

These figures use state averages. With scatter, some crisis years in the 29% row would still cross 15%.

**Boundaries.**

- If the shared shock is too mild to push losses near $A$, the senior slice stays safe.
- Stronger correlation does not hurt every slice. It moves expected loss **up** the stack: the junior slice can gain, because there are more quiet years, while the senior slice suffers.
- Two states are a teaching device. Real economies have many shades between calm and crisis.

#### Misconception 1: "AAA means low tail risk"

> [!question] Predict  
> A security is rated AAA using a careful estimate of every loan's default chance. Can you conclude that a severe loss is remote?

> [!check]- Answer & Why (Refute → Repair)  
> **No.** In the worked example, the 10% average was correct in both models, yet the chance of hitting the slice moved from nearly zero to about 5%.
>
> **Repair:** ask what the rating assumed about loans failing together, how thick the slice is, and how large a shared shock reaches $A$.

#### Misconception 2: "Illiquidity and insolvency are separate problems"

> [!question] Predict  
> A bank holds $100m of the senior slice and $4m cash. It owes $98m in overnight repo (borrowing against the slice as collateral), so equity is $6m.
>
> Bad news arrives. The slice's price falls to 96, and the haircut rises from 2% to 10%. Equity is still $2m. Is this only a cash problem?

> [!check]- Answer & Why (Refute → Repair)  
> **No.** The bank can now borrow $96 \times 0.90 = 86.4$ million, so it must repay $98 - 86.4 = 11.6$ million. It has 4, leaving it **7.6 short**.
>
> It must sell. If forced selling pushes the price to 90, assets are $90 + 4 = 94$ against debt of 98. Equity is **−$4m**: insolvent.
>
> **Repair:** fear about solvency raised the haircut, the haircut forced the sale, and the sale created the insolvency. In a panic, each feeds the other.

#### Misconception 3: "A hedge removes the risk"

> [!question] Predict  
> The same bank also holds an offsetting position, sized using the unrelated-defaults model. Is it protected?

> [!check]- Answer & Why (Refute → Repair)  
> **No.** That model says loss is nearly impossible, so it calls for almost no offset. A hedge sized from a model inherits the model's assumption. Even a larger offsetting position can demand cash through margin calls before its gains arrive.
>
> **Repair:** test the hedge in the crisis state, for both size and timing of cash.

---

### Contrasting Cases

#### Case A: same default chance, same loss, different timing

**Bond X** has a 5% yearly chance of losing 90%, unrelated to the economy. **Slice Y** loses 90% in crisis years, which are 5% of years. Count 2,000 years:

|  | Bond X | Slice Y |
| --- | --- | --- |
| Loss years in 1,900 calm years | 95 | 0 |
| Loss years in 100 crisis years | 5 | 100 |
| Total loss years | 100 | 100 |
| Expected loss | 4.5% | 4.5% |
| **Expected loss in a crisis year** | **4.5%** | **90%** |
| Share of expected loss from crisis years | 5% | 100% |

A measure built only on default chance or expected loss gives these two the same score. Their behaviour in a crisis is completely different. This refutes the idea that equally rated securities behave alike.

#### Case B: same starting point, different thickness

At a 24% pool loss, the 15–25% slice loses 90%. A 15–100% slice loses $9/85 \approx 10.6\%$. Both are hit equally often, but the damage differs greatly. The wide slice is still not harmless: 10.6% can wipe out a highly leveraged owner.

#### Non-example: a rate shock

In 2023, Silicon Valley Bank held large amounts of high-grade securities whose market values fell as interest rates rose. Uninsured depositors then ran.

|  | Correlation cliff | Rate shock on high-grade bonds |
| --- | --- | --- |
| What causes the loss | Defaults arriving together | Higher discount rates |
| Shape | Flat, then steep | Gradual, set mainly by duration |
| Do borrowers need to default? | Yes | No |
| Shared danger | Leverage or runnable funding | Leverage or runnable funding |

The bank case is **not** a cliff loss, although it also shows that high credit quality does not make a holder safe.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a pool's average loss can stay the same while its senior slice goes from nearly untouchable to badly damaged.

> [!check]- Answer & Why  
> A shared cause makes defaults cluster: fewer in calm years, many more in crisis years. The two changes balance in the average. The senior slice depends on how far losses can reach in a bad year, not on the average, so clustering carries losses past its attachment point.

> [!question] 2. Discrimination  
> Which is a correlation-driven cliff?  
> (i) A single company's AAA bond loses value after a fraud found only at that company.  
> (ii) A government bond's price falls after rates jump.  
> (iii) A top slice of a pool of property loans is untouched for years, then loses most of its value when property prices fall nationwide.

> [!check]- Answer & Why  
> **(iii).** It has all the ingredients: many loans, a shared cause, an attachment point and a steep loss beyond it. (i) is a problem specific to one borrower. (ii) is interest-rate sensitivity and needs no default.

> [!question] 3. Novel transfer  
> A pool of vehicle loans loses 60% on each default. In a crisis, 40% of loans default. An insurer holds $50m of the 18–28\% slice, rated AAA, and has $8m of equity.
>
> What happens in the crisis? Would $50m of an 18–100% slice give the same result? Name one route by which trouble could spread.

> [!check]- Answer & Why  
> Pool loss is $40\% \times 60\% = 24\%$.
>
> **Thin slice:** $(24-18)/10 = 60\%$ lost, or $30m. Equity is $8 - 30 = -22$ million, so the insurer is insolvent.
>
> **Wide slice:** $6/82 \approx 7.3\%$ lost, or about $3.7m. About $4.3m of equity remains, so it survives these losses, though much weakened.
>
> **Spread:** forced sales lower the price of similar slices, which cuts other holders' equity and raises their haircuts. Lenders to the insurer could also take losses.

> [!question] 4. Spiral link  
> Two securities have the same rating. Using *independent vs common-cause defaults* and *what ratings measure*, name what may differ and two questions you would ask.

> [!check]- Answer & Why  
> Their losses may differ in **when** they arrive and **how large** they are in a crisis. Common-cause defaults thicken the chance of extreme outcomes, and a single letter does not report which states produce the loss.
>
> Good questions: "What shared shock would cause losses?" and "How much would be lost in that state, and could the holder fund itself through it?"

**Next:** *Map the Exposure Before the Hedge* starts from the habit used here: identify what can lose money, in which state and when, before choosing anything to offset it.

---

### Retention Anchors

**Primitives**

- **Cliff loss:** nothing until the attachment point, then rapid loss.
- **Correlation-assumption risk:** right loan-level estimates, wrong view of failing together.
- **Crisis-state loss concentration:** expected loss packed into bad years.

**Causal edges**

- Shared shock → defaults cluster → pool loss passes $A$ → senior loss.
- Thinner slice → steeper cliff.
- Crisis loss + leverage + short-term funding → haircuts and forced sales → insolvency and contagion.

**Refuted**

- "AAA means low tail risk." It depends on the assumptions behind the letters.
- "Equal ratings behave alike in a crisis." Timing and severity can differ sharply.
- "Illiquidity is separate from insolvency." In a panic, each can cause the other.
- "A hedge removes the risk." It can be wrongly sized or need cash at the wrong time.
