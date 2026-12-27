## Risk Attitude and Certainty Equivalents

### Advance Organizer

You can already draw a decision tree, find each branch's **expected value** (EV: each result times its chance, added up) and pick the largest. This unit handles a problem that method leaves open: **two options can have the same EV while one of them could wipe you out.**

We need three earlier ideas first, because the new ones are built from them:

- **Rolling back the tree:** work from the leaves toward the root, replacing each chance node with one number and, at each decision node, keeping the best choice.
- **EV from repeated plays:** EV is the average per play that you approach over many independent plays of the same gamble.
- **Growth along one path:** when results multiply your money round after round, one player's typical growth per round comes from multiplying that player's factors together, not from averaging them.

All people, amounts and track records below are invented for practice.

### Entry Prediction

> [!question] Commit before reading on  
> You hold a ticket with a 50% chance of paying $100,000 and a 50% chance of paying nothing. You can play it once. Someone offers to buy it for cash.
>
> 1. What is the smallest amount you would accept? Write it down.
> 2. If your number is below $50,000, have you made a mistake?

> [!check]- Answer & Why
>
> 1. No single number is correct for everyone. The EV is $50,000, but your number also reflects what you have now and what a result of zero would mean for you.
> 2. Not necessarily. You get one branch, either $100,000 or nothing. You never receive "the $50,000 branch", because it does not exist.
>
> Keep your number. It has a name, introduced next.

### Intuition to Formalism

#### Concrete: finding Mara's switch point

Mara holds that ticket. We offer her larger and larger sure amounts and record what she picks.

| Sure cash offered | Mara picks |
| --- | --- |
| $10,000 | the ticket |
| $25,000 | the ticket |
| $35,000 | either one, she does not care which |
| $40,000 | the cash |

Her switch point is $35,000. That is her **certainty equivalent (CE)**: the sure amount you would swap a gamble for, such that you are equally content with either.

The ticket's EV is $50,000, so Mara will give up $15,000 of average value to remove the uncertainty. That gap is her **risk premium**:

$$
\text{risk premium} = \text{EV} - \text{CE} = 50{,}000 - 35{,}000 = 15{,}000
$$

#### Representational: the tree and the number line

Now someone offers Mara $40,000. Folding back by EV says keep the ticket (50,000 beats 40,000). Folding back with *her* CE says sell (40,000 beats 35,000).

```mermaid
flowchart LR
    D["Mara decides"] -->|"sell"| S["40,000 for certain"]
    D -->|"keep ticket"| C(("chance"))
    C -->|"0.5"| W["100,000"]
    C -->|"0.5"| L["0"]
    C -.->|"replace node by EV"| E["50,000"]
    C -.->|"replace node by Mara's CE"| M["35,000"]
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 180" width="100%" role="img">  
<title>Certainty equivalent and risk premium on a number line (svg_diagram)</title>  
<line x1="40" y1="90" x2="640" y2="90" stroke="currentColor" stroke-width="2" />  
<circle cx="40" cy="90" r="5" fill="currentColor" />  
<circle cx="640" cy="90" r="5" fill="currentColor" />  
<circle cx="250" cy="90" r="8" fill="`#d9822b`" />  
<line x1="340" y1="74" x2="340" y2="106" stroke="currentColor" stroke-width="3" />  
<path d="M250 66 L250 54 L340 54 L340 66" fill="none" stroke="`#d9822b`" stroke-width="2" />  
<text x="295" y="42" text-anchor="middle" font-size="14" fill="currentColor">risk premium 15,000</text>  
<text x="40" y="124" text-anchor="middle" font-size="14" fill="currentColor">worst 0</text>  
<text x="640" y="124" text-anchor="middle" font-size="14" fill="currentColor">best 100,000</text>  
<text x="250" y="124" text-anchor="middle" font-size="14" fill="currentColor">CE 35,000</text>  
<text x="360" y="124" text-anchor="middle" font-size="14" fill="currentColor">EV 50,000</text>  
<text x="190" y="160" text-anchor="middle" font-size="13" fill="currentColor">CE left of EV: averse</text>  
<text x="490" y="160" text-anchor="middle" font-size="13" fill="currentColor">CE right of EV: seeking</text>  
</svg>

*Number line (svg_diagram): the premium is the distance from the CE up to the EV.*

#### Abstract: the rule

Your **risk attitude** toward a gamble is read from the sign of the premium.

| Comparison | Premium | Attitude |
| --- | --- | --- |
| CE below EV | positive | **risk averse**: you pay, in average value, to avoid uncertainty |
| CE equal to EV | zero | **risk neutral**: EV is all you care about |
| CE above EV | negative | **risk seeking**: you pay to keep the uncertainty |

One limit always applies: the CE should lie between the worst and best results. Accepting a sure amount below the worst result would mean choosing a dominated option.

### First-Principles Mechanism & Misconceptions

#### Why the average can mislead one player

Ravi has $100,000. Each round, a fair coin multiplies whatever he has staked: heads turns each staked dollar into $1.50, tails into $0.60.

If he stakes everything:

- The average factor is $0.5 \times 1.5 + 0.5 \times 0.6 = 1.05$. The EV rises 5% per round.
- One player's typical factor is $\sqrt{1.5 \times 0.6} = \sqrt{0.90} \approx 0.949$. A typical path **shrinks** about 5% per round.

Both numbers are correct. They answer different questions: the first describes the average across many players, the second what tends to happen to one player over time. This gap is what **non-ergodic** means.

So if Ravi expects to keep playing with all he has, one defensible way to set his CE is **growth matching**: find the sure result that equals the gamble's typical per-round growth.

$$
\text{CE} = 100{,}000 \times \sqrt{1.5 \times 0.6} \approx 94{,}868
$$

The EV is $105,000, so the premium is about $10,132. The CE is *below the $100,000 he already has*, so he should decline, even though the bet's EV is positive.

Growth matching is one rule, not the only allowed one. Its argument applies directly when results compound over repeated rounds.

#### Worked example: the same coin, different stakes

Suppose Ravi stakes only $10,000 and keeps $90,000 aside.

1. **Find both endings**, because the rule works on total wealth. Heads: $90{,}000 + 15{,}000 = 105{,}000$. Tails: $90{,}000 + 6{,}000 = 96{,}000$.
2. **Find the EV:** $0.5 \times 105{,}000 + 0.5 \times 96{,}000 = 100{,}500$.
3. **Find the CE by growth matching:** $\sqrt{105{,}000 \times 96{,}000} \approx 100{,}399$.
4. **Find the premium:** $100{,}500 - 100{,}399 = 101$.
5. **Decide:** the CE beats the $100,000 he holds, so take the bet.

The same steps for other stakes give:

| Stake | EV of wealth | CE | Premium | Take it? |
| --- | --- | --- | --- | --- |
| 10% | 100,500 | 100,399 | 101 | yes |
| 25% | 101,250 | 100,623 | 627 | yes, highest CE here |
| 50% | 102,500 | 100,000 | 2,500 | no gain over not betting |
| 100% | 105,000 | 94,868 | 10,132 | no |

EV keeps rising with the stake. The CE rises, peaks at the growth-optimal (Kelly) fraction of 25%, then falls. **The odds never changed, only the size.**

> [!question] Faded example: you finish it  
> Lina has $200,000. A fair coin turns each staked dollar into $1.40 or $0.70. She stakes everything and expects to keep playing. The EV after one round is $210,000.  
> Find her growth-matched CE and risk premium, and decide. Then say what you would change to make a bet on this coin acceptable.

> [!check]- Answer & Why  
> CE $= 200{,}000 \times \sqrt{1.4 \times 0.7} \approx 197{,}990$. Premium $\approx 12{,}010$. Decline, because the CE is below the $200,000 she already has.
>
> Change the **stake**. At 10% ($20,000), the endings are $208,000 or $194,000, the CE is about $200,878, and the premium is about $122. Now she gains by betting. Shrinking the stake limits how much a loss cuts the base that later rounds multiply.

#### Misconception 1: "Refusing a positive-EV bet is always irrational"

> [!question] Predict  
> Ravi stakes everything for 10 rounds. Starting at $100,000, what are (a) the average wealth across all players and (b) the wealth of a player with 5 heads and 5 tails?

> [!check]- Answer & Why  
> (a) $100{,}000 \times 1.05^{10} \approx 162{,}889$.  
> (b) $100{,}000 \times 1.5^{5} \times 0.6^{5} = 100{,}000 \times 0.9^{5} = 59{,}049$. The order of wins and losses does not matter.

**Refute.** The average player gains about 63% while the median player loses about 41%. Of the 1,024 equally likely heads-tails sequences, 638 end below the starting amount. The high average comes from a minority of very lucky paths.

**Repair.** Accepting less than EV, or refusing a positive-EV bet, can be sound when:

- the stake is large compared with what you have,
- results compound and you must continue from wherever you land, or
- a loss can end the game, an **absorbing state** you cannot leave.

The reverse error also costs money. For small, independent bets that you can afford to repeat many times, the total tends to stay close to EV relative to the money you have. Demanding a large premium on each one gives up value for little protection.

**The ruin case.** A bet doubles everything with chance 0.9 and takes everything with chance 0.1. Its average factor is 1.8 per round. Over 10 rounds the average wealth multiplies about 357 times, yet the chance of still having anything is $0.9^{10} \approx 35\%$. Growth matching gives a CE of **zero**, because one zero in a chain of multiplications makes the whole product zero. This rule is deliberately strict about staking everything where total loss is possible.

#### Misconception 2: "If I feel 90% sure, the EV uses 90%"

A CE reflects your attitude. An EV depends on the chances you put in. If the chances are wrong, you can mistake optimism for boldness.

> [!question] Calibration exercise  
> Dev says he is 90% sure a deal pays $100,000. Otherwise it loses $50,000. A partner offers $60,000 for certain to take over the deal. In Dev's past calls marked "90% sure", 14 of 20 came true.  
> Compute the EV with 90% and with his hit rate. What changes?

> [!check]- Answer & Why  
> Stated: $0.9 \times 100{,}000 - 0.1 \times 50{,}000 = 85{,}000$.  
> Hit rate is $14/20 = 70\%$: $0.7 \times 100{,}000 - 0.3 \times 50{,}000 = 55{,}000$.
>
> At 90%, taking $60,000 looks like paying a $25,000 premium. At 70%, the sure offer is **above** EV, so even a risk-neutral person should take it.
>
> Confidence is a report of belief. Accuracy is measured from resolved outcomes. Twenty calls is a small sample, so treat 70% as a rough figure, not an exact one.

#### Misconception 3: "A bell curve will do for extreme losses"

> [!question] Predict  
> A flat cover costs $700 and pays $800,000 if a warehouse loss exceeds $800,000. A bell-shaped model puts that chance at 1 in 100 million. A fat-tailed model says the chance of exceeding $100,000 is 2.7%, and each doubling of the size divides the chance by 3.  
> What is the cover's EV payout under each model?

> [!check]- Answer & Why  
> Bell model: $800{,}000 \times 0.00000001 = 0.008$, under one cent.  
> Fat tail: the chances run 2.7%, 0.9%, 0.3%, 0.1% at 100, 200, 400 and 800 thousand. The EV payout is $800{,}000 \times 0.001 = 800$.
>
> Under the bell model, paying $700 looks like extreme risk aversion. Under the fat tail, the price is below EV, so even a risk-neutral buyer gains. The data and reasons for choosing a model matter before anyone's attitude does.

### Contrasting Cases

| Case | Gamble | EV | CE | Premium | Attitude |
| --- | --- | --- | --- | --- | --- |
| Shop owner facing a loss | 1% lose $200,000, else nothing | −2,000 | −3,000 | +1,000 | averse |
| Firm with 1,000 small independent bets, judging each | 50% win $100, else nothing | 50 | 50 | 0 | neutral |
| Raffle holder | 1 in 1,000 to win $4,000 | 4 | 6 | −2 | seeking |

The shop owner's CE of −3,000 means paying up to $3,000 to hand the risk away: $2,000 of expected loss plus a $1,000 premium. Keep the minus signs: $-2{,}000 - (-3{,}000) = 1{,}000$.

**Non-example.** A gamble's EV is $55,000 and you take a sure $60,000 instead. This does **not** show risk aversion, because the sure option is better even on EV. To reveal aversion, someone must accept a sure amount *below* EV.

**Boundary.** A CE belongs to a person in a situation. It can change with your wealth and with what else you hold. For that reason, do not assume the CEs of separate gambles simply add up.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, define CE and risk premium. Then explain why a sound decision maker might accept a CE below EV.

> [!check]- Answer & Why  
> CE is the sure amount you value equally with the gamble. Risk premium is EV minus CE. EV averages over all branches or many plays, but one player lives one path. With large, compounding stakes, losses shrink the base for later gains, and ruin stops play altogether. Giving up some average value can protect the path you are actually on.

> [!question] 2. Discrimination  
> A gamble pays $1,000 or nothing on a fair coin. Classify each person, if you can.  
> (a) Ana is indifferent between it and $420.  
> (b) Ben takes a sure $550 over it.  
> (c) Cy refuses to sell it for $520.

> [!check]- Answer & Why  
> The EV is $500.  
> (a) Risk averse: CE $420, premium $80.  
> (b) Cannot tell. His CE is at most $550, which could be below, equal to or above $500.  
> (c) Risk seeking: his CE is at least $520, which is above EV.

> [!question] 3. Novel transfer: the strategy memo  
> A memo says: "Our expansion succeeds with 80% confidence. EV is far above our safe contract, so refusing would be irrational." The firm has $1,000,000. The expansion ends at $1,600,000 or $100,000. The safe contract ends at $1,100,000 for certain. Of the author's past "80%" forecasts, 18 of 30 came true. The firm makes bets of this size repeatedly. Evaluate the memo.

> [!check]- Answer & Why  
> **At the stated 80%:** EV is $1,300,000. For growth matching, take 4 successes and 1 failure in 5 rounds: $(1.6^{4} \times 0.1)^{1/5} \approx 0.919$, so CE is about $919,000. That is below the safe $1,100,000, and even below today's cash.
>
> **At the 60% hit rate:** EV is $1,000,000, below the safe contract. A risk-neutral firm would refuse too.
>
> **Verdict:** "refusing is irrational" does not follow. The memo treats an average as the firm's likely path and treats confidence as accuracy. The 30-call record is limited, but the growth argument favors refusal even at 80%.

> [!question] 4. Spiral link  
> Option A is one ticket: 50% for $100,000. Option B is 1,000 independent tickets, each 50\% for $100. Both have EV $50,000. For which would you expect a risk-averse person's premium to be smaller, and why? What could undo your answer?

> [!check]- Answer & Why  
> Option B. The repeated plays happen together, so the total clusters near EV. Its standard deviation is about $1,581, against $50,000 for Option A. With much less spread, there is less uncertainty to pay to remove.
>
> A **common cause** could undo this. If one event decides all 1,000 tickets, they are no longer independent, and B behaves like A.

If question 1 or 3 was hard, redo the stake table: compute each CE yourself and explain why it rises and then falls. The next unit builds on that explanation.

### Retention Anchors

**Primitives**

- **Certainty equivalent:** the sure amount you would swap the gamble for.
- **Risk premium:** EV − CE.
- **Risk attitude:** positive premium is averse, zero is neutral, negative is seeking.
- **Growth matching:** one way to set a CE when results compound.

**Causal edges**

- Larger stake → deeper damage from a loss → larger premium under growth matching.
- Possible total loss on an all-in stake → growth-matched CE of zero.
- Many small independent bets → less relative spread → less reason for a large premium.
- Wrong chances → wrong EV → wrong reading of risk attitude.

**Refuted**

- "Refusing positive EV is always irrational." Size, repetition and ruin matter.
- "The average outcome is my outcome." Not in a non-ergodic bet.
- "My confidence is the probability." Compare it with your hit rate.
- "A bell curve covers the extremes." Fat tails can make it badly wrong.
