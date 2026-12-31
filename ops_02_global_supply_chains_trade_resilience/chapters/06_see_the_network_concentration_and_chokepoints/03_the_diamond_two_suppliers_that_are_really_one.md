## The Diamond: Two Suppliers That Are Really One

### Advance Organizer

In **See the Network**, you have traced suppliers past tier 1 and measured how concentrated they are. This unit joins the two skills and answers one question: **can a supply base that looks split in two still fail all at once?**

Quick refreshers:

- **Chance as counting:** imagine many years and count the ones where the event happens.
- **Mapping past tier 1:** tier 1 sells to you, and tier 2 sells to tier 1.
- **Measuring concentration:** square each source's share and add them to get the HHI. With shares as decimals, the effective number of sources is $1/\text{HHI}$.

> [!question] Entry Prediction  
> You buy the same circuit module from Supplier A and Supplier B. Each one is unable to deliver in 19 years out of 100. In how many years out of 100 are **both** unable to deliver?
>
> (a) About 4 (b) 19 (c) You cannot tell from this information
>
> Commit to an answer and a reason before reading on.

> [!check]- Answer & Why  
> **(c).** The figure of about 4 comes from $0.19 \times 0.19$, which is valid only if one supplier's trouble tells you nothing about the other's. The two scorecards cannot show whether that is true. You need to know what sits behind each supplier.

---

### Intuition to Formalism

#### Concrete: the pump maker's second supplier

*The firm and all its numbers are illustrative.*

Harbor Pumps once assembled its own controller modules (small circuit boards that run a pump). It decided to buy them instead, from two separate assemblers: A in one country and B in another. Management reported that the single point of failure was gone.

Buying also moved purchasing decisions out of sight. Harbor no longer chose, or even saw, the materials inside each module. Both assemblers used processors whose base layer contains a thin **insulating film**, and both processors traced back to the same film maker.

The film maker stops. Neither A nor B can ship. Harbor's buyer argues:

> "A sold to us FCA Penang and B sold CIP Rotterdam. Different terms, so different risks."

The terms do not help. FCA and CIP say where the risk of **loss or damage to the goods** passes from seller to buyer. Modules that were never built never reach that point. Whether A or B owes money for failing to deliver depends on the sales contract, and no payment puts a module on Harbor's line.

A real material fits this pattern. **Ajinomoto Build-up Film** is an insulating film used in many high-performance processor packages, and one firm, Ajinomoto, is widely reported to supply the great majority of it. The stoppage in the Harbor story is hypothetical.

#### Representational: see the neck

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![Diamond-shaped network in which a clamp on one narrow channel from a shared film maker leaves the channels through Supplier A and Supplier B empty, starving one assembly line.](Attachments/ch06_it03_v1.jpg)
*Two suppliers, one neck: a single pinch empties both branches.*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

The **shared film maker** feeds both **Supplier A** and **Supplier B** through one **neck**, so **your assembly line** loses both streams together. The picture has one limit: real supply does not run dry instantly, because goods already made or in transit keep arriving for a while.

This shape is a **diamond**: two tier-1 suppliers depend on one **shared sub-tier supplier** (a supplier behind your suppliers). Compare the two wirings:

```mermaid
flowchart LR
    subgraph D["Diamond: shared tier 2"]
        X["Film maker X"] --> A1["Supplier A"]
        X --> B1["Supplier B"]
        A1 --> H1["Your line"]
        B1 --> H1
    end
    subgraph S["Split: separate tier 2"]
        X2["Film maker X"] --> A2["Supplier A"]
        Y2["Film maker Y"] --> B2["Supplier B"]
        A2 --> H2["Your line"]
        B2 --> H2
    end
```

#### Worked Example 1: count the joint failures

**Setup.** Each year:

- A film maker fails in 1 year out of 10.
- Each assembler also fails for its own reasons (fire, breakdown, strike) in 1 year out of 10.
- Either kind of failure stops that assembler.
- "Both down" means their outages overlap that year.
- Apart from the shared film maker, failures are unrelated.

Count 10,000 years.

**Step 1: find each supplier's own scorecard.** A supplier delivers only if its film maker **and** its own plant both work: $0.9 \times 0.9 = 0.81$. So it is down in 19% of years, or 1,900. *Why:* this is identical in both wirings, so any difference later comes from the wiring alone.

**Step 2: split wiring.** A and B have separate film makers. Among A's 1,900 bad years, B is bad at its usual 19% rate, giving **361 joint years**. *Why:* A's trouble tells you nothing about B.

**Step 3: diamond, film fails.** This happens in 1,000 years, and **both** stop in all of them. *Why:* one event reaches two suppliers.

**Step 4: diamond, film works.** In the other 9,000 years, both plants must fail by coincidence: $9{,}000 \times 0.1 \times 0.1 = 90$.

**Step 5: add.** The diamond has $1{,}000 + 90 =$ **1,090 joint years**.

| Out of 10,000 years | Split | Diamond |
| --- | --- | --- |
| A down | 1,900 | 1,900 |
| B down | 1,900 | 1,900 |
| Both down | 361 | 1,090 |
| When A is down, how often is B down too? | 19% | about 57% |

The scorecards match, yet joint failure is about three times as frequent in the diamond.

#### Abstract: the invariant

- **Independent failures:** learning that A is down does not change the chance that B is down. Only then may you multiply the two scorecards.
- **Common-cause failure:** one event takes down several nodes together.

Let $q$ be the chance the shared source fails, and $p_A, p_B$ the chances of each supplier's own unrelated failure:

$$
P(\text{both down}) = q + (1-q)\,p_A\,p_B
$$

So $P(\text{both down}) \ge q$. **If a source's failure stops every branch, joint failure can never be rarer than that source's failure.**

> [!question] Faded Example  
> Now the shared film maker fails in 2 years out of 10. Each plant's own failure rate stays at 1 in 10. Over 10,000 years, Step 1 gives each supplier $0.8 \times 0.9 = 0.72$ working, so 28% down.
>
> Complete the joint-failure counts for (i) split wiring and (ii) the diamond.

> [!check]- Answer & Why  
> **Split:** $10{,}000 \times 0.28 \times 0.28 = 784$. Separate film makers allow multiplication.
>
> **Diamond:** 2,000 film-failure years, plus $8{,}000 \times 0.1 \times 0.1 = 80$, for **2,080**. Multiplying the scorecards would miss that the 2,000 film years hit both at once.

---

### First-Principles Mechanism & Misconceptions

#### Why the second supplier stops protecting you

A second supplier helps only against causes that hit one branch and spare the other. A shared node lies on **both** paths to your line, so it remains a single point of failure, one tier higher than you were looking.

#### Recompute concentration at the deeper tier

**Worked Example 2.** A supplies 60% of your modules and buys all its film from X. B supplies 40% and buys half from X and half from Y.

1. **Tier 1:** $0.6^2 + 0.4^2 = 0.52$, so $1/0.52 = 1.92$ effective sources.
2. **Trace each path** by multiplying shares. A to X is $0.60$. B to X is $0.40 \times 0.5 = 0.20$. B to Y is $0.20$.
3. **Merge by upstream company before squaring.** X is $0.80$ and Y is $0.20$. *Why:* two paths to X are still one X.
4. **Tier 2:** $0.8^2 + 0.2^2 = 0.68$, so $1/0.68 = 1.47$ effective sources.

Squaring the three paths separately would give $1/0.44 = 2.27$, inventing diversity that does not exist.

**Keep going upstream.** If X and Y both buy an essential resin from one maker Z, then at tier 3 Z's share is 1.00 and the effective number is **1**. Compute this separately for each required input at each tier.

> [!question] Faded Example  
> A now supplies 70% and buys only from X. B supplies 30%, split evenly between X and Y. Find the effective number of film sources.

> [!check]- Answer & Why  
> X is $0.70 + 0.15 = 0.85$ and Y is $0.15$. HHI is $0.7225 + 0.0225 = 0.745$, giving about **1.34**. Tier 1 shows about 1.72, but most of both branches converges on X.

#### Where the rule stops

- The floor $q$ assumes a source failure really stops every branch. If a supplier can keep shipping through it, joint failure can be lower.
- Effective sources measure **how shares are spread**. They are not failure probabilities.
- Finding no shared supplier does not prove independence. Unmapped tiers or other common causes may remain.

#### Misconception 1: "Dual sourcing removes correlated tier-2 chokepoints"

**Predict:** you add a third assembler that also uses film maker X. Can joint failure fall below 10 years in 100?

**Refute:** no. In X's failure years, all three stop. With the numbers above, the count approaches 10 in 100 as you add assemblers but cannot go below it.

**Repair:** ask what each new supplier **does not share** with the others.

#### Misconception 2: "Separate companies fail independently"

**Predict:** A and B have different owners, countries, and contracts. Is that enough?

**Refute:** in the diamond, B's chance of being down rises from 19% to about 57% once you know A is down.

**Repair:** independence is a property of the **causes**, so trace the inputs.

#### Misconception 3: "The lowest unit price gives the lowest TCO"

**Predict:** A is fixed and uses film X. You must choose the second supplier for 50,000 modules a year.

- **B1:** $38 per module, uses film X.
- **B2:** $40 per module, uses film Y.

Assume a year with exactly one supplier down costs $200,000, a year with both down costs $2,000,000, and all other cost lines are equal. Expected cost is frequency times loss.

**Refute:**

| Annual ledger | B1 (diamond) | B2 (split) |
| --- | --- | --- |
| Purchases from B | $1,900,000 | $2,000,000 |
| Exactly one down | 16.2% → $32,400 | 30.78\% → $61,560 |
| Both down | 10.9% → $218,000 | 3.61\% → $72,200 |
| **Total** | **$2,150,400** | **$2,133,760** |

B2 wins despite its higher price. It has **more** one-supplier years but far fewer both-down years.

**Repair:** price the joint outage inside TCO. The answer is not automatic: if a both-down year cost only $1,500,000, B1 would be cheaper.

#### Misconception 4: "Reshoring automatically lowers risk"

**Predict:** you move B's work to a domestic plant whose own failure rate is half as high (5 in 100), but it still uses film X.

**Refute:** B's scorecard improves from 19% to 14.5% down. Joint failure only moves from 10.9% to $0.1 + 0.9 \times 0.1 \times 0.05 = 10.45\%$.

**Repair:** reshoring changes **where a node is**. Check whether it also changes **what the node depends on**, and whether the new plant really is more reliable.

---

### Contrasting Cases

| Case | What looks separate | What is shared | Verdict |
| --- | --- | --- | --- |
| **Substrate film** (Harbor story) | Two module assemblers | Film maker behind both | Diamond at a deeper tier |
| **Laser neon** | Many chipmakers | Upstream gas producers | Possible diamond several tiers up |
| **One ship** | Two freight forwarders | The carrier's vessel | Common cause in transport |
| **Non-example:** split film | Two assemblers | No shared source found | No diamond at the traced tiers |

**Laser neon.** Chip factories use neon gas in the lasers that print circuit patterns. In 2022, the war halted two Ukrainian producers, Ingas and Cryoin. Reuters estimated they had supplied roughly 45–54% of the world's chip-grade neon. The feared broad factory stoppages did not materialize, helped by existing stocks and other supply. A shared source shows **exposure**, and the actual damage depends on more than the diagram.

**One ship.** Your two forwarders book containers on the same vessel, and it catches fire. Both shipments can be delayed or damaged together. If general average is declared, cargo owners on both bookings may have to contribute. Two forwarders did not give you two carriers.

---

### Exit Check

Answer each without looking back.

> [!question] 1. Mechanism recall  
> Why can adding more tier-1 suppliers fail to push joint failure below a certain level?

> [!check]- Answer & Why  
> If all of them depend on one source whose failure stops them, every source-failure year is a joint-failure year. More suppliers reduce only the coincidence of their **own** failures. The shared source's frequency $q$ is the floor.

> [!question] 2. Discrimination  
> Which contain a common cause?
>
> (i) Two sensor suppliers in different countries whose chips both require one laser-gas producer.  
> (ii) Two packaging suppliers with separate inputs, each exposed only to fires at its own plant, with unrelated causes.  
> (iii) One company's two plants, both buying an essential resin from one maker.

> [!check]- Answer & Why  
> **(i) and (iii).** In each, one upstream stoppage can reach both branches. It makes no difference whether the branches are separate companies or plants of one company. **(ii)** is independent as described, so two fires in the same year would be coincidence.

> [!question] 3. Novel transfer  
> A bicycle maker splits wheels 50/50 between P and Q. P's rims come from shaper M, and Q's from shaper N. Both M and N buy all their aluminium from smelter S, which fails in 5 years out of 100 and stops both chains when it does.
>
> (a) Find the effective sources at tiers 1, 2, and 3.  
> (b) What is the lowest possible joint-failure frequency for P and Q?  
> (c) A manager says, "We buy FCA from both, so the seller carries this risk until handover." Respond.

> [!check]- Answer & Why  
> **(a)** Tier 1 is 2 and tier 2 is 2, but tier 3 is **1**, because S holds the whole share. Stopping at tier 2 would miss the diamond.
>
> **(b)** At least **5 years in 100**, since every smelter failure stops both.
>
> **(c)** FCA allocates loss or damage to goods around handover. It does not make missing wheels appear. Liability for non-delivery is a sales-contract question, and the buyer's line can stop either way.

> [!question] 4. Spiral link: the missing chip and concentration  
> A carmaker buys modules from three suppliers with shares of 40%, 35%, and 25%. The first two use chips from foundry F (a factory that makes chips for other firms). The third uses foundry G. Compare effective sources at the module and foundry tiers. What does this mean for the earlier missing-chip problem?

> [!check]- Answer & Why  
> Modules: $0.40^2 + 0.35^2 + 0.25^2 = 0.345$, so about **2.9** effective sources.
>
> Foundries: F is $0.75$ and G is $0.25$, so HHI is $0.625$, or **1.6** effective sources.
>
> A capacity shortfall at F could affect suppliers carrying 75% of the carmaker's module volume. Three module contracts can still leave a car waiting on one chip source.

---

### Retention Anchors

**Primitives**

- **Diamond:** separate tier-1 branches share one deeper source.
- **Common cause:** one event, several failures.
- **Independence:** one failure does not change the odds of the other.

**Causal edges**

- Shared source stops → every dependent branch stops → the second supplier cannot cover.
- Trace paths → merge shares by upstream company → square and add → invert.
- Contract two names → still inspect what both names buy.

**Refuted shortcuts**

- Two suppliers do not guarantee two sources.
- Different companies do not guarantee independent failure.
- The lowest price does not guarantee the lowest TCO.
- Reshoring does not guarantee lower risk.
