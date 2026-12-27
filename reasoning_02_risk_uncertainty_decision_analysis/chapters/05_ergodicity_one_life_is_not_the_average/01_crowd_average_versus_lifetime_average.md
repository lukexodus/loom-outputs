## Crowd Average Versus Lifetime Average

### Advance Organizer

You can already compute an expected value. This unit asks a question that the number alone does not answer: **average over whom?**

| You have | This unit adds | Coming next |
| --- | --- | --- |
| Mean, median, expected value, the ruin bet | Two different directions of averaging, and when they agree | How money grows along one path |

**Refresher:** in *The Ruin Bet*, a bet had a great average while most of the individual players shrank.

The problem this solves: a memo says "this strategy returns 5% on average." That may be true across many separate people and still badly describe the one person or company that has to live through it repeatedly.

> [!question] Entry Prediction  
> Ana starts with $100. A fair coin is flipped. **Heads** raises her money by 50%. **Tails** cuts it by 40%. All her money rides on every flip.
>
> If 1,000 people each play **once**, their average ends at $105.
>
> Ana now plays **100 rounds** alone. Which result is most likely?
>
> - A. About $13,000
> - B. About $100
> - C. Under $1
>
> Write down your choice and your confidence (for example, 70%) before opening the answer.

> [!check]- Answer & Why  
> **C.** The chance of ending under $1 is about 54 in 100. The chance of ending with even $100 or more is only about 14 in 100.
>
> The figure in A is real: it is the average money across a huge crowd after 100 rounds ($100 \times 1.05^{100} \approx 13{,}150$). A small number of very lucky players hold enough to pull that average up.
>
> If you chose A or B with high confidence, record that gap. Feeling sure did not make the answer right.

### Intuition to Formalism (Concreteness Fading)

#### Two ways to collect many flips

You can gather many results from this game in two ways.

- **Many copies, one round:** line up many copies of Ana and let each flip once. Then **average across people**.
- **One person, many rounds:** let a single Ana flip again and again. Then **average along time**.

In the second case the **pile carries forward**: whatever one flip leaves is what the next flip acts on.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![On the left, a row of copies of one person flip coins simultaneously and end with taller or shorter coin piles, bracketed together. On the right, the same person alone flips repeatedly along a path, the coin pile changing at each step and generally shrinking.](Attachments/ch05_it01_v1.jpg)
*Across people at one moment, or along one person's life: two different averages.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

#### Worked example 1: the crowd

Take 1,000 copies of Ana, each with $100, each flipping once.

| Step | Calculation | Why this step |
| --- | --- | --- |
| Split the crowd | 500 heads, 500 tails | A fair coin gives about half of each in a large crowd |
| Heads group | $500 \times 150 = 75{,}000$ | Each winner's $100 was multiplied by 1.5 |
| Tails group | $500 \times 60 = 30{,}000$ | Each loser's $100 was multiplied by 0.6 |
| Average | $(75{,}000 + 30{,}000) / 1{,}000 = 105$ | Share the total equally over all people |

The average dollar change is **+$5** in that round. This matches the expected value.

#### Worked example 2: one life

Now follow one Ana for 10 rounds. A fair coin's long-run proportion of heads is one half, so we pick a path with 5 heads and 5 tails. We alternate them to keep the arithmetic easy to follow. Real flips would come in irregular streaks.

| Round | Flip | Money before | Money after |
| --- | --- | --- | --- |
| 1 | Heads | $100.00 | $150.00 |
| 2 | Tails | $150.00 | $90.00 |
| 3 | Heads | $90.00 | $135.00 |
| 4 | Tails | $135.00 | $81.00 |
| 5 | Heads | $81.00 | $121.50 |
| 6 | Tails | $121.50 | $72.90 |
| 7 | Heads | $72.90 | $109.35 |
| 8 | Tails | $109.35 | $65.61 |
| 9 | Heads | $65.61 | $98.42 |
| 10 | Tails | $98.42 | $59.05 |

Her average dollar change per round is the total change divided by the number of rounds:

$$
\frac{59.05 - 100}{10} \approx -4.10
$$

The crowd's average change was **+$5**. Ana's own average change is **−$4.10**. They do not even have the same sign.

On longer paths, Ana's figure creeps toward zero because she has little left to lose. It does not climb toward +$5.

#### Picture it: two rounds as a tree

```mermaid
flowchart LR
    S["Start $100"] -->|"Heads 0.5"| H["$150"]
    S -->|"Tails 0.5"| T["$60"]
    H -->|"Heads 0.5"| HH["$225"]
    H -->|"Tails 0.5"| HT["$90"]
    T -->|"Heads 0.5"| TH["$90"]
    T -->|"Tails 0.5"| TT["$36"]
```

Each of the four paths has chance $0.5 \times 0.5 = 0.25$.

- **Mean of the four endings:** $(225 + 90 + 90 + 36)/4 = 110.25$
- **Median:** $90
- **Paths ending below the start:** 3 out of 4

The one large ending, $225, lifts the mean above what most paths receive.

#### The abstract rule

An **ensemble** is a large group of copies facing the same situation. The **ensemble average** is taken across that group at the same point in the game:

$$
\text{ensemble average} = \frac{\text{sum of the quantity over all players}}{\text{number of players}}
$$

The **time average** is taken for one player, over a long run of rounds:

$$
\text{time average} = \frac{\text{sum of the quantity over all of one player's rounds}}{\text{number of rounds}}
$$

A quantity is **ergodic** when, in the long run, one player's time average matches the ensemble average. It is **non-ergodic** when they differ. In Ana's game, the dollar change per round is non-ergodic.

A useful screening question:

> **Does the result of one round change what is at stake in the next?**

If yes, do not assume the crowd average describes one life. This question is a warning light, not a proof either way.

#### Faded example: your turn

> [!question] Fill the blanks  
> Start with $100, all of it riding each round. Heads raises money 20%. Tails cuts it 20%. The coin is fair.
>
> 1. Crowd, one round: $(\_\_ + \_\_)/2 = \_\_$
> 2. One life, heads then tails: $100 \times __ \times __ = __$
> 3. One life, 10 rounds, alternating: money $= \_\_$
> 4. Does the crowd average describe this life?

> [!check]- Answer & Why
>
> 1. $(120 + 80)/2 = 100$. Across the crowd, the average change is zero.
> 2. $100 \times 1.2 \times 0.8 = 96$. The 20% loss is taken from $120, so it removes $24, more than the $20 gained.
> 3. Five such pairs: $100 \times 0.96^5 \approx 81.54$, an average change of about −$1.85 per round.
> 4. No. The crowd average stays flat while this life shrinks. A "fair on average" game can still wear down one repeated player.

### First-Principles Mechanism & Misconceptions

#### Why the two averages separate

In the crowd, the gain and the loss happen to **different people**, and each is measured on a fresh $100. A $50 gain and a $40 loss net to +$10 across two people.

In one life, they happen to the **same pile, one after the other**. After winning, Ana has $150, so the 40\% loss now takes $60. That is more than the $50 she won.

Money also does not move between the copies. Another player's $225 raises the crowd average but pays none of Ana's bills.

#### Misconception check

> [!question] Predict, then test  
> A colleague says: "The expected value is +5% per round. Expected value is a long-run average, so if I keep playing, my money will grow about 5% a round."
>
> Where exactly does this argument break?

> [!check]- Refute and Repair  
> **Refute:** Ana's path had heads half the time, exactly the long-run proportion, and her money still fell from $100 to $59.05.
>
> **Repair:** The expected value correctly describes the average over many separate players. When you learned it through repeated plays, what made one player's long run match it was that every play had the **same stakes**. Here the dollar stakes change with each result, so that link is gone.
>
> A safer sentence: "Across many separate players the average rises 5% a round. What happens to one player who keeps everything riding needs its own calculation."

#### Boundary conditions

- **Ergodic is about a quantity, not a whole game.** On Ana's path, the share of heads is one half, the same as across a crowd. Her percentage figures also average +5%, since $(5 \times 50 - 5 \times 40)/10 = 5$. Her money still fell. Ask which quantity the memo is averaging.
- **Ergodic does not mean good.** A repeated flat bet that loses on average can be ergodic. The crowd and the individual then agree that it loses.
- **Non-ergodic does not mean you lose.** It means the crowd average cannot be assumed to describe one life. Case C below still grows.
- **Short runs are noisy.** Even when a quantity is ergodic, 10 rounds can land far from the average. The match is a long-run statement.

### Contrasting Cases

- **A, all-in weak:** heads multiplies money by 1.5, tails by 0.6. Start $100.
- **B, flat stake (the non-example):** heads pays $50, tails costs $40, whatever you hold. Start $100,000, so 10 rounds cannot force you out.
- **C, all-in strong:** heads multiplies money by 2, tails by 0.8. Start $100.

Each "one life" below has 5 heads and 5 tails, alternating.

| After 10 rounds | A | B | C |
| --- | --- | --- | --- |
| Crowd average money | $162.89 | $100,050 | $2,892.55 |
| One life's money | $59.05 | $100,050 | $1,048.58 |
| Change per round, crowd average | +$6.29 | +$5.00 | +$279.26 |
| Change per round, one life | −$4.10 | +$5.00 | +$94.86 |
| Dollar change ergodic? | No | Yes | No |

**What separates them:** A and B have the same first-round expected gain of +$5 on a $100 bet. They differ in whether past results resize the next bet. C shows that a life can grow and still fall far short of the crowd average.

In B, the table illustrates the match with one balanced path. The general reason is that every round offers the same dollar bet, so over a long run the share of heads and tails settles the average change near +$5.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a crowd can average a gain while a single all-in player loses money.

> [!check]- Answer & Why  
> In the crowd, wins and losses fall on different people, each starting from the same amount, and a few large winners raise the average. In one life, each result acts on what the previous result left, so a loss after a win is taken from a bigger pile. The crowd's gains are never transferred to the individual.
>
> A complete answer mentions both **different people versus the same pile** and **results carrying forward**.

> [!question] 2. Discrimination  
> Ergodic or not, for the quantity named?
>
> - (a) A player with large savings pays the same $10 to roll a die each day, with fixed prizes. Quantity: dollar change per day.
> - (b) A founder puts the company's entire value into each new product launch, which multiplies that value up or down. Quantity: change in company value.
> - (c) A fair coin is flipped repeatedly. Quantity: share of heads.

> [!check]- Answer & Why
>
> - (a) **Ergodic.** Every day offers the same stakes, and large savings keep the player from being forced out over an ordinary run. An extremely long losing run would break that condition.
> - (b) **Non-ergodic.** Each launch acts on the value left by earlier launches. Averaging many founders who launch once does not describe one founder who keeps going.
> - (c) **Ergodic.** The long-run share for one coin matches the share across many coins flipped once.

> [!question] 3. Novel transfer: judge the memo  
> "Each year we commit the client's whole account. It gains 80% or loses 60%, with equal chance. The average return is +10% a year, so over ten years a client should expect about 2.6 times their money."
>
> Evaluate the claim using a starting account of $100.

> [!check]- Answer & Why  
> **The average is right, but the conclusion about a client is wrong.**
>
> - Crowd, one year: $(180 + 40)/2 = 110$, which is +10%.
> - Crowd, ten years: $100 \times 1.1^{10} \approx 259$, the "2.6 times".
> - One client, one gain then one loss: $100 \times 1.8 \times 0.4 = 72$.
> - One client, five such pairs: $100 \times 0.72^5 \approx 19.35$.
>
> Counting all 1,024 equally likely ten-year paths, about 83 in 100 end below $100. The memo averages across many clients and then promises the result to one. Ask it to report what typically happens to a single account over the full ten years, including the median ending.

> [!question] 4. Spiral link: mean and median  
> In Case C, the four two-round endings are $400, $160, $160 and $64. Find the mean and median. Which one is the ensemble average? Is the median the same thing as a time average?

> [!check]- Answer & Why  
> Mean: $784/4 = 196$. Median: $160.
>
> The **mean is the ensemble average**, because it adds across all players at the same point and divides by their number.
>
> The median is **not** a time average. It still describes a crowd at one moment, namely its middle member. A time average follows one player across many rounds. Here the median is a useful hint that the mean sits above what most players get.

### Retention Anchors

**Primitives**

- **Ensemble average:** across many players, at the same point.
- **Time average:** one player, across many rounds.
- **Ergodic:** the two match in the long run, for a stated quantity. **Non-ergodic:** they differ.

**Causal edges**

- Results resize the next stake → one life can separate from the crowd average.
- Same stakes every round, with no forced exit → one player's long-run dollar change matches the expected value.
- A few very large endings → the crowd mean can rise while most players fall.

**Refuted**

- ~~"The population average is what one person will get over time."~~ Check whether the two averages match before using one for the other.

**Memo question:** *Average over whom, of what quantity, and does this decision-maker live the crowd or one path?*
