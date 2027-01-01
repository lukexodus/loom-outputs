## Control Sites and the BACI Design

### Advance Organizer

**Goal.** By the end, you can plan a before-and-after study for an unfamiliar building project and calculate the project's estimated effect from a table of measurements.

**Refresher (ch06.it01).** When you dissected a study claiming "no impact", the key problems to look for were that a before–after change can have other causes, and that there may be no comparison site.

**When to use this procedure.** Use it when something will be built or changed at a known place (a pier, road, farm or floodlight), you can measure **before** it happens, and you want to know what **it** did.

**Running example.** A city will build a pier beside a **seagrass meadow** (flowering plants that grow underwater like a lawn). You count **shoots** (single upright tufts of leaves) inside 1 m² frames placed on the seabed.

> [!question] Entry Prediction
>
| Meadow | Before the pier | After the pier |
| --- | --- | --- |
| Beside the pier | 80 shoots/m² | 50 shoots/m² |
| Another meadow, far from the pier | 90 shoots/m² | 75 shoots/m² |
>
> Ana says, "The pier removed 30." Ben says, "The meadows now differ by 25, so the pier removed 25." What is your estimate, and what did Ana and Ben each miss?

> [!check]- Answer & Why  
> A defensible estimate is **15 shoots/m²** of loss, provided the far meadow is a fair comparison.
>
> - **Ana** counted the whole drop (80 → 50). The far meadow also fell by 15 without any pier, so something else was happening.
> - **Ben** compared the meadows only afterwards. They already differed by 10 before the pier (90 vs. 80).
>
> The pier explains only the **extra** drop: 30 − 15 = 15.

### Conceptual Why + Worked Example

#### The idea: borrow a second world

In *Two Worlds, One Forest* (ch04.it01), net effect was the difference between the world with a project and the world without it. You can never observe the pier site without its pier once the pier is built. So you find a stand-in.

A **matched control site** is a comparison place chosen so that its change shows what would probably have happened at the project site without the project. The project site is usually called the **impact site**.

| Test for a control | Question to ask | Seagrass example |
| --- | --- | --- |
| Same kind of place | Would it respond to events in the same way? | Same depth, same sandy bottom, same seagrass type |
| Same outside forces | Does it get the same heat, storms and river water? | Same stretch of coast |
| Out of the project's reach | Can the project affect it, directly or by moving people or animals there? | Pier silt (stirred-up fine mud that blocks light) never arrives |
| Moved together before | Did the two sites rise and fall together before construction? | The gap between them stayed about the same |

The two sites do **not** need equal values. They need to **change alike**.

#### Misconception: "Any nearby untouched area makes a valid control"

"Nearby" helps two places share weather, but too near lets the project reach them. "Untouched" means nobody built there, which says nothing about whether the place behaves like yours.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![Coastal map showing a pier, its drifting silt, the impact meadow, and three candidate controls, of which only the distant shallow one is suitable.](Attachments/ch06_it02_v1.webp)
*A is within the pier's reach, B behaves differently, and C is the fair stand-in.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

Suppose the pier's true effect is −15 and the background change in shallow water is −15, so the impact site changes by −30. Here is what each candidate from the picture would tell you:

| Control | What happens there | Its change | Estimated pier effect |
| --- | --- | --- | --- |
| A: too close | Background −15, plus some silt −10 | −25 | −30 − (−25) = **−5** (harm mostly hidden) |
| B: deeper | Barely feels the shallow-water heating | −2 | −30 − (−2) = **−28** (harm exaggerated) |
| C: matched | Background only | −15 | −30 − (−15) = **−15** (correct) |

In a real study you don't know the true answer in advance. That is why you apply the four tests before trusting the number.

#### The design: Before–After–Control–Impact (BACI)

**BACI** means measuring both places at both times. "Before/After" says **when**, and "Control/Impact" says **where**.

|  | Before | After |
| --- | --- | --- |
| **Impact site** | $I_B$ | $I_A$ |
| **Control site** | $C_B$ | $C_A$ |

#### Why subtracting works

```mermaid
flowchart LR
  B["Background causes<br/>(hot year, storms)"] --> I["Change at impact site"]
  B --> C["Change at control site"]
  D["Development"] --> I
  D -. "must not reach" .-> C
  I --> S["Impact-site change<br/>minus control change"]
  C --> S
  S --> E["Estimated development effect"]
```

Write each site's change as the sum of its causes:

$$
I_A - I_B = \text{background change} + \text{development effect}
$$

$$
C_A - C_B = \text{background change}
$$

Subtract the second line from the first, and the background change cancels:

$$
\boxed{\text{Impact} = (I_A - I_B) - (C_A - C_B)}
$$

In words: **impact = change at site − change at control**. The cancellation is only fair if both sites would have received the **same background change**. The formula cannot create that condition. Your choice of control has to.

#### Worked example: the full pier study

**Plan.** Measure the impact meadow and matched meadow C on the same days, three times before and three times after construction, in the same seasons. Each value below is the average of several frames.

| Visit | Impact | Control | Impact − Control |
| --- | --- | --- | --- |
| Before 1 | 82 | 93 | −11 |
| Before 2 | 76 | 86 | −10 |
| Before 3 | 82 | 91 | −9 |
| After 1 | 53 | 79 | −26 |
| After 2 | 46 | 70 | −24 |
| After 3 | 51 | 76 | −25 |

**Step 1: Check the match, using before visits only.** Both meadows dip on visit 2 and recover on visit 3. The gap stays between −11 and −9. *Why:* this is evidence that they respond alike.

**Step 2: Average each of the four boxes.** *Why:* one visit can be unusually high or low.

|  | Before | After | Change |
| --- | --- | --- | --- |
| Impact | (82+76+82) ÷ 3 = 80 | (53+46+51) ÷ 3 = 50 | −30 |
| Control | (93+86+91) ÷ 3 = 90 | (79+70+76) ÷ 3 = 75 | −15 |

**Step 3: Subtract the changes.** $(-30) - (-15) = -15$ shoots/m². *Why:* this removes the decline both meadows shared.

**Step 4: Cross-check with the gap.** The average gap went from −10 to −25, a change of −15. *Why:* BACI is the **change in the gap**, so both routes must agree.

**Step 5: Put it in context.** Without the pier, you would expect the impact meadow at $80 + (-15) = 65$. It is at 50, which is $15 \div 65 \approx 23\%$ below expected. The gap moved by 15, while it wobbled by only about 2 within each period.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 360" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
 <title>Pier BACI time series (svg_diagram)</title>  
 <desc>Impact and control seagrass counts over six visits, with the expected impact-site values without the pier shown as a dashed line.</desc>  
 <line x1="60" y1="320" x2="530" y2="320" stroke="currentColor" />  
 <line x1="60" y1="35" x2="60" y2="320" stroke="currentColor" />  
 <g fill="currentColor" text-anchor="end">  
 <text x="52" y="284">40</text>  
 <text x="52" y="204">60</text>  
 <text x="52" y="124">80</text>  
 <text x="52" y="44">100</text>  
 </g>  
 <g fill="currentColor" text-anchor="middle">  
 <text x="100" y="340">B1</text>  
 <text x="170" y="340">B2</text>  
 <text x="240" y="340">B3</text>  
 <text x="370" y="340">A1</text>  
 <text x="440" y="340">A2</text>  
 <text x="510" y="340">A3</text>  
 <text x="305" y="340">pier built</text>  
 </g>  
 <line x1="305" y1="35" x2="305" y2="320" stroke="currentColor" stroke-dasharray="3 5" />  
 <polyline points="100,68 170,96 240,76 370,124 440,160 510,136" fill="none" stroke="`#2a9d8f`" stroke-width="3" />  
 <polyline points="100,112 170,136 240,112 370,228 440,256 510,236" fill="none" stroke="`#e76f51`" stroke-width="3" />  
 <polyline points="240,112 370,164 440,200 510,176" fill="none" stroke="`#e76f51`" stroke-width="2" stroke-dasharray="7 5" />  
 <path d="M540 180 H550 V240 H540" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <g fill="currentColor">  
 <text x="556" y="184">expected 65</text>  
 <text x="556" y="214">impact −15</text>  
 <text x="556" y="244">observed 50</text>  
 <text x="70" y="20">shoots per m²</text>  
 </g>  
 <line x1="190" y1="16" x2="215" y2="16" stroke="`#2a9d8f`" stroke-width="3" />  
 <text x="221" y="20" fill="currentColor">control</text>  
 <line x1="300" y1="16" x2="325" y2="16" stroke="`#e76f51`" stroke-width="3" />  
 <text x="331" y="20" fill="currentColor">impact</text>  
 <line x1="410" y1="16" x2="435" y2="16" stroke="`#e76f51`" stroke-width="2" stroke-dasharray="7 5" />  
 <text x="441" y="20" fill="currentColor">impact without pier (estimate)</text>  
</svg>

### Faded Example

A new road will run beside a wetland. The question is whether it affects frogs, measured as **calls counted per night** on a fixed listening schedule.

**Step 1 (done for you): choose the control.** A marsh 3 km away has similar depth and plants and the same rainfall. Road noise, lights and runoff (water washing off the pavement) do not reach it.

| Visit | Road wetland | Control marsh |
| --- | --- | --- |
| Before 1 | 38 | 47 |
| Before 2 | 42 | 53 |
| After 1 | 39 | 60 |
| After 2 | 41 | 64 |

The road builder reports: "Frog calls averaged 40 before and 40 after. No impact."

> [!question] Faded Step A: check and average
>
> 1. Gap (road − control) on each before visit: ____ and ____
> 2. Road wetland average: before = 40, after = 40
> 3. Control average: before = ____, after = ____

> [!check]- Answer & Why
>
> 1. Gaps are **−9** and **−11**. They are fairly close, so the sites tracked each other, although two visits give only weak evidence.
> 2. Control: before = (47+53) ÷ 2 = **50**; after = (60+64) ÷ 2 = **62**.
>
> The control rose by a lot, perhaps because the frogs had a good rainy season.

> [!question] Faded Step B: estimate and judge  
> 4. Impact = (____ − ____) − (____ − ____) = ____  
> 5. Expected road-wetland average without the road: ____  
> 6. In one sentence, is "no impact" supported?

> [!check]- Answer & Why  
> 4. (40 − 40) − (62 − 50) = **−12 calls per night**.  
> 5. 40 + 12 = **52**.  
> 6. **No.** The road wetland stayed flat when it would have been expected to rise, leaving it about 23% (12 ÷ 52) below expectation.
>
> **Why this matters:** an unchanged number can hide harm. "No change" and "no impact" are different claims.

### Boundary Conditions & Failure Modes

| What goes wrong | Effect on the estimate | What to do |
| --- | --- | --- |
| Project reaches the control (silt, noise, displaced animals or people) | Contaminates the "without" world and can hide or exaggerate the effect | Move the control; check for activity-shifting leakage |
| Something else hits only one site (a disease, a boat anchoring) | It gets counted as the project's effect | Keep a site log and weigh competing explanations |
| Gap was already drifting before construction | The cancellation assumption is doubtful | Find a better control, or report that the effect is unclear |
| No before measurements | BACI cannot be calculated | State the limit; an after-only gap may be old |
| Very few visits | Ordinary ups and downs can look like an effect | Visit more often and compare the spread of the gaps |
| Effect arrives slowly | An early "after" visit misses it | Keep measuring, since responses can be delayed |
| Only one control | That site's own quirks steer the answer | Use several matched controls when possible |

#### A trap: sites of very different size

Suppose the impact site has 80 animals, the control has 200, and a bad year cuts **both by 25%** with no project effect at all.

- Changes in counts: −20 and −50.
- BACI on counts: −20 − (−50) = **+30**, a "benefit" created from nothing.
- Percent changes: −25% and −25%, a difference of **0**.

If background causes act **proportionally** (by a percentage), compare percent changes or choose sites of similar size. Decide which comparison you will use **before** seeing the after data.

A BACI number is evidence about cause, not automatic proof. Its strength depends on the match.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem: fish cages  
> Floating fish cages will be installed in a bay. Food waste may sink and affect **clams per m²**. Choose a control, estimate the impact, and explain what the rejected control would have told you.
>
> - **Site X:** 100 m from the cages, same depth and mud.
> - **Site Z:** 3 km away, same depth and mud; currents do not carry cage waste there.
>
| Visit | Impact | Site X | Site Z |
| --- | --- | --- | --- |
| Before 1 | 60 | 62 | 66 |
| Before 2 | 68 | 70 | 74 |
| After 1 | 40 | 44 | 64 |
| After 2 | 44 | 48 | 68 |

> [!check]- Answer & Why  
> **Choose Z.** It matches the habitat, is out of reach, and held a steady before gap of −6. X also tracked well beforehand (gap −2), but the cages can reach it. **Good before tracking does not make a reachable site valid.**
>
> Averages: impact 64 → 42 (change −22); Z 70 → 66 (change −4).
>
> **Impact = −22 − (−4) = −18 clams/m².** Expected without cages is 60, so the site is 30% below expectation.
>
> Using X (66 → 46, change −20) gives −22 − (−20) = **−2**. The likely reason is that waste reached X too, so subtracting it removed most of the effect along with the background change.

> [!question] 2. Transfer: design a plan for turtle beach lighting  
> A city will install bright floodlights along a beach where sea turtles nest. Construction is 14 months away.
>
> (a) Write a BACI plan: what to measure, where, when, and what to calculate.
>
> (b) Then use these averages, in nests per km per nesting season: lit beach 40 before and 24 after; dark beach 35 before and 28 after.

> [!check]- Answer & Why  
> **(a) A defensible plan**
>
> - **Measure:** nests per km per season. Also count the share of hatchlings (newly hatched turtles) that reach the sea, because artificial light can lead them the wrong way.
> - **Impact site:** the beach to be lit.
> - **Control:** an unlit beach with the same turtle species, similar sand and slope, and similar storms. Check at night that the floodlight glow will not reach it.
> - **When:** the same nesting months, with the same survey effort, over several seasons before and after.
> - **Calculate:** change at lit beach − change at dark beach.
>
> **(b)** (24 − 40) − (28 − 35) = −16 − (−7) = **−9 nests per km per season**. Expected without lights is 33, so this is about 27% fewer.
>
> **Two weaknesses to report**
>
> - Turtles that avoid the lights might nest on the dark beach instead. That would raise the control and make the estimated loss at the lit beach larger than the true total loss of nests. Prefer a control they are unlikely to move to, and track tagged turtles if possible.
> - Nest numbers can swing widely between years, and 14 months may allow only one season before construction. Look for comparable past records or ask to delay the lights.

> [!question] 3. Transfer: a carbon-offset claim  
> A forest protection project claims its 1,000 ha saved 28 t of carbon per hectare. Values are carbon per hectare before → after:
>
> - Project forest: 150 → 148
> - Developer's comparison area, beside a new highway where logging surged: 150 → 120
> - A forest matching the four tests: 146 → 140
>
> Recalculate the effect in t CO₂ and give a verdict.

> [!check]- Answer & Why  
> The developer's figure is −2 − (−30) = +28 t C/ha. The highway forest faced a pressure that the project forest did not share, so it is a poor stand-in.
>
> With the matched forest: −2 − (−6) = **+4 t C/ha**. Over 1,000 ha that is 4,000 t C, and $4{,}000 \times \tfrac{44}{12} \approx 14{,}700$ t CO₂, compared with about 102,700 t CO₂ claimed.
>
> **Verdict: overstated**, by about 7 times. The 4 t C/ha is **avoided emission**, not removal, because the project forest still lost carbon. **Evidence request:** repeated before measurements for both forests, to show that they moved together, and checks that logging did not shift into the comparison forest.

### Retention Anchors

**Decision triggers**

- "It dropped after we built it" → ask what a matched control did.
- "It's lower than the site next door" → ask what the gap was before.
- "Nothing changed, so no impact" → ask whether it **should** have changed.
- "We used a nearby untouched area" → run the four tests.

**Invariants**

- Impact = change at site − change at control.
- Equivalently, it is the change in the gap between them.
- A control need not have the same value, but it must be expected to change the same way.

**Common error traps**

| Trap | Repair |
| --- | --- |
| Subtracting only the after values | Use all four boxes |
| Losing a minus sign | Write each change as after − before, in brackets |
| Picking the control after seeing results | Fix the control and the calculation before the after data |
| Treating "nearby" as "matched" | Check habitat, shared forces, reach and before tracking |
| Treating the BACI number as certain | Report the match quality, spread and competing explanations |
