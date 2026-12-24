## Chapter 8 Synthesis: Orchestration, Debugging, and Architecture

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    REQ["Requirements as numbers: volume, latency, correctness, lateness"] --> DES["Design: grain, stable ID, schema, partitions, state"]
    DES --> INT["DAG run owns an interval [start, end)"]
    DES --> STR["Streaming job: offsets and watermarks"]

    INT --> TASK["Tasks start in dependency order"]
    TASK -->|"failure or lost reply"| RETRY["Retry repeats work"]
    RETRY --> SAFE["Idempotent write, stable idempotency key"]
    RETRY -->|"old attempt still alive"| FENCE["Fencing token checked atomically with the write"]

    SAFE --> STAGE["Write to isolated staging"]
    FENCE --> STAGE
    STR --> EFFECT["Store result, then save offset (or both atomically)"]

    STAGE --> GATE{"Blocking checks pass?"}
    GATE -->|"yes"| PUB["Publish atomically"]
    GATE -->|"no"| OLD["Readers keep the old version"]
    STR -->|"bad record"| DLQ["Quarantine with reason and source position"]

    PUB --> OBS["Reconcile: same slice, grain, filter"]
    EFFECT --> OBS
    OBS -->|"mismatch"| DEBUG["Rank hypotheses, measure, locate, reproduce"]
    OLD --> DEBUG
    DLQ --> DEBUG
    DEBUG --> FIX["Fix the cause"]
    FIX --> BACK["Repair by backfill or replay, outside effects blocked"]
    BACK --> STAGE
    BACK --> VERIFY["Verify bad data and everything derived from it"]
    VERIFY --> OBS
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or think of A when | Use or think of B when | Failure if confused |
| --- | --- | --- | --- |
| **Control flow** vs **data flow** | Deciding who may start, and when | Deciding where records are written and read | A task starts on time but has no durable input to read |
| **Closed interval** vs **complete data** | The time range `[start, end)` has ended | The expected records have actually arrived | A partial day is published as final |
| **Retry** vs **backfill** | Repeating a failed attempt for the same run | Deliberately processing a range of past intervals | A large historical repair starts without checking history, order, or capacity |
| **Idempotency key** vs **fencing token** | Recognizing the *same operation* again (key stays the same) | Rejecting an *older attempt* (token changes) | Duplicate effects, or a late writer overwrites newer work |
| **Idempotent** vs **correct** | Repeating leaves the same stored result | The result matches the business rule and input | A wrong total is reproduced faithfully |
| **Blocking check** vs **warning check** | Bad data must not reach readers | Publication may continue while someone investigates | Bad data is exposed, or a minor issue stops everything |
| **Retry** vs **quarantine** | The failure is temporary, such as a timeout | The record itself fails repeatedly, such as an unreadable field | Healthy records are blocked, or good records are set aside |
| **Backfill or replay** vs **draining a backlog** | Stored output is wrong or missing and must be rebuilt | Input is waiting and existing processing is correct | Unnecessary rewrites and repeated side effects |
| **Consumer lag** vs **watermark stall** | Records are waiting to be consumed | Records are consumed but event-time windows do not fire | Consumers are added when event-time progress is the problem |

### Interleaved Practice Set

> [!question] 1. The report that emails twice  
> A nightly run owns `[March 3 00:00, March 4 00:00)`. Its single task:
>
> 1. selects sales where `sold_at >= now() - 1 day`,
> 2. appends totals to a report table,
> 3. emails finance.
>
> It has `retries = 2`. The email request times out, and the task retries an hour later. Name the problems and redesign the task.

> [!check]- Answer & Why  
> **Problems**
>
> - `now()` moves the time window, so the retry reads a different slice.
> - The append adds the totals a second time.
> - A timeout does not prove the email failed. A retry may send it again.
>
> **Redesign**
>
> - Filter with `sold_at >= start AND sold_at < end`, using the run's interval.
> - Atomically replace the March 3 output.
> - Put the email in a separate, final task, so an email retry does not repeat the database work.
> - Give the send a stable key such as `finance-report:2026-03-03`, if the email service supports one. Splitting tasks alone does not prevent a duplicate email.

> [!question] 2. The February repair  
> A fee bug affected February. Each day's balance builds on the previous day. Balances are published through March 10. The job joins an exchange-rate table. A teammate proposes running February 1–28 all at once, using today's rates. Raw input is retained long enough.
>
> What do you run, and what happens if February 12's input is missing?

> [!check]- Answer & Why
>
> - **Range:** `[February 1, March 11)`. Every balance through March 10 depends on the corrected February values.
> - **Order:** run date by date. Parallel runs could read old or unfinished balances from the previous day.
> - **Reference data:** use the rate that applied at each event's time, not today's rate.
> - **Publication:** write each date to staging, check it, then replace the old output.
> - **Missing February 12:** that run writes nothing, and later dates wait. Continuing would carry a wrong balance forward.
> - **Readers:** February 1–11 would be new while later dates remain old. If readers must not see that mix, stage the whole range and publish it together.

> [!question] 3. Green, zero lag, and frozen  
> An event-time sales dashboard has not updated for 40 minutes. All tasks are green and total consumer lag is near zero. A teammate wants to double the consumers. What do you measure, and what might you find?

> [!check]- Answer & Why  
> Inspect each input partition's **newest event time** and the watermark it contributes.
>
> One likely finding is that a partition has stopped receiving events. If it is not marked idle, it can hold back the combined watermark, so windows never fire.
>
> More consumers do not create new event times. Configure suitable idle-partition handling, or restore the missing source. Decide how to handle its records if they arrive late. Then confirm that windows fire and totals reconcile with the source.
>
> This is a hypothesis until the per-partition measurements support it.

> [!question] 4. The worker that came back  
> Attempt 1 pauses and is declared dead. Attempt 2 writes to a shared staging table and passes the audit. Before publication, attempt 1 wakes and writes into the same table. What can go wrong, and how do you prevent it?

> [!check]- Answer & Why  
> The published data may differ from the audited data. Attempt 1 is a zombie: "dead" did not stop it from writing.
>
> - Give each attempt its own staging area.
> - Give each attempt a newer fencing token.
> - Make the publication target reject old tokens **in the same atomic step** as publishing.
>
> Separate staging protects the audit. Fencing protects the published table. An idempotency key alone cannot tell the two attempts apart, because it stays the same across them.

### Novel Transfer Challenge

> [!question] Vaccine refrigerator monitoring  
> Clinic refrigerators send one temperature reading per minute into a partitioned log.
>
> - A streaming job sends a text alert if a reading exceeds 8 °C, with a target of 10 minutes.
> - A daily batch job publishes a compliance report for each refrigerator.
>
> One clinic loses its network for six hours, then uploads its stored readings. Some sensors there also report in Fahrenheit while labeling the values as Celsius.
>
> 1. Which promise can the system not keep during the outage?
> 2. How should the daily report treat the missing and late readings?
> 3. How should the suspect readings be handled?
> 4. How do you repair the history without sending old alerts again?

> [!check]- Answer & Why  
> **1. Alert timing**  
> The central system cannot check temperatures it has not received, so it cannot promise a 10-minute temperature alert during the outage. It needs a separate **missing-readings alert** driven by the current clock. A requirement to alert during outages would need local alarming at the clinic.
>
> **2. Daily report**
>
> - A day that has ended is not necessarily complete. A full day should have 1,440 distinct readings per refrigerator.
> - If readings are missing, block the compliance verdict or clearly publish it as incomplete.
> - Preserve late readings, even if the stream's windows have closed, and rerun the affected dates.
> - Replace each affected report slice so that reruns do not add duplicates.
>
> **3. Suspect readings**
>
> - Quarantine the original value, reason, and source position under a stable key.
> - Notify someone at once. A quarantined reading leaves a gap in safety monitoring.
> - Convert only when reliable evidence, such as known firmware behavior, shows the unit. Do not guess from the number alone.
> - Store corrections durably and send them through the same quality gate.
>
> **4. Safe repair**
>
> - Confirm that the input is still retained.
> - Disable outbound texts for the replay.
> - Use one controlled writer and store readings by a stable ID, such as `(sensor_id, reading_time)`.
> - Recompute affected windows and reports.
> - Check that every input ID is published or accounted for in quarantine, then recheck the temperature results.
> - Have a person review any newly discovered unsafe periods. Suppressing old automatic alerts must not hide a real exposure.
>
> **Limit of the check:** reconciliation cannot recover or detect from counts alone a reading that never reached the source log. Comparing with the expected one-per-minute schedule exposes the gap, but not the missing temperature.

**Next Steps**

- Redo problems 1–4 a few days from now without opening the answers.
- For the capstone pipeline, pick three arrows and answer: "If it crashes right here, what is left behind, and what happens next?"
