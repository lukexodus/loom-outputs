## Writing a Policy Statement

### Advance Organizer

**Goal:** given an access requirement, write valid JSON statements for it, and read each statement back as one plain sentence.

**You already have:**

- **Writing JSON by hand:** braces hold key-value maps, square brackets hold lists, and keys and text values take double quotes.
- **Anatomy of an authorization request:** a principal asks to perform an action on a resource, under some request context.

**Use this procedure when** you have evidence of what a program must do (commands, code, logs) and need to write its permissions, or when you are handed a statement and must say what it covers.

**Syntax used here:** AWS-style IAM JSON. IAM (identity and access management) is the cloud service that judges requests. The ideas carry over to other providers, but their field names and name formats differ.

| New concept | Plain meaning |
| --- | --- |
| **Policy statement** | One block that gives an answer for a set of requests |
| **Effect field** | The answer: `"Allow"` or `"Deny"` |
| **Action and resource lists** | Which requests are in the set |

Three storage terms appear throughout:

- A **bucket** is a named top-level folder in cloud file storage.
- An **object** is one file in a bucket.
- An **ARN** (Amazon Resource Name) is a resource's full unique name. `arn:aws:s3:::acme-data/prices.csv` means the object `prices.csv` in the bucket `acme-data`.

> [!question] Entry Prediction  
> A nightly job must **read** `prices.csv` and **write** `report.csv`. A colleague writes:
>
> 
>
```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": [
    "arn:aws:s3:::acme-data/prices.csv",
    "arn:aws:s3:::acme-reports/report.csv"
  ]
}
```
>
> 1. How many action-resource combinations does this cover?
> 2. Which of them did nobody ask for, and why might one matter?

> [!check]- Answer & Why  
> **Four** ($2 \times 2$). The two extras are reading `report.csv` and **writing `prices.csv`**.
>
> The lists do not pair up by position. Every listed action combines with every listed resource. An attacker with a foothold in the job could overwrite its input, and anything that later trusts `prices.csv` would read the attacker's numbers.

### Conceptual Why + Worked Example

#### Start concrete: one statement, four requests

```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject"],
  "Resource": ["arn:aws:s3:::acme-data/prices.csv"]
}
```

Action names have the form `service:Operation`, and `s3` is the storage service. Compare these requests with the statement:

| # | Who sends it | Action | Object | Does the statement match? |
| --- | --- | --- | --- | --- |
| 1 | The job, using principal `report-job` | `s3:GetObject` | `prices.csv` | Yes, answers Allow |
| 2 | An attacker using a copied `report-job` credential | `s3:GetObject` | `prices.csv` | Yes, answers Allow |
| 3 | The job | `s3:PutObject` | `prices.csv` | No, action not listed |
| 4 | The job | `s3:GetObject` | `salaries.csv` | No, resource not listed |

Rows 1 and 2 are the important pair. **A statement does not describe a person. It describes a set of requests.** These lines name no one, and they cannot tell the real job from a thief who sends the same action on the same resource. The request context might differ between them, but these three lines never examine it. Which principals' requests get compared with a statement is settled outside these lines.

#### The same idea as a picture

```mermaid
flowchart TD
  R["A request: one action on one resource"] --> A{"Is the action in the Action list?"}
  A -- no --> S["Statement says nothing about this request"]
  A -- yes --> B{"Is the resource in the Resource list?"}
  B -- no --> S
  B -- yes --> E["Statement answers with its Effect"]
```

#### The general rule

$$
\text{match} = (\text{action is in the Action list}) \textbf{ and } (\text{resource is in the Resource list})
$$

- **Inside** one list, entries are joined by **or**.
- **Between** the two lists, the join is **and**.
- **Effect** plays no part in matching. It is the answer given once a request matches.

When a statement does not match, it is simply silent. What the whole system does then is the next unit's subject.

#### The procedure

1. **Collect pairs.** Write one row per needed (action, resource), with its evidence.
2. **Group.** Put rows in one statement only if they share an Effect, and only if *number of actions × number of resources = number of rows*.
3. **Write** the JSON.
4. **Read back** each statement: "[Allow or Deny] any request to do [action or action] on [resource or resource]."
5. **Check** the syntax.

Step 2 works because the lists produce a full grid that contains all your rows. If the grid's size equals your row count, it has no room for extras.

#### Worked example: the report job

The evidence is a fragment of a Kubernetes PodSpec:

```yaml
spec:
  serviceAccountName: report-job
  containers:
    - name: report
      image: registry.example.com/report-tool@sha256:<digest>
      command: ["/bin/sh", "-c"]
      args:
        - |
          aws s3 cp s3://acme-data/prices.csv /tmp/prices.csv
          /app/make-report /tmp/prices.csv /tmp/report.csv
          aws s3 cp /tmp/report.csv s3://acme-reports/report.csv
```

Take as given that the pod's cloud requests arrive as principal `report-job`. How that link is set up is outside this unit.

**Step 1: collect pairs.**

| Evidence | Action | Resource | Why |
| --- | --- | --- | --- |
| First `cp` (cloud to local) | `s3:GetObject` | `arn:aws:s3:::acme-data/prices.csv` | Downloading reads an object |
| `make-report` | none | none | Assumed local only; confirm from its code or logs |
| Last `cp` (local to cloud) | `s3:PutObject` | `arn:aws:s3:::acme-reports/report.csv` | Uploading writes an object |

**Step 2: group.** One merged statement would have $2 \times 2 = 4$ combinations for 2 rows, so keep them apart.

```mermaid
flowchart LR
  G["s3:GetObject"] -->|needed| P["prices.csv"]
  U["s3:PutObject"] -->|needed| Q["report.csv"]
  G -.->|extra if merged| Q
  U -.->|extra if merged| P
```

Merging is exact when rows share one side. Reading both `prices.csv` and `tax-rates.csv` is 1 action × 2 resources = 2 rows.

**Step 3: write.** Save this as `policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": ["arn:aws:s3:::acme-data/prices.csv"]
    },
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject"],
      "Resource": ["arn:aws:s3:::acme-reports/report.csv"]
    }
  ]
}
```

The file is called a **policy document**. `Statement` holds the list of statements. `Version` is a fixed label for the edition of the grammar, so copy it exactly and do not change it to today's date.

**Step 4: read back.**

- "Allow any request to read an object, where the object is `prices.csv` in `acme-data`."
- "Allow any request to write an object, where the object is `report.csv` in `acme-reports`."

**Step 5: check.**

```bash
python3 -m json.tool policy.json
```

Well-formed JSON is printed back. A broken file produces an error with a line and column. This checks JSON syntax only, not whether the permissions are right.

#### When an action cannot be narrowed

It is tempting to believe every action can be tied to a named resource. Some cannot. Listing virtual machines (VMs) asks about the whole collection, not one machine. In AWS, the EC2 `Describe` actions do not support resource-level permissions. [aws.amazon.com](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policies-ec2-console.md)

For such an action, write `"*"` as the whole resource entry. It is a special value meaning "not narrowed by resource".

```json
{
  "Effect": "Allow",
  "Action": ["ec2:DescribeInstances"],
  "Resource": ["*"]
}
```

Read it back: "Allow any request to list VM details, with no narrowing by resource."

- Writing one VM's ARN here instead would leave the listing request unmatched, and the job would not get the permission it needs.
- Give a `"*"` action **its own statement**. In a shared statement, `"*"` widens every other action listed there.
- Do not guess which actions need it. The provider's action reference lists the resource types each action accepts.

### Faded Example

A **CI workflow** is a YAML file of steps that an automated build service runs. This one runs as principal `publisher`; take the credential setup as already done.

```yaml
name: publish
on:
  push:
    branches: [main]
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - name: Log in to the container image registry
        run: |
          aws ecr get-login-password --region us-east-1 \
| docker login --username AWS --password-stdin \
            111122223333.dkr.ecr.us-east-1.amazonaws.com
      - name: Fetch release notes
        run: aws s3 cp s3://acme-docs/release-notes.md release-notes.md
```

The login command makes the request `ecr:GetAuthorizationToken`, which returns a temporary registry password. The provider's reference lists **no resource type** for that action.

> [!question] Fill the gaps
>
> 
>
```text
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ecr:GetAuthorizationToken"],
      "Resource": ["__(A)__"]
    },
    {
      "Effect": "__(B)__",
      "Action": ["__(C)__"],
      "Resource": ["__(D)__"]
    }
  ]
}
```
>
> **(E)** What goes wrong if you merge the two statements into one, keeping `"*"`?  
> **(F)** Read the second statement back as one sentence.

> [!check]- Answer & Why
>
> - **A:** `*`. The action accepts no named resource, and AWS documentation says to specify `"*"` for `ecr:GetAuthorizationToken`.
> - **B:** `Allow`.
> - **C:** `s3:GetObject`, because `cp` from cloud to local is a read.
> - **D:** `arn:aws:s3:::acme-docs/release-notes.md`.
> - **E:** `"*"` now applies to `s3:GetObject` too, so the statement allows reading **any object**, not one release-notes file. The workflow would still pass, so nothing would warn you.
> - **F:** "Allow any request to read an object, where the object is `release-notes.md` in `acme-docs`." [aws.amazon.com](https://docs.aws.amazon.com/apprunner/latest/dg/security_iam_service-with-iam.html)

### Boundary Conditions & Failure Modes

#### Where the procedure can mislead you

| Failure | What happens | What to do |
| --- | --- | --- |
| Misspelled action, such as `s3:GetObjects` | Valid JSON, but real read requests never match | Check names against the action reference |
| Same key written twice in one block | `json.tool` silently keeps only the last one | Write each key once; compare the printed output with your file |
| One command needs several actions | A file encrypted with a key you manage may also need permission to use the key | Read the error messages and logs; add rows only with evidence |
| Object name changes daily | Exact names cannot list future files | Leave it for a later unit; do not substitute `"*"` |
| A statement is read as the final verdict | It is only one statement's answer | The next unit covers how answers combine |

#### No `*` does not mean no escalation

Every entry below is exact:

```json
{
  "Effect": "Allow",
  "Action": ["secretsmanager:GetSecretValue"],
  "Resource": ["arn:aws:secretsmanager:us-east-1:111122223333:secret:deploy-key-a1b2c3"]
}
```

Read back: "Allow any request to read the value of one stored secret, `deploy-key`." Suppose that secret holds an administrator's credential:

| Step | Precondition | Action | Gain |
| --- | --- | --- | --- |
| 1 | Foothold in the job | Read `deploy-key` | The administrator's credential |
| 2 | Holding that credential | Send requests as the administrator | Everything the administrator can do |

Removing `"*"` limits which requests **this statement** matches. It does not limit what the attacker can do with what those requests return. Ask of each pair: *what does the holder gain next?*

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: write it from scratch  
> A backup job runs:
>
> 
>
```bash
aws s3 cp s3://acme-db/dump.sql /tmp/dump.sql
aws s3 cp /tmp/dump.sql s3://acme-backup/dump.sql
aws s3 cp s3://acme-backup/dump.sql /tmp/verify.sql
cmp /tmp/dump.sql /tmp/verify.sql
aws ec2 describe-instances > /tmp/inventory.json
```
>
> The team also wants a statement that refuses deletion of the backup object (`s3:DeleteObject`).
>
> 1. Write the full policy document.
> 2. Read each statement back.
> 3. Does your refusal guarantee that the backup's contents survive a compromised job?

> [!check]- Answer & Why
>
> 
>
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": [
        "arn:aws:s3:::acme-db/dump.sql",
        "arn:aws:s3:::acme-backup/dump.sql"
      ]
    },
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject"],
      "Resource": ["arn:aws:s3:::acme-backup/dump.sql"]
    },
    {
      "Effect": "Allow",
      "Action": ["ec2:DescribeInstances"],
      "Resource": ["*"]
    },
    {
      "Effect": "Deny",
      "Action": ["s3:DeleteObject"],
      "Resource": ["arn:aws:s3:::acme-backup/dump.sql"]
    }
  ]
}
```
>
> **Read-backs:**
>
> 1. Allow reading the object, whether it is the database dump or the backup copy.
> 2. Allow writing the backup copy.
> 3. Allow listing VM details, not narrowed by resource.
> 4. Deny deleting the backup copy.
>
> **Grouping:** the first statement is exact ($1 \times 2 = 2$ rows). Grouping read and write on the backup object, with the database read separate, is equally correct. `cmp` runs locally and needs no cloud action.
>
> **Part 3: no.** The job may still write to that object, so an attacker can overwrite the backup with junk. The `Deny` statement matches delete requests only. Unless something outside these statements keeps older versions, the contents can be lost.

> [!question] Problem 2: transfer to a Kubernetes Role  
> A cleanup job must **get and delete pods**, and **get one Secret** named `smtp-login`. Someone writes:
>
> 
>
```yaml
rules:
  - apiGroups: [""]   # "" means the core built-in object types
    resources: ["pods", "secrets"]
    verbs: ["get", "delete"]
```
>
> 1. What does this grant beyond the requirement?
> 2. Rewrite it.
> 3. Where is the Effect field?

> [!check]- Answer & Why  
> **1.** It is the same grid: $2 \times 2 = 4$ verb-resource combinations for 3 needs. Deleting Secrets is extra. Getting Secrets is also too wide, because it covers every Secret within the binding's scope, not only `smtp-login`.
>
> **2.**
>
> 
>
```yaml
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "delete"]
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["smtp-login"]
    verbs: ["get"]
```
>
> **3.** There is none. A Role rule can only grant, so there is no choice of answer to record. The read-back still works: "Grant get or delete on pods."

### Retention Anchors

| When you see | Do this |
| --- | --- |
| Two or more actions **and** two or more resources | Multiply, then look for a combination nobody asked for |
| An action that lists or issues something account-wide | Check the reference for resource types |
| `"*"` in a resource list | Keep only actions that truly require it in that statement |
| A statement with exact names everywhere | Still ask what the returned data lets the holder do next |

**Invariants:**

- A statement matches when the action is listed **and** the resource is listed.
- A statement describes requests, not people.
- Every combination in the grid should trace back to a line of evidence.

**Common traps:** pairing lists by position, treating valid JSON as correct policy, forcing a named resource onto an action that accepts none, and assuming that removing `"*"` removes escalation paths.

**Sources:**

- [How App Runner works with IAM (AWS)](https://docs.aws.amazon.com/apprunner/latest/dg/security_iam_service-with-iam.html)
- [Example policies for the Amazon EC2 console (AWS)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policies-ec2-console.md)
