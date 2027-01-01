## Controversy Map: Who Pushes Where

### Advance Organizer

**Where you are:** Chapter 3, *Platforms as Editors*. A platform (the carrier) makes choices about what travels, and several groups try to bend those choices.

**What you bring:**

- **Two Customers, One Product:** many platforms serve users and sell those users' attention to advertisers.
- **When the Score Becomes the Target:** reward a proxy metric and creators adapt to the proxy.
- **Clicks Versus Wishes:** what people engage with can differ from what they say they want.
- **The Moderator's Sieve:** a stricter removal threshold catches more violations and also removes more acceptable posts.

**The problem this unit solves:** A platform is in the news and everyone is angry. You need to predict who will push for what, what the company can change, and what that change will not fix.

> [!question] Entry Prediction  
> Large brands discover their ads running beside extremist videos on a video site, and many stop spending. The site tightens its rules for which videos can earn ad money. Which group that did nothing wrong is most likely to pay part of the cost? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Small, legitimate creators.** The company has to reassure the people paying it, and checking every channel carefully is expensive. A cheap fix is to require a minimum channel size before ads are allowed. That rule also shuts out harmless channels that are merely small.

### Concrete-to-Abstract Model

#### The case: YouTube's advertiser revolt

YouTube sells ads and shares some of that money with creators. In 2017, news reports found ads displayed alongside extremist propaganda, and more than 250 advertisers cut back. [cbc](https://www.cbc.ca/lite/story/1.4490945)

The company then tightened the rules for earning money:

- In April 2017, it required at least 10,000 lifetime views before a channel could earn from ads. [thenextweb](https://thenextweb.com/insights/2018/01/17/youtube-is-making-it-harder-for-creators-to-earn-from-their-videos-and-hurting-its-community/amp/)
- In January 2018, it raised the bar to 1,000 subscribers and 4,000 hours of watch time in the past 12 months. [blog](https://blog.google/products-and-platforms/products/ads/a-new-approach-to-youtube-monetization/)

Creators pushed back, and small creators organized a protest. YouTube replied that 99% of affected creators had been making less than $100 per year. That is the company's own figure. It tells you the typical loss was small in dollars, not that creators felt it was fair or that no channel was badly hurt. [staradvertiser](https://www.staradvertiser.com/?p=730195)[videonuze](https://www.videonuze.com/content/view/26305)

#### Two new tools

A **stakeholder** is a group that gains or loses from what the platform does.

**Stakeholder pressure** is the push such a group puts on the company. It has two parts:

$$
\text{pressure} = \text{what they want} + \text{what they can withhold or impose}
$$

This is a memory aid, not arithmetic. A group with a complaint but nothing to withhold or impose usually pushes weakly.

A **governance lever** is a setting that changes how content is treated. This unit uses three:

| Lever | Question it answers | Main cost |
| --- | --- | --- |
| **Ranking** | How far does it travel? | Side effects, and creators adapt |
| **Moderation** | Is it allowed to stay up or earn money? | Wrongful removals versus missed violations |
| **Labels** | What information appears beside it? | Content still circulates, and unlabeled items remain |

In the YouTube case, the main lever was **moderation**, applied to earning money rather than to staying online.

#### The five-player map

| Stakeholder | Wants | Can withhold or impose | Pressure in this case |
| --- | --- | --- | --- |
| **Users** | A feed worth their time | Leave, watch less | Weaker here `[Inference]` |
| **Creators** | Reach, income, stable rules | Protest, move elsewhere | "Do not cut off our earnings" |
| **Advertisers** | Buyers, without ugly neighbors | Pause spending | "Keep our ads away from this" |
| **Regulators** (government rule enforcers and lawmakers) | Laws followed, public harm limited | Investigate, fine, legislate | Background threat of new rules `[Inference]` |
| **Company** | Profit now and later | Controls the levers | "Win back spending without losing creators" |

The company is a player with its own incentive, not a neutral referee.

```mermaid
flowchart TD
    U["Users: stay or leave"] --> CO
    CR["Creators: post, protest or move"] --> CO
    AD["Advertisers: pay or pause"] --> CO
    RG["Regulators: investigate or legislate"] --> CO
    CO{"Company weighs profit now and later"}
    CO --> R["Ranking: how far it travels"]
    CO --> M["Moderation: what stays up or earns"]
    CO --> L["Labels: what appears beside it"]
    R --> X["Changed views, income and risk"]
    M --> X
    L --> X
    X -->|"creates new pressure"| N["Each group reacts again"]
    N --> CO
```

**The invariant:** a lever that relieves one pressure usually creates another. Follow the loop at least one full turn.

#### The procedure

1. **Map the money.** Who pays, who is subsidized, and who controls distribution?
2. **Write each pressure** as a want plus a source of leverage.
3. **Choose a lever** and name who gains and who pays.
4. **Predict the reaction**, including creator adaptation and delay.
5. **State the persuasion limit.** Did the evidence show exposure, factual belief, attitude, or behavior?

### Worked → Faded Practice + Misconception Repair

#### Worked example: a government campaign

*This case is invented.* A video app, ClipRiver, finds that a foreign government is secretly paying for hundreds of accounts. They post cheerful videos to make that country look good before a trade vote. This is a hidden form of **public diplomacy**, meaning a government's effort to win over people abroad. The videos total 50 million views.

**Step 1: Map the money.** ClipRiver sells ad impressions, so popular campaign videos also create inventory it can sell. *Why this matters:* the company has a short-run reason to leave popular videos alone.

**Step 2: Write the pressures.**

- Users want to know who is talking to them and can lose trust.
- Honest creators want to avoid being swept up with paid accounts.
- Advertisers want no scandal next to their brands and can pause.
- Regulators want foreign funding disclosed and can investigate.
- The company wants to lower legal and reputation risk cheaply.

*Why this matters:* the campaign's funder is now a sixth player. The five-player map is a starting set, not a limit.

**Step 3: Choose levers.** Remove fake account networks under a rule against hidden coordination. Label disclosed government accounts with their funder. *Why this matters:* a rule about **deception** applies to any government, while a rule about pleasant opinions of one country would be a rule about viewpoint.

**Step 4: Predict the reaction.** The funder may switch to paying real local creators. Detection gets harder, and a broad sweep may remove honest fans.

**Step 5: State the limit.** Fifty million views counts **exposure**. It does not count 50 million people, and it does not show that anyone changed an attitude or a vote. To claim an effect, you need a comparison group.

This also rules out the "injection" picture of propaganda, in which a message goes in and belief comes out. People bring prior attitudes and can ignore or reject what they see. Limited persuasion is still not zero persuasion.

#### The same sieve, with numbers

Suppose ClipRiver scans 1,000,000 accounts, and 1,000 belong to the hidden network. Its filter catches 90% of network accounts and wrongly flags 1% of honest ones.

- Network accounts caught: $1{,}000 \times 0.90 = 900$
- Honest accounts flagged: $999{,}000 \times 0.01 = 9{,}990$
- Share of flagged accounts that are honest: $9{,}990 / 10{,}890 \approx 92\%$

The base rate is low, so even a small error rate hits many honest people. Automatic removal would invite strong creator pressure, and human review before removal costs money.

#### Faded example: you complete steps 3 to 5

*Invented case.* Lawmakers say a social app's ranked feed is dividing the country. They propose requiring a chronological feed for everyone.

**Step 1 (done):** The app sells ads, so time spent creates revenue.

**Step 2 (done):** Lawmakers can legislate. Advertisers want an audience that stays. Creators want reach. Users disagree among themselves about which feed they prefer.

> [!question] Complete steps 3 to 5  
> Which lever is being changed? Who may pay? What should you **not** promise that this change will do?

> [!check]- Answer & Why  
> **Step 3:** The lever is **ranking**. The company and advertisers may pay if people spend less time. Creators whose reach depended on recommendations may lose views.
>
> **Step 4:** Creators may post more often, because newer posts now sit higher. The app may push for a version that lets users switch back.
>
> **Step 5:** Do not promise lower polarization. A study during the 2020 US election moved consenting Facebook and Instagram users to chronological feeds. Their time on the platforms and their exposure changed substantially, but polarization and other key attitudes did not change significantly over the 3-month study period. Exposure to political and untrustworthy content rose on both platforms, while uncivil content fell on Facebook.  
> [gsb.stanford.edu](https://www.gsb.stanford.edu/faculty-research/publications/how-do-social-media-feed-algorithms-affect-attitudes-behavior)  
> **Why:** Changing what people see is not the same as changing what they already think. The study does not prove ranking never matters. It covers one period and a few months, and switching a sample of users cannot show how creators would adapt if everyone switched `[Inference]`.

#### Repairing the big misconception

**"A platform controversy comes down to whether the company is good or bad."**

Try a counterfactual: replace YouTube's leaders with very well-meaning ones. Advertisers can still pause. Small creators still want income. Careful review still costs money. A looser rule risks ad placements beside extremist videos, and a stricter rule shuts out more harmless channels.

Good intentions can change the choice, but they do not remove the tradeoff. This does not excuse the company. The map shows what each option costs and who bears it, which lets you judge the choice on specific grounds.

#### Three related shortcuts to drop

| Shortcut | Better claim |
| --- | --- |
| "Propaganda brainwashes whoever sees it." | Exposure must be separated from belief, attitude, and behavior. |
| "Ranking alone causes polarization." | Ranking shapes exposure; prior attitudes and other causes also matter. |
| "A fact-check flips partisan beliefs." | A label can reduce belief in one false claim without changing partisan identity. |

On labels, a pooled analysis of 21 experiments found that fact-checker warnings reduced belief in false headlines by 27.6% and sharing by 24.7%. The effect on belief was smaller, 12.9%, among those most distrustful of fact-checkers. [ideas.repec.org](https://ideas.repec.org/a/nat/nathum/v8y2024i10d10.1038_s41562-024-01973-x.html)

These are percent reductions, not percentage points. In an illustration where 40 of 100 people would believe a headline, a 27.6% reduction leaves about 29. Labels helped, many believers remained, and these results concern headlines, not votes or party loyalty.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the causal chain  
> Why can a rule adopted to satisfy advertisers end up creating pressure from creators?

> [!check]- Answer & Why  
> Advertisers can withhold revenue, so the company tightens which content can earn money. A simple or strict rule also catches legitimate creators. Their income or chance to earn falls, so they protest, change what they make, or move. **Why it matters:** the lever changes the position of another stakeholder, which starts the next round of pressure.

> [!question] 2. Map a new controversy  
> *Invented case.* An audio app has a star host who makes a false health claim. About 200,000 subscribers pay $5 a month mainly for this show. Advertisers threaten to pause $300,000 a month across the app. Officials announce an inquiry.
>
> Map the five pressures. Predict the company's likely first lever, the next reaction, and one persuasion limit.

> [!check]- Answer & Why  
> **Money:** The show supports $200{,}000 \times 5 = 1{,}000{,}000$ dollars a month in subscriptions. That is more than the $300,000 in threatened ads. It is an upper bound on the subscription loss, since not every subscriber would leave.
>
> **Pressures:**
>
> - Users split between "keep the show" and "stop the false claim," and either group can cancel.
> - Creators want predictable rules and fear uneven treatment; they can protest or leave.
> - Advertisers want distance from the claim and can pause.
> - Officials want public harm limited and can investigate.
> - The company wants to keep both revenue streams and reduce risk.
>
> **Likely first lever `[Inference]`:** a label, perhaps with less promotion of that episode through ranking. This responds to critics while keeping the host. Moderation by removal becomes more likely if a clear rule or law requires it, if the harm is severe, or if expected losses from keeping the episode grow.
>
> **Next reaction:** advertisers and officials may call the label too weak, while the host and fans may call it unfair.
>
> **Persuasion limit:** download counts show neither belief nor health behavior. A label may reduce belief among some listeners, but the headline experiments above do not tell you how large the effect would be for a trusted audio host.
>
> **Why this works:** it predicts from wants and leverage without first deciding whether the company is good. You can then argue what it **should** do, which is a separate question from what it is **likely** to do.

### Retention Anchors

**Core primitives**

- **Stakeholder pressure:** a want backed by something the group can withhold or impose.
- **Governance levers:** ranking changes travel, moderation changes what is allowed to stay or earn, and labels change the information beside content.

**Causal edges**

- Money and legal risk shape the company's incentive.
- Pressure leads to a lever choice.
- The lever shifts costs, and the people who bear them push back.
- From **Follow the Incentive** and **Two Customers, One Product:** ask who funds the product and what the company must keep supplying to them.

**Boundary conditions**

- Five players are a minimum checklist. Add funders, app stores, or others when they hold leverage.
- Incentives predict pressure better than they guarantee a decision. Values, law, and mistakes also shape choices.
- Regulators differ by country, so check which powers actually apply.
- Reach does not establish persuasion, and one study does not settle every platform or period.

**One-line recall:** *Who wants what, what can they withhold, which lever moves, and who pushes next?*
