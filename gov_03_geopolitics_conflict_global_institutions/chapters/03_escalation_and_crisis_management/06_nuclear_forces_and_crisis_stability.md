## Nuclear Forces and Crisis Stability

### Advance Organizer

You have studied deterrence (stopping an action by affecting what the other side expects from it) and the security dilemma. This unit applies both to the most dangerous case: **two nuclear-armed states in a crisis, each wondering whether to fire before the other does.**

Two refreshers:

- **Denial versus punishment:** denial deters by making an attack fail, while punishment deters by threatening costs in return.
- **Thresholds and escalation ladders:** a threshold is a line whose crossing changes what kind of conflict this is, and first nuclear use is among the most consequential.

**The problem this unit solves:** a government buys missiles, moves them, builds a shield or leaves a treaty. Does the change make each side more or less tempted to strike first?

Four plain terms first:

| Term | Meaning |
| --- | --- |
| Warhead | The nuclear explosive that a missile carries |
| Silo | A reinforced underground tube holding one missile at a fixed, findable spot |
| Interceptor | A weapon built to destroy an incoming missile or warhead |
| First strike | An opening attack, here aimed at destroying the other side's nuclear weapons |

> [!question] Entry Prediction  
> Arden and Borel are invented states. Each has 12 missiles in silos, with **one** warhead per missile. Both then upgrade to **three** warheads per missile. The two sides remain exactly equal.
>
> In a tense crisis, is each side now **less**, **more**, or **equally** tempted to strike first? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **More tempted.** Equality does not settle it. Each side now has three warheads to aim at each of the other's silos, so whoever fires first can destroy almost all of the other's missiles. The worked examples below show the arithmetic.

---

### Intuition to Formalism

#### Worked Example: one warhead per missile

**Setup.** These numbers are chosen for teaching and are not real weapon data.

- A warhead aimed at a silo destroys it with probability $\tfrac{3}{4}$.
- Each side is deterred if it expects **at least 2** warheads to hit it in reply.
- We treat average results as what actually happens.

**Step 1: What does Arden's first strike destroy?** Arden fires one warhead at each of Borel's 12 silos.  
*Why this target?* Weapons destroyed now cannot be fired back.

**Step 2: What survives?** Each silo survives with probability $\tfrac{1}{4}$, so Borel keeps $12 \times \tfrac{1}{4} = 3$ missiles, carrying 3 warheads.

**Step 3: Is that enough?** $3 \ge 2$. Arden expects an unacceptable reply.  
*Why does this matter?* Borel's threat of punishment survives the attack.

**Step 4: Compare acting with waiting.** Striking first brings 3 warheads down on Arden. Waiting, if Borel also waits, brings none. Arden waits. The same holds for Borel.

This gives the first new idea. **Second-strike capability** is the ability to absorb the other side's first strike and still hit back hard enough that the attacker finds the price unacceptable.

#### Your turn: three warheads per missile

> [!question] Faded Example  
> Now every missile carries 3 warheads. Arden aims **3 warheads at each** of Borel's 12 silos. Assume each warhead succeeds or fails independently.
>
> 1. The chance one silo survives all three is $\tfrac14 \times \tfrac14 \times \tfrac14 = \tfrac1{64}$.
> 2. Average surviving Borel **warheads** = ?
> 3. Does Borel still deter Arden?
> 4. What should Borel fear?

> [!check]- Answer & Why  
> 2. $12 \times \tfrac1{64} \times 3 \approx 0.56$ warheads.  
> 3. **No.** $0.56 < 2$.  
> 4. Borel should fear losing nearly everything if it waits. It may conclude that it must **use its missiles or lose them**. Arden has the same weakness, so it fears that Borel will reason this way, which raises Arden's own temptation.
>
> Each missile now threatens up to three silos, while each silo destroyed removes three warheads. That rewards whoever moves first.

#### Representation: compare the force arrangements

| Arrangement (both sides) | Warheads each | Victim's average surviving warheads | Deters? | Temptation to go first |
| --- | --- | --- | --- | --- |
| Silos, 1 warhead per missile | 12 | 3 | Yes | Low |
| Silos, 3 per missile | 36 | about 0.56 | No | High |
| Hidden on submarines, 12 warheads | 12 | 12, if none are found | Yes | Very low |

The second new idea is **first-strike incentive**: how much better a side expects to do by striking first than by waiting.

The third is **crisis stability**: a condition in which neither side gains enough from going first to do it, even when it fears war may be coming.

```mermaid
flowchart TD
    C["Change in forces or defenses"] --> Q1{"If A strikes first, can B still hurt A badly?"}
    Q1 -- No --> U1["A is tempted to go first"]
    U1 --> F["B fears being disarmed"]
    F --> U2["B is tempted to go before A does"]
    U2 --> M["A fears B more"]
    M --> U1
    Q1 -- Yes --> Q2{"Can A also survive a strike by B?"}
    Q2 -- Yes --> S["Crisis stability"]
    Q2 -- No --> W["A is exposed and may strike early"]
    W --> U2
```

#### Abstract rule: how much fear does it take?

Let $p$ be your estimate that the other side is about to strike. Let $S$ be your cost if **you strike first**, and $L$ your cost if **you are struck first**. If nobody strikes, the cost is 0.

- Expected value of waiting: $-pL$
- Value of striking: $-S$

Striking looks better when $-S > -pL$, which rearranges to:

$$
p > \frac{S}{L}
$$

| Situation | $S$ | $L$ | Fear needed to tip you |
| --- | --- | --- | --- |
| Vulnerable forces | 50 | 100 | More than $\tfrac12$ |
| Very vulnerable forces | 20 | 100 | More than $\tfrac15$ |
| Secure second strike on both sides | 90 | 90 | More than 1, which is impossible |

**The invariant:** a change is destabilizing when it lowers $S/L$, by making striking first cheaper or being struck first costlier. A lower ratio means that weaker suspicion is enough. The cost numbers only illustrate a payoff ranking; no government can measure them this precisely.

---

### First-Principles Mechanism & Misconceptions

#### Why survival matters

A first strike pays only if it removes much of the reply. If the victim's weapons survive, going first starts the disaster without preventing it.

Vulnerability also shortens decision time. A side that will lose its missiles by waiting may plan to fire as soon as warning systems report an attack. A false alarm then becomes extremely dangerous, especially with misperception under time pressure.

#### Misconception 1: "More weapons always means more stability"

> [!question] Predict  
> Borel replaces 12 one-warhead silo missiles with 4 three-warhead silo missiles. Its warhead total is unchanged. Arden can aim 3 warheads at each silo. Does counting warheads tell you whether Borel is safer?

> [!check]- Answer & Why  
> **No, Borel is much less safe.** Average surviving warheads are $4 \times \tfrac1{64} \times 3 \approx 0.19$, down from 3. Arden needs to hit only 4 targets to threaten all 12 warheads.

**Refutation:** the three-warhead example tripled both arsenals and destroyed the deterrent. The example above kept the total fixed and still destroyed it.

**Repair:** ask **where the weapons are, whether they survive, and how many targets an attacker must hit.** More weapons can help when they are hidden or spread across more targets. They can hurt when they sharpen one side's ability to disarm the other.

#### Misconception 2: "Missile defenses are purely defensive, so they always stabilize"

> [!question] Predict  
> Return to one warhead per silo missile. Arden adds a shield around its **cities** that can stop up to 4 warheads. Borel has none. Arden has added no offensive weapon. Is Borel as safe as before?

> [!check]- Answer & Why  
> **No.** If Arden strikes first, Borel has about 3 surviving warheads, and Arden's shield can stop all of them. Borel's threat of punishment is gone.

**Refutation:** look at the same shield in two situations. Against a **full first strike** of 12, it stops 4 and **most warheads get through** (8). Against a **ragged retaliation** of 3, the weakened reply left after a first strike, **little or nothing lands**.

<!-- tapestry-visual:start id=ch03.it06.v1 -->
![Two panels with the same missile shield. It is overwhelmed by a large incoming volley on the left and stops a small volley on the right.](Attachments/ch03_it06_v1.jpg)
*A shield too weak to stop a first strike may still be strong enough to blunt the reply to one.*
<!-- tapestry-visual:end id=ch03.it06.v1 -->

So the shield is most useful to a side that **strikes first**. Borel need not believe Arden intends that, because capability and intention differ and intentions can change. Borel may build more missiles, or be tempted to fire early in a crisis.

**Repair:** ask **what the defense protects.**

- A shield protecting **your retaliatory weapons** helps your second strike survive, which tends to stabilize.
- A shield protecting **your territory against the reply** can weaken the rival's second strike, which tends to destabilize.

#### Boundary conditions

- **Stable does not mean safe.** Conventional war, brinkmanship, loss of control and inadvertent escalation remain possible.
- **Survival can erode.** Better ways of tracking submarines could raise first-strike incentive without anyone adding a warhead.
- **Real attacks are messier.** Warheads can fail together, interceptors miss, and attackers can use decoys. Planners also care about worst cases, not only averages.
- **A weak shield may matter little.** Its effect depends on its size compared with the rival's surviving force, and on what the rival *believes* it can do.

---

### Contrasting Cases

| Case | What changes | Effect on first-strike logic | Lesson |
| --- | --- | --- | --- |
| Anti-Ballistic Missile (ABM) Treaty, 1972 | US and Soviet Union tightly limit missile defenses | Helps preserve each side's reply | Accepting exposure can reassure |
| US withdrawal from that treaty, 2002 | The legal limit ends | Permits defenses; effect depends on what is built | Leaving a limit differs from having a shield |
| START II, signed 1993, never took effect | Would have banned multiple-warhead land-based missiles | Targeted the "three per silo" problem | A treaty can limit *type*, not just number |
| **Non-example:** more hidden submarine warheads added to an already secure force | Arsenal grows | Little direct change if neither side's survival changes | A bigger arsenal is not automatically a crisis-stability change |

#### Treaty breakdown: New START

New START was a US–Russian treaty limiting long-range nuclear forces. It capped each side at 1,550 deployed warheads. It expired on February 5, 2026, leaving both without legally binding limits on those forces. Russia had offered to keep observing the limits informally, but the offer was not taken up, and the United States proposed multilateral talks instead. [Nukes Without Limits? A New Era After the End of New START +2](https://www.cfr.org/articles/nukes-without-limits-a-new-era-after-the-end-of-new-start)

Expiry alone does not tell you that crisis stability has fallen. **[Inference]** What matters is what gets built. Extra warheads on hidden submarines differ from extra warheads stacked on silo missiles. Losing agreed limits and information sharing also leaves each side relying more on inference and assumption.

Remember anarchy: no higher enforcer could make either state renew. A treaty can shape expectations only as far as its parties keep accepting it.

#### Live dispute: the US "Golden Dome" defense plan

- **Critics:** in May 2026, Russia and China said the plan threatened strategic stability. In this unit's terms, their concern is that their second strike could be weakened. [timeslive](https://www.timeslive.co.za/news/2026-05-20-us-golden-dome-plan-is-threat-to-stability-say-china-and-russia/)
- **Supporters:** one defense of its space-based interceptors argues that China and Russia are already expanding missiles and countermeasures despite years of limited US defenses. [realcleardefense](https://www.realcleardefense.com/articles/2026/06/23/a_response_to_the_opponents_of_space-based_interceptors_in_golden_dome_1190312.html)
- **Open question:** what the system can actually do. Some Chinese and Russian analysts themselves have expressed skepticism about the system's feasibility. [csis](https://www.csis.org/analysis/golden-dome-america-assessing-chinese-and-russian-reactions)

A government's public objection is a statement of its position, not proof of its real fear. Ask what it would cost that government to say it falsely.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a vulnerable nuclear force can make a side strike even though it would prefer that nobody did.

> [!check]- Answer & Why  
> Both waiting is still the best outcome. But if a side believes the other may strike, being struck first can be far worse than striking first. Its best response then depends on its fear: it strikes when $p > S/L$. Vulnerability makes $L$ large compared with $S$, so less suspicion is needed. Both sides can reach a mutually worse outcome while each is trying to protect itself.

> [!question] 2. Discrimination  
> Which changes raise or lower first-strike incentive, and why?
>
> - A: Missiles move from known silos to submarines that stay hidden.
> - B: Single-warhead silo missiles are replaced by fewer missiles carrying the same total warheads.
> - C: A shield is built that can protect only the silos.

> [!check]- Answer & Why
>
> - **A lowers it.** More of the reply survives.
> - **B raises it.** The attacker has fewer targets, and each success removes more warheads.
> - **C generally lowers it.** It protects the second strike. The caution is that the rival must be able to tell that the shield cannot be turned to protecting cities. This is the offense-defense distinguishability problem.

> [!question] 3. Novel transfer: an intelligence assessment  
> Cendra and Dovan are rivals in a border crisis. Satellite images show Dovan building new silos. Dovan has test-flown a missile that released several mock warheads. It has also announced a national missile shield, not yet built. Cendra's missiles are all in fixed silos.
>
> An adviser says: "Dovan is preparing a first strike. We must be ready to fire first."
>
> Separate observation, inference and assumption. Then judge the effect on crisis stability and name one fact that would change your judgment.

> [!check]- Answer & Why  
> **Observations:** construction of silos, a test releasing several mock warheads, and an announced shield.
>
> **Inferences:** Dovan may be developing multiple-warhead missiles and a way to blunt Cendra's reply.
>
> **Assumptions in the adviser's claim:** the new missiles will be deployed with several warheads, the shield will work, and Dovan intends to strike. None is established. The silos might be meant to give an attacker more targets, which would protect Dovan's own second strike.
>
> **Judgment:** the trend could raise instability. Multiple warheads could threaten Cendra's silos, and a shield could absorb what survived. Because Dovan's own concentrated missiles would also be tempting targets, both sides could feel pressure to go first. The evidence shows possible future capability, not a decision to attack. Firing first on this basis would be unjustified by the evidence and catastrophic if wrong. Moving some Cendra weapons to survivable basing would address the weakness without adding pressure to strike early.
>
> **What would change it:** evidence that the new missiles carry only one warhead, or that the shield cannot handle even a small reply, would reduce concern. Motive-diagnostic evidence (behavior that would differ between a fearful Dovan and an aggressive one) would help with intention.

> [!question] 4. Spiral link  
> A leader says, "Our shield is denial, not aggression, so no reasonable rival can object." Use denial versus punishment and the security dilemma to reply.

> [!check]- Answer & Why  
> The shield is denial from its owner's viewpoint. But it may also deny the **rival's punishment threat**, on which the rival relies for deterrence. A step taken for one side's security can then reduce the other's. If the rival builds more missiles and the shield's owner reads this as hostility, a spiral can follow. The leader's motive may be sincerely defensive and the problem can still arise. Whether it does depends on the shield's size, what it protects, and what the rival believes.

---

### Retention Anchors

**Primitives**

- **Second-strike capability:** you can be hit first and still impose an unacceptable reply.
- **First-strike incentive:** the advantage expected from going first instead of waiting.
- **Crisis stability:** neither side's incentive is strong enough to move first, even under fear.

**Causal edges**

- Reply survives and gets through → first strike pays less → more stability.
- Few, valuable, exposed targets → pressure to use or lose → less stability.
- Shield over retaliatory weapons → reply survives → tends to stabilize.
- Shield against the rival's reply → rival fears being disarmed → tends to destabilize.
- One side's fear → its temptation → the other side's fear.

**Refuted misconceptions**

- "More weapons always means more stability." Check survival and targets, not just totals.
- "Defenses always stabilize." Check what they protect and whose reply they blunt.

**One question to carry forward:** *After each side's best first strike, what could the other still deliver?*
