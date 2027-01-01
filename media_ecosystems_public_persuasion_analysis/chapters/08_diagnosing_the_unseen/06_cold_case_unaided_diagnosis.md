## Cold Case: Unaided Diagnosis

### Advance Organizer

**Where you are:** This is Unit 55 of 55, the end of "Diagnosing the Unseen."

**What you bring:** From Calibrated Verdicts, you can state a claim no more strongly than its evidence allows, say what would overturn it, and say where it stops applying.

**The problem this solves:** A new controversy does not arrive labeled "agenda-setting case" or "disinformation case." It often mixes a viral clip, a government and a platform fight at once.

Two ideas are new here:

- **Integrated diagnosis** means running all three lenses on one case, showing how they connect, and ending with one calibrated verdict. The lenses are distribution incentives, agenda-setting and persuasion limits.
- **Transfer to a hybrid case** means applying those lenses to an unfamiliar mix of events by rebuilding the explanation from the mechanisms in front of you.

> [!question] Entry Prediction  
> A clip goes viral. A foreign state broadcaster airs it. A platform removes it. A colleague says: "This is the 2016 Russian troll campaign again, so people are being brainwashed."
>
> Which is the bigger problem?
>
> - **A.** Nothing much. Similar cases have similar results.
> - **B.** The colleague has borrowed facts and an outcome that this case has not shown.
> - **C.** The only problem is that 2016 was too long ago.
>
> Commit to a letter and write one sentence explaining it.

> [!check]- Answer & Why  
> **B.** The resemblance suggests things to check, such as fake accounts or hidden sponsors. It does not show that they are present. It also does not show that anyone changed their mind. As you will see below, "brainwashed" is not even a good summary of what researchers measured in the 2016 Twitter case.

### Concrete-to-Abstract Model

#### Four cases, and what each one lends you

**A business collapse.** BuzzFeed once got more than half its traffic from outside platforms. When BuzzFeed News closed in 2023, the chief executive wrote that he had been slow to accept that large platforms would not supply the distribution or money that free, social-first journalism needed. The mechanism is platform dependency. You met a related squeeze in Answers Without Clicks, where an answer shown on someone else's page removes the visit that paid the maker. [niemanlab](https://www.niemanlab.org/2023/04/a-history-of-buzzfeed-news-part-ii-2017-2023/)[CBS News](https://www.cbsnews.com/amp/chicago/news/buzzfeed-news-shutting-down-job-cuts)

**An agenda-setting study.** In Chapel Hill during the 1968 US election, McCombs and Shaw found that the issues news outlets stressed closely matched the issues undecided voters called important. A match alone leaves the direction-of-cause problem: news may lead the public, or follow it. Later experiments by Iyengar and Kinder randomly varied what viewers saw on TV news, which gave stronger evidence that coverage can raise an issue's importance.

**An influence campaign.** A study of US Twitter users in 2016 found that 1% of users received 70% of exposures to Russian Internet Research Agency accounts. It found no relationship between that exposure and changes in attitudes, polarization or voting. This covers measured effects on one platform among the people studied. It does not show that no campaign ever matters. [mediawell.ssrc.org](https://mediawell.ssrc.org/?p=74557)[scitechdaily](https://scitechdaily.com/?p=242806)

**A feed experiment.** In a 2023 experiment on X, turning the ranked feed on for seven weeks moved some political opinions in a conservative direction, while turning it off had no comparable effect. Neither switch significantly changed affective polarization or self-reported partisanship. Affective polarization means dislike and distrust of the other political side. [alexandria.unisg.ch](https://www.alexandria.unisg.ch/handle/20.500.14171/125544)

Each case lends you a **mechanism to test**. None lends you a verdict.

#### The structure

```mermaid
flowchart TD
    A["New case: set famous comparisons aside"] --> B["Grade each fact: observed, inferred, unknown"]
    B --> C["Distribution lens: who carries it, pays and gains?"]
    B --> D["Agenda lens: which issue rose, in what frame?"]
    B --> E["Persuasion lens: who saw it, and what changed?"]
    C -->|"reach supplies story material"| D
    D -->|"coverage adds exposure"| E
    D -.->|"a platform fight becomes a new thing to share"| C
    C --> F["Test each causal claim against a rival explanation"]
    D --> F
    E --> F
    F --> G["Verdict: claim, grade, overturning evidence, scope"]
```

**The invariant** (what stays the same in every case): trace who moved the content and why, then what rose on the public's issue list, then what changed in whom. Grade every step, because evidence for one step is not evidence for the next.

#### The routine

| Step | Ask | Common trap |
| --- | --- | --- |
| 1. Sort facts | What was observed, inferred or unknown? | Treating an accusation as a finding |
| 2. Distribution | Who are the makers, carriers, funders and audiences? What does each gain? | Assuming one mastermind |
| 3. Agenda | Did coverage or salience (felt importance) rise? Which frame? | Ignoring an outside event that drove both |
| 4. Persuasion | Did exposure, factual belief, attitude or behavior change? | Counting views as changed minds |
| 5. Link and judge | How did one step feed the next? What else explains it? | Writing three separate mini-essays |

### Worked → Faded Practice + Misconception Repair

#### Worked example: the port lease clip (invented case)

**The facts**

- A clip claims that a foreign company's lease on a port in Estara will ban local fishing boats. The published lease contains no such ban.
- A local fishing group posts it. Within one hour, 200 accounts created that week repost it with identical captions.
- Shares run in generations of 200, 500, 600, then 300.
- A neighboring government's openly labeled broadcaster airs it.
- The video app Loopa removes the 200 accounts and the clip, citing coordination. Critics call this censorship.
- The clip had 2,000,000 views. A petition against the lease has 6,000 signatures.
- Weekly newspaper stories on the lease go from 4 to 60. Of the 60, 36 are mainly about the removal.
- In polls, those naming the lease a top issue go from 5% to 17%. Opposition to the lease goes from 48% to 49%.

**Step 1: Distribution**

The **reproduction number R** is the size of one sharing generation divided by the size of the one before:

$$
\frac{500}{200}=2.5 \qquad \frac{600}{500}=1.2 \qquad \frac{300}{600}=0.5
$$

The cascade grew while R was above 1, then shrank.

- **Observed:** The burst of new accounts with identical captions points to orchestrated seeding.
- **Unknown:** Who ran those accounts. The broadcaster airing the clip does not show that its government created them.
- **Inferred:** The fishing group's worry is a real grievance that others may have exploited.
- **Incentives:** Loopa sells attention but also faces stakeholder pressure over what it carries. The broadcaster is state funded and may aim to weaken support for the lease. That objective is inferred.

*Why this order?* Separating the *act* (coordination) from the *actor* (unknown) stops the most dramatic story from filling the gap.

**Step 2: Agenda-setting**

Coverage rose $60 \div 4 = 15$ times. The removal made up $36 \div 60 = 60\%$ of the later stories. Salience rose $17 - 5 = 12$ percentage points.

The likely path is clip → broadcaster and newspapers → public attention. One outlet's choices feeding another's is intermedia agenda-setting. The dominant frame appears to be **censorship**, not **lease terms**, although confirming that requires reading the stories, not only counting them.

**Rival explanation:** A scheduled parliamentary vote could have raised coverage and concern together. Check the dates.

*Why count the removal separately?* The platform's remedy became news. It may have drawn more attention to the lease, but without a counterfactual (what would have happened with no removal), that stays unknown.

**Step 3: Persuasion limits**

The petition amounts to $6{,}000 \div 2{,}000{,}000 \times 1{,}000 = 3$ signatures per thousand views. Views are not unique people, and signers may not all have seen the clip.

Opposition moved only 1 point, with no comparison group. Ordinary polling noise could produce that. Activation of people already concerned is possible. Broad conversion is not shown. Belief in the fishing ban was never polled, so it is unknown.

**Step 4: Link and judge**

> **Verdict:** Coordinated accounts helped seed a false claim (observed coordination and false claim; sponsor unknown). Media pickup and a removal dispute plausibly raised the lease's salience (inferred). The evidence does not show a broad change in attitude. Finding a scheduled vote that explains the coverage timing would weaken the agenda claim. This verdict covers these weeks in Estara only.

**Evidence-matched remedy:** Publish the relevant lease terms to address the factual gap. Act on the coordinated accounts and disclose the evidence. Do not treat every worried fisher as part of the network.

#### Faded practice: labeled cooking videos (invented case)

The government of Kessia funds creators to make cooking videos as public diplomacy, meaning an effort to shape how foreign audiences see the country. A platform adds "state-funded" labels. Creators say it is also hiding their videos.

| Group | Typical views before | Typical views after |
| --- | --- | --- |
| Labeled creators | 80,000 | 50,000 |
| Similar unlabeled creators | 80,000 | 64,000 |

A survey finds that 40% of video viewers see Kessia favorably, compared with 28% of non-viewers.

**Done for you (distribution):** Kessia is the funder, creators are makers, the platform is the carrier and foreign viewers are the audience. The funding is observed. The platform's motive for labeling is not established.

> [!question] Your step
>
> 1. Use a difference in changes to assess the views.
> 2. Does the favorability gap show that the videos built soft power (influence through attraction)?
> 3. Name one fact you would need for the agenda lens.

> [!check]- Answer & Why
>
> 1. Labeled views fell by 30,000. Comparison views fell by 16,000. The extra fall is $30{,}000 - 16{,}000 = 14{,}000$. This fits an effect of the label, but does not show deliberate hiding. Viewers may have skipped labeled videos, or the ranking may have responded to that skipping. The comparison also assumes both groups would otherwise have changed alike.
> 2. No. People who already liked Kessia may be more likely to watch. Predisposition is a confounder here. Random assignment or repeated surveys of comparable people would help.
> 3. Useful facts include whether news coverage of Kessia or of the labeling dispute changed, which frame it used, and what came first. Without them, the agenda verdict is "unknown," which is a legitimate result.

#### Misconception repair: "Find the most similar famous case and reuse its answer"

Matching feels efficient, but two cases can look alike and differ in sponsor, audience, timing or outcome. Use a famous case to write a question: "Was there coordination here?" Then answer it with this case's evidence.

Matching also smuggles in slogans. Three need repair.

**"Propaganda injects beliefs."** This is the hypodermic-needle model: a message goes in and the audience changes. Exposure can be concentrated, and predispositions shape responses. Check who saw the message and what measurably changed.

**"Fact-checks always backfire."** Experiments in four countries found that fact-checks raised factual accuracy, with no instances of backfire identified. The opposite slogan, "a correction will change their politics," also fails. In US experiments, corrections improved accuracy, including among the candidate's supporters, without measurably changing attitudes toward him. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC8449384)[papers.ssrn.com](https://papers.ssrn.com/abstract=2995128)

**"Ranking alone causes polarization."** Ranking can matter. One 2024 experiment on X reported that reordering partisan hostility in feeds changed affective polarization. Other feed changes, including the one above, did not significantly change it. As in your polarization loop maps, also check elite conflict, partisan media and identity sorting. A ranking effect does not make ranking the only driver. [arxiv](https://arxiv.org/html/2411.14652v2)

### Exit Check (Production & Transfer)

> [!question] Explain the mechanism  
> Why can a close resemblance to a famous case still produce a wrong diagnosis? Use the words *mechanism* and *evidence*.

> [!check]- Answer & Why  
> Resemblance can suggest which **mechanism** might be operating, but only **evidence** from the new case can show that it is. Surface features, such as a foreign broadcaster or a removal, do not establish who organized the activity, what raised salience or whether attitudes changed. Each is a separate link that can fail.

> [!question] Unaided diagnosis (invented case)  
> In Tovia, a comedian starts a dance challenge mocking a planned electricity price rise.
>
> - Videos spread in generations of 900, 2,700, 5,400, then 2,700.
> - Tovia's energy ministry secretly pays 50 creators to praise the plan.
> - A foreign state broadcaster calls the challenge "a nation in revolt."
> - Between the third and fourth generations, the app Vidra reduces the ranking of political content. Critics allege government pressure.
> - Weekly news stories on electricity prices go from 10 to 50.
> - Those naming prices a top issue go from 20% to 44%. Opposition to the rise goes from 70% to 71%.
> - A rally draws 1,500 people after 3,000,000 challenge views.
> - The minister then delays the price rise. A headline says, "The dance forced a retreat."
>
> Write all three lenses, connect them, and give a calibrated verdict on the headline. Include a rival explanation, overturning evidence and a scope limit.

> [!check]- Answer & Why  
> **Distribution.** R is $2{,}700 \div 900 = 3$, then $5{,}400 \div 2{,}700 = 2$, then $2{,}700 \div 5{,}400 = 0.5$. The dance is a low-friction participation format. The comedian's start looks organic, though that alone does not rule out hidden help. The ministry's payments are hidden-source (gray) persuasion that imitates independent support. Vidra's ranking change is observed, while government pressure is an allegation.
>
> *Why be careful?* R was already falling before the change, from 3 to 2. The later drop may reflect the change, fading interest, a shrinking pool of likely joiners or a mix. Comparable content or places without the change would help separate these.
>
> **Agenda.** Stories rose fivefold and salience rose 24 points. The challenge plausibly contributed, but a new bill or price announcement could have raised both. The broadcaster supplies a "revolt" frame. The facts do not show that domestic outlets adopted it. The paid posts may aim at cheerleading or displacing criticism, but their effect is unknown.
>
> **Persuasion limits.** Opposition was already high and moved 1 point. With no comparison group, no attitude effect is shown. The rally equals $1{,}500 \div 3{,}000{,}000 \times 1{,}000 = 0.5$ attendees per thousand views. The challenge may have activated people who already opposed the rise.
>
> **Link.** An easy format spread an existing complaint, news coverage may have raised its priority, and higher priority may have increased pressure on the minister. The last two links are inferred.
>
> **Verdict.** "The dance forced a retreat" is **not established**. The timing fits, but budget talks, an approaching election or pressure from lawmakers could explain the delay. Dated internal records showing the delay was decided before the challenge would overturn a causal role. Records showing officials changed course in response to it would support one. Any conclusion applies to this episode and this delay, not to viral challenges generally, and a delay is not a cancellation.
>
> **Remedy.** Require disclosure of the ministry's paid posts, and ask Vidra to publish the ranking rule, its dates and any government requests.

**Self-check:** A complete answer separates act from actor, salience from attitude, and sequence from cause. It also says "unknown" at least once where the facts run out.

### Retention Anchors

**Core primitives**

- **Distribution:** maker, carrier, funder, audience and what each gains
- **Agenda:** which issue rose, through whom and in what frame
- **Persuasion:** exposure, factual belief, attitude and behavior, kept separate
- **Verdict:** claim, evidence grade, rival, overturning evidence and scope

**Causal edges to test**

- Incentives and seeding → reach
- Reach → possible news pickup
- Coverage → possible salience
- Exposure plus predisposition → reinforcement, activation, conversion or no measurable change
- Platform action → possible new dispute and new coverage

**Boundary conditions**

- Coordination does not identify the sponsor.
- Views do not count people or changed minds.
- Before-and-after timing does not establish cause.
- A finding from one platform, period or audience may not carry to another.
- No detected effect is not proof of zero effect.

**The habit to keep:** Let famous cases supply your questions, and let the case in front of you supply your answers.
