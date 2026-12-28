## Same Cola, Different Fortunes: Concentrate Makers and Bottlers

### Advance Organizer

In Chapter 1 you asked whether a profit gap persists and whether a moat explains it. Chapter 2 asks a second question: when several businesses work together to sell something, **who gets to keep the money?**

Two refreshers:

- **Benefit-and-barrier test:** a moat needs a benefit (customers will pay more, or your costs are lower) and a barrier that stops others from copying it.
- **Chains and business models:** a product passes through a chain of businesses, and each has its own customers and its own way of earning.

The two players here are:

- A **concentrate maker**, which owns the brand and recipe and sells a flavour base called *concentrate*.
- A **bottler**, which buys concentrate, adds water and sweetener, packages the drink, and delivers it to shops in an agreed area, its *territory*.

Neither can sell a bottle of Coke without the other. The problem this unit solves is that a company pitch may say "we are essential to this industry," and being essential does not mean being well paid.

> [!question] Entry Prediction  
> A large Coca-Cola bottler runs factories, delivery trucks and vending machines. The Coca-Cola Company mainly supplies it with concentrate and brands.
>
> 1. Which one keeps more profit from each $100 of sales?
> 2. What single fact about their relationship would you check to explain it?
>
> Write both answers down before reading on.

> [!check]- Answer & Why  
> The concentrate side keeps much more per $100 of sales. The fact to check is **how hard it would be for each side to replace the other**. If you wrote "who does more work," keep that prediction in mind, because the evidence below tests it.

### Intuition to Formalism

#### Concrete: who does the heavy lifting?

Coca-Cola Consolidated is the largest US Coca-Cola bottler. At the start of 2026, it owned and ran about 4,600 vehicles and 432,000 drink dispensing and vending machines, and it employed about 17,000 people at the end of 2025. [sec](https://www.sec.gov/Archives/edgar/data/317540/000162828026009057/coke-20251231.htm)

The table below uses **operating profit**, meaning profit from running the business before interest and taxes. All figures are for 2025.

| Business | Operating profit per $100 of sales |
| --- | --- |
| The Coca-Cola Company's four regional divisions (mostly concentrate) | about $35 |
| Coca-Cola Consolidated (independent bottler) | about $13 |
| Bottlers that The Coca-Cola Company itself owns | about $7 |

Where these come from:

- **Regional divisions:** I added their reported operating income and divided by their reported revenues ($15,152 million ÷ $43,071 million). [sec](https://www.sec.gov/Archives/edgar/data/21344/000162828026010047/ko-20251231.htm)[companiesmarketcap](https://companiesmarketcap.com/coca-cola/sec-reports-10k/0001628280-26-010047/)
- **Independent bottler:** operating income of $950.7 million on net sales of $7.23 billion. [publicnow](https://www.publicnow.com/view/A9D22810E2C38A487C41FA7E154FF3359F3677D8?1771451361=)
- **Company-owned bottlers:** the filing reports a 7.4% operating margin for its bottling division. [sec](https://www.sec.gov/Archives/edgar/data/21344/000162828026010047/ko-20251231.htm)

Read the gap with care. The regional divisions also sell some finished drinks, so they are not pure concentrate businesses. The company also says it sometimes takes over bottlers in underperforming markets, which may pull the $7 figure down. The direction of the gap is clear, but its exact size depends on which businesses you compare. [sec](https://www.sec.gov/Archives/edgar/data/21344/000162828026010047/ko-20251231.htm)

#### Representational: the relationship

```mermaid
flowchart LR
    M["Concentrate maker<br/>owns brand and recipe"] -->|"concentrate, priced by the maker"| B["Bottler<br/>owns plants, trucks, machines"]
    B -->|"finished drinks"| R["Shops and restaurants"]
    R --> S["Shoppers"]
    S -. "want the brand by name" .-> M
    B -. "blocked without consent" .-x X["Other drink makers"]
```

Now ask what each side could do without the other.

| Question | Bottler (Coca-Cola Consolidated) | The Coca-Cola Company |
| --- | --- | --- |
| How much rides on this partner? | About 85% of its bottle and can volume sold to retailers is Coca-Cola's products | One bottler supplied 10% of company revenue in 2025 |
| Can it bring in a substitute? | No other beverages without Coca-Cola's consent, apart from certain permitted brands | Brand stays with the company even if a territory changes hands `[Inference]` |
| Who influences the price? | The filing reports no limits on concentrate prices beyond the agreements it describes | Has broad freedom to set the price under most agreements, though market conditions limit it in practice |
| Who can leave or sell freely? | A buyer of its Coca-Cola business needs the company's prior approval | Grants the territory rights in the first place [sec](https://www.sec.gov/Archives/edgar/data/317540/000162828026009057/coke-20251231.htm)[sec](https://www.sec.gov/Archives/edgar/data/21344/000162828026010047/ko-20251231.htm) |

The bottler is not helpless. US bottler agreements run for 10 years and are renewable, in most cases by the bottler, and they come with territory rights. The company cannot casually drop a bottler. The lopsidedness is that losing Coca-Cola would take away most of the bottler's business, while losing one bottler would leave Coca-Cola's brand intact. [sec](https://www.sec.gov/Archives/edgar/data/21344/000162828026010047/ko-20251231.htm)

#### Worked example: from margin to return

The numbers here are **hypothetical** and chosen to be easy to follow. They describe one batch of drinks over one year.

|  | Concentrate maker | Bottler |
| --- | --- | --- |
| Sales | $200 | $1,000 (to shops) |
| Operating costs | $130 | $920 (includes the $200 of concentrate) |
| Operating profit | $70 | $80 |
| Invested capital | $100 | $800 |

**Step 1, profit margin** (profit ÷ sales). This shows how much of each sales dollar is kept.

$$
\text{Maker: } \frac{70}{200}=35\% \qquad \text{Bottler: } \frac{80}{1000}=8\%
$$

**Step 2, total profit of the two stages.** This shows how much there is to divide.

$$
70+80=150
$$

The bottler keeps $80 of the $150, which is *more dollars* than the maker keeps.

**Step 3, return on capital** (profit ÷ invested capital). This shows what each dollar tied up in the business earns, which dollars of profit alone cannot show.

$$
\text{Maker: } \frac{70}{100}=70\% \qquad \text{Bottler: } \frac{80}{800}=10\%
$$

**Step 4, compare with the cost of capital.** Suppose investors require 8%. The bottler clears it by 2 percentage points and the maker by 62.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 320" width="100%" role="img" aria-label="Two rectangles. Width is invested capital and height is return on capital. The maker is narrow and tall. The bottler is wide and short, barely above the cost of capital.">  
<title>Return versus capital tied up (svg_diagram)</title>  
<text x="330" y="20" text-anchor="middle" font-size="14" fill="currentColor">Similar profit, very different returns (svg_diagram)</text>  
<line x1="60" y1="260" x2="640" y2="260" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="260" x2="60" y2="35" stroke="currentColor" stroke-width="1.5" />  
<rect x="60" y="50" width="60" height="210" fill="`#d9534f`" fill-opacity="0.55" stroke="`#d9534f`" />  
<rect x="140" y="230" width="480" height="30" fill="`#4a90d9`" fill-opacity="0.55" stroke="`#4a90d9`" />  
<line x1="60" y1="236" x2="640" y2="236" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="130" y="62" font-size="13" fill="currentColor">Maker: 70% on USD 100</text>  
<text x="130" y="80" font-size="13" fill="currentColor">area = USD 70 profit</text>  
<text x="380" y="200" text-anchor="middle" font-size="13" fill="currentColor">Bottler: 10% on USD 800</text>  
<text x="380" y="218" text-anchor="middle" font-size="13" fill="currentColor">area = USD 80 profit</text>  
<text x="630" y="180" text-anchor="end" font-size="12" fill="currentColor">Dashed line: cost of capital, 8%</text>  
<text x="350" y="290" text-anchor="middle" font-size="13" fill="currentColor">Width: invested capital</text>  
<text x="30" y="150" text-anchor="middle" font-size="13" fill="currentColor" transform="rotate(-90 30 150)">Height: return on capital</text>  
</svg>

#### Abstract: three ideas and one rule

- **Profit pool:** all the profit earned across the stages of a value chain. In the example, the two stages shown hold $150. A full pool would also count shops and ingredient sellers.
- **Value capture:** the part of that money a particular business keeps as its own profit. The bottler captures $80.
- **Structural bargaining position:** the strength of a business's hand that comes from how the relationship is set up, especially what each side would lose by replacing the other. It does not depend on who talks more cleverly.

> **Rule:** when two partners need each other, the split tends to favour the one that is **harder to replace**. Judge the result by return on capital, not by dollars of profit or amount of work.

### First-Principles Mechanism & Misconceptions

#### Why replaceability moves money

Every deal has a walk-away point, which is what you are left with if you say no. Suppose the maker asks a higher price for concentrate.

1. The bottler compares paying it with leaving. Leaving means plants and trucks without their main product, so it pays.
2. The maker compares holding firm with finding someone else for the territory. That is disruptive, but the brand and the shoppers' demand for it remain.
3. The side with the worse walk-away point gives up more.

The price can also rise automatically. Coca-Cola uses *incidence-based pricing* in most markets, meaning the concentrate price is affected by the bottler's own prices, sales channels and package mix. When what the bottler sells changes, what it pays can change with it. [sec](https://www.sec.gov/Archives/edgar/data/21344/000162828026010047/ko-20251231.htm)

#### Where the rule stops

- **The squeeze has a floor.** A bottler that expects less than its cost of capital will stop investing. The company itself warns that bottlers' finances may materially limit its ability to raise prices. [sec](https://www.sec.gov/Archives/edgar/data/21344/000162828026010047/ko-20251231.htm)
- **Positions vary.** A bottler earning $13 per $100 is doing far better than one earning $7. Weaker position does not mean no profit.
- **The bottler has counter-moves.** It can grow larger so that replacing it is harder `[Inference]`, or widen its permitted brands. Coca-Cola Consolidated's other suppliers' brands, such as Monster and Dr Pepper, were about 15% of its retail bottle and can volume. [sec](https://www.sec.gov/Archives/edgar/data/317540/000162828026009057/coke-20251231.htm)
- **The maker's position depends on shoppers.** If people stopped caring which cola they got, the brand would be far easier to replace and the barrier would weaken `[Inference]`.

> [!question] Misconception check 1: "The one doing the most work earns the most"  
> **Predict:** a bottler buys 1,000 more trucks and hires more drivers. Does this make it harder for the concentrate maker to replace?

> [!check]- Answer & Why  
> **Refute:** not by itself. Trucks and drivers add work and invested capital. If another operator could buy the same trucks and do the same job, the maker's alternatives have not changed. More capital with little extra profit also *lowers* return on capital.
>
> **Repair:** ask "what can this business do that its partner cannot easily get elsewhere?" instead of "how much does it do?" Equipment protects a business only if it creates a barrier.

> [!question] Misconception check 2 (faded example): "Run the business better and the problem goes away"  
> Start with the hypothetical table. The bottler improves its delivery routes and saves $20 a year. The maker then raises the total concentrate charge from $200 to $220. Nothing else changes.
>
> Fill in: (a) bottler return on capital after the saving, before the price rise; (b) bottler return after the price rise; (c) profit of the two stages at the end; (d) who captured the saving.

> [!check]- Answer & Why  
> (a) $(80+20)/800 = 12.5\%$
>
> (b) $80/800 = 10\%$
>
> (c) Maker $90 plus bottler $80 gives $170.
>
> (d) The maker did. The bottler's skill made the pool $20 bigger, and position decided who kept it. This is **operational effectiveness** (doing the same job better) without a change in **strategic difference** or position. A real contract may not allow such a clean transfer, so the bottler might keep some or all of the saving for a while `[Inference]`.

> [!question] Misconception check 3: "We were there first, so we are safe"  
> Coca-Cola Consolidated and its predecessors have been in the drinks business since 1902. Should more than a century of experience give it the stronger hand against Coca-Cola? [sec](https://www.sec.gov/Archives/edgar/data/317540/000162828026009057/coke-20251231.htm)

> [!check]- Answer & Why  
> Age alone does not. Its current agreements still restrict which beverages it may handle and who may buy its Coca-Cola business. Arriving early helps only if it leaves behind something that others cannot easily get, such as protected rights or a name customers insist on. The bottler's territory rights are a real protection, but they sit inside an agreement with the brand owner.

### Contrasting Cases

The same replacement question works outside drinks, including on **platforms**, which are apps or sites that connect two groups of users.

| Case | Partners | Who is easy to replace? | What follows |
| --- | --- | --- | --- |
| Cola | Brand owner and bottler | The bottler, more than the brand owner | Lopsided returns |
| Homejoy, a home-cleaning app | App, and cleaner with household | The app, once the two had met | Users went around it |
| Short holiday stays (Airbnb) | App, and host with guest | The app is harder to bypass when guests keep meeting new hosts `[Inference]` | App stays useful |
| **Non-example:** ordinary flour | A mill and a bakery, each with many alternatives (hypothetical) | Both, about equally | Replaceability gives no reason for a lopsided split |

Homejoy shut down in 2015. Its clients and cleaners swapped contact details and booked directly, cutting out the app's share. That was one problem among several, which also included high costs of winning customers and poor retention of customers and workers. [oii.ox.ac.uk](https://www.oii.ox.ac.uk/?p=14787)[d3.harvard.edu](https://d3.harvard.edu/platform-digit/submission/homejoy-a-silicon-valley-darlings-path-to-the-grave/index.html)

This also tests the claim that a **network effect** (each new user makes the service more useful to others) automatically protects an app. A large crowd helps people find each other. If they no longer need the app after meeting, the crowd does not stop them from leaving. Platforms can be very good for one-off transactions but much less useful for repeated ones. [oii.ox.ac.uk](https://www.oii.ox.ac.uk/?p=14787)

The flour case matters because not every partnership has a strong side. If a gap in returns appears there, look for another cause.

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why two partners selling the same drink can earn very different returns. Use "replace" and "return on capital."

> [!check]- Answer & Why  
> The bottler would lose much more by replacing the brand owner than the brand owner would lose by replacing the bottler. That lets the brand owner capture more, for example through the concentrate price. The bottler also ties up more capital, so even a similar number of profit dollars gives it a much lower return on capital.

> [!question] 2. Discrimination  
> Which fact best shows a *cause* of the bottler's weaker position?
>
> A. It runs thousands of vehicles.  
> B. Its profit margin is lower.  
> C. It cannot bring in other drinks freely without consent.  
> D. It has been operating for a very long time.

> [!check]- Answer & Why  
> **C.** It limits what the bottler can do if the deal turns bad. A measures work and equipment. B is the *result* you are trying to explain, so using it as the cause is circular. D is history, which says nothing by itself about who can replace whom.

> [!question] 3. Novel transfer (hypothetical)  
> An online candle brand pitches investors: "Our factory depends on us, because we are 60% of its orders." Forty factories could make the same candle, and switching takes three weeks.
>
> (a) Who has the stronger position? (b) What one new fact could reverse your answer? (c) Does (a) alone prove the brand has a moat?

> [!check]- Answer & Why  
> (a) The brand. It has many alternatives and a short switch, while the factory would lose most of its orders.
>
> (b) For example, the factory owns a protected process that is the reason shoppers buy the candle. Then the brand could not get the same product elsewhere. Another reversing fact would be that shoppers happily buy any similar candle and the factory can easily sell under its own name.
>
> (c) No. A strong hand against a supplier is not a moat against other candle brands. You still need a benefit to customers and a barrier that stops competitors from copying it.

> [!question] 4. Spiral link  
> A bottler becomes the best-run in its industry. (a) In chain terms, who does it buy from and sell to? (b) Which Chapter 1 idea describes being better run, and why might it not produce a lasting profit gap?

> [!check]- Answer & Why  
> (a) It buys concentrate from the brand owner and sells packaged drinks to shops and restaurants. Shoppers are one step further along.
>
> (b) **Operational effectiveness.** Other bottlers can often imitate better routines, so competition can pass the gains on to customers. A partner with a stronger position may also capture some of them, as in misconception check 2. For a lasting gap, look for something that resists imitation and protects the bottler's share of the money.

### Retention Anchors

**Primitives**

- Profit pool: the profit across the stages of a chain.
- Value capture: what one business keeps from it.
- Structural bargaining position: the strength that comes from who can replace whom, and at what cost.

**Causal edges**

- Harder to replace → better walk-away point → tends to capture more.
- More invested capital with similar profit → lower return on capital.
- A better-run weak partner → possibly a bigger pool, with no guarantee it keeps the gain.

**Refuted misconceptions**

- Most work or equipment does not mean most profit or the highest return.
- Operating well is valuable, but it is not the same as a strong position.
- Being early does not by itself make you hard to replace.
- A network effect does not help much if users can leave the app once they have met.

**One question to carry forward:** *If these two split up tomorrow, who would struggle more to fill the gap?*
