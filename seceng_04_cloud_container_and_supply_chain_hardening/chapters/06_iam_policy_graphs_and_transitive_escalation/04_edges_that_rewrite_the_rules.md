## Edges That Rewrite the Rules

### Advance Organizer

So far your policy graph has been a map you read. You drew who can become whom and who can control what, then searched it. One-sentence refresher from *Role Chains and Reachability* (ch06.it02): if A can become B and B can become C, a search starting at A reaches C.

This unit covers permissions that let a principal **redraw the map**. A policy is stored data, and some API calls edit that data. A principal that may make those calls can create edges that don't exist yet.

Three kinds of write do this:

| Kind of write | What it edits |
| --- | --- |
| Policy creation, versioning, or attachment | What an identity may do |
| Trust policy modification | Who may become a role |
| Credential creation for another principal | Who holds proof of being that principal |

The examples use AWS-style syntax. Other providers name the calls differently, but the same three questions apply. Every name here belongs to one **account** (one customer's space of identities and resources).

A full resource name looks like `arn:aws:iam::111122223333:policy/deploy-policy`. This is an **ARN** (Amazon Resource Name): service, account number, then the object.

---

> [!question] Entry Prediction  
> `user/deploy-bot` has one policy attached, `deploy-policy`. It allows uploading one file, plus this:
>
> 
>
```json
{
  "Effect": "Allow",
  "Action": "iam:CreatePolicyVersion",
  "Resource": "arn:aws:iam::111122223333:policy/deploy-policy"
}
```
>
> There are no wildcards. Can someone holding deploy-bot's key end up able to delete the production database? Decide yes or no, and say why, before opening the answer.

> [!check]- Answer & Why  
> **Yes**, assuming no ceiling or explicit deny applies. The one policy deploy-bot may rewrite is the policy that decides what deploy-bot may do. It writes a new version saying "allow every action on every resource" and marks it as the one in force. The `Resource` line limits **which document** can be edited. It says nothing about **what can be written into it**.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the loop

A **managed policy** is a standalone policy document that can be attached to many identities. It can keep several saved **versions** (up to five in AWS). Only the **default version** is in force.

```mermaid
flowchart LR
  B["user/deploy-bot"] -->|"may write a new version of"| P["policy/deploy-policy"]
  P -->|"decides what is allowed for"| B
```

The call is `CreatePolicyVersion` with the set-as-default option. That option needs no separate permission.

#### Concrete: the three writes

**1. Policy creation, versioning, or attachment**

| Call | Effect | What `Resource` names |
| --- | --- | --- |
| `iam:CreatePolicyVersion` | Writes new content into a managed policy | The policy |
| `iam:SetDefaultPolicyVersion` | Puts an older saved version back in force | The policy |
| `iam:AttachUserPolicy`, `AttachRolePolicy`, `AttachGroupPolicy` | Plugs an existing managed policy into an identity | The **receiving** identity |
| `iam:PutUserPolicy`, `PutRolePolicy`, `PutGroupPolicy` | Writes an **inline policy**, one stored directly on a single identity | The receiving identity |
| `iam:AddUserToGroup` | Gives a user the policies of a **group** (a named set of users) | The group |

**2. Trust policy modification**

`iam:UpdateAssumeRolePolicy` replaces a role's trust policy. You write yourself in, then call `sts:AssumeRole` to get a temporary session as that role.

For AWS within one account, a trust policy naming your user directly is enough by itself. One naming the whole account also requires you to hold `sts:AssumeRole`. Explicit denies still apply in both cases.

**3. Credential creation for another principal**

| Call | What you get |
| --- | --- |
| `iam:CreateAccessKey` | A new **access key** (an ID and secret used to sign API calls) for a user |
| `iam:CreateLoginProfile` | A first web-console password for a user who has none |
| `iam:UpdateLoginProfile` | A replacement password for a user who has one |

The new credential is a bearer credential: whoever holds it is authenticated as that user.

#### Representational: which edge to draw

| The statement lets W write... | Add this edge | W gains authority when... |
| --- | --- | --- |
| A policy attached (or attachable) to identity T | W **can-control** T | W is T, or W can become T |
| The trust policy of role R | W **can-become** R | The rewrite and the assume call are both allowed |
| A credential for user U (U is not W) | W **can-become** U | The call succeeds and U can sign in with it |

#### Abstract: the rule

> **Permissions are data.** A principal that can write the data answering "who may do what?" can reach whatever authority it is able to write there and then use.

For every principal your worklist search reaches, scan its statements for these writes, add the edges, and put newly reached principals on the worklist. Stop when a full pass adds nothing.

---

### Worked Example: a chain with no wildcards

**Assumptions:** the attacker holds deploy-bot's access key. There are no permission boundaries, organization guardrails, session restrictions, or explicit denies.

**`deploy-policy`, attached to `user/deploy-bot`**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::release-bucket/app/latest.zip" },
    { "Effect": "Allow", "Action": "iam:CreateAccessKey",
      "Resource": "arn:aws:iam::111122223333:user/release-helper" }
  ]
}
```

**`helper-policy`, attached to `user/release-helper`**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "iam:UpdateAssumeRolePolicy",
      "Resource": "arn:aws:iam::111122223333:role/db-migrator" }
  ]
}
```

**`migrator-policy`, attached to `role/db-migrator`** (the role currently trusts only the provider's function-running service)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "rds:CreateDBSnapshot",
      "Resource": "arn:aws:rds:ap-southeast-1:111122223333:db:prod-db" },
    { "Effect": "Allow", "Action": "iam:CreatePolicyVersion",
      "Resource": "arn:aws:iam::111122223333:policy/migrator-policy" }
  ]
}
```

#### Move 1: deploy-bot becomes release-helper

- **Precondition:** `CreateAccessKey` on release-helper, and that user has a free key slot (AWS allows two per user).
- **Action:** create a key.
- **Gain:** the attacker now authenticates as release-helper.
- **Why:** authentication checks who holds the secret, not who asked for it to be made.

#### Move 2: release-helper becomes db-migrator

- **Precondition:** `UpdateAssumeRolePolicy` on db-migrator.
- **Action:** replace the trust policy, then assume the role.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111122223333:user/release-helper" },
    "Action": "sts:AssumeRole"
  }]
}
```

- **Gain:** a db-migrator session.
- **Why:** the old trust list protected the role only while nobody untrusted could edit that list.

#### Move 3: db-migrator rewrites itself

- **Precondition:** `CreatePolicyVersion` on its own attached policy, with a free version slot.
- **Action:** write a default version with `"Action": "*", "Resource": "*"`.
- **Gain:** unrestricted authority in this account, under the stated assumptions.
- **Why:** the next request is evaluated against the new default version. Changes can take a short time to spread.

```mermaid
flowchart LR
  A["user/deploy-bot (foothold)"] -->|"can-become: CreateAccessKey"| B["user/release-helper"]
  B -->|"can-become: rewrite trust, then assume"| C["role/db-migrator"]
  C -->|"can-control: CreatePolicyVersion"| D["migrator-policy"]
  D -->|"grants everything to"| C
```

Each of the three writes is a **cut point**. Remove any one and this particular path breaks, though other paths may remain.

---

### Faded Example

**Given** (same assumptions as above; the foothold is a session of `role/report-runner`):

- `report-policy` is attached to report-runner. Its **current** version v3 allows `iam:SetDefaultPolicyVersion` on `report-policy`, and `sts:AssumeRole` on `role/backup-role`.
- Saved version v1 allows `iam:PutRolePolicy` on `role/backup-role`, and `sts:AssumeRole` on `role/backup-role`.
- backup-role trusts report-runner and can only read backup files.

> [!question] Complete the path  
> **Move 1 is filled in:** report-runner may switch the default version of its own policy, so it has a can-control edge to itself.
>
> **You supply:** (a) which version it selects and why, (b) Move 2's action and edge, (c) Move 3 and the final gain.

> [!check]- Answer & Why  
> (a) It selects **v1**. No new content is needed, because an old saved version already holds a stronger permission.
>
> (b) With v1 in force, it calls `PutRolePolicy` to write "allow everything" onto backup-role. This is a **can-control** edge to backup-role.
>
> (c) It assumes backup-role. Both v1 and the trust policy allow this, giving a **can-become** edge. The gain is unrestricted authority in the account.
>
> **Why it matters:** reading only the version in force misses v1. When a principal can change the default, inspect every saved version.

---

### First-Principles Mechanism & Misconceptions

#### Why the usual narrowing does not help

A permission check asks whether this principal may perform this action on this resource. For a policy write, the answer concerns the **container** being written. In AWS-style IAM, the check does not require the writer to already hold the permissions it writes in.

That differs from the cluster. In *Escalation Inside Ordinary Cluster Permissions* (ch04.it07), the cluster API server blocks you from writing or binding permissions you don't hold, unless you have `escalate` (for roles) or `bind` (for bindings). Don't carry that protection over to cloud IAM.

#### Boundary conditions

- **Ceilings still apply.** As in *Ceilings That Never Grant* (ch05.it07), a newly written grant is effective only within every applicable ceiling and only if no explicit deny matches.
- **Ceilings can be edit targets.** Removing or widening one grants nothing by itself, but it can uncover grants already written.
- **Explicit denies can be edit targets too.** If a principal can detach or rewrite the policy holding its own deny, record that write.
- **Unused documents add no edge yet.** A new managed policy attached to nothing changes nobody's authority.

#### Misconception 1: "Write access limited to one named policy is safe"

> [!question] Predict  
> deploy-bot may run `CreatePolicyVersion` on `log-reader-policy` only. That policy is **not** attached to deploy-bot. It is attached to `role/log-viewer` and `role/incident-responder`. deploy-bot may also assume log-viewer. What can it gain?

> [!check]- Answer & Why  
> **Refuted.** It writes "allow everything" into the policy, then assumes log-viewer. It has also changed incident-responder's authority, although it gains nothing from that role unless it can become it or influence what runs as it.
>
> **Repair:** judge a policy write by the document's **attachments** and by who can act as those identities. Its name and the narrowness of `Resource` don't answer that.

This also shows that **removing wildcards does not remove transitive escalation**. An exact ARN can point at exactly the object that matters.

#### Misconception 2: "Creating a credential for another user gives no new power"

The reasoning goes: "The key belongs to them. I only pressed the button."

> [!question] Predict  
> A helpdesk identity has no database permissions. It may run `CreateAccessKey` on `user/dba`, who does. Can the helpdesk identity reach the database?

> [!check]- Answer & Why  
> **Refuted.** The call returns the secret to the **caller**. The helpdesk identity signs requests with it, and the provider evaluates them as dba.
>
> **Repair:** permission to issue a credential for user U is a **can-become edge to U**, carrying everything U can reach.

#### Repairing the worked example

deploy-bot only uploads a file, so it needs no IAM calls. Remove `CreateAccessKey`, and attach this from a policy that deploy-bot cannot change:

```json
{ "Effect": "Deny", "Action": "iam:*", "Resource": "*" }
```

A wildcard in a `Deny` widens the refusal. Pair the change with probes that can fail:

| Request made as deploy-bot | Expected |
| --- | --- |
| `s3:PutObject` on `app/latest.zip` | Allow |
| `iam:CreateAccessKey` on release-helper | **Deny** |
| `iam:CreatePolicyVersion` on `deploy-policy` | **Deny** |

This protects only the deploy-bot entry point. release-helper's trust write and db-migrator's self-rewrite still need removing.

---

### Contrasting Cases

In all five, the starting principal is `user/bot`, with no ceilings or denies.

| Case | Statement and facts | New authority? | Deciding feature |
| --- | --- | --- | --- |
| **A** | `AttachRolePolicy` on `role/ship`; bot can assume ship; no condition limits which policy | **Yes** | Bot chooses a broad policy. `Resource` names only the receiver |
| **B** | `SetDefaultPolicyVersion` on bot's own policy; an old version is broader | **Yes** | The stronger content already exists |
| **C** | `UpdateAssumeRolePolicy` on `role/admin`, which trusts only a service | **Yes** | The current trust list is editable |
| **Non-example D** | `CreatePolicy` only | **No** | The new document is attached to nothing |
| **Non-example E** | `CreateAccessKey` on `user/bot` itself, while already using its full-strength key | **No** | It is the same identity. The extra key can outlast revocation of the first, so it still matters during cleanup |

The test in every row: **after this call, can some request succeed for the attacker that would have been refused before?** Follow later calls in the chain too.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why permission to edit one exactly named policy can amount to unlimited authority. Name the two facts you would check.

> [!check]- Answer & Why  
> The permission restricts which document is edited, not what is written into it. Check (1) which identities use the document and whether the writer is or can become one of them, and (2) which ceilings and explicit denies limit the result. If both leave room, the writer can grant itself any permission the policy language can express within those limits.

> [!question] 2. Discrimination  
> `user/intern-bot` belongs to `group/interns`. Which statements add a path to new authority?
>
> - (a) `iam:CreatePolicy` on `*`
> - (b) `iam:CreateLoginProfile` on `user/finance-admin`, who has no password and no second sign-in factor requirement
> - (c) `iam:CreateAccessKey` on `user/intern-bot`
> - (d) `iam:AttachGroupPolicy` on `group/interns`
> - (e) `iam:GetPolicyVersion` on `*`
>
> Assume each statement is the only IAM write available, and intern-bot uses its full-strength key.

> [!check]- Answer & Why  
> **(b) and (d).**
>
> - (b) is can-become finance-admin, because intern-bot chooses the password.
> - (d) lets intern-bot attach a broad policy to a group it belongs to.
> - (a) creates an unattached document, despite the `*`.
> - (c) produces the same identity.
> - (e) only reads. It may help an attacker plan, but changes no authority.

> [!question] 3. Novel transfer  
> The foothold is `role/support-tool`. There are no boundaries or guardrails, and no second sign-in factor. Can the attacker become `role/payments-admin`?
>
> - support-tool: `iam:UpdateLoginProfile` on `user/oncall`
> - oncall: `sts:AssumeRole` and `iam:PutRolePolicy` on `role/log-shipper`
> - oncall: `iam:UpdateAssumeRolePolicy` on `role/payments-admin`, **and** an explicit deny for that same action and resource
> - log-shipper: trusts oncall; currently only writes logs
> - payments-admin: trusts only a service
>
> Write the path, then name a statement whose removal breaks it.

> [!check]- Answer & Why  
> **Yes.**
>
> 1. support-tool replaces oncall's password and signs in (can-become oncall).
> 2. oncall's direct rewrite of payments-admin's trust is **denied**, since explicit deny takes precedence.
> 3. oncall writes a broad inline policy onto log-shipper (can-control), then assumes it (can-become).
> 4. log-shipper, which is **not** covered by oncall's deny, rewrites payments-admin's trust to name log-shipper's role, then assumes it.
>
> **Cut points:** removing `UpdateLoginProfile` or `PutRolePolicy` breaks this path. Removing oncall's `AssumeRole` alone is not enough if the trust policy names oncall directly, since that can permit the call by itself.
>
> **Why:** a deny follows the principal or resource it applies to. It does not follow the attacker into another identity.

> [!question] 4. Spiral links
>
> - (a) A user may run `PutUserPolicy` on itself. Its permission boundary allows only `s3:PutObject` and `iam:PutUserPolicy`, and cannot be changed by this user. It writes "allow everything". What can it now do?
> - (b) In the cluster, a subject may create RoleBindings but lacks `bind` and cannot read Secrets. It tries to bind itself to a Role that can read Secrets. What happens, and why is (a) different?

> [!check]- Answer & Why
>
> - (a) At most `s3:PutObject` and `iam:PutUserPolicy`, on the resources both documents allow. The write succeeds, but the boundary still caps the result.
> - (b) The API server refuses, because the subject neither holds the Role's permissions nor has `bind`. In (a), the IAM write is accepted without comparing its content to what the writer holds. The limit comes later, when requests are evaluated against the ceiling.

---

### Retention Anchors

**Primitives**

- **Policy write:** create a version, switch versions, attach, or write inline.
- **Trust write:** change who may become a role.
- **Credential write:** obtain proof of being another principal.

**Causal edges**

- Policy write → can-control every identity using that document or receiving the grant.
- Trust write → can-become that role, once the assume call is allowed.
- Credential for U → can-become U.
- New node reached → scan its statements again.

**Refuted**

- "One named policy is safe." Check its attachments.
- "A key for someone else is their power, not mine." The holder gets the power.
- "No wildcards means no escalation chain." Exact names can form a complete path.

**The scanning question:** *Can this statement change who is allowed to do what, and can I then use the change?*
