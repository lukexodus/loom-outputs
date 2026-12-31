## Reservation Points and the Zone of Agreement

### Advance Organizer

Amir is a consultant. Beth's firm wants one week of his work. Both are polite, prepared and willing to compromise. They trade numbers for two weeks, and the deal dies.

Nobody was rude or confused. This unit shows how to tell, with subtraction, whether a deal was ever there to find.

**Goal.** Given the facts on each side, you will:

1. Work out each side's walk-away number.
2. Check whether the two numbers leave room for a deal.
3. Compute what each side gains at any price.

**What you need.** One refresher: your **BATNA** (best alternative to a negotiated agreement) is the best thing you would actually do if this deal fell through.

**When this applies.** Use it when two sides must agree on a number, such as a price, a rent, a salary or a fee. It also applies inside reorganizations and public crises, whenever someone can stay or leave.

> [!question] Entry Prediction  
> Another client will pay Amir $6,000 for the same week. Beth can have her own staff do the job, equally well, for a total cost of $4,500.
>
> Amir first asks for $7,500. Beth first offers $4,000.
>
> Predict: if both "meet in the middle," does that save the deal? Write your reason before opening the answer.

> [!check]- Answer & Why  
> **No.** The middle is $5,750.
>
> - Beth would pay $1,250 more than doing the job in-house (5,750 − 4,500).
> - Amir would earn $250 less than from his other client (6,000 − 5,750).
>
> Splitting the difference gives a price that is bad for **both**. Beth should not pay more than $4,500, and Amir should not accept less than $6,000. No number satisfies both. Two reasonable people can correctly end with no deal.

### Conceptual Why + Worked Example

#### Why there is a walk-away number at all

In ch00.it02, you compared two job offers with doing nothing, scored each in money, and measured the **gain over a fallback**. Now run that comparison backward. Instead of asking "How much do I gain at this price?", ask "At what price is my gain exactly zero?"

That price is your **reservation point**: the worst price that is still no worse than your BATNA.

- For a **buyer**, it is the **most** you would pay.
- For a **seller**, it is the **least** you would accept.

It comes from what you can do elsewhere. It does not come from what you hope for or what you say first.

| Number | The question it answers | Where it comes from |
| --- | --- | --- |
| Opening offer (the first number said aloud) | "Where do I start talking?" | A choice about what to say |
| Aspiration | "What would I love to get?" | Your hopes |
| **Reservation point** | "Past what number am I better off leaving?" | **Your BATNA** |

The price of your BATNA is often not the whole story. You may also face a **switching cost**, which is what you pay just to move to the alternative: moving fees, training, setup time.

#### The procedure

```mermaid
flowchart TD
    A["1. Name each side's BATNA"] --> B["2. Score that BATNA in money,<br/>including the cost of switching to it"]
    B --> C["3. Find the price where deal and BATNA<br/>come out equal: the reservation point"]
    C --> D{"4. Is the buyer's maximum at least<br/>the seller's minimum?"}
    D -->|Yes| E["A zone exists, from the seller's<br/>minimum to the buyer's maximum"]
    D -->|No| F["No price works:<br/>both do better walking away"]
    E --> G["5. At a chosen price, subtract<br/>to find each side's gain"]
```

#### Worked example: the bakery lease

*(An invented case.)* A bakery and its landlord are discussing a new 24-month lease. The bakery opens at **$3,200** a month. The landlord opens at **$4,600**. The talks look hopeless.

**The bakery's facts.** If it leaves, it will rent a space across town for $3,000 a month. Moving and refitting cost $24,000 once. Fewer people walk past the new space, which means $200 less profit each month.

**The landlord's facts.** If the bakery leaves, a new tenant will pay $4,000 a month. The space will sit empty for the first 3 of the 24 months, and preparing it costs $6,000.

**Step 1: Bakery's reservation point (the buyer of space).**

| Cost of leaving, per month | Amount | Why it counts |
| --- | --- | --- |
| New rent | 3,000 | The price of the alternative |
| Moving: 24,000 ÷ 24 months | 1,000 | A switching cost, spread over the lease |
| Lost profit | 200 | The alternative is worse in this way |
| **Total** | **4,200** |  |

Staying at any rent below $4,200 beats leaving. So the bakery's maximum is **$4,200**. The moving cost *raises* this number, because it makes leaving more painful.

**Step 2: Landlord's reservation point (the seller of space).**

- Rent from the new tenant: 21 months × 4,000 = 84,000
- Minus preparation: 84,000 − 6,000 = 78,000
- Per month over the same 24 months: 78,000 ÷ 24 = **3,250**

The landlord's minimum is **$3,250**, not $4,000. The empty months and preparation make replacing the bakery less attractive than the new rent suggests. Both sides are measured over 24 months so that the numbers can be compared.

**Step 3: Look for the overlap.** The **zone of possible agreement (ZOPA)** is the range of prices that leaves neither side worse off than walking away. Here it runs from $3,250 to $4,200.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 210" role="img" style="width:100%;height:auto" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Bakery lease number line (svg_diagram): zone of agreement, opening offers and surplus</title>  
<text x="360" y="20" text-anchor="middle" font-weight="bold">Lease number line (svg_diagram), monthly rent: zone 3,250 to 4,200</text>  
<rect x="129" y="108" width="338" height="44" fill="`#2a9d8f`" fill-opacity="0.25" stroke="`#2a9d8f`" />  
<line x1="30" y1="130" x2="690" y2="130" stroke="currentColor" stroke-width="2" />  
<text x="80" y="57" text-anchor="middle">Bakery opens 3,200</text>  
<line x1="111" y1="65" x2="111" y2="130" stroke="currentColor" stroke-dasharray="4 3" />  
<circle cx="111" cy="130" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="609" y="57" text-anchor="middle">Landlord opens 4,600</text>  
<line x1="609" y1="65" x2="609" y2="130" stroke="currentColor" stroke-dasharray="4 3" />  
<circle cx="609" cy="130" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="191" y="84" text-anchor="middle">Landlord gains 350</text>  
<path d="M129 100 V93 H252 V100" fill="none" stroke="currentColor" />  
<text x="360" y="84" text-anchor="middle">Bakery gains 600</text>  
<path d="M254 100 V93 H467 V100" fill="none" stroke="currentColor" />  
<line x1="129" y1="108" x2="129" y2="158" stroke="currentColor" stroke-width="3" />  
<line x1="467" y1="108" x2="467" y2="158" stroke="currentColor" stroke-width="3" />  
<circle cx="253" cy="130" r="6" />  
<text x="129" y="175" text-anchor="middle">Landlord's minimum</text>  
<text x="129" y="192" text-anchor="middle" font-weight="bold">3,250</text>  
<text x="253" y="175" text-anchor="middle">Price</text>  
<text x="253" y="192" text-anchor="middle" font-weight="bold">3,600</text>  
<text x="467" y="175" text-anchor="middle">Bakery's maximum</text>  
<text x="467" y="192" text-anchor="middle" font-weight="bold">4,200</text>  
</svg>

Both opening offers fall **outside** the zone. The opening offers are far apart, yet $950 of room sits between the two reservation points. An opening offer is not a reservation point.

**Step 4: Compute each side's surplus.** **Surplus** is how much better off a side is at the agreed price than at its reservation point. It is your gain over a fallback, read off the number line.

With $R_B$ as the buyer's maximum, $R_S$ as the seller's minimum and $P$ as the price:

$$
\text{buyer's surplus} = R_B - P \qquad \text{seller's surplus} = P - R_S
$$

Suppose they agree on $3,600:

- Bakery: 4,200 − 3,600 = **600** a month (14,400 over the lease)
- Landlord: 3,600 − 3,250 = **350** a month (8,400 over the lease)
- Check: 600 + 350 = **950**, the full width of the zone

**Why the check works.** Adding the two formulas cancels $P$, leaving $R_B - R_S$. The price does not change the total surplus. It only decides who gets how much. A deal can be good for both and still be worth arguing over, because each extra dollar of rent moves one dollar of surplus from the bakery to the landlord.

### Faded Example

*(An invented case.)* A company reorganizes. Priya, a data analyst, gets a new reporting line and a new weekend on-call duty. Her pay does not change. Her new manager has sign-off authority for salaries up to $105,000.

Count one year. Here Priya sells her work and the company buys it.

- **Priya's alternative:** an outside job paying $108,000. Changing jobs would cost her $6,000 once.
- **On-call duty:** to Priya, it makes staying worth $5,000 less per year.
- **Company's alternative:** hire a replacement at $112,000, plus $18,000 once for recruiting and training. Assume the replacement does the same work, including on-call.

**Step 1 (done for you).** Leaving is worth 108,000 − 6,000 = 102,000. Staying at salary $P$ is worth $P - 5{,}000$. Setting them equal gives $P = 107{,}000$. Priya's minimum is **$107,000**.

> [!question] Fill in Steps 2 to 5  
> 2. The company's reservation point is ______.  
> 3. The ZOPA runs from ______ to ______.  
> 4. At $115,000, the company's surplus is ______ and Priya's is ______.  
> 5. The manager offers the most she can sign, $105,000. What happens, and what did the reorganization have to do with it?

> [!check]- Answer & Why  
> **2. $130,000** (112,000 + 18,000). This is the company's maximum. Recruiting and training are switching costs, so they raise what the company should be prepared to pay to keep her.
>
> **3. $107,000 to $130,000**, a width of $23,000.
>
> **4.** Company: 130,000 − 115,000 = **$15,000**. Priya: 115,000 − 107,000 = **$8,000**. They add to 23,000.
>
> **5.** Priya does better by leaving, since $105,000 is $2,000 below her minimum. A zone exists for the *company*, but this manager cannot reach it alone. She needs approval from someone higher.
>
> Without the on-call duty, Priya's minimum would have been $102,000, and $105,000 would have worked. The reorganization changed no salary, yet it moved her walk-away number past the manager's limit. The new organization chart shows who she reports to. It does not show what it takes to keep her.

### Boundary Conditions & Failure Modes

**A zone means a deal is possible, not certain.** Two sides can overlap and still fail to agree, for example if each insists on taking nearly all the surplus.

**No zone means no price will work.** A more eloquent argument does not move a number that rests on what someone can do elsewhere. What can move it is a change in the facts, or proof that the calculation used a wrong one.

**Switching costs have a direction.** Ask when you would pay the cost.

| You pay the cost only if you... | Buyer's maximum | Seller's minimum |
| --- | --- | --- |
| Walk away | Goes up | Goes down |
| Take this deal | Goes down | Goes up |

**The money score may be incomplete.** Someone may refuse a price inside your computed zone because accepting would feel humiliating or would set an example for others. Before calling them irrational, consider that rival explanation: something that matters to them is missing from your numbers.

**The person at the table may have a lower or higher limit than the organization.** Check sign-off authority separately, as with Priya's manager.

**More terms or more parties need more work.** One number line holds every other term fixed. If the lease length changes, recompute both limits. If three parties must all agree, each one has to do at least as well as its own BATNA.

**You will not always know both sides' facts.** This unit hands them to you. The next unit, *Reading the Other Side's Exits*, takes up what to do when you can see only your own.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The delivery van  
> Marco is selling a van. A dealer would pay him $14,000, but getting the van to the dealer costs $500.
>
> Dana wants to buy it. Her best alternative is a similar van for $17,000. That one needs $1,200 of shelving (Marco's already has it) and $300 of travel to collect.
>
> Marco asks $19,500. Dana offers $13,000.
>
> a) Find both reservation points and the ZOPA.  
> b) Find each surplus at $16,000.  
> c) Before they agree, a neighbor offers Marco $19,000 cash, with no costs, and Marco trusts the offer. What changes?

> [!check]- Answer & Why  
> **a)** Marco's minimum is 14,000 − 500 = **$13,500**. Dana's maximum is 17,000 + 1,200 + 300 = **$18,500**. The ZOPA is $13,500 to $18,500. Both opening offers lie outside it, which does not rule out a deal.
>
> **b)** Marco: 16,000 − 13,500 = **$2,500**. Dana: 18,500 − 16,000 = **$2,500**. The total matches the width of $5,000. The equal split comes from this particular price and is not a rule.
>
> **c)** Marco now has a better BATNA, so his minimum is **$19,000**. It exceeds Dana's maximum by $500. **The zone is gone.** Neither person became less reasonable. The facts behind one limit changed.

> [!question] Transfer: The statement after the outage  
> *(An invented case.)* A software company (the seller) charges a client $10,600 a month. A 12-month renewal is due.
>
> - **Client's alternative:** a competitor at $9,000 a month, plus $24,000 once to move.
> - **Seller's alternative:** a waiting customer who would pay $10,500 a month for the same server space, after $6,000 once for setup.
>
> Then a major outage occurs. The seller publicly states that its systems "performed as designed." The client now judges the chance of another major outage in the coming year as 4 in 10 with the seller and 1 in 10 with the competitor. An outage would cost the client $60,000. Assume at most one per year. Before the statement, the client saw the two companies as equally risky.
>
> a) Was there a ZOPA before? Is there one after?  
> b) The seller offers 10% off. Does that save the renewal?  
> c) What kind of action could reopen the zone?

> [!check]- Answer & Why  
> **a) Before:** the client's maximum is 9,000 + 24,000 ÷ 12 = **$11,000**. The seller's minimum is 10,500 − 6,000 ÷ 12 = **$10,000**. The ZOPA is $10,000 to $11,000.
>
> **After:** use the weighted average of outage costs.
>
> - Seller: 4/10 × 60,000 = 24,000 a year
> - Competitor: 1/10 × 60,000 = 6,000 a year
>
> Staying now carries 18,000 more risk a year, or 1,500 a month. The client's maximum falls to 11,000 − 1,500 = **$9,500**. That is below $10,000, so there is **no ZOPA**.
>
> **b) No.** The new price is $9,540. It is still $40 above the client's maximum and $460 below the seller's minimum. It is a costly offer that satisfies neither side.
>
> **c)** Something that changes a number in the calculation. For example, a repair that the client can check might lower its judged chance from 4 in 10 to 2 in 10. The extra risk would then be 12,000 − 6,000 = 6,000 a year, or 500 a month. The client's maximum becomes **$10,500**, and a zone from $10,000 to $10,500 returns.
>
> The communication lesson: in this case, the client read the statement as a sign that the problem would not be fixed. Words can move a walk-away number by changing what the listener expects to happen.

### Retention Anchors

**Decision triggers**

- "We're so far apart": compare the **reservation points**, not the opening offers.
- "Let's split the difference": first check that the middle falls inside the zone.
- "They just need to hear our reasoning": ask what they can do if they leave.
- "Nothing about their pay changed": ask what else changed about staying.

**Invariants**

- A reservation point is where the deal and the BATNA come out equal.
- A ZOPA exists when the buyer's maximum is at least the seller's minimum. If the two are equal, the zone is a single price with zero surplus.
- Inside the zone, buyer's surplus plus seller's surplus equals the zone's width.

**Common error traps**

- Treating the opening offer or the hoped-for price as the walk-away number.
- Forgetting switching costs, or moving the number in the wrong direction.
- Comparing amounts over different time spans, such as a one-time fee against a monthly rent.
- Assuming that two reasonable sides must have a deal available.
- Treating one manager's signing limit as the whole organization's reservation point.
