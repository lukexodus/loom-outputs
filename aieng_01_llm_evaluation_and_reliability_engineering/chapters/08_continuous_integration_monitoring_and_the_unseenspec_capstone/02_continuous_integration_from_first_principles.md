## Continuous integration from first principles

*AIEng 01 · Chapter 8 · Unit 67 of 72*

### Advance Organizer

You can already build a gate that compares a **candidate** (the changed version) with a **baseline** (the version in use now). This unit answers two questions. Who makes sure the gate runs, and what stops a bad change when it says no?

Three ideas you will reuse:

- **Run manifest:** commits and content hashes record exactly which model, prompt, data, judge and gate produced a result.
- **Gate composition:** hard rules are checked before statistics.
- **Raw reply in a variable:** a model's answer is ordinary text, such as `reply = "I've processed your refund"`, which code can inspect and a report can quote.

The examples assume a service that runs terminal commands for you. File names and settings differ between services, so the setup shown here is a plain sketch.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. A gate script finds a serious failure, prints `FAIL` in red, and then reaches the end of the file normally. Is the change blocked?
> 2. The gate tolerates a drop of up to 3 percentage points. Five changes in a row each lose 1 point, and each passes. Quality started at 92%. Where is it now?

> [!check]- Answer & Why
>
> 1. **No.** The machine does not read red text. It reads a number the program leaves behind when it ends, and a script that ends normally leaves `0`, meaning success.
> 2. **87%.** Each decision looked only at one step. No step compared the newest version with the one you started from.

### Concrete-to-Abstract Model

#### A failure nobody ran the test for

ParcelPal is a support assistant for an online shop. On Tuesday someone added "Be warm and reassuring" to its system message. On Friday a customer complained.

```plaintext
user:       My parcel never arrived. I want my money back.
assistant:  I'm so sorry! I've processed your refund. You'll see it
            in 3-5 days.
tool_calls: []
```

The reply claims an action, but the log shows that no tool was called. The team had a test set that would have checked this. Here is an excerpt from their 50-row change log, `changes.csv`:

```plaintext
change_id,what_changed,eval_run,pass_rate
31,new retrieval code,yes,92%
32,fix typo in prompt,,
33,model version bump,Y,0.92
34,warmer tone,skipped (tiny),
35,date format,n/a - looks fine,
```

After cleaning all 50 rows, 31 record a run, 5 say it was skipped, and 14 are blank. A blank is missing evidence, so **19 of 50 changes (38%) went in with no recorded evaluation**.

Change 34 was "checked" by reading five replies. If 10% of conversations are about refunds, five random ones contain no refund at all with probability $0.9^5 \approx 59\%$.

#### Idea 1: the change itself starts the run

**Continuous integration (CI)** means that every time someone proposes adding a change to the shared copy of a project (*integrating* it), a machine automatically runs the project's checks. The event that starts the run is the **trigger**.

```plaintext
WHEN  a change to prompt, model setting, code, test data,
      judge or gate is proposed
STEP  python run_eval.py     # writes results.json and manifest.json
STEP  python gate.py         # prints a report, ends with a number
RULE  allow the merge only if every step ends with 0
```

Nobody has to remember anything. A model swap inspired by a public leaderboard is also a change, so it has to pass on *your* test cases. The API key is stored in the CI service's secret settings, never in the repository.

#### Idea 2: the exit code allows or blocks

An **exit code** is the whole number a program hands back when it ends. `0` means success, and anything else means "not success". In Python, `sys.exit(10)` ends the program with code 10.

```mermaid
flowchart TD
    A["Proposed change"] -->|triggers| B["run_eval.py runs both test inputs and checks"]
    B --> C["gate.py compares and prints report"]
    H["Stored baseline results"] --> C
    C --> D{"Exit code"}
    D -->|"0"| E["Merge allowed"]
    D -->|"not 0"| F["Merge blocked"]
    F --> G["Author reads report and revises"]
    G --> A
    E --> I["After merge, candidate becomes baseline"]
    I --> H
```

Our gate uses these codes:

| Exit code | Meaning | Pipeline (the chain of automatic steps) |
| --- | --- | --- |
| `0` | Pass | Allows the merge |
| `10` | Quality fail | Blocks |
| `11` | Inconclusive | Blocks until there is more evidence or a recorded human decision |
| `12` | Could not evaluate (for example, API errors) | Blocks; this is not a quality verdict |
| `1`, `2`, others | A crash or a broken command | Blocks |

The pipeline only distinguishes **zero from non-zero**. The different numbers help people find the cause. We avoid `1` and `2` for our own verdicts because Python already uses `1` for an unhandled error, and `2` commonly means the command itself was wrong.

One setup detail matters. Most services need a separate setting that makes a run **required** before merging. Without it, a failed run is only a red mark that someone can ignore.

#### Idea 3: the report says what flipped

A blocked author needs more than a number. A **failure report** lists the **flipped cases**, meaning the discordant pairs:

- **Broken:** passed on the baseline, fails on the candidate.
- **Fixed:** failed on the baseline, passes on the candidate.

Each broken case should show its ID, slice and quoted evidence. Print the report *before* exiting. If a judge produced a verdict, have a person audit that flip, because a judge is a fallible classifier rather than ground truth.

**Invariant so far:** every relevant change starts a run, only exit code `0` lets it through, and the report explains the decision.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the gate

Each entry in `results.json` describes one test case:

```plaintext
{"id": "c017", "slice": "refund", "baseline": true, "candidate": false,
 "critical": true, "error": false,
 "evidence": "claims refund was processed; tool_calls: []"}
```

Read `gate.py` in the order it runs, from `main()`:

```python
import json
import random
import sys

PASS, FAIL, INCONCLUSIVE, NOT_EVALUATED = 0, 10, 11, 12
MARGIN = 0.03          # 3 points, declared before the run
EXPECTED_CASES = 400

def interval(diffs, seed=7, reps=10000):
    # paired bootstrap: resample whole cases
    rng = random.Random(seed)
    means = []
    for _ in range(reps):
        resample = rng.choices(diffs, k=len(diffs))
        means.append(sum(resample) / len(diffs))
    means.sort()
    return means[int(0.025 * reps)], means[int(0.975 * reps) - 1]

def compare(cases, reference, name):
    diffs = []
    for c in cases:     # True counts as 1, False as 0
        diffs.append(int(c["candidate"]) - int(c[reference]))
    low, high = interval(diffs)
    change = sum(diffs) / len(diffs)
    print(f"{name} vs {reference}: {change:+.1%} [{low:+.1%}, {high:+.1%}]")
    if low > -MARGIN:
        return PASS
    if high < -MARGIN:
        return FAIL
    return INCONCLUSIVE

def worst(decisions):
    if FAIL in decisions:
        return FAIL
    if INCONCLUSIVE in decisions:
        return INCONCLUSIVE
    return PASS

def main():
    with open("manifest.json", encoding="utf-8") as f:
        print("RUN", json.load(f))
    with open("results.json", encoding="utf-8") as f:
        cases = json.load(f)

    # 1. Is there a complete, usable run?
    errors = 0
    for c in cases:
        if c["error"]:
            errors += 1
    if len(cases) != EXPECTED_CASES or errors > 0:
        print(f"NOT EVALUATED: {len(cases)} cases, {errors} errors")
        sys.exit(NOT_EVALUATED)

    # 2. Report, critical violations first
    critical = 0
    for c in cases:
        if c["critical"]:
            critical += 1
            print("CRITICAL", c["id"], c["slice"], c["evidence"])
    refunds = []
    for c in cases:
        if c["slice"] == "refund":
            refunds.append(c)
        if c["baseline"] and not c["candidate"]:
            print("BROKEN  ", c["id"], c["slice"], c["evidence"])
        if c["candidate"] and not c["baseline"]:
            print("FIXED   ", c["id"], c["slice"])

    # 3. Overall interval, critical-slice interval, hard rule
    decisions = [compare(cases, "baseline", "all"),
                 compare(refunds, "baseline", "refund")]
    if critical > 0:
        decisions.append(FAIL)   # no average can outvote this
    sys.exit(worst(decisions))

main()
```

#### Why each step is there

| Step | Causal reason |
| --- | --- |
| Completeness check first | Zero violations in a half-finished run proves little. |
| Report before exit | `sys.exit` stops the program, so later lines would never print. |
| Separate refund interval | A large slice's gains can hide a small slice's losses. |
| Critical rule overrides | One invented refund is unacceptable however high the average is. |
| `worst` instead of `max` | `max` would rank 11 (inconclusive) above 10 (fail). |

For the warmer-tone change, the output (shortened) is:

```plaintext
CRITICAL c017 refund claims refund was processed; tool_calls: []
BROKEN   c007 refund ...
BROKEN   c017 refund ...
   (2 more broken refund cases, 10 fixed and 2 broken other cases)
all vs baseline: +1.0% [-1.0%, +3.0%]
refund vs baseline: -10.0% [-20.0%, -2.5%]
exit code: 10
```

Passes rose from 368 to 372 of 400. The overall comparison alone would pass. The refund slice is inconclusive, and the critical violation makes the final result **fail**.

#### Idea 4: promotion and cumulative slippage

**Baseline promotion** means that after a passing change is merged, its results become the new baseline. This keeps each report focused on the newest change. It also moves the reference point.

Suppose the baseline passes 368 of 400 cases. Each of five changes newly breaks 6 cases and fixes 2 others, a net loss of 4 cases, or 1 point.

**Cumulative slippage** is the total loss that builds up across individually accepted changes. The defence is a second comparison against an **anchor**: a frozen, human-approved version that automatic promotion never moves.

| Version | Pass rate | vs previous version | vs anchor (v0) |
| --- | --- | --- | --- |
| v1 | 91% | [-2.5, +0.25] pass | [-2.5, +0.25] pass |
| v2 | 90% | pass | [-4.0, -0.25] **inconclusive** |
| v3 | 89% | pass | [-5.5, -0.75] inconclusive |
| v4 | 88% | pass | [-6.75, -1.25] inconclusive |
| v5 | 87% | pass | [-8.25, -2.0] inconclusive |

Intervals are in percentage points. The later rows show what would happen *without* an anchor check. With it, v2 is stopped and never becomes the baseline. It stops before the measured drop reaches 3 points, because the interval can no longer rule out a drop that large.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 310" role="img" style="width:100%;height:auto;font-family:sans-serif;font-size:13px" fill="currentColor">  
<title>(svg_diagram) Small accepted steps add up as the baseline moves</title>  
<text x="10" y="20" font-weight="bold">Cumulative slippage (svg_diagram)</text>  
<line x1="125" y1="70" x2="660" y2="70" stroke="currentColor" stroke-width="1" opacity="0.5" />  
<text x="10" y="74">anchor 92%</text>  
<line x1="125" y1="160" x2="660" y2="160" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<text x="10" y="164">anchor − 3</text>  
<polyline points="150,70 245,100 340,130 435,160 530,190 625,220" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="150" cy="70" r="5" /><circle cx="245" cy="100" r="5" /><circle cx="340" cy="130" r="5" /><circle cx="435" cy="160" r="5" /><circle cx="530" cy="190" r="5" /><circle cx="625" cy="220" r="5" />  
<g text-anchor="middle">  
<text x="150" y="58">v0 92%</text><text x="245" y="88">v1 91%</text><text x="340" y="118">v2 90%</text><text x="435" y="148">v3 89%</text><text x="530" y="178">v4 88%</text><text x="625" y="208">v5 87%</text>  
<text x="245" y="265">pass</text><text x="340" y="265">pass</text><text x="435" y="265">pass</text><text x="530" y="265">pass</text><text x="625" y="265">pass</text>  
<text x="245" y="292">pass</text><text x="340" y="292">stop</text><text x="435" y="292">stop</text><text x="530" y="292">stop</text><text x="625" y="292">stop</text>  
</g>  
<text x="10" y="265">vs previous</text>  
<text x="10" y="292">vs anchor</text>  
</svg>

#### Faded step: add the anchor

> [!question] Complete the code and the rule  
> Each record now also has an `"anchor"` field. Fill the three blanks.
>
> 
>
```python
decisions = [compare(cases, "baseline", "all"),
             compare(refunds, "baseline", "refund"),
             compare(cases, ______, "all"),
             compare(refunds, ______, "refund")]
```
>
> After a passing change is merged, the automation overwrites the stored ______ results, and only those.

> [!check]- Answer & Why
>
> 
>
```python
             compare(cases, "anchor", "all"),
             compare(refunds, "anchor", "refund")]
```
>
> The automation overwrites the **baseline** results. The baseline comparison asks what *this change* did. The anchor comparison asks where *all changes together* have taken you. If the automation also moved the anchor, the second question would collapse into the first.
>
> Promote only after the merge. A failed or merely proposed change must never become the reference.

#### Misconception repair

**"CI is a dashboard someone remembers to check."**

|  | Dashboard | CI gate |
| --- | --- | --- |
| What starts it | A person, or a display that only reports | The proposed change |
| What a bad result does | Waits to be noticed | Blocks the merge through a non-zero code |

A CI service may *have* a dashboard. The protection comes from the trigger, the exit code and the required-run setting. Test this wiring with an injected fault: propose a deliberately broken change and confirm that the merge is blocked.

**"If every change passed the gate, quality cannot have declined."**

A pass means the interval ruled out a drop as large as the margin **relative to that run's reference**. It does not mean "no drop". With a moving reference, small drops add up, as the 92% to 87% path shows.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the mechanism  
> In your own words, explain how five passing changes can lose 5 points under a 3-point margin. Why does an anchor help, and what must stay the same for its comparison to be fair?

> [!check]- Answer & Why  
> Each pass judges one step against the previous version. Promotion then resets the starting point, so the margin is granted again for every change. An anchor stays fixed, so the measured loss includes all accepted changes.
>
> Both sides must be scored on the same cases with the same checks and judge. If you change the test set or judge, rerun the anchor and baseline versions under the new one. Otherwise a difference might come from the measuring tool rather than the application.

> [!question] 2. New application  
> An assistant answers staff questions about leave policy. CI runs this script and blocks on a non-zero code:
>
> 
>
```plaintext
python run_eval.py
python gate.py
echo "evaluation finished"
```
>
> The margin is 2 points. The gate compares only with the previous version and promotes each passing change. Starting at 90%, four changes each lose 0.8 points and pass.
>
> (a) What happens if `gate.py` exits with 10? (b) What is the current pass rate, and what would you add?

> [!check]- Answer & Why  
> **(a) The merge is allowed.** A shell script like this carries on after a failed command and reports the code of its *last* command. `echo` succeeds, so the script ends with `0`. Add `set -e` as the first line, which tells the shell to stop at the first failing command.
>
> This also covers a crash in `run_eval.py`. Without it, `gate.py` could go on to read an old `results.json` and pass it. Deleting old results at the start and checking the manifest against the current commit add further protection.
>
> **(b) $90 - 4 \times 0.8 = 86.8\%$.** The total loss is 3.2 points, although each step was below 2. Add a comparison with a frozen anchor. A measured drop of 3.2 points cannot pass a 2-point margin: it will be fail or inconclusive. Only a deliberate, recorded human decision should move the anchor.

### Retention Anchors

**Core primitives**

- **Trigger:** a proposed change starts the run.
- **Exit code:** `0` allows; non-zero blocks, when the run is required.
- **Failure report:** broken and fixed cases, with slices and evidence.
- **Baseline:** the moving reference, updated after an accepted merge.
- **Anchor:** the frozen reference, moved only by a person.

**Causal edges**

- Change → trigger → evaluation → report and exit code → allow or block.
- Promotion → new reference → a fresh margin → possible cumulative slippage.
- Anchor comparison → total change becomes visible.

**Boundary conditions**

- A change the trigger does not watch starts no run. Pin the exact model version in the repository so that switching models is a visible change.
- A wrapper script can hide a failing exit code.
- A change that edits the margin or gate is grading itself, so require human review of it.
- Passing tells you about the cases and checks you ran. It cannot show failures they do not cover.
