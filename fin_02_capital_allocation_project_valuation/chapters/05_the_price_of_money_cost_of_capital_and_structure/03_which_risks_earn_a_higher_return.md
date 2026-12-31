## Which Risks Earn a Higher Return

### Advance Organizer

You already discount cash flows at a **required return**: what investors could earn elsewhere on an investment of similar risk. You also saw that borrowing moves risk onto owners, who then require more.

That leaves a question: **similar in which risk?** A project can suffer a recession, a factory fire, a failed product or a resigning manager. This unit sorts those risks into the ones that raise the required return and the ones that don't. The next unit turns to estimating the return itself.

> [!question] Entry Prediction  
> Two projects cost the same and pay once, a year from now.
>
| Project | What decides the payoff | Good case (50%) | Bad case (50%) |
| --- | --- | --- | --- |
| A: drug trial | Whether the trial works, unrelated to the economy | $22m | $0 |
| B: steel plant | Whether the economy booms or slumps | $16m | $6m |
>
> Both average $11m. Your shareholders each own small pieces of hundreds of companies. From which project should they require the higher return? Commit to A or B, with a reason.

> [!check]- Answer & Why  
> **B**, even though A swings more widely. A shareholder with hundreds of holdings has many unrelated successes and failures that largely offset one another. B's bad year is a slump, when most of the other holdings are doing badly too, so nothing offsets it. If you chose A, you judged each project as if it were the only thing the shareholder owned.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a broken DCF

A food company can buy a new production line for $90m. It should bring in $12m a year indefinitely, so its value is the level perpetuity $12 / r$. Investors require 10% on food businesses like this one. An analyst then "adjusts for risk":

| Item in the memo | Rate |
| --- | --- |
| Starting required return | 10% |
| The chief executive might resign | +2% |
| The only packaging supplier might have a fire | +3% |
| The new flavour might flop | +3% |
| **Rate used** | **18%** |

At 10%, value is $120m and net present value is **+$30m**. At 18%, value is $66.7m and net present value is **−$23.3m**. The line is rejected.

The result is printed to one decimal place, but the 2% and 3% add-ons came from nowhere. Worse, all three worries belong to this one company. To see why that matters, watch what happens to such risks when an investor owns many businesses.

#### Representational: many wells

A **portfolio** is the collection of everything an investor owns. To **diversify** is to spread money across many different holdings.

You invest $100,000 in oil drilling. Two separate things affect the result:

- **Each well's own luck:** strike or dry, 50/50, independent of other wells.
- **The economy:** boom or slump, 50/50, the same for every well. A boom raises the oil price for all of them.

Values below are in thousands of dollars.

| What you hold | Possible values in a boom | Possible values in a slump | Expected value |
| --- | --- | --- | --- |
| One well | 180 or 80 | 140 or 40 | 110 |
| Two wells, half in each | 180, 130 or 80 | 140, 90 or 40 | 110 |
| Very many wells, a little in each | close to 130 | close to 90 | 110 |

Step by step:

1. **One well.** The four equally likely results average $(180+80+140+40)/4 = 110$.
2. **Two wells.** One well's dry hole can now be offset by the other's strike. The worst result, 40, needs a slump *and* two dry holes, so its chance falls from 25% to 12.5%.
3. **Very many wells.** About half strike, almost every time. Each well's own luck nearly cancels out.
4. **What survives.** The gap between 130 and 90 remains. Every well meets the same economy, so adding wells offsets nothing.

The same pattern, drawn as a general shape:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="15">  
<title>Portfolio risk against number of holdings (svg_diagram)</title>  
<rect x="95" y="200" width="495" height="80" fill="currentColor" fill-opacity="0.22" />  
<path d="M95,60 C125,150 190,185 300,193 C400,198 500,199 590,199 L590,200 L95,200 Z" fill="currentColor" fill-opacity="0.08" />  
<path d="M95,60 C125,150 190,185 300,193 C400,198 500,199 590,199" fill="none" stroke="currentColor" stroke-width="3" />  
<line x1="95" y1="200" x2="590" y2="200" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<line x1="80" y1="30" x2="80" y2="280" stroke="currentColor" stroke-width="1.5" />  
<line x1="80" y1="280" x2="600" y2="280" stroke="currentColor" stroke-width="1.5" />  
<text x="180" y="90" fill="currentColor">Diversifiable risk: shrinks toward zero</text>  
<line x1="175" y1="95" x2="122" y2="160" stroke="currentColor" stroke-width="1" />  
<text x="342" y="245" text-anchor="middle" fill="currentColor">Market-wide risk: stays</text>  
<text x="340" y="310" text-anchor="middle" fill="currentColor">Number of different holdings →</text>  
<text x="55" y="155" text-anchor="middle" fill="currentColor" transform="rotate(-90 55 155)">Size of value swings</text>  
</svg>

**Figure (svg_diagram):** Adding holdings removes the top layer of risk, but not the floor.

- **Diversifiable (firm-specific) risk:** surprises particular to one business, which largely offset across many holdings. Here, strike or dry.
- **Market-wide risk:** surprises that hit most businesses in the same direction. Here, boom or slump.

#### Measuring the part that stays: beta

**The market** means all shares taken together, usually tracked by a broad share index. A **return** is the gain or loss as a percentage of the money invested.

**Beta** measures how sensitive an investment's return is to the market's swings: on average, how many percentage points it moves when the market moves by one. With just two states of the economy:

$$
\beta = \frac{\text{investment's average return in boom} - \text{its average return in slump}}{\text{market's return in boom} - \text{market's return in slump}}
$$

"Average" matters: within each state, you first average away the firm's own luck.

**Worked example.** The market returns +20% in a boom and −10% in a slump, a swing of 30 points.

| Company (illustrative) | Average in boom | Average in slump | Its swing | Beta | Why |
| --- | --- | --- | --- | --- | --- |
| Grocer | +10% | −5% | 15 | $15/30 = 0.5$ | People keep buying food |
| Car maker | +35% | −25% | 60 | $60/30 = 2.0$ | Car purchases get postponed |
| Drug developer | +8% | +8% | 0 | $0/30 = 0$ | The trial ignores the economy |

The drug developer might gain 60% or lose 44% on its trial result. Its **total** risk is large, yet its beta here is zero, because the average of those results is the same in boom and slump. A beta of 1 means moving in step with the market.

> [!question] Faded Example  
> Use the same market (+20% boom, −10% slump).
>
> 1. A hotel chain averages +29% in a boom and −13% in a slump. Find its beta.
> 2. A water utility averages +11% in a boom and +2% in a slump. Find its beta.
> 3. Which should carry the higher required return, and why?

> [!check]- Answer & Why
>
> 1. $(29-(-13))/30 = 42/30 = 1.4$. Travel is easy to cut in a slump, so the hotel amplifies market swings.
> 2. $(11-2)/30 = 9/30 = 0.3$. Water use barely depends on the economy.
> 3. The **hotel**. It adds more market-wide risk to a diversified portfolio: its losses arrive when the other holdings are also down.

#### Abstract: the invariant rule

> **For a diversified investor, the required return rises with market-wide risk, which beta measures. It does not rise merely because total risk is larger.**

```mermaid
flowchart TD
    A["A surprise that could change cash flows"] --> B{"Does it push most businesses the same way?"}
    B -->|"No: particular to one business"| C["Diversifiable risk"]
    B -->|"Yes: economy-wide"| D["Market-wide risk"]
    C --> E["Largely offsets across many holdings"]
    E --> F["No extra required return"]
    D --> G["Survives diversification"]
    G --> H["Sensitivity to it measured by beta"]
    H --> I["Higher beta, higher required return"]
```

### First-Principles Mechanism & Misconceptions

#### Why the market pays for one kind and not the other

- **Diversifiable risk.** Suppose a share offered extra return just because its own luck was volatile. Diversified investors, who barely feel that volatility, would see a bargain and buy. Their buying would push the price up until the extra return disappeared.
- **Market-wide risk.** Investors as a group cannot spread it away, since someone must own the businesses that suffer in a slump. They will do so only at a price low enough to offer a higher expected return.

#### Predict, refute, repair

> [!question] Predict  
> The analyst says: "These three risks are real. Real risks must raise the discount rate." Is the second sentence right?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** A resignation, a supplier fire and a flopped flavour are particular to this company. A diversified shareholder holds many firms where such surprises fall in different directions. Adding 8 points also does damage year after year: discounting compounds it, so distant cash flows shrink the most. It turned +$30m into −$23.3m.
>
> **Repair:** Keep the rate at 10%, the return for this line's market-wide risk. Then check the $12m. "No extra return" is not "no effect": if the $12m assumes that nothing goes wrong, it is too high. It should be the scenario-weighted average you already know, with each bad outcome counted at its probability.

#### Boundary conditions

- **The investor must be diversified.** A family with all its wealth in one bakery does bear the oven fire. The rule describes the return set by investors who can spread their money.
- **Many real risks are mixed.** A supplier may fail through bad management (firm-specific) or because of a recession (market-wide). Split the causes rather than labelling the event by its name.
- **Diversifiable does not mean harmless.** A sprinkler system can still be worth buying because it raises expected cash flow. A large enough firm-specific loss can also push an indebted company into financial distress.
- **Borrowing raises owners' beta.** Fixed debt payments amplify the owners' swing. Where that swing comes from the economy, their shares become more market-sensitive.
- **Beta is a model, not a law of nature.** In historical data, the link between measured beta and average returns has been weaker than simple theory predicts (for example, Fama and French, 1992). Treat a beta-based figure as an estimate, however many decimals it shows.

### Contrasting Cases

| Case | What could go wrong | Type | Effect on required return |
| --- | --- | --- | --- |
| Toll road concession | A recession cuts traffic | Market-wide | Counts, through beta |
| Same road | Builders hit unexpected rock | Diversifiable | No add-on; the cost forecast must allow for it |
| Drug trial | The drug fails | Mostly diversifiable | No add-on, despite a huge swing |
| Car maker | Buyers postpone purchases in a slump | Market-wide | Counts heavily |

**The concession's sting.** A contract may hand traffic risk to a private operator. But a recession can sink traffic and the operator together, and the government may then be pressed to rescue the road. Risk moved on paper can come back to the public.

**An acquisition "to reduce risk".** A cement company offers $650m for a food company worth $500m on its own, saying food will steady its profits. Its shareholders could already own both by buying food shares at the market price. Without synergies that improve the combined cash flows, the $150m premium buys them nothing they couldn't get themselves.

**Non-example of diversification.** Owning shares in ten hotel chains removes much of each chain's own luck. It does little about a slump in travel, which hits all ten. The number of holdings matters less than whether their surprises differ.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a volatile but purely firm-specific risk earns no extra return.

> [!check]- Answer & Why  
> Across many holdings, unrelated good and bad surprises largely cancel, so a diversified investor barely feels any one of them. If the share still offered extra return, such investors would bid up its price until the extra return vanished. A complete answer needs both the **offsetting** and the **price** step.

> [!question] 2. Discrimination  
> Label each as mainly diversifiable or market-wide: (a) a nationwide recession; (b) a fire at one firm's warehouse; (c) one firm losing a patent lawsuit; (d) an economy-wide jump in borrowing costs; (e) a government cancelling one company's road contract.

> [!check]- Answer & Why  
> **Diversifiable:** b, c, e. Each is tied to one firm, and other holdings are not pushed the same way. **Market-wide:** a, d. Each presses on most businesses at once. The test is not how severe the event is, but how widely it moves together.

> [!question] 3. Novel transfer  
> The market returns +20% in a boom and −10% in a slump. A port company's shares average +26% and −10%. Investors require 11% on businesses with this market sensitivity. The port costs $180m and is forecast to produce $22m a year indefinitely. An analyst uses 18%, adding 4% for a possible crane collapse and 3% for dependence on one manager.
>
> Find the beta, judge the rate, compare net present values and name one thing still to check.

> [!check]- Answer & Why
>
> - **Beta:** $(26-(-10))/30 = 1.2$, slightly more sensitive than the market.
> - **Rate:** 11%. Both add-ons are firm-specific, and the market sensitivity is already reflected in the 11%.
> - **At 11%:** value $= 22/0.11 =$ $200m, so net present value is +$20m.
> - **At 18%:** value is about $122.2m, so net present value is about −$57.8m. The add-ons reverse the decision.
> - **Check:** whether $22m already averages in the crane and manager scenarios. If not, correct the cash flow and recompute before approving.

> [!question] 4. Spiral link: weighted averages and scenarios  
> In the oil example, change the chance of a boom to 70% and of a slump to 30%. Each well still strikes half the time. Find the expected value of one well and of very many wells. What does diversification change?

> [!check]- Answer & Why  
> **One well:** the weights are 35%, 35%, 15% and 15%, so $0.35(180)+0.35(80)+0.15(140)+0.15(40) = 118$.
>
> **Very many wells:** $0.7(130)+0.3(90) = 118$.
>
> The expected value is the same. Diversification narrows the range of results from 40–180 to about 90–130. It cannot close the remaining gap, which comes from the economy.

### Retention Anchors

**Primitives**

- **Diversifiable risk:** one business's own surprises; largely offsets across many holdings.
- **Market-wide risk:** surprises that move most businesses together; stays.
- **Beta:** sensitivity of an investment's return to the market's swings.

**Causal edges**

- Many different holdings → firm-specific luck offsets.
- Common economic exposure → losses arrive together → investors require compensation.
- Higher beta → higher required return.

**Refuted**

- "Every project risk raises the discount rate." Only market-wide risk does, for a diversified investor.
- "No add-on means the risk can be ignored." It still counts in expected cash flow.
- "A wider swing means a higher beta." A drug trial can swing enormously and ignore the economy.
- "Buying an unrelated firm helps shareholders by reducing risk." They can diversify without paying a premium.
