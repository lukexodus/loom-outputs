## Four Markets That Surprise Us

### Advance Organizer

This chapter is about how rewards and penalties shape what people do, and this unit gives you the first habit: **when a rule or price changes, ask who changes what they do next.**

It matters for judging pricing policies, regulations, pay schemes and rivalries between firms. The obvious effect of a change is often only part of the story.

**Quick refresher:** in everyday buying and selling, a seller sets terms and a buyer chooses whether to accept them. The money a seller takes in, its *revenue*, is price times the number sold.

> [!question] Entry Prediction: write these down and keep them  
> For each case, write (1) **who** changes behavior next, (2) **what** they do, and (3) your chance of being right, such as "60%". A wrong written prediction is useful, because you can see exactly what you missed.
>
> **A. Rent freeze.** A city bans rent increases on existing apartments. Does this help people who rent?
>
> **B. Sealed-bid auction.** Each buyer secretly writes down an offer (a *bid*), and the highest bid wins. The rule changes so the winner pays the *second-highest* bid instead of their own. Does the seller get less money?
>
> **C. Delivery bonus.** An app raises a rider's pay from $4 to $5 per delivery at dinner time. Does each rider earn more per shift?
>
> **D. Price war.** One of two neighboring coffee shops cuts its price from $5 to $4. Will it take in more money next month?

> [!check]- Answer & Why  
> These are not final verdicts. Each depends on how people respond.
>
> - **A:** Current tenants pay less than they otherwise would. Next, tenants decide whether to move and owners decide whether to keep renting. "People who rent" may not all be affected the same way.
> - **B:** With unchanged bids, the seller would get less. But bidders have a reason to bid differently.
> - **C:** With the same riders and orders, yes. But more riders may log on.
> - **D:** It depends first on customers and then on the other shop.
>
> Keep your original wording. Later units return to these cases with sharper tools.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the delivery bonus

Suppose that during one dinner shift, 20 riders share 200 deliveries at $4 each. Each rider makes 10 deliveries and earns $40.

The app raises the pay to $5, hoping to attract effort and speed up service. At first glance, each rider now earns $50.

But a $50 shift is more attractive than a $40 shift. Suppose 5 more people log on, while customers still place 200 orders. Now 25 riders make 8 deliveries each, and each earns $8 \times \$5 = \$40$.

#### Representational: separate the two steps

|  | Old rule | New rule, behavior held fixed | New rule, after riders respond |
| --- | --- | --- | --- |
| Pay per delivery | $4 | $5 | $5 |
| Riders | 20 | 20 | 25 |
| Deliveries per rider | 10 | 10 | 8 |
| Earnings per rider | $40 | $50 | $40 |
| App's total rider pay | $800 | $1,000 | $1,000 |

Read across the earnings row: first $+\$10$, then $-\$10$, for a total change of zero.

The app's bill behaves differently: first $+\$200$, then no further change, because the number of orders stayed at 200. **Always say whose result you are measuring.**

#### Abstract: name the parts

- An **incentive** is a reward or penalty attached to an action, which can make someone more or less likely to choose it. It may involve money, time, hassle or reputation.
- A **first-order effect** is what the change does if everyone keeps behaving as before.
- A **second-order effect** is the *additional* change that happens because people behave differently in response. Here it includes all later rounds of response.

$$
\text{Total effect} = \text{First-order effect} + \text{Second-order effect}
$$

For rider earnings: $0 = (+10) + (-10)$.

```mermaid
flowchart TD
    A["Rule or price changes"] --> B["First-order: apply it to old behavior"]
    A --> C["Incentives change"]
    C --> D["Some people act differently"]
    D --> E["Second-order: results shift again"]
    D --> F["Others now face a new situation"]
    F --> C
    B --> G["Total effect"]
    E --> G
```

The loop matters: one person's response can change someone else's incentives.

---

### First-Principles Mechanism & Misconceptions

#### Why responses happen

People choose actions partly according to what those actions bring them. Change what an action brings, and a different choice may now look better. Those new choices can change what is best for others, as when extra riders reduce the orders left for each existing rider.

A second-order effect can be large, small or zero. Check four things:

1. **Notice:** Do people know about the change?
2. **Ability:** Can they actually act differently?
3. **Size:** Is it worth the bother to them?
4. **Time:** How quickly can they respond?

If the app allows no new riders and nobody else changes behavior, the $50 result stands. If only 2 riders join, each of the 22 earns about $45. The size of the response matters, not just its direction.

#### Misconception 1: "A policy does what its designers intended"

> [!question] Predict  
> A daycare starts fining parents who collect their children late. The aim is fewer late pickups. Must late pickups fall?

> [!check]- Answer & Why  
> **No.** In a well-known field study of daycare centers in Israel (Gneezy and Rustichini, 2000), late pickups *increased* after a small fine was introduced.
>
> **Refute:** The designer's aim does not control how parents read the new rule.
>
> **Repair:** Ask what incentive parents actually experience. One explanation is that the fine made lateness feel like a service they could buy, replacing some of the guilt. That is an interpretation, and one study does not show that all fines backfire.

#### Misconception 2: "People behave the same after the rules change"

> [!question] Predict  
> A government taxes each house by its number of windows. It forecasts income by counting today's windows. What could go wrong?

> [!check]- Answer & Why  
> Owners can block up windows or build houses with fewer of them. This happened under England's historical window tax.
>
> **Refute:** The forecast used old behavior under a new rule, so it captured only the first-order effect.
>
> **Repair:** Ask who can avoid the tax, how, and how quickly. Do not jump to "everyone will respond": some owners may keep every window.

---

### Contrasting Cases

A second-order effect does not always defeat a policy. Compare these four cases.

| Change | First-order | Response | Second-order role |
| --- | --- | --- | --- |
| 10-cent bag charge, aimed at reducing bags | Shoppers using 1,000 bags pay $100 | Bag use falls to 400 | **Helps** the goal; charges collected fall to $40 |
| Rent freeze | Current tenants avoid an increase | Tenants and owners change plans | **Can work against** access for newcomers |
| Auction payment rule | Seller receives less at old bids | Bidders raise bids | **Offsets** the first-order fall |
| Non-example: $5,000 rent limit where all rents are near $1,000 | No rent changes | No reason to act differently while this stays true | **None expected** |

#### Looking closer: rent

Suppose a $1,000 rent would have risen to $1,100. A freeze first saves the current tenant $100 a month and costs the owner the same. The tenant now has more reason to stay. The owner has more reason to consider selling or redeveloping the apartment.

Real evidence comes from a San Francisco rule that *limited* rent increases, which is milder than a total freeze. Researchers found that covered renters became about 20 percent less mobile, and affected landlords cut rental housing by 15 percent. The same work concluded that the rule protected existing tenants in the short run but likely raised market rents over the long run. This helps some renters while potentially hurting others. Design details and local conditions can change the size of these effects. [aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20181289)

#### Looking closer: auction

Three bidders can each resell an item: Ana for $100, Ben for $80, Cam for $60.

| Situation | Bids: Ana, Ben, Cam | Ana pays |
| --- | --- | --- |
| Winner pays own bid | $80, $65, $48 | $80 |
| New rule, old bids | $80, $65, $48 | $65 |
| New rule, new bids | $100, $80, $60 | $80 |

Why bid your full resale amount under the new rule? Your bid decides *whether* you win, while someone else's bid decides *what* you pay. Bidding lower can lose a profitable purchase. Bidding higher can win one at a loss. This assumes bidders understand the rule, care only about their own money and do not coordinate.

The first set of bids is illustrative, chosen to show an exact offset. A real auction could bring in more or less after the change.

---

### Faded Example: the coffee price war

Shops A and B each sell 100 cups at $5, so each takes in $500. A cuts its price to $4. We track revenue only, not what remains after paying expenses.

**Step 1, completed for you:** Hold all behavior fixed. A sells 100 cups at $4 and takes in $400. The first-order effect is $-\$100$, because each old sale now brings in less.

> [!question] Step 2: customers respond  
> A now sells 160 cups and B sells 40 at $5. What does each take in? Who has a reason to move next?

> [!check]- Answer & Why  
> A takes in $160 \times \$4 = \$640$. B takes in $40 \times \$5 = \$200$.
>
> B has a reason to respond because it has lost $300 of revenue. Stopping here would make A's price cut look like a success.

> [!question] Step 3: the rival responds  
> B also charges $4. Each shop now sells 110 cups. Find A's total change, then split it into first-order and second-order effects.

> [!check]- Answer & Why  
> A takes in $110 \times \$4 = \$440$, a total change of $-\$60$ from $500.
>
> The first-order effect is $-\$100$. The second-order effect is therefore $+\$40$: customers' move to A added $240, then B's response removed $200.
>
> Some new customers arrived, but not enough for either shop to recover its old revenue.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Why can a new rule's total effect differ from its first-order effect?

> [!check]- Answer & Why  
> The rule changes incentives, so some people may act differently. Their actions add a second-order effect and can change incentives for others. If nobody changes behavior, the total and first-order effects match.

> [!question] 2. Discrimination  
> A city doubles a parking fee. Classify each: (i) a driver parking for the same hours pays twice as much; (ii) some drivers now take the bus; (iii) nearby private lots react to the extra customers by changing their prices.

> [!check]- Answer & Why  
> (i) is **first-order** because behavior is unchanged. (ii) is **second-order** because drivers respond. (iii) is also **second-order** here, as a later round in which others respond to the drivers.

> [!question] 3. Novel transfer  
> A help line pays workers a $1 bonus for every call they finish. The manager wants more customers helped. Predict a first-order effect, a plausible second-order effect, and one thing you would check.

> [!check]- Answer & Why  
> **First-order:** at the old number of calls, the company pays an extra $1 per call.
>
> **Plausible second-order:** workers rush or end difficult calls early. Customers call back, so finished calls rise without more problems being solved.
>
> **Check:** repeat calls or the share of problems solved. Workers might instead just work more efficiently, so rushing is a prediction to test, not a certainty.

> [!question] 4. Link to chance-weighted averages  
> Return to the coffee shops. A estimates an 0.8 chance that B matches the $4 price. A takes in $440 if B matches and $640 if not. Should A expect more than its current $500?

> [!check]- Answer & Why
>
> $$
> 0.8(440) + 0.2(640) = \$480
> $$
>
> No. The expected revenue is below $500. The likely response of the rival belongs in the decision *before* the price is cut.
>
> If $p$ is the chance of matching, revenue is $640 - 200p$. It beats $500 only when $p < 0.7$. This uses the simplified case in which B either fully matches or does not move.

---

### Retention Anchors

**Primitives**

- **Incentive:** a reward or penalty attached to an action.
- **First-order effect:** new rule, old behavior.
- **Second-order effect:** the additional change from responses.

**Causal chain**

- Rule changes → incentives change → some people respond → others may respond to them.

**Refuted beliefs**

- "Intentions determine results." Responses help determine results.
- "Behavior stays put." Check who notices, who can act, whether it is worth it and how long it takes.
- "Second-order effects always backfire." They can help, offset, oppose or be absent.

**Question to carry forward:** *Who changes behavior next?* Keep your four predictions with their confidence levels so you can revise them later.
