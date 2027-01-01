## Would It Have Happened Anyway?

### Advance Organizer

In the 2010s, some news outlets cut writers to make room for video, and layoffs often followed. "Pivot to video" became a joke for a company's last try before job cuts. Facebook, a major carrier of that video, admitted in 2016 that it had overstated average viewing time by counting only views longer than three seconds. [niemanlab](https://www.niemanlab.org/2021/09/well-this-puts-a-nail-in-the-news-video-on-facebook-coffin/)[Fortune](https://www.fortune.com/2019/10/07/facebook-lawsuit-settlement-inflated-video-data-advertisers/)

So did the switch to video sink those outlets, or were they already sinking? Most claims that a message, campaign or platform "changed things" hide a question like this.

| You can already ask | This unit adds |
| --- | --- |
| Who made it, who carried it, who paid? | Who gains if you believe it worked? |
| How many people did it reach? | What did it change in them? |
| How did it spread through links and hubs? | Would that change have happened anyway? |

> [!question] Entry Prediction  
> A food bank posts a video asking for donations. You are offered three pieces of evidence (all invented). Which best shows that the video caused donations?
>
> - **A.** Weekly donors rose from 200 to 300 after the video went up.
> - **B.** In a survey, 15% of people who watched it donated, against 5% of people who did not.
> - **C.** A coin flip decided which people on an email list were sent the video. 8% of those sent it donated, against 5% of those not sent it (1,000 people in each group).

> [!check]- Answer & Why  
> **C.** It has a smaller gap than B, but it is the only one where chance decided who got the video. In A, something else may have changed that week, such as a holiday. In B, people chose to watch, and those who already care about the food bank are likely both to watch and to give.

### Intuition to Formalism (Concreteness Fading)

#### Start with one person

Maya watches the video and donates $10. Did the video cause that?

To know for sure, you would need to see the same Maya, in the same week, **without** the video. That unseen version is the **counterfactual**: what would have happened to the same people if the message had not reached them.

```mermaid
flowchart LR
    M["Maya, this week"] --> S["Sees the video"]
    M -.-> N["Does not see it"]
    S --> D["Donates: we observe this"]
    N -.-> U["Unknown: the counterfactual"]
```

You can never observe both paths for one person. You can, however, find a stand-in.

#### Move to groups

A **comparison group** (often called a *control group*) is a set of similar people who did not get the message. What they do estimates what the message group would have done without it.

This links to your work on base rates. A comparison group gives you a **live base rate**: how often the action happens, at the same time, without this message.

The stand-in is only good if the two groups are alike. **Random assignment** means letting chance, such as a coin flip, decide who gets the message.

#### Worked Example 1: chance decides

The food bank has 2,000 people on its email list.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the counterfactual | What would the video group have done without the video? | It fixes what "caused" means. |
| 2. Build the stand-in | A coin flip splits the list into two groups of about 1,000 | Neither the food bank nor the reader picks who sees it. |
| 3. Use rates | Video: $80/1000 = 8\%$. No video: $50/1000 = 5\%$ | Rates allow a fair comparison of groups. |
| 4. Subtract | $8\% - 5\% = 3$ percentage points, or 30 extra donors per thousand | This is the estimated effect. |
| 5. Check the limits | Could be partly luck. Applies to this list, video and week | A result has a range where it holds. |

With groups of 1,000, a gap this large would be unusual from luck alone. With groups of 10, it would tell you almost nothing.

Notice that 5 of every 100 donated **without** the video. Counting all 80 donors as the video's work would overstate its effect.

#### Worked Example 2: people decide for themselves

Now return to evidence B. Suppose 500 people watched and 1,500 did not. Split each group by whether the person had donated before.

|  | Watched: donated / people | Did not watch: donated / people |
| --- | --- | --- |
| Past donors | 72 / 400 = **18%** | 36 / 200 = **18%** |
| Everyone else | 3 / 100 = **3%** | 39 / 1,300 = **3%** |
| All combined | 75 / 500 = **15%** | 75 / 1,500 = **5%** |

Overall, watchers gave at three times the rate. Among similar people, the gap is zero. Why? Most watchers were past donors, who give more often with or without a video.

Past donation is a **confounder**: a third thing that affects both who gets the message and what they do afterward.

```mermaid
flowchart TD
    subgraph A["People choose for themselves"]
        C["Past donor: the confounder"] --> W["Watches video"]
        C --> G["Donates"]
        W -. "effect unclear" .-> G
    end
    subgraph B["Chance chooses"]
        F["Coin flip"] --> V["Gets video"]
        P["Past donor"] --> H["Donates"]
        V -->|"effect can be measured"| H
    end
```

In the lower picture, past donors still give more. But the coin flip spreads them about evenly across both groups, so they cannot explain a large gap.

#### Faded Example: you finish it

A news app flips a coin for each of 10,000 users. About half get a morning reminder. (Numbers invented.)

| Step | Work |
| --- | --- |
| Last week, both groups | 5% opened the app |
| This week, reminder group (5,000) | 450 opened it |
| This week, comparison group (5,000) | 350 opened it |
| Effect of the reminder | **You fill this in** |

> [!question] Faded Step  
> How much did the reminder add? What is wrong with saying "opening rose from 5% to 9%, so the reminder added 4 points"?

> [!check]- Answer & Why  
> The reminder group is at $450/5000 = 9\%$ and the comparison group at $350/5000 = 7\%$. The reminder added **2 percentage points**, or 20 per thousand.
>
> The other 2 points of the rise happened without any reminder. Perhaps big news broke that week. A before-and-after figure mixes the reminder with everything else that changed.

#### The rule

$$
\text{effect} = \text{what happens with the message} - \text{counterfactual}
$$

$$
\text{estimate} = \text{rate in message group} - \text{rate in comparison group}
$$

The estimate is trustworthy only to the degree that both groups **would have behaved alike without the message**.

### First-Principles Mechanism & Misconceptions

#### Why chance works

A coin does not know who is loyal, angry, young or bored. So every trait, including traits nobody thought to measure, tends to split evenly. After that, a gap between groups comes from the message or from luck, and luck matters less as groups grow.

When two things move together, check four routes:

| Route | Example |
| --- | --- |
| Message causes change | A reminder leads people to open the app. |
| Arrow runs backward | A hub posts about a topic **because** it is already rising. |
| Confounder drives both | Past donors watch more and give more. |
| Luck | A few small groups happen to differ. |

A reinforcing loop can run both of the first two at once: sharing raises popularity, and popularity raises sharing.

#### Where the method stops

- **Leaks:** if the message group forwards the video to the comparison group through their links, the measured gap shrinks.
- **Delay:** a check after one day can miss an effect that takes a month, or catch one that soon fades.
- **Averages:** the result does not say which individual person changed.
- **Transfer:** a result from one audience, message and period may not hold in another.
- **No coin flip:** sometimes it is impossible or unfair. Use the closest comparison you can, and say which rivals remain.

#### Misconception 1: "They rise together, so one caused the other"

> [!question] Predict  
> In 1968, researchers in Chapel Hill, North Carolina, found that the topics local voters called most important closely matched the topics the news stressed. Did this show that the news put those topics on voters' minds?

> [!check]- Answer & Why  
> **Not by itself.** The arrow could run backward, with newsrooms covering what people already cared about. Real events could also drive both. The study by McCombs and Shaw gave a famous name, **agenda-setting**, to the idea that news shapes which topics people treat as important. A match alone cannot fix the direction.
>
> **Repair:** let chance set the timing. In a later study, researchers worked with 48 mostly small outlets, which published on agreed subjects on randomly assigned dates. Social media discussion of the broad topic rose by about 62.7% of one day's volume, or 13,166 extra posts over the week. That supports a causal effect on what people **talked about**.  
> [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pubmed/29123065)[dspace.mit.edu](https://dspace.mit.edu/handle/1721.1/119647)  
> Watch the base: 62.7% of one **day** is roughly 9% of a whole **week**, if days are similar [Inference].

#### Misconception 2: "It changed afterward, so the message did it"

> [!question] Predict  
> An outlet moves to video. A year later it has lost half its staff. Did the move cause the loss?

> [!check]- Answer & Why  
> **You cannot tell yet.** An outlet already losing money may be more likely to try a risky switch **and** more likely to lay people off. Earlier money trouble is a possible confounder [Inference].
>
> **Repair:** compare with outlets in similar money trouble that did not switch. Even then, no coin decided who switched, so other differences may remain. A journalism research site noted that outsiders could not see all the factors behind each publisher's decision. The overstated viewing figures are documented. How much of any one collapse they caused is a separate claim. [niemanlab](https://www.niemanlab.org/2018/10/did-facebooks-faulty-data-push-news-publishers-to-make-terrible-decisions-on-video/)

#### Misconception 3: "Propaganda injects beliefs straight into people"

*Propaganda* is messaging built to push people toward someone's goal. The "hypodermic needle" picture says it works like an injection: you receive it, so you believe it.

> [!question] Predict  
> Before the 2016 US election, a Russia-based operation ran fake accounts posing as ordinary people. Did Twitter users who saw more of these posts shift their views much more than others?

> [!check]- Answer & Why  
> A study linking surveys to users' Twitter feeds found no measurable change in attitudes, voting, or how far apart people's views were. Just 1% of users received 70% of the exposures, mostly people already strongly committed to one side, and the posts were far outnumbered by those from news media and politicians.  
> [tcd](https://www.tcd.ie/news_events/articles/voting-behaviour-in-2016-us-presidential-election-not-affected-by-foreign-disinformation-campaigns-on-twitter/)[The Intercept](https://theintercept.com/2023/01/10/russia-twitter-bots-trump-election/)  
> **Repair:** being reachable is not the same as being changed. Who sees a message is often shaped by what they already believe.
>
> **Limits:** chance did not decide who saw the posts, and this was one platform. It does not prove the whole campaign had no effect. A lead author warned against that conclusion. [tcd](https://www.tcd.ie/news_events/articles/voting-behaviour-in-2016-us-presidential-election-not-affected-by-foreign-disinformation-campaigns-on-twitter/)

#### Misconception 4: "A fact-check will flip loyal supporters"

A *fact-check* tests a public claim against evidence.

> [!question] Predict  
> Supporters of Donald Trump read a correction of one of his 2016 claims. What changes: their belief about the fact, their opinion of him, both, or neither?

> [!check]- Answer & Why  
> In experiments, corrections made factual beliefs more accurate, including among supporters, but did not measurably change attitudes toward Trump.  
> [eprints.soton.ac.uk](https://eprints.soton.ac.uk/497059/)  
> **Repair:** "knows the fact better" and "supports the person less" are two different outcomes. Fact-checks are not useless, and correcting people does not usually make them dig in. A separate set of tests across 52 topics saw no such backfire. [bpb-us-e1.wpmucdn.com](https://bpb-us-e1.wpmucdn.com/sites.dartmouth.edu/dist/5/2293/files/2021/03/trump-corrections.pdf)

#### Misconception 5: "The ranking algorithm alone drives people apart"

A *ranking algorithm* is a computer rule that picks and orders your posts. *Polarization* here means people moving further apart and disliking the other side more.

> [!question] Predict  
> Polarization rose in the US from 1996 to 2016. If the internet were the only cause, which age group should show the largest rise: young or old?

> [!check]- Answer & Why  
> The young, who used it most. Instead, researchers found the largest increases among groups least likely to use the internet and social media, which suggests their role was limited. This rules against "sole cause". It does not show zero effect.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC5635884)  
> **Repair:** two coin-flip studies add detail.
>
> - In 2020, moving Facebook and Instagram users to a newest-first feed changed what they saw and cut time spent, but did not significantly change polarization over three months. The research was a partnership with Meta, which owns both.
> - On X in 2023, among 4,965 users over seven weeks, switching the ranked feed on moved some political opinions in a conservative direction, while switching it off had no comparable effect.  
>   [How do social media feed algorithms affect attitudes and behavior in an election campaign? +2](https://dare.uva.nl/id/d481168f-5e57-4e41-bfe0-c447851bde8b)  
>   These have **different counterfactuals**. "Take the ranking away from someone used to it" is not "never give it to them". Ranking can matter for some outcomes, on some platforms, without being the only force.

#### Persuasion limits: ask what changed

| Outcome | What it does **not** automatically show |
| --- | --- |
| Saw it (reach) | That anyone talked about it |
| Talked about a topic | That opinions changed |
| Got a fact right | That loyalty changed |
| Changed an opinion | That behavior changed |

Each row needs its own comparison. Also check incentives: whoever sells reach gains if you count every later action as its effect.

### Contrasting Cases

**The ad test.** eBay tested paid links at the top of search results by switching them off in 68 US market areas for 60 days and comparing sales with other areas. The experiments found returns far smaller than estimates made without experiments. Ads influenced new and infrequent users, but not the frequent users who accounted for most spending, so average returns were negative. [haas.berkeley.edu](https://newsroom.haas.berkeley.edu/research/study-finds-paid-search-ads-dont-always-pay-4/)[nber](https://www.nber.org/papers/w20171)

| Case | Who decided exposure? | Comparison | Fair conclusion |
| --- | --- | --- | --- |
| Small-outlet study | Chance (which dates) | Weeks without the stories | The stories **increased** talk on those topics. |
| eBay ad test | The experiment | Areas keeping the ads | Earlier estimates **overstated** the effect. |
| Russian accounts study | Users' own follows and networks | Users seeing fewer posts | No meaningful **link** found; weaker for cause. |
| **Non-example:** "Our hashtag got 2 million views!" | Unknown | None | Reach was reported. **No effect** was shown. |

A view count is still useful. It answers "how far?", not "what changed?"

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why can random assignment handle a confounder that nobody has thought of?

> [!check]- Answer & Why  
> Chance ignores every trait, so measured and unmeasured traits tend to split evenly between groups. Any leftover difference is luck, which matters less in larger groups. Matching people by hand only covers the traits you remembered to record.

> [!question] 2. Discrimination  
> "The new feed ranking made users angrier." Which evidence best supports this?
>
> - **(a)** Angry comments doubled after the switch.
> - **(b)** Heavy users of the new feed post more angry comments than light users.
> - **(c)** A coin flip gave half of accounts the new ranking, and angry comments per 1,000 accounts were higher in that half over the same weeks.

> [!check]- Answer & Why  
> **(c).** It compares the same period, uses rates, and lets chance decide. In (a), a heated news event could explain the rise. In (b), angrier people may simply use the app more, so the arrow may run backward or a confounder may drive both.

> [!question] 3. Novel transfer  
> A shoe company's dance challenge gets 40 million views. The agency paid to run it reports that sales rose 12% the following month, which was also back-to-school month. Give: (i) the incentive to watch, (ii) the missing comparison, (iii) one rival explanation, (iv) a better test, (v) what the views do show.

> [!check]- Answer & Why
>
> - **(i)** The agency gains if the client believes the campaign worked.
> - **(ii)** What sales would have been that month without the challenge.
> - **(iii)** Back-to-school shopping would raise shoe sales anyway. A price cut is another possible rival.
> - **(iv)** Before launch, let chance pick which regions get the paid promotion, then compare sales per 1,000 residents over the same weeks. Videos can leak across regions, which would shrink the gap. The test measures what the **promotion** added.
> - **(v)** Reach, as the platform counts it. Views may include repeats, and they are not buyers.

> [!question] 4. Spiral link: counts, shares and base rates  
> A video gets 10 views. Eight last 1 second and two last 21 seconds. Find the average over all views, then over only views longer than 3 seconds. Why does it matter?

> [!check]- Answer & Why  
> All views: $(8 \times 1 + 2 \times 21) / 10 = 50/10 = 5$ seconds.
>
> Views over 3 seconds: $42/2 = 21$ seconds.
>
> Removing short views shrinks the base from 10 to 2 and makes the audience look far more interested. Check **who is counted** before asking what caused anything.

### Retention Anchors

**Primitives**

- **Counterfactual:** what would have happened to the same people without the message.
- **Comparison group:** the stand-in for that unseen path; a live base rate.
- **Random assignment:** chance decides who gets the message.
- **Confounder:** a third thing affecting both exposure and outcome.

**Causal edges**

- Self-chosen exposure → groups may differ from the start → gaps can mislead.
- Random exposure → groups alike on average → the gap estimates the effect, plus luck.
- Reach → does not by itself → belief, loyalty or action.

**Refuted shortcuts**

- "Rose together" does not mean one caused the other.
- "Changed afterward" does not mean the message did it.
- Seeing propaganda is not automatic conversion.
- A fact-check can correct a belief without changing loyalty.
- Ranking can matter, but it is not shown to be the sole driver of polarization.

**The one move:** when told a message changed people, ask **"Compared with what?"** and then **"What else could explain it?"**
