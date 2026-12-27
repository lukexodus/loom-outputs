## The Insurance Spiral

### Advance Organizer

**Where you are:** Chapter 6 of 9, *Hidden Information*. Last time, a seller knew more about a used motorbike than the buyer did. Now the **buyer** knows more than the seller.

**Two refreshers:**

- *Does a Price Rise Pay?* A higher price brings in more money only if buyers fall by a smaller percentage than the price rises.
- *The Used Motorbike Nobody Trusts:* when one side can't see quality, a price based on the average can drive the better-than-average side out.

**Problem solved:** You will be able to work out why an insurance price can climb while membership shrinks, and what a rule change would do about it.

**Four everyday terms:**

- **Insurance:** you pay a fixed amount now so that someone else pays a large bill if bad luck hits.
- **Insurer:** the organisation that sells this promise.
- **Premium:** the price of the insurance, here paid once a year.
- **Claim:** a bill the insurer has to pay.

> [!question] Entry Prediction  
> An insurer covers hospital bills for delivery riders. It sets the price equal to the average yearly bill of **all** riders. Buying is voluntary, and each rider knows their own health and riding risk better than the insurer does.
>
> At year's end, will the insurer most likely (a) break even, (b) make a profit, or (c) lose money? Why?

> [!check]- Answer & Why  
> **(c) Lose money**, if some low-risk riders decide the price is too high for them. The average was calculated over *everyone*, but the bills come only from *those who bought*. If cheaper-than-average riders stay out, the buyers cost more than the price assumed.

---

### Concrete-to-Abstract Model

#### Concrete: 300 riders

A serious crash means a $10,000 hospital bill. There are three kinds of rider. Each rider knows which kind they are, but the insurer cannot tell them apart.

| Group | Riders | Chance of a crash per year | Chance-weighted bill | Most they will pay (willingness to pay) |
| --- | --- | --- | --- | --- |
| Low risk | 100 | 2% | $200 | $500 |
| Medium risk | 100 | 10% | $1,000 | $1,500 |
| High risk | 100 | 30% | $3,000 | $4,000 |

The fourth column is the chance-weighted average you already know. For low risk:

$$
0.02 \times \$10{,}000 + 0.98 \times \$0 = \$200
$$

Why would anyone pay **more** than their average bill? A sudden $10,000 bill can wreck a household, so many people will pay extra to remove that surprise. That gap is a gain from trade: a low-risk rider values the cover at $500, and on average it costs $200 to provide.

#### Representational: the pool

A **risk pool** is the set of people whose premiums go into one pot that pays their claims. With many members, the total bill becomes fairly predictable, even though nobody knows *who* will crash.

The **break-even premium** is the price at which money in equals expected money out. Ignoring office costs:

$$
\text{break-even premium} = \frac{\text{total chance-weighted bills of members}}{\text{number of members}}
$$

The word **members** matters most. It means the people actually in the pool, not the people who could be.

```mermaid
flowchart TD
    A[Insurer sets premium from the current pool average] --> B{Does any group value cover below the premium?}
    B -- No --> S[Pool is stable]
    B -- Yes --> C[That group leaves]
    C --> D[Lower-cost members are gone, so average bill rises]
    D --> E[Old premium now loses money]
    E --> A
```

#### Abstract: the invariant

A premium is **stable** only if it covers the average bill of exactly the people willing to pay it. To test any price:

1. Ask who buys at this price.
2. Average the bills of those buyers.
3. Compare that average with the price.

A **premium spiral** is the loop above: the price rises, lower-risk members quit, average cost rises, and the price has to rise again. It is the market unraveling you have met, driven by adverse selection (the people who most want the deal are the costliest to serve).

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: run the spiral

**Round 1. Price for everyone.**

$$
\frac{\$200 + \$1{,}000 + \$3{,}000}{3} = \$1{,}400
$$

A simple average works here because the groups are the same size. Now check who buys. Low-risk riders value cover at only $500, so they leave. This is the first-order effect of the price.

- Money in: $200 \times \$1{,}400 = \$280{,}000$
- Expected claims: $100 \times \$1{,}000 + 100 \times \$3{,}000 = \$400{,}000$
- Result: **$120,000 loss**

**Round 2. Reprice for who is left.**

$$
\frac{\$1{,}000 + \$3{,}000}{2} = \$2{,}000
$$

No rider became less healthy. The average rose because the cheapest members left. But $2,000 is above the medium group's $1,500, so they leave too.

- Money in: $100 \times \$2{,}000 = \$200{,}000$
- Expected claims: $100 \times \$3{,}000 = \$300{,}000$
- Result: **$100,000 loss**

**Round 3. Reprice again.** Only high-risk riders remain, so the premium is $3,000. They value cover at $4,000, so they stay. Money in equals expected claims, and the spiral stops.

| Round | Premium | Who buys | Members | Result |
| --- | --- | --- | --- | --- |
| 1 | $1,400 | Medium, High | 200 | Loses $120,000 |
| 2 | $2,000 | High | 100 | Loses $100,000 |
| 3 | $3,000 | High | 100 | Breaks even |

**What was destroyed:** low and medium riders wanted cover at prices above what it cost to provide, but did not get it.

$$
100 \times (\$500 - \$200) + 100 \times (\$1{,}500 - \$1{,}000) = \$80{,}000
$$

That $80,000 is deadweight loss: value nobody receives.

#### Misconception repair: "Raising the premium will always cover rising costs"

This treats the buyers as fixed. A price rise changes **who** is buying, so it changes the cost as well as the money coming in.

Look at Round 1 to Round 2. Using the midpoint base:

- Premium change: $600 / 1{,}700 \approx 35\%$ up
- Buyer change: $100 / 150 \approx 67\%$ down

Buyers fell by a larger percentage than the price rose, so demand was elastic here and money in **fell**, from $280,000 to $200,000.

It can be worse. Suppose high-risk riders would pay at most $2,800. Then every price fails: any price low enough to attract someone is below the average bill of those it attracts. **No break-even premium has any buyers, and the market vanishes.**

Competition does not repair this. A rival offering $1,400 faces the same hidden risks and the same exits.

The careful version is this: a price rise covers higher costs **if enough members, including lower-cost ones, still find cover worth buying.**

#### Faded example: your turn

> [!question] Finish the spiral  
> A bicycle-theft insurer pays $1,000 per stolen bike.
>
| Group | Owners | Chance of theft | Most they will pay |
| --- | --- | --- | --- |
| A | 200 | 5% | $80 |
| B | 100 | 20% | $380 |
| C | 100 | 50% | $600 |
>
> **Given:** the chance-weighted bills are $50, $200 and $500. Because group sizes differ, weight by members:
>
> $$
> \frac{200(\$50) + 100(\$200) + 100(\$500)}{400} = \$200
> $$
>
> Group A leaves.
>
> **Your steps:** (1) Find the next break-even premium. (2) Decide who stays. (3) Does the spiral continue? (4) Find the deadweight loss.

> [!check]- Answer & Why
>
> 1. Only B and C remain: $(100 \times \$200 + 100 \times \$500) / 200 = \$350$.
> 2. B will pay up to $380 and C up to $600, so **both stay**.
> 3. **It stops.** The premium covers the average bill of the people willing to pay it.
> 4. Only A is shut out: $200 \times (\$80 - \$50) = \$6{,}000$.
>
> A spiral need not wipe out the whole pool. It ends at the first stable price.

#### Change the rules

**Pooling rules** govern who is in the pool, when they can join or leave, and whether prices may differ between members. A **mandate** is a pooling rule that requires people to join, usually backed by a penalty.

Back to the riders. If all 300 must join, the premium stays at $1,400:

| Group | Gain under the spiral | Gain under an enforced mandate |
| --- | --- | --- |
| Low | $0 (uninsured) | $100 \times (\$500 - \$1{,}400) = -\$90{,}000$ |
| Medium | $0 (uninsured) | $100 \times (\$1{,}500 - \$1{,}400) = \$10{,}000$ |
| High | $100 \times (\$4{,}000 - \$3{,}000) = \$100{,}000$ | $100 \times (\$4{,}000 - \$1{,}400) = \$260{,}000$ |
| **Total** | **$100,000** | **$180,000** |

The mandate recovers the $80,000, but low-risk riders are **worse off**: they pay $1,400 for something they value at $500. A higher total does not mean everyone gains.

| Rule | Likely effect | Catch |
| --- | --- | --- |
| Mandate with a penalty of at least $900 | Low-risk riders join, because paying the penalty is no better than buying | Must be enforced |
| Mandate with a $300 penalty | Low-risk riders pay it and stay out (losing $300 beats losing $900) | The spiral continues |
| Group enrolment (everyone at a workplace is in by default, with no reward for leaving) | Membership depends on the job, not on each person's risk | Weakens if opting out pays |
| Limited sign-up period or waiting period | Harder to join only once trouble is expected | Does not force low-risk people in |
| Premium cap of $1,400, voluntary joining | Low-risk riders still leave, so the insurer loses money and may stop selling | A cheap price helps nobody who cannot get the product |

**How far to trust the model:** spirals have been observed. In a well-known study of Harvard's employee health plans, Cutler and Reber found that the most generous plan lost healthier members and was dropped within a few years. They do not appear in every insurance market. If cautious, low-risk people value cover highly, they may stay.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences: why can the break-even premium rise even though no individual's risk has changed?

> [!check]- Answer & Why  
> The break-even premium is the average expected bill of **current members**. When a higher price pushes out members whose bills are below average, the average of those who remain is higher. The mix of people changed, not any person's risk.

> [!question] 2. A workplace changes its rule  
> A warehouse requires all 200 workers to buy its health plan through pay deductions.
>
| Workers | Chance-weighted bill | Most they will pay |
| --- | --- | --- |
| 120 | $500 | $700 |
| 80 | $2,000 | $2,500 |
>
> Management now lets anyone opt out and keep the premium in their pay.
>
> (a) Find the premium before and after. (b) Who gains and who loses, and what is the net effect? (c) A manager says, "Set it at $2,600 to build a safety cushion." What happens?

> [!check]- Answer & Why  
> **(a)** Before: $(120 \times \$500 + 80 \times \$2{,}000) / 200 = \$1{,}100$. After opting out is allowed, the 120 leave because $1,100 is above $700. The remaining 80 need a premium of **$2,000**, and they stay because they will pay up to $2,500.
>
> **(b)** The 120 go from a gain of $\$700 - \$1{,}100 = -\$400$ each to $0, so together they gain **$48,000**. The 80 pay $900 more each, so they lose **$72,000**. The net effect is **−$24,000**. This equals the lost gains from trade: $120 \times (\$700 - \$500)$.
>
> So the new freedom helps one group, costs the other more, and shrinks the total.
>
> **(c)** $2,600 is above the $2,500 limit, so the remaining 80 leave too. There are no members, no premiums and no cushion.

---

### Retention Anchors

**Core primitives**

- **Risk pool:** the members whose premiums pay one another's claims.
- **Break-even premium:** the average expected bill of actual members, plus any running cost per member.
- **Premium spiral:** higher price → lower-risk members leave → higher average cost → higher price.
- **Pooling rules and mandates:** rules that control entry, exit and pricing within the pool.

**Causal edges**

- Hidden risk → one price for different people → the lowest-risk are the first to find it too expensive.
- Members leave → the *cost mix* changes, not just sales.
- Enforced joining → larger pool and lower premium → some members subsidise others.

**Boundary conditions**

- No spiral starts if every group will pay at least the pool average.
- A spiral stops at a price the remaining members will pay that covers their bills.
- If no such price exists, the market disappears.
- A weak penalty leaves the spiral in place.

**One question to ask about any policy:** *Who joins or leaves because of this, and what does that do to the average cost of those who remain?*
