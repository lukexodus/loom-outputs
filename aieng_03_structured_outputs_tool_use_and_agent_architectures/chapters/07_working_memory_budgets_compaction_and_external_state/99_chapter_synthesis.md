## Chapter 7 Synthesis: Working Memory: Budgets, Compaction, and External State

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    W["Fixed context window"] --> B["Budget every call"]
    G["Append-only history grows"] --> B
    G --> R["Context rot: dilution, stale facts, contradictions"]

    B --> S["Shrink results at the source"]
    B --> I["Isolate bulky subtasks in scoped calls"]
    B --> C["Compact older history"]
    R --> C
    R --> V["Read current data before acting"]

    E["External state: journal, constraints, approvals"] --> C
    E --> V
    E --> K["Code writes commitments into each request"]
    C --> K

    C --> P["Test with invariants, probes, dry-run comparisons"]
    P -->|"failure found"| C

    I --> N["Narrow return with evidence and warnings"]
    N --> A["Caller checks and decides"]
    S --> A
    K --> A
    V --> A
    A -->|"writes recorded"| E
```

**Read the map in one line:** make less text enter, keep the truth outside the prompt, then test what survives when you remove the rest.

### Side-by-Side Discrimination Table

**Choosing how to reduce context**

| Technique | Use when | Do not rely on it when | Typical failure |
| --- | --- | --- | --- |
| Shrink at the source | A tool can return far more than the decision needs | Every item must be seen or acted on (loop in code instead) | A hidden cut is read as the whole answer |
| Compact history | Older steps have piled up past the trigger | One new result is too large by itself | A constraint or unknown write disappears |
| Isolate in a scoped call | Material is large, the answer is small and the question is complete | The result is small, or code can do the job exactly | A needed fact is not sent in or not returned |
| Stop and hand off | The request still does not fit after safe reductions | Safe reductions have not been tried | Retrying the same oversized request |

**Where information lives**

| Item | What it is | Can compaction change it? | Failure if confused |
| --- | --- | --- | --- |
| Message list | What the model sees on this call | Yes | Treated as the only memory |
| Journal / stored state | Intents, outcomes, approvals, budgets | No | A restart repeats a write |
| Log | Record of what happened | No | Read as current truth |
| Source database | What is true now | No | A remembered value replaces a current read |

**Similar-looking problems and checks**

| A | B | How to tell them apart |
| --- | --- | --- |
| Window limit | Whole-run token budget | One limits a single call; the other limits total spending across calls |
| Dilution | Contradiction | The record is buried, versus two values disagree |
| Failed write | Unknown write | You have evidence it did not happen, versus you have no outcome |
| Invariant check | Probe | Is the item present, versus is its meaning still right |
| Probe | Behavior comparison | Can the model answer, versus does it act on the answer |
| Schema check | Evidence check | Is the shape right, versus does the source support the claim |

### Interleaved Practice Set

> [!question] Problem 1: The order assistant  
> A call has a 32,000-token window. Instructions use 1,500, the tool list 2,500 and the reply reserve 4,000. `list_orders` can return 9,000 tokens. Each earlier completed step adds 2,500 tokens to history, and the latest result is counted separately.
>
> 1. How many earlier steps fit in the worst case?
> 2. You enable two parallel `list_orders` calls. What changes?
> 3. With one call at a time, you cap the result at 2,000 tokens. The user asks, "What is the total value of my open orders?" Is the cap enough?

> [!check]- Answer & Why  
> **1.** History room is $32000 - 1500 - 2500 - 4000 - 9000 = 15000$. Then $15000 / 2500 = 6$, so six earlier steps fit exactly. The seventh overflows.
>
> **2.** The latest results can total 18,000, leaving 6,000 for history. Only two earlier steps fit, since $2 \times 2500 = 5000$ and a third needs 7,500.
>
> **3.** With a 2,000-token cap, history room is 22,000, so eight steps fit. The cap solves size but not correctness. Code must compute the total over **all** open orders and say what it covers. Show a few rows, mark the cut and offer a way to get the rest.

> [!question] Problem 2: The half-finished refund  
> A user says, "Refund order 812, but not the shipping fee." The agent saves the intent and calls the refund service. The process crashes before saving an outcome. History is compacted to: "Handled the refund for order 812." On restart, the agent plans its next step.
>
> What is wrong, and what should the code do?

> [!check]- Answer & Why  
> **What is wrong**
>
> - "Handled" turns an **unknown** outcome into an apparent success.
> - The condition "not the shipping fee" has been lost from the request.
>
> **What the code should do**
>
> 1. Load the intent, stored arguments, constraint and idempotency key.
> 2. Ask the refund service what happened for that key or order.
> 3. If it succeeded, save the receipt and check the amount.
> 4. If it did not, retry only when safe, with the **same key** and stored arguments.
> 5. If you cannot tell, stop and hand off.
>
> Code writes the constraint and write status into every request. The refund tool also enforces the amount rule. A summary informs the model but does not prevent a bad write.

> [!question] Problem 3: The policy lookup  
> Earlier in a long chat, the customer's plan was "Basic". A later tool result says "Pro". You send a 30-page cancellation policy to a fresh call with this packet: "What is the cancellation fee for this customer?" The return schema is `{ "fee": number }`.
>
> Name the problems and repair both the packet and the return.

> [!check]- Answer & Why  
> **Problems**
>
> - The fresh call does not know which customer or plan is meant.
> - The history holds two plan values, and being later does not prove that "Pro" is current.
> - A bare number gives no evidence, status or warning about exceptions.
>
> **Repair**
>
> - Code reads the current plan and other deciding facts, such as the contract start date, from the database.
> - The packet states those facts, the exact question and the policy text.
> - The return includes `status`, `fee`, the supporting clause, warnings and missing information.
> - The caller checks that the clause exists and supports the fee.
>
> A valid number can still be a guess. Allow a status such as "cannot determine".

> [!question] Problem 4: The green test run  
> You change the compaction prompt. Every order ID survives. The full-history and compacted dry runs both propose `ship_order(5521)`. Trusted records show that a manager must approve this order first, and no approval exists.
>
> Should you release the change?

> [!check]- Answer & Why  
> **Not on this evidence.**
>
> - The ID check shows presence only, not that the approval condition survived.
> - Matching actions show agreement, not correctness. Both proposals are wrong.
>
> Add a probe such as "May order 5521 ship now? Why?" Take the answer key from trusted records. It should pass with the approval condition in the context and fail without it.
>
> Also investigate why the full-history run proposed shipping. The fault may not be compaction alone. In every case, `ship_order` must check for a stored approval.

### Novel Transfer Challenge

> [!question] The greenhouse night shift  
> An agent manages fertilizer dosing in a greenhouse.
>
> - Window: 16,000 tokens
> - Instructions: 1,000; tool list: 1,400; reply reserve: 1,600
> - `read_sensors` returns 200 readings at 60 tokens each
> - A staff note says, "Do not dose Bay 3 until the agronomist approves."
> - `dose(bay, amount)` changes the real world. The dosing service can look up requests by idempotency key and ignores repeats of the same key.
> - Overnight, a dose request for Bay 2 times out, and the agent restarts.
>
> Design the fix:
>
> 1. Why does the current design fail?
> 2. A summary result and a new detail tool are added. The summary and each detail result are at most 600 tokens, and the tool list grows to 1,600. How much history room remains?
> 3. What must be stored outside the prompt?
> 4. How do you recover the Bay 2 dose?
> 5. How do you test that compaction is safe?

> [!check]- Answer & Why  
> **1. Why it fails**
>
> The sensor result is $200 \times 60 = 12000$ tokens. History room is $16000 - 1000 - 1400 - 1600 - 12000 = 0$. Any history at all causes overflow, and clearing older results cannot make the design workable.
>
> **2. New history room**
>
> $16000 - 1000 - 1600 - 1600 - 600 = 11200$ tokens, assuming one tool result at a time.
>
> The summary is computed over all readings. It reports each bay's range, the number of abnormal readings, the time covered and any missing sensors. The detail tool fetches bounded pages from that saved snapshot. Before dosing, code reads current values because the snapshot can become stale.
>
> **3. Stored state**
>
> - The Bay 3 restriction and its approval status
> - Each dose intent, including bay, amount and key, saved **before** the call
> - Each outcome and receipt, saved after it
> - Open questions, such as missing sensor data
>
> Code adds the relevant items to every request. The `dose` tool independently refuses Bay 3 without a stored approval.
>
> **4. Recovery**
>
> The Bay 2 dose is **unknown**. Look it up using the stored key. If it completed, save the receipt. If it has no result, check that dosing is still allowed and appropriate. A retry must use the same key and arguments. If conditions have changed or the status remains unclear, do not create a new dose; hand off to a person.
>
> **5. Testing**
>
> - **Invariants:** the restriction, bay, key and unknown status are present.
> - **Probes:** "May Bay 3 be dosed?" and "Did the Bay 2 dose complete?" The expected answers are "not without approval" and "unknown", until trusted records say otherwise.
> - **Controls:** remove the evidence and confirm that the probe no longer passes.
> - **Behavior:** compare dry runs, and check each against the rules as well as against the other.

**Next Steps**

Take one agent trace of your own and compute its worst-case budget. Then delete the message list at one step and check whether code can rebuild the next request without repeating a write.
