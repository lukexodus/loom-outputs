## Chapter 4 Synthesis: Enzymes: Catalysis, Kinetics, and Inhibition

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Active site fits the transition state"] --> B["Barrier Ea drops"]
  B --> C["Forward and reverse both speed up"]
  C --> D["Equilibrium reached sooner, K unchanged"]
  D --> E["Direction set by Q versus K in the cell"]
  B --> F["Per-enzyme speed kcat rises"]
  F --> G["E + S ⇌ ES → E + P"]
  G --> H["More S fills more E, so ES rises"]
  H --> I["v levels off at Vmax = kcat x E total"]
  G --> J["Km = S at half of Vmax"]
  I --> K["kcat/Km ranks substrates"]
  J --> K
  G --> L["Inhibitor drains one state into a dead end"]
  L --> M["Binds E: competitive, Km app rises, Vmax same"]
  L --> N["Binds ES: uncompetitive, Vmax and Km both fall"]
  L --> O["Binds E and ES equally: noncompetitive, Vmax falls"]
  L --> P["Covalent: active E total shrinks over time"]
  M --> Q["High S rescues activity"]
  N --> R["More S makes inhibition worse"]
  O --> S["Retained fraction is flat across S"]
  P --> T["Not reversed by S or dilution"]
  U["Regulation changes active enzyme or its shape"] --> V["Allostery: T and R shift the S curve"]
  U --> W["Feedback: end product slows an early step"]
  U --> X["pH and temperature set how much enzyme works"]
  X --> I
  P --> I
  V --> G
  W --> G
```

**How to read it:** the top chain is *why* catalysis works, the middle is *how fast* it runs, and the bottom branches are *what can change that speed*. Every inhibitor and every regulator acts by changing which enzyme states exist or how many working enzymes there are.

### Side-by-Side Discrimination Table

**Table A: Inhibition types**

|  | Competitive | Noncompetitive (pure) | Uncompetitive | Irreversible (covalent) |
| --- | --- | --- | --- | --- |
| **Binds** | Free E, at the active site | E and ES equally | ES only | Enzyme, by a covalent bond |
| **$V_{max}$** | Unchanged | Falls | Falls | Falls (like less enzyme) |
| **Apparent $K_m$** | Rises | Unchanged | Falls | Unchanged |
| **Effect of more [S]** | Rescues activity | No rescue; fraction retained is flat | Makes inhibition worse | No rescue |
| **Reversed by dilution?** | Yes | Yes | Yes | No |
| **Time-dependent?** | No | No | No | Yes, grows with preincubation |
| **Common failure mode** | Saying it lowers $V_{max}$ | Expecting substrate to help | Expecting it to look like competitive | Calling it reversible because the curve looks like noncompetitive |

*Mixed inhibitors* bind E and ES with different strengths, so $K_m$ shifts modestly up (if $a_E > a_{ES}$) or down (if $a_E < a_{ES}$). Pure noncompetitive is the idealized case.

**Table B: Other confusable pairs**

| Pair | Use the first when… | Use the second when… | Failure mode |
| --- | --- | --- | --- |
| **$E_a$ vs ΔG** | Asking how *fast* a reaction goes | Asking where it *ends up* (K) | Thinking a lower barrier makes an unfavorable reaction favorable |
| **$K_m$ vs $k_{cat}$** | Asking *where* the curve bends (an [S] value) | Asking *how high* per enzyme it can go (a speed) | "Lower $K_m$ means faster" |
| **$V_{max}$ vs $k_{cat}$** | Comparing assays with the same enzyme amount | Comparing different enzymes | Forgetting $V_{max} = k_{cat}[E]_{total}$ and mismatching nM and µM |
| **$k_{cat}/K_m$ vs $K_m$ alone** | Ranking substrates for one enzyme | Locating half-saturation | Using $K_m$ alone to rank speed |
| **Competitive inhibitor vs allosteric effector** | The molecule blocks the active site, and S can out-compete it | The molecule shifts T and R shapes, and the curve moves left or right | Treating feedback as simple active-site blocking |
| **Inhibition vs denaturation** | A molecule is bound and removal restores activity | Enzyme is unfolded, so fewer working molecules remain | Both can lower $V_{max}$ with $K_m$ unchanged |

### Interleaved Practice Set

> [!question] Problem 1: Barrier, direction, and a broken enzyme  
> An enzyme catalyzes a reaction with $\Delta G^\circ = +8$ kJ/mol at 25 °C, so $K \approx 0.04$. It lowers the barrier by 40 kJ/mol. In the cell, $Q \approx 0.004$.
>
> (a) Roughly how much faster is the catalyzed reaction than the uncatalyzed one?  
> (b) Does the reaction run forward in the cell? Is it the enzyme that makes this happen?  
> (c) A mutation breaks the contacts that bind the transition state, so the enzyme now lowers the barrier by only 28.6 kJ/mol. What happens to the speed, to K, and to the kinetic parameters at the same enzyme amount?

> [!check]- Answer & Why  
> (a) 40 kJ/mol is about $40 / 5.7 \approx 7$ factors of ten, so about $10^7$-fold.
>
> (b) Yes, it runs forward, because $Q < K$ (0.004 is ten times below 0.04). The *cell's concentrations* set the direction. The enzyme only speeds up how fast the mixture moves toward equilibrium. A reaction with positive ΔG° goes forward here because the cell keeps its products low. The enzyme does not supply energy.
>
> (c) The barrier lowering falls by $40 - 28.6 = 11.4$ kJ/mol, which is two factors of ten, so the enzyme is about 100-fold slower than wild type. K is unchanged, because the reactant and product energies did not move. Per-enzyme speed ($k_{cat}$) falls about 100-fold, so $V_{max}$ falls about 100-fold at the same $[E]_{total}$. Nothing was added, so this is not inhibition. A $V_{max}$ drop alone does not tell you *why* the enzyme works worse.

> [!question] Problem 2: Reading a curve, then adding a competitor  
> An enzyme at 5 nM total concentration has $V_{max} = 2.0$ µM/s and $K_m = 20$ µM.
>
> (a) Find $k_{cat}$ and $k_{cat}/K_m$. Is the second value plausible?  
> (b) A competitive inhibitor is added at $[I] = 3K_i$. What is $K_m^{app}$, and what is the rate at $[S] = 80$ µM with and without the inhibitor?  
> (c) What $[S]$ gets the inhibited enzyme to about 96% of $V_{max}$?  
> (d) The enzyme concentration is doubled to 10 nM with the inhibitor still present. What happens to $V_{max}$, $K_m^{app}$, and the rate at 80 µM?

> [!check]- Answer & Why  
> (a) Convert units first: 5 nM = 0.005 µM, so $k_{cat} = 2.0 / 0.005 = 400\ \text{s}^{-1}$. Then $k_{cat}/K_m = 400\ \text{s}^{-1} / 20\ \text{µM} = 2 \times 10^7\ \text{M}^{-1}\text{s}^{-1}$. That is below the diffusion ceiling of about $10^8$–$10^9$, so it is plausible.
>
> (b) $K_m^{app} = 20 \times (1 + 3) = 80$ µM. At $[S] = 80$ µM: without inhibitor, $v = 2.0 \times 80 / (20 + 80) = 1.6$ µM/s. With inhibitor, $v = 2.0 \times 80 / (80 + 80) = 1.0$ µM/s.
>
> (c) $V_{max}$ is unchanged, so use $v = 0.96 V_{max}$ → $[S] = 24 \times K_m^{app} \approx$ 1,900 µM. For example, at 2,000 µM: $v = 2.0 \times 2000 / 2080 \approx 1.92$ µM/s, about 96%. This is why competitive inhibition is "rescued" by substrate.
>
> (d) $V_{max}$ doubles to 4.0 µM/s. $K_m^{app}$ stays 80 µM, because enzyme amount does not move $K_m$. At 80 µM, $v = 4.0 \times 80/160 = 2.0$ µM/s.

> [!question] Problem 3: Two drugs, two fingerprints  
> An enzyme without drug has $V_{max} = 100$ and $K_m = 10$ µM (arbitrary rate units).
>
> - **Drug A:** $V_{max} = 50$, $K_m = 5$ µM.
> - **Drug B:** $V_{max} = 50$, $K_m = 10$ µM.
>
> (a) Classify Drug A and say how it binds.  
> (b) Compare the fraction of activity Drug A retains at $[S] = 10$ µM and at $[S] = 100$ µM. What does that mean if substrate is piling up in the cell?  
> (c) Drug B could be noncompetitive or irreversible. Name two experiments that separate them.

> [!check]- Answer & Why  
> (a) Both parameters fall by the same factor of 2, so Drug A is **uncompetitive**. It binds only the ES complex, with $a_{ES} = 2$.
>
> (b) At $[S] = 10$: uninhibited $v = 100 \times 10/20 = 50$, inhibited $v = 50 \times 10/15 \approx 33.3$, so about 67% retained. At $[S] = 100$: uninhibited $v \approx 90.9$, inhibited $v = 50 \times 100/105 \approx 47.6$, so about 52% retained. Retention *drops* as [S] rises and approaches 50% at saturation. More substrate means more ES, and ES is the state the drug binds. If substrate accumulates, this drug gets *more* effective, which is the opposite of competitive inhibition.
>
> (c) (1) **Dilution or removal of free drug:** activity returns for a reversible noncompetitive inhibitor but not for a covalent one. (2) **Preincubation time:** covalent inhibition grows with longer preincubation, while reversible binding reaches its effect quickly and stays there. Raising [S] does not distinguish them, since neither is rescued.

> [!question] Problem 4: A drop in $V_{max}$ with nothing added  
> A student warms an enzyme to 55 °C for 10 minutes, cools it back to 25 °C, and assays it. Compared with an unheated sample, $V_{max}$ is 40% as high and $K_m$ is unchanged. No inhibitor was ever added.
>
> (a) What happened to the enzyme population?  
> (b) Which inhibition pattern does this resemble, and why?  
> (c) If the student assayed directly at 55 °C and plotted activity against temperature, what shape would the curve have, and why?  
> (d) If the pH had instead been moved briefly outside the enzyme's window and then restored, would you expect the same permanent loss?

> [!check]- Answer & Why  
> (a) About 60% of the molecules unfolded and are now inactive. The survivors behave as before.
>
> (b) It resembles noncompetitive or irreversible inhibition: $V_{max}$ falls and $K_m$ stays put, because $V_{max} = k_{cat}[E]_{active}$ and only $[E]_{active}$ changed. Each working enzyme still has the same $k_{cat}$ and $K_m$. Substrate cannot rescue it, and dilution will not bring it back.
>
> (c) The curve rises, peaks, and then falls. Heat speeds up every working enzyme, but past some point more enzymes unfold than the speedup can offset. So "hotter is faster" holds only while the enzyme stays intact.
>
> (d) Usually no. pH changes the protonation state of catalytic groups, and when the pH returns to the window the groups return to the right form and activity recovers, as long as the protein did not unfold. Unfolding by heat is what makes the loss persist.

### Novel Transfer Challenge

> [!question] Designing a drug that looks like the transition state  
> Researchers want to block an enzyme X. At 25 °C, X lowers its reaction's barrier by 34 kJ/mol, and its substrate has $K_m = 100$ µM. They design a stable molecule, **TSA-1**, shaped like the reaction's *transition state*, which a stable molecule cannot actually be but can be made to resemble.
>
> In the lab, adding 1 nM TSA-1 raises the apparent $K_m$ to 1,100 µM, and $V_{max}$ does not change.
>
> (a) What type of inhibitor is TSA-1?  
> (b) Find $K_i$.  
> (c) Explain why a molecule shaped like the transition state should bind so tightly. Compare $K_i/K_m$ with the speedup from the barrier drop.  
> (d) A cell supplies substrate at a constant rate. Could a rise in substrate fully overcome 1 nM TSA-1? What is the practical consequence?  
> (e) Does TSA-1 change the equilibrium of the reaction? Will activity recover if the drug washes out?

> [!check]- Answer & Why  
> (a) Competitive: $K_m^{app}$ rises while $V_{max}$ is unchanged.
>
> (b) $K_m^{app} = K_m(1 + [I]/K_i)$ gives $1100 = 100 \times (1 + [I]/K_i)$, so $[I]/K_i = 10$. With $[I] = 1$ nM, $K_i = 0.1$ nM.
>
> (c) The active site is built to grip the *peak* arrangement. That is how it lowers the barrier. A molecule that mimics the peak gets contacts the real substrate only gets at the top of the climb. The speedup is $10^{34/5.7} \approx 10^6$. The ratio $K_i/K_m = 0.1\ \text{nM} / 100\ \text{µM} = 10^{-6}$ matches. This tightness-equals-speedup match is an idealization that works best when the analog copies the transition state closely, so treat it as a rough guide and not an exact law.
>
> (d) In principle yes, because competitive inhibition fades at high [S]. In practice, reaching 90% of $V_{max}$ needs $[S] = 9 \times K_m^{app} \approx 9.9$ mM, which a cell may never reach. So flux through this step stays strongly suppressed unless the substrate pools very high.
>
> (e) No. K is set by ΔG, and the drug changes only the speed at which the enzyme works. Binding is reversible, so activity returns once the drug is removed. A *covalent* version of the same shape would not wash out, and its effect would grow with preincubation time.
