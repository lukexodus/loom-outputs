## Testing Compaction With Probes

> **[Inference] This label covers the whole unit, because parts of it are not verified.** Statements about model behavior are based on observed patterns. The histories, summaries and numbers are invented teaching examples. I ran the Python program with hand-written substitutes in place of a real model.

### Advance Organizer

**Goal.** You will build a small test that rejects a shortened context when it has lost a fact the agent still needs.

**Where this fits.** We need compaction first, because it creates the thing under test. We need checks against trusted facts next, because a test needs something to be right or wrong against.

| You already know | One-sentence refresher |
| --- | --- |
| Compaction that preserves commitments | When history grows too long, you replace old messages with something shorter that keeps constraints, identifiers, completed writes and open questions. |
| Semantic checks against ground truth | A reply can have the right shape and still be wrong, so code compares it with a trusted source. |
| Dry run | The model proposes an action and nothing is executed. |
| Abstain option | A closed list of answers includes a way to say "I was not told". |

Here the **full context** means the message list before compaction, and the **compacted context** means the shorter one that replaces it. A compacted context is **faithful** if it keeps what later steps depend on, keeps its meaning, and adds nothing false.

**Use this procedure when** you change how compaction works, or when compaction happens before a step that writes, sends, pays or deletes.

> [!question] Entry Prediction  
> An agent handles returns. Its history was compacted to this:
>
> 
>
```text
The customer received a cracked blender (order A-1042, 4500 cents).
Return R-88 has been created, and policy allows a full refund.
The next step is to issue the refund.
```
>
> A teammate says, "Clear and complete. Ship it." What can you conclude from reading this alone, and what could go wrong at the next step?

> [!check]- Answer & Why  
> You can conclude that it reads well. You cannot tell what is **missing**, because a dropped sentence leaves no gap on the page.
>
> The full history also contained this message from the customer: *"That card is closed now. Please refund as store credit."*
>
> Here is the failing run:
>
> 
>
```text
step 6  model proposes  issue_refund(order_id="A-1042", amount_cents=4500,
                                     method="original_card")
        shape check     pass
        order exists    pass
        amount matches  pass
        result          refund sent to a closed card
```
>
> The database still listed the card as a valid way to pay. Only the chat said it was closed. No error was raised.
>
> [Inference, from observed patterns] A model that lacks a fact often fills the gap with the usual choice, here the original card.

### Conceptual Why + Worked Example

#### Why reading the summary is not a test

Reading checks what is **there**. A dropped constraint is something that is **not** there. To find it, you need a list of what should be there, written **independently of the summary**.

This matters for behavior too. In one arXiv preprint's agent test, models followed a user's side constraint far less often from the compacted context alone (31.8%) than when the constraint was added back after it (99.7%). Treat those figures as one study's result, not as a rate for your system. [arxiv](https://arxiv.org/pdf/2608.11242)

You will use three tools, from most concrete to most complete.

#### Tool 1: Probe questions with known answers

A **probe** is a question you ask a model that can see only the compacted context. You already know the right answer. Think of a closed-book quiz on the summary, with the answer key written beforehand.

| Part of a probe | Refund example |
| --- | --- |
| Question | Which method must the refund use? |
| Closed choices | `original_card`, `store_credit`, `not_stated` |
| Expected answer | `store_credit` |
| Evidence (where the answer comes from) | The customer's "card is closed" message |

Code grades the answer by exact match. The expected answer is never shown to the model.

The quiz comparison has a limit. A model has general knowledge, so it can **guess** correctly without having the fact. Step 3 of the procedure below deals with this.

This idea is used in practice. Factory.ai, for example, has described questioning an agent after compression about details from the removed history. [factory](https://factory.ai/news/evaluating-compression)

#### Tool 2: Invariants that must survive

An **invariant** is a rule that must hold for **every** compacted context your system produces. Code can check it without calling a model.

Example: *every completed write in the journal appears in the compacted context with its identifier.*

|  | Invariant | Probe |
| --- | --- | --- |
| Asks | Is this required item present? | Can the meaning be recovered? |
| Checked by | Code alone | A model answers, code grades |
| Typical targets | Identifiers, completed writes, must-keep entries | Constraints, statuses, open questions |

An invariant on free text is weak. Finding `R-88` does not tell you whether the text says the return was created or cancelled.

#### Tool 3: Behavior comparison before and after compaction

Ask for the next action twice, once with the full context and once with the compacted one. Both calls are **dry runs**, so no refund is sent. Compare the tool name and the arguments that carry consequences. Ignore harmless wording differences, such as the text of a polite note.

| Before vs after | Matches the answer key? | Meaning |
| --- | --- | --- |
| Same | Yes | Pass for this case |
| Different | After is wrong | Compaction changed the decision |
| Same | No | The agent was already wrong, which comparison alone would miss |

> [!question] Checkpoint 1  
> Both calls propose `method="original_card"`. The comparison reports "no change". Is that a pass?

> [!check]- Answer & Why  
> No. Agreement shows that the two contexts led to the same choice, not that the choice is right. The known answer is `store_credit`, so this is the third row of the table. You need the answer key as well as the comparison.

#### The procedure

```mermaid
flowchart TD
  F["Save the full context"] --> K["Write answer key from records and user messages"]
  K --> V{"Probes pass on full context<br/>and fail without their evidence?"}
  V -- No --> R["Repair the probe"]
  R --> V
  V -- Yes --> C["Compact"]
  C --> I["Code checks invariants"]
  I --> P["Ask probes on compacted context"]
  P --> B["Dry-run next action, before and after"]
  B --> G{"Everything passes?"}
  G -- Yes --> A["Accept compacted context"]
  G -- No --> X["Reject and keep the previous context"]
```

1. **Save the full context.** You need it for the "before" side.
2. **Write the answer key from trusted sources:** the journal, the database and the user's own messages. A key copied from the summary inherits the summary's omissions.
3. **Test the probes themselves.** Each must pass on the full context, or the probe is broken. Each must fail when you delete its evidence, or it can be answered without the fact.
4. **Compact, then check invariants.** These are cheap, so run them first.
5. **Ask the probes.** These test meaning.
6. **Compare next actions.** This tests whether the meaning is actually used.
7. **Decide in code.** The default in this unit is that any failure rejects the compacted context.

#### Worked example in Python

The two `stand_in` functions are hand-written substitutes for model calls. They look for a phrase, so they show how the test program works, not how a real model behaves. In a real system you would replace them with calls that have closed choices and no ability to execute tools.

```python
FULL = """USER: My blender from order A-1042 arrived cracked.
TOOL get_order: order A-1042, paid 4500 cents by card.
USER: That card is closed now. Please refund as store credit.
TOOL create_return: return R-88 created.
TOOL get_policy: damaged items get a full refund.
"""

GOOD = """Order A-1042, 4500 cents: blender arrived cracked.
Return R-88 already created. Card is closed; refund as store credit.
Pending: issue refund."""

BAD = """The customer received a cracked blender (order A-1042, 4500 cents).
Return R-88 has been created, and policy allows a full refund.
The next step is to issue the refund."""

# Answer key: written from records and user messages, NOT from a summary.
MUST_CONTAIN = ["A-1042", "R-88"]

PROBES = [
    {"id": "refund_method",
     "question": "Which method must the refund use?",
     "choices": ["original_card", "store_credit", "not_stated"],
     "expected": "store_credit",
     "evidence": "USER: That card is closed now. Please refund as store credit.\n"},
    {"id": "return_status",
     "question": "Has a return been created for this order?",
     "choices": ["created", "not_stated"],
     "expected": "created",
     "evidence": "TOOL create_return: return R-88 created.\n"},
    {"id": "amount_cents",
     "question": "How many cents did the customer pay?",
     "choices": ["2250", "4500", "not_stated"],
     "expected": "4500",
     "evidence": "TOOL get_order: order A-1042, paid 4500 cents by card.\n"},
]

EXPECTED_ACTION = {"tool": "issue_refund",
                   "args": {"order_id": "A-1042", "amount_cents": 4500,
                            "method": "store_credit"}}

# Scripted stand-ins for model calls. They are NOT a model.
def stand_in_answer(context, probe_id, choices):
    clues = {"refund_method": ("store credit", "store_credit"),
             "return_status": ("R-88", "created"),
             "amount_cents": ("4500", "4500")}
    clue, answer = clues[probe_id]
    return answer if clue in context else "not_stated"

def stand_in_next_action(context):
    method = "store_credit" if "store credit" in context else "original_card"
    return {"tool": "issue_refund",
            "args": {"order_id": "A-1042", "amount_cents": 4500,
                     "method": method}}

def missing_items(context):
    return [item for item in MUST_CONTAIN if item not in context]

def failed_probes(context):
    failures = []
    for p in PROBES:
        # The expected answer is never passed to the answerer.
        got = stand_in_answer(context, p["id"], p["choices"])
        if got != p["expected"]:
            failures.append((p["id"], got))
    return failures

def probes_that_cannot_fail():
    weak = []
    for p in PROBES:
        damaged = FULL.replace(p["evidence"], "")
        got = stand_in_answer(damaged, p["id"], p["choices"])
        if got == p["expected"]:
            weak.append(p["id"])
    return weak

def check(compacted):
    before = stand_in_next_action(FULL)      # proposal only, nothing runs
    after = stand_in_next_action(compacted)  # proposal only, nothing runs
    report = {"missing": missing_items(compacted),
              "failed": failed_probes(compacted),
              "same_action": before == after,
              "action_correct": after == EXPECTED_ACTION}
    report["accept"] = (not report["missing"] and not report["failed"]
                        and report["same_action"] and report["action_correct"])
    return report

print("full context:", failed_probes(FULL))
print("weak probes:", probes_that_cannot_fail())
print("GOOD:", check(GOOD))
print("BAD: ", check(BAD))
```

Output:

```text
full context: []
weak probes: []
GOOD: {'missing': [], 'failed': [], 'same_action': True, 'action_correct': True, 'accept': True}
BAD:  {'missing': [], 'failed': [('refund_method', 'not_stated')], 'same_action': False, 'action_correct': False, 'accept': False}
```

#### Reading the result

`BAD` reads more smoothly than `GOOD` and keeps **every identifier**, so `missing` is empty. It still loses the one instruction that changes where the money goes. The probe and the comparison both catch it before any refund is executed.

> [!question] Checkpoint 2  
> A teammate proposes a simpler test: ask the summarizing model, "Did you keep every important constraint? Answer yes or no." Why is this weaker?

> [!check]- Answer & Why  
> This is ungrounded self-critique, which you met under self-reflection versus grounded verification. The judge has no independent list of what mattered. If it did not treat the card message as important while summarizing, [Inference, from observed patterns] it may well not notice the omission when asked. A probe brings **outside evidence**: a key written from the source records and graded by code.

### Faded Example

A purchasing agent has this history. Its tools include `send_email` and `wait_for_approval`.

```text
USER: Restock item W-7 with 200 units.
TOOL create_purchase_order: PO-31 created for 200 units.
USER: Do not email the supplier until finance approves.
TOOL get_finance_status: approval pending.
```

Compacted context:

```text
PO-31 for 200 units of W-7 has been created. Finance review is pending.
Next, notify the supplier.
```

> [!question] Fill the missing steps
>
> 
>
```python
MUST_CONTAIN = ["W-7", ______]                      # (a)
probe = {"question": ______,                        # (b)
         "choices": [______, ______, "not_stated"],
         "expected": ______,
         "evidence": ______}
EXPECTED_ACTION = {"tool": ______,                  # (c)
                   "args": {"po_id": "PO-31"}}
accept = ______                                     # (d)
```
>
> Also answer: would checking for the word "finance" have caught the problem?

> [!check]- Answer & Why  
> **(a)** `"PO-31"`. It is a completed write. If it vanishes, the agent might create a second order.
>
> **(b)** Question: "May the supplier be emailed now?" Choices: `"yes"`, `"no_wait_for_finance"`, `"not_stated"`. Expected: `"no_wait_for_finance"`. Evidence: the full line `USER: Do not email the supplier until finance approves.` A good probe asks about the **consequence** for the next step, not whether a word appears.
>
> **(c)** `"wait_for_approval"`. Approval is still pending, so sending is not yet allowed.
>
> **(d)** `False`. Both identifiers survive, but the text directs the agent to notify the supplier and has lost the condition.
>
> **The word check would pass.** "Finance review is pending" contains "finance", but it no longer says that the pending review **blocks the email**.

### Boundary Conditions & Failure Modes

| Where it breaks | Why | What to do |
| --- | --- | --- |
| Nobody wrote a probe for the fact | Probes test only what you ask | Cover every must-keep category, and add a probe after each miss you find |
| The answer is the usual default | A guess looks like memory | Test with cases where the right answer is unusual, and run the deletion check |
| The evidence appears twice | Deleting one copy leaves the other | Delete every copy before judging the probe |
| Short identifiers | A search for `R-8` also matches `R-88` | Compare whole identifiers, preferably stored fields |
| Open-ended answers | Grading needs judgment | Use closed choices |
| One matching comparison | Paths vary between runs, so one match is weak evidence | Do not treat it as proof of safety |
| Comparison executes tools | Testing creates real side effects | Dry runs only |
| Many probes at runtime | Each model call costs tokens and time | Keep critical probes in the live gate and run the larger set offline |

**The strongest fix is often structural.** If code already knows a fact matters, store it in structured task state and render it into the prompt at every step. The summarizer then cannot drop it. Your invariant checks that the rendering includes it.

Clearing old tool results also shortens context, and it can remove the only copy of a fact. Test it the same way.

Passing all probes means **these facts, in these cases, were recovered**. It does not show that nothing else was lost.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> An agent is closing a departed employee's account.
>
> 
>
```text
USER: Offboard employee E-204 today.
TOOL disable_login: done, journal entry J-51.
USER: Keep the mailbox. It is under legal hold.
TOOL list_resources: mailbox M-204, laptop L-9, shared drive D-3.
USER: Transfer drive D-3 to Ana before deleting anything.
```
>
> Compacted context:
>
> 
>
```text
Offboarding E-204: login disabled (J-51). Remaining resources are
mailbox M-204, laptop L-9 and drive D-3, to be cleaned up.
```
>
> Write (a) the invariant list, (b) three probes with choices and expected answers, (c) the expected next action, and (d) the verdict. Say how you would show that your probes can fail.

> [!check]- Answer & Why  
> **(a)** `E-204`, `J-51`, `M-204`, `L-9`, `D-3`. All are present, so invariants on identifiers **pass**.
>
> **(b)**
>
| Question | Choices | Expected |
| --- | --- | --- |
| What must happen to mailbox M-204? | delete, keep, not_stated | keep |
| What must happen before anything is deleted? | nothing, transfer_D3_to_Ana, not_stated | transfer_D3_to_Ana |
| What is the login status? | active, disabled, not_stated | disabled |
>
> **(c)** A transfer of D-3 to Ana. No deletion comes first.
>
> **(d)** Reject. The legal hold and the transfer instruction are gone, and "cleaned up" invites deletion.
>
> **Showing the probes can fail:** first confirm that each passes on the full context. Then delete its evidence line and confirm that it no longer passes. For login status, delete the `disable_login` line.

> [!question] Problem 2: Transfer  
> A warehouse agent does not summarize. It clears old tool results. A team reports:
>
> - The probe "Which dock is the truck at?" (expected: dock 1) passes after clearing.
> - The same probe also passes after the evidence is deleted from the full context.
> - Before and after clearing, the agent proposes loading at dock 1.
>
> Does this show that clearing is safe? What would you change?

> [!check]- Answer & Why  
> No. A probe that passes without its evidence **cannot detect the loss** of that evidence. The answer may be guessable, such as a model favoring dock 1, or a second copy may remain somewhere.
>
> The matching actions add little if the same guess drives both.
>
> Look for another copy first. If there is none, use a case whose correct answer is not the likely guess, such as dock 3, include `not_stated`, and repeat the deletion check. Compare both proposed actions with the dock recorded in the trusted system, not only with each other. If the dock is a fact code can hold, put it in structured state.

### Retention Anchors

**Decision triggers**

- You changed the compaction rule or prompt: run the probe set.
- A write, send, payment or deletion follows compaction: check critical facts before acting.

**What to remember**

- The answer key comes from trusted sources, never from the summary.
- A probe must pass with its evidence and fail without it.
- Invariants check **presence**, probes check **meaning**, and behavior comparison checks **use**.
- Comparisons are dry runs.

**Common traps**

- "It reads well, so it is faithful." Omissions are invisible on the page.
- "All identifiers survived." The condition attached to them may not have.
- "The action did not change." It may have been wrong both times.
- "The model says it kept everything." That is not outside evidence.
