## Chapter 8 Synthesis: Containment, Eradication, and Recovery Decisions

One question runs through the whole chapter: **what can the attacker still do, and what will your next action change?** Containment stops their access, eradication removes their ways back, and recovery restores service while you check that both worked.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Unexplained violation"] --> B["Declare: name a lead, set severity"]
    B --> C["Analyze: what can the attacker still do?"]
    C --> D["Capture what disappears soonest"]
    D --> E["Sequence containment: stop makers, then what they made"]
    E --> F["Host action: isolate, suspend or terminate"]
    E --> G["Credential action: deactivate keys, deny old sessions"]
    F --> H["Eradicate: inventory footholds, rebuild, rotate, fix root cause"]
    G --> H
    H --> I["Recover: restore service, watch for re-entry"]
    I --> J{"Exit criteria met?"}
    J -->|"Yes"| K["Blameless review: owned actions with tests"]
    J -->|"Blind period: restart window"| I
    J -->|"Re-entry seen"| C
    H -->|"New foothold found"| C
    C -->|"Reach, cause or ability to act changed"| B
    L["Decision log and business impact estimate"] -.-> E
    K -.->|"Better rules and data"| A
```

The arrows that point backward matter. A new finding sends you back to analysis, and that is the process working as intended.

### Side-by-Side Discrimination Table

| Confused pair (A vs B) | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Network isolation** vs **suspension** | The harm needs the network | Damage is happening locally, or an implant may react to losing contact | Isolation alone lets local damage continue |
| **Suspension** vs **termination** | You still need the process state | State is captured or not needed, and execution must end | Termination loses memory, while persistence and child processes can remain |
| **Disk snapshot** vs **memory capture** | You need one volume preserved as it is now | You need what is running and held in memory | A snapshot misses memory and stops nothing |
| **Deactivate key** vs **issue-time deny** | A long-term `AKIA` key can still be used | Temporary sessions already exist | Deactivating leaves sessions alive; a deny leaves the key able to make new ones |
| **Watch longer** vs **act now** | Harm is limited, you can see activity, and the answer would change the plan (set a tripwire and stop time) | Those conditions do not hold | Watching becomes unplanned delay while harm continues |
| **Containment** vs **eradication** | You need to stop current access | You need to remove every way back | A quiet attacker is mistaken for a removed one |
| **Rebuild** vs **clean** | The attacker had root or changes may be unrecorded | Changes are limited and you can account for all of them | Cleaning leaves what you never found |
| **Issue new secret** vs **kill old secret** | Legitimate users need a replacement | Always, for any exposed secret | The copied value still works |
| **Service restored** vs **incident closed** | Customers can be served again | Exit criteria are met with evidence | Monitoring stops while the attacker can still return |

### Interleaved Practice Set

> [!question] Problem 1: "Just reboot it"  
> A Linux server has a process whose `/proc/<pid>/exe` link shows `(deleted)`. It holds an outbound connection to an unknown address. The server has a cloud role. You see no local damage and no sign that the program reacts to losing contact. A teammate says, "Reboot it, then block that address."
>
> What is wrong with this, and what do you do instead?

> [!check]- Answer & Why  
> **What is wrong**
>
> - A reboot destroys volatile state, including your way to recover the deleted program through `/proc`. It also runs any persistence again.
> - Blocking one address blocks only that address.
> - Neither action touches role credentials that may already be copied.
>
> **A sound order**
>
> 1. Declare, name a lead, and start the decision log.
> 2. Record live connections and the process that owns them.
> 3. Copy the program through `/proc/<pid>/exe` and capture memory. Save both off the suspect disk, hash them, and record the hashes separately.
> 4. Isolate the server, keeping an exception for your collector. Verify that old connections and provider paths are not still open.
> 5. After the source is cut, deny role sessions issued before a time later than the cut. Refresh healthy servers that share the role.
>
> If data were leaving quickly, you might isolate before the longer memory capture. Isolation leaves the process running, so its memory is still there to collect. Log the reason.

> [!question] Problem 2: "I deactivated the key"  
> An attacker used a user's `AKIA` key to call GetSessionToken and to assume the role `deploy`. From `deploy` they assumed `backup-admin`, and there they created a new IAM user with its own access key. A responder has deactivated only the original key.
>
> What can the attacker still do, and how do you close it?

> [!check]- Answer & Why  
> **Still open**
>
> - The GetSessionToken session, which can still assume roles the user is allowed to assume.
> - The `deploy` session.
> - The chained `backup-admin` session.
> - The new user's key.
>
> **Close them in one prepared burst, makers first**
>
> 1. Deactivate the new user's key, and check that user for other keys or a console password.
> 2. Put an issue-time deny on the **original user** for the GetSessionToken session.
> 3. Put issue-time denies on **both** `deploy` and `backup-admin`, with a cutoff later than the time you closed the sources that can create new sessions.
> 4. Refresh healthy workloads that use those roles.
>
> **Then state your gaps.** `backup-admin` could create a user, so look for other things it created or changed: roles, trust policies, functions. Your cutover covers only the footholds you know about.

> [!question] Problem 3: The quick repair  
> An attacker had root on a web server and added a scheduled job. The team proposes to (a) delete the job and its program, (b) add a second database password for the application, and (c) if problems continue, restore last night's server image. The first sign of intrusion was three days ago.
>
> Judge each step.

> [!check]- Answer & Why
>
> - **(a) Not enough.** With root, unrecorded changes are possible. Rebuild from known-good sources instead of cleaning.
> - **(b) Incomplete.** The old password must stop working. Give the new one only to the rebuilt system, or the attacker may read it too.
> - **(c) Unsafe.** Last night's image was made after the intrusion began, so it may carry the attacker's changes. Use a source the attacker could not alter. An earlier date helps but does not prove that.
>
> Preserve evidence before destroying the old server, fix the weakness that let the attacker in, and inventory every other secret that server could read.

> [!question] Problem 4: "Two quiet days"  
> Service has run for 48 hours with no alerts. The log collector was down for 6 of those hours. The rule for "new access key created" has never been tested. Your manager wants to close the incident.
>
> Do you agree?

> [!check]- Answer & Why  
> **No.** Customers being served shows that service is restored, not that the attacker is gone.
>
> - The 6-hour gap was not observed. Recover those records if possible. Otherwise restart the window for what was unobserved.
> - An untested rule's silence tells you nothing. Trigger it safely and confirm the record arrives, is usable, and raises the alert.
> - Write each exit criterion as claim, evidence, proof of sight, window, and owner.
>
> Even a complete quiet window only limits risk weakly. It never proves absence.

### Novel Transfer Challenge

> [!question] The release pipeline  
> Your company has a **build server** that compiles the product, signs it, and publishes it for customers to download. At 09:00 you learn that an unknown program is running on it. The server holds:
>
> - a code-signing key stored as a file
> - a token that can publish packages
> - a cloud role that two healthy build servers also use
>
> A routine feature release is due at 12:00. Sales says a delay will upset 40 customers, but the contract allows two more days.
>
> Decide: (1) what you do, and in what order, (2) whether the release ships, and (3) what you need before calling this recovered.

> [!check]- Answer & Why  
> **1. Actions**
>
> - Declare. Severity is high because the records show an unknown program on a system that can sign and publish. Name a lead and start the log.
> - Do the quick live capture, then memory and program capture. Snapshot the disk.
> - Prepare the cutover while capturing: revoke the publish token, stop use of the signing key, and isolate the server with a collector exception.
> - After isolation, deny older sessions of the shared role and refresh the two healthy servers. Expect brief disruption to them.
> - Do not watch longer by default. A malicious signed package reaching customers may be permanent harm.
>
> **2. The release does not ship at 12:00.** The known cost is upset customers, with two days of contractual room. The unknown risk is shipping altered software under your signature. Record that estimate and what would change it, for example the release turning out to be an urgent security fix.
>
> **Eradication**
>
> - Rebuild the build server from known-good sources, and check that the source repository, dependencies, and images were not writable by the attacker.
> - Replace the signing key and publish token, and confirm the old ones are dead. For the signing key, check whether customers' systems actually reject a revoked certificate. If they may not, that is a gap to tell customers about.
> - Check the healthy build servers before trusting them.
> - Check **already published packages**. Rebuilding the server does not vouch for anything it produced earlier.
>
> **3. Recovery criteria, for example**
>
| Claim | Evidence | Proof of sight | Window and owner |
| --- | --- | --- | --- |
| Old token cannot publish | A controlled attempt is refused | The attempt appears in registry logs | Before release; named engineer |
| No unauthorized packages exist | Published files match trusted builds or recorded releases | The list covers the whole exposure period | Before release; release owner |
| No re-entry | No suspicious sign-ins, publishes, signing or processes | Test events raise each alert | Agreed monitoring period; incident lead |
>
> Finish with a blameless review. Ask why one server could read the signing key and publish directly, then assign fixes with tests.
>
> **The key move:** this server is a *maker*. What it signed and published can keep working after the server is gone.
