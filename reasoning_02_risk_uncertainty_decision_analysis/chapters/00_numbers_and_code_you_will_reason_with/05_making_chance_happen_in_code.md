## Making Chance Happen in Code

### Advance Organizer

**Goal.** Write a program that flips a **weighted coin** (one built to favor a side), counts what happens, and estimates the chance of heads from those counts.

**You already have** (from *First Programs: Variables and Loops*) variables, which are named boxes holding values, and `for` loops, which repeat indented lines a set number of times. The examples use Python.

**Use this procedure when** something has two possible results, you can state a chance for one of them, and you want to see how repeated tries might turn out. Examples include a delivery being late or a backup generator failing to start.

**Three new ideas:** a random draw, an `if/else` branch, and a tally counter.

> [!question] Entry Prediction  
> A coin is built to land heads with chance 0.7, so over very many flips about 7 in every 10 are heads. You flip it exactly 10 times. Imagine 100 people each doing this.
>
> How many of the 100 do you think will get **exactly 7 heads**? Write down your number, and how sure you are of it, before opening the answer.

> [!check]- Answer & Why  
> Only **about 27 of the 100**. The other 73 or so get some other count, and about 15 of the 100 get 5 heads or fewer.
>
> The 0.7 is built into each flip. Nothing forces any group of 10 flips to contain 7 heads. (The figure of 27 comes from a calculation you have not met yet.)
>
> If you guessed much higher and felt sure, notice that feeling sure did not make the guess closer. Writing a guess down first lets you check it.

---

### Conceptual Why + Worked Example

#### Start with something you can picture

Put 10 tokens in a bag: 7 marked **H** and 3 marked **T**. Pull one out without looking, note it, **put it back**, and shake.

Each pull has 7 chances out of 10 of giving H. Putting the token back means the next pull starts from the same bag. A program needs the same two things: a fresh, unpredictable pull, and a rule that turns it into H or T.

#### Idea 1: the random draw

A **random draw** is a number the computer picks that you cannot usefully predict.

```python
import random            # load Python's built-in random-number tools
draw = random.random()   # a number from 0 up to, but not including, 1
```

The draws are spread evenly. A stretch covering 70% of the line from 0 to 1 catches about 70% of draws over very many tries. So to get heads with chance 0.7, call every draw **below 0.7** heads.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 190" role="img" aria-label="Number line from 0 to 1, split at 0.7 into heads and tails">  
<title>Splitting the draw line at the weight (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="190" fill="`#ffffff`" />  
<text x="320" y="24" text-anchor="middle" font-family="sans-serif" font-size="15" fill="`#111111`">Where does the draw land? (svg_diagram)</text>  
<rect x="40" y="70" width="392" height="44" fill="`#9ecae1`" stroke="`#111111`" />  
<rect x="432" y="70" width="168" height="44" fill="`#fdd0a2`" stroke="`#111111`" />  
<text x="236" y="58" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#111111`">HEADS: 70% of the line</text>  
<text x="516" y="58" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#111111`">TAILS: the rest</text>  
<circle cx="214" cy="92" r="6" fill="`#111111`" />  
<text x="214" y="135" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">draw 0.31 → H</text>  
<circle cx="516" cy="92" r="6" fill="`#111111`" />  
<text x="516" y="135" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">draw 0.85 → T</text>  
<line x1="432" y1="66" x2="432" y2="152" stroke="`#111111`" stroke-width="3" />  
<text x="432" y="170" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">weight = 0.7</text>  
<text x="40" y="135" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">0</text>  
<text x="600" y="135" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">1</text>  
</svg>

The **weight** is the cut point. Move it right and heads gets more of the line.

#### Idea 2: the `if/else` branch

An **`if/else` branch** makes the program run one set of lines or another, depending on a test.

```python
if draw < weight:      # "<" means "is less than"
    print("H")         # runs when the test is true
else:
    print("T")         # runs when the test is false
```

Exactly one of the two indented lines runs each time. The colons and indentation tell Python which lines belong to which side. A draw of exactly 0.7 is not *less than* 0.7, so it goes to tails.

#### Idea 3: the tally counter

A **tally counter** is a variable that starts at 0 and goes up by 1 each time something happens, like marks on a scorecard.

```python
heads = 0              # before any flips
heads = heads + 1      # take the old value, add 1, store it back
```

#### Worked example by hand

The weight is 0.7. These ten draws are made up to show the method.

| Flip | Draw | Below 0.7? | Result | Heads tally | Tails tally |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.42 | yes | H | 1 | 0 |
| 2 | 0.91 | no | T | 1 | 1 |
| 3 | 0.08 | yes | H | 2 | 1 |
| 4 | 0.77 | no | T | 2 | 2 |
| 5 | 0.69 | yes | H | 3 | 2 |
| 6 | 0.70 | no | T | 3 | 3 |
| 7 | 0.15 | yes | H | 4 | 3 |
| 8 | 0.88 | no | T | 4 | 4 |
| 9 | 0.53 | yes | H | 5 | 4 |
| 10 | 0.99 | no | T | 5 | 5 |

An **estimate** is a figure worked out from evidence, which can be off. Here it is heads out of flips:

$$
\text{estimate} = \frac{\text{heads}}{\text{flips}} = \frac{5}{10} = 0.5
$$

The coin was built with 0.7, yet these ten flips give 0.5. The method was followed correctly. Ten flips are simply too few to pin the figure down.

#### The same steps as a loop

```mermaid
flowchart TD
    A["Set weight and flips<br/>Set heads = 0, tails = 0"] --> B{"Flips left?"}
    B -- yes --> C["Take a fresh random draw"]
    C --> D{"draw < weight?"}
    D -- yes --> E["heads = heads + 1"]
    D -- no --> F["tails = tails + 1"]
    E --> B
    F --> B
    B -- no --> G["Print counts and heads / flips"]
```

#### The complete simulator

A **simulator** is a program that imitates a process so you can watch how it behaves.

```python
import random                  # why: gives us random draws

weight = 0.7                   # why: the chance of heads we build in
flips = 1000                   # why: one place to change the run size
heads = 0                      # why: tallies start empty, BEFORE the loop
tails = 0

for i in range(flips):         # repeat once per flip (i just counts passes)
    draw = random.random()     # why inside: every flip needs a new draw
    if draw < weight:          # why "<": heads owns the line below the weight
        heads = heads + 1
    else:
        tails = tails + 1

estimate = heads / flips       # why after: use the finished tally
print("heads:", heads, "tails:", tails, "flips:", flips)
print("estimated chance of heads:", estimate)
```

Save it as `coin.py` and run `python coin.py` (on some computers, `python3 coin.py`). One possible output is:

```text
heads: 708 tails: 292 flips: 1000
estimated chance of heads: 0.708
```

Your numbers will differ, and will usually change from run to run. Check that `heads + tails` equals `flips`. If it does not, a flip was lost or counted twice.

#### How far off can a run be?

This connects to *Out of How Many?*: a proportion means little until you know the "out of". For this 0.7 coin:

| Flips in one run | Where most runs land (estimate) | How many runs in 100 land there |
| --- | --- | --- |
| 10 | 0.50 to 0.90 | about 92 |
| 100 | 0.61 to 0.79 | about 96 |
| 1,000 | 0.67 to 0.73 | about 95 |

More flips make big misses **rarer**, not impossible. Run your program with `flips` set to 10, several times over, then with 100000, and compare how much the estimate moves.

---

### Faded Example

A courier is assumed to be late with chance 0.2. Each pass of the loop is one delivery.

> [!question] Step 1: trace by hand  
> The draws are 0.05, 0.64, 0.20, 0.19, 0.93. With `weight = 0.2`, which deliveries are late, and what is the estimate?

> [!check]- Answer & Why  
> Late, on time, **on time**, late, on time. That is 2 late out of 5, an estimate of **0.4**.
>
> The third draw, 0.20, is not less than 0.20, so it counts as on time. The estimate is double the built-in 0.2, which can easily happen with only 5 tries.

> [!question] Step 2: fill the five blanks
>
> 
>
```python
import random

weight = 0.2
flips = 500
late = ____              # blank 1
on_time = 0

for i in range(flips):
    draw = random.random()
    if ____:             # blank 2
        late = ____      # blank 3
    else:
        on_time = on_time + 1

print("late:", late, "out of", ____)          # blank 4
print("estimated chance of late:", ____)      # blank 5
```

> [!check]- Answer & Why
>
> 1. `0`, because nothing has been counted yet.
> 2. `draw < weight`, so that "late" owns 20% of the line.
> 3. `late + 1`, which keeps the earlier count and adds one mark.
> 4. `flips`, so a reader knows "out of how many".
> 5. `late / flips`, the share of tries that were late.
>
> Writing `late / on_time` in blank 5 is a common slip. It compares late with on time, when you want late out of **all** deliveries.

---

### Boundary Conditions & Failure Modes

#### Bugs that still print a number

These programs can run without any error message and still be wrong.

| Mistake | What you see | Why |
| --- | --- | --- |
| `heads = 0` placed inside the loop | heads ends as 0 or 1 | The tally is wiped on every pass |
| Draw taken once, before the loop | heads is 0 or equal to `flips` | One draw is reused for every flip |
| `weight = 70` instead of `0.7` | every flip is heads | Every draw is below 70 |
| `>` instead of `<` | estimate near 0.3 | Heads now owns the wrong part of the line |
| `heads = 1` instead of `heads + 1` | heads never exceeds 1 | The old count is thrown away |

#### Limits of the method

- **A fixed weight.** This program uses the same weight on every flip, and no flip affects the next. After five heads in a row, the next draw still has chance 0.7 of heads. Tails is not "due". If one late delivery makes the next more likely, this program does not capture that.
- **The weight is your input.** Running more flips brings the estimate closer to the number you typed, in most runs. It cannot tell you whether 0.2 is right for a real courier.
- **Rare results can vanish.** With `weight = 0.02` and 10 flips, about 82 runs in 100 show **no heads at all**. A count of zero does not show that something cannot happen.

---

### Exit Check (Unassisted Problem & Transfer)

Close the worked example before you start.

> [!question] 1. Build it from a blank file  
> Write a simulator for a coin with chance of heads 0.35. Flip it 2,000 times. Print the heads count, the number of flips, and your estimate. About how many heads do you expect?

> [!check]- Answer & Why
>
> 
>
```python
import random

weight = 0.35
flips = 2000
heads = 0
tails = 0

for i in range(flips):
    draw = random.random()
    if draw < weight:
        heads = heads + 1
    else:
        tails = tails + 1

print("heads:", heads, "out of", flips)
print("estimate:", heads / flips)
```
>
> Expect **around 700** heads, since $0.35 \times 2000 = 700$. A count such as 683 or 721 is ordinary. A count near 1,300 suggests the test is backwards.
>
> Check four things: the tallies start before the loop, the draw is inside it, the test is `draw < weight`, and you divide by `flips`.

> [!question] 2. Transfer: judge a memo  
> A memo asks for approval to rely on a single backup generator. It says: "We simulated 10 start-ups with our program. Failures: 0. The chance of failure is therefore zero."
>
> The program has `weight = 0.02` as the chance of failure. What is wrong, what would you run instead, and what would still be unsettled?

> [!check]- Answer & Why  
> **What is wrong.** The program itself was told that failure has chance 0.02, so it is not zero. About 82 runs in 100 of this size show no failures, so "0 out of 10" is what you would usually see anyway.
>
> **What to run.** Use far more tries, such as `flips = 10000`. Expect somewhere around 200 failures. Report the count, the "out of", and the estimate together.
>
> **What stays unsettled.** Where did 0.02 come from? The simulation only replays that input. It gives no evidence about the real generator, or about whether one failure makes another more likely. For a high-stakes approval, ask for the real test records behind the number.

---

### Retention Anchors

**Reach for this when** you see a two-way result with a stated chance and want to watch what repeated tries can produce.

**The pattern:** set tallies to 0 → loop → fresh draw → `if draw < weight` / `else` → add 1 → divide by the number of tries.

**Always true**

- One flip adds exactly one mark, so `heads + tails == flips` (`==` means "is equal to").
- The estimate lies between 0 and 1.
- The weight is what you put in. The estimate is what one run gave back.

**Traps**

- "Ten flips of a 0.7 coin must give 7 heads." They often do not.
- "Zero in a short run means impossible." It does not.
- "More flips prove my weight is right." They only show how the program behaves with that weight.

**One-line recall:** *Draw, test, tally, divide, and say out of how many.*

Next, you will repeat whole runs thousands of times and see how widely their estimates spread.
