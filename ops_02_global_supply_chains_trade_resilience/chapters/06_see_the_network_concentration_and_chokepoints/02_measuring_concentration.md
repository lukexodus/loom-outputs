## Measuring Concentration

### Advance Organizer

**Goal.** Given a sourcing plan, you will compute one number for how concentrated it is, turn that number into "how many suppliers is this really like?", and say what the number cannot tell you.

**Three refreshers:**

- **Percentages:** a share is a part divided by its stated total, so 30 out of 120 is 0.25, or 25%.
- **Chance as counting:** a chance is the number of outcomes you care about divided by all equally likely outcomes.
- **Mapping past tier 1:** your direct suppliers are tier 1, their suppliers are tier 2, and your view usually gets poorer the further back you go.

**When to use this.** Use it when a plan splits one item among several sources: chips among suppliers, containers among shipping lines, or output between your own plant and an outside maker.

In the Nokia and Ericsson case, a ten-minute fire in March 2000 hit a Philips chip plant in New Mexico. Ericsson depended on that plant for key chips and was badly hurt. A **source** is one of the places your supply can come from, and for those chips Ericsson effectively had one. The harder question is how to score the cases between "one source" and "evenly spread."

> [!question] Entry Prediction  
> A buyer moves from one chip supplier to two. The old supplier keeps 90% of the volume and a new one gets 10%.
>
> Pick a chip at random from the year's supply, put it back, and pick again. Before the change, both picks *always* come from the same supplier (100%). After the change, how often do they: about 50%, 82%, or 90% of the time?

> [!check]- Answer & Why  
> **82%.** Picture 10 chips, 9 from the old supplier and 1 from the new. There are $10 \times 10 = 100$ possible pairs of picks. Both are "old" in $9 \times 9 = 81$ pairs and both are "new" in $1 \times 1 = 1$ pair.
>
> So 82 of 100 pairs share a supplier. Adding a second supplier cut this figure by 18 points, not by half. Most picks still land on the same company.

### Conceptual Why + Worked Example

#### Start with supply share

A source's **supply share** is the quantity it supplies divided by the total quantity of that item, over the same period. If Supplier A delivers 70,000 of your 100,000 chips this year, its share is 0.70. All the shares together add to 1.

#### Why pairs of units measure concentration

Take 10 chips: 7 from A and 3 from B. Draw one, put it back, and draw another. The grid shows all 100 possible pairs. Each column is a first draw and each row is a second draw.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 410" role="img" aria-label="A ten by ten grid of unit pairs for a 70 to 30 split. The both-A square holds 49 pairs, the both-B square holds 9, and two mixed rectangles hold 21 each." style="max-width:440px;width:100%;height:auto;font-family:sans-serif;">  
<title>Grid of unit pairs for a 70/30 split (svg_diagram)</title>  
<rect x="80" y="60" width="210" height="210" fill="`#4c8dd6`" fill-opacity="0.35" />  
<rect x="290" y="270" width="90" height="90" fill="`#e8913a`" fill-opacity="0.5" />  
<path d="M80 60V360M110 60V360M140 60V360M170 60V360M200 60V360M230 60V360M260 60V360M290 60V360M320 60V360M350 60V360M380 60V360M80 60H380M80 90H380M80 120H380M80 150H380M80 180H380M80 210H380M80 240H380M80 270H380M80 300H380M80 330H380M80 360H380" stroke="currentColor" stroke-opacity="0.2" fill="none" />  
<path d="M290 60V360M80 270H380" stroke="currentColor" stroke-width="2" fill="none" />  
<g fill="currentColor" font-size="14" text-anchor="middle">  
<text x="230" y="20" font-weight="bold">First chip drawn</text>  
<text x="185" y="48">7 chips from A</text>  
<text x="335" y="48">3 from B</text>  
<text transform="translate(28 210) rotate(-90)" font-weight="bold">Second chip drawn</text>  
<text transform="translate(66 165) rotate(-90)">7 from A</text>  
<text transform="translate(66 315) rotate(-90)">3 from B</text>  
<text x="185" y="160">Both A</text>  
<text x="185" y="182">7 × 7 = 49</text>  
<text x="335" y="310">Both B</text>  
<text x="335" y="332">3 × 3 = 9</text>  
<text x="335" y="170">Mixed: 21</text>  
<text x="185" y="320">Mixed: 21</text>  
<text x="230" y="392" font-weight="bold">Same source: 49 + 9 = 58 of 100 pairs</text>  
</g>  
</svg>

Each shaded square has a side equal to one source's share, so its area is that share times itself. A large share makes a disproportionately large square. A small share makes a tiny one.

#### From the picture to the formula

The **Herfindahl–Hirschman Index (HHI)** is the shaded fraction of the grid: square each supply share, then add the squares.

$$
HHI = s_1^2 + s_2^2 + \dots + s_n^2
$$

Here $s_1$ is the first source's share, $s_2$ the second's, and so on. For 70/30, $HHI = 0.49 + 0.09 = 0.58$. A value of 1 means a single source. Lower values mean supply is more spread out.

Now suppose $N$ sources have **equal** shares of $1/N$ each. Then $HHI = N \times (1/N)^2 = 1/N$. Rearranging gives $N = 1/HHI$. Applying this to any split gives the **effective number of sources**:

$$
N_{\text{eff}} = \frac{1}{HHI}
$$

It answers: "How many equal-sized sources would be this concentrated?" The 70/30 split gives $1/0.58 \approx 1.72$. You have two supplier names but less than two equal suppliers' worth of spread.

#### The procedure

```mermaid
flowchart TD
A["Pick one item and one time period"] --> B["Decide what counts as one source"]
B --> C["Compute each supply share"]
C --> D{"Do shares add to 1?"}
D -- "No" --> C
D -- "Yes" --> E["Square each share and add: HHI"]
E --> F["Divide 1 by HHI: effective sources"]
F --> G["Check what the number cannot see"]
```

#### Worked example: the cheap consolidation

A device maker buys 100,000 microcontrollers (small control chips) a year. Procurement proposes moving most volume to Supplier A, which has the lowest unit price. The total cost of ownership (TCO) ledger is already built. Assume its per-unit figures hold at both sets of volumes.

| Supplier | Unit price | TCO per unit | Units now | Units proposed |
| --- | --- | --- | --- | --- |
| A | $4.00 | $4.66 | 50,000 | 90,000 |
| B | $4.30 | $4.58 | 30,000 | 10,000 |
| C | $4.50 | $4.85 | 20,000 | 0 |

**Step 1. Fix the item and period:** this one chip, for one year. *Why:* mixing different parts can hide a part that has only one source.

**Step 2. Define a source:** a supplier company. *Why:* the worry here is a whole company failing to deliver.

**Step 3. Compute shares.** Now: 0.50, 0.30, 0.20. Proposed: 0.90, 0.10. *Why:* shares put plans of any size on the same scale. Both sets add to 1.

**Step 4. Square and add.**

$$
HHI_{\text{now}} = 0.25 + 0.09 + 0.04 = 0.38
$$

$$
HHI_{\text{proposed}} = 0.81 + 0.01 = 0.82
$$

*Why:* squaring gives each source the weight of its square in the grid.

**Step 5. Invert.** Now: $1/0.38 \approx 2.63$. Proposed: $1/0.82 \approx 1.22$. *Why:* "2.63 falling to 1.22 equal suppliers" is easier to judge than two decimals.

**Step 6. Put it beside the money.**

|  | Now | Proposed | Change |
| --- | --- | --- | --- |
| Spend at unit price | $419,000 | $403,000 | saves $16,000 |
| Total cost of ownership | $467,400 | $465,200 | saves $2,200 |
| HHI | 0.38 | 0.82 | much more concentrated |

*Why:* HHI is not a cost, so keep it as a separate line. The lowest unit price is not the lowest TCO: B is cheaper than A on the full ledger. The proposal gives up most of its spread to save $2,200.

### Faded Example

A maritime case shows why carrier shares matter. Hanjin Shipping, then a major container line, filed for court receivership (court-supervised insolvency) in August 2016, and cargo on its ships was stranded. A shipper with every booking on that line had an HHI of 1 for its carriers.

Your firm buys on FCA terms, so you choose the main carrier. You ship 200 TEU a year. A rate offer would change the split:

| Carrier | TEU now | TEU proposed |
| --- | --- | --- |
| P | 120 | 160 |
| Q | 50 | 40 |
| R | 30 | 0 |

> [!question] Fill in steps 2 to 4
>
> 1. Shares (done for you): now 0.60, 0.25, 0.15. Proposed 0.80, 0.20, 0.
> 2. HHI now = ____ and proposed = ____
> 3. Effective number of carriers now = ____ and proposed = ____
> 4. The seller then suggests switching to CIP "so carrier concentration is our problem, not yours." What actually changes?

> [!check]- Answer & Why  
> **2.** Now: $0.36 + 0.0625 + 0.0225 = 0.445$. Proposed: $0.64 + 0.04 = 0.68$. A carrier with zero share adds nothing.
>
> **3.** Now: $1/0.445 \approx 2.25$. Proposed: $1/0.68 \approx 1.47$. The offer takes you from more than two carriers' worth of spread to about one and a half.
>
> **4.** Under CIP the seller contracts and pays for carriage and insurance to the named destination, but risk still passes to you when the goods are handed to the first carrier at origin. You would bear transit risk on carriers you no longer choose, and you might not know their shares. The concentration has not gone away. You have lost direct control of it. The seller's insurance may cover physical loss or damage, but that does not make a stranded shipment arrive on time.

### Boundary Conditions & Failure Modes

The arithmetic is simple. The errors come from what you feed it and what you read into it.

**1. Wrong definition of source.** One company supplies you 60% from one plant and 40% from another. By company, HHI is 1. By plant, it is $0.36 + 0.16 = 0.52$. Match the definition to the event: a plant for a fire, a company for a bankruptcy.

**2. Pooling different items.** You spend $900,000 on casings split evenly among three suppliers, and $10,000 on a chip from a fourth. Pooled by spend, HHI is about 0.33, or three effective suppliers. The chip's own HHI is 1. If the product cannot ship without it, the pooled number misleads. Compute **part by part**.

**3. Ignoring the largest share.** Compare two plans:

| Plan | HHI | Effective sources | Lost if largest source stops |
| --- | --- | --- | --- |
| 50 / 50 | 0.50 | 2.0 | 50% |
| 60 / 10 / 10 / 10 / 10 | 0.40 | 2.5 | 60% |

The second is less concentrated overall but has the bigger single hit. Report the largest share next to HHI.

**4. Reading HHI as a risk of disruption.** The 0.58 in the grid is the chance that two drawn chips share a source. It is **not** a 58% chance of anything failing. HHI says nothing about how often a source fails, what a stopped day costs, or whether another supplier can deliver more.

**5. Stopping at tier 1.** Two suppliers split 50/50 give an HHI of 0.50 whether or not a single point of failure sits further upstream. Dual sourcing at tier 1 does not show that such a point is gone.

**6. Mixing scales and borrowing thresholds.** Some reports use percentages instead of decimals, so 0.38 becomes 3,800 on a 10,000-point scale. The US Justice Department's merger guidelines treat markets above 1,800 as highly concentrated. That threshold is for judging competition among sellers in a market. It is not a safety limit for your own purchases. [justice](https://www.justice.gov/atr/merger-guidelines/applying-merger-guidelines/guideline-1)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the reshoring proposal  
> A sensor chip now comes from two overseas suppliers, split 55/45. A proposal moves 90% to one new domestic supplier and leaves 10% with the larger overseas one. Its sponsor says: "Reshoring lowers our risk, and we still have two suppliers."
>
> Compute HHI and the effective number of sources before and after. Then judge the claim.

> [!check]- Answer & Why  
> **Before:** $0.3025 + 0.2025 = 0.505$, so $N_{\text{eff}} \approx 1.98$.
>
> **After:** $0.81 + 0.01 = 0.82$, so $N_{\text{eff}} \approx 1.22$.
>
> **Judgment:** the claim is not established. The supplier count stays at two, but concentration rises sharply and the largest share goes from 55% to 90%. Bringing supply home may reduce some exposures, such as delays on a long ocean leg, but HHI cannot show that. The sponsor needs evidence on how likely and how costly a failure of the domestic source is, and a TCO ledger. "Domestic" alone supplies neither.

> [!question] Transfer: hospital gloves  
> A hospital buys one type of glove from nine suppliers: one gives 60% and eight give 5% each.
>
> (a) Is this more or less spread out than four suppliers at 25% each?  
> (b) Which lowers HHI more: **Option X**, adding a tenth supplier with 5% taken from the largest, or **Option Y**, moving 15 points from the largest to one existing small supplier?

> [!check]- Answer & Why  
> **(a) Less spread out.** Nine-supplier plan: $0.36 + 8 \times 0.0025 = 0.38$, or 2.63 effective sources. Four equal suppliers: $4 \times 0.0625 = 0.25$, or 4 effective sources. Nine names behave like fewer than three.
>
> **(b) Option Y.**
>
> - X gives shares of 55% plus nine at 5%: $0.3025 + 9 \times 0.0025 = 0.325$, or about 3.08 effective sources.
> - Y gives shares of 45%, 20% and seven at 5%: $0.2025 + 0.04 + 7 \times 0.0025 = 0.26$, or about 3.85 effective sources.
>
> Y shrinks the big square much more while adding no new name. A real decision would also weigh the TCO of each option and whether the small supplier can deliver four times its current volume.

### Retention Anchors

**Decision triggers**

- "We have two (or five) suppliers": ask for the shares.
- "Consolidate for a better price": compute HHI before and after, and compare TCO as well as unit price.
- "Reshore" or "make it in-house": count your own plant or the new source as a share like any other.

**Invariants**

- Shares of one item over one period add to 1.
- HHI is the chance that two random units (first one put back) share a source.
- $N_{\text{eff}} = 1/HHI$. It equals the supplier count only when shares are equal, and is smaller otherwise.
- Moving volume from a larger source to a smaller one, without overshooting into a more uneven split, lowers HHI.

**Error traps**

- Thinking a second supplier halves concentration: that happens only at 50/50.
- Counting names instead of squaring shares.
- Pooling parts and losing the sole-sourced one.
- Treating a low tier-1 HHI as proof of safety.
