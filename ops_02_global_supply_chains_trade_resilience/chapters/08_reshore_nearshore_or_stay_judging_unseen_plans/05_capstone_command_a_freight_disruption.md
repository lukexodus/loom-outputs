## Capstone: Command a Freight Disruption

### Advance Organizer

**Goal.** Given a disruption that is still unfolding, you will work out who bears the loss, how large the supply gap could be, and how to move goods to close it. You will then change the plan as new facts arrive.

**What you bring** (one-line refreshers):

- **Insurance, carrier caps, general average:** carriers owe only limited amounts, and cargo owners may have to share the cost of saving a ship.
- **Shock response:** you can wait, reroute, or air-bridge (fly enough goods to last until the slower shipment lands).
- **The first 72 hours:** find out what is hit, how long your stock lasts, and who must act.
- **Sourcing audit:** judge a plan by total cost and weak points, not unit price.

**When this procedure applies:** goods you depend on are delayed, damaged, or cut off, and you must act before all the facts are in.

**Two new tools**

1. **Fact log.** Sort every statement into *known* (confirmed by a named source), *unknown* (a question that matters), or *assumed* (a working guess you will test).
2. **Staged decision with revisit triggers.** Commit now only to what cannot wait. For each later choice, write down what you will watch, the level that changes your plan, the deadline, and the action.

```mermaid
flowchart TD
    A["Disruption news"] --> B["1. Log: known, unknown, assumed"]
    B --> C["2. Place the loss: trade term and named place"]
    C --> D["3. Size the gap: cover vs late arrival"]
    D --> E["4. Choose: wait, reroute, air-bridge, split"]
    E --> F["5. Commit what cannot wait and set triggers"]
    F --> G{"New fact or deadline?"}
    G -- "No" --> H["Keep watching"]
    H --> G
    G -- "Yes" --> B
```

> [!question] Entry Prediction  
> A ship carrying your computer chips catches fire. You have 24 days of stock, the ship was due in 10 days, and the cargo is insured. A colleague says: "The shipping line and the insurer will cover us. Let's wait a week and then decide." What is wrong with this?

> [!check]- Answer & Why  
> There are two errors.
>
> - **Money is not parts.** The carrier's liability is limited and has defences. Standard cargo insurance excludes losses caused by delay. A stopped production line is usually your own loss.
> - **Waiting has a deadline.** Some responses take weeks to deliver. If you wait without knowing the last day each one can still work, options expire unnoticed. Waiting is sound only when you know what you are waiting for and by when.

---

### Conceptual Why + Worked Example

#### The situation

You make motor controllers. Each uses one **power module**, a packaged set of semiconductor switches.

| Fact | Value |
| --- | --- |
| Shipment at sea | 4,000 modules at $50 each, packed 20 per carton |
| Trade term | FCA Penang carrier terminal, Incoterms 2020 |
| Stock on hand | 2,400 modules |
| Use | 100 per day, every day |
| Lost margin if the line stops | $120 per controller |
| Supplier's finished stock | 1,000 modules, can fly now (5 days door to door) |
| New production | 14 days to make, then 5 days by air or 32 by sea |

**Day 0:** the carrier reports an engine-room fire. Your shipment was due on Day 10.

#### Step 1: Start the fact log

*Why first:* early reports mix facts with guesses. If a guess gets treated as a fact, nobody goes back to check it.

| Item | Status | Who can settle it |
| --- | --- | --- |
| Fire on board; our container is on that ship | Known | Carrier notice, bill of lading |
| Condition of our container | **Unknown** | Carrier, salvage crew |
| New arrival date | **Unknown** | Carrier, freight forwarder |
| Cargo arrives between Day 30 and Day 45 if sound | **Assumed** | Test at the next carrier report |
| Supplier's 1,000 modules are really available | Assumed until confirmed in writing | Supplier, today |

#### Step 2: Place the loss

*Why:* the trade term tells you whose goods were at risk. Paying an invoice, holding title, and bearing risk are separate questions.

Under **FCA**, risk passed to you when the seller handed the goods to your carrier in Penang. Damage at sea is your risk, and you still owe the seller under your payment terms.

| Possible cost | Who is likely to absorb it | Why |
| --- | --- | --- |
| Damaged modules | You, then your cargo insurer | Covered subject to policy wording |
| General average share | You, then your cargo insurer | Cargo helps pay for saving the voyage |
| Claim against the carrier | Possibly recovers nothing | Common sea-carriage rules excuse fire unless the carrier itself was at fault |
| Air freight to avoid stoppage | Largely you | It is a response to delay |
| Lost margin | You | Cargo insurance excludes delay; any business-interruption cover is a separate policy with its own conditions |

If **general average** is declared, your cargo will not be released until you give security, usually a guarantee from your insurer. A sound container can therefore still be stuck.

#### Step 3: Size the gap

Let $C$ be the last day your supply covers and $A$ the day replacement goods arrive (usable the next morning). The gap in days is

$$
G = A - C \quad (\text{zero if negative})
$$

Stock covers $C = 2{,}400 / 100 = 24$ days.

- **Best case**, $A = 30$: gap of 6 days, or 600 modules.
- **Late case**, $A = 45$: gap of 21 days, or 2,100 modules.
- **Container lost:** the gap stays open until replacements are made and shipped.

One stopped day costs $100 \times \$120 = \$12{,}000$.

#### Step 4: Choose the first move

Fly the supplier's 1,000 modules now.

Air freight bills the greater of actual and volumetric weight. Each carton weighs 22 kg and fills 0.15 m³. At 167 kg per m³, its volumetric weight is about 25 kg, so you pay for 25 kg.

$$
50 \text{ cartons} \times 25 \text{ kg} \times \$8 = \$10{,}000
$$

*Why commit immediately:* even the best case is 600 modules short, so the move is needed whenever the original arrives. It protects at least 6 days, worth $72,000. It also moves $C$ from 24 to **34**.

#### Step 5: Set the triggers

The **last safe order date** for a response with lead time $L$ is

$$
D_{\text{latest}} = C - L
$$

For new production flown in, $L = 14 + 5 = 19$, so $D_{\text{latest}} = 34 - 19 = \textbf{Day 15}$. Sea takes $14 + 32 = 46$ days and cannot arrive before cover ends.

| Watch | Trigger | Deadline | Action |
| --- | --- | --- | --- |
| Container condition | Damaged or unreachable | Day 7 report | Reorder all 4,000; fly enough to bridge until sea stock lands |
| Arrival estimate | Later than Day 34 | Day 15 at latest | Order the late-case gap by air |
| No usable report | Still unknown on Day 10 | Day 10 | Treat as lost and order |
| Release security | Not accepted | Day 20 | Escalate to insurer and forwarder |

Every "unknown" now has a default action, so silence cannot freeze the plan.

#### Step 6: Revisit when facts arrive

**Day 7:** the container is reported undamaged. General average is declared. Estimated usable arrival is Day 38 to 45.

Update the log: condition moves from unknown to **known (reported)**. Arrival is still **assumed**. Send the insurer's guarantee now.

The late-case gap is $45 - 34 = 11$ days, or 1,100 modules. Place that order today. It arrives about Day 26.

$$
55 \text{ cartons} \times 25 \text{ kg} \times \$8 = \$11{,}000
$$

*Why plan for Day 45:* if the ship arrives on Day 38, you hold 700 extra modules ($35,000). Carrying them for 30 days at 25\% a year costs about $720. One unplanned stopped day costs $12,000.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 230" width="100%" role="img" aria-label="Cover timeline (svg_diagram): stock covers to day 24, first air bridge to day 34, second air order to day 45, original ship expected day 38 to 45" font-family="sans-serif" font-size="12">  
<title>Cover timeline (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="230" fill="`#ffffff`" />  
<text x="10" y="18" fill="`#111111`" font-weight="bold">Cover timeline (svg_diagram)</text>  
<text x="60" y="52" fill="`#111111`">Parts that keep the line running</text>  
<rect x="60" y="60" width="336" height="32" fill="`#bcd4ea`" stroke="`#333333`" />  
<rect x="396" y="60" width="140" height="32" fill="`#f6d59a`" stroke="`#333333`" />  
<rect x="536" y="60" width="154" height="32" fill="`#cfe5c2`" stroke="`#333333`" />  
<text x="228" y="81" text-anchor="middle" fill="`#111111`">Stock on hand (to Day 24)</text>  
<text x="466" y="81" text-anchor="middle" fill="`#111111`">Air 1 (to Day 34)</text>  
<text x="613" y="81" text-anchor="middle" fill="`#111111`">Air 2 (to Day 45)</text>  
<text x="584" y="131" text-anchor="end" fill="`#111111`">Original ship, Day 38 to 45</text>  
<rect x="592" y="116" width="98" height="22" fill="`#e6e6e6`" stroke="`#333333`" stroke-dasharray="4 3" />  
<line x1="60" y1="170" x2="690" y2="170" stroke="`#333333`" stroke-width="2" />  
<line x1="158" y1="100" x2="158" y2="170" stroke="`#333333`" stroke-dasharray="3 3" />  
<line x1="270" y1="100" x2="270" y2="170" stroke="`#b00020`" stroke-width="2" stroke-dasharray="3 3" />  
<text x="158" y="190" text-anchor="middle" fill="`#111111`">Day 7: report</text>  
<text x="270" y="190" text-anchor="middle" fill="`#b00020`">Day 15: last order</text>  
<text x="60" y="190" text-anchor="middle" fill="`#111111`">Day 0</text>  
<text x="536" y="190" text-anchor="middle" fill="`#111111`">Day 34</text>  
<text x="690" y="190" text-anchor="middle" fill="`#111111`">Day 45</text>  
</svg>

#### Why staging beats a single decision

Suppose the original becomes usable after Day 41.

| Approach | Stopped days | Lost margin plus air freight |
| --- | --- | --- |
| Wait for the ship | 17 | $204,000 |
| Fly 1,000 on Day 0, never revisit | 7 | $94,000 |
| Staged plan with triggers | 0 | $21,000 |

The second row made a good first move and still lost, because one decision cannot absorb later facts.

The staged plan still leaves you $21,000 of air freight that you should not expect anyone to repay. Insurance may meet the general average share, but **it does not make the business whole**.

This also extends the Suez lesson: the length of the ship's trouble is not the length of yours. Your gap depends on your cover, release, and replacement times.

---

### Faded Example

> [!question] Complete the missing steps  
> **Case.** You buy 3,000 control boards at $40 each, **CIF Hamburg**, shipped from Shanghai. The seller bought only the minimum cover the term requires. A storm washes your container overboard.
>
> You hold 900 boards, use 60 per day, and lose $5,400 per stopped day. The seller has no finished stock. New boards take 10 days to make, then 6 days by air or 35 by sea. Air costs $4 more per board than sea. You learn all this and order on Day 0.
>
> **Step 1, log (done).** Known: container lost. Assumed: the 10-day production time holds. Unknown: air space available.
>
> **Step 2, place the loss (yours).** Who bore the risk? Does the insurance pay? Must you still pay the seller?
>
> **Step 3, size the gap (started).** Cover is $900/60 = 15$ days. Air replacement arrives on Day ___, leaving a gap of ___ day(s).
>
> **Step 4, split the order (yours).** Sea goods arrive on Day 45. How many boards must fly to cover the wait, and how many can sail?
>
> **Step 5, trigger (yours).** If the sea shipment may be late, what is the last day to order more boards by air?

> [!check]- Answer & Why  
> **Step 2.** You bore the risk from the moment the boards were on board in Shanghai. The seller paying freight to Hamburg did not move that point. CIF requires only limited cover by default (Institute Cargo Clauses C), which **does not include washing overboard**. Unless the contract bought wider cover, expect no payment from that policy. The carrier may also have a sea-peril defence. You still owe the seller for the goods.
>
> **Step 3.** Air arrives Day 16, so the gap is $16 - 15 = 1$ day. No order placed today can prevent it with these options. Look for stock elsewhere.
>
> **Step 4.** Flown boards are usable from Day 17 and must last through Day 45. That is 29 days, or $29 \times 60 = 1{,}740$ boards by air and **1,260 by sea**. The air premium is $1{,}740 \times \$4 = \$6{,}960$. Sending everything by sea would stop the line for 30 days ($162,000). Flying everything would add $5,040 and avoid no extra stopped days.
>
> **Step 5.** Current supply ends on Day 45 and more air stock takes 16 days, so $D_{\text{latest}} = 45 - 16 = $ **Day 29**. Trigger: "If on Day 29 the sea arrival estimate is later than Day 45, order the extra days by air."
>
> **Lesson.** "The seller paid freight and insurance" says nothing about *which point* risk passed or *which events* are covered.

---

### Boundary Conditions & Failure Modes

**The procedure gives wrong answers when its inputs are wrong.**

| Failure | What happens | Repair |
| --- | --- | --- |
| Reading the term without its named place | Risk is assigned to the wrong party | Read the rule, place, version, and contract together |
| Treating an estimate as known | The trigger never fires | Keep it under "assumed" with a test date |
| Using only the average arrival | The line stops in the late case | Size for a credible late case |
| Assuming air space and rates hold | Many firms bridge at once; quotes rise or expire | Confirm capacity, and keep a fallback |
| Stoppage cost is small | Air costs more than the delay | Compare, then wait |

**Three tempting shortcuts after a disruption**

- **"We have two suppliers, so we're safe."** Both may buy from one tier-2 chip plant. A single fire, such as the one at a Renesas chip factory in Japan in 2021, can affect many customers downstream. Trace shared sub-tiers before counting a backup.
- **"The cheapest supplier is still cheapest."** Unit price omits expediting, carrying cost, and stopped days. Compare total cost of ownership.
- **"Bring it home and the risk goes away."** A domestic plant may still need the same imported input. It can also add local concentration and ramp-up fragility.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> You buy sensor chips from Kaohsiung on **DAP your Lyon warehouse**. The ship carrying them runs aground on Day 0, and general average is declared.
>
> - Stock: 1,400 chips. Use: 70 per day. Stoppage cost: $14,000 per day.
> - Original shipment: usable arrival estimated between Day 35 and Day 50.
> - A distributor can deliver 700 chips on Day 3 at $9 extra each.
> - The supplier can make more in 12 days and fly them in 4.
>
> Produce: (a) a three-line fact log, (b) who bears the risk to the shipped goods, (c) the late-case gap with and without the distributor chips, (d) your Day 0 commitments, (e) the last safe order date and two revisit triggers.

> [!check]- Answer & Why  
> **(a)** Known: ship aground, general average declared. Unknown: condition of the chips and whether the seller will replace them. Assumed: usable arrival between Day 35 and Day 50.
>
> **(b)** The **seller** bears the risk until the goods reach Lyon ready for unloading. Raise replacement and general average with the seller at once. Compensation for lateness depends on the sales contract, not the Incoterms rule. Your production gap still needs action while that is discussed.
>
> **(c)** Without the distributor: $50 - 20 = 30$ days. With it: cover becomes 30 days, so the gap is $50 - 30 = 20$ days, or 1,400 chips.
>
> **(d)** Buy the 700 distributor chips for a $6,300 premium. Even with an early arrival, they prevent 10 stopped days ($140,000). The early case remains 5 days short, so also order at least **350** new chips now. Confirm who pays.
>
> **(e)** $D_{\text{latest}} = 30 - 16 = $ **Day 14**. Example triggers:
>
> - "If by Day 14 the estimate is later than Day 35, order enough to cover through that estimate." For Day 50, that is up to 1,050 chips beyond the first 350.
> - "If by Day 7 the chips are reported damaged, or their condition is still unknown, treat them as lost and require or order full replacement."
>
> If lost, replacement must cover demand until it arrives. The Day 50 estimate no longer applies.

> [!question] Transfer: a disruption with no damaged cargo  
> Your two module suppliers both buy a circuit base material from one plant, which has just burned.
>
> - Your module stock lasts 30 days.
> - The plant estimates 10 to 20 weeks to restart.
> - Qualifying another material maker takes 16 weeks.
> - After material is available, making and flying modules takes 19 days.
>
> A director says: "We have two suppliers. If they fail, we should reshore module assembly." What do you do?

> [!check]- Answer & Why  
> **Place the loss.** No goods of yours were damaged in transit. Your trade term does not assign this upstream factory loss, and neither your carrier nor your cargo insurance should be counted on. Check supply contracts and any separate business-interruption policy.
>
> **Size the gap.** Earliest: $10 \times 7 + 19 = 89$ days, a 59-day gap. Late case: use whichever source is ready first, 16 weeks or 20 weeks. That gives $16 \times 7 + 19 = 131$ days, a **101-day gap**. This assumes qualification succeeds on time. If it fails, it is $20 \times 7 + 19 = 159$ days, a 129-day gap.
>
> **Log.** Unknown: stock held by each supplier or distributor, which could extend your cover. Assumed: restart and qualification dates.
>
> **Act now.** Start qualification, since delaying it pushes recovery back. Secure existing stock, allocate scarce modules to the most important orders, and check for design substitutes. Faster freight can shorten only the transport part, not the wait for material.
>
> **Triggers.** For example: "At each weekly report, if restart moves past Day 112, commit fully to the alternative" and "If suppliers' confirmed stock changes, recompute the gap and reallocate."
>
> **The director's claim.** The two suppliers fail together because of a shared tier-2 source. A new assembly plant at home would need the same material, so it does not close this gap.

---

### Retention Anchors

**Decision triggers**

- News of a disruption → open the fact log.
- "Who pays?" → rule, named place, contract, then policy wording.
- "Can we wait?" → compute $C - L$ for each response.
- A move needed in every plausible case → make it now.
- A new fact or a deadline → run the loop again.

**Invariants**

- Gap = arrival day minus cover.
- Paying freight is not the same as bearing risk.
- Compensation money does not replace a missing part.
- Every unknown needs a date and a default action.

**Error traps**

- Deciding once and never revisiting.
- Expecting the carrier or insurer to restore lost margin.
- Counting two suppliers that share one source as independent.
- Calling a cheap or domestic option safe without tracing what it depends on.
