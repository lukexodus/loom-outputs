## Deterrence as Changing the Calculation

### Advance Organizer

In *Cuba 1962: Reconstructing the Choices*, the direct prerequisite, you rebuilt a crisis from what each side could do and when. This unit asks what makes one side **not** do something it could do.

The problem is this: one state wants to stop another from taking an action, preferably without fighting. Because of anarchy (no higher enforcer), nobody else is guaranteed to stop it. The other side will make its own choice.

| You already have | This unit adds | Next unit asks |
| --- | --- | --- |
| Challenger, defender, payoff ranking, best response | How a threat can change the challenger's choice | What if the challenger is unsure what the defender will do? |

> [!question] Entry Prediction  
> State D is far stronger than State C. D says, "Seize that island and we will fight you."
>
> C's leaders fully believe D, and they expect to lose the fight. They also believe that if they do nothing, their government will collapse within a year.
>
> Will the threat stop C? Commit to yes or no, and give one reason.

> [!check]- Answer & Why  
> **Probably not.** A losing war is very bad, but C's leaders may see collapse as even worse. A threat has to be compared with what happens to C if it holds back. D's strength tells you only about one side of that comparison.

### Intuition to Formalism (Concreteness Fading)

#### A concrete crisis

Two invented countries share a river. **Tessia** controls a dam upstream. **Orun**, downstream, is considering seizing it. Tessia announces: "Seize the dam and we will retake it by force."

Orun is the challenger and Tessia is the defender. Tessia is attempting **deterrence**: using a threat to persuade another actor not to take an action it has not yet taken.

Orun's leaders can picture three results:

- **Unopposed:** they seize the dam and Tessia does nothing.
- **Fight:** they seize the dam and Tessia attacks.
- **Wait:** they leave the dam alone.

Which result follows from seizing depends partly on Tessia's **resolve**: its willingness to carry out the threat even though doing so will cost it. Resolve differs from capability. Capability is what Tessia *can* do. Resolve is whether it is *willing* to pay to do it. Orun cannot see resolve directly, so it has to judge it.

#### The picture

```mermaid
flowchart TD
    C{"Orun chooses"}
    C -->|Act| Q{"What does Orun believe Tessia will do?"}
    C -->|Wait| W["W: what Orun expects if it holds back"]
    Q -->|Tessia fights| F["A: a fight, shaped by both sides' capabilities"]
    Q -->|Tessia stays out| U["A: dam taken unopposed"]
    F --> K["Compare A with W in Orun's ranking"]
    U --> K
    W --> K
```

Only one of the two "A" boxes is used: the one Orun believes will happen. Comparing that result with the result of holding back is the **acting versus waiting comparison**.

#### The invariant rule

Let $A$ be the rank of the result the challenger expects if it acts, and $W$ the rank of the result it expects if it waits. A higher rank is better.

$$
\text{The challenger holds back when } W > A
$$

If $A > W$, it acts. If the two are about equal, this rule cannot settle the choice. In this unit the challenger has one best guess about the defender.

#### Worked example

**Step 1: Name the challenger and the action.** Orun; seizing the dam. *Why:* the comparison belongs to whoever is deciding whether to act.

**Step 2: Rank the results as Orun sees them** (3 = best). Unopposed 3, Wait 2, Fight 1. *Why:* Orun would love a free dam, but it would rather go without than fight for it.

**Step 3: Find $A$.** Orun believes Tessia will fight, so $A = 1$. *Why:* the unopposed result is attractive, but Orun does not think it is available.

**Step 4: Find $W$.** Water still flows adequately, so $W = 2$.

**Step 5: Compare.** $2 > 1$, so Orun holds back. **The threat deters.**

Now change one thing at a time:

| Case | What Orun believes | Ranking (3 = best) | $A$ vs $W$ | Result |
| --- | --- | --- | --- | --- |
| 1. Base case | Tessia will fight; waiting is bearable | Unopposed > Wait > Fight | 1 < 2 | Deters |
| 2. Doubts resolve | Tessia has a big army but will not use it | Unopposed > Wait > Fight | 3 > 2 | Fails |
| 3. Drought | Tessia will fight; waiting means famine | Unopposed > Fight > Wait | 2 > 1 | Fails |

Case 2 fails because of the **belief about what Tessia will do**. Case 3 fails because **waiting got worse**, although Tessia's threat did not change at all.

#### Faded example

> [!question] Your turn: complete steps 3 to 5  
> Start from Case 3, the drought. Tessia keeps its threat and also offers guaranteed water releases. Orun believes the water will really arrive.
>
> 1. Challenger and action: Orun; seizing the dam.
> 2. Ranking: Unopposed 3, Wait-with-water 2, Fight 1.
> 3. $A =$ ?
> 4. $W =$ ?
> 5. Verdict, and which part of the comparison did the offer change?

> [!check]- Answer & Why  
> $A = 1$, because Orun still expects a fight. $W = 2$, because holding back now comes with water. Since $2 > 1$, the threat deters.
>
> The offer changed **the value of waiting**. Tessia added no military strength. A defender can support deterrence by making restraint livable as well as by making action costly.

### First-Principles Mechanism & Misconceptions

#### Why it works

In *When My Best Move Depends on Yours*, your best response changed with the other player's choice. Deterrence uses that link. The defender does not control the challenger's hand. It tries to change what the challenger's best response is.

So everything runs through the challenger's beliefs. An army the challenger thinks will stay home does little to lower $A$. A small army that the challenger expects to fight hard may lower it enough.

#### Filling in the comparison like an analyst

No one hands you $A$ and $W$. You build them, and you label how you know each piece.

| Claim about Orun | Type | What would change your view |
| --- | --- | --- |
| Reservoirs stand at 30% of normal | Observation | New measurements |
| Leaders think waiting means crop failure | Inference | Evidence of food imports being arranged |
| Leaders fear famine more than war losses | Assumption | Statements or past choices showing otherwise |

A common shortcut is to fill in $A$ and $W$ with **your own** ranking. The question is how the challenger's decision makers rank them, and they may weigh things very differently from you.

#### Misconception 1: "Deterrence just means having overwhelming force"

> [!question] Predict  
> Tessia doubles its army. Orun still believes Tessia will not use it to retake the dam. Does deterrence improve?

> [!check]- Answer & Why  
> **Refute:** Under that belief, Orun still expects the unopposed result, so $A$ is unchanged.
>
> **Repair:** Force matters when it changes the result the challenger expects from acting. Capability affects how bad a fight would be. Belief about resolve affects whether the challenger expects a fight at all. (A much bigger army might also change that belief, but that would need evidence.)

#### Misconception 2: "A frightening enough threat will always deter"

> [!question] Predict  
> In Case 3, Tessia makes the threatened fight even more destructive. Is deterrence now certain?

> [!check]- Answer & Why  
> **Refute:** It works only if the fight drops **below** waiting in Orun's ranking. If famine and the fall of the government still look worse, Orun still acts.
>
> **Repair:** "Frightening" describes $A$ alone. Deterrence depends on $A$ **compared with** $W$.

#### Law, trade and international bodies

Each of these can affect the comparison, but none settles it automatically.

| Claim to test | What is actually true |
| --- | --- |
| "International law forbids it, so it won't happen." | The UN Charter broadly prohibits force between states, with exceptions such as self-defense. No world government reliably enforces it. It matters through what states do in response and how much the challenger cares about breaking it. |
| "They trade heavily, so there will be no war." | Expecting to lose trade can lower $A$. It does not guarantee $W > A$. Britain and Germany were major trading partners before fighting each other in 1914. |
| "The United Nations will stop it." | The UN Security Council's power to order action depends on its members. Any of five permanent members (China, France, Russia, the UK, the US) can block a decision with a "no" vote, called a veto. |

#### Where the model stops

- A "state" is several people who may rank results differently. Check who actually decides.
- The comparison uses what the challenger **believes**, whether or not that belief is correct.
- Quiet is not proof of success. The challenger may never have wanted to act.

### Contrasting Cases

#### Japan, 1941: great strength, but no restraint

The United States was far stronger industrially and wanted to halt Japanese expansion. After Japan moved into southern French Indochina, American oil exports to Japan had effectively stopped by August 1941. The United States had been supplying about 80 percent of Japan's oil. [ems.psu.edu](https://courses.ems.psu.edu/egee120/node/532)[historynet](https://historynet.com/mystery-pearl-harbor/)

Waiting now looked grim. Japanese leaders faced economic ruin or giving in to American demands to leave China. A study published through the US Army War College concludes that the embargo did not deter Japan, and instead prompted a decision to invade Southeast Asia. Japan decided on 1 December 1941 to go to war with the United States and Britain. [Share This Article +2](https://historynet.com/mystery-pearl-harbor/)

Japan's leaders did not need to think war was safe. They needed to see it as better than the alternatives they were willing to consider. Some hope that the United States would eventually accept a settlement also made acting look better. The oil cutoff was a major cause, though not the only one.

#### Berlin, 1948–49: restraint

The Soviet Union blocked land routes into West Berlin. The United States and Britain supplied the city by air, and Soviet forces did not shoot the planes down.

**[Inference]** Soviet leaders judged that tolerating the airlift was better than risking war with the United States, which then alone had atomic bombs. Holding back was embarrassing but bearable. The observation is that the planes were not shot down. The reason is an inference.

#### Non-example: a threat with nothing to stop

Tessia threatens a neighbor that never wanted the dam. Nothing happens. The neighbor preferred waiting before any threat was made, so this gives no evidence that the threat changed a choice.

#### Side by side

|  | Japan 1941 | Berlin airlift | Non-example |
| --- | --- | --- | --- |
| Action to be deterred | Further expansion | Shooting down planes | Seizing the dam |
| Value of waiting | Very low | Bearable | Already preferred |
| Did the challenger act? | Yes | No | No |
| What it teaches | Strength alone is not enough | Restraint fits the model | No action does not prove deterrence |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a threat deters. Then state the difference between capability and resolve.

> [!check]- Answer & Why  
> A threat deters when it leaves the result the challenger expects from acting ranked **below** what it expects from waiting. Capability is what the defender can do. Resolve is its willingness to bear the cost of doing it.
>
> A good answer takes the challenger's viewpoint and mentions both sides of the comparison.

> [!question] 2. Discrimination  
> A challenger ranks: act unopposed, then wait, then fight either defender.
>
> - Defender X has a huge army, but the challenger believes X will not fight.
> - Defender Y has a small army, but the challenger believes Y will fight.
>
> Which defender deters?

> [!check]- Answer & Why  
> **Y.** Against Y, the challenger expects a fight, which ranks below waiting. Against X, it expects to act unopposed, which ranks above waiting. This depends on the stated ranking: if a fight with tiny Y ranked above waiting, Y would fail too.

> [!question] 3. Novel transfer  
> Kestan borders a chokepoint, a narrow sea route. A naval power says it will reopen the route by force if Kestan closes it. You receive this report:
>
> - Sanctions have cut Kestan's export earnings sharply.
> - Kestan's leaders have said, "We will not be slowly strangled."
> - The naval power has just moved most of its ships elsewhere.
>
> Assess the risk that deterrence fails. Separate observation, inference and assumption, and name one change that could help.

> [!check]- Answer & Why  
> **Observations:** the report says earnings have fallen, leaders made the statement and ships have moved. You are relying on the report being accurate.
>
> **Inferences:** waiting may look increasingly bad to Kestan (lower $W$). Kestan may doubt that the naval power will or can act soon (higher $A$). Both push toward failure.
>
> **Assumptions:** the statement reflects what the deciders really think, and lost earnings threaten something they care greatly about. The ship movement might also have a reason unrelated to resolve.
>
> **Judgment:** the risk appears higher, but the report does not show that Kestan will act.
>
> **Possible changes:** offer conditional sanctions relief to raise $W$, or give Kestan stronger reason to expect a response to lower $A$. Each has costs, and neither is guaranteed to work.

> [!question] 4. Spiral link: best response  
> Rankings are 3 = best. Find Orun's best response to "Tessia fights" and to "Tessia stays out" under each ranking:
>
> - (i) Unopposed 3, Wait 2, Fight 1
> - (ii) Unopposed 3, Fight 2, Wait 1
>
> When can a threat to fight change Orun's choice?

> [!check]- Answer & Why  
> (i) If Tessia fights, Orun's best response is to wait. If Tessia stays out, it is to act. Orun's choice **depends** on what it believes Tessia will do, so the threat can matter.
>
> (ii) Orun's best response is to act either way. Making Orun believe the threat cannot help unless something changes the ranking itself, by making the fight worse or waiting better.

### Retention Anchors

**Primitives**

- **Deterrence:** using a threat to persuade an actor not to take an action.
- **Resolve:** willingness to carry out the threat despite its cost.
- **Acting versus waiting:** compare both results from the challenger's viewpoint.

**Causal edges**

- Stronger belief that the defender will fight → the challenger counts on the fight result, not the unopposed one.
- Worse expected fight → $A$ falls.
- Worse expected future without action → $W$ falls → deterrence gets harder.
- $W > A$ → the challenger holds back.

**Refuted**

- Overwhelming force is not enough by itself.
- A frightening threat can fail when waiting looks worse.
- Law, trade and international bodies do not automatically prevent war.
- No attack does not by itself show that a threat worked.

**One question to carry into any crisis:** *What does the challenger think happens if it acts, and what does it think happens if it does not?*
