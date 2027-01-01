## The yield ramp, and where the simple curve breaks

### Advance Organizer

So far you have built one chain:

**defect density → die yield → cost per good die**

Three quick refreshers:

- **Reading curves:** the slope is the change per step, and on a logarithmic axis, equal *ratios* take up equal distances.
- **The yield curve:** a die works only if every tiny square in it escapes a killer defect, which gives $Y = e^{-AD}$ ($A$ = die area in cm², $D$ = killer defects per cm²).
- **Sellable cost:** cost per good die = wafer cost ÷ (gross dies × $Y$).

That chain is a snapshot. This unit adds two things:

1. **Time.** $D$ changes as a factory learns a new process (its recipe for making chips).
2. **Limits.** Sometimes $e^{-AD}$ gives the wrong answer even when your arithmetic is right.

You need both to judge a claim such as "this new process is too expensive" or "yields will be excellent next year."

> [!question] Entry Prediction  
> A new process starts with $D = 1.0$ per cm². Every three months, $D$ is multiplied by 0.6, so after a year it is about 0.13. Your die is 2 cm².
>
> Over that year, is the fall in cost per good die (a) spread about evenly, (b) mostly in the first six months, or (c) mostly in the last six months? Commit to one before reading on.

> [!check]- Answer & Why  
> **(b).** In the worked example below, cost falls from about $296 to $82 in the first six months, then only to about $52 in the next six. Roughly 88% of the year's saving arrives in the first half.
>
> $D$ shrinks by the same *ratio* each quarter, but cost does not. When yield is very low, a modest improvement multiplies the number of good dies, so the cost per die collapses.

### Intuition to Formalism

#### Concrete: one factory, one year

In the first month, a factory's new process produces mostly dead dies. Engineers test them, open up the failures, and find causes: particles from one machine, a cleaning step that leaves residue, a setting that drifts. They fix what they find, run more wafers, and look again.

```mermaid
flowchart LR
    A["Run wafers"] --> B["Test dies"]
    B --> C["Trace failures to causes"]
    C --> D["Fix the biggest causes"]
    D --> A
    D --> E["Defect density D falls"]
    E --> F["Yield rises, cost per good die falls"]
```

Each trip around the loop takes weeks or more, because wafers must pass through many steps before they can be fully tested.

#### Representational: the worked example

All numbers here are **illustrative, not data from a real factory**: a $12,000 wafer, 300 gross dies, and a die area of 2 cm².

**Step 1: find $D$.** Multiply by 0.6 each quarter. *Why:* this is a simple sketch of "each round removes a share of what is left."

**Step 2: find yield.** Compute $e^{-2D}$. *Why:* a die of area 2 cm² expects $2D$ killer defects on average.

**Step 3: find cost.** Divide $12,000 by $300 \times Y$. *Why:* the good dies must pay for the whole wafer, including the dead ones.

| Month | $D$ (per cm²) | Yield | Good dies | Cost per good die | Saving in that quarter |
| --- | --- | --- | --- | --- | --- |
| 0 | 1.00 | 14% | 41 | $296 | — |
| 3 | 0.60 | 30% | 90 | $133 | $163 |
| 6 | 0.36 | 49% | 146 | $82 | $51 |
| 9 | 0.22 | 65% | 195 | $62 | $20 |
| 12 | 0.13 | 77% | 232 | $52 | $10 |

#### Abstract: the rule

A **yield learning curve** is the path of yield (or of $D$) over time as causes of failure are found and removed. It typically improves quickly at first and then flattens.

**Why it flattens:** the most common causes show up in many dead dies, so they are found first. The remaining ones are rarer and need more wafers to spot. Learning therefore depends on how many fix-and-check loops you complete, and the calendar is only a stand-in for that.

#### When can you ship in quantity?

**Time to volume production** is the time from the first trial wafers until the factory can make the chip in large numbers at a yield, and so a cost, that the business can accept. That threshold is a business choice, not a constant of physics.

> [!question] Faded Example  
> Now use a **1 cm²** die, with 600 gross dies on the same $12,000 wafer.
>
> At month 0: $Y = e^{-1} \approx 0.37$, giving about 221 good dies and a cost of about $54.
>
> 1. At month 6 ($D = 0.36$, and $e^{-0.36} \approx 0.70$), what is the cost per good die?
> 2. Which die gains more from six months of learning, the 1 cm² or the 2 cm²?
> 3. If "volume" requires 60% yield, which die gets there first?

> [!check]- Answer & Why
>
> 1. Good dies $= 600 \times 0.70 = 420$, so cost $= 12{,}000 / 420 \approx$ **$29**.
> 2. **The 2 cm² die.** Its cost falls about 3.6 times ($296 to $82), while the small die's falls about 1.9 times ($54 to $29). Larger dies are bigger targets, so they suffer more from a high $D$ and recover more as it falls.
> 3. **The small die.** It passes 60% between months 3 and 6 (55%, then 70%). The large die passes between months 6 and 9 (49%, then 65%). The same factory on the same learning curve gives different times to volume for different chips.

### First-Principles Mechanism & Misconceptions

#### Misconception 1: "The launch yield is the permanent yield"

**Predict:** A rival says, "Their 2 cm² chip yields 14%, so each one costs $296. They can never sell it profitably." Do you agree?

**Refute:** In the table, the same die on the same wafer price reaches $82 six months later. Nothing about the die's design changed. $D$ did.

**Repair:** A yield figure needs a date attached. Ask: *measured when, on what die size, and how fast has it been moving?* The opposite error is also possible, because improvement is not automatic. It takes wafers, engineering effort and causes that can actually be fixed.

#### Misconception 2: "The formula is an exact law of nature"

**Predict:** Two patches of wafer each have 16 dies and 12 killer defects. Must they yield the same?

(svg_diagram) **Same 12 defects, different yield**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img">  
<title>Scattered versus clustered defects (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="340" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="16" fill="`#111111`" text-anchor="middle">  
<text x="160" y="32">Scattered defects</text>  
<text x="480" y="32">Clustered defects</text>  
<text x="160" y="320">8 of 16 dies good (50%)</text>  
<text x="480" y="320">13 of 16 dies good (81%)</text>  
</g>  
<g fill="`#dcf1dc`">  
<rect x="40" y="50" width="240" height="240" />  
<rect x="360" y="50" width="240" height="240" />  
</g>  
<g fill="`#f7d4d4`">  
<rect x="40" y="50" width="60" height="60" />  
<rect x="160" y="50" width="60" height="60" />  
<rect x="100" y="110" width="60" height="60" />  
<rect x="220" y="110" width="60" height="60" />  
<rect x="40" y="170" width="60" height="60" />  
<rect x="160" y="170" width="60" height="60" />  
<rect x="100" y="230" width="60" height="60" />  
<rect x="220" y="230" width="60" height="60" />  
<rect x="480" y="50" width="120" height="60" />  
<rect x="540" y="110" width="60" height="60" />  
</g>  
<g stroke="`#555555`" stroke-width="1.5" fill="none">  
<path d="M40 50H280M40 110H280M40 170H280M40 230H280M40 290H280M40 50V290M100 50V290M160 50V290M220 50V290M280 50V290" />  
<path d="M360 50H600M360 110H600M360 170H600M360 230H600M360 290H600M360 50V290M420 50V290M480 50V290M540 50V290M600 50V290" />  
</g>  
<g fill="`#a30015`">  
<circle cx="58" cy="70" r="5" /><circle cx="82" cy="92" r="5" /><circle cx="195" cy="72" r="5" /><circle cx="122" cy="148" r="5" />  
<circle cx="238" cy="128" r="5" /><circle cx="262" cy="152" r="5" /><circle cx="75" cy="195" r="5" /><circle cx="178" cy="210" r="5" />  
<circle cx="204" cy="188" r="5" /><circle cx="118" cy="250" r="5" /><circle cx="142" cy="272" r="5" /><circle cx="252" cy="258" r="5" />  
<circle cx="505" cy="78" r="5" /><circle cx="520" cy="64" r="5" /><circle cx="527" cy="88" r="5" /><circle cx="496" cy="96" r="5" /><circle cx="530" cy="102" r="5" />  
<circle cx="550" cy="70" r="5" /><circle cx="564" cy="90" r="5" /><circle cx="578" cy="64" r="5" /><circle cx="552" cy="100" r="5" />  
<circle cx="552" cy="124" r="5" /><circle cx="568" cy="140" r="5" /><circle cx="550" cy="154" r="5" />  
</g>  
</svg>

**Refute:** Both patches average $12/16 = 0.75$ defects per die, so the formula predicts $e^{-0.75} \approx 47\%$ for both. The scattered patch comes close. The clustered patch does far better, because a die can only die once: extra defects piled on a dead die do no extra harm.

**Repair:** $e^{-AD}$ is a **model** that assumes killer defects are random and independent, meaning one defect's location tells you nothing about the next. Two common things break that assumption.

#### Break 1: clustered defects

**Clustered defects** bunch together, for example along a scratch or in one troubled region near the wafer's edge. At the same average $D$, real yield is usually *higher* than $e^{-AD}$ predicts, and the difference matters most for large dies. Clusters are still failures worth fixing.

#### Break 2: design-related defects

**Design-related defects** come from a particular shape in the chip's layout (the drawing of its circuits) that the process cannot reliably make. They strike the same vulnerable spot from die to die, however clean the factory is.

Suppose such a weak spot independently kills 1 die in 5. A die must survive both hazards, and independent chances multiply:

$$
Y = 0.8 \times e^{-AD}
$$

At month 12 in our example, yield becomes $0.8 \times 77\% \approx 62\%$ instead of 77%, and cost rises from $52 to about $65. Even with $D = 0$, yield would stop at 80% until the layout or the process step is changed.

### Contrasting Cases

A **wafer map** is a picture of the wafer marking which dies failed. It helps separate these cases.

|  | Random defects | Clustered defects | Design-related defects |
| --- | --- | --- | --- |
| What you see | Failures sprinkled with no pattern | Failures bunched in patches or lines | The same spot inside many dies fails |
| Versus $e^{-AD}$ | Fits reasonably | Real yield usually higher | Real yield lower if only random defects were counted |
| What fixes it | Cleaner machines and steps | Find the local cause | Change the layout or the process step |

**Non-example:** a company starts selling dies with one faulty section as a cheaper model. Its sellable count rises, but this is *binning*, not yield learning. No cause of failure was removed, and $D$ did not change.

### Exit Check

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Why does a yield learning curve usually improve fast early and slowly later? Why does cost per good die show this so sharply?

> [!check]- Answer & Why  
> The most frequent causes are the easiest to notice and are fixed first. Rarer causes take more wafers and more loops to find.
>
> Cost equals wafer cost divided by good dies. When good dies are few, adding some multiplies the count and cuts cost steeply. When most dies already work, the same effort adds little in proportion.

> [!question] 2. Discrimination  
> Name the likely defect type in each case.
>
> - A: Failed dies lie in a curved streak across several wafers.
> - B: The same small block fails in many dies, and cleaning the factory has not helped.
> - C: Isolated failures appear in different places on every wafer.

> [!check]- Answer & Why
>
> - **A: clustered.** The failures are tied to each other in space. A repeated streak suggests a local cause, such as contact from a handling machine.
> - **B: design-related.** The failure follows the layout, and cleaning mainly removes random particles.
> - **C: random.** There is no visible link between locations, which is the situation the simple formula assumes.
>
> These are first diagnoses. Opening up failed dies is what confirms the cause.

> [!question] 3. Transfer: judge the pitch  
> "Our $D$ fell from 1.0 to 0.36 in six months. At that rate, our 2 cm² chip will yield 97% at month 24." What would you challenge?

> [!check]- Answer & Why  
> The arithmetic works: $1.0 \times 0.6^8 \approx 0.017$, and $e^{-0.034} \approx 0.97$. The assumptions are the weak part.
>
> - It extends the fast early rate for two years, although learning curves usually flatten.
> - It counts only random defects. A design-related weak spot could cap yield well below 97%.
> - It assumes enough wafers and engineering effort to keep completing loops.
>
> Ask for measured yield over more months, the die size used to estimate $D$, and wafer maps showing whether failures repeat in one place.

> [!question] 4. Spiral link: curves and cost  
> (a) If $D$ is multiplied by 0.6 each quarter and plotted on a logarithmic vertical axis against time, what shape appears?  
> (b) A $12,000 wafer has 300 gross dies and a **measured** yield of 40%. What is the cost per good die? Do you need the yield formula?

> [!check]- Answer & Why  
> (a) **A straight, downward-sloping line.** A constant ratio per step is a constant distance per step on a log axis. A flattening line would warn you that learning is slowing.
>
> (b) $12{,}000 / (300 \times 0.40) =$ **$100**. No formula is needed. A measured yield already includes random, clustered and design-related failures. The formula is for *predicting* yield, for instance for a die you have not built yet.

### Retention Anchors

**Primitives**

- **Yield learning curve:** yield or $D$ over time as failure causes are removed.
- **Time to volume production:** how long until large-scale output is acceptably affordable.
- **Clustered defects:** bunched failures.
- **Design-related defects:** failures tied to particular shapes in the layout.

**Causal edges**

- Find and fix causes → $D$ falls → yield rises → cost per good die falls.
- Larger die → lower early yield → usually later volume.
- Clustering → damage piles onto fewer dies → yield usually beats $e^{-AD}$.
- Design weak spot → yield ceiling that cleaning cannot lift.

**Refuted**

- "Launch yield is permanent." A yield is true as of a date.
- "$e^{-AD}$ is an exact law." It is a model of random, independent defects.
