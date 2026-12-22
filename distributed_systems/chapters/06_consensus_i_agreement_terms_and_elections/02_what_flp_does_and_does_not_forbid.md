## What FLP Does and Does Not Forbid

### Advance Organizer

In the last unit you stated the consensus problem. Several processes each start with a value and must satisfy three properties:

- **Agreement:** no two processes decide differently.
- **Validity:** the decided value was some process's input.
- **Termination:** every non-crashed process eventually decides.

This unit asks **when all three can be guaranteed at once.** In 1985, Fischer, Lynch, and Paterson (FLP) proved that under one particular set of assumptions they cannot. Engineers often quote this result and often quote it wrongly. You need it exactly, because a hostile reviewer will test whether you know which assumption your design drops.

Two refreshers:

- **Two Generals** (ch01.it06): over a channel that can lose messages, no protocol gives two parties certain coordinated agreement.
- **System model** (ch01.it04): a guarantee only means something relative to a stated adversary. The adversary chooses delays, delivery order, and failures within the model's rules. When it chooses delivery order, we also call it the **scheduler**.

> [!question] Entry Prediction  
> Three processes A, B, C must agree on 0 ("reject the schema change") or 1 ("apply it"). No message is ever lost, but there is no limit on delay. At most one process may crash. The protocol uses no randomness.
>
> Pick the statement you believe:
>
> 1. A clever enough protocol always decides correctly.
> 2. Every protocol must, in some run, let two processes decide differently.
> 3. A protocol can always avoid disagreement, but then some run never decides.
>
> Also predict: in a run that never decides, must a process actually crash?

> [!check]- Answer & Why  
> **Statement 3.** Disagreement is never forced, because a protocol can always decline to decide. What FLP rules out is guaranteeing a decision in every allowed run.
>
> **No crash is needed.** The never-deciding run in the proof has all processes alive and all messages delivered. The mere *possibility* of a crash is enough. You will see such a run below.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two naive designs

Inputs are A=0, B=1, C=1.

| Design | What happens | What breaks |
| --- | --- | --- |
| Wait for all 3 values, take the majority | C crashes before sending. A and B wait forever. | Termination |
| Take the first 2 values you have, decide the smaller | A holds {0, 1} and decides 0. B holds {1, 1} and decides 1. | Agreement |

You cannot wait for everyone, and acting on partial information is dangerous. A better design acts on 2 of 3 but decides only when that is provably safe.

#### A safe protocol: Two-of-Three

Each process keeps an **estimate** `x`, which starts as its input. It repeats numbered rounds of two phases. Messages carry the round number, and a process's own message counts as one of the two.

1. **Report.** Send `x` to all. Wait for 2 reports. If they match on `v`, propose `v`. Otherwise propose `?` (no proposal).
2. **Propose.** Send your proposal to all. Wait for 2 proposals.
   - Both are `v`: **decide** `v`.
   - Exactly one is `v`: set `x = v`.
   - Both are `?`: set `x = 0`.

A process that decides announces it and takes part for one more round, so the others can finish.

It never waits for the third process, so one crash cannot block it.

**Why it is safe** (only set intersection is needed):

- One round cannot contain both a proposal for 0 and one for 1. Each needs 2 reporters, and 2 + 2 > 3, so someone would have had to report both values. Crash faults do not do that.
- If someone decides `v`, then 2 processes proposed `v`. Any 2 proposals out of 3 include at least one of those. So every process finishing that round sets `x = v` (or decides `v`). From then on everyone reports `v`.
- **Validity:** if all inputs are `v`, only `v` ever appears. If inputs are mixed, both 0 and 1 are inputs.

Notice that neither argument mentions time.

#### Worked example: the run that goes nowhere

The scheduler chooses which second message reaches each process first. The other message is only delayed. It arrives later, after the receiver has moved on, and is ignored.

```mermaid
sequenceDiagram
    participant A as A (x=0)
    participant B as B (x=1)
    participant C as C (x=1)
    Note over A,C: Phase 1, only the in-time messages are drawn
    B->>A: report 1
    C->>B: report 1
    A->>C: report 0
    Note over A: holds 0 and 1, proposes ?
    Note over B: holds 1 and 1, proposes 1
    Note over C: holds 1 and 0, proposes ?
    Note over A,C: Phase 2
    C->>A: proposal ?
    A->>B: proposal ?
    B->>C: proposal 1
```

| Process | Proposals held | Rule applied | New `x` | Why |
| --- | --- | --- | --- | --- |
| A | own `?`, C's `?` | both `?` | 0 | B's proposal of 1 is late |
| B | own `1`, A's `?` | one value | 1 | Only one copy of 1, so no decision |
| C | own `?`, B's `1` | one value | 1 | Only one copy of 1, so no decision |

The round ends with A=0, B=1, C=1, **exactly where it started.** The scheduler can repeat this pattern forever. Nobody crashes, every message arrives, nobody disagrees, and nobody decides.

#### Faded example: change one delivery

> [!question] Your turn  
> In Phase 1 only, let C receive **B's** report before A's. Keep everything else the same. Fill in: C's proposal = ___; who decides in this round = ___; the three new estimates = ___.

> [!check]- Answer & Why  
> C holds 1 and 1, so **C proposes 1**. Now two processes (B and C) propose 1.
>
> In Phase 2, C holds its own 1 and B's 1, so **C decides 1**. A holds `?` and C's 1, so A sets `x=1`. B holds 1 and `?`, so B sets `x=1`. The estimates are **1, 1, 1**, and everyone decides 1 in the next round.
>
> **Why it matters:** the endless run is fragile. It needs the scheduler to keep winning. FLP says such a schedule *exists*, not that it is *likely*.

#### Abstract: the theorem

| FLP assumes | Exactly what it means |
| --- | --- |
| **Asynchronous** timing | No upper bound on message delay or on relative process speed. No clock or timeout can tell "crashed" from "slow". |
| **Reliable** messages | Every message sent to a non-crashed process is eventually delivered, unaltered and exactly once. Order is arbitrary. |
| **At most one crash** | One process may stop, without warning. No Byzantine behavior. |
| **Deterministic** processes | The same state and the same received message always give the same next step. |
| **Modest goals** | Binary values; agreement; both 0 and 1 are possible outcomes in some run; in every allowed run, at least *one* process decides. |

**Conclusion:** no protocol meets all these goals under all these assumptions. Equivalently, every protocol that keeps agreement and can reach both outcomes has some allowed run in which **no process ever decides.**

The goals are weaker than the ones you learned, and the failures are mild. That makes the theorem *stronger*: even this little cannot be guaranteed.

### First-Principles Mechanism & Misconceptions

#### Why some run can always stall (proof sketch, not the full proof)

Call a global state **open** (the paper says *bivalent*) if, depending on future delivery order, it can still end in 0 or in 1. A state where someone has decided is never open, because agreement fixes the outcome. So a run that stays open forever never decides.

**Step 1: some starting state is open.** Inputs 000 must give 0, and 111 must give 1. Walk 000 → 001 → 011 → 111, changing one input at a time. If every start were already settled, two neighbors would be settled differently. They differ only in one process's input. Silence that process, and the others cannot distinguish the two starts, so they must decide the same way. Contradiction.

**Step 2: the scheduler can deliver any pending message and stay open.** Suppose it could not. Then some single "pivot" delivery settles the outcome.

- Steps at *different* processes can be swapped without changing the result. So the two competing possibilities must be two events at the **same** process p, for example which message p receives first.
- Now delay p completely. It looks crashed, so the others must still be able to reach a decision without it.
- That decision was made without knowing what p did. It can follow either of p's choices, yet those choices were supposed to lead to opposite outcomes. Contradiction.

**Step 3: repeat.** Always target the oldest pending message. Every message gets delivered, and the state stays open forever.

The heart of it: **a protocol that tolerates a crash must be able to move on without any one process, and in an asynchronous system a slow process looks exactly like a crashed one.**

#### Why safety holds while progress stalls

- A **safety** violation happens at a definite moment. Two-of-Three blocks it with a counting rule that no delivery order can get around.
- A **liveness** property is violated only by a never-ending run. Progress depends on the *right* messages arriving in time, and the scheduler controls exactly that.

#### Misconception 1

> [!question] Predict  
> A colleague says: "FLP proves consensus is impossible, so any product claiming to do consensus is lying." What is wrong?

> [!check]- Answer & Why  
> **Refute:** FLP forbids a *guarantee* of termination under one model. It does not say runs usually stall, or that any particular deployment will. In the worked example, changing one delivery produced a decision.
>
> **Repair:** "A deterministic protocol in a fully asynchronous system cannot guarantee termination while tolerating even one crash." Practical systems change an assumption or weaken the guarantee.

#### Misconception 2

> [!question] Predict  
> "FLP says an asynchronous protocol must eventually decide wrongly." True or false? Point to evidence.

> [!check]- Answer & Why  
> **False.** **Refute:** Two-of-Three is asynchronous, and the intersection argument shows it never disagrees in *any* run. Its bad run contains zero decisions, so it contains zero wrong ones.
>
> **Repair:** FLP forces you to give up *guaranteed progress*, not correctness. Designs that do disagree have chosen to decide on insufficient evidence.

#### Regaining progress, route 1: partial synchrony

**Partial synchrony** (Dwork, Lynch, and Stockmeyer, 1988) says the system may behave arbitrarily for a while, but after some unknown moment, the **Global Stabilization Time (GST)**, message delays stay below a bound Δ. Processing speeds are similarly bounded. Protocols know neither when GST is nor, in this unit's version, how large Δ is.

Change one rule in Two-of-Three: in Phase 1, after holding 2 reports, **wait up to a timeout T for the third**. Propose `v` if at least 2 reports you hold say `v`. Increase T every round.

- **Before GST:** timeouts may fire wrongly. Safety is unaffected, since a proposal still needs 2 reporters.
- **After GST, once T is large enough:** all live processes hear the same reports. (This assumes T also covers any gap between their round starts.)
  - With three alive, they see the same majority and decide.
  - With two alive and matching estimates, they decide.
  - With two alive and differing estimates, both set `x = 0` and decide 0 in the next round.

This is **partial synchrony for liveness**: timing assumptions buy progress, and safety never relies on them.

#### Regaining progress, route 2: randomization

Change a different rule: when both proposals are `?`, **flip a fair coin** instead of taking 0. This is Ben-Or's 1983 protocol.

In the hostile run, only A sees two `?`. If A flips 0, the loop repeats. If A flips 1, all estimates become 1 and no scheduler can prevent a decision. Against this schedule, the chance that A has not yet flipped 1 after k rounds is $(1/2)^k$, which shrinks toward 0.

Ben-Or's full analysis shows that even a scheduler that adapts to the flips cannot block every lucky outcome. The protocol **terminates with probability 1** when a majority stays alive.

A never-ending run still *exists* (flip 0 forever), but it has probability 0. FLP is not contradicted: the protocol is no longer deterministic, and the promise is probabilistic.

#### Run it yourself

Save as `flp.py` and run `python3 flp.py`. Rounds run in lockstep, which is one of the schedules asynchrony allows.

```python
import random

def run(tie_break, schedule, seed=0, max_rounds=10000):
    rng = random.Random(seed)
    x = {"A": 0, "B": 1, "C": 1}                      # current estimates
    for r in range(1, max_rounds + 1):
        first, second = schedule(rng)                 # who each process hears
        prop = {p: x[p] if x[p] == x[first[p]] else None for p in "ABC"}
        decided = {}
        for p in "ABC":
            seen = [v for v in (prop[p], prop[second[p]]) if v is not None]
            if len(seen) == 2:
                decided[p] = seen[0]
            x[p] = seen[0] if seen else tie_break(rng)
        if decided:
            return r, decided
    return None, {}

def hostile(rng):
    return ({"A": "B", "B": "C", "C": "A"},
            {"A": "C", "B": "A", "C": "B"})

def shuffled(rng):
    def pick():
        return {p: rng.choice([q for q in "ABC" if q != p]) for p in "ABC"}
    return pick(), pick()

zero = lambda rng: 0
coin = lambda rng: rng.randint(0, 1)

print("zero, hostile :", run(zero, hostile)[0])
print("coin, hostile :", [run(coin, hostile, s)[0] for s in range(10)])
print("zero, shuffled:", [run(zero, shuffled, s)[0] for s in range(10)])
```

Output (round of first decision; `None` means none within 10,000 rounds):

```text
zero, hostile : None
coin, hostile : [2, 4, 5, 4, 3, 2, 3, 2, 3, 2]
zero, shuffled: [2, 4, 2, 3, 3, 3, 2, 3, 2, 2]
```

The script illustrates the theorem but does not prove it. The proof is what covers *every* deterministic protocol.

### Contrasting Cases

```mermaid
flowchart TD
    F["Deterministic, asynchronous, one possible crash"] --> K["Keep agreement and validity in every run"]
    K --> L["Cannot also guarantee termination"]
    L -->|"add partial synchrony"| P["Decides once delays become bounded"]
    L -->|"add coin flips"| R["Decides with probability 1"]
```

| Case | Safety | Termination | Does FLP apply? |
| --- | --- | --- | --- |
| Asynchronous, **zero** crashes possible: wait for all 3 | Holds | Guaranteed | No. There is no crash to tolerate. |
| Asynchronous, 1 crash, deterministic | Can hold | Not guaranteed | **Yes** |
| Synchronous (bounds known and always true), crashes | Can hold | Can be guaranteed | No |
| Partially synchronous, majority alive | Can hold always | After GST | No |
| Randomized, asynchronous, majority alive | Can hold always | With probability 1 | No |
| Asynchronous and messages can be **lost** | Can hold | Not guaranteed | The impossibility carries over, since the adversary is stronger |

**Non-example: a timeout used for safety.** The rule is "if I hear nobody for T, assume they are dead and decide my own value." A's links are slow. A times out and decides 0, while B and C hear each other and decide 1. This is split-brain. It always terminates, but it has given up agreement, so it is no counterexample to FLP.

The contrast to remember: in route 1, a wrong timeout **costs time**. In this non-example, a wrong timeout **costs correctness**.

In real systems, protocols such as Paxos and Raft keep their safety rules independent of timing and depend on timing to make progress. You will see how Raft does this starting in the next unit.

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> State FLP's timing, message, fault, and process assumptions, and its conclusion. Then explain in two sentences why the possibility of one crash causes the trouble.

> [!check]- Answer & Why  
> Asynchronous timing; reliable delivery with arbitrary delay and order; at most one crash; deterministic processes. No protocol can guarantee agreement, both outcomes being possible, and a decision in every allowed run.
>
> To tolerate a crash, the protocol must be able to proceed without any single process. The scheduler exploits this by delaying a live process at the moment its message matters, since the others cannot tell it from a dead one.

> [!question] 2. Discrimination  
> Which of these does FLP rule out, all in an asynchronous system with one possible crash?  
> (a) Deterministic, never disagrees.  
> (b) Deterministic, never disagrees, always decides.  
> (c) Deterministic, never disagrees, decides if delays eventually become bounded.  
> (d) Randomized, never disagrees, decides with probability 1.

> [!check]- Answer & Why  
> **Only (b)**, taking validity as required in all four. (a) promises no progress. (c) promises progress only under an extra timing condition, so it promises nothing about the runs FLP constructs. (d) is not deterministic and allows non-deciding runs of probability 0.

> [!question] 3. Novel transfer: design review  
> "Our lock service has a coordinator. If it is silent for 5 seconds, the next replica takes over and grants locks. We use timeouts, so FLP does not apply, and the design is safe and live." Critique this and propose a repair.

> [!check]- Answer & Why  
> **Safety error:** the design is safe only if 5 seconds really bounds every delay and pause. A coordinator that pauses for 8 seconds resumes while its replacement is active, and both may grant the same lock.
>
> **Liveness error:** "we use timeouts" is not a progress argument. You must state the assumption (for example, delays are eventually bounded and a majority is alive) and show that takeovers eventually stop interrupting each other. A fixed 5 seconds fails if real delays stay above it.
>
> **Repair:** make safety independent of time. Require a majority quorum to authorize a coordinator under a new, higher epoch number, and have the protected resource check a fencing token. Use timeouts only to decide *when to try* a takeover, and increase them after failed attempts.

> [!question] 4. Boundary condition  
> In Two-of-Three with the fixed tie-break, the inputs are 1, 1, 1. Can the scheduler stall it? Does your answer conflict with FLP?

> [!check]- Answer & Why  
> **No.** Any 2 reports match on 1, so every proposal is 1 and any 2 proposals decide 1. There is no conflict: FLP says each protocol has *some* starting state and schedule that never decide, not that every start can be stalled.

> [!question] 5. Spiral link  
> Two Generals and FLP are both impossibility results. How do their adversaries differ, and why does that matter when you name your system model?

> [!check]- Answer & Why  
> In **Two Generals**, neither party crashes, but messages can be lost. In **FLP**, messages to live processes are never lost, but delay is unbounded and one process may crash.
>
> So "we use reliable delivery, so we are fine" removes the loss that drives Two Generals and leaves FLP untouched. A design review must state timing, message, and fault assumptions separately.

### Retention Anchors

**Primitives**

- **FLP:** deterministic + asynchronous + one possible crash means termination cannot be guaranteed alongside agreement and validity.
- **Open (bivalent) state:** both outcomes are still reachable.
- **Partial synchrony:** delays become bounded after an unknown time (GST).
- **Randomization:** coin flips give termination with probability 1.

**Causal edges**

- Tolerate a crash → must proceed without any one process → scheduler can exploit slow-looks-dead → outcome stays open.
- Safety from quorum intersection → independent of timing → survives every schedule.
- Eventual timing bounds → live processes hear each other → progress.
- Coins → the scheduler cannot fix every outcome in advance → a stall becomes vanishingly unlikely.

**Refuted**

- ~~Consensus is impossible in practice.~~ Only a specific guarantee is impossible.
- ~~Asynchronous protocols must eventually decide wrongly.~~ They can stay safe by not deciding.
- ~~Adding timeouts makes a design safe and live.~~ Timeouts should buy progress, never safety.
