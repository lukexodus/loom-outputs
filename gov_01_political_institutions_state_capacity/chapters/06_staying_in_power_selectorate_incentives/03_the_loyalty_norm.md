## The Loyalty Norm

### Advance Organizer

**Goal.** By the end, you can count whether a leader's supporter is better off staying or switching, even when the leader's policy is plainly failing.

**What you already have**

- **Counting Who You Need:** find the *selectorate* (S, the people who could be picked as supporters) and the *winning coalition* (W, the supporters the leader actually needs to stay in power).
- **Envelopes or Roads?:** when W is small, each supporter's share of private rewards can be large. When W is large, that share thins and public goods matter more.

**When this applies.** Use it when a leader keeps support despite a visible failure, or when a challenger offers supporters a better deal.

**Two new terms**

- **Challenger's promise:** what a would-be replacement offers a current supporter for switching sides. It is only a promise, because the challenger can drop that person after winning.
- **Loyalty norm:** the ratio W/S, read as the chance that any selectorate member lands in the next leader's winning coalition. [Wikipedia](https://en.wikipedia.org/wiki/Selectorate_theory)

### The case (invented for practice)

A president funds flood control and judges it by **kilometres of wall completed**. Contractors build long, cheap walls where building is easy. The target is met, but flooding gets worse. This is Goodhart's Law: the measure became the target and stopped tracking the goal.

Iva is one of **100** officials the president needs to stay in power. Those officials could be drawn from **1,000,000** eligible adults.

| Iva's situation | Per year |
| --- | --- |
| Private reward now (was $80,000 before the economy suffered) | $50,000 |
| Flood damage to her household | $3,000 |
| Challenger's promised reward | $200,000 |
| Challenger's promise on floods | Fix them completely |

> [!question] Entry Prediction  
> Iva knows the flood program is failing. Her reward has already shrunk. The challenger offers four times as much **and** an end to the floods. Does she switch? Write down your answer and the one number you think matters most.

> [!check]- Answer & Why  
> She stays. The tempting step is to compare $200,000 with $50,000. That treats the challenger's offer as money already in hand. She receives it only if she is still among the 100 after the challenger takes over. The number that matters is her chance of being there.

### Conceptual Why + Worked Example

#### Why the offer shrinks

A challenger may need Iva's help to get in. Once in, he needs only *some* 100 people, and he has 1,000,000 to choose from. He can replace her with a relative, an old ally, or someone cheaper. Nothing forces him to keep his word. Selectorate theory, developed by Bruce Bueno de Mesquita and co-authors, puts weight on exactly this: the incumbent can buy support, while the challenger cannot guarantee a place in the future coalition. [econpapers.repec.org](https://econpapers.repec.org/RePEc:sae:jocore:v:60:y:2016:i:2:p:256-282)

To get a number, start with a deliberately simple assumption: the challenger has no special tie to anyone, so each selectorate member is equally likely to get a seat. Also assume Iva keeps her current seat if she stays loyal.

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![A person in a secure chair at a small table looks across at a challenger's equally small table, surrounded by a huge crowd competing for its empty chairs.](Attachments/ch06_it03_v1.webp)
*Switching trades a seat you hold for a chance at a seat many others could fill.*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

In the picture, **your secure seat** is Iva's current place, and the **same few seats** are the next coalition. The **huge selectorate** is her competition, and the **challenger's promise** is the invitation. The analogy breaks in one place: real challengers do not fill seats by lottery. Ties and history change the odds, as covered under Boundary Conditions.

#### Worked example

**Step 1. Count who is needed and who could serve.**  
W = 100 and S = 1,000,000.  
*Why:* a constitution might say millions of adults choose the president. Your count must follow whom he actually needs.

**Step 2. Value staying.**  
$50,000 − $3,000 = **$47,000**  
*Why:* Iva suffers from the floods too, so subtract her share of the harm. Do not ignore the bad policy.

**Step 3. Find the loyalty norm.**

$$
\frac{W}{S}=\frac{100}{1{,}000{,}000}=\frac{1}{10{,}000}=0.01\%
$$

*Why:* this is her estimated chance of keeping a seat under the challenger.

**Step 4. Value switching.**  
Multiply the promised reward by the chance of getting it. This gives the average worth of the gamble.

$$
\frac{1}{10{,}000}\times \$200{,}000 = \$20
$$

Grant the challenger a complete flood fix, so remaining damage is $0. Switching is worth **$20**.  
*Why:* a large prize with a tiny chance is worth little.

**Step 5. Compare.**  
$47,000 against $20. **Iva stays.**

**Step 6. Stress-test the verdict.**  
How reliable would the promise have to be before the two choices tie?

$$
p \times \$200{,}000 = \$47{,}000 \quad\Rightarrow\quad p = 23.5\%
$$

*Why:* even a 10% chance, 1,000 times better than our estimate, gives only $20,000. The conclusion does not hinge on the estimate being exact.

```mermaid
flowchart TD
    A["Policy fails: floods worsen"] --> B{"Iva compares her two futures"}
    B -->|Stay| C["Keeps seat: 50,000 reward minus 3,000 damage"]
    B -->|Switch| D["Challenger takes power"]
    D -->|"1 in 10,000"| E["Keeps a seat: gets 200,000"]
    D -->|"9,999 in 10,000"| F["Left out: gets no private reward"]
    C --> G["Worth 47,000"]
    E --> H["Average worth 20"]
    F --> H
    G --> I["Stay with the poor leader"]
    H --> I
```

#### What this overturns

"Supporters abandon a leader as soon as policy turns bad" skips Step 4. Here the policy is bad, Iva's reward has fallen, and she still stays. With these numbers, switching wins only if her current reward drops below $3,020, a fall of about 94\% from $50,000.

Ignorance is not the explanation either. Apply the **information test**: hand Iva a flawless report proving the walls are useless. None of the numbers in her comparison changes.

A small W/S therefore means a **strong** bond to the current leader. Where coalitions are a small slice of the selectorate, members are unlikely to make it into a challenger's coalition, which strengthens their loyalty. [independent](https://www.independent.org/tir/2004-05-winter/the-logic-of-political-survival/)

### Faded Example

A governor's school program rewards rising test scores. Teachers drill the test while reading ability falls. Omar is one of **300** people the governor needs, drawn from a selectorate of **600,000**.

- Omar's current reward: $40,000
- Harm to his family from weak schools: $4,000
- Challenger's offer: $120,000, plus a complete school fix

> [!question] Fill in the missing steps
>
> 1. W = 300, S = 600,000 *(done for you)*
> 2. Value of staying = $40,000 − $4,000 = $36,000 *(done for you)*
> 3. Loyalty norm = ______
> 4. Value of switching = ______
> 5. Verdict = ______
> 6. Chance needed for a tie = ______

> [!check]- Answer & Why  
> 3. 300 / 600,000 = **1 in 2,000** (0.05%). This is his estimated chance of a seat under the challenger.  
> 4. (1/2,000) × $120,000 = **$60**. The school fix removes the harm, so nothing more is subtracted.  
> 5. **Stay**, because $36,000 is far more than $60.  
> 6. $36,000 / $120,000 = **30%**. The promise would need to be 600 times more reliable than the base chance.
>
> The gamed test scores show that the policy is failing. They do not show that Omar's own deal has become worse than his alternative.

### Boundary Conditions & Failure Modes

| When the simple count breaks | What changes | What to do |
| --- | --- | --- |
| W is a large share of S | The chance of a seat under a challenger is high, so the bond is weak | Redo the count, including thinner private shares |
| Challenger is your sibling or long-time ally | Your chance is higher than W/S | Replace W/S with a justified higher estimate |
| Leader is running out of money or is gravely ill | Your "secure" reward is no longer secure | Lower the value of staying |
| Supporters can act together and protect one another's places | A promise may become enforceable | Ask who can punish a broken promise |
| It is unclear who counts in W or S | The ratio may be unreliable | State your assumptions and check rival explanations |

The last two rows matter beyond the classroom. Marcum and Brown propose a competing account that centers on whether the coalition can coordinate to sanction a leader. Gallagher and Hanson argue that W and S are hard to apply in authoritarian systems whose formal rules for leadership change are missing or carry little weight. Treat the loyalty norm as one causal mechanism to test, not a complete prediction. [econpapers.repec.org](https://econpapers.repec.org/RePEc:sae:jocore:v:60:y:2016:i:2:p:256-282)[isr.umich.edu](https://api.isr.umich.edu/?p=192276)

A loyal supporter also need not **like** the leader or believe the policy works. Staying can simply be the better of two options.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A health ministry reports shorter waiting lists because clinics delete patients who miss one call. Real waits grow. Lena is one of **500** supporters the leader needs, from a selectorate of **2,000,000**. She receives $30,000. The health failure costs her $6,000. A challenger offers $90,000 and a full fix.
>
> Does she switch? What chance would make the choices tie? A newspaper then exposes the deleted names. Under the stated assumptions, does your verdict change?

> [!check]- Answer & Why
>
> - **Stay:** $30,000 − $6,000 = $24,000.
> - **Loyalty norm:** 500 / 2,000,000 = 1 in 4,000.
> - **Switch:** (1/4,000) × $90,000 = $22.50.
> - **Verdict:** she stays.
> - **Tie:** $24,000 / $90,000 ≈ 26.7%.
> - **Newspaper:** the verdict does not change on these facts. The story reveals the failure but does not alter her reward, harm, or chance of a seat. It would matter if it changed one of those, for example by leaving the leader unable to pay.

> [!question] Transfer: two reforms  
> Return to Iva's case (W = 100, S = 1,000,000). Treat each reform separately.
>
> **Reform A:** eligibility expands to 3,000,000 adults, but the leader still needs only 100 people.
>
> **Reform B:** honest vote counting means the leader now needs 400,000 of the 1,000,000. The $5,000,000 private pot is split among them, giving $12.50 each. The challenger offers $50 and a flood fix. Flood damage is still $3,000.
>
> Which reform weakens loyalty, and why?

> [!check]- Answer & Why  
> **Reform A tightens loyalty.** The chance falls from 1 in 10,000 to 1 in 30,000, so the gamble falls from $20 to about $6.67. More people on paper means more competition for the same few seats. This assumes rewards stay unchanged.
>
> **Reform B weakens loyalty.**
>
> - Stay: $12.50 − $3,000 = −$2,987.50.
> - Switch: (400,000 / 1,000,000) × $50 = $20, with no remaining flood damage.
>
> Iva now does better by switching, assuming the challenger can deliver the fix. Her chance of inclusion is much higher, **and** the private reward that held her has become tiny beside the public harm.
>
> The lesson for any reform is to ask whether it changes W, S, or both. A wider vote alone does not guarantee a looser grip.

### Retention Anchors

**Decision trigger.** When you hear "Everyone can see this policy is failing, so why do they still back the leader?", compare each supporter's two futures.

**Procedure**

1. **Count** W and S.
2. **Value staying:** current reward minus the harm borne.
3. **Find the chance:** W/S, adjusted only for reasons you can state.
4. **Value switching:** chance × promised reward, minus any harm that would remain.
5. **Compare**, then ask what chance would produce a tie.

**Invariant.** Holding rewards and harms fixed, a smaller W/S makes the challenger's promise worth less and the current bond stronger.

**Common traps**

- Comparing the two rewards without including the chance of receiving the new one.
- Reading "small loyalty norm number" as "weak loyalty." It means the opposite.
- Assuming that better information alone will change a supporter's choice.
- Counting voters listed on paper as the people the leader needs.
- Treating W/S as exact when ties, coordination, or a collapsing budget change the odds.
