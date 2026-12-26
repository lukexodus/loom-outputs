## Chapter 4 Synthesis: Tool Contracts Under Side Effects

The chapter follows one question: **when a tool changes something in the world, how do you make sure it changes the right thing, the intended number of times, and that you know what happened?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    C["Tool contract: closed schemas, declared effect, preconditions"] --> W{"Does it change state?"}
    W -- "No" --> E["Return result or error record"]
    W -- "Yes" --> H{"Can your own system undo it?"}
    H -- "No" --> P["Preview, approve, commit"]
    H -- "Yes" --> K["Journal intent with stable key or reference"]
    P --> K
    K --> G["Database constraint lets only one worker claim the intent"]
    G --> S["Send with a timeout"]
    S --> O{"What do you know?"}
    O -- "Success" --> N["Record outcome, run next step"]
    O -- "Definite failure" --> F{"Error class?"}
    O -- "No clear answer" --> U["Unknown"]
    F -- "Transient and safe to repeat" --> R["Back off within cap, budget and deadline"]
    R --> S
    F -- "Caller-fixable" --> M["Send actionable message"]
    M --> C
    F -- "Otherwise, or limits spent" --> X["Compensate newest first, or escalate"]
    U -- "Repeat guaranteed safe and allowed" --> R
    U -- "Otherwise, read" --> V{"Evidence?"}
    V -- "It happened" --> N
    V -- "It did not and cannot" --> F
    V -- "None within limits" --> Z["Fail closed and escalate"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Precondition check in code **B:** Database constraint | You want to reject a bad call early with a clear message | A rule must hold even when workers act at the same time | Two workers both pass the check and both write |
| **A:** Transaction **B:** Unique constraint or conditional update | Several writes must all happen or none | Only one worker may win, or a limit must not be crossed | An all-or-nothing block still allows duplicates |
| **A:** Idempotency key **B:** Approval | The same intent may arrive more than once | A person must authorize this exact action | A duplicate runs, or an unwanted action runs exactly once |
| **A:** Definite failure **B:** Unknown outcome | You have evidence the write did not and will not happen | The reply was lost, late or unclear | Retrying or compensating a write that succeeded |
| **A:** Transient **B:** Caller-fixable | Waiting alone may fix it | The call must change, without changing the user's intent | Useless retries, or the model quietly changes the request |
| **A:** Attempt cap **B:** Retry budget | Limiting tries for one operation | Limiting total retry traffic across operations | Each request looks reasonable while the system is flooded |
| **A:** Timeout **B:** Deadline | Limiting how long you wait for one call | Limiting the whole operation, including waits | Every call is bounded but the task runs far too long |
| **A:** Rollback **B:** Compensation | Changes are still uncommitted in your database | A completed step needs a second, opposing action | You assume an external effect disappeared |
| **A:** Resume **B:** Compensate | The run can still safely go forward | A step definitely failed and the run is turning back | A half-reversed run goes forward again |

### Interleaved Practice Set

> [!question] 1. The generous retry  
> A tool `add_store_credit(user_id, order_id, amount)` adds credit in your own database. When a call times out, the wrapper retries with a freshly generated random key.
>
> Name the problems and repair the design.

> [!check]- Answer & Why
>
> - **Identity comes from the model.** Remove `user_id`, read the user from the session, and check that the order belongs to that user.
> - **The key protects nothing.** Create one key for this credit request, store it before the first attempt, and reuse it on every attempt.
> - **The key needs enforcement.** Put a unique constraint on it. A repeat returns the original result, and the same key with different arguments is an error.
> - **Do not build the key from `order_id` and `amount` alone.** Two separate credits of the same amount on one order may both be legitimate.
> - **Limits need code.** If only a certain total may be credited per order, enforce it during the write.
> - **Retries need bounds.** Once the tool is declared safe, use backoff with an attempt cap, a retry budget and a deadline.

> [!question] 2. The last ticket  
> Two parallel branches call `reserve_ticket`. Each reads `remaining = 1`, then inserts a reservation and subtracts 1. Each call has its own idempotency key.
>
> How do you prevent overselling, and what should the losing branch receive?

> [!check]- Answer & Why  
> Different keys mean these are two intents, so deduplication does not stop either one. You need a limit enforced during the write.
>
> In **one transaction**:
>
> 1. Claim the key by inserting it under a unique constraint. If it already exists, check that the arguments match and return the stored result.
> 2. Subtract with a condition, such as `UPDATE event SET remaining = remaining - 1 WHERE id = ? AND remaining >= 1`.
> 3. If no row changed, roll back. Otherwise insert the reservation, store the result and commit.
>
> Claiming the key first matters. A repeat of the winning call must get its original success, not "sold out."
>
> The loser gets the standard error record, classed as **permanent** for this request: waiting is not a fix the tool can promise, and switching to another event would break the user's intent. The message should say the event is sold out and that the user needs to decide what to do next.

> [!question] 3. Restart triage  
> A worker restarts and finds three unfinished runs. What happens to each?
>
> - **Run A:** an intent with no outcome. The tool is declared safe to repeat, and no one-time approval is involved.
> - **Run B:** steps 1 and 2 succeeded. Step 3 was definitely refused as "card declined."
> - **Run C:** an intent with no outcome. Repeating is not safe, but the receiver can be queried by your reference.

> [!check]- Answer & Why
>
> - **Run A: resume.** Send again with the key and arguments **read from the journal**, within the existing retry limits. A restart does not reset the count.
> - **Run B: turn back.** A declined card is not fixed by waiting, and the tool must not choose another card for the user. Compensate step 2, then step 1, journaling and keying each compensation. Escalate any step that cannot be compensated.
> - **Run C: read first.** If it happened, record success and continue. If there is proof it did not happen and cannot still land, handle it as a definite failure. If neither is established within the limits, halt dependent steps and escalate.
>
> An empty result in Run C is not automatically proof of absence.

> [!question] 4. "Yes, delete them"  
> The model writes "I will delete 37 inactive accounts." The user clicks yes and code sets `approved = True`. The commit runs `delete_accounts(filter)`, which now matches 52 accounts. It times out, and the agent sends it again.
>
> Find the failures.

> [!check]- Answer & Why
>
> - **The preview was the model's summary.** Show the stored arguments.
> - **The target could change.** Store the exact account IDs in the proposal instead of looking the filter up again.
> - **The approval was attached to nothing.** Bind it to a fingerprint of those arguments, allow one use, and let only the user's action create it.
> - **The unclear commit was resent.** Read the account states first. Do not reuse the approval.
>
> Also recheck preconditions at commit. If one of the 37 accounts has become active, refuse and make a new proposal. A `filter` input may also be too broad for the tool contract.

### Novel Transfer Challenge

> [!question] The greenhouse dosing agent  
> An agent feeds plants using one tool, `send_command(url, body)`. A feeding has three steps:
>
> 1. Close the tank's drain valve.
> 2. Dispense 200 ml of nutrient concentrate.
> 3. Run the mixer.
>
> The pump does not deduplicate commands, but it stores a `tag` you supply. Its log can lag by 60 seconds, and a received command may wait in a queue. The agent loop, the tool wrapper and the network library each make up to 3 attempts. Two scheduler workers sometimes start the same feeding.
>
> The dispense command times out.
>
> **(a)** In the worst case, how much concentrate could be dispensed?  
> **(b)** What should happen right now?  
> **(c)** How would you redesign the system?

> [!check]- Answer & Why  
> **(a)** The layers multiply: $3 \times 3 \times 3 = 27$ attempts. If every one runs, that is $27 \times 200 = 5400$ ml instead of 200 ml.
>
> **(b)** The outcome is **unknown**.
>
> - Do not resend, because the pump does not treat two commands as one.
> - Query the log using the journaled tag, allowing for the lag and staying within a deadline.
> - If the log shows completion, record success and run the mixer.
> - If there is still no evidence, do not treat that as failure: the command may be queued. Halt the mixer step, do not reopen the drain, and urgently alert a grower with the tank, volume, tag and time.
>
> **(c)**
>
> - **Contract:** replace `send_command` with task tools such as `dose_tank(feeding_id)`. Code looks up the tank and approved volume, declares the effect and checks preconditions.
> - **One claim per feeding:** a unique constraint on the feeding and step lets only one worker record the intent and send. Commit that intent before calling the pump.
> - **Approval:** concentrate cannot be taken back out, so propose the exact tank, product and volume, then require a one-use approval.
> - **Retries:** turn off automatic resends for dispensing in all three layers. An unclear result goes to the log check.
> - **Errors:** an empty reservoir reported as a definite refusal is permanent for this run. Hand off, and reopen the drain only as a journaled compensation if that is safe for the tank.
> - **After a successful dose:** if the mixer fails for good, there is no true compensation for the dose. Escalate.
>
> The tag helps you **find** an earlier command. It does not make sending it again safe.
