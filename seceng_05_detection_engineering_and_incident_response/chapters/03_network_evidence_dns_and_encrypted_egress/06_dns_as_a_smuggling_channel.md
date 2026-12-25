## DNS as a Smuggling Channel

**[Unverified]** This label covers the whole unit, because it contains judgments that have not been checked. All log records, addresses, domain names, counts and thresholds are invented for teaching. Sentences marked [Inference] are reasoned judgments. Protocol limits come from my knowledge of the DNS standard (RFC 1035) and were not re-checked here.

### Advance Organizer

**Where you are:** Chapter 3, network evidence. You can read a DNS query log. Now you will learn how those ordinary-looking lines can carry stolen data.

**What you need first:**

- **DNS query logs (ch03.it01):** each record shows which client asked for which name, the query type, the answer and the response code.
- **Reassembling one auditd event (ch01.it02):** records sharing a serial number describe one action, and some values arrive hex-encoded (each byte written as two characters from `0-9a-f`).
- **Group, count, rank (ch00.it06):** put records into groups by a key, count something in each group, then sort.

**Three words for the parts of a name.** We need these first, because every measurement in this unit is taken on one of them. In `img.shop.example.com`:

| Term | Meaning | Here |
| --- | --- | --- |
| Label | One piece between dots | `img`, `shop`, `example`, `com` |
| Parent domain | The registered part that someone controls | `example.com` |
| Subdomain | Everything to the left of the parent | `img.shop` |

**Your path:** parts of a name → why a smuggler needs new names → counting them → estimating how much they could carry.

> [!question] Entry Prediction  
> A server is forbidden from opening any direct connection to the internet. It may only send DNS questions to the company's own resolver. Can an intruder on it still get a password out to a machine they run? Commit to yes or no, and name the path.

> [!check]- Answer & Why  
> **Yes.** The server asks the company resolver for a name such as `<secret>.example.net`, where the intruder controls `example.net`. The resolver does not know the answer, so it goes and asks the server responsible for `example.net`. That is the intruder's server, and the question itself contains the secret. The company's own resolver delivered it.

### Concrete-to-Abstract Model

#### Step 1: the raw records

A web server, `10.0.4.17`. First, one auditd event, reassembled by serial number `9001`:

```text
type=SYSCALL msg=audit(1798164000.120:9001): arch=c000003e syscall=59 success=yes ppid=2210 pid=2311 auid=4294967295 uid=33 euid=33 comm="python3" exe="/usr/bin/python3.11"
type=EXECVE  msg=audit(1798164000.120:9001): argc=3 a0="python3" a1="/tmp/.s.py" a2="/var/www/app/.env"
```

A service account (`uid=33`, no login ID) ran a hidden script from `/tmp` and handed it a file of application secrets. The time is 02:00:00 UTC on 25 December 2026.

Next, a flow record from the firewall:

```text
02:00:01Z  TCP 10.0.4.17:51514 -> 203.0.113.80:443  action=DENY
```

Then the resolver's query log:

```json
{"ts":"2026-12-25T02:00:02Z","client":"10.0.4.17","qname":"0.64625f7061.example.net","qtype":"A","rcode":"NOERROR","answer":"192.0.2.1"}
{"ts":"2026-12-25T02:00:02Z","client":"10.0.4.17","qname":"1.73733d6875.example.net","qtype":"A","rcode":"NOERROR","answer":"192.0.2.1"}
{"ts":"2026-12-25T02:00:03Z","client":"10.0.4.17","qname":"2.6e74657232.example.net","qtype":"A","rcode":"NOERROR","answer":"192.0.2.1"}
```

#### Step 2: decode the names

The first label (`0`, `1`, `2`) is an order number. The second label is hex, the same decoding you used on auditd fields:

| Label | Decodes to |
| --- | --- |
| `64625f7061` | `db_pa` |
| `73733d6875` | `ss=hu` |
| `6e74657232` | `nter2` |

Joined in order: `db_pass=hunter2`.

This is an **encoded label payload**: data rewritten in characters that DNS names allow, then placed inside labels.

**What the records do and do not show.** The DNS log names a client address, not a process. The script and the queries share a host and fall within three seconds of each other. That time-bounded match makes the script a suspect, but does not prove it sent the queries.

#### Step 3: see the path

```mermaid
sequenceDiagram
    participant H as Web server 10.0.4.17
    participant F as Firewall
    participant R as Company resolver
    participant A as Attacker's authoritative server for example.net
    H->>F: Direct TCP to 203.0.113.80:443
    F--xH: DENY
    H->>R: A? 0.64625f7061.example.net
    Note over R: New name, so no saved answer
    R->>A: Asks for the same name
    Note over A: Records the name and decodes it
    A-->>R: Answer 192.0.2.1
    R-->>H: Answer 192.0.2.1
```

**DNS tunneling** means using DNS questions and answers to carry other data. The names carry data outward. The answers can carry data or instructions back, for example as text in a `TXT` record.

> [!question] Checkpoint  
> In `3.6f6b.example.net`, which part is the parent domain, which is the subdomain, and which characters are the payload?

> [!check]- Answer & Why  
> Parent: `example.net`, because it is the registered part that decides which server receives the question. Subdomain: `3.6f6b`. Payload: `6f6b` (it decodes to `ok`). The `3` only keeps the pieces in order, so do not count it as data.

#### Step 4: the invariant

A resolver **caches** answers, meaning it saves them for a while and reuses them. A repeated name may be answered from that saved copy and never reach the attacker. A repeated name also says nothing new.

So the pattern to remember is:

> **To move new data inside DNS names, a sender has to keep asking for new names under a parent domain it controls.**

That gives us something to count: **unique subdomains per parent domain**, the number of *different* subdomains one client asked for under one parent, in one time window.

#### Step 5: how much could it carry?

We need the encoding first, because it sets how much data one character holds.

| Encoding | Characters used | Data per character |
| --- | --- | --- |
| Hex | `0-9`, `a-f` | 4 bits (2 characters per byte) |
| Base32 | `a-z`, `2-7` | 5 bits (8 characters per 5 bytes) |

DNS ignores upper versus lower case, so encodings that depend on case are unreliable in names.

$$
\text{upper estimate in bytes} = N \times L \times \frac{b}{8}
$$

- $N$ is the number of unique subdomains.
- $L$ is the number of payload characters in each name.
- $b$ is the number of bits per character.

The protocol sets ceilings: one label holds at most 63 characters, and a whole written name at most 253. Under `example.net`, that leaves room for 238 payload characters after the dots, or about 148 bytes per query in base32.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

One client, one 10-minute window:

| Parent domain | Total queries | Unique subdomains | Typical payload label |
| --- | --- | --- | --- |
| `corp.example` | 900 | 14 | 8 characters |
| `example.com` | 120 | 3 | 5 characters |
| `example.net` | 400 | 397 | 60 characters, only `0-9a-f` |

1. **Group by client and parent.** The parent decides who receives the names, and the client tells you which machine to examine.
2. **Count unique subdomains, not queries.** Ranking by total would put `corp.example` first, although it mostly repeats itself. Its unique share is $14/900 \approx 1.6\%$. For `example.net` it is $397/400 \approx 99\%$.
3. **Measure label length.** Long labels mean each new name has room for more data.
4. **Identify the characters.** Only `0-9a-f` is consistent with hex, so use 4 bits per character.
5. **Estimate.** $397 \times 60 \times 4/8 = 11{,}910$ bytes, about 12 kB in 10 minutes.
6. **State the claim carefully.** These queries *could have carried* about 12 kB. The estimate alone does not show what was sent, or that anything was stolen.

#### The same logic as a program

Feed it the log lines from one 10-minute window.

```python
import json, sys

seen = {}                                   # (client, parent) -> unique subdomains
for line in sys.stdin:                      # loop over input lines
    rec = json.loads(line)                  # one JSON line becomes a dictionary
    labels = rec["qname"].lower().rstrip(".").split(".")
    if len(labels) < 3:                     # no subdomain to inspect
        continue
    parent = ".".join(labels[-2:])          # simplification: last two labels
    sub = ".".join(labels[:-2])
    key = (rec["client"], parent)           # grouping key
    seen.setdefault(key, set()).add(sub)    # a set keeps each value only once

# rank groups, largest number of unique subdomains first
for key, subs in sorted(seen.items(), key=lambda kv: len(kv[1]), reverse=True):
    longest = [max(len(x) for x in s.split(".")) for s in subs]
    average = sum(longest) / len(longest)
    if len(subs) >= 100 and average >= 30:  # teaching thresholds, not tuned
        print(key, len(subs), round(average))
```

The "last two labels" shortcut fails for names such as `shop.example.com.ph`, where `com.ph` is a shared ending. A real pipeline needs a maintained list of such endings (the Public Suffix List).

#### How noisy would it be?

Suppose a day produces 50,000 client-parent-window groups, 2 of them real tunnels. The rule catches both and has a false positive rate of 0.1%.

- False alerts: $49{,}998 \times 0.001 \approx 50$
- Precision: $2/(2+50) \approx 3.8\%$

Rare events make even a small false positive rate costly. [Inference] Likely sources of false alerts include security products that look up file fingerprints through DNS and services that generate long hostnames automatically.

Reviewing those parents and putting them on an **allowlist** (names you have decided to skip) helps. If that removes 45 false alerts, precision becomes $2/7 \approx 29\%$. The cost is a blind spot for anything hiding under a skipped parent.

#### Faded step

> [!question] Your turn  
> One client, one 10-minute window, parent `example.org`: 2,000 queries, 1,950 unique subdomains. Each name has two payload labels of 40 characters, using only `a-z` and `2-7`.
>
> Step 1 is done: group by (client, `example.org`).
>
> 2. What is $N$?
> 3. What are $L$ and $b$?
> 4. What is the upper estimate, and what exactly may you claim?

> [!check]- Answer & Why  
> 2. $N = 1{,}950$. Use unique names, because repeats add no new name data.  
> 3. $L = 2 \times 40 = 80$, since both labels carry payload. The characters are consistent with base32, so $b = 5$.  
> 4. $1{,}950 \times 80 \times 5/8 = 97{,}500$ bytes, about 97.5 kB. You may claim these names had room for that much. To claim what left, you would need to decode them or find other evidence.

#### Misconception repair

**The belief:** "We block direct outbound connections, so data cannot leave."

**What the records show:** the direct connection was denied, yet all three DNS queries succeeded. The firewall rule governs who the server connects to. It says nothing about what the server asks the resolver to fetch on its behalf.

**The correct model:** any service that relays a sender's content outward is a path out. Blocking direct connections is still worth doing, but it closes only the direct path.

- Blocking `example.net` at the resolver stops this domain. The attacker can register another, so a list of bad names is a short-lived defense. The behavior of asking many new names takes more effort to hide.
- [Inference] A sensitive server can be limited to resolving only approved names. This closes much more, but someone has to maintain the list.
- [Inference] As a first response, blocking the name at the resolver may cut the channel while leaving the running script available to examine. Shutting the server down at once would lose what is in memory.

Collecting every DNS log does not by itself reveal the tunnel. The signal appeared after grouping by client and parent and comparing with other groups.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without looking back, explain why a DNS tunnel tends to produce many unique subdomains, and why the compromised server never needs to connect to the attacker.

> [!check]- Answer & Why  
> New data requires new names, and new names are not already in the resolver's cache. The resolver therefore forwards each one to the server responsible for the parent domain, which the attacker controls. The resolver does the outward contact, so the compromised server only talks to the resolver.

> [!question] 2. Apply it to a new case  
> A tunnel puts only 10 hex characters in each name.
>
> a. Does the program above flag it?  
> b. How many queries does it need to move 1,000,000 bytes?  
> c. You remove the length condition and alert at 100 or more unique subdomains per 10 minutes. The attacker sends 99 per window under one parent from one client. How much can still leave per day?

> [!check]- Answer & Why  
> a. **No.** The longest label is about 10, below 30. Both conditions must be true, so it is missed however many queries it sends.
>
> b. Each query holds $10/2 = 5$ bytes, so $1{,}000{,}000/5 = 200{,}000$ queries. Short labels force a much larger number of names.
>
> c. There are 144 ten-minute windows per day: $99 \times 5 \times 144 = 71{,}280$ bytes, about 71 kB. Moving 1 MB takes about 14 days.
>
> **Why it matters:** removing the length condition closes one evasion but is likely to raise false alerts. A count threshold still leaves a slow channel. You could add a second rule over a full day, and you should write down what each rule can miss.

### Retention Anchors

**Core primitives**

- **DNS tunneling:** carrying other data inside DNS questions and answers.
- **Encoded label payload:** data rewritten as name-safe characters inside labels.
- **Unique subdomains per parent:** different names, per client, parent and time window.

**Causal edges**

- New data → new names → not cached → forwarded to the parent's server → data arrives.
- Shorter labels → more queries needed for the same data.
- Rare real tunnels → even a low false positive rate can give low precision.

**Boundary conditions**

- A capacity estimate shows what *could* fit, not what was sent.
- Many unique long names can be legitimate.
- Slow sending, or spreading names across several parent domains, can stay under a per-window count.
- Blocking direct connections does not close relayed paths.

**Next:** ch03.it07 looks at volume and rarity in network evidence.
