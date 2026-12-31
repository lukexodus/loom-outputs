## Optimism Bias and the Outside View

**[Unverified]** This label covers the whole unit, because it mixes sourced facts with teaching content I wrote myself. Cited figures come from the linked sources. Cases marked *hypothetical* are invented for practice, and causal explanations marked **[Inference]** are my reasoning.

### Advance Organizer

**What you already have.** From *Sensitivity, Break-Even and Scenarios*, you can swing an input, find the value at which net present value (NPV) reaches zero, and weight coherent scenarios.

**The problem this unit solves.** All three tools usually start from the team's own forecast. If that starting point is too rosy, you are testing swings around the wrong centre. Break-even tells you *how wrong you can afford to be*. This unit asks *how wrong forecasts like this have usually been*.

**Where it sits:** decision rules → sensitivity and scenarios → **optimism bias (here)** → real flexibility (next).

**Words you need first:**

| Term | Plain meaning |
| --- | --- |
| DCF (discounted cash flow) | Valuing something by discounting its forecast cash flows to today |
| Capex | Spending on long-lived assets |
| M&A | Mergers and acquisitions: companies combining or buying each other |
| PPP (public-private partnership) | A government and a private firm sharing a project, often through a concession contract |
| Optimism bias | A *repeated lean* in one direction: costs and time guessed too low, benefits too high |
| Hockey stick | A forecast that stays nearly flat, then shoots up in later years |

> [!question] Entry Prediction  
> *Hypothetical:* a team spends 18 months building a 400-line traffic model for a new private toll road. Before seeing any method, which do you expect?
>
> (a) Actual traffic is equally likely to land above or below the forecast.  
> (b) Actual traffic is more likely to land below it.  
> (c) With this much detail, actual traffic will be very close.
>
> > [!check]- Answer & Why  
> > **(b).** A study of over 100 privately financed toll road projects found that traffic forecasts showed large errors and considerable optimism bias. Detail describes *this* road more finely, but does not by itself show how forecasts for roads like it have turned out. If you chose (c), hold on to that reason. We test it below. [dx.doi.org](https://dx.doi.org/10.1007/s11116-009-9199-7)

### Intuition to Formalism (Concreteness Fading)

#### Two places to stand

A planner can predict how long a building will take in two ways.

- **Inside view:** study *this* blueprint. List its tasks, estimate each and add them up.
- **Outside view:** look at *similar buildings already finished*, and ask how long they took compared with what was promised.

The group of similar past projects is called the **reference class**.

<!-- tapestry-visual:start id=ch03.it06.v1 -->
![One planner examines a single blueprint with a magnifying glass, while another surveys many similar building sites, most of them delayed or over budget.](Attachments/ch03_it06_v1.jpg)
*Inside view studies this project; outside view studies how projects like it turned out.*
<!-- tapestry-visual:end id=ch03.it06.v1 -->

In the picture, *This one blueprint* holds the project's details and *Similar past sites* holds the track record. The picture breaks down in one way: a good reviewer does not choose one planner. You **start** from the past sites, then use the blueprint to argue for specific, evidenced departures.

#### Concrete: ten earlier toll roads

*Hypothetical:* the team forecasts **40,000 vehicles a day**. You collect ten comparable toll roads and compute *actual ÷ forecast* for each.

| 0.55 | 0.62 | 0.68 | 0.72 | **0.75** | **0.79** | 0.84 | 0.91 | 0.98 | 1.06 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

A ratio of 0.75 means the road got 75% of its promised traffic.

1. **Sort the ratios** (done above). *Why:* you want to see the whole spread, not one memorable disaster.
2. **Take the middle value**, called the **median**. With ten values, average the 5th and 6th: $(0.75 + 0.79)/2 = 0.77$. *Why:* half did worse and half did better.
3. **Apply it:** $40{,}000 \times 0.77 = 30{,}800$. *Why:* this is what the team's promise has typically been worth.
4. **Compare with break-even.** Suppose your earlier analysis says NPV is zero at 34,000 vehicles. That is $34{,}000 / 40{,}000 = 85\%$ of forecast. Only **3 of the 10** past roads reached 0.85.

The change you make to the team's number, here multiplying by 0.77, is the **optimism adjustment**.

#### The abstract rule

$$
\text{Outside-view estimate} = \text{Team estimate} \times \text{typical past } \frac{\text{actual}}{\text{forecast}}
$$

```mermaid
flowchart TD
    A["Team forecast (inside view)"] --> D["Apply optimism adjustment"]
    B["Choose reference class"] --> C["Past actual ÷ forecast"]
    C --> D
    D --> E["Recompute NPV and compare with break-even"]
    F["Specific evidence this project differs"] -.->|"may justify a smaller or larger adjustment"| D
```

> [!question] Checkpoint  
> A team forecasts 25,000 daily riders for a new rail line. In a study of past rail projects, actual passenger traffic was 51.4 percent below forecast on average. What is the outside-view starting estimate?  
> [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/968761468141298118/pdf/wps3781.pdf)
>
> > [!check]- Answer & Why  
> > About $25{,}000 \times (1 - 0.514) = 12{,}150$ riders. You multiply by what was *achieved* (48.6%), not by the shortfall. This uses an average rather than a median, and the study was published in 2005, so look for newer comparable data in real work.

### Worked Example: The Hockey-Stick Acquisition

*Hypothetical:* a buyer is offered a company for **$250m**. Its only business runs on a licence that ends after year 5, leaving nothing. The required return is 10\%. Past yearly cash flows were $34m, $36m and $38m.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" aria-label="Team forecast surges late; outside-view forecast rises much less (svg_diagram)">  
<title>Hockey-stick forecast against outside view (svg_diagram)</title>  
<line x1="50" y1="300" x2="610" y2="300" stroke="currentColor" stroke-width="1" />  
<line x1="210" y1="30" x2="210" y2="300" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" />  
<polyline points="60,249 135,246 210,243" fill="none" stroke="`#888888`" stroke-width="4" />  
<polyline points="210,243 285,240 360,232.5 435,217.5 510,150 585,45" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<polyline points="210,243 285,243 360,239 435,230 510,195 585,147" fill="none" stroke="`#2f80c9`" stroke-width="3" stroke-dasharray="8 5" />  
<g font-size="13" fill="currentColor" text-anchor="middle">  
<text x="60" y="320">−2</text><text x="135" y="320">−1</text><text x="210" y="320">Today</text><text x="285" y="320">1</text><text x="360" y="320">2</text><text x="435" y="320">3</text><text x="510" y="320">4</text><text x="585" y="320">5</text>  
<text x="130" y="230">History</text>  
<text x="525" y="55">Team: 170</text>  
<text x="560" y="175">Outside: 102</text>  
<text x="320" y="343">Year (cash flow in $m) (svg_diagram)</text>  
</g>  
</svg>

**Step 1: Spot the load-bearing years.** The forecast is $40m, $45m, $55m, $100m, $170m. The jump after year 3 has no parallel in the history.

**Step 2: Value the inside view.**

| Year | 1 | 2 | 3 | 4 | 5 | Total |
| --- | --- | --- | --- | --- | --- | --- |
| Team cash flow | 40 | 45 | 55 | 100 | 170 |  |
| Discount factor | 0.909 | 0.826 | 0.751 | 0.683 | 0.621 |  |
| Present value | 36.4 | 37.2 | 41.3 | 68.3 | 105.6 | **288.7** |

NPV is $288.7 - 250 = +38.7$. About 60% of the present value comes from years 4 and 5.

**Step 3: Choose the reference class.** Use past acquired companies whose plans showed a similar late surge. *Why:* the surge is the claim on trial. All acquisitions would be a broader, less targeted comparison.

**Step 4: Adjust year by year.** Suppose the class shows typical ratios that worsen further out.

| Year | 1 | 2 | 3 | 4 | 5 | Total |
| --- | --- | --- | --- | --- | --- | --- |
| Typical actual ÷ forecast | 0.95 | 0.90 | 0.85 | 0.70 | 0.60 |  |
| Adjusted cash flow | 38.0 | 40.5 | 46.8 | 70.0 | 102.0 |  |
| Present value | 34.5 | 33.5 | 35.1 | 47.8 | 63.3 | **214.3** |

NPV is $214.3 - 250 = -35.7$. **The sign flips.**

**Step 5: Check against break-even.** Even if years 1–3 arrive exactly as promised, years 4–5 must deliver about 78% of forecast to justify $250m. The reference class typically delivers 70% and then 60%. The buyer would be paying for a surge that similar plans usually did not fully achieve.

### Faded Example: A Public Road

The UK Treasury's appraisal guide, the Green Book (2026), tells users to size the adjustment from their own historical forecast errors on similar proposals. Without such evidence, they can use generic values from its supplementary guidance. That guidance gives an upper starting figure of 44% extra capital cost for standard civil engineering. An "uplift" of 44% means multiplying the cost estimate by 1.44. [publishing.service.gov.uk](https://assets.publishing.service.gov.uk/media/6984ac702df808759a7bd740/The_Green_Book_2026.pdf)[isurv](https://www.isurv.com/info/390/features/8994/construction_contingencies_in_infrastructure)

*Hypothetical:* a road has estimated costs with a present value of £500m and benefits with a present value of £650m. Inside-view NPV is +£150m. The reference class (standard civil engineering) and the 44% are chosen for you.

> [!question] Your turn
>
> 1. Find the adjusted cost and NPV.
> 2. What uplift would make NPV exactly zero?
> 3. What would the team need to show before using a smaller uplift than that?
>
> > [!check]- Answer & Why
> >
> > 1. $500 \times 1.44 = 720$. NPV is $650 - 720 = -70$.
> > 2. $650 / 500 = 1.30$, so a **30%** uplift. This is a break-even value for the adjustment itself.
> > 3. Evidence that specific causes of overrun have actually been reduced, enough to remove more than 14 of the 44 points. The guide says to reduce the adjustment in proportion to the level of risk prevented. "Our team is experienced" is a claim, not a demonstration.
> >
> > This example adjusts cost only. A full review would also test benefits and duration. [publishing.service.gov.uk](https://assets.publishing.service.gov.uk/media/6984ac702df808759a7bd740/The_Green_Book_2026.pdf)

### First-Principles Mechanism & Misconceptions

#### Why careful people still lean optimistic

**[Inference] A plan is mostly a story of things going right.** Suppose a project has 10 steps, each with a 90% chance of finishing on time, and one step slipping does not change the others' chances. The chance that *all* finish on time is $0.9^{10} \approx 0.35$. Each step looks safe, yet the whole is more likely than not to have at least one slip.

**[Inference] Unlisted problems count as zero.** A detailed model can price only what someone thought to include. The past record already contains the surprises.

**[Inference] Approval rewards hope.** A sponsor who wants a yes has a reason to pick the friendlier assumption. One research team reported that political causes played a larger role for rail forecasts than for road forecasts. [arxiv](https://arxiv.org/abs/1303.6654)

#### Misconception: "A detailed team estimate is therefore unbiased"

**Predict.**

> [!question] Which is less biased?  
> Estimate A is one page. Estimate B, from the same team with the same hopes, has 400 lines and figures to the cent.
>
> > [!check]- Answer & Why  
> > **You cannot tell from the detail.** B may catch omissions that A missed. But if its inputs lean the same way, 400 lines carry the lean into 400 places.

**Refute.** In a study of transport forecasts, accuracy did not improve across the 30 years examined. This is the lesson of *Wreck 1: The Model Precise to the Cent*. Precision describes how finely a number is stated. Accuracy describes how close it lands. [arxiv](https://arxiv.org/pdf/1303.6654)

**Repair.** Say: "Detail shows me the team's reasoning. Track records test whether that kind of reasoning has delivered."

#### Boundary conditions

- **The class changes the answer.** In one study of road projects, mostly toll-free, actual traffic averaged 9.5 percent above forecast. In a toll road sample, actual traffic averaged 23 per cent below forecast. The outside view is not "always cut". [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/968761468141298118/pdf/wps3781.pdf)[bitre](https://www.bitre.gov.au/sites/default/files/2019-12/patronage_forecasting_symposium_a.pdf)
- **Too broad or too narrow both fail.** "All infrastructure" mixes unlike things. "Toll bridges in this one valley" may contain only one case. **[Inference]** Choose the class before seeing which answer it gives.
- **Do not count a risk twice.** If the team's figure already reflects the track record, another full uplift overstates the problem.
- **A higher discount rate is not a substitute.** It cannot correct an overrun on a cost paid today, because today's cost is not discounted.
- **A hockey stick is not automatically false.** It needs evidence: what will cause the turn, and how often did similar plans achieve it?
- **The middle is not the only choice.** A cautious reviewer can use a cost that only 1 in 10 comparable projects exceeded, which the Green Book calls a P90 value. [publishing.service.gov.uk](https://assets.publishing.service.gov.uk/media/6984ac702df808759a7bd740/The_Green_Book_2026.pdf)

### Contrasting Cases

| Case (hypothetical) | What the reviewer does | Outside view? |
| --- | --- | --- |
| Toll road PPP | Compares traffic forecast with opening-year results of similar toll roads | **Yes** |
| Office building capex | Compares cost and schedule with the firm's past office builds | **Yes** |
| Acquisition synergies | Checks how much of promised synergies similar past deals delivered | **Yes** |
| Cost swung by ±10% | Tests how much NPV moves | **No:** sensitivity. The 10% need not reflect any record |
| "I'll knock off 15%, to be safe" | Applies a gut feeling | **No:** there is no reference class |
| Longer risk register | Lists more problems with this project | **No:** still the inside view |

**A PPP warning.** A contract may hand traffic risk to a private firm, but that does not show that *all* risk has left the public side. **[Inference]** If an essential service fails, the government may face pressure to rescue it, as in the theme of *Wreck 3: The Toll Road That Came Back*. The Green Book also says the aim of risk transfer is not to move every risk to the private sector, but to give each risk to whoever can best manage it. [publishing.service.gov.uk](https://assets.publishing.service.gov.uk/media/6984ac702df808759a7bd740/The_Green_Book_2026.pdf)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory: why can a very thorough inside-view estimate still be too optimistic?
>
> > [!check]- Answer & Why  
> > It is built from this project's imagined path. Many small risks combine, unlisted problems receive no weight, and the people estimating may want approval. Adding detail does not by itself test any of this against results.

> [!question] 2. Discrimination  
> Which gives an outside view of a new factory's cost?  
> (A) A 200-line risk list with probabilities chosen by the team  
> (B) Actual ÷ estimated cost on 12 similar factories  
> (C) Raising the discount rate by 3 points  
> (D) Swinging steel prices by 20%
>
> > [!check]- Answer & Why  
> > **(B).** Only it uses outcomes of similar finished projects. (A) is a finer inside view, (C) changes the required return without measuring overrun, and (D) is sensitivity.

> [!question] 3. Novel transfer  
> A software system has an estimated cost of $40m and benefits of $70m, both in present value. Nine similar past projects had actual ÷ estimated **cost** of 0.95, 1.05, 1.10, 1.30, 1.40, 1.60, 1.70, 2.10 and 2.80. Their median actual ÷ forecast **benefit** was 0.75. Compare both views.
>
> > [!check]- Answer & Why  
> > Inside view: $70 - 40 = +30$.  
> > The median cost ratio is the 5th value, 1.40, so cost is $40 \times 1.40 = 56$. Benefits are $70 \times 0.75 = 52.5$.  
> > Outside view: $52.5 - 56 = -3.5$. Cost goes **up** and benefits go **down**. The wide spread, up to 2.80, also warns that the middle case is far from the worst.

> [!question] 4. Spiral link  
> A PPP toll road model reports NPV of $47,812,306.14. The sponsor says, "We modelled every junction, and traffic risk is private, so taxpayers are safe." Name three problems.
>
> > [!check]- Answer & Why
> >
> > 1. **False precision:** the cents say nothing about accuracy.
> > 2. **No outside view:** junction detail does not test traffic against similar toll roads.
> > 3. **Risk transfer overstated:** a contract allocating risk does not rule out a later public rescue. Check what happens if traffic falls below break-even.

### Retention Anchors

**Primitives**

- **Inside view:** forecast from this project's details.
- **Outside view:** forecast from how similar projects turned out.
- **Reference class:** the set of similar past projects.
- **Optimism adjustment:** the evidence-based change to the team's figure.

**Causal edges**

- Imagined success path + missed risks + wish for approval → possible optimistic lean **[Inference]**
- Reference class → typical actual ÷ forecast → adjusted cash flows → new NPV
- Late surge → more value rests on distant years → test that surge against similar plans
- Break-even value + track record → how often similar projects cleared the bar

**Refuted**

- "Detailed means unbiased." Detail and bias are different things.
- "Precise DCF means accurate DCF." More digits do not test the inputs.
- "The outside view means always cutting." The record decides the direction and size.
- "A PPP moves all risk off the public side." A contract alone does not establish that.
