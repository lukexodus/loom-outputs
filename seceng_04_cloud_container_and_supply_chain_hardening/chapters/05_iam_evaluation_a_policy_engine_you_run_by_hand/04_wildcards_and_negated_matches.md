## Wildcards and Negated Matches

### Advance Organizer

**Goal.** Given a policy and a list of action names, work out by hand exactly which actions the policy allows, including ones its author never meant to allow.

**Prerequisite refresher.** A request is refused by default (implicit deny), permitted if a statement allows it, and refused regardless of any allow if a statement denies it (explicit deny).

**When to use this procedure.** Use it whenever a statement's action or resource text contains `*` or `?`, or uses `NotAction`. In *Writing a Policy Statement* you listed actions in a statement. Here you work out what that list really covers.

> [!question] Entry Prediction  
> A build server's identity has one statement:
>
> 
>
```json
{ "Effect": "Allow", "NotAction": "iam:*", "Resource": "*" }
```
>
> `iam:` is the prefix for actions that manage identities and permissions.
>
> 1. Can this identity read a stored secret (`secrets:GetSecret`)?
> 2. Is `iam:ListRoles` explicitly denied?
> 3. If someone adds a second statement allowing `iam:ListRoles`, will the request succeed?

> [!check]- Answer & Why
>
> 1. **Yes.** `NotAction` means the statement applies to every action *except* those listed. A secret read is not an `iam:` action, so it is allowed.
> 2. **No.** For an `iam:` action this statement simply does not apply. With no other statement, the refusal is an implicit deny.
> 3. **Yes.** There is no explicit deny to override the new allow. An exclusion inside an `Allow` blocks nothing.

### Conceptual Why + Worked Example

#### Names and patterns

An **action name** is one text label for one operation, written here as `service:Verb`, such as `store:GetObject`.

**Pattern matching on names** means a policy may give a *pattern* in place of an exact name. The engine compares the pattern with the requested name, character by character. Two characters are special and are called **wildcards**:

| Symbol | Stands for | Example pattern | Matches | Does not match |
| --- | --- | --- | --- | --- |
| `*` | any run of characters, including none | `store:Get*` | `store:GetObject`, `store:GetBucketPolicy` | `store:PutObject` |
| `?` | exactly one character | `store:?utObject` | `store:PutObject` | `store:OutputObject` |

The pattern must cover the **whole** name, from first character to last. To test by hand:

1. Cut the pattern at each `*` into fixed pieces.
2. The first piece must begin the name.
3. The last piece must end the name.
4. Any middle pieces must appear between them, in order.

So `store:*Object` does **not** match `store:ListObjects`, because that name ends in `Objects`. The pattern `store:*Object*` does match it.

#### The action catalog

You cannot expand a pattern without a list to test it against. That list is the **catalog**: every action that exists today. This unit uses an invented, vendor-neutral catalog, version 1 (17 actions):

| Service | Actions |
| --- | --- |
| `store` (file storage) | `GetObject`, `PutObject`, `DeleteObject`, `ListObjects`, `GetBucketPolicy` (read a storage container's access settings), `PutBucketPolicy` (change them) |
| `secrets` | `GetSecret`, `ListSecrets` |
| `iam` | `GetRole`, `ListRoles`, `EditPolicy` (rewrite permissions), `CreateKey` (make a new login credential) |
| `run` (compute) | `StartJob` (start a workload under a chosen identity), `GetJob` |
| `logs` | `PutEvents`, `GetEvents`, `DeleteStream` |

#### Negation flips the match, not the effect

A **negated element** such as `NotAction` reverses the question "does this statement apply?". It never changes what `Effect` does once the statement applies.

```mermaid
flowchart TD
    R["Requested action name"] --> E{"Which element does the statement use?"}
    E -->|Action| A{"Does any listed pattern match?"}
    E -->|NotAction| N{"Does any listed pattern match?"}
    A -->|yes| Y["Statement applies"]
    A -->|no| S["Statement says nothing"]
    N -->|no| Y
    N -->|yes| S
    Y --> F{"Effect"}
    F -->|Allow| AL["Records an allow"]
    F -->|Deny| DE["Records an explicit deny"]
```

"Says nothing" is neither allow nor deny. Another statement can still decide the request.

Written compactly, with $C$ for the catalog, $M(P)$ for the names matched by patterns $P$, and $\setminus$ meaning "remove these from":

$$
\text{Action applies to } M(P) \qquad \text{NotAction applies to } C \setminus M(P)
$$

#### The procedure

1. **Pin the catalog.** Write down the action list and its version.
2. **Match.** For each statement, list the names its patterns match.
3. **Flip.** If the element is `NotAction`, take every catalog name *not* in that list.
4. **Combine.** For each action: any deny wins, otherwise any allow permits, otherwise implicit deny.
5. **Compare.** Set the allowed actions against what the job needs.
6. **Repeat** when the catalog changes.

#### Worked example: a report publisher

A **CI workflow** is a file listing commands that a build server runs automatically. This one calls the cloud provider as principal `ci-publisher`. The `cloud` command is invented.

```yaml
name: publish-report
on:
  push:
    branches: [main]
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-commit-digest>   # placeholder: pin an exact version
      - run: ./build-report.sh
      - run: cloud store put ./out/report.html reports/
      - run: cloud store list reports/
      - run: cloud logs put ci/publish "published"
```

The job needs three actions: `store:PutObject`, `store:ListObjects`, `logs:PutEvents`.

These statements govern `ci-publisher` (`Sid` is just a label for a statement):

```json
{
  "Statement": [
    { "Sid": "S1", "Effect": "Allow",
      "Action": ["store:*Object*", "logs:*"], "Resource": "*" },
    { "Sid": "S2", "Effect": "Allow",
      "NotAction": ["iam:*", "store:Delete*"], "Resource": "*" },
    { "Sid": "S3", "Effect": "Deny",
      "Action": "secrets:GetSecret", "Resource": "*" }
  ]
}
```

#### Expanding it

**S1.** `store:*Object*` needs the start `store:` and `Object` somewhere later: `GetObject`, `PutObject`, `DeleteObject`, `ListObjects`. `logs:*` takes all three log actions. S1 allows **7**.

**S2.** First match the listed patterns: the four `iam:` actions plus `store:DeleteObject`, which is 5. Then flip: $17 - 5 = 12$ actions are allowed.

**S3.** Exact name, so it denies **1**.

**Combine:**

| Action | S1 | S2 | S3 | Result | Needed? |
| --- | --- | --- | --- | --- | --- |
| `store:PutObject`, `store:ListObjects` | allow | allow |  | Allowed | yes |
| `logs:PutEvents` | allow | allow |  | Allowed | yes |
| `store:GetObject` | allow | allow |  | Allowed | no |
| `store:DeleteObject` | allow |  |  | **Allowed** | no |
| `logs:GetEvents`, `logs:DeleteStream` | allow | allow |  | Allowed | no |
| `store:GetBucketPolicy`, `store:PutBucketPolicy` |  | allow |  | Allowed | no |
| `secrets:ListSecrets` |  | allow |  | Allowed | no |
| `run:StartJob`, `run:GetJob` |  | allow |  | Allowed | no |
| `secrets:GetSecret` |  | allow | deny | Explicit deny | no |
| All four `iam:` actions |  |  |  | Implicit deny | no |

Twelve actions are allowed and three are needed.

Look at `store:DeleteObject`. S2 excludes it, yet S1 grants it. The author who wrote `store:Delete*` inside `NotAction` probably believed deletion was blocked. It was only left unmentioned by that one statement.

#### The hardened version

```json
{
  "Statement": [
    { "Sid": "PublishReport", "Effect": "Allow",
      "Action": ["store:PutObject", "store:ListObjects"],
      "Resource": "bucket/reports/*" },
    { "Sid": "WriteCiLog", "Effect": "Allow",
      "Action": "logs:PutEvents",
      "Resource": "logstream/ci/publish" }
  ]
}
```

Why this works: every action is an exact name, so the expansion is the list itself. The other 14 catalog actions fall to implicit deny. (Providers differ on which resource name a listing request is checked against, so confirm that for a real engine.)

**Invariant:** `ci-publisher` cannot list secrets, delete objects, or start jobs. **Probe** with a permission query for that identity, which fails the invariant if any line reports allowed:

```plaintext
cloud iam check --principal ci-publisher --action secrets:ListSecrets --resource "*"
cloud iam check --principal ci-publisher --action store:DeleteObject --resource bucket/reports/a.html
cloud iam check --principal ci-publisher --action run:StartJob --resource "*"
```

Also query one needed action and expect "allowed". Otherwise a broken query tool would look like a secure policy.

#### When the catalog grows

**Match-set drift** means the set of names a pattern covers changes when services add actions, even though nobody edits the policy. The engine matches against the names that exist **at request time**, not when you wrote the pattern.

Catalog version 2 adds four actions:

| New action | Original S1 to S3 | Why | Hardened |
| --- | --- | --- | --- |
| `secrets:GetSecretVersion` (read an older secret value) | **Allowed** | S2 covers it; S3 names only `GetSecret` | Implicit deny |
| `run:ExecInJob` (run a command in a job) | **Allowed** | S2 does not exclude it | Implicit deny |
| `db:ExportSnapshot` (a whole new service) | **Allowed** | S2 does not exclude it | Implicit deny |
| `store:DeleteBucket` | Implicit deny | S2 excludes `store:Delete*`; S1 does not match it | Implicit deny |

The first row shows a deny being sidestepped: the secret is still readable through a newer name.

Which way drift fails depends on the combination:

| Statement shape | A new action... | Direction |
| --- | --- | --- |
| `Allow` + `Action` with wildcard | is allowed if it matches | opens access |
| `Allow` + `NotAction` | is allowed unless excluded | opens access, widest reach |
| `Deny` + `Action` | escapes the deny if it does not match | opens access, if something else allows it |
| `Deny` + `NotAction` | is denied unless excluded | stays closed, may break a job |

### Faded Example

Principal `log-shipper` only needs to write log events. Use catalog version 1.

```json
{
  "Statement": [
    { "Sid": "T1", "Effect": "Allow", "Action": "*:*Events", "Resource": "*" },
    { "Sid": "T2", "Effect": "Deny", "NotAction": "logs:*", "Resource": "*" },
    { "Sid": "T3", "Effect": "Allow", "Action": "store:Put*", "Resource": "*" }
  ]
}
```

> [!question] Fill the missing steps
>
> - **Step 1 (done).** Catalog version 1, 17 actions.
> - **Step 2.** T1 matches: ______
> - **Step 3.** T2 denies ______ actions, because ______
> - **Step 4.** T3 matches ______, and their final result is ______
> - **Step 5.** The allowed set is ______. The result for `logs:DeleteStream` is ______
> - **Step 6.** A new action `logs:ExportEvents` appears. Its result is ______

> [!check]- Answer & Why
>
> - **Step 2.** `logs:PutEvents` and `logs:GetEvents`. Both contain `:` and end in `Events`.
> - **Step 3.** **14** actions. The pattern matches the 3 log actions, and `NotAction` flips that to $17 - 3 = 14$.
> - **Step 4.** `store:PutObject` and `store:PutBucketPolicy`. Both end in **explicit deny**, because T2 covers them and deny beats allow.
> - **Step 5.** `logs:PutEvents` and `logs:GetEvents`. `logs:DeleteStream` gets an **implicit deny**: T2 leaves it alone, but leaving it alone does not allow it, and no allow matches it.
> - **Step 6.** **Allowed.** T1 matches it and T2 excludes all `logs:` names from its deny.
>
> **Hardening:** replace `*:*Events` with the exact name `logs:PutEvents` and delete T3. Keeping T2 is useful as a guard if someone later adds a broad allow outside `logs`.

### Boundary Conditions & Failure Modes

- **Your catalog is incomplete or old.** The expansion is only as good as the list. For a broad pattern, treat the result as "at least these".
- **Engines differ.** Some ignore letter case, some restrict where wildcards may appear, and some support fewer symbols. Check the engine's rules before trusting a hand expansion.
- **Resource names have patterns too.** `bucket/reports*` also matches `bucket/reports-private/keys.txt`. Writing `bucket/reports/*` puts the `/` boundary into the pattern. In many engines `*` also crosses further `/` characters, so it reaches every nested level.
- **`NotResource` flips the same way.** It applies a statement to every resource *except* those listed, including resources created later.
- **Both tests must pass.** `NotAction` flips only the action test. The statement's resource element still has to match the request.
- **No wildcards does not mean safe.** The exact name `run:StartJob` can give a caller indirect access: it may start a workload under a more powerful identity and use that identity's permissions. Exact names remove accidental matches, not dangerous grants.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Principal `backup-agent` needs only to list and read files under `bucket/backup-source/`. Use catalog version 1.
>
> 
>
```json
{
  "Statement": [
    { "Sid": "X1", "Effect": "Allow",
      "Action": ["store:?etObject", "store:List*", "*:Get*"], "Resource": "*" },
    { "Sid": "X2", "Effect": "Allow",
      "NotAction": ["*:Get*", "*:Put*", "*:List*"], "Resource": "*" },
    { "Sid": "X3", "Effect": "Deny",
      "Action": "*:Delete*", "Resource": "*" }
  ]
}
```
>
> 1. List every allowed action.
> 2. Which of them are excess?
> 3. Write the least-privilege replacement.

> [!check]- Answer & Why  
> **X1** matches 7: `store:GetObject`, `store:ListObjects`, `store:GetBucketPolicy`, `secrets:GetSecret`, `iam:GetRole`, `run:GetJob`, `logs:GetEvents`.
>
> **X2** matches the Get, Put and List names, then flips. It applies to `store:DeleteObject`, `iam:EditPolicy`, `iam:CreateKey`, `run:StartJob`, `logs:DeleteStream`.
>
> **X3** explicitly denies `store:DeleteObject` and `logs:DeleteStream`.
>
> 1. **10 allowed:** the 7 from X1 plus `iam:EditPolicy`, `iam:CreateKey`, `run:StartJob`.
> 2. **8 excess:** everything except `store:GetObject` and `store:ListObjects`. X2 looks like it covers "leftover" actions, but those leftovers include rewriting permissions and creating credentials.
> 3. Replacement:
>
> 
>
```json
{
  "Statement": [
    { "Effect": "Allow",
      "Action": ["store:GetObject", "store:ListObjects"],
      "Resource": "bucket/backup-source/*" }
  ]
}
```
>
> No deny is needed to refuse the other actions, because implicit deny already does.

> [!question] Transfer: the same skill on a cluster Role  
> A dashboard needs to read pods and services in namespace `shop`. Its service account is bound to this Role by a RoleBinding:
>
> 
>
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: dashboard-read
  namespace: shop
rules:
  - apiGroups: ["*"]
    resources: ["*"]
    verbs: ["get", "list", "watch"]
```
>
> Here `apiGroups` names families of resource types (`""` is the built-in core family), and `*` stands alone to mean "all values".
>
> 1. Against the types `pods`, `services`, `configmaps`, `secrets`, what is the unintended access?
> 2. Next month an add-on installs a new type, `vaultentries`, in this namespace. Can the dashboard read it?
> 3. These Role rules have no negated form. How do you express "not secrets"?

> [!check]- Answer & Why
>
> 1. All 3 verbs apply to all 4 types, giving 12 permissions. The need is pods and services only. Reading `secrets` is credential theft waiting to happen, and `list` or `watch` returns secret contents just as `get` does.
> 2. **Yes.** Both wildcards cover the new family and type. This is match-set drift with no edit to the Role.
> 3. You do not write it. Role rules only add permissions, so you name what is allowed and everything else stays refused:
>
> 
>
```yaml
rules:
  - apiGroups: [""]
    resources: ["pods", "services"]
    verbs: ["get", "list"]
```
>
> `watch` is dropped on the assumption that the dashboard refreshes by listing. Add it only if the program actually watches for changes.

### Retention Anchors

**Decision triggers**

- You see `*` or `?`: get the catalog and expand it.
- You see `NotAction` or `NotResource`: match first, then take everything else.
- A service or add-on gains new operations: expand again.

**Invariants**

- A pattern must cover the whole name.
- Negation changes *which requests* a statement applies to, never what its `Effect` does.
- A statement that does not apply neither allows nor denies.
- Patterns are matched against the names that exist when the request is made.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Allow everything except `iam:*` blocks `iam`." | It is silent on `iam`. Another allow can grant it. |
| "The wildcard covers what existed when I wrote it." | New matching names are included automatically. |
| "`Deny` + `NotAction` allows the listed actions." | It only spares them from that deny. They still need an allow. |
| "`*Object` includes `ListObjects`." | The name must end exactly where the pattern ends. |
| "No wildcards, so no escalation." | One exact action can still lead to a stronger identity. |
