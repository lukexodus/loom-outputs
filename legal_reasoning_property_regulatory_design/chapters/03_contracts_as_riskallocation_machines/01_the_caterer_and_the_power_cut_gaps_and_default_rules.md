## The Caterer and the Power Cut: Gaps and Default Rules

### Advance Organizer

You already know when a promise binds (offer, acceptance, exchange) and how to read unclear words (text, context, tie-breakers). This unit handles a different problem: **there are no words at all** about what just happened.

| Problem | What the contract looks like | Tool |
| --- | --- | --- |
| Unclear words | "Deliver chicken" (which kind?) | Interpretation |
| **No words** | Nothing about power cuts | **Gap filling (this unit)** |
| Words the law will not allow | "We owe nothing, even for fraud" | **Limits on agreement (this unit)** |

A contract moves risk between people. To see where a risk lands, you must know what happens when the contract is silent, and when its words are overruled.

> [!question] Entry Prediction  
> Ramon pays Nena, a caterer, $600 to deliver lunch for 80 people at noon. Their messages cover menu, price, time and address. At 9 a.m. the power fails, her electric ovens stop, and no lunch arrives. Ramon buys replacement food for $900.
>
> Predict: (a) Does Nena owe anything? (b) Could they have agreed on a different answer beforehand?

> [!check]- Answer & Why  
> (a) Silence does not mean nobody owes anything. A legal system usually has a rule waiting for this situation. The exact result depends on that rule and on facts such as whether Nena could have worked around the cut.
>
> (b) Usually yes, for a risk like this one. It mainly affects the two of them, so they can normally decide who carries it. Some other rules cannot be changed, as you will see.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete case

Nena and Ramon live in Port Alba, an **invented** town whose rules we can state exactly. Its Supply Rule says:

> If a supplier does not deliver on time, the supplier returns the money paid and also pays the customer's extra cost of replacing the goods. **Exception:** no extra cost is owed if an outside event, which reasonable care could neither prevent nor work around, stopped delivery. The parties may agree otherwise.

Ramon's extra cost is $900 − $600 = **$300**. Nena also lost $250 of ingredients.

**Worked example: apply the rule**

1. **Is there a written term about power cuts?** No. So the contract has a gap.
2. **Did Nena deliver on time?** No. The rule is triggered, so she returns the $600.
3. **Does the exception save her from the extra $300?** A power cut is an outside event, but that is only half the test. We must also ask whether reasonable care could have worked around it.

| Fact | Could care have worked around it? | Ramon receives | Who carries the losses |
| --- | --- | --- | --- |
| Cut was announced the day before | Yes: cook elsewhere or rent a generator | $600 + $300 | Nena: $300 extra and $250 ingredients |
| Sudden cut across the whole town, no backup to be had | No | $600 | Ramon: $300 extra. Nena: $250 ingredients |

The contract's words are the same in both rows. One fact changes who pays.

#### Step 2: Name the parts

- An **incomplete contract** is one that does not say what happens in some situation that can actually arise. Nena and Ramon's messages are incomplete about power cuts.
- A **default rule** is a rule that fills such a gap and applies **unless the parties change it**. The Supply Rule is one.

Almost every real contract is incomplete, often for a sensible reason. Suppose a problem arises in 1 job out of 1,000 and costs $200. Its expected loss is $0.20. If bargaining over a clause takes $15 worth of time, writing it is not worth it, because the clause could never save more than that small expected loss. Other gaps happen because nobody thought of the event.

#### Step 3: Some rules do not give way

Now change the story. Nena's fridge was dead all night. She **knows** the chicken is unsafe, serves it anyway, and guests get sick. Her receipt says: "Caterer is not responsible for any sickness, for any reason."

Port Alba's Food Rule says:

> A food seller must pay for harm caused by food the seller knew was unsafe. No agreement can remove this duty.

The receipt line does nothing against this duty. A **mandatory rule** is a rule that applies even if the parties agree otherwise. It cannot be **waived** (given up by agreement).

A real example: in the Civil Code of the Philippines, Article 1171 says an advance waiver of a claim for future fraud is void. "Void" means it has no legal effect. The same Code also has gap fillers. Article 1376 lets local custom fill in usual terms that were left out. [es.scribd.com](https://es.scribd.com/document/50848023/Oblicon-codal)

#### Step 4: The abstract rule

```mermaid
flowchart TD
    A[Something goes wrong] --> B{Does a mandatory rule cover this point?}
    B -- Yes --> C[The rule applies on that point, whatever was agreed]
    B -- No --> D{Does the contract speak to it?}
    D -- Clearly --> E[Follow the written term]
    D -- Unclearly --> F[Interpret: text, context, tie-breakers]
    D -- Not at all --> G{Do past dealings or trade usage answer it?}
    G -- Yes --> H[Use that answer]
    G -- No --> I[Apply the default rule]
```

This order is a working model for this course. Real legal systems differ in the details.

**Invariant:** silence lets the background rule in. Clear words can push a default rule out. They cannot push a mandatory rule out.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![A tiled floor where a missing tile exposes a base layer labeled default rule, and a bolted steel plate labeled mandatory rule covers one written tile.](Attachments/ch03_it01_v1.webp)
*Defaults lie beneath the written terms; mandatory rules sit on top of them.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

In the picture, tiles are written terms, the missing tile is a gap, the base floor is the default rule and the bolted plate is the mandatory rule. The analogy breaks in one way: a real floor has a base everywhere, but the law may have no ready answer for a particular gap, and a court must then work one out.

### First-Principles Mechanism & Misconceptions

#### Why have default rules?

A deal that had to cover every event would be slow and costly to make. A default rule supplies an answer for free. A well-chosen one gives the answer most people in that position would have picked, often by putting the risk on the **cheapest risk avoider** or the **best risk bearer**.

#### Which side would want to change it?

Look at the sudden, unavoidable cut. The default leaves the $300 extra cost on Ramon. Suppose such a cut hits 1 lunch in 100.

1. Expected cost of taking that risk over: 1/100 × $300 = **$3**.
2. Ramon is hosting an important event and would pay up to $20 more to be covered.
3. Nena handles many jobs, can spread the risk across them, and would accept it for $5.
4. Ramon values the change at more than Nena needs, so there is a joint gain of $20 − $5 = **$15**.
5. They can add: "Caterer pays replacement cost for any missed delivery, whatever the cause," and raise the price by something between $5 and $20.

If Ramon would pay only $2, no deal happens and the default stays. **A side wants a change when it gains from it, but the change happens only if that gain is enough to pay the other side.**

#### Faded example: your turn

A second Port Alba default says the caterer bears food spoilage until the food is served, unless agreed otherwise. At one venue, power fails during 5 jobs in 100, spoiling $1,000 of food. Nena can bring a generator for $40 per job. Ramon, who runs the venue, can switch on its built-in backup for $10. Either one fully prevents the loss.

> [!question] Fill the blanks
>
> 1. Expected loss with no backup: ____
> 2. Under the default, what does Nena do? ____
> 3. Who is the cheapest risk avoider? ____
> 4. What clause would they both gain from, and what price cut would work? ____

> [!check]- Answer & Why
>
> 1. 5/100 × $1,000 = **$50**.
> 2. She brings her generator, because paying $40 is better than facing $50.
> 3. **Ramon**, at $10.
> 4. "Venue supplies backup power and bears any spoilage if it does not." The joint gain is $40 − $10 = $30. A price cut between **$10 and $40** leaves both better off. Ramon then switches on the backup, because $10 is less than the $50 loss he would otherwise expect. The clause moves both the risk and the incentive to prevent it.

#### Misconception 1: "If the contract is silent, nobody owes anything"

> [!question] Predict  
> Nena says, "Show me where I promised anything about power cuts." Does that settle it?

> [!check]- Answer & Why  
> **Refute:** No. She promised lunch at noon, and the Supply Rule states what follows when it does not arrive.
>
> **Repair:** Silence about an event means "look for the gap filler": past dealings, trade usage, then the default rule. It does not mean "the loss stays wherever it fell."

One boundary: gap fillers complete a deal that exists. If so much is missing that nobody can tell what was promised, there may be no binding contract to complete.

#### Misconception 2: "Every legal rule can be contracted around"

> [!question] Predict  
> Nena prints the "not responsible for any sickness" line in bold, and Ramon signs it. Does that protect her when she knowingly served unsafe chicken?

> [!check]- Answer & Why  
> **Refute:** No. Bold print and a signature show agreement, but the Food Rule says agreement cannot remove this duty. The guests never signed anything either.
>
> **Repair:** First ask what *kind* of rule you face. Only then ask what the words say.

**How to tell which kind you have**

| Clue | Likely kind |
| --- | --- |
| "Unless otherwise agreed" | Default |
| "Any agreement to the contrary is void" or "may not be waived" | Mandatory |
| No signal either way | Ask what the rule protects. Court decisions may settle it |

Rules tend to be mandatory when they protect people outside the deal, protect someone who cannot check what the other side knows, or would be pointless if waivable (as with permission to commit fraud).

#### "Cannot be waived" is not "always obeyed"

Suppose 100 customers are harmed while holding Nena's "not responsible" receipt. Many believe the paper, and only 20 end up claiming and winning $200 each. The chance of enforcement is 20\%, so the expected payment per harm is 0.2 × $200 = $40.

If throwing out the bad food costs Nena $100, a seller who weighs only money might still serve it. The useless clause has an effect in practice because it discourages claims. Writing the rule in stronger words would not by itself raise the 20%. Informing customers or making claims cheaper might.

### Contrasting Cases

| Case | What you see | Category | Result |
| --- | --- | --- | --- |
| A. Nothing about power cuts, no past practice | No words | Gap | Default rule fills it |
| B. Nena brought plates free on the last five orders; nothing is said this time | No words, but a pattern | Gap | Past dealings likely fill it: plates expected |
| C. "If a power cut stops cooking, refund the price and nothing more" | Clear words | Term replaces default | Ramon gets $600, not the extra $300 |
| D. "Lunch includes refreshments," and they dispute whether that means drinks | Unclear words | **Non-example:** not silence | Interpret the word first |
| E. "No responsibility even for food known to be unsafe" | Clear words against a mandatory rule | Override | Clause has no effect on that point |

Compare C and E. Both are perfectly clear. C works because it changes a default. E fails because it attacks a mandatory rule. **Clarity cannot rescue a term the law does not allow.**

Gaps also invite opportunistic reading. A supplier might treat any outside event as a free escape. The words "reasonable care" block that move. They are an open-ended standard, so they fit varied facts, but the two sides may argue over what was reasonable.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory: what is the difference between a default rule and a mandatory rule, and why is a contract's silence not the end of the question?

> [!check]- Answer & Why  
> A default rule applies unless the parties change it. A mandatory rule applies even if they agree otherwise. Silence is not the end because past dealings, usage or a default rule can supply the missing term, and a mandatory rule applies regardless.

> [!question] 2. Discrimination  
> A painter's contract raises three disputes. Classify each as gap, unclear words, or blocked by a mandatory rule.  
> (a) "Paint the house white," but there are many whites.  
> (b) Nothing says who pays if rain ruins a fresh coat.  
> (c) The painter's clause lets him lie about which paint he used without any consequence.

> [!check]- Answer & Why  
> (a) **Unclear words:** the term exists, so interpret it.  
> (b) **Gap:** check past dealings and usage, then the default rule.  
> (c) **Blocked,** where the law forbids waiving claims for future fraud. Allowing it would give permission for the very conduct the rule exists to stop.

> [!question] 3. Novel transfer  
> A phone repair shop says nothing about lost photos. The local default puts that loss on the shop unless agreed otherwise. Data is lost in 3 repairs out of 100, at a cost of $400 to the customer. A backup costs the customer $2 of effort, or the shop $9. Either backup fully prevents the loss.  
> Would they gain by changing the default? Would your answer also let the shop escape claims for staff who deliberately steal photos?

> [!check]- Answer & Why  
> Expected loss is 3/100 × $400 = $12. Under the default, the shop would back up, since $9 is less than $12. The customer can do it for $2, so there is a joint gain of $7. A clause such as "customer backs up first and bears any data loss from the repair," with a discount between $2 and $9, benefits both.
>
> It should not be read as covering deliberate theft. That is a different risk, one the customer cannot prevent with a backup, and a mandatory rule would typically block any attempt to waive it. The broad wording "any data loss" is worth narrowing for this reason.

> [!question] 4. Spiral link  
> Return to the borrowed camera that fell in the river. The friends said nothing about accidents. One town rule says "the borrower always pays." Another says "the borrower pays if they failed to take reasonable care." Both are defaults. What does each do, and who would want to change the first?

> [!check]- Answer & Why  
> Both fill the same gap. "Always pays" is a **bright-line rule:** easy to predict, but it charges even a careful borrower hit by bad luck. "Reasonable care" is a **standard:** it fits the facts better but invites argument.
>
> Under the first, the borrower would want the change, for instance "I pay only if I was careless." It happens only if the borrower can offer the lender enough to make up for taking on the bad-luck risk. Being a default or mandatory rule is a separate question from being a bright line or a standard.

### Retention Anchors

**Primitives**

- **Incomplete contract:** silent on something that can happen.
- **Default rule:** fills a gap; parties may change it.
- **Mandatory rule:** applies despite agreement; cannot be waived.

**Causal edges**

- Writing costs time → contracts stay incomplete → background rules matter.
- A default places a risk → it shapes who takes precautions.
- Gain to one side exceeds cost to the other → they have reason to change the default.
- Weak enforcement → even a mandatory rule may change little behavior.

**Refuted**

- ~~Silent contract means nobody owes anything.~~ A gap filler may impose a duty.
- ~~Any rule can be contracted around.~~ Mandatory rules cannot.
- ~~A void clause has no real effect.~~ It can still discourage people from claiming.

**Three questions for any clause:** What happens if it is silent? Could the parties change that? Who would want to, and could they pay for it?
