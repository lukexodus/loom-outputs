## Chapter 5 Synthesis: Influence Campaigns and Public Diplomacy

### Cross-Unit Mental Model Map

Solid arrows show what a campaign does or makes possible. Dotted arrows are steps that need their own evidence.

```mermaid
flowchart TD
    S["Sponsor with an objective"] --> T["Target audience: who must change"]
    S --> V{"How visible is the source?"}

    V -->|"open (white)"| PD["Public diplomacy, state broadcasting"]
    V -->|"hidden or unclear (gray)"| HID["Audience cannot fully allow for sponsor interest"]
    V -->|"false (black)"| FAKE["Borrowed trust: astroturfing, fake identity"]

    PD --> DISC["Noticed disclosure: audience can weigh the funder"]
    PD -.-> SOFT["Soft power: attraction"]
    HID --> LAUND["Story laundering: later carriers cite better-looking ones"]
    FAKE --> LAUND

    T --> CH["Channels: ads, free posts, shares, free material"]
    LAUND --> CH
    GR["Real grievance"] -.-> OPEN["Greater openness to a claim"]

    CH --> EXP["Possible exposure: average share and concentration"]
    CH --> PICK["News pickup"]
    PICK --> SAL["Issue salience, beyond direct followers"]

    S --> AG["Agenda moves: cheerleading, distraction flooding"]
    AG --> SHARE["Sensitive topic's share may fall"]
    SHARE -.-> ATT["Attention"]
    SAL -.-> ATT

    EXP -.-> ATT
    ATT -.-> BEL["Belief"]
    OPEN -.-> BEL
    BEL -.-> ATD["Attitude"]
    ATD -.-> BEH["Behavior"]

    UNM["Unmasking that is seen and accepted"] --> REV["Revised view of source"]
    REV -.-> ATD
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Disinformation** vs **misinformation** | False or misleading content is spread to deceive | False content is spread without that intent | Inferring intent from falsehood alone |
| **Propaganda** vs **disinformation** | An organized push serves a sponsor's aim, whether accurate or not | The content deceives on purpose | Assuming "accurate" means "not propaganda" |
| **Gray** vs **black** | The source is hidden or unclear | The source is falsely claimed | Calling every anonymous item black |
| **Story laundering** vs **astroturfing** | A claim's origin gets buried under later citations | A sponsor poses as ordinary independent people | Treating them as exclusive, when one campaign can use both |
| **Public diplomacy** vs **covert influence** | A government openly addresses foreign publics | The sponsor is hidden or disguised | Judging by content and ignoring disclosure |
| **Public diplomacy** vs **soft power** | You mean the *activity* | You mean influence through *attraction* | Counting spending as attraction gained |
| **Government-funded** vs **government-controlled** | You know who pays | You have evidence about who decides the coverage | Settling independence from funding alone |
| **Distraction flooding** vs **counter-argument** | Off-topic content dilutes the subject | Content disputes the claim | Fact-checking posts that make no factual claim |
| **Topic count** vs **topic share** | You ask how much was said about it | You ask how much of the conversation it held | Reading a falling share as fewer posts or changed minds |
| **Exposure** vs **persuasion** | Items reached people's feeds | Belief, attitude or behavior changed | Reporting views as converts |
| **Average share** vs **concentrated exposure** | You describe the whole population | You ask who received most of it | Letting a small average hide a heavy dose |

### Interleaved Practice Set

> [!question] 1. The well-travelled story  
> A new website with no listed owner says a foreign laboratory caused a local outbreak. The claim is false. It mentions a real past scandal involving that laboratory. A regional outlet cites the website, then a national outlet cites the regional one.
>
> What source colour fits the website? What technique is at work? Can you call it disinformation? How much evidence did the two citations add?

> [!check]- Answer & Why
>
> - **Colour:** gray, because the source is unclear. It would be black if the site falsely claimed to be someone, such as a university research unit.
> - **Technique:** the pattern fits story laundering, with an exploited grievance (the real scandal) lending believability.
> - **Disinformation?** Not yet established. You know the claim is false, but you still need evidence of intent to deceive. An outlet that repeated it in good faith was spreading misinformation.
> - **Evidence added:** none, if both only repeat the earlier report. Citations increase apparent sourcing and reach, not support for the claim.

> [!question] 2. Small average, big dose  
> A study follows 1,000 people who each saw 2,000 political items. In total they saw 4,000 items from hidden state accounts. Ten people received 70% of those.
>
> What is the campaign's share of the overall diet? What is it for the ten heavy recipients? An analyst concludes, "It was negligible, except that it clearly persuaded those ten." Fix the sentence.

> [!check]- Answer & Why
>
> - **Overall:** 4,000 ÷ 2,000,000 = **0.2%**.
> - **Heavy group:** 70% of 4,000 is 2,800, or 280 each. 280 ÷ 2,000 = **14%**, which is 70 times the average.
> - **Everyone else:** 1,200 items across 990 people is about 1.2 each, or roughly 0.06%.
> - **Better sentence:** "The average share was small and exposure was highly concentrated; we have not measured whether anyone was persuaded."
>
> A real case had a similar shape. In a study of Internet Research Agency exposure on Twitter in 2016, 1% of users accounted for 70% of exposures. The authors found no evidence of a meaningful relationship between exposure and changes in attitudes, polarization or voting. That result covers one platform and one campaign period. [The Intercept](https://theintercept.com/2023/01/10/russia-twitter-bots-trump-election/)[mediawell.ssrc.org](https://mediawell.ssrc.org/?p=74557)

> [!question] 3. The cheerful afternoon  
> A flood-relief scandal breaks. Before that afternoon's burst, 500 of 2,000 local posts discuss it. After accounts of unknown ownership add 3,000 upbeat festival posts, the scandal still has 500.
>
> What changed, what did not, and can you call this a government distraction campaign?

> [!check]- Answer & Why
>
> - **Count:** unchanged at 500.
> - **Share:** down from 25% (500 of 2,000) to 10% (500 of 5,000).
> - **Attribution:** not established. The timing and off-topic content fit distraction flooding, but nothing shows who made the posts. A real festival could produce the same numbers.
> - **Effect:** possible agenda displacement in posts. Attention, belief and organizing were not measured.
>
> The comparison case is King, Pan and Roberts on China. They concluded that 50c posts avoid arguing with skeptics, and they relied on leaked material to help identify authors. Resemblance in content alone is much weaker evidence. [mediawell.ssrc.org](https://mediawell.ssrc.org/?p=52143)

> [!question] 4. Same facts, different labels  
> Government A openly funds a radio service that reports accurate trade figures favouring A. Government B secretly pays local creators to post the same figures as their own independent views.
>
> Which is public diplomacy? Is B's effort propaganda if the figures are true? What does B gain and risk? If B doubles its budget, what follows?

> [!check]- Answer & Why
>
> - **A** is public diplomacy through a state broadcaster. Its editorial independence still needs checking.
> - **B** can be propaganda, since accurate material can serve a sponsor's aim. Posing as independent voices is astroturfing. The false apparent source makes it black.
> - **Gain and risk:** B may borrow the creators' credibility, but exposure could damage trust in both the creators and B.
> - **Budget:** more capacity to reach people, with no guarantee of exposure or persuasion.

### Novel Transfer Challenge

> [!question] The port lease  
> Veloria wants neighbouring Tamsin to approve a port lease to a Velorian firm.
>
> - A page called "Tamsin Fisherfolk Voices", secretly run by Velorian contractors, posts fishing tips for months.
> - It then recalls a real, unpaid compensation claim and falsely states that the rival bidder will ban small boats.
> - A Tamsin newspaper quotes the page as local opinion.
> - The Velorian embassy openly advertises port-engineering scholarships.
> - On the day a report alleges bribery over the lease, unattributed accounts flood feeds with regatta clips.
> - The page has 40,000 followers and 2 million views. Support for the lease later rises 6 points.
>
> Write the six-line diagnosis (source, objective, target, channels, agenda moves, ceiling). Then propose one governance response and name its possible error.

> [!check]- Answer & Why  
> **Six lines**
>
> 1. **Source:** the page is black (false local identity). The scholarships are white. The regatta clips are gray on the facts given.
> 2. **Objective:** approval of the lease. This is an inference from the content and sponsor.
> 3. **Target:** fishing communities and others who can influence the decision (also an inference).
> 4. **Channels:** the fake page, newspaper pickup, embassy advertising and the unattributed clip accounts.
> 5. **Agenda moves:** raise the small-boat issue as the yardstick for judging bids. The clips may dilute the bribery report, though their sponsor and effect are unproven.
> 6. **Ceiling:** wide delivery and news pickup are shown. Followers and views are not persuaded people. The 6-point rise cannot be assigned to the campaign without a comparison that separates it from other causes.
>
> **How the units connect**
>
> - The months of fishing tips plausibly build followers and trust before the political push.
> - The real grievance may make the false claim more believable.
> - The newspaper can carry the claim to people who never saw the page.
> - The scholarships may build attraction openly. If the covert page is exposed, that effort could lose credibility too.
>
> **One response:** the platform labels or removes the page for concealing who runs it, based on behaviour and ownership evidence rather than support for the lease.
>
> - **Who might apply pressure:** Tamsin's government, the rival bidder or journalists.
> - **Possible error:** genuine fisherfolk who agree with the page get swept up, or officials use "foreign influence" to silence real critics. Publishing the evidence and offering an appeal would reduce that risk.
