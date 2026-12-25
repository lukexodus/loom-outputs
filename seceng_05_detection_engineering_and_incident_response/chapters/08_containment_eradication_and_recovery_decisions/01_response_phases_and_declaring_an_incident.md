## Response Phases and Declaring an Incident

**[Unverified] This label covers the whole unit.** The incidents, names, log records, numbers and severity scale are made up for teaching. Sentences marked [Inference] are my own reasoning. Cited statements come from the cited publications.

### Advance Organizer

You can already rebuild what an attacker did from records. This unit starts the next job: **organizing what people do about it**.

We need one earlier idea first, because it decides when the work is finished. **Root cause versus entry point:** the entry point is where the attacker got in, and the root cause is the underlying weakness that let that work.

You will learn three things, in this order:

1. **A phase model**, which sorts activities by what they are trying to achieve.
2. **Declaring an incident and setting its severity**, which turns "that looks odd" into coordinated work.
3. **The incident lead**, the person who keeps that work coherent.

> [!question] Entry Prediction  
> A team finds an attacker on a web server. They delete the scheduled task the attacker added and block the attacker's IP address. Then a new record shows a credential from that server being used from a different address.
>
> Is the team (a) still moving forward, with one more item to tidy, or (b) back to working out what happened? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **(b), at least for this new thread.** The record shows the attacker can still act, through a route the team did not account for. Blocking one address did not remove the credential, and addresses are cheap to change. Work already under way on the server can continue, but someone has to reopen the question "what do they have?"

### Intuition to Formalism (Concreteness Fading)

#### Start with the records

A web server, `web-01`, runs a site. Process 1201 is `php-fpm`, the program that runs the site's code. A detection rule fires because it started a shell.

**Linux audit log** (long argument shown already decoded from hex):

```text
type=SYSCALL msg=audit(1797670931.114:8812): syscall=59 success=yes ppid=1201 pid=4410 uid=33 euid=33 comm="sh" exe="/usr/bin/dash"
type=EXECVE  msg=audit(1797670931.114:8812): argc=3 a0="sh" a1="-c" a2="curl http://169.254.169.254/latest/meta-data/iam/security-credentials/web-role"
```

This is 09:02:11 UTC on 19 December 2026. The website's process asked the instance metadata service for the machine's cloud credential.

**Cloud API audit log** (trimmed):

```json
{"eventTime":"2026-12-19T09:06:40Z","eventName":"ListBuckets",
 "userIdentity":{"type":"AssumedRole","arn":"arn:aws:sts::111122223333:assumed-role/web-role/i-0abc123example"},
 "sourceIPAddress":"203.0.113.77"}
```

That machine's credential is now being used from an outside address to list storage containers ("buckets").

#### Concept 1: the phase model

Each thing the team does has a purpose. A **response phase** is a named group of activities that share a purpose.

| Ask: what is this activity for? | Phase | Example from `web-01` |
| --- | --- | --- |
| Getting ready before anything happens | **Preparation** | Turning on audit logging, agreeing a severity scale |
| Finding out what happened | **Detection and Analysis** | Linking the shell to the cloud call |
| Stopping it from getting worse | **Containment** | Acting so the attacker cannot run more commands |
| Removing what the attacker added, and the cause | **Eradication** | Deleting their scheduled task, fixing the flaw |
| Returning to normal and checking it | **Recovery** | Putting the site back into service |
| Learning from it | **Post-Incident Activity** | Reviewing what was missed, improving rules |

The purpose decides the phase, not the tool. *Reading* the scheduled-task list (the crontab) is analysis. *Deleting* the attacker's line from it is eradication.

**About the source of this model.** The older NIST (US National Institute of Standards and Technology) guide, SP 800-61 Revision 2, used preparation, detection and analysis, containment, eradication and recovery, and post-incident activity. I split its combined middle phase into three boxes for teaching. [nvlpubs.nist.gov](http://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-61r2.pdf)

That guide is withdrawn. Revision 3 supersedes it and arranges the work by the six functions of NIST's Cybersecurity Framework 2.0, with Govern, Identify and Protect for preparation; Detect, Respond and Recover for response. It also says organizations should use whichever life cycle model suits them. We use phase names because they make sorting activities easy. [nvlpubs.nist.gov](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf)[insights.moraph.com](https://insights.moraph.com/nist-sp-800-61-rev-3-incident-response-csf-profile-explained)

#### The shape of the model

```mermaid
flowchart LR
    P["Preparation"] --> D["Detection and Analysis"]
    D --> C["Containment"]
    C --> E["Eradication"]
    E --> R["Recovery"]
    R --> L["Post-Incident Activity"]
    L -. "improves" .-> P
    C -. "new finding" .-> D
    E -. "new finding" .-> D
    R -. "new finding" .-> D
```

Solid arrows show the usual direction. Dotted arrows pointing back are part of the model, not a sign that someone failed.

> [!question] Checkpoint 1  
> Place each activity: (1) writing the list of who is on call, (2) searching cloud records for other uses of `web-role`, (3) removing an SSH key the attacker added.

> [!check]- Answer & Why  
> (1) **Preparation**: it readies the team before an incident. (2) **Detection and Analysis**: it finds out how far the attacker got. (3) **Eradication**: it removes something the attacker put in place. If (3) felt like containment, ask what it is for. A key added by the attacker is their own means of getting back, so removing it is removal of what they added. [Inference] Real teams may do one action for both purposes, and then naming both is reasonable.

#### Concept 2: declaring an incident

An **alert** is a rule saying "look at this". An **incident** is narrower. The older NIST guide defines it as a violation or imminent threat of violation of security policies, acceptable use policies or standard practices. [nvlpubs.nist.gov](http://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-61r2.pdf)

**Declaring** means saying officially, "This is an incident." It starts coordinated work: a lead is named and a severity is set.

Why not declare on every alert? Suppose your rules raise 200 alerts in a week and 4 are real. Precision is $4/200 = 2\%$. Declaring on every alert would start 196 false incidents.

So use a short test (this course's version):

1. A record shows activity that breaks the rules, or is about to.
2. A quick check finds no legitimate explanation, such as approved maintenance.

You do **not** need the root cause or the full extent first. Those are what the response goes on to find. PagerDuty, a company that publishes its process for service outages, advises starting it when unsure whether a response is needed. [docs.pagerduty.com](https://docs.pagerduty.com/ops-guides/incident-response-guide/what-is-an-incident.md)

#### Setting severity

**Severity** says how serious the incident is, so people know how urgently to act. "SEV" is short for severity level, and a lower number means more urgent. This is a teaching scale. Real organizations write their own.

| Level | Choose it when records show |
| --- | --- |
| **SEV-1** | The attacker reached sensitive data, **or** controls an identity that can change who has access (such as root or a cloud administrator), **or** data is leaving to them |
| **SEV-2** | Attacker activity that can still continue, with none of the SEV-1 items shown |
| **SEV-3** | An unauthorized attempt on one system that records show failed and stopped |

If you are torn between two levels, PagerDuty's rule is to treat it as the higher one. Here, "torn" means a specific record points toward the higher level and you have not yet confirmed or ruled it out. Being able to imagine something worse is not enough. [docs.pagerduty.com](https://docs.pagerduty.com/ops-guides/incident-response-guide/severity-levels.md)

Keep two questions apart:

- **Evidence grade** asks how sure you are.
- **Severity** asks how serious it is.

> [!question] Checkpoint 2  
> At 09:15 you have the two records above. No ticket or deployment explains them. You have not yet read what `web-role` is allowed to do. Declare? At what severity?

> [!check]- Answer & Why  
> **Declare, SEV-2.** Both parts of the test are met: a website process fetched a credential, that credential was used from outside, and nothing legitimate explains it. The attacker can still act. No record yet shows sensitive data read, permission control, or data leaving. Listing bucket names is not reading their contents. Write "`web-role` permissions: not yet checked" as an open gap. If you found that the role can change permissions and the attacker had done so, you would move to SEV-1.

#### Concept 3: the incident lead

The **incident lead** is the one named person who runs the response to this incident. In the older NIST description, the lead is held accountable for handling it and may do no hands-on work, instead coordinating handlers, gathering information, updating other groups and meeting the team's needs. PagerDuty calls the role Incident Commander and likewise says the job is to coordinate rather than make technical changes. [nvlpubs.nist.gov](http://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-61r2.pdf)[docs.pagerduty.com](https://docs.pagerduty.com/ops-guides/incident-response-guide/incident-commander)

The lead keeps current answers to:

- What is the severity, and why?
- Which phase is each strand of work in?
- Who is doing what?
- What is still unknown?

[Inference] Without one owner, one engineer might delete the attacker's scheduled task while another is still reading it for the timeline, and neither would tell the other. In a small team one person may hold several roles, but someone should still be the named lead.

#### Worked example: the whole morning

Dana is named lead. Read each row as *finding → phase → why*.

| UTC | What happens | Phase | Severity | Why |
| --- | --- | --- | --- | --- |
| Earlier | Audit rules and cloud logging set up | Preparation | none | Without them there is nothing to analyze |
| 09:03 | Alert: website process started a shell | Detection and Analysis | not set | An alert still needs a check |
| 09:16 | Declared, Dana leads | Detection and Analysis | SEV-2 | Test met, attacker can still act |
| 09:24 | Audit log shows shell 4410 also ran `crontab` | Detection and Analysis | SEV-2 | A way to persist, running as the website's user |
| 09:28 | Team acts to stop further commands on `web-01` | Containment | SEV-2 | Purpose: stop it getting worse |
| 09:34 | Engineer prepares to delete the scheduled task | Eradication | SEV-2 | Purpose: remove what was added |

Then, at 09:35, a repeat cloud search returns records that had not arrived at 09:15, plus later ones:

```json
{"eventTime":"2026-12-19T09:11:02Z","eventName":"AssumeRole",
 "userIdentity":{"arn":"arn:aws:sts::111122223333:assumed-role/web-role/i-0abc123example"},
 "requestParameters":{"roleArn":"arn:aws:iam::111122223333:role/backup-role","roleSessionName":"sync"},
 "responseElements":{"credentials":{"accessKeyId":"ASIAEXAMPLE2"}},
 "sourceIPAddress":"203.0.113.77"}
{"eventTime":"2026-12-19T09:19:47Z","eventName":"GetObject",
 "userIdentity":{"type":"AssumedRole","accessKeyId":"ASIAEXAMPLE2"},
 "requestParameters":{"bucketName":"example-customer-backups","key":"2026-12-18/customers.sql.gz"},
 "sourceIPAddress":"203.0.113.77"}
```

The first issues a new key. The second uses **that same key** to download a customer backup. The issued key is a strong link between them. The download appears because data-event logging was turned on during Preparation.

Dana now does three things:

1. **Raises severity to SEV-1.** Sensitive data was read and sent to the outside address.
2. **Sends the team back to Detection and Analysis** to ask what else `backup-role` touched.
3. **Widens containment** to the cloud side. The work on `web-01` was aimed at too small a problem.

> [!question] Checkpoint 3  
> A flow record then appears: database host `db-02` connected to `198.51.100.23:443`, server name `files.example.net`, 310 MB out and 1.2 MB in, at 09:21. Nothing yet ties it to the attacker. What does Dana do with it?

> [!check]- Answer & Why  
> Treat it as a **lead under analysis**, not as observed attacker activity. The upload is about $310/1.2 \approx 258$ times the download, which deserves a look. The traffic is encrypted, so the record does not show what was sent, and a backup job could look like this. Assign someone to find the process on `db-02` that opened the connection and to check whether the destination is expected. Severity is already SEV-1, so it does not change. The list of possibly affected systems is now an open question.

#### Faded example: your turn

> [!question] Fill in the blanks  
> A file watch on a build server records a new line in `/root/.ssh/authorized_keys` at 02:10. The writing process descends from a build job. No change request mentions it.
>
> Declare? ___. Severity? ___. Phase of "find which job ran and who started it"? ___. Phase of "delete the added line"? ___.

> [!check]- Answer & Why  
> **Declare: yes.** An unexplained key for root breaks access rules. **SEV-1:** the key grants control of root, an identity that can change who has access. This assumes a quick check confirms the line holds a key that nobody on the team owns. **Finding the job: Detection and Analysis**, because it establishes what happened. **Deleting the line: Eradication**, because it removes something the attacker added. Deleting it does not show how the job was able to write it, so the cause is still open.

### First-Principles Mechanism & Misconceptions

#### Why the phases loop

Each later phase rests on answers from analysis:

- **What did they reach?** This sets what to contain.
- **How did they get in, and why did that work?** This sets what to eradicate.
- **Can they still act?** This sets whether it is safe to recover.

Those answers are built from partial information. Records arrive late, searches widen, and the work itself turns up new things. When a finding **changes any of the three answers**, the work built on the old answer is incomplete, so you go back.

[Inference] Going back does not freeze everything. Different strands can sit in different phases at once: one person checks `db-02` while another finishes work on `web-01`. The lead tracks which is which. The older NIST guide notes that activity often cycles back to detection and analysis, for example to check for more infected hosts during cleanup. [nvlpubs.nist.gov](http://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-61r2.pdf)

#### Misconception: "Phases run once, strictly in order"

**Predict:** By 09:34 the team had analyzed, contained and started eradicating. Under this belief, what happens to the 09:35 records?

**Refute:** They would be filed as something to review afterwards. Meanwhile `backup-role` credentials would still be usable, and the team might put the site back into service believing the problem was limited to `web-01`.

**Repair:** The order describes how one strand of knowledge usually matures. It is not a one-way door. Go back whenever one of the three answers changes.

#### Two related traps

**"Containment means shutting the server down immediately."** The phase names a purpose, not a particular button. Shutting down `web-01` would not recall the credential already copied to `203.0.113.77`. That copy does not need the server, and a temporary credential works until it expires or something on the cloud side stops it. The next unit asks what you might lose by touching a machine too quickly.

**"We blocked the address, so it is contained."** A block acts on one indicator. The attacker can use another address while holding the same credential. Containment has to be judged by whether they can still act.

### Contrasting Cases

| Situation, after containment has begun | Changes one of the three answers? | What to do |
| --- | --- | --- |
| A second role was assumed with the stolen credential | Yes: what they reached | Go back to analysis for this strand |
| A second web server has the same flaw and the same unexplained shell | Yes: what they reached and can still do | Go back, then widen containment |
| **Non-example:** a second sensor reports the same shell (same PID and start time) | No: same event seen twice | Add it to the timeline as support and carry on |
| **Non-example of declaring:** a shell alert matches an approved maintenance task, confirmed with its owner | No violation shown | Close the alert, and consider a narrow, scoped exclusion |

The third row matters. More records are not the same as new findings. Ask what the record changes.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a team can return from Recovery to Detection and Analysis. Name the three questions whose answers can change.

> [!check]- Answer & Why  
> Later phases depend on conclusions drawn from incomplete information. A new finding can change **what the attacker reached**, **how they got in and why it worked**, or **whether they can still act**. Work built on the old answer is then incomplete. If your explanation was only "something new turned up", tighten it: a duplicate record is new but changes nothing.

> [!question] 2. Discrimination  
> Sort these: (a) checking that restored orders process correctly, (b) reading the attacker's scheduled task to see what it runs, (c) meeting to decide which log source was missing, (d) fixing the upload flaw.

> [!check]- Answer & Why  
> (a) **Recovery**: return to normal and check it. (b) **Detection and Analysis**: it finds out what happened, even though it looks at something you will later delete. (c) **Post-Incident Activity**: it learns from the event and feeds Preparation. (d) **Eradication**: it removes the cause.

> [!question] 3. Novel transfer  
> A developer's long-term access key is used from an unfamiliar address. Records show it successfully created a new user and an access key for that user. The developer says it was not them. The team declares, stops the developer's key from working and deletes the new user. While they prepare to return to normal work, a late record shows the same outside address creating a **second** new user with the original key, before it was stopped.
>
> State the severity, the phase the team goes to, and the incident lead's next moves.

> [!check]- Answer & Why  
> **SEV-1:** records show the attacker could create users and keys, which changes who has access. **Return to Detection and Analysis** from Recovery, because the second user means the attacker may still be able to act. That the original key is stopped says nothing about identities it created earlier. The lead assigns someone to list everything the original key created or changed, and everything those new identities then did. The lead also assigns containment of the second user, records the open unknowns and updates the people who need to know. Recovery waits on those answers.

> [!question] 4. Spiral link: root cause versus entry point  
> On `web-01`, the team removes the scheduled task. The site's upload page is the suspected way in, and `web-role` is still allowed to assume `backup-role`. Can they call eradication finished?

> [!check]- Answer & Why  
> **No.** The scheduled task is something the attacker left behind. The upload page is a **suspected** entry point, still to be confirmed from records. The weakness that let it work, such as missing checks on uploaded files, is a root cause to fix. The broad permission from `web-role` to `backup-role` is a second weakness, which turned a website compromise into a data loss. Removing only the task leaves both paths open. If the upload hypothesis is not confirmed, the question "how did they get in?" is still open, which keeps an analysis strand active.

### Retention Anchors

**Primitives**

- **Phase:** a group of activities with the same purpose.
- **Declaration:** the official start of coordinated incident work.
- **Severity:** how serious, set from what records show.
- **Incident lead:** the one person who owns coordination and the current picture.

**Causal edges**

- Unexplained violation → declare → name a lead and set severity.
- Finding changes reach, cause or ability to act → return to analysis → revise severity and plans.
- Root cause left in place → the same path remains open → recovery is premature.

**Refuted beliefs**

- Phases run once, in strict order. They loop.
- Shutting down a host contains everything that started there. Copied credentials live elsewhere.
- Blocking an address ends the attacker's ability to act. It blocks one address.
