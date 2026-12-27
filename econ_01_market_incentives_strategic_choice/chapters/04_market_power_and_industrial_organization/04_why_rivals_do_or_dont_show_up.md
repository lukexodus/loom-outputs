## Why Rivals Do or Don't Show Up

### Advance Organizer

A firm with **market power** (some ability to hold price above marginal cost) is earning a large profit. **Does that profit last?** The answer depends on whether another firm can profitably join.

- **From ch04.it02:** a single seller picks the quantity where marginal revenue equals marginal cost, then charges the highest price buyers will pay for that quantity.
- **From ch02.it06:** supply responds more over time, because capacity can be built and new producers can arrive.

Terms used throughout:

- **Incumbent:** a firm already in the market.
- **Entrant:** a firm considering joining.
- **Profit:** revenue minus *all* costs, including the owner's opportunity cost. Zero profit therefore means the owner does exactly as well as in the next-best option, not that the owner earns nothing.

> [!question] Entry Prediction  
> A town has one water company, with pipes under every street. It earns a very large profit. No law stops a second company from laying its own pipes.
>
> Will a second company show up? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **Probably not.** The newcomer must pay for a whole second set of pipes, then share the same homes, likely at a lower price than the incumbent charges today. What matters is the profit available *after* entry, not the profit visible before it. A legal right to enter does not make entry pay.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One stall and its average cost

A milk tea stall pays **$1,200 per month** for rent, equipment, and the owner's forgone wage, whether it sells one cup or a thousand. This is a **fixed cost**. Each cup also uses $2 of ingredients, its marginal cost. One counter can make at most 1,200 cups per month.

**Average cost** is total cost divided by the number of units. With fixed cost $F$, constant marginal cost $c$, and quantity $Q$:

$$
AC = \frac{F + cQ}{Q} = \frac{F}{Q} + c
$$

| Cups per month | Fixed cost per cup | Marginal cost | Average cost |
| --- | --- | --- | --- |
| 100 | $12 | $2 | **$14** |
| 300 | $4 | $2 | **$6** |
| 600 | $2 | $2 | **$4** |
| 1,200 | $1 | $2 | **$3** |

Average cost falls because the same $1,200 is spread over more cups. A firm makes a profit only if price exceeds **average** cost, not merely marginal cost.

#### Step 2: Worked example of entry eroding profit

Town demand is $Q = 3000 - 300P$ cups per month. A lone stall charges $6 and sells 1,200 cups. Assume that as identical stalls arrive, price moves as shown and customers split evenly. These later prices are given, not derived.

$$
\text{Profit per stall} = (P - 2)\times q - 1200
$$

Here $q$ is one stall's sales.

| Stalls | Price | Cups per stall $q$ | Average cost | Profit per stall |
| --- | --- | --- | --- | --- |
| 1 | $6.00 | 1,200 | $3.00 | **$3,600** |
| 2 | $5.00 | 750 | $3.60 | **$1,050** |
| 3 | $4.00 | 600 | $4.00 | **$0** |
| 4 | $3.60 | 480 | $4.50 | **−$432** |

1. **One stall earns $3,600.** This signals that customers value the tea well above the cost of providing it.
2. **A second stall enters.** It expects $1,050, better than its next-best option. Price falls and the first stall loses customers.
3. **A third enters or is indifferent.** It expects to cover every cost exactly. Assume it enters.
4. **A fourth stays out.** It would lose $432.

This is **entry and profit erosion**: newcomers lower the price and shrink each firm's sales, squeezing profit from both sides until another entry no longer pays.

#### Faded example

> [!question] Complete the reasoning  
> Demand, prices, and sales per stall are unchanged, but fixed cost is now **$2,400**. One stall earns $(6-2)\times1200 - 2400 = \$2{,}400$.
>
> 1. What would each stall earn with two stalls?
> 2. How many stalls will there be?
> 3. No law protects the first stall. Why can its profit persist?

> [!check]- Answer & Why
>
> 1. $(5-2)\times750 - 2400 = -\$150$.
> 2. **One.** The second firm can see it would lose money.
> 3. The market is too small to cover two fixed costs at the price that two stalls would bring. The incumbent's $2,400 profit survives because the *next* firm's profit is negative, even though the current firm's is high.

#### Step 3: When one network is cheapest

A town has 10,000 homes. Assume every home buys water service at the prices considered. A water network requires a one-time outlay equivalent to **$200,000 per month**, and serving each home costs another $5. One network has room for every home.

| Arrangement | Fixed cost | Serving cost | Total cost | Average cost per home |
| --- | --- | --- | --- | --- |
| One network | $200,000 | $50,000 | $250,000 | **$25** |
| Two networks | $400,000 | $50,000 | $450,000 | **$45** |

The same homes are served, but $200,000 more is spent each month.

<!-- tapestry-visual:start id=ch04.it04.v1 -->
![Cutaway street with two parallel water mains under one row of houses. Each house connects to only one main, while the other runs past unused at that doorstep.](Attachments/ch04_it04_v1.jpg)
*Two networks, one set of homes: each firm builds past every door but serves only half.*
<!-- tapestry-visual:end id=ch04.it04.v1 -->

In the picture, **Firm A water main** and **Firm B water main** each pass the **same households**. Wherever one **passes a home and serves nothing**, part of the **fixed cost paid twice** is doing no work.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Average cost falls as one water network serves more homes (svg_diagram)</title>  
<line x1="70" y1="300" x2="610" y2="300" stroke="currentColor" />  
<line x1="70" y1="300" x2="70" y2="28" stroke="currentColor" />  
<text x="20" y="18" fill="currentColor">Dollars per home per month</text>  
<text x="340" y="346" text-anchor="middle" fill="currentColor">Homes served by one network</text>  
<line x1="70" y1="287.7" x2="600" y2="287.7" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="600" y="281" text-anchor="end" fill="currentColor">marginal cost = 5</text>  
<polyline fill="none" stroke="`#2a78d6`" stroke-width="3" points="158.3,42.3 180.4,91.4 202.5,124.1 246.7,165 290.8,189.5 335,205.9 423.3,226.4 511.7,238.6 600,246.8" />  
<text x="190" y="72" fill="currentColor">average cost</text>  
<line x1="290.8" y1="189.5" x2="290.8" y2="300" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="511.7" y1="238.6" x2="511.7" y2="300" stroke="currentColor" stroke-dasharray="3 3" />  
<circle cx="290.8" cy="189.5" r="5" fill="`#2a78d6`" />  
<circle cx="511.7" cy="238.6" r="5" fill="`#2a78d6`" />  
<text x="300" y="180" fill="currentColor">Each of two networks: 45</text>  
<text x="505" y="265" text-anchor="end" fill="currentColor">One network: 25</text>  
<text x="290.8" y="318" text-anchor="middle" fill="currentColor">5,000</text>  
<text x="511.7" y="318" text-anchor="middle" fill="currentColor">10,000</text>  
<text x="62" y="194" text-anchor="end" fill="currentColor">45</text>  
<text x="62" y="243" text-anchor="end" fill="currentColor">25</text>  
<text x="62" y="292" text-anchor="end" fill="currentColor">5</text>  
<line x1="70" y1="189.5" x2="290.8" y2="189.5" stroke="currentColor" stroke-opacity="0.3" />  
<line x1="70" y1="238.6" x2="511.7" y2="238.6" stroke="currentColor" stroke-opacity="0.3" />  
</svg>

A **natural monopoly** is a market in which one firm can supply the whole quantity demanded at lower total cost than two or more firms. Here that happens because average cost keeps falling all the way to the size of the market.

The milk tea market is different: at $4 buyers want 1,800 cups, more than one counter's 1,200. A second counter is needed.

#### Abstract rule

A **barrier to entry** is anything that keeps a would-be entrant out while incumbents are profitable. It may be:

- **Scale:** fixed cost is so large relative to the market that another firm could not cover it.
- **Legal:** a licence cap, an exclusive franchise, or a patent (a temporary legal right to exclude others from an invention).
- **Control of an essential input:** for example, the only usable water spring belongs to the incumbent.

An entrant joins only if entry is possible **and** it expects

$$
(P_{\text{after}} - c)\times q_{\text{after}} > F
$$

At exact equality it is indifferent.

```mermaid
flowchart TD
    A["Incumbent earns profit"] --> B{"Entry legal and<br/>essential inputs available?"}
    B -- "No" --> P["Profit can persist:<br/>legal or input barrier"]
    B -- "Yes" --> C{"Would the next firm cover all costs<br/>at post-entry price and sales?"}
    C -- "No" --> S["Entry stops:<br/>remaining profit can persist"]
    C -- "Yes" --> D["Firm enters"]
    D --> E["Price falls and/or<br/>sales per firm shrink"]
    E --> F["Profit per firm erodes"]
    F --> C
```

### First-Principles Mechanism & Misconceptions

#### Why the entrant looks forward

Before entering, the entrant's fixed cost is **avoidable**: staying out saves all of it. After the pipes are laid, that cost is **sunk**. A firm then keeps serving as long as price covers the $5 it can still avoid per home, even if it never recovers the pipes. Two installed networks may therefore cut prices far below the $45 average cost. An entrant that foresees this stays out.

#### Misconception 1: "Rivals always appear where profits are high"

> [!question] Predict  
> The lone water company charges $60 and earns $(60-5)\times10{,}000 - 200{,}000 = \$350{,}000$ per month. A rival expects that entry would push price to $35 and split the homes equally. Does it enter?

> [!check]- Answer & Why  
> **No.** It would earn $(35-5)\times5{,}000 - 200{,}000 = -\$50{,}000$.
>
> **Refutation:** today's $350,000 is not on offer to the rival.
>
> **Repair:** high current profit creates *interest* in entry. Positive expected post-entry profit, plus permission and access to inputs, creates entry.

**Boundary:** if price would somehow stay at $60 after entry, the rival would earn $75,000 and enter. Natural monopoly describes costs; it does not guarantee that no one will ever duplicate the network.

#### Misconception 2: "More firms always means lower cost and price"

> [!question] Predict  
> The council invites a second water company in to reduce bills. Both build. Can this arrangement lower the cost of supplying water? Can both stay in business charging $30?

> [!check]- Answer & Why  
> **No to both.** Total cost rises from $250,000 to $450,000. At $30, each earns $(30-5)\times5{,}000 - 200{,}000 = -\$75{,}000$. To replace their pipes and stay in business, both eventually need at least $45 per home.
>
> **Refutation:** another firm can add more cost than competition removes.
>
> **Repair:** assess price and cost separately. Rivalry can cut price, temporarily or lastingly. It can still raise average cost by repeating fixed costs. A lone seller charging $60 has a higher price than two firms surviving at $45, despite its lower cost.

The stalls show the same split. Moving from two to three cuts price from $5 to $4. Yet two counters could make those 1,800 cups for $6,000, while three spend $7,200.

#### What can change the answer

| Change | Likely effect on entry |
| --- | --- |
| Demand grows | More sales per entrant may cover another fixed cost |
| Cheaper equipment lowers $F$ | Smaller sales can support a firm |
| Licence cap is removed | Entry can begin if it also pays |
| Entry takes time | Profit may be high now but erode later |
| Next firm would lose money | Incumbents may keep positive profit; it need not fall exactly to zero |

### Contrasting Cases

| Case | What you observe | What protects profit? | Prediction |
| --- | --- | --- | --- |
| **Milk tea, $F=\$1{,}200$** | Small setup cost relative to demand | No lasting barrier at one or two stalls | Entry erodes profit |
| **Town water network** | One network can serve all homes; duplication is costly | Scale | Profit can persist |
| **City allows only 20 food carts** | Others could cover operating costs but cannot get permits | Law | Profit can persist |
| **Non-example: $500,000-per-month bottling plant** | One plant makes at most 1 million bottles; market wants 10 million | Large $F$ alone does not show a barrier or natural monopoly | Several plants may fit, depending on price and marginal cost |

For the capped carts, suppose permits can be resold. Buyers will bid for the right to collect future profit, raising the permit's price. A late buyer may earn little after counting that purchase. The gain goes to whoever held the permit when its value rose, while the cap still keeps the number of carts at 20.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain the chain from incumbent profit to profit erosion. Then state why an entrant cannot decide using the incumbent's current profit.

> [!check]- Answer & Why  
> Profit attracts a firm **if** entry is possible and expected to pay. Entry lowers price and/or divides sales, reducing profit per firm. Fewer sales also raise average cost when there is a fixed cost. The entrant must use post-entry price and sales because its own arrival changes both.

> [!question] 2. Discrimination  
> Identify what protects profit, if anything:
>
> - (a) A drug is covered by a valid patent and has no close substitute.
> - (b) A remote village can just support one costly internet cable.
> - (c) A new dessert shop earns a lot in its first month. Others can copy it cheaply but need two months to open.

> [!check]- Answer & Why
>
> - (a) **Legal barrier.** The patent blocks copying of the protected invention. Its strength depends on the lack of close substitutes.
> - (b) **Scale barrier.** A second cable would repeat a fixed cost that the village cannot cover.
> - (c) **Only a time lag.** High profit today is not evidence of a lasting barrier.

> [!question] 3. Novel transfer  
> A town cinema has $F=\$9{,}000$ per month, marginal cost of $2 per ticket, and capacity of 4,000 tickets. Alone, it charges $8 and sells 2,000. With two cinemas, price would be $6 and each would sell 1,250.
>
> - (a) Does a second cinema enter?
> - (b) The population doubles, so each of two cinemas would sell 2,500 at $6. Does it now enter?
> - (c) Return to the original population. The council uses taxes to pay half of the **entrant's** fixed cost. Diagnose entry, the incumbent's response, and the gains and losses.

> [!check]- Answer & Why  
> **(a) No.** The entrant earns $(6-2)\times1250 - 9000 = -\$4{,}000$. The incumbent keeps $(8-2)\times2000 - 9000 = \$3{,}000$.
>
> **(b) Yes.** It earns $(6-2)\times2500 - 9000 = \$1{,}000$. A larger market weakens the scale barrier.
>
> **(c) Entry now pays privately:** $5000 - 4500 = \$500$.
>
> - Moviegoers gain $4,500: $2 on each of 2,000 existing tickets, plus a triangle of $\frac12\times500\times2=\$500$ from new buyers.
> - Taxpayers pay $4,500.
> - The incumbent goes from earning $3,000 to losing $4,000. If its fixed cost is already sunk, it stays open for now because $6 exceeds $2. When that cost must be paid again, it may exit.
> - The entrant gains $500.
> - Combined change: $4500 - 4500 - 7000 + 500 = -\$6{,}500$ per month while both operate.
>
> Lower prices are a real benefit, but here the duplicated fixed cost outweighs the value added by more tickets. The competition may also be temporary.

> [!question] 4. Spiral link: time and supply  
> Demand for bicycle repair jumps. Compare the next week with the next two years. What changes if the city freezes the number of repair licences?

> [!check]- Answer & Why  
> In a week, shops and mechanics are nearly fixed, so supply responds little and price or waiting times rise sharply. Over two years, shops can expand and entrants can open, making supply more responsive and eroding profit. A licence freeze blocks new firms. Existing shops may still expand if allowed, but the entry part of the long-run response is gone, so prices and profit are likely to remain higher.

### Retention Anchors

**Primitives**

- **Average cost:** $AC = F/Q + c$ when marginal cost is constant.
- **Entry and profit erosion:** newcomers lower price and/or divide sales until another entry does not pay.
- **Barrier to entry:** law, scale, or input control keeps rivals out despite incumbent profit.
- **Natural monopoly:** one firm serves the market's quantity at lower total cost than several.

**Causal edges**

- Higher output → fixed cost spread more widely → lower average cost.
- Profit + profitable entry → more firms → lower price and/or sales per firm → less profit.
- Large fixed cost relative to demand → entry would lose money → profit can persist.
- Market growth or lower fixed cost → more room for entrants.

**Refuted misconceptions**

- "High profit guarantees rivals." Check **post-entry** profit and barriers.
- "More firms always lowers cost and price." Check **price** and **duplicated cost** separately.

**Diagnostic question:** *Can the next firm legally enter, obtain what it needs, and cover all its costs after its arrival changes the market?*
