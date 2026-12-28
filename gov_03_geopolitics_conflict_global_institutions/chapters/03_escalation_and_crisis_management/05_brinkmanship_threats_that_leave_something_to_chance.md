## Brinkmanship: Threats That Leave Something to Chance

### Advance Organizer

This is Chapter 3, Escalation and Crisis Management. The last unit showed how a crisis can grow through accidents and unintended reactions. This unit asks: **can a side use that danger on purpose to get its way?** The next unit applies these ideas to nuclear forces.

Two refreshers:

- **Tying hands and sinking costs (ch02.it02):** tying hands makes backing down costlier later, while a sunk cost is paid now whatever happens next.
- **Inadvertent and accidental escalation (ch03.it04):** a conflict can grow beyond what leaders chose, through mishaps or through moves whose effects they did not foresee.

The puzzle comes from chapter 1. A threat to do something ruinous to yourself is hard to believe. Yet states in severe crises still pressure each other.

> [!question] Entry Prediction  
> Two climbers are roped together near a cliff. Ana wants Ben to give her the better path. She says, "Move, or I will jump." Ben knows Ana does not want to die. **Does Ana have any way left to pressure him?** Commit to an answer and a reason.

> [!check]- Answer & Why  
> Yes. Jumping on purpose is hard to believe, but Ana can step closer to the crumbling edge. Now there is *some* chance that both fall, even though neither wants it. She can choose a small danger when she would never choose certain death.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the rope and the edge

Picture the edge as a slope that gets steeper and looser. Each step toward it raises the chance of a slip. Ana chooses the step, but she does not choose whether the gravel gives way. Ben shares the danger because of the rope. Ana is saying: "I can live with this much danger longer than you can. Move."

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![Two roped climbers on a steepening slope above a drop. One steps toward the edge and loosens gravel while the other braces higher up.](Attachments/ch03_it05_v1.webp)
*One climber chooses the step; neither chooses whether the ground holds.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

**How the picture maps:** the rope is the danger falling on both, the step is the deliberate move, the gravel is chance, and the request to move is the demand.

**Where it breaks:** the climbers can see the edge and each other. States often cannot tell how close they are, or how much danger the other will accept. A state also acts through many people, any of whom may loosen the gravel. And two states need not fear the fall equally.

#### The three terms

- **Shared risk:** a chance of a bad outcome that would hit both sides and that neither fully controls.
- **Risk manipulation:** deliberately raising or lowering that chance to influence the other side.
- **Brinkmanship:** pressing a demand by raising shared risk and waiting for the other side to give way.

Thomas Schelling, an economist who studied conflict, called the key idea the threat that leaves something to chance. [en.wikipedia.com](https://en.wikipedia.com/wiki/Brinkmanship)

#### A historical case: Cuba, October 1962

The United States found Soviet nuclear missiles being installed in Cuba. It declared a "quarantine," a naval cordon to stop further weapons shipments, and demanded removal of the missiles. The cordon was a chosen step that brought armed forces of both sides close together.

Then events ran past the plans. On October 27, a Soviet air defense commander on his own authority had an American U-2 spy plane shot down over Cuba, killing the pilot. Another U-2, on a different mission, lost its way and crossed into Soviet airspace. US ships also dropped practice depth charges (small underwater explosives) to force up a Soviet submarine that, unknown to the Americans, carried a nuclear weapon. [cuban missile crisis +2](https://www.airandspace.si.edu/stories/editorial/cuban-missile-crisis)

Soviet leader Nikita Khrushchev had already written that both sides were tightening a knot of war that might become impossible to untie. On October 28 he announced that the missiles would be withdrawn. This was not a one-sided surrender: the United States pledged not to invade Cuba and also secretly agreed to remove its own missiles from Turkey. [Policy Series: The Madman Myth: Trump and the Bomb +2](https://issforum.org/policy/1-5w-madman)

#### Representational: a ladder of danger

Now simplify. Two invented states, Veltria and Oskan, dispute Veltria's demand to inspect Oskan's cargo ships. The percentages are teaching numbers; no real crisis comes with exact ones.

| Step Veltria takes | Chance of disaster at that step | Veltria accepts up to 20% | Oskan accepts up to 10% |
| --- | --- | --- | --- |
| Shadow the ships | 2% | Stays | Stays |
| Warships block the route | 8% | Stays | Stays |
| Armed jets patrol beside the ships | 15% | Stays | **Over its limit** |

At the third step, Oskan is likelier to yield. Veltria is also in danger, but not yet more than it will accept.

#### Abstract: where the limit comes from

Count everything relative to yielding, which scores 0.

- $W$ = how much **better** winning is than yielding (what is at stake)
- $D$ = how much **worse** disaster is than yielding
- $p$ = chance of disaster if you stand firm

Assume for now that if you stand firm and disaster does not strike, the other side gives way. Standing firm beats yielding when its expected value is above 0:

$$
(1-p)W - pD > 0 \quad\Longrightarrow\quad p < \frac{W}{W+D}
$$

Call $p^* = \frac{W}{W+D}$ the side's **risk limit** (its risk tolerance): the largest chance of disaster it will accept to win. This is the same move you used to derive how believable a threat must be (ch01.it03): compare two choices and solve for the tipping probability.

**The invariant rule:** as shared risk rises, the side whose limit is crossed first is likelier to yield. Higher stakes raise the limit. A worse view of disaster lowers it.

#### Worked example

| Step | Veltria | Oskan | Why |
| --- | --- | --- | --- |
| 1. Read the payoffs | $W=20$, $D=80$ | $W=10$, $D=90$ | Stakes and fear of disaster both matter |
| 2. Find the limit | $20/100 = 20\%$ | $10/100 = 10\%$ | This is the most danger each will accept |
| 3. Value standing firm at 15% | $0.85(20) - 0.15(80) = 5$ | $0.85(10) - 0.15(90) = -5$ | Above 0 means stay; below 0 means yield |
| 4. Predict | Stays | Likelier to yield | 15% falls between the two limits |

To coerce, Veltria needs a step that is **above the target's limit and below its own**.

#### Faded example

> [!question] Complete the prediction  
> Marrow has $W=30$, $D=270$. Tesk has $W=20$, $D=80$. The current step carries a 14% chance of disaster. Marrow has more at stake. Find both limits and say who is likelier to yield.

> [!check]- Answer & Why  
> Marrow: $30/300 = 10\%$. Tesk: $20/100 = 20\%$. **Marrow is likelier to yield**, because 14% exceeds its limit but not Tesk's. Its stakes are higher, but it also sees disaster as far worse. Stakes alone do not decide the contest.

---

### First-Principles Mechanism & Misconceptions

#### Why chance restores some believability

A deliberate disaster requires someone to choose it at the final moment. A risky step requires only that someone accept a *chance* of it, in return for a chance of winning. Once the step is taken, part of what follows is out of the leader's hands. So the other side cannot safely reason, "They would never choose disaster, so I am safe."

```mermaid
flowchart TD
    A["Raiser makes a demand"] --> B["Raiser takes a risky step"]
    B --> C["Shared chance of disaster rises"]
    C --> D{"Compare that chance with each side's limit"}
    D -->|"Above target's limit only"| E["Target likelier to yield"]
    D -->|"Above raiser's limit only"| F["Raiser likelier to yield"]
    D -->|"Below both limits"| G["Contest continues"]
    D -->|"Above both limits"| J["Both want out; who moves first is unclear"]
    C --> H["Chance events neither side chose"]
    H --> I["Disaster can occur before anyone yields"]
    G --> H
```

#### Waiting is not free

Suppose a standoff carries a 5% chance of disaster each day, applied afresh to crises that survived the day before. That independence is an assumption. Out of 1,000 such standoffs, about 50 end in disaster on day 1, then about 48, 45 and 43 on days 2 to 4. That totals about 185, or nearly 19%. Staying below a daily limit does not make a long contest safe.

#### Misconception: "A threat that would also ruin the threatener can never influence anyone"

> [!question] Predict  
> A side has $W=10$ and $D=90$. Compare two threats: (a) "Refuse and I will deliberately cause disaster." (b) "I will take a step with a 5% chance of disaster." Could the side sensibly carry out either?

> [!check]- Answer & Why  
> **Refute:** (a) is empty on these payoffs. After a refusal, causing disaster scores $-90$ and yielding scores 0. But (b), if it would make the other side give way, scores $0.95(10) - 0.05(90) = 5$. It is worth taking.
>
> **Repair:** a ruinous *certain choice* may be unbelievable while a ruinous *possibility* is believable. It works only if the other side notices the risk and its own limit is below 5%. It can also fail catastrophically.

#### Boundary conditions

- **No element of chance, no brinkmanship.** A punishment that the threatener fully controls works through other routes.
- **Limits are hidden.** Each side may misjudge the other's resolve, so both keep climbing.
- **Risk may not come down on command.** Orders take time, and local commanders may act first.
- **"Likelier" is not "certain."** The model is a one-round simplification. Real settlements, as in 1962, can involve movement by both sides.
- **Trade ties do not cut the rope.** Losing trade can enlarge $D$ and lower a side's limit. It does not make the risk zero, and unequal dependence can leave one side with the higher limit.

#### Is there a referee?

The UN Charter restricts the threat and use of force, but anarchy still applies: no higher enforcer automatically stops the climbers. The Security Council can act only with enough member votes and no veto (a blocking "no") from any of its five permanent members. In 1962 both the United States and the Soviet Union held that veto. The Council could host the argument, and the US ambassador confronted the Soviets there, but it could not impose a ruling on either power. Law and institutions can shape costs and reputations. Their enforcement still depends heavily on members. [blogs.dickinson.edu](https://blogs.dickinson.edu/hist-coldwar/?p=124)

#### Judging the other side's limit

An intelligence judgment should keep three things apart:

| Layer | Example |
| --- | --- |
| Observation | Oskan ordered its cargo ships to slow down |
| Inference | Oskan may think the current danger is near its limit |
| Assumption | The order came from national leaders and was not caused by engine trouble or weather |

One slowdown does not establish a limit. Ask how often ships slow for ordinary reasons (the base rate), then update.

---

### Contrasting Cases

| Case | Shared risk partly left to chance? | Raised on purpose? | Tied to a demand? | Verdict |
| --- | --- | --- | --- | --- |
| 1962 quarantine | Yes | Yes | Yes: remove missiles | Brinkmanship |
| Fighter pilots ordered to fly very close until patrols stop | Yes: collision | Yes | Yes: end patrols | Brinkmanship |
| A navigation error carries a military plane into rival airspace | Yes | No | No | Accidental escalation |
| "Change your policy by Friday or face a 25% tariff" | No: the threatener controls whether to impose it | No | Yes | **Non-example:** compellence by controlled punishment |

The tariff may hurt both economies. Mutual harm alone is not enough. Brinkmanship needs a danger that is raised deliberately and not fully controlled afterward.

The Cuba case holds two categories at once. The quarantine was chosen; the October 27 mishaps were not. The mishaps added to the pressure, but it would be wrong to read them as moves that leaders had planned.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain how a side can coerce with a danger it would never choose to make certain. Name what sets its limit.

> [!check]- Answer & Why  
> It takes a step creating a shared chance of disaster that neither side fully controls. Accepting a small chance can be worthwhile even when choosing certain disaster is not. Its limit, $W/(W+D)$ in this model, rises with the stakes and falls as disaster looks worse compared with yielding. The side whose limit is crossed first is likelier to yield.

> [!question] 2. Discrimination  
> Which is brinkmanship? (a) A state seizes a rival's bank funds until prisoners are released. (b) A state sends armed ships to hold a collision course until a rival leaves disputed water. (c) A tired radar operator mistakes birds for missiles.

> [!check]- Answer & Why  
> Only **(b)**: a deliberate step, a shared danger partly left to chance, and a demand. In (a) the threatener controls the pressure, so it is compellence without risk manipulation. In (c) there may be grave danger, but nobody raised it to get something.

> [!question] 3. Novel transfer  
> Lorin and Castamar are locked in a dispute over an airspace corridor. Lorin has $W=15$, $D=60$. Castamar has $W=24$, $D=216$. Lorin's jet patrols create a 12% chance of disaster.  
> (a) Who is likelier to yield?  
> (b) Castamar's leader then makes a public pledge, so that yielding now carries an extra political cost of 36. What changes? Suppose Lorin raises the risk to 22%.  
> (c) A report says, "Castamar recalled one patrol after a near miss, so it is about to give in." Separate observation, inference and assumption.

> [!check]- Answer & Why  
> **(a)** Lorin's limit is $15/75 = 20\%$; Castamar's is $24/240 = 10\%$. At 12%, Castamar is likelier to yield.
>
> **(b)** Yielding is now 36 worse. So winning is $24+36=60$ better than yielding, and disaster only $216-36=180$ worse than yielding. Castamar's limit becomes $60/240 = 25\%$. At 22%, Lorin is over its limit and Castamar is not, so **Lorin is likelier to yield**. This assumes Lorin's payoffs are unchanged and the pledge really binds.
>
> **(c)** Observation: one patrol was recalled after a near miss. Inference: Castamar is close to yielding. Assumption: the recall was a political decision about the dispute. Fuel, damage or routine rotation could also explain it. The claim "about to give in" is stronger than this evidence supports.

> [!question] 4. Spiral link  
> Castamar also spent heavily to move its fleet, money it cannot recover whether it wins or yields. Does this change its risk limit the way the public pledge did? Why?

> [!check]- Answer & Why  
> Not in this model. A sunk cost lowers every outcome by the same amount, so the *differences* $W$ and $D$ stay the same. It may signal resolve if only a determined side would pay it. The pledge ties hands: it lowers the value of yielding specifically, which raises the limit. That makes standing firm more believable, and also means Castamar may stay in a more dangerous contest.

---

### Retention Anchors

**Primitives**

- **Shared risk:** falls on both; neither fully controls it.
- **Risk manipulation:** deliberately moving that risk up or down.
- **Brinkmanship:** raising it to press a demand.
- **Risk limit:** $p^* = \frac{W}{W+D}$, within the simple model.

**Causal edges**

- Risky step → shared danger rises → lower-limit side is likelier to yield.
- Higher stakes → higher limit.
- Worse disaster → lower limit.
- Costlier to yield (tied hands) → higher limit.
- Longer exposure → more accumulated chance of disaster.

**Refuted misconceptions**

- Self-ruinous danger can still influence when it is a *chance* and not a required deliberate choice.
- Legal rules and the UN do not supply a sovereign referee.
- Trade ties can raise the cost of conflict but do not guarantee peace.

**One line:** the climber who can bear standing nearer the edge has the advantage, but the gravel can give way under both.
