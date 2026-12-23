## Objects That Remember: Your Own fit and predict

### Advance Organizer

**Goal.** You will write a small Python object that learns one number from past data, keeps it, and reuses it on new cases. You will also be able to say what it is holding after every call.

**Prerequisite refresher (ch00.it01, Writing Functions from a Blank File).** A function takes inputs, does its work, and hands a result back with `return`, and you can check that result with `assert`.

**When this procedure applies.** Use it when something must be **learned at one time and used at a later time**. In machine learning, a **model** is a thing that learns from past examples and then makes guesses about new ones.

**One word used throughout.** A **row** is one example, like one line in a data table. Here, one row is one food delivery.

> [!question] Entry Prediction  
> You want to learn the typical delivery time from the morning, then use it in the evening. What do the two `print` lines show? Does the second one use anything from the morning?
>
> 
>
```python
def typical(times):
    total = 0
    for t in times:
        total = total + t
    return total / len(times)

morning = [20, 24, 31]   # minutes
evening = [40, 50]

print(typical(morning))
print(typical(evening))
```

> [!check]- Answer & Why  
> It prints `25.0`, then `45.0`. The second call uses **nothing** from the morning.
>
> The names `total` and `t` exist only while a call is running. The function hands back its result and keeps no record of it. You could save 25.0 in a variable yourself, but with many models and many learned numbers it becomes easy to pass the wrong one. We want the learned number to stay **with the model that learned it**.

---

### Conceptual Why + Worked Example

#### Three ideas, in plain words

**1. Class and instance.** A **class** is a blueprint that describes what an object stores and what it can do. An **instance** is one actual object built from that blueprint, with its own storage. One blueprint can produce many instances.

**2. State stored by a method.** A **method** is a function written inside a class. Inside it, the name `self` means "the particular instance I was called on". Writing `self.mean_ = 25.0` attaches a value to that instance, and the value stays there after the method ends. The values an instance currently holds are its **state**.

**3. fit/predict separation.**

| Method | Its job | Changes the stored state? | Gives back |
| --- | --- | --- | --- |
| `fit` | Learn from past rows | Yes | Nothing |
| `predict` | Use what was learned on new cases | No | One output per case |

#### Worked example: guess the average

Our model is deliberately simple: for every new order, guess the average of past delivery times. A simple model like this is called a **baseline**, something fancier models must beat.

By hand, with past times 20, 24 and 31 minutes:

$$
\text{average} = \frac{20 + 24 + 31}{3} = \frac{75}{3} = 25
$$

Now the same thing as a class. Save it in a file and run it.

```python
class MeanGuesser:                       # the blueprint
    def __init__(self):                  # runs automatically when an instance is made
        self.mean_ = None                # an empty slot (None means "no value yet")

    def fit(self, times):                # LEARN
        total = 0                        # accumulator loop, as before
        for t in times:
            total = total + t
        self.mean_ = total / len(times)  # "self." makes the number survive the call

    def predict(self, orders):           # USE
        assert self.mean_ is not None, "call fit before predict"
        guesses = []
        for order in orders:             # one guess for each order
            guesses.append(self.mean_)   # append adds an item to the end of a list
        return guesses

past_times = [20, 24, 31]                # deliveries already finished
new_orders = ["A104", "A105"]            # not delivered yet, so no times exist

kitchen = MeanGuesser()                  # build one instance
kitchen.fit(past_times)
assert kitchen.mean_ == 25.0
assert kitchen.predict(new_orders) == [25.0, 25.0]
assert kitchen.mean_ == 25.0             # predict left the state alone
```

If the file runs and prints nothing, every `assert` passed.

**Why each choice:**

- `__init__` creates the slot up front, so "not fitted yet" is a state you can test for.
- The underscore at the end of `mean_` is a naming habit meaning "learned from data". The widely used library scikit-learn follows it too.
- `kitchen.fit(past_times)` passes `kitchen` in as `self` for you. It is shorthand for `MeanGuesser.fit(kitchen, past_times)`.
- `predict` receives orders that have no delivery time yet. It has to rely on what `fit` stored.

#### Trace: what is stored after each call

| Line run | `kitchen.mean_` afterwards | Value handed back |
| --- | --- | --- |
| `kitchen = MeanGuesser()` | `None` | the new instance |
| `kitchen.fit(past_times)` | `25.0` | `None` |
| `kitchen.predict(new_orders)` | `25.0` | `[25.0, 25.0]` |

#### The same trace as a picture

```mermaid
flowchart LR
    past["past_times: 20, 24, 31"] -->|"fit WRITES"| state[("kitchen.mean_ = 25.0")]
    new["new_orders: A104, A105"] --> pred["predict"]
    state -->|"predict READS"| pred
    pred --> out["guesses: 25.0, 25.0"]
```

Notice that **no arrow runs from the new orders into `mean_`**.

#### Misconception check: do two instances share what they learned?

> [!question] Predict the state
>
> 
>
```python
lunch = MeanGuesser()
dinner = MeanGuesser()
lunch.fit([20, 24, 31])
dinner.fit([40, 50])
```
>
> After the last line, what are `lunch.mean_` and `dinner.mean_`?

> [!check]- Answer & Why  
> `lunch.mean_` is `25.0` and `dinner.mean_` is `45.0`.
>
> **Refuted:** "Two instances of a class share learned state." Each call to `MeanGuesser()` builds a separate object. When `dinner.fit` runs, `self` means `dinner`, so only `dinner` is written to. The two share the **instructions** (the methods), while each holds its **own values**.
>
| After line | `lunch.mean_` | `dinner.mean_` |
| --- | --- | --- |
| both created | `None` | `None` |
| `lunch.fit(...)` | `25.0` | `None` |
| `dinner.fit(...)` | `25.0` | `45.0` |

---

### Faded Example

Now a model that answers a different question: **was this delivery slower than usual?** It learns the usual time from past rows. Then, for each new time, it answers `True` (slower) or `False`.

> [!question] Fill the three blanks
>
> 
>
```python
class SlowFlagger:
    def __init__(self):
        ______________________            # (1) make the empty slot

    def fit(self, times):
        total = 0
        for t in times:
            total = total + t
        ______________________            # (2) store the learned number

    def predict(self, times):
        assert self.typical_ is not None, "call fit before predict"
        flags = []
        for t in times:
            flags.append(______________)  # (3) True if slower than usual
        return flags

model = SlowFlagger()
model.fit([20, 24, 31])
assert model.predict([22, 40, 50]) == [False, True, True]
assert model.predict([50]) == [True]
```

> [!check]- Answer & Why
>
> 1. `self.typical_ = None`
> 2. `self.typical_ = total / len(times)`
> 3. `t > self.typical_`
>
> Blanks 1 and 2 need `self.` so the value is attached to the instance. Writing only `typical_ = total / len(times)` would create a temporary name that disappears when `fit` ends. Blank 3 compares each new time with the **stored** 25.0.

#### Misconception check: may predict work out its own average?

> [!question] A teammate rewrites predict
>
> 
>
```python
    def predict(self, times):
        total = 0
        for t in times:
            total = total + t
        current = total / len(times)   # average of the NEW times
        flags = []
        for t in times:
            flags.append(t > current)
        return flags
```
>
> After `fit([20, 24, 31])`, what does this return for `[22, 40, 50]`, for `[40, 50]`, and for `[50]`?

> [!check]- Answer & Why
>
| Input | Average used | Rewritten result | Correct result |
| --- | --- | --- | --- |
| `[22, 40, 50]` | about 37.3 | `[False, True, True]` | `[False, True, True]` |
| `[40, 50]` | 45.0 | `[False, True]` | `[True, True]` |
| `[50]` | 50.0 | `[False]` | `[True]` |
>
> **Refuted:** "`predict` may recompute statistics from whatever data it receives." (A **statistic** is a number that summarizes data, such as an average.)
>
> The 40-minute delivery is "slow" in the first batch and "not slow" in the second, although nothing about that delivery changed. A single delivery can never be slower than its own average, so it is never flagged.
>
> Also notice that the first test **passes** with the broken code. A one-item input is a much sharper test.

---

### Boundary Conditions & Failure Modes

#### The main limit: fit trusts whatever you hand it

Separating `fit` from `predict` does **not** check that you gave `fit` the right rows.

> [!question] Which model reports the smaller miss?  
> A **miss** is the gap between a guess and the real time, ignoring the sign. The `+` below joins two lists.
>
> 
>
```python
def average_miss(guesses, actual):
    total = 0
    for i in range(len(guesses)):
        gap = actual[i] - guesses[i]
        if gap < 0:
            gap = -gap
        total = total + gap
    return total / len(guesses)

past_times = [20, 24, 31]
new_orders = ["A104", "A105"]
new_times  = [40, 50]                # known only AFTER delivery

honest = MeanGuesser()
honest.fit(past_times)

leaky = MeanGuesser()
leaky.fit(past_times + new_times)    # wrong rows

print(average_miss(honest.predict(new_orders), new_times))
print(average_miss(leaky.predict(new_orders), new_times))
```

> [!check]- Answer & Why
>
| Model | Stored `mean_` | Misses | Average miss |
| --- | --- | --- | --- |
| `honest` | 25.0 | 15, 25 | **20.0** |
| `leaky` | 33.0 | 7, 17 | **12.0** |
>
> The leaky model **looks better**, and no error appears. It was allowed to learn from the very answers it was then scored on. When real predictions are made, those answers do not exist yet, so the 12.0 describes a situation you will never be in.
>
> Machine learning calls this **data leakage**: information that should have been unavailable gets into the model. Every later prediction from `leaky` uses the contaminated 33.0.

**The rule:** rows used to score a model must not have been used to fit it. Once you have scored, you may refit with those rows to serve future orders, but they can no longer score that refitted model.

#### Other ways it breaks

| Situation | What happens | Why |
| --- | --- | --- |
| `predict` before `fit` | The `assert` stops the program | The slot still holds `None` |
| `fit([])` | `ZeroDivisionError` | There are no rows to average |
| `fit` called twice | The second number **replaces** the first | `total` restarts at 0 and `mean_` is overwritten |
| New conditions, such as much slower traffic | Guesses become poor, with no error | The stored number describes the past |

#### Two ways state really can be shared

The "separate instances" rule assumes that you actually built two instances and stored values through `self`.

```python
lunch = MeanGuesser()
dinner = lunch              # NOT a new instance: a second name for the same one
lunch.fit([20, 24, 31])
dinner.fit([40, 50])
assert lunch.mean_ == 45.0
```

```python
class Log:
    sizes = []              # written outside any method: ONE list for all instances

    def fit(self, times):
        self.sizes.append(len(times))

a = Log()
b = Log()
a.fit([20, 24, 31])
assert b.sizes == [3]       # b never ran fit
```

To keep instances independent, create each with `ClassName()` and set up its slots inside `__init__`.

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before you start.

> [!question] Part A: Write it from a blank file  
> A weather station wants to compare new temperatures with its past record high.
>
> Write a class `RecordKeeper` where:
>
> - `fit(readings)` learns the **highest** past reading and stores it in `record_`. Use a loop, not the built-in `max`.
> - `predict(readings)` returns, for each new reading, the reading minus the record. A negative result means below the record.
> - Calling `predict` before `fit` stops with an `assert`.
>
> Your code must pass:
>
> 
>
```python
north = RecordKeeper()
north.fit([-7, -3, -12])
assert north.record_ == -3
assert north.predict([-1, -5]) == [2, -2]
assert north.predict([-1]) == [2]
assert north.record_ == -3

south = RecordKeeper()
south.fit([4, 9, 6])
assert south.record_ == 9
assert north.record_ == -3
```

> [!check]- Answer & Why
>
> 
>
```python
class RecordKeeper:
    def __init__(self):
        self.record_ = None

    def fit(self, readings):
        highest = readings[0]          # start from a real reading
        for r in readings:
            if r > highest:
                highest = r
        self.record_ = highest

    def predict(self, readings):
        assert self.record_ is not None, "call fit before predict"
        gaps = []
        for r in readings:
            gaps.append(r - self.record_)
        return gaps
```
>
> - Starting with `highest = 0` fails for `[-7, -3, -12]`: no reading beats 0, so you would store a temperature that never happened.
> - `predict` reads `record_` and never assigns to it.
> - `north` and `south` are separate instances, so fitting `south` leaves `north` alone.

> [!question] Part B: A new case to audit  
> This model marks quiz scores as pass or fail. What do the two `print` lines show? What is stored after each call? Fix the bug and write one `assert` that would have caught it.
>
> 
>
```python
class PassMark:
    def __init__(self):
        self.cutoff_ = None

    def fit(self, scores):
        total = 0
        for s in scores:
            total = total + s
        self.cutoff_ = total / len(scores)

    def predict(self, scores):
        self.fit(scores)
        results = []
        for s in scores:
            results.append(s >= self.cutoff_)
        return results

exam = PassMark()
exam.fit([50, 60, 70])
print(exam.predict([40]))
print(exam.cutoff_)
```

> [!check]- Answer & Why  
> It prints `[True]`, then `40.0`.
>
| After call | `exam.cutoff_` |
| --- | --- |
| `PassMark()` | `None` |
| `exam.fit([50, 60, 70])` | `60.0` |
| `exam.predict([40])` | `40.0` |
>
> `predict` calls `self.fit`, which replaces the learned cutoff using the very scores being judged. So a score of 40 passes by being compared with itself.
>
> **Fix:** delete the line `self.fit(scores)`.
>
> **A check that catches it:** `assert exam.predict([40]) == [False]`. It is also worth checking `assert exam.cutoff_ == 60.0` **after** predicting.

> [!question] Part C: Is this score honest?  
> A friend says: "I fitted on all 100 deliveries, then scored on 20 of those same deliveries. My `predict` never changes `mean_`, so the score is honest." Are they right?

> [!check]- Answer & Why  
> No. Their `predict` may be perfectly written, but the 20 scored rows had already shaped `mean_` during `fit`. They should fit on 80 rows and score on the other 20, which `fit` never received.
>
> Check two things separately: **does `predict` leave the state alone**, and **which rows did `fit` receive**?

---

### Retention Anchors

**Decision triggers**

- "Learn now, use later" means a class with `fit` and `predict`.
- A number computed **from data** that the model will reuse belongs in `fit`, stored as `self.name_`.
- Before trusting a score, find the `fit` call and ask which rows went in.

**Invariants** (things that should always be true)

- `predict` reads the learned state and leaves it unchanged.
- The same fitted instance gives the same answer for the same case, whatever else is in the batch. This holds for the models in this unit, which involve no chance.
- Each separately built instance holds its own values.

**Error traps**

| Trap | Symptom |
| --- | --- |
| Forgot `self.` in `fit` | Slot stays `None`, and the `assert` in `predict` fires |
| Recomputed or refitted inside `predict` | Answers depend on the batch, often with no error |
| Passed scoring rows to `fit` | Score looks better than it should, with no error |
| Wrote `b = a` expecting a second model | Fitting one changes "both" |

**Link back and ahead.** `fit` and `predict` are the functions you learned to write in ch00.it01, with one addition: they share memory through `self`. Next, in ch00.it03, you will meet the compact mathematical notation for the kind of adding-up that your loop in `fit` performs.
