## Surcharge as Stand-In Devaluation: 1971 and Ecuador 2015

### Advance Organizer

**Where this fits.** You know that tariffs often miss the trade deficit. This unit asks what happens when a government uses a tariff on purpose to close an external payments gap.

**Three refreshers**

- **Impossible trinity:** a country cannot have a fixed exchange rate, free capital movement and independent monetary policy all at once.
- **Why tariffs miss:** the current account equals national saving minus investment, so a tariff that leaves that difference unchanged tends not to close the gap.
- **India at the WTO:** trade rules allow some import restrictions to protect the balance of payments, but the claim can be tested.

**The problem to solve.** A country is paying out more foreign money than it earns. It can devalue, tax imports or cut spending. Which of these is available, what does it do, and who bears the cost?

> [!question] Entry Prediction  
> A country uses the US dollar as its money. Its oil earnings collapse. To imitate a devaluation it cannot carry out, it adds an extra tax on many imports. Which important effect of a real devaluation will be **missing**?

> [!check]- Answer & Why  
> The boost to **exporters**. A devaluation makes imports dearer *and* makes each unit of export sales worth more in home money. An import tax does only the first. It can even hurt exporters who buy imported parts.

### Concrete-to-Abstract Model

#### Case 1: United States, 1971

Under the fixed-rate system of the time, foreign central banks could exchange dollars for US gold. US officials believed the dollar was too expensive, especially against the Japanese yen and German mark.

On 15 August 1971, President Nixon ended gold conversion and imposed a 10 percent surcharge on all dutiable imports (goods that already faced a tariff). The aim was to force other countries to revalue their currencies, meaning to raise their value against the dollar. [nber](https://www.nber.org/system/files/working_papers/w17749/w17749.pdf)

An **import surcharge** is an extra tariff stacked on top of existing tariffs, usually across many goods and announced as temporary.

In December, a deal signed at the Smithsonian Institution in Washington reset exchange rates, including a 16.9 percent revaluation of the yen, and the surcharge was removed. How much the surcharge itself caused this is uncertain: closing the gold window alone may have triggered enough speculative activity against the dollar. [nber](https://www.nber.org/system/files/working_papers/w17749/w17749.pdf)

#### Case 2: Ecuador, 2015

Ecuador had adopted the US dollar in 2000. This is **dollarization**: using a foreign currency as the country's own money. There is no national exchange rate to lower, and Ecuador's central bank cannot create dollars.

Banks there can still create dollar *deposits* by lending; they do not simply pass along earlier deposits. But they cannot create the dollar reserves needed to settle payments abroad.

Then two things happened together:

- Oil prices fell sharply.
- The dollar strengthened. Neighbouring Colombia's peso, for example, lost 33.6% of its value against the US dollar in 2015. Ecuador's goods became relatively expensive without Ecuador doing anything. [bk.mufg.jp](https://www.bk.mufg.jp/report/ecolatin2016/Colombia_MP_4Q15.pdf)

IMF (International Monetary Fund) staff reported that in 2015 the current account deficit worsened to US$2.2 billion (from 0.6 billion in 2014). [imf](https://www.imf.org/en/news/articles/2019/03/21/pr1985-ecuador-imf-executive-board-concludes-2016-article-iv-consultation-with-ecuador)

In March 2015 Ecuador imposed surcharges between 5% and 45%. The rates were tiered: 5 per cent on "non-essential capital and primary capital goods" (such as some machinery and materials), up to 45 per cent on final consumer goods, with 15 and 25 per cent tiers between. [wto](https://www.wto.org/english/news_e/news17_e/bop_24jul17_e.htm)[wto](https://www.wto.org/english/news_e/news16_e/bop_17feb16_e.htm)

#### The structure underneath

There are two basic ways to shrink an external gap.

- **Expenditure switching:** change relative prices so that buyers move from foreign goods to home goods (or foreigners buy more of yours).
- **Expenditure reducing:** shrink total spending, so imports fall along with everything else.

```mermaid
flowchart TD
    G["External gap: foreign money paid out exceeds money earned"]
    G --> SW["Switch spending: change relative prices"]
    G --> RD["Reduce spending: cut total demand"]
    SW --> DV["Devaluation"]
    SW --> SC["Import surcharge"]
    DV --> A["Imports dearer: imports fall"]
    DV --> B["Exporting pays more: exports rise"]
    SC --> C["Covered imports dearer: they fall"]
    SC --> D["Government collects revenue"]
    RD --> E["Imports fall"]
    RD --> F["Home sales and jobs fall too"]
    R["Dollarized: no national rate to devalue"] -.blocks.-> DV
    T["Trade commitments: need a legal justification"] -.limits.-> SC
```

**The invariant.** Whatever the tool, the current account still equals saving minus investment. A surcharge can change relative prices, but it narrows the overall gap only if saving also rises relative to investment. That can happen if households spend less in total, or if the government keeps the revenue instead of spending it.

A deficit is not automatically a loss: buyers received goods, and it can finance useful investment. The difficulty arises when the borrowing or asset sales that pay for it cannot be sustained.

### Worked → Faded Practice + Misconception Repair

#### Worked example: three tools, one gap

*Hypothetical country.* Imports are $100, exports are $80, so the gap is $20. Assume world prices stay fixed, there is no earlier tariff, and import volume falls 1% for each 1% rise in its home price. These are first-round estimates, holding other things equal.

**Tool A: a 10% surcharge on all imports**

1. The home price of imports rises 10%, so volume falls 10%.
2. Payments to foreigners fall from $100 to $90. The surcharge money does not go to foreigners.
3. Exports have no direct reason to change: $80.
4. New gap: $90-80=\$10$. Government revenue: $10\% \times 90=\$9$.

**Tool B: a 10% devaluation** (foreign money costs 10% more in home currency; assume the country has its own currency)

1. Imports again fall to $90, because their home price rises.
2. Exporters receive more home currency per sale. Assume they expand volume by 5%.
3. Export earnings become $80\times1.05=\$84$.
4. New gap: $90-84=\$6$. No tariff revenue.

In reality, trade volumes adjust slowly, so the gap may first widen (the J-curve). Debts in foreign currency also become heavier.

**Tool C: spending cuts**

1. Assume each $1 fall in total spending, after all multiplier rounds, cuts imports by $0.25.
2. To cut imports by the full $20, spending must fall by $20/0.25=\$80$.
3. Only $20 of that fall is imports. The other $60 is lost sales of home production, with jobs at risk.

The lesson is not that one tool always wins. Switching relies on buyers and producers responding. Reducing closes the gap through lower spending and, often, higher unemployment.

#### Faded practice

> [!question] Your turn  
> Same country. The government imposes a **20%** surcharge but exempts fuel and medicine, which are $40 of the $100 in imports.
>
> 1. What is the new gap?
> 2. How much revenue is collected?
> 3. What rate on the covered goods would close the whole gap? Solve $60(1-r)+40=80$ and interpret $r$.

> [!check]- Answer & Why
>
> 1. Covered imports fall from 60 to $60\times0.80=48$. Total imports are $48+40=88$, so the gap is **$8**.
> 2. Revenue is $0.20\times48=$ **$9.60**.
> 3. $60(1-r)=40$, so $r=1/3$, about **33%**.
>
> **Why:** exemptions shrink the base, so a high headline rate does less than it appears to. Closing the gap needs a much higher rate on the remaining goods, which strengthens the incentive to smuggle and raises costs for firms that use those goods.

The 1971 case shows the same gap between headline and coverage. The "10%" surcharge applied to only about 52 percent of U.S. imports. [nber](https://www.nber.org/system/files/working_papers/w17749/w17749.pdf)

#### Misconception 1: "A surcharge works exactly like a devaluation"

| Question | Devaluation | Import surcharge |
| --- | --- | --- |
| Which prices change? | Foreign money in general | Covered imports only |
| Direct help to exporters? | Yes | No |
| Tariff revenue? | No | Yes |
| Foreign-currency debt burden | Rises relative to home income | No direct exchange-rate effect |
| Trade-rule exposure | Usually not a tariff breach | Can breach tariff bindings |
| Ease of targeting | Broad | Rates and exemptions can differ |

One participant account of 1971 called the surcharge "an implicit devaluation on the import side". The last three words matter. A uniform import tax **paired with** an equal export subsidy would come much closer to a devaluation, although capital flows and debts could still behave differently. [nber](https://www.nber.org/system/files/working_papers/w17749/w17749.pdf)

With a floating currency there is another problem. Fewer imports mean less demand for foreign money, so the home currency may appreciate. This **exchange-rate offset** cheapens uncovered imports and squeezes exporters. A dollarized Ecuador had no national rate to create that offset, but it gained no export boost either.

#### Misconception 2: "Tariffs are only used to protect particular industries"

A tariff can have several purposes: raising revenue, bargaining, or saving foreign exchange. In 1971 the surcharge was a bargaining lever. Ecuador presented its surcharge as a balance-of-payments safeguard.

Purpose does not erase side effects. Both measures also shielded home producers from some competition.

#### What happened, and what the rules said

**1971.** The rules then came from the General Agreement on Tariffs and Trade (GATT), the forerunner of the WTO. A GATT review group considered that the surcharge, as a trade restrictive measure, was inappropriate, despite US disagreement and an IMF view that it could be justified temporarily. [nber](https://www.nber.org/system/files/working_papers/w17749/w17749.pdf)

**Ecuador.** WTO members were divided on whether the application of the import surcharge complied with WTO rules. After an earthquake in April 2016, the phase-out was delayed, and removal came in June 2017. [wto](https://www.wto.org/english/news_e/news17_e/bop_24jul17_e.htm)

The surcharge did not act alone. The UN's regional economic commission reported that public investment bore the brunt of the cuts in government spending in 2015. It also linked a mid-year upsurge in inflation to the surcharges. [repositorio.cepal.org](https://repositorio.cepal.org/server/api/core/bitstreams/b2f2cbb6-56fd-43ee-8b28-20eede28afaa/content)

So Ecuador was **switching and reducing at once**. A fall in imports cannot all be credited to the surcharge.

**Link to Argentina 2001–02.** Argentina's currency board blocked ordinary devaluation, leaving painful internal devaluation, then crisis and the end of the peg. Ecuador had gone further by giving up a national currency altogether. A surcharge offers a partial switching tool, but it does not supply dollars or restore exporters' competitiveness by itself.

**A recent echo.** Congress wrote a limited surcharge power for balance-of-payments problems into Section 122 of the Trade Act of 1974. A 10% *ad valorem* surcharge (a percentage of import value) under it ran from February to July 2026. In May, the US Court of International Trade ruled 2–1 that the proclamation had not identified the kind of payments deficit the law requires. The government appealed. The lesson: a trade deficit and a "balance-of-payments deficit" in a legal text need not mean the same thing. [pwc](https://www.pwc.com/ca/en/services/tax/publications/tax-insights/us-court-strike-down-section-122-tariffs-2026.html)

### Exit Check (Production & Transfer)

> [!question] A new case  
> Sarova pegs its currency through a currency board. Many firms owe debts in dollars. Its WTO tariff ceilings are close to the tariffs it already charges. Imports are $60 billion and exports $45 billion.
>
> A minister proposes a 15% surcharge, exempting one third of imports, and says it is "the same as a 15% devaluation."
>
> Assume no earlier tariff, fixed world prices, and a 1% fall in covered import volume for each 1% rise in price.
>
> 1. Calculate the new gap.
> 2. Explain two ways the claim is wrong.
> 3. What must Sarova consider under trade rules?
> 4. If the gap must close fully, what else could happen, and at what cost?
> 5. What would change if Sarova's currency floated?

> [!check]- Answer & Why
>
> 1. Covered imports are $40bn and fall to $40\times0.85=34$. Adding $20bn of exempt imports gives $54bn. The gap falls from **$15bn to $9bn**, other things equal.
> 2. The surcharge gives exporters no direct boost and leaves a third of imports untouched. Unlike devaluation, it raises tariff revenue and does not directly make dollar debts heavier by changing the exchange rate.
> 3. The surcharge would probably exceed Sarova's tariff ceilings. Sarova would need a valid balance-of-payments exception, consultation at the WTO, and a credible plan to remove the measure. Other members may dispute it.
> 4. Spending cuts could reduce imports further, but would also reduce home sales and employment. A higher surcharge would raise living and input costs and legal risk. Devaluing would require changing the currency-board rule and would worsen the burden of dollar debts. Financing the gap for a while can spread adjustment over time, if funds are available.
> 5. A floating currency could depreciate and do some switching without a tariff, though dollar debts would still become heavier. If Sarova added a surcharge, currency appreciation relative to where it would otherwise be could offset part of the effect.
>
> **Why:** a good answer checks the exchange-rate system, the legal limit, the size of the covered base and the total spending response before judging a tool.

### Retention Anchors

**Core primitives**

- **Import surcharge:** an extra, usually broad and temporary, tariff.
- **Expenditure switching:** changes *what* people buy.
- **Expenditure reducing:** changes *how much* people spend.
- **Dollarization:** foreign money replaces national money, so there is no national exchange rate to devalue.

**Causal edges**

- Devaluation → dearer imports **and** more rewarding exports.
- Surcharge → dearer covered imports + revenue, with no direct export boost.
- Spending cuts → fewer imports **and** fewer home sales.
- Surcharge under a float → possible appreciation → partial offset.

**Boundary conditions**

- Exemptions and weak buyer response reduce the effect.
- Imported inputs can turn an import tax into a burden on exporters.
- The overall gap depends on saving relative to investment.
- A balance-of-payments purpose does not automatically make a surcharge lawful.

**One question to carry forward:** *Which prices change, what happens to total spending, and which options do the currency system and trade commitments leave open?*
