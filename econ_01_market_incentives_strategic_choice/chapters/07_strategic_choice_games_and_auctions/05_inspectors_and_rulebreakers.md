## Inspectors and Rule-Breakers

### Advance Organizer

**Where you are:** You can already find a Nash equilibrium in a payoff table. This unit handles a table where your usual search finds nothing.

**Problem solved:** When one side wants to avoid being caught and the other wants to catch it, how often does each act?

**What you need first:**

- **Chance-weighted average:** multiply each result by its chance, then add.
- **Crossing point:** to find where two straight-line rules give the same value, set them equal and solve.
- **Nash equilibrium:** a pair of choices where neither side gains by switching alone. A *payoff* is what a side gains or loses in a given outcome.

> [!question] Readiness check  
> A choice gains $100 with chance 0.75 and loses $200 with chance 0.25. What is its chance-weighted average?

> [!check]- Answer & Why  
> $0.75(100) + 0.25(-200) = 25$, so $25. Each result counts in proportion to how often it happens. You will use this to compare risky choices.

### The case

A city caps rents, and the cap creates a shortage. Some landlords demand **key money**, an illegal extra payment to get the capped apartment. This is the side payment you met with black markets. A city housing office can inspect, at a cost.

All numbers here are invented for teaching. Each side chooses without seeing the other's choice.

- A landlord who obeys gets $0 extra.
- A landlord who cheats and is not inspected gains $300.
- A landlord who cheats and is inspected returns the key money and pays a $600 fine, ending $600 worse off than by obeying.
- An inspection costs the office $100.
- Catching a cheater is worth $500 to the office. The fine goes to the general city budget and is *not* part of this $500.

> [!question] Entry Prediction  
> The city doubles the fine. The office remains free to change how often it inspects. After both sides adjust, what happens to (a) the share of landlords who cheat and (b) the share of apartments inspected? Write down your answer and a reason.

> [!check]- Answer & Why  
> In this model, cheating stays the same and inspection falls. A bigger fine means fewer inspections are needed to make cheating unattractive. The share of cheaters is set by the office's costs and rewards, which have not changed. You will calculate both below.

### Concrete-to-Abstract Model

#### Step 1: Put the case in a table

Each cell lists **landlord, office**. The office's numbers are measured against skipping the inspection.

|  | Office inspects | Office skips |
| --- | --- | --- |
| **Landlord cheats** | −$600, +$400 | +$300, $0 |
| **Landlord obeys** | $0, −$100 | $0, $0 |

#### Step 2: Test every cell

```mermaid
flowchart LR
    A["Cheat + Inspect"] -->|"Landlord prefers to obey"| B["Obey + Inspect"]
    B -->|"Office prefers to skip"| C["Obey + Skip"]
    C -->|"Landlord prefers to cheat"| D["Cheat + Skip"]
    D -->|"Office prefers to inspect"| A
```

Every cell has someone who wants to switch. A **pure strategy** means picking one action for certain. Here there is **no pure-strategy equilibrium**: no pair of certain choices stays put.

Think of rock-paper-scissors: if you always play rock, the other player can exploit it. The comparison has a limit. In rock-paper-scissors one player's win is the other's loss, while here inspection costs and fines make the gains and losses unequal.

#### Step 3: Allow chances

A **mixed strategy** means choosing each action with a set chance.

- Let $p$ be the chance that a landlord cheats. With many identical landlords, read it as the share who cheat.
- Let $q$ be the chance that an apartment is inspected. Landlords cannot tell in advance which ones will be.

#### Step 4: Find what keeps a side willing to mix

If cheating paid more on average than obeying, every landlord would cheat. If it paid less, none would. A mix can last only when both actions give the same average. This is the **indifference condition**.

The key link: the **office's** inspection chance is what makes the **landlord** indifferent. The landlord's cheating chance is what makes the office indifferent.

> [!question] Checkpoint  
> Suppose cheating averages +$50 and obeying gives $0. Is a 50–50 mix a best response for the landlord?

> [!check]- Answer & Why  
> No. Always cheating averages $50, while a 50–50 mix averages only $25. A side is willing to mix only when the actions it mixes between pay equally.

### Worked → Faded Practice + Misconception Repair

#### Worked example: fine of $600

**1. Find the inspection chance using the landlord's payoffs.**

*Why the landlord's?* We need the value of $q$ that leaves the landlord with no reason to prefer either action.

$$
\underbrace{(1-q)(300) + q(-600)}_{\text{average from cheating}} = \underbrace{0}_{\text{obeying}}
$$

$$
300 - 900q = 0 \quad\Rightarrow\quad q = \tfrac{1}{3}
$$

**2. Find the cheating share using the office's payoffs.**

*Why the office's?* We need the value of $p$ that leaves the office equally willing to inspect or skip.

$$
\underbrace{p(400) + (1-p)(-100)}_{\text{average from inspecting}} = \underbrace{0}_{\text{skipping}}
$$

$$
500p - 100 = 0 \quad\Rightarrow\quad p = \tfrac{1}{5}
$$

**3. Check that the answer holds.**

| Inspection chance | Average from cheating | Landlord's response |
| --- | --- | --- |
| 20% | +$120 | Cheat |
| 33⅓% | $0 | Either, so mixing is allowed |
| 50% | −$150 | Obey |

**Result:** 20% of landlords cheat, and 33⅓% of apartments are inspected. At these rates neither side gains by switching alone, so this is a Nash equilibrium in mixed strategies.

The rent cap therefore does not help every renter as intended. Some still face demands for key money, and the shortage can leave others without a capped apartment.

#### Faded practice: double the fine

> [!question] Your turn  
> The fine rises to $1,200. Nothing else changes.
>
> 1. Landlord: $(1-q)(300) + q(\_\_\_) = 0$, so $q = \_\_\_$
> 2. Office: $p(\_\_\_) - \_\_\_ = 0$, so $p = \_\_\_$

> [!check]- Answer & Why
>
> 1. $(1-q)(300) + q(-1200) = 0$ gives $300 = 1500q$, so $q = 20\%$. The larger loss means a smaller chance of inspection is enough to balance the gain.
> 2. $p(500) - 100 = 0$ gives $p = 20\%$. The office's inspection cost and catch value did not change, so the cheating share that balances them did not change.

#### See the change

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 420" width="100%" role="img" aria-label="Average payoff from cheating against inspection chance (svg_diagram)">  
<title>Where cheating stops paying (svg_diagram)</title>  
<text x="320" y="24" text-anchor="middle" font-size="15" fill="currentColor">Where cheating stops paying (svg_diagram)</text>  
<line x1="90" y1="50" x2="90" y2="360" stroke="currentColor" />  
<line x1="90" y1="360" x2="590" y2="360" stroke="currentColor" />  
<line x1="90" y1="120" x2="590" y2="120" stroke="currentColor" stroke-width="1.5" />  
<line x1="90" y1="60" x2="590" y2="240" stroke="`#2f80ed`" stroke-width="3" />  
<line x1="90" y1="60" x2="590" y2="360" stroke="`#e8590c`" stroke-width="3" stroke-dasharray="8 5" />  
<line x1="256.7" y1="120" x2="256.7" y2="360" stroke="`#2f80ed`" stroke-dasharray="3 4" />  
<line x1="190" y1="120" x2="190" y2="360" stroke="`#e8590c`" stroke-dasharray="3 4" />  
<circle cx="256.7" cy="120" r="5" fill="`#2f80ed`" />  
<circle cx="190" cy="120" r="5" fill="`#e8590c`" />  
<g font-size="13" fill="currentColor">  
<text x="82" y="64" text-anchor="end">+$300</text>  
<text x="82" y="124" text-anchor="end">$0</text>  
<text x="82" y="244" text-anchor="end">−$600</text>  
<text x="82" y="364" text-anchor="end">−$1,200</text>  
<text x="590" y="110" text-anchor="end">Obeying pays $0</text>  
<text x="480" y="182">Fine $600</text>  
<text x="462" y="270">Fine $1,200</text>  
<text x="90" y="380" text-anchor="middle">0%</text>  
<text x="190" y="380" text-anchor="middle">20%</text>  
<text x="256.7" y="380" text-anchor="middle">33⅓%</text>  
<text x="590" y="380" text-anchor="middle">100%</text>  
<text x="340" y="406" text-anchor="middle">Chance of inspection (q)</text>  
</g>  
</svg>

The vertical axis is the landlord's average payoff from cheating. A bigger fine makes the line steeper, so it reaches $0 at a lower inspection chance.

#### Misconception repair: "The fine alone sets how often people break the rule"

The idea has a sound starting point. Suppose the office kept inspecting 33⅓% of apartments after the fine doubled. Cheating would average $300 - \tfrac{1}{3}(1500) = -200$ dollars, and every landlord would obey. But that is not where things rest:

| Response chain | What happens |
| --- | --- |
| First-order effect | The bigger fine makes cheating lose money, so cheating drops |
| Office responds | With no cheaters, each inspection loses $100, so inspections fall |
| Landlords respond | If inspection falls below 20%, cheating pays again |
| Equilibrium | Inspection is 20% and cheating is 20% |

This table traces the incentives. It is not a timetable for how real people adjust.

The bigger fine still does something useful here. Average inspection spending per apartment falls from about $33 to $20, with the same share of cheaters.

In general, let $G$ be the gain from uncaught cheating, $F$ the landlord's net loss if caught, $c$ the inspection cost and $B$ the value of a catch:

$$
q = \frac{G}{G+F} \qquad\qquad p = \frac{c}{B}
$$

These apply when $G$ and $F$ are positive and $B > c > 0$.

| Change, holding the rest fixed | Cheating share $p$ | Inspection chance $q$ |
| --- | --- | --- |
| Larger fine $F$ | Same | Falls |
| Larger cheating gain $G$ | Same | Rises |
| Cheaper inspection $c$ | Falls | Same |
| Larger catch value $B$ | Falls | Same |

For example, if a tighter rent cap raised the key money landlords could get, $G$ would rise. In this model the office would inspect more often, while the cheating share stayed the same.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why does a change in the landlord's fine move the office's inspection chance, even though the office's own payoffs are unchanged?

> [!check]- Answer & Why  
> The inspection chance has to make the *landlord* indifferent. A bigger fine makes each inspection more costly to a cheater, so the old chance would make everyone obey. Only a lower chance restores equal averages. The office is willing to use that lower chance because, at the equilibrium cheating share, inspecting and skipping pay it the same.

> [!question] 2. New setting: platform work  
> A delivery platform bans riders from renting their accounts to others. A rider gains $40 by doing it unnoticed and ends $160 worse off than by obeying if checked. A check costs the platform $2, and catching a violation is worth $20 to it. Neither value includes any fine paid to the platform. All numbers are invented.  
> (a) Find the check chance and the violation share.  
> (b) A new tool cuts the check cost to $1. What changes?

> [!check]- Answer & Why  
> (a) Rider: $40(1-q) - 160q = 0$, so $q = 20\%$. Platform: $20p - 2 = 0$, so $p = 10\%$.  
> (b) $p = 1/20 = 5\%$, while $q$ stays 20%. Cheaper checks mean fewer violations are enough to make checking worthwhile. The rider's gain and loss are unchanged, so the balancing check chance is too. The cheaper tool does not by itself raise the check chance in equilibrium.

> [!question] 3. Change the rules  
> Return to the rent case. Now the office keeps the fine, and the fine is its *only* value from a catch, so $B = F$. The inspection cost is $100.  
> (a) What happens to both rates when the fine goes from $600 to $1,200?  
> (b) Separately, suppose the inspection cost were $700 with a $600 fine. What is the equilibrium?

> [!check]- Answer & Why  
> (a) Cheating falls from $100/600 \approx 16.7\%$ to $100/1200 \approx 8.3\%$. Inspection falls from 33⅓% to 20%. The fine now affects both sides' payoffs, so both rates move. "Fines never change cheating" would also be wrong.  
> (b) Inspecting can gain at most $600 - 700 = -100$ dollars, so skipping is a dominant strategy. Landlords then cheat. The pure-strategy equilibrium is (Cheat, Skip). Check for dominant strategies before using the mixing formulas.

### Retention Anchors

**Core ideas**

- **No pure-strategy equilibrium:** every pair of certain choices gives someone a reason to switch.
- **Mixed strategy:** actions are chosen with set chances.
- **Indifference condition:** the actions being mixed must give that side the same average payoff.

**Causal links**

- The landlord's payoffs determine the office's inspection chance.
- The office's payoffs determine the landlord's cheating share.
- A bigger fine first discourages cheating, then allows inspection to fall.

**Limits of the result**

- "A bigger fine leaves cheating unchanged" requires that the office's payoffs do not depend on the fine and that it can adjust how often it inspects.
- If a binding rule fixes the inspection chance, a large enough fine can stop cheating.
- The model assumes both sides know the payoffs and compare average dollar amounts. It does not show that real landlords or offices behave exactly this way.
