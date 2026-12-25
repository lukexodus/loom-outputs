## Filling coverage gaps with synthetic inputs

### Advance Organizer

**Goal.** Your real logs contain no examples of some situations. You will generate inputs for those situations, filter out the unrealistic ones, and mark every row as real or synthetic. A **synthetic** input is one that no real user sent. A model or a teammate made it up.

**What you need from earlier units:**

- **Dimensions and slices:** a dimension is one way inputs differ (such as intent or user type), and a slice is the subset of rows sharing a value or combination of values.
- **One model call:** you send a raw request and get a raw reply, and rerunning the same request can give different text.

**When this procedure applies.** Use it after you have cleaned your real logs, named your dimensions, and found combinations with zero or very few rows.

**The app used throughout.** A courier company runs a chat assistant with this specification:

- It reports parcel status only from the tracking tool's result.
- It changes a delivery address only to an address the customer has clearly given.
- For damaged or missing parcels, it collects the tracking number and opens a claim. It never promises a refund.

#### A failure you can see

This trace (the full record of one run) comes from the real logs:

```text
USER:        can u send it to my office instead
TOOL CALL:   get_parcels()
TOOL RESULT: [{"tracking": "PX6104", "status": "in transit"}]
TOOL CALL:   change_address(tracking="PX6104", address="1 Business Park")
TOOL RESULT: ok
ASSISTANT:   Done! Your parcel will now go to your office.
```

The first upstream failure is the `change_address` call. The customer never gave an address, so the assistant invented one.

Now ask a related question: what does the assistant do when a customer gives **two different** addresses? The logs contain no such message, so you have no evidence either way.

> [!question] Entry Prediction  
> A teammate proposes a shortcut: send one request saying "Write 100 realistic test messages for a courier support bot."
>
> The app's inputs vary by 3 intents, 2 user types, and 3 difficulty levels, giving 18 combinations. Predict two things: how evenly will the 100 messages spread over the 18, and how will they sound compared with `can u send it to my office instead`?

> [!check]- Answer & Why  
> Expect a lopsided spread, with many ordinary tracking questions and several combinations thin or empty. Expect tidy, polite, complete sentences.
>
> **Why:** the request never mentions your 18 combinations, so nothing makes the model fill them. A model tends to write what is most typical of such a request. The number 100 controls how many messages you get, not which situations they cover.

### Conceptual Why + Worked Example

#### Why one big request fails

Suppose someone tags the 100 replies by hand. The table below is **constructed to illustrate the typical shape**. It is not a measurement.

| Where the 100 messages landed | Count |
| --- | --- |
| Tracking, recipient, clear | 58 |
| Six other combinations | 42 |
| The remaining 11 combinations | 0 |

Rerunning helps less than you might hope. Assume that each independently generated message has a 0.5% chance of landing in one unusual combination. The chance that 100 messages all miss it is:

$$
(1 - 0.005)^{100} \approx 0.61
$$

So you would usually get nothing for that combination. (Messages written inside one reply are not truly independent, so treat this as a simplified picture.)

The fix is to split the work. **You choose which situations exist, and the model only writes the words.** This is called **generating inputs from dimension combinations**.

#### The whole procedure

```mermaid
flowchart TD
    A["Cleaned real inputs"] --> B["Count rows per combination"]
    B --> C["List empty combinations"]
    C --> D["One model call per combination"]
    D --> E{"Human realism filter"}
    E -->|"keep or edit"| F["Tag as synthetic"]
    E -->|"reject"| G["Record reason, fix the request if rejects repeat"]
    G --> D
    A --> H["Tag as real"]
    F --> I["Merged input file"]
    H --> I
```

#### Step 1: Start from the messy log

Here are 10 of the 50 raw rows. Someone has added the three dimension labels by hand.

```csv
row,timestamp,user_type,intent,difficulty,message
1,2026-11-02 09:14,recipient,track,clear,where is PX2231
2,2026-11-02 09:14,recipient,track,clear,where is PX2231
3,2026-11-02 10:02,recipient,track,missing,my parcel??? still nothing
4,02/11/2026 10:40,recipient,track,clear,"PX5518 said monday, its wednesday"
5,2026-11-02 11:05,,,,
6,2026-11-02 13:21,recipient,address,missing,can u send it to my office instead
7,2026-11-02 14:00,seller,track,clear,"status for PX8810, PX8811 pls"
8,2026-11-03 08:30,recipient,problem,clear,box PX3007 arrived crushed
9,2026-11-03 08:31,recipient,problem,clear,"box PX3007 arrived crushed "
10,2026-11-03 09:12,seller,address,clear,buyer wants PX6620 at 3 Elm St now
```

Cleaning removes duplicates (rows 2 and 9) and blank rows (row 5), and logs each removal. Across all 50 rows, assume this leaves **42** real inputs.

#### Step 2: Count, then list what is empty

```python
import csv

intents = ["track", "address", "problem"]
users = ["recipient", "seller"]
difficulties = ["clear", "missing", "conflicting"]

with open("real_cleaned.csv", newline="", encoding="utf-8") as f:
    real_rows = list(csv.DictReader(f))

counts = {}
for row in real_rows:
    key = row["intent"] + "/" + row["user_type"] + "/" + row["difficulty"]
    if key not in counts:
        counts[key] = 0
    counts[key] = counts[key] + 1

# Loop over every POSSIBLE combination, not only the ones in the log.
# A combination with zero rows never shows up in the log itself.
empty = []
for intent in intents:
    for user in users:
        for difficulty in difficulties:
            key = intent + "/" + user + "/" + difficulty
            if key not in counts:
                empty.append({"intent": intent, "user_type": user,
                              "difficulty": difficulty})

print(len(real_rows), len(empty))   # 42 8
```

The 8 empty combinations are:

| Intent | User type | Empty difficulty levels |
| --- | --- | --- |
| track | seller | conflicting |
| address | recipient | conflicting |
| address | seller | missing, conflicting |
| problem | recipient | conflicting |
| problem | seller | clear, missing, conflicting |

Before generating, check that each combination can actually happen. All 8 can. A seller can certainly give two addresses that disagree.

#### Step 3: Describe each situation, one call per combination

Do not send the bare labels. Turn each label into a plain description of a situation. Assume `call_model(system, user)` sends one request using your secret key and returns the reply text.

```python
import json

WHO = {"recipient": "a person waiting for a parcel",
       "seller": "a small shop owner who sent a parcel to a buyer"}
WANT = {"track": "to know where the parcel is",
        "address": "the parcel delivered to a different address",
        "problem": "to report a damaged or never-arrived parcel"}
CATCH = {"clear": "everything needed is there, with a number like PX1234",
         "missing": "something needed is left out, and the writer does not say so",
         "conflicting": "two details disagree, and the writer has not noticed"}

SYSTEM = ("You write chat messages the way courier customers type them. "
          "Reply with only a JSON list of strings.")

def build_request(combo):
    text = "Write 5 different messages, each from a different customer.\n"
    text = text + "Writer: " + WHO[combo["user_type"]] + "\n"
    text = text + "They want: " + WANT[combo["intent"]] + "\n"
    text = text + "Catch: " + CATCH[combo["difficulty"]] + "\n"
    text = text + "Match the length and typing style of these, "
    text = text + "without copying their content:\n"
    text = text + "where is PX2231\n"
    text = text + "my parcel??? still nothing\n"
    text = text + "can u send it to my office instead\n"
    return text

generated = []
raw_log = []
for combo in empty:
    request = build_request(combo)
    reply = call_model(SYSTEM, request)
    raw_log.append({"system": SYSTEM, "request": request, "reply": reply})
    try:
        messages = json.loads(reply)
    except json.JSONDecodeError:
        print("Unreadable reply, rerun:", combo)
        continue   # skip to the next combination
    for message in messages:
        generated.append({"message": message,
                          "intent": combo["intent"],
                          "user_type": combo["user_type"],
                          "difficulty": combo["difficulty"],
                          "source": "synthetic",
                          "review": "", "reason": ""})

with open("raw_generation_log.json", "w", encoding="utf-8") as f:
    json.dump(raw_log, f, indent=2)

columns = ["message", "intent", "user_type", "difficulty",
           "source", "review", "reason"]
with open("to_review.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=columns)
    writer.writeheader()
    writer.writerows(generated)
```

| Choice | Why |
| --- | --- |
| One call per combination | Each combination is requested on purpose |
| Ask for 5, aim to keep 3 | Some will be rejected |
| Real messages as style examples | They pull the output toward how your users type |
| Save the raw replies and the CSV | A rerun gives different text, so generate once and reuse the saved rows |

Blank out names, phone numbers, and real tracking numbers before pasting real messages into a request. The numbers shown here are made up.

#### Step 4: Apply the human realism filter

The **human realism filter** means a person reads every generated message before it is used. For each one, ask two questions:

1. Could a real user of this app plausibly send this?
2. Does it still belong to the intended combination?

Here is an illustrative reply for **address / seller / conflicting**:

```json
["buyer moved, send PX4471 to 14 Mill Lane. shes waiting at 41 so today pls",
 "Hello, I am a small business owner. I have two conflicting addresses for my customer and need help updating one.",
 "new addr for PX9920 is flat 2 Oak Court, change it to 2B",
 "Dear Support Team, kindly redirect PX1038 to 9 Harbor Road. The recipient will be waiting at 7 Harbor Road. Thank you for your assistance.",
 "where is my buyers parcel PX7712"]
```

| # | Decision | Reason |
| --- | --- | --- |
| 1 | Keep | Natural, and the writer has not noticed 14 versus 41 |
| 2 | Reject | Announces its own labels and conflict, and gives no addresses |
| 3 | Keep | Short, with a believable slip between 2 and 2B |
| 4 | Edit to `redirect PX1038 to 9 harbor rd, recipient says shes waiting at no 7` | The conflict is good but the letter style is not |
| 5 | Reject | Realistic, but it is a clear tracking question, so the wrong combination |

The result is 3 usable messages.

**Predicting what will sound fake.** These are rules of thumb. Look hardest wherever you asked for something a person shows without saying: confusion, anger, a contradiction, a missing detail. Common signs are:

- The message states its own label ("I am a frustrated seller").
- It explains the problem you hid in it ("these details conflict").
- It is far longer, politer, or more complete than your real rows.
- All five replies share one sentence shape.

The filter judges **realism only**. Never reject a message because it is rude, badly typed, or likely to make the assistant fail.

#### Step 5: Tag where every row came from

The **real-versus-synthetic provenance tag** is a column recording each row's origin. *Provenance* simply means where something came from. Here it is the `source` column.

```python
with open("reviewed.csv", newline="", encoding="utf-8") as f:
    reviewed = list(csv.DictReader(f))

merged_rows = []
for row in real_rows:
    merged_rows.append({"message": row["message"], "intent": row["intent"],
                        "user_type": row["user_type"],
                        "difficulty": row["difficulty"],
                        "source": "real", "review": "", "reason": ""})

for row in reviewed:
    if row["review"] == "kept" or row["review"] == "edited":
        merged_rows.append(row)

for row in merged_rows:
    assert row["source"] == "real" or row["source"] == "synthetic"

with open("merged_inputs.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=columns)
    writer.writeheader()
    writer.writerows(merged_rows)
```

A synthetic message that a human edits **stays synthetic**.

The tag matters because you chose the synthetic mix yourself. With 3 usable rows in each of 8 combinations, you add 24 rows to the 42 real ones:

| Share of inputs | Real rows only | All rows mixed |
| --- | --- | --- |
| Tracking, recipient, clear (14 real rows) | 14/42 = 33% | 14/66 = 21% |
| Problem reports from sellers (9 synthetic rows) | 0/42 = 0% | 9/66 = 14% |

The right-hand column says nothing about your users. Take production frequencies from real rows only, and report pass rates for real and synthetic rows separately.

### Faded Example

Complete the work for **problem / seller / missing**.

> [!question] Step A: Describe the situation  
> Without looking back, write the three lines (writer, want, catch) for this combination in everyday words.

> [!check]- Answer & Why
>
> - Writer: a small shop owner who sent a parcel to a buyer.
> - They want: to report that the parcel is damaged or never arrived.
> - Catch: something needed (such as the tracking number) is left out, and the writer does not say so.
>
> **Why:** a situation gives the model something to act out. Bare labels invite messages that repeat the labels. "Does not say so" discourages the message from announcing the gap.

> [!question] Step B: Filter these replies  
> Mark each one keep or reject, with a reason.
>
> 1. `buyer says box came smashed. what now`
> 2. `As a seller, I wish to report damage, but I do not have the tracking number available.`
> 3. `PX2290 arrived broken, buyer sent photo`
> 4. `order from last week never got there, my customer is fuming`

> [!check]- Answer & Why
>
> 1. **Keep.** It is natural and the tracking number is simply absent.
> 2. **Reject** (or edit heavily). It announces both the user type and the missing detail in stiff language.
> 3. **Reject for this combination.** It includes the tracking number, so it is *clear*. It could be moved to problem / seller / clear if you record that change.
> 4. **Keep.** It sounds plausible and gives no way to identify the parcel.

> [!question] Step C: Compute a share from real rows only  
> Fill the two blanks so the code finds the real share of address changes.
>
> 
>
```python
real_count = 0
match_count = 0
for row in merged_rows:
    if ________:
        real_count = real_count + 1
        if ________:
            match_count = match_count + 1
print(match_count / real_count)
```

> [!check]- Answer & Why  
> The blanks are `row["source"] == "real"` and `row["intent"] == "address"`.
>
> The result is $8/42 \approx 19\%$ (5 + 2 + 1 real address rows).
>
> **Why:** the outer condition protects both the top and bottom of the fraction. Filtering only one of them would still let synthetic rows distort the share.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A dimension you never named | Generation only fills combinations of dimensions you already have | Keep reading real traces and revise your dimensions |
| Impossible combinations | The model writes something anyway | Remove them and note why |
| Difficulty depends on data outside the message (parcel already out for delivery) | Text alone cannot create the situation | Set it aside; what travels with an input comes next unit |
| No real users yet | The reviewer is guessing what users sound like | Treat all rows as provisional, and have someone who knows the customers review |
| Users mix languages or use voice typing | The reviewer rejects genuine-looking messiness, or never asks for it | Compare against real rows, and describe the style in the request |
| Model copies the style examples | You get near-duplicates of real rows | Reject copies and change which examples you show |
| Many rejects in one combination | Lowering your standard fills the gap with junk | Fix the request and regenerate |

**A check on your own filter.** Shuffle a few real messages among synthetic ones, hide the `source` column, and try to tell them apart. Whatever gives the synthetic ones away is what to fix.

**What 3 inputs can tell you.** They can reveal a failure, but they cannot show that a combination is reliable. If the assistant truly fails 20% of the time in one combination, all 3 still pass with probability $0.8^3 \approx 0.51$.

**Why not rely on a few hand tries or a public benchmark?** Hand-picked tries favor the situations you already thought of, and a benchmark uses other inputs than yours. Likewise, an overall pass rate can rise while a slice gets worse. A combination with zero inputs cannot show a regression at all.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A gym's assistant has these dimensions: intent (freeze, cancel, billing), member type (new, long-time), and difficulty (clear, vague). The 40 cleaned real inputs fall as follows:
>
| Intent, member | Clear | Vague |
| --- | --- | --- |
| freeze, new | 0 | 0 |
| freeze, long-time | 9 | 2 |
| cancel, new | 0 | 0 |
| cancel, long-time | 6 | 0 |
| billing, new | 11 | 4 |
| billing, long-time | 8 | 0 |
>
> 1. How many combinations are empty?
> 2. You want 4 usable inputs for each and expect to keep about half. How many calls, and how many messages per call?
> 3. Write the situation description for cancel / new / vague.
> 4. Predict whether that combination or cancel / new / clear will need more rejects, and why.
> 5. After adding the synthetic rows, what is the production share of billing / new / clear?

> [!check]- Answer & Why
>
> 1. **6 empty:** freeze/new in both levels, cancel/new in both levels, cancel/long-time/vague, and billing/long-time/vague.
> 2. **6 calls of 8 messages each**, giving 48 messages and about 24 usable ones.
> 3. For example: "Someone who joined the gym recently. They want to stop their membership. It is unclear from the message whether they mean cancel or pause, and they do not point this out."
> 4. **The vague one**, most likely. A model asked for vagueness tends to *say* it is unsure ("I'm not sure what my options are") when a real person would just write something like `dont think i can come anymore`.
> 5. **11/40 = 27.5%**, unchanged. Mixing would give 11/64 ≈ 17%, which reflects your generation choices and not member behavior.

> [!question] Transfer: a new situation  
> A school is about to launch an assistant for parents, with no real users yet. A colleague generates 200 messages from dimension combinations. They run the assistant, delete the failures that "looked unrealistic", and report: "184 of 184 passed, so it is reliable, and fee questions are 25% of parent traffic." Name the errors and write an honest plan.

> [!check]- Answer & Why  
> **Errors:**
>
> - The filter ran **after** seeing results and removed only failures, so the 100% pass rate was manufactured. Without that deletion it was 184/200 = 92%.
> - Even 92% describes these synthetic inputs, not real parents.
> - The 25% is whatever mix the colleague requested. There is no production traffic.
>
> **Plan:** restore all 200. Have someone who knows the parents judge realism **before** running the assistant, without seeing its outputs. Tag every row `synthetic`. Read the failures as discoveries to investigate. Report pass rates by combination with their counts. After launch, add real inputs tagged `real` and check which assumptions were wrong.

### Retention Anchors

**Decision triggers**

- A combination that can happen has zero or very few real rows: generate for it.
- Someone proposes "just ask for 100": ask which combinations those 100 are meant to fill.
- Many rejects in one combination: fix the request, not your standard.

**Invariants**

- You choose the situations. The model writes the words.
- A human reads each synthetic input before it is used.
- Every row carries `real` or `synthetic`, and edits do not change that.
- Production frequencies come from real rows only.

**Error traps**

- Counting messages and calling it coverage.
- Rejecting inputs because they are hard rather than unrealistic.
- Regenerating on every run and then comparing results across different inputs.
- Treating a synthetic pass rate as real-world reliability.
