## Why Both Sides of a Trade Can Gain

### Advance Organizer

This chapter is about how people choose and why those choices can leave them better off. In *What One More Shift Really Costs*, the cost of one more choice was what you newly give up by making it, including your best alternative, and not money already spent.

Now put **two** choosers face to face, with one item between them. This unit answers three questions:

1. Will a sale happen?
2. Which prices could work?
3. Who gets how much out of it?

These questions come before any pricing rule or regulation, because a rule about price can change who benefits and whether the deal happens at all. The next unit lines up many buyers and sellers.

> [!question] Entry Prediction  
> Maya owns a used phone. She will part with it for no less than $120. Dev would pay as much as $200 for it. They agree on $150.
>
> Commit to answers before reading on. Who is better off? Has any value been created, given that no new phone was made?

> [!check]- Answer & Why  
> **Both are better off.** Maya receives $150 for something she would have given up for $120, so she is $30 ahead. Dev pays $150 for something worth $200 to him, so he is $50 ahead.
>
> **Value has been created: $80 of it.** The phone did not change, but it moved from someone who valued it at $120 to someone who values it at $200.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

Two new terms do most of the work.

- **Willingness to pay** is the *most* money a buyer would give up to get something. Dev's is $200.
- **Willingness to accept** is the *least* money an owner would take to give it up. Maya's is $120.

At exactly these amounts, the person is equally happy with or without the deal. Maya's $120 is an opportunity cost: it measures what she gives up by no longer having the phone.

To see what the sale does, add up what the two of them hold, valuing each item by what it is worth **to the person holding it**. Cash counts at face value. Dev starts with $200.

| Holder | Before the sale | After a $150 sale |
| --- | --- | --- |
| Maya | Phone, worth $120 to her | $150 cash |
| Dev | $200 cash | Phone, worth $200 to him, plus $50 cash |
| **Combined** | **$320** | **$400** |

There is still one phone and still $200 in cash. Yet the combined figure rose by $80.

Compare that with a $20 bet on a coin flip. The winner is up $20 and the loser is down $20, so the combined cash does not change.

<!-- tapestry-visual:start id=ch01.it04.v1 -->
![Before a sale, Maya holds a phone worth $120 to her and Dev holds $200, for a total of $320. After it, Maya holds $150 and Dev holds the phone, worth $200 to him, plus $50, for a total of $400. A separate coin-flip bet shows one person gaining $20 and the other losing $20.](Attachments/ch01_it04_v1.jpg)
*Same phone, same cash: the sale raises combined value by $80. The bet only shifts $20 between people.*
<!-- tapestry-visual:end id=ch01.it04.v1 -->

#### Step 2: The picture of all possible prices

Put price on a line. Maya's minimum and Dev's maximum mark off the stretch where neither of them objects.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="100%" role="img" aria-label="Price line showing the workable range and split (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
<title>Price line: workable range and split (svg_diagram)</title>  
<line x1="40" y1="100" x2="600" y2="100" stroke="currentColor" stroke-width="2" />  
<rect x="133" y="62" width="140" height="34" fill="currentColor" fill-opacity="0.12" stroke="currentColor" />  
<rect x="273" y="62" width="234" height="34" fill="currentColor" fill-opacity="0.28" stroke="currentColor" />  
<text x="203" y="84">Maya's gain $30</text>  
<text x="390" y="84">Dev's gain $50</text>  
<line x1="133" y1="55" x2="133" y2="108" stroke="currentColor" stroke-width="2" />  
<line x1="273" y1="45" x2="273" y2="108" stroke="currentColor" stroke-width="3" />  
<line x1="507" y1="55" x2="507" y2="108" stroke="currentColor" stroke-width="2" />  
<text x="273" y="36">Agreed price</text>  
<text x="86" y="92">Maya refuses</text>  
<text x="554" y="92">Dev refuses</text>  
<text x="133" y="126">Maya's minimum $120</text>  
<text x="273" y="145">Price $150</text>  
<text x="507" y="126">Dev's maximum $200</text>  
<path d="M133 155 V163 H507 V155" fill="none" stroke="currentColor" />  
<text x="320" y="185">Gains from trade: $80</text>  
</svg>

Slide the price and watch what changes.

| Price | Maya's gain | Dev's gain | Sum | Does it happen? |
| --- | --- | --- | --- | --- |
| $100 | −$20 | $100 | $80 | No, Maya refuses |
| $120 | $0 | $80 | $80 | Possible, Maya is indifferent |
| $150 | $30 | $50 | $80 | Yes |
| $180 | $60 | $20 | $80 | Yes |
| $200 | $80 | $0 | $80 | Possible, Dev is indifferent |
| $230 | $110 | −$30 | $80 | No, Dev refuses |

In the rows where no sale happens, the $80 is only what *would* be on paper. With no sale, nobody gets any of it.

#### Step 3: The general rule

Call the buyer's willingness to pay $B$, the seller's willingness to accept $S$, and the price $P$.

$$
\text{Buyer's gain} = B - P \qquad \text{Seller's gain} = P - S
$$

$$
(B - P) + (P - S) = B - S
$$

The price cancels out. **Gains from trade** are the value created by the exchange, $B - S$. The rule has three parts:

1. **Whether:** both can gain only if $B > S$.
2. **Which prices:** from $S$ to $B$. Strictly between them, both come out ahead.
3. **Who gets what:** the price splits $B - S$. A higher price shifts more of it to the seller.

For Maya at $150, her share is $30/80 = 37.5\%$, and Dev's is the other $62.5\%$.

For now, assume that both people know what is being traded, both are free to refuse, completing the deal costs nothing, and nobody else is affected. Each assumption is tested below.

#### Worked example: hiring help through an app

Lena wants a wardrobe assembled and would pay up to $75. Omar could do it in two hours. His best other use of that time is a delivery run that would net him $40. Getting to Lena's costs him $6 in fare. He bought his toolkit last year for $80. Assume he finds both jobs equally pleasant.

| Step | Working | Why this step |
| --- | --- | --- |
| 1. Find Omar's minimum | $40 + 6 = 46$ dollars | He must be repaid for the run he gives up and the fare he newly spends. |
| 2. Leave out the toolkit | $80 is ignored | It is sunk: taking or refusing this job does not change it. |
| 3. Test for a deal | $75 > 46$ | Lena's maximum clears Omar's minimum, so prices exist that suit both. |
| 4. State the range | $46 to $75 | Below it Omar declines; above it Lena does. |
| 5. Size the gain | $75 - 46 = 29$ dollars | This is the value the deal creates. |
| 6. Split at a $60 price | Omar $60 - 46 = 14$; Lena $75 - 60 = 15$ | The price divides the $29, and $14 + 15 = 29$ confirms it. |

> [!question] Your turn (faded example)  
> Kai paid $80 for a concert ticket. Today, going to the show is worth the same to him as $35 in cash, and he has no other buyer. Noor would pay up to $60. They settle on $45.
>
> Fill in: Kai's minimum = ___. Workable range = ___. Gains from trade = ___. Kai's gain = ___. Noor's gain = ___.

> [!check]- Answer & Why
>
> - **Kai's minimum: $35.** It reflects what he gives up *now*. The $80 is sunk.
> - **Range: $35 to $60.**
> - **Gains from trade:** $60 - 35 = \$25$.
> - **Kai's gain:** $45 - 35 = \$10$.
> - **Noor's gain:** $60 - 45 = \$15$.
>
> Kai may feel that he "lost $35" because he paid $80. That compares today with a past he cannot change. Compared with his real alternative today, keeping the ticket, he is $10 ahead.

### First-Principles Mechanism & Misconceptions

#### Why it works

People place different values on the same thing, because their needs, skills and alternatives differ. A voluntary trade moves the item from someone who values it less to someone who values it more. The difference is the new value. The freedom to refuse is what protects each side: an informed person says yes only if the deal looks at least as good as walking away.

```mermaid
flowchart TD
    A["Find buyer's maximum B and seller's minimum S"] --> C{"Is B above S?"}
    C -- "No" --> N["No price makes both better off"]
    C -- "Yes" --> R["Prices between S and B suit both"]
    R --> M["Item moves to the person who values it more"]
    M --> T["Combined value rises by B minus S"]
    R --> P["The chosen price divides that rise"]
```

#### Misconception 1: "The seller's gain is the buyer's loss"

This is called **zero-sum** thinking: whatever one side wins, the other loses.

> [!question] Predict  
> Maya bargains the price up from $150 to $180. She gains $30 more. What happens to Dev? Does this show that the trade is zero-sum?

> [!check]- Answer & Why  
> Dev gains $30 less. **The haggling over price is zero-sum**, which is why the idea feels right. **The trade itself is not**: at $180, Maya is still $60 ahead and Dev $20 ahead, compared with no sale.

**Repair:** keep two comparisons apart.

| Comparison | What changes | Zero-sum? |
| --- | --- | --- |
| One price against another price | Only the split | Yes |
| Trade against no trade | The total as well | No, when $B > S$ |

#### Misconception 2: "No value is created unless something new is made"

> [!question] Predict  
> Ana has a rice cooker she never uses. Ben has a desk lamp he never uses. Each wants what the other has, and they swap. No money changes hands and nothing is manufactured. Is anyone better off?

> [!check]- Answer & Why  
> **Both are.** Each gives up something worth little to them and receives something worth more. Production is one way to create value. Moving an existing thing to a person who gets more out of it is another.

**Repair:** value depends on the match between a thing and its holder, not only on the thing.

#### Where the rule stops working

| Assumption that fails | Example | What goes wrong |
| --- | --- | --- |
| Both know what is traded | Maya knows the battery is faulty; Dev does not. The phone is really worth $90 to him. | At $150, Dev is down $60 and Maya up $30. Combined value *falls* by $30, and freedom to refuse did not prevent it. |
| Both are free to refuse | Someone takes the phone by force. | Nothing ensures the taker values it more, and the owner is not repaid. |
| Nobody else is affected | A drum kit is sold to someone with thin apartment walls. | Buyer and seller gain, but the neighbors' lost quiet is missing from the sum. |
| The deal is costless | Dev must pay a courier $10. | The gain shrinks to $70, and the highest price he will pay Maya drops to $190. |

One more limit: $B > S$ makes a deal **possible**, not certain. If both hold out for a bigger share, they can walk away and lose the whole gain.

### Contrasting Cases

| Case | What moves | Both better off? | The deciding feature |
| --- | --- | --- | --- |
| Phone: $B = 200$, $S = 120$ | Phone for cash | Yes, at prices between | The buyer values it more |
| Phone: $B = 100$, $S = 120$ | Nothing | No deal to be had | The owner already values it more |
| Rice cooker for lamp | Two objects, no cash | Yes | Each values the other's item more |
| **Non-example:** $20 coin-flip bet | Cash only | No, one wins and one loses | Money changes hands and the total stays put |
| **Non-example:** forced handover | Phone | Not assured | No freedom to refuse |

The second row is not a failure. With $B = 100$ and $S = 120$, forcing a sale would move the phone to someone who values it less and destroy $20 of value.

In the bet, each player's chance-weighted money result before the flip is $0.5 \times 20 + 0.5 \times (-20) = 0$. People may still enjoy betting, but the money alone creates nothing.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Explain the mechanism  
> Without using numbers, explain why changing the price does not change the gains from trade, assuming the sale still happens.

> [!check]- Answer & Why  
> The price is money leaving one person and arriving with the other. Each extra unit of price helps the seller exactly as much as it hurts the buyer. What creates value is the item moving to someone who values it more, and that move is the same at any agreed price.

> [!question] 2. Discriminate  
> A seller's minimum is $50 and a buyer's maximum is $40. A friend says, "Agree on $45 and split the difference, so both win." Is the friend right?

> [!check]- Answer & Why  
> **No.** At $45 the seller receives $5 less than the minimum, and the buyer pays $5 more than the maximum. Both lose. Splitting a difference helps only when the buyer's maximum is *above* the seller's minimum.

> [!question] 3. Transfer to a new rule  
> Return to Lena (maximum $75) and Omar (minimum $46). To raise workers' pay, the app now requires at least $80 for this job. What happens, and does the rule help Omar here?

> [!check]- Answer & Why  
> **Lena declines, so no job happens.** The required price is above her maximum. Omar gets no $80; he does his delivery run and misses the chance to be better off by as much as $29.
>
> A price rule can change more than the split: it can remove the deal. This result is about this pair. A customer with a maximum above $80 would still hire, and that worker could earn more than at a lower price.

> [!question] 4. Link back to "one more shift"  
> Rosa can work a Saturday shift paying $90, with $8 in travel, or help a neighbor move, with no travel. She also paid $40 last month for a course she cannot get refunded. She finds both options equally tiring. The neighbor would pay up to $100. Find Rosa's minimum, the price range and the gains from trade.

> [!check]- Answer & Why
>
> - **Rosa's minimum: $82.** By helping, she gives up the shift's net $90 - 8 = 82$ dollars.
> - **The course fee is irrelevant.** It is sunk under either choice.
> - **Range: $82 to $100.**
> - **Gains from trade:** $100 - 82 = \$18$.

### Retention Anchors

**Primitives**

- **Willingness to pay ($B$):** the most a buyer would give up.
- **Willingness to accept ($S$):** the least an owner would take, based on what they give up now.
- **Gains from trade:** $B - S$, when the item moves from seller to buyer.

**Causal edges**

- $B > S$ → a price range exists that suits both.
- Item moves to the higher valuer → combined value rises.
- Higher price, sale still happening → seller gets more, buyer gets less, total unchanged.
- Price forced outside the range → one side refuses → the gain is lost.
- Hidden faults, force or harm to others → "they traded" no longer shows that value rose.

**Refuted**

- "Trade is zero-sum." Only the fight over price is.
- "Nothing new was made, so nothing was gained." Changing who holds a thing can create value.
