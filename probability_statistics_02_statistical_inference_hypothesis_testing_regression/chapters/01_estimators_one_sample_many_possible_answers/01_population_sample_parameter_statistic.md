## Population, Sample, Parameter, Statistic

### Advance Organizer

Most real questions are about a large group: all parcels in a shipment, all students in a school. You usually measure only **some** of them. This unit answers one question: **when you compute a number from some, what is its relationship to the number for all?**

You already have two tools for this:

- **Replayable randomness:** a random **seed** sets the starting point of a pseudo-random draw, so the same code on the same setup repeats the same "random" choices.
- **Mean:** add the values and divide by how many there are. The summation sign $\sum$ is a loop that does the adding.

Here you build a tiny world where you know the full truth, then pretend you can only see part of it.

---

### Entry Prediction

Eight students (A to H) have these commute times in minutes:

| Student | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Minutes | 5 | 10 | 10 | 15 | 20 | 25 | 35 | 40 |

The average of all eight is 20 minutes. You will put the eight names in a hat, pull out 4, average their times, return the names, and repeat.

> [!question] Commit before reading on
>
> 1. Will the average of your 4 students be 20?
> 2. From one round to the next, does the average of all eight change?

> [!check]- Answer & Why
>
> 1. **Not necessarily.** It depends on which 4 names come out. It can be 20, above 20 or below 20.
> 2. **No.** Pulling names out of a hat does not alter anyone's commute. The eight times are the same before, during and after each round.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (a worked example by hand)

**Compute the truth first.**

$$
\frac{5+10+10+15+20+25+35+40}{8} = \frac{160}{8} = 20
$$

**Now draw three times.** These are three possible results from the hat.

| Draw | Students | Their minutes | Average of the 4 | Average of all 8 |
| --- | --- | --- | --- | --- |
| 1 | B, E, F, H | 10, 20, 25, 40 | $95/4 = 23.75$ | 20 |
| 2 | A, C, D, G | 5, 10, 15, 35 | $65/4 = 16.25$ | 20 |
| 3 | A, D, E, H | 5, 15, 20, 40 | $80/4 = 20$ | 20 |

Why each column behaves as it does:

- **Average of the 4** moves because different students are included, so different numbers get added.
- **Average of all 8** stays put because it always adds the same eight numbers.
- **Draw 3** landed exactly on 20. That can happen, but nothing forces it.

#### Step 2: Representational (name the parts)

- A **member** is one individual thing you could measure (here, one student).
- The **population** is the complete collection of members your question is about. Its size is written $N$.
- A **sample** is the part of the population you actually measure. Its size is written $n$.
- A **parameter** is a number that describes the population.
- A **statistic** is a number computed from the sample.

```mermaid
flowchart LR
    P["Population: all N = 8 students<br/>(stays the same)"]
    S["Sample: n = 4 students<br/>(depends on the draw)"]
    M["Parameter: mean of all 8<br/>(fixed)"]
    X["Statistic: mean of the 4<br/>(can vary)"]
    P -->|"compute on everyone"| M
    P -->|"random draw"| S
    S -->|"compute on those drawn"| X
    X -.->|"is evidence about"| M
```

The dotted arrow is the whole point of statistics: you hold the statistic, and you want to learn about the parameter.

#### Step 3: The same experiment as code

```python
import random

population = [5, 10, 10, 15, 20, 25, 35, 40]   # students A to H

def mean(values):
    total = 0
    for v in values:
        total = total + v
    return total / len(values)

mu = mean(population)                      # uses everyone

random.seed(7)
for trial in range(5):
    sample = random.sample(population, 4)  # 4 different students
    x_bar = mean(sample)                   # uses only those drawn
    print(trial, sample, "x_bar =", x_bar, "mu =", mu)
```

`random.sample` picks 4 different positions in the list. The two students with 10 minutes are separate members, so both can be drawn.

> [!question] Audit the script before running it
>
> 1. Which printed number is identical on all five lines?
> 2. You change the seed from 7 to 8. What can change, and what cannot?

> [!check]- Answer & Why
>
> 1. `mu = 20.0`. It is computed once, from the full list, before any draw happens.
> 2. The samples, and therefore the `x_bar` values, can change because the seed controls which students are picked. `mu` cannot change because the seed never touches `population`. Two different samples may still happen to give the same `x_bar`.

#### Step 4: Abstract (the invariant rule)

The symbol $\mu$ (Greek "mu") means the **population mean**. The symbol $\bar{x}$ ("x-bar") means the **sample mean**. Each $x_i$ is the value for member number $i$.

$$
\mu = \frac{1}{N}\sum_{i=1}^{N} x_i \qquad\qquad \bar{x} = \frac{1}{n}\sum_{i \,\in\, \text{sample}} x_i
$$

The arithmetic is the same. **What differs is which members the loop visits.**

> For one defined population, a parameter is **one fixed number**. A statistic **depends on which sample you got**.

---

### First-Principles Mechanism & Misconceptions

#### What makes a draw fair: the simple random sample

A **simple random sample** of size $n$ is drawn so that **every possible group of $n$ different members has the same chance of being chosen**.

To see what "every group" means, shrink the population to four students, A, B, C, D, and take $n = 2$. There are six possible groups:

AB, AC, AD, BC, BD, CD

A simple random sample gives each of these six the same chance, $1/6$. Names in a well-mixed hat do this. "Whoever I happen to see first" does not, because your location and timing favor some people.

A fair method does **not** promise a sample that looks like the population. From our eight students, A, B, C, D can come out, with $\bar{x} = 10$. What the method promises is that no group was favored in advance.

#### Misconception 1: "The sample mean is the population mean"

**Predict:** A report says, "We randomly sampled 4 students and got 23.75 minutes, so students here average 23.75 minutes." Is the conclusion justified?

**Refute:** In our toy world, the truth is 20. Draw 1 gave 23.75 and Draw 2 gave 16.25, both from a fair method. The two cannot both be the population mean.

**Repair:** Say "**the sampled students** averaged 23.75 minutes." That is a fact about $\bar{x}$. It is evidence about $\mu$, not a measurement of $\mu$.

#### Misconception 2: "The parameter changes with each new sample"

**Predict:** Between Draw 1 and Draw 2, did the school's average commute fall from 23.75 to 16.25?

**Refute:** No student moved or changed route. The population list is identical in both draws, so $\mu = 20$ in both.

**Repair:** What changed is **your view** of the population. When two samples disagree, that alone does not show that the population changed.

**Boundary:** A parameter *can* change when the population changes, for example when a new student enrolls or a bus route closes. So state who and when: "students enrolled this term."

#### When the link breaks: the draw misses part of the population

Suppose you collect data at an after-school club. G and H have long trips and leave immediately, so they can never be picked. You draw 4 at random from A to F only.

- The **highest** possible $\bar{x}$ uses 10, 15, 20, 25, giving $70/4 = 17.5$.
- The **lowest** uses 5, 10, 10, 15, giving $40/4 = 10$.

**No possible draw reaches 20.** The method is random, but it is random over the wrong list.

A larger sample from that list does not repair this. Measuring all six gives $85/6 \approx 14.2$, which describes A to F exactly and still not the school.

The same problem appears when chosen people do not answer and the non-answerers differ from the answerers.

---

### Contrasting Cases

All four cases use the same eight students.

| Method | Simple random sample of all 8? | Why |
| --- | --- | --- |
| Put 8 names in a hat, draw 4 | **Yes** | Every group of 4 has the same chance. |
| Flip a fair coin: heads takes A to D, tails takes E to H | **No** | Each student has a 1/2 chance, but only 2 groups can ever occur. $\bar{x}$ is 10 or 30. |
| Randomly draw 4 from the club list A to F | **No** | It is a simple random sample of the six, but G and H have no chance. |
| Measure all 8 | Not a partial sample: this is a **census** | With accurate measurements, the result is the parameter itself. |

The second row is worth remembering: **equal chances for individuals are not enough**. The definition requires equal chances for groups.

#### Faded example: a proportion instead of a mean

A batch has 10 phone chargers, numbered 1 to 10. Code 1 means faulty and 0 means working.

`[0, 0, 1, 0, 0, 0, 1, 0, 1, 0]`

A **proportion** is the share of members with some feature. With 0/1 codes, it is just the mean. Write $p$ for the population proportion and $\hat{p}$ ("p-hat") for the sample proportion.

**Worked for you:** The population is the 10 chargers in this batch. Chargers 2, 3, 7, 8 are drawn, with codes 0, 1, 1, 0. So $\hat{p} = 2/4 = 0.5$.

> [!question] Your steps
>
> 1. Compute $p$.
> 2. A second draw takes chargers 1, 4, 6, 10. Compute $\hat{p}$.
> 3. Which of your numbers would stay the same on a third draw?

> [!check]- Answer & Why
>
> 1. $p = 3/10 = 0.3$, since chargers 3, 7 and 9 are faulty and every charger is counted.
> 2. Codes 0, 0, 0, 0 give $\hat{p} = 0$. This does **not** show the batch has no faults. The draw happened to include none of the three faulty ones.
> 3. Only $p = 0.3$, because it depends on the batch and not on the draw.

---

### Exit Check (Unassisted Production)

Answer each one without looking back, then open the key.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain **why** $\bar{x}$ can differ between draws while $\mu$ does not.

> [!check]- Answer & Why  
> $\mu$ is computed over every member of one fixed population, so the same values are used every time. $\bar{x}$ is computed over only the members drawn, and different draws can include different values. A complete answer mentions **which members enter the calculation**. "Because it is random" alone does not explain the mechanism.

> [!question] 2. Discrimination  
> A warehouse holds 500 rice sacks, and these are the population. Label each as parameter or statistic:  
> (a) the mean weight of all 500  
> (b) the mean weight of 20 sacks pulled at random  
> (c) the median weight of those 20  
> (d) the share of all 500 that are underweight, which nobody has checked

> [!check]- Answer & Why  
> (a) **Parameter**: it describes all 500.  
> (b) **Statistic**: it comes from the sample.  
> (c) **Statistic**: any summary of the sample counts, not only the mean.  
> (d) **Parameter**: it describes the population, even though its value is unknown. Unknown does not mean changing.

> [!question] 3. Novel transfer  
> A gym has 400 members and wants their mean number of visits per week over the past year. It randomly picks 50 people **from those who visited last week** and looks up their records.  
> Name the population, the parameter and the statistic. What does the method miss, which way would you expect that to push the result, and how would you fix it?

> [!check]- Answer & Why
>
> - **Population:** all 400 members.
> - **Parameter:** mean weekly visits over the past year, across all 400.
> - **Statistic:** that mean across the 50 picked.
> - **Missed:** anyone who did not visit last week has no chance of being picked. Frequent visitors are more likely to be on the list, so expect the result to be **too high**.
> - **Fix:** draw 50 at random from the full membership roll of 400, including members who rarely or never come.
>
> The word "randomly" does not rescue a list that leaves people out.

> [!question] 4. Build your own world  
> Invent a population of 5 whole numbers and compute $\mu$. Then design a draw of 2 members that misses part of the population so badly that $\bar{x}$ can never equal $\mu$. Show why.

> [!check]- Answer & Why  
> One solution: the population is 2, 4, 6, 8, 30, so $\mu = 50/5 = 10$. The flawed method never reaches the member with 30. The largest possible sample mean is then $(6+8)/2 = 7$, which is below 10, so no draw can equal $\mu$.
>
> Check your own answer by computing the largest and smallest reachable $\bar{x}$. $\mu$ must be outside that range, or you must list every reachable pair and show that none matches.

> [!question] 5. Spiral link: seed, mean and median  
> With seed 42, a script draws 5, 10, 35, 40 from the eight commute times, and it draws the same four on every rerun. Compute the sample mean and median. Since they never change on rerun, are they parameters?

> [!check]- Answer & Why  
> Mean: $90/4 = 22.5$. Median: $(10+35)/2 = 22.5$. **Both are statistics.** The seed replays the same draw, but the numbers still come from only four students. The population mean is 20 and the population median is $(15+20)/2 = 17.5$. What makes a number a parameter is **whom it describes**, not whether it repeats on your screen.

---

### Retention Anchors

**Primitives**

- **Population:** everyone or everything the question is about.
- **Sample:** the members you actually measure.
- **Parameter** ($\mu$, $p$): describes the population.
- **Statistic** ($\bar{x}$, $\hat{p}$): computed from the sample.
- **Simple random sample:** every group of $n$ members is equally likely.

**Causal edges**

- Different draw → possibly different members → possibly different statistic.
- Same population → same parameter.
- Part of the population cannot be reached → the statistic no longer connects fairly to the whole population.

**Refuted**

- ✗ "The sample mean is the population mean." It is evidence about it.
- ✗ "Each new sample changes the parameter." Sampling changes what you see, not what is there.
- ✗ "A big enough sample fixes a missing group." More draws from an incomplete list still leave the group out.

**Next:** one sample gave you one answer. How different could the answer have been? The next unit repeats the draw thousands of times and examines the pile of results.
