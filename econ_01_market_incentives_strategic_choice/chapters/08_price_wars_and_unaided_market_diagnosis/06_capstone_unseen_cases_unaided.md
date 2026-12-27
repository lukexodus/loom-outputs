## Capstone: Unseen Cases, Unaided

### Advance Organizer

This is the last unit. Earlier units usually told you which tool to use. Here you get a story and choose the tools yourself.

**Refresher:** your diagnosis protocol maps each actor and the choice they control, traces their responses, screens for market failures, and names the assumption that would change your forecast.

Two ideas complete it:

- **Model selection for a novel case:** choosing your model from the *structure* of a situation (who sets price, who knows what, who bears costs, who watches whom), not from its surface story.
- **Interacting market failures:** two or more failures acting on the same choice, so that repairing one changes the damage done by another.

All cases below are invented, with numbers chosen for easy arithmetic.

> [!question] Entry Prediction  
> One plant sells all the block ice in a fishing town. Its generator smoke harms the neighbours. The town splits the plant into many competing sellers.
>
> Counting buyers, sellers **and** neighbours together, is the town better off, worse off, or unchanged? Write your answer and one causal reason.

> [!check]- Answer & Why  
> **With the numbers below, it is worse off.** Competition lowers the price and raises output. The single seller had been producing too little for an ordinary market, and that restraint also held down smoke. Removing it pushes output far past the point where a block is worth its full cost.
>
> This is not a general rule that monopoly is good. With little or no smoke harm, the split would help.

---

### Concrete-to-Abstract Model

#### The grounded case: ice and smoke

- Buyers' demand is $P = 100 - Q$, where $Q$ is blocks per day.
- Making one more block costs the plant $20.
- Each block's smoke does $30 of harm to neighbours.

So the full cost to society of one more block is $20 + 30 = 50$. The best output is where the last buyer's willingness to pay equals that cost: $100 - Q = 50$, so $Q = 50$.

Now solve what actually happens under four policies:

| Policy | How the seller decides | Price | Blocks | Total surplus after smoke harm |
| --- | --- | --- | --- | --- |
| Do nothing | Marginal revenue = cost: $100 - 2Q = 20$ | $60 | 40 | $1,200 |
| Split into competitors | Price driven to cost: $P = 20$ | $20 | 80 | $800 |
| Charge $30 per block, keep monopoly | $100 - 2Q = 50$ | $75 | 25 | $937.50 |
| Price cap of $50 | Sells to all who will pay $50 | $50 | 50 | $1,250 |

**How to get the surplus column.** The most possible is a triangle: $\tfrac12 \times 50 \times 50 = 1{,}250$. Then subtract the lost triangle between your output and 50. For "do nothing," that is $\tfrac12 \times (50-40) \times (60-50) = 50$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 180" role="img" aria-label="Quantity line showing where each ice policy lands (svg_diagram)" width="100%">  
<title>Where each ice policy lands on the quantity line (svg_diagram)</title>  
<line x1="40" y1="90" x2="600" y2="90" stroke="currentColor" stroke-width="2" />  
<text x="40" y="112" text-anchor="middle" font-size="12" fill="currentColor">0</text>  
<text x="600" y="112" text-anchor="middle" font-size="12" fill="currentColor">100 blocks</text>  
<line x1="320" y1="30" x2="320" y2="130" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<circle cx="180" cy="90" r="7" fill="currentColor" />  
<circle cx="264" cy="90" r="7" fill="currentColor" />  
<circle cx="320" cy="90" r="7" fill="currentColor" />  
<circle cx="488" cy="90" r="7" fill="currentColor" />  
<text x="180" y="138" text-anchor="middle" font-size="13" fill="currentColor">Charge only: 25</text>  
<text x="264" y="66" text-anchor="end" font-size="13" fill="currentColor">Do nothing: 40</text>  
<text x="320" y="152" text-anchor="middle" font-size="13" fill="currentColor">Best, and price cap: 50</text>  
<text x="488" y="66" text-anchor="middle" font-size="13" fill="currentColor">Split up: 80</text>  
<text x="320" y="20" text-anchor="middle" font-size="12" fill="currentColor">too little ← best → too much</text>  
</svg>

Two textbook repairs, each aimed at a real failure, **each made the town worse off than doing nothing**. Market power pushed output down, and the unpriced smoke pushed it up. The two partly cancelled.

#### From the case to a method

**Model selection** means reading clues before reaching for a diagram:

| Clue in the story | Model to try | First thing to check |
| --- | --- | --- |
| Legal limit on a price | Price ceiling or floor | Does it bind? |
| One seller, or one employer | Monopoly, or monopsony | Marginal revenue, or marginal cost of hiring |
| A few rivals watching each other | Payoff table, price or quantity rivalry, repeated game | Each rival's best response |
| One side knows more **before** the deal | Adverse selection | Who leaves the market? |
| Behaviour unseen **after** the deal | Moral hazard, principal–agent | What does the pay rule reward? |
| Costs or benefits land on outsiders | Externality | Gap between private and social margins |
| Open access to something that gets used up | Common resource | What does each new user take from others? |
| Sealed bids | Auction | Private value or common value? |

A case can match several rows. Keep every match.

**Interacting failures** commonly show three patterns:

| Pattern | What happens | Danger of a single repair |
| --- | --- | --- |
| **Offset** | Failures push one choice in opposite directions | Can make things worse |
| **Compound** | Failures push it the same way | Leaves much of the damage, or feeds it |
| **Block** | One failure stops the repair for another | May achieve nothing |

```mermaid
flowchart TD
  A["Unseen case"] --> B["Map actors and the choice each controls"]
  B --> C["Match clues to one or more models"]
  C --> D["Solve the starting equilibrium"]
  D --> E["Screen for every failure"]
  E --> F{"Do failures touch the same choice?"}
  F -->|Yes| G["Solve together: offset, compound or block"]
  F -->|No| H["Solve separately"]
  G --> I["Propose a remedy package"]
  H --> I
  I --> J["Re-run all responses under the remedy"]
  J -->|New distortion| E
  J -->|Stable| K["Name what would flip the forecast"]
```

> **Invariant:** judge a remedy by the equilibrium it produces after everyone responds, counting all failures together. Removing the failure you targeted is not enough.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a labour shock on a delivery app

**Case.** An app has 600 orders an hour and pays riders $5 per order. Anyone may sign up. Running a bike costs $3 an hour. Riders could earn $12 an hour elsewhere. A factory then closes, and that outside figure falls to $7. The city responds by requiring $6 per order. Riders who rush endanger pedestrians.

**Step 1. Select the models.**  
*Why:* sign-up is open and orders are shared, which signals free entry into a common resource. Pay per finished order signals a principal–agent problem. Harm to pedestrians signals an external cost.  
A monopsony minimum-wage model is tempting. It does not fit this setup: the rule fixes pay per order, while hourly earnings are settled by how many riders join.

**Step 2. Solve the starting point.**  
*Why:* riders keep joining while hourly net pay beats their other option.

$$
\frac{600 \times 5}{N} - 3 = 12 \quad\Rightarrow\quad N = 200
$$

Each rider completes 3 orders an hour.

**Step 3. Apply the labour shock.**  
*Why:* opportunity cost fell, so more people find riding worthwhile.

$$
\frac{3000}{N} - 3 = 7 \quad\Rightarrow\quad N = 300
$$

Each now completes 2 orders.

**Step 4. Apply the rule, holding orders at 600.**  
*Why:* higher pay attracts entry until the advantage disappears.

$$
\frac{600 \times 6}{N} - 3 = 7 \quad\Rightarrow\quad N = 360
$$

Net hourly pay is **still $7**. The extra $600 an hour is used up by 60 more riders, each spending $3 on the bike and giving up $7 elsewhere.

**Step 5. Combine the failures.**  
*Why:* both act on how many ride and how they ride. Open entry adds riders who mostly divide the same orders. Each added bike adds road risk if riders cruise while waiting, and higher pay per order strengthens the reward for rushing. The failures **compound**.

**Step 6. Build a remedy and re-run it.**  
Limit active riders to 240, keep $5 per order, and withhold a safety bonus after verified violations.  
*Why:* the limit targets entry, and the bonus targets unsafe behaviour. Before any bonus, each rider nets $600 \times 5 / 240 - 3 = 9.50$.

That is above $7, so more people want slots than exist. The city must ration them by lottery, queue or another rule. Riders with slots gain; those shut out do not.

**Step 7. Name what flips it.** If more riders sharply shorten waits and customers value that highly, a limit of 240 could be too tight. If safety violations cannot be observed, the bonus will not work.

#### Faded example: you finish the diagnosis

**Case.** There are 50 good and 50 faulty used scooters. Only sellers know which is which. Buyers outnumber sellers.

| Scooter | Seller will accept at least | Buyer will pay at most |
| --- | --- | --- |
| Good | $600 | $800 |
| Faulty | $200 | $300 |

**Given, step 1:** an unlabelled scooter is worth $0.5(800) + 0.5(300) = 550$ to a buyer.  
**Given, step 2:** that is below $600, so good sellers leave. Only faulty scooters trade, at $300.

> [!question] Your steps 3 to 5  
> A trustworthy inspection costs the seller $40 per scooter. The government also considers capping all scooter prices at $500.
>
> 1. What does the cap achieve alone?
> 2. What does inspection achieve while the cap is in force?
> 3. What happens with inspection and no cap?

> [!check]- Answer & Why
>
> 1. **Nothing changes.** The $300 price is already below $500, so the cap does not bind. Good scooters stay away because buyers cannot identify them.
> 2. **Good scooters still do not trade.** A good seller would receive at most $500 - 40 = 460$, below the $600 required. The cap **blocks** the information repair.
> 3. **Good scooters trade.** With buyers competing, the price reaches $800. Sellers net $760, which beats $600. Each sale creates $800 - 600 - 40 = 160$ of value, or $8,000 across 50 scooters.
>
> Faulty sellers skip inspection, since paying to be identified as faulty gains them nothing. Buyers can then read "uninspected" as a sign of a faulty scooter.

#### Misconception repair

| Tempting claim | Why it fails | Replace it with |
| --- | --- | --- |
| "A real case has one market failure." | The ice plant had market power **and** smoke harm. | Screen to the end, even after the first hit. |
| "Fixing one leaves other incentives alone." | The smoke charge also cut a monopolist's output from 40 to 25. | Re-solve the whole case after each repair. |
| "A price control helps all its target buyers." | A binding cap in a competitive market helps those who get units, while others face a shortage. The scooter cap would have shut out good scooters. | Ask who obtains the good, at what quality, and at what waiting cost. |
| "One side's gain in trade is the other's loss." | A good scooter sale creates $160 of new value. The price only divides it. | Separate the size of the gain from its split. |
| "Competition will correct hidden quality by itself." | Many competing buyers and sellers still lost the good scooters. | Look for a working signal, warranty, reputation or certificate, then ask how it could be gamed. |

The ice cap is not a contradiction. There the cap limited a **monopolist** and stayed above its $20 cost, so output rose without a shortage. It helped buyers, but added smoke for neighbours.

**One more flip.** Suppose a $10-per-block filter cuts smoke harm from $30 to $5. A price cap alone gives the plant no reason to buy it. A charge on *measured smoke* does, because clean production costs $20 + 10 + 5 = 35$ instead of 50. Pair that charge with a cap just above $35, such as $36. The charge changes the method, and the cap holds output near the new best level.

---

### Exit Check (Production & Transfer)

Use a blank page. Do not look back at the tables.

> [!question] A. Explain the cause  
> The $30 charge exactly equalled the smoke harm. Why did it still lower total surplus? Answer in three sentences or fewer.

> [!check]- Answer & Why  
> The monopolist was already producing less than the best amount (40 rather than 50), because selling more meant cutting the price on earlier blocks. The charge added a real cost signal about smoke but left that restraint in place, so output fell further, to 25. The lost value from too little ice outweighed the gain from less smoke.

> [!question] B. Unseen case: the water war  
> Two firms sell identical jugs of water pumped from the same underground supply. Demand is $Q = 1000 - 100P$ jugs a day. Each jug costs $2 to pump and deliver, and the firms are in a price war. Pumping also does $1.50 of harm per jug to well owners and future supply, which neither firm counts.
>
> A nearby mine closes, drivers become cheaper to hire, and cost per jug falls to $1.50. The town then sets a **$3 minimum price** "to end the destructive price war."
>
> Produce:
>
> 1. The equilibrium before the closure, after it, and under the floor
> 2. The failures, and how they interact with the rule
> 3. Two second-order effects
> 4. A remedy
> 5. One assumption that would flip your forecast

> [!check]- Answer & Why  
> **1. Equilibria.** With identical goods and enough capacity, rivalry drives price to cost.
>
| Stage | Price | Jugs |
| --- | --- | --- |
| Before closure | $2.00 | 800 |
| After closure | $1.50 | 850 |
| With floor | $3.00 | 700 |
>
> **2. Failures.** The harm to the shared water supply is an external cost on a common resource. Full cost is $1.50 + 1.50 = 3$, so the best output is 700. After the closure, excess pumping loses $\tfrac12 \times 150 \times 1.50 = 112.50$ a day. The price war delivers low prices but worsens depletion. The floor happens to **offset** that and hits the best quantity.
>
> **3. Second-order effects** (any two):
>
> - A $1.50 margin per jug invites secret discounts or free extras. Discounts push quantity back up, and costly extras use up value.
> - The margin attracts new sellers.
> - Fewer jugs than at $1.50 means less delivery work just as more drivers are looking.
> - Households pay more, while the $1,050 daily margin goes to the firms.
>
> **4. Remedy.** Drop the floor and charge $1.50 per metered jug pumped, or use a tradable permit cap of 700 jugs. With the charge, rivalry gives price $3 and quantity 700, and the town collects $1,050. It could return that money to households as a fixed payment, which helps their budgets without making extra pumping cheaper.
>
> **5. Flips** (any one):
>
> - If the firms sustain collusion through repeated play, price rises above cost. Acting as one firm while paying the charge, they would sell only 350 jugs, so the collusion would need its own remedy.
> - If capacity is limited or the water brands differ, price need not fall to cost.
> - If pumping cannot be measured, the charge cannot be applied as designed.
>
> **Check yourself:** did you calculate all three equilibria, see that the floor's quantity can be right while its incentives stay flawed, and re-run responses under your own remedy?

> [!question] C. Return to the four opening markets  
> This unit takes them to be a rent cap, an auction, platform pay and a price war. Compare these with what you first wrote. For each, predict the outcome **and** name what would reverse it.

> [!check]- Answer & Why
>
| Market | Forecast under stated conditions | What can reverse or change it |
| --- | --- | --- |
| Rent cap | A binding cap in a competitive market helps tenants who get units, creates a shortage, and can reduce quality or supply over time | A landlord with market power and a cap above marginal cost can lead to more units rented |
| Auction | When the item has one uncertain value for everyone, the most optimistic bidder tends to win and may overpay unless bidders allow for this | With private values in a second-price sealed bid, bidding your true value is the dominant strategy |
| Platform pay | With open entry and fixed orders, higher pay per order is absorbed by more riders and idle time | Limited entry, or few additional people willing to ride, lets earnings rise |
| Price war | In a one-time contest with identical goods, equal costs and ample capacity, price falls to marginal cost | Repeated play with punishment, differences between products, or capacity limits can sustain higher prices |
>
> A strong revision states a mechanism and a condition. "It depends" alone does not.

---

### Retention Anchors

**Core primitives**

- **Actor and margin:** who chooses how much of what?
- **Model selection:** let the structure of the case choose the model.
- **Interacting failures:** check for offset, compound and block.
- **Remedy test:** solve the equilibrium again after the remedy.

**Causal edges**

- Market power → less output; unpriced external harm → more output.
- Open entry into shared earnings → more entrants → gains spread thin.
- Hidden quality → good sellers leave → the average quality on sale falls.
- A repair → new incentives → new responses.

**Boundary conditions**

- A price limit matters only when it binds, and its effect depends on the market structure.
- A correct corrective charge can lower surplus if another failure remains.
- A forecast is only as good as its assumptions about entry, information, capacity, repetition and measurement.

**The question to carry out of this course:** *When this rule changes, who responds, on which margin, and what happens after everyone else responds too?*
