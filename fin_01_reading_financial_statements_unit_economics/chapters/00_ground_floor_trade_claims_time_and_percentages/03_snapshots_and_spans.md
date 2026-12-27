## Snapshots and Spans

**Refresher:** an *asset* is something owned that has value, a *liability* is something owed, and *equity* is the owner's leftover claim after what is owed has been covered.

### Advance Organizer

You can already sort things into owned, owed and left over. The next question is **when** a figure is true.

Some figures in a business report describe one moment. Others add up what happened over a stretch of time. They can look identical, such as two amounts in dollars on the same page, but they answer different questions.

Judging whether a business is healthy, or whether its report is painting too rosy a picture, starts with this sorting. Label each figure first, then compare.

> [!question] Entry Prediction  
> A shop's report says: **"Cash, 31 December 2026: $50,000."**  
> How much money did the shop bring in during 2026?  
> A. Exactly $50,000  
> B. At least $50,000  
> C. The figure does not say
>
> Pick one and give your reason before opening the answer.

> [!check]- Answer & Why  
> **C.** The figure says what the shop had on one date. The shop might have started the year with $60,000 and brought in very little. It might also have brought in $900,000 and paid most of it out. B is tempting, but some or all of the $50,000 may have been there before 2026 began.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a coffee shop's cash box

Suppose a coffee shop keeps all its money in one box.

- At closing time on 31 December 2025, you count **$500** in it.
- All through 2026, customers pay money in, **$95,000** altogether.
- All through 2026, money is paid out for beans, rent and wages, **$94,700** altogether.
- At closing time on 31 December 2026, you count **$800**.

To get the $500 or the $800, you look **once**. To get the $95,000, you have to keep watching all year and add up every payment.

#### Representational: the same facts on a timeline

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" width="100%" role="img" aria-label="Timeline of two snapshots and two spans (svg_diagram)">  
<title>Timeline of two snapshots and two spans (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="260" rx="8" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-size="14" font-weight="bold" fill="`#111111`">Snapshots are points. Spans have length. (svg_diagram)</text>  
<line x1="100" y1="110" x2="540" y2="110" stroke="`#333333`" stroke-width="3" />  
<circle cx="100" cy="110" r="9" fill="`#1d4ed8`" />  
<circle cx="540" cy="110" r="9" fill="`#1d4ed8`" />  
<text x="100" y="62" text-anchor="middle" font-size="13" fill="`#1d4ed8`">SNAPSHOT</text>  
<text x="100" y="80" text-anchor="middle" font-size="13" fill="`#111111`">box holds 500</text>  
<text x="100" y="135" text-anchor="middle" font-size="12" fill="`#111111`">31 Dec 2025</text>  
<text x="540" y="62" text-anchor="middle" font-size="13" fill="`#1d4ed8`">SNAPSHOT</text>  
<text x="540" y="80" text-anchor="middle" font-size="13" fill="`#111111`">box holds 800</text>  
<text x="540" y="135" text-anchor="middle" font-size="12" fill="`#111111`">31 Dec 2026</text>  
<path d="M100 150 L100 165 L540 165 L540 150" fill="none" stroke="`#b45309`" stroke-width="3" />  
<text x="320" y="185" text-anchor="middle" font-size="13" fill="`#b45309`">SPAN: 95,000 paid in during 2026</text>  
<path d="M100 195 L100 210 L540 210 L540 195" fill="none" stroke="`#b45309`" stroke-width="3" />  
<text x="320" y="230" text-anchor="middle" font-size="13" fill="`#b45309`">SPAN: 94,700 paid out during 2026</text>  
<text x="320" y="250" text-anchor="middle" font-size="12" fill="`#111111`">All amounts are in dollars</text>  
</svg>

#### Abstract: three terms and one rule

- A **balance at an instant**, also called a **stock**, is how much there is at one moment. We will call it a **snapshot**. Here "stock" does not mean shares in a company or goods on a shelf.
- **Activity over a period**, also called a **flow**, is the total of what happened between a start and an end. We will call it a **span**.
- A **reporting period** is the stretch of time a report covers, such as 1 January to 31 December 2026. It might also be one month or three months.

**The rule:** a snapshot needs **one date**. A span needs **a start and an end**.

A report may write "for the year ended 31 December 2026." That shows only one date, but the words "for the year" tell you the start: it is a span.

```mermaid
flowchart TD
    A["A figure and its label"] --> B{"Could you measure it at one frozen instant?"}
    B -- Yes --> C["SNAPSHOT: ask 'on what date?'"]
    B -- No --> D{"Is it a total of what happened between a start and an end?"}
    D -- Yes --> E["SPAN: ask 'from when to when?'"]
    D -- No --> F["Neither, or unclear: read the label again"]
```

#### Worked Example: a subscription software business

This company rents out software for a regular fee. A customer who is signed up is a *subscriber*.

| Line in the report | Figure | Label | Why |
| --- | --- | --- | --- |
| Money in the bank, 31 Dec 2026 | $70,000 | Snapshot | It can be checked at that one moment. |
| Money paid in by customers, 2026 | $500,000 | Span | Payments must be added up across the year. |
| Subscribers, 31 Dec 2026 | 1,200 | Snapshot | It is a head count on one date. |
| New sign-ups, 2026 | 900 | Span | Each sign-up is an event during the year. |
| Owed to a lender, 31 Dec 2026 | $100,000 | Snapshot | It is the debt still there on that date. |
| Interest paid to the lender, 2026 | $8,000 | Span | It totals the payments made during the year. |

Now suppose there were **1,000 subscribers on 31 December 2025**, and work through a comparison.

1. **Match the kinds.** The counts of 1,000 and 1,200 are both snapshots of the same thing, so they can be compared.
2. **State only what they show.** There were 200 more subscribers at the end of 2026 than at the end of 2025.
3. **Check the headline.** "900 new sign-ups!" is a span. It is not the same as the difference of 200.
4. **Ask what explains the gap.** If 900 joined and the count is only 200 higher, many subscribers must also have left. The two snapshots alone would never have shown that.

A large number of new sign-ups can therefore sit beside a much smaller rise in subscribers. Both figures are correct, and each answers a different question.

#### Faded Example: a bicycle shop

| Line | Figure |
| --- | --- |
| Bicycles in the storeroom, 31 Dec 2025 | 25 |
| Bicycles delivered to the shop, 1 Jan to 30 Jun 2026 | 150 |
| Bicycles in the storeroom, 30 Jun 2026 | 40 |
| Owed to the bicycle supplier, 30 Jun 2026 | $12,000 |
| Paid to the bicycle supplier, 1 Jan to 30 Jun 2026 | $66,000 |

> [!question] Step 1: label the lines  
> The first line is a snapshot, because it is a count on one date. Label the other four, and name the reporting period for the spans.

> [!check]- Answer & Why
>
> - 150 delivered: **span**, since deliveries are events added up over time.
> - 40 in the storeroom: **snapshot**, a count on one date.
> - $12,000 owed: **snapshot**, the debt still there on 30 June.
> - $66,000 paid: **span**, a total of payments.
>
> The reporting period is **1 January to 30 June 2026**, which is six months. A period does not have to be a year.

> [!question] Step 2: compare  
> A manager says, "The storeroom shows that only 15 bicycles were delivered." What is right, and what is wrong?

> [!check]- Answer & Why  
> It is right that the storeroom held **15 more** bicycles on 30 June than on 31 December. It is wrong that only 15 were delivered: the delivery figure is 150. The difference between two snapshots does not record the total activity between them, because bicycles can arrive and leave many times in six months.

### First-Principles Mechanism & Misconceptions

#### Why the two kinds behave differently

At a single instant, nothing has time to *happen*. You can only see what is *there*. Activity needs a stretch of time.

A balance also keeps no diary. Receiving $1,000 and then paying out $1,000 leaves the balance where it began. So does doing nothing at all.

This affects what you may add:

- **Spans of the same kind, from periods that do not overlap, can be added.** Money paid in from January to March plus money paid in from April to June gives the amount for January to June.
- **Snapshots from different dates should not be added.** If you have $800 on Monday and the same $800 on Tuesday, you do not have $1,600.

#### Misconception: "Lots of cash at year-end means lots of cash brought in that year"

**Predict.** Three shops each report $50,000 in the bank on 31 December 2026. Did they have similar years?

**Refute.** Look behind the snapshot.

|  | Shop A | Shop B | Shop C |
| --- | --- | --- | --- |
| In the bank, 31 Dec 2025 | $60,000 | $5,000 | $10,000 |
| Paid in by customers, 2026 | $400,000 | $90,000 | $120,000 |
| Borrowed, 2026 | $0 | $0 | $45,000 |
| Paid out, 2026 | $410,000 | $45,000 | $125,000 |
| **In the bank, 31 Dec 2026** | **$50,000** | **$50,000** | **$50,000** |

The final line matches, but the years do not:

- **Shop A** handled far more customer money than the others, yet ended with less in the bank than it started with.
- **Shop B** received much less than A, yet ended $45,000 higher than it started.
- **Shop C** borrowed its $45,000 on 29 December and repaid it on 4 January 2027. Had the loan arrived on 4 January instead, with everything else unchanged, the year-end figure would have been $5,000.

**Repair.** Say "the shop **had** $50,000 on 31 December." Do not say it "**brought in** $50,000 during 2026." To learn what came in, find a span figure, and check where the money came from, since borrowed money must be paid back.

#### A warning sign: activity clustered around the date

A snapshot can be accurate for its date and still give a poor picture of ordinary days, as with Shop C. Large borrowing just before the date and repayment just after it is worth questioning.

This has happened on a huge scale. The US bank Lehman Brothers, which failed in 2008, had temporarily moved about $50 billion of assets off its records around a reporting date and taken them back days later. It treated this as allowed under accounting rules. A court-appointed examiner reported in 2010 that the practice gave a misleading picture. Following a rulebook does not by itself guarantee that a snapshot is representative.

#### Boundary cases

- **"Year-end cash"** contains the word *year* but is a snapshot. It means cash at the instant the year ends.
- **"Highest bank balance during 2026"** is a balance at one instant, picked out by searching the whole year. Keep both facts in the label.
- **A brand-new business** that started with nothing still cannot treat its ending balance as the amount brought in, because it may have paid money out along the way.

### Contrasting Cases

| Setting | Snapshot | Span | Neither |
| --- | --- | --- | --- |
| Retail shop | Coats on the rack on 1 March | Coats delivered during March | Target for coat deliveries next March |
| Software subscriptions | Subscribers on 30 June | Cancellations from April to June | Average subscriber count from April to June |
| Borrowing | Amount owed on 31 December | Amount borrowed during the year | The date the loan must be repaid |

A target is a hope, not a record. An average summarizes many snapshots, so it is neither one balance nor a total of activity. A repayment date is a date, not an amount.

| Comparison | It can say | It cannot say by itself |
| --- | --- | --- |
| Snapshot with snapshot, same item | How much higher or lower the later one is | What happened in between |
| Span with span, same activity, equal lengths | Which period had more of that activity | How much was on hand on any date |
| Snapshot with span | How the two sizes look side by side | That one equals, contains or proves the other |

For example, a business may have $20,000 in the bank on 31 December and have paid $240,000 in wages during the year. You can say the balance is much smaller than the year's wage bill. You cannot say the wages went unpaid, since money also came in during the year.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can't a year-end balance tell you how much money came in during the year?

> [!check]- Answer & Why  
> A balance records only what is there at one instant. It does not record the starting amount or the activity that led there. Very different years, with different amounts received, paid out and borrowed, can finish at the same balance.

> [!question] 2. Discrimination  
> A shop received $300,000 from customers during 2026 and $90,000 from 1 January to 31 March 2027. Someone says, "Money from customers has collapsed." Is that comparison fair?

> [!check]- Answer & Why  
> No. Both figures are spans of the same activity, but one covers twelve months and the other three. A longer period has more time to collect payments. A better comparison is with January to March 2026.

> [!question] 3. Novel transfer  
> A gym announces: "We have $2,000,000 in the bank on 31 December 2026, proof that members paid us $2,000,000 this year." You learn that it had $1,900,000 a year earlier and borrowed $1,500,000 on 28 December 2026. What can you conclude, and what would you ask for?

> [!check]- Answer & Why  
> The $2,000,000 is a **snapshot**, so it does not show what members paid during 2026. It is $100,000 higher than the year-earlier snapshot. The late loan also had a large effect on the figure.
>
> Ask for the **span** figures: money paid in by members and money paid out during 2026. Also ask when the loan must be repaid. A late loan is a reason to look closer, not proof of dishonesty.

> [!question] 4. Spiral link: owned, owed and left over  
> On 31 December a business owns things worth $90,000 and owes $35,000. During the year it paid $3,000 in interest. What is the owner's leftover claim, and which of these figures are snapshots?

> [!check]- Answer & Why  
> The leftover claim is $90,000 − $35,000 = **$55,000** on 31 December. What is owned, what is owed and what is left over are all **snapshots**, because each describes where things stand on that date. The $3,000 of interest is a **span**, because it totals payments made during the year.

### Retention Anchors

**Primitives**

- **Snapshot (stock):** how much there is at one instant.
- **Span (flow):** the total activity between a start and an end.
- **Reporting period:** the stretch of time a report covers.

**Causal links**

- A balance keeps no diary → a snapshot cannot reveal the activity behind it.
- A longer period allows more activity → compare spans of equal length.
- A snapshot depends on its date → activity just before or after the date deserves a look.

**Refuted misconception**

- ~~A large year-end cash balance means that much cash was brought in during the year.~~ It shows only what was there at year-end, which may include money from earlier years or from a loan.

**One habit:** before using any figure, ask, **"On what date, or from when to when?"**
