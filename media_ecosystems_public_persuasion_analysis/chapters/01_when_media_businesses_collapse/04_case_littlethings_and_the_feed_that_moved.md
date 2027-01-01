## Case: LittleThings and the Feed That Moved

### Advance Organizer

You have already worked out when a newsroom breaks even, meaning the point where revenue equals cost. This unit asks how quickly another company could push an outlet below that point.

**Refresher:** in a network, nodes are the things, links are the connections between them, and a hub is a node with unusually many links.

**Problem solved:** by the end, you can estimate how much of an outlet's reach a distributor could remove overnight, and what that does to its money. A *distributor* here is a company that carries content to people, such as a social feed or a search engine.

> [!question] Entry Prediction  
> An invented outlet gets 80 of every 100 visits from one social feed. Each month it takes in $100,000 and spends $90,000. Its money comes from ads, in proportion to visits. The feed changes its rules and three quarters of the feed visits vanish. Which happens?
>
> A. Revenue falls 75%.  
> B. Revenue falls 60%, and the outlet loses $50,000 a month.  
> C. Little changes, because its followers still follow it.

> [!check]- Answer & Why  
> **B.** The cut hits only the feed's share: three quarters of 80 visits is 60 visits out of 100. Revenue drops to $40,000 while cost stays at $90,000.
>
> A applies the cut to all visits, including the 20 that never came from the feed. C assumes that following an outlet guarantees seeing its posts.

### Concrete-to-Abstract Model

#### The concrete case

LittleThings published feel-good stories and videos, mostly aimed at women. Over about four years it gathered more than 12 million Facebook followers and a team of 100 employees. Its other followings were tiny: one report counted 93,000 on Instagram and 6,000 on Twitter. [niemanlab](https://niemanlab.org/2018/02/for-social-publisher-littlethings-facebooks-prioritization-of-friends-family-content-over-publishers-was-the-last-straw)[pressgazette](https://pressgazette.co.uk/?p=115108)

In January 2018, Facebook changed its News Feed to favor posts from friends and family. Facebook warned that publisher Pages might see their reach and referral traffic fall. [shorensteincenter](https://shorensteincenter.org/?p=10722)

On February 27, LittleThings announced it was closing. Its leaders said organic and influencer traffic had been cut by more than 75%. *Organic* means visits from unpaid posts. *Influencer* traffic came through posts by popular personal accounts. The memo also called organic traffic the business's highest-margin kind, meaning it kept the most money from each dollar earned there. [newswhip](https://www.newswhip.com/2018/03/littlethings-farewell/)

Note what the 75% describes. It is a share of *those kinds of traffic*, not necessarily of all visits or all revenue.

#### The picture

```mermaid
flowchart LR
    P["Outlet publishes"] --> F["Facebook feed<br/>(ranking rules set by Facebook)"]
    F -->|"shows post to some followers"| R["Readers"]
    R -->|"click: referral traffic"| S["Outlet's own site"]
    P -->|"email list"| R
    R -->|"type address or use bookmark"| S
    S --> A["Ad impressions"]
    A --> M["Revenue"]
    C["Facebook changes ranking"] -.->|"weakens link"| F
```

Facebook is a **hub** sitting between the outlet and its readers. If most of the outlet's links run through that hub, one decision there weakens most of them at once.

#### Three new terms

**Referral traffic** is the visits that arrive because someone clicked a link on another company's site or app. A click from a Facebook post or a search result counts. Typing the outlet's address does not.

A **rented audience** is people you reach only when another company's system chooses to deliver you. An **owned audience** is people you can reach, or who come to you, without a ranking system in between.

| Route | Rented or owned | Who can cut it overnight? |
| --- | --- | --- |
| Social followers | Rented | The social platform |
| Search results | Rented | The search engine |
| Email list | Mostly owned | Not a feed ranking, though spam filters can block mail |
| Direct visits to site | Mostly owned | No ranking system, though readers can stop coming |

**Platform dependency** means so much of an outlet's reach or revenue passes through one distributor that a rule change there can threaten the business.

#### The invariant (the rule that carries to other cases)

Let $s$ be the share of all visits coming from one distributor. Let $c$ be the fraction of *those* visits that gets cut.

$$
\text{fraction of all visits lost} = s \times c
$$

If every visit earns about the same, revenue falls by that same fraction. Cost usually does not fall with it right away, because salaries and rent continue. This delay is what turns a traffic drop into a loss.

### Worked → Faded Practice + Misconception Repair

#### Worked example: "Porch Light" (invented numbers)

Porch Light gets 20 million visits a month: 70% from Facebook, 15% from search, 5% from email and 10% direct. Each 1,000 visits earns $10. Monthly cost is $170,000.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Starting revenue | 20,000 thousands × $10 = $200,000 | Sets the baseline |
| 2. Starting profit | $200,000 − $170,000 = $30,000 | Shows the cushion |
| 3. Pick the distributor | Facebook, $s = 0.70$ | Largest rented route |
| 4. Pick a cut | $c = 0.75$ | A severe case, borrowed from LittleThings' report |
| 5. Visits lost | $0.70 \times 0.75 = 0.525$, or 52.5% | Only Facebook's share is cut |
| 6. New revenue | $200,000 × 0.475 = $95,000 | 47.5% of visits remain |
| 7. New profit | $95,000 − $170,000 = −$75,000 | Cost has not moved yet |

**How big a cut could it survive?** Facebook visits earn 14,000 thousands × $10 = $140,000. The cushion is $30,000.

$$
\text{largest survivable cut} = \frac{30{,}000}{140{,}000} \approx 0.21
$$

So losing more than about 21% of Facebook visits puts Porch Light into loss. This single number tells you more about its fragility than its follower count does.

#### Your turn: the faded step

> [!question] "Kitchen Corner" (invented numbers)  
> It gets 8 million visits a month: 60% search, 25% Facebook, 15% email and direct. Each 1,000 visits earns $12. Monthly cost is $80,000. Starting revenue is $96,000, so profit is $16,000.
>
> A search engine changes its ranking and **half** of search visits disappear. Find (1) the fraction of all visits lost, (2) the new profit or loss, and (3) the largest search cut it could survive.

> [!check]- Answer & Why
>
> 1. $0.60 \times 0.50 = 0.30$, so **30%** of all visits are lost.
> 2. Revenue is $96,000 × 0.70 = $67,200. Against $80,000 of cost, that is a **$12,800 monthly loss**.
> 3. Search visits earn 4,800 thousands × $12 = $57,600. The largest survivable cut is 16,000 ÷ 57,600, about **28%**.
>
> **Why it matters:** Kitchen Corner relies little on social media and is still dependent. The risk follows whoever controls the route, whether that is a feed or a search engine.

#### Misconception repair: "12 million followers is our audience"

It feels true because followers chose you, and the count sits on your page. But the count is a **stock**: connections recorded on the platform. Visits are a **flow**, and the ranking system affects how many followers see each post in the first place.

Suppose an invented page has 12 million followers:

|  | Share of followers shown a post | People reached |
| --- | --- | --- |
| Before a rule change | 5% | 600,000 |
| After | 1.25% | 150,000 |

The follower count has not changed at all. The share shown fell by 3.75 percentage points, which is a **75 percent** drop in reach.

**Replace the belief with this:** a follower count shows who *could* be reached through that platform. The platform's rules help decide who *is* reached.

#### Do not over-read the case

"The algorithm killed LittleThings" is too simple as a full causal claim.

- The closure memo is the company's own account.
- Its measured traffic had fallen to 40 million from 58 million the previous May. The report does not show how much of that drop came before January. [digiday](https://digiday.com/media/littlethings-shuts-casualty-facebook-news-feed-change/)
- We cannot observe the counterfactual: the same company in 2018 without the change.

[Inference] The ranking change is best read as a large, sudden blow to a business that had left itself few other routes.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain how a publisher can lose most of its social traffic while keeping all of its followers, and why that can produce losses so fast.

> [!check]- Answer & Why  
> A strong answer has this chain: followers are connections stored on the platform → the platform's ranking decides which posts they see → a rule change lowers reach → fewer clicks mean less referral traffic and fewer ad impressions → revenue falls while salaries and other costs continue.
>
> If your answer says followers "left", revisit the stock and flow distinction. Nobody needs to unfollow.

> [!question] 2. Apply it to a new controversy  
> An invented news site gets 6 million visits a month: 40% from App A, 30% from search, 20% from email and 10% direct. Each 1,000 visits earns $20, and monthly cost is $100,000. App A says it will stop promoting news, and you estimate it will remove 60% of the site's App A visits. The editor replies: "We have 2 million followers there. They'll still find us."
>
> Diagnose the dependency, calculate the result and answer the editor. Then say what evidence would change your estimate.

> [!check]- Answer & Why  
> **Dependency:** App A carries 40% of visits through a rented route, and App A alone sets its ranking.
>
> **Visits lost:** $0.40 \times 0.60 = 0.24$, or 24%.
>
> **Money:** revenue goes from $120,000 to $91,200. A $20,000 profit becomes an **$8,800 loss**. The survivable App A cut was 20,000 ÷ 48,000, about 42%, and 60% exceeds it.
>
> **Editor:** the followers are a rented audience. The count does not show how many will be shown posts, or how many will visit by another route.
>
> **Evidence that would change the estimate:** App A referral visits measured before and after the change, compared with search and direct visits over the same weeks. Some readers may switch to direct visits, which would shrink the loss. Search or direct traffic falling too would suggest that something besides App A is also at work.

### Retention Anchors

**Core primitives**

- **Referral traffic:** visits clicked through from someone else's site or app.
- **Rented audience:** delivery depends on another company's system.
- **Owned audience:** you can reach them, or they come to you, without a ranking system in between.
- **Platform dependency:** one distributor's rule change can threaten the business.

**Causal edges**

- Ranking change → lower reach → less referral traffic → fewer ad impressions → less revenue.
- Revenue falls now, cost adjusts later → losses.

**Estimate**

- Visits lost = distributor's share × fraction cut.
- Largest survivable cut = current profit ÷ revenue from that distributor.

**Boundary conditions**

- The shortcut assumes visits from every route earn about the same. If they differ, calculate each route's revenue separately.
- It ignores readers who return by another route, and any change in ad prices.
- "Owned" means harder to cut, not guaranteed.
- A traffic drop after a rule change does not by itself show that the rule caused all of it.
