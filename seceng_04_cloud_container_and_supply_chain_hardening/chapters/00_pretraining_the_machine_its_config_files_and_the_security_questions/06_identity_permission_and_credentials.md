## Identity, Permission, and Credentials

### Advance Organizer

You already know how one Linux machine decides who may open a file: it compares a process's user and group IDs with the file's permission bits. A server answering requests over a network has a harder problem. It cannot look inside the machine that sent the request, so it cannot see that process's IDs for itself. It has only what arrived in the message.

This unit answers three questions that you will ask of every deployment file later in the course:

1. **Who** does the server think is asking?
2. **What** is that caller allowed to do?
3. If someone **copies** the thing that says who they are, what can they do, and for how long?

> [!question] Entry Prediction  
> A nightly backup program holds a **token**, which is a long secret string. The server's rules say the backup program may **read** reports. The token was issued at 09:00 and stops being valid at 10:00.
>
> At 09:20 a stranger copies the string onto their own laptop. Write down what you expect for each request the stranger sends:
>
> 1. 09:25, read a report
> 2. 09:30, delete a report
> 3. 10:05, read a report

> [!check]- Answer & Why
>
> 1. **Succeeds.** The server receives a valid token and cannot tell that a different machine sent it.
> 2. **Refused.** The server accepts who the token stands for, but that caller has no permission to delete.
> 3. **Refused.** The token has expired, so the server no longer accepts it as saying who is asking.
>
> If you expected request 1 to fail because "the token belongs to the backup program", keep that guess in mind. It is tested directly below.

### Intuition to Formalism

#### Concrete: one server, one job, one token

A report server listens at IP address `10.0.0.5`, port `8443`. It keeps two sets of records, written here in **JSON** (a text format for key-value maps and lists):

```json
{
  "tokens": {
    "tok_7f3a9c": { "identity": "backup-job", "expires": "10:00" }
  },
  "policy": {
    "backup-job": [
      { "actions": ["read"], "resource": "/reports/*" }
    ]
  }
}
```

- `tokens` says **which caller** each secret string stands for.
- `policy` (the written permission rules) says **what that caller may do**. Each entry is called a **grant**.
- `/reports/*` means any name that begins with `/reports/`.
- If no grant matches a request, this server's answer is **no**.

On the backup machine, the token sits in a file:

```text
$ ls -l /etc/backup/token
-rw-r----- 1 backup backup 11 Dec 25 09:00 /etc/backup/token
```

The job reads the file and puts the string into its request:

```text
GET /reports/q3 HTTP/1.1
Host: 10.0.0.5:8443
Authorization: Bearer tok_7f3a9c
```

`GET` means "read this". The last line is a **header**, a labeled line of extra information sent with a request. Its label is confusing: it says `Authorization`, but its main job is to tell the server who is asking.

#### Representational: two checks in a row

```mermaid
flowchart TD
    A["Request arrives with an action, a resource, and a token"] --> B{"Check 1: Is this token known, unexpired, and not cancelled?"}
    B -- "No" --> C["401: I cannot tell who you are"]
    B -- "Yes, it stands for backup-job" --> D{"Check 2: May backup-job do this action on this resource?"}
    D -- "No" --> E["403: I know who you are, and the answer is no"]
    D -- "Yes" --> F["200: done"]
```

The numbers are **status codes**, which the server puts in its response to say how the request went.

| Check | Name | Question | Record consulted | Usual failure |
| --- | --- | --- | --- | --- |
| 1 | **Authentication** | Who is asking? | `tokens` | `401` |
| 2 | **Authorization** | May this caller do this? | `policy` | `403` |

The official name of `401` is "Unauthorized", even though it reports a failed *authentication*. Go by which check failed, not by the wording.

#### Abstract: the rules

- **Authentication** establishes which identity is making a request.
- **Authorization** decides whether that identity may perform this action on this resource.
- A **bearer credential** is a secret that is accepted from whoever presents it. A **credential** is anything used to authenticate, and the **bearer** is whoever is carrying it.

$$
\text{request allowed} = \text{authenticated AND authorized}
$$

For a copied bearer credential on a server like ours:

- **What** the copier can do is whatever the policy allows that identity.
- **How long** runs from the moment of copying until the server stops accepting the credential. That happens at **expiry** (its built-in end time) or **revocation** (someone cancels it on the server), whichever comes first.

$$
\text{time window} = \text{earlier of (expiry, revocation)} - \text{copy time}
$$

If that end point is already past when the copy is made, the window is zero.

#### Worked example: how much damage can the copy do?

**Facts:** the token was issued at 09:00 and expires at 10:00. It is copied at 09:20. The owner notices and revokes it at 09:45.

| Step | Reasoning | Result | Why this step matters |
| --- | --- | --- | --- |
| 1. Find the identity | Look up `tok_7f3a9c` in `tokens` | `backup-job` | The copier is treated as this identity |
| 2. Find the grants | Look up `backup-job` in `policy` | read `/reports/*` | This is the outer limit of what requests can do |
| 3. Test other requests | No grant for delete, or for `/payroll/` | `403` | Holding a token does not add permissions |
| 4. Find the end time | Earlier of 10:00 and 09:45 | 09:45 | Revocation shortened the window |
| 5. Subtract | 09:45 − 09:20 | **25 minutes** | This is how long the copy works |

After 09:45 the copy gets `401`. Reports downloaded before then **stay downloaded**. Cancelling a token stops new requests and undoes nothing.

#### Faded example: you finish it

> [!question] Complete steps 3 to 5
>
> 
>
```json
{ "deploy-bot": [
    { "actions": ["read", "write"], "resource": "/sites/blog/*" },
    { "actions": ["read"], "resource": "/sites/shop/*" }
] }
```
>
> The token for `deploy-bot` expires at 22:00. It is copied at 15:00 and revoked at 17:00.
>
> 1. Identity: `deploy-bot` (given)
> 2. Grants: read and write the blog, read the shop (given)
> 3. Can the copier write to `/sites/shop/home`? ______
> 4. End time: ______
> 5. Window: ______ . Without revocation it would have been ______ .

> [!check]- Answer & Why  
> 3. **No (`403`).** The shop grant lists only `read`. Permission to write the blog does not carry over to the shop.  
> 4. **17:00**, because revocation came before the 22:00 expiry.  
> 5. **2 hours.** Without revocation it would have been **7 hours** (15:00 to 22:00).

### First-Principles Mechanism & Misconceptions

#### Why a copy works

```mermaid
flowchart LR
    F["Token file, guarded by Linux permission bits"] -- "read by" --> J["Backup job"]
    F -- "copied by someone able to read it" --> T["Stranger's laptop"]
    J -- "Bearer tok_7f3a9c" --> S["Report server"]
    T -- "Bearer tok_7f3a9c" --> S
```

The permission bits are enforced by the **kernel on the backup machine**. They control who can read the file *there*. Once the characters have been read, they are just text, and the bits do not travel with them.

The server, on another machine, receives the message. Nothing in our request proves which program, process ID, or user ID produced it. The server can see the sender's IP address, but ours does not check it. Having the string is the whole proof.

#### Misconception 1: "A stolen token is useless outside the program it was issued to"

**Predict.** The stranger runs this from a laptop, using `curl`, a command that sends an API request. The `-i` option shows the status code, and `-H` adds a header.

```bash
curl -i -H "Authorization: Bearer tok_7f3a9c" https://10.0.0.5:8443/reports/q3
```

**Refute.** At 09:25, assuming the laptop can reach the server, the response is `200` and the report comes back. The laptop is not running the backup program, and the server never asked.

**Repair.** The token was *given to* the program, but it was not *tied to* the program. Treat a bearer token like cash: whoever holds it can spend it. Protect every place it can be read, including files, logs, and environment variables (named values handed to a process when it starts). On Linux, a process's starting environment appears in `/proc/<pid>/environ`, which the same user or root can normally read.

#### Misconception 2: "Proving identity is the same as being allowed"

**Predict.** The real backup job, with its real and unexpired token, sends `DELETE /reports/q3` (a request to delete that report).

**Refute.** The response is `403`. Check 1 passed, and check 2 found no grant for deleting.

**Repair.** A successful login settles *who*. It says nothing by itself about *what*. Because the two records are separate, you can change what `backup-job` may do without issuing it a new token.

#### Least privilege: shrinking what a copy is worth

You cannot guarantee that a secret is never copied. You can limit what the copy is worth.

**Least privilege** means giving an identity only the permissions its task needs, for no longer than it needs them.

Suppose the backup job must read every report, each night:

| Grant | Does the job work? | What a copier gets | Verdict |
| --- | --- | --- | --- |
| read, write, delete on `/*` | Yes | Read, change, or destroy everything | Far too broad |
| read on `/*` | Yes | Read everything, payroll included | Too broad |
| read on `/reports/*` | Yes | Read the reports | **Fits** |
| read on `/reports/q3` | No, other reports are refused | Read one report | Too narrow |

To write a fitting grant:

1. List the requests the task actually sends.
2. Grant those actions on those resources.
3. Set the expiry close to how long the task runs.
4. Confirm that a needed request returns `200` and an unneeded one returns `403`.

#### Boundary conditions

- **Extra checks narrow a copy's use.** If the server also requires the backup machine's IP address, the laptop in our example is refused. Someone sending from the backup machine itself still passes.
- **Some permissions ride inside the token.** Some systems write them into a tamper-evident token and do not look up the current policy on each request. Tightening the policy may then have no effect on tokens already issued.
- **A token that can create tokens outlasts its expiry.** If the grants allow issuing new credentials, the copier can make a fresh one before the old one ends.
- **No `*` does not mean small.** The grant `{"actions": ["write"], "resource": "/policy"}` names exactly one thing. If `/policy` is the permission rules themselves, its holder can write themselves any grant.
- **Encrypted connections solve a different problem.** The `https` in the address protects the token while it travels. It does not protect a token read from a file or sent somewhere by a script.

### Contrasting Cases

**Is it a bearer credential?** The test is whether a copy of what you saw is enough to make *new* requests.

| Case | What is sent | Can a copier make new requests? | Bearer? |
| --- | --- | --- | --- |
| API token in a header | The secret string | Yes | **Yes** |
| Website session cookie (a string your browser gets after login and sends back) with no extra checks | The cookie string | Yes | **Yes** |
| **Non-example:** each request carries a fresh proof computed with a private key (a second secret that is never sent) | The proof, not the key | No, a new proof needs the key | **No** |

In the third case, someone who can copy the key itself can still make proofs. The secret still needs protecting.

**Which check decides?**

| Request to the report server | Check 1 | Check 2 | Status |
| --- | --- | --- | --- |
| No token, read `/reports/q3` | Fails | Not reached | `401` |
| Expired token, read `/reports/q3` | Fails | Not reached | `401` |
| Valid token, delete `/reports/q3` | Passes | Fails | `403` |
| Valid token, read `/payroll/dec` | Passes | Fails | `403` |
| Valid token, read `/reports/q4` | Passes | Passes | `200` |

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why a copied bearer token works from a different machine. Say what the server receives and what it does not learn.

> [!check]- Answer & Why  
> The server receives a request containing the secret string, looks the string up, and takes the identity recorded for it. The request does not prove which program or user ID sent it. Unless the server adds another check, possessing the string is all that authentication requires.

> [!question] 2. Discrimination  
> For each, say whether authentication or authorization is at issue, and whether it behaved correctly.
>
> a. A user types the correct password, then is told they may not view the salary page, which is not part of their job.  
> b. A token with one mistyped character is rejected.  
> c. A job meant only to read reports deletes one and gets `200`.

> [!check]- Answer & Why  
> a. **Authorization, working correctly.** The password settled identity, and the permission check then said no.  
> b. **Authentication, working correctly.** The string matches no record, so there is no identity to check permissions for.  
> c. **Authorization, wrong.** The job was identified, but it was allowed something its task does not need. Either the grant is too broad or the server is not enforcing it.

> [!question] 3. Novel transfer  
> This file tells a build service (a server that runs scripts for you automatically) to publish a blog. `${{ secrets.SITE_TOKEN }}` means "insert the stored secret here when the job runs".
>
> 
>
```yaml
jobs:
  publish:
    steps:
      - run: ./upload.sh
        env:
          SITE_TOKEN: ${{ secrets.SITE_TOKEN }}
```
>
> The token lasts 90 days. Its grant is `{"actions": ["read", "write", "delete"], "resource": "/sites/*"}`. The task only writes files under `/sites/blog/`, and each run takes a few minutes.
>
> On day 10, a line someone slipped into `upload.sh` sends `SITE_TOKEN` to their own server. What can they do, and for how long? How would you limit this next time?

> [!check]- Answer & Why  
> **What:** read, write, and delete under every site, not only the blog.
>
> **How long:** 80 more days, unless someone revokes it sooner. The job finishing does not end the token.
>
> **Limit:** grant `{"actions": ["write"], "resource": "/sites/blog/*"}` and use a token that expires shortly after the run should finish, issued fresh for each run. Revoke the exposed token now.
>
> **What this does not fix:** the slipped-in line can still copy the new token and write to the blog while that token is valid. Least privilege limits the damage and does not prevent the copy.

> [!question] 4. Spiral link: Linux permission checks  
> The token file is changed to `-rw-r--r-- 1 backup backup`.
>
> a. Who on that machine can now read the token?  
> b. You change it to `-rw-------`. Does a copy taken earlier stop working?

> [!check]- Answer & Why  
> a. **Any user who can get through the directories on the path to the file.** The last `r--` gives read permission to "other". Root could read it under either setting.
>
> b. **No.** The permission bits control future reads of *that file*. The earlier copy is separate text, and the server never consults those bits. Revoke the token on the server and issue a new one.

### Retention Anchors

**Primitives**

- **Authentication:** who is asking?
- **Authorization:** may that identity do this action on this resource?
- **Bearer credential:** accepted from whoever holds it.
- **Least privilege:** only the permissions the task needs, only as long as it needs them.

**Causal edges**

- Valid credential → identity → policy lookup → allow or deny.
- Copied bearer credential → copier is treated as that identity.
- Broader grants → more a copy can do.
- Later expiry or slower revocation → longer a copy works.

**Refuted misconceptions**

- ~~"A stolen token only works in its own program."~~ A plain bearer token works for anyone who can send it to the server.
- ~~"Logged in means allowed."~~ Identity and permission are separate checks.
