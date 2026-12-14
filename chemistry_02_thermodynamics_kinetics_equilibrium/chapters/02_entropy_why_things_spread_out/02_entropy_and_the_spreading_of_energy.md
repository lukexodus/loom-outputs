## Entropy and the Spreading of Energy

### Advance Organizer

**The problem this unit solves.** Put a hot block against a cold block and heat flows from hot to cold, never the reverse. The first law (ch01.it01) cannot explain this. It only says energy is conserved, and a cold-to-hot flow would conserve energy just as well. Something other than energy accounting must pick the direction.

**Where this fits.** Chapter 2 builds toward predicting which changes happen on their own. Unit ch02.it01 gave you the counting tool: microstates and multiplicity. This unit turns that count into a number called entropy and uses it to explain why energy spreads. Later units apply the same idea to chemical systems.

**Quick refreshers (one line each):**

- **ch02.it01:** A *microstate* is one exact arrangement of the particles' energy. A *macrostate* is a coarse description, and its multiplicity $W$ is the number of microstates that produce it. The macrostate with the largest $W$ dominates.
- **ch00.it06:** $\ln$ is the inverse of $e^x$, and $\ln(a\times b)=\ln a+\ln b$, so products turn into sums.
- **ch01.it01:** A *system* is the part you track. Here it is two blocks with nothing entering or leaving, so total energy is fixed.

**Three ideas to build:**

1. Sharing energy packets among particles.
2. Boltzmann entropy $S = k_B \ln W$.
3. Multiplicities multiply, but entropies add.

---

> [!question] Entry Prediction  
> Two identical metal blocks are touching and sealed off from everything else. Block A starts hot and block B starts cold. The total energy of the pair is fixed. Predict what happens:  
> (a) Energy flows from B to A, so A gets hotter.  
> (b) Energy flows from A to B until the blocks share it equally, then net flow stops.  
> (c) Nothing happens, because energy is conserved.
>
> Commit to one and write a one-sentence reason before reading on.

> [!check]- Answer & Why  
> **(b).** Choice (c) confuses "conserved" with "frozen." Energy can move around inside the pair while the total stays constant. Choice (a) also conserves energy, so the first law cannot rule it out. What rules it out is counting. Far more microstates correspond to energy spread across both blocks than to energy piled into one, and this unit shows how to count them.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 (Concrete): energy as packets on particles

In ch00.it04 you saw that a block's thermal energy is the motion of its atoms. Atoms vibrate, and their vibrational energy comes in steps. We model each step as one identical **energy packet**. A particle can hold 0, 1, 2, ... packets. Because the packets are identical, a microstate is only the list of how many packets each particle holds.

A block with 2 particles and 4 packets could be in the microstate (3, 1), meaning particle 1 holds 3 and particle 2 holds 1. It differs from (1, 3), because different particles hold the energy.

**Worked Example 1: counting one block (2 particles).**

| Packets $q$ | All ways to give them to (P1, P2) | $W$ |
| --- | --- | --- |
| 0 | (0,0) | 1 |
| 1 | (1,0), (0,1) | 2 |
| 2 | (2,0), (1,1), (0,2) | 3 |
| 3 | (3,0), (2,1), (1,2), (0,3) | 4 |
| 4 | (4,0), (3,1), (2,2), (1,3), (0,4) | 5 |

*Why the pattern:* P1 can take anything from 0 to $q$ packets, which is $q+1$ choices. Whatever remains goes to P2, so P2 has no choice. For a 2-particle block, $W = q+1$.

#### Step 2 (Representational): two blocks sharing 4 packets

**Worked Example 2.** Blocks A and B each have 2 particles, and the pair holds 4 packets in total. A *split* $(q_A, q_B)$ is a macrostate. A starts "hot" with all 4 packets, $(4,0)$, and B starts "cold" with none.

For each split, A and B choose their microstates independently, so by the multiplication rule $W = W_A \times W_B$.

| Split $(q_A,q_B)$ | $W_A$ | $W_B$ | $W=W_A W_B$ | Share of all 35 |
| --- | --- | --- | --- | --- |
| (4,0) | 5 | 1 | **5** | 14.3% |
| (3,1) | 4 | 2 | **8** | 22.9% |
| (2,2) | 3 | 3 | **9** | 25.7% |
| (1,3) | 2 | 4 | **8** | 22.9% |
| (0,4) | 1 | 5 | **5** | 14.3% |

The $W$ column sums to $5+8+9+8+5=35$ microstates in all.

(svg_diagram) The bar chart below shows the $W$ column. The tallest bar marks the even split.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 250" role="img" aria-labelledby="t1">  
 <title id="t1">(svg_diagram) Number of ways W for each split of 4 energy packets between block A and block B</title>  
 <line x1="20" y1="190" x2="365" y2="190" stroke="#444" stroke-width="1.5" />  
 <rect x="30" y="110" width="50" height="80" fill="`#4a7ab5`" />  
 <rect x="100" y="62" width="50" height="128" fill="`#4a7ab5`" />  
 <rect x="170" y="46" width="50" height="144" fill="`#d98a2b`" />  
 <rect x="240" y="62" width="50" height="128" fill="`#4a7ab5`" />  
 <rect x="310" y="110" width="50" height="80" fill="`#4a7ab5`" />  
 <g font-family="sans-serif" font-size="13" text-anchor="middle" fill="#222">  
 <text x="55" y="103">5</text>  
 <text x="125" y="55">8</text>  
 <text x="195" y="39">9</text>  
 <text x="265" y="55">8</text>  
 <text x="335" y="103">5</text>  
 <text x="55" y="208">(4,0)</text>  
 <text x="125" y="208">(3,1)</text>  
 <text x="195" y="208">(2,2)</text>  
 <text x="265" y="208">(1,3)</text>  
 <text x="335" y="208">(0,4)</text>  
 <text x="190" y="235">split (packets in A, packets in B)</text>  
 </g>  
</svg>

**Reading the result.** The pair wanders among all 35 microstates, and each is equally likely. Over time it spends a fraction of its time in each split proportional to $W$. The start, $(4,0)$, holds only 5 of the 35 microstates. The system leaves it quickly and spends most of its time at or near $(2,2)$. Seen from outside, this looks like energy flowing from hot A to cold B until the sharing is even.

#### Step 3 (Abstract): turning the count into entropy

Counting works, but $W$ becomes astronomically large for real objects and multiplies when systems combine. **Boltzmann entropy** fixes both problems:

$$
S = k_B \ln W
$$

Here $k_B = 1.381\times10^{-23}\ \text{J/K}$ is a conversion constant (Boltzmann's constant). Because $\ln W$ is a pure number, entropy has units of J/K, energy per kelvin.

**Why a logarithm?** Independent parts have multiplying multiplicities, $W = W_A W_B$. The log rule turns that into adding entropies:

$$
S = k_B\ln(W_A W_B) = k_B\ln W_A + k_B\ln W_B = S_A + S_B
$$

**Worked check at $(2,2)$:** $W_A = W_B = 3$.

- $S_A = S_B = (1.381\times10^{-23})(\ln 3) = (1.381\times10^{-23})(1.099) = 1.52\times10^{-23}$ J/K.
- Sum: $3.03\times10^{-23}$ J/K.
- Directly: $k_B\ln 9 = (1.381\times10^{-23})(2.197) = 3.03\times10^{-23}$ J/K. ✓

**Applied to the flow.** At $(4,0)$, $S = k_B\ln 5 = 2.22\times10^{-23}$ J/K. At $(2,2)$, $S = 3.03\times10^{-23}$ J/K. The combined $S$ of the two blocks is larger at the likeliest split, so "energy spreads" and "combined $S$ rises" are the same statement.

---

#### Faded Example A (you complete the steps)

Now use two blocks of 3 particles each sharing 6 packets. The single-block counts are given:

| $q$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $W$ (3 particles) | 1 | 3 | 6 | 10 | 15 | 21 | 28 |

Start: $(6,0)$, so $W = 28\times 1 = 28$. *(Given.)*

> [!question] Faded A, Step 1  
> Find the combined $W$ for the splits $(5,1)$ and $(4,2)$. Name the operation you use to combine the two blocks.

> [!check]- Answer & Why  
> $(5,1)$: $21\times 3 = 63$. $(4,2)$: $15\times 6 = 90$. You **multiply** because A's microstate and B's microstate are chosen independently, so every A-arrangement pairs with every B-arrangement. Moving one packet off the hot block already raises $W$ from 28 to 63.

> [!question] Faded A, Step 2  
> The splits $(3,3)$, $(2,4)$, $(1,5)$ and $(0,6)$ remain. Find the combined $W$ for $(3,3)$. Then compute $S$ at $(6,0)$ and at $(3,3)$ using $k_B = 1.381\times10^{-23}$ J/K, and state which is larger.

> [!check]- Answer & Why  
> $(3,3)$: $10\times10 = 100$.
>
> - $S(6,0) = k_B\ln 28 = (1.381\times10^{-23})(3.332) = 4.60\times10^{-23}$ J/K.
> - $S(3,3) = k_B\ln 100 = (1.381\times10^{-23})(4.605) = 6.36\times10^{-23}$ J/K.
>
> The even split has the larger $S$. As a check, $2\times k_B\ln 10 = 2\times 3.18\times10^{-23} = 6.36\times10^{-23}$ J/K, so the entropies of the two blocks add. The 462 microstates in total split as $28+63+90+100+90+63+28$.

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

```mermaid
flowchart TD
  A["Total energy fixed (first law)"] --> B["Many ways to share identical packets"]
  B --> C["Count W for each split of packets"]
  C --> D["Even split has the largest W"]
  D --> E["Over time the pair is found near the even split"]
  E --> F["Observed: energy flows hot to cold, then net flow stops"]
```

**Why bigger blocks make the flow one-way.** Compare the peak $W$ with the all-in-A start for blocks of equal size:

| Particles per block | Packets | $W$ at all-in-A start | $W$ at even split | Peak ÷ start |
| --- | --- | --- | --- | --- |
| 2 | 4 | 5 | 9 | 1.8 |
| 3 | 6 | 28 | 100 | 3.6 |
| 4 | 8 | 165 | 1225 | 7.4 |

The ratio roughly doubles each time a particle is added to each block. Real blocks hold about $10^{23}$ particles, so the even split outnumbers the lopsided one by a ratio with an astronomical number of digits. For a real block, "likeliest" in practice means "certain."

#### Direction versus speed (kinetic vs thermodynamic control)

Counting tells you which end state is likeliest. It does not tell you how fast the system gets there, because that depends on the route the energy takes.

| Setup | Route for energy | Time to reach the even split | Final macrostate |
| --- | --- | --- | --- |
| Blocks pressed together | Direct contact | Fast | Even split |
| Blocks separated by a thin poor conductor | Narrow, slow route | Slow | Same even split |

When the *route* decides the outcome, we call it **kinetic control**. When the *likeliest end state* decides it, we call it **thermodynamic control**. For two blocks the end state is the same either way. In later chapters, chemical reactions that can form more than one product reveal the difference. A quick route can yield one product before the system has had time to reach the likeliest arrangement.

#### Misconception 1: "Entropy just means visible messiness"

> [!question] Predict  
> In the 2+2 system, which looks "tidier": the lopsided split $(4,0)$ or the even split $(2,2)$? Which has the larger $S$?

> [!check]- Answer & Why  
> **Refute.** The even split looks tidier, since the blocks match, yet it has the larger $W$ (9 vs 5) and therefore the larger $S$. If entropy meant visible mess, the matched, even state would score *lowest*. Entropy counts microstates, not how an arrangement looks.
>
> **Repair.** Entropy measures how many exact particle-level arrangements fit a described situation. A situation that can be realized in more ways has higher entropy, however neat it looks.

#### Misconception 2: "Entropy is a form of energy"

> [!question] Predict  
> In Worked Example 2, the pair's total energy is 4 packets at every step. $W$ rises from 5 to 9 over the same steps. Could $W$ or $S$ be a stored form of energy?

> [!check]- Answer & Why  
> **Refute.** Energy stays constant (4 packets) while $S$ goes from $2.22\times10^{-23}$ to $3.03\times10^{-23}$ J/K. A quantity that changes while the energy is constant cannot be energy, and its units (J/K) differ from energy's (J).
>
> **Repair.** Energy is *how much* there is to share. Entropy is a count of the *ways* it can be shared. Fixed energy can be shared in more or fewer ways.

#### Misconception 3: "Once energy is evenly shared, nothing is happening"

> [!question] Predict  
> The 2+2 pair sits at $(2,2)$. Does energy keep moving?

> [!check]- Answer & Why  
> **Refute.** Packets keep hopping between particles, and the microstate changes constantly. The pair also visits $(3,1)$ and $(1,3)$ regularly, since each holds 8 of 35 microstates (about 23% each).
>
> **Repair.** The even split is an *equilibrium macrostate* because it is the likeliest one and the pair keeps returning to it, not because motion stops. Fluctuations are large for 4 packets and vanishingly small for $10^{23}$ particles.

#### Boundary conditions

- $S=k_B\ln W$ assumes that all accessible microstates are **equally likely**.
- The energy-packet model is simplified. It counts only how energy is shared, which is enough for heat flow.
- The "likeliest split" argument fits an isolated pair with fixed total energy and equal-sized blocks.
- Small systems fluctuate. A reliable one-way flow needs a huge number of particles.
- Counting gives **direction**, not **speed**.

---

### Contrasting Cases

|  | Case 1: 2+2, 4 packets | Case 2: 3+3, 6 packets | Case 3: Slow contact | Non-example: "A's own $S$ must rise" |
| --- | --- | --- | --- | --- |
| Start | $(4,0)$, $W=5$ | $(6,0)$, $W=28$ | $(4,0)$ | $(4,0)\to(2,2)$ |
| End | $(2,2)$, $W=9$ | $(3,3)$, $W=100$ | $(2,2)$, $W=9$ |  |
| Combined $S$ | up | up | up (slowly) | up |
| What matters | Likeliest split | Same, with a stronger peak | End state is the same; route is slower | A's $W$ falls from 5 to 3, B's rises from 1 to 3 |
| Lesson | Energy spreads | Bigger systems favor spreading more strongly | Counting predicts direction, not speed | One part's $S$ may fall if the combined $S$ rises |

**What the non-example shows.** Block A's own $W$ *drops* (5 to 3) as it loses energy, so $S_A$ decreases. Block B's $W$ rises from 1 to 3 and $S_B$ increases. The product $W_AW_B$ goes from $5\times1=5$ to $3\times3=9$, and the sum $S_A+S_B$ rises. The valid test uses the *combined* count of the pair, never one block alone.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain with $W$ why energy moves from hot block A to cold block B at $(4,0)$ and why net flow stops near $(2,2)$. Do not use the word "spontaneous" or say "nature prefers."

> [!check]- Answer & Why  
> Each microstate of the pair is equally likely, and the number of microstates for each split is $W = W_AW_B$. The even split has the most (9 of 35), so over time the pair spends most of its time there. The all-in-A split has only 5, so the system leaves it. Net flow stops near the even split because moving away from it lowers $W$ again.

> [!question] 2. Discrimination  
> Which statements are correct?  
> (i) Entropy is energy stored in disordered form.  
> (ii) For two independent blocks, $W$ multiplies and $S$ adds.  
> (iii) Block A's own $S$ can fall while the pair's combined $S$ rises.  
> (iv) The even split has the largest $W$ because it looks tidy.

> [!check]- Answer & Why  
> **(ii) and (iii).** (i) is false because entropy has units of J/K and can change while energy is constant. (ii) holds because $\ln(ab)=\ln a+\ln b$. (iii) is shown by the non-example, where A's $W$ falls from 5 to 3 while the pair's $W$ rises from 5 to 9. (iv) is false because the cause is *counting*, not appearance. Tidiness has no role in the definition.

> [!question] 3. Novel transfer  
> Two blocks of 2 particles each share only **2** packets in total, starting at $(2,0)$. Using $W=q+1$ for each block, find the $W$ of every split, the likeliest split, the probability of finding that split, and $S$ at the start and at the likeliest split.

> [!check]- Answer & Why
>
> - $(2,0)$: $3\times1=3$
> - $(1,1)$: $2\times2=4$
> - $(0,2)$: $1\times3=3$
>
> Total 10. The likeliest split is $(1,1)$ with probability $4/10 = 40\%$. At the start, $S=k_B\ln3=(1.381\times10^{-23})(1.099)=1.52\times10^{-23}$ J/K. At $(1,1)$, $S=k_B\ln4=(1.381\times10^{-23})(1.386)=1.91\times10^{-23}$ J/K. The pair's $S$ rises, and the likeliest split is still even.

> [!question] 4. Discrimination: direction vs speed  
> Setup X (blocks in direct contact) reaches the even split in one second. Setup Y (blocks separated by a thin poor conductor) takes a day. Which has the larger combined $W$ once each has settled, and which type of control does the difference in timing illustrate?

> [!check]- Answer & Why  
> Their final combined $W$ is the same, because both end in the same likeliest macrostate. The timing difference is about the *route* (kinetic control). Which macrostate is likeliest is a *thermodynamic control* question. Counting $W$ answers only the second.

> [!question] 5. Spiral link (ch00.it06 and ch00.it04)  
> (a) Block C has $W_C=7$ and independent block D has $W_D=11$. Find the combined $W$ and the combined $S$, and show that adding $S_C$ and $S_D$ gives the same answer. (b) At the even split $(2,2)$, what is equal between the two blocks in terms of temperature at the particle scale?

> [!check]- Answer & Why  
> (a) $W=7\times11=77$, so $S=k_B\ln77=(1.381\times10^{-23})(4.344)=6.00\times10^{-23}$ J/K. Separately, $S_C=(1.381\times10^{-23})(1.946)=2.69\times10^{-23}$ J/K and $S_D=(1.381\times10^{-23})(2.398)=3.31\times10^{-23}$ J/K, which sum to $6.00\times10^{-23}$ J/K. ✓ This works because $\ln(77)=\ln7+\ln11$ (products become sums).  
> (b) Each particle holds 1 packet on average, so the average energy per particle is the same in both blocks. At the particle scale, equal average energy per particle means equal temperature, and no further net flow occurs.

---

### Retention Anchors

**Lean primitives**

- *Energy packet model:* identical packets shared among particles. A microstate lists how many packets each particle holds.
- *Multiplicity of one block (2 particles):* $W=q+1$.
- *Combined multiplicity:* $W=W_AW_B$ (independent choices multiply).
- *Boltzmann entropy:* $S=k_B\ln W$, with $k_B=1.381\times10^{-23}$ J/K.
- *Additivity:* $S_{\text{pair}}=S_A+S_B$, because $\ln$ turns products into sums.

**Causal edges**

- Fixed total energy leaves many ways to share it, and each way is equally likely.
- The split with the largest $W$ is occupied most of the time.
- In large systems the largest-$W$ split dominates overwhelmingly, so energy appears to flow hot to cold and then stops.
- Counting fixes the *direction* of the change. The route fixes the *speed*, which is the kinetic vs thermodynamic distinction.
- Boundary: $S=k_B\ln W$ assumes equally likely microstates. Small systems fluctuate.

**Refuted misconceptions**

- ✗ "Entropy is visible messiness." ✓ It counts microstates. The even split looks tidy yet has the largest $W$.
- ✗ "Entropy is a form of energy." ✓ Energy stayed fixed while $S$ rose, and $S$ is measured in J/K.
- ✗ "Even sharing means nothing is happening." ✓ Packets keep hopping, and the even split is simply the likeliest macrostate.
