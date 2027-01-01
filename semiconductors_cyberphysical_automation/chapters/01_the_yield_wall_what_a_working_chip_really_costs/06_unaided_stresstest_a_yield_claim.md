## Unaided: stress-test a yield claim

### Advance Organizer

**Where this sits.** Chapter 1 asks what a working chip really costs. You can already go from defects to yield to cost. This unit runs that chain backwards on someone else's claim: you are handed one percentage and must find out what it hides.

**Two refreshers:**

- **Sellable-chip cost:** the price of a wafer (the round slice that chips are made on) is shared among only the chips you can sell, so fewer good dies (individual chips cut from the wafer) means a higher cost for each.
- **Yield ramp:** defect density $D$ (killer defects per cm²) usually falls as a fab (chip factory) finds and fixes their causes, and the simple yield curve misses defects that bunch together or come from the design itself.

**Problem solved.** A company says, "Our yield is 90%." You will work out which facts are missing and how far the cost could move.

> [!question] Entry Prediction  
> Fab A reports 90% yield. Fab B reports 70% yield. Which fab has the cleaner process (lower $D$)?
>
> Commit to **A**, **B** or **cannot tell**, and write one sentence saying why.

> [!check]- Answer & Why  
> **Cannot tell** from these numbers.
>
> Suppose A measured a small 50 mm² die and B a large 400 mm² die. Then A has $D \approx 0.21$ per cm² and B has $D \approx 0.09$ per cm². B is more than twice as clean. If B built A's small die, the simple curve gives about 96% yield.
>
> **Why:** a larger die is a bigger target. Yield mixes together how dirty the factory is and how large the die is.

### Concrete-to-Abstract Model

#### Concrete: one factory, two die sizes

A fab gets 90% yield on a 50 mm² die. You want it to build your 400 mm² die, which has the area of 8 of those small ones.

Think back to building the yield curve from tiny squares. Your die works only if **all 8 patches** escape a killer defect. If defects land independently, the chances multiply:

$$
0.9^8 \approx 0.43
$$

The factory is the same, but the yield drops from 90% to about 43%.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 270" width="100%" role="img" aria-label="A 50 square millimetre die with 90 percent yield beside a 400 square millimetre die made of eight such patches with about 43 percent yield">  
 <title>One factory, two die sizes (svg_diagram)</title>  
 <g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
 <text x="260" y="20" font-size="15">One factory, two die sizes (svg_diagram)</text>  
 <rect x="80" y="80" width="40" height="80" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="100" y="125">0.9</text>  
 <text x="100" y="185">50 mm²</text>  
 <text x="100" y="205">yield 90%</text>  
 <text x="200" y="110">8 times</text>  
 <text x="200" y="130">the area →</text>  
 <rect x="290" y="40" width="160" height="160" fill="none" stroke="currentColor" stroke-width="2" />  
 <path d="M330 40V200 M370 40V200 M410 40V200 M290 120H450" fill="none" stroke="currentColor" stroke-width="1" />  
 <text x="310" y="85">0.9</text><text x="350" y="85">0.9</text><text x="390" y="85">0.9</text><text x="430" y="85">0.9</text>  
 <text x="310" y="165">0.9</text><text x="350" y="165">0.9</text><text x="390" y="165">0.9</text><text x="430" y="165">0.9</text>  
 <text x="370" y="225">400 mm² = 8 patches</text>  
 <text x="370" y="247">0.9⁸ ≈ 43% yield</text>  
 </g>  
</svg>

#### Representational: the rule behind the picture

To move a yield from the measured die to your die, use the area ratio as the exponent:

$$
Y_{\text{yours}} = Y_{\text{measured}}^{\,A_{\text{yours}}/A_{\text{measured}}}
$$

A ratio below 1 works too. Use your calculator's $x^y$ key.

To get the factory's defect density itself:

$$
D = \frac{-\ln Y}{A}
$$

Here $A$ is die area in cm² (100 mm² = 1 cm²), and $Y$ is yield as a decimal. The `ln` key answers "$e$ raised to what power gives this number?"

#### Abstract: claim anatomy

**Claim anatomy** means splitting a claim into three parts:

| Part | Question it answers | For a yield claim |
| --- | --- | --- |
| **Metric** | What exactly is counted, out of what? | Which dies count as "good": flawless only, repaired using spare circuits, or also partly working dies sold cheaper (binning)? |
| **Baseline** | Compared with what? | Last quarter? A rival? A target? Was it the same die? |
| **Conditions** | When was it true? | Die size, date, which wafers (all, or the best ones), which design |

A **missing-assumption audit** means finding the blanks in those three parts, filling each with a plausible value that you label as your assumption, and recomputing to see whether the conclusion survives.

```mermaid
flowchart TD
    C["Claim: our yield is 90%"] --> M["Metric: what counts as good?"]
    C --> B["Baseline: compared with what?"]
    C --> K["Conditions: die size, date, wafers"]
    M --> F["Mark every blank"]
    B --> F
    K --> F
    F --> A["Assume plausible values and label them"]
    A --> R["Recompute yield, then cost per good die"]
    R --> O["Report a range and the most useful question"]
```

**Invariant (the thing that stays true):** a yield percentage describes a particular die, made in a particular factory, at a particular time, under a particular meaning of "good." Change any of these and the number can change.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: "Our yield is 90%"

A fictional company, Harbor Fab, makes this claim. You plan a 400 mm² chip. For illustration, a 300 mm wafer costs $10,000 and holds about 143 whole dies of your size after edge loss.

$$
\text{wafer cost per good die} = \frac{\text{wafer price}}{\text{gross dies} \times \text{yield}}
$$

This covers only the wafer's share. Testing, packaging and one-time costs come on top.

**Step 1: Find the blanks.** *Why:* you cannot choose assumptions until you know what is unstated.  
The metric is "yield," with "good" undefined. There is no baseline. Die size, date and wafers are all missing.

**Step 2: Set a reference case.** *Why:* you need a fixed point for comparison.  
Assume your die size, flawless dies only, measured today. Then $143 \times 0.90 = 128.7$ good dies, or about **$78** each.

**Step 3: Change one blank at a time.** *Why:* this shows which blank matters most.

| Assumption changed | Yield of fully working 400 mm² dies | Cost each |
| --- | --- | --- |
| None (reference) | 90% | $78 |
| Die size: measured on 600 mm² | $0.9^{400/600} \approx 93\%$ | $75 |
| Die size: measured on 50 mm² | $0.9^{8} \approx 43\%$ | $162 |
| Definition: 90% includes cut-down dies; only 70% are flawless | 70% | $100 |
| Date: 90% is a future target; $D$ today is twice as high | $0.9^{2} = 81\%$ | $86 |

**Step 4: Check the model's limits.** *Why:* the conversion assumes random, independent defects. If defects cluster, the two die-size estimates both move back toward 90%. If some failures come from Harbor's own chip design, they may not carry over to yours.

**Step 5: Report.** *Why:* a range with a next question is something a buyer can act on.  
"Under these assumptions, the wafer cost per fully working die runs from about $75 to $162. First ask what die area the 90% was measured on." Blanks can also stack, so $162 is not a guaranteed worst case.

#### Faded practice: your turn

> [!question] Finish the audit  
> A supplier says, "Our yield is 81%." You want a 200 mm² die. A wafer costs $10,000 and holds 306 whole dies of this size.
>
> Assume "good" means flawless and the figure is current. The die size is unknown.
>
> - **Case A (done):** measured on 100 mm². Your die is 2 patches, so $Y = 0.81^2 \approx 65.6\%$.
> - **Case B (yours):** measured on 400 mm². Find $Y$.
> - **Then:** find the cost per good die in both cases.

> [!check]- Answer & Why  
> **Case B:** your die is half the measured area, so $Y = 0.81^{0.5} = 90\%$. Check: two of your dies make one 400 mm² area, and $0.9 \times 0.9 = 0.81$.
>
> **Case A cost:** $10{,}000 / (306 \times 0.656) \approx$ **$50**.
>
> **Case B cost:** $10{,}000 / (306 \times 0.90) \approx$ **$36**.
>
> **Why they differ:** an 81% result on a large die shows a cleaner factory than 81% on a small one. Case A costs about 37% more than case B, even though the quoted percentage is identical.

#### Misconception repair: "A single yield percentage is meaningful on its own"

It feels meaningful because 90 sounds like a good exam score. But an exam score means little if you do not know how hard the exam was.

Consider: "We improved yield from 70% to 90%." Now add the conditions:

|  | Die area | Yield | $D$ per cm² |
| --- | --- | --- | --- |
| Last year | 200 mm² | 70% | 0.18 |
| This year | 50 mm² | 90% | 0.21 |

Yield rose by 20 percentage points while the factory got **dirtier**. This year's process, building last year's die, would give $0.9^4 \approx 66\%$, which is below 70%.

The smaller die may well be cheaper to make. That still does not show the factory improved, and a cheaper, smaller chip may not do the same job.

**Repair rule:** before reacting to a yield number, ask for **die size, date and definition**. Before reacting to an *improvement*, ask whether all three stayed the same.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain to a friend why "90% yield" alone cannot tell you how clean a factory is.

> [!check]- Answer & Why  
> A good answer contains this chain: a die fails if a killer defect lands on a vulnerable part of it. A bigger die offers more area to hit, so the same $D$ gives a lower yield. The same 90% can therefore come from a small die in a dirtier factory or a large die in a cleaner one.
>
> **Why it matters:** "bigger dies yield less" states the pattern. Linking area, the chance of a hit and the unknown $D$ explains it.

> [!question] 2. Apply it to an investor slide  
> "Yield rose from 60% to 80%, so our chip cost fell 25%."
>
> A footnote and follow-up give you these facts:
>
> - Both years use a 400 mm² die, 143 whole dies per wafer and a $10,000 wafer.
> - Last year's 60% were all flawless dies, sold at $200 each.
> - This year's 80% is 55% flawless dies at $200, plus 25\% cut-down dies at $100.
>
> Does the claim hold? Calculate what you need, then name one thing still missing.

> [!check]- Answer & Why
>
| Measure per wafer | Last year | This year | Change |
| --- | --- | --- | --- |
| Cost per sellable die, any grade | $117 | $87 | 25% lower |
| Wafer price ÷ flawless dies | $117 | $127 | 9% higher |
| Sales revenue | $17,160 | $19,305 | 12.5% higher |
>
> **Verdict:** the 25% figure is correct only if a cut-down die counts the same as a flawless one. It sells for half as much. The share of flawless dies actually **fell** from 60% to 55%.
>
> The business may still be better off, since each wafer brings in more money, provided all those dies find buyers. The middle row charges the whole wafer to flawless dies and ignores income from cut-down ones, so read it as a measure of flawless output, not of profit.
>
> **Still missing (any one):** the measurement dates, whether all wafers or only the best were counted, whether the design changed, or whether testing and packaging costs changed.

### Retention Anchors

**Core primitives**

- **Claim anatomy:** metric, baseline, conditions.
- **Missing-assumption audit:** mark blanks, assume values openly, recompute, report a range.
- **Three first questions:** die size? date? definition of "good"?

**Causal edges**

- Larger die → more area to hit → lower yield at the same $D$.
- Later in the ramp → usually lower $D$ → higher yield.
- Looser definition of "good" → higher percentage, without any more flawless dies.
- Lower yield → wafer price shared by fewer dies → higher cost per good die.

**Boundary conditions**

- The area-exponent rule is an estimate for random, independent defects.
- Clustered defects and design-related failures can break it.
- Cost per good die is not the full cost of a sellable chip, and it is not profit.
