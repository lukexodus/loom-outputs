## Posting a Multi-Party Sale through Its Whole Life

### Advance Organizer

A marketplace receives a webhook saying a ₱1,000.00 card charge succeeded. The handler records ₱1,000.00 as cash in the bank and ₱1,000.00 as the platform's sales. The bank statement shows nothing. Later ₱965.00 arrives, and ₱850.00 of the sale belonged to a seller all along.

**Goal.** Record one sale from charge to payout, and after every step read **who still owes whom**.

**Refreshers.**

- A payment provider is the company that charges the buyer's card for you, answers your HTTP requests, and later calls your webhook to report what happened.
- A journal entry is a set of posting lines that sum to zero in each currency, with debits positive and credits negative.

**When this applies.** Use it whenever money passes through a middle party before reaching its owner: marketplaces, ticketing, delivery apps, or a system collecting fees for another office.

**The case.** This unit reuses the one-order marketplace idea from Chapter 1 with these figures:

| Term | Amount | Centavos |
| --- | --- | --- |
| Buyer pays | ₱1,000.00 | 100000 |
| Seller's share | ₱850.00 | 85000 |
| Platform's commission (its cut) | ₱150.00 | 15000 |
| Provider's processing fee, paid by the platform | ₱35.00 | 3500 |

Assumptions: one currency, no taxes, the platform only arranges the sale between buyer and seller, and the webhook has already been checked as genuine.

> [!question] Entry Prediction  
> A developer records this when the charge succeeds: debit bank 100000, credit sales revenue 100000. The same afternoon the seller is paid: debit expense 85000, credit bank 85000. Both entries sum to zero. Which statements in these books are false?

> [!check]- Answer & Why
>
> - **The bank balance is false.** A successful charge is not cash in your bank. At Stripe, for example, a card payment, less Stripe's fee, sits in a pending balance until settlement, and pending funds cannot be withdrawn or spent. The afternoon payout would use other money, or fail.
> - **The revenue is false.** The platform earned ₱150.00, not ₱1,000.00.
> - **A debt is missing.** Between the charge and the payout, nothing says the seller is owed ₱850.00.
> - **The ending is false.** The books show ₱150.00 left in the bank. The real figure is ₱965.00 − ₱850.00 = ₱115.00, because the ₱35.00 fee was never recorded.  
>   [edge-docs.stripe.com](https://edge-docs.stripe.com/payments/balances)[docs.stripe.com](https://docs.stripe.com/payments/balances?locale=en-US)  
>   Zero-sum passed every time. It proves an entry is balanced, not that it is true.

### Conceptual Why + Worked Example

#### Three new accounts

**Provider receivable** (also called a **clearing account**) is an asset: money the provider has collected for you and not yet delivered. It fills when a charge succeeds and empties when the money reaches your bank. *Clearing* means the money is only passing through.

**Seller payable** is a liability: money you owe a particular seller. It answers the Chapter 2 question "whose value is it?" the same way a user wallet does.

**Platform fee revenue and provider cost** are two separate accounts. Revenue records what you earned (the ₱150.00 commission). The expense records what the provider consumed to process the sale (₱35.00). Keeping them apart shows both numbers, instead of only a blurred ₱115.00.

#### The procedure

At each event, ask:

1. **Did money actually enter or leave our bank?** Touch the bank account only if yes.
2. **Did someone's claim change?** Adjust the receivable or a payable.
3. **Did we earn or use up something?** Adjust revenue or expense.
4. **Do the lines sum to zero?**
5. **Read the balances:** who is still owed?

#### Where money moves and where records are made

```mermaid
sequenceDiagram
    participant B as Buyer
    participant P as Payment provider
    participant PB as Platform bank
    participant S as Seller bank
    participant L as Our ledger
    B->>P: Card charge of PHP 1,000.00
    P-->>L: Report that charge succeeded
    Note over L: E1 records the sale
    P-->>L: Report of PHP 35.00 fee
    Note over L: E2 records the fee
    P->>PB: Settlement of PHP 965.00
    Note over L: E3 records cash received
    PB->>S: Payout of PHP 850.00
    Note over L: E4 records the payout
```

Solid arrows move money. Dashed arrows only carry information. **Settlement** is the provider's money becoming yours to use; in this example it ends with a deposit to your bank. A **payout** is you sending a seller their share. Timing varies by provider and country. In Stripe's US example, a Monday card payment becomes available on Wednesday. [docs.stripe.com](https://docs.stripe.com/payments/balances?locale=en-GB)

#### The four entries

**E1: the charge is confirmed.** No bank money moved. The provider now owes us, we owe the seller, and we earned a commission.

| Account | Signed centavos | Why |
| --- | --- | --- |
| `asset:receivable:provider` | +100000 | Provider holds the buyer's payment |
| `liability:payable:seller` | −85000 | Seller's share is a debt |
| `revenue:platform_fee` | −15000 | Only our commission is earned |

**E2: the fee is known.** The provider will keep ₱35.00, so it owes us less.

| Account | Signed centavos | Why |
| --- | --- | --- |
| `expense:provider_fee` | +3500 | Cost of processing |
| `asset:receivable:provider` | −3500 | Less will arrive |

**E3: the bank shows the deposit.** One asset turns into another. Nothing new is earned.

| Account | Signed centavos | Why |
| --- | --- | --- |
| `asset:bank` | +96500 | Cash arrived |
| `asset:receivable:provider` | −96500 | Provider has delivered |

**E4: the payout is confirmed as sent.** We pay a debt. This is not an expense, because the ₱850.00 was never our income.

| Account | Signed centavos | Why |
| --- | --- | --- |
| `liability:payable:seller` | +85000 | Debt is cleared |
| `asset:bank` | −85000 | Cash left |

#### Reading who is still owed

These are derived balances for this order only, in centavos.

| Account | After E1 | After E2 | After E3 | After E4 |
| --- | --- | --- | --- | --- |
| Bank | 0 | 0 | +96500 | +11500 |
| Provider receivable | +100000 | +96500 | 0 | 0 |
| Seller payable | −85000 | −85000 | −85000 | 0 |
| Fee revenue | −15000 | −15000 | −15000 | −15000 |
| Provider cost | 0 | +3500 | +3500 | +3500 |

| After | Provider owes us | We owe the seller |
| --- | --- | --- |
| E1 | ₱1,000.00 | ₱850.00 |
| E2 | ₱965.00 | ₱850.00 |
| E3 | nothing | ₱850.00 |
| E4 | nothing | nothing |

Check with the accounting equation after E2: assets ₱965.00 = liabilities ₱850.00 + revenue ₱150.00 − expense ₱35.00. After E4, the ₱115.00 in the bank equals ₱150.00 − ₱35.00.

#### The same example as code

TypeScript's `number` is a binary floating-point type, so money here uses `bigint`, an exact integer. Never use floating point for currency arithmetic.

```ts
type Line = { account: string; amount: bigint }; // centavos: debit +, credit −
type Entry = { memo: string; currency: "PHP"; lines: Line[] };

const journal: Entry[] = []; // only ever appended to

function record(memo: string, lines: Line[]): void {
  const total = lines.reduce((sum, l) => sum + l.amount, 0n);
  if (total !== 0n) throw new Error(`${memo} is off by ${total}`);
  journal.push({ memo, currency: "PHP", lines });
}

const balance = (account: string): bigint => // derived, never stored
  journal
    .flatMap((e) => e.lines)
    .filter((l) => l.account === account)
    .reduce((sum, l) => sum + l.amount, 0n);

const line = (account: string, amount: bigint): Line => ({ account, amount });
const RECEIVABLE = "asset:receivable:provider";
const SELLER = "liability:payable:seller";

record("E1 sale", [line(RECEIVABLE, 100000n), line(SELLER, -85000n),
                   line("revenue:platform_fee", -15000n)]);
record("E2 fee", [line("expense:provider_fee", 3500n), line(RECEIVABLE, -3500n)]);
record("E3 settlement", [line("asset:bank", 96500n), line(RECEIVABLE, -96500n)]);
record("E4 payout", [line(SELLER, 85000n), line("asset:bank", -85000n)]);

console.log(balance("asset:bank")); // 11500n
```

A stored `balance` column that you overwrite would destroy the history that explains each figure, and read-then-write code on it can lose updates. Here every figure can be traced to its lines.

### Faded Example

A ticketing platform sells a ticket with a donation:

- The buyer pays ₱2,500.00.
- The organizer's share is ₱2,100.00.
- A ₱150.00 donation is collected to pass on to a charity.
- The platform's service fee is ₱250.00.
- The provider's fee of ₱90.00 is paid by the platform.
- The provider settles the net amount. The organizer is then paid; the charity is not yet paid.

> [!question] Fill in E2 to E4, then say who is owed  
> **E1 (done for you):** receivable +250000; organizer payable −210000; charity payable −15000; fee revenue −25000.
>
> **E2 (fee):** `expense:provider_fee` ____ ; ____________ ____
>
> **E3 (settlement):** `asset:bank` ____ ; ____________ ____
>
> **E4 (organizer payout):** ____________ ____ ; `asset:bank` ____
>
> **Read:** bank = ____ . Who does the platform still owe, and how much?

> [!check]- Answer & Why
>
> - **E2:** expense +9000; receivable −9000. The provider will deliver less, and the platform bears that cost.
> - **E3:** bank +241000; receivable −241000. The receivable empties: 250000 − 9000 − 241000 = 0.
> - **E4:** organizer payable +210000; bank −210000. This clears a debt, so it is not an expense.
> - **Read:** bank = 31000 (₱310.00). The charity is owed ₱150.00.
>
> Only ₱160.00 of the bank balance is the platform's own result (₱250.00 − ₱90.00). The other ₱150.00 belongs to the charity, even though it sits in your account. The donation gets its own payable because it is someone else's value.

### Boundary Conditions & Failure Modes

#### When the entries change shape

**The fee is not known yet.** With Stripe's asynchronous capture, the record holding the fee details may be empty right after confirmation, and a later `charge.updated` event signals that it is available. Record E1 now and E2 when the fee is reported. Do not guess it. [docs.stripe.com](https://docs.stripe.com/payments/payment-intents/asynchronous-capture-automatic-async)

**The contract puts the fee on the seller.** E2 debits the seller payable 3500 instead of an expense. The seller is then owed ₱815.00.

**The platform is the real seller.** The revenue rule depends on the platform's role. Under the IFRS 15 accounting standard, a principal reports gross amounts, while an agent reports only its fees or commissions. A principal is, roughly, the party that controls the goods before the customer gets them. In that case revenue would be ₱1,000.00 and the supplier's ₱850.00 a cost. Which role applies is an accounting judgment to confirm with an accountant. [ifrscommunity](https://ifrscommunity.com/?p=2395)

**The provider pays gross and bills fees separately.** Settlement is then ₱1,000.00, and the fee becomes a debt to the provider until you pay it.

#### When the records go wrong

**The webhook arrives twice.** E1 and E2 are recorded twice, but one settlement arrives:

| After settlement | Correct | With duplicate |
| --- | --- | --- |
| Provider receivable | 0 | +96500 |
| Seller payable | −85000 | −170000 |

Every entry still sums to zero. The leftover receivable is your warning, and it appears only when settlement is compared with it. That is detection, not prevention.

**The process crashes before recording the charge.** This is the crash window: the buyer is charged and your ledger says nothing. When the ₱965.00 arrives and E3 is recorded, the receivable reads −96500. A receivable below zero here means money arrived that you never recorded as due. Find the missing sale; do not relabel the difference as revenue.

**You pay before settlement.** The books will accept E4 before E3. The receivable is still positive while the bank has dropped, so you have advanced other money. Make that a deliberate policy or block it.

#### Two payout workers under READ COMMITTED

| Step | Worker A | Worker B |
| --- | --- | --- |
| 1 | Reads owed: ₱850.00 |  |
| 2 |  | Reads owed: ₱850.00 |
| 3 | Sends payout, records E4, commits |  |
| 4 |  | Sends payout, records E4, commits |

The seller receives ₱1,700.00 and the payable reads +85000, meaning the seller now owes you. Appending entries keeps both facts, but it does not stop the double-spend. This is write skew: each worker acted on a read that the other one invalidated.

PostgreSQL's `SERIALIZABLE` level can abort one of the database transactions, but an abort cannot recall money already sent. Safe payout ordering needs more than this unit's entries.

#### Why not one big transaction with the provider?

**Two-phase commit** means every participant first promises it can commit, then all commit together. Your database transaction cannot include a card network or a bank transfer this way. [Inference] The HTTP payment APIs considered here offer no "prepare" step your database can coordinate. Plan for partial failure: record what you have evidence for, then compare.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: food delivery  
> A customer pays ₱640.00. The restaurant's share is ₱480.00, the rider's is ₱90.00, and the platform's commission is ₱70.00. The provider's ₱22.40 fee is paid by the platform, which only arranges the order. The provider settles the net amount. The restaurant is then paid; the rider is not.
>
> Write all entries in signed centavos. Give each final balance and say who is owed.

> [!check]- Answer & Why
>
| Entry | Lines |
| --- | --- |
| E1 sale | receivable +64000; restaurant payable −48000; rider payable −9000; revenue −7000 |
| E2 fee | provider cost +2240; receivable −2240 |
| E3 settlement | bank +61760; receivable −61760 |
| E4 payout | restaurant payable +48000; bank −48000 |
>
> **Final:** bank +13760; receivable 0; restaurant 0; rider −9000; revenue −7000; cost +2240.
>
> The rider is owed ₱90.00. The remaining ₱47.60 is the platform's result (₱70.00 − ₱22.40). Each party needs a separate payable, because one combined "payouts due" figure could not say who is owed.

> [!question] Transfer: the deposit is short  
> You recorded two sales and their fees. Order A is the ₱1,000.00 case. Order B is ₱400.00 with a ₱14.00 fee. Only ₱965.00 reaches the bank.
>
> What does the receivable read? What can you conclude, what can you not conclude, and should you post an entry to make it zero?

> [!check]- Answer & Why  
> Before the deposit, the receivable is 96500 + 38600 = 135100. After recording 96500 received, it reads **+38600**.
>
> **You can conclude** that your books expect ₱386.00 more from the provider.
>
> **You cannot conclude** why. Order B may simply not have settled yet, the provider may be holding it, or your entry for B may be wrong. A matching amount is a clue, not proof. Check the provider's itemized records to see which charges the deposit covered; Stripe, for instance, says its balance records can be used to reconcile (match item by item) transactions and payouts against a bank account.  
> [edge-docs.stripe.com](https://edge-docs.stripe.com/payments/balances)  
> **Do not force it to zero.** No new event has happened, and clearing the figure would hide an open claim. Unless your policy allows advancing money, hold B's seller payout until the cash arrives.

### Retention Anchors

**Decision triggers**

| Event | Entry shape |
| --- | --- |
| Charge confirmed | Receivable up; payables and fee revenue up |
| Fee reported | Cost up (or seller payable down); receivable down |
| Deposit seen | Bank up; receivable down |
| Payout confirmed | Payable down; bank down |

**Invariants**

- Every entry sums to zero in each currency.
- After complete settlement, that sale's receivable is zero.
- A fully paid seller's payable is zero, and it should never go above zero in this workflow.

**Error traps**

- "The charge succeeded, so we have the cash." You have a claim on the provider.
- "The buyer paid ₱1,000.00, so we earned ₱1,000.00." As an agent, you earned the commission.
- "It balances, so it is right." Duplicates and missing sales can balance perfectly.
- "The split will always come out exact." These figures were chosen to. The next unit deals with splits that do not.

**Sources checked:** [Stripe: balances and settlement time](https://docs.stripe.com/payments/balances) · [Stripe: asynchronous capture](https://docs.stripe.com/payments/payment-intents/asynchronous-capture-automatic-async) · [IFRS Community: principal versus agent](https://ifrscommunity.com/?p=2395). Stripe is an example provider, so confirm timing and fee reporting with whichever provider you use.
