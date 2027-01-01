## What a Fact-Check Can Move

### Advance Organizer

You are in **Chapter 6, Persuasion Limits**. The last unit showed that one broadcast can move different people in opposite directions. This unit asks what happens when someone answers a false claim with a check. The next unit asks when media effects grow large.

The problem it solves: "It was fact-checked" does not tell you what changed. You need to know **which outcome moved, for how long, and among how many people**.

Two refreshers:

- **The Outcome Ladder:** a message can affect exposure, then factual belief, attitude and behavior, and success on one rung does not prove success on the next.
- **One Broadcast, Opposite Effects:** the same message can land differently depending on the audience's predisposition (their leanings before the message), sometimes producing backlash against the sender's aim.

> [!question] Entry Prediction  
> During the 2017 French presidential campaign, researchers showed voters some misleading statements about refugees by the candidate Marine Le Pen. One randomly assigned group saw only her statements. Another also saw the official figures. A comparison group saw neither.
>
> Compared with the statements alone, what will adding the figures do to (a) factual beliefs and (b) intention to vote for her? Write down both answers.

> [!check]- Answer & Why  
> **(a) Factual beliefs became more accurate. (b) Support did not come back down.** Both the group that saw only the statements and the group that also saw the facts were about 7% more likely to say they intended to vote for her.  
> [cepr](https://cepr.org/article/fake-news-and-fact-checking)  
> The figures answered "what is the number?" They did not necessarily answer "whom do I want to handle this issue?" Those sit on different rungs of the ladder.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete cases

**France, 2017.** This was an online experiment with 2,480 French voters. The statements were persuasive, and the check improved factual knowledge but did not change policy conclusions or support for the candidate. The outcome was stated intention, not a recorded vote. [papers.ssrn.com](https://papers.ssrn.com/abstract=3004631)

**United States, 2016.** Researchers tested journalistic checks of claims by Donald Trump. Corrections reduced false beliefs among supporters of both major candidates, but attitudes toward Trump did not change. [niemanlab](https://www.niemanlab.org/?p=144748)

These two cases involve right-of-center candidates, but do not read that as "only one side updates." In experiments in Argentina, Nigeria, South Africa and the United Kingdom, people on the left, center and right all became more accurate after fact-checks. [eurekalert](https://www.eurekalert.org/news-releases/927221)

#### Step 2: The picture

```mermaid
flowchart LR
    C["Factual correction"] -->|"usually moves it partway"| B["Factual belief"]
    T["Time passing"] -->|"often erodes the gain"| B
    B -.->|"often little carry-over"| A["Attitude"]
    P["Predisposition and party identity"] -->|"help hold it in place"| A
    A -.->|"often little change"| V["Behavior such as voting"]
```

Solid arrows are the stronger, more direct links. Dotted arrows are links you must **not assume**.

#### Step 3: Name the four parts

| Term | Plain meaning | How you detect it |
| --- | --- | --- |
| **Factual correction** | A message saying a specific claim is false or misleading, and showing what the evidence supports | Compare factual belief with a group that got no correction |
| **Attitude persistence** | The liking, support or opposition stays put even after the related belief changes | Belief gap opens, attitude gap stays near zero |
| **Decay** | The correction's effect shrinks over time | Belief gap is smaller at a later measurement |
| **Backfire effect** | A correction makes people believe the false claim *more* | Corrected group ends up *less* accurate than the comparison group |

Backfire is narrower than backlash. Backlash is any movement against a sender's aim. Backfire is specifically a correction strengthening the false belief it targeted.

#### Step 4: Worked example

*All numbers here are invented for practice.* A viral video says a city's new garbage fee is ₱500 a month. It is really ₱50. Researchers randomly assign 2,000 residents: 1,000 see the video only, and 1,000 see the video and then a correction.

| Measure | Video only | Video + correction | Gap (points) |
| --- | --- | --- | --- |
| Knows the real fee, day 0 | 30% | 55% | 25 |
| Knows the real fee, day 14 | 30% | 48% | 18 |
| Knows the real fee, day 42 | 31% | 39% | 8 |
| Opposes the fee, day 0 | 62% | 60% | −2 |
| Plans to vote against the mayor, day 0 | 41% | 41% | 0 |

**1. Isolate the correction's effect.** Subtract the comparison group from the corrected group:

$$
\text{correction effect} = 55\% - 30\% = 25 \text{ percentage points}
$$

*Why:* random assignment makes the groups alike on average, so the video-only group shows the counterfactual (what would have happened without the correction).

**2. Check who is still wrong.** In the corrected group, 45% still do not know the real fee. *Why:* "corrections work" means beliefs improve, not that everyone is fixed.

**3. Measure decay.** The share of the first gain still present is:

$$
\text{day 14: } \frac{18}{25} = 72\% \qquad \text{day 42: } \frac{8}{25} = 32\%
$$

*Why:* a reading taken minutes after a correction can overstate what lasts.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 250" role="img" width="100%">  
<title>Correction gain fading over 42 days, invented data (svg_diagram)</title>  
<line x1="60" y1="200" x2="530" y2="200" stroke="`#888888`" stroke-width="1" />  
<line x1="60" y1="200" x2="60" y2="40" stroke="`#888888`" stroke-width="1" />  
<text x="52" y="204" font-size="11" fill="`#888888`" text-anchor="end">0%</text>  
<text x="52" y="124" font-size="11" fill="`#888888`" text-anchor="end">50%</text>  
<text x="52" y="44" font-size="11" fill="`#888888`" text-anchor="end">100%</text>  
<text x="60" y="24" font-size="12" fill="`#888888`">Knows the real fee (svg_diagram)</text>  
<polyline points="80,112 220,123.2 500,137.6" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<polyline points="80,152 220,152 500,150.4" fill="none" stroke="`#888888`" stroke-width="3" stroke-dasharray="7 4" />  
<line x1="80" y1="112" x2="80" y2="152" stroke="`#f59e0b`" stroke-width="3" />  
<line x1="220" y1="123.2" x2="220" y2="152" stroke="`#f59e0b`" stroke-width="3" />  
<line x1="500" y1="137.6" x2="500" y2="150.4" stroke="`#f59e0b`" stroke-width="3" />  
<text x="88" y="137" font-size="12" fill="`#f59e0b`">25 points</text>  
<text x="228" y="142" font-size="12" fill="`#f59e0b`">18 points</text>  
<text x="490" y="130" font-size="12" fill="`#f59e0b`" text-anchor="end">8 points</text>  
<text x="310" y="114" font-size="12" fill="`#3b82f6`">video + correction</text>  
<text x="310" y="172" font-size="12" fill="`#888888`">video only</text>  
<text x="80" y="218" font-size="11" fill="`#888888`" text-anchor="middle">day 0</text>  
<text x="220" y="218" font-size="11" fill="`#888888`" text-anchor="middle">day 14</text>  
<text x="500" y="218" font-size="11" fill="`#888888`" text-anchor="middle">day 42</text>  
</svg>

The orange gap is the correction's effect. Lines between the measured days only connect the points.

**4. Read the attitude and behavior rungs separately.** A 25-point belief gain came with a 2-point change in opposition and none in vote plans. *Why:* someone can think "it is only ₱50, but I still oppose a new fee."

**The invariant rule**

> Expect a correction to **improve factual belief**, often **lose strength over time**, **rarely backfire**, and **usually leave attitudes and votes about where they were**. Measure each one. Never infer one from another.

> [!question] Faded Example  
> *Invented data.* A post claims a public hospital has closed. It is open.
>
| Measure | Post only | Post + correction |
| --- | --- | --- |
| Knows it is open, day 0 | 40% | 64% |
| Knows it is open, day 21 | 41% | 50% |
| Supports the governor, day 0 | 35% | 34% |
>
> Among the governor's opponents alone, knowledge on day 0 is 12% without the correction and 22% with it.
>
> Find the day-0 effect, the share retained on day 21 and the attitude gap. Did the correction backfire among opponents?

> [!check]- Answer & Why
>
> - **Day-0 effect:** $64 - 40 = 24$ points.
> - **Retained:** the day-21 gap is $50 - 41 = 9$ points, and $9/24$ is about 38%.
> - **Attitude gap:** $34 - 35 = -1$ point, which is very little movement. With real data you would also ask whether a gap this small could be chance.
> - **No backfire:** opponents improved by $22 - 12 = 10$ points. Most (78%) are still wrong, but backfire requires them to be *worse off than without the correction*.

### First-Principles Mechanism & Misconceptions

#### Why belief and attitude come apart

A factual belief answers a narrow question, and a correction supplies direct evidence on it. An attitude rests on many supports: values, experience, party identity and other facts. Changing one support may leave the rest standing.

The original claim can also leave a mark. In experiments on political candidates, Emily Thorson found that even a believed correction did not erase the misinformation's effect on attitudes. [repository.upenn.edu](https://repository.upenn.edu/entities/person/dee9789c-bbe0-4125-9bc2-e0501cd65705)

This also explains a sender's incentive. If a misleading claim wins support and the check does not take it back, making the claim can still pay.

#### Why gains fade, and how sure we are

[Inference] A likely reason is that people forget a detail seen once, while the original claim may keep circulating.

The speed of decay is not a fixed number. In the four-country study, most effects were still visible more than two weeks later. In COVID-19 experiments in the United States, Great Britain and Canada, the gains did not last, even after repeated exposure. Research from the 2020 US election found that effects endured but faded. So say "often fades," not "always vanishes." [pmc.ncbi.nlm.nih.gov +2](https://pmc.ncbi.nlm.nih.gov/articles/PMC8449384)

#### The rung people forget: exposure

Experiments make participants read the correction. A real feed does not.

Suppose 200,000 people saw the garbage-fee video and the check reaches 1 in 10 of them, which is 20,000. [Inference] If they respond like the experiment's participants, a 25-point gain adds 5,000 people who know the real fee. That is only 25 per 1,000 video viewers. By day 42, at 8 points, it is 1,600 people, or 8 per 1,000.

When you diagnose a controversy, compare the **reach of the claim** with the **reach of the correction**.

#### Misconception 1

> [!question] Predict  
> "Once partisans see a good fact-check, they will change their minds and drop their candidate." Which part, if any, would you expect to happen?

> [!check]- Answer & Why  
> **Refute:** In the 2016 US and 2017 French tests, factual beliefs improved while support for the candidate did not measurably fall.
>
> **Repair:** A check can change *what someone thinks happened* without changing *whom they back*. This is also why the hypodermic-needle model (messages injecting their effect straight into people) fails for corrections as well as for propaganda.

#### Misconception 2

> [!question] Predict  
> "Corrections usually backfire, so checking facts is pointless." What evidence would you need to accept this?

> [!check]- Answer & Why  
> **Refute:** You would need corrected groups to end up regularly *less* accurate than comparison groups. A well-known 2010 study by Brendan Nyhan and Jason Reifler reported several such cases. Later, Thomas Wood and Ethan Porter tested 52 issues with more than 10,100 people and found no correction that triggered backfire. Nyhan himself has since described an emerging consensus that corrections are typically at least somewhat effective.  
> [nyhan reifler +2](https://sites.dartmouth.edu/nyhan/files/2021/03/nyhan-reifler.pdf)  
> **Repair:** Backfire is possible but is not the normal expectation. Checking facts can improve accuracy even when it does not change votes.

**Boundary conditions.** These rules describe typical results, mostly from survey experiments. They do not prove that attitudes *never* move. Stated intentions are also not recorded behavior.

### Contrasting Cases

All four are invented.

| Case | What was observed against a comparison group | Diagnosis | Why |
| --- | --- | --- | --- |
| A: Vaccine rumor | Belief accuracy up 20 points, vaccination rate unchanged | Correction worked on belief only | Behavior is a separate rung |
| B: Candidate's job figures | Gain of 15 points falls to 4 a month later | Decay | The same effect got smaller |
| C: Dam-safety rumor | Corrected group is 8 points *less* accurate | Backfire result | The correction moved belief the wrong way |
| D (**non-example**): Rumor post | Platform ranks it lower | Not a factual correction | It is a governance lever on reach and supplies no evidence about the claim |

Two traps:

- "Many people still believe it" is **not** enough to show backfire or a useless correction. You need the comparison group.
- "This tax is unfair" is a value judgment. A check can test the figures offered for it, but cannot settle the fairness judgment itself.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a correction can raise accuracy while leaving a vote unchanged.

> [!check]- Answer & Why  
> The correction bears directly on one factual claim. A vote rests on an attitude with several supports, including predisposition and party identity. A person can accept the new fact and keep the conclusion, so belief and vote must be measured separately.

> [!question] 2. Discrimination  
> Label each result, each measured against a comparison group.
>
> - (i) Accuracy is up 18 points, and approval of the minister is unchanged.
> - (ii) Accuracy gain goes from 18 points to 6.
> - (iii) Sixty percent of corrected people are still wrong, compared with 75% without correction.
> - (iv) Supporters who saw the check are less accurate than supporters who did not.

> [!check]- Answer & Why
>
> - **(i) Attitude persistence:** belief moved and attitude did not.
> - **(ii) Decay:** the effect shrank over time.
> - **(iii) A successful but partial correction:** wrong answers fell by 15 points, so this is not backfire.
> - **(iv) Backfire among supporters:** the direction is reversed. Before generalizing, check the group's size and whether the result repeats.

> [!question] 3. Novel transfer  
> *Invented case.* A foreign state broadcaster runs a viral video saying a rival country's donated rice was spoiled. Inspectors show it was safe. The video has 600,000 viewers, and a fact-check reaches 30,000 of them.
>
> In a randomized test, belief that the rice was safe is 35% after the video alone and 52% with the check. Two weeks later it is 36% and 46%. Favorable views of the donor country, measured right away, are 44% and 45%.
>
> Diagnose (a) the sender's incentive, (b) a possible agenda-setting effect and (c) the persuasion limits, with numbers.

> [!check]- Answer & Why  
> **(a) Incentive:** [Inference] The broadcaster's state patron may gain if audiences think less of a rival's aid. Because the broadcaster is openly identified, this looks like white propaganda if the spoilage claim is used to push the state's aims. A false claim alone does not reveal what its authors knew.
>
> **(b) Agenda:** The video and even the check put "spoiled aid" in front of people, which could raise issue salience and push other facts about the aid aside. You would need to measure what people name as important. The test above does not show it.
>
> **(c) Limits:**
>
> - The immediate gain is $52 - 35 = 17$ points.
> - The later gain is $46 - 36 = 10$ points, so about 59% remains.
> - The favorability gap is only 1 point, consistent with attitude persistence.
> - The check reaches 5% of viewers. At a 17-point gain, that is 5,100 people, or 8.5 per 1,000 viewers, assuming they respond like test participants.
>
> The correction helps accuracy, but this evidence does not show it repairs the donor's image or reaches most of the audience.

> [!question] 4. Spiral link: Operation INFEKTION  
> In this Soviet campaign, a false story that the United States created the AIDS virus spread through outlets in many countries. Soviet officials later backed away from it. Using this unit, why should you not assume that backing away removed the belief?

> [!check]- Answer & Why  
> A retraction must first **reach** the people who met the story, including through the outlets that laundered it. Any belief gain may **decay**, and distrust built around an exploited grievance can **persist** even if someone doubts one detail.
>
> This is a prediction from the model, not a measured effect of that retraction. Later belief that HIV was man-made cannot by itself show how much came from INFEKTION and how much from distrust that already existed.

### Retention Anchors

**Primitives**

- **Factual correction:** evidence aimed at a specific false or misleading claim.
- **Attitude persistence:** the attitude stays although a related belief moves.
- **Decay:** the correction's gain shrinks over time.
- **Backfire effect:** the correction makes the targeted false belief stronger.

**Causal edges**

- Correction → factual belief: usually improves it, partway.
- Time → correction gain: often erodes it.
- Better belief → attitude or vote: do not assume it.
- Reach of correction → population impact: a strong effect on few readers changes little overall.

**Refuted**

- "A fact-check flips partisan loyalties." It mainly acts on the factual rung.
- "Corrections usually backfire." Backfire is rare in the larger later tests.

**Four questions for any unseen case:** Who saw the correction? Did belief move? Did it last? Did attitude or behavior move too?
