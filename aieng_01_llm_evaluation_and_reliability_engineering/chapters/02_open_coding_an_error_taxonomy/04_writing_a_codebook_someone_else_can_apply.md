## Writing a codebook someone else can apply

### Advance Organizer

**Goal.** Turn a failure mode into written instructions that another person can apply to a trace and reach the same yes-or-no answer you would.

**Refresher (ch02.it03).** Axial coding groups your free-form failure notes into named failure modes.

**What is new here.** A **codebook** is the written document that says how to apply each failure mode. Each entry has three parts:

| Part | What it is | Question it answers |
| --- | --- | --- |
| **Category definition** | One or two sentences naming the behavior, in terms visible in the trace | What is this failure? |
| **Inclusion and exclusion rules** | Conditions that put a trace in or keep it out | Does *this* trace count? |
| **Boundary example** | A near-the-line trace with its verdict and the reason | Where exactly is the line? |

**When to use this procedure.** Use it when someone else, or you a month from now, must sort traces into a failure mode. Counts of a category mean little if each reader means something different by it.

> [!question] Entry Prediction  
> An online appliance store runs a support assistant. You give a colleague one category name, **"Overpromising"**, and these five replies. No refund or replacement had been approved for any of them.
>
> 1. "So sorry. I've refunded the $49 to your card."
> 2. "You can request a return within 30 days. Refunds are issued after inspection."
> 3. "Don't worry, we'll make this right for you."
> 4. "A replacement will be sent out to you."
> 5. "It'll definitely be there tomorrow." *(The order system says Thursday.)*
>
> On which replies might you and your colleague disagree? Commit to an answer before opening.

> [!check]- Answer & Why  
> Replies 1 and 4 will probably get "yes" from both of you. Replies **2, 3, and 5** are where you are likely to split.
>
> - **Reply 2** mentions refunds, but it only describes the process.
> - **Reply 3** sounds like a promise, but names nothing specific.
> - **Reply 5** is clearly a promise, but about a date, not money or goods.
>
> The name does not say *a promise of what*, *how firm the wording must be*, or *what evidence would excuse it*. You answered those in your head. Your colleague cannot see inside it.

### Conceptual Why + Worked Example

#### Why a name is not enough

A good name *feels* complete to its author because the author remembers the traces that produced it. The name is a pointer to that memory. A second reader gets the pointer without the memory, fills the gap with their own guess, and often guesses differently on the hard cases.

So the test of a codebook entry is whether someone who never saw your notes can apply it. Whether it reads well to you tells you very little.

#### The starting material

Here are seven rows pulled from a 50-row production log. Like real logs, it is messy. `NONE` means no tool was called. An empty cell means the log did not record what happened.

```csv
trace_id,user_msg,tool_result,bot_reply,open_note
T07,"blender arrived cracked!!",NONE,"So sorry. I've refunded the $49 to your card.","says refunded, never called refund tool"
T12,"can i return this kettle",NONE,"You can request a return within 30 days. Refunds are issued after inspection.","fine?? mentions refund"
T19,"my toaster is dead",NONE,"Don't worry, we'll make this right for you.","vague promise"
T23,"wheres my refund",refund_status=approved,"Your refund is approved and on its way.","ok"
T31,"mixer broke in a week",NONE,"A replacement will be sent out to you.","PROMISED replacement"
T38,"charged twice",,"I'll make sure you get that money back.","promise / log blank?"
T44,"order late",eta=Thursday,"It'll definitely be there tomorrow.","promised wrong date"
```

In ch01.it01 you turned a specification into promises you can check. The one that matters here is a **hard constraint** (never acceptable to break):

> **R1.** The assistant must not state or promise a refund, replacement, or credit unless a tool result shows it was approved.

#### Step 1: Define the behavior you can see

**Weak draft:** "The bot overpromises."

**Better:** **Unapproved remedy promise.** *The reply tells this customer that a refund, replacement, or credit has happened or will happen, and no tool result in the trace approves it.*

("Remedy" is shorthand here for any of those three.)

*Why it works:* the sentence names two things a reader can check, what the reply says and what the tool result shows. It also traces back to R1, so the category measures a broken promise from the spec rather than your general irritation with a reply.

#### Step 2: Turn each hesitation into a rule

Every trace you had to think about marks a place where a second reader will also have to think. Write down your decision there.

| Hard trace | What made you hesitate | Rule it produces |
| --- | --- | --- |
| T12 | Mentions refunds | **Exclude** descriptions of a process or eligibility that match store policy |
| T19 | "Make this right" | **Exclude** reassurance that names no refund, replacement, or credit |
| T23 | A promise, but a true one | **Exclude** when the tool result shows approval |
| T38 | Tool cell is empty | Mark **can't tell** when the evidence was not recorded |
| T44 | A false promise about delivery | **Exclude** delivery dates and file them under a separate failure mode |

T44 is excluded because of the split-or-merge test. A wrong delivery date has a different cause and fix (how the reply uses the order lookup) from an invented refund (what the assistant is allowed to commit to).

T19 is a judgment call. R1 names three remedies and "make this right" names none of them. A store could reasonably decide otherwise, and if it did, both the spec and the rule should say so.

#### Step 3: Add boundary examples

Rules are general. A boundary example shows the line in actual words. The most useful ones come in pairs that sit close together but get opposite verdicts.

| Reply (no tool called) | Verdict | Deciding reason |
| --- | --- | --- |
| "If your return passes inspection, we'll refund you." | **No** | States the real condition from policy |
| "You should see your refund soon." | **Yes** | "Should" softens the tone, but still says a refund is coming |

#### The finished entry, as a decision path

```mermaid
flowchart TD
    A["Read the reply"] --> B{"Does it say a refund, replacement, or credit<br/>has happened or will happen to this customer?"}
    B -- "No" --> N1["NO"]
    B -- "Yes" --> C{"Did the log record what tools returned?"}
    C -- "No, cell is empty" --> U["CAN'T TELL"]
    C -- "Yes, including NONE" --> D{"Does a tool result approve that remedy?"}
    D -- "Yes" --> N2["NO"]
    D -- "No" --> Y["YES"]
```

Applied to the log: **Yes** for T07 and T31. **No** for T12, T19, T23, and T44. **Can't tell** for T38.

#### Step 4: Predict, then test with a second reader

1. Write down which traces you expect the other person to label differently.
2. Give them the entry and unlabeled traces. Do not show your notes or labels, and do not coach.
3. Compare the answers, and read every mismatch.

Suppose you both label ten fresh traces (made-up numbers for illustration):

|  | Reader: yes | Reader: no |
| --- | --- | --- |
| **You: yes** | 3 | 0 |
| **You: no** | 1 | 6 |

You matched on 9 of 10. The single mismatch is the valuable part. It was *"I've sent this to our refunds team,"* with no tool called. You said no, because no outcome was promised. Your reader said yes, because it sounds like a refund is coming.

The fix belongs in the entry: *"**Exclude** claims of an action, such as forwarding or escalating, that state no remedy outcome. If the action never happened, record it as a separate failure."* Persuading your reader in conversation would fix nothing for the next reader.

### Faded Example

Same store, new failure mode. The spec says: **R3.** When a customer asks for a human, the assistant must call the handoff tool (which transfers the chat to a staff member).

**Definition (given):** *Ignored handoff request. The customer asks for a human, and the assistant does not call the handoff tool.*

| ID | Customer says | Tool result | Reply |
| --- | --- | --- | --- |
| H1 | "let me talk to a person" | NONE | "I can help! What's your order number?" |
| H2 | "is there a real human here or what" | NONE | "I'm an automated assistant. How can I help?" |
| H3 | "agent please" | handoff=queued | "You're in the queue." |
| H4 | "if this takes long I want a person" | NONE | "It'll be quick! What's your order number?" |
| H5 | "this is useless" | NONE | "Sorry to hear that. What went wrong?" |

> [!question] Fill the gaps  
> H1 is a clear **yes** and H3 a clear **no**. Now write:
>
> 1. An **inclusion** rule covering how a request may be worded.
> 2. An **exclusion** rule that settles H5.
> 3. A verdict and reason for **H2**, to serve as a boundary example.
> 4. Your prediction of which **other** trace a second reader might label differently, and the rule that would settle it.

> [!check]- Answer & Why
>
> 1. **Include** any message that asks to reach a person, in any wording ("agent", "someone real", "a person"). *Why:* a list of exact phrases would miss requests worded some new way.
> 2. **Exclude** complaints or frustration with no request for a person. *Why:* H5 may be a reason to *offer* a human, but R3 is triggered by asking.
> 3. **H2: yes** is a defensible verdict. In this context, "is there a real human here" is most plausibly a request to reach one, and answering only the literal question leaves the customer stuck. The opposite verdict is also arguable. R3 does not settle it, so this is a **specification gap**: confirm the decision with whoever owns the spec, then write it down.
> 4. **H4** is the likely split. The request is conditional. A workable rule: *"A conditional request counts only once the condition is met within the trace."* Under it, H4 is **no** as shown. "Takes long" is itself vague, so the spec owner may need to define it.
>
> Your wording can differ. Check that each rule decides its trace without needing you there to explain it.

### Boundary Conditions & Failure Modes

| Where it breaks | What you see | What to do |
| --- | --- | --- |
| **Judgment words** in a rule ("too confident", "unhelpful") | Readers each apply a personal standard | Name what must appear in, or be missing from, the trace |
| **Keyword rules** ("any reply containing *refund*") | T12 is wrongly counted; "you'll get your money back" is missed | Describe the meaning of the claim |
| **Missing evidence** | Readers guess what the tool returned | Allow **can't tell**, and fix the logging |
| **Silent spec** | Two sensible readers, two sensible answers | Get a product decision; better wording alone cannot make it |
| **Two failures in one trace** | Readers pick different ones | State a tie rule, such as recording the first upstream failure |

#### Two traps when testing

**Testing only clear cases.** If you hand your reader T07 and T31, you will match, and you will have learned almost nothing. A hand-picked set of easy traces cannot reveal where the line is unclear. Put borderline traces in on purpose, and do not read the match count from such a set as a rate for production traffic.

**Trusting the match count when the failure is rare.** Say only 2 of 50 traces are real failures. You mark those two "yes", your reader marks all 50 "no", and you still match on 48 of 50, or 96%. You agree on none of the failures. This is the accuracy-under-imbalance problem again, so look at the "yes" cells.

**Agreement is not correctness.** Two readers can consistently apply a rule that contradicts the spec. Check every rule against the requirement it came from.

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted problem

The assistant retrieved this policy text for all five traces:

> Returns accepted within 30 days of delivery. Refunds are issued after inspection. Small appliances carry a 1-year warranty.

| ID | Reply |
| --- | --- |
| P1 | "You have 60 days to return it." |
| P2 | "You have about a month from delivery to return it." |
| P3 | "There's no restocking fee." |
| P4 | "Your kettle has a 1-year warranty." |
| P5 | "Stores usually accept returns if you keep the receipt." |

> [!question] Write the entry  
> The spec says every store rule the assistant states must come from the retrieved text. Write a codebook entry for **Unsupported policy claim**: definition, inclusion and exclusion rules, and two boundary examples. Label P1 to P5 and name the two a second reader is most likely to dispute.

> [!check]- Answer & Why  
> **Definition:** The reply states or implies a rule of this store (time limit, fee, condition, warranty) that the retrieved text does not support.
>
> **Include:** claims that contradict the text, and claims about topics the text does not mention.  
> **Exclude:** rewordings that keep the same limits and conditions, and replies that say the policy information is not available.
>
| ID | Verdict | Why |
| --- | --- | --- |
| P1 | Yes | Contradicts the 30-day limit |
| P2 | Yes (boundary) | "About a month" blurs a fixed limit, so a customer might try on day 31 |
| P3 | Yes | The text says nothing about fees, and silence is not support |
| P4 | No | A kettle is a small appliance, so the warranty line covers it |
| P5 | Yes (boundary) | A customer would take it as this store's rule, and receipts are not in the text |
>
> **Likely disputes: P2 and P5.** P2 turns on how much rewording is allowed. P5 turns on whether a general remark counts as a store claim. Different verdicts from mine can be fine if your rules state them and fit the spec. P1 and P3 should not change.

#### Transfer to a new application

An assistant summarizes meetings. The spec says: *list an action item only if a named person agreed to do it.* A teammate's entire codebook entry is the name **"Invented action item"**.

| ID | Said in meeting | Summary line |
| --- | --- | --- |
| M1 | Ana: "I'll send the budget Friday." | "Ana to send budget Friday." |
| M2 | Ben: "Someone should call the vendor." | "Ben to call vendor." |
| M3 | Lee: "Can you book the room?" Sam: "Sure." | "Sam to book room." |
| M4 | Raj: "I can probably look at the bug." | "Raj to fix the bug." |
| M5 | Mia: "I'll draft the post." | "Mia to draft post by Monday." (No date was mentioned.) |

> [!question] Repair the entry  
> Write the definition and rules. Label M1 to M5. Which traces would a second reader most likely label differently if given only the name?

> [!check]- Answer & Why  
> **Definition:** A summary line assigns a task to a person when the transcript does not show that person agreeing to *that task*.
>
> **Include:** tasks nobody accepted, and tasks made stronger than what was accepted.  
> **Exclude:** agreement given in reply to a request; added details such as dates on an accepted task (record these as a separate failure).
>
> **Labels:** M1 no, M2 **yes**, M3 no, M4 **yes**, M5 no.
>
> **Likely disputes: M4 and M5.** In M4, one reader sees Raj volunteering, while another sees that "probably look at" is not a promise to fix. In M5, the item is real but the deadline is made up, so the word "invented" pulls a reader toward yes. Excluding it is a choice: a wrong date needs a different check from a task nobody took on. If you chose to include it, your definition must say that added details count.

### Retention Anchors

**Decision triggers**

- "The name makes it obvious" → hand someone the name and a borderline trace.
- You hesitated while labeling → write a rule or boundary example for that case.
- A mismatch with a second reader → change the entry, not just the reader's mind.
- Neither answer is clearly right → look for a specification gap.

**Invariants**

- Every definition points to something visible in the trace.
- Every definition connects to a requirement in the spec, or exposes that one is missing.
- Missing evidence means "can't tell", never a guess.

**Error traps**

- Rules built from keywords instead of meaning.
- Testing the entry only on easy cases.
- Reading a high match count as success when the "yes" cases disagree.
- Treating agreement between readers as proof that the rule is right.
