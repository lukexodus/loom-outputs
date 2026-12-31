## The Collateral Channel: AIG 2008

### Advance Organizer

**Where you are.** This is Chapter 8, on contagion paths. You have seen losses travel when one firm fails to pay another. Here the trouble travels **before** the protected debt fails to pay.

**What you bring:**

- **Why AAA Can Hide a Cliff:** a senior slice (*tranche*) of a loan pool is safe until pool losses reach its starting point, then loses value quickly, especially when many loans fail together.
- **Credit Default Swaps:** the *buyer* pays a regular premium, and the *seller* pays if a named debt suffers a defined credit event.
- **Direct Dominoes:** if one firm cannot pay, the firm owed the money takes the hit, and may then fail to pay others.
- **What Every Hedge Leaves Behind:** a hedge removes some risk and leaves or creates others.

**The problem this solves.** A bank says, "We are covered, because a huge, highly rated insurer protects us." You will learn to test that claim.

Three terms used throughout:

| Term | Plain meaning |
| --- | --- |
| **Notional** | The amount of debt the protection covers |
| **Markdown** | A fall in the recorded market value of an asset |
| **Collateral threshold** | How much markdown the contract tolerates before the seller must hand over cash |

> [!question] Entry Prediction  
> A bank buys protection on a top-rated senior tranche from a large insurer. House prices fall. The tranche has **not yet missed any payment**, but its market price drops 10%.
>
> Who can run into trouble now: (a) nobody, because nothing has defaulted, (b) only the bank, or (c) the insurer, and then the bank? Name the mechanism before opening the answer.

> [!check]- Answer & Why  
> **(c) can happen.** If the contract requires the insurer to post collateral when the tranche's value falls, a price drop creates a cash bill today. An insurer without enough cash can fail while the tranche is still paying. The bank then loses its protection just when it needs it.
>
> Answer (a) confuses **default** (a payment is missed) with **a contractual demand for cash** (which can come much earlier).

---

### Concrete-to-Abstract Model

#### The concrete case

AIG was one of the world's largest insurance groups, and it held the top rating, AAA, until 2005. A unit called AIG Financial Products sold credit default swaps on **super-senior** tranches, the slices ranked to take losses last.

- At the end of 2007 this book covered roughly $527 billion of notional. About $78 billion of it referred to pools with exposure to home loans, including subprime loans (loans to weaker borrowers).
- Many contracts required AIG to post collateral if the protected assets lost value, with tougher terms if AIG's own rating fell.
- Buyers began demanding cash in 2007. Goldman Sachs's first call, in July 2007, was for $1.8 billion.
- On 15 September 2008 the major rating agencies downgraded AIG, sharply increasing what it had to post.
- On 16 September the Federal Reserve authorized a loan of up to $85 billion. Total government support committed later reached about $182 billion.

Collateral calls on these swaps were not AIG's only cash drain. Its securities-lending business, which lent out securities in return for cash, also had to hand large amounts of cash back.

#### The structure

```mermaid
flowchart TD
    A["Home-loan losses feared"] --> B["Protected senior tranches marked down"]
    B --> C["Contract requires seller to post cash"]
    C --> D["Seller's liquid cash shrinks"]
    D --> E["Seller is downgraded"]
    E -->|"tougher terms, bigger call"| C
    D -->|"cash runs short"| F["Seller cannot meet calls"]
    F --> G["Buyers lose protection"]
    G --> H["Buyers bear further losses"]
    H -->|"forced sales push prices down"| B
```

Read the two loops. A downgrade sends you back to a **bigger call**. Forced sales send you back to a **lower price**.

#### Three ideas to name

**1. Concentrated protection selling.** One seller promises a very large amount of protection, mostly in the same direction, on assets that fall together. One common shock then makes many buyers ask for cash at once. Selling to many different banks does not spread the risk if all the contracts depend on the same thing.

**2. Collateral-call transmission.** The contract turns a markdown into an immediate cash payment, before any default. If the seller cannot pay, the damage passes back to the buyers.

**3. Wrong-way risk.** The amount your counterparty owes you rises in the same conditions that make it less able to pay.

#### The invariant

In this simplified contract:

$$
\text{Required collateral} = (\text{markdown \%} - \text{threshold \%}) \times \text{notional}
$$

If the bracket is negative, the requirement is zero. Then:

$$
\text{New call} = \text{required now} - \text{already posted}
$$

$$
\text{Shortfall} = \text{new call} - \text{cash available (if positive)}
$$

Real contracts differed in their triggers and were often disputed. The rule to keep is that **the seller survives only if it can pay each call when it arrives**.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: Shield Co

Shield is an invented seller. All amounts are in billions.

- It has sold protection on senior tranches: $40 to Bank A, $30 to Bank B, $30 to Bank C, for $100 in total.
- It has $8 of liquid cash.
- The threshold is 4% while Shield is rated AA, and 0% if it falls to A.

| Stage | Markdown | Rating | Total required | New call | Cash after |
| --- | --- | --- | --- | --- | --- |
| 1 | 2% | AA | $0 | $0 | $8 |
| 2 | 8% | AA | $4 | $4 | $4 |
| 3 | 10% | AA | $6 | $2 | $2 |
| 4 | 10% | **A** | $10 | $4 | **short $2** |

**Step 1: small markdown.** 2% is below the 4% threshold. *Why it matters:* the contracts look harmless in calm conditions.

**Step 2: larger markdown.** $(8\% - 4\%) \times 100 = 4$. *Why:* all three contracts cross the threshold together, because their assets share one shock.

**Step 3: a bit worse.** $(10\% - 4\%) \times 100 = 6$. Shield already posted 4, so the new call is 2.

**Step 4: downgrade.** $(10\% - 0\%) \times 100 = 10$, so the new call is 4. Shield has 2. *Why this is the key step:* the assets did not move at all. Shield's own weakness created the bill.

Throughout all four stages, **no default payout was ever due**.

#### Follow the damage to Bank B

Assume Shield splits its last $2 in proportion to the calls, so each bank gets half of what it asked for. (Real failures need not split cash this neatly.)

| Bank B's position | Amount |
| --- | --- |
| Markdown on its $30 tranche at 10\% | $3.0 |
| Collateral received by stage 3 | $1.8 |
| Stage 4: owed $1.2, receives half | $0.6 |
| **Still uncovered** | **$0.6** |

Now suppose Shield fails, so B's protection ends, and the markdown reaches 20%. B's loss is $6. It holds $2.4 of collateral, leaving $3.6 unprotected. If B's equity is $3, **B is insolvent**, even though it was "hedged".

#### Why this is wrong-way risk

Picture 1,000 possible years. In 100 of them there is a housing crisis. The seller fails in only 10 of the 1,000, so it looks very safe. Suppose you are owed an uncovered $3 billion in a crisis year and nothing in a calm year.

| Case | Failures that land in crisis years | Expected loss |
| --- | --- | --- |
| Failure unrelated to crisis | 1 of the 10 | $\frac{1}{1000} \times 3$ billion = $3 million |
| Failure tied to crisis | all 10 | $\frac{10}{1000} \times 3$ billion = $30 million |

The seller has the **same 1% failure frequency** in both cases, yet your expected loss is ten times larger in the second. A rating tells you something about *how often* a firm may fail. You also need to know **when**.

> [!question] Faded Practice  
> A seller has sold $200 billion of protection and has $9 billion of cash. Its threshold is 5% at AA and 2% at A. Bank D bought $50 billion of the total.
>
> **Step 1 (done for you).** At a 7% markdown, rated AA: $(7\% - 5\%) \times 200 = 4$. The seller posts $4, leaving $5.
>
> **Step 2.** The markdown becomes 8% and the seller is downgraded to A. Find the new call and the shortfall.
>
> **Step 3.** The seller pays all its remaining cash, split in proportion. How much collateral does Bank D now hold in total?
>
> **Step 4.** How much of Bank D's markdown is uncovered?

> [!check]- Answer & Why  
> **Step 2.** Required: $(8\% - 2\%) \times 200 = 12$. New call: $12 - 4 = 8$. Shortfall: $8 - 5 = 3$ billion. Without the downgrade, the requirement would have been only $(8\% - 5\%) \times 200 = 6$, so the lower threshold doubled it.
>
> **Step 3.** Bank D is one quarter of the book. It already held $\frac{1}{4} \times 4 = 1$. Its new call is $\frac{1}{4} \times 8 = 2$, and it receives $\frac{5}{8}$ of that, or 1.25. Total: **$2.25 billion**.
>
> **Step 4.** Markdown: $8\% \times 50 = 4$. Uncovered: $4 - 2.25 = 1.75$ billion. Part of this is the 2% threshold, which was never owed as collateral, and part is the unpaid call.

#### Misconception repair

**"Buying from a large, highly rated firm removes the default risk."**  
It replaces part of one risk with another. You now depend on the seller paying, and on it paying *in the very conditions that hurt your asset*. Size can make matters worse if the firm is large because it sold the same promise to many buyers.

**"A AAA or senior label means the extreme-loss risk is tiny."**  
A high rating mainly speaks to how unlikely loss is judged to be. It does not promise a stable market price or a small loss in a crisis. Super-senior tranches could be marked down heavily while still paying, and those markdowns triggered cash calls.

**"We hedged, so the risk is gone."**  
Bank B still carried counterparty risk and a gap between its loss and the collateral held. The seller carried collateral-cash risk.

**"It was only a cash problem, not a solvency problem."**  
In a panic the two feed each other. Cash shortages force sales, sales lower prices, and lower prices reduce equity and raise further calls. Some assets taken off AIG's hands later recovered enough to earn the Federal Reserve a gain. That does not show AIG could have survived September 2008 unaided. How solvent AIG was at that moment is still debated.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three to five sentences, explain how a protection seller can fail before the protected debt defaults, and why this can endanger the buyer.

> [!check]- Answer & Why  
> A strong answer links these steps: the protected asset is marked down; the contract therefore requires cash collateral; a downgrade can tighten the terms and raise the call; if calls exceed available cash, the seller cannot pay. The buyer then has an uncovered claim and may lose its protection while losses are still growing.
>
> The essential link is that **a change in value becomes a cash demand**. "The CDOs defaulted and AIG had to pay out" misses the mechanism.

> [!question] 2. New case  
> A bank holds a $5 billion senior slice of office-building loans and buys protection on all of it from Harbor Re. Harbor has sold $60 billion of protection, nearly all on similar office-loan slices, and has $3 billion of cash. The threshold is 5% at AA and 1% at A.
>
> So far the markdown has been 4% and nothing has been posted. It now reaches 9% and Harbor is downgraded to A. Assume cash is split in proportion.
>
> Find Harbor's shortfall and the bank's uncovered markdown. Then name the two weaknesses in the hedge.

> [!check]- Answer & Why  
> **Shortfall:** $(9\% - 1\%) \times 60 = 4.8$ billion is due, against $3 billion of cash, so Harbor is short **$1.8 billion**.
>
> **Bank:** it is owed $8\% \times 5 = 0.4$ billion. Harbor can pay $\frac{3}{4.8} = 62.5\%$, so the bank receives $0.25 billion. Its markdown is $9\% \times 5 = 0.45$ billion, so **$0.2 billion is uncovered**.
>
> **Weaknesses:** Harbor's selling is *concentrated*, so one office-market shock triggers all its calls together. The bank also faces *wrong-way risk*, because Harbor weakens exactly when the bank's claim on it grows.

> [!question] 3. Test a proposed fix  
> The bank suggests moving half its protection to Anchor Co, which is also AA and has also mostly sold office-loan protection. Does this solve the problem? What would help more?

> [!check]- Answer & Why  
> It helps only a little. It reduces dependence on one firm's own mistakes, but both sellers are likely to weaken in the same office-market crisis. **Two names are not two independent sources of payment.**
>
> Better options include sellers whose finances depend much less on office property, lower thresholds with frequent collateral posting, limits on exposure to any one seller or shared shock, and more equity at the bank for the risk that remains.
>
> Lower thresholds have a cost. They protect the buyer sooner but make the seller need cash sooner, so check that the seller holds enough.

---

### Retention Anchors

**Core primitives**

- **Concentrated protection selling:** one seller, many large promises tied to the same shock.
- **Collateral-call transmission:** markdown → cash demand → shortfall → buyer exposed.
- **Wrong-way risk:** what you are owed rises as the payer weakens.

**Causal edges**

- Value falls → collateral is due, possibly long before default.
- Seller is downgraded → terms tighten → call grows, even if asset prices stay still.
- Seller cannot pay → buyer's hedge fails → buyer's equity takes further losses.
- Forced sales → lower prices → larger calls.

**Boundary conditions**

- With no interim collateral clause, markdowns create no calls under that contract, but the buyer's claim on the seller can build up unsecured.
- A seller with ample cash and modest, varied exposures may meet its calls, and the chain stops there.
- Collateral already received protects the buyer only up to its amount. Later losses can exceed it.
- A seller whose health is unrelated to the protected asset has much less wrong-way risk, but still some counterparty risk.

**One question to carry forward:** *In the world where this hedge pays the most, will the seller still have the cash?*
