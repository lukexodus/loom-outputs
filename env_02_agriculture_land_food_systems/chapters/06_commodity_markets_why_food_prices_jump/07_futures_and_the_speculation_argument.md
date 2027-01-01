## Futures and the speculation argument

### Advance Organizer

In **Plant now, sell months later**, a farmer had to commit seed, fertilizer and land before knowing what the crop would sell for. This unit covers a tool that lets the farmer fix that price early, and the argument that the same tool lets outsiders push up the price of food.

You will be able to do two things:

1. Trace who carries the risk of a price change, before and after a contract.
2. Say what evidence would show that trading in contracts moved the price of real food.

One term first: the **cash price** is today's price for real grain handed over now.

> [!question] Entry Prediction  
> A trader who owns no farm, mill or warehouse signs contracts to buy a million tonnes of wheat six months from now.
>
> Does this, by itself, remove any wheat from today's market? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** The contracts are promises about a later date, and no grain changes hands today. Traders like this usually cancel out their position with an opposite trade before delivery, settling the difference in money.
>
> That does **not** prove the trade has no effect. It could matter if it changes what people who *do* hold grain decide to do. Finding that link is the core of this unit.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one farmer, two possible harvests

At planting, a farmer expects to harvest 100 tonnes of wheat. A contract for harvest-month delivery is trading at $200 per tonne. The numbers are made up and rounded.

A **futures contract** is a standard agreement, traded on an organized market called an exchange, to buy or sell a set amount of a good at a price fixed now, for delivery in a named later month.

The farmer **sells** futures for 100 tonnes at $200. At harvest, she sells her real wheat locally at the cash price, and settles the contract in money:

- If the price has fallen below $200, the other side pays her the gap.
- If the price has risen above $200, she pays the other side the gap.

Assume for now that the local cash price matches the exchange price at delivery. In reality they differ somewhat.

#### Worked example

**Step 1: sell the real wheat.** This is what she would get with no contract.

**Step 2: settle the contract.** The gap is (200 − harvest price), because she promised to sell at 200.

**Step 3: add the two.** Her risk is set by both together, never by the contract alone.

|  | Price falls to $150 | Price rises to $260 |
| --- | --- | --- |
| Wheat sale, 100 t | $15,000 | $26,000 |
| Contract gain or loss | +$5,000 | −$6,000 |
| **Farmer's total** | **$20,000** | **$20,000** |
| Other side's gain or loss | −$5,000 | +$6,000 |

Her total is the same in both worlds because every dollar the wheat sale loses, the contract gains, and the reverse. The price risk has not vanished. It now sits with whoever took the other side.

#### Representational: where the money goes

```mermaid
flowchart LR
    B["Local grain buyer"] -->|"pays harvest cash price for 100 t"| F["Farmer"]
    T["Trader on other side"] -->|"price below 200: pays the gap"| F
    F -->|"price above 200: pays the gap"| T
```

Two names for what the two sides may be doing:

- **Hedging** is taking a contract that gains when your existing business loses. The farmer is hedging.
- **Speculation** is taking on a price risk you did not already have, hoping to profit from it. A trader with no wheat to grow or use is speculating.

The other side need not be a speculator. A flour mill, which fears a price *rise*, could take it, and then both sides are hedging. Speculators help when farmers wanting to sell and mills wanting to buy do not show up in matching amounts at the same moment.

#### Your turn: a faded example

> [!question] The flour mill  
> A mill will need 200 tonnes of wheat at harvest. It **buys** futures for 200 tonnes at $200. The harvest price turns out to be $240.
>
> 1. What does the mill pay for the real wheat?
> 2. What does the contract gain or lose?
> 3. What is the net cost, and why does it come out that way?

> [!check]- Answer & Why
>
> 1. 200 × $240 = **$48,000**.
> 2. The mill may buy at $200 something now worth $240, so it **gains** 200 × $40 = **$8,000**.
> 3. $48,000 − $8,000 = **$40,000**, which is 200 × $200.
>
> The mill's business loses when wheat gets dearer, so it took the contract that gains when wheat gets dearer. That is the mirror image of the farmer.

#### Abstract: the invariant

Let $Q$ be tonnes harvested, $H$ tonnes covered by futures, $F$ the price fixed in the contract and $P$ the harvest price.

$$
\text{Farmer's money} = Q \times P + H \times (F - P)
$$

When $H = Q$, the $P$ terms cancel and the result is $Q \times F$.

The other side receives $H \times (P - F)$. The two contract results always add to zero (ignoring trading fees). **The contract moves price risk. It grows no wheat and destroys none.**

### First-Principles Mechanism & Misconceptions

#### Boundary: a hedge fixes a price, not an income

> [!question] Predict before reading on  
> The same farmer sold 100 tonnes of futures at $200. Drought cuts her harvest to 60 tonnes and the price rises to $260. Is she protected?

> [!check]- Answer & Why  
> **Not fully.** Wheat sale: 60 × $260 = $15,600. Contract: 100 × ($200 − $260) = −$6,000. Total: **$9,600**. With no contract she would have had $15,600.
>
> She promised 100 tonnes' worth of price movement but grew only 60. The extra 40 tonnes became an accidental speculation.

Other limits: she gives up the benefit of a price rise, she may have to pay contract losses *before* her crop is sold, and many small farmers have no practical access to futures.

#### Can paper trades move the price of real food?

For people buying bread, what matters is the cash price. Here is the main route from contracts to that price.

```mermaid
flowchart TD
    S["Heavy speculative buying of futures"] --> FP["Futures price rises"]
    N["News: drought, export ban, biofuel demand"] --> FP
    FP --> K["Storing grain to sell later looks more profitable"]
    K --> H["Holders keep grain off today's market"]
    H --> C["Cash price rises"]
    H --> I["Stocks end up higher than otherwise"]
    N --> C
```

The logic uses your mass balance. Before the next harvest, supply is fixed. If speculation holds the cash price higher than it would have been, people use somewhat less, so **stocks must be higher than they would have been**.

Two cautions about testing this:

- "Higher than otherwise" is not "higher than last year". A drought can drain stocks while speculation makes them drain a little more slowly.
- Demand barely responds to price, so a small amount held back can move the price a lot. That small amount may be hard to detect, especially when private stocks are poorly measured.

#### What evidence would show it?

No single item is enough.

| Test | Supports a speculation effect | Weakens it |
| --- | --- | --- |
| **Timing** | Speculative buying rises *before* prices, without matching news | It follows prices, or came long before the spike |
| **Physical trace** | Grain is held back; stocks exceed the expected level | No sign of extra holding |
| **Comparison** | Heavily traded crops jump more than similar, lightly traded ones | Goods without futures jump just as much |
| **Competing explanations** | A gap remains after harvest, policy, energy and biofuel effects | Those causes account for the rise |

#### Misconception: "Speculators alone cause food price spikes"

**Predict.** If this were true, goods with no futures market should stay fairly calm.

**Refute.** A study of commodities in general reports an argument against blaming speculation: goods without futures markets have been about as volatile as goods with actively traded ones. Also, a spike needs no outside trader: a poor harvest, low stocks, buyers who cannot cut back and supply fixed until next harvest are enough to produce one. [rba](https://www.rba.gov.au/publications/confs/2009/frankel-rose.html)

**Repair.** Say instead: "Speculation is one *possible* amplifier. Its size has to be measured against the other causes." The opposite claim, that speculation can never matter, is not established either.

#### Where the real argument stands

The best-known version of the charge concerns **index funds**, which are investment funds that buy futures in many commodities and keep holding them. The claim, associated with investor Michael Masters, is that their heavy buying created large bubbles in food and energy prices. [staff.ncl.ac.uk](https://www.staff.ncl.ac.uk/david.harvey/ACE2006/Principles/Irwin2012.pdf)

- **Against:** In Chicago wheat, index holdings grew nearly fourfold from 2004 to 2006, ahead of the 2007–08 price surge. Economists Irwin and Sanders conclude that the statistical evidence does not fit the bubble argument. [farmdocdaily.illinois.edu](https://farmdocdaily.illinois.edu/2011/06/is-speculation-driving-commodi-1.html)
- **For:** Some studies do find effects. One reports evidence that financial investment has affected how wheat prices move. [rosa.uniroma1.it](https://rosa.uniroma1.it/rosa04/psl_quarterly_review/article/view/9936)
- **Overall:** A 2014 review by Sanders and Irwin, who are on the sceptical side, noted that some studies find a positive price impact but most do not. [farmdoc.illinois.edu](https://farmdoc.illinois.edu/assets/meetings/nccc134/conf_2014/pdf/Sanders_Irwin_NCCC-134_2014.pdf)

So a fair verdict is that index funds are poorly supported as the *main* cause, while a smaller or occasional effect remains disputed.

### Contrasting Cases

| Case | Already exposed to the price? | What they do | Label | Grain held off market now? |
| --- | --- | --- | --- | --- |
| Farmer sells futures for her expected crop | Yes, loses if price falls | Offsets the risk | Hedging | No |
| Fund with no grain business buys wheat futures | No | Takes on risk | Speculation | Not directly |
| Merchant fills a warehouse, waiting for a higher price | Not before buying | Takes on risk with real grain | Speculation | **Yes, directly** |
| *Non-example:* farmer sells wheat at today's cash price | Risk ends at the sale | Ordinary sale | Neither; no futures contract | No |

The label depends on what the trade does to your risk, not on your job title. A farmer who sells futures for more than she grows is speculating with the extra.

#### Two episodes side by side

**Rice, 2007–08.** The sharp jump is widely attributed mainly to export restrictions by major suppliers, including India and Vietnam, and a rush by importers to buy. Shelves and markets felt short without a matching collapse in world harvest. Food grown and food reaching buyers are different quantities.

**Wheat, 2022.** After Russia invaded Ukraine, one study estimated that wheat futures rose 30 percent above the expected path, compared with 10 percent for corn. By late July, grain futures were back at pre-war levels. [Inference] The larger wheat jump fits a supply threat, since the two countries mattered more to world wheat exports than to corn exports. It does not rule out some added effect from traders. [ub.uni-muenchen.de](https://mpra.ub.uni-muenchen.de/118248/1/Carter%20%26%20Steinbach%20%282023%29.%20Grain%20Futures%20and%20Russia-Ukraine%20War.pdf)

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> From memory: how does a futures contract move price risk away from a farmer, and through what chain could speculation raise the cash price of food?

> [!check]- Answer & Why  
> **Risk transfer:** the farmer sells futures. If the price falls, the contract gain offsets her lower wheat sale. If it rises, the contract loss offsets her higher sale. The other side now carries the ups and downs.
>
> **Price chain:** speculative buying raises the futures price, storing looks more profitable, holders keep grain back, and the cash price rises. The trace is stocks higher than they would otherwise have been.
>
> If your chain jumped from "traders buy contracts" to "bread costs more", it skipped the physical link.

> [!question] 2. Discrimination  
> Hedging, speculation or neither?
>
> a. A chicken farm that must buy maize next spring buys maize futures.  
> b. A wheat farmer who grows no maize buys maize futures.  
> c. A family buys one extra bag of rice for dinner guests tonight.

> [!check]- Answer & Why  
> a. **Hedging.** The farm is hurt by dearer maize, and the contract gains if maize gets dearer.  
> b. **Speculation.** Being a farmer does not matter; he had no maize price risk to offset.  
> c. **Neither.** It is a purchase for use, with no futures contract and no bet on a later price.

> [!question] 3. Transfer to a new crisis  
> Cooking oil rises 60% in a year. A minister says, "Speculators did this." You learn:
>
> - Drought cut the harvest of a major exporter.
> - Another exporter then restricted shipments.
> - Stocks fell.
> - Speculative futures buying increased *after* prices had started climbing.
>
> Give a graded verdict and name one piece of missing evidence.

> [!check]- Answer & Why  
> **Verdict:** "Speculators did this" is **not supported** as the main explanation. The drought and export restriction are strong competing causes, and the buying followed the first price rise.
>
> It is **not disproved** that speculation added something. Later buying could have amplified a rise already under way. Falling stocks do not settle it, because the question is whether they fell *less than they otherwise would have*.
>
> **Useful missing evidence:** an estimate of stocks expected without the extra buying; direct signs of grain being held back; or a comparison with a similar oil that had little futures trading but faced similar conditions.

> [!question] 4. Spiral link: Plant now, sell months later  
> At planting, the futures price for harvest delivery is unusually high. Many farmers plant more and sell futures to lock that price. The harvest is large and the cash price drops. Who is protected, who loses, and did hedging prevent the extra planting?

> [!check]- Answer & Why  
> Farmers whose harvest matches the amount they hedged are **protected**: contract gains offset cheaper wheat. Whoever **bought** those futures loses on the contracts.
>
> Hedging did **not** prevent the extra planting. A high price that can be locked in may encourage it. Farmers who did not hedge, including those planting on the same high expectations, take the fall in price directly.

### Retention Anchors

**Primitives**

- **Futures contract:** price fixed now, for a standard amount, in a later month.
- **Hedging:** a contract that offsets a risk you already have.
- **Speculation:** taking on a price risk in hope of profit.

**Causal links**

- Farmer sells futures → the other side carries the price risk.
- Harvest smaller than the hedge → the uncovered part of the contract becomes a bet.
- Higher futures price → more reason to store → less grain today → higher cash price.

**Evidence to ask for:** timing, physical holding, a fair comparison and competing explanations.

**Refuted:** "Speculators alone cause food price spikes." Spikes can arise from harvest, stock and trade-policy causes. Any added effect from speculation has to be shown and sized.
