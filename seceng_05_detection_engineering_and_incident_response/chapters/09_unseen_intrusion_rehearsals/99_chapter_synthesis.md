## Chapter 9 Synthesis: Unseen Intrusion Rehearsals

Each rehearsal used a method you can reuse when the attack is unfamiliar: check the evidence, explain what happened, detect it, stop it, then challenge your own answer.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["New bundle: hash and inventory"] --> B["Check quality: clocks, loss, field names"]
    B -->|"limits what you can order or rule out"| C["Rank: ongoing harm, evidence, reach"]
    C -->|"live credential or active transfer"| L["Tell the incident lead now"]
    C --> D["Anchor on one alert"]
    D --> E["Trace back: entry point and root cause"]
    D --> F["Trace forward: impact"]
    E --> G["Graded claims, entity status, Unknown list"]
    F --> G
    G -->|"behaviour the attacker needs"| H["Detection rule and memo: tests, volume, limit, bypasses"]
    G -->|"where the access lives"| I["Contain: preserve, cut source, revoke issued, remove persistence"]
    L --> I
    I --> J["Verify each step; record rollback or IRREVERSIBLE and approver"]
    H --> K["Red-team review: attack the weakest part"]
    J --> K
    K -->|"gap or new evidence"| M["Revise and record in the decision log"]
    M --> B
```

The arrows show dependencies. A clock error in the second box can produce a wrong root cause, which then produces a rule and a containment plan aimed at the wrong thing.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **A:** Entry point **B:** Root cause | Saying *where* the attacker got in | Saying *why* that worked | You close one door and leave the same weakness elsewhere |
| **A:** Confirmed **B:** Inferred (otherwise unknown) | A record directly shows the claim | Records support it but do not show it | A guess gets repeated as fact |
| **A:** Evidence of absence **B:** Blind spot | The source could record the event and lost nothing | Logging was off, delayed or incomplete | "No record" becomes "did not happen" |
| **A:** Time order **B:** Priority order | Explaining what caused what | Deciding what to handle first | You study the oldest event while harm continues |
| **A:** Indicator block **B:** Behaviour rule | Stopping a known address or file quickly | Catching the action even when those values change | The attacker switches address and you see nothing |
| **A:** Zero false alerts seen **B:** Upper limit on the false-alert rate | Reporting what happened in the test | Predicting what the rule may do in use | "0%" leads to unsafe automation |
| **A:** Cut the credential source **B:** Revoke issued sessions | Stopping new access from being created | Stopping access that already exists | One route stays open |
| **A:** Containment **B:** Eradication | Stopping further harm now | Removing the attacker's footholds and the weakness they used | A quiet system is mistaken for a clean one |
| **A:** Replay test **B:** Rubric review | Checking that the rule fires on recorded events | Checking the whole report and plan against listed criteria | A passing result is treated as proof nothing is missing |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: Four items, one analyst  
> You receive a new bundle and have hashed it. It contains:
>
> - A database proxy log: service account `report-svc` logged in from a new host at 10:02.
> - An endpoint log from that host: the process using that account started at 10:09.
> - A blocklist hit: adware on an unrelated laptop, quarantined at 07:00.
> - A network record: a large outbound transfer from the new host, still running.
>
> A time check shows the endpoint clock is 8 minutes fast. The proxy clock has been checked against a trusted reference.
>
> What do you do first? What is the correct order of the two log events?

> [!check]- Answer & Why  
> **First:** tell the incident lead about the active transfer and the service account that may be in the attacker's hands. Do this before finishing the timeline, because harm may be continuing.
>
> **Order:** correct the endpoint time: 10:09 − 8 minutes = **10:01**. The process started at 10:01 and the login followed at 10:02. The apparent "login before the process existed" was a clock error.
>
> **Adware:** rank it low. It is old, quarantined and so far unlinked. Record it as "no link found", not "unrelated", until you have checked shared accounts and hosts.
>
> **Why:** priority follows ongoing harm, evidence and reach. A blocklist name does not outrank observed behaviour.

> [!question] Problem 2: The "perfect" rule  
> A rule alerts when a document viewer starts a command interpreter. It was tested on 40 hosts for 15 days with zero false alerts. The fleet has 2,000 hosts. A colleague says, "0% false positives, so let it terminate hosts automatically. And exclude anything run from the finance plugin folder."
>
> You then find that 10 of the 40 test hosts sent no process events at all.
>
> Give the 95% upper limit and the daily false alerts it allows. Then answer the colleague.

> [!check]- Answer & Why  
> **Usable test units:** 30 hosts × 15 days = **450 host-days**. The 10 silent hosts add nothing, because the rule could not have fired on them.
>
> **Upper limit:** about 3/450 = **0.67% per host-day**.
>
> **Fleet volume:** 0.0067 × 2,000 = **about 13 false alerts per day** could still be consistent with the test.
>
> This may be optimistic, since similar hosts over the same days are not fully independent.
>
> **To the colleague:**
>
> - Zero observed is not a zero rate.
> - Automatic termination could hit legitimate hosts and destroy memory evidence, while stolen credentials keep working.
> - The exclusion gives an attacker a place to hide: anything run from that folder. If you need an exclusion, make it narrow and test the changed rule again.
> - List bypasses, such as running code inside the viewer process or using a program the rule does not count as an interpreter.

> [!question] Problem 3: Forty minutes left  
> An attacker used a long-lived deploy key from a build runner to assume a **deploy** role, then used that role to assume a **release** role. They added a scheduled pipeline that runs at 02:00. It is now 01:20. A suspicious process is running on the runner, and a memory capture takes about 15 minutes.
>
> The proposed plan is: delete the runner, block the attacker's IP, disable the key, close the ticket.
>
> Write a better order. For disabling the key, give the precondition, verification and rollback.

> [!check]- Answer & Why
>
> 1. **Tell the incident lead** that a live credential is involved.
> 2. **Preserve and isolate.** Save the pipeline definition and logs, cut the runner's network using a control the attacker could not have changed, and capture memory. Do not delete the runner.
> 3. **Cut the source:** disable the deploy key.
> 4. **Revoke issued access:** end the sessions for **both** roles.
> 5. **Remove persistence:** disable the scheduled pipeline **before 02:00**. If earlier steps are running late, do this sooner, since disabling it is quick and reversible.
> 6. **Look further:** check what either role created or changed, and replace other secrets the runner could read.
>
> **Disabling the key:**
>
> - *Precondition:* you have confirmed which key it is, which legitimate jobs depend on it, and that the owner or lead accepts the interruption.
> - *Verification:* a test call with that key is refused, and logs show no new sessions issued from it.
> - *Rollback:* re-enable the key. This also restores the attacker's ability to use it, so it needs a deliberate decision.
>
> **Why:** deleting the runner loses memory and leaves the cloud access alive. Blocking one address does nothing once the attacker changes it.

> [!question] Problem 4: Red-team this report  
> "An attacker at 203.0.113.50 stole customer data through the web portal. Root cause: 203.0.113.50. No files were read on the file server because no logs show it. The IP is blocked, so the incident is closed. Rubric score: 10/10."
>
> Your evidence: a portal log shows a successful login to a contractor account without multi-factor authentication (MFA), then an export request answered with 40 MB. Read auditing on the file server was off.
>
> Find at least four faults and rewrite the findings.

> [!check]- Answer & Why  
> **Faults:**
>
> - An IP address is not a root cause.
> - "Stole customer data" merges several claims without evidence for the contents.
> - Missing read logs prove nothing when auditing was off.
> - Blocking an IP does not secure the account or end its sessions.
> - A rubric score cannot show that nothing was missed.
>
> **Rewrite:**
>
> - **Confirmed:** a contractor account logged in from 203.0.113.50 without MFA. An export request from that session was answered with 40 MB.
> - **Inferred:** the login was unauthorised and the export contained customer data. Confirm with the account owner and by checking what the request selected.
> - **Entry point:** the portal login with the contractor account.
> - **Root cause (provisional):** contractor accounts could sign in without MFA.
> - **Unknown:** how the password was obtained, and whether files were read on the file server.
> - **Status:** open. Secure the account, revoke its sessions and check other contractor accounts.

### Novel Transfer Challenge

There is no compromised server here. Work out where the access lives.

> [!question] Challenge: The helpful help desk  
> It is **03:30 UTC** and you have just received an alert. Finance will pay supplier invoices at **05:00 UTC**.
>
| Source | Recorded time | Record |
| --- | --- | --- |
| Identity log (UTC) | 01:50 | Blocked sign-in for user S |
| Help-desk ticket (UTC+8) | 10:05 | MFA reset for user R; caller checked by employee number only |
| Identity log (UTC) | 02:14 | New authenticator registered for R |
| Identity log (UTC) | 02:16 | R signs in from an unfamiliar address |
| Cloud audit (UTC) | 02:21 | R grants "MailSync Helper" ongoing permission to read mail |
| Mail audit (UTC) | 02:25 | Rule forwards messages containing "invoice" to an outside address |
| Mail audit (UTC) | 02:40–03:10 | MailSync Helper reads 310 messages |
>
> In this service, app permissions keep working after a password reset, and existing sign-in sessions last until revoked. Audit records can arrive hours late.
>
> A colleague proposes: "Reset R's password, block the IP, done."
>
> 1. Build the timeline. Give the entry point, root cause and minimum dwell time (how long the attacker has had access).
> 2. Grade the findings.
> 3. Plan containment.
> 4. Propose a behaviour rule. It was replayed against 300 past MFA resets, all sending complete data, with zero false alerts. The organisation does about 20 resets a day. What can you claim?

> [!check]- Answer & Why  
> **1. Timeline (UTC):** 01:50 S blocked → **02:05** reset (10:05 − 8 hours) → 02:14 new authenticator → 02:16 sign-in → 02:21 app permission → 02:25 forwarding rule → 02:40–03:10 reads.
>
> - **Entry point:** sign-in to R's account.
> - **Root cause (provisional):** the help desk allowed an MFA reset on an employee number alone. How the caller also had R's password is a separate open question.
> - **Dwell time:** at least 02:16 to 03:30, or **1 hour 14 minutes**.
>
> **2. Grades:**
>
> - **Confirmed:** the reset, registration, sign-in, permission, rule, and **at least** 310 messages read by the app.
> - **Inferred:** the caller was not R, these actions are one intrusion, and invoice fraud is the aim. Check with R by a known phone number.
> - **Unknown:** how the password was obtained, whether forwarded mail was delivered, and whether other accounts are affected.
> - **User S:** no link established. Check for successful sign-ins before and after the blocked one.
>
> **3. Containment:**
>
| Step | Before acting | Verify | Rollback |
| --- | --- | --- | --- |
| Tell the lead and Finance; hold affected payments and check bank details by known contacts | Payment owner reached | Hold shows in the payment system | Release after checks |
| Save audit records, rule and permission details | Protected storage ready | Copies readable and hashed | Not needed |
| Remove the new authenticator, reset the password, lock further help-desk resets | R's identity verified out of band | New sign-in with the old methods fails | Restoring attacker access is not acceptable; R re-enrols |
| Revoke R's sessions | Lead approves | Old sessions are refused | **IRREVERSIBLE**; R signs in again |
| Revoke and block the app | Check for legitimate users of it | No new reads, allowing for log delay | Unblock, which may reopen access |
| Disable the forwarding rule | Rule saved | Test message is not forwarded | Re-enable, which reopens the leak |
>
> These steps should take place close together. Then search all accounts for the same app, forwarding address, sign-in address and reset pattern.
>
> The colleague's plan leaves the app permission, the forwarding rule, existing sessions and the weak reset process in place.
>
> **4. Rule:** alert when an MFA reset is followed within 60 minutes by a new authenticator **and** either an outside forwarding rule or a new mail-reading app permission.
>
> - **Limit:** about 3/300 = **1% of resets**. At 20 resets a day, that allows up to about **0.2 false alerts per day**, or one every five days.
> - **Assumptions:** the 300 resets are reasonably independent and typical, and the rule is unchanged.
> - **What the test does not show:** how many real attacks the rule catches. Replay this incident and variations of it.
> - **Bypasses:** waiting more than 60 minutes, stealing a session without any reset, or reading mail directly without a new rule or app.

**Before you leave this chapter,** ask of any new incident: *Can I trust the times? Where does the access live now? What would prove me wrong?*
