## Three Shapes of Recovery

### Advance Organizer

An **environmental impact assessment** (a report that predicts what a project will do to nature) says:

> "Dredging will cloud the bay and kill some seagrass. The effect is temporary: once work stops, the meadow will return."

That last sentence is a prediction about the **return path**, and it is often made without evidence.

In *The Lake That Would Not Clear*, you met a system that stayed damaged after the pressure was reduced. In *Code a Tipping Point, Then Try to Walk It Back*, your stress sweep flipped the system at one value going up and flipped it back only at a lower value coming down. Here you use real and worked records to decide **which kind of return to expect before anyone promises restoration**.

> [!question] Entry Prediction  
> A lake was clear. Phosphorus (a nutrient that feeds algae) entering it rose to 10 tonnes a year, and the water turned murky. Managers cut the input to 3 tonnes a year. The lake was known to stay clear at 3 tonnes in the past.
>
> Will it clear again? Commit to **yes**, **no**, or **can't tell**, and name the one fact you would want.

> [!check]- Answer & Why  
> **Can't tell.** The history shows that 3 tonnes was compatible with a clear lake *before* the damage. It does not show that 3 tonnes is enough *after* it. The key fact is whether the murky lake now does something that keeps itself murky, such as releasing old phosphorus from its bottom mud.

---

### Intuition to Formalism

#### Step 1: Two lakes, two balance sheets

Both lakes below are simplified teaching models, not measurements. In each:

- About half the phosphorus in the water washes out each year, so the residence time is 2 years.
- The water is murky when the stock is **above 10 tonnes** and clear when below.
- External input is cut from 10 to 3 tonnes a year.

The difference is in the mud:

- **Lake A:** the bottom mud releases nothing.
- **Lake B:** while murky, it releases 4 tonnes a year. Its underwater plants have died, so waves and bottom-feeding fish stir the mud. Losing the plants also removes cover for hunting fish such as pike. Small fish then multiply and eat the water fleas that graze algae, which is a trophic cascade.

The yearly update is:

$$
\text{new stock} = \text{old stock} + \text{external input} + \text{mud release} - \tfrac{1}{2}\times\text{old stock}
$$

#### Step 2: Worked example

| Years after the cut | 0 | 1 | 2 | 3 | 5 | Settles at |
| --- | --- | --- | --- | --- | --- | --- |
| Lake A stock (t) | 20 | 13 | **9.5** | 7.8 | 6.4 | 6 |
| Lake B stock (t) | 28 | 21 | 17.5 | 15.8 | 14.4 | 14 |

1. **Find each starting stock.** A stock stops changing when inflow equals outflow, so stock = total inflow × 2. Lake A starts at 10 × 2 = 20. Lake B starts at (10 + 4) × 2 = 28.
2. **Find where each is heading.** Lake A: 3 × 2 = 6. Lake B: (3 + 4) × 2 = 14.
3. **Compare with the boundary of 10.** Lake A crosses it in year 2 and clears. Lake B never crosses it.
4. **Read the slope.** Lake B improves quickly at first, then levels off. The early fall looks encouraging, but it is heading to the wrong place.

#### Step 3: Walk Lake B back

Managers now cut Lake B's external input to 0.5. The murky lake heads toward (0.5 + 4) × 2 = 9, which is below 10. In the third year it crosses the boundary, plants regrow, and the mud release stops.

Then the input is allowed back up to **3**. The stock settles at 3 × 2 = 6, and the lake **stays clear**.

So at the same input of 3 tonnes, Lake B can be murky or clear. **Its history decides which.**

> [!question] Faded Example: Lake C  
> Same rules, but murky Lake C's mud releases **6** tonnes a year. Managers cut external input all the way to **0**.
>
> 1. Where does the stock settle?
> 2. Does the lake clear?
> 3. What would have to change?

> [!check]- Answer & Why
>
> 1. (0 + 6) × 2 = **12 tonnes**.
> 2. **No.** 12 is still above 10.
> 3. The mud release itself must be reduced, for example by removing or sealing the mud. Cutting inputs cannot work while the release alone holds the stock above the boundary. If the mud's phosphorus store eventually runs down, recovery could follow, but that might take far longer than the plan allows.

#### Step 4: See the three shapes

These graphs plot the lake's **state against the stress on it**, not against time.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 270" role="img" aria-label="Three shapes of recovery (svg_diagram): proportional return retraces the outward path, hysteretic return forms a loop, irreversible return stays murky even at zero stress">  
<title>Three shapes of recovery (svg_diagram)</title>  
<rect width="720" height="270" fill="`#ffffff`" />  
<g stroke="`#334155`" stroke-width="1.5" fill="none">  
<path d="M40 45V200H225" /><path d="M280 45V200H465" /><path d="M520 45V200H705" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="`#0f172a`" text-anchor="middle">  
<text x="132" y="28" font-weight="bold">Proportional</text>  
<text x="372" y="28" font-weight="bold">Hysteretic</text>  
<text x="612" y="28" font-weight="bold">Irreversible (this lever)</text>  
<text x="132" y="236">stress →</text><text x="372" y="236">stress →</text><text x="612" y="236">stress →</text>  
<text x="18" y="125" transform="rotate(-90 18 125)">murkiness →</text>  
<text x="310" y="217">back</text><text x="420" y="217">flip</text>  
<text x="535" y="217">zero</text>  
<text x="575" y="85">still murky</text>  
</g>  
<g fill="none" stroke="`#c2410c`" stroke-width="3">  
<path d="M45 186L210 62" marker-end="url(#o)" />  
<path d="M282 186L420 170V80L455 70" marker-end="url(#o)" />  
<path d="M522 186L640 170V80L690 68" marker-end="url(#o)" />  
</g>  
<g fill="none" stroke="`#1d4ed8`" stroke-width="3" stroke-dasharray="7 5">  
<path d="M217 68L52 192" marker-end="url(#b)" />  
<path d="M455 70L310 98V183L284 189" marker-end="url(#b)" />  
<path d="M690 68L524 104" marker-end="url(#b)" />  
</g>  
<g font-family="sans-serif" font-size="12">  
<path d="M250 255H285" stroke="`#c2410c`" stroke-width="3" /><text x="292" y="259" fill="`#0f172a`">stress rising</text>  
<path d="M400 255H435" stroke="`#1d4ed8`" stroke-width="3" stroke-dasharray="7 5" /><text x="442" y="259" fill="`#0f172a`">stress falling</text>  
</g>  
</svg>

#### Step 5: The general rule

In the lake model, let $r$ be the mud release while murky. With a residence time of 2 years and a boundary of 10 tonnes:

- A clear lake turns murky when input exceeds $10/2 = 5$.
- A murky lake clears only when input falls below $5 - r$.
- The **hysteresis gap** is therefore $r$.

| Mud release $r$ | Shape | Meaning beyond this model |
| --- | --- | --- |
| $r = 0$ | **Proportional (near-linear) recovery** | As stress comes down, the state roughly retraces its outward path, possibly with a delay. It need not be a perfectly straight line. |
| $0 < r < 5$ | **Hysteretic recovery** | Stress must be pushed well below the level that caused the flip. The return follows a different path. |
| $r \ge 5$ | No input cut works | A candidate for **irreversibility on human timescales**. |

**Irreversibility on human timescales** means that no feasible action restores the system within the period the decision covers, such as a few decades or a lifetime. It does not have to mean "never". To claim it, you must consider other actions besides the one that failed. Lake C is irreversible by input cuts, but mud removal might still work.

---

### First-Principles Mechanism & Misconceptions

#### Why the shapes differ

A damaged state can persist for two different reasons:

- **A stock is still draining.** This is delay. The destination is unchanged, but getting there takes time.
- **A self-maintaining feedback has switched on.** The destination itself has changed, because the damaged system creates conditions that sustain the damage.

**Slow is not the same as stuck.** Suppose a lake's residence time is 20 years and it has no mud release. Each year it sheds only 1/20 of its excess phosphorus. After 5 years, $(19/20)^5 \approx 0.77$, so about three quarters of the excess remains. It looks stuck, but it is behaving proportionally.

**Levelling off above the target does not prove hysteresis either.** A proportional system also levels off above the target if the stress was not cut enough. The test is to compare the state now with the state **at the same stress level on the way out**.

#### Misconception: "Given enough time, everything comes back"

> [!question] Predict  
> Lake B stays at an input of 3 tonnes for 500 years, and nothing else changes. Is it clear at the end?

> [!check]- Answer & Why  
> **Refute:** No. Its stock settles at 14 within about a decade and stays there. Waiting adds no new process to remove the extra 4 tonnes of mud release.
>
> **Repair:** Time completes a delay. It does not by itself break a feedback. Recovery needs the stress pushed far enough, the feedback weakened, or some other change in conditions. In real lakes the mud store can run down, so "stuck in the model" must be checked against how long that store lasts.

#### Two related traps

- **One good year is not recovery.** A single clear summer, like a single cool week, is one observation. Weather is not climate, and one season is not a new long-run state. Look for a lasting change in the average and spread over many years.
- **A restoration credit is not guaranteed removal.** A carbon offset that assumes a damaged ecosystem will regrow is relying on *promised* carbon. If recovery is hysteretic, the promised carbon may never appear. Even measured regrowth can later be reversed.

#### How to judge a real record

```mermaid
flowchart TD
    A{Has the stress actually fallen and stayed down?}
    A -- No --> N[Recovery shape cannot be tested yet]
    A -- Yes --> B{Has there been enough time for the stocks to drain?}
    B -- No --> U[Undetermined: compare with the expected slow path]
    B -- Yes --> C{Does the state match the outward record at this stress level?}
    C -- Yes --> P[Proportional]
    C -- No --> D{Did a deeper push or extra action restore it, and did it hold?}
    D -- Yes --> H[Hysteretic]
    D -- Not tried --> Q[Possibly hysteretic or worse: unresolved]
    D -- Tried and failed --> I{Any feasible option left within the planning period?}
    I -- Yes --> Q
    I -- No --> R[Irreversible on human timescales]
```

"Enough time" can be estimated for a simple stock: after about three residence times, only around 5% or less of the old excess should remain. Living populations may need several generations, which is harder to predict.

---

### Contrasting Cases

#### Lake Washington: close to proportional

Sewage discharge into this deep lake near Seattle was diverted between 1963 and 1968, and the water cleared within about a decade. A well-known lake management study uses it as its example of a reversible lake, one that returns when phosphorus input is reduced. [academia](https://www.academia.edu/51458063/Management_of_Eutrophication_for_Lakes_Subject_to_Potentially_Irreversible_Change)

#### Lake Veluwe, Netherlands: hysteretic

This shallow lake was followed for decades. Its record shows hysteresis between alternative states, and the authors argue that keeping it clear depends heavily on a few key species. These include bottom-growing algae called charophytes and filter-feeding mussels. Recovery was helped by actions beyond cutting nutrients, including flushing the lake and removing bottom-feeding fish. [link.springer.com](https://link.springer.com/article/10.1007/s10021-006-9002-y)

#### Jamaican coral reefs: partial, local, and fragile

In the 1970s, coral covered 40% to 70% of the reef surface and large seaweeds usually under 10%. After a hurricane and then a mass die-off of a grazing sea urchin, seaweed cover exceeded coral cover by 1984. Heavy fishing had already removed many grazing fish. [onlinelibrary.wiley.com](https://esajournals.onlinelibrary.wiley.com/doi/10.1890/08-1781.1)[sampr](https://www.sampr.org/wp-content/uploads/2024/01/Non-random-Timing-of-Ecological-Shifts-on-Caribbean-Coral-Reefs-Suggests-Regional-Causes-of-Change.pdf)

This cascade partly ran in reverse at some places. Urchins returned patchily from the late 1990s, and at one site coral cover doubled over nine years to about 54%, while seaweed fell from 45% to 6%. A later study reported that this rapid reversal collapsed after a 2005 bleaching event (heat stress that makes corals lose the algae living inside them). [Viewpoint Is Jamaica a good model for understanding Caribbean coral reef +2](https://citeseerx.ist.psu.edu/document?doi=3f0d77d0a01e81a5009fe2d06d00c26f5eb325b2&repid=rep1&type=pdf)

**Verdict:** reversal is possible locally. A promise of lasting, reef-wide return is not supported by this evidence.

#### Northern cod, Canada: slow, and the yardstick moved

Fishing was largely banned in 1992 after the population collapsed. The ban was lifted in 2024 after the official status changed under a revised assessment method and reference line (the population size counted as critically low). Under that revision, the stock is judged to have been above the critical zone since 2016. [waves-vagues.dfo-mpo.gc.ca](https://waves-vagues.dfo-mpo.gc.ca/library-bibliotheque/4133775x.pdf)[publications](https://publications.gc.ca/collections/collection_2026/mpo-dfo/fs70-5/Fs70-5-2026-026-eng.pdf)

This is not a simple success story. Breeding-adult weight was roughly flat from 2016 to 2024, then rose in 2025. The 2024 assessment pointed to the collapse of capelin, a key prey fish, and continued low productivity as brakes on recovery. The revised yardstick has also been challenged by conservationists. [NAFO Divisions 2J3KL Northern Cod (Gadus morhua) Stock Assessment to 2026 +2](https://waves-vagues.dfo-mpo.gc.ca/library-bibliotheque/4133775x.pdf)

**Verdict:** partial recovery after decades. The record does not cleanly separate hysteresis from changed food supply. Always check whether the *system* changed or the *benchmark* did.

#### Side by side

| Case | Stress reduced? | Did the state return? | Call |
| --- | --- | --- | --- |
| Lake Washington | Yes | Yes, within about a decade | Near-proportional |
| Lake Veluwe | Yes | Slowly, on a different path | Hysteretic |
| Jamaican reefs | Only partly, with new shocks | At some sites, temporarily | Unresolved |
| Northern cod | Yes, mostly | Partly, over decades | Unresolved |
| **Non-example:** a bay where dredging continues and seagrass is still absent | **No** | Not yet testable | **No recovery shape can be assigned** |

---

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can one nutrient input give a clear lake in one decade and a murky lake in another? Why does waiting not necessarily fix it?

> [!check]- Answer & Why  
> The lake's own state changes its balance sheet. A murky lake adds phosphorus from its mud, partly because it has lost the plants that held the mud down. A clear lake does not. The same external input therefore gives different total inflows, so there are two stable states. Waiting drains any temporary excess but leaves the feedback running.

> [!question] 2. Which shape?  
> "Murkiness" was 20 before damage and 80 afterward. In all three lakes, input has been returned to its pre-damage level. Assume murkiness tracks a phosphorus stock.
>
> - **X:** residence time 1 year. Murkiness at years 0, 2, 4, 8 is 80, 35, 24, 20.
> - **Y:** residence time 1 year. Murkiness stays near 73 from year 3 to year 10. A much deeper input cut then brings it to 18, and it stays near 20 when input returns to the pre-damage level.
> - **Z:** residence time 30 years. Murkiness at years 0 to 4 is 80, 78, 76, 74, 72.

> [!check]- Answer & Why
>
> - **X is proportional.** It returns to its old value at the old stress level.
> - **Y is hysteretic.** It stayed damaged through many residence times, needed a deeper cut, and then held clear at the original input.
> - **Z is undetermined, and consistent with slow proportional recovery.** The excess is $80 - 20 = 60$. After 4 years a simple draining stock keeps $(29/30)^4 \approx 0.87$ of it, giving about $20 + 52 = 72$. That matches the record. A short record cannot rule out later levelling off.

> [!question] 3. Novel transfer  
> A port developer claims: "Seagrass lost to dredging will return once work ends, so we can sell carbon credits for its regrowth, and there is no net loss."
>
> In a similar bay nearby, dredging ended 8 years ago. Seagrass cover is 5%, down from 60%. The bare mud is still stirred by waves, and the water stays cloudy.
>
> Give a verdict (supported, overstated, or unverifiable), the likely recovery shape, and two pieces of evidence you would request.

> [!check]- Answer & Why  
> **Overstated.** The claim treats proportional recovery as certain, while the nearby bay shows that it may fail. Bare mud causes cloudy water, cloudy water starves seagrass of light, and missing seagrass leaves the mud bare. This is a plausible self-maintaining feedback, so suspect **hysteresis**. Eight years does not by itself establish irreversibility, and one comparison bay does not prove what will happen at this site.
>
> Useful requests include:
>
> - Long-term light and seagrass records from dredged sites and matched undisturbed sites, such as a Before–After–Control–Impact design.
> - Evidence that replanting or mud stabilising has restored meadows in similar conditions and that they persisted.
> - Measured carbon stores, including what may be lost from disturbed mud.
> - A plan for failure, such as credits issued only after measured regrowth and a buffer reserve.

> [!question] 4. Spiral link: slope and trend  
> After an input cut, lake phosphorus concentration (in µg/L, micrograms per litre) is 100, 70, 55, 50, 49 at years 0, 2, 4, 6, 8. The target is 30. Calculate the slope for each interval. What may you conclude?

> [!check]- Answer & Why  
> The slopes are **−15, −7.5, −2.5, −0.5 µg/L per year**. For example, $(70 - 100)/2 = -15$.
>
> The record is levelling off near 49, so there is no support for reaching 30 by waiting under current conditions. It **does not prove hysteresis**. The cut may simply have been too small. To tell them apart, find what the concentration was at this same input level before the damage. A value near 49 suggests proportional behaviour. A much lower value points to a changed return path.

---

### Retention Anchors

**Primitives**

- **Proportional recovery:** the return roughly retraces the outward path, perhaps with a delay.
- **Hysteretic recovery:** the return needs a deeper push and follows a different path.
- **Irreversible on human timescales:** no feasible action restores the system within the stated planning period.

**Causal edges**

- Large stock relative to outflow → delay.
- Self-maintaining feedback → different return path.
- Feedback too strong for one action to overcome → that action fails, so test other options.

**Refuted misconceptions**

- "Remove the stress and wait, and it will return." Test the return path.
- "It has not returned yet, so it cannot." Rule out delay first.
- "One good year means recovery." Look at the long-run record.
- "Promised regrowth means removed carbon." Count what is measured and what persists.
