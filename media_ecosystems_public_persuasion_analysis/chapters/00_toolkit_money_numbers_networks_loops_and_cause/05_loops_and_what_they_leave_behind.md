## Loops and What They Leave Behind

### Advance Organizer

**Where this fits:** you already have outlets, carriers, incentives, rates and networks. In ch00.it04, a network was nodes joined by links, and a **hub** was a node with far more links than usual. That shows *where* a message can travel. This unit adds *time*: what builds up, what keeps itself going, and what remains after the push stops.

**Problem it solves:** "The campaign ended" and "the posts were removed" sound like endings. Often they are not.

> [!question] Entry Prediction  
> A campaign pushes a clip hard for one week, then stops all posting and spending. Predict the following week for:  
> (a) the clip's total view count,  
> (b) new views per day,  
> (c) the campaign account's follower count.

> [!check]- Answer & Why  
> **(a)** It cannot fall, because it adds up every view ever made. It may keep rising.  
> **(b)** It depends. It could keep climbing, fade slowly, or drop fast. It need not hit zero when the posting stops.  
> **(c)** It stays near where it ended, then drifts as people unfollow.
>
> These are different kinds of quantity. The rest of the unit separates them.

### Intuition to Formalism

#### Start with a collapse

LittleThings was an online publisher of feel-good stories and videos. By early 2018 it had gathered over 12 million Facebook followers and a staff of 100. Then Facebook changed how it ordered posts. According to the company's own closing memo, unpaid visits fell by 75 percent, and it shut down that February. [niemanlab](https://niemanlab.org/2018/02/for-social-publisher-littlethings-facebooks-prioritization-of-friends-family-content-over-publishers-was-the-last-straw)[niemanlab](https://niemanlab.org/?p=155136)

Two kinds of number are in this story:

- **Followers** had piled up over four years. You could count them at any single moment.
- **Visits** arrived day by day. You could only measure them over a period.

A huge pile of followers did not guarantee a steady stream of visits.

#### Stock and flow

- A **stock** is an amount that has accumulated. It is a *count* at one moment.
- A **flow** is what adds to or drains a stock. It is a *rate*: so much per day or week. An **inflow** adds and an **outflow** drains.

| Stock (count now) | Inflow (per day) | Outflow (per day) |
| --- | --- | --- |
| Followers | New follows | Unfollows |
| Copies of a video online | Re-uploads | Removals |
| People who have heard a claim | First-time hearers | Forgetting (slow, hard to measure) |
| Money in the bank | Revenue | Cost |

<!-- tapestry-visual:start id=ch00.it05.v1 -->
![Two bathtubs. The first fills from an open tap while draining slightly. The second has the tap closed but remains nearly full, draining slowly.](Attachments/ch00_it05_v1.webp)
*Closing the tap stops the rise. It does not empty the tub.*
<!-- tapestry-visual:end id=ch00.it05.v1 -->

In the picture, the tap is the inflow, the water level is the stock and the drain is the outflow. **Where the analogy breaks:** water drains by itself, but some stocks have almost no drain. A total view counter has none at all.

The one rule of stocks:

$$
\text{stock later} = \text{stock now} + \text{total inflow} - \text{total outflow}
$$

#### Worked example: a follower push

An account has 2,000 followers. A 6-day campaign adds 500 a day. After it stops, 50 people unfollow each day. (Real unfollowing is uneven; a fixed number keeps the arithmetic clear.)

| Step | Arithmetic | Why |
| --- | --- | --- |
| Added by campaign | $6 \times 500 = 3{,}000$ | A rate times time gives an amount |
| Stock at campaign end | $2{,}000 + 3{,}000 = 5{,}000$ | The inflow piled up |
| 10 days after | $5{,}000 - 10 \times 50 = 4{,}500$ | Only the outflow is left |
| Days to return to 2,000 | $3{,}000 \div 50 = 60$ | The drain rate sets the speed |

The stock took 6 days to build and 60 days to drain.

> [!question] Your turn (faded)  
> A group has 800 members. A 4-day push adds 300 a day. Afterwards 40 leave each day. Find the size at the end of the push, the size 5 days later, and the days needed to get back to 800.

> [!check]- Answer & Why  
> End of push: $800 + 4 \times 300 = 2{,}000$.  
> Five days later: $2{,}000 - 5 \times 40 = 1{,}800$.  
> Back to 800: $1{,}200 \div 40 = 30$ days.  
> The push sets how high the stock goes. After it ends, only the outflow decides how long the gain lasts.

#### Loops: when a result feeds its own cause

A **feedback loop** is a chain of causes that circles back to where it began.

- **Reinforcing loop:** a change comes back pushing the *same way*. More leads to more, and less leads to less.
- **Balancing loop:** a change comes back pushing the *opposite way*. It resists the change and pulls toward a limit or level.

```mermaid
flowchart LR
    N["New views today (flow)"] -->|raises| R["Recommendations and shares"]
    R -->|raises| N
    N -->|raises| S["Total people who have seen it (stock)"]
    S -->|lowers| U["People who have not seen it yet (stock)"]
    U -->|raises| N
```

To classify a loop, go once around it and count the "lowers" arrows. **Zero or an even number means reinforcing. An odd number means balancing.**

- Views ↔ recommendations and shares: zero "lowers", so reinforcing.
- Views → seen → unseen → views: one "lowers", so balancing.

#### Worked example: both loops at once

This is an invented community of 10,000 people, each watching at most once. A push delivers 500 viewers on day 1, then stops for good. Each viewer would bring 2 new viewers the next day *if everyone they reached were new*. Only the unseen share actually counts:

$$
\text{new tomorrow} = 2 \times \text{new today} \times \text{unseen} \div 10{,}000
$$

For day 2: $2 \times 500 \times 9{,}500 \div 10{,}000 = 950$.

| Day | New views (flow) | Total seen (stock) | Still unseen |
| --- | --- | --- | --- |
| 1 (push) | 500 | 500 | 9,500 |
| 2 | 950 | 1,450 | 8,550 |
| 3 | 1,624 | 3,074 | 6,926 |
| 4 | 2,250 | 5,324 | 4,676 |
| 5 | 2,104 | 7,428 | 2,572 |
| 6 | 1,082 | 8,510 | 1,490 |
| 7 | 322 | 8,832 | 1,168 |
| 8 | 75 | 8,907 | 1,093 |

*(Figures rounded to whole people.)*

- **Days 2–4:** new views grow with no push at all. The reinforcing loop dominates.
- **Days 5–8:** fewer than half are unseen, so each viewer now brings fewer than one new viewer. The balancing loop dominates.
- **The end:** the flow almost vanishes, while the stock levels off near 8,900 and stays there.

#### Delay

A **delay** is a gap in time between a cause and its effect. Think of a shower that warms ten seconds after you turn the tap: you keep turning, then get scalded.

In media, revenue can arrive weeks after the visits that earned it. A correction can arrive days after a claim. In the table, suppose a correction could halt all further spread. Halting after day 3 leaves 3,074 people who have seen the claim. Halting after day 6 leaves 8,510. Neither one makes anyone unsee it.

Delays also mislead managers. An outlet may keep hiring on the strength of last quarter's money while this month's visits are already falling.

#### The rules, stripped down

1. Stocks change **only** through flows.
2. Removing a cause changes a flow. It does not erase a stock.
3. A reinforcing loop amplifies the direction of change.
4. A balancing loop resists change.
5. Delays let effects keep arriving, and let people react to old readings.

**Diagnosis routine for any campaign or controversy:** (1) name the stocks; (2) name each inflow and outflow; (3) trace the loops and count "lowers"; (4) mark the delays; (5) ask who has an incentive to feed or cut each flow.

### First-Principles Mechanism & Misconceptions

**Why effects persist:** a stock is the running total of past flows. Cutting an inflow changes what happens *next*, not what already arrived. A loop can also supply its own inflow, so the original cause may no longer be needed.

**Boundary:** each arrow in a loop diagram is a claim that could be wrong or weak. Drawing it proves nothing. The next unit takes up how to test it.

> [!question] Misconception 1: predict  
> A platform removes a viral video and its obvious copies. Is the problem over?

> [!check]- Answer & Why  
> **Not necessarily.** Removal is an outflow from the stock of *copies*. Re-uploads are an inflow. Nothing is removed from the stock of *people who already watched*.

**Refute.** The 2020 video *Plandemic* made false COVID-19 claims, and major platforms pulled it within days. Researchers nevertheless found that new copies kept appearing and circulating, mainly via niche conspiracy communities. They also argued that the removal drew extra curiosity. [medium](https://medium.com/dfrlab/why-the-debunked-covid-19-conspiracy-video-plandemic-wont-go-away-c9dd36c2037c)

**Repair.** Removal can still slow spread, especially if early. Ask which stock it drains, how fast, and what still flows in.

> [!question] Misconception 2: predict  
> "Feedback loop" means runaway growth. True or false?

> [!check]- Answer & Why  
> **False,** for three reasons shown below: loops can balance, run downward, or fade.

**Refute and repair.**

- **Balancing:** the shrinking unseen pool stopped the growth in the table.
- **Downward reinforcing:** fewer visits → less revenue → fewer stories → fewer visits. [Inference] This is a general way outlets can spiral, not a documented account of LittleThings.
- **Fading reinforcing:** if every 10 views lead to only 8 more, then 1,000 → 800 → 640 → 512.

#### Three limits on persuasion

**"A message injects belief straight into people."** A view count records plays, not changed minds. Each onward step in the loop needs a person or a ranking system to act, and watching, believing, sharing and doing are separate flows into separate stocks.

**"A fact-check rewinds belief."** A correction adds something new; it does not rewind. A pooled analysis of 32 studies found that corrections, on average, did not fully remove misinformation's effect. Corrections often help, but results vary: a 2023 pooled analysis on science topics found the average debunking effect was not clearly different from zero. [digitalcommons.chapman.edu](https://digitalcommons.chapman.edu/comm_articles/61)[asc.upenn.edu](https://asc.upenn.edu/sites/default/files/2023-06/A%20meta-analysis%20of%20correction%20effects%20in%20science-relevant%20misinformation.pdf)

**"The ranking algorithm alone drives political hostility."** Ranking is one loop among several. In 2020, researchers switched consenting Facebook and Instagram users to newest-first feeds. What people saw changed a lot, but over the study period measures of how divided they were showed no significant shift. Those attitudes are a stock that may have built up over years. [Inference] This does not show that ranking never mattered, only that removing it for a few months did not quickly drain that stock. [dare.uva.nl](https://dare.uva.nl/id/d481168f-5e57-4e41-bfe0-c447851bde8b)[collaborate.princeton.edu](https://collaborate.princeton.edu/en/publications/how-do-social-media-feed-algorithms-affect-attitudes-and-behavior/)

### Contrasting Cases

|  | Kony 2012 | LittleThings | Daily paid posts (non-example, invented) |
| --- | --- | --- | --- |
| **What happens** | Explosive spread, then slowdown | Sharp fall in visits, closure | 1,000 paid views every day |
| **Stock** | Total views, pledges | Followers, money | Total views |
| **Loop** | Reinforcing via shares | Possible downward spiral [Inference] | **None** |
| **When the push or support stops** | Views remain counted | Followers exist, visits stay low | New views stop; total stays |

**Kony 2012** was a charity's campaign film about a Ugandan rebel leader. It hit 100 million views within six days. The charity said 3.5 million people had pledged to join a night of street postering weeks later, but turnout in major cities was thin. A large stock of views did not become a matching flow of action. [Inference] Running short of new viewers is one likely balancing force on its spread; public criticism may also have played a part. [oreilly +2](https://oreilly.com/library/view/the-viral-video/9780071803380/ch27.html)

**Why the third column is not a loop:** the total rises steadily, but today's views do nothing to cause tomorrow's. Money causes each batch. *Growth alone does not show a loop. Look for the path back.*

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can an effect outlast its cause? Use "stock" and "flow".

> [!check]- Answer & Why  
> The effect is stored in a stock. Removing the cause cuts an inflow but leaves the accumulated amount. It shrinks only if an outflow drains it. A loop may also keep supplying new inflow.

> [!question] 2. Discrimination  
> Classify each: (a) more outrage posts → more replies → more outrage posts; (b) more spam → more moderators act → less spam; (c) a billboard is seen by about 500 people daily.

> [!check]- Answer & Why  
> **(a)** Reinforcing: zero "lowers" arrows.  
> **(b)** Balancing: one "lowers" arrow (action lowers spam).  
> **(c)** No loop: a steady flow into a total, with nothing circling back.

> [!question] 3. Novel transfer  
> Forty coordinated accounts post one slogan. It reaches a "trending" list, news outlets report that "people are talking about it", and ordinary users start posting it. On day 5 the platform removes the 40 accounts. Diagnose the incentives, the loop, what stops, what persists, and one persuasion limit.

> [!check]- Answer & Why  
> **Incentives:** outlets gain visits, and so revenue, from covering a hot topic. The platform gains from activity. The coordinators want attention they could not earn openly.  
> **Loop:** posts → trending list → news coverage → more ordinary users post → more posts. It is reinforcing, and coverage also puts the topic in front of people who never saw the original accounts.  
> **Stops:** the inflow from the 40 accounts.  
> **Persists:** news articles, ordinary users' posts, and people's memory of the slogan. The loop may continue on ordinary users alone, or fade if each round brings in too few.  
> **Delay:** by day 5 the outlets have already covered it.  
> **Limit:** many posts do not show that many people agree. Some post to mock it.

> [!question] 4. Spiral link (networks)  
> In the community example, a hub shares the clip on day 1. What changes in the loops?

> [!check]- Answer & Why  
> The hub's many links give it a large reach, so early new views jump and the reinforcing loop runs faster. The unseen pool also empties sooner, so the balancing loop takes over earlier. A hub can change the speed a great deal, but it cannot create more people than the community holds. It adds most when it reaches people who have not seen the clip.

### Retention Anchors

**Primitives**

- **Stock:** a piled-up amount, counted at a moment.
- **Flow:** a rate that fills or drains a stock.
- **Reinforcing loop:** change feeds more change the same way, up or down.
- **Balancing loop:** change triggers resistance.
- **Delay:** cause now, effect later.

**Causal edges**

- Views → shares and recommendations → views
- Views → total seen ↑ → unseen ↓ → future views ↓
- Cause removed → inflow changes → stock remains until drained

**Refuted**

- Removing a cause does not instantly undo what it built.
- Loops do not only grow things.
- Views are not beliefs, and a correction is not a rewind.
- Ranking is not the only loop at work.
