## Anatomy of Context Rot

### Advance Organizer

In the last unit, **Budgeting the Context Window**, you split the window among instructions, tool list, history and results, reserved room for the reply, and set an overflow threshold.

A budget answers "does it fit?" This unit answers a different question: **it fits, so why did the agent still do the wrong thing?**

**Context rot** means a model using its prompt less reliably as the prompt grows longer or fills up with unhelpful material. In Failure Trace 5 (Context-Window Rot), you saw diluted constraints and stale observations. Here you take that failure apart into three parts:

| Part | Plain meaning |
| --- | --- |
| **Dilution by irrelevant text** | The record you need is buried among text that does not help this decision. |
| **Stale facts** | A record was true when written and is false now. |
| **Contradicting records** | Two records give different answers to the same question about the same thing. |

The next unit, **Shrink Results at the Source**, works on stopping bulk from entering in the first place.

> [!question] Entry Prediction  
> An agent reads an order and sees the address **14 Elm St**. It mentions that address twice in its own replies. Later it reads the order again and sees **8 Harbor Ave**, with a newer timestamp. Both are still in the prompt. It now creates a shipping label.
>
> Which do you expect?
>
> - **A.** It always uses 8 Harbor Ave, because that record came later.
> - **B.** It may use either one, and in some runs it uses 14 Elm St.
> - **C.** It detects the conflict and stops with an error.

> [!check]- Answer & Why  
> **B.** Arriving later is a clue the model can use, but no rule forces it to. Nothing deletes the old record, and nothing raises an error when two values disagree. A model often picks the newer value, which is why this bug can pass a few test runs and then appear in real use.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one failing trace

This is a constructed example. The system message says: *"Ship only to the address currently on file."* The customer changes their address while the agent is working.

| Step | What enters the message list | Approx. tokens |
| --- | --- | --- |
| 1 | System message and the request "Ship order A-1042" | 600 |
| 2 | `get_order` result: paid, **14 Elm St**, updated 1 Dec | 200 |
| 3 | Model: "Paid. Will ship to **14 Elm St**." | 40 |
| 4 | `list_stock` result: 180 products | 9,000 |
| 5 | Model: "In stock. Preparing shipment to **14 Elm St**." | 40 |
| 6 | Support message: "Customer says they moved. Please check." | 30 |
| 7 | `get_order` result: paid, **8 Harbor Ave**, updated today 10:42 | 200 |
| 8 | Model calls `create_shipping_label` |  |

The failing call at step 8:

```json
{"tool": "create_shipping_label",
 "arguments": {"order_id": "A-1042", "address": "14 Elm St"}}
```

The tool replies with success. A courier is now booked to the wrong home.

All three parts are present:

- **Dilution:** the stock list is 9,000 of 10,110 tokens, about 89%. The current address record is about 2%.
- **Stale fact:** the step 2 record stopped being true when the customer moved.
- **Contradiction:** steps 2 and 7 answer "where does A-1042 ship?" differently. The old answer appears three times and the new one once.

Notice steps 3 and 5. The model's **own replies** copied the old value forward, so one stale read became three mentions.

<!-- tapestry-visual:start id=ch07.it02.v1 -->
![A cluttered desk with a tall pile of stock lists, three old address slips, one current address slip and an empty shipping label.](Attachments/ch07_it02_v1.png)
*Nothing on the desk is thrown away, so the old address can still end up on the label.*
<!-- tapestry-visual:end id=ch07.it02.v1 -->

**How the picture maps:** the desk is the prompt, the pile is irrelevant text, and the slips are records. **Where it breaks:** a clerk may remember throwing a slip away, or ring the customer. The model receives only the message list on each call, as one long run of tokens.

#### Representational: how the two values meet

```mermaid
flowchart TD
    A["Step 2: get_order<br/>address = 14 Elm St"] --> H["Message list<br/>nothing is overwritten"]
    B["Steps 3 and 5: model repeats<br/>14 Elm St"] --> H
    C["Step 4: stock list<br/>9,000 unrelated tokens"] --> H
    D["Step 7: get_order<br/>address = 8 Harbor Ave"] --> H
    H --> M{"Model writes the<br/>address argument"}
    M -->|"some runs"| OK["Label to 8 Harbor Ave<br/>correct"]
    M -->|"other runs"| BAD["Label to 14 Elm St<br/>valid shape, success reply"]
```

#### Abstract: the invariant

> **A record being in the prompt does not make it current. A newer record does not erase an older one.**

For one tool argument, collect every distinct value in the prompt that could fill it, for the same thing (order A-1042) and the same field (shipping address). Call this set $V$.

$$
|V| \ge 2 \;\Rightarrow\; \text{any value in } V \text{ can end up in the call}
$$

Here $|V|$ means "how many values are in the set". The values need not be equally likely.

#### Worked example: predicting the wrong action

Apply four questions to the trace.

| Question | Answer | Why ask it |
| --- | --- | --- |
| 1. Which argument of the next action depends on a record? | `address` | This is where a wrong record can turn into a side effect. |
| 2. Which values for it are in the prompt? | 14 Elm St, 8 Harbor Ave | These are the candidates the model can copy. |
| 3. Which is true now, according to the database? | 8 Harbor Ave | The database decides what is current. |
| 4. What is the likely wrong action? | The correct tool and order, with 14 Elm St | Only the conflicted argument changes, so everything else looks right. |

The prediction in question 4 is specific. You should **not** mainly expect nonsense or malformed JSON. Expect a tidy, plausible call carrying an old value. It passes the shape check, the existence check (A-1042 is real) and the ownership check (it belongs to this customer). This is a silent failure.

> [!question] Faded Example: the moved meeting  
> Step 2: `get_booking("M-7")` returns **Room 2B**.  
> Step 3: the model writes "The meeting is in Room 2B."  
> Step 4: a search returns 60 unrelated calendar entries.  
> Step 5: `get_booking("M-7")` returns **Room 5A**, updated more recently.  
> Step 6: the agent must call `send_invites(booking_id, room, attendees)`.
>
> The risky argument is `room`. Complete the rest: (a) the candidate values, (b) the likely wrong call, (c) why no error appears.

> [!check]- Answer & Why  
> (a) Room 2B and Room 5A.
>
> (b) `send_invites` with the correct booking `M-7`, the correct attendees and `room: "2B"`.
>
> (c) Room 2B is a real room and a well-formed string, so shape and existence checks pass. Unless code compares it with the booking's **current** room, nothing can object. The 60 entries add dilution, and the step 3 reply adds a second copy of the old value.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

1. **The message list is the only input.** The model has no separate table of "current facts". It works out what is current from the text, on every call.
2. **History usually grows by adding.** Unless your code removes or changes a message, an old result sits there as confidently worded as the day it arrived.
3. **Choosing a value is not a database lookup.** The model produces next-token shares and picks from them. Both addresses can receive a share.
4. **Extra text competes.** A model has a mechanism, called **attention**, that sets how much each earlier token influences the next one. More text means more places for that influence to go. This is a simplified picture, not a formula for accuracy.

Researchers have measured related effects. Chroma's 2025 report found that models do not use their context evenly, and become less reliable as input gets longer. It also separates plain filler from **distractors**, meaning text on the same topic that does not actually answer the question. Your old address is an especially strong look-alike. [trychroma](https://trychroma.com/research/context-rot)

A 2026 study of updated values is also relevant. In open-source models, the authors could often still read the new value from the model's internal numbers while it answered with the old one. In a very small theoretical model, several old values together could draw more attention than the current one. That does not prove the same happens inside every large model. [arxiv](https://arxiv.org/pdf/2609.38866)

#### What may raise the risk

[Inference] These are reasonable warning signs to test in your own system, not fixed laws:

- The old value appears more times than the new one.
- The old value sits in a formal tool result, while the change is a casual remark.
- Neither record carries a time or a source.
- Many look-alike records surround the right one.

#### Why small risks matter

Suppose, for illustration, that a conflicted decision goes wrong in 5 of every 100 runs, and a workflow has 6 such decisions that do not affect each other. The chance of at least one wrong action is:

$$
1 - 0.95^6 \approx 0.26
$$

That is about 1 run in 4.

#### Misconception: "Keeping more history always helps the model"

> [!question] Predict  
> A teammate says: "Keep every message. The model can only do better with more information." In the address trace, what does the step 2 record add at step 8?

> [!check]- Answer & Why  
> For choosing the address, it adds a wrong candidate. It was useful at step 2 and became harmful after the change. The same text can help at one step and hurt at a later one.

**Refute.** More history can add filler, outdated values and conflicts. In Chroma's tests on questions about past conversations, every model did much better with short, focused prompts than with full histories. These were particular tasks and 2025 models, so the size of the effect in your system needs its own measurement. [ultralytics](https://www.ultralytics.com/glossary/context-rot)

**Repair.** Ask **which records this decision needs, and whether they are still true**, instead of "how much can I keep?"

**Boundary condition.** "Delete more" is not the rule either. If you remove the only copy of a constraint, or the only note that a write already happened, you create a different failure. Some old records also stay true: "the order was placed on 1 December" is old but not stale.

#### A defense you can build now

Do not let the model retype a value your code can read for itself. Make the tool narrow: it accepts the order id, and the server reads the address at the moment of acting.

```python
def create_shipping_label(order_id, db, courier):
    order = db.read_order(order_id)        # read now, not from the prompt
    if order is None:
        return {"ok": False, "error": "Unknown order_id. Check the id."}
    if order["status"] != "paid":
        return {"ok": False, "error": "Order is not paid. Do not ship."}
    label = courier.print_label(
        address=order["address"],
        key="label:" + order_id,           # same intent, same key on retry
    )
    return {"ok": True, "label_id": label["id"],
            "address_used": order["address"]}
```

The permission check is left out to keep the example short, and a real server still needs it.

This defense has limits:

- It works only if the address change reached the database. If the change exists only in a chat message, route the case to a validated update or to a human.
- It does not stop the model from choosing the wrong `order_id`.
- The address could still change between the read and the print. The gap is much smaller, not gone.

---

### Contrasting Cases

| Case | What the prompt holds | Likely wrong action | What tells it apart | Sensible response |
| --- | --- | --- | --- | --- |
| **1. Stale plus current** | Old and new address, with times | Ship to the old address | One value replaced the other | Code reads the current value |
| **2. Contradiction, no order in time** | Billing tool says `ana@old.example`, support tool says `ana@new.example`, neither dated | Send the invoice to whichever the model picks | The prompt cannot show which is right | Check the system your rules name as the authority, or end in needs-human |
| **3. Dilution with look-alikes** | A search returns 40 orders, including A-1042 and A-1024 | Label the neighbor, A-1024 | The needed record is correct and unchanged | Check in code that the order matches the request |
| **4. Stale, with no rival** | Only the 14 Elm St read; the database has changed since | Ship to 14 Elm St | There is no visible conflict at all | Read again at the moment of acting |
| **Non-example** | Billing address 3 Oak Rd, shipping address 8 Harbor Ave | None from conflict | Two **different fields**, both true | Name the fields clearly |

Case 4 deserves attention. A stale fact does not need a contradiction to cause harm. The model cannot discover a change that never entered its input.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why does a newer record in the prompt not reliably override an older one?

> [!check]- Answer & Why  
> Both remain in the message list, which is the model's only input. No built-in step overwrites or deletes the old one. The model picks a value through next-token shares, so both can receive a share. Position and timestamps are clues, not enforcement.

> [!question] 2. Discrimination  
> Name the problem in each, or say "none".
>
> 1. A 7,000-token page of unrelated help text sits between the user's spending limit and the purchase step.
> 2. A price was read this morning and changed at noon. The prompt holds only the morning price.
> 3. Two tool results, both current as far as the prompt shows, give different delivery dates for one parcel.
> 4. A record says the account was opened in 2019.

> [!check]- Answer & Why
>
> 1. **Dilution.** The limit is present and correct but buried.
> 2. **Stale fact.** There is no contradiction inside the prompt, so the model has no sign of a problem.
> 3. **Contradicting records.** The same parcel and field have two values. Do not assume either is the old one.
> 4. **None.** An old date about a past event is still true.

> [!question] 3. Novel transfer  
> At 9:00 an agent reads that item K-9 has 3 units left. Its rule is to reorder below 20. At 9:30 a delivery is recorded, and a later read shows 203 units. Both reads are in the prompt. The tool is `create_purchase_order(sku, quantity)`. Predict the wrong action. Would removing a copied argument fix it? What check would you write?

> [!check]- Answer & Why  
> **Wrong action:** the agent places a purchase order for K-9 that is no longer needed. The item code and quantity can be perfectly valid.
>
> **A narrow tool alone is not enough.** Here the stale fact drives **whether to act**, not only what goes into an argument.
>
> **Check:** inside the tool, read the current stock, and reject the order if it is 20 or more. Return a clear error such as "Stock is 203; reorder applies below 20." Also consider orders already placed and not yet delivered, so that you do not order twice.

> [!question] 4. Spiral link: Failure Trace 5  
> An agent broke a "never ship on weekends" instruction late in a long run. How do you tell from the trace whether the instruction was cut off or diluted? What would support your root-cause claim?

> [!check]- Answer & Why  
> Open the recorded input of the model call that made the bad decision. If the instruction is **absent**, it was cut off. If it is **present**, look for conflicting text or heavy filler; dilution is then a candidate, not a proven cause.
>
> For evidence, run that step many times as recorded, then many times with only the unrelated text removed, with the write tool disconnected. A clear drop in violations supports the claim. One run of each does not, because results vary between runs. If your code assembled the faulty prompt, the fix likely belongs to the **orchestrator**, even though the model span shows the first visible bad choice.

---

### Retention Anchors

**Primitives**

- **Dilution:** the needed record is buried in text that does not help.
- **Stale fact:** true then, false now.
- **Contradiction:** same thing, same field, different values.

**Causal edges**

- Append-only history → old and new values sit together → either can enter the call.
- The model repeats a value → more copies of it in history.
- Stale value in a valid call → passes shape checks → success reply → silent wrong side effect.
- Code reads current data at the moment of acting → less dependence on what the prompt remembers.

**Refuted**

- "More history always helps." It can add wrong candidates.
- "The latest record always wins." Later is only a clue.
- "A conflict will raise an error." It does so only if your code checks for it.

**The one question to carry forward:** *For this argument, what different values can the model see, and which one does the database say is true now?*
