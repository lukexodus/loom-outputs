## Make, Buy, or Ally

### Advance Organizer

**Where you are:** Chapter 5 of 9, unit 29 of 45. This unit closes the make-or-buy chapter.

**What you already have:**

- **Dreamliner:** Boeing handed partners far more design work and supplier management than it was used to, lost sight of the lower tiers, and suffered long delays.
- **Cost case:** Compare only the costs that change with the decision, then find the volume at which making and buying cost the same.
- **Lock-in:** Equipment or know-how tailored to one relationship makes switching costly and lets the other side demand better terms (holdup).

**The problem this unit solves:** A correct cost calculation can say "buy", and buying can still give away the part of the business that earns the money.

**Three new ideas:** core capability, value and capability moving to suppliers, and hybrid forms that sit between making and buying.

> [!question] Entry Prediction  
> In 1981 IBM, then the leading computer company, launched a personal computer (PC). To move fast, it bought the **processor** (the chip that does the calculating) from Intel. It licensed the **operating system** (the master software that lets programs run) from Microsoft, which stayed free to license it to other companies.
>
> Suppose PC sales boom. Who ends up earning the most attractive profits, and why? Commit to an answer before reading on.

> [!check]- Answer & Why  
> Intel and Microsoft captured much of it. Other firms could buy a compatible processor and operating system and assemble a rival PC. PC makers then competed with each other on price, while nearly every one of those machines needed the same two suppliers.
>
> If you predicted "IBM, because it was biggest", notice that size does not protect a seller whose product others can assemble from purchasable parts.

### Concrete-to-Abstract Model

#### The concrete case: the IBM PC

Buying worked at first. IBM reached the market in about a year, and its design became the common one. IBM also published technical details so that others could make add-on products.

One key piece that IBM wrote itself was the **BIOS**, a small built-in program that starts the machine and connects the software to the hardware. Other firms, with Compaq prominent among them, wrote compatible versions without copying IBM's code. They could then sell **clones**: machines that ran the same software as IBM's.

The balance then shifted:

- In 1986 Compaq sold a PC with Intel's new 386 processor before IBM did.
- IBM had originally wanted a second manufacturer able to supply the processor. With the 386, Intel kept production to itself.
- In 1987 IBM tried to regain control with a new PC design and a newer operating system. Most of the market stayed with the compatible design.
- IBM agreed in 2004 to sell its PC business to Lenovo.

Buying these parts was one major cause of this outcome, not the only one.

#### The structure

```mermaid
flowchart TD
    A["IBM buys the processor from Intel"] --> C["Rivals can obtain the same key pieces"]
    B["IBM licenses the operating system<br/>Microsoft may license it to others"] --> C
    C --> D["Compatible clones multiply"]
    D --> E["PC makers compete on price"]
    D --> F["Each new PC still needs<br/>the two key suppliers' technology"]
    F --> G["Profit and know-how build up<br/>at Intel and Microsoft"]
```

#### The abstract ideas

**Value moving to suppliers** means the profit shifts toward whoever controls a piece that the product cannot do without and that customers cannot easily get elsewhere.

**Capability moving to suppliers** means the know-how grows wherever the work is done. The firm doing the design learns from every version. The firm only buying it learns much less.

A **core capability** is something your firm does that passes most or all of these three tests:

| Test | Question to ask |
| --- | --- |
| Customer | Do buyers choose us because of it? |
| Control | Would whoever holds it gain power over our product or profit? |
| Recovery | If we stopped doing it, would getting it back be slow and hard? |

A core capability is not simply something expensive, difficult, or familiar.

#### Between make and buy: hybrid forms

| Hybrid | What it is | Main benefit | Main weakness |
| --- | --- | --- | --- |
| **Long-term agreement** | A multi-year contract covering volumes, prices, reserved capacity and rights to designs | Secures supply without owning a factory | A contract cannot foresee everything |
| **Partial in-house** | You make or design part and buy the rest | Keeps your skills alive and shows what the work should cost | You pay to run two arrangements |
| **Joint venture** | Two firms jointly own a new company and share its costs, control and profit | Combines skills neither has alone | Partners can disagree, or one can learn and leave |

One long-running joint venture is CFM International, through which GE and France's Safran (originally Snecma) have made jet engines together since the 1970s.

#### The invariant

**Cost tells you which option is cheaper for the period you calculated. The capability question tells you what you will still be able to do, and charge for, afterwards.** You need both.

```mermaid
flowchart TD
    Q1{"Is it a core capability?"}
    Q1 -- Yes --> Q2{"Can we do it well<br/>enough, soon enough?"}
    Q2 -- Yes --> M["Make"]
    Q2 -- No --> H1["Hybrid: partner,<br/>and secure the right to learn"]
    Q1 -- No --> Q3{"Is buying cheaper on<br/>total cost of ownership?"}
    Q3 -- No --> M2["Make"]
    Q3 -- Yes --> Q4{"Is holdup or supply<br/>risk serious?"}
    Q4 -- Yes --> H2["Hybrid: long-term agreement<br/>or partial in-house"]
    Q4 -- No --> B["Buy"]
```

This is a starting guide. A very large cost gap can force you to reconsider a "make" answer.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a scooter motor controller

An electric scooter company needs a new **motor controller**, the circuit board and software that decide how much power the motor gets. It expects to use 20,000 a year. All figures are illustrative.

**Step 1: Price making and buying on a yearly basis.**

| Cost line | Make | Buy complete |
| --- | --- | --- |
| Fixed cost that exists only if we choose this | $700,000 | $40,000 (onboarding, spread by year) |
| Production cost or supplier price per unit | $40 | $55 |
| Freight, duty, carrying and quality cost per unit | included above | $10 |
| **Total at 20,000 units** | **$1,500,000** | **$1,340,000** |

*Why:* The supplier's quote is $55, but the total cost of ownership is $67 per unit. Money already spent studying prototypes is sunk and stays out.

**Step 2: Find the break-even volume.**

$$
700{,}000 + 40V = 40{,}000 + 65V \quad\Rightarrow\quad V = 26{,}400
$$

*Why:* Below 26,400 units, buying is cheaper. At 20,000, cost alone says **buy**.

**Step 3: Split the component and test each part.**

Customers choose this brand for riding range and battery life, which depend heavily on the control software. The software passes the core tests. Assembling circuit boards does not.

*Why:* "The component" may contain both a core piece and an ordinary one. Deciding them together hides this.

**Step 4: Cost the hybrid.**

Write the software in-house ($200,000 a year) and buy the board for $50 under a long-term agreement, with the company owning the design.

$$
(50+10)\times 20{,}000 + 40{,}000 + 200{,}000 = 1{,}440{,}000
$$

*Why:* The hybrid costs $100,000 a year more than buying complete. That is the visible price of keeping the capability. Management should decide whether it is worth paying, not discover it later.

**Step 5: Recommend, and state what would reverse the call.**

**Recommendation:** hybrid. Reverse it if:

- **Controllers become standard** and riders cannot tell them apart. Then buy complete.
- **Volume stays above 23,000.** Full making then becomes cheaper than the hybrid, from $700{,}000 + 40V = 240{,}000 + 60V$, assuming fixed costs do not rise.
- **The company cannot hire the software skill in time.** Then consider a joint venture or a development agreement that includes learning and design rights.

#### Faded practice: a water-purifier cartridge

A purifier company needs a new filter cartridge and expects to use 100,000 a year.

- **Make:** $400,000 fixed cost a year, plus $5 per unit, for a total of $900,000.
- **Buy:** $20,000 yearly onboarding, plus $8 per unit including all extras, for a total of $820,000.
- The filter material recipe determines how well the purifier works. Households buy replacements repeatedly, and that is where most profit comes from.
- The supplier proposes to design the recipe, own it, and remain free to sell to others.

> [!question] Complete the decision
>
> 1. Find the break-even volume.
> 2. Run the core capability tests.
> 3. Recommend make, buy or a hybrid.
> 4. State one fact that would reverse your call.

> [!check]- Answer & Why
>
> 1. $400{,}000 + 5V = 20{,}000 + 8V$, so $V \approx 126{,}700$. At 100,000, buying is cheaper by $80,000.
> 2. The recipe passes on **customer** (performance) and **control** (repeat profit follows it). It likely passes on **recovery**, since restarting recipe development would take people and testing.
> 3. Do not accept the supplier's proposal as written. A sound hybrid is to own and develop the recipe in-house and buy manufacturing under a long-term agreement. Making is also defensible if the company judges $80,000 a year a fair price for control. Compare any hybrid's cost before committing.
> 4. Any one of these: filter materials become standard and interchangeable, so buying makes sense; volume stays above about 126,700, so making wins on cost too; or no manufacturer will respect your ownership of the recipe, so bring production inside.
>
> **Why:** The proposal repeats the IBM pattern. The supplier would hold the piece that earns repeat money and could sell it to your rivals.

#### Misconception repair: "The cost calculation settles it"

It cannot settle it alone. The scooter table has no line for "who gains power over our product" or "what will our engineers still know in five years". The calculation remains essential, because it tells you what keeping a capability costs.

#### Misconception repair: "We can rebuild it quickly if we need to"

A capability is trained people, practised routines, equipment and working relationships. When the work stops, these scatter. Rebuilding means hiring, buying equipment, requalifying and learning through repeated production, and those lead times stack.

- When carmakers ran short of chips in 2021, building their own chip factories was no quick fix, because such a factory takes years to bring into production.
- On the Dreamliner, Boeing took back some delegated work partly by buying a partner's South Carolina operation. Regaining control took money as well as time.

#### Three more traps

| Belief | Why it fails | Better move |
| --- | --- | --- |
| "The lowest unit price is the cheapest" | A $52 quote with $18 of extras costs $70. A $55 quote with $10 costs $65. | Compare total cost of ownership |
| "Two suppliers means we are safe" | Both board assemblers may buy the same chip from one tier-2 factory. If it stops, both can stop. | Ask each supplier where its critical inputs come from |
| "Reshoring (moving production back home) lowers risk" | It may still need imported chips, rely on a single new factory and have start-up quality problems. | Compare the risks removed with the risks added |

**Buying also does not mean the supplier carries the shipping risk.** Suppose boards sold FCA at the origin port are handed to your carrier and later damaged at sea. You might argue, "They never arrived, so we will not pay." Under FCA, risk had already passed to you at handover, so you generally still owe payment and would look to your cargo insurance or the carrier. Who holds title is a separate contract question.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In three or four sentences, explain how profit moved away from IBM, and why buying could be cheaper and faster yet still carry a large long-term cost. Answer without looking back.

> [!check]- Answer & Why  
> A strong answer links these steps: IBM obtained key pieces from suppliers who could also serve others. Rivals combined compatible pieces into clones, so PC makers competed on price. Profit and know-how built up at the suppliers whose technology those machines still needed. The early gain in speed and cost was real, but it did not account for who would control the product later.
>
> **Why it matters:** "Outsourcing is bad" is not the lesson. The risk comes from *which* piece you hand over and *on what terms*.

> [!question] Apply it to a new case  
> A company selling crop-spraying drones needs two things.
>
> - **Propellers:** Many firms make suitable ones. Supplier P quotes $4 plus $3 of other costs per unit. Supplier Q quotes $5 plus $1.
> - **Spray-targeting system:** A camera and software decide where to spray. Farmers choose the drone for this. The company has software engineers but no camera experts. A camera firm offers to sell the complete system and keep ownership of the software.
>
> A manager says, "Buy the complete system. We can bring it in-house in a few months if it matters."
>
> Recommend an approach for each item, answer the manager, and state what would reverse each call.

> [!check]- Answer & Why  
> **Propellers: buy from Q.** They are not core on these facts, and Q costs $6 against P's $7 despite the higher quote. Reverse toward design control if propeller design becomes a reason farmers choose this drone, or switch supplier if total costs change.
>
> **Targeting system: hybrid.** It is core. Keep the software and field data in-house and obtain the camera through a long-term agreement with clear design rights. A joint venture is defensible if the camera and software must be developed closely together.
>
> **To the manager:** A few months is unlikely. The company would need new expertise, testing across real field conditions and requalification. Meanwhile the camera firm would be the one learning, and it could use that position to demand more.
>
> **Reverse the system call** toward buying complete if targeting becomes a standard feature offered by several suppliers and farmers no longer choose on it. Move toward making the camera if the partner uses holdup, or camera design becomes the main advantage and you can build that skill.
>
> **Check your answer:** It should treat the two items differently, compare total costs, protect the core piece and name an observable reversal condition.

### Retention Anchors

**Core primitives**

- **Core capability:** customers value it, it gives control, and it is hard to recover.
- **Migration:** profit and know-how can move to the supplier that holds the critical piece.
- **Hybrids:** long-term agreement, partial in-house, joint venture.

**Causal chain**

Hand over a differentiating piece → the supplier learns and may serve rivals → your product is easier to copy → profit shifts → getting control back is slow and costly.

**Decision habit**

Price it, split it into parts, test what is core, choose a form, then say what would reverse the choice.

**Boundary conditions**

- Buying an ordinary item with several workable suppliers is often sensible.
- A core capability today can become a standard purchase later, so revisit the call.
- A hybrid has its own costs and does not remove risk automatically.

**Next:** looking past your direct suppliers to see where the lower tiers can stop you.
