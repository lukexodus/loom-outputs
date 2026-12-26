## Chapter 2 Synthesis: Output Contracts: Validate, Repair, Constrain

The chapter in one line: **constrain** what the model can write, **validate** what it did write, **check** it against reality, and **repair** only what another model call can fix.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    D["Decision schema: one variant per legal move, plus a way out"]
    D --> C["Compile supported keywords into a grammar"]
    D --> F["Keep the full schema in your code"]
    C --> M["Token mask: illegal tokens get zero share"]
    M --> G["Model call: generate within an output budget"]
    G --> S{"Why did it stop? Is it a refusal?"}
    S -->|"Truncated"| L["Raise the limit or shrink the task"]
    L -->|"Bounded retry"| G
    S -->|"Refusal"| E["Safe fallback or escalate"]
    S -->|"Finished"| P["Parse strictly"]
    P -->|"Accepted syntax"| V["Validate every full-schema rule"]
    F --> V
    P -->|"Error"| R["Repair: send rejected reply, path, problem"]
    V -->|"Error"| R
    R -->|"Attempts left"| G
    R -->|"Attempts exhausted"| E
    V -->|"Abstain variant"| Q["Ask the user for the missing fact"]
    V -->|"Action variant"| T{"Exists, owned, allowed now?"}
    T -->|"No or cannot verify"| J["Structured rejection and logged reason"]
    T -->|"Yes"| A["Act in one place; the write enforces limits"]
    A -->|"Failure"| U["Outcome unknown: investigate before retrying"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Mask **B:** Validation | You control generation, or the provider supports the rule | Any reply is about to affect code, masked or not | An unenforced rule slips through to a tool |
| **A:** Shape check **B:** Ground-truth check | Asking "Is this the right form?" | Asking "Is this real, yours, and allowed now?" | A well-formed call acts on the wrong record |
| **A:** Repair loop **B:** Ask the user | The model can fix the reply using information it has | A needed fact is missing | Retries turn into confident guessing |
| **A:** Truncation handling **B:** Refusal handling | The output limit cut the reply off: change the limit or task size | The model declined: escalate or use a fallback | You reword a length problem, or pressure a refusal |
| **A:** State table **B:** Stack | No rule refers to itself | Nesting can go to unlimited depth | The generator loses track of which bracket to close |
| **A:** Sent schema **B:** Full schema | Telling the provider what it can enforce | Checking what your program requires | Deleted keywords become deleted rules |
| **A:** Failure at `validate` **B:** Failure at `act` | No tool ran, so repair may be safe | The tool may have run, so check the outcome | A retry repeats a side effect |

### Interleaved Practice Set

> [!question] Problem 1: The generous refund  
> Your provider accepts a schema containing `maximum` but silently ignores it. The model returns `{"action":"refund","order_id":"A17","amount_cents":500000}`. Order A17 exists, belongs to the user, and has 4000 cents refundable.
>
> Which protections passed, which must stop this, and would adding `maximum: 10000` to your own validator be enough?

> [!check]- Answer & Why  
> **Passed:** parsing, the shape rules the provider enforced, the existence check and the ownership check.
>
> **Must stop it:** the business rule `amount_cents <= refundable amount`, read from the order record. Reject before any tool runs.
>
> **Is `maximum: 10000` enough?** No. It catches 500000, but it would allow 9000 on this 4000-cent order. A fixed schema limit and a per-order limit are different rules. The write must also enforce the per-order limit, because the balance can change after your check.

> [!question] Problem 2: Four red log lines  
> For each event, say what should happen next.
>
> - **A.** The reply ends at `{"action":"reply","message":"We will` and the stop reason is the output limit.
> - **B.** The request succeeds, but the content is a plain-text refusal.
> - **C.** A schema-valid cancellation names another customer's order.
> - **D.** The refund service times out after your code calls it.

> [!check]- Answer & Why
>
| Event | Next step | Why |
| --- | --- | --- |
| A | Raise the limit or shorten the task, then retry within a cap | The reply is unfinished; wording was not the cause |
| B | Escalate or use a safe fallback | A refusal is not a formatting error |
| C | Reject, log the reason, and have the model ask the user | Ownership comes from the session; guessing more IDs is unsafe |
| D | Treat the outcome as unknown and check it | The refund may already have happened |
>
> All four are failures, but none should be handled by blindly repeating the same call.

> [!question] Problem 3: Mask the draw  
> The only legal object is `{"priority": ...}`, where the value is `"low"` or `"high"`. No other fields are allowed. The committed text is `{"priority":`.
>
| Candidate token | Model share |
| --- | --- |
| `"urgent"` | 50% |
| `"high"` | 30% |
| `"low"}` | 10% |
| `"low",` | 10% |
>
> 1. Which tokens survive, and what are their new shares?
> 2. The support ticket was blank. What does the new share for `"high"` tell you about the ticket?

> [!check]- Answer & Why
>
> 1. `"high"` and `"low"}` survive. Their total is 40%, so `"high"` becomes 30 ÷ 40 = **75%** and `"low"}` becomes 10 ÷ 40 = **25%**. `"urgent"` is outside the enum. `"low",` starts legally, but its comma would begin a second field, so the whole token is masked.
> 2. **Nothing reliable.** The 75% comes from removing other choices and rescaling. It is not evidence that the ticket is urgent. Add a legal option such as `"unknown"`, and give it a code branch that asks for details.

> [!question] Problem 4: One object to rule them all  
> A teammate proposes this closed schema:
>
> - `action`: enum of `refund`, `cancel`, `reply`
> - `order_id`: optional string
> - `amount_cents`: optional integer
> - `message`: optional string
> - `user_id`: required string
>
> "It has an enum and it is closed, so it is safe." Redesign it.

> [!check]- Answer & Why  
> Use a tagged union, with every field in each variant required and each variant closed:
>
| Variant | Fields besides the tag |
| --- | --- |
| `refund` | `order_id`, `amount_cents` |
| `cancel` | `order_id` |
| `reply` | `message` |
| `cannot_determine` | `question` |
>
> Remove `user_id`, because the session already knows it. The old schema allows a refund with no amount, or a reply carrying an order ID. The new one removes those combinations, but code must still check existence, ownership and business rules.

### Novel Transfer Challenge

> [!question] The midnight irrigation  
> A farm cooperative lets members water their plots by text message. A model turns each message into a valve command.
>
> - The schema has `valve_id` (an enum of all 40 cooperative valves) and `minutes` (an integer).
> - The design limit is 60 minutes. An adapter deleted `maximum` because the provider rejected it, and the validator uses that same trimmed schema.
> - If the valve controller times out, the code sends the error to the model and retries the command, for up to 5 attempts in total.
>
> A member with two north plots texts, "North plot looks dry, water it." By morning, a neighbor's valve has received three separate 240-minute commands.
>
> Identify every design failure and propose the corrected flow.

> [!check]- Answer & Why
>
| What happened | Failed contract | Fix |
| --- | --- | --- |
| The model picked a plot without knowing which one | No way to abstain | Add `ask_member` with a `question` field |
| A neighbor's valve was accepted | Enum membership was treated as ownership | Identify the member from the system's sender record and check valve ownership |
| 240 minutes was accepted | The deleted rule was lost | Keep the full schema separately and post-validate `minutes` |
| The command was sent three times | A failure at `act` entered the repair loop | Treat the outcome as unknown; check the controller before any resend |
>
> **Corrected flow:**
>
> 1. Offer two closed variants: `water` (`valve_id`, `minutes`) and `ask_member` (`question`). Limiting the valve enum to this member's valves also helps.
> 2. Read the stop reason, then parse and validate against the full schema.
> 3. For `water`, check that the valve exists, belongs to the member and may run now. If the check cannot be completed, do not open it.
> 4. Run the command from one place, with the controller enforcing the 60-minute limit and protecting against duplicate commands.
> 5. On a timeout, check the valve's state and history. If they cannot be confirmed, alert a person.
>
> **The key insight:** fixing only the prompt would leave all the permission, limit and retry holes in place. Even with these fixes, the model could choose the member's *other* north plot, so an ambiguous request should be confirmed before watering.
