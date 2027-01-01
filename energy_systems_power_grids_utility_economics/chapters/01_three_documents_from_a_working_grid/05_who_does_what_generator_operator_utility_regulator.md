## Who Does What: Generator, Operator, Utility, Regulator

### Advance Organizer

You have read three documents from a working grid. Each one shows *what happened* or *what was asked*. This unit adds *who could act*.

| Earlier document | One-line refresher | Question added now |
| --- | --- | --- |
| ch01.it02, the 14 August 2003 blackout | A trigger and several contributing conditions led to a cascade of protective disconnections. | Who could have stopped each step? |
| ch01.it03, the duck-curve chart | Midday solar pushes net load (demand minus solar and wind) very low, some solar is curtailed, then an evening ramp follows. | Who orders the curtailment? |
| ch01.it04, the rate-case filing | A utility asks a commission to approve revenue, which changes customer bills. | Who pays whom? |

> [!question] Entry Prediction  
> At noon, a solar farm is told to reduce its output. Predict two things. Who gives that instruction? Does the one giving it own the solar farm?

> [!check]- Answer & Why  
> Usually the **system operator** gives it: the organization that watches the grid and keeps supply matched to load moment by moment. It does **not need to own** the farm to direct it. An air traffic controller directs planes without owning them. The right to give instructions comes from grid rules and agreements, not from ownership.

---

### Chunked Structure & Dual Coding

#### 1. Start concrete: one kettle, four actors

You switch on a kettle. A plant somewhere must supply that extra power right then. The wires themselves are not a tank of stored electricity: what flows in must match what flows out. Saving some for later takes separate equipment, such as a battery.

Four actors make this work.

| Actor | Main job | Typically owns | Money |
| --- | --- | --- | --- |
| **Generator** | Produces power and keeps its plants working | Power plants, solar farms, wind farms | Is paid for what it supplies |
| **System operator** | Watches the grid, tells plants to raise or lower output, directs switching | Control room and computers. An independent operator owns no plants | Is funded by charges that end up in bills |
| **Utility** | Serves customers in its service area (the territory it covers) | Local distribution wires, sometimes much more | Collects customer bills |
| **Regulator** | Approves rates and sets or enforces rules | No grid equipment | Decides what may be charged |

Two notes on the table:

- **Transmission** lines (the long high-voltage routes) belong to a utility or a separate transmission company. Whoever owns a line must maintain it.
- Some utilities are owned by a city or by their members. A city council or elected board may then set rates instead of a commission.

#### 2. Represent it: power, money, instructions

This map shows one common arrangement, in which separate companies hold the jobs. Thin arrows are **power**, thick arrows are **money**, and dotted arrows are **instructions or approvals**.

```mermaid
flowchart LR
    G["Generator<br/>owns plants"] -->|power| T["Transmission owner<br/>long lines"]
    T -->|power| U["Utility<br/>local wires and billing"]
    U -->|power| C["Customers<br/>load"]
    C ==>|pays bill| U
    U ==>|pays for energy| G
    U ==>|pays line charges| T
    O["System operator"] -.->|raise or lower output| G
    O -.->|directs switching| T
    R["Regulator"] -.->|approves rates| U
```

The utility may pay a generator directly under a contract, or through a **wholesale market** (bulk buying and selling before power reaches homes). The operator often does that market's bookkeeping. Money can pass through its accounts without the operator becoming the owner of any plant.

**A trap when comparing proposals.** You may see a plant's "levelized cost" (LCOE), which is roughly its lifetime cost per unit of energy produced. It mostly describes the **generator box**. It does not by itself tell you the full cost of the lines, the balancing, or the backup that the rest of the system may need.

#### 3. Two ways to arrange the sector

| Feature | **Vertically integrated** | **Restructured** |
| --- | --- | --- |
| Who owns plants and wires? | One utility owns plants, transmission and distribution in its area | Plant ownership is largely separated from wires |
| Who operates the grid? | The utility's own control room | Often an independent operator, called an ISO or RTO |
| How is generation paid for? | Mainly through regulated customer rates | Through contracts and wholesale market prices |
| What does the regulator approve? | Rates covering plants and wires | Mainly wires rates and market rules |

"Vertically" refers to the chain from plant to socket. These are two ends of a range, and many places mix them. Some also add a separate **retailer** that sells you power while the utility delivers it.

#### 4. Abstract it: division of accountability

**Division of accountability** means that different actors answer for different decisions. To assign an event, ask who had all three:

1. **Authority:** the right or duty to act.
2. **Information:** a way to know action was needed.
3. **Time:** enough of it before the consequence arrived.

A short memory aid for authority is **owns, orders, approves**. More than one actor can hold a share, just as an event can have a trigger and several contributing conditions.

#### Worked Example 1: one blackout event, step by step

**Event:** At 15:05 Eastern Daylight Time, FirstEnergy's Harding–Chamberlin line in Ohio touched a tree and was disconnected.

| Step | Reasoning | Why this step matters |
| --- | --- | --- |
| Separate the parts | Tree growth came first. Automatic disconnection came second. | One timeline line can hide two different responsibilities. |
| Who owns? | FirstEnergy owned the line, so trimming was its job. It had years of chances. | Maintenance follows ownership. |
| Who orders? | FirstEnergy's own control room had to notice the loss and respond. Its alarm software had stopped working at about 14:14. | An operator cannot act well without information. |
| Who else watches? | A wider-area overseer, MISO, also had monitoring problems that afternoon. | Accountability can be layered. |

**Assignment:** the untrimmed tree goes to FirstEnergy as line owner. The missed response goes mainly to FirstEnergy as operator, with a share to MISO. The automatic disconnection is equipment doing its protective job.

Notice that FirstEnergy held **several jobs at once**. Separate jobs do not always mean separate companies.

#### Worked Example 2: the rest of the story

| Event or condition | Who could have acted | Why |
| --- | --- | --- |
| A FirstEnergy plant unit (Eastlake 5) shut down at 13:31 | Generator | Its plant. This alone did not cause the blackout. |
| Window before 16:05 | Operators | Deliberately disconnecting some customers (**load shedding**) could have prevented the wider cascade. |
| Fast cascade after about 16:06 | Little room for any person | Events outran human reaction. Earlier action and equipment settings mattered. |
| Reliability rules were voluntary in 2003 | Lawmakers and regulators | A 2005 US law led to enforceable rules from 2007. |

#### Worked Example 3: noon curtailment and who pays

**Setting (illustrative, restructured region):** solar is plentiful, load is modest, and some other plants stay on at low output to be ready for the evening ramp.

1. **Operator** sees supply about to exceed load and orders a solar farm to cut back. *Why:* it must balance now.
2. **Generator** (the farm's owner) complies. *Why:* grid rules and its agreements require it.
3. **Money:** whether the owner is paid for the lost output depends on its contract and market rules. *Why:* an instruction to stop is not automatically a promise to pay.
4. **Longer term:** a developer or utility could propose batteries or new lines, and a regulator may have to approve the cost. *Why:* the operator can act in minutes, but building takes years (delay).

#### Your turn: a faded rate-case example

> [!question] Complete the assignment  
> *Illustrative figures.* A utility's local lines are overloaded. It can spend $200 million on a large upgrade or $120 million on a smaller one that also solves the problem. The allowed return is 8% per year on money invested. Ignore repayment of the investment, taxes and running costs.
>
> 1. Given: the utility **proposes** the project.
> 2. Fill in: who **approves** the charge?
> 3. Fill in: who **pays whom**?
> 4. Calculate the yearly return for each option. Which earns the utility more?

> [!check]- Answer & Why  
> 2. The **regulator**, in a rate case. The utility can request revenue but cannot grant it to itself.  
> 3. **Customers pay the utility** through approved rates. The utility pays its builders and suppliers, and whoever provided the money earns the return.  
> 4. Large: $200 \times 0.08 = 16$, so $16 million per year. Small: $120 \times 0.08 = 9.6$, so $9.6 million per year. The **costlier** option earns $6.4 million more each year.
>
> **Why it matters:** this kind of regulation does not automatically reward spending capital efficiently. The pull toward bigger spending is strongest when the allowed return exceeds what the money costs the utility. The regulator can counter it by questioning or refusing unreasonable spending.

---

### Discriminative Contrast

| Confusable pair | First | Second | Test to tell them apart |
| --- | --- | --- | --- |
| **Operator vs generator** | Gives instructions across the grid | Owns and runs particular plants | "Who maintains the plant?" |
| **Operator vs utility** | Balances and directs a wide system | Serves and bills local customers | "Who sends the bill?" |
| **Operator vs regulator** | Acts in seconds to hours | Decides over months to years | "Is this a live instruction or an approval?" |
| **Job vs company** | A task, such as operating | A firm that may hold several tasks | "Which hat was it wearing for this event?" |

**Misconception: "One company owns and runs the whole grid everywhere."**  
Some areas do have one utility doing nearly everything locally. Other areas split the jobs among many firms. Even integrated utilities are usually linked to neighbors they do not control. The 2003 story involved several companies and overseers.

**Misconception: "The system operator owns the plants it directs."**  
Directing and owning are different rights. An independent operator owns no plants. In an integrated utility, one company does both, but they remain two jobs. The air traffic controller comparison helps with this point only: unlike a controller, a grid operator must keep total supply matched to total load and may also run a market.

---

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Unseen post-mortem  
> An old transformer (equipment that changes voltage between parts of the grid) failed. The utility had asked to replace it last year, and the commission refused the cost. On the day, an independent operator received an overload warning 30 minutes before the failure and did nothing, although shifting load was possible. Assign the shares.

> [!check]- Answer & Why
>
> - **Utility (owner):** responsible for the transformer's condition. A refusal to approve cost recovery does not by itself remove the duty to run safe equipment, so ask what else it did, such as inspecting it or limiting its load.
> - **Regulator:** holds a share for the refusal, depending on what evidence it was shown.
> - **Operator:** had authority, information and time on the day, so it answers for the missed response. It does not answer for the transformer's age.

> [!question] 2. Unseen generation proposal  
> In a restructured region, a developer says: "Our new wind farm is the cheapest per unit of energy, so it will lower everyone's bills." Name two actors besides the developer who have a say, and one thing the claim leaves out.

> [!check]- Answer & Why
>
> - **System operator:** may need to study the connection and may later order curtailment.
> - **Transmission owner or utility:** may need to build or upgrade lines.
> - **Regulator:** may have to approve those costs.
>
> Any two count. The claim leaves out line, balancing and backup costs, and possibly unsold output. It might still lower bills, but the price per unit alone cannot show that.

> [!question] 3. Storage claim  
> "Our region stores its spare electricity in the power lines, and the operator releases it in the evening." What is wrong, and who would have to act to make evening use of noon surplus possible?

> [!check]- Answer & Why  
> Lines **move** power; they are not a stock that can be filled like a fuel tank. Storage needs separate equipment. Someone must propose, pay for and own it (a developer or utility), the regulator may need to approve costs or rules, and whoever controls it must decide when to charge and release, following the operator's requirements.

> [!question] 4. Who pays whom?  
> A household lives in a vertically integrated utility's area. The utility builds its own new plant. Trace the money, and state how this differs in a restructured region.

> [!check]- Answer & Why  
> **Integrated:** the household pays the utility at approved rates. Those rates can cover the plant's running costs, repayment of the investment and a return. **Restructured:** the plant is typically paid through contracts or wholesale prices. The household still usually pays a utility or retailer, not the plant. That shifts more of the risk of a poor plant investment onto its owner, although contracts can pass some of it back to customers.

---

### Retention Anchors

- **Owns, orders, approves:** generator or line owner, operator, regulator.
- **Utility:** serves and bills customers, and may also own and operate.
- **Operator ≠ owner:** directing a plant does not mean owning it.
- **Job ≠ company:** one firm can wear several hats.
- **Integrated vs restructured:** jobs bundled vs jobs split, with many mixes between.
- **Accountability test:** authority, information, time.
- **Money:** customers pay the utility or retailer; generators are paid for supply; the regulator approves regulated charges.
- **Return on investment:** can reward building more, not building cheaper.
- **Wires ≠ tank:** storage is separate equipment with its own owner and cost.
