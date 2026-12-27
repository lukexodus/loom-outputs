## Chance and Expected Value From a Tally

### Advance Organizer

**Goal:** Work out what a chance-based deal pays *on average*, and compare that with an amount you get for certain.

**Refresher:** In *Counting People*, a proportion was a count divided by the group it came from (its denominator), and a natural-frequency tree split an imagined group into whole-number branches. Here you split imagined **plays** instead of people.

**When to use this:** A promo, raffle or viral post offers an amount that depends on **chance** (you cannot tell in advance which result you will get), and you know how often each result happens.

Two plain terms:

- A **sure amount** is what you get for certain, such as "₱30 off."
- A **gamble** is a deal where what you get depends on chance, such as "spin for ₱120 off."

> [!question] Entry Prediction  
> A checkout app offers one of two deals:
>
> - **Deal A:** ₱30 off for certain.
> - **Deal B:** Spin a wheel with 4 equal slices. One slice gives ₱120 off. The other three give nothing.
>
> A shopper says, "1 in 4 of ₱120 is ₱30, so if I spin, I should expect to get ₱30." What can the shopper actually get on the next spin?

> [!check]- Answer & Why  
> Either **₱120 or ₱0**. No slice pays ₱30.
>
> The ₱30 is a real and useful number, but it describes an **average across many spins**. It does not describe the next one.

### Conceptual Why + Worked Example

#### Step 1: Probability is a long-run share

The **probability** of a result is the share of plays that give that result when the same play is repeated a very large number of times.

"The probability of winning is 1 in 4" means that over a very long run, about 1 of every 4 spins wins. Here is an invented record to show the idea:

| Spins so far | Wins so far | Share of wins (wins ÷ spins) |
| --- | --- | --- |
| 4 | 0 | 0% |
| 40 | 13 | 32.5% |
| 400 | 96 | 24% |
| 4,000 | 1,012 | 25.3% |

Four spins gave no wins at all, and that does not show the wheel is broken. "1 in 4" never promised one win in every group of four. It describes where the share tends to settle as spins pile up.

#### Step 2: Imagine 300 plays and tally them

To put a single number on Deal B, imagine 300 spins in which each result shows up in exactly its long-run share. This is a **bookkeeping picture**, not a forecast that 300 real spins will give exactly 75 wins.


```mermaid
flowchart TD
    A["300 imagined spins"] -->|"1 in 4 win"| B["75 spins pay ₱120 each"]
    A -->|"3 in 4 do not"| C["225 spins pay ₱0 each"]
    B --> D["75 × 120 = ₱9,000"]
    C --> E["225 × 0 = ₱0"]
    D --> F["₱9,000 total ÷ 300 spins = ₱30 per spin"]
    E --> F
```

| Action | Calculation | Why this step works |
| --- | --- | --- |
| Choose a number of plays | 300 | It splits evenly into 4, so there are no fractions of a spin. |
| Count each result | 300 ÷ 4 = 75 wins; 300 − 75 = 225 others | Each result gets its long-run share. |
| Total the winnings | (75 × 120) + (225 × 0) = 9,000 | This is all the money paid across the whole tally. |
| Divide by **all** plays | 9,000 ÷ 300 = 30 | Spins that paid nothing still happened, so they belong in the denominator. |
| Compare | ₱30 average and ₱30 sure | The two deals are **equal on average**. |

#### Step 3: Name what you built

The **expected value** is the average amount per play over the long run:

$$
\text{expected value} = \frac{\text{total winnings across the imagined plays}}{\text{number of imagined plays}}
$$

"Expected" is a misleading word here. It means **average per try**, not "what you should expect to see next."

Why is 300 allowed? With 600 spins, the wins double and so does the number of spins, so the average stays ₱30. Any convenient number that keeps the shares exact gives the same answer.

#### Contrast: A bigger prize with a smaller average

Now compare **₱40 off for certain** with a **1 in 10 chance of ₱300 off** (otherwise nothing).

- Wins in 300 plays: 300 ÷ 10 = 30
- Total winnings: 30 × ₱300 = ₱9,000
- Average: ₱9,000 ÷ 300 = **₱30 per play**

The advertised ₱300 is far larger than ₱40, yet the gamble pays ₱10 **less** per play on average. The headline shows the size of the prize. The tally also counts how rarely it is paid.

### Faded Example

> [!question] Fill the Missing Steps  
> A loyalty app offers **₱25 off for certain**, or a scratch card with a **1 in 5 chance of ₱100 off** (otherwise nothing).
>
> 1. Imagine 300 cards.
> 2. Winning cards: 300 ÷ ____ = ____
> 3. Cards that pay nothing: 300 − ____ = ____
> 4. Total winnings: (____ × ₱100) + (____ × ₱0) = ____
> 5. Average per card: ____ ÷ ____ = ____
> 6. Compared with the sure ₱25, the card is (higher / equal / lower) on average by ____.

> [!check]- Answer & Why
>
> 1. 300 imagined cards.
> 2. 300 ÷ **5** = **60** winners, because 1 of every 5 wins in the long run.
> 3. 300 − **60** = **240** cards pay nothing.
> 4. (**60** × ₱100) + (**240** × ₱0) = **₱6,000**.
> 5. **₱6,000** ÷ **300** = **₱20**. Divide by all 300 cards. Dividing by the 60 winners gives back ₱100, which is only the prize.
> 6. The card is **lower** by **₱5** on average.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| You play only once | The average is read as your result. | List the possible results separately from the average. |
| The post says "a chance to win" but gives no share | There is nothing to tally. | Say the expected value cannot be worked out. Do not invent the share. |
| The share changes between plays, such as when prizes run out | One fixed share no longer describes every play. | Use the tally only while the stated shares hold. |
| A "₱120 voucher" requires a ₱1,000 purchase | The printed value is treated like ₱120 cash. | State the condition. Do not treat the two as equal without accounting for it. |
| Some results are left out | The counts do not add up to all the plays. | Make every branch, including "nothing," add to 300. |

#### What the number cannot tell you

**It does not say which deal to take.** Two deals can be equal on average and still differ for a particular person. If you need ₱30 for your fare today, "₱30 for certain" and "₱120 or nothing" do not serve you equally well.

**It does not say what people will do, or why.** Suppose, in an invented case, 70 of 100 shoppers choose the spin. That is observed behavior. Excitement about ₱120 is one candidate mechanism. Misreading the odds is a rival explanation. The expected value alone cannot separate them.

**It may not remove the pull of a big prize.** You can calculate ₱30 and still feel drawn to ₱120. The calculation checks the money; it does not promise to change the feeling.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> An e-wallet offers **₱30 cashback for certain**, or a game with a **1 in 6 chance of ₱210 cashback** (otherwise nothing).
>
> Using 300 imagined plays, find the game's expected value and compare the two deals. Then state what you could receive on your next play of the game.

> [!check]- Answer & Why
>
> - Wins: 300 ÷ 6 = 50
> - Total: 50 × ₱210 = ₱10,500
> - Average: ₱10,500 ÷ 300 = **₱35 per play**
>
> The game is **₱5 higher on average** than the sure ₱30. On your next play you get **₱210 or ₱0**, not ₱35.
>
> A higher average does not by itself mean you should play. It tells you only how the two compare per try in the long run.

> [!question] Transfer: The Viral Mystery Box  
> A widely shared post says, "I paid ₱15 for a mystery box and won ₱500! These boxes are so worth it."
>
> The seller's stated odds, which you may assume are accurate, are:
>
> - 1 in 100 boxes pays ₱500.
> - 1 in 10 boxes pays ₱50.
> - All other boxes pay nothing.
>
> Is the average prize more or less than the ₱15 price? What is wrong with using the post as the answer?

> [!check]- Answer & Why  
> In 300 imagined boxes:
>
| Result | Boxes | Winnings |
| --- | --- | --- |
| ₱500 | 3 | ₱1,500 |
| ₱50 | 30 | ₱1,500 |
| Nothing | 267 | ₱0 |
| **Total** | **300** | **₱3,000** |
>
> The average prize is ₱3,000 ÷ 300 = **₱10 per box**. After subtracting the ₱15 price, the buyer is **₱5 behind per box on average**.
>
> The post reports **one result**, and it is the largest one. It may well be true, but it does not show what boxes pay on average. You need every result and its share, including the boxes that paid nothing.

### Retention Anchors

**Decision triggers**

- "Chance to win," "spin," "draw" or "mystery" → ask **how often** each result happens.
- "I won, so it's worth it" → ask what **all** the tries paid.

**Invariants**

- Probability is the **long-run share** of a result.
- Expected value is the **average per try**: total winnings ÷ all plays.
- The counts across all results must add up to the number of imagined plays.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "I will get the expected value next time." | The next try gives one of the possible results. |
| "A 1 in 4 chance means one win in every four tries." | It describes the long run, not each group of four. |
| Dividing by winning plays only | Divide by all plays. |
| Comparing only the largest prize with the sure amount | Compare the average with the sure amount. |
| "Equal on average, so the deals are the same." | Their possible results can still be very different. |
