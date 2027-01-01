## When the Score Becomes the Target

[Inference] This unit is partly unverified as a whole, because it combines sourced cases with invented examples and reasoned predictions. Tags mark the inferences and inventions, and citations mark the sourced claims.

### Advance Organizer

**Where you are:** Chapter 3, *Platforms as Editors*. In the last unit you wrote a ranking rule and used it to sort a set of posts that stayed the same. Here the posts stop staying the same, because the people making them can react to your rule.

**What you need first:**

- **Follow the Incentive:** people and organizations tend to do more of what gets them money or other things they want.
- **Loops:** a reinforcing loop feeds its own growth, a balancing loop pushes back, and a delay means the effect arrives later.
- **Ranking score:** multiply each predicted action's chance by its weight, then add the results.

One plain word to add: **supply** means the mix of posts that exist and are available to be ranked.

> [!question] Entry Prediction  
> A video app starts giving comments a very large weight in its ranking score. A cooking creator's videos get many likes but few comments. Nothing else changes. What will be different on this app six months later?

> [!check]- Answer & Why  
> [Inference] The order of posts will change first. Later, the posts themselves are likely to change too. The creator may start ending videos with "Which would you choose? Tell me below," or switch to dishes people argue about. This happens because comments now bring reach, and the creator wants reach.
>
> If you predicted only a new order, hold on to that answer. It is the idea this unit tests.

### Intuition to Formalism

#### Concrete: a publisher watching the score

LittleThings was a publisher of feel-good stories that relied heavily on Facebook. Its team reportedly met every day about how to handle Facebook's ranking changes. [newswhip](https://www.newswhip.com/2018/03/littlethings-farewell/)

In January 2018, Facebook announced it would put posts from friends and family ahead of posts from publishers and businesses. In February, LittleThings shut down. Its leaders said organic traffic (visits it had not paid for) fell 75 percent. [shorensteincenter](https://shorensteincenter.org/facebook-friends/)[niemanlab](https://niemanlab.org/2018/02/for-social-publisher-littlethings-facebooks-prioritization-of-friends-family-content-over-publishers-was-the-last-straw)

[Inference] That is the company's own explanation, and it does not rule out other causes. It does show how closely a business can tie what it makes to what a score rewards.

#### What other makers did

Facebook said its goal was to favor posts that got people interacting, especially friends and family talking. Internal memos reported by *The Wall Street Journal* described a side result: publishers and political parties were shifting their posts toward outrage and sensationalism (making things sound more shocking). Those posts drew many comments and reactions, which brought success on Facebook. [Facebook defends 2018 algorithm changes, blames 'partisan divisions' on history +2](https://www.foxbusiness.com/technology/facebook-defends-2018-algorithm-change-partisan-divisions)

#### Three ideas, named

| Idea | Plain meaning | In this case |
| --- | --- | --- |
| **Proxy metric** | Something countable that stands in for something you want but cannot count directly | Comments and reactions standing in for "meaningful interaction" |
| **Goodhart's law** | Once the stand-in becomes the target, people find ways to raise it without raising the real thing | [Inference] An angry pile-on raises comments without being a meaningful exchange |
| **Creator adaptation loop** | Score rewards something, makers notice, makers change what they make, supply shifts | Publishers and parties rewriting their posts |

Goodhart's law is named for economist Charles Goodhart, who wrote about money policy in 1975. Anthropologist Marilyn Strathern later broadened it into the popular wording used today. [centralbanking](https://www.centralbanking.com/7807336)

#### Worked example with numbers

[Speculation] This is an invented example. The weights are: like = 1, comment = 30.

| Post | Chance of like | Chance of comment | Score |
| --- | --- | --- | --- |
| A: careful explainer | 0.10 | 0.01 | 0.10 + 0.30 = **0.40** |
| B: "Team A or Team B? Comment!" | 0.04 | 0.05 | 0.04 + 1.50 = **1.54** |

**Step 1: Score today's posts.** B scores almost four times higher. *Why it matters:* B gets shown more, even though fewer people like it.

**Step 2: Makers notice.** [Inference] They do not need to see the formula. *Why:* they can see which of their posts travel, and copy what works.

**Step 3: Supply shifts.** Suppose 20 of every 100 posts were B-style at first, and months later 60 of 100 are. That is a rise of 40 percentage points. *Why it matters:* the ranker now chooses from a different pile.

**Step 4: Check the proxy against the real goal.**

| Per 100 posts | Before | After |
| --- | --- | --- |
| Total comments (proxy) | 200 | 600 |
| Comments that are real discussion (goal) | 100 | 90 |
| Share that is real discussion | 50% | 15% |

The proxy tripled while the goal slightly fell. Someone watching only comments would think things had greatly improved. That is Goodhart's law at work.

#### The loop

[Inference] This diagram is a model of the mechanism, not a measurement.

```mermaid
flowchart TD
    A[Score rewards a proxy metric] --> B[Some kinds of post get more reach]
    B --> C[Makers notice what travels]
    C -->|delay| D[Makers change what they make]
    D --> E[Supply shifts]
    E -->|ranker picks from new supply| B
    D --> F[Proxy rises faster than the real goal]
    F -->|possible balancing loop| G[Audiences tire or platform changes the score]
    G -->|pushes back| A
```

#### The abstract rule

> **If reach depends on a score, and makers depend on reach, the score influences what gets made as well as what gets seen.**

#### Faded example: your turn

> [!question] Finish the analysis  
> [Speculation] Invented example. An app weighs like = 1 and reshare = 5. A news explainer has a 0.08 chance of a like and 0.01 of a reshare. A shock headline has 0.05 and 0.06. The app says it wants to spread "news people find worth passing on."
>
> 1. What are the two scores?
> 2. What will outlets that rely on this app probably make more of?
> 3. What is the proxy, and what is the real goal?

> [!check]- Answer & Why
>
> 1. Explainer: 0.08 + (5 × 0.01) = **0.13**. Shock headline: 0.05 + (5 × 0.06) = **0.35**.
> 2. [Inference] More shock headlines, because they earn more reach and these outlets need reach.
> 3. The proxy is reshares. The real goal is news worth passing on. A person can reshare something because it alarmed them, even if it was thin or wrong, so the two can separate.

### First-Principles Mechanism & Misconceptions

#### Why the loop happens

[Inference] Four links have to hold:

1. **Reach is worth something.** It brings ad impressions, subscribers, donors or political attention.
2. **Makers get feedback.** They can see what traveled.
3. **Changing is affordable.** A new headline style is cheap, while a new investigation is costly.
4. **The proxy has a shortcut.** Some way of raising the number is easier than delivering the real thing.

[Inference] Supply can also shift when no one changes their style. Makers who already fit the score grow, and those who do not may shrink or quit. The mix changes either way.

#### Where the prediction weakens

- [Inference] Makers with a **rented audience** (reached only through the platform) are likely to adapt more than makers with an **owned audience** (such as their own email list).
- [Inference] Some makers refuse to change because of professional standards, a funder's wishes or their own taste.
- [Inference] A score is one influence among several. This unit does not show that ranking alone causes political division.
- [Inference] More posts of one kind means more possible **exposure**. It does not show that anyone's **belief**, **attitude** or **behavior** changed.

#### Misconception check

> [!question] Predict  
> A friend says: "Ranking only sorts posts that already exist. It can't change what gets made." What evidence would count against this?

> [!check]- Answer & Why  
> You would want makers changing their output after a rule changed, ideally set against a **comparison group** of similar makers whose situation did not change.

**Refute.** The Facebook memos report makers changing their posts. NPR's account of that reporting includes a Polish political party saying it had to post more negative content to get engagement after the change. [NPR](https://www.npr.org/transcripts/1043294730)

Those reports are not a controlled test. Facebook also argued that some political divisions had been growing for decades, long before Facebook. [NBC News](https://www.nbcnews.com/tech/social-media/facebooks-2018-algorithm-change-boosted-local-gop-groups-research-find-rcna27503)

A study by economist Anna Kerkhof adds a comparison group, though it concerns a **payment rule** rather than a ranking score. YouTube made more ad breaks possible for longer videos. Kerkhof compared creators who gained that option with creators whose ad options stayed the same. She found the extra ad breaks led creators to make their content more distinct from one another's. The change in supply is not always toward something worse. [cesifo](https://www.cesifo.org/sites/default/files/events/2021/ed21_Kerkhof.pdf)[gwern](https://www.gwern.net/docs/www/www.econstor.eu/5d530da6001bd083158d87db0a1c932d3efed566.pdf)

**Repair.** A ranking rule does two jobs: it sorts today's posts, and it can shape tomorrow's.

### Contrasting Cases

**Case 1, a ranking rule:** Facebook in 2018, above. The reward was reach.

**Case 2, a payment rule:** TikTok launched a program in 2023 to pay more for videos over one minute. Its 2024 successor, Creator Rewards, pays only for videos longer than a minute. [Inference] Length can act as a proxy for substance, and a creator could meet it by stretching a 30-second idea. I cannot verify how many creators do this. [Engadget](https://www.engadget.com/tiktok-to-creators-make-longer-videos-get-paid-055013923.html?src=rss)

**Non-example:** [Speculation] A big storm hits, and creators post far more about flooding while the ranking rule stays the same.

| Question | Case 1 | Case 2 | Non-example |
| --- | --- | --- | --- |
| Did supply change, or could it? | Reported change | [Inference] Could | Yes |
| What prompted it? | A change in what earns reach | A condition for earning money | An event in the world |
| Is it score or reward adaptation? | Yes | [Inference] Yes, if creators respond | No |

The lesson from the non-example: a change in supply is not enough. Ask what would have been made **without** the new reward, which is the counterfactual.

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain in order how a ranking score can change supply. Where does Goodhart's law enter?

> [!check]- Answer & Why  
> [Inference] The score rewards a proxy. Some posts get more reach. Makers notice, then after a delay they change what they make. Supply shifts, and the ranker picks from the new mix. Goodhart's law enters when makers find ways to raise the proxy without delivering the real goal, so the number stops telling you what it used to.

> [!question] 2. Discrimination  
> [Speculation] Which is the clearer sign of creator adaptation?  
> (a) On Monday an app changes its score, and on Monday afternoon an old post jumps to the top.  
> (b) Over three months after that change, many makers start ending posts with a request to comment.

> [!check]- Answer & Why  
> **(b).** In (a) the post already existed, so only the sorting changed. In (b) makers are producing something different, after a delay, in a way that fits the new score. [Inference] To be more confident, compare with similar makers on an app that did not change its score.

> [!question] 3. Transfer to a new case  
> [Speculation] A government's tourism and culture office judges its overseas social media team by total video views. Within a year, most of its videos are cute animal clips with a flag in the corner. Officials report that "interest in our country has soared." Diagnose this.

> [!check]- Answer & Why
>
> - **Proxy:** views.
> - **Real goal:** [Inference] interest in, or better attitudes toward, the country.
> - **Adaptation:** the team made what raised views. Here the target was set by the team's employer, and the app's score determines which clips earn those views.
> - **Goodhart:** [Inference] views can soar while viewers learn nothing about the country.
> - **Persuasion limit:** a view shows possible exposure only. To claim attitudes changed, you would need evidence such as surveys with a comparison group.

> [!question] 4. Spiral link: *Who Pays Shapes What Gets Made*  
> [Speculation] Two science writers post on the same app. One earns from ad views there. The other earns from subscribers on her own email list. The score starts rewarding heated arguments. Who is more likely to adapt, and why might the other still do so?

> [!check]- Answer & Why  
> [Inference] The ad-funded writer is more likely to adapt, because her income moves directly with reach. The subscription writer is paid by people who chose her work, so chasing arguments could cost her subscribers. She may still adapt somewhat if the app is where she finds **new** subscribers.

### Retention Anchors

**Primitives**

- **Proxy metric:** a countable stand-in for a real goal.
- **Goodhart's law:** targeting the stand-in weakens its link to the goal.
- **Creator adaptation loop:** reward, notice, change, new supply.

**Causal edges** [Inference]

- Score → reach → maker behavior → supply → what the ranker can choose from.
- Greater dependence on reach → stronger pressure to adapt.
- Cheap shortcut to the proxy → bigger gap between number and goal.

**Refuted or limited claims**

- "Ranking only sorts." It can also shape what gets made.
- "The number went up, so the goal was met." Check the goal separately.
- "Every change in supply is caused by the score." Ask about the counterfactual.
- "More of a message means people were persuaded." Exposure is only the first step.
