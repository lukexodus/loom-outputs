## The Citric Acid Cycle: A Regenerating Carbon-Oxidation Machine

### Advance Organizer

**Where you are.** Glycolysis split glucose into two pyruvate molecules (3 carbons each). In the previous lesson, pyruvate crossed into the mitochondrion's matrix (the innermost compartment). The pyruvate dehydrogenase complex then released one CO2, reduced one NAD+ to NADH, and left a 2-carbon acetyl group on coenzyme A (CoA). That product is **acetyl-CoA**, a thioester (a carbon-sulfur-linked group) with high group-transfer potential.

**The problem.** Glucose's carbons are still full of C-H bonds, which are electron-rich and "more reduced" in the oxidation-bookkeeping sense. Glycolysis and pyruvate dehydrogenase pulled only a small fraction of those electrons onto carriers. The acetyl group still has two carbons that must become CO2, which is fully oxidized. Doing that needs a machine that can:

1. take the 2-carbon acetyl group in,
2. strip its electrons onto NAD+ and FAD (the reusable electron shuttles from ch06.it01),
3. release the carbons as CO2,
4. rebuild its own starting material so it can run again.

That machine is the **citric acid cycle**. It is also called the Krebs cycle or tricarboxylic acid (TCA) cycle, because its first intermediate carries three carboxyl groups. It runs in the matrix.

**New vocabulary, pre-trained:**

- **Decarboxylation:** removing a carboxyl group's carbon as CO2.
- **Dehydrogenase:** an enzyme that removes two electrons plus a proton from a substrate (a "hydride" transfer) and hands them to NAD+ or FAD.
- **Substrate-level phosphorylation:** building ATP or GTP by moving a phosphate directly from a high-energy intermediate onto ADP or GDP. GTP is guanosine triphosphate, an ATP look-alike that cells interconvert with ATP freely.

> [!question] Entry Prediction  
> Each turn of the cycle takes in one 2-carbon acetyl group. The cycle can run again and again, and the cell is not draining a stock of 4-carbon molecules.
>
> (a) How many carbons must leave per turn, and in what form?  
> (b) What does that imply about the 4-carbon starter molecule: is it consumed or regenerated?  
> (c) Where do you predict most of the extracted energy ends up: as ATP, or somewhere else? Commit to a guess before opening the answer.

> [!check]- Answer & Why  
> (a) Two carbons must leave per turn, as 2 CO2. In steady running, carbon in must equal carbon out. If only 2 left per 2 arriving, the pool of intermediates would not grow or shrink.
>
> (b) The starter is **regenerated**. The cycle uses it like a catalyst: it joins, is rearranged, and returns. That is why the loop closes.
>
> (c) Most of the energy leaves as electrons on NADH and FADH2, with only about one ATP-equivalent per turn made directly. You will see why in the trace below. If you guessed "ATP," that is the misconception we repair later.

---

### Concrete-to-Abstract Model

**Concrete case: a conveyor with an empty cart.** Picture a loop of eight stations. A 4-carbon cart (**oxaloacetate**, OAA) arrives at station 1 and picks up a 2-carbon package (the acetyl group from acetyl-CoA). The cart now holds 6 carbons. As it moves around the loop, stations rip off carbons as CO2 (twice) and pull electrons off it onto carriers (four times). At the end the cart is a 4-carbon cart again, ready for the next package.

**Representational layer: the carbon trace.**

```mermaid
flowchart TD
  A["Oxaloacetate (4C)"] -->|"1: + acetyl-CoA (2C), CoA released"| B["Citrate (6C)"]
  B -->|"2: rearrange OH position"| C["Isocitrate (6C)"]
  C -->|"3: oxidize, lose CO2, NADH"| D["alpha-Ketoglutarate (5C)"]
  D -->|"4: oxidize, lose CO2, NADH, CoA attached"| E["Succinyl-CoA (4C)"]
  E -->|"5: CoA swapped for phosphate, GTP made"| F["Succinate (4C)"]
  F -->|"6: oxidize, FADH2"| G["Fumarate (4C)"]
  G -->|"7: add H2O"| H["Malate (4C)"]
  H -->|"8: oxidize, NADH"| A
```

The carbon count reads **2 + 4 → 6 → 5 → 4**, and the 4-carbon molecule returns to the start.

**Step table.** Read each row as "what kind of event is this?"

| Step | Carbon change | Event type | Payout |
| --- | --- | --- | --- |
| 1 | 4 + 2 → 6 | Condensation (join); the thioester breaks, strongly downhill | CoA freed |
| 2 | 6 → 6 | Rearrangement only | none |
| 3 | 6 → 5 | **Oxidation + decarboxylation** | NADH, CO2 |
| 4 | 5 → 4 | **Oxidation + decarboxylation** (same chemistry as pyruvate dehydrogenase) | NADH, CO2 |
| 5 | 4 → 4 | **Substrate-level phosphorylation** | GTP (or ATP) |
| 6 | 4 → 4 | **Oxidation** (succinate dehydrogenase) | FADH2 |
| 7 | 4 → 4 | Hydration (add water) | none |
| 8 | 4 → 4 | **Oxidation** | NADH |

**Why step 6 uses FAD.** Pulling electrons off a C-C bond (turning CH2-CH2 into CH=CH) offers less "electron pressure" than the alcohol-to-ketone steps. The weaker acceptor FAD is a better match than NAD+.

**The invariant.** Tally the four oxidations: three NADH plus one FADH2 is four electron pairs, or 8 electrons. Net per turn:

$$
\text{acetyl-CoA} + 3\,\text{NAD}^+ + \text{FAD} + \text{GDP} + \text{P}_i + 2\,\text{H}_2\text{O} \rightarrow 2\,\text{CO}_2 + \text{CoA} + 3\,\text{NADH} + \text{FADH}_2 + \text{GTP} + 3\,\text{H}^+
$$

Note what is *not* on the left: **no O2**. The cycle's real product is electrons parked on carriers, and the carriers must be emptied so the cycle can continue.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: one turn, then one glucose

**Task.** Trace one complete turn starting from OAA. Tally all products, then scale to one glucose molecule.

**Step 1: count carbons in.** OAA (4C) + acetyl (2C) = citrate (6C). *Why:* condensation only joins molecules, so carbon is conserved.

**Step 2: find the first loss.** Step 3 turns isocitrate (6C) into α-ketoglutarate (5C), releasing CO2 and reducing one NAD+. *Why:* the carboxyl group is removed once an adjacent group is oxidized, which makes losing the carbon easy.

**Step 3: second loss.** Step 4 turns 5C into succinyl-CoA (4C), releasing CO2, producing NADH, and attaching CoA. *Why:* this is the same trick as pyruvate dehydrogenase. Oxidative decarboxylation both pays an electron pair onto NAD+ and creates a high-energy thioester.

**Step 4: spend that thioester.** Step 5 replaces CoA with a phosphate, then passes that phosphate to GDP. *Why:* the thioester's group-transfer potential is large enough to phosphorylate GDP directly. This is the cycle's one substrate-level ATP-equivalent.

**Step 5: finish the loop.** Steps 6 and 8 are oxidations (FADH2 and NADH). Step 7 adds water between them so step 8 has an alcohol to oxidize. OAA (4C) returns.

**Per-turn tally:** 2 CO2, 3 NADH, 1 FADH2, 1 GTP/ATP.

**Per glucose:** one glucose gives 2 pyruvate, then 2 acetyl-CoA, so the cycle turns **twice**: 4 CO2, 6 NADH, 2 FADH2, 2 GTP/ATP.

**CO2 audit:** 2 CO2 from the two pyruvate dehydrogenase steps plus 4 from the cycle equals 6 CO2, one per carbon of glucose. All six glucose carbons are now fully oxidized.

> [!question] Faded Step 1: Why the cycle stalls without NAD+ regeneration  
> Suppose the matrix holds a fixed pool of NAD+ and FAD, and nothing converts NADH back to NAD+ or FADH2 back to FAD. Acetyl-CoA is plentiful.
>
> (a) What happens to the NADH/NAD+ ratio over time?  
> (b) Which steps stop, and what happens to OAA and acetyl-CoA levels?  
> (c) Does oxygen appear in any step? Explain why the cycle still stops.

> [!check]- Answer & Why  
> (a) Every turn converts 3 NAD+ into 3 NADH, so the ratio climbs until little NAD+ remains.
>
> (b) Steps 3, 4, and 8 need NAD+ as a reactant, and step 6 needs FAD. As the ratio rises, $Q$ for these steps approaches $K$, so $\Delta G = \Delta G^{\circ\prime} + RT\ln Q$ rises toward zero and net flux stops. Step 8 is especially sensitive: malate → OAA is uphill at standard state (about +30 kJ/mol) and runs only because a low NADH/NAD+ ratio and a low OAA concentration keep $Q$ small. When step 8 stops, OAA is no longer regenerated, so step 1 starves. By the crossover rule, intermediates before the block (such as malate) pile up and acetyl-CoA accumulates because nothing takes it in.
>
> (c) No step uses O2. The reason the cycle stops is that its electron carriers are full. Oxygen matters because the respiratory chain (next lessons) hands NADH and FADH2 electrons onward, which regenerates NAD+ and FAD. This is the same logic as glycolysis stalling without NAD+ (ch06.it04), but here the fix is not fermentation; the electrons must flow into the chain.

> [!question] Faded Step 2: Mark the events  
> Without looking back, label each of the 8 steps as one of: *condensation*, *rearrangement*, *oxidation (+ decarboxylation)*, *substrate-level phosphorylation*, *hydration*. How many oxidations are there, and how many electron pairs does that equal?

> [!check]- Answer & Why  
> Step 1 condensation; 2 rearrangement; 3 oxidation + decarboxylation; 4 oxidation + decarboxylation; 5 substrate-level phosphorylation; 6 oxidation; 7 hydration; 8 oxidation.
>
> There are **four oxidations** (steps 3, 4, 6, 8), so four electron pairs (8 electrons) per turn, which matches 3 NADH + 1 FADH2. Check that the non-oxidation steps carry no electron payout: that is how you can verify your labeling.

#### Misconception repair

**Misconception 1: "The cycle uses oxygen directly."**  
*Refutation:* check the reactant side of the net equation. It has acetyl-CoA, NAD+, FAD, GDP, phosphate, and water, but no O2. The oxygen atoms in the CO2 come from the substrate's own carboxyl groups and from water, not from O2. Oxygen enters the story one stage later: its job is to let the electron-carrying chain keep taking electrons from NADH and FADH2, which regenerates NAD+ and FAD. Take away oxygen and the cycle stops *indirectly*, because carriers fill up.

**Misconception 2: "The cycle makes most of the cell's ATP directly."**  
*Refutation:* per turn the cycle makes **one** ATP-equivalent (step 5) but loads **four** carriers. Even per glucose, the cycle's direct yield is 2 GTP/ATP, similar to glycolysis's net 2 ATP. Most of the energy is still sitting on NADH and FADH2 as electrons. How much ATP those electrons ultimately fund is the story of the respiratory chain in the following lessons.

**Boundary conditions.**

- The textbook loop assumes every intermediate stays in the cycle. In real cells, intermediates are also shared with biosynthesis, so net flux can differ from the simple loop; the next unit takes this up.
- The two CO2 released in a turn do *not* come from the acetyl carbons just delivered. Those carbons are first rearranged and retained, and leave in later turns. Carbon count balances, but the specific atoms differ.
- GTP vs ATP depends on the tissue, and the two are readily interconverted.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation (no notes)  
> In your own words, explain why the citric acid cycle can run indefinitely on a fixed amount of oxaloacetate, and why, although no step uses O2, the cycle stops when oxygen is removed from a cell. Use the terms *regenerated*, *carrier*, and *NADH/NAD+ ratio*.

> [!check]- Answer & Why  
> Oxaloacetate is regenerated: step 1 uses it, and step 8 rebuilds it, so a small amount can process many acetyl groups. The cycle's real output is electrons on NADH and FADH2, so continued flow requires those carriers to give up electrons again. The respiratory chain does this, and oxygen is what lets the chain keep accepting electrons. Without oxygen the carriers fill, the NADH/NAD+ ratio rises, the dehydrogenase steps lose their driving force, OAA regeneration stalls, and the cycle stops. The dependence on oxygen is indirect, through carrier regeneration.

> [!question] Exit Check 2: Novel application  
> A cell is given abundant glucose but oxygen is withheld, so its respiratory chain cannot take electrons from NADH.
>
> (a) Predict what happens to the NADH/NAD+ ratio in the matrix, to the rate of CO2 release from the cycle, and to the level of acetyl-CoA.  
> (b) Per glucose, how many GTP/ATP does the cycle produce if it runs two full turns? How many would it make if it stalled after one turn?  
> (c) Why is the cycle's ATP contribution a poor guide to how much energy the cell loses without oxygen?

> [!check]- Answer & Why  
> (a) The NADH/NAD+ ratio rises as NAD+ is consumed with no regeneration. CO2 release from the cycle falls toward zero because steps 3, 4, and 8 lose driving force. Acetyl-CoA accumulates (and pyruvate dehydrogenase, which also needs NAD+, slows too), consistent with the bottleneck rule: the stage before a stall piles up.
>
> (b) Two turns give 2 GTP/ATP; a stall after one turn gives 1. In a stalled cell, the number is very small either way.
>
> (c) The cycle directly makes only 1 ATP-equivalent per turn. Most of the energy was on the carriers, and without a way to unload them it cannot be used. The loss from blocking the chain is therefore much larger than the cycle's own direct ATP count suggests.

---

### Retention Anchors

**Core primitives**

- Carbon trace: **2 + 4 → 6 → 5 → 4**, with oxaloacetate regenerated.
- Per turn: **2 CO2, 3 NADH, 1 FADH2, 1 GTP/ATP**. Per glucose, double it.
- Four oxidations (steps 3, 4, 6, 8) = 8 electrons = four electron pairs on carriers.
- One decarboxylation-and-oxidation pair repeats the pyruvate dehydrogenase trick.

**Causal edges**

- Oxidations move electrons onto NAD+ and FAD → carriers fill → cycle needs them regenerated.
- Condensation uses a thioester → strongly downhill → fixes direction at step 1.
- Step 5 spends the thioester made at step 4 → substrate-level phosphorylation.
- Low NADH/NAD+ ratio keeps $Q$ small → the uphill step 8 can run.

**Boundary conditions**

- The cycle uses no O2; its dependence on oxygen is indirect, via carrier regeneration.
- The cycle is a minor *direct* ATP source; its value is the electrons it loads onto carriers.
- Real net flux can differ from the loop because intermediates are shared with biosynthesis (next unit).
- The two CO2 released in a given turn are not the same two carbons just delivered by the acetyl group.

**Next:** ch07.it03 adds how the cycle's speed is regulated and how it connects to the rest of metabolism.
