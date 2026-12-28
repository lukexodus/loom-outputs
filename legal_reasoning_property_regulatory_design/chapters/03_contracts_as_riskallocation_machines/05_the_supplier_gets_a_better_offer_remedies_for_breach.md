## The Supplier Gets a Better Offer: Remedies for Breach

### Advance Organizer

A café owner, Nora, and a furniture maker, Sam, sign a one-line agreement:

> "Sam will supply 50 chairs by 1 May for $2,000."

Nora reads "will supply" as "these chairs are coming, no matter what." Sam reads it as "I deliver, or I make it right with money." Then another buyer offers Sam $3,200 for the same chairs.

The sentence says nothing about what happens if Sam walks away. That is a gap, and the law fills it.

**Goal.** Work out the payment that leaves the other side as well off as if the promise had been kept. Then predict whether breaking the promise still pays once suing costs money. (A **breach** is failing to do what a contract requires, with no valid excuse.)

**What you already have**

- **Gains from exchange** (*Selling a Used Bike*): a deal helps both sides when the buyer values the thing more than the seller does.
- **Default rule** (*The Caterer and the Power Cut*): a rule that fills a gap unless the parties agree otherwise.
- **Linear equations:** you can solve for the one unknown price at which two outcomes are equal.

**Use this procedure when** someone has broken, or is thinking of breaking, a contract, and you need to know what it will cost them in practice. This unit follows the common-law approach (used in England and the United States, for example) unless it says otherwise.

> [!question] Entry Prediction  
> Sam takes the $3,200 offer. Nora has paid nothing yet. She can buy similar chairs elsewhere for $2,500, plus $100 for rush delivery.
>
> Which will a court most likely do?
>
> 1. Fine Sam heavily for breaking his word.
> 2. Order Sam to deliver the chairs to Nora.
> 3. Order Sam to pay Nora some money. If so, how much?

> [!check]- Answer & Why  
> **Option 3, $600.** Nora must pay $500 more for chairs and $100 more for delivery. That $600 puts her where Sam's promise would have put her.
>
> **Why not 1?** The usual aim is to repair Nora's loss, not to punish Sam. His extra profit does not raise what he owes under this ordinary rule.
>
> **Why not 2?** Nora can get similar chairs elsewhere, so money can close the gap.

### Conceptual Why + Worked Example

#### Three ideas

**1. Expectation damages** are money that puts the non-breaking side where performance would have put them. "Expectation" means what they were entitled to expect. "Damages" means money a court orders one side to pay the other.

The usual purpose is to compensate rather than to punish, so extra money meant to punish is generally unavailable. The main exception is where the conduct is also a separate legal wrong, such as fraud. [courses.lumenlearning.com](https://courses.lumenlearning.com/montgomerycollege-masterybusinesslaw2/chapter/remedies/)

**2. Specific performance** is a court order to do the promised thing, such as deliver the goods. A court will not always force a promise to be performed. In the common law this is the exception, available when money would not be enough, and even then it can be refused. [lawcat.berkeley.edu](https://lawcat.berkeley.edu/record/1119936/files/fulltext.pdf)

**3. Efficient breach** is a breach where the breaking side gains enough to pay the other side's full loss and still come out ahead.

#### Why the money rule works this way

Think of two worlds: one where Sam keeps the promise, and one where he breaks it. Expectation damages are whatever makes Nora equally well off in both.

This gives Sam a price tag for walking away. If his gain from the new offer is bigger than the harm to Nora, he can pay the harm and keep the rest. If his gain is smaller, paying the harm would leave him worse off, so he keeps his promise.

#### The procedure

```mermaid
flowchart TD
    A["1. Is there a breach? Duty not met, no excuse"] --> B["2. Compare the kept-promise world with the broken-promise world"]
    B --> C{"3. Can money close the gap?"}
    C -- "Yes" --> D["4. Expectation damages"]
    C -- "No, nothing substitutes" --> E["Court may order specific performance"]
    D --> F{"5. Is suing worth it to the claimant?"}
    F -- "Yes" --> G["Breaker expects to pay: chance of winning x damages"]
    F -- "No" --> H["Breaker expects to pay: nothing"]
    G --> I["6. Breach pays if new offer exceeds contract price + expected payment"]
    H --> I
```

#### Worked example: Nora and Sam

Add one fact: the chairs cost Sam $1,500 to make, and he can make only one batch in time.

**Step 1. Is there a breach?** Yes. Sam had a duty to supply. A better offer is not an excuse, and no exception in the contract covers it.

**Step 2. Compare the two worlds for Nora.**

|  | Promise kept | Promise broken |
| --- | --- | --- |
| Pays for chairs | $2,000 | $2,500 |
| Rush delivery | $0 | $100 |
| Gets | 50 chairs | 50 chairs |

*Why:* we measure Nora's loss, not Sam's profit. She is $600 worse off.

**Step 3. Can money close the gap?** Yes. Similar chairs are on sale, so a court has no good reason to force Sam to deliver.

**Step 4. Compute the damages.** When the claimant has not paid anything yet:

$$
D = (R - K) + X - S
$$

- $D$ = damages
- $R$ = price of the replacement
- $K$ = contract price
- $X$ = extra costs caused by the breach
- $S$ = other costs the claimant now saves

So $D = (2500 - 2000) + 100 - 0 = 600$.

*Check:* Nora spends $2,600 and receives $600. Her net cost is $2,000, exactly as promised.

**Step 5. Does Sam gain by breaching, if he pays in full?**

| Sam's choice | Calculation | Profit |
| --- | --- | --- |
| Keep promise | 2,000 − 1,500 | $500 |
| Breach and pay | 3,200 − 1,500 − 600 | $1,100 |

Sam gains $600. Nora is no worse off. The new buyer is willing to pay $3,200, so we take it that they value the chairs at least that much. This is an efficient breach.

**Step 6. Find the break-even offer.** Let $N$ be the new offer and $C$ Sam's cost. Set the two profits equal:

$$
N - C - D = K - C \quad\Rightarrow\quad N = K + D
$$

*Why:* Sam's making cost is the same either way, so it cancels. Here $N = 2000 + 600 = 2600$. With full damages, breach pays only above $2,600.

#### Now add the real world: suing costs money

Damages on paper are not money in Nora's hand. She has to bring the claim. In *Same Sign, Two Streets*, a rule's effect depended on whether anyone enforced it, and the same is true here.

Suppose Nora is certain to win, but suing costs her $700 that she cannot get back. (Who pays legal costs differs between legal systems.) She would spend $700 to collect $600, so she does not sue.

To isolate the money incentive, assume Sam pays only if sued, has no legal costs and does not care about his reputation. His expected payment is now **zero**, and any offer above $2,000 makes breach pay.

Take an offer of $2,300, from a buyer who values the chairs at exactly that. Sam gains $300 and Nora loses $600. The breach pays Sam even though it destroys $300 of value overall. It is not efficient.

Now suppose suing costs $200 and Nora wins in 80 of 100 similar cases. Across those 100 cases she collects 80 × $600 = $48,000, or $480 per case. That beats $200, so she sues. Sam's break-even offer becomes $2,000 + $480 = $2,480. Nora still averages $320 short: $600 loss − $480 collected + $200 spent.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 180" width="100%" role="img" aria-label="Number line of Sam's new offer. Below 2,000 he keeps the promise. Between 2,000 and 2,600 it depends on what he expects to pay. Above 2,600 breach pays even with full damages." fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
 <title>Sam's new offer and when breach pays (svg_diagram)</title>  
 <text x="340" y="20" font-size="15">When does breach pay? (svg_diagram)</text>  
 <rect x="40" y="40" width="133" height="55" fill="currentColor" fill-opacity="0.06" stroke="currentColor" />  
 <rect x="173" y="40" width="200" height="55" fill="currentColor" fill-opacity="0.15" stroke="currentColor" />  
 <rect x="373" y="40" width="267" height="55" fill="currentColor" fill-opacity="0.28" stroke="currentColor" />  
 <text x="106" y="72">Keep promise</text>  
 <text x="273" y="64">Depends on what</text>  
 <text x="273" y="82">Sam expects to pay</text>  
 <text x="506" y="72">Pays even with full damages</text>  
 <line x1="173" y1="95" x2="173" y2="112" stroke="currentColor" />  
 <line x1="373" y1="95" x2="373" y2="112" stroke="currentColor" />  
 <line x1="573" y1="95" x2="573" y2="112" stroke="currentColor" />  
 <text x="173" y="130">2,000</text>  
 <text x="173" y="148">contract price</text>  
 <text x="373" y="130">2,600</text>  
 <text x="373" y="148">price + damages</text>  
 <text x="573" y="130">3,200</text>  
 <text x="573" y="148">actual offer</text>  
 <text x="340" y="174">New offer to Sam (dollars)</text>  
</svg>

### Faded Example

A roaster promises a coffee shop a season's beans for $5,000. Nothing has been paid. The roaster gets an offer of $6,500 and can fill only one order. Replacement beans cost the shop $5,900, plus $300 in extra shipping. It saves no costs. Suing would cost the shop $500, and it would win 75 times in 100. Make the same assumptions about the roaster as we made about Sam.

> [!question] Fill the gaps
>
> 1. $D = (\_\_\_ - 5000) + \_\_\_ = \_\_\_$
> 2. Break-even offer with full damages: $5000 + ___ = ___$
> 3. Expected recovery: 75 in 100 of ___ = ___. Does the shop sue? ___
> 4. Break-even offer in practice: ___
> 5. Is the breach efficient at $6,500? Why?

> [!check]- Answer & Why
>
> 1. $D = (5900 - 5000) + 300 = 1200$. Both the price gap and the extra shipping are losses the breach caused.
> 2. $5000 + 1200 = 6200$.
> 3. 75 in 100 of $1,200 = $900. This exceeds $500, so the shop sues.
> 4. $5000 + 900 = 5900$. The roaster counts what it expects to pay, not what the rule says on paper.
> 5. **Yes.** $6,500 exceeds $6,200, so the roaster could pay the *full* loss and still gain $300. In practice it expects to gain $600, because enforcement leaves part of the loss with the shop. Judge efficiency using the full loss, and predict behaviour using the expected payment.

### Boundary Conditions & Failure Modes

| Situation | What changes |
| --- | --- |
| Sam can fill both orders | He has no need to breach to take the new offer |
| Nora already paid | She should get that payment back **plus** her further loss |
| Nora could easily limit her loss but does not | The avoidable part is generally not paid |
| A loss Sam could not reasonably foresee, or Nora cannot show with reasonable certainty | It may not be paid, such as hoped-for profits from a party he never heard about |
| A force majeure clause excuses the failure | There is no breach, so no damages for it |
| The promise is to perform personal work | Courts are very reluctant to order someone to work |
| Repeat business or reputation matters | Sam may keep the promise even if no one would sue |

**A contract clause can change the answer.** Add "Sam's total liability for non-delivery is limited to $200." If the cap is valid, Nora can recover at most $200. If suing costs her $300, the claim is not worth bringing. The text still shows a remedy, but it has little practical force.

**Legal systems differ.** Civil-law systems, which rely mainly on written codes, generally put enforced performance first. How often claimants actually obtain it there is debated, so check both the rule and the practice. [law.ox.ac.uk](https://blogs.law.ox.ac.uk/node/43416)

**"Efficient" does not mean "right."** The label compares gains and losses in money. Critics argue that it can miss what the promise was worth to the other side, and one well-known critique holds that such breaches can produce inefficient results. [lawcat.berkeley.edu](https://lawcat.berkeley.edu/record/1119936/files/fulltext.pdf)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The florist  
> A florist agrees to supply an event planner's flowers for $1,200, unpaid so far. The florist can fill only one order and is offered $1,700 by someone else. The planner can replace the flowers for $1,500 but must pay $150 for delivery. She no longer has to spend $50 collecting the original order. Suing costs $250, and she would win 50 times in 100. Assume the florist pays only if sued, has no legal costs and ignores reputation.
>
> a. What are the expectation damages?  
> b. Is breach efficient?  
> c. Will the planner sue, and what offer makes breach pay in practice?  
> d. A cheaper court cuts her suing cost to $100. What changes?

> [!check]- Answer & Why  
> a. $(1500 - 1200) + 150 - 50 = 400$. The saved trip reduces her loss.
>
> b. **Yes.** The break-even offer is $1200 + 400 = 1600$. At $1,700 the florist can pay in full and still gain $100.
>
> c. Expected recovery is 50 in 100 of $400 = $200, less than $250. **She does not sue.** Any offer above $1,200 makes breach pay, and the florist gains $500.
>
> d. $200 now exceeds $100, so she sues. The break-even offer rises to $1,400. The florist still breaches at $1,700, but now expects to pay $200. The rule about damages is unchanged. Only access to enforcement changed.

> [!question] Problem 2: The strip of land next door  
> Lea signs a written agreement to buy a strip of land beside her house from Omar for $80,000. It gives her the only space for a ramp her house needs, and it is worth $100,000 to her. Similar-sized strips elsewhere sell for $84,000. A developer, who values the strip at $90,000, offers Omar that amount.
>
> a. What remedy would you expect a court to give Lea, and why?  
> b. If money were measured by the $84,000 market figure, what would go wrong?  
> c. If the court orders the sale to Lea, could Omar pay her to release him? What if the developer's value and offer were $110,000?

> [!check]- Answer & Why  
> a. **Specific performance is likely.** A strip elsewhere cannot serve her house, so it is no real substitute. Courts have traditionally treated land as unique, though the order is not automatic.
>
> b. Lea would receive $4,000 for losing a gain of $20,000 ($100,000 − $80,000). Omar would gain $10,000 from the higher offer, pay $4,000 and keep $6,000. The land would move from someone who values it at $100,000 to someone who values it at $90,000. That destroys $10,000 of value.
>
> c. At $90,000, Omar would pay at most $10,000 for release, while Lea needs at least $20,000. **No deal**, and she gets the land. At $110,000, Omar would pay up to $30,000, so any figure between $20,000 and $30,000 helps both. An order to perform therefore need not stop the land moving. It gives Lea the power to say no, and so a share of the gain. This assumes the two can bargain without significant cost or hostility.

### Retention Anchors

**Decision triggers**

- "They got a better offer" → compare the new offer with contract price + expected payment.
- "There is no real substitute" → consider specific performance.
- "The contract says nothing about remedies" → apply the default rules.

**Invariants**

- Damages measure the **non-breaking side's loss**, not the breaker's profit.
- Nothing paid yet: $D = (R - K) + X - S$. Damages do not go below zero.
- Full damages: breach pays if $N > K + D$.
- In practice: replace $D$ with what the breaker expects to pay.
- These break-even rules assume one batch and the same cost to the supplier either way.

**Error traps**

- Assuming every breach is punished.
- Assuming a court will always force delivery.
- Treating damages written in law as money actually collected.
- Calling a breach efficient because it pays the breaker. It must still pay after the **full** loss is covered.
- Assuming a stronger remedy settles what happens. The claimant must still use it, and the two sides may bargain around it.
