## Chapter 3 Synthesis: Platforms as Editors

A platform edits without writing the posts. Its rules shape **what travels**, **what may stay or earn**, and **what context sits beside it**. Those rules can also change what people choose to make.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Stakeholder pressure"] --> C["Company incentive<br/>money and legal risk"]
    C --> L{"Governance lever"}

    L -->|ranking| W["Weights on predicted actions"]
    L -->|moderation| M["Filter and threshold"]
    L -->|labels| B["Information beside content"]

    M --> E["Missed violations and<br/>wrongful removals"]
    M --> P["Pool of eligible posts"]

    P --> O["Ranked order"]
    W --> O
    O --> R["Reach"]
    R --> A["Recorded engagement"]
    A -->|feeds predictions| W

    R --> N["Makers notice what rises<br/>[Inference]"]
    N --> X["Makers change what they make<br/>[Inference]"]
    X --> P

    A -.->|may differ from| V["What users say they want"]
    R -.->|needs separate evidence| H["Change in belief or behavior"]
    B -.->|needs separate evidence| H

    E --> K["Affected groups push back"]
    V --> K
    K --> S
```

**Read it as a loop:** pressure moves a lever, the lever shifts who bears costs, and those people push again. Dashed arrows mark links you should **not assume**.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Chronological** vs **ranked feed** | Time sets the order | A platform-chosen rule sets the order | Treating a chosen order as if it simply happened |
| **Ranking** vs **moderation** | The question is how far a post travels | The question is whether it may stay or earn | Calling lower placement a removal |
| **Moderation** vs **label** | Access or earnings change | Information is added beside the post | Judging a label as if it had deleted something |
| **Weight change** vs **prediction change** | An action is now worth more or less | The system now expects more or less of that action | Blaming an update without knowing what moved |
| **Engagement** vs **stated preference** | You are describing what people did | You are describing what people say they want | Reading an angry comment as approval |
| **Proxy metric** vs **real goal** | You mean the number being counted | You mean the outcome the number stands for | Declaring success because the number rose |
| **Moving a threshold** vs **improving a filter** | The cutoff for action changes | The system gets better at telling posts apart | Hiding a new cost behind "we fixed it" |
| **Miss rate** vs **wrongful removal rate** | You start from violating posts | You start from fine posts | Applying a percentage to the wrong pile |
| **Exposure** vs **persuasion** | People could see a message | Belief, attitude or behavior changed | Using view counts as proof of influence |
| **Stated aim** vs **observed effect** | You report what a rule was meant to do | You report what evidence shows it did | Treating an announcement as a result |

### Interleaved Practice Set

All platforms and numbers below are invented for practice.

> [!question] Problem 1: The Yard Sale and the Angry Post  
> A neighborhood app scores posts by weight × predicted action. Weights are: like = 1, comment = 5, share = 10.
>
| Post | Like | Comment | Share |
| --- | --- | --- | --- |
| A: yard sale notice | 0.20 | 0.02 | 0.01 |
| B: attack on "those newcomers" | 0.10 | 0.12 | 0.03 |
>
> In a survey, most users say they want fewer posts like B.
>
> 1. Which post ranks higher?
> 2. The app cuts the comment weight to 1. What happens?
> 3. Does B's score show that residents have turned against newcomers?

> [!check]- Answer & Why
>
> 1. A = 0.20 + (5 × 0.02) + (10 × 0.01) = **0.40**. B = 0.10 + (5 × 0.12) + (10 × 0.03) = **1.00**. B ranks higher.
> 2. A = **0.32** and B = **0.52**. B loses far more points (0.48 against 0.08) but **still ranks above A**. A post moves only when it passes, or is passed by, another post.
> 3. **No.** The score uses predicted actions, and a comment may be an objection. The survey shows a gap between engagement and stated preference. Neither one measures a change in attitudes toward newcomers.

> [!question] Problem 2: "We Cut Missed Posts in Half"  
> A platform reviews 10,000 posts: 200 violate its rules and 9,800 are fine. Its filter misses 20% of violating posts and wrongly removes 1% of fine ones.
>
> It then moves the threshold. Misses fall to 10%, and wrongful removals rise to 3%.
>
> 1. Count both mistakes before and after.
> 2. Did the filter improve?
> 3. Who might welcome the change, and who might push back?

> [!check]- Answer & Why  
> 1.
>
|  | Before | After |
| --- | --- | --- |
| Violating posts missed | 40 | 20 |
| Fine posts removed | 98 | 294 |
| Total removals | 258 | 474 |
| Share of removals that were fine posts | about 38% | about 62% |
>
> 2. **Not on this evidence.** The threshold moved, trading one mistake for the other. The headline reports only the side that got better.
> 3. Advertisers wary of appearing beside violating posts might welcome it. Makers whose fine posts disappear might push back, especially if they lose earnings. Which setting is better depends on **how harmful each mistake is**, not only on the total.

> [!question] Problem 3: The Eight-Second Surge  
> A video app starts rewarding **completion rate** (the share of a video watched) as a sign of satisfaction. Soon many makers post very short clips that open with "Wait for the end." Average completion rises from 40% to 65%. That same month, the app also launches a tool that makes short clips easier to edit.
>
> A manager says, "Viewers are much happier, and our new ranking rule caused the shift."
>
> What is wrong with this claim, and what would you check?

> [!check]- Answer & Why  
> There are **two separate claims**.
>
> - **"Viewers are happier":** completion is a proxy. A short clip or a teaser can raise it without making anyone more satisfied. Check satisfaction directly, for example by asking viewers what they want more or less of.
> - **"The rule caused the shift":** the editing tool is another possible cause. Compare similar groups that both got the tool, where only one had the new ranking rule. A group on a chronological feed could help, although it differs from the ranked group in more than this one rule.
>
> The likely loop is score → reach → makers notice → more short teasers **[Inference]**. The timing fits, but timing alone does not establish it.

> [!question] Problem 4: The Food Page That Fell  
> A platform says an update will "reduce low-quality content." The share weight drops from 10 to 4, the like weight stays at 1, and predictions stay the same.
>
| Page | Predicted like | Predicted share |
| --- | --- | --- |
| Food page | 0.30 | 0.05 |
| Rival page | 0.50 | 0.02 |
>
> The food page's owner says, "They've decided my posts are low quality." Is that shown?

> [!check]- Answer & Why  
> **No.**
>
> - Before: food page = 0.80, rival = 0.70. The food page is ahead.
> - After: food page = 0.50, rival = 0.58. The rival passes it.
>
> The order changed because the **weight on sharing** changed. The food page relied more on predicted shares. The score is not a direct measure of quality, and the stated aim does not show that low-quality content actually fell. To test that, define "low quality" and measure it before and after, ideally against a comparison group.

### Novel Transfer Challenge

> [!question] The Apartment Listing Site  
> A rental site ranks listings by how many **inquiries** it predicts. Landlords pay to list. Some post unrealistically cheap "bait" apartments to draw messages, then offer a costlier one.
>
> Of 2,000 listings, 100 are bait and 1,900 are genuine. An automated filter misses 30% of bait and wrongly removes 2% of genuine listings. Renters are complaining, and a regulator is asking questions.
>
> The company proposes a stricter threshold: it would miss only 10% of bait but wrongly remove 10% of genuine listings.
>
> Advise the company. Cover the ranking rule, the threshold, one other lever, who will push next, and what would count as success.

> [!check]- Answer & Why  
> **1. Ranking rule.** Inquiries are a proxy for "renters find a suitable home." Bait is a cheap way to raise the proxy. The rule may therefore reward it and encourage more of it **[Inference]**. A better signal might give more weight to viewings that match the advertised price and unit. That signal can be gamed too, so keep checking it.
>
> **2. Threshold.**
>
|  | Current | Stricter |
| --- | --- | --- |
| Bait missed | 30 | 10 |
| Genuine listings removed | 38 | 190 |
| Total removals | 108 | 280 |
| Share of removals that were genuine | about 35% | about 68% |
>
> The stricter setting catches 20 more bait listings at the cost of 152 more genuine removals. It might be justified if bait does severe harm, but the company must argue that openly. Human review and appeals, or a better filter, are worth considering.
>
> **3. Another lever.** A label such as "price not yet confirmed" adds information without removing the listing. Renters may still overlook it or distrust it.
>
> **4. Who pushes next.** Paying landlords can withhold listing fees if genuine ads vanish. Renters can leave. The regulator may be able to impose penalties, depending on its actual powers. The company needs both paying landlords and searching renters.
>
> **5. Success.** Look for fewer confirmed bait listings, fewer wrongful removals or faster restorations, and more renters finding units as advertised. A fall in inquiries alone could be good or bad. A label being shown does not prove renters noticed it, believed it or acted differently.

**Chapter check to carry forward:** *What does the rule reward, who can game it, who bears each mistake, and what evidence shows what actually changed?*
