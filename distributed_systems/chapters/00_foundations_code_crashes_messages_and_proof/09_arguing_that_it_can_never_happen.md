## Arguing That It Can Never Happen

### Advance Organizer

**Goal.** By the end, you can write a short argument that something bad *never* happens, in any order of events, however long the system runs.

**Refresher (ch00.it08).** An *invariant* is a true-or-false statement about the state that should hold in every state the system can reach, and a *counterexample trace* is a list of steps from the start to a state where it is false.

**Words used here:**

- A **protocol** is the set of rules that the participants (clients, servers) follow.
- A **step** is one action allowed by those rules, such as "the server handles one message."
- A state is **reachable** if some sequence of steps leads to it from the starting state.
- A message is **in flight** if it has been sent and has not yet been delivered or lost.

**When to use this procedure.** Use it when you claim "X can never happen" and there are too many possible executions to check one by one.

### Entry Prediction

Here is a lock service. A server hands a lock to one client at a time, using messages.

```python
server_free = True                  # server's memory
has = {"A": False, "B": False}      # does each client think it holds the lock?
net = []                            # messages in flight

def grant(c):                       # server gives the lock away
    global server_free
    if server_free:
        server_free = False
        net.append(("grant", c))

def receive_grant(c):
    if ("grant", c) in net:
        net.remove(("grant", c))
        has[c] = True

def release(c):                     # client gives the lock back
    if has[c]:
        has[c] = False
        net.append(("release", c))

def receive_release(c):
    global server_free
    if ("release", c) in net:
        net.remove(("release", c))
        server_free = True

def lose(m):                        # network drops a message
    if m in net:
        net.remove(m)
```

Any function may be called at any moment, in any order, with any arguments. This covers delay and reordering, because a message can sit in `net` while other things happen. Each call is **one step** that nothing can interrupt. For now, the network does not duplicate messages and nobody crashes. (The client's "please give me the lock" message is left out, so the server may offer the lock to anyone while it is free.)

The claim we care about, called **I**: *at most one client has `has[c] == True`.*

> [!question] Entry Prediction
>
> 1. A random tester runs 10,000 executions of up to 20 steps each and never sees I fail. Has it shown that I can never fail?
> 2. Imagine a state where `server_free = True` **and** `has["A"] = True`. Is I true there? Is it still true after `grant("B")` and then `receive_grant("B")`?

> [!check]- Answer & Why
>
> 1. **No.** It checked the executions it happened to pick, up to a fixed length. It says nothing about the other orderings or about step 21.
> 2. I is true before (only A holds) and false after (A and B both hold). This does **not** yet show a bug, because we have not shown that the protocol can ever reach that starting state. It does show that knowing "I is true now" is not enough to know "I is true next." Keep this puzzle in mind.

### Conceptual Why + Worked Example

#### Part 1: Watch one execution

Count the places where "the right to use the lock" currently sits. Call this number **tokens**:

```python
def tokens():
    return (int(server_free)                               # 1 if server has it
            + sum(1 for m in net if m[0] == "grant")       # on its way out
            + sum(has.values())                            # held by clients
            + sum(1 for m in net if m[0] == "release"))    # on its way back
```

| Step | `server_free` | `net` | A has | B has | tokens |
| --- | --- | --- | --- | --- | --- |
| start | True | empty | False | False | 1 |
| `grant("A")` | False | grant A | False | False | 1 |
| `receive_grant("A")` | False | empty | True | False | 1 |
| `release("A")` | False | release A | False | False | 1 |
| `receive_release("A")` | True | empty | False | False | 1 |

The picture shows why the number stays put: one token moves around a loop.

```mermaid
flowchart LR
    F["server_free is True"] -->|"grant"| G["grant message in flight"]
    G -->|"receive_grant"| H["a client has the lock"]
    H -->|"release"| R["release message in flight"]
    R -->|"receive_release"| F
    G -.->|"lose"| X["token gone"]
    R -.->|"lose"| X
```

This is still only one execution. We need an argument about all of them.

#### Part 2: Induction over protocol steps

**Induction over protocol steps** is a two-part argument for an invariant J:

1. **Base case.** J is true in the starting state.
2. **Inductive step.** Take *any* state where J is true. Take *any* step the protocol allows. Show that J is still true afterwards.

Why this covers everything: call the states of an execution $s_0, s_1, s_2, \dots$. The base case says J holds in $s_0$. The inductive step, applied to $s_0$, gives J in $s_1$. Applied to $s_1$, it gives J in $s_2$. This continues to any length. You write the step argument once, and it serves every position in every execution.

**Misconception: "I checked steps 1, 2 and 3, so that's induction."** Those are three particular states. The inductive step must start from an *unspecified* state about which you know only that J holds. You will see below a violation that first appears at step 8, so checking 7 steps would miss it.

**Misconception: "Assuming J before the step is circular."** You are not assuming J holds everywhere. You are proving an *if-then* statement: **if** J holds before a step, **then** it holds after. The base case supplies the first "if." Without a base case you have nothing: the claim "tokens equals 0" survives every step (with no token anywhere, nothing can move), yet it is false at the start.

#### Part 3: Choose a claim that survives the step

Try the inductive step with J = I. The Entry Prediction already showed that it fails: from "server free while A holds," granting to B breaks I.

The problem is that I says too little. It forgets that the server must not *also* think the lock is free. So we prove a stronger statement:

$$
J:\quad \text{tokens} \le 1
$$

This is called **strengthening the invariant**: adding facts until the statement can carry itself through every step. J rules out the troublesome state (there, tokens would be 2). J also implies I, because the number of holders is only one part of tokens.

#### Part 4: The complete proof

**Base case.** At the start, `server_free` is True, `net` is empty and nobody holds the lock. So tokens = 1, and $1 \le 1$.

**Inductive step.** Assume tokens $\le 1$. Check every kind of step. If a step's `if` condition is false, nothing changes, so only the true case needs work.

| Step | What the `if` tells us | Change to tokens | Why |
| --- | --- | --- | --- |
| `grant(c)` | server was free | 0 | server loses 1, one grant message gains 1 |
| `receive_grant(c)` | a grant was in flight | 0 or less | message loses 1, client gains at most 1 |
| `release(c)` | c held the lock | 0 | client loses 1, one release message gains 1 |
| `receive_release(c)` | a release was in flight | 0 or less | message loses 1, server gains at most 1 |
| `lose(m)` | m was in flight | −1 | a token disappears |

No step raises tokens, so tokens $\le 1$ still holds afterwards.

**Conclusion.** tokens $\le 1$ in every reachable state, so two clients never hold the lock at once. ∎

#### Part 5: The same reasoning as a contradiction

**Contradiction from the first violation** starts by supposing the bad thing does happen, then shows that this leads to an impossibility.

1. Suppose some execution reaches a state where J is false.
2. Then there is a **first** such state, $s_k$ (step numbers are whole numbers, so one is earliest).
3. $k$ is not 0, because J is true at the start.
4. So J was true in $s_{k-1}$, and step $k$ broke it.
5. Show that no allowed step can do that. This is impossible, so no such execution exists.

```mermaid
flowchart LR
    S0["s0: J true"] --> M["every state between: J true"]
    M --> P["state k-1: J true"]
    P -->|"step k: which step could this be?"| B["state k: FIRST state with J false"]
```

For the lock: in $s_{k-1}$, tokens $\le 1$, and in $s_k$, tokens $\ge 2$. So step $k$ raised tokens. The table shows that no step does. Contradiction. ∎

Induction and first violation use the same facts. Induction reads forward: "good stays good." First violation reads backward: "who broke it first?" The backward question is often easier when you are debugging a trace.

### Faded Example

A server must decide on **one** value. The first proposal to arrive wins, and every client that hears an answer should hear the same one.

```python
chosen = None          # server's memory
learned = {}           # learned[c] = the answer client c heard
net = []               # every message ever sent; none are removed

def propose(c, v):                     # v is never None
    net.append(("propose", c, v))

def handle_propose(c, v):
    global chosen
    if ("propose", c, v) in net:
        if chosen is None:
            chosen = v
        net.append(("decided", c, chosen))

def handle_decided(c, v):
    if ("decided", c, v) in net:
        learned[c] = v
```

Because messages are never removed, one message may be handled many times (duplication) or never (loss). Each function call is one step, and nobody crashes.

A concrete run: A proposes `"red"`, B proposes `"blue"`, and the server handles B's first. Then `chosen = "blue"`, and both clients are told `"blue"`.

**Claim I:** all values in `learned` are equal.  
**Stronger claim H:** every `decided` message in `net`, and every value in `learned`, equals `chosen`. (So while `chosen` is None, there are none of either.)

> [!question] Fill in blanks (1), (2) and (3)  
> Suppose H fails somewhere, and let $s_k$ be the first state where it is false.
>
> - **Start:** `net` and `learned` are empty, so H is true and $k \ge 1$.
> - **Step k is `propose`:** it adds only a `propose` message. H says nothing about those, and `chosen` and `learned` are unchanged. So it cannot break H.
> - **Step k is `handle_propose`:** (1) ______. Treat `chosen is None` and `chosen` already set separately.
> - **Step k is `handle_decided`:** (2) ______
> - **So no first bad state exists, H always holds, and I follows because** (3) ______

> [!check]- Answer & Why  
> **(1)** If `chosen` was None in $s_{k-1}$, then H (true there) says there were no `decided` messages and nothing in `learned`. The step sets `chosen = v` and sends `decided` with `v`, so the only such message matches. If `chosen` was already set, the step does not change it and sends exactly that value. H survives both cases. *Why split:* this is the only step that can change `chosen`, so you must show it never changes after answers exist.
>
> **(2)** The `if` guarantees that `("decided", c, v)` is in `net`. H was true in $s_{k-1}$, so `v == chosen`. Writing `v` into `learned` keeps H true, even if this is the tenth copy of the message. *Why it works:* you use H **before** the step to learn something about the message being handled.
>
> **(3)** Every value in `learned` equals the same `chosen`, so they equal each other.

### Boundary Conditions & Failure Modes

A proof covers exactly the starting state, steps and assumptions you wrote down.

#### A new kind of step voids the proof

Let the lock's network duplicate messages, using a step `duplicate(m)` that appends a second copy of `m` to `net`. This raises tokens, so the inductive step fails. Here the failure is a real bug:

| # | Step | Effect | tokens |
| --- | --- | --- | --- |
| 1 | `grant("A")` | grant A in flight | 1 |
| 2 | `duplicate` grant A | **two** copies in flight | **2** |
| 3 | `receive_grant("A")` | A holds | 2 |
| 4 | `release("A")` | release in flight | 2 |
| 5 | `receive_release("A")` | server free | 2 |
| 6 | `grant("B")` | grant B in flight | 2 |
| 7 | `receive_grant("B")` | B holds | 2 |
| 8 | `receive_grant("A")` (old copy) | **A and B both hold** | 2 |

J breaks at step 2, but the visible damage (I) appears only at step 8. A stronger invariant often points to the cause long before the symptom. The decide-once server tolerates duplicates. The lock, as written, does not.

#### Other ways the argument breaks

- **Crash and restart.** Suppose the server restarts and `server_free` returns to True while A holds the lock. tokens becomes 2, and granting to B violates I. Restart is a step and must be checked.
- **Steps that are too big.** We assumed `grant` cannot be interrupted. If two server threads can both check `server_free` before either sets it to False, both send grants. This is the same interleaving problem as a lost update. An atomic compare-and-set would justify treating check-and-set as one step.
- **Nothing good is promised.** If a grant is lost, tokens is 0 and the lock is stuck forever. J is still true. "Never two holders" does not say "someone eventually gets the lock."

#### When the inductive step fails, diagnose it

| Is the bad "before" state reachable? | Meaning | Action |
| --- | --- | --- |
| Yes, you have a trace to it | real bug | change the protocol or the claim |
| No | J is too weak to carry itself | add a fact that excludes that state |
| Don't know | unfinished | ask how that state could have arisen |

A failed step check alone is **not** a counterexample.

### Exit Check (Unassisted Problem & Transfer)

Write your answers before opening the keys.

```python
next_no = 1                  # server's memory
got = {"A": [], "B": []}     # ticket numbers each client has received
net = []                     # messages are never removed

def ask(c):
    net.append(("ask", c))

def handle_ask(c):
    global next_no
    if ("ask", c) in net:
        net.append(("ticket", c, next_no))
        next_no += 1

def handle_ticket(c, n):
    if ("ticket", c, n) in net:
        got[c].append(n)
```

> [!question] Problem 1: Unassisted proof  
> Prove that no ticket number is ever held by both A and B. State your strengthened invariant, check the start, and check every step. Each function call is one step, and nobody crashes.

> [!check]- Answer & Why  
> **Invariant J:**
>
> 1. Every number in a `ticket` message is less than `next_no`.
> 2. No number appears in `ticket` messages for two different clients.
> 3. If `n` is in `got[c]`, then `("ticket", c, n)` is in `net`.
>
> **Start:** no tickets and nothing held, so all three hold.
>
> **Steps, assuming J before each:**
>
> - `ask`: adds no ticket and changes neither `next_no` nor `got`.
> - `handle_ask`: the new number is `next_no`. By fact 1 it is larger than every number already sent, so fact 2 survives. Then `next_no` increases, so fact 1 survives. Fact 3 is untouched. A repeated `ask` gives the same client a second number, which the claim allows.
> - `handle_ticket`: adds `n` to `got[c]` only when the matching message exists, so fact 3 survives. Nothing else changes.
>
> **Conclusion:** if A and B both held `n`, fact 3 gives a message for each, which fact 2 forbids.
>
> **Why the bare claim is not enough:** in a state where A holds 1 but `next_no` is still 1, the claim is true, yet serving B next breaks it. Fact 1 excludes that state.

> [!question] Problem 2: Transfer, answer a reviewer  
> The server now handles one request at a time, as three separate steps, and may crash between any two:
>
> 1. `n = next_no; next_no = n + 1` (memory only)
> 2. send `("ticket", c, n)`
> 3. write `next_no` to disk and `fsync`
>
> A restart sets `next_no` to the value on disk (1 if none) and forgets any unfinished request. A teammate says, "We only added durability, so the old proof still holds."
>
> Find the flaw, give a counterexample trace, repair the order, and state what your invariant now needs. Assume the write plus `fsync` either fully happens or does not happen.

> [!check]- Answer & Why  
> **Flaw:** restart is a new step the old proof never checked. It can lower `next_no` below a number already sent, which breaks fact 1.
>
> **Trace:** A asks. Server takes `n = 1` (step 1) and sends it (step 2). It crashes before step 3. It restarts with `next_no = 1`. A receives ticket 1. B asks. Server takes `n = 1` again and sends it. B receives ticket 1. **Both hold 1.**
>
> **Repair:** take the number, write and `fsync`, **then** send.
>
> **Invariant:** keep facts 2 and 3, and replace fact 1 with these:
>
> - every sent number is less than the disk value (read as 1 if none);
> - the disk value is at most `next_no`;
> - an unfinished request's `n` is less than `next_no` and larger than every sent number.
>
> **Why each step is safe:** taking `n` picks a number above all sent ones. Writing raises the disk value above `n` and up to `next_no`. Sending happens only after that, so the sent number is below the disk value and new to every message. Restart sets memory to the disk value, which is above every sent number. `ask` and `handle_ticket` behave as before. The start satisfies all facts.
>
> **What the reviewer should notice:** a crash after the write but before the send skips a number. That is allowed, because the claim forbids shared numbers and says nothing about gaps.

### Retention Anchors

**Decision triggers**

- "This can never happen" → write the invariant, check the start, check **every** step.
- "How did we get into this state?" → look at the first violation and the step that caused it.
- You added crash, restart, duplication or a smaller step → recheck the proof.

**The two shapes**

- **Induction:** true at start, and true before any step implies true after it.
- **First violation:** suppose it breaks, take the earliest break, show that no step could have caused it.

**Error traps**

- Testing the first few steps is testing, not proving.
- Assuming J before a step is not circular. Skipping the base case leaves the argument unsupported.
- A failed step check may mean a bug *or* a weak invariant. Check reachability.
- A correct proof about the wrong assumptions does not protect the real system.
