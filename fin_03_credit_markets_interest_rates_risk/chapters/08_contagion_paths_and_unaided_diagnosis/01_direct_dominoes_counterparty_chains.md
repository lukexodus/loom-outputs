## Direct Dominoes: Counterparty Chains

### Advance Organizer

**Goal.** Given a small web of firms that owe each other money, you will write round-by-round rules, predict how far one failure travels, and explain why it stops.

**When to use this.** Use it when one firm fails and others are owed money by it through a loan, a deposit or a hedge. A **counterparty** is the firm on the other side of such a contract.

**What you need first**

- **Leverage:** when equity is thin compared with assets, a small asset loss can wipe it out.
- **What hedges leave behind:** a hedge can create a claim on a counterparty who may not pay.
- **Row rules:** you can write your own formula and apply it one row (or round) at a time.
- **Loss given default:** if you recover 40% of a claim, you lose the other 60%.

**Your learning arc:** one firm's loss → one firm's survival test → repeated rounds → the shape of the whole web.

All firms and numbers here are invented for practice. Amounts are in millions of dollars.

### Entry Prediction

Bank H holds 100 of long-term bonds. It owes 60 to depositors, 20 to Bank C and 10 to Bank D. Its equity is 10.

Interest rates jump by 2 percentage points. The bonds have a modified duration of 8, so they lose roughly $8 \times 2\% = 16\%$, or 16. That exceeds H's equity, so H is insolvent. (The convexity correction trims the estimate, but the loss stays above 10.)

> [!question] Entry Prediction  
> Bank D lent only 10 to H, and D has equity of 12. Even if D got nothing back, it would survive H's failure. **Is D therefore safe?** Decide, and say why.

> [!check]- Answer & Why  
> **Not necessarily.** D may also be owed money by another firm that H's failure knocks over. In the example below, D survives the first hit and fails on the second. Checking only your direct claim on the first failed firm is the naive step that breaks.

### Conceptual Why + Worked Example

#### Step 1: One lender, one loss

We need the single-firm loss first, because every later round just repeats it.

H is wound up in a hurry. Its bonds, worth 84 after the rate shock, fetch only 72 in a quick sale. In this example depositors are paid first (60). That leaves 12 for C and D, who are owed 30. They recover $12/30 = 40\%$.

So C loses $20 \times 0.6 = 12$. C's claim was an **asset**. Its own debts have not changed, so the balance-sheet identity forces the whole 12 out of C's **equity**.

C has equity of only 8. It fails.

The test you just applied is **buffer absorption**: a firm's equity (its buffer) soaks up losses. If the buffer is bigger than the total loss, the firm survives and passes no default loss to its lenders. If the loss reaches or exceeds the buffer, the firm fails.

#### Step 2: Draw who can hurt whom

C also owes money to others, so we need a map. An **exposure network** is a diagram of firms and the amounts they stand to lose on each other.

Here each arrow points **the way a loss travels**, from borrower to lender. So `H → C (20)` means C is owed 20 by H.

```mermaid
flowchart LR
    H["H: fails from rate shock"] -->|20| C["C: equity 8"]
    H -->|10| D["D: equity 12"]
    C -->|15| D
    D -->|10| E["E: equity 9"]
```

#### Step 3: Write the rules

Rules of this model:

1. **Round 0:** name the firm or firms that fail first.
2. **Each new round:** for every survivor, add up its losses on **all** firms that have failed so far.

$$
\text{total loss} = \text{sum of claims on failed firms} \times (1 - \text{recovery fraction})
$$

3. **Failure test:** a firm fails if $\text{total loss} \ge \text{equity}$.
4. **Stop** when a round produces no new failure.

To keep things simple, every failed firm has 40% recovery, losses register at once, and nobody raises new equity.

#### Step 4: Run the rounds

| Firm | Equity | Round 1 (H has failed) | Round 2 (H, C have failed) | Round 3 (H, C, D have failed) |
| --- | --- | --- | --- | --- |
| C | 8 | $20 \times 0.6 = 12$, **fails** | already failed | already failed |
| D | 12 | $10 \times 0.6 = 6$, survives with 6 | $6 + 15 \times 0.6 = 15$, **fails** | already failed |
| E | 9 | 0 | 0 | $10 \times 0.6 = 6$, survives with 3 |

Round 4 adds no failure, so we stop. H, C and D fail. E absorbs its hit and the chain ends there.

This round-by-round spread of failures is a **default cascade**. It travels only while each new loss is large enough to break another buffer.

> [!question] Checkpoint 1  
> Change one number: D's equity is 16 instead of 12. Who fails, and how much buffer do D and E have left?

> [!check]- Answer & Why  
> H and C fail. D's total loss is still 15, which is below 16, so **D survives with 1**. E's claim is on D, which has not failed, so **E keeps all 9**. One stronger buffer protects every firm that could only be reached through it.

#### Step 5: Does spreading exposure make the system safer?

We can now compare whole network shapes. Four banks each have equity of 8 and each lend 30 in total. Recovery is 40%. Assume a bank cannot cancel what it owes a failed bank against what that bank owes it.

- **Pairs:** A and B lend 30 to each other; C and D do the same.
- **Spread:** every bank lends 10 to each of the other three.

```mermaid
flowchart TB
    subgraph P["Pairs: one partner each"]
        A1["A"] <-->|30| B1["B"]
        C1["C"] <-->|30| D1["D"]
    end
    subgraph S["Spread: three partners each"]
        A2["A"] <-->|10| B2["B"]
        A2 <-->|10| C2["C"]
        A2 <-->|10| D2["D"]
        B2 <-->|10| C2
        B2 <-->|10| D2
        C2 <-->|10| D2
    end
```

**Small shock: only A fails at the start.**

- Pairs: B loses $30 \times 0.6 = 18 \ge 8$ and fails. C and D have no claim on A or B. **Total failures: 2.**
- Spread: B, C and D each lose $10 \times 0.6 = 6 < 8$. All three survive. **Total failures: 1.**

**Large shock: A and B both fail at the start.**

- Pairs: C and D still have no claim on either. **Total failures: 2.**
- Spread: C and D each lose $6 + 6 = 12 \ge 8$. Both fail. **Total failures: 4.**

The ranking has flipped. Spreading makes each slice **smaller** but puts slices in **more places**. Small slices get absorbed. Slices that add up past the buffers carry failure everywhere.

> [!question] Checkpoint 2  
> Only A fails, but recovery is 10% instead of 40%. Count the failures in each shape.

> [!check]- Answer & Why  
> **Pairs: 2.** B loses 27 and fails, while C and D are untouched.  
> **Spread: 4.** B, C and D each lose $10 \times 0.9 = 9 \ge 8$. A single initial failure now breaks every buffer. So the size of the shock includes how little you recover, as well as how many firms fail first.

### Faded Example

Recovery is **25%**. Bank K fails.

- L lent K 20. L's equity is 10.
- M lent K 5 and lent L 10. M's equity is 9.
- N lent M 16. N's equity is 14.

> [!question] Fill the blanks
>
> 1. Loss fraction = ____
> 2. Round 1: L loses ____, so it (survives / fails). M loses ____, so it (survives / fails).
> 3. Round 2: M's total loss = ____ + ____ = ____, so it ____.
> 4. Round 3: N loses ____, so it ____.
> 5. The cascade stops because ____.

> [!check]- Answer & Why
>
> 1. $1 - 0.25 = 0.75$. You lose what you do **not** recover.
> 2. L loses $20 \times 0.75 = 15 \ge 10$ and **fails**. M loses $5 \times 0.75 = 3.75 < 9$ and **survives**.
> 3. $3.75 + 7.5 = 11.25 \ge 9$, so M **fails**. Losses accumulate because the first one has already used part of the buffer.
> 4. $16 \times 0.75 = 12 < 14$, so N **survives** with 2.
> 5. N absorbs its loss, so there is no new failure to feed another round.

### Boundary Conditions & Failure Modes

#### When cash runs short before equity does

Return to Checkpoint 1, where D survives with a buffer of 1. Suppose D's claims on H and C are tied up while those firms are wound up. D must pay 8 next week but has only 3 in cash.

To raise the missing 5 at a 20% fire-sale discount, D sells assets carried at 6.25. It loses 1.25. Its buffer goes from 1 to $-0.25$, and **D fails**.

E then loses 6, leaving 3. In a panic, a cash shortage can **create** insolvency, so check the liquid buffer as well as equity.

#### Where the simple rules mislead

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Collateral is held | Using the full claim overstates exposure | Subtract collateral you can actually use, then apply the loss fraction |
| Debts can legally be offset | Treating them separately overstates exposure | Use the net amount |
| Recovery differs between firms | One fraction can understate or overstate a loss | Give each claim its own fraction and rerun |
| Borrower is rated AAA | The rating is read as "my loss will be small" | A rating judges the chance of default; your hit still depends on exposure, recovery and buffer |
| The failed firm was also a **lender** | Its borrowers may be unable to renew their loans | Add a rollover check; the default-loss rule does not capture this |
| Harm arrives with no contract | A firm can suffer without any claim on the failed firm | The network misses it; the next unit takes this up |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Recovery is 50%. Firm P fails.
>
| Lender | Claims | Equity |
| --- | --- | --- |
| Q | 24 on P | 9 |
| R | 10 on P, 16 on Q | 12 |
| S | 12 on R, 6 on Q | 10 |
| T | 20 on S | 12 |
>
> (a) Run the rounds. Who fails, and where does it stop?  
> (b) How does the result change if S has equity of 8?

> [!check]- Answer & Why  
> **(a)**
>
> - Round 1: Q loses 12 and **fails**. R loses 5 and survives.
> - Round 2: R loses $5 + 8 = 13$ and **fails**. S loses 3 and survives.
> - Round 3: S loses $3 + 6 = 9 < 10$ and **survives with 1**.
>
> P, Q and R fail. The cascade stops at S, so T loses nothing.
>
> **(b)** S's loss of 9 now exceeds 8, so S **fails**. In the next round T loses $20 \times 0.5 = 10 < 12$ and survives with 2. The chain reaches one firm further and then stops.

> [!question] Transfer: a hedge as a link in the chain  
> Mill Co has a floating-rate loan of 30 from Bank K. It hedged with a swap. Rates rose, and the swap dealer now owes Mill 14, against which Mill holds 4 of cash collateral. Mill's equity of 5 already counts the swap as an asset. K's equity is 20.
>
> The dealer fails. Recovery is 40% on every unsecured claim.
>
> (a) Do Mill and K survive?  
> (b) How much collateral would Mill have needed to survive?  
> (c) What does this say about "Mill was hedged, so it was safe"?

> [!check]- Answer & Why  
> **(a)** Mill's unprotected claim is $14 - 4 = 10$. It loses $10 \times 0.6 = 6 \ge 5$ and **fails**. K then loses $30 \times 0.6 = 18 < 20$ and **survives with 2**.
>
> **(b)** Let $c$ be the collateral. Survival needs $(14 - c) \times 0.6 < 5$, so $c > 5.67$ (rounded). Collateral works by shrinking the arrow in the network before any failure happens.
>
> **(c)** The swap offset Mill's rate exposure only while the dealer could pay. It added a counterparty exposure. A hedge is an arrow in the network too.

### Retention Anchors

**Decision triggers**

- "A firm just failed": list everyone with a claim on it, then everyone with a claim on **them**.
- "We only have a small exposure to it": check the indirect claims and add all the hits.
- "We are hedged": ask who has to pay, and how much is collateralised.
- "We are diversified across partners": test both a small shock and a large one.

**Invariants**

- Loss = unprotected claim × (1 − recovery fraction).
- Losses accumulate across rounds, with each claim counted once.
- A default loss moves from borrower to lender.
- In this model, the cascade ends when a round creates no new failure. With a finite number of firms, it must end.

**Common error traps**

- Testing each hit separately against equity instead of testing the total.
- Stopping after the first round.
- Passing a failed firm's default loss to its borrowers, who still owe the money.
- Treating "more partners" as automatically safer.
- Treating a positive equity buffer as proof that the firm can pay its bills this week.
