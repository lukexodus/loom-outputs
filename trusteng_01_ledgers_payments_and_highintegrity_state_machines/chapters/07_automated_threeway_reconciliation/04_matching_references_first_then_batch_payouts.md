## Matching: References First, Then Batch Payouts

### Advance Organizer

**Goal.** Take one deposit on a bank statement and explain it, exact to the minor unit, as a specific set of charges, less fees and refunds.

**What you already have**

- **Splitting without losing a cent (ch02.it05):** you work in whole minor units and decide explicitly where each rounded cent goes.
- **Safe file ingest (ch07.it03):** a file fingerprint and a unique key per line mean each line of the provider's file is stored once, unedited, in raw staging tables.

**Some terms for this unit**

- **Gross** is what the customer paid, before anything is taken out.
- **Net** is what actually reaches your bank.
- A **payout** is one bank transfer from the payment provider that bundles many charges and refunds.
- A **reference** is an ID string that names one payment, refund or payout.

**When the procedure applies.** A provider collects money for you, later sends it in bundles, and gives you a settlement file listing what each bundle contains.

### Entry Prediction

Your ledger has these entries on the provider receivable account (money the provider owes you). Amounts are in US cents.

| business_ref | order | date | receivable posting |
| --- | --- | --- | --- |
| `charge:ch_A1` | ord-1001 | 1 Mar | +2600 |
| `charge:ch_A2` | ord-1002 | 1 Mar | +2600 |
| `charge:ch_A3` | ord-1003 | 1 Mar | +3600 |
| `refund:re_B1` | ord-0990 | 2 Mar | −1000 |

The provider's settlement file says:

| line_id | payout_ref | kind | provider_txn_id | date | amount_minor | fee_minor |
| --- | --- | --- | --- | --- | --- | --- |
| L1 | po_77 | charge | ch_A2 | 1 Mar | 2600 | 105 |
| L2 | po_77 | charge | ch_A1 | 1 Mar | 2600 | 105 |
| L3 | po_77 | charge | ch_A3 | 1 Mar | 3600 | 134 |
| L4 | po_77 | refund | re_B1 | 2 Mar | 1000 | 0 |

The bank statement shows **one** line: `po_77`, 74.56 USD, 4 March.

> [!question] Predict before reading on  
> A colleague's matcher says: "For each file line, take the first ledger entry with the same amount and date."
>
> 1. What happens to L1 and L2?
> 2. Which single charge does the 74.56 deposit belong to?

> [!check]- Answer & Why
>
> 1. L1 takes `charge:ch_A1`, the first 26.00 entry on 1 March. L2 takes `charge:ch_A1` **again**. One entry is used twice and `ch_A2` is never used, yet every file line appears to have found a partner. Nothing raises an error.
> 2. None. The deposit is three charges, less three fees, less one refund.
>
> Amount and date describe a payment but do not **identify** it. Equal prices are common, and a charge made near midnight can carry a different date in the provider's file than in your ledger.

### Conceptual Why + Worked Example

#### The picture: one deposit, many slips

Think of the deposit as an envelope. **Charge slips** inside it add money. **Fee slips** and **refund slips** take money away. The **net figure** on the outside must equal what remains, and the **payout reference** says which envelope this is.

<!-- tapestry-visual:start id=ch07.it04.v1 -->
![An opened envelope marked 74.56 and po_77, holding three charge slips, offset by three small fee stubs and one refund slip.](Attachments/ch07_it04_v1.jpg)
*One deposit: charges add, fees and refunds subtract, and the remainder is the figure on the envelope.*
<!-- tapestry-visual:end id=ch07.it04.v1 -->

The picture has one limit. A real bank line contains **no slips**, only a number, a currency and some text. The slips come from the provider's file, and your ledger is what confirms each one is genuine.

#### The three ideas

**1. Reference-key matching.** Pair two records because both carry the same ID for the same money movement. Here the pairing value (the **key**) is `kind:provider_txn_id`, such as `charge:ch_A2`. The reference **finds** the partner. Amount and currency then **confirm** it.

**2. Batch decomposition.** A payout is explained by its lines:

$$
\text{net} = \sum \text{gross charges} - \sum \text{fees} - \sum \text{refunds}
$$

**3. Match each item at most once.** A ledger entry, a file line and a bank line can each be used in only one match. Otherwise the same money "explains" two things, as happened to `ch_A1`.

```mermaid
flowchart LR
  subgraph LEDGER["Your ledger"]
    E1["charge:ch_A1"]
    E2["charge:ch_A2"]
    E3["charge:ch_A3"]
    E4["refund:re_B1"]
  end
  subgraph FILE["Provider file, payout po_77"]
    S2["L2 charge ch_A1"]
    S1["L1 charge ch_A2"]
    S3["L3 charge ch_A3"]
    S4["L4 refund re_B1"]
  end
  E1 ---|same reference| S2
  E2 ---|same reference| S1
  E3 ---|same reference| S3
  E4 ---|same reference| S4
  FILE -->|"gross minus fees minus refunds"| BANK["Bank line po_77: 74.56 USD"]
```

The order matters. **Pass 1** matches lines to ledger entries. **Pass 2** matches the whole batch to the bank. Together they complete the three-way match.

#### Step 1: make "at most once" a database rule

```sql
CREATE TABLE line_match (
  line_id  text   PRIMARY KEY REFERENCES raw_settlement_line,  -- each file line once
  entry_id bigint NOT NULL UNIQUE REFERENCES journal_entry     -- each ledger entry once
);

CREATE TABLE payout_match (
  payout_ref   text NOT NULL,
  currency     text NOT NULL,
  bank_line_id text NOT NULL UNIQUE REFERENCES raw_bank_line,  -- each bank line once
  PRIMARY KEY (payout_ref, currency)                           -- each batch once
);
```

**Why constraints and not an `if`?** Code that checks "is this entry taken?" and then inserts has a check-then-act gap. Two matchers running together under READ COMMITTED can both see "free". With a unique constraint, the database lets only one claim commit, and the other gets an error.

#### Step 2: match lines to the ledger by reference

A `JOIN` pairs rows from two tables wherever the `ON` condition is true. `||` glues strings together.

```sql
INSERT INTO line_match (line_id, entry_id)
SELECT s.line_id, e.entry_id
FROM raw_settlement_line s
JOIN journal_entry e
  ON e.business_ref = s.kind || ':' || s.provider_txn_id        -- find
JOIN posting_line p
  ON p.entry_id = e.entry_id AND p.account = 'provider_receivable'
WHERE s.payout_ref = 'po_77'
  AND p.currency = s.currency                                   -- confirm
  AND p.amount_minor = CASE s.kind WHEN 'charge' THEN s.amount_minor
                                   ELSE -s.amount_minor END;    -- confirm
```

- A charge was posted as a debit (+) to the receivable and a refund as a credit (−), hence the sign flip.
- This assumes each charge or refund entry has one receivable posting line.
- If two file lines claim the same entry, the unique rule aborts the whole statement. A loud stop is better than a silent double use.
- A line that fails a condition gets no match row. It stays visible as left over, and the next unit deals with leftovers.

**Result:** four rows. L1 pairs with `ch_A2` and L2 with `ch_A1`, correctly, even though the amounts are identical.

#### Step 3: decompose the batch

| Part | Lines | Cents |
| --- | --- | --- |
| Gross charges | 2600 + 2600 + 3600 | 8800 |
| Fees | 105 + 105 + 134 | −344 |
| Refunds | 1000 | −1000 |
| **Net** |  | **7456** |

**Why add the file's per-line fees?** Suppose this provider charges 2.9% plus 30 cents, rounding each charge half up. Recomputing on the batch total gives round(8800 × 0.029) + 3 × 30 = **345**, but the provider took **344**. Rounding each line and rounding the total are different operations (ch02.it05). Sum what was actually deducted.

#### Step 4: claim the bank line

This assumes ingest already extracted `payout_ref` from the bank's description text. `NOT EXISTS` is true when the inner query finds no rows. `LEFT JOIN` keeps every file line, leaving `m.line_id` empty where there is no match.

```sql
INSERT INTO payout_match (payout_ref, currency, bank_line_id)
SELECT n.payout_ref, n.currency, b.bank_line_id
FROM (
  SELECT payout_ref, currency,
         SUM(CASE kind WHEN 'charge' THEN amount_minor
                       WHEN 'refund' THEN -amount_minor
                       ELSE 0 END - fee_minor) AS net_minor
  FROM raw_settlement_line
  WHERE payout_ref = 'po_77'
  GROUP BY payout_ref, currency
) n
JOIN raw_bank_line b
  ON b.payout_ref = n.payout_ref
 AND b.currency = n.currency
 AND b.amount_minor = n.net_minor          -- exact, no tolerance
WHERE NOT EXISTS (                         -- no charge or refund left over
  SELECT 1
  FROM raw_settlement_line s
  LEFT JOIN line_match m ON m.line_id = s.line_id
  WHERE s.payout_ref = n.payout_ref AND s.currency = n.currency
    AND s.kind IN ('charge', 'refund') AND m.line_id IS NULL
);
```

**Why require both conditions?** A correct total alone can hide two errors that cancel out. Matched lines alone do not show that the money arrived.

#### Step 5: post the payout

This is the final stage of the sale's life from ch02.it04. In the **same transaction** as the Step 4 insert, and only if that insert added a row, call the single posting function with the unique reference `payout:po_77`:

| Account | Signed cents |
| --- | --- |
| `bank_cash` | +7456 |
| `provider_fee_expense` | +344 |
| `provider_receivable` | −7800 |
| **Sum** | **0** |

The receivable had 8800 − 1000 = 7800 for these items, and the payout clears exactly that. In this design the ledger learns fees from the provider's file, so they are booked here.

### Faded Example

Payout `po_78` arrives. A `fee` line is a standalone charge from the provider, with `amount_minor = 0`.

| line_id | kind | provider_txn_id | amount_minor | fee_minor |
| --- | --- | --- | --- | --- |
| M1 | charge | ch_C1 | 1600 | 76 |
| M2 | charge | ch_C2 | 4999 | 175 |
| M3 | refund | re_D1 | 1600 | 0 |
| M4 | fee | acct_mar | 0 | 1500 |

> [!question] Fill the five blanks  
> First work out the net by hand. Then complete the code.
>
> 
>
```python
def ledger_key(line):          # used for charge and refund lines
    return ________                                  # (1)

def batch_net(lines):          # lines: one payout, one currency
    net = 0
    for line in lines:
        if line["kind"] == "charge":
            net += ________                          # (2)
        elif line["kind"] == "refund":
            net ________                             # (3)
        net ________                                 # (4)
    return net
```
>
> 
>
```sql
entry_id bigint NOT NULL ________ REFERENCES journal_entry   -- (5)
```

> [!check]- Answer & Why  
> **Net by hand:** (1600 + 4999) − (76 + 175 + 1500) − 1600 = **3248**.
>
> 1. `line["kind"] + ":" + line["provider_txn_id"]`. The key names one money movement. `re_D1` has its own ID, so it cannot collide with any charge.
> 2. `line["amount_minor"]`. Gross goes in first.
> 3. `-= line["amount_minor"]`. A refund leaves the bundle.
> 4. `-= line["fee_minor"]`. This sits **outside** the `if`, so it covers charge fees and the standalone fee line.
> 5. `UNIQUE`. Without it, two file lines could both use one ledger entry.
>
> Note that M1 and M3 have equal amounts in opposite directions. Keep both. Cancelling them out before matching would leave two real ledger entries with no evidence against them.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| File lacks a usable reference | Amount and date only suggest candidates | Send your own reference with each request and store the provider's ID. Never auto-match on amount and date. |
| Refunds keyed by the original charge ID | Two partial refunds collide | Key each refund by its own ID. |
| Several currencies in one payout | Adding USD to EUR gives a meaningless number | Group by `(payout_ref, currency)`. |
| Provider converts currency before paying | The bank currency differs from the line currency | These queries do not cover it. You need the provider's reported rate, recorded on the entry. |
| Bank merges or splits payouts | No bank line equals the batch net | Claim nothing. Do not loosen the amount condition. |
| Refunds and fees exceed charges | The net is negative | Handling varies by provider (bank debit or carried forward). Check the file documentation. |
| Provider overcharges a fee | The bank still agrees with the file | Check fees separately against your contract. Agreement between provider and bank does not prove the fee was right. |

**Parsing with floats.** In Python, `int(float("19.99") * 100)` gives **1998**. A binary fraction cannot hold 19.99 exactly. Parse amounts with an exact decimal type, then convert to integer minor units.

**"Just adjust the number."** Do not edit a raw line or overwrite a balance column to force agreement. You would destroy the evidence. Ledger corrections are new entries.

**"One big transaction would avoid all this."** Payment providers and banks do not take part in your database transaction, and two-phase commit needs every participant to support it. You therefore compare independent records after the fact.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: payout po_90
>
| line_id | kind | provider_txn_id | currency | amount_minor | fee_minor |
| --- | --- | --- | --- | --- | --- |
| N1 | charge | ch_1 | USD | 2000 | 88 |
| N2 | charge | ch_2 | USD | 2000 | 88 |
| N3 | refund | re_1 (of ch_1) | USD | 500 | 0 |
| N4 | refund | re_2 (of ch_1) | USD | 500 | 0 |
| N5 | charge | ch_3 | EUR | 3000 | 117 |
| N6 | fee | acct_apr | USD | 0 | 250 |
>
> Every charge and refund is in your ledger with the correct amount and currency. The bank shows two `po_90` lines.
>
> 1. What must each bank line equal?
> 2. How many rows land in `line_match` and in `payout_match`?
> 3. Write the USD payout entry.
> 4. What breaks if refunds are keyed `refund:ch_1`?

> [!check]- Answer & Why
>
> 1. **USD:** 4000 − (88 + 88 + 250) − 1000 = **2574**. **EUR:** 3000 − 117 = **2883**. Each currency is its own batch.
> 2. `line_match` gets **5** rows (N1 to N5). The fee line has no ledger entry to pair with here. `payout_match` gets **2** rows, allowed because the primary key includes currency.
> 3. `bank_cash` +2574, `provider_fee_expense` +426, `provider_receivable` −3000. The sum is zero, and 3000 = 4000 − 1000.
> 4. Both refunds share one business reference. The ledger's unique rule rejects the second posting, so a real refund goes unrecorded. In the file, two lines would then point at one entry. One key must mean one money movement.

> [!question] Transfer: in-app credits  
> A game sells credit packs through an app store. The store sends one deposit per month per currency. Its report lists purchases, store commissions and refunds, each with a store transaction ID and a payout ID.  
> Design the match: the key, the batch grouping, the net formula, the at-most-once rules, and the conditions for calling a deposit explained. What changes if the bank line carries no payout ID?

> [!check]- Answer & Why
>
> - **Key:** event kind plus the store's transaction ID. If refunds reuse the purchase ID and can be partial, you need a distinct ID per refund event, because kind plus purchase ID would collide.
> - **Grouping:** `(payout ID, currency)`.
> - **Net:** purchases − commissions − refunds. The commission plays the role of the fee.
> - **At most once:** unique rules on the report line, the ledger entry, the batch and the bank line.
> - **Explained when:** every purchase and refund line is matched by reference **and** the exact net equals the bank amount in the same currency.
> - **No payout ID on the bank line:** amount and currency can only propose a candidate. Get another identifier (from the store's payout report, for example) or have a person confirm. Two months can produce equal totals.
>
> Note that this explains the **money** only. A matched purchase does not by itself show that the player received the credits.

### Retention Anchors

**Decision triggers**

- "Which record is this?" → look for a shared reference.
- "Why is the deposit not any sale amount?" → decompose the batch.
- "Could this row be used twice?" → add a unique constraint.

**Invariants**

- One key names one money movement.
- For each payout and currency: gross − fees − refunds = the bank amount, with zero tolerance.
- Each ledger entry, file line, batch and bank line is claimed at most once.

**Error traps**

- Matching on amount and date.
- Expecting one deposit per charge.
- Recomputing fees from the rate.
- Netting across currencies.
- Parsing money as a float.

**Next:** some lines and entries will not pair up. The next unit classifies why.
