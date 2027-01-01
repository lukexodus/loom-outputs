## Write the Ranking Rule Yourself

### Advance Organizer

**Goal.** You will build a three-signal score by hand, rank a small feed, then change one number and predict which posts move up.

**Two refreshers.**

- **Counts, shares, and base rates (ch00.it03):** when audiences differ in size, compare rates such as "per 1,000 viewers", not raw counts.
- **The Meaningful-Interactions Change (ch03.it01):** Facebook changed what its feed favored, and what reached people changed with it.

**Use this procedure when** someone says "the algorithm pushed this" or "the platform buried us", and you need to ask what the feed was rewarding.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Predicted action** | The platform's guess, made before you see a post, about whether you will do something with it |
| **Signal weight** | The points the platform gives to each kind of action |
| **Ranking score** | The weighted total used to put posts in order |

We write each predicted action as a per-thousand figure. "Likes: 20" means that out of 1,000 viewers like you, about 20 are expected to like the post. "Reshare" means pressing the share button.

Here are three invented posts in one student's feed.

| Post | Predicted likes | Predicted comments | Predicted reshares |
| --- | --- | --- | --- |
| **A:** City advisory: water will be cut off tomorrow | 20 | 4 | 6 |
| **B:** Friend's graduation photo | 120 | 15 | 1 |
| **C:** Unverified video: "New ID fee for all students" | 30 | 40 | 5 |

> [!question] Entry Prediction  
> A rule gives 1 point per like, 10 per comment, and 20 per reshare. Which post lands on top? At what step does the rule check whether the video's claim is true?

> [!check]- Answer & Why  
> **C lands on top**, mostly because it is expected to draw many comments, and comments are worth 10 points each.
>
> **No step checks truth.** The inputs are expected actions and points. An urgent, accurate advisory can rank below an unverified claim.

### Conceptual Why + Worked Example

#### Why a rule is needed at all

Post B beats A on likes. Post A beats B on reshares. Which is "better"? The three numbers alone cannot say. Someone has to decide how much a reshare is worth compared with a like, and that decision is the set of signal weights.

$$
\text{score} = (\text{like weight} \times \text{likes}) + (\text{comment weight} \times \text{comments}) + (\text{reshare weight} \times \text{reshares})
$$

Here "likes", "comments" and "reshares" mean the **predicted** figures.

- **Multiply** so that each action counts according to both how likely it is and how much the rule values it.
- **Add** so that each post gets one number.
- **Sort** from high to low, because a feed has to show something first.

```mermaid
flowchart TD
    V["This viewer and this post"] --> P["Predicted actions per 1,000:<br/>like, comment, reshare"]
    W["Signal weights<br/>chosen by the platform"] --> M["Multiply each pair, then add"]
    P --> M
    M --> S["Ranking score"]
    S --> O["Sort: highest first"]
    O --> E["Better chance of exposure"]
    T["Is the claim true or important?"] -. "not an input to this sum" .-> M
```

#### Worked example, Rule 1: like 1, comment 10, reshare 20

**Step 1. Write the predictions.** Use the table above. These are rates, so the posts can be compared even if different numbers of people have seen them.

**Step 2. Fix the weights before ranking.** Like = 1, comment = 10, reshare = 20. This rule treats a comment as worth ten likes. That is a choice, not a law of nature.

**Step 3. Multiply and add.**

| Post | Like points | Comment points | Reshare points | Score |
| --- | --- | --- | --- | --- |
| A: advisory | 20 × 1 = 20 | 4 × 10 = 40 | 6 × 20 = 120 | **180** |
| B: photo | 120 × 1 = 120 | 15 × 10 = 150 | 1 × 20 = 20 | **290** |
| C: video | 30 × 1 = 30 | 40 × 10 = 400 | 5 × 20 = 100 | **530** |

**Step 4. Sort.** C, then B, then A.

#### Change one weight: reshare goes from 20 to 100

**Predict before recalculating.** Only the reshare points change, so each post gains:

$$
\text{gain} = (\text{new weight} - \text{old weight}) \times \text{predicted reshares}
$$

| Post | Gain | New score |
| --- | --- | --- |
| A: advisory | 80 × 6 = 480 | 180 + 480 = **660** |
| B: photo | 80 × 1 = 80 | 290 + 80 = **370** |
| C: video | 80 × 5 = 400 | 530 + 400 = **930** |

The new order is **C, A, B**. Every score went up, but only position matters. A passed B because A gained far more. C stayed first because it also has many predicted reshares.

#### Same predictions, three different feeds

| Rule (like, comment, reshare) | Order |
| --- | --- |
| Likes only (1, 0, 0) | B, C, A |
| Rule 1 (1, 10, 20) | C, B, A |
| Reshare-heavy (1, 10, 100) | C, A, B |

The viewer's predicted behavior is identical in all three rows. The order differs because the rule differs. A feed uses guesses about you, **and** it makes choices of its own.

#### Where this appears in real platforms

- In Facebook's 2018 system, as reported from internal documents, a like counted 1 point, a reaction or a reshare without added text 5, and a significant comment or reshare 30. [flowjournal](https://flowjournal.org/?p=48958)
- Facebook later changed individual weights. By the end of 2020 the angry reaction counted for zero. [Techdirt](https://www.techdirt.com/tag/reactions/)
- X's published feed code follows the same basic logic, with many more signals. Its weights multiply the predicted chance of each action, not the raw totals a post has collected. [github](https://github.com/xai-org/x-algorithm)

### Faded Example

**Rule: like 1, comment 5, reshare 10.** Fill in the blanks.

| Post | Predicted likes, comments, reshares | Working | Score |
| --- | --- | --- | --- |
| D: Transport strike notice | 30, 10, 12 | (30 × 1) + (10 × 5) + (12 × 10) | **200** |
| E: Cat video | 150, 8, 4 | (150 × 1) + (8 × __) + (4 × __) | __ |
| F: "Which dish is better?" poll | 40, 50, 2 | __ | __ |

> [!question] Fill the gaps, then change a weight
>
> 1. Finish E and F, then rank D, E and F.
> 2. The comment weight drops from 5 to 1. **Before recalculating**, say which post loses the most.
> 3. Give the new scores and order.

> [!check]- Answer & Why  
> **1.** E = 150 + 40 + 40 = **230**. F = 40 + 250 + 20 = **310**. The order is **F, E, D**.
>
> **2.** F loses the most, because it has the most predicted comments. Each post changes by (1 − 5) × comments: D loses 40, E loses 32, F loses 200.
>
> **3.** D = **160**, E = **198**, F = **110**. The order is **E, D, F**.
>
> F fell from first to last although nothing about the post or the predictions changed.

### Boundary Conditions & Failure Modes

#### When the toy rule is too simple

**Some weights are negative.** A platform can subtract points for predicted "hide this" or "report" actions. Suppose that under Rule 1, post C also has 8 predicted hides per 1,000, each weighted at −50, while A and B have none. C becomes 530 − 400 = **130** and drops from first to last.

**A weight is not an exchange rate between real clicks.** It multiplies a predicted chance. A very large negative weight on a very rare action may have only a modest effect, so X's own documentation warns against reading it as one report wiping out hundreds of likes. [github](https://github.com/xai-org/x-algorithm)

**Predictions differ by viewer and can be wrong.** The same post can rank first for you and far down for your classmate.

**The sum may not be the whole system.** A platform can apply other rules that remove or reorder posts. A hand calculation explains one mechanism, not everything on your screen.

#### What a high score does not tell you

| Tempting claim | Better reading |
| --- | --- |
| "It ranked first, so it is true or important." | It scored highest on expected actions under these weights. |
| "It ranked first, so it brainwashed people." | A high rank improves the chance of exposure. Factual belief, attitude and behavior are separate steps. |
| "Attach a fact-check and partisans will switch sides." | A correction may improve factual belief while leaving attitude largely unchanged. |
| "Ranking is what causes polarization." | Ranking changes what people see, but that alone does not show it changes how hostile they feel toward the other side. |

**Evidence on that last row.** In a 2020 US election experiment, consenting Facebook and Instagram users were randomly assigned to newest-first feeds or left on ranked ones. What they saw changed substantially, yet over three months polarization and key political attitudes did not measurably shift. [mediawell.ssrc.org](https://mediawell.ssrc.org/?p=510090)

This does not show that ranking never matters. It covers one country, two platforms and a short, unusual period. A later critique also argues that temporary emergency changes to Facebook's ranked feed complicate the comparison. [arxiv](https://www.arxiv.org/pdf/2409.18393)

Newest-first is also a rule. It orders by time instead of by a score.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **Rule: like 1, comment 15, reshare 5.**
>
| Post | Likes | Comments | Reshares |
| --- | --- | --- | --- |
| G: Embassy scholarship video | 80 | 2 | 20 |
| H: Political argument post | 10 | 30 | 3 |
| I: Weather bulletin | 40 | 6 | 30 |
>
> 1. Score and rank the three posts.
> 2. The reshare weight rises to 25. Predict which post gains most, then give the new order.

> [!check]- Answer & Why  
> **1.** G = 80 + 30 + 100 = **210**. H = 10 + 450 + 15 = **475**. I = 40 + 90 + 150 = **280**. The order is **H, I, G**.
>
> **2.** The weight rose by 20, so the gains are G: 20 × 20 = 400, H: 20 × 3 = 60, I: 20 × 30 = 600. **I gains most.**
>
> New scores are G = **610**, H = **535**, I = **880**. The order is **I, G, H**. H falls to last without losing a point, because the others gained more.

> [!question] Transfer: a public-diplomacy complaint  
> A foreign ministry's culture video has 90 predicted likes and 2 predicted comments per 1,000. A competing post has 30 likes and 12 comments. The platform raises the comment weight from 2 to 10, keeping the like weight at 1. Reshare points are equal for both, so ignore them.
>
> The ministry's video drops below the other post. A spokesperson says, "The platform judged our video false, and audiences have turned against us." Assess both claims.

> [!check]- Answer & Why
>
|  | Ministry video | Other post |
| --- | --- | --- |
| Comment weight 2 | 90 + 4 = **94** | 30 + 24 = **54** |
| Comment weight 10 | 90 + 20 = **110** | 30 + 120 = **150** |
>
> **"Judged false" does not follow.** Truth is not an input to this score.
>
> **"Audiences turned against us" does not follow either.** The predicted actions are exactly the same before and after. The weight changed, and the competing post benefited more because it has more predicted comments.
>
> **What you still could not conclude:** how many people saw either post, or whether the video ever changed anyone's attitude. In a real case you would also check whether the predictions or other platform rules changed at the same time.

### Retention Anchors

**Decision triggers**

- "Why is this at the top?" Ask which actions are predicted and what each is worth.
- "Our reach fell after an update." Ask whether the weights changed, the predictions changed, or both.

**Invariants**

- Score = the sum of (weight × predicted action).
- Change in score = change in weight × that predicted action.
- A post rises only by **passing other posts**, not just by scoring more.

**Error traps**

- Comparing raw counts when you need rates.
- Reading a score as a measure of truth or importance.
- Saying the feed "only shows what you want" when someone chose the weights.
- Jumping from top of the feed to persuaded.
