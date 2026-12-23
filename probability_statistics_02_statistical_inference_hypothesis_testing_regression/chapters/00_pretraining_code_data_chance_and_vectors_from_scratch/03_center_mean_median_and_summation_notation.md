## Center: Mean, Median and Summation Notation

### Advance Organizer

**Where you are:** Chapter 0, Unit 3 of 59. You are building the tools used later to judge evidence.

**Refreshers**

- From ch00.it01: a simulation loop sets up a running total *before* the loop, updates it *inside*, and reads it *after*.
- In arithmetic, brackets are done first, so $(4+6)/2 = 5$ but $4 + 6/2 = 7$.

**The problem:** You have a list of numbers and someone asks, "What is it usually like?" You need one number to stand for the **center**, and you need to know what that number hides.

A **sample** is the list of values you actually observed. Today you learn three things:

1. **Summation notation** (Σ), a short way to write an adding loop.
2. The **sample mean**, the total shared equally.
3. The **median**, the middle value after sorting.

Later units compare computer simulation with formulas for judging evidence. Both start from a number computed from data, which is what you build here.

> [!question] Entry Prediction  
> You waited these numbers of minutes for five rides: **4, 6, 3, 7, 5**. On the sixth ride you waited **65** minutes.
>
> Write down your guesses before reading on.
>
> 1. What happens to the *average* (total divided by count)?
> 2. What happens to the *middle value* (after putting the times in order)?
> 3. How many of the six waits are below the new average?

> [!check]- Answer & Why
>
> 1. The average jumps from **5 to 15**. All 65 minutes go into the total, so they affect the average by their full size.
> 2. The middle value barely moves, from **5 to 5.5**. The value 65 counts as just one more item at the high end of the line.
> 3. **Five of the six** are below 15. An average does not have to split the data into halves.

### Concrete-to-Abstract Model

#### The concrete case

First use only the five ordinary rides: 4, 6, 3, 7, 5.

- **Equal share:** the total is 25 minutes. Shared equally over 5 rides, that is 5 minutes each.
- **Middle position:** in order, the times are 3, 4, **5**, 6, 7. The third one has two values on each side.

Both give 5. Now add the 65-minute ride and watch them separate.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 690 250" role="img" style="max-width:100%;height:auto">  
<title>Mean and median before and after one extreme value (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="30" y="20" font-weight="bold">Before: 3, 4, 5, 6, 7</text>  
<line x1="30" y1="65" x2="660" y2="65" stroke="currentColor" stroke-width="1" />  
<circle cx="57" cy="65" r="4" /><circle cx="66" cy="65" r="4" /><circle cx="75" cy="65" r="4" /><circle cx="84" cy="65" r="4" /><circle cx="93" cy="65" r="4" />  
<line x1="75" y1="38" x2="75" y2="58" stroke="currentColor" stroke-width="3" />  
<text x="85" y="46">median = 5</text>  
<polygon points="75,73 68,87 82,87" />  
<text x="90" y="87">mean = 5</text>  
<text x="30" y="125" font-weight="bold">After adding 65</text>  
<line x1="30" y1="170" x2="660" y2="170" stroke="currentColor" stroke-width="1" />  
<circle cx="57" cy="170" r="4" /><circle cx="66" cy="170" r="4" /><circle cx="75" cy="170" r="4" /><circle cx="84" cy="170" r="4" /><circle cx="93" cy="170" r="4" /><circle cx="615" cy="170" r="4" />  
<line x1="79.5" y1="143" x2="79.5" y2="163" stroke="currentColor" stroke-width="3" />  
<text x="90" y="151">median = 5.5</text>  
<polygon points="165,178 158,192 172,192" />  
<text x="180" y="192">mean = 15</text>  
<g text-anchor="middle">  
<text x="30" y="220">0</text><text x="120" y="220">10</text><text x="210" y="220">20</text><text x="300" y="220">30</text><text x="390" y="220">40</text><text x="480" y="220">50</text><text x="570" y="220">60</text><text x="660" y="220">70</text>  
<text x="345" y="242">minutes waited</text>  
</g>  
</g>  
</svg>

#### Σ is a loop

Give each value a position number written low and to the right, called a **subscript**. So $x_1 = 4$ is the first value, $x_2 = 6$ is the second, and $x_i$ means "the value at position $i$". The letter $n$ is how many values there are.

$$
\sum_{i=1}^{n} x_i
$$

Read it as: "start $i$ at 1, go up to $n$, and add each $x_i$ to a total." The symbol Σ is the Greek capital letter *sigma*.

```mermaid
flowchart TD
    S["Start: total = 0, i = 1<br/>(bottom of Σ)"] --> C{"Is i ≤ n?<br/>(n is at the top of Σ)"}
    C -->|yes| A["total = total + x_i<br/>(what stands right of Σ)"]
    A --> N["i = i + 1"]
    N --> C
    C -->|no| R["Result: total"]
```

Here is the same thing in code. `len(x)` is the number of items in the list, and `range(5)` produces 0, 1, 2, 3, 4.

```python
x = [4, 6, 3, 7, 5]
total = 0
for i in range(len(x)):
    total = total + x[i]
    print(i, x[i], total)
```

| Python `i` | Math name | Value added | Total after |
| --- | --- | --- | --- |
| 0 | $x_1$ | 4 | 4 |
| 1 | $x_2$ | 6 | 10 |
| 2 | $x_3$ | 3 | 13 |
| 3 | $x_4$ | 7 | 20 |
| 4 | $x_5$ | 5 | 25 |

**Watch the off-by-one:** math positions start at 1, but Python positions start at 0. So $x_i$ in math is `x[i-1]` in Python when `i` counts the math way.

> [!question] Predict: where do the brackets end?  
> Let $x_1=4$, $x_2=6$, $x_3=3$. Are these two equal?
>
> $$
> \sum_{i=1}^{3} (x_i + 10) \qquad \text{and} \qquad \left(\sum_{i=1}^{3} x_i\right) + 10
> $$

> [!check]- Answer & Why  
> No. The left side is $14 + 16 + 13 = 43$. The right side is $13 + 10 = 23$.
>
> On the left, `+ 10` is **inside** the loop body, so it happens three times. On the right, it happens once, **after** the loop.

#### The two rules

**Sample mean**, written $\bar{x}$ and said "x-bar":

$$
\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i
$$

In words: run the adding loop, then divide by the number of values.

**Median:** sort the values first, then look at the middle.

| Count $n$ | Median | Example |
| --- | --- | --- |
| Odd | The single middle value, at position $(n+1)/2$ | 3, 4, **5**, 6, 7 gives 5 |
| Even | The mean of the two middle values, at positions $n/2$ and $n/2 + 1$ | 3, 4, **5, 6**, 7, 65 gives 5.5 |

#### The invariant: size versus order

An *invariant* is something that stays true while other things change. Keep the five ordinary rides, and let the sixth wait be some value $v$.

| Sixth wait $v$ | Mean $(25+v)/6$ | Median |
| --- | --- | --- |
| 7 | about 5.33 | 5.5 |
| 65 | 15 | 5.5 |
| 605 | 105 | 5.5 |
| 6005 | 1005 | 5.5 |

- **The mean uses every value's size.** Each extra 6 minutes in $v$ raises the mean by 1 minute, with no upper limit.
- **The median uses order.** Once $v$ is at least 6, making it larger does not change which values are in the middle.

### Worked -> Faded Practice + Misconception Repair

#### Worked example (every step explained)

Five delivery times in minutes: **10, 14, 9, 12, 40**.

| Step | Action | Why |
| --- | --- | --- |
| 1 | $n = 5$ | The count decides both the divisor and the middle position. |
| 2 | $\sum x_i = 10+14+9+12+40 = 85$ | The mean needs the whole total. |
| 3 | $\bar{x} = 85/5 = 17$ | Share the total equally over 5 deliveries. |
| 4 | Sort: 9, 10, 12, 14, 40 | "Middle" only has meaning in sorted order. |
| 5 | $n$ is odd, so take position $(5+1)/2 = 3$ | Two values lie on each side. |
| 6 | Median = **12** | This is the value at that position. |

Check the meaning: four of the five deliveries were faster than the mean of 17.

The mean as a reusable function:

```python
def mean(data):
    total = 0                      # set up before the loop
    for value in data:             # visit every value once
        total = total + value      # this is the Σ step
    return total / len(data)       # divide after the loop ends
```

#### Faded practice 1: by hand

> [!question] Fill the blanks  
> Data: **22, 18, 65, 20, 19, 24**
>
> 1. $n = 6$
> 2. $\sum x_i =$ ____
> 3. $\bar{x} =$ ____ / ____ $=$ ____
> 4. Sorted: ____
> 5. $n$ is even, so average the values at positions ____ and ____. Median = ____
> 6. Number of values below the mean: ____

> [!check]- Answer & Why
>
> - Total = **168**, because every value enters the sum, including 65.
> - Mean = 168 / 6 = **28**.
> - Sorted: 18, 19, 20, 22, 24, 65.
> - Positions **3 and 4** hold 20 and 22, so the median is **21**. With an even count, no single value sits in the middle.
> - **Five** values are below 28. The single large value pulled the mean above all the others.

#### Faded practice 2: the median in code

New tools:

- `sorted(data)` gives a new list in increasing order.
- `//` divides and drops the remainder, so `5 // 2` is 2.
- `%` gives the remainder, so `5 % 2` is 1 and `6 % 2` is 0.

> [!question] Complete the function
>
> 
>
```python
def median(data):
    ordered = ______(data)
    n = len(ordered)
    middle = n // 2
    if n % 2 == 1:                 # odd count
        return ordered[______]
    return (ordered[______] + ordered[______]) / 2
```

> [!check]- Answer & Why
>
> 
>
```python
def median(data):
    ordered = sorted(data)
    n = len(ordered)
    middle = n // 2
    if n % 2 == 1:
        return ordered[middle]
    return (ordered[middle - 1] + ordered[middle]) / 2
```
>
> For 5 items, `middle` is 2, which is the **third** item because Python starts at 0. For 6 items, `middle` is 3, so positions 2 and 3 are the third and fourth items. If you forget `sorted`, you get whatever happened to be recorded in the middle.

#### Spiral back: test a claim with a simulation loop

This script uses your `mean` and `median` functions, so place them above it. `random.randint(1, 10)` draws a whole number from 1 to 10, `append` adds an item to a list, and `data + [100]` makes a new list with 100 on the end.

```python
import random

random.seed(7)
trials = 10000
mean_moved_more = 0
for t in range(trials):
    data = []
    for k in range(5):
        data.append(random.randint(1, 10))
    with_big = data + [100]
    mean_change = mean(with_big) - mean(data)
    median_change = median(with_big) - median(data)
    if mean_change > median_change:
        mean_moved_more = mean_moved_more + 1
print(mean_moved_more / trials)
```

> [!question] Predict the printed relative frequency  
> What number appears? Would a different seed change it?

> [!check]- Answer & Why  
> It prints **1.0**, and any seed gives the same result.
>
> - The old mean is at most 10. The new mean is at least $(5+100)/6 = 17.5$. So the mean rises by at least 7.5.
> - The median goes from the 3rd sorted value to halfway between the 3rd and 4th. That is a rise of at most $(10-1)/2 = 4.5$.
>
> The simulation shows what happened in 10,000 tries. The arithmetic shows why it **must** happen for this setup. It says nothing about every possible dataset.

#### Misconception 1: "Half the data always lie below the mean"

> [!question] Trace the counter
>
> 
>
```python
data = [3, 4, 5, 6, 7, 65]
m = mean(data)
below = 0
for value in data:
    if value < m:
        below = below + 1
print(m, below / len(data))
```

> [!check]- Answer & Why  
> It prints `15.0 0.8333333333333334`. Five of six values, about 83%, are below the mean.
>
> **Why the belief fails:** the mean is built from the total. Nothing in "add, then divide" counts how many values land on each side.

**The repair:** the median is the one tied to position. At least half the values are **less than or equal to** it, and at least half are **greater than or equal to** it. "Exactly half are below" can still fail when values repeat: in 2, 2, 2, 2, 9 the median is 2 and *nothing* is below it.

#### Misconception 2: "The mean is always a typical value"

> [!question] What is typical here?  
> Six parcels took these numbers of days: **1, 1, 1, 9, 9, 9**. A shop says, "A typical parcel takes 5 days." Do you agree?

> [!check]- Answer & Why  
> No. The mean is 5 and the median is also 5, but **no parcel took 5 days** or anything close to it.
>
> The data form two separate groups. One center number hides that, so report the groups: half took 1 day and half took 9.

**When to use which**

- If the **total** matters, such as planning a budget, the mean is useful because $\bar{x} \times n$ gives the total back.
- If you want the **middle case** and a few huge values are present, the median is usually more informative.
- Do not delete an extreme value just because it is inconvenient. First check whether it is a recording mistake or something that really happened.

### Exit Check (Production & Transfer)

Close the notes above. Answer on paper or in a blank file before opening any key.

> [!question] 1. Produce it  
> For $x_1=5$, $x_2=1$, $x_3=4$, $x_4=100$:
>
> - Find $\sum_{i=2}^{4} x_i$, the mean and the median by hand.
> - Write `mean(data)` and `median(data)` from a blank page, then check your hand results by running them.

> [!check]- Answer & Why
>
> - $\sum_{i=2}^{4} x_i = 1+4+100 = 105$. The loop starts at position 2, so 5 is left out.
> - Mean $= 110/4 = 27.5$.
> - Sorted: 1, 4, 5, 100. Median $= (4+5)/2 = 4.5$.
>
> Your code should:
>
> - Start `total` at 0 before the loop.
> - Divide only after the loop.
> - Sort before picking the middle.
> - Handle odd and even counts separately.
>
> Compare it with the two functions in the practice section.

> [!question] 2. Explain the cause  
> The list is 4, 6, 3, 7, 5, 65. The 65 is changed to 6500. Explain, without just quoting a rule, what happens to the mean and to the median.

> [!check]- Answer & Why  
> The new total is $25 + 6500 = 6525$, so the mean becomes $6525/6 = 1087.5$. The whole size of the changed value goes into the total.
>
> The median stays at 5.5. The changed value was already last in sorted order and is still last, so the two middle values are still 5 and 6.

> [!question] 3. Transfer to a new case  
> Download times in seconds are **2, 2, 2, 20, 20**. A new download takes **26**. A friend says, "Adding a high value always moves the mean more than the median."
>
> - Test the claim.
> - Say what one center number would hide about these downloads.

> [!check]- Answer & Why
>
|  | Before | After | Change |
| --- | --- | --- | --- |
| Mean | $46/5 = 9.2$ | $72/6 = 12$ | 2.8 |
| Median | 2 | $(2+20)/2 = 11$ | 9 |
>
> The claim is **false**. The median moved more, because there is a wide gap right next to the middle. Adding one value shifted the middle position into that gap.
>
> One center number hides the two groups: fast downloads at 2 seconds and slow ones from 20 seconds up. These six values also do not tell you *why* some are slow.

**Gate:** move on when you can do all three unaided. If one fails, redo the matching worked example with new numbers.

### Retention Anchors

**Core primitives**

- **Σ** is an accumulator loop: bottom = start, top = stop, right side = what gets added.
- **Mean** = total ÷ count.
- **Median** = middle of the *sorted* list, averaging the two middle values when the count is even.

**Causal edges**

- Changing any one value changes the total, so it changes the mean.
- Changing a value changes the median only if it affects what sits in the middle.
- A value moved farther and farther out drags the mean without limit. The median's movement stays limited by the nearby middle values.

**Boundary conditions**

- An empty list has no mean or median.
- The mean need not split the data in half.
- Neither center is guaranteed to be typical, or even to be a value in the data.
- The mean does **not** always move more than the median. Gaps near the middle can reverse it.
- A center describes the values you observed. By itself it does not explain them or guarantee what comes next.

**Next:** 4, 5, 6 and 1, 5, 9 have the same mean and median, yet look quite different. Unit ch00.it04 measures that **spread**.
