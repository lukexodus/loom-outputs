## Binomial: Count the Paths

### Advance Organizer

**Where you are.** You can multiply along the branches of a tree and list a random variable's probabilities. This unit combines the two to answer one recurring question: **if the same yes/no experiment runs several times, what is the chance of exactly $k$ "yes" results?**

| You already have | One-sentence refresher | Its job here |
| --- | --- | --- |
| Selections | $\binom{n}{k}=\frac{n!}{k!\,(n-k)!}$ ("n choose k") counts the ways to pick $k$ positions out of $n$ when the order of picking is irrelevant. | Counts paths |
| Tree branches | The probability of a whole path is the product of the probabilities on its branches. | Prices one path |
| Many independent trials | "At least one" equals $1 - P(\text{none})$. | A shortcut for tails |
| PMF and CDF | The PMF gives $P(X=k)$, and the CDF gives $P(X\le k)$. | Describes the result |

A **request** below means one message sent to a server (a computer that answers messages). It either fails or gets through.

> [!question] Entry Prediction  
> You send 3 requests. Each fails with probability $0.2$, independently of the others. What is the chance that **exactly one** fails?
>
> A) $0.128$ B) $0.2$ C) $0.384$ D) $0.6$
>
> Pick one and write down your reason before opening the answer.

> [!check]- Answer & Why  
> **C, 0.384.** One particular story, such as "first fails, other two get through", has probability $0.2 \times 0.8 \times 0.8 = 0.128$. The failure can happen in any of 3 positions, so there are 3 such stories: $3 \times 0.128 = 0.384$.
>
> If you chose A, you priced one path and missed the other two. If you chose D, you added $0.2$ three times, which counts overlapping events more than once.

### Concrete-to-Abstract Model

#### Step 1: Draw every path

Write **F** for a failed request and **O** for an OK one. Read the tree from left to right, one request per level. The last column collects paths with the same number of failures.

```mermaid
flowchart LR
    S["Start"] -->|"F 0.2"| F["F"]
    S -->|"O 0.8"| O["O"]
    F -->|"F 0.2"| FF["FF"]
    F -->|"O 0.8"| FO["FO"]
    O -->|"F 0.2"| OF["OF"]
    O -->|"O 0.8"| OO["OO"]
    FF -->|"F 0.2"| FFF["FFF = 0.008"]
    FF -->|"O 0.8"| FFO["FFO = 0.032"]
    FO -->|"F 0.2"| FOF["FOF = 0.032"]
    FO -->|"O 0.8"| FOO["FOO = 0.128"]
    OF -->|"F 0.2"| OFF["OFF = 0.032"]
    OF -->|"O 0.8"| OFO["OFO = 0.128"]
    OO -->|"F 0.2"| OOF["OOF = 0.128"]
    OO -->|"O 0.8"| OOO["OOO = 0.512"]
    FFF --> K3["3 fails: total 0.008"]
    FFO --> K2["2 fails: total 0.096"]
    FOF --> K2
    OFF --> K2
    FOO --> K1["1 fail: total 0.384"]
    OFO --> K1
    OOF --> K1
    OOO --> K0["0 fails: total 0.512"]
```

Let $X$ be the number of failed requests.

| $k$ (failures) | Paths | Number of paths × one path | $P(X=k)$ | Out of 1,000 batches |
| --- | --- | --- | --- | --- |
| 0 | OOO | $1 \times 0.512$ | 0.512 | 512 |
| 1 | FOO, OFO, OOF | $3 \times 0.128$ | 0.384 | 384 |
| 2 | FFO, FOF, OFF | $3 \times 0.032$ | 0.096 | 96 |
| 3 | FFF | $1 \times 0.008$ | 0.008 | 8 |

The four probabilities total $1$, so no path is missing or counted twice. The last column shows the counts the model predicts, not a guarantee for any particular 1,000 batches.

#### Step 2: Check the count by simulation

```python
import random

random.seed(1)                  # same seed, same pseudo-random draws
runs = 100000
tally = [0, 0, 0, 0]            # position k counts runs with k failures

for run in range(runs):
    fails = 0
    for request in range(3):
        if random.random() < 0.2:   # this request fails
            fails = fails + 1
    tally[fails] = tally[fails] + 1

for k in range(4):
    print(k, tally[k] / runs)
```

Run it. The four proportions should land close to $0.512, 0.384, 0.096, 0.008$, typically within about $0.005$.

Notice what the script builds in: every request uses the same $0.2$, and no draw looks at an earlier one. The simulation checks your arithmetic **under those assumptions**. It cannot tell you whether a real server obeys them.

#### Step 3: Name the pattern

Within one row of the table, every path has the same probability. With one failure, each path multiplies one $0.2$ and two $0.8$s, just in a different order.

To count the paths in a row, choose **which positions hold the F**. FOO, OFO and OOF are different paths, and each is fixed by one chosen position: 1, 2 or 3. So there are $\binom{3}{1}=3$. With two failures, you choose 2 positions: $\binom{3}{2}=3$.

Now the vocabulary:

- A **Bernoulli trial** is one experiment with exactly two outcomes, labeled **success** and **failure**. "Success" only means *the outcome you are counting*. Here a failed request is the "success", which sounds odd but is standard.
- A **binomial setting** is a **fixed number $n$** of Bernoulli trials, with the **same success probability $p$** on every trial, where the trials are **independent** (learning some results does not change the chances for the others). $X$ counts the successes.
- The **binomial PMF** is then, for $k = 0, 1, \dots, n$:

$$
P(X=k)=\underbrace{\binom{n}{k}}_{\text{number of paths}}\;\underbrace{p^{k}\,(1-p)^{n-k}}_{\text{probability of one such path}}
$$

A power of $0$ means there are no such factors, so it equals $1$.

| Ingredient | What it lets you do |
| --- | --- |
| Two outcomes | Use $p$ and $1-p$ on every split |
| Fixed $n$ | Draw a tree with a known number of levels |
| Same $p$ | Give all paths with $k$ successes the same probability |
| Independence | Put $p$ on a branch whatever happened before it |

The paths are separate complete stories (no two can both happen), which is why you **add** them.

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Problem.** A program attempts 5 uploads. Each fails with probability $0.1$, independently. Find $P(X=2)$ and $P(X\ge 2)$, where $X$ counts failed uploads.

| Step | Work | Why |
| --- | --- | --- |
| 1. Check the setting | Fail or not; $n=5$; $p=0.1$ each time; independent (given) | The formula is justified only if all of these hold |
| 2. Count paths | $\binom{5}{2}=10$ | Choose which 2 of 5 uploads fail |
| 3. Price one path | $0.1^2 \times 0.9^3 = 0.00729$ | 2 failures and $5-2=3$ non-failures |
| 4. Combine | $P(X=2)=10\times 0.00729=0.0729$ | 10 separate paths of equal probability |
| 5. Flip the tail | $P(X\ge2)=1-P(X=0)-P(X=1)$ | The opposite of "2 or more" is "0 or 1" |
| 6. Compute | $P(X=0)=0.9^5=0.59049$ and $P(X=1)=5\times0.1\times0.9^4=0.32805$ | Same count × path rule |
| 7. Finish | $P(X\ge2)=1-0.91854=0.08146$ | This is $1 - F(1)$, where $F$ is the CDF |

Watch the boundary in step 7: $P(X\ge 2)$ subtracts $F(1)$, **not** $F(2)$, because 2 belongs to the event you want.

#### Faded example

A spam filter receives 4 spam messages. It misses each one with probability $0.3$, and we **assume** the misses are independent. Let $X$ count the misses.

Given: $n=4$, $p=0.3$, and $P(X=3)=\binom{4}{3}(0.3)^3(0.7)^1 = 4 \times 0.027 \times 0.7 = 0.0756$.

> [!question] Your step  
> Finish the calculation of $P(X\ge 3)$. Then find $P(X\ge 1)$ by the shortest route.

> [!check]- Answer & Why  
> $P(X=4)=\binom{4}{4}(0.3)^4(0.7)^0 = 0.0081$. There is only one path: every message is missed.
>
> $P(X\ge3)=0.0756+0.0081=\mathbf{0.0837}$. Add them because "exactly 3" and "exactly 4" cannot both happen.
>
> $P(X\ge1)=1-P(X=0)=1-0.7^4=1-0.2401=\mathbf{0.7599}$. The complement needs one term instead of four.

#### Misconception 1: "$p^k(1-p)^{n-k}$ is the probability of $k$ successes"

It is the probability of $k$ successes **in one specified order**.

Test the claim on the 3 requests. It would give probabilities $0.512,\ 0.128,\ 0.032,\ 0.008$ for $0, 1, 2, 3$ failures. These total only $0.680$. Some number of failures from 0 to 3 must occur, so the total has to be $1$. The missing $0.320$ is the four paths that were never counted.

#### Misconception 2: "Any count of successes is binomial"

Counting something does not make it binomial. Here are two counterexamples.

**Drawing without replacement.** A box holds 5 parts, 2 of them defective. You take 2 parts and keep them out, then count the defective ones. The first draw is defective with probability $2/5$. The second is defective with probability $1/4$ after a defective first draw, but $2/4$ after a good one. Independence fails.

| Defective count | Correct (multiply along the tree) | Wrong binomial, $n=2$, $p=0.4$ |
| --- | --- | --- |
| 0 | $\frac35\times\frac24=0.3$ | 0.36 |
| 1 | $\frac35\times\frac24+\frac25\times\frac34=0.6$ | 0.48 |
| 2 | $\frac25\times\frac14=0.1$ | 0.16 |

**Clustered failures.** Use a deliberately extreme server. With probability $0.2$ it is down and all 3 requests fail. Otherwise all 3 get through. Each request *on its own* still fails with probability $0.2$, but:

| Event | Shared-server model | Binomial model |
| --- | --- | --- |
| Exactly 1 failure | 0 | 0.384 |
| All 3 fail | 0.2 | 0.008 |

The true chance of total failure is 25 times the binomial figure. The server's state is a **common cause**: seeing one request fail tells you about the others. Knowing $p$ for a single trial is never enough to justify independence.

### Exit Check (Production & Transfer)

Close the sections above and work on paper.

> [!question] 1. Explain the machine  
> Six trials form a binomial setting with $p=0.1$. A classmate says $P(X=2)=0.1^2\times0.9^4$. Explain what that number really is, correct the answer, and say why you multiply in one place and add in another.

> [!check]- Answer & Why  
> $0.1^2\times0.9^4=0.006561$ is the probability of **one** ordering, such as success, success, then four failures.
>
> There are $\binom{6}{2}=15$ ways to choose which trials succeed. Every ordering has two factors of $0.1$ and four of $0.9$, so all 15 are equally likely. Therefore $P(X=2)=15\times0.006561=\mathbf{0.098415}$.
>
> You **multiply** along one path because it requires all six results together, and independence with the same $p$ supplies each factor. You **add** across paths because any one of them produces $X=2$ and no two can happen at once.

> [!question] 2. New situation  
> A quiz has 5 questions with 4 options each. A student guesses every answer at random, separately for each question. Check the conditions, then find the chance of at least 3 correct.

> [!check]- Answer & Why  
> **Conditions:** each answer is right or wrong; $n=5$ is fixed; random guessing gives $p=1/4$ on every question; separate guesses justify independence.
>
| $k$ | Paths × one path | Probability |
| --- | --- | --- |
| 3 | $10 \times (1/4)^3 (3/4)^2$ | $90/1024$ |
| 4 | $5 \times (1/4)^4 (3/4)^1$ | $15/1024$ |
| 5 | $1 \times (1/4)^5$ | $1/1024$ |
>
> $P(X\ge3)=106/1024\approx\mathbf{0.104}$.
>
> A student who knows some of the material would break the "same $p$" condition, because the chance of a correct answer would differ between questions.

> [!question] 3. Binomial or not?  
> Decide each case and name the condition that holds or fails.
>
> - (a) Roll a fair die 10 times and count the sixes.
> - (b) Deal 5 cards from a 52-card deck and count the hearts.
> - (c) Flip a coin until the first head and count the flips.
> - (d) Count the dark lamps among 20 lamps that share one power switch, which is sometimes off.

> [!check]- Answer & Why
>
> - (a) **Binomial:** $n=10$, $p=1/6$, and one roll does not affect another.
> - (b) **Not binomial:** cards are not replaced. After one heart, the chance of the next is $12/51$; after a non-heart, it is $13/51$.
> - (c) **Not binomial:** the number of trials is not fixed in advance. It is the very thing being counted.
> - (d) **Not binomial:** the shared switch is a common cause. When it is off, all 20 lamps are dark together.

**Ready to move on** when you can do all three without notes: rebuild the formula from paths, compute an "at least $k$" probability with the correct boundary, and name the condition that fails in a non-binomial story.

### Retention Anchors

**Core primitives**

- A Bernoulli trial has two outcomes, and "success" means the one you count.
- A binomial setting has a fixed $n$, the same $p$ and independent trials.
- $P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}$ is **path count × probability of one path**.

**Causal edges**

- Independence and the same $p$ make all paths with $k$ successes equally likely.
- Choosing the success positions counts those paths.
- Separate paths add.
- For a tail, add the required terms or subtract the complement: $P(X\ge k)=1-P(X\le k-1)$.

**Boundary conditions**

- Drawing without replacement from a small batch changes the chances as you go.
- Shared causes make failures cluster.
- Chances that differ between trials, or a number of trials that is not fixed, also rule out this formula.
