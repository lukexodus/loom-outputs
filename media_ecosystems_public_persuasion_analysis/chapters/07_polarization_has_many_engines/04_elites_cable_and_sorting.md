## Elites, Cable, and Sorting

> **Quick refreshers.** A *party* is an organization competing to run the government. A *policy issue* is a question about what government should do. *Partisan identity* is the feeling of belonging to a party. In the last unit, some measures of polarization began rising before social feeds existed.

### Advance Organizer

You already know that a feed can push hostile content. This unit adds three drivers that need no feed at all, and asks how you could tell them apart.

This matters for diagnosis. If you blame every public fight on ranking, you will miss causes that would keep operating after the feed changed.

Four terms to have ready:

- **Affective polarization:** disliking or distrusting the *people* in the other party.
- **Feeling thermometer:** a survey item that asks how warmly you feel toward a group, from 0 to 100.
- **Elites:** people with an unusually large public voice in politics, such as officeholders, candidates and party leaders.
- **Cable:** television delivered through a paid wired package with many channels.

> [!question] Entry Prediction  
> Dolores, 71, has never used social media. Over 20 years her dislike of the other party has grown sharply. Name two things that could have done this. For one of them, say what you would check.

> [!check]- Answer & Why  
> Plausible answers include party leaders fighting more, a switch to one-sided TV news, or her friends, church and neighborhood coming to lean the same way politically. A good check compares her with something: people like her without the channel, or the timing of her change against the timing of the leaders' change.
>
> Why this matters: "she watches a partisan channel and dislikes the other side" does not show which came first. People who already feel that way may choose the channel. That is the direction-of-cause problem.

### Intuition to Formalism

#### Concrete: three changes in one living room

**Change 1: the leaders move apart.** Dolores's representatives used to vote with the other party fairly often. Now they rarely do. Even a careful, balanced newscast reports more party-line fights, because that is what is happening. This is **elite polarization**.

**Change 2: the business of news changes.** A broadcaster competing with only a few others has reason to avoid driving away half the audience. A cable package holds many channels, so one channel can profit from a smaller, loyal slice. It earns from ads and from fees bundled into the cable bill. (This is *Who Pays Shapes What Gets Made* again.) Dolores switches to a nightly show that consistently favors her side. This is **partisan media**.

**Change 3: her identities line up.** Once, her church and neighbors included supporters of both parties. Now nearly everyone who shares her religion, town and lifestyle also shares her party. This is **identity sorting**. An insult to her party now feels like an insult to all of those at once.

#### Representational: where each driver enters

```mermaid
flowchart LR
    E["Elite polarization<br/>leaders move apart"] --> N["More party conflict<br/>to report"]
    E --> C["Stronger party cues<br/>'what my side thinks'"]
    N --> P["Partisan media<br/>one-sided selection"]
    N --> H["Dislike of the<br/>other side"]
    C --> H
    P --> H
    S["Identity sorting<br/>identities stack on party"] --> H
    R["Feed ranking"] --> H
    H -.->|"demand for one-sided news"| P
    H -.->|"voters reward fighters"| E
```

[Inference] The dashed arrows are plausible reinforcing loops. The studies in this unit do not establish how large they are.

#### Abstract: the rule

| Concept | Definition | What changes |
| --- | --- | --- |
| **Elite polarization** | Party leaders and officeholders take positions farther apart | The choices and cues offered to the public |
| **Partisan media** | Outlets whose story selection and commentary consistently favor one side | The news diet of those who receive it |
| **Identity sorting** | Religion, region, ethnicity, ideology or lifestyle increasingly line up with party | What feels at stake in a party fight |

**Invariant:** a rise in polarization can have several drivers at once. To credit one, you need a comparison where *that driver differs* while the others are about the same.

### Worked Example: Isolating a Cable Channel

*All numbers here are invented to show the method.*

The "gap" is warmth toward one's own party minus warmth toward the other. Some areas happened to get a new partisan channel and others did not.

| Areas | Gap before | Gap after | Change |
| --- | --- | --- | --- |
| Channel arrived | 30 | 41 | +11 |
| No channel | 30 | 38 | +8 |

**Step 1: find each change.** $41-30=11$ and $38-30=8$. *Why:* we care about movement, not just where each area ended.

**Step 2: subtract the changes.** $11-8=3$ points. *Why:* national leaders and national trends reach both kinds of area, so the shared movement cancels out. This is a difference in changes.

**Step 3: state what the 3 means.** It estimates the added effect of the channel's *arrival*, averaged over everyone in those areas, including non-viewers. *Why:* we compared places, not viewers with non-viewers.

**Step 4: check the comparison.** Were the two groups of areas already drifting apart before the channel arrived? Did the company choose areas that were already leaning that way? *Why:* either would be a confounder.

**Step 5: state what is left over.** The shared 8 points could include elite polarization, sorting or something else. This comparison **cannot** divide them. Nor should you assume separate drivers add up neatly, since each can strengthen another.

### Faded Example: How Much Could Sorting Add?

*Numbers are again invented.* Compare people with the same issue attitudes. "Mixed" people have identities pulling toward different parties. "Sorted" people have identities all pointing one way.

- Mixed partisans have a gap of 33, and sorted partisans have a gap of 45.
- The share who are sorted rises from 20% to 50%. Each group's own gap stays the same.

**Step 1 (done for you):** the earlier average is $0.8\times33+0.2\times45=35.4$.

> [!question] Your steps  
> **Step 2:** What is the later average?  
> **Step 3:** How much did the average rise?  
> **Step 4:** What must be true before you say sorting *caused* that rise?

> [!check]- Answer & Why  
> **Step 2:** $0.5\times33+0.5\times45=39.0$.
>
> **Step 3:** $39.0-35.4=3.6$ points. The average rose although neither group changed, because more people moved into the higher-gap group.
>
> **Step 4:** Sorting itself must raise hostility. It could run the other way: people who already dislike the other party may drop friends, churches or labels that don't fit. Following the same people over time would help show which changed first.

### First-Principles Mechanism and Misconceptions

#### Elite polarization: the menu and the cues

A *roll-call vote* records how each legislator voted. In the US Congress, a measure built from these votes shows that both parties have moved farther from the center since the early 1970s, Republicans more so. [pewresearch](https://www.pewresearch.org/?p=8598)

Why would that reach Dolores? Reporters follow what officials say and do (indexing to official debate), and leaders supply the quotes and events (source agenda-building, from *Who Feeds the Press?*). Leaders can also change *how* people decide. In experiments, researchers varied whether people were told the parties were far apart on an issue. When polarization was high, people leaned more on party endorsements and less on the substance of arguments. That shows an effect on opinion formation, not a direct measure of dislike. [jou.ufl.edu](https://realgoodcenter.jou.ufl.edu/researchinsights/baad-news-people-let-politicians-tell-them-what-to-think/)[wcas.northwestern.edu](https://faculty.wcas.northwestern.edu/jnd260/pub/Druckman%20Peterson%20Slothuus%20APSR%202013.pdf)

#### Partisan media: selection more than brainwashing

One-sided outlets choose *which* events get airtime (agenda-setting) and how to present them (framing).

Two studies get around the direction-of-cause problem:

- **A natural experiment.** Where a channel sits in the cable lineup affects how much it gets watched. Martin and Yurukoglu used those positions to estimate effects, and concluded that cable news does increase ideological polarization among viewers. For the same added viewing time, MSNBC's estimated effect was an imprecise zero, meaning no clear effect could be detected. [web.stanford.edu](https://web.stanford.edu/~ayurukog/cable_news.pdf)
- **Random assignment.** Broockman and Kalla paid a random subset of regular Fox News viewers to watch CNN. This produced large effects on factual perceptions of current events and shifted some attitudes, but not partisanship. Most returned to Fox once payments stopped. The study tested one direction only, so it cannot tell you the size of the effect on viewers of left-leaning channels. [Social Sciences +2](https://news.yale.edu/2022/04/13/partisan-media-cable-viewers-shift-attitudes-after-changing-channel)

This is not a hypodermic-needle effect. Viewers bring predispositions and choose their channels. Nor does it show that a single fact-check would turn a partisan around. The experiment changed weeks of news diet, and partisan loyalty still held.

#### Identity sorting: more riding on one fight

When identities align, people can see the other party as different from them in many ways at once. In research by Lilliana Mason, better-sorted partisans reacted with more anger and enthusiasm to political threats and reassurances. The messages could be varied experimentally, but people's sorting was not randomly assigned. A study across many countries also examined whether hostility is stronger where political divisions line up with non-political ones. [mediawell.ssrc.org](https://mediawell.ssrc.org/?p=78075)[pure.uva.nl](https://pure.uva.nl/ws/files/88493199/1_s2.0_S0261379421000573_main_1_.pdf)

#### Misconception: "Only online media can polarize people"

> [!question] Predict  
> If online media were the main engine, which age group should show the fastest rise in polarization: the heaviest internet users or the lightest?

> [!check]- Answer & Why  
> That account predicts the heaviest users, who tend to be younger.
>
> **Refute:** in US data from 1996 to 2016, polarization increased the most among the groups least likely to use the internet and social media. Cable evidence above also shows an offline route.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC5635884)  
> **Repair:** online media can be one driver among several. The age pattern limits how much of the trend the internet plausibly explains. It does not show that the internet has no effect, and older people can be reached indirectly by stories that start online.

#### The opposite mistake: feed ranking is everything, or nothing

The experiments give a mixed and specific picture:

- Replacing ranked feeds with chronological ones on Facebook and Instagram in 2020 produced no detectable change in polarization. [nature](https://www.nature.com/articles/s41586-026-10098-2.pdf)
- A 2026 study of X found that turning ranking on shifted some political attitudes, but neither switching direction changed partisanship or affective polarization. [prosocialdesign](https://www.prosocialdesign.org/citations/the-political-effects-of-xs-feed-algorithm)
- A different X experiment reranked hostile partisan posts. Showing more of them increased polarization, and showing fewer decreased it. [science](https://www.science.org/doi/10.1126/science.adu5584)

So ask which platform, which ranking change, which outcome and for how long.

#### What evidence separates the drivers?

| Driver | Pattern you would expect | Helpful test | What the test leaves open |
| --- | --- | --- | --- |
| Elite polarization | Leaders move first, and the public follows party cues | Vary what people hear about the parties' positions; compare timing | A short experiment does not explain a decades-long trend |
| Partisan media | Larger change where the outlet is more available or watched | Channel position; randomly assigned viewing | Effects on people who would never watch |
| Identity sorting | More hostility among sorted people with similar issue attitudes | Follow the same people as their identities align | Other differences between sorted and mixed people |
| Feed ranking | Change after the ranking rule changes | Randomly assign feeds | Other platforms, longer periods, indirect effects |

### Contrasting Cases

| Case | What happens | Reading | Why |
| --- | --- | --- | --- |
| **A. The balanced bulletin** | A neutral newscast reports that a legislature now splits on party lines in nearly every vote | Elite polarization | The split is in the leaders; the outlet is reporting it |
| **B. The nightly show** | A channel gives hours to the other party's scandals and little time to its own side's | Partisan media | Selection consistently favors one side |
| **C. The stacked town** | Party comes to match religion and region, with no change in local media | Identity sorting | More identities now ride on each party contest |
| **Non-example** | Neighbors argue fiercely about a new bus route, but supporters and opponents come from both parties | Disagreement, not party polarization | The conflict does not follow party lines |

Cases A and B can both feature shouting politicians. To separate them, ask what the outlet **chose to leave out or play up** compared with what actually happened. A single clip cannot answer that.

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> For each of the three new concepts, explain in one sentence how it can raise hostility without any feed ranking.

> [!check]- Answer & Why
>
> - **Elite polarization:** leaders farther apart supply more party conflict and make party cues weigh more in judgments.
> - **Partisan media:** a consistently one-sided selection changes what its audience knows, thinks about and evaluates.
> - **Identity sorting:** aligned identities make a party fight feel like a fight over many parts of oneself.
>
> Each answer needs a causal step. Saying only "politicians are polarized, so people are too" names a link without explaining it.

> [!question] 2. Discrimination  
> Classify each:  
> (a) Lawmakers who once formed joint voting blocs now almost never do.  
> (b) Supporters of one party increasingly come from rural areas and one religious group, while the other party's do not.  
> (c) A radio station regularly covers only one party's failures.

> [!check]- Answer & Why  
> (a) **Elite polarization**, because the change is among officeholders.  
> (b) **Identity sorting**, because social identities are lining up with party.  
> (c) **Partisan media**, because the outlet's selection favors one side. It need not be online or even televised.

> [!question] 3. Novel transfer  
> In an unfamiliar country, hostility between two parties has risen over ten years. Four things happened: a one-sided satellite TV channel launched in some provinces; party leaders stopped forming coalitions; party came to match language group; and an inflammatory video went viral last month. A minister says, "The video caused this." Diagnose the claim and name one test each for two of the other drivers.

> [!check]- Answer & Why  
> **The claim:** a video from last month cannot have started a ten-year rise. It might add to it, but you would need before-and-after measures and a comparison group. View counts show reach, not attitude change.
>
> **Possible tests:**
>
> - **Channel:** compare changes in provinces that got it with similar provinces that did not, and check earlier trends.
> - **Leaders:** check whether their split came before the public's, and whether people shift when told where their party stands.
> - **Sorting:** follow the same people and see whether identity alignment comes before rising hostility.
>
> **Conclusion:** several drivers are plausible. The facts given do not rank them.

> [!question] 4. Spiral link  
> Why might a cable channel's funding reward one-sided content, and how can party leaders help supply it?

> [!check]- Answer & Why  
> **Who pays:** a loyal audience slice supports ad sales and strengthens the channel's case for carriage fees, so keeping that slice attached can matter more than appealing broadly. This is an incentive, not proof that every channel responds the same way.
>
> **Who feeds:** leaders provide statements, conflicts and guests at low cost to the channel. The channel chooses which to amplify, and leaders learn which kinds get airtime.

### Retention Anchors

**Primitives**

- Elite polarization: **leaders** move apart.
- Partisan media: **selection** favors a side.
- Identity sorting: identities **stack** on party.

**Causal edges**

- Leader split → party conflict and cues → public judgments
- Audience incentive → one-sided selection → beliefs and attitudes among those reached
- Aligned identities → more at stake → stronger emotional reactions

**Evidence habit**

- Find a comparison where one driver differs and the others are about the same.
- State which outcome moved: facts, issue attitudes, partisan identity or dislike of the other side.

**Refuted**

- "Only online media can polarize."
- "The feed algorithm explains it all," and also "ranking never matters."
- "Partisan media simply brainwash whoever is exposed."
