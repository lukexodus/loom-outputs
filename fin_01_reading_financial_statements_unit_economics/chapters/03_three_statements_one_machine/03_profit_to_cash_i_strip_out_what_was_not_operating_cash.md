## Profit to Cash I: Strip Out What Was Not Operating Cash

### Advance Organizer

**Goal.** Start with a company's net profit and remove the items that do not belong in operating cash flow. Then explain why removing them creates no money.

**What you already have**

- **The two bridges:** net profit rolls into retained earnings, and the cash-flow statement explains how cash changed.
- **The delivery van:** a capitalized purchase is recorded as an asset, and its cost then reaches profit gradually as depreciation.
- **Accounting judgments:** some expenses depend on estimates, such as how long an asset will last.

**The new idea.** The **indirect method** is a way of presenting operating cash flow that *starts with profit and corrects it*, instead of listing every cash receipt and payment.

**When it applies.** Use it when profit contains either of these:

- A charge that used no cash in this period.
- A gain or loss from selling a long-term asset, whose cash belongs under investing.

This unit covers only those two corrections. Every example assumes that customers paid and bills were settled within the year, and that inventory did not change. The next unit handles the cases where those timing gaps appear. All amounts are in thousands of dollars, and taxes and interest are ignored.

> [!question] Entry Prediction  
> Harbor Home Goods reports net profit of 70. Inside that figure are depreciation of 40, stock-based pay (employees paid in ownership instead of cash) of 20, and a gain of 70 from selling a building.
>
> A classmate says, "Add back the non-cash charges: 70 + 40 + 20 = 130 of operating cash." Do you agree? Write down your number before reading on.

> [!check]- Answer & Why  
> Operating cash flow is **60**, not 130. The classmate left the 70 gain inside operating cash. That gain is part of the building's sale price, which is reported under investing. Counting it in both places counts the same money twice.

### Conceptual Why + Worked Example

#### The statements

Harbor is a retailer. It sold one of its buildings this year and kept trading.

| Income statement | Amount |
| --- | --- |
| Revenue | 900 |
| Cost of goods sold | (540) |
| **Gross profit** | **360** |
| Wages, rent, utilities (paid in cash) | (300) |
| Depreciation | (40) |
| Stock-based pay | (20) |
| Gain on sale of building | 70 |
| **Net profit** | **70** |

The building had cost 200, and 80 of depreciation had been recorded on it. Its **book value** (cost minus depreciation recorded so far) was therefore 120. Harbor sold it for 190.

$$
\text{Gain} = \text{sale price} - \text{book value} = 190 - 120 = 70
$$

Notice the anomaly: without the gain, Harbor's profit would be **zero**.

#### The procedure

```mermaid
flowchart TD
    A["Start with net profit"] --> B{"What kind of item is inside it?"}
    B -->|"Charge that used no cash"| C["Add it back"]
    B -->|"Gain on a long-term asset sale"| D["Subtract the gain"]
    B -->|"Loss on a long-term asset sale"| E["Add the loss back"]
    B -->|"Ordinary cash sale or cost"| F["Leave it alone"]
    D --> G["Report the full sale price under investing"]
    E --> G
```

**Step 1: Start with net profit, 70.** It already includes all the ordinary cash sales and cash costs, so you only need to correct the exceptions.

**Step 2: Add back depreciation, +40.** Depreciation lowered profit, but nobody was paid 40 this year. The cash left when the assets were bought, and it was reported under investing at that time. Subtracting it again from operating cash would count the purchase twice.

**Step 3: Add back stock-based pay, +20.** Employees did real work, so there is a real expense. Harbor paid with **shares** (equal slices of ownership) instead of cash, so no cash left.

**Step 4: Subtract the gain, (70).** The buyer's 190 is one payment, and all of it goes under investing. The 70 gain is already inside that 190.

| Operating cash flow | Amount |
| --- | --- |
| Net profit | 70 |
| Add back: depreciation | 40 |
| Add back: stock-based pay | 20 |
| Remove: gain on sale | (70) |
| **Operating cash flow** | **60** |
| *Investing: proceeds from building sale* | *190* |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 310" role="img" aria-label="Waterfall from net profit 70, up 40 for depreciation, up 20 for stock pay, down 70 for the gain, ending at operating cash 60">  
 <title>Profit to operating cash (svg_diagram)</title>  
 <rect x="0" y="0" width="560" height="310" fill="`#ffffff`" />  
 <text x="280" y="22" text-anchor="middle" font-size="15" fill="`#111111`">Harbor: profit to operating cash (svg_diagram)</text>  
 <line x1="20" y1="260" x2="540" y2="260" stroke="`#555555`" />  
 <rect x="40" y="148" width="70" height="112" fill="`#4a6fa5`" />  
 <rect x="140" y="84" width="70" height="64" fill="`#3f8f5f`" />  
 <rect x="240" y="52" width="70" height="32" fill="`#3f8f5f`" />  
 <rect x="340" y="52" width="70" height="112" fill="`#c0564b`" />  
 <rect x="440" y="164" width="70" height="96" fill="`#4a6fa5`" />  
 <path d="M110 148H140 M210 84H240 M310 52H340 M410 164H440" stroke="`#555555`" stroke-dasharray="4 3" fill="none" />  
 <g font-size="13" fill="`#111111`" text-anchor="middle">  
 <text x="75" y="141">70</text>  
 <text x="175" y="77">+40</text>  
 <text x="275" y="45">+20</text>  
 <text x="375" y="45">(70)</text>  
 <text x="475" y="157">60</text>  
 <text x="75" y="278">Net profit</text>  
 <text x="175" y="278">Depreciation</text>  
 <text x="275" y="278">Stock pay</text>  
 <text x="375" y="278">Remove gain</text>  
 <text x="475" y="278">Operating cash</text>  
 </g>  
</svg>

**Check it by counting cash.** Customers paid 900. Harbor paid 540 for goods and 300 for wages, rent and utilities.

$$
900 - 540 - 300 = 60
$$

#### Check the link to the balance sheet

| Change during the year | Amount |
| --- | --- |
| Cash (60 operating + 190 investing) | +250 |
| Buildings and equipment (40 depreciation + 120 book value removed) | (160) |
| **Change in total assets** | **+90** |
| Liabilities | 0 |
| Retained earnings (net profit, no dividends) | +70 |
| Paid-in capital (equity recorded for shares given to staff) | +20 |
| **Change in liabilities + equity** | **+90** |

Both sides change by 90, so the statements connect.

#### Why an add-back creates no money

Take a simpler shop with revenue of 500 and cash costs of 420. Change only its depreciation charge.

| Depreciation charged | Net profit | Add-back | Operating cash |
| --- | --- | --- | --- |
| 0 | 80 | 0 | **80** |
| 30 | 50 | 30 | **80** |
| 70 | 10 | 70 | **80** |

A bigger charge lowers profit by exactly as much as it raises the add-back. **Depreciation is not a source of cash.** Cash came from customers. The add-back only cancels a subtraction that never involved a payment.

#### "No cash left, so stock-based pay is free"

It is not free. Suppose the owners' claim on a business is worth 1,100 and is split into 100 shares, or 11 per share. Employees receive 10 new shares as pay. To isolate the effect, assume the total claim stays at 1,100.

$$
\frac{1{,}100}{110} = 10 \text{ per share}
$$

The original 100 shares are now worth 1,000 instead of 1,100. The owners paid the staff with 100 of their own claim. This shrinking of each slice is called **dilution**.

### Faded Example

Ledgerly sells software by subscription (often called SaaS, "software as a service"). Its revenue grew from 300 last year to 420 this year, a 40% rise. Customers pay each month for that month.

| Income statement, this year | Amount |
| --- | --- |
| Revenue | 420 |
| Cash costs | (400) |
| Depreciation and amortization | (15) |
| Stock-based pay | (55) |
| Loss on sale of old servers (sold for 15, book value 25) | (10) |
| **Net profit (loss)** | **(60)** |

> [!question] Fill the blanks
>
| Operating cash flow | Amount |
| --- | --- |
| Net profit (loss) | (60) |
| Depreciation and amortization | ___ |
| Stock-based pay | ___ |
| Loss on server sale | ___ |
| **Operating cash flow** | ___ |
| *Investing: proceeds from server sale* | ___ |
>
> Then answer: what would operating cash flow be if staff had required 55 in cash instead of shares?

> [!check]- Answer & Why
>
| Operating cash flow | Amount | Why |
| --- | --- | --- |
| Net profit (loss) | (60) | Starting point |
| Depreciation and amortization | +15 | No cash paid this year |
| Stock-based pay | +55 | Paid in shares |
| Loss on server sale | +10 | The loss is not a payment |
| **Operating cash flow** | **20** | Matches 420 − 400 |
| *Investing: proceeds* | *15* | The full sale price, not the loss |
>
> With cash pay, operating cash flow would be 20 − 55 = **(35)**.
>
> The positive 20 depends on staff accepting shares. A 40% rise in revenue does **not** show that the subscriptions earn more than it costs to run the business.

### Boundary Conditions & Failure Modes

**The starting line may differ.** Under IFRS, the international accounting standards, many companies have started from profit or loss. For periods beginning on or after 1 January 2027, the new standard IFRS 18 requires operating profit to be the starting point, and companies may apply it early. US GAAP statements still start from net income. Read the first line before adjusting, and reverse only what that starting figure actually contains. [iasplus](https://www.iasplus.com/standard/ias07.htm)[ifrs](https://www.ifrs.org/news-and-events/news/2024/04/new-ifrs-accounting-standard-will-aid-investor-analysis-of-companies-financial-performance/)

**Selling assets may be the business.** A gain on an occasional building sale is different from a company that routinely rents out equipment and then sells it. Under IFRS, those routine sale proceeds are operating cash. Check the company's accounting policy note.

**Depreciation can affect tax.** Where tax rules allow a depreciation deduction, it can lower the tax paid. The saving comes from paying less tax, not from the add-back. Tax depreciation often follows different rules from the figure in the financial statements.

**Following the rules does not make profit reliable.** Two choices can raise reported profit while staying within GAAP or IFRS:

- Management chooses *when* to sell an asset, so a gain can land in a weak year.
- A longer estimated asset life lowers depreciation. The estimate needs support and disclosure, but it involves judgment.

**The add-back list is not a quality score.** A large add-back is not good news by itself. Heavy depreciation often points to assets that will need cash to replace. Heavy stock-based pay points to dilution.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Northside Outfitters reports net profit of 85. It includes:
>
> - Revenue of 800 and cash costs of 670
> - Depreciation of 30 and amortization of 5
> - Stock-based pay of 12
> - A delivery van sold for 28 (cost 50, depreciation to date 30)
> - Shop fittings sold for 3 (book value 9)
>
> Prepare operating cash flow by the indirect method, state the investing inflow from the sales, and check your operating figure another way.

> [!check]- Answer & Why  
> The van's book value is 50 − 30 = 20, so the gain is 28 − 20 = 8. The fittings produce a loss of 9 − 3 = 6.
>
| Item | Amount |
| --- | --- |
| Net profit | 85 |
| Depreciation | 30 |
| Amortization | 5 |
| Stock-based pay | 12 |
| Gain on van | (8) |
| Loss on fittings | 6 |
| **Operating cash flow** | **130** |
>
> **Investing inflow:** 28 + 3 = **31**.
>
> **Check:** 800 − 670 = 130. The gain is subtracted because it sits inside the 28 reported under investing. The loss is added back because no one paid out 6. The company received 3.

> [!question] Transfer: the good-news press release  
> A hotel company announces, "Net profit up 50%, prepared under GAAP."
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Net profit | 40 | 60 |
| Depreciation | 30 | 12 |
| Gain on property sale (price 100) | 0 | 15 |
>
> There is no stock-based pay and there are no timing gaps. The notes say management lengthened the estimated life of its buildings. What happened to operating cash, and what would you investigate?

> [!check]- Answer & Why
>
> - **Year 1:** 40 + 30 = 70
> - **Year 2:** 60 + 12 − 15 = 57
>
> Operating cash fell by 13, about 18.6%, while profit rose by 50%. The 20 rise in profit breaks down like this:
>
| Source | Effect on profit |
| --- | --- |
| Weaker operating cash | (13) |
| Lower depreciation | +18 |
| Sale gain | +15 |
| **Total** | **+20** |
>
> Ask how much of the lower depreciation comes from the longer estimated life and how much from no longer owning the sold property. Also ask why the property was sold this year. These are **red flags**, meaning reasons to dig further. They are not proof of wrongdoing, and a GAAP label does not settle the question.

### Retention Anchors

**Decision triggers**

- See depreciation or amortization: add it back.
- See stock-based pay: add it back, then count the dilution.
- See a sale gain: subtract it. See a sale loss: add it back. Find the full price under investing.
- See profit rising while operating cash falls: check gains and estimate changes.

**Invariants**

- An add-back cancels a non-cash subtraction. It brings in no money.
- A sale price appears once, under investing (unless selling those assets is part of routine operations).

**Error traps**

- "Net profit is the cash the business generated."
- "More depreciation means more cash."
- "Stock-based pay costs owners nothing."
- Adding the gain because it sounds like good news.
- Putting only the gain or loss under investing instead of the whole sale price.

**Next:** customers who have not paid yet, unsold inventory and unpaid bills can also separate profit from cash. Those are the timing gaps in Profit to Cash II.
