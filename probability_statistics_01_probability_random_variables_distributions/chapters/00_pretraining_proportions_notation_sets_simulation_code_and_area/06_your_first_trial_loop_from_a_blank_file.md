## Your First Trial Loop From a Blank File

### Advance Organizer

**Goal:** starting from an empty file, write a program that makes a random draw many times, counts how often something happens, and divides. You will also predict roughly what it prints **before** you run it.

**What you bring:**

- A proportion is a part divided by a reference whole, so always ask "out of what?"
- You can read short Python one line at a time.
- You can run a Python script and read what it prints.

**When this procedure applies:** you want an *estimate* of how often a yes/no condition is true for something the computer can draw, such as "a die shows 6."

**Three new ideas:**

| Idea | Plain meaning |
| --- | --- |
| **Pseudo-random draw** | A number the computer produces by a fixed internal method that is designed to behave like chance. "Pseudo" means "not truly." |
| **Repeated-trial loop with a condition** | Lines that run again and again. Each pass (one **trial**) makes a draw and asks a yes/no question about it. |
| **Success counter divided by trials** | The number of "yes" passes divided by the total number of passes. "Success" only means "the thing I am counting happened." |

> [!question] Entry Prediction  
> `random.randint(1, 6)` hands back one whole number from 1 to 6. Before reading on, write down what you think this program can print.
>
> 
>
```python
import random

roll = random.randint(1, 6)
sixes = 0
for i in range(10000):          # repeat the indented lines 10,000 times
    if roll == 6:               # is the stored number equal to 6?
        sixes = sixes + 1
print(sixes / 10000)
```

> [!check]- Answer & Why  
> It can print only **1.0** or **0.0**, never something like 0.167.
>
> The draw sits *above* the loop, so it happens once. The name `roll` stores that one number. The loop then looks at the same stored number 10,000 times. If it is a 6, every pass counts (10000 / 10000). If not, no pass counts (0 / 10000).
>
> **Misconception to drop:** "one draw written before the loop gives a new value on every pass." A new value appears only when the `randint` line *runs again*.

### Conceptual Why + Worked Example

**Question:** how often does a die roll come up 6? We build the answer with 1 roll, then 10, then 10,000.

#### Stage 1: one roll

```python
import random                  # load Python's random-number toolbox

roll = random.randint(1, 6)    # draw once and store the result in roll
print(roll)
```

- `=` means "store the right side under the name on the left." It is not an equation to solve.
- `randint(1, 6)` can return 1 **and** 6, so both ends are included.
- Run it a few times. You will normally see the number change from run to run.

**Predict before simulating.** `randint` is built so that none of these numbers is favored. It can hand back six numbers, and one of them is 6. So sixes should make up *about* 1 part in 6, or $1/6 \approx 0.167$.

This shortcut depends on that "no number favored" property. Do not assume it for every situation.

#### Stage 2: ten rolls

One roll cannot tell you *how often*. You need repetition and a running count. You have met this shape before: $\Sigma$ as an accumulator loop. Here each pass adds 1 or adds nothing.

| Piece you will type | What it does |
| --- | --- |
| `for i in range(10):` | Runs the indented block 10 times (`i` numbers the passes 0 to 9) |
| Indentation (4 spaces) | Marks which lines belong to the loop or to the `if` |
| `if roll == 6:` | Runs the lines under it only when the answer is yes |
| `==` | Asks "are these equal?" (a single `=` stores) |
| `sixes = sixes + 1` | Takes the old count, adds 1, stores it back |

The structure of the whole program (diamonds are yes/no decisions):

```mermaid
flowchart TD
    A["BEFORE: import, set trials, set sixes to 0"] --> B{"Any passes left?"}
    B -- yes --> C["INSIDE: draw a new roll"]
    C --> D{"Is roll equal to 6?"}
    D -- yes --> E["Add 1 to sixes"]
    D -- no --> B
    E --> B
    B -- no --> F["AFTER: print sixes divided by trials"]
```

The complete program, with the reason for each line:

```python
import random

trials = 10                        # name it once, so loop and divisor agree
sixes = 0                          # BEFORE the loop: start counting once
for i in range(trials):
    roll = random.randint(1, 6)    # INSIDE: a fresh draw on every pass
    if roll == 6:                  # test this pass's draw
        sixes = sixes + 1          # count it only if the test says yes
print(sixes / trials)              # AFTER: successes out of all passes
```

A **trace** is a pass-by-pass record of what the program holds. Here is one run:

| Pass | `roll` | Is it 6? | `sixes` after the pass |
| --- | --- | --- | --- |
| 1 | 6 | yes | 1 |
| 2 | 1 | no | 1 |
| 3 | 6 | yes | 2 |
| 4 | 6 | yes | 3 |
| 5 | 3 | no | 3 |
| 6 | 5 | no | 3 |
| 7 | 1 | no | 3 |
| 8 | 2 | no | 3 |
| 9 | 2 | no | 3 |
| 10 | 1 | no | 3 |

The program prints `0.3`. Out of what? Out of all **10 passes**, not out of the 6 faces and not out of the 7 non-sixes.

#### Stage 3: ten thousand rolls

Change one line to `trials = 10000`. The loop and the divisor both follow it. Six actual runs at each size printed:

| Trials per run | Outputs from six separate runs |
| --- | --- |
| 10 | 0.0, 0.0, 0.1, 0.1, 0.2, 0.3 |
| 10,000 | 0.1652, 0.167, 0.1649, 0.1662, 0.166, 0.1665 |

Your numbers will differ. In these runs, the small size swung widely and the large size stayed near 0.167.

**Misconception to drop:** "a simulation gives the exact chance." Look at what is even possible:

- With 10 trials the output can only be 0.0, 0.1, 0.2 and so on. It *cannot* equal $1/6$.
- With 10,000 trials, printing exactly $1/6$ would need $10000/6 \approx 1666.67$ sixes. A count is a whole number, so this cannot happen either.

A simulation gives an **estimate** that varies from run to run. The value $1/6$ came from reasoning about the tool, not from the program.

#### The general recipe

$$
\text{estimate} = \frac{\text{passes where the condition was true}}{\text{total passes}}
$$

| Where | What goes there | How often it runs |
| --- | --- | --- |
| **Before** the loop | `import`, `trials`, counter set to 0 | Once |
| **Inside** the loop | draw, then test | Every pass |
| Inside the `if` | add 1 to the counter | Only on "yes" passes |
| **After** the loop | divide and print | Once |

### Faded Example

> [!question] Fill the four blanks  
> **Task:** estimate how often a die roll is **at least 5**, using 10,000 trials.
>
> First predict the rough output. Then fill the blanks and say why each one goes there.
>
> 
>
```python
import random

trials = 10000
wins = ____                      # blank 1
for i in range(trials):
    roll = ____                  # blank 2
    if ____:                     # blank 3
        wins = wins + 1
print(wins / ____)               # blank 4
```

> [!check]- Answer & Why  
> **Prediction:** "at least 5" means 5 or 6. That is 2 of the 6 numbers, so about $2/6 \approx 0.333$. A run should usually land within about 0.015 of that.
>
> 1. `0`: nothing has been counted before the first pass.
> 2. `random.randint(1, 6)`: it is inside the loop, so each pass gets a new draw.
> 3. `roll >= 5`: `>=` means "greater than or equal to," so 5 is included. `roll > 5` would count only 6 and print about 0.167.
> 4. `trials`: the reference whole is every pass made, including the "no" passes.
>
> Five actual runs printed 0.3278, 0.3332, 0.3364, 0.3368 and 0.33.

### Boundary Conditions & Failure Modes

Most of these mistakes produce **no error message**. Python runs the program and prints a wrong number, which is why you predict first. The examples below change the "how often is it 6?" program.

| Mistake | What you see (10,000 passes) | Why |
| --- | --- | --- |
| `sixes = 0` placed **inside** the loop | 0.0 or 0.0001 | Every pass wipes the count, so only the last pass survives |
| Loop runs 1,000 times but you divide by 10,000 | About 0.0167, ten times too small | The divisor is not the number of passes |
| Draw placed **before** the loop | 0.0 or 1.0 | One draw is reused |
| `print` indented inside the loop | A flood of 10,000 lines | It runs every pass instead of once |
| `randint(0, 6)` | About 0.143 | Seven numbers are possible, so you simulated a different die |
| `//` used in place of `/` | 0 | `//` throws away the decimal part |

One trap deserves attention: `randint(1, 6)` **includes** 6, while `range(6)` **stops before** 6 (it gives 0 to 5).

**Limits of the method, even with correct code:**

- It estimates and does not give an exact value.
- A printed `0.0` does not show that something is impossible. A rare thing can simply fail to appear, especially with few trials.
- It describes the draw you coded. A damaged physical die that favors some face is not described by `randint(1, 6)`.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above. Work from an empty file.

> [!question] A. Write it from blank  
> A 20-sided die shows a whole number from 1 to 20, with no number favored. Write a program that estimates how often the roll is **strictly more than 15**, using 10,000 trials.
>
> Write your predicted output on paper **before** running it. Then run it twice.

> [!check]- Answer & Why
>
> 
>
```python
import random

trials = 10000
successes = 0
for i in range(trials):
    roll = random.randint(1, 20)
    if roll > 15:
        successes = successes + 1
print(successes / trials)
```
>
> **Prediction:** "strictly more than 15" means 16, 17, 18, 19 or 20. That is 5 of 20 numbers, or 0.25. A run should usually land within about 0.015 of it.
>
> **Check your structure:** the counter is set before the loop, the draw and test are inside it, and the print is after it. Using `>= 16` is also correct. Using `>= 15` counts six numbers and lands near 0.30.

> [!question] B. New setting: repair a broken inspection program  
> A factory model gives each item a whole number from 1 to 100, with no number favored. An item is faulty if its number is **at most 3**. A coworker wants to estimate how often items are faulty.
>
> 
>
```python
import random

draw = random.randint(1, 100)
for i in range(500):
    bad = 0
    if draw <= 3:
        bad = bad + 1
print(bad / 1000)
```
>
> 1. List every value this can print.
> 2. Name every fault.
> 3. Repair it to use 10,000 items and predict the rough output.

> [!check]- Answer & Why  
> **1.** Only `0.001` or `0.0`. The single draw is either faulty or not. The counter is reset on every pass, so it ends at 1 or 0, and that is divided by 1,000.
>
> **2.** There are three faults:
>
> - The draw is before the loop, so all 500 "items" are the same item.
> - `bad = 0` is inside the loop, so earlier counts are erased.
> - The divisor is 1,000 but the loop makes 500 passes.
>
> **3.**
>
> 
>
```python
import random

trials = 10000
bad = 0
for i in range(trials):
    draw = random.randint(1, 100)
    if draw <= 3:
        bad = bad + 1
print(bad / trials)
```
>
> The faulty numbers are 1, 2 and 3, which is 3 of 100, so expect about 0.03, usually between 0.025 and 0.035. "Success" here counts a bad thing, and the method is unchanged.

> [!question] C. Explain a disagreement  
> Two classmates run the same correct program from part A. One gets 0.2539 and the other 0.2446. Is at least one of them wrong?

> [!check]- Answer & Why  
> No. Each run makes its own draws, so the counts differ. Both are reasonable estimates of 0.25. A result such as 0.80 would be a reason to look for a bug or a wrong prediction.

**You have passed this unit** if you wrote A without looking back, predicted before running, and found all three faults in B.

### Retention Anchors

**Decision trigger:** "How often does this happen?" for something you can draw → loop, draw, test, count, divide.

**Invariants (must always hold):**

- The counter starts at 0 **once**, before the loop.
- A new draw happens **inside** every pass.
- The counter goes up by at most 1 per pass.
- The divisor equals the number of passes, so the result is between 0 and 1.

**Error traps:**

| If you see | Suspect |
| --- | --- |
| Only 0.0 or 1.0 | Draw outside the loop |
| A value near 0 that should not be | Counter reset inside the loop, or `//` |
| A result above 1, or off by a factor like 10 | Divisor differs from the number of passes |
| A result somewhat off your prediction, run after run | Wrong draw range, wrong comparison, or a wrong prediction |

**One sentence to keep:** *Set up once, draw and test every time, divide once, and treat the answer as an estimate.*
