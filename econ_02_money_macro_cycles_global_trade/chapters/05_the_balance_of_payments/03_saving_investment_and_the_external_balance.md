## Saving, Investment, and the External Balance

### Advance Organizer

**Where this sits:** Chapter 5, The Balance of Payments. The ledger showed *how* cross-border transactions are recorded. This unit asks *why* a country as a whole ends up borrowing from the rest of the world or lending to it.

**Two refreshers:**

- **Government budgets (ch02.it06):** a government can raise or lower total demand by changing its purchases or its taxes.
- **The balance-of-payments ledger (ch05.it02):** each transaction is recorded twice, so a current account deficit is matched by borrowing from foreigners or selling assets to them.

**The link back to Spending Is Income (ch02.it02):** what one person spends, another receives. So gross domestic product (GDP), the value of what a country produces, can be counted as spending or as income. That double view drives this whole unit.

**The problem it solves:** when a country runs a large deficit with the rest of the world, is the cause "too many imports", government borrowing, or something else?

> [!question] Entry Prediction  
> In 2009, during a deep recession, the US government's budget deficit became far larger than it had been in 2005. Commit to one answer before opening. Compared with 2005, did the US **current account** deficit:
>
> (a) widen by about as much as the budget deficit did,  
> (b) widen, but by less, or  
> (c) shrink?

> [!check]- Answer & Why  
> **(c) It shrank**, from about 6% of GDP to about 3%. The government deficit went from about 3% of GDP to about 13%, while the private sector swung from spending more than it saved to a surplus of about 10%.  
> [stlouisfed](https://www.stlouisfed.org/on-the-economy/2016/march/how-has-current-account-us-changed)  
> **Why:** the government is only one part of the country. Households and firms cut spending and investment so sharply that their swing outweighed the government's.

---

### Concrete-to-Abstract Model

#### Two episodes that seem to disagree

**The 1980s.** Between 1980 and 1986, the US federal budget deficit rose from 2.7% to 5% of GDP, and the current account deficit went from zero to 3.5%. People called them the "twin deficits". [scribd](https://www.scribd.com/document/539690264/2iie2644)

**The late 1990s.** From 1997 to 2000, the current account deficit grew by almost 3 percentage points of GDP, even as the federal budget moved from a small deficit to a surplus of 2.5%. The twins went in opposite directions. [fraser.stlouisfed.org](https://fraser.stlouisfed.org/files/docs/publications/ERP/pages/8854_2000-2004.pdf)

One model has to explain both.

#### A small economy with round numbers

Isla produces 1,000 billion of output in a year. For now, it receives no income or gifts from abroad.

| Spending on Isla's output | Symbol | Billions |
| --- | --- | --- |
| Household consumption | $C$ | 650 |
| Investment (new machines, buildings, inventories) | $I$ | 200 |
| Government purchases | $G$ | 200 |
| Exports | $X$ | +250 |
| Imports | $M$ | −300 |
| **GDP** | $Y$ | **1,000** |

This is the **open-economy GDP identity**, meaning the GDP equation for a country that trades:

$$
Y = C + I + G + (X - M)
$$

An *identity* is an equation that is true by the way its terms are defined. $X - M$ is the trade balance, also called **net exports** ($NX$). In Isla, $NX = -50$.

#### Misconception 1: "Imports subtract from what a country produces"

Suppose an Isla household buys a phone made abroad for 500. To keep it simple, assume no local shop markup.

| What gets recorded | Change |
| --- | --- |
| Consumption $C$ | +500 |
| Imports $M$ | +500, entered with a minus sign |
| **GDP** | **0** |

The minus sign **removes foreign production that was already counted** inside $C$, $I$ or $G$. It does not destroy any Isla output.

**Boundary:** imports can still matter for production. If buyers *switch* from a local phone to a foreign one, local output may fall. That is a change in behavior, which the minus sign by itself does not show.

#### From output to saving

**National saving** ($S$) is the income a country does not use up on consumption or government purchases. In Isla:

$$
S = Y - C - G = 1000 - 650 - 200 = 150
$$

(This textbook version treats all government purchases as used up, including public construction.)

Now derive the key result:

| Step | Equation | Reason |
| --- | --- | --- |
| 1 | $Y = C + I + G + NX$ | GDP identity |
| 2 | $Y - C - G = I + NX$ | Subtract $C + G$ from both sides |
| 3 | $S = I + NX$ | Definition of national saving |
| 4 | $S - I = NX$ | Subtract $I$ |

$S - I$ is the **saving–investment gap**. Isla saves 150 but invests 200. The gap is −50, exactly its trade balance.

#### Extending to the current account

The current account also counts net income and transfers from abroad (call this $NF$), such as interest received and money sent home by family members overseas:

$$
CA = NX + NF
$$

Residents' income is then $Y + NF$, so $S = Y + NF - C - G$. Repeating the steps gives:

$$
\boxed{S - I = CA}
$$

#### Splitting saving into private and government parts

Let $T$ be taxes minus the payments government sends to households, such as pensions.

- Private saving: $S_p = Y + NF - T - C$
- Government saving, which is the budget balance: $T - G$

Adding them gives $S$, because $T$ cancels out. Therefore:

$$
CA = (S_p - I) + (T - G)
$$

```mermaid
flowchart TD
    A["Private sector gap<br/>private saving minus investment"] --> C["National saving minus investment<br/>S - I"]
    B["Government budget balance<br/>T - G"] --> C
    C -->|"equals by definition"| D["Current account<br/>CA = NX + NF"]
    D -->|"if CA is negative"| E["Borrow from abroad<br/>or sell assets to foreigners"]
    D -->|"if CA is positive"| F["Lend abroad<br/>or buy foreign assets"]
```

**The invariant:** a current account deficit means the country is investing more than it saves. Foreign funds fill the gap.

**Two cautions:**

- The identity says what must add up. It does **not** say which item caused the others to move.
- National saving is not a pile of deposits waiting for banks to lend out. Banks create deposits when they lend. Saving here means **income not used up**.

#### Check the episodes

| US, approximate % of GDP | Private gap $(S_p - I)$ | Government $(T - G)$ | Current account |
| --- | --- | --- | --- |
| 2005 | −3 | −3 | −6 |
| 2009 | +10 | −13 | −3 |

Both rows add up. To explain a change, you need to track **both** columns.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the government spends more

Isla now receives $NF = +20$ from abroad, and $T = 170$. Its other starting numbers are unchanged.

**Step 1: find the starting position.**

| Item | Calculation | Value |
| --- | --- | --- |
| Current account | $-50 + 20$ | −30 |
| Private saving | $1000 + 20 - 170 - 650$ | 200 |
| Private gap | $200 - 200$ | 0 |
| Government balance | $170 - 200$ | −30 |

The private sector is in balance, so the whole external gap matches the government deficit.

**Step 2: apply a shock.** Government purchases rise by 40, with tax collections held unchanged. The government balance changes by −40.

**Step 3: ask how the private sector responds.** Assume we observe the following:

- Private saving rises by 15. Government purchases become people's income, and they save part of the extra.
- Investment falls by 5. Higher interest rates discourage some projects.

**Step 4: add up the changes.** The symbol $\Delta$ means "change in".

$$
\Delta CA = \Delta S_p - \Delta I + \Delta(T - G) = 15 - (-5) + (-40) = -20
$$

**Step 5: interpret.** The current account deficit widens from 30 to 50. The government balance worsened by 40, but the current account worsened by only 20. Higher private saving and lower investment absorbed the rest. Part of the extra income also goes on imports, which is one route by which the deficit widens.

#### Faded example: an investment boom

A country starts with private saving of 180, investment of 160, a government **surplus** of 10, and $NF = 0$.

**Step 1 (done):** $CA = (180 - 160) + 10 = +30$.

**Step 2 (done):** firms start a building boom. Investment rises by 60. Private saving rises by 10. Higher tax revenue raises the government surplus by 15.

> [!question] Your turn  
> **Step 3:** calculate the change in the current account and its new level.  
> **Step 4:** did the government cause the change?

> [!check]- Answer & Why  
> **Step 3:** $\Delta CA = 10 - 60 + 15 = -35$, so the new $CA = 30 - 35 = -5$.
>
> **Step 4:** no. The government balance *improved*. Investment grew by much more than private and government saving combined, so a surplus became a deficit. This has the same pattern of signs on the budget and current account as the late 1990s.

#### Misconception 2: "A bigger budget deficit widens the trade deficit one-for-one"

The **twin-deficit link** is the channel by which a lower government balance tends to lower the current account, **other things equal**.

It is one-for-one only if $S_p - I$ does not change (and, for the *trade* deficit, $NF$ does not change either).

| Private response to 40 more government deficit | Change in $CA$ |
| --- | --- |
| Private gap unchanged | −40 |
| Private gap rises by 20 | −20 |
| Private gap rises by 40 | 0 |
| Private gap rises by 60, as in a severe slump | +20 |

#### Misconception 3: "A trade deficit is money lost"

The country receives goods and services for what it pays. A current account deficit means it is borrowing or selling assets to spend or invest more than its income allows.

Whether that is wise depends on the use and the terms. Borrowing for equipment that raises potential output can help to repay the debt. Borrowing for spending that adds no future income leaves the bill without that extra help. Rising deficits can reflect strong investment: a St. Louis Fed review of large deficit episodes found investment spending played a key part. A surplus is not automatically good either, since it can reflect collapsing investment in a slump. [files.stlouisfed.org](https://files.stlouisfed.org/files/htdocs/datatrends/pdfs/iet/20010501/cover.pdf)

---

### Exit Check (Production & Transfer)

> [!question] A. Causal explanation  
> A country's government deficit rises during a recession, yet its current account deficit shrinks. Explain how both can happen, using the identity **and** a causal story.

> [!check]- Answer & Why  
> **Identity:** $CA = (S_p - I) + (T - G)$. The current account can improve while $T - G$ falls if $S_p - I$ rises by more.
>
> **Causal story:** in a recession, worried households save a larger share of income and firms cancel investment. Weaker spending also reduces imports. Meanwhile tax revenue falls and support payments rise automatically, widening the budget deficit. If the private adjustment is larger, the current account improves.
>
> **Why both parts matter:** the identity checks that the story adds up. The behavior explains why the numbers moved. Higher private saving does not guarantee higher *national* saving: the paradox of thrift and falling tax revenue can offset it. Here, falling investment is a large part of the improvement.

> [!question] B. New application: a tariff dispute  
> A minister says: "A tariff (a tax on imports) will cut imports by 30, so our current account will improve by 30."
>
> After the tariff, imports do fall by 30. The government balance improves by 10, private saving falls by 4, and investment falls by 2. $NF$ is unchanged.
>
> 1. By how much does the current account change?
> 2. What must have happened to exports?
> 3. What was wrong with the minister's reasoning?

> [!check]- Answer & Why
>
> 1. $\Delta CA = \Delta S_p - \Delta I + \Delta(T - G) = -4 - (-2) + 10 = +8$. It improves by 8, not 30.
> 2. $\Delta CA = \Delta X - \Delta M$, so $8 = \Delta X - (-30)$. This gives $\Delta X = -22$. **Exports fell by 22.**
> 3. The minister held exports and everything else fixed. A tariff changes the current account only as far as it changes saving minus investment (with $NF$ unchanged, this is also the trade balance).
>
> The identity does not say *why* exports fell. Possible reasons include costlier imported parts for exporters or retaliation by trading partners. Those need their own evidence.

---

### Retention Anchors

**Core primitives**

- **Open-economy GDP identity:** $Y = C + I + G + X - M$
- **National saving:** $S = Y + NF - C - G$
- **Saving–investment gap:** $S - I = CA$
- **Two-sector split:** $CA = (S_p - I) + (T - G)$

**Causal edges, each with other things equal**

- Government balance falls → current account falls.
- Investment rises → current account falls.
- Private saving rises → current account rises.

**Boundary conditions**

- An identity is bookkeeping, not proof of cause.
- "Other things equal" often fails, especially in booms and slumps.
- $S - I$ equals the *trade* balance only when $NF = 0$.
- Published data may not add up exactly because of measurement error.
- A deficit is neither a loss nor automatically safe. Ask what it funds and on what terms.

**When you meet a new shock, ask:** what happens to private saving, investment and the government balance?

**Next:** *From Flows to Fragility* asks what happens when these yearly flows accumulate into a country's foreign asset position.

**Sources:**

- [St. Louis Fed: How has the US current account changed?](https://www.stlouisfed.org/on-the-economy/2016/march/how-has-current-account-us-changed)
- [Peterson Institute: Is the US trade deficit sustainable? (chapter preview)](https://www.scribd.com/document/539690264/2iie2644)
- [Economic Report of the President, 2004 (excerpt)](https://fraser.stlouisfed.org/files/docs/publications/ERP/pages/8854_2000-2004.pdf)
- [St. Louis Fed: What drives large current account deficits?](https://files.stlouisfed.org/files/htdocs/datatrends/pdfs/iet/20010501/cover.pdf)
