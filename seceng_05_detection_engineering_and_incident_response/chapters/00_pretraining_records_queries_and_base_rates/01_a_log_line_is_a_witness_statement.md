## A Log Line Is a Witness Statement

### Advance Organizer

At 10:14 on a Thursday morning in Manila, something on a build machine downloads a file that nobody remembers asking for. You were not watching. What you have afterwards are **logs**: files in which pieces of software wrote down some of what they noticed.

This course is about working from those files during an **intrusion** (someone acting inside systems without being allowed to). This first unit is about reading one entry correctly, because every later conclusion rests on it.

```mermaid
flowchart LR
    A["Read one record<br/>(this unit)"] --> B["Relate many records"]
    B --> C["Write a rule that<br/>spots the behavior"]
    C --> D["Stop the intrusion<br/>and remove it"]
```

You will learn three ideas: the difference between an **event** and a **log record**, the **named field**, and the **UTC timestamp**.

> [!question] Entry Prediction  
> A Linux machine's audit system wrote these two lines. They are constructed for teaching and trimmed, and `…` marks removed material.
>
> 
>
```text
type=SYSCALL msg=audit(1798078447.412:8812): … syscall=59 success=yes … exe="/usr/bin/curl" …
type=EXECVE msg=audit(1798078447.412:8812): argc=4 a0="curl" a1="-o" a2="/tmp/u.sh" a3="https://files.example.net/u.sh"
```
>
> `curl` is a command-line download tool. Which statement do these lines support best?
>
> 1. A person typed a `curl` command.
> 2. The file `u.sh` is now saved in `/tmp`.
> 3. The operating system accepted a request to start `curl` with those four words.

> [!check]- Answer & Why  
> **Statement 3.** `syscall=59` is the request called `execve` on this kind of machine (64-bit x86), which means "start this program". `success=yes` says that this request succeeded.
>
> Statement 1 fails because scripts and other software can start `curl` with nobody typing. Statement 2 fails because starting a download tool and finishing a download are different happenings. The website could have been unreachable.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three witnesses, one night

Picture three witnesses. One stands inside the machine, one watches the network cable, and one works at the reception desk of a cloud provider. Each writes only what reaches their own post. The analogy stops there: software witnesses remember nothing they did not write down, so you cannot question them again.

All three records below are constructed and trimmed.

**Record A** comes from **auditd**, the Linux audit service that writes down what the core of the operating system (the **kernel**) reports to it. It is the pair of lines you just read.

**Record B** comes from **Zeek**, a passive tool that analyzes network traffic and writes logs about it. This one describes an encrypted session, the kind behind `https` addresses. [elastic](https://www.elastic.co/docs/reference/integrations/zeek)

```text
{"ts": 1798078448.031, … "server_name": "files.example.net", "established": true}
```

**Record C** comes from **CloudTrail**, the activity log of Amazon's cloud service (AWS).

```text
{"eventTime": "2026-12-24T02:16:52Z", "eventSource": "sts.amazonaws.com", "eventName": "AssumeRole", …}
```

`AssumeRole` is the name of one action you can request from AWS. What it gives the requester is covered later. Here you only need to see that a request with that name was recorded.

#### Representational: take each statement apart

Ask four questions of any record. Here is the worked example for Record A.

| Question | Answer for Record A | Why this answer |
| --- | --- | --- |
| What does it claim happened? | A request to start `curl` with these words succeeded | `syscall=59`, `success=yes`, and the `a0` to `a3` values |
| When? | 2026-12-24, 02:14:07.412 UTC | The number inside `audit(…)`, converted below |
| Who reported it? | The Linux audit system on one machine | The `type=… msg=audit(…)` layout is its format |
| What can it not show? | Whether the download finished, or what the file contains | Neither one is part of a request to start a program |

The lines shown also never name the machine. Adding the machine's name is an auditd setting, so you may know it only from where you collected the file.

Now a faded example. Two cells are yours to fill.

| Question | Answer for Record B |
| --- | --- |
| What does it claim happened? | An encrypted session was set up, and the name requested was `files.example.net` |
| When? | **?** (at least say what kind of number `ts` is) |
| Who reported it? | A Zeek sensor watching network traffic |
| What can it not show? | **?** |

> [!question] Faded Step  
> Fill the two missing cells.

> [!check]- Answer & Why  
> **When:** `ts` is a count of seconds, the same style as the number in Record A. It works out to 02:14:08.031 UTC (method below). For this log, `ts` is when the session was first detected, not when it ended.  
> [docs.zeek.org](https://docs.zeek.org/en/lts/_sources/scripts/base/protocols/ssl/main.zeek.rst.txt)  
> **Cannot show:** any of these is correct: what was sent inside the encryption, whether a file was saved, or which program on the machine started the session. The sensor sits outside the machine and reads traffic, so the machine's internal activity never reaches it.
>
> A and B are about 0.6 seconds apart and mention the same name. It is reasonable to suspect they concern the same download, but that is an **[Inference]**. Neither record states it, and the trimmed Record B does not even say which machine was involved.

#### Abstract: the three ideas

**1. Event and log record.** An **event** is something that happened. A **log record** is a written statement about an event, made by a particular component. They are not one-to-one. In auditd, one event can produce several lines, and those lines share a time stamp and serial number. That is why both lines of Record A carry `1798078447.412:8812`. An event can also produce no record at all. [docs.redhat.com](https://docs.redhat.com/ko/documentation/Red_Hat_Enterprise_Linux/6/html/security_guide/sec-understanding_audit_log_files)

**2. Named field.** A **named field** is a label attached to a value, so you know what the value is supposed to mean.

| Written as | Field name | Value |
| --- | --- | --- |
| `success=yes` | `success` | `yes` |
| `exe="/usr/bin/curl"` | `exe` | `/usr/bin/curl` |
| `"eventName": "AssumeRole"` | `eventName` | `AssumeRole` |

The third style, with braces, quotes and colons, is called **JSON**. It is another way of writing named fields.

Read a name as defined by its reporter. In auditd, `exe` is the path to the program file that was used. A different source may use another name for a similar idea, or a similar name for a different one. [docs.redhat.com](https://docs.redhat.com/en/documentation/Red_Hat_Enterprise_Linux/7/html/security_guide/sec-understanding_audit_log_files)

**3. UTC timestamp.** A **timestamp** is a recorded moment. **UTC** (Coordinated Universal Time) is the shared reference clock that does not depend on where you are. You will meet it in two forms:

- **Text form:** `2026-12-24T02:16:52Z`. The `T` separates date from time, and `Z` means an offset of zero from UTC. [rfc-editor](https://www.rfc-editor.org/rfc/inline-errata/rfc3339.html)
- **Count form:** `1798078447.412`, which is Unix time, the seconds counted since the start of 1 January 1970 UTC. [docs.redhat.com](https://docs.redhat.com/es/documentation/Red_Hat_Enterprise_Linux/7/html/security_guide/sec-understanding_audit_log_files)

#### Worked conversion

Midnight UTC starting 24 December 2026 is `1798070400`. Drop the fraction `.412` for now.

1. Find the seconds since midnight: $1798078447 - 1798070400 = 8047$. This removes all earlier days.
2. Take out whole hours: $8047 = 2 \times 3600 + 847$, so the hour is 02.
3. Take out whole minutes: $847 = 14 \times 60 + 7$.
4. Restore the fraction: **02:14:07.412 UTC**.

Manila is 8 hours ahead of UTC:

$$
\text{Manila} = \text{UTC} + 8\text{ h} \quad\Longrightarrow\quad \text{UTC} = \text{Manila} - 8\text{ h}
$$

So Record A happened at **10:14:07 Manila time**. Keep your investigation notes in UTC and convert only when telling a person. Mixing clocks can make an effect appear to come before its cause.

A timestamp comes from the reporter's clock, which can be wrong. Reporters also stamp different moments. CloudTrail's `eventTime` is when the request was completed, in UTC, while Zeek's `ts` above marks first detection. The auditd pages used here give the time format but do not settle which instant during a request the stamp marks **[Unverified]**. [aws.amazon.com](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-supported-tls-details.html)

### First-Principles Mechanism & Misconceptions

A record exists on your screen only if a whole chain worked.

```mermaid
flowchart TD
    E["Event happens"] --> S{"Can this component<br/>see it?"}
    S -- No --> N1["No record"]
    S -- Yes --> R{"Set to record<br/>this kind of thing?"}
    R -- No --> N2["No record"]
    R -- Yes --> W{"Able to capture<br/>and write it?"}
    W -- No --> N3["Record lost"]
    W -- Yes --> D{"Delivered to<br/>you yet?"}
    D -- No --> N4["Not visible yet"]
    D -- Yes --> Y["Record on your screen"]
```

#### Misconception 1: "A log is a complete recording of reality"

> [!question] Predict  
> A machine runs the audit service, a Zeek sensor watches its network, and CloudTrail is on. Is everything that happens now recorded somewhere?

> [!check]- Answer & Why  
> **No.** Each link in the chain can drop things.

**Refute.** Real examples for each reporter:

- **auditd** follows rules, and a rule can say that no records are to be generated. It also counts records thrown away because the kernel's waiting line overflowed. [manpages.ubuntu.com](https://manpages.ubuntu.com/manpages/jammy/man8/auditctl.8.html)[manpages.ubuntu.com](https://manpages.ubuntu.com/manpages/kinetic/en/man8/auditctl.8.html)
- **CloudTrail** by default does not log data events, such as reading or writing a stored file. [aws.amazon.com](https://docs.aws.amazon.com/appsync/latest/devguide/cloudtrail-logging.md)
- **Zeek** can miss traffic, and it keeps a `capture_loss.log` estimating how much. The requested name can also be hidden from it when newer privacy features stop sending that name in readable form. [docs.zeek.org](https://docs.zeek.org/en/lts/logs/capture-loss-and-reporter.html)[docs.zeek.org](https://docs.zeek.org/en/lts/logs/ssl.html)

**Repair.** A log is a **selection**: what one component could see, was set to record, and managed to keep.

A record can also mislead. Someone with enough control of a machine may be able to stop or alter its reporting. Auditing, for instance, has a setting that can temporarily disable it. Treat a record as evidence to weigh, not as proof. [manpages.debian.org](https://manpages.debian.org/testing/auditd/auditctl.8.en.html)

#### Misconception 2: "If nothing was logged, nothing happened"

> [!question] Predict  
> It is 02:18 UTC. You search the delivered CloudTrail files for an action you believe happened at 02:16:52, and find nothing. What can you conclude?

> [!check]- Answer & Why  
> **Very little yet.** CloudTrail typically delivers logs about 5 minutes after a request, on average, with no guarantee of that time. Only about one minute has passed. [aws.amazon.com](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/get-and-view-cloudtrail-log-files.html)

**Refute.** An empty search has at least three explanations: it did not happen, it happened and was not recorded, or it was recorded and has not reached the place you looked. Order can mislead too: CloudTrail log files do not list requests in any particular order, so read the timestamps and not the line positions. [aws.amazon.com](https://docs.aws.amazon.com/marketplace/latest/developerguide/logging-agreement-api-calls-with-cloudtrail.md)

**Repair.** A missing record counts against an event only after you can answer yes to all of these:

1. Could this component see that kind of event?
2. Was it set to record it, and running at the time?
3. Is there no sign of lost records?
4. Has enough time passed for delivery, and did you search the right time range in UTC?

Even then, say "I found no record", which is what you know.

### Contrasting Cases

| Item | Log record? | What separates it |
| --- | --- | --- |
| Record A (two auditd lines) | Yes | A component's statement about one event, with a time |
| Record C (CloudTrail) | Yes | Different layout and reporter, same parts: action, time, source |
| "The laptop got hacked last night" | **No** | A person's conclusion, with no reporting component, fields or exact time |
| A settings file saying "record sign-ins" | **No** | Describes how something is set up, not a thing that happened |

The settings file is still useful: it helps answer question 2 in the list above.

| Time written | Do you know the exact moment? |
| --- | --- |
| `2026-12-24T02:14:07Z` | Yes, in UTC |
| `2026-12-24T10:14:07+08:00` | Yes, the same moment, written with Manila's offset |
| `2026-12-24 02:14:07` | **No.** The clock it refers to is not stated |

For offsets such as `+08:00`, subtract the offset from the written time to get UTC. [ietf](https://www.ietf.org/rfc/inline-errata/rfc3339.html)

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name the four things that must go right between an event and a record appearing in front of you.

> [!check]- Answer & Why  
> The component can **see** it, is **set to record** it, is **able to capture and write** it, and the record has been **delivered** to where you are looking. Each is a separate point of failure, so fixing one (say, turning on a setting) does not guarantee the others.

> [!question] 2. Discrimination  
> Using only Record C, which of these are supported?  
> (a) An `AssumeRole` request is recorded with completion time 02:16:52 UTC.  
> (b) The file downloaded in Record A caused that request.  
> (c) The request was made from the build machine.

> [!check]- Answer & Why  
> **Only (a).** For (b), coming 2 minutes 45 seconds later is consistent with cause but does not show it, since unrelated things happen close together all the time. For (c), no field shown names where the request came from. Full CloudTrail records carry more fields, but you cannot claim what you have not read.

> [!question] 3. Novel transfer  
> A **DNS lookup** asks where a computer with a given name can be found. You receive this constructed, trimmed Zeek record of one:
>
> 
>
```text
{"ts": 1798135200.5, … "query": "files.example.net"}
```
>
> State what it claims, the UTC and Manila date and time, who reported it, and one thing it cannot show. Use `1798070400` as midnight UTC starting 24 December 2026.

> [!check]- Answer & Why  
> **Claim:** a lookup for the name `files.example.net` was observed.  
> **Time:** $1798135200.5 - 1798070400 = 64800.5$ seconds, and $64800 = 18 \times 3600$, so **24 December, 18:00:00.5 UTC**. Adding 8 hours gives **25 December, 02:00:00.5 in Manila**. The date changes, which is why dates belong in your notes along with times.  
> **Reporter:** a Zeek network sensor.  
> **Cannot show:** that anything was then downloaded, or that a person wanted to visit the name. Asking where something is differs from going there.

> [!question] 4. Link to what you know  
> A `capture_loss.log` entry shows `"gaps": 41` and `"acks": 9944`. Zeek uses `acks` as the number of checkpoints it examined and `gaps` as the number where traffic was missing. What percentage is that, and may you say that nothing important was missed?

> [!check]- Answer & Why  
> $\frac{41}{9944} \times 100 \approx 0.41\%$. The loss is small, but you **may not** say nothing important was missed. The percentage tells you how much was missing, not which parts.

### Retention Anchors

**Primitives**

- **Event:** something that happened.
- **Log record:** one component's statement about an event.
- **Named field:** a label plus a value, with the meaning set by the reporter.
- **UTC timestamp:** a moment on the shared reference clock, written as `…Z` text or as seconds since 1970.

**Four questions for any record:** What does it claim? When (and which moment is stamped)? Who reported it? What can it not show?

**Causal edges**

- Event → seen → selected → written → delivered → readable by you.
- A break at any link → no record in front of you.

**Refuted**

- ~~A log is a complete recording.~~ It is a selection.
- ~~No record means no event.~~ First show that a record should have been there by now.
