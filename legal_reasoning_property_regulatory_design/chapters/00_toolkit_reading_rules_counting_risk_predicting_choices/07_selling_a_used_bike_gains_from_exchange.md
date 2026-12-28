## Selling a Used Bike: Gains From Exchange

### Advance Organizer

This unit belongs to the **predicting choices** part of your toolkit. In *Risk the Ticket or Pay the Garage*, you compared what a choice costs with what it saves, then predicted which way a person would lean. Here **two people** each make that comparison, and a deal needs both of them to say yes.

The problem it solves: when you see a sale, a rental, or a neighbor paying a neighbor, you want to answer three questions.

1. Can a deal happen at all?
2. What prices could it happen at?
3. How much better off do the two sides become?

Legal rules can permit, block, or force deals. To judge what a rule does, you first need to know what the deal was worth.

> [!question] Entry Prediction  
> Maya owns a used bike. She will not sell it for less than $60. Leo wants it and will not pay more than $100. They agree on $75.
>
> Write down your answers before opening the box:
>
> 1. Who loses in this trade?
> 2. If the price had been $90, would the trade be worth more, less, or the same **in total**?

> [!check]- Answer & Why
>
> 1. **Neither loses.** Maya gets $75 for something she would have given up for $60. Leo pays $75 for something he would have paid up to $100 for.
> 2. **The same.** A higher price moves money from Leo to Maya. It changes who gets more of the gain, not how much gain there is.
>
> If you picked a loser, keep your reason in mind. It gets tested below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete deal (worked example)

| Step | What you do | Result | Why this step |
| --- | --- | --- | --- |
| 1 | Find the seller's lowest price | $60 | Below this, Maya would rather keep the bike. |
| 2 | Find the buyer's highest price | $100 | Above this, Leo would rather keep his money and ride the bus. |
| 3 | Compare them | $100 is at least $60 | Some price can suit both. |
| 4 | State the price range | $60 to $100 | Any price outside it makes one of them prefer to walk away. |
| 5 | Find the total gain | $100 − $60 = $40 | The bike moves from someone who values it at $60 to someone who values it at $100. |
| 6 | Split it at $75 | Maya: $15, Leo: $25 | Each gain is the distance from that person's limit to the price. |

The three ideas now have names:

- **Willingness to pay (WTP):** the *most* a buyer would give up to get something. Leo's is $100.
- **Willingness to accept (WTA):** the *least* a seller would take to give something up. Maya's is $60.
- **Surplus (joint gain):** the total amount by which the two are better off because they traded. Here it is $40.

Where does Maya's $60 come from? It is her **opportunity cost**: the value of the best thing she gives up by selling, such as her own weekend rides. What she paid for the bike years ago does not set it.

#### Step 2: The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 190" width="100%" role="img" aria-label="Price line showing Maya's minimum of 60, the price of 75, and Leo's maximum of 100">  
<title>Where the price can land (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="190" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" text-anchor="middle" fill="`#1a1a1a`">  
<text x="340" y="22" font-weight="bold">Where the price can land (svg_diagram)</text>  
<text x="340" y="50">Surplus = $40</text>  
<path d="M200 68 L200 60 L480 60 L480 68" fill="none" stroke="`#1a1a1a`" stroke-width="1.5" />  
<text x="305" y="84">Price $75</text>  
<line x1="305" y1="90" x2="305" y2="105" stroke="`#1a1a1a`" stroke-width="2" />  
<rect x="200" y="105" width="105" height="30" fill="`#ffd8a8`" />  
<rect x="305" y="105" width="175" height="30" fill="`#a5d8ff`" />  
<text x="252" y="125">Maya +$15</text>  
<text x="392" y="125">Leo +$25</text>  
<line x1="60" y1="135" x2="620" y2="135" stroke="`#1a1a1a`" stroke-width="2" />  
<line x1="200" y1="105" x2="200" y2="143" stroke="`#1a1a1a`" stroke-width="2" />  
<line x1="480" y1="105" x2="480" y2="143" stroke="`#1a1a1a`" stroke-width="2" />  
<text x="200" y="161">Maya's minimum</text>  
<text x="200" y="179">WTA = $60</text>  
<text x="480" y="161">Leo's maximum</text>  
<text x="480" y="179">WTP = $100</text>  
<text x="115" y="125" fill="`#555555`">Maya says no</text>  
<text x="565" y="125" fill="`#555555`">Leo says no</text>  
</g>  
</svg>

Slide the price and watch what changes:

| Price | Maya's gain | Leo's gain | Surplus |
| --- | --- | --- | --- |
| $60 | $0 | $40 | $40 |
| $75 | $15 | $25 | $40 |
| $90 | $30 | $10 | $40 |
| $100 | $40 | $0 | $40 |

At exactly $60 or $100, one person is no better and no worse off. Strictly between them, **both** gain.

#### Step 3: The general rule

Call the price $p$. A deal that leaves neither side worse off needs:

$$
\text{WTA} \le p \le \text{WTP}
$$

The two gains add up like this:

$$
\underbrace{(\text{WTP} - p)}_{\text{buyer's gain}} + \underbrace{(p - \text{WTA})}_{\text{seller's gain}} = \text{WTP} - \text{WTA}
$$

The $p$ cancels. That is why price divides the surplus without changing its size.

```mermaid
flowchart TD
    A["Seller's minimum (WTA)"] --> C{"Is WTP at least WTA?"}
    B["Buyer's maximum (WTP)"] --> C
    C -->|No| D["No price suits both: predict no deal"]
    C -->|Yes| E["Possible prices run from WTA to WTP"]
    E --> F["The two settle on a price p"]
    F --> G["Seller gains p minus WTA"]
    F --> H["Buyer gains WTP minus p"]
    G --> I["Surplus = WTP minus WTA"]
    H --> I
```

#### Step 4: Your turn (faded example)

> [!question] Finish the steps  
> Priya will pay at most $40 to have her lawn mowed. Omar will do it for no less than $25. They agree on $30.
>
> - Step 1, seller's minimum: $25 (Omar is selling his work)
> - Step 2, buyer's maximum: $40
> - Step 3, can a deal happen? ______
> - Step 4, price range: ______
> - Step 5, surplus: ______
> - Step 6, each person's gain at $30: ______

> [!check]- Answer & Why
>
> - **Step 3:** Yes, because $40 is at least $25.
> - **Step 4:** $25 to $40. Below $25 Omar would rather do something else. Above $40 Priya would rather not pay.
> - **Step 5:** $40 − $25 = $15.
> - **Step 6:** Omar gains $30 − $25 = $5. Priya gains $40 − $30 = $10. The two add to $15, which checks your work.
>
> The same method works for a service as for an object.

### First-Principles Mechanism & Misconceptions

#### Why a trade can create value

People place different values on the same thing. Maya rides rarely. Leo would use the bike every day. When the bike moves to Leo, nothing new is manufactured, yet it now sits with the person who gets more out of it.

Money does a different job. Every dollar Leo pays is a dollar Maya receives, so the payment by itself adds nothing to the total. It makes the move worthwhile **for Maya** while leaving it worthwhile **for Leo**.

#### Misconception: "Every trade has a winner and a loser"

> [!question] Predict  
> Maya later learns Leo would have paid $100. She sold at $75. Did she lose $25?

> [!check]- Answer & Why  
> **Refute:** Before the sale she had a bike she valued at $60. After it she has $75. She is $15 better off.
>
> **Repair:** The $25 is Leo's share of the surplus. Maya got a *smaller share* than she might have, which is different from a loss. Measure gain or loss against what she would have had with **no deal** (keeping the bike), not against the best price she can imagine.

The mistake is tempting because **the price really is a tug-of-war**: $1 more for Maya is $1 less for Leo. But the tug-of-war is only over how to split the gain. The trade as a whole can leave both ahead.

#### Boundary conditions: when the prediction needs care

- **A range is not a price.** WTA and WTP set the limits. Patience, bargaining skill, and what each knows about the other affect where the price lands.
- **Possible is not certain.** The two still have to find each other and agree. Two stubborn bargainers can fail to agree even when $40 is there to be shared.
- **Making the deal can cost something.** If Leo must spend $15 on a trip to collect the bike, the most he will pay Maya falls to $85, and the surplus falls to $25. If the trip costs more than $40, predict no deal.
- **Outside options move the limits.** If another buyer is ready to pay Maya $80, selling to Leo means giving that up. Her minimum for Leo becomes $80.
- **Gains are expected, not promised.** If the bike's frame is secretly cracked, Leo may end up worse off. A lie or a threat also breaks the reasoning that both chose a better position with fair knowledge.
- **Only the two traders are counted.** A deal can help both and still hurt someone else, such as a neighbor who now lives beside a noisy workshop.

### Contrasting Cases

|  | **A. Path across a yard** | **B. Dog in a rented flat** | **C. Non-example: land the city takes** |
| --- | --- | --- | --- |
| Story | Ben wants to cross Ana's yard as a shortcut | A tenant wants the landlord to allow a dog | The city needs a strip of an owner's land for a road |
| What changes hands | Permission to cross; Ana keeps the yard | Permission to keep a dog | The strip of land |
| Seller's WTA | $200 a year | $600 a year | $80,000 |
| Buyer's WTP | $500 a year | $400 a year | $200,000 (assumed value to the public) |
| Price | $350 | None works | $50,000, set without the owner's agreement |
| Result | Each gains $150; surplus $300 | No deal | Owner is $30,000 worse off; public is $150,000 better off |

What separates them:

- **A** shows that ownership need not be sold all at once. Ana can trade one permission (crossing) and keep the rest.
- **B** shows that "no deal" can be the right prediction. At $500, for example, the landlord gets $100 less than needed and the tenant pays $100 more than the dog is worth to them. **Both** would be worse off.
- **C** is not a voluntary trade. The combined gain is positive ($150,000 − $30,000 = $120,000), yet one side loses. Many legal systems let a government take land if it pays compensation, often set near the going market price, which can be below what this owner would have accepted.

The lesson from C: **a gain in total does not mean a gain for everyone.** When both sides freely agree with good information, their agreement is a reason to expect each gains. When one side is forced, you have to check each side separately.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why raising the price does not change the surplus.

> [!check]- Answer & Why  
> Each extra dollar of price adds one dollar to the seller's gain and removes one dollar from the buyer's gain. The two cancel, leaving WTP − WTA. This holds while the price stays between the two limits. Outside them, the model predicts that one side refuses, so there is no surplus to split.

> [!question] 2. Discrimination  
> Which statement is correct, and what is wrong with the other two?
>
> - (i) "The buyer's WTP is $90 and the seller's WTA is $120. At $105 they split the difference fairly."
> - (ii) "The buyer's WTP is $120 and the seller's WTA is $90. At $115 the trade is good for both."
> - (iii) "At $115 the seller gets most of the gain, so the buyer lost."

> [!check]- Answer & Why  
> **(ii) is correct.** $115 lies between $90 and $120, so the seller gains $25 and the buyer gains $5.
>
> **(i)** has the limits the other way round: WTP is below WTA. At $105 both would be $15 worse off, so predict no deal. A midpoint does not create a gain.
>
> **(iii)** confuses a small share with a loss. The buyer is still $5 better off than without the deal.

> [!question] 3. Novel transfer  
> A city agency proposes a rule: no used bike may be resold for more than $55. Maya's WTA is $60 and Leo's WTP is $100. Assuming everyone follows the rule, what happens, who is affected, and by how much? Would your answer change if Maya's WTA were $40?

> [!check]- Answer & Why  
> **With WTA $60:** no legal price works, because the highest permitted price is below Maya's minimum. She keeps the bike and the $40 surplus never appears. Both miss out, including Leo, the buyer a low price limit might seem to help.
>
> **With WTA $40:** a deal can happen between $40 and $55. The surplus is $100 − $40 = $60. The rule now limits the split: Maya gains at most $15, and Leo gains at least $45.
>
> The same rule can **block** one deal and only **reshape** another. This does not settle whether the rule is a good idea, since the agency may have other aims. It tells you what the rule does to this pair.

> [!question] 4. Spiral link: expected loss  
> A tenant will pay up to $400 a year to keep a dog. The landlord would bear any damage. Out of every 100 such dogs, 10 cause $2,000 of damage in a year and the rest cause none. The landlord also counts the hassle as $50. Find the landlord's WTA, the price range, and the surplus. What happens if 25 in 100 dogs cause that damage?

> [!check]- Answer & Why  
> **Expected loss** is (10 ÷ 100) × $2,000 = $200. Adding $50 of hassle gives a WTA of **$250**, assuming the landlord weighs the risk at its average cost.
>
> **Price range:** $250 to $400. **Surplus:** $150.
>
> **At 25 in 100:** expected loss is $500, so WTA is $550. This is above the tenant's $400, so predict no deal under these terms.
>
> The landlord is the risk bearer here, and that risk raises the minimum price. A landlord who is very wary of a sudden $2,000 bill might ask for even more than $250.

### Retention Anchors

**Primitives**

- **WTP:** the buyer's maximum.
- **WTA:** the seller's minimum, shaped by what the seller gives up.
- **Surplus:** WTP − WTA, the joint gain when a trade happens.

**Causal edges**

- WTP at least WTA → a price can exist that suits both.
- WTP below WTA → no voluntary deal.
- Price moves → the split changes; the surplus does not.
- Costs of making the deal → surplus shrinks, and may vanish.
- A price limit imposed from outside → may reshape a deal or block it.

**Refuted misconception**

- "Every trade has a winner and a loser." In a freely chosen, well-informed trade with a price strictly between the limits, **both gain**. A smaller share is not a loss. Forced or deceived exchanges must be checked side by side.
