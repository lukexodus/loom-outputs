## Envelopes or Roads?

### Advance Organizer

**Where you are:** Chapter 6 of 9, Staying in Power: Selectorate Incentives (Unit 36 of 50).

**Refresher from "Whom Must a Leader Keep?":** The **selectorate** is everyone with a say in choosing the leader, and the **winning coalition** is the part of it whose support the leader must keep to stay in power.

**The policy failure to explain:** A town's market road floods every rainy season. An engineer's report shows that fixing it would be worth far more than it costs. The money goes out as cash envelopes to the mayor's backers instead.

**What you will be able to do:** Given a fixed fund and a coalition size, work out what each supporter could get, and judge whether private rewards or something for everyone keeps support better.

**Three new terms** (a "good" here means anything useful a person can receive, such as money, a job, a road or a service):

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Private goods to supporters** | Benefits given only to chosen people; others can be shut out | Cash envelope, favoured contract, job for a backer |
| **Public goods** | Benefits that reach everyone, supporter or not, where one person's use barely reduces another's | Drained road, clean air, street lighting |
| **Private share per supporter** | What each backer gets if a fund is split equally among the coalition | Fund ÷ coalition size |

> [!question] Entry Prediction  
> The mayor of Marlo (an invented town of 40,000 residents) has **1,200,000 coins** this year. She can do **one** of two things:
>
> - split it into envelopes for her winning coalition, or
> - repair the road, which is worth **200 coins a year to every resident**.
>
> What does she do if her coalition is **100** people? What if it is **24,000**? She is the same person with the same motive (staying mayor) both times. Commit to an answer and a reason.

> [!check]- Answer & Why  
> **100 supporters: envelopes.** Each gets 1,200,000 ÷ 100 = 12,000 coins, far more than the 200 the road is worth to them.
>
> **24,000 supporters: road.** Each envelope would hold only 1,200,000 ÷ 24,000 = 50 coins, less than the 200 the road is worth.
>
> The mayor did not change. The number of ways the fund had to be cut changed.

### Concrete-to-Abstract Model

#### The grounded case

To see the logic clearly, we simplify:

- The fund is fixed, and it goes entirely to envelopes or entirely to the road.
- The road is worth 200 to each person, including each supporter, however many people use it.
- Supporters judge the mayor only by what they themselves receive.

The key difference is that **an envelope fund gets divided, but a road does not**. Adding one more supporter makes every envelope thinner. It takes nothing away from anyone's use of the road.

| Coalition size | Private share per supporter | Road value per supporter | Better for keeping support |
| --- | --- | --- | --- |
| 100 | 12,000 | 200 | Envelopes |
| 1,000 | 1,200 | 200 | Envelopes |
| 6,000 | 200 | 200 | Tie |
| 12,000 | 100 | 200 | Road |
| 24,000 | 50 | 200 | Road |

#### Picture it

In the picture below, compare the **thick envelope** of a small group with the **thin envelope** of a large one. The **road** looks the same in both.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![Two equal money chests. A few people hold thick envelopes on the left, many people hold thin envelopes on the right, and one intact road runs beneath both groups.](Attachments/ch06_it02_v1.webp)
*The envelope fund is divided by coalition size; the road is not.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

#### The structure

#### The invariant

With fund $F$ and coalition size $W$, the private share per supporter is:

$$
s = \frac{F}{W}
$$

The public good is the better way to keep support when the share falls below $v$, its value to each supporter:

$$
\frac{F}{W} < v \quad\text{which is the same as}\quad W > \frac{F}{v}
$$

For Marlo, the switching size is $1{,}200{,}000 / 200 = 6{,}000$ supporters.

#### Back to "Loud Winners, Scattered Losers"

With 100 supporters, the envelopes are a **concentrated benefit**: 12,000 coins each. The cost is **diffuse**: every other resident loses a road worth 200 to them. The free-rider problem makes those many small losers hard to organize.

The town as a whole loses badly. The road is worth 200 × 40,000 = **8,000,000** coins a year, over six times the fund. The mayor has read the report and still chooses envelopes. This is an **incentive explanation**, not an ignorance explanation.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a reform widens the coalition

A governor has **6,000,000** coins. A clean-water system is worth **500** to each resident. She now needs **3,000** supporters. A proposed reform to how governors are chosen would mean she needs **30,000**.

1. **Name the quantities:** $F = 6{,}000{,}000$, $v = 500$, $W = 3{,}000$.  
   *Why:* The comparison needs what can be divided, how many ways, and what the shared option is worth to one person.
2. **Find the current share:** $6{,}000{,}000 / 3{,}000 = 2{,}000$.  
   *Why:* A supporter cares about their own slice, not the size of the whole fund.
3. **Compare:** $2{,}000 > 500$, so private goods win.  
   *Why:* Giving up the slice for clean water would leave each supporter 1,500 worse off.
4. **Find the switching size:** $6{,}000{,}000 / 500 = 12{,}000$.  
   *Why:* This shows how far a reform must move the coalition to change the choice.
5. **Apply the reform:** $6{,}000{,}000 / 30{,}000 = 200 < 500$, so the water system wins.  
   *Why:* The reform pushes $W$ past 12,000.
6. **State the mechanism:** The reform changes $W$, which shrinks the private share, which makes the shared benefit worth more to each supporter than cash.

A reform that raised $W$ only to 8,000 would leave the share at 750, still above 500. **A wider coalition does not flip the choice unless it crosses the switching size.**

#### Faded practice: your turn

> [!question] Flood wall or favours?  
> A mayor has **900,000** coins. A flood wall is worth **300** to each resident. He needs **1,500** supporters.
>
> **Done for you:** The share is 900,000 ÷ 1,500 = 600. Since 600 > 300, private goods win.
>
> **Now you:** A rule change raises the needed coalition to **4,500**.
>
> 1. What is the switching size?
> 2. What is the new private share?
> 3. What should he fund to keep support, and what causes the change?

> [!check]- Answer & Why
>
> 1. **Switching size:** 900,000 ÷ 300 = **3,000**.
> 2. **New share:** 900,000 ÷ 4,500 = **200**.
> 3. **Flood wall.** 200 is less than 300, so each supporter now values the wall more than a slice of the fund.
>
> **Why:** The wall did not become more useful and the fund did not shrink. The coalition crossed 3,000, which pushed the private share below the wall's value.

#### Misconception repair

**Tempting claim:** "Leaders with large coalitions provide public goods mainly because they are more virtuous."

Run the **counterfactual**: keep the same leader, knowledge and motives, and shrink only the coalition. Each rival explanation predicts something different.

| Explanation | What should happen if Marlo's coalition falls from 24,000 to 100? | Fits the model's prediction? |
| --- | --- | --- |
| Virtue | She keeps funding the road | No |
| Ignorance | No clear reason for any change, since her information is the same | No |
| Incentive | She switches to envelopes | Yes |

A large coalition can make a self-interested leader **act like** a generous one. Seeing a road built therefore tells you little, by itself, about the builder's character.

This does not show that character never matters. It shows that you do not need a change in character to explain the switch. Real leaders also usually mix both kinds of spending; the model predicts which way the **mix** leans.

#### How firm is the real-world evidence?

The arithmetic follows from the assumptions. How well it describes actual countries is a separate question. The idea comes from selectorate theory, set out in *The Logic of Political Survival* by Bueno de Mesquita, Smith, Siverson and Morrow. Clarke and Stone challenged the original statistical tests, reporting that most major findings failed once democracy was properly controlled for. The authors accepted part of that criticism, ran new tests, and argued that coalition size still predicts these outcomes. Treat the model as a useful diagnostic with debated evidence, not as a law. [Selectorate theory +2](https://www.wikipedia.org/wiki/Selectorate)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain why a growing coalition pushes a leader toward public goods. Do not mention the leader's character.

> [!check]- Answer & Why  
> A fixed private fund must be split among all supporters, so each share shrinks as the coalition grows. A public good is not split, so its value to each person stays the same. Once the share falls below that value, the public good keeps support better.
>
> **Why this counts:** A complete answer has all three links: **division**, **no division**, and **crossover**. "Envelopes get too expensive" is only part of it unless you say what they are being compared with.

> [!question] 2. Transfer: the union's legal-aid office  
> A union president controls **400,000** coins. A legal-aid office is worth **100** to each member. The president needs **8,000** members' support and runs the office. A new rule lets a small assembly choose the president, so only **500** supporters are now needed.
>
> 1. Predict what happens to the office, using numbers.
> 2. A member says, "If we just explained how valuable the office is, the president would keep it." Assess this.
> 3. What office value would keep it the better choice even with 500 supporters?

> [!check]- Answer & Why
>
> 1. **Before:** 400,000 ÷ 8,000 = 50, which is less than 100, so the office wins. **After:** 400,000 ÷ 500 = 800, which is more than 100, so private rewards win. Expect the office to be cut in favour of perks for the 500.
> 2. **Weak remedy.** Nothing suggests the president is unaware of the office's value. Explaining the same value again leaves 800 greater than 100. Changing **whose support is needed** addresses the cause.
> 3. **More than 800 per supporter.** At exactly 800 it is a tie.
>
> **Why it transfers:** "Public" is relative to the group. The office benefits all members, supporters or not, so inside the union it plays the role the road played in Marlo.

### Retention Anchors

**Core primitives**

- **Private goods:** only chosen people receive them.
- **Public goods:** everyone receives them, and sharing barely reduces their value.
- **Private share per supporter:** $s = F/W$.

**Causal edges**

- Larger $W$ → smaller $s$.
- $s < v$ → public goods keep support better.
- Smaller $W$ → larger $s$ → private rewards become more attractive.

**Boundary conditions**

- The switch occurs at $W = F/v$; a larger coalition that stays below it changes nothing in this all-or-nothing model.
- A public good that supporters value very little may lose even with a large coalition.
- A "public" good that crowds up or can exclude people behaves less like the road in this model.
- Real budgets mix both kinds of goods.

**One line to keep:** Envelopes get divided; roads do not.
