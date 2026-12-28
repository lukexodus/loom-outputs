## Extended Deterrence and Tripwires

### Advance Organizer

So far you have asked how a state makes **its own** threat believable. This unit asks a harder question: will an attacker believe that one state will fight for **someone else**?

Three roles appear throughout:

| Role | Meaning |
| --- | --- |
| **Patron** | The state promising protection |
| **Ally** | The state or place being protected |
| **Adversary** | The state the patron wants to stop from attacking |

**Refreshers**

- **Denial versus punishment:** denial stops an attacker from getting what it wants, while punishment makes getting it too costly.
- **Tying hands versus sinking costs:** tying hands raises the price of backing down *later*, while sinking costs pays a price *now* to show seriousness.

There is no higher enforcer above states, so a signed promise to defend someone does not carry itself out. The adversary has to guess what the patron will actually choose. The next unit, on the alliance dilemma, builds on that problem.

### Entry Prediction

> [!question] Commit before reading on  
> During the Cold War, the United States, Britain and France kept a small military force in West Berlin, a city surrounded by Soviet-controlled East Germany. The force could not have held the city.
>
> Suppose these troops are withdrawn and replaced with a firmly worded written promise, backed by large armies far away. Is West Berlin **safer, less safe, or unchanged**? Write one sentence explaining why.

> [!check]- Answer & Why  
> **Less safe, according to deterrence logic.** With the troops present, taking the city means attacking American, British and French soldiers. Without them, the adversary might take the city first and leave the patrons to decide, calmly, whether it is worth starting a war to get it back. The promise is the same size, but the choice the patron would face is different.

### Intuition to Formalism

#### 1. The concrete case

West Berlin sat more than 100 miles inside Communist East Germany, and its Western garrisons would certainly have been overrun in a war. A *garrison* is a force stationed to hold a place. An *enclave* is a piece of territory cut off inside someone else's. [asiatimes](https://asiatimes.com/?p=403491)

<!-- tapestry-visual:start id=ch02.it03.v1 -->
![Schematic map showing West Berlin as a small enclave with a few Western soldiers, encircled by much larger Soviet forces inside East Germany, far from West Germany.](Attachments/ch02_it03_v1.webp)
*The garrison cannot hold the city, but the city cannot be taken without fighting the garrison.*
<!-- tapestry-visual:end id=ch02.it03.v1 -->

In the picture, the **West Berlin enclave** is far from **distant help**, and the **small Allied garrison** faces vastly larger **surrounding forces**. The garrison was about 12,000 troops, facing some 338,000 Soviet troops in East Germany (figures reported when the Allies left in 1994). [tampabay](https://www.tampabay.com/archive/1994/09/09/last-allies-leave-berlin/)

The strategist Thomas Schelling asked what so few soldiers could do. His answer was that they could die, dramatically enough that the fighting could not end there. [heraldnet](https://heraldnet.com/opinion/comment-ukraine-peace-talks-hinge-on-u-s-security-guarantee)

That gives two terms:

- **Extended deterrence:** discouraging an attack on an *ally* by threatening consequences from the *patron*.
- **Tripwire force:** patron troops placed where an attack must hit them. They are there less to win the local fight than to make the patron much more likely to join a larger one.

#### 2. The causal picture

```mermaid
flowchart TD
    A["Adversary considers attacking the ally"] --> B{"Can it succeed without hitting patron troops?"}
    B -- "Yes" --> C["Patron weighs only the ally's loss against the cost of war"]
    B -- "No" --> D["Patron soldiers are killed or captured"]
    D --> E["Staying out now carries an extra political cost"]
    C --> F["Adversary's estimate that patron fights is lower"]
    E --> G["Adversary's estimate that patron fights is higher"]
    F --> H{"Is that estimate below the credibility threshold?"}
    G --> H
    H -- "Yes" --> I["Attack looks worthwhile"]
    H -- "No" --> J["Waiting looks better"]
```

Here are **invented payoffs** for the patron's choice after an attack. Higher (less negative) is better.

| Situation | Fight | Stay out | Best response |
| --- | --- | --- | --- |
| No patron troops hit | $-50$ | $-20$ | Stay out |
| Patron troops hit | $-50$ | $-20-40=-60$ | Fight |

The extra $-40$ is the cost of visibly backing down after your own soldiers have been attacked: public anger, damaged reputation, other allies doubting you. The garrison has not made war any cheaper. It has made **staying out more expensive**.

#### 3. The abstract rule

Call these:

- $S$: what the patron loses if the ally falls
- $C$: the extra cost of staying out after its own troops are hit
- $F$: the patron's cost of fighting

The patron prefers to fight when:

$$
S + C > F
$$

The adversary cannot read these numbers, so it holds an **estimate** $p$ of the probability that the patron fights. Let $G$ be the adversary's gain if unopposed, $L$ its loss if the patron fights, and $0$ the value of waiting. Attacking has expected value:

$$
pa = p(-L) + (1-p)G
$$

Here $pa$ is just the name for "payoff from attacking." It is above zero when:

$$
p < p^* = \frac{G}{G+L}
$$

$p^*$ is the **credibility threshold**. A tripwire helps deter when it pushes the adversary's $p$ up to at least $p^*$.

### First-Principles Mechanism & Misconceptions

#### Why it works: three links, all required

1. **Contact:** the attack cannot reach its goal without hitting patron troops.
2. **Consequence:** hitting them changes what the patron would want to do next.
3. **Belief:** the adversary sees links 1 and 2 *before* deciding.

If any link breaks, the troops may still be present, but they do much less.

#### Worked example: Berlin with illustrative numbers

The payoffs and probabilities below are invented to show the reasoning. They are not historical estimates.

**Step 1. Name the roles.** The patrons are the Western Allies, the protected place is West Berlin, and the adversary is the Soviet Union. *Why:* you need to know whose choice creates the deterrent.

**Step 2. Find the patron's choice with no garrison.** Stay out $=-20$ and fight $=-50$, so the patron stays out. *Why:* a threat the patron would not want to carry out is weak.

**Step 3. Add the garrison.** Stay out becomes $-60$, so fighting at $-50$ is now better. *Why:* $S+C = 20+40 = 60 > 50$.

**Step 4. Translate this into the adversary's belief.** Say $p$ rises from $0.25$ to $0.75$. It does not reach $1$. *Why:* the adversary is still unsure of the patron's real payoffs.

**Step 5. Find the credibility threshold.** With $G=40$ and $L=60$:

$$
p^* = \frac{40}{40+60} = 0.4
$$

**Step 6. Compare.**

- Without troops: $0.25(-60)+0.75(40)=15$, so attacking beats waiting.
- With troops: $0.75(-60)+0.25(40)=-35$, so waiting beats attacking.

**Conclusion:** the garrison can reverse the adversary's best response without being able to win a single local battle.

#### Faded example: you finish it

> [!question] Does this tripwire work?  
> The patron Auria places 200 soldiers in its ally Belmar. An attack must hit them.
>
> - Adversary: $G=30$, $L=70$
> - Patron: $S=25$, $C=30$, $F=80$
> - Adversary's estimate: $p=0.2$
>
> **Given:** contact is satisfied.  
> **You complete:** (a) $p^*$, (b) the patron's best response, (c) whether the adversary attacks, and (d) how large $C$ must be to change the patron's choice.

> [!check]- Answer & Why  
> **(a)** $p^* = 30/(30+70)=0.3$.
>
> **(b)** Stay out $=-(25+30)=-55$ and fight $=-80$, so Auria stays out.
>
> **(c)** $0.2(-70)+0.8(30)=10>0$, so the adversary attacks. Its estimate is below $p^*$.
>
> **(d)** $C>55$, because $25+C$ must exceed $80$.
>
> **Why it matters:** soldiers in the path are not enough. Their loss must weigh heavily enough against the cost of war, and the adversary must believe that it does.

#### Misconception: "A force too small to win is useless"

**Predict.** A commander says, "Our 500 troops would be overrun in a day, so they add nothing." Do you agree?

**Refute.** This judges the force only as *denial*. A tripwire mainly supports *punishment*: it raises the chance that a much larger force arrives later. Losing the first fight and helping to deter it can both be true.

**Repair.** Ask two separate questions: "Can this force stop the attack?" and "Does attacking it change what the patron will do?"

**Do not overcorrect.** "Any token force works" is also wrong. Political scientists Dan Reiter and Paul Poast argue that casualties among a small force may not trigger wider intervention, and that an attacker may seize its objective quickly anyway. In their view, deterrence needs forces large enough to change the local balance. This is a live disagreement with Schelling's logic. [tnsr](https://tnsr.org/2021/06/the-truth-about-tripwires-why-small-force-deployments-do-not-deter-aggression)

#### What lowers belief: decoupling

**Decoupling** is a weakening of the link between the patron's security and the ally's, so that the patron can more plausibly separate its own fate from the ally's. (This is different from "economic decoupling," which concerns cutting trade and investment ties.)

Once Soviet nuclear missiles could reach American cities, defending Europe could cost the United States far more. In 1961, French President Charles de Gaulle asked President Kennedy whether America would be ready to trade New York for Paris. Kennedy reportedly gave no direct answer, replying that what counted was Soviet belief. [warontherocks](https://warontherocks.com/the-tangled-fates-of-pittsburgh-and-paris/)[cbc](https://www.cbc.ca/1.7476724)

In the model, $F$ rises. If it moves from $50$ to $90$, then $S+C=60$ is no longer enough, even with the garrison in place.

The worry returned in the late 1970s. European anxiety grew in 1977 as US–Soviet arms talks left out the new Soviet SS-20 missile, which threatened Europe. NATO decided in 1979 to prepare new US missiles for basing in Europe while also seeking arms talks. One aim was to tie American and European security back together. [Time](https://time.com/archive/6858925/yankee-dont-go-home)

#### What raises or lowers belief

| Change | What moves | Likely effect on deterrence |
| --- | --- | --- |
| Troops placed where any attack must pass | Contact becomes surer | Stronger |
| Troops moved away from the likely route | Contact breaks | Weaker |
| Patron leaders publicly stake their reputation on the ally | $C$ rises | Stronger |
| Adversary can now strike the patron's cities | $F$ rises | Weaker (decoupling) |
| Ally becomes more valuable to the patron | $S$ rises | Stronger |
| Prize becomes more valuable to the adversary | $p^*$ rises | Harder to deter |
| Forces large enough to slow or stop a quick grab | Denial is added | Stronger |

### Contrasting Cases

| Question | West Berlin, Cold War | South Korea, mid-1950 | Non-example: rear base |
| --- | --- | --- | --- |
| Patron troops | Small garrison | A few hundred remaining | Thousands, 600 km from a disputed island |
| Must an attack hit them? | Yes, to take the city | Much weaker contact than a garrison holding the target | No |
| Could they win locally? | No | No | Irrelevant if they never engage |
| What happened | No invasion | North Korea invaded; the US fought anyway | Hypothetical |
| Lesson | Consistent with tripwire logic | A token presence can fail to persuade | Presence in a country is not automatically a tripwire |

**Korea.** American forces had been sharply reduced during 1949. Reiter and Poast argue that this reduction helped persuade Stalin that North Korea could win quickly before substantial help arrived. Other factors also shaped his decision, so do not treat the drawdown as the sole cause. Notice that the patron **did fight**. Deterrence depends on what the adversary expects beforehand, which can differ from what the patron later does. [tnsr](https://tnsr.org/2021/06/the-truth-about-tripwires-why-small-force-deployments-do-not-deter-aggression)

**Berlin, as an intelligence judgment.**

- **Observation:** troops were present and no invasion occurred.
- **Inference:** the troops deterred an invasion.
- **Assumption hiding inside it:** the Soviet leadership otherwise wanted to invade.

Reiter and Poast, drawing on archival scholarship, argue that neither Stalin nor Khrushchev intended to invade West Berlin. If so, the quiet outcome cannot by itself show that the tripwire worked. Berlin is an excellent case for understanding the **mechanism**, but weaker evidence that the mechanism **caused** the peace. [tnsr](https://tnsr.org/2021/06/the-truth-about-tripwires-why-small-force-deployments-do-not-deter-aggression)

### Exit Check

Answer each without looking back.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how a garrison that would be defeated in a day can still deter an attack.

> [!check]- Answer & Why  
> An attack must hit the patron's soldiers, which makes staying out more costly for the patron. The adversary therefore rates a patron response as more likely. If that estimate reaches the credibility threshold, waiting is better than attacking.
>
> A complete answer includes contact, the patron's changed choice and the adversary's belief. "Soldiers would die" alone leaves out why that matters.

> [!question] 2. Discrimination  
> An adversary wants a border district. Which of these is a tripwire?
>
> - (a) 400 patron soldiers on the only road into the district
> - (b) 20,000 patron troops at a distant port
> - (c) A signed treaty with no patron troops
> - (d) 40,000 patron troops at the border, able to halt the attack

> [!check]- Answer & Why  
> **(a)** is the clearest tripwire: small, and in the unavoidable path.
>
> **(b)** is not one for this attack, because the district can be taken without touching the troops. They may still matter as later reinforcement.
>
> **(c)** can be an attempt at extended deterrence, but it has no tripwire.
>
> **(d)** is mainly deterrence by denial. Attacking it would also draw in the patron, but it is more than a tripwire.

> [!question] 3. Novel transfer  
> An analyst reports the following about the island of Oru, part of a state allied to Tavria. The adversary claims the island.
>
> - Tavria has moved its 300 soldiers from Oru to the ally's main island "for seasonal training."
> - The adversary has tested a missile able to reach Tavria's cities.
> - Tavria's leader has repeated that the promise is "unshakeable."
>
> How has deterrence probably changed? Separate one observation from one inference, and name one piece of evidence that would change your judgment.

> [!check]- Answer & Why  
> **Judgment:** deterrence of an attack on Oru has probably weakened. Contact is broken, and the missile may raise $F$, creating decoupling pressure. The repeated statement adds little if it creates no new cost for backing down.
>
> **Observation:** the soldiers moved. **Inference:** the adversary now rates a Tavrian response as less likely. The adversary's belief has not been directly observed.
>
> **Evidence that could change it:** the soldiers return on a fixed, short schedule; Tavrian ships or aircraft are positioned so that an attack must engage them; or reliable reporting shows that adversary planners still expect Tavria to fight.
>
> **Limit:** weaker deterrence does not mean an attack will happen. That also depends on the adversary's gains, losses and intentions.

> [!question] 4. Spiral link  
> A patron spends $2 billion on barracks and stations 500 soldiers on an ally's frontier. What is the sunk cost, what ties its hands, and is the force mainly denial or punishment?

> [!check]- Answer & Why  
> **Sunk cost:** money already spent, which cannot be recovered whatever happens. It may show seriousness.
>
> **Tied hands:** the soldiers' exposure, because staying out after they are attacked would carry a new cost. This is weaker if the patron can quietly withdraw them first.
>
> **Main function:** punishment, assuming 500 troops cannot stop the attack. The threatened punishment comes mostly from the larger forces that may follow.

### Retention Anchors

**Primitives**

- **Extended deterrence:** a patron deters an attack on an ally.
- **Tripwire force:** exposed patron troops that raise the cost of staying out.
- **Decoupling:** the patron's security becomes more separable from the ally's.

**Causal edges**

- Attack must hit patron troops → staying out costs more → estimated $p$ rises.
- Estimated $p \ge p^*$ → attacking is no better than waiting.
- Patron's cost of fighting rises → estimated $p$ falls.
- Troops removed from the path → contact breaks → the tripwire weakens.

**Refuted misconceptions**

- "Too small to win means useless." A force can matter by changing what comes next.
- "Any token force guarantees protection." Its loss may not be enough to bring the patron in.
- "No attack proves deterrence worked." First ask whether an attack was ever intended.
