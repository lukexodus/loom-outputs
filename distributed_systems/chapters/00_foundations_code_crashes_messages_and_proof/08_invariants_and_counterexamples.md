## Invariants and Counterexamples

### Advance Organizer

In the lost update lesson, two workers each added 1 to a shared count, and one addition vanished. You found it by looking at interleavings, which are the different orders in which their steps can happen. In **Deterministic State Machines**, you saw that a system can be described as a state plus commands that change it, with the same ordered log always producing the same state.

This unit answers the next question: **how do you say exactly what "wrong" means, and how do you hunt for it?**

| You already have | This unit adds | Next unit |
| --- | --- | --- |
| State, steps, crashes, messages | A true-or-false check, and the shortest way to break it | Arguing that it can never break |

Protocol design depends on this. A hostile reviewer will ask, "What is always true in your system, and how do you know?"

> [!question] Entry Prediction  
> Workers A and B each add 1 to `count`, which starts at 0. Each one first **reads** `count` into a private variable, then **writes** that value plus 1.
>
> A test picks which worker goes first, lets it finish, then runs the other. The test passes 1000 times out of 1000.
>
> 1. What have you learned about the design?
> 2. How many steps are in the shortest run that ends with the wrong count?

> [!check]- Answer & Why
>
> 1. Only that the orders the test tried work. It can produce just two orders, however many times it runs.
> 2. **Four:** A reads, B reads, A writes, B writes. A wrong count needs both workers to read before either writes, and then both writes must happen.

---

### Intuition to Formalism

#### Concrete: check after every step

Add one bookkeeping field, `done`, which counts the workers that have finished writing. The promise is "every finished worker is reflected in the count," so the check is `count == done`.

| Step | What happens | `count` | `done` | A saw | B saw | `count == done`? |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | start | 0 | 0 | none | none | True |
| 1 | A reads | 0 | 0 | 0 | none | True |
| 2 | B reads | 0 | 0 | 0 | 0 | True |
| 3 | A writes | 1 | 1 | 0 | 0 | True |
| 4 | B writes | 1 | 2 | 0 | 0 | **False** |

Notice step 2. The check is still True, but the damage is already set up: B now holds a value that is about to become out of date. **The step that causes a problem can come before the step where the check turns False.**

#### Representational: every order at once

This diagram shows the orders where A moves first. Orders where B moves first are the mirror image.

```mermaid
graph TD
  S["start: check True"] -->|A reads| R["A holds 0: True"]
  R -->|A writes| W["count 1, done 1: True"]
  R -->|B reads| O["both hold 0: True"]
  W -->|B reads| W2["B holds 1: True"]
  W2 -->|B writes| G["count 2, done 2: True"]
  O -->|either one writes| H["count 1, done 1: True"]
  H -->|the other writes| X["count 1, done 2: FALSE"]
```

There are 6 complete orders in total. In 2 of them the workers take turns politely, and the check holds. In the other 4 it fails.

#### Abstract: three terms

- **Predicate over a state:** a question about one snapshot of the system that answers True or False. `count == done` is one. In code, it is a function that takes the state and returns a Boolean (a True/False value).
- **Invariant:** a predicate that is True in the starting state **and** in every state the design can reach by any sequence of allowed steps. "Reach" means "get to, starting from the beginning."
- **Counterexample trace:** a list of allowed steps, from the start, that ends in a state where the predicate is False.

Write the states along one run as $s_0, s_1, s_2, \dots$, where $s_0$ is the start, and write the predicate as $I$. An invariant claims that for **every** allowed run:

$$
I(s_0),\ I(s_1),\ I(s_2),\ \dots \text{ are all True}
$$

Until you have shown this, your predicate is only a **candidate** invariant. One counterexample trace rejects it for that design.

---

### First-Principles Mechanism & Misconceptions

#### Why one failure outweighs many passes

A design does not describe one run. It describes **all the runs it allows**. Timing, delays, and crashes decide which one you get.

- A test run tries **one** of those runs.
- An invariant makes a claim about **all** of them.

So a single False state settles the question, while passing runs leave the untried orders unexamined.

#### Worked Example: find the shortest violation

**Design:** a client sends one message, "deposit 10". The network may duplicate it, at most once in this model. The server adds 10 each time a copy arrives.

**Step 1: write down the state.** Record whether the client has sent, how many copies are in the network, and the balance. *Why:* the check can only see what is in the state.

**Step 2: list the allowed steps.** `send` (once), `duplicate` (a copy must be in the network), and `deliver` (a copy must be in the network). *Why:* this is where you admit what can go wrong. Leave out `duplicate` and you can never find a duplication bug.

**Step 3: write the predicate.** `balance <= 10`. *Why:* the customer deposited 10 once.

**Step 4: check the start, then all 1-step traces, then all 2-step traces, and so on.** *Why:* the first False you meet then has the fewest possible steps.

| Length | Traces | Highest balance | All True? |
| --- | --- | --- | --- |
| 0 | start | 0 | yes |
| 1 | send | 0 | yes |
| 2 | send, deliver / send, duplicate | 10 | yes |
| 3 | send, duplicate, deliver | 10 | yes |
| 4 | **send, duplicate, deliver, deliver** | **20** | **no** |

**Step 5: stop and report the trace.** A short trace is valuable because every step in it matters, so a reader can see the cause.

#### Let the computer search

This script does the same thing for the two-worker counter. It uses your list-as-queue idea: take the oldest trace first, so shorter traces are checked before longer ones. Save it as `invariant_search.py` and run `python3 invariant_search.py`.

```python
import random

start = {"count": 0, "done": 0,            # shared count, finished workers
         "A_next": "read", "A_seen": None,  # worker A: next action, private copy
         "B_next": "read", "B_seen": None}

def next_steps(s):
    steps = []                             # every (step name, new state) allowed now
    for w in ["A", "B"]:
        new = dict(s)                      # copy, so the old state is untouched
        if s[w + "_next"] == "read":
            new[w + "_seen"] = s["count"]
            new[w + "_next"] = "write"
            steps.append((w + " reads", new))
        elif s[w + "_next"] == "write":
            new["count"] = s[w + "_seen"] + 1
            new["done"] = s["done"] + 1
            new[w + "_next"] = "stop"
            steps.append((w + " writes", new))
    return steps

def count_ok(s):                           # the predicate
    return s["count"] == s["done"]

def polite_test(seed):                     # one worker fully, then the other
    order = random.Random(seed).choice([["A", "B"], ["B", "A"]])
    s, trace = start, []
    for w in order:
        for _ in range(2):                 # its read, then its write
            for name, new in next_steps(s):
                if name.startswith(w):
                    s = new
                    trace.append(name)
                    break
            assert count_ok(s)             # stops the script if False
    return tuple(trace)

def shortest_violation(start, next_steps, predicate):
    queue = [(start, [])]                  # (state, trace that led to it)
    while queue:
        state, trace = queue.pop(0)        # oldest first, so shortest first
        if not predicate(state):
            return trace
        for name, new in next_steps(state):
            queue.append((new, trace + [name]))
    return None                            # no trace breaks the predicate

traces = [polite_test(seed) for seed in range(1000)]
print("passing test runs:", len(traces))
print("different traces tried:", len(set(traces)))
print("search found:", shortest_violation(start, next_steps, count_ok))
```

Output:

```plaintext
passing test runs: 1000
different traces tried: 2
search found: ['A reads', 'B reads', 'A writes', 'B writes']
```

#### Misconception 1: "Many passing runs prove the invariant holds"

> [!question] Predict  
> You change the test to run 1,000,000 times instead of 1000. Can it now find the bug?

> [!check]- Answer & Why  
> **No.** The test never starts the second worker until the first has finished. More runs repeat the same two traces.

**Refute:** 1000 passes, 2 distinct traces, and a 4-step failure that was never tried.

**Repair:** say "no violation was found in the runs I tried." A test that mixes steps randomly would be much better at finding this bug, but passing it would still not show that no bad order exists. In this tiny model, the search can check **every** order, which is a stronger kind of evidence.

#### Misconception 2: "An invariant only needs to hold when the system is idle"

"Idle" means no operation is in progress.

> [!question] Predict  
> Accounts X and Y hold 100 and 0. A transfer of 10 does two separate durable writes: first subtract from X, then add to Y. The predicate is `X + Y == 100`. It is True before and after every completed transfer. Is that enough?

> [!check]- Answer & Why  
> **No.** After the first write, `X + Y` is 90. A program that reads both accounts then sees money missing. If the process crashes then, restarting does not by itself add the 10 to Y. The system becomes idle with the total still wrong.

**Refute:** the trace `subtract from X, crash` has two steps and leaves a permanently false state.

**Repair:** choose whichever is honest for your system.

- **Fix the design:** make both changes take effect together, for example with one transaction commit record and replay after a crash.
- **Fix the predicate:** if money is *supposed* to be in transit, record it in the state and check `X + Y + in_transit == 100` after every step. The design must then also make sure that record survives a crash.

Do not repair it by saying "the check is ignored while busy." A system that is always busy, or stuck halfway, would then pass.

#### Boundary conditions

- **The result is about your model.** If the model has no crash step, a clean search says nothing about crashes.
- **Step size matters.** If you model read-plus-write as one step, the lost update disappears. That is justified only if the real system makes it atomic (no other step can happen in the middle).
- **Coverage is limited.** Checking every order for 2 workers does not show the design works for 3.
- **This simple search needs runs that end.** If steps can repeat forever and nothing is violated, the loop never stops.
- **Some promises are not invariants.** "The parcel is eventually sent" cannot be shown broken by one snapshot, because it might still be sent later.

---

### Contrasting Cases

#### Same predicate, two designs

Replace the plain write with compare-and-set: write only if `count` still equals what you read, otherwise read again. `done` rises only when a write succeeds.

| Design | Predicate | Search result |
| --- | --- | --- |
| Read, then write | `count == done` | Broken in 4 steps |
| Read, then compare-and-set, retry on failure | `count == done` | No violation in any order of 2 workers |

A predicate is not "good" or "broken" on its own. It is an invariant **of a particular design**.

#### Good checks and near misses

| Statement | Verdict | Why |
| --- | --- | --- |
| `balance <= 10` | Usable predicate | Computable from one state |
| "The data should be consistent" | **Not a predicate** | Gives no rule for True or False |
| `balance == 10` | Predicate, **not an invariant** | False at the start, before anything is sent |
| `parcels <= 1` | Can be an invariant, but **weak alone** | A program that never sends anything satisfies it |

#### Faded Example: the crashing shipper

**Design:** a program checks its disk for a "shipped" mark. If there is none, it **sends** a parcel and then **marks** the disk (with fsync). After a crash, it restarts at the check. A sent parcel cannot be recalled.

1. **State (given):** number of parcels sent, whether the mark is on disk, and the program's next action.
2. **Allowed steps (given):** `check`, `send`, `mark`, and `crash+restart` (at most once).
3. **Predicate (given):** `parcels <= 1`.

> [!question] Your steps 4 and 5  
> Find a shortest counterexample trace. Then explain why the crash has to be at that exact point.

> [!check]- Answer & Why  
> `check, send, crash+restart, check, send` (5 steps), giving `parcels = 2`.
>
> The crash must fall **after `send` and before `mark`**. The parcel has left, but the disk holds no evidence of it. A crash before `send` has nothing to duplicate, and after `mark` the restarted program sees the mark and stops.

> [!question] Change the design  
> Now the program does `mark` before `send`. Write a predicate that catches what goes wrong, and give a shortest trace.

> [!check]- Answer & Why  
> Predicate: "if the program has finished, then `parcels == 1`". In code: `not finished or parcels == 1`.
>
> Trace: `check, mark, crash+restart, check` (4 steps). The program sees the mark and finishes with `parcels = 0`.
>
> `parcels <= 1` would miss this. Swapping the two steps traded a duplicate for a missing parcel.

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening any answer.

> [!question] 1. Mechanism recall  
> Define predicate, invariant, and counterexample trace. At which moments must an invariant be True?

> [!check]- Answer & Why
>
> - A **predicate** is a True/False question about one state.
> - An **invariant** is a predicate that is True in every state the design can reach.
> - A **counterexample trace** is a sequence of allowed steps from the start to a state where the predicate is False.
>
> It must be True at the start and after **every** step, including in the middle of operations, because other parts of the system can act there and a crash can stop progress there.

> [!question] 2. Discrimination  
> A room booking system starts with no bookings. Which of these could be a useful invariant? Explain each rejection.
>
> 1. No room has two bookings for the same hour.
> 2. Bookings are handled fairly.
> 3. There is exactly one booking.
> 4. Every request is eventually answered.

> [!check]- Answer & Why  
> Only **1**. It can be computed from the list of bookings in any state.
>
> - **2** is not a predicate until "fairly" is given a True/False rule.
> - **3** is a predicate, but it is False at the start.
> - **4** cannot be shown false by one snapshot, since an unanswered request might still be answered.

> [!question] 3. Novel transfer  
> At a crossroads, the north-south light (NS) starts green and the east-west light (EW) starts red. A controller sends "NS: turn red" and then, without waiting, "EW: turn green". Messages can be delayed and reordered. Each light obeys a message when it arrives.
>
> Write the predicate, give a shortest counterexample trace, and repair the design.

> [!check]- Answer & Why  
> **Predicate:** `not (NS == "green" and EW == "green")`.
>
> **Trace (3 steps):** send NS red, send EW green, deliver EW green. Both lights are now green. It cannot be shorter, because the controller must send both messages before EW green can arrive.
>
> **Repair:** NS sends a confirmation after turning red, and the controller sends EW green only after receiving it. Sending in the right order is not enough, since arrival order can differ. A timeout must not count as confirmation, because silence does not show that NS turned red.
>
> This repair covers the single change described. Repeated light cycles need their own model, with old delayed or duplicated messages included.

> [!question] 4. Spiral link: lost update  
> A teammate changes the compare-and-set counter: when compare-and-set fails, the worker no longer retries. It marks itself done anyway. Is `count == done` still an invariant? Show your evidence.

> [!check]- Answer & Why  
> **No.** Trace: `A reads, B reads, A compare-and-set succeeds, B compare-and-set fails`. The final state has `count = 1` and `done = 2`.
>
> Compare-and-set **detects** that B's value is out of date. It does not perform B's addition. The retry does that.

---

### Retention Anchors

**Primitives**

- **Predicate:** one state in, True or False out.
- **Invariant:** True at the start and in every reachable state.
- **Counterexample trace:** allowed steps from the start to a False state.

**Causal edges**

- Timing and crashes → which run you get.
- One test run → one trace examined.
- Unexamined traces → possible unseen violations.
- Shortest-first search → a first failure with the fewest steps.
- A step missing from the model → bugs the search cannot find.

**Refuted misconceptions**

- ~~"1000 passes prove it."~~ They may repeat the same 2 traces.
- ~~"It only has to hold when idle."~~ Readers and crashes can arrive between steps.

**Habit to keep:** state the predicate, list what can happen, then try to break it with as few steps as possible.
