## Denial versus Punishment

### Advance Organizer

**Where this fits.** This is Chapter 1, Unit 10: deterrence inside real crises. From ch01.it02, *deterring* means changing an attacker's calculation until attacking looks worse than leaving things as they are. From ch01.it03, a threat only works if the attacker believes it strongly enough.

**The problem it solves.** A government has limited money and wants to stop a neighbor from attacking. It could buy weapons that *block the attack*, or weapons and plans that *make the attacker pay later*. These act on different parts of the attacker's calculation, and one threat is often easier to doubt than the other.

A **force posture** means what forces a country has, where it puts them, and what they are prepared to do. By the end, you should be able to look at a posture and say which lever it pulls.

> [!question] Entry Prediction  
> Two made-up island states each have a port that a larger neighbor wants.
>
> - **Ardent** has sea mines and truck-mounted anti-ship missiles (missiles fired from land at ships) covering its beaches. It cannot hit the neighbor's homeland.
> - **Beryl** has almost no coastal defenses. It has long-range missiles and says it will destroy the neighbor's oil refineries if the port is seized.
>
> Which threat is it easier for the neighbor to doubt? Write down your choice, your reason, and how confident you are.

> [!check]- Answer & Why  
> Usually **Beryl's**. When Beryl must act, the port is already lost. Firing will not bring it back, and it invites the neighbor to hit back. Ardent's defenders act while fighting can still save the port.
>
> "Usually" matters. The answer depends on what carrying out each threat costs and gains the defender, which you will test below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

The neighbor's planners look across the water.

Facing **Ardent**, they ask: "Will our ships reach the beach at all?" Mines and missiles make the landing likely to fail.

Facing **Beryl**, they ask a different question: "We will probably get the port. What happens to us afterward, and will Beryl really do it?"

<!-- tapestry-visual:start id=ch01.it04.v1 -->
![Side-by-side coasts. On the left, mines and mobile launchers turn a landing back. On the right, the landing takes the port, and a missile launched from far away later heads toward the attacker's refinery.](Attachments/ch01_it04_v1.jpg)
*Ardent threatens failure at the shore. Beryl threatens a price after the port is gone.*
<!-- tapestry-visual:end id=ch01.it04.v1 -->

In the picture, compare *where* the attacker gets hurt (at Ardent's shore, or back in its own homeland) and *when* (during the attempt, or after it).

#### Step 2: The representation

| Question | Deterrence by denial | Deterrence by punishment |
| --- | --- | --- |
| What the attacker is meant to expect | "We will not get it, or only after very costly fighting" | "We may get it, but we will pay afterward" |
| When the cost arrives | During the attempt | After, or apart from, the attempt |
| What it mainly changes | Chance of success and cost of fighting | Added price |
| Typical tools | Mines, fortifications, air defense | Long-range strikes, sanctions |

**Deterrence by denial** discourages an attack by making the attacker expect it to fail, or to succeed only at great fighting cost.

**Deterrence by punishment** discourages an attack by threatening a separate cost that does not depend on blocking it.

#### Step 3: The abstract rule

Score waiting as 0. The attacker's expected value of attacking is:

$$
EV = s \times G - C - r \times P
$$

- $s$: chance the attacker gets what it came for
- $G$: value of that prize
- $C$: cost of fighting for it
- $r$: attacker's believed chance that punishment is carried out
- $P$: size of the punishment

The attacker is deterred when $EV$ is below 0. **Denial pushes down $s$ (and often pushes up $C$). Punishment pushes up $r \times P$.**

### Worked Example: Ardent and Beryl

All numbers are invented points for practice. The prize is $G = 100$ and the fighting cost is $C = 20$.

**1. No defense and no threat.** Let $s = 0.8$.

$$
EV = 0.8 \times 100 - 20 = 60
$$

Attacking beats waiting. *Why start here:* you need to know what must be overturned.

**2. Ardent (denial).** Mines and missiles cut $s$ to 0.1.

$$
EV = 0.1 \times 100 - 20 = -10
$$

The attacker waits. *Why it works:* the prize has become unlikely, and the fighting must still be paid for.

**3. Beryl (punishment).** $s$ stays at 0.8 and the threatened price is $P = 200$. Find the belief needed, as in ch01.it03:

$$
60 - r \times 200 < 0 \quad\Rightarrow\quad r > 0.3
$$

If the attacker puts $r$ at 0.6, then $EV = -60$ and it waits. If it puts $r$ at 0.2, then $EV = 20$ and it attacks. *Why:* a large threatened price counts only as far as it is believed.

**4. Ask what sets the belief.** Look at each defender's best response at the moment it must act. Higher (less negative) is better for the defender.

| Moment of choice | Carry out the threat | Hold back | Best response |
| --- | --- | --- | --- |
| Ardent: fleet is approaching | Fight and keep the port: $-20$ | Lose the port: $-100$ | **Fight** |
| Beryl: port is already lost | Strike, then absorb a counter-strike: $-150$ | Port lost, nothing more: $-100$ | **Hold back** |

*Why this is the key step:* the attacker can do this same reasoning. Fighting buys Ardent something. Striking costs Beryl something and, in this simple version, buys nothing.

> [!question] Faded Example: finish steps 2 to 4  
> A state wants to seize a mountain valley. $G = 60$, $C = 15$, and $s = 0.75$.
>
> - **Step 1 (done):** $EV = 0.75 \times 60 - 15 = 30$, so it attacks.
> - **Step 2:** Prepared defenses cut $s$ to 0.2 and raise $C$ to 18. Find $EV$.
> - **Step 3:** Instead, the defender threatens sanctions with $P = 90$, believed with $r = 0.3$. Find $EV$.
> - **Step 4:** What value of $r$ must the sanctions threat exceed?

> [!check]- Answer & Why
>
> - **Step 2:** $0.2 \times 60 - 18 = -6$. It waits, because the valley is now unlikely to be won and the attempt costs more.
> - **Step 3:** $30 - 0.3 \times 90 = 3$. It still attacks, narrowly. The sanctions add a price but not quite enough *believed* price.
> - **Step 4:** $30 - 90r < 0$ gives $r > 1/3$, about 0.33. A belief of 0.3 falls just short.

### First-Principles Mechanism & Misconceptions

#### Why punishment is often easier to doubt

No higher enforcer will carry out a state's threat for it. Under anarchy, the threatener must choose to act, so the attacker asks whether that choice will look worthwhile *when the moment comes*.

- **Denial:** acting protects the thing under attack.
- **Punishment:** acting is a second decision, which may bring new losses and may not recover anything.

#### Boundary conditions

1. **Punishment is not always doubtful.** If it is cheap to carry out, or serves the threatener anyway, it can be very believable. Protecting against *future* attacks can also give a reason to strike.
2. **A doubted threat can still deter.** If $P$ is enormous, even a small $r$ may be enough. With a net gain of 60 and $P = 6{,}000$, any $r$ above 0.01 deters.
3. **Denial is not automatically believed.** If Ardent's defenders might not fight, $s$ is no longer 0.1. With resistance probability $p$, and an unresisted gain of 100: $EV = p(-10) + (1-p)(100)$. Ardent deters only if $p > 10/11$, about 0.91.
4. **Denial covers only what it blocks.** Beach mines may stop a landing but do nothing against missiles fired over them.
5. **Sort by effect, not by weapon.** A long-range missile aimed at the invasion fleet's loading dock is denial. The same missile aimed at a distant refinery is punishment.

#### Misconception: "Only the power to destroy cities deters"

> [!question] Predict  
> State X can destroy cities, but its attacker believes there is only a 0.05 chance it will. State Y cannot reach any city but can very probably sink the invasion fleet. Using $G = 100$, $C = 20$, an undefended $s = 0.8$, $P = 500$ for X, and a defended $s = 0.1$ for Y, which deters?

> [!check]- Answer & Why  
> **Refute:** For X, $EV = 60 - 0.05 \times 500 = 35$, so the attacker **attacks**. For Y, $EV = 10 - 20 = -10$, so the attacker **waits**.
>
> **Repair:** Destructive power is only one part of one term. Deterrence requires making attack look worse than waiting. You can do that by blocking the gain, or by adding a believed price. That price also need not involve bombs: sanctions are a punishment threat.

### Contrasting Cases

| Case | What the attacker was meant to expect | Lever | What happened |
| --- | --- | --- | --- |
| Switzerland, 1940 | Invasion would be hard, and key routes could be destroyed | Mainly denial | No invasion; the cause is debated |
| Russia and Ukraine, 2021–22 | Invasion would bring severe economic costs | Mainly punishment | Invasion went ahead |
| **Non-example:** a secret minefield | Nothing, since the attacker does not know of it | Neither | It may stop ships, but it cannot discourage the decision |

**Switzerland.** Its National Redoubt, a fortified zone in the Alps, was meant to slow or deter invasion by keeping key transport infrastructure from an aggressor. The Simplon and Gotthard tunnels were wired for demolition, which would remove one of the main gains from conquest. Germany did not invade, but that observation does not show why. One reappraisal argues that factors outside Swiss policy decisively explain it. [Wikipedia +2](https://en.wikipedia.org/wiki/National_Redoubt_(Switzerland))

**Russia and Ukraine.** The US president warned of severe consequences, yet this did not change Putin's plans. His later account says the warning paired severe sanctions with help for Ukraine to defend itself, so real policy often mixes levers. Ukraine then kept Russia from taking Kyiv. `[Inference]` A defense can succeed in battle and still fail to deter if the attacker expected it to be weak. One failed case also does not show that punishment never deters. [NPR](https://www.npr.org/2022/03/04/1084181233/past-u-s-policy-toward-russia-looms-over-how-biden-confronts-putin-on-ukraine)[Newsweek](https://www.newsweek.com/biden-reveals-private-warning-to-putin-before-russias-ukraine-invasion-12723556)

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a punishment threat is often easier to doubt than a denial threat. Name one exception.

> [!check]- Answer & Why  
> Punishment requires a further choice that may cost the threatener without saving what is under attack. Denial acts while resistance can still protect it. **Exceptions:** punishment that is cheap or useful to the threatener can be very believable; denial can be doubted if defenders are unlikely to fight.

> [!question] 2. Discrimination  
> Label each as mainly denial or punishment:  
> (a) anti-tank weapons along the only mountain road;  
> (b) a pledge to freeze the attacker's foreign savings if it invades;  
> (c) missiles aimed at the port where the invasion fleet is loading;  
> (d) missiles aimed at the attacker's distant power stations.

> [!check]- Answer & Why
>
> - (a) **Denial:** it blocks the advance.
> - (b) **Punishment:** it adds a price without stopping troops.
> - (c) **Denial:** it is on enemy soil, but it reduces the fleet's chance of succeeding.
> - (d) **Mainly punishment:** it imposes a separate cost. If those stations powered the invasion itself, it could also deny.

> [!question] 3. Novel transfer: an intelligence estimate
>
> - **Observation:** Dresk has moved bridge-building equipment to the river facing Corvan's hydroelectric dam.
> - **Proposal A:** Corvan pledges to bomb Dresk's capital if the dam is seized. Corvan has four old bombers, and the capital has strong air defenses.
> - **Proposal B:** Corvan mines the river crossings and prepares to disable the dam's generators.
>
> Which lever does each pull? Which is easier to doubt? Name one assumption that could overturn your judgment. What does the observation alone not prove?

> [!check]- Answer & Why
>
> - **A is punishment.** It is doubtful because the raid might not get through, would invite a response, and would not return the dam.
> - **B is denial.** Mines lower the chance of crossing. Disabling the generators reduces the value of the prize.
> - **Assumption:** Dresk wants the electricity. If it wants control of the river's water, disabled generators deny much less.
> - **Limit of the observation:** equipment shows capability and preparation, not a settled intention to attack. It could be an exercise or pressure.
>
> B also needs to be *known* to Dresk and believed. Secret mines would not change its decision.

> [!question] 4. Spiral link: how believable must it be?  
> $G = 80$, $C = 12$, $P = 150$. Find the belief $r$ that punishment must exceed when $s = 0.9$. Then find it when added defenses cut $s$ to 0.5. What does the change tell you?

> [!check]- Answer & Why
>
> - At $s = 0.9$: $72 - 12 - 150r < 0$, so $r > 0.40$.
> - At $s = 0.5$: $40 - 12 - 150r < 0$, so $r > 0.19$ (rounded).
>
> Partial denial does not deter by itself here, since the net gain is still 28. It does reduce how strongly the punishment must be believed. The two levers can work together.

### Retention Anchors

**Primitives**

- **Denial:** "You will not get it, or only at great fighting cost."
- **Punishment:** "You may get it, but you will pay."
- **Test for deterrence:** attack is deterred when $s \times G - C - r \times P < 0$.

**Causal edges**

- Better known and believed defenses → lower expected success → less reason to attack.
- Larger or more believable punishment → higher expected price → less reason to attack.
- Carrying out a threat costs much and saves little → more doubt.
- Some denial → lower belief needed for punishment.

**Refuted misconception**

- "Only destroying cities deters." False: blocking the gain can deter without reaching any city, and a huge but disbelieved threat can fail.

**Three questions for any posture**

1. Does it change whether they get the prize, or what they pay besides?
2. Would carrying it out make sense to the defender at that moment?
3. Does the attacker know about it and believe it?

**Sources**

- [NPR: Past US policy toward Russia and Ukraine](https://www.npr.org/2022/03/04/1084181233/past-u-s-policy-toward-russia-looms-over-how-biden-confronts-putin-on-ukraine)
- [Newsweek: Biden's account of his warning to Putin](https://www.newsweek.com/biden-reveals-private-warning-to-putin-before-russias-ukraine-invasion-12723556)
- [Wikipedia: National Redoubt (Switzerland)](https://en.wikipedia.org/wiki/National_Redoubt_(Switzerland))
- [Everything Everywhere: Operation Tannenbaum](https://everything-everywhere.com/operation-tannenbaum/)
- [Farquet: Neutral Switzerland, Summer 1940](https://access.archive-ouverte.unige.ch/access/metadata/3bc5571f-3795-4a36-9bb2-0ed3e4c584ca/download)
