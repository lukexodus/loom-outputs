# Course Blueprint: Fin 03 - Credit Markets, Interest Rates & Risk

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen bond portfolio, credit-spread blowout, corporate hedge, or banking liquidity run, evaluate duration exposure, leverage fragility, and systemic contagion paths unaided.
- **Assumed Prerequisites:** Arithmetic with whole numbers, decimals and fractions, Rearranging a single equation to isolate one unknown
- **Detected Pre-Training Gaps:** Percentages, percentage points and basis points, Writing formulas, substituting them and running them row by row, Exponents, expanding brackets and small-change approximation, Compounding and present value, Debt contracts: principal, coupon, maturity, default and collateral, Balance sheets: assets, liabilities and equity, Frequency-based probability, expected value and weighted averages

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Percentages, Percentage Points and Basis Points"]
    ch00_it02["ch00.it02: Write Your Own Rules: Formulas and Row-by-Row Tables"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Powers, Brackets and the Small-Change Shortcut"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Compounding and Present Value"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Debt Contracts: Who Owes Whom, and When"]
    ch00_it01 --> ch00_it05
    ch00_it06["ch00.it06: Balance Sheets and the Equity Cushion"]
    ch00_it02 --> ch00_it06
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Counting Risk: Frequencies and Weighted Averages"]
    ch00_it01 --> ch00_it07
    ch00_it02 --> ch00_it07
    ch01_it01["ch01.it01: The Bank That Bought Safe Bonds"]
    ch00_it04 --> ch01_it01
    ch00_it05 --> ch01_it01
    ch00_it06 --> ch01_it01
    ch01_it02["ch01.it02: The Boom That Turned: A Credit Cycle Inverts"]
    ch00_it05 --> ch01_it02
    ch00_it06 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: The Hedge That Ran Out of Cash"]
    ch00_it05 --> ch01_it03
    ch00_it06 --> ch01_it03
    ch01_it01 --> ch01_it03
    ch01_it04["ch01.it04: One Skeleton, Three Wrecks"]
    ch01_it01 --> ch01_it04
    ch01_it02 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch02_it01["ch02.it01: A Bond Is a Bundle of Dated Promises"]
    ch00_it04 --> ch02_it01
    ch00_it05 --> ch02_it01
    ch01_it01 --> ch02_it01
    ch02_it02["ch02.it02: Yield: The One Rate Hidden in a Price"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Bump and Reprice: Why Some Bonds Swing Harder"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: The Yield Curve: A Rate for Every Date"]
    ch01_it02 --> ch02_it04
    ch02_it02 --> ch02_it04
    ch03_it01["ch03.it01: Deriving the Shortcut for a Single Payment"]
    ch00_it03 --> ch03_it01
    ch02_it01 --> ch03_it01
    ch02_it03 --> ch03_it01
    ch03_it02["ch03.it02: Duration as a Balance Point"]
    ch00_it07 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Dollar Exposure: DV01 and Portfolios"]
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Convexity: Where the Straight Line Bends"]
    ch00_it03 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Moving Cash Flows: Prepayment and Extension"]
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: Twists and Buckets: Beyond Parallel Shifts"]
    ch02_it04 --> ch03_it06
    ch03_it03 --> ch03_it06
    ch04_it01["ch04.it01: Leverage: Why Small Losses Become Ruin"]
    ch00_it06 --> ch04_it01
    ch01_it04 --> ch04_it01
    ch04_it02["ch04.it02: Duration Gap: How Rate Shocks Reach Equity"]
    ch03_it03 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Hidden Losses: Book Value vs Market Value"]
    ch01_it01 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Sticky Money vs Flighty Money"]
    ch04_it02 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Repo and Haircuts: Borrowing Against Assets"]
    ch00_it05 --> ch04_it05
    ch04_it01 --> ch04_it05
    ch04_it06["ch04.it06: The Deleveraging Spiral"]
    ch00_it02 --> ch04_it06
    ch04_it01 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch04_it07["ch04.it07: Stress-Testing an Unseen Balance Sheet"]
    ch04_it03 --> ch04_it07
    ch04_it04 --> ch04_it07
    ch04_it06 --> ch04_it07
    ch05_it01["ch05.it01: Default Arithmetic"]
    ch00_it05 --> ch05_it01
    ch00_it07 --> ch05_it01
    ch05_it02["ch05.it02: What a Spread Pays For"]
    ch00_it03 --> ch05_it02
    ch02_it02 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Spread Blowouts Without a Single Default"]
    ch03_it03 --> ch05_it03
    ch04_it03 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Ratings: What the Letters Measure"]
    ch05_it01 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: The Credit Cycle: Why Calm Can Be Dangerous"]
    ch01_it02 --> ch05_it05
    ch04_it01 --> ch05_it05
    ch05_it02 --> ch05_it05
    ch05_it06["ch05.it06: Independent vs Common-Cause Defaults"]
    ch00_it07 --> ch05_it06
    ch05_it01 --> ch05_it06
    ch05_it07["ch05.it07: Pooling and Tranching: Manufacturing AAA"]
    ch05_it04 --> ch05_it07
    ch05_it06 --> ch05_it07
    ch05_it08["ch05.it08: Why AAA Can Hide a Cliff"]
    ch05_it04 --> ch05_it08
    ch05_it07 --> ch05_it08
    ch06_it01["ch06.it01: Map the Exposure Before the Hedge"]
    ch00_it02 --> ch06_it01
    ch01_it03 --> ch06_it01
    ch01_it04 --> ch06_it01
    ch06_it02["ch06.it02: Forwards and Futures: Locking a Price"]
    ch01_it03 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Swaps and DV01 Matching"]
    ch02_it04 --> ch06_it03
    ch03_it03 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Options: Paying for a Floor or a Ceiling"]
    ch06_it02 --> ch06_it04
    ch06_it05["ch06.it05: Credit Default Swaps: Insurance Against Default"]
    ch05_it01 --> ch06_it05
    ch05_it04 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: What Every Hedge Leaves Behind"]
    ch06_it02 --> ch06_it06
    ch06_it03 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: Hedge or Hidden Bet?"]
    ch04_it06 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch07_it01["ch07.it01: Why a Healthy Bank Can Be Run"]
    ch00_it06 --> ch07_it01
    ch01_it01 --> ch07_it01
    ch04_it04 --> ch07_it01
    ch07_it02["ch07.it02: The Fire-Sale Threshold"]
    ch04_it01 --> ch07_it02
    ch04_it06 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Triggers: Why This Run, Why Now"]
    ch04_it03 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Runs Without Tellers: Repo and Money Funds"]
    ch04_it05 --> ch07_it04
    ch07_it02 --> ch07_it04
    ch07_it05["ch07.it05: Circuit Breakers and Their Limits"]
    ch07_it03 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Diagnose a Run Unaided"]
    ch07_it05 --> ch07_it06
    ch08_it01["ch08.it01: Direct Dominoes: Counterparty Chains"]
    ch04_it01 --> ch08_it01
    ch06_it06 --> ch08_it01
    ch08_it02["ch08.it02: Shared Assets: Contagion Without a Contract"]
    ch04_it06 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Funding and Information Contagion"]
    ch07_it04 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: The Collateral Channel: AIG 2008"]
    ch05_it08 --> ch08_it04
    ch06_it05 --> ch08_it04
    ch08_it01 --> ch08_it04
    ch08_it05["ch08.it05: Draw the Contagion Map"]
    ch08_it02 --> ch08_it05
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Capstone A: Unseen Portfolio and Hedge"]
    ch03_it05 --> ch08_it06
    ch03_it06 --> ch08_it06
    ch04_it07 --> ch08_it06
    ch05_it03 --> ch08_it06
    ch06_it07 --> ch08_it06
    ch08_it07["ch08.it07: Capstone B: Unseen Panic"]
    ch07_it06 --> ch08_it07
    ch08_it05 --> ch08_it07
    ch08_it06 --> ch08_it07
```

## Chapter 0: Pretraining: The Money Toolkit *(Pre-Training)*

Builds from arithmetic every tool the later derivations use: rate units, self-written formulas, discounting, debt, balance sheets and counting risk.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Percentages, Percentage Points and Basis Points | `procedural` | percentage of an amount, percentage change vs percentage points, basis point | Arithmetic with whole numbers, decimals and fractions | A 50% loss followed by a 50% gain restores the starting amount.; A rate going from 2% to 3% has risen by 1%. | - |
| `ch00.it02` | Write Your Own Rules: Formulas and Row-by-Row Tables | `procedural` | variable, row rule (self-written formula), substitution, round-by-round simulation | ch00.it01, Rearranging a single equation to isolate one unknown | A formula is something to look up, not a sentence you can build yourself. | - |
| `ch00.it03` | Powers, Brackets and the Small-Change Shortcut | `procedural` | exponents, expanding and factoring brackets, small-change approximation | ch00.it02 | (1+x) squared equals 1 plus x squared.; A shortcut that works for a tiny change works just as well for a big one. | - |
| `ch00.it04` | Compounding and Present Value | `mixed` | compound growth, present value, discount factor | ch00.it03 | A dollar promised in ten years is worth a dollar today. | - |
| `ch00.it05` | Debt Contracts: Who Owes Whom, and When | `factual` | principal and coupon, maturity, default, collateral | ch00.it01 | A bank deposit is your money kept in a box, not a loan to the bank.; Buying a bond makes you a part-owner of the issuer. | - |
| `ch00.it06` | Balance Sheets and the Equity Cushion | `conceptual` | assets, liabilities, equity as the residual, balance-sheet identity | ch00.it02, ch00.it05 | Equity is a pile of cash set aside for emergencies.; Customer deposits are the bank's own money. | - |
| `ch00.it07` | Counting Risk: Frequencies and Weighted Averages | `procedural` | probability as a frequency, expected value, weighted average | ch00.it01, ch00.it02 | The expected value is the outcome you will most likely see.; A 1-in-100-year event cannot strike two years running. | - |

## Chapter 1: Three Wrecks Before Any Jargon

A rate-shocked bank, a credit boom that turned and a hedge that ran out of cash share one skeleton: exposure, leverage, cash timing and spillover.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The Bank That Bought Safe Bonds | `conceptual` | interest-rate shock, market value vs repayment value, forced sale, bank run | ch00.it04, ch00.it05, ch00.it06 | Bonds that will not default cannot cause a loss.; Paper losses are harmless because the bonds repay in full eventually. | `scene`: A stylized bank in cutaway: old low-rate bonds in the vault wear marked-down price tags beside a new higher-rate bond, depositors queue at the door, and a thin equity floor under everything is cracking. |
| `ch01.it02` | The Boom That Turned: A Credit Cycle Inverts | `conceptual` | refinancing, short-term vs long-term rates, rate inversion, lending-standard swing | ch00.it05, ch00.it06, ch01.it01 | Tighter lending is only a response to defaults, never a cause of them.; An inversion is a timer that fixes the date of the crash. | - |
| `ch01.it03` | The Hedge That Ran Out of Cash | `conceptual` | offsetting position (hedge), margin call, gain–loss timing mismatch | ch00.it05, ch00.it06, ch01.it01 | If gains and losses offset on paper, the firm cannot run out of cash. | `metaphor_illustration`: One firm with two tanks: an open drain pulls cash out today (margin calls) while a sealed tank fills with offsetting gains that can only be tapped years later. |
| `ch01.it04` | One Skeleton, Three Wrecks | `conceptual` | exposure, leverage, liquidity need, contagion | ch01.it01, ch01.it02, ch01.it03 | Every financial disaster is a one-off with nothing that transfers to the next. | - |

## Chapter 2: Bond Prices, Yields and the Curve

A bond is a list of dated promises, its price is their present value, and every rate move reprices that list.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | A Bond Is a Bundle of Dated Promises | `procedural` | cash-flow schedule, price as summed present values, zero-coupon bond | ch00.it04, ch00.it05, ch01.it01 | A bond is always worth its face value.; A bond is worth all its future payments simply added up. | `annotated_object`: Dated envelopes along a timeline, each showing its promised amount as an outline and its smaller value today as the filled part, with the unfilled share growing for later dates. |
| `ch02.it02` | Yield: The One Rate Hidden in a Price | `mixed` | yield to maturity, par, premium and discount, inverse price–yield link | ch02.it01 | The coupon rate is what a buyer earns today.; Rising rates are good news for holders of existing fixed-rate bonds. | - |
| `ch02.it03` | Bump and Reprice: Why Some Bonds Swing Harder | `procedural` | rate sensitivity, maturity effect, coupon effect | ch02.it02 | Default-free government bonds all carry the same risk.; A higher coupon makes a price more sensitive to rates. | - |
| `ch02.it04` | The Yield Curve: A Rate for Every Date | `mixed` | yield curve, maturity-specific discount rate, upward-sloping vs inverted shape | ch01.it02, ch02.it02 | There is a single interest rate at any moment, whatever the loan's term. | - |

## Chapter 3: Duration, Convexity and Portfolio Exposure

Duration is the balance point of discounted promises and turns a rate shock into a loss, with curvature, moving cash flows and curve twists as corrections.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Deriving the Shortcut for a Single Payment | `procedural` | first-order price-change rule, modified duration of a zero-coupon bond | ch00.it03, ch02.it01, ch02.it03 | The shortcut returns the exact new price. | - |
| `ch03.it02` | Duration as a Balance Point | `conceptual` | present-value weights, Macaulay duration, modified duration | ch00.it07, ch03.it01 | Duration is just time to maturity.; A bond's duration stays the same whatever its yield is. | `metaphor_illustration`: A beam marked in years with coin stacks sized by present value at each payment date and a fulcrum at the duration, beside a zero-coupon beam whose fulcrum sits directly under its single stack. |
| `ch03.it03` | Dollar Exposure: DV01 and Portfolios | `procedural` | dollar duration, DV01, value-weighted portfolio duration | ch03.it02 | Portfolio duration is the simple average of the bonds' durations.; The longest-duration bond is always the largest dollar risk. | - |
| `ch03.it04` | Convexity: Where the Straight Line Bends | `mixed` | price–yield curvature, convexity correction, large-shock error | ch00.it03, ch03.it03 | Duration alone is accurate for any size of rate move.; Convexity is an extra source of loss on plain bonds. | - |
| `ch03.it05` | Moving Cash Flows: Prepayment and Extension | `conceptual` | prepayment and call rights, extension risk, negative convexity | ch03.it04 | A bond's payment dates are always fixed in advance.; Falling rates help a mortgage bond as much as a plain bond. | `comparison`: Two beams after a rate rise: the plain bond's coins stay on their dates, while the mortgage bond's coins slide to later dates and drag its balance point outward. |
| `ch03.it06` | Twists and Buckets: Beyond Parallel Shifts | `procedural` | parallel shift, steepening and flattening, maturity-bucket DV01 | ch02.it04, ch03.it03 | All rates move together by the same amount.; Matching total duration removes all rate risk. | - |

## Chapter 4: Leverage and Funding Fragility

Borrowed money magnifies every price move, and the terms of that borrowing decide whether there is time to wait for value to return.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Leverage: Why Small Losses Become Ruin | `procedural` | leverage ratio, loss magnification, insolvency | ch00.it06, ch01.it04 | A 3% fall in asset values is a minor event for any firm.; High-quality assets make high leverage safe. | `comparison`: Two equal asset blocks resting on equity cushions of very different thickness; an identical slice of value is lost from each, denting one cushion and destroying the other. |
| `ch04.it02` | Duration Gap: How Rate Shocks Reach Equity | `procedural` | asset vs liability duration, duration gap, economic value of equity | ch03.it03, ch04.it01 | A bank with a positive interest margin today cannot be harmed by a rate rise. | - |
| `ch04.it03` | Hidden Losses: Book Value vs Market Value | `mixed` | amortized-cost (held-to-maturity) accounting, mark-to-market, unrealized loss | ch01.it01, ch04.it02 | A loss that does not show in the accounts has not happened. | - |
| `ch04.it04` | Sticky Money vs Flighty Money | `conceptual` | deposit insurance limit, uninsured depositor concentration, behavioral maturity | ch04.it02, ch04.it03 | Deposits are stable funding because most customers rarely withdraw.; All deposits are equally likely to leave. | - |
| `ch04.it05` | Repo and Haircuts: Borrowing Against Assets | `mixed` | repo, haircut, haircut-implied maximum leverage, rollover risk | ch00.it05, ch04.it01 | Borrowing secured by good collateral cannot suddenly dry up. | - |
| `ch04.it06` | The Deleveraging Spiral | `procedural` | forced deleveraging, price impact, loss spiral | ch00.it02, ch04.it01, ch04.it05 | Selling assets always makes a leveraged firm safer.; One price drop produces one round of losses. | - |
| `ch04.it07` | Stress-Testing an Unseen Balance Sheet | `procedural` | stress scenario, liquid buffer vs runnable funding | ch04.it03, ch04.it04, ch04.it06 | Surviving a rate test means the firm is also safe against withdrawals. | - |

## Chapter 5: Credit Spreads, Ratings and Tail Risk

A spread pays for losses that rarely arrive one at a time, so how losses cluster, not just their average, decides what 'safe' means.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Default Arithmetic | `procedural` | probability of default, recovery and loss given default, exposure and expected loss | ch00.it05, ch00.it07 | Default means the lender loses everything.; A low default probability means little can be lost on a given loan. | - |
| `ch05.it02` | What a Spread Pays For | `mixed` | credit spread, breakeven spread, risk and liquidity premiums | ch00.it03, ch02.it02, ch05.it01 | The spread equals the market's probability of default.; Extra yield is free income while no default has occurred. | - |
| `ch05.it03` | Spread Blowouts Without a Single Default | `procedural` | spread widening, spread duration, rate vs spread loss decomposition | ch03.it03, ch04.it03, ch05.it02 | Credit investors lose money only when a borrower defaults. | - |
| `ch05.it04` | Ratings: What the Letters Measure | `factual` | rating scale, investment grade vs high yield, downgrade-forced selling | ch05.it01, ch05.it03 | A rating tells you how far a bond's price can fall. | - |
| `ch05.it05` | The Credit Cycle: Why Calm Can Be Dangerous | `conceptual` | spread compression, covenant erosion, refinancing wall, credit crunch | ch01.it02, ch04.it01, ch05.it02 | Tight spreads prove that risk is low.; Good times make lenders steadily more careful. | - |
| `ch05.it06` | Independent vs Common-Cause Defaults | `conceptual` | default correlation, common (systematic) shock, tail outcome | ch00.it07, ch05.it01 | Holding many loans always rules out a large loss.; Portfolios with equal expected loss are equally risky. | `comparison`: Two towns with the same long-run fire damage: one loses a few scattered houses every year; the other loses nothing for years, then a wildfire takes a whole district. |
| `ch05.it07` | Pooling and Tranching: Manufacturing AAA | `procedural` | securitized loan pool, loss waterfall, attachment and detachment points | ch05.it04, ch05.it06 | Pooling and slicing make the underlying losses disappear. | `annotated_object`: A tower whose floors are tranches, flooding from the basement as pool losses rise: the first-loss floor drowns first, then the middle floors, while the senior floors stay dry until water reaches their sill. |
| `ch05.it08` | Why AAA Can Hide a Cliff | `conceptual` | cliff loss, correlation-assumption risk, crisis-state loss concentration | ch05.it04, ch05.it07 | AAA means low tail risk.; Equally rated securities behave alike in a crisis. | - |

## Chapter 6: Hedging: Moving Risk, Not Deleting It

Every hedge trades one exposure for others, so judge it by what remains and when cash falls due.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Map the Exposure Before the Hedge | `procedural` | natural exposure, exposure profile, net position | ch00.it02, ch01.it03, ch01.it04 | A firm that trades no derivatives is making no market bet. | - |
| `ch06.it02` | Forwards and Futures: Locking a Price | `mixed` | forward contract, linear payoff, futures daily margining | ch01.it03, ch06.it01 | A hedge that loses money has failed.; Futures and forwards demand cash at the same times. | - |
| `ch06.it03` | Swaps and DV01 Matching | `procedural` | fixed vs floating rate, interest-rate swap, DV01 hedge ratio | ch02.it04, ch03.it03, ch06.it02 | Paying fixed removes every form of interest-rate risk.; The swap notional should always equal the size of the hedged asset. | - |
| `ch06.it04` | Options: Paying for a Floor or a Ceiling | `conceptual` | right without obligation, payoff at expiry, premium, caps, floors and collars | ch06.it02 | An option that expires unused was wasted money. | - |
| `ch06.it05` | Credit Default Swaps: Insurance Against Default | `mixed` | protection buyer and seller, credit-event payout, collateral posting triggers | ch05.it01, ch05.it04, ch06.it04 | Selling protection is safe income because payouts are rare. | - |
| `ch06.it06` | What Every Hedge Leaves Behind | `conceptual` | basis risk, counterparty risk, collateral-cash risk, tenor mismatch | ch06.it02, ch06.it03, ch06.it05 | Hedging eliminates all risk. | `metaphor_illustration`: A hand squeezing a balloon marked price risk: the pressed spot shrinks while smaller new bulges appear marked basis, counterparty, cash calls and tenor mismatch. |
| `ch06.it07` | Hedge or Hidden Bet? | `mixed` | scenario test of hedge effectiveness, over-hedging, leveraged hedging | ch04.it06, ch06.it06 | Anything labeled a hedge reduces risk.; If a hedge works at maturity, the path there does not matter. | - |

## Chapter 7: Runs: When Illiquidity Becomes Insolvency

In a panic the price you must sell at depends on who else is leaving, so a cash problem and a value problem become one.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Why a Healthy Bank Can Be Run | `conceptual` | maturity transformation, illiquidity, first-come, first-served payout, self-fulfilling run | ch00.it06, ch01.it01, ch04.it04 | Runs strike only banks that were already insolvent.; Joining a run is always irrational. | `comparison`: Two identical bank branches: in one, calm depositors wait while loans repay on schedule; in the other, a queue empties the till, loans are carried out to be sold cheaply and the last in line gets nothing. |
| `ch07.it02` | The Fire-Sale Threshold | `procedural` | fire-sale discount, critical withdrawal level, liquidity–solvency feedback | ch04.it01, ch04.it06, ch07.it01 | Illiquidity and insolvency can be diagnosed separately during a panic.; A bank solvent at normal prices stays solvent whatever it is forced to sell. | - |
| `ch07.it03` | Triggers: Why This Run, Why Now | `conceptual` | run trigger signal, uncertainty about asset quality, run speed | ch04.it03, ch07.it02 | Runs build slowly enough to respond after they start. | - |
| `ch07.it04` | Runs Without Tellers: Repo and Money Funds | `mixed` | wholesale funding run, haircut run, money market fund redemptions | ch04.it05, ch07.it02 | Only deposit-taking banks can suffer runs. | - |
| `ch07.it05` | Circuit Breakers and Their Limits | `mixed` | emergency lending against collateral, redemption gates, moral hazard | ch07.it03, ch07.it04 | Emergency loans cure insolvency.; A redemption gate can only calm investors, never hasten their exit. | - |
| `ch07.it06` | Diagnose a Run Unaided | `procedural` | liquidity survival horizon, solvency-under-stress verdict | ch07.it05 | First label the firm illiquid or insolvent, then analyze only that problem. | - |

## Chapter 8: Contagion Paths and Unaided Diagnosis

Losses travel along nameable channels, and tracing them turns an unseen shock into a defensible verdict.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Direct Dominoes: Counterparty Chains | `procedural` | exposure network, default cascade, buffer absorption | ch04.it01, ch06.it06 | Spreading exposure across many partners always makes a system safer. | - |
| `ch08.it02` | Shared Assets: Contagion Without a Contract | `conceptual` | common asset exposure, price-mediated contagion, crowded trade | ch04.it06, ch08.it01 | A firm with no claim on a failing institution is safe from it. | `metaphor_illustration`: Separate firms with no bridges between them standing on one frozen lake of shared assets; when one hacks out ice to sell in a hurry, cracks spread under all the others. |
| `ch08.it03` | Funding and Information Contagion | `conceptual` | guilt by similarity, funding freeze, flight to safety | ch07.it04, ch08.it02 | Markets withdraw only from firms that actually share the failed firm's losses. | - |
| `ch08.it04` | The Collateral Channel: AIG 2008 | `mixed` | concentrated protection selling, wrong-way risk, collateral-call transmission | ch05.it08, ch06.it05, ch08.it01 | Buying protection from a large, highly rated firm removes the default risk. | - |
| `ch08.it05` | Draw the Contagion Map | `procedural` | channel-labeled path map, amplifiers vs circuit breakers, transmission order | ch08.it02, ch08.it03, ch08.it04 | A crisis spreads through one channel at a time. | - |
| `ch08.it06` | Capstone A: Unseen Portfolio and Hedge | `procedural` | integrated rate-and-spread stress report, reverse stress test | ch03.it05, ch03.it06, ch04.it07, ch05.it03, ch06.it07 | One 'most likely' scenario is enough to judge risk. | - |
| `ch08.it07` | Capstone B: Unseen Panic | `mixed` | diagnosis with missing data, stated assumptions and confidence | ch07.it06, ch08.it05, ch08.it06 | A firm that holds AAA paper and is hedged can be left off the contagion map.; No verdict is possible until every number is known. | - |
