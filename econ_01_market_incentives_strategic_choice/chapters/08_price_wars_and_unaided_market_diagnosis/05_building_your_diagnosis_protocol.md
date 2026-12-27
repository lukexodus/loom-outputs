## Building Your Diagnosis Protocol

### Advance Organizer

**Goal.** Take a case you have never seen and produce a forecast you can defend, without hints.

**When to use this.** Use it whenever a price rule, regulation, pay scheme, job-market change or rival's move appears and someone asks, "What will happen?" In *Four Markets That Surprise Us*, first guesses failed. This procedure slows the guess down.

**Tools you already have**

| Earlier unit | One-sentence refresher |
| --- | --- |
| Winners-and-Losers Ledger | List who gains, who loses, and whether total gains grow or shrink. |
| Pricing or Capping the Harm | A charge or a tradable cap can make people count harm done to others. |
| Regulating Market Power | A rule on a powerful seller can help or hurt, depending on its design. |
| Minimum Wage | Find out how the job market works before predicting job effects. |
| Platform Pay and Rider Flooding | Higher pay can draw in more riders, leaving each with more idle time. |
| Ratings and Certification | Trusted signals can reduce problems caused by hidden quality. |
| Shading and Winner's Curse | Auction bidders adjust bids for the rules and for what winning reveals. |
| Escaping the Price War | Sellers can avoid head-to-head price cuts, for example by being different. |
| Tacit Collusion | Rivals who meet repeatedly may keep prices high without any agreement. |

> [!question] Entry Prediction  
> Two towns pass the same rule: **"To help buyers, a bag of ice may cost no more than $10."**
>
> In both towns, buyers are identical. The most eager buyer would pay $19 for a bag, the next $18, and so on. Costs are identical too. The 1st bag each hour costs $3 to make, the 2nd costs $4, and so on.
>
> - **Town A** has many small stalls, each too small to move the price. It sells 9 bags an hour at $11.
> - **Town B** has one seller. It sells 6 bags an hour at $14.
>
> In each town, do bag sales rise, fall or stay the same?

> [!check]- Answer & Why
>
|  | Town A: many stalls | Town B: one seller |
| --- | --- | --- |
| Before the cap | 9 bags at $11 | 6 bags at $14 |
| With the $10 cap | 8 bags | 8 bags |
| Direction of sales | **Down** | **Up** |
>
> The wording, buyers, costs and cap are the same. Only the number of sellers differs, and the quantity moves in opposite directions.
>
> Notice also that 10 buyers want a bag at $10, but only 8 get one. A cap meant to help buyers does not help all of them.

### Conceptual Why + Worked Example

#### Why the two towns split

**Town A.** A stall makes another bag only if the price covers that bag's cost. The 9th bag costs $11, so a $10 cap stops it from being made.

**Town B.** One seller must lower the price to sell more, and the lower price applies to the earlier bags too.

| Bag | Price needed to sell it | Extra revenue from it | Cost of it | Sell it without a cap? |
| --- | --- | --- | --- | --- |
| 5th | $15 | $11 | $7 | Yes |
| 6th | $14 | $9 | $8 | Yes |
| 7th | $13 | $7 | $9 | No |
| 8th | $12 | $5 | $10 | No |

With a $10 cap, the seller cannot charge the early buyers more than $10 anyway. Up to 10 bags, each extra sale brings in a full $10, with no price cut on earlier bags. So it makes every bag costing $10 or less, which is 8 bags.

**One cap, two kinds of market (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Ice market with a price cap (svg_diagram)</title>  
<line x1="60" y1="360" x2="560" y2="360" stroke="currentColor" />  
<line x1="60" y1="360" x2="60" y2="30" stroke="currentColor" />  
<text x="20" y="20" fill="currentColor">Price (dollars)</text>  
<text x="520" y="390" fill="currentColor">Bags</text>  
<line x1="60" y1="40" x2="540" y2="232" stroke="`#2b7bb9`" stroke-width="2.5" />  
<line x1="60" y1="328" x2="540" y2="136" stroke="`#d9822b`" stroke-width="2.5" />  
<line x1="60" y1="40" x2="460" y2="360" stroke="`#8a5cc2`" stroke-width="2.5" />  
<line x1="60" y1="200" x2="540" y2="200" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="7 5" />  
<text x="545" y="236" fill="currentColor">Demand</text>  
<text x="545" y="134" fill="currentColor">Bag cost</text>  
<text x="545" y="204" fill="currentColor">Cap</text>  
<text x="380" y="300" fill="currentColor">One seller's extra revenue</text>  
<line x1="300" y1="136" x2="300" y2="360" stroke="currentColor" stroke-dasharray="2 4" opacity="0.5" />  
<line x1="380" y1="200" x2="380" y2="360" stroke="currentColor" stroke-dasharray="2 4" opacity="0.5" />  
<line x1="420" y1="184" x2="420" y2="360" stroke="currentColor" stroke-dasharray="2 4" opacity="0.5" />  
<circle cx="300" cy="136" r="5" fill="currentColor" />  
<circle cx="420" cy="184" r="5" fill="currentColor" />  
<circle cx="380" cy="200" r="5" fill="currentColor" />  
<text x="296" y="123" fill="currentColor" font-weight="bold">B</text>  
<text x="416" y="171" fill="currentColor" font-weight="bold">A</text>  
<text x="368" y="219" fill="currentColor" font-weight="bold">C</text>  
<text x="35" y="45" fill="currentColor">20</text>  
<text x="35" y="141" fill="currentColor">14</text>  
<text x="35" y="187" fill="currentColor">11</text>  
<text x="35" y="206" fill="currentColor">10</text>  
<text x="296" y="378" fill="currentColor">6</text>  
<text x="376" y="378" fill="currentColor">8</text>  
<text x="416" y="378" fill="currentColor">9</text>  
<text x="454" y="378" fill="currentColor">10</text>  
</svg>

**A** is Town A before the cap. **B** is Town B before the cap. **C** is where both end up. The smooth lines summarize the bag-by-bag numbers. Under the cap, the one seller's extra revenue is no longer the sloping line: it follows the flat cap up to 10 bags.

The ice case refutes the idea that **one favorite model fits every case**. "Caps cause sales to fall" is right for Town A and wrong for Town B.

#### The four-line protocol

```mermaid
flowchart TD
    C["New case"] --> M["1. MAP: who decides, at which margin?"]
    M --> S["2. SCREEN: spillover, power, information, strategy, or none?"]
    S --> A["3. ADJUST: what do people do next?"]
    A --> F["Forecast, plus winners and losers"]
    F --> V["4. FLIP: which assumption would reverse it?"]
    V --> E{"Does the evidence support that assumption?"}
    E -->|"Yes"| K["Keep the forecast"]
    E -->|"No"| M
    E -->|"Unknown"| U["Report both branches"]
```

**1. Actor-and-margin map.** List each person or firm whose choice could change. For each, name the **margin**, meaning the "one more or one less" choice: one more bag, one more hour, one small price cut. Then say whether its extra benefit or extra cost has changed.

*Why:* rules do not produce outcomes by themselves. People's next choices do.

**2. Market-failure screen.** A **market failure** is a case where individual choices leave possible gains unused or create avoidable losses. Ask all four questions, even after one says yes.

| Screen line | Plain question | Familiar examples |
| --- | --- | --- |
| Spillover | Does a choice help or harm someone who has no say in it? | Pollution, common resources, free riding |
| Power | Can one side move the price or wage by changing how much it trades? | Monopoly, monopsony (a dominant employer) |
| Information | Does one side know or do something the other cannot see? | Adverse selection, moral hazard |
| Strategy | Does my best move depend on what a rival does? | Price wars, collusion, auction bidding |

A "yes" on strategy is a warning to trace the replies, not proof of failure. A price war can hurt sellers and help buyers.

**3. What adjusts next.** Follow the response chain: quantity, quality, queues, entry, exit, side payments and rivals' replies.

*Why:* the first effect changes someone else's incentive, which can undo or reverse it.

**4. Assumptions that flip the forecast.** Name a specific fact which, if different, would reverse your forecast. Then name the evidence that would settle it.

*Why:* this turns "I think prices will rise" into a claim that can be checked. In Town B, the forecast "sales rise" flips if the cap is below $8. At a $6 cap, the seller makes only 4 bags, down from 6.

#### Worked Example: the public price list

All cases from here on are made up.

**Case.** Two feed suppliers sell to farms by private quote. A new rule requires every price to be posted online. Its stated goal is lower prices for farmers.

**Step 1: Map**

| Actor | Margin | What changes |
| --- | --- | --- |
| Farmer | Switch the next order or stay | Comparing prices gets cheaper. |
| Each supplier | Cut the price or hold it | The rival learns of a cut much sooner. |

*Why:* the rule informs **two** audiences, buyers and rivals. Looking only at farmers misses half of the case.

**Step 2: Screen**

- Spillover: no important outside effect appears in the facts.
- Power: yes, there are only two sellers.
- Information: the rule changes who can see prices, and how quickly.
- Strategy: yes, these rivals meet again and again.

*Why:* power and strategy tell you to work out the rival's reply before forecasting a price.

**Step 3: Adjust**

Each supplier compares profits over the next 10 weeks. Weekly profit, in thousands of dollars, is:

- 10 if both hold a high price
- 16 if you cut and your rival has not yet noticed
- 6 once both charge the low price, which then lasts

|  | Weeks before rival notices | Profit if you cut | Profit if you hold | Best choice |
| --- | --- | --- | --- | --- |
| Before the rule | 8 | $8(16)+2(6)=140$ | $10(10)=100$ | Cut |
| After the rule | 1 | $1(16)+9(6)=70$ | $10(10)=100$ | Hold |

*Why:* faster detection shortens the reward for cutting and lengthens the punishment.

**Forecast:** high prices become easier to sustain, so prices rise. Suppliers gain and farmers lose, with no conversation between the suppliers.

**Step 4: Flip**

Suppose public prices make farmers switch in large numbers, so one week of undercutting earns 70 instead of 16. Cutting now earns $70+9(6)=124$, which beats 100. The forecast flips toward **lower** prices.

Evidence to collect: how often farmers switch after a price difference appears.

The stated goal was "lower prices." **A policy's goal does not tell you its effect.** The effect runs through the choices people make under the rule.

### Faded Example

**Case.** A care home is the only employer of aides in a remote town. A new $16 hourly minimum wage aims to raise aides' incomes.

- The 1st aide will work for $9, the 2nd for $10, and so on. All aides are paid the same wage.
- The 1st aide adds $25 of revenue per hour, the 2nd adds $24, and so on.
- Today the home hires 6 aides at $14. A 7th would add $19, but raise the wage bill from $84 to $105, an extra $21.

> [!question] Complete Steps 2 to 4  
> **Step 1, done for you:** The employer decides whether to hire one more aide. Each resident of the town who could work as an aide decides whether to take the job at the offered wage.
>
> **Step 2:** Which screen line is flagged, and why?
>
> **Step 3:** How many aides are hired at the $16 floor? Check both the 8th and 9th aide. Name one non-wage adjustment to watch.
>
> **Step 4:** What level of minimum wage would reverse the direction of the job effect?

> [!check]- Answer & Why  
> **Step 2: Power.** This is monopsony. Hiring one more aide means raising pay for the others too, so the extra cost of hiring is above the wage. The facts show no major spillover, hidden information or rival employer.
>
> **Step 3: 8 aides are hired.** At $16, eight people are willing to work, and each of them adds $16 to the wage bill. The 8th adds $18 of revenue, so hire. A 9th requires $17 for everyone: the bill rises from $128 to $153, an extra $25, while revenue rises only $17. Do not hire.
>
> Jobs rise from 6 to 8 and pay rises from $14 to $16. Watch for cuts in paid breaks, training or schedule flexibility.
>
> **Step 4: A floor above $20 cuts jobs below 6.** At $22, only the first 4 aides add at least $22, so the home hires 4.
>
> **Why it matters:** the best forecast depends on both the market's structure and the size of the rule. With many competing employers and these same numbers, the wage would already be $17, and a $16 floor would do nothing.

### Boundary Conditions & Failure Modes

The protocol organizes reasoning. It cannot supply missing facts.

| Where it can fail | What goes wrong | Repair |
| --- | --- | --- |
| Key facts are unknown | A guess sounds like a result. | State both branches and the fact that decides between them. |
| You need the size of an effect | A direction is mistaken for an amount. | Get data, such as elasticities (how strongly quantity responds to price). |
| The time frame is vague | Early and late effects get mixed. | Forecast each separately. A rent cap may change the housing stock little at first and much more later. |
| The screen is empty | You invent a failure to fit a favorite story. | Accept "none" and use ordinary supply and demand. |
| The screen finds a failure | You assume any fix will help. | Run the protocol again on the fix, including how people might game it. |
| Information is hidden | You assume competition will correct the problem. | Check who leaves as the price changes. A rising premium can drive away low-risk buyers. |

Also keep the ledger separate from the forecast. A voluntary, informed trade can benefit both sides, so it is not automatically "one wins, one loses." A policy can also raise total gains while leaving a particular group worse off.

### Exit Check (Unassisted Problem & Transfer)

Close or cover the material above before starting.

> [!question] Recall the checklist  
> Write the four lines of the protocol from memory.

> [!check]- Answer & Why
>
> 1. **Who** decides, at which margin?
> 2. **What fails:** spillover, power, information, strategy, or nothing?
> 3. **What adjusts** next?
> 4. **Which assumption** would reverse the forecast?
>
> The order matters. You identify choices before predicting outcomes, and you test the forecast before trusting it.

> [!question] Unassisted Problem: bike insurance  
> There are 100 careful parkers and 100 street parkers. An insurer cannot tell them apart, and has no costs apart from paying claims.
>
| Rider type | Average yearly claim cost | Most they will pay |
| --- | --- | --- |
| Careful parker | $40 | $60 |
| Street parker | $200 | $230 |
>
> To make cover affordable, the city caps the yearly price at $120. Buying is voluntary. Run all four lines.

> [!check]- Answer & Why  
> **Map.** Each rider decides whether to buy. The insurer decides whether to keep selling policies.
>
> **Screen.** Information: riders know their parking risk, but the insurer does not. This creates adverse selection, where higher-risk people are more likely to buy.
>
> **Adjust.** At $120, careful parkers will not buy, since they value cover at only $60. Street parkers buy, costing $200 each. The insurer loses $80 per policy and stops selling. Forecast: **no one is covered**.
>
> Without the cap, the price would settle at $200 if competing insurers just break even. Street parkers would be covered and careful parkers would not. The market does not correct the information problem by itself.
>
> **Flip.** If everyone *must* buy, the average claim cost is $120 and the insurer can stay. Everyone is covered. Check whether a mandate exists and is enforced.
>
> **Ledger for the mandate version,** compared with the uncapped market:
>
> - Each careful parker goes from 0 net benefit to $60-120=-60$.
> - Each street parker goes from $230-200=30$ to $230-120=110$.
> - Total net benefit rises from $3,000 to $5,000.
>
> Total gains grow, yet careful parkers lose.

> [!question] Transfer: free downtown parking  
> A town has 100 parking spaces, open 10 hours a day. To help shops, it ends the $2 hourly fee.
>
> - With the fee, 10 workers park all day and shoppers make 450 one-hour visits.
> - Without it, 70 workers would park all day and shoppers would want 600 one-hour visits.
> - Workers arrive first, and shopper visits spread evenly over the day.
>
> Run the protocol. What happens to shopper visits, and what fact would reverse your forecast?

> [!check]- Answer & Why  
> **Map.** Workers choose between parking and another way to travel. Shoppers choose whether to make one more trip.
>
> **Screen.** Spillover: a worker taking a space denies it to someone else. The free spaces become a common resource.
>
> **Adjust.** There are $100\times10=1{,}000$ space-hours (one space for one hour). Workers use $70\times10=700$, leaving 300. Shopper visits **fall from 450 to at most 300**. Some shoppers may circle or go elsewhere.
>
> **Flip.** With 200 spaces, there are 2,000 space-hours. After workers use 700, all 600 shopper visits fit, so visits **rise**. Count how full the spaces are at busy times. An enforced time limit that keeps workers from staying all day could also change the result.
>
> **Why:** "free" lowers the money price, but a space still has an opportunity cost when someone else wants it.

### Retention Anchors

**Memory line:** **Map → Screen → Adjust → Flip.**

**Decision triggers**

| When you notice | Do this |
| --- | --- |
| "This rule will help..." | Set the goal aside and map the choices. |
| One dominant seller or employer | Check the extra revenue or extra hiring cost. |
| Someone outside the deal is affected | Flag spillover. |
| One side cannot see quality, risk or effort | Ask who joins, who leaves and who changes behavior. |
| "My best move depends on theirs" | Trace the rival's reply and later rounds. |

**Invariants**

- Every forecast rests on someone's choice at a margin.
- Every forecast comes with a condition that could overturn it.
- "What happens?" and "Who gains or loses?" are separate questions.

**Error traps**

- **"I know this policy."** The same cap moved ice sales down in one town and up in the other.
- **"The goal says what it does."** Posting prices to help farmers could help suppliers hold prices high.
- **"Helping buyers means helping every buyer."** A capped price is no use to someone who cannot get the product.

Next is the capstone, where you will run these four lines on unseen cases without help.
