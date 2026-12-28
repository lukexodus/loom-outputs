## Your Turn: Copyable Edge or Real Trade-Off?

### Advance Organizer

**Goal:** given a new attacker-versus-incumbent pitch, write down **what a copier would have to give up** and **what evidence would show the edge is not real**.

**What you already have:**

- **Two routes to a wider slice:** a firm gets ahead through lower cost or through higher willingness to pay.
- **Blockbuster and Netflix:** Blockbuster could mail DVDs, but matching Netflix meant hurting its own stores and late-fee income.
- **Benefit-and-barrier test:** a moat needs a benefit *and* something that stops rivals from competing it away.

**When to use this procedure:** someone claims "rivals can't copy us" or "anyone could copy them," and you need to test it.

> [!question] Entry Prediction  
> A startup's main move is a new pricing rule that a big rival could copy in an afternoon. The rival has not copied it in 18 months. Which follows?
>
> (a) The rival will copy soon, because it can.  
> (b) The rival cannot copy, or it would have by now.  
> (c) Neither follows yet.
>
> Pick one, and name the missing information.

> [!check]- Answer & Why  
> **(c).** Being *able* to copy says nothing about whether copying *pays*. Waiting does not prove inability either. The rival may be losing too little to care, may be protecting a profitable business, or may simply be slow.
>
> The missing information is the rival's profit **if it copies** compared with its profit **if it does not**.

---

### Conceptual Why + Worked Example

#### Start with three fights

**Platform: Taobao and eBay China.** A platform is a site or app that connects buyers and sellers. eBay had bought China's leading auction site, so it arrived with the early lead. In 2003 Alibaba launched Taobao and charged sellers no listing or sales fees. eBay's business ran on seller fees and it was slow to match. It lost its lead, and by the end of 2006 it had handed the China site to a joint venture run by a local partner. Fees were one cause among several. Taobao also offered buyer-seller chat and held payments until goods arrived.

**Fund management: Vanguard and high-fee managers.** In 1976 Vanguard offered ordinary savers an index fund, which holds the shares on a market list instead of paying experts to pick them. Rivals could easily have built one. Doing so cheaply would have undercut their own high-fee funds. Over the following decades, savers' money shifted heavily toward low-fee funds, squeezing high-fee managers. Many eventually offered index funds themselves.

**Direct-to-consumer (selling straight to buyers, skipping stores): Casper.** Casper sold mattresses online, compressed into a box. Store-based makers had retailers to protect. New online brands had nothing to protect, and dozens copied the model. Casper kept losing money, listed its shares in 2020, and was taken off the stock market about two years later.

| Fight | Easy to copy technically? | What copying required giving up | Result |
| --- | --- | --- | --- |
| Taobao vs. eBay China | Yes, free is a price setting | eBay's fee income | Attacker gained, incumbent lost |
| Vanguard vs. high-fee managers | Yes | Rich fees on existing funds | Attacker gained, incumbents squeezed slowly |
| Casper vs. new online brands | Yes | Almost nothing for newcomers | Attacker's profits crushed |

#### The two tools

An **imitation-cost audit** is a step-by-step check of what each likely copier must sacrifice to copy an edge, and whether that sacrifice is worth it to them.

A **falsifiable advantage claim** is a statement about an edge that names what you could observe, by when, that would prove it wrong. "Customers love us" cannot be tested this way. "The incumbent will not match our price within two years" can.

```mermaid
flowchart TD
    A["1. Name the edge: lower cost or higher willingness to pay"] --> B["2. For each activity: what must a copier give up?"]
    B -->|"Nothing"| C["Likely just operational effectiveness: expect copying"]
    B -->|"Something real"| D["3. List copiers: incumbents AND newcomers"]
    D --> E{"4. Does copying beat not copying for this copier?"}
    E -->|"Yes"| F["No protection against this copier"]
    E -->|"No"| G["5. Protected for now: find the tipping point"]
    C --> H["6. Write the falsifiable claim"]
    F --> H
    G --> H
```

#### Worked example: FlatNest

All names and figures below are invented for practice.

> **Pitch:** "FlatNest sells your home for a flat fee instead of a percentage. Sellers host their own viewings. Our app is slick and we reply within an hour. HomeCrown, the biggest agency, hasn't copied us in two years, so it can't."

**Step 1: Name the edge.** A lower price, supported by lower cost, because sellers do the viewings.  
*Why:* you cannot test whether an edge can be copied until you know what the edge is.

**Step 2: Sort the activities.**

| Activity | What HomeCrown gives up to copy it | Verdict |
| --- | --- | --- |
| Slick app | Some spending, but no conflict with its business | Operational effectiveness |
| One-hour replies | Some effort, but no conflict | Operational effectiveness |
| Flat fee with seller-run viewings | Commission income and its agents' pay model | Trade-off |

*Why:* doing the same things better matters, but it is not a strategic difference. If rivals can adopt it without giving anything up, expect them to, and expect much of the gain to pass to customers.

**Step 3: List the copiers.** HomeCrown (incumbent) and any new flat-fee broker (newcomer).  
*Why:* they have very different amounts to lose.

**Step 4: Price HomeCrown's choice.** Assume:

- HomeCrown handles 1,000 sales a year and earns $6,000 contribution on each.
- If it does nothing, FlatNest takes 100 of those sales.
- If it adds a flat-fee option, it keeps those 100, but 300 *other* sellers also move to the cheaper option.
- A flat-fee sale earns $3,000 contribution.
- Fixed costs are the same either way, so they can be left out.

| Choice | Calculation | Contribution |
| --- | --- | --- |
| Don't copy | $900 \times 6{,}000$ | $5.4 million |
| Copy | $600 \times 6{,}000 + 400 \times 3{,}000$ | $4.8 million |

Copying loses $0.6 million a year.

*Why compare with "don't copy" rather than with today:* HomeCrown loses the 100 sellers if it sits still. Today's $6.0 million is no longer on offer. The real cost of copying is the 300 sellers who would otherwise have paid full price.

**Step 5: Find the tipping point.** Let $L$ be the number of sellers FlatNest would take if HomeCrown did nothing. Copying breaks even when:

$$
6{,}000 \times (1{,}000 - L) = 6{,}000 \times (700 - L) + 3{,}000 \times (L + 300)
$$

The right side has $700 - L$ full-price sales because $L + 300$ sellers took the flat fee. Solving gives $L = 300$.

- Below 300 leavers, holding back pays.
- Above 300, copying pays.

*Why:* "They haven't copied" describes today's $L$. It does not describe what happens when $L$ grows.

**Step 6: Check newcomers, then write the claim.** A new flat-fee broker has no commission income to lose, so the trade-off does not stop it.

> **Claim:** For the next 24 months, HomeCrown will not offer a general flat-fee option while FlatNest takes fewer than 300 of every 1,000 of its sales, because doing so would cut its contribution.
>
> **I am wrong about the barrier if** HomeCrown launches that option below the tipping point and keeps it for a year.
>
> **I am wrong about the edge if** FlatNest has to cut its fee to fight newer flat-fee brokers, or sellers stop choosing it even though HomeCrown has not copied.

**Verdict:** a real trade-off against HomeCrown, but not yet a moat. The barrier does nothing against newcomers.

---

### Faded Example: PanPost

> **Pitch:** "PanPost sells cookware online, cheaper than Hearthwell's sets in stores. Our checkout takes two clicks. If Hearthwell sells direct at a low price, stores will punish it."

**Given:**

- Hearthwell sells 100,000 sets a year through stores, earning $40 contribution each.
- If it does nothing, PanPost takes 10,000 of those sales.
- If it sells direct, it keeps those 10,000, and 5,000 other store buyers also move online. Each direct set earns $30.
- Angry stores cut shelf space, losing a further 20,000 set sales.
- Fixed costs are unchanged.

**Step 1 (done):** the edge is a lower price from skipping stores.

**Step 3 (done):** copiers are Hearthwell and other online cookware sellers.

> [!question] Fill in Steps 2, 4, 5 and 6
>
> - **Step 2:** What does Hearthwell give up to copy the two-click checkout? To copy direct low-price selling?
> - **Step 4:** Contribution if it does not copy = ______. If it copies = ______.
> - **Step 5:** At what number of PanPost-taken sales, $L$, does copying break even? Assume the 5,000 extra movers and 20,000 lost sales stay fixed.
> - **Step 6:** Name one observation that would show the barrier is weaker than claimed.

> [!check]- Answer & Why  
> **Step 2:** The checkout requires no meaningful sacrifice, so it is operational effectiveness. Direct low-price selling costs store support and some full-margin sales, so it is a trade-off.
>
> **Step 4:**
>
> - Don't copy: $90{,}000 \times 40$ = **$3.60 million**.
> - Copy: direct sales are $15{,}000 \times 30$ = $0.45 million. Store sales are $(100{,}000 - 15{,}000 - 20{,}000) \times 40$ = $2.60 million. The total is **$3.05 million**.
> - Copying is $0.55 million worse.
>
> **Step 5:**
>
> $$
> 40(100{,}000 - L) = 30(L + 5{,}000) + 40(75{,}000 - L)
> $$
>
>
>
> $$
> L \approx 28{,}300
> $$
>
> *Why it matters:* the barrier holds while PanPost stays below roughly this level.
>
> **Step 6:** Any of these would count: stores keep Hearthwell's shelf space after it sells direct, a similar brand goes direct without being punished, or Hearthwell launches direct well below 28,300 and stays with it. Each attacks the *reason* you gave for the barrier.
>
> **Also:** other online sellers have no shelf space to lose. PanPost has no shown protection against them.

---

### Boundary Conditions & Failure Modes

The audit tells you what appears to **pay** under your assumptions. It can mislead in these cases.

| Failure mode | Why the simple audit breaks | What to check |
| --- | --- | --- |
| Newcomer copiers | They have nothing to cannibalize | Run Step 4 for them separately |
| Targeted copy | The incumbent offers the deal only to likely leavers, shrinking the sacrifice | Can it separate those customers? |
| Copier earns elsewhere | It can give your product away to sell a complement | Count profit across its whole business |
| Several years matter | A loss this year may prevent a larger one later | Redo the comparison as $L$ grows |
| Managers don't act as predicted | They may panic, delay, or protect their own bonuses | Treat the result as a forecast, not a certainty |

A trade-off raises the price of copying. It does not make copying impossible. Blockbuster did eventually launch an online service and drop late fees.

**Two tempting shortcuts:**

- **"We were first."** Arriving early is not itself a barrier. You still need to show what stops the next firm.
- **"We have a network effect."** This means a service becomes more useful to users as more people join. It can help, but eBay China shows that an early lead in users can be lost. Check whether people can use two platforms at once, and whether a rival's offer is good enough to move them.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: TutorLoop (no scaffolding)  
> "TutorLoop takes a much smaller fee from tutors than BrightPath does. Our video tool is better too. More tutors bring more students, which brings more tutors, so nobody can catch us."
>
> Invented figures:
>
> - BrightPath has 10,000 bookings a month and keeps $9 contribution on each.
> - If it does nothing, TutorLoop takes 2,000 of them.
> - If it matches the low fee for everyone, it keeps all 10,000 but earns $3 on each.
>
> Run the audit, find the tipping point, and write a falsifiable claim.

> [!check]- Answer & Why  
> **Edge:** a lower fee. The pitch does not yet show how TutorLoop's costs support it, so ask.
>
> **Sort:** the better video tool appears to be operational effectiveness. Matching the fee requires giving up income, so it is a trade-off.
>
> **BrightPath's choice:**
>
> - Don't copy: $8{,}000 \times 9$ = $72,000.
> - Copy: $10{,}000 \times 3$ = $30,000.
> - Copying is $42,000 a month worse.
>
> **Tipping point:** $9(10{,}000 - L) = 30{,}000$, so $L \approx 6{,}667$.
>
> **Newcomers:** another platform can charge a low fee without sacrificing any existing income. The growth loop is not enough on its own, especially if tutors and students can use two apps.
>
> **Sample claim:** "For 18 months BrightPath will not cut its fee for all tutors while TutorLoop takes under about two-thirds of its bookings. I am wrong if it does so and stays there. TutorLoop's edge is not real if many of its tutors move to, or mainly book through, a cheaper newcomer."
>
> **Watch for:** a discount offered only to tutors about to leave. It could defeat TutorLoop far more cheaply than the full match you priced.

> [!question] Problem 2 (transfer): "They can't, or they would have"  
> A startup delivers detergent in refillable containers. After three years it holds under 1% market share, and no major brand has copied it. The founder says this proves they cannot.
>
> Give three different explanations for the lack of copying. For each, name evidence that would support it. Then say what the founder may honestly claim today.

> [!check]- Answer & Why
>
| Explanation | Supporting evidence |
| --- | --- |
| **Not worth it yet:** the threat is too small to justify a response | Brands start trials or launch as refill sales grow |
| **Real trade-off:** refills would damage profitable bottle sales or store relationships | Customers keep moving to refills, yet brands hold back despite a clear loss, and those conflicts can be identified |
| **Already under way:** copying takes time or is being tested quietly | Announced pilots, hiring for delivery roles, small regional launches |
>
> Other sound answers include managers being slow, or brands judging that customers do not want refills at all.
>
> **Honest claim:** "Major brands *have not* copied us." The founder has not shown that they *cannot*. A testable version: "If we reach 5% share within two years, major brands will still not offer home refills, because it would cost them more bottle profit than it saves. A lasting brand launch would prove this wrong." The 5% is a chosen test level, not a calculated tipping point. To calculate one, you need the brands' contribution figures.
>
> Store chains and new startups need their own audit, since their sacrifices differ.

---

### Retention Anchors

**Decision triggers**

| When you hear | Ask |
| --- | --- |
| "Anyone could copy that" | Who, and would it pay them? |
| "Nobody has copied us" | What is their loss from waiting, and what would change it? |
| "We execute better" | What would a rival have to give up to do the same? |
| "We were first" or "We have a network" | What stops the next offer from pulling users away? |

**Invariants**

1. Compare **copy** with **don't copy**, never only with yesterday's profit.
2. Audit incumbents and newcomers separately.
3. Every claim needs a named copier, a reason, a time window, and a result that would prove it wrong.

**Error traps**

- Treating "technically easy" as "will happen."
- Treating "has not happened" as "cannot happen."
- Calling a trade-off against one rival a moat against all rivals.

**One line to keep:** *Who would have to give up what, and what would I see if I were wrong?*
