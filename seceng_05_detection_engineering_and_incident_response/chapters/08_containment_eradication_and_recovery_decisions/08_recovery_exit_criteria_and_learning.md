## Recovery, Exit Criteria, and Learning

### Advance Organizer

**Where you are.** This is the last step of the containment, eradication and recovery chapter. After it come full rehearsals on unseen data.

**What you bring.**

- *Eradication* means removing every foothold the attacker holds, tracked in a foothold inventory.
- *Detections as software* means a rule is a version-controlled file, tested against attack and harmless replays and run in shadow mode (it records matches but pages nobody) before it goes live.

**The problem this solves.** You have removed what you found and the service works again. You now need to answer two questions:

1. What evidence allows you to say the incident is over?
2. What must change so that the next attempt is caught sooner?

> [!question] Entry Prediction  
> A web shop was broken into. The team removed the attacker's footholds and rebuilt the affected server. Health checks (automatic "does the site respond?" tests) are passing, and there have been no alerts for three days.
>
> Which is the weakest support for "it is over"? Commit to an answer and a reason.  
> (a) the passing health checks (b) the three quiet days (c) both, for different reasons

> [!check]- Answer & Why  
> **(c).**
>
> - Health checks test whether customers are served. The site also served customers normally *during* the intrusion, so a passing check cannot separate "attacker present" from "attacker gone".
> - Quiet means something only if an alert *would have appeared* had the attacker acted. A rebuilt server that records nothing is also perfectly quiet.
>
> If you chose (b) alone, you saw the second problem. The first matters because restored service is the moment people most want to stop looking.

---

### Concrete-to-Abstract Model

#### The case

A shop runs eight web servers, `web-01` to `web-08`. The application program, `appserver`, creates image thumbnails by handing the uploaded filename to a shell. On 2026-12-14 an attacker put extra commands inside a filename. These simplified records from `web-07` and the cloud are normalized to UTC:

```text
[A] Linux audit, web-07
02:11:04 execve pid=8812 ppid=2210(appserver) uid=998 exe=/usr/bin/dash
         a0="sh" a1="-c" a2="mkthumb x.jpg;curl ...metadata-service... "
02:11:05 execve pid=8814 ppid=8812 uid=998 exe=/usr/bin/curl

[B] Egress flow, recorded after address translation
02:11:09 src=<shared NAT address> dst=198.51.100.23:443 up=48KB down=3KB

[C] Cloud API audit log
02:19:40 AssumeRole caller=shop-web-role src=203.0.113.50
         target=report-reader session=rpt-sync
```

| Record | What it supports | Its limit |
| --- | --- | --- |
| A | A program the app never needs (`curl`) ran under `appserver` | Does not show what left the server |
| B | Data went out over encrypted TLS | The shared address does not identify the server; matching by time is a weak link |
| C | The server's temporary credential was used from outside the shop's network | Does not show which files were read |

The attacker also added a weekly scheduled job (a *cron* entry) on `web-07`. The team detected the intrusion on 12-17, cut off old credentials at 22:00, removed the footholds, rebuilt `web-07`, and restored service on **12-18 at 06:00**.

#### From "restored" to "closed"

===MERMAID_DIAGRAM=== below shows that restoring service is a middle state.

```mermaid
stateDiagram-v2
    [*] --> Contained
    Contained --> Eradicated: known footholds removed
    Eradicated --> Restored: rebuild from known-good
    Restored --> Monitoring: sensors proven to work
    Monitoring --> Monitoring: sensor blind, restart that window
    Monitoring --> Contained: attacker is back
    Monitoring --> Closed: every exit criterion met
    Closed --> [*]
```

#### Three new ideas

**1. Recovery exit criteria** are conditions, written down *before* you judge them, that must all be shown by evidence before the incident is closed. Each one needs five parts:

| Part | Question it answers |
| --- | --- |
| Claim | What exactly do we say is true? |
| Evidence | Which record or listing would show it? |
| Proof of sight | How do we know that evidence would appear if the claim were false? |
| Window | Over what period? |
| Owner | Who checks and signs? |

Here are the criteria for the shop:

| ID | Claim | Evidence and proof of sight | Window |
| --- | --- | --- | --- |
| E1 | Every inventoried foothold is gone, on all hosts and in the cloud account | Fresh listing of scheduled jobs, services, SSH keys, access keys and role trust policies (the *current state*, not the log of a delete command) | At restore and again at close |
| E2 | The entry weakness is closed on every server | Upload a harmless test name, `x.jpg;id`; the `id` program must not run. A canary proves execution records still arrive | At restore and after each redeploy |
| E3 | Stolen credentials no longer work | No successful call from sessions issued before the cutoff; old database password rejected | Longest session life (12 h here) plus delivery delay |
| E4 | No attacker behavior has returned | No unexplained match from the watches below; canaries and heartbeats unbroken | 14 days (derived below) |
| E5 | The business function works | Health checks pass | At restore and ongoing |

E5 is required, but it says nothing about E1 to E4.

**2. Re-entry monitoring** is a temporary, targeted watch for this attacker returning, built from this incident's evidence. It covers every kind of foothold, not only the front door.

| Watch for | What it catches | What it misses |
| --- | --- | --- |
| Unexpected program running under `appserver` | Same entry path, with any new tool | A different entry path |
| Writes to scheduled jobs, services or SSH keys | Persistence planted again (cron jobs do *not* run under `appserver`) | Persistence in the cloud |
| New access keys or trust policy edits | Cloud-side persistence | Misuse of existing access |
| Server role used from an address other than the shop's | Stolen credentials | An attacker working from inside a server |
| Any call by a session issued before the cutoff | Someone still holding stolen credentials | Newly stolen ones |
| Connections to `198.51.100.23` or `203.0.113.50` | A return from the same addresses | A return from any new address |

The last row is a blocklist match. Keep it, because it is cheap and produces little noise. Do not rely on it: on the Pyramid of Pain, an IP address costs the attacker very little to change. Running a program the application never runs is closer to a required step, so it is harder to avoid.

#### How long to watch

A window should be at least long enough for the slowest known way of coming back to show itself, plus the time records take to arrive. A streaming rule that is still waiting for late events has not finished judging that period.

Even then, quiet is limited evidence. By the rule of three, 14 quiet days put a rough 95% upper bound of $3/14 \approx 0.21$ returns per day. That does not exclude a return about once every five days. The bound also assumes independent random trials, which an attacker who chooses when to act does not give you.

> **The invariant:** close an incident on evidence of absence that *would have shown presence*. Silence from an untested sensor counts for nothing.

**3. A blameless post-incident review** is a structured look back that asks how tools, data and working conditions allowed each event, instead of who is at fault. It assumes people acted reasonably on what they could see then, and uses the decision log to recover what that was.

| Blame framing (stops learning) | System framing (produces a change) |
| --- | --- |
| "The developer wrote unsafe code." | "Why could a filename reach a shell, and why did no test catch it?" |
| "The builder of the new server forgot the audit rules." | "Why could a server go into service without proving that it records?" |

Blameless does not mean without ownership. Every action still gets an owner, a due date and a test that shows it is done. People who fear punishment report less, and unreported facts leave gaps unfixed.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: can we close at 72 hours?

It is 12-21 at 06:00. A **canary** (a harmless marked program launched hourly under `appserver`, which the rule must detect) should have arrived 72 times per server.

```text
canary detections   web-01..06, web-08: 72/72 each     web-07: 0/72
agent heartbeat     all eight servers: present
re-entry matches    none (canaries counted separately)
12-18T07:40 cloud   ListBuckets session_issued=before_cutoff
                    src=203.0.113.50 errorCode=AccessDenied
```

**Step 1: Test the sensors before reading the silence.** `web-07` has a heartbeat but no canary. The heartbeat shows the agent is alive. The canary tests the whole path from event to rule. *Why first:* every "no matches" result depends on this.

**Step 2: Find the cause.** The image used for the rebuild lacked the audit rule for program execution. *Why it matters:* the rebuilt server, the one with the worst history, is the blind one.

**Step 3: Read the denied call.** Cutting off old sessions worked. Someone at the attacker's address also still held a stolen credential 9 h 40 min after the cutoff and tried it. *[Inference]* The attacker has not given up. *Why it matters:* a denied call is not a re-entry, but it argues against shortening any window.

**Step 4: Judge each criterion.**

| ID | Verdict | Reason |
| --- | --- | --- |
| E1 | Met so far | Listings are clean; repeat at close |
| E2 | Not shown for `web-07` | No execution records, so "`id` did not run" is unproven |
| E3 | Met | Only denied use, and all old sessions have now expired |
| E4 | Not met | `web-07` has had no valid observation time |
| E5 | Met | Health checks pass |

**Step 5: Act.** Load the rule, confirm that a canary arrives, repeat the E2 test, and **start the 14-day window for `web-07` from that moment**. Record that 72 hours of its execution history do not exist. That is a gap statement, not "nothing happened".

#### Faded step 1: choose the window

> [!question] Set the minimum window  
> Known facts: temporary credentials live at most 12 hours. The attacker's cron job fired weekly, and a copy could exist somewhere you did not look. The longest pause between attacker actions was 3 days 4 hours. Records can arrive 30 minutes late.
>
> 1. What is the minimum window?
> 2. Why might the team choose 14 days anyway?

> [!check]- Answer & Why
>
> 1. Take the longest return interval, not the sum: $\max(12\text{ h},\ 7\text{ d},\ 3\text{ d }4\text{ h}) = 7\text{ d}$. Add delivery delay: **7 days 30 minutes**.
> 2. Fourteen days covers two weekly firings and leaves margin for slower behavior you never observed. It is a judgment about cost against risk, not a proof. The 12-hour figure governs E3 only; it says nothing about cron jobs or new theft.

#### Turning gaps into changes

Walk the attack timeline one step at a time and ask these questions in order.

```mermaid
flowchart TD
    A["One attacker step on the timeline"] --> B{"Record exists with the needed fields?"}
    B -- No --> D["Data requirement"]
    B -- Yes --> C{"Arrived in time to act?"}
    C -- No --> D
    C -- Yes --> E{"Did a rule fire?"}
    E -- No --> R["New tested rule"]
    E -- Yes --> F{"Acted on in time?"}
    F -- No --> T["Fix noise or routing, then test"]
    F -- Yes --> K["Keep the replay as a test"]
```

For the shop:

| Gap | Record existed? | Becomes |
| --- | --- | --- |
| G1: injected program ran | Yes (A), no rule | Tested rule |
| G2: server role used from outside | Yes (C), no rule | Tested rule |
| G3: which files did `report-reader` read? | No: file-read *data events* were off | Data requirement |

#### Worked example 2: G1 becomes a tested rule

**Step 1: Name the required behavior.** To do anything with a separate tool, the injected command must run a program other than the shell and the thumbnail maker.

**Step 2: Check the volume.** "Alert on any shell under `appserver`" matches every upload: 1,200 alerts a day. With capacity for 20, the backlog grows by $1200 - 20 = 1180$ a day. Select the *unexpected* program instead.

**Step 3: Replay 14 days of harmless traffic.** The new selection matches twice, both from a known certificate checker. Exclude that one file by exact path and hash, since a broad exclusion is a hiding place.

**Step 4: Write it as a file.**

```yaml
id: appserver-unexpected-program
unit_of_analysis: process
select:
  event: execve
  ancestor_exe: /opt/shop/bin/appserver
exclude:
  - exe: /usr/bin/dash
  - exe: /opt/shop/bin/mkthumb
  - exe: /opt/shop/bin/certcheck
    sha256: "<recorded hash>"
group_alerts_by: [host]
tests:
  attack_replay: dec14_chain            # must fire
  benign_replay: uploads_14_days        # count matches
  mutations:
    - {change: "bash instead of curl", expect: fire}
    - {change: "tool saved as /tmp/mkthumb", expect: fire}
    - {change: "shell built-ins only", expect: no_fire}
rollout: shadow
```

The last mutation is the **residual evasion**: commands built into the shell start no new program.

**Step 5: State the false-positive bound.** After the exclusion there are 0 false alerts in $1200 \times 14 = 16{,}800$ uploads. That is not a zero rate. The rule of three gives an upper bound of about $3/16800 \approx 0.018\%$ per upload, or about 0.2 false alerts a day. It assumes independent uploads and representative traffic.

**Step 6: Let the root-cause fix tighten the rule.** Once `appserver` runs `mkthumb` directly, with no shell, remove the `dash` exclusion and rerun all tests. The built-ins evasion through this path then becomes visible, because `dash` itself would be unexpected.

#### Faded step 2: G3 becomes a data requirement

> [!question] Complete the requirement  
> "Ingest all cloud logs" was proposed. Replace it by filling the blanks:
>
| Field | Your entry |
| --- | --- |
| Question to answer | ______ |
| Events and scope | ______ |
| Fields required | ______ |
| Maximum delay | ______ |
| Test showing it is done | ______ |

> [!check]- Answer & Why
>
| Field | A defensible entry |
| --- | --- |
| Question to answer | Which objects did a given role session read, and when? |
| Events and scope | Object-read data events for the storage buckets holding sensitive data |
| Fields required | Event time, role session and issued key ID, source address, bucket, object name, error code |
| Maximum delay | 15 minutes (a chosen target; confirm the source can meet it) |
| Test showing it is done | Read a marked test object; the record arrives within the limit with every field present |
>
> A requirement starts from a question, so it limits what you collect and tells you how to notice failure. Collecting everything adds cost and schema drift without saying which field must exist. Turning this on now also does **not** recover the reads from 12-14.

#### Misconception repair

| Tempting belief | Why it fails | Replace with |
| --- | --- | --- |
| "Service is restored, so the incident is over." | Service was also up during the attack. Health and attacker absence are separate claims. | Close only when every exit criterion is met. |
| "Block the attacker's IP and file hash; the detection gap is closed." | Both can be changed cheaply. A quiet blocklist may only mean they were changed. | Keep indicators, and add a rule on required behavior with mutation tests. |
| "More logs will catch it next time." | Volume without needed fields, baselines and timely arrival adds noise. | A tested rule, or a data requirement tied to a question. |
| "If the attacker returns, kill the server at once." | You lose memory and live connections, and stolen cloud credentials keep working off the server. | Weigh harm in progress; typically isolate the network, capture evidence, then suspend, and cut off the credential source. |

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can a team see zero alerts for two weeks and still be unable to close? Give two distinct reasons, and say what evidence addresses each.

> [!check]- Answer & Why
>
> - **The watch may be blind.** A missing rule, a stopped source or a stalled pipeline produces the same zero as a clean system. Canaries test the path end to end, heartbeats expose silent sources, and pipeline lag shows whether the period has been fully processed.
> - **The watch may be looking in the wrong place or for too short a time.** A foothold missed by the inventory, or one that acts monthly, can stay quiet. Current-state listings and a window derived from known return intervals reduce this risk.
>
> Neither removes all uncertainty. Closing is a documented decision on evidence, not proof that no attacker exists.

> [!question] 2. Apply it to a new case  
> A deploy user's long-term access key leaked in a public build log. The attacker used it, created a second key, and edited a role's trust policy to let an outside account assume the role. The team deactivated the *leaked* key. Deployments work, and five days have been quiet. They propose closing with: (i) block the attacker's IP, (ii) remind engineers to be careful, (iii) collect all logs.
>
> **Part A.** Write two exit criteria they are missing.  
> **Part B.** Improve each of the three actions.  
> **Part C.** On day six, the outside account successfully assumes the role. What do you do, in what order?

> [!check]- Answer & Why  
> **Part A** (any two, each with evidence):
>
> - No attacker-created key remains: a current listing of all keys, with creation times compared against the incident window.
> - No outside party is trusted: a current listing of every role trust policy compared with the known-good version.
> - Sessions issued before the cutoff cannot act: revocation applied, and no successful call from them.
> - Re-entry watch on new keys, trust edits and outside role assumption, proven by a test event, over a stated window.
>
> Working deployments establish none of these.
>
> **Part B**
>
> - (i) Keep the block, and add a tested rule for a deploy user creating keys or editing trust policies outside the approved pipeline.
> - (ii) Ask why a secret could reach a public log. For example, require automatic secret scanning of build output, tested with a fake key, and replace long-term keys with temporary credentials.
> - (iii) State a question and derive the data requirement, or show that existing management events already answer it and write the rule instead.
>
> **Part C.** This is re-entry: reopen containment and record the decision.
>
> 1. Preserve the records showing the call and the session it issued.
> 2. Remove the outside account from the trust policy, so that no new session can be issued.
> 3. Revoke the role's sessions issued before now. The order matters: revoking first would let the attacker obtain a fresh session afterwards.
> 4. Trace what the session did, search for further footholds, update the inventory, and restart the window after eradication.
>
> Stopping a server would not help, because this access lives in the cloud account's permissions.

---

### Retention Anchors

**Core primitives**

- **Recovery exit criteria:** claim, evidence, proof of sight, window, owner.
- **Re-entry monitoring:** temporary watches on every foothold type, using both indicators and behavior.
- **Blameless post-incident review:** system causes, then owned actions with tests.

**Causal edges**

- Service restored → customers served, *not* attacker gone.
- Untested sensor → silence carries no information.
- Record present and usable → tested rule. Record absent, incomplete or late → data requirement.
- Root cause fixed → legitimate behavior narrows → the rule can often be tightened.

**Boundary conditions**

- A quiet window bounds risk weakly and never proves absence.
- A blind period restarts the window for what was unobserved.
- A re-entry sends you back to containment, with evidence capture and action order intact.
- Zero false alerts in a replay gives an upper bound, not a rate of zero.
