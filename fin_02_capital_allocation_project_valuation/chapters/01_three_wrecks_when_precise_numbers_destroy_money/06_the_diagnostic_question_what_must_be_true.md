## The Diagnostic Question: What Must Be True?

### Advance Organizer

**Where you are.** You have seen three ways that precise-looking numbers can lose money. This unit turns those lessons into a method you can use on a deal you have never seen.

**What you bring:**

- **Wreck 1:** A model can report a value to the cent while one uncertain input swings the answer widely.
- **Wreck 2:** A good company is a bad purchase if the price exceeds what it is worth to you, including any synergies (extra benefits from combining two businesses) that actually arrive.
- **Wreck 3:** A toll road run under a concession (a time-limited right to operate it and collect the money) can fail on traffic and come back to the public for rescue.
- **Rearranging:** If $P = N \times k$, then $N = P / k$.

**The problem solved.** Someone hands you a price and a thick model. Where do you look first? You start at the price and work backward to what **must be true** for that price to make sense.

All cases below are invented. To keep the arithmetic visible, each lasts only 5 years with nothing afterwards, and the cash figures are already after running costs and tax.

> [!question] Entry Prediction  
> A business is offered for **$50 million**. It produces $10 million of cash in Year 1, and your required return is 10% a year. The seller's DCF model (discounted cash flow: forecast the cash, then discount it to today) assumes cash grows 20% a year after Year 1. It reports a value of **$54,505,092**.
>
> A colleague re-adds every cell and finds no error.
>
> 1. Has the deal been checked?
> 2. What yearly growth does the $50 million price require: under 5%, 5% to 12%, or over 12%?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **No.** Re-adding shows that the output follows from the inputs. It says nothing about whether the 20% growth input is believable.
> 2. **Over 12%** (about 15.2%). The price looks like a $4.5 million bargain only because the model assumes 20\% growth. Even paying exactly $50 million needs cash to grow quickly every year.

### Concrete-to-Abstract Model

#### Concrete: start at the price

Do not ask "What is it worth?" first. Ask: **"What growth would make it worth exactly $50 million?"** At that point, net present value (value minus price) is zero.

Growth is repeated multiplication, so it sits inside powers and is awkward to isolate. Instead, use **trial values**: pick a growth rate, calculate the value, compare it with the price, and adjust.

| Growth a year | Value ($ million) | Compared with price of 50 |
| --- | --- | --- |
| 0% | 37.9 | Too low |
| 5% | 41.5 | Too low |
| 10% | 45.5 | Too low |
| 15% | 49.8 | Slightly too low |
| 16% | 50.7 | Slightly too high |
| 20% | 54.5 | Too high |

The answer is **bracketed** (trapped between two trials) by 15% and 16%, at about **15.2%**.

Now put it in plain terms. Year-5 cash must be about $17.6 million, **76\% above** Year 1. Suppose this business actually grew about 5\% a year over the past five years. At 5\%, it is worth only $41.5 million, so you would be overpaying by $8.5 million.

This is **reverse-solving for the implied assumption**: fix value equal to price, then find the input value that makes it so. "Implied" means the price requires it, whether or not anyone said it aloud.

#### Representational: the path backward

```mermaid
flowchart TD
    P["Quoted price"] --> S["Set value equal to price"]
    S --> U["Choose ONE unknown and hold the other inputs fixed"]
    U --> Q{"How does the unknown enter?"}
    Q -->|"Same multiplier every year"| F["Rearrange the formula"]
    Q -->|"Inside powers, such as growth"| T["Try values until they bracket the price"]
    F --> I["Implied assumption"]
    T --> I
    I --> W["Translate into real-world terms"]
    W --> L["Log it and compare with outside evidence"]
    L --> C["Challenge: accept, test further, renegotiate or walk away"]
```

#### Which assumptions deserve your time?

A **load-bearing assumption** is an input for which a believable alternative value would change your decision.

<!-- tapestry-visual:start id=ch01.it06.v1 -->
![Two house cutaways: removing a partition leaves the roof intact, while removing a supporting wall makes the roof sag.](Attachments/ch01_it06_v1.jpg)
*The roof is the decision; a load-bearing assumption is a support it cannot lose.*
<!-- tapestry-visual:end id=ch01.it06.v1 -->

In the picture, the roof stands for your decision and each wall for an input. The analogy breaks in one important way: a wall's role is fixed by the building, while an assumption's role depends on the price and on how far the input could believably move.

In the business case:

- Raising the required return from 10% to 11% changes the seller's value from 54.5 to 53.0. It stays above 50, so this change alone does not flip the decision.
- Lowering growth from 20% to 5% changes it from 54.5 to 41.5. The decision flips, so **growth is load-bearing**.

#### Abstract: the invariant

An **invariant** is the rule that stays the same across cases:

$$
\text{Price} = CF_1 \times DF_1 + CF_2 \times DF_2 + \dots + CF_5 \times DF_5
$$

Here $CF$ is the cash flow in a year and $DF$ is that year's discount factor. Choose one input hiding inside the cash flows (growth, or demand) and find the value that makes both sides equal.

An **assumption ledger** is a short written list of what the price requires, what the evidence says, and what you will do to challenge it.

| Assumption | Price requires | Model claims | Outside evidence | Load-bearing? | Challenge |
| --- | --- | --- | --- | --- | --- |
| Yearly cash growth | 15.2% | 20% | About 5% in the past | Yes | What specifically will triple the growth rate? |

"Outside evidence" means information that does not come from the model's own forecast.

### Worked -> Faded Practice + Misconception Repair

#### Worked example A: check one trial by hand

This is the 15% row from the table.

| Year | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Cash ($m) | 10.00 | 11.50 | 13.23 | 15.21 | 17.49 |
| Discount factor | 0.909 | 0.826 | 0.751 | 0.683 | 0.621 |
| Present value ($m) | 9.09 | 9.50 | 9.94 | 10.39 | 10.86 |

1. **Grow the cash** by multiplying by 1.15 each year, because growth compounds.
2. **Discount each year**, because later cash is worth less today.
3. **Add** the present values to get 49.78.
4. **Compare** with 50. Value is slightly low, so the required growth is slightly above 15%.

In a spreadsheet, keep growth in its own input cell so each trial changes only one thing:

```text
B1 = growth      B2 = required return      B3 = Year-1 cash
B6:F6 = years 1 to 5
B7  = B3                     C7 = B7*(1+$B$1)     copy across to F7
B8  = 1/(1+$B$2)^B6          copy across to F8
B9  = B7*B8                  copy across to F9
B10 = SUM(B9:F9)             value
```

Excel's **Goal Seek** tool can automate the trials by changing B1 until B10 equals the price.

#### Worked example B: solve for demand by formula

A road costs **$300 million** today. Each trip leaves $2.50 of cash. Traffic is assumed to be the same every year, and the required return is 10%. The promoter forecasts 40 million trips a year and reports a value of $379,078,677.

**Step 1: Add the discount factors.** Because every year has the same cash, one total does the discounting:

$$
0.909 + 0.826 + 0.751 + 0.683 + 0.621 \approx 3.791
$$

**Step 2: Set value equal to price.** Let $N$ be yearly trips, in millions.

$$
300 = N \times 2.50 \times 3.791
$$

**Step 3: Isolate the unknown.**

$$
N = \frac{300}{2.50 \times 3.791} \approx 31.7 \text{ million trips a year}
$$

**Step 4: Translate.** That is about **86,700 trips every day**. "31.7 million" is hard to judge; a daily traffic count can be compared with real roads.

**Step 5: Log and challenge.** Suppose a comparable road carries 60,000 trips a day. The price requires about 45% more than that. At 60,000 a day, this road is worth only about $208 million, which is $92 million less than it costs.

**Step 6: Log the discount rate too.** Suppose the promoter says, "Lenders charge us 6%, so discount at 6%." The required traffic falls to about 78,000 a day, without one extra car appearing. Challenge this. Debt looks cheaper because lenders hold a fixed promised claim and are paid first. Owners get what is left and absorb shortfalls first. The lenders' rate therefore does not describe the risk of the whole project, and "debt is always cheaper" leaves out what borrowing does to the owners' risk.

#### Faded practice: the acquisition

A target company is worth **$80 million** on its own. The asking price is **$104 million**. The buyer expects synergies from cross-selling (selling its own product to the target's customers). Each customer who signs up leaves $400 of extra cash a year. The target has 20,000 customers.

The buyer's model forecasts $7 million of synergies a year and shows a positive net present value of about $2.5 million.

> [!question] Complete the missing steps  
> Use a discount factor total of 3.791.
>
> 1. Amount the synergies must justify: $104 - 80 = 24$ million. *(Given.)*
> 2. Required synergy cash per year: $S = \underline{\qquad}$
> 3. Required number of customers signing up, and their share of 20,000: $\underline{\qquad}$
> 4. In the buyer's past deals, about 25% of customers signed up. What goes in the ledger, and what is your challenge?

> [!check]- Answer & Why  
> 2. $S = 24 / 3.791 \approx$ **$6.33 million a year**. Only the premium needs to be covered by synergies, because the standalone value already accounts for $80 million.  
> 3. $6{,}330{,}000 / 400 \approx$ **15,800 customers**, or about **79%**, paying from Year 1. The formula becomes testable once it is stated as customer behaviour.  
> 4. **Ledger:** price requires 79% sign-up; the model's $7 million implies 87.5\%; past evidence is 25\%. It is load-bearing. At 25\%, synergies are $2 million a year, worth about $7.6 million today. The target is then worth about $87.6 million to the buyer, so paying $104 million loses about $16.4 million. **Challenge:** show why this deal would achieve more than three times the past sign-up rate, or lower the price.

#### Misconception repair: "I re-added it, so it is checked"

| Check | Question it answers | What it can miss |
| --- | --- | --- |
| Re-add the arithmetic | Were the calculations done correctly? | A false input, used correctly |
| Reverse-solve | What must happen to justify the price? | Errors in the inputs held fixed |
| Challenge with evidence | Is that requirement believable? | Events the evidence does not reflect |

Re-adding is still worth doing, but it is only the first check. A wrong traffic forecast multiplied correctly is still wrong. Reporting it as $379,078,677 adds **precision** (more digits), not **accuracy** (closeness to what really happens).

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In three or four sentences, explain how a model with no arithmetic errors can lead a buyer to destroy money, and how starting from the price helps.

> [!check]- Answer & Why  
> A strong answer contains this chain: the calculations faithfully turn inputs into a value, so an unrealistic input produces an unrealistic value with no visible arithmetic error. A buyer who trusts it may pay more than the asset is worth. Starting from the price exposes what the input **must** be for the buyer to break even (net present value of zero). That requirement can then be compared with outside evidence.
>
> If your answer only says "the assumptions might be wrong", add **which one**, **what value the price requires**, and **what evidence tests it**.

> [!question] Transfer: a rail link under a public-private partnership  
> In a public-private partnership (PPP), a government and a private company share a project. Here, a company pays **$126 million** for a 5-year right to run an airport rail link.
>
> - Year-1 riders are forecast at 8 million, and each ride leaves $3 of cash.
> - Riders then grow at an unknown yearly rate. The required return is 10%.
> - Trial values: 0% growth gives $91.0 million, 10\% gives $109.1 million, and 20% gives $130.8 million.
> - The city guarantees the operator at least $24 million of cash a year, paying any shortfall.
> - The city announces that "all demand risk has moved to the private sector."
>
> 1. Run a trial at 18%. What growth does the price require, and what does that mean for Year-5 riders?
> 2. If riders stay at 6 million every year, what does the guarantee cost the city in today's money?
> 3. Write two ledger lines and your challenge to each.

> [!check]- Answer & Why  
> **1.** At 18%:
>
| Year | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Cash ($m) | 24.00 | 28.32 | 33.42 | 39.43 | 46.53 |
| Present value ($m) | 21.82 | 23.40 | 25.11 | 26.93 | 28.89 |
>
> The total is about $126.2 million, so the required growth is **just under 18%**. Year-5 riders must be about **15.5 million**, nearly double Year 1.
>
> **2.** Riders provide $6 \times 3 = 18$ million a year, so the city pays 6 million a year. At the same 10% rate (used here for simplicity), that is $6 \times 3.791 \approx$ **$22.7 million** today.
>
> **3.**
>
| Assumption | Price or claim requires | Challenge |
| --- | --- | --- |
| Rider growth | Just under 18% a year | What comparable rail link grew this fast? |
| City carries no demand risk | No payment when riders are few | The guarantee contradicts this. Show the city's cost under low demand. |
>
> **Why:** the operator still loses if demand is weak. With 6 million riders, the guaranteed $24 million is worth only $91.0 million against a $126 million price. The city also pays. A PPP can split a risk without transferring all of it. When reviewing one, read what the government has promised to pay, even if its balance sheet (its statement of what it owns and owes) does not make that promise obvious.

### Retention Anchors

**Core primitives**

- **Load-bearing assumption:** a believable change in it would change the decision.
- **Reverse-solving:** set value equal to price, then find the required input.
- **Assumption ledger:** requirement, claim, evidence, importance and challenge, in writing.

**Causal edges**

- Higher price → more demanding assumptions, with other inputs unchanged.
- Unrealistic input + correct arithmetic → convincing but wrong value.
- Implied number → real-world terms → something you can test.
- Government guarantee → some project risk stays with the public.

**Boundary conditions**

- Reverse-solve **one unknown at a time**. With two unknowns, many combinations can justify the same price.
- The answer is only as sound as the inputs you held fixed, so log those too.
- Use rearranging when the unknown is a common multiplier. Use trial values when it sits inside powers.
- A believable requirement does not prove a deal is good. It means this particular challenge has not defeated it.

**The habit to keep:** before asking whether the model adds up, ask **what must be true for this price to make sense**.
