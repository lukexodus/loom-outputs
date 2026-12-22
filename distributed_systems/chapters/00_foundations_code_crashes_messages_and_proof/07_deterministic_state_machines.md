## Deterministic State Machines

**You already have:** a program's *state* lives in variables and dictionaries, and *handlers* (functions) change it when requests arrive (ch00.it01). An *append-only log* lets you rebuild that state by replaying its records in order (ch00.it05).

### Advance Organizer

Suppose you want **two copies** of a service on two machines, so that one can answer if the other crashes. That only helps if both copies hold the same state.

You could ship the whole state across the network after every change. Another approach is to send each copy the **requests** and let each one compute the state itself. This unit answers one question: **when does that work?**

| Where you have been | This unit | What it prepares |
| --- | --- | --- |
| Replaying one log rebuilds one machine's state | The same log drives several copies to the same state | Designing how copies come to share one log |

> [!question] Entry Prediction  
> Two copies of a bank account both start with a balance of 50. A withdrawal is rejected if the balance is too small. Both copies receive "deposit 100" and "withdraw 80". Nothing is lost or duplicated.
>
> Do the copies **have to** end with the same balance? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** If one copy handles the deposit first, it ends at 70. If the other handles the withdrawal first, it rejects the withdrawal (50 is less than 80), then deposits, and ends at 150. Both copies got the same commands, but in a different order.

### Intuition to Formalism (Concreteness Fading)

#### A concrete failure

Ana sends a deposit and Ben sends a withdrawal. Each sends to both copies. Network delay differs from path to path, so the messages arrive in different orders. Read this space-time diagram from top to bottom.

```mermaid
sequenceDiagram
    participant Ana
    participant Ben
    participant X as Copy X
    participant Y as Copy Y
    Ana->>X: A = deposit 100
    Ben->>Y: B = withdraw 80
    Ben->>X: B = withdraw 80
    Ana->>Y: A = deposit 100
    Note over X: applied A then B
    Note over Y: applied B then A
```

No machine crashed and no code has a bug. The copies still disagree.

#### Worked example: trace it in code

A **command** is a piece of data that describes a request, such as "withdraw 80". It says what to do, not what the result is. Below, a command is a tuple (a fixed pair of values). Save this as `sm.py` and run `python sm.py`.

```python
def apply(state, command):
    new = dict(state)              # work on a copy of the dictionary
    kind, amount = command
    if kind == "deposit":
        new["balance"] += amount
        return new, "ok"
    if kind == "withdraw":
        if new["balance"] >= amount:
            new["balance"] -= amount
            return new, "ok"
        return new, "rejected"
    return new, "unknown command"

def run(log):
    state = {"balance": 50}        # the starting state
    replies = []
    for command in log:            # one at a time, in log order
        state, reply = apply(state, command)
        replies.append(reply)
    return state, replies

A = ("deposit", 100)
B = ("withdraw", 80)

print(run([A, B]))   # Copy X
print(run([B, A]))   # Copy Y
print(run([A, B]))   # a third copy, same order as X
```

Output:

```text
({'balance': 70}, ['ok', 'ok'])
({'balance': 150}, ['rejected', 'ok'])
({'balance': 70}, ['ok', 'ok'])
```

#### The same trace as a picture

```mermaid
flowchart LR
    subgraph X["Copy X, log is A then B"]
        x0["balance 50"] -->|"A, ok"| x1["balance 150"] -->|"B, ok"| x2["balance 70"]
    end
    subgraph Y["Copy Y, log is B then A"]
        y0["balance 50"] -->|"B, rejected"| y1["balance 50"] -->|"A, ok"| y2["balance 150"]
    end
```

Why they split, step by step:

1. `withdraw` **reads** the balance to decide what to do.
2. `deposit` **changes** the balance.
3. So whether the deposit came first changes the withdrawal's decision.
4. A rejected withdrawal is never retried by this code, so the difference stays.

#### Faded example: you finish it

A shop starts with `stock = 3`. "Reserve n" succeeds only if stock is at least n. "Restock n" always adds n.

| Step | Copy X command | Stock after | Copy Y command | Stock after |
| --- | --- | --- | --- | --- |
| start |  | 3 |  | 3 |
| 1 | reserve 2 | 1 (ok) | reserve 2 | 1 (ok) |
| 2 | restock 5 | 6 | reserve 4 | ___ |
| 3 | reserve 4 | 2 (ok) | restock 5 | ___ |

> [!question] Fill the two blanks  
> Also name the first step at which Y's command differs from X's.

> [!check]- Answer & Why  
> Step 2 for Y is **1 (rejected)**, because 1 is less than 4. Step 3 is **6**. The logs first differ at step 2. X ends at 2 and Y ends at 6, because Y asked for 4 items before the restock had arrived.

#### The abstract rule

Now the names for what you just traced:

| Term | Meaning | In the bank example |
| --- | --- | --- |
| **State** | Everything the copy remembers that can affect later results | `{"balance": 50}` |
| **Command** | One requested operation, written as data | `("withdraw", 80)` |
| **Transition** | One step: old state plus command gives new state plus reply | one call to `apply` |
| **State machine** | A starting state plus the transition function | `{"balance": 50}` and `apply` |

Write $s_0$ for the starting state, $c_i$ for the command at position $i$ in the log, and $r_i$ for its reply:

$$
(s_i, r_i) = \text{apply}(s_{i-1}, c_i)
$$

A transition is **deterministic** when the same old state and the same command always give the same new state and reply, on any machine, at any time.

> **The rule.** If two copies have (1) the same starting state, (2) the same deterministic transition function, and (3) the same commands in the same order, then after each log position they have the same state and have produced the same reply.

### First-Principles Mechanism & Misconceptions

#### Why the rule is true

Before command 1, both copies hold $s_0$. They call the same deterministic function on the same state with the same command, so they must both get $s_1$. Now they enter command 2 with equal states, so they must both get $s_2$. The same argument carries forward one position at a time.

Each condition holds up one part of that argument. Remove any one and the guarantee is gone.

#### Boundary conditions

- **Compare at the same position.** A copy that has applied 3 commands may differ from one that has applied 5. It may simply be behind.
- **One command at a time.** If two threads run handlers on a copy at once, their interleaving decides the effective order, and you can get lost updates.
- **A missing or extra command makes a different log.** A dropped or duplicated message can cause this.
- **Agreement is not correctness.** If every log contains Ana's deposit twice, every copy agrees on the same wrong balance.
- **The rule does not deliver the log.** It says what follows *if* copies share an order. Getting them to share one despite delays and crashes is a separate, harder problem.
- **State, not outside actions.** If `apply` sends an email, replaying the log can send it again.

#### Misconception 1: "Same commands means same state"

> [!question] Predict  
> A teammate says: "We use TCP, which keeps messages in order. Every command reaches both copies exactly once. So the copies must match." Is this right?

> [!check]- Answer & Why  
> **No.** TCP keeps order **within one connection**. Ana and Ben use separate connections, so TCP says nothing about whose message a copy handles first. This is exactly the space-time diagram above.

**Refute:** `[A, B]` gave 70 and `[B, A]` gave 150.

**Repair:** what must match is the **sequence** (which commands, in which positions), not just the **set** (which commands are present). Some pairs, such as two deposits, happen to give the same result either way. That is a property of those particular commands, not of the system.

#### Misconception 2: "Same code and same log is enough"

A coupon expires at time 1000. The handler asks the machine's own clock what time it is. Here `now` stands in for that clock reading, so you can run it.

```python
def redeem(state, now):
    new = dict(state)
    if now < new["expires_at"] and not new["used"]:
        new["used"] = True
        return new, "accepted"
    return new, "rejected"

start = {"expires_at": 1000, "used": False}
print(redeem(start, 999))    # Copy X's clock
print(redeem(start, 1002))   # Copy Y's clock
```

X prints `'accepted'` with `used: True`. Y prints `'rejected'` with `used: False`. The log was identical: one redeem command.

The clock is a **hidden input**: it affects the result but is in neither the state nor the command. The readings can differ because the machines' clocks disagree (**clock skew**) or because one copy applies the command later.

#### The repair: choose once, then record

Read the clock **once**, before the command enters the log, and store the reading **inside the command**: `("redeem", 999)`. Every copy passes that 999 to the comparison and none consults its own clock. All accept.

The 999 might still be inaccurate. The repair makes copies **agree**; it does not make the clock **right**.

Randomness breaks the rule the same way. Fix this ticket machine:

```python
import random

def choose():                       # runs ONCE, before logging
    return ("new_ticket", ______)

def apply(state, command):          # runs on EVERY copy
    kind, number = command
    new = dict(state)
    new["ticket"] = ______
    return new, "ok"
```

> [!question] Faded repair  
> Fill both blanks. Then say why calling `random.randint` inside `apply` would be wrong.

> [!check]- Answer & Why  
> The blanks are `random.randint(1, 1000000)` and `number`. Inside `apply`, each copy would make its own draw, so equal states and equal commands could give different tickets. Matching would be luck.
>
> A seeded generator can also be deterministic, but only if every copy starts it from the same seed and draws from it in exactly the same sequence. A restart or an extra draw elsewhere breaks that. Recording the chosen value is easier to check.

### Contrasting Cases

All cases use two copies with the same starting state and code unless noted.

| Case | What differs | Final states | What it teaches |
| --- | --- | --- | --- |
| Deposit 10 and deposit 20, opposite orders | Order | Same | These two commands happen not to care about order |
| Deposit 100 and withdraw 80, opposite orders, start 50 | Order | **Different** | One command's decision depends on the other |
| Ana deletes key `k`, Ben deletes key `k`, opposite orders | Order | Same, **replies differ** | X tells Ana "ok" while Y tells her "not found" |
| Command is `("redeem", 999)` | Apply time | Same | The time is data in the log |
| **Non-example:** withdrawal limit read from each machine's own settings file | Hidden input | **Can differ** | This transition is not a deterministic function of state and command |

The delete case is easy to miss. Comparing only final states would hide that the two copies told clients different things.

To repair the non-example, put the limit in the state and change it only through a logged command such as `("set_limit", 50)`. Every copy then switches limits at the same log position.

### Exit Check (Unassisted Production)

Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Without looking back: what are the parts of a state machine? State the conditions under which two copies are guaranteed to match, and explain why.

> [!check]- Answer & Why  
> A state machine is a starting state plus a transition function that takes a state and a command and returns a new state and reply.
>
> Matching is guaranteed with the same starting state, the same deterministic function, and the same commands in the same order, compared at the same position. They begin equal, and each step maps equal inputs to equal outputs, so they are still equal going into the next step.

> [!question] 2. Discrimination  
> For each, say whether the two copies end identical, and whether **the rule** guarantees it.
>
> - (a) `set color red` and `set size L`, applied in opposite orders.
> - (b) `set color red` and `set color blue`, applied in opposite orders.
> - (c) Same log; `apply` writes `updated_at` from the machine's clock.
> - (d) Same log; each command carries its own `updated_at`.
>
> Assume equal starting states and otherwise identical, deterministic code.

> [!check]- Answer & Why
>
> - (a) Identical, but **not by the rule**, since the orders differ. It works because the commands touch different keys.
> - (b) Different. The last write wins, and the last write differs.
> - (c) No guarantee. The clock is a hidden input, so the stored times can differ.
> - (d) Identical, **by the rule**.
>
> The rule only promises matching when its conditions hold. When they fail, copies *may* differ; they do not have to.

> [!question] 3. Novel transfer: defend or reject this design  
> A room-booking service runs two copies. Clients send each request to both, and each copy handles requests as they arrive. A successful booking gets a random booking code and a hold that lasts 600 seconds by the local clock. A background timer on each copy frees expired rooms.
>
> A reviewer says it is broken. Find **every** source of disagreement, give a concrete schedule for one that involves the timer, repair the design, and name something your repair does not solve.

> [!check]- Answer & Why  
> **Four sources:**
>
> 1. **Order:** Ana and Ben request the same room. X sees Ana first and Y sees Ben first, so the owners differ.
> 2. **Randomness:** each copy draws its own booking code.
> 3. **Local clocks:** each copy computes a different hold end time.
> 4. **The timer:** it changes state without any command in the log.
>
> **Timer schedule:** Ana holds room 1. Ben's request arrives near expiry. X's timer frees the room *before* X handles Ben, so X accepts him. Y handles Ben *before* its timer fires, so Y rejects him.
>
> **Repair:** give both copies one shared ordered log. Choose the code and time once and put them in the command. Make expiry a logged command too, such as `("release", room, code)`, so it has a position relative to Ben's request. Including the code stops a late release of Ana's booking from freeing someone else's later one. `apply` must use only the state and the command.
>
> **Not solved:** how both copies get the same log when messages are delayed or lost, or when whatever chooses the order crashes. It also does not ensure that the recorded time is accurate.

> [!question] 4. Spiral link to logs and replay  
> A **single** server logs committed `("new_ticket",)` commands. `apply` draws the number at random. The server tells Ana "ticket 417", crashes, and replays its log. What can go wrong with only one machine, and what should the log contain?

> [!check]- Answer & Why  
> Replay runs `apply` again and can draw a different number, so the rebuilt state no longer matches what Ana was told. The server before the crash and the server after it act like **two copies** fed the same log.
>
> The command should carry the chosen number, such as `("new_ticket", 417)`, and be durably logged with its commit record before Ana gets the reply. Logging the resulting value instead of a command also works for recovery, because replay copies the value rather than recomputing it. Atomicity decides **which** records count; determinism ensures replaying them gives the **same result**.

### Retention Anchors

**Primitives**

- State: what a copy remembers that affects later results.
- Command: a request written as data.
- Transition: (state, command) → (new state, reply).
- Deterministic: the same inputs always give the same outputs.

**Causal edges**

- Same start + same deterministic code + same ordered log → same states and replies.
- Different order → copies *may* diverge.
- Local clock or random draw inside `apply` → hidden input → copies may diverge.
- Choose a value once and record it in the command → copies reuse it.

**Refuted**

- "Same set of commands is enough." Sequence matters.
- "Same code and same log is enough." `apply` must also be deterministic.
- "Copies agree, so they are correct." They can agree on a wrong value.

**Three questions to ask of any design:** Who fixes the order? What does `apply` read besides state and command? Does anything change state without going through the log?
