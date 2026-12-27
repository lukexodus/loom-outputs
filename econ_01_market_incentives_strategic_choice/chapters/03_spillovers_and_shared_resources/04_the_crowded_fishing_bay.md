## The Crowded Fishing Bay

### Advance Organizer

**Where this fits.** In the generator unit, one person's choice pushed a cost onto a neighbor who had no say. Here the people causing the harm and the people suffering it are **the same group**, all taking from one shared stock.

**The problem it solves.** You will be able to look at a shared thing (fish, groundwater, a free road), predict how heavily it gets used, and test whether a proposed rule changes that.

**Two refreshers**

- **Deciding at the margin** (One More Trip): take one more step only while its added benefit covers its added cost.
- **External cost** (The Generator Next Door): a cost that lands on someone other than the decision maker, so the private margin (what the chooser counts) differs from the social margin (what everyone together bears).

**Three words for this unit**

- **Fish stock:** the fish alive in the water now.
- **Regrowth:** the new fish the stock produces each season.
- **Fleet:** all the boats fishing the bay.

> [!question] Entry Prediction  
> A bay is open to anyone. Running a boat costs $50 a day, including what its owner could have earned elsewhere. With 4 boats, each brings in $140 of fish. Each extra boat lowers every boat's catch by $20.
>
> Where will the number of boats stop? Will the fleet as a whole gain more there than it did with 4 boats? Commit to a number and a yes or no.

> [!check]- Answer & Why  
> It stops at **8 boats**, and the fleet gains far **less**: $80 a day in total, compared with $360 at 4 boats. Each new owner compares only their own catch with their own $50. The catch they take away from everyone else never enters that comparison.

### Intuition to Formalism

#### Step 1: The concrete bay

Assumptions: each owner has one identical boat, anyone may fish, and the selling price of fish does not change with how much this bay supplies.

The table shows the **settled daily catch**, meaning what each fleet size brings in after the fish stock has had several seasons to adjust to it.

| Boats | Catch per boat | Total catch | Total added by this boat | Total running cost | Fleet's leftover gain |
| --- | --- | --- | --- | --- | --- |
| 1 | 200 | 200 | +200 | 50 | 150 |
| 2 | 180 | 360 | +160 | 100 | 260 |
| 3 | 160 | 480 | +120 | 150 | 330 |
| 4 | 140 | 560 | +80 | 200 | **360** |
| 5 | 120 | 600 | +40 | 250 | 350 |
| 6 | 100 | 600 | 0 | 300 | 300 |
| 7 | 80 | 560 | −40 | 350 | 210 |
| 8 | 60 | 480 | −80 | 400 | **80** |
| 9 | 40 | 360 | −120 | 450 | −90 |

All money figures are dollars per day. "Leftover gain" is total catch minus total running cost.

#### Step 2: Worked example, the 5th owner

1. **Her own comparison.** She would catch 120 and spend 50. She gains 70, so she goes. *Why:* this is the only money that reaches or leaves her pocket.
2. **What happens to the others.** Each of the 4 existing boats drops from 140 to 120. Together they lose $4 \times 20 = 80$. *Why:* the same stock is now split among more boats and supports less catch for each.
3. **The bay's comparison.** Her boat adds only $120 - 80 = 40$ to the total catch, but costs 50 to run. The fleet's leftover gain falls from 360 to 350.
4. **The gap.** The trip is worth $+70$ to her and $-10$ to the fleet. The difference, 80, is the external cost.

#### Step 3: Your turn, the 7th owner

> [!question] Faded Example  
> Six boats are fishing. (a) Does a 7th owner go? (b) How much catch do the other six lose together? (c) By how much does the fleet's leftover gain change?

> [!check]- Answer & Why  
> (a) **Yes.** Her catch of 80 beats her cost of 50.  
> (b) $6 \times 20 = 120$.  
> (c) Her boat adds $80 - 120 = -40$ to the total catch and also burns 50 in running cost, so the change is $-90$ (from 300 to 210).  
> *Why it still happens:* she receives the whole 80 of her catch, while the 120 loss is spread over other people.

The 8th owner also goes (60 is more than 50). The 9th stays home (40 is less than 50). **The fleet stops growing at 8.**

#### Step 4: How the stock gets depleted

A newly arrived boat does not see the settled numbers at first. The fish are still there in the first season, so its catch looks better than the table says. The shrinking stock shows up later, after the owner has already bought the boat.

**Figure: the depletion loop**

```mermaid
flowchart TD
    A["Owner compares own catch with own running cost"] -->|"catch covers cost"| B["One more boat goes out"]
    B --> C["More fishing pressure on the same fish"]
    C --> D["Fewer fish left to breed"]
    D --> E["Stock settles lower"]
    E --> F["Every boat catches less"]
    F -->|"next owner checks again"| A
    A -->|"catch no longer covers cost"| G["Fleet stops growing"]
```

#### Step 5: Two views of the next boat

**Figure: own catch versus what the boat adds to the total (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" width="100%" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Own catch versus added total catch by boat number (svg_diagram)</title>  
<g stroke="currentColor" fill="none">  
<line x1="70" y1="30" x2="70" y2="350" />  
<line x1="70" y1="230" x2="610" y2="230" opacity="0.4" />  
<line x1="70" y1="180" x2="610" y2="180" stroke-dasharray="10 4 2 4" />  
<line x1="302" y1="30" x2="302" y2="350" stroke-dasharray="2 5" opacity="0.6" />  
<line x1="534" y1="30" x2="534" y2="350" stroke-dasharray="2 5" opacity="0.6" />  
</g>  
<polyline fill="none" stroke="`#2f7ed8`" stroke-width="3" points="128,30 186,50 244,70 302,90 360,110 418,130 476,150 534,170 592,190" />  
<polyline fill="none" stroke="`#d9534f`" stroke-width="3" stroke-dasharray="8 5" points="128,30 186,70 244,110 302,150 360,190 418,230 476,270 534,310 592,350" />  
<g text-anchor="end">  
<text x="62" y="34">200</text>  
<text x="62" y="134">100</text>  
<text x="62" y="234">0</text>  
<text x="62" y="334">−100</text>  
</g>  
<g text-anchor="middle">  
<text x="128" y="370">1</text>  
<text x="186" y="370">2</text>  
<text x="244" y="370">3</text>  
<text x="302" y="370">4</text>  
<text x="360" y="370">5</text>  
<text x="418" y="370">6</text>  
<text x="476" y="370">7</text>  
<text x="534" y="370">8</text>  
<text x="592" y="370">9</text>  
<text x="340" y="392">Boat number</text>  
<text x="302" y="20">Best for fleet: 4</text>  
<text x="534" y="20">Open access: 8</text>  
</g>  
<text x="380" y="92" fill="`#2f7ed8`">Own catch (solid)</text>  
<text x="220" y="272" fill="`#d9534f`">Added to total (dashed)</text>  
<text x="80" y="196">Running cost: 50</text>  
</svg>

Owners follow the **solid** line until it drops below cost. The fleet would do best by following the **dashed** line.

#### Step 6: The invariant rule

Let $c(n)$ be the catch per boat with $n$ boats, and $k$ the cost of running one boat.

- **An owner goes** if $c(n) \geq k$.
- **The fleet gains** from that boat only if its added total catch is at least $k$:

$$
\underbrace{c(n)}_{\text{own catch}} - \underbrace{(n-1)\times[c(n-1)-c(n)]}_{\text{catch taken from others}} \geq k
$$

The first test leaves out the second term. That omission is the whole problem.

### First-Principles Mechanism & Misconceptions

#### Naming what you just saw

A **common resource** is something that (1) many people can take from, with no one easily able to stop them, and (2) is used up as it is taken, so one person's take leaves less for others.

The **tragedy of the commons** is the overuse that follows: each user collects the full gain from taking more but bears only part of the damage, so total use runs past the level that is best for the group.

Note what this does **not** require. Nobody has to be foolish, dishonest, or unaware that the stock is shrinking.

#### Predict, refute, repair

> [!question] Predict  
> "These families depend on the bay, so they will naturally conserve it." Suppose there are 8 boats and one owner, Ana, stays home to protect the stock. What happens?

> [!check]- Answer & Why  
> **Refute:** Ana gives up her $10 of leftover gain. Settled catch for the other 7 rises from 60 to 80, so her sacrifice goes to them. Because access is open, an 8th boat now expects 60 or more and takes her place.  
> **Repair:** Depending on a resource gives you a reason to want **everyone** to hold back. It does not make holding back alone pay. A fish you leave in the water is not saved for you. Restraint works when the others, including newcomers, are bound too.

#### Where the result changes

| Condition | Effect | Why |
| --- | --- | --- |
| One owner controls the whole bay and can keep others out | Stops at 4 boats | The harm to the other boats is now the owner's own loss |
| Running cost rises to $190 | Only 1 boat, no overuse | No second boat covers its cost |
| Running cost falls to $30 | 9 boats | Cheaper trips make smaller catches worth taking |
| A nearby factory closes | Likely more boats | Owners' outside earnings fall, so the opportunity cost of fishing falls |
| A small, stable group can watch each other | Overuse can be prevented | They can make rules, spot cheating, and penalize it |

The tragedy is a risk of **open, unmanaged** use, not a law of nature. Elinor Ostrom, who received the 2009 Nobel Memorial Prize in economics, documented communities that managed fisheries, forests and irrigation water for generations with their own rules and monitoring.

Could the fishers simply pay each other to stay home, as in Coase bargaining? With open access, paying one owner to stay home invites another to show up. Without a way to exclude newcomers, and with many people to organize, transaction costs can sink the deal.

#### Which rule stops it?

**Access rules** limit who may fish, when, where, or with what gear. A **quota** limits how much may be taken, either as one shared total or as individual shares. Test every rule with one question: **what does it do to the next boat's comparison?**

**Worked test 1: a daily charge per boat.** The 5th boat's external cost is 80, so charge $80.

- 4th boat: $140 - 50 - 80 = +10$, so it goes.
- 5th boat: $120 - 50 - 80 = -10$, so it stays home.

The fleet stops at 4. But the authority collects $4 \times 80 = 320$, leaving fishers only 40 in total, **less than the 80 they had before**. Total gain rose to 360, yet fishers lose unless the money comes back to them. Expect them to oppose it.

**Worked test 2: one shared catch limit of 560 a day.** Assume this keeps the stock healthy and boats split the 560 evenly.

- With 11 boats, each gets about 51, which covers 50, so the 11th goes.
- With 12 boats, each gets about 47, so the 12th stays home.

The stock is protected, but 11 boats spend 550 to catch 560. The gain is almost entirely burned in running costs. Real fleets would also race to catch their fill before the limit closes the day.

> [!question] Faded Test: individual quotas  
> Now the 8 current owners each get the right to 70 of the 560, and no one else may fish. (a) What does each owner gain? (b) If these rights can be rented between owners and one boat can land 140, what happens?

> [!check]- Answer & Why  
> (a) $70 - 50 = 20$ each, or 160 in total. A newcomer has no share, so the fleet cannot grow, and no one needs to race.  
> (b) An owner staying ashore would accept anything above 20 for their share. A second owner gains $(140-50) - 20 = 70$ by adding it, so will pay up to 70. Both benefit at any price in between. Four boats end up fishing and the total gain reaches 360.  
> *Why:* this works like a tradable permit cap. The limit protects the stock, and trading removes unnecessary boats.

**What can still go wrong**

- **Limiting only the number of boats:** owners may buy bigger engines or nets, or fish longer. Pressure moves to whatever is not limited.
- **Closed seasons:** they can protect breeding fish, but boats may fish much harder on open days.
- **Quotas set too high:** a rule that is obeyed can still deplete the stock.
- **Weak monitoring:** an unchecked limit leaves each owner's comparison nearly unchanged.

### Contrasting Cases

| Case | Hard to stop users? | Does one's take leave less? | Common resource? | What to look at |
| --- | --- | --- | --- | --- |
| Farms pumping from one underground water source | Often, yes | Yes | **Yes** | Pumping limits or charges per unit |
| A free city road at rush hour | Yes | Yes, road space and travel time | **Yes** | A charge for peak-hour use |
| A family's privately owned fishpond | No, outsiders can be kept out | Yes | **No** | The owner bears the future loss |
| Downloading a public-domain book | Yes | No | **No** | Nothing gets used up |

**A real warning.** Canada halted northern cod fishing off Newfoundland in 1992 after the stock collapsed. Catch limits had existed, but they were set too high, partly on overly hopeful stock estimates. Having a quota is not the same as having a quota that protects the stock.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain why the 8th boat goes out even though it lowers the bay's total catch.

> [!check]- Answer & Why  
> Its owner receives all 60 of its catch and pays 50, so going pays. It also lowers 7 other boats by 20 each, a loss of 140 that the owner does not bear. The boat therefore adds $60 - 140 = -80$ to total catch. A good answer names both the **private comparison** and the **harm left out**.

> [!question] 2. Discrimination  
> Which is a common resource?  
> (a) A village pasture any household may graze  
> (b) A rice field one family owns and farms  
> (c) An online video that any number can watch without slowing it for others  
> (d) Bread on sale in a shop

> [!check]- Answer & Why  
> **(a).** Households are hard to keep out, and grass eaten by one animal is gone for the rest. In (b) and (d), others can be stopped from taking. In (c), one viewing leaves no less for the next.

> [!question] 3. Novel transfer: a pricing policy  
> To help fishers, the government pays $40 of each boat's $50 daily cost, with open access. Using the table pattern, find the new fleet size, the fishers' total gain, and the public spending. Did the policy help?

> [!check]- Answer & Why  
> Owners now face a cost of 10. Catch per boat falls by 20 with each boat, so the 10th catches 20 and goes, while the 11th would catch 0 and stays.
>
> - Fishers gain $10 \times (20 - 10) = 100$, only 20 more than before.
> - The public spends $10 \times 40 = 400$.
> - Counting the true cost, the bay yields $200 - 500 = -300$, compared with $+80$ before.
>
> **Why:** the cheaper trip draws more boats, which competes away most of the help and depletes the stock further. The first-order effect is lower costs. The second-order effect is more fishing.

> [!question] 4. Spiral link  
> For the 6th boat, find the private gain, the external cost, and the social gain. Then say how this differs from the generator next door.

> [!check]- Answer & Why  
> Private gain: $100 - 50 = +50$. External cost: $5 \times 20 = 100$. Social gain: $50 - 100 = -50$. The owner goes because, at the margin, only the private figure is compared.  
> **Difference:** the generator's harm runs from one user to a bystander. In the bay, every user imposes harm on every other user and receives it too, through the shared stock.

### Retention Anchors

**Primitives**

- **Common resource:** hard to keep people out, and what one takes is gone for others.
- **Tragedy of the commons:** overuse because users count their own gain but not the harm to others.
- **Access rules and quotas:** limits on who, when, how, or how much.

**Causal edges**

- Own catch covers own cost → one more boat → smaller stock → lower catch for all.
- Cheaper trips or poorer outside jobs → more boats → more depletion.
- A shared total limit alone → protects the stock but can still waste the gain on extra boats.
- Enforced individual shares that can be traded → no race, and fewer boats can do the fishing.

**Refuted**

- "People naturally conserve what they depend on." Restraint alone mostly benefits other users.
- "Any limit solves it." The level, the thing limited, and enforcement all matter.
- "Shared resources are always ruined." Well-designed, monitored rules can sustain them.

**Next:** this unit showed people taking too much of something shared. The next looks at shared benefits that tend to get too little support.
