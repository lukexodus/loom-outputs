## Growth Along One Path

### Advance Organizer

**Where you are:** Chapter 5 (Ergodicity: One Life Is Not the Average), second unit.

**What you bring:**

- From ch05.it01: the average across a crowd at one moment can differ from what one player gets across a lifetime of rounds.
- From ch00.it02: repeated percentage changes are repeated multiplications, and a root undoes a repeated multiplication.

**The problem this unit solves:** A memo says, "This strategy returns 5% per round on average." You need one number that says whether **one player, repeating it,** typically grows or shrinks. By the end you can compute that number from a count of wins and losses.

**Default assumptions:** The coin is fair, everything you have is at stake each round, and you add or withdraw nothing. You will test what happens when the last assumption breaks.

> [!question] Entry Prediction  
> You start with $100. Each round a fair coin is flipped. A win multiplies your money by 1.5 (+50%). A loss multiplies it by 0.6 (−40%). You play 100 rounds. Roughly what does the **median** player hold at the end?
>
> A) About $13,000  
> B) About $600  
> C) About $100  
> D) Under $1
>
> Commit to a letter and a one-line reason.

> [!check]- Answer & Why  
> **D, about $0.52.**
>
> - **A** is close to the *mean* across all players. A few very lucky players pull it up.
> - **B** adds 5% of the starting $100 each round. Your money is multiplied, not topped up by a fixed amount.
> - **C** assumes a win and a loss cancel. They do not, because 1.5 × 0.6 = 0.9.
> - **D** follows from 50 wins and 50 losses, which is 50 pairs, each multiplying by 0.9.

---

### Concrete-to-Abstract Model

#### The grounded case: two rounds

Here is every path through two rounds of the bet. Each of the four paths has probability 1/4.

```mermaid
flowchart LR
    S["Start $100"] -->|"win x1.5"| W["$150"]
    S -->|"loss x0.6"| L["$60"]
    W -->|"win x1.5"| WW["$225"]
    W -->|"loss x0.6"| WL["$90"]
    L -->|"win x1.5"| LW["$90"]
    L -->|"loss x0.6"| LL["$36"]
```

Read the four endings two ways:

| Question | Calculation | Result |
| --- | --- | --- |
| What is the mean across all paths? | (225 + 90 + 90 + 36) / 4 | $110.25 |
| What is the median? | the middle of 36, 90, 90, 225 | $90 |

The mean is 100 × 1.05 × 1.05, so the "5% per round" claim is true **for the crowd**. Yet three of the four paths end below $100.

#### First observation: order does not matter

Compare the two middle paths:

- Win then loss: 100 × 1.5 × 0.6 = 90
- Loss then win: 100 × 0.6 × 1.5 = 90

Multiplication gives the same result in any order. This is the **irrelevance of win-loss order**: when every round multiplies your whole amount, only the **number** of wins and the **number** of losses decide where you end.

$$
\text{final} = \text{start} \times 1.5^{W} \times 0.6^{L}
$$

Here $W$ is the count of wins and $L$ is the count of losses.

#### Second observation: one number per round

The **per-round growth factor** is the single multiplier that, applied every round, lands exactly where your actual mix of wins and losses lands. (Textbooks call it the *geometric mean*.)

One win and one loss multiply to 0.9 over two rounds. So we need a number $g$ with $g \times g = 0.9$:

$$
g = \sqrt{0.9} \approx 0.949
$$

In a long run, the share of wins tends to settle near one half. The typical path therefore behaves like repeated win-loss pairs, losing about **5.1% per round**.

So the bet has two different numbers:

- **Ensemble average** factor (across many players, one round): (1.5 + 0.6) / 2 = **1.05**
- **Time average** factor (one player, across many rounds): **0.949**

They differ, so this process is **non-ergodic**: the crowd's figure does not describe one life.

#### Third observation: the swing causes the gap

Every bet below has the **same average factor, 1.05**. Only the size of the swing changes.

| Win / loss | Win factor × loss factor | Per-round factor | Gap below 1.05 | Typical path |
| --- | --- | --- | --- | --- |
| +5% / +5% | 1.1025 | 1.050 | 0.000 | grows |
| +25% / −15% | 1.0625 | 1.031 | 0.019 | grows |
| +50% / −40% | 0.90 | 0.949 | 0.101 | shrinks |
| +70% / −60% | 0.68 | 0.825 | 0.225 | shrinks |

**Volatility drag** is that gap: how far the per-round factor falls below the average factor because results swing. ("Volatility" means how widely results swing.)

#### The invariant

For two equally likely outcomes, write the factors as $m + s$ and $m - s$, where $m$ is the average factor and $s$ is the swing on each side. Then:

$$
(m+s)(m-s) = m^2 - s^2
$$

So the per-round factor is $\sqrt{m^2 - s^2}$. For our bet, $\sqrt{1.05^2 - 0.45^2} = \sqrt{0.9}$.

Any swing above zero subtracts something, and a bigger swing subtracts more.

**Why, causally:** a loss shrinks the amount that the next win works on. After a 40% loss you have 0.6 of your money. Getting back requires multiplying by 1 / 0.6 ≈ 1.667, a gain of 67%. A 50% gain is not enough.

---

### Worked → Faded Practice + Misconception Repair

#### The procedure

```mermaid
flowchart TD
    A["1. Turn percentages into factors"] --> B["2. Count wins and losses in a typical cycle"]
    B --> C["3. Multiply all factors in the cycle"]
    C --> D["4. Take the root: one per round in the cycle"]
    D --> E{"5. Compare with 1"}
    E -->|"above 1"| F["Typical path grows"]
    E -->|"below 1"| G["Typical path shrinks"]
    E -->|"equal to 1"| H["Typical path holds level"]
```

#### Worked example: unequal chances

**Bet:** with probability 2/3 you gain 20%, and with probability 1/3 you lose 30%. You start with $100 and play 30 rounds.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Factors | 1.2 and 0.7 | A percentage change is a multiplier. |
| 2. Cycle | 2 wins, 1 loss | In natural frequencies, 2 of every 3 rounds are wins. |
| 3. Multiply | 1.2 × 1.2 × 0.7 = 1.008 | This is what one typical cycle does to your money. |
| 4. Root | cube root of 1.008 ≈ 1.0027 | Three rounds made the cycle, so take the third root. |
| 5. Verdict | above 1, so it grows, barely | About +0.27% per round. |

On a calculator or in Python, the cube root is `1.008 ** (1/3)`.

**Check against the average:** (1.2 + 1.2 + 0.7) / 3 ≈ 1.033.

| After 30 rounds | Calculation | Amount |
| --- | --- | --- |
| Typical path (10 cycles) | 100 × 1.008¹⁰ | about $108 |
| Mean across players | 100 × 1.0333³⁰ | about $267 |

Volatility drag does not always turn growth into loss. Here it removes most of the growth and leaves a little.

#### Faded step 1: finish the calculation

**Bet:** equally likely +40% or −30%. You play 40 rounds from $100.

- Step 1: the factors are 1.4 and 0.7.
- Step 2: the cycle is 1 win and 1 loss.
- Steps 3 to 5: **yours.** Then give the typical amount after 40 rounds and the average factor.

> [!check]- Answer & Why
>
> - Step 3: 1.4 × 0.7 = 0.98
> - Step 4: √0.98 ≈ 0.990, because the cycle has two rounds
> - Step 5: below 1, so the typical path shrinks about 1% per round
> - After 40 rounds there are 20 cycles: 100 × 0.98²⁰ ≈ **$66.76**
> - The average factor is (1.4 + 0.7) / 2 = **1.05**
>
> The average says +5% per round, while the typical player has lost a third. If you used 0.98⁴⁰, you applied the two-round factor to every single round.

#### Faded step 2: produce the code

Write this yourself before opening the answer. Complete the function so that it returns the per-round growth factor.

```python
def per_round_factor(win_factor, loss_factor, wins, losses):
    # your lines here

print(per_round_factor(1.5, 0.6, 1, 1))   # expect about 0.949
```

Then write a `for` loop that starts at 100 and applies the factors `[1.5, 0.6, 0.6, 1.5]` one at a time. Predict the result before you run it.

> [!check]- Answer & Why
>
> 
>
```python
def per_round_factor(win_factor, loss_factor, wins, losses):
    total = win_factor ** wins * loss_factor ** losses
    return total ** (1 / (wins + losses))

print(per_round_factor(1.5, 0.6, 1, 1))

wealth = 100
for factor in [1.5, 0.6, 0.6, 1.5]:
    wealth = wealth * factor
print(wealth)
```
>
> - `**` handles both the repeated multiplication and the root.
> - The parentheses in `1 / (wins + losses)` matter. The root must cover **all** rounds in the cycle.
> - The loop gives 81 (perhaps with tiny rounding digits), which is 100 × 0.9 × 0.9. Shuffle the list and it stays 81.

#### Misconception repair

> [!warning] "A positive average return guarantees long-run growth"  
> **What is true in it:** the mean across many players really does grow. In the +50% / −40% bet, the mean after 100 rounds is about $13,000.
>
> **Where it breaks:** you are one player, and your rounds multiply one another. The same bet leaves the median player with about $0.52. Only about 14 players in 100 finish ahead at all.
>
> **Repair rule:** do not **add** the returns and divide. **Multiply** the factors over a typical cycle, take the root, and compare with 1.

#### Where the rule stops

Order stops being irrelevant if you withdraw a fixed amount. Take out $20 after each of two rounds:

| Order | Round 1, then withdraw | Round 2, then withdraw | End |
| --- | --- | --- | --- |
| Win, loss | 150 − 20 = 130 | 78 − 20 = 58 | $58 |
| Loss, win | 60 − 20 = 40 | 60 − 20 = 40 | $40 |

An early loss hurts more here, because the withdrawal then takes a larger share of what is left.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "Wins and losses are equally likely, and the win (+50%) is bigger than the loss (−40%). Play long enough and you must come out ahead." Explain the error in three sentences, using a starting amount of $100.

> [!check]- Answer & Why  
> A sound answer: "The loss applies to your whole amount, including what you just won, so $100 goes to $150 and then to $90. In the other order it goes to $60 and then to $90. Each typical win-loss pair therefore multiplies your money by 0.9, so repeating it shrinks you."
>
> **Why this works:** it names the mechanism (each change acts on a new base). Saying only "averages are misleading" names no cause.

> [!question] 2. New case: the memo  
> A trading cooperative puts **all** its capital into each season's purchase. The memo reads: "Three seasons in four we gain 30%. One season in four we lose 60%. The average return is positive, so reinvesting everything will grow the cooperative." Assume these chances are well founded.
>
> Calculate the average factor and the per-round factor. Give the typical result of $100 after 20 seasons, and write your verdict in one sentence.

> [!check]- Answer & Why
>
> - Average factor: (3 × 1.3 + 0.4) / 4 = **1.075**, or +7.5%
> - Typical cycle: 1.3³ × 0.4 = **0.8788**
> - Per-round factor: 0.8788^(1/4) ≈ **0.968**, about −3.2% per season
> - After 20 seasons (5 cycles): 100 × 0.8788⁵ ≈ **$52**
> - The mean across many such cooperatives: 100 × 1.075²⁰ ≈ $425
>
> **Verdict:** "The average is correct for a crowd of cooperatives, but one cooperative reinvesting everything should typically expect to shrink to about half in 20 seasons."
>
> **Why it is a trap:** winning three times in four feels safe. The count of wins does not decide the matter alone, because the size of the one loss outweighs the three gains once multiplied.

> [!question] 3. Predict without full calculation  
> Two players play the +50% / −40% bet for 10 rounds. Ana wins the first 5 and loses the last 5. Ben loses the first 5 and wins the last 5. Who ends with more, and would your answer hold if both withdrew $10 after every round?

> [!check]- Answer & Why  
> With no withdrawals they **tie**: both have 5 wins and 5 losses, so each ends with 100 × 0.9⁵ ≈ $59.
>
> With fixed withdrawals the tie is **not** guaranteed, and **Ana ends ahead**. Her early wins build a larger amount, so each early $10 takes a smaller share of it. Order is irrelevant only when every step is a multiplication.

---

### Retention Anchors

**Core primitives**

- **Per-round growth factor:** (product of all factors in a typical cycle) raised to 1 / (number of rounds).
- **Volatility drag:** average factor minus per-round factor, caused by the swing.
- **Irrelevance of order:** with pure multiplication, only the counts of wins and losses matter.

**Causal edges**

- Loss shrinks the base → the next gain works on less → recovery needs a larger percentage.
- Bigger swing at the same average → bigger drag → lower per-round factor.
- Per-round factor below 1 → the typical path shrinks, even when the mean across players grows.

**Anchor numbers**

- +50% / −40%: average **1.05**, one path **0.949**.

**Boundary conditions**

- Applies when each round multiplies your whole amount.
- Fixed withdrawals or top-ups make order matter.
- $\sqrt{m^2 - s^2}$ applies only to two equally likely outcomes. For other chances, use cycle counts.
- The typical path is not a promise. Some players still finish far ahead.

**Memo reflex:** when you read "average return", ask: *average across whom, and what happens to one player who repeats it?*

**Next:** ch05.it03, Ruin and Repeated Exposure.
