## Calibrated Verdicts

### Advance Organizer

**Where you are:** Chapter 8, Diagnosing the Unseen. In the feed-change uproar you completed a partly finished diagnosis. Here you learn to state its ending, the **verdict**.

**The problem:** "The campaign worked" and "the algorithm polarized us" sound decisive, but they hide what changed, how sure the speaker is, and what could prove them wrong.

**Two refreshers:**

- **Would it have happened anyway?** Compare what happened with the *counterfactual*, meaning what would have happened without the campaign.
- **The Outcome Ladder:** exposure (saw it), factual belief (thinks something is true), attitude (likes or dislikes), behavior (does something). Movement on one rung does not guarantee movement on the next.

> [!question] Entry Prediction  
> *(Invented case.)* A state broadcaster in Country V pushes video clips about a trade dispute to people in Country N. The clips get 8 million views. A survey asks the same people, before and after, whether they view Country V favorably.
>
| Group | Before | After |
| --- | --- | --- |
| 1,000 people who saw clips in their feeds | 30% | 36% |
| 1,000 people who did not | 30% | 33% |
>
> A headline says: **"Country V's campaign has won over Country N."** Write your own one-sentence verdict before reading on.

> [!check]- Answer & Why  
> A defensible verdict: "Among those surveyed, there is a weak sign that seeing the clips raised favorable attitudes by about 3 points."
>
> The 6-point rise is not all due to the clips, because people who saw none also rose 3 points. The sign is weak because feeds did not pick viewers at random.

### Intuition to Formalism

#### Step 1: Concrete

Use the difference in changes:

$$
(36-30)-(33-30)=3 \text{ percentage points}
$$

Those 3 points are an **inferred** effect. People who already liked Country V may have been more likely to receive and watch the clips. That is a rival explanation.

The 8 million views count viewing events, not people persuaded. The survey did not ask about facts or track any action.

#### Step 2: Representational

```mermaid
flowchart TD
    E["EXPOSURE<br/>Observed: 8 million views"]
    F["FACTUAL BELIEF<br/>Unknown: not asked"]
    A["ATTITUDE<br/>Inferred: 3-point gap<br/>Low confidence"]
    B["BEHAVIOR<br/>Unknown: not tracked"]
    E -. "does not guarantee" .-> F
    F -. "does not guarantee" .-> A
    A -. "does not guarantee" .-> B
```

One headline has become four separate answers, one per rung.

#### Step 3: Abstract

A **calibrated claim** is a verdict whose strength matches its evidence, as a calibrated kitchen scale shows the weight that is really there.

A **scope limit** states where your evidence stops: which people, place, platform, period and measure.

**Overturning evidence** is a specific, findable result that would make you change the verdict.

> **Invariant rule:** Within [scope], [rung] [moved / did not detectably move]. Confidence: [level], because [evidence]. I would revise this if [overturning evidence].

These confidence levels are a working rule for this course, not the "95% confidence" used in statistics.

| Level | Use it when |
| --- | --- |
| **High** | Random assignment, or an equally strong comparison, measured this rung, and the result repeated across studies or settings |
| **Moderate** | One strong study, or a careful comparison with a rival explanation still open |
| **Low** | A weak or lopsided comparison, with several rivals open |
| **Unknown** | The rung was not measured, so give no level |

Applied to Country V:

> Among surveyed people in Country N, over the survey period, favorable **attitude** may have risen about 3 points because of the clips. **Low confidence**, because viewers were not randomly assigned. I would drop this if a random-assignment test showed viewers and non-viewers changing equally.

### First-Principles Mechanism & Misconceptions

#### Why calibration matters

A verdict is a step from evidence to a claim. Each piece of evidence reaches only certain rungs, people and periods. A claim that reaches further is filled in by guesswork, and someone may then spend money or change a rule based on that guess.

Calibration is not automatic caution. When evidence is strong and the claim is narrow, say it firmly.

#### Misconception: "A good analyst always delivers one definitive verdict"

> [!question] Predict  
> A platform experiment changes what users see a great deal, but their measured attitudes do not detectably change. What single word answers "Did the feed matter?"

> [!check]- Answer & Why  
> No single word does. It mattered for exposure. An attitude change was not detected. "Yes" invites readers to assume persuasion, and "no" erases the change in what people saw.

**Refute:** One verdict forces rungs with different answers into one word. It also hides that some rungs may be unmeasured.

**Repair:** Commit separately on each rung. You may be firm about one, doubtful about another, and say "unknown" about a third.

**A boundary:** "Did not detectably move" is different from "had no effect." A study can miss a small change, a late change, or a change in a group it did not examine.

### Contrasting Cases

#### Case A: A coordinated influence campaign

**Overconfident:** "Russian troll accounts brainwashed American voters in 2016." This assumes the hypodermic-needle model, in which a message is injected and belief follows.

**Evidence:** A study linked surveys to Twitter data and found no meaningful relationship between exposure to the campaign and changes in attitudes, polarization, or voting behavior. Exposure was concentrated: 1% of users accounted for 70% of exposures. It measured potential exposure, meaning posts that could have reached a user's feed. [ideas.repec.org +2](https://ideas.repec.org/a/nat/natcom/v14y2023i1d10.1038_s41467-022-35576-9.html)

| Part | Calibrated version |
| --- | --- |
| Rung and finding | Attitude and voting behavior: no meaningful link detected |
| Confidence | Moderate: same people tracked over time, but exposure not randomly assigned |
| Scope limit | Surveyed US users, Twitter, 2016 campaign |
| Overturning evidence | A stronger comparison showing that exposed people shifted more than similar unexposed people |

"Foreign campaigns had no impact at all" would also overreach. One lead author warned that other aspects of the campaign could still have mattered, including for faith in electoral integrity. [tcd](https://www.tcd.ie/news_events/articles/voting-behaviour-in-2016-us-presidential-election-not-affected-by-foreign-disinformation-campaigns-on-twitter/)

#### Case B: Feed ranking and polarization

**Overconfident:** "The algorithm is what polarized us." The opposite, "ranking doesn't affect politics," is overconfident too.

**Evidence 1:** In a 2020 US experiment on Facebook and Instagram, chronological feeds changed what users saw and reduced their time on the platforms, but did not significantly alter levels of issue polarization, affective polarization or political knowledge over three months. [dare.uva.nl](https://dare.uva.nl/id/d481168f-5e57-4e41-bfe0-c447851bde8b)

**Evidence 2:** In a 2023 experiment on X, published in 2026, turning the ranked feed on shifted political opinion towards more conservative positions. Turning it off had no comparable effect, and neither switching the algorithm on nor switching it off significantly affected affective polarization. [mediawell.ssrc.org](https://mediawell.ssrc.org/?p=515630)

**Evidence 3:** A 2024 experiment on X reported that reranking partisan animosity in feeds, meaning moving hostile political posts up or down, did alter affective polarization. [arxiv](https://arxiv.org/html/2411.14652v2)

| Claim | Calibrated version |
| --- | --- |
| Exposure | Ranking choices can substantially change what users see. **High** |
| Issue attitude | X's ranked feed shifted some opinions among study users. **Moderate** |
| Affective polarization | Depends on what the ranking changes and in which setting. **Moderate** |
| "Ranking is the sole driver" | Not supported: these tests do not show it. Elite polarization, partisan media and identity sorting remain rivals |

**Scope limit:** these platforms, users and periods. **Overturning evidence:** repeat experiments that fail to find the X opinion shift, or long-term tests showing ranking explains most of the rise in polarization.

#### Case C: A fact-check

**Overconfident:** "The fact-check reversed their beliefs. Problem solved."

**Evidence:** Experiments in the United States, Great Britain, and Canada found that COVID-19 fact-checks reduced the targeted false beliefs, but the gains fail to persist over time, even with repeated exposure. [ore.exeter.ac.uk](https://ore.exeter.ac.uk/repository/handle/10871/128705?show=full)

- **Factual belief, immediately:** improved. **High** confidence.
- **Factual belief, later:** the gain faded. **Moderate** confidence.
- **Attitude and behavior:** these findings do not settle them. **Unknown.**
- **Scope limit:** COVID-19 claims in these study settings. It does not establish what happens with every partisan belief.
- **Overturning evidence:** comparable experiments finding the gain still present weeks later.

#### Case D: A media-business collapse

**Overconfident:** "Facebook killed BuzzFeed News."

**Evidence:** When announcing the 2023 closure, the chief executive listed several pressures, including a decelerating digital advertising market and ongoing audience and platform shifts. He also said he had made the decision to overinvest in BuzzFeed News. [news.yahoo.com](https://uk.news.yahoo.com/buzzfeed-news-shut-down-digital-152747702.html)[news.yahoo.com](https://ca.news.yahoo.com/buzzfeed-news-shutting-down-company-152526180.html)

**Calibrated:** Platform dependency was one of several likely contributors. **Moderate** confidence. Its share of the damage is **unknown**.

This is a business outcome, so the audience ladder does not apply. Name the affected quantity instead, such as referral traffic or revenue. The source is also an interested party. Revenue and traffic records showing that referrals held up before closure would overturn the platform part.

#### Non-example: The foggy hedge

> "The campaign may have had some impact, but effects are complex."

| Test | Result |
| --- | --- |
| Names a rung? | No |
| Gives a confidence level? | No, "may" is not tied to evidence |
| States a scope limit? | No |
| Names overturning evidence? | No, almost any result fits it |

It sounds careful but tells the reader nothing that could be checked.

#### Faded example: Complete the verdict

> [!question] Your turn  
> *(Invented case.)* A video app tests a "state-funded" label. It randomly assigns 2,000 users to see the label and 2,000 not to. Right after viewing, 40% of unlabeled users and 34% of labeled users believe the clip's main claim. A headline says: **"Labels destroy state media's influence."**
>
> Complete: Within ______, the ______ rung was ______ points lower with the label. Confidence: ______ because ______. Attitude and behavior are ______. I would revise this if ______.

> [!check]- Answer & Why  
> Within **this app's test users, this label and immediately after viewing**, the **factual belief** rung was **6** points lower with the label. Confidence: **moderate**, because **assignment was random but this is one study**. Attitude and behavior are **unknown**. I would revise this if **repeat tests found no gap**.
>
> "Destroy" fails on size, since 34% still believed the claim. "Influence" fails on rung, since only belief in one claim was measured.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, name the parts of a calibrated claim. Explain what goes wrong if overturning evidence is missing.

> [!check]- Answer & Why  
> The parts are scope limit, rung and finding, confidence level with its reason, and overturning evidence.
>
> Without overturning evidence, no one knows what result would count against the verdict. It can then absorb any new finding and never be corrected.

> [!question] 2. Discrimination  
> Which statement about the 2020 chronological-feed experiment is calibrated?
>
> - **A.** Switching off ranking proved that algorithms have no effect on politics.
> - **B.** Algorithms likely have complicated effects that differ across society.
> - **C.** Among study users, affective polarization did not significantly change over three months. Moderate confidence; a repeat finding a clear change would revise this.
> - **D.** Among study users, behavior did not change over three months. High confidence; no later result could overturn this.

> [!check]- Answer & Why  
> **C.** It names the people, period, measure, confidence and a route to revision.
>
> A stretches one test to all of politics. B is a foggy hedge. D gets behavior wrong, since time spent and activity fell, and it also refuses revision.

> [!question] 3. Novel transfer  
> *(Invented case.)* A hashtag attacking a transit fare gets 50,000 posts, of which 500 accounts made 35,000. Opposition to the fare polled 52% before and 53% after. Polls of this size can differ by about 3 points through chance alone. A headline says: **"An online army has turned the public against the fare."**
>
> Write a calibrated verdict.

> [!check]- Answer & Why  
> **Exposure and posting:** those 500 accounts made $35{,}000 \div 50{,}000 = 70\%$ of posts, about 70 each. Concentration is **observed** in the data given. It does not show how many people saw the posts.
>
> **Coordination:** **unknown** to **low confidence**. Eager real opponents are a rival explanation. Shared scripts, matching timing or common funding would strengthen the claim.
>
> **Attitude:** no clear change in the city's polled opposition. **Low confidence**, because there is no comparison group. Opposition might have fallen without the hashtag.
>
> **Behavior:** **unknown**.
>
> **Scope and reversal:** this fare, city and period. Revise if a study shows exposed people shifting more than similar unexposed people.

> [!question] 4. Spiral link: Would it have happened anyway?  
> *(Invented case.)* After a health campaign, weekly clinic sign-ups rose from 200 to 260. A similar city with no campaign rose from 200 to 250. Rewrite: "The campaign caused 60 new sign-ups a week."

> [!check]- Answer & Why  
> The comparison city suggests about 50 of the 60 might have happened anyway:
>
> $$
> (260-200)-(250-200)=10
> $$
>
> "In this city and period, the **behavior** rung may have gained about 10 weekly sign-ups from the campaign. **Low confidence**, because there is only one comparison city and assignment was not random. Revise if earlier trends show the two cities were already diverging, or a stronger test finds a different gap."

### Retention Anchors

**Primitives**

- **Calibrated claim:** verdict strength matches evidence.
- **Scope limit:** where the evidence stops.
- **Overturning evidence:** the result that would change your mind.

**Causal edges**

- Stronger comparison → higher justified confidence.
- Unmeasured rung → "unknown."
- Claim wider than evidence → guesswork → risk of a poor decision.
- Named overturning evidence → the verdict can be corrected.

**Refuted shortcuts**

- A good analyst need not force one definitive verdict.
- Wide reach does not show brainwashing.
- A corrected belief need not stay corrected or change an attitude.
- Feed ranking has not been shown to be the sole driver of polarization.
- A vague hedge is not calibration.

Sources:

- [Eady and others, Russian influence campaign on Twitter, Nature Communications](https://ideas.repec.org/a/nat/natcom/v14y2023i1d10.1038_s41467-022-35576-9.html)
- [Trinity College Dublin summary of that study](https://www.tcd.ie/news_events/articles/voting-behaviour-in-2016-us-presidential-election-not-affected-by-foreign-disinformation-campaigns-on-twitter/)
- [Article text of that study](https://dx.doi.org/10.1038/s41467-022-35576-9)
- [Guess and others, feed algorithms in the 2020 election, Science](https://dare.uva.nl/id/d481168f-5e57-4e41-bfe0-c447851bde8b)
- [Gauthier and others, X's feed algorithm, Nature](https://mediawell.ssrc.org/?p=515630)
- [Reranking partisan animosity in social media feeds](https://arxiv.org/html/2411.14652v2)
- [Carey and others, fact-checks on COVID-19 misperceptions](https://ore.exeter.ac.uk/repository/handle/10871/128705?show=full)
- [BuzzFeed News closure, reasons listed in the memo](https://uk.news.yahoo.com/buzzfeed-news-shut-down-digital-152747702.html)
- [BuzzFeed News closure, overinvestment statement](https://ca.news.yahoo.com/buzzfeed-news-shutting-down-company-152526180.html)
