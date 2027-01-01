## Clicks Versus Wishes

### Advance Organizer

You are in Chapter 3, **Platforms as Editors**. In *Write the Ranking Rule Yourself*, you built a score that multiplies each predicted action by a signal weight and adds the results. This unit asks what that score misses when people **react to** something they would not **ask for**.

From *States, Parties, and Issues*: a party is a team competing to run the government, and a policy issue is a question about what government should do.

Two new ideas:

- **Out-group hostility content** is a post that attacks, mocks or shows contempt for people on "the other side." The *out-group* is "them." The *in-group* is "us."
- **Engagement vs stated preference** is the difference between what you *do* (like, comment, reshare) and what you *say you want to see* when asked.

> [!question] Entry Prediction  
> A platform ranks posts by predicted reactions. Compare its picks with a plain newest-first feed from the same followed accounts. For **political** posts, will users say they want the ranked picks **more**, **about the same** or **less**? Commit to an answer and one reason.

> [!check]- Answer & Why  
> In one study of Twitter, **less**. Political posts chosen by the engagement ranking were valued lower than those in the newest-first feed, although posts overall were rated slightly higher.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC11894805/)  
> A reaction shows that a post moved you to act. It does not show that you wanted to meet it.

### Intuition to Formalism

#### A concrete case: Facebook changes its score

In 2018, Facebook changed its feed around a score called "Meaningful Social Interactions." Its stated aim was to favor posts that started conversations, especially among family and friends. [CBS News](https://www.cbsnews.com/news/facebook-algorithm-news-feed-conservatives-liberals-india)[foxbusiness](https://www.foxbusiness.com/technology/facebook-defends-2018-algorithm-change-partisan-divisions)

Internal documents later reported by journalists describe a side effect. Company researchers found that publishers and political parties were shifting their posts toward outrage and sensationalism, because those drew comments and reactions. [congress](https://www.congress.gov/117/meeting/house/114268/documents/HHRG-117-IF16-20211201-SD012.pdf)

According to one book on the leaked research, comments counted 15 times as much as a like and emoji reactions five times. It also reports that parties in Poland and Spain said they had moved from an even mix of positive and negative posts to mostly negative ones. [lawfaremedia](https://www.lawfaremedia.org/article/a-gumshoe-reporter's-revealing-behind-the-scenes-look-at-facebook)

Notice who adapted. The platform (carrier) changed a rule, and outlets and parties (makers) changed what they made. Facebook disputed the broader charge, noting that partisan divisions had been growing since long before social platforms. [biznews](https://www.biznews.com/undictated/2021/09/16/facebook-rewarding-outrage)

#### Worked example: two posts, two rankings

The numbers below are **invented** for teaching. The weights are loosely based on the reported ones.

- **Post A:** "Here is how the new bus budget changes your route."
- **Post B:** "Only Blue Party fools could support this bus budget."

| Per 1,000 viewers | Weight | Post A | Post B |
| --- | --- | --- | --- |
| Likes | 1 | 60 | 30 |
| Angry reactions | 5 | 2 | 40 |
| Comments | 15 | 5 | 30 |

**Step 1: Count raw reactions.** A gets 60 + 2 + 5 = 67. B gets 100.  
*Why:* this is the "popularity" a dashboard might report.

**Step 2: Apply the ranking rule.**

- A: (60 × 1) + (2 × 5) + (5 × 15) = **145**
- B: (30 × 1) + (40 × 5) + (30 × 15) = **680**

*Why:* the feed orders posts by weighted score. B scores about 4.7 times as high (680 ÷ 145).

**Step 3: Ask 100 viewers, "Do you want more posts like this?"**

| Answer | Post A | Post B |
| --- | --- | --- |
| Yes | 55 | 20 |
| Unsure | 30 | 20 |
| No | 15 | 60 |
| **Yes minus No** | **+40 points** | **−40 points** |

*Why:* this measures a wish, which the reaction counts never asked about.

**Step 4: Compare the order.** The reaction score puts B first. The stated answers put A first. The two rankings have flipped.

#### Faded example: you change the weights

> [!question] Finish the calculation
>
> 1. Set the angry weight to **0** and keep the others. Which post ranks first?
> 2. Now also set the comment weight to **1**. Which ranks first?

> [!check]- Answer & Why
>
> 1. A = 60 + 0 + 75 = **135**. B = 30 + 0 + 450 = **480**. B still wins, because hostile posts can also draw arguments in the comments.
> 2. A = 60 + 0 + 5 = **65**. B = 30 + 0 + 30 = **60**. A now narrowly wins.
>
> Removing one visibly angry signal may not be enough. You have to ask which *other* signals carry the same behavior.

In the real case, Facebook lowered the weight of the angry reaction in stages, reaching zero in September 2020. [CBS News](https://www.cbsnews.com/news/facebook-algorithm-news-feed-conservatives-liberals-india)

#### The loop that widens the gap

```mermaid
flowchart TD
    A["Score rewards reactions"] --> B["Hostile posts rank higher"]
    B --> C["Makers see hostility wins reach"]
    C -->|"Creator adaptation"| D["Makers post more hostility"]
    D -->|"Reinforcing loop"| B
    B --> E["Viewers meet more of what they say they want less"]
    S["Stated wishes"] -.->|"Missing from the score"| A
```

The ranking first **selects** from existing posts. Over time, it can also change **what gets made**. Viewers' stated wishes do not slow the loop if the score never receives them.

#### The general rule

For a post $p$:

$$
\text{score}(p)=\sum_s w_s \times r_s(p)
$$

Here $\sum$ means "add up," $w_s$ is the weight for reaction $s$, and $r_s(p)$ is the predicted rate of that reaction.

Reaction ranking widens the gap when all three of these hold:

1. Hostile posts draw more of certain reactions.
2. The weights on those reactions are large enough to lift those posts.
3. Viewers say they want those posts less than the posts being pushed down.

If any condition fails, do not assume the gap is widening.

### First-Principles Mechanism & Misconceptions

#### Why doing and wishing can part ways

A reaction is often quick and made in the moment. A stated preference asks you to step back and judge. A comment can also mean "This is wrong," "How dare you" or "Stop posting this," yet a simple comment count adds all three as one more comment each.

`[Inference]` Group loyalty may add to this. An attack on your side invites defense, and an attack on the other side invites cheering.

The pattern appears in real data. A study of about 2.7 million posts from news outlets and US members of Congress found that posts about the out-group were shared about twice as often as posts about the in-group. Each out-group term went with 67% higher odds of a share. [mediawell.ssrc.org](https://mediawell.ssrc.org/?p=510230)

*Odds* means shares divided by non-shares. If 100 of 1,000 viewers share, the odds are 100 ÷ 900. Raising those odds by 67% gives roughly 156 shares per 1,000, not 167. This is an illustration, and the study shows an association without random assignment. It also counted words about the out-group, which is not identical to labeling every such post hostile.

A second study adds the wish side. With 806 Twitter users in February 2023, researchers found that engagement ranking, compared with newest-first, boosted emotional, out-group hostile posts that users said made them feel worse about the other side. [arxiv](https://arxiv.org/html/2305.16941v6)[arxiv](https://arxiv.org/pdf/2305.16941.pdf)

#### Predict → Refute → Repair

> [!question] Predict  
> A company reports: "Comments doubled, so users value our new feed more." What does the number establish, and what does it leave open?

> [!check]- Answer & Why  
> **It establishes** that more commenting happened, assuming the count is accurate. Check the *rate* too, since more views alone can double a count.
>
> **Refute:** it does not establish value. Comments can be complaints or fights, and ranked political posts in the Twitter study were wanted *less*.
>
> **Repair:** "Engagement shows what people reacted to. To learn what they want, ask them, and compare the answers across feeds."

#### Boundaries: do not overcorrect

- Engagement is not worthless. People often comment on things they love.
- Stated preference is not a perfect measure of value. Survey answers can differ from what people later do.
- Wishes can have their own side effect. In the Twitter study, a simulated wish-based ranking reduced hostility, but mainly by dropping posts from the other side and attacks on the reader's own side. Hostility aimed at the other side stayed at about the same share. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC11894805/)

So "show people what they say they want" may reduce one problem while feeding another.

#### Persuasion limits: three more claims to reject

**"Seeing propaganda brainwashes people, like an injection."** A study of Russia's Internet Research Agency accounts on Twitter in 2016 found no evidence of a meaningful link between exposure and changes in attitudes, polarization or voting. Exposure is not persuasion. This one study does not show that all campaigns are harmless. [theregister](https://www.theregister.com/2023/01/10/russian_election_meddling_us)

**"A fact-check will flip a partisan."** In experiments on claims by Donald Trump in 2016, fact-checks made factual beliefs more accurate, including among his supporters, with no measurable change in attitudes toward him. Correcting a factual belief can work without changing partisan loyalty. [papers.ssrn.com](https://papers.ssrn.com/abstract=2995128)

**"The ranking algorithm is the only cause of polarization."** Here *polarization* includes how strongly each side dislikes the other. When researchers switched Facebook and Instagram users to newest-first for three months in 2020, that dislike and other key attitudes did not change significantly. Ranking can strongly change what people *see* without measurably changing what they *feel* in that period. This also does not prove ranking never matters, especially through slower changes in what makers produce. [iddp.gwu.edu](https://iddp.gwu.edu/node/4671)

### Contrasting Cases

| Case | What happened | Hostility content? | What you can diagnose |
| --- | --- | --- | --- |
| **Facebook's 2018 score** | A platform rule rewarded interaction, and some makers adapted | Often reported | Incentive drift through weights and creator adaptation |
| **Internet Research Agency, 2016** | A Russia-linked operation posted through deceptive accounts | Used in part | Orchestrated seeding. Reach alone does not show persuasion |
| **Lost-dog post** (non-example) | Many comments and reshares as neighbors help search | No | High engagement that people may well want |

The influence campaign and the platform rule are different causes. A campaign **supplies** content on purpose. A ranking rule **selects** content, even with no political aim. One can ride on the other, but evidence for one is not evidence for the other.

The study of exposure also found it highly concentrated, with 1% of users receiving 70% of it. A large total can hide a narrow reach. [phys](https://phys.org/news/2023-01-exposure-russian-twitter-campaigns-presidential.pdf)

Now compare two sentences about one policy:

- "This bus budget cuts Route 8 and will strand night workers." This is sharp **policy criticism**.
- "People who back this budget are heartless parasites." This is **out-group hostility**.

The test is not whether a post is negative. Ask whether it directs attack or contempt at people in a rival group.

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Recall the mechanism  
> Explain how a score with no political aim can increase hostile posting.

> [!check]- Answer & Why  
> It weights reactions. If hostile posts draw more of them, they rank higher and reach more people. Makers notice and produce more, which gives the ranking more hostile posts to select. Stated wishes cannot restrain this loop if they are not in the score.

> [!question] 2. Discriminate  
> Which of these is out-group hostility content?  
> a) "The Green Party's tax plan will raise rents."  
> b) "Green voters are too stupid to count."  
> c) "I'm furious that my train was cancelled."

> [!check]- Answer & Why  
> **Only b.** It expresses contempt for members of a rival group. Statement a criticizes a policy, and c is anger with no rival group as its target. Negative, angry and hostile to an out-group are different things. Statement a could also be false, which is a separate question.

> [!question] 3. Transfer to a new controversy  
> A foreign ministry uses several openly labeled accounts for a public-diplomacy push, which means trying to win over people abroad. Its videos mock another country's citizens. On a video app, comments rise from 20 to 28 per 1,000 views. The share of surveyed viewers wanting more falls from 50% to 42%.
>
> Calculate both changes. Then diagnose the distribution incentive and the persuasion limits.

> [!check]- Answer & Why  
> **Changes:** comments rose by 8 per 1,000, which is **40%** (8 ÷ 20). Wanting more fell by **8 percentage points**, which is a 16% relative drop (8 ÷ 50).
>
> **Incentive:** if the app's score rewards comments, mockery may gain reach, and the ministry has a reason to make more of it.
>
> **Limits:** comments may come from angry targets. Neither number shows a change in attitude or behavior. Open labels tell you who is speaking, not whether anyone was persuaded.
>
> **Still needed:** the comparison behind each change (ideally random assignment), what the comments say, who saw the videos, and attitude measures before and after.

> [!question] 4. Spiral link: formats and built-in nominations  
> Earlier you studied friction, participation formats and built-in nominations. An app adds a one-tap "duet and dunk" button, then invites users to tag a rival to answer. What changes?

> [!check]- Answer & Why  
> The button is a platform affordance that lowers sharing friction. The format tells users how to join, and the tag nominates the next participant. Together they can raise R. If R stays above 1, each generation tends to be larger than the last.
>
> Ranking can add reach on top. Measure these separately: a hostile format could spread through tags even in a newest-first feed.

### Retention Anchors

**Primitives**

- **Out-group hostility content:** attack or contempt aimed at "them."
- **Engagement:** what people did.
- **Stated preference:** what people say they want.

**Causal edges**

- Reaction weights → ranking order → reach.
- Reach rewards → creator adaptation → more of the rewarded content.
- Hostility draws reactions + viewers want it less + reactions carry weight → a wider gap.

**Refuted misconceptions**

- High engagement does not prove users value content.
- Exposure does not automatically persuade.
- A corrected fact does not necessarily change a partisan attitude.
- Ranking is not the sole driver of polarization.

**Diagnostic question:** *What reaction is rewarded, do people say they want what it lifts, and what evidence shows that anyone's mind or behavior changed?*
