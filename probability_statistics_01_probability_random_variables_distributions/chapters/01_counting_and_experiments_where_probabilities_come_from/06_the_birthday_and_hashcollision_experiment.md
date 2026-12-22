## The Birthday and Hash-Collision Experiment

### Advance Organizer

**Where you are.** You are in Chapter 1, where probabilities come from counting and experiments.

**What you need**

- **Trial functions, tallies and seeds:** a function performs one experiment, a loop repeats it and counts successes, and a seed makes the random run repeatable.
- **Product rule:** if a choice is made in stages, multiply the number of options at each stage.
- **Favorable over total:** when all outcomes are equally likely, probability is the number you care about divided by the number possible.

**The problem.** A program files usernames into numbered slots. How likely is it that **two of them land in the same slot**?

**Four words for this unit**

- A **bucket** is one numbered slot.
- A **key** is the thing being filed, such as a username.
- A **hash function** is a rule that turns a key into a bucket number.
- A **collision** (or **match**) is two keys getting the same bucket.

Birthdays have the same structure: people are the keys, and the 365 days are the buckets. We ignore February 29.

> [!question] Entry Prediction  
> A room holds 23 people. Commit to an answer for each before reading on.
>
> 1. In about what share of such rooms do at least two people share a birthday: 6%, 25% or 50%?
> 2. Is that the same as the share of rooms where someone shares **your** birthday (you are one of the 23)?

> [!check]- Answer & Why
>
> 1. About **50%**. There are 253 different pairs of people in the room, and any one of them can produce the match.
> 2. **No.** Only 22 pairs include you, and that share is about **6%**. The sections below build both numbers.

### Concrete-to-Abstract Model

#### Step 1: Run the experiment

One trial fills one room. Each person gets a pseudo-random day, and we ask whether any day has appeared twice.

```python
import random

def has_match(n, buckets):
    seen = []                              # values used so far
    for person in range(n):                # one turn per person
        value = random.randrange(buckets)  # a whole number from 0 to buckets-1
        if value in seen:                  # has someone already got it?
            return True                    # yes: this room has a match
        seen.append(value)                 # no: add it to the list
    return False                           # everyone was different

random.seed(1)
hits = 0
trials = 100000
for t in range(trials):
    if has_match(23, 365):
        hits = hits + 1
print(hits / trials)
```

Run with Python 3.12, this printed `0.50781`: about 50,800 of 100,000 rooms had a match. Other seeds or Python versions may give slightly different digits.

#### Step 2: Shrink it until you can see everything

Take **2 people and 3 possible days** (A, B, C). An **assignment** is one complete list of who got what. There are $3 \times 3 = 9$ of them.

| First person ↓ / Second → | A | B | C |
| --- | --- | --- | --- |
| **A** | **match** | different | different |
| **B** | different | **match** | different |
| **C** | different | different | **match** |

Three of the 9 cells are matches, so the probability is $3/9$.

That division needs a stated condition, called the **all-assignments-equally-likely assumption**: every one of the complete lists has the same chance. It is reasonable when:

- each value is equally likely for each person, **and**
- no one's value influences anyone else's.

In the code, we build this assumption in by calling `randrange` afresh for each person. For real birthdays or a real hash function, it is something to check.

#### Step 3: Count "at least one" the easy way

Now take **3 keys and 5 buckets**. There are $5 \times 5 \times 5 = 125$ assignments.

"At least one match" covers several patterns: keys 1 and 2 match, or 1 and 3, or 2 and 3, or all three. Counting these directly is fiddly.

The opposite group, **no match at all**, is a single pattern:

- key 1 has 5 choices,
- key 2 must avoid it, leaving 4,
- key 3 must avoid both, leaving 3.

So there are $5 \times 4 \times 3 = 60$ no-match assignments. Every assignment either has a match or does not, so $125 - 60 = 65$ have **at least one**. The probability is $65/125 = 0.52$.

This is **"at least one" by counting the complement**: count everything, then remove the cases with none.

#### Step 4: The structure and the invariant

```mermaid
flowchart TD
    A["n keys, N buckets"] --> B["All assignments: N multiplied by itself n times"]
    B --> C["No match: N x (N-1) x ... , n factors"]
    B --> D["At least one match: all minus no-match"]
    C --> D
    D --> E["Divide by all assignments (needs: all equally likely)"]
```

The **invariant** (what stays true whatever the numbers) is:

$$
\text{assignments with a match} = \text{all assignments} - \text{assignments with no match}
$$

With equally likely assignments:

$$
P(\text{at least one match}) = \frac{N^n - N(N-1)\cdots(N-n+1)}{N^n}
$$

Here $N$ is the number of buckets and $n$ is the number of keys.

> [!question] Checkpoint  
> Three keys go into only 2 buckets. Without the formula, how many assignments have no match? What is the probability of a match?

> [!check]- Answer & Why  
> **Zero** assignments have no match, so the probability is **1**. The first two keys can use up both buckets, leaving the third with 0 unused choices: $2 \times 1 \times 0 = 0$. Whenever there are more keys than buckets, a match is forced.

### Worked → Faded Practice + Misconception Repair

#### Worked example: 4 keys, 10 buckets

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Count everything | $10^4 = 10{,}000$ | Each key has 10 choices; repeats are allowed. |
| 2. Count no match | $10 \times 9 \times 8 \times 7 = 5{,}040$ | Each new key must avoid the buckets already used. |
| 3. Count at least one | $10{,}000 - 5{,}040 = 4{,}960$ | What remains has one or more matches. |
| 4. Divide | $4{,}960 / 10{,}000 = 0.496$ | All 10,000 assignments are taken as equally likely. |

**Cross-check:** calling `has_match(4, 10)` in the same 100,000-trial loop with seed 1 gave `0.49559`, close to 0.496.

For large numbers, rearrange the no-match share into small fractions so you never build huge numbers:

$$
\frac{10 \times 9 \times 8 \times 7}{10 \times 10 \times 10 \times 10} = \frac{10}{10} \times \frac{9}{10} \times \frac{8}{10} \times \frac{7}{10} = 0.504
$$

Then $1 - 0.504 = 0.496$. The same method gives these values for 365 days:

| People | Pairs | Probability of some match |
| --- | --- | --- |
| 2 | 1 | 0.0027 |
| 3 | 3 | 0.0082 |
| 22 | 231 | 0.476 |
| 23 | 253 | 0.507 |
| 57 | 1,596 | 0.990 |

#### Faded example: your turn

> [!question] Fill the gaps: 5 keys, 20 buckets
>
> 1. All assignments: $20^{\square} = \square$
> 2. No match: $20 \times 19 \times \square \times \square \times \square = \square$
> 3. At least one match: $\square - \square = \square$
> 4. Probability: $\square$

> [!check]- Answer & Why
>
> 1. $20^5 = 3{,}200{,}000$, since there are five keys with 20 choices each.
> 2. $20 \times 19 \times 18 \times 17 \times 16 = 1{,}860{,}480$, since each key avoids all earlier buckets.
> 3. $3{,}200{,}000 - 1{,}860{,}480 = 1{,}339{,}520$
> 4. $1{,}339{,}520 / 3{,}200{,}000 = 0.4186$
>
> Only 5 keys in 20 buckets already gives about a 42% chance of a collision.

#### Misconception 1: "The chance is about n/365"

This treats each person as claiming one new slice of the calendar, with a single target to hit. Test it at the extreme: with $n = 365$ it says a match is **certain**. But 365 people could all have different birthdays. At $n = 366$ it gives a number above 1, which no probability can be.

The thing that grows quickly is the number of **pairs**, $\binom{n}{2}$. For 23 people:

$$
\binom{23}{2} = \frac{23 \times 22}{2} = 253
$$

But do not replace one shortcut with another: $253/365$ is **not** the answer either. One room can contain several matching pairs, so counting pair by pair counts that room more than once.

#### Misconception 2: "Some pair matches" means "someone matches mine"

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 250" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>Any pair versus pairs that include me (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M130 55L206 110L177 200L83 200L54 110Z M130 55L177 200L54 110L206 110L83 200Z" />  
<path d="M390 55L466 110M390 55L437 200M390 55L343 200M390 55L314 110" />  
<path stroke-dasharray="3 5" opacity="0.3" d="M466 110L437 200L343 200L314 110L466 110L343 200M314 110L437 200" />  
</g>  
<g>  
<circle cx="130" cy="55" r="7" /><circle cx="206" cy="110" r="7" /><circle cx="177" cy="200" r="7" /><circle cx="83" cy="200" r="7" /><circle cx="54" cy="110" r="7" />  
<circle cx="390" cy="55" r="10" /><circle cx="466" cy="110" r="7" /><circle cx="437" cy="200" r="7" /><circle cx="343" cy="200" r="7" /><circle cx="314" cy="110" r="7" />  
</g>  
<g text-anchor="middle">  
<text x="390" y="37">me</text>  
<text x="130" y="232">Any pair: 10 chances</text>  
<text x="390" y="232">Shares mine: 4 chances</text>  
<text x="260" y="18">(svg_diagram) 5 people</text>  
</g>  
</svg>

**Any-pair match** asks whether *some* two people agree on *any* value. **Specific match** asks whether someone hits *one particular* value, mine.

Compare them with 3 people and 5 days:

| Question | Count with none | Probability of at least one |
| --- | --- | --- |
| Any pair | $5 \times 4 \times 3 = 60$ of 125 | $65/125 = 0.52$ |
| Shares mine (my day fixed) | $4 \times 4 = 16$ of 25 | $9/25 = 0.36$ |

In the second row, the other two people only have to avoid **my** day. They may match each other, so each has 4 choices.

For 23 people and 365 days, "shares mine" is $1 - (364/365)^{22} \approx 0.059$. It takes **253 other people** to push it just past one half.

> [!question] Fill the gaps: simulate "shares mine"
>
> 
>
```python
def shares_mine(n, buckets):
    mine = random.randrange(buckets)
    for other in range(____):
        if random.randrange(buckets) == ____:
            return True
    return ____
```

> [!check]- Answer & Why  
> The blanks are `n - 1`, `mine` and `False`. There are `n - 1` people besides me. Each is compared only with `mine`, so no `seen` list is needed. `False` is returned after everyone has been checked without a hit. With `n = 23`, 100,000 trials and seed 1, this gave `0.05877`.

#### Boundary: when the assumption breaks

**Uneven values.** Suppose 2 keys go into buckets A and B, but A is favored 3 to 1. Picture 4 equally likely **tickets**: A, A, A, B. Two keys, each drawing a ticket and putting it back, give $4 \times 4 = 16$ equally likely ticket assignments.

- Both in A: $3 \times 3 = 9$
- Both in B: $1 \times 1 = 1$
- Match: $10/16 = 0.625$

With one ticket per bucket, the match probability is only $2/4 = 0.5$.

For birthdays, give days 0–99 two tickets each and all other days one. This example is invented to show the effect; it is not real birth data.

```python
tickets = list(range(365)) + list(range(100))   # days 0-99 appear twice
value = random.choice(tickets)                  # replaces randrange in has_match
```

With seed 1 and 100,000 rooms of 23, this gave `0.54848`, up from `0.50781`.

It is a proven result that when choices do not influence one another, unevenness never lowers the chance of some match. These examples illustrate that result but do not prove it.

**One choice influences another.** Now the direction depends on the kind of influence.

| Situation (23 people or keys, 365 buckets) | Probability of a match | Reason |
| --- | --- | --- |
| The room includes twins born on the same day | 1 | One value fixes another. |
| Each key is given the next unused bucket | 0 | The rule prevents repeats. |

In both cases, $365^{23}$ equally likely assignments is the wrong description. Change the count or the simulation to match how values are actually produced.

### Exit Check (Production & Transfer)

Work without looking back.

> [!question] 1. Explain the cause  
> Why can 23 people give about a 50% chance of a shared birthday, when 23 is only about 6% of 365?

> [!check]- Answer & Why  
> A match can come from any pair, and 23 people form 253 pairs. Put another way, each new person must avoid **all** the days already used for the room to stay match-free. The ratio $23/365$ ignores these growing restrictions. The figure near 6% answers a different question: whether someone shares one specific person's birthday.

> [!question] 2. New case: access codes  
> A system gives each of 4 users a code from 00 to 99. All assignments are equally likely.
>
> - (a) By hand, find the probability that some two users get the same code.
> - (b) You are one of the 4. Find the probability that someone gets **your** code.

> [!check]- Answer & Why  
> **(a)** All: $100^4 = 100{,}000{,}000$. No match: $100 \times 99 \times 98 \times 97 = 94{,}109{,}400$. At least one: $5{,}890{,}600$. Probability: about **0.0589**.
>
> **(b)** The other three have $100^3 = 1{,}000{,}000$ assignments, and $99^3 = 970{,}299$ avoid your code. That leaves $29{,}701$, so the probability is about **0.0297**.
>
> (a) allows any of 6 pairs to match. (b) allows only the 3 pairs that include you.

> [!question] 3. Write it from a blank file  
> Write a program that estimates 2(a). Then state what result you expect it to be near.

> [!check]- Answer & Why
>
> 
>
```python
import random

def one_trial():
    seen = []
    for user in range(4):
        code = random.randrange(100)
        if code in seen:
            return True
        seen.append(code)
    return False

random.seed(1)
hits = 0
for t in range(100000):
    if one_trial():
        hits = hits + 1
print(hits / 100000)
```
>
> The result should be near **0.059**. The essential parts are a fresh list for each trial, checking before appending, and dividing successes by trials. If `seen` were created outside the function, codes from earlier rooms would leak into later ones.

> [!question] 4. Transfer the counting move  
> You roll a fair six-sided die 4 times, with no roll affecting another. What is the probability of **at least one six**?

> [!check]- Answer & Why  
> All sequences: $6^4 = 1{,}296$. Sequences with no six: $5^4 = 625$. At least one: $671$. Probability: $671/1296 \approx$ **0.518**. The shortcut $4/6$ counts sequences with several sixes more than once.

> [!question] 5. Defend the model  
> The code system is changed so that some codes come up more often than others, with no user's draw affecting another's. What happens to 2(a)? What if the system instead gives out codes in order: 00, 01, 02, 03?

> [!check]- Answer & Why  
> With uneven codes, the chance of a match does not fall, and in general it rises because draws crowd into the favored codes. The count $100 \times 99 \times 98 \times 97$ over $100^4$ no longer applies.
>
> With codes given in order, the chance is **0**, because the rule prevents any user from repeating an earlier code.

**Ready to move on?** You should be able to answer all five and explain each subtraction in words. If question 2 was difficult, redo the 3-person, 5-day table. If question 3 was difficult, rebuild the trial function one line at a time.

### Retention Anchors

**Core primitives**

- **At least one** = all assignments − assignments with none.
- **Any-pair match:** any two may agree. With no match, the choices are $N, N-1, N-2, \ldots$
- **Specific match:** others must hit one chosen value. With no match, each has $N-1$ choices.
- **All assignments equally likely:** this is what permits dividing one count by another here.

**Causal edges**

- More keys → many more pairs → more opportunities for a collision.
- Each used bucket → one fewer safe bucket for the next key.
- Uneven values, without influence between draws → crowding → collision chance does not fall.
- Influence between choices → collisions may become more or less likely.

**Boundary conditions**

- More keys than buckets forces a collision, however values are assigned.
- $n \le N$ does not guarantee that all values differ.
- The formula above applies to equally likely values with no choice influencing another.
- A simulation tests the rules you coded. It does not show that a real calendar or hash function follows those rules.
