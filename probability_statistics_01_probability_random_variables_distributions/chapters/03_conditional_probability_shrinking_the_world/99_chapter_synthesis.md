## Chapter 3 Synthesis: Conditional Probability: Shrinking the World

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["News arrives: B is true"] --> B["Shrink the world: keep only cases in B"]
    B --> C["Recount: P(A given B) = P(A and B) / P(B)"]
    C --> D["Rearrange: P(A and B) = P(B) x P(A given B)"]
    D --> E["Tree: multiply along one path"]
    E --> F["Add the paths that end in A, one from each group"]
    F --> G["Total probability: P(A) = sum of share x rate"]
    G --> H["Reverse question: P(B given A)"]
    E --> H
    H --> I["New world is A: one path on top, total of A paths on the bottom"]
    I --> B
```

The whole chapter is one move and its consequences. You **choose a reference group**, then count inside it. Trees build the overlaps, total probability adds them up, and a reverse question uses that total as its new denominator.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| $P(A \mid B)$ vs $P(A \text{ and } B)$ | You already know the case is in $B$ | You are picking from everyone and want both | Using the wrong denominator |
| $P(A \mid B)$ vs $P(B \mid A)$ | You are inside group $B$ | You are inside group $A$ | Swapping them when group sizes differ |
| Multiply vs add | Stages happen together along one path | Different paths each satisfy the event | Adding along a path, or multiplying separate leaves |
| Weighted vs simple average of rates | Group shares are known and may differ | The groups have equal shares (both methods then agree) | Letting a tiny group count as much as a huge one |
| With vs without replacement | The item goes back, so the next fork keeps the same labels | The item stays out, so the labels update | Copying first-draw probabilities onto the second draw |

### Interleaved Practice Set

Before each calculation, ask: **"Out of what?"**

> [!question] Problem 1: The sock drawer  
> A drawer has 6 black socks and 4 white socks. You pull out two at random, without putting the first one back.
>
> 1. What is the probability that the **second** sock is white?
> 2. What is the probability that the two socks match?
> 3. You are told they match. What is the probability that both are white?

> [!check]- Answer & Why  
> The four leaves are:
>
> - Black, black: $\frac{6}{10} \times \frac{5}{9} = \frac{30}{90}$
> - Black, white: $\frac{6}{10} \times \frac{4}{9} = \frac{24}{90}$
> - White, black: $\frac{4}{10} \times \frac{6}{9} = \frac{24}{90}$
> - White, white: $\frac{4}{10} \times \frac{3}{9} = \frac{12}{90}$
>
> They total $\frac{90}{90}$.
>
> 1. Add the leaves ending in white: $\frac{24 + 12}{90} = 0.4$.
> 2. Add the matching leaves: $\frac{30 + 12}{90} = \frac{42}{90} = \frac{7}{15}$.
> 3. The world is now the matching leaves only: $\frac{12}{42} = \frac{2}{7}$.
>
> **Why:** you multiply along each path, add across paths, then filter and recount.

> [!question] Problem 2: The help desk
>
| Channel | Last month: share of tickets | Last month: solved same day | This month: share of tickets | This month: solved same day |
| --- | --- | --- | --- | --- |
| Chat | 80% | 70% | 40% | 75% |
| Email | 20% | 40% | 60% | 45% |
>
> A manager sees that the overall same-day rate fell and says, "The team got worse." Is that right?

> [!check]- Answer & Why
>
> - Last month: $0.8 \times 0.70 + 0.2 \times 0.40 = 0.64$
> - This month: $0.4 \times 0.75 + 0.6 \times 0.45 = 0.57$
>
> The overall rate did fall, but **both channels improved**. Many more tickets now arrive by email, which is the slower channel.
>
> **Why:** the overall rate depends on the shares as well as the group rates.

> [!question] Problem 3: The study group  
> Out of 200 students, 50 joined a study group and 40 of them passed. The other 150 did not join, and 90 of them passed.
>
> Someone argues: "Most students who passed never joined, so joining is not linked to passing."
>
> Find $P(\text{pass} \mid \text{joined})$, $P(\text{joined} \mid \text{pass})$ and $P(\text{pass and joined})$. Then judge the argument.

> [!check]- Answer & Why
>
> - $P(\text{pass} \mid \text{joined}) = 40/50 = 0.80$
> - $P(\text{joined} \mid \text{pass}) = 40/130 = 4/13 \approx 0.31$
> - $P(\text{pass and joined}) = 40/200 = 0.20$
>
> The argument uses the wrong comparison. Most passers did not join largely because most **students** did not join. To see whether joining is linked to passing, compare $P(\text{pass} \mid \text{joined}) = 0.80$ with $P(\text{pass} \mid \text{did not join}) = 90/150 = 0.60$.
>
> They are linked in this data. That still does not show the group **caused** the difference, since students who joined may already have studied more.

> [!question] Problem 4: Two pieces of news about two dice  
> You roll two fair dice. Compare the probability of double sixes after each message:
>
> - Message X: "The **first** die is a 6."
> - Message Y: "**At least one** die is a 6."
>
> Then suppose you simulate 100 rolls to estimate the answer for Message Y. About how many rolls would you expect to keep?

> [!check]- Answer & Why
>
> - **Message X** leaves 6 outcomes, and 1 is double sixes: $1/6$.
> - **Message Y** leaves 11 outcomes (6 with the first die a 6, plus 6 with the second, minus the 1 counted twice): $1/11$.
>
> Message Y keeps a larger world with the same single success, so the probability is smaller.
>
> In a simulation, you would expect to keep about $100 \times 11/36 \approx 31$ rolls. The estimate rests on those 31 or so, not on all 100, so it can be quite unsteady. With about 31 kept and a true chance of $1/11$, seeing only 1 or as many as 5 double sixes would not be strange.

### Novel Transfer Challenge

> [!question] The private coin survey  
> A class wants to know how many students have skipped an assigned reading, without making anyone confess. Each student secretly flips a fair coin:
>
> - **Heads:** answer the question truthfully.
> - **Tails:** flip a second coin. Say "yes" if it lands heads and "no" if it lands tails, whatever the truth is.
>
> Assume everyone follows the rules, and that exactly 40% of students say "yes."
>
> 1. What share of students have really skipped a reading?
> 2. A randomly chosen student, Sam, said "yes." What is the probability that Sam really has skipped?
> 3. A friend says, "Someone who has skipped says yes 75% of the time, so Sam has a 75% chance of having skipped." What is wrong?
>
> *Hint: call the unknown share $p$ and draw the tree.*

> [!check]- Answer & Why  
> **Find the rate inside each group first.**
>
> - Has skipped: $P(\text{yes}) = 0.5 \times 1 + 0.5 \times 0.5 = 0.75$
> - Has not skipped: $P(\text{yes}) = 0.5 \times 0 + 0.5 \times 0.5 = 0.25$
>
> **1. Use total probability, solving for the share.**
>
> $$
> 0.40 = p(0.75) + (1-p)(0.25) = 0.25 + 0.50p
> $$
>
> So $p = 0.30$.
>
> **2. Filter to the "yes" answers, then recount.** Picture 1,000 students:
>
|  | Says yes | Says no | Total |
| --- | --- | --- | --- |
| Has skipped | 225 | 75 | 300 |
| Has not skipped | 175 | 525 | 700 |
| Total | 400 | 600 | 1,000 |
>
> $$
> P(\text{skipped} \mid \text{yes}) = \frac{225}{400} = 0.5625
> $$
>
> **3. The friend swapped the condition.** 75% is $P(\text{yes} \mid \text{skipped})$, which is out of the 300 who skipped. The question asks about the 400 who said yes, and 175 of them never skipped.
>
> **The big idea:** the coin hides what any one person did, but the group rate can still be recovered because you know how the noise behaves. A "yes" raises the chance that Sam skipped from 30% to about 56%, without proving it.
