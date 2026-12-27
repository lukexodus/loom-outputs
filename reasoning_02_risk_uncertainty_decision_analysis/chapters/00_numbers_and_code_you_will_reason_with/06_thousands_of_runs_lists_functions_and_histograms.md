## Thousands of Runs: Lists, Functions and Histograms

### Advance Organizer

**Where you are.** This unit is in Chapter 0, the numbers-and-code toolkit. Later you will judge forecasts and risky bets, and this unit lets you test what a risky rule can produce instead of guessing.

**What you bring:**

- **Mean, weighted mean, median:** the mean is the total divided by the count (a weighted mean lets some values count more), and the median is the middle value once the values are sorted.
- **Chance in code:** `random.random()` draws a number from 0 up to (not including) 1, so `if random.random() < 0.5:` takes the first branch with a 50% chance.

**The problem.** A memo says, "We simulated the plan and it made money." A *simulation* is code that acts out a situation using random draws. One simulated try is one story. You need to see the whole collection of stories.

**Three new tools:** a **function**, a **list of results** and a **histogram**. The code is Python 3.

> [!question] Entry Prediction  
> You start with $100 and flip a fair coin 10 times. After each **heads**, your money is multiplied by 1.5 (up 50%). After each **tails**, it is multiplied by 0.6 (down 40%).
>
> The mean of +50% and −40% is +5%. Imagine 10,000 people each play once.
>
> 1. Will **most** of them finish above $100?
> 2. How sure are you, from 0 to 100?
>
> Write both down before opening the answer.

> [!check]- Answer & Why  
> **No.** In the run shown later, only 3,762 of 10,000 finish above $100, and the median player finishes with about $59.
>
> **Why:** gains and losses *multiply*. One heads and one tails give $1.5 \times 0.6 = 0.9$, a 10% loss, in either order. A player with 5 heads and 5 tails ends with $100 \times 0.9^5 \approx 59.05$ dollars.
>
> Compare your sureness with your result. Feeling sure and being right are separate things, and only a check tells you which you were.

### Concrete-to-Abstract Model

#### Concrete: four players, two flips

Shrink the game to 2 flips. The four flip orders come up about equally often, so picture one player for each.

| Player | Flips | Money | Finish |
| --- | --- | --- | --- |
| A | heads, heads | 100 → 150 → 225 | $225 |
| B | heads, tails | 100 → 150 → 90 | $90 |
| C | tails, heads | 100 → 60 → 90 | $90 |
| D | tails, tails | 100 → 60 → 36 | $36 |

The mean finish is $(225+90+90+36)/4 = 110.25$ dollars. The median is $90.

The mean says the group gained. Yet three of the four players lost. Player A's large win lifts the mean, but B, C and D do not receive any of it.

#### Representational: from one run to a picture

A **function** is a named block of instructions that you write once and use many times. Using it is called **calling** it.

```python
def play_once(rounds):              # name, and the input it needs
    money = 100                     # every run starts fresh
    for step in range(rounds):
        if random.random() < 0.5:
            money = money * 1.5     # heads
        else:
            money = money * 0.6     # tails
    return money                    # hand the result back
```

- `def` defines the function. Nothing runs until you call it, as in `play_once(10)`.
- `rounds` is a **parameter**: a variable that receives the value you put in the brackets.
- `return` hands a value back to whoever called, so it can be stored. `print` only shows a value on screen.

A **list** is one variable holding many values in order. `results = []` makes an empty list, and `results.append(x)` adds `x` to its end. A tally counter remembers only *how many*. A list of results remembers *every value*, so you can ask new questions later.

```mermaid
flowchart LR
    L["for loop: repeat 10,000 times"] --> F["play_once: one full run"]
    F -->|returns one number| R["list of results"]
    R --> M["middle: median and mean"]
    R --> E["extremes: lowest and highest"]
    R --> B["count results in each bin"]
    B --> H["histogram: spread and shape"]
```

#### The histogram

A **bin** is a range of values, such as "from 0 up to 100". A **histogram** draws one bar per bin, and the bar's height is the number of results that landed there. The overall pattern of which values turn up, and how often, is called the **distribution**.

Here are 10,000 runs of the 10-flip game:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 290" width="100%" role="img" aria-label="Histogram of 10,000 final money amounts" style="max-width:520px">  
 <title>Final money after 10 flips (svg_diagram)</title>  
 <text x="260" y="16" text-anchor="middle" font-size="13" fill="currentColor">10,000 runs: number of runs per bin (svg_diagram)</text>  
 <line x1="60" y1="240" x2="496" y2="240" stroke="currentColor" />  
 <rect x="64" y="50" width="84" height="190" fill="`#4a7fb5`" />  
 <rect x="150" y="178" width="84" height="62" fill="`#4a7fb5`" />  
 <rect x="322" y="204" width="84" height="36" fill="`#4a7fb5`" />  
 <rect x="408" y="223" width="84" height="17" fill="`#4a7fb5`" />  
 <text x="88" y="70" text-anchor="middle" font-size="12" fill="`#ffffff`">6238</text>  
 <text x="172" y="172" text-anchor="middle" font-size="12" fill="currentColor">2043</text>  
 <text x="278" y="234" text-anchor="middle" font-size="12" fill="currentColor">0</text>  
 <text x="364" y="198" text-anchor="middle" font-size="12" fill="currentColor">1177</text>  
 <text x="450" y="217" text-anchor="middle" font-size="12" fill="currentColor">542</text>  
 <line x1="114" y1="38" x2="114" y2="240" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="5 4" />  
 <text x="114" y="33" text-anchor="middle" font-size="12" fill="currentColor">median 59</text>  
 <line x1="200" y1="78" x2="200" y2="240" stroke="`#c0453a`" stroke-width="2" stroke-dasharray="2 3" />  
 <text x="200" y="72" text-anchor="middle" font-size="12" fill="currentColor">mean 159</text>  
 <text x="106" y="258" text-anchor="middle" font-size="11" fill="currentColor">0 to 100</text>  
 <text x="192" y="258" text-anchor="middle" font-size="11" fill="currentColor">100 to 200</text>  
 <text x="278" y="258" text-anchor="middle" font-size="11" fill="currentColor">200 to 300</text>  
 <text x="364" y="258" text-anchor="middle" font-size="11" fill="currentColor">300 to 400</text>  
 <text x="450" y="258" text-anchor="middle" font-size="11" fill="currentColor">400 and up</text>  
 <text x="278" y="280" text-anchor="middle" font-size="12" fill="currentColor">Final money (dollars)</text>  
</svg>

Read it in three passes:

1. **Middle:** the median is in the tallest bar, below the $100 start.
2. **Spread:** most runs are under $200, but a sizeable group lands above $300.
3. **Extremes:** the last bin is open-ended and hides how far it reaches. Here the highest run is $5,766.50, so always print the lowest and highest too.

The bin from 200 to 300 is empty because 10 flips allow only 11 different finishing amounts, and none falls there.

#### Abstract: the invariant

> **One function call = one possible run. A list of many calls = the collection. The histogram shows the collection's shape.**

Do not expect a symmetric hill with the mean in the centre. This histogram is lopsided, with a long thin stretch of rare, very large values, called a **long tail**. Plot first, then describe the shape you see.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Task:** find what a player of the 10-flip game should be prepared for.

```python
import random
import statistics                      # ready-made mean and median

def play_once(rounds):
    money = 100
    for step in range(rounds):
        if random.random() < 0.5:
            money = money * 1.5
        else:
            money = money * 0.6
    return money

def count_between(values, low, high):  # a tally for one bin
    count = 0
    for value in values:               # visit each item in the list
        if value >= low and value < high:
            count = count + 1
    return count

def show(results):
    print("lowest:", round(min(results), 2))
    print("median:", round(statistics.median(results), 2))
    print("mean:", round(statistics.mean(results), 2))
    print("highest:", round(max(results), 2))
    for low in [0, 100, 200, 300]:
        n = count_between(results, low, low + 100)
        print(low, "to", low + 100, ":", n, "#" * (n // 200))
    n = count_between(results, 400, 1000000)
    print("400 and up :", n, "#" * (n // 200))

random.seed(7)
for i in range(5):                     # five single runs first
    print(round(play_once(10), 2))

results = []                           # create the list BEFORE the loop
for run in range(10000):
    results.append(play_once(10))      # store every result

print("runs:", len(results))           # len = number of items
show(results)
```

**Why each step is there:**

1. `play_once` isolates one run, so each call starts again at $100.
2. `random.seed(7)` fixes the sequence of random draws, so your printout should match the one below. Remove it to get new draws each time.
3. The list is created once, before the loop, so it keeps growing.
4. `"#" * (n // 200)` prints one `#` for every full 200 runs (`//` divides and drops the remainder). This makes a sideways histogram.

**Output:**

```text
369.06
147.62
147.62
147.62
23.62
runs: 10000
lowest: 0.6
median: 59.05
mean: 159.41
highest: 5766.5
0 to 100 : 6238 ###############################
100 to 200 : 2043 ##########
200 to 300 : 0 
300 to 400 : 1177 #####
400 and up : 542 ##
```

**Conclusion:** a typical (median) player ends near $59, and about 62\% end below $100. The mean of $159 is real arithmetic about the group, but it does not describe what a typical player gets.

#### Misconception repair: "One run shows what will happen"

Look at the first five lines of output. **Four of the five** runs finished above $100. Stop there and you would call this a good game. Across 10,000 runs, most finish below $100.

- **One run** shows that a result *can* happen.
- **Many runs** show *how often* results like it happen under your rules.
- **Even many runs** do not tell you which result your one real try will give.

A second trap is reading "the mean is $159" as "I will get about $159". The mean adds up everyone's money and shares it equally on paper. In this game nobody shares: each player keeps only their own run.

#### Faded practice: a bet that can ruin you

Each round, there is a 1 in 10 chance you lose **everything**. Otherwise your money grows by 15%. You play 10 rounds. Fill the three blanks, then add this to the end of the same file.

```python
def risky_once(rounds):
    money = 100
    for step in range(rounds):
        if random.random() < 0.1:
            money = ______            # blank 1
        else:
            money = money * 1.15
    ______ money                      # blank 2

random.seed(7)
results = []
for run in range(10000):
    results.______(risky_once(10))    # blank 3
show(results)
```

> [!question] Fill and predict  
> What goes in the three blanks? Before running it, predict the median: above $100, or below?

> [!check]- Answer & Why  
> **Blanks:** `0`, `return`, `append`.
>
> - `0`: losing everything leaves nothing, and $0 \times 1.15 = 0$, so later growth cannot bring it back. This is **ruin**.
> - `return`: without it the function hands back no number, and the summary fails.
> - `append`: this stores each run in the list.
>
> **Results:** the median is **$0**. There are 6,525 runs in the lowest bin (all of them at $0) and 3,475 runs at $404.56. The mean is **$140.58**.
>
> **Why:** to keep any money you must avoid the loss 10 times running, $0.9^{10} \approx 0.35$, or about 35% of runs. Those survivors are rich enough to pull the mean above $100, while most players have nothing. The first five entries in the list are 0, 0, 0, 0 and 404.56.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In the coin game, why is the mean far above the median? Use the words "multiply" and "rare" in your answer.

> [!check]- Answer & Why  
> Each flip **multiplies** your money, so a run with many heads grows on top of its own earlier growth. **Rare** runs like this reach thousands of dollars. They raise the total, and therefore the mean, a great deal. The median depends on who is in the middle of the sorted list, so making the top results even larger would not move it. The middle player has 5 heads and 5 tails and ends at $59.05.

> [!question] 2. Apply it to a memo  
> A clinic memo says: "We simulated next month once and had vaccine left over. No extra order is needed."
>
> You run the same rules 10,000 times. Each result is doses left at month end (negative means a shortage). The median is 40, the mean is 32, the lowest is −210, and 900 runs are below zero.
>
> What do you tell the manager? What should you not claim?

> [!check]- Answer & Why  
> **Tell them:** one run cannot support "no extra order is needed". In 900 of 10,000 runs, which is 9%, the clinic runs short. The typical month has 40 doses spare, but the worst run was 210 doses short. The mean sitting below the median suggests that some large shortages are pulling it down, and the histogram would show whether there is a long tail on the low side.
>
> **Do not claim:** that next month will have 40 spare, that 210 is the largest shortage possible, or that the real clinic must behave like the code. The runs show what follows from the rules typed into the function, so ask where those rules came from. Whether 9% is acceptable depends on what a shortage would do to patients, which these numbers alone do not settle.

> [!question] 3. Find the bug  
> A colleague writes this and finds that `len(results)` is 1. Why?
>
> 
>
```python
for run in range(10000):
    results = []
    results.append(play_once(10))
```

> [!check]- Answer & Why  
> `results = []` is inside the loop, so every pass throws away the old list and starts an empty one. Only the final run survives, which puts you back to judging from one run. Move `results = []` above the `for` line.

### Retention Anchors

**Core primitives**

- **Function:** a named set of instructions. Here, one call gives one run and `return` hands back its result.
- **List of results:** every result kept, so you can summarise it in several ways.
- **Histogram:** bins along the bottom, counts as bar heights.

**Causal edges**

- More than one run → you can see which results are common and which are rare.
- Gains and losses that multiply → the mean can rise while the median falls.
- A loss to zero under multiplication → no later gain can recover it.

**Boundary conditions**

- The histogram describes your coded rules, which may not match the world.
- The lowest and highest are the extremes **seen in these runs**, not guaranteed limits. With few runs, rare results are easily missed.
- Bin choice changes how the picture looks, so report the median, lowest and highest beside it.

**Reading routine:** middle → spread → extremes → "What rules made these runs?"
