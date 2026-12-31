## Chapter 4 Synthesis: Returns, Growth and the Terminal Value

The chapter comes down to one chain of questions: **what does the new money earn, how much of it does growth need, and how long can that last?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Operating assets minus operating liabilities"] --> B["Invested capital"]
    B --> C["Average ROIC: describes all capital"]
    D["New investment"] --> E["Incremental return R: describes new capital"]

    E --> F{"R compared with required return r"}
    F -->|"R above r"| F1["Growth adds value"]
    F -->|"R equals r"| F2["Growth adds no value"]
    F -->|"R below r"| F3["Growth destroys value, even as profit rises"]

    G["Growth g"] --> H["Reinvestment rate = g / R"]
    E --> H
    H --> I["FCF = NOPAT x (1 - g / R)"]

    I --> J["Explicit forecast: years 1 to N"]
    I --> K["Terminal value at year N = FCF in year N+1 / (r - g)"]

    L["Competition (inference)"] -->|"pulls R toward r"| E
    M["Checks: g below r, finite life, consistent inflation"] --> K

    J --> N["Discount to today"]
    K --> N
    N --> O["Value today"]
    O --> P["Compare with price, or reverse-solve for the g or R required"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you swap them |
| --- | --- | --- | --- |
| **Average ROIC** vs **incremental return** | Describing how the whole business performs now | Judging the next project or forecasting growth | Strong old assets hide a weak expansion |
| **Profit margin** vs **ROIC** | Asking how much of each sale is kept | Asking what the tied-up money earns | A healthy margin hides heavy capital needs |
| **Loan rate** vs **required return** | Working out the interest bill | Judging whether the use of money is worth its risk | A risky project looks good because debt is cheap |
| **NOPAT** vs **free cash flow** | Measuring operating profit and returns | Valuing the business | Growth appears to be free |
| **Required return $r$** vs **return on new capital $R$** | Discounting cash | Working out how much reinvestment growth needs | Value creation is judged backwards or missed |
| **Explicit forecast** vs **terminal value** | Conditions are still changing | The business has reached a steady state | A temporary boom repeats forever |
| **Perpetuity** vs **finite stream** | The business can continue indefinitely | A contract, mine or concession ends | You count cash that will never arrive |
| **No growth ($g=0$)** vs **full fade ($R=r$)** | No new growth investment is made | Growth occurs but earns only the required return | You expect the same FCF in both. Value matches at $\text{NOPAT}_{next}/r$, but the cash path differs |

### Interleaved Practice Set

> [!question] 1. The proud expansion  
> A delivery company earns NOPAT of 75 on invested capital of 500. It invests another 200, and NOPAT rises permanently to 91, with no further investment needed. The required return is 10%.
>
> The manager says: "We earn well above 10%, and profit went up." Was value created?

> [!check]- Answer & Why  
> **No. About 40 of value was destroyed.**
>
> - Old average ROIC = 75 / 500 = **15%**
> - Incremental return = 16 / 200 = **8%**
> - Value of the extra profit = 16 / 0.10 = **160**
> - Value created = 160 − 200 = **−40**
>
> The new average is 91 / 700 = 13%, still above 10%. The old business is covering for the new investment. Compare the **incremental** return with the required return.

> [!question] 2. The free-growth forecast  
> A DCF has a 5-year forecast with a present value of 300. Year 6 NOPAT is 120, growth is 4% forever and the required return is 10%. The analyst sets free cash flow equal to NOPAT. Your evidence suggests new capital will earn 16%.
>
> Correct the terminal value, then find the value today and the terminal share.

> [!check]- Answer & Why
>
> - The analyst's terminal value is 120 / 0.06 = **2,000**, which gets 4% growth for nothing.
> - Reinvestment rate = 4% / 16% = **25%**
> - Year 6 FCF = 120 × 0.75 = **90**
> - Terminal value at year 5 = 90 / 0.06 = **1,500**
> - Present value = 1,500 / 1.10⁵ ≈ **931**
> - Value today ≈ 300 + 931 = **1,231**
> - Terminal share ≈ 931 / 1,231 = **76%**
>
> Year 6 cash goes on top of the formula, and the result sits at year **5**. A 76% share means the final-year assumptions deserve close scrutiny.

> [!question] 3. The ten-year permit  
> A car park produces cash of 80 a year, flat. The first payment is one year from now. The permit allows exactly 10 more payments, with nothing left over afterward. The required return is 10%. A seller values it at 80 / 0.10 = 800. What is it worth?

> [!check]- Answer & Why  
> **About 492.**
>
> The seller's 800 includes payments after year 10. Those payments are worth 800 at year 10, or 800 / 1.10¹⁰ ≈ 308 today.
>
> Value = 800 − 308 ≈ **492**
>
> The formula's arithmetic is right, but it describes the wrong asset. Stop the cash where the legal right stops.

> [!question] 4. What does the price believe?  
> A business is priced at 1,500. Next year's NOPAT is 100, the required return is 10% and new capital earns 20%.
>
> (a) What perpetual growth rate does the price require?  
> (b) Could any growth rate below 10% justify this price if new capital earned only 10%?

> [!check]- Answer & Why  
> **(a) 5%.**
>
> $$
> 1{,}500 = \frac{100 \times (1 - g/0.20)}{0.10 - g}
> $$
>
> So $150 - 1{,}500g = 100 - 500g$, which gives $g = 5\%$.
>
> Check: reinvestment is 25%, FCF is 75, and 75 / 0.05 = 1,500.
>
> **(b) No.** When $R = r$, value is 100 / 0.10 = **1,000** at any valid growth rate. Faster growth uses up exactly as much value as it adds.
>
> Your next question is whether 5% growth **and** a 20% return can both last.

### Novel Transfer Challenge

> [!question] The cold-storage sale  
> You are asked to buy a cold-storage business for **500**.
>
> - Book invested capital is 100, because the warehouses are old and heavily depreciated.
> - Next year's NOPAT is 40. Assume this fairly reflects the cost of keeping the warehouses working.
> - The assets could be sold today for 300.
> - The seller says: "We earn 40%. Assume 4% growth forever at that return."
> - Recent new warehouses in the industry earn about 12%.
> - Your required return is 10%.
>
> 1. What is the business worth under the seller's assumption, and under yours?
> 2. What return on new capital makes 500 a fair price at 4% growth?
> 3. You then learn that the land lease ends in 20 years, with no right to renew. What changes?

> [!check]- Answer & Why  
> **1. Value the same business two ways.**
>
| Case | Reinvestment rate | FCF | Value |
| --- | --- | --- | --- |
| Seller: $R$ = 40% | 10% | 36.0 | 36.0 / 0.06 = **600** |
| Evidence: $R$ = 12% | 33.3% | 26.7 | 26.7 / 0.06 ≈ **444** |
| Full fade: $R$ = 10% | 40% | 24.0 | 24.0 / 0.06 = **400** |
>
> The 40% is an average on a small book value. It does not show what new money will earn. On the evidence, paying 500 overpays by about **56**.
>
> **2. You need a 16% return on new capital.**
>
> $$
> 500 = \frac{40 \times (1 - 0.04/R)}{0.06} \Rightarrow R = 16\%
> $$
>
> To pay 500, you need a specific reason why this firm can earn 16% when others earn about 12%, and why rivals cannot close that gap.
>
> **3. The perpetuity no longer fits.** All three values assume cash continues forever. Forecast the cash only until the lease ends, including wind-down costs and any amount recovered from the assets. Reinvestment would probably fall in the later years too, so rebuild the cash flows instead of just cutting off the old ones. Recheck the 300 resale figure to see whether it already reflects the lease.
>
> **The trap to notice:** 40 / 100 = 40% sounds excellent, but your money is the **500** you pay, and 40 / 500 is 8% in the first year. That alone does not reject the deal, since later growth counts too. It does show that the seller's 40% is not your return.
