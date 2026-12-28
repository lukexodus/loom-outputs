## An Injured Guest Sues the Venue: Indemnities and Liability Caps

### Advance Organizer

**The situation.** Harbor Hall rents its room to Sunny Events for a party. Sunny's crew runs a loose cable across a walkway. A guest trips, breaks a hip, damages expensive camera gear, and sues Harbor Hall.

**Your goal.** Work out who *finally* pays, in dollars, after the contract has done its work and after you check whether the money exists.

**What you bring:**

- **Risk as counting:** expected loss is chance × size, which you can build from a tally of 100 cases.
- **Force majeure and warranties:** contract clauses can set in advance who bears a loss when something goes wrong.

**When to use this procedure:** someone outside a contract makes a claim against one party, and the contract says the other party will cover it, limits how much, or both.

> [!question] Entry Prediction  
> A court orders Harbor Hall to pay a guest $90,000. The contract says: *"Sunny Events will cover all guest claims against Harbor Hall."* Sunny has $10,000 to its name and no insurance.
>
> How much of the $90,000 does Harbor Hall end up bearing? Commit to a number before opening the answer.

> [!check]- Answer & Why  
> **$80,000.** Harbor Hall owes the guest the full $90,000. The clause only gives Harbor Hall a right to get money back from Sunny, and Sunny can supply just $10,000.
>
> If you said $0, you read the words on the page without asking whether anyone can carry them out.

### Conceptual Why + Worked Example

#### Two separate money movements

The guest never signed the contract between Harbor Hall and Sunny. That contract therefore cannot take away the guest's claim against Harbor Hall. It can only move money **between the two businesses afterward**.

```mermaid
flowchart LR
    G["Injured guest"] -->|"1. Sues"| V["Harbor Hall (venue)"]
    V -->|"2. Pays what the court orders"| G
    V -->|"3. Demands repayment under the contract"| S["Sunny Events (organizer)"]
    S -->|"4. Repays only what it owes AND can pay"| V
```

The guest might also be able to sue Sunny directly. In our examples, the guest sues only the venue.

#### Three terms

| Term | Plain meaning | Question it answers |
| --- | --- | --- |
| **Indemnity** | A promise by one party to cover claims made against the other | Whose pocket should this claim end up in? |
| **Liability cap** | A ceiling on how much one party must pay the other | How much, at most? |
| **Carve-out from the cap** | A type of claim that the ceiling does not apply to | Which amounts ignore the ceiling? |

A carve-out is the *exception* you already know, aimed at the cap.

**Why would anyone agree to this?** Sunny controls the cables, so it is probably the cheapest risk avoider. An indemnity gives it a reason to tape them down. A cap keeps its worst case small enough that it is willing to take the job at a sensible price. A carve-out protects the venue against the claims it fears most.

#### Picture it as water

Think of the claim as water. The indemnity sends it toward the organizer's bucket. The **cap is the rim**: water above it spills over to the venue's side. The **carve-out is a pipe** that carries certain water past the rim into an open tank that is still on the organizer's side.

<!-- tapestry-visual:start id=ch03.it03.v1 -->
![Water representing a claim splits into two streams. One fills the organizer's bucket and overflows its rim into the venue's tray. The other runs through a pipe around the bucket into an open tank on the organizer's side.](Attachments/ch03_it03_v1.webp)
*The cap sends excess back to the venue; the carve-out pipe goes around the cap.*
<!-- tapestry-visual:end id=ch03.it03.v1 -->

**Where the picture breaks:** water lands in one place at once, but a real venue may have to pay the guest first and chase repayment later. The open tank also suggests the organizer can hold any amount. It may not have the money.

#### Worked example

**The clauses:**

> **9.** The Organizer will cover the Venue against any guest claim for harm arising from the Organizer's setup.  
> **10.** The Organizer's total liability to the Venue under this agreement is limited to $50,000.  
> **11.** Clause 10 does not apply to claims for bodily injury.

**The facts:** the court orders Harbor Hall to pay $250,000: $180,000 for the broken hip and $70,000 for the camera gear. All of it arose from Sunny's cable. Sunny, including its insurance, can pay up to $300,000.

**Step 1. Fix the outside bill.** Harbor Hall owes the guest **$250,000**.  
*Why:* this is the total to be divided. The cap limits what Sunny owes the venue, not what the guest can win.

**Step 2. Check the trigger.** Is this a guest claim for harm arising from Sunny's setup? **Yes.**  
*Why:* if the indemnity never switches on, there is nothing to cap or carve out.

**Step 3. Sort the bill into two piles.** Carved out (bodily injury): $180,000. Capped (everything else): $70,000.  
*Why:* the cap touches only one pile, so sort **before** you cap.

**Step 4. Apply the cap to the capped pile.** Here $\min(a, b)$ means "the smaller of $a$ and $b$."

$$
\text{Owed} = 180{,}000 + \min(70{,}000,\ 50{,}000) = 230{,}000
$$

*Why:* the remaining $20,000 spills over the rim and stays with the venue. In these examples, carved-out payments do not use up the cap.

**Step 5. Check ability to pay.**

$$
\text{Collected} = \min(\text{Owed},\ \text{Available}) = \min(230{,}000,\ 300{,}000) = 230{,}000
$$

*Why:* a promise can deliver no more than the promiser has.

**Step 6. Find who finally bears it.**

$$
\text{Venue bears} = 250{,}000 - 230{,}000 = 20{,}000
$$

Sunny (with its insurer) bears **$230,000** and Harbor Hall bears **$20,000**. The two add up to the bill.

#### Same injury, different final payer

| Version | Sunny owes | Venue collects | Venue bears |
| --- | --- | --- | --- |
| Delete Clause 11 (no carve-out) | $50,000 | $50,000 | $200,000 |
| Original facts | $230,000 | $230,000 | $20,000 |
| Sunny can pay only $100,000 | $230,000 | $100,000 | $150,000 |
| Sunny has nothing | $230,000 | $0 | $250,000 |

The last three rows have **identical contract words** and very different results.

**Link to counting risk.** Suppose 2 of every 100 similar events produce this $250,000 claim. With a Sunny that can pay, the venue's expected loss per event is $2 \times 20{,}000 / 100 = 400$ dollars. With a Sunny that has nothing, it is $2 \times 250{,}000 / 100 = 5{,}000$ dollars.

### Faded Example

Lakeside Pavilion hires Nova Stage. Their contract has the same structure as Clauses 9 to 11, but the cap is **$25,000**. Nova's platform collapses. A court orders Lakeside to pay a guest $160,000: $120,000 for injury and $40,000 for a damaged cello. Nova can pay at most $90,000.

- **Step 1, outside bill:** $160,000.
- **Step 2, trigger:** yes, the harm arose from Nova's setup.
- **Step 3, piles:** carved out $120,000; capped $40,000.

> [!question] Complete Steps 4 to 6  
> 4. How much does Nova **owe**?  
> 5. How much does Lakeside **collect**?  
> 6. How much does Lakeside **bear**, and which two gaps make up that amount?

> [!check]- Answer & Why  
> 4. Owed: $120{,}000 + \min(40{,}000,\ 25{,}000) = 145{,}000$. Only the cello is capped.  
> 5. Collected: $\min(145{,}000,\ 90{,}000) = 90{,}000$. Nova's money runs out before its promise does.  
> 6. Lakeside bears $160{,}000 - 90{,}000 = 70{,}000$.
>
> The two gaps are **$15,000 over the cap** (written into the deal) and **$55,000 promised but unpaid** (created by Nova's empty pocket). The carve-out made Nova *owe* the whole injury amount, but could not make Nova *able* to pay it.

### Boundary Conditions & Failure Modes

The six steps stay the same, but each can go wrong if you assume too much.

#### Reading the words

- **The trigger may not fire.** If the guest slipped on the venue's own broken stair, harm did not arise from Sunny's setup. Sunny owes nothing under Clause 9.
- **The trigger may be vague.** "Arising from the setup" is fuzzy if the guest tripped while dodging a waiter near the cable. Expect a dispute.
- **The venue was careless too.** Many courts require clear wording before an indemnity covers the protected party's own carelessness. Results differ between places.
- **A "total" cap can be partly used up.** If Sunny already paid $40,000 of capped claims, only $10,000 of room remains.
- **Other wording matters.** Check whether legal fees count toward the cap. Our examples leave fees out.
- **Mandatory rules can override.** Some legal systems refuse to enforce certain caps or indemnities, especially some involving injury. Check the law that governs the contract.

#### Making it work in practice

- **Someone must act.** If Sunny refuses to pay, Harbor Hall must demand the money and perhaps sue. That costs time and money.
- **Others may be waiting too.** If Sunny owes several people and cannot pay them all, the venue may receive only a share. Our examples assume all available money reaches the venue.

#### The paper-promise loophole

Recall *meets the words, defeats the purpose*. An organizer could sign through a newly formed company that owns nothing. The venue gets its indemnity in writing and no real protection.

A patch is to require proof of insurance. That opens new gaps: the policy may exclude this kind of claim, or be cancelled before the event. The venue has to check the coverage, not just collect a document.

**A harsher clause is not automatically stronger.** Removing the cap raises what a broke organizer *owes*, not what it can *pay*. It may also lead a careful, well-funded organizer to charge more or decline the job.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The museum and the caterer  
> A caterer promises to cover guest claims against a museum arising from the catering. The caterer's total liability is capped at $60,000. The cap "does not apply to deliberate wrongdoing."
>
> A server carelessly spills hot oil. A court orders the museum to pay the burned guest $140,000. The caterer can pay $45,000.
>
> Who finally bears what?

> [!check]- Answer & Why
>
> - **Trigger:** yes, the claim arose from the catering.
> - **Carve-out:** none applies. The spill was careless, not deliberate. A serious injury does not escape the cap unless the wording says so.
> - **Owed:** $\min(140{,}000,\ 60{,}000) = 60{,}000$.
> - **Collected:** $\min(60{,}000,\ 45{,}000) = 45{,}000$.
> - **Result:** the caterer bears $45,000 and the museum bears **$95,000**, made up of $80,000 over the cap and $15,000 unpaid.

> [!question] Problem 2: The crop sprayer and the neighbor  
> A farmer hires a spraying company. The company promises to cover neighbors' claims arising from its spraying. Its total liability is capped at $20,000 per year, and claims for water pollution are carved out. An earlier capped claim this year already used $8,000.
>
> Spray drifts next door. The farmer is ordered to pay the neighbor $48,000: $30,000 for a polluted well and $18,000 for dead bees. The company can pay $35,000.
>
> (a) What does the farmer bear?  
> (b) Would deleting the cap have helped?  
> (c) What would have helped?

> [!check]- Answer & Why  
> **(a)** Cap room left is $20{,}000 - 8{,}000 = 12{,}000$.  
> Owed: $30{,}000 + \min(18{,}000,\ 12{,}000) = 42{,}000$.  
> Collected: $\min(42{,}000,\ 35{,}000) = 35{,}000$.  
> The farmer bears $48{,}000 - 35{,}000 = \mathbf{13{,}000}$ dollars.
>
> **(b) No.** Without a cap, the company would owe $48,000 but could still pay only $35,000. The farmer would still bear $13,000. The binding limit is the company's money, not the cap.
>
> **(c)** More money behind the promise, such as verified insurance covering this kind of claim. If the company could pay all $42,000 it owes, the farmer would bear only $6,000, the amount above the remaining cap room.

### Retention Anchors

**Decision trigger:** when you see "will cover," "indemnify," "limited to," or "does not apply to," run this chain:

$$
\text{Bill} \to \text{Trigger} \to \text{Sort} \to \text{Cap} \to \text{Ability to pay} \to \text{Who bears it}
$$

**Invariants:**

- What the protected party bears equals the bill minus what it actually collects.
- A carve-out changes what is **owed**. It does not create money.
- The cap in a two-party contract does not limit an outsider's claim.

**Error traps:**

| Trap | Correction |
| --- | --- |
| "We have an indemnity, so we're safe." | Ask who is promising and what they can pay. |
| Capping the whole bill, then looking for carve-outs | Sort into piles first. |
| "It's an injury, so the cap can't apply." | Read the carve-out and check any mandatory rule. |
| Forgetting earlier claims | Subtract cap room already used. |
| "Removing the cap fixes everything." | Check which limit binds: the cap or the money. |
