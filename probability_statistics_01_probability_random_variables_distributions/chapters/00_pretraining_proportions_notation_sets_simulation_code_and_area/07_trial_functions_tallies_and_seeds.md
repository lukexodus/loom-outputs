## Trial Functions, Tallies and Seeds

### Advance Organizer

**Goal.** By the end you can do four things without help:

1. Write a function that performs one trial and hands back its result.
2. Count how often each result appears.
3. Turn those counts into proportions that add to 1.
4. Repeat a run exactly.

**Refresher (ch00.it06).** Your first trial loop made a pseudo-random draw many times, added 1 to a success counter when a condition held, and divided that counter by the number of trials.

**When to use this procedure.** Your earlier loop answered one yes-or-no question, such as "did I roll a six?". Use a **tally** when you want a count for *every* possible result from the same run.

> [!question] Entry Prediction  
> A script rolls a simulated die 6,000 times. The die generator has no preference for any face.
>
> 1. Will each face appear exactly 1,000 times?
> 2. If you add a line that makes the run repeatable, will the counts be closer to 1,000?
>
> Write down both guesses and a reason for each.

> [!check]- Answer & Why
>
> 1. **Almost certainly not.** "No preference" describes how each roll is made. It does not force the totals to come out even, and no roll adjusts itself to make up for earlier ones.
> 2. **No.** Making a run repeatable means you get the *same* counts again. It does not move those counts toward 1,000.
>
> You will see both in real output below.

### Conceptual Why + Worked Example

#### Start with 12 rolls, by hand

Here are the first 12 rolls from the program you are about to build:

`3, 2, 4, 6, 1, 1, 5, 1, 3, 5, 1, 5`

A **tally** is one counter for each possible result. Read the rolls from left to right, and for each one add 1 to the matching counter.

| Face | 1 | 2 | 3 | 4 | 5 | 6 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Count | 4 | 1 | 2 | 1 | 3 | 1 | 12 |
| Proportion | 4/12 | 1/12 | 2/12 | 1/12 | 3/12 | 1/12 | 12/12 = 1 |

Face 1 appeared four times and face 2 only once, although the generator favors neither.

**Why the proportions add to 1.** Each roll adds exactly 1 to exactly one counter. So the counts add to the number of rolls, $n$. Dividing every count by $n$ gives proportions that add to $n/n = 1$.

#### Three new tools

**1. One-trial function.** In Python, `def` creates a named block of steps. `return` hands a value back to the line that asked for it. Our function does one trial and returns its result (also called its *outcome*).

```python
def roll_die():
    return random.randint(1, 6)   # a whole number from 1 to 6
```

This differs from the $f(x)$ you know from math, where the same input gives the same output. `roll_die()` takes no input and can return a different value each time you call it.

**2. Dictionary tally.** A Python **dictionary** is like a two-column table. The left column holds labels, called **keys**. The right column holds a **value** for each key. Here the key is a face and the value is its count.

```python
tally = {1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0}   # every counter starts at 0
tally[3] = tally[3] + 1                         # "add 1 to the count for face 3"
```

**3. Random seed.** A pseudo-random generator follows a fixed recipe that only looks patternless. A **seed** is a number that sets where the recipe starts. The same start gives the same sequence of draws.

#### How the pieces connect

```mermaid
flowchart LR
    S["random.seed(7)<br/>runs once"] --> G["Generator<br/>follows a fixed recipe"]
    G --> F["roll_die()<br/>returns one face"]
    F --> T["Add 1 to tally[face]"]
    T -->|"more rolls left"| F
    T -->|"all 6,000 done"| P["Each count / 6000"]
```

#### The complete program

```python
import random

def roll_die():                        # one trial
    return random.randint(1, 6)        # return, so the loop can use the value

random.seed(7)                         # once, before any draws
tally = {1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0}   # outside the loop, so counts build up

for i in range(6000):                  # repeat 6,000 times
    face = roll_die()                  # store the result of this one roll
    tally[face] = tally[face] + 1      # count it under its own label

print(tally)
for face in tally:                     # visit each key in turn
    print(face, tally[face] / 6000)    # part over the whole run
```

The line `face = roll_die()` matters. It stores one roll so that both uses of `face` on the next line refer to the same result.

#### Read the output

These numbers come from running the program on Python 3.13. Proportions are rounded to four places.

| Face | 1 | 2 | 3 | 4 | 5 | 6 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Count | 1038 | 1020 | 1000 | 969 | 953 | 1020 | 6000 |
| Proportion | 0.1730 | 0.1700 | 0.1667 | 0.1615 | 0.1588 | 0.1700 | 1.0000 |

**Check the total first.** The counts add to 6,000, so every roll was counted once.

**Misconception: "A fair generator gives every face the same count."** It does not. These counts run from 953 to 1,038. Unequal counts alone do not show that the generator or your code is broken.

#### What the seed does and does not do

Run the program again with seed 7 and you get the same six counts. Change only the seed and you get a different run:

| Seed | Count of face 1 | Proportion | Distance from an even split (1,000) |
| --- | --- | --- | --- |
| 7 | 1038 | 0.1730 | 38 |
| 8 | 988 | 0.1647 | 12 |
| 9 | 1040 | 0.1733 | 40 |
| 10 | 970 | 0.1617 | 30 |

**Misconception: "Fixing the seed makes the estimate more accurate."** Seed 7 misses the even split by 38 *every time you run it*. Repeating it reproduces the miss. A seed helps you debug and lets someone else check your work. It adds no trials and gives the generator no extra fairness.

Seed 8 happened to land closer for face 1. That does not make 8 a better seed. Trying seeds until you like the answer is choosing your result.

### Faded Example

Now flip a coin 2,000 times with seed 12.

> [!question] Fill blanks A to E
>
> 
>
```python
import random

def flip_coin():
    if random.randint(0, 1) == 1:
        ____A____              # hand back the text "heads"
    return "tails"

____B____                      # make the run repeatable with seed 12
tally = ____C____              # one counter per side

for i in range(2000):
    side = flip_coin()
    ____D____                  # count this flip

for side in tally:
    print(side, ____E____)     # proportion
```
>
> Before opening the key, state what the two counts must add to.

> [!check]- Answer & Why
>
> - **A:** `return "heads"`. `print` would only show the word. The loop needs the value handed back.
> - **B:** `random.seed(12)`. It goes once, before the first draw.
> - **C:** `{"heads": 0, "tails": 0}`. The keys must match the returned text exactly, including lowercase letters.
> - **D:** `tally[side] = tally[side] + 1`. It adds to the counter for this flip's result.
> - **E:** `tally[side] / 2000`. The reference whole is all 2,000 flips.
>
> The counts must add to 2,000. On Python 3.13 the run gives 1,005 heads and 995 tails, so the proportions are 0.5025 and 0.4975, which add to 1.

> [!question] One more step  
> Seed 13 gives 999 heads and 1,001 tails. A classmate says, "Use seed 13. It is more accurate." What is wrong with this?

> [!check]- Answer & Why  
> Seed 13 produced one run that happened to land nearer an even split. Picking it *after seeing the result* uses the answer you expected to decide which run to report. In a problem where you do not know the answer, you could not make that choice at all.

### Boundary Conditions & Failure Modes

The rule "proportions add to 1" needs three things: each trial returns **one** result, **every** result is counted, and you divide by the **total number of trials**.

| What goes wrong | What you see | Why | Fix |
| --- | --- | --- | --- |
| Function uses `print` instead of `return` | `KeyError: None` | With nothing returned, Python supplies `None`, which is not a key | Use `return` |
| A possible result has no key | `KeyError` naming that result | There is no counter to add to | List every possible result |
| Code skips results that have no key | Proportions add to less than 1 | Some trials were never counted | Add the missing key |
| Tally created inside the loop | Counts add to 1 | Every pass resets the counters | Create it before the loop |
| `random.seed(7)` inside `roll_die` | All 6,000 rolls are 3 | The recipe restarts before every draw | Seed once, outside |

For the third row, suppose the seed 7 run skipped all sixes. Only 4,980 rolls would be counted, and $4980/6000 = 0.83$.

#### Limits of "same seed, same run"

- **Same order of draws is required.** One extra `roll_die()` call before the loop shifts the sequence. With seed 7, the counts for faces 2 and 3 then become 1,021 and 999.
- **Versions can matter.** Python does not promise that `randint` gives the same seeded sequence in every version. Record the Python version along with the seed.
- **Decimals can be slightly inexact.** A computer may show a total such as `0.9999999999999999`. Check that the whole-number counts add to the number of trials, which is an exact test.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before you start.

> [!question] Unassisted problem: a four-way spinner  
> A spinner has no preference among north, east, south and west. From a blank file, simulate 8,000 spins with seed 31. Include:
>
> 1. A one-trial function that returns the direction.
> 2. A dictionary tally.
> 3. The four proportions.
> 4. A check that no spin was lost.
>
> Then explain how you would show that your run is repeatable.

> [!check]- Answer & Why
>
> 
>
```python
import random

def spin():
    number = random.randint(1, 4)
    if number == 1:
        return "north"
    if number == 2:
        return "east"
    if number == 3:
        return "south"
    return "west"

random.seed(31)
tally = {"north": 0, "east": 0, "south": 0, "west": 0}

for i in range(8000):
    direction = spin()
    tally[direction] = tally[direction] + 1

total = 0
for direction in tally:
    total = total + tally[direction]
    print(direction, tally[direction], tally[direction] / 8000)
print("counted:", total)
```
>
| Direction | north | east | south | west | Total |
| --- | --- | --- | --- | --- | --- |
| Count | 1946 | 1960 | 2021 | 2073 | 8000 |
| Proportion | 0.243250 | 0.245000 | 0.252625 | 0.259125 | 1 |
>
> - **Repeatable:** run the script twice and compare all four counts. They should match.
> - **Unequal counts:** an exact split would be 2,000 each, and lacking preference does not force that.
> - **Different numbers:** a correct program that turns draws into directions another way can give other counts. Judge it by its structure, a total of 8,000, and identical results on a second run.

> [!question] Transfer: check a friend's report  
> A friend simulates 500 deliveries. The function can return `"on time"`, `"late"` or `"cancelled"`. The report shows only this tally: `{"on time": 371, "late": 104}`. The friend writes: "I ran it ten times with seed 5 and got the same numbers, so they are confirmed accurate."
>
> 1. Find both proportions and their sum. What happened?
> 2. Judge the friend's claim.

> [!check]- Answer & Why
>
> 1. $371/500 = 0.742$ and $104/500 = 0.208$, for a sum of $0.95$. The counts total 475, so **25 deliveries are missing**. A likely cause is that the code skipped `"cancelled"` because it had no key, but you need to read the code to confirm this. Add the key and rerun.
> 2. **The claim is wrong.** Ten runs with one seed are the same run shown ten times. They show that the program is repeatable. They say nothing about whether its numbers are close to what happens with real deliveries, or even whether the code is correct. Here the same error repeated all ten times.

### Retention Anchors

**Decision triggers**

| When you need to... | Do this |
| --- | --- |
| Describe one trial | Write a function that uses `return` |
| Count every kind of result | Use a dictionary with one key per result |
| Compare counts with the whole | Divide each by the total number of trials |
| Debug or let someone check a run | Set one seed, once, before any draws |

**Invariants (things that must stay true)**

- One trial adds exactly 1 to exactly one counter.
- The counts add to the number of trials.
- The proportions add to 1, apart from tiny decimal error.

**Error traps**

- **Repeatable is not the same as accurate.**
- **No preference is not the same as equal counts.**
- **Printing a value is not the same as returning it.**
