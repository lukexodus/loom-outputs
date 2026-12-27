## Due for a Win? Streaks and Small Samples

### Advance Organizer

You are in the chapter on **shortcuts for judging how likely something is**. You have seen people judge likelihood by how easily examples come to mind, or by how well something matches a picture in their head. This unit applies the matching shortcut to **runs of luck** and **small piles of data**.

Two refreshers:

- **Chance and expected value:** probability is the share of times something happens in the long run, and expected value is the average result per try.
- **Sample size:** results from a few cases swing more than results from many, so a repeated result deserves more trust than a single one.

The problem this unit solves is how to tell whether a streak or a standout result says anything about what comes next.

> [!question] Entry Prediction  
> A large hospital has about 45 births a day, and a small one has about 15. Roughly half of all babies are boys. For one year, each hospital counts the days on which **more than 60%** of the babies born were boys.
>
> Which hospital records more such days: the large one, the small one, or about the same? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **The small hospital**, with more than twice as many such days.
>
| Hospital | "More than 60% boys" means | Chance on any one day | Average days per year |
| --- | --- | --- | --- |
| Small (15 births) | at least 10 boys | about 15% | about 55 |
| Large (45 births) | at least 28 boys | about 7% | about 25 |
>
> When Kahneman and Tversky (1972) asked 95 students this question, 53 said "about the same," and only 21 chose the small hospital. Both hospitals share the same 50% long-run share, which makes them *feel* alike. The number of births decides how far a single day can easily stray from it.

### Intuition to Formalism

#### Step 1: Concrete

Shrink the hospitals. How often is **every** baby born that day a boy, treating each birth as a 50-50 chance?

- With 2 births, there are 4 equally likely orders (BB, BG, GB, GG). One is all boys: **1 in 4**.
- With 6 births, there are 64 equally likely orders. One is all boys: **1 in 64**.

An all-boy day needs every birth to fall the same way. Each extra birth is one more chance to break the pattern.

#### Step 2: Picture it as a table

Now follow one fair coin that happens to start with 10 heads in a row. Suppose the flips *after* that split evenly, as they do on average.

| Total flips | Heads | Share of heads | Heads above an even split |
| --- | --- | --- | --- |
| 10 | 10 | 100% | 5 |
| 100 | 10 + 45 = 55 | 55% | 5 |
| 1,000 | 10 + 495 = 505 | 50.5% | 5 |
| 10,000 | 10 + 4,995 = 5,005 | 50.05% | 5 |

The share slides toward 50% even though **no extra tails ever arrive**. The early run is not cancelled. It is *swamped* by the flips that follow.

#### Step 3: Name the rules

- **Law-of-small-numbers belief:** expecting a small sample to mirror the long-run share almost as closely as a large one does. The name is a joke, because only large samples can be relied on to settle near that share.
- **Gambler's fallacy:** believing that after a run of one result, the opposite result has become more likely, in a process where past results change nothing.
- **Independence check:** asking whether earlier results can change the chances of the next one. If they cannot, the results are *independent*.

In symbols, independence means:

$$
P(\text{next} \mid \text{past}) = P(\text{next})
$$

Read $P$ as "the chance of" and the bar $\mid$ as "given that." The chance of the next result, given everything that already happened, is the same as before.

### First-Principles Mechanism & Misconceptions

#### Why the pull is so strong

Which of these six-flip sequences is more likely: **HHHHHH** or **HTTHTH**? Each has the same chance, 1 in 64. The second merely *looks* more like what we picture as random.

This is the representativeness heuristic at work, through question substitution. The hard question is "What is the chance of heads next?" The easier one that replaces it is "Which result would make this run look more normal?" After HHHHH, tails makes the picture look better, so tails *feels* likelier. The coin has no access to your picture. Nothing about its shape or the toss has changed.

Casino roulette records show bets shifting against a color after long runs of it (Croson and Sundali, 2005). Real money at stake did not remove the pattern.

#### The independence check

Note the middle branch. If you do not know a coin is fair, 20 heads in a row (less than a 1 in 1,000,000 chance for a fair coin) is a reason to suspect the coin. That points toward *more* heads, not toward tails.

#### Worked example

*A friend at a roulette table says, "Five reds in a row. Black is due."*

1. **State the claim.** The chance of black is now higher than usual. *Why:* a claim has to be specific before it can be checked.
2. **Look for carry-over.** The wheel keeps all its pockets, and the ball does not record where it landed. *Why:* a past result needs some route to affect the next spin.
3. **Give the chance.** On a wheel with 18 black pockets out of 37, black is $18/37$, about 49%, the same as before the streak. *Why:* no route means no change.
4. **Say what would change the answer.** Evidence of a tilted or damaged wheel. *Why:* that would concern the wheel's fairness, and a tilt toward red would not make black "due."

#### When the process does have memory

<!-- tapestry-visual:start id=ch04.it04.v1 -->
![Side-by-side comparison of an unchanged coin and a raffle jar whose removed losing tickets leave a higher share of winners.](Attachments/ch04_it04_v1.jpg)
*A coin keeps both sides. A jar loses what has been drawn.*
<!-- tapestry-visual:end id=ch04.it04.v1 -->

A raffle jar holds 10 tickets, 2 of them winners, so the first draw wins with chance $2/10 = 20\%$. Six losing tickets are drawn and **thrown away**. Now 2 winners sit among 4 tickets, a 50% chance. Here **losing tickets removed** really does mean **next draw improved**. Put each ticket back after drawing, and the chance stays at 20%.

#### Misconception 1: "After several heads, tails is due"

> [!question] Predict  
> A fair coin lands heads 8 times. You then flip it 1,000 more times. Should you expect about 492 heads and 508 tails, to even things out?

> [!check]- Answer & Why  
> **No.** Expect about 500 and 500.
>
> **Refute:** making up the gap would require the coin to favor tails, and nothing has altered it.
>
> **Repair:** the total would be about 508 heads in 1,008 flips, or 50.4%. The share returns toward half by **dilution**, not by payback.

#### Misconception 2: "Every streak is pure illusion"

> [!question] Predict  
> Since coin streaks carry no information, must a basketball player's run of made shots also carry none?

> [!check]- Answer & Why  
> **No.** A player is not a coin. Confidence, fatigue, shot choice and defense give past and present performance possible routes to connect.
>
> **Refute:** Gilovich, Vallone and Tversky (1985) reported no reliable "hot hand" (a raised chance of scoring after several makes). Miller and Sanjurjo (2018) showed that the calculation used on short shooting records leaned *against* finding one. After correcting it, they found evidence of streak shooting, including in the 1985 controlled shooting data.
>
> **Repair:** run the independence check. Where carry-over is possible, it is a question for data. How large the effect is varies by setting, and it may be much smaller than it feels.

#### Boundary: knowing the name is not the check

Saying "that's the gambler's fallacy" does not tell you whether this process has memory. In the raffle jar, using the label would be wrong. `[Inference]` Naming a bias is unlikely to protect you much by itself. Writing down how the next result is produced gives you something to test.

### Contrasting Cases

| Case | Can the past change the next try? | Sound reading |
| --- | --- | --- |
| Lottery number that won yesterday, fresh fair draw today | No | It is as likely as before. In Maryland's daily numbers game, players nonetheless bet much less on recent winners (Clotfelter and Cook, 1993). |
| Card deck, aces dealt and set aside | Yes, by removal | The chance of another ace has fallen. |
| Archer after six good shots | Possibly, through skill and conditions | Check records. Do not assume either way. |
| **Non-example:** a café rated 5.0 from 3 reviews beside one rated 4.6 from 900 | No streak or "due" claim involved | This is a sample-size problem. Three reviews can easily land far from what many would show. |

The last row is not the gambler's fallacy. Trusting the 5.0 as firmly as the 4.6 is the **law-of-small-numbers belief**. That belief also feeds the gambler's fallacy, by expecting even a short run of flips to look balanced.

#### Your turn: a partly worked case

> [!question] Faded Example  
> A phone game sells random prize draws. Its rules say each draw has a 2% chance of a rare item, **but the 50th draw is guaranteed to give one if the first 49 did not**. A player has failed 49 times and says, "I'm due."
>
> Step 1 (done): the claim is that the next draw is more likely than usual to pay out.
>
> Step 2: is there carry-over, and through what?  
> Step 3: is the player right? Would the same reasoning work after only 20 failures?

> [!check]- Answer & Why  
> **Step 2:** yes. The designer built memory into the game through a counting rule.
>
> **Step 3:** after 49 failures the player is right, because the next draw is certain under the stated rules. After 20 failures, the stated chance for the next draw is still 2%. The guarantee is closer, but it has not raised this draw's chance. The answer comes from the process, not from how long the losing run feels.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why the share of heads can return toward 50% even though tails never becomes more likely.

> [!check]- Answer & Why  
> Later flips still split about evenly, and they make up a growing part of the total. The early surplus becomes a tiny fraction of a large count. This is dilution. No force pushes the coin to repay the surplus.

> [!question] 2. Discrimination  
> In which case is "a different result is now more likely" justified?  
> A. A fair roulette wheel has shown red 7 times.  
> B. A box held 12 chocolates, 3 of them caramel. Six non-caramels have been eaten, and you pick the next one at random.  
> C. A player has made 6 free throws in a row, and someone says a miss is due.

> [!check]- Answer & Why  
> **B.** Removal changes what is left: the caramel chance rises from $3/12 = 25\%$ to $3/6 = 50\%$.
>
> In A there is no carry-over. In C there might be, but any link would need evidence. A string of makes gives no automatic reason for a miss, and if the player is "hot," the link would run the other way.

> [!question] 3. Novel transfer  
> A shopping app offers a $1 spin with an independent 5\% chance of a $10 voucher. After 9 losses it shows: "So close! Don't waste those 9 spins. Your win is coming." Diagnose the message and rewrite it honestly.

> [!check]- Answer & Why
>
> - **Gambler's fallacy:** "Your win is coming" suggests the losses raised the chance. Independent spins stay at 5%.
> - **Sunk cost:** "Don't waste those 9 spins" treats money already gone as a reason to spend more.
> - **Expected value:** each spin returns $0.05 \times 10 = 0.50$ dollars of voucher on average for $1 paid, an average loss of $0.50.
>
> **Honest version:** "Each spin has a 5% chance of a $10 voucher. Earlier spins do not change it."
>
> Whether this exact message increases spending is a separate question. Testing it would take random assignment to the two messages.

> [!question] 4. Spiral link: signal or noise  
> A chain ranks 200 shops by this week's share of five-star ratings. Most of the top 10 shops received very few ratings. A manager wants every shop to copy their methods. What do you predict about the **bottom** 10, and what would you check?

> [!check]- Answer & Why  
> Expect many low-rating-count shops at the **bottom** too, because small samples produce extremes in both directions. This assumes the shops do not differ much in ways tied to their size.
>
> Check whether the same shops stay on top over several more weeks, and compare shops using larger rating totals. A lead that repeats is more likely to reflect a real difference. Even then, small shops may differ in other ways (confounds), so copying a method is not yet shown to work.

### Retention Anchors

**Primitives**

- **Law-of-small-numbers belief:** expecting small samples to behave like large ones.
- **Gambler's fallacy:** expecting an independent process to repay a run.
- **Independence check:** "Can what happened change what happens next, and how?"

**Causal edges**

- Fewer cases → extreme shares occur more often.
- "Looks random" replaces "how likely" → the opposite result feels due.
- More later results → the early run is diluted.
- Removal, skill, fatigue or design rules → past and next results *may* be linked.

**Refuted**

- "Tails is due." A fair coin does not compensate.
- "All streaks are illusions." Some processes have carry-over, so check.
- "I know the bias, so I'm safe." A label does not replace examining the process.

**One line to carry:** before reading meaning into a streak, ask **how many cases** there are and **whether the process has memory**.
