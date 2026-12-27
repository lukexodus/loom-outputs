## Greece and Japan: Big Debts, Different Fates

### Advance Organizer

This unit opens the chapter on government debt. It builds on three ideas you already have:

- **IOUs over time:** a borrower can repay a debt, **roll it over** (borrow again to repay the old loan) or **default** (fail to pay as promised).
- **Foreign asset position:** a country can, as a whole, owe the rest of the world or be owed by it.
- **Impossible trinity:** a country cannot have a fixed exchange rate, free movement of money across borders and its own interest-rate policy all at once.

**The problem it solves:** a headline says a government has "huge debt". That alone does not tell you whether a crisis is near. You also need to know **what currency is owed, who can create it, and who holds the IOUs**.

Three terms come first:

| Term | Plain meaning |
| --- | --- |
| **Sovereign** | A national government acting as a borrower |
| **Government bond** | A tradable IOU from a government, with a set repayment date |
| **Yield** | The yearly interest rate a buyer earns at the bond's current market price |

> [!question] Entry Prediction  
> Around 2010, Government G owed about one and a quarter years' worth of its country's total yearly output. Government J owed about two years' worth. One of them soon could not pay private lenders in full. Which one, and what single fact would you want to know before betting?

> [!check]- Answer & Why  
> **G, which was Greece.** J was Japan, with the larger debt. The most useful fact is whether the government owes a currency that its own central bank can create. Debt size matters, but it does not settle the question by itself.

### Intuition to Formalism (Concreteness Fading)

#### Two episodes

**Greece.** Greece used the euro, a currency shared with other countries and issued under the European Central Bank (ECB). In late 2009 a new government revealed that budget deficits were far higher than previously thought. Lenders demanded much more interest, and by 2012 the market yield on Greek government bonds was closer to 30%. Other euro governments and international institutions provided emergency loans. Even so, March 2012 ended with a default on approximately €200 billion of bonds. [Wikipedia +2](https://www.wikipedia.org/wiki/Merkozy)

**Japan.** Japan owed far more relative to its output, yet in 2012 its government could borrow for ten years at about 1% a year. Its debt was in yen, its own currency. Most of it was held inside Japan, and Japan as a whole was a net lender to the rest of the world.

#### Worked example: a Japanese bond comes due

A ¥10 billion bond held by a pension fund must be repaid. A commercial bank also holds ¥10 billion of older government bonds that are not yet due. The government has no spare cash.

Japanese law generally bars the Bank of Japan from buying new bonds straight from the government. It can buy **existing** bonds from banks.

| Step | What happens, and why | Bank of Japan | Commercial bank | Government |
| --- | --- | --- | --- | --- |
| **A** | The Bank of Japan buys the old bonds, so the bank has funds it wants to place | Bonds **+10**; bank reserves owed **+10** | Bonds **−10**; reserves **+10** | No change |
| **B** | The government sells a new bond to the bank, to raise the repayment money | Bank reserves **−10**; government account **+10** | Reserves **−10**; new bond **+10** | Cash **+10**; bonds owed **+10** |
| **C** | The government repays the pension fund through its bank | Government account **−10**; bank reserves **+10** | Reserves **+10**; fund's deposit **+10** | Cash **−10**; bonds owed **−10** |

Add up the three rows:

- **Government:** it owes the same total as before. A new IOU replaced an old one.
- **Bank of Japan:** it holds 10 more in bonds and owes banks 10 more in reserves.
- **Commercial bank:** reserves and deposits are both 10 higher. Its bond total is unchanged.
- **Pension fund:** it swapped a bond for a deposit, so **broad money** rose by 10.

No saver's deposit was lent out to start this chain. The central bank **created reserves** by typing them into the bank's account in step A.

#### Faded example: the same bill inside a currency union

> [!question] Complete the chain  
> A euro-area government owes €10 billion today and has €2 billion in cash. Private lenders refuse to buy its new bonds.
>
> 1. The shortfall is €___ billion.
> 2. Can the government order its national central bank to create euros and buy bonds? ___
> 3. Name three ways the gap could still be closed or left unpaid.

> [!check]- Answer & Why
>
> 1. **€8 billion**, because $10 - 2 = 8$.
> 2. **No.** Euro creation is governed by rules for the whole union, decided through the ECB. EU rules also forbid the central bank from lending directly to governments.
> 3. **Raise taxes or cut spending** (often too slow for a bill due today), **obtain official loans** from outside lenders, or **default** on some of what is owed. A shared central bank may support the bond market, but one member cannot command it to.

#### From episode to rule

```mermaid
flowchart TD
    A["Government bond comes due"] --> B{"Will private lenders buy new bonds at a bearable rate?"}
    B -->|Yes| C["Roll over"]
    B -->|No| D{"Is the debt in a currency its central bank can create, and will that bank support it?"}
    D -->|Yes| E["Central bank buys bonds, rollover continues"]
    E --> F["Possible costs: inflation, weaker currency"]
    D -->|No| G["Raise taxes, cut spending, or find official loans"]
    G -->|Not enough| H["Default"]
```

**The invariant rule:** a payment crisis arrives when a government cannot obtain the **currency it owes** by the **date it owes it**. What matters is the full set of ways to obtain it, not the debt total alone.

### First-Principles Mechanism & Misconceptions

#### Three sovereign powers

1. **Tax.** A government can legally require payments from people and firms across the economy. A household cannot require anyone to pay it. The limit is what the economy produces and what people will accept.
2. **Roll over.** A government has no expected lifetime or retirement date. It can replace maturing bonds with new ones for generations, as long as buyers keep coming.
3. **Issue money.** Through its central bank, a government with its own currency has a possible source of that currency. A household, or a government owing someone else's currency, does not.

<!-- tapestry-visual:start id=ch08.it01.v1 -->
![Three side-by-side panels. A household can only earn more or cut spending. A government owing its own currency can tax, roll over, or issue money, limited by inflation and currency weakness. A government owing a currency it cannot issue can tax or roll over, but its issue-money door is shut.](Attachments/ch08_it01_v1.jpg)
*Same bill, different exits: only the middle borrower has its own money-issuing route, and that route has limits.*
<!-- tapestry-visual:end id=ch08.it01.v1 -->

In the panels, compare the **Issue money** door. It is missing for the **Household**, open with a limit for the **Own-currency government**, and shut for the **Borrowed-currency government**.

#### Central-bank backstop

A **central-bank backstop** is a central bank's believable readiness to buy government bonds (or lend against them) when private buyers pull back. It works like a **lender of last resort** for the government bond market.

- **Why it helps:** lenders know a buyer exists, so they are less worried that the money will be missing on the due date.
- **Why readiness can be enough:** in July 2012 the ECB's president promised to do "whatever it takes" to preserve the euro, and a bond-buying programme with strict terms followed. Yields in several stressed members fell, although that programme has never been used.
- **Boundary:** this came after Greece's default, and support depended on terms and on a union-wide decision.

Today the Bank of Japan is a very large holder of its government's debt, with 46.7% of JGBs (Japanese government bonds) in June 2026. [yxinsights](https://www.yxinsights.com/p/what-are-jgbs)

#### Currency-union constraint

The **currency-union constraint** means that a member government owes a currency it does not control. A single member has:

- no power of its own to create that currency for its bills;
- no separate policy interest rate to lower in its own recession;
- no separate exchange rate to let fall, which would make its exports cheaper.

This is the impossible trinity at work: members get a locked exchange rate and free money movement, and give up independent monetary policy. Greece therefore had to regain competitiveness through **internal devaluation**, meaning lower wages and costs. In 2015, when emergency central-bank support for Greek banks was capped, banks closed and limits were placed on withdrawals and transfers abroad.

#### Misconception 1: "Government debt is just household debt"

> [!question] Predict  
> "A government must pay its debt down to zero, or it will go bankrupt. The safe response is always to cut spending, as a family would." Is this right?

> [!check]- Answer & Why  
> **Refute:** a government has to meet each payment as it comes due. It does not need to reach zero debt by any final date, because it can roll over.
>
> **Repair:** the family comparison also fails on spending. One family cutting back barely changes its own salary. A government cutting back reduces other people's incomes (**spending–income identity**), the **multiplier** can enlarge the fall, and tax receipts then drop. Greece's output fell by about a quarter between 2008 and 2013, during a period of deep cuts and tax rises.
>
> **What survives of the analogy:** interest has to be paid, lenders can refuse, and borrowing in a currency you cannot create is dangerous.

#### Misconception 2: "Its own currency means unlimited borrowing"

> [!question] Predict  
> "Japan can create yen, so its government can borrow any amount with no consequences." What could go wrong?

> [!check]- Answer & Why  
> **Refute:** creating yen can secure a payment in yen. It cannot create more doctors, oil or factory capacity.
>
> **Repair:** there are at least four limits.
>
> - **Inflation:** money-financed spending beyond **potential output** raises prices. In extreme cases it has led to **hyperinflation**.
> - **Exchange rate:** a weaker currency makes imports dearer (**pass-through**).
> - **Interest cost:** fighting inflation means higher rates, which reach the government as old bonds are replaced.
> - **Choice:** an own-currency government can still default. In 1998 Russia, struggling to defend a limited exchange-rate range, stopped paying some ruble debt on schedule.

These limits are visible now. The Bank of Japan lifted its policy rate to around 1.5% on 18 December 2026. The ten-year government yield had already reached 3.07% in September, far above the 1% or so of 2012. Japan's low borrowing cost was never a permanent law. [mlq](https://mlq.ai/news/bank-of-japan-raises-rates-to-15-in-7-2-vote-and-signals-more-hikes/)[assetwhisper](https://assetwhisper.com/japanese-government-bonds-jgb-yields/)

#### A note on Greece's trade deficit

Before 2010 Greece imported much more than it exported. Those imports were not a "loss": Greeks received real goods and services. The vulnerability lay in **how the gap was financed**, through heavy borrowing from abroad in a currency Greece could not issue.

### Contrasting Cases

| Case | Currency owed | Own money route? | Exchange-rate setup | What happened |
| --- | --- | --- | --- | --- |
| **Japan, 2012** | Yen | Yes | Floating | Very large debt, cheap borrowing |
| **Greece, 2010–12** | Euro | No, shared | Currency union | Yields soared, then default |
| **Argentina, 2001–02** | Largely US dollars | No, for dollars | **Currency board**: one peso per dollar | **Deposit freeze**, default, peg broke |
| **Russia, 1998** | Ruble and foreign currency | Yes, for rubles | Managed range | Devaluation and default despite own money |
| **Non-example: a household** | Its country's money | No | Not applicable | Cannot tax or create money, and has a finite earning life |

What the pairs teach:

- **Japan and Greece:** the larger debt was not the one that broke.
- **Greece and Argentina:** one shared a currency and one pegged to another, yet both owed money they could not freely create.
- **Japan and Russia:** an own currency opens an option. It does not force a government to use it, or make using it costless.

Japan also differed in **who held the debt** and in its **external position**: mostly domestic holders and a country that was a net creditor. These supported stability alongside the central bank. Japan's government also owns sizeable financial assets, so its debt after subtracting them is much smaller than the headline total.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain using balance sheets how a central bank buying **old** bonds can help a government sell **new** ones.

> [!check]- Answer & Why  
> The central bank gains the bonds and adds reserves to the selling bank. The bank now holds reserves where it had bonds, and can buy the new issue. The reserves move to the government's account, and the government uses them to repay the maturing bond. The government's total debt is unchanged, while the central bank holds more bonds. The key step is that the central bank creates the reserves; it does not collect them from savers first.

> [!question] 2. Discrimination  
> Which governments lack their own money-issuing route for the debt described?  
> (a) Own currency, debt in own currency  
> (b) Own currency, debt in US dollars  
> (c) Euro member, debt in euros  
> (d) Country that uses the US dollar, debt in dollars

> [!check]- Answer & Why  
> **(b), (c) and (d).** In (b), having a national currency does not help create dollars. Printing local money to buy dollars would tend to weaken the currency. (c) depends on a shared central bank. (d) has given up its own currency (**dollarization**). Case (a) has the route, but still faces inflation and exchange-rate limits.

> [!question] 3. Novel transfer  
> A government with a floating currency owes 1,000 in that currency at an average rate of 1%. One tenth comes due each year. After an import-price shock, the central bank raises rates, and new bonds now cost 3%. It also stops buying bonds. What happens to the first year's interest bill and, other things equal, to the currency? Is this Greece's situation?

> [!check]- Answer & Why
>
> - **Interest bill:** it was $1000 \times 0.01 = 10$. With 100 replaced at 3%, it becomes $900 \times 0.01 + 100 \times 0.03 = 9 + 3 = 12$, assuming the new rate applies for the full year. It keeps rising as more bonds are replaced.
> - **Currency:** higher rates tend to strengthen it, which eases import prices. Other news can push the other way.
> - **Not Greece's constraint:** the central bank can still create this currency and could resume buying in an emergency. Doing so might conflict with its effort to control inflation.

> [!question] 4. Spiral link: multiplier and the two deficits  
> A government cuts purchases by 4. The multiplier is 1.5, and tax receipts change by 0.3 for each 1 change in output. By how much does the deficit improve? Then say why Australia's long external deficit need not end as Greece's did.

> [!check]- Answer & Why  
> Output falls by $4 \times 1.5 = 6$. Tax receipts fall by $6 \times 0.3 = 1.8$. The deficit improves by $4 - 1.8 = 2.2$, not by 4.
>
> Australia has its own floating currency, which can adjust, and its own central bank. Greece had neither. The currency each country's borrowers owed, and any protection against exchange-rate changes, also matter. A long deficit alone does not decide the outcome.

### Retention Anchors

**Primitives**

- **Three sovereign powers:** tax, roll over, and (with its own currency) issue money.
- **Backstop:** a believable central-bank buyer or lender for government bonds.
- **Currency-union constraint:** a member owes money that it cannot create on its own decision.

**Causal edges**

- Central bank buys bonds → reserves are created → rollover becomes easier.
- Lenders refuse + currency cannot be created → taxes, cuts, official loans or default.
- Heavy money creation with no spare capacity → inflation and a weaker currency.
- Higher rates → higher government interest bill as bonds are replaced.

**Refuted misconceptions**

- ✗ "A government is a big household." It can tax and roll over, and its cuts change national income.
- ✗ "Own currency means no limit." Inflation, the exchange rate, interest cost and political choice still bind.
- ✗ "Debt size alone predicts crisis." Check the currency owed, the holders, the backstop and the external position.
- ✗ "A trade deficit is money lost." The question is what was bought and how it was financed.
