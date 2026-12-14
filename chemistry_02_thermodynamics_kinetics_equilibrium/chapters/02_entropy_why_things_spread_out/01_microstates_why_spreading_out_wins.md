## Microstates: Why Spreading Out Wins

### Advance Organizer

**Where this sits:** Chapter 2 asks why changes have a *direction*. You can already track energy, but energy bookkeeping alone cannot say which way a process will go.

**The puzzle:** A sealed, insulated box has a thin wall down the middle. Gas is on the left, and the right is a **vacuum** (no particles at all). You remove the wall, and the gas spreads through the whole box. You never see it gather back into the left half.

Energy does not explain this. No heat enters ($q = 0$), there is nothing to push against ($w = 0$), so $\Delta U = q + w = 0$. Gathering back would also give $\Delta U = 0$. The first law permits both directions.

**What solves it:** counting arrangements.

**Refreshers**

- *Particles and phases (ch00.it01):* a gas is made of tiny particles, far apart and in constant motion.
- *Counting and likelihood (ch00.it08):* if all outcomes are equally likely, the probability of an event is the number of outcomes that give it divided by the total number of outcomes.

**Model used throughout:** particles move randomly, do not attract or repel each other (an **ideal gas**), and the two halves are equal in size unless stated otherwise.

> [!question] Entry Prediction  
> Four particles, named A, B, C and D, start on the left. The wall is removed. Much later you take one **snapshot** (a freeze-frame).
>
> 1. Which split is most likely: 4 left and 0 right, or 2 left and 2 right?
> 2. Which is more likely: "A, B, C, D all left" or "exactly A and B left, exactly C and D right"?
>
> Write both answers before reading on.

> [!check]- Answer & Why
>
> 1. **2 and 2** is more likely, because many different choices of particles produce it.
> 2. **They are equally likely.** Each names one exact position for every particle. Neither is special to the particles, even though one looks "ordered" to us.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: list every arrangement

Each particle is either left (L) or right (R). Write the positions in the order A, B, C, D, so `LLRL` means only C is on the right.

| Particles on left | Every exact arrangement | Number of arrangements | Probability |
| --- | --- | --- | --- |
| 4 | LLLL | 1 | 1/16 |
| 3 | LLLR, LLRL, LRLL, RLLL | 4 | 4/16 |
| 2 | LLRR, LRLR, LRRL, RLLR, RLRL, RRLL | 6 | 6/16 |
| 1 | LRRR, RLRR, RRLR, RRRL | 4 | 4/16 |
| 0 | RRRR | 1 | 1/16 |

**Why 16 in total:** each of 4 particles has 2 independent choices, so $2 \times 2 \times 2 \times 2 = 2^4 = 16$.

**Why the probabilities follow:** a randomly moving particle is equally likely to be found in either equal half, and one particle's side does not affect another's. So all 16 rows of L and R are equally likely.

#### Naming what you just did

- A **microstate** is one exact arrangement, stating where *every* particle is. `LRLR` is a microstate.
- A **macrostate** is the overall description you could measure without naming particles. "2 on the left" is a macrostate.
- The **multiplicity** $W$ of a macrostate is the number of microstates that belong to it. For "2 on the left", $W = 6$.

#### Worked Example: build larger boxes without listing

**Goal:** find $W$ for 5 particles.

**Step 1. Start from the 4-particle counts** (0 to 4 on the left): `1 4 6 4 1`.

**Step 2. Add particle E and ask how you can end with 2 on the left.** There are exactly two ways:

- E goes right, and the first four already had 2 on the left: 6 arrangements.
- E goes left, and the first four had 1 on the left: 4 arrangements.

**Step 3. Add them**, because the two cases cannot both happen: $6 + 4 = 10$.

**Step 4. Repeat for every entry.** Each new number is the sum of the two neighbors above it, and the ends stay 1.

```plaintext
N=4:    1   4   6   4   1
N=5:  1   5  10  10   5   1
```

**Check:** $1+5+10+10+5+1 = 32 = 2^5$.

#### Faded Example: your turn with 6 particles

> [!question] Complete the missing steps
>
> 1. Build the row for $N = 6$ from `1 5 10 10 5 1`.
> 2. Find the probability of exactly 3 on the left.
> 3. Find the probability of all 6 on the left.
> 4. Find the probability of 2, 3 or 4 on the left.

> [!check]- Answer & Why
>
> 1. `1 6 15 20 15 6 1`, which sums to $64 = 2^6$. Each entry counts the two routes: the new particle goes right or left.
> 2. $20/64 \approx 31\%$. There are 20 microstates in this macrostate.
> 3. $1/64 \approx 1.6\%$. Only one microstate puts every particle on the left.
> 4. $(15+20+15)/64 = 50/64 \approx 78\%$. Near-even splits collect most of the microstates.

#### Representational: what happens as the box gets crowded

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 260" role="img" aria-label="Likelihood of each left-side fraction for 10 and 100 particles (svg_diagram)">  
<title>Likelihood of each left-side fraction for 10 and 100 particles (svg_diagram)</title>  
<rect x="0" y="0" width="620" height="260" fill="`#ffffff`" />  
<rect x="260" y="40" width="100" height="160" fill="`#e8e8e8`" />  
<line x1="60" y1="200" x2="560" y2="200" stroke="`#222222`" stroke-width="1.5" />  
<line x1="60" y1="200" x2="60" y2="35" stroke="`#222222`" stroke-width="1.5" />  
<polyline fill="none" stroke="`#c0392b`" stroke-width="2.5" points="60,200 185,200 200,200 215,199.9 220,199.8 225,199.5 230,199.1 235,198.3 240,196.9 245,194.6 250,191 255,185.7 260,178.2 265,168.1 270,155.2 275,139.6 280,121.7 285,102.6 290,83.5 295,66.1 300,52.2 305,43.1 310,40 315,43.1 320,52.2 325,66.1 330,83.5 335,102.6 340,121.7 345,139.6 350,155.2 355,168.1 360,178.2 365,185.7 370,191 375,194.6 380,196.9 385,198.3 390,199.1 395,199.5 400,199.8 405,199.9 420,200 435,200 560,200" />  
<g fill="`#1f5fa8`">  
<circle cx="60" cy="199.4" r="4" /><circle cx="110" cy="193.7" r="4" /><circle cx="160" cy="171.4" r="4" /><circle cx="210" cy="123.8" r="4" /><circle cx="260" cy="66.7" r="4" /><circle cx="310" cy="40" r="4" /><circle cx="360" cy="66.7" r="4" /><circle cx="410" cy="123.8" r="4" /><circle cx="460" cy="171.4" r="4" /><circle cx="510" cy="193.7" r="4" /><circle cx="560" cy="199.4" r="4" />  
</g>  
<g font-family="sans-serif" font-size="12" fill="`#222222`">  
<text x="310" y="20" text-anchor="middle">Likelihood, each curve scaled to its own peak (svg_diagram)</text>  
<text x="60" y="218" text-anchor="middle">0</text>  
<text x="185" y="218" text-anchor="middle">0.25</text>  
<text x="310" y="218" text-anchor="middle">0.5</text>  
<text x="435" y="218" text-anchor="middle">0.75</text>  
<text x="560" y="218" text-anchor="middle">1</text>  
<text x="310" y="240" text-anchor="middle">Fraction of particles on the left (shaded: 0.4 to 0.6)</text>  
<circle cx="440" cy="55" r="4" fill="`#1f5fa8`" /><text x="452" y="59">10 particles</text>  
<line x1="432" y1="75" x2="448" y2="75" stroke="`#c0392b`" stroke-width="2.5" /><text x="452" y="79">100 particles</text>  
</g>  
</svg>

| Particles $N$ | Exactly half on left | Between 40% and 60% on left | All on left |
| --- | --- | --- | --- |
| 4 | 37.5% | 37.5% | 6.3% |
| 10 | 24.6% | 65.6% | 0.098% |
| 100 | 8.0% | 96.5% | $7.9 \times 10^{-31}$ |
| 1000 | 2.5% | 99.99999998% | $9.3 \times 10^{-302}$ |

Read the columns carefully. *Exactly* half becomes **less** likely as $N$ grows, because there are more possible counts to share the probability. What takes over is the **narrow band near half**.

#### Abstract: the invariant rule

With equal halves, every microstate has the same probability, so

$$
P(\text{macrostate}) = \frac{W}{2^N}, \qquad P(\text{all left}) = \left(\tfrac{1}{2}\right)^N
$$

> When $N$ is huge, the macrostates near the likeliest one hold almost all the microstates, so the system is almost always found there.

This is **dominance of the likeliest macrostate**.

#### Scale it to a real sample

For one mole, $N = 6.022 \times 10^{23}$. Using logs (a power multiplies):

$$
\log_{10}\left(\tfrac{1}{2}\right)^N = -N \log_{10} 2 \approx -1.8 \times 10^{23}
$$

So $P(\text{all left}) \approx 10^{-1.8 \times 10^{23}}$: a decimal point followed by about $1.8 \times 10^{23}$ zeros before the first nonzero digit.

How far does the count usually wander from half? A result given here without proof is about $\tfrac{1}{2}\sqrt{N}$ particles. For one mole that is about $3.9 \times 10^{11}$ particles. It sounds large, but as a fraction of the total it is only about $6 \times 10^{-13}$, far too small to show on an ordinary pressure gauge.

### First-Principles Mechanism & Misconceptions

#### Why it drifts: trace a repeated rule

Imitate the box with one rule: **each step, pick one particle at random and move it to the other side.** The rule never checks which side is emptier.

With 4 particles and $n$ of them on the left, the chance that the picked particle is a left one is $n/4$.

| $n$ now | Chance next step lowers $n$ | Chance next step raises $n$ |
| --- | --- | --- |
| 4 | 4/4 | 0 |
| 3 | 3/4 | 1/4 |
| 2 | 2/4 | 2/4 |
| 1 | 1/4 | 3/4 |
| 0 | 0 | 4/4 |

The drift toward half comes from **headcount**. The crowded side holds more particles, so one of its particles is more likely to be picked. In a real gas, the crowded side likewise sends more particles through the opening each second.

#### Runnable experiment

> [!question] Predict before running  
> Over 10,000 steps starting from all-left, how often will the box return to all-left for $N = 4$, $10$ and $100$?

```python
import random

def run(N, steps=10_000):
    left = N                              # everyone starts on the left
    history = []
    for _ in range(steps):
        if random.randrange(N) < left:    # picked a left-side particle
            left -= 1
        else:                             # picked a right-side particle
            left += 1
        history.append(left)
    late = history[steps // 2:]
    print(N, "returns:", history.count(N), "late range:", min(late), "to", max(late))

for N in (4, 10, 100):
    run(N)
```

> [!check]- Answer & Why  
> Results vary from run to run. Typically $N = 4$ returns roughly 600 times, $N = 10$ roughly 10 times, and $N = 100$ not at all. In the second half of the run, the 100-particle box usually stays roughly between 30 and 70. The rule is identical in all three cases; only the number of particles changed.

#### Misconception 1: "Gas expands because particles seek empty space"

> [!question] Predict  
> Put **one** particle in the left half, with the right half empty. Remove the wall. Does it move to the empty side and stay there?

> [!check]- Answer & Why  
> **Refute:** No. It bounces around and is found on each side half the time, returning to the "full" side again and again.
>
> **Repair:** An ideal-gas particle cannot sense emptiness, and nothing pulls it there. Spreading is the combined result of many particles moving randomly. There is a net flow rightward at first only because more particles start on the left, ready to cross.

#### Misconception 2: "A force forbids the gas from un-spreading or un-mixing"

> [!question] Predict  
> Is there any law of motion that stops all 4 particles from being on the left again? Would your answer change for $10^{23}$ particles?

> [!check]- Answer & Why  
> **Refute:** No force and no law of motion forbids it. Each bounce could run in reverse. With 4 particles, all-left turns up in 1 of every 16 random snapshots.
>
> **Repair:** For $10^{23}$ particles it is still allowed, but overwhelmingly improbable. Un-mixing is the same counting problem. "Every red particle back on the left and every blue particle back on the right" is a very specific demand, met by only one of the left/right arrangements. No separate "anti-un-mixing force" is needed.

Even 100 particles are enough to see this. Suppose the box produced a fresh random arrangement every nanosecond (an assumed rate). Waiting through $2^{100}$ of them takes about $1.3 \times 10^{21}$ s, roughly 3,000 times the age of the universe.

#### Misconception 3: "At equilibrium, everything stops at exactly 50/50"

**Equilibrium** is the settled condition in which the overall counts no longer drift.

- **Particles keep moving.** The microstate changes constantly while the macrostate stays near the same value.
- **The count is not frozen.** It wobbles. With 100 particles, exactly 50 occurs only 8% of the time.
- **Equal numbers are not required.** Unequal volumes give unequal shares, as the next section shows.

#### How fast versus where it ends up

Counting tells you which macrostate is favored. It says **nothing about how long it takes to get there**.

- **Thermodynamic question:** where does the system settle if it has unlimited time and an open path? Answered by counting.
- **Kinetic question:** how fast does it move, and by which route? Answered by speeds, opening sizes and barriers.

A closed valve makes the point: spreading is favored by the count, yet nothing happens until a path opens.

#### Boundary conditions

| The model says | It holds when | It breaks or changes when |
| --- | --- | --- |
| Each microstate is equally likely | Motion is random and there has been time to scramble the positions | You look immediately after removing the wall |
| Each side has probability 1/2 | The halves have equal volume and no outside pull favors one | Volumes differ, or height and gravity matter |
| Counting positions is enough | Particles do not significantly attract one another | Attractions are strong, so energy also affects the outcome (treated later) |
| Spreading is effectively one-way | $N$ is huge | $N$ is small, where reversals are common |

Naming particles A, B, C is a counting tool. For a dilute gas it gives the correct probabilities for the measurable counts.

### Contrasting Cases

| Case | $N$ | What you observe | Is reversal seen? | Why |
| --- | --- | --- | --- | --- |
| Tiny box | 4 | Counts jump around widely | Often (1 in 16 snapshots all-left) | Few microstates in total |
| Lab sample | About $10^{23}$ | Spreads, then looks steady | Never, in practice | Near-half macrostates hold almost all microstates |
| **Non-example:** wall left in place | About $10^{23}$ | Gas stays on the left | Not applicable | The right side is unreachable, so those microstates are not available |

The non-example matters: you may only count arrangements the system can actually reach.

#### Kinetic control versus thermodynamic control

600 particles start in room A. Room C is four times as large as A or B.

```mermaid
flowchart LR
    B["Room B<br/>volume 1<br/>starts empty"] <-->|"wide door: fast"| A["Room A<br/>volume 1<br/>starts with 600"]
    A <-->|"pinhole: slow"| C["Room C<br/>volume 4<br/>starts empty"]
```

| When you look | A | B | C | What sets the result |
| --- | --- | --- | --- | --- |
| Early | about 300 | about 300 | very few | **Kinetic control:** the fast route has acted, the slow one barely has |
| Very late | about 100 | about 100 | about 400 | **Thermodynamic control:** shares follow the number of places available |

Late on, each particle is equally likely to be in any equal-sized volume. The total is $1+1+4 = 6$ volume units, so C holds $4/6$ of the particles.

Room B first rises to about 300 and then falls to about 100. An early snapshot therefore does not tell you the final state. Seal the doors early and you trap the early mixture. Chemical reactions show the same distinction between the product that forms fastest and the product favored when interconversion can continue.

### Exit Check (Unassisted Production)

Answer each one in writing before opening its key.

> [!question] 1. Mechanism recall  
> Explain in three sentences why a gas spreads into an empty half and stays spread. Do not use "wants", "seeks" or "forced".

> [!check]- Answer & Why  
> A strong answer has three links. (1) Particles move randomly, so every reachable exact arrangement is equally likely once positions have scrambled. (2) Far more arrangements have the particles split near evenly than have them all on one side. (3) With a huge number of particles, near-even splits account for almost all arrangements, so that is what you observe.

> [!question] 2. Discrimination  
> There are 8 particles, numbered 1 to 8, in equal halves.
>
> - (a) Label each as a microstate or a macrostate: "3 particles are on the left" and "particles 2, 5 and 7 are on the left, the rest right".
> - (b) Compare the probability of "all 8 left" with that of "1, 2, 3, 4 left and 5, 6, 7, 8 right".
> - (c) Compare the probability of "all 8 left" with that of "any 4 left". The row for $N = 8$ is `1 8 28 56 70 56 28 8 1`.

> [!check]- Answer & Why
>
> - (a) The first is a macrostate, since it names no particles. The second is a microstate, since it fixes every particle.
> - (b) Equal: each is one microstate, with probability $1/256$.
> - (c) "Any 4 left" is 70 times as likely: $70/256 \approx 27\%$ against $1/256 \approx 0.39\%$. The difference comes from $W$, not from any single arrangement being preferred.

> [!question] 3. Novel transfer  
> The wall is now off-center: the right section has **three times** the volume of the left. There are 2 particles.
>
> - (a) Find the probability of both left, one in each section, and both right.
> - (b) For $10^{23}$ particles, what fraction do you expect on the left?

> [!check]- Answer & Why  
> Cut the box into 4 equal cells, 1 on the left and 3 on the right. Now the equally likely microstates are the cell choices: $4^2 = 16$.
>
> - (a) Both left: $1 \times 1 = 1$, so $1/16$. One in each: $(1 \times 3) + (3 \times 1) = 6$, so $6/16$. Both right: $3 \times 3 = 9$, so $9/16$.
> - (b) About $1/4$, because each particle has a 1-in-4 chance of being there.
>
> "Left" and "right" are no longer equally likely choices, so you must count equal-sized cells. Even spreading means equal **crowding**, not equal numbers.

> [!question] 4. Fast or favored?  
> In the three-room system, you make the pinhole to room C smaller still. What happens to (a) the time needed to settle and (b) the final numbers?

> [!check]- Answer & Why
>
> - (a) Settling takes longer, because fewer particles find the opening each second.
> - (b) The final numbers stay near 100, 100 and 400, because room volumes set the count of available arrangements. The opening affects the rate, not the destination, as long as it is not fully closed.

> [!question] 5. Spiral link: energy and counting  
> An ideal gas expands into a vacuum in an insulated, rigid container.
>
> - (a) Give $q$, $w$ and $\Delta U$.
> - (b) Why can't the first law explain the direction?
> - (c) Which idea from "Counting Arrangements and Likelihood" lets you turn $W$ into a probability?

> [!check]- Answer & Why
>
> - (a) $q = 0$ (insulated), $w = 0$ (nothing pushes back), so $\Delta U = 0$.
> - (b) The reverse process would also have $\Delta U = 0$. Energy is conserved either way.
> - (c) Equally likely outcomes: probability is $W$ divided by the total number of microstates.

### Retention Anchors

**Primitives**

- **Microstate:** exact position of every particle.
- **Macrostate:** overall measurable description, such as how many are on the left.
- **Multiplicity $W$:** number of microstates in a macrostate.
- **Equal halves:** total microstates $= 2^N$, and $P = W/2^N$.

**Causal edges**

- Random motion → reachable microstates become equally likely.
- Larger $W$ → macrostate is found more often.
- Huge $N$ → near-likeliest macrostates dominate → spreading looks one-way.
- Opening size and barriers → change *how fast*, while available arrangements set *where it settles*.

**Refuted**

- ✗ Particles seek empty space. ✓ Random motion plus headcount produces net flow.
- ✗ A force forbids un-spreading or un-mixing. ✓ It is allowed but overwhelmingly improbable.
- ✗ Equilibrium is motionless and always 50/50. ✓ Particles keep moving, counts wobble, and shares depend on volume.
