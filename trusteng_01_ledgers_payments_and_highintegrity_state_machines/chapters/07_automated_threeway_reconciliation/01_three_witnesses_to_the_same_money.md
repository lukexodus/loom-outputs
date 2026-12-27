## Three Witnesses to the Same Money

> **[Inference] This label covers the whole unit.** The shop, amounts, fee rates and weekdays are invented for teaching. The design rules are my reasoning from that example. Cited statements come from Stripe's documentation and describe Stripe only.

### Advance Organizer

You can already record a sale as a balanced journal entry, block duplicate webhooks, and survive a crash between two steps. Those controls **prevent** mistakes. This unit starts on how to **detect** the ones that get through, including mistakes made outside your system.

The tool is **reconciliation**: comparing records of the same money that different parties keep.

**What you need first, and why:**

- **A balanced entry** (debit positive, credit negative, lines sum to zero), because your ledger is one of the records being compared.
- **Provider receivable**, the account for money the payment provider owes you but has not yet sent, because it links a sale to a bank deposit.
- **From "Posting a Multi-Party Sale through Its Whole Life":** each event in a sale's life gets its own new balanced entry, and old entries are never edited.

A **payout** is a transfer the provider makes from the money it holds for you into your bank account.

> [!question] Entry Prediction  
> On Monday a buyer pays USD 100.00 on your marketplace. Your ledger records it and balances. What do you expect to see on your **bank statement**?
>
> (a) USD 100.00 on Monday  
> (b) USD 100.00 a few days later  
> (c) Something else. Say what.

> [!check]- Answer & Why  
> **(c)** in this unit's setup. The provider keeps its fee, waits before paying out, and sends one deposit covering several sales. No line for USD 100.00 ever appears. That is normal, and the rest of the unit explains how to tell normal differences from real trouble.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One Monday, three sales

This extends the running marketplace order, where one payment is shared among several parties. Your platform keeps 10%, the seller gets 90%, and the provider charges you a fee. Assume the provider tells you that fee when it confirms the payment. All amounts are in **cents** (minor units), currency USD.

| Order | Buyer paid | Provider fee | Net owed to you | Seller share | Platform fee |
| --- | --- | --- | --- | --- | --- |
| A | 10,000 | 320 | 9,680 | 9,000 | 1,000 |
| B | 4,000 | 146 | 3,854 | 3,600 | 400 |
| C | 6,000 | 204 | 5,796 | 5,400 | 600 |

**Worked entry for order A:**

| Account | Amount | Why this line exists |
| --- | --- | --- |
| Provider receivable | +9,680 | The provider now owes you this |
| Provider cost | +320 | The fee is your expense |
| Seller payable | −9,000 | You owe the seller this |
| Platform fee revenue | −1,000 | You earned this |

Check: $9680 + 320 - 9000 - 1000 = 0$.

Nothing here says money is in your bank. It says the provider **owes** it.

#### Step 2: Who else saw it?

Picture three witnesses. Each holds a differently shaped slip of paper about the same money.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Three clerks on a timeline. The Monday ledger slip splits a sale among parties, the Tuesday provider slip lists items with fees removed, and the Thursday bank slip is a single combined deposit.](Attachments/ch07_it01_v1.jpg)
*Same money, three slips: your ledger shows who is owed what, the provider report shows fees and payouts, the bank shows only what arrived.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

The witness picture breaks in one place. A human witness can reflect and explain. These are only records, and they say exactly what was written into them.

| Witness | Who writes it | What it knows here | When (invented) | What it cannot tell you |
| --- | --- | --- | --- | --- |
| **Your ledger** | Your code | Orders, who is owed what, expected fee | Monday | Whether money reached the bank; anything your code never heard about |
| **Provider report** (the provider's list of what it processed) | The provider | Each payment, its fee, its net, which payout holds it | Tuesday | How you split the money; what your bank actually credited |
| **Bank statement** | Your bank | A date, an amount, a short description | Thursday | Which orders, fees or sellers are inside |

On Thursday the bank shows **one** deposit of 19,330, which is $9680 + 3854 + 5796$.

For a real provider, Stripe offers a report that ties bank payouts to the batches of payments behind them. [docs.stripe.com](https://docs.stripe.com/reports/payout-reconciliation?locale=en-US)

#### Step 3: The same facts over time

```mermaid
sequenceDiagram
    participant Buyers
    participant Provider
    participant Platform as Your ledger
    participant Bank as Your bank
    Note over Buyers,Bank: Monday
    Buyers->>Provider: Pay orders A, B and C
    Provider->>Platform: Webhook for each payment
    Platform->>Platform: Post one balanced entry per sale
    Note over Buyers,Bank: Tuesday
    Provider->>Platform: Report with fees, nets and payout
    Note over Buyers,Bank: Thursday
    Provider->>Bank: One payout of USD 193.30
    Bank->>Platform: Statement shows one deposit
    Note over Platform: All three can now be compared
```

When you see the deposit on the bank statement, you post one more entry:

| Account | Amount |
| --- | --- |
| Cash at bank | +19,330 |
| Provider receivable | −19,330 |

The receivable for these three sales is now $19330 - 19330 = 0$. The provider owes you nothing more for them.

> [!question] Checkpoint 1  
> Which witness can tell you that order A's seller is owed USD 90.00? Which can tell you the money has arrived?

> [!check]- Answer & Why  
> Only **your ledger** holds the seller's share in this setup, because the split is your business rule. Only the **bank statement** is direct evidence of arrival, because the bank is the party that holds your account.

#### Step 4: Now the general rules

**Independent sources** are records of the same money produced by different parties or by separate paths, so that a mistake in one is not automatically copied into the others.

A **three-way match** checks that the ledger, the provider report and the bank statement agree about the same money. For this payout:

$$
\underbrace{\text{ledger receivable for A, B, C}}_{19{,}330} = \underbrace{\text{report nets in the payout}}_{19{,}330} = \underbrace{\text{bank deposit}}_{19{,}330}
$$

It also checks each payment between ledger and report: amount, fee and net. Because these are whole cents, compare for exact equality, never "close enough". Pairing the right lines reliably is work for later units.

**Settlement lag** is the delay between a payment and the money landing in your bank. In our story it is Monday to Thursday. For most payouts on Stripe's platform product, the whole cycle runs to several days. [docs.stripe.com](https://docs.stripe.com/connect/payouts-connected-accounts.md)

An **expected disagreement** has two things you can state in advance:

1. **A reason** that comes from how the sources work: one is later, or records a different shape.
2. **A way it will close**: a date by which it disappears, or exact arithmetic that explains it.

If you cannot state both, treat it as a problem to investigate.

### First-Principles Mechanism & Misconceptions

#### Why the sources differ at all

Your database transaction can make your own rows change together. It cannot include the provider's books or the bank's books, and two-phase commit needs every participant to support it. So the three records are written separately, at different moments. Between those moments they differ.

#### Why three and not two

| Compare only | Can reveal | Cannot reveal |
| --- | --- | --- |
| Ledger with report | A payment you never recorded, recorded twice, or recorded wrongly | Whether the money reached your bank |
| Report with bank | Money the provider listed that did not arrive as stated | Whether your books are right |
| Ledger with bank | Whether recorded cash equals deposits overall | Which order explains a difference, because the bank has no order detail here |

The report acts as the **bridge**: it has order-level detail like your ledger and payout totals like your bank.

#### Misconception 1: "If our ledger balances, reality agrees with it"

> [!question] Predict  
> Order B's webhook never arrives, so no entry for B is posted. Does your trial balance (the check that all lines sum to zero) fail?

> [!check]- Answer & Why  
> **Refute:** No. A missing entry removes a set of lines that summed to zero, so the total is still zero. Posting order A twice also leaves it at zero.
>
> **Repair:** Zero-sum proves each recorded entry is internally consistent. It says nothing about whether the right entries exist. Here the report would list B's payment while your ledger has none, and the bank would hold 3,854 more than your ledger's receivable explains.

#### Misconception 2: "The provider's report shows what reached our bank"

> [!question] Predict  
> The provider says the payout of 19,330 is paid. May you post "Cash at bank +19,330" on that alone?

> [!check]- Answer & Why  
> **Refute:** No. Stripe documents that a payout can first appear as paid and later turn out to have failed. Its payout report also files each payout under the expected arrival date rather than the day the bank records it.  
> [docs.stripe.com](https://docs.stripe.com/api/payouts)[docs.stripe.com](https://docs.stripe.com/reports/payout-reconciliation?locale=en-GB)  
> **Repair:** The report is the provider's account of what it processed and sent. Post cash at bank from **bank** evidence. Until then the amount stays in Provider receivable.

#### Where the method stops

- **Agreement is not proof of correctness.** If your code gave order A's seller 9,500 and the platform 500, the entry still balances and all three witnesses still agree on 9,680. Check the split against the agreed terms separately.
- **Independence can be partial.** Your ledger entry was triggered by the provider's webhook. An error in the provider's own data could appear in both. A ledger that is filled in *from the report* is worse: comparing them compares a copy with its original.
- **Your setup sets what is expected.** If a provider reveals fees only in its report, your first entry cannot include them, and that gap is expected until you post the fee.

### Contrasting Cases

| Case | What you see | Verdict | Reason |
| --- | --- | --- | --- |
| **1. Later** | Tuesday: ledger has A, B, C; bank shows nothing | Expected | Payout is due Thursday |
| **2. Different shape** | Ledger says A was 10,000; bank has only 19,330 | Expected | Fee removed and sales combined: $9680+3854+5796$ |
| **3. Overdue** | The following Monday: report shows the payout, bank still shows nothing | Investigate | The expected date has passed |
| **4. Wrong figure** | Thursday: bank shows 15,476, and nothing explains the gap | Investigate | 3,854 is missing; the amount hints at B but does not prove it |
| **Non-example** | Your ledger agrees with a sales report exported from your own database | Proves little | Both come from the same records, so they share the same mistakes |

Cases 1 and 3 look identical on the screen: money listed, none in the bank. The **date** separates them.

#### Faded example: finish the second payout

> [!question] Fill the blanks  
> Two more sales go into the next payout.
>
| Order | Buyer paid | Provider fee | Net | Seller share | Platform fee |
| --- | --- | --- | --- | --- | --- |
| D | 2,000 | 88 | ___ | 1,800 | 200 |
| E | 8,000 | 262 | ___ | 7,200 | 800 |
>
> 1. Write D's four ledger lines.
> 2. What single deposit should the bank show?
> 3. Which entry do you post when it arrives?

> [!check]- Answer & Why  
> Nets: D is $2000 - 88 = 1912$, E is $8000 - 262 = 7738$.
>
> 1. Provider receivable +1,912; Provider cost +88; Seller payable −1,800; Platform fee revenue −200. The sum is zero.
> 2. $1912 + 7738 = 9650$. The bank receives nets, because the fees were kept back.
> 3. Cash at bank +9,650; Provider receivable −9,650. This moves the claim on the provider into actual cash, using bank evidence.

### Exit Check (Unassisted Production)

Answer each without looking back. If one is hard, return to the step named in its answer.

> [!question] 1. Mechanism  
> Explain to a colleague why a ledger can balance perfectly and still disagree with the bank.

> [!check]- Answer & Why  
> Balancing only tests that the lines inside recorded entries sum to zero. It cannot test whether an event was missed, repeated, or given the wrong total, or whether money moved outside your system. That takes evidence from another source. *(Review: Misconception 1.)*

> [!question] 2. Discrimination  
> Expected or investigate? State the reason and how it would close.
>
> (i) A sale made ten minutes ago is absent from a report that is published daily.  
> (ii) The report shows a fee of 350 for a payment where your ledger recorded 320.  
> (iii) The bank shows one deposit where your ledger shows forty sales.

> [!check]- Answer & Why  
> (i) **Expected:** the report has not had a chance to include it. It should appear by the next publication.  
> (ii) **Investigate:** both describe the same payment's fee, and neither delay nor combining explains a difference of 30.  
> (iii) **Expected in shape**, provided the report shows that those sales form that payout and their nets total the deposit exactly. Without that, it is not yet explained. *(Review: Step 4.)*

> [!question] 3. Transfer  
> An event-ticket app collects through a mobile-wallet provider. The provider sends a report each night and pays the app's bank once a week, after fees. Organizers receive the ticket price minus the app's commission. Name the three witnesses, what each knows and when, two expected disagreements, and one that is not.

> [!check]- Answer & Why
>
> - **Ledger:** buyer, ticket, organizer's share, commission; written when the app processes the payment.
> - **Provider report:** payments, fees, payouts; available that night.
> - **Bank statement:** the weekly deposit; available when the bank records it.
>
> **Expected:** today's sales are not yet in the report; the bank shows nothing until the weekly payout and then one net total. **Not expected:** a payment in the report that has no ledger entry after your processing and retries should have finished. A ticket holder may have paid and received nothing.

> [!question] 4. Spiral link  
> In order A, the amounts are 9,000 to the seller, 1,000 to the platform and 320 to the provider. Which of these can the outside witnesses check in this setup?

> [!check]- Answer & Why  
> The **320** fee can be checked against the report, and the bank confirms the combined net. The **9,000 and 1,000** split is known only to your system. Posting each life event as a balanced entry preserves the record of it, but you still need a test that the split follows the order's terms.

### Retention Anchors

**Primitives**

- **Ledger:** what you believe happened and who is owed.
- **Provider report:** what the provider says it processed, charged and paid out.
- **Bank statement:** what the bank says reached your account.
- **Settlement lag:** the wait between payment and arrival.

**Causal edges**

- Separate writers → records cannot be committed together → temporary differences.
- Fees and combined payouts → differently shaped records → the report is needed as a bridge.
- Reason plus predicted closing → expected. Missing either → investigate.

**Refuted**

- ✗ "A balanced ledger means reality agrees."
- ✗ "The provider's report proves the money reached the bank."

**Where you are:** you built records that hold together, then protected them from retries and crashes. Now you can say what outside evidence should confirm them. Next comes reading the provider's file of results without corrupting what it says.
