## Bounded State and Slow Attackers

### Advance Organizer

**Where you are.** You are building streaming detection pipelines, which judge records as they flow in. You already have sequence rules (step A, then step B, same entity, within a time window). This unit asks what such a rule must **remember**, for how long, and what that memory costs.

**Prerequisite refresher (late and out-of-order events).** Records can arrive after newer ones, so the pipeline uses a *watermark*, its working claim that records older than a given event time have now arrived.

**Problem solved.** A rule cannot remember everything forever. You will learn to estimate the memory a rule needs and to say which slowed-down attacks it will miss.

> [!question] Entry Prediction  
> A rule says: "A web server on a cloud machine spawns a shell, and **within 6 hours** that machine's cloud role is used from somewhere else." To save memory, an engineer changes 6 hours to 1 hour. An attacker then waits almost 4 hours between the two steps.
>
> What does the pipeline show? (a) a delayed alert, (b) an error saying data was discarded, or (c) nothing unusual at all. Say why before opening the answer.

> [!check]- Answer & Why  
> **(c).** When the second step arrives, the rule looks for the first step and finds nothing. "I deleted it" and "it never happened" produce the same empty lookup. Unless you deliberately record what you are giving up, the blind spot is silent.

### Concrete-to-Abstract Model

#### The case: three records, one machine

A cloud virtual machine has an **instance ID** (its unique name in the cloud provider). Here `web-07` is instance `i-0f3a9c`.

```text
[1] Linux process event (eBPF sensor)
2026-03-02T09:14:07Z host=web-07 pid=4121 ppid=900 parent_exe=/usr/bin/java
  exe=/bin/dash argv="sh -c curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/web-app"

[2] Egress flow record (payload encrypted)
2026-03-02T09:14:09Z src=10.0.4.17:51522 dst=203.0.113.50:443
  sni=cdn-sync.example bytes_out=2310 bytes_in=412

[3] Cloud API audit record
2026-03-02T13:02:31Z eventName=AssumeRole principal=assumed-role/web-app/i-0f3a9c
  sourceIPAddress=198.51.100.23 requestedRole=role/data-export
```

- **Record 1:** a Java web application started a shell that asked the metadata service for the machine's temporary credentials.
- **Record 2:** the machine sent a small upload to an outside address. That it carried the credentials is `[Inference]`, because the flow record shows sizes, not contents.
- **Record 3:** the machine's role was used from an address that is not the machine's (assume your address inventory confirms this).

The gap between records 1 and 3 is **3 h 48 m 24 s**, or 13,704 seconds.

#### Keyed state: what the rule remembers

When record 1 arrives, record 3 does not exist yet. The rule has to write something down and look it up later.

**Keyed state** is the information a stateful rule keeps between records, filed separately under a **key**. The key is the value that says which records belong together, your correlation entity.

Here the key is the instance ID. Record 1 gets it through an enrichment lookup (`web-07` → `i-0f3a9c`). Record 3 already carries it at the end of the principal name.

| Key | Stored value (one *entry*) |
| --- | --- |
| `i-0f3a9c` | step A seen at 09:14:07, pointer to raw record 1 |
| `i-07bb21` | step A seen at 11:40:55, pointer to its raw record |

#### State expiry: when the rule forgets

**State expiry** is the policy that deletes an entry. It is often set as a **time-to-live (TTL)**, a length of time $T$ after which the entry is removed.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="100%" role="img" aria-label="A one hour window ends long before step B, while a six hour window still covers it (svg_diagram)">  
<title>Expiry windows against the attack gap (svg_diagram)</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor" stroke="none">  
<text x="40" y="18" font-weight="bold">Expiry versus a 3 h 48 m gap (svg_diagram)</text>  
<text x="146" y="66">T = 1 h: entry deleted at 10:14</text>  
<text x="380" y="92">T = 6 h: held to 15:14</text>  
<text x="40" y="168">09:00</text><text x="120" y="168">10:00</text><text x="200" y="168">11:00</text><text x="280" y="168">12:00</text><text x="360" y="168">13:00</text><text x="440" y="168">14:00</text><text x="520" y="168">15:00</text>  
<text x="48" y="190">A 09:14</text><text x="338" y="190">B 13:02</text>  
</g>  
<g stroke="currentColor" fill="none">  
<line x1="40" y1="150" x2="600" y2="150" />  
<line x1="59" y1="40" x2="59" y2="150" stroke-dasharray="4 4" />  
<line x1="363" y1="40" x2="363" y2="150" stroke-dasharray="4 4" />  
<line x1="59" y1="62" x2="139" y2="62" stroke-width="8" />  
<line x1="59" y1="102" x2="539" y2="102" stroke-width="8" opacity="0.45" />  
</g>  
</svg>

Expiry is measured in **event time**. An entry for step A at time $t_A$ is safe to delete once the watermark passes $t_A + T$. Using the server's clock instead could delete entries early whenever records arrive slowly. In this unit, the watermark already includes your allowed lateness.

You must also choose **when the clock restarts**:

| Expiry clock | Behaviour | A chain escapes when |
| --- | --- | --- |
| **Fixed**: starts at the first step | Later activity does not extend it | total time from first to last step $> T$ |
| **Idle**: restarts on each matching record | Like a session window | any single gap between matching records $> T$ |

This diagram shows one entry's life when records are processed in event-time order:

```mermaid
flowchart TD
    R["Incoming record"] --> K["Extract key: instance ID"]
    K --> S{"Which step?"}
    S -->|"A: web server spawns shell"| W["Write entry under key"]
    S -->|"B: role used off-instance"| L{"Entry exists and gap is at most T?"}
    L -->|"yes"| F["Alert with pointers to A and B"]
    L -->|"no"| N["No alert and no error"]
    W --> X{"Watermark past A time + T?"}
    X -->|"yes"| D["Delete entry"]
    X -->|"no"| H["Keep entry"]
```

#### State-size estimate: what remembering costs

A **state-size estimate** predicts memory use before you deploy. You need:

- $r$: how many records **per second create state** (not all records ingested)
- $R$: how many seconds each one is retained
- $K$: how many distinct keys exist
- $b$: bytes per stored item, including storage overhead (measure it on a sample)

If you store **every qualifying record**, the number held is roughly the arrival rate times the time each one stays:

$$
N_{\text{records}} \approx r \times R
$$

If you store **one fixed-size entry per key**, you cannot hold more entries than there are keys, or than there were recent records:

$$
N_{\text{entries}} \le \min(K,\ r \times R)
$$

Memory is then the number of items times $b$. A rule that processes records on arrival, and waits for the watermark before deleting, holds them for about $R = T + L$, where $L$ is how far the watermark trails behind. Size for **peak** rate, not the daily average.

**The invariant.** A stateful rule can connect only what it still remembers. Every expiry setting is also a statement about which attacks the rule will not connect.

### Worked → Faded Practice + Misconception Repair

#### Worked example: size one rule two ways

**Setup.** There are 2,000 web servers, $b = 300$ bytes, $T = 6$ hours, and $L = 15$ minutes. Each qualifying step A record is stored.

**Step 1: find the retention.** *Why:* entries occupy memory until the watermark releases them, not only for $T$.

$$
R = 21{,}600 + 900 = 22{,}500 \text{ s}
$$

**Step 2: compare two choices for step A.** *Why:* $r$ counts only records that pass step A's selection predicate.

|  | Wide step A: any new outbound connection | Narrow step A: web server spawns a shell |
| --- | --- | --- |
| Peak $r$ | 400 per second | 0.02 per second |
| Records held, $rR$ | 9,000,000 | 450 |
| Memory, $rRb$ | **2.7 GB** | **135 kB** |

Per-key overhead is small here (2,000 keys at 200 bytes is only 0.4 MB), so it is left out.

The narrow rule needs 20,000 times less memory. *Why it is not free:* if the attacker tricks the web application itself into fetching the credentials, no shell appears and the narrow rule never starts.

**Step 3: apply a memory budget.** Suppose the wide rule gets 500 MB. *Why rearrange:* the budget decides $T$, so find out which $T$ you are being handed.

$$
R = \frac{500{,}000{,}000}{400 \times 300} \approx 4{,}167 \text{ s} \qquad T = R - L \approx 3{,}267 \text{ s} \approx 54 \text{ min}
$$

**Step 4: predict the escape.** *Why:* compare the attack's gap with $T$. Since $13{,}704 > 3{,}267$, the 09:14 entry is gone before 13:02. The rule misses this attack.

**Step 5: look for a cheaper way to keep $T = 6$ h.** If records are processed **in event-time order** (held until the watermark passes them), only the **latest** step A per instance matters. It gives the smallest gap to any later step B.

- Entries: at most $\min(2{,}000,\ rT) = 2{,}000$, which is 600 kB.
- The reordering buffer still costs about $rL = 360{,}000$ records, or 108 MB.
- The total is about **109 MB**, with the full 6-hour reach.

If instead you judge step B the moment it arrives, keeping only the latest A can miss matches, because an out-of-order B may belong to an earlier A.

#### Faded example: a slow enumeration

A rule fires when one role session makes **6 distinct** discovery calls (List or Describe) within a **10-minute sliding window**. It stores one item per qualifying call. Peak $r = 30$ per second, $b = 100$ bytes, $L = 15$ minutes.

**Given step 1: the pace that evades.** The attacker waits $g$ seconds between calls, using a new call name each time. Six calls span five gaps, so the rule misses them when $5g > 600$, which means $g > 120$ s. In general, for a threshold of $n$:

$$
g > \frac{T}{n-1}
$$

**Given step 2: memory now.** $R = 600 + 900 = 1{,}500$ s, so $30 \times 1{,}500 \times 100 = 4.5$ MB.

> [!question] Your turn
>
> 1. An attacker makes one call every 150 s. What is the largest count any 10-minute window sees?
> 2. You raise $T$ to 4 hours. What is the slowest pace (largest $g$) the rule still catches, and what memory does it need?
> 3. With a 10-minute **idle** timeout on a running count instead, is the 150 s attacker caught?

> [!check]- Answer & Why
>
> 1. **5 calls** (at 0, 150, 300, 450 and 600 s). That is one short of the threshold, although the attacker eventually learns everything.
> 2. $g = 14{,}400 / 5 = 2{,}880$ s, or 48 minutes. $R = 15{,}300$ s, so $30 \times 15{,}300 \times 100 =$ **45.9 MB**. A longer window also gathers more harmless calls, so you must repeat the threshold sweep. The old threshold of 6 may now be far too noisy.
> 3. **Yes.** Each 150 s gap is under 600 s, so the entry keeps refreshing and reaches 6 distinct names. To reset it, the attacker must pause more than 600 s. The price is that busy legitimate sessions also accumulate for as long as they stay active.

#### Misconception repair: "Expiry is only a performance setting"

This is **false**. Expiry changes which event sequences can match, so it is part of the detection logic. Here is the wide rule, storing every record, with *illustrative* benign replay results and a triage capacity of 15 alerts per day for this rule:

| $T$ | Memory | Catches the 3 h 48 m chain? | False alerts per day |
| --- | --- | --- | --- |
| 1 h | 0.54 GB | No | 2 |
| 6 h | 2.7 GB | Yes | 9 |
| 24 h | 10.5 GB | Yes | 31 (backlog grows by 16 per day) |

Shorter is not simply worse, and longer is not simply better. You are trading memory, reach and alert load together. Adding more log volume does not help by itself: if it raises $r$ under a fixed memory budget, the affordable $T$ **shrinks**.

**A size cap is also expiry.** Suppose a table holds 10,000 records and drops the oldest when full. At 0.02 per second, a record survives about 500,000 s. If an attacker spawns 100 shells per second, it survives only about **100 s**. Their flood pushes out their own evidence. One entry per key resists a flood from a single machine, because repeats overwrite the same entry. Also alert on any entry removed by the cap rather than by time.

**Make the limit visible** in version-controlled review:

1. **Replay test just inside:** place B at $t_A + T - 1$ s and expect an alert.
2. **Evasion mutation just outside:** place B at $t_A + T + 1$ s and confirm the miss.
3. **Residual evasion statement:** "This chain rule does not connect a shell and off-instance role use more than 6 hours apart."
4. **Backstop:** consider alerting on off-instance role use by itself. It is a stateless check, so waiting does not evade it, though it needs an accurate address inventory and has its own false positives.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A DNS tunneling rule fires when one host queries **101 unique subdomains** under one parent domain within a **1-hour sliding window**. It stores one item per qualifying query. Peak $r = 500$ per second, $b = 150$ bytes, $L = 5$ minutes. Ignore per-key overhead.
>
> 1. **Explain:** a colleague says, "We shortened the window, tests pass and nothing errors, so detection is unchanged." What is the causal flaw?
> 2. Estimate the memory.
> 3. An attacker sends one new query every 60 s, each carrying 30 bytes of data. Is it caught, and how much data leaves per day?
> 4. What does a 24-hour window catch and cost? Name one thing you must re-check before shipping it.

> [!check]- Answer & Why
>
> 1. A shorter window deletes queries sooner, so fewer of them are ever counted together. A slower sender now stays under the threshold. No error appears because deletion is intended behaviour, and tests pass if none of them paces an attack beyond the new window.
> 2. $R = 3{,}600 + 300 = 3{,}900$ s. Then $500 \times 3{,}900 = 1{,}950{,}000$ items, times 150 bytes, is about **293 MB**.
> 3. **Missed.** The slowest pace caught is $3{,}600 / 100 = 36$ s. At 60 s, a window holds at most 61 queries. The attacker still sends $1{,}440 \times 30 = 43{,}200$ bytes, about **43 kB per day**, enough for keys and passwords.
> 4. It catches gaps up to $86{,}400 / 100 = 864$ s (14.4 minutes). $R = 86{,}700$ s, so memory is about **6.5 GB**. Re-run benign replay and a threshold sweep, because legitimate domains with many subdomains have 24 times longer to reach 101. An attacker slower than 864 s still escapes, so write that down.

### Retention Anchors

**Core primitives**

- **Keyed state:** what a rule remembers between records, filed per correlation entity.
- **State expiry:** when and why an entry is deleted (fixed time, idle time or size cap).
- **State-size estimate:** items held × bytes each. Per record, items $\approx rR$. Per key, items $\le \min(K, rR)$.

**Causal edges**

- Higher $r$ or longer $R$ → more memory.
- Shorter $T$ → less memory → slower attacks are no longer connected.
- Longer $T$ → more reach → more chance for harmless records to combine.
- More selective step A → smaller state, but possibly fewer ways into the rule.

**Boundary conditions**

- Two-step chain: missed when the gap exceeds $T$.
- Sliding-window count of $n$: evenly paced activity is missed when $g > T/(n-1)$.
- Idle timeout: resets only after a gap longer than $T$. If it keeps every record, a constantly active key can grow beyond $rR$, so trim or summarize it.
- "No match" never proves "no attack". It may only mean "no longer remembered".
