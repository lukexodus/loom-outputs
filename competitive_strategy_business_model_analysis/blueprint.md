# Course Blueprint: Competitive Strategy & Business Model Analysis

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen company pitch, industry shakeup, or distribution model, judge whether a durable moat exists, where value will accrue, and which competitive counter-moves can break the model unaided.
- **Assumed Prerequisites:** Basic arithmetic: add, subtract, multiply, divide, and percentages, Rearranging a single equation with one unknown, Everyday experience as a customer of shops, apps, and subscriptions, Reading short company descriptions and business news in plain English
- **Detected Pre-Training Gaps:** Revenue, cost, profit, profit margin, and market share, Fixed versus variable costs, contribution per unit, and break-even, Willingness to pay, willingness to sell, and surplus, Demand response to price, substitutes, complements, and commodities, Churn, customer lifetime value, and acquisition cost, Invested capital, return on capital, and cost of capital, Value chains, distribution channels, revenue models, and business models

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: One Stall, One Day: Revenue, Profit, Margin, Share"]
    ch00_it02["ch00.it02: Costs That Grow With Sales and Costs That Don't"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: What Buyers and Suppliers Would Accept: Value Before Price"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Why Prices Get Pushed Down"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: A Customer Is a Stream, Not a Sale"]
    ch00_it02 --> ch00_it05
    ch00_it06["ch00.it06: Money Tied Up: Is This Profit Good Enough?"]
    ch00_it01 --> ch00_it06
    ch00_it07["ch00.it07: Who Sells to Whom: Chains, Channels, and Business Models"]
    ch00_it01 --> ch00_it07
    ch00_it03 --> ch00_it07
    ch01_it01["ch01.it01: Three Pairs, One Puzzle: Walmart and Kmart, Airbnb and Homejoy, Tempur Sealy and Casper"]
    ch00_it06 --> ch01_it01
    ch00_it07 --> ch01_it01
    ch01_it02["ch01.it02: The Copy Machine: How Rivals Compete Profit Away"]
    ch01_it01 --> ch01_it02
    ch00_it04 --> ch01_it02
    ch01_it03["ch01.it03: Better Looms, Same Margins: Operational Excellence Is Not Strategy"]
    ch01_it02 --> ch01_it03
    ch00_it02 --> ch01_it03
    ch01_it04["ch01.it04: Moat or Good Year? The Benefit-and-Barrier Test"]
    ch01_it03 --> ch01_it04
    ch00_it06 --> ch01_it04
    ch02_it01["ch02.it01: Same Cola, Different Fortunes: Concentrate Makers and Bottlers"]
    ch01_it04 --> ch02_it01
    ch00_it07 --> ch02_it01
    ch02_it02["ch02.it02: The Value Stick: Slicing What a Product Is Worth"]
    ch02_it01 --> ch02_it02
    ch00_it03 --> ch02_it02
    ch02_it03["ch02.it03: Added Value: What Vanishes If You Walk Away"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Leaks in the Bucket: Why Airlines Struggle to Keep Profit"]
    ch02_it03 --> ch02_it04
    ch00_it04 --> ch02_it04
    ch02_it05["ch02.it05: Your Turn: Who Gets the Money in Music Streaming?"]
    ch02_it04 --> ch02_it05
    ch03_it01["ch03.it01: Southwest and the Airline That Tried to Be Both"]
    ch01_it03 --> ch03_it01
    ch02_it04 --> ch03_it01
    ch03_it02["ch03.it02: Two Routes to a Wider Slice: Lower Cost or Higher Willingness to Pay"]
    ch03_it01 --> ch03_it02
    ch02_it02 --> ch03_it02
    ch03_it03["ch03.it03: Why Blockbuster Couldn't Simply Copy Netflix"]
    ch03_it01 --> ch03_it03
    ch00_it02 --> ch03_it03
    ch03_it04["ch03.it04: Your Turn: Copyable Edge or Real Trade-Off?"]
    ch03_it02 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch04_it01["ch04.it01: Walmart and Kmart Revisited: Density Versus Sheer Size"]
    ch00_it02 --> ch04_it01
    ch03_it02 --> ch04_it01
    ch04_it02["ch04.it02: Can a Newcomer Ever Get Big Enough?"]
    ch04_it01 --> ch04_it02
    ch02_it04 --> ch04_it02
    ch04_it03["ch04.it03: The Taxi Medallion: Scarce Rights and Their Undoing"]
    ch02_it03 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Process Power: Why Rivals Could Tour Toyota and Still Lag"]
    ch01_it03 --> ch04_it04
    ch04_it02 --> ch04_it04
    ch04_it05["ch04.it05: Your Turn: Stress-Test a 'We Will Win on Scale' Pitch"]
    ch04_it02 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch00_it05 --> ch04_it05
    ch05_it01["ch05.it01: First Is Not Forever: Friendster, AltaVista, and Their Followers"]
    ch01_it02 --> ch05_it01
    ch01_it04 --> ch05_it01
    ch05_it02["ch05.it02: Switching Costs: Why Unhappy Customers Stay"]
    ch05_it01 --> ch05_it02
    ch00_it05 --> ch05_it02
    ch05_it03["ch05.it03: Brand Is Trust That Commands a Premium"]
    ch05_it01 --> ch05_it03
    ch02_it02 --> ch05_it03
    ch05_it04["ch05.it04: The Direct-to-Consumer Shakeout: Mattresses and Razors"]
    ch05_it02 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch00_it05 --> ch05_it04
    ch05_it05["ch05.it05: Your Turn: Does This Head Start Convert?"]
    ch05_it04 --> ch05_it05
    ch06_it01["ch06.it01: Uber and Airbnb: Two Marketplaces, Two Kinds of Network"]
    ch01_it04 --> ch06_it01
    ch00_it07 --> ch06_it01
    ch04_it01 --> ch06_it01
    ch06_it02["ch06.it02: The Shapes of Network Value"]
    ch06_it01 --> ch06_it02
    ch00_it04 --> ch06_it02
    ch06_it03["ch06.it03: Leaky Networks: Two Apps on One Dashboard"]
    ch06_it02 --> ch06_it03
    ch05_it02 --> ch06_it03
    ch06_it04["ch06.it04: eBay and Taobao: How a Leading Network Lost China"]
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Your Turn: Grade a Network-Effect Pitch"]
    ch06_it04 --> ch06_it05
    ch01_it04 --> ch06_it05
    ch07_it01["ch07.it01: Who Got Rich From the PC? IBM Versus Microsoft and Intel"]
    ch02_it03 --> ch07_it01
    ch02_it04 --> ch07_it01
    ch07_it02["ch07.it02: Commoditize Your Complement: Why Give Android Away?"]
    ch07_it01 --> ch07_it02
    ch00_it04 --> ch07_it02
    ch07_it03["ch07.it03: Tollgates: App Stores, Retail Shelves, and Paid Search"]
    ch07_it01 --> ch07_it03
    ch05_it04 --> ch07_it03
    ch07_it04["ch07.it04: Owning the Customer: Aggregators and Their Suppliers"]
    ch07_it03 --> ch07_it04
    ch06_it02 --> ch07_it04
    ch02_it05 --> ch07_it04
    ch07_it05["ch07.it05: Your Turn: Redraw the Profit Pool After a Shakeup"]
    ch07_it02 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch08_it01["ch08.it01: Head-On Attacks: Teams and Slack, Stories and Snapchat, Amazon and Diapers.com"]
    ch05_it02 --> ch08_it01
    ch06_it03 --> ch08_it01
    ch07_it03 --> ch08_it01
    ch08_it02["ch08.it02: Flank Attacks: Craigslist and Classifieds, Minimills and Big Steel"]
    ch03_it03 --> ch08_it02
    ch02_it04 --> ch08_it02
    ch08_it03["ch08.it03: War-Game the Reply: Able, Willing, Fast Enough?"]
    ch08_it01 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: How Moats Die: Kodak, Fujifilm, and Shifting Ground"]
    ch04_it03 --> ch08_it04
    ch08_it02 --> ch08_it04
    ch08_it05["ch08.it05: Capstone I: A Cold Read of an Unseen Company Pitch"]
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch03_it04 --> ch08_it05
    ch04_it05 --> ch08_it05
    ch05_it05 --> ch08_it05
    ch06_it05 --> ch08_it05
    ch07_it05 --> ch08_it05
    ch08_it06["ch08.it06: Capstone II: An Industry Shock and a New Distribution Model"]
    ch08_it05 --> ch08_it06
    ch07_it05 --> ch08_it06
```

## Chapter 0: Business Arithmetic and Vocabulary from Zero *(Pre-Training)*

Build the few money, customer, and value-chain ideas from which every later verdict is reasoned.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | One Stall, One Day: Revenue, Profit, Margin, Share | `mixed` | Revenue, Profit, Profit margin, Market share | Basic arithmetic: add, subtract, multiply, divide, and percentages | A business with large sales must be making money; Profit and profit margin are the same measure | - |
| `ch00.it02` | Costs That Grow With Sales and Costs That Don't | `procedural` | Fixed cost, Variable cost, Contribution per unit, Break-even quantity | ch00.it01, Rearranging a single equation with one unknown | Every extra sale adds its full price to profit; A fixed cost stays fixed however large the firm grows | - |
| `ch00.it03` | What Buyers and Suppliers Would Accept: Value Before Price | `conceptual` | Willingness to pay, Willingness to sell, Surplus from a trade | ch00.it01, Everyday experience as a customer of shops, apps, and subscriptions | Price and value are the same thing; A sale creates value only for the seller | - |
| `ch00.it04` | Why Prices Get Pushed Down | `conceptual` | Demand response to price, Substitute, Complement, Commodity | ch00.it03 | Substitutes are only products that look like yours; Customers always choose the best product over a cheaper good-enough one | - |
| `ch00.it05` | A Customer Is a Stream, Not a Sale | `procedural` | Churn rate, Average customer lifetime, Customer lifetime value, Customer acquisition cost | ch00.it02 | Lifetime value is all the revenue a customer will ever pay; A cheap first sale proves the model works | - |
| `ch00.it06` | Money Tied Up: Is This Profit Good Enough? | `mixed` | Invested capital, Return on capital, Cost of capital | ch00.it01 | Any positive profit means the business is succeeding | - |
| `ch00.it07` | Who Sells to Whom: Chains, Channels, and Business Models | `mixed` | Value chain, Distribution channel, Revenue model, Business model | ch00.it01, ch00.it03 | The brand the customer sees keeps most of the money; A business model is just the product being sold | - |

## Chapter 1: Same Game, Opposite Fates

Paired winners and margin-crushed peers show that competition drains profit unless something specific stops it, and that running well is not that something.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Three Pairs, One Puzzle: Walmart and Kmart, Airbnb and Homejoy, Tempur Sealy and Casper | `conceptual` | Paired-case contrast, Persistent profit gap, Survivorship trap | ch00.it06, ch00.it07, Reading short company descriptions and business news in plain English | Winners win mainly through better leaders, hustle, or culture; Studying only successful firms reveals what causes success | - |
| `ch01.it02` | The Copy Machine: How Rivals Compete Profit Away | `conceptual` | Incumbent and entrant, Imitation, Profit erosion toward the cost of capital | ch01.it01, ch00.it04 | A profitable market stays profitable for whoever is already in it | - |
| `ch01.it03` | Better Looms, Same Margins: Operational Excellence Is Not Strategy | `mixed` | Operational effectiveness, Strategic difference, Pass-through of shared gains to customers | ch01.it02, ch00.it02 | Operational excellence is a strategy; The most efficient firm is automatically protected | - |
| `ch01.it04` | Moat or Good Year? The Benefit-and-Barrier Test | `mixed` | Moat, Benefit-and-barrier test, Durability signals | ch01.it03, ch00.it06 | Large market share or fast growth is itself a moat; Any lead over rivals is a moat even if they can copy it | `metaphor_illustration`: Two castles with equally rich treasuries, one ringed by a wide water moat and one by a dry ditch that copycats stroll across. Treasure is labeled benefit and water is labeled barrier. |

## Chapter 2: Creating Value Is Not Keeping It

Follow each unit of value to see how customers, suppliers, rivals, and the firm divide it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Same Cola, Different Fortunes: Concentrate Makers and Bottlers | `conceptual` | Profit pool, Value capture, Structural bargaining position | ch01.it04, ch00.it07 | Whoever does the most work or owns the most equipment earns the most profit | - |
| `ch02.it02` | The Value Stick: Slicing What a Product Is Worth | `conceptual` | Total value created, Customer share, Firm share, Supplier share | ch02.it01, ch00.it03 | Raising price creates more value; A firm can only gain at the customer's expense | `annotated_object`: A vertical value stick with marks for willingness to pay, price, cost, and willingness to sell. A second stick shows that moving price only re-slices, while raising willingness to pay lengthens the whole stick. |
| `ch02.it03` | Added Value: What Vanishes If You Walk Away | `procedural` | Added value, Capture ceiling, Interchangeable player | ch02.it02 | Being essential, like water, guarantees high profit; A popular product automatically has high added value | - |
| `ch02.it04` | Leaks in the Bucket: Why Airlines Struggle to Keep Profit | `conceptual` | Rivalry intensity, Threat of entry, Threat of substitutes, Buyer and supplier power | ch02.it03, ch00.it04 | A fast-growing industry is automatically profitable; An attractive industry and a firm's moat are the same thing | - |
| `ch02.it05` | Your Turn: Who Gets the Money in Music Streaming? | `procedural` | Supplier concentration, Value-capture forecast | ch02.it04 | The most visible app must be capturing most of the value | - |

## Chapter 3: Strategy Is Choosing What Not to Do

A position becomes hard to copy when imitating it would force a rival to give up something it already profits from.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Southwest and the Airline That Tried to Be Both | `conceptual` | Activity system and fit, Trade-off, Straddling | ch01.it03, ch02.it04 | Copying a winner's visible features copies its strategy | - |
| `ch03.it02` | Two Routes to a Wider Slice: Lower Cost or Higher Willingness to Pay | `conceptual` | Cost advantage, Differentiation, Segment focus, Stuck in the middle | ch03.it01, ch02.it02 | The best strategy is to be cheapest and best for everyone; Differentiation means adding more features | - |
| `ch03.it03` | Why Blockbuster Couldn't Simply Copy Netflix | `conceptual` | Counter-positioning, Cannibalization, Incumbent's dilemma | ch03.it01, ch00.it02 | Incumbents lose only because managers are asleep or foolish; Any new business model counter-positions the incumbent | `comparison`: An unbranded video-rental store, fed by leases, shelves, and a late-fee till, beside an unbranded mail-order disc warehouse on a flat monthly fee. The till and stores are marked as what copying would destroy. |
| `ch03.it04` | Your Turn: Copyable Edge or Real Trade-Off? | `procedural` | Imitation-cost audit, Falsifiable advantage claim | ch03.it02, ch03.it03 | If something can be copied in theory, rivals will copy it; If rivals have not copied it yet, they cannot | - |

## Chapter 4: Supply-Side Barriers: Scale, Density, Scarcity, Know-How

A cost or access advantage lasts only if a rival cannot reach the same volume, territory, asset, or skill without losing money.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Walmart and Kmart Revisited: Density Versus Sheer Size | `mixed` | Average cost per unit, Economies of scale, Local density advantage | ch00.it02, ch03.it02 | Bigger companies always have lower costs; National size matters more than share where costs are actually shared | `concept_diagram`: Two regional maps with the same number of stores: one clustered around a warehouse with short truck loops, one scattered across a wide area with long, thin routes. |
| `ch04.it02` | Can a Newcomer Ever Get Big Enough? | `procedural` | Minimum efficient scale, Market size relative to efficient scale, Entrant's cost handicap | ch04.it01, ch02.it04 | Any large fixed cost creates a moat; A scale advantage survives however fast the market grows | - |
| `ch04.it03` | The Taxi Medallion: Scarce Rights and Their Undoing | `conceptual` | Cornered resource, Regulatory barrier, Asset price soaking up the advantage | ch02.it03, ch04.it02 | A legal barrier is permanent; Owning a scarce asset guarantees high returns even after paying full price for it | - |
| `ch04.it04` | Process Power: Why Rivals Could Tour Toyota and Still Lag | `conceptual` | Process power, Tacit know-how, Learning curve | ch01.it03, ch04.it02 | Any well-run operation has process power; Whoever starts down the learning curve first stays ahead forever | - |
| `ch04.it05` | Your Turn: Stress-Test a 'We Will Win on Scale' Pitch | `procedural` | Break-even market share, Scale-claim audit | ch04.it02, ch04.it04, ch00.it05 | Losses spent on growth automatically turn into scale advantages later | - |

## Chapter 5: Demand-Side Barriers and the First-Mover Myth

A head start protects profit only when it becomes a switching cost, trust, or another barrier that a later rival cannot cheaply overcome.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | First Is Not Forever: Friendster, AltaVista, and Their Followers | `conceptual` | First-mover advantage, Fast follower, Head-start conversion | ch01.it02, ch01.it04 | First-mover advantage is durable by default; Followers always beat pioneers | - |
| `ch05.it02` | Switching Costs: Why Unhappy Customers Stay | `conceptual` | Switching cost, Lock-in, Installed-base pricing power | ch05.it01, ch00.it05 | A subscription creates a switching cost by itself; Retained customers must be satisfied customers | `annotated_object`: A small clinic's front desk where old software is wired into patient records, staff habits, billing, and reminders, each cable labeled as a cost of leaving, beside a phone app removed with one tap. |
| `ch05.it03` | Brand Is Trust That Commands a Premium | `conceptual` | Brand premium, Buyer uncertainty reduction, Awareness versus willingness to pay | ch05.it01, ch02.it02 | A well-known name is automatically a strong brand; Heavy advertising buys a durable brand | - |
| `ch05.it04` | The Direct-to-Consumer Shakeout: Mattresses and Razors | `mixed` | Low barrier to launch, Rented customer access, Acquisition-cost inflation | ch05.it02, ch05.it03, ch00.it05 | Selling direct removes the middleman and keeps that margin; A viral launch proves a defensible business | - |
| `ch05.it05` | Your Turn: Does This Head Start Convert? | `procedural` | Conversion-mechanism test, Retention evidence | ch05.it04 | A large early user count proves lock-in | - |

## Chapter 6: Platforms and Network Effects: Strong, Weak, and Leaky

A network protects a platform only to the extent that users gain from one another, cannot cheaply use rivals too, and cannot route around it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Uber and Airbnb: Two Marketplaces, Two Kinds of Network | `conceptual` | Platform, Network effect, Local versus global network | ch01.it04, ch00.it07, ch04.it01 | Network effects are automatically defensible; Every new user anywhere makes the service better for everyone | `comparison`: Two maps side by side: ride-hailing as separate city islands where only nearby drivers matter, and home-sharing where travelers from any city connect to homes in any other. |
| `ch06.it02` | The Shapes of Network Value | `conceptual` | Same-side network effect, Cross-side network effect, Saturation, Negative network effect | ch06.it01, ch00.it04 | Network value keeps rising steeply with every added user | - |
| `ch06.it03` | Leaky Networks: Two Apps on One Dashboard | `conceptual` | Multi-homing, Multi-homing cost, Disintermediation | ch06.it02, ch05.it02 | Platform users stick to one platform; After making a match, a platform keeps earning from that relationship | `scene`: A parked car with two phones pinging two different ride apps, paired with a doorstep where a cleaner and client swap numbers while the booking app sits ignored. |
| `ch06.it04` | eBay and Taobao: How a Leading Network Lost China | `mixed` | Cold-start problem, Market tipping, Winner-take-most conditions | ch06.it03 | The platform with the most users has already won; Every network market ends with a single winner | - |
| `ch06.it05` | Your Turn: Grade a Network-Effect Pitch | `procedural` | Network defensibility scorecard, Kill condition | ch06.it04, ch01.it04 | A rising user count proves a network effect exists | - |

## Chapter 7: Where Value Accrues: Layers, Complements, and Gatekeepers

Profit collects at the hardest-to-replace point in a chain and moves when a layer becomes a commodity or someone new controls access to the customer.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Who Got Rich From the PC? IBM Versus Microsoft and Intel | `conceptual` | Control point, Modular versus integrated design, Layer commoditization | ch02.it03, ch02.it04 | The firm that assembles or brands the final product earns the most; Opening a standard benefits every layer equally | `annotated_object`: An exploded view of a generic 1990s desktop computer, each part tagged as many-supplier or hard-to-replace, with the processor and operating system highlighted as control points. |
| `ch07.it02` | Commoditize Your Complement: Why Give Android Away? | `conceptual` | Complementor, Complement strategy, Profit migration | ch07.it01, ch00.it04 | Giving a product away means it earns the firm nothing; A partner is never a strategic threat | - |
| `ch07.it03` | Tollgates: App Stores, Retail Shelves, and Paid Search | `mixed` | Gatekeeper, Auction for customer access, Private label | ch07.it01, ch05.it04 | The internet removes intermediaries; A better product always escapes the channel owner's toll | `metaphor_illustration`: One toll bridge into a market town, with look-alike sellers queuing and the toll keeper raising the fee as the queue grows. A second bridge is shown pulling the toll down. |
| `ch07.it04` | Owning the Customer: Aggregators and Their Suppliers | `conceptual` | Aggregator, Ownership of demand, Supplier counter-integration | ch07.it03, ch06.it02, ch02.it05 | Whoever makes the product or content controls the value | - |
| `ch07.it05` | Your Turn: Redraw the Profit Pool After a Shakeup | `procedural` | Scarcity shift, Before-and-after value map | ch07.it02, ch07.it04 | A technology that creates huge value must enrich the firms that build it | - |

## Chapter 8: Break the Model: Counter-Moves and the Final Verdict

A moat verdict is finished only after you have played the attacker, tested the defender's reply, and named what would prove you wrong.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Head-On Attacks: Teams and Slack, Stories and Snapchat, Amazon and Diapers.com | `conceptual` | Bundling, Copying backed by distribution, Price-war attack | ch05.it02, ch06.it03, ch07.it03 | A better product is enough to survive a bundled rival; A well-funded rival can copy its way past any moat | - |
| `ch08.it02` | Flank Attacks: Craigslist and Classifieds, Minimills and Big Steel | `conceptual` | Unbundling, Low-end disruption, Asymmetric motivation | ch03.it03, ch02.it04 | Disruption means any big change or new technology; Incumbents always lose to newcomers | `concept_diagram`: Steel market tiers rising from low-margin reinforcing bar to high-margin sheet, with small mills climbing and large mills retreating upward onto ever narrower ground. |
| `ch08.it03` | War-Game the Reply: Able, Willing, Fast Enough? | `procedural` | Capability to respond, Incentive to respond, Response speed, Second-round counter-move | ch08.it01, ch08.it02 | Rivals stand still while you execute your plan; Rivals always retaliate with everything they have | - |
| `ch08.it04` | How Moats Die: Kodak, Fujifilm, and Shifting Ground | `conceptual` | Technology shift, Rule or demand shift, Early warning indicator | ch04.it03, ch08.it02 | A moat proven in the past will keep holding; Seeing a shift coming is enough to survive it | - |
| `ch08.it05` | Capstone I: A Cold Read of an Unseen Company Pitch | `procedural` | Three-question verdict memo, Stated confidence and reversal trigger | ch08.it03, ch08.it04, ch03.it04, ch04.it05, ch05.it05, ch06.it05, ch07.it05 | Running every framework in turn is the same as reaching a judgment; A strong verdict expresses no uncertainty | - |
| `ch08.it06` | Capstone II: An Industry Shock and a New Distribution Model | `procedural` | Shock-to-moat tracing, Channel stress test | ch08.it05, ch07.it05 | The winners before a shock will be the winners after it | - |
