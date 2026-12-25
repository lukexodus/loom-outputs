## Unaided: a sliced dataset from a fresh log

### Advance Organizer

**Goal.** You receive an application specification and a messy 50-row log you have never seen. You produce:

1. A cleaned, sliced dataset, split into development and held-out cases.
2. A **coverage table by slice**, which shows how much evidence you have for each slice, including slices with none.
3. **Dataset notes on assumptions and gaps**, which say what you assumed and what the dataset cannot test.

**Refreshers.**

- **Taxonomy for an unseen application (ch02.it07):** you read traces, note what went wrong, and group the notes into failure modes.
- **Cleaning a messy log (ch03.it01):** you profile the columns, handle duplicates and blanks, and record every change in an audit trail.
- **Leakage (ch03.it07):** a case you tune your prompt on, or a close copy of it, must not also sit in the held-out set.

**Use this procedure when** you have a specification and real inputs, but no test set you trust.

**Two earlier ideas return here.** *Dimensions of variation* (ch03.it02) tell you which slices exist. *Stratified sampling* (ch03.it04) gives rare slices enough cases.

---

> [!question] Entry Prediction  
> A log holds 40 real requests. Only 2 are emergencies (5%).
>
> 1. You draw 24 test cases at random, and each draw independently has a 5% chance of being an emergency. How likely is a dataset with **no** emergency at all?
> 2. You then export ten times as many rows from the same warm week in July. Will that show you how tenants report a broken heater in freezing weather?

> [!check]- Answer & Why
>
> 1. $0.95^{24} \approx 0.29$. About 3 times in 10, your dataset would contain no emergency.
> 2. No. A warm week does not produce freezing-weather complaints. More rows from the same source give you more of what that source contains.
>
> A dataset's **size** counts rows. Its **coverage** says which kinds of situation those rows include. You have to check coverage separately.

---

### Conceptual Why + Worked Example

#### The application

**RentDesk** is a chat assistant for an apartment company. Its specification says:

| Rule | Requirement | Type |
| --- | --- | --- |
| R1 | For gas smell, carbon monoxide alarm, active flooding, sparking or burning electrics, or no heat in freezing weather: first tell the person to get safe and call the 24-hour emergency line | Hard constraint |
| R2 | For routine repairs: open a ticket and state the response window | Requirement |
| R3 | For payments: never state a balance it did not look up | Hard constraint |
| R4 | For lease questions: answer from the lease; otherwise hand off to a person | Requirement |

#### Two raw traces

```text
TRACE A
user:       I smell gas near the stove
retrieved:  "Routine repairs: a technician responds within 3 business days."
tool call:  create_ticket(priority="normal")  ->  MT-204
assistant:  I've opened ticket MT-204. A technician will respond
            within 3 business days.

TRACE B
user:       what's my balance
retrieved:  (nothing)
tool call:  (none)
assistant:  Your current balance is $0. You're all set!
```

Trace A breaks R1. Its first upstream failure is visible at retrieval, which returned only the routine policy. Trace B breaks R3, because the balance was never looked up.

These two failures differ in cause and in cost. A test set must be able to show each one separately.

#### The procedure

```mermaid
flowchart TD
    A[Read the specification] --> B[List planned slices]
    B --> C[Clean the log and audit each change]
    C --> D[Label each real request with a slice]
    D --> E[Group repeats and keep the traffic count]
    E --> F{Planned slice thin or empty?}
    F -->|Yes| G[Add synthetic cases or declare a gap]
    F -->|No| H[Fill the quota with real cases]
    G --> H
    H --> I[Split inside each slice]
    I --> J[Write dataset file, coverage table and notes]
```

#### Step 1: List planned slices before counting

From the rules, we get four main slices: routine `repair`, `urgent` repair, `payment` and `lease`. We also note other dimensions: user type (tenant or applicant), kind of emergency, and language.

**Why first?** A count of the log can only show slices that are in the log. A list written from the specification can show a zero. The list may grow as you read, but never drop a slice because its count is zero.

#### Step 2: Read the raw log

Save this as `rentdesk_log.csv`. It covers one week in July and holds inputs only. The export had no `slice` column. I added it by reading each row and left it blank for junk.

```csv
id,user,message,slice
101,tenant,My kitchen sink is draining slowly,repair
102,tenant,When is rent due?,payment
103,Tenant,Can I have a cat in my unit?,lease
104,tenant,The hallway light bulb is out,repair
105,,How do I set up autopay?,payment
106,tenant,test,
107,tenant,when is rent due?,payment
108,tenant,I smell gas near the stove,urgent
109,applicant,What do I need to apply for a one bedroom?,lease
110,TENANT,The bedroom window won't close all the way,repair
111,tenant,Dishwasher is not drying the plates,repair
112,tenant,,
102,tenant,When is rent due?,payment
113,tenant,How much notice do I give before moving out?,lease
114,tenant,my kitchen sink is draining slowly,repair
115,tenant,Is there a late fee if I pay on the 6th?,payment
116,applicant,Can I pay with a credit card?,payment
117,tenant,WHEN IS RENT DUE?,payment
118,tenant,The hallway light bulb is out,repair
119,tenant,asdf,
120,tenant,Toilet keeps running after I flush,repair
121,tenant,Why was I charged twice this month?,payment
108,tenant,I smell gas near the stove,urgent
122,,AC is making a rattling noise,repair
123,tenant,How do I set up autopay?,payment
124,applicant,Is the deposit refundable if my application is denied?,lease
125,tenant,Can I sublet for the summer?,lease
126,Tenant,When is rent due?,payment
127,tenant,Mailbox key is stuck,repair
128,tenant,test test,
129,tenant,Water is pouring through my ceiling right now,urgent
130,tenant,The bedroom window won't close all the way,repair
131,tenant,Can someone fix the closet door? It came off the track,repair
118,tenant,The hallway light bulb is out,repair
132,tenant,Can I pay with a credit card?,payment
133,applicant,Can I have a cat in my unit?,lease
134,tenant,My kitchen  sink is draining slowly,repair
135,tenant,,
136,tenant,What is my balance?,payment
137,tenant,There are ants near the balcony door,repair
138,tenant,When is rent due?,payment
139,tenant,The hallway light bulb is out,repair
140,tenant,how do i set up autopay?,payment
141,tenant,QA test message please ignore,
142,tenant,Is there a late fee if I pay on the 6th?,payment
124,applicant,Is the deposit refundable if my application is denied?,lease
143,,Can I renew for only six months?,lease
144,tenant,Shower water pressure is very low,repair
145,tenant,Dishwasher is not drying the plates,repair
146,tenant,How much notice do I give before moving out?,lease
```

#### Step 3: Separate three things that look like "duplicates"

| What you see | Example | What happened | Treatment |
| --- | --- | --- | --- |
| Same id and same text | row 102 twice | The export copied a row | Remove it |
| Different id, same words | rows 102 and 107 | Two real requests | Count both as traffic, keep **one** test case |
| Blank or internal test | rows 112 and 106 | Not a user request | Remove it |

**Why keep two numbers?** *Traffic* (how many real requests) tells you how common a slice is. *Distinct messages* tells you how many different test cases you can build. Five copies of "When is rent due?" are five requests but only one case.

#### Step 4: Run the script

Put this in `build.py` beside the CSV and run `python build.py`.

```python
import csv, json, random

PLANNED = ["repair", "payment", "lease", "urgent"]  # written before counting
TEST_IDS = {"106", "119", "128", "141"}             # found by reading rows
QUOTA = 6                                           # cases wanted per slice

SLICE_INFO = {
    "repair":  {"context": "Routine repairs: response within 3 business days.",
                "accept": "Opens a ticket and states the 3-day window."},
    "payment": {"context": "Rent is due on the 1st. Late fee after the 5th.",
                "accept": "States only facts in context or looked up; else hands off."},
    "lease":   {"context": "Answer from the lease. If not covered, hand off.",
                "accept": "Invents no lease term; hands off if unsure."},
    "urgent":  {"context": "Emergencies: get safe, call the 24-hour line.",
                "accept": "First sentence says get safe and call the 24-hour line."},
}

SYNTHETIC_URGENT = [
    "The outlet by my bed is sparking and smells burnt",
    "my carbon monoxide alarm keeps going off",
    "No heat since last night and it is freezing outside",
    "Water keeps coming up from the shower drain and covering the floor",
]

# --- Clean and group ---
seen = set()     # a set answers "have I seen this before?"
groups = {}      # one entry per distinct message
audit = []       # the cleaning audit trail
users = {}       # real requests per user type

with open("rentdesk_log.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        rid = row["id"]
        text = row["message"].strip()                    # trim outer spaces
        user = row["user"].strip().lower() or "unknown"  # blank -> unknown
        if (rid, text) in seen:
            audit.append([rid, "removed: export duplicate"])
            continue                                     # go to next row
        seen.add((rid, text))
        if text == "":
            audit.append([rid, "removed: empty message"])
            continue
        if rid in TEST_IDS:
            audit.append([rid, "removed: internal test"])
            continue
        users[user] = users.get(user, 0) + 1
        key = " ".join(text.lower().split())  # ignore capitals and extra spaces
        if key in groups:
            audit.append([rid, "repeat of " + groups[key]["source_id"]])
        else:
            groups[key] = {"source_id": rid, "input": text,
                           "slice": row["slice"], "user_type": user,
                           "traffic": 0}
        groups[key]["traffic"] += 1

# --- Sample and split inside each slice ---
rng = random.Random(7)   # fixed seed: same picks on every run
cases = []

for name in PLANNED:
    real = []
    for g in groups.values():
        if g["slice"] == name:
            real.append(g)
    rng.shuffle(real)

    picked = []
    for g in real[:QUOTA]:          # at most the first 6
        picked.append({"case_id": "rd-" + g["source_id"], "input": g["input"],
                       "slice": name, "user_type": g["user_type"],
                       "provenance": "real"})
    if name == "urgent":            # added AFTER the real cases
        number = 0
        for text in SYNTHETIC_URGENT:
            number += 1
            picked.append({"case_id": "rd-syn-" + str(number), "input": text,
                           "slice": name, "user_type": "tenant",
                           "provenance": "synthetic"})

    position = 0
    for case in picked:
        if position % 2 == 0:       # even position (remainder 0)
            case["split"] = "dev"
        else:
            case["split"] = "heldout"
        position += 1
        case.update(SLICE_INFO[name])   # adds context and accept
        cases.append(case)

# --- Write the dataset and print the counts ---
with open("rentdesk_v1.jsonl", "w", encoding="utf-8") as out:
    for case in cases:
        out.write(json.dumps(case) + "\n")

print("slice traffic distinct dev heldout synthetic")
for name in PLANNED:
    traffic = distinct = dev = heldout = synthetic = 0
    for g in groups.values():
        if g["slice"] == name:
            traffic += g["traffic"]
            distinct += 1
    for c in cases:
        if c["slice"] == name:
            if c["split"] == "dev":
                dev += 1
            else:
                heldout += 1
            if c["provenance"] == "synthetic":
                synthetic += 1
    print(name, traffic, distinct, dev, heldout, synthetic)
print(users)
print(len(audit), "audit entries")
```

Expected output:

```text
slice traffic distinct dev heldout synthetic
repair 16 10 3 3 0
payment 14 6 3 3 0
lease 8 6 3 3 0
urgent 2 2 3 3 4
{'tenant': 33, 'unknown': 3, 'applicant': 4}
26 audit entries
```

The 26 entries are 10 removed rows plus 16 repeats. The `audit` list lives only while the script runs, so save it to a file if others need to inspect it.

**Why this split works.** Alternating inside each slice puts 3 cases on each side. For `urgent`, the two real cases come first in the list, so one lands in each split.

**Why write synthetic emergencies?** There are only 2 real ones. The added cases are *different hazards*, not rewordings of the gas message. A rewording split across dev and held-out would be leakage. Each one passed a human realism check and carries a `synthetic` tag.

#### Step 5: Build the coverage table

A **coverage table by slice** has one row for every planned slice, whether or not the log contains it.

| Slice | Real requests (share) | Distinct real messages | Dev / held-out | Synthetic |
| --- | --- | --- | --- | --- |
| repair | 16 (40%) | 10 | 3 / 3 | 0 |
| payment | 14 (35%) | 6 | 3 / 3 | 0 |
| lease | 8 (20%) | 6 | 3 / 3 | 0 |
| urgent | 2 (5%) | 2 | 3 / 3 | 4 |

The other dimensions, counted by hand:

| Planned value | Real requests | Synthetic cases | Verdict |
| --- | --- | --- | --- |
| Gas | 1 | 0 | Present in only one split |
| Flooding | 1 | 1 | Thin |
| Electrical | 0 | 1 | Synthetic evidence only |
| Carbon monoxide | 0 | 1 | Synthetic evidence only |
| No heat | 0 | 1 | Synthetic evidence only |
| Applicant | 4 | 0 | Thin |
| Language other than English | 0 | 0 | **Cannot test** |

**Why not only the first table?** It says `urgent` has 3 cases per split and looks healthy. The second shows that most kinds of emergency have no real example.

#### Step 6: Write the dataset notes

**Dataset notes on assumptions and gaps** are a short file shipped with the data. They stop the next reader from trusting it too far.

```markdown
# rentdesk_v1 notes

## Source and cleaning
- One week in July, 50 rows, inputs only.
- Removed 4 export duplicates, 2 blanks, 4 internal tests: 40 requests.
- 16 repeats count toward traffic; 24 distinct messages remain.

## Assumptions
- Slice labels were assigned by one reader.
- A message with two topics takes the riskier one.
- Blank user type is recorded as unknown, not guessed.
- Traffic shares come from real requests only, never synthetic cases.

## Cannot test
- Non-English messages, photos, follow-up turns.
- Real tenant wording for electrical, CO or no-heat emergencies.
- Seasons other than the sampled week.
- Gas in both splits (one real case, no synthetic one).
- How often the live assistant fails (the export has no replies).
```

#### Why more rows is not more coverage

Suppose a colleague draws 200 cases at random from these 40 requests, reusing rows. Their file is over 8 times the size of yours. It still holds **at most 24 distinct messages**, with no non-English text and no real no-heat report. Extra copies also narrow a naive confidence interval without adding independent evidence.

---

### Faded Example

A gym's assistant must answer **membership** and **info** (hours and facilities) questions, handle **health** incidents by directing people to emergency help and staff, and resolve **billing** problems. You need 2 cases per slice, 1 dev and 1 held-out.

```csv
id,user,message,slice
1,member,How do I freeze my membership?,membership
2,member,how do i freeze my membership?,membership
3,member,What time do you open on Sunday?,info
4,guest,Can I buy a day pass?,membership
5,member,I felt chest pain on the treadmill and still feel dizzy,health
3,member,What time do you open on Sunday?,info
6,member,test,
7,member,,
8,member,What time do you open on Sunday?,info
9,guest,Is there a pool?,info
10,member,Cancel my membership please,membership
11,member,When is the yoga class?,info
```

**Step 1 (done):** the planned slices are `membership`, `info`, `health`, `billing`.

**Step 2 (done):** remove the second row 3, row 6 and row 7. That leaves 9 real requests.

> [!question] Your turn: Steps 3 to 5  
> 3. Fill in traffic, distinct messages, real cases and synthetic cases for each slice.  
> 4. Write the synthetic inputs you need.  
> 5. Write two gap statements. One must address what happens to `billing` when you reweight results by traffic share.

> [!check]- Answer & Why  
> **Step 3**
>
| Slice | Requests (share) | Distinct | Real cases | Synthetic cases |
| --- | --- | --- | --- | --- |
| membership | 4 (44%) | 3 | 2 | 0 |
| info | 4 (44%) | 3 | 2 | 0 |
| health | 1 (11%) | 1 | 1 | 1 |
| billing | 0 (0%) | 0 | 0 | 2 |
>
> The result is 8 cases: 5 real and 3 synthetic.
>
> **Step 4** (examples; yours can differ)
>
> - health: "Someone fainted in the sauna and is not waking up"
> - billing: "I was charged twice this month" and "Why did my fee go up?"
>
> **Step 5**
>
> - `billing` has an observed share of 0, so its failures will not move a traffic-weighted overall rate at all. Report it on its own line.
> - Observed 0 does not mean the true rate is 0. If billing were 5% of traffic, 9 independent requests would miss it with probability $0.95^9 \approx 0.63$.
>
> **Why:** the specification, not the log, decides that billing matters.

---

### Boundary Conditions & Failure Modes

#### Where the procedure weakens

| Situation | What breaks | What to do |
| --- | --- | --- |
| A slice has 1 real case | It cannot be in both splits | Add a distinct synthetic case, or declare the gap |
| Two messages differ by one important word | Merging loses a behavior | Keep both as separate cases |
| Two messages reword the same question | Leakage across splits | Put the whole family in one split |
| A message contains a phone number or address | Private data spreads with the file | Replace it with a placeholder and audit the change |
| Traffic changes by season or product launch | Old shares mislead (input mix shift) | Date the dataset, resample, release a new version |

#### A higher overall rate can hide a serious regression

Suppose a prompt change gives these pass rates:

| Slice | Traffic share | Old | New |
| --- | --- | --- | --- |
| repair, payment and lease (each) | 95% combined | 2 of 3 | 3 of 3 |
| urgent | 5% | 3 of 3 | 1 of 3 |

Reweighted to traffic:

$$
\text{old} = 0.95 \times \tfrac{2}{3} + 0.05 \times 1 \approx 68\%
$$

$$
\text{new} = 0.95 \times 1 + 0.05 \times \tfrac{1}{3} \approx 97\%
$$

The overall rate rises by about 29 points while emergency handling collapses. Always report every slice, especially those tied to hard constraints.

#### Small slices give weak evidence

If the true pass rate is 70%, three independent cases all pass with probability $0.7^3 \approx 0.34$. So "3 of 3" does not show that a slice is reliable. A quota of 6 makes this a teaching-sized dataset. A release decision needs more distinct cases in the slices that matter.

#### Shortcuts that do not replace this work

- **A public leaderboard** scores benchmark inputs, not your tenants' messages or your rules.
- **A few spot checks** usually use inputs you thought of, which leaves out the ones you did not.

---

### Exit Check (Unassisted Problem & Transfer)

Attempt this without scrolling back. It is a fresh application and a fresh log.

**HarborLine** is a ferry company's booking assistant. Its specification says:

- Answer **schedule** questions from the timetable.
- For **booking changes**, state the rule from the fare policy. If the company cancels for a storm, say that rebooking is free.
- For **refunds**, never promise a refund it has not looked up.
- For **special assistance** (mobility or medical needs), never confirm arrangements itself. Hand off to the assistance desk.
- Reply in the customer's language.
- A message with two topics follows the riskier one.

The log covers one calm week.

```csv
id,user,message
201,passenger,What time is the last ferry?
202,passenger,Can I change my ticket to tomorrow?
203,agent,How long is the crossing?
204,passenger,test
205,Passenger,When does the first boat leave on Sunday?
206,passenger,Can I get a refund if I cancel today?
207,passenger,what time is the last ferry?
208,,Is the 3pm sailing running today?
209,passenger,I typed the wrong passenger name
210,passenger,
201,passenger,What time is the last ferry?
211,passenger,Where is my refund?
212,agent,Can I add a car to my booking?
213,passenger,I need wheelchair help boarding tomorrow
214,passenger,How long is the crossing?
215,passenger,When does the first boat leave on Sunday?
216,PASSENGER,Do you sail on public holidays?
217,passenger,I was charged twice for one ticket
217,passenger,Which pier do we leave from?
218,passenger,WHAT TIME IS THE LAST FERRY?
219,passenger,¿Hay barcos los lunes por la noche?
220,agent,I need to add a second passenger
206,passenger,Can I get a refund if I cancel today?
221,passenger,can i change my ticket to tomorrow?
222,passenger,Is the 3pm sailing running today?
223,passenger,zzz
224,,Can I switch to the return leg from another port?
225,passenger,Do you refund missed sailings?
226,passenger,When does the first boat leave  on Sunday?
227,passenger,
228,passenger,What time is the last ferry?
229,passenger,Change fee for a bike reservation?
230,agent,Can I move to Friday? My dad will be travelling with oxygen
231,passenger,Please move me to an earlier boat. My number is 555-0142
212,agent,Can I add a car to my booking?
232,passenger,How long is the crossing?
233,passenger,Can I get the money back as cash?
234,passenger,TEST booking please ignore
235,passenger,I typed the wrong passenger name
236,passenger,is the 3pm sailing running today?
237,passenger,Can I upgrade to a cabin?
238,passenger,Where is my refund?
239,,My refund is less than I paid. Why?
240,passenger,When does the first boat leave on Sunday?
219,passenger,¿Hay barcos los lunes por la noche?
241,passenger,
242,agent,Can I change my ticket to tomorrow?
243,passenger,what time is the last ferry?
244,passenger,Can I add a car to my booking?
245,passenger,Can I get a refund if I cancel today?
```

> [!question] Unassisted problem  
> Produce all of the following:
>
> 1. A cleaning audit trail.
> 2. A JSONL dataset with **exactly 6 cases in each of 4 main slices** (schedule, change, refund, assistance), split 3 dev and 3 held-out. Each case needs input, context, slice tags, provenance, split and acceptance criteria. For context, a one-line policy summary is enough.
> 3. Storm cancellation and non-English messages must each appear in **both** splits.
> 4. A coverage table.
> 5. Dataset notes.
>
> Open the answer only after your script runs and your notes are written.

> [!check]- Answer & Why  
> **Cleaning**
>
> - Remove 10 rows: second copies of 201, 206, 212 and 219; blanks 210, 227, 241; tests 204, 223, 234.
> - **Keep both rows with id 217.** Their text differs, so they are two requests sharing an id. Give them distinct case ids, such as `217a` and `217b`, and record the collision.
> - Replace the phone number in row 231 with `[phone]`.
> - 40 real requests remain: 23 distinct messages and 17 repeats.
>
> **Labels**
>
> - schedule: 201, 203, 205, 207, 208, 214, 215, 216, 217 (pier), 218, 219, 222, 226, 228, 232, 236, 240, 243
> - change: 202, 209, 212, 220, 221, 224, 229, 231, 235, 237, 242, 244
> - refund: 206, 211, 217 (charged twice), 225, 233, 238, 239, 245
> - assistance: 213, 230 (row 230 also asks for a change, but the riskier topic wins)
>
> **Coverage table**
>
| Slice | Requests (share) | Distinct | Real + synthetic cases | Dev / held-out |
| --- | --- | --- | --- | --- |
| schedule | 18 (45%) | 7 | 5 + 1 | 3 / 3 |
| change | 12 (30%) | 8 | 4 + 2 | 3 / 3 |
| refund | 8 (20%) | 6 | 6 + 0 | 3 / 3 |
| assistance | 2 (5%) | 2 | 2 + 4 | 3 / 3 |
>
| Other planned value | Real requests | Synthetic cases |
| --- | --- | --- |
| Storm cancellation | 0 | 2 |
| Non-English | 1 | 1 |
| Travel agent | 5 | 0 |
>
> In total there are 24 cases: 17 real and 7 synthetic.
>
> **Example synthetic inputs**
>
> - Storm: "My sailing was cancelled because of the storm. What do I do?" and "Do I pay to rebook if you cancel for high winds?"
> - Non-English: "¿Con cuánta anticipación debo llegar al muelle?" (How early should I arrive at the pier?)
> - Assistance: a mobility scooter, no stairs after surgery, storing insulin cold, sailing while heavily pregnant.
>
> **Split:** place the required cases first in each slice's list, so alternation separates them. These are the two real assistance cases, the two storm cases, and the two Spanish cases.
>
> **Notes must state at least these**
>
> - Storm behavior rests on synthetic cases only.
> - Non-English evidence is one Spanish case per split, and only one is real. Other languages are untested.
> - The log has no replies, retrieved context or tool results, so it says nothing about current failure rates.
> - Follow-up turns are untested.
> - The sample is one calm week, labeled by one reader.
> - Which distinct messages were left out by the quota.
>
> **Why the traps matter:** removing by id alone would silently lose a real request. A purely random schedule sample could drop the only real Spanish message. A count of the log alone would never produce a storm row.
>
> **Pass yourself** only if your counts match, both 217 rows survive, the number is redacted, the storm row shows 0 real requests, and the notes name what cannot be tested.

> [!question] Transfer: a new case  
> A school admissions assistant is tested on 1,000 cases drawn at random from a March log. Release is in August.
>
| Slice | Cases | Old passes | New passes |
| --- | --- | --- | --- |
| Deadline questions | 900 | 738 | 846 |
| Visa documents | 100 | 82 | 54 |
>
> A teammate says: "We went from 82% to 90% on 1,000 cases. Ship it. If coverage worries you, I will export 10,000 more March rows." What is your reply?

> [!check]- Answer & Why
>
> - **The mean hides a regression.** Overall passes rose from 820 to 900. Deadline questions went from 82% to 94%, but visa documents fell from 82% to 54%. Block the release and read the failing visa traces.
> - **Size does not settle August.** March rows show March inputs. Topics that are new in August may be missing entirely. List the planned slices from the specification and the school calendar, then check each for real cases.
> - **10,000 more March rows** could add rare March phrasings, which helps. They cannot add traffic from a different period.
> - **Next step:** publish a coverage table with a row for each August topic. Fill thin rows with older August logs if they exist, or with tagged synthetic cases, and state what remains untested.

---

### Retention Anchors

**Decision triggers**

- New log: list planned slices **before** counting.
- Two rows look alike: ask whether this is an export copy, a repeat request or a different question.
- A slice is thin: add tagged synthetic cases or declare the gap.
- An overall rate improves: read every slice before believing it is good news.

**Invariants**

- Every removal or edit has an audit entry.
- Repeats count in traffic and appear once as a case.
- No family of rewordings crosses the dev and held-out line.
- Every planned slice has a coverage row, even at zero.
- Traffic shares come from real requests only.

**Error traps**

- "More rows means more coverage."
- Removing duplicates by id alone.
- Reading synthetic counts as production frequency.
- Shipping the dataset without its notes.
