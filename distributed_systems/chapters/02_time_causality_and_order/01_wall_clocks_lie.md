## Wall Clocks Lie

### Advance Organizer

**Domain map:** unreliable messages and failing nodes → **time on each machine (you are here)** → ordering events across machines.

**Problem this solves:** servers write the time next to events, and people then sort by those times or subtract them to measure "how long". Both can give wrong answers even when every program runs as written.

**Refreshers:**

- A crash erases in-memory state, including any time value a process was only remembering.
- A network can delay, lose, duplicate or reorder messages, so a machine asking another for the time does not know how old the answer is.

**Words used here:**

- A **clock** is a counter that a machine reads to get a time value.
- **True time** is an imaginary perfect clock. We use it to reason, but no program can read it directly.
- A **timestamp** is a clock reading written next to an event.
- **ms** is a millisecond (1/1000 s), and **µs** is a microsecond (1/1,000,000 s).

> [!question] Entry Prediction  
> Server A locks a user account and then sends server B a message saying so. After receiving it, B rejects a login for that account, 100 ms after the lock. Both servers run standard time-synchronization software. You merge their logs and sort by timestamp.
>
> Which line comes first? Are you certain? Write down your answer and your reason.
>
> > [!check]- Answer & Why  
> > **You cannot be certain.** The rejection really happened after the lock, but the log can show it *before* the lock. Synchronization reduces the disagreement between clocks but does not remove it. If the disagreement is larger than the 100 ms gap, in the wrong direction, the sorted log is backwards.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete failure

Suppose A's clock is **250 ms fast** and B's is **50 ms slow**.

```mermaid
sequenceDiagram
    participant A as Server A (250 ms fast)
    participant B as Server B (50 ms slow)
    Note over A: True 0 ms, lock account<br/>A stamps 250
    A->>B: account is locked
    Note over B: True 100 ms, reject login<br/>B stamps 50
```

All values are milliseconds after 12:00:00.000.

| Event | True time | Clock error | Timestamp written |
| --- | --- | --- | --- |
| A locks account | 0 | +250 | **250** |
| B rejects login | 100 | −50 | **50** |

The merged log, sorted by timestamp:

```text
50    B  reject login
250   A  lock account
```

An investigator reading this would think B rejected the login before the account was locked, and would go hunting for a bug that does not exist.

You can reproduce it:

```python
def wall(true_ms, offset_ms):
    return true_ms + offset_ms

events = [
    (wall(0,   250), "A lock account"),
    (wall(100, -50), "B reject login"),
]
for stamp, name in sorted(events):
    print(stamp, name)
```

Change `250` to `40` and run it again. The order becomes correct, although both clocks are still wrong.

#### Step 2: Name the pieces

**Clock skew** is the difference between clock readings at the same instant. We call one clock's difference from true time its **offset**, written $\theta$:

$$
s = t + \theta
$$

Here $s$ is the timestamp and $t$ is the true time. A positive $\theta$ means fast, and a negative $\theta$ means slow. The skew between A and B above is $250 - (-50) = 300$ ms.

**Clock drift** is a clock running at slightly the wrong *rate*, so its offset changes over time. It is measured in **ppm** (parts per million). At 50 ppm, a clock gains or loses 50 µs every second:

$$
50 \times 10^{-6} \times 86{,}400 \text{ s} = 4.32 \text{ s per day}
$$

Tens of ppm is a typical order of magnitude for the quartz crystals in ordinary computers. Skew is *how far apart* clocks are now. Drift is *how fast* that distance changes.

#### Step 3: The abstract rule

Take an earlier event stamped with offset $\theta_1$, and a later event stamped with offset $\theta_2$. The real gap between them is $g = t_2 - t_1 > 0$. The timestamps are backwards when $s_2 < s_1$:

$$
t_2 + \theta_2 < t_1 + \theta_1 \quad\Longleftrightarrow\quad g < \theta_1 - \theta_2
$$

> **Rule:** timestamp order contradicts real order exactly when the real gap is smaller than the amount by which the first stamp's clock was ahead of the second's.

If $g = \theta_1 - \theta_2$, the two stamps are equal and show no order. If the second clock is ahead of or equal to the first, the order cannot reverse.

> [!question] Faded Example  
> Server C is 30 ms fast. Server D is 90 ms slow. An event happens on C, and 80 ms later (true time) an event happens on D.
>
> 1. $\theta_1 - \theta_2 =$ ?
> 2. Compare it with $g$.
> 3. Compute both stamps, taking the C event as true time 0.
>
> > [!check]- Answer & Why
> >
> > 1. $30 - (-90) = 120$ ms.
> > 2. $g = 80 < 120$, so the order is **reversed**.
> > 3. C stamps $0 + 30 = 30$. D stamps $80 - 90 = -10$.
> >
> > **Why:** C's head start (120 ms) is larger than the real gap (80 ms), so D's later event does not catch up on paper.

---

### First-Principles Mechanism & Misconceptions

#### How NTP correction works

**NTP** (Network Time Protocol) lets a machine (the *client*) ask a time *server* what time it is, and then adjust its own clock. The difficulty is that the answer travels over a network and is already old when it arrives.

So NTP records four readings:

```mermaid
sequenceDiagram
    participant C as Client clock
    participant S as Server clock
    Note over C: t1, request sent
    C->>S: What time is it?
    Note over S: t2, request received
    Note over S: t3, reply sent
    S->>C: t2 and t3
    Note over C: t4, reply received
```

Let $c$ be the amount that should be **added** to the client's clock to match the server. Let $d_1$ and $d_2$ be the one-way delays of the request and the reply. Then:

$$
t_2 - t_1 = c + d_1 \qquad t_3 - t_4 = c - d_2
$$

Averaging the two gives:

$$
\frac{(t_2-t_1)+(t_3-t_4)}{2} = c + \frac{d_1-d_2}{2}
$$

The client can compute the left side. It cannot separate $d_1$ from $d_2$, so NTP **assumes they are equal** and uses the left side as its estimate of $c$. The total network time is measurable:

$$
\delta = (t_4-t_1)-(t_3-t_2) = d_1 + d_2
$$

Since neither delay can be negative, the estimate's error is at most $\delta/2$.

#### Worked example

The server is exactly right. The client is really 200 ms slow. The request takes 30 ms and the reply takes 10 ms.

| Reading | Value (ms) | Why |
| --- | --- | --- |
| $t_1$ | 800 | Sent at true 1000, and the client is 200 slow |
| $t_2$ | 1030 | Arrives 30 ms later on a correct clock |
| $t_3$ | 1031 | Server takes 1 ms to reply |
| $t_4$ | 841 | Arrives at true 1041, minus 200 |

1. **Estimate:** $((1030-800) + (1031-841))/2 = (230+190)/2 = 210$. The client adds 210 ms.
2. **Round-trip network time:** $\delta = (841-800) - (1031-1030) = 40$. The error is at most 20 ms.
3. **Reality:** it needed 200, so it is now **10 ms fast**. That equals $(30-10)/2$.

The client cannot detect this. A client that was 210 ms slow, with delays of 20 ms each way, would record **the same four numbers**. These are indistinguishable executions: the same observations from different realities.

> [!question] Faded Example  
> A client records $t_1=2050$, $t_2=2005$, $t_3=2007$, $t_4=2082$. The server is correct. In reality (hidden from the client), the client is 50 ms fast.
>
> Find the estimated correction, $\delta$, and the client's offset after applying the correction.
>
> > [!check]- Answer & Why
> >
> > - Estimate: $((2005-2050) + (2007-2082))/2 = (-45-75)/2 = -60$ ms.
> > - $\delta = (2082-2050) - (2007-2005) = 30$ ms, so the error is at most 15 ms.
> > - New offset: $+50 - 60 = -10$ ms. The client is now **10 ms slow**.
> >
> > **Why:** the correction assumed equal delays. A 10 ms error within a 30 ms round trip means the two directions differed by 20 ms (5 ms out, 25 ms back).

#### Misconception 1: "NTP-synchronized clocks agree exactly"

- **Predict:** right after a successful sync, is the offset zero?
- **Refute:** the worked example synced successfully and was still 10 ms off. Drift then starts adding error again until the next correction. The server has its own error too.
- **Repair:** synchronized means **approximately equal, with an error that depends on delay asymmetry, the server's accuracy, drift and time since the last sync**.

If a **network partition** cuts machines off from their time source, their clocks keep running and drifting. Two clocks drifting at +40 ppm and −60 ppm separate at 100 ppm, which adds 360 ms of skew per hour.

#### Corrections can make time jump

NTP can fix an offset in two ways:

- **Slew:** run the clock slightly faster or slower until it catches up. At a rate of 500 ppm, removing 100 ms takes 200 s.
- **Step:** set the clock to a new value at once. It can jump **forward or backward**.

The choice depends on the software and its settings. For example, the classic `ntpd` program by default slews small offsets and steps offsets that stay above 128 ms.

A backward step means even **one machine** can stamp a later event with a smaller time. The rule above still applies, with $\theta_1$ and $\theta_2$ being that machine's offset before and after the step.

#### Wall clock versus monotonic clock

|  | Wall clock | Monotonic clock |
| --- | --- | --- |
| Answers | "What date and time is it?" | "How much time has passed?" |
| Like | A calendar clock | A stopwatch |
| Starting point | A shared calendar convention | Arbitrary and local |
| Can be stepped or go backward? | Yes | No |
| Python | `time.time()` | `time.monotonic()` |

To measure a duration, subtract two monotonic readings:

```python
import time

start = time.monotonic()
time.sleep(0.2)
elapsed = time.monotonic() - start   # about 0.2 or slightly more
print(elapsed)
```

#### Why this matters: a failure detector

N2 suspects N1 has crashed if more than **3 s** pass without a heartbeat (a periodic "I'm alive" message). N1 sends one every second.

At true time 0, N2 receives a heartbeat and records wall = 100.0 and monotonic = 5000.0. Then NTP steps N2's wall clock **forward 4 s** at true time 0.5.

| Check at true 0.6 | Calculation | Verdict |
| --- | --- | --- |
| Wall | $104.6 - 100.0 = 4.6$ s | **Suspect** (false) |
| Monotonic | $5000.6 - 5000.0 = 0.6$ s | Alive |

If N2 takes over N1's job on that false suspicion while N1 is still doing it, you have **split-brain**.

Now suppose instead the step is **backward 4 s**, and N1 really crashes just after the first heartbeat. The wall-clock elapsed time is $t - 4$, so N2 suspects N1 only after true time 7 s. The monotonic detector does so after 3 s.

A monotonic clock fixes the *jump* problem. It does not make timeouts correct: a slow network or a paused N1 can still cause false suspicion.

#### Misconception 2: "Monotonic readings can be compared across machines"

- **Predict:** A reads 5000.0 and B reads 812.0. Did B's reading happen first?
- **Refute:** each counts from its own arbitrary starting point, often related to when that machine booted. A may simply have been running longer.
- **Repair:** subtract monotonic readings **only from the same clock**. Keeping both readings inside one running process is the safe, portable rule. Never send one to another machine to compare, or save one to disk for use after a reboot.

#### Boundary conditions

- **Monotonic does not mean perfectly accurate.** It still has rate error, and on some systems NTP slewing adjusts its rate.
- **Sleep can matter.** On Linux, the usual monotonic clock does not count time while the machine is suspended.
- **Wall clocks are still needed** for calendar facts: receipts, certificate expiry, "run at 17:00".
- **The $g$ rule explains what happened, but you usually cannot evaluate it live**, because a running system does not know $g$ or the true offsets. What it can use is a **bound**.

If every offset is guaranteed to satisfy $|\theta| \le \varepsilon$, two clocks disagree by at most $2\varepsilon$. So if $s_Y - s_X > 2\varepsilon$, X really happened before Y. If the stamps are within $2\varepsilon$, the timestamps alone **cannot decide**. The conclusion is only as trustworthy as the guarantee behind $\varepsilon$.

---

### Contrasting Cases

In each row, the first event really happens first.

| Case | Offsets (first, second) | Real gap | Stamped order | Lesson |
| --- | --- | --- | --- | --- |
| Second machine behind | +20, −20 ms | 10 ms | **Wrong** | Modest skew beats a small gap |
| Same machine, backward step | +300, 0 ms | 100 ms | **Wrong** | One machine is not automatically safe |
| Non-example: second machine ahead | −200, +200 ms | 10 ms | Right | Large skew need not reverse order |
| Non-example: large gap | +20, −20 ms | 5 s | Right | The gap exceeds the head start |

In the third row, the order is right but the stamps differ by **410 ms** for a 10 ms gap. Correct order does not imply a correct duration.

| Question | Clock | Reason |
| --- | --- | --- |
| How long did this function take? | Monotonic | Two readings, one machine |
| What time goes on a receipt? | Wall | People need a calendar moment |

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> C's offset is −120 ms and D's is +80 ms. An event happens on D, and then $g$ ms later an event happens on C. For which values of $g > 0$ are the timestamps backwards? What if the event on C happens first? Explain without only quoting the formula.
>
> > [!check]- Answer & Why  
> > **D first:** backwards when $g < 80 - (-120) = 200$ ms. At exactly 200 ms the stamps tie.
> >
> > **C first:** never backwards. The second clock (D) is ahead, so it only widens the stamped gap.
> >
> > **Why:** a later event looks later only if the real time elapsed makes up for any head start the first clock had.

> [!question] 2. Discrimination  
> Choose wall or monotonic, and justify each:  
> (a) Have 2 s passed since I sent this request?  
> (b) Has a 24-hour password-reset link expired, given that the server may reboot?
>
> > [!check]- Answer & Why  
> > **(a) Monotonic.** It is a duration within one run, and must not change if NTP steps the wall clock.
> >
> > **(b) Wall.** The deadline must survive a reboot, so store a calendar expiry time durably. A saved monotonic reading would lose its meaning. You accept some clock error, and if several servers check the link, their skew affects the exact cutoff.

> [!question] 3. Novel transfer  
> A sensor gateway X stamps a message's send as `10:00:00.500`. Server Y stamps its receipt as `10:00:00.480`. Each clock is guaranteed within ±15 ms of true time.
>
> What can you conclude about the delay and the clocks? How would you measure the network time better?
>
> > [!check]- Answer & Why  
> > Let $L$ be the true delay. The stamped difference is $-20 = L + (\theta_Y - \theta_X)$.
> >
> > - The bound gives $-30 \le \theta_Y - \theta_X \le 30$.
> > - A message cannot arrive before it is sent, so $L \ge 0$.
> > - Therefore $\theta_Y - \theta_X = -20 - L \le -20$, and $L = -20 - (\theta_Y - \theta_X) \le 10$.
> >
> > So **$0 \le L \le 10$ ms**, and Y's clock is **20 to 30 ms behind X's**.
> >
> > **Better measurement:** have Y reply. X times the round trip on its monotonic clock, and Y times its processing on its own monotonic clock. Subtract Y's duration from X's. This gives total network time without comparing clock readings across machines. It does not reveal how that time splits between the two directions.

> [!question] 4. Spiral link: defend against a hostile reviewer  
> A design says: "Our system model is asynchronous. All servers run NTP, so sorting the audit log by timestamp gives the true order of events."
>
> Identify the safety property being claimed, break it, and write a claim you could defend. Which assumption must the system model state?
>
> > [!check]- Answer & Why  
> > **Property:** "If one logged event really happened before another, it never appears after it." This is a safety property, because one finite pair of log lines can violate it.
> >
> > **Counterexample:** A is 250 ms fast, B is 50 ms slow, and B acts 100 ms after A. B's line sorts first.
> >
> > **Why the argument fails:** running NTP is a mechanism, not a guaranteed error bound. An asynchronous model does not limit message delay, and the claim also says nothing about drift or time cut off from the server.
> >
> > **Defensible claim:** "Assuming every server's clock stays within ±ε of true time, events whose stamps differ by more than 2ε are correctly ordered. Otherwise, timestamps alone do not establish the order."
> >
> > **What the model must add:** the clock-error bound $\varepsilon$, and how it is maintained: limits on sync error and drift, and what a server does when it has gone too long without syncing (for example, stop claiming the bound). This is a weaker guarantee resting on a stronger assumption than plain asynchrony.

**Exit gate:** you pass when you can get questions 1 to 4 right with their reasons, unaided. If you miss one, redo the matching worked example with new numbers.

---

### Retention Anchors

**Primitives**

- **Offset:** clock reading minus true time.
- **Skew:** disagreement between clocks. **Drift:** rate error that changes it.
- **NTP correction:** an estimate from four readings, applied by slewing or stepping.
- **Wall clock:** calendar moment. **Monotonic clock:** local elapsed time.

**Cause → effect**

- Unequal network delays → NTP estimation error, at most half the round-trip network time.
- Drift and no sync → growing skew.
- Real gap smaller than the first clock's head start → timestamps reversed.
- Wall-clock step → wrong durations → early or late suspicion.

**Refuted misconceptions**

- ~~NTP-synchronized clocks agree exactly.~~ They agree only within some error.
- ~~Monotonic readings compare across machines.~~ Only differences from the same clock mean anything.

**One sentence to keep:** use monotonic clocks for local durations, wall clocks for calendar moments, and never treat a timestamp's order as proof without a stated error bound.
