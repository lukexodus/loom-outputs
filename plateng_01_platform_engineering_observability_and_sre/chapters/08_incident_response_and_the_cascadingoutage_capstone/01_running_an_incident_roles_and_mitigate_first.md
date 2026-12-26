## Running an Incident: Roles and Mitigate First

### Advance Organizer

**Where you are.** This is the first unit of the chapter on incident response. An **incident** is a period when a service is failing its users badly enough that people must act now. The **on-call** engineers are the ones whose turn it is to respond.

**What you already have.**

- **Error-budget policy (ch05.it04):** the team agreed in advance what happens, and who decides, when the allowance of failed requests is being spent.
- **Automated rollback gates (ch07.it04):** a rollout stops and reverses itself when the new version breaks an agreed limit.

**The problem this solves.** Gates and alerts cannot handle everything. When a failure gets through, several capable people arrive with partial information and a strong urge to do something. This unit covers who does what, what to change first, and how everyone stays informed.

**Scope.** This unit is about reliability faults. Security hardening belongs to SecEng 04, and attacker timelines belong to SecEng 05.

> [!question] Entry Prediction  
> Checkout errors jump from near zero to 8%. A new version finished rolling out a few minutes earlier. Three skilled engineers each act within two minutes, without talking:
>
> - Ana restarts every checkout instance.
> - Ben raises the timeout on calls to the payment service from 1 s to 5 s.
> - Chi starts rolling back the new version.
>
> Predict two things. What might the error graph do? If it changes, will they know why?

> [!check]- Answer & Why  
> The errors can easily get **worse**, and nobody can reliably say which action did what.
>
> - Restarting everything removes serving capacity and empties each instance's in-memory cache, so the database receives a stampede.
> - A longer timeout keeps each slow request in flight longer. By Little's law, more time in the system means more work in flight and more memory used.
> - The rollback might have helped, but the restart interrupts it and the other two changes hide its effect.
>
> Each action may sound reasonable alone. The damage comes from making them **together**, with no one seeing the whole.

---

### Concrete-to-Abstract Model

#### The same failure, run two ways

**Without a coordinator**

| Time | What happens |
| --- | --- |
| 14:05 | Errors reach 8%. Three people start looking. |
| 14:06 | Ana restarts, Ben changes the timeout, Chi starts a rollback. |
| 14:09 | Errors are 30%. Each person suspects someone else's change. |
| 14:12 | A manager asks what is going on. All three stop to answer. |
| 14:20 | Ben undoes his change. Nobody knows the current state of the rollback. |

**With a coordinator**

| Time | What happens |
| --- | --- |
| 14:05 | Errors reach 8%. |
| 14:06 | Ana: "I am coordinating. Ben, you make changes. Chi, you write updates and the log." |
| 14:07 | Ben reports that the deploy marker shows the new version reached all instances just before the errors rose. It changed no database schema, so rolling back is safe. |
| 14:08 | Ana approves **one** change: roll back. Ben does it. Chi tells the manager. |
| 14:12 | Errors are 0.2% and falling. Why the new version failed is still unknown. |

The second team is not smarter. It has one place where decisions are made and one path by which production changes.

#### The three roles

| Role | Owns | Does **not** do |
| --- | --- | --- |
| **Incident commander** (IC): the coordinator | The overall picture, priorities, who does what, approval of changes | Hands-on debugging or typing commands |
| **Operations**: the person making changes | Carrying out approved changes and reporting results | Unannounced changes |
| **Communications** | Regular updates to people outside the response, and usually the log | Deciding what to change |

The pattern comes from the Incident Command System used by firefighting and other emergency services. Google's Site Reliability Engineering book describes a software version of it. Larger responses add more roles, such as someone who plans ahead.

In the scene below, the **incident commander** faces the other two. **Operations** is the only person at a production terminal. **Communications** keeps the **shared incident log**, and everyone can see the same **symptom graph**.

<!-- tapestry-visual:start id=ch08.it01.v1 -->
![Three engineers respond to an incident. A standing incident commander coordinates, a seated colleague makes changes at a terminal, another writes a status update, and a shared screen shows the incident log next to a rising graph.](Attachments/ch08_it01_v1.jpg)
*One coordinator, one path for changes, one voice outward, and one shared picture.*
<!-- tapestry-visual:end id=ch08.it01.v1 -->

#### How information and changes move

```mermaid
flowchart TD
    T["Telemetry: metrics, traces, events"] --> IC["Incident commander"]
    H["Helpers: investigate, read only"] -->|"findings"| IC
    T --> H
    IC -->|"approves one change"| O["Operations"]
    O -->|"only path for changes"| P["Production"]
    P --> T
    O -->|"action and result"| L["Live incident log"]
    IC -->|"decisions"| L
    L --> C["Communications"]
    C -->|"regular updates"| S["People outside the response"]
```

Extra people can help a great deal, as long as each gets a specific question from the IC and reports back without changing anything.

#### Mitigate first

A **mitigation** is an action that reduces harm to users now. A **fix** removes the underlying fault. The **root cause** is the deepest explanation of why the fault happened. A mitigation often needs much less knowledge than a fix: you can roll back a version without knowing which line in it is wrong.

A first mitigation should pass four checks.

```mermaid
flowchart TD
    A["Candidate action"] --> B{"Plausibly reduces user harm, given current evidence?"}
    B -->|"no"| X["Reject for now"]
    B -->|"yes"| C{"Can it be undone?"}
    C -->|"no"| X
    C -->|"yes"| D{"Damage limited if the guess is wrong?"}
    D -->|"no"| X
    D -->|"yes"| E{"Will telemetry show its effect soon?"}
    E -->|"no"| X
    E -->|"yes"| F["State expected result and back-out, then do this one change"]
```

#### The live incident log

The **live incident log** is one shared, timestamped record written *while* the incident is happening. A header holds the current status, user impact and who has each role. Below it, each entry is one of four kinds:

- **SAW:** an observation, with where it came from.
- **DECIDED:** what will be done, the expected result and the back-out.
- **DID:** what was changed, by whom.
- **RESULT:** what the telemetry showed afterward.

With it, a late arrival can catch up without interrupting anyone, and a temporary change is less likely to be forgotten.

#### The invariant

> **One coordinator holds the picture, changes go through one path one at a time, and every change is written down with its expected effect.**

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a retry storm

An alert pages the on-call engineer: checkout's success ratio has fallen to 88%. The target is 99.9% over 30 days.

**Step 1: Declare the incident and assign roles.** Dee takes IC, Eli takes operations, Fay takes communications and the log.  
*Why first:* roles assigned after people start acting arrive too late to prevent colliding changes.

**Step 2: Size the urgency.**

$$
\text{burn rate}=\frac{0.12}{0.001}=120 \qquad \text{time to exhaustion}=\frac{720\text{ h}}{120}=6\text{ h}
$$

*Why:* even a completely unspent budget would be gone this afternoon. Waiting is expensive.

**Step 3: Collect partial evidence, quickly.**

| Observation | Value |
| --- | --- |
| User requests to checkout | 200/s, unchanged |
| Calls arriving at the inventory service | 560/s |
| Checkout retry setting | up to 2 retries, so 3 attempts |
| Inventory database connection pool (the fixed set of connections requests take turns using) | all in use, requests waiting |
| Inventory CPU | 35% |
| Healthy inventory capacity, from a load test | about 300/s |
| Deploys or configuration changes in the last day | none |

Amplification is $560/200=2.8$. Inventory receives far more than it can complete, mostly because of retries. Low CPU does not mean it is fine, since work is piling up waiting for connections.

*Why stop here:* what first made inventory slow is unknown. The evidence is already enough to compare actions.

**Step 4: Screen the candidates.**

| Candidate | Verdict | Reason |
| --- | --- | --- |
| Restart inventory | Reject | Removes capacity while retries keep arriving |
| Add inventory instances | Reject for now | The waiting is at the database, and more instances may open more connections to it |
| Roll back | Not available | Nothing was deployed |
| Turn retries off with the existing flag | **Choose** | Cuts load, can be switched back, and the effect shows within minutes |

*Trade-off:* some requests that a retry would have rescued will now fail. That is acceptable if the total number of failures falls sharply.

**Step 5: Write the decision, then make one change.** The expected result comes *before* the action, so that "it worked" means something definite.

**Step 6: Observe and record.**

| Time | Who | Log entry |
| --- | --- | --- |
| 10:04 | Dee | SAW: success 88%, inventory calls 560/s against 200/s from users |
| 10:06 | Dee | DECIDED: turn checkout retries off. Expect calls near 200/s within 1 min and errors falling within 3 min. If not, turn retries back on. |
| 10:07 | Eli | DID: retry flag off |
| 10:10 | Eli | RESULT: calls 205/s, success 99.6% |
| 10:11 | Fay | Update sent: most checkouts working, cause under investigation, next update 10:30 |

The status is **mitigated, not resolved**. The burn rate is now $0.004/0.001=4$, still above 1, the original slowness is unexplained, and retries are still off.

#### Connecting to automated rollback

A rollback gate is a mitigation decided *in advance*: the limit, the action and the back-out are settled while everyone is calm. Running an incident applies the same discipline by hand to whatever the gates did not catch.

#### Faded practice: a memory loop

Steps 1 to 3 are done for you.

- **Roles:** Gia is IC, Hal is operations, Ira handles communications and the log.
- **Urgency:** success is 93% against a 99.5% target, so burn rate is $0.07/0.005=14$. A full 30-day budget would last about 51 hours.
- **Evidence:** version 58 of a recommendations service reached all instances at 16:00. Each canary step was watched for 10 minutes. Instance memory climbs steadily and hits its limit after about 20 minutes, causing out-of-memory kills and restarts. Version 58 only *added* an optional database column, which version 57 ignores.

> [!question] Faded Step: choose and record  
> Pick the first mitigation: (a) double the memory limit, (b) roll back to version 57, or (c) find the leaking code first. Then write the DECIDED entry, including the expected result and back-out. Also say why the automated gate did not stop this.

> [!check]- Answer & Why  
> **Choose (b).** The added column does not stop version 57 from running, so this is still inside the rollback safety window.
>
> - (a) may only delay each kill if memory keeps climbing.
> - (c) is needed for the fix, but users keep failing while you search.
>
> A good entry: *"DECIDED: roll back to v57 by rolling replacement with readiness gating. Expect success to recover as v58 instances are replaced, and memory on v57 to stay flat for more than 20 minutes. If v57 memory also climbs, stop and reassess."*
>
> The observation time matters. A 5-minute look cannot show that a 20-minute problem has gone.
>
> **The gate** watched each step for only 10 minutes, shorter than the time the failure needs to appear. It judged correctly on the data it had.

#### Misconception 1: "Find the root cause before changing anything"

At burn rate 120, the whole monthly budget lasts 360 minutes.

| Approach | Minutes of harm | Budget spent |
| --- | --- | --- |
| Investigate fully, then act | 40 | about 11% |
| Mitigate, then investigate | 5 | about 1.4% |

These durations are illustrative, but the relationship holds: **while users are failing, every minute of explanation-seeking has a price.**

"Mitigate first" does not mean "act blindly". You need enough evidence to show that an action is plausibly helpful and safe. A rollback after old data has been removed, or a mass restart during a stampede, fails that test. If no candidate passes, keep investigating, and consider a smaller trial such as changing only one instance.

#### Misconception 2: "Everyone should investigate and change things at once"

Parallel **reading** can speed things up. Uncoordinated **changing** causes three problems:

- **Effects blur:** two changes and one graph movement do not tell you which change caused it.
- **Changes collide:** one person's restart can interrupt another's rollback.
- **State is lost:** nobody knows what production currently looks like.

A small team may give one person several roles. A lone responder is both IC and operations, and should still write each decision down before acting. When the IC role passes to someone else, say so explicitly, have the new person confirm, and log it.

---

### Exit Check (Production & Transfer)

> [!question] Part 1: Explain the cause  
> A colleague says, "Our engineers are all experts, so a coordinator just adds delay." Explain, using cause and effect, why this is wrong.

> [!check]- Answer & Why  
> Expertise improves each person's *individual* judgment, but it does not tell anyone what the others are changing. Unshared changes interact, which can add new failures and makes the graph impossible to interpret. Each misread result then drives another change. A coordinator adds a short approval step and in return keeps cause and effect readable. The IC also absorbs questions and priority calls, so the operator is not interrupted.

> [!question] Part 2: A new situation  
> A product page service receives 1,000 requests/s. Normally 90% are answered from a shared cache, so the database gets 100 queries/s. A healthy database can complete 400 queries/s.
>
> At 09:14 the cache hit rate drops to nearly zero, for an unknown reason. Queries now time out, the database completes only about 150 useful queries/s, and the success ratio is 15%. There has been no deploy in three days. A tested admission control setting can limit how many requests are let in.
>
> Two engineers are already typing: one to restart all page instances, one to lengthen the query timeout. You are IC. Say what you tell them, choose the first mitigation with a number, and write the log entry.

> [!check]- Answer & Why  
> **Tell them to stop before running either command**, then assign one person to operations and another to updates and the log. The other can investigate why the cache emptied, without changing anything.
>
> **Mitigation: admit about 300 requests/s and reject the rest cheaply**, signalling callers not to retry immediately.
>
> - With almost no cache hits, 300 admitted requests mean about 300 queries/s, below the 400 capacity.
> - Successful requests should rise from about 150/s to about 300/s.
> - Completed queries refill the cache. As the hit rate rises, admit more. At 50% hits, 600 admitted requests produce only 300 queries/s.
>
> **Log entry:** *"DECIDED: admit 300/s. Expect database waiting to fall, successes near 300/s within 2 min, and cache hit rate to climb. If successes do not beat 150/s, remove the limit and reassess."*
>
> **Why not the others:** restarting page instances does not refill the shared cache and removes serving capacity. A longer timeout keeps more work in flight against a database that is already overloaded.
>
> Rejecting 70% of requests still spends error budget. It is chosen because 30% succeeding is better than 15%, and it gives the system a way to recover. The unknown reason for the cache drop does not block this step.

---

### Retention Anchors

**Core primitives**

- **Incident commander:** holds the picture, assigns work and approves changes.
- **Operations:** the one path by which production changes.
- **Communications:** keeps people outside the response informed.
- **Mitigation:** reduces harm now. It is not necessarily a fix.
- **Live incident log:** SAW, DECIDED, DID, RESULT.

**Causal edges**

- Uncoordinated changes → blurred and colliding effects → more guessing → longer harm.
- Higher burn rate → each minute of delay costs more budget.
- Expected result written first → a clear basis for keeping or undoing a change.

**Boundary conditions**

- Mitigate first **only with actions that are safe enough**: helpful on current evidence, reversible, limited if wrong and observable.
- Rollback is not automatically safe. Check the safety window.
- Watch for at least as long as the failure takes to appear.
- Mitigated does not mean resolved. Temporary changes stay in the log until removed.
