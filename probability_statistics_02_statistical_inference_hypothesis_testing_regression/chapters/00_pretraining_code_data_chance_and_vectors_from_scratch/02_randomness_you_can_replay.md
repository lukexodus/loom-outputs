## Randomness You Can Replay

### Advance Organizer

**Where you are:** Chapter 0, Unit 2. This is your first tool for reasoning about chance.

**What you bring:** In the last unit you wrote a simulation loop: repeat an action, check a condition, and add to a running count (the *accumulator*).

**Problem solved:** Some chances are hard to work out on paper. You can imitate the chance process in code, try it many times, and count. Here, **chance** means the share of the time something happens over very many tries.

| New term | Plain meaning |
| --- | --- |
| **Pseudo-random draw** | A number made by a fixed recipe that *looks* patternless |
| **Random seed** | The starting point you give that recipe |
| **Relative frequency as a Monte Carlo estimate** | (times it happened) ÷ (times you tried), used as your estimate of the chance. "Monte Carlo" means "by repeated random tries" |

The code is Python 3, and the printed results come from Python 3.12.

---

> [!question] Entry Prediction  
> Maya simulates 100 rolls of two dice to estimate the chance that they total 7. Write down your answers before opening the box.
>
> 1. She runs it 1,000 times with the **same seed**. What will the 1,000 results look like? Is her number now more trustworthy?
> 2. She runs it with **10 different seeds**, first at 100 rolls each, then at 10,000 rolls each. Which group of 10 results will probably agree more closely?

> [!check]- Answer & Why
>
> 1. All 1,000 results are **identical**, and the number is **no more trustworthy**. The same seed replays the same rolls, so she has looked at the same 100 rolls 1,000 times.
> 2. The **10,000-roll** group will probably agree more closely. With more rolls, a short lucky or unlucky stretch is a smaller part of the whole.

---

### Concrete-to-Abstract Model

#### Step 1: A draw and a seed

`import random` loads Python's built-in chance tools. `random.Random(7)` builds a **generator**, a small machine that hands out numbers, and starts it at seed 7. `rng.randint(1, 6)` asks the generator `rng` for a whole number from 1 to 6, including both ends.

```python
import random

a = random.Random(7)
b = random.Random(7)
for i in range(5):
    print(a.randint(1, 6), b.randint(1, 6))
```

```text
3 3
2 2
4 4
6 6
1 1
```

Two separate generators with the same seed march in step. The numbers look patternless, but a fixed recipe determines every one of them. That is why they are called **pseudo**-random ("pseudo" means "seeming").

The seed lets you **replay** a run, so you can find a bug or let someone else check your result. If you give no seed, Python picks a starting point for you, and runs will normally differ.

#### Step 2: From rolls to an estimate

```mermaid
flowchart LR
    S["Seed<br/>(starting point)"] --> G["Generator"]
    G --> D["Pseudo-random draws"]
    R["Your rules<br/>(what one try is)"] --> T["One try"]
    D --> T
    T --> C{"Did it happen?"}
    C -- yes --> H["hits + 1"]
    C -- no --> N["hits unchanged"]
    H --> E["After all tries:<br/>hits ÷ trials = estimate"]
    N --> E
```

The seed decides **which** draws you get. Your rules decide **what question** those draws answer.

#### Step 3: An answer to compare against

For two dice, we can check the simulation by hand. Each die shows each face equally often, and the second die takes no notice of the first. So the 36 pairs below turn up about equally often over very many rolls.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 260" width="360" role="img">  
<title>Two-dice totals grid (svg_diagram)</title>  
<rect x="0" y="0" width="360" height="260" fill="`#ffffff`" />  
<g fill="`#ffd966`"><rect x="290" y="50" width="40" height="32" /><rect x="250" y="82" width="40" height="32" /><rect x="210" y="114" width="40" height="32" /><rect x="170" y="146" width="40" height="32" /><rect x="130" y="178" width="40" height="32" /><rect x="90" y="210" width="40" height="32" /></g>  
<g stroke="`#999999`" fill="none"><path d="M90 50H330M90 82H330M90 114H330M90 146H330M90 178H330M90 210H330M90 242H330M90 50V242M130 50V242M170 50V242M210 50V242M250 50V242M290 50V242M330 50V242" /></g>  
<g font-family="sans-serif" font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="210" y="18">second die (svg_diagram)</text>  
<text x="40" y="150">first die</text>  
<g font-weight="bold"><text x="110" y="42">1</text><text x="150" y="42">2</text><text x="190" y="42">3</text><text x="230" y="42">4</text><text x="270" y="42">5</text><text x="310" y="42">6</text><text x="78" y="71">1</text><text x="78" y="103">2</text><text x="78" y="135">3</text><text x="78" y="167">4</text><text x="78" y="199">5</text><text x="78" y="231">6</text></g>  
<text x="110" y="71">2</text><text x="150" y="71">3</text><text x="190" y="71">4</text><text x="230" y="71">5</text><text x="270" y="71">6</text><text x="310" y="71">7</text>  
<text x="110" y="103">3</text><text x="150" y="103">4</text><text x="190" y="103">5</text><text x="230" y="103">6</text><text x="270" y="103">7</text><text x="310" y="103">8</text>  
<text x="110" y="135">4</text><text x="150" y="135">5</text><text x="190" y="135">6</text><text x="230" y="135">7</text><text x="270" y="135">8</text><text x="310" y="135">9</text>  
<text x="110" y="167">5</text><text x="150" y="167">6</text><text x="190" y="167">7</text><text x="230" y="167">8</text><text x="270" y="167">9</text><text x="310" y="167">10</text>  
<text x="110" y="199">6</text><text x="150" y="199">7</text><text x="190" y="199">8</text><text x="230" y="199">9</text><text x="270" y="199">10</text><text x="310" y="199">11</text>  
<text x="110" y="231">7</text><text x="150" y="231">8</text><text x="190" y="231">9</text><text x="230" y="231">10</text><text x="270" y="231">11</text><text x="310" y="231">12</text>  
</g>  
</svg>

Six of the 36 pairs total 7, so the chance is $\frac{6}{36} = \frac{1}{6} \approx 0.1667$.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: estimate the chance of a total of 7

```python
import random

def estimate_seven(trials, seed):
    rng = random.Random(seed)        # one generator, started once
    hits = 0                         # nothing counted yet
    for trial in range(trials):
        first = rng.randint(1, 6)    # die 1
        second = rng.randint(1, 6)   # die 2: a new draw
        if first + second == 7:
            hits = hits + 1
    return hits / trials             # relative frequency
```

Why each choice matters:

- The generator is built **before** the loop. If you rebuilt it inside with the same seed, every try would repeat the same roll.
- There are **two draws** because the real process has two dice.
- We divide by `trials` so that runs of different lengths can be compared.

Trace of the first five tries with seed 3:

| Try | Die 1 | Die 2 | Total | Hit? | hits | hits ÷ tries so far |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 2 | 5 | 7 | yes | 1 | 1.00 |
| 2 | 5 | 2 | 7 | yes | 2 | 1.00 |
| 3 | 3 | 5 | 8 | no | 2 | 0.67 |
| 4 | 4 | 6 | 10 | no | 2 | 0.50 |
| 5 | 5 | 1 | 6 | no | 2 | 0.40 |

Early on, one roll moves the estimate a lot.

#### Watch the wobble

The **wobble** is how much the estimate changes from one seed to another. We ran `estimate_seven` with seeds 1 to 10 at five different lengths.

| Trials | Lowest of 10 | Highest of 10 | Gap (highest − lowest) |
| --- | --- | --- | --- |
| 10 | 0.0 | 0.4 | 0.4 |
| 100 | 0.10 | 0.20 | 0.10 |
| 1,000 | 0.141 | 0.179 | 0.038 |
| 10,000 | 0.1588 | 0.1744 | 0.0156 |
| 100,000 | 0.16503 | 0.16822 | 0.00319 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 250" width="100%" role="img">  
<title>Estimates from 10 seeds at each number of trials (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="250" fill="`#ffffff`" />  
<line x1="322.5" y1="25" x2="322.5" y2="210" stroke="`#cc0000`" stroke-dasharray="5 4" />  
<g stroke="`#cccccc`"><path d="M110 45H620M110 80H620M110 115H620M110 150H620M110 185H620M110 210H620" /></g>  
<g fill="`#1f5fbf`" fill-opacity="0.6">  
<circle cx="110" cy="45" r="5" /><circle cx="237.5" cy="45" r="5" /><circle cx="365" cy="45" r="5" /><circle cx="620" cy="45" r="5" />  
<circle cx="237.5" cy="80" r="5" /><circle cx="288.5" cy="80" r="5" /><circle cx="314" cy="80" r="5" /><circle cx="326.8" cy="80" r="5" /><circle cx="365" cy="80" r="5" />  
<circle cx="289.8" cy="115" r="5" /><circle cx="305.1" cy="115" r="5" /><circle cx="310.2" cy="115" r="5" /><circle cx="316.6" cy="115" r="5" /><circle cx="324.2" cy="115" r="5" /><circle cx="329.3" cy="115" r="5" /><circle cx="338.2" cy="115" r="5" />  
<circle cx="312.5" cy="150" r="5" /><circle cx="316.4" cy="150" r="5" /><circle cx="320.4" cy="150" r="5" /><circle cx="321.5" cy="150" r="5" /><circle cx="323.8" cy="150" r="5" /><circle cx="326.9" cy="150" r="5" /><circle cx="332.4" cy="150" r="5" />  
<circle cx="320.5" cy="185" r="5" /><circle cx="322" cy="185" r="5" /><circle cx="323.7" cy="185" r="5" /><circle cx="324.5" cy="185" r="5" />  
</g>  
<g font-family="sans-serif" font-size="12" fill="`#111111`">  
<text x="10" y="49">10 trials</text><text x="10" y="84">100</text><text x="10" y="119">1,000</text><text x="10" y="154">10,000</text><text x="10" y="189">100,000</text>  
<g text-anchor="middle"><text x="110" y="228">0.0</text><text x="237.5" y="228">0.1</text><text x="365" y="228">0.2</text><text x="492.5" y="228">0.3</text><text x="620" y="228">0.4</text></g>  
<text x="330" y="20" fill="`#cc0000`">1/6</text>  
<text x="400" y="244">estimate (overlapping dots merge)</text>  
</g>  
</svg>

The dots **tend to** crowd closer to 1/6 as the number of trials grows. This is a tendency, not a promise for every run. With seed 6, 100 trials gave 0.17, but 1,000 trials gave 0.179, which is farther from 1/6.

#### Wrong rules give a steady wrong answer

A tempting shortcut is "two dice total 2 to 12, so draw one number from 2 to 12":

```python
total = rng.randint(2, 12)     # WRONG model of two dice
```

| Trials | Seed 1 | Seed 2 | Seed 3 |
| --- | --- | --- | --- |
| 100 | 0.06 | 0.13 | 0.06 |
| 10,000 | 0.0882 | 0.0886 | 0.0993 |
| 100,000 | 0.09 | 0.08915 | 0.09183 |

The results gather near $\frac{1}{11} \approx 0.0909$, not 0.1667. The shortcut makes all 11 totals equally common. The grid shows they are not: 7 appears six times, while 2 appears once. **More trials answer the coded question more steadily. They cannot repair the question.**

#### Faded Practice

> [!question] Fill the four blanks  
> Estimate the chance of **at least one six** in two rolls. In Python, `A or B` is true when at least one side is true.
>
> 
>
```python
def estimate_six(trials, seed):
    rng = random.Random(______)
    hits = 0
    for trial in range(trials):
        first = rng.randint(1, 6)
        second = ______
        if ______:
            hits = hits + 1
    return ______
```
>
> Then use the grid's rows and columns to find the value your estimates should gather near.

> [!check]- Answer & Why
>
> - `seed`: using the input lets the caller replay or change the run.
> - `rng.randint(1, 6)`: the second die needs its own draw.
> - `first == 6 or second == 6`: we care about the faces, not the total.
> - `hits / trials`: this is the relative frequency.
>
> The "first die is 6" row has 6 pairs. The "second die is 6" column has 6 pairs. The pair (6, 6) is in both, so count it once: $6 + 6 - 1 = 11$. The reference is $\frac{11}{36} \approx 0.3056$.
>
> In our runs, seeds 1, 2, 3 and 7 gave 0.29, 0.32, 0.31 and 0.25 at 100 trials. At 100,000 trials they gave 0.30375, 0.30608, 0.30353 and 0.30409.

#### Misconception 1: "After a run of heads, tails is due"

> [!question] Predict  
> A fair coin has just landed heads three times. Over many such moments, how often is the **next** flip heads: less than half, about half, or more than half?

> [!check]- Answer & Why  
> **About half.** The coin keeps no tally and does nothing to balance the earlier flips. The test below checks this.

Here 1 stands for heads, and `flips.append(x)` adds `x` to the end of a list.

```python
rng = random.Random(1)
flips = []
for i in range(100000):
    flips.append(rng.randint(0, 1))

chances = 0       # times we had just seen three heads
heads_next = 0    # times the following flip was heads
for i in range(3, 100000):
    if flips[i-3] == 1 and flips[i-2] == 1 and flips[i-1] == 1:
        chances = chances + 1
        heads_next = heads_next + flips[i]
print(chances, heads_next, heads_next / chances)
```

```text
12480 6267 0.5021634615384616
```

Seeds 2, 3 and 7 gave about 0.501, 0.507 and 0.494. There is no pull toward tails.

**Then how does an early surplus fade?** It gets **swamped**, not paid back. Suppose you start with 8 heads in 10 flips, and suppose later flips split exactly evenly:

| Total flips | Heads | Heads above half | Share of heads |
| --- | --- | --- | --- |
| 10 | 8 | 3 | 0.8 |
| 1,000 | 503 | 3 | 0.503 |
| 100,000 | 50,003 | 3 | 0.50003 |

The surplus of 3 never goes away. It just becomes tiny compared with the total.

**Boundary:** "No memory" fits coins and dice. It does **not** fit cards dealt without being put back. Once red cards leave the deck, fewer red cards remain.

#### Misconception 2: "Fixing the seed makes the estimate more accurate"

Here are the actual 100-trial results for the total of 7:

| Seed | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Estimate | 0.20 | 0.20 | 0.16 | 0.14 | 0.20 | 0.17 | 0.10 | 0.20 | 0.14 | 0.14 |

Seed 7 gives 0.10 **every time**. It is perfectly repeatable and still well below 0.1667. The seed freezes the luck of one run without removing it.

Seed 6 looks best, but you only know that because you already know the answer. Choosing a seed after seeing the results lets you pick the number you like. **Choose the seed first**, then report the seed, the number of trials and the code.

#### When the model applies, and where it breaks

| Situation | What to expect |
| --- | --- |
| Rules match the real process | More trials tend to bring the estimate closer |
| Rules are wrong (loaded die coded as fair) | A steady answer to the wrong question |
| Very rare happening, few trials | You may get 0.0, which does not show it is impossible |
| Same seed, but the code draws in a different order | Results can change |
| Same seed, different Python version | `randint` is not guaranteed to replay identically |
| Passwords or security | Do not use `random`; its output can be predicted |

---

### Exit Check (Production & Transfer)

Work all three without looking back.

> [!question] 1. Explain the cause  
> A teammate says: "I ran my simulation 50 times with seed 12 and got 0.2431 every time, so it's verified." What has been shown, and what has not? Name two separate checks that would help.

> [!check]- Answer & Why  
> **Shown:** the run can be replayed. The same seed and code produce the same draws, so 50 runs add no new evidence.
>
> **Not shown:** that 0.2431 is close to the true chance, or that the rules are right.
>
> **Check 1 (wobble):** try several seeds and more trials, and see how much the results differ.
>
> **Check 2 (rules):** compare the code with the real process, for example by testing it on a small case you can count by hand. Check 1 alone cannot catch a wrong rule.

> [!question] 2. Produce from a blank page  
> Write `estimate_two_heads(trials, seed)`, which estimates the chance of **at least two heads in three fair coin flips**. Before running it, list the possible results to find the reference value. Then say what you expect at 100 and at 100,000 trials.

> [!check]- Answer & Why
>
> 
>
```python
import random

def estimate_two_heads(trials, seed):
    rng = random.Random(seed)
    hits = 0
    for trial in range(trials):
        heads = 0                      # reset for every try
        for flip in range(3):
            heads = heads + rng.randint(0, 1)
        if heads >= 2:
            hits = hits + 1
    return hits / trials
```
>
> The results are HHH, HHT, HTH, THH, HTT, THT, TTH and TTT. Four of the 8 have at least two heads, so the reference is 0.5.
>
> `heads` must restart inside the outer loop, or flips from earlier tries leak into the current one.
>
> With seeds 1 to 5, this code gave values from 0.49 to 0.59 at 100 trials, and from about 0.498 to 0.504 at 100,000.

> [!question] 3. Transfer: find the flaw  
> A raffle has 5 tickets, and ticket 1 wins. Ana takes a ticket, **keeps it**, and then Ben takes one. A classmate estimates the chance that one of them wins:
>
> 
>
```python
first = rng.randint(1, 5)
second = rng.randint(1, 5)
if first == 1 or second == 1:
    hits = hits + 1
```
>
> With many trials and many seeds, the results gather near 0.36. Is that trustworthy? Explain and fix it.

> [!check]- Answer & Why  
> **No.** The code lets Ben draw the ticket Ana is still holding. It simulates putting Ana's ticket back.
>
> Fix it by redrawing until Ben's ticket is different:
>
> 
>
```python
first = rng.randint(1, 5)
second = rng.randint(1, 5)
while second == first:
    second = rng.randint(1, 5)
```
>
> By hand: Ana has 5 choices and Ben then has 4, giving 20 ordered pairs. Ticket 1 is in 4 pairs as Ana's and 4 as Ben's, so the chance is $\frac{8}{20} = 0.4$.
>
> Agreement across seeds showed that 0.36 was **steady**, not that it answered the right question.

---

### Retention Anchors

**Core primitives**

- **Pseudo-random draw:** made by a fixed recipe and looks patternless.
- **Seed:** the starting point, used to replay a run.
- **Monte Carlo estimate:** hits ÷ trials.

**Causal links**

- Same seed, code and Python version → same draws → same estimate.
- More trials → the wobble **tends** to shrink.
- Wrong rules → a steady wrong answer.
- Fair coin keeps no tally → tails is never "due".

**Boundaries**

- A seed gives repeatability, **not** accuracy.
- An estimate is not the exact chance.
- One longer run can still land farther off than a shorter one.

**Say it in one breath:** *The rules set the question, the seed replays the luck, and more trials tend to thin the luck out.*
