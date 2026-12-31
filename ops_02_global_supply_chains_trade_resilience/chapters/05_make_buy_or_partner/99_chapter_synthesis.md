## Chapter 5 Synthesis: Make, Buy, or Partner

The chapter asks one question in four ways. **Can the work be joined up** (Dreamliner)? **What does each option really cost** (relevant cost)? **How hard is it to leave** (lock-in)? **What must you not give away** (core capability)?

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Split the work into jobs:<br/>design, build, complete,<br/>manage sub-suppliers, join"]

    A --> B["Many jobs delegated at once"]
    B --> C["Capability gaps and<br/>weak sub-tier visibility"]
    C --> D["Late detection and rework<br/>at the joining point"]
    D --> E["Relevant cost, TCO<br/>and break-even volume"]

    A --> F["Relationship-specific investment"]
    F --> G["Costly or slow switching"]
    G --> H["Holdup exposure"]
    H --> E

    A --> I["Is this piece a core capability?"]
    I -->|"Yes, and handed over"| J["Supplier learns,<br/>profit and know-how migrate"]
    J --> G

    E --> K{"Make, buy,<br/>or hybrid?"}
    I --> K
    C --> K

    K --> L["Safeguards and<br/>reversal triggers"]
    L -->|"Conditions change"| A
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Relevant cost** vs **full internal cost** | Choosing between make and buy | Reporting how all costs are spread across products | You count savings from costs that will not stop |
| **Supplier quote** vs **total cost (TCO)** | Recording the price per unit | Comparing options: add freight, oversight, delay and rework | The "cheap" option costs more |
| **Past price** vs **opportunity cost** | Never for this choice: money already spent is sunk | The asset could still be sold or rented | You defend old spending or miss forgone income |
| **Break-even volume** vs **safety** | Finding where two options cost the same | Testing what happens if supply, quality or demand changes | A cost tie is read as a safety cushion |
| **Capability gap** vs **integration risk** | A supplier may be unable to do its job | Good pieces may fail to work *together* | Every part passes, but the product fails |
| **Switching cost** vs **holdup** | Measuring what it takes to leave | The other side uses that burden to change terms | You notice dependence only when the price rises |
| **Supplier exists** vs **can switch now** | Listing possible alternatives | The alternative is qualified, has capacity and can deliver in time | Your fallback exists only on paper |
| **Cost advantage** vs **core capability** | Asking who does it more cheaply | Asking whether it creates value, gives control and is hard to recover | You save today and give away tomorrow's profit |
| **Partial in-house** vs **long-term agreement** | You need to keep know-how and a working fallback | You need agreed terms but not your own production | A contract is mistaken for your own capability |

### Interleaved Practice Set

> [!question] 1. The pump housing  
> A firm makes 10,000 pump housings a year. Its full internal cost is €50 each:
>
> - Materials and direct labor: €32 per unit
> - Supervisor and machine lease: €80,000 a year (stops if it buys)
> - Depreciation on a machine already bought: €40,000 a year (no resale value)
> - Allocated plant overhead: €60,000 a year (continues either way)
>
> A supplier quotes €41. Freight and inspection add €3 per unit, and the firm would need a supplier quality engineer at €30,000 a year. If it buys, it can rent out the freed floor space for €20,000 a year.
>
> A manager says, "Buying saves €90,000." Is that right? Find the break-even volume.

> [!check]- Answer & Why  
> **No. Making is cheaper by €50,000 at 10,000 units.**
>
|  | Make | Buy |
| --- | --- | --- |
| Per-unit cost | €32 × 10,000 = €320,000 | €44 × 10,000 = €440,000 |
| Fixed relevant cost | €80,000 | €30,000 |
| Forgone rent | €20,000 | none |
| **Total** | **€420,000** | **€470,000** |
>
> Depreciation and allocated overhead continue either way, so leave them out.
>
> Making has €70,000 more fixed cost (€100,000 − €30,000) and saves €12 per unit (€44 − €32).
>
> $Q^* = 70{,}000 / 12 \approx 5{,}833$ units
>
> Above this volume, making costs less. This does **not** show that making is safe. You still need to check capability, reliability and the chance that demand falls.

> [!question] 2. The price rise  
> Your supplier raises a custom part's price to €11.80. Another firm offers it at €10.20 landed. Switching costs €60,000 for new tooling and testing, and requalification takes 6 months. You use 5,000 units a month, and the product has 18 months left.
>
> Assume your current supplier keeps delivering at €11.80 during requalification.
>
> 1. Should you switch?
> 2. What if requalification takes 12 months?
> 3. What could have reduced this exposure?

> [!check]- Answer & Why  
> **1. Switch.** Only 12 months of volume (60,000 units) can move.
>
> - Stay: 90,000 × €11.80 = €1,062,000
> - Switch: (30,000 × €11.80) + (60,000 × €10.20) + €60,000 = €1,026,000
> - Saving: €36,000
>
> The highest price at which staying still ties is €10.20 + €60,000 / 60,000 = **€11.20**.
>
> **2. Stay, on cost.** Only 30,000 units can move.
>
> - Switch: (60,000 × €11.80) + (30,000 × €10.20) + €60,000 = €1,074,000
> - Staying saves €12,000
> - The price ceiling rises to **€12.20**
>
> Slower requalification gives the current supplier more bargaining room.
>
> **3. Agree safeguards before investing:** ownership of the tooling, a price-change rule, supply duration and a qualified backup. These reduce exposure but do not remove it.

> [!question] 3. One contract for everything  
> A medical-cart maker gives one low-bid supplier the design, build, sub-supplier management and joining of a new cart. This includes the control software that hospitals value most. The manager says, "The contract is detailed, so the risk is now theirs."
>
> Late in the project, the battery module and frame each pass their own tests but do not fit together. What went wrong, and what would you change?

> [!check]- Answer & Why
>
> - **Integration risk:** two acceptable pieces failed as a system.
> - **Too much delegated at once:** gaps had more places to hide.
> - **Weak oversight:** a contract states requirements, but someone must verify them.
> - **Risk not fully transferred:** the cart maker's customers still miss deliveries.
>
> **Changes:** keep control of the interface specifications, test fit early, require visibility below tier 1 and delegate in stages.
>
> For the software, apply the core test. Customers value it. If it also gives control and would be hard to recover, keep design authority and key know-how in-house. A supplier can still help with defined coding tasks.

> [!question] 4. Screws and a secret finish  
> A furniture maker buys two inputs:
>
> - **Standard screws:** several workable suppliers and easy switching
> - **A distinctive scratch-proof finish:** customers pay extra for it, and the firm developed the formula
>
> The buyer has two screw suppliers and says, "Our chokepoint is solved." A finishing company also offers to take over the formula and process at a lower cost. What do you recommend?

> [!check]- Answer & Why  
> **Screws:** buying is sensible. But two direct suppliers may both depend on the same wire mill. Check the lower tiers before calling the chokepoint solved.
>
> **Finish:** do not hand it over on price alone. It is valued by customers and may give the firm control. Also test how hard it would be to recover.
>
> If it is core, consider **partial in-house**: keep the formula and some production, and buy extra capacity from the finisher. Limit how the finisher can use the know-how.
>
> **Reversal trigger:** if similar finishes become standard and widely available, buying more may make sense.

### Novel Transfer Challenge

> [!question] The chocolate maker's flavor problem  
> A craft chocolate maker sells on a distinctive flavor, which depends on how cacao beans are fermented. It needs 20,000 kg a year and has three options. All figures are relevant costs, including logistics and oversight.
>
| Option | Fixed cost per year | Cost per kg |
| --- | --- | --- |
| **A.** Buy fermented beans from a trader who will not name the farms | €0 | €8.40 |
| **B.** Run its own fermentation station beside a farmer cooperative | €36,000 | €6.00 |
| **C.** Partner: the cooperative runs a station using the maker's equipment and method | €12,000 | €7.00 |
>
> The equipment would be hard to reuse elsewhere. Choose an option, name its biggest dangers, and say what would change your decision.

> [!check]- Answer & Why  
> **1. Price it at 20,000 kg**
>
> - A: €168,000
> - B: €36,000 + €120,000 = €156,000
> - C: €12,000 + €140,000 = **€152,000**
>
> B and C tie at $Q^* = 24{,}000 / 1.00 = 24{,}000$ kg. B is cheaper above that volume.
>
> **2. Split the work.** Sourcing beans, running fermentation, setting the method and checking flavor are separate jobs.
>
> **3. Test what is core.** The flavor method is valued by customers. It is likely core if it gives control and would be hard to recover.
>
> **4. Choose a form.** **C is a defensible choice**, with conditions:
>
> - Keep control of the method and quality testing
> - Keep enough fermentation know-how to train another site
> - Agree on price changes, exclusivity and equipment ownership or removal
> - Develop a backup cooperative before it is urgently needed
> - Track which farms supply the station
>
> **5. Name the dangers**
>
> - **Holdup:** equipment and learned routines make leaving costly
> - **Migration:** the cooperative may learn the method and supply rivals
> - **Capability gap:** it may not produce the flavor consistently
> - **Shared chokepoint:** farms or backup sites in one area may face the same weather or crop disease
>
> **6. Say what would reverse it.** Reconsider B if volume stays above 24,000 kg, quality repeatedly fails, the cooperative reopens terms or the method leaks. Check that B's added control is worth its cost and that you can actually run it.
>
> The common mistake is to stop at "C is cheapest." Its lead over B is only €4,000, so modest changes in cost or volume could reverse the ranking.
