## Same Sign, Two Streets: Law on Paper vs Law in Action

### Advance Organizer

You can already take a rule apart. **"No Parking, $50 Fine"** has a *trigger* (a car left here), a *duty* (don't park) and a *consequence* ($50). You also know that writing a rule, deciding a dispute and enforcing the result can be different people's jobs. And you can weigh a gamble using *expected loss* (chance × size).

This unit joins those ideas to answer one question: **what will people actually do once the rule exists?** A contract clause, a property right, a rule making someone pay for harm and an agency regulation can each read well and still change very little.

> [!question] Entry Prediction  
> Marlow Street and Finch Lane have identical "No Parking, $50 Fine" signs. A warden (the official who writes parking tickets) walks Marlow Street all day. She rarely visits Finch Lane. A nearby garage charges $10.
>
> 1. What do you expect to see at each curb?
> 2. If the city doubles the fine to $100 on both streets, will Finch Lane clear out?
>
> Commit to an answer before opening.

> [!check]- Answer & Why
>
> 1. Expect a mostly clear curb on Marlow Street and more parked cars on Finch Lane. The words match, but the likelihood of actually paying does not.
> 2. Probably not by much. If a fine almost never reaches the driver, doubling it doubles something very small. The numbers below show how small.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: See it

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![Two matching streets with identical no-parking signs. The patrolled street has a warden ticketing a car and an otherwise clear curb. The unpatrolled street has no warden and a line of parked cars.](Attachments/ch01_it01_v1.webp)
*Same words on both signs; different follow-through and different curbs.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

Compare the **identical $50 sign** on each side. Then look at what surrounds it: a **warden writing a ticket** beside a **clear curb**, against a row of **parked cars** with nobody watching. Reading the sign more carefully would never reveal this difference.

#### Step 2: Count it

Follow 100 occasions of illegal parking on each street.

| Out of 100 illegal parkings | Marlow Street | Finch Lane |
| --- | --- | --- |
| Noticed by the warden | 75 | 4 |
| Ticket written | 70 | 3 |
| Ticket actually paid | **60** | **2** |
| Expected cost at $50 | $0.60 \times 50$ = **$30** | $0.02 \times 50$ = **$1** |
| Cheaper choice vs. $10 garage | Garage | Park illegally |
| Expected cost at $100 | **$60** | **$2** |

A fine has to survive several steps before it costs anyone anything.

```mermaid
flowchart TD
    T["Written rule: No Parking, $50 Fine"] --> B["Driver parks anyway"]
    B --> N{"Noticed?"}
    N -->|Yes| A{"Enforcer acts?"}
    A -->|Yes| P{"Penalty stands and is paid?"}
    P -->|Yes| C["Driver pays"]
    N -->|No| Z["Driver pays nothing"]
    A -->|No| Z
    P -->|No| Z
    C --> E["What drivers come to expect"]
    Z --> E
    E --> H["Next driver: obey or break?"]
```

#### Step 3: Name the pattern

**Law on the books** is what the rule says: the sign, the clause, the regulation. **Law in action** is what really happens around it: who gets caught, who pays and how people behave. The legal scholar Roscoe Pound made this contrast famous in a 1910 article, "Law in Books and Law in Action."

**Chance of enforcement** is the share of violations where the consequence actually lands.

$$
\text{expected cost of breaking} = \text{chance of enforcement} \times \text{size of the consequence}
$$

**Compliance** means obeying a rule. **Compliance as a choice** means the rule does not move anyone's hands. It changes what one option is likely to cost, and the person then chooses.

> **The working rule:** Hold the text fixed. If the chance of enforcement falls, expect more violations, provided people notice the change and the money matters to their choice.

#### Worked example: a clause in a private agreement

Two shops rent bikes under the same clause: *"Return by 6 pm or pay a $20 late fee."* Staying out longer is worth $12 to you. Shop A collects the fee in 90 of 100 late returns. Shop B collects it in 10 of 100.

1. **Read the text.** The trigger, duty and consequence match. *Why start here:* if the words differed, they could explain the behavior.
2. **Find the chance.** Shop A is 0.90 and Shop B is 0.10. *Why:* a fee that is never collected costs the renter nothing.
3. **Compute the expected cost.** At A, $0.90 \times 20$ = $18. At B, $0.10 \times 20$ = $2.
4. **Compare it with what obeying costs you.** Obeying means giving up $12 of extra riding. *Why:* that is your *opportunity cost* of returning on time.
5. **Predict.** At A, $18 exceeds $12, so return on time. At B, $2 is below $12, so ride late.

> [!question] Faded example: an agency regulation  
> A health agency requires restaurants to keep fridges cold. For one owner, keeping an old fridge in repair costs $100 a month.
>
> - **Old rule:** $400 fine. In 30 of 100 months with a broken fridge, the owner ends up paying it.
> - **New rule:** $1,200 fine. Inspection budgets are cut, so this falls to 8 in 100.
>
> The old expected cost is $0.30 \times 400$ = $120 a month. **You finish:** find the new expected cost, then predict the owner's choice under each version.

> [!check]- Answer & Why  
> The new expected cost is $0.08 \times 1200$ = **$96**.
>
> On money alone, the owner repairs the fridge under the old rule ($120 > $100) and skips the repair under the new one ($96 < $100). The fine tripled, but the chance fell by more than enough to cancel it. The rule became **stricter on the books and weaker in action**.

### First-Principles Mechanism & Misconceptions

#### Why the gap exists

A sentence cannot notice, chase or collect. Someone has to, and each step uses time or money. An hour the warden spends on Finch Lane is an hour not spent on Marlow Street. A neighbor who goes to court gives up wages and pays costs. So enforcers and claimants make choices too, and some violations are never pursued.

> [!question] Misconception 1: "The law is the text, enforced or not."  
> **Predict:** If you know the exact wording on both streets, do you know how drivers will behave?

> [!check]- Answer & Why  
> **Refute:** No. The wording is identical, yet the expected cost is $30 on one street and $1 on the other.
>
> **Repair:** The text tells you what is *required* and what *may* happen. To predict what *will* happen, also ask who notices, who acts and who actually pays.
>
> Do not swing to the opposite error. A weakly enforced rule is still a rule. Parking on Finch Lane still breaks it, and a ticket written there can still be valid.

> [!question] Misconception 2: "A bigger fine, or a stricter rule, always means more compliance."  
> **Predict:** What fine would make parking on Finch Lane cost as much, on average, as the $10 garage?

> [!check]- Answer & Why  
> Solve $0.02 \times F = 10$, where $F$ is the fine. This gives $F$ = **$500**, ten times the printed amount.
>
> **Refute:** Raising the fine to $100, or even $400, leaves the expected cost below $10. The fridge case shows that a bigger fine can arrive with *less* compliance if the chance drops.
>
> **Repair:** Check size **and** chance together. With everything else held equal, a bigger consequence raises the expected cost. But other things may not stay equal. For example, wardens might hesitate to write a very harsh ticket `[Inference]`.

Money is also only part of the choice. In a well-known study of day-care centers in Israel (Gneezy and Rustichini, 2000), adding a small fine for late pickup was followed by *more* late parents. One explanation is that the fine made lateness feel like a service they could buy. Separately, research on crime has generally found that the certainty of being caught discourages more reliably than the harshness of the punishment (Nagin's 2013 review).

#### Where the model needs care

- **Belief drives the choice.** Drivers act on the chance they *think* they face. A new patrol changes little until people learn about it.
- **People differ.** A driver in a great hurry may accept a $30 expected cost. Another may obey from habit, conscience or concern for neighbors, even at $1.
- **It predicts tendencies.** Expect more or fewer violations, not certainty about any one person.

> [!question] Misconception 3: "Owning property is one all-or-nothing right."  
> Ana owns a lot. Ben, next door, has a legally valid right to walk across it to reach the river. **Predict:** Since Ana is the owner, may she lock the gate and shut Ben out?

> [!check]- Answer & Why  
> **Refute:** Generally no. Ana owns the lot, but Ben holds one specific right over part of it. Lawyers call this kind of right an *easement*.
>
> **Repair:** Property is better seen as a set of separate rights, such as using, selling, excluding others and crossing. Different people can hold different ones.
>
> Ben's right can also be firm on the books and weak in action. If Ana locks the gate and Ben cannot afford to pursue the matter, the path may stay closed.

### Contrasting Cases

In the last two rows, ask why they are **not** evidence of a gap created by enforcement.

| Situation | Same text? | What differs | What to expect | Enforcement gap? |
| --- | --- | --- | --- | --- |
| Leash rule in two parks, only one patrolled | Yes | Who notices | More loose dogs in the unpatrolled park | **Yes** |
| Rule: dog owners must pay for bite injuries. One loss is $200, another $5,000; claiming costs $300 | Yes | Whether claiming is worth it | The small loss likely goes unclaimed; the large one is more likely pursued | **Yes** |
| Right to cross land: one neighbor can afford court, another cannot | Yes | Whether the claimant can act | The second owner is more likely to block the path | **Yes** |
| One street bans parking; another allows it for permit holders | **No** | The rule itself | Permit holders park on the second | **No**, the text explains it |
| Unpatrolled curb is empty because nobody wants to go there | Yes | No demand to park | No violations | **No**, an empty curb does not show the rule is working |

The dog-bite row shows that the enforcer need not be an official. Often the injured person must act, and if pursuing $200 costs $300, the written duty to pay may never be applied.

### Exit Check (Unassisted Production)

> [!question] 1. Explain the mechanism  
> Without looking back, explain why two identical rules can produce different behavior. Name the steps between breaking a rule and paying for it.

> [!check]- Answer & Why  
> A consequence affects behavior through what people expect to happen to them. The violation must be noticed, someone must act, and the penalty must stand and be carried out. A weak step lowers the chance of enforcement, which lowers the expected cost of breaking the rule. The person then weighs that against the cost of obeying, along with any non-money reasons.

> [!question] 2. Discriminate  
> Which case best shows law on the books differing from law in action?
>
> A. A lease is rewritten to ban pets, and a tenant rehomes a cat.  
> B. Two buildings use the same no-smoking clause. One manager follows up complaints, the other ignores them, and smoking is common only in the second.  
> C. A shop's refund rule covers 14 days, while another shop's covers 30.

> [!check]- Answer & Why  
> **B.** The text is the same and follow-through differs. In A, the text changed. In C, the two texts differ, so different behavior needs no enforcement explanation.

> [!question] 3. Transfer to a new case  
> A regulation bans dumping factory waste in a river. Proper disposal costs a firm $900 per load. The fine is $5,000. Of 100 illegal dumps, 40 are noticed, 20 lead to a case and 10 end with the fine paid.
>
> Compare **Plan X** (raise the fine to $8,000) with **Plan Y** (keep $5,000 and add monitoring so that 20 of 100 dumps end in payment). What does a money-focused firm do now, and under each plan?

> [!check]- Answer & Why
>
> - **Now:** $0.10 \times 5000$ = $500, which is below $900, so it dumps.
> - **Plan X:** $0.10 \times 8000$ = $800, still below $900, so it dumps.
> - **Plan Y:** $0.20 \times 5000$ = $1,000, above $900, so it disposes properly.
>
> Plan X sounds tougher but does not change the choice. Plan Y does. Monitoring has its own cost, so this result alone does not prove Plan Y is worth buying. Also use the 10 *paid* cases, not the 40 noticed ones.

> [!question] 4. Spiral link: anatomy and margins  
> For "No Parking, $50 Fine," which written part differs between Marlow Street and Finch Lane? With a $10 garage, what chance of enforcement makes a money-focused driver indifferent (equally happy with either choice)?

> [!check]- Answer & Why  
> **No written part differs.** Trigger, duty and consequence are the same.
>
> Let $p$ be the chance. Solve $p \times 50 = 10$, so $p = 0.20$, or **20 in 100**. Above that, the garage is cheaper on average. Below it, illegal parking is cheaper. This is why one more patrol matters most when it moves people's expected cost across the price of obeying.

### Retention Anchors

**Primitives**

- **Law on the books:** what the rule says.
- **Law in action:** what actually happens around the rule.
- **Chance of enforcement:** the share of violations where the consequence lands.
- **Compliance as a choice:** people weigh obeying against breaking.

**Causal chain**

- Noticed → acted on → carried out → consequence lands.
- Lower chance → lower expected cost → more violations, other things equal.
- Costly follow-through → fewer violations pursued.

**Refuted**

- "The text tells me what will happen." Check follow-through.
- "A bigger fine is enough." Check chance, beliefs and other motives.
- "Ownership is one indivisible right." Different people can hold different rights in the same land.
