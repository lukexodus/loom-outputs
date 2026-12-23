## Build the Null World

### Advance Organizer

In Chapter 1 you built sampling distributions, and in Chapter 2 you used intervals to ask **"how big is this quantity?"** Chapter 3 asks a different question: **"Could a world with nothing going on have produced what I saw?"**

A single result has no scale of its own. To judge whether 15 correct out of 20 is surprising, you first need to know what scores pure guessing produces.

Two refreshers:

- **Sampling distribution:** the spread of values a statistic takes when you repeat the whole sampling process many times.
- **Binomial model:** the number of successes in $n$ independent tries that each succeed with the same probability $p$.

**The scenario.** Mia claims she can taste the difference between tap water and bottled water. You prepare 20 cups. For each cup, a fair coin decides what goes in it, independently of the other cups. Mia tastes each one and names it. Her number of correct answers is written down and **sealed in an envelope**. You will build the comparison world before opening it.

### Entry Prediction

> [!question] Commit before you read on  
> Suppose Mia is purely guessing, and she repeats the 20-cup session thousands of times.
>
> 1. How often does she score exactly 10? **(A)** nearly every session, **(B)** about half of sessions, **(C)** fewer than 1 session in 5.
> 2. Write down a range of scores that you think covers most sessions.

> [!check]- Answer & Why  
> **(C).** Exactly 10 happens in about 17.6% of sessions. A score of 10 is the most common single score, but 9, 11, 8 and 12 compete with it. Scores from 7 to 13 cover roughly 89% of sessions.
>
> If you chose A or B, you may have treated "the average is 10" as "she will get 10". An average describes the long run, not any one session.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Write the no-effect world as code

"No effect" here means that Mia cannot taste any difference. Each answer then has a 0.5 chance of being right, because a fair coin filled the cup.

```python
def one_null_session(rng, n=20, p_guess=0.5):
    correct = 0
    for cup in range(n):
        if rng.random() < p_guess:   # this guess happens to be right
            correct += 1
    return correct
```

| Line | Why it is there |
| --- | --- |
| `n=20` | The pretend session has as many cups as the real one |
| `p_guess=0.5` | This is the "cannot taste it" claim, written as a number |
| `rng.random() < p_guess` | One pseudo-random draw decides one guess |
| `return correct` | One session is boiled down to one number |

#### Step 2: Choose the number to watch, before looking

A **test statistic** is a single number computed from the data by a rule you fix in advance. A useful one tends to move in a clear direction if the claim of an effect is true.

| Candidate | Useful? | Reason |
| --- | --- | --- |
| Number of correct answers | Yes | Real tasting ability pushes it up |
| Longest run of correct answers | Weak | Ability affects it, but it ignores much of the data |
| Number of times Mia says "tap" | No | It can behave the same whether she tastes perfectly or guesses, since about half the cups are tap |

We choose **number correct**.

#### Step 3: Run the null world many times

```python
import random

rng = random.Random(7)
null_scores = []
for r in range(10000):
    null_scores.append(one_null_session(rng))

for t in range(21):
    share = null_scores.count(t) / 10000
    print(f"{t:2d} {share:.3f} {'#' * round(share * 200)}")
```

Output (rows 0–2 and 18–20 print `0.000` and are left out here):

```plaintext
 3 0.001 
 4 0.005 #
 5 0.014 ###
 6 0.035 #######
 7 0.070 ##############
 8 0.121 ########################
 9 0.160 ################################
10 0.179 ####################################
11 0.164 #################################
12 0.123 #########################
13 0.071 ##############
14 0.034 #######
15 0.016 ###
16 0.005 #
17 0.001
```

This picture is the **null distribution**: the distribution of the test statistic in the no-effect world.

**Check it against the formula.** The binomial model gives a mean of $np = 20 \times 0.5 = 10$ and a standard deviation of $\sqrt{np(1-p)} = \sqrt{5} \approx 2.24$. The simulation gives about 10.01 and 2.23. The small gaps are Monte Carlo error.

#### Step 4: Now open the envelope

Mia scored **15**.

Find 15 in the picture. It sits in the thin right edge. A guesser can score 15, but only about 1.6% of the simulated sessions landed exactly there.

| The evidence supports | The evidence does not support |
| --- | --- |
| "A score like this is unusual for a pure guesser." | "Mia has been proven able to taste the difference." |
| "In the guessing world, a score of 15 is rare." | "There is a 1.6% chance Mia was guessing." |

The last row matters. The 1.6% was computed **by assuming she guesses**. It is $P(\text{score } 15 \mid \text{guessing})$, which is not $P(\text{guessing} \mid \text{score } 15)$. The next unit turns "where does the result sit?" into a precise number.

#### Step 5: The abstract rule

Let $p$ be Mia's long-run probability of naming a cup correctly under this procedure.

| Idea | General meaning | Mia's case |
| --- | --- | --- |
| **Null hypothesis** $H_0$ | A specific no-effect statement about the process or population | $p = 0.5$ |
| **Alternative hypothesis** $H_1$ | The departure from $H_0$ that the question is looking for | $p > 0.5$ |
| **Test statistic** $T$ | A rule turning data into one number | Number correct |
| **Null distribution** | The distribution of $T$ when $H_0$ is true | Binomial with $n=20$, $p=0.5$ |

```mermaid
flowchart TD
    Q["Question: can Mia taste a difference?"] --> H["State H0 (p = 0.5) and H1 (p > 0.5)"]
    D["Design: coin fills each of 20 cups"] --> W["Null world as code"]
    H --> W
    H --> T["Choose statistic: number correct"]
    W --> N["Repeat many times: null distribution of T"]
    T --> N
    N --> C["Place the observed T in it"]
    O["Open the envelope: observed T = 15"] --> C
```

### First-Principles Mechanism & Misconceptions

**Why must $H_0$ be specific?** A computer needs a number to run. `p_guess = 0.5` runs. "`p_guess` is more than 0.5" does not, because 0.51 and 0.99 are very different worlds. This is why the simulator is built from $H_0$.

**Why decide before looking?** If you see the data first, you can hunt for whatever looks odd: a long run, many correct answers in the second half, a perfect record on the bottled cups. With enough places to search, guessing data will often look odd somewhere. A null distribution for one statistic does not account for that search.

#### Misconception 1: "Hypotheses are statements about the sample"

> [!question] Predict  
> A student writes: "$H_0$: Mia gets 10 of 20 correct." If that were what guessing meant, what share of real guessing sessions would contradict it?

> [!check]- Answer & Why  
> **Refute:** about 82%. The simulation gave exactly 10 in only 17.9% of sessions (exact value 17.6%), even though every one of those sessions was pure guessing.
>
> **Repair:** write $H_0: p = 0.5$. A hypothesis describes the **process** that generates data (its parameter $p$). The sample score is observed, so there is nothing to hypothesize about it. In this world, 10 is the long-run average score, not a promise.

#### Misconception 2: "The null hypothesis is what the researcher believes"

> [!question] Predict  
> Mia is certain she can taste the difference, and you suspect she is right. What value goes into `p_guess`?

> [!check]- Answer & Why  
> **0.5.** A tempting answer is something like 0.75, "because we think she is good".
>
> **Refute:** simulating with 0.75 shows what scores a 75%-accurate taster gets. It cannot tell you what guessing alone produces.
>
> **Repair:** $H_0$ is a **reference world**, chosen because it expresses "no effect" and is specific enough to simulate. Nobody has to believe it.

#### Where the model applies and where it breaks

The binomial null world is right only if, under $H_0$, every answer has the same 0.5 chance and the answers are independent.

It can also answer less than you hope. Suppose bottled cups were visibly colder. A high score would then count against guessing, but it would say nothing about **taste**. The design has to rule out other clues.

### Contrasting Cases

**Case A** is Mia as above, with a coin for each cup.

**Case B** changes one thing. There are **exactly 10 tap and 10 bottled cups**, Mia is told this, and so she calls exactly 10 of them "tap". Guessing now means picking a simple random sample of 10 cups:

```python
def one_fixed_total_session(rng):
    called_tap = rng.sample(range(20), 10)   # 10 different cups
    correct = 0
    for cup in range(20):
        really_tap = cup < 10                # positions are just labels
        said_tap = cup in called_tap
        if really_tap == said_tap:
            correct += 1
    return correct
```

Running this 10,000 times with seed 7 gives **only even scores**. For example, 8, 10 and 12 appear with shares 0.236, 0.343 and 0.238. Each tap cup she wrongly calls bottled forces a bottled cup to be wrongly called tap, so mistakes come in pairs. A score of 15 is impossible here.

**Non-example:** take Mia's 15 right and 5 wrong marks and resample them with replacement (`rng.choice(marks)`, 20 times per repeat). That is a bootstrap distribution.

|  | A: coin per cup | B: fixed 10 and 10 | Non-example: bootstrap |
| --- | --- | --- | --- |
| What is repeated | Independent guesses | Choosing 10 cups | Resampling observed marks |
| Centre (simulated) | 10.01 | 9.99 | 15.02 |
| Standard deviation | 2.23 | 2.30 | 1.92 |
| Possible scores | 0 to 20 | Even numbers only | 0 to 20 |
| Question answered | What does guessing give? | What does guessing give under this design? | How much might the score vary for a taster like the one observed? |
| Null distribution? | Yes | Yes | **No** |

The bootstrap centres on **what happened**. A null distribution centres on **what $H_0$ says**. A and B have similar spreads but allow different scores, so using A's world for B's experiment answers the wrong question.

### Faded Example

Sam takes a 30-question quiz. Each question has four choices, with one correct. You want to know whether Sam does better than blind guessing. You have not seen the score.

> [!question] Step 1: State the hypotheses and statistic  
> Define $p$, then write $H_0$, $H_1$ and $T$.

> [!check]- Answer & Why  
> $p$ is Sam's long-run probability of answering such a question correctly. $H_0: p = 0.25$ and $H_1: p > 0.25$. $T$ is the number correct out of 30. The value is 0.25 because a blind guess picks 1 of 4 choices. Copying 0.5 from Mia's case would describe a quiz with two choices.

> [!question] Step 2: Fill the blanks
>
> 
>
```python
def one_null_quiz(rng):
    correct = 0
    for q in range(______):
        if rng.random() < ______:
            correct += ______
    return ______
```

> [!check]- Answer & Why  
> The blanks are `30`, `0.25`, `1` and `correct`. The loop copies the real quiz length, the threshold encodes $H_0$, and the returned count is $T$.

> [!question] Step 3: Forecast, then interpret  
> Before running it, find the centre and standard deviation of the null distribution. Then: Sam scored 9. What can you say?

> [!check]- Answer & Why  
> Centre: $30 \times 0.25 = 7.5$. Standard deviation: $\sqrt{30 \times 0.25 \times 0.75} \approx 2.37$.
>
> A score of 9 is less than one standard deviation above the centre, so guessing produces scores like it routinely. This does **not** show Sam is guessing. A student with $p = 0.3$ would average 9. The data are compatible with more than one world.

### Exit Check (Unassisted Production)

Answer from memory before opening each key.

> [!question] 1. Mechanism recall  
> Why is the simulator built from $H_0$ rather than $H_1$? Why is it designed before the result is seen?

> [!check]- Answer & Why  
> $H_0$ gives a specific value that code can run, while $H_1$ here covers a whole range of values. Designing first stops the observed result from steering your choice of statistic or world toward whatever makes it look interesting.

> [!question] 2. Discrimination  
> Which of these could serve as $H_0$ for Mia's experiment? (a) $\hat p = 0.5$, where $\hat p$ is the sample proportion. (b) $p = 0.5$. (c) "Mia will score 10." (d) $p > 0.5$.

> [!check]- Answer & Why  
> Only **(b)**. (a) and (c) are statements about the sample. (d) is about the parameter, but it is the alternative and does not fix one world to simulate.

> [!question] 3. Novel transfer  
> A supplier states that 90% of its seeds germinate (sprout). A grower suspects the rate is lower and will plant 40 seeds.
>
> - Write $H_0$, $H_1$, $T$ and the null world in code.
> - Give the centre and spread of the null distribution.
> - The result is 32 sprouts. What can you say?
> - Name one planting choice that would break your null world.

> [!check]- Answer & Why  
> $H_0: p = 0.9$ and $H_1: p < 0.9$, where $p$ is the germination probability. $T$ is the number that sprout.
>
> 
>
```python
def one_null_tray(rng):
    sprouted = 0
    for seed in range(40):
        if rng.random() < 0.9:
            sprouted += 1
    return sprouted
```
>
> Call it many times and collect the counts. The centre is $40 \times 0.9 = 36$ and the standard deviation is $\sqrt{40 \times 0.9 \times 0.1} \approx 1.90$.
>
> 32 is about 2.1 standard deviations below the centre, an uncommon result if the claim is true. It is evidence against the 90% world, but not proof, and it does not say **why** germination might be low.
>
> Putting all the seeds in one poorly watered tray would make them succeed or fail together. They would not be independent, and the spread could be much wider than this code produces.

> [!question] 4. Spiral link to brute-force sampling distributions  
> What is the same as building a sampling distribution in Chapter 1, and what is new?

> [!check]- Answer & Why  
> **Same:** generate a sample, compute a statistic, repeat, and look at the distribution.
>
> **New:** the generating world is the one stated by $H_0$, and you compare an observed statistic with the result. A null distribution is the sampling distribution of $T$ **when $H_0$ is true**.

### Retention Anchors

**Primitives**

- $H_0$: a specific no-effect claim about a process or population.
- $H_1$: the departure the research question is looking for.
- $T$: one number, chosen by a rule fixed in advance.
- Null distribution: how $T$ varies when $H_0$ is true.

**Causal edges**

- The question determines the hypotheses and a statistic that responds to $H_1$.
- $H_0$ plus the data-collection design determines the null world.
- Repeating the null world produces the null distribution.
- The null distribution gives the observed $T$ its scale.

**Refuted**

- "Hypotheses describe the sample." They describe the process or population.
- "$H_0$ is what I believe." It is a reference world.
- "A rare result under $H_0$ gives the chance that $H_0$ is true." It does not.
- "Any resampling gives a null distribution." A bootstrap of the observed data centres on the data.
