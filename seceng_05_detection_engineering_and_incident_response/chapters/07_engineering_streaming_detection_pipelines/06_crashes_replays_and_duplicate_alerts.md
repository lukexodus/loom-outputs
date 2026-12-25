## Crashes, Replays, and Duplicate Alerts

### Advance Organizer

Your streaming detector reads events one at a time and keeps **state**, meaning what it remembers between events. This unit asks what happens when the detector process dies halfway through that work.

Two refreshers:

- **Bounded state and slow attackers:** state is stored per key and expires, so memory stays finite and a patient attacker can try to outlast it.
- **Tuning without going blind:** every mechanism that hides alerts, such as grouping or exclusion, can also hide an attacker.

The problem is that a crash erases the process's memory. Depending on what you saved and when, an alert can then appear twice or never appear. By the end you should be able to say which, before running anything.

This unit assumes one consumer reading one stream in offset order.

> [!question] Entry Prediction  
> A rule fires when a web application's process starts a shell (event A) **and** that shell then connects to an outside address (event B).
>
> The consumer saves its read offset to disk **after it fully processes each event**. It processes A, saves the offset, and then crashes before B is read. It restarts from the saved offset.
>
> How many alerts do you get: zero, one, or two? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Zero.** The saved offset says "A is done, start at the next event." But the only record that A happened was in the process's memory, which the crash erased. When B arrives, the rule sees an outside connection with no shell start before it.
>
> Saving the offset *after* processing sounds safe, and for a rule with no memory it mostly is. For a rule with memory, it is not enough.

### Intuition to Formalism

#### Step 1: the raw evidence

An intruder exploits a web application on host `web-03`. The Linux audit system records the shell starting, and then the connection. Records are trimmed to the fields that matter here:

```text
type=SYSCALL msg=audit(1798192802.114:5521): syscall=59 ppid=812 pid=4410 uid=33 exe="/usr/bin/bash"
type=EXECVE  msg=audit(1798192802.114:5521): argc=3 a0="bash" a1="-c" a2=62617368202D69203E26...

type=SYSCALL  msg=audit(1798192805.020:5530): syscall=42 pid=4410 uid=33 exe="/usr/bin/bash"
type=SOCKADDR msg=audit(1798192805.020:5530): saddr=0200115CCB0071070000000000000000
```

Here is how to read them:

- System call 59 is `execve` and 42 is `connect` (on 64-bit x86).
- The hex in `a2` begins `bash -i >&`, the start of a reverse shell.
- `saddr` decodes to `203.0.113.7`, port `4444`.
- Process 812 is the web application server (`php-fpm`), which the detector knows from its own process table.

#### Step 2: the stream the detector sees

After parsing, these records sit in a stream alongside other hosts' events. A second shell, on `web-07`, follows the same pattern.

| Offset | UTC time | Host | What happened | Meaning for the rule |
| --- | --- | --- | --- | --- |
| 100 | 10:00:01 | web-07 | scheduled backup starts | ignore |
| 101 | 10:00:02 | web-03 | `php-fpm` child runs `bash` (process **P**) | A for P |
| 102 | 10:00:04 | db-01 | internal connection | ignore |
| 103 | 10:00:05 | web-03 | P connects to 203.0.113.7:4444 | B for P: **alert X** |
| 104 | 10:00:09 | web-07 | `php-fpm` child runs `bash` (process **Q**) | A for Q |
| 105 | 10:00:11 | db-01 | internal connection | ignore |
| 106 | 10:00:14 | web-03 | routine process start | ignore |
| 107 | 10:00:20 | web-07 | Q connects to 203.0.113.7:4444 | B for Q: **alert Y** |

The rule allows 60 seconds between A and B. **The crash happens after offset 105 is processed and before 106.** At that moment, alert X has been sent and Q is half matched.

#### Step 3: what survives a crash

| Thing | Where it lives | Survives the crash? |
| --- | --- | --- |
| Events in the stream | the stream service | Yes, until its retention period ends |
| Half-matched sequences, counters, process table | consumer memory | **No** |
| Alerts already accepted | the alert store | Yes |
| Checkpoint | disk or another service | Yes |

A **checkpoint** is a saved record that tells a restarted consumer where to resume, and ideally what it remembered at that point. Something that survives a crash in this way is called **durable**.

#### Step 4: worked example with four designs

**Design 1: save the offset first, then process.** The offset is saved the moment an event is read.

1. At the crash, the saved "next offset" is 106.
2. The restart has empty memory, so Q's shell start is gone.
3. Offset 107 arrives with no matching A.

**Result: X once, Y vanishes.** A crash between saving offset 103 and sending X would have lost X too.

**Design 2: process first, then save the offset.** No state is saved.

1. At this crash point, the saved next offset is again 106.
2. Memory is again empty.

**Result: X once, Y vanishes.** Moving the save later protects the event being processed, but not what earlier events left in memory.

**Design 3: periodically save offset and state together.** The last checkpoint was taken after offset 101: *next = 102, state = {P started a shell at 10:00:02}*.

1. The restart loads that pair, so the detector is exactly as it was after offset 101.
2. It re-reads 102 to 105. Offset 103 completes P again, so **X is sent a second time**.
3. Offset 104 rebuilds Q's half match.
4. Offset 107 completes Q.

**Result: X twice, Y once.** Nothing vanished, and the price is a repeat.

```mermaid
sequenceDiagram
    participant S as Stream
    participant C as Consumer memory
    participant K as Checkpoint on disk
    participant A as Alert store
    S->>C: offsets 100 and 101
    C->>K: save next 102 and state with P
    S->>C: offsets 102 and 103
    C->>A: alert X
    S->>C: offsets 104 and 105
    Note over C: CRASH and memory is wiped
    K->>C: restore next 102 and state with P
    S->>C: offsets 102 to 105 again
    C->>A: alert X a second time
    S->>C: offsets 106 and 107
    C->>A: alert Y
```

This behavior is **at-least-once delivery**: after recovery, every event is processed one or more times, never zero. The mirror image, Design 1, is *at-most-once*: zero or one time, so things can vanish.

**Design 4: Design 3 plus a name for each finding.** Each alert gets a name built only from the evidence:

```text
R-shell-egress | v3 | web-03 | pid 4410 started 10:00:02 | audit 1798192802.114:5521
  rule           version  host    stable process key          the A event
```

The alert store follows one instruction: **insert only if this name is not already present**. The second run computes the identical name, so the store ignores it.

**Result: X once, Y once.**

This name is an **idempotent alert key**. An action is *idempotent* when doing it twice leaves the same result as doing it once.

#### Faded example: now you finish it

> [!question] Design 5: remember the oldest event you still need  
> This design saves **only an offset**, but chooses it carefully: the offset of the oldest A event that is still waiting for its B. If nothing is waiting, it saves the next unread offset. Completed matches are removed from memory. There is no alert key.
>
> (a) The offset is updated after **every** event. The crash is after 105. What happens to X and Y?
>
> (b) The offset is updated only **periodically**, last after offset 102. The crash is after 105. What changes?

> [!check]- Answer & Why  
> **(a) X once, Y once.** After 105, the only waiting A is Q's at offset 104, so the saved offset is 104. Re-reading from 104 rebuilds Q's half match, and 107 completes it. Offset 103 is not re-read, so X is not repeated.
>
> **(b) X twice, Y once.** After 102, P was still waiting, so the saved offset is 101. Re-reading from there completes P again. Q is rebuilt when offset 104 is reached.
>
> The design works because state is **rebuilt from the stream** instead of saved. It needs every fact in memory to be recoverable from the re-read events. A process table that learned about `php-fpm` weeks ago would not be rebuilt, so it would need its own saved copy.

#### Step 5: the abstract rule

Write a checkpoint as the pair $(n, S_n)$: $n$ is the next offset to read, and $S_n$ is the state after all offsets below $n$. Suppose the crash comes after offset $m-1$ is finished.

$$
\text{events processed again} = m - n
$$

In Design 3, $m - n = 106 - 102 = 4$. The alerts at risk of repeating are those fired at an offset $t$ with $n \le t < m$.

Three rules make "repeats possible, losses prevented" hold:

1. **Save position and state as one atomic write.** *Atomic* means both are saved or neither is.
2. **Do not advance past an alert that is not safe.** The alert store must first *acknowledge* (confirm it stored) every earlier alert, or the unsent alert must be inside the checkpoint.
3. **Name alerts from the evidence, not from the run.**

### First-Principles Mechanism & Misconceptions

#### Why "exactly once" does not come free

> [!question] Predict  
> "The stream holds each event once, and the consumer tracks its offset. So each event is processed exactly once." A colleague proposes fixing crashes by sending the alert and saving the offset "at the same time." Can that work?

> [!check]- Answer & Why  
> **Refute:** the alert store and the checkpoint are two separate destinations. One write finishes first, and a crash can land in the gap.
>
| Order | Crash in the gap leaves | On restart |
| --- | --- | --- |
| Send alert, then save offset | alert sent, offset old | alert sent **again** |
| Save offset, then send alert | offset new, alert unsent | alert **lost** |
>
> A shorter gap makes the problem rarer, but does not remove it.
>
> **Repair:** choose the order that repeats rather than loses, then make repeats harmless with an idempotent key. Events may be processed twice while the alert appears once.

Some platforms advertise "exactly-once" processing. Such a guarantee typically covers reads, state, and writes that the platform can commit together. Check where its boundary ends. An outside ticket or paging system usually needs its own duplicate protection.

#### Boundary conditions

The guarantee in Step 5 breaks in these cases:

- **The stream has already discarded offset $n$.** If the consumer is down longer than the retention period, events are gone. Record that interval as a coverage gap.
- **Replay does not give the same answer.** A rule is *deterministic* when the same input gives the same output. Reading the current clock or random numbers breaks this.
- **The alert store forgets keys too soon.** If it keeps keys for 10 minutes and a replay reaches back an hour, duplicates return. Keep keys at least as long as a replay can reach.
- **The stream itself contains copies.** A sender that retries can write one event twice at two offsets. Identify events by a source identity, such as the audit timestamp and serial plus host, not by offset.

#### The crash loop

Suppose one malformed record crashes the parser. The consumer restarts from the checkpoint, reaches the record, and crashes again. With a restart every 30 seconds for 2 hours, that is $7200 / 30 = 240$ restarts. Without alert keys, every alert between the checkpoint and the bad record can be sent about 240 times.

With alert keys the queue stays clean, but **detection is still stuck** at that record.

The fix is to move a repeatedly failing record to the dead-letter queue and continue. The failure count must be durable, or each restart resets it to zero. Review that queue, because an attacker who can craft a crashing record can otherwise use it to hide an action.

### Contrasting Cases

#### Case 1: a counter with a mismatched checkpoint

Rule: alert on 5 failed logins from one source IP within a fixed 60-second window (a tumbling window). Here offset and count are saved by **separate** writes, and the crash falls between them.

| Situation | Saved next offset | Saved count | Replay adds | Final count | Outcome |
| --- | --- | --- | --- | --- | --- |
| 3 real failures at 201–203, state newer | 202 | 3 | 202, 203 | 5 | **False alert** |
| 5 real failures at 201–205, offset newer | 204 | 1 | 204, 205 | 3 | **Alert vanishes** |
| Either window, saved together | matches count | matches offset | only uncounted events | correct | Correct |

An alert key cannot repair either bad row, because the error is in the **state**, before any alert is named. For copies inside the stream, count *distinct* event identities.

#### Case 2: stateless versus stateful

In "From Batch Script to Event Stream" you separated these two kinds of rule.

|  | Stateless: "shell run by `php-fpm`" (parent name is already in the event) | Stateful: "shell, then outside connection" |
| --- | --- | --- |
| Save offset after processing | No loss, possible repeat | **Can lose the alert** |
| What must be saved | offset | offset and state, or a safely early offset |

#### Case 3: good and bad alert keys

| Key built from | What goes wrong |
| --- | --- |
| Rule + current time, or a random ID | Every replay looks new, so nothing is removed |
| Rule + host | A second, separate shell on that host is **swallowed** |
| Rule + source IP + window start (for Case 1) | Good: replay computes the same name, and a new window gets a new name |
| Rule + version + process key + A event | Good: one name per distinct finding |

Including the rule version is a choice. This unit includes it by default, so a changed rule may report old evidence again rather than be silently suppressed.

**Non-example:** grouping alerts per host so an analyst sees one case is *not* idempotency. Grouping displays **different** findings together and should keep each one. Idempotency discards a second copy of the **same** finding.

#### Case 4: expiry by the wrong clock

State for P is restored correctly, but the consumer was down for 5 minutes. If expiry compares against the **current clock**, P looks older than 60 seconds and is deleted before B is read, so the alert vanishes. If expiry follows **event time**, using the watermark, P survives because the replayed events are only seconds apart.

#### Duplicates also distort your measurements

Say 20 distinct alerts contain 2 true positives, so precision is $2/20 = 10\%$. A crash loop adds 20 copies of one true alert. Counted per row, precision becomes $22/40 = 55\%$, although nothing improved. The queue doubled, and the analyst found nothing new. Measure precision per distinct finding.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> A consumer saves offset and state together every minute. Why can it repeat an alert but, under the stated conditions, not lose one? Name the conditions.

> [!check]- Answer & Why  
> After a crash it returns to an earlier, self-consistent point and processes the later events again. Alerts already sent for those events are produced again.
>
> Nothing is lost because every event after the checkpoint is re-read with the matching memory. The conditions are:
>
> - The stream still holds the events.
> - Position and state were saved atomically.
> - Earlier alerts were acknowledged or saved before the position advanced.
> - The rule gives the same result on replay.

> [!question] 2. Discrimination  
> A consumer saves offset and state atomically. Alerts go into a queue **in memory**, and a background task sends them later. A checkpoint is saved after offset 103, with P's match completed and removed. The process crashes before alert X leaves the queue. What happens?

> [!check]- Answer & Why  
> **X vanishes.** The checkpoint says offset 103 is finished and P is no longer waiting, so nothing will produce X again. The only copy was in memory.
>
> Atomic offset and state is not enough. Either wait for the alert store's acknowledgment before saving, or put the unsent queue in the checkpoint. An idempotent key removes extra copies but cannot recreate a missing alert.

> [!question] 3. Novel transfer: cloud audit logs  
> Rule: a role is assumed, and **the temporary key it issued** then creates a long-term access key within 15 minutes.
>
| Offset | Time | Record |
| --- | --- | --- |
| 500 | 12:00 | `AssumeRole` for role `deploy`, issues key `ASIA…01` |
| 501 | 12:02 | `CreateAccessKey` by `ASIA…01` |
| 502 | 12:03 | `AssumeRole` for role `deploy`, issues key `ASIA…02` |
| 503 | 12:06 | `CreateAccessKey` by `ASIA…02` |
>
> Offset and state were last saved together after offset 500. The crash is after offset 502.
>
> (a) What is sent with no alert key? (b) What happens with the key `rule + role name`? (c) Write a better key.

> [!check]- Answer & Why  
> **(a)** The checkpoint is next = 501 with `ASIA…01` waiting. The first alert is sent at 501, then sent again on replay. Offset 502 rebuilds the wait for `ASIA…02`, and 503 fires once. Total: first alert twice, second alert once.
>
> **(b)** Both findings are named `rule + deploy`. The replay copy is removed, but the **second, different** access key creation is removed too. A persistence credential goes unreported.
>
> **(c)** Use rule ID, version, account, issued temporary key ID, and the event ID of the `CreateAccessKey` record (CloudTrail calls this field `eventID`). All come from the evidence, so replay reproduces them, and the two findings differ. The event ID also separates two access keys created by the same session.

> [!question] 4. Spiral link: tuning without going blind  
> A teammate says, "Duplicates are drowning triage. Suppress any repeat of the same rule on the same host for 24 hours." Give the risk and a better fix.

> [!check]- Answer & Why  
> This is an exclusion wearing the label of deduplication. An attacker who triggers the rule once, perhaps in a way that looks harmless, gets 24 hours on that host with that behavior hidden.
>
> Instead, remove only **identical findings** with an evidence-based key. Then group the remaining distinct findings by host for display, keeping each visible inside the group. Also find out why the consumer is restarting.

### Retention Anchors

**Primitives**

- **Checkpoint:** durable resume position, plus the state that matches it or a way to rebuild that state.
- **At-least-once delivery:** nothing is skipped, and some things are processed again.
- **Idempotent alert key:** an evidence-derived name that makes a second insert have no effect.

**Causal edges**

- Crash → memory erased → half matches lost unless saved or rebuilt.
- Position ahead of state or unsent alerts → **vanished** alerts.
- Position behind sent alerts → **repeated** alerts.
- State ahead of position → double counting → **false** alerts.
- Key too fresh → duplicates survive. Key too coarse → real alerts disappear.

**Refuted misconceptions**

- "Each event is automatically processed exactly once." Crashes force a choice between possible loss and possible repetition.
- "Saving the offset after processing is enough." Not when the rule has memory.
- "Deduplication fixes recovery." It removes repeats, not losses or corrupted counts.

**Simulation habit:** mark the last checkpoint, mark the crash, restore only what was durable, replay from the saved offset, and then count each alert. You will use this when you build a streaming detector in the next unit.
