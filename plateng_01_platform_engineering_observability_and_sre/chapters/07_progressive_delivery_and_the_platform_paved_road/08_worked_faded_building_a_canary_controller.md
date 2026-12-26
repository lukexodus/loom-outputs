## Worked → Faded: Building a Canary Controller

### Advance Organizer

**Goal.** Write a small program that releases a new version a little at a time, judges it from telemetry, and undoes it when it misbehaves. Then adapt it for a release that also changes a database table, and test that the undo works.

**What you already have**

- **Schema and message changes (ch07.it05):** old and new code run side by side, so stored data and messages must suit both, using expand, then backfill, then contract.
- **Golden paths and toil (ch07.it07):** repetitive manual work, such as watching a dashboard during every release, belongs in a safe, shared default that every service gets.
- **Automated rollback gates (ch07.it04):** a *gate* is a rule that decides from telemetry whether a rollout may continue. Here you put that rule inside a program that also acts on the answer.

**Terms used here**

- A **controller** is a program that reads the state of a system, decides, and issues commands.
- A **stateless change** leaves no stored data in a new shape, so undoing it means sending traffic back to the old version.
- A **route** is the rule that splits incoming requests between versions.

**When this applies.** You can run both versions at once, send a chosen share of traffic to each, and measure them separately. If any of those is missing, the gate has nothing trustworthy to compare.

---

Start with a failure. A checkout service handles 1,000 requests per second. Its objective (SLO) is 99.9% good requests over 30 days. A *bad* request is one that failed or was too slow.

```text
14:00:00  release r42   canary share set to 5%
14:05:00  gate          canary bad ratio 3.0% (burn rate 30) → ROLLBACK
14:05:01  rollback      set route "checkout-v1" canary share = 0 → OK
14:05:01  controller    "rolled back", exits
```

The rollback code was written six months ago and has never run. Since then the service moved to the golden-path template, and the live route is now named `checkout`. The old `checkout-v1` route still exists but carries no traffic.

> [!question] Entry Prediction  
> At 14:20, what share of traffic does the canary receive? Would a service-wide page alert that fires at burn rate 14.4 have told anyone? Would reading the setting back from `checkout-v1` have helped?

> [!check]- Answer & Why  
> **Share: still 5%.** The command changed a route that serves nothing. It returned `OK` because the write itself succeeded. This is a silent failure.
>
> **Page alert: no.** Across the whole service, the bad ratio is about $0.05 \times 3.0\% + 0.95 \times 0.032\% \approx 0.18\%$, a burn rate of about 1.8. The aggregate hides the failing subset. Meanwhile $50 \times 0.03 = 1.5$ requests fail every second, or 1,350 in those 15 minutes.
>
> **Read-back of the setting: no.** `checkout-v1` would truthfully report 0. You have to check where requests are *actually going*.
>
> **The misconception this breaks:** "A rollback path needs no testing until it is needed." A rollback is code plus wiring. Both can break while releases keep succeeding, because successful releases never run it. Without a test, its first run is during a failure.

---

### Conceptual Why + Worked Example

#### The shape of the controller

The first new idea is the **step-and-observe loop**: raise the canary's share by one step, wait, judge only what happened during that step, and only then choose what to do next.

```mermaid
flowchart TD
    S["Set next canary share"] --> O["Observe counts since this step began"]
    O --> G{"Gate"}
    G -- PROMOTE --> N{"More steps?"}
    N -- yes --> S
    N -- no --> F["Set share 100: PROMOTED"]
    G -- WAIT --> W{"Waited 3 times?"}
    W -- no --> O
    W -- yes --> H["Freeze share and page owner: HALTED"]
    G -- HALT --> H
    G -- ROLLBACK --> R["Set canary share to 0"]
    R --> V{"Canary traffic really 0?"}
    V -- yes --> D["ROLLED_BACK"]
    V -- no --> X["Page owner: ROLLBACK_FAILED"]
```

The gate has four answers because "not bad" does not mean "good":

| Verdict | Meaning | Action |
| --- | --- | --- |
| PROMOTE | Enough evidence, within limits | Take the next step |
| WAIT | Too little traffic to judge | Observe longer, with a limit |
| HALT | The controller cannot judge fairly | Stop advancing, call a human |
| ROLLBACK | The canary is clearly worse | Undo automatically |

#### Part 1: the gate

Recall that

$$
\text{burn rate} = \frac{\text{bad} / \text{requests}}{1 - \text{SLO target}}
$$

The thresholds below are choices for this example, not industry standards. In Python, `None` means "no value".

```python
BUDGET_RATIO = 0.001      # 1 - 0.999
MAX_BURN = 10
MIN_REQUESTS = 2000

def gate(canary, baseline):
    # 1. No data is not the same as no errors.
    if canary is None or baseline is None or baseline["requests"] == 0:
        return "HALT", "telemetry missing"
    # 2. A few requests prove little.
    if canary["requests"] < MIN_REQUESTS:
        return "WAIT", "not enough canary traffic"
    c = canary["bad"] / canary["requests"]
    b = baseline["bad"] / baseline["requests"]
    burning = c / BUDGET_RATIO >= MAX_BURN
    # 3. Harmful AND clearly worse than the old version right now.
    if burning and c >= 2 * b:
        return "ROLLBACK", "canary is burning budget and worse than baseline"
    # 4. Harmful, but the old version is struggling too.
    if burning:
        return "HALT", "both versions are burning budget"
    return "PROMOTE", "within limits"
```

**Why this order?** Check 1 comes first because the later lines cannot divide numbers that do not exist. Check 2 comes before any ratio so that one unlucky request out of ten cannot cause a rollback. Check 3 needs both halves: the burn rate asks "does this hurt users?", and the concurrent baseline asks "is the new version responsible?"

#### Part 2: the rollback and the loop

The second new idea is the **rollback action**: a named, repeatable operation that puts the system in a known safe state *and confirms that it got there*.

- It sets an absolute value ("share is 0"), so running it twice is harmless (idempotent).
- `system.canary_share()` returns the share of new requests **actually reaching** the canary, measured from per-version request counts. It does not echo the setting.

The third new idea is the **rollout decision record**: one wide event for every gate decision and rollback, saying what was seen, what was decided and why. Without it, "why did r42 stop at 5%?" has no answer.

`try` / `except` means "attempt this, and if it raises an error, run the other block instead of crashing".

```python
STEPS = [1, 5, 25, 50]    # canary share, percent
WINDOW_S = 300
MAX_WAITS = 3

def rollback(system, release_id, log):
    try:
        system.set_canary_share(0)                 # absolute, repeatable
    except Exception as err:                       # loud failure: record it
        log.append({"release": release_id, "error": str(err)})
    share_after = system.canary_share()            # silent failure: measure
    ok = share_after == 0
    log.append({"release": release_id, "action": "rollback",
                "share_after": share_after, "ok": ok})
    if not ok:
        system.page_owner(release_id, "rollback did not take effect")
    return ok

def run_rollout(system, release_id, log):
    for share in STEPS:
        system.set_canary_share(share)
        waits = 0
        while True:
            # counts since THIS step began, so earlier steps cannot dilute them
            seconds = WINDOW_S * (waits + 1)
            canary, baseline = system.observe(seconds)
            verdict, reason = gate(canary, baseline)
            if verdict == "WAIT":
                waits += 1
                if waits >= MAX_WAITS:             # never wait forever
                    verdict, reason = "HALT", "traffic stayed too low"
            log.append({"release": release_id, "share": share,
                        "seconds": seconds, "canary": canary,
                        "baseline": baseline, "max_burn": MAX_BURN,
                        "verdict": verdict, "reason": reason})
            if verdict != "WAIT":
                break
        if verdict == "ROLLBACK":
            if rollback(system, release_id, log):
                return "ROLLED_BACK"
            return "ROLLBACK_FAILED"
        if verdict == "HALT":
            system.page_owner(release_id, reason)
            return "HALTED"
    system.set_canary_share(100)
    log.append({"release": release_id, "share": 100, "verdict": "PROMOTED"})
    return "PROMOTED"
```

A real log would also stamp the time on each entry, so decisions line up with deploy markers on graphs.

#### Part 3: test every exit, especially the bad ones

A **fake** is a stand-in with the same functions as the real system, whose behaviour you script. A `class` bundles variables with the functions that use them; `self.share` is this particular fake's variable. `assert` stops the program with an error if a statement is false.

```python
class FakeSystem:
    def __init__(self, windows, rollback_works=True):
        self.windows = list(windows)    # observe() returns these in order
        self.rollback_works = rollback_works
        self.share = 0
        self.pages = []
    def set_canary_share(self, pct):
        if pct == 0 and not self.rollback_works:
            return                      # ignores the command, raises nothing
        self.share = pct
    def canary_share(self):
        return self.share
    def observe(self, seconds):
        return self.windows.pop(0)      # take the first item off the list
    def page_owner(self, release_id, reason):
        self.pages.append(reason)

GOOD = ({"requests": 3000,  "bad": 1},   {"requests": 297000, "bad": 90})
BAD  = ({"requests": 15000, "bad": 450}, {"requests": 285000, "bad": 90})
LOW  = ({"requests": 100,   "bad": 0},   {"requests": 9900,   "bad": 3})
MISSING = (None, {"requests": 297000, "bad": 90})

def check(windows, result, share, pages, rollback_works=True):
    fake = FakeSystem(windows, rollback_works)
    assert run_rollout(fake, "r42", []) == result
    assert fake.canary_share() == share
    assert len(fake.pages) == pages

check([GOOD] * 4,  "PROMOTED",        100, 0)   # GOOD, four times
check([GOOD, BAD], "ROLLED_BACK",       0, 0)
check([GOOD, BAD], "ROLLBACK_FAILED",   5, 1, rollback_works=False)
check([MISSING],   "HALTED",            1, 1)
check([LOW] * 3,   "HALTED",            1, 1)
print("all tests passed")
```

Save the four code blocks in order as `canary.py` and run `python canary.py`.

#### Why the fake is not enough

The fake tests your **logic**. It could not catch the renamed route, because the fake has no routes. To test the **wiring**, hold a *rehearsal*: run the real rollback on purpose while nothing is wrong.

1. In a production-like test environment, put the canary at a small share and send traffic.
2. Call `rollback()`.
3. Confirm from per-version request counts that new requests stop reaching the canary, after in-flight ones drain.

Repeat it on a schedule and whenever routing, templates or flags change. A small planned production rehearsal checks the wiring that a test environment does not share.

---

### Faded Example

#### The new release

Release r43 replaces the column `amount` (an exact decimal) with `amount_cents` (a whole number) in the `orders` table. This release is **not** stateless.

```mermaid
flowchart LR
    subgraph SAFE["Old code can still be restored"]
        A["1 Expand: add amount_cents"] --> B["2 Canary dual-writing code"]
        B --> C["3 All instances dual-write"]
        C --> D["4 Backfill old rows"]
        D --> E["5 Flag on: read amount_cents"]
    end
    E --> F["6 Contract: stop writing amount, then drop"]
```

Your controller covers **steps 2 and 3**. The new code writes both columns, and still reads `amount` while the flag `read_cents` is off. The backfill waits until step 4, because old instances keep creating rows without `amount_cents` until they are all gone.

The catch: a canary can return success while storing the wrong `amount_cents`. Request metrics will look perfect. So each canary write event records both values, and `system.mismatched_writes(seconds)` counts events in this step where `amount_cents` differs from `amount × 100`. It returns `None` if those events are unavailable.

#### Given: three changes to the loop, and a bigger fake

Copy `run_rollout`, rename it `run_schema_rollout`, and make these changes:

```python
# Change 1: before the for-loop, refuse to start from an unsafe state
if not system.column_exists("amount_cents") or system.flag():
    log.append({"release": release_id, "verdict": "REFUSED"})
    system.page_owner(release_id, "expand not done, or flag already on")
    return "REFUSED"

# Change 2: replace the gate line (also add "mismatched" to the record)
mismatched = system.mismatched_writes(seconds)
verdict, reason = gate_schema(canary, baseline, mismatched)

# Change 3: call rollback_schema(...) where rollback(...) was called
```

`class SchemaFake(FakeSystem)` means "everything `FakeSystem` has, plus these".

```python
class SchemaFake(FakeSystem):
    def __init__(self, windows, mismatches, rollback_works=True):
        FakeSystem.__init__(self, windows, rollback_works)
        self.mismatches = list(mismatches)
        self.flag_on = False
        self.columns = ["amount", "amount_cents"]
    def mismatched_writes(self, seconds):
        return self.mismatches.pop(0)
    def set_flag(self, on):
        self.flag_on = on
    def flag(self):
        return self.flag_on
    def column_exists(self, name):
        return name in self.columns
```

#### Fill 1: the gate (most of the thinking is hinted)

> [!question] Complete `gate_schema`
>
> 
>
```python
def gate_schema(canary, baseline, mismatched):
    if mismatched is None:
        return ______, "data check missing"
    if ______:
        return ______, "canary wrote columns that disagree"
    return gate(canary, baseline)
```
>
> Then explain why these checks run **before** `gate`, and so before the minimum-traffic rule.

> [!check]- Answer & Why
>
> 
>
```python
def gate_schema(canary, baseline, mismatched):
    if mismatched is None:
        return "HALT", "data check missing"
    if mismatched > 0:
        return "ROLLBACK", "canary wrote columns that disagree"
    return gate(canary, baseline)
```
>
> A bad-request ratio is noisy, because healthy services fail now and then, so it needs a minimum sample. Correct code should *never* write two values that disagree, so one mismatch is already proof. Waiting for 2,000 requests would only store more wrong data. `None` must not be treated as 0: "I could not check" is different from "I checked and found nothing".

#### Fill 2: the rollback (less help)

> [!question] Write `rollback_schema(system, release_id, log)`  
> It must leave the system safe even if one command fails, confirm the result, record it, and page if unconfirmed. Decide what happens to the `amount_cents` column.

> [!check]- Answer & Why
>
> 
>
```python
def rollback_schema(system, release_id, log):
    try:
        system.set_flag(False)
    except Exception as err:
        log.append({"release": release_id, "error": str(err)})
    try:                              # separate, so it runs even if above failed
        system.set_canary_share(0)
    except Exception as err:
        log.append({"release": release_id, "error": str(err)})
    share_after = system.canary_share()
    flag_after = system.flag()
    ok = share_after == 0 and flag_after is False
    log.append({"release": release_id, "action": "rollback",
                "share_after": share_after, "flag_after": flag_after,
                "schema": "kept amount_cents; repair before read switch",
                "ok": ok})
    if not ok:
        system.page_owner(release_id, "rollback did not take effect")
    return ok
```
>
> **Keep the column.** Old code ignores it, so it does no harm (assuming old code names the columns it reads). Dropping it could break canary requests still finishing, and would discard evidence of what was written. Rollback reverses *behaviour*, not every earlier step.
>
> **Turn the flag off** even though it should already be off. A rollback must work from a state you did not expect.
>
> **Record the leftover work.** Wrong or missing values remain in `amount_cents` and must be repaired before anything reads them.

#### Fill 3: the tests (no scaffold)

> [!question] Write three tests
>
> 1. Requests look healthy but the 5% step writes mismatched data.
> 2. Rollback alone, starting from the messiest state you can construct.
> 3. A rollback command that silently does nothing.

> [!check]- Answer & Why
>
> 
>
```python
# 1. request metrics are healthy, data is wrong
fake = SchemaFake([GOOD, GOOD], mismatches=[0, 5])
assert run_schema_rollout(fake, "r43", []) == "ROLLED_BACK"
assert fake.canary_share() == 0

# 2. rollback from a dirty state
fake = SchemaFake([], [])
fake.set_canary_share(50)
fake.set_flag(True)
assert rollback_schema(fake, "r43", []) is True
assert fake.canary_share() == 0 and fake.flag() is False
assert fake.column_exists("amount_cents")

# 3. silent failure must become loud
fake = SchemaFake([], [], rollback_works=False)
fake.set_canary_share(50)
assert rollback_schema(fake, "r43", []) is False
assert len(fake.pages) == 1
```
>
> Test 1 proves the data check catches what request metrics cannot. Test 2 calls the rollback directly, so it does not depend on the gate reaching it. Test 3 proves the controller does not claim success it cannot see.
>
> A real rehearsal adds one check no fake can make: **the old version can read and update a row the new version wrote.**

---

### Boundary Conditions & Failure Modes

| Situation | Why the procedure breaks | What to change |
| --- | --- | --- |
| A memory leak causes an out-of-memory kill after 40 minutes | Short windows finish before the symptom appears | Hold a later step longer and watch memory |
| Canary exhausts a shared database | Both versions look bad, so the gate says HALT and the canary keeps running | For a safely reversible release, consider rolling back on this HALT |
| Very low traffic, or few writes | The minimum is never reached, or "0 mismatches" rests on almost no writes | Require a minimum number of checked writes; hold for a human |
| Canary is moderately worse (burn rate 8) | It stays under `MAX_BURN` and is promoted | Choose thresholds from the budget you can afford to spend |
| Baseline was scaled down during the rollout | Sending traffic back overloads it | Keep enough headroom to take 100% |
| The controller itself crashes | The share stays where it was last set | Alert when a rollout stops producing decision records |

**Effects that traffic switching cannot undo.** Sent emails, charged payments and messages already queued stay done. You need compatibility or repair for them.

**The rollback window.** After any instance stops writing `amount`, restoring old code would give it missing or stale values. The window closes there, even before the column is dropped. Contract is a separate, later, deliberate release.

**Stale values after a rollback.** Old code can update `amount` and leave an earlier `amount_cents` unchanged. The later backfill must repair rows that are empty **or** disagree, and you must check that none remain before turning on the read flag.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: run the worked gate by hand  
> A stateless rollout is at the 5% step, using `run_rollout` and the thresholds above.
>
| Observation | Canary requests / bad | Baseline requests / bad |
| --- | --- | --- |
| 300 s | 1,500 / 30 | 28,500 / 250 |
| 600 s | 3,000 / 45 | 57,000 / 510 |
>
> Give each verdict, the final canary share, and what the last decision record lets an on-call engineer conclude.

> [!check]- Answer & Why  
> **300 s: WAIT.** 1,500 is below 2,000, so no ratio is judged yet.
>
> **600 s: HALT.** The canary ratio is $45/3000 = 1.5\%$, a burn rate of 15. The baseline ratio is $510/57000 \approx 0.89\%$. The canary is burning budget, but 1.5% is less than twice 0.89%.
>
> **Final share: 5%,** with the owner paged.
>
> The record shows both versions above what the SLO allows (burn rates 15 and about 9). That means the gate could not blame the release under its rule. It does **not** show that the canary is innocent: its ratio is still higher, and it could be harming something both versions share.

> [!question] Transfer: a message format changes  
> A producer service will start sending version-2 messages to a queue. A separate consumer service reads them. You canary the producer at 5%.
>
> 1. What must be deployed first?
> 2. What should the gate read that the producer's request metrics cannot show?
> 3. Why is "set producer canary share to 0" not the whole rollback?
> 4. Describe one logic test and one rehearsal step for the rollback.

> [!check]- Answer & Why
>
> 1. **A consumer that reads both version 1 and version 2.** Otherwise the first new message has no reader that understands it.
> 2. **Consumer processing failures grouped by message version,** plus queue depth and oldest-message age. Publishing can succeed while consuming fails. A missing version-2 signal should HALT, not pass.
> 3. **Version-2 messages may still be queued or being retried.** Stop new ones, but keep the two-format consumer running until they are all handled. Rolling the consumer back first would strand them. Confirm from per-version publish counts that new version-2 messages have stopped.
> 4. **Logic test:** put a version-2 message in a fake queue, run rollback, and assert that the producer share is 0, the consumer still reads both formats, and the queued message is processed. **Rehearsal:** in a production-like environment, publish real version-2 messages, run the real rollback, and watch version-2 publishing stop while the backlog drains. Also check that a failed rollback command pages someone.

---

### Retention Anchors

**Decision triggers**

- Telemetry missing → HALT.
- Too little traffic → WAIT, with a limit.
- Canary burning budget and clearly worse than baseline → ROLLBACK.
- Release changes data or messages → add a check on *what was written*, not only on whether requests succeeded.

**Invariants (always true in a sound controller)**

- Each verdict uses only data from the current step.
- A rollback sets a known state, then measures that the state is real.
- Every decision leaves a record with its inputs and reason.
- While rollback is promised, the old version must still be able to work with the data and messages.

**Error traps**

- "The command returned OK, so we rolled back." Check where traffic is going.
- "The service-wide graph looks fine." A 5% canary can hide inside it.
- "Rollback means reverse every change." Keeping an expanded column is often the safe choice.
- "We will test rollback when we need it." Then your first test happens while users are failing. Test the logic with fakes and the wiring with rehearsals.

**Next:** in ch07.it09 you will make a brittle deployment safe without the scaffolding.
