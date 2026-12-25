## Chapter 5 Synthesis: Detection as Code and the Pyramid of Pain

The chapter in one line: **match what is costly for the attacker to change, check that your data can see it, test it like software, then try to break it.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Attacker changes a value: hash, IP, domain"] --> B["Exact indicator match is lost"]
    A --> C["Old value in intact logs is still searchable"]
    B --> D["Pyramid of Pain: what is costly to change?"]
    D --> E["Find a step the attacker's goal requires"]
    E --> F{"Do your sensors record it?"}
    F -->|No| G["Cannot detect: fix collection or choose another step"]
    F -->|Yes| H["Write rule: requires, select, exclude narrowly"]
    H --> I{"Is one event enough?"}
    I -->|No| J["Sequence: entity link, order, time window"]
    I -->|Yes| K["Test with alert cases and quiet cases"]
    J --> K
    K --> L["Mutate: try to evade your own rule"]
    L -->|Gap found| M["Save as a test case, then fix"]
    M --> H
    L -->|Residual written down| N["Shadow on live data"]
    N -->|False positive or miss| M
    N -->|Reviewed diff| O["Promote to paging"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Indicator match** vs **behavior detection** | You need to find known affected hosts or search history | You need to keep catching the activity after values change | Expecting a blocklist to last, or throwing away useful indicators |
| **Attacker cost** vs **precision** | Asking how hard it is to escape the match | Asking what share of alerts are real | Assuming a rule higher on the pyramid must be less noisy |
| **Single-event rule** vs **sequence rule** | One record carries enough evidence | Only the linked combination is suspicious | A noisy single rule, or a sequence joining unrelated events |
| **Timed step** vs **stored state** | The next action should follow within a window | The fact stays relevant for a long time, such as a service ancestor | A short window forgets the context |
| **`NO_MATCH`** vs **`BLIND` / `SKIP`** | The rule compared the record and did not select it for alerting | The result must not be read as that comparison | Reading silence as safety (none of the three means safe) |
| **Selection** vs **exclusion** | Describing the behavior you want | Removing a named, evidenced legitimate activity | A broad exclusion hides attacks |
| **Tests** vs **shadow** | Checking that saved cases still behave | Seeing what the rule matches on live data | Going from green tests straight to paging |
| **Test replay** vs **evasion mutation** | Protecting known behavior from regressions | Looking for ways to reach the goal without matching | Believing "all tests pass" means "cannot be evaded" |

### Interleaved Practice Set

Write your prediction before opening each answer. The rule syntax is illustrative.

> [!question] Problem 1: The helpful health check  
> A rule should catch a web service (`webd`) starting a shell.
>
> 
>
```yaml
requires: [parent_name, process_name, command_line, user]
selection:
  parent_name: webd
  process_name: [sh, bash]
exclude_health_check:
  user: monitor
  command_line_contains: "healthcheck.sh"
```
>
| Record | Parent | Process | Command line | User |
| --- | --- | --- | --- | --- |
| A | webd | sh | `sh -c id` | www |
| B | webd | sh | `sh -c /opt/healthcheck.sh` | monitor |
| C | webd | sh | `sh -c "id; /opt/healthcheck.sh"` | www |
| D | webd | sh | `sh -c "id; /opt/healthcheck.sh"` | monitor |
| E | python3 (started by webd) | sh | `sh -c id` | www |
>
> 1. Which records alert?
> 2. Which quiet results worry you, and what would you change?

> [!check]- Answer & Why  
> **1. Only A and C alert.**
>
> - **A:** selection is true and the exclusion is false.
> - **B:** both exclusion conditions are true, so it is suppressed as intended.
> - **C:** the text matches but the user does not. Conditions in one block are AND, so the exclusion is false.
> - **D:** both conditions are true, so it is suppressed.
> - **E:** the immediate parent is `python3`, so the selection is false.
>
> **2. D and E.**
>
> - **D** shows that "contains" can be satisfied by adding the allowed text to another command. Save D as an alert case first, then require the exact command line `sh -c /opt/healthcheck.sh`, and replay every case. This still does not catch someone who alters the script itself.
> - **E** shows that one extra process step evades a parent check. Use process creation records to remember that `webd` is an ancestor. Then test a double fork, and expect more legitimate matches from the broader rule.

> [!question] Problem 2: "Delete the hash rule"  
> A behavior rule sees 500,000 benign events a day and wrongly fires on 0.02% of them. On average there is 1 real attack event a day, and the rule catches it. A separate hash rule has fired twice this month, both times correctly.
>
> A teammate says: "The behavior rule is higher on the pyramid, so it is more precise. Delete the hash rule."
>
> 1. What is the behavior rule's precision?
> 2. What happens if better joining information lowers the false positive rate to 0.001%?
> 3. Is your teammate right?

> [!check]- Answer & Why  
> **1. About 1%.** False alerts are 500,000 × 0.0002 = 100 a day. Precision is 1 / (1 + 100) ≈ 0.99%.
>
> **2. About 17%.** False alerts fall to 500,000 × 0.00001 = 5 a day. Precision is 1 / (1 + 5) ≈ 16.7%. No extra event volume is needed if the joining information is already available. This assumes the real attack is still caught.
>
> **3. No.**
>
> - Height on the pyramid describes the attacker's cost to escape, not your precision.
> - The hash rule has been right so far, although two alerts are a very small sample.
> - The hash is still useful for finding affected hosts and searching history.
> - The behavior rule is there for the day the file changes.

> [!question] Problem 3: The silent sequence  
> A rule alerts when an SSH key file is written for an account, then that account logs in by key **on the same host within 10 minutes**. The only test is one captured attack, and it passes. Shadow has been silent for two weeks. A teammate wants to start paging.
>
> 1. Name the link, order and window.
> 2. The login record arrives before the file-write record, but its event time is later. What should happen?
> 3. Do you approve? Which cases would you add?
> 4. How would an attacker evade the rule cheaply?

> [!check]- Answer & Why  
> **1.** The link is host plus account. The order is key write, then login. The window is 10 minutes.
>
> **2.** It should alert, if the gap is within the window. Order by event time, not arrival time, and allow for clock differences.
>
> **3. Not yet.** With no matches, precision is undefined, and silence may mean the feed or field extraction is broken. Check that both event types are arriving. Then add:
>
> - Quiet: same account, different host (tests the link).
> - Quiet: same host, different account (tests the link).
> - Quiet: login clearly before the write (tests order).
> - Quiet: login 11 minutes after the write (tests the window).
> - Alert: records arriving out of order (tests event-time handling).
>
> **4.** Wait 11 minutes. A 60-minute window only means waiting 61. Calculate the cost of any longer window, and write the remaining gap in the residual statement.

> [!question] Problem 4: A very clean new fleet  
> A rule requires `parent_name`. A newly added group of servers sends process records without that field, and the dashboard shows zero alerts for them. Your manager says they are clean and suggests adding DNS logs to be sure. Separately, a report names a domain the attacker used last month and has since abandoned.
>
> 1. What do the zero alerts tell you?
> 2. Will DNS logs repair the rule?
> 3. Is the abandoned domain worthless?

> [!check]- Answer & Why  
> **1.** They do not show the servers are clean. The rule lacked a field it needs, so it could not judge the behavior.
>
> **2. No.** DNS logs do not supply `parent_name`. Fix the sensor or field extraction, add a captured record as a test case, and replay the suite.
>
> **3. No.** If you have intact DNS logs from that period, search them for hosts that contacted it. It may be of little use for new activity and still very useful for finding past compromise.

### Novel Transfer Challenge

> [!question] The friendly calendar app  
> Your company uses a hosted email service. An attacker emails staff a link to "approve" a third-party app. Approval lets the app read the user's mail, and it then downloads thousands of messages. No malware runs on any laptop. In this service, the approval keeps working after a password reset.
>
> You have two logs:
>
> - **Grant log:** time, user, app ID, app name, permissions.
> - **Mail access log:** time, user, app ID, number of messages read.
>
> The first report lists the app's name, ID and web domain.
>
> 1. Which of your matches disappear if the attacker registers a new app?
> 2. Design a detection: required data, behavior, link, order, window and one exclusion.
> 3. Give two evasions and one route your behavior does not cover.
> 4. How do you contain the incident and roll out the rule?

> [!check]- Answer & Why  
> This is one reasonable design. The numbers are starting guesses to check against your own data.
>
> **1.** A new app can have a new ID, name and domain, so matches on those are lost. Keep them for searching history and finding other affected users.
>
> **2. Behavior:** an app gains permission to read mail and then reads a lot of it.
>
> - **Requires:** time, user, app ID, permissions, message count.
> - **Order:** grant with mail-read permission, then mail access.
> - **Link:** the same user and app ID. The ID joins the events but is not a listed bad value.
> - **Window:** more than 500 messages read within 24 hours of the grant.
> - **Exclusion:** the exact ID of an approved backup app, with the reason and approval evidence recorded. Do not exclude by app name, which the attacker may choose.
>
> **3. Evasions:**
>
> - Read fewer than 500 messages in the first 24 hours.
> - Wait more than 24 hours before reading.
>
> Spreading reads across many users is another option if each user stays under the threshold.
>
> **A route not covered:** the attacker steals a password or session and reads mail without granting a new app. A compromised app that is already excluded is another gap.
>
> **4. Containment:** revoke the app's grant and access tokens. Confirm in the access log that reads have stopped. A password reset alone is not enough here. Then search for the same app ID across all users.
>
> **Rollout:** add alert cases, quiet cases and the mutants you decide to fix. Replay them through the live matching code, merge to shadow, check that both feeds are arriving, review the matches, and promote through a reviewed diff. Containment of the current incident should not wait for this rollout.
