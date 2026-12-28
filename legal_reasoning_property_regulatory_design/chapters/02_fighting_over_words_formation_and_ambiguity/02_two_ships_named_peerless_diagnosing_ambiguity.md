## Two Ships Named Peerless: Diagnosing Ambiguity

### Advance Organizer

**Goal.** Take a clause you have never seen, write its competing readings, and name a fact on which those readings pick different winners.

**What you need from earlier**

- **ch00.it02:** AND needs every condition, OR needs at least one, and UNLESS switches the rule off.
- **ch02.it01:** A promise in a deal generally binds when an offer is accepted and each side gives something in exchange.

**When to use this procedure.** Use it when two people could read the same words and expect different results: a contract, a deed (a signed document about land), a liability rule, or an agency regulation. It is most useful *before* signing, while a fix is still cheap.

> [!question] Entry Prediction  
> In a famous English case from 1864, buyers agreed to buy 125 bales of cotton "to arrive ex *Peerless* from Bombay." (*Ex* means "off" or "out of.") The goods, price and ship are all named.
>
> Two ships called *Peerless* left Bombay, one in October and one in December. The buyers meant the October ship. The seller offered cotton from the December ship. **Must the buyers pay?** Commit to an answer and one reason.

> [!check]- Answer & Why  
> **No.** The court, in *Raffles v Wichelhaus*, ruled for the buyers.
>
> The tempting wrong step is: "The contract says *Peerless*, the December ship is a *Peerless*, so the buyers must pay." That reads the words and never checks what they point to. The same argument works just as well for the October ship, so the words alone cannot choose.

---

### Conceptual Why + Worked Examples

A clause is a sorting machine: you feed in facts, and it says who must do what. The trouble studied here is that **the same words can sort the same fact two ways**, or can fail to say clearly which way it goes.

There are three different kinds of trouble.

| Kind | Plain meaning | Test question | Tiny example |
| --- | --- | --- | --- |
| **Word or reference ambiguity** | A word has two meanings, or a name points to two things | "**Which one?**" | "my car," said by someone with two cars |
| **Structural ambiguity** | Grammar or commas allow words to group in two ways | "**What attaches to what?**" | "old men and women" |
| **Vagueness** | One meaning, but a fuzzy boundary | "**How much is enough?**" | "a tall fence" |

#### The five steps, and why each one matters

1. **Circle the words the fight turns on.** This stops you from calling the whole clause "unclear."
2. **Name the kind of trouble.** Each kind needs a different repair.
3. **Write each reading as a full sentence.** A reading you cannot write down is only a feeling. For vagueness, write two places where the line could be drawn.
4. **Build a splitting fact:** a concrete event where the readings pick different winners. Without one, nothing is at stake.
5. **Ask who pays, and whether anyone would enforce it.** Words on paper change behavior only through what people expect to happen if they ignore them.

```mermaid
flowchart TD
    A["1. Circle the disputed words"] --> B{"2. What kind of trouble?"}
    B -->|"Which one?"| C["Word or reference ambiguity"]
    B -->|"What attaches to what?"| D["Structural ambiguity"]
    B -->|"How much is enough?"| E["Vagueness"]
    C --> F["3. Write each reading in full"]
    D --> F
    E --> G["3. Write two possible boundary lines"]
    F --> H["4. Build a splitting fact"]
    G --> H
    H --> I{"Do the winners differ?"}
    I -->|"No"| J["Try another fact"]
    I -->|"Yes"| K["5. Who pays, and who would enforce?"]
```

---

#### Worked Example 1: reference ambiguity (the *Peerless*)

<!-- tapestry-visual:start id=ch02.it02.v1 -->
![A cotton contract naming the Peerless, with lines leading to two different ships of that name: an October ship the buyers meant and a December ship carrying the seller's cotton.](Attachments/ch02_it02_v1.jpg)
*One name, two ships. They are shown side by side for comparison, but sailed two months apart.*
<!-- tapestry-visual:end id=ch02.it02.v1 -->

**Step 1. Circle the words:** "ex *Peerless*."  
*Why:* The bales and the price are not in dispute. Only the ship is.

**Step 2. Name the trouble:** reference ambiguity.  
*Why:* The answer to "Which one?" settles what each side was talking about. The sentence's grammar is fine, and there is no matter of degree.

**Step 3. Write the readings:**

- **Reading O:** The buyers must take cotton arriving on the *Peerless* that left in October.
- **Reading D:** The buyers must take cotton arriving on the *Peerless* that left in December.

**Step 4. Splitting fact:** the seller's cotton arrives on the December ship. Under D the buyers must take it and pay. Under O they may refuse it.

**Step 5. Who pays?** Use invented numbers: the agreed price is $10,000, but by December the same cotton sells for $8,000.

| Result | Who is worse off |
| --- | --- |
| Buyers must pay under D | Buyers pay $2,000 more than the cotton is worth |
| Buyers may refuse | Seller sells elsewhere and gets $2,000 less than hoped |

The seller was the claimant and needed a court to order payment. The court refused.

**Why no deal?** The judges gave very little explanation. The case is usually read this way: each side meant a different ship, and neither had reason to know it. The offer and acceptance *looked* matched but were not.

Notice that the wording felt perfectly clear. The second reading came from the world, not from the sentence.

---

#### Worked Example 2: structural ambiguity (a city parking rule)

> "A permit is required for vans and trucks over 3,000 kilograms."

**Step 1. Circle:** "vans and trucks over 3,000 kilograms."

**Step 2. Name:** structural.  
*Why:* Every word is understandable. The doubt is whether "over 3,000 kilograms" attaches to *trucks* only or to *vans and trucks*.

**Step 3. Readings:**

- **Narrow attachment:** Every van needs a permit, and so does every truck over 3,000 kg.
- **Wide attachment:** Vans over 3,000 kg and trucks over 3,000 kg need a permit.

**Step 4. Splitting fact:** a 2,200 kg van parks without a permit. Narrow: fine. Wide: no fine.

**Step 5. Who pays, in practice?** An officer can recognize a van from the sidewalk but cannot see its weight. Ticketing every van is easier, so enforcement *may* drift toward the narrow reading until an owner challenges it. The law in action can settle into one reading even while the text supports two.

**Repair:** choose a grouping and make it visible.

- "A permit is required for (a) any van and (b) any truck over 3,000 kg."
- "A permit is required for any vehicle over 3,000 kg that is a van or a truck."

Here "and" in the original only lists two groups. No vehicle has to be both a van and a truck, so check what each AND or OR is actually joining (ch00.it02).

---

#### Worked Example 3: vagueness (flour for a bakery)

> "The supplier must deliver flour promptly after each order."

**Step 1. Circle:** "promptly."

**Step 2. Name:** vagueness.  
*Why:* Both sides agree it means "soon." Asking "Which meaning?" does not help. The problem is where "soon" stops.

**Step 3. Two possible lines:** within 3 days, or within 7 days.

**Step 4. Splitting fact:** flour arrives on day 5, after the bakery has paid $120 extra to buy elsewhere. With a 3-day line the supplier is late and may owe the $120. With a 7-day line the bakery bears it.

**Step 5. Is it worth fixing?** Suppose that in 100 orders, 10 arrive on days 4 to 7, where the two lines disagree, and each has $120 at stake:

$$
\frac{10 \times 120}{100} = 12
$$

On average, $12 per order is open to argument. If writing "within 3 days" costs a few minutes once, it is likely worth doing.

**The trade-off (ch01.it04):** "within 3 days" is a bright-line rule, like "Speed Limit 40." It is predictable, but it also counts a day-4 delivery during a flood as late. "Promptly" is an open-ended standard, like "Drive Reasonably." It can fit the flood, at the price of arguments. Vagueness is sometimes chosen on purpose.

#### Ambiguity is not vagueness

|  | Ambiguity | Vagueness |
| --- | --- | --- |
| What is competing | Separate, distinct readings | One idea with a gray zone |
| "Did you mean this one or that one?" | Settles what the speaker intended | Misses the problem |
| Easy cases | The readings may disagree even on very ordinary facts | Day 1 is prompt and day 60 is not |
| Typical repair | Pick a reading and rewrite | Draw a line, list factors, or accept the flexibility |

One clause can suffer from both at once.

---

### Faded Example: a right of way

A signed deed says:

> "The owner of Lot B may cross Lot A with tractors and trucks carrying farm produce."

This right to cross is an **easement**: a right to use someone else's land for a limited purpose. The owner of Lot A still owns the land, while Lot B's owner holds one slice of use over it. Property is a bundle of separate rights that different people can hold.

The deed satisfies the writing requirement for a land deal. Being in writing does not make it clear.

**Step 1. Circle:** "tractors and trucks carrying farm produce."

**Step 2. Name:** structural ambiguity, because "carrying farm produce" could attach in two places.

> [!question] Your turn: Steps 3 to 5  
> 3. Write both readings as full sentences.  
> 4. Give a splitting fact.  
> 5. Say who bears the cost under each reading, note one enforcement problem, and **write your own repaired clause**.

> [!check]- Answer & Why  
> **Step 3**
>
> - **Narrow:** B may cross with any tractor, and with trucks that are carrying farm produce.
> - **Wide:** B may cross with tractors carrying farm produce and trucks carrying farm produce.
>
> **Step 4:** B drives a tractor pulling an empty plough across Lot A. Narrow: allowed. Wide: not allowed. A loaded truck would *not* split the readings, since both permit it.
>
> **Step 5:** Under the narrow reading, A bears the extra noise and wear. Under the wide reading, B must find another route or pay A for more access. A could ask a court to order the crossings stopped, but must notice them and find suing worth the cost.
>
> **Sample repair** (if the parties want all tractors): "Lot B's owner may cross Lot A with (a) any tractor, and (b) any truck carrying farm produce, including the empty trip to or from that load."
>
> **Why the last phrase?** In the original, *both* readings bar an empty truck from driving home. That is not ambiguity. The words are clear on that point but probably defeat the purpose, a case of under-inclusion. Diagnose it separately.

---

### Boundary Conditions & Failure Modes

| Where the procedure breaks | What to do |
| --- | --- |
| Your readings never disagree on any realistic event | Treat the difference as harmless for now |
| One reading is grammatically possible but no side could seriously argue it | Drop it; clever parsing is not a live dispute |
| The disputed word is a defined term | Read the definition first, then diagnose the definition if needed |
| The text looks clear | Check names, addresses and dates against the world, as with the *Peerless* |
| The clause says nothing about the event | That is silence, not two readings; do not invent wording |
| The words are clear but the result is absurd or easy to dodge | Ask the loophole question instead |

**A material fact can change the result.** If the seller had *known* the buyers meant the October ship, this would not be the same case. Contract law generally holds the knowing side to the other side's meaning.

**Diagnosis is not decision.** These steps show that a dispute exists and what turns on it. They do not tell you which reading a court will choose. That comes next.

**A live ambiguity may never reach court.** If suing costs more than the amount at stake, whoever already holds the money or controls the land often gets their way.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the lease  
> A lease (a rental agreement) says: **"The tenant may keep small dogs and cats."**
>
> Run all five steps. Find **every** kind of trouble, and write one repaired sentence.

> [!check]- Answer & Why  
> **Trouble A, structural.** Does "small" attach to cats?
>
> - Readings: "small dogs and small cats" or "small dogs, and any cat."
> - Splitting fact: the tenant keeps an unusually large cat. It may be banned under the first reading and is allowed under the second.
>
> **Trouble B, vagueness.** How small is "small"?
>
> - Possible lines: up to 10 kg or up to 15 kg.
> - Splitting fact: a 12 kg dog. It breaks the first line and passes the second.
>
> **Who pays:** the tenant risks having to rehome the pet or move. The landlord risks damage or complaints. Enforcement depends on the landlord noticing and being willing to act.
>
> **Sample repair:** "The tenant may keep any cat, and any dog weighing 10 kg or less."
>
> **Why two diagnoses:** settling what "small" attaches to still leaves its boundary open, and setting a weight still leaves open whether it covers cats. Your repair has to solve both.

> [!question] Problem 2 (transfer): the food carts  
> A city agency's regulation says: **"No food cart may operate within 50 metres of a school or clinic during class hours."**
>
> 1. Find two different problems with the wording, and give a splitting fact for each.
> 2. An official proposes: "No food carts within 500 metres, ever. Stricter means better compliance." Test that claim with these invented figures.
>
|  | 50 m rule | 500 m rule |
| --- | --- | --- |
| Vendor's daily cost of obeying | $5 (shift slightly) | $40 (lose the neighborhood) |
| Chance of being caught that day | 1 in 10 | 1 in 50 |
| Fine | $100 | $100 |
>
> The lower chance assumes the same few inspectors must now cover a much larger area.

> [!check]- Answer & Why  
> **1. Structural ambiguity:** does "during class hours" cover both places or only the school?
>
> - Splitting fact: a cart 30 m from a clinic at 8 p.m., when no classes are held. If the time limit covers both, it is legal. If it covers only the school, the clinic ban applies all day and the cart is in violation.
>
> **Reference ambiguity:** is 50 metres measured from the school's *fence* or its *building*?
>
> - Splitting fact: a cart 40 m from the fence and 80 m from the building. It is banned under one and allowed under the other.
>
> A precise number does not help if the starting point is unclear. You could also argue over whether a driving school counts as a "school" (word ambiguity).
>
> **2. The claim fails on these figures.** Compare the cost of obeying with the expected fine.
>
> - 50 m: expected fine is $100 \times \tfrac{1}{10} = 10$, which exceeds the $5 cost of obeying, so the vendor has a money reason to **comply**.
> - 500 m: expected fine is $100 \times \tfrac{1}{50} = 2$, far below the $40 cost of obeying, so the vendor has a money reason to **break the rule**.
>
> The stricter rule also sweeps in many carts that threaten no school or clinic (over-inclusion). Stricter rules do not *always* reduce compliance; here it happens because obeying got dearer and detection got weaker. People may also obey for reasons other than fines.

---

### Retention Anchors

**Decision triggers**

- A name or word could point to two things: ask **"Which one?"**
- A qualifier sits next to a list: ask **"What does it attach to?"**
- You see "reasonable," "promptly," "small" or "near": ask **"How much is enough?"**

**Invariants**

- A diagnosis is complete only with **competing readings plus a splitting fact**.
- A splitting fact must produce **different winners**.
- Then ask who pays and what would happen in practice.

**Error traps**

- "It feels clear, so there is one reading." The *Peerless* clause felt clear.
- "Unclear is unclear." Ambiguity offers distinct readings; vagueness has a fuzzy edge.
- "It is written and signed, so it is settled." The deed was both.
- "Make it stricter and people will obey." Check the cost of obeying and the chance of being caught.
