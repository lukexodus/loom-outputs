# Course Blueprint: Legal Reasoning, Property & Regulatory Design

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen contract clause, property/land dispute, liability rule, or agency regulation, evaluate how legal rules allocate risk, create loopholes, and perform under real enforcement limits unaided.
- **Assumed Prerequisites:** Careful reading of everyday English, Arithmetic with whole numbers, decimals, and percentages, Rearranging a single linear equation for one unknown, Everyday experience of buying, renting, borrowing, and living near neighbors
- **Detected Pre-Training Gaps:** Anatomy of a rule: trigger, duty or permission, consequence, Conditions, exceptions, and defined terms in rule text, Sources of rules, decision-makers, remedies, and who must act to enforce, Reasoning from decided cases by analogy and distinction, Probability as frequency and expected loss, Incentives, opportunity cost, and marginal comparison, Gains from exchange: willingness to pay, willingness to accept, surplus

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: 'No Parking, $50 Fine': The Anatomy of a Rule"]
    ch00_it02["ch00.it02: A Refund 'If Damaged and Unused': AND, OR, UNLESS"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: The Loud Party Next Door: Who Writes, Decides, and Enforces"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: The Last Tenant's Case and Yours: Precedent and Analogy"]
    ch00_it02 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: 100 Parcels Shipped, 3 Broken: Risk as Counting"]
    ch00_it06["ch00.it06: Risk the Ticket or Pay the Garage: Incentives at the Margin"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Selling a Used Bike: Gains From Exchange"]
    ch00_it06 --> ch00_it07
    ch01_it01["ch01.it01: Same Sign, Two Streets: Law on Paper vs Law in Action"]
    ch00_it01 --> ch01_it01
    ch00_it03 --> ch01_it01
    ch00_it06 --> ch01_it01
    ch01_it02["ch01.it02: The Borrowed Camera Falls in the River: Who Bears the Loss?"]
    ch00_it02 --> ch01_it02
    ch00_it05 --> ch01_it02
    ch00_it06 --> ch01_it02
    ch01_it03["ch01.it03: 'No Vehicles in the Park': Purpose, Gaps, and Loopholes"]
    ch00_it02 --> ch01_it03
    ch00_it04 --> ch01_it03
    ch01_it01 --> ch01_it03
    ch01_it04["ch01.it04: 'Speed Limit 40' vs 'Drive Reasonably': Rules and Standards"]
    ch01_it02 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: The Gym Waiver: Your First Three-Question Audit"]
    ch01_it01 --> ch01_it05
    ch01_it02 --> ch01_it05
    ch01_it03 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch02_it01["ch02.it01: 'Deal, 200 for the Laptop': When Does a Promise Bind?"]
    ch00_it02 --> ch02_it01
    ch00_it03 --> ch02_it01
    ch00_it07 --> ch02_it01
    ch02_it02["ch02.it02: Two Ships Named Peerless: Diagnosing Ambiguity"]
    ch00_it02 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: What Counts as 'Chicken'? Text, Context, and Tie-Breakers"]
    ch00_it04 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: 'The Salesman Promised Free Repairs': What the Signed Paper Shuts Out"]
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Stress-Testing a Delivery Clause: Who Will Exploit the Second Reading?"]
    ch01_it05 --> ch02_it05
    ch02_it02 --> ch02_it05
    ch02_it03 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch03_it01["ch03.it01: The Caterer and the Power Cut: Gaps and Default Rules"]
    ch01_it02 --> ch03_it01
    ch02_it01 --> ch03_it01
    ch02_it03 --> ch03_it01
    ch03_it02["ch03.it02: Flooded Warehouse, Faulty Pump: Force Majeure and Warranties"]
    ch00_it02 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: An Injured Guest Sues the Venue: Indemnities and Liability Caps"]
    ch00_it05 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: The Fully Covered Rental Car: When Protection Changes Behavior"]
    ch00_it06 --> ch03_it04
    ch01_it02 --> ch03_it04
    ch03_it02 --> ch03_it04
    ch03_it05["ch03.it05: The Supplier Gets a Better Offer: Remedies for Breach"]
    ch00_it07 --> ch03_it05
    ch03_it01 --> ch03_it05
    ch03_it06["ch03.it06: The Non-Refundable Deposit: Penalties, Unfair Terms, and Bluff Clauses"]
    ch01_it01 --> ch03_it06
    ch02_it04 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch04_it01["ch04.it01: One House, Four Claimants: Property as a Bundle of Rights"]
    ch00_it03 --> ch04_it01
    ch01_it02 --> ch04_it01
    ch04_it02["ch04.it02: The Shared Driveway: Easement or Mere Permission?"]
    ch02_it01 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: The Landlocked Lot: Rights That Arise Without Paper"]
    ch00_it04 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Twenty Years Across the Field: Long Use and Adverse Possession"]
    ch01_it01 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: From Footpath to Delivery Trucks: Scope and End of an Easement"]
    ch02_it03 --> ch04_it05
    ch04_it02 --> ch04_it05
    ch04_it06["ch04.it06: The Buyer Who Never Saw the Path: Records and Notice"]
    ch01_it02 --> ch04_it06
    ch04_it02 --> ch04_it06
    ch05_it01["ch05.it01: Welding Shop Beside a Music School: Nuisance"]
    ch00_it07 --> ch05_it01
    ch04_it01 --> ch05_it01
    ch05_it02["ch05.it02: Paying the Neighbor for Quiet: Bargaining and Transaction Costs"]
    ch00_it07 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Shut the Cement Plant or Make It Pay? Property vs Liability Rules"]
    ch03_it05 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: The Last House in the Road's Path: Holdouts and Eminent Domain"]
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: The Beach Lot You May Not Build On: Regulatory Takings"]
    ch01_it04 --> ch05_it05
    ch04_it01 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch06_it01["ch06.it01: Slip on a Wet Shop Floor: The Building Blocks of Negligence"]
    ch00_it02 --> ch06_it01
    ch00_it04 --> ch06_it01
    ch01_it02 --> ch06_it01
    ch06_it02["ch06.it02: The Unattended Barge: Deriving the Reasonable-Care Test"]
    ch00_it05 --> ch06_it02
    ch00_it06 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: The Reservoir That Flooded a Mine: Strict Liability"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Skier Hits Snow Cannon: Victim Care, Shared Fault, and Waivers"]
    ch03_it06 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Dropped Match, Burned Block: How Far Does Causation Reach?"]
    ch00_it04 --> ch06_it05
    ch06_it01 --> ch06_it05
    ch06_it06["ch06.it06: The Broke Contractor: When Liability Fails to Bite"]
    ch00_it05 --> ch06_it06
    ch01_it01 --> ch06_it06
    ch03_it04 --> ch06_it06
    ch06_it03 --> ch06_it06
    ch07_it01["ch07.it01: A Tannery, a River, and No Lawsuit: Why Regulate"]
    ch05_it02 --> ch07_it01
    ch06_it06 --> ch07_it01
    ch07_it02["ch07.it02: Mandate the Filter, Cap the Smoke, or Label the Box?"]
    ch01_it04 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Two Factories, Unequal Cleanup Costs: Fees and Tradable Caps"]
    ch00_it06 --> ch07_it03
    ch00_it07 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: The Ride-Hailing Rule Fight: Delegation, Comment, and Review"]
    ch00_it03 --> ch07_it04
    ch02_it03 --> ch07_it04
    ch07_it01 --> ch07_it04
    ch07_it05["ch07.it05: Three Industry Teams, Millions of Absent Buyers: Regulatory Capture"]
    ch00_it06 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch08_it01["ch08.it01: Dumping Waste at Night: Deriving the Expected Penalty"]
    ch00_it05 --> ch08_it01
    ch00_it06 --> ch08_it01
    ch01_it01 --> ch08_it01
    ch08_it02["ch08.it02: The Vendor Ban That Emptied the Registry: When Stricter Backfires"]
    ch01_it04 --> ch08_it02
    ch07_it02 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: One Firm Becomes Three: Gaming Thresholds and Metrics"]
    ch01_it03 --> ch08_it03
    ch02_it05 --> ch08_it03
    ch07_it02 --> ch08_it03
    ch08_it04["ch08.it04: Five Inspectors, 2,000 Kitchens: Enforcing on a Budget"]
    ch07_it01 --> ch08_it04
    ch08_it01 --> ch08_it04
    ch08_it05["ch08.it05: Warning, Fine, Shutdown: The Enforcement Ladder"]
    ch08_it02 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Cold Audit I: A New Lease Clause and a New Boundary Fight"]
    ch02_it05 --> ch08_it06
    ch03_it03 --> ch08_it06
    ch03_it04 --> ch08_it06
    ch03_it06 --> ch08_it06
    ch04_it04 --> ch08_it06
    ch04_it05 --> ch08_it06
    ch04_it06 --> ch08_it06
    ch05_it05 --> ch08_it06
    ch08_it01 --> ch08_it06
    ch08_it07["ch08.it07: Cold Audit II: A New Liability Rule and Agency Regulation"]
    ch06_it04 --> ch08_it07
    ch06_it05 --> ch08_it07
    ch06_it06 --> ch08_it07
    ch07_it03 --> ch08_it07
    ch07_it05 --> ch08_it07
    ch08_it03 --> ch08_it07
    ch08_it05 --> ch08_it07
    ch08_it06 --> ch08_it07
```

## Chapter 0: Toolkit: Reading Rules, Counting Risk, Predicting Choices *(Pre-Training)*

Build the shared toolkit: how a rule is assembled and read, who acts on it, and how to reason about chance, choice, and exchange.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | 'No Parking, $50 Fine': The Anatomy of a Rule | `conceptual` | Trigger: the facts that switch a rule on, Duty or permission, Consequence of breaking it | Careful reading of everyday English | Writing 'must not' is enough to stop the behavior | - |
| `ch00.it02` | A Refund 'If Damaged and Unused': AND, OR, UNLESS | `procedural` | All-of versus any-of conditions, Exception (carve-out), Defined term | ch00.it01 | Swapping 'and' for 'or' rarely changes who wins; Exceptions are minor footnotes rather than possible escape routes | - |
| `ch00.it03` | The Loud Party Next Door: Who Writes, Decides, and Enforces | `factual` | Sources of rules: private agreement, statute, agency regulation, court decision, Court or tribunal and its remedies: pay money, or do or stop something, Claimant or enforcer who must act | ch00.it01 | Police or courts automatically detect and punish every broken rule; Legal rules are the same everywhere | - |
| `ch00.it04` | The Last Tenant's Case and Yours: Precedent and Analogy | `procedural` | Material facts, Holding (what the case decided), Analogy versus distinction | ch00.it02, ch00.it03 | Cases that look alike on the surface must come out the same way | - |
| `ch00.it05` | 100 Parcels Shipped, 3 Broken: Risk as Counting | `procedural` | Probability as a frequency, Expected loss (chance × size), built from a 100-case tally, Risk bearer | Arithmetic with whole numbers, decimals, and percentages | The expected loss is what will happen in any one case; A small chance of a huge loss can safely be ignored | - |
| `ch00.it06` | Risk the Ticket or Pay the Garage: Incentives at the Margin | `conceptual` | Incentive, Opportunity cost, Marginal comparison: is one more step worth it? | ch00.it05 | Rules are obeyed automatically, whatever obeying them costs; One more step is worth it whenever total benefit beats total cost | - |
| `ch00.it07` | Selling a Used Bike: Gains From Exchange | `conceptual` | Willingness to pay, Willingness to accept, Surplus (joint gain) | ch00.it06, Everyday experience of buying, renting, borrowing, and living near neighbors | Every trade has a winner and a loser | - |

## Chapter 1: Rules Meet Behavior: The Three-Question Audit

A rule matters through the behavior it produces, so audit every rule for who bears the risk, how it can be sidestepped, and whether it will be enforced.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Same Sign, Two Streets: Law on Paper vs Law in Action | `conceptual` | Law on the books versus law in action, Chance of enforcement, Compliance as a choice | ch00.it01, ch00.it03, ch00.it06 | Law is just the text on paper, whether or not anyone enforces it; Printing a bigger fine is enough to stop violations | `comparison`: Two street segments with the identical no-parking sign: one patrolled, with a warden ticketing and a clear curb; one unpatrolled and lined with parked cars |
| `ch01.it02` | The Borrowed Camera Falls in the River: Who Bears the Loss? | `conceptual` | Risk allocation, Cheapest risk avoider, Best risk bearer (pooling or insuring) | ch00.it02, ch00.it05, ch00.it06 | Whoever physically caused a loss automatically pays for it; Assigning risk only moves money and leaves behavior unchanged | - |
| `ch01.it03` | 'No Vehicles in the Park': Purpose, Gaps, and Loopholes | `mixed` | Rule purpose, Over-inclusion and under-inclusion, Loophole: meets the words, defeats the purpose | ch00.it02, ch00.it04, ch01.it01 | Loopholes come only from careless writing; Obeying the letter guarantees the purpose is served | - |
| `ch01.it04` | 'Speed Limit 40' vs 'Drive Reasonably': Rules and Standards | `conceptual` | Bright-line rule, Open-ended standard, Predictability versus fit | ch01.it02, ch01.it03 | A more precise rule is always a better rule | - |
| `ch01.it05` | The Gym Waiver: Your First Three-Question Audit | `procedural` | Risk question: who pays?, Loophole question: how is it sidestepped?, Enforcement question: what happens in practice? | ch01.it01, ch01.it02, ch01.it03, ch01.it04 | Evaluating a rule means deciding whether it sounds fair | - |

## Chapter 2: Fighting Over Words: Formation and Ambiguity

Contracts are fought at the edges of words, and how a clash between two readings is resolved decides who pays.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | 'Deal, 200 for the Laptop': When Does a Promise Bind? | `conceptual` | Offer and acceptance, Exchange (consideration), Writing requirements for certain deals, such as land | ch00.it02, ch00.it03, ch00.it07 | Only a signed formal document can be a contract; A bare promise of a gift binds like a bargain | - |
| `ch02.it02` | Two Ships Named Peerless: Diagnosing Ambiguity | `procedural` | Word or reference ambiguity, Structural ambiguity (grammar or commas), Vagueness (fuzzy boundary) | ch00.it02, ch02.it01 | Wording that feels clear has only one reading; Ambiguity and vagueness are the same problem | `scene`: A cotton contract naming the ship Peerless beside a harbor holding two different ships of that name, one sailing in October and one in December |
| `ch02.it03` | What Counts as 'Chicken'? Text, Context, and Tie-Breakers | `mixed` | Ordinary meaning, Context evidence: past dealings and trade usage, Reading against the drafter (contra proferentem) | ch00.it04, ch02.it02 | Courts simply look words up in a dictionary; A party's unspoken intention controls the meaning | - |
| `ch02.it04` | 'The Salesman Promised Free Repairs': What the Signed Paper Shuts Out | `conceptual` | Entire-agreement clause, Limits on outside evidence (parol evidence), Exceptions for fraud or unclear terms | ch02.it03 | Everything said before signing is part of the contract; Standard entire-agreement boilerplate excuses even outright fraud | - |
| `ch02.it05` | Stress-Testing a Delivery Clause: Who Will Exploit the Second Reading? | `procedural` | Opportunistic reading, Leverage once the other side is committed, A patch and the new gap it opens | ch01.it05, ch02.it02, ch02.it03, ch02.it04 | Adding more words always closes loopholes | - |

## Chapter 3: Contracts as Risk-Allocation Machines

Contract terms and background rules move risk between people, and each move changes how carefully and loyally they behave.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The Caterer and the Power Cut: Gaps and Default Rules | `conceptual` | Incomplete contract, Default rule: applies unless changed, Mandatory rule: cannot be waived | ch01.it02, ch02.it01, ch02.it03 | If the contract is silent, nobody owes anything; Every legal rule can be contracted around | - |
| `ch03.it02` | Flooded Warehouse, Faulty Pump: Force Majeure and Warranties | `mixed` | Force majeure clause, Warranty: a promise about facts or quality, Disclaimer | ch00.it02, ch03.it01 | Force majeure excuses anything that makes performance harder or costlier | - |
| `ch03.it03` | An Injured Guest Sues the Venue: Indemnities and Liability Caps | `procedural` | Indemnity: one party covers the other's claims, Liability cap, Carve-out from the cap | ch00.it05, ch03.it02 | An indemnity protects you even if the promising party has no money | `metaphor_illustration`: Loss as water poured into one party's bucket: the cap is the rim where overflow spills onto the other side, and a carve-out is a pipe that bypasses the rim |
| `ch03.it04` | The Fully Covered Rental Car: When Protection Changes Behavior | `conceptual` | Moral hazard, Adverse selection, Shared stake (deductible) | ch00.it06, ch01.it02, ch03.it02 | Moving all risk onto the stronger party is always the best design | - |
| `ch03.it05` | The Supplier Gets a Better Offer: Remedies for Breach | `procedural` | Expectation damages, Specific performance (ordered to deliver), Efficient breach | ch00.it07, ch03.it01, Rearranging a single linear equation for one unknown | Breach is punished with far more than the loss it causes; A court will always force a promise to be performed | - |
| `ch03.it06` | The Non-Refundable Deposit: Penalties, Unfair Terms, and Bluff Clauses | `mixed` | Pre-agreed (liquidated) damages, Penalty limits, Unfair or unconscionable terms | ch01.it01, ch02.it04, ch03.it05 | Anything both sides sign is enforceable as written; An unenforceable term has no effect on behavior | - |

## Chapter 4: Property as a Bundle: Access, Easements, and Shared Land

Ownership is a bundle of separable rights that different people can hold over the same land at the same time.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | One House, Four Claimants: Property as a Bundle of Rights | `conceptual` | Right to exclude, Right to use and earn income, Right to transfer | ch00.it03, ch01.it02 | Property is a single indivisible right that lets the owner do anything | `annotated_object`: One parcel with house, rented room, driveway, and buried pipe, each part tagged with the different people who may exclude, use, or transfer it |
| `ch04.it02` | The Shared Driveway: Easement or Mere Permission? | `conceptual` | Easement: limited right over another's land, License: revocable permission, Benefited and burdened land, Running with the land to new owners | ch02.it01, ch04.it01 | Any arrangement between neighbors ends when one of them sells; Holding an easement makes you part-owner of the neighbor's land | `concept_diagram`: Top-down plan of a back lot reaching the road across a front lot, with the crossing strip shaded and benefited and burdened lots marked, repeated after both are sold |
| `ch04.it03` | The Landlocked Lot: Rights That Arise Without Paper | `mixed` | Express versus implied easement, Easement implied from earlier use, Right of way by necessity | ch00.it04, ch04.it02 | Without a written grant there can be no right over someone else's land | - |
| `ch04.it04` | Twenty Years Across the Field: Long Use and Adverse Possession | `mixed` | Long-use (prescriptive) right, Adverse possession, Owner's time limit to object | ch01.it01, ch04.it03 | Paper title stays safe however long the owner ignores others' use | - |
| `ch04.it05` | From Footpath to Delivery Trucks: Scope and End of an Easement | `procedural` | Scope of use, Overburdening, Termination: release, abandonment, merger | ch02.it03, ch04.it02 | Once you have access rights, any use of the path is allowed | - |
| `ch04.it06` | The Buyer Who Never Saw the Path: Records and Notice | `conceptual` | Deeds and public land records, Notice: what a buyer knew or should have seen, Protection for good-faith buyers | ch01.it02, ch04.it02 | A buyer takes the land free of anything the deed does not mention | - |

## Chapter 5: Colliding Uses: Nuisance, Bargaining, and Takings

When land uses or public goals collide, ask who holds the right, how it is protected, and what bargaining cannot fix.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Welding Shop Beside a Music School: Nuisance | `conceptual` | Nuisance: unreasonable interference, Reciprocal harm, Entitlement: who holds the right | ch00.it07, ch04.it01 | One side is always the obvious wrongdoer who must simply stop; Whoever was there first automatically wins | - |
| `ch05.it02` | Paying the Neighbor for Quiet: Bargaining and Transaction Costs | `conceptual` | Bargaining over a right, Transaction costs, Coase insight: the starting right shapes final use mainly when bargaining is costly | ch00.it07, ch05.it01 | The court's ruling fixes the final land use no matter what; If parties can bargain, it matters to no one who gets the right first | `comparison`: Two neighbors settling over a fence, beside one factory facing a whole hillside of households who cannot easily be gathered, brought to agree, or paid |
| `ch05.it03` | Shut the Cement Plant or Make It Pay? Property vs Liability Rules | `conceptual` | Property rule: consent required, backed by a stop order, Liability rule: take and pay a court-set price, Inalienability: sale forbidden | ch03.it05, ch05.it02 | A stop order and a damages award lead to the same outcome | - |
| `ch05.it04` | The Last House in the Road's Path: Holdouts and Eminent Domain | `mixed` | Holdout problem, Compulsory purchase (eminent domain), Compensation versus the owner's own value | ch05.it03 | Paying market value always leaves the owner whole | - |
| `ch05.it05` | The Beach Lot You May Not Build On: Regulatory Takings | `mixed` | Physical occupation versus use restriction, Loss of all economic use, Case-by-case balancing of loss, expectations, and public purpose | ch01.it04, ch04.it01, ch05.it04 | Every rule that lowers property value must be compensated; Government takes property only when it seizes title | - |

## Chapter 6: Accidents: Liability Rules as Prices on Harm

Liability rules put a price on accidents that shapes how carefully and how often people act, but only to the extent they actually pay it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Slip on a Wet Shop Floor: The Building Blocks of Negligence | `conceptual` | Tort: a wrong you can sue over without a contract, Duty and breach of reasonable care, Causation and harm | ch00.it02, ch00.it04, ch01.it02 | Any injury on someone's premises makes the owner liable | - |
| `ch06.it02` | The Unattended Barge: Deriving the Reasonable-Care Test | `procedural` | Burden of precaution (B), Expected harm (P × L), Step-by-step (marginal) comparison | ch00.it05, ch00.it06, ch06.it01 | Reasonable care means removing every risk; Comparing total precaution cost with total harm identifies the right level | `scene`: A crowded harbor where an unattended barge has broken loose toward a tanker, showing the empty watchman's post, the strained mooring, and the cargo at stake |
| `ch06.it03` | The Reservoir That Flooded a Mine: Strict Liability | `conceptual` | Strict liability, Care level versus activity level, Unusually dangerous activities | ch06.it02 | Strict liability always produces more care per act than a well-set negligence rule | - |
| `ch06.it04` | Skier Hits Snow Cannon: Victim Care, Shared Fault, and Waivers | `mixed` | Two-sided precaution, Contributory versus comparative fault, Assumed risk and waivers | ch03.it06, ch06.it03 | Only the injurer's incentives matter; A signed waiver removes all liability | - |
| `ch06.it05` | Dropped Match, Burned Block: How Far Does Causation Reach? | `conceptual` | But-for cause, Foreseeable scope (proximate cause), Intervening act | ch00.it04, ch06.it01 | Anyone whose act was a necessary step pays for every consequence | - |
| `ch06.it06` | The Broke Contractor: When Liability Fails to Bite | `conceptual` | Judgment-proof defendant, Claims never brought, Liability insurance effects | ch00.it05, ch01.it01, ch03.it04, ch06.it03 | A liability rule on the books automatically deters harm; Insurance always makes the insured careless | - |

## Chapter 7: Designing Regulation: Tools, Rulemaking, and Capture

Regulation can act in advance where private law falls short, and its design reflects both the problem and who shapes the drafting.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | A Tannery, a River, and No Lawsuit: Why Regulate | `conceptual` | Externality, Information asymmetry, Diffuse harm no one will sue over | ch05.it02, ch06.it06 | Every harm calls for a new regulation; Lawsuits alone can handle any harm | - |
| `ch07.it02` | Mandate the Filter, Cap the Smoke, or Label the Box? | `conceptual` | Design (technology) mandate, Performance standard, Disclosure rule | ch01.it04, ch07.it01 | Disclosure protects people because they read and understand it | - |
| `ch07.it03` | Two Factories, Unequal Cleanup Costs: Fees and Tradable Caps | `procedural` | Per-unit pollution fee, Tradable permit cap, Cost-effective cutting: cheaper cleaners cut more | ch00.it06, ch00.it07, ch07.it02 | Letting firms trade permits raises total pollution above the cap; Equal cuts by every firm are the cheapest way to hit a target | - |
| `ch07.it04` | The Ride-Hailing Rule Fight: Delegation, Comment, and Review | `mixed` | Delegated authority, Notice and public comment, Court review of agency action | ch00.it03, ch02.it03, ch07.it01 | Agencies may regulate whatever they judge to be good policy; Courts always accept an agency's reading of its own powers | - |
| `ch07.it05` | Three Industry Teams, Millions of Absent Buyers: Regulatory Capture | `conceptual` | Concentrated gains, diffuse costs, Regulatory capture, Dependence on the regulated for information | ch00.it06, ch07.it04 | Capture only means bribery; Public comment works like a majority vote | `scene`: A public hearing where a few industry teams with thick binders fill the front table while a vast public, each losing only a coin, goes about daily life outside |

## Chapter 8: Real Enforcement: Deterrence, Gaming, and Cold Audits

A rule performs only as well as detection, penalties, and resistance to gaming allow, and this is the test applied to unseen cases.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Dumping Waste at Night: Deriving the Expected Penalty | `procedural` | Detection probability (p), Penalty size (F), Deterrence condition: p × F versus gain | ch00.it05, ch00.it06, ch01.it01, Rearranging a single linear equation for one unknown | A large fine on paper deters however rarely violators are caught | - |
| `ch08.it02` | The Vendor Ban That Emptied the Registry: When Stricter Backfires | `conceptual` | Evasion and concealment, Exit to unregulated substitutes, Reluctance to enforce harsh rules | ch01.it04, ch07.it02, ch08.it01 | Stricter rules always raise compliance | `comparison`: The same market district under a modest permit rule, with registered stalls open to inspection, and under a near-ban, with stalls pushed into back alleys |
| `ch08.it03` | One Firm Becomes Three: Gaming Thresholds and Metrics | `mixed` | Threshold gaming (splitting or bunching), Metric gaming (Goodhart's law), Regulatory arbitrage | ch01.it03, ch02.it05, ch07.it02 | Closing one loophole ends the gaming | - |
| `ch08.it04` | Five Inspectors, 2,000 Kitchens: Enforcing on a Budget | `conceptual` | Risk-based targeting, Self-reporting and whistleblowers, Private enforcement | ch07.it01, ch08.it01 | Spreading inspections evenly is always the best use of limited staff | - |
| `ch08.it05` | Warning, Fine, Shutdown: The Enforcement Ladder | `conceptual` | Escalating (responsive) enforcement, Marginal deterrence, Legitimacy and voluntary compliance | ch08.it02, ch08.it04 | The harshest penalty for every violation gives the most deterrence | - |
| `ch08.it06` | Cold Audit I: A New Lease Clause and a New Boundary Fight | `procedural` | Selecting the relevant tools, Changed-fact stress test, Verdict with stated uncertainty | ch02.it05, ch03.it03, ch03.it04, ch03.it06, ch04.it04, ch04.it05, ch04.it06, ch05.it05, ch08.it01 | Legal reasoning means recalling the one right answer rather than defending a conditional prediction | - |
| `ch08.it07` | Cold Audit II: A New Liability Rule and Agency Regulation | `mixed` | Second-round responses, Redesign trade-off | ch06.it04, ch06.it05, ch06.it06, ch07.it03, ch07.it05, ch08.it03, ch08.it05, ch08.it06 | Closing the loophole you found automatically improves the rule; Wording, strictness, and enforcement can be judged separately | - |
