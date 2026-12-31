## Wreck 2: The Good Company Bought Badly

### Advance Organizer

In Wreck 1, a model reported an answer to the cent although its inputs were guesses. Here the guesses could even be right, and the buyer can still lose money. The problem is the **price**.

This matters in any **acquisition**, which means one company buying another. The company being bought is called the **target**.

A real case shows the size of the danger. Quaker Oats bought the drinks brand Snapple in 1994 for about $1.7 billion and sold it in 1997 for about $300 million. Snapple was well known, but its sales weakened under Quaker. This case therefore mixes a high price with trouble running the business. The examples below use invented numbers so that you can isolate the effect of price.

**Refresher from "Valuing a Stream of Cash":** a present value multiplies each year's cash by that year's discount factor, $1/(1+r)^t$, and adds the results. Net present value (NPV) is value minus price.

> [!question] Entry Prediction  
> Harbor Roasters is an excellent coffee business with loyal customers and steady profits. It hands its owners $20 million of cash a year, after all costs, taxes and spending. Its exclusive licence lasts five more years, after which we assume it is worth nothing (a simplification to keep the arithmetic short). Your required return is 10%.
>
> Summit Foods offers $100 million for the whole business. Is this a good investment for Summit? Commit to yes, no, or "cannot tell", and give your reason.

> [!check]- Answer & Why  
> On these facts alone, **no**. The five payments total $100 million, but they arrive later. At a 10\% required return they are worth only about $75.8 million today. Summit would pay $100 million for something worth $75.8 million to it.
>
> The answer could change if owning Harbor lets the two companies produce extra cash together. "Harbor is excellent" does not change it, because its excellence is already what produces the $20 million.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: What is Harbor worth on its own?

**Standalone value** is what the target is worth if it carries on by itself, with no help from the buyer. **Price paid** is what the buyer actually hands over. The first is an estimate you compute. The second is a term of the deal.

| Year | Harbor's own cash ($M) | Discount factor at 10\% | Present value ($M) |
| --- | --- | --- | --- |
| 1 | 20 | 0.9091 | 18.18 |
| 2 | 20 | 0.8264 | 16.53 |
| 3 | 20 | 0.7513 | 15.03 |
| 4 | 20 | 0.6830 | 13.66 |
| 5 | 20 | 0.6209 | 12.42 |
| **Total** | 100 | **3.7908** | **75.82** |

*Why discount?* Summit could earn 10% elsewhere at similar risk, so a dollar arriving later is worth less than a dollar paid today.

#### Step 2: How much extra was paid?

The **acquisition premium** is the amount paid above standalone value:

$$
\text{Premium} = 100 - 75.82 = 24.18
$$

That is $24.18 million, or about 32% above standalone value. News reports usually measure a premium against the target's share price before the offer was announced. That market price can differ from your own estimate, so check which one is being used.

*Why separate it out?* The first $75.82 million buys cash that Harbor was going to produce anyway. The other $24.18 million needs a different source of cash to justify it.

#### Step 3: What had to come true?

**Promised synergies** are extra cash that the buyer claims the two businesses will produce together and that they would not produce apart. Examples include sharing one delivery fleet, or selling Harbor's coffee in Summit's shops. "Promised" matters: at the time of purchase, this cash does not yet exist.

To break even, the present value of the synergies must equal the premium. If the same extra amount $s$ arrives in each of years 1 to 5:

$$
s \times 3.7908 = 24.18 \quad\Rightarrow\quad s = 6.38
$$

So Summit needs **$6.38 million of extra cash every year, starting in year 1**. Harbor's own cash is $20 million, so this is like making Harbor about 32% more productive immediately.

*Why "break even"?* At this level NPV is zero. Summit gets its money back **plus** the 10% required return, and nothing beyond that.

#### Step 4: What if the synergies are late?

Combining companies takes time. Suppose the extra cash arrives only in years 3, 4 and 5. Add only those discount factors: $0.7513 + 0.6830 + 0.6209 = 2.0552$.

$$
s = \frac{24.18}{2.0552} = 11.77
$$

The requirement rises from $6.38 million to **$11.77 million a year**, about 59% of Harbor's own cash. There are fewer payments, and they arrive later.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 300" width="100%" role="img" aria-label="Three bars showing standalone value 75.8, price paid 100 split into standalone value and a 24.2 premium, and break-even value to the buyer made of standalone value plus 24.2 of synergies">  
<title>Price paid against value received (svg_diagram)</title>  
<text x="280" y="20" text-anchor="middle" font-size="14" fill="currentColor">Present values in millions (svg_diagram)</text>  
<line x1="40" y1="250" x2="520" y2="250" stroke="currentColor" />  
<line x1="40" y1="50" x2="520" y2="50" stroke="currentColor" stroke-dasharray="3 4" opacity="0.5" />  
<rect x="60" y="98.4" width="100" height="151.6" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
<rect x="230" y="98.4" width="100" height="151.6" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
<rect x="230" y="50" width="100" height="48.4" fill="currentColor" fill-opacity="0.5" stroke="currentColor" />  
<rect x="400" y="98.4" width="100" height="151.6" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
<rect x="400" y="50" width="100" height="48.4" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<text x="110" y="90" text-anchor="middle" font-size="13" fill="currentColor">75.8</text>  
<text x="280" y="42" text-anchor="middle" font-size="13" fill="currentColor">100</text>  
<text x="280" y="79" text-anchor="middle" font-size="12" fill="currentColor">premium 24.2</text>  
<text x="450" y="79" text-anchor="middle" font-size="12" fill="currentColor">synergies 24.2</text>  
<text x="110" y="270" text-anchor="middle" font-size="13" fill="currentColor">Standalone value</text>  
<text x="280" y="270" text-anchor="middle" font-size="13" fill="currentColor">Price paid</text>  
<text x="450" y="270" text-anchor="middle" font-size="13" fill="currentColor">Needed to break even</text>  
<text x="450" y="288" text-anchor="middle" font-size="12" fill="currentColor">dashed = only promised</text>  
</svg>

The solid premium block is paid today. The dashed block is what Summit hopes to receive later.

#### The abstract rule

Let $V$ be standalone value, $P$ the price, and $S$ the present value of synergies.

$$
\text{Buyer's NPV} = V + S - P = S - (P - V)
$$

**The buyer gains only if the present value of the synergies exceeds the premium.**

For a level yearly synergy:

$$
\text{Break-even yearly synergy} = \frac{\text{Premium}}{\text{sum of discount factors for the years it arrives}}
$$

#### Your turn: a faded example

> [!question] Fill in the steps  
> A target produces $30 million a year for five years. The price is $140 million and the required return is 10%, so the five discount factors again sum to 3.7908.
>
> 1. Standalone value = 30 × ____ = ____
> 2. Premium = ____ − ____ = ____
> 3. Yearly synergy needed (years 1 to 5) = ____ ÷ ____ = ____

> [!check]- Answer & Why
>
> 1. $30 \times 3.7908 = 113.72$. This is what the target's own cash is worth today.
> 2. $140 - 113.72 = 26.28$. This is the part of the price that the target's own cash does not cover.
> 3. $26.28 \div 3.7908 = 6.93$. Summit, or any buyer on these terms, needs about **$6.93 million** of extra cash a year to earn exactly 10%.

### First-Principles Mechanism & Misconceptions

#### Why buyers pay premiums

The target's owners can simply keep their company, so they usually want more than it is worth to them before they sell. Rival bidders can push the price higher still.

This creates an uneven trade. The **premium goes to the seller, today and for certain**. The **synergies go to the buyer, later and only if they happen**. If the premium equals the whole value of the synergies, the seller has captured all of the gain. The buyer then has an NPV of zero even when every promise comes true.

```mermaid
flowchart TD
    A["Forecast of target's own cash (assumption)"] --> B["Standalone value (computed)"]
    B --> C["Premium = price minus standalone value"]
    P["Price paid"] --> C
    C --> D["Yearly synergy needed to break even"]
    T["Years in which synergies arrive"] --> D
    D --> E{"Does the evidence support that much, that soon?"}
    E -->|"More than needed"| F["Buyer gains"]
    E -->|"Exactly enough"| H["Buyer earns only the required return"]
    E -->|"Less than needed"| G["Buyer has overpaid"]
```

#### The misconception

> [!question] Predict  
> A director says: "Harbor is the best business in its industry. Buying the best is always a good investment." What single change to the deal would show that this is false, while leaving Harbor just as good?

> [!check]- Answer & Why  
> **Change only the price.**
>
> **Refute:** at a price of $70 million, NPV is $75.82 - 70 = +5.82$ million. At $100 million, it is $75.82 - 100 = -24.18$ million. The customers, profits and quality are identical, yet the verdict flips.
>
> **Repair:** "good business" describes the cash it produces. "Good investment" compares the value of that cash, plus any synergies, **with what you pay**.

A follow-up defence is "Harbor is growing, so it will grow into the price." Expected growth belongs in the standalone forecast. If it is already there, counting it again to excuse the premium counts the same cash twice. If it is missing, revise the forecast openly and defend the new assumption.

#### When a promise is uncertain

Suppose Summit's team gives these scenarios for yearly synergy in years 1 to 5:

| Scenario | Weight | Yearly synergy ($M) | Buyer's NPV ($M) |
| --- | --- | --- | --- |
| Full plan works | 40% | 8 | +6.14 |
| Half works | 40% | 4 | −9.02 |
| Nothing works | 20% | 0 | −24.18 |
| **Scenario-weighted** | 100% | **4.8** | **−5.99** |

The headline plan clears the $6.38 million bar. The weighted outcome of $4.8 million does not. A deal justified only by its full plan is being judged on its most favourable case here.

#### Boundary conditions

- **A premium is not automatically a mistake.** It is justified when the present value of credible synergies exceeds it.
- **Money spent to obtain synergies counts against them.** New software or relocation costs raise the amount the synergies must deliver.
- **Risky synergies may need a higher required return than 10%.** This lowers their present value and raises the yearly amount needed. We keep one rate here for simplicity.

### Contrasting Cases

All cases use five years and a 10% required return.

| Case | Own yearly cash ($M) | Standalone value ($M) | Price ($M) | Yearly synergy ($M) | Buyer's NPV ($M) | Lesson |
| --- | --- | --- | --- | --- | --- | --- |
| A: great business, high price | 20 | 75.8 | 100 | 0 | −24.2 | Quality does not cancel overpayment |
| B: modest business, low price | 8 | 30.3 | 25 | 0 | +5.3 | A modest business can be a good purchase |
| C: premium with enough synergy | 20 | 75.8 | 100 | 8 | +6.1 | A premium can pay off if the promise comes true |
| **Non-example:** large price, no premium | 100 | 379.1 | 379.1 | 0 | 0.0 | A big price tag is not itself a premium |

A second non-example concerns synergies. A deal memo lists "the target will open its planned new shops" as a synergy. If the target would open them on its own, that cash belongs in standalone value. It cannot also pay for the premium.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain why the buyer's NPV can be written as "present value of synergies minus premium".

> [!check]- Answer & Why  
> The buyer receives standalone value plus synergies, $V + S$, and pays $P$. Rearranging $V + S - P$ gives $S - (P - V)$. The bracket is the premium.
>
> The reason is that the target's own cash covers only the part of the price up to $V$. Anything above that must be recovered from cash created by combining the firms.

> [!question] 2. Discrimination  
> Which of these are claimed synergies?
>
> - (a) The two firms will run one warehouse instead of two.
> - (b) The target's sales will keep growing at their current pace.
> - (c) The target's brand is prestigious.
> - (d) The buyer's sales team will sell the target's product to customers it cannot reach alone.

> [!check]- Answer & Why  
> **(a) and (d).** Both describe extra cash that depends on combining the firms, although both still need evidence.
>
> (b) is part of the target's own forecast. (c) is a description of quality. It names no extra cash that the combination would create.

> [!question] 3. Novel transfer  
> A hospital group offers $240 million for a clinic chain. The chain produces $50 million a year for five years. The required return is 8%. The discount factors for years 1 to 5 are 0.9259, 0.8573, 0.7938, 0.7350 and 0.6806.
>
> Management promises $12 million of extra cash a year in years 3 to 5. Find the premium, the yearly synergy needed to break even, and the NPV if the promise comes true.

> [!check]- Answer & Why
>
> - **Standalone value:** the factors sum to 3.9927, so $50 \times 3.9927 = 199.6$.
> - **Premium:** $240 - 199.6 = 40.4$.
> - **Break-even synergy:** years 3 to 5 sum to 2.2094, so $40.4 \div 2.2094 = 18.3$ a year.
> - **NPV on the promise:** $12 \times 2.2094 - 40.4 = -13.9$.
>
> All money figures are in millions of dollars. The deal destroys value for the buyer **even if management delivers exactly what it promised**. The promise is too small and too late for the premium.

> [!question] 4. Spiral link to Wreck 1  
> An analyst reports Harbor's standalone value as $75.816 million and the premium as $24.184 million. What should you challenge? Test yearly cash of $18 million and $22 million.

> [!check]- Answer & Why  
> Three decimal places show careful arithmetic, not an accurate forecast. Harbor's yearly cash is an assumption.
>
| Yearly cash ($M) | Standalone value ($M) | Premium ($M) | Yearly synergy needed, years 1 to 5 ($M) |
| --- | --- | --- | --- |
| 18 | 68.2 | 31.8 | 8.4 |
| 20 | 75.8 | 24.2 | 6.4 |
| 22 | 83.4 | 16.6 | 4.4 |
>
> A change of $2 million in one input moves the required synergy by $2 million a year. Report rounded values and show how the conclusion moves with the assumption.

### Retention Anchors

**Primitives**

- **Standalone value:** what the target is worth on its own.
- **Price paid:** what the buyer hands over.
- **Acquisition premium:** price paid minus standalone value.
- **Promised synergies:** extra cash claimed from combining the firms, not yet received.

**Causal edges**

- Higher price → larger premium → more synergy needed.
- Later synergies → lower present value → larger yearly amount needed.
- Premium equal to the present value of synergies → the seller captures the whole gain.

**Refuted misconceptions**

- "A great business is automatically a great investment." The verdict depends on the price.
- "The full plan covers the premium, so the deal is sound." Weigh the cases where the plan falls short.
- "Precise valuation figures are accurate ones." Their accuracy depends on the assumptions.

**The question to carry forward:** *How much was paid above standalone value, and how much extra cash, starting when, had to appear to justify it?*
