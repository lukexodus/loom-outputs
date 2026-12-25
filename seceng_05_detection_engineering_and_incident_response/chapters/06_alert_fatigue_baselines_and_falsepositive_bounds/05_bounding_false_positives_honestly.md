## Bounding False Positives Honestly

### Advance Organizer

You are in Chapter 6, on alert fatigue. From ch05.it06 you know how to treat a detection as software: replay attack and benign data against it, then run it in shadow mode, where its alerts are recorded but page nobody. From ch06.it02 you know that the thing you count (events, processes or host-days) changes the base rate, and so changes what a percentage means.

Now suppose your new rule runs over benign (known non-attack) data and raises **zero** false alerts. This unit answers one question: **how noisy could that rule still be in production?**

> [!question] Entry Prediction  
> A rule is replayed on 100 benign host-days (one host-day is one machine observed for one day). It raises no alerts. What is the strongest honest claim about its false positive rate (FPR)?
>
> - **A.** It is 0%.
> - **B.** It is below 1%, because 100 tries produced no failure.
> - **C.** It could plausibly be as high as about 3%.
> - **D.** Nothing at all can be said.

> [!check]- Answer & Why  
> **C**, provided the assumptions later in this unit hold. A rule that false-alerts on 3% of host-days would still get through 100 of them silently about 5 times in 100. A rule with a 1% rate would do so about 37 times in 100, so B claims too much. D is too pessimistic, because a 20% rate would almost never stay silent that long.

### Concrete-to-Abstract Model

#### The grounded case

Your rule says: **alert when a shell starts and one of its ancestors is the web server.** During an attack replay, Linux audit logs these two records for one event (they share serial number 9021):

```text
type=SYSCALL msg=audit(1798012800.412:9021): arch=c000003e syscall=59 success=yes ppid=1187 pid=4410 auid=4294967295 uid=33 euid=33 comm="sh" exe="/usr/bin/dash"
type=EXECVE  msg=audit(1798012800.412:9021): argc=3 a0="sh" a1="-c" a2="id"
```

Process 1187 is a PHP web worker, so the ancestry walk matches and the rule fires. A benign health check (a scheduled "are you still up?" request) starts `curl` from a system service, so the rule stays silent.

You then replay 100 benign host-days, and all of them are silent.

#### Representing what silence can hide

Imagine the rule really does false-alert on some fraction $p$ of benign host-days. Each host-day then stays quiet with probability $1-p$. For 100 separate host-days **all** to stay quiet, multiply that number by itself 100 times.

| True FPR per host-day | Calculation | Chance all 100 are silent |
| --- | --- | --- |
| 0.1% | $0.999^{100}$ | about 90% |
| 0.5% | $0.995^{100}$ | about 61% |
| 1% | $0.99^{100}$ | about 37% |
| 2% | $0.98^{100}$ | about 13% |
| 3% | $0.97^{100}$ | about 5% |
| 5% | $0.95^{100}$ | about 0.6% |

You can check the 3% row by hand in two stages. Ten copies of $0.97$ multiply to about $0.737$, and ten copies of $0.737$ multiply to about $0.048$.

A silent test fits a zero rate, but it also fits many rates above zero. The test cannot tell them apart.

#### The invariant: the rule of three

We need a cut-off for "too unlikely to believe". This unit uses the common choice of 5%.

The **upper bound after zero false alerts** is the rate at which a silent test would have only a 5% chance of happening. With $n$ trials (the separate benign items tested):

$$
(1-p_{\max})^n = 0.05
$$

A shortcut called the **rule of three** gives the answer:

$$
p_{\max} \approx \frac{3}{n}
$$

Check it by repeated multiplication:

| $n$ | $3/n$ | $(1-3/n)^n$ |
| --- | --- | --- |
| 30 | 10% | about 0.042 |
| 100 | 3% | about 0.048 |
| 300 | 1% | about 0.049 |
| 1000 | 0.3% | about 0.050 |

The result stays close to 0.05 and slightly under it, so $3/n$ errs a little on the cautious side. Use it when $n$ is about 30 or more.

**Why 3?** In the 100-trial table, rates of 1%, 2% and 3% correspond to expecting 1, 2 and 3 false alerts in the test. Their silence chances are about 0.37, 0.13 and 0.05. Each extra expected alert multiplies the chance of silence by roughly 0.37, and three such multiplications bring you to about 0.05.

This is called a **95% confidence** bound. It means that if the true rate were above the bound, a silent run this long would happen less than 5 times in 100. It does not mean the rate *is* $3/n$. The rate may well be far lower, or zero.

#### The two conditions that carry the bound

**Independence assumption.** Multiplying the chances is valid only if each trial is a separate draw, so that knowing one result tells you nothing about the next. A rule given identical input returns an identical answer. If a cron job runs the same command 10,000 times, you have tested one behaviour 10,000 times, not 10,000 behaviours.

**Representative test window.** The period and machines you tested must contain the same kinds of benign activity, in similar proportions, as the place where the rule will run. A bound measured on web servers says nothing about build servers.

```mermaid
flowchart TD
    A["Silent test: n benign trials"] --> B{"Did the rule see every counted trial?"}
    B -- No --> B1["Recount only what it saw"]
    B -- Yes --> C{"Is each trial a separate draw?"}
    C -- No --> C1["3/n is too optimistic: choose a more separate unit"]
    C -- Yes --> D{"Does the window match production?"}
    D -- No --> D1["No bound for untested behaviour"]
    D -- Yes --> E{"Was the rule fixed before this test?"}
    E -- No --> E1["Retest on fresh data"]
    E -- Yes --> F["95% upper bound on FPR: 3/n"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the web shell rule

The figures here are assumed for illustration. You replay 14 days of benign records from 20 web hosts: 1,400,000 `execve` records (program starts) and zero alerts. Production has 200 similar hosts.

**Step 1: Resist the event count.**  
$3 / 1{,}400{,}000$ is about 0.0002%, which looks superb.  
*Why this is suspect:* each host starts 5,000 programs a day, and 2,880 of those come from one health check running every 30 seconds. These are copies, not separate draws.

**Step 2: Choose a more separate unit.**  
Count host-days: $20 \times 14 = 280$, all silent.  
*Why:* one host on one day is less tightly tied to another host-day than two runs of the same script are. [Inference] They are still not fully independent, since identical hosts run identical jobs, so treat the result as optimistic.

**Step 3: Apply the bound.**

$$
\frac{3}{280} \approx 1.07\%
$$

*Why:* up to about 1.07% of benign host-days could contain a false alert, and your test would still plausibly be silent.

**Step 4: Convert to daily work.**  
$200 \times 1.07\% \approx 2.1$ false-alerting host-days per day, at the upper bound.  
*Why:* analysts have a limited number of cases they can handle, not a limited percentage. This figure counts **hosts that alert**. If a looping script trips the rule, one such host-day could emit hundreds of alerts.

**Step 5: Reconnect to base rates (ch00.it09).**  
Assume 1 host-day in 10,000 has a real web shell, and the rule catches all of them. Across 200 hosts that is 0.02 true host-days per day. At the false-alert bound:

$$
\text{precision} = \frac{0.02}{0.02 + 2.14} \approx 0.9\%
$$

*Why it matters:* the silent test still allows fewer than 1 in 100 alerting host-days to be real. It also allows much better precision, but it has not shown it.

**Step 6: Name what would break it.**  
If the 14 days contained no software release, and releases run a shell from the web worker, then the bound does not cover release days.

#### Faded step: a beaconing rule

A beacon is malware contacting its controller on a timer. Your rule alerts when a host connects to one destination with very low jitter. The traffic is encrypted, so the rule sees only flow details:

```json
{"ts":"2026-12-10T02:00:00Z","src":"10.20.4.17","dst":"203.0.113.50","dport":443,"bytes_out":1184,"bytes_in":5020}
{"ts":"2026-12-10T02:05:00Z","src":"10.20.4.17","dst":"203.0.113.50","dport":443,"bytes_out":1190,"bytes_in":5018}
{"ts":"2026-12-10T02:10:01Z","src":"10.20.4.17","dst":"203.0.113.50","dport":443,"bytes_out":1184,"bytes_in":5020}
```

> [!question] Complete the calculation  
> The rule was silent on 50 Linux servers for 12 days of benign traffic. Production is 1,000 machines, including developer laptops running chat apps and software updaters.
>
> 1. $n =$ ___ host-days
> 2. Upper bound $\approx$ ___
> 3. If all 1,000 machines behaved like the tested servers, worst-case false-alerting host-days per day $=$ ___
> 4. Which condition fails for this production fleet?

> [!check]- Answer & Why
>
> 1. $n = 50 \times 12 = 600$.
> 2. $3/600 = 0.5\%$. As a check, $0.995^{600}$ is about 0.049.
> 3. $1{,}000 \times 0.5\% = 5$ per day.
> 4. **Representative test window.** Chat apps and updaters often contact servers on timers, which is the very behaviour the rule selects. No laptop was tested, so 5 per day is not a bound for this fleet. Test laptops separately and state a separate bound for them.

#### Misconception repair

> [!warning] "Zero false positives in testing means the false positive rate is zero."  
> Zero is what you **observed**. The rate is what the rule would do across all the benign activity it has yet to meet. In the earlier table, a rule with a 1% rate passed 100 host-days silently more than a third of the time.

Three related traps:

- **"More log records make the bound tighter."** Only new, separate trials do that. Another million copies of the health check add almost nothing.
- **"We edited the rule until this data was silent, so the bound applies."** The silence was built in. Freeze the rule, then test it on data you did not use for editing.
- **"No false positives means the rule is good."** A rule that never fires also has none. Attack replay tests must show that it still catches the behaviour.

The bound can also fail quietly. If sensors lost events under load or some hosts had a coverage gap, those trials never reached the rule. After a new deployment tool or operating system upgrade, the old test may no longer represent production.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A rule alerts when credentials belonging to a virtual machine's instance role are used from an IP address other than that machine's. A typical record:
>
> 
>
```json
{"eventTime":"2026-12-20T03:14:07Z","eventName":"ListBuckets","userIdentity":{"type":"AssumedRole","arn":"arn:aws:sts::111122223333:assumed-role/report-worker/i-0abc12345def67890"},"sourceIPAddress":"198.51.100.23"}
```
>
> A colleague says: "It was silent on 90,000 benign API calls from 5 instances over 30 days, so its FPR is zero."
>
> Production has 600 instances. Some receive a new public address after a restart, while all 5 test instances kept fixed addresses. The team can absorb 8 false-alerting instance-days per day.
>
> 1. Explain causally why silence does not show a zero rate.
> 2. Using instance-days, find the bound and the worst-case daily load. Can you claim it fits capacity?
> 3. How many silent instance-days would the arithmetic require?
> 4. Would collecting that many from the same 5 instances settle it?

> [!check]- Answer & Why
>
> 1. A rule with a small non-zero rate still has a sizeable chance of passing every trial, because $(1-p)^n$ is not close to zero when $p$ is small compared with $1/n$. Silence therefore cannot separate zero from small rates.
> 2. $n = 5 \times 30 = 150$, so the bound is $3/150 = 2\%$. That gives $600 \times 2\% = 12$ per day. You **cannot claim** it fits within 8. This does not prove the load will exceed 8. The 90,000 calls are not the right $n$, because repeated calls from one instance at one address give the rule much the same question each time.
> 3. Solve $600 \times \dfrac{3}{n} \le 8$, which gives $n \ge 225$ instance-days.
> 4. **No.** Those instances never changed address, and an address change is a direct route to a false alert here. The window is not representative. You need separate trials that include restarts and address changes. Repeated days from 5 machines also strain independence.

### Retention Anchors

**Core primitives**

- **Trial:** one benign item, in a stated unit, that the rule actually evaluated.
- **Rule of three:** after zero false alerts in $n$ independent, representative trials, the 95% upper bound on the FPR is about $3/n$.
- **Daily load:** the bound multiplied by daily production units, in the same unit as the test.

**Causal edges**

- Small true rate → silence is still likely → zero observed does not mean zero rate.
- More separate trials → silence is harder to get by luck → tighter bound.
- Copied trials → less information than the count suggests → $3/n$ is too optimistic.
- Untested behaviour → no evidence about it → no bound for it.

**Boundary conditions**

- State the unit, $n$, the hosts and the dates alongside every bound.
- Recheck after the rule, sensors or environment change.
- The bound concerns false alerts only. It says nothing about recall.

**One-line recall:** "Zero in $n$" means "plausibly up to $3/n$, for traffic like what I tested."
