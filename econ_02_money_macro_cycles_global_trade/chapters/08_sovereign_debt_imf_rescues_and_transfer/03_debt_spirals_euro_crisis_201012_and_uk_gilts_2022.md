## Debt Spirals: Euro Crisis 2010–12 and UK Gilts 2022

### Advance Organizer

You already know how a government's debt ratio moves. This unit shows how **market reactions can change that arithmetic**, sometimes within days.

Three refreshers:

- **SVB 2023:** selling assets whose market value has fallen can turn a cash shortage into a solvency problem.
- **Quantitative easing and tightening:** a central bank can buy bonds by creating reserves, or shrink its bond holdings.
- **Debt dynamics:** the debt ratio tends to rise when the interest rate exceeds growth, unless the primary surplus (the budget surplus before interest) is large enough.

Four words you need:

| Word | Plain meaning |
| --- | --- |
| **Bond** | A tradable IOU: it promises set payments on set dates |
| **Yield** | The yearly return a buyer gets at today's price, in effect the market interest rate on that IOU |
| **Gilt** | A UK government bond |
| **Basis point** | One hundredth of a percentage point, so 100 basis points = 1 point |

### Entry Prediction

> [!question] Commit before reading on  
> It is early 2011. Two governments are running large budget deficits.
>
> - **Country A:** government debt of 72% of GDP. It borrows in a currency that its own central bank cannot create at will.
> - **Country B:** government debt of 89% of GDP. It borrows in a currency that its own central bank issues.
>
> Which pays the higher interest rate on 10-year bonds, and why?

> [!check]- Answer & Why  
> **Country A pays more.** A is Spain and B is the UK. UK debt stood at 89% of GDP against Spain's 72%, yet in early 2011 Spain's 10-year yield was about 200 basis points higher.  
> [tchpc.tcd.ie](https://ojs.tchpc.tcd.ie/index.php/esr/article/view/52/45)[cdn.ceps.eu](https://cdn.ceps.eu/wp-content/uploads/2011/05/WD%20346%20De%20Grauwe%20on%20Eurozone%20Governance.pdf)  
> One leading explanation, from the economist Paul De Grauwe, is that lenders to Spain had to ask whether the cash would be there when bonds fell due. Lenders to the UK knew the Bank of England could supply pounds. The two countries differed in other ways too (Spain had a housing bust and very high unemployment), so this is not a controlled experiment.
>
> If you picked B because it owed more, keep that instinct. Debt size matters, but it is not the whole story.

### Intuition to Formalism

#### Episode 1: UK gilts, September 2022

On 23 September 2022 the UK government announced large tax cuts, to be paid for by borrowing. Lenders demanded higher yields. By 28 September, the 30-year gilt yield had risen 130 basis points in three trading days. [bankofengland](https://www.bankofengland.co.uk/quarterly-bulletin/2023/2023/financial-stability-buy-sell-tools-a-gilt-market-case-study)

**Step 1: why a higher yield means a lower price.** Take a simplified bond that pays £100 once, in 30 years. Its price today is that £100 discounted by the yield. The yields here are illustrative.

| Yield | Price today |
| --- | --- |
| 3.7% | $100 / 1.037^{30} \approx 33.6$ pounds |
| 5.0% | $100 / 1.05^{30} \approx 23.1$ pounds |

A rise of 1.3 points cuts the price by about **31%**. The promised £100 has not changed. Buyers now insist on a higher return, so they pay less today. Long-dated bonds swing the most because the discounting repeats over many years.

**Step 2: who was exposed.** Many UK pension schemes used **liability-driven investment (LDI)** funds. These funds held gilts so that their assets would move in line with the pensions owed in the distant future. Many used **leverage**, meaning borrowed money on top of their own, with the gilts pledged as **collateral** (security the lender can seize).

**Step 3: worked example of one fund** (toy numbers, rounded).

|  | Start | Gilts fall 30% | After forced sale |
| --- | --- | --- | --- |
| Gilts held (asset) | 100 | 70 | 25 |
| Borrowed (liability) | 60 | 60 | 15 |
| Net worth | 40 | 10 | 10 |
| Assets ÷ net worth | 2.5 | 7.0 | 2.5 |

- The whole loss of 30 comes out of net worth, because the debt does not shrink when the collateral does.
- The lender now has a thin safety cushion and issues a **margin call**: a demand for more cash or collateral, quickly.
- With no fresh money, the fund gets back to 2.5 by selling 45 of its remaining 70 and repaying 45 of debt.

**Step 4: close the loop.** One fund selling is harmless. Many funds selling the same long gilts at once pushes the price down again, which triggers new margin calls. This is **forced selling**: selling because you must, not because you think the price is right.

```mermaid
flowchart TD
    A["Tax-cut plan surprises lenders"] --> B["Gilt yields up, gilt prices down"]
    B --> C["Leveraged funds lose net worth"]
    C --> D["Margin calls demand cash now"]
    D --> E["Funds sell gilts fast"]
    E -->|"pushes price down again"| B
    F["Bank of England buys temporarily"] -.->|"gives sales somewhere to go"| E
```

The Bank of England describes distressed forced selling by LDI funds producing fire-sale dynamics (a fire sale is dumping assets at knock-down prices). Its staff estimate that, before it stepped in, these investors faced about £66 billion in margin calls of one particular type (called variation margin). [bankofengland](https://www.bankofengland.co.uk/quarterly-bulletin/2023/2023/financial-stability-buy-sell-tools-a-gilt-market-case-study)[bankunderground](https://bankunderground.co.uk/2023/07/18/lifting-the-lid-on-a-liquidity-crisis)

> [!question] Faded step: you finish it  
> A fund holds 120 of gilts, funded by 90 of borrowing and 30 of its own money. Gilts fall 20%. It has no fresh cash and wants its original ratio of assets to net worth back. How much must it sell?

> [!check]- Answer & Why  
> Original ratio: $120 / 30 = 4$.  
> After the fall, assets are $96$, debt is still $90$, and net worth is $6$.  
> Target assets are $4 \times 6 = 24$, so it must sell $96 - 24 = 72$, which is three quarters of what is left.
>
> **Why so violent?** Higher starting leverage means a smaller fall destroys a larger share of net worth. A 20% price fall wiped out 80% of this fund's own money.

**How it was broken.** On 28 September the Bank offered to buy long-dated gilts. The 30-year yield fell by more than 100 basis points that day. It drifted back up in the following days, while concerns about the government's budget plans remained unaddressed. In all the Bank bought £19.3 billion between 28 September and 14 October. The government then replaced its finance minister and reversed most of the tax cuts. The central bank bought **time**; it did not repair the budget plan. [committees.parliament.uk +2](https://committees.parliament.uk/publications/30136/documents/174584/default)

#### Episode 2: the euro area, 2010–12

The spark was Greece. In late 2009 it revealed a budget deficit of 12.7% of GDP, more than double the earlier figure. Lenders then began asking who else might not repay. Ireland and Portugal lost affordable market access, and by 2011–12 the fear had reached Spain and Italy, whose 10-year yields at times exceeded 7%. [rpc.cfainstitute.org](https://rpc.cfainstitute.org/blogs/enterprising-investor/2011/european-sovereign-debt-crisis-overview-analysis-and-timeline-of-major-events?page=4)

**The price of fear.** A **risk premium** is the extra yield lenders demand above a safe rate to cover the chance of not being paid in full. In the euro area it was usually read as the **spread**: a country's yield minus Germany's.

**Worked example.** The safe one-year rate is 2%. Lenders see a 4% chance of default, in which case they lose half of everything due. What yield $y$ makes them expect to do as well as on the safe bond?

1. Expected share received: $1 - (0.04 \times 0.5) = 0.98$.
2. Set expected payoffs equal: $0.98 \times (1+y) = 1.02$.
3. Solve: $y = 1.02/0.98 - 1 \approx 4.08\%$.

The premium is about **2.1 points**. Real premiums also pay for bearing uncertainty and for the difficulty of selling in a panic.

**Why the premium can prove itself right.** Governments rarely repay all their debt from savings. They **roll it over**, borrowing anew to repay what falls due. So a higher yield gradually becomes a higher interest bill.

Take a toy government with debt of 90% of GDP and nominal GDP growth of 3%. Assume the largest primary surplus its voters will sustain is 2% of GDP. The surplus needed to hold the debt ratio steady is roughly $(r-g) \times d$, where $r$ is the interest rate, $g$ is growth and $d$ is the debt ratio.

| Lenders' mood | Interest rate once rolled over | Surplus needed | Can it deliver? | Outcome |
| --- | --- | --- | --- | --- |
| Calm | 3% | $(0.03-0.03) \times 0.9 = 0$ | Yes | Repays, so calm was justified |
| Fearful | 7% | $(0.07-0.03) \times 0.9 = 3.6\%$ of GDP | No | Defaults, so fear was justified |

The government and its starting debt are identical in both rows. Only lenders' belief differs. This is a **self-fulfilling rollover crisis**: fear of non-payment raises the cost of rolling over until non-payment becomes likely.

The damage is not instant. If one sixth of the debt rolls over each year, the average rate in year one rises only to about 3.7%. But lenders look ahead, and short-term debt speeds everything up.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 230" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Interest-rate danger line (svg_diagram)</title>  
<text x="350" y="20" text-anchor="middle" font-size="15" fill="currentColor">Where the interest rate sits decides the outcome (svg_diagram)</text>  
<rect x="60" y="90" width="320" height="40" fill="`#2e9e6b`" opacity="0.3" />  
<rect x="380" y="90" width="260" height="40" fill="`#d9534f`" opacity="0.3" />  
<line x1="60" y1="130" x2="640" y2="130" stroke="currentColor" stroke-width="2" />  
<line x1="380" y1="65" x2="380" y2="145" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<text x="380" y="58" text-anchor="middle" font-size="13" fill="currentColor">Tipping rate 5.2%</text>  
<circle cx="160" cy="110" r="8" fill="currentColor" />  
<text x="160" y="165" text-anchor="middle" font-size="13" fill="currentColor">Calm: 3%</text>  
<circle cx="560" cy="110" r="8" fill="currentColor" />  
<text x="560" y="165" text-anchor="middle" font-size="13" fill="currentColor">Fearful: 7%</text>  
<text x="240" y="85" text-anchor="middle" font-size="13" fill="currentColor">Debt can be carried</text>  
<text x="500" y="85" text-anchor="middle" font-size="13" fill="currentColor">Debt ratio keeps rising</text>  
<text x="350" y="205" text-anchor="middle" font-size="13" fill="currentColor">A credible backstop aims to keep the rate left of the dashed line</text>  
</svg>

**The second loop: banks and government.** Euro-area banks held many bonds of their own government. Toy bank: 80 of loans, 20 of government bonds, and 6 of capital. If the bonds lose 15% of their value and the loss is counted, capital drops from 6 to 3.

A bank does not simply pass deposits along to borrowers: lending creates deposits, and **capital** limits how much risk the bank can carry. So the bank cuts lending. The economy weakens, tax revenue falls, and the government may have to rescue the bank with more borrowing. Yields rise again. This two-way trap is a **doom loop**.

```mermaid
flowchart TD
    Y["Government yield rises"] --> I["Rollover costs more"]
    I --> W["Debt outlook worsens"]
    W --> Y
    Y --> P["Banks' government bonds lose value"]
    P --> K["Bank capital shrinks"]
    K --> L["Less lending, possible bailout"]
    L --> W
```

#### The invariant rule

> **A spiral exists when a fall in the price of a debt causes actions, or costs, that push that price down further.**

For the government loop, there is a tipping rate $r^*$. Let $s_{max}$ be the largest primary surplus the government can sustain:

$$
r^* = g + \frac{s_{max}}{d}
$$

In the toy case, $r^* = 0.03 + 0.02/0.9 \approx 5.2\%$. This is a teaching model: in reality nobody knows $s_{max}$ or future growth precisely.

| Situation | Meaning |
| --- | --- |
| Even the fearful rate is below $r^*$ | Robust: fear cannot sink it |
| Calm rate below $r^*$, fearful rate above | **Vulnerable**: either outcome is possible |
| Even the calm rate is above $r^*$ | Unsustainable: calming markets is not enough |

> [!question] Faded step  
> Debt is 120% of GDP, nominal growth 2%, maximum surplus 3% of GDP. The calm rate is 2% and the fearful rate 6%. Find $r^*$ and say which row applies.

> [!check]- Answer & Why  
> $r^* = 0.02 + 0.03/1.2 = 0.045$, or 4.5%.  
> Since $2\% < 4.5\% < 6\%$, it is **vulnerable**. A backstop that credibly keeps borrowing costs below 4.5% can select the good outcome. If the calm rate were 5%, the same promise could not work without the central bank or someone else absorbing a continuing gap.

### First-Principles Mechanism & Misconceptions

#### Why a central bank can break the loop

A private buyer can run out of money, and fears losing it. A central bank can create reserves in **its own currency** without a fixed limit. If everyone believes it will buy, holders have less reason to race for the exit.

That is why words can work. On 26 July 2012 the European Central Bank (ECB) president, Mario Draghi, signalled that the bank would do what was needed to save the euro. A bond-buying programme called Outright Monetary Transactions (OMT) followed. Spanish and Italian yields fell substantially, and OMT brought spreads down without a single euro being spent under it. [cepr](https://cepr.org/index%2ephp/voxeu/columns/saving-euro-self-fulfilling-crisis-and-draghi-put)[cepr](https://cepr.org/article/how-did-ecb-save-eurozone-without-spending-single-euro)

#### What it costs

| Cost or limit | Why it arises |
| --- | --- |
| **Clash with inflation control** | Buying bonds pushes yields down while the bank may be trying to tighten. In 2022 the Bank of England was raising its policy rate, and it delayed planned bond sales |
| **Weaker discipline** | A borrower or fund expecting rescue may take more risk (often called **moral hazard**) |
| **Losses and who bears them** | Bought bonds can fall further; in a currency union, members share that exposure |
| **Strings and politics** | OMT was open only to governments that accepted agreed budget and reform commitments, and it was contested in law and politics |
| **No cure for bad arithmetic** | Buying cannot make an unpayable debt payable without shifting the loss to someone |

The Bank of England limited these costs by making its purchases temporary and narrow. It completed selling the £19.3 billion back in January 2023. [bankofengland](https://www.bankofengland.co.uk/news/2023/january/boe-completes-unwind-of-recent-financial-stability-gilt-purchases)

#### Misconception 1: "Markets only turn on governments that are already insolvent"

> [!question] Predict  
> Before the 2008 crisis, did Spain and Ireland have high or low government debt compared with Germany?

> [!check]- Answer & Why  
> **Low.** In 2007 Spain's debt was roughly 36% of GDP and Ireland's roughly 25%, against more than 60% for Germany.

**Refute.** Low starting debt did not protect them. Their weaknesses were hidden in property booms and banks. De Grauwe and Ji also found that much of the 2010–11 rise in several countries' spreads was not explained by rising debt ratios, but by negative market sentiment. [lirias.kuleuven.be](https://lirias.kuleuven.be/retrieve/cf3530bb-e3b3-4e23-a3ff-23d86f5e778d)

**Repair.** Markets can turn on a government that is **solvent at calm rates but not at panic rates**. Fear does not strike at random: it targets weak spots such as large rollover needs, fragile banks or poor growth. Greece shows the other side, where the underlying finances were themselves badly broken.

Spain had also run a current account deficit of nearly 10% of GDP before the crisis. A deficit is not itself a loss, since it can fund useful investment. The risk lay in relying on foreign lenders to keep lending.

#### Misconception 2: "Borrowing in your own currency rules out market turmoil"

> [!question] Predict  
> The UK borrows in pounds, and its central bank creates pounds. What could still go wrong in a sell-off?

> [!check]- Answer & Why  
> Prices can still crash, leveraged holders can still be forced to sell, and the exchange rate can fall. In September 2022 the pound hit a record low of about 1.03 against the dollar. [suerf](https://www.suerf.org/wp-content/uploads/2024/02/SUERF-Policy-Brief-790_Chen-Kemp.pdf)

**Refute.** The UK was not about to run out of pounds, yet its bond market seized up.

**Repair.** Your own currency greatly reduces the risk of being **unable to pay**. It does not remove the risk of **falling prices**, higher borrowing costs, a weaker currency or inflation. It gives you a tool, and using that tool has a price.

**Why this is not household debt.** A household cannot tax, create money or expect to roll over debt indefinitely. A government may do all three. A euro-area government can tax, but it cannot create euros on its own authority, which puts it closer to a country holding a very hard currency peg.

### Contrasting Cases

| Case | What started the pressure | What amplified it | Could a central-bank promise help? |
| --- | --- | --- | --- |
| **UK gilts 2022** | Surprise borrowing plan | Leveraged funds forced to sell | Yes, for the market seizure; not for the budget plan |
| **Spain and Italy 2011–12** | Spreading default fear | Rollover costs and bank holdings | Yes, strongly, once the ECB committed |
| **Greece 2010–12** | Revealed deficits and heavy debt | Recession, rising yields, weak banks | Only partly; the underlying gap remained |
| **Not a spiral: orderly rate rises** | Central bank raises its policy rate to fight inflation | Nothing feeds back; holders adjust without fire sales | No rescue needed; lower prices are part of tightening |

The last row is the key non-example. **A falling bond price alone is not a spiral.** Look for the arrow that runs back to the price.

To apply this to a new episode, ask four questions:

1. **Loop:** who is forced to sell, or forced to borrow again at the new rate?
2. **Cash or value:** would they be sound at calm prices?
3. **Currency:** can a central bank create what is owed, and will it?
4. **Price of rescue:** what happens to inflation control, incentives and loss-bearing?

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain in four or five causal links how a rise in gilt yields fed on itself in 2022.

> [!check]- Answer & Why  
> Higher yields → lower gilt prices → leveraged funds' net worth shrinks → margin calls → forced gilt sales → still lower prices and higher yields.
>
> The link people miss is leverage. Without borrowed money and collateral calls, a holder could simply wait, and the loss would not force a sale.

> [!question] 2. Discrimination  
> Which of these is most clearly a spiral, and why?
>
> - (a) Yields rise 1 point as lenders expect higher inflation. Holders have no borrowing and do nothing.
> - (b) A government's yield rises, its banks lose capital on its bonds, and it must borrow to rescue them.
> - (c) A government announces that it will borrow less, and bond prices rise.

> [!check]- Answer & Why  
> **(b).** The fall in bond prices creates more government borrowing, which pressures prices again.  
> (a) is a one-time repricing with no feedback, although it could start a spiral if someone were leveraged.  
> (c) moves prices the other way and shows no self-reinforcing step.

> [!question] 3. Novel transfer  
> Lorvia is an invented country with its own currency and central bank. Most of its government debt is in US dollars and falls due within a year. Its foreign-exchange reserves cover a third of that amount. Lenders suddenly refuse to roll over. Can the central bank end this the way the ECB's promise did? Name one cost of trying to fill the gap by creating local currency.

> [!check]- Answer & Why  
> **Not by the same means.** The central bank cannot create dollars. Its credible firepower is limited to reserves and any dollars it can borrow, and they fall well short, so each lender has a reason to get out first.
>
> Creating local currency and swapping it for dollars tends to weaken the exchange rate. That raises the local-currency burden of the dollar debt and can push up inflation through import prices. Having "its own currency" helps far less when the debt is not in that currency.

> [!question] 4. Spiral link: IOUs and transmission  
> (i) Why does short-term debt make a self-fulfilling crisis more likely?  
> (ii) Name two routes by which the UK gilt shock could reach households or prices.

> [!check]- Answer & Why  
> (i) More debt must be rolled over soon, so higher rates reach the interest bill faster and a refusal to lend creates an immediate cash need. This is the rollover and default link from your first look at IOUs.
>
> (ii) Any two:
>
> - **Borrowing costs:** higher gilt yields raise mortgage and business loan rates.
> - **Asset prices:** lower bond values reduce wealth and collateral.
> - **Bank credit:** uncertainty and losses make lenders tighten.
> - **Exchange rate:** a weaker pound raises import prices.
>
> Note the tension: higher loan rates restrain spending, while a weaker pound adds to inflation.

### Retention Anchors

**Primitives**

- **Risk premium:** extra yield for the chance of not being paid in full, among other risks.
- **Self-fulfilling rollover crisis:** fear raises rates enough to make the feared default likely.
- **Forced selling and doom loops:** a price fall triggers actions that push the price down again.

**Causal edges**

- Yield up → existing bond price down.
- Price down + leverage → margin call → forced sale → price down.
- Yield up → dearer rollover → weaker debt outlook → yield up.
- Government bonds down → bank capital down → less credit or a bailout → weaker public finances.
- Credible buyer in the right currency → less reason to flee → loop can stop.

**Refuted**

- "Only insolvent governments get attacked." A solvent but vulnerable one can be pushed over.
- "Own currency means no turmoil." It eases the cash problem, not price, exchange-rate or inflation risk.
- "A central bank can fix anything." It can stop a panic; it cannot repair bad arithmetic for free.
