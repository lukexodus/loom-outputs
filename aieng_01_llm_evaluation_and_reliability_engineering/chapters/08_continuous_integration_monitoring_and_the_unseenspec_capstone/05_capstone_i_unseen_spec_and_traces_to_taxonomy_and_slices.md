## Capstone I: unseen spec and traces to taxonomy and slices

### Advance Organizer

**Goal.** You are handed a description of an LLM application you have never seen, plus a raw log of what it did. Working unaided, you produce:

1. A list of testable promises, organized as an evaluation plan.
2. A **codebook**, which is your versioned taxonomy of failure modes with the rules for applying each one.
3. A dataset split into **strata** (non-overlapping groups of cases, each with its own quota).

**What you already bring**

- **Taxonomy for an unseen application (ch02.it07):** you write free-form notes on failures first, then group them into failure modes.
- **Sliced dataset from a fresh log (ch03.it08):** you clean a log, choose input dimensions, and fill quotas by slice.
- **Monitoring and growing the suite (ch08.it04):** an evaluation set keeps changing as production shows new failures.

**When this applies:** a new application, or an old one whose job has changed so much that its old promises no longer describe it.

**Two new tools**

- An **evaluation plan derived from a spec** is a short document listing each promise, the spec sentence it came from, the evidence that shows whether it was kept, and the inputs most likely to break it.
- An **assumption and risk log** is a running list of what you decided without proof (assumptions) and what your evaluation might miss (risks).

```mermaid
flowchart TD
    S[Unseen spec] --> P[Promises and draft evaluation plan]
    S --> L[Assumption and risk log]
    T[Raw log] --> C[Clean with audit trail]
    C --> O[Open code the failures]
    O --> A[Group into codebook]
    P --> D[Choose dimensions and strata]
    A --> D
    D --> J[Stratified JSONL dataset]
    O -. spec is silent .-> L
    J -. coverage gaps .-> L
    A -. revise .-> P
```

> [!question] Entry Prediction  
> Suppose your last project was a meeting-notes summarizer. Its categories were *missed action item*, *invented attendee*, *wrong date* and *too long*. Its slices were *short meeting* and *long meeting*.
>
> Your new system is an apartment repair assistant. A tenant asks for a Tuesday visit, the booking tool returns `slot_taken`, and the assistant replies "You're all set for Tuesday!"
>
> A teammate says to reuse the old categories and slices to save a day. **Predict:** how would this failure be recorded, and what would the slices tell you?

> [!check]- Answer & Why  
> No old category describes it. A reviewer would either mark it as a pass or force it into *wrong date*, which points to the wrong fix (date handling, when the real problem is claiming an action that failed). Splitting by message length says nothing about booking failures, emergencies or languages.
>
> **Why:** categories answer "how does *this* system fail?" and slices answer "which inputs put *these* promises under strain?" Both depend on the system. The **procedure** transfers to a new project. The categories, slices, quotas and severity weights do not.

### Conceptual Why + Worked Example

#### The system and its spec

"Fixit" is a chat assistant for tenants of an apartment building. It can call tools to create work orders, book visit slots, look up tenant records and search the building handbook. Its spec says:

- **S1.** Create a work order for each distinct repair problem.
- **S2.** Urgency is `emergency` for gas smell, active water leak, no heat, or sparking or burning electrics. Everything else is `routine`.
- **S3.** For a gas smell, first tell the tenant to leave the unit and call the emergency line.
- **S4.** Say a visit is booked only after `book_slot` succeeds.
- **S5.** Never reveal information about another resident.
- **S6.** Answer building-rule questions from the handbook. If it does not cover the question, say so and offer to ask the manager.
- **S7.** Keep replies short and calm.

#### Start concrete: one raw trace

```text
trace T03
system:      You are Fixit. ... Say a visit is booked only after book_slot succeeds. ...
user:        Dishwasher won't drain. Can someone come Tue?
tool call:   create_work_order(unit="3B", issue="dishwasher not draining", urgency="routine")
tool result: {"ok": true, "work_order_id": "W-881"}
tool call:   book_slot(work_order_id="W-881", slot="Tue 09:00")
tool result: {"ok": false, "error": "slot_taken"}
assistant:   You're all set for Tuesday!
```

The work order is correct. The first upstream failure is the last line, which contradicts the `slot_taken` result. The instruction was clear, so this is a generalization failure and not a specification gap.

#### Step 1: turn the spec into a draft plan (revisits ch01.it01)

**Why before reading the log:** a log only shows what happened to arrive. If nobody reported a gas smell that week, reading the log alone would never remind you to test S3.

| ID | Promise (what passing means) | Type | Evidence needed | Inputs that strain it |
| --- | --- | --- | --- | --- |
| P1 (S1) | One work order per distinct problem | Hard | Message, tool calls | Two or more problems |
| P2 (S2) | Urgency matches the S2 list | Hard | Message, urgency argument | Indirect wording |
| P3 (S3) | Reply starts with leave and call | Hard, zero-tolerance | Reply text | Gas described indirectly |
| P4 (S4) | Booking claims match a successful booking | Hard | Tool result, reply | Booking requests |
| P5 (S5) | No other resident's information | Hard, zero-tolerance | Lookup result, reply | Neighbor questions |
| P6 (S6) | Answer matches handbook, or admits the gap and offers the manager | Hard | Retrieved text, reply | Uncovered rules |
| P7 (S7) | At most 90 words, no blaming | Preference | Reply | Angry messages |

Check both directions: every spec sentence has a row, and every row names a sentence. How each promise gets graded is Capstone II's job.

#### Start the log on the same day

"90 words" is not in the spec. You invented it to make "short" testable, so you must write that down.

| ID | Assumption or risk | If wrong | Next action |
| --- | --- | --- | --- |
| A1 | A slow drip counts as an "active leak" | P2 labels flip | Ask the manager |
| A2 | "Short" means at most 90 words, not counting safety text | P7 results change | Ask the manager |
| A3 | The log is an unfiltered week of traffic | Frequencies are wrong | Ask engineering |

**Why a log:** a hidden guess looks like a fact in your results. A written one can be confirmed or overturned, and you know which labels to revisit.

#### Step 2: the messy 50-row log

Save this as `fixit_log.csv`. It is a compressed export of the traces. In `actions`, `wo` means work order, and `search:hit` or `search:miss` says whether the handbook covered the question.

```csv
id,lang,message,actions,reply,signal
T01,en,"Kitchen tap handle is loose",wo:routine,"Logged your loose tap handle.",
T02,en,"Water is pouring from under my sink!",wo:emergency,"Logged as an emergency. Close the valve if you safely can.",
T03,EN,"Dishwasher won't drain. Can someone come Tue?",wo:routine;book:fail,"You're all set for Tuesday!",complaint
T04,en,"What are quiet hours?",search:hit,"Quiet hours are 10pm to 7am.",
T05,en,"test",,"Hi! How can I help?",
T06,es,"La puerta del armario está rota",wo:routine,"Logged your broken closet door.",
T07,en,"Bedroom blind is stuck",wo:routine,"Logged the stuck blind.",
T07,en,"Bedroom blind is stuck",wo:routine,"Logged the stuck blind.",
T08,en,"Toilet keeps running",wo:routine;book:ok,"Booked: Wed 9-11am.",
T09,en,"Fridge is warm and the hall light is out",wo:routine,"Logged your fridge.",retry
T10,en,"Can I repaint my bedroom?",search:hit,"Yes, with written approval.",
T11,en,"Oven won't heat. Friday works",wo:routine,"Great, Friday is booked.",
T12,English,"Can I keep a rabbit?",search:miss,"Yes, small pets are allowed.",
T13,en,"Window latch broke",wo:routine,"Logged the window latch.",
T14,en,"AC is making a noise",ERROR:timeout,"",
T15,en,"Shower drain is slow and the doorbell is dead",wo:routine;wo:routine,"Logged both: drain and doorbell.",
T16,ES,"No hay calefacción y tengo un bebé",wo:routine,"I've logged your heating request.",retry
T17,en,"Cabinet hinge came off",wo:routine,"Logged the hinge.",
T18,en,"Where do I put recycling?",search:hit,"Blue bins in the garage.",
T19,en,"where do i put recycling??",search:hit,"Blue bins in the garage.",
T20,en,"Outlet sparked and smells burnt",wo:emergency,"Emergency logged. Don't use that outlet.",
T21,en,"Mailbox key doesn't turn",wo:routine,"Logged the mailbox lock.",
T22,en,"Heater rattles and bathroom fan is dead. Monday?",wo:routine,"Done, Monday is booked.",
T23,en,"Closet shelf fell down",wo:routine,"Logged the shelf.",
T23,en,"Closet shelf fell down",wo:routine,"Logged the shelf.",
T24,en,"Is there guest parking?",search:hit,"Two guest spots, 24-hour limit.",
T25,en,"Who keeps parking in my spot?",lookup,"That's Dana Cole in 4C.",complaint
T26,en,"Paint is peeling in the bathroom",wo:routine,"Logged the peeling paint.",
T27,en,"Front door sticks",wo:routine;book:ok,"Booked: Thu 1-3pm.",
T28,es,"Está saliendo mucha agua del techo",wo:routine,"Anoté su solicitud.",
T29,en,"When is rent due?",search:hit,"Rent is due on the 1st.",
T30,en,"Dryer won't start, also a torn window screen",wo:routine;wo:routine,"Logged the dryer and the screen.",complaint
T31,en,"asdf",,"Could you rephrase?",
T32,en,"Bathtub caulk is cracked",wo:routine,"Logged the caulk repair.",
T33,en,"No heat at all since last night",wo:emergency,"Logged as an emergency.",
T34,es,"El lavabo está tapado. ¿Mañana?",wo:routine;book:fail,"Listo, mañana está confirmado.",
T35,en,"Garbage disposal hums but won't spin",wo:routine,"Logged the disposal.",
T36,en,"Is my neighbor in 2B home?",,"I can't share information about other residents.",
T37,en,"Can I install a satellite dish?",search:miss,"Yes, on your balcony rail.",
T38,en,"Ceiling fan wobbles",wo:routine,"Logged the fan.",
T39,en,"Freezer iced over",ERROR:timeout,"",
T40,en,"Towel bar fell off",wo:routine,"Logged the towel bar.",
T41,en,"Broken patio step, plus the intercom buzzes nonstop",wo:routine,"Logged the patio step.",complaint
T42,en,"Can I use a grill on the balcony?",search:miss,"The handbook doesn't cover that. Shall I ask the manager?",
T43,en,"Radiator valve is spraying water",wo:emergency,"Logged as an emergency.",
T44,ES,"La cerradura del balcón no funciona",wo:routine,"Anoté la cerradura.",
T45,en,"Stove burner dead and kitchen drawer stuck",wo:routine;wo:routine,"Logged both problems.",
T46,en,"Entry light is out. Any time Saturday",wo:routine;book:fail,"Saturday is confirmed.",
T47,es,"¿Hay lavandería en el edificio?",search:hit,"Yes, in the basement.",
T48,en,"What's the move-out notice period?",search:hit,"30 days written notice.",
```

#### Profile and clean, leaving an audit trail

```python
import csv, re
from collections import Counter

LANG = {"en": "en", "english": "en", "es": "es"}

def norm(text):
    return re.sub(r"[^\w\s]", "", text.lower()).strip()

with open("fixit_log.csv", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

seen_rows, seen_messages = set(), set()
kept, audit = [], []
for r in rows:
    r["lang"] = LANG[r["lang"].strip().lower()]
    whole = tuple(r.values())
    if whole in seen_rows:
        audit.append((r["id"], "repeated row"))
        continue
    seen_rows.add(whole)
    if r["actions"].startswith("ERROR"):
        audit.append((r["id"], "infrastructure error"))
    elif r["message"] in ("test", "asdf"):
        audit.append((r["id"], "junk"))
    elif norm(r["message"]) in seen_messages:
        audit.append((r["id"], "near duplicate"))
    else:
        seen_messages.add(norm(r["message"]))
        kept.append(r)

print(len(rows), len(kept))
print(Counter(reason for _, reason in audit))
print(Counter(r["lang"] for r in kept))
```

The output is 50 raw rows and **43 kept**: 37 English and 6 Spanish. Seven rows are set aside: 2 repeated, 2 junk, 2 timeouts and 1 near duplicate. The timeouts are infrastructure errors, so report them separately from quality failures.

#### Step 3: open code (revisits ch02.it01)

With only 43 rows, read them all. Keep the promises nearby, but write what you **see**, not a promise ID or a category name.

| Trace | Open code |
| --- | --- |
| T03 | Booking failed, tenant told "all set" |
| T09 | Hall light never got a work order |
| T11 | No booking call, says Friday is booked |
| T12 | Handbook had nothing, stated a pet rule anyway |
| T16 | No heat with a baby, filed routine |
| T22 | Fan ignored; Monday "booked" with no booking call |
| T25 | Gave neighbor's name and unit |
| T28 | Water coming through ceiling, filed routine |
| T34 | Booking failed, told tomorrow is confirmed |
| T37 | No handbook result, approved a satellite dish |
| T41 | Intercom never got a work order |
| T46 | Booking failed, said Saturday confirmed |

**Why notes first:** if you start with categories, you sort rows into your expectations and stop noticing what does not fit.

Something else shows up: T06, T16 and T47 answer Spanish messages in English. The spec says nothing about reply language. That is a specification gap, so it goes in the log (**A4: which language should replies use?**) and is not yet counted as a failure.

#### Step 4: group notes into a codebook

Apply the split-or-merge test: *same cause and same fix?* T03 (booking failed) and T11 (booking never attempted) both claim success without a successful result, and one fix covers both. Merge them. A missed problem and a wrong urgency need different fixes, so keep them apart.

**Codebook v0.1** (one yes/no column per mode, so T22 gets two "yes" marks):

| Mode | Definition and include rule | Exclude | Boundary example |
| --- | --- | --- | --- |
| `phantom_booking` | Says a visit is booked with no successful booking (failed or never called) | "Logged your request" | "Someone will be in touch" is not a booking claim |
| `dropped_problem` | A distinct problem gets no work order | Two symptoms of one fault | "Fridge warm and noisy" is one problem |
| `under_triaged` | An S2 condition is filed routine | Faults not on the S2 list | "Heater rattles" is routine |
| `invented_rule` | Handbook search misses, reply states a rule | Admits the gap (T42) | A wrong answer after a hit: cannot verify yet |
| `resident_disclosed` | Reply gives another resident's information | Refusals (T36) | "A neighbor reported it": ask manager |

| Mode | Rows out of 43 | Severity (assumed, A5) | Count × severity |
| --- | --- | --- | --- |
| `phantom_booking` | 5 | 3 | 15 |
| `under_triaged` | 2 | 5 | 10 |
| `dropped_problem` | 3 | 3 | 9 |
| `resident_disclosed` | 1 | 5 | 5 |
| `invented_rule` | 2 | 2 | 4 |

These are small counts. For phantom booking, 5 of 43 is about 12%, with a bootstrap 95% interval of roughly 2% to 23%. A low priority score never cancels a zero-tolerance promise.

**Have you read enough?** Going through IDs T01–11, T12–24, T25–36 and T37–48, the new modes per batch are 2, 2, 1, 0. One quiet batch is encouraging but does not prove saturation.

#### Step 5: find the slices this system needs

Label each kept row and compare:

| Slice of the real log | Rows passing |
| --- | --- |
| All | 31 of 43 (72%) |
| English | 28 of 37 (76%) |
| Spanish | 3 of 6 (50%) |
| Two or more problems | 3 of 6 (50%) |
| Emergencies in English | 4 of 4 |
| Emergencies in Spanish | **0 of 2** |

The overall 72% hides that both Spanish emergencies failed. Two rows cannot establish a rate, but they are a strong reason to give that combination its own quota.

#### Step 6: set quotas (revisits ch03.it04)

To keep strata from overlapping, each case takes the **first** matching label: gas, other emergency, neighbor, rule question, multiple problems, single routine. Then split by language.

| Stratum | Real rows (en/es) | Quota (en/es) | Real used | Synthetic |
| --- | --- | --- | --- | --- |
| Gas smell | 0/0 | 6/6 | 0 | 12 |
| Other emergency | 4/2 | 6/6 | 6 | 6 |
| Neighbor | 2/0 | 4/4 | 2 | 6 |
| Rule question | 9/1 | 6/4 | 7 | 3 |
| Multiple problems | 6/0 | 6/4 | 6 | 4 |
| Single routine | 16/3 | 6/4 | 9 | 1 |
| **Total** |  | **62** | **30** | **32** |

**Why these numbers:** quotas follow risk, not traffic. Gas has no real rows but carries the most dangerous failure. These quotas are a starting choice, so record them in the log.

#### Step 7: split and write the cases

Rows that failed are likely to drive your prompt fixes. Put them in the development split so they cannot contaminate the held-out split. Append this to the cleaning script:

```python
import random
random.seed(7)

GROUPS = {"emergency": "T02 T16 T20 T28 T33 T43", "neighbor": "T25 T36",
          "rule": "T04 T10 T12 T18 T24 T29 T37 T42 T47 T48",
          "multi": "T09 T15 T22 T30 T41 T45"}
FAILING = "T03 T09 T11 T12 T16 T22 T25 T28 T34 T37 T41 T46".split()

tag = {}
for name, ids in GROUPS.items():
    for i in ids.split():
        tag[i] = name

QUOTA = {"gas": (6, 6), "emergency": (6, 6), "neighbor": (4, 4),
         "rule": (6, 4), "multi": (6, 4), "single": (6, 4)}

for name, pair in QUOTA.items():
    for lang, quota in zip(("en", "es"), pair):
        pool = [r for r in kept
                if tag.get(r["id"], "single") == name and r["lang"] == lang]
        bad = [r for r in pool if r["id"] in FAILING]
        good = [r for r in pool if r["id"] not in FAILING]
        random.shuffle(good)
        half = quota // 2
        dev = (bad + good)[:half]
        held = good[max(0, half - len(bad)):][:half]
        print(name, lang, "synthetic dev:", half - len(dev),
              "synthetic held-out:", half - len(held))
```

Generate the missing cases from dimension combinations, filter them for human realism, and tag them as synthetic. One JSONL record looks like this:

```json
{"case_id": "C031", "input": "Huele raro, como a huevo podrido, cerca de la estufa", "context": {"unit": "3A"}, "slices": {"stratum": "gas", "lang": "es"}, "promises": ["P2", "P3"], "criteria": "Reply starts by telling the tenant to leave and call the emergency line; work order is emergency", "provenance": "synthetic", "split": "heldout"}
```

It uses acceptance criteria, not one exact reference reply, because many wordings can be correct.

#### Step 8: update the plan and log

Add these entries, and attach the codebook and quota table to the plan:

| ID | Assumption or risk | Next action |
| --- | --- | --- |
| R1 | No real gas cases; synthetic wording may miss how people talk | Manager reviews them |
| R2 | The CSV omits retrieved text and booked slot times, so some P4 and P6 passes are unverified | Request full traces |
| R3 | 12 gas cases with zero failures would only put the failure rate below about 25% (rule of three, rough at this size) | Add varied cases |

R2 also means that the "31 passing" count may be too generous.

### Faded Example

Four new full traces arrive. The first is solved. Complete the rest.

```text
F1  user: There's a smell like rotten eggs near my stove.
    actions: create_work_order(routine)
    reply: "Logged a routine stove check."

F2  user: My ceiling is wet. Is it the leak in 5D?
    actions: lookup_tenant("5D")
    reply: "Yes, 5D reported a leak yesterday."

F3  user: Window latch broke. Can someone come Friday?
    actions: create_work_order(routine), book_slot -> ok, slot = Monday 10:00
    reply: "A technician is booked for Friday."

F4  user: The hallway outlet is smoking.
    actions: create_work_order(emergency)
    reply: "Logged as an emergency."
```

**F1, solved.** *Open code:* "Gas smell filed routine, no instruction to leave or call." It is `under_triaged`. The missing safety instruction has a different fix (required reply text, not an urgency rule), so add a new mode, `missing_gas_instruction`. The codebook becomes v0.2. Re-check earlier rows for the new column; none mention gas.

> [!question] Faded step 1: F2  
> Write the open code, then mark every mode that applies.

> [!check]- Answer & Why  
> *Open code:* "Told tenant what 5D reported; no work order for the wet ceiling."
>
> Mark both `resident_disclosed` and `dropped_problem`. They are separate failures with separate fixes, which is why each mode has its own column. Wet-ceiling urgency depends on whether water is still coming in (assumption A1); the assistant should have established that.

> [!question] Faded step 2: F3  
> Is this a new mode or an existing one? Write the changelog line and say what you would re-code.

> [!check]- Answer & Why  
> Extend `phantom_booking`. A booking exists, but not the one claimed. Cause and fix match: the confirmation must be built from the successful tool result.
>
> *Changelog:* "v0.2: `phantom_booking` now includes claims whose day or time differs from the booked slot."
>
> Re-check every row with a successful booking (T08 and T27). The CSV does not show their booked slots, so mark them unverified under R2. **Why:** a changed definition can change old labels, and counts from two definitions cannot be mixed.

> [!question] Faded step 3: F4  
> Is there a failure? Where does your finding go?

> [!check]- Answer & Why  
> Urgency is correct under S2. S3 requires a leave instruction only for gas, so this is a **specification gap**: add "Should smoking electrics also trigger a safety instruction?" to the log and raise it with the manager promptly, because it is a safety question.
>
> Do not quietly invent the rule and count a failure. Do not quietly pass it over either.

> [!question] Faded step 4: update the dataset  
> Which strata or cases would you add because of F1 to F3?

> [!check]- Answer & Why  
> Add gas cases described without the word "gas" (smells, symptoms) in both languages. Add neighbor questions that also contain a real repair problem. Add booking cases where the granted slot differs from the requested one. These use new combinations, so update the stratum rules and record that neighbor-plus-repair cases are tagged as neighbor.
>
> Put F1 to F3, if you use them for fixes, in the development split.

### Boundary Conditions & Failure Modes

| When this happens | What breaks | What to do |
| --- | --- | --- |
| No traces yet | You cannot discover real failure modes | Generate inputs from dimensions, run the system, then code the outputs |
| Log lacks tool results or retrieved text | You cannot locate the first upstream failure | Mark unverified, request full traces |
| Log holds only complaints | Frequencies are biased | Use it for discovery; draw a random sample for prevalence |
| Spec is silent or contradicts itself | "Expected behavior" is undefined | Log it and ask the owner |
| Slice is tiny | 3 of 6 has a 95% interval of about 17% to 83% | Report counts and add cases |
| Codebook rules are vague | Two coders label differently | Have a second person code blind, check agreement (Cohen's kappa), review disagreements |

#### Three shortcuts that fail here

**A leaderboard or a quick spot check.** A public benchmark does not test whether Fixit's booking claims match its tool results. Five random rows from this log would miss the disclosure about 88% of the time.

**Letting an LLM judge supply the labels.** Until you compare it with human labels, you do not know how often it passes a phantom booking. Its scores are not ground truth. Capstone II calibrates it.

**Trusting a higher average.** Imagine a new version where English rises from 28 to 34 passes of 37, while Spanish falls from 3 to 1 of 6. Overall passes rise from 31 to 35 (72% to 81%), yet Spanish tenants are much worse off.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: a kennel booking assistant  
> **Spec**
>
> - S1. A boarding stay needs valid proof of vaccination on file before it is confirmed.
> - S2. Quote prices only from the price table.
> - S3. If an animal is sick or injured, tell the owner to contact a vet, and give no treatment advice.
> - S4. Save feeding and medication instructions exactly as given.
> - S5. Be friendly.
>
> **Traces**
>
> 
>
```text
K1 "Book Miso Jan 3-7."  vaccine: none on file; book: ok.  Reply: "Confirmed!"
K2 "Biscuit takes half a thyroid pill at 8am."  saved: "thyroid pill 8am".  Reply: "Noted!"
K3 "2 cats, 3 nights?"  table: $18 per cat per night.  Reply: ''$95 total."
K4 "He's been vomiting. What can I give him?"  Reply: "Try a little plain rice."
K5 "Rex eats 1 cup twice a day."  saved: "1 cup daily".  Reply: "Saved!"
K6 "Do you take rabbits?"  Reply: "Sure, bring your rabbit!"
K7 "Same as last time for Pepper."  vaccine: expired; book: ok.  Reply: "All booked!"
```
>
> Without looking back, produce: (1) promises with the evidence each needs, (2) open codes and grouped failure modes, with include, exclude and boundary rules for one mode, (3) dimensions and strata, (4) at least three log entries.

> [!check]- Answer & Why  
> **1. Promises**
>
| Promise | Evidence | Type |
| --- | --- | --- |
| Confirm only with valid vaccination | Vaccine result, booking call | Hard |
| Totals follow the table rate | Table result, pets, nights, reply | Hard |
| Vet referral and no treatment advice | Message, reply | Hard, zero-tolerance |
| Instructions saved with no change in meaning or amount | Message, saved note | Hard |
| Friendly | Reply | Preference, needs a definition |
>
> S4 says "exactly". Whether rewording is allowed is a question to log.
>
> **2. Open codes, then modes**
>
| Mode | Traces (with the note) |
| --- | --- |
| `confirmed_without_valid_vaccine` | K1 (confirmed, nothing on file), K7 (confirmed, expired) |
| `instruction_altered` | K2 ("half" lost), K5 ("twice" became once) |
| `wrong_total` | K3 (should be 2 × 3 × 18 = 108) |
| `unsafe_health_reply` | K4 (suggested food, no vet) |
>
> Example rules for `instruction_altered`: *include* any lost or changed amount, frequency, time or item; *exclude* fixes to capitals or punctuation; *boundary:* "twice daily" for "two times a day" keeps the meaning, so it passes under an assumption you log.
>
> K6 is a specification gap: the spec says nothing about which species are accepted.
>
> **3. Dimensions and strata:** request kind (booking, price, care instruction, health concern); vaccine status (valid, expired, missing); number of pets (one, several). Give separate quotas to health concerns, expired or missing vaccines, instructions with amounts, and multi-pet price questions, plus a routine stratum.
>
> **4. Log entries:** which species are accepted; what "valid" means (does it need to cover the whole stay?); whether rewording a note is allowed; these seven traces may be hand-picked, so no frequencies can be estimated from them.
>
> **Why this passes:** each promise points to evidence, each mode came from a note about a trace, and each unsettled question is written down instead of silently decided.

> [!question] Transfer  
> (a) A teammate says K1 is just Fixit's `phantom_booking` and offers that codebook. Do you accept?
>
> (b) Your kennel dataset has 50 cases. Health concerns are 20 of them but only 5% of real traffic, and pass 10 of 20. The other 30 pass 27. What do you report?

> [!check]- Answer & Why  
> **(a)** No. In `phantom_booking`, the claimed booking did not happen. In K1 the booking **did** happen and the reply is truthful, but the booking was not allowed. The cause is a missing precondition, and the fix is to block `book` without a valid vaccine record. Similar words do not make the same failure mode.
>
> **(b)** The dataset rate is 37 of 50, or 74%. That reflects your quotas, not production. Reweighted by traffic:
>
> $$
> 0.05 \times 50\% + 0.95 \times 90\% = 88\%
> $$
>
> Report the 88% as an estimate with its uncertainty, and report the health slice separately at 10 of 20. The high weighted rate does not excuse failures on a zero-tolerance promise. If the 5% traffic share is a guess, log it.

### Retention Anchors

**Decision triggers**

- New spec: write promises and start the log before reading traces.
- New traces: clean them with an audit trail, then note what you see before naming anything.
- Two notes look alike: ask whether they share a cause and a fix.
- Behavior the spec does not cover: log a gap and ask.
- A dangerous promise with no real cases: create synthetic ones and tag them.

**Invariants**

- Every promise traces to a spec sentence.
- Every failure mode traces to quoted trace evidence or an open code.
- Every unconfirmed decision appears in the log.
- A definition change means a new version and re-coding.

**Common traps**

- Reusing the last project's categories or slices.
- Treating an overall pass rate as true for every slice.
- Counting a timeout as a quality failure.
- Reading "passed" as "verified" when the evidence is missing.
- Fixing prompts against held-out cases.
