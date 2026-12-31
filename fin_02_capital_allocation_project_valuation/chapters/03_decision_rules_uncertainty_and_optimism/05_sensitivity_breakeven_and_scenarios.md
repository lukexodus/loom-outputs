## Sensitivity, Break-Even and Scenarios

### Advance Organizer

**Goal.** A business case reports one number, such as "NPV = +156.19". By the end of this unit you can find which inputs decide whether that number stays positive, how far each can move before it turns negative, and what the project is worth across several possible futures.

This is a discounted cash flow (**DCF**) model: forecast each year's cash, discount it to today, and subtract the price. As in *Wreck 1: The Model Precise to the Cent*, two decimal places show how carefully the arithmetic was done. They show nothing about how good the forecasts are.

**Prerequisite refreshers**

- **IRR** is the required return at which net present value (NPV) equals zero.
- A **weighted average** of scenarios multiplies each outcome by its weight and adds the results, with weights summing to 100%.

**Use this procedure** when a decision rests on forecasts that could plausibly turn out differently, as in a capital spending (capex) case, an acquisition or a concession.

> [!question] Entry Prediction  
> A factory's plan shows NPV = +156. An analyst changes one input at a time to a bad but plausible value, and the worst result is −71.
>
> 1. Is −71 the worst the project can plausibly do?
> 2. Is +156 the average result you should expect?
>
> Write down yes or no for each, with a reason.

> [!check]- Answer & Why  
> **No to both.** Bad inputs often arrive together: a new rival can cut your sales volume *and* your price. And the plan is one particular story. If there is more room to fall than to rise, the weighted average sits below the plan. The worked example shows a joint case of −213 and a weighted value of +74.

### Conceptual Why + Worked Example

```mermaid
flowchart TD
    A["Base case: one set of inputs, one NPV"] --> B["Sensitivity table: move one input at a time"]
    B --> C["Break-even: how far can each deciding input move?"]
    C --> D["Scenarios: move linked inputs together, one story each"]
    D --> E["Weight each scenario NPV and add"]
    E --> F["Compare base NPV, weighted NPV and worst case"]
```

#### Step 0: Set up the base case

A company is considering a water-filter factory. Money is in $ millions, and volume is in millions of filters.

| Input | Base value |
| --- | --- |
| Investment today | 1,000 |
| Life, with no resale value or working capital (a simplification) | 5 years |
| Filters sold per year | 10 |
| Price per filter ($) | 60 |
| Variable cost per filter ($), the cost that each extra filter adds | 20 |
| Fixed cash cost per year | 60 |
| Tax rate | 25% |
| Required return | 10% |

| Yearly cash flow | Amount |
| --- | --- |
| Revenue (10 × 60) | 600 |
| Less variable cost (10 × 20) | −200 |
| Less fixed cash cost | −60 |
| Less depreciation (1,000 ÷ 5) | −200 |
| Operating profit | 140 |
| Less tax at 25% | −35 |
| After-tax operating profit | 105 |
| Add back depreciation (no cash left the business) | +200 |
| **Cash flow** | **305** |

The cash flow is the same each year, so you can add the five discount factors at 10% into one number:

$$
0.9091+0.8264+0.7513+0.6830+0.6209 \approx 3.791
$$

$$
\text{NPV} = 305 \times 3.791 - 1{,}000 \approx +156
$$

#### Step 1: Build the sensitivity table

A **sensitivity table** lists each uncertain input with a low and a high value, and the NPV that results when *only that input* changes.

**Why it works:** holding everything else still means any change in NPV comes from that one input. The gap between the two NPVs is its **swing**.

Choose each range from evidence about that input. A blanket "±10%" assumes every input is equally uncertain, which is rarely true.

In a spreadsheet, keep the inputs in their own cells so that one edit flows through:

```text
B1 volume      B2 price       B3 variable cost   B4 fixed cost
B5 investment  B6 return      B7 tax rate
B8  =1/(1+B6)+1/(1+B6)^2+1/(1+B6)^3+1/(1+B6)^4+1/(1+B6)^5
B9  =((1-B7)*(B1*(B2-B3)-B4)+B7*B5/5)*B8-B5
```

Change one input, record B9, then **restore the base value** before moving on.

| Input | Unfavourable → favourable value | NPV range | Swing |
| --- | --- | --- | --- |
| Volume | 8 → 11 | −71 to +270 | 341 |
| Price | 54 → 63 | −14 to +241 | 256 |
| Investment | 1,200 → 950 | −6 to +197 | 203 |
| Variable cost | 24 → 18 | +42 to +213 | 171 |
| Required return | 12% → 9% | +99 to +186 | 87 |
| Fixed cost | 80 → 50 | +99 to +185 | 85 |

Swings are calculated before rounding. Sorting by swing puts the inputs that matter most at the top. Drawn as bars, this is often called a *tornado chart* because of its shape.

**NPV swings, largest first (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 280" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Sensitivity swings around the base NPV (svg_diagram)</title>  
<desc>Horizontal bars for six inputs. Volume, price and investment bars cross the zero NPV line. Variable cost, required return and fixed cost stay positive.</desc>  
<g fill="`#4f86c6`">  
<rect x="205" y="50" width="409" height="22" />  
<rect x="273" y="84" width="306" height="22" />  
<rect x="283" y="118" width="243" height="22" />  
<rect x="340" y="152" width="206" height="22" />  
<rect x="409" y="186" width="104" height="22" />  
<rect x="409" y="220" width="103" height="22" />  
</g>  
<line x1="290" y1="38" x2="290" y2="250" stroke="`#d9534f`" stroke-width="2" />  
<line x1="477" y1="38" x2="477" y2="250" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
<text x="290" y="28" text-anchor="middle">NPV = 0</text>  
<text x="477" y="28" text-anchor="middle">Base +156</text>  
<g text-anchor="end">  
<text x="140" y="66">Volume</text><text x="140" y="100">Price</text><text x="140" y="134">Investment</text><text x="140" y="168">Variable cost</text><text x="140" y="202">Required return</text><text x="140" y="236">Fixed cost</text>  
<text x="200" y="66">−71</text><text x="268" y="100">−14</text><text x="278" y="134">−6</text><text x="335" y="168">+42</text><text x="404" y="202">+99</text><text x="404" y="236">+99</text>  
</g>  
<text x="620" y="66">+270</text><text x="585" y="100">+241</text><text x="532" y="134">+197</text><text x="552" y="168">+213</text><text x="519" y="202">+186</text><text x="518" y="236">+185</text>  
<text x="350" y="272" text-anchor="middle">Left end: unfavourable value. Right end: favourable value.</text>  
</svg>

Three bars cross zero. Volume, price and investment can each reverse the decision on their own.

#### Step 2: Find each break-even input value

The **break-even input value** is the value of one input that makes NPV exactly zero, with all other inputs at base.

**Why it works:** instead of arguing about what volume *will be*, you ask the easier question of whether it will be at least a certain figure. This is reverse-solving for the implied assumption.

For volume $Q$, first find the cash flow needed: $1{,}000 \div 3.791 \approx 263.8$. Then solve:

$$
0.75 \times (40Q - 60) + 50 = 263.8 \quad\Rightarrow\quad Q \approx 8.63
$$

Here 40 is the price minus the variable cost, and 50 is the yearly tax saved by depreciation.

| Input | Base | Break-even | Room before NPV turns negative |
| --- | --- | --- | --- |
| Price | 60 | 54.5 | 9% fall |
| Volume | 10 | 8.63 | 14% fall |
| Investment | 1,000 | 1,193 | 19% overrun |
| Variable cost | 20 | 25.5 | 27% rise |
| Required return | 10% | 15.9% (the IRR) | 5.9 percentage points |
| Fixed cost | 60 | 115 | 91% rise |

Volume has the biggest swing, but price has the least room in percentage terms. Swing depends on the range you chose. Break-even does not, so report both.

#### Step 3: Build coherent scenarios

A **coherent scenario** is one believable story that sets all the linked inputs together. Then:

1. Calculate a complete NPV for each story.
2. Give each story a weight, with the weights summing to 100%.
3. Multiply and add.

**Why it works:** real events move several inputs at once. A rival cuts volume and price and forces extra advertising. A boom raises volume and price, and suppliers charge more too.

|  | Rival enters | Plan | Demand boom |
| --- | --- | --- | --- |
| Volume | 8 | 10 | 11 |
| Price | 55 | 60 | 62 |
| Variable cost | 20 | 20 | 21 |
| Fixed cost | 70 | 60 | 60 |
| Cash flow | 207.5 | 305 | 343.25 |
| **NPV** | **−213** | **+156** | **+301** |
| Weight | 30% | 50% | 20% |

$$
\text{Weighted NPV} = 0.3(-213) + 0.5(156) + 0.2(301) \approx +74
$$

**What this says.** The project still adds value on these weights, but less than half of what the plan shows. It also carries a 30% weighted chance of the −213 story.

The weights are judgements, so list them in your assumption ledger and reverse-solve them too. Holding the boom at 20%, weighted NPV reaches zero when the rival story gets about 50% (and the plan 30%).

#### Two traps this example exposes

**"The base case is the expected case."** In finance, *expected* means the weighted average across outcomes. The base case here is one story worth +156, while the weighted figure is +74. A plan can equal the average, but you have to show it.

**"One-at-a-time changes capture joint movement."** The worst single row was −71, far milder than the rival story's −213. Nor can you simply add separate effects. Measured from the base, volume 8 costs 227, price 55 costs 142 and fixed cost 70 costs 28. Adding them gives an NPV of −242, not −213, because volume and price *multiply*: you cannot lose a price cut on filters you never sold.

### Faded Example

A public-private partnership (**PPP**) is a long contract in which a private firm provides a public asset. Here a firm pays 800 to build a toll bridge and collects tolls for 8 years. Ignore tax. The eight discount factors at 10% sum to 5.335.

Yearly cash flow = vehicles (millions) × toll ($) − operating cost.

|  | Weak economy | Forecast | Strong economy |
| --- | --- | --- | --- |
| Vehicles | 30 | 40 | 44 |
| Toll (fixed by contract) | 5 | 5 | 5 |
| Operating cost | 40 | 40 | 44 |
| Cash flow | ? | 160 | 176 |
| NPV | ? | +54 | +139 |
| Weight | 35% | 50% | 15% |

> [!question] Fill the gaps
>
> 1. What traffic level makes NPV zero, with the other inputs at forecast?
> 2. What are the weak-economy cash flow and NPV?
> 3. What is the weighted NPV, and how does the decision compare with the forecast's?

> [!check]- Answer & Why
>
> 1. Required cash flow is $800 \div 5.335 \approx 150$. Then $5Q - 40 = 150$, so $Q \approx 38$ million. That is only **5% below forecast**, so the traffic forecast is the load-bearing assumption.
> 2. Cash flow is $30 \times 5 - 40 = 110$. NPV is $110 \times 5.335 - 800 \approx -213$.
> 3. $0.35(-213) + 0.50(54) + 0.15(139) \approx -27$. The forecast says accept (+54), but the weighted value says reject (−27).
>
> **Why they differ:** the weak case loses far more than the strong case gains, and it carries more weight. The answer depends on that weight: holding the strong case at 15%, NPV turns negative once the weak case gets more than about 25%.

### Boundary Conditions & Failure Modes

**A break-even value holds only while the other inputs stay put.** The factory's break-even price is 54.5 at 10 million filters. At 9 million it is about 58.3.

**Average the NPVs, not the inputs.** Averaging the factory's inputs across the three stories first, then running the model once, gives about +67 instead of +74. Multiplied inputs and limits such as MIN or MAX can make these two methods disagree.

**Three scenarios are not all possible futures.** The worst story in your table is not a floor on losses. A story nobody wrote down gets no weight at all.

**Changing names is not building scenarios.** "Everything 10% worse" is not a story. Ask what event happens and which inputs it moves, in which direction.

**A scenario NPV says nothing about who bears the loss.** Suppose the bridge firm borrows 600 at 6%, repaid in equal yearly amounts of about 97. Lenders have a fixed promised claim and are paid first. The owners get what is left:

|  | Weak | Forecast | Strong |
| --- | --- | --- | --- |
| Project cash flow | 110 | 160 | 176 |
| Lenders | 97 | 97 | 97 |
| Owners | 13 | 63 | 79 |

From forecast to weak, project cash falls 31%, but the owners' share falls about 79%. A low borrowing rate therefore does **not** show that debt makes the whole project cheaper. More debt makes the owners' claim riskier, so they should require a higher return.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: an acquisition  
> A buyer offers 650 for a firm with a standalone value of 500. Promised synergies are yearly after-tax cash gains for 5 years. Integration cost is paid today. The five discount factors at 10% sum to 3.791.
>
|  | Smooth | Messy | Strong |
| --- | --- | --- | --- |
| Yearly synergy | 48 | 30 | 60 |
| Integration cost | 20 | 40 | 20 |
| Weight | 40% | 40% | 20% |
>
> The deal team presents "Smooth" as the base case.
>
> 1. Find each scenario's NPV to the buyer.
> 2. In the Smooth case, what yearly synergy breaks even?
> 3. Find the weighted NPV.
> 4. What is the highest price at which the weighted NPV is not negative?

> [!check]- Answer & Why  
> NPV = 500 + 3.791 × synergy − integration cost − 650.
>
> 1. Smooth **+12**, Messy **−76**, Strong **+57**.
> 2. $(150 + 20) \div 3.791 \approx 44.8$. The plan's 48 leaves under 7% of room.
> 3. $0.4(12) + 0.4(-76) + 0.2(57) \approx -14$. On these weights the buyer destroys value, although the base case is positive.
> 4. $650 - 14 \approx 636$.
>
> **Why:** the premium of 150 is paid with certainty, while the synergies that must repay it are only promised. Testing synergy alone at 30, with integration still at 20, gives about −56. It misses that a messy integration *also* raises the cost, taking the result to −76.

> [!question] Transfer: a new kind of case  
> A ministry says a PPP road "moves all traffic risk off the public books". The contract promises that if yearly toll revenue falls below 170, government pays the difference. This lasts 8 years.
>
|  | Forecast | Weak | Collapse |
| --- | --- | --- | --- |
| Yearly revenue | 200 | 140 | 100 |
| Weight | 60% | 30% | 10% |
>
> Using the discount factor sum of 5.335:
>
> 1. What does the forecast case say the guarantee costs?
> 2. What is its weighted present value?
> 3. What happens if you put the weighted average revenue into the contract formula?
> 4. Is the ministry's claim right?

> [!check]- Answer & Why  
> Yearly payment = `MAX(0, 170 − revenue)`, giving 0, 30 and 70.
>
> 1. **Zero.**
> 2. Weighted yearly payment is $0.6(0) + 0.3(30) + 0.1(70) = 16$. Present value is $16 \times 5.335 \approx 85$.
> 3. Average revenue is 172, which is above 170, so the formula says **zero**. This is wrong because government pays in bad cases and receives nothing back in good ones. Calculate the payment in each scenario first, then weight.
> 4. **No.** The private firm carries some risk, but the public keeps much of the downside through the guarantee. It is a real cost even though the forecast shows nothing. A public rescue could add exposure even without a written guarantee.
>
> The 10% rate is given for this exercise. Which rate suits a government promise is a separate judgement, so test it in a sensitivity table.

### Retention Anchors

**Decision triggers**

- You see a single NPV: ask which inputs could reverse its sign.
- One input has little room before break-even: make its evidence the focus.
- Several inputs share a cause: move them together in a scenario.
- A contract has a floor, cap or guarantee: calculate it scenario by scenario.

**Invariants**

- A sensitivity table changes one input and holds the rest.
- A break-even value is where NPV = 0, given the other inputs.
- A scenario is a consistent story with its own complete NPV.
- Scenario weights sum to 100%.

**Error traps**

- Treating the base case as the weighted average.
- Treating the worst one-input row as the worst case.
- Adding separate effects when inputs multiply.
- Averaging inputs instead of scenario results.
- Treating many decimal places, or many scenarios, as proof of accuracy.

**One sentence to keep:** find what decides the answer, find how far it can move, then value the stories in which linked things move together.
