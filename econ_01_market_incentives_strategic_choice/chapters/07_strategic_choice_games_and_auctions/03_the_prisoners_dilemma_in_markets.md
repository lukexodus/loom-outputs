## The Prisoner's Dilemma in Markets

### Advance Organizer

**Where you are.** You can already read a payoff table, find a best response, spot a dominant strategy and test for a Nash equilibrium. This unit applies those tools to a troubling pattern: **each player chooses sensibly, and both end up worse off**.

**What problem it solves.** It explains why rivals may cut prices they would both like to keep high, pour money into ads that mostly cancel out, or overfish water they all depend on. It also shows what a rule must do to change that.

**Quick refreshers**

- **The crowded fishing bay:** each extra catch paid the boat that took it, while part of the cost (fewer fish later) landed on everyone else.
- **Dominance and Nash equilibrium:** a *dominant strategy* is your best choice whatever the other player does, and a *Nash equilibrium* is a set of choices where nobody gains by switching alone.

### A price war in one week

North Slice and South Slice are neighbouring pizza shops. Each pizza costs $4 to make. This week each owner picks a **High** price ($14) or a **Low** price ($10). They choose separately, at the same time, for this one week, with no enforceable deal.

Profit here means (price − cost per pizza) × pizzas sold.

| Situation | North's profit | South's profit |
| --- | --- | --- |
| Both High, each sells 100 | 10 × 100 = **1000** | **1000** |
| Only North Low: North sells 225, South sells 20 | 6 × 225 = **1350** | 10 × 20 = **200** |
| Only South Low | **200** | **1350** |
| Both Low, each sells 125 | 6 × 125 = **750** | **750** |

> [!question] Entry Prediction  
> Both owners are sensible, care only about this week's profit, and can see the whole table. Both Low pays each of them less than Both High. What happens?
>
> A. Both price High, since both benefit.  
> B. Both price Low.  
> C. One prices High and the other Low.
>
> Pick one and say why before opening the answer.

> [!check]- Answer & Why  
> **B.** Whatever South does, North earns more by pricing Low (1350 beats 1000, and 750 beats 200). South faces the same numbers. Both therefore price Low and earn 750 each, although 1000 each was available. The rest of the unit shows why "both benefit from High" is not enough.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Think as North

North cannot choose what South does, so North asks two separate questions.

- **"If South stays High?"** High gives 1000 and Low gives 1350. Cut.
- **"If South goes Low?"** High gives 200 and Low gives 750. Cut.

Low is North's dominant strategy. The same is true for South.

#### Step 2: See every profitable switch

In the standard payoff table, each cell reads (North, South).

|  | **South High** | **South Low** |
| --- | --- | --- |
| **North High** | 1000, 1000 | 200, 1350 |
| **North Low** | 1350, 200 | **750, 750** |

Each arrow below is one owner gaining by switching alone.

```mermaid
flowchart TD
    HH["Both High<br/>North 1000, South 1000"]
    LH["North Low, South High<br/>North 1350, South 200"]
    HL["North High, South Low<br/>North 200, South 1350"]
    LL["Both Low<br/>North 750, South 750"]
    HH -->|"North cuts: gains 350"| LH
    HH -->|"South cuts: gains 350"| HL
    LH -->|"South cuts: gains 550"| LL
    HL -->|"North cuts: gains 550"| LL
```

All paths lead to Both Low, and no arrow leads out of it. It is the Nash equilibrium.

#### Step 3: Private versus joint interest

**Private interest** is what a choice does to your own payoff. **Joint interest** is what it does to the players' payoffs added together.

Start at Both High and let North cut:

| Who | Change |
| --- | --- |
| North | +350 |
| South | −800 |
| **The two together** | **−450** |

North compares only the first row with zero. The loss to South is real, but it does not enter North's profit. This resembles an external cost: a choice pushes a cost onto someone who had no say in it.

Notice also that this is not a fixed pie. The two shops earn 2000 together at Both High, 1550 with one cut and 1500 at Both Low.

#### Step 4: The general rule

Call the restrained choice **Hold back** and the other one **Grab**. (You will often see these called *cooperate* and *defect*.) From your own point of view there are four payoffs:

| You | Other | Your payoff | Pizza value |
| --- | --- | --- | --- |
| Grab | Holds back | $T$ (temptation) | 1350 |
| Hold back | Holds back | $R$ (reward) | 1000 |
| Grab | Grabs | $P$ (punishment) | 750 |
| Hold back | Grabs | $S$ (sucker) | 200 |

A two-player game with the same payoffs for each side is a **prisoner's dilemma** when

$$
T > R > P > S
$$

Read it as three tests:

1. $T > R$: grabbing pays if the other holds back.
2. $P > S$: grabbing pays if the other grabs.
3. $R > P$: yet both do better if both hold back than if both grab.

Tests 1 and 2 make grabbing dominant. Test 3 makes that a problem for the players. The name comes from a story about two suspects questioned separately, but the structure is what matters.

### First-Principles Mechanism & Misconceptions

#### Why it happens

Each player controls **one row or one column, never a single box**. North cannot select "Both High." North can only select High, and then South's choice decides which box occurs. In each comparison, South's choice is held fixed, and cutting wins both times.

#### Misconception: "Rational players cooperate whenever both would benefit"

> [!question] Predict  
> The owners meet, agree that Both High is better, and shake hands. Nothing enforces the deal, and they care only about this week's profit. Does the handshake change what North should do?

> [!check]- Answer & Why  
> **No.** **Refute:** the handshake changes none of the four numbers. If South keeps the promise, North earns 1350 by breaking it instead of 1000. If South breaks it, North earns 750 by breaking it instead of 200.
>
> **Repair:** *rational* means choosing your best response given your own payoffs. It does not mean choosing whatever would be best if everyone chose it together. An agreement helps only if it changes what each side gets from breaking it.

**Boundary conditions.** Real people sometimes do hold back. That can happen when the money table leaves something out:

- An owner may care about keeping their word, so breaking it lowers that owner's real payoff.
- If the same sellers meet week after week, reputation and later sales become part of what today's cut is worth. A one-week table may no longer describe the choice.

Write the table in terms of what players actually care about, then apply the three tests.

#### Changing payoffs

To escape a dilemma, **change what each player gets**, so that holding back becomes the best response. Suppose an enforced charge $F$ applies to anyone who grabs. For holding back to be best whatever the other does:

$$
F > T - R \quad\text{and}\quad F > P - S
$$

So the charge must exceed the **larger** of the two gains from grabbing. A smaller charge leaves at least one situation where grabbing still pays, so it does not guarantee the fix.

#### Worked example: advertising

Two phone-plan firms split 100 million in profit before ad costs. An ad campaign costs 15 million. Ads only move customers from one firm to the other. A firm advertising alone takes 80 of the 100.

**1. Fill the table.** *Why:* the story must become numbers before you can compare choices. Figures are in millions.

|  | **B: no ads** | **B: ads** |
| --- | --- | --- |
| **A: no ads** | 50, 50 | 20, 65 |
| **A: ads** | 65, 20 | 35, 35 |

**2. Test each of the other firm's choices.** *Why:* this checks for dominance. If B has no ads, A compares 65 with 50 and advertises. If B advertises, A compares 35 with 20 and advertises.

**3. Compare the two matching boxes.** *Why:* dominance alone does not make a dilemma. Both advertising gives 35 each, less than 50 each. It is a dilemma.

**4. Size the fix.** *Why:* both gains from grabbing must be erased. They are $65-50=15$ and $35-20=15$, so a charge on advertising must exceed 15.

**5. Test it with a charge of 20.** *Why:* a rule should be checked against both best responses. Against no ads: $65-20=45<50$. Against ads: $35-20=15<20$. Neither firm advertises.

**6. Look for second-order effects.** *Why:* players and bystanders respond to the new rule. Money may move into sponsorships or sales agents (gaming the fix). A newcomer may find it harder to become known (a barrier to entry). Buyers lose out if the ads carried useful information.

A legal ban works on the same logic if the penalty and enforcement are strong enough.

#### Your turn (faded): overfishing

Two boats share a fishing ground. Season income is shown as (Boat 1, Boat 2).

|  | **2: Limit** | **2: Overfish** |
| --- | --- | --- |
| **1: Limit** | 60, 60 | 30, 80 |
| **1: Overfish** | 80, 30 | 45, 45 |

> [!question] Fill in the missing steps
>
> 1. Boat 1's best response if Boat 2 limits is ___.
> 2. Boat 1's best response if Boat 2 overfishes is ___.
> 3. Is this a prisoner's dilemma? ___, because ___.
> 4. A charge for overfishing guarantees restraint if it exceeds ___.
> 5. A fine of 40 is collected only when an overfisher is caught. Each boat judges by the chance-weighted average. Does a catch chance of 0.25 work? Does 0.6?

> [!check]- Answer & Why
>
> 1. **Overfish**, since 80 > 60.
> 2. **Overfish**, since 45 > 30.
> 3. **Yes.** Overfishing is dominant, yet 45 each is worse than 60 each.
> 4. **20.** The gains are 80 − 60 = 20 and 45 − 30 = 15, and the charge must beat the larger.
> 5. At 0.25 the average fine is 10, below both gains, so **both still overfish**. At 0.6 it is 24, above both gains, so **limiting becomes dominant**. A large fine on paper does little if detection is rare.

With many boats the same logic can apply. If each boat gains by overfishing whatever the others do, but all would gain from shared restraint, the tragedy of the commons is a many-player prisoner's dilemma. An enforced quota is one way to change the payoffs.

### Contrasting Cases

|  | Price cuts | Advertising | Overfishing | **Non-example:** card payments |
| --- | --- | --- | --- | --- |
| "Grab" choice | Price Low | Run ads | Overfish | Accept cards |
| Is it dominant? | Yes | Yes | Yes | Yes |
| Does both choosing it hurt both players? | Yes | Yes | Yes | **No** |
| Prisoner's dilemma? | Yes | Yes | Yes | **No** |
| Effect on others | Buyers gain from lower prices | Depends on whether ads inform | Future fish users lose | Buyers gain convenience |

**The non-example.** Two food stalls each decide whether to accept cards. Accepting earns a stall 12 and refusing earns 9, whatever the other stall does. Accepting is dominant, and both accepting (12 each) beats both refusing (9 each). Private interest and joint interest point the same way, so there is nothing to repair.

**"Bad for the players" is not "bad for society."** *Joint* here counts only the players. The pizza shops' dilemma helps their customers. A rule that stops discounting would rescue the sellers at the buyers' expense. In many countries, rivals who agree to fix prices are breaking competition (antitrust) law. Before designing a fix, ask who else is in the story.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why both pizza shops price Low although both would earn more at High.

> [!check]- Answer & Why  
> Each shop controls only its own price. Low earns more whether the rival prices High or Low, so it is dominant. Each cut also reduces the rival's profit, which the cutter does not count. When both follow their private interest, both land in a box that is worse for each than Both High.

> [!question] 2. Discrimination  
> Two symmetric markets each choose whether to advertise. Which is a prisoner's dilemma?
>
| Your profit when | Market A | Market B |
| --- | --- | --- |
| Neither advertises | 20 | 40 |
| Only you advertise | 30 | 55 |
| Only the rival advertises | 14 | 25 |
| Both advertise | 24 | 32 |

> [!check]- Answer & Why  
> **Only B.** In both markets advertising is dominant. In A, both advertising (24) beats neither advertising (20), so dominance leads to a better result for both. In B, both advertising (32) is worse than neither (40). The ordering 55 > 40 > 32 > 25 matches $T>R>P>S$.

> [!question] 3. Novel transfer: platform work  
> Two couriers share a delivery bonus. Each chooses normal or long hours. Payoffs already subtract the effort of working.
>
|  | **B: normal** | **B: long** |
| --- | --- | --- |
| **A: normal** | 70, 70 | 50, 85 |
| **A: long** | 85, 50 | 60, 60 |
>
> A rule bans long hours. A violator is caught with chance 0.5 and fined 16. Couriers judge by the chance-weighted average. Does the rule work? If not, what fine would?

> [!check]- Answer & Why  
> **It does not work.** The average fine is 0.5 × 16 = 8. Long hours still pay if the other works normal hours (85 − 8 = 77 > 70) and if the other works long (60 − 8 = 52 > 50). The gains to erase are 15 and 10, so the average fine must exceed 15. At a catch chance of 0.5, the fine must be **more than 30**.

> [!question] 4. Novel transfer: a pricing policy  
> A city bans the two pizza shops from charging less than $14, and enforces it. Who gains, who loses, and what might happen next?

> [!check]- Answer & Why  
> The shops move from 750 each to 1000 each, so they gain. Buyers pay $14 instead of $10, and some buy less: total sales fall from 250 pizzas to 200. The shops may then compete in other ways, such as free drinks, bigger toppings or faster delivery. This uses up some of the extra profit, although some buyers may value those extras. The rule solves the sellers' dilemma, not a problem for buyers.

> [!question] 5. Spiral link  
> (a) Apply the unilateral deviation test to Both High and Both Low in the pizza game. (b) What does price cutting share with the crowded fishing bay?

> [!check]- Answer & Why  
> (a) **Both High fails:** either shop gains 350 by cutting alone. **Both Low passes:** a shop that raises its price alone falls from 750 to 200, so Both Low is a Nash equilibrium.
>
> (b) In both, the chooser receives the gain while some of the cost falls on others and is left out of the choice. In the bay, the cost is a smaller fish stock. In the pizza market, it is the rival's lost profit.

### Retention Anchors

**Primitives**

- **Prisoner's dilemma:** $T>R>P>S$. Grabbing is dominant, but both grabbing is worse for each than both holding back.
- **Private versus joint interest:** what I gain by switching can differ from what the players gain together.
- **Changing payoffs:** make the expected penalty exceed both $T-R$ and $P-S$.

**Causal chain**

Own gain counted, rival's loss ignored → grabbing is dominant → both grab → both earn less → an enforced change in payoffs can change both best responses.

**Refuted**

- "Rational players cooperate whenever both would benefit." They choose best responses to their own payoffs.
- "A promise solves it." Not unless something changes the payoff from breaking it.
- "Escaping the dilemma is always good." It may help sellers while hurting buyers.
