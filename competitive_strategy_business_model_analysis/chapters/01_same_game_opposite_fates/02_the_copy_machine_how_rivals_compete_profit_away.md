## The Copy Machine: How Rivals Compete Profit Away

### Advance Organizer

In the last unit, three pairs of companies played similar games and ended with very different profits (Walmart and Kmart, Airbnb and Homejoy, Tempur Sealy and Casper). Before asking how any firm stays ahead, you need to know **what happens to a firm that has nothing keeping others out**.

This unit gives you that default forecast. Two earlier ideas power it:

- **Why prices get pushed down:** a seller with spare room has a reason to undercut a rival selling the same thing.
- **Is this profit good enough:** compare return on capital (yearly profit ÷ money tied up) with the cost of capital (what that money could be expected to earn elsewhere at similar risk).

> [!question] Entry Prediction  
> One shop in a town sells a new drink. It earns a **70% return on capital**. Its cost of capital is **10%**. Anyone can open an identical shop, and customers think the drinks are the same.
>
> After a few years, where will the first shop's return most likely be?
>
> - A. Near 70%, because it got there first
> - B. Around 35%, because newcomers take about half
> - C. Around 10%
> - D. 0%, because competition removes all profit
>
> Pick one and give one reason before opening the answer.

> [!check]- Answer & Why  
> **C.** As long as a new shop can expect more than 10%, someone has a reason to open one. That reason does not vanish at 35%.
>
> - **A** assumes that arriving first stops others from arriving second.
> - **B** assumes entry stops after one or two copies. Nothing stops it while the return is still attractive.
> - **D** goes too far. Below 10%, owners would do better putting their money elsewhere, so they stop entering and some leave.

---

### Intuition to Formalism

#### Concrete: one shop, then many

Three new terms:

- An **incumbent** is a firm already in the market.
- An **entrant** is a firm coming into it.
- **Imitation** means a rival copies whatever is earning the money: the product, the method, the format.

Each drink shop looks like this (taxes ignored):

| Item | Amount |
| --- | --- |
| Invested capital (fit-out, machines) | $100,000 |
| Cost of capital: 10%, so profit needed per year | $10,000 |
| Fixed cost per year (rent, wages, including the owner's pay) | $50,000 |
| Variable cost per cup | $2 |
| Capacity (the most one shop can make per year) | 20,000 cups |

The town buys more when the drink is cheaper:

| Price per cup | $8 | $7 | $6 | $5 | $4 |
| --- | --- | --- | --- | --- | --- |
| Cups the town buys per year | 20,000 | 40,000 | 60,000 | 80,000 | 100,000 |

#### Worked example: run the rounds

**Round 1: the incumbent alone.** It charges $8 and sells its full 20,000 cups.

$$
(\$8 - \$2) \times 20{,}000 - \$50{,}000 = \$70{,}000
$$

That is a 70% return. *Why it matters:* outsiders can see the queue, and 70% is far above 10%.

**Round 2: one entrant copies the shop.** If both held $8, each would sell 10,000 cups and earn $10,000. But if one charges $7, the town buys 40,000 cups and that shop can fill all its capacity, earning $50,000. *Why the price falls:* cutting pays, so one cuts and the other follows.

**Rounds 3 and 4: more copies.** Each new shop adds 20,000 cups of capacity. To fill it, the price has to drop another dollar.

To keep the simulation simple, we assume the price settles where the town buys exactly what all the shops can make.

| Shops | Price | Contribution per cup | Profit per shop | Return on capital | What happens next |
| --- | --- | --- | --- | --- | --- |
| 1 | $8 | $6 | $70,000 | 70% | Entry |
| 2 | $7 | $5 | $50,000 | 50% | Entry |
| 3 | $6 | $4 | $30,000 | 30% | Entry |
| **4** | **$5** | **$3** | **$10,000** | **10%** | **Rest** |
| 5 | $4 | $2 | −$10,000 | −10% | Someone leaves |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" aria-label="Return on capital falls from 70 percent with one shop to 10 percent with four shops and minus 10 percent with five" font-family="sans-serif" font-size="14">  
<title>Return on capital by number of shops (svg_diagram)</title>  
<rect width="640" height="350" fill="`#ffffff`" />  
<text x="20" y="24" fill="`#111111`" font-weight="bold">Return on capital per shop (svg_diagram)</text>  
<line x1="50" y1="260" x2="620" y2="260" stroke="`#333333`" stroke-width="1.5" />  
<rect x="80" y="50" width="60" height="210" fill="`#4a6fa5`" />  
<rect x="190" y="110" width="60" height="150" fill="`#4a6fa5`" />  
<rect x="300" y="170" width="60" height="90" fill="`#4a6fa5`" />  
<rect x="410" y="230" width="60" height="30" fill="`#2e8b57`" />  
<rect x="520" y="260" width="60" height="30" fill="`#b03a2e`" />  
<line x1="50" y1="230" x2="620" y2="230" stroke="`#d35400`" stroke-width="2" stroke-dasharray="7 5" />  
<text x="618" y="220" fill="`#a04000`" text-anchor="end">cost of capital 10%</text>  
<g fill="`#111111`" text-anchor="middle">  
<text x="110" y="44">70%</text><text x="220" y="104">50%</text><text x="330" y="164">30%</text><text x="440" y="208">10%</text><text x="550" y="308">−10%</text>  
<text x="110" y="328">1 shop</text><text x="220" y="328">2 shops</text><text x="330" y="328">3 shops</text><text x="440" y="328">4 shops</text><text x="550" y="328">5 shops</text>  
</g>  
</svg>

Notice two things. The first shop did nothing worse in round 4 than in round 1, yet its profit fell from $70,000 to $10,000. And if a hopeful fifth shop opens anyway, everyone loses money until one closes and the price climbs back to $5.

This slide in returns is **profit erosion toward the cost of capital**.

#### Faded example: your turn

Phone-repair stalls, all identical and easy to copy:

- Invested capital $40,000, cost of capital 15%
- Fixed cost $24,000 per year, variable cost $5 per repair
- Capacity 3,000 repairs per stall per year

| Price per repair | $25 | $20 | $15 | $10 |
| --- | --- | --- | --- | --- |
| Repairs the town buys | 6,000 | 12,000 | 18,000 | 24,000 |

Today there are 2 stalls charging $25.

**Step 1 (done for you):** current profit is $(\$25-\$5)\times 3{,}000 - \$24{,}000 = \$36{,}000$, a 90% return.

**Step 2 (done for you):** the profit needed is $15\% \times \$40{,}000 = \$6{,}000$.

> [!question] Faded Step  
> **Step 3:** At what price does a stall earn exactly $6,000?  
> **Step 4:** How many stalls will the town end up with?

> [!check]- Answer & Why  
> **Step 3:** Contribution must cover fixed cost plus required profit: $24,000 + $6,000 = $30,000. Over 3,000 repairs that is $10 each. Add the $5 variable cost: **$15**.
>
> **Step 4:** At $15 the town buys 18,000 repairs, so 18,000 ÷ 3,000 = **6 stalls**.
>
> *Why this order:* the resting **price** comes from one stall's costs and required return. The **number of stalls** then comes from how much the town buys at that price.

#### Abstract: the rule

A market open to copying comes to rest where a typical firm earns only its cost of capital:

$$
(P^* - v)\,q - F = r\,K \quad\Longrightarrow\quad P^* = v + \frac{F + rK}{q}
$$

Here $P^*$ is the resting price, $v$ variable cost per unit, $F$ fixed cost per year, $r$ cost of capital, $K$ invested capital, and $q$ units one firm sells per year.

```mermaid
flowchart TD
    A["Return is above cost of capital"] --> K{"Can others copy what earns it?"}
    K -->|"No"| J["Loop stalls: high return can last"]
    K -->|"Yes"| B["Entrants arrive"]
    B --> C["More capacity chases customers"]
    C --> D["Price falls or costs are bid up"]
    D --> E{"Return compared with cost of capital"}
    E -->|"Still above"| B
    E -->|"About equal"| G["Rest: no strong reason to enter or leave"]
    E -->|"Below"| H["Some firms leave"]
    H --> I["Price or volume recovers"]
    I --> E
```

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

Nobody has to plan the erosion or dislike the incumbent. Each entrant only asks, "Can my money earn more here than elsewhere?" While the answer is yes, more money and capacity flow in. Each arrival makes the answer a little less true for the next one.

Price is not the only route. Copies can also:

- **split the volume**, so each firm spreads its fixed cost over fewer units;
- **bid up costs**, such as rent on good corners or customer acquisition cost when many firms buy the same online ads.

#### When the loop runs slowly or stalls

The forecast depends on all of these:

1. Outsiders can **see** that money is being made.
2. They can **copy** what earns it, legally and practically.
3. They can **raise the money** and set up.
4. Customers will **switch** to the copy.

If one fails, high returns can last. Time matters too: if setting up takes five years, or demand grows faster than copies arrive, the incumbent may enjoy a long good stretch. A good stretch is not proof of protection.

#### Misconception: "A profitable market stays profitable for whoever is already in it"

> [!question] Predict  
> There are now 4 drink shops charging $5. The first owner says, "I was here first. I'll go back to $8, and my regulars will stay." Suppose only 5,000 cups a year would stay at $8. What does the owner earn? Is it better than charging $5?

> [!check]- Answer & Why  
> **Refute:** at $8, profit is $(\$8-\$2)\times 5{,}000 - \$50{,}000 = -\$20{,}000$. At $5 with 20,000 cups it is +$10,000. Holding the old price is far worse.
>
> **Repair:** the $70,000 did not belong to the shop. It depended on there being no other shop. Being first gave a head start in time, and the head start ends when copies arrive. The owner can still choose a price, but no choice here brings back 70%.

So when you hear "this market is very profitable," ask next: **"What happens when others notice?"**

---

### Contrasting Cases

| Case | What happened when the idea looked attractive | Reading |
| --- | --- | --- |
| **Daily deals (platform): Groupon** | Hundreds of copycat deal sites appeared. Within about a year of its 2011 stock listing, Groupon's shares had fallen more than 80%. | Being first and well known did not stop erosion. |
| **Home stays (platform): Airbnb** | Copies such as Wimdu appeared. Wimdu closed in 2018, while Airbnb went on to report annual profits from 2022. | Copying a website did not amount to copying the business. |
| **Online mattresses (direct-to-consumer): Casper** | Many similar bed-in-a-box sellers arrived. Casper kept losing money and was taken private in 2022 below its listing price. | Look-alikes competed for the same shoppers. |
| **Mattresses (incumbent): Tempur Sealy** | It stayed profitable through the same wave of online sellers. | Entry into an industry need not erode every firm equally. |

[Inference] Imitation was a major pressure on Groupon and Casper, but not the only cause of their troubles. Why Airbnb and Tempur Sealy held up better is a question for later units.

#### One product, copying switched off and then on

Pfizer's cholesterol drug **Lipitor** had legal protection that kept identical versions off the US market. That is a **non-example** of open imitation: large sales at a high price lasted for years.

US protection ended in late 2011. Other makers could then sell the same medicine, and Pfizer's yearly Lipitor sales fell from over $10 billion in 2010 to about $4 billion in 2012. Across drugs generally, FDA research has found that with six or more generic (copy) makers, generic prices fall about 95% below the brand's price.

#### A look-alike that is not this mechanism

A cinema's profit halves after a nearby factory closes and many families move away. Profit fell, but **no one copied anything**. Demand shrank. To diagnose erosion by imitation, look for copies arriving and taking customers, pushing down price, or raising costs.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why do returns in an easy-to-copy market settle near the cost of capital, instead of staying high or falling to zero?

> [!check]- Answer & Why  
> Above the cost of capital, outsiders gain by entering, which lowers price or volume. Below it, money does better elsewhere, so firms stop entering and some leave, which lets price or volume recover. The pressure from both sides weakens only near the cost of capital. Zero profit would mean the tied-up money earns nothing, which owners will not accept for long.

> [!question] 2. Discrimination  
> For which of these would you forecast erosion by imitation?
>
> - (a) A seller's new phone-case design sells very well on an open online marketplace. Factories can reproduce it in two weeks.
> - (b) The only fuel station on an island earns high returns, and the government issues only one station licence.
> - (c) A ski-rental shop earns less after a winter with little snow.

> [!check]- Answer & Why  
> **(a) only.** The profit is visible, the product is quick to copy, and shoppers can switch with a click.
>
> **(b)** Copying is blocked while the one-licence rule holds. A rule change would alter the forecast.
>
> **(c)** Demand fell because of weather. No rival's copying caused it.

> [!question] 3. Novel transfer  
> A pitch says: "We opened the city's first subscription car wash and earn a huge return. It will continue."
>
> Invested capital $500,000; cost of capital 12\%; fixed cost $180,000 per year; variable cost $3 per wash; capacity 30,000 washes per year; current average price $15, running full. Anyone can build the same wash, and drivers see no difference.
>
> Find the current return and the resting price. How would a rival attack? What would make you change your forecast?

> [!check]- Answer & Why  
> **Current return:** $(15-3)\times 30{,}000 - 180{,}000 = \$180{,}000$, which is 36\% of $500,000.
>
> **Resting price:** required profit is $60,000, so $P^* = 3 + \dfrac{180{,}000 + 60{,}000}{30{,}000} = \$11$. Expect returns to drift toward 12%.
>
> **Attack:** build an identical wash and charge less than $15. Any price above $11 still beats the cost of capital if the new wash runs full.
>
> **What would change the forecast:** evidence that rivals cannot copy something essential, or that drivers would not switch. "We were first" is not such evidence.

> [!question] 4. Spiral link: price pressure and "good enough" profit  
> During the drink-shop price war, the price is $4 and each of 5 shops loses $10,000 a year.
>
> - (a) Why might a shop stay open for now?
> - (b) Later, a shop reports a profit of $8,000 on its $100,000. Is that good enough?

> [!check]- Answer & Why  
> **(a)** Each cup still contributes $2 ($4 − $2) toward fixed costs. If rent and other fixed costs cannot be escaped yet, closing loses the whole $50,000, while staying loses only $10,000. Once those costs can be avoided, for example when the lease ends, leaving makes sense.
>
> **(b)** No. It is a profit, but the return is 8% against a 10% cost of capital. The money could be expected to do better elsewhere.

---

### Retention Anchors

**Primitives**

- **Incumbent / entrant:** already in the market / coming into it.
- **Imitation:** rivals copy what earns the money.
- **Erosion toward the cost of capital:** excess returns shrink as copies arrive.
- **Resting price:** $P^* = v + (F + rK)/q$

**Causal edges**

- Visible return above cost of capital + ability to copy → entry
- Entry → more capacity → lower price, less volume per firm, or higher costs
- Return below cost of capital → exit → partial recovery

**Refuted**

- "A profitable market stays profitable for those already in it." Profit that depends on rivals being absent goes when they arrive.
- "Being first protects you." It buys time, which may be short.
- "Competition drives profit to zero." The usual resting point is a return near the cost of capital, though it can dip below for a while.

**Question to carry forward:** if copying is what drains profit, is running your shop *better* than the others enough to escape it?
