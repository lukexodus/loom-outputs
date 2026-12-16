## Chapter 3 Synthesis: Passive Transport: Diffusion, Osmosis, and Facilitated Movement

The chapter in one line: **random motion moves things down gradients, and the membrane decides which things can move and how fast.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Thermal collisions"] --> B["Random walk of each particle"]
    B --> C["Net flux down a concentration gradient"]
    C --> D{"Membrane in the way: can this particle cross?"}
    D -->|"Yes, through lipid"| E["Simple diffusion: flux proportional to concentration"]
    D -->|"Yes, through a protein"| F["Facilitated diffusion"]
    D -->|"Effectively no"| G["Impermeant solute stays on its side"]
    F --> H["Channel: gated, selective pore"]
    F --> I["Carrier: alternating access"]
    I --> J["Limited number of carriers: saturation and competition"]
    E --> K["Permeant solute evens out over time"]
    H --> K
    J --> K
    K --> L["Net solute flux reaches zero, motion continues"]
    G --> M["Water moves toward the side with more particles"]
    M --> N["Tonicity: final cell volume"]
    K -.->|"sets the time course of volume change"| N
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first idea when... | Use the second idea when... | Failure mode to avoid |
| --- | --- | --- | --- |
| **Zero net flux** vs **zero motion** | Traffic is equal in both directions | Practically never, since thermal motion continues | Saying molecules stop at equilibrium |
| **Osmolarity** vs **tonicity** | You are counting all dissolved particles | You are predicting final cell volume | Calling every isosmotic solution isotonic |
| **Simple diffusion** vs **carrier transport** | $J/C$ stays constant | $J/C$ falls as $C$ rises, toward a plateau | Judging from a narrow, low-concentration range |
| **Channel** vs **carrier** | A pore is open to let selected solutes through | A protein changes shape, alternating which side its site faces | Thinking either one supplies energy |
| **Saturation** vs **equilibrium** | Carriers are all busy and flux is at $J_{max}$ | Net flux is zero (for uncharged solutes, equal concentrations) | Reading a plateau as "the gradient is gone" |
| **Competitor** vs **fewer carriers** | $K_t$ rises and $J_{max}$ is unchanged | $J_{max}$ falls and $K_t$ is unchanged | Testing at only one concentration |
| **Facilitated** vs **active transport** | Net movement is downhill | Energy coupling drives net movement uphill | Assuming that needing a protein means needing energy |

For ions, "downhill" means down the **electrochemical** gradient, which includes voltage as well as concentration.

### Interleaved Practice Set

Commit to an answer before opening each one.

> [!question] Problem 1: The slowed burst  
> Red blood cells are placed in 300 mM urea, with no other outside solute. They swell and burst. You repeat the experiment with a drug that blocks their urea transporter. Some urea can still leak slowly through the lipid. What changes, and what stays the same?

> [!check]- Answer & Why  
> **The cells swell more slowly, but they still burst if you wait long enough.**
>
> - Blocking the transporter removes a fast route, so urea enters more slowly.
> - The direction urea tends to move is unchanged, because the gradient is unchanged.
> - Urea is still permeant, so it cannot hold water outside in the long run. The cell's trapped solutes keep drawing water in.
>
> **Trap:** "Blocked transporter means protected cell." That would require urea to be effectively impermeant over the time you are watching.

> [!question] Problem 2: What did the chemical do?  
> Uptake of solute Y into cells (inside near zero) is measured with and without chemical Z.
>
| Outside Y (mM) | Flux without Z | Flux with Z |
| --- | --- | --- |
| 2 | 50 | 25 |
| 6 | 75 | 50 |
| 18 | 90 | 75 |
>
> Without Z, find $J_{max}$ and $K_t$. Then decide whether Z acts as a competitor or reduces the number of working carriers.

> [!check]- Answer & Why  
> **Without Z:** $J_{max} = 100$ and $K_t = 2$ mM. The flux is 50% of 100 at 2 mM, 75% at $3K_t = 6$ mM, and 90% at $9K_t = 18$ mM.
>
> **With Z:** half-maximum (50) now occurs at 6 mM, and 75 occurs at 18 mM, which is three times the new $K_t$. So $K_t = 6$ mM and $J_{max}$ is still 100. **Z behaves as a competitor.**
>
> Halving the number of carriers would also give 25 at 2 mM, but it would give only 45 at 18 mM. The high-concentration point separates the two explanations.

> [!question] Problem 3: More doors, bigger room  
> A nutrient has $D = 500\ \mu\text{m}^2/\text{s}$ inside cells. Estimate the diffusion time over 10 µm and over 1 mm. A researcher proposes fixing slow delivery to the center of a 1 mm cell by adding many more carriers to its membrane. Will this work?

> [!check]- Answer & Why  
> Using $t \approx L^2/(2D)$:
>
> - For 10 µm: $100 / 1000 = 0.1$ s.
> - For 1 mm (1000 µm): $10^6 / 1000 = 1000$ s, or about 17 minutes.
>
> **Adding carriers will not remove this delay.** Carriers speed up crossing the membrane. After that, the nutrient still has to random-walk through the interior. A distance 100 times longer takes $100^2 = 10{,}000$ times as long.

> [!question] Problem 4: Movement at a standstill  
> A cell has 5 mM glucose both inside and outside, and glucose crosses only through a uniporter. You add a trace of radioactively labeled glucose outside. Assume the cell does not metabolize glucose. Does any label enter, even though $\Delta G = 0$ for glucose overall?

> [!check]- Answer & Why  
> **Yes.** Carriers keep cycling in both directions. Outside carriers sometimes pick up a labeled molecule, while at first there is almost no label inside to be carried back.
>
> So there is a **net flux of label** inward but **no net flux of total glucose**. Each labeled molecule that enters is balanced on average by an unlabeled one leaving. This continues until the labeled fraction is the same on both sides.

### Novel Transfer Challenge

> [!question] Protecting cells before freezing  
> A lab loads cells with glycerol to protect them during freezing. The cells start in 300 mOsm salt solution (treat the salt as impermeant). They are moved into a large bath of the **same salt plus 600 mM glycerol**. Water crosses much faster than glycerol.
>
> Cell type A takes up glycerol only through the lipid. Cell type B also has a glycerol transport protein.
>
> 1. Describe the volume of a type A cell over time.
> 2. How does type B differ?
> 3. After loading is complete, the cells are moved straight back into salt solution without glycerol. Which type is at greater risk of bursting?
> 4. How would you test whether B's extra route can be saturated?

> [!check]- Answer & Why  
> **1. Type A shrinks, then slowly recovers.** The bath starts at 900 mOsm against 300 inside, so water leaves quickly. In an idealized cell, volume heads toward one third of the start, although slow glycerol entry keeps it from getting quite that low. Glycerol then enters, water follows, and volume returns to the **original** value. Only the salt is impermeant, and it matches the starting condition.
>
> **2. Type B shrinks less and recovers sooner.** It reaches the **same final volume**, because the protein changes the speed and not the equilibrium.
>
> **3. Type A is at greater risk.** Both now hold about 600 mM glycerol plus 300 mOsm of other particles, facing 300 mOsm outside. Water rushes in first. An ideal cell would head toward three times its volume if no glycerol left. Type B releases glycerol faster, so its peak swelling is smaller. Whether either one actually bursts depends on how far its membrane can stretch and how fast glycerol leaves.
>
> **4. Measure initial glycerol influx at many outside concentrations**, starting with no glycerol inside, and subtract the lipid-only flux (type A serves as the control if the cells are otherwise alike). A plateau indicates a saturable route. A line suggests that it does not saturate over the tested range, as is common for channels, but it could also be a carrier with a $K_t$ far above that range.
>
> **The transferable idea:** permeant solutes control the *temporary* volume change, while impermeant solutes control the *final* volume. Transport proteins change how long "temporary" lasts.
