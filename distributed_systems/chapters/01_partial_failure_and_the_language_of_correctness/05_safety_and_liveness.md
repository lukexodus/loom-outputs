## Safety and Liveness

### Advance Organizer

**Where this fits.** You can now name your adversary, meaning what the network, clocks and machines are allowed to do to you. This unit covers the other half of any claim about a system: **what you are promising in spite of that adversary**. Every later design for replication (keeping copies), partitioning (splitting data across machines) and consensus (getting machines to agree) is judged against such promises.

**The problem it solves.** "The system should work reliably" cannot be tested, proved or attacked, because no one can say what event would show it to be false. You will learn to turn such sentences into **falsifiable** statements, meaning statements that a specific observable history could break.

**Two refreshers**

- An **invariant** is a statement that must be true in every state the system can reach, and a **counterexample trace** is a list of steps ending in a state where it is false.
- A **system model** is the written list of what can go wrong: which messages can be lost or delayed, which machines can crash, and what timing you may assume.

**One working word.** A **run** is one complete history of everything the system does, step by step. A run may go on forever.

**New ideas here (three, plus one drawing tool):** safety property, liveness property, and finite versus never-ending violation. The drawing tool is the "lasso".

> [!question] Entry Prediction  
> A seat-booking server is programmed to **never reply to anyone**. Two promises were made about it:
>
> - **P1:** The last seat is never sold to two people.
> - **P2:** Every buyer who asks eventually gets an answer.
>
> Which promise does this server break? If you watched it for one hour without knowing its code, which promise could you *prove* it had broken?

> [!check]- Answer & Why  
> It keeps P1: it sells nothing, so it can never sell twice. It breaks P2, because no buyer ever gets an answer.
>
> After one hour of watching, you can prove **neither** is broken. For all you can see, the answer might arrive at minute 61. You know P2 fails only because the code tells you the silence lasts forever. That gap between "broken" and "seen to be broken" is the subject of this unit.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. One ferry seat, three designs

There is one seat left. Ana and Ben both want it. The booking service keeps replicas so that it can survive a crash.

| Design | Rule | What happens |
| --- | --- | --- |
| **Silent** | Never reply | No double sale. No one ever hears anything. |
| **Eager** | Each replica sells if *its own copy* says the seat is free | Everyone hears back. Under a network partition, the seat can be sold twice. |
| **Majority** | 3 replicas. Each records the first buyer who asks it and never changes it. A buyer hears "yes" once 2 replicas record them, and "no" once 2 record someone else. | Studied below. |

Here is the eager design failing:

```mermaid
sequenceDiagram
    participant Ana
    participant R1 as Replica R1
    participant R2 as Replica R2
    participant Ben
    Note over R1,R2: Network partition, R1 and R2 cannot talk
    Ana->>R1: buy the seat
    R1-->>Ana: yes
    Ben->>R2: buy the seat
    R2-->>Ben: yes
    Note over Ana,Ben: Two people now hold one seat
```

Look at the last arrow. At that instant the damage is **done**. The partition may heal and the servers may apologise, but no later step changes the fact that two "yes" replies were sent.

#### Step 2: Run it

Save this as `seat.py`. It plays the same two requests against the eager and silent designs.

```python
def eager(buyer, replica, records):
    if records[replica] is None:      # this copy says the seat is free
        records[replica] = buyer
        return "yes"
    return "no"

def silent(buyer, replica, records):
    return None                       # never records, never answers

requests = [("Ana", "R1"), ("Ben", "R2")]   # R1 and R2 cannot talk

for design in (eager, silent):
    records = {"R1": None, "R2": None}
    winners, waiting = [], []
    for step, (buyer, replica) in enumerate(requests, start=1):  # counts 1, 2
        waiting.append(buyer)
        answer = design(buyer, replica, records)
        if answer is not None:
            waiting.remove(buyer)
        if answer == "yes":
            winners.append(buyer)
        print(design.__name__, step, "double sale:", len(winners) > 1,
              "waiting:", waiting)
```

> [!question] Predict the four output lines before running  
> What will `double sale` and `waiting` show at each step for each design?

> [!check]- Answer & Why
>
> 
>
```
eager 1 double sale: False waiting: []
eager 2 double sale: True waiting: []
silent 1 double sale: False waiting: ['Ana']
silent 2 double sale: False waiting: ['Ana', 'Ben']
```
>
> The script can announce `double sale: True` as a **final verdict**. It can only ever say someone is `waiting`. It has no line meaning "will wait forever", because a finished list of steps cannot show that.

#### Step 3: Representational. A violation that never ends

Now stress the majority design. R3 crashes for good. Ana's request reaches R1 first, and Ben's reaches R2 first.

| Step | Event | R1 | R2 | R3 | Ana / Ben hear |
| --- | --- | --- | --- | --- | --- |
| 0 | R3 crashes permanently | empty | empty | down | nothing |
| 1 | Ana reaches R1 | Ana | empty | down | nothing |
| 2 | Ben reaches R2 | Ana | Ben | down | nothing |
| 3 | Each asks the other replica and finds it taken | Ana | Ben | down | nothing |
| 4+ | They resend, again and again | Ana | Ben | down | nothing, forever |

Neither buyer has two records, so neither hears "yes" or "no". From step 3 onward the system goes round in a circle:

```mermaid
flowchart LR
    A["Run-up: R3 dies, R1 records Ana, R2 records Ben"] --> B["Ana and Ben are waiting"]
    B --> C["They time out and resend"]
    C --> D["R1 and R2 reply that they are already taken"]
    D --> B
```

This picture is a **lasso**: a finite run-up followed by a loop that repeats forever, shaped like a rope with a loop at its end. It is a finite drawing of a never-ending run.

#### Step 4: Abstract. The two kinds of promise

A **property** is a yes-or-no verdict on a whole run.

|  | **Safety property** | **Liveness property** |
| --- | --- | --- |
| Slogan | Something bad never happens | Something good eventually happens |
| How it is violated | At a specific finite point | Only by a run that goes on forever without the good thing |
| Can later steps repair a violation? | No | Before the run "ends", there is always still a chance |
| Evidence against it | A finite counterexample trace | An argument about an endless run, such as a lasso |
| Ferry example | No seat is confirmed to two buyers | Every buyer eventually gets an answer |

The precise rules, using **prefix** to mean "the first so-many steps of a run":

- **Safety:** every run that breaks the property has some prefix after which *no possible continuation* can fix it.
- **Liveness:** *every* prefix, however bad it looks, still has some possible continuation that satisfies the property.

These rules test the **sentence**, not your system. "Ana eventually gets an answer" is liveness because we can always *imagine* a continuation where the answer arrives, even if your particular code will never send it.

#### Step 5: Rewriting a vague requirement (worked example)

Vague: **"The booking system must be reliable."**

| Move | Result | Why this move |
| --- | --- | --- |
| 1. Name observable events | request sent, "yes" received, "no" received | You can only judge what can be observed. |
| 2. State the forbidden event | **S:** No two buyers ever receive "yes" for one seat. | Its violation happens at the second "yes". |
| 3. State the owed event, with assumptions | **L:** If at least 2 of 3 replicas stay up, a buyer keeps resending, and resent messages eventually get through, that buyer eventually hears "yes" or "no". | Without the assumptions, a dead network breaks L for every design. |
| 4. Attack with the silent design | Passes S, fails L | If silence passes your whole list, you forgot liveness. |

The majority design **keeps S**. Two "yes" replies would need two groups of 2 out of 3 replicas. Those groups must share a replica (set intersection), and that replica would have recorded two buyers, which its rule forbids. This relies on the model: records survive crashes (durable storage) and no replica lies (no Byzantine faults).

The majority design **fails L**. The lasso above has 2 of 3 replicas up and every message delivered. Repairing this is work for the consensus units. For now, the skill is being able to *say exactly which promise broke*.

#### Step 6: Faded example. Your turn with some support

Vague: **"Chat messages should work properly, even on bad signal."** Ana sends and Ben receives.

> [!question] Fill in the blanks
>
> - **S1:** No message appears on Ben's screen that Ana did not send. *(given)*
> - **S2:** No message ever appears ______.
> - **L:** If Ana's phone keeps ______ and the network eventually ______, then every message Ana sends eventually ______.
> - **Silent-app check:** an app that does nothing passes ______ and fails ______.

> [!check]- Answer & Why
>
> - **S2:** twice. The second copy appearing is a point of no return, so this is safety.
> - **L:** retrying; delivers a copy; appears on Ben's screen. The "if" part states what you need from the world, and "eventually" sets no deadline.
> - **Silent app:** passes S1 and S2, fails L. It never shows anything wrong because it never shows anything.
>
> Retrying creates a risk to S2, so the receiver needs durable request-ID deduplication (remembering which messages it has already accepted).

---

### First-Principles Mechanism & Misconceptions

#### Why the two kinds behave so differently

A safety violation is something that **has happened**. Adding steps to a run changes its future, never its past. So the bad prefix stays bad.

A liveness violation is something **still owed**. As long as the run can continue, the debt could still be paid. Only a run in which it is never paid counts as a violation.

This changes how you check each one:

|  | Safety | Liveness |
| --- | --- | --- |
| Testing | Can catch a violation and hand you the trace | A test that ends can only report "not yet" |
| Proof | Induction: true at the start, and no step breaks it | Show that, under the assumptions, waiting must eventually lead to progress |
| Hostile reviewer asks | "Show me that no sequence of steps reaches the bad event." | "Show me that no loop can keep me waiting." |

Your invariants from ch00.it08 are safety tools. Some safety promises need memory of the past, such as "after Ana hears yes, Ben never does". You can still write that as an invariant by including the history (the set of replies sent) in the state.

#### Misconception 1: "Liveness means low latency"

> [!question] Predict  
> Server X answers every request, but sometimes after three days. Server Y answers in 5 ms, except that one particular request is never answered. Which one satisfies "every request is eventually answered"?

> [!check]- Answer & Why  
> **Refute:** X satisfies it. Y does not, however fast it is otherwise. Latency (how long a reply takes) does not appear anywhere in the sentence.
>
> **Repair:** Liveness means the good thing happens **at some point**, with no deadline. Once you add a deadline, as in "answered within 2 seconds", the property becomes **safety**: at 2.001 seconds without a reply the violation has happened, and a later reply cannot undo it.

A client's timeout does not change this. A timeout is the client deciding to stop waiting. It is not proof that the reply will never come.

#### Misconception 2: "A system that stops responding has violated safety"

> [!question] Predict  
> A replica cut off by a partition refuses to answer for 10 minutes, then the network heals and it answers. The promises were "never double-sell" and "every request is eventually answered". Which was violated?

> [!check]- Answer & Why  
> **Refute:** Neither. Nothing was sold twice, and every request was answered in the end. If the replica had stayed silent **forever**, that would violate liveness, still not safety.
>
> **Repair:** Silence does not *do* a bad thing. It breaks safety only if the promise included a deadline. Ten minutes of silence may be unacceptable to users, but then write the deadline down as its own promise.

#### Boundary conditions: where the rules need care

- **The silent design is not safe against everything.** It passes promises that forbid bad *actions*. It fails deadline promises, which are safety too.
- **Stopping can expose a bad state.** If a server marks a seat sold and crashes before storing who bought it, "every sold seat has a recorded buyer" is broken. The violation is the bad state left behind, not the silence.
- **Liveness depends on assumptions.** "Eventually answered" must say what has to hold: which machines stay up and which messages get through.
- **Some requirements mix both.** "Each request is answered exactly once" means *at most once* (safety) and *at least once* (liveness). A known result (Alpern and Schneider, 1985) shows that any property of runs can be split into a safety part and a liveness part.
- **Claims about odds are different.** "A request succeeds with 99.9% probability" describes many possible runs, not one. This two-way test does not apply to it directly.

---

### Contrasting Cases

| Statement | Kind | What breaks it |
| --- | --- | --- |
| Two clients never hold the same lock at once | Safety | The moment of the second grant |
| Every client that asks for the lock eventually gets it | Liveness | A client passed over forever |
| Every request is answered within 2 s | Safety | The 2 s mark passing with no reply |
| Every request is eventually answered | Liveness | A reply that never comes |
| After a partition heals for good, replicas eventually hold the same value | Liveness | Replicas that stay different forever |
| **Non-example:** "The system should be fast and robust" | Not yet a property | No one can say which run breaks it |

Note the fifth row. A system that erases every replica would satisfy it. You need a safety promise beside it, such as "replicas never hold a value that no client wrote".

The disasters from **ch01.it01** fit here too. I take them to be the familiar failure shapes of split-brain, stale reads and lost updates. Two of them become:

- **Stale read:** a read that starts after a write is confirmed never returns the older value. *(Safety: broken when the old value is returned.)*
- **Split-brain:** two replicas never both act as the sole owner of the same data. *(Safety: broken when the second one acts.)*

To classify any sentence, follow this path:

```mermaid
flowchart TD
    Q1{"Can you describe a run that breaks it?"}
    Q1 -->|No| V["Too vague, name the events first"]
    Q1 -->|Yes| Q2{"Does every breaking run have a point of no return?"}
    Q2 -->|Yes| S["Safety"]
    Q2 -->|No| Q3{"Can every prefix still be rescued?"}
    Q3 -->|Yes| L["Liveness"]
    Q3 -->|No| M["Mixed, split it into parts"]
```

---

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> Without looking back: why can a two-second observation prove that "answered within 1 s" was violated, while a one-year observation cannot prove that "eventually answered" was violated?

> [!check]- Answer & Why  
> The deadline promise has a point of no return. Once one second passes without a reply, no continuation can fix it. "Eventually answered" has no such point: any observed run, however long, can still be continued with a reply. Proving it violated needs a reason why the reply can **never** come, such as a loop the system cannot leave.

> [!question] 2. Discrimination  
> Classify each: (a) A job is never run by two workers at once. (b) A submitted job is eventually run. (c) A submitted job starts within 30 s. (d) Each submitted job runs exactly once.

> [!check]- Answer & Why
>
> - (a) **Safety.** The second worker starting is the point of no return.
> - (b) **Liveness.** A job still waiting could always run later.
> - (c) **Safety.** It looks like (b), but the deadline creates a point of no return.
> - (d) **Mixed.** "Never more than once" is safety and "at least once" is liveness.

> [!question] 3. Novel transfer: be the hostile reviewer  
> A team says: "Our print queue is correct. We proved no document is ever printed twice." A worker first writes "taken" next to a job on durable storage, then prints it. After a restart it skips jobs marked "taken".
>
> (i) Write the missing promise, with its assumptions. (ii) Give a trace that breaks it. (iii) The team swaps the order to print first, then mark. Which promise breaks now, and how?

> [!check]- Answer & Why  
> **(i)** "If a job is submitted, the worker keeps restarting after crashes and eventually stays up long enough to work, and the printer works, then the job is eventually printed."
>
> **(ii)** Mark "taken", crash before printing, restart, skip the job, and repeat that skipping forever. This is a never-ending violation of liveness. The team's safety proof can be perfectly correct and the queue still loses documents. This is at-most-once behaviour.
>
> **(iii)** Print, crash before marking, restart, print again. The second printout is a finite violation of **safety**. The job does get printed, which is at-least-once behaviour. Printing is not idempotent (doing it twice differs from doing it once), so the repeat matters.

> [!question] 4. Spiral link (ch00.it08 and ch01.it01)  
> A shop has 5 items. Two clerks each sell one: both read stock as 5, and both write 4. Classify the broken promise, state it as an invariant, and give the counterexample trace.

> [!check]- Answer & Why  
> **Safety.** Invariant: `recorded stock = 5 − number of confirmed sales`, checked whenever no sale is halfway through.
>
> Trace: A reads 5; B reads 5; A writes 4 and confirms; B writes 4 and confirms. Now the stock is 4, but 5 − 2 = 3. The violation is complete at a finite step. An atomic compare-and-set would reject B's write because the value is no longer 5.
>
> A shop that refuses every sale would keep this invariant, so you also need: "every sale request is eventually answered", under stated assumptions.

---

### Retention Anchors

**Primitives**

- **Safety:** nothing bad ever happens. A violation is finite and permanent.
- **Liveness:** something good eventually happens. Only an endless run violates it.
- **Lasso:** run-up plus a loop repeated forever.

**Causal edges**

- The past cannot be changed → a safety violation cannot be repaired.
- The future is still open → a finite run cannot break liveness.
- A deadline creates a point of no return → a timed promise is safety.
- Doing nothing avoids bad actions → you must demand liveness as well.
- The world can block all progress → liveness needs stated assumptions.

**Refuted**

- ~~Liveness means low latency.~~ It sets no deadline.
- ~~An unresponsive system has violated safety.~~ Not unless a deadline was promised or it left a bad state behind.

**The reviewer's two questions, for every design from here on:** *What bad thing can never happen? What good thing must eventually happen, and under which assumptions?*

**Next:** ch01.it06, Two Generals, puts both questions to a single goal between two parties on a lossy network.
