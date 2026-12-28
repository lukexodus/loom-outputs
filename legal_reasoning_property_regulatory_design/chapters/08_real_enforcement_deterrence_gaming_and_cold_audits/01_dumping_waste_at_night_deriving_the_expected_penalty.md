## Dumping Waste at Night: Deriving the Expected Penalty

### Advance Organizer

It is 11 p.m. A man with one truck has a load of broken tiles and old plaster. The legal dump site charges $300 to take it. An empty lot down an unlit road charges nothing. A town rule says that dumping there costs a $2,000 fine. Of every 100 night dumps like this one, only about 5 end with someone being made to pay.

**Goal.** By the end you can work out whether a penalty will stop someone who decides purely by money, find how large it must be, and predict what happens when that much cannot be collected.

**What you already have:**

- **Risk as counting** (100 parcels, 3 broken): picture 100 cases and count how often the bad thing happens.
- **Ticket or garage:** compare a sure cost with a chance of a bigger one.
- **Same sign, two streets:** the written rule can be identical while what really happens differs.
- **One-unknown equations:** in $0.2 \times F = 50$, divide both sides by 0.2 to get $F = 250$.

**Use this procedure when** three things are true: breaking a rule saves or earns money, there is a penalty, and the penalty does not arrive every time.

> [!question] Entry Prediction  
> The town is angry about the dumping. It raises the fine from $2,000 to $5,000, which is more than sixteen times the $300 the man saves. Nothing else changes. Does a man who only counts money stop dumping?

> [!check]- Answer & Why  
> **No.** Picture 100 night dumps.
>
> - He saves $100 \times \$300 = \$30{,}000$.
> - He pays in 5 of them: $5 \times \$5{,}000 = \$25{,}000$.
> - He is still $5,000 ahead.
>
> The tempting shortcut compares $5,000 with $300, as if the fine arrived every time. It arrives 5 times in 100.

### Conceptual Why + Worked Example

#### Two numbers hiding inside "there is a fine"

The written rule gives one number, $2,000. What happens in practice depends on two.

**Detection probability ($p$)** is the share of violations that end with the violator being ordered to pay. It puts a number on the *chance of enforcement*. Being seen is not enough: someone must also trace the dump to him, prove it, and act.

```mermaid
flowchart TD
    A["100 night dumps"] -->|"80 never noticed"| B["20 noticed"]
    B -->|"10 not traced"| C["10 traced to a truck"]
    C -->|"4 not proven"| D["6 proven"]
    D -->|"1 never pursued"| E["5 ordered to pay"]
    E --> G["p = 5 out of 100 = 0.05"]
```

**Penalty size ($F$)** is what the violator actually loses each time the penalty lands. It may be less than the printed fine.

We also need the **gain ($G$)**: how much better off he is by breaking the rule than by following it, each time.

#### Worked example: the hauler

**Step 1. Find the gain.** $G = \$300$, the fee he avoids. Assume the drive to the lot costs the same as the drive to the dump site.  
*Why:* the choice is between two actions, so only the difference between them matters.

**Step 2. Find $p$.** $p = 5/100 = 0.05$.  
*Why:* we count dumps that end in a fine, because only those cost him money.

**Step 3. Find $F$.** $F = \$2{,}000$, assuming for now that he can pay it.  
*Why:* this is the money that leaves his pocket.

**Step 4. Tally 100 violations.**

| Over 100 night dumps | Amount |
| --- | --- |
| Fees saved: $100 \times \$300$ | +$30,000 |
| Fines paid: $5 \times \$2{,}000$ | −$10,000 |
| **Net result** | **+$20,000** |

*Why:* a single night is either lucky or unlucky. A hundred nights show what the choice is worth on average. He gains $200 per dump, so he dumps.

#### Step 5. Shrink the tally into a rule

Out of 100 violations, the gains total $100 \times G$. The number penalized is $100 \times p$, so the penalties total $100 \times p \times F$. Dumping stops paying when

$$
100 \times p \times F > 100 \times G
$$

Divide both sides by 100 and you have the **deterrence condition**:

$$
p \times F > G
$$

To *deter* means to make someone choose not to do it. The left side, $p \times F$, is the expected loss you already know (chance × size), seen from the violator's side. Here it is $0.05 \times \$2{,}000 = \$100$. That is less than $300.

**Step 6. Solve for the smallest fine that works.**

$$
0.05 \times F > \$300 \quad\Rightarrow\quad F > \frac{\$300}{0.05} = \$6{,}000
$$

*Why:* at exactly $6,000 he breaks even (5 fines of $6,000 equal $30,000 of savings), and the rule does not tell us which way he goes. The fine must be **more than** $6,000.

**Step 7. Ask whether that much can be collected.** Suppose he owns little besides an old truck, and at most $1,500 can ever be got from him each time. This is the *judgment-proof* problem from the broke contractor: a bill beyond what someone has does not bite.

Now $F$ is $1,500 whatever the rule says:

$$
0.05 \times \$1{,}500 = \$75 < \$300
$$

**Prediction: he keeps dumping.** Printing $50,000 in the rule changes nothing, because the extra $48,500 never leaves his pocket.

**Step 8. Find the other way out.** If $F$ is stuck, solve for $p$:

$$
p \times \$1{,}500 > \$300 \quad\Rightarrow\quad p > 0.20
$$

More than 20 of every 100 dumps would have to end in payment, over four times the present rate. That takes real work such as more patrols, which costs money.

#### Why "a huge fine will do it" fails

With $G = \$300$, here is the fine needed at different chances of paying.

| Penalized per 100 dumps | $p$ | Fine must exceed |
| --- | --- | --- |
| 50 | 0.50 | $600 |
| 20 | 0.20 | $1,500 |
| 5 | 0.05 | $6,000 |
| 1 | 0.01 | $30,000 |
| 0 | 0 | No fine works |

A large fine *can* deter when catching is rare, but only if it is large enough for that $p$ **and** can really be collected. The rarer the penalty, the larger the required sum, and the more likely it is beyond what the violator has.

### Faded Example

A town agency requires restaurants to pay a licensed collector for used cooking oil. One restaurant can save $80 per batch by pouring it down a street drain. Of 100 such pours, 4 end in a penalty. The written fine is $1,000. The restaurant could pay up to $5,000.

> [!question] Fill in the missing steps
>
> 1. $G = \$80$
> 2. $p =$ ______
> 3. $p \times F =$ ______
> 4. Pour or pay the collector? ______, because ______
> 5. The fine must exceed ______
> 6. Can a fine that large be collected, and what follows? ______

> [!check]- Answer & Why  
> 2. $p = 4/100 = 0.04$, counting only pours that end in a penalty.  
> 3. $0.04 \times \$1{,}000 = \$40$.  
> 4. **Pour**, because an expected loss of $40 is below the $80 saved.  
> 5. $F > \$80 / 0.04 = \$2{,}000$.  
> 6. **Yes.** The restaurant can pay up to $5,000. A fine of $2,500, for example, gives $0.04 \times \$2{,}500 = \$100 > \$80$, so a money-counting owner pays the collector.
>
> Unlike the hauler, raising the written fine works here, because the higher sum can actually be taken.

### Boundary Conditions & Failure Modes

| When | What goes wrong | What to do |
| --- | --- | --- |
| The person does not decide only by money | The condition predicts a profit counter. Habit, anger or conscience can lead elsewhere. | State the assumption with your prediction. |
| A rare large loss feels different from its average | A cautious person may stop even when $p \times F < G$. Someone who likes a gamble may not stop when it is slightly above. | Treat results near the line as uncertain. |
| The violator misjudges $p$ | People act on the chance they *believe*. | Ask what this person knows about enforcement. |
| $p$ differs by place or time | A town-wide average can mislead about one unlit road. | Use the $p$ that fits this violation. |
| The penalty is not money | Losing a truck or a license has no printed price. | Estimate what the loss is worth to the violator. |
| Harm is confused with gain | Cleanup might cost $2,000, but the man's choice turns on the $300 he saves. | Use **harm** to judge why stopping it matters, and **gain** to predict whether he stops. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A bus company saves $450 each time it skips a required brake check. Of 100 skipped checks, 15 end in a fine. The written fine is $2,400, and the company can pay up to $10,000.
>
> 1. Does the fine deter a company that only counts money?
> 2. What fine is needed?
> 3. A one-bus operator faces the same facts, but only $2,000 can be collected. What does this operator do, and what would change it?

> [!check]- Answer & Why
>
> 1. **No.** $0.15 \times \$2{,}400 = \$360$, which is below $450.
> 2. **More than $3,000**, since $\$450 / 0.15 = \$3{,}000$. The company can pay that.
> 3. **The operator skips the check.** $0.15 \times \$2{,}000 = \$300 < \$450$. A larger written fine cannot help. With $F$ stuck, $p > \$450 / \$2{,}000 = 0.225$, so at least 23 of every 100 skipped checks must end in payment.

> [!question] Transfer: a new lease clause  
> A food-stall lease lets tenants **walk through** a shared back alley but not **store** things there. It says: "A tenant found storing goods in the alley pays the landlord $60 per occasion." Storing crates there saves one tenant $9 a day. On 10 of every 100 days, chosen at random, the landlord checks the alley. Assume every check finds any crates and the fee is collected.
>
> 1. Will a money-counting tenant store crates?
> 2. The landlord wants to write in a $5,000 fee. Courts can refuse to enforce an agreed sum that acts as a punishment far beyond the likely loss. Take as given that $75 is the most a court would enforce here. What now?

> [!check]- Answer & Why
>
> 1. **Yes.** $p = 0.10$, so $p \times F = 0.10 \times \$60 = \$6$, below the $9 saved. The tenant has one right over the alley (passing through) and not another (storage), but the written limit alone does not change the sum.
> 2. **The $5,000 does not help.** The usable $F$ is at most $75, and $0.10 \times \$75 = \$7.50 < \$9$. The landlord must check more often: $p > \$9 / \$75 = 0.12$, so at least 13 days in 100 with a $75 fee.
>
> The cap here comes from a legal limit, while the hauler's came from an empty pocket. Either way, use the amount that can really be taken.

### Retention Anchors

**Decision triggers**

- "There is a fine for that." Ask: *how often is it paid, and how much is really collected?*
- "Let's raise the fine." Ask: *can the higher sum be collected?*

**Invariants**

- A profit counter is deterred when $p \times F > G$.
- Smallest fine: more than $G / p$.
- Smallest chance, if the fine is stuck: more than $G / F$.
- All three numbers are **per violation** and describe **this violator**.

**Error traps**

- Comparing $F$ with $G$ and forgetting $p$.
- Counting "seen" as "penalized."
- Using the printed fine when less can be collected.
- Treating break-even as deterrence.
- Putting the harm to others where the violator's gain belongs.
