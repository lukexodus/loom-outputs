## Locked In: Specific Assets, Switching, and Holdup

### Advance Organizer

In the last unit you compared making with buying using relevant cost and break-even volume. That comparison treated the supplier's price as if it would stay put. This unit asks what happens to the price **after you have committed**.

**Quick refreshers**

- **Hidden lines:** the quoted price leaves out costs such as defects, delay fees, and one-time setup.
- **Dreamliner:** delegating large pieces of work can leave the buyer dependent on partners it cannot easily steer or replace.
- **Cost case:** compare only the costs that differ between your options, and leave sunk money out.

**The problem this unit solves:** a deal that looks cheap on signing day can become expensive once leaving it is hard.

> [!question] Entry Prediction  
> You agree to buy a custom chip for $12. A year later your supplier asks for $18. Another supplier would charge $12.50, but moving to it costs $1.3 million and takes 12 months. You need the chip for 4 more years, at 50,000 chips a year.
>
> Do you **(a)** switch, **(b)** pay the $18, or **(c)** expect the first supplier to back down? Commit before reading on.

> [!check]- Answer & Why  
> **(b)**, on cost alone. Staying costs $3.6 million. Switching costs about $4.08 million. The $12.50 quote looks far better than $18, but it is only one line of the cost of getting there. The supplier has little reason to back down.

---

### Intuition to Formalism

#### Step 1: A concrete scene

A company builds navigation units for ships. It asks Supplier A to make a **custom chip**, designed for this unit alone.

To make it, the company pays for:

- a **mask set**, the custom stencils used to print the chip's circuits in a particular chip factory;
- engineering and testing to prove that the finished unit works with this chip.

A different supplier cannot just start shipping. The company would need a new design fit, new masks, and fresh testing and approval. This process of proving that a new source is acceptable is called **requalification**.

#### Step 2: Lay the two choices side by side

Supplier A now asks for $18. Assume A keeps supplying at $18 during the 12-month move, there is no spare stock, and we ignore the timing of payments.

| Cost over 4 years | Stay with A | Move to B |
| --- | --- | --- |
| Year 1 chips (B not yet approved) | 50,000 × $18 = $900,000 | 50,000 × $18 = $900,000 |
| Years 2–4 chips | 150,000 × $18 = $2,700,000 | 150,000 × $12.50 = $1,875,000 |
| New masks, engineering, testing | $0 | $1,300,000 |
| **Total** | **$3,600,000** | **$4,075,000** |

Why each line matters:

1. **Year 1 is the same either way.** You cannot escape A while B is still being approved.
2. **Savings arrive late.** B's lower price applies to only 150,000 of the 200,000 chips.
3. **The move has its own bill.** The $825,000 saved on chips does not repay $1,300,000.

```mermaid
flowchart TD
    A["Before signing: several suppliers compete"] --> B["Buyer designs the product around Supplier A"]
    B --> C["Money spent on custom work is now sunk"]
    C --> D["Leaving needs new tooling, testing and time"]
    D --> E["Buyer's fallback is expensive"]
    E --> F["Supplier A has room to raise the price"]
    S["Safeguards agreed before signing"] -. "make leaving cheaper" .-> D
    S -. "limit price changes" .-> F
```

#### Step 3: Name the three ideas

- **Relationship-specific asset:** something worth much more inside one relationship than outside it. The masks and testing here have little use if A is dropped. (**Tooling** means equipment made to produce a particular part, such as masks or molds.)
- **Switching and requalification cost:** everything it takes to move to another partner, including money, approval work, waiting time, and any lost output.
- **Holdup:** after one side is locked in, the other side uses that dependence to push for better terms for itself.

**Bargaining power** is the ability to get better terms. It tends to go to the side that would lose less if the deal broke down.

#### Step 4: How high can the price go?

Find the price at which staying and moving cost the same. Call it $P$.

$$
200{,}000P = 50{,}000P + (150{,}000 \times 12.50) + 1{,}300{,}000
$$

$$
150{,}000P = 3{,}175{,}000 \quad\Rightarrow\quad P \approx \$21.17
$$

So A could raise the price from $12 to just under $21.17, about **76% higher**, before moving becomes cheaper.

The same result in general form:

$$
P_{max} = p_B + \frac{S}{Q_{after}}
$$

- $p_B$ is the alternative's price ($12.50).
- $S$ is the one-time switching cost ($1,300,000).
- $Q_{after}$ is the number of units you will still need **after** the new source is approved (150,000).

Now change only the requalification time:

| Time to move | Units left afterward | Price ceiling |
| --- | --- | --- |
| 1 year | 150,000 | $21.17 |
| 2 years | 100,000 | $25.50 |
| 3 years | 50,000 | $38.50 |
| 4 years or more | 0 | Switching sets no ceiling |

In the last row, your fallback is to stop or drop the product, so lost margin becomes the thing that limits what you will pay.

**The rule:** the harder and slower it is to leave, the more room the other side has to change the terms.

This is a **ceiling, not a forecast**. It also assumes A charges one price throughout. In practice, A might charge even more during the waiting year, when your only fallback is stopping.

> [!question] Faded Example  
> A shipbuilder's supplier makes a custom seal for $38. You need 5,000 a year for 5 more years. Another source would charge $40, with $600,000 in switching cost and 2 years to approve. The same simplifications apply.
>
> 1. How many units remain after approval?
> 2. What is the price ceiling?
> 3. If the second source were already approved and ready to supply the full volume at $40, what would the ceiling be?

> [!check]- Answer & Why
>
> 1. $3 \times 5{,}000 = 15{,}000$ units. Only these can benefit from the move.
> 2. $40 + 600{,}000 / 15{,}000 = \$80$, about 111\% above $38.
> 3. About $40. The switching cost has already been paid and there is no wait. Preparing the fallback removed most of A's room, although the preparation itself cost money.

---

### First-Principles Mechanism & Misconceptions

#### Why signing changes the balance

Before signing, you have not spent the custom money, and suppliers must compete for your business. After signing and spending, that money is **sunk**. You rightly ignore it when choosing what to do next. But that also means you will accept any terms that are still better than your fallback, even terms you would never have signed at the start.

Holdup can run **in either direction**. Suppose a supplier pays $500,000 for a mold that only fits your product. It expects $12 a unit, its variable cost is $7, and you will buy 120,000 units. After the mold is built, you demand $8.

Accepting still earns $1 a unit above variable cost, or $120,000. Stopping earns nothing. If the mold has no resale value and stopping avoids no other costs, the supplier is better off accepting, even though it now loses $380,000 overall. Here the **buyer** holds up the supplier.

#### When holdup is likely

Three things usually need to line up:

1. One side depends on a specific asset or faces a costly, slow move.
2. Terms can be reopened, or the contract does not cover what has happened.
3. The other side is willing to press.

Hope of future orders and concern for reputation can restrain it. Lock-in creates the opportunity, not the certainty.

#### Misconception 1

> [!question] Predict  
> "If our supplier raises its price, we can simply switch. Three other firms make chips like this." True or false?

> [!check]- Answer & Why  
> **Refute:** Firms that *could* make your part are not the same as firms *approved to ship it now*. In the worked case, switching still loses at $18 even though another supplier exists.
>
> **Repair:** Ask what the move costs, how long it takes, what you buy in the meantime, and how much volume remains afterward.

#### Misconception 2

> [!question] Predict  
> "We signed a 4-year contract at $12, so we are no longer dependent." True or false?

> [!check]- Answer & Why  
> **Refute:** A contract can limit price changes, but it does not approve a second source or create spare parts. You still depend on A to deliver on time, keep quality up, agree to design changes, and stay in business. Going to court may take longer than your stock lasts. When the contract ends, the price is open again.
>
> **Repair:** Treat the contract as **limiting particular risks for a set period**. Check what it covers, what remedy you get, and what your fallback is.

#### Safeguards, arranged before signing

| Safeguard | How it helps | What it leaves open |
| --- | --- | --- |
| Fixed price or price-adjustment formula for the product's life, plus a duty to supply | Narrows room to renegotiate | Unlisted events and supplier failure |
| Buyer owns tooling and design files, with a right to remove and use them | Can lower $S$ and waiting time | Some assets will not work elsewhere |
| Second source approved in advance | Makes the fallback faster and cheaper | Up-front and upkeep cost; spare capacity is still needed |
| Buffer stock | Buys days to negotiate or move | Runs out |
| Make the part yourself | Removes this outside supplier's leverage over the part | Fixed cost, skill gaps, and your own disruptions |

Ownership needs care. **Owning a chip mask set may give little protection**, because masks are built for a particular factory's process.

Also, choosing an Incoterms rule does not solve this. It allocates delivery duties, costs, and risk for goods. Tooling ownership and future supply need their own contract terms.

#### Two traps in sourcing proposals

> [!question] Is the cheapest quote the cheapest choice?  
> At signing, A quotes $12 and B quotes $12.50 for 200,000 chips. Only B offers a binding 4-year price cap at its quote. What should you compare?

> [!check]- Answer & Why  
> A saves $100,000 at quoted prices. Its possible price increase could cost up to about $1.83 million under the assumptions above. If holdup would take that full amount, B's protection pays for itself on an expected-cost basis when the chance exceeds about 5.5%, or 1 in 18. The lowest unit price need not give the lowest total cost of ownership. B's cap still does not cover delivery failure.

> [!question] Does reshoring remove holdup?  
> **Reshoring** means bringing production back to the home country. Does a nearby supplier have less power?

> [!check]- Answer & Why  
> Not necessarily. Distance may fall, along with some shipping risks. But one local supplier with custom tooling and a slow replacement can still hold you up. Reshoring does not automatically lower total risk.

---

### Contrasting Cases

| Case | Specific asset or slow move? | Is dependence used to change terms? | Diagnosis |
| --- | --- | --- | --- |
| Custom chip; supplier asks $18 | Yes | Yes | Holdup of the buyer |
| Custom mold built; buyer demands a price cut | Yes | Yes | Holdup of the supplier |
| Standard bolts from many ready sellers; one raises price | Little | No meaningful leverage | Switch or negotiate |
| Fire stops the only approved chip source | Yes | No | Lock-in exposed by disruption |
| Supplier lacks the skill to meet the design | Possibly | Not shown | Capability gap |

**A real dispute:** in August 2016, two suppliers in the Prevent group stopped delivering seat and gearbox parts to Volkswagen during a contract conflict. Volkswagen had to curb production at German plants until the sides settled. The case shows how much a missing part can matter in bargaining. The two sides disputed who was at fault, so it does not show that either side's claim was justified.

**Shortcut for diagnosis:** ask "Who has the worse fallback?" and then "Is the other side using that to change the deal?"

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why money spent on a custom mold can shift bargaining power even though sunk money should not guide the next decision.

> [!check]- Answer & Why  
> Once spent, the money cannot be recovered by leaving. The investor compares only what happens next under each choice, so it may rationally accept worse terms. The other side can press until staying is no better than the fallback. The specific investment explains why returns and fallback are so much worse outside this relationship.

> [!question] 2. Discrimination  
> Which is holdup?
>
> - **A.** An earthquake halts your sole custom-part supplier.
> - **B.** After a supplier builds a plant useful only to your factory, you demand a lower price.
> - **C.** A freight forwarder raises a quote, and several others can take the booking today at the old rate.

> [!check]- Answer & Why  
> **B.** The buyer is using the supplier's specific investment to change terms. A exposes dependence, but nobody is exploiting it. C has a ready fallback, so the price rise gives little leverage.

> [!question] 3. Novel transfer: a reshoring proposal  
> A marine pump maker plans to move a custom casting to one domestic foundry at $70. The foundry will own the custom patterns used to shape the molds. Demand is 2,000 a year for 6 years.
>
> Once this arrangement starts, another foundry would charge $72, need $120,000 to set up and test, and take 1 year to approve. Assume the first foundry can reopen the price, keeps supplying during the move, and there is no stock.
>
> Who gains power, how much could the price rise, and what two safeguards would you negotiate?

> [!check]- Answer & Why  
> The **first domestic foundry** gains power after commitment. Units after approval are $5 \times 2{,}000 = 10{,}000$.
>
> $$
> P_{max} = 72 + \frac{120{,}000}{10{,}000} = \$84
> $$
>
> That is 20% above $70. Useful safeguards include a price formula with a duty to supply, and buyer ownership of the patterns with a right to move them. Advance approval of the second foundry also works. Each should be weighed against its cost. Moving production home has not removed the dependence.

> [!question] 4. Spiral link: fire and hidden costs  
> How is Ericsson's trouble after the chip-plant fire like holdup, and how is it different? Where does switching cost belong in a total cost of ownership ledger?

> [!check]- Answer & Why  
> **Alike:** a needed chip could not quickly be replaced, so the buyer's fallback was weak. **Different:** the fire disrupted supply; it was not a supplier using dependence to demand better terms.
>
> In the ledger, show switching as a possible future one-time cost, spread over the units that would benefit. Include its chance, the waiting period, and lost output. A safeguard you pay for now is a separate, certain cost.

---

### Retention Anchors

**Primitives**

- **Relationship-specific asset:** loses much of its value outside the relationship.
- **Switching and requalification cost:** money, approval, time, and lost output needed to move.
- **Holdup:** using the other side's dependence to change terms in your favor.

**Causal chain**

- Specific investment → costly fallback → bargaining room → possible holdup.
- Slower requalification → fewer units benefit from switching → higher price ceiling.
- Safeguards agreed early → better fallback or fewer terms open to change.

**Refuted shortcuts**

- "Another supplier exists" does not mean you can switch now.
- A long contract limits some risks but does not end dependence.
- The lowest quote may not have the lowest total cost.
- A nearby supplier can still hold you up.

**Next:** *Make, Buy, or Ally* uses this exposure to help choose how closely to tie yourself to a partner.
