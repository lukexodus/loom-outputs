## The Borrowed Camera Falls in the River: Who Bears the Loss?

### Advance Organizer

This chapter asks how rules change what people do. You can already read a rule's **trigger** and **consequence**, count risk across 100 cases, and compare one more step with its cost. This unit joins those skills.

The problem is that something gets broken, and nobody meant to break it. A rule, whether from an agreement, a statute or a court, decides whose pocket takes the hit. That choice also affects who bothers to be careful *before* anything happens.

> [!question] Entry Prediction  
> Mara borrows Theo's $600 camera to photograph a river. Clipping on its strap is a little annoying. Theo will not be there to watch.
>
> Suppose both friends know that **Theo bears any loss, no matter what**. Will Mara clip on the strap? If the rule flips so that **Mara always pays**, does anything change besides who hands over money? Commit to an answer.

> [!check]- Answer & Why  
> If Mara thinks only about her own costs, she skips the strap when Theo bears the loss. The strap costs her effort and saves her nothing. When she must pay, the strap protects her own money, so she wears it. The flip changes **how often cameras end up in the river**, as well as who pays.

---

### Intuition to Formalism (Concreteness Fading)

#### The scene, with numbers

Mara crosses the river on stepping stones. A camera that falls in is ruined. Picture 100 identical outings:

| What is done | Cost per outing | Cameras lost per 100 |
| --- | --- | --- |
| Nothing | $0 | 10 |
| Mara clips on the strap | $2 (the annoyance, in money) | 2 |
| Theo adds a waterproof, floating case | $30 | 2 |
| Both | $32 | 1 |

A **precaution** is a step that lowers the chance or size of a loss. The strap and the case are both precautions.

#### Worked example: five steps

**Step 1. Find the expected loss with no precaution.**

$$
\frac{10}{100} \times \$600 = \$60
$$

*Why:* this turns "it might fall" into an amount you can compare with a cost.

**Step 2. Price each precaution against what it saves.** Either one alone lowers expected loss from $60 to $12, a saving of $48. The strap costs $2 and the case costs $30.

*Why:* a precaution is worth taking only if it costs less than it saves.

**Step 3. Name who can prevent the loss most cheaply.** Mara can, for $2. She is the **cheapest risk avoider**: the party who can get a worthwhile reduction in risk at the lowest cost.

**Step 4. Check one more step.** With the strap on, adding the case lowers expected loss from $12 to $6. It spends $30 to save $6, so it is not worth it.

*Why:* some risk should be left over, because removing it costs more than it is worth.

**Step 5. Ask who can best carry the leftover.** Suppose Theo insures his gear. **Insurance** means paying a small certain sum (the **premium**) to someone who pays the large loss if it happens.

The insurer can do this through **pooling**, which means spreading losses across many people. Among 100 strapped outings, 2 cameras are lost, for $1,200 in total, or $12 each. With $3 of running costs, each owner might pay $15. Theo swaps a rare $600 shock for a small known cost.

Theo is then the **best risk bearer**: the party who can carry the loss with the least harm, usually by pooling or insuring it. Large savings can also help.

#### Now flip the rule

**Risk allocation** is how a rule or agreement decides which party a possible loss lands on. Compare three allocations. Here "careless" means crossing without the strap, and we assume the facts can be proved and the rule is enforced.

| Rule | What gets done | Who carries the leftover | Precaution cost + expected loss |
| --- | --- | --- | --- |
| **A:** Mara always pays | Mara straps | Mara ($12) | $2 + $12 = **$14** |
| **B:** Theo always bears | Mara skips; Theo buys the case | Theo ($12) | $30 + $12 = **$42** |
| **C:** Mara pays only if careless | Mara straps | Theo ($12) | $2 + $12 = **$14** |

Under B, Theo buys the case because $42 is still better than facing $60.

Rules A and C produce the same care but leave the leftover with different people. If Theo is insured and Mara has little money, C uses Mara to **prevent** and Theo to **bear**.

#### The picture

```mermaid
flowchart TD
    R["Rule or agreement places the loss"] --> B["That party expects to pay"]
    E["Proof and enforcement"] -->|"set how real this is"| B
    B --> Q{"Precaution costs less than it saves this party?"}
    Q -->|"Yes"| C["Party takes it and risk falls"]
    Q -->|"No"| N["Party skips it"]
    C --> L["Leftover risk"]
    N --> L
    L --> S["Carried, pooled or insured, or activity dropped"]
```

#### The invariant rule

A self-interested party takes a precaution when:

$$
\text{cost} < \text{drop in chance} \times \text{loss} \times \text{chance of being made to pay}
$$

For Mara under Rule A with sure enforcement, $2 < 0.08 \times 600 \times 1 = 48$, so she straps.

In words: **care follows the expected bill**. Prevention is cheapest when the bill reaches the cheapest avoider. Leftover risk hurts least when it rests with the best bearer.

#### Faded example: the borrowed bicycle

> [!question] Fill the gaps  
> Jun borrows Ana's $200 bike. With no precaution, 5 in 100 such loans end in theft. Locking it costs Jun $1 of hassle and cuts this to 1 in 100. A tracker costs Ana $15 and achieves the same cut.
>
> 1. Expected loss without and with a precaution?
> 2. Who is the cheapest risk avoider?
> 3. What happens if Ana bears all theft? If Jun does?
> 4. Jun must pay, but Ana only sometimes enforces this. Below what chance of enforcement does Jun stop locking?

> [!check]- Answer & Why
>
> 1. $0.05 \times 200 = \$10$ without, and $0.01 \times 200 = \$2$ with. The saving is $8.
> 2. Jun, because $1 is less than both $15 and the $8 saved.
> 3. **Ana bears:** Jun has no money reason to lock. Ana skips the tracker, since $15 + $2 = $17 is more than $10. Theft stays at 5 in 100. **Jun bears:** he locks, since $1 + $2 = $3 is less than $10.
> 4. Set cost equal to saving: $1 = 8e$, so $e = 1/8$. Below a 1 in 8 chance of being made to pay, the lock is no longer worth it to him on money grounds.

---

### First-Principles Mechanism & Misconceptions

#### Why allocation changes behavior

A precaution has a cost now and a benefit later: losses that do not happen. The person paying the cost asks, "Do **I** get the benefit?" If the saving goes to someone else, the reason to take the step weakens or disappears.

Allocation can also decide whether the activity happens at all. Suppose the outing is worth $20 to Mara, and lending costs Theo nothing except the risk. Under B, the joint result is $20 − $42, a loss of $22. No side payment makes that loan good for both, so Theo should refuse unless they agree on another rule.

#### Misconception 1: "Whoever physically caused it pays"

> [!question] Predict  
> Mara slips while wearing the strap. The strap snaps and the camera sinks. Her foot caused the fall. Under Rule C, what does she pay?

> [!check]- Answer & Why  
> **Refute:** she pays nothing, because she was not careless as the rule defines it.
>
> **Repair:** who caused the loss is a **material fact** that many rules consider. It does not by itself settle who pays. Read the rule's trigger and consequence.

#### Misconception 2: "Stricter rules always produce more care"

> [!question] Predict  
> Mara must now pay the $600 **plus a $900 penalty** for any loss. Does she become more careful than under Rule A?

> [!check]- Answer & Why  
> **Refute:** she was already wearing the only strap available to her. Her expected cost is now $2 + 0.02 \times 1500 = \$32$, more than the $20 the outing is worth to her. She does not borrow.
>
> **Repair:** a harsher rule can drive people away from a worthwhile activity without improving how they do it. It might also tempt them to hide the damage or dispute the claim.

#### Misconception 3: "Assigning risk only moves money"

Rows A and B in the table above refute this. Moving the bill changes who acts, which precaution is used and the total cost: $14 against $42.

#### Where the prediction can fail

- **Nobody knows the rule.** A rule cannot steer a choice the person does not connect to it.
- **The facts cannot be proved.** Under C, if Mara can always claim she wore the strap and Theo cannot show otherwise, C works like B.
- **Nobody enforces it.** A claimant must still act. The text may say "Mara pays" while practice says she rarely does.
- **The payer cannot pay.** Someone with $50 has less than $600 at stake, so the reason to take care is smaller.
- **The payer is fully insured.** The bill moves to the insurer, which can weaken care. Insurers often leave you paying part of each loss.
- **No precaution is worth its cost.** Flipping the rule may then change who pays without changing care.
- **People care about more than money.** Mara may wear the strap out of friendship.

#### A real-law anchor

Borrowing for your own benefit has a long legal history. One 1916 Illinois appeals decision said such a borrower must use extraordinary diligence but does not answer for accidental loss. That resembles Rule C with a demanding idea of "careless." Approaches differ, and some courts simply ask for ordinary care in the circumstances. [cite.case.law](https://cite.case.law/ill-app/203/120/)[saylordotorg.github.io](https://saylordotorg.github.io/text_introduction-to-the-law-of-property-estate-planning-and-insurance/s21-02-liability-of-the-parties-to-a-.html)

"Cheapest avoider" and "best bearer" are tools for judging a rule's effects. They do not tell you what the law in a particular place says, or settle what is fair.

---

### Contrasting Cases

**The buried pipe.** A small water company has a right to run its pipe under your garden. A right like this, to use someone else's land for a particular thing, is called an **easement**. You own the land, but not an unlimited right to do anything with every part of it.

Across 100 such gardens, digging breaks 5 unmarked pipes, at $1,000 each. A $20 marker per garden cuts this to 1. A survey paid for by the gardener costs $300 and does the same.

**The rental shop.** A shop rents out 1,000 cameras. The renter pays the first $50 of any loss and the shop pays the rest. With the same strap numbers, the renter saves $0.08 \times 50 = \$4$ by spending $2.

| Case | Who may physically cause it | Cheapest avoider | Likely best bearer | Lesson |
| --- | --- | --- | --- | --- |
| Friend's camera | Mara | Mara (strap) | Theo, if insured | Prevention and bearing can sit with different people |
| Buried pipe | The gardener's spade | Company: $20 marker saves $40 | Company, pooling across many pipes | The one causing the break need not be the best avoider |
| Rental camera | Renter | Renter | Shop, pooling across rentals | A loss can be **split** to keep care and spread the rest |

**Non-example:** the friends decide who pays the $8 to charge the camera battery. That cost is known and certain. It is an ordinary price question, with no uncertain loss to allocate.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without using the camera numbers, explain why moving a loss from one party to another can change how often the loss happens.

> [!check]- Answer & Why  
> A party weighs a precaution's cost against the loss it expects to avoid **for itself**. Moving the loss changes who gets that benefit. If the new bearer can take a different, cheaper or dearer precaution, or none, the chance of loss or the total cost changes. The effect depends on knowledge, proof and enforcement.

> [!question] 2. Discrimination  
> Rain leaks through an old roof into a rented flat. The tenant sees the first drip and can message the landlord for almost nothing. The landlord insures 40 flats. Who is the cheapest avoider, and who is the best bearer? Does "the rain caused it" answer either?

> [!check]- Answer & Why  
> For **further damage after the first drip**, the tenant is the cheapest avoider of delay, because only a message is needed. The landlord is likely the best bearer of roof damage, through insurance and many properties. The landlord may also be the best placed to prevent the leak itself through upkeep. "Rain caused it" answers neither question. A sensible rule could require prompt notice from the tenant and leave roof repair with the landlord.

> [!question] 3. Novel transfer  
> A storage contract says: "Customer bears all loss of or damage to stored goods, however caused." Each unit holds $800 of goods. Flooding ruins them in 4 of 100 units a year. Raised shelves cost the facility $5 per unit a year and cut this to 1. Waterproof bins cost a customer $40 a year and do the same. Customers cannot see the flood risk when choosing a facility.
>
> Who bears the loss? Who can prevent it most cheaply? Who can best carry it? What changes if the clause flips to "Facility bears"? Assume enforcement is certain.

> [!check]- Answer & Why
>
> - **Now:** the customer bears it. Expected loss is $32. Bins would make the customer's cost $40 + $8 = $48, so the customer skips them. The facility gains little from shelves, since it does not pay for floods and customers cannot reward it.
> - **Cheapest avoider:** the facility, at $5 to save $24.
> - **Best bearer:** likely the facility, if it can pool across many units or insure. One flood may hit many units together, which makes pooling within one building weak, so outside insurance matters.
> - **Flipped:** the facility installs shelves, since $5 + $8 = $13 is less than $32. Total expected cost falls by $19 per unit. Rent may rise to cover some of the facility's new cost.

> [!question] 4. Spiral link: parcels and margins  
> A courier breaks 3 of every 100 parcels, each worth $40. Extra padding costs $1 per parcel and cuts breakage to 1 in 100. Only the courier can add it. Does making the courier pay lead to padding? What if each parcel is worth $60?

> [!check]- Answer & Why  
> **At $40:** padding saves $2 \times \$40 = \$80$ per 100 parcels and costs $100. The courier does not pad. Making it pay changes who bears the loss but not this precaution.
>
> **At $60:** padding saves $2 \times \$60 = \$120$ for $100, so a courier that must pay will pad. The same rule can change behavior or leave it alone, depending on the margin.

---

### Retention Anchors

**Primitives**

- **Risk allocation:** where a rule or agreement puts a possible loss.
- **Cheapest risk avoider:** who can get a worthwhile risk reduction at the lowest cost.
- **Best risk bearer:** who can carry the leftover with the least harm, often by pooling or insuring.

**Causal edges**

- Rule → expected bill → reason to take care → chance of loss.
- Weak proof or enforcement → smaller expected bill → weaker reason.
- Allocation → whether the activity is still worth doing.

**Refuted**

- Causing a loss does not by itself mean paying for it.
- Stricter does not always mean safer.
- Moving risk can change much more than who hands over money.

**Audit habit:** Who bears it? Who can cheaply prevent it? Who can best carry the rest? Flip the rule and see whose choice changes.
