## Chapter 2 Synthesis: Counting Futures: Probability, Expected Value and the First Ruin Bet

The chapter is one chain: **count the futures, weigh them, choose, stress-test the choice, then ask whether you can survive living through it.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Sharp event: every future is a clear yes or no"] --> B["Probability: share of futures"]
    B --> C["Complement: 1 minus P(A)"]
    B --> D["Tree: multiply along a path, add across leaves"]
    S["Shared cause"] -->|"changes later branch chances"| D
    D --> E["Expected value: chance times net payoff, summed"]
    E --> F["Roll back: circles average, boxes choose"]
    F --> G["Flip point: where two options tie"]
    R["Evidence: plausible range for each input"] --> H{"Does the range cross a flip point?"}
    G --> H
    H -->|"Yes"| I["Fragile: the advice could change"]
    H -->|"No"| J["Ranking is robust to that input"]
    D --> K["Repeated all-in bets: multiply results round after round"]
    K --> L["Mean and median can move apart, and ruin can end the game"]
    I --> M{"What happens to the one who must live through it?"}
    J --> M
    L --> M
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Long-run proportion** vs **degree of belief** | The setup repeats (coin, die, many similar cases) | The event is one-off and you are weighing evidence | A guess gets treated like a measured rate |
| **Multiply** vs **add** | Events happen one after another on the same path ("A *and then* B") | Separate leaves all count as your event ("this way *or* that way") | Adding along a path can even give more than 100% |
| **Independent** vs **shared cause** | Knowing A happened does not change the chance of B | A, or something behind A, changes the chance of B | Joint failures look much rarer than they are |
| **Expected value** vs **most likely result** | Comparing options by their weighted average | Asking what one play will probably give | You expect to receive the EV, or ignore a rare large loss |
| **Circle** vs **box** | Chance decides: average the branches | You decide: keep the best branch | You average in options you would never pick |
| **Dominance** vs **higher EV** | One option is at least as good in every case and better in some, with the same chances | Each option wins in some cases | You calculate when a glance would do, or claim dominance that is not there |
| **Break-even probability** vs **flip point** | One bet against getting zero | Any two options tying, on any input | You use $L/(G+L)$ on a tree it does not fit |
| **Robust** vs **good outcome** | Judging whether the advice survives plausible input errors | Reporting what actually happened | One bad result makes you discard a sound method |
| **Separate repeated plays** vs **all-in compounding** | Stake is fresh each time, so results **add** | This result is next round's stake, so results **multiply** | A positive EV hides a shrinking typical stack |
| **Mean player** vs **median player** | Asking about total wealth shared across many | Asking about the typical person's experience | A few huge winners make the game look good for everyone |

### Interleaved Practice Set

Before calculating, say which tool each part needs.

> [!question] Practice 1: The fair and the tent  
> You are running an outdoor fair. Rain has a 30% chance. The tent supplier is late 50% of the time when it rains and 10% of the time when it is dry. You lose ₱20,000 only if it rains **and** the tent is late. Insurance costs ₱2,000 and covers that whole loss.
>
> A memo says: "Rain is 30% and lateness is 22% overall, so both happen 6.6% of the time. Skip the insurance."
>
> 1. Is the memo right?
> 2. What is the chance that at least one of rain or lateness happens?
> 3. At what joint probability would your insurance choice flip?

> [!check]- Answer & Why
>
> 1. **No.** Multiply along the path using the chance of lateness *given rain*: $0.30 \times 0.50 = 0.15$. The 22% is correct overall ($0.15 + 0.70 \times 0.10 = 0.22$), but multiplying it by 30% assumes independence. Rain affects lateness.
>    - No insurance: expected result is $0.15 \times (-20{,}000) = -3{,}000$.
>    - Insurance: the result is $-2{,}000$ for certain.
>    - **Buy the insurance.**
> 2. Use the complement. Neither happens with chance $0.70 \times 0.90 = 0.63$, so at least one happens with chance **37%**.
> 3. $20{,}000p = 2{,}000$, so $p = 10\%$. The memo's 6.6% and the correct 15% sit on **opposite sides** of the flip point, so the error changes the decision.

> [!question] Practice 2: The doubling stall  
> You start with ₱1,000. Each round, a fair coin either multiplies your stake by 1.8 or by 0.5. You must have at least ₱500 to play another round.
>
> 1. Find the mean and median wealth after two rounds if you go all-in each time.
> 2. Repeat for staking half your money each round.
> 3. A friend says, "All-in has the higher average, so it is better for me." Respond.

> [!check]- Answer & Why  
> **All-in.** The four equally likely results are ₱3,240, ₱900, ₱900 and ₱250.
>
> - Mean: **₱1,322.50**. Median: **₱900**.
> - Three of the four paths end below the start. One path in four ends below the ₱500 needed to continue.
>
> **Half stake.** A win now multiplies wealth by 1.4 and a loss by 0.75. The results are ₱1,960, ₱1,050, ₱1,050 and ₱562.50.
>
> - Mean: about **₱1,155.63**. Median: **₱1,050**.
> - One path in four ends below the start, and none falls below ₱500.
>
> **Response:** The higher mean is real, but the single ₱3,240 path props it up. You live through one path, not the average of four. Half staking gives up some mean for a better median and more safety.

> [!question] Practice 3: Three delivery plans  
> A courier picks a plan before knowing the weather. Rain has a 30% forecast, and records suggest anything from 20% to 50% is plausible.
>
| Plan | Dry | Rain |
| --- | --- | --- |
| A | ₱3,000 | ₱1,000 |
| B | ₱2,500 | ₱800 |
| C | ₱5,000 | −₱2,000 |
>
> 1. Which plan can you drop without using any probability?
> 2. Which remaining plan has the higher EV, and how solid is that advice?
> 3. You choose C and it rains. A teammate says, "The forecast said 30%, so it was wrong." Is that right?

> [!check]- Answer & Why
>
> 1. **Drop B.** A pays more in both cases, so A dominates B.
> 2. At 30% rain, A is worth ₱2,400 and C is worth ₱2,900, so **C** has the higher EV. For the flip point, set $3{,}000 - 2{,}000p = 5{,}000 - 7{,}000p$, which gives $p = 40\%$. The plausible range of 20% to 50% crosses it, so the advice is **fragile**. Better rain evidence would be worth looking for. C is also the only plan that can lose money.
> 3. **No.** A 30% forecast includes 30 futures out of 100 with rain. One rainy day does not show the number was wrong. The fair criticism, if any, is that the choice depended heavily on an uncertain input, and that was knowable *before* the rain.

> [!question] Practice 4: Test before you expand?  
> A snack seller can expand now, do nothing, or first pay ₱1,000 for a trial and then decide. Expanding gains ₱15,000 if it succeeds and loses ₱5,000 if it fails.
>
> - The trial goes well 40% of the time. After a good trial, success has an 80% chance.
> - After a bad trial, success has a 20% chance.
> - Without a trial, success has a 44% chance.
>
> 1. Roll back the tree. Which option has the highest EV?
> 2. At what trial price would the answer change?
> 3. What does EV leave out here?

> [!check]- Answer & Why
>
> 1. Work from the leaves.
>    - Good trial: expanding is worth $0.8(15{,}000) + 0.2(-5{,}000) = 11{,}000$. The box keeps **expand**.
>    - Bad trial: expanding is worth $0.2(15{,}000) + 0.8(-5{,}000) = -1{,}000$. The box keeps **stop** (0).
>    - Trial: $0.4(11{,}000) + 0.6(0) - 1{,}000 = 3{,}400$.
>    - Expand now: $0.44(15{,}000) + 0.56(-5{,}000) = 3{,}800$.
>    - **Expand now** has the highest EV.
> 2. $4{,}400 - c = 3{,}800$, so $c = 600$. The trial has the higher EV only if it costs **less than ₱600**.
> 3. How bad and how likely the losses are. Expanding now loses ₱5,000 with a 56% chance. With the trial, the worst loss is ₱6,000, but its chance is only $0.4 \times 0.2 = 8\%$. There is also a 60% chance of losing just the ₱1,000 fee. A seller who cannot absorb a large loss might reasonably pay for the trial.

### Novel Transfer Challenge

> [!question] The seaweed cooperative  
> A cooperative has 100 seaweed lines. Each season's surviving stock is what gets planted next. A calm season has a 60% chance and a storm season 40%.
>
> - **Plan Open:** plant everything. Stock is multiplied by 2.0 in a calm season and 0.2 in a storm.
> - **Plan Shelter:** each season, keep half the stock in a tank (unchanged) and plant the other half.
>
> With fewer than 15 lines, the cooperative cannot restart.
>
> 1. Which plan has the higher expected multiplier for one season?
> 2. The storm chance could plausibly be 30% to 50%. Does that change the ranking by expected value?
> 3. Ignoring the 15-line floor, how much stock does each plan have after five seasons with three calm and two stormy?
> 4. Under Open, what is the chance of ruin within two seasons if seasons are independent? What if a storm is followed by another storm 60% of the time?
> 5. What would you recommend, and what would you write in the memo?

> [!check]- Answer & Why
>
> 1. **Open.** Its expected multiplier is $0.6(2.0) + 0.4(0.2) = 1.28$. Shelter multiplies by 1.5 (calm) or 0.6 (storm), for $0.6(1.5) + 0.4(0.6) = 1.14$.
> 2. **No.** Set $2 - 1.8p = 1.5 - 0.9p$, which gives $p \approx 55.6\%$. The flip point lies outside the plausible range, so Open's higher average is robust to this input.
> 3. This is the typical (median) path.
>    - Open: $100 \times 2^3 \times 0.2^2 = 32$ lines.
>    - Shelter: $100 \times 1.5^3 \times 0.6^2 \approx 122$ lines.
>
>    The typical Open cooperative **shrinks** even though the average one grows. With the floor in place it can be worse: if both storms come first, stock falls to 4 lines and the calm seasons never get used.
> 4. Two storms in a row leave 4 lines.
>    - Independent: $0.4 \times 0.4 = 16\%$.
>    - Linked storms: $0.4 \times 0.6 = 24\%$.
>
>    Shelter keeps 36 lines after two storms, so its two-season ruin chance is zero.
> 5. **A defensible recommendation is Shelter**, assuming the cooperative's priority is to stay in business. The memo might say:
>    - "Open has the higher average, and that ranking holds for storm chances of 30% to 50%."
>    - "That average does not describe our likely path. We are one cooperative, and ruin cannot be undone."
>    - "Check whether storm seasons cluster."
>    - "Shelter is safer, not risk-free: four storms in a row would still leave only about 13 lines."
>
> **The lesson that ties the chapter together:** a ranking can be robust to a wrong probability and still be a poor choice for someone who has to survive each round. Check both.
