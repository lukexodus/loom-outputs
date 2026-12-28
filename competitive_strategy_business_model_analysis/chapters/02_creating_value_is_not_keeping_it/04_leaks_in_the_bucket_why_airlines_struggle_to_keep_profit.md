## Leaks in the Bucket: Why Airlines Struggle to Keep Profit

### Advance Organizer

**Where this fits.** *Added value* asked what one player can capture. It is the total value created with that player, minus the total created without it. This unit steps back to the whole industry and asks: **who drains the profit pool before any single firm gets its share?**

One earlier idea does much of the work. When buyers see several sellers as much the same, each seller can win customers by charging a bit less, so prices slide.

**The puzzle.** Airlines carry huge numbers of people who value the trip highly. Yet on IATA's forecast (the airline trade body) for 2027, the industry earns a net profit margin of just 1.1%, equivalent to $2.70 per passenger. Its return on invested capital (ROIC) is expected to be 3.3%, against a cost of capital of 8.9%. [airlines.iata.org](https://airlines.iata.org/2026/12/12/airlines-caught-big-squeeze)

By the end you should be able to hear a company pitch, name the biggest leak, and say separately whether this firm has a moat.

> [!question] Entry Prediction  
> In 2024, airline passenger demand (distance flown by paying passengers) grew by more than 10%.
>
> 1. Did airlines as a whole earn their cost of capital that year?
> 2. Which do you think drains a typical airline most: fuel sellers, plane makers, or other airlines?
>
> Write down both guesses.

> [!check]- Answer & Why
>
> 1. **No.** Demand grew 10.6%, yet the sector's return stayed below its cost of capital.
> 2. **Other airlines** are a strong first suspect. [Inference] The published returns do not measure each leak separately. You are about to build a way to estimate it. [mckinsey](https://www.mckinsey.com/industries/travel/our-insights/which-aviation-subsectors-are-flying-high-and-which-face-turbulence)

### Intuition to Formalism

#### Step 1: Concrete (one seat, fictional airline)

Habagat Air flies one route.

- A traveller's **willingness to pay** for the seat is $130.
- The least that fuel sellers, crew, airport and plane owner would accept to provide it (their **willingness to sell**) adds up to $80.
- So each seat creates $130 − $80 = **$50** of value.

How much of that $50 does Habagat keep? Five pressures act on it.

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![Bucket with overflow spouts at three heights for substitutes, entry and rivalry, and two bottom leaks for buyers and suppliers.](Attachments/ch02_it04_v1.webp)
*Spouts cap the water level; holes drain what is left.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

The **spouts** limit the price. The water cannot rise above the lowest open one. The **holes** drain money from whatever is there. The analogy breaks in one way: real pressures affect each other, while spouts and holes do not.

#### Step 2: Representational (worked example)

**The three price ceilings**

| Pressure | What happens on this route | Highest fare that survives |
| --- | --- | --- |
| A different product doing the same job | Above this, people take the ferry or hold a video call | $120 |
| A newcomer who could start | Above this, a new airline rents planes and joins | $108 |
| Airlines already flying | Three airlines discount against each other | **$94** |

**The two drains**

| Pressure | What happens | Cost to Habagat |
| --- | --- | --- |
| Buyers | A large booking site demands a discount | $4 |
| Suppliers | Fuel, airport and crew charge above their minimum | $8 |

**Step A: find the fare.** Only the lowest ceiling counts, so the fare is $94. *Why:* a traveller offered $94 will not pay $108 just because a newcomer would only appear at that price.

**Step B: find what is kept.** Habagat collects $94 − $4 = $90. It pays $80 + $8 = $88. **It keeps $2.**

**Step C: check where the $50 went.** Travellers keep $130 − $90 = $40, suppliers keep $8 and Habagat keeps $2. The total is $50. *Why it matters:* money lost to rivalry does not go to the rivals. It mostly goes to travellers as lower fares.

**Step D: rank the leaks** by removing one pressure at a time and seeing how much profit returns.

| Remove only... | New profit | Gain | Rank |
| --- | --- | --- | --- |
| Rivalry (fare rises to the next ceiling, $108) | $16 | **$14** | 1 |
| Supplier extra | $10 | $8 | 2 |
| Buyer discount | $6 | $4 | 3 |
| Entry threat | $2 | $0 | not binding |
| Substitutes | $2 | $0 | not binding |

A $0 does not mean harmless. If the three airlines merged, the fare would jump only to $108, where the entry threat would stop it. These gains also do not add up to the missing $48, because removing one ceiling exposes the next.

#### Step 3: Faded example (your turn)

> [!question] Food delivery, per order (fictional)  
> A diner would pay up to a $10 fee. The minimum cost to deliver is $4.  
> Fee ceilings: cooking or picking up, $9. A possible new app, $8. Current apps fighting, $5.  
> Big restaurant chains negotiate $0.20 off. Couriers get $0.60 above their minimum.
>
> **(a)** What does the app keep per order, and what is the biggest leak?  
> **(b)** The current apps all merge. What is the biggest leak now?

> [!check]- Answer & Why  
> **(a)** The fee is the lowest ceiling, $5. Kept: ($5 − $0.20) − ($4 + $0.60) = **$0.20**. Removing rivalry lets the fee rise to $8 and returns **$3.00**, far more than couriers ($0.60) or chains ($0.20).
>
> **(b)** The fee rises to $8 and the app keeps $3.20. The **threat of entry** now binds. Removing it lifts the fee to $9 and returns $1.00, still more than couriers or chains. A merger moves the biggest leak; it does not end leaking.

#### Step 4: Abstract (the rule)

$$
\text{Kept} = \big(\min(\text{rivalry, entry, substitute ceilings}) - \text{buyer take}\big) - \big(\text{minimum cost} + \text{supplier extra}\big)
$$

Here "min" means "the smallest of". This is a thinking aid, not an accounting formula. The four ideas behind it:

| Concept | Plain meaning | Strong when... |
| --- | --- | --- |
| **Rivalry intensity** | How hard existing firms fight for the same customers | Offers look alike, costs are mostly fixed, unsold stock expires, firms are slow to leave |
| **Threat of entry** | How easily a newcomer could join if profits look good | Start-up money is small or equipment can be rented, customers will try new names, nothing blocks the way |
| **Threat of substitutes** | A *different kind* of product doing the same job | It is good enough, cheaper or easier, and simple to switch to |
| **Buyer and supplier power** | Ability of those you sell to, or buy from, to take a bigger share | You need them far more than they need you; only a few exist or they are hard to replace |

Another airline is a **rival**. A ferry is a **substitute**. An airline that might start next year is an **entry threat**. Analysts often group these as Michael Porter's "five forces", counting buyers and suppliers separately.

### First-Principles Mechanism & Misconceptions

#### Why airlines leak so much

1. **Seats look alike** to many travellers, who sort by price.
2. **A scheduled flight's costs are mostly fixed.** One more passenger adds little cost, and an empty seat earns nothing after takeoff. So even a very low fare can beat no fare.
3. **Each airline reasons the same way,** so discounts get matched.
4. **The other pressures limit escape.** Planes can be rented, and some trips can become video calls. Fuel is also a heavy bill, with IATA forecasting record fuel costs of USD438 billion for 2027. [centreforaviation](https://centreforaviation.com/news/iata-airline-profits-and-margins-to-contract-further-in-2027-1384251)

**Boundary condition: a big bill is not automatically a big leak.** If a cost rises for every airline, fares can rise too, and travellers pay part of it. Count only what stays lost.

**Second boundary: do not assume a famous supplier is getting rich.** In 2024, airports, airlines and aircraft and engine makers had the largest losses against cost of capital. The biggest profits went to freight forwarders, aircraft lessors and booking-system firms. Judge each link by the terms it can actually get. [mckinsey](https://www.mckinsey.com/industries/travel/our-insights/which-aviation-subsectors-are-flying-high-and-which-face-turbulence)

#### Misconception 1: "A fast-growing industry is automatically profitable"

> [!question] Predict  
> An industry's revenue is set to grow 8.4% in a year. Must its profit margin rise?

> [!check]- Answer & Why  
> **Refute:** No. For 2027, IATA forecasts revenue up 8.4% while net margin falls from 1.8% to 1.1%. Costs are forecast to grow faster than revenue. Some of the revenue growth is fuel cost being passed into fares, so it is not all extra travel.  
> [airlines.iata.org](https://airlines.iata.org/2026/12/12/airlines-caught-big-squeeze)[iata](https://www.iata.org/en/pressroom/2026-releases/12-08-airline-margins-will-be-squeezed-in-2027/)  
> **Repair:** Growth can enlarge the value created. The five pressures and the cost bill decide how much firms **keep**.

#### Misconception 2: "An attractive industry and a moat are the same thing"

> [!question] Predict  
> Airlines as a group fall short of their cost of capital. What share of airlines do you think still beat it in 2024?

> [!check]- Answer & Why  
> **Refute:** 36%, down from 46% in 2023, in McKinsey's sample. A weak industry can hold strong firms.  
> [mckinsey](https://www.mckinsey.com/industries/travel/our-insights/which-aviation-subsectors-are-flying-high-and-which-face-turbulence)  
> **Repair:** Ask two questions. *Industry:* how much do the pressures let a typical firm keep? *Firm:* does this one pass the benefit-and-barrier test? One good year proves neither; look for a persistent gap.

|  | Firm has a moat | Firm has no moat |
| --- | --- | --- |
| **Attractive industry** | Strong position twice over | Earns while conditions stay kind; exposed to imitators |
| **Unattractive industry** | Example: the only holder of scarce landing permits at a crowded airport | Profit pushed toward the cost of capital or below |

```mermaid
flowchart TD
  A["Pitch or industry change"] --> B["Question 1: Industry"]
  B --> C["Find the lowest price ceiling"]
  B --> D["Size buyer and supplier take"]
  C --> E["Rank leaks: remove one at a time"]
  D --> E
  A --> F["Question 2: This firm"]
  F --> G["Added value: what vanishes without it?"]
  G --> H["Benefit and barrier both present?"]
  E --> I["Verdict: where value goes"]
  H --> I
```

#### Three more traps

> [!question] Predict: which of these proves a moat?  
> (a) "We run the fastest, leanest operation."  
> (b) "We were first."  
> (c) "We have network effects": the service gets more useful as more people use it.

> [!check]- Answer & Why  
> **None on its own.**
>
> - **(a)** Being excellent at operations matters, but rivals can copy a faster routine. The gain then passes through to customers. That is operational effectiveness, not strategic difference.
> - **(b)** Arriving first is a date, not a barrier. MySpace led social networking before Facebook overtook it.
> - **(c)** If users can easily run two apps, as many ride-hailing drivers and riders do, a newcomer can borrow the same crowd. Ask what stops people leaving or doubling up.

### Contrasting Cases

#### Winners and squeezed peers

| Pair | Stronger position | Squeezed position | What separates them |
| --- | --- | --- | --- |
| **Established firms** | Coca-Cola selling drink concentrate (flavour syrup) | A typical airline | A long-built brand and bottler network slow down newcomers; a plane seat is easier to swap. Water, tea and coffee still act as substitutes on Coke. |
| **Platforms** (services connecting two groups) | Card networks such as Visa | Food delivery apps, which spent years losing money | A new card needs both shops and cardholders. Diners and couriers can more easily use several apps. |
| **Mattresses:** online direct-to-shopper brand vs. older maker | Tempur Sealy stayed profitable | Casper sold shares at $12 in 2020, then agreed in 2021 to be bought at $6.90 | Many look-alike online brands bid for the same shoppers, raising acquisition cost, and a mattress is bought rarely. |

The causal explanations in the last column are [Inference]: they fit the cases but do not prove a single cause. The mattress pair shows two firms in one industry with very different results.

#### Supplier power and its non-example

|  | App developer and a phone's app store | Bakery and flour |
| --- | --- | --- |
| Size of payment | Commissions have commonly been 15% to 30% on digital sales | Can be a large bill |
| Can you replace the other side? | Hard: the store is a main route to those phone users | Easy: many sellers of a commodity |
| Verdict | **Supplier power** (through a distribution channel) | **Not supplier power**, even though the bill is large |

Rules and court decisions on app stores have been changing, so check current terms before relying on those rates.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism  
> In the Habagat example, why did removing the entry threat return $0, although entry still matters?

> [!check]- Answer & Why  
> Rivalry's $94 ceiling sat below entry's $108, so entry was not binding. It becomes binding if rivalry weakens, for instance after a merger. A backstop can drain nothing today and still limit tomorrow.

> [!question] 2. Discrimination  
> Classify each: (a) video-call software improves; (b) investors can easily rent planes and launch an airline; (c) pilots win a large raise; (d) a company buying 40% of a route's seats demands lower fares; (e) an existing airline halves its fare.

> [!check]- Answer & Why  
> (a) Substitute: a different product doing the job. (b) Entry: a possible newcomer. (c) Supplier power: labour takes more. (d) Buyer power: the airline needs that customer. (e) Rivalry: a current competitor acting.

> [!question] 3. Unseen pitch  
> "PawBox is the first pet-treat subscription box here, in a market growing 30% a year. We buy from many small treat makers. Winning a customer costs $40, each pays us a $6 monthly contribution, and 9% cancel each month. Anyone can launch a box with a few thousand dollars, and supermarkets sell similar treats."
>
> Rank the biggest leak, judge the moat, and name a counter-move that could break the model.

> [!check]- Answer & Why  
> **Today's numbers:** average lifetime is about 1 ÷ 0.09 = 11.1 months. Lifetime value is about $6 × 11.1 = $67, above the $40 acquisition cost. The model can work now.
>
> **Biggest leak:** threat of entry is the best first call, turning into rivalry as copies arrive. Supermarket treats are a serious substitute and a close second to investigate. Supplier power looks weak. No price ceilings are given, so this ranking is a judgement, not a measurement.
>
> **Moat:** none shown. "First" and "growing market" supply no barrier.
>
> **Counter-move:** a supermarket offers a similar box to shoppers it already reaches. If PawBox's acquisition cost rose above $67 at the same contribution and churn, each new customer would lose money.

> [!question] 4. Link back  
> Three identical airlines fly a route, and any two have enough seats for all travellers. What is one airline's added value? What could change it?

> [!check]- Answer & Why  
> Close to **zero**: if it vanished, the others would carry its passengers at the same value and cost. It is an interchangeable player, so its capture ceiling is close to zero. It needs something that would be lost without it, such as the only permits for a much more convenient airport, *and* a barrier stopping rivals from getting the same. Copyable improvements get competed away.

### Retention Anchors

**Primitives**

- **Rivalry intensity:** how hard current firms fight.
- **Threat of entry:** how easily newcomers could join.
- **Threat of substitutes:** other kinds of product doing the job.
- **Buyer and supplier power:** who can demand a bigger share.

**Causal edges**

- Look-alike offers + fixed costs + expiring seats → discounting → profit passes to travellers.
- Lowest price ceiling → sets the price → removing it exposes the next.
- Buyer take and supplier extra → less kept by the firm.
- Added value + benefit-and-barrier → firm's moat, judged separately from the industry.

**Refuted misconceptions**

- Growth does not guarantee profit.
- A good industry is not a moat, and a bad industry can hold strong firms.
- Operational excellence is not by itself strategy.
- Being first is not by itself durable.
- Network effects are not automatically defensible.

**Sources:**

- [IATA: Airline Margins Will Be Squeezed in 2027](https://www.iata.org/en/pressroom/2026-releases/12-08-airline-margins-will-be-squeezed-in-2027/)
- [IATA Airlines magazine: Airlines caught in the big squeeze](https://airlines.iata.org/2026/12/12/airlines-caught-big-squeeze)
- [CAPA: IATA airline profits and margins to contract further in 2027](https://centreforaviation.com/news/iata-airline-profits-and-margins-to-contract-further-in-2027-1384251)
- [McKinsey: Which aviation subsectors are flying high, and which face turbulence?](https://www.mckinsey.com/industries/travel/our-insights/which-aviation-subsectors-are-flying-high-and-which-face-turbulence)
