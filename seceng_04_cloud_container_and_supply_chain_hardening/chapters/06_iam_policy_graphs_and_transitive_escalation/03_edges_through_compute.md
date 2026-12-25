## Edges Through Compute

*Examples use AWS-style syntax, and `111122223333` is a placeholder account number. An automated deploy pipeline appears here only as a principal, meaning an identity that sends requests.*

### Advance Organizer

In the last unit (ch06.it02), you followed **can-become edges** from role to role with a worklist search until no new identity appeared.

This unit adds a route that a search for role assumption alone misses. You may never be allowed to *become* a role, yet still be allowed to decide *what code runs as it*.

| Term | Plain meaning |
| --- | --- |
| Compute | Anything that runs your code: a function, container, or virtual machine |
| Function | A piece of code that the cloud platform runs when asked |
| Service | A cloud product that does work for you, such as the one that runs functions |
| ARN | The full, unique name of a cloud resource |
| Schedule | A platform setting that runs code at set times |

The next unit, *Edges That Rewrite the Rules*, covers a different kind of edge. Here, every policy stays exactly as written.

---

### Entry Prediction

`dev-riya` is a developer. Her identity policy contains no wildcard (`*`) and includes an explicit deny on the production password.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "DeployOneFunction", "Effect": "Allow",
      "Action": ["lambda:CreateFunction", "lambda:InvokeFunction"],
      "Resource": "arn:aws:lambda:eu-west-1:111122223333:function:report-job" },
    { "Sid": "HandOverRole", "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::111122223333:role/data-admin" },
    { "Sid": "NoDirectSecretRead", "Effect": "Deny",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:eu-west-1:111122223333:secret:prod-db-password-a1b2c3" }
  ]
}
```

The role `data-admin` is allowed to read that secret. Its trust policy names only the function service:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow",
      "Principal": { "Service": "lambda.amazonaws.com" },
      "Action": "sts:AssumeRole" }
  ]
}
```

(`sts:AssumeRole` is the "become this role" action.) Assume `report-job` does not exist yet, and no organization guardrail or permission boundary blocks anything here.

> [!question] Entry Prediction  
> Can `dev-riya` learn the production password? Commit to one answer and a reason.
>
> - (a) No. She has an explicit deny.
> - (b) No. The trust policy does not name her.
> - (c) Yes.

> [!check]- Answer & Why  
> **(c) Yes.** She creates a function, tells the platform to run it as `data-admin`, and writes code that reads the secret and returns it.
>
> Her deny applies to requests made **by her**. The secret is requested by the function's role session, which is `data-admin`. The trust policy does not need to name her, because the function service is the one assuming the role.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete. What Riya types

She writes a few lines of code:

```python
import boto3

def handler(event, context):
    client = boto3.client("secretsmanager")    # uses the function's role session
    reply = client.get_secret_value(SecretId="prod-db-password")
    return reply["SecretString"]               # goes back to whoever invoked it
```

Then she creates the function and runs it:

```bash
aws lambda create-function --function-name report-job \
  --role arn:aws:iam::111122223333:role/data-admin \
  --runtime python3.13 --handler index.handler --zip-file fileb://code.zip

aws lambda invoke --function-name report-job out.txt
```

The important line is `--role`. Riya is **passing a role to a service**: naming a role that the service should use for code it runs on her behalf.

#### Worked Example 1: Launching compute that runs as the role

| Step | Precondition | Action | Gain | Why it works | Evidence |
| --- | --- | --- | --- | --- | --- |
| 1 | May create `report-job` | Sends `create-function` | A place to run her code | An ordinary allow on an action and resource | `DeployOneFunction` |
| 2 | May pass `data-admin`, and the role trusts the service | Names it in `--role` | Her code is bound to that role | The provider checks `iam:PassRole` against **Riya**, with the **role** as the resource | `HandOverRole` and trust policy |
| 3 | May invoke the function | Sends `invoke` | Her code runs | The service assumes the role and gives the code a temporary role session | `DeployOneFunction` |
| 4 | `data-admin` may read the secret | Code requests it | The password, in `out.txt` | The request is evaluated for the role session, not for Riya | Role's permissions |

This is **launching compute that runs as that role**. In AWS, passing is a permission checked inside the create request. It is not a separate API call, so look for the role name in the logged create or update request.

#### Worked Example 2: Replacing code that already has a role

A second principal, `ci-deployer`, is used by an automated deploy pipeline. This is its whole policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow",
      "Action": "lambda:UpdateFunctionCode",
      "Resource": "arn:aws:lambda:eu-west-1:111122223333:function:nightly-billing" }
  ]
}
```

`nightly-billing` already runs as `billing-role`, and a schedule runs it every night. Assume it can send data over the network.

| Step | What happens | Why |
| --- | --- | --- |
| 1 | Whoever controls `ci-deployer` uploads new code | The one allowed action |
| 2 | No pass check occurs | The request does not choose a role. The role was attached earlier by someone else |
| 3 | The schedule runs the new code that night | No invoke permission is needed |
| 4 | The code uses `billing-role` and sends results to the attacker's server | The role follows the function, whatever code it holds |

This is **replacing code that already runs as a role**. It needs neither `iam:PassRole` nor `sts:AssumeRole`.

#### Stage 2: Representational. The graph (compute edges diagram)

```mermaid
flowchart LR
    Riya["dev-riya"] -->|"create + pass + invoke"| F1["function: report-job"]
    F1 -->|"runs as"| Admin["role: data-admin"]
    Admin -->|"read"| Secret["secret: prod-db-password"]
    Riya -. "cannot assume directly" .- Admin
    CI["ci-deployer"] -->|"update code"| F2["function: nightly-billing"]
    F2 -->|"runs as"| Bill["role: billing-role"]
```

Both solid routes end in a role's authority. Neither principal ever appears in that role's trust policy.

#### Stage 3: Abstract. The rule

> Principal **P** has a route to role **R** if P can cause code **of P's choosing** to run in compute that uses R.

$$
\text{Launch route} = \text{may pass } R \,\land\, \text{may create compute} \,\land\, R \text{ trusts the service} \,\land\, \text{code can run}
$$

$$
\text{Replace route} = \text{compute } C \text{ uses } R \,\land\, P \text{ may change what } C \text{ runs} \,\land\, C \text{ runs}
$$

The symbol $\land$ means "and". Each "may" is the full decision you already know: grants within ceilings, minus denies.

**Update your worklist.** When you take a principal off the list, add three kinds of roles:

1. Roles it can assume.
2. Roles it can pass to compute that it can create or reconfigure.
3. Roles already used by compute whose code it can change.

#### Faded Example: you finish it

`ops-sam` is allowed:

- `lambda:UpdateFunctionCode` and `lambda:UpdateFunctionConfiguration` on function `thumbnail`
- `iam:PassRole` on role `audit-role`

`thumbnail` currently runs as `thumb-role` and runs whenever a picture is uploaded. `audit-role` trusts the function service.

> [!question] Fill in the blanks
>
| Route | Actions Sam takes | Is a pass check made? | Role gained |
| --- | --- | --- | --- |
| Short | Replace the code | ___ | ___ |
| Longer | ___ , then replace the code | ___ | ___ |

> [!check]- Answer & Why
>
| Route | Actions Sam takes | Is a pass check made? | Role gained |
| --- | --- | --- | --- |
| Short | Replace the code | No | `thumb-role` |
| Longer | Change the function's role to `audit-role`, then replace the code | Yes, on the role change | `audit-role` |
>
> Changing which role a function uses means naming a role, so the provider checks `iam:PassRole`. Changing only the code names no role. Sam needs no create permission, because an existing function can be repointed.

---

### First-Principles Mechanism & Misconceptions

#### Why this route exists

Code running in the cloud needs an identity so it can call APIs without a stored password. Someone has to choose that identity during setup, and someone has to supply the code. **A principal who controls the code controls how the identity is used.**

The checks happen at different moments:

| Moment | Who is checked | What is asked |
| --- | --- | --- |
| Create or change the role | The caller | May you do this, and may you pass this role? |
| Role is taken on | The service | Does the role's trust policy allow this service? |
| Code calls an API | The role session | May this role do that action? |

The third check does not ask who wrote the code. That is why the caller's denies, boundary, and session restrictions do not follow the code into the role.

The pass check exists to limit this. Without it, anyone who could create a function could attach any role that trusts the function service.

#### Spiral links

**Identity, resource, and trust policies (ch05.it06).** Riya's *identity policy* permits the pass. The role's *trust policy* admits the service. A *resource policy* on the secret, if present, would be evaluated against the role session.

**Escalation inside ordinary cluster permissions (ch04.it07).** You have seen this shape before:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report-job
  namespace: payments
spec:
  serviceAccountName: payments-admin   # plays the part of --role
  containers:
    - name: run
      image: registry.example.com/tools/runner:1.0   # creator chooses the code
```

One difference matters. Cluster role rules have no separate "may pass this service account" check. Permission to create pods in a namespace lets you name any service account in it, unless an admission check refuses.

#### Kernel hardening does not shrink a role

Suppose replacement code runs in a locked-down container and prints its own status:

```text
$ grep -E '^(CapEff|CapBnd|NoNewPrivs|Seccomp):' /proc/self/status
CapEff:     0000000000000000
CapBnd:     0000000000000000
NoNewPrivs: 1
Seccomp:    2
```

The process has no capabilities and runs under a system-call filter. It can still send an ordinary API request with its role's credential, and the provider will authorize it.

Capabilities and seccomp limit what code may ask of the **kernel**. IAM limits what an identity may ask of the **cloud provider**. A container also shares its host's kernel, so it is not VM-grade isolation. Moving the code into a real virtual machine strengthens the kernel boundary but leaves the role's permissions unchanged. Network limits are a separate control that can block the request from leaving.

#### Misconception 1

> [!question] Predict  
> "A role's trust policy must name me before I can use its permissions." What single fact from Riya's case would test this claim?

> [!check]- Answer & Why  
> **Refute:** `data-admin` trusts only the function service, yet Riya's code used its permissions.
>
> **Repair:** A trust policy controls who may **assume** the role. It does not control who may write the code that a trusted service runs under it. Check pass, create, and code-change permissions too.

#### Misconception 2

> [!question] Predict  
> "`UpdateFunctionCode` is routine deployment access, not sensitive access." When is this false?

> [!check]- Answer & Why  
> **Refute:** `ci-deployer` had one action on one function and gained everything `billing-role` can do.
>
> **Repair:** Rate code-change permission by the **role behind the compute**. It is low-risk only if that role's authority is something the deployer may safely hold.

#### Misconception 3

> [!question] Predict  
> "We removed every wildcard, so transitive escalation is gone." Is that sound?

> [!check]- Answer & Why  
> **Refute:** Riya's policy had no wildcard. One exact role name was enough, because that role was powerful.
>
> **Repair:** Removing wildcards narrows which things are matched. It says nothing about how powerful the exactly named things are. You still have to follow every edge.

---

### Contrasting Cases

| Case | What P is allowed | Route to the role? | Deciding feature |
| --- | --- | --- | --- |
| A. Launch | Create function, pass `R`, invoke | **Yes** | P picks both role and code |
| B. Replace | Update code of a function using `R`, which runs on a schedule | **Yes** | Role already attached |
| C. Replace by tag | Push to a **mutable tag** that compute using `R` resolves at each start | **Yes** | No compute permission needed to change what runs |
| D. Non-example | Only invoke a function whose code is fixed | No | P gets that function's designed behavior |
| E. Non-example | Pass `R`, but cannot create or change any compute | Not now | Nothing to hand the role to |

**Boundaries of these cases:**

- D changes if the function executes its input as code. Then the caller is choosing the code.
- E becomes a route as soon as P gains a way to create or reconfigure suitable compute.
- C closes for that tag route if the compute refers to an approved image by **content digest**. Other code-change permissions still need checking.
- A vulnerability scan of the base image does not remove C. A scan looks for known flaws in listed software; newly written hostile code need not match any.

#### Hardening Riya's access

Give `report-job` its own role, `report-runner`, holding only what the report needs. Then replace Riya's pass statement:

```json
{ "Sid": "PassOnlyReportRunner", "Effect": "Allow",
  "Action": "iam:PassRole",
  "Resource": "arn:aws:iam::111122223333:role/report-runner",
  "Condition": {
    "StringEquals": { "iam:PassedToService": "lambda.amazonaws.com" }
  } }
```

`iam:PassedToService` is a context key naming the service that will receive the role. Riya can still use `report-runner`'s authority through her code. That is acceptable only if she may safely hold it.

Test the change, preferably in a test account:

| Probe, run as `dev-riya` | Expected | If it goes otherwise |
| --- | --- | --- |
| Create `report-job` with `data-admin` | Deny | A pass allow for the powerful role remains |
| Create `report-job` with `report-runner` | Allow | The fix broke the required work |

Delete the function between probes if one was created. These probes test only the launch route. Also confirm that she cannot change code in any existing compute that uses `data-admin`.

**Across providers:** the idea carries over, while names and rules differ. Google Cloud uses `iam.serviceAccounts.actAs`; Azure has an assign action for user-assigned managed identities. Whether a code-only update repeats the check also differs, so verify it for the service you are reviewing.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why does an explicit deny on a developer fail to stop code that she launches under another role?

> [!check]- Answer & Why  
> The API request comes from the **role session**, so the provider evaluates the role's policies and ceilings. Her identity policy is not part of that decision. A guardrail or explicit deny that applies to the role would still block it.

> [!question] 2. Discrimination  
> Which of these give a route to role `R` right now?
>
> 1. Pass any role, but no create or change permission on any compute.
> 2. Update code of an hourly function that uses `R`, with no pass permission.
> 3. Create functions and pass `R`, where `R` trusts only a container service.
> 4. Invoke a fixed-code function that uses `R`.

> [!check]- Answer & Why  
> **Only 2.**
>
> 1. Very dangerous if anything else is granted, but there is no compute to receive a role.
> 2. The role is already attached, and the schedule runs the new code.
> 3. The function service is not trusted by `R`, so it cannot run a function as `R`.
> 4. The caller does not choose the code.

> [!question] 3. Novel transfer  
> Trace every role `intern` can reach. Give the route type for each edge, then choose one cut.
>
> - `intern` may update the code of `sync-users`.
> - `sync-users` uses `sync-role` and runs hourly.
> - `sync-role` may assume `ops-role`, whose trust policy names `sync-role`.
> - `ops-role` may create and invoke functions, and may pass `platform-admin`.
> - `platform-admin` trusts the function service.
>
> No other ceilings or denies apply.

> [!check]- Answer & Why
>
| Edge | Type | Precondition | Gain |
| --- | --- | --- | --- |
| `intern` → `sync-role` | Replace code | Update permission and hourly run | `sync-role` |
| `sync-role` → `ops-role` | Assume | Allow and matching trust | `ops-role` |
| `ops-role` → `platform-admin` | Launch | Create, pass, invoke, service trust | `platform-admin` |
>
> A natural **cut point** is the intern's code-update permission, because it removes the intern's entry into the chain. It does not protect against others who can change `sync-users`, or against a compromise of that function. Those call for also removing `ops-role`'s pass permission or `sync-role`'s assume permission, if the real work allows.

> [!question] 4. Spiral link  
> A principal may create pods in namespace `payments`, where a powerful service account exists. What matches "passing a role", and what check is missing?

> [!check]- Answer & Why  
> Setting `serviceAccountName` in the PodSpec matches passing a role. Cluster role rules do not check separately whether you may use that particular account. Keep powerful accounts out of namespaces where untrusted principals create workloads, or add an admission check that refuses the field value.

---

### Retention Anchors

**Primitives**

- **Pass:** hand a named role to a service.
- **Launch:** create compute that runs your code as that role.
- **Replace:** change what runs in compute that already has a role.

**Causal edges**

- Choose the role + choose the code → wield the role.
- Change the code of role-bearing compute → wield its role, once the code runs.
- Run-time API call → the role is evaluated, not the person who wrote the code.

**Refuted**

- "The trust policy must name me." It governs assumption, not who writes the code.
- "Deploy access is harmless." Its risk is the role behind the compute.
- "No wildcards means no escalation." One exact name can be enough.
- "A hardened container limits the role." Kernel controls do not reduce IAM permissions.
