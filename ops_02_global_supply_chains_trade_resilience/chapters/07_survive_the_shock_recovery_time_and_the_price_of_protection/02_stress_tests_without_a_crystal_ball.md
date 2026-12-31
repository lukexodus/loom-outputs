## Stress Tests Without a Crystal Ball

### Advance Organizer

**Where you are:** Chapter 7, on surviving shocks. You can already measure how exposed one weak point is. Now you will search a whole supply network for the weak points that could sink the firm.

**Two refreshers:**

- **Chance as counting:** "1 in 100 per year" means that over many comparable years, the event shows up in about 1 of every 100.
- **Survive vs. recover:** **Time-to-survive (TTS)** is how long you can keep meeting demand after losing something. **Time-to-recover (TTR)** is how long until it, or a replacement, is fully working. When TTR is longer than TTS, the difference is the **exposure gap**.

**Problem solved:** Nobody can reliably say when a fab (a chip factory) will burn or a canal will close. You can still find out which of those losses you could not live through.

> [!question] Entry Prediction  
> A firm can absorb a loss of at most $20 million and keep operating. It faces two threats:
>
> - **X:** port congestion, about 1 year in 4, costing $2 million each time.
> - **Y:** a fire at a chip supplier, perhaps 1 year in 200, costing $60 million.
>
> Which has the larger average yearly loss? Which most needs a flag for action?

> [!check]- Answer & Why  
> X has the larger average: $2/4 = 0.5$ million dollars a year, against $60/200 = 0.3$ million for Y.
>
> **Y needs the flag.** The firm never pays the "average" fire. In the year it happens, it pays $60 million, three times what it can absorb. X hurts, but the firm is still there afterward.

### Concrete-to-Abstract Model

#### Four situations

| Situation | What happened | What a planner should take from it |
| --- | --- | --- |
| **Maritime:** Suez Canal, 2021 | The ship *Ever Given* ran aground and blocked the canal for about six days. | A route can disappear. Delay keeps spreading after the route reopens. |
| **Semiconductor:** Renesas fire, 2021 | A fire hit a Japanese fab making car chips. It restarted in about a month but took about three months to regain full output. | Recovery means full function, not the day the doors reopen. |
| **Make-or-buy:** Boeing 787 | Boeing handed large sections to partners. Trouble among partners and their suppliers contributed to delays of over three years, and Boeing bought some of the work back. | Buying instead of making does not remove your dependence. It can hide it. |
| **Incoterms dispute** (illustrative) | A buyer on CIF terms says a canal delay that stopped its line is the seller's problem, since the seller paid freight and insurance. | Under CIF, risk passed when the goods were on board at origin. Standard cargo cover does not pay for delay losses. |

In the last case, an Incoterms rule divides delivery costs and the risk of loss or damage to goods. It does not keep your factory running. Unless the contract separately promises an arrival date or compensation, the stoppage is likely the buyer's loss.

In all four, the useful question is not "What exactly will cause the next one?" It is **"If this piece were gone, could we last until it came back?"**

#### The structure to test

Here is an illustrative maker of electronic controllers. Each box is a **node**, and each arrow is a supply link.

```mermaid
flowchart LR
  W["Tier 2: wafer foundry W"] --> A["Tier 1: chip supplier A, 50 percent"]
  W --> B["Tier 1: chip supplier B, 50 percent"]
  A --> R["Sea route R through a canal"]
  B --> R
  R --> F["Your controller plant"]
  C["Tier 1: casing supplier C"] --> F
  F --> K["Customers"]
```

A *wafer foundry* makes the thin silicon discs from which chips are cut. W is visible only because the map goes past Tier 1.

#### Three new ideas

**1. Node-removal stress test.** Delete one node on paper. Assume it is gone, without asking why. Work out what follows. Put it back, delete the next, and repeat.

**2. Expected loss versus worst-case loss.**

$$
\text{gap} = \text{TTR} - \text{TTS} \quad (\text{use } 0 \text{ if negative})
$$

$$
\text{worst-case loss} = \text{gap} \times \text{lost margin per week}
$$

$$
\text{expected yearly loss} = \text{frequency per year} \times \text{worst-case loss}
$$

*Worst-case loss* is what you lose **if** this node goes and stays gone for the full TTR you assumed. It is not the worst disaster imaginable. *Expected loss* spreads that amount across many years.

**3. Survival threshold.** This is the largest loss the firm can absorb and still keep operating, for example the cash and credit it could really draw on. Set it **before** running the test, so that an awkward result cannot move the line.

$$
\text{Flag the node if: worst-case loss} > \text{survival threshold}
$$

> **The invariant:** Whether a node is survivable depends on TTR, TTS, weekly loss, and the threshold. **None of these is a probability.**

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the controller maker

**Step 1: Fix the yardsticks.** A full stoppage loses $3 million of margin per week. The survival threshold is $12 million.

*Why first?* It tells you the longest full-stoppage gap you can bear: $12/3 = 4$ weeks.

**Step 2: Remove supplier A.** You hold 4 weeks of chips. B still delivers half of normal use and, we assume, cannot deliver more. Stock therefore drains at half speed, so TTS is 8 weeks. A needs 14 weeks to recover.

*Why calculate it this way?* Only half the output is at risk, so the gap is 6 weeks at $1.5 million, or $9 million. Removing B gives the same result.

**Step 3: Remove foundry W.** A and B both lose their wafers. Assume they hold no spare supply, so your stock lasts 4 weeks. W needs 20 weeks.

*Why go to Tier 2?* A and B look like two sources, but they share one.

**Step 4: Remove C, then route R.** C has a TTS of 2 weeks and a TTR of 5. If R closes, rerouted chips arrive 2 weeks late, well within your 4 weeks of stock.

*Why test a route?* A chokepoint can cut supply even when every factory is running.

**Step 5: Compare each result with the line.**

| Removed | TTS (weeks) | TTR (weeks) | Gap (weeks) | Loss per gap week | Worst-case loss | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| A alone, or B alone | 8 | 14 | 6 | $1.5M | $9M | Survivable |
| **W** | 4 | 20 | 16 | $3M | **$48M** | **FLAG** |
| C | 2 | 5 | 3 | $3M | $9M | Survivable |
| R | 4 | 2 | 0 | none | $0 | Survivable |

**The flag says:** losing W costs four times what the firm can absorb. Someone must now own this problem and find a way to shorten the recovery, lengthen survival, or reduce the loss.

#### Now bring in probability

Suppose C fails about 1 year in 5. Its expected loss is $9/5 = 1.8$ million dollars a year. Nobody knows W's frequency, so try three guesses.

| Guess for losing W | Expected yearly loss | Worst-case loss | Flag? |
| --- | --- | --- | --- |
| 1 in 20 | $2.4M | $48M | Yes |
| 1 in 100 | $0.48M | $48M | Yes |
| 1 in 1,000 | $0.048M | $48M | Yes |

The average changes fifty-fold. The verdict does not change.

#### Misconception repair

| Tempting claim | Why it fails |
| --- | --- |
| "W's average loss is small, so ignore it." | At 1 in 100, W averages far less than C. Yet one W event breaks the firm and one C event does not. |
| "We can't plan until we have a good probability." | The flag used no probability. Frequency can inform how much to spend, but the gap is already known to be unsurvivable *under the stated assumptions*. |
| "We have two chip suppliers, so we're covered." | A and B each pass alone. Removing their shared source W fails badly. |
| "The lowest unit price gives the lowest total cost of ownership." | Price is one line of the ledger. See below. |

Suppose you buy 200,000 units a year:

| Per unit | Offer 1 | Offer 2 |
| --- | --- | --- |
| Price | $10.00 | $11.00 |
| Freight, duty, carrying, and poor quality | $2.40 | $0.90 |
| **Total cost of ownership** | **$12.40** | **$11.90** |

Offer 2 saves $100,000 a year despite its higher price. It must still be stress-tested: **a low total cost in a normal year does not show that you can survive a bad one.**

#### Faded practice: moving production home

A pump maker proposes moving motor production from overseas to a new supplier in its home country. That supplier, H, would buy magnets from the same single overseas maker, M, used today. A full stoppage loses $2 million per week. The survival threshold is $10 million.

| Removed | TTS | TTR | Gap | Worst-case loss | Verdict |
| --- | --- | --- | --- | --- | --- |
| Home supplier H | 3 | 10 | 7 | $14M | FLAG |
| Magnet maker M | 6 | 26 | ? | ? | ? |

> [!question] Complete the Test
>
> 1. Fill in the row for M.
> 2. What is the longest TTR for M that the firm could survive?
> 3. Does moving motor production home make this supply safe?

> [!check]- Answer & Why
>
> 1. The gap is $26 - 6 = 20$ weeks. The loss is $20 \times 2 = 40$ million dollars. **Flag it.**
> 2. The bearable gap is $10/2 = 5$ weeks, so the longest survivable TTR is $6 + 5 = 11$ weeks.
> 3. **No.** The move leaves the shared dependence on M in place, and H itself fails the test. A nearby node is still a node. The move might improve other things, such as transit time, but you have to test the new network instead of assuming it is safer.

### Exit Check (Production & Transfer)

> [!question] A New Network  
> A maker of blood-test kits loses $0.5 million per week in a full stoppage. Its survival threshold is $4 million.
>
> - **Reagent** (test chemical): one supplier. TTS 6 weeks, TTR 30 weeks.
> - **Vials:** two molders in the same flood-prone industrial park, each supplying half. You hold 3 weeks of vials. Neither can deliver extra. A lost molder needs 12 weeks to recover, and so would both after a flood.
> - **Port:** TTS 5 weeks, TTR 2 weeks.
>
> A colleague says: "The reagent supplier hasn't failed in 15 years, and nobody can give odds. We have two vial molders. And we buy CIF, so shipping trouble is the seller's risk."
>
> Run the test. Then explain what is wrong with each of the colleague's three arguments.

> [!check]- Answer & Why
>
| Removed | TTS | Gap | Worst-case loss | Verdict |
| --- | --- | --- | --- | --- |
| Reagent supplier | 6 | 24 | $24 \times 0.5 = 12$, so $12M | **FLAG** |
| One molder | 6 | 6 | $6 \times 0.25 = 1.5$, so $1.5M | Survivable |
| **Both molders** (one flood) | 3 | 9 | $9 \times 0.5 = 4.5$, so $4.5M | **FLAG** |
| Port | 5 | 0 | $0 | Survivable |
>
> **Reagent:** A clean 15-year record does not mean zero frequency. An event that occurs about 1 year in 50 could easily be absent from it. The $12 million loss exceeds the threshold whatever the odds turn out to be.
>
> **Vials:** Removing one molder at a time misses a shared cause. When one event can take out several nodes, remove them together. The result is only just over the line, so check the 12-week estimate and the threshold. Do not round it down to "safe."
>
> **CIF:** Risk for loss or damage passes when the goods are on board at origin, so the voyage is at the buyer's risk even though the seller pays for carriage and insurance. That insurance does not replace margin lost to delay.

### Retention Anchors

**Core primitives**

- **Node-removal stress test:** remove, measure, compare, restore, repeat.
- **Worst-case loss:** the loss if the node is gone for the assumed recovery time.
- **Expected loss:** that loss multiplied by its yearly frequency.
- **Survival threshold:** the largest loss the firm can absorb and keep going.

**Causal chain**

Node removed → stock and remaining supply run for TTS → gap opens until TTR → margin is lost → loss is compared with the threshold → flag if it is greater.

**Boundary conditions**

- A small average can hide a loss that ends the firm.
- Probability is not needed to raise the flag. It can still help with later spending choices.
- Remove nodes one at a time, **then remove groups that share a cause**.
- The test covers only what you mapped. An unknown sub-tier is an open question, not a pass.
- TTR and weekly loss are estimates. Try less favorable values, especially for results near the line.
- "Survivable" does not mean free or unimportant. It means this loss, on these assumptions, stays within the threshold.
