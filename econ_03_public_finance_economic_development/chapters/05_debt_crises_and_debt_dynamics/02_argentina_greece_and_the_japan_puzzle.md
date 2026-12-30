## Argentina, Greece, and the Japan Puzzle

### Advance Organizer

In **Cities in Crisis**, New York and Detroit showed that a government can run short of cash when lenders stop lending and it cannot create money. This unit moves up to national governments. Many of them *can* create money, yet some still fail to pay. Others owe enormous sums and keep paying.

The problem to solve is this: **when you see a government's debt, what besides its size tells you whether it can break?**

Two terms first:

- A **bond** is a tradable IOU. A lender hands over money now, and the government promises interest and repayment on a set date.
- A **central bank** is the public institution that creates a country's money and steers short-term interest rates.

| You already have | This unit adds | The next unit adds |
| --- | --- | --- |
| Liquidity vs. solvency, rollover need, exchange rates | Which money is owed, who is owed, when, and what happens if payment fails | A closer look at how debt grows over time |

> [!question] Entry Prediction  
> Three national governments have debts of these sizes, compared with one year of national output (GDP):
>
> - **X:** a little over half of one year's output
> - **Y:** about one and a quarter years' output
> - **Z:** about two years' output
>
> Which of them failed to pay as promised? Write your guess, then name **one fact other than size** that you would want to know.

> [!check]- Answer & Why  
> X is Argentina in 2001 and Y is Greece in 2009. Both later failed to pay on the original terms. Z is Japan today, which has not.
>
> If you guessed that the biggest debtor must have failed, you used size alone. The missing facts are **which currency** is owed, **who** is owed, and **when** payment is due.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two made-up countries

Norland and Sudland each produce 100 billion of output a year, and each owes the equivalent of 100 billion.

|  | Norland | Sudland |
| --- | --- | --- |
| Owes | 100 billion crowns (its own money) | 100 billion US dollars (not its money) |
| Lenders | Mostly its central bank and local savers | Mostly foreign investment funds |
| Due this year | 10 billion crowns | 40 billion dollars |
| Collects taxes in | crowns | pesos |

At the start, 1 peso buys 1 dollar. Then trouble hits: lenders grow nervous, and the peso falls until it takes **2 pesos to buy 1 dollar**.

#### Worked example: what happens to Sudland?

Assume output stays at 100 billion pesos, so we can isolate the currency effect.

1. **Convert the total debt.** $100 \times 2 = 200$ billion pesos. *Why:* taxes arrive in pesos, so the burden must be measured in pesos.
2. **Compare it with output.** Before, the debt equalled one year's output. Now it equals two years'. *Why it matters:* Sudland borrowed nothing new, yet its debt became twice as heavy.
3. **Convert this year's bill.** $40 \times 2 = 80$ billion pesos. *Why:* this is the urgent number. It is 80% of a year's *entire output*, far more than a government could raise in spare tax money.
4. **Check the exit.** Sudland's central bank can create pesos but not dollars. Selling new pesos to buy dollars would push the peso down further.

Norland's debt is still 100 billion crowns, and its bill is still 10 billion crowns. A fall in the crown would raise the price of imports, but it would not change the number of crowns Norland owes.

#### Faded example: your turn

> [!question] Finish the third step  
> A country owes **20 billion dollars plus 100 billion pesos**. Output is 400 billion pesos. The exchange rate is 5 pesos per dollar.
>
> 1. Total debt in pesos: $20 \times 5 + 100 = 200$
> 2. Compared with output: $200 / 400$, or half a year's output
> 3. The rate moves to **10 pesos per dollar**, with output unchanged. What are the new total and its share of output?

> [!check]- Answer & Why  
> $20 \times 10 + 100 = 300$ billion pesos, and $300 / 400$ is three quarters of a year's output.
>
> Only the dollar part grew, from 100 to 200 billion pesos. The peso part stayed at 100. That is why the **mix** of currencies matters, not just the total.

#### Representational: follow one payment

```mermaid
flowchart TD
    A["A payment comes due"] --> B{"Will lenders lend<br/>the money again?"}
    B -->|Yes| C["New IOU replaces old<br/>No crisis today"]
    B -->|No| D{"Can spare tax money<br/>or savings cover it?"}
    D -->|Yes| E["Pay it"]
    D -->|No| F{"Can the country's own<br/>central bank create<br/>the money owed?"}
    F -->|Yes| G["Creating it is possible,<br/>but risks inflation.<br/>Government may still refuse to pay"]
    F -->|No| H["Outside rescue<br/>or sovereign default"]
```

#### Abstract: three concepts

1. **Currency of the debt** is the money the government promised to pay. The key test is whether the country's own monetary system can create it.
2. **Creditor base and maturity** describe who holds the debt and when each part falls due. Together they set how much must be re-borrowed soon, and from whom.
3. **Sovereign default** means a national government fails to pay on the original terms. It may miss a payment, or it may force lenders to accept less money, later dates or lower interest.

**The rule to keep:** size tells you how much is at stake. Currency, lenders and dates tell you how easily a payment can fail.

#### Why dates matter: same debt, different calendar

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="100%" role="img" aria-label="Two repayment calendars for a debt of 200. One has four large yearly payments of 50; the other has twenty small yearly payments of 10.">  
 <title>Same 200 owed, two repayment calendars (svg_diagram)</title>  
 <text x="320" y="20" text-anchor="middle" font-size="15" font-weight="bold" fill="currentColor">Same 200 owed, two repayment calendars (svg_diagram)</text>  
 <text x="140" y="44" text-anchor="middle" font-size="13" fill="currentColor">Short: 50 due each year, 4 years</text>  
 <g fill="`#c2571a`">  
 <rect x="45" y="60" width="38" height="150" /><rect x="95" y="60" width="38" height="150" /><rect x="145" y="60" width="38" height="150" /><rect x="195" y="60" width="38" height="150" />  
 </g>  
 <text x="465" y="160" text-anchor="middle" font-size="13" fill="currentColor">Long: 10 due each year, 20 years</text>  
 <g fill="`#2a78a8`">  
 <rect x="318" y="180" width="11" height="30" /><rect x="333" y="180" width="11" height="30" /><rect x="348" y="180" width="11" height="30" /><rect x="363" y="180" width="11" height="30" /><rect x="378" y="180" width="11" height="30" /><rect x="393" y="180" width="11" height="30" /><rect x="408" y="180" width="11" height="30" /><rect x="423" y="180" width="11" height="30" /><rect x="438" y="180" width="11" height="30" /><rect x="453" y="180" width="11" height="30" /><rect x="468" y="180" width="11" height="30" /><rect x="483" y="180" width="11" height="30" /><rect x="498" y="180" width="11" height="30" /><rect x="513" y="180" width="11" height="30" /><rect x="528" y="180" width="11" height="30" /><rect x="543" y="180" width="11" height="30" /><rect x="558" y="180" width="11" height="30" /><rect x="573" y="180" width="11" height="30" /><rect x="588" y="180" width="11" height="30" /><rect x="603" y="180" width="11" height="30" />  
 </g>  
 <line x1="30" y1="210" x2="625" y2="210" stroke="currentColor" stroke-width="1" />  
 <text x="140" y="232" text-anchor="middle" font-size="12" fill="currentColor">years 1 to 4</text>  
 <text x="465" y="232" text-anchor="middle" font-size="12" fill="currentColor">years 1 to 20</text>  
 <text x="320" y="258" text-anchor="middle" font-size="12" fill="currentColor">Bar height = amount that must be repaid or re-borrowed that year</text>  
</svg>

Now suppose lenders raise the interest rate from 2% to 5%, and each year's due amount is re-borrowed at the start of that year.

- **Short calendar:** 50 gets the new rate in year one. Extra interest is $50 \times 0.03 = 1.5$.
- **Long calendar:** only 10 does. Extra interest is $10 \times 0.03 = 0.3$.
- **Once everything has been replaced:** both pay $200 \times 0.03 = 6$ extra a year.

*Why:* old bonds keep their old rate until they fall due. Long dates **delay** the pain and buy time to respond. They do not remove it.

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

- **Currency:** a government taxes mostly in home money. If it owes someone else's money, it must obtain that money through trade, new loans or a rescue.
- **Lenders:** local banks, insurers and pension funds often need assets in home money, so they tend to stay longer. A central bank is very unlikely to stage a sudden exit. Foreign funds can leave more readily. These are tendencies, not guarantees.
- **Dates:** a debt is tested when it falls due. A large bill due next month is a liquidity problem, even for a borrower that might manage over ten years.

#### Three real cases

**Argentina.** By law, one peso was worth one dollar. About 97% of the government's debt was in foreign money, so its safety depended on that link holding. The government defaulted in December 2001, during a long recession, and dropped the link the following month. Measured against a year's output, the debt then exploded from 62% to 164%. Estimates differ between sources, but all show a huge jump. The jump came *after* the default. The risk of it was one reason lenders had already lost confidence. [intereconomics +2](https://www.intereconomics.eu/contents/year/2016/number/4/article/can-argentinas-experience-help-predict-the-effects-of-a-potential-grexit.html)

**Greece.** Greece used the euro, a currency shared with other countries, so its government could not order new euros to pay its bills. In late 2009, a new government revealed that the year's budget shortfall was almost double the earlier estimate. Lenders pulled back while an 8.5-billion-euro bond was due on 19 May 2010, and European governments and the International Monetary Fund (a lender funded jointly by member countries) stepped in. In 2012, private holders took a 53.5% cut to the face value of their bonds. That cut is called a **haircut**. [apps.dtic.mil +2](https://apps.dtic.mil/sti/pdfs/ADA517744.pdf)

The sequel is revealing. Greek debt was still about 160% of a year's output in 2023, but much of it was now owed to official European lenders, with one major block of loans averaging 42.5 years to repayment. The currency was the same. The lenders and dates were very different. Budgets and the economy changed too, so this is not a clean experiment. [collections.fes.de](https://collections.fes.de/publikationen/download/ftpack/plain/450116)

**Japan.** Government debt was roughly 207% of a year's output in the latest estimate used here. Yet the borrowing is nearly all in yen, with an average of about nine years to repayment. In June 2026, the Bank of Japan alone held 46.7% of government bonds, not counting very short-term bills. Most of the remaining bonds sat with domestic institutions. [imf](https://www.imf.org/en/publications/fandd/issues/2026/09/japans-debt-beyond-the-headlines-anand/index.md)[yxinsights](https://www.yxinsights.com/p/what-are-jgbs)

#### The Japan puzzle is not "Japan is safe forever"

`[Inference]` Currency, lenders and dates explain much of why Japan has avoided a crisis at a debt size far above Argentina's. They are not the whole story. The government also owns large financial assets, for example.

The cushion can also change:

- The Bank of Japan raised its policy interest rate to 1.5% on 18 December 2026. [regardsofwallstreet](https://www.regardsofwallstreet.com/news/bank-of-japan-rate-decision-december-18-2026-what-time)
- The IMF expects interest payments to about double between 2025 and 2031 as old debt is replaced. [imf](https://www.imf.org/en/publications/fandd/issues/2026/09/japans-debt-beyond-the-headlines-anand/index.md)
- Foreigners held about half of the very short-term bills in June 2026, even though they held a small share of longer bonds. [mof](https://www.mof.go.jp/english/policy/jgbs/reference/Others/holdings01.pdf)

#### Misconception 1: "There is one debt level that triggers crisis"

- **Predict:** if so, Japan should have failed long before Argentina.
- **Refute:** Argentina defaulted with debt far smaller, compared with its output, than Japan's.
- **Repair:** size still matters, because a bigger debt means a bigger interest bill when rates rise. Read it together with currency, lenders, dates and the budget's ability to pay. None of these alone is a verdict.

#### Misconception 2: "Countries cannot default"

- **Predict:** a government can always tax more or create money, so every bond gets paid.
- **Refute:** Argentina and Greece could not create what they owed. Even own-money debt can fail: in 1998 Russia suspended payment on some ruble-denominated government bonds. [newbagehot.yale.edu](https://newbagehot.yale.edu/node/257)
- **Repair:** taxing has political and economic limits. Creating money can bring high inflation and a falling currency. A government may judge default less damaging. Unlike Detroit, it has no ordinary bankruptcy court to run the process, so it bargains with lenders.

---

### Contrasting Cases

| Case | Currency | Lenders and dates | Outcome | What it teaches |
| --- | --- | --- | --- | --- |
| Argentina 2001 | Mostly foreign money | Lenders lost confidence | Default | Foreign-money debt can break at a moderate size |
| Greece 2010–12 | Shared euro it did not control | Large bills due; lenders pulled back | Rescue, then haircut | A familiar currency is not the same as a controllable one |
| Russia 1998 | Own ruble | Short-dated bonds under heavy pressure | Payment suspended | Own money does not rule out default |
| Japan, late 2026 | Own yen | Large central bank and domestic holdings; long average dates | No default | A very large debt can be carried under favourable terms |

**A non-example.** A government pays every bond in full and on time, but 40% inflation means the money buys much less. Lenders have suffered a real loss. It is still **not** a default in the usual sense, because the stated payment was made. Recall the difference between nominal and real values.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the three things to check besides size. For each, say in one sentence how it can cause or prevent a missed payment.

> [!check]- Answer & Why
>
> - **Currency:** if the government cannot create the money owed, it must get it from others. A fall in its own currency also makes that debt heavier.
> - **Lenders:** holders who are likely to re-lend reduce the chance of a cash gap. Holders who can leave quickly raise it.
> - **Dates:** more falling due soon means more must be re-borrowed soon. Long dates buy time.
>
> A list without the "how" is not enough, because a new case will not arrive labelled.

> [!question] 2. Discrimination  
> Which are sovereign defaults?
>
> - (a) A government pays its own-money bond on time during high inflation.
> - (b) A government makes holders swap bonds due next year for bonds due in ten years, with no real choice.
> - (c) A city files for bankruptcy.
> - (d) A government misses a dollar interest payment and does not make it good within the allowed time.

> [!check]- Answer & Why  
> **(b) and (d).** In (b), no payment has been "cancelled", but the original terms were broken by force. In (d), the promised payment was not made.
>
> (a) reduces what lenders can buy but keeps the stated promise. (c) is a default risk or failure by a **city**, not a national government.

> [!question] 3. New case  
> **Alta** owes 40% of a year's output. Of that debt, 90% is in dollars and half falls due within 12 months, mostly to foreign funds.  
> **Baja** owes 150%, in its own money, mostly to domestic pension funds, with an average of 12 years to repayment.
>
> (i) Which is more exposed to a sudden payment crisis? (ii) If it takes twice as many of Alta's pesos to buy a dollar, and peso output is unchanged, what does its debt become compared with output? (iii) Name one fact that could change your verdict.

> [!check]- Answer & Why  
> (i) **Alta.** It needs a lot of foreign money soon from lenders who may leave.
>
> (ii) The dollar part is $40 \times 0.9 = 36$ per 100 of output, and the peso part is 4. Doubling the dollar part gives $72 + 4 = 76$ per 100 of output.
>
> (iii) Examples: Alta holds a large stock of dollars or has a dependable rescue loan. Baja's debt turns out to be heavily short-dated, or its pension funds start selling and cannot be replaced. "Baja owes more" is not enough on its own to reverse the call.

> [!question] 4. Link back to the cities  
> New York in 1975 could not sell the new short-term IOUs it needed to pay old ones. What would be the same, and what could differ, for a national government borrowing in its own money?

> [!check]- Answer & Why  
> **Same:** both face rollover need. A borrower that depends on new loans to repay old ones is in trouble when lenders stop.
>
> **Different:** the national government's central bank may be able to create the money or buy the bonds, if law and policy allow. New York had no such tool of its own. That option can prevent a cash shortage, but it does not make the underlying budget costless or sound, and it can bring inflation.

---

### Retention Anchors

**Primitives**

- **Currency of the debt:** what must be paid, and can the home monetary system create it?
- **Creditor base and maturity:** who is owed, and how soon?
- **Sovereign default:** original terms broken by a national government.

**Causal edges**

- Home currency falls → foreign-money debt gets heavier.
- More debt due soon + lenders refuse → cash gap.
- Longer dates → higher rates reach the budget more slowly.
- Cash gap in money the government cannot create → rescue or default.

**Refuted**

- ✗ One debt level predicts crisis.
- ✗ Countries cannot default.
- ✗ Borrowing in your own money makes you completely safe.

**One-line recall:** *How much, in what money, to whom, and by when?*
