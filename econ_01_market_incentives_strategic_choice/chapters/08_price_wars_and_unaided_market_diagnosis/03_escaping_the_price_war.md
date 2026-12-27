## Escaping the Price War

### Advance Organizer

In the gas-station unit, two sellers of the same fuel undercut each other until price reached **marginal cost** (the cost of supplying one more unit). Yet many rival sellers charge well above cost for years. This unit asks **what stops the undercutting**.

Four ideas you will reuse:

- **Elasticity** (ch02.it04) measures how strongly the quantity bought responds to a price change.
- **Network effects** (ch04.it05) mean a service becomes more valuable to you when more people use it.
- **Gas stations** (ch08.it01): with identical goods, a slightly lower price can capture the whole market.
- **Cournot rivalry** (ch08.it02): when firms compete by choosing *how much* to supply, price can stay above cost.

Three new terms:

| Term | Plain meaning |
| --- | --- |
| **Product differentiation** | Buyers do not see the two sellers' goods as perfect swaps (because of brand, taste, location or service). |
| **Capacity limit** | The most a seller can physically supply in a given period. |
| **Price-matching guarantee** | A promise: "Show us a rival's lower price and we will charge you that price." |

All numbers below are invented for illustration.

> [!question] Entry Prediction  
> Two gas stations face each other. Both put up signs saying "We match the other station's price." What happens to prices?
>
> (a) They fall to cost. (b) They can stay high. (c) The signs change nothing.
>
> Pick one and write down your reason.

> [!check]- Answer & Why  
> **(b) can happen.** A price cut pays only if it wins you customers. If your rival automatically matches, its customers have no reason to come to you.
>
> If you chose (a), you probably reasoned that "matching means lower prices." That describes what happens *after* someone cuts. The key question is whether anyone still *wants* to cut. If you chose (c), watch how the sign changes each station's payoffs.

### Intuition to Formalism

#### Step 1: The concrete war

Stations A and B each charge $3.00 per litre. Fuel costs each of them $2.00 per litre. Drivers buy 1,000 litres a day in total, split 500 each.

Each station earns $1.00 × 500 = **$500** a day above its fuel cost. We call this "profit" here and ignore fixed bills.

Station A considers cutting to $2.90. A cut has two effects:

- **Loss:** A gives up 10 cents on each of the 500 litres it was already selling, which is $50.
- **Gain:** A earns 90 cents on every *extra* litre it wins.

With identical fuel, A wins all 500 of B's litres. The gain is $450, far more than the $50 loss. B then reasons the same way, and the price slides toward $2.00.

#### Step 2: See it as areas

Width is litres, height is price above cost, and area is money.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 280" role="img" aria-label="Gain and loss rectangles from a ten cent price cut (svg_diagram)" width="100%" fill="currentColor" font-size="14">  
<title>Gain versus loss from a price cut (svg_diagram)</title>  
<text x="50" y="30" font-weight="bold">Identical fuel (svg_diagram)</text>  
<text x="390" y="30" font-weight="bold">Differentiated stations</text>  
<rect x="50" y="80" width="110" height="14" fill="`#d9534f`" />  
<rect x="50" y="94" width="110" height="126" fill="`#888888`" fill-opacity="0.3" />  
<rect x="160" y="94" width="110" height="126" fill="`#3c9d5d`" fill-opacity="0.75" />  
<rect x="390" y="80" width="110" height="14" fill="`#d9534f`" />  
<rect x="390" y="94" width="110" height="126" fill="`#888888`" fill-opacity="0.3" />  
<rect x="500" y="94" width="11" height="126" fill="`#3c9d5d`" fill-opacity="0.75" />  
<line x1="50" y1="220" x2="320" y2="220" stroke="currentColor" />  
<line x1="390" y1="220" x2="660" y2="220" stroke="currentColor" />  
<line x1="50" y1="60" x2="50" y2="220" stroke="currentColor" />  
<line x1="390" y1="60" x2="390" y2="220" stroke="currentColor" />  
<text x="12" y="82">$3.00</text>  
<text x="12" y="100">$2.90</text>  
<text x="12" y="224">$2.00</text>  
<text x="352" y="82">$3.00</text>  
<text x="352" y="100">$2.90</text>  
<text x="352" y="224">$2.00</text>  
<text x="55" y="72">Loss $50</text>  
<text x="180" y="160">Gain $450</text>  
<text x="395" y="72">Loss $50</text>  
<text x="520" y="160">Gain $45</text>  
<text x="140" y="240">500</text>  
<text x="250" y="240">1,000 litres</text>  
<text x="470" y="240">500 → 550 litres</text>  
<text x="50" y="268">Grey: profit A keeps. Red: given up. Green: newly won.</text>  
</svg>

The red strip is the same size in both pictures. Only the **width of the green block** differs: how many litres the cut actually wins.

#### Step 3: The invariant rule

Let $P$ be the current price, $c$ the marginal cost (assumed constant), $d$ the size of the cut, $q$ what you sell now, and $\Delta q$ the extra units the cut wins. A cut pays **exactly when**:

$$
\underbrace{(P-d-c)\times \Delta q}_{\text{gain on units won}} \; > \; \underbrace{d \times q}_{\text{loss on units you already sold}}
$$

**The diagnostic habit:** ask what keeps $\Delta q$ small.

```mermaid
flowchart TD
    S["Seller A considers a price cut"] --> Q1{"Would a rival's buyer pay less by moving to A?"}
    Q1 -- "No, the rival matches" --> L1["Lock: price-matching guarantee"]
    Q1 -- Yes --> Q2{"Does the buyer see A's good as a close swap?"}
    Q2 -- No --> L2["Lock: brand or other differentiation"]
    Q2 -- Yes --> Q3{"Is the saving bigger than the cost of moving?"}
    Q3 -- No --> L3["Lock: switching cost"]
    Q3 -- Yes --> Q4{"Can A actually serve the extra buyer?"}
    Q4 -- No --> L4["Lock: capacity limit"]
    Q4 -- Yes --> W["A wins the unit: more pressure to undercut"]
```

A lock can be partial. It may hold back some buyers and not others, so you still compare gain with loss.

#### Worked Example 1: Differentiation

Station A has a shop some drivers love, and B is handier for other people's commute. Now every 10-cent gap between the stations moves only 50 litres.

1. **Test a cut to $2.90.** A sells 550 litres at 90 cents each, earning $495. That is below $500, because the $45 gain is smaller than the $50 loss.
2. **Test a rise to $3.10.** A sells 450 litres at $1.10 each, also $495.
3. **Apply the unilateral deviation test.** Changing only your own price does not pay in either direction. B's position is the same, so both charging $3.00 is a **Nash equilibrium**.

**Why:** many drivers stay with their preferred station despite a small price gap, so a cut mostly hands money to people who were already buying.

**Elasticity link:** using midpoint percent changes, A's cut to $2.90 gives an elasticity of about **2.8** here. With identical fuel, the same cut gives about **20**. Differentiation makes *one seller's* buyers less responsive to that seller's price.

#### Worked Example 2: Capacity limit

The fuel is identical again, but each station can pump at most **520 litres** a day. Total purchases stay at 1,000.

1. **Test A's cut to $2.90.** A can add only 20 litres. The gain is 20 × $0.90 = $18, against a $50 loss. The cut does not pay.
2. **Ask whether price could rest at cost.** At $2.00 both earn nothing. Suppose A raises to $2.50. B can serve only 520 drivers' litres, leaving 480 for A. A now earns 480 × $0.50 = $240.
3. **Conclude.** Price equal to cost is no longer an equilibrium.

**Why:** a rival that cannot serve everyone leaves you customers even when you charge more.

This does *not* prove that $3.00 is the resting price. At $3.00, A would in fact gain by raising to $3.10 (480 × $1.10 = $528). Where prices settle needs a fuller analysis, and they may keep moving. Under specific assumptions, firms that first choose capacity and then set prices reach the Cournot outcome.

> [!question] Faded Example: Switching cost  
> Station B runs a loyalty card. A driver who leaves gives up rewards. Both charge $3.00, cost is $2.00, and each sells 500 litres. A cuts to $2.90.
>
> A typical fill is 40 litres. Only drivers whose rewards are worth less than the saving per fill will move. Those drivers buy 30 litres a day.
>
> 1. What does one fill save?
> 2. Would a driver with $5 of rewards at stake move?
> 3. Does A's cut pay?

> [!check]- Answer & Why
>
> 1. 40 × $0.10 = **$4**.
> 2. **No.** Moving gains $4 and loses $5.
> 3. **No.** The gain is 30 × $0.90 = $27, and the loss is 500 × $0.10 = $50, so A is $23 worse off.
>
> **Why:** the rewards are a cost of leaving, which keeps $\Delta q$ small even though the fuel is identical. A bigger cut might clear many drivers' threshold, so you would need to test that move separately.

### First-Principles Mechanism & Misconceptions

#### Why the war starts, and what stops it

Each station trades a lower profit per litre for more litres. With identical goods, that trade is very attractive to each station alone and harmful to both together. This is the **prisoner's dilemma**. A lock works by making the trade less rewarding.

| Lock | Why a cut wins less | When it fails |
| --- | --- | --- |
| Differentiation | Buyers prefer what they have | The difference is something buyers do not value |
| Switching cost | Moving costs more than it saves | The saving exceeds the cost, or the buyer is new and not yet tied |
| Capacity limit | Extra buyers cannot be served | Sellers have spare room or can expand |
| Price-matching guarantee | Rival's buyers get the low price without moving | Claims are a hassle, or key rivals offer no guarantee |

#### Misconception: "A price-match guarantee must lower prices"

**Predict.** Each station can post $3.00 (High) or $2.80 (Low). Cost is $2.00 and purchases are 1,000 litres. Before reading on, which price would you post with no guarantee? With one?

**Refute.** Payoffs are daily profit, written as (A, B). First, **no guarantee**:

|  | B posts High | B posts Low |
| --- | --- | --- |
| **A posts High** | (500, 500) | (0, 800) |
| **A posts Low** | (800, 0) | (400, 400) |

Low is each station's **dominant strategy**, the better choice whatever the rival does. Both end at (400, 400).

Now **both guarantee**, and claiming is free and instant. If either posts Low, every driver pays $2.80 at either station, so they stay split evenly.

|  | B posts High | B posts Low |
| --- | --- | --- |
| **A posts High** | (500, 500) | (400, 400) |
| **A posts Low** | (400, 400) | (400, 400) |

Cutting against a High rival now *reduces* your profit from 500 to 400. High is never worse than Low and is sometimes better.

(Low, Low) still passes the deviation test, because moving alone changes nothing. But (High, High) is better for both and is a natural **focal point**, the outcome each expects the other to choose.

**Repair.** The guarantee lowers *your* bill after a rival posts a lower price, but it can remove the rival's reason to post one. Here drivers pay $3.00 instead of $2.80, or $200 more per day. The sign is a **commitment**: it fixes your response in advance, where the rival can see it.

The correct claim is "it *can* hold prices up," not "it always does." If drivers rarely claim, or a rival has much lower costs, cutting may still pay.

**Second-order effects.** With purchases fixed, the extra $200 is a **transfer** from drivers to stations. If higher prices made some drivers stop buying worthwhile fuel, there would also be **deadweight loss**. Higher profits may also attract new sellers over time.

> [!question] Faded Example: Only A offers the guarantee  
> Use the same prices and costs. B has no guarantee.
>
> Fill in A's and B's profits when (i) A posts High and B posts Low, and (ii) A posts Low and B posts High. Then find the equilibrium.

> [!check]- Answer & Why  
> (i) **(400, 400)**: A matches B, so drivers have no reason to move.
>
> (ii) **(800, 0)**: B does not match, so its drivers move to A.
>
> The equilibrium is **(Low, Low)**. From (High, High), A gains by cutting (800 instead of 500). Once A is Low, B does better at Low (400 instead of 0).
>
> **Why:** A's guarantee protects *A's* customers from B's cuts. It does nothing to protect B's customers from A.

### Contrasting Cases

| Case | What a cut runs into | Diagnosis |
| --- | --- | --- |
| Two cafés; regulars like one café's coffee much more | Few regulars move for a small saving | **Differentiation** blunts the cut |
| Two ferries, both nearly full at the busy hour | A cheaper ferry has few empty seats | **Capacity** blunts the cut at that hour |
| Two appliance shops, both matching, with easy claims | The rival's buyer gets the same price by staying | **Guarantee** blunts the cut |
| **Non-example:** two sand suppliers; one adopts a new logo, buyers only compare price, both have spare supply | Buyers move freely and can be served | **No lock.** Undercutting continues |

The logo changes how the seller *looks*, not whether buyers treat the sand as a swap. The ferry case also shows that a lock can depend on timing: at quiet hours, with many empty seats, capacity no longer protects anyone.

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can the same 10-cent cut be profitable with identical goods and unprofitable with differentiated goods?

> [!check]- Answer & Why  
> The loss on existing sales is the same (10 cents on each). The gain depends on how many extra units the cut wins. Differentiation shrinks that number until the gain no longer covers the loss.

> [!question] 2. Discrimination  
> Name the lock, if any.
>
> - (a) Two garages have 100 spaces each, and 180 drivers want to park.
> - (b) Leaving either internet provider triggers a $100 fee.
> - (c) A cement seller announces "limited stock!" but can supply the whole city twice over.

> [!check]- Answer & Why
>
> - (a) **Capacity.** Neither garage can take all 180 drivers.
> - (b) **Switching cost.** A saving must beat $100 before moving makes sense.
> - (c) **No capacity lock.** What matters is what the seller can actually supply, not what it announces.

> [!question] 3. Novel transfer: a new rule  
> A regulator lets phone customers keep their number when changing carriers. Predict the pressure on prices, and name one way carriers might respond.

> [!check]- Answer & Why  
> The rule **lowers switching costs**. A price cut can now win more customers, so there is more downward pressure on prices.
>
> **Possible responses:** carriers may build other ties (contracts, phone instalment plans, family bundles) or differentiate through better coverage. **Why:** the rule removes one lock, but carriers still gain from keeping $\Delta q$ small for their rivals. How far prices fall depends on the other locks left in place.

> [!question] 4. Spiral link: platforms and elasticity  
> A food-delivery app has far more restaurants than its rival. It raises its fee from $2.00 to $2.20, and daily orders fall from 1,000 to 980. Compute the elasticity using midpoints. Then name the lock.

> [!check]- Answer & Why  
> Quantity changes by 20 ÷ 990, about 2.0%. Price changes by 0.20 ÷ 2.10, about 9.5%. Elasticity is about **0.21** in size, which is **inelastic**, so fee revenue rises.
>
> The **network effect** makes the larger app more valuable to diners, which differentiates it. Leaving means giving up restaurant choice, which also acts as a cost of switching. This advantage can weaken if restaurants join both apps.

### Retention Anchors

**Primitives**

- Cut pays when the gain on units won exceeds the loss on units already sold.
- Four locks: differentiation, switching cost, capacity limit, price-matching guarantee.

**Causal edges**

- Buyers see goods as less swappable → fewer move → less reason to cut.
- Moving is costly → small savings are ignored → less reason to cut.
- Rival has limited room → you keep some buyers at a higher price → price need not fall to cost.
- Rival matches automatically → cutting wins no buyers → high prices can persist.

**Refuted misconceptions**

- "A price-match guarantee must lower prices." It can remove the reason to cut.
- "Any branding stops a price war." Buyers must actually value the difference.
- "A lock fixes price at its current level." A lock changes the incentive; where price settles still needs checking.
