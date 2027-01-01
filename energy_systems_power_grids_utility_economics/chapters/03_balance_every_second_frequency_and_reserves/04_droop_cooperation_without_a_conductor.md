## Droop: Cooperation Without a Conductor

### Advance Organizer

In this chapter, supply and demand must match every second, and frequency shows when they do not. The last unit showed that spinning mass **buys seconds** by giving up stored energy. That slows the fall in frequency but cannot replace a lost power station.

This unit answers the next question: **who adds the missing power during those seconds, and how much does each one add?**

Two quick refreshers:

- **Bathtub model:** a stock changes when inflow and outflow differ. Here the stock is the energy in the spinning machines, and frequency acts like the water level.
- **Inertia:** the stock drains to cover a shortfall, which gives other actions time to happen.

> [!question] Entry Prediction  
> A grid runs at its normal 50 Hz. Three generators of different sizes are running with room to produce more. A fourth suddenly disconnects, taking 84 MW with it. **Nobody phones anybody.** What happens over the next several seconds?
>
> - (a) Nothing changes until the control room sends instructions.
> - (b) The three add 28 MW each, and frequency returns to 50 Hz.
> - (c) They add unequal amounts, and frequency returns to 50 Hz.
> - (d) They add unequal amounts, and frequency holds somewhat below 50 Hz.

> [!check]- Answer & Why  
> **(d).** Each generator reacts to the frequency it measures itself. How strongly it reacts depends on its size and one setting, so the shares are unequal. The extra output lasts only while frequency stays below normal, so frequency cannot go all the way back through this action alone.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. The concrete event

Our grid has four stations. All figures are invented for teaching.

| Station | Type | Capacity | Output before | Spare room |
| --- | --- | --- | --- | --- |
| Alder | Hydro | 500 MW | 380 MW | 120 MW |
| Birch | Gas | 300 MW | 220 MW | 80 MW |
| Cedar | Gas | 200 MW | 140 MW | 60 MW |
| Dune | Gas | 100 MW | 84 MW | (about to disconnect) |

Demand is 824 MW, exactly matching total output. Then Dune disconnects. Power leaving the grid now exceeds power entering it by 84 MW, the spinning machines supply the difference from their stored energy, and frequency falls.

Each remaining station has a **governor**: a controller that watches the machine's speed and adjusts the water gate or fuel valve. Because the machines are locked in step, speed tells each governor the grid frequency. When frequency drops, the governor lets in more water or fuel.

This automatic, first-seconds change in output in reaction to frequency is called **primary frequency response**.

```mermaid
flowchart TB
    L["Dune disconnects: 84 MW lost"] --> G["Shortfall: more power out than in"]
    G --> F["Shared frequency falls"]
    F --> A["Alder's governor adds power"]
    F --> B["Birch's governor adds power"]
    F --> C["Cedar's governor adds power"]
    A --> S["Total extra power grows"]
    B --> S
    C --> S
    S -->|"shrinks the shortfall"| G
```

Notice what is missing: there are no arrows between Alder, Birch and Cedar, and there is no control room box. This is a **balancing feedback loop** in which the shared signal does the coordinating.

#### 2. The representation: each governor follows a straight line

The governor's instruction is simple: **for every hertz that frequency falls, add a fixed number of megawatts.** This is the **droop rule**.

The number comes from a setting called **droop**, written as a percentage. A 5% droop means that a frequency change of 5% of normal would move the unit's output by 100% of its capacity. On a 50 Hz grid, 5% is 2.5 Hz. The grid never needs to fall that far. The setting just fixes the steepness of the line.

Alder and Birch use 5% droop. Cedar uses 4%, so it reacts more strongly *for its size*.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Droop lines for three generators (svg_diagram)</title>  
<text x="80" y="24" font-size="14" font-weight="bold" fill="currentColor">Same frequency, different slopes (svg_diagram)</text>  
<line x1="80" y1="300" x2="530" y2="300" stroke="currentColor" />  
<line x1="80" y1="300" x2="80" y2="45" stroke="currentColor" />  
<g font-size="12" fill="currentColor">  
<text x="80" y="318" text-anchor="middle">50.0</text>  
<text x="226.7" y="318" text-anchor="middle">49.9</text>  
<text x="373.3" y="318" text-anchor="middle">49.8</text>  
<text x="520" y="318" text-anchor="middle">49.7</text>  
<text x="300" y="343" text-anchor="middle">Measured frequency in Hz (falling to the right)</text>  
<text x="70" y="304" text-anchor="end">0</text>  
<text x="70" y="224" text-anchor="end">20</text>  
<text x="70" y="144" text-anchor="end">40</text>  
<text x="70" y="64" text-anchor="end">60</text>  
<text x="24" y="180" text-anchor="middle" transform="rotate(-90 24 180)">Extra output (MW)</text>  
</g>  
<line x1="80" y1="300" x2="520" y2="60" stroke="`#2563eb`" stroke-width="3" />  
<line x1="80" y1="300" x2="520" y2="156" stroke="`#d97706`" stroke-width="3" stroke-dasharray="10 4" />  
<line x1="80" y1="300" x2="520" y2="180" stroke="`#059669`" stroke-width="3" stroke-dasharray="3 3" />  
<line x1="373.3" y1="300" x2="373.3" y2="90" stroke="currentColor" stroke-dasharray="5 5" />  
<circle cx="373.3" cy="140" r="5" fill="`#2563eb`" />  
<circle cx="373.3" cy="204" r="5" fill="`#d97706`" />  
<circle cx="373.3" cy="220" r="5" fill="`#059669`" />  
<g font-size="12" fill="currentColor">  
<text x="365" y="132" text-anchor="end">40 MW</text>  
<text x="365" y="198" text-anchor="end">24 MW</text>  
<text x="382" y="236">20 MW</text>  
<text x="527" y="64">Alder</text>  
<text x="527" y="160">Birch</text>  
<text x="527" y="186">Cedar</text>  
</g>  
</svg>

All three sit at the same horizontal position because they measure the same frequency. Only the steepness of their lines differs.

#### 3. Worked example: where does it settle?

Throughout, assume frequency starts at normal, demand stays fixed, and no unit runs out of spare room.

**Step 1. Turn each droop into megawatts per hertz.**  
*Why:* percentages of different-sized machines cannot be added, but MW per hertz can.

| Station | Frequency change for full capacity | Response strength |
| --- | --- | --- |
| Alder | 5% × 50 = 2.5 Hz | 500 ÷ 2.5 = **200 MW/Hz** |
| Birch | 5% × 50 = 2.5 Hz | 300 ÷ 2.5 = **120 MW/Hz** |
| Cedar | 4% × 50 = 2.0 Hz | 200 ÷ 2.0 = **100 MW/Hz** |

**Step 2. Add the strengths:** 200 + 120 + 100 = **420 MW/Hz**.  
*Why:* all three see the same drop, so for each hertz their additions stack.

**Step 3. Require the extra power to equal the lost power.**  
*Why:* while any shortfall remains, stored energy keeps draining and frequency keeps changing. It can hold steady only when power in equals power out.

$$
420 \times \text{drop} = 84 \quad\Rightarrow\quad \text{drop} = 0.2 \text{ Hz}
$$

Frequency settles at **49.8 Hz**.

**Step 4. Read off each share.**  
*Why:* each governor applies its own strength to that same drop.

Alder: 200 × 0.2 = **40 MW**. Birch: 120 × 0.2 = **24 MW**. Cedar: 100 × 0.2 = **20 MW**.

**Step 5. Check:** 40 + 24 + 20 = 84 MW ✓, and each share fits within that station's spare room ✓.

*We* did this calculation to predict the result. No governor knows that 84 MW was lost, or that Dune was the cause. This method predicts where frequency settles, not the path it takes on the way there.

#### 4. The abstract rule

Here $\Delta$ means "change in", $C$ is a unit's capacity, $R$ is its droop as a fraction, $f_0$ is normal frequency, and $k$ is its response strength.

$$
k = \frac{C}{R \times f_0} \qquad \Delta P = k \times \Delta f
$$

$$
\Delta f = \frac{\text{lost power}}{k_1 + k_2 + k_3 + \dots}
$$

$\Delta f$ is how far frequency settles from normal, and $\Delta P$ is one unit's change in output. **With equal droop settings, units share in proportion to capacity**, whatever each was producing beforehand.

> [!question] Faded Example  
> A **60 Hz** grid loses 170 MW. Three units have spare room: E (600 MW, 5% droop), F (300 MW, 5%) and G (300 MW, 4%).
>
> Step 1, done for E: 5% × 60 = 3 Hz, so $k_E$ = 600 ÷ 3 = 200 MW/Hz.
>
> Now find $k_F$ and $k_G$, the total, the settled frequency, and all three shares.

> [!check]- Answer & Why
>
> - $k_F$ = 300 ÷ 3 = 100 MW/Hz.
> - $k_G$ = 300 ÷ (4% × 60) = 300 ÷ 2.4 = 125 MW/Hz.
> - Total = 425 MW/Hz.
> - Drop = 170 ÷ 425 = 0.4 Hz, so frequency settles at **59.6 Hz**.
> - Shares: E 80 MW, F 40 MW, G 50 MW, which sum to 170 ✓.
>
> F and G are the same size, but G supplies more because its smaller droop gives a steeper line.

---

### First-Principles Mechanism & Misconceptions

#### Why it works

Frequency is already a report on the balance between supply and demand, and every machine can read it locally. So no message has to carry that information. The loop runs like this:

1. A shortfall makes frequency fall.
2. Falling frequency makes each governor add power.
3. Added power shrinks the shortfall, which slows the fall.
4. When the additions equal the loss, frequency stops changing.

Valves and water gates take time to move. Inertia covers that **delay**, typically over seconds to a few tens of seconds.

This arrangement is **decentralized control**: each unit acts on its own measurement using a rule agreed in advance, and the combined result balances the system. People still matter. They decide which units must respond, choose settings and schedule outputs *beforehand*. They are just not inside the first-seconds loop.

#### Boundary conditions

- **Spare room is required.** A unit already at full output cannot add more.
- **Not every source responds.** A solar or wind farm running at all the power currently available has nothing extra to give. An inverter-connected source can respond only if it is programmed to and has power in hand (or can reduce output when frequency rises).
- **Real grids are slightly messier.** Governors usually ignore very tiny wobbles. Some demand, such as certain motors, also eases as frequency falls, which helps a little. We set both effects to zero here.

> [!question] Check the boundary  
> Repeat the 84 MW loss, but Birch starts at 288 MW of its 300 MW. What does each station add, and where does frequency settle?

> [!check]- Answer & Why  
> Birch can add only **12 MW**, although its line asked for 24 MW. Alder and Cedar must cover 84 − 12 = 72 MW with 200 + 100 = 300 MW/Hz. The drop is 0.24 Hz, giving **49.76 Hz**. Alder adds 48 MW and Cedar adds 24 MW.
>
> The lower frequency is what draws the extra power from the other two.

#### Misconception 1: "The control room must command each generator first"

> [!question] Predict  
> The communication link from the control room to all three stations fails just before Dune disconnects. Governors are working. How do the shares change?

> [!check]- Answer & Why  
> **Refute:** they do not change. Alder still adds 40 MW, Birch 24 MW and Cedar 20 MW. The rule uses only locally measured frequency, so the failed link is not part of the loop.
>
> **Repair:** the control room sets up the rules in advance and manages what comes later. The frequency itself prompts the first response. Losing communications is still serious for other tasks.

#### Misconception 2: "Primary response restores normal frequency"

> [!question] Predict  
> Suppose the three stations have added their 84 MW and frequency then climbs back to exactly 50.0 Hz. Using the droop rule, how much extra would they now be producing?

> [!check]- Answer & Why  
> **Refute:** $\Delta f$ would be zero, so $\Delta P = k \times 0 = 0$. The extra 84 MW would vanish, the shortfall would return, and frequency would fall again. The supposed situation cannot hold.
>
> **Repair:** the leftover 0.2 Hz is what **keeps the extra power switched on**. Primary response stops the fall and rebalances power. Returning to 50 Hz requires a separate, later action that changes what the units are scheduled to produce.

**Why not tell every governor to "keep adding until you read exactly 50.00"?** Meters never agree perfectly. One unit might keep raising output while another, reading slightly high, keeps lowering it. The sloped line instead gives each unit one definite output for each frequency.

---

### Contrasting Cases

Both examples are on a 50 Hz grid and settle at 49.8 Hz.

|  | Case 1: sizes differ | Case 2: droops differ |
| --- | --- | --- |
| Units | 500 MW and 100 MW, both 5% | 300 MW at 4%, 300 MW at 6% |
| Loss | 48 MW | 50 MW |
| Strengths | 200 and 40 MW/Hz | 150 and 100 MW/Hz |
| Shares | 40 and 8 MW | 30 and 20 MW |
| Lesson | Bigger unit takes more | Smaller droop takes more |

These look similar but are **not** primary frequency response:

| Non-example | Why it differs |
| --- | --- |
| Spinning mass gives up energy as it slows | This is inertia. No controller changes the fuel or water supply, and the stored energy drains away. |
| An operator phones a plant to add 50 MW | The trigger is a central instruction, not a local frequency rule. |
| A solar farm holds its maximum available output as frequency falls | Its output does not rise in reaction to the frequency. |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> No generator knows how much power was lost. Why do their additions still end up matching it?

> [!check]- Answer & Why  
> While the additions are smaller than the loss, the shortfall drains stored energy and frequency keeps falling. A lower frequency makes each governor add more. This continues until additions equal the loss, and only then can frequency hold steady. The feedback loop does the "adding up".

> [!question] 2. Discrimination  
> Which of these are primary frequency response?
>
> 1. A heavy rotor releases energy as it slows.
> 2. A gas turbine's governor opens the fuel valve because its speed fell.
> 3. A battery raises output because its own controller measured low frequency.
> 4. A plant raises output after receiving a dispatcher's message.

> [!check]- Answer & Why  
> **2 and 3.** Both change power through a local frequency rule. A battery can follow one without any spinning parts. Item 1 is inertia, and item 4 is central instruction.

> [!question] 3. Transfer: a storage claim  
> A 50 Hz grid has 1,000 MW of gas units at 5% droop and an idle 100 MW battery, not full, at 1% droop. A factory disconnects, removing 90 MW of demand.
>
> - Where does frequency settle, and what does each resource do?
> - The battery seller says, "Per hertz, this equals a 500 MW gas unit at 5% droop." Is that right, and what does it leave out?

> [!check]- Answer & Why  
> Strengths are 1,000 ÷ 2.5 = 400 MW/Hz and 100 ÷ 0.5 = 200 MW/Hz. There is now a surplus, so frequency rises by 90 ÷ 600 = 0.15 Hz to **50.15 Hz**. Gas reduces output by **60 MW**, and the battery charges at **30 MW**.
>
> The claim is correct per hertz: 500 ÷ 2.5 = 200 MW/Hz. It leaves out limits. The idle battery reaches its 100 MW limit at a 0.5 Hz change, and it can keep charging or discharging only while it has storage room or stored energy (energy = power × time).

> [!question] 4. Transfer: a post-mortem sentence  
> "After the loss, frequency held at 49.8 Hz instead of returning to 50 Hz, which proves the governors failed." Evaluate it.

> [!check]- Answer & Why  
> The conclusion does not follow. Holding below normal is what a working droop rule does. To judge performance, compare each unit's measured extra output with $k \times 0.2$ Hz, allowing for spare room and settings.

> [!question] 5. Spiral link: independent parts and partial failure  
> In the original 84 MW loss, Alder's governor is broken and its output stays fixed. Does primary response collapse? Calculate the result.

> [!check]- Answer & Why  
> No. Birch and Cedar give 220 MW/Hz, so the drop is 84 ÷ 220 ≈ 0.38 Hz and frequency settles near **49.62 Hz**. Birch adds about 46 MW and Cedar about 38 MW, both within their spare room.
>
> Independent responders provide **redundancy**: one failure weakens the response without removing it. In bathtub terms, power in and out balance again, but at a lower level.

---

### Retention Anchors

**Primitives**

- **Primary frequency response:** automatic, first-seconds power change in reaction to measured frequency.
- **Droop rule:** change in output = response strength × change in frequency, where $k = C \div (R \times f_0)$.
- **Decentralized control:** local measurements and pre-agreed rules produce a system-wide result.

**Causal edges**

- Lost supply → frequency falls → governors add power → shortfall shrinks → frequency settles.
- Larger capacity or smaller droop → larger share.
- Less total response strength → larger settled frequency change.
- No spare room → no upward response.

**Refuted misconceptions**

- ~~A control room must command each generator before it responds.~~ Local frequency triggers the response.
- ~~Primary response returns frequency to normal.~~ A leftover deviation sustains the extra output.

**One line to keep:** same frequency, own slope, shares that add up to the loss.
