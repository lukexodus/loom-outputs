## Chapter 7 Synthesis: Engineering Streaming Detection Pipelines

The chapter's thread is that **a detector's answer depends on what arrived, when it arrived, what was remembered, and whether anyone checked that the path still works.** "No alert" can fail at any of those points.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Sources emit records"] --> B["Stream: consumer reads at an offset"]
    B --> C{"Parse and validate"}
    C -->|"unreadable or missing field"| D["Dead-letter queue: raw, reason, pointer"]
    C -->|"valid"| E["Enrich: add fields, keep originals"]
    E --> F["Event time and watermark W = M - D"]
    F -->|"beyond allowed lateness"| G["Late path: count and search"]
    F -->|"accepted"| H["Keyed state and windows"]
    H -->|"state expires"| I["Older history forgotten"]
    H --> J["Rule judges: provisional, then final"]
    J --> K["Idempotent alert key"]
    K --> L["Alert store"]
    H --> M["Checkpoint: offset plus matching state"]
    B --> M
    M -->|"after crash: restore and replay"| B
    N["Heartbeat: is the source heard from?"] -.-> A
    O["Lag: is processing keeping up?"] -.-> B
    P["Canary: can the rule still alert?"] -.-> A
    P -.-> L
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or think of A when... | Use or think of B when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Stateless rule **B:** Stateful rule | The current record and fixed settings are enough | Earlier records matter | A restart silently erases half-finished matches |
| **A:** Tumbling window **B:** Sliding window | You want a count per reporting period | You ask "were there *ever* N within W?" | A burst is split at a boundary and missed |
| **A:** Hopping window **B:** Session window | The engine offers fixed steps; whole bursts are guaranteed only if $d \le W-S$ | You want one run of activity, ended by a quiet gap | You assume a fixed length or a guarantee that does not exist |
| **A:** Watermark delay $D$ **B:** Allowed lateness $L$ | You are tuning when the *first* answer appears | You are tuning how long it can still *change* (until $D+L$) | Alerts are slower than needed, or a provisional answer is treated as final |
| **A:** Rule span $T$ **B:** Lateness budget $D+L$ | You mean how far apart the *attack steps* can happen | You mean how delayed a *record* can be | Slow attacks or slow sources are missed |
| **A:** Saved offset **B:** Saved state | You need to know where to resume | You need what was learned before that point | Lost matches or double counting |
| **A:** Checkpoint **B:** Idempotent alert key | You are preventing loss of progress and memory | You are preventing the same alert being stored twice | Deduplication is expected to repair losses, which it cannot |

| Signal | What it answers | What it does **not** prove |
| --- | --- | --- |
| Pipeline lag | Is processing keeping up? | That every source is sending |
| Heartbeat | Is this source still heard from? | That its fields are still usable |
| Canary | Can this rule alert along the tested path? | Anything about paths the canary skips |
| Dead-letter queue (DLQ) | Which records could not be used? | That accepted records are true |
| Late-record count | Which records missed their window? | That there was no attack in them |

### Interleaved Practice Set

> [!question] 1. Four failures or five?  
> A rule alerts on **5 failed logins for one account within 60 seconds**. Failures at event times 10, 20, 30 and 40 s sit at offsets 0 to 3. The checkpoint stores "next offset" and state **in two separate writes**.
>
> a) A fifth failure (50 s) exists at offset 4. Only "next offset = 3" was saved, with no state. The consumer crashes after processing offset 3. What happens?  
> b) Now there is no fifth failure. State containing all four failures was saved, but the crash hit before the offset moved past 3. What happens?  
> c) How do you fix both, and what should the alert key contain?

> [!check]- Answer & Why  
> **a)** Memory starts empty and the consumer reads offsets 3 and 4. It counts 2, so the real alert **vanishes**. The position was ahead of the saved state.
>
> **b)** The restored state already holds the 40 s failure. Replaying offset 3 adds it again, giving a count of 5 and a **false** alert. The state was ahead of the position.
>
> **c)** Save offset and matching state in one atomic write (both succeed or neither does), or rebuild state by replaying from far enough back. Storing event IDs in state also makes a repeated insert harmless. Build the alert key from evidence, such as rule, account and the ID of the fifth failure in event-time order. Rule plus account alone is too coarse and would hide a later, separate attack.

> [!question] 2. The patient guesser  
> The same rule uses a sliding 60-second window. An attacker tries one password every **16 seconds** against one account. Failed logins across the company arrive at 2,000 per second, and each stored item takes 100 bytes.
>
> a) Does the sliding window catch the attacker? Would a tumbling minute?  
> b) Estimate state for keeping items 60 s and 3,600 s. Ignore extra retention for lateness.  
> c) Is "make the window one hour" a free fix?

> [!check]- Answer & Why  
> **a)** Neither does. Five attempts span $4 \times 16 = 64$ s. Evenly paced activity is missed when $g > T/(n-1) = 60/4 = 15$ s. A 60-second tumbling window also holds at most 4 of these attempts.
>
> **b)** Items $\approx rR$.
>
> - 60 s: $2{,}000 \times 60 = 120{,}000$ items, about **12 MB**.
> - 3,600 s: $2{,}000 \times 3{,}600 = 7{,}200{,}000$ items, about **720 MB**.
>
> **c)** No. It reaches gaps up to 900 s with a threshold of 5, but it uses 60 times the memory and lets more harmless mistakes add up. A separate slow-attack rule with its own threshold and compact state is often a better design. A still slower attacker can evade that too.

> [!question] 3. Everything is green  
> After a product update, a source renames `process_name` to `proc`. The parser requires only `timestamp` and `host`. A rule matches on `process_name`. For three days there are no alerts. Lag is near zero, the heartbeat is green, the DLQ is flat, $\text{read} = \text{passed} + \text{dead-lettered}$ holds, and the canary passes. The canary is inserted **after the parser**, using the old field names.
>
> Why is every check green, and what would you change?

> [!check]- Answer & Why  
> The records still arrive and pass the parser's weak requirements. The rule's condition is simply false, so it goes deaf without an error. Each check is honest but narrow: the canary never travels through the part that changed.
>
> Changes:
>
> 1. Have the real product on a test machine perform a harmless action that should trigger the rule. A hand-written record in the old format could still pass, even if inserted earlier.
> 2. Require the fields that rules depend on, so bad records reach the DLQ.
> 3. Watch how often each important field is present, per source.
> 4. After the fix, replay the preserved raw input for the affected period, using stable alert keys.

> [!question] 4. The missing ticket  
> A rule says: alert if a production change at 12:00 has **no** matching ticket record with event time in $[12{:}00, 12{:}05)$. Settings are $D = 2$ min and $L = 3$ min.
>
> a) At what newest event time $M$ do the first and final judgments happen?  
> b) A ticket stamped 12:03 arrives when $M = 12{:}09$. What happens?  
> c) What if, before the ticket arrived, one host with a clock an hour fast had sent a record stamped 13:06?

> [!check]- Answer & Why  
> **a)** $W = M - D$. First judgment is at $W \ge 12{:}05$, so $M \ge 12{:}07$. Final is at $W \ge 12{:}08$, so $M \ge 12{:}10$.
>
> **b)** $W = 12{:}07$. The first judgment has passed, but the window is not final, so the ticket is accepted and no alert should be raised. An absence rule must **wait until final** before alerting.
>
> **c)** $M$ jumps to 13:06 and $W$ to 13:04. The window becomes final too early, a false "no ticket" alert can fire, and the real ticket goes to the late path. Validation should compare event time with arrival time and keep implausible future timestamps from advancing the watermark. A record can be well formed and still be false.

### Novel Transfer Challenge

> [!question] The server-room doors  
> A building system streams two kinds of record: **door opened** (from door sensors) and **access granted** (from a badge server). You must alert when a door opens with no grant for that door in the 10 seconds up to and including the opening.
>
> - Door records normally arrive within 5 s, grants within 20 s.
> - A door controller that loses its network can buffer records for **4 hours**, then upload them all.
> - Security wants alerts within about a minute in normal operation.
> - Nights are very quiet, sometimes with no records for many minutes.
>
> Design the detector. Cover the key, $D$ and $L$, state expiry, outages, alert keys, recovery and monitoring.

> [!check]- Answer & Why  
> This is one reasonable design, not the only one.
>
> **Key and order.** Key state by door ID. Store both door and grant records, because either can arrive first. Use event time to decide whether a grant preceded an opening.
>
> **Timing.** For example, $D = 30$ s and $L = 25$ s. This covers the normal 20 s delay with some margin. It is an absence rule, so alert only when final, at $W \ge t + L$ for an opening at time $t$. That is about 55 s of event time, plus processing. Confirm the settings against measured delays, including the worst normal ones.
>
> **Quiet nights.** If no records arrive, $M$ and therefore $W$ stop moving. Use a timer with an explicit idle-source policy, such as trusted periodic heartbeat timestamps from each source, to advance progress. Do not let an unreachable source look like a source with nothing to report.
>
> **State expiry.** A grant at time $g$ can explain openings up to $g + 10$, and those can be accepted until the watermark passes their time plus $L$. So delete the grant only after $W > g + 10 + L$. Keep each opening until it has been judged.
>
> **Outages.** Setting $D + L$ to 4 hours would delay every alert. Keep the live settings short and send very late records to a counted late path that is searched as history, with enough records retained to do the matching. If a needed source is unhealthy at judgment time, report **"cannot verify"** instead of claiming a forced entry. Outages deserve their own alert, since an attacker could cause one.
>
> **Alert key.** Use rule ID, door ID and the door-open event ID. Live replay and late searching then name the same incident the same way. If a late grant explains an earlier alert, update that alert and keep its history.
>
> **Recovery.** Checkpoint offsets together with stored records, pending judgments and watermark progress. Send alerts before advancing the durable position past them, and let the alert key absorb repeats.
>
> **Monitoring.** Track lag, a heartbeat for every controller and the badge server listed in an inventory, late and DLQ counts, and a canary opening on a test door through the real controller path. Run the checker separately and have an independent service notice if it stops.
>
> **Limit.** Even with all of this, "no alert" means only that no violation was found in the records the system received and could check.
