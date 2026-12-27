# Course Blueprint: Econ 01 - Market Incentives & Strategic Choice

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen pricing policy, regulation, labor shift, or multi-firm rivalry, diagnose the equilibrium incentives, second-order effects, and market-failure failure modes unaided.
- **Assumed Prerequisites:** basic arithmetic, rearranging a single equation, reading a simple table, everyday buying and selling
- **Detected Pre-Training Gaps:** Price–quantity graphs and slope, Straight-line rules and their crossing points, Percent change and ratios of percent changes, Money totals as rectangle and triangle areas, Chance-weighted averages

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Plotting Price Against Quantity"]
    ch00_it02["ch00.it02: Straight-Line Rules and Where They Cross"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Percent Change and Responsiveness Ratios"]
    ch00_it04["ch00.it04: Money Totals as Areas"]
    ch00_it01 --> ch00_it04
    ch00_it05["ch00.it05: Chance-Weighted Averages"]
    ch01_it01["ch01.it01: Four Markets That Surprise Us"]
    ch01_it02["ch01.it02: What One More Shift Really Costs"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: One More Trip: Deciding at the Margin"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Why Both Sides of a Trade Can Gain"]
    ch01_it02 --> ch01_it04
    ch01_it05["ch01.it05: From a Line of Buyers to Demand and Supply"]
    ch00_it01 --> ch01_it05
    ch01_it03 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: The Market-Clearing Price and What Moves It"]
    ch00_it02 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch01_it07["ch01.it07: Surplus: Scoring Who Gains"]
    ch00_it04 --> ch01_it07
    ch01_it06 --> ch01_it07
    ch02_it01["ch02.it01: The Rent Cap: Who Gets the Flat?"]
    ch01_it06 --> ch02_it01
    ch02_it02["ch02.it02: Rationing Without Price"]
    ch01_it07 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Side Doors: Quality Decay and Black Markets"]
    ch01_it03 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Elasticity: How Strongly Buyers Respond"]
    ch00_it03 --> ch02_it04
    ch01_it05 --> ch02_it04
    ch02_it05["ch02.it05: Does a Price Rise Pay?"]
    ch00_it04 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: The Slow Burn: Supply Response and Time"]
    ch02_it03 --> ch02_it06
    ch02_it04 --> ch02_it06
    ch02_it07["ch02.it07: Price Floors and Unsold Surplus"]
    ch02_it01 --> ch02_it07
    ch02_it02 --> ch02_it07
    ch02_it08["ch02.it08: The Winners-and-Losers Ledger"]
    ch01_it07 --> ch02_it08
    ch02_it05 --> ch02_it08
    ch02_it06 --> ch02_it08
    ch02_it07 --> ch02_it08
    ch03_it01["ch03.it01: The Generator Next Door: Externalities"]
    ch01_it03 --> ch03_it01
    ch01_it07 --> ch03_it01
    ch03_it02["ch03.it02: Pricing or Capping the Harm"]
    ch02_it04 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Bargaining over Spillovers"]
    ch01_it04 --> ch03_it03
    ch03_it01 --> ch03_it03
    ch03_it04["ch03.it04: The Crowded Fishing Bay"]
    ch01_it03 --> ch03_it04
    ch03_it01 --> ch03_it04
    ch03_it05["ch03.it05: Public Goods and Free Riding"]
    ch03_it04 --> ch03_it05
    ch04_it01["ch04.it01: The Only Pharmacy in Town"]
    ch01_it03 --> ch04_it01
    ch02_it05 --> ch04_it01
    ch04_it02["ch04.it02: Monopoly Output and Markup"]
    ch00_it02 --> ch04_it02
    ch02_it08 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Same Product, Different Prices"]
    ch02_it04 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Why Rivals Do or Don't Show Up"]
    ch02_it06 --> ch04_it04
    ch04_it02 --> ch04_it04
    ch04_it05["ch04.it05: Platforms and Network Effects"]
    ch03_it01 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch04_it06["ch04.it06: Regulating Market Power"]
    ch02_it01 --> ch04_it06
    ch04_it02 --> ch04_it06
    ch04_it04 --> ch04_it06
    ch05_it01["ch05.it01: Why Hire One More Worker?"]
    ch01_it03 --> ch05_it01
    ch01_it05 --> ch05_it01
    ch05_it02["ch05.it02: Supplying Hours: The Surge-Pay Response"]
    ch01_it02 --> ch05_it02
    ch01_it03 --> ch05_it02
    ch05_it03["ch05.it03: Labor Shifts and Wage Gaps"]
    ch01_it06 --> ch05_it03
    ch05_it01 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: The One-Employer Town"]
    ch04_it01 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Minimum Wage: Diagnose Before You Predict"]
    ch02_it07 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Paying for Performance"]
    ch01_it03 --> ch05_it06
    ch05_it01 --> ch05_it06
    ch05_it07["ch05.it07: Platform Pay and Rider Flooding"]
    ch04_it05 --> ch05_it07
    ch05_it02 --> ch05_it07
    ch05_it04 --> ch05_it07
    ch05_it06 --> ch05_it07
    ch06_it01["ch06.it01: The Used Motorbike Nobody Trusts"]
    ch00_it05 --> ch06_it01
    ch01_it04 --> ch06_it01
    ch01_it06 --> ch06_it01
    ch06_it02["ch06.it02: The Insurance Spiral"]
    ch02_it05 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Moral Hazard: Behavior After the Deal"]
    ch05_it06 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it04["ch06.it04: Signals and Screens"]
    ch04_it03 --> ch06_it04
    ch06_it01 --> ch06_it04
    ch06_it05["ch06.it05: Ratings, Reputation, and Certification"]
    ch06_it02 --> ch06_it05
    ch06_it03 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch07_it01["ch07.it01: Two Stalls, One Street"]
    ch01_it03 --> ch07_it01
    ch07_it02["ch07.it02: Dominance and Nash Equilibrium"]
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: The Prisoner's Dilemma in Markets"]
    ch03_it04 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Coordination and Standoffs"]
    ch04_it05 --> ch07_it04
    ch07_it02 --> ch07_it04
    ch07_it05["ch07.it05: Inspectors and Rule-Breakers"]
    ch00_it02 --> ch07_it05
    ch00_it05 --> ch07_it05
    ch07_it02 --> ch07_it05
    ch07_it06["ch07.it06: Moving First: Threats and Commitment"]
    ch04_it04 --> ch07_it06
    ch07_it02 --> ch07_it06
    ch07_it07["ch07.it07: Bidding in a Second-Price Auction"]
    ch01_it04 --> ch07_it07
    ch07_it02 --> ch07_it07
    ch07_it08["ch07.it08: First-Price Shading and the Winner's Curse"]
    ch00_it05 --> ch07_it08
    ch06_it01 --> ch07_it08
    ch07_it07 --> ch07_it08
    ch08_it01["ch08.it01: Gas Stations Across the Road"]
    ch04_it02 --> ch08_it01
    ch07_it03 --> ch08_it01
    ch08_it02["ch08.it02: Choosing Capacity: Cournot Rivalry"]
    ch00_it02 --> ch08_it02
    ch04_it02 --> ch08_it02
    ch07_it02 --> ch08_it02
    ch08_it03["ch08.it03: Escaping the Price War"]
    ch02_it04 --> ch08_it03
    ch04_it05 --> ch08_it03
    ch08_it01 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Repeat Rivals and Tacit Collusion"]
    ch07_it06 --> ch08_it04
    ch08_it01 --> ch08_it04
    ch08_it05["ch08.it05: Building Your Diagnosis Protocol"]
    ch02_it08 --> ch08_it05
    ch03_it02 --> ch08_it05
    ch04_it06 --> ch08_it05
    ch05_it05 --> ch08_it05
    ch05_it07 --> ch08_it05
    ch06_it05 --> ch08_it05
    ch07_it08 --> ch08_it05
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Capstone: Unseen Cases, Unaided"]
    ch08_it05 --> ch08_it06
```

## Chapter 0: Market-Reading Tools *(Pre-Training)*

Five small tools (plots, straight-line rules, percent change, money areas and chance-weighted averages) support every later diagnosis.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Plotting Price Against Quantity | `procedural` | Price–quantity point, Price-on-vertical-axis convention, Slope as rise over run | basic arithmetic, reading a simple table | Price must go on the horizontal axis because it causes the quantity | - |
| `ch00.it02` | Straight-Line Rules and Where They Cross | `procedural` | Linear price–quantity rule, Crossing point of two rules, Setting two expressions equal | ch00.it01, rearranging a single equation | The equals sign means compute the answer, not that both sides must match | - |
| `ch00.it03` | Percent Change and Responsiveness Ratios | `procedural` | Percent change from a base, Midpoint base, Ratio of two percent changes | basic arithmetic | A 20% rise followed by a 20% fall returns to the start; Equal money changes are equally big changes | - |
| `ch00.it04` | Money Totals as Areas | `procedural` | Revenue rectangle, Triangle area as half a rectangle, Shaded region as money | ch00.it01 | Area on a price–quantity graph counts units, not money | - |
| `ch00.it05` | Chance-Weighted Averages | `mixed` | Chance as long-run frequency, Chance-weighted average | basic arithmetic | The average value is the most likely outcome and will occur on a single try | - |

## Chapter 1: Incentives, Margins, and Mutual Gains

Markets are people responding to payoffs one unit at a time and trading only when each side expects to come out ahead.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Four Markets That Surprise Us | `conceptual` | Incentive, First-order effect, Second-order effect | everyday buying and selling, basic arithmetic | A policy's effect is whatever its designers intended; People behave the same after the rules change | - |
| `ch01.it02` | What One More Shift Really Costs | `conceptual` | Scarcity, Trade-off, Opportunity cost | ch01.it01 | Cost means only the money paid out; Opportunity cost adds up every option given up | - |
| `ch01.it03` | One More Trip: Deciding at the Margin | `mixed` | Marginal benefit, Marginal cost, Continue while benefit covers cost, Sunk cost | ch01.it02, reading a simple table | Decide by comparing average benefit with average cost; Money already spent is a reason to keep going | - |
| `ch01.it04` | Why Both Sides of a Trade Can Gain | `conceptual` | Willingness to pay, Willingness to accept, Gains from trade | ch01.it02 | Trade is zero-sum: the seller's gain is the buyer's loss; No value is created unless something new is produced | `comparison`: The same phone and cash before and after a sale, each holder tagged with what the items are worth to them, showing total value held rising with no new object; beside it, a zero-sum bet where one side's win is the other's loss |
| `ch01.it05` | From a Line of Buyers to Demand and Supply | `mixed` | Demand as ranked willingness to pay, Supply as ranked marginal cost, Marginal buyer and seller | ch00.it01, ch01.it03, ch01.it04 | Demand means how badly people need something, whatever the price; Supply means the total stock that exists | `scene`: Individual buyers ranked by how much each would pay, shown at descending heights, with a movable price bar that admits some and turns away the rest, as the step before the staircase plot |
| `ch01.it06` | The Market-Clearing Price and What Moves It | `conceptual` | Market-clearing price, Shortage and surplus pressure, Shift versus movement along a curve | ch00.it02, ch01.it05 | A higher price shifts the demand curve; Sellers in a competitive market can charge whatever they choose | - |
| `ch01.it07` | Surplus: Scoring Who Gains | `mixed` | Consumer surplus, Producer surplus, Total surplus and efficiency | ch00.it04, ch01.it06 | Efficient means fair or equal | - |

## Chapter 2: Price Controls and the Chain of Responses

When a price is held away from where it would settle, the market rations some other way, so follow every response to find who really wins.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | The Rent Cap: Who Gets the Flat? | `conceptual` | Price ceiling, Binding versus non-binding cap, Shortage | ch01.it06 | A price control helps every buyer it is meant to help; Any cap lowers the price, even one set above the market level | `scene`: One capped-rent flat, a single key, and a long line of eligible applicants, most of whom will leave without a home |
| `ch02.it02` | Rationing Without Price | `conceptual` | Non-price rationing, Search and waiting costs, Misallocation | ch01.it07, ch02.it01 | Whoever gets the cheap unit is the one who needs it most; Waiting in line costs nothing | - |
| `ch02.it03` | Side Doors: Quality Decay and Black Markets | `conceptual` | Quality as a hidden price, Side payments and black markets, Exit to uncontrolled uses | ch01.it03, ch02.it02 | The legal price is the full price people pay | - |
| `ch02.it04` | Elasticity: How Strongly Buyers Respond | `mixed` | Price elasticity of demand, Elastic versus inelastic, Substitutes as a key driver | ch00.it03, ch01.it05 | Elasticity is the same thing as the slope of the line; Necessities never respond to price at all | - |
| `ch02.it05` | Does a Price Rise Pay? | `procedural` | Total revenue, Price effect versus quantity effect, Elasticity revenue rule | ch00.it04, ch02.it04 | Raising the price always raises revenue | - |
| `ch02.it06` | The Slow Burn: Supply Response and Time | `conceptual` | Price elasticity of supply, Short run versus long run, Stock adjustment | ch02.it03, ch02.it04 | What happens right after a policy is its full effect | `comparison`: The same capped-rent street in year one and year ten: maintained rentals versus peeling paint, units converted to owner or office use, and no new construction |
| `ch02.it07` | Price Floors and Unsold Surplus | `conceptual` | Price floor, Excess supply, Rationing the right to sell | ch02.it01, ch02.it02 | A price floor raises every seller's income | - |
| `ch02.it08` | The Winners-and-Losers Ledger | `mixed` | Transfer versus destroyed value, Deadweight loss, Response-chain ledger | ch01.it07, ch02.it05, ch02.it06, ch02.it07 | Price controls only move money around, so one group's loss is another's equal gain | - |

## Chapter 3: Spillovers and Shared Resources

When costs or benefits land on people outside a decision, privately sensible choices can overshoot or undershoot what is best overall.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The Generator Next Door: Externalities | `conceptual` | External cost, External benefit, Private versus social margin | ch01.it03, ch01.it07 | A voluntary trade cannot harm anyone; The right amount of any harmful activity is zero | `scene`: A buyer and seller happily completing a deal at a food stall while its generator smoke drifts onto a neighbor's drying laundry; the neighbor is no part of the deal |
| `ch03.it02` | Pricing or Capping the Harm | `mixed` | Corrective per-unit charge, Tradable permit cap, Least-cost abatement | ch02.it04, ch03.it01 | Requiring every firm to cut equally is the cheapest route; Permit trading lets total pollution rise above the cap | - |
| `ch03.it03` | Bargaining over Spillovers | `conceptual` | Property-right assignment, Coase bargaining, Transaction costs | ch01.it04, ch03.it01 | Only a government mandate can correct a spillover; If bargaining reaches the same level, it matters to nobody who holds the right | - |
| `ch03.it04` | The Crowded Fishing Bay | `conceptual` | Common resource, Tragedy of the commons, Access rules and quotas | ch01.it03, ch03.it01 | People will naturally conserve a resource they all depend on | - |
| `ch03.it05` | Public Goods and Free Riding | `conceptual` | Rivalry, Excludability, Free riding | ch03.it04 | Anything a government provides is a public good | - |

## Chapter 4: Market Power and Industrial Organization

A seller big enough to move the price faces a different margin, which changes output, pricing, entry and the right regulation.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | The Only Pharmacy in Town | `mixed` | Market power, Marginal revenue, Price cut on earlier units | ch01.it03, ch02.it05 | A seller with market power earns the full price on each extra sale | - |
| `ch04.it02` | Monopoly Output and Markup | `mixed` | Marginal revenue equals marginal cost rule, Markup, Monopoly deadweight loss | ch00.it02, ch02.it08, ch04.it01 | A monopolist charges the highest price it can name | - |
| `ch04.it03` | Same Product, Different Prices | `conceptual` | Price discrimination, Segmenting by elasticity, Resale prevention, Self-selection menu | ch02.it04, ch04.it02 | Price discrimination always destroys total value | - |
| `ch04.it04` | Why Rivals Do or Don't Show Up | `conceptual` | Average cost with fixed costs, Entry and profit erosion, Barriers to entry, Natural monopoly | ch02.it06, ch04.it02 | Rivals will always appear wherever profits are high; More firms always means lower cost and price | `annotated_object`: A cutaway street with two complete, half-used water-main networks side by side, annotated to show the fixed cost paid twice to serve the same households |
| `ch04.it05` | Platforms and Network Effects | `conceptual` | Network effect, Two-sided market, Cross-side subsidy, Switching cost | ch03.it01, ch04.it04 | A price below cost is always irrational or meant to destroy rivals | - |
| `ch04.it06` | Regulating Market Power | `mixed` | Price cap on a monopoly, Cost-plus regulation, Antitrust remedy | ch02.it01, ch04.it02, ch04.it04 | Every price ceiling creates a shortage; Cost-plus pricing gives a firm a reason to save money | - |

## Chapter 5: Work, Wages, and Platform Labor

A wage is a price on time and effort, so each pay rule changes who works, how long, and at what.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Why Hire One More Worker? | `mixed` | Diminishing marginal product, Marginal revenue product, Hiring rule | ch01.it03, ch01.it05 | Pay reflects how important or hard a job is, regardless of what one more worker adds | - |
| `ch05.it02` | Supplying Hours: The Surge-Pay Response | `conceptual` | Whether to work versus how many hours, Substitution effect, Income effect | ch01.it02, ch01.it03 | A higher wage always makes each worker supply more hours | - |
| `ch05.it03` | Labor Shifts and Wage Gaps | `conceptual` | Equilibrium wage, Labor demand and supply shifts, Compensating differential | ch01.it06, ch05.it01, ch05.it02 | There is a fixed number of jobs, so each newcomer displaces one worker | - |
| `ch05.it04` | The One-Employer Town | `mixed` | Monopsony, Marginal cost of hiring above the wage, Wage below marginal revenue product | ch04.it01, ch05.it03 | Only sellers can hold market power | - |
| `ch05.it05` | Minimum Wage: Diagnose Before You Predict | `conceptual` | Minimum wage as a price floor, Monopsony employment effect, Non-wage adjustment margins | ch02.it07, ch05.it04 | A minimum wage always destroys jobs; A minimum wage helps every low-wage worker | - |
| `ch05.it06` | Paying for Performance | `conceptual` | Principal–agent problem, Piece rate versus hourly pay, Multitasking distortion | ch01.it03, ch05.it01 | Stronger incentives always improve performance | - |
| `ch05.it07` | Platform Pay and Rider Flooding | `mixed` | Free entry dilutes earnings, Utilization and idle time, Contractor status and shifted costs | ch04.it05, ch05.it02, ch05.it04, ch05.it06 | A higher per-trip rate permanently raises riders' hourly earnings | `comparison`: The same restaurant strip before and after a per-trip pay raise: a few busy delivery riders versus a curb crowded with idle riders sharing the same number of orders |

## Chapter 6: Hidden Information

When one side knows what the other cannot see, good quality and careful behavior can be driven out, and competition alone need not repair it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | The Used Motorbike Nobody Trusts | `conceptual` | Asymmetric information, Adverse selection, Market unraveling | ch00.it05, ch01.it04, ch01.it06 | A competitive market self-corrects when sellers know more than buyers; Buyers can pay the average value and everyone keeps trading | `comparison`: A used-motorbike lot across successive rounds: bikes look alike to buyers while cutaways show the engine condition sellers know; owners of sound bikes wheel them away as the offer drops |
| `ch06.it02` | The Insurance Spiral | `mixed` | Risk pool, Break-even premium, Premium spiral, Pooling rules and mandates | ch02.it05, ch06.it01 | Raising the premium will always cover rising costs | - |
| `ch06.it03` | Moral Hazard: Behavior After the Deal | `conceptual` | Hidden action, Moral hazard, Deductibles and monitoring | ch05.it06, ch06.it01 | Moral hazard just means people being dishonest; Adverse selection and moral hazard are the same problem | - |
| `ch06.it04` | Signals and Screens | `conceptual` | Costly signal, Screening menu, Separating versus pooling | ch04.it03, ch06.it01 | Any claim of quality informs buyers, even one that is free to fake | - |
| `ch06.it05` | Ratings, Reputation, and Certification | `mixed` | Reputation from repeat dealing, Third-party certification, Gaming the fix | ch06.it02, ch06.it03, ch06.it04 | Online ratings eliminate information asymmetry | - |

## Chapter 7: Strategic Choice: Games and Auctions

When your best move depends on what others do, look for outcomes that no player wants to leave alone.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Two Stalls, One Street | `conceptual` | Strategic interdependence, Payoff table, Best response | ch01.it03, reading a simple table | My rival's choice stays fixed whatever I do | - |
| `ch07.it02` | Dominance and Nash Equilibrium | `mixed` | Dominant strategy, Nash equilibrium, Unilateral deviation test | ch07.it01 | Equilibrium is the outcome with the largest total payoff | - |
| `ch07.it03` | The Prisoner's Dilemma in Markets | `conceptual` | Prisoner's dilemma, Private versus joint interest, Changing payoffs | ch03.it04, ch07.it02 | Rational players cooperate whenever both would benefit | - |
| `ch07.it04` | Coordination and Standoffs | `conceptual` | Multiple equilibria, Coordination game, Focal point, Game of chicken | ch04.it05, ch07.it02 | Every game has exactly one equilibrium; Players will naturally land on the best equilibrium | - |
| `ch07.it05` | Inspectors and Rule-Breakers | `mixed` | No pure-strategy equilibrium, Mixed strategy, Indifference condition | ch00.it02, ch00.it05, ch07.it02 | The size of the fine alone sets how often people break a rule | - |
| `ch07.it06` | Moving First: Threats and Commitment | `mixed` | Game tree and backward induction, Credible threat, Commitment | ch04.it04, ch07.it02 | A loud threat deters even when carrying it out would hurt the threatener | `metaphor_illustration`: An army that has burned its own boats facing an opponent who now knows retreat is impossible, mapped explicitly to an incumbent sinking money into capacity it cannot resell |
| `ch07.it07` | Bidding in a Second-Price Auction | `mixed` | Private value, Second-price sealed bid, Truthful bidding dominance | ch01.it04, ch07.it02 | Bidding above my value can only help because the winner pays the second price | - |
| `ch07.it08` | First-Price Shading and the Winner's Curse | `conceptual` | Bid shading, Common value, Winner's curse | ch00.it05, ch06.it01, ch07.it07 | Winning confirms that my estimate was right | - |

## Chapter 8: Price Wars and Unaided Market Diagnosis

Combine margins, responses, information and strategy to forecast what buyers, workers and rivals do next without a worked template.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Gas Stations Across the Road | `conceptual` | Price competition with identical goods, Undercutting spiral, Price driven to marginal cost | ch04.it02, ch07.it03 | Only a market with many firms can force price down to cost | `scene`: Two identical fuel stations facing each other with visible price boards, drivers streaming to whichever board is slightly lower |
| `ch08.it02` | Choosing Capacity: Cournot Rivalry | `mixed` | Residual demand, Quantity best response, Cournot equilibrium | ch00.it02, ch04.it02, ch07.it02 | A rival's output has no effect on my best output | - |
| `ch08.it03` | Escaping the Price War | `conceptual` | Product differentiation, Capacity limits, Price-matching guarantee | ch02.it04, ch04.it05, ch08.it01, ch08.it02 | A price-matching guarantee must lower prices for buyers | - |
| `ch08.it04` | Repeat Rivals and Tacit Collusion | `conceptual` | Repeated game, Punishment strategy, Conditions that break collusion | ch07.it06, ch08.it01 | Matching high prices prove a secret agreement; A cartel agreement enforces itself once made | - |
| `ch08.it05` | Building Your Diagnosis Protocol | `procedural` | Actor-and-margin map, Market-failure screen, Assumptions that flip the forecast | ch02.it08, ch03.it02, ch04.it06, ch05.it05, ch05.it07, ch06.it05, ch07.it08, ch08.it03, ch08.it04 | One favorite model fits every case; A policy's stated goal tells you its effect | - |
| `ch08.it06` | Capstone: Unseen Cases, Unaided | `mixed` | Model selection for a novel case, Interacting market failures | ch08.it05 | A real case contains only one market failure at a time; Fixing one failure leaves the other incentives unchanged | - |
