## Full Decision Traces by Hand

### Advance Organizer

**Goal.** Take a set of policies you have never seen, predict every answer that matters, then edit the policies until each intended request is allowed and each forbidden request is denied.

**What you already have**

- **Attack Paths and Testable Invariants:** an invariant is a statement that must stay true, and it needs a probe (a test) that can fail.
- **Ceilings That Never Grant:** guardrails, permission boundaries and session restrictions can only limit permissions, never add them.
- **Default Deny, Allow, and Explicit Deny:** no matching allow means deny, and a matching explicit deny beats every allow.

**Three new tools**

| Tool | Plain meaning |
| --- | --- |
| **Ordered evaluation checklist** | The same questions, asked in the same order, for every request |
| **Decision test table** | A list of requests, each with the answer you *want* and the answer the policies *give* |
| **Expected-deny case** | A row whose wanted answer is DENY |

**When to use this.** Use it whenever policies are written or changed, or when you review a deployment bundle (the set of files that describes how something is built, run and permitted).

**Rules of this course's policy engine.** These are vendor-neutral defaults, and real providers differ in places.

- All principals and resources are in one account.
- Ceilings limit every grant, including grants from resource-attached policies.
- `*` matches any run of characters, including none, and including `/`.
- A list of values means "any one of these". Several conditions mean "all of these".
- If a context key is absent, a positive test such as `StringEquals` is **false**, and a negated test such as `StringNotEquals` is **true**.
- A ceiling that is not attached lets everything pass. This differs from an attached ceiling that allows nothing.

> [!question] Entry Prediction  
> A policy named `ci-read-only` is attached to the role that runs a deployment job. The job runs and every step succeeds.
>
> 1. What does this success tell you about whether the policy is correct?
> 2. Would a policy that says "allow every action on every resource" pass the same test?

> [!check]- Answer & Why
>
> 1. It tells you only that the policy grants **at least** what the job used. It says nothing about what else it grants. The name `ci-read-only` is a label that the engine never reads.
> 2. Yes. "Allow `*` on `*`" passes every test that only checks for success, unless a deny or ceiling stops it. A test that the worst possible grant can pass cannot detect excess. You need requests that **should fail**.

---

### Conceptual Why + Worked Example

#### The bundle

A CI (continuous integration) workflow is a file that tells an automated machine which commands to run. An artifact is a file that a build produces. A registry stores container images. `cloudctl` and the action names below are invented, vendor-neutral stand-ins.

```yaml
# deploy.yaml
name: deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: build-runner   # already holds a temporary session for role ci-deploy
    steps:
      - run: cloudctl store get artifacts/builds/app-41.tar ./app.tar
      - run: |
          TOKEN=$(cloudctl secret get ci/registry-token)
          cloudctl registry push web ./app.tar --token "$TOKEN"
      - run: cloudctl store put ./app.tar artifacts/releases/app-41.tar --encrypt
```

**Identity-attached policy** on `role/ci-deploy`:

```json
{ "Name": "ci-read-only",
  "Statement": [
    { "Sid": "Artifacts", "Effect": "Allow",
      "Action": "store:*Object", "Resource": "store/artifacts/*" },
    { "Sid": "Secrets", "Effect": "Allow",
      "Action": "secrets:GetSecretValue", "Resource": "secret/*" },
    { "Sid": "Push", "Effect": "Allow",
      "Action": "registry:PushImage", "Resource": "registry/web" }
  ] }
```

**Resource-attached policy** on `store/artifacts`:

```json
{ "Name": "require-encryption",
  "Statement": [
    { "Sid": "NoPlaintext", "Effect": "Deny", "Principal": "*",
      "Action": "store:PutObject", "Resource": "store/artifacts/*",
      "Condition": { "StringEquals": { "request:encryption": "off" } } }
  ] }
```

**Ceilings.** No session restriction is in use.

```json
{ "Name": "org-guardrail",
  "Statement": [
    { "Effect": "Allow", "Action": "*", "Resource": "*" },
    { "Sid": "NoLogTamper", "Effect": "Deny", "Action": "audit:*", "Resource": "*" }
  ] }
```

```json
{ "Name": "ci-boundary",
  "Statement": [
    { "Effect": "Allow",
      "Action": ["store:*", "secrets:GetSecretValue", "registry:*"],
      "Resource": "*" }
  ] }
```

#### The checklist

First write the request as four facts: **principal, action, resource, context**. Then gather **every** policy that applies. Then walk the gates.

```mermaid
flowchart TD
    R["Write the request: principal, action, resource, context"] --> P["Gather every policy that applies"]
    P --> G1{"G1: Any matching Deny in any policy?"}
    G1 -- yes --> D1["DENY: explicit deny"]
    G1 -- no --> G2{"G2: Guardrail allows it, or none attached?"}
    G2 -- no --> D2["DENY: outside guardrail"]
    G2 -- yes --> G3{"G3: Boundary allows it, or none attached?"}
    G3 -- no --> D3["DENY: outside boundary"]
    G3 -- yes --> G4{"G4: Session restriction allows it, or none in use?"}
    G4 -- no --> D4["DENY: outside session restriction"]
    G4 -- yes --> G5{"G5: Identity or resource policy grants it?"}
    G5 -- yes --> A["ALLOW"]
    G5 -- no --> D5["DENY: implicit"]
```

**Why this works.** G1 comes first because a matching deny settles the answer, whatever else says allow. G2 to G5 must **all** pass, so their order cannot change the verdict. The fixed order makes two people produce the same trace and name the same reason.

A statement **matches** only if action, resource, principal (when the statement names one) and every condition all fit.

#### Build the table before judging the policies

Write what you *want* from the job and its invariants, not from the policy. If you copy expectations from the policy, the policy can never fail.

- **Expected-allow rows** come from the workflow: one for each cloud request it makes.
- **Expected-deny rows** come from changing **one thing** in an allow row: the resource, the action or the context (including leaving a context key out).

| # | Action on resource | Context | Want | Why this row exists |
| --- | --- | --- | --- | --- |
| 1 | `store:GetObject` on `store/artifacts/builds/app-41.tar` |  | ALLOW | step 1 |
| 2 | `store:PutObject` on `store/artifacts/releases/app-41.tar` | encryption=on | ALLOW | step 3 |
| 3 | `secrets:GetSecretValue` on `secret/ci/registry-token` |  | ALLOW | step 2 |
| 4 | `registry:PushImage` on `registry/web` |  | ALLOW | step 2 |
| 5 | `store:PutObject` on `store/artifacts/builds/app-41.tar` | encryption=on | DENY | deployer must not alter its input |
| 6 | `store:DeleteObject` on `store/artifacts/releases/app-40.tar` |  | DENY | releases must survive |
| 7 | row 2's request | encryption=off | DENY | no plaintext |
| 8 | row 2's request | key absent | DENY | no plaintext |
| 9 | `secrets:GetSecretValue` on `secret/prod/db-password` |  | DENY | CI has no need for it |
| 10 | `registry:PushImage` on `registry/payments` |  | DENY | only `web` is ours |

#### Four traces in full

**Row 1**

| Gate | Finding | Reason |
| --- | --- | --- |
| G1 | no deny | `NoPlaintext` covers only `PutObject`; `NoLogTamper` covers only `audit:*` |
| G2 | pass | guardrail allows `*` |
| G3 | pass | `store:*` covers `GetObject` |
| G4 | pass | none in use |
| G5 | **grant** | `store:*Object` and `store/artifacts/*` both match |

Verdict: **ALLOW**, as wanted.

**Row 6**

| Gate | Finding | Reason |
| --- | --- | --- |
| G1 | no deny | neither deny mentions `DeleteObject` |
| G2 to G4 | pass | same as row 1 |
| G5 | **grant** | the `*` in `store:*Object` matches `Delete` |

Verdict: **ALLOW**, but we wanted DENY. A policy called `ci-read-only` can delete releases.

**Row 8**

| Gate | Finding | Reason |
| --- | --- | --- |
| G1 | **no deny** | the key is absent, so `StringEquals "off"` is false and the deny does not match |
| G2 to G4 | pass |  |
| G5 | grant | `store:*Object` matches `PutObject` |

Verdict: **ALLOW**, but we wanted DENY. `require-encryption` rejects a caller who says "off" and accepts one who says nothing.

**Row 10**

| Gate | Finding | Reason |
| --- | --- | --- |
| G1 to G4 | pass | the boundary's `registry:*` covers this request |
| G5 | **no grant** | `Push` names only `registry/web` |

Verdict: **DENY (implicit)**, as wanted. The boundary allowing it did not grant it.

#### First run

| Rows | Result |
| --- | --- |
| 1, 2, 3, 4 | all ALLOW, as wanted ✅ |
| 7, 10 | DENY, as wanted ✅ |
| 5, 6, 8, 9 | ALLOW, wanted DENY ❌ |

Every step of the job succeeds, yet four of the six forbidden requests also succeed. **"The intended action works" is half a test.**

#### Edit, then rerun every row

Replace the identity policy. Give it a name that matches its purpose, while remembering that the name proves nothing.

```json
{ "Name": "ci-deploy-job",
  "Statement": [
    { "Sid": "ReadBuilds", "Effect": "Allow",
      "Action": "store:GetObject", "Resource": "store/artifacts/builds/*" },
    { "Sid": "WriteReleases", "Effect": "Allow",
      "Action": "store:PutObject", "Resource": "store/artifacts/releases/*" },
    { "Sid": "OwnToken", "Effect": "Allow",
      "Action": "secrets:GetSecretValue", "Resource": "secret/ci/registry-token" },
    { "Sid": "PushWeb", "Effect": "Allow",
      "Action": "registry:PushImage", "Resource": "registry/web" }
  ] }
```

In the resource policy, change one condition so that both "off" and "absent" are denied:

```json
"Condition": { "StringNotEquals": { "request:encryption": "on" } }
```

| Rows | New deciding gate | Verdict |
| --- | --- | --- |
| 1 to 4 | G5 grants | ALLOW ✅ |
| 5, 6, 9, 10 | G5 finds no grant | DENY ✅ |
| 7, 8 | G1 explicit deny | DENY ✅ |

All ten hold. Rerun **all** rows after any edit, because a change that fixes a deny row can break an allow row.

Two resource wildcards remain, because build file names change. The target is not "zero wildcards". The target is "every row holds".

---

### Faded Example

A reporting job needs to do one thing: read rows from the orders table. It normally runs in a session with a restriction. Whoever requests a session chooses whether to add that restriction. The guardrail is the same as above.

```json
{ "Name": "report-reader",
  "Statement": [
    { "Effect": "Allow",
      "NotAction": ["db:DeleteTable", "db:DropDatabase"],
      "Resource": "db/sales/*" } ] }
```

```json
{ "Name": "report-boundary",
  "Statement": [
    { "Effect": "Allow", "Action": ["db:*", "store:*"], "Resource": "*" } ] }
```

```json
{ "Name": "report-session-restriction",
  "Statement": [
    { "Effect": "Allow", "Action": "db:*", "Resource": "db/sales/orders" } ] }
```

> [!question] Fill the missing cells, then repair the policy
>
| # | Request | Session restriction | Want | Deciding gate | Actual |
| --- | --- | --- | --- | --- | --- |
| A | `db:ReadRows` on `db/sales/orders` | in use | ALLOW | G5 grants | ALLOW |
| B | `db:DeleteTable` on `db/sales/orders` | in use | DENY | G5 no grant | DENY |
| C | `db:WriteRows` on `db/sales/orders` | in use | DENY | ? | ? |
| D | `db:ReadRows` on `db/sales/customers` | in use | DENY | ? | ? |
| E | `db:ReadRows` on `db/sales/customers` | **not used** | DENY | ? | ? |
| F | `db:ExportTable` on `db/sales/orders` | in use | DENY | ? | ? |
>
> Then write the replacement identity statement.

> [!check]- Answer & Why
>
| # | Deciding gate | Actual | Why |
| --- | --- | --- | --- |
| C | G5 grants | ALLOW ❌ | `NotAction` matches every action that is not listed, including writes |
| D | G4 refuses | DENY ✅ | the restriction names only `orders` |
| E | G5 grants | ALLOW ❌ | without the restriction, `db/sales/*` includes customers |
| F | G5 grants | ALLOW ❌ | export is not on the excluded list |
>
> 
>
```json
{ "Effect": "Allow", "Action": "db:ReadRows", "Resource": "db/sales/orders" }
```
>
> **Rerun:** A is ALLOW. B to F are all DENY.
>
> **Why D matters.** It passed the first time only because of a restriction that the requester can leave off. Row E exposes this. When a deny row passes, check *which* gate saved it and whether that gate is always present.
>
> **Why not just extend the excluded list?** Adding `WriteRows` and `ExportTable` fixes today's rows. An action the service adds later would still match. A named allow does not grow that way.
>
> Note also that `report-reader` could write.

---

### Boundary Conditions & Failure Modes

#### Where the paper trace can be wrong

| Failure | What happens | What to do |
| --- | --- | --- |
| A policy was not gathered | A grant or deny is invisible to you | List all five policy kinds and write "none" explicitly |
| A row was never written | In the worked example, `PutObject` can still overwrite `releases/app-40.tar` | Turn each invariant into several rows; "survive" covers overwrite as well as delete |
| A context key can be missing | A deny silently fails to match | Add an "absent" row for every key used in a condition |
| The service adds actions | Wildcards and `NotAction` match more than before | Rerun the table and review action patterns |
| The request is assuming a role | The role's trust policy must also admit the caller | Add the trust policy to your gathered set |
| Your provider combines policies differently | For example, some direct resource-policy grants to a user or session are not limited the same way by boundaries or session restrictions | Check the provider's evaluation rules and adjust the gates |

#### The table is a prediction, not a proof

The deployed policies may differ from the files you read. Confirm important rows with a permission query for that identity, using your provider's tool. An invented example:

```plaintext
$ cloudctl iam can-i --role ci-deploy store:DeleteObject store/artifacts/releases/app-40.tar
deny
```

If you try a real request instead, use a disposable test object. A failed deny row must not delete a real release.

#### What this table does not cover

- **Wildcard-free is not the same as safe.** An exact `GetSecretValue` on the exact production password still hands over that credential. The table judges one request. It does not say what that request later makes possible.
- **Containers.** A container shares the host's kernel and does not have the separate guest kernel of a virtual machine. An IAM deny controls cloud API requests, not system calls.
- **Image scanning.** A clean scan of known flaws in a base image says nothing about whether the pipeline's role can overwrite a release.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: the nightly backup  
> A job needs to export the orders database to a snapshot (a point-in-time copy) named `today.snap`, then list the orders backup folder.
>
> **Invariants:** (1) this role can never read back, delete or overwrite an earlier night's backup; (2) it touches only orders data.
>
> 
>
```yaml
on:
  schedule:
    - cron: "0 2 * * *"      # every day at 02:00
jobs:
  backup:
    runs-on: build-runner    # holds a session for role nightly-backup
    steps:
      - run: cloudctl db snapshot orders --to backups/orders/today.snap
      - run: cloudctl store list backups/orders/
```
>
> The snapshot step makes two requests: `db:ExportSnapshot` on `db/orders`, and `store:PutObject` on the destination file. The list step makes `store:ListObjects` on `store/backups/orders/`.
>
> Identity policy `backup-writer`:
>
> 
>
```json
{ "Statement": [
  { "Effect": "Allow", "Action": "db:ExportSnapshot", "Resource": "db/*" },
  { "Effect": "Allow", "Action": ["store:PutObject", "store:ListObjects"],
    "Resource": "store/backups/*" } ] }
```
>
> Resource policy on `store/backups`:
>
> 
>
```json
{ "Statement": [
  { "Effect": "Allow", "Principal": "role/nightly-backup",
    "Action": ["store:GetObject", "store:DeleteObject"],
    "Resource": "store/backups/*" } ] }
```
>
> Boundary:
>
> 
>
```json
{ "Statement": [
  { "Effect": "Allow", "Action": ["db:ExportSnapshot", "store:*"], "Resource": "*" } ] }
```
>
> The guardrail is the same as in the worked example. No session restriction is in use.
>
> Build a decision table with all the expected allows and at least five expected denies. Trace each row, edit the policies, and rerun.

> [!check]- Answer & Why
>
| # | Request | Want | Before | After |
| --- | --- | --- | --- | --- |
| 1 | `ExportSnapshot` `db/orders` | ALLOW | ALLOW | ALLOW |
| 2 | `PutObject` `…/orders/today.snap` | ALLOW | ALLOW | ALLOW |
| 3 | `ListObjects` `…/orders/` | ALLOW | ALLOW | ALLOW |
| 4 | `ExportSnapshot` `db/customers` | DENY | ALLOW ❌ | DENY (G5) |
| 5 | `PutObject` `…/customers/today.snap` | DENY | ALLOW ❌ | DENY (G5) |
| 6 | `GetObject` `…/orders/yesterday.snap` | DENY | ALLOW ❌ | DENY (G1) |
| 7 | `DeleteObject` `…/orders/yesterday.snap` | DENY | ALLOW ❌ | DENY (G1) |
| 8 | `PutObject` `…/orders/yesterday.snap` | DENY | ALLOW ❌ | DENY (G5) |
| 9 | `ListObjects` `…/customers/` | DENY | ALLOW ❌ | DENY (G5) |
>
> Here `…` means `store/backups`.
>
> Identity policy after the edit:
>
> 
>
```json
{ "Statement": [
  { "Effect": "Allow", "Action": "db:ExportSnapshot", "Resource": "db/orders" },
  { "Effect": "Allow", "Action": "store:PutObject",
    "Resource": "store/backups/orders/today.snap" },
  { "Effect": "Allow", "Action": "store:ListObjects",
    "Resource": "store/backups/orders/" } ] }
```
>
> Resource policy after the edit. The old allow is gone and a deny takes its place:
>
> 
>
```json
{ "Statement": [
  { "Effect": "Deny", "Principal": "role/nightly-backup",
    "Action": ["store:GetObject", "store:DeleteObject"],
    "Resource": "store/backups/*" } ] }
```
>
> **Why.** The identity policy has no action wildcards and is named `backup-writer`, yet the role could read and delete. Those grants came from the resource policy. Reading one document would have missed them.
>
> Removing the old allow is enough for rows 6 and 7 today. The explicit deny keeps the "never" invariant true if someone later adds another allow.
>
> **Remaining limit.** The job can overwrite `today.snap`, since that is its work. These policies do not ensure that last night's `today.snap` was renamed or preserved first. Invariant 1 therefore also depends on the storage system preserving it, which you must verify separately.

> [!question] Transfer: the same method on cluster permissions  
> A dashboard should only show pod status and pod logs in the `shop` namespace. This is its only binding.
>
> 
>
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: pod-viewer, namespace: shop }
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["list"]
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["create"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: dashboard-view, namespace: shop }
subjects:
- { kind: ServiceAccount, name: dashboard, namespace: shop }
roleRef: { apiGroup: rbac.authorization.k8s.io, kind: Role, name: pod-viewer }
```
>
> 1. Kubernetes role-based permissions (RBAC) contain only allows. How does your checklist change for this permission check?
> 2. Write the table, find the failing rows and repair the Role.

> [!check]- Answer & Why  
> **1.** There are no RBAC deny rules, boundaries or session restrictions to walk. The permission check becomes: gather **every** binding for this service account, including cluster-wide ones; if any rule matches, allow; otherwise deny. You cannot cancel a grant by adding a deny. You must remove the grant. Admission checks are separate and can still reject an object before it is stored.
>
> **2.**
>
| Request | Want | Actual permission |
| --- | --- | --- |
| `get` pods in `shop` | ALLOW | ALLOW ✅ |
| `list` pods in `shop` | ALLOW | ALLOW ✅ |
| `get` pods/log in `shop` | ALLOW | ALLOW ✅ |
| `list` secrets in `shop` | DENY | ALLOW ❌ |
| `create` pods in `shop` | DENY | ALLOW ❌ |
| `delete` pods in `shop` | DENY | DENY ✅ |
| `list` pods in `payments` | DENY | DENY ✅ |
>
> 
>
```yaml
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["pods/log"]
  verbs: ["get"]
```
>
> **Why.** Listing secrets returns their contents, not just their names. Creating a pod is indirect access, because the new pod may be able to use things the dashboard cannot request directly. The name `pod-viewer` hid both.
>
> A matching probe, which should answer `no` after the repair:
>
> 
>
```plaintext
kubectl auth can-i list secrets -n shop --as=system:serviceaccount:shop:dashboard
```

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "It works now" | Run the expected-deny rows |
| A reassuring policy name | Ignore it and read the statements |
| A condition | Add rows for matching, non-matching and absent values |
| `NotAction` or a `*` | Test an action or resource the author probably did not intend |
| A passing deny row | Note which gate saved it and whether that gate is always there |
| Any policy edit | Rerun the whole table |

**Invariant to keep.** A policy set passes only when **every expected allow is allowed and every expected deny is denied**.

**Checklist in one line.** Request → gather → explicit deny → guardrail → boundary → session → grant.

**Common error traps**

- Writing expected answers by reading the policy instead of the job and its invariants.
- Stopping at the identity policy and missing resource-attached grants.
- Treating a ceiling's allow as a grant.
- Assuming a `Deny` with a condition also covers a missing key.
- Treating a finished table as proof about requests you never listed.
