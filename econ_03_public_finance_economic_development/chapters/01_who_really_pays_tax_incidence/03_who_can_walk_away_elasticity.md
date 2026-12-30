## Who Can Walk Away? Elasticity

### Advance Organizer

You already know that a tax opens a **wedge**: a gap, equal to the tax, between what the buyer pays and what the seller keeps. You also know that the split does not depend on who **remits** the tax (physically hands the money to the government).

In *The Law Picks One Payer, the Market Another*, the burden could land away from the person the law named. This unit answers **what decides where it lands**.

```mermaid
flowchart LR
    A["Law names a remitter"] --> B["Tax opens a wedge"]
    B --> C["This unit: which side absorbs more?"]
    C --> D["Next: how the split is derived"]
```

**Refresher:** a percentage change is the change divided by the starting value, times 100.

> [!question] Entry Prediction  
> A town adds a $2 tax per item, handed in by sellers, to two goods that each cost $10:
>
> 1. Bottled iced tea, at a market full of other drinks.
> 2. A daily heart medicine with no replacement, paid for by patients.
>
> For which good does the **buyer's** price rise more? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **The medicine.** A tea drinker can buy water or juice instead. A patient has nothing to switch to. The person with somewhere else to go is harder to charge. Both taxes are the same size and handed in by sellers, so neither fact can explain the difference.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the hot parcel

Picture a buyer and a seller passing a hot **tax parcel**. At the tea market, the **buyer** stands before **many open doors** (water, juice, coffee). The **seller** is in a room with **one narrow exit**: a stall, stock and suppliers set up for tea. Both touch the parcel, but most of it stays with the one who cannot easily leave.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![A buyer with many open doors lightly touches a hot parcel while a seller in a room with one narrow exit holds most of it.](Attachments/ch01_it03_v1.jpg)
*Both sides touch the tax, but the side with fewer ways out holds more of it (here, the seller).*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

**How the picture maps:** doors are **outside options**, meaning what you can do instead if the price turns against you. The parcel is the tax. The share in each pair of hands is each side's burden.

**Where it breaks:** nobody actually throws anything or decides who holds it. Prices move until the amount buyers want equals the amount sellers offer. Also, the roles are not fixed: with the medicine, the buyer is the one in the narrow room.

#### Representational: measuring the doors

"Many doors" needs a number. Economists ask: **when the price changes by some percentage, by what percentage does the quantity change?** That ratio is **price elasticity**.

$$
\text{price elasticity} = \frac{\%\ \text{change in quantity}}{\%\ \text{change in price}}
$$

For buyers, price and quantity move in opposite directions, so the ratio comes out negative. By convention we drop the minus sign and compare sizes.

| Size of the ratio | Name | Meaning |
| --- | --- | --- |
| More than 1 | **Elastic** response | Quantity changes by a bigger percentage than price |
| Less than 1 | **Inelastic** response | Quantity changes by a smaller percentage than price |
| Exactly 1 | The dividing line | The two percentages match |

Each side has its own elasticity. **Demand elasticity** describes buyers. **Supply elasticity** describes sellers.

#### Worked Example: the tea tax

The numbers are invented for practice. Before the tax, tea sells for $10 and 1,000 bottles are sold. The town plans a $2 tax. Earlier price changes, with everything else unchanged, showed:

- When buyers' price rose from $10 to $11, purchases fell from 1,000 to 700.
- When sellers' price fell from $10 to $9, bottles offered fell from 1,000 to 900.

**Step 1: Buyers' elasticity.** Quantity changed 30% and price changed 10%, so $30 / 10 = 3$. *Why:* percentages let us compare responses on the same scale.

**Step 2: Sellers' elasticity.** Quantity changed 10% and price changed 10%, so $10 / 10 = 1$. *Why:* the burden depends on both sides, so one number is never enough.

**Step 3: Check the doors.** Buyers have other drinks. Sellers have fewer easy alternatives. *Why:* this confirms the numbers make sense, and gives you a method when numbers are missing.

**Step 4: Predict.** Buyers respond more, so **sellers absorb more** of the $2.

**Step 5: Compare with the result.** The market settles at 850 bottles. Buyers pay $10.50 and sellers keep $8.50.

|  | Before | After | Burden per bottle |
| --- | --- | --- | --- |
| Buyer pays | $10 | $10.50 | $0.50 |
| Seller keeps | $10 | $8.50 | $1.50 |
| Wedge | $0 | $2 | $2 in total |

The sellers remit all $2 and bear $1.50 of it.

#### Faded Example: your turn

> [!question] Fish at the harbour  
> Fish costs $20 a kilo and 500 kilos are sold. A $3 tax per kilo is proposed. Buyers have chicken, eggs and beans. The boats are equipped only for fishing, and the harbour is the only nearby place to sell.
>
> - A 10% rise in buyers' price cuts purchases by 20%.
> - A 10% fall in sellers' price cuts the fish offered by 5%.
>
> (a) Compute both elasticities. (b) Label each elastic or inelastic. (c) Who absorbs more?

> [!check]- Answer & Why  
> (a) Buyers: $20 / 10 = 2$. Sellers: $5 / 10 = 0.5$.
>
> (b) Buyers are elastic. Sellers are inelastic.
>
> (c) **Sellers (the boats) absorb more.** They keep fishing and selling even when the price they receive drops, while buyers readily switch food. For instance, the market could settle with buyers paying $20.60 and boats keeping $17.60: the wedge is $3, and the boats bear $2.40 of it.

#### Abstract: the invariant rule

> **The side that responds more to price, because it has better outside options, absorbs less of the tax. The other side absorbs more.**

Use it in three moves:

1. List what **each side** can do instead.
2. Where you have data, compute each side's elasticity.
3. Compare the two. The side with the weaker escape takes the larger share.

```mermaid
flowchart TD
    A["List both sides' outside options"] --> B{"Which side responds more to price?"}
    B -->|Buyers| C["Buyer price rises less than seller price falls"]
    B -->|Sellers| D["Seller price falls less than buyer price rises"]
    C --> E["Sellers absorb more"]
    D --> F["Buyers absorb more"]
```

---

### First-Principles Mechanism & Misconceptions

#### Why escape protects you

Take the tea market and test two extreme attempts at splitting the $2.

| Attempt | Buyers want | Sellers offer | What happens |
| --- | --- | --- | --- |
| Buyers pay $12, sellers keep $10 | 400 | 1,000 | Unsold tea pushes the price down |
| Buyers pay $10, sellers keep $8 | 1,000 | 800 | Shortage pushes the price up |
| Buyers pay $10.50, sellers keep $8.50 | 850 | 850 | The amounts match, so the price settles |

A small price rise drives many buyers to other drinks, so sellers cannot push much of the tax onto them. It takes a large price drop to make sellers offer much less, so more of the tax stays with them. **No bargaining skill or legal instruction is needed.** The need for the two quantities to match does the work.

#### Boundary conditions

- **Compare the two sides.** Buyers can be inelastic and still absorb *less*, if sellers are even more inelastic.
- **The tax's coverage decides which doors count.** A tax on one brand of rice leaves other brands as an escape. A tax on all rice closes that door.
- **An elasticity belongs to a price range.** It can differ at another starting price.
- **Scope here:** markets with many buyers and sellers, where prices are free to move.

#### Misconception 1: "Elasticity is how steep the line looks"

> [!question] Predict  
> On a straight demand line, every $1 price rise cuts purchases by 100 units. Is elasticity the same at a price of $2 (800 units) and at $8 (200 units)?

> [!check]- Answer & Why  
> **No.** At $2, a $1 rise is +50% in price and −12.5% in quantity, giving 0.25. At $8, it is +12.5% in price and −50% in quantity, giving 4. The steepness is identical, but the starting values differ.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 320" width="100%" role="img" aria-label="Same slope, different elasticity (svg_diagram)" font-family="sans-serif" font-size="12" fill="currentColor">  
 <title>Same slope, different elasticity (svg_diagram)</title>  
 <line x1="70" y1="270" x2="500" y2="270" stroke="currentColor" />  
 <line x1="70" y1="270" x2="70" y2="20" stroke="currentColor" />  
 <line x1="70" y1="30" x2="470" y2="270" stroke="currentColor" stroke-width="2.5" />  
 <circle cx="150" cy="78" r="5" />  
 <circle cx="110" cy="54" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
 <circle cx="390" cy="222" r="5" />  
 <circle cx="350" cy="198" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="170" y="66">Price 8 to 9: price +12.5%, quantity −50%</text>  
 <text x="170" y="83" font-weight="bold">Elasticity 4 (elastic)</text>  
 <text x="345" y="165">Price 2 to 3: price +50%,</text>  
 <text x="345" y="181">quantity −12.5%</text>  
 <text x="345" y="198" font-weight="bold">Elasticity 0.25 (inelastic)</text>  
 <text x="62" y="82" text-anchor="end">8</text>  
 <text x="62" y="226" text-anchor="end">2</text>  
 <text x="150" y="288" text-anchor="middle">200</text>  
 <text x="390" y="288" text-anchor="middle">800</text>  
 <text x="285" y="310" text-anchor="middle">Quantity</text>  
 <text x="20" y="150" text-anchor="middle" transform="rotate(-90 20 150)">Price</text>  
</svg>

**Repair:** steepness compares *units* (dollars and items). Elasticity compares *percentages*. Stretching a chart's axis changes how steep a line looks without changing anyone's behaviour.

#### Misconception 2: "Buyers of necessities can just cut back"

> [!question] Predict  
> A mayor says: "Tax cooking gas. Families can simply use less, so sellers will end up paying." Suppose families have no other way to cook. Do you agree?

> [!check]- Answer & Why  
> **No.** A necessity with no substitute is exactly what people *cannot* cut much. Their purchases barely fall when the price rises, so demand is inelastic. If sellers have better options than families do, **families absorb most of the tax**.

**Repair:** wanting to avoid a tax is not the same as being able to. Ask, "What would they do instead?" If the honest answer is "pay up or go without something essential", their escape is weak.

---

### Contrasting Cases

Each tax case starts at $10 and 1,000 units, with a $2 tax remitted by sellers.

|  | Iced tea | Heart medicine | Rainy day (**non-example**) |
| --- | --- | --- | --- |
| What changes | $2 tax | $2 tax | Rain; price stays the same |
| Buyers' options | Many drinks | Almost none | Stay home |
| Sellers' options | Fewer | Can supply other towns | Not the issue |
| Buyer elasticity | 3 | 0.25 | Cannot be computed |
| Seller elasticity | 1 | 1 | Cannot be computed |
| Buyer burden | $0.50 | $1.60 | No tax |
| Seller burden | $1.50 | $0.40 | No tax |

The rain may cut tea sales by 30%, but there is **no price change** to compare that with. A fall in quantity alone is not price elasticity.

> [!question] One product, two tax designs  
> Design A taxes only Brand X rice. Design B taxes all rice. Under which design can sellers of Brand X shift more of the tax to buyers?

> [!check]- Answer & Why  
> **Design B.** Under A, buyers can switch to untaxed brands, so demand for Brand X is highly responsive. Under B, switching brands no longer avoids the tax. Buyers have fewer outside options, so more of the tax can reach them.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without using the word "elastic", explain why the side with better alternatives bears less of a tax.

> [!check]- Answer & Why  
> If that side's price worsens even slightly, many of them switch or stop trading. The other side cannot push much cost onto them without losing those trades. Prices have to settle where the amounts bought and sold match, so the price moves more for the side that is slower to leave.

> [!question] 2. Discrimination  
> For Good X, price rises from $4 to $5 and purchases fall from 100 to 90. For Good Y, price rises from $40 to $41 and purchases fall from 100 to 90. Which demand is elastic?

> [!check]- Answer & Why  
> **Good Y.** X has a 25% price rise and a 10% quantity fall, giving 0.4 (inelastic). Y has a 2.5% price rise and a 10% quantity fall, giving 4 (elastic). Both changed by $1 and 10 units, so unit changes alone would mislead you.

> [!question] 3. Novel transfer  
> A beach town proposes a nightly room tax, paid by guests at the front desk. Travellers can pick from many similar beach towns. The hotel buildings have no other practical use. (a) Who absorbs more? (b) What changes if every beach town adopts the same tax?

> [!check]- Answer & Why  
> (a) **Hotels absorb more**, even though guests hand over the money. Guests can go elsewhere, while hotels have weak alternatives to renting rooms. They must accept a lower price before tax to keep guests.
>
> (b) Guests lose the untaxed-town escape, so their demand responds less and **their share rises**. Whether it exceeds the hotels' share depends on how their remaining options compare, such as holidays abroad, inland trips or staying home.

> [!question] 4. Spiral link  
> Think back to the law naming one payer while the market picked another. A new law says "the seller shall pay". What must you find out before saying who bears it?

> [!check]- Answer & Why  
> Find out **each side's outside options**, ideally measured as elasticities. The legal wording tells you who remits. It does not tell you how easily either side can leave, so it does not tell you the split.

---

### Retention Anchors

**Primitives**

- **Price elasticity:** percentage change in quantity divided by percentage change in price, compared by size.
- **Elastic / inelastic:** size above 1 / below 1.
- **Outside options:** what each side can do instead.

**Causal edges**

- Better outside options → stronger response to price → smaller share of the tax.
- Weaker outside options than the other side → larger share of the tax.
- Wider tax coverage → fewer untaxed escapes.

**Refuted**

- ✗ "Steep means inelastic." Compare percentages, not the look of the line.
- ✗ "Buyers of necessities can just cut back." Weak substitutes make cutting back hard.
- ✗ "The remitter is the bearer." The relative ability to walk away sets the split.

**Next:** you can now say *which* side bears more. The next unit derives *how much* more.
