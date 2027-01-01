## Broadcast or Chain?

### Advance Organizer

You've seen that content can be *seeded* (first placed with chosen people) and that hubs can amplify it. This unit asks what a view count hides: **by what route did all those people get it?** The answer tells you who had power over the spread and what could have stopped it.

Two refreshers:

- **Networks:** people and accounts are *nodes*, their connections are *links*, and a *hub* is a node with far more links than most.
- **Ice Bucket arithmetic:** $R$ is the number of new people in one round divided by the number in the round before. Above 1 the rounds grow, and below 1 they shrink.

A **cascade** is the whole branching record of who got something from whom, starting at one source.

> [!question] Entry Prediction  
> A clip gets 2 million views in a single day. Which is your best guess?  
> (a) It passed friend to friend through many rounds.  
> (b) One or a few very large accounts showed it directly to most viewers.  
> (c) The speed proves it was (a).

> [!check]- Answer & Why  
> **(b) is the better opening guess, and (c) is wrong.** Large online cascades often get much of their size from a few big senders. It is still only a guess until you know who got the clip from whom. Fast growth can come from either route.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two flyer campaigns

Each campaign gets a flyer to 30 people.

- **Campaign A:** Ana stands in a square and hands a flyer to all 30 herself.
- **Campaign B:** Ben hands flyers to 2 friends. Each of them hands copies to 2 more, and so on for four rounds: $2 + 4 + 8 + 16 = 30$.

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![Left: one person hands flyers directly to thirty people in a star shape. Right: flyers pass from person to person in a four-level branching tree reaching thirty people.](Attachments/ch02_it04_v1.webp)
*Same-sized crowds, different shapes: a broadcast is flat and wide, a chain is layered.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

In the picture, **One source** is Ana on the left and Ben on the right. **Depth 1** means nobody is more than one handoff from Ana. **Depth 4** means some people are four handoffs from Ben.

#### Representational: count round by round

| Handoffs from source | A: new people | B: new people |
| --- | --- | --- |
| 0 (source) | 1 | 1 |
| 1 | 30 | 2 |
| 2 | 0 | 4 |
| 3 | 0 | 8 |
| 4 | 0 | 16 |
| **Total reached** | **30** | **30** |
| Round-to-round $R$ | 30, then 0 | 2, 2, 2, 2, then 0 |

Now average over everyone, including the source. Both campaigns made 30 handoffs among 31 people: $30/31 \approx 0.97$. **The averages are identical although the shapes are opposite.** You have to look round by round and sender by sender.

#### Abstract: the three terms and the rule

- **Broadcast spread:** many people get the item *directly from one sender*.
- **Person-to-person chain:** people get it from someone who got it from someone else, and no single sender supplies much of the crowd.
- **Cascade depth:** the number of handoffs on the *longest* path from the source.

To classify a spread, ask two questions:

1. **What share got it straight from the largest one or few senders?**
2. **How many handoffs did everyone else travel?**

| Largest senders' share | Everyone else | Verdict |
| --- | --- | --- |
| Most of the crowd | Few, or only a thin tail | **Hub broadcast** |
| Small | Spread over many handoffs | **Deep chain** |
| Large | A large part also travels many handoffs, before or after the big sender | **Mix** |

There is no official cutoff percentage. These are positions along a sliding scale, so report your numbers with your verdict.

### First-Principles Mechanism & Misconceptions

#### Why the shapes behave differently

**Hubs make broadcasts cheap.** Links are very unevenly shared. A hub can reach a huge crowd with one decision to send.

**Chains need repeated success.** Every round, enough ordinary people must choose to pass the item on. If $R$ stays above 1, you get a reinforcing loop. As people lose interest or run out of friends who haven't seen it, a balancing loop pulls $R$ below 1.

**A mix is common in big cases.** Here a short chain carries an item to a big account, which then broadcasts it.

```mermaid
graph TD
    S["Source (step 0)"] --> A["Friend A (1)"]
    S --> B["Friend B (1)"]
    A --> C["Friend C (2)"]
    C --> H["Big account (3)"]
    H --> F1["Follower (4)"]
    H --> F2["Follower (4)"]
    H --> F3["Follower (4)"]
    H --> F4["Follower (4)"]
    H --> F5["Follower (4)"]
    H --> F6["Follower (4)"]
    F1 --> G["Friend of follower (5)"]
```

The depth here is 5. Yet 6 of the 11 people reached (about 55%) got it straight from the big account. The followers are four steps from the source, but they arrived through a broadcast. **Depth alone does not classify a spread.**

#### What would stop each one?

| Shape | Weak point | What stops it | What does little |
| --- | --- | --- | --- |
| Hub broadcast | The hub's choice to send | The hub not sending | Losing a few ordinary receivers |
| Branching chain | No single one | Many people not passing it on, so $R < 1$ | Losing one late passer |
| Mix | The bridge into the hub, and the hub | Blocking the bridge or the hub early, plus lower pass-on elsewhere | Acting only after the crowd has it |

Timing matters: stopping a sender cannot un-deliver what has already arrived. Where you cut matters too. In Campaign B, if one of Ben's first two friends drops out, 15 of the 30 are lost. If one person in round 4 drops out, only 1 is lost. A single-file line, where each person tells just one other, can be broken anywhere.

#### Misconception: "It got popular by passing through many hands"

> [!question] Predict  
> Across a billion cases of things being shared on Twitter, do the more popular items generally have much more chain-like shapes?

> [!check]- Answer & Why  
> **Refute:** Generally, no. Researchers found that chain-likeness was usually low and stayed low regardless of size, so popularity mostly tracked the biggest single broadcast. An earlier study of seven kinds of online sharing found that even in the largest cascades, most adoptions often happened one step from a few dominant people.  
> [pubsonline.informs.org](https://pubsonline.informs.org/doi/fpi/10.1287/mnsc.2015.2158)[microsoft](https://www.microsoft.com/en-us/research/?p=607830)  
> **Repair:** "Viral" describes popularity in everyday talk. It does not establish a route. Check for a big sender before assuming a long chain.

Why is the mistake so tempting? You usually see a rising total, not the routes. Broadcasts and chains can both produce rapid rises, so totals alone are a poor guide to how something spread. [tagteam.harvard.edu](https://tagteam.harvard.edu/hub_feeds/1983/feed_items/207033)

**Boundary condition:** deep chains do exist. Researchers studying email petitions found narrow, very deep trees running to several hundred levels. The Twitter results also come from particular platforms and years. [Inference] Private forwarding apps may produce different mixes, so measure rather than assume. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/18353985)

#### Reading incentives and limits from the shape

- **Incentive:** if a hub supplies your crowd, you gain by pleasing or paying that hub, and the hub gains leverage over you.
- **Persuasion limit:** either shape shows only *exposure*, that the item arrived. It does not show a change in factual belief, attitude, or behavior. One broadcast does not pour an opinion into millions of heads.

### Contrasting Cases

#### Worked example: a publisher built on one hub (invented)

A small recipe publisher has a hit video with 400,000 views:

| Route | Views |
| --- | --- |
| Straight from one big food page | 300,000 |
| One friend handoff after the page | 60,000 |
| Two friend handoffs after the page | 30,000 |
| Farther | 10,000 |

1. **Find the biggest sender's share:** $300{,}000 / 400{,}000 = 75\%$. This answers question 1.
2. **Check the rest:** the other 25% thins out quickly. This answers question 2.
3. **Classify:** hub broadcast with a short tail.
4. **Ask the counterfactual:** without the page's post, the downstream views probably vanish too, because they descend from it. Some people might have found the video another way.
5. **Trace the money:** assume one ad impression per view and a CPM of $5. The hit earns $400 \times 5 = \$2{,}000$ against an $800 production cost, a $1,200 profit.
6. **Stress-test it:** videos the page skips get about 20,000 views, which earns $100, a $700 loss.

If the page stops sharing, this business model can collapse. The audience was rented. The skipped videos are only a rough comparison group, since the page may pick the better videos (a confounder).

#### Three real and near-miss cases

**Deep chain: the Iraq war petition email.** Researchers rebuilt its tree from 637 copies listing nearly 20,000 signers, and about 90 percent of people in the tree had just one successor. These were many narrow trickles. Breaking one would leave others running. [news.cornell.edu](https://news.cornell.edu/index%2Ephp/node/274146)

**Mix: Kony 2012.** The video passed 100 million views across video sites in six days. One early Twitter analysis found that clusters of existing supporters in places such as Birmingham and Pittsburgh were vital to its spread. Celebrities such as Oprah and Justin Bieber were also pressed to amplify it, which proved key. [Inference] This fits a mix: a prepared base carried the video and reached toward hubs, which then broadcast it. The full tree of who got it from whom is not established by these sources. [core.ac.uk +2](https://core.ac.uk/download/45683013.pdf)

**Non-example: the same billboard.** Thousands see one roadside sign, and their posts about it climb hour by hour. Later posters did not get it from earlier posters. The sign acted as a broadcast, and timestamps alone would falsely suggest a chain.

|  | Petition | Kony 2012 | Billboard posts |
| --- | --- | --- | --- |
| Big senders important? | Not evident in the tree | Yes | The sign itself |
| Passing between people? | Very long | Yes, plus broadcasts | Not shown |
| Main lever | Many small breaks | Supporter base and hubs | The sign |

#### Your turn: a state public-diplomacy push (invented)

*Public diplomacy* means a government trying to win goodwill from people in other countries. An embassy posts a video praising its country. Of 500,000 viewers, 50,000 got it straight from the embassy, 350,000 straight from a famous footballer who reposted it, and 100,000 through friend-to-friend handoffs.

> [!question] Faded Example
>
> 1. Who is the biggest sender, and what is their share?
> 2. What is the verdict?
> 3. What would have stopped most of the spread?
> 4. Can the embassy report that 500,000 people now view its country more favorably?

> [!check]- Answer & Why
>
> 1. The footballer: $350{,}000 / 500{,}000 = 70\%$. The embassy directly supplied only 10%. The source and the most powerful sender need not be the same.
> 2. Mostly hub broadcast, with a 20% person-to-person part. "Mix leaning broadcast" is also defensible if you give the numbers. How far that 20% traveled is not stated, so you cannot give a depth.
> 3. The footballer not reposting. That removes the 350,000 and whatever descended from them.
> 4. No. Views show exposure at most. An attitude claim needs a measure of attitudes and a comparison group.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can two spreads with the same total, and the same average passes per person, need completely different actions to stop them?

> [!check]- Answer & Why  
> The average hides **who** did the passing. In a broadcast, one node makes nearly all the handoffs, so its choice controls the crowd. In a branching chain, many nodes each make a few, so no single choice controls it and pass-on must fall widely. Round-by-round counts and sender shares reveal the difference.

> [!question] 2. Discrimination  
> Classify each one.  
> **A.** 95% of 200,000 readers got a story from one news app alert. One thread of forwards runs 40 handoffs deep.  
> **B.** No account directly supplied more than 1% of readers. Half of them were at least 6 handoffs from the start.  
> **C.** A message passed through 5 private forwards to a radio host, whose show supplied 60% of all who ever received it. Another 35% got it through long forwarding after the show.

> [!check]- Answer & Why  
> **A: Hub broadcast.** Depth 40 comes from one thin thread and says little about the crowd.  
> **B: Deep chain.** No sender dominates, and many people traveled far.  
> **C: Mix.** A chain built the bridge, a hub broadcast, and further chains carried it on.

> [!question] 3. Novel transfer: a platform controversy  
> A false rumor that a bank is failing is spreading. A platform announces it will suspend the five biggest accounts involved. Those five directly supplied 4% of recipients, and the typical recipient is 7 handoffs from the source. What do you predict, and what else would you check?

> [!check]- Answer & Why  
> Expect **limited effect**. This looks chain-like, and direct hub supply is small. Slowing it requires many passers to stop, pushing $R$ below 1.  
> Check how many people sit *downstream* of those five. If they were early bridges, their total influence could far exceed 4%. Also check timing, because suspension cannot un-send earlier messages.

> [!question] 4. Spiral link: Kony 2012  
> A classmate says, "Kony got 100 million views because ordinary people passed it one to the next." The campaign's organizers reportedly counted about 66,000 views on day one and over 9 million the next, as Oprah began promoting it. How do you respond?

> [!check]- Answer & Why  
> Ordinary supporters mattered, but "one to the next" is incomplete. Pew relayed that jump from the organizers' figures and linked its timing to Oprah's publicity, which points to a large broadcast component.  
> Timing does not prove the whole jump was hers, since other promotion was happening at once. You would want to know what share arrived directly from each large sender and how far the rest traveled. Views are also not unique people, and they are not proof of persuasion or action. [pewresearch](https://www.pewresearch.org/internet/2012/03/15/the-viral-kony-2012-video-2/markdown)

### Retention Anchors

**Primitives**

- **Broadcast spread:** many receive directly from one sender.
- **Person-to-person chain:** receivers become senders, round after round.
- **Cascade depth:** handoffs on the longest path from the source.

**Causal edges**

- Hub sends → large crowd in one step → the hub's choice is the weak point.
- $R > 1$ over many rounds → a chain grows → stopping it requires pass-on to fall widely.
- Chain reaches a hub → broadcast burst → mixed shape.
- Audience depends on one hub → hub stops sending → revenue can collapse.

**Refuted**

- "Popular means passed through many hands." Check the biggest senders first.
- "Fast growth proves a chain." Totals over time do not show routes.
- "Great depth means chain." One thin thread can mislead.
- "Big reach means minds changed." Reach shows exposure at most.
