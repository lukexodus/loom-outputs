## Unaided Audit: An Ecological Intervention

### Advance Organizer

**Where you are:** Chapter 8, unit 64 of 65. You now audit a restoration or removal plan without being told which checks to run.

**Refreshers**

- **Judging an intervention:** removing or adding one species can set off indirect effects along the food web.
- **Before–After–Control–Impact (BACI):** impact = change at the treated site − change at a similar untreated site.
- **Rating tipping risk:** weigh how likely a flip is, how bad it would be and how hard it is to undo.

**The problem this solves:** plans often arrive with a success story attached: "It worked there, so it will work here." You need to test that claim and say *how we would know if it failed*.

**Three new tools**

| Tool | Plain meaning |
| --- | --- |
| **Written prediction before acting** | A dated, measurable "if we do X, then Y" statement, recorded before anyone does X |
| **Monitoring against controls** | Measuring the same things, the same way, before and after, at treated and untreated sites |
| **Stop-or-revise trigger** | A result, agreed in advance, that forces you to halt or change the plan |

> [!question] Entry Prediction  
> Removing certain fish turned a small, cloudy pond clear in one summer. A town plans the same removal in a much larger cloudy lake that still receives heavy farm runoff. What do you expect over five years, and why?

> [!check]- Answer & Why  
> A reasonable prediction is **some early clearing, with a real risk of drifting back to cloudy**. The pond shows that the causal chain *can* work. It does not show that this lake has the same nutrient supply, depth, fish sources or connections. "It will certainly fail" also goes too far, because the outcome depends on conditions you have not yet checked.

### Concrete-to-Abstract Model

#### A grounded surprise: Macquarie Island

On this island between Australia and Antarctica, introduced cats were removed by 2000 to protect seabirds. Introduced rabbits then increased sharply and stripped vegetation over large areas.

Cats had been eating rabbits, so removing them loosened one check on rabbit numbers. Scientists have debated how much of the increase came from the cats' removal and how much from reduced use of a rabbit disease as a control. Those are **competing explanations**. Rabbits, rats and mice were later removed too, and that programme was declared successful in 2014.

The lesson is that a removal acts on a *web*, and the web may contain links the plan never named.

#### The chain behind a lake plan

Some small fish eat **grazers** (tiny drifting animals that eat algae) and stir up bottom mud. The plan's hoped-for cascade is shown with solid arrows. Dotted arrows show what could break it.

```mermaid
flowchart TD
  R["Remove small fish"] --> G["More tiny grazers"]
  G --> A["Less algae"]
  A --> C["Clearer water"]
  C --> P["Rooted underwater plants return"]
  P -->|"hold mud and shelter grazers"| C
  N["Phosphorus from farms"] -.->|"feeds algae"| A
  Y["Young small fish boom"] -.->|"eat grazers"| G
  U["Connected river"] -.->|"fish re-enter"| Y
```

The loop between clear water and plants is a **reinforcing feedback**: once established, it helps the clear state maintain itself.

#### The invariant

An intervention is a claim about **a chain of effects**, under **particular conditions**, across **a particular area**. To test it:

1. Trace the chain, including indirect effects.
2. Ask what shape recovery takes: proportional, hysteretic, or irreversible on human timescales.
3. Check what crosses the study boundary.
4. Write the prediction, choose controls and set triggers **before acting**.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Lake Dalisay

*This lake and all its numbers are constructed for practice.*

**The plan:** remove 40 tonnes of small fish. **The claim:** "The lake will return to clear water permanently, as the pond did."

**Step 1: Close the nutrient budget.** Phosphorus is the **limiting nutrient** here, the one whose supply caps algae growth.

| Flow | Tonnes of phosphorus per year |
| --- | --- |
| Inflow from farms and town | 2.0 |
| Outflow by river | 1.2 |
| Burial in deep mud | 0.3 |
| **Net change in the active stock** | **2.0 − 1.2 − 0.3 = +0.5** |

Fish bodies are about 0.5% phosphorus, so removal takes out $40 \times 0.005 = 0.2$ t. The stock regains that in:

$$
\frac{0.2\ \text{t}}{0.5\ \text{t/yr}} = 0.4\ \text{yr} \approx 5\ \text{months}
$$

*Why this step:* it shows that the plan cannot succeed by hauling phosphorus away. It has to work through the food web, while the supply continues.

**Step 2: Locate the lake on its recovery curve.** Suppose studies estimate that a clear lake turns cloudy above about 2.5 t/yr of inflow, but a cloudy lake recovers on its own only below about 1.0 t/yr. That difference is the **hysteresis gap**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 370" role="img" aria-label="Hysteresis in Lake Dalisay">  
<title>Lake Dalisay hysteresis (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="370" fill="`#ffffff`" />  
<rect x="230" y="45" width="225" height="255" fill="`#eeeeee`" />  
<line x1="80" y1="300" x2="630" y2="300" stroke="`#222222`" stroke-width="2" />  
<line x1="80" y1="300" x2="80" y2="35" stroke="`#222222`" stroke-width="2" />  
<path d="M80 265 Q300 260 455 230" fill="none" stroke="`#1f6fb2`" stroke-width="4" />  
<path d="M230 120 Q380 85 605 70" fill="none" stroke="`#5a7d1e`" stroke-width="4" />  
<line x1="455" y1="230" x2="455" y2="96" stroke="`#222222`" stroke-width="2" stroke-dasharray="6 4" />  
<polygon points="455,85 449,98 461,98" fill="`#222222`" />  
<line x1="230" y1="120" x2="230" y2="246" stroke="`#222222`" stroke-width="2" stroke-dasharray="6 4" />  
<polygon points="230,257 224,244 236,244" fill="`#222222`" />  
<line x1="380" y1="45" x2="380" y2="300" stroke="`#b23a1f`" stroke-width="2" stroke-dasharray="2 4" />  
<circle cx="380" cy="93" r="7" fill="`#b23a1f`" />  
<circle cx="380" cy="243" r="7" fill="`#ffffff`" stroke="`#b23a1f`" stroke-width="3" />  
<line x1="392" y1="105" x2="392" y2="222" stroke="`#b23a1f`" stroke-width="3" />  
<polygon points="392,233 386,220 398,220" fill="`#b23a1f`" />  
<g font-family="sans-serif" font-size="13" fill="`#222222`">  
<text x="90" y="25">Water cloudiness (svg_diagram)</text>  
<text x="100" y="285">Clear state</text>  
<text x="520" y="60">Cloudy state</text>  
<text x="398" y="165">fish removal</text>  
<text x="398" y="181">pushes state</text>  
<text x="270" y="60">Hysteresis gap</text>  
<text x="215" y="320">1.0</text>  
<text x="362" y="320">2.0 now</text>  
<text x="442" y="320">2.5</text>  
<text x="260" y="350">Phosphorus inflow (tonnes per year)</text>  
</g>  
</svg>

At 2.0 t/yr, both states can persist. Fish removal does not change the inflow. It **pushes the lake from the cloudy branch towards the clear one**. That could work, but 2.0 is close to 2.5, so resilience is likely low: a storm that stirs mud, or a fish rebound, could flip it back. The word "permanently" is **overstated**.

**Step 3: Check reach.** A study area limited to the lake misses the farms upstream (the supply), the river (fish can re-enter) and the people downstream (changed catches). Fishers may also move their effort to a neighbouring lake, which is **activity-shifting leakage**.

**Step 4: Write the failure test before acting.**

| Item | Lake Dalisay entry |
| --- | --- |
| Prediction | By the end of year 2, **visibility depth** (how deep a lowered white disk stays visible) improves at least 0.8 m more than at the control lake |
| Control | A similar cloudy lake, not connected to this one, with no fish removal |
| Measure | Visibility, phosphorus, grazers, young fish, rooted plants, birds; same months at both lakes, starting before removal |
| Effect trigger | Gain below 0.8 m: do not repeat the removal; cut phosphorus inflow first |
| Harm trigger | Young small fish regain the old adult numbers, or fish-eating birds fall by more than the agreed limit relative to the control: stop and review |

**Step 5: Read the result.**

| Visibility | Before | End of year 2 | Change |
| --- | --- | --- | --- |
| Lake Dalisay | 0.5 m | 1.4 m | +0.9 m |
| Control lake | 0.5 m | 0.9 m | +0.4 m |

$$
\text{Impact} = 0.9 - 0.4 = +0.5\ \text{m}
$$

The raw +0.9 m looks like success. The control shows that part of it happened without any removal, perhaps because a dry year washed less material into both lakes. One dry year is **weather and natural variation**, not evidence of a climate trend or of your plan working. Since $0.5 < 0.8$, the effect trigger fires. The removal may have helped, but less than claimed.

#### Faded example: goats on an island

A constructed plan removes all introduced goats from an island to bring back native forest. It cites another island where forest returned within eight years. Goats here eat native seedlings **and** an introduced climbing vine.

- **Chain (given):** fewer goats → more native seedlings survive → forest returns.
- **Budget idea (given):** seedling numbers rise only if new seedlings outnumber deaths.

> [!question] Complete the audit
>
> 1. What indirect effect could break the chain?
> 2. Why might forest not return in proportion to the goats removed?
> 3. Write a prediction, a control and a trigger.

> [!check]- Answer & Why
>
> 1. **The vine is released.** Goats were suppressing it, so removing them may let it smother seedlings.
> 2. If soil or the native seed supply has been lost, goat removal reverses the original pressure but **not the damage**. Recovery could be hysteretic or very slow.
> 3. One good answer: "Within three years, native seedlings per 100 m² will rise by at least 20 more in goat-free plots than in control plots." Use matched fenced and unfenced plots set up **before** island-wide removal, with goats still present outside. Trigger: if vine cover in fenced plots rises 15 points more than outside, add vine control before expanding.
>
> Your numbers may differ. What matters is that each is measurable, dated where relevant and tied to an action.

#### Misconception repair: "It worked there, so it will work here"

A precedent shows that an outcome is **possible under its conditions**. It does not guarantee the same outcome under yours.

| Condition to compare | Why it can change the result |
| --- | --- |
| Nutrient supply | Determines which lake states can persist |
| Size and depth | Affect whether rooted plants get light |
| Connections | Let removed animals return |
| Other species present | Create different indirect effects |
| Starting state | On a hysteretic curve, history matters |

Reversing a pressure also need not retrace the original path. Restoring the old inflow, grazer number or temperature may leave the ecosystem in its new state.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Two lakes receive the same fish removal. One stays clear and one turns cloudy again. Explain how this can happen, and why a before-and-after photo of the clear lake cannot prove the removal caused the change.

> [!check]- Answer & Why  
> The removal is the same, but the conditions differ. A lake with low phosphorus inflow can have a resilient clear state. A lake with inflow near or above the upper threshold has a fragile clear state or cannot hold one, especially if fish can return.
>
> A before-and-after photo lacks a **control**. Weather or a wider change could have cleared the water anyway. It also shows too little time to reveal a rebound.

> [!question] 2. Audit an unseen plan  
> A constructed case: sea urchins have grazed a 200-hectare reef bare. Seaweed forest disappeared when urchins exceeded 10 per m², but studies suggest a bare reef recovers only below about 1 per m².
>
> The plan culls one 2-hectare patch from 16 to 4 per m², citing a successful cull elsewhere. It predicts that by month 12, seaweed cover will rise at least 25 percentage points more than at a control patch. Its trigger is to stop expansion if the gain is below 10 points.
>
> At month 12, cover rose from 5% to 20% in the culled patch and from 5% to 14% at the control.
>
> Give a verdict (supported, overstated or unverifiable), apply the trigger and specify a revision.

> [!check]- Answer & Why  
> **Recovery:** the cull removes 75% of urchins, but 4 per m² is still above the recovery threshold of 1. The reef started bare, so entering the gap between 1 and 10 is not expected to restore the forest. Here the cull changes the pressure itself, whereas fish removal at Lake Dalisay pushed the state while phosphorus inflow stayed the same.
>
> **Reach:** the patch is 1% of the barren area. Urchins can crawl in across its edges, and young ones can drift in from elsewhere.
>
> **Cascade:** find out what used to control urchins. If their predators are still missing, numbers may rebound.
>
> **Result:** $(20-5)-(14-5)=15-9=6$ points. This is below both the predicted 25 and the trigger of 10, so **stop expansion**.
>
> **Verdict:** the claim of recovery is **overstated**. A small gain may be real, but one treated patch and one control leave that uncertain.
>
> **Revision:** write a new prediction before acting again. Test culling to below 1 per m², use several treated and control patches, count returning urchins at the edges and middle, and set triggers for both seaweed gain and urchin rebound.

### Retention Anchors

**Core primitives**

- **Prediction:** what will change, where, by how much and by when.
- **Control:** what happens without the intervention.
- **Trigger:** what result makes you stop or revise.

**Causal edges**

- Remove or add a species → direct effects → indirect effects.
- Continuing pressure or a returning population → possible reversal.
- Treated change − control change → estimated impact.

**Boundary conditions**

- A precedent transfers only as far as the important conditions match.
- Controls must be comparable and unaffected by the treatment. Even then, a single pair gives weak evidence.
- Short monitoring can miss delayed rebounds.
- Thresholds are usually uncertain estimates, so avoid treating them as sharp safe lines.
- A restoration that also claims carbon removal needs a separate check of the counterfactual, leakage and durability.

**One sentence to keep:** before acting, write down what success looks like, what you will compare it with and what will make you change course.
