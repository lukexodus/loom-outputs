## Reinforce, Activate, Rarely Convert

### Advance Organizer

You already have three tools for this unit:

- **States, parties, and issues:** a person's position on a policy issue is a different thing from their party identity or their view of a government.
- **The Outcome Ladder:** exposure, factual belief, attitude and behavior are separate rungs, and reaching one does not prove the next.
- **The Panic That Mostly Wasn't:** the picture of media as a needle injecting one reaction into everyone (the hypodermic-needle model) needs evidence of scale before you accept it.

This unit answers the next question: **when a campaign does move people, what kind of movement is it, and by what route does the message reach them?** This is the "persuasion limits" part of diagnosing any viral campaign or state messaging push.

> [!question] Entry Prediction  
> In 1940, researchers repeatedly interviewed the same voters during a US presidential campaign. What do you think the campaign mostly did?
>
> A. Switched many voters from one candidate to the other  
> B. Brought many undecided voters to a side  
> C. Kept people on the side they were already on

> [!check]- Answer & Why  
> **C.** The team interviewed a core group of about 600 voters monthly from May to November in one Ohio county. For more than half, the campaign strengthened the leaning they already had. For 14%, it brought out a leaning that their social position would have predicted. Only 8% switched from a party preference they had previously stated. The rest showed other patterns, so these three figures do not add to 100%.  
> [icpsr.umich.edu](https://www.icpsr.umich.edu/web/ICPSR/studies/7204)[sk.sagepub.com](https://sk.sagepub.com/ency/edvol/embed/politicalcommunication/chpt/peoples-choice)  
> Repeated interviews mattered: one poll at the end could not show who had started where.

### Intuition to Formalism

#### Concrete: the night market video

*This case and its numbers are invented for practice.*

A city council proposes closing a night market. Vendors post a video, "Keep the Night Market," and pay to promote it. It passes 2 million views. The organisers announce, "We changed the city's mind."

Views only reach the **exposure** rung. To see what moved, you ask the same 1,000 residents for their position before and after. Before the campaign, you also record their **predisposition**: the lean you would expect from their circumstances. Here, an undecided resident who shops at the market every month is expected to lean toward keeping it.

| Starting group | Before | Say "keep" after |
| --- | --- | --- |
| Already said "keep" | 400 | 392 |
| Undecided, leaning keep | 200 | 90 |
| Said "close" | 250 | 10 |
| Undecided, no lean | 150 | 15 |
| **Total** | **1,000** | **507** |

Support rose from 400 to 507 out of 1,000, which is 40% to 50.7%, or 10.7 percentage points.

#### Worked example, step 1: sort by starting point

- **Reinforcement** is when someone already on the campaign's side stays there, or holds the position more firmly. That is the 392. *Why this label:* they had nowhere to switch from.
- **Activation** is when someone with a predisposition but no stated position takes the side they leaned toward. That is the 90. *Why:* the lean existed before the campaign, which may have supplied a reason or occasion to state it.
- **Conversion** is when someone moves from the opposing side to the campaign's side. That is the 10. *Why:* they gave up a stated position.
- The 15 with no lean fit **none of the three**. They took a new position without a prior lean.

Of the 507 supporters afterwards, about 77% were already supporters, 18% were activated, 2% were converted and 3% were new with no lean.

#### Representational: the sorting tree

```mermaid
flowchart TD
  S{"Position BEFORE the campaign?"}
  S -->|"Campaign's side"| A{"After?"}
  S -->|"Undecided"| B{"Predisposition?"}
  S -->|"Other side"| C{"After?"}
  A -->|"Same or firmer"| R["Reinforcement"]
  A -->|"Moved away"| X["Movement against the campaign"]
  B -->|"Leans campaign side, now states it"| V["Activation"]
  B -->|"No lean, picks campaign side"| N["None of the three"]
  C -->|"Switches to campaign side"| K["Conversion"]
  C -->|"Stays or hardens"| H["No gain; backlash if the campaign caused hardening"]
```

The tree covers the main paths. An undecided person may also stay undecided (no change) or move to the other side.

#### Worked example, step 2: did the campaign cause it?

Sorting **describes** movement. It does not show that the video caused it, because people might have moved anyway.

Suppose the promotion system had randomly left out another 1,000 residents with the same starting mix, and none of them saw the video. This is your **comparison group**.

| Starting group | Saw campaign | Comparison | Difference |
| --- | --- | --- | --- |
| Supporters still saying "keep" (of 400) | 392 | 380 | +12 |
| Leaners now saying "keep" (of 200) | 90 | 60 | +30 |
| "Close" now saying "keep" (of 250) | 10 | 8 | +2 |
| No lean now saying "keep" (of 150) | 15 | 12 | +3 |
| **Total "keep"** | **507** | **460** | **+47** |

The campaign added 47 supporters, or 4.7 percentage points, not 10.7. The other 6 points would have appeared without it. Its largest contribution was activation (30 people). Its reinforcement showed up as supporters who did **not** drift away.

#### Abstract rule

> **A campaign outcome is classified by where the person started, not where they ended. It is credited to the campaign only by comparison with what would have happened without it.**

Two people who both say "keep" afterwards can be three different stories: reinforced, activated or converted.

### First-Principles Mechanism & Misconceptions

#### Why conversion tends to be the rare one

A message does not land on a blank surface.

1. **Selection:** people more often watch sources that fit their existing leaning.
2. **Interpretation:** someone who already disagrees has reasons ready to dismiss or reread the message.
3. **Conversation:** friends and family often share their circumstances and leanings, and so support the existing position.

Reinforcement asks a person to change nothing. Activation asks them to state what already fits them. Conversion asks them to give up a position and perhaps disagree with people around them. **[Inference]** This difference in what is being asked helps explain the ordering.

A ranked feed can affect selection, but it is not the only source of these filters. The 1940 voters had no feed.

> [!question] Predict → Refute → Repair  
> "Support jumped from 40% to 51% after the campaign, so 11 in every 100 residents switched sides." What is wrong?

> [!check]- Answer & Why  
> **Predict:** the tempting picture is a crowd crossing from "close" to "keep."
>
> **Refute:** in the night market data, only 10 of 1,000 residents switched from "close" to "keep," which is 1 in 100. Most of the increase came from undecided leaners.
>
> **Repair:** a before-and-after total shows the net change (gains minus losses). It does not show who moved. Track the same people from their starting positions, then use a comparison group to assign cause.

#### Where the rule stops

"Rarely" does not mean "never." Persuasion is a **conditional effect**: it depends on the audience, the setting and the message.

Later researchers pooled many experiments run during real US campaigns and added their own. For campaign contact and advertising, their best estimate of the effect on candidate choice in general elections was zero. The same work found that such efforts can persuade in primaries and ballot measure elections. [mediawell.ssrc.org](https://mediawell.ssrc.org/citation/the-minimal-persuasive-effects-of-campaign-contact-in-general-elections-evidence-from-49-field-experiments/)[escholarship](https://escholarship.org/content/qt103775sx/qt103775sx.pdf?t=qamtj9)

So do not stretch this into "media do nothing." It is a finding about particular methods, outcomes and elections. It does not settle whether media change factual beliefs or which issues seem important (agenda-setting).

The same discipline applies to propaganda. The needle picture predicts that exposure moves whoever receives it. Your job is to ask who received it, where they started and what changed.

### The Route: Two-Step Flow

#### Concrete scenario

Lina reads the council agenda and follows the market dispute closely. Her neighbour Ramon skips the video. At dinner he asks Lina, "What's this about the market?" She explains it, adds that the proposed new site has no parking, and gives her view.

Lina is an **opinion leader**: an ordinary person who follows a topic more closely than those around her and whom they consult about it.

The **two-step flow** is the route in which messages reach opinion leaders through media, and opinion leaders then pass information and influence to others.

```mermaid
flowchart LR
  C["Campaign video"] -->|"step 1"| L["Lina: opinion leader"]
  L -->|"step 2: explains, filters, judges"| R["Ramon"]
  C -.->|"direct route also exists"| R
```

#### What it adds to "Broadcast or Chain?"

The campaign's promoted video is a **broadcast**. Lina's conversation adds a **person-to-person chain**: campaign → Lina → Ramon, a cascade depth of 2.

An opinion leader is not the same as a hub. A hub is defined by having many links. An opinion leader is defined by being consulted, even by five neighbours. Leadership also depends on the topic: someone may lead on one subject but not another. [sk.sagepub.com](https://sk.sagepub.com/ency/edvol/embed/encyclopedia-of-public-relations-2e/chpt/twostep-flow-theory)

The relay is a **route, not a fourth outcome**. Lina's explanation might reinforce, activate or convert Ramon. She might also argue against the video.

#### Evidence and limits

The idea grew from the 1940 study and was developed in a 1955 book using a survey of 800 women in Decatur, Illinois, covering politics, shopping, fashion and movies. [sk.sagepub.com](https://sk.sagepub.com/ency/edvol/embed/communicationtheory/chpt/twostep-multistep-flow)

It is not a universal law. Support was mixed, even within the original authors' own data. Many people receive messages directly, and influence can pass through more than two steps. **[Inference]** News may reach someone directly while their judgment about it still depends on a conversation. [sk.sagepub.com](https://sk.sagepub.com/ency/edvol/embed/communicationtheory/chpt/twostep-multistep-flow)

To claim a two-step flow, look for evidence of who saw the message, who talked to whom, and what changed afterwards. A large share count alone does not show this.

### Contrasting Cases

*All cases are invented.*

| Case | Starting point → result | Classification | Route |
| --- | --- | --- | --- |
| A state broadcaster's series praises a port project. A viewer who already admired that government admires it more. | Same side → firmer | Reinforcement | Direct |
| A clinic campaign reaches an undecided parent whose circumstances suggest support for longer hours. A coworker explains it, and the parent now says "support." | Lean, no position → that side | Activation | Two-step |
| A shop owner opposed a street closure. After a fellow owner relays sales figures from a trial, she supports it. | Other side → campaign side | Conversion | Two-step |
| **Non-example:** a hashtag gets 3 million views and 200,000 likes. No one recorded starting positions. | Unknown | **Cannot classify** | Unknown |

The second and third cases share a route but differ in outcome. The first shows that reinforcement can be the result of a direct message.

#### Faded example: the bus lane

Among 600 residents, here is what happened. Predisposition was judged by whether a person rides the bus weekly.

| Starting group | Before | Support after |
| --- | --- | --- |
| Supporters | 240 | 228 |
| Undecided riders | 100 | 45 |
| Opponents | 200 | 6 |
| Undecided non-riders, no lean | 60 | 3 |

> [!question] Complete the diagnosis  
> Step 1 is done: the 228 count as reinforcement because they started as supporters and stayed.
>
> 2. Label the 45, the 6 and the 3.
> 3. Find total support before and after, and the change in percentage points.
> 4. In a randomly assigned comparison group with the same starting mix, 35 of 100 undecided riders came to support the lane. How much activation can you credit to the campaign?

> [!check]- Answer & Why  
> 2. The 45 are **activation**: they had a lean and then stated it. The 6 are **conversion**: they crossed from opposition. The 3 are **none of the three**: they had no prior lean.  
> 3. Support went from 240 to $228 + 45 + 6 + 3 = 282$. Of 600, that is 40% to 47%, a rise of 7 percentage points.  
> 4. $45 - 35 = 10$ people, or 10 percentage points **of undecided riders**. The other 35 would be expected to move without the campaign.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, explain why conversion is usually harder than activation.

> [!check]- Answer & Why  
> Activation works with a lean the person already has. Conversion asks them to abandon a stated position, against their habits of selecting and interpreting messages and often against the views of people around them. This is a tendency, not a guarantee.

> [!question] 2. Discrimination  
> A campaign favours a new recycling rule. Classify each person.
>
> - Ana was undecided but leaned in favour; now she supports it.
> - Ben opposed it; now he supports it.
> - Cora supported it; now she supports it more firmly.
> - Dan opposed it; the campaign made him oppose it more strongly.
> - Eli shared the video, but his earlier position is unknown.

> [!check]- Answer & Why  
> Ana: **activation** (lean to position). Ben: **conversion** (crossed sides). Cora: **reinforcement** (already there, now firmer). Dan: **backlash** (moved against the campaign's aim). Eli: **cannot be classified**, because sharing is a behavior that reveals neither his starting point nor necessarily his agreement.

> [!question] 3. Novel transfer  
> A foreign ministry buys promotion on a video app for a series about the peace summit it hosts. It reports 40 million views, says several newsrooms covered the series, and claims it "won over foreign publics." Diagnose the distribution incentives, the possible agenda-setting, and the persuasion limits.

> [!check]- Answer & Why
>
> - **Distribution incentives:** the ministry wants a favourable image. The platform earns from paid promotion and may also gain attention to sell if people engage. Newsrooms have their own incentive to cover stories that fit their news values and attract audiences.
> - **Agenda-setting:** newsroom coverage could raise the summit's salience, and outlets could influence one another (intermedia agenda-setting). Check coverage volume before and after, and whether the summit itself would have drawn that coverage anyway.
> - **Persuasion limits:** views show exposure only. Ask who watched, where they started, and how a comparison group changed. Expect that reinforcement among sympathetic viewers is a live possibility, but do not assert it without data.
> - **Route:** check whether opinion leaders, such as people others consult about that country, relayed or disputed the series.

> [!question] 4. Spiral link  
> Lina sees the market video, tells Ramon about it, and Ramon then attends the council hearing. What is the cascade depth to Ramon? Which rung of the Outcome Ladder did you observe, and does it show conversion?

> [!check]- Answer & Why  
> Depth is **2** (campaign → Lina → Ramon). Attending is **behavior**. It does not show conversion: you do not know his earlier position, or even which side he attended to support. It also does not prove the video or Lina caused him to go.

### Retention Anchors

**Primitives**

- **Reinforcement:** already on that side → stays or grows firmer.
- **Activation:** has a lean but no stated position → takes that side.
- **Conversion:** on the opposing side → switches.
- **Two-step flow:** media → opinion leader → others.

**Causal edges**

- Predisposition → shapes selection and interpretation → affects which movement is likely.
- Starting position + later position → outcome label.
- Comparison group → shows how much movement the campaign added.
- Opinion leader → relays, filters or disputes the message.

**Refuted misconceptions**

- "Campaigns mainly switch sides." Reinforcement and activation can account for much of what happens.
- "A higher total means many converts." A total hides who moved.
- "Views prove persuasion." Views are exposure.
- "Rare conversion means media have no effect." Other outcomes, including what people treat as important, can still change.
- "Everyone influential is a hub." A person consulted by a few neighbours can be an opinion leader.
