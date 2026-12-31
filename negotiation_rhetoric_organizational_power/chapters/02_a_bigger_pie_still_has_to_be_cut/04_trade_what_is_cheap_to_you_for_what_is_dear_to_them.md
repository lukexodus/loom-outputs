## Trade What Is Cheap to You for What Is Dear to Them

### Advance Organizer

A café group and a bakery have been stuck for two weeks on a bread supply deal. Each has sent the same demands three times. Someone finally says, "Let's just meet halfway on everything." It sounds fair, and it may leave value on the table that both sides could have had.

**Goal:** given point tables for two sides, build a deal that leaves both better off than the halfway split.

**What you bring:**

- From *Better Than What?*: judge any deal by your **gain over your fallback**, meaning what it gives you beyond what you would get with no deal.
- From *The Payment-Terms Standoff*: when two sides fight over one number, what one gains the other gives up.

**When this applies:** two or more **issues** (separate things to be decided) are open at once, and you can settle them together.

Three terms do the work in this unit:

| Term | Plain meaning |
| --- | --- |
| **Priority difference** | The two sides care about the issues to different degrees. |
| **Package trade** (also called **logrolling**) | You give ground on an issue that matters less to you and get ground on one that matters more. The other side does the reverse. |
| **Joint value** | Your points plus their points for the same **package** (one choice on every issue). |

> [!question] Entry Prediction  
> The cafés care a lot about early delivery and only a little about how long the contract runs. The bakery feels the opposite. Both care about price. Someone proposes the middle price, the middle delivery time and the middle contract length.
>
> Could another package be better for **both**? If so, which issues would you move?

> [!check]- Answer & Why  
> Yes. Give the cafés earlier delivery and give the bakery a longer contract. Each side gives up something it cares about a little and receives something it cares about a lot.
>
> Splitting every issue treats all issues as equally important to both sides. Here they are not. Price is different: both care about it, so moving it mainly shifts value from one side to the other.

### Conceptual Why + Worked Example

**The case (invented for illustration).** The cafés open with a price of $4.00 per loaf, delivery at 5 a.m. and a 6-month contract. The bakery opens with $5.00, 9 a.m. and 18 months.

Each option has a **money-equivalent score**. In both tables, 1 point is worth $100 a year to the side being scored.

| Issue and option | Café points | Bakery points |
| --- | --- | --- |
| Price $4.00 / $4.50 / $5.00 | 60 / 30 / 0 | 0 / 30 / 60 |
| Delivery 5 a.m. / 7 a.m. / 9 a.m. | 40 / 20 / 0 | 0 / 10 / 20 |
| Contract 6 / 12 / 18 months | 20 / 10 / 0 | 0 / 20 / 40 |

Fallbacks: the cafés can buy from another baker (worth 50). The bakery can fill its ovens with other orders (worth 45).

**Step 1. Score the halfway package** ($4.50, 7 a.m., 12 months).  
Cafés: $30+20+10=60$. Bakery: $30+10+20=60$. Joint value: $120$.  
*Why:* this is the deal to beat. Both sides clear their fallbacks, so it is acceptable. That does not make it the best available.

**Step 2. Find the points at stake on each issue** (best option minus worst).

| Issue | Cafés | Bakery | Who cares more |
| --- | --- | --- | --- |
| Price | 60 | 60 | Equal |
| Delivery | 40 | 20 | Cafés |
| Contract length | 20 | 40 | Bakery |

*Why:* opening demands show what each side **wants** on every issue. They do not show how **much** it wants each one. This table does, and the differences in it are the priority difference.

**Step 3. Move each unequal issue toward the side with more at stake.**

```mermaid
flowchart LR
  M["Halfway package<br/>Cafés 60, Bakery 60"] --> D["Delivery: 7 a.m. to 5 a.m.<br/>Cafés +20, Bakery -10"]
  D --> L["Contract: 12 to 18 months<br/>Cafés -10, Bakery +20"]
  L --> T["Package trade<br/>Cafés 70, Bakery 70"]
```

*Why in a pair:* moving delivery alone raises joint value by 10, but the bakery ends up worse off, so it would refuse. Adding the contract move repays it with something worth more than it gave up.

This answers a common worry, that any gain for you must leave the other side worse off overall. The cafés gain on delivery, the bakery loses on delivery, and the bakery **still finishes ahead** once the whole package is counted.

**Step 4. Check each side separately.**

| Package | Cafés (gain over fallback) | Bakery (gain over fallback) | Joint value |
| --- | --- | --- | --- |
| Halfway | 60 (+10) | 60 (+15) | 120 |
| Trade, price $4.50 | 70 (+20) | 70 (+25) | 140 |

Both sides beat the halfway deal.

**Step 5. Notice the fight that is left.** Keep 5 a.m. and 18 months, and change only the price.

| Price | Cafés | Bakery | Joint value | Outcome |
| --- | --- | --- | --- | --- |
| $4.00 | 100 | 40 | 140 | Bakery rejects (below 45) |
| $4.50 | 70 | 70 | 140 | Both accept |
| $5.00 | 40 | 100 | 140 | Cafés reject (below 50) |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 420" role="img" style="max-width:520px;width:100%;font-family:sans-serif;font-size:12px">  
<title>Café and bakery points by package (svg_diagram)</title>  
<rect x="210" y="40" width="250" height="200" fill="`#2e9e6a`" fill-opacity="0.15" />  
<line x1="60" y1="360" x2="460" y2="360" stroke="currentColor" />  
<line x1="60" y1="360" x2="60" y2="40" stroke="currentColor" />  
<line x1="160" y1="40" x2="160" y2="360" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="60" y1="300" x2="460" y2="300" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="110" y1="80" x2="410" y2="320" stroke="`#d9822b`" stroke-width="2" />  
<circle cx="210" cy="240" r="6" fill="currentColor" />  
<circle cx="260" cy="200" r="7" fill="`#2e9e6a`" />  
<circle cx="110" cy="80" r="6" fill="`#d9822b`" />  
<circle cx="410" cy="320" r="6" fill="`#d9822b`" />  
<g fill="currentColor">  
<text x="218" y="256">Halfway (60, 60)</text>  
<text x="268" y="196">Trade, price 4.50 (70, 70)</text>  
<text x="118" y="76">Price 5.00 (40, 100)</text>  
<text x="410" y="340" text-anchor="middle">Price 4.00 (100, 40)</text>  
<text x="335" y="60" text-anchor="middle">Both beat halfway</text>  
<text x="350" y="266">Joint value 140</text>  
<text x="166" y="52">Café fallback 50</text>  
<text x="455" y="294" text-anchor="end">Bakery fallback 45</text>  
<text x="110" y="376" text-anchor="middle">40</text>  
<text x="210" y="376" text-anchor="middle">60</text>  
<text x="310" y="376" text-anchor="middle">80</text>  
<text x="410" y="376" text-anchor="middle">100</text>  
<text x="52" y="324" text-anchor="end">40</text>  
<text x="52" y="244" text-anchor="end">60</text>  
<text x="52" y="164" text-anchor="end">80</text>  
<text x="52" y="84" text-anchor="end">100</text>  
<text x="260" y="402" text-anchor="middle">Café points</text>  
<text x="18" y="200" text-anchor="middle" transform="rotate(-90 18 200)">Bakery points</text>  
</g>  
</svg>

Read the picture in two directions. Moving from "Halfway" up and to the right helps both sides. Sliding along the orange line helps one side only by hurting the other.

So the package trade made the total bigger, but it did **not** settle who gets how much. Price is still a fixed-total fight, and anchors, fallbacks and concession patterns still matter there.

### Faded Example

**A stalled reorganization (invented).** A company merges Customer Support with Field Service. Six weeks later the two managers still disagree, and the new team runs two of everything. If they cannot agree, their director, who has sign-off authority, will decide for them. Each scores that fallback at 40.

| Issue (three options) | Support points | Field points |
| --- | --- | --- |
| Ticket software: Support's / blend / Field's | 50 / 25 / 0 | 0 / 10 / 20 |
| Weekend on-call: Field covers / shared / Support covers | 20 / 10 / 0 | 0 / 25 / 50 |
| Team lead: Support's pick / co-leads / Field's pick | 30 / 15 / 0 | 0 / 15 / 30 |

> [!question] Fill in the missing steps
>
> 1. Halfway scores: Support $=25+10+15=50$. Field $=$ ____.
> 2. Points at stake for Support: software 50, on-call 20, lead 30. For Field: ____, ____, ____.
> 3. Move software to ____ and on-call to ____. Leave the lead at ____.
> 4. New scores: Support ____, Field ____, joint value ____.
> 5. Field asks to name the team lead as well. Is each side still better off than halfway?

> [!check]- Answer & Why
>
> 1. Field $=10+25+15=50$. Joint value is 100.
> 2. Field: software 20, on-call 50, lead 30.
> 3. Software goes to **Support's** system, since Support has more at stake (50 against 20). On-call goes to **Support covers**, since Field has far more at stake (50 against 20). The lead stays at **co-leads** because both care equally, so moving it cannot raise joint value.
> 4. Support $=50+0+15=65$. Field $=0+50+15=65$. Joint value is 130. Each gains 15 over halfway and 25 over the director's decision.
> 5. No. Support $=50+0+0=50$ and Field $=0+50+30=80$. Joint value is still 130, but Support is no better off than at halfway. All of the improvement now goes to Field.

### Boundary Conditions & Failure Modes

| Where it breaks | Why | What to do |
| --- | --- | --- |
| Only one issue is open | There is nothing to give in exchange. | Bargain it as a fixed total, or check whether it is really several items (amount, date, instalments). |
| Both sides weigh every issue the same | No priority difference, so joint value does not change between packages. | Expect a straight contest over the split. |
| Your scores for the other side are wrong | Your "win for both" may be a loss for them. | Treat their table as an estimate. Watch which parts of a proposal they resist, and revise. |
| A middle option is not worth half | A "blended" software system may mean two half-working systems. | Score the actual option. Do not average the two ends by habit. |
| Points are on private scales | If a point means different things to each side, adding the points means nothing. | Compare each side only with its own halfway and fallback scores. |
| A side lacks authority over an issue | A manager cannot trade a budget that someone else signs off. | Confirm who can approve each item before offering it. |
| Joint value is high but one side is below its fallback | That side does better with no deal. | Rebalance, often through the equally weighted issue, or walk away. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the designer and the client
>
| Issue (three options) | Client points | Designer points |
| --- | --- | --- |
| Fee $2,000 / $2,400 / $2,800 | 40 / 20 / 0 | 0 / 20 / 40 |
| Deadline 2 / 3 / 4 weeks | 60 / 30 / 0 | 0 / 10 / 20 |
| Revision rounds 1 / 2 / 3 | 0 / 10 / 20 | 50 / 25 / 0 |
>
> Fallbacks: client 55, designer 45.
>
> (a) Find a package that beats the halfway split for both.  
> (b) The client then proposes $2,000, 2 weeks and 1 round, saying, "This creates just as much joint value, so you should be equally happy." Is the client right?

> [!check]- Answer & Why  
> **(a)** Halfway: client $20+30+10=60$, designer $20+10+25=55$. The client has more at stake on the deadline (60 against 20). The designer has more at stake on revisions (50 against 20). Trade them: **$2,400, 2 weeks, 1 round**. Client $=20+60+0=80$. Designer $=20+0+50=70$. Both beat halfway, and each gains 25 over its fallback.
>
> **(b)** No. Joint value is still 150, but the client now gets 100 and the designer 50. The designer is above the fallback of 45, yet **below** the halfway score of 55. Joint value measures the size of the total and says nothing about how it is divided.

> [!question] Transfer: the payday failure  
> A payroll software firm's system fails on payday for a restaurant chain. The firm first sends a long technical explanation, and the owner threatens to leave. Talks then stall on two demands:
>
> - **Refund:** the chain wants three months free. The firm offers nothing.
> - **Named engineer on call each payday:** the chain wants six months. The firm offers none.
>
> The firm proposes halfway on both: 1.5 months free and three months of cover. You learn that the owner's main fear is another missed payday. The firm is short of cash this quarter, but already has engineers on duty every payday.
>
> What package would you test, and what must you check before offering it?

> [!check]- Answer & Why  
> **Test:** the full six months of named cover, with a refund smaller than 1.5 months. Cover appears dear to the chain and cheap to the firm. Cash is dear to the firm and may matter less to the chain than preventing a repeat.
>
> **Check first:**
>
> - **The priorities.** "Main fear" does not prove the owner will give up much refund for more cover. It is your estimate until the owner responds.
> - **The promise.** An engineer already on duty may not have time to serve as a named contact. Someone with sign-off authority must commit the cover.
> - **Both fallbacks.** Compare the package with the chain switching suppliers and with the firm losing the account.
> - **The remaining split.** The size of the refund is still contested.
>
> The long explanation did not supply either thing now being traded. Even an accurate account of the fault does not by itself give the owner protection for the next payday.

### Retention Anchors

**Decision triggers**

- "Let's meet halfway on everything": ask who cares more about which issue.
- A deadlock with several open issues: stop settling them one at a time.
- "It's a win for both": score each side separately.

**Invariants**

- Compare every package with **each** side's fallback.
- Send each issue toward the side with more at stake, and **pair** the moves so both receive something.
- A bigger total still has to be divided.

**Error traps**

- Reading opening demands as a measure of how much each issue matters.
- Assuming your gain on one issue means their loss overall.
- Offering a one-sided move because joint value rose.
- Treating your guess about their priorities as fact.
