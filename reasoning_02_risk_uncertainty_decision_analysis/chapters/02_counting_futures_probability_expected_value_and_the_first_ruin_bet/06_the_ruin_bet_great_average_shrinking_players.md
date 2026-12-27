## The Ruin Bet: Great Average, Shrinking Players

### Advance Organizer

**Where you are:** Chapter 2 of 9, Unit 16 of 47. You can fold back a decision tree and compute the expected value (EV) of a choice.

**What you already have:**

- **Expected value from repeated plays:** EV is the average result per play across a very large number of plays.
- **Thousands of runs:** a function can play one game, a loop can run it many times, and a list and histogram can show what happened.

**The problem this unit solves:** a bet can have a positive EV and still shrink the money of most people who keep taking it. A memo that reports only the average can hide this.

**Three new terms:**

- **All-in repeated bet:** you stake everything you have, every round. What survives one round is your stake in the next.
- **Ruin:** falling to a state where you can no longer continue. Here, the table requires at least 1 chip.
- **Mean player versus median player:** the *mean* shares all the chips equally among all players. The *median* player is the one in the middle when players are lined up from poorest to richest.

---

> [!question] Entry Prediction  
> You start with 100 chips. A fair coin is flipped. **Heads:** your stack grows 50%. **Tails:** it shrinks 40%. You go all-in for 20 rounds.
>
> Which is closest to what the **median** player holds at the end?  
> **(a)** 265 chips **(b)** 100 chips **(c)** 35 chips
>
> Write down your letter and one sentence of reasoning.

> [!check]- Answer & Why  
> **(c), about 35 chips.**
>
> - If you chose **(a)**, you found something real: 265 is about the *mean*. It does not describe the middle player.
> - If you chose **(b)**, you may have felt that ups and downs roughly cancel. They do not, and here the gain even looks bigger than the loss.
>
> Before reading why, run the hall yourself and watch the two numbers separate.

---

### Concrete-to-Abstract Model

#### Step 1: Build the gaming hall

Type this into a file and run it. Two bits of Python to know first: `return` leaves a function immediately, and `random.seed(1)` fixes the sequence of random draws so your run can be repeated.

```python
import random
from statistics import median   # sorts a list, gives the middle value

def play(rounds):
    chips = 100
    for r in range(rounds):
        if random.random() < 0.5:
            chips = chips * 1.5      # heads: +50%
        else:
            chips = chips * 0.6      # tails: -40%
        if chips < 1:                # below the table minimum
            return chips             # out for good
    return chips

def run_hall(players, rounds):
    results = []
    behind = 0
    ruined = 0
    for p in range(players):
        chips = play(rounds)
        results.append(chips)
        if chips < 100:
            behind = behind + 1
        if chips < 1:
            ruined = ruined + 1
    mean = sum(results) / players
    print(rounds, round(mean, 1), round(median(results), 1),
          round(100 * behind / players, 1), round(100 * ruined / players, 1))
    return results

random.seed(1)
for rounds in [2, 4, 10, 20]:
    final = run_hall(100000, rounds)
```

> [!question] Record before you explain  
> Copy your output into this table. Then write one sentence on what the mean does and one on what the median does.
>
| Rounds | Mean chips | Median chips | % behind start | % ruined |
| --- | --- | --- | --- | --- |
| 2 |  |  |  |  |
| 4 |  |  |  |  |
| 10 |  |  |  |  |
| 20 |  |  |  |  |

> [!check]- Answer & Why
>
| Rounds | Mean chips | Median chips | % behind start | % ruined |
| --- | --- | --- | --- | --- |
| 2 | 110.0 | 90.0 | 75.2 | 0.0 |
| 4 | 121.5 | 81.0 | 68.8 | 0.0 |
| 10 | 162.8 | 59.0 | 62.4 | 0.1 |
| 20 | 265.0 | 34.9 | 74.8 | 7.1 |
>
> **The mean climbs while the median falls.** The "% behind" column jumps around because heads come in whole numbers, which moves the break-even point unevenly. Over much longer games it heads toward 100%.

#### Step 2: Look at the whole hall

Add this to see how the 20-round results are spread:

```python
for low, high in [(0, 1), (1, 10), (10, 100), (100, 1000), (1000, 10**12)]:
    count = 0
    for chips in final:
        if low <= chips < high:
            count = count + 1
    print(low, high, round(100 * count / len(final), 1))
```

| Final chips | Share of players |
| --- | --- |
| Under 1 (ruined) | 7.1% |
| 1 to under 10 | 18.3% |
| 10 to under 100 | 49.5% |
| 100 to under 1,000 | 19.4% |
| 1,000 or more | 5.8% |

In this run, the richest 1% of players held about a third of all the chips. Picture the hall: everyone played the **same bet** under the **same rules**. The **typical player** has a few chips left, while a **rare big winner** sits behind towers that pull the average up.

<!-- tapestry-visual:start id=ch02.it06.v1 -->
![A hall of identical coin-bet tables where most players have only a few chips and one player sits behind very tall chip stacks.](Attachments/ch02_it06_v1.jpg)
*One bet, one set of rules: a rare winner lifts the average far above what the typical player holds. Stack heights are illustrative, not to scale.*
<!-- tapestry-visual:end id=ch02.it06.v1 -->

#### Step 3: Shrink the hall to two rounds

Now the theory. Two rounds are small enough to draw every path.

```mermaid
graph TD
  S["Start: 100"] -->|"Heads 1/2, x1.5"| H["150"]
  S -->|"Tails 1/2, x0.6"| T["60"]
  H -->|"Heads 1/2"| HH["225"]
  H -->|"Tails 1/2"| HT["90"]
  T -->|"Heads 1/2"| TH["90"]
  T -->|"Tails 1/2"| TT["36"]
```

- **Mean:** $(225 + 90 + 90 + 36) / 4 = 110.25$. It is up.
- **Median:** the sorted results are 36, **90, 90**, 225, so the median is 90. It is down.
- **Behind:** 3 of the 4 equally probable paths end below 100.

One large winning path outweighs three losing ones in the average. It cannot hand its chips to the other three.

#### Step 4: The invariant

An **invariant** is a pattern that stays true however long you play. There are two here, and they answer different questions.

**Across many players**, average the multipliers. Each round, the mean is multiplied by:

$$
0.5 \times 1.5 + 0.5 \times 0.6 = 1.05
$$

**Along one player's path**, multiply the multipliers. One head and one tail, in either order, give:

$$
1.5 \times 0.6 = 0.9
$$

So the mean grows 5% per round, while a player with equal heads and tails loses 10% every two rounds. That gap is what you recorded.

The technical name for this is **non-ergodicity** (say "non-er-go-DIS-ity"): the average across many players at one moment is not what one player experiences over time.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: audit the 20-round bet

**Claim to audit:** "Each round has an expected gain of 5%, so play all 20."

| Step | Work | Why this step |
| --- | --- | --- |
| 1. EV of one round | $1.05 - 1 = +5\%$ | Check the claim's arithmetic first. It is correct. |
| 2. Mean after 20 | $100 \times 1.05^{20} \approx 265$ | The average compounds by the average multiplier. |
| 3. Median path | 10 heads, 10 tails: $100 \times 0.9^{10} \approx 35$ | The middle player of a fair coin has half heads. |
| 4. Break-even | 11 heads gives less than 100; 12 gives more | This shows how lucky you must be just to get ahead. |
| 5. Share ahead | 12 or more heads in 20: about 25% | So about 75% finish behind. |
| 6. Ruin | about 7% fall below 1 chip | These players cannot wait for a comeback. |

**Verdict:** the EV is positive, but staking everything for 20 rounds usually loses, with a real chance of being knocked out.

#### Faded example: a juicier bet

> [!question] Your turn  
> Start with **200 chips**. A fair coin: heads **+80%**, tails **−50%**, all-in.
>
> 1. Average multiplier per round: ______
> 2. Multiplier for one head plus one tail: ______
> 3. Mean after 10 rounds: ______
> 4. Median after 10 rounds: ______
> 5. In one sentence, why do 3 and 4 disagree? ______

> [!check]- Answer & Why
>
> 1. $0.5 \times 1.8 + 0.5 \times 0.5 = 1.15$, a +15% EV per round.
> 2. $1.8 \times 0.5 = 0.9$.
> 3. $200 \times 1.15^{10} \approx 809$.
> 4. $200 \times 0.9^{5} \approx 118$ (5 heads and 5 tails, so five pairs).
> 5. Rare paths with many heads pull up the mean, while the middle path loses 10% per pair.
>
> **Why this matters:** the EV tripled from 5% to 15%, yet the typical player still shrinks. A more attractive average does not by itself repair the path.

#### Misconception repair: "Positive EV makes a bet safe to repeat"

**Why it tempts:** in the EV unit, repeating a bet made your average result settle near the EV. That was about an average *per play*, with results you could add up. Here each result **multiplies** what you have left.

**"If I play long enough, the average will reach me."** Longer play makes things worse. Your long-run proportion of heads tends toward one half, and about half heads means shrinking. To break even you need roughly 56% heads or more, which gets rarer as the game gets longer.

| Rounds | Mean chips (calculated) | Ruined (calculated) |
| --- | --- | --- |
| 20 | about 265 | about 7% |
| 50 | about 1,100 | about 37% |
| 100 | about 13,100 | about 70% |

The average looks spectacular while most players have been knocked out.

**Where the warning stops:** change the bet to a **fixed 10 chips** each round (heads wins 5, tails loses 4). Now results add. Over 20 rounds, the median path is $100 + 10 \times 5 - 10 \times 4 = 110$, a gain. The amount at stake is part of the decision. A positive EV alone never tells you the bet is safe, and a small starting stack can still run out.

**Simulation caution:** at 100 rounds, the players who carry the mean are so rare that a run may contain too few of them. Your printed mean can then fall far below the calculated one. Trust the exact calculation for the mean there.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says: "The average goes up every round, so most players must be going up." In two or three sentences, explain the error using the words *mean*, *median* and *multiply*.

> [!check]- Answer & Why  
> A strong answer: "The **mean** can rise because a few players with many heads become enormously rich. The **median** player gets about half heads, and since each player's results **multiply**, each head-and-tail pair leaves 90% of the stack. So the average rises while the typical player falls."
>
> **Why:** your answer needs both halves, what lifts the mean (rare large paths) and what sinks the median (repeated multiplication). "Losses hurt more" alone does not explain why the mean still rises.

> [!question] 2. Transfer: the cooperative's memo  
> A memo says: "Put our **whole fund** into this venture each year for 10 years. A good year (70% chance) multiplies it by 1.6. A bad year (30% chance) multiplies it by 0.3. Expected return is +21% a year, so this is a clear yes." Years are independent, and the cooperative cannot operate if the fund drops below 20% of its starting size.
>
> - **(a)** Is +21% correct?
> - **(b)** What does the median path look like after 10 years?
> - **(c)** What is one quick route to ruin, and its chance?
> - **(d)** Test this alternative: invest **half** the fund each year and hold the other half as cash.

> [!check]- Answer & Why  
> **(a)** Yes: $0.7 \times 1.6 + 0.3 \times 0.3 = 1.21$. The mean after 10 years is about $1.21^{10} \approx 6.7$ times the start.
>
> **(b)** The median path has 7 good and 3 bad years: $1.6^7 \times 0.3^3 \approx 0.72$. The typical fund **loses about 28%**.
>
> **(c)** Two bad years at the start leave $0.3 \times 0.3 = 0.09$, below 0.20. The chance is also $0.3 \times 0.3 = 9\%$. This is only one route, so total ruin risk is at least that.
>
> **(d)** Good year: $0.5 + 0.5 \times 1.6 = 1.3$. Bad year: $0.5 + 0.5 \times 0.3 = 0.65$. The median path is $1.3^7 \times 0.65^3 \approx 1.72$, a **72% gain**. Two bad opening years leave about 0.42, so the cooperative survives them.
>
> **Why:** the mean falls (yearly multiplier 1.105, about 2.7 times after 10 years), but the typical result improves sharply and ruin becomes much harder, though not impossible. The venture is the same. **How much you stake**, a choice you control, changed the verdict.

---

### Retention Anchors

**Core primitives**

- **All-in repeated bet:** this round's result is next round's whole stake.
- **Ruin:** a state you cannot continue from, so later good luck cannot help you.
- **Mean player:** total wealth divided equally; rare huge winners can dominate it.
- **Median player:** the middle of the line, a better picture of the typical experience.

**Causal edges**

- Averaging the multipliers → what happens to the **mean**.
- Multiplying along a typical path → what tends to happen to the **median**.
- All-in staking + repeated large losses → shrinking stacks and growing ruin.

**Boundary conditions**

- A positive EV does not guarantee a typical gain or safety.
- Not every repeated bet shrinks the median; the multipliers and the amount staked decide.
- A smaller stake can protect the typical path, at the price of a lower mean.

**Memo question to carry forward:** *"Is this what happens on average across many, or what happens to the one of us who has to live through it repeatedly?"*
