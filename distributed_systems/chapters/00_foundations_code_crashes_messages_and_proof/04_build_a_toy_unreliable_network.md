## Build a Toy Unreliable Network

### Advance Organizer

**Goal.** You will write, from a blank file, a small program that delivers messages badly on purpose: it loses some, copies some, and shuffles their order. You will be able to rerun any bad run exactly, and predict what each receiver ends up remembering.

**What you already have**

- **ch00.it01:** *State* is what a program currently remembers (in variables and dictionaries), and a *handler* is a function that runs for one incoming event and updates that state.
- **ch00.it03:** A network can delay, lose, duplicate, or reorder messages.

**What is new here:** loops over events, a list used as a queue of messages, and random trouble that you can repeat.

**When to use this procedure:** whenever you have written a handler for incoming messages and want to know whether it survives a bad network.

The code is Python 3. To follow along, save it as `toynet.py` and run `python3 toynet.py`.

> [!question] Entry Prediction  
> A sender announces a price of 10, then a new price of 12. The receiver runs this handler for each message that arrives:
>
> 
>
```python
def naive(state, msg):
    state["price"] = msg["price"]
```
>
> The price starts at 0. The network may lose, copy, and reorder messages.
>
> 1. Which final prices are possible?
> 2. If you see a wrong result once, can you make it happen again?

> [!check]- Answer & Why
>
> 1. **0, 10, or 12.** It stays 0 if both messages are lost. It is 10 if the "12" is lost, *or* if a "10" arrives after the "12" (reordered, or a late extra copy). It is 12 if the last message to arrive says 12.
> 2. **In a toy network, yes**, provided all its random choices come from a known starting number. This unit shows how. On a real network you usually cannot.

---

### Conceptual Why + Worked Example

#### Step 1: A list holds the messages in flight

A **list** is an ordered row of items. Each item has a position, and **positions start at 0**.

```python
queue = ["m1", "m2", "m3"]
queue.append("m4")     # add to the end
x = queue.pop(2)       # remove the item at position 2 and hand it back
print(x, queue, len(queue))
```

| After this line | `queue` | `x` |
| --- | --- | --- |
| first line | m1, m2, m3 | none yet |
| `append("m4")` | m1, m2, m3, m4 | none yet |
| `pop(2)` | m1, m2, m4 | m3 |

The last line prints `m3 ['m1', 'm2', 'm4'] 3`, because `len` counts the items in a list.

**Why a list?** A message that has been sent but has not arrived is *in flight*. The list holds all such messages. Programmers call a waiting line a **queue**. A polite queue always serves position 0 first. Ours will serve *any* position, and that is how it reorders.

#### Step 2: A loop handles one network event at a time

A **loop** repeats a block of indented lines.

- `for seed in range(1, 4):` runs the block once each for 1, 2, and 3. The end number is left out.
- `while len(queue) > 0:` runs the block again and again, as long as messages are still waiting.
- `continue` means "skip the rest of this pass and start the next one".

We use `while` for delivery because copies make the number of passes unknown in advance.

```mermaid
flowchart TD
    Q{"Any message waiting?"} -- no --> E["Stop"]
    Q -- yes --> P["Remove one from a random position"]
    P --> D{"Drop it?"}
    D -- yes --> Q
    D -- no --> U{"Duplicate it?"}
    U -- yes --> C["Put it back in the queue"]
    C --> H["Run the receiver's handler"]
    U -- no --> H
    H --> Q
```

#### Step 3: Randomness you can repeat

A computer can produce numbers that *look* random but are calculated from a starting number called the **seed**. The same seed gives the same numbers in the same order.

```python
import random               # load Python's random-number tools
rng = random.Random(26)     # a generator of our own, seeded with 26
a = rng.random()            # next number: at least 0, always below 1
```

With seed 26, the first three numbers are about 0.747, 0.203, 0.205, every time. We use them in two ways:

| Need | Code | Why it works |
| --- | --- | --- |
| Pick a position among `n` messages | `int(rng.random() * n)` | The product is at least 0 and below `n`. `int` chops off the decimals, leaving 0 to `n - 1`. |
| Do something about 2 times in 10 | `rng.random() < 0.2` | About 20% of the numbers fall below 0.2. |

#### Worked example: the whole network

Two receivers, B and C, each get price 10 and then price 12. Each message is a dictionary. `num` is the sender's count: 1 for its first price, 2 for its second.

```python
import random

def deliver_all(messages, receivers, handler, seed, p_drop, p_dup):
    rng = random.Random(seed)                # this run's own generator
    queue = list(messages)                   # a copy, so the original survives
    while len(queue) > 0:                    # one pass = one network event
        i = int(rng.random() * len(queue))   # REORDER: choose any waiting message
        msg = queue.pop(i)
        if rng.random() < p_drop:            # DROP: already removed, so it is gone
            print("drop   ", msg["id"])
            continue
        if rng.random() < p_dup:             # DUPLICATE: it will arrive again
            queue.append(msg)
            print("copy   ", msg["id"])
        handler(receivers[msg["to"]], msg)   # pick the receiver's state by name
        print("deliver", msg["id"], "to", msg["to"])

MESSAGES = [
    {"id": "m1", "to": "B", "num": 1, "price": 10},
    {"id": "m2", "to": "C", "num": 1, "price": 10},
    {"id": "m3", "to": "B", "num": 2, "price": 12},
    {"id": "m4", "to": "C", "num": 2, "price": 12},
]

def naive(state, msg):
    state["price"] = msg["price"]

def run(seed, handler):
    receivers = {"B": {"price": 0, "num": 0},     # fresh state every run
                 "C": {"price": 0, "num": 0}}
    deliver_all(MESSAGES, receivers, handler, seed, 0.2, 0.2)
    print(receivers)

run(26, naive)
```

The handler has the same shape as in ch00.it01. What is new is that the network decides *when* it runs, *how often*, and *whether* it runs at all.

#### The trace for seed 26

Each pass uses one number `a` to pick, one number `b` to decide on dropping, and, only if the message survives, one number `c` to decide on copying.

| Pass | Waiting | `a` × count → position | Picked | `b` | `c` | Result | B | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | m1 m2 m3 m4 | 0.747×4 → 2 | m3 | 0.203 | 0.205 | deliver | **12** | 0 |
| 2 | m1 m2 m4 | 0.601×3 → 1 | m2 | 0.057 | not drawn | drop | 12 | 0 |
| 3 | m1 m4 | 0.776×2 → 1 | m4 | 0.764 | 0.042 | copy, deliver | 12 | **12** |
| 4 | m1 m4 | 0.683×2 → 1 | m4 | 0.503 | 0.635 | deliver | 12 | 12 |
| 5 | m1 | 0.954×1 → 0 | m1 | 0.987 | 0.409 | deliver | **10** | 12 |

The same run as a space-time diagram. The sender sent m1, m2, m3, m4 in that order. Time runs downward.

```mermaid
sequenceDiagram
    participant A as Sender
    participant B
    participant C
    A->>B: m3, price 12
    A-xC: m2, price 10 (lost)
    A->>C: m4, price 12
    A->>C: m4 again (extra copy)
    A->>B: m1, price 10 (old news arrives last)
```

B ends at **10** and C ends at **12**. C survived a loss only because the lost message was out of date anyway. B was hurt with *nothing lost on its side*.

#### Misconception 1: "A random failure seen once can never be reproduced"

Add a second `run(26, naive)`. It prints the same drop, the same copy, the same order, and the same wrong price. The failure looked random, but every choice came from seed 26. **Write down the seed and you can study the failure as often as you like.**

To hunt for failures, try many seeds and note the ones that end wrong:

```python
for seed in range(1, 101):
    print("seed", seed)
    run(seed, naive)
```

#### Misconception 2: "A handler that works in send order is correct"

In send order (m1, m2, m3, m4), `naive` gives both receivers 12. It passes that test and still fails under seed 26, because it silently assumes **the last message to arrive is the newest one**.

The fix is to decide using information *inside* the message:

```python
def guarded(state, msg):
    if msg["num"] > state["num"]:       # only accept news newer than what I have
        state["num"] = msg["num"]
        state["price"] = msg["price"]
```

`run(26, guarded)` delivers in exactly the same order, because the handler never touches `rng`. That makes it a fair comparison. Now B and C both end at 12: B rejects the late m1, since 1 is not greater than 2.

The guard handles reordering and copies. It **cannot** recover a lost message.

---

### Faded Example

Now count "likes". Each message is one separate like:

```python
LIKES = [{"id": "f1", "to": "B"}, {"id": "f2", "to": "B"}, {"id": "f3", "to": "C"}]
# each receiver starts as {"likes": 0, "seen": {}}

def count(state, msg):
    state["likes"] = state["likes"] + 1
```

> [!question] Fill the gaps  
> **A.** Complete the duplication step of the network:
>
> 
>
```python
if rng.random() < p_dup:
    ________            # A
```
>
> **B.** Complete a handler that counts each like only once. `key in some_dict` is true when the dictionary has that key, and `not in` is the opposite.
>
> 
>
```python
def count_once(state, msg):
    if ________:        # B
        state["seen"][msg["id"]] = True
        state["likes"] = state["likes"] + 1
```
>
> **C.** Run by hand with `p_drop = 0.2` and `p_dup = 0.3`. The generator gives these numbers, in order:  
> `0.742, 0.941, 0.747, 0.908, 0.111, 0.580, 0.432, 0.265, 0.860, 0.329, 0.974`
>
> The first pass is done for you. Continue, then give the final likes for B and C under **both** handlers.
>
| Pass | Waiting | Position | Picked | `b` | `c` | Result |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | f1 f2 f3 | 0.742×3 → 2 | f3 | 0.941 | 0.747 | deliver to C |
| 2 | f1 f2 | ? | ? | ? | ? | ? |

> [!check]- Answer & Why  
> **A.** `queue.append(msg)`. The message is delivered now *and* stays in flight, so it can arrive again. The copy can itself be dropped or copied.
>
> **B.** `msg["id"] not in state["seen"]`. A copy carries the same `id`, so the receiver can recognize it. Two different likes have different ids, so both count.
>
> **C.**
>
| Pass | Waiting | Position | Picked | `b` | `c` | Result |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | f1 f2 | 0.908×2 → 1 | f2 | 0.111 | not drawn | drop |
| 3 | f1 | 0.580×1 → 0 | f1 | 0.432 | 0.265 | copy, deliver to B |
| 4 | f1 | 0.860×1 → 0 | f1 | 0.329 | 0.974 | deliver to B |
>
> - `count`: **B = 2, C = 1**
> - `count_once`: **B = 1, C = 1**
>
> Look closely at `count`. Three likes were sent and the totals add up to 3, so it *looks* right. In fact f2 was lost and f1 was counted twice. Two errors hid each other. `count_once` shows the truth: B received only one distinct like.

---

### Boundary Conditions & Failure Modes

**A seed repeats a run only if everything else is the same.**

| What changed | Why the run can differ | What to do |
| --- | --- | --- |
| The network code draws more, fewer, or reordered numbers | Every later decision gets a different number | Record the code version with the seed |
| Messages, their starting order, or the probabilities | The same number now means something else | Record them too |
| Receiver state left over from an earlier run | The handler starts from different memory | Build fresh state each run |
| Another part of the program also uses `rng` | It uses up numbers | Give the network its own generator |
| A different Python version | Python [documents](https://docs.python.org/3/library/random.html#notes-on-reproducibility) that `random()` repeats its sequence for a seed, but does not promise this for tools such as `shuffle` or `choice` | Build choices from `random()`, as above |

**Where the toy stops matching reality**

- **Real networks have no seed.** The seed controls only the trouble *you* simulate.
- **No clock.** "Delay" here means only "delivered after other messages". There are no timeouts or replies.
- **No crashes.** `seen` and `num` live in process memory. A process crash would erase them, and old messages could be accepted again.
- **Never-ending run.** With `p_dup = 1` and `p_drop = 0`, every message goes back every time, so the loop cannot finish.
- **The number guard assumes one sender** counting upward for that value. Two senders could both use number 2 for different prices.
- **Passing 100 seeds is evidence, not a guarantee.** It says nothing certain about orders those seeds never produced.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Problem 1: Build it from blank  
> Write `deliver_all(messages, receivers, handler, seed, p_drop, p_dup)` in an empty file. It must drop, duplicate, and reorder. Then test it:
>
> 1. Same seed twice gives identical printouts.
> 2. With both probabilities 0, every message is delivered exactly once.
> 3. With `p_drop = 1`, nothing is delivered and the program stops.

> [!check]- Answer & Why  
> Compare your code with the worked example. It needs all of these:
>
| Required piece | What breaks without it |
| --- | --- |
| `rng = random.Random(seed)`, created inside the function | Runs cannot be repeated (test 1) |
| `queue = list(messages)` | The caller's list is emptied, so a second run delivers nothing |
| `while len(queue) > 0` | Added copies may never be handled |
| Random position passed to `pop` | No reordering |
| `continue` after a drop | "Dropped" messages still reach the handler (test 3) |
| `queue.append(msg)` for a copy | No duplication |
>
> Your version may draw its numbers in a different order and still be correct. It will then produce different runs from mine for the same seed.

> [!question] Problem 2: Predict before running  
> Volume settings are sent to two devices. Both start at `{"vol": 0, "num": 0}`.
>
| id | to | num | vol |
| --- | --- | --- | --- |
| k1 | B | 1 | 3 |
| k2 | B | 2 | 7 |
| k3 | C | 1 | 5 |
| k4 | B | 3 | 4 |
>
> Both probabilities are 0.2. Draws happen in the order pick, drop, copy. Seed 299 gives:  
> `0.364, 0.720, 0.013, 0.894, 0.775, 0.680, 0.592, 0.957, 0.595, 0.623, 0.049, 0.086, 0.733, 0.340`
>
> Predict each device's final volume for a "last arrival wins" handler and for a number-guarded handler. Then run it to check.

> [!check]- Answer & Why
>
| Pass | Waiting | Picked | Result |
| --- | --- | --- | --- |
| 1 | k1 k2 k3 k4 | k2 | copy, deliver to B |
| 2 | k1 k3 k4 k2 | k2 | deliver to B |
| 3 | k1 k3 k4 | k3 | deliver to C |
| 4 | k1 k4 | k4 | drop |
| 5 | k1 | k1 | deliver to B |
>
> - Last arrival wins: **B = 3, C = 5**
> - Guarded: **B = 7, C = 5**
>
> The sender's latest setting for B was 4, so **both handlers are wrong for B**. The guarded one holds the newest value that *arrived*. No rule about arrivals can produce a value from a message that never arrived.

> [!question] Transfer: A new case  
> A file server receives two messages from one sender: first "create a file named draft", then "rename it to final". A teammate says this handler is correct because it passed a test in send order. The state starts empty (`{}`).
>
> 
>
```python
def handle(state, msg):
    if msg["kind"] == "create":
        state["name"] = msg["name"]
    elif msg["kind"] == "rename" and "name" in state:   # elif = "otherwise, if"
        state["name"] = msg["name"]
```
>
> 1. List every possible final result when the network can lose, copy, and reorder.
> 2. Which problems give a wrong result even when nothing is lost?
> 3. Redesign the messages and handler. What can still go wrong?
> 4. The teammate later says, "It failed once in the toy network, but it's random, so it's gone." What should have been written down?

> [!check]- Answer & Why
>
> 1. **No name, "draft", or "final".** Losing "create" means a rename alone is ignored, so there is no name.
> 2. **Reordering:** "rename" arrives first and is ignored, then "create" sets "draft". **Duplication:** a late copy of "create" overwrites "final" with "draft".
> 3. Number the messages (create is 1, rename is 2), put the full name in each, start at `{"name": "", "num": 0}`, and accept only newer numbers:
>
>    
>
   ```python
   def handle(state, msg):
       if msg["num"] > state["num"]:
           state["num"] = msg["num"]
           state["name"] = msg["name"]
   ```
>
>    A rename that arrives first now works, and the older create is then rejected. Loss remains: without the rename the name stays "draft", and without both it stays empty.
> 4. The **seed**, plus the code version, the messages in their starting order, the probabilities, and the starting state. With those, the run can be repeated.

---

### Retention Anchors

**Decision triggers**

- "My handler passed in send order" → run it under many seeds with loss, copies, and shuffling.
- "It failed once" → get the seed and the setup, then rerun.
- "The handler overwrites a value" → ask what happens if an old message arrives last.
- "The handler adds to a value" → ask what happens if one message arrives twice.

**Rules that always hold in this toy network**

- A message can be handled zero, one, or many times.
- Arrival order says nothing reliable about send order.
- Same code, inputs, starting state, and seed give the same run.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Random means unrepeatable" | Seeded randomness repeats |
| "The totals look right" | A loss and a copy can cancel out |
| "Numbering messages fixes the network" | It handles old and repeated news, not missing news |
| Reusing receiver state between runs | Start fresh each time |
