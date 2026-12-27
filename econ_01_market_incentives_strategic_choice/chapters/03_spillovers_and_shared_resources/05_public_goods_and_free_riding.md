## Public Goods and Free Riding

### Advance Organizer

In this chapter, the generator next door showed that a choice can push costs onto bystanders. The crowded fishing bay showed that a shared stock can be overused. This unit explains **which kind of trouble to expect from which kind of good**.

You need only two questions:

1. **Rivalry:** Does one person's use leave less for others?
2. **Excludability:** Can non-payers be kept from using it at a reasonable cost?

The answers tell you whether to watch for too little being provided, too much being used, or neither of these problems.

**Refresher:** in the Crowded Fishing Bay, each boat kept the value of its own catch but did not bear the full cost its fishing put on other boats, so the bay was overfished.

---

> [!question] Entry Prediction  
> Five boat owners share that bay. They want a storm-warning siren built from separate horns. Each horn costs $60 and makes every owner safer by an amount each values at $20.
>
> Each owner privately decides whether to pay for one horn, and each cares only about their own gain. How many horns get bought? Is that the best number for the group? Commit before opening.

> [!check]- Answer & Why  
> **Zero horns**, although the group would do best with all five.
>
> A buyer pays $60 and personally gets $20 back, so buying loses $40. The other $80 of benefit goes to neighbors. Yet each horn creates $5 \times \$20 = \$100$ of value for $60 of cost, so every horn is worth having.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

The same bay now holds two very different things.

- **Fish:** a fish landed in your boat cannot be landed in mine.
- **Siren:** your hearing the warning takes nothing away from my hearing it.

Neither can easily be fenced off. Any boat on the water can cast a net, and any boat on the water hears the siren.

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![Left panel: one boat nets a fish that the other boats can no longer catch. Right panel: a siren on shore sends sound rings that reach all boats equally.](Attachments/ch03_it05_v1.jpg)
*Same bay, two goods: a fish can be used up, a warning cannot.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

In the picture, **Rival: fish** is used up by whoever takes it. **Non-rival: siren** reaches one more boat without reducing what the others get.

#### Step 2: Worked example with the siren

Count money for one owner. Your payoff is $20 for every horn bought by anyone, minus $60 if you bought one.

| Other owners who buy | You skip | You buy | Better for you |
| --- | --- | --- | --- |
| 0 | $0 | −$40 | Skip |
| 2 | $40 | $0 | Skip |
| 4 | $80 | $40 | Skip |

Work through it in order:

1. **Fix what others do.** Pick any row. You cannot control their choices.
2. **Compare your two options.** Buying changes your payoff by $\$20 - \$60 = -\$40$ in every row.
3. **Conclude for you.** Skipping is better whatever the others do.
4. **Apply the same logic to everyone.** All five skip, and each gets $0.
5. **Compare with everyone buying.** Each would get $5 \times \$20 - \$60 = \$40$, for a group gain of $200.

This is **free riding**: enjoying a benefit that others pay for, while withholding your own payment. When everyone tries to ride free, there may be nothing to ride on.

#### Step 3: The abstract rule

A non-rival unit serves everyone at once, so **add up** what each person gains from it. Let $MB_i$ be the marginal benefit (the gain from one more unit) to person $i$, and $MC$ the marginal cost of that unit.

$$
\text{Group should provide the unit if: } MB_1 + MB_2 + \dots + MB_n \ge MC
$$

$$
\text{Person } i \text{ buys it alone only if: } MB_i \ge MC
$$

The trouble lies in the gap between these tests:

$$
\underbrace{\$20}_{\text{one owner}} < \underbrace{\$60}_{\text{cost}} < \underbrace{\$100}_{\text{all owners}}
$$

The first horn, and each horn after it, is worth buying for the group but not for any one buyer.

#### Step 4: Faded example

> [!question] Your turn: streetlights  
> Ten households share a lane. Each lamp costs $50. Each household values the lamps as follows.
>
| Lamp | Value to one household | Value to all ten | Cost |
| --- | --- | --- | --- |
| 1st | $15 | $150 | $50 |
| 2nd | $10 | ? | $50 |
| 3rd | $6 | ? | $50 |
| 4th | $3 | ? | $50 |
>
> (a) Fill in the blanks. (b) How many lamps are best for the lane? (c) How many does a household buy on its own?

> [!check]- Answer & Why  
> (a) $100, $60, $30.
>
> (b) **Three.** Keep adding lamps while the combined benefit covers the cost. The third passes ($60 ≥ $50) and the fourth fails ($30 < $50). Three lamps give $\$310 - \$150 = \$160$ of net gain.
>
> (c) **None.** Even the first lamp is worth only $15 to one household, below its $50 cost. Each household ignores the value its lamp would give the other nine.

---

### First-Principles Mechanism & Misconceptions

#### Why the two questions produce different failures

A **public good** is non-rival *and* non-excludable. A **club good** is non-rival but excludable, such as a film on a subscription service.

The two failures mirror each other:

- **Public good:** paying creates an *external benefit*. The private margin is below the social margin, so there is too little.
- **Common resource:** taking creates an *external cost*. The private cost is below the social cost, so there is too much.

A club good carries its own trade-off. A fee helps pay for the good, but it also turns away people who value it a little and would cost almost nothing to serve. Those lost gains are deadweight loss.

#### Boundary conditions

- **The category can change with conditions.** An empty road is nearly non-rival; a jammed one is rival. Adding toll gates makes it excludable.
- **"Free" is not the same as non-excludable.** A museum with free entry can still shut its door. It has chosen not to charge.
- **Free riding does not always mean zero.** If one owner valued a horn at $70, that owner would buy it. The group might still get fewer horns than is best. People also give because of duty, reputation, or repeated dealings with neighbors.
- **Bargaining can stall.** Coase bargaining gets harder with many users, and each has a reason to understate their value so that others pay more.
- **Compulsory payment is one remedy, not a perfect one.** Taxes or association dues stop free riding, but officials must still estimate benefits. They can buy too little or too much. Other remedies include donors, or tying the benefit to something that can be withheld from non-payers.

#### Misconception: "If government provides it, it is a public good"

> [!question] Predict  
> A government clinic hands out free antibiotic courses. Is each course a public good?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** a course swallowed by one patient is gone, so it is rival. The clinic can turn a person away, so it is excludable. Both answers point to a *private good*.
>
> **Repair:** "who provides it" and "what kind of good it is" are separate questions. Classify using rivalry and excludability only. Government may have good reasons to provide a private good, such as helping poor patients or limiting the spread of infection (an external benefit). Those reasons do not turn the pill into a public good.

The reverse also holds. A privately funded fireworks show visible across town is close to a public good, although no government is involved.

---

### Contrasting Cases

| Case | Rival? | Excludable? | Type | What to expect |
| --- | --- | --- | --- | --- |
| Cup of coffee | Yes | Yes | Private good | Price can ration it |
| Indoor laser show, spare seats | No | Yes | Club good | A ticket shuts out some who would cost little to serve |
| Fish in the open bay | Yes | No | Common resource | Overuse |
| Outdoor fireworks seen citywide | No | Largely no | Public good | Underprovision |
| **Non-example:** free government rice ration | Yes | Yes | Private good | Limited supply must be rationed |

Compare the laser show with the fireworks. Both are light displays that one more viewer does not use up. **Walls** make one excludable, and that changes whether tickets can fund it.

> [!question] Faded classification  
> A city park lawn is open to all. On a weekday morning it is nearly empty. On a holiday it is packed. Classify it at each time.

> [!check]- Answer & Why  
> **Weekday:** close to a public good, because one more visitor takes almost nothing from others and keeping people out is assumed impractical.
>
> **Holiday:** behaves like a common resource, because each new group now takes space from others. The fence has not changed; rivalry has. The concern shifts from funding the lawn to crowding it.
>
> If the city could cheaply gate the lawn, both answers on excludability would change.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why people may fail to fund something that would leave all of them better off.

> [!check]- Answer & Why  
> Each person pays the full cost of their own contribution but receives only part of the benefit it creates. Because non-payers cannot be shut out, skipping still lets them enjoy what others fund. If each person's share of the benefit is below the cost, each holds back, even when the combined benefit is above the cost.

> [!question] 2. Discrimination  
> Classify each: (a) a seat in a full public university class; (b) national defense; (c) an uncrowded, password-protected Wi-Fi network.

> [!check]- Answer & Why  
> (a) **Private good.** The seat is rival and admission can be refused. Public funding does not matter to the classification.
>
> (b) **Public good.** Protecting one more resident takes essentially nothing from others, and residents inside the country cannot practically be left unprotected.
>
> (c) **Club good.** The password allows exclusion, and light use leaves speed for others.

> [!question] 3. Novel transfer  
> A drivers' association on a ride app campaigns for a rule making the app show each trip's destination before a driver accepts. If won, it applies to all drivers. Membership dues are voluntary. Diagnose the problem and propose one fix, including a possible side effect.

> [!check]- Answer & Why  
> For drivers, the rule works like a public good. One driver using the information does not reduce another's access, and non-members cannot be excluded. Expect free riding on dues and too little campaigning.
>
> **One fix:** offer members something excludable, such as legal help or group insurance, bundled with dues. **Side effect:** some drivers may join only if that extra is worth the price, and running it uses money and effort that could have gone to the campaign. Compulsory dues are another route, but they can force payment from drivers who do not want the rule.
>
> **Second-order effect to watch:** drivers may start declining short or remote trips, so riders on those routes could wait longer.

> [!question] 4. Spiral link  
> Compare the generator next door, the fishing bay, and the siren. For each, is the activity too much or too little, and why would a catch quota not solve the siren problem?

> [!check]- Answer & Why  
> **Generator:** too much running, because the owner ignores noise or fume costs to neighbors.
>
> **Fishing bay:** too much fishing, because each boat ignores the cost its catch imposes on others.
>
> **Siren:** too little buying, because each buyer is not rewarded for the benefit given to others.
>
> A quota **limits** an activity. The siren needs **more** of one, so it calls for shared funding, a subsidy, or another way to reward or require contributions.

---

### Retention Anchors

**Primitives**

- **Rivalry:** one person's use leaves less for others.
- **Excludability:** non-payers can be kept out at reasonable cost.
- **Free riding:** enjoying what others pay for while holding back your own share.
- **Public good:** non-rival and non-excludable.

**Causal edges**

- Non-excludable → people can benefit without paying.
- Non-rival and non-excludable → benefit spills to others → free riding → underprovision.
- Rival and non-excludable → cost spills to others → overuse.
- Non-rival → add everyone's marginal benefit before comparing with marginal cost.

**Refuted misconceptions**

- "Government provides it, so it is a public good." Classify by the two questions, not by the provider.
- "It is free, so it cannot be excludable." Not charging differs from being unable to.
- "If everyone would gain, people will fund it voluntarily." Group gain does not ensure individual gain from paying.
