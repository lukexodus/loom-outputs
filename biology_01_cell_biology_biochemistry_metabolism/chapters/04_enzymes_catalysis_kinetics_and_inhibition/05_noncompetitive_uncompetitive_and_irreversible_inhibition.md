## Noncompetitive, Uncompetitive, and Irreversible Inhibition

### Advance Organizer

**Where you are.** This chapter treats an enzyme as a small state machine. In the Michaelis–Menten cycle, free enzyme $E$ binds substrate $S$ to make the complex $ES$, which releases product and returns to $E$. You can already predict the rate: $v = V_{max}[S]/(K_m + [S])$. In the last unit you saw **competitive inhibition**: an inhibitor $I$ binds free $E$ at the active site, raises the apparent $K_m$ by the factor $(1 + [I]/K_i)$, leaves $V_{max}$ alone, and is defeated by more substrate. Earlier (Chapter 2) you saw **conformational switching**: a protein flickers among a few shapes, and binding at one site shifts which shape is common, which changes what happens at a distant site.

**The problem this unit solves.** Competitive inhibition is only one way to wreck an enzyme. An inhibitor can also bind somewhere other than the active site, bind only after substrate has arrived, or form a covalent bond (a shared-electron bond, far stronger than the weak contacts you met earlier) that never lets go. Each has a different fingerprint on the $v$-versus-$[S]$ curve. By the end you should be able to:

- Say which state an inhibitor binds ($E$, $ES$, both, or a covalent kill) and predict what happens to $V_{max}$ and $K_m$.
- Name the pattern from two curves.
- Say whether adding more substrate helps.

> [!question] Entry Prediction  
> An enzyme has $V_{max} = 100$ µmol/min and $K_m = 2$ mM. A toxin **permanently destroys exactly half of the enzyme molecules** in the tube, and the surviving half is untouched. You then flood the tube with substrate at $100 \times K_m$.  
> (a) Roughly what is the new maximum rate? (b) What is the new $K_m$? (c) Does the flood of substrate bring back the original 100 µmol/min? Commit to answers before opening the key.
>
> > [!check]- Answer & Why  
> > (a) About 50 µmol/min. (b) Still 2 mM. (c) No.
> >
> > Since $V_{max} = k_{cat} \times [E]_{total}$, half as much working enzyme means half the plateau. Each surviving enzyme is a normal enzyme with its normal binding to $S$, so the substrate level needed to keep *them* half-busy is unchanged. Substrate can only keep the working enzymes busy. It cannot resurrect destroyed ones. This case is the template for the whole unit: **an inhibitor that removes enzyme from play, rather than competing for the active site, lowers $V_{max}$ and cannot be outcompeted.**

### Concrete-to-Abstract Model

#### Step 1: A grounded picture (an analogy, with limits)

Imagine 100 identical workbenches. Parts arrive, and a bench grabs one part ($ES$), finishes it, and ships it out. $V_{max}$ is the output when every bench is busy. $K_m$ is the parts-supply level that keeps half the benches busy.

| Inhibitor in the workshop | Which benches it disables | Real name |
| --- | --- | --- |
| A decoy part that fits the bench | Empty benches (blocks the part's seat) | Competitive (review) |
| A clamp that attaches to the side of *any* bench, empty or loaded | Some of all benches | **Noncompetitive** |
| A clamp whose slot only exists on a bench *already holding a part* | Only loaded benches | **Uncompetitive** |
| Welding a bench shut | Benches, permanently, a few more with each passing hour | **Irreversible** |

*Limit of the analogy:* real enzymes are not rigid benches. Clamps work because of conformational switching, as explained next.

#### Step 2: The structure

Here is the state machine with dead-end states added. A dead-end state is one the enzyme can enter but from which no product is made.

```mermaid
flowchart LR
  E["E: free enzyme"] <-->|"+S / -S"| ES["ES: complex"]
  ES -->|"kcat: product made"| E
  E <-->|"+I at a separate site (noncompetitive)"| EI["EI: dead end"]
  ES <-->|"+I at a separate site (noncompetitive AND uncompetitive)"| ESI["ESI: dead end"]
  EI <-->|"+S"| ESI
  E -->|"covalent hit, one-way"| EX["E-X: permanently dead"]
```

How can binding *away* from the active site shut down catalysis? In Chapter 2, binding at one site shifted a protein's population toward a different shape. Here the inhibitor's site is a separate pocket. Binding there stabilizes a shape in which the catalytic side chains are misaligned. Substrate may still bind, but the chemistry does not happen. Because the inhibitor's pocket is not the substrate's pocket, the two do not fight over a seat.

> **Boundary:** this picture assumes the inhibitor does not block substrate binding. If it did, it would be competitive.

#### Step 3: The numbers (a representational view)

Take $V_{max} = 100$, $K_m = 2$ mM, and an inhibitor at $[I] = K_i$, which makes the factor $\alpha = 1 + [I]/K_i = 2$. The table shows each pattern's rate as a **percent of the uninhibited rate** at four substrate levels.

| $[S]$ (mM) | Uninhibited $v$ | Competitive | Noncompetitive (or irreversible, 50% lost) | Uncompetitive |
| --- | --- | --- | --- | --- |
| 0.5 | 20.0 | 56% | 50% | 83% |
| 2 | 50.0 | 67% | 50% | 67% |
| 8 | 80.0 | 83% | 50% | 56% |
| 32 | 94.1 | 94% | 50% | 52% |

Read the *trend down each column* as the fingerprint. The retained fraction **rises** with $[S]$ for competitive inhibition (rescued), stays **flat** for noncompetitive and irreversible (never rescued), and **falls** for uncompetitive (substrate makes it worse).

#### Step 4: The invariant

Let $a_E = 1 + [I]/K_i$ be the drain factor for $I$ binding free $E$, and $a_{ES} = 1 + [I]/K_i'$ the drain factor for binding $ES$. Here $K_i'$ is the dissociation constant for $I$ leaving $ES$. Each factor is 1 if the inhibitor does not bind that state. Then:

$$
V_{max}^{app} = \frac{V_{max}}{a_{ES}} \qquad K_m^{app} = K_m \cdot \frac{a_E}{a_{ES}}
$$

| Binds | $a_E$ | $a_{ES}$ | $V_{max}^{app}$ | $K_m^{app}$ | Raise $[S]$? |
| --- | --- | --- | --- | --- | --- |
| $E$ only (competitive) | $\alpha$ | 1 | same | $\times\alpha$ | Rescues |
| $E$ and $ES$ equally (pure noncompetitive) | $\alpha$ | $\alpha$ | $\div\alpha$ | same | No rescue |
| $ES$ only (uncompetitive) | 1 | $\alpha'$ | $\div\alpha'$ | $\div\alpha'$ | Deepens inhibition |
| Covalent kill |  |  | $\times$ (fraction alive) | same | No rescue; worsens with time |

**Why $V_{max}$ falls whenever $ES$ is bound.** At saturating substrate, essentially all enzyme sits in $ES$ or $ESI$. Only the $1/a_{ES}$ share is productive.

**Why uncompetitive inhibition also lowers $K_m$.** $ESI$ drains $ES$, so more free enzyme is pulled into $ES$ to replace it. The enzyme population shifts toward the substrate-bound side, so the (reduced) plateau is half-reached at a lower $[S]$.

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: pure noncompetitive

$V_{max} = 100$, $K_m = 2$ mM, $[I] = K_i$, so $a_E = a_{ES} = 2$.

1. **Identify the state(s) bound:** both $E$ and $ES$, equally. *Why this matters:* it fixes both drain factors at 2.
2. **Apply the rule:** $V_{max}^{app} = 100/2 = 50$ and $K_m^{app} = 2 \times (2/2) = 2$ mM.
3. **Check the rate at $[S] = 2$ mM:** $v = 50 \times 2/(2+2) = 25$. Uninhibited was 50, so 50% is retained.
4. **Check at $[S] = 20$ mM:** $v = 50 \times 20/22 = 45.5$ versus uninhibited $90.9$. That is again 50%.
5. **Causal reading:** half of the enzyme is parked in $EI$ or $ESI$ at any instant. The unparked half behaves exactly like a normal, smaller enzyme pool. Extra $S$ cannot unpark anything.

#### Worked Example B: uncompetitive

Same enzyme. The inhibitor now binds only $ES$, with $[I]/K_i' = 1$, so $a_{ES} = 2$ and $a_E = 1$.

1. **Identify the state bound:** $ES$ only.
2. **Apply the rule:** $V_{max}^{app} = 50$, and $K_m^{app} = 2 \times (1/2) = 1$ mM.
3. **Rate at $[S] = 2$:** $v = 50 \times 2/(1+2) = 33.3$. Uninhibited was 50, so 67% is retained.
4. **Rate at $[S] = 20$:** $v = 50 \times 20/21 = 47.6$ versus $90.9$, so 52% is retained.
5. **Causal reading:** more substrate means more $ES$, which means more targets for $I$. This is why the retained fraction *falls* as $[S]$ rises. The only comfort is at very low $[S]$, where $ES$ is scarce and the inhibitor has little to bind.

#### Faded Example 1

An enzyme has $V_{max} = 80$, $K_m = 6$ mM. An inhibitor binds only $ES$ with $[I]/K_i' = 3$.

- *Step 1 (given):* only $ES$ is bound, so this is uncompetitive.
- *Step 2 (given):* $a_{ES} = 1 + 3 = 4$ and $a_E = 1$.

> [!question]  
> Step 3: Find $V_{max}^{app}$ and $K_m^{app}$. Step 4: Find the rate at $[S] = K_m^{app}$, and the fraction retained at $[S] = 60$ mM (uninhibited rate there is $80 \times 60/66 = 72.7$).
>
> > [!check]- Answer & Why  
> > $V_{max}^{app} = 80/4 = 20$ and $K_m^{app} = 6/4 = 1.5$ mM. At $[S] = 1.5$ mM the rate is half of the new maximum, so 10. At $[S] = 60$: $v = 20 \times 60/61.5 = 19.5$, which is $19.5/72.7 \approx 27\%$ retained. That is approaching $1/a_{ES} = 25\%$, the floor set by the drain factor. *Why:* by $[S] = 60$ nearly all enzyme is in $ES$ or $ESI$, so only the $1/4$ share in $ES$ makes product.

#### Faded Example 2: irreversible, with time

A covalent inhibitor destroys half of the *surviving* active enzyme every 20 minutes. At time zero, $V_{max} = 80$ and $K_m = 5$ mM. (Assume substrate stays above $K_m$ so you can read $V_{max}$ directly.)

> [!question]  
> (a) What are $V_{max}$ and $K_m$ after 60 minutes? (b) At that point you raise $[S]$ tenfold and dilute the inhibitor away. Does activity recover? (c) How would a *pure noncompetitive but reversible* inhibitor at the same moment of 50% inhibition respond to the same dilution?
>
> > [!check]- Answer & Why  
> > (a) Three halvings: $80 \to 40 \to 20 \to 10$. $V_{max} = 10$ and $K_m$ is still 5 mM, because every surviving enzyme is intact. (b) No. The destroyed enzyme has a permanent covalent bond, so neither extra substrate nor removing free inhibitor reverses it. (c) Diluting $[I]$ well below $K_i$ lets $I$ come off $EI$ and $ESI$ by simple unbinding, so activity returns. This is the practical test that separates two patterns with *identical* curves at one instant: noncompetitive recovers on dilution, and irreversible does not. Irreversible loss also deepens with preincubation time, while reversible inhibition settles at a fixed level.

#### Misconception Repair

> [!question]  
> A classmate says: "Any inhibitor can be beaten if you add enough substrate, and an irreversible inhibitor is just one that binds really, really tightly." Name what is wrong with each half.
>
> > [!check]- Answer & Why  
> > **Half 1 is true only for competitive inhibition.** Substrate wins there because it fights for the *same* seat. For noncompetitive inhibition, retained activity is flat at every $[S]$. For uncompetitive inhibition, more substrate makes things worse. In the table above, the 32 mM row shows 94% retained for competitive but 50% and 52% for the other two.
> >
> > **Half 2 confuses strength with permanence.** A tight reversible inhibitor (say $K_i = 1$ nM) still comes off and goes back on in equilibrium. Its effect depends on $[I]/K_i$, it levels off, and dilution or competition can reverse it. A covalent bond is a different kind of event: the enzyme is chemically changed, so loss accumulates with time and the original enzyme does not come back. Real "suicide" inhibitors work this way: the enzyme's own catalysis converts the inhibitor into a reactive form that bonds to the active site. Aspirin acetylating a serine in its target enzyme is a well-known covalent example.
> >
> > **Boundary:** extremely slow-releasing tight binders blur the line in practice. The defining test is whether the effect reverses on a realistic timescale.

### Exit Check (Production & Transfer)

> [!question]  
> **Production.** In your own words, explain *causally* why an uncompetitive inhibitor (a) lowers $V_{max}$, (b) lowers apparent $K_m$ rather than raising it, and (c) is more potent at high substrate than at low substrate.
>
> > [!check]- Answer & Why  
> > (a) The inhibitor binds $ES$ and creates $ESI$, which makes no product. At saturating substrate nearly all enzyme is in $ES$ or $ESI$, so only the unbound $1/a_{ES}$ share works. (b) Removing $ES$ into $ESI$ pulls free enzyme toward $ES$ to replace it, so enzyme is shifted toward the substrate-bound side and the reduced plateau is half-reached at lower $[S]$. This is why $K_m^{app} = K_m/a_{ES}$. (c) The inhibitor's target is $ES$, and the amount of $ES$ grows with $[S]$. More target means more drain, so the retained fraction falls from near 100% at very low $[S]$ toward $1/a_{ES}$ at high $[S]$.

> [!question]  
> **Transfer 1.** A lab measures rates with and without an inhibitor.
>
| $[S]$ (mM) | Control $v$ | With inhibitor $v$ |
| --- | --- | --- |
| 1 | 30 | 20 |
| 3 | 60 | 30 |
| 12 | 96 | 36.9 |
| 60 | 114.3 | 39.3 |
>
> Estimate $V_{max}$ and $K_m$ for each series, name the pattern, and state whether adding substrate rescues activity.
>
> > [!check]- Answer & Why  
> > Control: the plateau approaches about 120, and half-maximal (60) occurs at $[S] = 3$ mM, so $V_{max} \approx 120$ and $K_m \approx 3$ mM. Inhibited: the plateau approaches about 40, and half-maximal (20) occurs at $[S] = 1$ mM, so $V_{max}^{app} \approx 40$ and $K_m^{app} \approx 1$ mM. **Both fell by the same factor of 3, so this is uncompetitive** ($a_{ES} \approx 3$). The retained fraction falls with $[S]$ (67%, 50%, 38%, 34%), so substrate does not rescue and in fact deepens the inhibition.

> [!question]  
> **Transfer 2.** A candidate drug lowers an enzyme's $V_{max}$ to 30% of control with $K_m$ unchanged. After preincubating the drug with the enzyme for 5 minutes, activity is 30% of control. After 60 minutes it is 5%. Diluting the mixture 100-fold at 60 minutes does not restore activity. Which mechanism fits, and what single-time-point result could have fooled you?
>
> > [!check]- Answer & Why  
> > It fits **irreversible (covalent) inhibition**: the inhibition grows with preincubation time, and dilution fails to reverse it. A single early time point (30% retained, $K_m$ unchanged) looks identical to pure noncompetitive inhibition, because both act like "less working enzyme." Only the time course and the dilution test separate them. Substrate would not rescue in either case.

### Retention Anchors

**Core primitives**

- An inhibitor's effect is set by *which state it binds*: $E$, $ES$, both, or a covalent hit.
- Binding to a state drains that state into a dead end. Drain factors are $a = 1 + [I]/K$ with the matching dissociation constant.
- $V_{max}^{app} = V_{max}/a_{ES}$ and $K_m^{app} = K_m \cdot a_E/a_{ES}$.

**Causal edges**

- Binding $ES$ always lowers $V_{max}$, because at saturation $ES$ is where the enzyme sits.
- Noncompetitive inhibition removes active enzyme in proportion, so $V_{max}$ falls and $K_m$ stays. Retained fraction is flat across $[S]$.
- Uncompetitive inhibition drains $ES$ into $ESI$, which pulls $E$ toward $ES$ (so $K_m$ falls) and also makes substrate *worsen* inhibition.
- Covalent inhibition acts like lowering $[E]_{total}$, grows with time, and is not reversed by substrate or dilution.

**Reading curves**

- $K_m$ up, $V_{max}$ same: competitive (substrate rescues).
- $V_{max}$ down, $K_m$ same: noncompetitive or irreversible (test with dilution and preincubation time).
- Both down together: uncompetitive.

**Boundary conditions**

- Pure noncompetitive inhibition (identical binding to $E$ and $ES$) is an idealization. Real inhibitors are often **mixed**, with $a_E \ne a_{ES}$, so $K_m$ shifts modestly up (if $a_E > a_{ES}$) or down (if $a_E < a_{ES}$).
- The workbench analogy treats enzymes as rigid. The real mechanism is a shift in conformational populations.
- "Irreversible" means no reversal on a realistic timescale. Very slow-releasing tight binders sit at the blurry edge.

Next unit (ch04.it06) moves from inhibitors added from outside to the ways enzyme activity is regulated in living systems.
