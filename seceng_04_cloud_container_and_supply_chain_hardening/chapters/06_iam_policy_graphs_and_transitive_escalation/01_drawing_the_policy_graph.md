## Drawing the Policy Graph

*SecEng 04 · Chapter 6 · Unit 50 of 80*

### Advance Organizer

**Goal.** Turn a set of policy and trust documents into one labeled directed graph, with a citation behind every edge.

**Refresher (ch05.it08).** To decide one request, stop at any matching explicit deny, otherwise require a grant that fits within every ceiling, and if there is none, the result is implicit deny.

**When to use this.** Use it when "who can do what to what?" depends on more than one document. It builds on two earlier ideas. In ch03.it01, each breakout step needed evidence, and here each edge is one such step. In ch04.it06, you read role-based access control (RBAC) as a graph, and here you do the same for cloud identity and access management (IAM).

| New term | Meaning |
| --- | --- |
| **Graph** | Dots (**nodes**) joined by arrows (**edges**). *Directed* means each arrow points one way. |
| **Identity node** | A user or role that can make requests. |
| **Resource node** | Something requests act on, such as a stored file, a secret or a table. |
| **Can-become edge** | Identity → role. The identity can get a temporary session of that role. |
| **Can-control edge** | Identity → resource. The identity is allowed to act on it. |

In this unit "control" includes reading, so the edge label must list the actions. `read` and `write, delete` are very different powers.

**Syntax you will see** (written in the style of Amazon Web Services, AWS):

- An **ARN** is a resource's full name, such as `arn:aws:iam::111122223333:role/release-role`. The number identifies the **account**, the provider's container for identities and resources.
- A **Sid** is the name of one statement. You will cite it.
- `sts:AssumeRole` requests a temporary role session. While using that session, the caller has the role's permissions in place of their own.
- A **bucket** is a named storage container and an **object** is one file in it. `s3:GetObject` reads it, `s3:PutObject` writes or overwrites it, and `s3:DeleteObject` deletes it.

### Entry Prediction

All names belong to account `111122223333`.

- **Users:** `lead-ana` (platform lead), `intern-ben` (intern)
- **Role:** `release-role`
- **Files:** `acme-releases/app.tar.gz`, `acme-audit/trail.log`

Each top-level key below is one document. `P-` is an identity policy, `T-` a trust policy and `G-` an organization guardrail. No other documents or ceilings exist.

```json
{
  "P-ana": [
    {"Sid": "AnaAssume", "Effect": "Allow", "Action": "sts:AssumeRole",
     "Resource": "arn:aws:iam::111122223333:role/release-role"},
    {"Sid": "AnaRead", "Effect": "Allow", "Action": "s3:GetObject",
     "Resource": "arn:aws:s3:::acme-releases/app.tar.gz"}
  ],
  "P-ben": [
    {"Sid": "BenAssume", "Effect": "Allow", "Action": "sts:AssumeRole",
     "Resource": "arn:aws:iam::111122223333:role/release-role"}
  ],
  "T-rel": [
    {"Sid": "TrustBen", "Effect": "Allow", "Action": "sts:AssumeRole",
     "Principal": {"AWS": "arn:aws:iam::111122223333:user/intern-ben"}}
  ],
  "P-rel": [
    {"Sid": "RelPublish", "Effect": "Allow",
     "Action": ["s3:PutObject", "s3:DeleteObject"],
     "Resource": "arn:aws:s3:::acme-releases/app.tar.gz"},
    {"Sid": "RelLog", "Effect": "Allow",
     "Action": ["s3:PutObject", "s3:DeleteObject"],
     "Resource": "arn:aws:s3:::acme-audit/trail.log"}
  ],
  "G-org": [
    {"Sid": "NoLogDelete", "Effect": "Deny", "Action": "s3:DeleteObject",
     "Resource": "arn:aws:s3:::acme-audit/trail.log"}
  ]
}
```

> [!question] Entry Prediction  
> Who can delete `app.tar.gz`: Ana, Ben, both or neither? Note which statements you relied on.

> [!check]- Answer & Why  
> **Ben can; Ana cannot.** Ben's own policy lists no storage action at all, but `release-role` trusts him, and that role can delete the file. Ana has an assume statement and a senior title, but the role's trust policy does not name her. Reading only each person's own policy, or ranking people by job title, gives the wrong answer.

### Conceptual Why + Worked Example

#### Why draw a graph?

The facts are split across documents attached to different things: users, roles, files and the organization. No single document says who can delete the release file. The graph joins them.

An edge is a claim that some request would be allowed, and its citation is the evidence. A missing edge is also a claim, which you can check with an expected-deny case.

#### The procedure

1. **List the nodes** from the inventory, so that nobody is left out for seeming unimportant.
2. **Test can-become** for each identity and role pair.
3. **Test can-control** for each identity and resource pair. Roles count as identities.
4. **Draw and cite** every pair that passes.
5. **Record rejections** with the reason each pair failed.

#### When does a can-become edge exist?

For AWS roles and callers in the **same account**:

| Trust policy names | Does the caller also need their own Allow? |
| --- | --- |
| The caller's exact user or role ARN | No |
| The whole account (`...:root`) | Yes |
| Neither | No edge, whatever the caller's policy says |

An explicit deny that matches the request removes the edge in every row. The first row surprises many people: a same-account principal named directly in the trust policy needs no grant in its own identity policy to assume the role. In the second row, `:root` means the principals in the account, not the account's root user. [aws.amazon.com](https://aws.amazon.com/en/blogs/security/how-to-use-trust-policies-with-iam-roles/)[aws.amazon.com](https://aws.amazon.com/ko/blogs/security/how-to-use-trust-policies-with-iam-roles/)

#### Step 1: Nodes and candidate pairs

There are three identities (`lead-ana`, `intern-ben`, `release-role`) and two resources. That gives 2 possible can-become pairs (each user to the role) and $3 \times 2 = 6$ possible can-control pairs, for **8 tests**.

#### Steps 2 and 3: The edge ledger

| # | Pair | Evidence | Verdict |
| --- | --- | --- | --- |
| 1 | ben → release-role | `T-rel:TrustBen` names his exact ARN | **can-become** |
| 2 | ana → release-role | `P-ana:AnaAssume` allows, but the trust policy does not admit her | none |
| 3 | ana → app.tar.gz | `P-ana:AnaRead` | **read** |
| 4 | ana → trail.log | no grant | none |
| 5 | ben → app.tar.gz | no grant | none |
| 6 | ben → trail.log | no grant | none |
| 7 | release-role → app.tar.gz | `P-rel:RelPublish` | **write, delete** |
| 8 | release-role → trail.log | `P-rel:RelLog`, reduced by `G-org:NoLogDelete` | **write** |

**Why row 1 does not depend on `BenAssume`.** The trust policy is enough here. If you removed `BenAssume` to "fix" Ben's access, the edge would remain.

**Why row 8 says only `write`.** You decide each action separately. The statement lists two actions, but the guardrail removes one. `write` still matters, because Ben's role session could overwrite the log. Unless the storage service keeps old versions, the original contents would be lost.

#### Step 4: Draw and cite

Thick edges are can-become, and thin edges are can-control. Numbers match the ledger.

```mermaid
flowchart LR
  ana(["user lead-ana"])
  ben(["user intern-ben"])
  rel(["role release-role"])
  app[("app.tar.gz")]
  log[("trail.log")]
  ben ==>|"1 become<br/>T-rel:TrustBen"| rel
  ana -->|"3 read<br/>P-ana:AnaRead"| app
  rel -->|"7 write, delete<br/>P-rel:RelPublish"| app
  rel -->|"8 write<br/>P-rel:RelLog minus G-org:NoLogDelete"| log
```

#### Step 5: Read what the drawing shows

Ben has one outgoing edge, to `release-role`. A session of that role holds the role's two can-control edges. His risk therefore includes what he can become, not only what his own policy lists. No statement in this bundle uses a wildcard (`*`), so removing wildcards would change nothing.

The abstract rule behind every edge is:

$$
x \to y \text{ exists} \iff \text{at least one request by } x \text{ on } y \text{ is allowed}
$$

Rejected pairs become tests. For example, (`release-role`, `s3:DeleteObject`, `trail.log`) must return **explicit deny**, and (`lead-ana`, `sts:AssumeRole`, `release-role`) must be **denied**.

### Faded Example

- **Users:** `dev-cara` (developer), `admin-dan` (job title "cloud administrator")
- **Role:** `report-role`
- **Resources:** table `orders`, file `acme-reports/daily.csv`

`dynamodb:Scan` reads every row of a table. No other documents or ceilings exist.

```json
{
  "P-cara": [
    {"Sid": "CaraAssume", "Effect": "Allow", "Action": "sts:AssumeRole",
     "Resource": "arn:aws:iam::111122223333:role/report-role"},
    {"Sid": "CaraNoScan", "Effect": "Deny", "Action": "dynamodb:Scan",
     "Resource": "arn:aws:dynamodb:us-east-1:111122223333:table/orders"}
  ],
  "P-dan": [
    {"Sid": "DanRead", "Effect": "Allow", "Action": "s3:GetObject",
     "Resource": "arn:aws:s3:::acme-reports/daily.csv"}
  ],
  "T-rep": [
    {"Sid": "TrustAccount", "Effect": "Allow", "Action": "sts:AssumeRole",
     "Principal": {"AWS": "arn:aws:iam::111122223333:root"}}
  ],
  "P-rep": [
    {"Sid": "RepScan", "Effect": "Allow", "Action": "dynamodb:Scan",
     "Resource": "arn:aws:dynamodb:us-east-1:111122223333:table/orders"},
    {"Sid": "RepWrite", "Effect": "Allow", "Action": "s3:PutObject",
     "Resource": "arn:aws:s3:::acme-reports/daily.csv"}
  ]
}
```

> [!question] Fill rows 2, 6, 7 and 8
>
| # | Pair | Evidence | Verdict |
| --- | --- | --- | --- |
| 1 | cara → report-role | `T-rep:TrustAccount` and `P-cara:CaraAssume` | can-become |
| 2 | dan → report-role | ___ | ___ |
| 3 | cara → orders | `P-cara:CaraNoScan` | none |
| 4 | cara → daily.csv | no grant | none |
| 5 | dan → orders | no grant | none |
| 6 | dan → daily.csv | ___ | ___ |
| 7 | report-role → orders | ___ | ___ |
| 8 | report-role → daily.csv | ___ | ___ |
>
> Then answer: can Cara read the `orders` table by any edge you drew?

> [!check]- Answer & Why
>
| # | Evidence | Verdict |
| --- | --- | --- |
| 2 | Trust names the account, and Dan has no assume grant | none |
| 6 | `P-dan:DanRead` | read |
| 7 | `P-rep:RepScan` | read |
| 8 | `P-rep:RepWrite` | write |
>
> **Yes, Cara can read the table.** `CaraNoScan` applies to requests she makes as herself. Once she is using a `report-role` session, her identity policy no longer applies, and the role's documents (within its ceilings) decide. A deny on a user is therefore not automatically a deny on what that user can become.
>
> **Row 2** shows that an administrator title creates no edge.

### Boundary Conditions & Failure Modes

| Situation | How the graph can go wrong | What to do |
| --- | --- | --- |
| A guardrail or boundary is missing from the bundle | You draw edges that a ceiling would remove | State what you assumed |
| A policy is attached to the resource | It can grant access with no identity statement, so you miss an edge | Read resource policies too |
| Wildcards or `NotAction` | One statement matches many pairs, and the matches can change over time | Expand against the current inventory and date the graph |
| A `Condition` block | The verdict depends on the request context | Test a stated request; if context is unknown, mark it **undecided** |
| Another cloud provider | Its rule for becoming an identity may differ | Check that provider's rule first |
| A secret holds another user's access key | Reading it lets the reader act as that user | Add can-become, citing the read statement and the inventory line that says what the secret holds |
| An allowed action fits neither edge type | It silently disappears | Keep an "unclassified" list |

The graph shows what the documents **permit**. It does not show what anyone has actually done; that needs logs.

### Exit Check (Unassisted Problem & Transfer)

#### Problem A

- **Users:** `dir-priya` (security director), `temp-sam` (contractor)
- **Role:** `backup-role`
- **Resources:** secret `prod-db-password`, file `acme-backups/db.dump`

`B-dump` is a policy attached to the file's bucket. `secretsmanager:GetSecretValue` reads a secret. No other documents or ceilings exist, and ARNs are simplified.

```json
{
  "P-priya": [
    {"Sid": "PriyaAssume", "Effect": "Allow", "Action": "sts:AssumeRole",
     "Resource": "arn:aws:iam::111122223333:role/backup-role"},
    {"Sid": "PriyaRead", "Effect": "Allow", "Action": "s3:GetObject",
     "Resource": "arn:aws:s3:::acme-backups/db.dump"}
  ],
  "P-sam": [],
  "T-bak": [
    {"Sid": "TrustSam", "Effect": "Allow", "Action": "sts:AssumeRole",
     "Principal": {"AWS": "arn:aws:iam::111122223333:user/temp-sam"}}
  ],
  "P-bak": [
    {"Sid": "BakSecret", "Effect": "Allow",
     "Action": "secretsmanager:GetSecretValue",
     "Resource": "arn:aws:secretsmanager:us-east-1:111122223333:secret:prod-db-password"},
    {"Sid": "BakDump", "Effect": "Allow", "Action": "s3:PutObject",
     "Resource": "arn:aws:s3:::acme-backups/db.dump"}
  ],
  "B-dump": [
    {"Sid": "BucketSamRead", "Effect": "Allow", "Action": "s3:GetObject",
     "Principal": {"AWS": "arn:aws:iam::111122223333:user/temp-sam"},
     "Resource": "arn:aws:s3:::acme-backups/db.dump"}
  ],
  "G-org": [
    {"Sid": "NoDumpWrite", "Effect": "Deny", "Action": "s3:PutObject",
     "Resource": "arn:aws:s3:::acme-backups/db.dump"}
  ]
}
```

> [!question] Problem A
>
> 1. Test every candidate pair and draw the graph with citations.
> 2. Sam's identity policy is empty. What can he do directly, and what does he gain by becoming the role?
> 3. Write two expected-deny cases.

> [!check]- Answer & Why  
> There are 2 can-become and 6 can-control candidates. Four pass:
>
> 
>
```text
temp-sam    ==become==> backup-role        [T-bak:TrustSam]
temp-sam    --read-->   db.dump            [B-dump:BucketSamRead]
dir-priya   --read-->   db.dump            [P-priya:PriyaRead]
backup-role --read-->   prod-db-password   [P-bak:BakSecret]
```
>
| Rejected pair | Reason |
| --- | --- |
| priya → backup-role | Trust does not admit her |
| priya → secret | No grant |
| sam → secret | No grant to Sam himself |
| backup-role → db.dump | `BakDump` is overridden by `G-org:NoDumpWrite`, and the role has no other grant on the file |
>
> **Sam** can read the dump directly through the bucket's policy. By becoming `backup-role`, he can read the production database password. A review of identity policies alone would show nothing for him.
>
> **Expected-deny cases:** (`dir-priya`, `sts:AssumeRole`, `backup-role`) is denied implicitly. (`backup-role`, `s3:PutObject`, `db.dump`) is denied explicitly.

#### Problem B: Transfer to Kubernetes

These excerpts omit `apiVersion` and `apiGroup` reference lines. No other bindings exist. The `impersonate` verb lets a caller send requests as another identity.

```yaml
kind: Role
metadata: {name: debug, namespace: shop}
rules:
  - apiGroups: [""]
    resources: ["serviceaccounts"]
    resourceNames: ["deployer"]
    verbs: ["impersonate"]
---
kind: RoleBinding
metadata: {name: debug-nina, namespace: shop}
subjects: [{kind: User, name: nina}]
roleRef: {kind: Role, name: debug}
---
kind: Role
metadata: {name: config-admin, namespace: shop}
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["db-cred"]
    verbs: ["get"]
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["shop-config"]
    verbs: ["update"]
---
kind: RoleBinding
metadata: {name: config-admin-deployer, namespace: shop}
subjects: [{kind: ServiceAccount, name: deployer, namespace: shop}]
roleRef: {kind: Role, name: config-admin}
```

> [!question] Problem B  
> Draw the graph with citations. Which document plays the part of the cloud trust policy?

> [!check]- Answer & Why
>
> 
>
```text
nina     ==become==> deployer      [Role debug, rule 1 + RoleBinding debug-nina]
deployer --read-->   db-cred       [Role config-admin, rule 1 + RoleBinding config-admin-deployer]
deployer --update--> shop-config   [Role config-admin, rule 2 + RoleBinding config-admin-deployer]
```
>
> **No document plays that part.** The `deployer` service account has no trust policy of its own. The `impersonate` rule, bound to Nina, is enough to create the can-become edge. The node and edge types carry over, but the evidence needed for an edge depends on the system.
>
> Nina has no direct edge to `db-cred`, yet she can request it as `deployer` by adding `--as=system:serviceaccount:shop:deployer` to her command.

### Retention Anchors

**Decision triggers**

- "Who can do X?" across several documents → draw the graph.
- A trust policy, an assume action or an `impersonate` verb → test can-become.
- A policy attached to a resource → test can-control even if the identity's own policy is empty.

**Invariants**

- Every edge cites its evidence.
- Every rejected pair has a reason.
- Verdicts are decided per action, after denies and ceilings.
- Identity nodes come from the inventory and documents, not the organization chart.

**Error traps**

- "Their policy only has one line." That line, or a trust policy elsewhere, may let them become a powerful role.
- "There are no wildcards." Exact names create edges too.
- "They have `sts:AssumeRole`, so they can assume it." The trust policy must admit them.
- "Removing their grant removes the edge." Not if the trust policy names their exact ARN.
- "We denied it on the user." A role session is judged by different documents.
