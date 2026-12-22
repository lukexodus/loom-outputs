## Assumptions, Examples and Counterexamples

### Advance Organizer

You can already write a loop that runs many trials and counts successes. Soon you will use counts like these to judge claims about chance. First you need to know what a handful of results can show, and what it cannot.

This unit gives you three tools:

| Tool | Plain meaning | Question it answers |
| --- | --- | --- |
| **Explicit assumption** | A condition the claim depends on, written down | "Under what conditions?" |
| **Counterexample** | One case that meets every condition but breaks an "always" claim | "Is it false?" |
| **Supporting example vs. general argument** | One passing case, compared with a reason that covers every allowed case | "Has it been shown?" |

A **claim** is a sentence that is either right or wrong. An **"always" claim** says something holds for every case in a declared universe (the full collection of cases you are talking about).

> [!question] Entry Prediction  
> A **list** is a collection of items written in square brackets. `len` counts the items. This function is meant to work for any list of numbers.
>
> 
>
```python
def average(numbers):
    total = 0
    for x in numbers:
        total = total + x
    return total / len(numbers)
```
>
> It gives correct answers for `[2, 4, 6]`, `[10]`, `[5, 5, 5, 5]`, `[-3, 3]` and `[1.5, 2.5]`.
>
> Does this show it works for **every** list of numbers? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** Try `[]`, the empty list. The total is `0` and `len` is `0`, so Python divides by zero and stops with `ZeroDivisionError`.
>
> The five tests showed that five particular lists work. None of them had zero items, so they could not reveal what happens with zero items.

### Intuition to Formalism

#### Concrete: the five tests and the sixth

| List | `len` | Result |
| --- | --- | --- |
| `[2, 4, 6]` | 3 | 4.0 ✅ |
| `[10]` | 1 | 10.0 ✅ |
| `[5, 5, 5, 5]` | 4 | 5.0 ✅ |
| `[-3, 3]` | 2 | 0.0 ✅ |
| `[1.5, 2.5]` | 2 | 2.0 ✅ |
| `[]` | **0** | error ❌ |

Now repair the claim by writing down the condition it needs:

> **Assumption:** the list has at least one item.  
> **Claim:** `average` never divides by zero.

This can be shown for every allowed list at once:

1. By the assumption, `len(numbers)` is 1 or more.
2. So `len(numbers)` is never 0.
3. The only division in the function divides by `len(numbers)`.
4. So it never divides by zero.

No step mentions a particular list. That makes it a **general argument**. It shows only what it says: it does not show, for example, that every answer is free of rounding error.

#### Representational: how to judge a claim

```mermaid
flowchart TD
    A["Read the claim"] --> B{"Always, or usually?"}
    B -->|Always| C["Write the universe and assumptions"]
    C --> D{"Is there an allowed case that fails?"}
    D -->|Yes, found one| E["Claim is false"]
    D -->|None found| F{"Reason covers every case, or every case checked?"}
    F -->|Yes| G["Claim is shown under those assumptions"]
    F -->|No| H["Undecided: examples only support it"]
    B -->|Usually| I["State what usually means"]
    I --> J["Judge the share of cases, not one case"]
```

#### Abstract: the invariant rules

- One allowed case that fails makes an "always" claim **false**.
- Passing cases **support** a claim. They cover only themselves.
- To **show** an "always" claim, give a reason that works for every allowed case, or check every case when the list of cases is finite.

#### Worked Example: "squaring never makes a number smaller"

**Claim:** for every number $x$, $x^2 \ge x$. (The symbol $\ge$ means "is at least".)

| Step | Action | Why this step |
| --- | --- | --- |
| 1. State the universe | $x$ is *any* number | You cannot judge a case until you know whether it is allowed |
| 2. Try easy cases | $x = 0, 1, 2, 3, 10$ all pass | This helps you understand the claim, but proves nothing general |
| 3. Try a different *kind* of case | Fraction or decimal: $x = 0.5$ | All five easy cases were whole numbers, so decimals are untested |
| 4. Check the conclusion | $0.5^2 = 0.25$, which is less than $0.5$ | A counterexample must be allowed **and** must fail |
| 5. Verdict | The claim is false | One failure contradicts "every" |

**Repair:** add the assumption $x \ge 1$. Then $x \times x$ means "$x$ copies of the amount $x$". Since you take at least one whole copy of a positive amount, the result is at least $x$. That argument covers every allowed $x$.

The repaired claim is a *new, narrower* claim. The original one is still false.

#### Faded Example: a screening test

A test for an illness **flags** (marks as possibly ill) 9 out of every 10 sick people. It also wrongly flags 1 out of every 10 healthy people.

**Claim:** for any group of people, most flagged people are sick.

Test it on 1,000 people, of whom 10 are sick.

> [!question] Fill in the missing steps
>
> 1. Healthy people: ___
> 2. Sick people flagged: ___
> 3. Healthy people flagged: ___
> 4. Share of flagged people who are sick: ___
> 5. Verdict on the claim, and the condition that was never stated: ___

> [!check]- Answer & Why
>
> 1. $1000 - 10 = 990$ healthy.
> 2. $\frac{9}{10}$ of $10 = 9$.
> 3. $\frac{1}{10}$ of $990 = 99$.
> 4. $\frac{9}{9 + 99} = \frac{9}{108} \approx 8.3\%$. The reference whole is *all flagged people*.
> 5. **False.** The claim never said how common the illness is in the group. When few people are sick, a small share of the many healthy people outnumbers the flagged sick people.
>
> With 500 sick out of 1,000, the same test flags 450 sick and 50 healthy, so $\frac{450}{500} = 90\%$ of flagged people are sick. The claim holds in some groups and fails in others, so "any group" is wrong. Judging a flag while ignoring how common the illness is has a name: **base-rate neglect**.

### First-Principles Mechanism & Misconceptions

**Why the two directions are unequal.** "Always" means "there is no allowed case that fails". Showing one such case settles the matter. A passing case removes only one place where a failure could have been. If other places remain, a failure could be in any of them.

#### Misconception 1: "Many confirming examples prove it"

> [!question] Predict  
> A **prime** is a whole number above 1 that can be divided evenly only by 1 and itself. The formula $n^2 + n + 41$ gives a prime for every $n$ from 0 to 39. That is 40 passes in a row. Must $n = 40$ give a prime?

> [!check]- Answer & Why  
> **Refute:** $40^2 + 40 + 41 = 1681 = 41 \times 41$. It can be divided evenly by 41, so it is not prime.
>
| $n$ | 0 | 1 | 2 | 10 | 39 | **40** |
| --- | --- | --- | --- | --- | --- | --- |
| Result | 41 | 43 | 47 | 151 | 1601 | **1681** |
| Prime? | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
>
> **Repair:** say "it gives a prime for each whole number $n$ from 0 to 39". If all 40 are checked, that narrower claim is shown, because nothing in its universe is left over.

#### Misconception 2: "One counterexample refutes 'usually'"

This function makes 10 draws and counts how many fall below 0.5:

```python
import random

def successes_in_ten(seed):
    random.seed(seed)
    count = 0
    for trial in range(10):
        if random.random() < 0.5:
            count = count + 1
    return count
```

| Seed | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Successes | 5 | 6 | 3 | 6 | 7 | **2** |

> [!question] Predict  
> Seed 5 gives only 2 successes. Which claim does this refute?
>
> - A: "Every run gives at least 3 successes."
> - B: "A run usually gives at least 3 successes."

> [!check]- Answer & Why  
> **Only A.** Seed 5 is one allowed run that fails, which is enough against "every".
>
> "Usually" allows exceptions. Suppose we define it as "more than half of the runs with seeds 0 to 999". Running all 1,000 gives 936 runs with at least 3 successes and 64 with fewer. Since $\frac{936}{1000} = 93.6\%$, claim B holds for those runs despite 64 exceptions.
>
> **Repair:** to judge "usually", first say which cases count and what share is enough. Then count or argue about that share. This result covers seeds 0 to 999, not every possible seed.

**Boundary conditions.** The counterexample rule applies to "always", "every", "never" and "no". ("Never fails" means "always succeeds".) It does not settle "usually", "often" or "about 3 in 10".

**Hidden assumptions in simulations.** When you let `random.random() < 0.3` stand for a 3-in-10 chance in real life, you assume at least that:

- 3 in 10 is the right number for the real situation.
- The real chance stays the same from one trial to the next.
- One trial does not affect another.

Running the loop more times does not test these. You wrote them into the code.

### Contrasting Cases

**Case A (counterexample).** Claim: "The share of group A that is in group B always equals the share of B that is in A."

A school has 5 drummers and 100 students who wear glasses. Exactly 4 students are both.

- Share of drummers who wear glasses: $\frac{4}{5} = 80\%$
- Share of glasses wearers who drum: $\frac{4}{100} = 4\%$

The claim is false. The top number stayed at 4, but the reference whole changed. Swapping the two shares is called the **inversion error**.

**Case B (general argument).** Claim: "If groups A and B have the same size, and that size is not zero, the two shares are equal."

Both shares have the same top number (those in both groups). By assumption, they also have the same bottom number. So they are equal, whatever the groups are.

**Case C (non-example of a counterexample).** Claim: "For every *positive* number $x$, $x + x > x$." Someone offers $x = -3$, since $-6$ is not greater than $-3$.

This breaks no promise. $-3$ is outside the universe, so it is not a counterexample.

| Case | Allowed by the assumptions? | Conclusion fails? | Effect |
| --- | --- | --- | --- |
| A: drummers | Yes | Yes | Refutes the claim |
| B: equal sizes | Covers all allowed cases | No | Shows the claim |
| C: $x = -3$ | **No** | Yes | No effect |

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> In your own words: why can one case refute an "always" claim, while 1,000 passing cases may not prove it?

> [!check]- Answer & Why  
> "Always" says no allowed case fails. One allowed failing case directly contradicts that. The 1,000 passes speak only for those 1,000 cases, so a failure can sit among the unchecked ones. The exception: if those 1,000 are the *whole* universe, checking them all proves the claim.

> [!question] 2. Discrimination  
> Label each as **refuted**, **shown** or **not settled**.
>
> - (a) "Every odd number above 1 is prime." Evidence: 9.
> - (b) "Every number in the set {2, 4, 6, 8} is even." Evidence: all four checked.
> - (c) "My bus is usually on time." Evidence: it was late today.
> - (d) "Every whole number ending in 7 is prime." Evidence: 7, 17, 37 and 47 are prime.

> [!check]- Answer & Why
>
> - (a) **Refuted.** 9 is odd, above 1, and equals $3 \times 3$.
> - (b) **Shown.** The universe is finite and every member was checked.
> - (c) **Not settled.** One late day is compatible with "usually". You need a meaning for "usually" and a record of many days.
> - (d) **Not settled by this evidence.** The four examples only support it. The claim is in fact false, since $27 = 3 \times 9$, and that case is what would refute it.

> [!question] 3. Novel transfer  
> `numbers[0]` would mean the first item of a list. Here is a function that does not use it:
>
> 
>
```python
def largest(numbers):
    best = 0
    for x in numbers:
        if x > best:
            best = x
    return best
```
>
> **Claim:** it returns the largest item of every non-empty list of whole numbers. It passes `[1, 5, 2]`, `[7]`, `[3, 3]`, `[10, 2]` and `[0, 4]`.
>
> (a) List the assumptions. (b) Find a counterexample. (c) Say why the passes missed it. (d) Repair the *code* and argue that the claim now holds.

> [!check]- Answer & Why
>
> - (a) The list has at least one item, and every item is a whole number. Nothing says the numbers are positive.
> - (b) `[-5, -2]` returns `0`, which is not even in the list. The largest item is `-2`.
> - (c) Every tested list had at least one item that was 0 or more. No list made of only negative numbers was tried.
> - (d) Start with `best = numbers[0]`. At the start, `best` is the largest item seen so far. Each loop step keeps that true, because `best` changes only when a larger item appears. After the last item, "seen so far" is the whole list. This reasoning uses no particular list, so it covers all allowed ones.

> [!question] 4. Spiral link: your trial loop  
> From a blank file, write a program that sets seed 0, runs 10 trials, counts draws below 0.3, and prints the counter divided by 10. Then judge this claim: "The printed value is always exactly 0.3." Finally, name one assumption you would need before using this loop to stand for a real situation.

> [!check]- Answer & Why
>
> 
>
```python
import random

random.seed(0)
count = 0
for trial in range(10):
    if random.random() < 0.3:
        count = count + 1
print(count / 10)
```
>
> It prints `0.1`. Seed 0 is a counterexample, so "always exactly 0.3" is **false**. The `0.3` in the condition sets the rule for each draw. It does not force 3 successes in every group of 10.
>
> Any one of these assumptions is enough: 3 in 10 is the right number, it stays the same across trials, or one trial does not affect another.

**Gate:** move on only if you solved 3 and 4 without opening a key. If not, redo the Worked Example with the claim hidden, then try them again.

### Retention Anchors

**Primitives**

- **Explicit assumption:** a condition the claim needs, written down.
- **Counterexample:** meets every assumption *and* breaks the conclusion.
- **Supporting example:** one passing case.
- **General argument:** reasoning that covers every allowed case.

**Causal edges**

- "Always" forbids all failures → one allowed failure refutes it.
- A test covers only its own case → unchecked kinds of case can hide failures.
- A narrower assumption → a new claim, which needs its own argument.
- A changed reference whole → a changed share.

**Refuted**

- ❌ "40 passes prove it." → $n = 40$ broke the prime formula.
- ❌ "One exception kills 'usually'." → Judge the share of cases.
- ❌ "Any strange input is a counterexample." → It must satisfy the assumptions.
- ❌ "A good test means most flags are right." → It depends on how common the illness is.
- ❌ "A-among-B equals B-among-A." → Check each reference whole.
