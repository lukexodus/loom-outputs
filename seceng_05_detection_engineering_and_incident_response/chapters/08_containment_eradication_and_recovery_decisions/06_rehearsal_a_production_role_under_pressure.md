## Rehearsal: A Production Role Under Pressure

You are the incident lead. A live service is under attack, people depend on it, and every option costs something. Your job is to choose, say why, and say what would make you choose differently.

### Advance Organizer

**Where you are:** Chapter 8, Containment, Eradication, and Recovery Decisions. **Containment** means stopping the attacker from doing more harm, even before you have removed them for good.

**Refresher (ch08.it05):** containment actions have an order, because some only work after others, and some must happen together as a coordinated cutover.

**Connections:**

- *Containing Stolen Cloud Credentials (ch08.it04)* gave you the tools: cut off the credential source, deactivate keys, and revoke sessions by issue time.
- *Observed, Inferred, Unknown (ch04.it05)* gave you the discipline of separating what records show from what you conclude.

**The problem this unit solves:** a technically correct action can still be the wrong choice. It can stop paying customers, destroy evidence, or miss the path the attacker is actually using.

> [!question] Entry Prediction  
> A server in a group of four has an open reverse shell (a command prompt controlled remotely by an attacker). Its cloud role credentials are also being used from an unfamiliar outside address to download customer files. All four servers share that role.
>
> Which would you do, and why?  
> A. Terminate the server.  
> B. Shut down all four servers.  
> C. Block the outside address.  
> D. Isolate the server, then revoke the role's existing sessions.

> [!check]- Answer & Why  
> **D** is the best fit for this situation. There are two active paths: the shell on the server, and the stolen credentials being used *elsewhere*. Isolation closes the first, and revocation closes the second.
>
> A and B act on your servers, but the stolen session no longer needs them. C depends on the attacker keeping the same address. D has a cost, which you must estimate before you accept it.

### Concrete-to-Abstract Model

#### The case

`orders-api` takes customer orders. It runs on four identical virtual machines, `app-01` to `app-04`, behind a **load balancer** (a component that spreads requests across servers). The time is now 02:31 UTC, during the company's business day.

```text
R1 02:14:07Z app-03 execve pid=8812 ppid=2210 user=orders auid=unset exe=/usr/bin/dash
   argv="sh -c curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/orders-app-role"
R2 02:14:07Z app-03 execve pid=8813 ppid=8812 exe=/usr/bin/curl
R3 02:14:31Z app-03 pid=8840 ppid=2210 exe=/usr/bin/bash stdin=socket stdout=socket
   10.0.2.13:51544 -> 198.51.100.7:443 state=open
R4 02:19:31Z cloud ListRoles   session=orders-app-role/i-app03 key=ASIA...7Q
   sourceIP=203.0.113.45 errorCode=AccessDenied
R5 02:20:02Z cloud ListBuckets same session, key, and sourceIP
R6 02:23:48Z cloud GetObject   orders-exports/customers-day01.csv  same key
R7 02:26:50Z cloud GetObject   orders-exports/customers-day02.csv  same key
```

Process 2210 is the Java program running the orders service. The address `169.254.169.254` is the instance metadata service, which hands a virtual machine its temporary role credentials. This machine still answers that request without first requiring a session token. A **bucket**, such as `orders-exports`, is a cloud container for files.

#### Sort the evidence

| Grade | Statement |
| --- | --- |
| Observed | The orders service started a shell that requested role credentials (R1, R2). |
| Observed | A `bash` process has its input and output on an open outside connection (R3). |
| Observed | The session issued to `app-03` was used from an outside address to read two files (R4–R7). |
| Inferred | A flaw in the application let an outsider run commands. |
| Inferred | One actor controls both outside addresses. |
| Unknown | Whether the other three servers are also exploited. |
| Unknown | Whether more files were read. Data event records can arrive late, so two is a minimum. |

#### The structure

```mermaid
flowchart LR
  CU["Customers"] --> LB["Load balancer"]
  LB --> H["app-01, 02, 04"]
  LB --> B["app-03 compromised"]
  H -->|"use"| R["orders-app-role"]
  B -->|"uses"| R
  AT["Attacker at 203.0.113.45"] -->|"stolen session"| R
  R --> Q["Live orders"]
  R --> EX["Export files"]
  B -->|"open shell"| C2["198.51.100.7"]
  Q --> WH["Warehouse labels"]
  Q --> FI["Nightly finance run"]
```

The key fact in this picture is that **the attacker and your healthy servers use the same role**. A measure aimed at the role can hit both.

#### Three ideas that turn facts into a decision

**Business impact estimate:** a short calculation of what an action stops legitimate users from doing, for how long, and what that costs. Show the inputs so that others can correct them. Estimate the cost of *waiting* too.

**Reversibility of an action:** how quickly and completely you can return to the earlier state, and what is lost for good. Restoring a firewall rule is quick. Recovering the memory of a destroyed machine is impossible. Customer data already copied cannot be uncopied.

**Decision log:** a time-stamped record of each choice, the evidence you had, the options you rejected, the expected impact, and what would change the call. It lets a colleague challenge your reasoning now and understand it later, without hindsight filling the gaps.

#### The invariant

Choose the option that **cuts the path in use now** with the least total harm, counting both sides (acting and waiting) and giving extra weight to harm that cannot be undone.

```mermaid
flowchart TD
  E["Sort evidence: observed, inferred, unknown"] --> O["List options, including waiting"]
  O --> P{"Cuts the paths in use now?"}
  P -->|"No"| X["Not enough alone: combine or drop"]
  X --> O
  P -->|"Yes"| I["Estimate impact of acting and of waiting"]
  I --> V["Compare what cannot be undone"]
  V --> L["Choose and log, with change triggers"]
  L -->|"Trigger seen or review time reached"| E
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example, step 1: get the inputs

These are the figures for this scenario:

- Current demand is 150 orders per hour, and the average order is $40.
- Each server can handle 60 orders per hour.
- After revocation, a healthy server needs its role re-attached and its service restarted to get fresh credentials. This takes about 5 minutes, and all three can be done at once.
- The bucket holds 30 export files of about 4,000 customer records each.
- The attacker is reading about one file every 3 minutes.

#### Step 2: estimate both sides

**Isolating `app-03`:** three servers can handle $3 \times 60 = 180$ orders per hour, which exceeds the demand of 150. No lasting loss of capacity is expected, although requests in progress on `app-03` may fail.

**Revoking sessions:** revocation by issue time also denies the healthy servers, because their credentials were issued before the cutoff. If ordering stops for 5 minutes:

$$
150 \times \frac{5}{60} = 12.5 \text{ orders}
$$

That is about 13 orders, or $500 of sales ($12.5 \times 40$). It is a high-side figure if some customers simply retry.

**Waiting 30 minutes:** at the observed rate, $30 / 3 = 10$ more files could be read, or about 40,000 more records. Waiting for tonight's quiet period would expose all 28 remaining files within about $28 \times 3 = 84$ minutes.

#### Step 3: compare the options

| Option | Stops the shell? | Stops the stolen session? | Business impact | Reversibility |
| --- | --- | --- | --- | --- |
| Terminate `app-03` | Yes | No | Little | Memory lost for good |
| Shut down all four | Yes | **No** | $6,000 per hour | Poor if terminated |
| Block `203.0.113.45` for the role | No | Only from that address | Little | Quick |
| Deny the role reading exports | No | Only the file downloads | Little, if undone before finance needs them | Quick |
| Isolate `app-03` only | Yes | No | Little | Quick |
| **Isolate, then revoke and refresh** | **Yes** | **Yes** | **About $500** | Isolation is quick to undo; undoing revocation readmits the attacker |

#### Step 4: order the actions

1. **Record the live connections and process list on `app-03`** (seconds). Isolation may destroy this short-lived state.
2. **Isolate `app-03` and remove it from the load balancer.** Keep only your investigation access. The isolation must also cut connections that are *already open*, since some cloud firewall rule changes leave them running.
3. **Revoke `orders-app-role` sessions issued before now, and immediately refresh the three healthy servers.** Isolation comes first so that `app-03` cannot hand the attacker fresh credentials.
4. **Capture memory on `app-03`, then snapshot its disk**, and record integrity hashes. The machine stays running, so termination is not needed.

Memory capture follows revocation here because downloads are continuing from outside, and capturing memory on an isolated machine does not stop them.

#### Step 5: log it

```yaml
time: 2026-03-10T02:32Z
decider: incident lead
decision: isolate app-03; revoke orders-app-role sessions; refresh app-01, 02, 04
observed: [shell from orders service (R1-R3), role session used outside (R4-R7)]
inferred: [application flaw is the way in]
unknown: [other servers exploited?, files read but not yet logged]
rejected:
  terminate_app03: loses memory, leaves stolen session valid
  block_address: attacker can change address
  wait: about 40,000 more records per 30 minutes
impact_estimate: about 13 orders, up to about $500
reversibility: isolation quick to undo; undoing revocation readmits stolen session
change_call_if:
  - same process chain on app-01, 02, or 04
  - the stolen key appears in an AssumeRole record
  - refreshing credentials will take far longer than 5 minutes
review_at: 2026-03-10T02:45Z
```

Each trigger leads somewhere specific:

- **Another server shows the chain:** the way in is still open. Block the vulnerable request path, or take ordering offline.
- **The key was used to assume another role:** that second role's sessions need revoking too.
- **Refreshing would take 6 hours:** the outage could cost $150 \times 6 \times 40 = \$36{,}000$. Consider denying export reads now as a bridge while you shorten the refresh time. This leaves live orders exposed to the stolen session, so log that risk.

> [!question] Faded step: you finish the log entry  
> A long-term access key belonging to the user `ci-deployer` is normally used only by your build server. At 09:10 UTC it was used from an unfamiliar address: listing users was denied, then it assumed `deploy-role` successfully at 09:12. That session expires at 10:12. It is now 09:20.
>
> A release is due at 12:00. Issuing a replacement key and configuring the build server takes about 20 minutes. No other deployment is scheduled.
>
> **Decide:**
>
> 1. What action do you take?
> 2. What is the business impact estimate?
> 3. How reversible is it?
> 4. Name two things that would change the call.

> [!check]- Answer & Why  
> **Action:** deactivate the access key *and* revoke `deploy-role` sessions issued before now. Deactivation alone leaves the session obtained at 09:12 working until it expires.
>
> **Impact:** deployments pause for about 20 minutes. No deployment is scheduled in that period, and the 12:00 release should be unaffected. Expected customer impact is none.
>
> **Reversibility:** the key can be reactivated quickly. Removing the revocation would readmit the attacker's session, so treat that part as something you do not plan to undo. Your legitimate pipeline can assume the role again and receive a newer session.
>
> **What would change the call (any two):**
>
> - A change record shows the address is a newly added build runner. That competing explanation would make this legitimate use, although the denied user listing should still be explained.
> - Records show the assumed session created a new user, key, or role. Revocation would not remove those, so they need action too.
> - The build server is where the key was stolen. It must be cut off from the attacker before you place a replacement key on it.

#### Misconception repair: "The most thorough action is always right"

It sounds safe to shut down everything. In this case, doing so would:

- cost about $6,000 in sales for each hour,
- leave the stolen session downloading files, because it runs from the attacker's machine,
- and, if the servers were terminated, destroy memory evidence.

"Thorough" describes how much you act on. It says nothing about whether you acted on **the right thing**. The same applies to killing the compromised server as a first reflex.

The opposite shortcut also fails. Blocking one address is cheap and easy to undo, but addresses are low on the Pyramid of Pain: the attacker can change them at little cost. A cheap action is useful only if you know what it leaves open.

Nor should you delay just to collect more logs. Extra data earns a delay only when it could change your choice by enough to justify the harm that continues while you wait.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why can powering off every server fail to stop a cloud data theft that began on one of those servers?

> [!check]- Answer & Why  
> The server was where the credentials were **obtained**. Once copied, a temporary credential can be used from another machine until it expires or its permissions are denied. Powering off the source may stop new credentials being taken from it, but it does not invalidate the copy. You need an action at the point where requests are checked, such as revoking sessions issued before a cutoff.

> [!question] Transfer to a new case  
> At 16:40, a factory's file server is sending thousands of DNS queries with unique, encoded-looking subdomains under one rare domain. A script started by `cron` is producing them. No other host queries that domain.
>
> The production line needs this server until the shift ends at 18:00. It makes 200 units per hour, each worth $15 in margin, and isolating the server stops the line. No login to other machines has been seen so far.
>
> Choose an action for now. Give the impact estimate, the reversibility, and what would change your call.

> [!check]- Answer & Why  
> **A defensible choice:** block that domain at your resolver now, and block the server from sending DNS anywhere except that resolver. Capture memory and live connections. Plan to isolate at 18:00, and log the decision now.
>
> **Impact:** isolating immediately would stop the line for 80 minutes:
>
> $$
> 200 \times \frac{80}{60} \times 15 = \$4{,}000
> $$
>
> The DNS block should cost the line nothing, provided the line does not rely on that domain or on outside resolvers.
>
> **Reversibility:** both network rules can be restored quickly. Data already sent cannot be recalled.
>
> **Why not isolate now?** The one channel observed can be cut without stopping production. This does **not** prove the attacker has no other access, which remains unknown.
>
> **Isolate immediately if:** queries continue despite the block, the server contacts another rare destination, you see it logging in to other machines, or it turns out to hold highly sensitive data that is still being accessed. Any of these means the narrow action no longer covers the risk, or the cost of waiting has risen.
>
> A different choice can also be sound if its log entry weighs both sides and states its triggers. For example, a server holding medical records might justify stopping the line at once.

### Retention Anchors

**Core primitives**

- **Business impact estimate:** what stops, for how long, at what cost, using stated inputs.
- **Reversibility:** how you get back, and what is gone for good.
- **Decision log:** evidence, choice, rejected options, impact, and change triggers, written at the time.

**Causal edges**

- Credentials copied off a server → actions on that server no longer control the copy.
- A role shared by healthy and compromised servers → revoking its sessions disrupts both.
- Isolating the source before refreshing → fresh credentials do not reach the attacker through it.
- Waiting while theft continues → harm that may be permanent.

**Boundary conditions**

- A narrow action is enough only for the paths it actually cuts.
- An estimate is only as good as its inputs. Revisit it when they change.
- A reversible action still has a cost, and may let harm continue.
- The right call for one service can be wrong for another with different data, spare capacity, or dependents.
