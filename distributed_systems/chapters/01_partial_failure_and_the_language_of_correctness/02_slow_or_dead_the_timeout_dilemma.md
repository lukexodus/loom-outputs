## Slow or Dead? The Timeout Dilemma

### Advance Organizer

**Where this fits:** Chapter 1 builds the language for saying what "correct" means when parts of a system break. Replication, partitioning, and consensus all have to answer one question first: **what can a machine know about another machine that has gone quiet?**

**Refreshers**

- **Messages on an Unreliable Network (ch00.it03):** a message can be delayed, lost, duplicated, or reordered, and a timeout is the sender's decision to stop waiting.
- **Three Disasters in Slow Motion (ch01.it01):** you traced failures step by step, including split-brain, where two nodes both act as the one in charge.

**Words used here**

- A **node** is one computer or process taking part in the system.
- A **timer** is a countdown that a node runs using only its own clock.

**Problem this solves:** you send a request and nothing comes back. Should you wait, give up, or hand the job to someone else?

---

> [!question] Entry Prediction  
> A shop server **A** asks a wallet server **B** to subtract $20 from Mia's $50 balance. A waits 500 ms. No reply arrives.
>
> 1. What is Mia's balance now: $50, $30, or can A not tell?
> 2. If A had waited 10 seconds and still heard nothing, would your answer change?

> [!check]- Answer & Why
>
> 1. **A cannot tell.** B may never have received the request, or may have subtracted the money and had its reply lost.
> 2. **No.** A longer wait rules out "the reply shows up between 500 ms and 10 s", but silence still does not say what B did.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete worlds

Assume B performs the subtraction by writing a commit record to its durable log, then replies `OK`. A request held only in B's memory is gone if B's process crashes.

A sees: "I sent the request at 0 ms. It is now 500 ms. I have received nothing." All of these stories produce exactly that:

| World | What happened out of A's sight | Balance at 500 ms | Can the $20 still be subtracted later? |
| --- | --- | --- | --- |
| W1 | Request was lost | $50 | No |
| W2 | B crashed before committing | $50 | No |
| W3 | Request is delayed in the network | $50 | **Yes** |
| W4 | B is running very slowly | $50 | **Yes** |
| W5 | B committed, reply was lost | $30 | Already done |
| W6 | B committed, then crashed before replying | $30 | Already done |
| W7 | B committed, reply is delayed | $30 | Already done |

So a missing reply leaves three possibilities: **not done and never will be**, **done**, and **not done yet but may still happen**.

#### Step 2: Picture it

```mermaid
sequenceDiagram
    participant A as A (shop)
    participant B as B (wallet)
    alt W1: request lost
        A-xB: subtract 20
    else W5: committed, reply lost
        A->>B: subtract 20
        Note over B: commit, balance 30
        B--xA: OK
    else W3: request delayed
        A-)B: subtract 20
        Note over A: 500 ms timer expires
        Note over B: request arrives at 900 ms, commit
    end
    Note over A: At 500 ms, A has received nothing in all three
```

#### Step 3: Name the pattern

- **Partial failure:** some part of the system fails (a node or a link) while other parts keep running, and the running parts cannot directly see what failed. A is healthy, but it does not know the state of B or of the path to B.
- An **execution** is one complete story of a run: every send, arrival, crash, and state change, in order. Each world above is an execution.
- **Indistinguishable executions:** two executions are indistinguishable to A, up to some moment, if A has observed exactly the same things at the same times in both, even though something else differs.

#### Step 4: The abstract rule

Write $\text{view}_A(E, t)$ for everything A has observed in execution $E$ up to time $t$. If A follows a deterministic rule called $\text{decide}$, then:

$$
\text{view}_A(E_1,t)=\text{view}_A(E_2,t)\;\Rightarrow\;\text{decide}(\text{view}_A(E_1,t))=\text{decide}(\text{view}_A(E_2,t))
$$

In words: **if A sees the same thing, A must do the same thing**, even if the right action differs between the two worlds.

---

#### Faded Example: ask B what happened

> [!question] Complete the worlds  
> After the timeout, A sends a second message: "Did you subtract Mia's $20?" B is running and answers from its durable log: **"I have no record of it."** This answer reaches A.
>
> Which of W1 to W7 are still possible? Can A conclude that the money will never be subtracted? (For W2 and W6, assume B has since restarted and replayed its log.)

> [!check]- Answer & Why  
> **Still possible:** W1 (request lost), W2 (crashed before committing), W3 (request still in the network), and W4 (B answered the question before getting to the original request).
>
> **Ruled out:** W5, W6, and W7, because a committed record survives in the durable log and B would report it.
>
> **A cannot conclude "never".** W3 and W4 remain. Messages can be reordered, so the question may overtake the original request. "No record" means **no record yet**.

---

### Watching for Silence: Heartbeats

A can also check on B before it has work to send. B sends a tiny "I am here" message, a **heartbeat**, every $P$ milliseconds. A restarts a timer whenever one arrives.

A **heartbeat failure detector** is this rule: if more than $T$ ms pass with no heartbeat, mark B as **suspected**. If a heartbeat then arrives, clear the mark.

"Suspected" is A's opinion about B, not a fact about B. A **false suspicion** is suspecting a node that has not crashed.

```mermaid
stateDiagram-v2
    [*] --> Trusted
    Trusted --> Trusted: heartbeat arrives, restart timer
    Trusted --> Suspected: more than T ms of silence
    Suspected --> Trusted: heartbeat arrives, restart timer
```

#### Worked Example: a short timeout

Settings: $P = 100$ ms, network delay 10 ms, $T = 150$ ms. Here is what really happens to B (A cannot see this column of events):

| Real time (ms) | Hidden event | Heartbeat reaches A at |
| --- | --- | --- |
| 0, 100, 200 | Normal sends | 10, 110, 210 |
| 300 | Heartbeat lost | never |
| 400, 500 | Normal sends | 410, 510 |
| 520 to 1000 | B **pauses** (the process freezes, then resumes) | nothing |
| 1000, 1100 | Normal sends | 1010, 1110 |
| 1150 | B **crashes** for good | nothing |

Now apply the rule, using only the arrival times.

| Step | Calculation | Detector says | Reality |
| --- | --- | --- | --- |
| 1 | Last arrival 210, so deadline is $210+150=360$ | Suspect at 360 | **False**: one lost message |
| 2 | Arrival at 410 | Clear | B was fine |
| 3 | Last arrival 510, so deadline is 660 | Suspect at 660 | **False**: B is paused |
| 4 | Arrival at 1010 | Clear | B resumed |
| 5 | Last arrival 1110, so deadline is 1260 | Suspect at 1260 | **True**: crashed at 1150 |

The real crash was noticed after $1260 - 1150 = 110$ ms. The price of that speed was two false suspicions.

#### Faded Example: a longer timeout

> [!question] Same run, $T = 350$ ms  
> Fill in: (a) Does the lost heartbeat cause suspicion? (b) Does the pause? (c) At what time is the real crash detected, and how long after the crash is that?

> [!check]- Answer & Why  
> **(a) No.** The gap from 210 to 410 is 200 ms, which is not more than 350.
>
> **(b) Yes.** The gap from 510 to 1010 is 500 ms. A suspects B at $510+350=860$ and clears it at 1010.
>
> **(c) At $1110+350=1460$,** which is $1460-1150=310$ ms after the crash.
>
> The longer timeout removed one mistake and made real detection 200 ms slower.

#### Run it

Predict the output for `T = 1050` before running this.

```python
def detector(arrivals, T, end):
    log = []
    for i, now in enumerate(arrivals):
        nxt = arrivals[i + 1] if i + 1 < len(arrivals) else end
        if nxt - now > T:
            log.append(("SUSPECT", now + T))
            if nxt != end:
                log.append(("CLEAR", nxt))
    return log

arrivals = [10, 110, 210, 410, 510, 1010, 1110]
for T in (150, 350, 1050):
    print(T, detector(arrivals, T, end=3000))
```

> [!question] Prediction for `T = 1050`  
> How many false suspicions occur, and when is the crash detected?

> [!check]- Answer & Why  
> **Zero false suspicions in this run.** The longest gap while B was alive is 500 ms.
>
> The crash is detected at $1110+1050=2160$, which is **1010 ms** after it happened. "No mistakes in this run" does not mean "no mistakes in any run".

---

### First-Principles Mechanism & Misconceptions

#### Why this happens

Nodes share no memory. A learns about B only from messages that arrive. A node that has lost power cannot send "I have died", and a lost message leaves no notice behind. Silence is therefore the **absence** of evidence, and many different causes produce the same absence.

#### The cost of choosing T

With constant delay, a crash is detected between about $T + d - P$ and $T + d$ after it happens, where $d$ is the delay. Smaller $T$ means faster detection.

Smaller $T$ also means more mistakes. Suppose each heartbeat is lost independently with probability $0.01$, with $P = 100$ ms (36,000 heartbeats per hour):

| Timeout | Losses in a row needed to fool it | Approximate false suspicions per hour from loss |
| --- | --- | --- |
| 150 ms | 1 | $36{,}000 \times 0.01 = 360$ |
| 350 ms | 3 | $36{,}000 \times 0.01^3 = 0.036$ |

The independence assumption is important. Real losses often come in bursts, such as during a network partition, so the second figure can be far too optimistic.

#### Misconception 1: "A timeout proves the request never ran"

> [!question] Predict  
> A's payment request times out. A tells Mia: "Payment failed, please pay another way." Is that message justified?

> [!check]- Answer & Why  
> **Refute:** in W5 the $20 was already subtracted and only the reply was lost. Mia could now pay twice. In W3, A might announce failure and the subtraction could happen afterward.
>
> **Repair:** a timeout means **outcome unknown**. Record it as unknown and find out more before acting as though it failed.

#### Misconception 2: "A long enough timeout eliminates false suspicion"

This concerns a network that promises **no upper limit** on how long a message or a pause can last.

> [!question] Predict  
> Your colleague sets $T$ to 10 minutes and says false suspicion is now impossible. Can you build a run that breaks this?

> [!check]- Answer & Why  
> **Refute:** let B stay alive while its next heartbeat is delayed by 10 minutes and 1 second. Nothing forbids this. A suspects a living node. The same construction works for any finite $T$: make the delay longer than $T$.
>
> **Repair:** treat $T$ as a trade between detection speed and mistake rate. Then ask of every design: **what breaks if this suspicion is wrong?**

#### Boundary conditions

- **When you learn more than silence:** if B's process crashes but its machine stays up, A may get an explicit "connection refused" or "connection reset" error. That is a different view from silence. It is not guaranteed to arrive, and it does not by itself say whether B committed before crashing.
- **If limits really were guaranteed:** with no message loss and true upper limits on delay and processing time, a long enough wait could prove that no reply is coming. It still would not show whether B committed before failing.
- **Where this model does not apply:** if caller and callee are one process, a process crash takes both down. No survivor is left waiting and guessing.

---

### Contrasting Cases

| Case | What the observer sees | Is the other side's state known? | Sensible timeout attitude |
| --- | --- | --- | --- |
| Wallet request gets no reply | Silence | No | Report unknown, not failed |
| Stop sending page views to a quiet web server | Missed heartbeats | No | Shorter $T$: a mistake only costs some capacity, if other servers can cover |
| Make a backup take over as the only writer | Missed heartbeats | No | Longer $T$ plus other protection: a mistake can cause split-brain |
| **Non-example:** wallet replies "insufficient funds" | An explicit answer | Yes, B rejected this request | No timeout guess is needed |

The second and third cases use the same detector. What differs is the **damage caused by a wrong suspicion**.

A majority quorum can help limit which side of a partition is allowed to act. It does not turn a suspicion into a fact, and using it correctly takes more rules, which later chapters build.

---

### Exit Check (Unassisted Production)

Answer each before opening its block.

> [!question] 1. Mechanism recall  
> A printer server gets a "print" request. The sender hears nothing. From memory, name the three outcome categories and give one world for each.

> [!check]- Answer & Why
>
> - **Not printed and never will be:** the request was lost.
> - **Printed:** the server printed, and the reply was lost.
> - **Not printed yet but may be:** the request is delayed or the server is slow.
>
> All three give the sender the same view: silence. A printed page cannot be taken back, so the difference matters.

> [!question] 2. Discrimination  
> A uses a 500 ms timer. Which pairs are indistinguishable to A at 500 ms?
>
> 1. Request lost / reply lost
> 2. B crashed before commit / B crashed after commit (no error reaches A)
> 3. B replies "rejected" at 200 ms / request lost
> 4. Reply arrives at 600 ms / reply never arrives

> [!check]- Answer & Why
>
> - **1: indistinguishable.** Both are silence.
> - **2: indistinguishable.** The hidden logs differ, but A's view does not.
> - **3: distinguishable.** A received a message in one and not the other.
> - **4: indistinguishable at 500 ms.** They become different at 600 ms.

> [!question] 3. Novel transfer  
> A monitor watches a video-rendering worker. Heartbeats are sent every 2 s, with delay between 0 and 50 ms and no loss. The worker sometimes pauses for up to 8 s. After a real crash, the job must be reassigned within 30 s.
>
> Choose $T$, justify both limits, and state what still goes wrong.

> [!check]- Answer & Why  
> **Lower limit:** an 8 s pause can stretch the gap between arrivals to about $2 + 8 + 0.05 = 10.05$ s, so $T$ should exceed that.
>
> **Upper limit:** the worst detection time is about $T + 0.05$ s, so $T \le 29.95$ s, assuming reassignment itself is instant.
>
> **Choice:** 15 s is defensible because it leaves room on both sides.
>
> **Remaining risk:** a 20 s pause, or a cut network link, causes a false suspicion. Two workers may then render the same job. You must check what happens when both save a result.

> [!question] 4. Spiral link (ch00.it03)  
> For each of delay, loss, and duplication, explain how it can mislead a heartbeat detector. Then say what reordering adds.

> [!check]- Answer & Why
>
> - **Delay:** stretches the gap past $T$, causing false suspicion.
> - **Loss:** removes arrivals, which also stretches the gap.
> - **Duplication:** an extra copy that arrives late restarts the timer. If B has since crashed, detection is postponed.
> - **Reordering:** an older heartbeat can arrive after newer ones and look like fresh evidence. Numbering heartbeats lets A ignore any number that is not higher than the last one accepted.
>
> A heartbeat shows that B was running **when it sent it**, not that B is running when it arrives.

---

### Retention Anchors

**Primitives**

- **Partial failure:** something breaks, the rest runs on without seeing what broke.
- **Indistinguishable executions:** different hidden stories, identical observations.
- **Heartbeat failure detector:** silence longer than $T$ produces a suspicion.
- **False suspicion:** the suspected node has not crashed.

**Causal edges**

- Same view → same decision.
- Missing reply → done, never done, or not done yet.
- Shorter $T$ → faster detection and more false suspicions.
- Longer $T$ → fewer false suspicions and slower detection.
- No upper limit on delay → every finite $T$ can be wrong.

**Refuted**

- ~~A timeout proves the request never ran.~~ The outcome is unknown.
- ~~A large enough timeout removes false suspicion.~~ A longer delay can always be constructed when no limit is promised.

**Next Steps:** A now knows it may not know whether B acted. The next unit, **Retries Without Double Effects**, asks how A can try again without taking Mia's $20 twice.
