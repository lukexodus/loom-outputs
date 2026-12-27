## Sharing Risk and Hidden Common Causes

### Advance Organizer

You already have two tools from this chapter:

- **Ruin and repeated exposure:** if every round carries a chance of ruin, your chance of lasting many rounds is the one-round survival chance multiplied by itself, and ruin allows no comeback.
- **How much to stake:** risking a smaller fraction of what you have protects you from ruin, and staking too much can damage even a favorable bet.

But some stakes cannot be cut down. A fishing boat is a whole boat, and you cannot take 30% of it to sea. This unit adds another tool, **sharing the loss with others**, and then shows the condition under which that tool quietly stops working.

All numbers below are invented so that you can check every step.

> [!question] Entry Prediction  
> Ana and Ben each own a boat worth $10,000, and each has $6,000 in savings. In any season, each boat has a 0.10 chance of being lost, independently of the other. An owner who cannot pay for a loss is out of business for good.
>
> They agree to split all boat losses equally. Commit to two predictions:
>
> 1. Does Ana's **average** loss per season go down, go up, or stay the same?
> 2. Does her chance of **ruin** in one season go down, go up, or stay the same?

> [!check]- Answer & Why  
> Her average loss **stays the same** ($1,000). Her chance of ruin **falls from 10% to 1%**. Sharing does not make boats any safer. It changes how big a bill can land on one person, and how often.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one owner alone

Ana loses her boat with chance 0.10. The bill is $10,000 and she has $6,000, so a loss means ruin.

Assume that after every season she survives, her earnings bring savings back to $6,000. Her chance of surviving 10 seasons is

$$
0.9^{10} \approx 0.35
$$

So her chance of ruin within 10 seasons is about **65%**.

#### Worked example: Ana and Ben share

```mermaid
flowchart LR
    D["Choice: share losses?"]
    D -->|"Go alone"| A(("Ana's boat"))
    D -->|"Share with Ben"| P(("Both boats"))
    A -->|"lost 0.10"| A1["Ana pays 10,000: RUIN"]
    A -->|"safe 0.90"| A2["Ana pays 0: survives"]
    P -->|"none lost 0.81"| P0["Each pays 0: survive"]
    P -->|"one lost 0.18"| P1["Each pays 5,000: survive"]
    P -->|"both lost 0.01"| P2["Each owes 10,000: RUIN"]
```

**Step 1: list branches that cover every case once.** The cases are none lost, exactly one lost, and both lost.

**Step 2: multiply along each path, then add paths that give the same result.** This works as written because the two losses are independent.

| Boats lost | Calculation | Chance | Ana's share | Ana's fate |
| --- | --- | --- | --- | --- |
| 0 | $0.9 \times 0.9$ | 0.81 | $0 | survives |
| 1 | $(0.1 \times 0.9) + (0.9 \times 0.1)$ | 0.18 | $5,000 | survives |
| 2 | $0.1 \times 0.1$ | 0.01 | $10,000 | ruined |

**Step 3: check the average.** We need to know whether sharing made the bet cheaper or only reshaped it.

$$
0.18 \times 5000 + 0.01 \times 10000 = 900 + 100 = 1000
$$

Alone, it was $0.10 \times 10000 = 1000$. The average is identical.

**Step 4: check survival over a working life.** One-season ruin is now 0.01, so 10-season ruin is $1 - 0.99^{10} \approx 9.6\%$, down from 65%.

The price is that Ana now pays *something* more often (19% of seasons instead of 10%). She accepts more small bills to avoid most of the fatal ones.

#### Name the idea: pooling and insurance

**Pooling** means agreeing in advance to combine losses and divide them by a fixed rule.

**Insurance** is pooling run by a middleman. You pay a fixed fee, called a **premium**, and an **insurer** pays your loss if it happens. The insurer keeps a **reserve**, which is money set aside to cover bad seasons.

Suppose Ana's premium is $1,100. On average she pays $100 more than her $1,000 expected loss. In exchange, a lost boat no longer ruins her, provided that the premium stays affordable and the insurer actually pays.

#### Spreading your own stake: diversification

**Diversification across independent bets** means splitting the same total stake over several bets whose results do not affect or reveal one another. Owning one tenth of each of 10 boats has the same arithmetic as joining a 10-owner pool.

Your share of the loss is

$$
\text{share} = 10000 \times \frac{\text{boats lost}}{\text{members}}
$$

With $6,000 in savings, ruin requires **more than 60% of the boats** to be lost in one season.

| Members | Ruin in 1 season | Ruin within 10 seasons |
| --- | --- | --- |
| 1 | 10% | 65% |
| 2 | 1% | 9.6% |
| 5 | 0.046% | 0.46% |
| 10 | 0.0009% | 0.009% |

The **invariant rule**: equal sharing of identical boats leaves your average loss unchanged. It changes the chance of each size of bill. When losses are independent, a huge share needs many separate unlucky events at once, and multiplying many small chances gives a very small number.

The improvement is not perfectly smooth. Three members have a 2.8% one-season ruin chance, worse than two, because losing just 2 of 3 boats already crosses the 60% line.

#### The hidden link: a common cause

Now suppose all the boats use one harbor:

- A big storm hits in 10% of seasons. Each boat is then lost with chance 0.82.
- Otherwise the season is calm, and each boat is lost with chance 0.02.

Check one boat by itself:

$$
0.1 \times 0.82 + 0.9 \times 0.02 = 0.10
$$

**Each boat is exactly as risky as before.** What changed is that the losses now tend to arrive together.

A **common cause** is one event or condition that changes the chances for many bets at once.

```mermaid
flowchart TB
    subgraph S["Separate causes"]
        X1["Ana's own bad luck"] --> A1["Ana's boat lost"]
        X2["Ben's own bad luck"] --> B1["Ben's boat lost"]
    end
    subgraph C["Common cause"]
        W["Storm in the shared harbor"] --> A2["Ana's boat lost"]
        W --> B2["Ben's boat lost"]
    end
```

**Worked step: the chance that both are lost.** First split by storm or calm. *Within* each kind of season, the boats are independent, so multiply. Then add the two paths.

$$
0.1 \times 0.82^2 + 0.9 \times 0.02^2 = 0.06724 + 0.00036 = 0.0676
$$

The two-boat pool now fails in 6.76% of seasons instead of 1%.

The dependence is visible in a conditional probability. If you learn that Ana's boat was lost, the chance that Ben's was lost is $0.0676 / 0.10 = 0.676$, far above his usual 0.10.

> [!question] Faded step: finish the storm tree  
> For the two-boat storm case, find (a) the chance that exactly one boat is lost, (b) the chance that none is lost, and (c) Ana's average share.

> [!check]- Answer & Why  
> (a) In a storm, $2 \times 0.82 \times 0.18 = 0.2952$. In calm, $2 \times 0.02 \times 0.98 = 0.0392$. Weighted: $0.1 \times 0.2952 + 0.9 \times 0.0392 = 0.0648$.
>
> (b) $1 - 0.0648 - 0.0676 = 0.8676$.
>
> (c) $0.0648 \times 5000 + 0.0676 \times 10000 = 324 + 676 = 1000$.
>
> The average is still $1,000. The storm moved chance away from "one boat lost", which Ana survives, into "both lost", which she does not.

### First-Principles Mechanism & Misconceptions

#### Why a shared cause defeats a pool

A pool works because lucky members can pay for unlucky ones. A common cause tends to make members unlucky **in the same season**, when lucky payers are scarce.

This script computes the exact chances. It adds one boat at a time, splitting every path into "survives" and "lost".

```python
def ruin_chance(members, p_loss):
    chances = [1.0]   # chances[k] = chance that exactly k boats are lost
    for boat in range(members):
        updated = [0.0] * (len(chances) + 1)
        for k in range(len(chances)):
            updated[k] += chances[k] * (1 - p_loss)   # boat survives
            updated[k + 1] += chances[k] * p_loss     # boat is lost
        chances = updated

    ruin = 0.0
    for k in range(len(chances)):
        if k * 10000 / members > 6000:   # my share exceeds my savings
            ruin += chances[k]
    return ruin

for members in [1, 2, 5, 10, 100]:
    separate = ruin_chance(members, 0.10)
    storm = 0.1 * ruin_chance(members, 0.82) + 0.9 * ruin_chance(members, 0.02)
    print(members, separate, storm)
```

| Members | Separate causes, 1 season | Shared storm, 1 season | Shared storm, 10 seasons |
| --- | --- | --- | --- |
| 1 | 10% | 10% | 65% |
| 2 | 1% | 6.8% | 50% |
| 5 | 0.046% | 7.8% | 55% |
| 10 | 0.0009% | 9.1% | 62% |
| 100 | practically 0 | 10.0% | 65% |

The 10-season column assumes that each season's weather is a fresh, independent draw.

In this example, a 100-boat pool gives **no visible protection** against ruin. In a storm, the share of boats lost is almost certain to exceed 60%. A two-boat pool sometimes gets lucky, but a 100-boat pool has almost no chance of that much luck.

#### Misconception: "Spread across enough bets and ruin risk disappears"

> [!question] Predict  
> A lender splits her money equally among 100 boat loans in this harbor. A loan is repaid nothing if its boat is lost. She says, "With 100 separate loans, a season with most of them failing is practically impossible." Is she right?

> [!check]- Answer & Why  
> **Refute:** No. The loans are separate contracts, but their results are not independent. A storm, with chance 10%, wipes out about 82 of the 100 on average.
>
> **Repair:** Count shared causes, not contracts. Ask, "What single event could hit many of these at once, how likely is it, and could I survive it?" More loans in the same harbor do not reduce the chance of the storm.

#### A quiet record can mislead you

The chance of 10 seasons in a row with no storm is $0.9^{10} \approx 0.35$. So about one time in three, a 10-season record contains no storm at all.

Members looking at such a record might feel very confident that their pool is safe. That confidence would rest on zero observed examples of the event that matters. Feeling sure is not the same as being right.

#### Boundary conditions

- **The share must be affordable.** With only $500 in savings, Ana alone faces 10\% ruin. In a 10-boat independent pool, one lost boat costs her $1,000, so any loss ruins her: $1 - 0.9^{10} \approx 65\%$. Here pooling makes things much worse.
- **The total stake must be split, not multiplied.** Buying nine extra whole boats is taking on more risk, not sharing the old one.
- **Sharing does not repair a losing venture.** It leaves the average where it was, apart from fees, which lower it.
- **The promise must hold.** With 100 boats at a $1,100 premium, an insurer collects $110,000 a season. In a storm it expects to pay about $820,000. It can gain on average and still fail if its reserve cannot cover that season.

Useful repairs include a larger reserve, a smaller stake, or partners and insurers who are **not exposed to the same storm**.

### Contrasting Cases

| Arrangement | What links the results? | Verdict |
| --- | --- | --- |
| Fire cover on 50 homes in widely separated towns, where fires start on their own | Little that is obvious | Pooling is likely to help |
| Flood cover on 50 homes along one river | The same river flood | Common cause: large bills can arrive together |
| Ten forecasters who all rely on one weather report | An error in that report | Averaging them adds less protection than "ten" suggests |
| Ten shops that all depend on one supplier | The supplier failing | Many locations, one shared weak point |
| **Non-example:** $10,000 split into ten loans to the same borrower | It is the same borrower | One bet written as ten |

The first row is a judgment about causes, not a guarantee. A shared builder or a faulty appliance sold in every town could still link those homes.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a two-person pool can cut ruin sharply while leaving the average loss unchanged. What condition does this depend on?

> [!check]- Answer & Why  
> When only one boat is lost, the bill is split into a size each owner can survive. Fatal bills then require both losses. More frequent small payments balance the less frequent large one, so the average is unchanged. The large cut in ruin depends on losses rarely arriving together and on each share being affordable.

> [!question] 2. Discrimination  
> Each boat still has a 10% overall loss chance. Which pool gives more protection: two boats in different seas with separate weather, or 100 boats in one stormy harbor? Why?

> [!check]- Answer & Why  
> The **two separate boats**: 1% one-season ruin, against 10.0% for the large harbor pool. The number of members matters less than whether one event can hit them together.

> [!question] 3. Novel transfer: evaluate this memo  
> "Four farms will share losses equally. Each has a 0.2 chance per season of losing a $10,000 crop and has $6,000 in savings. Our ruin chance is only 2.7% per season."
>
> You then learn that a drought occurs in 20% of seasons. Each crop fails with chance 0.8 in a drought and 0.05 otherwise. Evaluate the claim.

> [!check]- Answer & Why  
> Each farm's overall risk is still $0.2 \times 0.8 + 0.8 \times 0.05 = 0.2$. Each lost crop costs each member $2,500, so ruin needs 3 or 4 losses.
>
> - Drought: $4 \times 0.8^3 \times 0.2 + 0.8^4 = 0.8192$
> - No drought: $4 \times 0.05^3 \times 0.95 + 0.05^4 \approx 0.00048$
> - Total: $0.2 \times 0.8192 + 0.8 \times 0.00048 \approx 0.164$
>
> Ruin is about **16.4%**, not 2.7%. The memo's figure is what you get by assuming independence. The pool still beats going alone (20%), but only modestly. Over 5 seasons, ruin is about 59% (pooled, with drought), against 67% alone.

> [!question] 4. Spiral link: crowd average and one lifetime  
> A friend says, "A $1,100 premium against a $1,000 expected loss loses money on average, so buying it is a mistake." Respond.

> [!check]- Answer & Why  
> The average is right, but it does not settle the decision. Across many owners who can all keep playing, insurance costs $100 each per season on average. One uninsured owner with $6,000 cannot average across those owners: one loss removes her from all later seasons. Paying $100 extra can be a sound choice to stay in the game, if the premium is affordable and the insurer can pay even when losses arrive together. An equal average loss does not mean an equal individual fate.

### Retention Anchors

**Primitives**

- **Pooling:** combine losses and divide them by a rule. Insurance does this through an insurer for a premium.
- **Diversification:** split the same stake across independent bets.
- **Common cause:** one event that changes the chances for many bets at once.

**Causal edges**

- Independent losses + affordable shares → fatal outcomes can become much rarer.
- Common cause → losses cluster → fewer unaffected members can pay.
- Ruin in one season → no later seasons to recover in.

**Refuted misconceptions**

- "Many bets means no ruin risk." A shared cause can leave ruin risk nearly as high as for one bet.
- "Same average means same risk." The average can stay at $1,000 while ruin chances differ greatly.
- "A long quiet record proves safety." The record may not contain the event that breaks the pool.

**One question to carry into any memo:** *What could make these go wrong together, and could we survive that?*
