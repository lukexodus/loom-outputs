## The Member Both Sides Court

### Advance Organizer

**Where you are:** Chapter 7, Coalitions and the Failed Reorganization (unit 40 of 47).

**What you bring:**

- *Counting to Enough:* a winning coalition has enough support to pass a decision, and a blocking coalition has enough to stop it.
- *Moving the Exits: The Supplier With One Customer:* power shifts when someone gains or loses alternatives.
- *BATNA: The Best You Can Do Without Them:* your BATNA is the best option you have if this deal does not happen.

**The problem this solves:** A group reaches agreement, announces it, and then watches one member walk across to the other side. You will learn to see who is able to do that, and to predict when they will.

> [!question] Entry Prediction  
> A company council passes a plan with 51 of 100 votes. Sales holds 45, Operations 40, and IT (information technology) 15. Sales and Operations want opposite reorganization plans. IT has just told Sales "yes."
>
> Commit to answers: Should IT expect only about 15% of the gain? Is the Sales–IT agreement safe?

> [!check]- Answer & Why  
> Neither follows. Any two departments reach 51, so IT's 15 votes can complete a majority just as Sales's 45 can. Since Sales and Operations are far apart, both need IT. Whether IT stays depends on what Operations can offer it, which Sales's agreement does not control.

### Concrete-to-Abstract Model

#### The reorganization that was "approved" for nine days

Calder Foods is an invented company. Its council must choose how to reorganize staff support.

- **Sales** wants a Central Hub: one support desk for the whole company. It frees $900k a year.
- **Operations** wants Regional Pods: a support team in each region. It frees $600k a year.
- **IT** runs the computer systems that either plan needs. Its director ranks below both vice presidents on the org chart (the diagram of who reports to whom).
- If neither plan reaches 51 votes, nothing changes.

On Monday, the Sales vice president offers IT $120k of the freed budget, and IT says yes. That afternoon, Sales emails all staff: "The Central Hub is approved."

Nine days later, IT votes for Regional Pods.

The Sales vice president protests: "You agreed. And our plan saves more, so it is obviously better for the company." The second sentence may well be true. It still does not answer IT's question, which is "What does each plan leave *my department* with?"

#### First representation: count, then check interests

| Group | Votes | Passes? | Do interests allow it? |
| --- | --- | --- | --- |
| Sales alone | 45 | No | Not enough votes |
| Operations alone | 40 | No | Not enough votes |
| IT alone | 15 | No | Not enough votes |
| Sales + IT | 60 | Yes | Yes |
| Operations + IT | 55 | Yes | Yes |
| Sales + Operations | 85 | Yes | Unlikely: opposite designs |

A **pivotal member** is one whose exit turns a winning coalition into a losing one. Remove IT from Sales + IT and 45 votes remain, so IT is pivotal there. It is pivotal in Operations + IT too.

Sales is *also* pivotal in Sales + IT. So being pivotal in one group is only the first test. The second is whether your partners can **win some other way without you**. Sales and Operations can replace IT only by joining each other. IT can replace either one with the other.

This also shows why the org chart misleads: the lowest-ranking of the three holds the strongest position.

<!-- tapestry-visual:start id=ch07.it04.v1 -->
![Sales on the left and Operations on the right are far apart. Two overlapping loops, Sales plus IT with 60 votes and Operations plus IT with 55 votes, share IT in the middle, and both sides point toward it.](Attachments/ch07_it04_v1.webp)
*IT sits in the overlap of the two coalitions that interests currently allow.*
<!-- tapestry-visual:end id=ch07.it04.v1 -->

In the picture, distance stands for how far apart interests are, and each loop is a group that could win. The map breaks down in one way: distance is a rough sketch, not a measurement. Sales and Operations have no loop today, but a new deal between them could create one.

#### Second representation: what each path is worth to IT

A **rival-coalition offer** is an offer from another possible winning group that invites a member to leave the current one. It gives that member's BATNA a concrete value.

IT's **net value** is what it gets minus what the plan costs it.

| IT's option | Budget to IT | Cost to IT | Net value |
| --- | --- | --- | --- |
| Central Hub, with Sales | $120k | $40k | $80k |
| Regional Pods, with Operations | $200k | $50k | $150k |
| No change | $0 | $0 | $0 |

A rival offer matters only if the new group reaches the winning line, the offer can actually be delivered, and it is worth enough to the member to justify switching.

#### The rule underneath

A member gains leverage when partners have fewer ways to win without them and rivals can credibly offer them more. Predict that the member leaves when:

$$
p \times V_{rival} - C_{switch} > V_{current}
$$

- $V_{rival}$: net value of the rival offer
- $p$: chance it is delivered, such as 6 out of 10
- $C_{switch}$: what leaving costs, such as lost trust or looking disloyal to one's own people
- $V_{current}$: net value of staying

The formula assumes all four can be estimated in money terms. Treat the result as a reasoned estimate.

```mermaid
flowchart TD
    A["Which groups reach the winning line?"] --> B["Can the partners win without this member?"]
    B --> C["What is the best rival-coalition offer?"]
    C --> D{"Rival value times chance, minus switching cost, beats staying?"}
    D -->|Yes| E["Predict: the member leaves"]
    D -->|No| F["Predict: the member stays for now"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: could Calder have seen it coming?

**Step 1. Find the winning groups.** Any two departments pass a plan.  
*Why:* Until you know which groups can win, calling someone "important" is guesswork.

**Step 2. Try to win without IT.** Only Sales + Operations can, and their designs clash.  
*Why:* This is the partners' fallback against IT. It is weak, so IT is hard to replace.

**Step 3. Price the rival offer.** Operations offers a net $150k, with the budget already approved in writing by the finance chief, so $p = 1$.  
*Why:* A written approval can be checked. A boast cannot.

**Step 4. Price the switch.** IT's director puts the lost goodwill with Sales at $30k.  
*Why:* A promise holds partly because breaking it costs something.

**Step 5. Compare.** $1 \times 150 - 30 = 120$, which beats 80 (all in thousands). **IT leaves.**

**Step 6. Change the offer and predict again.** To keep IT, Sales needs IT's net to exceed $120k. With $40k in cost, the budget offer must exceed $160k. An offer of $180k gives a net of $140k, so IT stays unless Operations improves its bid.

#### The fight can go a long way

Suppose each side gets nothing if the other plan passes, and both keep bidding. Operations could offer up to nearly its whole $600k. To beat that, Sales would need to offer IT more than $560k, over **60%** of its $900k, to a department with **15%** of the votes. Sales would still keep something, so paying would beat losing.

Real bidding may stop much earlier. The point is what *sets the limit*: the alternatives, not the vote count. This is the lesson of *Win-Win, and Then the Fight*. Finding $900k of value does not settle who receives it.

> [!question] Faded Step: the hallway promise  
> Return to Sales's original offer (IT nets $80k). Operations still describes a net $150k, but now it is only a hallway promise with a 6 in 10 chance of being delivered. If it falls through, IT gets $0 from it. Switching still costs $30k.
>
> Steps 1 and 2 are unchanged. Complete the comparison. Then decide whether an 8 in 10 chance would change your answer.

> [!check]- Answer & Why  
> At 6 in 10: $0.6 \times 150 - 30 = 60$, which is below 80, so **IT stays**. The offer looks bigger but is worth less once you count the chance it fails and the cost of leaving.
>
> At 8 in 10: $0.8 \times 150 - 30 = 90$, which is above 80, so **IT leaves**. Operations did not need to raise its number. Making the same number more believable was enough.

#### Misconception 1: "Shares follow size or contribution"

By size, IT "should" get 15% of $900k, or $135k. Nothing in the council rule enforces that. Its share depends on who can replace it and who else wants it.

The reverse also happens. Give four members 40, 30, 25 and 5 votes, with 51 needed. The 5-vote member never turns a losing group into a winning one. It has a vote and **no leverage from that vote**. It might still have power another way, for example by controlling information or doing the work that carries the plan out.

#### Misconception 2: "Once formed, a coalition stays together"

A coalition reflects the offers and alternatives available at one moment. Change those and the best choice can change.

The "approved" email was a serious blunder. It was a public commitment by *Sales*, not by IT. It did little to raise IT's cost of leaving. It did raise the embarrassment Sales would suffer if the plan failed, which strengthened IT's hand. A better argument about company savings would not have fixed this, because IT's comparison was about its own net value.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why could Calder's smallest department command more than its vote share? Name one change that would sharply reduce that power.

> [!check]- Answer & Why  
> IT could complete a majority with either large department, while neither could easily win without IT. Its alternatives were good and theirs were poor.
>
> A package trade between Sales and Operations would reduce that power. For example, one desk for routine requests (Sales's priority) plus regional staff for urgent site problems (Operations's priority). If both prefer that package to paying IT's price, their 85 votes pass it without IT. The key change is that IT becomes replaceable. A merely stronger speech from either side would not do that.

> [!question] Apply it to a new case  
> A franchise association picks a supplier and needs 51 of 100 votes. A holds 35, B holds 30, C holds 20, D holds 15. A and B back different suppliers and are unlikely to join.
>
> C is with A and expects a net value of 10 points. B offers C a net of 14 points and says D will "probably" join, which you judge as 5 in 10. Without D, B's plan fails and C gets 0 from it. Leaving A would cost C 2 points.
>
> A's leader says, "D likes us, so we can do without C."
>
> 1. Is A's leader right?
> 2. Does C move now?
> 3. What happens if D first signs a binding commitment to B's plan?

> [!check]- Answer & Why
>
> 1. **No.** A + D is only 50 votes, one short. Liking is not enough if the count does not reach the line. Without B, A needs C.
> 2. **No.** B + C is also only 50, so B's offer depends on D. Its value is $0.5 \times 14 - 2 = 5$, below 10.
> 3. **C is predicted to move.** With D secured, B + C + D has 65 votes, and $1 \times 14 - 2 = 12$ beats 10. A could change this by raising C's value above 12.
>
> C is in every winning group that does not contain both A and B. That is the source of its leverage. But C can use B's offer only if the rival group can really reach 51.

### Retention Anchors

**Core ideas**

- **Pivotal member:** without this member, a particular winning coalition stops winning.
- **Rival-coalition offer:** another possible winning group's invitation to switch.

**Cause and effect**

- Partners have few ways to win without you → your leverage rises.
- A rival offer becomes larger or more believable → staying becomes less attractive.
- Former opponents find a deal they can share → the member in the middle loses leverage.

**Where the rule needs care**

- Votes and size are inputs to the count, not automatic shares of the gain.
- Trust, identity and public promises can hold a member despite a larger offer. Include them in the cost of switching.
- Winning a vote does not guarantee the work gets done. People the plan depends on can still quietly not comply.

**One question to carry into any case:** *Who can win without this member, and what else is this member being offered?*
