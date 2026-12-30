## Cases: The Law Picks One Payer, the Market Another

### Advance Organizer

This course builds toward judging a tax plan, a budget, a subsidy or an industrial policy on your own. All of them raise the same first question: **who actually ends up paying?** A law can name who hands money to the government, but naming that person doesn't settle who ends up poorer.

You already have two tools for this:

- **Who Buys, Who Sells, and at What Price:** a price settles where the amount buyers want matches the amount sellers offer.
- **Compared to What?:** to measure what something *caused*, compare what happened with what would have happened without it.

> [!question] Entry Prediction  
> In 1990, the US Congress put a 10% tax on the part of a new boat's price above $100,000. It was meant to make wealthy yacht buyers pay.
>
> Who do you expect to end up poorer?
>
> - A) Only the wealthy buyers
> - B) Also the people who build boats
> - C) Only the boat dealers who send in the money
>
> Commit to one, with a one-line reason.

> [!check]- Answer & Why  
> **B is the possibility the law's design overlooked.** A wealthy buyer doesn't have to buy a new yacht. If enough buyers step away, the people who build yachts lose work.
>
> *How much* builders lost because of the tax is harder to say, because a recession hit at the same time. You will separate those two causes below.
>
> If you chose A, you followed the law's aim. If you chose C, you followed the path of the cash. Neither one tracks what people *do* next.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the boatyard

The tax took effect on January 1, 1991. Take an invented new yacht priced at $300,000. The tax is charged only on the part above $100,000: [lib.vt.edu](https://scholar.lib.vt.edu/VA-news/VA-Pilot/issues/1995/vp950618/06170274.htm)

$$
10\% \times (\$300{,}000 - \$100{,}000) = \$20{,}000
$$

A buyer facing that extra $20,000 can buy a used boat (the tax applied to new ones), keep the old boat, or spend the money on something else entirely.

Now look at the person building yachts. Her skill is shaping and finishing hulls, her home is near the yard, and another job at the same pay may be hard to find.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A buyer walks from an unsold new yacht toward a used boat while idle boatbuilders remain beside the new yacht.](Attachments/ch01_it01_v1.webp)
*The buyer the tax aims at can step away. The builders are left beside the yacht.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

In the picture, the **buyer walks away** to a **used boat** with no tax. The **unsold new yacht** and the **idle boatbuilders** stay behind. The buyer may be a little worse off for settling on a second choice. The builder may lose her income. No $20,000 reaches the government from this sale, because there was no sale.

The picture shows *how* the harm can travel. It does not prove how much harm the tax did in 1991.

#### Representational: two causes, one outcome

```mermaid
flowchart TD
    T["Tax on new yachts above 100,000 dollars"] --> B["Some buyers switch to other things"]
    B --> S["Fewer new yachts sold"]
    R["1990-91 recession"] --> S
    S --> W["Builders lose hours, pay or jobs"]
```

Two arrows point into "fewer new yachts sold". Keep them separate in your head. The National Bureau of Economic Research dates that recession from July 1990 to March 1991, so it overlaps the start of the tax.

#### Abstract: three terms and one rule

| Term | Plain meaning | Question it answers |
| --- | --- | --- |
| **Statutory incidence** | Whom the law names to pay ("statutory" means written in law) | Who must hand over the money? |
| **Economic incidence** | Who ends up poorer, compared with a world without the tax ("incidence" means where it falls) | Whose pocket is lighter? |
| **Tax shifting** | Moving the burden from the person named to someone else, through a changed price, wage or rent | How did it get there? |

> **The rule:** when prices, wages and rents are free to move, compare how easily each side can change what it does. The side that finds it **harder** to change tends to carry **more** of the burden.

---

### Worked Example: a payroll tax split "half and half"

A **payroll tax** is a tax on wages. The main US one, for Social Security and Medicare, is divided equally in law between employers and employees. To see why that legal split need not be the real one, use a simpler, **invented** tax. [gpo](https://www.gpo.gov/fdsys/pkg/ERP-2004/html/ERP-2004-chapter4.htm)

**Setup:** the wage is $20 an hour. A new tax of $2 an hour is charged, $1 to the worker and $1 to the employer.

**Assumed behaviour:** the workers live in a one-industry town and need these jobs. The employer can fairly easily buy machines or hire elsewhere.

| Step | What you do | Why |
| --- | --- | --- |
| 1. Baseline | No tax: worker gets $20, employer spends $20 | You need the "compared to what" |
| 2. Statutory | $1 on each side | This is only what the law says |
| 3. Behaviour | Employer can change easily; workers can't | This decides which way the wage moves |
| 4. What moves | The employer cuts back hiring unless labour gets cheaper. Workers accept a wage of $19.20 | The wage settles where jobs offered match people willing to work |
| 5. Worker | $\$19.20 - \$1 = \$18.20$, so $1.80 worse off | Compare with $20 |
| 6. Employer | $\$19.20 + \$1 = \$20.20$, so $0.20 worse off | Compare with $20 |
| 7. Check | $\$1.80 + \$0.20 = \$2.00$ | On each hour still worked, the $2 has to come from these two |

The law said 50/50. In this example the economic result is 90/10. The $19.20 is an assumed outcome chosen to fit the behaviour described. It is not a measurement of any real tax.

### Faded Example: a tax on landlords

A city charges landlords $200 a month for each rented flat. Before the tax, rent is $1,500. Both towns below are invented.

> [!question] Step A: you finish the arithmetic  
> In **Northtown**, tenants are tied down by jobs and schools. Owners can easily turn flats into offices. Some do, flats become scarcer, and rent settles at $1,650.
>
> How much worse off is the tenant each month? The landlord who keeps renting?

> [!check]- Answer & Why
>
> - Tenant: $\$1{,}650 - \$1{,}500 = \$150$ worse off.
> - Landlord: keeps $\$1{,}650 - \$200 = \$1{,}450$, so $50 worse off.
> - Check: $\$150 + \$50 = \$200$.
>
> The law named the landlord, but the tenant carries most of it. Owners could leave the rental business, and their leaving pushed rent up.

> [!question] Step B: now do the whole thing  
> In **Southtown**, tenants can easily move just across the city line, where there is no tax. The buildings are fit only for renting out as flats.
>
> Will rent settle nearer $1,530 or $1,650? Who carries how much?

> [!check]- Answer & Why  
> **Nearer $1,530.** If owners raise rent much, tenants leave and flats sit empty. The owners have no good other use for the buildings.
>
> - Tenant: $30 worse off.
> - Landlord: keeps $\$1{,}530 - \$200 = \$1{,}330$, so $170 worse off.
>
> Same tax and same legal payer as Northtown, but a very different economic incidence. What changed is who could change behaviour.

---

### First-Principles Mechanism & Misconceptions

#### Why the burden can move

1. Before the tax, the price makes the amount wanted match the amount offered.
2. The tax makes the deal less attractive to the side charged.
3. Some people on that side step back.
4. Now the two amounts no longer match.
5. The price moves until they match again. That movement hands part of the burden to the other side.

How far the price moves depends on **both** sides. If sellers are charged and buyers leave at the first sign of a higher price, the price can barely rise, so sellers keep most of the burden. If buyers stay put and sellers leave, the price rises a lot.

**Where the rule stops:**

- It assumes the price, wage or rent is free to move. If something holds it fixed, the chain can stall at step 5.
- It tells you the likely direction and rough weight. Exact dollar splits need evidence.
- People can be hurt by a deal that *stops happening*, such as the builder with no yacht to build. Counting only tax collected misses them.

#### Misconception 1: "Whoever the law charges bears the tax"

> [!question] Predict  
> A friend says: "The landlord pays the city, so tenants are completely safe." A second friend says: "No, landlords always just add it to the rent." Who is right?

> [!check]- Answer & Why  
> **Neither.**
>
> - **Refute the first:** in Northtown the landlord sent in $200 while the tenant ended up $150 poorer.
> - **Refute the second:** in Southtown the landlord could add only $30. Wanting a higher rent doesn't make tenants pay it.
> - **Repair:** the law tells you where to *start*. To find where the burden *ends*, ask what each side can do next and which way that pushes the price.

#### Misconception 2: "A tax aimed at rich buyers can only hurt rich buyers"

> [!question] Predict  
> "Builders aren't taxed and aren't rich buyers, so a yacht tax can't touch them." Find the broken link.

> [!check]- Answer & Why
>
> - **Refute:** builders' pay comes from buyers' purchases. A rich buyer has many other uses for the money, while a builder may have few other uses for her skill. If buyers step back, she feels it.
> - **Repair:** judge a tax by the responses it sets off, not by the wealth of the person it aims at. The US government's 2004 *Economic Report of the President* used this very case, noting that a significant part of the burden may fall on workers *if* buyers are quick to switch. [gpo](https://www.gpo.gov/fdsys/pkg/ERP-2004/html/ERP-2004-chapter4.htm)

#### Separating the tax from the recession

Boat output and jobs did fall. The same report says the claim that workers bore much of the tax cannot be conclusively determined, since the recession may have caused the decline. Congress repealed the tax in 1993. Repeal shows what lawmakers decided, not what caused the job losses. [gpo](https://www.gpo.gov/fdsys/pkg/ERP-2004/html/ERP-2004-chapter4.htm)

Here are **invented numbers** to show the method:

| New large boats sold | Number |
| --- | --- |
| Before (1990) | 100 |
| 1991 with recession but **no** tax (the counterfactual, never observed) | 80 |
| 1991 as it happened | 50 |

The total fall is 50. The recession accounts for $100 - 80 = 20$. The tax accounts for $80 - 50 = 30$.

The hard part is estimating that 80. One clue is what happened to boats priced just under $100,000, which met the recession but not the tax. It is an imperfect clue: a recession may hit expensive boats differently, and some buyers may have *moved down* to cheaper boats because of the tax.

---

### Contrasting Cases

| Case | Law charges or aims at | Who can change more easily? | Economic burden leans toward |
| --- | --- | --- | --- |
| Yacht tax, *if* buyers switch readily | Wealthy buyers (aim) | Buyers | Builders and the businesses selling to buyers |
| Invented split payroll tax | Worker and employer equally | Employer | Workers |
| Landlord tax, Northtown | Landlord | Owners | Tenants |
| Landlord tax, Southtown | Landlord | Tenants | Landlords, so little is shifted |
| **Non-example:** a yard loses orders in a recession with no tax | Nobody | Not relevant | No tax incidence at all, though builders are still hurt |

Southtown matters: sometimes the person named by law really does carry most of the tax. You find that out by checking, not by assuming.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how a tax charged to one person can end up costing another.

> [!check]- Answer & Why  
> The tax makes the deal less attractive to the person charged, so they buy, sell, hire or work less where they can. That changes the balance between what is wanted and what is offered, so a price, wage or rent moves. The move shifts part of the cost to the other side.
>
> A good answer includes **a change in behaviour** and **a change in price**. "They pass it on" skips both.

> [!question] 2. Discrimination  
> Label each statement as statutory incidence, economic incidence or tax shifting.
>
> - (i) "The act says hotel guests must pay $10 a night."
> - (ii) "Hotels cut room rates by $7 after the tax began, moving that cost onto themselves."
> - (iii) "Compared with no tax, guests are $3 a night poorer and hotels $7."

> [!check]- Answer & Why
>
> - (i) **Statutory:** it reports whom the law names.
> - (ii) **Shifting:** it describes the route, a price cut that moves burden from guests to hotels.
> - (iii) **Economic:** it reports the final result against a no-tax baseline.

> [!question] 3. Transfer to a new case  
> A town puts a $5 tax on each haircut, **paid by the customer**. Customers can easily get a haircut in the next town. The barbers have long leases and local licences. Before the tax, a haircut cost $30.
>
> Which way does the barber's price move, and who carries more?

> [!check]- Answer & Why  
> The barber's price is likely to **fall**, say to $26. The customer then pays $\$26 + \$5 = \$31$, only $1 more than before. The barber is $4 poorer on each haircut, and also loses any customers who still leave.
>
> The $26 is illustrative. What matters is the direction: customers can leave and barbers can't easily, so the burden shifts to barbers even though the law charged customers.

> [!question] 4. Spiral link: Compared to What?  
> "Boat-factory jobs fell 40% after the yacht tax, so the tax destroyed 40% of the jobs." What is wrong, and what would you need?

> [!check]- Answer & Why  
> It compares **after with before**. The right comparison is **with the tax against without the tax, at the same time**. The recession would probably have cut some jobs anyway.
>
> You would need a believable estimate of the no-tax path, for example from a similar untaxed business, checked for buyers switching into it. The error does not show that the tax did *nothing*. It shows that 40% is not yet a measure of its effect.

---

### Retention Anchors

**Primitives**

- **Statutory incidence:** whom the law names.
- **Economic incidence:** who ends up poorer than in a no-tax world.
- **Tax shifting:** the burden moving through a price, wage or rent.

**Causal chain**

- Tax → someone changes behaviour → price, wage or rent moves → burden lands.
- Harder to change → tends to carry more.
- Deal disappears → people can be hurt with no tax collected.

**Refuted**

- ✗ "The legal payer bears it." Check what both sides can do.
- ✗ "A tax on the rich stays with the rich." Their choices reach the people who sell to them and work for those sellers.
- ✗ "It fell after the tax, so the tax did all of it." Compare with the no-tax path.
