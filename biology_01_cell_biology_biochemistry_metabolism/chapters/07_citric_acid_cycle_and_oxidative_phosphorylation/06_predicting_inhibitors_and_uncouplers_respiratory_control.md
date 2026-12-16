## Predicting Inhibitors and Uncouplers: Respiratory Control

### Advance Organizer

**Where you are.** Chapter 7 has built a machine in two halves. The electron transport chain (a row of protein complexes in the inner mitochondrial membrane) passes electrons from NADH down to O₂ and uses part of each downhill step to pump H⁺ out of the matrix. **ATP synthase** lets H⁺ flow back in, and that flow makes ATP. The pumped-out H⁺ form the **proton-motive force** (Δp), a combined voltage-plus-pH gradient that is the only link between the two machines.

**The problem this unit solves.** A lab adds a chemical to mitochondria, or a cell suddenly starts working harder. Can you predict, with the correct sign, what happens to O₂ use, Δp, the NADH/NAD⁺ ratio, ATP production, and heat? Memorising a table of poisons will not do it. You need one causal chain you can run forward from any starting disturbance.

**Concepts introduced (three):**

1. **Respiratory control** (the chain is throttled by ADP, through Δp).
2. **Site-specific inhibitors** (rotenone, antimycin A, cyanide/CO, oligomycin) and what each does to the readouts.
3. **Uncouplers** (2,4-dinitrophenol, UCP1), which carry H⁺ across the membrane and so short-circuit Δp.

**Refresher on prerequisites.** Δp is the stored "pressure" of pumped protons, and ATP synthase spends it (ch07.it05). A blocked step in a pathway makes upstream metabolites pile up and downstream ones fall, and flux drops to the new bottleneck (ch06.it05). An inhibitor that removes active enzyme acts like having less enzyme (ch04.it05).

> [!question] Entry Prediction  
> Isolated, well-fed mitochondria sit in a chamber with fuel and O₂ but almost no ADP. An oxygen sensor shows O₂ being used only slowly. You now add ADP. Predict: does O₂ consumption go up, down, or stay the same? Then explain, using only Δp and ATP synthase, *why* adding ADP could change how fast electrons flow to O₂.
>
> > [!check]- Answer & Why  
> > O₂ consumption goes **up**, often several-fold. With no ADP, ATP synthase has nothing to make ATP from, so H⁺ cannot flow back through it at any real rate. Protons pile up outside, Δp builds, and a large Δp makes each further H⁺ pumping step harder (the complexes must push protons against a bigger "pressure"). The chain slows to a crawl. Adding ADP lets the synthase run, H⁺ flow back in, Δp falls, pumping becomes easier, and electrons flow faster to O₂. The chain is not controlled by O₂ or fuel here. It is controlled through Δp by ADP availability.

### Concrete-to-Abstract Model

#### Concrete case: a reservoir with a turbine

Picture a pump that lifts water into a high reservoir. The only way for water to get back down is through a turbine, which generates electricity. The pump is the electron transport chain, the reservoir is the intermembrane space (H⁺ accumulate there), the water level is Δp, and the turbine is ATP synthase.

Now ask what happens to the pump when you change one thing:

- **Turbine jammed shut** (no ADP, or oligomycin): water cannot get back down. The level rises. The higher the level, the harder the pump must work per liter lifted, so the pump slows. Nothing is wrong with the pump itself.
- **Turbine opened wide** (lots of ADP): water drains, the level drops, and the pump runs fast.
- **A hole in the reservoir wall** (an uncoupler): water leaks out directly, bypassing the turbine. The level cannot build, so the pump runs flat out, but little of the flow passes through the turbine and electricity falls. The leaked water's energy ends up as heat.
- **Pump broken** (an electron-transport inhibitor): no lifting, the level falls, and the turbine stalls for lack of pressure.

This is the entire unit. The rest is attaching names and signs.

#### Representational model: the causal chain

```mermaid
flowchart LR
  A["ATP use in cell<br/>(demand)"] --> B["ADP rises"]
  B --> C["ATP synthase runs<br/>H+ flow back in"]
  C --> D["Δp falls"]
  D --> E["Chain pumps easier<br/>electrons flow faster"]
  E --> F["NADH oxidized to NAD+<br/>O2 used faster"]
  F --> G["Citric acid cycle and<br/>glycolysis speed up"]
```

Read it left to right for **demand rising**. Read it right to left for **demand falling**: less ADP, synthase idles, Δp rises, the chain slows, NADH builds up, and the cycle is inhibited (the energy-state feedback from ch07.it03: NADH and ATP inhibit key dehydrogenases). This is **tight coupling**: the two machines are bound together through Δp, so the chain speed matches ATP demand.

#### Where each agent acts

The chain's order matters for predicting which carriers pile up. Electrons flow NADH → Complex I → ubiquinone → Complex III → cytochrome c → Complex IV → O₂.

| Agent | Target | Electron flow | Δp | Carriers *before* the block | Carriers *after* the block |
| --- | --- | --- | --- | --- | --- |
| Rotenone | Complex I | stops (for NADH-fed) | falls | NADH piles up (NADH/NAD⁺ rises) | oxidized |
| Antimycin A | Complex III | stops | falls | ubiquinone and Complex I side reduced; NADH/NAD⁺ rises | cytochrome c, Complex IV oxidized |
| Cyanide, CO | Complex IV | stops | falls | everything upstream fully reduced | (O₂ untouched) |
| Oligomycin | ATP synthase | slows sharply | **rises** | chain slows because Δp is high | slightly reduced |
| Uncoupler (DNP, UCP1) | the membrane (H⁺ leak) | **speeds up** | falls | carriers become *more oxidized* |  |

Two rules fall out of the table:

- **Crossover rule** (from ch06.it05, now on the chain): block a step and the carriers *before* it become more reduced, while those *after* it become more oxidized.
- **Two families.** Agents that stop the *pump* (rotenone, antimycin A, cyanide) lower Δp and stop O₂ use. Agents that act on the *Δp-to-ATP link* act through Δp itself: oligomycin raises Δp and slows O₂ use, and uncouplers lower Δp and raise O₂ use.

**The invariant.** O₂ use is set by how fast Δp is being *spent*. Block the spending (oligomycin) and O₂ use falls. Add an extra way to spend it (an uncoupler) and O₂ use rises. Remove the pump and there is nothing to spend.

#### Uncouplers: why they work

A weak acid that can cross the membrane in both its charged and neutral forms can act as a proton shuttle. 2,4-dinitrophenol (DNP) is a weak acid whose negative form is stabilized by delocalized charge, so even charged it can dissolve in the hydrocarbon core (solubility-diffusion, ch02). In the acidic intermembrane space it picks up H⁺ and becomes neutral. The neutral form crosses the bilayer and drops its H⁺ in the matrix, and the charged form returns. Each cycle moves one H⁺ across *without passing through ATP synthase*, so the chain's pumping work is wasted as heat.

**UCP1** is a protein that does the same job in brown fat. It is a regulated H⁺ leak, so in brown fat the leak is the product: the cell burns fuel to make heat (for example in newborns and cold-exposed mammals).

**Boundary conditions.**

- This picture is for **isolated mitochondria** with a defined fuel. In whole cells, glycolysis and shuttles buffer the changes: when mitochondrial ATP falls, glycolysis speeds up and makes lactate, so the cell's ATP does not fall as sharply or as fast as in the isolated chamber.
- "Δp rises" with oligomycin stops at a limit: when Δp becomes large enough, the pumps stall. The slowdown is strong but typically not total, because the membrane always leaks a little.
- DNP at a moderate dose raises respiration. At very high doses it also inhibits the chain and stops respiration. The "uncoupler speeds up respiration" rule belongs to the working dose range.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: reading an oxygen trace

An isolated-mitochondria experiment adds agents in this order and records O₂ consumption (the O₂ consumption rate, OCR). Fuel and O₂ are present throughout.

| Step | Addition | O₂ use |
| --- | --- | --- |
| 1 | none (baseline, little ADP) | low |
| 2 | ADP | high |
| 3 | oligomycin | low again |
| 4 | uncoupler | very high |
| 5 | rotenone + antimycin A | near zero |

**Step-by-step reasoning.**

1. *Baseline.* Without ADP the synthase has no substrate, so H⁺ cannot return except by a small leak. Δp is high, the pumps are slowed, and O₂ use is low. This is "state 4", a resting, tightly coupled state.
2. *Add ADP.* The synthase runs, Δp is spent making ATP, the chain speeds up, and O₂ use rises. ATP production is high. Because O₂ use rises *with* ATP making, the two are coupled.
3. *Add oligomycin.* This blocks the H⁺ channel of ATP synthase, so proton return through it stops even though ADP is plentiful. Δp climbs, the pumps are slowed, and O₂ use falls to near baseline. The remaining use is the small membrane leak. The fall in O₂ use is the **evidence that the chain depended on the synthase** to spend Δp.
4. *Add an uncoupler.* Now a leak path bypasses the blocked synthase. Δp collapses, there is no back-pressure on the pumps, and electrons flow as fast as the chain can carry them. O₂ use jumps *above* the ADP-stimulated level. ATP is **not** being made (the synthase is blocked and Δp is near zero). This step reveals the chain's maximal capacity.
5. *Add rotenone + antimycin A.* The chain is blocked at Complexes I and III, and electrons cannot reach O₂ at all. Remaining O₂ use is non-mitochondrial (other oxidases). Subtracting this floor gives the true mitochondrial contribution.

**Why the sequence works as a tool.** Each addition removes one limit: ADP removes the fuel limit on the synthase, oligomycin isolates leak, the uncoupler removes the Δp limit, and the final poisons remove the chain.

```mermaid
flowchart TD
  S1["Baseline: low ADP<br/>Δp high, O2 use low"] -->|"+ ADP"| S2["Synthase runs<br/>Δp lower, O2 use high, ATP made"]
  S2 -->|"+ oligomycin"| S3["Synthase blocked<br/>Δp highest, O2 use low"]
  S3 -->|"+ uncoupler"| S4["Leak path opens<br/>Δp near zero, O2 use maximal, no ATP"]
  S4 -->|"+ rotenone + antimycin A"| S5["Chain blocked<br/>O2 use near zero"]
```

#### Faded example 1: one agent, all readouts

> [!question] Faded Step A  
> Rotenone is added to mitochondria that are running on NADH-producing fuel (for example, citric acid cycle intermediates feeding Complex I). Give the sign (↑, ↓, or no change) for: O₂ consumption, Δp, NADH/NAD⁺, and ATP production. Then say whether the carrier ubiquinone becomes more reduced or more oxidized.
>
> > [!check]- Answer & Why  
> > O₂ consumption ↓, Δp ↓, NADH/NAD⁺ ↑, ATP production ↓. Ubiquinone becomes more **oxidized**. Rotenone blocks Complex I, the first gate. NADH can no longer hand off its electrons, so NADH piles up (the "before the block" side). Everything downstream of Complex I loses its electron supply, so ubiquinone and later carriers drain toward oxidized. Complex I's pumping stops and the downstream complexes have few electrons to pump with, so Δp falls and ATP synthase loses its driving force. Because NAD⁺ is no longer regenerated by the chain, the cycle's NAD⁺-dependent dehydrogenases also slow (ch07.it03, ch06.it05). Note that fuel that enters *after* Complex I (succinate feeding Complex II) could still push electrons to ubiquinone, so a mixed-fuel experiment would show partial rescue.

#### Faded example 2: a change in demand

> [!question] Faded Step B  
> A muscle cell starts a sprint. ATP use jumps. Without looking at the diagram, write the sequence of five consequences, in order, starting from "ADP rises" and ending at "glycolysis speeds up". Name the quantity that carries the message from the ATP-using machinery to the electron transport chain.
>
> > [!check]- Answer & Why  
> > ADP rises → ATP synthase runs faster, H⁺ flow back in → Δp falls → pumping is easier and the chain speeds up, O₂ use rises → NADH is oxidized faster, NADH/NAD⁺ falls → the cycle and glycolysis lose NADH inhibition and speed up. The message carrier is **Δp** (with ADP as the first signal). Nothing chemical passes between the synthase and the chain. They talk only through the gradient. That is why the same chain responds to an uncoupler: it cannot tell *why* Δp fell.

#### Faded example 3: a new agent

> [!question] Faded Step C  
> A newly isolated compound is a lipid-soluble weak acid that carries H⁺ across membranes. Predict its effect on O₂ use, ATP production, and heat in isolated mitochondria with ADP present. Does it break the electron transport chain? Would adding oligomycin change the O₂ use you predicted?
>
> > [!check]- Answer & Why  
> > It is an uncoupler. O₂ use ↑, ATP production ↓, heat ↑. The chain is **not broken**: it runs faster, because the back-pressure of Δp is removed. What is broken is the *link* between the chain and ATP synthesis. Oligomycin would **not** reduce O₂ use much, because the leak path through the compound bypasses the synthase, so blocking the synthase no longer matters to Δp. In the chain's terms, the synthase is no longer the main way Δp is spent.

#### Misconception repair

**Misconception 1: "Every respiratory poison simply stops oxygen use."**  
This is true only for agents that block the electron path (rotenone, antimycin A, cyanide, CO). Oligomycin acts on the synthase and slows O₂ use *indirectly*: it raises Δp, which throttles the pumps. An uncoupler *raises* O₂ use. A single "stops respiration" label hides a three-way split, and each of the three has a different Δp sign.  
*Test:* ask what happens to Δp. If it falls and electrons are blocked, O₂ use falls. If Δp rises, the pumps are throttled and O₂ use falls. If Δp is drained by a leak, O₂ use rises.

**Misconception 2: "Uncouplers break the electron transport chain."**  
The chain is intact and runs *faster*. What an uncoupler removes is the usefulness of its work, because H⁺ return without making ATP. The energy is not destroyed. It leaves as heat (the same logic as UCP1 in brown fat). Cyanide, by contrast, truly breaks the chain.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation (unaided)  
> In your own words, explain why mitochondria with no ADP use O₂ slowly even though fuel and O₂ are plentiful, and why *either* oligomycin *or* cyanide would give a low O₂ reading but leave Δp in opposite states. Use the words "pump", "back-pressure", and "synthase".
>
> > [!check]- Answer & Why  
> > With no ADP the synthase cannot spend Δp, so H⁺ build up outside and the gradient exerts **back-pressure** on the **pump** complexes, which then run slowly even though nothing is wrong with fuel or O₂. Oligomycin blocks the synthase's H⁺ channel, which recreates the no-ADP situation: Δp is **high**, the pumps are throttled, and O₂ use is low. Cyanide blocks Complex IV, so electrons cannot reach O₂ at all. There is no pumping, Δp **falls** (leak slowly drains it), and O₂ use is low because the chain itself is stopped. Same readout (low O₂), opposite Δp, which is why a Δp-sensitive measurement or an uncoupler test can tell the two apart. Adding an uncoupler restores fast O₂ use after oligomycin but not after cyanide.

> [!question] Exit Check 2: Novel application  
> A researcher gives cells a drug and sees: O₂ consumption ↑ about 2-fold, cell ATP in isolated mitochondria ↓, temperature of the sample ↑, and NADH/NAD⁺ ↓. (a) Which agent class is this? (b) Predict the effect of adding oligomycin afterward. (c) The same drug is given to whole cells, and total cell ATP falls only modestly. Give one reason, using a pathway from earlier in this course, without inventing new mechanisms.
>
> > [!check]- Answer & Why  
> > (a) An **uncoupler**. Faster O₂ use with falling ATP and rising heat means the chain runs freely while Δp is drained by a leak, and NADH/NAD⁺ falls because the chain oxidizes NADH faster. (b) Oligomycin would produce little change in O₂ use (the leak, not the synthase, is now the main route for H⁺ return), and ATP would stay low because Δp is near zero. (c) In whole cells, **glycolysis** can speed up (its inhibitors, such as ATP, fall and activators such as AMP and ADP rise, ch06.it05), making ATP without needing Δp, and its NAD⁺ is regenerated by fermentation (ch06.it04). That buffering is why the isolated-mitochondria result overstates the drop in whole-cell ATP. Boundary: the buffer is limited, because glycolysis yields far less ATP per glucose, so a strong uncoupler still stresses the cell.

> [!question] Exit Check 3: Interpret a trace  
> An O₂ trace reads: baseline low; after ADP, high; after drug X, low; after an uncoupler, high again; after rotenone + antimycin A, near zero. Identify the most likely class of drug X, and explain why the uncoupler step in this trace argues *against* drug X being a Complex IV inhibitor.
>
> > [!check]- Answer & Why  
> > Drug X is most likely an **ATP synthase inhibitor** such as oligomycin. It lowers O₂ use by throttling the pumps through high Δp, and an uncoupler removes that throttle by draining Δp through a leak. If X blocked Complex IV, electrons could not reach O₂, and no leak path could restore O₂ use, since the electron path itself would be cut. Recovery after the uncoupler therefore proves the chain was intact and the block was on the Δp-spending side.

### Retention Anchors

**Core primitives.**

- O₂ use is set by how fast Δp is being *spent*; Δp is the only link between the chain and ATP synthase.
- ADP availability sets synthase flux, which sets proton return, which sets Δp, which sets electron flow and O₂ use (tight coupling, or respiratory control).
- Inhibitors of the electron path (rotenone I, antimycin A III, cyanide/CO IV) lower O₂ use and Δp. Oligomycin (synthase) lowers O₂ use and *raises* Δp. Uncouplers (DNP, UCP1) raise O₂ use, lower Δp, and release heat.

**Causal edges.**

- Block at step k → carriers before k more reduced, after k more oxidized (crossover rule).
- Δp high → pump back-pressure → chain slows. Δp drained → chain speeds up.
- Uncoupler → H⁺ returns without the synthase → energy leaves as heat, little ATP.
- ADP → oligomycin → uncoupler → rotenone + antimycin A isolates coupling, leak, maximal capacity, and non-mitochondrial O₂ use.

**Boundary conditions.**

- Isolated-mitochondria traces simplify cells: glycolysis and shuttles buffer ATP changes in whole cells.
- Oligomycin slows but rarely fully stops O₂ use, because the membrane leaks slightly.
- Uncouplers raise respiration only in a working dose range; very high doses also inhibit the chain.
- Fuel entering after a blocked complex (for example, succinate at Complex II with rotenone) can partly bypass the block.

**Spiral link.** The NADH and ATP feedback on the cycle's dehydrogenases (ch07.it03) is what makes the cycle follow the chain: when the chain slows and NADH builds up, the cycle slows with it.

**Next:** ch07.it07 turns this machine into an accounting problem, asking how many ATP a glucose yields and why that number is an estimate.
