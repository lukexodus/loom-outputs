## Moving the Exits: The Supplier With One Customer

### Advance Organizer

Tessa runs a 14-person metal shop. It makes one steel bracket, and one company, Halden Appliances, buys every bracket. Halden is about 200 times her size.

The contract is up for renewal. Halden offers $6.80 per bracket, and Tessa hopes for $7.80. She sends a careful four-page memo on rising steel and wage costs. Halden's buyer replies, "Understood. The price is $6.80." The talks stall.

**Goal.** By the end, you can propose moves that change each side's walk-away number, predict which way the zone moves, and write a leverage diagnosis of a case you have not seen.

**What you bring**

- From *The Lease That Would Not Close*: leverage depends on what happens to each side if there is no deal.
- From *Reservation Points and the Zone of Agreement*: your **reservation point** is the worst deal you would still accept. The **zone of possible agreement (ZOPA)** is the range both sides would accept, and its width is the **surplus**.
- From *Reading the Other Side's Exits*: you estimate the other side's limit from what you can observe about their options, and you separate verifiable alternatives from possible bluffs.

Your **BATNA** (best alternative to a negotiated agreement) is what you would actually do if this deal fell through. This unit treats it as something you can *change*.

**When the procedure applies:** someone's fallback can still be changed, and there is time to change it.

> [!question] Entry Prediction  
> Which of these raises the lowest price Tessa should accept?  
> (a) A better cost memo  
> (b) Telling Halden that a pump maker will pay more, when none has offered  
> (c) Getting a written order offer from a pump maker

> [!check]- Answer & Why  
> **Only (c).** Her lowest acceptable price depends on what she gets *without* Halden. A memo does not change that, however logical it is. It might change what Halden believes about her costs, but Halden's own fallback stays the same. An invented offer may also change beliefs, but Tessa still has nowhere new to go. A real offer changes what happens to her if talks fail.

### Conceptual Why + Worked Example

#### Why moving exits works

Each walk-away number comes from a comparison: "this deal" against "what I do instead." Change the "instead," and the number changes. Three kinds of change matter.

- **BATNA improvement** makes your own fallback better.
- **Weakening the other side's alternative** makes their fallback worse, or costlier, compared with dealing with you.
- **Uneven time pressure** exists when each week without agreement hurts one side more than the other, or one side can survive fewer such weeks.

```mermaid
flowchart LR
    A["Improve your own fallback"] --> B["Your walk-away number"]
    C["Weaken their alternative"] --> D["Their walk-away number"]
    E["Cost of each week without a deal"] --> B
    E --> D
    B --> Z["Zone of agreement"]
    D --> Z
    F["Claim with nothing behind it"] -.-> G["Their belief, perhaps"]
    G -.-> H["Price they agree to, if unchecked"]
```

The dotted path is weaker: a claim can sway a price, but it moves neither real walk-away number.

#### The procedure

1. Write both walk-away numbers as they stand today.
2. For each possible move, ask whose fallback it changes.
3. Test that the change is real: can that side actually reach the fallback?
4. Recompute *both* numbers, because a move can have side costs.
5. Add the calendar: what does a gap with no deal cost each side on a given date?

#### Worked example: Tessa and Halden

| Fact (one-year contract, 200,000 brackets) | Amount |
| --- | --- |
| Tessa's cost to make one bracket | $6.00 |
| Her fallback today: odd jobs, earning above costs | $100,000 a year |
| Rival supplier Kestrel's price to Halden | $8.60 |
| Halden's one-time cost to switch (new molds, testing) | $80,000 |

Halden's figures are Tessa's best estimates. In real use, carry a range for them.

**Step 1: Today's numbers.** Tessa's lowest price $p$ must earn at least what her fallback earns:

$$
(p-6)\times 200{,}000 = 100{,}000 \;\Rightarrow\; p = 6.50
$$

Halden's highest price is what Kestrel would really cost: $8.60 plus $80{,}000 / 200{,}000 = 0.40$, giving **$9.00**.

The zone is **$6.50 to $9.00**. *Why this matters:* company size appears nowhere in either calculation. Halden's $6.80 is inside the zone but leaves Tessa only $0.30 \times 200{,}000 = \$60{,}000$ better off than her fallback. Her hoped-for $7.80 is an aspiration, not a limit.

**Step 2: Improve her BATNA.** Tessa spends two months seeking other buyers. A pump maker puts an offer in writing: work on the same machines, earning $260,000 a year above costs. Her shop cannot do both jobs.

Her floor becomes $6 + 260{,}000/200{,}000 = \$7.30$.

*Why:* leaving Halden now costs her much less. The zone narrows to $7.30 to $9.00 and shifts her way. The $6.80 offer is now outside it.

**Step 3: Weaken Halden's alternative.** Tessa adds a rust-proof coating that Kestrel cannot apply. Halden's engineers approve it and make it a requirement for the bracket. It costs Tessa $0.10 per bracket. With Kestrel, Halden would have to pay another firm $0.50 per bracket to coat them.

- Halden's ceiling: $9.00 + 0.50 = \$9.50$
- Tessa's floor: $7.30 + 0.10 = \$7.40$

*Why:* the same Kestrel quote now buys Halden less. The extra cost to Tessa raises her floor a little, so check both ends.

**Step 4: Add the calendar.** Suppose talks fail on the day the contract expires.

|  | Halden | Tessa |
| --- | --- | --- |
| Wait before fallback works | Kestrel needs 16 weeks | Pump work needs 8 weeks |
| Cushion | 6 weeks of stored brackets | Cash for 3 idle weeks |
| Uncovered or idle time that costs money | 10 weeks without brackets | 8 weeks without work |
| Cost per week | $30,000 | $10,000 |
| Total | $300,000, or $1.50 per bracket | $80,000, or $0.40 per bracket |

Tessa's cash runs out before the pump work starts. She arranges a **credit line** (borrowing agreed in advance) to cover the other 5 weeks. Without it, her real fallback would be closing the shop. We ignore the loan fee here.

On expiry day:

- Halden's ceiling: $9.50 + 1.50 = \$11.00$
- Tessa's floor: $7.40 - 0.40 = \$7.00$

*Why:* delay makes both fallbacks worse, so the zone widens. Halden's limit moves much further than Tessa's, so the pressure is uneven in her favor.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 245" width="100%" role="img" aria-label="Zone of agreement after each change (svg_diagram): 6.50 to 9.00 at the start, 7.30 to 9.00 with the pump offer, 7.40 to 9.50 with the coating, 7.00 to 11.00 at expiry">  
<title>Zone of agreement after each change (svg_diagram)</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor">  
<text x="10" y="16" font-weight="bold">Zone of agreement after each change (svg_diagram)</text>  
<text x="150" y="51" text-anchor="end">Start</text>  
<rect x="215" y="38" width="175" height="18" fill="`#4a90d9`" />  
<text x="210" y="51" text-anchor="end">6.50</text>  
<text x="395" y="51">9.00</text>  
<text x="150" y="86" text-anchor="end">+ pump offer</text>  
<rect x="271" y="73" width="119" height="18" fill="`#4a90d9`" />  
<text x="266" y="86" text-anchor="end">7.30</text>  
<text x="395" y="86">9.00</text>  
<text x="150" y="121" text-anchor="end">+ coating</text>  
<rect x="278" y="108" width="147" height="18" fill="`#4a90d9`" />  
<text x="273" y="121" text-anchor="end">7.40</text>  
<text x="430" y="121">9.50</text>  
<text x="150" y="156" text-anchor="end">At expiry</text>  
<rect x="250" y="143" width="280" height="18" fill="`#d9822b`" />  
<text x="245" y="156" text-anchor="end">7.00</text>  
<text x="535" y="156">11.00</text>  
<path d="M180 185H600M180 181V189M250 181V189M320 181V189M390 181V189M460 181V189M530 181V189M600 181V189" stroke="currentColor" fill="none" />  
<g text-anchor="middle">  
<text x="180" y="204">6</text><text x="250" y="204">7</text><text x="320" y="204">8</text><text x="390" y="204">9</text><text x="460" y="204">10</text><text x="530" y="204">11</text><text x="600" y="204">12</text>  
<text x="390" y="228">Price per bracket (USD)</text>  
</g>  
</g>  
</svg>

The diagram shows that leverage is not a fixed trait of "the big company" or "the small shop." It changed with each real action and with the date.

**Step 5: Write the diagnosis.**

> *Today:* Tessa depends heavily on Halden, and her floor is $6.50. *Moves:* a written pump offer and a required coating put the zone at $7.40 to $9.50. *Clock:* at expiry, Halden is more exposed than Tessa, provided her credit line holds. *Unverified:* Kestrel's price and Halden's stock are estimates.

The zone shows which prices are possible. It does not tell you which one they will settle on.

#### Why a claimed offer is not a real one

Go back to before the coating. Tessa asks $7.50, and suppose Halden agrees 4 times in 10 and refuses 6 times in 10. If refused, she walks.

|  | Real pump offer | Invented offer |
| --- | --- | --- |
| Earnings if Halden agrees | $300,000 | $300,000 |
| Earnings if Halden refuses | $260,000 | $100,000 |
| Weighted average | $276,000 | $180,000 |

The words and the odds are identical, yet the results differ by $96,000 on average. A real offer can also be checked, which may improve the odds. A bluff can work sometimes, but when it is called you have only your old fallback. Lying about an offer can also damage trust and may create legal risk, depending on where you are.

### Faded Example

A reorganization moves Priya's department under a new director, Marco. The new org chart puts him above her and gives him sign-off authority over her salary. But Priya is the only person who can run the old billing system. The chart shows who decides inside the company. It does not show who can better afford to lose whom.

All amounts are yearly money-equivalents.

**Step 1 (done).** Priya's outside option is worth $82,000, so that is her floor. Marco's fallback is an outside specialist at $104,000. The specialist starts in 12 weeks, but Priya's notice is only 4 weeks. The 8 uncovered weeks cost $2,000 each, or $16,000. His ceiling is $104{,}000 + 16{,}000 = \$120{,}000$. **Zone: $82,000 to $120,000.**

**Step 2 (done).** Priya gets a written offer worth $95,000. This is BATNA improvement. **Zone: $95,000 to $120,000**, narrower and shifted her way.

> [!question] Complete Steps 3 and 4  
> **Step 3:** Before reopening talks, Marco fully trains a colleague. That colleague could take over at once for a total yearly cost of $100,000, training included. What is the new zone? Which concept is this, and which way does the zone shift?
>
> **Step 4:** Priya then becomes the only expert on the *new* system too. Replacing her would now require the colleague *plus* $18,000 of contractor help. What is the zone now? Which concept is this?

> [!check]- Answer & Why  
> **Step 3: $95,000 to $100,000.** This is Marco improving *his* BATNA. His fallback is cheaper ($100,000 instead of $104,000), and the 8-week gap is gone. The zone narrows and shifts toward Marco. Priya did nothing, yet her leverage fell.
>
> **Step 4: $95,000 to $118,000.** This is weakening his alternative. His ceiling becomes $100{,}000 + 18{,}000$. The zone widens in Priya's favor. Her floor stays put because her outside offer has not changed.

### Boundary Conditions & Failure Modes

**Extra work you would take anyway.** If Tessa could serve the pump maker *and* Halden, the pump earnings would arrive with or without a Halden deal. They would cancel out of the comparison and would not directly raise her floor. Extra cash might still help her survive a delay.

**A fallback you cannot reach.** An offer that expires, needs money you lack, or starts after you would go broke is not a working BATNA.

**A move that traps you.** If Tessa bought costly coating equipment that only Halden's brackets could use, losing Halden would hurt her more. Count the cost of the move and its effect on your own exit before spending.

**The other side moves too.** Halden can refuse the coating requirement, store more brackets, or test Kestrel early. Squeezing a partner at a deadline gives them a strong reason to build an exit before the next round.

**Limits on what you may do.** A secret agreement with Kestrel not to compete is illegal in many countries. Sabotage and false statements are not acceptable ways to weaken an exit.

**No zone left.** If one side's floor rises above the other's ceiling, no price satisfies both. Walking away is then the correct result, provided the numbers are right.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the apology that backfired  
> Brightwell Foods posted an "apology" blaming customers for not reading a label. It now wants to hire Calder, a crisis-communications firm.
>
> - Calder's floor is $40,000, based on other work it could do.
> - Without Calder, Brightwell would handle the crisis itself. It estimates this would leave it $150,000 worse off.
>
> 1. State the zone.
> 2. Brightwell gets a written $70,000 quote from a second firm. That firm starts in 5 days, and each day of waiting costs $6,000. State the new zone.
> 3. Calder's other client then cancels, and Calder's floor falls to $25,000. What happens to the zone, and in whose favor?
> 4. What could Brightwell have arranged before any crisis to remove the waiting cost?

> [!check]- Answer & Why
>
> 1. **$40,000 to $150,000.**
> 2. **$40,000 to $100,000.** The real cost of the second firm is $70{,}000 + 5\times6{,}000$. Brightwell improved its BATNA, so the zone narrowed in its favor.
> 3. **$25,000 to $100,000.** Calder's fallback got worse, so the zone widened in Brightwell's favor. Brightwell may not know this, so it would have to estimate the change.
> 4. **A standby agreement** with a firm that guarantees an immediate start. With the same $70,000 price and no other fee, Brightwell's ceiling would be $70,000. In practice, count any standby fee too.

> [!question] Transfer: write an unaided diagnosis  
> **Memo, 1 May, from Northgate Logistics' operations chief:**  
> "Our reorganization moves dispatch to a new system on 1 June, and every depot has been told. Ibarra Systems, a three-person firm, runs the old system, and its contract ends 31 May. We need Ibarra to stay on and move our records across. We are far bigger, we are about 70% of Ibarra's revenue, and dispatch reports to me, so we hold all the cards. We'll offer a low fee and say another vendor is ready."
>
> **Note:** No vendor is ready. The one firm contacted needs 14 weeks from today to learn the old system.
>
> In under 150 words, cover each side's fallback, the time pressure, one move by each side with its effect on the zone, the proposed claim, and what you would verify.

> [!check]- Answer & Why  
> **Model diagnosis:**  
> "Northgate's size and org chart do not give it a fallback. Without Ibarra, records cannot move until about early August, roughly ten weeks after the contract ends. Ibarra risks losing 70% of revenue, so it is exposed too, but its cash and other work are unknown. Northgate should delay the 1 June date if it can and hire the second firm to start learning now. This improves its BATNA, lowers its ceiling, and narrows the zone its way. Ibarra could sign another client, raising its floor and narrowing the zone its way. Claiming a ready vendor changes neither real number and may be checked. Verify how long Ibarra can last without us and whether the 1 June date can move."
>
> **Score yourself on five points:**
>
> - You did not treat size or reporting line as proof of leverage.
> - You saw pressure on *both* sides and compared it.
> - Each move named a walk-away number and a direction.
> - You separated a real vendor arrangement from a claimed one.
> - You marked unknowns. "70% of revenue" is a reported fact, while "Ibarra is desperate" is an inference. A rival explanation is that Ibarra has savings or another client waiting.

### Retention Anchors

**Decision triggers**

| When you hear | Ask |
| --- | --- |
| "They're bigger, so they have the leverage." | What does each side do without a deal? |
| "We just need a stronger argument." | Does it change a fallback, or only a belief? |
| "Tell them we have another offer." | Do we? What happens if they say "take it"? |
| "There's a deadline." | Whose gap costs more, and who can last longer? |

**Invariants**

| Change | Zone | Favors |
| --- | --- | --- |
| Your fallback gets better | Narrows | You |
| Their fallback gets worse | Widens | You |
| Your fallback gets worse | Widens | Them |
| Their fallback gets better | Narrows | Them |

A delay cost works by making a fallback worse. If one move changes both numbers, apply each change and then recompute.

**Common error traps**

- Treating a hoped-for price as your walk-away number.
- Counting earnings you would get with or without the deal.
- Relying on a fallback you cannot survive long enough to reach.
- Judging leverage once and never checking the calendar again.
