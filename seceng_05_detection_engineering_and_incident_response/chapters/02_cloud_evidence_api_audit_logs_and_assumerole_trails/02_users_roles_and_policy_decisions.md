## Users, Roles, and Policy Decisions

**SecEng 05 · ch02.it02 · Unit 19/75**

### Advance Organizer

**From ch02.it01:** every cloud action is an API call, and its audit record names who called, what was asked and any error code.

This unit answers the next triage question: **should that call have succeeded, and why?** You need this to tell an attacker's blocked attempt from a successful one, and to stop a stolen credential without first destroying evidence.

It builds on ch00.it04: a **principal** is who is acting, a **credential** is how it proves that, and a **permission check** decides whether it may.

**Scope.** This unit uses AWS (Amazon Web Services) names. It covers one AWS account and policies attached to users and roles, with no extra conditions.

### Entry Prediction

> [!question] Commit before reading on  
> Ana has two written rules attached to her, and nothing else:
>
> 1. She may do anything with virtual machines.
> 2. She may not delete virtual machines.
>
> Which of these succeed? (a) delete a machine, (b) list the machines, (c) list the account's users.

> [!check]- Answer & Why  
> Only **(b)**. Deleting matches both rules, and the "may not" wins. Listing machines matches only the "may". Listing users matches neither rule, and silence means **no**.

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: one action, two logs

A **secret** here is a stored password or key that AWS Secrets Manager hands out on request. On the Linux server `build01`, `auditd` recorded this (trimmed):

```plaintext
type=SYSCALL msg=audit(1797214331.114:4821): arch=c000003e syscall=59 success=yes ppid=2210 pid=2231 auid=1001 uid=1001 euid=1001 ses=14 comm="aws" exe="/usr/local/aws-cli/v2/current/dist/aws"
type=EXECVE msg=audit(1797214331.114:4821): argc=5 a0="aws" a1="secretsmanager" a2="get-secret-value" a3="--secret-id" a4="prod/db"
```

The shared serial `4821` makes these one event: at 02:12:11 UTC on 14 December 2026, Linux user 1001 ran the AWS command-line tool. The responder then finds this file in that user's home folder, at `.aws/credentials`:

```plaintext
[default]
aws_access_key_id     = AKIAIOSFODNN7EXAMPLE
aws_secret_access_key = <secret value, redacted>
```

This is a **long-term access key of a user**. A *user* is a named identity in the cloud account, and its key has two parts:

- The **access key ID** is a public label that appears in audit records. The `AKIA` prefix marks a long-term key.
- The **secret access key** is used to compute a signature on each request. The secret itself is not sent and does not appear in the audit record.

"Long-term" means it has no built-in end date. It keeps working until someone deactivates it or deletes it, and whoever holds a copy can use it.

The cloud audit record, from AWS CloudTrail (trimmed):

```json
{
  "eventTime": "2026-12-14T02:12:12Z",
  "eventSource": "secretsmanager.amazonaws.com",
  "eventName": "GetSecretValue",
  "userIdentity": {
    "type": "IAMUser",
    "arn": "arn:aws:iam::111122223333:user/ana",
    "accessKeyId": "AKIAIOSFODNN7EXAMPLE"
  },
  "sourceIPAddress": "203.0.113.25",
  "requestParameters": { "secretId": "prod/db" },
  "errorCode": "AccessDenied"
}
```

The key ID matches, the operation and secret name match, and the times are one second apart. **[Inference]** These are two views of one action.

Notice the two identity systems. Linux knows **user 1001**. AWS knows **user ana**. The key file is the bridge between them.

#### 2. Representational: the two policies

A **policy** is a document listing permission rules, called **statements**. These two are attached to `ana`.

Policy `DevSecrets`:

```json
{ "Version": "2012-10-17", "Statement": [
  { "Effect": "Allow",
    "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
    "Resource": "*" } ] }
```

Policy `ProtectProd`:

```json
{ "Version": "2012-10-17", "Statement": [
  { "Effect": "Deny",
    "Action": "secretsmanager:*",
    "Resource": "arn:aws:secretsmanager:ap-southeast-1:111122223333:secret:prod/*" } ] }
```

| Part | Meaning |
| --- | --- |
| `Effect` | `Allow` or `Deny` |
| `Action` | Which operations, written `service:Operation` |
| `Resource` | Which things the operations apply to |
| `*` | Wildcard: stands for any run of characters |
| ARN | Amazon Resource Name, the full address of one thing |
| `Version` | Version of the policy language, not the date you wrote it |

A statement **matches** a call only if **both** its `Action` and its `Resource` match.

The full name of the requested secret ends in `secret:prod/db-Qx7Lm2`.

| Statement | Action matches? | Resource matches? | Counts? |
| --- | --- | --- | --- |
| Allow from `DevSecrets` | Yes | Yes (`*`) | Matching Allow |
| Deny from `ProtectProd` | Yes (`secretsmanager:*`) | Yes (`prod/*`) | Matching Deny |

#### 3. Abstract: the decision rule

```mermaid
flowchart TD
    C["Call: principal, action, resource"] --> G["Gather that principal's statements"]
    G --> D{"Any matching Deny?"}
    D -- Yes --> X["Denied: explicit deny"]
    D -- No --> A{"Any matching Allow?"}
    A -- Yes --> OK["Allowed"]
    A -- No --> I["Denied: default deny"]
```

Let $D$ be the number of matching Deny statements and $A$ the number of matching Allow statements.

$$
\text{A call is allowed only when } D = 0 \text{ and } A \geq 1
$$

- **Explicit deny** ($D \geq 1$): a statement says no. No number of Allows can overrule it.
- **Default deny**, also called implicit deny ($D = 0$, $A = 0$): no statement says anything, so the answer is no.

#### Worked examples

**Example 1: `GetSecretValue` on `prod/db`**

1. **Who?** `userIdentity` says user `ana`, so use ana's policies.
2. **What, on what?** Read `eventName` and the secret's full name.
3. **Deny?** `ProtectProd` matches both parts, so $D = 1$.
4. **Decide.** Explicit deny. The Allow cannot change it. This agrees with `AccessDenied` in the record.

**Example 2: `GetSecretValue` on `dev/db`**

1. **Who?** User `ana`.
2. **What, on what?** The same action on a secret whose name starts `dev/`.
3. **Deny?** The action matches but `prod/*` does not, so $D = 0$.
4. **Allow?** `DevSecrets` matches both parts, so $A = 1$. **Allowed.**

> [!question] Faded example: finish steps 3 and 4  
> Call: `secretsmanager:DeleteSecret` on `dev/db`.
>
> 1. Who? User `ana`.
> 2. What, on what? Delete, on a `dev/` secret.
> 3. $D = \_\_$, because ...
> 4. $A = \_\_$, so the result is ...

> [!check]- Answer & Why  
> $D = 0$: the Deny covers the action, but its resource is only `prod/*`. $A = 0$: `DevSecrets` lists reading and describing, not deleting. Result: **default deny**. A broad `Resource: "*"` does not widen the list of actions.

#### A second kind of identity: the assumable role

Ana has one more policy. It did not matter for the calls above:

```json
{ "Version": "2012-10-17", "Statement": [
  { "Effect": "Allow",
    "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::111122223333:role/ProdReader" } ] }
```

Eighty-eight seconds after the denial, CloudTrail shows (trimmed, with no `errorCode`):

```json
{
  "eventTime": "2026-12-14T02:13:40Z",
  "eventSource": "sts.amazonaws.com",
  "eventName": "AssumeRole",
  "userIdentity": {
    "type": "IAMUser",
    "arn": "arn:aws:iam::111122223333:user/ana",
    "accessKeyId": "AKIAIOSFODNN7EXAMPLE"
  },
  "requestParameters": { "roleArn": "arn:aws:iam::111122223333:role/ProdReader" }
}
```

An **assumable role** is an identity with its own name and its own policies that an already-identified principal can take on. It has no password and no long-term key of its own. Taking it on is an API call, `sts:AssumeRole`, so it is permission-checked and recorded. (`sts` is the AWS service that handles these requests.)

The caller needs an Allow for that call, and the role must also accept the caller. Take the second part as given here; ch02.it03 shows how to check it.

`ProdReader` has this statement:

```json
{ "Effect": "Allow",
  "Action": "secretsmanager:GetSecretValue",
  "Resource": "arn:aws:secretsmanager:ap-southeast-1:111122223333:secret:prod/db-*" }
```

```mermaid
flowchart LR
    U["User ana with long-term key"] -->|"direct read, ana's policies"| N["prod/db: denied"]
    U -->|"AssumeRole, ana's policies"| R["Acting as ProdReader"]
    R -->|"read, ProdReader's policies"| Y["prod/db: allowed"]
```

A call made *as the role* is judged by the role's policies. Ana's policies are not added to them, **including her Deny**. So an innocent-looking Allow for `sts:AssumeRole` can open a path to something the user is directly denied.

The record above shows that ana's key **assumed** the role. It does not by itself show that the secret was then read. You need a later record for that.

### First-Principles Mechanism & Misconceptions

**Why default deny?** Nobody can list every forbidden combination in advance. When a new secret or a new operation appears, it stays closed until a statement opens it.

**Why does explicit deny win?** It lets a protective rule keep holding however many Allows other people add. It also means **order does not matter**: policy age, position and detail never break a tie.

**Boundary conditions**

- Real accounts can have more layers. Some only narrow what is possible, such as organization-wide limits. Policies attached to a resource itself can also supply an Allow. Check for these when your hand result disagrees with the log.
- The AWS account's *root user* (unrelated to Linux root) follows different rules.
- **Allowed is not the same as legitimate.** A stolen key passes the same checks as its owner.
- **Denied is not the same as harmless.** `AccessDenied` shows that someone with a working credential tried.

> [!question] Predict: is a role just a second user with a password?  
> Under that idea, `ProdReader` would be a login that ana types a password into. Name one thing in the evidence above that would look different if this were true.

> [!check]- Answer & Why  
> **Predict (the flawed model):** there would be a `ProdReader` password or `AKIA` key, and the trail would start with that second login, not tied to ana.
>
> **Refute:** `ProdReader` has neither. The `AssumeRole` record shows **ana**, using **ana's key**, asking to take on the role.
>
> **Repair:** a role is a separate set of permissions that an already-identified principal asks to act with. The request is itself checked and logged, and calls made as the role are judged by the role's policies.

### Contrasting Cases

Each case asks for `cloudtrail:StopLogging`, which would switch off an audit trail (log tampering).

| Case | Statements on the caller | $D$, $A$ | Result |
| --- | --- | --- | --- |
| A | Allow `*` on `*`; Deny `cloudtrail:StopLogging` on `*` | 1, 1 | Explicit deny |
| B | Allow `cloudtrail:DescribeTrails` on `*` | 0, 0 | Default deny |
| C | Allow `cloudtrail:*` on `*` | 0, 1 | Allowed |

A and B may both log an access error, but they call for different repairs. Adding an Allow could open B. It can never open A.

**Non-example:** a request signed with the wrong secret key fails with an error such as `SignatureDoesNotMatch`. The caller's identity was never proved, so no policy decision is reached. That is a failed **credential** check, not a failed **permission** check.

### Exit Check (Unassisted Production)

Close the material above and write each answer before opening it.

> [!question] 1. Mechanism recall  
> State the decision rule in your own words. Why can swapping the order of two policies never change the result?

> [!check]- Answer & Why  
> Any matching Deny means no. Otherwise at least one matching Allow means yes. Otherwise no. Order is irrelevant because the rule only asks **whether** each kind of match exists, not which came first.

> [!question] 2. Discrimination  
> A user has: Allow `ec2:*` on `*`, and Deny `ec2:TerminateInstances` on `*`. Two calls fail: `ec2:TerminateInstances` and `iam:ListUsers`. Classify each. Then write the one statement that would fix whichever can be fixed by adding to the policies.

> [!check]- Answer & Why  
> `TerminateInstances` is an **explicit deny**. `ListUsers` is a **default deny**, so only it can be fixed by adding an Allow:
>
> 
>
```json
{ "Effect": "Allow", "Action": "iam:ListUsers", "Resource": "*" }
```
>
> Allowing `iam:*` would also work, but grants far more than the task needs.

> [!question] 3. Novel transfer: contain the stolen key  
> You now believe ana's key was stolen. You can: (a) power off `build01`, (b) block `203.0.113.25` on your office firewall, or (c) add a statement to ana's policies.
>
> Write the statement for (c). Choose your first step, and name what it does **not** stop.

> [!check]- Answer & Why
>
> 
>
```json
{ "Effect": "Deny", "Action": "*", "Resource": "*" }
```
>
> **Do (c) first.** It beats every Allow on calls made as ana, from any machine, and leaves `build01`'s running processes and memory intact. It also blocks new `AssumeRole` calls by ana. Allow a short time for the change to take effect, then confirm in the trail.
>
> **It does not stop calls made as `ProdReader`**, because those are judged by the role's policies. The 02:13:40 record means you should contain the role too, for example with a temporary-until-cleared Deny on it. This also interrupts legitimate users of the role, so tell its owner.
>
> Why not (a)? Powering off loses evidence held in memory and does nothing to a copied key. Why not (b)? The key can be used from another address, and your office firewall does not sit between an outside attacker and AWS.
>
> The host still needs isolating and investigating. Changing the policy contains the credential, not the server.

> [!question] 4. Spiral link to ch00.it04  
> For the 02:12:12 call, name the principal, the credential and the permission check result. If an attacker had Linux root on `build01` and used ana's key, whom would AWS see?

> [!check]- Answer & Why  
> Principal: cloud user `ana`. Credential: her long-term access key. Check: explicit deny.
>
> AWS would see **ana**. Linux root can read her key file, but Linux privileges mean nothing to the cloud permission check. To learn which Linux login did it, you need host evidence such as `auid`.

### Retention Anchors

**Primitives**

- Long-term access key: public key ID plus secret, valid until deactivated or deleted.
- Statement: Effect, Action, Resource.
- Assumable role: a separately permissioned identity taken on through a logged call.

**Causal edges**

- Holding the key → being treated as that user.
- Any matching Deny → denied.
- No Deny and no Allow → denied.
- Successful `AssumeRole` → later calls made as the role use the role's policies.

**Refuted misconceptions**

- "A role is a second user with a password." It has neither a password nor a long-term key.
- "A more detailed or newer Allow beats a Deny." A matching Deny wins.
- "Shutting down the host disables its key." A copy still works.
- "`AccessDenied` means nothing happened." Someone tried, and may try another path.
