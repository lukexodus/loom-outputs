## Repeat Rivals and Tacit Collusion

### Advance Organizer

**Where this fits.** In *The Prisoner's Dilemma in Markets*, two sellers each gained by undercutting, and both ended up worse off. In *Gas Stations Across the Road*, a station could take the other's customers with a penny cut, pushing price down toward cost.

Yet many rivals charge well above cost for years. This unit explains one reason: **tonight's price cut can be answered tomorrow**.

| New term | Plain meaning |
| --- | --- |
| **Repeated game** | The same players face the same choice again and again, and remember what happened before |
| **Punishment strategy** | A rule for responding: "I cooperate while you do; if you cheat, I hit back" |
| **Conditions that break collusion** | Features of a market that make cheating pay despite the punishment |
| **Tacit collusion** | Rivals hold prices high with no agreement and no communication ("tacit" means unspoken) |

**One refresher.** From *Moving First*: a threat changes behaviour only if carrying it out will make sense when the time comes, or if the threatener has tied their own hands.

### Entry Prediction

> [!question] Entry Prediction  
> Stations A and B face each other. Fuel costs each $3.00 a gallon, and both charge $3.50. Drivers buy wherever it is cheaper. The owners have never spoken.
>
> 1. Both expect to be neighbours for years. Where will the price be next month?
> 2. Both know the road closes for good after Friday. Where will it be on Friday?

> [!check]- Answer & Why
>
> 1. It **can stay at $3.50**. A penny cut wins one good day, but it can trigger a price war that costs far more later.
> 2. Expect **about $3.00**. After Friday there is no "later", so nothing can punish a cut.
>
> The fuel, costs and drivers are the same in both cases. What differs is whether a future exists.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one tempting night

Together the stations sell 1,000 gallons a day. At equal prices they split sales evenly. At $3.50, each earns $500 \times 0.50 = 250$ dollars a day.

Tonight A considers charging $3.49. A would sell all 1,000 gallons and earn $1000 \times 0.49 = 490$ dollars.

B sees the sign the next morning. Suppose B's rule is: "If A ever undercuts me, I charge $3.00, my cost, from then on." A must match or sell nothing, so both earn zero.

#### Representational: two money streams

| A's choice (B starts at 3.50) | Day 1 profit | Each later day |
| --- | --- | --- |
| Keep 3.50 | 250 | 250 |
| Cut to 3.49 | 490 | 0 |
| Effect of cutting | **+240, once** | **−250, again and again** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" aria-label="Daily profit when keeping the high price versus undercutting (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Keep versus undercut over six days (svg_diagram)</title>  
<rect width="640" height="310" fill="`#ffffff`" />  
<text x="20" y="22" font-size="15" fill="`#111111`">Daily profit in dollars: keep vs undercut (svg_diagram)</text>  
<rect x="20" y="34" width="14" height="14" fill="`#2563eb`" />  
<text x="40" y="46" font-size="13" fill="`#111111`">Keep 3.50</text>  
<rect x="130" y="34" width="14" height="14" fill="`#ea580c`" />  
<text x="150" y="46" font-size="13" fill="`#111111`">Undercut on day 1, then price war</text>  
<line x1="30" y1="250" x2="620" y2="250" stroke="`#111111`" />  
<g fill="`#2563eb`"><rect x="56" y="168" width="30" height="82" /><rect x="156" y="168" width="30" height="82" /><rect x="256" y="168" width="30" height="82" /><rect x="356" y="168" width="30" height="82" /><rect x="456" y="168" width="30" height="82" /><rect x="556" y="168" width="30" height="82" /></g>  
<rect x="90" y="90" width="30" height="160" fill="`#ea580c`" />  
<g font-size="12" fill="`#111111`" text-anchor="middle"><text x="71" y="162">250</text><text x="171" y="162">250</text><text x="271" y="162">250</text><text x="371" y="162">250</text><text x="471" y="162">250</text><text x="571" y="162">250</text><text x="105" y="84">490</text><text x="205" y="244">0</text><text x="305" y="244">0</text><text x="405" y="244">0</text><text x="505" y="244">0</text><text x="605" y="244">0</text><text x="88" y="268">Day 1</text><text x="188" y="268">Day 2</text><text x="288" y="268">Day 3</text><text x="388" y="268">Day 4</text><text x="488" y="268">Day 5</text><text x="588" y="268">Day 6</text></g>  
<text x="130" y="96" font-size="13" fill="`#111111`">Gain of 240, once</text>  
<line x1="156" y1="128" x2="620" y2="128" stroke="`#111111`" stroke-dasharray="5 4" />  
<text x="388" y="120" font-size="13" fill="`#111111`" text-anchor="middle">Loss of 250 on every later day</text>  
<text x="320" y="295" font-size="13" fill="`#111111`" text-anchor="middle">Each later day happens only if the rivalry is still going</text>  
</svg>

#### How much is "later" worth?

The rivalry might end: a station sells up, or the road is rerouted. Let $p$ be the chance that, after any given day, there is another one.

Let $S$ be the **expected number of future days**, a chance-weighted average. There is a chance $p$ of reaching tomorrow. If you reach it, you count that day, plus another $S$ expected days beyond it:

$$
S = p(1+S) \quad\Rightarrow\quad S = \frac{p}{1-p}
$$

With $p = 0.9$, you expect 9 more days. With $p = 0.5$, you expect 1.

#### Abstract: the invariant rule

Call the one-time gain from cheating $G$ and the loss on each punished day $L$. When cheating is noticed after one day, **high prices can hold if**

$$
L \times \frac{p}{1-p} \;\ge\; G
$$

In words: expected future loss is at least as large as today's gain.

#### Worked example

| Step | Long-lived rivalry, $p=0.9$ | Shaky rivalry, $p=0.3$ | Why this step |
| --- | --- | --- | --- |
| 1. Gain $G$ | $490-250=240$ | 240 | This is the temptation |
| 2. Loss per day $L$ | $250-0=250$ | 250 | This is what the war takes away |
| 3. Future days $S$ | $0.9/0.1=9$ | $0.3/0.7\approx0.43$ | Losses count only on days that happen |
| 4. Future loss $L\times S$ | 2,250 | about 107 | Size of the punishment |
| 5. Compare with $G$ | $2250>240$: **keep** | $107<240$: **cut** | The unilateral deviation test, across time |

The tipping point is where $250 \times S = 240$, so $S = 0.96$ and $p \approx 0.49$.

This ignores that money later is usually worth less to people than money now. That impatience weakens the punishment, much as a lower $p$ would.

#### Faded example: a shorter war

> [!question] Your turn  
> B's rule changes: "If you undercut, I charge 3.00 for **three days**, then go back to 3.50."  
> The expected number of punished days is now $p + p^2 + p^3$.  
> Does A keep the high price when $p = 0.6$? When $p = 0.5$?

> [!check]- Answer & Why
>
> - $p=0.6$: expected days $=0.6+0.36+0.216=1.176$. Loss $=250\times1.176=294>240$, so **keep**.
> - $p=0.5$: expected days $=0.5+0.25+0.125=0.875$. Loss $\approx219<240$, so **cut**.
>
> At $p=0.5$, a permanent war would have deterred A (loss $=250>240$), but a three-day war does not. A shorter punishment is more forgiving, and therefore needs a more durable rivalry to work. Only the three war days are compared, because afterwards both paths earn the same.

### First-Principles Mechanism & Misconceptions

#### The punishment rule as a machine

```mermaid
stateDiagram-v2
    state "Charge 3.50 and watch the rival" as Hold
    state "Charge 3.00 in a price war" as War
    [*] --> Hold
    Hold --> Hold: rival matched
    Hold --> War: rival undercut
    War --> War: permanent rule
    War --> Hold: three-day rule, after day 3
```

**Why the threat is believable.** During the war, suppose your rival charges 3.00. If you charge more, you sell nothing. If you charge less, you lose money on each gallon. So charging 3.00 is a best response, and carrying out the threat does not require acting against your own interest.

**Why no conversation is needed.** Each station only has to watch prices and expect the other to react. A familiar price, such as a round number or last year's level, can act as a focal point.

**What the rule does not promise.** A repeated game has many possible equilibria. Charging 3.00 forever is still one of them. Passing the test means high prices **can** hold, not that they **must**.

#### Misconception 1: "Matching high prices prove a secret agreement"

> [!question] Predict  
> Both stations raise their price from 3.50 to 3.65 on the same morning. Have they been talking?

> [!check]- Answer & Why  
> **Refute:** You cannot tell from this. Several causes produce matching prices:
>
| Cause | Communication needed? |
| --- | --- |
| Both wholesale costs rose by 0.15 | No |
| Competition has pushed both to cost | No |
| One moved first and the other followed (tacit collusion) | No signal beyond public prices |
| A secret cartel | Yes |
>
> **Repair:** Matching is a clue to investigate. To separate the causes, ask what happened to costs, how price compares with cost, and whether there is evidence of contact. In US antitrust law, for example, matching prices alone are generally not enough to prove an illegal agreement.

#### Misconception 2: "A cartel agreement enforces itself once made"

A **cartel** is a group of sellers who explicitly agree to limit competition.

> [!question] Predict  
> The two owners shake hands on 3.50. The chance of another day is only 0.3. What happens tonight?

> [!check]- Answer & Why  
> **Refute:** Each still gains 240 by cheating and expects to lose only about 107. The handshake changed neither number. Nor can a cheated owner ask a court to enforce an illegal price deal.
>
> **Repair:** An agreement may help rivals **choose** a price. What **keeps** them there is that cheating does not pay, because detection and punishment are strong enough.

### Contrasting Cases

#### Same test, different markets

| Case | Repeats? | Cheating seen? | Forecast |
| --- | --- | --- | --- |
| Two stations with public signs, no end in sight | Yes | By next day | High price can hold |
| Two builders bidding once for one huge bridge | No | Too late to answer | Bid aggressively |
| Two suppliers giving private, secret discounts | Yes | Slowly | Collusion is fragile |
| Two shops with automatic price-matching guarantees | Yes | Customers report it | Cutting wins little, so high price is easier to hold |
| **Non-example:** thousands of wheat farmers charging one price | Yes | No single farm matters | Competition sets the matching price |

A price-matching guarantee sounds generous to buyers. Yet it can act as an instant, automatic punishment.

#### Conditions that break collusion

| Condition | What it changes | Effect |
| --- | --- | --- |
| Rivalry likely to end | $p$ falls | Less future to lose |
| Known last day | No punishment on that day | Unravels backward |
| Slow detection | More days of cheating profit | Cheating pays longer |
| More firms | $G$ rises and $L$ falls | Harder to sustain |
| One unusually large order | $G$ jumps today | Temptation spikes |
| Weak punishment, such as a rival with no spare capacity | $L$ falls | Threat loses force |
| Very different costs | Rivals prefer different prices | Harder to settle on one |

**Known last day.** On Friday, cut, since nothing follows. On Thursday, Friday is already going to be a war, so there is nothing left to protect: cut. Backward induction repeats this to the first day. An **uncertain** end is different, because there may always be a tomorrow.

**More firms.** With $n$ stations, each earns $500/n$ at the high price, while a cheater still grabs 490 for a day.

| Firms | Gain from cheating | Loss per later day | Minimum $p$ |
| --- | --- | --- | --- |
| 2 | 240 | 250 | about 0.49 |
| 5 | 390 | 100 | about 0.80 |
| 10 | 440 | 50 | about 0.90 |

**Slow detection.** If cheating goes unseen for two days, the cheater collects 240 today and again tomorrow (if tomorrow happens). Punishment starts only on the third day. The tipping point rises from about 0.49 to about 0.70. At $p=0.7$, both sides of the comparison are about 408.

#### Second-order effects

- **Buyers pay more.** If drivers also buy less at 3.50, some worthwhile trades disappear, creating deadweight loss.
- **Transparency cuts both ways.** Public prices help buyers compare, but also help rivals catch cheating. When Denmark's competition authority began publishing ready-mixed concrete prices in the 1990s, prices rose sharply. Economists studying the case argued that easier tacit coordination was the likely reason.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking up, explain how two sellers who never speak can both keep prices high. Why is the threat believable?

> [!check]- Answer & Why  
> Each compares a one-time gain from undercutting with expected losses from the rival's reaction. If the losses are at least as large, neither gains by cutting alone. The threat of pricing at cost is believable because, when the rival prices at cost, no other price earns you more.
>
> A complete answer needs **repetition, detection, punishment and a comparison**. "They both like high prices" is not enough, since each would also like to grab all the customers.

> [!question] 2. Discrimination  
> Which case best fits tacit collusion?  
> (a) Many egg sellers at one market charge the same price, close to cost.  
> (b) Two stations raise prices 10 cents the week wholesale cost rises 10 cents.  
> (c) Two ferry firms keep fares far above cost for years. When one cuts, the other matches the next day. No contact has been found.

> [!check]- Answer & Why  
> **(c).** It has high margins, repetition, quick detection and a reaction to cuts. (a) looks like competition. (b) is explained by a shared cost change. For (c), "no contact found" does not prove there was none, so the conclusion is "consistent with", not "proven".

> [!question] 3. Novel transfer  
> Two delivery apps are the only ones in town. Both pay couriers well below what each delivery earns the app. Couriers can switch instantly to whichever pays more.  
> (a) What counts as "undercutting" here?  
> (b) Can low pay hold without an agreement?  
> (c) What if one app announces it will leave in three months?

> [!check]- Answer & Why  
> (a) **Raising** courier pay to attract the other app's couriers. The firms are competing as buyers of labor, so the price war runs upward.  
> (b) **Yes, it can.** Pay rates are visible and can be matched within hours, so a raise wins little before the rival answers. Both expect a pay war to erase their margins.  
> (c) Expect low pay to become fragile. In the strict model, a known end unravels cooperation all the way back to the announcement. Real firms may hold on until closer to the date, so the timing is less certain than the direction.

> [!question] 4. Spiral link  
> In the one-day Prisoner's Dilemma, cheating wins. What did repetition change? And why would "Cut once and I will charge 2.00 forever" be a weak threat?

> [!check]- Answer & Why  
> Repetition did not change today's payoffs: cutting still gains 240 today. It **attached future consequences** to today's move, so the payoff of the whole strategy changed.
>
> Charging 2.00 when fuel costs 3.00 loses money on every sale. When the time came, the threatener would rather not do it. Without a binding commitment, the threat is not credible.

### Retention Anchors

**Primitives**

- **Repeated game:** today's choice affects how others treat you later.
- **Punishment strategy:** cooperate, watch, and respond to cheating.
- **Tipping test:** compare $G$ with $L \times p/(1-p)$, when detection takes one day.

**Causal edges**

- Longer expected rivalry → more future to lose → high prices easier to hold.
- Slower detection → more cheating profit → harder to hold.
- More firms → bigger grab and smaller share to lose → harder to hold.
- Known last day → no final punishment → backward unraveling.

**Refuted**

- Matching prices do **not** by themselves prove an agreement.
- An agreement does **not** by itself remove the reason to cheat.

**One sentence to keep:** *High prices hold when the best cheat today is not worth what it costs tomorrow.*
