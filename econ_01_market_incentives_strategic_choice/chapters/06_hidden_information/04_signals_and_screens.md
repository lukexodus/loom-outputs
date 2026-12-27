## Signals and Screens

### Advance Organizer

In **The Used Motorbike Nobody Trusts**, sellers knew each bike's condition and buyers did not. Buyers offered an average price, owners of good bikes refused it, and the market could unravel. That gap in knowledge is **asymmetric information**.

This unit asks: **can anything someone *does* reveal what they know?** We call the hidden fact a person's **type**, such as owning a sound bike or a faulty one, or being a careful or a risky rider.

| Who moves to reveal the type? | Tool | Example |
| --- | --- | --- |
| The side that **knows** | **Signal** | A seller offers a repair warranty |
| The side that **doesn't know** | **Screen** | An insurer offers a choice of plans |

> [!question] Entry Prediction  
> Buyers will pay $1,000 for a bike they believe is sound and $600 for one they believe is faulty.
>
> - **Seller A** writes: "Excellent condition, I promise!"
> - **Seller B** offers to pay all repairs for 6 months. The average repair bill for this promise is $50 on a sound bike and $300 on a faulty one.
>
> Suppose buyers trust each of these and pay $1,000. Would the owner of a **faulty** bike copy A? Would they copy B? Write down both answers.

> [!check]- Answer & Why  
> **They would copy both.** Copying A costs $0 and gains $400. Copying B costs $300 on average and still gains $400, leaving them $100 ahead.
>
> B's warranty *is* cheaper for sound bikes, but not by enough to keep faulty ones out. Once both kinds offer it, seeing it tells the buyer nothing.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete market

|  | Sound bike | Faulty bike |
| --- | --- | --- |
| Buyer's willingness to pay | $1,000 | $600 |
| Seller's willingness to accept | $850 | $400 |

Half the bikes are sound. A buyer who can't tell them apart pays at most the chance-weighted average:

$$
0.5 \times 1000 + 0.5 \times 600 = 800
$$

Sound-bike owners want $850, so they leave. Only faulty bikes remain, and the price falls toward $600. Trades that would have benefited both sides never happen.

#### Step 2: Worked example, a 12-month warranty

Now a seller can promise to pay repairs for 12 months. The average bill is $100 on a sound bike and $450 on a faulty one.

To isolate the sellers' choice, we hold the two prices fixed: $1,000 with a warranty and $600 without. Assume these already include what the cover is worth to buyers.

**1. Find the reward for sending the signal.**

$$
R = 1000 - 600 = 400
$$

*Why:* a seller compares what the warranty *adds* to the price with what it costs them.

**2. Ask whether the faulty-bike owner would copy.**  
With warranty: $1000 - 450 = 550$. Without: $600$. They **don't** offer it.

*Why:* this is the key test. A signal that the wrong type wants to copy reveals nothing.

**3. Ask whether the sound-bike owner would send it.**  
With warranty: $1000 - 100 = 900$. Without: $600$. They **do** offer it, and 900 beats their $850 minimum, so they sell.

*Why:* a signal nobody is willing to send also reveals nothing.

**4. Check that the buyers' beliefs come true.**  
Warranted bikes are all sound and unwarranted bikes are all faulty. Buyers have no reason to change their minds.

**Result:** both kinds of bike sell. The faulty-bike owner gets $600, above their $400 minimum.

#### Step 3: The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 290" role="img" aria-label="Three warranty lengths compared with a 400 dollar reward. Only the 12-month warranty has the sound-bike cost below the reward and the faulty-bike cost above it.">  
 <title>Warranty cost versus reward (svg_diagram)</title>  
 <rect width="760" height="290" fill="`#ffffff`" />  
 <text x="20" y="24" font-size="15" font-weight="bold" fill="`#111111`">Warranty cost versus reward (svg_diagram)</text>  
 <line x1="430" y1="45" x2="430" y2="245" stroke="`#c0392b`" stroke-width="3" stroke-dasharray="7 5" />  
 <text x="430" y="265" font-size="13" text-anchor="middle" fill="`#c0392b`">Reward = $400</text>  
 <text x="20" y="80" font-size="13" fill="`#111111`">6 months</text>  
 <line x1="185" y1="75" x2="360" y2="75" stroke="`#777777`" stroke-width="2" />  
 <circle cx="185" cy="75" r="7" fill="`#1f6fb2`" />  
 <rect x="353" y="68" width="14" height="14" fill="`#ffffff`" stroke="`#d35400`" stroke-width="3" />  
 <text x="185" y="99" font-size="12" text-anchor="middle" fill="`#111111`">$50</text>  
 <text x="360" y="99" font-size="12" text-anchor="middle" fill="`#111111`">$300</text>  
 <text x="560" y="80" font-size="13" fill="`#111111`">Both send: pooling</text>  
 <text x="20" y="145" font-size="13" font-weight="bold" fill="`#111111`">12 months</text>  
 <line x1="220" y1="140" x2="465" y2="140" stroke="`#777777`" stroke-width="2" />  
 <circle cx="220" cy="140" r="7" fill="`#1f6fb2`" />  
 <rect x="458" y="133" width="14" height="14" fill="`#ffffff`" stroke="`#d35400`" stroke-width="3" />  
 <text x="220" y="164" font-size="12" text-anchor="middle" fill="`#111111`">$100</text>  
 <text x="465" y="164" font-size="12" text-anchor="middle" fill="`#111111`">$450</text>  
 <text x="560" y="145" font-size="13" font-weight="bold" fill="`#111111`">One sends: separating</text>  
 <text x="20" y="210" font-size="13" fill="`#111111`">24 months</text>  
 <line x1="465" y1="205" x2="710" y2="205" stroke="`#777777`" stroke-width="2" />  
 <circle cx="465" cy="205" r="7" fill="`#1f6fb2`" />  
 <rect x="703" y="198" width="14" height="14" fill="`#ffffff`" stroke="`#d35400`" stroke-width="3" />  
 <text x="465" y="229" font-size="12" text-anchor="middle" fill="`#111111`">$450</text>  
 <text x="710" y="229" font-size="12" text-anchor="middle" fill="`#111111`">$800</text>  
 <text x="560" y="182" font-size="13" fill="`#111111`">Neither sends: pooling</text>  
 <circle cx="28" cy="265" r="7" fill="`#1f6fb2`" />  
 <text x="42" y="270" font-size="12" fill="`#111111`">Sound-bike cost</text>  
 <rect x="161" y="258" width="14" height="14" fill="`#ffffff`" stroke="`#d35400`" stroke-width="3" />  
 <text x="182" y="270" font-size="12" fill="`#111111`">Faulty-bike cost</text>  
</svg>

#### Step 4: The abstract rule

A **costly signal** is a visible action whose cost depends on the sender's hidden type.

- A **separating** outcome means different types choose differently, so the choice reveals the type.
- A **pooling** outcome means all types choose the same thing (including nothing), so the choice reveals nothing.

When both types earn the same reward $R$, a signal separates them if:

$$
c_{\text{good}} < R < c_{\text{bad}}
$$

Being cheaper for the good type is **necessary but not sufficient**. The reward must fall *between* the two costs. The good type must also still prefer trading to walking away.

---

### First-Principles Mechanism & Misconceptions

#### Why cost does the work

A buyer cannot see inside the seller's head, but can reason: "Only someone expecting small repair bills would make this promise." The warranty informs because lying with it loses money.

```mermaid
flowchart TD
    A[Visible action or menu option] --> B{Would the bad type gain by copying?}
    B -- Yes --> P[Pooling: action reveals nothing]
    B -- No --> C{Would the good type gain by choosing it?}
    C -- No --> Q[Pooling: nobody uses it]
    C -- Yes --> S[Separating: choice reveals type]
    P --> U[Adverse selection can return]
    Q --> U
```

#### Misconception: "Any claim of quality tells buyers something"

> [!question] Predict  
> Every listing now says "Runs perfectly. 100% honest seller." Should a buyer raise their offer, even slightly?

> [!check]- Answer & Why  
> **Refute:** No. The sentence costs the same, nothing, for sound and faulty bikes, so both post it. A bike with the claim is no more likely to be sound than any bike.
>
> **Repair:** don't ask "Does this *sound* reassuring?" Ask "**What would it cost a bad type to say or do this, compared with what they gain?**"

A second trap is "expensive means believable." A $150 "Trusted Seller" badge sold to anyone costs both types the same. If it raises the price by $400, both buy it. If it raises the price by $100, neither does. With equal costs and equal rewards, both types face the same choice.

#### Boundary conditions

- **The promise must be enforceable.** A warranty from a seller who will vanish tomorrow costs nothing to offer.
- **The reward can change.** If the price gap rose to $500, the faulty-bike owner would copy the 12-month warranty, because $500 exceeds $450.
- **Fixing one problem can open another.** A covered buyer may ride carelessly. That is **moral hazard**, a hidden action taken after the deal, so warranties often exclude misuse.
- **Signal costs differ in kind.** A repair payment moves money from seller to buyer (a transfer). Effort spent only to prove something, with no other use, is value destroyed.

---

### Screening: When the Uninformed Side Moves

In **Same Product, Different Prices**, a seller offered a **self-selection menu** so buyers would reveal how much they were willing to pay. A **screening menu** uses the same move to reveal a hidden type. Here the type also changes *what it costs to serve the customer*.

#### Worked example: insurance for delivery riders

A rider may face a $1,000 repair loss. A risky rider has a 0.4 chance of it and a careful rider 0.1. A single insurer cannot tell them apart.

One full-cover plan priced for an even mix would need about $250. Careful riders value full cover at only $150, so they leave. The premium must then rise to at least $400: a **premium spiral**.

So the insurer offers two plans:

|  | Full cover ($420) | Small cover ($25) |
| --- | --- | --- |
| Pays out after a loss | $1,000 | $200 |
| Risky rider values it at | $500 | $100 |
| **Risky rider's surplus** | **$80** ✔ | $75 |
| Careful rider values it at | $150 | $30 |
| **Careful rider's surplus** | −$270 | **$5** ✔ |
| Insurer's average profit from the chooser | $420 - 400 = 20$ | $25 - 20 = 5$ |

Surplus here is willingness to pay minus premium. Each rider picks the larger one.

1. **Risky riders take full cover**, because $80 beats $75.
2. **Careful riders take small cover**, because $5 beats a loss.
3. **The choice reveals the type**, so the menu separates.

**The hidden price of sorting:** full cover is worth $150 to a careful rider and costs $100 on average to provide, a $50 gain from trade. Small cover creates only $30 - 20 = 10$. The other $40 is lost. The careful rider gets a weaker product so that the risky rider won't want it.

> [!question] Faded example: you finish it  
> To attract customers, the insurer cuts the small plan to $10.
>
> 1. What is each rider's surplus from the small plan?
> 2. Which plan does each choose?
> 3. Is the outcome separating or pooling, and what happens to profit?

> [!check]- Answer & Why
>
> 1. Risky: $100 - 10 = 90$. Careful: $30 - 10 = 20$.
> 2. Both choose small cover, since the risky rider's $90 now beats $80 from full cover.
> 3. **Pooling.** The insurer loses $80 - 10 = 70$ per risky rider and $20 - 10 = 10$ per careful rider.
>
> The bargain plan became attractive to the type it was meant to repel. Here the price must be above $20 to keep risky riders out and no more than $30 to keep careful riders in.

---

### Contrasting Cases

| Case | Who moves | What differs by type | Outcome |
| --- | --- | --- | --- |
| 12-month warranty | Seller (knows) | Expected repair bill | Separates |
| Hard training course | Job applicant (knows) | Time and effort to pass | Can separate |
| Insurance menu | Insurer (doesn't know) | Value of extra cover | Separates |
| "I'm a hard worker" | Job applicant | Nothing | **Non-example:** pools |
| Open-to-all paid badge | Seller | Nothing, with equal rewards | **Non-example:** pools |

**The course in numbers:** passing raises total pay by $3,000. It costs a quick learner $1,000 in time and effort and a struggling learner $5,000. Since $1000 < 3000 < 5000$, only quick learners take it.

This works *even if the course teaches nothing useful for the job*. Then it sorts people without making them more productive. Real education can both build skills and signal, and how much it does of each is debated.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can a warranty reveal quality when a promise in words cannot? State the full condition for separation.

> [!check]- Answer & Why  
> A warranty costs more to offer on a faulty bike, while empty words cost nothing on any bike. Separation needs $c_{\text{good}} < R < c_{\text{bad}}$, with the good type still willing to trade. A cost difference alone is not enough if both costs lie below, or both above, the reward.

> [!question] 2. Discrimination  
> Being believed sound raises a price by $400. Which of these separate?
>
> - (a) A free message saying "battery like new"
> - (b) A money-back promise costing $40 on average for sound items and $520 for faulty ones
> - (c) A $150 listing fee that every seller can pay
> - (d) A one-year guarantee from a seller leaving the country tomorrow

> [!check]- Answer & Why  
> **Only (b)**, because $40 < 400 < 520$.
>
> - (a) is free for both types.
> - (c) costs money but the same for both, and both gain by paying.
> - (d) looks like (b), but a promise that will never be honored costs nothing to make.

> [!question] 3. Novel transfer: platform labor  
> A delivery platform offers riders a choice:
>
> - **A:** $500 a month, flat
> - **B:** $450 plus $150 if there are no late deliveries
>
> Reliable riders earn the bonus with chance 0.8 and unreliable riders with chance 0.2. Each picks the higher average pay.
>
> (i) Does the menu separate them?  
> (ii) The platform changes routing so lateness depends only on traffic, giving everyone a 0.5 chance. What happens?

> [!check]- Answer & Why  
> (i) **Yes.** B averages $450 + 0.8 \times 150 = 570$ for reliable riders, who choose it. It averages $450 + 0.2 \times 150 = 480$ for unreliable riders, who choose A.
>
> (ii) B now averages $525 for everyone, so **all choose B: pooling**. The bonus no longer depends on the hidden type, so choosing it reveals nothing.
>
> A second-order effect to watch: an on-time bonus can also encourage unsafe riding, especially when riders can speed to protect it.

> [!question] 4. Novel transfer: regulation  
> A law forces **every** bike seller to give the 12-month warranty (cost $100 sound, $450 faulty). Buyers pay $900 for a warranted bike that could equally be either type. Sellers' minimums are still $850 and $400. What happens?

> [!check]- Answer & Why  
> The warranty stops being a signal, because no one can choose whether to offer it.
>
> Sound-bike owners net $900 - 100 = 800 < 850$ and **leave**. Faulty-bike owners net $900 - 450 = 450 > 400$ and stay. Buyers who notice will lower their offers.
>
> The rule gives buyers repair cover but removes their way of telling bikes apart. **Adverse selection** returns, and competition among sellers does not repair it by itself.

> [!question] 5. Spiral link  
> A student discount and the rider insurance plans both let customers sort themselves. What is the main difference in what gets revealed, and why does it matter to the seller?

> [!check]- Answer & Why  
> A student discount sorts mainly by **price sensitivity or willingness to pay**. The cost of serving a student is usually about the same as for anyone else.
>
> The insurance menu sorts by **risk**, which changes the insurer's cost. A wrong choice by a risky rider doesn't just lose some markup. It can turn a sale into a loss, as in the Used Motorbike unit's adverse selection.

---

### Retention Anchors

**Primitives**

- **Costly signal:** the informed side acts, and the cost depends on its type.
- **Screening menu:** the uninformed side designs options so types choose differently.
- **Separating / pooling:** choices reveal type / choices reveal nothing.

**Causal edges**

- Bad type gains by copying → pooling → adverse selection can return.
- Reward between the two costs → separating → good-type trades can resume.
- Screening works by making one option unattractive to one type → the other type may get a worse product.
- Changing prices or rules → changes who wants to copy → can destroy separation.

**Refuted**

- ✘ "Any quality claim informs." A claim that is free to fake does not.
- ✘ "If it's expensive, it's credible." The cost or reward must differ by type.
- ✘ "Cheaper for good types is enough." The reward must deter bad types and still attract good ones.
- ✘ "Competition will sort out hidden information." It can unravel unless some workable remedy reveals or offsets what is hidden.

**One test to carry forward:** *Who knows, who moves, what does copying cost, and what does copying gain?*
