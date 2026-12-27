# Course Blueprint: Econ 02 - Money, Macro Cycles & Global Trade

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen central-bank decision, inflation shock, currency crisis, or tariff dispute, evaluate the macroeconomic transmission channels, trade-offs, and balance-of-payments constraints unaided.
- **Assumed Prerequisites:** Basic arithmetic with decimals and fractions, Rearranging a single equation to isolate one unknown, Everyday experience of buying, saving, and borrowing money
- **Detected Pre-Training Gaps:** Percent change, percentage points, and shares of a total, Price indexes, compounding, and real versus nominal values, Reading graphs and separating correlation from cause, Supply, demand, and how a market price forms, Stocks versus flows, Balance sheets and matching ledger entries, Interest, rollover, default, and today's price of a future payment

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Reading a Headline: Percent, Percentage Points, and Shares"]
    ch00_it02["ch00.it02: What Money Buys: Indexes, Compounding, and Real Values"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Reading a Graph Without Fooling Yourself"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: How a Price Forms: Supply and Demand"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Tubs and Taps: Stocks and Flows"]
    ch00_it06["ch00.it06: Two Sides of Every Claim: Balance Sheets"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: IOUs Over Time: Interest, Rollover, and Default"]
    ch00_it01 --> ch00_it07
    ch00_it06 --> ch00_it07
    ch01_it01["ch01.it01: The Northern Rock Queues (2007): What Is in Your Account?"]
    ch00_it06 --> ch01_it01
    ch01_it02["ch01.it02: The Loan That Creates Its Own Deposit"]
    ch01_it01 --> ch01_it02
    ch00_it07 --> ch01_it02
    ch01_it03["ch01.it03: Paying Across Banks: Reserves and Settlement"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: What Stops Banks Lending Without Limit?"]
    ch01_it03 --> ch01_it04
    ch00_it07 --> ch01_it04
    ch01_it05["ch01.it05: Silicon Valley Bank 2023: Short of Cash or Short of Value?"]
    ch01_it04 --> ch01_it05
    ch00_it07 --> ch01_it05
    ch02_it01["ch02.it01: 2008–09: When Lending Stalls and Spending Falls"]
    ch01_it04 --> ch02_it01
    ch02_it02["ch02.it02: Spending Is Income: Building GDP from Transactions"]
    ch00_it02 --> ch02_it02
    ch00_it06 --> ch02_it02
    ch02_it03["ch02.it03: The Multiplier and the Paradox of Thrift"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Potential Output and the Output Gap"]
    ch02_it01 --> ch02_it04
    ch02_it02 --> ch02_it04
    ch02_it05["ch02.it05: Drawing the Episodes: Aggregate Demand and Supply"]
    ch00_it04 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Government Budgets as a Demand Lever"]
    ch02_it03 --> ch02_it06
    ch00_it05 --> ch02_it06
    ch03_it01["ch03.it01: The Basket Behind the Headline (2021–22)"]
    ch00_it02 --> ch03_it01
    ch03_it02["ch03.it02: The 1960s Boom: Demand-Pull and the Phillips Curve"]
    ch02_it05 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Stagflation: The 1973 and 1979 Oil Shocks"]
    ch02_it05 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Expectations and the Wage–Price Loop"]
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Who Pays for a Surprise Inflation?"]
    ch03_it04 --> ch03_it05
    ch00_it07 --> ch03_it05
    ch03_it06["ch03.it06: Hyperinflation: Zimbabwe 2007–08 and Venezuela"]
    ch01_it04 --> ch03_it06
    ch02_it06 --> ch03_it06
    ch03_it04 --> ch03_it06
    ch04_it01["ch04.it01: Volcker 1979–82: Breaking Inflation at a Price"]
    ch01_it04 --> ch04_it01
    ch03_it04 --> ch04_it01
    ch04_it02["ch04.it02: How a Policy Rate Actually Gets Set"]
    ch01_it03 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: From Policy Rate to Prices: Transmission Channels"]
    ch00_it07 --> ch04_it03
    ch02_it05 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Real Rates, Policy Stance, and Long Lags"]
    ch00_it02 --> ch04_it04
    ch03_it04 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: At the Lower Bound: Quantitative Easing and Tightening"]
    ch01_it04 --> ch04_it05
    ch04_it02 --> ch04_it05
    ch04_it06["ch04.it06: Reading a Central-Bank Decision Unaided"]
    ch04_it04 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch05_it01["ch05.it01: Two Long Deficits: Australia and Pre-2010 Greece"]
    ch00_it06 --> ch05_it01
    ch02_it02 --> ch05_it01
    ch05_it02["ch05.it02: The Balance-of-Payments Ledger"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Saving, Investment, and the External Balance"]
    ch02_it06 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: From Flows to Fragility: The Foreign Asset Position"]
    ch00_it05 --> ch05_it04
    ch05_it02 --> ch05_it04
    ch05_it05["ch05.it05: Sri Lanka 2022: When Foreign Exchange Runs Out"]
    ch05_it04 --> ch05_it05
    ch06_it01["ch06.it01: Black Wednesday 1992: What Was Britain Defending?"]
    ch00_it01 --> ch06_it01
    ch05_it05 --> ch06_it01
    ch06_it02["ch06.it02: Defending a Line: Reserves, Rates, and Limits"]
    ch00_it04 --> ch06_it02
    ch04_it02 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Money Chasing Returns: Interest Parity"]
    ch00_it07 --> ch06_it03
    ch04_it03 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it04["ch06.it04: Real Exchange Rates and Pass-Through"]
    ch03_it01 --> ch06_it04
    ch05_it01 --> ch06_it04
    ch06_it01 --> ch06_it04
    ch06_it05["ch06.it05: Float, Peg, or Union: The Impossible Trinity"]
    ch06_it02 --> ch06_it05
    ch06_it03 --> ch06_it05
    ch06_it06["ch06.it06: Thailand 1997: When a Peg Breaks"]
    ch01_it05 --> ch06_it06
    ch05_it04 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: Argentina 2001–02: Adjusting Without a Currency Lever"]
    ch03_it02 --> ch06_it07
    ch06_it05 --> ch06_it07
    ch07_it01["ch07.it01: The 2018–19 Tariff War: Steel, Soybeans, Retaliation"]
    ch00_it04 --> ch07_it01
    ch05_it01 --> ch07_it01
    ch07_it02["ch07.it02: Why Trade Pays, and Who Loses"]
    ch00_it01 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Tariff Transmission: Prices, Supply Chains, and Output"]
    ch03_it03 --> ch07_it03
    ch03_it04 --> ch07_it03
    ch07_it01 --> ch07_it03
    ch07_it04["ch07.it04: Why Tariffs Often Miss the Trade Deficit"]
    ch05_it03 --> ch07_it04
    ch06_it04 --> ch07_it04
    ch07_it01 --> ch07_it04
    ch07_it05["ch07.it05: India at the WTO: Testing a Balance-of-Payments Defense"]
    ch05_it05 --> ch07_it05
    ch07_it01 --> ch07_it05
    ch07_it06["ch07.it06: Surcharge as Stand-In Devaluation: 1971 and Ecuador 2015"]
    ch06_it05 --> ch07_it06
    ch07_it04 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch08_it01["ch08.it01: Greece and Japan: Big Debts, Different Fates"]
    ch00_it07 --> ch08_it01
    ch05_it04 --> ch08_it01
    ch06_it05 --> ch08_it01
    ch08_it02["ch08.it02: Debt Dynamics: Interest, Growth, and the Primary Balance"]
    ch00_it02 --> ch08_it02
    ch00_it05 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Debt Spirals: Euro Crisis 2010–12 and UK Gilts 2022"]
    ch01_it05 --> ch08_it03
    ch04_it05 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: IMF Programs: Financing Versus Adjustment"]
    ch02_it03 --> ch08_it04
    ch05_it05 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: A Diagnostic Protocol for Any Macro Episode"]
    ch04_it06 --> ch08_it05
    ch06_it06 --> ch08_it05
    ch07_it06 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Capstone: Four Unseen Dossiers"]
    ch08_it05 --> ch08_it06
```

## Chapter 0: Pretraining: Tools for Reading an Economy *(Pre-Training)*

Build the tools every later episode reuses: percentages, real values, graphs, prices, stocks and flows, ledgers, and IOUs.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Reading a Headline: Percent, Percentage Points, and Shares | `procedural` | Percent change, Percentage points, Share of a total | Basic arithmetic with decimals and fractions | A 50% fall followed by a 50% rise restores the starting value; A rate moving from 4% to 6% is a 2% increase | - |
| `ch00.it02` | What Money Buys: Indexes, Compounding, and Real Values | `procedural` | Price index with a base year, Compound growth, Real versus nominal value | ch00.it01, Rearranging a single equation to isolate one unknown | A bigger money amount always means more purchasing power; Three years of 10% growth add exactly 30% | - |
| `ch00.it03` | Reading a Graph Without Fooling Yourself | `mixed` | Axes and slope, Level versus rate of change, Other-things-equal reasoning | ch00.it01 | A falling growth-rate line means the level is falling; Two lines moving together show that one causes the other | - |
| `ch00.it04` | How a Price Forms: Supply and Demand | `conceptual` | Demand, Supply, Market-clearing price, Shift versus movement along a curve | ch00.it03, Everyday experience of buying, saving, and borrowing money | A change in the good's own price shifts its demand curve; Sellers alone set prices from their costs | - |
| `ch00.it05` | Tubs and Taps: Stocks and Flows | `conceptual` | Stock, Flow, Accumulation | Basic arithmetic with decimals and fractions, Everyday experience of buying, saving, and borrowing money | Deficit and debt mean the same thing; Shrinking a deficit shrinks the debt | - |
| `ch00.it06` | Two Sides of Every Claim: Balance Sheets | `procedural` | Asset, Liability, Net worth, Matching entries across parties | ch00.it05 | Money in a bank account is cash stored under your name; A debt appears only on the borrower's side | - |
| `ch00.it07` | IOUs Over Time: Interest, Rollover, and Default | `mixed` | Interest rate, Rollover, Default, Today's price of a future payment | ch00.it01, ch00.it06, Rearranging a single equation to isolate one unknown | A safe borrower must pay every debt down to zero rather than replace it; An existing IOU keeps its resale value when market interest rates rise | - |

## Chapter 1: Where Money Comes From

Most money is bank IOUs created by lending, held in check by capital, funding, borrower demand, regulation, and the central bank.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The Northern Rock Queues (2007): What Is in Your Account? | `conceptual` | Deposit as a bank's promise to pay, Cash versus deposit money, Bank run | ch00.it06 | The bank keeps each depositor's cash in its vault; Only a bank that has already lost everything can suffer a run | - |
| `ch01.it02` | The Loan That Creates Its Own Deposit | `mixed` | Loan-created deposit, Broad money, Money destruction on repayment | ch01.it01, ch00.it07 | Banks merely lend out deposits that savers placed first; Repaid principal piles up in the bank as a pool of money waiting to be lent again | `comparison`: Side-by-side ledgers: the mistaken story in which a saver's cash travels to a borrower, versus actual lending in which a loan asset and a new deposit appear together |
| `ch01.it03` | Paying Across Banks: Reserves and Settlement | `procedural` | Central-bank reserves, Interbank settlement, Interbank borrowing | ch01.it02 | Banks lend their reserves directly to households and firms; A bank that creates a deposit never has to find funds when it is spent | - |
| `ch01.it04` | What Stops Banks Lending Without Limit? | `conceptual` | Bank capital, Capital requirement, Creditworthy loan demand, Policy interest rate | ch01.it03, ch00.it07 | A fixed money multiplier on reserves mechanically sets the money supply; Because loans create deposits, banks can create money without limit | - |
| `ch01.it05` | Silicon Valley Bank 2023: Short of Cash or Short of Value? | `conceptual` | Liquidity versus solvency, Lender of last resort, Deposit insurance | ch01.it04, ch00.it07 | Holding safe government bonds means a bank cannot lose money; Emergency central-bank lending makes an insolvent bank solvent | - |

## Chapter 2: Spending, Income, and the Business Cycle

One person's spending is another's income, so a credit shock can ripple into a recession that demand and supply diagrams then summarize.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | 2008–09: When Lending Stalls and Spending Falls | `mixed` | Credit crunch, Recession, Unemployment rate | ch01.it04 | A banking crisis stays inside the financial system; Recessions happen mainly because people become less willing to work | - |
| `ch02.it02` | Spending Is Income: Building GDP from Transactions | `mixed` | Gross domestic product, Consumption, investment, and government purchases, Spending–income identity | ch00.it02, ch00.it06 | Buying existing shares or a used house adds to GDP; Every government payment, including pensions, counts as government purchases | - |
| `ch02.it03` | The Multiplier and the Paradox of Thrift | `mixed` | Marginal propensity to consume, Spending multiplier, Paradox of thrift | ch02.it02 | What is prudent for one household is automatically prudent for the whole economy; The multiplier is a fixed constant in every economy | `metaphor_illustration`: A stadium crowd: one spectator who stands sees better, but when everyone stands no one gains a view and all are less comfortable, mirroring everyone saving at once |
| `ch02.it04` | Potential Output and the Output Gap | `conceptual` | Potential output, Output gap, Output–unemployment link | ch02.it01, ch02.it02 | Potential output is the physical maximum an economy could produce; A healthy economy has zero unemployment | - |
| `ch02.it05` | Drawing the Episodes: Aggregate Demand and Supply | `mixed` | Aggregate demand, Short-run aggregate supply, Demand shock versus supply shock | ch00.it04, ch02.it04 | Aggregate demand slopes down for the same reason one product's demand does; Output and prices must always move in the same direction | - |
| `ch02.it06` | Government Budgets as a Demand Lever | `conceptual` | Budget deficit and surplus, Automatic stabilizers, Discretionary stimulus and austerity | ch02.it03, ch00.it05 | A wider deficit in a recession proves the government chose to spend more; Government budgets and the central bank always push demand in the same direction | - |

## Chapter 3: Inflation: Diagnosing a Price Shock

Diagnose an inflation by asking what pushed prices up, whether it is spreading into expectations, and who bears the cost.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The Basket Behind the Headline (2021–22) | `procedural` | Consumer price index, Inflation rate, Headline versus core inflation | ch00.it02 | Falling inflation means prices are falling; Inflation means every price rises by the same amount | `annotated_object`: A household shopping basket with items sized by budget share and tagged with two years of prices, with food and energy set apart to reveal the core basket |
| `ch03.it02` | The 1960s Boom: Demand-Pull and the Phillips Curve | `conceptual` | Demand-pull inflation, Short-run Phillips curve | ch02.it05, ch03.it01 | Policymakers can permanently buy lower unemployment with a little more inflation | - |
| `ch03.it03` | Stagflation: The 1973 and 1979 Oil Shocks | `mixed` | Cost-push inflation, Stagflation, Second-round effects | ch02.it05, ch03.it02 | Inflation can occur only when the economy is booming; One oil-price jump by itself produces permanently rising inflation | - |
| `ch03.it04` | Expectations and the Wage–Price Loop | `conceptual` | Inflation expectations, Wage–price spiral, Anchored expectations | ch03.it03 | Expectations are only opinions with no effect on actual prices; Persistent inflation always has a single cause | - |
| `ch03.it05` | Who Pays for a Surprise Inflation? | `conceptual` | Expected versus unexpected inflation, Real debt burden, Purchasing-power redistribution | ch03.it04, ch00.it07 | Inflation hurts everyone equally; Inflation makes existing fixed-rate debts heavier for borrowers | - |
| `ch03.it06` | Hyperinflation: Zimbabwe 2007–08 and Venezuela | `mixed` | Monetary financing of deficits, Quantity equation, Hyperinflation | ch01.it04, ch02.it06, ch03.it04 | Any rise in money raises prices immediately and proportionally; Hyperinflation is ordinary inflation that is merely faster | - |

## Chapter 4: Central-Bank Decisions and Transmission

A central bank steers a short-term rate that works slowly through several channels, often trading inflation control against jobs.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Volcker 1979–82: Breaking Inflation at a Price | `mixed` | Central-bank mandate, Monetary tightening, Output cost of disinflation | ch01.it04, ch03.it04 | A central bank can end entrenched inflation at no cost just by announcing it; Higher rates fight inflation mainly by lowering firms' costs | - |
| `ch04.it02` | How a Policy Rate Actually Gets Set | `conceptual` | Overnight interbank rate, Deposit floor and lending ceiling, Open market operations | ch01.it03, ch04.it01 | The central bank directly dictates every interest rate in the economy; The central bank changes rates mainly by printing banknotes | `concept_diagram`: A corridor whose floor is the central bank's deposit rate and ceiling its lending rate, with the overnight rate held between them and pressed toward the floor when reserves are abundant |
| `ch04.it03` | From Policy Rate to Prices: Transmission Channels | `conceptual` | Borrowing-cost channel, Asset-price channel, Bank-credit channel, Expectations channel | ch00.it07, ch02.it05, ch04.it02 | Rate changes matter only to people taking out new loans; A central-bank decision reaches the economy through a single channel | - |
| `ch04.it04` | Real Rates, Policy Stance, and Long Lags | `mixed` | Real interest rate, Neutral rate, Policy lags | ch00.it02, ch03.it04, ch04.it03 | A high nominal rate always means tight policy; If inflation is still high a few months after rate hikes, the hikes have failed | `metaphor_illustration`: A shower with slow-arriving hot water: an impatient bather keeps turning the tap and gets scalded when the earlier turns finally take effect |
| `ch04.it05` | At the Lower Bound: Quantitative Easing and Tightening | `mixed` | Effective lower bound, Quantitative easing, Quantitative tightening | ch01.it04, ch04.it02 | Quantitative easing means printing cash and handing it to households; More reserves automatically produce proportionally more loans | - |
| `ch04.it06` | Reading a Central-Bank Decision Unaided | `procedural` | Balance of risks, Looking through temporary shocks, Forward guidance | ch04.it04, ch04.it05 | Holding the nominal rate unchanged means the policy stance is unchanged; There is always one obviously correct rate decision | - |

## Chapter 5: The Balance of Payments

Every cross-border gap is financed somehow, so a trade deficit is a financing pattern to assess rather than a loss to count.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Two Long Deficits: Australia and Pre-2010 Greece | `conceptual` | Trade balance, Deficit financing by borrowing or asset sales, Use of foreign funds | ch00.it06, ch02.it02 | A trade deficit equals an economic loss, like a firm losing money; A trade surplus always signals a stronger economy | `comparison`: Two anonymous economies with equal deficits: one turns inflows into ports and equipment that earn future exports, the other into current consumption that leaves debt but no new earning power |
| `ch05.it02` | The Balance-of-Payments Ledger | `procedural` | Current account, Financial account, Double-entry balance of payments | ch05.it01 | Incoming foreign investment counts as export earnings; Because the ledger balances, no country can face a balance-of-payments crisis | - |
| `ch05.it03` | Saving, Investment, and the External Balance | `mixed` | Open-economy GDP identity, National saving, Saving–investment gap, Twin-deficit link | ch02.it06, ch05.it02 | Imports directly subtract from what a country produces; A bigger budget deficit always widens the trade deficit one-for-one | - |
| `ch05.it04` | From Flows to Fragility: The Foreign Asset Position | `conceptual` | Net international investment position, Valuation effects, Foreign-currency external debt | ch00.it05, ch05.it02 | A country's foreign position changes only through trade; All external debt is equally risky | - |
| `ch05.it05` | Sri Lanka 2022: When Foreign Exchange Runs Out | `mixed` | Foreign-exchange reserves, Sudden stop, Import cover | ch05.it04 | A country can print its own money to pay for imports and foreign-currency debt; Reserves are a rainy-day fund the government can spend on anything | - |

## Chapter 6: Exchange-Rate Regimes and Currency Crises

An exchange-rate regime decides which shock absorbers a country keeps, and broken pegs show what happens when a promise exceeds the means to keep it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Black Wednesday 1992: What Was Britain Defending? | `mixed` | Nominal exchange rate, Appreciation and depreciation, Exchange-rate peg | ch00.it01, ch05.it05 | A rise in yen per dollar means the yen got stronger; A peg is a legal price that markets cannot challenge | - |
| `ch06.it02` | Defending a Line: Reserves, Rates, and Limits | `mixed` | Foreign-exchange intervention, Interest-rate defense, Defense asymmetry | ch00.it04, ch04.it02, ch06.it01 | A central bank can defend any peg for as long as it chooses; A central bank that can create money will never abandon a cap on appreciation | `comparison`: Left: a central bank propping up its currency by draining a finite vault of foreign reserves; right: a central bank holding its currency down by issuing more of its own money |
| `ch06.it03` | Money Chasing Returns: Interest Parity | `mixed` | Uncovered interest parity, Carry trade, Exchange-rate channel | ch00.it07, ch04.it03, ch06.it01 | Raising interest rates guarantees a stronger currency; A higher foreign interest rate is free profit | - |
| `ch06.it04` | Real Exchange Rates and Pass-Through | `mixed` | Real exchange rate, Exchange-rate pass-through, J-curve | ch03.it01, ch05.it01, ch06.it01 | A depreciation improves the trade balance immediately; A nominal depreciation always delivers an equal gain in competitiveness | - |
| `ch06.it05` | Float, Peg, or Union: The Impossible Trinity | `conceptual` | Exchange-rate regime spectrum, Capital controls, Impossible trinity | ch06.it02, ch06.it03 | A country can fix its currency, allow free capital flows, and set its own interest rate at once; A floating currency insulates an economy from all foreign shocks | `concept_diagram`: A triangle with fixed exchange rate, free capital movement, and independent monetary policy at its corners, each side marking a kind of regime that keeps two and gives up the third |
| `ch06.it06` | Thailand 1997: When a Peg Breaks | `mixed` | Speculative attack, Balance-sheet effect of depreciation, Contagion | ch01.it05, ch05.it04, ch06.it05 | Depreciation always boosts the economy because exports get cheaper; Currency crises are caused purely by speculators | - |
| `ch06.it07` | Argentina 2001–02: Adjusting Without a Currency Lever | `mixed` | Currency board, Internal devaluation, Deposit freeze | ch03.it02, ch06.it05 | Tying a currency to the dollar removes crisis risk; Cutting domestic wages and prices works as quickly and painlessly as a market depreciation | - |

## Chapter 7: Tariffs, Trade Transmission, and Trade Rules

Tariffs move prices, supply chains, and currencies, while trade rules and balance-of-payments limits shape what governments can do.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | The 2018–19 Tariff War: Steel, Soybeans, Retaliation | `mixed` | Tariff, Retaliation, Trade diversion | ch00.it04, ch05.it01 | The exporting country pays the tariff at the border; A tariff affects only the product it targets | - |
| `ch07.it02` | Why Trade Pays, and Who Loses | `mixed` | Opportunity cost, Comparative advantage, Distributional effects of trade | ch00.it01, ch07.it01 | A country that is better at everything has nothing to gain from trade; If a country gains from trade, everyone in it gains | - |
| `ch07.it03` | Tariff Transmission: Prices, Supply Chains, and Output | `conceptual` | Tariff pass-through, Imported-input cost channel, Terms of trade | ch03.it03, ch03.it04, ch07.it01 | Tariffs on inputs help all domestic manufacturers; A tariff must cause ever-rising inflation | `annotated_object`: A cutaway washing machine assembled at home from imported and domestic parts, with duty tags showing where input tariffs raise its cost and price |
| `ch07.it04` | Why Tariffs Often Miss the Trade Deficit | `conceptual` | Bilateral versus overall balance, Exchange-rate offset | ch05.it03, ch06.it04, ch07.it01 | Tariffs on one partner shrink the country's total trade deficit by the same amount; A bilateral deficit shows that the partner is cheating | `metaphor_illustration`: A squeezed balloon whose air is the saving-investment gap: pressing the bulge for one trading partner swells others, and only letting air out shrinks the total |
| `ch07.it05` | India at the WTO: Testing a Balance-of-Payments Defense | `mixed` | Tariff bindings and most-favored-nation rule, Balance-of-payments exception, WTO dispute settlement and enforcement limits | ch05.it05, ch07.it01 | A country running a trade deficit automatically has the right to restrict imports; The WTO can itself repeal a country's tariff | - |
| `ch07.it06` | Surcharge as Stand-In Devaluation: 1971 and Ecuador 2015 | `mixed` | Import surcharge, Expenditure switching versus reducing, Dollarization | ch06.it05, ch07.it04, ch07.it05 | An import surcharge works exactly like a devaluation; Tariffs are only ever used to protect particular industries | - |

## Chapter 8: Sovereign Debt, IMF Rescues, and Transfer

Sovereign debt turns on currency, interest, growth, and confidence, and a final protocol applies the whole course to unseen cases.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Greece and Japan: Big Debts, Different Fates | `conceptual` | Sovereign powers to tax, issue money, and roll over, Central-bank backstop, Currency-union constraint | ch00.it07, ch05.it04, ch06.it05 | Sovereign debt works just like household debt and must be paid off to avoid bankruptcy; A government that issues its own currency can borrow without any limit | `comparison`: Three borrowers side by side: a household, a government borrowing in its own currency, and a government owing a currency it cannot issue, each with its available exits and limits |
| `ch08.it02` | Debt Dynamics: Interest, Growth, and the Primary Balance | `procedural` | Debt-to-GDP ratio, Interest–growth differential, Primary balance | ch00.it02, ch00.it05, ch08.it01 | The debt burden falls only if the money amount of debt falls; Any deficit makes the debt ratio rise | - |
| `ch08.it03` | Debt Spirals: Euro Crisis 2010–12 and UK Gilts 2022 | `conceptual` | Self-fulfilling rollover crisis, Risk premium, Forced-selling and doom loops | ch01.it05, ch04.it05, ch08.it02 | Markets turn only on governments that are already insolvent; Borrowing in your own currency rules out market turmoil | - |
| `ch08.it04` | IMF Programs: Financing Versus Adjustment | `mixed` | IMF lending, Conditionality, Debt restructuring | ch02.it03, ch05.it05, ch08.it03 | An IMF loan is a gift that removes the debt problem; Austerity always lowers the debt ratio quickly | - |
| `ch08.it05` | A Diagnostic Protocol for Any Macro Episode | `procedural` | Shock classification, Channel tracing, Binding-constraint test, Trade-off verdict | ch04.it06, ch06.it06, ch07.it06, ch08.it04 | One diagram is enough to explain every episode; A good analysis commits to one certain forecast | - |
| `ch08.it06` | Capstone: Four Unseen Dossiers | `procedural` | Interacting shocks, Policy-mix evaluation | ch08.it05 | Rate decisions, price shocks, currency crises, and tariff disputes need unrelated toolkits; Once the diagnosis is right, the recommended policy carries no cost | - |
