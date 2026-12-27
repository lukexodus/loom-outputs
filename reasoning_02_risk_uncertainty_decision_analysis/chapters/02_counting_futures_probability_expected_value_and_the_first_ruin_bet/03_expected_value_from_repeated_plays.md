## Expected Value from Repeated Plays

### Advance Organizer

**Where you are.** Chapter 2, Unit 13 of 47. You can already draw a chance event as branches with a probability on each. This unit turns those branches into **one number per play**. The next unit, Rolling Back the Tree, puts that number to work inside larger trees.

**Refreshers**

- **Weighted mean:** an average in which each value counts in proportion to its weight.
- **Probability as a share of futures:** a probability of 0.10 means the event happens in 100 of every 1,000 imagined futures.
- **Rearranging an equation:** do the same operation to both sides until the unknown stands alone.

**Problem solved.** A bet can end in very different ways. You need a fair summary of what it pays per play, and a way to find how likely winning must be before that summary stops being negative.

> [!question] Entry Prediction  
> A ticket costs $20. With probability 0.10 it pays you $250. Otherwise it pays nothing.
>
> 1. You play **once**. What is the most likely change in your money?
> 2. You play **1,000 times**. What is the average change per play?
>
> Write down both numbers before opening the answer.

> [!check]- Answer & Why
>
> 1. **−$20.** Losing happens in 90% of futures.
> 2. **+$5.** The wins are rare, but each is large enough to outweigh all the small losses together.
>
> The two answers differ because they answer different questions. The first asks what happens on one path. The second spreads the total of many paths evenly across the plays.

### Concrete-to-Abstract Model

#### Step 1: Net payoff

The **net payoff** of a path is the change in your money from start to finish on that path: everything received minus everything paid, with its sign.

- Win: $250 - 20 = +230$
- Lose: $0 - 20 = -20$

The $250 is *not* the net payoff of winning, because you paid $20 to get there.

#### Step 2: Play it 1,000 times

Assume the wins and losses arrive in exactly their probability shares. Real runs wobble around these counts.

| Branch | Plays out of 1,000 | Net payoff each | Branch total |
| --- | --- | --- | --- |
| Win | 100 | +$230 | +$23,000 |
| Lose | 900 | −$20 | −$18,000 |
| **All** | **1,000** |  | **+$5,000** |

Divide the total by the number of plays: $5000 / 1000 = +5$.

#### Step 3: See it as a tree

```mermaid
flowchart LR
    C(("Play one ticket")) -->|"win 0.10 (100 of 1,000)"| W["Net payoff +230"]
    C -->|"lose 0.90 (900 of 1,000)"| L["Net payoff -20"]
```

The two branches cover every case exactly once, so their probabilities add to 1.

#### Step 4: Remove the 1,000

$$
\frac{100 \times 230 + 900 \times (-20)}{1000} = 0.10 \times 230 + 0.90 \times (-20) = 23 - 18 = 5
$$

The 1,000 cancels. You would get the same answer with 10 plays or a million, as long as the shares stay the same.

This number is the **expected value (EV)**: each net payoff multiplied by its probability, then added.

$$
EV = p_1 x_1 + p_2 x_2 + \dots + p_n x_n
$$

Here each $x$ is a net payoff and each $p$ is its probability. This is the **weighted mean** you already know, with probabilities as the weights.

#### Step 5: The balance picture

Put the 1,000 results on a number line. The expected value is the point where the line would balance.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 185" width="100%" role="img" aria-label="A beam balanced at plus 5, with 900 plays at minus 20 and 100 plays at plus 230">  
 <title>Balance view of the ticket bet (svg_diagram)</title>  
 <text x="320" y="18" text-anchor="middle" font-size="14" fill="currentColor">Balance view of the ticket bet (svg_diagram)</text>  
 <line x1="60" y1="121" x2="600" y2="121" stroke="currentColor" stroke-width="3" />  
 <rect x="38" y="48" width="44" height="72" fill="`#4a90d9`" />  
 <rect x="578" y="112" width="44" height="8" fill="`#e08a2e`" />  
 <polygon points="114,124 100,154 128,154" fill="`#888888`" />  
 <text x="60" y="40" text-anchor="middle" font-size="13" fill="currentColor">900 plays</text>  
 <text x="600" y="102" text-anchor="middle" font-size="13" fill="currentColor">100 plays</text>  
 <text x="60" y="141" text-anchor="middle" font-size="13" fill="currentColor">−20</text>  
 <text x="600" y="141" text-anchor="middle" font-size="13" fill="currentColor">+230</text>  
 <text x="98" y="112" text-anchor="middle" font-size="12" fill="currentColor">25</text>  
 <text x="357" y="112" text-anchor="middle" font-size="12" fill="currentColor">225</text>  
 <text x="114" y="172" text-anchor="middle" font-size="13" fill="currentColor">+5</text>  
 <text x="140" y="172" font-size="13" fill="currentColor">balance point: no play lands here</text>  
</svg>

The heavy pile sits 25 dollars from the balance point. The light pile sits 225 dollars away. They balance because $900 \times 25 = 100 \times 225 = 22{,}500$.

#### Step 6: Where does the average hit zero?

Keep the payoffs and treat the winning probability $p$ as unknown. The **break-even probability**, written $p^*$, is the value of $p$ that makes EV exactly 0.

Call the net gain on a win $G$, and the *size* of the net loss $L$ (a positive number).

$$
pG - (1-p)L = 0 \quad \text{(set EV to zero)}
$$

$$
pG - L + pL = 0 \quad \text{(multiply out the bracket)}
$$

$$
p(G + L) = L \quad \text{(move } L \text{ across and collect } p\text{)}
$$

$$
p^* = \frac{L}{G + L}
$$

For the ticket, $p^* = 20 / (230 + 20) = 0.08$. Check with 1,000 plays: $80 \times 230 = 18{,}400$ won and $920 \times 20 = 18{,}400$ lost.

**Invariant:** with these payoffs, a winning probability above 0.08 gives a positive average, and one below 0.08 gives a negative average.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a proposal bid

A studio spends $2,000 writing a proposal. With probability 0.40 it wins, is paid $12,000, and spends a further $4,000 doing the work.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Net payoff, win | $12000 - 4000 - 2000 = 6000$ | Subtract every cost paid on this path |
| 2. Net payoff, loss | $-2000$ | The proposal cost is paid even when the bid fails |
| 3. Total of 1,000 bids | $400 \times 6000 + 600 \times (-2000) = 1{,}200{,}000$ | Probabilities become counts you can picture |
| 4. Expected value | $1{,}200{,}000 / 1000 = 1200$ | Share the total equally across the bids |
| 5. Break-even | $2000 / (6000 + 2000) = 0.25$ | Find the winning chance at which the total is zero |
| 6. Consistency check | $0.40 > 0.25$ | A positive EV must go with a probability above break-even |

No single bid earns $1,200. Each one earns $6,000 or loses $2,000.

#### Faded step: a late crop

> [!question] Complete steps 2 to 5  
> A farmer spends $900 on a late crop. With probability 0.70 the weather holds and the harvest sells for $1,500. Otherwise nothing sells.
>
> 1. Net payoffs: good weather +$600, bad weather −$900.
> 2. Total over 1,000 seasons: ______
> 3. Expected value per season: ______
> 4. Break-even probability: ______
> 5. What does one bad season look like compared with the EV? ______

> [!check]- Answer & Why  
> 2. $700 \times 600 + 300 \times (-900) = 420{,}000 - 270{,}000 = 150{,}000$.  
> 3. $150{,}000 / 1000 = +150$.  
> 4. $900 / (600 + 900) = 0.60$. The possible loss is larger than the possible gain, so good weather must happen more than half the time for the average to reach zero.  
> 5. A bad season loses $900, while the EV is +$150. The EV already counts bad seasons at their share, but it does not shrink the loss in any season where one occurs.

#### Now produce it in code

> [!question] Write the simulation  
> Fill in the body so the function plays the bet `n` times and returns the average net payoff. Type it and run it yourself.
>
> 
>
```python
import random

def average_of_plays(p, win_net, lose_net, n):
    total = 0
    # your loop here: draw, branch, add to total
    # your return here

print(average_of_plays(0.70, 600, -900, 100000))
```

> [!check]- Answer & Why
>
> 
>
```python
import random

def average_of_plays(p, win_net, lose_net, n):
    total = 0
    for i in range(n):
        if random.random() < p:
            total = total + win_net
        else:
            total = total + lose_net
    return total / n

print(average_of_plays(0.70, 600, -900, 100000))
```
>
> `random.random()` gives a number from 0 up to, but not including, 1, so it falls below 0.70 in about 70% of draws. The division happens **after** the loop, because the average is the whole total shared across all plays.
>
> The printed value changes from run to run. Most runs should land within about $5 of 150.

#### Misconception repair: "Expected value is what I should expect to get"

**The claim:** "The ticket has an EV of +$5, so when I play I should expect to make about $5."

**Why it fails:**

- No play can produce +$5. The only results are +$230 and −$20.
- Sort the 1,000 results from lowest to highest. The two middle results are both −$20, so the **median** is −$20 while the **mean** is +$5.
- Nine players in ten who play once walk away poorer.

The reverse also happens. Suppose you collect $10 to cover someone's phone, and with probability 0.01 you must pay out $2,000.

| What you see | Value |
| --- | --- |
| Most likely single result (99%) | +$10 |
| Rare result (1%), after keeping the $10 | −$1,990 |
| Expected value: $0.99 \times 10 + 0.01 \times (-1990)$ | **−$10** |

Here a single play usually looks like a win, while the average is a loss.

**Replacement idea:** "expected value" is the name of a **probability-weighted average**. Over many independent plays with the same chances and payoffs, the average per play tends to get close to it. It does not forecast any one play.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why can the expected value be a number that no single play ever produces? Use a count of 1,000 plays in your explanation.

> [!check]- Answer & Why  
> A good answer contains this chain: each play ends on **one** path and receives that path's net payoff. Across 1,000 plays, the paths occur in their probability shares. Adding all the payoffs and dividing by 1,000 spreads the total evenly. That even share is a calculated average, so it need not match any payoff on any path.
>
> If your answer says "it is the most likely result," look again at the ticket: the most likely result is −$20 and the EV is +$5.

> [!question] 2. Audit a memo  
> A memo says: *"Each extended warranty sells for $80. About 5\% of buyers claim, and a claim costs us $1,200. Since almost every warranty earns us $80, we should expect $80 each."*
>
> 1. Find the two net payoffs.
> 2. Compute the expected value per warranty.
> 3. Find the claim probability at which the company breaks even.
> 4. State what is wrong with the memo's reasoning.

> [!check]- Answer & Why
>
> 1. No claim: **+$80**. Claim: $80 - 1200 =$ **−$1,120**.
> 2. $0.95 \times 80 + 0.05 \times (-1120) = 76 - 56 =$ **+$20**. In 1,000 warranties: $76{,}000 - 56{,}000 = 20{,}000$.
> 3. Let $q$ be the claim probability: $(1-q) \times 80 - q \times 1120 = 0$, so $80 = 1200q$ and $q \approx$ **0.067**. Here the unknown sits on the *losing* branch, so the company needs $q$ to be **below** this value. Copying $L/(G+L)$ without checking which branch it describes gives 0.933, which is the required probability of *no claim*.
> 4. The memo reports the most common result as if it were the average. It leaves out the rare claim, which removes $60 of the $80 on average.
>
> The 5% is an input to the calculation. If it is a poor estimate, the $20 is wrong too, however careful the arithmetic.

### Retention Anchors

**Core primitives**

- **Net payoff:** everything received minus everything paid on one path, with its sign.
- **Expected value:** $EV = p_1x_1 + p_2x_2 + \dots + p_nx_n$.
- **Break-even probability:** the probability that makes EV zero. For a two-branch bet with winning probability $p$, it is $p^* = L/(G+L)$.

**Causal edges**

- Repeated plays → paths occur in roughly their probability shares → total divided by plays approaches EV.
- A rare but large payoff → it can pull the EV far from the most common result, even across zero.
- A larger loss relative to the gain → a higher winning probability is needed to break even.

**Boundary conditions**

- EV does not say what one play will do.
- The two-branch formula for $p^*$ does not apply directly to three or more branches.
- EV is only as trustworthy as the probabilities and payoffs put into it.
- A positive EV alone does not settle whether to play, because it does not show how bad a single result can be.
