## Map the Polarization Loops

### Advance Organizer

**Where you are:** This is Chapter 7, Unit 49 of 55. You have studied causes of polarization one at a time. Now you put them on one page.

**What you need from earlier:**

- **The follow list remembers:** A follow list is a stock, so it builds up over time and keeps supplying posts after whatever built it has changed.
- **Elites, cable, and sorting:** Politicians moving apart, partisan TV, and party identity lining up with other identities can all matter without any feed.
- **Audit the diet:** Count everything a person takes in before deciding they live in an echo chamber.

**Problem solved:** A platform says, "We fixed the algorithm." You will be able to say what that fix could change and what it leaves running.

The outcome here is **affective polarization**: how coldly people feel toward the other party. It is often measured with a "feeling thermometer," a warmth rating from 0 to 100.

> [!question] Entry Prediction  
> A random group of consenting Facebook and Instagram users gets posts in newest-first order instead of ranked order for three months around a US election.
>
> 1. Does their hostility toward the other party fall a lot, fall a little, or show no clear change?
> 2. Name one source of hostility this switch cannot reach.
>
> Commit to both before opening the answer.

> [!check]- Answer & Why  
> **No clear change.** In the 2020 experiment, leaving the ranked feed sharply cut time and activity on the platforms, but did not significantly change issue or affective polarization over three months.  
> [semanticscholar](https://www.semanticscholar.org/paper/How-do-social-media-feed-algorithms-affect-and-in-Guess-Malhotra/f48409576a7b05ec99dcc44429e655bcc6992bdb)  
> **Sources it cannot reach** include TV, politicians' conduct, and how party lines up with other identities.
>
> **Why this matters:** The switch clearly changed what people experienced. Changing an experience is not the same as changing a feeling that has many sources. This result also does not show that *every* ranking change does nothing, as you will see below.

### Concrete-to-Abstract Model

#### Case 1: A business collapse

US local papers once relied heavily on classified ads. Those ads moved to cheaper online sites, which broke part of the paper's cross-subsidy bundle (one product's revenue paying for another).

One study compared similar counties that had and had not lost a newspaper. Where a paper closed, split-ticket voting fell by 1.9%. Split-ticket voting means picking different parties for different offices on one ballot. [news.syr.edu](https://news.syr.edu/wp-content/uploads/2025/10/Darr-Hitt-Dunaway-Newspaper-Closures-jqy051.pdf)

The likely path runs from less local news, to more national news, to more reliance on party labels. This was not random assignment, and it measured voting rather than warmth.

#### Case 2: A coordinated influence campaign

Russia's Internet Research Agency ran disguised accounts on Twitter during the 2016 US election. A study linking users' surveys to their feeds found that 1% of users accounted for 70% of exposures. It found no measurable changes in attitudes, polarisation, or voting behaviour tied to that exposure. [tcd](https://www.tcd.ie/news_events/articles/voting-behaviour-in-2016-us-presidential-election-not-affected-by-foreign-disinformation-campaigns-on-twitter/)

The campaign was real. The picture of a hypodermic needle, injecting beliefs into a whole public, does not fit. This study covers one platform and one period, so it does not prove zero effect everywhere.

#### Case 3: Agenda-setting

In experiments published in 1987, Shanto Iyengar and Donald Kinder showed viewers TV newscasts edited to carry extra stories on a chosen problem. Viewers then rated that problem as more important.

Coverage can therefore shift *which fights feel urgent*. Whether that also deepens hostility is a further step, which these experiments did not establish.

#### From cases to one drawing

A **multi-driver causal map** is a drawing with:

- one outcome
- several **drivers** (things that push the outcome up or down)
- each driver's loop, showing whether the outcome feeds back into it
- links between the drivers

In the map below, an arrow means "more of this leads to more of that" unless it says "less." **R** marks a reinforcing loop and **B** marks a balancing loop. Each arrow is a claim to check, not a proven fact.

```mermaid
flowchart TD
    H["HOSTILITY toward the other party<br/>(stock)"]

    H -->|R1| E["Engagement with hostile posts"]
    E --> K["Ranking shows more of them"]
    K --> H
    K --> C["Creators make more of them"]
    C --> E

    H -->|R2| F["One-sided follow list<br/>(stock)"]
    F --> H
    F --> K

    H -->|R3| A["Loyal partisan audience"]
    A -->|revenue| M["Outlets sharpen partisan coverage"]
    M --> H
    L["Local news closes"] -->|readers turn national| A

    H -->|R4| V["Voters reward combative politicians"]
    V --> P["Politicians move apart and attack"]
    P --> H
    P -->|coverage follows officials| M

    S["Identity sorting"] --> H

    H --> T["Some people tire and tune out"]
    T -->|"B1: less"| E
```

Read one loop aloud. In R3, hostility builds a loyal audience, that audience brings revenue, revenue rewards sharper coverage, and coverage adds hostility. No ranking step appears anywhere in it.

#### The stock in the middle

Think of hostility as water in a tub with several taps and a slow drain. Closing one tap slows the filling. The water already in the tub stays until it drains, and the other taps keep running.

<!-- tapestry-visual:start id=ch07.it06.v1 -->
![A bathtub with four taps. The ranking tap is closed, three others pour in, and a small drain lets water out slowly.](Attachments/ch07_it06_v1.webp)
*One closed tap leaves three running and the tub still full.*
<!-- tapestry-visual:end id=ch07.it06.v1 -->

The water is hostility and each tap is a driver. **Where the analogy breaks:** real taps are not independent. A higher water level can open them further (the reinforcing loops), and shutting one can change the flow from another.

#### Leverage point

A **leverage point** is a spot on the map where a change that someone can actually make would noticeably weaken the loops feeding the outcome. To judge a candidate, ask four things:

| Question | Why it matters |
| --- | --- |
| How much flows through here? | A vivid arrow may be a weak one. |
| How many loops does it touch? | Cutting a shared link can reach several. |
| Who can change it, and do they gain by doing so? | A lever nobody will pull changes nothing. |
| What delay or stock sits after it? | Results may arrive slowly or fade. |

**The invariant:** A fix acts only on the paths that run through it. Other paths keep running, and built-up stocks change slowly.

### Worked → Faded Practice + Misconception Repair

#### Worked example: "Push hostile posts down"

**Case (invented):** Under pressure from advertisers and lawmakers, a platform announces it will rank hostile political posts lower. Nothing else changes.

**Step 1: Name the outcome.** Hostility toward the other party, not "bad posts seen." *Why:* Fewer bad posts is a step along the way, not the goal.

**Step 2: Find the arrow the fix touches.** It weakens "Ranking shows more of them" in R1. *Why:* Start with the direct action before guessing at side effects.

**Step 3: Trace downstream.** Creators may earn less from hostile posts and make fewer. This takes time. *Why:* Goodhart's law applies. If the platform's hostility score becomes the target, some creators may reword posts to slip past it.

**Step 4: Check the stocks.** The one-sided follow list is still there. The new rule reorders what it supplies but does not empty it. *Why:* Reordering and unfollowing are different acts.

**Step 5: List what is untouched.**

| Driver | Touched? |
| --- | --- |
| Ranking | Yes, directly |
| Creator adaptation | Indirectly, with delay |
| Follow list | Only its ordering |
| Partisan media revenue | No |
| Elite conflict | No |
| Identity sorting | No |
| Local news closures | No |

**Step 6: Judge the leverage.** Ranking is a **real but partial** leverage point. The platform can change it quickly. However, its revenue may depend on engagement, which gives it a reason to weaken or reverse the change.

#### Faded step: your turn

> [!question] Complete the trace  
> **Case (invented):** A foreign state broadcaster runs heavy coverage of a land dispute. Hidden accounts push the same story. Rival politicians trade insults over it, and a subscription-funded commentary channel covers it nightly. The platform responds by switching to a newest-first feed.
>
> Step 1, outcome: hostility between supporters of the two parties. *(done)*  
> Step 2, direct action: ranking by predicted engagement is removed. *(done)*  
> Step 3, downstream: ______  
> Step 4, stocks that remain: ______  
> Step 5, at least three untouched drivers: ______  
> Step 6, is ranking the leverage point? Why? ______

> [!check]- Answer & Why  
> **Step 3:** Creators lose the ranking reward, but frequent posting may now pay off because newest items sit on top. Removing one score creates a new thing to chase.
>
> **Step 4:** The follow list, existing hostility, and the audience the channel has already built.
>
> **Step 5:** The state broadcaster's coverage, the politicians' insults, the channel's subscription loop, and person-to-person forwarding in private chats. Hidden accounts can still post to anyone who follows them.
>
> **Step 6:** Not clearly. The story has several routes that do not depend on ranking. Politicians are driving the dispute, but the platform cannot control them. A strong driver and a reachable lever can be different things.
>
> **Why not blame the foreign campaign alone?** It may exploit a grievance that already exists. Check how far it reached, and among whom, before giving it a large arrow.

#### Misconception repair: "Fix the algorithm and polarization ends"

This claim blends "ranking can matter" with "ranking is the only cause." Three experiments show why the two must be separated.

| Test | What changed | Effect on hostility |
| --- | --- | --- |
| Meta, 2020 | Ranked to newest-first, three months | No significant change |
| X, 2023 | Ranked feed switched on or off, about seven weeks | No significant change, though turning it on moved some policy opinions in a conservative direction |
| X, 2024 | AI tool moved posts with partisan hatred or anti-democratic views up or down, 10 days | Out-party hostility shifted by more than 2 points out of 100 [How do social media feed algorithms affect attitudes and behavior in an election campaign? +2](https://www.semanticscholar.org/paper/How-do-social-media-feed-algorithms-affect-and-in-Guess-Malhotra/f48409576a7b05ec99dcc44429e655bcc6992bdb) |

The third result is important. Its authors judged the shift comparable to about three years of change in US affective polarization. So ranking *can* matter. It is not known whether the effect lasts. [science](https://www.science.org/doi/10.1126/science.adu5584)[eurekalert](https://www.eurekalert.org/news-releases/1107227)

These tests did different things to different feeds. Removing a ranking system is not the same as aiming one against hostile posts.

The X on/off study also shows a stock at work. The ranked feed led users to follow more right-leaning accounts, and they kept following them after it was switched off. [nature](https://www.nature.com/articles/d41586-026-00486-z)

Longer trends point the same way. Across twelve wealthy democracies over four decades, the US had the largest rise in affective polarization, five countries had smaller rises, and six had declines. A technology shared by all of them cannot by itself explain such different paths. [digitaleconomy.stanford.edu](https://digitaleconomy.stanford.edu/publication/cross-country-trends-in-affective-polarization)

**Two tempting replacements also fall short:**

- **"Then fact-check everything."** Corrections can improve factual beliefs. In tests during the 2016 US campaign, they did so even among a candidate's supporters, but left support for the candidate essentially unchanged. A fact is not the same node as a feeling.
- **"Then it is all propaganda."** Case 2 showed that a real campaign can reach a narrow group without measurably moving its attitudes.

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> A platform switches to newest-first. Three months later, hostility is unchanged. A manager concludes, "Our feed never affected anyone." Give two causal reasons why that does not follow.

> [!check]- Answer & Why  
> Any two of these:
>
> - **Stocks:** Follow lists and feelings built earlier can persist after ranking is removed.
> - **Other drivers:** Elite conflict or partisan media may keep hostility up.
> - **Different action:** Removing ranking does not test what happens when ranking actively moves hostile posts down.
> - **Offsetting changes:** The new order may reduce some kinds of harmful content and raise others.
>
> **Why:** "No change in the total after this switch" is narrower than "the feed never affected anyone."

> [!question] B. Transfer to a new case  
> **Case (invented):** A fuel-price protest goes viral. A neighboring state's broadcaster calls it a national uprising. Anonymous accounts share angry clips. A talk-radio network gains listeners by mocking the protesters, while an online channel gains subscribers by mocking the government. Party leaders call each other traitors. The video app promises to "fix polarization" by changing its ranking.
>
> On paper:
>
> 1. Draw at least four drivers with their loops.
> 2. Name the incentives spreading the content and what the coverage puts on the agenda.
> 3. Choose a leverage point.
> 4. State what the ranking fix leaves untouched and one limit on the campaign's persuasive power.

> [!check]- Answer & Why  
> **1. One sound map:**
>
| Driver | Loop back to hostility |
| --- | --- |
| Ranking and creators | Hostility → clip engagement → wider reach → more angry clips → hostility |
| Partisan radio and channel | Hostility → loyal audience → ad or subscription revenue → more mocking → hostility |
| Party leaders | Hostility → supporters reward attacks → more attacks → hostility |
| Follow or subscription lists | Hostility → more one-sided follows → more one-sided content → hostility |
| State broadcaster and hidden accounts | An outside push. Add a loop only if local attention leads them to produce more. |
>
> **2. Incentives and agenda:** The app gains from attention, radio from ad inventory, and the channel from subscriptions. The state broadcaster may gain politically, but the case does not establish its aim. Coverage raises the salience of the protest and frames it as an uprising. Nothing shows that the anonymous accounts belong to that state.
>
> **3. Leverage:** A defensible choice is the party leaders' exchange of attacks, because radio, the channel, and clips may all draw on it. The catch is that leaders may gain from attacking. Ranking is easier to change but reaches fewer routes. Another choice can be right if you say what flows through it, who can change it, and why they would.
>
> **4. Untouched:** Radio, subscriptions, leaders' conduct, the broadcaster's own channels, and identity sorting. Lists already built remain. A persuasion limit is that viral views are not changed minds. The campaign may mainly reinforce or activate people who already agree. You would need exposure data and a comparison group to estimate its effect.

### Retention Anchors

**Core ideas**

- **Multi-driver causal map:** one outcome, several drivers, their loops, and their cross-links.
- **Leverage point:** a changeable spot that can noticeably weaken important loops.

**Causal paths to remember**

- Ranking → exposure → engagement and creator behavior
- Hostility → follow choices → future exposure
- Loyal audience → revenue → sharper coverage
- Elite conflict → coverage and public feeling

**Boundaries**

- A drawn arrow is a claim, not a measurement.
- A strong driver may be hard to change.
- Most studies cited here are from the US or used US participants, so results may differ elsewhere.
- Ranking can matter without being the only engine.

**The one question to carry forward:** *If this fix works exactly as promised, which paths are still running?*
