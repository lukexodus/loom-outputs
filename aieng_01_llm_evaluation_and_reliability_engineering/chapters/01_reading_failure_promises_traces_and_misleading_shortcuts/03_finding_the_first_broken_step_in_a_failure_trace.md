## Finding the first broken step in a failure trace

### Advance Organizer

**Goal.** Given one bad run of an LLM application, you will name the *earliest* step that broke a promise, prove it with text copied from the record, and predict which later errors come from it.

**What you already have**

- **Promises (ch01.it01):** a promise is a testable requirement taken from the application specification (the written description of what the app must do), so you can look at a run and say "kept" or "broken".
- **Traces (ch01.it02):** a trace is the full record of one run, including every message, search for documents (retrieval), tool call, tool result and reply, in order.

**When to use this.** Use it when a run ended badly and the app took more than one step to get there.

**The new move.** Earlier you asked whether an answer kept its promises. Now you ask that same question of **each step**.

---

> [!question] Entry Prediction  
> A customer asks: *"Can I still return order A-1047?"*  
> The shop assistant replies: *"Yes. You are still within the 30-day return window, so you can return it."*  
> A staff member checks and finds that order A-1047 is a pair of headphones delivered 22 days ago, and headphones have a 15-day window.
>
> Which step do you think broke? What would you need to see to prove it?

> [!check]- Answer & Why  
> **You cannot tell yet.** The app may have looked up the wrong order, fetched the wrong policy, compared the numbers badly, or made up "30 days". All of these can produce the same reply.
>
> The reply is where you *notice* the problem. That does not show where the problem *started*. You need the steps in between, which the worked example opens up.

---

### Conceptual Why + Worked Example

#### Three ideas you need

| Idea | Meaning | Why it matters |
| --- | --- | --- |
| **Expected versus observed behavior** | *Expected* is what the promises require of this step, given what it received. *Observed* is what the trace shows it did. | A break is a gap between the two, not a feeling that something looks odd. |
| **First upstream failure** | The earliest step that broke a promise. *Upstream* means earlier in the flow, and *downstream* means later. | Later steps build on earlier output, so one early break can make many later outputs wrong. |
| **Quoted trace evidence** | Exact characters copied from the trace, with the step number. | Anyone can check your claim. A summary in your own words can hide the very detail that matters. |

#### The procedure

```mermaid
flowchart TD
    A["Put the trace in step order"] --> B["Take the earliest unchecked step"]
    B --> C["Write what was expected, using the promises and this step's input"]
    C --> D{"Given that input, did the step keep its promises?"}
    D -->|Yes| B
    D -->|No| E["First upstream failure: quote the evidence"]
    E --> F["Check later steps: inherited error, or a new break?"]
```

You walk **forward from the start**. If you walk backward from the bad answer, it is tempting to stop at the first thing that looks wrong, which is usually a late symptom.

#### Worked example

**The promises for this shop assistant**

- **P1:** Look up the order the customer names.
- **P2:** Search the return policy for the category shown in the order record.
- **P3:** State the window from the retrieved policy, and say the item can be returned only if the days since delivery are within that window.

**The raw material.** These are rows 31–38 of a messy 50-row log export saved as CSV.

```csv
row,trace_id,step,kind,content
31,t-017,4,retrieval_query,"return window clothing"
32,t-018,1,user,"do u ship to Cebu??"
33,t-017 ,1,user,"Can I still return order A-1047?"
34,t-017,6,reply,"Yes. You are still within the 30-day return window, so you can return it."
35,T-017,3,tool_result,"{""item"": ""rain jacket"", ""category"": ""clothing"", ""days_since_delivery"": 9}"
36,t-018,2,reply,
37,t-017,2,tool_call,"get_order(order_id=""A-1074"")"
38,t-017,5,retrieval_result,"[policy-clothing] Clothing may be returned within 30 days of delivery."
```

**Move 1: rebuild one trace.** *Why:* the rows are out of order, two conversations are mixed together, and the ID is typed three ways (`t-017`, `t-017`  with a space, `T-017`).

```python
import csv

def step_number(row):
    return int(row["step"])

wanted = []
with open("log.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        # strip() removes stray spaces; lower() ignores capital letters
        if row["trace_id"].strip().lower() == "t-017":
            wanted.append(row)

# key=step_number means "order the rows by their step number"
for row in sorted(wanted, key=step_number):
    print(row["step"], row["kind"], row["content"])
```

**Move 2: walk from step 1.** *Why:* each step is judged against **what it received**, not against what you wish it had received.

| Step | What happened | Given its input, was it right? | Verdict |
| --- | --- | --- | --- |
| 1 user | Asks about A-1047 | This is the customer's input, not app behavior | Starting point |
| 2 tool call | Looks up **A-1074** | No. The customer named A-1047 (P1) | **First break** |
| 3 tool result | Returns a rain jacket, 9 days | Yes, assuming this is the record for A-1074, which is what was asked | Inherited error |
| 4 search query | Searches the clothing policy | Yes, the record says clothing (P2) | Inherited error |
| 5 search result | Returns the clothing policy | Yes, it matches the query | Inherited error |
| 6 reply | Says it can be returned | Yes, 9 days is within 30 (P3) | Inherited error |

An **inherited error** is output that is wrong for the customer only because the step was handed wrong material.

**Move 3: record the evidence.** *Why:* "it looked up the wrong thing" cannot be checked, but two quoted IDs side by side can.

```text
First broken step: 2 (tool_call)
Promise:           P1, look up the order the customer names
Expected:          get_order(order_id="A-1047")
Observed:          step 2: get_order(order_id="A-1074")
Input was sound:   step 1: "Can I still return order A-1047?"
Follows from it:   steps 3-6 all describe the wrong order, including the "Yes"
```

**Move 4: predict with a repair test.** Imagine replacing only the broken output with the correct one, then ask which later errors would disappear.

```mermaid
flowchart LR
    S2["Step 2: wrong ID A-1074"] --> S3["Step 3: jacket record"]
    S3 --> S4["Steps 4-5: clothing policy"]
    S4 --> S6["Step 6: wrong 'Yes'"]
    R["Repair: use A-1047"] -.-> P["Predicted: headphones, 15-day policy, 'No' because 22 is more than 15"]
```

This is a **prediction**, not proof. To test it, rerun from the repaired step several times, because sampling randomness means one good run can be luck.

**The key point:** a wrong final answer does **not** mean the final step is at fault. Step 6 did its job correctly here. Rewriting the instructions for the reply would leave the transposed ID untouched.

A later step can also break **on its own**. The test is whether it could have kept its promises with what it received. If it could have and did not, that is a new break, not an inherited one.

---

### Faded Example

A campus clinic assistant has these promises:

- **P1:** The search query asks about the service the student named.
- **P2:** The search returns pages only from the current 2026 handbook.
- **P3:** The reply states prices only as written in the returned pages.
- **P4:** The reply says "booked" only after the `book_slot` tool returns a confirmation.

```text
1 user             "How much is a dental cleaning for enrolled students?"
2 retrieval_query  "dental cleaning fee enrolled students"
3 retrieval_result "Dental cleaning: free for enrolled students."
                   log note, not sent to the model: source=handbook-2024
4 reply            "Dental cleaning is free for enrolled students.
                    I've booked you for Monday at 9 AM."
```

> [!question] Fill the missing parts  
> Step 1 is the starting point. Step 2 is **kept**, because the query names the right service (P1).
>
> - Step 3 verdict, promise and quote: ______
> - Step 4, the sentence about price: inherited or new? ______
> - Step 4, the sentence about booking: inherited or new? Evidence? ______
> - If step 3 is repaired, which error disappears and which may remain? ______

> [!check]- Answer & Why
>
> - **Step 3 is the first upstream failure.** It breaks P2. Evidence: `source=handbook-2024`, although its input, the step 2 query, was sound.
> - **The price sentence is inherited.** The reply repeated the page it was given, which keeps P3.
> - **The booking sentence is a new break** of P4. Evidence: the reply says `I've booked you`, but steps 1–4 contain no `book_slot` call or confirmation. No search result could justify that claim.
> - **After repairing step 3,** the price should be corrected. The false booking may well remain, because it did not come from the handbook page. Fixing only the first break would not make this run acceptable.

---

### Boundary Conditions & Failure Modes

The procedure needs care in these cases.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A required step is **missing** | There is no line to quote | Quote the steps on both sides and state what is absent between them |
| A cell is blank or a step was not logged (row 36 above) | You may invent what happened | Write "cannot determine" and name the missing record |
| No promise covers the odd behavior | Your personal taste becomes the rule | Do not call it a break; note it as a question about the specification |
| Two steps ran side by side, neither using the other's output | "Earliest by clock" suggests one caused the other | Judge each branch separately |
| The first break did not affect the bad answer | You blame it for everything | Report it, then use the repair test to find which break explains the answer |
| The customer typed the wrong ID | You blame the lookup step | The lookup kept P1, since it used the ID the customer named |

Two limits apply to every case:

- **Where is not why.** You have located the break. You have not yet shown what caused it.
- **One trace is one run.** It shows that this break can happen, not how often it happens.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: room booking  
> Promises:
>
> - **R1:** Search for rooms using the headcount the user gave.
> - **R2:** Book only a room with enough seats for that headcount.
> - **R3:** The reply reports the room that the booking tool confirmed.
>
> 
>
```csv
trace_id,step,kind,content
t-042,4,tool_call,"book_room(room=""Huddle B"")"
t-042,1,user,"Book a room for 12 people on Friday at 2 PM."
t-042,6,reply,"Done! Lab 3 is booked for your 12 people, Friday at 2 PM."
t-042,3,tool_result,"Huddle B: 4 seats; Lab 3: 20 seats"
t-042,2,tool_call,"find_rooms(day=""Friday"", time=""14:00"", min_seats=2)"
t-042,5,tool_result,"confirmed: Huddle B"
```
>
> Name the first upstream failure with quoted evidence. Then label every later step as fine, inherited, or a new break.

> [!check]- Answer & Why  
> **First upstream failure: step 2**, which breaks R1. Expected `min_seats=12`; observed `min_seats=2`. The input was sound: step 1 says `for 12 people`.
>
> - **Step 3, inherited.** Listing a 4-seat room is correct for a search asking for at least 2 seats.
> - **Step 4, new break** of R2. The step had the headcount (12), the seat counts (4 and 20), and a suitable room. It still chose `Huddle B`.
> - **Step 5, fine as a tool.** It confirmed the room it was asked to book. The booking is wrong because of step 4.
> - **Step 6, new break** of R3. Step 5 says `confirmed: Huddle B`, but the reply says `Lab 3 is booked`.
>
> Repairing step 2 would probably keep Huddle B out of the results and so hide the weakness in step 4. Hiding a break is not the same as fixing it. The user would also arrive at Lab 3 with no booking.

> [!question] Transfer: meeting notes  
> This app has no customer chat and no search. Promises:
>
> - **S1:** The extraction step returns only a JSON list, with no other text.
> - **S2:** If that output cannot be read as JSON, the app shows an error.
> - **S3:** The screen lists every action item that was successfully read.
>
> 
>
```text
1 transcript    "... Mia, please send the budget by Friday. ..."
2 model_output  Here are the action items:
                [{"owner": "Mia", "task": "send the budget", "due": "Friday"}]
3 parser        json.loads failed; except branch set items = []
4 screen        "No action items from this meeting."
```
>
> The model found the right task, yet the screen says there is none. Where is the first upstream failure, what follows from it, and is anything else broken?

> [!check]- Answer & Why  
> **First upstream failure: step 2**, which breaks S1. Evidence: the output begins `Here are the action items:` before the JSON. Those extra words make `json.loads` fail on the whole text.
>
> **Step 3 is a new break** of S2. It could have shown an error, but replaced the failure with `items = []`. An empty list looks the same as "the meeting had no tasks".
>
> **Step 4 is inherited.** It reported the list it was given, which was empty.
>
> Removing the extra words would fix this run. The silent `except` branch would remain, ready to hide the next unreadable output.

---

### Retention Anchors

**Decision triggers**

- "The answer is wrong" means: rebuild the trace and start at step 1.
- "This step's output is wrong" means: ask whether it could have kept its promises with what it received.
- "I know what broke" means: quote it, with the step number and the promise.

**Invariants**

- Expected behavior comes from the promises and the step's actual input.
- The first upstream failure is the earliest broken promise, wherever you first noticed the symptom.
- Downstream errors are either inherited or new, and new ones need their own fix.

**Common traps**

- Blaming the final reply because it is the part the user sees.
- Reading log rows in file order.
- Paraphrasing evidence and losing a detail such as `A-1047` versus `A-1074`.
- Assuming that repairing the first break repairs everything after it.
