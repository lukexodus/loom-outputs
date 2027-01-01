## Chapter 1 Synthesis: When Media Businesses Collapse

This chapter comes down to four questions: **who pays, how the audience arrives, whether the money covers the cost, and what that payer rewards.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Who pays: advertisers, readers, patrons or state"] --> W["Which stories count as winners"]
    W --> M["Content mix (incentive drift)"]
    BR["Brakes"] -. "slow or weaken drift" .-> M
    M --> A["Audience"]
    R["Route change: feed ranking or zero-click answer"] -->|"fewer visits"| A
    AD["Too many ads"] -->|"audience leaves"| A
    A --> I["Attention to sell: ad impressions"]
    A --> S["New and continuing subscribers"]
    I --> V["Revenue"]
    S --> V
    P -->|"direct funding"| V
    U["Unbundling: payer finds a better option"] -->|"surplus leaves"| V
    V --> C{"Does revenue cover total cost?"}
    K["Total cost: fixed plus per-story"] --> C
    C -->|"yes"| O["Keeps going, possibly with a thinner cushion"]
    C -->|"no"| X["Cuts"]
    X --> Q["Weaker service"]
    Q -->|"readers may leave later"| A
    X -. "if losses persist" .-> Z["Possible closure"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A: Unbundling** **B: Disintermediation** | A payer gets one job done somewhere else | The answer arrives without a click to the publisher | Calling every decline "the internet" and missing which link broke |
| **A: Ranking change** **B: Zero-click answer** | A distributor sends your link to fewer people | People see the result but don't need your page | Proposing a fix for the wrong route |
| **A: Cross-subsidy** **B: Two-sided subsidy** | Surplus from one *part* pays for another part | One *customer group* covers the cost of serving another | Treating a profitable section and a paying advertiser as the same thing |
| **A: Owned audience** **B: Rented audience** | You can reach people without a ranking system | Another company's system controls delivery | Assuming "owned" means safe, even if *new* readers arrive through rented routes |
| **A: Share of money in** **B: Profit cushion** | You are describing how big a source is | You are testing whether its loss can be absorbed | "It's only 12% of revenue," when the margin is 10% |
| **A: Average story** **B: Extra story** | You are describing what has already been published | You are deciding whether to publish more | Assuming new stories will draw average traffic |
| **A: Shrinking** **B: Closing** | The outlet has less money, staff or output | The outlet has stopped operating | Reporting a loss as proof of closure |

### Interleaved Practice Set

All figures are invented for practice. Decide which idea applies before you calculate.

> [!question] Problem 1: The free site and the feed  
> A free local news site gets 2,000,000 pageviews a month, with 3 ads per page at a CPM of $4. Total cost is $20,000 a month. One social feed supplies 60% of pageviews, and a ranking change cuts that feed's traffic by 30%.
>
> Who are the two sides? Does the site still break even?

> [!check]- Answer & Why  
> **Sides:** readers and advertisers. Advertisers pay, and readers are the subsidized side.
>
> **Before:** 2,000,000 × 3 = 6,000,000 impressions. Revenue is 6,000 × $4 = $24,000, so profit is $4,000.
>
> **After:** visits lost are 60% × 30% = 18%. Revenue is $24,000 × 0.82 = $19,680, a **loss of $320**.
>
> **Check:** the largest survivable cut is $4,000 ÷ $14,400, about 27.8%. A 30% cut is larger.
>
> This assumes equal earnings per visit across routes, unchanged ad prices and costs, and no readers returning another way.

> [!question] Problem 2: Publish more?  
> The same site (before the feed change) considers 40 extra stories a month at $90 each. Ads and CPM are unchanged. A local-government story is expected to draw 6,000 pageviews, and a quiz 10,000.
>
> Which plan pays for itself? What might happen to the site's content over time?

> [!check]- Answer & Why  
> **Government story:** 18,000 impressions earn $72. It loses $18, so 40 stories lose **$720**.
>
> **Quiz:** 30,000 impressions earn $120. It gains $30, so 40 quizzes add **$1,200**.
>
> **Drift:** if pageview revenue decides what counts as a winner, quizzes may be assigned and repeated while government coverage gets squeezed. No one has to order that change.
>
> **Brakes** could include a protected number of civic stories. The calculation tells you what pays, not what matters most to the community.

> [!question] Problem 3: "Nobody wants this paper"  
> A weekly paper takes in $1,000,000 a year and spends $900,000. Job listings are one source of that money. A job app takes $120,000 of listing revenue, and the paper's costs stay the same. Readership has not changed. A commentator says, "Nobody wants this paper anymore, so it's finished."
>
> Assess both claims.

> [!check]- Answer & Why  
> **"Nobody wants it":** not supported, since readership is unchanged. A *paying part* left because employers found another option. This is unbundling of a cross-subsidy.
>
> **The damage:** the $120,000 is 12\% of money in, but it exceeds the $100,000 cushion. The result is a **$20,000 annual loss**.
>
> **"It's finished":** not shown. A loss means pressure. The paper might cut costs, raise other revenue or find a backer. Cuts could also drive readers away later.

> [!question] Problem 4: "Our audience is ours"  
> A gardening site has 5,000 subscribers paying $5 a month, and costs of $22,000 a month. Each month 300 cancel and 320 join, mostly through search. Search answers reduce new sign-ups to 160 a month. The owner says, "We email our subscribers directly, so we're safe."
>
> Where is the site after six months, assuming cancellations stay at 300?

> [!check]- Answer & Why  
> The net change moves from +20 to **−140 a month**. After six months there are 5,000 − 840 = **4,160 subscribers**.
>
> Revenue falls from $25,000 to $20,800, and a $3,000 profit becomes a **$1,200 loss**. Revenue falls 16.8%, but profit falls far more because costs stay put.
>
> The current readers are reachable by email, but the *supply of new readers* is rented. The damage also arrives gradually. The scenario does not show that all lost search traffic came from AI summaries.

### Novel Transfer Challenge

> [!question] The tide app  
> A free app shows tide times and sea conditions to small-boat fishers. Its monthly figures are:
>
> - **Ads:** 900,000 screen views, 2 ads per view, CPM $2
> - **Sponsor:** $2,000 from a boat-engine dealer
> - **Paid storm alerts:** 400 subscribers at $3
> - **Total cost:** $5,800
>
> A phone update puts tide times on the lock screen. Quick tide checks made up 60% of screen views, and half of those disappear.
>
> The dealer offers to raise its payment to $3,500 if the app runs a daily "Great day to head out!" feature and makes rough-sea warnings less prominent.
>
> 1. Diagnose the squeeze.
> 2. What might arrive late?
> 3. What would you do about the offer?

> [!check]- Answer & Why  
> **1. The squeeze**
>
> - **Before:** ads $3,600 + sponsor $2,000 + alerts $1,200 = $6,800, for a $1,000 profit.
> - **Route change:** the lock screen answers the question without an app visit (disintermediation). It also exposes dependence on the phone maker.
> - **After:** screen views fall 30%, so ad revenue drops by $1,080 to $2,520. The result is an **$80 monthly loss**.
>
> **2. Late effects:** fewer app visits may mean fewer new alert subscribers. The sponsor may also pay less at renewal if it sees fewer users. Both are risks to check, not established facts.
>
> **3. The offer**
>
> - It turns the loss into a **$1,420 profit**.
> - The sponsor's share of revenue rises from about 29% to 48%, so pressure on content rises, other things equal.
> - The dealer may benefit when more people go boating, while users need honest warnings. **Burying warnings could put lives at risk, so reject that condition.**
> - A counteroffer could be a clearly labelled sponsorship, with warnings always prominent and the sponsor given no say over forecasts.
> - If the dealer refuses, look for savings of more than $80 a month or other revenue, such as more paid alerts. Keep enough margin for later losses, and keep basic danger warnings free.
>
> **Transferable lesson:** money that closes a gap can also change what gets made. Check both the arithmetic and the conditions attached.
