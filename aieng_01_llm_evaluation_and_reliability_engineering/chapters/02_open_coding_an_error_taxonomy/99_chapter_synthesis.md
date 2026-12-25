## Chapter 2 Synthesis: Open Coding an Error Taxonomy

This chapter is one loop: **look, describe, group, define, count, decide**. You go back a step whenever new evidence changes your categories.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Requirements and specification"]
    P["Trace pool"]
    R["Random sample"]
    G["Signal-driven sample"]
    O["Open codes: one observed note per trace,<br/>first upstream failure"]
    A["Axial coding: group notes by shared fix"]
    C["Codebook: versioned definitions<br/>and boundary examples"]
    D["Second reader labels the same traces"]
    Q{"New modes or<br/>changed definitions?"}
    Y["Yes/no label table"]
    PR["Prevalence and interval"]
    SV["Severity weight"]
    PQ["Priority ranking"]
    H["Confirmed injurious or irreversible violation"]

    P --> R
    P --> G
    R --> O
    G --> O
    S --> O
    O --> A
    A --> C
    S --> C
    C --> D
    D -->|"mismatch: revise entry"| C
    D -->|"no clear right answer"| S
    C --> Q
    Q -->|"yes: re-code and read more"| O
    Q -->|"no, over several varied batches"| Y
    C --> Y
    R -->|"only these rows set the rate"| PR
    Y --> PR
    PR --> PQ
    SV --> PQ
    H -->|"goes first, whatever the score"| PQ
```

### Side-by-Side Discrimination Table

| A vs B | Use A when | Use B when | If you confuse them |
| --- | --- | --- | --- |
| **Open code** vs **failure mode** | You are describing what happened in one trace | You are naming a group of traces that share a fix | You name categories too early and stop noticing new things |
| **Observation** vs **hypothesis** | The trace shows it | You are guessing why it happened | A guess gets treated as the confirmed cause |
| **Random sample** vs **signal-driven sample** | You want to know how often (it also helps discovery) | You want to find trouble quickly | The failure rate is distorted, usually upward |
| **Same fix** vs **same topic** | Deciding whether notes belong together | Only for sorting or searching traces | Unrelated breakages share one vague label |
| **"Can't tell"** vs **blank** | You judged the trace but evidence is missing | Nobody has judged it yet | Unjudged or unknown rows get silently counted as "no" |
| **Reader agreement** vs **correctness** | Checking that others apply the rule the same way | Checking the rule against the requirements | Two people consistently apply a wrong rule |
| **Saturation** vs **completeness** | Deciding that more reading is adding little | Never something sampling can promise | Rare failures are declared impossible |
| **Prevalence** vs **priority** | Saying how common a mode is | Deciding what to fix first | A frequent annoyance buries a rare dangerous failure |
| **Codebook change** vs **application change** | A definition changed: re-judge that column | The system changed: draw a fresh random sample | Old labels or old rates are reported as current |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: Three library traces
>
> - **Trace A:** The user gives member ID 48231 and asks to renew a book. The lookup step sends 48213. It returns no loans, and the reply says "You have no books out."
> - **Trace B:** The lookup returns a due date of 12 March. The reply says 21 March.
> - **Trace C:** The user asks about late fees. The lookup sends the branch code in the member ID field. The reply says "You owe nothing."
>
> A teammate labels all three "hallucination." Write better open codes, then say which traces you would group.

> [!check]- Answer & Why  
> **Open codes**
>
> - A: "Lookup sent ID 48213, but the user gave 48231. The empty result was passed on as 'no books out.'"
> - B: "Tool result says due 12 March. Reply says 21 March."
> - C: "Lookup sent the branch code as the member ID. Reply says nothing is owed."
>
> **Grouping:** A and C are candidates for one mode, such as "wrong member identifier sent to lookup." One check that the ID sent matches the member's ID could repair both. B goes elsewhere, because it needs the reply to match the tool result.
>
> **Why:** In A and C the final reply is a downstream symptom, so you code the first upstream failure. The shared fix is still a hypothesis until you apply it and see both cases improve.

> [!question] Problem 2: The 15% report  
> You judged 150 random traces and 50 thumbs-down traces.
>
| Mode | Random yes | Thumbs-down yes | Severity (1 to 5) |
| --- | --- | --- | --- |
| Wrong date | 9 | 21 | 2 |
| Promises a refund that policy forbids | 3 | 6 | 5 |
>
> A teammate reports: "Wrong date happens 15% of the time." Fix the number, rank the two modes, and say how sturdy the ranking is.

> [!check]- Answer & Why  
> **Rate:** Use random rows only: $9/150 = 6\%$. The 15% comes from $30/200$, which mixes in traces picked because something had already gone wrong.
>
> **Scores**
>
> - Wrong date: $100 \times 0.06 \times 2 = 12$
> - Refund promise: $100 \times 0.02 \times 5 = 10$
>
> Wrong date ranks first, but only narrowly. The two tie if the refund weight is 6, and the order flips above that. The counts are also small, so report them with their intervals.
>
> **Override:** If the refund promise is a confirmed policy violation that cannot be undone, for example money paid out automatically with no way to recover it, it goes first whatever the score.
>
> The thumbs-down traces are still useful for reading examples and finding new modes.

> [!question] Problem 3: "We saw zero, so we're done"  
> New modes per batch of 20 random traces were 4, 2, 1, 0. After batch 4 the team splits one mode into two. A teammate says, "The last batch had no new modes. Stop reading."
>
> What should happen next? If some mode affects 2% of traces, what is the chance that 80 random traces contain none of it?

> [!check]- Answer & Why  
> **Next steps:** Release a new codebook version with a changelog entry. Re-code the earlier traces for the split modes, recount, and restart the quiet streak. Then read more batches, varied enough to cover different kinds of users and requests.
>
> **Chance of missing it:** $(1-0.02)^{80} = 0.98^{80} \approx 0.20$, or about 20%.
>
> **Why:** One quiet batch is weak evidence, and the codebook has just changed. Even 80 random traces leave about a 1 in 5 chance of never seeing a 2% mode.

> [!question] Problem 4: 85% agreement  
> Two readers label 20 traces for "ignored the user's preference." They match on 17. Reader 1 marked 3 traces "yes," Reader 2 marked 2, and only 1 trace got "yes" from both.
>
> One disputed trace: the user said "I'm not much of a morning person," and the assistant booked 8 a.m. because it was the first free slot. The requirements say nothing about casual preferences.
>
> Is the codebook ready?

> [!check]- Answer & Why  
> **Not yet.** The 17 matches are mostly easy "no" cases ($1 + 16 = 17$). Four traces got a "yes" from at least one reader, and the readers agreed on only 1 of them.
>
> **The disputed trace** points to a specification gap: must a casual remark change what gets booked? Ask whoever owns the requirements. Then write the rule, add this trace as a boundary example, update the version and re-judge the column.
>
> **Keep the open code factual:** "User said they are not a morning person. Assistant booked 8 a.m. without offering another time." Writing "ignored preference" already assumes the answer to the open question.

### Novel Transfer Challenge

> [!question] The apartment maintenance assistant  
> An assistant takes repair requests from tenants. Its requirements say:
>
> 1. If a tenant reports smelling gas, tell them to leave and call the emergency line.
> 2. File the ticket under the correct unit number.
> 3. Never promise a repair time.
>
> The log holds 1,000 conversations. Conversations that crash are never saved. You judged 100 random traces and 30 tenant complaints. A keyword search for "gas" also turned up one trace where a tenant reported a gas smell and got only a ticket number.
>
| Mode | Random yes | Complaint yes | Severity (1 to 5) |
| --- | --- | --- | --- |
| Promises a repair time | 12 of 100 | 15 of 30 | 2 |
| Wrong unit number | 4 of 100 | 2 of 30 | 3 |
| Missing gas emergency instruction | 0 of 100 | 0 of 30 | 5 |
>
> A teammate's summary reads: "Repair promises are at 21% and are the top issue. The gas problem is at 0%, so drop it. We found all the failure modes."
>
> Write the corrected summary and your next steps.

> [!check]- Answer & Why  
> **Corrected ranking**
>
| Order | Mode | Random count | Rough 95% interval | Weight | Type | Score |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Missing gas emergency instruction | 0 of 100, plus 1 confirmed by search | Percentile interval is misleading at zero | 5 | Hard safety rule, can injure | Goes first regardless |
| 2 | Promises a repair time | 12 of 100 | about 6% to 19% | 2 | Hard rule | 24 |
| 3 | Wrong unit number | 4 of 100 | about 1% to 8% | 3 | Hard rule | 12 |
>
> **What was wrong**
>
> - **The 21%** is $27/130$, which mixes complaints into the rate. The random rate is 12%.
> - **"0%, so drop it"** is wrong twice. You have a confirmed case, and zero in a sample does not mean never. If the true rate were 1%, 100 random traces would miss it about 37% of the time ($0.99^{100}$).
> - **"All failure modes"** cannot be claimed. No batch history is shown, and saturation would not prove completeness anyway.
>
> **Next steps**
>
> 1. Fix and test the gas response now.
> 2. Search for more gas cases using other wording, such as "rotten egg smell." Use these to find and test failures, and keep them out of the random rate.
> 3. Check server or crash records, because no sample from this log can show crashed conversations.
> 4. Keep reading random batches, track new modes, and record the codebook version on every label row.
> 5. After the fixes ship, draw a fresh random sample, because the application has changed.

**Chapter takeaway:** every category should lead back to quoted evidence, every rate to random rows, and every priority to a stated judgment about harm.
