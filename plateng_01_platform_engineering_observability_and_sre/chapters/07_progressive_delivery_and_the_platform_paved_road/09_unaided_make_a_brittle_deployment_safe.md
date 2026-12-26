## Unaided: Make a Brittle Deployment Safe

### Advance Organizer

**Where you are:** this is the last unit of Progressive Delivery and the Platform Paved Road. In the previous unit you built a canary controller: a program that shifts traffic to a new version in steps, compares it with the old version, and rolls back when the new one is bad.

**The problem now:** nobody hands you the strategy. You get a brittle **pipeline** (the automated steps that turn merged code into a running service) and several different kinds of change. You must decide how each one can ship safely, then show that a bad build reverts with nobody touching anything.

**Two new ideas:**

- **Rollout risk analysis:** asking, before shipping, how a change could hurt and whether you can see it and undo it.
- **Strategy selection:** choosing the rollout method from those answers.

This unit covers faulty changes, not hostile ones. Security hardening and attacker timelines belong to SecEng 04 and 05.

> [!question] Entry Prediction  
> Your controller has reverted three bad builds. Release `v42` renames a database column with a **migration** (a script that changes a table's structure) that runs when `v42` starts. It ships as a canary with 5% of traffic. The old version still uses the old column name.
>
> What happens? Commit to one answer.
>
> - A. The controller rolls back and only 5% of requests were affected.
> - B. The controller rolls back and the old version keeps failing.
> - C. The controller promotes `v42`.
> - D. B or C, depending on what the abort rule compares.

> [!check]- Answer & Why  
> **D.** The rename changes a table that *both* versions use, so the old version (95% of traffic) starts failing. A rule that only asks "is the new version bad?" sees a healthy canary and promotes it. A rule with an absolute check on total errors may roll back, but that sends everyone to the old code, which cannot read the renamed column. Answer A assumes the damage stays inside the canary, and it does not.

---

### Concrete-to-Abstract Model

#### The failure trace

```text
14:00:00  deploy v42 as canary, 5% of traffic
14:00:01  v42 startup migration: RENAME COLUMN addr TO shipping_address
14:00:02  v41  POST /orders  500  column "addr" does not exist
14:01:00  controller: v42 bad ratio 0.1%   v41 bad ratio 100%
14:01:00  controller: v42 is within limits -> PASS
```

```mermaid
flowchart LR
  U["Customer requests"] --> R["Router"]
  R -- "95 percent" --> O["v41: reads addr"]
  R -- "5 percent" --> N["v42: reads shipping_address"]
  O --> DB[("orders table")]
  N --> DB
  N -. "renames column at startup" .-> DB
```

The router limits which **requests** reach new code. It does not limit what new code does to **shared things**.

#### Rollout risk analysis: four questions per change

| Question | What you are really asking |
| --- | --- |
| **Share** | What do old and new both touch: a table, queue, cache or downstream service? |
| **Reach** | If this is broken, who gets hurt before it stops? |
| **Signal** | Which measurement, split by version, would show the breakage? How long until it has enough events? |
| **Reverse** | What exact action undoes it, and what gets left behind? |

Ask **Share** first, because a "yes" can make your Reach estimate wrong.

When damage stays inside the new version, you can estimate it:

$$
\text{bad requests} \approx \text{request rate} \times \text{new share} \times \text{bad fraction} \times \text{seconds until reverted}
$$

#### Strategy selection

These are the tools from Blue-Green, Canary and Feature Flags, compared by what the four questions care about.

| Strategy | Way back | Reach if bad | Needs | Typical fit |
| --- | --- | --- | --- | --- |
| Rolling replacement | Roll the old build back in (slow) | Grows as instances are replaced | Old and new can coexist | Low-risk, compatible changes |
| Blue-green | Switch traffic back (fast) | All traffic after the switch | A second full set of instances | Too little traffic to judge a small slice |
| Canary | Set new share to 0 (fast) | The canary share | Coexistence, enough traffic, per-version metrics | Code and configuration changes on busy services |
| Feature flag | Turn the flag off (fast) | Whoever has the flag on | Both code paths present | New behaviour |

These combine. One release often needs two or three of them.

```mermaid
flowchart TD
  A["One release"] --> B["Split into separate changes"]
  B --> C{"Alters something old and new both touch?"}
  C -- "yes" --> D["Make it compatible first: expand, backfill, contract"]
  C -- "no" --> F{"Can a small share give a verdict in time?"}
  D --> F
  F -- "yes" --> G["Canary with automated abort"]
  F -- "no" --> H["Blue-green: test idle side, switch, auto switch-back"]
  G --> I{"Behaviour needs its own off switch?"}
  H --> I
  I -- "yes" --> J["Flag: deploy first, release later"]
  I -- "no" --> K["Ship"]
  J --> K
```

**Invariant:** a rollout may move forward only while there is a **working way back**, a **signal that arrives in time**, and a **program that acts on it**.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the `checkout` service

**Given.** 200 requests/s. SLO: 99.9% good over 30 days, where good means "succeeds within 800 ms". That is 518,400,000 requests and an error budget of 518,400 bad ones.

**Today's pipeline:** merge, run migration, replace all instances at once, call it healthy if the process is running, a person watches a dashboard, and a person redeploys the old build if needed.

**The release:** adds discount codes, using a new column `orders.discount_code` and new code.

**Step 1: split the release.** The column and the code have different ways back, so they ship separately.

**Step 2: analyse each change.**

|  | Add column | New code |
| --- | --- | --- |
| Share | The table | The table and the new column's values |
| Reach | Every version | Requests sent to the new build |
| Signal | Old version's errors after the migration | Bad ratio per version |
| Reverse | Leave the unused column in place | Set new share to 0 |

**Step 3: select.**

- The column is an **expand** step: optional, added first, on its own. *Why:* old code keeps working, assuming its queries name their columns.
- The code is a **canary**. *Why:* there is plenty of traffic, and old and new can coexist.
- The discount behaviour sits behind a **flag**, off at first. *Why:* you can prove the build is healthy before releasing the feature. Turning the flag on later is also a change, so ramp it with the same checks, split by flag value.

**Step 4: fix the mechanics.**

- New instances get traffic only after passing readiness. *Why:* "process is running" does not mean "can serve".
- Old instances drain their open connections before stopping.
- Keep the old pool at full size during the rollout. *Why:* a rollback into a shrunken pool can overload it.
- Count results at the router, labelled by version. *Why:* a crashed instance cannot report its own failures.

**Step 5: set the numbers.**

- A 5% share is 10 requests/s, or 600 per 60-second window. That clears a minimum of 500 events.
- Abort at burn rate 14.4, a bad ratio of $14.4 \times 0.001 = 1.44\%$.
- Require the new version to also be more than twice as bad as the old one. *Why:* if both are failing, the build may not be the reason. The factor of two is a design choice.

**Step 6: write the controller and rehearse it.** This runs against a fake router and fake metrics.

```python
RATE, WINDOW = 200, 60        # requests per second, seconds per check
SLO = 0.999
LIMIT = 14.4 * (1 - SLO)      # bad ratio 0.0144
MIN_EVENTS = 500
STEPS = [5, 25, 50]           # percent on new version, then 100
PASSES_NEEDED, MAX_STUCK = 5, 3

def verdict(new, old):
    if new is None or new["total"] < MIN_EVENTS:
        return "NO_DATA"
    new_ratio = new["bad"] / new["total"]
    old_ratio = old["bad"] / old["total"]
    if new_ratio <= LIMIT:
        return "PASS"
    if new_ratio > 2 * old_ratio:
        return "ROLLBACK"     # bad, and clearly worse than old
    return "HOLD"             # both bad: do not promote

def rollout(router, metrics):
    for share in STEPS:
        router.set_share(share)
        passes = stuck = 0
        while passes < PASSES_NEEDED:
            result = verdict(*metrics.next_window())
            print(f"check at {share}%: {result}")
            if result == "PASS":
                passes, stuck = passes + 1, 0
            else:
                stuck += 1
            if result == "ROLLBACK" or stuck == MAX_STUCK:
                router.set_share(0)
                return f"ROLLED_BACK after {result}"
    router.set_share(100)
    return "PROMOTED"

class FakeRouter:
    share = 0
    def set_share(self, percent):
        self.share = percent
        print(f"router: new version gets {percent}%")

class FakeMetrics:
    def __init__(self, router, new_bad):
        self.router, self.new_bad = router, new_bad
    def next_window(self):    # a real one waits WINDOW seconds, then queries
        total = RATE * WINDOW
        n = total * self.router.share // 100
        old = {"total": total - n, "bad": round((total - n) * 0.001)}
        if self.new_bad is None:          # no data for new version
            return None, old
        return {"total": n, "bad": round(n * self.new_bad)}, old

for name, new_bad in [("broken", 0.30), ("good", 0.001), ("no data", None)]:
    print("---", name)
    router = FakeRouter()
    print(rollout(router, FakeMetrics(router, new_bad)))
```

The broken build should print:

```text
--- broken
router: new version gets 5%
check at 5%: ROLLBACK
router: new version gets 0%
ROLLED_BACK after ROLLBACK
```

The good build should pass five checks at each step and end `PROMOTED`. The no-data build should report `NO_DATA` three times and roll back. All three matter: a controller that reverts *everything* would also pass the broken-build test.

**Step 7: rehearse live.** The fake world proves the decision logic only. To prove the wiring, ship a deliberately broken build under real or generated load and touch nothing. Then query the router's records to confirm the new version's share returned to 0.

**Step 8: compare the damage** for a build that is bad on 30% of requests.

- New pipeline: $10 \times 0.30 \times 70 = 210$ bad requests (one window plus an assumed 10 s to switch), about 0.04% of the budget.
- Old pipeline, assuming 15 minutes to notice and redeploy: $200 \times 0.30 \times 900 = 54{,}000$, about 10.4% of the budget.

#### Faded step: a message format change

`checkout` puts "order placed" messages on a queue, and an `email` worker consumes them. The field `total` (such as `12.50`) must become `total_cents` (such as `1250`).

|  | Your analysis starts here |
| --- | --- |
| Share | The queue, which holds messages written by either producer version |
| Reach | Every message a consumer cannot read |
| Signal | Failed messages per consumer version, and oldest-message age |
| Reverse | *You decide* |

> [!question] Complete the plan
>
> 1. In what order do producers and consumers change?
> 2. There is no router in front of a queue consumer. How do you canary it?
> 3. Producers have started sending `total_cents` and something looks wrong. What can you safely reverse?
> 4. When can you delete the code that reads `total`?

> [!check]- Answer & Why
>
> 1. **Consumers first**, with code that reads both formats. Then producers send the new format, behind a flag ramped in steps. *Why:* no message should exist before someone can read it.
> 2. Replace a **fraction of consumer instances**, for example 1 of 20. If each pulls at a similar rate, that is about 5% of messages. *Why:* instance count sets the share when consumers pull work.
> 3. **Turn the producer flag off, and keep the dual-reading consumers.** *Why:* new-format messages are still queued, so rolling consumers back to the old build would break them. Reversing the producer does not erase what it already sent.
> 4. Only after the producer change is final (you will not switch back) **and** no old-format message remains, including ones waiting for retry or set aside after failing.

#### Misconception repair: "one rollout strategy suits every kind of change"

It is tempting to think this, because a canary catches many bad builds. But each strategy relies on assumptions that a change can break.

| Change | Why a standard canary fails | Better choice |
| --- | --- | --- |
| Column rename | Damage lands on the shared table | Expand, backfill, contract |
| Service at 2 requests/s | 5% is 0.1/s, so 500 events take 5,000 s, about 83 minutes per check | Blue-green with test requests, or a larger share and longer window |
| Memory leak that causes out-of-memory kills after hours | Every short step passes before the failure appears | Long hold at small share, watching memory per version |
| One risky new behaviour in an otherwise needed build | Rollback removes the whole build | Flag |

Blue-green is not a universal answer either. It exposes all traffic at the switch, and both sides usually share the same database. A flag cannot save a build that crashes at startup.

**Replace "which strategy do we use?" with "what does *this change* break, and what undoes it?"**

---

### Exit Check (Production & Transfer)

Work unaided. Write your answers before opening the block.

> [!question] Part A: explain the cause  
> Why does a canary limit the damage from a code bug but not from a destructive migration?

> [!question] Part B: redesign an unseen pipeline  
> **Service:** `seat-booking`, 50 requests/s. SLO: 99.5% good over 30 days, where good means "succeeds within 1 s".
>
> **Today:** on merge, a script drops column `seat` and adds `seat_id`. All instances stop, then new ones start. "Healthy" means the process is running. An engineer watches, then rebuilds the old commit if needed (assume 25 minutes in total).
>
> **The same release** also changes the format of cached seat maps (30-second expiry). Old and new would use the same cache keys. The database itself rejects double bookings, and queries name their columns.
>
> **Produce:**
>
> 1. A risk analysis and strategy for each change.
> 2. An ordered migration plan, stating what you can roll back to at each step.
> 3. New controller settings, with reasons.
> 4. A demonstration that a bad build reverts with no human action.
> 5. Damage estimates, before and after, for a build that is bad on 50% of requests.

> [!check]- Answer & Why  
> **Part A.** A canary limits which requests run new code. A bug inside that code affects only those requests, and removing the traffic removes the bug's effect. A destructive migration changes state that every version uses, so it reaches past the traffic split, and moving traffic back does not restore the state.
>
> **1. Analysis and strategy**
>
|  | Column replacement | Cache format |
| --- | --- | --- |
| Share | Table | Cache entries |
| Reach | All versions | Old version too, if it reads a new entry |
| Signal | Bad ratio per version, plus backfill row counts | Bad ratio per version, latency, database load |
| Reverse | Only while `seat` still exists and is filled | Set share to 0 |
| Strategy | Expand, backfill, contract, with a canary for each code release | Version the cache key, then canary |
>
> A separate key such as `seatmap:v2:<show>` stops each version reading the other's format. Two costs follow. The new key starts empty, so promote in steps and watch for a stampede. A booking handled by one version may leave the other's map stale for up to 30 seconds, which is tolerable here only because the database rejects double bookings.
>
> Every release also gets readiness gating, connection draining, a full-size old pool and router-side metrics by version. The cache change ships as its own release so that a rollback removes one thing.
>
> **2. Migration plan**
>
| Step | Action | Safe to roll back to |
| --- | --- | --- |
| 1 | Add nullable `seat_id`; keep `seat` | Original code is unaffected |
| 2 | R1: write both, read `seat` (canary) | Original code |
| 3 | Backfill in batches, after R1 is at 100% | R1; returning to the original code means backfilling again |
| 4 | R2: write both, read `seat_id` (canary) | R1, because `seat` is still written |
| 5 | R3: use only `seat_id` (canary) | R2, which reads `seat_id` |
| 6 | Drop `seat`, after nothing reads or writes it and the rollback window has closed | No automatic way back; a person approves |
>
> The backfill waits for 100% because old instances would keep writing rows without `seat_id`. Before step 5, make sure `seat` permits missing values, or R3's inserts may be rejected.
>
> **3. Controller settings**
>
> 
>
```python
RATE, WINDOW = 50, 300
SLO = 0.995
LIMIT = 6 * (1 - SLO)     # bad ratio 0.03
PASSES_NEEDED = 3
```
>
> - **Window:** 5% of 50/s is 2.5/s. A 60-second window gives only 150 events, below the minimum of 500, so *even good builds would be rolled back*. A 300-second window gives 750.
> - **Limit:** keeping 14.4 would allow a 7.2% bad ratio. A false rollback is cheap compared with a false page, so this gate uses burn rate 6. That is a judgement call.
> - **Cost:** three steps of three checks takes about 45 minutes.
> - **Remaining gap:** a build at 2% bad still passes while burning budget four times too fast. Keep your error-budget alerts running after promotion.
>
> **4. Demonstration.** Run the three fake builds with `new_bad` set to 0.5, 0.001 and `None`. For the broken one, 375 of 750 requests are bad:
>
> 
>
```text
router: new version gets 5%
check at 5%: ROLLBACK
router: new version gets 0%
ROLLED_BACK after ROLLBACK
```
>
> The good build must be promoted and the no-data build reverted. Then repeat with a deliberately broken build on the live system under load, with nobody intervening, and query router records to show the share returned to 0.
>
> **5. Damage** (budget: 648,000 bad requests)
>
> - Before: $50 \times 0.5 \times 1500 = 37{,}500$, about 5.8% of the budget. This counts only failed requests, and stopping all instances and dropping the column would make reality worse.
> - After: $2.5 \times 0.5 \times 300 = 375$, about 0.06%, plus a few seconds of switching.
>
> **You pass if** you separated the changes, caught both shared-state hazards (table and cache), named a rollback target for every step, noticed the 150-event problem, and tested a good build as well as a bad one.

---

### Retention Anchors

**Core primitives**

- **Four questions:** Share, Reach, Signal, Reverse.
- **Strategy selection:** chosen per change, and strategies can be combined.
- **Controller verdicts:** pass, roll back, hold, or no data. Only a pass promotes.

**Causal edges**

- Shared state changed destructively → damage escapes the canary → rollback may not help.
- Low traffic or a small share → too few events → slow or missing verdict.
- Slower reversion or larger share → more budget spent.
- Deploy separated from release → behaviour can be switched off without removing the build.

**Boundary conditions**

- The damage formula holds only when harm stays inside the new version.
- Automatic rollback is safe only inside the rollback safety window.
- A rehearsal with fake metrics tests the logic, not the wiring.
- A passed rollout does not rule out slow failures such as memory leaks.
