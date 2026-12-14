## Capacitors in Series & Parallel

### Advance Organizer

**Goal.** Take several capacitors wired together and replace them with one **equivalent capacitance**. This is the single capacitor that would store the same total charge from the same supply voltage. Then work backward to find the charge and voltage on each individual capacitor.

**Two refreshers from earlier units.**

- *Conductors in equilibrium (ch02.it04):* all wire and metal plates joined together form one conductor, and one conductor sits at one potential.
- *Capacitance (ch02.it05):* $C = Q/V$, where $Q$ is the size of the charge on one plate (the facing plate holds $-Q$) and $V$ is the voltage between the plates.

**A supply**, for this unit, is a battery. It holds a fixed voltage $V$ between its two terminals. How it does that is a later topic.

**Three ideas to introduce:**

1. *Parallel capacitors share voltage.*
2. *Series capacitors share charge.*
3. *Equivalent capacitance* is $C_{eq} = Q_{\text{from supply}}/V$.

**When this procedure applies.** Use it when a network of capacitors, settled and at rest, can be reduced step by step to one capacitor.

**Two terms.**

- *Parallel* means both plates of one capacitor are wired directly to the matching plates of the other.
- *Series* means the capacitors are chained, so the only route from the supply's $+$ terminal to its $-$ terminal passes through each one in turn.

### Entry Prediction

> [!question] Entry Prediction  
> A $2\ \mu\text{F}$ capacitor and a $4\ \mu\text{F}$ capacitor are chained in **series** across a $12\ \text{V}$ supply. A friend says: "Capacitances add, so the pair acts like $6\ \mu\text{F}$, and each capacitor has $12\ \text{V}$ across it."
>
> Before reading on, predict:  
> (a) Is the true equivalent capacitance larger or smaller than $2\ \mu\text{F}$?  
> (b) Can both capacitors have $12\ \text{V}$ across them?

> [!check]- Answer & Why  
> (a) It is **smaller** than $2\ \mu\text{F}$ (it works out to $1.33\ \mu\text{F}$).
>
> (b) **No.** The $12\ \text{V}$ is split between the two capacitors, so their voltages add up to $12\ \text{V}$ and cannot each equal it.
>
> The friend made two errors. Adding capacitances is the rule for the *other* wiring, parallel. And the supply's voltage is shared out among series capacitors rather than applied in full to each. The rest of the unit shows why, using only equal potential on joined conductors and conservation of charge.

### Conceptual Why + Worked Example

We will wire the same two capacitors, $C_1 = 2\ \mu\text{F}$ and $C_2 = 4\ \mu\text{F}$, both ways to the same $12\ \text{V}$ supply. The diagram is the picture to keep in mind.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" aria-labelledby="t1 d1" style="max-width:100%;height:auto;font-family:sans-serif">  
 <title id="t1">(svg_diagram) Two wirings of C1 and C2 to one supply</title>  
 <desc id="d1">Left: parallel wiring, both capacitors across the supply. Right: series wiring, with an isolated middle island of net charge zero.</desc>  
 <g stroke="currentColor" stroke-width="2" fill="none">  
   
 <line x1="40" y1="40" x2="40" y2="100" /><line x1="28" y1="100" x2="52" y2="100" />  
 <line x1="34" y1="112" x2="46" y2="112" /><line x1="40" y1="112" x2="40" y2="220" />  
 <line x1="40" y1="40" x2="250" y2="40" /><line x1="40" y1="220" x2="250" y2="220" />  
 <line x1="130" y1="40" x2="130" y2="105" /><line x1="115" y1="105" x2="145" y2="105" />  
 <line x1="115" y1="125" x2="145" y2="125" /><line x1="130" y1="125" x2="130" y2="220" />  
 <line x1="220" y1="40" x2="220" y2="105" /><line x1="205" y1="105" x2="235" y2="105" />  
 <line x1="205" y1="125" x2="235" y2="125" /><line x1="220" y1="125" x2="220" y2="220" />  
   
 <line x1="380" y1="40" x2="380" y2="100" /><line x1="368" y1="100" x2="392" y2="100" />  
 <line x1="374" y1="112" x2="386" y2="112" /><line x1="380" y1="112" x2="380" y2="220" />  
 <line x1="380" y1="40" x2="500" y2="40" /><line x1="500" y1="40" x2="500" y2="80" />  
 <line x1="485" y1="80" x2="515" y2="80" /><line x1="485" y1="100" x2="515" y2="100" />  
 <line x1="500" y1="100" x2="500" y2="140" />  
 <line x1="485" y1="140" x2="515" y2="140" /><line x1="485" y1="160" x2="515" y2="160" />  
 <line x1="500" y1="160" x2="500" y2="220" /><line x1="380" y1="220" x2="500" y2="220" />  
 <rect x="470" y="92" width="60" height="56" rx="10" stroke-dasharray="5 4" />  
 </g>  
 <g fill="currentColor" font-size="12">  
 <text x="4" y="78">+</text><text x="4" y="130">−</text><text x="2" y="160">12 V</text>  
 <text x="92" y="104">+Q₁</text><text x="92" y="138">−Q₁</text><text x="150" y="119">C₁</text>  
 <text x="182" y="104">+Q₂</text><text x="182" y="138">−Q₂</text><text x="240" y="119">C₂</text>  
 <text x="20" y="252">Parallel: wires join the two top plates, and the two bottom plates</text>  
 <text x="344" y="78">+</text><text x="344" y="130">−</text><text x="342" y="160">12 V</text>  
 <text x="456" y="84">+Q</text><text x="456" y="108">−Q</text><text x="520" y="76">C₁</text>  
 <text x="456" y="144">+Q</text><text x="456" y="168">−Q</text><text x="520" y="172">C₂</text>  
 <text x="538" y="116">isolated island:</text><text x="538" y="132">net charge 0</text>  
 <text x="344" y="252">Series: one route through both; the middle is cut off</text>  
 </g>  
</svg>

#### Parallel: why voltage is shared

1. The supply's $+$ terminal, the top wire, and both top plates are joined metal, so they form **one conductor at one potential**.
2. Likewise the supply's $-$ terminal, the bottom wire, and both bottom plates form one conductor at another potential.
3. The voltage across each capacitor is the difference between those two potentials. That difference is the same for both and equals the supply's $12\ \text{V}$. This is what "parallel shares voltage" means.
4. Apply $Q = CV$ to each capacitor separately:
   - $Q_1 = (2\ \mu\text{F})(12\ \text{V}) = 24\ \mu\text{C}$
   - $Q_2 = (4\ \mu\text{F})(12\ \text{V}) = 48\ \mu\text{C}$

   The charges are *different*, because the voltages are the same and the capacitances differ.
5. The supply must provide both charges: $Q_{\text{total}} = 24 + 48 = 72\ \mu\text{C}$.
6. So $C_{eq} = Q_{\text{total}}/V = 72/12 = 6\ \mu\text{F}$, which equals $C_1 + C_2$.

$$
C_{eq,\ \text{parallel}} = C_1 + C_2
$$

**Sanity picture.** Recall $C = \varepsilon_0 A/d$. Wiring two plate pairs side by side is like one capacitor with area $A_1 + A_2$ and the same gap, so capacitance adds.

#### Series: why charge is shared

1. The supply puts $+Q$ on the top plate of $C_1$. The facing plate of $C_1$ then holds $-Q$, as in any capacitor.
2. The wire joins $C_1$'s lower plate to $C_2$'s upper plate. Together they form an **island**, a piece of conductor touching nothing else. It started with net charge $0$, and charge is conserved. So the island's total must stay $0$:

   $$
   (-Q) + Q_{2,\text{top}} = 0 \;\Rightarrow\; Q_{2,\text{top}} = +Q
   $$
3. Therefore $C_2$'s bottom plate holds $-Q$. Both capacitors carry the **same** $Q$, which is what "series shares charge" means.
4. Voltages follow from $V = Q/C$: $V_1 = Q/C_1$ and $V_2 = Q/C_2$.
5. Potential difference is path-independent, and there is only one route from $+$ to $-$ through the network. So $V_1 + V_2 = 12\ \text{V}$, which gives:

   $$
   Q\left(\frac{1}{C_1} + \frac{1}{C_2}\right) = V \;\Rightarrow\; \frac{1}{C_{eq}} = \frac{1}{C_1} + \frac{1}{C_2}
   $$

   The charge the supply delivers is $Q$, so $C_{eq} = Q/V$.

**Numbers.** $\frac{1}{C_{eq}} = \frac12 + \frac14 = \frac34$, so $C_{eq} = \frac43 = 1.33\ \mu\text{F}$. Then $Q = (1.33\ \mu\text{F})(12\ \text{V}) = 16\ \mu\text{C}$, so $V_1 = 16/2 = 8\ \text{V}$ and $V_2 = 16/4 = 4\ \text{V}$. These add to $12\ \text{V}$ ✓.

**Sanity picture.** Stacking two gaps gives total gap $d_1 + d_2$, and $1/C = d/(\varepsilon_0 A)$. So reciprocals add.

#### Check by energy and by script

Using $U = \tfrac12 CV^2$ (in $\mu\text{J}$ when $C$ is in $\mu\text{F}$):

- Series total: $\tfrac12(1.33)(12^2) = 96\ \mu\text{J}$.
- Sum over parts: $\tfrac12(2)(8^2) + \tfrac12(4)(4^2) = 64 + 32 = 96\ \mu\text{J}$ ✓

```python
C1, C2, V = 2.0, 4.0, 12.0          # uF, uF, volts -> charge in uC, energy in uJ
Cpar = C1 + C2
Cser = 1 / (1/C1 + 1/C2)
Q = Cser * V
print(f"parallel: C={Cpar:.1f} uF, Q1={C1*V:.1f}, Q2={C2*V:.1f} uC")
print(f"series:   C={Cser:.3f} uF, Q={Q:.1f} uC, V1={Q/C1:.1f} V, V2={Q/C2:.1f} V")
print(f"energy:   par={0.5*Cpar*V**2:.1f} uJ, ser={0.5*Cser*V**2:.1f} uJ")
```

Expected output:

```
parallel: C=6.0 uF, Q1=24.0, Q2=48.0 uC
series:   C=1.333 uF, Q=16.0 uC, V1=8.0 V, V2=4.0 V
energy:   par=432.0 uJ, ser=96.0 uJ
```

**Two misconceptions, refuted.**

- *"Series capacitances simply add."* They don't. Series gives $1.33\ \mu\text{F}$, smaller than either part. The adding rule belongs to parallel.
- *"Series capacitors always have equal voltages."* They don't. The voltages were $8\ \text{V}$ and $4\ \text{V}$. What series capacitors share is **charge**, and the smaller capacitor takes the larger voltage. Voltages are equal only in the special case $C_1 = C_2$.

### Faded Example

The general reduction procedure:

```mermaid
flowchart TD
  S["Pick two capacitors"] --> Q{"Are their top plates on one wire AND their bottom plates on one wire?"}
  Q -- yes --> P["Parallel: same V. Add: C = C1 + C2"]
  Q -- no --> R{"Joined through an isolated middle island with nothing else attached?"}
  R -- yes --> T["Series: same Q. 1/C = 1/C1 + 1/C2"]
  R -- no --> U["Neither rule fits: use charge conservation per island plus one potential per wire, and solve"]
  P --> V["Replace the pair by one capacitor, redraw, repeat"]
  T --> V
  V --> W["One capacitor left: Q = Ceq x V. Then unfold back out"]
```

**Problem.** A $12\ \text{V}$ supply feeds $C_1 = 6\ \mu\text{F}$. The other side of $C_1$ is wired to the top plates of both $C_2 = 2\ \mu\text{F}$ and $C_3 = 4\ \mu\text{F}$. Their bottom plates are wired together and return to the supply's $-$ terminal. Find $C_{eq}$ and the charge on each capacitor.

**Step 1 (done for you).** $C_2$ and $C_3$ have their top plates on one wire and their bottom plates on another wire. By the diagram's first test, they are **parallel**.

> [!question] Fill in Steps 2 to 6  
> 2. Replace $C_2$ and $C_3$ by one capacitor $C_{23}$. What is it?  
> 3. $C_1$ and $C_{23}$ are now chained through the middle wire, which touches nothing else. Combine them to get $C_{eq}$.  
> 4. Find the charge $Q$ the supply delivers.  
> 5. Unfold: what are $V_1$ and the voltage across the pair?  
> 6. Split the pair's charge into $Q_2$ and $Q_3$. Then check $Q_2 + Q_3$ against $Q$, and check the total energy.

> [!check]- Answer & Why  
> 2. $C_{23} = 2 + 4 = 6\ \mu\text{F}$, because parallel capacitors add.  
> 3. $\frac{1}{C_{eq}} = \frac16 + \frac16 = \frac13$, so $C_{eq} = 3\ \mu\text{F}$. The pair's wire is an isolated island, so $C_1$ and $C_{23}$ carry equal charge.  
> 4. $Q = C_{eq}V = (3)(12) = 36\ \mu\text{C}$. This is the charge on $C_1$ and also on the combined pair.  
> 5. $V_1 = 36/6 = 6\ \text{V}$ and $V_{23} = 36/6 = 6\ \text{V}$. They add to $12\ \text{V}$ ✓.  
> 6. Both parallel capacitors see $6\ \text{V}$, so $Q_2 = (2)(6) = 12\ \mu\text{C}$ and $Q_3 = (4)(6) = 24\ \mu\text{C}$.
>
> *Why the checks work.* $Q_2 + Q_3 = 36\ \mu\text{C}$ equals the charge on $C_1$. That is conservation of charge on the island between them. Energy: $\tfrac12(3)(144) = 216\ \mu\text{J}$, and $\tfrac12(6)(36) + \tfrac12(2)(36) + \tfrac12(4)(36) = 108 + 36 + 72 = 216\ \mu\text{J}$ ✓.

### Boundary Conditions & Failure Modes

The rules are consequences of two assumptions, so they fail exactly where those assumptions fail.

| Assumption | If it fails | What to do |
| --- | --- | --- |
| **Parallel:** joined plates form one conductor at one potential | A broken or missing wire, or measuring before charge has settled, gives different voltages | Use the rule only for settled, fully wired capacitors |
| **Series:** the middle island started with **net charge zero** | If the capacitors were charged earlier and then chained, the island holds net charge $q_0$, so $Q_2 = Q_1 + q_0$ | Write the island's charge conservation with $q_0$ and solve, using elimination |
| **Series:** the island is **isolated** | A third wire attached to the middle lets charge enter or leave, so the charges differ | Treat each wire as a separate unknown potential and write one charge-conservation equation per island |
| The network reduces by the two rules | Some layouts (a "bridge" between two chains) are neither series nor parallel | Skip the shortcuts and use the general method: one potential per wire, charge conservation per island |

**Two more notes.**

- Each "$C$" may already include a dielectric ($\kappa$). The rules do not care what is between the plates, only that $Q = CV$ holds for each capacitor.
- Everything here describes the *settled* state. How long settling takes, and how charge moves along the wires, is the topic of the next unit.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A $18\ \text{V}$ supply feeds $C_3 = 9\ \mu\text{F}$ in series with a **parallel pair** made of $C_1 = 3\ \mu\text{F}$ and $C_2 = 6\ \mu\text{F}$. The middle wire touches nothing else, and all plates start uncharged. Find:  
> (a) $C_{eq}$,  
> (b) the voltage across $C_3$,  
> (c) the charge on $C_1$.
>
> Then check your answer using conservation of charge.

> [!check]- Answer & Why  
> (a) The pair gives $3 + 6 = 9\ \mu\text{F}$. Chained with $C_3 = 9\ \mu\text{F}$: $\frac{1}{C_{eq}} = \frac19 + \frac19 = \frac29$, so $C_{eq} = 4.5\ \mu\text{F}$.
>
> (b) $Q = (4.5)(18) = 81\ \mu\text{C}$, and this is also the charge on $C_3$. So $V_3 = 81/9 = 9\ \text{V}$. The pair also sees $9\ \text{V}$, since $9 + 9 = 18$.
>
> (c) $Q_1 = (3)(9) = 27\ \mu\text{C}$, and $Q_2 = (6)(9) = 54\ \mu\text{C}$.
>
> *Check:* $Q_1 + Q_2 = 81\ \mu\text{C}$ matches the charge on $C_3$, as conservation of charge on the isolated middle wire requires.
>
> *Why:* the pair is parallel, so it shares voltage. The pair and $C_3$ are in series, so they share charge, and the pair as a whole carries the full $Q$.

> [!question] Transfer: A Metal Slab Between the Plates  
> A parallel-plate capacitor has gap $d = 2\ \text{mm}$ and capacitance $C_0 = 100\ \text{pF}$. An **uncharged** metal slab, $1\ \text{mm}$ thick and the same area as the plates, is slid into the gap without touching either plate.  
> (a) What is the new capacitance?  
> (b) Does it matter whether the slab sits close to the top plate or in the middle of the gap?
>
> *Hint:* recall that a conductor in equilibrium has zero field inside it. Treat each remaining empty gap as a capacitor.

> [!check]- Answer & Why  
> (a) The slab and its two faces form an isolated, uncharged conductor between the plates. This is the series island. The two empty gaps act as two capacitors in series, with gaps $d_1$ and $d_2$ where $d_1 + d_2 = 2 - 1 = 1\ \text{mm}$.
>
> $$
> \frac{1}{C} = \frac{d_1}{\varepsilon_0 A} + \frac{d_2}{\varepsilon_0 A} = \frac{d_1 + d_2}{\varepsilon_0 A} = \frac{1\ \text{mm}}{\varepsilon_0 A}
> $$
>
> Since $C_0 = \varepsilon_0 A/(2\ \text{mm}) = 100\ \text{pF}$, we get $\varepsilon_0 A/(1\ \text{mm}) = 200\ \text{pF}$. So $C = 200\ \text{pF}$.
>
> (b) **No.** Only the total empty gap $d_1 + d_2$ matters, not how it is split. The capacitance doubles wherever the slab sits.
>
> *Why this fits the boundary conditions:* the slab is uncharged and isolated, so the island rule holds and the same $Q$ is on both gaps. If the slab touched a plate, or carried net charge, the series rule would no longer apply.

### Retention Anchors

**Decision triggers**

| You see | Say to yourself | Rule |
| --- | --- | --- |
| Two capacitors joined at **both** plate pairs (same two wires) | They are at the same voltage | $C = C_1 + C_2$; charges split $Q_i = C_iV$ |
| A chain, with an isolated, initially neutral island between | They carry the same charge | $1/C = 1/C_1 + 1/C_2$; voltages split $V_i = Q/C_i$ |
| Neither pattern fits | Go back to the two basics | One potential per wire, and conservation of charge on each island |

**Invariants to hold onto**

- Parallel: **voltage is the same** and charges add.
- Series: **charge is the same** and voltages add.
- Reduce step by step, then **unfold backward** to find each capacitor's $Q$ and $V$.
- Checks that always work: voltages around a chain add to the supply voltage, and $\sum \tfrac12 C_iV_i^2 = \tfrac12 C_{eq}V^2$.

**Error traps**

- Adding capacitances in a series chain. Series $C_{eq}$ is smaller than the smallest capacitor.
- Assuming equal voltages in series. Equal charge is what is shared, and the smaller $C$ gets the larger $V$.
- Assuming equal charge in parallel. Equal voltage is what is shared.
- Forgetting to take the reciprocal at the end of $\frac{1}{C_{eq}} = \frac{1}{C_1} + \frac{1}{C_2}$.
- Using the series rule when the middle island was pre-charged or has a third wire attached.

**Spiral links.** Equal series charge comes directly from conservation of charge (ch01.it01) applied to an isolated island. Shared parallel voltage comes from a joined conductor being one equipotential (ch02.it04). The next unit follows charge in motion and asks how long a chain of this kind takes to settle.
