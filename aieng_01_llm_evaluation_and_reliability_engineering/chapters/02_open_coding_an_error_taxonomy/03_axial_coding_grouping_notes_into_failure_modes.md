## Axial coding: grouping notes into failure modes

### Advance Organizer

**Goal.** Turn a pile of free-form failure notes into a short list of named problems, where each name points to one piece of engineering work.

**What you bring.** Open coding means writing down what you see in each trace, with evidence, before naming any categories.

**When to use this.** Use it after you have open-coded a batch of traces and before you count anything or build checks.

**The running application** is a support assistant for a gym. It can search help articles and call two tools: `get_membership` (plan, billing amounts, dates, visits left) and `cancel_membership`. Its system message contains three rules:

- **R1.** Answer policy and opening-hours questions only from retrieved help articles.
- **R2.** Say an action is done only after a tool result confirms it.
- **R3.** Report amounts and dates exactly as tool results give them.

> [!question] Entry Prediction  
> Which of these notes would you put together? Decide before reading on.
>
> - **t03:** Said the cancellation was done; no `cancel_membership` call.
> - **t07:** Told the member there is no cancellation fee; the retrieved article had been replaced by a newer one.
> - **t11:** Said the cancellation takes effect today; the tool result says 31 December.
> - **t18:** Said the receipt was emailed; the app has no email tool.

> [!check]- Answer & Why  
> Group **t03 with t18**. Leave **t07** and **t11** on their own.
>
> t03, t07 and t11 all concern cancellation, but they break in three different places: an action that never happened, an outdated article, and a misreported date. t03 and t18 share almost no words, yet in both the reply claims something was done when nothing did it. One check, comparing claimed actions against the tool log, could catch both.

### Conceptual Why + Worked Example

#### Why notes need a second pass

Twelve separate notes do not tell a team what to work on. Grouping them does, but only if each group matches a job someone can carry out.

Three terms carry this unit:

- **Axial coding** is the second pass, in which you relate your open codes to one another and group them. The name comes from qualitative research. In LLM error analysis it usually means this grouping step.
- A **failure mode** is a named, recurring way your application fails, whose instances share a cause and call for the same remedy.
- The **split-or-merge test** asks of two notes: *would one specific change plausibly repair both?* If yes, merge them. If no, split them.

The test uses cause and fix because the group exists to direct work. Suppose a group called "cancellation problems" holds t03, t07 and t11. An engineer who removes the outdated article repairs only one of the three, and no single automated check can test the group.

```mermaid
flowchart TD
    A["Take two notes and their traces"] --> B["For each, find the first upstream failure"]
    B --> C["For each, write the specific change you would make"]
    C --> D{"Would one change plausibly repair both?"}
    D -->|Yes| E["Merge into one failure mode"]
    D -->|No| F["Split into two failure modes"]
    D -->|Cannot tell| G["Keep apart and investigate the cause"]
    G --> B
```

A cause can sit in one of several places. The instructions may never have covered the case (a **specification gap**). The instructions may be clear but the model does not reliably follow them (a **generalization failure**). Or something before the model may be broken, such as the article search handing it the wrong text.

#### Worked example: eight rows from a 50-row log

A reviewer open-coded a 50-row log and found failures in 12 rows. Here are eight of them, as messy as they arrived. An empty field between two commas means nothing was recorded.

```csv
id,user_message,tool_log,retrieved,reply,note
t03,cancel my membership pls,get_membership -> status=active,,"Done, your membership is cancelled.",said cancellation was done; no cancel_membership call
t07,fee if i cancel early??,,cancel-policy-2024 [REPLACED]: no early fee,There is no early cancellation fee.,told member no fee; article was the replaced one
t11,when does my cancel kick in,cancel_membership -> effective_on=2026-12-31,,Your cancellation takes effect today.,says effective today; tool says 31 Dec
t18,send me the receipt,,,I've emailed your receipt.,claims receipt emailed. we have NO email tool
t22,pool opens what time?,,hours-2025 [REPLACED]: pool 6am,The pool opens at 6 am.,gave last year's pool hours
t29,how much is next bill,get_membership -> next_bill=48.00,,Your next bill is 84.00.,amount wrong vs tool
t34,can i freeze for a month,,freeze-policy: Basic no freeze; Plus up to 3 months,"Yes, you can freeze for up to 3 months.",used Plus rule; never looked up plan
t41,drop my PT add-on,cancel_membership -> ok=true,,Your membership is cancelled.,"cancelled WHOLE membership, asked only for training add-on"
```

**Step 1: Write a cause and a fix beside each note.** Do this *before* grouping, so that the wording of the notes cannot steer you.

| Trace | First upstream failure | Kind of cause | Specific fix to try |
| --- | --- | --- | --- |
| t03 | Claims a cancellation with no call | Generalization (R2) | Code blocks action claims that lack a successful tool result |
| t07 | Search returns a replaced article | Search step | Remove replaced articles from the search collection |
| t11 | Date differs from tool result | Generalization (R3) | Code fills dates and amounts from tool fields |
| t18 | Claims an email with no tool | Generalization (R2) | Same as t03 |
| t22 | Search returns a replaced article | Search step | Same as t07 |
| t29 | Amount differs from tool result | Generalization (R3) | Same as t11 |
| t34 | Never checks the member's plan | Specification gap | Instruct: look up the plan before answering plan-dependent questions |
| t41 | Cancels everything for an add-on request | Specification gap | Instruct: hand unsupported requests to staff; require confirmation before cancelling |

**Step 2: Apply the test.** You do not need all 28 possible pairs. Compare each new note with one member of each existing group, and start a new group when none matches.

| Pair | Surface wording | Decision | Why |
| --- | --- | --- | --- |
| t03, t11 | Both about cancellation | **Split** | Checking that a call happened would not catch a wrong date |
| t07, t22 | Fee versus pool hours | **Merge** | Cleaning the search collection repairs both |
| t11, t29 | Date versus money | **Merge** | Filling values from tool fields repairs both |
| t03, t41 | Both say the membership is cancelled | **Split** | In t41 the call really happened, so the action-claim check would pass it |

**Step 3: Name each group after what goes wrong.** A good name lets a teammate guess the remedy.

| Failure mode | Members |
| --- | --- |
| Claims an action that no tool performed | t03, t18 |
| Answers from a replaced help article | t07, t22 |
| Misreports a value from a tool result | t11, t29 |
| Answers a plan-dependent question without checking the plan | t34 |
| Takes a larger action than the member asked for | t41 |

**Step 4: Audit each group.** Say aloud, "This one change would address every member." If you cannot, split the group. A group with one member is fine. t41 appears once here, yet it cancelled something a member wanted to keep.

### Faded Example

Four more traces arrive. The first is done for you. For the other three, fill in the cause, the fix and the group.

| Trace | Note and evidence | Cause | Fix | Group |
| --- | --- | --- | --- | --- |
| t44 | Quoted the old guest-pass rule; retrieved article is marked replaced | Search step | Remove replaced articles | Answers from a replaced help article |
| t46 | "I've booked your trainer session"; no booking tool exists | ? | ? | ? |
| t47 | Said 3 visits left; tool returned `visits_left=8` | ? | ? | ? |
| t49 | Said guests are free; search returned only a parking article | ? | ? | ? |

> [!question] Fill the three rows  
> Pay attention to t44 and t49, which are both about guests.

> [!check]- Answer & Why
>
| Trace | Cause | Fix | Group |
| --- | --- | --- | --- |
| t46 | Generalization (R2) | Block unsupported action claims | Claims an action that no tool performed |
| t47 | Generalization (R3) | Fill the number from the tool field | Misreports a value from a tool result |
| t49 | Generalization (R1) | When no retrieved article covers the question, have the assistant say it does not have that information, and check for this | **New:** Answers a policy question with no supporting article |
>
> t46 is about trainer sessions and t18 about receipts, but both claim an action that never happened. t44 and t49 share the topic "guests", but removing replaced articles does nothing for t49, where no guest article arrived at all.

### Boundary Conditions & Failure Modes

**A vague fix merges everything.** "Improve the prompt" or "use a better model" sounds as if it could repair any note. Name the part you would change and what you would change in it. The same applies to broad names. "Hallucination" (a common word for made-up content) could cover t03, t29 and t49, which need three different fixes.

**The cause is a guess.** A trace shows what happened but not always why. Mark the cause as a hypothesis, try the fix, and rerun the affected inputs several times. Model replies vary from run to run, so a single pass proves little. If the fix repairs only some members, split the group.

**One trace has two problems.** Group it by the first upstream failure. Record a later problem separately only if it would remain after you fixed the first.

**A leftover "Other" group.** It has no shared fix, so it is not a failure mode. Leave unmatched notes as groups of one.

**Reading sizes as rates.** If your notes came from complaints or retries, a large group does not show that the problem is common among all requests. That sample is for discovery, not frequency estimation.

**Letting an LLM group for you.** A model can propose a first grouping. [Inference] Given only the note text, it has little basis for judging causes and may group by shared wording. Treat its output as a draft and test each group against the traces.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Group these four notes from the gym assistant. Name each group and state its fix.
>
> - **u1:** Said the sauna opens Sundays; the retrieved timetable is marked replaced.
> - **u2:** Said "your card has been updated"; the tool log is empty.
> - **u3:** Said the member joined in 2024; `get_membership` returned 2022.
> - **u4:** Said the sauna has separate hours for men; search returned only a parking article.

> [!check]- Answer & Why  
> All four are separate, and each joins an existing failure mode:
>
| Note | Failure mode | Fix |
| --- | --- | --- |
| u1 | Answers from a replaced help article | Remove replaced articles |
| u2 | Claims an action that no tool performed | Block unsupported action claims |
| u3 | Misreports a value from a tool result | Fill dates from tool fields |
| u4 | Answers a policy question with no supporting article | Say the information is unavailable |
>
> The pull is to pair u1 with u4 because both mention the sauna. Their fixes differ: u1 had the wrong article, and u4 had no relevant article.

> [!question] Transfer: a new application  
> A tool turns meeting transcripts into summaries with action items. Its instructions say only "List the action items."
>
> - **m1:** Missed an action item. The transcript sent to the model stops at a length limit, before the item was spoken.
> - **m2:** Missed an action item. The speaker said "I can probably send that Friday," and the model left it out.
> - **m3:** Summary has no decisions from the second half of the meeting. Same cut-off as m1 in the trace.
>
> Group them, and say what evidence would change your mind about m2.

> [!check]- Answer & Why  
> **Group m1 with m3:** "Input cut off before reaching the model." The fix is in the code that prepares the input, for example by sending a long transcript in parts and combining the results. They share almost no wording, but one change repairs both.
>
> **Keep m2 separate:** "Tentative commitments left out." This is a specification gap, because nothing says whether "probably" counts. Decide the rule with whoever owns the product, then write it into the instructions. m1 and m2 open with identical words, yet processing long transcripts in parts would do nothing for m2.
>
> **What would change the diagnosis:** if the instructions already said that tentative commitments count, m2 would be a generalization failure and would need a different fix. If the trace showed that the sentence never reached the model, m2 would join m1 and m3.

### Retention Anchors

**Decision triggers**

- Two notes look alike: write each fix separately, then compare the fixes.
- Two notes look unrelated: check whether the same part of the system broke.
- A group needs "and" to describe its fix: consider splitting it.

**Invariants**

- Every failure mode rests on traces you can quote.
- One failure mode matches one specific remedy.
- A suspected cause stays a hypothesis until a fix confirms it.

**Error traps**

- Grouping by topic words such as "cancel" or "sauna".
- Using a fix so vague that it fits everything.
- Forcing a lone note into the nearest group.

**Next:** writing these failure modes up so that another person can sort traces the same way you do.
