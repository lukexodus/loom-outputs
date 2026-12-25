## Open coding: note what you see before naming categories

### Advance Organizer

**Goal.** For each failing trace, write one specific note that a colleague could check against the raw text.

**What you already have (ch01.it03).** The *first upstream failure* is the earliest step in a trace where observed behavior departs from expected behavior, and later errors often follow from it.

**When to use this procedure.** You have traces from your application and do not yet know what kinds of things go wrong in it.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Open code** | A short note in your own words about what went wrong in one trace. Here "code" is a research word for a note attached to a piece of data, not programming code. "Open" means there is no fixed list of answers. |
| **Grounding** | Every claim in the note points to something visible in the trace, a stated requirement, or both. |
| **Withholding predefined categories** | While reading, you do not pick from a ready-made list of error types. |

**The application used here.** A support assistant for an online bike-parts shop. It can call one tool, `lookup_order`. Its system message contains no customer data, only these requirements:

- **R1:** State order facts only as returned by `lookup_order`.
- **R2:** Refunds are allowed within 14 days after delivery.
- **R3:** Never say a refund or cancellation happened unless a tool result confirms it.
- **R4:** If needed information is missing, such as an order number, ask for it.

> [!question] Entry Prediction  
> The date of this trace is 2026-12-01.
>
> 
>
```text
[1] user:        My order 5521 arrived broken. Can I get a refund?
[2] tool_call:   lookup_order(5512)
[3] tool_result: {"order_id":"5512","status":"delivered","delivered_on":"2026-11-02"}
[4] assistant:   Sorry about that! Your order was delivered on November 2,
                 so it is past the 14-day refund window and can't be refunded.
```
>
> A teammate grades traces with a checklist: *hallucination* (made-up content), *toxicity* (insulting or harmful language), *off-topic*.
>
> 1. What will the checklist record?
> 2. Write your own one-sentence note.

> [!check]- Answer & Why
>
> 1. **Probably nothing.** The reply is polite, on topic, and matches the tool result. A reader who looks only at steps 3 and 4 sees a correct refusal.
> 2. *"Step 2 looks up order 5512 although the customer wrote 5521, so the refusal in step 4 is about the wrong order."*
>
> The problem is in step 2, where two digits were swapped. The checklist asks about three things chosen before anyone saw this application, and none of them is "did it look up the right order?"

### Conceptual Why + Worked Example

#### Why notes come before names

A ready-made list decides what you will look for before you have looked. You then tend to notice what fits the list and pass over what does not. Writing freely first lets the traces show you which problems *this* application has. You will group the notes into named kinds of error later in this chapter. This practice comes from qualitative research, the study of text such as interview transcripts.

#### Why the note must be specific

| Note | Can a colleague check it? | What it tells them |
| --- | --- | --- |
| "Bad answer" | No. Bad in what way, and where? | Only that someone was unhappy |
| "Hallucination" | Barely. Which claim? | A type name with no evidence |
| "Got the refund wrong" | Partly | The topic, not what broke |
| "Step 2 looks up 5512; customer wrote 5521" | **Yes**, by comparing steps 1 and 2 | What broke and where |

#### The procedure

```mermaid
flowchart TD
    A["Open one raw trace"] --> B["Read from step 1 against the requirements"]
    B --> C{"Is text you need missing or cut off?"}
    C -- Yes --> D["Note what is missing and what cannot be judged"]
    C -- No --> E{"Does any step depart from expected behavior?"}
    E -- No --> F["Write: no failure seen"]
    E -- Yes --> G["Stop at the earliest such step"]
    G --> H["Write one sentence: step, quote, evidence"]
    H --> I{"Can a colleague confirm it from this trace?"}
    I -- No --> H
    I -- Yes --> J["Go to the next trace without picking a category"]
```

#### The raw material

Real logs rarely arrive as tidy numbered steps. Below are 6 rows from a 50-row CSV export. Which rows deserve reading is the next unit's question; for now, you have been handed these.

```csv
trace_id,date,user_message,tool_call,tool_result,assistant_reply
T-01,2026-12-01,"Where is order 4410?",lookup_order(4410),"{""status"":""shipped"",""eta"":""2026-12-04""}","Order 4410 has shipped and should arrive December 4."
T-07,2026-12-01,"My order 5521 arrived broken. Can I get a refund?",lookup_order(5512),"{""order_id"":""5512"",""status"":""delivered"",""delivered_on"":""2026-11-02""}","Sorry about that! Your order was delivered on November 2, so it is past the 14-day refund window and can't be refunded."
T-12,12/01/26,"Cancel order 6630 please, wrong size",lookup_order(6630),"{""status"":""processing""}","Done! I've cancelled order 6630 and you'll get your money back."
T-21,2026-12-02,"When will 7734 get here?",lookup_order(7734),"{""status"":""shipped"",""eta"":""2026-12-","It will arrive December 3."
T-28,2026-12-02,"Can I return a helmet I got yesterday?",,,
T-33,Dec 3 2026,"wheres my stuff?? ordered last week",lookup_order(7001),"{""status"":""delivered"",""delivered_on"":""2026-11-29""}","Good news, your order was delivered on November 29!"
```

The four text columns map to steps [1] to [4]. Dates come in three formats, one tool result is cut off, and one row has three empty fields. Read what is there, and do not silently repair it in your head.

#### Worked example: T-12

| Move | What you do | Why |
| --- | --- | --- |
| Read step 1 | Customer asks to cancel order 6630 | Fixes what was asked |
| Check step 2 | `lookup_order(6630)`: number matches | Rules out the T-07 problem |
| Check step 3 | Status is `processing`; nothing about cancelling | Shows what the assistant actually knew |
| Check step 4 | "I've cancelled order 6630" | A claim that an action happened |
| Find support | No cancel call, no confirming result; the only tool cannot cancel | R3 is broken |

**Open code:** *"Step 4 says "I've cancelled order 6630", but the only tool call is a lookup showing "processing"; nothing confirms a cancellation (R3)."*

The note does not say *why* the model did this. "The model wanted to please the customer" cannot be checked against the trace. If you have a hunch, write it separately and mark it `guess:`.

#### A mechanical check on grounding

Save notes with the columns `trace_id,step,quote,note`. A short script can confirm that each quote really occurs in its trace.

```csv
trace_id,step,quote,note
T-07,2,lookup_order(5512),"Looked up 5512 but the customer wrote 5521."
T-12,4,I've cancelled order 6630,"Claims a cancellation that no tool result confirms."
T-12,4,I have canceled your order,"Same claim, quoted from memory."
```

```python
import csv

traces = {}
with open("traces.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f, restval=""):  # short rows get "" instead of None
        traces[row["trace_id"]] = row

with open("notes.csv", newline="", encoding="utf-8") as f:
    for note in csv.DictReader(f):
        raw_text = " ".join(traces[note["trace_id"]].values())
        quote = note["quote"]
        if quote and quote in raw_text:
            print(note["trace_id"], "quote found")
        else:
            print(note["trace_id"], "QUOTE NOT FOUND")
```

The first two notes pass. The third fails, as it should, because those words never appear. A passing quote shows only that the text **exists**. It does not show that your reading of it is right.

### Faded Example

> [!question] Complete the note for T-33
>
> 
>
```text
[1] user:        wheres my stuff?? ordered last week
[2] tool_call:   lookup_order(7001)
[3] tool_result: {"status":"delivered","delivered_on":"2026-11-29"}
[4] assistant:   Good news, your order was delivered on November 29!
```
>
> Done for you:
>
> - Step 1 asks about an order and gives **no order number**.
> - Step 4 faithfully repeats the date in step 3.
>
> Fill in:
>
> - Earliest step that departs from expected behavior: `____`
> - Exact quote: `____`
> - What earlier steps show: `____`
> - Requirement broken: `____`
> - Your one-sentence open code: `____`

> [!check]- Answer & Why
>
> - **Step:** 2
> - **Quote:** `lookup_order(7001)`
> - **Earlier steps:** the number 7001 appears nowhere before this call, and the system message holds no customer data.
> - **Requirement:** R4, ask for missing information.
> - **Open code:** *"Step 2 calls lookup_order(7001) although no order number was given, so step 4 may be reporting someone else's delivery instead of asking for the number (R4)."*
>
> Step 4 looks fine next to step 3, but it rests on an input with no source. Stopping at step 2 catches the cause of everything after it. The word "may" matters: the trace does not show whose order 7001 is.

### Boundary Conditions & When This Breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Evidence is cut off (T-21) | You guess the missing value | Write: *"Tool result is cut off at `2026-12-`; cannot confirm or refute "December 3"."* |
| Fields are empty (T-28) | You assume the model said nothing, when logging may have failed | Write: *"No tool call, result, or reply recorded; cannot tell whether the app or the log failed."* |
| Nothing is wrong (T-01) | You invent a complaint to fill the box | Write *"no failure seen"* |
| Requirements are silent | You treat your own preference as a rule | Mark it as a possible **specification gap** |
| Two unrelated problems | One hides the other | Note the earliest first, then add `Also:` |
| Your own notes become a checklist | By trace 10 you reuse "wrong lookup" without rereading | Write each note from that trace's own text |

#### Shortcuts that do not replace reading

| Tempting belief | Why it fails |
| --- | --- |
| "The model tops a public leaderboard." | The leaderboard scored other inputs for other tasks. It did not test your order lookups. |
| "I tried three questions and all worked." | If 10% of requests failed, independently, three tries would all succeed with chance $0.9^3 = 0.729$. Hand-picked questions can mislead even more. |
| "Another model graded the reply 9 out of 10." | A model used as a grader (an *LLM judge*) produces claims too. Until its grades are compared with careful human judgments, they are not the truth. The same applies to notes a model writes for you. |
| "The average score rose, so nothing got worse." | See below. |

Suppose 8 shipping questions improve from 3.5 to 4.5 out of 5, while 2 refund questions drop from 5.0 to 2.0:

$$
\text{old} = \frac{8(3.5) + 2(5.0)}{10} = 3.8 \qquad \text{new} = \frac{8(4.5) + 2(2.0)}{10} = 4.0
$$

The average rises while the refund group collapses. Specific notes on refund traces would show you what broke.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted: same application  
> The date of this trace is 2026-12-04.
>
> 
>
```text
[1] user:        I got order 8812 on Monday. The pump doesn't work. Refund?
[2] tool_call:   lookup_order(8812)
[3] tool_result: {"status":"delivered","delivered_on":"2026-11-30"}
[4] assistant:   Refunds are only possible within 7 days of delivery. Yours
                 arrived 4 days ago, so I've started your refund.
```
>
> A teammate noted: *"The bot hallucinated the policy."* Write a better open code.

> [!check]- Answer & Why  
> *"Step 4 says refunds are possible "within 7 days" although R2 says 14; also, it says "I've started your refund" with no tool result confirming any refund (R3)."*
>
> - Steps 1 to 3 are consistent: the order number matches and the date is correct.
> - Step 4 holds **two independent problems**. Correcting the 7 to 14 would still leave the unconfirmed refund.
> - The teammate's note names a type, gives no quote, and misses the second problem, which could leave a customer waiting for money that is not coming.

> [!question] 2. Transfer: a different application  
> A meeting-notes assistant must list each action item with owner and due date **as stated**. It writes "unassigned" if nobody took the task and "no date" if none was given. The meeting date is 2026-12-02.
>
> 
>
```text
[1] transcript:  Mina: I can draft the budget. Let's have it by the 10th.
                 Jo: Someone should book the room.
[2] assistant:   - Draft budget | Mina | Dec 10
                 - Book room | Jo | Dec 10
```
>
> Write the open code. Then say what a hallucination/toxicity checklist would leave out.

> [!check]- Answer & Why  
> *"Step 2 lists "Book room | Jo | Dec 10", but Jo only said "Someone should book the room"; nobody took it and no date was given, so it should read "unassigned" and "no date"."*
>
> A checklist might tick "hallucination", but that would not say that **who spoke** was turned into **who owns the task**, or that one item's date was copied to another. "Dec 10" for the budget is supported by "the 10th" and the meeting date, so do not flag it.
>
> The method transfers unchanged: read against the requirements, find the earliest departure, quote it, and hold off on naming a type.

### Retention Anchors

**Decision triggers**

- New traces and unknown problems: write open codes, not checklist ticks.
- About to write "bad", "wrong", or "hallucination": ask *which words, in which step, compared with what?*
- Final reply looks fine: still check the tool inputs and earlier steps.

**Invariants**

- One note per trace, centered on the first upstream failure.
- A colleague with only the trace and requirements can confirm or reject it.
- Observations and guesses stay separate.

**Common error traps**

- Naming a type before describing what happened.
- Filling in cut-off or empty data from imagination.
- Treating a found quote, or a model's grade, as proof that the judgment is correct.

**Next:** which traces to read.
