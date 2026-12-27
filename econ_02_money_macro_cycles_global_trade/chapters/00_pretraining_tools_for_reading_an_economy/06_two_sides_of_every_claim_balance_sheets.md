## Two Sides of Every Claim: Balance Sheets

### Advance Organizer

**A real puzzle.** For years Thailand held its currency, the baht, at a nearly fixed price of about 25 baht per US dollar. This kind of arrangement is called a **currency peg**. Many Thai companies borrowed dollars during that time. On 2 July 1997 the peg was abandoned, and by January 1998 one dollar cost more than 50 baht.

Some of those companies became far poorer **without borrowing a single extra dollar**. By the end of this unit you will be able to show how, on paper.

**Goal.** Record a loan, a purchase, or a repayment for *both* parties, so that each party's records still balance.

**You already have (Tubs and Taps).** A *stock* is an amount at one moment, like water in a tub. A *flow* is movement over a period, like water through a tap. Here you will list stocks at one moment, then watch transactions change them.

**Use this procedure when** someone lends, borrows, buys, sells, or repays, or when the value of something owned or owed changes.

> [!question] Entry Prediction  
> Maya has $800 in cash. Sam has $100 in cash and $400 of tools. Neither owes anything. Maya lends Sam $500 in cash.
>
> Right after the loan, how much richer or poorer is each of them? Write down two numbers before opening the answer.

> [!check]- Answer & Why  
> **Neither is richer or poorer. Both changes are $0.**
>
> The tempting answer is "Sam +$500, Maya −$500" because it follows only the cash. But Sam now **owes** $500, which offsets his extra cash. Maya is now **owed** $500, which replaces the cash she gave up. A loan changes *what* each person holds, not *how much* each is worth.

### Conceptual Why + Worked Example

#### Three words

- An **asset** is something of value that you own or are owed: cash, tools, a house, money a friend must pay you.
- A **liability** is something you owe to someone else: a loan to repay, an unpaid bill.
- **Net worth** is what would be left of your assets after subtracting everything you owe.

$$
\text{Net worth} = \text{Assets} - \text{Liabilities}
$$

Rearranged, this gives the rule every sheet obeys:

$$
\text{Assets} = \text{Liabilities} + \text{Net worth}
$$

A **balance sheet** is a list of these three things for one party at one moment. A **T-account** is that list drawn in two columns: assets on the left, liabilities and net worth on the right. The two column totals must be equal.

Sam before the loan:

| Sam's assets |  | Sam's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash | $100 | Liabilities | $0 |
| Tools | $400 | Net worth | $500 |
| **Total** | **$500** | **Total** | **$500** |

Net worth is not a pile of money stored somewhere. It is the **leftover** after the subtraction. Sam's net worth is $500, but he has only $100 in cash.

#### Matching entries across parties

A **claim** is a right to be paid by someone else. Every debt has two ends: the borrower's **liability** and the lender's **asset**. They are one claim seen from two sides, so they appear and change by the same amount. This is what **matching entries** means.

```mermaid
flowchart LR
    subgraph M["Maya, the lender"]
        MC["Asset: cash down 500"]
        ML["Asset: owed by Sam up 500"]
    end
    subgraph S["Sam, the borrower"]
        SC["Asset: cash up 500"]
        SL["Liability: owes Maya up 500"]
    end
    MC -->|"cash moves"| SC
    ML <-->|"same claim, two sides"| SL
```

#### The procedure

1. **Start:** write each party's sheet before the event. *Why: you can only record a change against a starting stock.*
2. **Name what moves:** for each party, what is gained, given up, newly owed, or paid off? *Why: a transaction usually touches two items on each sheet.*
3. **Judge net worth from the story:** did this party get richer or poorer, or only swap one thing for another? *Why: if you simply calculate net worth as the leftover, the sheet will balance even when an entry is wrong.*
4. **Check twice:** each sheet balances, and each debt shows the same amount on both sides.

#### Worked example, event 1: the loan

Maya lends Sam $500 in cash.

| Maya's assets |  | Maya's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash (800 − 500) | $300 | Liabilities | $0 |
| Owed by Sam | $500 | Net worth | $800 |
| **Total** | **$800** | **Total** | **$800** |

| Sam's assets |  | Sam's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash (100 + 500) | $600 | Owes Maya | $500 |
| Tools | $400 | Net worth | $500 |
| **Total** | **$1,000** | **Total** | **$1,000** |

**Why:** Maya swapped cash for a claim. Sam's assets and liabilities both grew by $500, so the leftover did not move.

#### Event 2: a purchase

Sam pays $300 cash for a workbench from Lee, a carpenter. Lee had listed the bench as an asset worth $300 and had nothing else.

| Sam's assets |  | Sam's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash (600 − 300) | $300 | Owes Maya | $500 |
| Tools | $400 | Net worth | $500 |
| Workbench | $300 |  |  |
| **Total** | **$1,000** | **Total** | **$1,000** |

| Lee's assets |  | Lee's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash (0 + 300) | $300 | Liabilities | $0 |
| Workbench (300 − 300) | $0 | Net worth | $300 |
| **Total** | **$300** | **Total** | **$300** |

**Why:** each side swapped one asset for another of equal recorded value. No one owes anything new. Maya is not part of this event, so her sheet is untouched.

#### Event 3: a repayment

Sam pays Maya $200 of what he owes.

| Maya's assets |  | Maya's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash (300 + 200) | $500 | Liabilities | $0 |
| Owed by Sam (500 − 200) | $300 | Net worth | $800 |
| **Total** | **$800** | **Total** | **$800** |

| Sam's assets |  | Sam's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash (300 − 200) | $100 | Owes Maya (500 − 200) | $300 |
| Tools | $400 | Net worth | $500 |
| Workbench | $300 |  |  |
| **Total** | **$800** | **Total** | **$800** |

**Why:** repaying is not a loss. Sam gives up $200 of cash and also sheds $200 of debt. Maya receives $200 of cash and gives up $200 of her claim.

#### What does change net worth?

Net worth changes when assets and liabilities do **not** move by the same net amount. Suppose a customer pays Sam $50 cash for a finished repair. Sam's cash and net worth each rise $50. The customer's cash and net worth each fall $50, because the customer now has a working bike but no asset for the repair work that we record here. A broken tool or a gift would also change net worth.

#### Is your bank account a box of your cash?

Ana hands $100 in notes to her bank, and the bank adds $100 to her account.

| Party | Asset change | Liability change | Net worth change |
| --- | --- | --- | --- |
| Ana | Cash −$100; owed by bank +$100 | None | $0 |
| Bank | Cash +$100 | Owes Ana +$100 | $0 |

The notes are now **the bank's asset**, mixed with its other cash. They are not held in a box with Ana's name on it. The number in her account records **what the bank owes her**. It is her asset and the bank's liability: matching entries again.

### Faded Example

> [!question] Fill the blanks  
> Noor has $250 cash and owes nothing. Ben has $50 cash and an oven he lists at $400, and owes nothing.
>
> **Event A:** Noor buys the oven for $400. She pays $100 now and will pay $300 later.
>
> **Noor after A (done for you)**
>
| Assets |  | Liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash | $150 | Owes Ben | $300 |
| Oven | $400 | Net worth | $250 |
| **Total** | **$550** | **Total** | **$550** |
>
> **1. Ben after A (your turn)**
>
| Assets |  | Liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash | ____ | Liabilities | ____ |
| Owed by Noor | ____ | Net worth | ____ |
| Oven | ____ |  |  |
| **Total** | ____ | **Total** | ____ |
>
> **2. Event B:** Noor pays Ben $100 of what she owes. Write both new sheets.

> [!check]- Answer & Why  
> **1. Ben after A:** cash $150, owed by Noor $300, oven $0, total $450. Liabilities $0, net worth $450, total $450.
>
> His net worth is unchanged: he gave up a $400 oven and received $100 cash plus a $300 claim. The claim equals Noor's liability.
>
> **2. After B**
>
| Party | Assets | Liabilities | Net worth |
| --- | --- | --- | --- |
| Noor | Cash $50 + oven $400 = $450 | $200 | $250 |
| Ben | Cash $250 + owed by Noor $200 = $450 | $0 | $450 |
>
> **Why:** the repayment shrinks Noor's cash and debt together. For Ben it turns part of a claim into cash. Neither net worth moves.

### Boundary Conditions & Failure Modes

- **Balancing does not prove you are right.** If Sam records the $500 loan as cash +$500 and net worth +$500, his sheet balances but is wrong. The missing debt shows up when you compare it with Maya's sheet.
- **Not every asset has a matching liability.** A claim on someone does. A bicycle you own does not: nobody owes it to you.
- **A sale can change net worth.** If Lee had listed the bench at $200 and sold it for $300, Lee's net worth would rise by $100. In this unit, the buyer records a purchase at the price paid, and the seller removes the value previously listed.
- **Values can change with no transaction.** If a house or a foreign currency changes price, net worth can change while nobody pays anyone.
- **Use one unit.** You cannot add dollars to baht. Convert first, at the exchange price on the date of the sheet.
- **Net worth can be negative.** This happens when liabilities exceed assets. The equation still holds, with a minus sign.
- **The sheet does not say whether payment will happen.** It records what is owed. Judging how likely payment is, or how that differs between a household and a government, needs more than this bookkeeping.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Starting sheets, with no liabilities:
>
> - Tomas: $1,500 cash.
> - Uma: $200 cash.
> - Vic: a scooter listed at $500.
>
> In order: (1) Tomas lends Uma $1,000 in cash. (2) Uma buys Vic's scooter for $700 cash. (3) Uma repays Tomas $250.
>
> Write each person's final sheet. Whose net worth changed, and at which event? Then answer a friend who says, "A debt only shows up for the person who owes it."

> [!check]- Answer & Why
>
| Party | Final assets | Final liabilities | Final net worth |
| --- | --- | --- | --- |
| Tomas | Cash $750 + owed by Uma $750 = $1,500 | $0 | $1,500 |
| Uma | Cash $250 + scooter $700 = $950 | Owes Tomas $750 | $200 |
| Vic | Cash $700 | $0 | $700 |
>
> Only **Vic's** net worth changed: it rose $200 at event 2, because he sold something listed at $500 for $700. The loan and repayment were swaps for Tomas and Uma. Uma's purchase was a swap too, under the rule that she records the scooter at the price paid.
>
> **Reply to the friend:** Uma's $750 liability is also Tomas's $750 asset. Leave it off his sheet and $750 of what he is worth disappears.

> [!question] Transfer: when a peg breaks  
> A simplified Thai property company owns buildings worth 3,000 million baht. It owes a US bank $80 million. It has no other assets or debts.
>
> The exchange price moves from 25 to 50 baht per dollar. Hold the baht value of the buildings fixed. No money changes hands.
>
> 1. Find the company's net worth in baht before and after.
> 2. What happens to the dollar amount on the US bank's sheet?

> [!check]- Answer & Why
>
| Company (million baht) | At 25 per dollar | At 50 per dollar |
| --- | --- | --- |
| Assets: buildings | 3,000 | 3,000 |
| Liability: $80 million owed | 2,000 | 4,000 |
| Net worth | **+1,000** | **−1,000** |
>
> **1.** The baht price of a dollar rose 100%, so the debt measured in baht rose 100%. The assets did not rise with it, and net worth fell by 2,000 million baht.
>
> **2.** The bank is still owed **$80 million**. In dollars, the matching claim has the same size as before. In baht, both the claim and the debt are now 4,000 million, so the entries still match.
>
> The bank may now doubt that it will be paid in full, but that is a separate judgment about the claim's value. The key mechanism is a **currency mismatch**: owning things valued in one currency while owing in another.

### Retention Anchors

**Decision triggers**

- Someone lends or borrows: record a claim on **both** sheets.
- Someone repays: shrink the cash and the claim on both sheets.
- Someone buys or sells: track what each gives up and receives.
- A price or exchange price moves: revalue what is affected, then recompute net worth.

**Invariants**

- On every sheet, Assets = Liabilities + Net worth.
- Every debt is a liability for one party and an equal asset for another.
- Swapping things of equal value leaves net worth unchanged.

**Error traps**

- "More cash means richer." Check what is now owed.
- "Repaying makes me poorer." The debt shrinks along with the cash.
- "It balances, so it is correct." Compare with the other party's sheet and with the story.
- "My account holds my cash." It records what the bank owes you.
