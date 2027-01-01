## Who Feeds the Press?

### Advance Organizer

In **Chapel Hill: What to Think About**, you saw that the issues the news stresses tend to become the issues the public sees as important. In **Broadcast or Chain?**, you saw that spread can come from one big sender or pass from person to person.

This unit moves one step upstream and asks **who sets the news agenda**. By the end, you should be able to trace an issue from an official, an activist group or a viral post into the news, and say where it is likely to stall.

Three plain terms first:

- A **source** is a person or group that gives a journalist information.
- A **news release** is a ready-written announcement that an organisation sends to reporters.
- A **wire service**, such as Reuters or the Associated Press, sells ready-written news to many outlets.

> [!question] Entry Prediction  
> Three things happen in the same week. Which is most likely to be in national news three weeks later, **with competing views**?
>
> - **A.** A video of a flooded school gets 8 million views. No group or official responds.
> - **B.** A parents' group gives one local paper its air-quality test results. A week later, the health minister and an opposition lawmaker publicly disagree about them.
> - **C.** A ministry announces a new road. Every party welcomes it.
>
> Commit to one answer and a one-line reason.

> [!check]- Answer & Why  
> **B is the best bet.** It has organised people supplying material, an outlet that took it, and officials in open conflict. The conflict produces new events and gives reporters two sides to report.
>
> A has reach but nothing new to report after the first day. C may get plenty of coverage on day one, but there is little dispute to keep it going. This is a forecast about likelihood, not a guarantee.

---

### Intuition to Formalism

#### Concrete: water in Flint

In April 2014, the US city of Flint, Michigan, switched its water supply to the Flint River. Residents complained about the water, and officials maintained that it was safe. The crisis ran for more than a year before it reached the national spotlight. [mediamatters](https://www.mediamatters.org/research/2016/02/02/analysis-how-michigan-and-national-reporters-co/208290)

In 2015, outside researchers and a local doctor produced evidence of lead, and the state was pushed to concede a problem. The governor declared a state of emergency on January 5, 2016, and President Obama declared one on January 16. [mediamatters](https://www.mediamatters.org/research/2016/02/02/analysis-how-michigan-and-national-reporters-co/208290?page=1)[pewresearch](https://www.pewresearch.org/journalism/essay/searching-for-news/)

A Pew Research Center study describes three phases: 2014, when the contamination became public; 2015, when it became a major local issue; and 2016, when it reached national news. [pewresearch](https://www.pewresearch.org/?p=88092)

#### Representational: trace the handoffs

| Stage | Who pushed | What reporters could use | How far it got |
| --- | --- | --- | --- |
| 2014 | Residents | Complaints, discoloured water | Mostly local |
| 2015 | Residents, researchers, a doctor | Test data, expert statements | Strong local issue, some wider notice |
| January 2016 | Governor, then President | Emergency declarations | Heavy national coverage |

The harm did not begin in January 2016. What changed was **who was talking** and **what they handed the press**.

```mermaid
flowchart TD
    O["Officials"] --> G1
    A["Activists and organised groups"] --> G1
    V["Viral post"] --> G1
    G1{"Gate 1: does an outlet pick it up?"}
    G1 -- "No" --> S1["Stall: stays outside the news"]
    G1 -- "Yes" --> G2{"Gate 2: do other outlets follow?"}
    G2 -- "No" --> S2["Stall: one-outlet story"]
    G2 -- "Yes" --> G3{"Gate 3: do officials openly disagree?"}
    G3 -- "No" --> S3["Narrow range of views, often fades sooner"]
    G3 -- "Yes" --> L["Wider range of views, often runs longer"]
```

#### Abstract: one name for each force

**1. Source agenda-building.** Sources work to get their issue, and their angle on it, into the news. A common tool is the **information subsidy**: material such as news releases and interviews that does part of the reporter's work for free. [ijoc](https://ijoc.org/index.php/ijoc/article/download/11220/2793)

**2. Intermedia agenda-setting.** "Intermedia" means between media. Outlets influence what *other outlets* cover. Research has usually found that elite outlets such as The New York Times and national wire services shape coverage elsewhere. [ijoc](https://ijoc.org/index.php/ijoc/article/download/11220/2793)

**3. Indexing to official debate.** The range of views in the news tends to follow the range of debate among mainstream government voices. To "index" here means to set one thing by another. If leading officials split, critics get more room. If officials agree, other views are less likely to be sought out. [sk.sagepub.com](https://sk.sagepub.com/ency/edvol/embed/politicalcommunication/chpt/indexing-theory)

**The working rule** `[Inference: a simplified synthesis of these three research traditions]`:

> An issue travels when someone **supplies** it, outlets **copy one another** in covering it, and officials **disagree** about it. Where one of these is missing, look for the stall there.

---

### First-Principles Mechanism & Misconceptions

#### Why would a newsroom accept a handout?

Use made-up but simple numbers. A reporter costs $200 per 8-hour day. Each story gets 20,000 ad impressions at a CPM of $5, so it earns $20 \times \$5 = \$100$.

| Story | Reporter time | Cost | Revenue minus cost |
| --- | --- | --- | --- |
| Original investigation | 2 days | $400 | $\$100 - \$400 = -\$300$ |
| Rewritten news release | 1 hour | $25 | $\$100 - \$25 = +\$75$ |

The source has paid much of the **per-story cost**. A newsroom that is short of money and staff has a strong incentive to accept, and the source gets its wording closer to the audience.

#### Why copy other outlets, and why follow officials?

- **Copying lowers risk.** If a respected outlet or wire service has run a story, an editor has a ready signal that it counts as news. With limited news slots, missing what everyone else has looks costly.
- **Officials can make things happen.** They pass laws, spend money and hold hearings, so their disputes look consequential. They are also easy to reach and safe to quote.

#### Misconception: "Journalists set the agenda with no upstream influence"

> [!question] Predict  
> Researchers sampled UK "quality" newspapers (the more serious national papers) in 2006. What share of articles came wholly or mainly from news releases or wire copy: about 10%, 30% or 60%?

> [!check]- Answer & Why  
> **Refute:** the Cardiff University study estimated 60% of press articles and 34% of broadcast stories came wholly or mainly from such ready-made sources.  
> [orca.cardiff.ac.uk](https://orca.cardiff.ac.uk/id/eprint/18439/1/quality%20%26%20independence%20of%20british%20journalism.pdf)  
> Read this carefully. The figure combines public relations material with wire copy, so it does **not** mean 60% were rewritten releases. It also covers one country in short sample periods.
>
> **Repair:** journalists still choose what to run (gatekeeping), but they often choose from a menu that others have prepared.

Do not swing to the opposite error, that journalists only pass things along. They reject material, check claims and sometimes dig up stories no source wanted told.

#### Where the model stops working

- **Dramatic events** such as a major disaster can force coverage without anyone promoting them.
- **Indexing** was built to explain coverage of government policy, especially foreign affairs. It says little about celebrity or product news, and research support for it is mixed. [sk.sagepub.com](https://sk.sagepub.com/ency/edvol/embed/politicalcommunication/chpt/indexing-theory)
- **Feed ranking** is one force that shapes attention. Sources, other outlets and officials are others.
- **Coverage is not persuasion.** Reaching the news can raise issue salience. It does not show that anyone's factual beliefs, attitude or behaviour changed. To test that, you need a comparison group.

#### Worked example: the ferry video (hypothetical)

A passenger posts a clip of rotting life jackets on a ferry. It gets 2 million views.

| Step | Diagnosis | Why |
| --- | --- | --- |
| 1. Supply | A viral post offers a vivid clip. | Embedding it is cheap, though someone still has to check it. |
| 2. Pickup | A local news site embeds it. | Low cost and likely referral traffic. |
| 3. Hop | A wire service confirms it and writes it up. | Many outlets can now run it at little extra cost. This is the intermedia step. |
| 4. Debate | The transport ministry says the problem is fixed. No lawmaker or inspector disputes this. | Indexing predicts that the ministry's account will dominate. |
| 5. Forecast | A short burst, then a stall at Gate 3. | There is no official conflict and no new event. A hearing or a leaked inspection report could change this. |
| 6. Limit | Riders may not avoid ferries. | Views and coverage do not measure behaviour. |

#### Your turn: faded example

A video app removes posts by a street vendors' association. The association sends reporters screenshots and a written statement. A technology news site runs the story.

Steps 1 and 2 are done: the **supply** is an organised group's ready-made evidence, and the **pickup** is one specialist outlet.

> [!question] Complete steps 3 to 5  
> What would you watch at the hop? What would widen the debate? What is your forecast if neither happens?

> [!check]- Answer & Why
>
> - **Hop:** watch for a wire service or major general-news outlet following the technology site. That moves it beyond a specialist audience.
> - **Debate:** watch for officials taking opposing sides, such as a lawmaker calling the removal unfair while a regulator defends it.
> - **Forecast:** without either, expect a brief specialist story. The supply was good enough to pass Gate 1, but nothing carries it through Gates 2 and 3.
>
> The screenshots show that posts were removed. They do not by themselves show whether the removal was wrongful.

---

### Contrasting Cases

#### Case 1: Flint (built from below)

Local outlets and residents kept the issue alive, while national media largely overlooked it until 2016. This shows slow source agenda-building and a late jump between levels of media. [mediamatters](https://www.mediamatters.org/research/2016/02/02/analysis-how-michigan-and-national-reporters-co/208290)

#### Case 2: Nicaragua (following the official range)

W. Lance Bennett studied New York Times coverage from 1983 to 1986 of US policy toward Nicaragua, including funding for the contra rebels. Opinion in the paper tended to move with opinion in Congress. The correlations between the two were between .63 and .76, where 0 means no straight-line link and 1 means they move in perfect step. [comm1a.stanford.edu](https://comm1a.stanford.edu/readings/zaller-gov-helper.pdf)

This is not proof of cause. One criticism is that the study failed to measure Congressional opinion independently of the Times. Influence could also run from the paper to Congress. [comm1a.stanford.edu](https://comm1a.stanford.edu/readings/zaller-gov-helper.pdf)

#### Case 3: Kony 2012 (huge reach, short run)

Invisible Children's video passed 100 million views in about a week and drew a wave of news. Attention then fell, and the April follow-up action drew weak turnout.

`[Inference]` Broad official sympathy for stopping Joseph Kony left little government dispute to sustain a policy debate. Much of the argument that did arise concerned the video and its makers. Other causes of the fade are possible, including the usual drop in novelty.

#### Side by side

| Case | Main upstream force | What to learn |
| --- | --- | --- |
| Flint | Residents and experts, later officials | A real problem can wait a long time at the local level. |
| Nicaragua | Congressional debate | Official conflict affects *which views* appear. |
| Kony 2012 | Organised group using a viral video | Reach can open Gate 1 without sustaining a debate. |
| **Non-example:** readers see many crime stories and then rank crime as more important | News acting on the public | This is ordinary agenda-setting. None of the three new concepts is shown. |

---

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can a well-prepared news release raise an issue's chance of coverage? Why does that not guarantee it?

> [!check]- Answer & Why  
> It is an information subsidy: it lowers the newsroom's per-story cost. It does not guarantee coverage because editors still have limited slots and judge news value. A cheap story that seems dull or untrustworthy can still be rejected.

> [!question] 2. Discrimination  
> Name the concept in each.
>
> - **a.** A TV newsroom assigns a story after seeing it lead a major newspaper.
> - **b.** A charity sends reporters a finished report with quotes and photos.
> - **c.** News discussion of a tax turns more critical after the governing party splits over it.

> [!check]- Answer & Why
>
> - **a. Intermedia agenda-setting:** one outlet's choice affects another's.
> - **b. Source agenda-building:** a non-news group is supplying the issue and its angle.
> - **c. Indexing:** the range of news views widens along with official debate.
>
> The test is to ask who is influencing whom.

> [!question] 3. Novel transfer  
> Country X's government wants readers in neighbouring Country Y to favour its new dam. It sends Y's newsrooms a free video and a ready-written article. One small site in Y prints the article unchanged. No other outlet follows, and officials in Y say nothing.
>
> Diagnose the distribution incentive, the mechanism, the stall point and the persuasion limit. Name one development that would change your forecast.

> [!check]- Answer & Why
>
> - **Incentive:** free material gives the small site a story at very low cost. X gains its preferred wording without owning the outlet.
> - **Mechanism:** source agenda-building through an information subsidy.
> - **Stall:** Gate 2. No other outlet has followed, and there is no official debate to widen coverage.
> - **Limit:** one published article does not show how many people saw it, believed it or changed their attitude.
> - **What could change it:** a lawmaker in Y objects that the dam threatens the river downstream. Conflict could attract larger outlets, but the debate might turn **against** X's preferred angle.

> [!question] 4. Spiral link: scores and Kony  
> A press officer is rewarded only for the number of outlets that repeat her release. What might go wrong? How does Kony 2012 warn against the same shortcut?

> [!check]- Answer & Why  
> Pickup count is a **proxy metric**. Under **Goodhart's law**, making it the target can spoil it as a measure. She might chase low-quality sites that copy anything, or overdramatise the release. The count rises even if informed coverage and real effects do not.
>
> Kony 2012 shows the same gap from the audience side: very high views did not translate into matching follow-up action. Count the result you care about, not only the spread.

---

### Retention Anchors

**Primitives**

- **Source agenda-building:** sources work to get issues and angles into the news.
- **Information subsidy:** ready-made material that lowers a newsroom's cost.
- **Intermedia agenda-setting:** outlets affect what other outlets cover.
- **Indexing:** the range of news views tends to follow the range of official debate.

**Causal edges**

- Ready-made material → lower per-story cost → better chance of pickup
- Respected outlet or wire pickup → more outlets follow
- Official disagreement → wider range of views and often a longer run
- More coverage → can raise salience, which is not the same as changing minds or behaviour

**Refuted**

- "Journalists set the agenda alone." They choose, but much of what they choose from is supplied from upstream.
- "Viral means it will stay in the news." Reach can pass Gate 1 and still stall.

**Field question:** *Who supplied it, who copied it, and who in power disagrees?*
