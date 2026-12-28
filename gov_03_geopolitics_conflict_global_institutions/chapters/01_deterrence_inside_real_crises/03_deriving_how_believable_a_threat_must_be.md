## Deriving How Believable a Threat Must Be

### Advance Organizer

Argentine forces invaded and occupied the Falkland Islands on 2 April 1982. Argentina was the challenger and Britain the defender. Most of Argentina's ruling military government wrongly believed Britain would not respond with force. The UN Security Council demanded Argentine withdrawal the next day, but Argentina did not comply, and British forces retook the islands by 14 June. [Falklands War +2](https://webarchive.library.unt.edu/web/20201214220354/https://en.wikipedia.org/wiki/Falklands_War)

The demand did not remove any troops, because no higher enforcer stood behind it. What mattered to Argentina's choice was whether **Britain itself** would act. That raises the question for this unit: how strongly must a challenger expect resistance before challenging stops being worth it?

- **Goal:** derive that minimum level of belief, then compute and interpret it for a new case.
- **Refresher:** deterrence means changing the challenger's calculation so that waiting looks at least as good as acting.
- **Use this when:** a challenger chooses between waiting and challenging, and the defender may resist or give way.
- **Symbols:** $\le$ means "is at most" and $\ge$ means "is at least". These comparisons are called *inequalities*.

> [!question] Entry Prediction  
> A challenger rates outcomes on a score scale: waiting is worth 50, an unopposed challenge 70, and a resisted challenge 10. It thinks the defender will probably **not** resist, putting the chance of resistance at 4 in 10. Does it challenge? Commit to an answer before reading on.

> [!check]- Answer & Why  
> It waits. Across 10 imagined cases, challenging averages 46, which is below the 50 from waiting. "Resistance is unlikely" does not settle the choice, because the resisted outcome is much worse than waiting (a drop of 40), while success is only somewhat better (a rise of 20).

### Conceptual Why + Worked Example

#### Four terms first

| Term | Plain meaning |
| --- | --- |
| **Payoff score** | A number showing how much an actor likes an outcome. It extends your payoff rankings by also showing *how much* better one outcome is. |
| **Probability of resistance**, $p$ | The challenger's estimate, from 0 to 1, of the chance the defender resists if challenged. |
| **Expected value** | The average payoff of a choice, with each outcome weighted by its chance. |
| **Credibility threshold**, $p^*$ | The smallest $p$ at which challenging is no better than waiting. |

Here **credibility** means how strongly the challenger believes the defender will carry out its threat to resist.

#### The case

A fictional state, Varda, considers seizing a small island beside a shipping chokepoint. The island belongs to Oslin.

```mermaid
flowchart LR
    A{"Varda chooses"} -->|Wait| S["Status quo holds: 50"]
    A -->|Challenge| D{"Oslin responds"}
    D -->|"Resists: p = 0.4"| F["Resisted seizure: 10"]
    D -->|"Gives way: 1 - p = 0.6"| W["Unopposed seizure: 70"]
```

#### Step 1: Count it out

As with likelihood as counts, imagine 10 comparable crises. Varda expects resistance in 4.

| What happens after a challenge | Cases | Score each | Total |
| --- | --- | --- | --- |
| Oslin resists | 4 | 10 | 40 |
| Oslin gives way | 6 | 70 | 420 |
| **All cases** | **10** |  | **460** |

The average is $460 / 10 = 46$. That is the expected value of challenging.

*Why average?* Varda must choose before it knows which kind of case it is in. The average combines how good each result is with how often Varda expects it. The 10 cases are a thinking tool; the real crisis happens only once.

#### Step 2: Find the best response

Waiting gives 50 and challenging gives 46. Varda's best response is to **wait**, even though it believes resistance is less likely than not. As in your earlier work on interdependent choices, Varda's best move depends on what it expects Oslin to do.

#### Step 3: Derive the threshold, line by line

Replace the scores with letters: $S$ for the status quo, $W$ for an unopposed win, and $F$ for a resisted challenge (a fight). The usual case is $W > S > F$.

| Line | Expression | Why this step is allowed |
| --- | --- | --- |
| 1 | $EV = pF + (1-p)W$ | Weight each result of challenging by its chance. |
| 2 | $pF + (1-p)W \le S$ | "Unprofitable" means challenging gives no more than waiting. |
| 3 | $pF + W - pW \le S$ | Multiply out the bracket. |
| 4 | $W - p(W-F) \le S$ | Group the two terms containing $p$. |
| 5 | $W \le S + p(W-F)$ | Add $p(W-F)$ to both sides. |
| 6 | $W - S \le p(W-F)$ | Subtract $S$ from both sides. |
| 7 | $\dfrac{W-S}{W-F} \le p$ | Divide by $W-F$. It is positive, so the direction stays the same. |

So the threshold is:

$$
p^* = \frac{W-S}{W-F}
$$

Now name the two quantities that matter. The **possible gain** is $G = W - S$. The **possible loss** is $L = S - F$. Since $G + L = W - F$:

$$
p^* = \frac{G}{G+L}
$$

Read it as **gain divided by (gain plus loss)**. A larger gain demands a more believable threat. A larger loss lets a more doubtful threat work.

#### Step 4: Compute and interpret

For Varda, $G = 20$ and $L = 40$, so $p^* = 20/60 = 1/3$. Its estimate of 0.4 is above this, so waiting wins.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 140" width="100%" role="img" aria-label="Number line from 0 to 1. Challenging pays below one third. Waiting pays above one third. Varda's estimate of 0.40 lies just above the threshold.">  
<title>(svg_diagram) Varda's estimate compared with its threshold</title>  
<text x="300" y="18" text-anchor="middle" font-size="14" fill="currentColor">(svg_diagram) Varda's estimate against its threshold</text>  
<rect x="50" y="66" width="166.7" height="32" fill="`#d9534f`" fill-opacity="0.3" />  
<rect x="216.7" y="66" width="333.3" height="32" fill="`#3b82c4`" fill-opacity="0.3" />  
<text x="133" y="87" text-anchor="middle" font-size="13" fill="currentColor">challenging pays</text>  
<text x="400" y="87" text-anchor="middle" font-size="13" fill="currentColor">waiting pays</text>  
<line x1="50" y1="98" x2="550" y2="98" stroke="currentColor" stroke-width="2" />  
<line x1="216.7" y1="60" x2="216.7" y2="108" stroke="currentColor" stroke-width="2" stroke-dasharray="4 3" />  
<polygon points="244,51 256,51 250,64" fill="currentColor" />  
<text x="250" y="44" text-anchor="middle" font-size="13" fill="currentColor">estimate p = 0.40</text>  
<text x="50" y="122" text-anchor="middle" font-size="13" fill="currentColor">0</text>  
<text x="216.7" y="126" text-anchor="middle" font-size="13" fill="currentColor">threshold p* = 1/3</text>  
<text x="550" y="122" text-anchor="middle" font-size="13" fill="currentColor">1</text>  
</svg>

#### Misconception 1: "A doubtful threat never deters"

| $p$ | Expected value of challenging | Compared with waiting (50) |
| --- | --- | --- |
| 0.10 | 64 | Challenge |
| 0.25 | 55 | Challenge |
| 1/3 | 50 | Tie: the model cannot pick |
| 0.40 | 46 | Wait |
| 0.90 | 16 | Wait |

A threat need not be certain. It must be **believable enough for these stakes**. If the gain were 50 and the loss 10, then $p^* = 50/60$, and even a fairly believable threat of 0.7 would fail.

#### Misconception 2: "The payoff numbers are measured facts"

Nobody can read "70" off a satellite image. Suppose a second analyst believes Varda's leaders value the island much more.

|  | Analyst A | Analyst B |
| --- | --- | --- |
| $S$, $W$, $F$ | 50, 70, 10 | 50, 90, 10 |
| Threshold $p^*$ | 0.33 | 0.50 |
| Estimate $p$ | 0.40 | 0.40 |
| Predicted choice | Wait | Challenge |

The estimate of resistance is identical, yet the conclusion flips. A sound intelligence judgment therefore separates:

- **Observation:** what was actually seen or said.
- **Inference:** what the analyst concludes from it, including $p$.
- **Assumption:** what is taken as given, including what Varda values.

It also states what would reverse the verdict: "Varda is likely to wait, assuming an unopposed seizure is worth about 70. At 90, we would expect a challenge."

One invariant helps here. Adding the same amount to all three scores, or multiplying all three by the same positive number, leaves $p^*$ unchanged. The *relative sizes of the gaps* matter, not the labels on the scale.

### Faded Example

An analyst writes about a fictional border valley that Kesh holds and Doran wants.

- **Assumed scores for Doran:** waiting 40, unopposed seizure 70, resisted seizure 20.
- **Base rate:** in 20 comparable cases, the defender resisted in 10.
- **Warning sign:** Kesh has now reinforced its valley garrison. This occurred in 7 of the 10 cases with resistance and 3 of the 10 without it.

> [!question] Complete the missing steps
>
> 1. $G = 70 - 40 = 30$ and $L =$ ____
> 2. $p^* =$ ____
> 3. Before the reinforcement, $p =$ ____, so Doran's best response is ____
> 4. Among cases showing reinforcement, the fraction with resistance is ____
> 5. After updating, Doran's best response is ____

> [!check]- Answer & Why
>
> 1. $L = 40 - 20 = 20$. Loss is measured from waiting, because waiting is what Doran gives up.
> 2. $p^* = 30/(30+20) = 0.6$.
> 3. $p = 10/20 = 0.5$, below 0.6, so **challenge**. Check: $0.5(20) + 0.5(70) = 45 > 40$.
> 4. Reinforcement appears in $7 + 3 = 10$ cases, of which 7 had resistance, so $p = 0.7$. Dividing by all 20 cases would ignore that you have already seen the sign.
> 5. 0.7 is above 0.6, so **wait**. Check: $0.7(20) + 0.3(70) = 35 < 40$.
>
> The observation changed $p$. It did not change $p^*$, which depends only on Doran's payoffs. A different observation about what Doran values could move $p^*$.

### Boundary Conditions & Failure Modes

| When | What goes wrong | What to do |
| --- | --- | --- |
| $W \le S$ | The challenger gains nothing even if unopposed, so $p^* \le 0$. | No threat is needed to explain waiting. |
| $F > S$ | Even a resisted challenge beats waiting, so $p^* > 1$. | No level of belief in this response will deter. |
| $F = S$ | $p^* = 1$, and certainty produces only a tie. | Do not call this a safe deterrent. |
| Three or more responses | A single resist-or-concede formula leaves outcomes out. | Give each response its own chance and score. |
| The leader prefers long shots | Choosing by average may not describe the actor. | State this as a doubt about the model. |

On the last row: Argentina's leader in 1982 hoped a quick victory would offset public anger over the economy and human rights. [Inference] A leader in that position might accept a worse average for a chance of rescue. This unit does not reconstruct the 1982 government's payoffs, so it computes no threshold for that case. [wikipedia](https://wikipedia.com/wiki/Events_leading_to_the_Falklands_War)

#### Trade ties change numbers, not logic

It is tempting to say trade partners will not fight. Suppose resistance would also cut Varda's exports, lowering $F$ from 10 to 0. Then $L = 50$ and $p^* = 20/70 \approx 0.29$. Deterrence becomes easier, but if Varda's estimate is 0.2, it still challenges. If the same ties make resisting costly for Oslin, Varda may also lower $p$. Trade alone does not guarantee peace.

#### A written rule is not $p$

A treaty promise, court ruling, or resolution does not carry itself out. It can affect $p$ or the payoffs if it changes what states are prepared to do. Estimate that effect; do not set $p = 1$ because a text exists.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A challenger scores waiting at 60, an unopposed challenge at 75, and a resisted challenge at 0. It expects resistance in 1 of 4 comparable cases.
>
> 1. Find $p^*$ and the best response.
> 2. A second analyst scores the unopposed challenge at 100. What changes?
> 3. Write a one-sentence judgment that names the key assumption.

> [!check]- Answer & Why
>
> 1. $G = 15$, $L = 60$, so $p^* = 15/75 = 0.2$. Since $p = 0.25$, **wait**. Expected value is $0.75(75) = 56.25 < 60$. A quite doubtful threat works because the possible loss is four times the gain.
> 2. $G = 40$, so $p^* = 40/100 = 0.4$. Now $0.25$ is too low, and the challenger **acts** (expected value $75 > 60$).
> 3. Example: "The challenger is likely to wait if success is worth about 75 to it, but this reverses if success is worth about 100."

> [!question] Transfer: a trade standoff  
> Amber is considering an import tariff that would break its World Trade Organization (WTO) commitment to Teal. Teal says it would answer with tariffs of its own. Amber values the outcomes, in billions, as follows: no new tariff 0, unanswered tariff +8, answered tariff −12. It puts the chance of an answer at 0.3.
>
> 1. Does the threat deter?
> 2. The protected industry becomes so politically important that Amber now values the *answered* outcome at +2. What threshold results?
> 3. A WTO panel rules against Amber. Does $p$ become 1?

> [!check]- Answer & Why
>
> 1. $G = 8$, $L = 12$, $p^* = 0.4$. Since $0.3 < 0.4$, the threat does **not** deter. Expected value is $0.3(-12) + 0.7(8) = +2$, better than 0.
> 2. $p^* = (8-0)/(8-2) \approx 1.33$. A probability cannot exceed 1. Even a certain answer leaves Amber preferring the tariff, so the problem is the payoffs, not only doubt about Teal.
> 3. No. The WTO does not impose the counter-tariffs itself. If Amber does not comply, the complaining member can ask the WTO's dispute body for permission to suspend trade concessions, and that member must then act. The path can also stall, since the WTO's appeals court has stopped operating, leaving an appealed ruling without a final decision. A ruling may raise or lower Amber's estimate depending on what Teal does next. [atlantis-press](https://www.atlantis-press.com/article/25902209.pdf)[ielp.worldtradelaw.net](https://ielp.worldtradelaw.net/2026/07/can-brazils-wto-complaint-on-the-section-301-tariffs-avoid-being-undermined-by-an-appeal-into-the-void/)

### Retention Anchors

**Decision triggers**

- "Their threat is not credible." Ask: *below what threshold, for which stakes?*
- "They will surely back off." Ask: *what are the gain and the loss, and who assumed them?*

**Invariants**

- $p^* = G/(G+L)$, where both gaps are measured from waiting.
- More to gain raises the threshold. More to lose lowers it.
- $p$ is the challenger's belief. It may differ from what the defender actually intends or can do.

**Common error traps**

- Treating 0.5 as the automatic cutoff.
- Computing loss as $W - F$ instead of $S - F$.
- Mixing up $p$ (what the challenger believes) with $p^*$ (what it would take to stop it).
- Reporting a threshold without the payoff assumptions behind it.
