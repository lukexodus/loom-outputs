## The Fully Covered Rental Car: When Protection Changes Behavior

[Inference] **This label covers the whole unit.** The companies, clauses and numbers are invented for teaching, and statements about how people or courts would act are reasoned predictions, not verified findings. The arithmetic follows from the stated assumptions.

### Advance Organizer

**Where this fits.** In this chapter, contracts are machines that decide who carries a risk. You have seen clauses move a loss from one side to the other. This unit adds a complication: **moving the risk can change the risk itself.**

**The problem it solves.** A clause can look generous and clear on paper, yet lead to more damage and a higher price for everyone.

**What you need first** (one-line refreshers):

- **Incentives at the margin** (*Risk the Ticket or Pay the Garage*): a careful step is worth taking for you when it saves *you* more than it costs *you*.
- **Who bears the loss** (*The Borrowed Camera*): the cheapest risk avoider can prevent harm at least cost, while the best risk bearer can most easily absorb or spread it.
- **Contract clauses** (*Flooded Warehouse*): wording can shift a risk from one side to the other.
- **Expected loss:** the chance of a loss times its size, which you can picture as the average over 100 cases.

**One new everyday word.** In this unit, **cover** means a promise that someone else will pay for your loss, usually in return for a fee.

> [!question] Entry Prediction  
> A rental company sells "Full Cover: you pay nothing for damage, however caused."
>
> 1. Will a buyer park differently than a renter who pays for every scrape?
> 2. Which renters will be keenest to buy it?
> 3. The company is large and can absorb repairs easily. Is Full Cover therefore the best design?
>
> Write down three answers before opening the box.

> [!check]- Answer & Why
>
> 1. [Inference] Some buyers will park less carefully, because care still costs them something but no longer saves them money.
> 2. [Inference] Renters who expect to cause more damage will be keener, because the cover is worth more to them.
> 3. Not necessarily. Being able to *absorb* a loss is different from being able to *prevent* it.

---

### Intuition to Formalism (Concreteness Fading)

We need the parking choice **without** cover first, because you can only see what cover changes if you know what happens without it.

#### Scene 1: where to park (worked example)

A renter can park on the street for free or in a guarded lot for $20. A scrape costs $600 to repair. Assume at most one scrape per rental, and a renter who compares only average money costs.

| Parking | Scrapes per 100 rentals | Average repair cost per rental | Lot fee | Total |
| --- | --- | --- | --- | --- |
| Street | 10 | $0.10 \times 600 = 60$ | 0 | **$60** |
| Lot | 2 | $0.02 \times 600 = 12$ | 20 | **$32** |

**Step 1: Is care worth it at all?** The lot cuts average damage from $60 to $12, saving $48 for a $20 fee. Yes.

**Step 2: Renter pays all repairs.** The renter gets the whole $48 saving, so they use the lot.

**Step 3: Full Cover.** The renter's repair cost is $0 in both places. The lot now costs $20 and saves them nothing, so they use the street.

**Step 4: Count the damage to the pair.** Average total cost rises from $32 to $60. That $28 is not just moved from renter to company. It is **extra loss** that nobody needed to suffer.

The cover fee does not affect the parking choice. It is already paid and is the same wherever the renter parks.

**Name it.** **Moral hazard** is when protection from a loss weakens the protected person's reason to prevent it, so behavior changes *after* the deal. Despite the name, it is not an accusation of bad character.

#### Scene 2: keep a slice of the bill

Now change the clause: **"You pay the first $300 of any repair. We pay the rest."**

| Parking | Renter's average repair share | Lot fee | Renter's total |
| --- | --- | --- | --- |
| Street | $0.10 \times 300 = 30$ | 0 | $30 |
| Lot | $0.02 \times 300 = 6$ | 20 | **$26** |

The renter uses the lot again. They are still protected from half of a $600 bill.

**Name it.** A **shared stake** means the protected person still carries part of the loss. A **deductible** is one kind: you pay the first fixed slice of a loss, and the cover pays what is above it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" aria-label="With a 300 deductible, a 600 bill splits into 300 paid by the renter and 300 by the company, while a 200 bill is paid entirely by the renter.">  
<title>Deductible split (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="230" fill="`#ffffff`" />  
<text x="20" y="28" font-size="16" font-weight="bold" fill="`#111111`">Deductible of 300 dollars (svg_diagram)</text>  
<text x="20" y="87" font-size="14" fill="`#111111`">Bill of 600</text>  
<rect x="150" y="60" width="210" height="44" fill="`#f4a259`" />  
<rect x="360" y="60" width="210" height="44" fill="`#8ecae6`" />  
<text x="255" y="87" font-size="14" text-anchor="middle" fill="`#111111`">Renter: 300</text>  
<text x="465" y="87" font-size="14" text-anchor="middle" fill="`#111111`">Company: 300</text>  
<text x="20" y="157" font-size="14" fill="`#111111`">Bill of 200</text>  
<rect x="150" y="130" width="140" height="44" fill="`#f4a259`" />  
<text x="220" y="157" font-size="14" text-anchor="middle" fill="`#111111`">Renter: 200</text>  
<line x1="360" y1="48" x2="360" y2="188" stroke="`#111111`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="360" y="210" font-size="14" text-anchor="middle" fill="`#111111`">Company pays only past this line</text>  
</svg>

> [!question] Faded Example: find the smallest useful stake  
> A scooter renter can spend $10 of effort to lock the scooter in a rack. A damage bill is $400. Locking cuts damage from 15 in 100 rentals to 5 in 100.
>
> Given: the chance falls by $0.15 - 0.05 = 0.10$.
>
> Your turn: with deductible $D$, how large must $D$ be before locking is worth it to the renter? What happens at $D = 80$?

> [!check]- Answer & Why  
> The renter's saving from locking is $0.10 \times D$. It must exceed the $10 effort:
>
> $$
> 0.10D > 10 \quad\Rightarrow\quad D > 100
> $$
>
> At exactly $100 the renter is indifferent. At $80 the saving is only $8, so they skip the lock. A stake helps only if it is **large enough to change the choice**.
>
> Missed it? Go back to Scene 1, Step 2, and ask which savings land in the renter's own pocket.

#### Scene 3: who buys?

We need moral hazard secured first, because the next effect looks similar but has a different cause. To separate them, assume **nobody changes how they drive**.

There are 50 quiet-road renters and 50 narrow-street renters. Each knows which they are, but the company does not. Each will pay up to their own average loss plus $10 for peace of mind.

| Renter type | Damage chance | Average loss ($600 bill) | Most they will pay for Full Cover |
| --- | --- | --- | --- |
| Quiet-road | 5 in 100 | $30 | $40 |
| Narrow-street | 25 in 100 | $150 | $160 |

1. The company prices for the average of everyone: $(30 + 150) \div 2 = 90$.
2. At $90, quiet-road renters decline and narrow-street renters buy.
3. The buyers cost $150 each on average, so the company loses $60 per sale.
4. To break even, it raises the fee to $150. Only narrow-street renters remain.

Quiet-road renters would pay $40 for cover that costs $30 to provide. That $10 joint gain is lost for each of them.

**Name it.** **Adverse selection** is when the people most likely to suffer the loss are the ones most likely to take the cover, and the seller cannot tell them apart. It concerns **who joins**, not how they act afterward.

#### The invariant rule

```mermaid
flowchart TD
    A["Renters differ in risk, seller cannot see it"] --> B["Each decides whether to buy cover"]
    B --> C["ADVERSE SELECTION: riskier people join more readily"]
    C --> D["Contract is signed"]
    D --> E["MORAL HAZARD: buyer has less reason to take care"]
    C --> F["Average repair bills rise"]
    E --> F
    F --> G["Break-even cover fee rises"]
    G --> B
```

> **Protection changes two things: who comes in, and what they do once inside.**

> [!question] Checkpoint  
> In one sentence each, explain the difference between the two effects. Then classify this: a diner buys an all-you-can-eat pass and takes more food than they would if paying per plate.

> [!check]- Answer & Why  
> Adverse selection is about **which people** take the deal. Moral hazard is about **changed behavior** because of the deal.
>
> [Inference] The extra food is closest to moral hazard: the pass removes the cost of one more plate. If big eaters are also the keenest buyers, that second fact is adverse selection.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

**Moral hazard** needs all of these:

1. The protected person can affect the chance or size of the loss.
2. Care costs them money, time or effort.
3. The cover does not reward that care, often because the seller cannot see it.

**Adverse selection** needs all of these:

1. People differ in risk.
2. Buyers know more about their own risk than the seller does.
3. Buyers can choose whether to join, or how much cover to take.

**Boundaries.** People may stay careful under full cover to avoid injury or delay. Low-risk people may also stay in if they value peace of mind highly. In Scene 3, if that value were $70 instead of $10, quiet-road renters would pay up to $100 and buy at $90.

#### Misconception: "Put all the risk on the stronger party"

**Predict.** The company has many cars and can spread repair costs. The renter has one budget. So the company should carry everything.

**Refute.** The company may be the *best risk bearer*, but the renter is the one choosing where to park. In Scene 1, moving everything to the company raised average cost from $32 to $60. [Inference] A company that must cover its costs would likely pass this on in fees, including to careful renters.

**Repair.** Let the strong party carry **most of the large loss**, and leave the person who controls the risk **enough stake to make care worthwhile**. Full transfer can still be sensible when the protected person cannot affect the loss, such as a hidden factory fault in the engine.

#### A bigger stake is not always better

In Scene 1, care becomes worthwhile when $0.08D > 20$, so when $D > 250$. A $300 deductible and a $600 one produce the same parking choice. The larger one only puts more risk on the renter. [Inference] A very large stake may also tempt people to hide damage, so a stricter term can produce worse compliance.

#### Text on paper versus what can be checked

Suppose the clause says, "No cover if you park carelessly." The company usually did not see you park. A deductible needs only proof of a bill, so it shapes behavior without anyone watching.

#### A fixed stake does not fix everything

A deductible mainly targets moral hazard. It may not bring low-risk buyers back. For adverse selection, a seller can set fees using facts it can check, such as where the car will be driven. [Inference] Offering a choice of high and low deductibles can sometimes lead buyers to sort themselves by risk, but this is not guaranteed.

> [!question] Checkpoint: read the clause  
> "You pay the first $300 of damage." The renter scrapes the car badly on day 1 of a week-long rental. Find two readings and say what each does to care on day 2.

> [!check]- Answer & Why
>
> - **Per rental:** the renter has used up the $300. Further damage costs them nothing, so moral hazard returns.
> - **Per incident:** each new event costs up to $300, so the reason for care remains.
>
> [Inference] If other evidence does not settle the meaning, a court reading against the drafter might choose "per rental." A clearer patch is "for each separate incident." That patch opens a new dispute: are two scrapes in one parking attempt one incident or two?

---

### Contrasting Cases

| Case | Can buyers choose to join? | Can they affect the loss? | What to expect [Inference] |
| --- | --- | --- | --- |
| Optional phone plan with free screen repair | Yes | Yes | **Both:** clumsy users join, and some stop using a protective case |
| Optional one-time cover for a medical test already suspected to be needed, with the suspicion hidden from the seller | Yes | Assume no | **Adverse selection** |
| Damage cover given automatically to every delivery rider | No | Yes | **Moral hazard** |
| **Non-example:** engine-fault cover included for every renter | No | No | **Neither:** money moves, but who joins and how they act do not |

The non-example matters: **not every transfer of risk creates a problem.** Check the conditions before naming one.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why does Full Cover change parking, and why can it change the group of buyers even if no one's parking changes?

> [!check]- Answer & Why  
> Care still costs the renter something but no longer saves them repair money. Separately, the cover is worth more to people who expect more damage, so they are more willing to pay for it. The first is moral hazard; the second is adverse selection.

> [!question] 2. Discrimination  
> An optional appliance repair plan is bought mostly by people whose washers were already rattling. They use their washers exactly as before. Which effect is this? What one fact would add the other effect?

> [!check]- Answer & Why  
> It is adverse selection, because the difference in risk existed before the deal. Moral hazard would appear if, *because of the plan*, owners began overloading their washers.

> [!question] 3. Novel transfer: an agency rule  
> A city agency proposes: "Any homeowner may join the Flood Fund for one flat yearly fee. The Fund repays 100% of flood damage."
>
> Raising appliances off the floor costs an owner the equivalent of $50 a year. It cuts the yearly chance of a $2,000 loss from 8 in 100 to 3 in 100.
>
> Predict both effects, redesign the rule, find the smallest useful deductible, and name one enforcement weakness.

> [!check]- Answer & Why
>
> - **Care:** [Inference] members have less money reason to raise appliances.
> - **Joining:** [Inference] owners on low ground will be keener than owners uphill, pushing up the break-even fee.
> - **Stake:** the chance falls by 0.05, so $0.05D > 50$, giving $D > 1{,}000$.
> - **Joining fix:** base the fee on checkable facts such as ground height, or require all homes to join. Compulsory joining removes the choice, but if the fee stays flat, low-risk owners pay toward high-risk ones.
> - **Enforcement:** owners might claim old damage as flood damage or inflate bills, so the Fund needs a way to inspect.
>
> A $1,000 stake may be too heavy for some households. The design has to balance care against ability to bear the loss. A separate reward for proven raising of appliances is another option to weigh.

> [!question] 4. Spiral link  
> A rental firm replaces its deductible with: "No cover for careless parking." Evaluate it: who pays, how might it be sidestepped, and what happens in practice? Use *cheapest risk avoider* and *marginal comparison*.

> [!check]- Answer & Why
>
> - **Who pays:** on paper, a careless renter. The renter is often the cheapest avoider, so the aim makes sense.
> - **Sidestep:** the renter can report that the car was hit while properly parked. "Careless" also has a fuzzy boundary.
> - **In practice:** [Inference] if the firm can rarely show carelessness, it ends up paying most bills.
> - **Marginal comparison:** care is worth it to the renter only if the lot fee is less than the *actual* drop in their expected payment. Weak enforcement shrinks that drop.
>
> A deductible is a brighter line that applies to the bill itself. It can feel unfair to a careful renter whose car was hit, which is the price of not having to judge behavior.

**Ready to move on** if you can solve Question 3 and explain each step. If joining and behavior blur together, redo Scene 3. If the deductible calculation fails, redo Scene 1 and then Scene 2.

---

### Retention Anchors

**Primitives**

- **Moral hazard:** protection weakens the reason for care.
- **Adverse selection:** riskier people are keener to join, and the seller cannot sort them.
- **Deductible:** the protected person pays the first slice.

**Causal edges**

- Less personal stake → less money reason for care → possibly more loss.
- Hidden risk differences + free choice → riskier buyers → higher fee → low-risk buyers may leave.
- Stake above the tipping point → care pays again.

**Refuted**

- "The stronger party should always carry all risk." Check who can prevent the loss.
- "A stricter term always works better." Past a point it may add burden without adding care.
- "If the clause says it, behavior follows." Ask what can be checked.

**The question to take to any clause:** *Who does this let in, and what does it stop them from caring about?*
