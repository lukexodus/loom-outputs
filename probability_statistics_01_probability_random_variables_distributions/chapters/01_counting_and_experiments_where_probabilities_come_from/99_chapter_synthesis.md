## Chapter 1 Synthesis: Counting and Experiments: Where Probabilities Come From

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    EXP["Random experiment"] --> DET["Choose the level of detail"]
    DET --> SS["Sample space: no gaps, no overlaps"]
    SS --> EV["Event: a set of outcomes"]

    EXP --> REP["Repeat many trials"]
    REP --> RF["Relative frequency: successes / trials"]
    RF --> LR["Tends to settle when conditions are stable and trials do not depend on the past"]

    EV --> Q{"Equal chances justified?"}
    Q -->|Yes| FT["P(E) = favorable / total"]
    Q -->|No| ALT["Do not just divide counts: use a finer outcome list or measure frequencies"]

    FT --> STG["Count in stages: trees and the product rule"]
    STG --> ORD{"Does order matter?"}
    ORD -->|Yes| PERM["Count arrangements"]
    ORD -->|No| COMB["Count selections"]

    STG --> COMP["At least one = all - none"]
    COMP --> BD["Birthday and hash collisions"]

    FT --> CHECK["Compare count with simulation"]
    LR --> CHECK
    CHECK -->|Disagree| FIX["Inspect the list, the assumption and the code"]
    CHECK -->|Agree| SUP["Support for the count, not a proof"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** Relative frequency **B:** Favorable over total | You have observed or simulated trials | You have a finite sample space with justified equal chances | Treating an observed $f_n$ as the exact probability |
| **A:** Outcome **B:** Event | You mean one complete result of a trial | You mean a set of results you care about | Assuming an event must contain exactly one outcome |
| **A:** Listing outcomes **B:** Assigning equal chances | You need to know what can happen | A symmetry explains why each listed outcome is equally likely | "There are $m$ outcomes, so each has probability $1/m$" |
| **A:** Multiply **B:** Add | Choices happen in successive stages: this **and then** that | Cases are separate, non-overlapping alternatives: this **or** that | Adding stage choices, or adding cases that overlap |
| **A:** With replacement **B:** Without replacement | The item is available again | The item is removed from the pool | Keeping the same number of choices after an item is gone |
| **A:** Ordered count **B:** Unordered count | Swapping picks changes the result | Swapping picks gives the same result | Ordered numerator over unordered denominator |
| **A:** Any-pair match **B:** Specific match | Any two values may agree | Some value must hit one chosen target | Using $N-1$ choices for every later item in an any-pair problem |
| **A:** Dilution **B:** "Repayment" (never valid) | Later trials shrink an early streak's share of $f_n$ | Never, for independent trials under stable conditions | "Tails is due" |

### Interleaved Practice Set

> [!question] Problem 1: The Overdue Win  
> A game uses two fair four-sided dice (faces 1 to 4). You win when the sum is 5.
>
> A player says: "The sums run from 2 to 8, so there are seven results and my chance is $1/7$. I have also won only 6 of 40 games, so a win is due."
>
> 1. What is the actual probability of winning?
> 2. What is wrong with "a win is due"?
> 3. Suppose the player wins exactly 100 of the next 400 games. What happens to the relative frequency?

> [!check]- Answer & Why  
> **1. Probability.** The dice give $4 \times 4 = 16$ equally likely ordered pairs. The winning event is $\{(1,4), (2,3), (3,2), (4,1)\}$.
>
> $$
> P(\text{sum is } 5) = \frac{4}{16} = \frac{1}{4}
> $$
>
> The seven sums are not equally likely because different numbers of pairs produce them.
>
> **2. No win is due.** The dice do not depend on earlier games. The next chance is still $1/4$, even though the observed frequency so far is $6/40 = 0.15$.
>
> **3. Dilution.**
>
> $$
> f_{440} = \frac{6 + 100}{40 + 400} = \frac{106}{440} \approx 0.241
> $$
>
> The frequency moves close to $0.25$ without any extra wins to compensate. The player was 4 wins below a quarter after 40 games and is still 4 below after 440. The same gap is now a much smaller share of the total.

> [!question] Problem 2: Two Jobs or One Team  
> Five students are available: Ana, Ben, Cy, Dee and Eli. Selection is random, with every allowed result equally likely.
>
> - **Plan A:** choose a presenter, then a different note-taker.
> - **Plan B:** choose two helpers with identical duties.
>
> Find the probability that Ana is involved under each plan. Then find the probability that she is the presenter under Plan A.

> [!check]- Answer & Why  
> **Plan A (order matters).** There are $5 \times 4 = 20$ assignments. Ana is presenter in 4 and note-taker in 4 others.
>
> $$
> P(\text{Ana involved}) = \frac{4 + 4}{20} = \frac{2}{5}
> $$
>
> **Plan B (order does not matter).** There are $\frac{5 \times 4}{2!} = 10$ teams, and 4 of them include Ana.
>
> $$
> P(\text{Ana involved}) = \frac{4}{10} = \frac{2}{5}
> $$
>
> **Ana as presenter.**
>
> $$
> P(\text{Ana presents}) = \frac{4}{20} = \frac{1}{5}
> $$
>
> **Why.** Plans A and B give the same answer for "involved" because every team corresponds to exactly two job assignments. Either convention works if the numerator and denominator both use it. "Ana presents" refers to a role, so the unordered team list cannot express it.

> [!question] Problem 3: The Suspicious Simulation  
> Three devices each receive an ID from 0 to 9. Each ID is chosen uniformly and independently.
>
> A script meant to estimate "at least two devices share an ID" reports a value near $0.19$ over many runs. Is the script right? Find the correct probability and suggest what the script may be doing.

> [!check]- Answer & Why  
> **Correct probability.** There are $10^3 = 1000$ equally likely assignments. With no shared ID, the choices are $10, 9, 8$.
>
> $$
> P(\text{any pair matches}) = 1 - \frac{10 \times 9 \times 8}{1000} = 1 - 0.72 = 0.28
> $$
>
> **Likely bug.** The script may only check whether device 2 or device 3 matches **device 1**. That is a specific-target question:
>
> $$
> P(\text{someone matches device 1}) = 1 - \frac{10 \times 9 \times 9}{1000} = 1 - 0.81 = 0.19
> $$
>
> It misses the case where devices 2 and 3 match each other but not device 1. A large disagreement between a count and a long simulation is a reason to inspect the list, the assumptions and the code.

> [!question] Problem 4: Three Outcomes, Three Thirds?  
> A bag holds 3 red and 2 blue marbles. You draw two without replacement, with every remaining marble equally likely at each draw.
>
> A classmate writes $S = \{\text{two red}, \text{one of each}, \text{two blue}\}$ and concludes that each has probability $1/3$.
>
> Is $S$ a valid sample space? Find the correct three probabilities.

> [!check]- Answer & Why  
> **$S$ is valid** if you only care about the colour totals: it has no gaps and no overlaps. **The equal-chance claim is wrong.**
>
> Label the five marbles so that every ordered draw is equally likely. There are $5 \times 4 = 20$ such draws.
>
| Event | Ordered draws | Probability |
| --- | --- | --- |
| Two red | $3 \times 2 = 6$ | $6/20 = 3/10$ |
| One of each | $(3 \times 2) + (2 \times 3) = 12$ | $12/20 = 3/5$ |
| Two blue | $2 \times 1 = 2$ | $2/20 = 1/10$ |
>
> **Why.** Merging marble-level outcomes into colour groups creates groups of unequal size. "One of each" adds two separate paths (red then blue, blue then red), and each path multiplies its stage choices. The check $6 + 12 + 2 = 20$ confirms that every draw was counted once.

### Novel Transfer Challenge

> [!question] The Worn Keypad  
> A door uses a 4-digit code on a keypad with digits 0 to 9. You are auditing it and notice wear on certain keys. Assume every worn key appears in the code, no other key does, and all codes consistent with this are equally likely.
>
> 1. If **four** keys are worn, how many codes are possible? What is the chance that 3 different guesses include the right one?
> 2. If only **three** keys are worn, are there fewer or more possible codes? Find the count and the chance for 3 different guesses.
> 3. A test script builds three-key codes by placing the three worn digits in random order, then choosing the fourth digit at random from those three. Does this cover the sample space?
> 4. The building's staff tend to choose memorable codes. Which of your results is now in doubt?

> [!check]- Answer & Why  
> **1. Four worn keys.** Each digit appears exactly once, so order matters and nothing repeats.
>
> $$
> 4! = 24 \text{ codes}, \qquad P(\text{success in 3 guesses}) = \frac{3}{24} = \frac{1}{8}
> $$
>
> **2. Three worn keys.** One digit appears twice.
>
> - Choose the repeated digit: 3 ways.
> - Choose 2 of the 4 positions for it: $\frac{4 \times 3}{2!} = 6$ ways.
> - Arrange the other two digits in the remaining positions: $2! = 2$ ways.
>
> $$
> 3 \times 6 \times 2 = 36 \text{ codes}, \qquad P(\text{success in 3 guesses}) = \frac{3}{36} = \frac{1}{12}
> $$
>
> There are **more** codes with three worn keys, because the repeated digit is unknown and repetition creates extra arrangements to consider.
>
> **3. The script has gaps.** Its first three digits are always all different. A code such as $1123$, using worn keys 1, 2 and 3, can never be produced. Its $6 \times 3 = 18$ generation paths cannot cover 36 codes. A simulation built this way tests a different experiment from the one you described.
>
> **4. The equal-likelihood assumption fails.** The counts of 24 and 36 possible codes still hold if the wear clue is accurate. The probabilities $1/8$ and $1/12$ do not, because some codes are now favored. A guesser who tries popular codes first could do better than these values. Estimating the real chance would need evidence about how people choose codes, and a uniform simulation cannot supply it.
