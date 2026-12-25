## From Batch Script to Event Stream

### Advance Organizer

So far your detectors have worked on a finished file: read every line, then report. During an active intrusion the file is never finished, because records keep arriving while the attacker is still working. This unit covers what changes when your script has to keep up.

You need two earlier skills first, because everything here is built from them:

- **Read, parse, keep:** your script loops over input lines, turns each JSON line into a dictionary, and keeps the ones that pass a filter.
- **Sequence rules:** a rule fires when step A is followed by step B, for the same entity, within a correlation window.

The path through this unit is:

1. **Stream and consumer:** what you are reading, and what reads it.
2. **Read offset:** where you are in it.
3. **Stateless versus stateful rules:** what else you must remember.

> [!question] Entry Prediction  
> Your sequence rule is "a web server starts a shell (A), then that same process connects out (B) within 60 seconds." A teammate schedules your batch script to run at the start of every minute, **on only the lines added since the previous run**. A arrives at 02:14:58 and B at 02:15:01. Does it alert? Write down your answer and one reason.

> [!check]- Answer & Why  
> **No.** The 02:15:00 run sees A but not B. It stores A in a dictionary, then exits, and the dictionary disappears with the process. The 02:16:00 run starts with an empty dictionary, sees B, and has nothing to link it to.
>
> The rule's logic is unchanged and correct. What broke is its **memory** between runs.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A stream and its consumer

All records, hosts and keys below are **invented teaching data**. They are already converted to simple JSON lines. The field `t` is seconds after 02:00:00 UTC, so `898` means 02:14:58.

| Offset | Record |
| --- | --- |
| 0 | `{"t":840,"action":"exec","proc":"web01:3001:6000","exe":"/bin/sh","parent_exe":"/usr/sbin/cron"}` |
| 1 | `{"t":870,"action":"AssumeRole","principal":"user/ci-deploy","issued_key":"EXAMPLE-KEY-1"}` |
| 2 | `{"t":898,"action":"exec","proc":"web01:4182:7731","exe":"/bin/sh","parent_exe":"/usr/sbin/nginx"}` |
| 3 | `{"t":899,"action":"connect","proc":"web01:950:120","dst":"10.0.0.5:5432"}` |
| 4 | `{"t":901,"action":"connect","proc":"web01:4182:7731","dst":"203.0.113.7:443"}` |
| 5 | `{"t":930,"action":"ListBuckets","key":"EXAMPLE-KEY-1","src_ip":"198.51.100.20"}` |
| 6 | `{"t":935,"action":"flow","src":"web01","dst":"203.0.113.7:443","bytes_out":48000000,"bytes_in":90000}` |

The `proc` value is your stable process key (PID plus start time), with the host name in front.

- A **stream** is an ordered sequence of records that keeps growing. New records are added at the end.
- A **consumer** is a program that reads a stream in order and does work on each record.

The table is a snapshot. A moment later there may be an offset 7.

#### Step 2: The read offset

A record's **offset** is its position in the stream. It comes from the stream, and is not a field the attacker or sensor wrote inside the record.

The consumer's **read offset** is the position it will read next. After finishing offsets 0 to 3, its read offset is 4. Think of a bookmark in a book that keeps gaining pages.

> [!question] Quick check  
> A consumer has finished offsets 0 through 4. What read offset should it save, and which action does it see first after a restart?

> [!check]- Answer & Why  
> It saves **5** and sees `ListBuckets` first. The read offset names the next unread record, not the last finished one. Saving 4 under this definition would make it process offset 4 a second time.

#### Step 3: The bookmark is not the whole story

Look at two questions you might ask of the stream.

- **"Did this flow upload more than 10 MB?"** Offset 6 answers this by itself: 48,000,000 bytes is more than 10,000,000.
- **"Did the process making this connection start as a web server's shell?"** Offset 4 cannot answer this by itself. The answer is back at offset 2.

This gives the two kinds of rule:

- A **stateless** rule decides using only the current record and fixed settings.
- A **stateful** rule also needs something it kept from earlier records. That kept information is its **state**, or memory.

The bookmark tells you where to continue. Your margin notes tell you what had happened by then. The analogy breaks in one place: a human reader still remembers some of the plot without notes, but a program that exits keeps nothing it did not save.

#### Worked example: a consumer that can resume

Here a Python list named `stream` stands in for the real stream.

```python
import json

SHELLS = {"/bin/sh", "/bin/bash"}
WINDOW = 60  # seconds

def consume(stream, offset, memory, stop_before):
    while offset < stop_before:
        rec = json.loads(stream[offset])

        # Step A: web server starts a shell. Remember which process, and when.
        if (rec["action"] == "exec" and rec["exe"] in SHELLS
                and rec["parent_exe"] == "/usr/sbin/nginx"):
            memory[rec["proc"]] = rec["t"]

        # Step B: a remembered process connects out soon enough.
        elif rec["action"] == "connect" and rec["proc"] in memory:
            if rec["t"] - memory[rec["proc"]] <= WINDOW:
                print("ALERT", rec["proc"], "at offset", offset)

        offset += 1  # this record is finished
    return offset, memory

# First run: handle offsets 0-3, then save and stop.
offset, memory = consume(stream, 0, {}, 4)
with open("saved.json", "w") as f:
    json.dump({"offset": offset, "memory": memory}, f)

# Later, in a new process: load both, then continue.
with open("saved.json") as f:
    saved = json.load(f)
consume(stream, saved["offset"], saved["memory"], len(stream))
```

Traced by hand:

| Offset | What happens, and why | Memory afterwards | Next offset |
| --- | --- | --- | --- |
| 0 | Shell, but its parent is `cron` | empty | 1 |
| 1 | Not an `exec` or `connect` | empty | 2 |
| 2 | Step A matches, so remember it | `web01:4182:7731 → 898` | 3 |
| 3 | A connection, but from an unremembered process | unchanged | 4 |
| **stop** | **Save offset 4 and the memory, then exit** | on disk | 4 |
| 4 | Loaded memory holds this process; $901 - 898 = 3 \le 60$, so **alert** | unchanged | 5 |
| 5, 6 | Neither step matches | unchanged | 7 |

The alert at offset 4 is possible only because the memory crossed the restart.

#### Faded example: your turn

> [!question] Fill in the blanks  
> A practice rule: "`AssumeRole`, then `ListBuckets` using the issued key, within 10 minutes." Legitimate automation can match this too, so treat it only as memory practice.
>
> 1. At offset 1, remember ______ → ______.
> 2. At offset 5, look up the value of the field ______.
> 3. The time difference is ______ seconds, so the rule ______.
> 4. To stop after offset 3 and resume, save ______ and ______.

> [!check]- Answer & Why
>
> 1. `EXAMPLE-KEY-1 → 870`. The issued key is the link between the two records. Keeping the principal too would make the alert more useful.
> 2. `key`. The later record names the key, not the original `AssumeRole` event.
> 3. $930 - 870 = 60$ seconds, within 600, so it **fires**.
> 4. **Read offset 4** and the **memory holding the issued key**. With the offset alone, offset 5 looks like an ordinary `ListBuckets` call.

#### The general rule

```mermaid
flowchart TD
    S["Stream: growing sequence of records"] -->|"record at offset k"| C["Consumer"]
    C --> Q{"Does the rule need earlier records?"}
    Q -->|"No: stateless"| D["Decide from this record"]
    Q -->|"Yes: stateful"| M["Use and update memory"]
    M --> D
    D --> N["Read offset becomes k + 1"]
    N --> V[("Saved: read offset and matching memory")]
    M --> V
    V -->|"after a restart"| C
```

To resume at offset $k$, a consumer needs:

$$
(k,\; M_k)
$$

Here $M_k$ is the memory built from the records **before** offset $k$. If every rule is stateless, $M_k$ is empty and $k$ is enough.

---

### First-Principles Mechanism & Misconceptions

#### Why the pair must match

A program's variables exist only while its process runs. The stream still holds the records, but a consumer that resumes at offset $k$ does not look at earlier ones again. Anything it needs from them must come from $M_k$.

A mismatch causes errors. Suppose the saved offset is 4 but the memory was saved back when the offset was 2. The consumer skips to offset 4 with no record of the shell at offset 2, and misses the alert.

You can also **rebuild** memory by re-reading older records instead of saving it. That works only if the stream still holds them and you read back far enough. Rebuilding should not be confused with starting to alert on those old records again.

#### Misconception: "A streaming detector is just the batch script run repeatedly"

> [!question] Predict  
> Your teammate fixes the missed alert by running the script every minute over the **whole** file. What new problems appear?

> [!check]- Answer & Why  
> **Refute:** A and B are now seen together, but every later run finds them again and raises the same alert again. Each run also re-reads a longer file than the last.
>
> **Repair:** process each new record once in normal running, track the read offset, and carry forward the memory that stateful rules need.

| Design | Finds A then B across a minute boundary? | Repeats old alerts? |
| --- | --- | --- |
| Rerun on the whole file | Yes | Yes |
| Rerun on new lines, empty memory | No | No |
| Consumer with read offset and memory | Yes | No, in uninterrupted running |

#### Boundaries of this model

- **A fixed list is not state.** Checking `dst` against a blocklist loaded at startup is stateless, because the list was not learned from earlier records.
- **A scheduled script can be a consumer** if it saves and reloads both the offset and the memory. How long the process lives matters less than what survives.
- **Order is assumed here.** These examples assume records sit in the stream in the order things happened. Delivery delay means a real stream does not guarantee this.
- **Crashes partway through saving** need more care than this unit covers.

#### What streaming does not fix

Streaming changes **when** a record is examined, not how good the rule is. Suppose a rule scores 200,000 benign events a day with a false positive rate of 0.0001:

$$
200{,}000 \times 0.0001 = 20 \text{ false alerts per day}
$$

If it also catches 1 real event that day, precision is $1/21$, about 4.8%. The same rule making the same decisions gives the same result in batch or streaming.

Three related traps from the wider course:

- **"A streaming blocklist is durable detection."** It is easy to run because it is stateless. The attacker can still rotate the hash or IP address cheaply.
- **"Adding more log sources improves detection."** A new source adds records to process. It helps a rule only when the rule reads its fields, those fields are complete and consistent, and any baseline it needs exists.
- **"Kill the compromised host first."** Just as a stopped consumer loses unsaved memory, powering off a host destroys evidence held only in its memory, such as running processes and open connections. Consider network isolation and evidence capture first. The best order depends on what the attacker is doing; active destruction can justify faster shutdown.

---

### Contrasting Cases

Ask one question of each rule: **"Given only this record and my fixed settings, can I always decide?"**

| Rule | Kind | What must be remembered |
| --- | --- | --- |
| One flow record has `bytes_out` over 10 MB | Stateless | Nothing |
| Destination is on a fixed blocklist | Stateless | Nothing |
| No host has contacted this destination before | Stateful | Destinations already seen |
| Uploads to one destination, added across flows, exceed 10 MB | Stateful | A running total per host and destination |
| Connections to one destination have a steady median gap | Stateful | Previous connection time and past gaps |

The first and fourth rows look alike. The difference is whether one record already contains the total you need.

#### Same detection idea, different record

Offset 2 carried `parent_exe`, so "a web server started a shell" could be decided from that record alone. Now compare a shortened, invented audit record for the same kind of event:

```
type=SYSCALL msg=audit(1798164898.000:5123): syscall=59 success=yes ppid=940 pid=4182 uid=33 comm="sh" exe="/usr/bin/dash"
```

It gives the parent's process ID, `ppid=940`, but **not the parent's executable path**. Your consumer must have kept, from earlier records, what program PID 940 was running.

So this version of the rule is **stateful**. Two consequences follow:

- If the consumer's memory began after the relevant records, it may not know what PID 940 is.
- PIDs can be reused, so the memory must not attach an old process's path to a new one.

Statefulness therefore depends on **both the rule and the fields in each record**. A sensor that adds `parent_exe` has done that remembering before the record reaches you.

**Non-example:** a long, complicated filter is not automatically stateful. Twenty conditions on fields of one record still need no earlier records.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> What must a consumer with a stateful rule have in order to resume correctly, and why is one part alone not enough?

> [!check]- Answer & Why  
> It needs the **read offset** and the **memory matching that offset**, either loaded or correctly rebuilt. The offset says where to continue but nothing about earlier events. The memory describes earlier events but does not say which record comes next.

> [!question] 2. Discrimination  
> Classify each as stateless or stateful:
>
> - (a) The executable path of an `exec` record starts with `/tmp/`.
> - (b) A principal calls an API action it has never called before.
> - (c) Five `AssumeRole` calls from one principal fail within 5 minutes.
> - (d) A login's source IP is on a fixed list.

> [!check]- Answer & Why
>
> - (a) **Stateless:** the path is in the record.
> - (b) **Stateful:** "never before" needs the actions already seen for each principal.
> - (c) **Stateful:** it needs the times of earlier failures for each principal.
> - (d) **Stateless:** the list is a fixed setting.

> [!question] 3. Novel transfer  
> Rule: "One host queries more than 50 different subdomains of one parent domain within 10 minutes." The consumer restarts after 30 such queries, then 30 more arrive, all different and all within the 10 minutes. What must survive the restart? What happens if only the read offset does?

> [!check]- Answer & Why  
> Keep the read offset and, **for each host and parent domain**, the subdomains seen with their times. Times are needed to apply the 10-minute limit.
>
> With only the offset, the count restarts at zero and reaches just 30, so the rule **misses** 60 distinct names. A plain counter would also be insufficient, because it could not tell a repeated name from a new one.

> [!question] 4. Spiral link  
> Without looking at the code, name the changes that turn your "read, parse, keep" batch script into a resumable consumer for a sequence rule.

> [!check]- Answer & Why
>
> 1. Start reading at the saved offset instead of the beginning, and keep reading as records arrive.
> 2. Load the sequence rule's memory instead of starting with an empty dictionary. On the very first run, empty is correct.
> 3. For each record, apply steps A and B using the entity and correlation window.
> 4. Advance the offset after the record is finished.
> 5. Save the offset and memory so that they describe the same point in the stream.
>
> Reading and parsing each line stay essentially the same.

**Ready to move on** when you can answer all four unaided and explain why question 3 misses.

---

### Retention Anchors

**Primitives**

- **Stream:** an ordered, growing sequence of records.
- **Consumer:** a program that reads and processes a stream.
- **Read offset:** the position of the next record to read.
- **Stateless rule:** current record plus fixed settings.
- **Stateful rule:** also needs memory from earlier records.

**Causal edges**

- Process exits → unsaved variables are lost.
- Offset restored without memory → earlier step is unknown → a sequence can be missed.
- Record carries the needed history → the rule may not need its own memory.

**Refuted misconceptions**

- Rerunning a batch script does not by itself make a streaming detector.
- Saving a bookmark does not save what you learned before it.
- Streaming the same rule does not improve its precision.

**Next:** we look inside the consumer at how each record is prepared before rules read it.
