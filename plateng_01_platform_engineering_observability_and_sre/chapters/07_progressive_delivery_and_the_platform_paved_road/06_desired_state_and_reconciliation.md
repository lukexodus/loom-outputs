## Desired State and Reconciliation

### Advance Organizer

This chapter is about changing a running service without breaking it. You have seen rolling updates, canaries, per-version metrics and abort conditions. This unit explains **what keeps a system in the shape you asked for**, and why that same machinery can spread a mistake.

**Refresher (ch07.it01):** a rolling update replaces instances a few at a time, sends traffic to a new one only after its readiness check passes, and lets an old one finish its in-flight requests before it stops.

Three new ideas:

| New idea | Plain meaning |
| --- | --- |
| **Declarative configuration** | You write down *what should be true*, not the steps to get there. |
| **Reconciliation loop** | A program repeatedly compares what should be true with what is true, and acts on the difference. |
| **Configuration change as a deployment** | Changing a setting changes production behaviour, so it gets the same safeguards as changing code. |

> [!question] Entry Prediction  
> A checkout service runs 4 instances. A file says each should wait `30` ms for the payment service. It should say `300`. Calls are failing. The engineer on duty logs into one instance and sets it to `300` by hand. A program checks every 60 seconds that instances match the file.
>
> What happens to that instance over the next few minutes?

> [!check]- Answer & Why  
> It recovers briefly, then **breaks again**. At its next check the program sees `300` where the file says `30`, and writes `30` back. The program cannot know that the hand edit was the fix and the file was the mistake. It treats the file as the truth.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the failure trace

Payment normally answers with p50 = 45 ms and p99 = 180 ms. Checkout receives 200 requests per second and makes up to 3 attempts per request. Its success target is 99.9%.

```text
14:00:00 src=config     event=declared  key=payment_timeout_ms old=300 new=30 version=42
14:00:11 src=checkout   event=loaded    instances=4/4 version=42
14:00:30 src=metrics    error_ratio=0.51 payment_attempts_per_s=488   (before: 0.0004 and 200)
14:03:00 src=operator   event=live_edit instance=checkout-2 value=300
14:03:20 src=metrics    instance=checkout-2 error_ratio=0.0004
14:04:00 src=reconciler event=correct   instance=checkout-2 actual=300 desired=30
14:04:20 src=metrics    instance=checkout-2 error_ratio=0.51
14:05:00 src=checkout-3 event=process_exit
14:05:05 src=reconciler event=start     instance=checkout-5 actual_count=3 desired_count=4
14:05:20 src=checkout-5 event=loaded    version=42
14:07:00 src=config     event=declared  key=payment_timeout_ms old=30 new=300 version=43
14:07:15 src=checkout   event=loaded    instances=4/4 version=43
14:07:40 src=metrics    error_ratio=0.0004
```

Read the trace in four moves:

1. **Bad value.** A 30 ms timeout is below payment's median, so most attempts time out. Retries raise the load on payment about 2.4 times.
2. **Manual change.** The hand edit works, then is undone.
3. **Crash.** The replacement is healthy as a process but loads the same bad value.
4. **Real fix.** Changing the written value fixes every instance, and the fix stays.

The recovery is clean here because payment had spare capacity. If the extra attempts had overloaded it, restoring the timeout might not have been enough: you would also have to break the retry loop.

#### Representational: the loop

The written file is called the **declaration**. It states the desired state:

```yaml
version: 42
checkout:
  code_version: v12
  instances: 4
  memory_limit_mib: 512
  payment_timeout_ms: 30     # the mistake
```

The program that enforces it is the **reconciler**.

```mermaid
flowchart TD
    E["Person or pipeline edits the declaration"] --> D["Desired state: versioned declaration"]
    D --> C{"Compare"}
    A["Actual state: what is running now"] -->|observe| C
    C -->|"they differ"| F["Act: start, stop, replace or set"]
    F --> A
    C -->|"they match"| W["Wait, then check again"]
    W --> C
    H["Hand edit or crash"] -.->|"changes only actual state"| A
```

A thermostat is a small version of this. You set a temperature, and it keeps measuring the room and correcting toward that number.

<!-- tapestry-visual:start id=ch07.it06.v1 -->
![Left, a heater compensates for an open window. Right, a heater overheats a room because the thermostat is set too high.](Attachments/ch07_it06_v1.jpg)
*The loop corrects disturbances to the room, not mistakes in the setting.*
<!-- tapestry-visual:end id=ch07.it06.v1 -->

The mapping is: setting → declaration, thermometer → observation, heater → corrective action. The analogy breaks in one place. A thermostat controls one number, while a reconciler handles many fields and takes discrete actions such as replacing an instance.

#### Abstract: the invariant rule

```text
while true:
    desired = read_declaration()
    actual  = observe_system()
    for field in desired:
        if actual[field] != desired[field]:
            correct(field, desired[field])
    wait(interval)
```

**Rule:** a reconciler moves actual state toward desired state. It never asks whether the desired state is *good*.

### First-Principles Mechanism & Misconceptions

#### Why declare instead of command?

| Instruction | Run once on 4 instances | Run again |
| --- | --- | --- |
| Command: "start 2 more" | 6 | 8 |
| Declaration: "instances = 6" | 6 | 6 |

A command's result depends on where you started. A declaration names the end point, so applying it again is harmless (it is idempotent).

The loop also compares **current states**. It does not depend on having seen every event. If the reconciler was offline when an instance crashed, it still sees "3, but should be 4" when it returns.

#### Where the loop stops helping

- It corrects only fields that are declared **and** that it can observe.
- If the reconciler stops, running instances keep running, but nothing gets corrected.
- If two programs write the same field, they keep overwriting each other. Give each field one named owner.
- It can replace a crashing instance forever without fixing why it crashes. Waiting longer between restarts (backoff) only slows the loop.

#### How a value reaches instances

This decides how fast a mistake spreads.

| Delivery path | When it takes effect | Does a readiness gate limit the spread? | What a crash does |
| --- | --- | --- | --- |
| Set in the instance's startup template | Rolling replacement | Yes, for failures readiness can detect | Replacement gets the declared value |
| Re-read live from a shared store | All instances within seconds | No, nothing is replaced | Replacement gets the declared value |
| Read only at startup from a shared store, template unchanged | At the next restart | No | One instance gets the new value while others keep the old |

The third path is a delayed hazard. A change can look harmless on Friday and take effect when something restarts on Sunday.

#### Misconception: "Configuration changes are safer than code changes"

> [!question] Predict  
> Which is riskier: a one-line timeout change pushed live to all instances, or a 500-line code change sent through your canary process?

> [!check]- Answer & Why  
> Usually the **one-line change**. Risk depends on what the change can do, how many instances get it at once, and what can stop it. The number of lines says little about any of these. The timeout change reached 100% of traffic in seconds with no comparison and no abort condition.

**Refute.** A config value can select code paths that have never run, change load on a dependency, or make a program crash. A real example is Cloudflare's outage of 18 November 2025. A generated configuration file doubled in size, was propagated to all the machines in the network, and the software had a limit below the new size, so it failed. The file was not a code release, and nobody had to type the bad content by hand. [blog.cloudflare.com](https://blog.cloudflare.com/18-november-2025-outage/)

**Repair.** Treat a configuration change as a deployment:

1. **Version it**, so every log, metric and trace can say which config an instance runs.
2. **Validate it** before release (type and allowed range).
3. **Canary it** on a small share, against a concurrent baseline.
4. **Judge it** with per-config-version metrics, a minimum traffic count and an abort condition written in advance.
5. **Promote in steps**, halt if telemetry is missing, and put a deploy marker on the graphs.

Who is *allowed* to edit the declaration is a security question, covered in SecEng 04. This unit is about whether a permitted change is reliable.

#### Worked example: shortening the timeout safely

The team wants to lower the timeout from 300 ms to 100 ms, so stuck calls release resources sooner.

| Step | What you do | Why |
| --- | --- | --- |
| 1. Validate | Require 50 to 2000 ms. `100` passes. | A range check catches `30`, but cannot know that `100` is below payment's p99 of 180 ms. |
| 2. Declare a canary | 3 instances on config 43, 1 on config 44 (25% of traffic, 50 requests/s). | The canary must be **in the declaration**. A hand edit would be undone. |
| 3. Set the rule first | After at least 1,000 requests, abort if canary burn rate exceeds 2 or attempts per request exceed 1.05. | Retries can hide failures from users while adding load, so watch both. |
| 4. Observe 5 minutes | Canary: error ratio 0.004, attempts per request 1.14. Baseline: 0.0004 and 1.00. | Both groups saw the same traffic over the same period. |
| 5. Decide | Budget fraction is 1 − 0.999 = 0.001, so canary burn rate is 0.004 / 0.001 = **4**. Abort. | Both limits are exceeded. |
| 6. Act | Declare config 43 for all 4 instances. | Fix the desired state, and the reconciler carries it out. |

Compare the original mistake. All-at-once exposure for about 7 minutes failed roughly 40,000 requests. A one-instance canary stopped after 60 seconds would have failed about $50 \times 60 \times 0.51 = 1{,}530$.

#### Faded example: lowering a memory limit

The declared memory limit drops from 512 MiB to 256 MiB. It is part of the startup template. Instances start at 150 MiB, pass readiness in 10 seconds, and reach 400 MiB under normal load, crossing 256 MiB after about 90 seconds of traffic.

**Step 1 (done for you).** The template changed, so the reconciler starts a rolling replacement. Each new instance passes readiness after 10 seconds, so all 4 are replaced in about 40 seconds.

> [!question] Step 2: your turn  
> What happens from about 100 seconds onward, and what does the reconciler do?

> [!check]- Answer & Why  
> The new instances hit the limit and are killed for running out of memory, starting with the first one replaced. The reconciler (or its restart mechanism) starts them again with the **same declared limit**, so they die again: a crash-restart loop. As instances drop out, survivors take more traffic and may fill memory sooner.

> [!question] Step 3: your turn  
> Why did the readiness gate not stop this, and what would you add?

> [!check]- Answer & Why  
> Readiness was checked at 10 seconds, but the failure appears at about 100. The gate only sees what is true when it looks. Canary one instance for well over 90 seconds under real traffic, watch its memory use and kill count by config version, and abort on any out-of-memory kill before promoting.

### Contrasting Cases

| Situation | What the reconciler does | Good outcome? | Lesson |
| --- | --- | --- | --- |
| One instance dies from a one-time fault | Starts a replacement | Yes | It repairs the difference without a person. |
| Traffic spikes and you hand-start 4 extra instances; declaration still says 4 | Drains and stops 4 instances | No | Lasting changes belong in the declaration. |
| Every instance dies from a bad config value | Keeps replacing them with the same value | No | Restarting cannot fix what is declared. |
| **Non-example:** a script starts 4 instances once and exits | Nothing, ever | — | No repeated comparison, so no reconciliation. |

The last row matters. A file full of settings is not enough by itself. Something must keep comparing it with reality.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State the reconciliation loop in one sentence, then explain why a hand edit does not last.

> [!check]- Answer & Why  
> Repeatedly observe actual state, compare it with declared state, and act to remove the difference. A hand edit changes only actual state, so it appears to the loop as a difference to remove.

> [!question] 2. Discrimination  
> Which of these involves reconciliation?  
> (a) A deploy script adds 2 instances and exits.  
> (b) A program checks every 30 seconds that 6 instances exist, starting or stopping them as needed.  
> (c) A written procedure tells the engineer to restart the service if it looks slow.

> [!check]- Answer & Why  
> Only **(b)**. It has a declared target (6), repeated observation and corrective action. (a) is a one-time command. (c) is a set of steps that runs only if a person notices.

> [!question] 3. Novel transfer  
> A declaration for 5 queue workers is changed to `queue_name: order`. The real queue is `orders`. The `order` queue exists and is empty. Predict what the reconciler, the health checks, the error ratio and the queue metrics show. Which signal exposes the fault?

> [!check]- Answer & Why  
> The reconciler reports a match, because workers run the declared name. Liveness and readiness can pass, and the error ratio stays low because nothing is being processed. On `orders`, **queue depth and oldest-message age** keep rising. This is a silent failure: matching the declaration does not mean doing the job.

> [!question] 4. Novel transfer  
> Desired count is 5. The reconciler stops at 10:00. At 10:05 one instance crashes. At 10:08 someone hand-starts 2 instances. The reconciler returns at 10:15. What does it do?

> [!check]- Answer & Why  
> It stops **one** instance. Actual count is 5 − 1 + 2 = 6 and desired is 5. It does not replay the crash or the hand edit. It compares only the current states.

> [!question] 5. Spiral link  
> A declaration moves from code v12 to v13 on 4 instances, allowing at most 1 unavailable and no extra instances. The v13 instance stays alive but never passes readiness. What is running 20 minutes later?

> [!check]- Answer & Why  
> Three v12 instances serve traffic. One v13 instance is alive and receives none. The rolling update is stalled: readiness failure stops traffic but does not restart the process, and the availability limit blocks further replacement. Desired and actual still differ, so someone must correct the version or the declaration. Check that 3 instances can carry the load.

### Retention Anchors

**Primitives**

- **Declaration:** the written desired state.
- **Reconciler:** observe, compare, act, repeat.
- **Config version:** the label that lets telemetry compare old and new settings.

**Causal edges**

- Hand edit → differs from declaration → overwritten.
- Crash → count differs → replacement with the declared values.
- Bad declared value → faithfully applied → restarts do not help.
- Live-read value → reaches everyone without replacement → readiness gating cannot limit it.
- Config canary + per-version metrics + abort rule → smaller exposure.

**Refuted**

- "It's only config, so it's safe." Judge a change by what it can affect, how fast it spreads and what can stop it.
- "The reconciler says everything matches, so the service works." Matching is not the same as meeting the SLO.
