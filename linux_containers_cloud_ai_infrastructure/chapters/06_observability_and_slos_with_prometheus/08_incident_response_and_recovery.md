## Incident Response and Recovery

### Advance Organizer

**Goal.** An alert interrupts you. You make users stop hurting, then work out why, and leave a record that makes a repeat less likely.

**Three terms used throughout:**

- A **page** is an alert urgent enough to interrupt a person immediately.
- An **incident** is a problem that is hurting users, or soon will, and needs someone now.
- A **mitigation** is an action that reduces the harm, whether or not it fixes the underlying fault.

**What you already have:**

- **Rollouts and rollbacks (ch04.it06):** a Deployment replaces Pods gradually and can return to an earlier revision of its Pod template.
- **Diagnosing a workload (ch04.it09):** you move from object status, to events, to current and previous container logs.
- **Golden signals (ch06.it05):** metrics show *that* something is wrong, while logs and traces help show *where*.
- **Burn-rate alerts (ch06.it07):** a page fires when the error budget is being spent much faster than the SLO allows.

**When this procedure applies:** users are being harmed *now*. If nothing is harming users or about to, investigate at normal speed instead.

**What is new here:** mitigate before full diagnosis, runbooks, and blameless review.

---

> [!question] Entry Prediction  
> At 14:02 you are paged: 5% of requests to `checkout-api` are failing. A new release went out 18 minutes earlier. A teammate says: "Don't touch anything until we know the root cause. If we roll back, we lose the evidence."
>
> What happens if you follow this advice? Is any part of the worry correct? (A **root cause** here means the underlying reason the failure happens.)

> [!check]- Answer & Why  
> Users keep failing for as long as the investigation takes, and you cannot know in advance how long that will be.
>
> The advice mixes up two questions. "What can I undo to stop the harm?" often needs very little knowledge: a change happened, then errors began. "Exactly how did that change cause errors?" can take much longer.
>
> The worry about evidence is partly correct. Rolling back deletes the new Pods, and their local logs go with them. The remedy is to spend about a minute saving evidence and *then* roll back. It is not to leave users broken while you investigate.

---

### Conceptual Why + Worked Example

#### Why mitigation comes first

Harm grows with time. For a steady error ratio and steady traffic:

$$
\text{burn rate}=\frac{\text{observed error ratio}}{1-\text{SLO target}}
$$

$$
\text{fraction of 30-day budget used}=\text{burn rate}\times\frac{\text{minutes elapsed}}{43{,}200}
$$

The number 43,200 is the count of minutes in 30 days. With a 99.9% SLO and 5% errors, the burn rate is $0.05/0.001=50$. Every extra minute spends budget 50 times faster than planned.

This gives the first new idea, **mitigate before full diagnosis**: once you have enough evidence to choose a *safe* action that reduces harm, take it, and finish explaining the failure afterward.

"Safe" has a test. Ask four questions before acting:

| Question | Why it matters |
| --- | --- |
| Does the evidence point to this action? | A random change adds a second unknown. |
| Can I undo it? | A wrong guess must be recoverable. |
| What else could it break? | The cure must not be worse than the fault. |
| Can I tell within minutes whether it worked? | Otherwise you are waiting blind. |

```mermaid
flowchart TD
    P["Page arrives: start a timeline"] --> I["Measure user impact"]
    I --> C["Ask what changed"]
    C --> Q{"Safe mitigation that fits the evidence?"}
    Q -- "yes" --> S["Save quick evidence"]
    S --> M["Make one change and predict the result"]
    Q -- "no" --> D["Diagnose for a set time, then call for help"]
    D --> Q
    M --> V{"Did the user-facing signal recover?"}
    V -- "no" --> U["Undo the change if appropriate"]
    U --> D
    V -- "yes" --> R["Repair leftover damage"]
    R --> F["Explain causes in a blameless review"]
```

#### The page comes with a runbook

The page links to this document:

```text
RUNBOOK: CheckoutFastBurn
Meaning: burn rate is above 14.4 over BOTH the last 1 hour and 5 minutes.
SLO: 99.9% of requests succeed, over 30 days.

First checks (aim: 5 minutes)
  1. Error ratio by route.
  2. Recent changes: releases, ConfigMaps, Terraform applies.

Mitigations
  A. Errors began after a release, and the release did not
     change stored data formats  -> roll back.
  B. Errors come only from Pods on one node -> cordon, then drain.
  C. The payments service itself is down -> page its on-call person.

Recovered when: order errors stay below 0.1% and the alert clears.
Get help if: no mitigation fits after 10 minutes, or data may be wrong.
```

A **runbook** is a written procedure, prepared in calm conditions, for a specific alert or task. It tells a tired person what to check, what actions are allowed, how to confirm success, and when to stop and get help. It supports judgment but does not replace it: each action has a condition that you must check.

#### Worked trace

Assume the service handles 200 requests per second in the namespace `shop`.

**Step 1: Acknowledge and start a timeline.**

Write `14:02 page received; I am handling it`.

*Why:* others know someone is working on it, and times written now are more reliable than times remembered tomorrow.

**Step 2: Measure the impact.**

```promql
sum by (route) (rate(http_requests_total{service="checkout-api", code=~"5.."}[5m]))
/
sum by (route) (rate(http_requests_total{service="checkout-api"}[5m]))
```

The result shows `/orders` at `1.0` (100% failing). Other routes show no errors. Orders are 5% of all requests.

*Why:* "5% errors" sounds mild. Splitting by label shows that **every order is failing**, about 10 failed attempts per second.

**Step 3: Ask what changed.**

```console
$ kubectl -n shop get rs -l app=checkout-api
NAME                     DESIRED   CURRENT   READY   AGE
checkout-api-6b9f7c8d4   0         0         0       6d
checkout-api-7d4c5b9f6   4         4         4       18m

$ kubectl -n shop logs deploy/checkout-api --tail=1
{"level":"error","route":"/orders","msg":"payments call failed",
 "error":"lookup payment.shop.svc.cluster.local: no such host"}
```

*Why:* a new ReplicaSet appeared 18 minutes ago, matching the start of the errors. The log adds a clue: a DNS name cannot be found. The `logs deploy/...` form reads only one Pod, which is enough for a clue but not for a full record.

Notice that all four new Pods are `READY`. Ready means the readiness probe passed, not that orders work.

**Step 4: Check that the mitigation is safe.**

```console
$ kubectl -n shop rollout history deployment/checkout-api
REVISION  CHANGE-CAUSE
6         release 2.4.1
7         release 2.5.0
```

The release notes show no change to stored data formats. Revision 6 ran for six days. This satisfies runbook action A.

*Why:* "go back" is safe only if the old code can still work with the world as it is now.

**Step 5: Save evidence, with a one-minute limit.**

```bash
mkdir -p evidence
kubectl -n shop logs -l app=checkout-api --since=20m --tail=-1 --prefix > evidence/logs.txt
kubectl -n shop get deployment checkout-api -o yaml > evidence/deploy-rev7.yaml
kubectl -n shop get events --sort-by=.lastTimestamp > evidence/events.txt
```

*Why:* the rollback will delete these Pods, and Kubernetes keeps events only briefly (one hour by default). `--tail=-1` requests all matching lines, because selecting by label otherwise returns only the last few per Pod.

**Step 6: Make one change and predict its effect.**

Write: `14:08 rolling back to revision 6; expect order errors near zero within 3 minutes`.

```bash
kubectl -n shop rollout undo deployment/checkout-api --to-revision=6
kubectl -n shop rollout status deployment/checkout-api
```

*Why:* a written prediction can be proven wrong. If you change three things at once, you cannot tell which one helped or harmed. After the undo, the old template appears in history as revision 8.

**Step 7: Verify using what users experience.**

At 14:11 the order error ratio over a `[1m]` window is zero. By about 14:15 the 5-minute window is clean and the alert clears.

*Why:* a successful rollout only says the Pods were replaced. The 1-hour burn rate is still high at 14:15 because it remembers the earlier errors. The alert clears because it requires *both* windows.

Then stop the bad version from returning: pause automatic releases and revert the change in the source repository.

**Step 8: Repair leftover damage, then finish the diagnosis.**

Here the DNS lookup failed, so no request reached payments and no charge was half-completed. Support still needs to know that order attempts failed. In other incidents, check for partial failures before retrying anything, and retry only operations that are idempotent.

Now diagnose calmly:

```console
$ kubectl -n shop rollout history deployment/checkout-api --revision=7 | grep -A1 PAYMENTS_URL
      PAYMENTS_URL: http://payment.shop.svc.cluster.local
```

The Service is named `payments`, so the URL is missing an `s`. In this example the value is written directly in the Pod template, which is why the rollback restored the correct one.

**What the speed bought:** errors ended at about 14:09, using $50\times 25/43{,}200\approx 2.9\%$ of the budget. Had you diagnosed until 14:42 before rolling back, the total would be about $50\times 58/43{,}200\approx 6.7\%$, with roughly 20,000 more failed order attempts.

#### The review: why "human error" is not enough

Compare two write-ups of the same incident.

| Weak | Useful |
| --- | --- |
| "Root cause: Sam typed the wrong URL." | "A wrong hostname could reach all Pods without any check detecting it." |
| "Action: be more careful." | "Action: test a real order path during release, and halt on failure." |

A **blameless review** is a written study of an incident that asks how the system let reasonable actions lead to harm. It assumes people acted sensibly given what they could see. It includes the impact, the timeline, what contributed, what helped, and follow-ups that each have an owner and a due date.

"Human error" stops the inquiry too early. People will keep making typos. The useful question is why this typo became an outage.

```mermaid
flowchart TD
    A["Wrong hostname typed"] --> B["Review approved it: no automated check"]
    B --> C["Readiness probe passed: it only tested that the process answered"]
    C --> D["Rollout replaced all 4 Pods"]
    D --> E["Every order failed"]
    E --> G["Harm lasted until the page and rollback"]
```

Each link is a chance to intervene:

| Contributing factor | Follow-up | Owner / due |
| --- | --- | --- |
| Nothing validated the URL | Check configured hostnames before release | Sam / Jan 8 |
| Probe could not detect broken orders | Run a test order with no real charge during release | Lee / Jan 15 |
| Page took 18 minutes | Watch order errors automatically for 10 minutes after each release | Ana / Jan 15 |

Be careful with the tempting fix of making the readiness probe call payments. If payments goes down, every checkout Pod could become unready, including the parts that do not need payments.

Blameless does not mean vague. The review still records that Sam's change contained the typo. It does not treat that fact as the explanation.

---

### Faded Example

**New incident.** It is 10:45. `search-api` has a 99.9% SLO. Its error ratio has been a steady 2% since about 10:00, and you were just paged. It has six Pods. No release or configuration change happened in three days. Metrics by Pod show errors from only two Pods, and this command shows where they run:

```console
$ kubectl -n search get pods -o wide
# (relevant columns only)
NAME               READY   NODE
search-api-...-a   1/1     node-3   <- errors
search-api-...-b   1/1     node-3   <- errors
search-api-...-c   1/1     node-1
search-api-...-d   1/1     node-1
search-api-...-e   1/1     node-2
search-api-...-f   1/1     node-2
```

> [!question] Fill step 1: impact  
> What is the burn rate, and how much of the 30-day budget has been used by 10:45?

> [!check]- Answer & Why  
> Burn rate is $0.02/0.001=20$. Budget used is $20\times45/43{,}200\approx 2.1\%$.
>
> This is slower than the worked example but still far above a sustainable rate of 1. A full 30-day budget would last only 1.5 days at this speed.

> [!question] Fill step 2: hypothesis and mitigation  
> What do you suspect? Should you roll back? Name the action, and one thing to check *before* taking it.

> [!check]- Answer & Why  
> Suspect `node-3`: both failing Pods share it, and the four Pods elsewhere run the same version without errors. Do not roll back, because no release matches the start time.
>
> Cordon `node-3` so nothing new is scheduled there, then drain it so its Pods are recreated elsewhere.
>
> Check first that `node-1` and `node-2` have enough allocatable capacity for the replacements, judged by resource requests. Otherwise the new Pods stay `Pending` and you have traded a 2% error ratio for less serving capacity. Also check what else runs on `node-3`, since a drain affects all of it.

> [!question] Fill step 3: commands  
> Write the commands, including evidence capture. Assume the node also runs one-per-node agents managed by a DaemonSet, which `drain` must be told to leave in place.

> [!check]- Answer & Why
>
> 
>
```bash
kubectl -n search logs search-api-...-a > a.log
kubectl -n search logs search-api-...-b > b.log
kubectl describe node node-3 > node-3.txt
kubectl cordon node-3
kubectl drain node-3 --ignore-daemonsets
```
>
> Capture comes first because draining deletes the Pods. Cordon alone would not help: it stops new placements but leaves the failing Pods running. Drain respects any PodDisruptionBudget, so it may wait. That is a protection to understand, not to bypass in a hurry.

> [!question] Fill step 4: verification  
> Both replacement Pods are `Ready`. Is the incident over?

> [!check]- Answer & Why  
> Not yet. Check that the service-wide error ratio has fallen and stays low, and that the alert clears. `Ready` only reports the probe result.
>
> Keep `node-3` cordoned while you diagnose it. The mitigation moved work away from the fault and did not repair the node.

---

### Boundary Conditions & Failure Modes

"Mitigate first" does **not** mean "change something immediately." These cases change the action:

| Situation | Why the obvious move fails | Better move |
| --- | --- | --- |
| The new release changed stored data formats | Old code may misread new data | Fix forward (release a correction), or stop the affected writes |
| A ConfigMap or Secret's *contents* changed | `rollout undo` restores the Pod template, not those contents | Restore the value itself, then restart Pods if they need it |
| A cloud resource changed | A Deployment rollback cannot touch it | Restore it through reviewed Terraform |
| An outside dependency is down | Your previous version needs it too | Contact its owner and limit the affected feature if a tested way exists |
| Data is being corrupted | Staying "available" creates more damage | Stop the writes, even though users see errors |
| A Pod may be compromised by an attacker | Deleting it destroys evidence; leaving it connected is risky | Restrict its traffic with a network policy and get security help |
| No recent change is visible | "Nothing changed" may only mean "nothing I looked at" | Narrow by route, Pod, node, and zone; check expiry of certificates |

Runbooks fail too. They go stale when systems change. If what you see does not match the runbook's conditions, stop following it, call for help, and fix the runbook afterward.

A restart can hide a fault without removing it. If memory use climbs until containers are OOM-killed, restarting buys time and the climb begins again. Record it as temporary and keep the follow-up open.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> `quote-api` (namespace `quotes`) has a 99.5% SLO. Twenty minutes ago someone changed `UPSTREAM_TIMEOUT_MS` in ConfigMap `quote-api-config` from `"2000"` to `"200"` and ran `kubectl rollout restart`. The Pods read it as an environment variable. Errors have been 30% ever since, mostly timeouts. No stored data is involved.
>
> 1. Calculate the burn rate and the budget used so far.
> 2. A teammate suggests `kubectl rollout undo`. Predict the result.
> 3. Give your mitigation, your written prediction, and how you verify it.
> 4. Write a four-line timeline and two follow-ups. Use 09:00 for the change and assume you are paged at 09:20.

> [!check]- Answer & Why  
> **1.** Burn rate is $0.30/0.005=60$. Budget used is $60\times20/43{,}200\approx 2.8\%$.
>
> **2.** The errors continue. The undo restores an earlier Pod template and creates new Pods, but they read the ConfigMap as it is *now*, still `200`.
>
> **3.** Save logs first, then restore the value and restart:
>
> 
>
```bash
kubectl -n quotes logs -l app=quote-api --since=25m --tail=-1 --prefix > quote.log
kubectl -n quotes patch configmap quote-api-config --type merge \
  -p '{"data":{"UPSTREAM_TIMEOUT_MS":"2000"}}'
kubectl -n quotes rollout restart deployment/quote-api
kubectl -n quotes rollout status deployment/quote-api
```
>
> The label `app=quote-api` is an assumption; confirm it on the Pods. The restart is needed because environment variables in running containers do not change. Prediction: "timeout errors return to normal within a few minutes of the rollout finishing." Verify with the error ratio and the alert, not only Pod status. Also correct the value in its source repository.
>
> **4.** Example timeline: `09:00 timeout changed and Pods restarted`; `09:20 page received`; `09:23 value restored, restart begun, errors expected to fall`; `09:28 errors at normal level, alert clear`. The later times are illustrative.
>
> Follow-ups, each with an owner and date: release configuration changes gradually with an automatic stop on rising errors; check timeout values against measured upstream latency percentiles before release.

> [!question] Transfer: a different kind of system  
> A service on virtual machines uploads files to object storage. After a Terraform apply, every upload fails with "access denied." The apply removed the write permission from the service's role.
>
> You revert the code change and run `terraform plan`. It shows the permission being restored **and a database being replaced**, for reasons you do not yet understand.
>
> A teammate says: "Give the role administrator access, and write in the review that Ravi caused this by being careless."
>
> What do you do, and how do you answer both suggestions?

> [!check]- Answer & Why  
> **Do not apply that plan.** Replacing a database can destroy data, which is far worse than failed uploads and may be impossible to undo.
>
> Make the narrowest repair: restore only the removed write permission, on that bucket, for that role. If you must do this by hand, record it in the timeline. Then make the code match, or a later apply may remove the permission again (drift). Investigate the database replacement separately before anyone applies.
>
> Verify by watching upload success, then find out which uploads failed and whether they can safely be retried.
>
> **Administrator access** breaks least privilege: it restores uploads while greatly widening what a mistake or attacker could damage, and temporary grants are easily forgotten.
>
> **"Ravi was careless"** explains nothing you can engineer against. Ask instead: did the plan show the removal clearly? Did review require someone to check permission changes? Why did no test upload run after the apply? Each question can produce a follow-up.

---

### Retention Anchors

**Decision triggers**

| When you notice | Do this |
| --- | --- |
| A page | Acknowledge, start a timeline, measure user impact |
| Errors start right after a change | Check whether undoing that exact change is safe |
| Failures share one node or Pod | Move traffic or work away from it |
| You are about to delete or restart something | Save the quick evidence first |
| No safe action is apparent within the runbook's limit | Call for help |

**Invariants (always true)**

- Mitigation and explanation are separate jobs.
- One change at a time, with a predicted result.
- Recovery is judged by what users experience.
- The incident is not finished until leftover damage is checked and follow-ups have owners.

**Common error traps**

- "We must know the root cause before touching anything." You need enough evidence for a safe action, not a complete explanation.
- "The cause was human error." Ask why the system let the error cause harm.
- "Rollback undoes everything." It does not restore ConfigMap contents, cloud resources, or data.
- "The Pods are Ready, so we have recovered." A probe tests only what it was written to test.
