## Parse a Settlement File without Corrupting It

### Advance Organizer

**Goal.** Turn a payment provider's file into whole-number minor units, and **reject the whole file** if its row count or totals disagree.

**Terms used in this unit:**

| Term | Meaning |
| --- | --- |
| **Settlement file** | A provider's list of the money movements it says it processed for you |
| **CSV** (comma-separated values) | A text file with one **record** per line and commas between its **fields**. Quotes protect a comma inside a field |
| **Parse** | To read text and turn it into typed values your program can compute with |
| **Header / trailer** | A special first line / special last lines that describe the file rather than a money movement |
| **Truncated** | Cut off before the end, for example by an interrupted download |

**Refreshers.**

- A **minor unit** is the smallest unit your system counts, such as the US cent, so money is stored as a count of them.
- **Binary floating point** cannot hold most decimal fractions exactly, so it corrupts money.
- Reconciliation compares three independent witnesses (your ledger, the provider's report and the bank statement), and this file is the provider's testimony.

**When this applies.** Use this procedure whenever a file from another party will feed money or entitlements (credits, seats, points) into your system. It runs *before* any comparison with your ledger. If you copy the testimony down wrongly, every later comparison is wrong.

> [!question] Entry Prediction  
> A provider's file should contain three payments: USD 19.99, 0.10 and 5.00. The download stops early, after the second line. Your program reads each amount as `int(float(text) * 100)`.
>
> 1. Does reading the shortened file raise an error?
> 2. What number of cents do you get for `19.99`?

> [!check]- Answer & Why
>
> 1. **No.** Two complete lines are perfectly valid CSV. The parser has no idea a third line was meant to exist.
> 2. **1998, not 1999.** The computer stores a value slightly below 19.99. Multiplying by 100 gives 1998.9999999999998, and `int` chops off the fraction.
>
> Both failures are silent: no crash, no warning, and money is missing from your copy.

### Conceptual Why + Worked Example

#### The file

Real providers each define their own layout, so always work from the provider's specification. The layout below is a teaching example:

```text
H,SETTLEMENT,DEMO-PAY,2026-12-26
D,ch_001,charge,USD,19.99
D,ch_002,charge,USD,0.10
D,rf_001,refund,USD,-0.50
D,ch_003,charge,JPY,1500
T,COUNT,4
T,SUM,JPY,1500
T,SUM,USD,19.59
```

| First field | Record type | Remaining fields |
| --- | --- | --- |
| `H` | Header | file type, provider, date |
| `D` | Detail (one money movement) | ID, kind, currency, signed amount |
| `T,COUNT` | Trailer | number of `D` lines |
| `T,SUM` | Trailer, one per currency | sum of that currency's `D` amounts |

The `COUNT` and `SUM` values are **control totals**: figures the sender computed from the full data, so that you can recompute them and detect a difference.

```mermaid
flowchart TD
    A["Read every record"] --> B{"Layout as specified?"}
    B -- no --> X["Reject whole file"]
    B -- yes --> C{"Every amount exact?"}
    C -- no --> X
    C -- yes --> D{"Row count agrees?"}
    D -- no --> X
    D -- yes --> E{"Each currency total agrees?"}
    E -- no --> X
    E -- yes --> F["Return all rows"]
```

There are only two exits: all rows, or no rows. This is the same all-or-nothing idea as a database transaction.

#### Step 1: Parse each amount exactly

The **currency exponent** says how many decimal places the minor unit has: USD 2, JPY 0, KWD (Kuwaiti dinar) 3.

The method is to **never create a fraction at all**. Check the shape of the text, remove the decimal point, and read the remaining digits as an integer.

| Text | Currency | Digits joined | Result |
| --- | --- | --- | --- |
| `19.99` | USD | `19` + `99` | 1999 |
| `0.10` | USD | `0` + `10` | 10 |
| `-0.50` | USD | `0` + `50`, then apply the sign | -50 |
| `1500` | JPY | `1500` + nothing | 1500 |
| `2.500` | KWD | `2` + `500` | 2500 |

This works only if the number of decimal digits **equals** the exponent. So `19.5` in USD is rejected. It might mean 19.50, but it might be `19.59` with the last character lost. Do not guess.

**Why not parse as a float and round at the end?** Rounding would repair `19.99`, but other problems remain:

- `float("19.999")` times 100, rounded, gives 2000. A malformed amount is accepted and changed.
- `float("90071992547409.93")` times 100, rounded, gives 9007199254740994. The correct result ends in 3.
- `float` also accepts `nan` ("not a number") and `1e3`.
- `0.10 + 0.20` gives 0.30000000000000004, so a correct file can fail its total check. Allowing a "small tolerance" to fix that can hide a real error.

This is the rule from *Money as a Count of Minor Units*, applied at the point where outside text enters your system.

#### Step 2: Check the control totals

"It parsed without errors" tells you that the lines you **received** are readable. It says nothing about lines you **did not receive**. Only an outside statement of what should be there can tell you that.

For the file above:

- Count: there are 4 `D` lines, and the trailer declares 4. ✔
- USD: $1999 + 10 - 50 = 1959$, and the trailer declares `19.59`, which is 1959. ✔
- JPY: $1500$, and the trailer declares 1500. ✔

Keep one total per currency. Adding 1959 cents to 1500 yen gives a number that measures nothing.

#### Step 3: The complete program

The example uses Python 3. Four features to know:

- `raise` stops the work and signals a failure.
- A **dictionary** `{}` is a lookup table from a key to a value.
- A **regular expression** is a pattern that text must fit.
- `fullmatch` requires the *entire* text to fit the pattern.

```python
import csv, re

EXPONENT = {"USD": 2, "JPY": 0, "KWD": 3}
# optional minus, digits, then optionally a dot followed by digits
AMOUNT = re.compile(r"(-?)([0-9]+)(?:\.([0-9]+))?")

class RejectFile(Exception):
    pass

def parse_amount(text, currency):
    if currency not in EXPONENT:          # never assume 2 decimals
        raise RejectFile(f"unknown currency {currency!r}")
    found = AMOUNT.fullmatch(text)        # refuses nan, 1e3, "1,000", spaces
    if found is None:
        raise RejectFile(f"not a plain amount: {text!r}")
    sign, whole, fraction = found.groups(default="")
    if len(fraction) != EXPONENT[currency]:
        raise RejectFile(f"wrong decimal places for {currency}: {text!r}")
    units = int(whole + fraction)         # text to integer, no float
    return -units if sign else units      # works for -0.50 too
```

The second function handles the file as a whole:

```python
def parse_settlement(path):
    try:
        with open(path, newline="", encoding="utf-8") as f:
            records = list(csv.reader(f, strict=True))  # handles quoting
    except (csv.Error, UnicodeDecodeError) as error:
        raise RejectFile(f"unreadable file: {error}")
    if (not records or len(records[0]) != 4
            or records[0][:2] != ["H", "SETTLEMENT"]):
        raise RejectFile("missing header")

    rows, computed, declared = [], {}, {}
    declared_count = None                 # set when the COUNT line appears
    for line_no, rec in enumerate(records[1:], start=2):
        in_body = declared_count is None
        if in_body and len(rec) == 5 and rec[0] == "D":
            _, txn_id, kind, currency, text = rec
            units = parse_amount(text, currency)
            rows.append((txn_id, kind, currency, units))
            computed[currency] = computed.get(currency, 0) + units
        elif (in_body and len(rec) == 3 and rec[:2] == ["T", "COUNT"]
              and re.fullmatch("[0-9]+", rec[2])):
            declared_count = int(rec[2])
        elif (not in_body and len(rec) == 4 and rec[:2] == ["T", "SUM"]
              and rec[2] not in declared):     # one total per currency
            declared[rec[2]] = parse_amount(rec[3], rec[2])
        else:                             # anything unexpected: stop
            raise RejectFile(f"line {line_no}: unexpected record {rec}")

    if declared_count is None:
        raise RejectFile("no COUNT trailer: file may be cut off")
    if len(rows) != declared_count:
        raise RejectFile("row count disagrees")
    if computed != declared:              # every currency, both directions
        raise RejectFile("totals disagree")
    return rows                           # the only successful exit
```

Rows collect in memory and are returned only after every check passes, so the caller can never act on half a file.

#### Damaged copies of the same file

| Damage | What catches it |
| --- | --- |
| Only the first three lines arrive | No `COUNT` trailer |
| The last two characters are lost (`19.59` becomes `19.5`) | Wrong decimal places |
| The whole USD total line is lost | `computed` has USD, `declared` does not |

Cutting this example file at every possible character position leaves only one accepted shortened copy: the one missing just the final line break, which contains all the data.

### Faded Example

A different provider puts the control totals in the **header**: `HDR,count,currency,total`. Detail amounts are **unsigned**, and a direction column says `IN` or `OUT`.

```text
HDR,3,USD,14.75
p_1,IN,20.00
p_2,OUT,5.50
p_3,IN,0.25
```

> [!question] Fill the blanks A, B and C  
> `parse_amount` and `RejectFile` are the ones written above.
>
> 
>
```python
def parse_b(path):
    with open(path, newline="", encoding="utf-8") as f:
        records = list(csv.reader(f, strict=True))
    if not records or len(records[0]) != 4 or records[0][0] != "HDR":
        raise RejectFile("bad header")
    _, count_text, currency, total_text = records[0]
    if not re.fullmatch("[0-9]+", count_text):
        raise RejectFile("bad count")
    declared_total = parse_amount(total_text, currency)
    rows, total = [], 0
    for rec in records[1:]:
        if len(rec) != 3 or rec[1] not in ("IN", "OUT"):
            raise RejectFile(f"bad row {rec}")
        txn_id, direction, text = rec
        units = ______                      # A
        if text.startswith("-"):
            raise RejectFile("amount must be unsigned")
        if direction == "OUT":
            ______                          # B
        rows.append((txn_id, currency, units))
        total += units
    ______                                  # C: two checks
    return rows
```

> [!check]- Answer & Why  
> **A:** `parse_amount(text, currency)`. It reuses the single exact conversion, so there is no second, weaker way of reading money.
>
> **B:** `units = -units`. The file records direction in its own column, so you must turn it into a sign before summing. Without this the total would be 2575 instead of 1475.
>
> **C:**
>
> 
>
```python
    if len(rows) != int(count_text):
        raise RejectFile("count disagrees")
    if total != declared_total:
        raise RejectFile("total disagrees")
```
>
> Both checks come **after** the loop, because only then have you seen every row. A header total still detects a cut-off file: the header promises three rows, and a shortened file delivers fewer.
>
> A negative amount is rejected even though `parse_amount` can read it. `OUT,-5.50` would reverse the sign twice and turn money going out into money coming in.

### Boundary Conditions & Failure Modes

| Situation | Why the procedure is not enough | What to do |
| --- | --- | --- |
| The format has no control totals | You cannot prove the file is complete | Get the count and totals another way, such as a provider summary. Without them, do not accept the file automatically |
| Two errors cancel (one row 1.00 too high, another 1.00 too low) | Count and totals still agree | Later comparison of individual rows against your ledger is needed |
| The provider built the file from wrong data | Totals only show the file agrees with itself | That is why the ledger and bank statement are separate witnesses |
| Someone deliberately edits the file | They can edit the totals too | Verify the sender and the file through the authenticated channel or signature the provider offers |
| Wrong day or wrong provider's file | It can be internally perfect | Compare the header's provider and date with what you requested |
| Different number format (`1.000,50` or `(5.00)`) | The strict pattern rejects it | Write the parser to that specification. Never strip characters by guesswork |
| File too large to hold in memory | Saving rows as you read risks leaving half a file | Write inside one database transaction, commit only after all checks, otherwise roll back |
| The same valid file arrives twice | Both copies pass every check | Handled in the next unit |

**Why not skip the one bad row and keep the rest?** The totals would no longer agree, and the skipped payment would later look like money the provider never reported. Rejecting everything delays processing, but it keeps the problem visible where it happened. Keep the original file and ask for a corrected one.

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Write it from a blank page  
> Do this without looking above. Write `parse_payouts(path)` for this layout, then run it. You may look up Python syntax.
>
> 
>
```text
payout_id,currency,amount
po_1,KWD,12.250
po_2,JPY,800
po_3,KWD,0.005
#END,3,KWD=12.255,JPY=800
```
>
> The first line names the columns. The last line holds the row count, then one total per currency. Test three copies: the original, one without the `#END` line, and one where `0.005` is changed to `0.05`.

> [!check]- Answer & Why  
> Expected results: the original returns `po_1` 12250, `po_2` 800 and `po_3` 5. The other two copies are rejected (no end line, then wrong decimal places for KWD).
>
> This solution reuses `parse_amount`. Yours should contain an equally strict version.
>
> 
>
```python
def parse_payouts(path):
    try:
        with open(path, newline="", encoding="utf-8") as f:
            records = list(csv.reader(f, strict=True))
    except (csv.Error, UnicodeDecodeError) as error:
        raise RejectFile(f"unreadable file: {error}")
    if len(records) < 2 or records[0] != ["payout_id", "currency", "amount"]:
        raise RejectFile("bad column line or file too short")
    end = records[-1]
    if len(end) < 2 or end[0] != "#END" or not re.fullmatch("[0-9]+", end[1]):
        raise RejectFile("no end line: file may be cut off")
    declared = {}
    for field in end[2:]:
        currency, sep, text = field.partition("=")   # split at the "="
        if not sep or currency in declared:
            raise RejectFile(f"bad total field {field!r}")
        declared[currency] = parse_amount(text, currency)
    rows, computed = [], {}
    for rec in records[1:-1]:
        if len(rec) != 3:
            raise RejectFile(f"bad row {rec}")
        payout_id, currency, text = rec
        units = parse_amount(text, currency)
        rows.append((payout_id, currency, units))
        computed[currency] = computed.get(currency, 0) + units
    if len(rows) != int(end[1]):
        raise RejectFile("count disagrees")
    if computed != declared:
        raise RejectFile("totals disagree")
    return rows
```
>
> Check your version for four things: no `float` anywhere, separate totals per currency, a missing end line rejects, and no rows escape before the last check.

> [!question] B. New setting: class credits  
> A partner gym sends `grant_id,member_id,credits` rows that add class credits to your members. The file has **no** header or trailer totals. The partner's API separately reports the row count and total credits for each file: here, 3 rows and 25 credits.
>
> 
>
```text
g1,m7,10
g2,m9,10
g3,m7,5
```
>
> 1. What plays the role of the minor unit and the exponent?
> 2. What do you check?
> 3. The summary request times out. Do you grant the credits?
> 4. Would your checks notice if `m7` and `m9` were swapped on the first two rows?

> [!check]- Answer & Why
>
> 1. One credit is the minor unit and the exponent is 0. `2.5` is rejected.
> 2. Every row has exactly three fields, every credit value is a whole number in the permitted form, there are 3 rows, and $10 + 10 + 5 = 25$. The control totals arrive by a different route, but they do the same job.
> 3. **No.** An unanswered request is an *unknown* result, not a pass. Set the file aside and ask again, with increasing delays, and send it to a person if the retries run out. Do not label the file bad either, since you have not tested it yet.
> 4. **No.** Both rows hold 10 credits, and the count and total are unchanged. Control totals detect many kinds of loss and damage, but they do not prove that each row is right.

### Retention Anchors

**Decision triggers**

- An outside file will move money or entitlements → parse exactly, check totals, accept all or nothing.
- You are about to type `float` near an amount → join digits into an integer instead.
- A file has no control totals → ask where an independent count and total will come from.

**Invariants**

- Every accepted amount is an integer paired with a currency code.
- Accepted rows = declared count.
- For each currency, sum of accepted rows = declared total.
- A rejected file contributes **zero** rows.

**Error traps**

| Trap | Correction |
| --- | --- |
| "I'll round at the end" | Rounding can hide bad input and cannot restore lost precision |
| "No parse errors, so it is complete" | Completeness needs an expected count and total |
| "Skip the bad line and continue" | Reject the file |
| "One grand total is enough" | Total each currency separately |
| "Totals agree, so the data is correct" | It only agrees with itself. Other witnesses still have to confirm it |
