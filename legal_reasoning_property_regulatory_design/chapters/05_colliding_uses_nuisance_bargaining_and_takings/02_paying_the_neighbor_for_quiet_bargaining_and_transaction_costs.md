## Paying the Neighbor for Quiet: Bargaining and Transaction Costs

### Advance Organizer

The welding shop and the music school raised a question: **who wins?** This unit asks what happens **the day after someone wins**.

Two refreshers:

- **Used bike:** a sale can happen when the buyer's willingness to pay is above the seller's willingness to accept, and the gap between them is surplus (joint gain).
- **Welding shop:** nuisance means unreasonable interference, the harm runs both ways, and the court decides who holds the entitlement (the right).

The new idea is that **a right can sometimes be traded, much like a bike.** Whether it gets traded depends on how hard the deal is to make.

> [!question] Entry Prediction  
> A court rules that the music school has a right to quiet from 4 to 7 pm and orders the welder to stop welding in those hours.
>
> For one year, welding then is worth $9,000 to the welder. Quiet is worth $6,000 to the school. The two owners get along and can talk easily.
>
> A month later, is the welder welding at 5 pm? Write down yes or no, and why.

> [!check]- Answer & Why  
> **Quite possibly yes, and lawfully.** The welder can offer the school, say, $7,500 to agree to the noise. The school prefers $7,500 to quiet worth $6,000. The welder prefers paying $7,500 to losing work worth $9,000.
>
> The court decided **who must ask whom for permission**. It did not necessarily decide whether welding happens.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete deal

**Bargaining over a right** means that the person who holds a right agrees to give up some or all of it in return for something, usually money.

Here the school could promise not to enforce its order during certain hours. The school is selling permission. The welder is buying it.

Now run the story under **both possible rulings** and **two sets of values**. Assume for now that dealing costs nothing, and that the three hours are traded as one block.

| Values for one year | School holds the right to quiet | Welder holds the right to weld |
| --- | --- | --- |
| Welding $9,000, quiet $6,000 | **Welding.** Welder pays school between $6,000 and $9,000 | **Welding.** No payment, since the school will not offer $9,000 |
| Welding $4,000, quiet $6,000 | **Quiet.** No payment, since the welder will not offer $6,000 | **Quiet.** School pays welder between $4,000 and $6,000 |

Read across each row: **the use is the same.** Read the payments: **they are very different.**

#### Step 2: Add the friction

Deals take effort. **Transaction costs** are the costs of getting a deal made and kept, **over and above the price paid to the other side**:

- finding everyone who has to agree
- learning who holds what right and what it is worth
- meeting and haggling
- writing the agreement
- checking that it is followed and acting if it is not

A trade is worth making only if the joint gain is **bigger than these costs**.

#### Worked Example: the same neighbors, cheap versus costly

Welding is worth $9,000 and quiet is worth $6,000.

**1. Name the starting holder.** The school holds the right. *Why first:* the holder is the seller, so this tells you which way money can move.

**2. Find the gain from moving the right.** $9{,}000 - 6{,}000 = 3{,}000$. *Why:* this is all the two of them have to share. It also has to cover the cost of dealing.

**3a. Cheap case.** The welder's costs are $300 and the school's are $200.

- The school needs a price above $6{,}000 + 200 = 6{,}200$.
- The welder needs a price below $9{,}000 - 300 = 8{,}700$.

A price exists, so they deal. **Welding happens.** The joint gain after costs is $2,500.

**3b. Costly case.** Each side's costs are $2,000.

- The school needs more than $8,000.
- The welder will pay less than $7,000.

No price works. **The school gets quiet**, and the $3,000 gain is never collected.

**4. Flip the ruling.** Now the welder holds the right. The school values quiet at only $6,000, so it will not buy out $9,000 of welding, whether talking is cheap or costly. **Welding happens.**

**Conclusion:** with cheap dealing, both rulings end in welding. With costly dealing, the ruling decides.

#### Step 3: The structure

```mermaid
flowchart TD
    A["Ruling: one side holds the right"] --> B{"Does the other side value it more?"}
    B -- "No" --> C["No trade: holder's use stays"]
    B -- "Yes" --> D{"Is the gain bigger than the cost of dealing?"}
    D -- "Yes" --> E["Trade: other side pays, its use happens"]
    D -- "No" --> F["No trade: holder's use stays, gain is lost"]
```

#### Step 4: The abstract rule

Let $V_h$ be what the right is worth to its holder, $V_o$ what it is worth to the other side, and $T$ the total transaction costs. The right moves when:

$$
V_o - V_h > T
$$

If each side bears its own cost ($c_h$ and $c_o$), the price $p$ falls in this range:

$$
V_h + c_h < p < V_o - c_o
$$

This leads to the **Coase insight**, named for the economist Ronald Coase, whose 1960 article *The Problem of Social Cost* set out the reasoning:

> **When bargaining is cheap, a right tends to end up with whoever values it more, whichever side started with it. When bargaining is costly, the starting right tends to decide the final use.**

> [!question] Faded Example: the orchard shortcut  
> An orchard owner has the right to exclude a neighbor's delivery trucks. A shortcut across the orchard is worth $5,000 to the neighbor. The disturbance would cost the owner $2,000. Each side would spend $200 making a deal.
>
> 1. Starting holder: the orchard owner.
> 2. Gain from moving the right: ____
> 3. Price range: ____
> 4. Do trucks cross? ____
> 5. Now suppose the neighbor already holds an easement (a limited right to cross). Do trucks cross, and does anyone pay? ____
> 6. Go back to step 1, but each side's cost is $1,800. What changes? ____

> [!check]- Answer & Why  
> 2. $5{,}000 - 2{,}000 = 3{,}000$.  
> 3. Above $2{,}000 + 200 = 2{,}200$ and below $5{,}000 - 200 = 4{,}800$.  
> 4. **Yes.** The neighbor buys permission because the crossing is worth more than the disturbance plus both sides' costs.  
> 5. **Yes, with no payment.** The owner would offer at most about $2,000 to stop something worth $5,000 to the neighbor.  
> 6. **No trucks.** Total costs of $3,600 exceed the $3,000 gain, so the owner's starting right decides.

### First-Principles Mechanism & Misconceptions

#### Why the same use can emerge: opportunity cost

If the **school** holds the right, a welder who wants to weld must pay for it. The noise visibly costs him money.

If the **welder** holds the right, and the school offers $6,000 for quiet, welding now means **turning down $6,000**. That is an opportunity cost.

Either way, the welder has a reason to weigh the school's loss against his own gain. The same is true of the school in reverse. But this works only if the offer can actually be made. High transaction costs stop the other side's loss from ever reaching the decision-maker as a price.

#### Misconception 1: "The court's ruling fixes the final land use no matter what"

**Predict:** the school wins, so the street is quiet.

**Refute:** in the worked example's cheap case, the school wins and welding still happens, because the school sells permission.

**Repair:** a ruling like this fixes the **starting point** of any bargaining. It fixes the final use in practice when no worthwhile trade exists, or when trading costs too much.

The same case shows that **property is not one solid lump**. The school can sell permission for Tuesdays only, or for one hour, and keep every other right in its building.

#### Misconception 2: "If they can bargain, who gets the right first matters to no one"

**Predict:** welding happens either way, so neither side should care who wins.

**Refute:** suppose the price would be $7,500, and ignore dealing costs.

| Outcome for one year | School holds the right | Welder holds the right |
| --- | --- | --- |
| Welder ends with | $9{,}000 - 7{,}500 = 1{,}500$ | 9,000 |
| School ends with | 7,500 | 0 |
| Total | 9,000 | 9,000 |

**Repair:** the total matches, but **$7,500 changes pockets**. Cheap bargaining can make the starting right matter little for **use**, while it still matters a great deal for **wealth**. Both sides have good reason to fight the lawsuit hard.

#### Boundary conditions: when the clean prediction can fail

- **The right is unclear.** Nuisance uses an open-ended standard. Before a ruling, each side may believe it holds the right, so neither will pay.
- **Money is short.** A school may value quiet highly and still be unable to pay much for it.
- **Asking and offering differ.** People often demand more to give something up than they would pay to get it. The starting right can then change the result.
- **The neighbors are angry.** A 1999 study by Ward Farnsworth looked at 20 nuisance cases and found no bargaining after judgment in any of them; hostility and reluctance to sell such rights appeared to matter. It is a small sample, so treat it as a warning and not a general law.

#### The written deal can leak

Suppose the paper says: *"For $7,500 a year, the School will not object to welding during lesson times."*

Do summer camp sessions count as "lesson times"? Does the promise bind a new owner of the school? Is it a revocable license, or an easement that runs with the land?

Closing these gaps takes drafting time, which is a transaction cost. Leaving them open invites an opportunistic reading later. Deals that create rights in land, such as easements, generally must also be in writing.

### Contrasting Cases

The picture below contrasts **one neighbor, one deal** with **one factory** facing **many households**. On the factory side, someone has to **find them all**, **get everyone to agree**, and then **split and pay**.

<!-- tapestry-visual:start id=ch05.it02.v1 -->
![Left: two neighbors talk over a fence with one sheet of paper. Right: a factory representative faces a hillside of many scattered houses, with a separate path to each and a thick stack of papers.](Attachments/ch05_it02_v1.webp)
*Same kind of conflict, very different cost of reaching a deal.*
<!-- tapestry-visual:end id=ch05.it02.v1 -->

**Case A: the fence (cheap).** A court has ruled that Ana's planned tall fence would be a nuisance to Ben. The privacy is worth $3,000 to Ana, the lost sunlight is worth $1,000 to Ben, and a deal costs about $100 in time and paper. The gain of $2,000 easily covers it. **Expect a payment to Ben and a tall fence.**

**Case B: the hillside (costly).** A court has ruled that a factory may keep emitting smoke. The smoky process is worth $100,000 a year to the factory. Clean air is worth $800 to each of 200 households, or $160,000 in total. Organizing costs about $350 per household, or $70,000.

The gain is $60,000, which is less than $70,000. **Expect the smoke to continue**, even though the households value clean air more.

Had the households held the right, the factory could not profitably buy it, and the air would be clean. **Here the ruling decides the use.**

**Non-example: the agency noise rule.** Suppose an agency regulation bans noise above a set level after 10 pm, and neighbors have no power to waive it. A welder pays the school for "permission" to weld at midnight. The school's promise not to complain **does not make the welding lawful**, because the right to lift that ban was never the school's to sell. The agency can still enforce.

| Case | Can the neighbor sell permission? | Cost of dealing | What mainly drives the use |
| --- | --- | --- | --- |
| Fence | Yes | Low | Which side values it more |
| Hillside | Yes, in principle | Higher than the gain | The starting right |
| Agency ban | No | Beside the point | The rule and its enforcement |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> The welder holds the right and bargaining is cheap. Why would he ever stop welding, when nobody can force him to?

> [!check]- Answer & Why  
> If quiet is worth more to the school than welding is to him, the school can offer a price he prefers to the work. Continuing to weld would then mean giving up that payment, which is an opportunity cost. He stops because it pays him to, not because he is ordered to.

> [!question] 2. Discrimination  
> Which of these are transaction costs?  
> (a) the price paid for permission  
> (b) a lawyer's fee for drafting the agreement  
> (c) soundproof panels  
> (d) evenings spent contacting 200 households  
> (e) hiring someone to check that the agreed hours are kept

> [!check]- Answer & Why  
> **(b), (d), and (e).** They are the effort of making and keeping a deal. (a) is the price, which moves money from one party to the other. (c) is a cost of reducing the noise itself, which someone might pay with or without any negotiation.

> [!question] 3. Novel transfer  
> A court rules that Carla may keep a tall tree that shades Dev's solar panels. The tree is worth $1,500 to Carla. The sunlight is worth $4,000 to Dev.
>
> (i) Each spends $150 on dealing. What happens to the tree, and who pays what?  
> (ii) Instead, Carla is abroad, and just tracing and dealing with her would cost Dev $3,000. What happens?  
> (iii) Would the opposite ruling in (ii) change the tree's fate?

> [!check]- Answer & Why  
> (i) **The tree comes down.** Dev pays Carla between $1{,}500 + 150 = 1{,}650$ and $4{,}000 - 150 = 3{,}850$. The sunlight is worth enough more to cover both sides' costs.
>
> (ii) **The tree stays.** The gain is $2,500 and the cost of dealing is at least $3,000.
>
> (iii) **Yes.** If Dev held the right to sunlight, the tree would have to go. Carla values it at $1,500, too little to buy a right worth $4,000 to Dev. With costly dealing, the ruling decides.

> [!question] 4. Spiral link: risk the ticket or pay the garage  
> The school holds the right to quiet. Welding is worth $9,000 and quiet $6,000. But the school can get a penalty imposed for violations only 2 times in 10, the penalty is $10,000 for the year, and nothing else happens to the welder. Ignore dealing costs. Will the welder buy permission?

> [!check]- Answer & Why  
> **Probably not.** His expected loss from simply welding is $0.2 \times 10{,}000 = 2{,}000$. Like the driver comparing a garage fee with the risk of a ticket, he will not pay much more than that to remove the risk. The school wants at least $6,000. So he welds **without** permission.
>
> The right on paper says quiet. The law in action says welding. A promised stop order is worth only as much as the holder's ability to enforce it. Real violations of court orders can bring escalating consequences, which this simple model leaves out.

### Retention Anchors

**Primitives**

- **Bargaining over a right:** the holder gives up some or all of it for something in return.
- **Transaction costs:** the effort and expense of making and keeping a deal, not counting the price.
- **Coase insight:** the starting right shapes final use mainly when bargaining is costly.

**Causal edges**

- Other side's value minus holder's value exceeds dealing costs → the right is likely to move.
- Cheap bargaining → the higher-valued use tends to happen, and the starting right sets who pays whom.
- Costly bargaining → the starting holder's use tends to stick.
- Weak enforcement → a right commands a lower price and may simply be ignored.

**Refuted**

- ✗ "The ruling fixes the final use no matter what." ✓ It may only set the starting point.
- ✗ "With bargaining, the first assignment matters to no one." ✓ It moves wealth even when use is unchanged.

**The routine for any new dispute:** name the holder → compare values → subtract dealing costs → state the final use and who pays → check enforcement.

**Next:** *Shut the Cement Plant or Make It Pay?* asks what a court should order when one side wins, and how that choice matters when the neighbors are many.
