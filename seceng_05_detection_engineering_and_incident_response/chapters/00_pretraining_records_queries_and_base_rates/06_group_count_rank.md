## Group, Count, Rank

### Advance Organizer

**Goal.** Write a program that reports the most common and least common values of a field for each host or account, and predict its output on ten log lines by hand.

**What you already have.** In *From a Blank File: Read, Parse, Keep*, your program read lines, turned each JSON line into a dictionary, and kept the records that passed a filter. This unit keeps that skeleton, but instead of printing each kept record, it adds it to a running tally.

**When to use this.** Use it when you have too many records to read one by one and want to know what each machine or account usually does, and what it rarely does.

| New term | Plain meaning |
| --- | --- |
| **Grouping key** | The field whose value decides which group a record belongs to, such as `host` |
| **Counter table** | A dictionary holding one running total for each different value in each group |
| **Sort by count** | Arranging those totals from largest to smallest, or the reverse |

The records here are simplified. A **flow record** is a one-line summary of a network connection: which machine connected to which address and port. It does not include the contents, which are often encrypted anyway.

> [!question] Entry Prediction  
> Four machines made these outbound connections. A and B are destination addresses.
>
| host | destination | connections |
| --- | --- | --- |
| web-01 | A | 50 |
| web-02 | A | 48 |
| web-03 | A | 52 |
| db-01 | B | 60 |
| db-01 | A | 2 |
>
> If you total by destination across all machines, does anything look unusual? What changes if you total separately for each machine? Is the largest number the most worrying one?

> [!check]- Answer & Why  
> Across all machines, A has 50 + 48 + 52 + 2 = 152 connections and B has 60. A looks thoroughly ordinary.
>
> Per machine, db-01 sends 60 of its 62 connections to B and only 2 (about 3%) to A. That is rare **for db-01**, and the combined total hid it.
>
> The largest single number, 60, is simply what db-01 does most. A large count alone is no reason for suspicion. Which grouping key you choose decides what can stand out.

### Conceptual Why + Worked Example

#### Start with the raw lines

The file `flows.jsonl` holds one JSON record per line. Nine are flow records. One is a **cloud audit record**, which logs a request made to a cloud provider (here, a request to list storage containers). Times are UTC.

```json
{"ts":"2026-12-25T02:00:01Z","source":"flow","host":"web-01","dst_ip":"198.51.100.10","dst_port":443}
{"ts":"2026-12-25T02:00:31Z","source":"flow","host":"web-01","dst_ip":"198.51.100.10","dst_port":443}
{"ts":"2026-12-25T02:00:40Z","source":"flow","host":"db-01","dst_ip":"10.0.0.5","dst_port":5432}
{"ts":"2026-12-25T02:01:01Z","source":"flow","host":"web-01","dst_ip":"198.51.100.10","dst_port":443}
{"ts":"2026-12-25T02:01:12Z","source":"flow","host":"web-01","dst_ip":"203.0.113.77","dst_port":443}
{"ts":"2026-12-25T02:01:31Z","source":"flow","host":"web-01","dst_ip":"198.51.100.10","dst_port":443}
{"ts":"2026-12-25T02:01:35Z","source":"cloud","principal":"deploy-bot","action":"ListBuckets"}
{"ts":"2026-12-25T02:01:40Z","source":"flow","host":"db-01","dst_ip":"10.0.0.5","dst_port":5432}
{"ts":"2026-12-25T02:02:40Z","source":"flow","host":"db-01","dst_ip":"10.0.0.5","dst_port":5432}
{"ts":"2026-12-25T02:02:52Z","source":"flow","host":"db-01","dst_ip":"192.0.2.200","dst_port":443}
```

The question is: **for each host, which destination addresses are common and which are rare?** So the grouping key is `host`, and the value being counted is `dst_ip`.

#### Tally by hand

| Line | Kept? | Group (`host`) | Value (`dst_ip`) | New total |
| --- | --- | --- | --- | --- |
| 1 | yes | web-01 | 198.51.100.10 | 1 |
| 2 | yes | web-01 | 198.51.100.10 | 2 |
| 3 | yes | db-01 | 10.0.0.5 | 1 |
| 4 | yes | web-01 | 198.51.100.10 | 3 |
| 5 | yes | web-01 | 203.0.113.77 | 1 |
| 6 | yes | web-01 | 198.51.100.10 | 4 |
| 7 | **no** (cloud) |  |  |  |
| 8 | yes | db-01 | 10.0.0.5 | 2 |
| 9 | yes | db-01 | 10.0.0.5 | 3 |
| 10 | yes | db-01 | 192.0.2.200 | 1 |

Check your work: the final totals are 4 + 1 + 3 + 1 = 9, which matches the nine kept lines.

#### The same steps as a flow

```mermaid
flowchart TD
    A[Read one line] --> B[Parse into a dictionary]
    B --> C{Keep this record?}
    C -- Yes --> D[Pick grouping key and value]
    D --> E[Add 1 in the counter table]
    C -- No --> F{Another line?}
    E --> F
    F -- Yes --> A
    F -- No --> G[Sort each group by count]
    G --> H[Read the top and the bottom]
```

Counting happens **inside** the loop, one record at a time. Sorting happens **after** the loop, because a total can still change while lines are arriving.

#### The program

```python
import json
import sys

table = {}                          # counter table: host -> {dst_ip: total}

for line in sys.stdin:              # read one line at a time
    rec = json.loads(line)          # parse the line into a dictionary
    if rec["source"] != "flow":     # keep only flow records, because
        continue                    #   others have no host or dst_ip
    host = rec["host"]              # grouping key
    dst = rec["dst_ip"]             # value being counted
    if host not in table:           # first record for this host:
        table[host] = {}            #   give it its own empty tally
    # .get(dst, 0) means "the current total, or 0 if dst is new"
    table[host][dst] = table[host].get(dst, 0) + 1

def rank_order(pair):               # tells sorted() how to compare entries
    dst, count = pair               # each entry is (address, total)
    return (-count, dst)            # minus puts big totals first;
                                    # equal totals go in text order

for host in sorted(table):          # hosts in alphabetical order
    print(host)
    ranked = sorted(table[host].items(), key=rank_order)  # items() = the pairs
    for dst, count in ranked:
        print(f"  {count}  {dst}")  # f"..." fills in the {names}
```

Run it with `python3 rank.py < flows.jsonl`. The `<` feeds the file to the program as its input.

```text
db-01
  3  10.0.0.5
  1  192.0.2.200
web-01
  4  198.51.100.10
  1  203.0.113.77
```

In each group, the first row is the most common value and the last row is the least common.

#### Why neither end is a verdict

It is tempting to treat the biggest count as the biggest problem. But the top of a list is often routine work, such as a web server calling the same service all day.

The reverse shortcut fails too. A planted program that "phones home" on a timer can climb to the **top** of a host's list, while a perfectly innocent one-off software check sits at the bottom.

A count answers "how often, in these lines?" It does not answer "is this harmful?" Ranking tells you **which records to read next**. It needs no list of known-bad addresses, so it can draw your eye to an address nobody has reported yet, but you still have to investigate it.

### Faded Example

Now use cloud audit records. A **principal** is the identity making a request, and `src_ip` is the address the request came from. `ci-runner` is an automated account that builds software; `ana` is a person.

`GetObject` and `PutObject` read and write stored files. `ListBuckets` and `ListUsers` list storage containers and accounts. `AssumeRole` asks to temporarily take on another set of permissions.

```json
{"principal":"ci-runner","action":"GetObject","src_ip":"10.0.1.4"}
{"principal":"ci-runner","action":"GetObject","src_ip":"10.0.1.4"}
{"principal":"ana","action":"ListBuckets","src_ip":"192.0.2.15"}
{"principal":"ci-runner","action":"PutObject","src_ip":"10.0.1.4"}
{"principal":"ana","action":"GetObject","src_ip":"192.0.2.15"}
{"principal":"ci-runner","action":"AssumeRole","src_ip":"203.0.113.9"}
{"principal":"ci-runner","action":"GetObject","src_ip":"10.0.1.4"}
{"principal":"ana","action":"GetObject","src_ip":"192.0.2.15"}
{"principal":"ci-runner","action":"ListUsers","src_ip":"203.0.113.9"}
{"principal":"ana","action":"GetObject","src_ip":"198.51.100.40"}
```

> [!question] Fill the four blanks, then predict the output  
> Task: for each principal, list source addresses **rarest first**.
>
> 
>
```python
import json
import sys

table = {}
for line in sys.stdin:
    rec = json.loads(line)
    group = rec[____]                  # blank 1
    value = rec[____]                  # blank 2
    if group not in table:
        table[group] = {}
    table[group][value] = ____         # blank 3

def rank_order(pair):
    value, count = pair
    return ____                        # blank 4: rarest first

for group in sorted(table):
    print(group)
    for value, count in sorted(table[group].items(), key=rank_order):
        print(f"  {count}  {value}")
```
>
> After predicting: which address would you read about first, and why?

> [!check]- Answer & Why
>
> 1. `"principal"`: you want a separate tally for each identity.
> 2. `"src_ip"`: this is the field whose values are being compared.
> 3. `table[group].get(value, 0) + 1`: take the old total, or 0 for a new value, and add one.
> 4. `(count, value)`: without the minus sign, small totals come first.
>
> 
>
```text
ana
  1  198.51.100.40
  3  192.0.2.15
ci-runner
  2  203.0.113.9
  4  10.0.1.4
```
>
> A strong choice is `203.0.113.9`, even though its total (2) is not the smallest in the output. An automated account usually has predictable habits, and from this second address it asked for new permissions and listed accounts. Ana's single request might be her working from somewhere else.
>
> This is a reason to investigate, not proof. The count led you to the lines; the `action` field and your knowledge of the account gave them meaning.

### Boundary Conditions & Failure Modes

| What goes wrong | What you see | What to do |
| --- | --- | --- |
| A record lacks the field | `rec["dst_ip"]` stops the program with `KeyError` | Use `rec.get("dst_ip", "(missing)")` so the gap is counted and visible |
| A blank or damaged line | `json.loads` stops the program with an error | Decide how to handle bad lines, and count any you skip |
| Sources name a field differently (`src_ip` vs `sourceIPAddress`) | Records fail or drop out of the tally | Convert to one set of field names before counting |
| One thing spelled two ways (`web-01` vs `WEB-01`) | One group splits into two, each with smaller totals | Make spellings consistent first |
| Counting a field that is different every time, such as a full timestamp | Nearly every total is 1 | Count a field whose values repeat |
| Several values share a total | "The rarest" is really several values | Report all of them |
| Too short a stretch of logs | Ordinary weekly jobs look rare | State the time span, and compare with a longer one |

Adding more log sources does not automatically help. If their field names and spellings disagree, the extra records can split or distort your totals.

**On a live stream.** The add-one step works as records arrive. A stream has no last line, though, so you must choose when to rank, for example at the end of each hour. The table also grows with every new combination of group and value.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted: from a blank file  
> Each record below was written when a process started. `uid` is the user ID it ran under: 0 is root, 33 is a web service account, and 1001 is a person's account.
>
> 
>
```json
{"ts":"2026-12-25T03:00:01Z","host":"app-01","uid":33}
{"ts":"2026-12-25T03:00:04Z","host":"app-02","uid":1001}
{"ts":"2026-12-25T03:00:09Z","host":"app-01","uid":33}
{"ts":"2026-12-25T03:00:15Z","host":"app-01","uid":0}
{"ts":"2026-12-25T03:00:22Z","host":"app-02","uid":0}
{"ts":"2026-12-25T03:00:30Z","host":"app-01","uid":33}
{"ts":"2026-12-25T03:00:41Z","host":"app-02","uid":0}
{"ts":"2026-12-25T03:00:47Z","host":"app-02","uid":0}
{"ts":"2026-12-25T03:00:52Z","host":"app-01","uid":1001}
{"ts":"2026-12-25T03:00:58Z","host":"app-02","uid":33}
```
>
> First predict, by hand, the most and least common `uid` on each host, including ties. Then write the program.

> [!check]- Answer & Why
>
| host | most common | least common |
| --- | --- | --- |
| app-01 | 33 (3 times) | 0 and 1001 (once each) |
| app-02 | 0 (3 times) | 33 and 1001 (once each) |
>
> 
>
```python
import json
import sys

table = {}
for line in sys.stdin:
    rec = json.loads(line)
    host = rec["host"]
    uid = rec["uid"]
    if host not in table:
        table[host] = {}
    table[host][uid] = table[host].get(uid, 0) + 1

def rank_order(pair):
    uid, count = pair
    return (-count, uid)

for host in sorted(table):
    ranked = sorted(table[host].items(), key=rank_order)
    highest = ranked[0][1]      # total in the first pair
    lowest = ranked[-1][1]      # [-1] means the last pair
    for uid, count in ranked:
        if count == highest:
            print(host, "most:", uid, count)
        if count == lowest:
            print(host, "least:", uid, count)
```
>
> Output:
>
> 
>
```text
app-01 most: 33 3
app-01 least: 0 1
app-01 least: 1001 1
app-02 most: 0 3
app-02 least: 33 1
app-02 least: 1001 1
```
>
> Comparing totals with `highest` and `lowest` catches ties, which taking only the first and last rows would miss. Root is rare on app-01 but common on app-02, so one combined tally would blur two different patterns.

> [!question] 2. Transfer: turn the question around  
> Over 24 hours, the top destination for a lobby check-in computer, `kiosk-07`, is an address you do not recognize, with 2,880 connections. A colleague says, "Attackers are rare events. This is the most common one, so ignore it."
>
> How would you answer? How would you change the grouping key and counted value to find out whether other machines contact this address?

> [!check]- Answer & Why  
> A high total does not make something safe. 24 hours is 86,400 seconds, and 86,400 ÷ 2,880 = 30, so this averages one connection every 30 seconds. That could be a legitimate status check or a planted program calling home. Read the timestamps to see whether the spacing really is regular.
>
> Then swap the roles: group by `dst_ip` and count `host`.
>
> 
>
```python
group = rec["dst_ip"]
value = rec["host"]
```
>
> After the loop, `len(table[group])` is the number of **different hosts** that contacted that address, while each total inside is how often one host did so.
>
> If only `kiosk-07` contacts it, ask what software on that kiosk should be doing so. If every similar kiosk does, a shared product is one possible explanation, although they could also all be affected. Neither result settles the question, and the ranking alone is not grounds for switching the machine off.

### Retention Anchors

**Decision triggers**

- "What does **each** X usually do?" means X is the grouping key.
- "How many different X share this Y?" means group by Y and count X.
- A surprising total means go back and read the records behind it.

**Invariants**

- The totals in the whole table add up to the number of records counted.
- Count inside the loop; rank after the chosen set of records is complete.
- Every result applies only to the lines and time span you counted.

**Error traps**

- Treating the most common value as the most suspicious, or as automatically safe.
- Treating a rare value as proof of an attack.
- Combining all hosts when the question is about each host.
- Reporting one "rarest" value when several are tied.

**One-line pattern:** read → parse → keep → choose group and value → add one → sort → investigate.
