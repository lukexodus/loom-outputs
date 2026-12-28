## Flank Attacks: Craigslist and Classifieds, Minimills and Big Steel

### Advance Organizer

You have seen head-on attacks such as price wars and copying backed by distribution. A **flank attack** comes in from the side, through a part of the market the defender guards weakly or cannot defend without hurting itself.

This unit answers one puzzle: **why would a strong company let a weaker one in, and where does that lead?**

Two earlier ideas carry over:

- **Blockbuster and Netflix:** an incumbent may hold back because copying the attacker would damage its own existing profit.
- **Airlines:** when sellers are hard to tell apart and have large bills to cover, profit leaks away through price competition and through others with bargaining power.

> [!question] Entry Prediction  
> You run a large steelmaker. Your cheapest product is rebar, the ribbed rod buried inside concrete. It earns a **gross margin** of 7%, meaning 7 cents of each sales dollar remain after the direct cost of making it. Your best product, sheet steel for cars and appliances, earns about 30%.
>
> A small rival can make only rebar, and makes it more cheaply than you. Do you fight or leave? What happens to your company's average margin if you leave? Commit to an answer before reading on.

> [!check]- Answer & Why  
> Leaving usually looks right. Removing your thinnest-margin product **raises** your average margin, and fighting a cheaper producer on price costs you money. The trap is that the same reasoning can apply again at the next product up, and again after that.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two kinds of steelmaker

An **integrated mill** is a huge plant that turns iron ore into many kinds of steel. A **minimill** is a much smaller plant that melts scrap steel in an electric furnace. It was cheaper, but at first its quality was poor.

Rebar was the one market that would accept that quality. The big mills were glad to leave: their gross margin on it was only 7%, and it was just 4% of the industry's tonnage. [hbswk.hbs.edu](https://hbswk.hbs.edu/item/six-keys-to-building-new-markets-by-unleashing-disruptive-innovation)

Then something surprising happened. The minimills did well until they pushed out the last integrated mill, at which point the rebar price fell 20%. [hbswk.hbs.edu](https://hbswk.hbs.edu/item/six-keys-to-building-new-markets-by-unleashing-disruptive-innovation)

The reason is arithmetic. These numbers are illustrative:

| Per ton of rebar | Price $100 | Price $90 (big mill fights) | Price $80 (big mill gone) |
| --- | --- | --- | --- |
| Big mill, cost $93 | earns $7 | loses $3 | has left |
| Minimill, cost $80 | earns $20 | earns $10 | earns $0 |

While a high-cost seller was still in the market, the price stayed high enough to reward the low-cost one. Once only low-cost sellers remained, they competed with each other, and imitation did what it always does: it competed the profit away.

So the minimills had to learn to make better steel in larger shapes, such as angle iron and thicker bars and rods. [slaw](https://www.slaw.ca/?p=67319)

#### Worked Example: why each retreat looks smart

The big mill sells $100m a year. Figures are illustrative.

| Product | Sales | Gross margin | Gross profit |
| --- | --- | --- | --- |
| Rebar | $10m | 7\% | $0.7m |
| Bars and rods | $20m | 12\% | $2.4m |
| Structural beams | $20m | 18\% | $3.6m |
| Sheet | $50m | 30\% | $15.0m |
| **Total** | **$100m** | **21.7\%** | **$21.7m** |

**Step 1. Leave rebar and use the freed money and effort to sell $10m more sheet.** Gross profit becomes $21.7 - 0.7 + 3.0 = 24.0$, so the margin is **24%**. *Why it feels right:* both the margin and the dollars rise.

**Step 2. The minimills reach bars. Shift that $20m to sheet.** $24.0 - 2.4 + 6.0 = 27.6$, or **27.6%**. *Why:* the same comparison, with the same answer.

**Step 3. They reach beams. Shift again.** $27.6 - 3.6 + 6.0 = 30.0$, or **30%**.

**Step 4. Read the result.** The big mill now reports its best margin ever and has one product left. There is no richer place to go.

The example assumes the mill can always sell more sheet at the same margin. If it cannot, each retreat also makes the company smaller.

#### Representational: the staircase

Picture four steps, from rebar at the bottom to sheet at the top. Small mills climb. Big mills move up and hold fewer steps each time.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![Four-step staircase from rebar to sheet steel. Small mills climb the lower steps while a large mill, which once covered all four, is left on the top step.](Attachments/ch08_it02_v1.jpg)
*Each step up raises the big mill's margin and shrinks the ground it holds. Step size does not show market size.*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

The staircase was climbed in real life. By the early 1990s, government data show the big integrated producers selling mainly flat sheet products, while minimills, once limited to simple bars, dominated all the long products, including large beams. [library.wisc.edu](https://search.library.wisc.edu/digital/AFYIUSH2IKTZTI8Q/text/AXV6FE3U2X2DQF8T)

Sheet came next. A new casting method let minimills make it, though early quality was too low for car, can and appliance makers. The pioneer was Nucor, a minimill company. [shortform](https://www.shortform.com/blog/history-of-steel-innovation/)

#### The loop behind the staircase

```mermaid
graph TD
    A[Attacker profits at the bottom tier] --> B{Incumbent compares: defend this tier or focus higher}
    B -->|focus higher| C[Incumbent leaves the tier]
    C --> D[Incumbent average margin rises]
    C --> E[Only low-cost sellers remain]
    E --> F[Price falls toward their cost]
    F --> G[Attacker must improve and climb]
    G --> B
    G -->|no higher tier left| H[Incumbent has nowhere to retreat]
```

#### Abstract: name the pattern

**Low-end disruption** is an attack with four parts:

1. It starts with the incumbent's **least profitable** products or customers.
2. Its offer is **worse** on what the best customers care about, but good enough for the bottom.
3. Its cost structure lets it **make money** where the incumbent barely does.
4. It **improves and climbs** into richer tiers.

**Asymmetric motivation** means the two sides want different things from the same ground. To the minimill, a 7% tier at the incumbent's prices was a rich prize, because its own costs were lower. To the big mill, it was the thing worth giving up.

**The invariant:** an incumbent tends to retreat when defending a slice looks worse than using its money and effort elsewhere. The retreat stops being safe when the attacker can keep improving and the incumbent runs out of richer ground.

### First-Principles Mechanism & Misconceptions

#### The second flank: unbundling

A newspaper sold a **bundle**: news, sport, large display ads and small classified ads (jobs, flats, used cars). Around 2000, classifieds brought in about 30% of newspapers' total revenue. [academic.oup.com](https://academic.oup.com/restud/article/92/3/1738/7665573)

Craigslist offered classifieds online, mostly free, with no newsroom or printing press to pay for. This is **unbundling**: pulling one item out of a package and competing for that item alone. It hurts most when the item removed was paying for the rest, which is called a **cross-subsidy**.

Note the difference from steel. Classifieds were a **rich** slice, not the least attractive one. The newspaper badly wanted to keep them.

Illustrative arithmetic shows why keeping them was so hard:

| A city paper | Before | Half of classifieds lost | Matches "free" |
| --- | --- | --- | --- |
| Sales | $100m | $85m | $70m |
| Costs, mostly fixed | $85m | $85m | $85m |
| Profit | $15m | $0 | a $15m loss |

Asymmetric motivation appears again in a different form. A few million dollars of fees could reward a tiny website. For the paper, moving to that price would destroy far more money than it could earn back. This is Blockbuster's bind.

One study found that papers relying heavily on classifieds saw classified rates drop 20.7%, subscription prices rise 3.3% and circulation fall 4.4% after Craigslist arrived. Damage to one part of the bundle spread to the others. [stern.nyu.edu](https://www.stern.nyu.edu/experience-stern/faculty-research/seamans-craigslist.md)

Craigslist was not the only cause. A later study estimates it explains about 12% of the fall in the share of newspaper pages given to classifieds from 1995 to 2010. [academic.oup.com](https://academic.oup.com/restud/article/92/3/1738/7665573)

#### Misconception 1: "Disruption means any big change or new technology"

> [!question] Predict  
> Tesla's first car was an expensive electric sports car built on new battery technology. Was it a low-end disruption?

> [!check]- Answer & Why  
> **Refute:** No. It entered near the **top**, with buyers who paid a high price. It may have changed the car industry greatly, but size of change is not the test.
>
> **Repair:** Ask four things. Did it start at the bottom? Was it worse but good enough? Did its costs let it profit there? Did it climb? A new technology is neither necessary nor sufficient for this pattern.

#### Misconception 2: "Incumbents always lose to newcomers"

Consider a newspaper company that fought. Norway's Schibsted launched the online classifieds site FINN.no in 2000, and deliberately set it up to eat into its own profitable print classifieds. It grew a large online marketplace business from there. [adevinta](https://adevinta.com/about-us/history/)[knowledge.insead.edu](https://knowledge.insead.edu/leadership-organisations/coping-disruption)

> [!question] Predict  
> Does Schibsted prove that every incumbent should attack its own business early?

> [!check]- Answer & Why  
> **Refute:** No. One winner cannot show that. Judging from survivors alone is the survivorship trap: you would also need to see firms that made the same move and failed.
>
> **Repair:** Schibsted shows that losing is **not automatic**. An incumbent can accept the damage to its old product in order to own the new one. Whether that pays depends on actually winning the new market.

#### Three other shortcuts these cases break

| Shortcut | What the cases show |
| --- | --- |
| "Running operations well is a strategy" | US steelmakers cut labor time per ton by more than half between 1982 and 1993, yet many large mills later failed. Efficiency that rivals also gain does not set you apart. |
| "Being first protects you" | Newspapers and big mills were both there first. Their head start did not stop a different way of serving customers. |
| "Network effects are automatically defensible" | More readers drew more advertisers to papers, and the reverse. A free listing site still pulled both sides away. |

The labor figures are 10.1 hours per ton in 1982 and 4.6 in 1993, for US steelmakers as a whole. Efficiency was not the only issue in the failures: heavy retiree-related costs and imports also mattered. [csmonitor](https://www.csmonitor.com/1994/0810/10091.html)[piie](https://piie.com/publications/policy-briefs/time-grand-bargain-steel)

#### Boundary conditions: when the retreat does not happen

| Condition | If it is missing |
| --- | --- |
| A richer tier to move to | The incumbent is more likely to fight |
| An attacker able to keep improving | The incumbent can hold the top tier |
| A cost edge the incumbent cannot easily copy | The incumbent copies it |
| A slice customers can buy separately | Unbundling stalls |

### Contrasting Cases

#### A direct-to-consumer case

**Direct-to-consumer (DTC)** means a brand sells straight to shoppers, usually online. Dollar Shave Club mailed cheap razors by subscription, and mostly resold blades made by another company, Dorco. [wikiwand](https://www.wikiwand.com/en/articles/Dollar_Shave_Club)

Gillette took a real hit. Its owner's North American share in razors and blades fell from 71% to 59%. But razors were Gillette's core business, so it had nowhere richer to go. It fought, cutting some prices by as much as 20%. [Fortune](https://fortune.com/2017/02/23/procter-gamble-razor/)[Fortune](https://fortune.com/2017/11/29/gillette-blades-dollar-shave-club-harrys/amp)

Unilever bought Dollar Shave Club for $1 billion in 2016, then sold a majority stake in 2023. Taking share from an incumbent is not the same as having a moat. A product that others can source and copy gives little protection. [retailbrew](https://www.retailbrew.com/stories/2023/10/27/unilever-sells-dollar-shave-club-amid-strategy-shift)

#### Side by side

| Case | Where it entered | What the incumbent did | Verdict |
| --- | --- | --- | --- |
| Minimills vs big mills | Thinnest-margin product | Retreated tier by tier | **Low-end disruption** |
| Craigslist vs newspapers | A lucrative slice of a bundle | Could not match free without self-harm | **Unbundling**, not a textbook low-end case for the paper |
| Dollar Shave Club vs Gillette | Cheaper, simpler offer | Fought back | Low-end entry, **no retreat and climb** |
| Tesla's first car (non-example) | Expensive top end | Not relevant to the test | **Neither** |

Winners and losers also differ within each industry. Nucor climbed, while Bethlehem, a giant integrated maker, was among the more than 30 steel companies in bankruptcy by 2002. Schibsted built the new marketplace, while many newspaper peers lost the classifieds revenue. [everycrsreport](https://www.everycrsreport.com/files/20030214_RL31748_8e522f7be274a409e29c3e3061b94a169573285a.html)

#### Faded Example

An accounting firm has these yearly figures (illustrative). An app now prepares simple tax returns very cheaply.

| Service | Sales | Gross margin | Gross profit |
| --- | --- | --- | --- |
| Simple returns | $200k | 10\% | $20k |
| Bookkeeping | $300k | 20\% | $60k |
| Business advice | $500k | 40\% | $200k |

> [!question] Complete the chain  
> **Step 1 (done):** The starting margin is $280/1000 = 28\%$.  
> **Step 2:** The firm drops simple returns and replaces nothing. What are the new margin and gross profit?  
> **Step 3:** Several similar apps end up competing only with each other. What happens to their price, and what must they try next?  
> **Step 4:** When does the firm's retreat become dangerous?

> [!check]- Answer & Why  
> **Step 2:** Margin is $260/800 = 32.5\%$, but gross profit falls from $280k to $260k. A better percentage can hide fewer dollars.
>
> **Step 3:** With no high-cost firm holding the price up, competition pushes the price toward the apps' cost. To earn more, they need something harder, such as bookkeeping.
>
> **Step 4:** When the apps can do bookkeeping well and then handle advice, leaving the firm no richer tier. If advice needs judgment the apps cannot supply, the retreat can stop there.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why each retreat can be sensible while the whole sequence ends badly. Why can't the attacker stay at the bottom?

> [!check]- Answer & Why  
> At each step, the incumbent compares a thin, contested tier with a richer one, and moving up raises its margin. Repeated, this leaves it on less and less ground until there is no higher tier. The attacker earns well only while a higher-cost seller holds the price up. Once that seller leaves, low-cost rivals compete the price down, so the attacker has to climb.

> [!question] 2. Discrimination  
> Label each as low-end disruption, unbundling, or neither.
>
> - **A.** A firm launches a costly high-tech sports boat for wealthy buyers.
> - **B.** A lab makes plainer, cheaper dental crowns for hidden back teeth, profits at that price, and is steadily improving them for front teeth.
> - **C.** An app sells only the sports coverage that people used to get inside a general news subscription.

> [!check]- Answer & Why  
> **A: Neither.** New technology entering at the top does not fit the pattern.  
> **B: Low-end disruption.** It starts where needs are basic, is good enough, profits there and climbs. To be sure, check that established labs really earn least on those crowns.  
> **C: Unbundling.** One item is pulled from a package. Nothing shown says it is a low-margin item or that the offer is worse.

> [!question] 3. Novel transfer  
> A bank offers accounts, loans and international transfers as one relationship. Transfers carry high fees. A new app offers only transfers, at a small fraction of the fee. Predict the bank's likely first choice, and name one fact that would change your prediction.

> [!check]- Answer & Why  
> This is unbundling of a **rich** slice. The bank would like to keep it, yet matching the app cuts fees on every transfer it still handles. A likely first choice is to hold its price and keep the customers who do not switch.
>
> Your prediction should change if, for example, transfer customers start moving their accounts and loans too. Then the loss exceeds the fees, and matching the price becomes more attractive. A bank that earns very little from transfers would be another case: it might simply let them go.

> [!question] 4. Spiral link  
> (a) How does the fall in the rebar price show imitation at work? (b) What do Blockbuster and the newspaper facing Craigslist share?

> [!check]- Answer & Why  
> **(a)** Minimills had similar methods and similar products. With no costlier seller left, they had no edge over one another, so price moved toward cost and their profit eroded.  
> **(b)** Each could see the attacker, but matching it meant destroying income the incumbent already earned. The newcomer had no such income to lose.

### Retention Anchors

**Primitives**

- **Low-end disruption:** start at the least profitable end, be good enough, profit there, climb.
- **Asymmetric motivation:** ground worth taking to the attacker is worth less, or too costly to defend, for the incumbent.
- **Unbundling:** remove one item from a package and compete for it alone.

**Causal edges**

- Incumbent leaves a thin tier → its margin rises → its remaining ground shrinks.
- High-cost seller exits → low-cost sellers compete with each other → price falls → attacker must climb.
- Profitable slice is unbundled → the cross-subsidy weakens → the rest of the package suffers.
- No richer tier → retreat stops being an option.

**Refuted misconceptions**

- A big change or new technology is not automatically disruption.
- Incumbents do not always lose.
- Efficiency, an early start and network effects do not by themselves guarantee a moat.
