## Classify the Breaks

### Advance Organizer

In *Matching: References First, Then Batch Payouts* (ch07.it04), you paired lines by shared reference and checked each payout with gross − fees − refunds = net. This unit is about what is left over.

A **break** is reconciliation slang for anything that did not match cleanly. Leftovers are possible because your database and the payment provider cannot commit together. The provider does not take part in your two-phase commit, so each side records events at its own moment and can fail on its own.

| What you already have | What you add now |
| --- | --- |
| Three independent sources: ledger, provider report, bank statement | A **label** for each leftover |
| A matcher that uses each item at most once | A **side**: who has the line and who does not |
| Failures from earlier chapters | A **suspect**: which failure could have produced it |

> [!question] Entry Prediction  
> Your ledger shows 100 card captures (money actually taken) for Tuesday. The provider's Tuesday file lists 98. Name two different explanations for the gap, at least one of which involves **no bug**.

> [!check]- Answer & Why
>
> - **No bug:** two captures happened just before midnight, and the provider counted them on Wednesday. They should appear in Wednesday's file.
> - **Bug:** your system posted captures the provider never made, for example by treating a timeout as success, or by posting one repeated webhook twice.
>
> The count alone cannot tell these apart. You need each line's reference, time and evidence.

### Chunked Structure & Dual Coding

#### Chunk 1: Three labels

| Label | What the records show | Example (USD) |
| --- | --- | --- |
| **Item missing on one side** | One source has the line, another has no partner for it, and delay does not explain the gap | Provider lists a 40.00 charge; ledger has none |
| **Amount or currency mismatch** | The references pair up, but the money differs | Ledger 33.33; provider 33.34 |
| **Timing difference** | The partner is absent for now, and there is a stated reason to expect it later | Captured 2 seconds before the provider's daily cut-off |

A **cut-off** is the moment the provider closes one day's file and starts the next.

#### Chunk 2: The order of the questions

```mermaid
flowchart TD
    A["Take one leftover or candidate line"] --> B{"Unused partner with the same reference?"}
    B -- yes --> C{"Same currency code?"}
    C -- no --> X["Currency mismatch"]
    C -- yes --> D{"Exactly equal amount?"}
    D -- no --> Y["Amount mismatch"]
    D -- yes --> M["Matched: not a break"]
    B -- no --> E{"Cut-off or settlement lag still explains the absence?"}
    E -- yes --> T["Timing difference: record where and by when it should appear"]
    E -- no --> Z["Missing on one side: name the side"]
    T -. "not there when predicted" .-> Z
```

Currency comes before amount because 2000 EUR cents and 2000 USD cents are the same integer but not the same money.

A timing label is a **prediction**. "It will probably show up" is not enough. Write "it should be in the Wednesday file", then check.

#### Chunk 3: From label to suspect

The label is what you **observe**. The cause is a **hypothesis** until you find evidence for it.

**Missing on one side**

| Who has it | Suspect | Evidence to check |
| --- | --- | --- |
| Provider only | Webhook lost or left unprocessed, and the recovery sweeper has not caught it | Inbox table; intent still in flight |
| Provider only | A timeout was treated as definite failure, or a retry used a new idempotency key and charged again | Intent marked failed; two provider references for one intent |
| Ledger only | A repeated webhook was posted twice (ch01.it05) | Two entries for one business event |
| Ledger only | Posted before evidence: on a timeout, or before a provider call that a dual write then lost | No provider success, or no call at all |

The same questions apply between the provider report and the bank statement. There, the item is usually a whole payout.

**Amount or currency mismatch**

| Shape of the difference | Suspect |
| --- | --- |
| A few minor units (cents) | Independent rounding of splits (ch01.it04), two different rounding modes, or floating point somewhere on the path. Floats are never safe for money. |
| Exactly 100× or 1000× | Wrong currency exponent |
| Equals a fee, a refund or an uncaptured part | Gross compared with net, refund not posted, or authorized amount posted instead of captured amount |
| Currency code differs | Currency dropped or defaulted, or the matcher read the settlement-currency column instead of the charge-currency column |

**Timing difference**

| Situation | What should happen next |
| --- | --- |
| Capture close to the cut-off, or the two sides use different time zones | Line appears in the neighbouring day's file |
| Payout reported by the provider but not yet at the bank | Deposit appears within the stated settlement lag |

#### Chunk 4: Worked example

The provider's rule is that each day's file holds what **it** recorded before 00:00 UTC. You are loading the file for day D. All amounts are integer USD cents.

| Reference | Ledger (capture time, UTC) | Provider file D |
| --- | --- | --- |
| ch_101 | 5000 (10:00) | 5000 |
| ch_102 | 3333 (11:15) | 3334 |
| ch_103 | 1200 (23:59:58) | none |
| ch_104 | 2500 (14:00) | none |
| ch_105 | none | 4000 |

**Step 1, ch_101.** Reference, currency and amount all agree, so it is matched. *Why first:* removing clean pairs means no line can be reused to explain another.

**Step 2, ch_102.** The references pair, both are USD, and the amounts differ by 1 cent. Label it **amount mismatch**. *Suspect:* the amount sent to the provider and the amount posted were calculated separately, with different rounding. *Check:* compare the stored request with the posting.

**Step 3, ch_103.** There is no partner, but the capture was 2 seconds before the cut-off. Label it **timing difference**, expected in file D+1. *Why:* the provider may have recorded it just after midnight.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 180" role="img" aria-label="Timeline showing a ledger capture just before the cut-off and the provider recording it just after, so it falls in the next file" style="max-width:100%;height:auto;font-family:sans-serif">  
 <title>Cut-off timing difference (svg_diagram)</title>  
 <line x1="20" y1="90" x2="620" y2="90" stroke="currentColor" stroke-width="2" />  
 <line x1="320" y1="30" x2="320" y2="145" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
 <text x="320" y="20" text-anchor="middle" font-size="14" fill="currentColor">cut-off 00:00 UTC</text>  
 <circle cx="280" cy="90" r="6" fill="currentColor" />  
 <text x="290" y="60" text-anchor="end" font-size="13" fill="currentColor">ledger: ch_103 at 23:59:58</text>  
 <circle cx="360" cy="90" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="350" y="120" text-anchor="start" font-size="13" fill="currentColor">provider: maybe 00:00:01</text>  
 <text x="150" y="165" text-anchor="middle" font-size="14" fill="currentColor">provider file D</text>  
 <text x="490" y="165" text-anchor="middle" font-size="14" fill="currentColor">provider file D+1</text>  
</svg>

**Step 4, ch_104.** There is no partner, and 14:00 is hours from the cut-off. Label it **missing on the provider side**. *Suspect:* posted without evidence. *Check:* query the provider for this intent before deciding anything.

**Step 5, ch_105.** Only the provider has it. Label it **missing on the ledger side**. *Suspect:* an orphaned charge. *Check:* search the inbox table and the intent rows for this charge.

**Step 6, look at the totals.** The ledger totals 12033 and the file totals 12334, a net gap of only −301:

$$
-1 + 1200 + 2500 - 4000 = -301
$$

The individual breaks add up to 7701 (USD 77.01) in size, but opposite signs hide most of it. Classify **lines**, not totals.

#### Your turn: faded example

The file for D+1 arrives. Finish the last three rows.

| Reference | Ledger | Provider file D+1 | Label |
| --- | --- | --- | --- |
| ch_103 | 1200 USD | 1200 USD | Matched: the timing prediction held |
| ch_201 | 2000 EUR | 2000 USD | ? |
| ch_202 | 9000 USD | 7000 USD | ? |
| ch_203 | 800 USD (23:59:59 on D+1) | none | ? |

> [!question] Label ch_201, ch_202 and ch_203, and give one suspect or prediction for each.

> [!check]- Answer & Why
>
> - **ch_201: currency mismatch.** The equal integers are misleading. Suspect a currency code that was dropped or defaulted, or a matcher reading the wrong currency column.
> - **ch_202: amount mismatch.** A likely suspect is that 9000 was authorized, only 7000 was captured, and the ledger posted the authorization. Confirm this from the provider's capture record.
> - **ch_203: timing difference.** It should appear in file D+2. If it does not, relabel it as missing on the provider side.

### Discriminative Contrast

#### Twin 1: Timing difference vs. missing item

Both look like "no partner found".

|  | Timing difference | Missing item |
| --- | --- | --- |
| Is there a rule that explains the absence? | Yes: cut-off or settlement lag | No, or the rule's deadline has passed |
| Can you say where it will appear? | Yes | No |

**"Every unmatched line is a bug" is false.** A capture that the provider has not yet paid out belongs in your provider receivable account. That balance is money in transit, and settlement lag makes it normal.

The opposite shortcut is also wrong: "probably timing" without a predicted file and deadline can hide a lost payment.

#### Twin 2: Duplicate vs. amount mismatch

If one 7500 capture is posted twice, the matcher pairs one posting with the provider's line. The second has no partner, so it is **missing on the provider side**, not a line with a doubled amount.

The mirror case is a double charge with one posting. The extra provider line is **missing on the ledger side**.

#### Twin 3: Known rounding rule vs. tolerance

A **tolerance** means "treat amounts as equal if they are close enough". **It does not safely absorb small differences.**

- It hides the evidence. A 1-cent gap may be the only visible sign of a wrong rounding rule.
- It can grow. At 10,000 one-cent errors a day in the same direction, that is USD 100 a day, or USD 36,500 over 365 days.
- It moves no money in the books. Marking ch_102 "matched" leaves the 1-cent disagreement in place, so the provider receivable account will not clear exactly.

If the provider follows a known rounding rule, calculate the expected amount using that declared rule, then require **exact** equality.

#### Twin 4: Clean reconciliation vs. correct system

Reconciliation finds **disagreement between records**. If two concurrent withdrawals under READ COMMITTED both pass a balance check, and both are posted and paid, every source agrees about two real payments. The double-spend produces **no break**. You still need race-free writes to prevent it and invariant queries to detect it.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. The ledger has two 7500 USD postings for payment pay_77. The provider file has one 7500 USD line. Label the leftover and name the likely earlier failure.

> [!check]- Answer & Why  
> **Missing on the provider side.** One posting matches, and each provider line can be used only once. The likely failure is a repeated webhook posted twice. It also implies that the unique business reference was absent, or was built from something that changed between deliveries.

> [!question] 2. The ledger says 150000 JPY and the provider says 1500 JPY for the same reference. Label it and name the suspect.

> [!check]- Answer & Why  
> **Amount mismatch**, not currency mismatch, since both say JPY. The exact 100× ratio points to the currency exponent: JPY has no decimal minor unit, but the code multiplied by 100 as if it were USD.

> [!question] 3. The report for day D shows a payout: gross 100000, fees 3000, refunds 200 (USD cents). The provider says deposits arrive within 2 business days. The bank statement one business day later shows nothing. What do you record?

> [!check]- Answer & Why  
> **Timing difference** between provider and bank. Predict a deposit of exactly 96800 (100000 − 3000 − 200) by the second business day. If it has not arrived by then, relabel it as **missing on the bank side**. A deposit with a different amount would be an **amount mismatch**.

> [!question] 4. A teammate says, "Allow ±2 cents and the noise disappears." Give your reply in two sentences.

> [!check]- Answer & Why  
> Sample reply: "Those cents are real disagreements, and hiding them leaves our accounts uncleared while a systematic rounding bug keeps running. Let's find the provider's rounding rule, reproduce it, and require exact equality."

> [!question] 5. Reconciliation is completely clean, yet a user's wallet stands at −40.00 USD although overdrafts are forbidden. Is this contradictory?

> [!check]- Answer & Why  
> **No.** Matching checks that sources agree, not that the agreed events were allowed. A double-spend race can create two real payments that match everywhere. Check the balance invariant and the concurrency control on the spending path.

### Retention Anchors

- **Order:** partner → currency → amount. With no partner: timing rule → otherwise missing.
- **Missing:** always name the side.
- **Timing:** state **where** and **by when**.
- **Label ≠ cause:** the label is observed; the cause needs evidence.
- **Provider only:** suspect a lost webhook, a false failure or a second charge.
- **Ledger only:** suspect a double posting or a posting without evidence.
- **Cents:** rounding. **×100:** exponent. **Equal digits, different code:** currency.
- **Exact match:** reproduce the rule; never blur the comparison.
- **Clean ≠ correct:** records can agree about something that should never have happened.
