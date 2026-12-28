## A Refund 'If Damaged and Unused': AND, OR, UNLESS

### Advance Organizer

**Goal.** Given a short clause (one sentence or section of a written agreement or rule), decide whether it applies to a particular situation, and show why.

**What you already have.** From "No Parking, $50 Fine": a rule has a **trigger** (the facts that switch it on), a **duty or permission**, and sometimes a **consequence** for breaking it.

**When to use this.** Use it whenever a trigger has more than one part, contains a word like *unless* or *except*, or uses a word the document defines for itself.

Two plain labels for this unit:

- A **fact pattern** is a short set of facts about one situation.
- A rule **fires** when those facts switch it on.

> [!question] Entry Prediction  
> Two shops have almost the same promise.
>
> - **Shop A:** "We refund the price if the item is damaged **and** unused."
> - **Shop B:** "We refund the price if the item is damaged **or** unused."
>
> **Priya's** headphones arrived cracked, but she listened to them once. **Tom's** headphones are perfect and unopened, but he changed his mind.
>
> Who must be refunded at each shop? Commit to four yes/no answers.

> [!check]- Answer & Why
>
| Buyer | Damaged? | Unused? | Shop A (and) | Shop B (or) |
| --- | --- | --- | --- | --- |
| Priya | Yes | No | **No refund owed** | **Refund owed** |
| Tom | No | Yes | **No refund owed** | **Refund owed** |
>
> Changing one word flipped both results. **And** demands every item on the list, so one missing item defeats it. **Or** is satisfied by any one item.

---

### Conceptual Why + Worked Example

#### All-of versus any-of

The parking rule had a simple trigger: you parked here. Many triggers bundle several **conditions**, meaning separate facts to be checked.

- **All-of (AND):** every condition must be true. One "no" is enough to stop the rule.
- **Any-of (OR):** at least one condition must be true. One "yes" is enough to fire it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 185" role="img" aria-label="AND covers only the overlap of Damaged and Unused; OR covers both circles entirely" style="max-width:100%;height:auto">  
 <title>AND versus OR (svg_diagram)</title>  
 <path d="M105,57.6 A45,45 0 0 1 105,132.4 A45,45 0 0 1 105,57.6 Z" fill="`#3b82f6`" fill-opacity="0.5" />  
 <circle cx="80" cy="95" r="45" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <circle cx="130" cy="95" r="45" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <g opacity="0.5">  
 <circle cx="320" cy="95" r="45" fill="`#3b82f6`" />  
 <circle cx="370" cy="95" r="45" fill="`#3b82f6`" />  
 </g>  
 <circle cx="320" cy="95" r="45" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <circle cx="370" cy="95" r="45" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <g fill="currentColor" font-family="sans-serif" font-size="12" text-anchor="middle">  
 <text x="60" y="40">Damaged</text>  
 <text x="150" y="40">Unused</text>  
 <text x="300" y="40">Damaged</text>  
 <text x="390" y="40">Unused</text>  
 <text x="105" y="163">AND: overlap only</text>  
 <text x="345" y="163">OR: either or both</text>  
 <text x="230" y="180" font-size="10">(svg_diagram) shaded = rule fires</text>  
 </g>  
</svg>

"Stricter" depends on whom the rule burdens. In a refund promise, adding an AND condition means fewer refunds, which is harder on the **buyer**. In a fine, adding an AND condition means fewer fines, which is easier on the **driver**.

#### Exception (carve-out)

An **exception**, or **carve-out**, removes some situations from a rule that would otherwise fire. Watch for *unless*, *except*, and *does not apply to*.

An exception can be a large escape route. Suppose a refund promise ends "unless bought on clearance." If 10 buyers have damaged, unused items and 8 of them bought on clearance, the promise reaches only 2.

#### Defined term

A **defined term** is a word to which the document gives its own meaning. Inside that document, use the stated meaning, even if it differs from everyday speech.

#### The procedure

```mermaid
flowchart TD
    A["1. Take one fact pattern"] --> B["2. Swap in the meaning of each defined term"]
    B --> C{"3. Conditions met? AND needs all, OR needs one"}
    C -- "No" --> N["Rule does not fire"]
    C -- "Yes" --> D{"4. Does an exception apply?"}
    D -- "Yes" --> N
    D -- "No" --> F["Rule fires"]
    C -- "Cannot tell" --> U["Name the missing fact or meaning"]
    D -- "Cannot tell" --> U
```

Definitions come first because you cannot test a condition until you know what its words mean. The exception check matters once the conditions are met, because an exception can only remove a case the rule would otherwise reach.

#### Worked example: the headphone clause

> **Refunds.** The Shop will refund the price of an item if it is **Damaged** and **Unused**, unless it was bought on clearance.  
> "Damaged" means cracked, torn, or not working on delivery.  
> "Unused" means the factory seal is unbroken.

**First, split the rule.** The trigger is *Damaged and Unused*. The duty is *the Shop will refund*. The carve-out is *bought on clearance*.

**Then run four buyers through it.**

| Buyer and facts | Damaged? | Unused (as defined)? | Both? | Clearance? | Fires? |
| --- | --- | --- | --- | --- | --- |
| **Ana:** crack visible through the box window, seal intact, full price | Yes | Yes | Yes | No | **Yes** |
| **Ben:** broke the seal, found they did not work, never listened to anything, full price | Yes | **No** | No | No | **No** |
| **Cara:** cracked, seal intact, clearance | Yes | Yes | Yes | **Yes** | **No** |
| **Dev:** perfect, seal intact, changed his mind, full price | **No** | Yes | No | No | **No** |

**Why each result follows:**

- **Ana** passes both conditions and the exception does not touch her, so the Shop must refund.
- **Ben** would call his headphones "unused" in ordinary speech. The definition overrides that, because he broke the seal.
- **Cara** meets the whole trigger, and the carve-out then removes her.
- **Dev** fails one condition, which is enough under AND.

**What the clause lets slip.** A buyer who must break the seal to discover a fault can never satisfy both conditions. This is a gap: the wording leaves hidden faults without a refund under this sentence.

**Now change only "and" to "or."** Ana still gets a refund and Cara is still carved out. Ben now qualifies because his item is Damaged. Dev qualifies because his is Unused. Two of the four results flip.

---

### Faded Example

This one is a **permission**, about one household crossing a strip of land that belongs to the house next door.

> The Neighbor **may** drive across the Strip if the vehicle is a **Passenger Vehicle** and the trip is to or from the Neighbor's house, unless the Strip is marked closed for repairs.  
> "Passenger Vehicle" means a car, pickup, or motorcycle.

> [!question] Fill every "?" and then answer Case 4
>
| Case | Passenger Vehicle? | To or from the house? | Closed? | Permitted? |
| --- | --- | --- | --- | --- |
| 1. Pickup driving home | Yes | Yes | No | **Yes** |
| 2. Large moving truck bringing a sofa to the house | ? | Yes | No | ? |
| 3. Car driving home, Strip marked closed for repairs | ? | ? | ? | ? |
>
> **Case 4.** The Neighbor leaves a car parked on the Strip all afternoon. Does this sentence permit that?

> [!check]- Answer & Why  
> **Case 2: No, then not permitted.** A moving truck is not in the definition's list. One failed condition defeats an AND trigger, even though the trip is to the house.
>
> **Case 3: Yes, Yes, Yes, then not permitted.** Both conditions are met, but the carve-out switches the permission off.
>
> **Case 4: No.** The sentence permits driving *across*. It says nothing that allows parking. Another part of the document or another rule might, but this sentence does not.
>
> Notice that the Neighbor has one specific use of the Strip, with limits, and that use does not make the Strip theirs. Rights over land can be split: one household may cross while another keeps other uses.

---

### Boundary Conditions & Failure Modes

**1. Mixed AND and OR with unclear grouping.** Take "refund if damaged or late and unused." It has two readings:

| Reading | Damaged, on time, already used |
| --- | --- |
| (damaged **or** late) **and** unused | Does not fire |
| damaged **or** (late **and** unused) | Fires |

If the layout does not settle the grouping, report both readings. Do not silently pick the one you prefer.

**2. "And" that only lists things.** "You may return shoes and bags" does not require you to return one of each. It names two kinds of item the permission covers. Ask whether *and* joins facts that must all be true, or simply lists examples of what is covered.

**3. "Or" that means only one.** This unit reads *or* in a trigger as "one, the other, or both." Wording or context such as "but not both" can change that.

**4. Missing facts or unclear words.** "Cannot tell yet" is a valid result. But check whether the gap matters: under AND, one clear "no" settles the trigger. Under OR, one clear "yes" satisfies it, though you still need to check exceptions.

**5. Exceptions to exceptions.** "Unless bought on clearance, except where the item does not work" puts some clearance buyers back inside the rule. Work from the main rule, to the exception, to the exception's exception.

**6. "Does not fire" is not "forbidden."** If the refund clause does not fire, the clause does not *require* a refund. The Shop may still choose to give one, and another rule may require it.

**7. What the words require is one question.** Whether the Shop actually pays is another, and this procedure does not answer it.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the upgraded parking sign  
> A $50 fine applies to a vehicle parked on Elm Street if **both**:
>
> - (a) the day is a **Weekday** or a market day, **and**
> - (b) no resident permit is displayed,
>
> **unless** the driver is **Loading**.
>
> "Weekday" means Monday to Friday, other than a public holiday.  
> "Loading" means moving goods in or out of the vehicle, for no more than 15 minutes in total.
>
> Does the fine apply?
>
> 1. A Monday public holiday, not a market day, no permit.
> 2. A Saturday market day, no permit, driver unloads crates for 25 minutes.
> 3. A normal Tuesday, no permit, driver unloads for 10 minutes and leaves.
> 4. A normal Wednesday, permit displayed, parked all day.

> [!check]- Answer & Why
>
> 1. **No fine.** The holiday is not a "Weekday" as defined, and it is not a market day. Both branches of the OR in (a) fail, so (a) fails.
> 2. **Fine.** (a) is met through the market day and (b) is met. The driver is moving goods, but 25 minutes exceeds the limit, so this is not "Loading" and the exception does not apply.
> 3. **No fine.** (a) and (b) are met, but the driver is within the definition of Loading, so the carve-out applies.
> 4. **No fine.** (b) fails. One failed part defeats "both."

> [!question] Transfer: the dog rule  
> A dog's owner **must pay** for a visitor's injury if the dog bit the visitor **or** knocked the visitor down, **unless** the visitor was **Trespassing**.  
> "Trespassing" means being in the yard without permission from an adult who lives there.
>
> Decide each case, then suggest one wording change that closes a gap you find.
>
> - **A.** An adult invites a guest into the yard. The dog jumps up and knocks the guest over, injuring them.
> - **B.** A 16-year-old who lives there invites a friend while the adults are away. The dog bites the friend.
> - **C.** An invited guest is startled by barking, steps back, and falls. The dog never touches them.
> - **D.** A courier is bitten in the yard while delivering a parcel an adult there ordered. No one spoke to the courier.

> [!check]- Answer & Why
>
> - **A: Fires.** "Knocked down" satisfies the OR, and an adult's invitation rules out the exception.
> - **B: Does not fire.** The bite satisfies the trigger, but the friend had no *adult's* permission. Under the definition, this invited friend counts as Trespassing.
> - **C: Does not fire.** There was no bite and no knock-down. Causing a fall by barking is outside both listed routes.
> - **D: Cannot tell from the text.** The bite satisfies the trigger. The exception turns on whether ordering a parcel counts as giving "permission," and the sentence does not say.
>
> **Possible fixes** (any one is enough):
>
> - For B: "permission from **any person who lives there**." This protects the friend and also lets young children's invitations count, so you might set a minimum age.
> - For C: add "**or otherwise caused the visitor to fall**." This reaches more injuries and makes the owner's duty wider.
> - For D: state that "a person making a delivery ordered by a resident has permission."
>
> Each fix changes who must pay. Check your new wording against all four cases, because closing one gap can open another.

---

### Retention Anchors

| When you see | Do this |
| --- | --- |
| **and**, "both," "all of" | Look for one "no." It defeats the trigger. |
| **or**, "either," "any of" | Look for one "yes." It satisfies the trigger. |
| **unless**, **except** | Test whether it removes a case that otherwise fires. |
| A defined word | Replace it with the stated meaning before judging. |

**What stays true** when the rest of the rule is unchanged:

- Adding an AND condition never makes a rule fire in more cases.
- Adding an OR alternative never makes it fire in fewer.
- Adding an exception never makes it fire in more.

**Common traps:**

- Treating *and* and *or* as interchangeable.
- Stopping at the main promise before reading the carve-out.
- Using the everyday meaning of a defined word.
- Deciding what would be fair before deciding what the words require.

**One-line habit:** define, check the conditions, check the exceptions, then state the result and the fact that decided it.
