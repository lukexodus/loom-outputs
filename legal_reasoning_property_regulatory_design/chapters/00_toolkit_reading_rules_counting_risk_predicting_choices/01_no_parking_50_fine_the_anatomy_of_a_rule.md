## 'No Parking, $50 Fine': The Anatomy of a Rule

### Advance Organizer

This is the first tool in your Toolkit chapter. It solves a common problem: **a sentence can sound firm and still leave out something you need.** Signs, house rules and leases (rental contracts) can all do this.

You already read carefully, noticing that "you *may* pay today" and "you *must* pay today" say different things. Now you will split a rule into three parts and spot any part that isn't there. The next unit, *A Refund 'If Damaged and Unused'*, looks more closely at rules with trickier wording.

> [!question] Entry Prediction  
> A sign on a gate says **"VISITORS MUST NOT BLOCK THIS GATE."** A visitor's van blocks it for an hour. Going only by the sign, what happens to the driver?
>
> A. The driver pays a fine.  
> B. The van is towed away.  
> C. The sign does not say.  
> D. Nothing, because a sentence with no penalty is not a rule.
>
> Pick one before opening the answer.

> [!check]- Answer & Why  
> **C.** The sign says what visitors must not do. It says nothing about what follows if they do it anyway.
>
> A and B add a penalty from your own experience, which is not in the words. D goes too far: the sign still tells visitors what is required of them. It is a rule with a part missing. A consequence might also be written somewhere else, such as in the building's house rules.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: a driver reads a sign

Maya pulls up beside a sign: **"No Parking, $50 Fine."** (A *fine* is money you must pay as a penalty.) To act on it, she needs three answers:

1. Is this sign about me, here and now?
2. What must I do or not do, or what am I allowed to do?
3. What happens if I break it?

#### 2. Representational: three slots

| Slot | Question it answers | In Maya's sign | How we know |
| --- | --- | --- | --- |
| **Trigger**: the facts that switch the rule on | *When* does this apply? | You have a vehicle at the marked spot | **Implied** by where the sign stands |
| **Duty or permission** | What *must*, *must not* or *may* someone do? | You must not park | **Written**, in shorthand |
| **Consequence of breaking it** | What follows if the duty is not met? | You pay $50 | **Written** |

A **duty** leaves you no free choice: it says you *must* or *must not*. A **permission** says you *may*: you can do the thing or skip it, and either choice obeys the rule.

Each slot can be:

- **Written:** you can point to the words.
- **Implied:** the words are absent, but you can point to what supplies them, such as the sign's location.
- **Missing:** neither the words nor the setting tells you.

Maya's sign still leaves a question open: how far along the curb does "here" reach? A slot can be filled and still leave room for argument.

#### 3. Abstract: the rule's skeleton

> **When** [trigger], [someone] **must / must not / may** [act]. **If** a *must* or *must not* is broken, [consequence].

```mermaid
flowchart TD
    A["Sentence or sign"] --> B{"Does it require or allow an act?"}
    B -- "No" --> N["Not a rule"]
    B -- "Yes" --> T{"Has the trigger happened?"}
    T -- "No" --> O["Rule stays switched off"]
    T -- "Yes" --> D{"Duty or permission?"}
    D -- "Permission" --> P["Free to do it or not"]
    D -- "Duty" --> M{"Duty met?"}
    M -- "Yes" --> OK["No consequence for breach"]
    M -- "No" --> C{"Consequence stated or implied?"}
    C -- "Yes" --> S["That is what should follow"]
    C -- "No" --> G["Flag: consequence missing"]
```

(*Breach* means breaking a rule.)

#### Worked Example: a lease sentence

> "A tenant who moves out must return all keys that day. A tenant who does not will pay $40 for a new lock."

(The *tenant* is the renter.)

| Step | What you do | Result | Why this step |
| --- | --- | --- | --- |
| 1 | Find the *must* or *may* | Must return all keys that day | The other two slots depend on which act you are discussing |
| 2 | Ask what switches it on | The tenant moves out | Before then, the tenant can keep the keys |
| 3 | Ask what follows a breach | Tenant pays $40 | This shows what changes if the keys are not returned |
| 4 | Check for gaps | All three slots are written | You can point to words for each one |

Notice that "that day" belongs to the duty. Returning the keys a week later does not meet it.

#### Faded Example: your turn

> [!question] Fill the empty slots  
> **Sentence 1:** "After cutting raw chicken, a food seller must wash the cutting board."
>
> - Trigger: the seller has cut raw chicken.
> - Duty or permission: ______
> - Consequence: ______
>
> **Sentence 2:** "Residents may hang laundry on the roof."
>
> - Trigger: ______
> - Duty or permission: ______
> - Consequence: ______

> [!check]- Answer & Why  
> **Sentence 1.** *Duty:* the seller must wash the board. *Consequence:* **missing**. The sentence gives a clear instruction but never says what follows if the board stays dirty. It also gives no time limit for washing, so people could argue about how soon is soon enough.
>
> **Sentence 2.** *Trigger:* **implied**, being a resident who wants to hang laundry. *Permission:* may use the roof for laundry. *Consequence:* **nothing to break**. A resident who never hangs laundry has done nothing wrong. Do not treat this empty slot as a defect in the same way as sentence 1.

---

### First-Principles Mechanism & Misconceptions

#### Why three parts?

A rule tries to connect a **situation** to an **act**, and a failure to act to a **result**. Remove one link and a different argument opens up.

| Missing part | The argument it invites |
| --- | --- |
| Trigger | "That rule wasn't about this situation." |
| Duty or permission | "It never told me to do anything." |
| Consequence | "Yes, I broke it. Now what?" |

#### Three limits on the method

1. **"Missing here" may not mean "missing everywhere."** Another line of a lease may supply the consequence. Check the rest of the document, and say exactly what you checked.
2. **A missing consequence does not create a permission.** The gate sign still says *must not*.
3. **Name the duty you are analyzing.** Consider: "If rent is not paid by the 5th, the tenant must pay a $25 late charge."

The $25 can be read in two places:

| Duty you are examining | Trigger | Consequence of breaking that duty |
| --- | --- | --- |
| Pay rent by the 5th (implied) | A rent period with payment due (implied) | $25 late charge |
| Pay the $25 charge (written) | Rent not paid by the 5th | **Missing** from this sentence |

Both readings are sound. They answer questions about different duties.

#### Misconception: "Writing *must not* is enough to stop the behavior"

> [!question] Predict  
> A note in a shared apartment says **"Flatmates MUST NOT leave dirty pans overnight."** Sam leaves one. What does the note say will happen next? Would writing it in red with three exclamation marks change your answer?

> [!check]- Refute and Repair  
> **Refute:** The note says nothing about what happens next. Red ink and exclamation marks make it louder, but they add no consequence. *Must not* fills only the duty slot. Sam was able to leave the pan with the note right there.
>
> **Repair:** "A flatmate who leaves a dirty pan overnight must clean the whole stove that week."
>
> The trigger is leaving the pan overnight. The new duty, cleaning the stove, is the consequence of breaking the original duty.
>
> Even this better note does not guarantee clean pans. It tells you what is **supposed** to follow. What people actually do is a separate question that the words alone cannot answer.

---

### Contrasting Cases

| Case | Trigger | Duty or permission | Consequence of breaking it |
| --- | --- | --- | --- |
| **Neighbors:** "The owner of the back house may cross the front yard to reach the street." | Implied: the back-house owner wants to get to the street | Permission to cross | Nothing to break by choosing to cross or not |
| **Harm:** "If your dog bites a visitor, you must pay the visitor's medical bill." | Your dog bites a visitor | Duty to pay the bill | **Missing:** what if you don't pay? |
| **Vendor rule:** "A food cart blocking the footpath must move within 10 minutes. A seller who fails to move it loses that day's permit." | The cart is blocking the footpath | Duty to move within 10 minutes | Loses that day's permit (permission to sell) |
| **Non-example:** "This building values quiet evenings." | None | **None:** nobody is told what they must or may do | None |

**What to notice**

- The **neighbors** sentence allows crossing, but it does not say what the front owner must do. If the front owner locks the gate, you have a gap to flag. You might argue that a duty not to block the way is implied, but this sentence does not state it.
- The **dog** sentence can look complete because paying feels like a penalty. It is the duty here. No further step is given for failure to pay.
- The **non-example** expresses a wish. Adding "Residents must not play loud music after 10 pm" would turn the wish into an instruction.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Name the three parts of a rule. Then explain why "Dogs must be leashed" is incomplete.

> [!check]- Answer & Why  
> The parts are **trigger**, **duty or permission**, and **consequence of breaking it**.
>
> The duty is written: leash the dog. The trigger is only partly clear: a dog is present, but where the rule reaches depends on where the sentence appears. No consequence is stated. A reader knows what is required but not what follows a breach.

> [!question] 2. Discrimination  
> Classify each sentence as a duty or a permission.
>
> - (a) "Guests may use the pool before 9 pm."
> - (b) "Guests must shower before entering the pool."
>
> Does skipping the activity break either rule?

> [!check]- Answer & Why  
> (a) is a **permission**. A guest who never swims breaks nothing.
>
> (b) is a **duty**, triggered when a guest is about to enter the pool. A guest who never enters does not need to shower *under this rule*, because the trigger never happens. A guest who enters without showering breaks it. Its consequence is missing.
>
> The key difference: a duty can be switched off by its trigger and still be a duty once switched on.

> [!question] 3. Novel transfer  
> A sales contract says: **"If the goods arrive broken, the buyer must send the seller a photo within 2 days."** The buyer sends it on day 6. Split the sentence into three parts. What can you conclude, and what can you not conclude? Draft one added sentence that fills the gap.

> [!check]- Answer & Why  
> **Trigger:** the goods arrive broken. **Duty:** the buyer must send a photo within 2 days. **Consequence:** missing.
>
> You **can** conclude that a photo on day 6 did not meet the duty. You **cannot** conclude from this sentence that the buyer loses the right to a refund. That result is not written here, so check the rest of the contract.
>
> One possible addition: "A buyer who sends the photo late will pay the cost of returning the goods." Other consequences could work. Yours should say what follows a late or absent photo.

> [!question] 4. Reading link  
> This is your first unit, so connect it to careful reading. A house rule changes from "Tenants **must** water the garden on Fridays" to "Tenants **may** water the garden on Fridays." What happens to a tenant who skips a Friday, and why?

> [!check]- Answer & Why  
> Under *must*, skipping a Friday breaks a duty, although this sentence states no consequence. Under *may*, skipping breaks nothing, because the tenant is free to choose. One word changes what goes in the middle slot, and therefore whether there is anything to break.

---

### Retention Anchors

**Primitives**

- **Trigger:** the facts that switch a rule on.
- **Duty or permission:** *must / must not*, or *may*.
- **Consequence of breaking it:** what follows when a duty is not met.

**Causal links**

- Trigger happens → the rule applies.
- Duty applies and is not met → look for the consequence.
- No consequence found → flag the gap and say where you looked.

**Refuted shortcuts**

- "It says *must not*, so that will stop it." The words state a duty but do not control what people do.
- "No penalty is written, so it's allowed." A missing consequence does not erase a duty.
- "Every empty consequence slot is a flaw." A simple permission gives the permitted person nothing to break.

**One-line habit:** *When? Must or may? If broken, what? What's missing?*
