## Detections as Software: Tests and Rollout

### Advance Organizer

**Goal.** Write tests that replay attack and benign records against a rule, then move a rule change from proposal to live alerting.

**Prerequisite refreshers**

- **Sequence rules (ch05.it05):** a sequence rule fires when selected events occur in a stated order, on the same correlation entity, within a correlation window.
- **Four alert outcomes (ch00.it08):** an alert decision is a true positive (TP), false positive (FP), false negative (FN) or true negative (TN).

**When this applies.** Use this procedure for every new rule and every edit to a rule, its exclusions, or the code that turns raw logs into named fields.

| Term | Plain meaning |
| --- | --- |
| Test case | Saved records plus the result the rule must produce on them |
| Replay | Feeding saved records through the matching code that the live system uses |
| Repository | A project folder whose changes are recorded, for example with the tool Git |
| Commit, diff | One recorded change, and the line-by-line view of what it altered |
| Branch, merge | A side copy where you work, and the act of adding that work to the main copy |
| Pull request | A proposal to merge a branch, which another person reviews first |
| Shadow mode | The rule runs on live records and stores its matches, but notifies nobody |

> [!question] Entry Prediction  
> A rule selects "`php-fpm` (the process running a website's PHP code) starts a shell". You replay a real intrusion record in which exactly that happened, and the rule fires. Is the rule ready to page a person?

> [!check]- Answer & Why  
> No. The replay shows only that the rule is not a false negative **on that record**. It says nothing about false positives. PHP applications often start a shell for ordinary work, such as resizing an uploaded image, and this rule fires on that too. A rule that fires on every record would also pass your test.

### Conceptual Why + Worked Example

A rule is a program that makes decisions. An edit to it, or to the data feeding it, can change those decisions without any visible error. Three controls catch different problems:

| Control | Question it answers | What it cannot answer |
| --- | --- | --- |
| Replay tests | Does the rule decide these known cases as stated? | What happens on activity you did not save |
| Version-controlled review | Does a second person agree with the change and its evidence? | How live data behaves |
| Shadow mode | What does the rule match on real activity? | What it missed |

#### Step 1: Start from raw records

*Why: tests built from captured records check what the sensor actually emits, not what you remember it emitting.*

An attacker abused a PHP page on host `web-07`. These records are simplified to one JSON object per line.

```json
{"ref":"R1","ts":"2026-11-03T02:14:07Z","host":"web-07","action":"process.exec","proc":"5117@02:14:07","parent":"883@01:00:02","parent_exe":"/usr/sbin/php-fpm8.3","exe":"/usr/bin/dash","argv":"sh -c 'curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/web-app-role | base64'"}
{"ref":"R2","ts":"2026-11-03T02:14:07Z","host":"web-07","action":"process.exec","proc":"5118@02:14:07","parent":"5117@02:14:07","parent_exe":"/usr/bin/dash","exe":"/usr/bin/curl"}
{"ref":"R3","ts":"2026-11-03T02:14:08Z","host":"web-07","action":"net.connect","proc":"5118@02:14:07","exe":"/usr/bin/curl","dst_ip":"169.254.169.254","dst_port":80}
{"ref":"R4","ts":"2026-11-03T02:19:41Z","action":"GetCallerIdentity","principal_type":"AssumedRole","role":"web-app-role","access_key_id":"ASIAEXAMPLEWEB07","source_ip":"203.0.113.50"}
```

R1 to R3 show a web process starting a shell whose child contacts the instance metadata service. R4, a cloud audit record, shows the machine's role credential being used from an outside address. The rule below covers the host behavior (R1 to R3); R4 is evidence of impact and would need its own rule.

#### Step 2: State the rule

*Why: a declarative rule gives the tests and the reviewer one exact claim to check.*

```yaml
id: web-shell-reaches-metadata
version: 1
mode: shadow                      # store matches, notify nobody
steps:
  - name: shell_from_web
    select:
      action: process.exec
      parent_exe: /usr/sbin/php-fpm8.3
      exe: [/usr/bin/dash, /usr/bin/bash]
  - name: metadata_connect
    select:
      action: net.connect
      dst_ip: 169.254.169.254
    link: self_or_descendant_of shell_from_web   # ancestry walk
correlate:
  entity: [host, shell process key]
  window_seconds: 60
explain: "A web worker started a shell whose process tree contacted instance metadata."
```

#### Step 3: Write attack and benign replay tests

*Why: attack cases expose false negatives, and quiet cases expose false positives.*

| Case expects | Rule does | Test result | Alert outcome |
| --- | --- | --- | --- |
| Alert | Alerts | Pass | TP |
| Alert | Quiet | Fail | FN |
| Quiet | Alerts | Fail | FP |
| Quiet | Quiet | Pass | TN |

A strong quiet case is a **near miss**: it satisfies most of the rule and fails one condition. A record of a user opening a text editor stays quiet under almost any rule and so tests very little.

| Case | Records replayed | Expect | What it checks |
| --- | --- | --- | --- |
| `attack_web07` | R1, R2, R3 | Alert citing R1, R3 | The intrusion is caught |
| `attack_late_delivery` | R3 arrives first, then R1, R2 | Alert citing R1, R3 | Order comes from event time, not arrival |
| `benign_thumbnail` | Web shell runs an image converter | Quiet | Metadata step is required |
| `benign_app_sdk` | `php-fpm` itself connects to metadata | Quiet | Shell step is required |
| `benign_admin_ssh` | SSH shell runs `curl` to metadata | Quiet | Parent condition |
| `benign_direct_helper` | `php-fpm` starts a Python job that reads metadata | Quiet | Shell executable condition |
| `scope_other_host` | Shell on `web-07`, connection on `web-08` | Quiet | Entity linking |
| `scope_too_late` | Descendant connects 61 s after the shell starts | Quiet | Window limit |

The two `scope_` cases are not claims that the activity is safe. They record what this rule does not cover.

R2 is never cited, yet it must be replayed: it is the only record linking `curl` to the shell. Asserting the **cited records** matters too. A broken rule that dropped the metadata step would still "fire" on the attack, but it would cite only R1.

The test runner is short:

```python
import json
from engine import evaluate   # assumed module: the SAME matcher the live pipeline runs

def run_case(rule, case):
    # one JSON record per line; file order stands for arrival order
    with open(case["file"]) as f:
        records = [json.loads(line) for line in f]
    alerts = evaluate(rule, records)        # list of alerts produced
    if case["expect"] == "quiet":
        return alerts == []                 # nothing may fire
    # alert case: exactly one alert, resting on exactly the expected records
    return len(alerts) == 1 and alerts[0]["cites"] == case["cites"]
```

#### Step 4: Review the change under version control

*Why: the author knows what the rule was meant to do; a reviewer checks what it says.*

Commit the rule, the test cases and their records together on a branch, then open a pull request. Tests run automatically on the proposed change. The reviewer checks that:

1. Attack records point back to their raw source.
2. Each condition and exclusion has a quiet case that depends on it.
3. The explanation matches what the selections do.
4. No working credential or unneeded personal data sits in the saved records. Replace such values only in ways that keep the rule's result the same.
5. The shadow exit criteria are written down **before** shadow starts.

The history then records who changed what and why, and reverting a commit restores the earlier version.

#### Step 5: Roll out through shadow mode

```mermaid
flowchart TD
    A["Branch: edit rule and test cases"] --> B{"Replay tests pass?"}
    B -- "No" --> A
    B -- "Yes" --> C{"Second person approves the diff?"}
    C -- "Changes requested" --> A
    C -- "Approved and merged" --> D["Shadow mode: live records, matches stored, nobody paged"]
    D --> E{"Every match labeled and exit criteria met?"}
    E -- "No" --> A
    E -- "Yes: reviewed change from shadow to alert" --> F["Live alerting"]
    F -- "Problem found: revert the promotion" --> D
```

Exit criteria for this rule: at least 14 days, a harmless planned drill is detected, every match is labeled with evidence, and no benign pattern is left unresolved.

Version 1 passes all eight tests. After 14 days of shadow it has 12 matches:

| Matches | Source | Label |
| --- | --- | --- |
| 11 | Web shell runs `/opt/app/bin/region-probe`, which reads metadata | Benign, confirmed by the application owner |
| 1 | The team's planned drill | Proves the live feed reaches the rule; left out of precision |

$$
\text{precision on real activity} = \frac{TP}{TP+FP} = \frac{0}{0+11} = 0
$$

As a live rule, it would have paged someone 11 times without one real attack. Attacks have low prevalence, so even a small amount of repeated benign activity can make up nearly all matches.

The fix follows the same path. On a branch, add the exclusion and turn a captured shadow record into a new quiet case, `benign_region_probe`:

```yaml
version: 2
exclude:
  - step: metadata_connect
    exe: /opt/app/bin/region-probe    # kernel-reported executable path
```

All nine tests pass, review approves, and a new shadow period yields only the drill. Real precision is now $0/0$, which is **undefined**, not 100%. Promotion rests on the stated criteria being met, not on a proven precision. A final reviewed diff changes `mode: shadow` to `mode: alert`.

### Faded Example

A cloud rule links a role assumption to a later key creation by issued-key linkage.

```yaml
id: assumed-admin-creates-access-key
steps:
  - name: assume
    select: {action: AssumeRole, role: admin-ops}
  - name: create_key
    select: {action: CreateAccessKey}
    link: access_key_id equals assume.issued_key_id
correlate: {window_seconds: 900}
exclude:
  - step: assume
    caller_role: ci-deploy
```

```json
{"ref":"C1","ts":"2026-11-04T03:02:10Z","action":"AssumeRole","caller_user":"dev-mara","role":"admin-ops","issued_key_id":"ASIAEXAMPLE111","source_ip":"198.51.100.7"}
{"ref":"C2","ts":"2026-11-04T03:04:55Z","action":"CreateAccessKey","access_key_id":"ASIAEXAMPLE111","target_user":"backup-svc","source_ip":"198.51.100.7"}
```

> [!question] Fill the blanks
>
| Case | Records | Expect |
| --- | --- | --- |
| Attack | C1, C2 (confirmed unauthorised) | (1) ____, citing ____ |
| CI rotation | Same actions, caller role `ci-deploy` | (2) ____ |
| Read only | C1, then `ListUsers` with the issued key | (3) ____ |
| Other session | C1, then `CreateAccessKey` with a different key ID | (4) ____ |
| Denied attempt | C1, then C2 carrying `error_code: AccessDenied` | (5) ____ |
>
> (6) Shadow yields 5 matches: 1 unauthorised, 4 authorised rotations by a platform engineer. The exit criterion is that at least half of matches warrant action. Compute precision and decide.

> [!check]- Answer & Why
>
> 1. **Alert, citing C1 and C2.** C1 issued the key that C2 used, 165 seconds later.
> 2. **Quiet.** This case depends on the exclusion: without it, the records would match.
> 3. **Quiet.** The second step requires `CreateAccessKey`.
> 4. **Quiet.** Closeness in time is not enough; the key IDs must be linked.
> 5. **Alert, as written.** No selection or exclusion reads `error_code`. If the team wants attempts reported, keep this expectation and say "attempted" in the explanation. If not, change the rule to require success. The test forces an unstated choice into the open.
> 6. $1/(1+4) = 20\%$, below 50%. **Stay in shadow.** Investigate the rotations, propose a change with a matching quiet case, and confirm that the attack case still alerts.

### Boundary Conditions & Failure Modes

| Failure | Why green results mislead | Response |
| --- | --- | --- |
| Records typed by hand | They match your assumption about field names and values | Use captured records |
| Replay starts after field extraction | A change to the extraction code goes untested | Replay raw records through extraction and matching |
| Test runner has its own matching logic | You test a copy, not the live rule | Call the live matcher |
| A sensor stops sending | Saved records still replay perfectly | Run live drills; zero matches can mean a dead feed |
| Live state expires too early | A small replay holds everything in memory | Keep partial matches for the window plus the tolerated delivery delay; test that limit on the running pipeline |
| Rare legitimate job did not run during shadow | Shadow shows only what occurred | Add a quiet case and review the rule when it appears |
| Hash or IP blocklist passes its attack replay | The test proves the rule matches that one value, not that the detection lasts | Treat indicator rotation as expected; prefer behavior higher on the Pyramid of Pain |
| A new log source is added | More records do not help if the fields a rule reads are absent or renamed | Test the field mapping into the common schema |

**Alerting is not automatic response.** Promotion lets the rule notify a person. Do not wire a first match to shutting down the host: running processes and open connections are evidence, and a shutdown discards them before anyone has established what happened.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: encrypted egress
>
> 
>
```yaml
id: bulk-upload-to-rare-destination
mode: shadow
select:
  action: net.flow
  direction: egress
  bytes_out_min: 50000000
  out_in_ratio_min: 10
  dest_host_count_max: 2
exclude:
  - sni: backup.example.org
```
>
> Confirmed exfiltration record:
>
> 
>
```json
{"ref":"F1","ts":"2026-11-10T23:41:00Z","host":"fin-12","action":"net.flow","direction":"egress","dst_ip":"203.0.113.88","dst_port":443,"sni":"files.example.net","bytes_out":734003200,"bytes_in":1048576,"dest_host_count":1}
```
>
> 1. Write one attack case and quiet cases for the size, ratio, rarity and exclusion conditions.
> 2. Shadow yields 8 matches: 7 are host `mkt-03` uploading video to an approved vendor at `upload.vendor.example`, and 1 is your drill. State the precision on real activity and the full path from here to live alerting.

> [!check]- Answer & Why  
> **1. Tests.** Each quiet case changes F1 so that only one condition blocks it.
>
| Case | Change from F1 | Expect | Why |
| --- | --- | --- | --- |
| Attack | None (ratio is 700) | Alert citing F1 | All conditions hold |
| Size | `bytes_out` 10,000,000; `bytes_in` 500,000 | Quiet | Ratio is 20, so only size fails |
| Ratio | `bytes_out` 100,000,000; `bytes_in` 80,000,000 | Quiet | Size holds, ratio is 1.25 |
| Rarity | `dest_host_count` 40 | Quiet | Only rarity fails |
| Exclusion | `sni` `backup.example.org` | Quiet | Keeping the count at 1 proves the exclusion does the work |
>
> If the backup record also had a host count of 40, deleting the exclusion would not fail any test.
>
> **2. Rollout.** Precision is $0/7 = 0$; the drill is excluded. Do not promote. Confirm the uploads with their owner. On a branch, exclude records matching both `host: mkt-03` and `sni: upload.vendor.example`. Save a captured upload as a quiet case and keep the attack case passing. Then: automated tests, review, merge, a new shadow period with a drill, labels for every match, and a reviewed change to `mode: alert` once the written criteria are met.

> [!question] Transfer: editing a rule that is already live  
> Version 2 of the web shell rule is alerting. A pull request renames the extracted field `parent_exe` to `parent_path` but does not edit the rule. Both attack cases fail and all seven quiet cases pass. A colleague says, "Most tests pass. Merge it, and put the fixed rule in shadow later." What do you do?

> [!check]- Answer & Why  
> **Block the merge.** The rule reads a field that no longer exists, so its first step can never match. Every quiet case passes for that reason alone. A rule that matches nothing passes all quiet cases; only attack cases expose it.
>
> Fix it without losing live alerting:
>
> - Have extraction emit **both** field names for the transition.
> - Keep version 2 alerting on `parent_exe`.
> - Add version 3, reading `parent_path`, with all tests, and run it in shadow.
> - Compare both versions' matches and investigate every difference. Include a drill that both should detect.
> - Promote version 3 through review, then retire version 2 and the old field.
>
> Moving the only working rule into shadow would leave nobody notified for this behavior.

### Retention Anchors

**Decision triggers**

- Changed a rule, exclusion or field extraction: replay every case.
- Found a false positive or a missed attack: save the captured records as a new case before fixing the rule.
- Ready to merge: that means ready for **shadow**, not for paging.

**Invariants**

- A suite needs both alert cases and quiet cases.
- Each condition and exclusion needs a case whose result depends on it.
- Tests and the live pipeline run the same matching code.
- Every rule change, including promotion, is a reviewed diff.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "It fired on the attack sample, so it is correct" | That rules out one false negative and no false positives |
| "All quiet cases pass" | A rule that can never match passes them too |
| "All tests are green, so go live" | Tests cover saved cases; shadow shows live matches |
| "Shadow was silent, so it is precise" | With no matches, precision is undefined, and the feed may be broken |
