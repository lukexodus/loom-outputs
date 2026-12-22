## Chapter 0 Synthesis: Foundations: Code, Crashes, Messages, and Proof

**[Inference] This label covers the whole sheet:** I built the connections, scenarios and answers by reasoning from your unit anchors. I have not run the code or rendered the diagram, so I cannot verify those by execution.

### Cross-Unit Mental Model Map

The chapter follows one chain of questions, and each needs the one before it:

1. What does a program remember?
2. What can disturb that memory?
3. How do we protect it?
4. How do we argue that the protection works?

```mermaid
flowchart TD
    S["State and handlers<br/>check, change, reply"]
    C["Crash erases memory"]
    L["Durable log, commit record, replay"]
    M["Messages: delayed, lost,<br/>duplicated, reordered"]
    T["Timeout and retry"]
    I["Interleaved steps"]
    U["Lost update"]
    A["Compare-and-set and<br/>serializable execution"]
    D["Deterministic state machine"]
    H["Hash, then modulo"]
    P["Invariant and counterexample"]
    R["Proof over every step"]
    Q["Majority overlap"]
    F["Failure odds and shared causes"]

    S -->|"memory can vanish"| C
    C -->|"so save before replying"| L
    M -->|"sender stops waiting"| T
    T -->|"handler may run again"| S
    S -->|"several clients share state"| I
    I -->|"read and write get separated"| U
    U -->|"prevented by"| A
    L -->|"ordered commands can be replayed"| D
    S -->|"split state across nodes"| H
    C --> P
    M --> P
    I --> P
    D --> P
    P -->|"no violation is possible if"| R
    R -->|"applied to voting"| Q
    C -->|"votes must survive restart"| Q
    Q -->|"how often is a majority missing?"| F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or meaning of A | Use or meaning of B | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **A:** `flush` / **B:** `fsync` | Hands data to the operating system, which covers a process crash | After `flush`, asks for data to reach durable storage, which covers power loss | You reply "OK" and a power cut erases the data |
| **A:** Timeout / **B:** Failure | "I stopped waiting" | "The action did not happen" | A blind retry performs the action twice |
| **A:** All-or-nothing (commit record) / **B:** Protection from other clients (compare-and-set, serializable) | A half-finished transaction is discarded | Overlapping work does not erase or misread other work | You have a log and still lose updates |
| **A:** Compare-and-set / **B:** Serializable | Checks one value and writes in one indivisible step | A promise that the result matches some one-at-a-time order | Checking one value may not protect a rule spanning several values |
| **A:** Same set of commands / **B:** Same ordered log | Says *what* was applied | Says *what and in which order* | Copies may diverge |
| **A:** Copies agree / **B:** State is correct | Every copy has the same value | The value satisfies your rule | All copies hold the same wrong answer |
| **A:** Testing / **B:** Proof | Examines the runs you tried | Covers every run the model allows | A rare ordering goes unnoticed |
| **A:** No two winners / **B:** Some winner | Follows from majority overlap plus one durable vote per node | Needs more than overlap | You expect progress that was never promised |
| **A:** Built-in `hash` / **B:** Specified hash | May be acceptable inside one process | Needed when processes must agree on placement | Two processes look for one key in different places |
| **A:** Separate machines / **B:** Independent failures | Different boxes | No shared cause in your failure model | You badly underestimate the chance of losing a majority |

### Interleaved Practice Set

**Checkpoint first.** Say what *state*, *timeout* and *invariant* mean in your own words. If one is hard, reread that unit's anchors before continuing. The problems go from simpler to harder.

> [!question] Problem 1: The gift card  
> The state is `{"A": 50}`. A request to redeem 30 from card A is delivered twice.
>
> 
>
```python
def redeem(cards, request):
    card = request["card"]
    amount = request["amount"]
    cards[card] -= amount
    if cards[card] < 0:
        return "refused"
    return "ok"
```
>
> 1. What are the replies and the final state?
> 2. Repair the handler.
> 3. Does your repair stop one purchase from being charged twice? Test it with an amount of 20.

> [!check]- Answer & Why
>
> 1. The first delivery leaves 20 and replies `"ok"`. The second leaves **-10** and replies `"refused"`. A refused request changed the state.
> 2. Check, then change, then reply:
>
> 
>
```python
def redeem(cards, request):
    card = request["card"]
    amount = request["amount"]
    if card not in cards:
        return "unknown card"
    if cards[card] < amount:
        return "refused"
    cards[card] -= amount
    return "ok"
```
>
> 3. No. With an amount of 20, the balance goes 50 → 30 → 10. The rule "balance is never negative" holds, but "each purchase is charged at most once" does not.
>
> To fix that, give each purchase an ID and remember the reply for each handled ID. A repeat returns the saved reply without charging again.
>
> **Why:** a correct invariant protects only what it states.  
> **If this was hard:** revisit state and handlers, then message duplication.

> [!question] Problem 2: The half-updated table  
> The saved starting table is `x = 100, y = 0`. The rule is `x + y = 100`. Power fails, and these survive on disk:
>
> - Log: `T1: set x=70`, `T1: set y=30`, `T1: commit`, `T2: set x=50`, `T2: set y=50`
> - Table file: `x = 70, y = 0`
>
> 1. What should recovery produce?
> 2. T2's client timed out. What did the timeout itself tell that client?

> [!check]- Answer & Why
>
> 1. Start from the saved starting table and replay committed transactions only. The result is **`x = 70, y = 30`**. T1 is applied, and T2 is discarded because it has no commit record.
> 2. Only that no reply had arrived. It did not say whether T2 committed. *We* can tell because we can see the surviving log, but the client cannot.
>
> **Why:** the table file shows an interrupted update (`70 + 0 ≠ 100`). The log lets recovery restore the rule.  
> **If this was hard:** revisit `fsync`, then commit records.

> [!question] Problem 3: Copies that agree  
> Three copies apply the same ordered log, starting with `total = 5`. Client P wants to add 10, and client Q wants to add 20. Each reads 5. P sends `set 15`, and Q sends `set 25`.
>
> 1. What do the copies hold at the end?
> 2. Are they correct?
> 3. Repair this using a compare-and-set command.

> [!check]- Answer & Why
>
> 1. If the log order is `set 15`, then `set 25`, all copies hold **25**. In the other order, all hold 15.
> 2. No. Both additions should give **35**. This is a lost update, faithfully copied three times.
> 3. P logs "if total is 5, set 15". Q logs "if total is 5, set 25". In that order, every copy accepts P and rejects Q. Q then reads 15, **recomputes** 35, and logs "if total is 15, set 35".
>
> **Why:** an ordered log gets copies to agree. It does not repair a decision made from an old read.  
> **If this was hard:** trace the lost update with one copy first, then add the other two.

> [!question] Problem 4: Five voters and their power strips  
> Nodes A, B and C share one power strip. D and E share another. A candidate wins with votes from 3 of the 5 nodes, and each node should vote once.
>
> 1. C forgets its vote after a restart. Give a trace with two winners.
> 2. Suppose votes are now saved durably. If the first strip stays off, can anyone newly win?
> 3. Move to three strips holding 2, 2 and 1 nodes. Assume each strip fails independently with probability 0.01 during some period, and nothing else fails. What is the chance that no majority is running?

> [!check]- Answer & Why
>
> 1. A, B and C vote for X, so X wins. C restarts and forgets. C, D and E vote for Y, so Y wins too. The quorums did overlap at C, but C did not keep its vote.
> 2. No. Only D and E are running, and 2 is fewer than 3.
> 3. A majority is missing only when at least two strips fail, because one failure removes at most 2 nodes.
>    - Exactly two fail: `3 × 0.01² × 0.99 = 0.000297`
>    - All three fail: `0.01³ = 0.000001`
>    - Total: **0.000298**, or 0.0298%
>
>    In the two-strip layout, under the same assumptions, the chance was at least 0.01 because one strip held a majority.
>
> **Why:** overlap needs memory to be useful, and availability depends on which failures happen together.  
> **If this was hard:** list the voters in each quorum before calculating any odds.

### Novel Transfer Challenge

> [!question] The parcel lockers  
> Three copies of a locker service apply the same ordered log of reservation commands. Assume the log order is already agreed and durably saved. Couriers retry after a timeout, so one parcel's command can appear in the log twice.
>
> 
>
```python
def apply(state, cmd):
    locker = random.choice(state["free"])
    state["free"].remove(locker)
    state["owner"][locker] = cmd["parcel"]
    return locker
```
>
> 1. Find two separate ways this design fails. Give a short counterexample for each.
> 2. Rewrite `apply`. Handle a full locker bank too.
> 3. State an invariant about where every locker is, and argue that no step can break it.
> 4. Two of the three copies share one outlet. The service needs a majority running. What is the weakness?

> [!check]- Answer & Why  
> **1. Two failures**
>
> - *Copies diverge:* all start with lockers 1 and 2 free. One copy randomly picks 1 and another picks 2 for the same command. Replaying the log after a restart may also give a different choice.
> - *One parcel takes two lockers:* command `parcel=K` appears twice. The first takes one locker, and the retry takes another. This happens even without randomness.
>
> **2. Repair.** Here the state holds a list `free` and a dictionary `locker_of`, mapping each parcel to its locker.
>
> 
>
```python
def apply(state, cmd):
    parcel = cmd["parcel"]
    if parcel in state["locker_of"]:
        return state["locker_of"][parcel]
    if len(state["free"]) == 0:
        return "full"
    locker = state["free"][0]
    state["free"].remove(locker)
    state["locker_of"][parcel] = locker
    return locker
```
>
> Taking the first free locker is deterministic if every copy starts with the same list in the same order.
>
> **3. Invariant and proof.** Every locker appears **exactly once**, either in `free` or as one parcel's value in `locker_of`.
>
> - *Start:* all distinct lockers are in `free`, and `locker_of` is empty.
> - *Repeated parcel:* nothing is written.
> - *Full bank:* nothing is written.
> - *New parcel:* one locker moves from `free` to a new dictionary entry. No entry is overwritten and no other locker moves.
>
> The rule is true at the start and preserved by every kind of step, so it is always true in this model. If you remove the repeated-parcel check, a retry can overwrite an entry. The old locker is then in neither place.
>
> **4. Shared cause.** One outlet failure removes 2 of 3 copies. The remaining copy is not a majority. Put each copy on a separate power source, then check what else they still share.
>
> **Limits:** the proof assumes only reservation commands change the state. If you add a command that releases lockers, recheck the proof. You would also need to decide how to treat an old retry that arrives after release.

**Final checkpoint:** without looking, explain how a retry, a deterministic `apply` and an invariant each mattered in the locker problem. If you can apply the same three ideas to booking seats, you are ready to build on them.
