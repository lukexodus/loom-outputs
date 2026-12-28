## Tying Hands and Sinking Costs

### Advance Organizer

**Where this fits:** In ch02.it01 you saw that *cheap talk* (words that cost nothing to fake) moves a rival less than a *costly signal* (an act a bluffer would be reluctant to pay for). This unit splits costly signals by **when the bill arrives**.

**The problem it solves:** A defender says, "We will resist." The challenger asks, "Will you, when the moment comes?" You need to work out what a move changes: what the rival learns, what the sender will later prefer to do, or both.

**New terms, in plain words:**

- A **sunk-cost signal** is a price the sender pays now and cannot recover, whatever happens next.
- **Tied hands** means the sender has made retreat more expensive or harder for itself.
- An **audience cost** is a penalty a leader suffers from people watching, such as voters, party leaders or the military, for making a public commitment and then backing down. It is one way of tying hands.

> [!question] Entry Prediction  
> Two invented states, Arvo (the defender) and Belun (the challenger), dispute a small island. Which move by Arvo's leader do you expect to make Arvo most likely to **actually resist** once Belun moves in?
>
> - A. Privately tells Belun "we will fight," keeping every option open.
> - B. Spends heavily on a one-time military exercise, then sends the forces home.
> - C. Vows on national television to resist, in front of voters who punish retreat.
>
> Write your choice and one reason before reading on.

> [!check]- Answer & Why  
> **C**, provided the voters' penalty is large enough. It changes what Arvo's leader loses by backing down. **B** may change what Belun *believes* about how much Arvo cares, but the money is gone whether Arvo fights or not. **A** changes neither.

### Intuition to Formalism (Concreteness Fading)

**Step 1: Concrete picture**

Two cars speed toward each other. Whoever swerves loses face; if neither swerves, both crash. Driver A pulls off the steering wheel and throws it out of the window where Driver B can see it. A can no longer swerve. The choice between swerving and crashing now sits with B.

<!-- tapestry-visual:start id=ch02.it02.v1 -->
![Two cars approach head-on. The left driver throws a steering wheel out of the window. The right driver still holds a wheel and has a shoulder to swerve onto.](Attachments/ch02_it02_v1.webp)
*A gives up the exit where B can see it, so avoiding the crash now depends on B.*
<!-- tapestry-visual:end id=ch02.it02.v1 -->

**How the picture maps:** the wheel is the option to back down, throwing it is tying hands, and Driver B is the rival deciding whether to press on.

**Where it breaks:** real commitments are rarely total. A leader may find an excuse, the audience may forgive, and the rival may not see or believe the move. An audience cost also leaves the wheel in the car: retreat stays possible, but it hurts more.

**Step 2: Put numbers on it**

If Belun seizes the island, Arvo must fight or back down. All payoffs are invented points, and higher is better.

| Arvo's earlier move | Arvo's payoff: fight | Arvo's payoff: back down | Arvo's best response |
| --- | --- | --- | --- |
| Private warning (cheap talk) | −40 | −30 | Back down |
| Spends 25 on a one-time exercise | −65 | −55 | Back down |
| Public vow (backing down now costs 25 more) | −40 | −55 | **Fight** |

Read the rows causally:

1. **Cheap talk:** backing down is still better, so the warning is a *bluff*.
2. **Sunk cost:** 25 is subtracted from **both** endings. The gap between them does not move, so neither does the choice.
3. **Public vow:** 25 is subtracted from **only one** ending. The ranking flips.

So why would anyone sink costs? Because paying can reveal **which kind of sender you are**.

**Step 3: How a sunk cost informs**

Belun does not know whether Arvo cares a lot or a little about the island. Suppose deterring Belun is worth 60 points to a committed Arvo and 15 to a bluffing Arvo, and the signal costs 25.

| Type of Arvo | Gain if Belun is deterred | Cost of signal | Net | Pays? |
| --- | --- | --- | --- | --- |
| Committed | 60 | 25 | +35 | Yes |
| Bluffer | 15 | 25 | −10 | No |

Now take Belun's side. It gains 50 by seizing an undefended island, loses 60 if resisted, and gets 0 by doing nothing. With $p$ as the probability of resistance:

$$
EV_{\text{challenge}} = (1-p)(50) + p(-60) = 50 - 110p
$$

Challenging pays only when $p$ is below about 45%, which is the credibility threshold.

- **Before the signal:** Belun thinks 3 in 10 Arvos are committed. With $p = 0.3$, the expected value is +17, so it challenges.
- **After the signal:** only committed Arvos would have paid, so $p$ is close to 1. The expected value is near −60, so it holds back.

This assumes a committed Arvo really will fight, Belun sees the signal, and Belun knows a bluffer would not pay. A signal costing 5 would be paid by both types and reveal nothing.

**Step 4: The abstract rule**

Let $F$ be the payoff from fighting, $B$ from backing down, $S$ a sunk cost and $A$ an audience cost.

$$
\text{Sender prefers to fight when } F - S > B - S - A
$$

$S$ cancels from both sides:

$$
F > B - A \quad\Longleftrightarrow\quad A > B - F
$$

**The rule:** the added cost of retreat must be larger than the advantage retreat used to have. A sunk cost can change beliefs; tied hands change the later choice, and a rival who sees this changes its beliefs too.

**Three questions to ask of any signal**

|  | Extra cost if backing down: **No** | Extra cost if backing down: **Yes** |
| --- | --- | --- |
| **Cost paid now: No** | Cheap talk | Tied hands |
| **Cost paid now: Yes** | Sunk-cost signal | Both at once |

The third question is: **how much room to retreat has the sender given up?** Real moves often land in the "both" box. Moving troops costs money now and can also make a later withdrawal humiliating. Troops left in place may also improve the payoff from fighting, which the simple $S$ above does not capture.

> [!question] Faded Example  
> For Arvo now, fighting is worth −50 and backing down −20. The leader makes a public vow that adds an audience cost of 20.
>
> 1. What is each ending worth after the vow?
> 2. Does Arvo fight?
> 3. How large must the audience cost be?
> 4. Would also sinking 15 points change the final choice?

> [!check]- Answer & Why
>
> 1. Fight: −50. Back down: −40.
> 2. No. Retreat became worse but is still better than fighting.
> 3. More than 30, which is $B - F = -20 - (-50)$. At exactly 30, Arvo is indifferent.
> 4. No. The endings become −65 and −55, with the same gap. It could still affect what Belun believes about Arvo, depending on who else would pay it.
>
> **Why it matters:** "The leader said it publicly" is not enough. Ask how large the penalty is compared with the pain of fighting.

### First-Principles Mechanism & Misconceptions

**The causal chain for an audience cost**

```mermaid
flowchart LR
  A["Leader vows publicly"] --> B["An audience able to punish is watching"]
  B --> C["Backing down now costs more"]
  C --> D["Fighting becomes the better response, if the cost is large enough"]
  D --> E["Rival sees this and raises its estimate of resistance"]
  E --> F["Rival compares challenging with waiting"]
```

Each arrow can fail. The vow may be vague, the audience may prefer retreat to a risky fight, or the rival may not understand the leader's domestic politics.

**Misconception: "Keeping every option open always strengthens a position."**

> [!question] Predict  
> Arvo's leader says, "All options remain open, including withdrawal." Fighting is worth −40 and backing down −30. What should Belun expect?

> [!check]- Answer & Why  
> **Refute:** Belun should expect Arvo to back down. The open exit is the one Arvo prefers, so keeping it open invites the challenge.
>
> **Repair:** Flexibility helps when you may later learn that retreat is wise. Commitment helps when you need to be believed. Each gives up some of the other.

**The danger of tying hands.** Suppose *both* drivers throw away their wheels. Neither can give way, and the result is the mutually worse outcome. In a well-known theoretical model, James Fearon found that leaders do better on average by tying hands, even though it creates a greater risk of war beforehand than sinking costs does. [econpapers.repec.org](https://econpapers.repec.org/RePEc:sae:jocore:v:41:y:1997:i:1:p:68-90)

**How sure should you be about audience costs?** The logic is clear; its real-world size is disputed. A 2026 working paper summarizes the literature this way: some studies find evidence consistent with audience costs, but evidence that they are typically large enough to commit leaders is thinner. Jack Snyder and Erica Borghard looked for the mechanism in crises after 1945 and found very little. Treat an audience cost as something to demonstrate in each case. [arxiv](https://arxiv.org/pdf/2609.14625)[core](https://core.ac.uk/download/76456127.pdf)

### Contrasting Cases

**Case 1: Cuba, October 1962 (link to ch01.it01 and ch01.it05)**

On 22 October, President Kennedy announced on television a naval "quarantine" of Cuba. He also declared that a nuclear missile launched from Cuba would be treated as a Soviet attack on the United States, calling for full retaliation.

| Move | Paid now? | Extra cost if reversed? | Room to retreat | Aim |
| --- | --- | --- | --- | --- |
| Public warning about a launch | Little direct cost | Likely high | Much reduced | Deterrence |
| Naval quarantine | Yes: forces deployed | Likely, since it was public | Reduced | Block more weapons and support compellence |
| Private word that US missiles in Turkey would be removed | No military deployment | Kept low by secrecy | Preserved political room | Help the other side accept a deal |

Khrushchev announced on 28 October that the missiles would be withdrawn. The settlement also included a conditional US pledge not to invade Cuba. The cost ratings in the table are analytic judgments [Inference], and the outcome alone does not show which move caused it.

**Lesson:** the same government tied its hands in public and used secrecy to reduce the cost of visible compromise.

**Case 2: Two institutional designs**

| Design | What a government does | What retreating or breaking the promise can cost | Limit |
| --- | --- | --- | --- |
| **WTO** (World Trade Organization) tariff commitment | Accepts a treaty ceiling on a tariff (a tax on imports) | A dispute, then possible authorized retaliation by the harmed member | No world police; enforcement depends on members |
| **APEC** (Asia-Pacific Economic Cooperation) leaders' statement | Announces a voluntary, non-binding aim | Mainly criticism or damaged reputation | No formal penalty |

The WTO design ties hands more tightly on paper. But its appeals body stopped functioning, so a state that loses a case can block the ruling by appealing to a body that cannot hear it. Some members use a substitute arbitration arrangement among themselves. [academic.oup.com](https://academic.oup.com/ia/article/101/3/1103/8100243)

This refutes two shortcuts. **International law does not have a sovereign enforcer** standing above states. **Multilateral bodies do not act independently of member power**: members decide whether enforcement machinery is staffed and used. Law can still matter by defining a breach and organizing others' responses.

**Non-example: heavy trade between rivals**

Arvo and Belun trade a great deal, so war would cost both.

- It is not automatically a sunk-cost signal. Ordinary commerce was not paid to prove resolve.
- It does not tie Arvo's hands to resist. Trade lost in a fight lowers $F$, which can make backing down *more* attractive.
- It does not guarantee peace. Britain and Germany traded heavily before going to war in 1914.

Interdependence raises the price of conflict. Whether that restrains either side depends on what else is at stake.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a sunk cost does not change whether the sender prefers to fight, yet can still deter.

> [!check]- Answer & Why  
> It is subtracted from both fighting and backing down, so their ranking stays the same. It can deter if a committed sender would pay it and a bluffer would not, because the rival then learns something about the sender.

> [!question] 2. Discrimination  
> Classify each as cheap talk, sunk cost, tied hands or both.
>
> - (a) A leader tells a rival in private, "Do not test us."
> - (b) A government pays for a costly, non-refundable drill that it never mentions as a commitment.
> - (c) Parliament publicly passes a law requiring trade sanctions if a neighbor seizes a port, and repeal would embarrass the government.
> - (d) A leader publicly pledges resistance and moves troops at great expense.

> [!check]- Answer & Why
>
> - (a) **Cheap talk:** no clear cost now or on retreat.
> - (b) **Sunk cost:** paid regardless. Whether it persuades depends on whether a bluffer would also pay.
> - (c) **Tied hands:** reversal takes a visible step with a political price. The law can still be repealed, so hands are not completely tied.
> - (d) **Both:** movement costs money now, and the public pledge makes retreat costlier.

> [!question] 3. Novel transfer  
> An intelligence note reads: "State K's president vowed on national television to stop any foreign ship from entering a disputed strait. K has also paid to build a naval pier there. Elections are in three months. K will certainly resist."
>
> Separate observation, inference and assumption. Then rewrite the judgment and name one piece of evidence that would change it.

> [!check]- Answer & Why  
> **Observations:** the televised vow, the pier spending and the election date, assuming the reports are accurate.
>
> **Inferences:** the vow may create an audience cost. The pier spending suggests K values the strait. The pier may also make resistance easier.
>
> **Assumptions:** voters want resistance, will learn of a retreat and will punish it, and that penalty outweighs the costs of fighting.
>
> **Better judgment:** "We judge with moderate confidence that K is more likely to resist than before the vow. This depends heavily on the public punishing retreat." The confidence level is an analyst's call, not a calculation.
>
> **Evidence that would change it:** polling that shows voters oppose a confrontation, or an official statement redefining the vow to exclude the ships in question. Either would lower the estimated price of retreat.
>
> **Why:** "certainly" skips the assumptions that connect the vow to the action.

> [!question] 4. Link back  
> State M demands that State N leave an occupied dock by Friday. M's leader announces this publicly. Is this deterrence or compellence? What problem might the announcement create for **N**?

> [!check]- Answer & Why  
> It is **compellence**: M wants a change to the status quo by a deadline. Publicity may tie M's hands, but it also makes N's compliance look like a visible retreat. That can raise N's own audience cost and make it less willing to leave. A private exit path may help, though it may also weaken M's public commitment if it looks like M is softening.

### Retention Anchors

**Key Points**

- **Sunk cost:** pay now, whatever happens. It informs when a bluffer would not pay.
- **Tied hands:** retreat becomes costlier or harder. It can change the sender's later best response.
- **Audience cost:** the watching public or political insiders punish backing down. It works only if they can and will punish.

**Causal edges**

- Cost that separates sender types → rival learns about resolve.
- Sufficient added cost of retreat → fighting becomes the better response → commitment is more believable.
- Both sides tie their hands to incompatible demands → less room to avoid a mutually worse outcome.

**Refuted misconceptions**

- Open options do not always strengthen a position.
- A public vow does not automatically create a large audience cost.
- International law has no sovereign enforcer.
- Institutions depend on their members' power and choices.
- Trade ties do not guarantee peace.

**Next Steps:** Before ch02.it03, pick one crisis statement and answer the three questions: what is paid now, what is paid only on retreat, and what room to retreat is gone? The next unit turns to commitments made to protect another state.
