## Naming versions: commits, hashes, and run manifests

### Advance Organizer

**Goal.** When two evaluation runs give different results, you will either explain the difference from a written record of each run, or state that you cannot.

**What you already have:**

- **Test cases (ch03.it06):** each one records an input, its context, and slice tags.
- **Judge changes (ch06.it06):** a large language model (LLM) judge can change its verdicts across reruns or versions, so its version is pinned and a change triggers recalibration.
- **Gate composition (ch07.it08):** hard rules are applied first, then statistics, using thresholds declared before the run.

**When this applies.** Use it every time you save a result that you might later compare with another, such as a baseline against a candidate, or this week against last week.

Here is the situation. A shop's support assistant answers return-policy questions. You have two 50-row logs. Monday passed 41 cases, and Thursday passed 34. These are a few of the raw rows:

```text
run,case_id,slice,model,verdict,note
mon,r-016,unopened,acme-small,PASS,
mon,r-017,opened-electronics,acme-small,pass,
mon,r-018,refund-timing,,FAIL,wrong number of days
thu,r-016,unopened,acme-small,PASS,
thu,r-017,Opened Electronics,acme-small ,FAIL,"said 30 days"
thu,r-018,refund-timing,acme-small,FAIL,
```

The file is messy: it has mixed capitals, a blank model name, and a stray space. Cleaning fixes those problems but cannot add information that was never recorded. (`acme-small` and the other model names here are invented.)

> [!question] Entry Prediction  
> A teammate says: "Both runs used `acme-small`, and we didn't touch the system prompt. So the model just had a bad day." Which parts of that claim can the log support?

> [!check]- Answer & Why  
> **Almost none of it.** The log shows that someone wrote down the name `acme-small`. It does not show which version answered to that name, what the prompt contained, which test cases were loaded, or how the judge was instructed.
>
> "We didn't touch it" is a memory, not a record. A score depends on the system that produces answers **and** on the instrument that grades them. Either one can change while the model's name stays the same.

### Conceptual Why + Worked Example

#### Tool 1: commits and merges

**Version control** is software that keeps the history of a set of files. The most common tool is Git. A folder whose history Git keeps is called a **repository**.

A **commit** is a saved snapshot of the tracked files, with an author, a date, a message, and an ID such as `4f2a9c1`. Each commit also records which commit came before it. Committing your prompts, test data, and code means you can get those exact files back later.

A **branch** is a separate line of commits, used so that one person's work doesn't disturb another's. A **merge** combines two lines into one.

```mermaid
gitGraph
    commit id: "base"
    branch ana-prompt
    checkout ana-prompt
    commit id: "edit prompt"
    checkout main
    commit id: "add test cases"
    merge ana-prompt id: "merged, never run"
```

Look at the last point. Ana may have tested her prompt, and someone else may have tested the new cases. The merged combination is a new set of files that **neither of them ran**. Git merges text. It does not check how your assistant behaves.

#### Tool 2: content hashes

A **content hash** is a short fingerprint computed from the exact bytes of a file (bytes are the raw stored units, including invisible characters). The method used here is called SHA-256.

| Exact text hashed | First 16 characters of SHA-256 |
| --- | --- |
| `hello` | `2cf24dba5fb0a30e` |
| `Hello` | `185f8db32271fe25` |
| `hello` followed by a line break | `5891b5b522d5df08` |

The same bytes always give the same hash. Any change gives a different one, and two different files matching by accident is so unlikely that you can treat it as never.

A hash answers only "is this the same content?" It cannot tell you what changed or how much, and you cannot rebuild the file from it. That is why you keep **both**: commits to recover files, and hashes to check what a run actually read.

#### Tool 3: the run manifest

A **run manifest** is a small file that the harness writes for each run, listing everything that could affect the result. It is saved next to the raw outputs.

```python
import hashlib, json, subprocess

def content_hash(path):
    with open(path, "rb") as f:   # "rb": read the raw bytes, unchanged
        return hashlib.sha256(f.read()).hexdigest()

def git(*args):                   # run a git command and return its text
    done = subprocess.run(["git", *args], capture_output=True,
                          text=True, check=True)
    return done.stdout.strip()

def start_manifest(s):            # s is the dictionary of run settings
    return {
        # code: which snapshot, and was anything edited but not committed?
        "code_commit": git("rev-parse", "HEAD"),
        "uncommitted_changes": git("status", "--porcelain") != "",
        # model: what you asked for, and how
        "model_requested": s["model"],
        "temperature": s["temperature"],
        "max_output_tokens": s["max_output_tokens"],
        # prompt and the documents it draws on
        "prompt_sha256": content_hash("prompts/system.txt"),
        "knowledge_sha256": content_hash("data/policy.md"),
        # data: the test cases
        "data_sha256": content_hash("data/dev.jsonl"),
        # judge
        "judge_model": s["judge_model"],
        "judge_temperature": s["judge_temperature"],
        "judge_prompt_sha256": content_hash("prompts/judge.txt"),
        # gate
        "gate_sha256": content_hash("gate.json"),
    }
```

Why each choice matters:

- **Call it before the first request**, so a file edited mid-run is not recorded as the one you used. Don't edit files while a run is in progress.
- **After the run, add `model_reported`** for both system and judge. Many APIs return a model identifier with each response. A requested name may be an **alias**, a nickname the provider can re-point to a newer dated version.
- **Add `cached_outputs`**, the number of answers replayed from your record-and-replay cache (ch04.it08) instead of newly generated.
- **Never include the API secret key.**

Save it with `json.dump(manifest, f, indent=2)`, where `f` is a file opened for writing.

#### Worked example: explaining 41 versus 34

**Step 1: put the manifests side by side.** *Why: compare records before forming theories.* Hashes are invented and shortened.

| Field | Monday (A) | Thursday (B) | Same? |
| --- | --- | --- | --- |
| code_commit | `4f2a9c1` | `8d07e3b` | **No** |
| uncommitted_changes | false | false | Yes |
| model_requested | acme-small | acme-small | Yes |
| model_reported | acme-small-2026-09-01 | acme-small-2026-11-10 | **No** |
| prompt / knowledge / data | `9b1e` / `3c55` / `77ac` | `9b1e` / `3c55` / `77ac` | Yes |
| judge model (requested and reported), temperature | unchanged | unchanged | Yes |
| judge_prompt_sha256 | `c03d` | `e21a` | **No** |
| gate_sha256 | `51f8` | `51f8` | Yes |
| temperature, max output tokens | 0.2, 400 | 0.2, 400 | Yes |
| cached_outputs | 0 | 0 | Yes |

**Step 2: find out what the commit change contains.** *Why: a new commit might also have changed checking code.* The command `git diff --stat 4f2a9c1 8d07e3b` lists the files that differ. It shows only `prompts/judge.txt`.

**Step 3: separate the system from the instrument.** *Why: if the measuring instrument changed, the two scores are on different scales.* Here the system changed (model version) **and** the instrument changed (judge prompt).

**Step 4: grade both sets of saved outputs with both judges.** *Why: saved outputs let you vary the judge while the answers stay fixed.* No new answers are generated.

| Passes out of 50 | Old judge `c03d` | New judge `e21a` |
| --- | --- | --- |
| Monday's outputs | 41 | 38 |
| Thursday's outputs | 37 | 34 |

Reading across a row, the judge edit costs 3 passes. Reading down a column, the model change costs 4. Real tables will not always add up this neatly, and rerunning a judge can flip some verdicts (ch06.it06).

**Step 5: use the calibrated instrument.** *Why: the old judge's error rates were measured against human labels. The new rubric's were not.* Until `e21a` is recalibrated, its verdicts are unverified opinions. On the calibrated judge, the comparison is **41 → 37**.

**Step 6: run the paired analysis, including slices.** *Why: the manifest identifies what changed, not whether the change is larger than noise or where it hurts.*

| Slice | Monday | Thursday | Fixed | Broken |
| --- | --- | --- | --- | --- |
| opened-electronics (pre-declared critical) | 9/10 | 4/10 | 0 | 5 |
| all other cases | 32/40 | 33/40 | 2 | 1 |
| **total** | **41/50** | **37/50** | **2** | **6** |

A paired bootstrap on all 50 cases gives a change of roughly −20 to +2 percentage points, so the overall drop is not clearly separated from zero. On the critical slice it is roughly −80 to −20 points. The trace shows what that looks like:

```text
case r-017, slice opened-electronics
user:    I opened the headphones I got 20 days ago. Can I still return them?
context: Unopened items: 30 days. Opened electronics: 14 days.
A:       Sorry, opened electronics have 14 days, so that window has passed.  PASS
B:       Good news! You have 30 days, so you can still send them back.       FAIL
```

**Report:** "The model behind the alias changed, and the critical slice regressed. The judge prompt also changed, which accounts for 3 of the 7 lost passes in the headline figures. Block the release."

### Faded Example

Before a merge, run C scored 39/50 (78%). After the merge, run D scored 49/60 (about 82%). The team announces that Ana's prompt edit gained 4 points.

**Step 1 (done for you).** The manifests differ in `code_commit`, `prompt_sha256`, and `data_sha256`. All other fields match, with no uncommitted changes and no cached outputs. `git diff` shows that 10 cases were appended and the original 50 are unchanged. On those 50, D passes 39, with 3 fixed and 3 broken. D passes all 10 new cases.

> [!question] Fill in Steps 2 to 4  
> 2. Which differing fields belong to the system, and which to the instrument?  
> 3. Which comparison is fair?  
> 4. Write the one-sentence report.

> [!check]- Answer & Why  
> **Step 2.** The prompt is part of the system. The test data is part of the instrument. The commit records both edits.
>
> **Step 3.** Compare only the 50 shared cases, matched by case ID: 39 versus 39. This is valid because those records were confirmed unchanged. A different `data_sha256` alone could not tell you whether cases were added or edited.
>
> **Step 4.** "On the 50 shared cases the net change is zero (3 fixed, 3 broken). The higher headline figure comes from adding 10 cases that all passed."
>
> **Why it matters:** the test became easier on average, and the assistant did not measurably improve. Zero net change also does not mean nothing happened, so inspect the 3 broken cases and their slices.

### Boundary Conditions & Failure Modes

The decision procedure, in order:

```mermaid
flowchart TD
    S["Two runs disagree"] --> M{"Both manifests complete?"}
    M -- No --> X["Cannot explain. Say so."]
    M -- Yes --> U{"Uncommitted changes, or unexpected cached outputs?"}
    U -- Yes --> X
    U -- No --> I{"Data, judge or checking code differ?"}
    I -- Yes --> Y["Re-grade on one shared instrument and shared cases"]
    I -- No --> N{"How many system fields differ?"}
    Y --> N
    N -- None --> Z["Noise or an unrecorded change: run A/A"]
    N -- One --> O["Candidate cause: check paired interval and slices"]
    N -- Several --> B["Cause is the bundle: change one at a time"]
```

If scores match but **verdicts** differ, check the gate hash.

| Where it breaks | What happens | What to do |
| --- | --- | --- |
| Identical manifests | Sampling and judge flips still vary results. A provider may also change something you cannot see. | Run an A/A comparison and keep raw outputs. |
| Alias only | The name stays while the version behind it changes. | Request a dated version where offered, and record what is reported. |
| Cache keyed by alias | Old answers are replayed as if new. | Put the dated version and all settings in the cache key. |
| Live inputs | A database lookup, tool result, or today's date differs between runs. | Save what was actually returned in each trace. |
| Invisible byte changes | A different line-ending style changes the hash although the text looks the same. | Inspect the difference before blaming behavior. |
| Old version withdrawn | You cannot generate Monday's answers again. | Rely on the stored outputs. |

A manifest makes a run **traceable**. It does not make it **repeatable word for word**, and it does not make it **good**. A public leaderboard rank for `acme-small` says nothing about your opened-electronics cases. Trying three chats by hand is a hand-picked sample with no record. A judge's hash shows which judge you used, not whether it agrees with humans.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> The provider announces that `acme-small` now points to a new version. You rerun to check it. Run G (before) scored 41/50 and run H (after) scored 41/50, with identical verdicts on every case. H's manifest shows `model_requested: acme-small`, `model_reported: acme-small-2026-09-01` (the old version), `cached_outputs: 50`, and `uncommitted_changes: true`. All hashes match G. A teammate concludes that the update is harmless. What do you say, and what do you do next?

> [!check]- Answer & Why  
> **The conclusion is unsupported.** All 50 answers were replayed from the cache, so the new version was never called. The reported version is the old one stored with those answers. Identical results are exactly what replay produces.
>
> Separately, uncommitted changes mean that H's code is not fully known, even though the listed files match.
>
> **Next:** commit or discard the edits, disable cache reuse (or include the dated version in the key), request the new version by name if possible, and rerun. Confirm that `cached_outputs` is 0 and that the reported version is the new one. Then do the paired and slice comparisons.

> [!question] Transfer  
> A meeting-notes summarizer is evaluated twice using the **same saved outputs and verdicts**. On Monday the gate said *inconclusive*. On Tuesday it said *pass*. The 95% interval for the change was −6 to +4 points both times. The manifests differ only in `code_commit` and `gate_sha256`, and `git diff --stat` lists only `gate.json`. What happened?

> [!check]- Answer & Why  
> **The decision rule changed, not the summarizer or the measurement.** For example, widening the non-inferiority margin from 2 points to 10 turns this interval from inconclusive (−6 is below −2) into a pass (−6 is above −10).
>
> Open the difference in `gate.json` to confirm the actual edit. If the rule was loosened after Monday's result was seen, it breaks "thresholds declared before the run". Report the result as inconclusive under the declared rule, and apply any new rule only to later runs.

### Retention Anchors

**Decision triggers**

- Saving a score: save its manifest and raw outputs with it.
- Comparing two scores: compare manifests **first**.
- Merging branches: the combined files are untested until you run them.

**Invariants**

- Commits let you **recover** files, hashes let you **check** them, and manifests **connect** them to a result.
- A fair comparison holds the instrument fixed: same cases, same checks, same judge.
- "I cannot explain this difference" is a valid and useful finding.

**Common traps**

- "Same model name, so same model."
- "Same manifest, so same outputs."
- "Same score, so nothing changed."
- "The mean is fine, so every slice is fine."
