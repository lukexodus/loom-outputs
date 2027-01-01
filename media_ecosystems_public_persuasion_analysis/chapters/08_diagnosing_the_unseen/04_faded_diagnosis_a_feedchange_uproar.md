## Faded Diagnosis: A Feed-Change Uproar

### Advance Organizer

**Goal.** Starting from a bare outline of a platform controversy, work out what critics claim, what the evidence supports, and which fixes fit.

**Refreshers**

- **Controversy Map (ch03.it06):** list who is pushing for what, and what each one gains.
- **Polarization Loops (ch07.it06):** feeds are one driver among several, and some drivers feed back into each other.
- **Public-diplomacy diagnosis (ch08.it03):** grade each statement as **observed** (seen or measured), **inferred** (reasoned from what was seen, with a gap) or **unknown**.

**Two new tools**

- A **claim audit** breaks an uproar into single claims and checks each against its own evidence.
- An **evidence-matched remedy** is a fix that acts on a specific cause, and whose size suits the evidence for that cause.

**Use this procedure when** a platform changes a rule (ranking, moderation or labels) and people argue about what the change did.

> [!question] Entry Prediction  
> An app changes how it orders posts. A week later, a hugely shared post says, "The new algorithm is built to make us furious." Its proof is a screenshot of an angry post with 2 million views.
>
> What does the screenshot establish?

> [!check]- Answer & Why  
> It shows that **one angry post got many views**, if the screenshot is genuine.
>
> It does not show that angry posts now get more views than before, that the rule change caused this, that anyone intended it, or that viewers became angrier.
>
> The tempting shortcut is to treat the most widely heard explanation as the best supported one. But an explanation spreads through the same feeds as everything else. A vivid story with a villain can travel far while its evidence stays thin.

### Conceptual Why + Worked Example

#### Why you split before you judge

"The algorithm is tearing us apart" packs several claims into one sentence:

1. The rule changed.
2. The change altered which posts get reach.
3. Producers changed what they make.
4. Audiences saw different things.
5. Their attitudes changed because of it.

Each is a separate link and needs separate evidence. Strong support for link 1 does not carry over to link 5.

#### The procedure

| Step | Do this | Why it works |
| --- | --- | --- |
| 1. Split | Write one cause and one effect per claim | Stops a proven part from vouching for an unproven part |
| 2. Need | Say what evidence would test each claim | Sets the standard before you see a dramatic example |
| 3. Grade | Observed, inferred or unknown; for or against | Separates *how we know* from *which way it points* |
| 4. Lenses | Check distribution incentive, agenda-setting, persuasion limit | Finds causes and limits the critics left out |
| 5. Match | Tie each remedy to one link and its grade | Stops a popular fix from aiming at an unsupported cause |

**The matching rule for step 5:**

| Evidence for the link the remedy acts on | What fits |
| --- | --- |
| Observed, for | Act, and keep measuring |
| Inferred, for | A reversible trial with random assignment or a comparison group |
| Unknown | Get the data first |
| Observed, against | Do not use this remedy for this goal |

#### Worked example: the 2018 Meaningful-Interactions change

**Bare outline.** In 2018 Facebook changed its ranking to favor "meaningful social interactions." Critics later said the change rewarded outrage and divided societies.

**What reporting added.** The Wall Street Journal reviewed internal documents in 2021. They described a point system in which a like counted 1 point, a reaction 5, and a significant comment or reshare 30. The Journal reported that company researchers found publishers and political parties shifting their posts toward outrage and sensationalism. Facebook's spokesperson replied that some partisan divisions had been growing for decades, long before Facebook existed. [How Facebook's Algorithm 'Rewards Outrage and Lies' +2](https://www.movieguide.org/?p=556435)

**Steps 1 to 3: the claim audit**

| Claim | Evidence needed | What we have | Grade |
| --- | --- | --- | --- |
| A. The weights favored posts that drew comments and reshares | The scoring rule | Reported internal documents | Observed, for |
| B. This gave outrage posts more reach | Reach compared with and without the rule | Reports of internal research | Inferred, for |
| C. Producers adapted toward outrage | Their output before and after | Accounts from publishers and parties | Inferred, for |
| D. The change caused a large rise in polarization | A comparison that isolates the change | Divisions that predate it | Unknown |
| E. It was designed to make people angry | Evidence of that aim | A stated aim of more interaction | Unknown; the documents as reported point to a side effect |

*Why B is only inferred:* we are relying on journalists' account of internal work, not a published test we can inspect.

*Why D is not "false":* an older trend shows the change did not *start* the divisions. It could still have added to them.

#### Where the evidence thins

```mermaid
flowchart LR
    A["New signal weights<br/>OBSERVED"] --> B["Outrage posts gain reach<br/>INFERRED"]
    B --> C["Producers make more outrage<br/>INFERRED"]
    C --> B
    B --> D["Audience exposure shifts<br/>INFERRED"]
    D -. "size UNKNOWN" .-> E["Affective polarization"]
    F["Elite polarization"] --> E
    G["Partisan media"] --> E
    H["Identity sorting"] --> E
```

The loop between reach and production is the **creator adaptation loop**. The arrows entering from other sources are why ranking cannot be assumed to be the only driver.

#### Step 4: run the three lenses

- **Distribution incentive:** the platform sells attention, so more interaction serves its business. Producers need reach, so they copy what the score rewards.
- **Agenda-setting:** ranking is a form of gatekeeping. If conflict-heavy posts fill limited slots, the issues they carry may seem more important. Whether public priorities moved is unknown from this outline.
- **Persuasion limit:** seeing an outraged post is exposure, not a changed attitude. A **hypodermic-needle** story, where the message is injected and the audience simply absorbs it, skips predispositions (what people already believe).

#### Step 5: match the remedy

**"Switch everyone to a time-ordered feed."** This is a poor match for reducing polarization. In a 2020 random experiment on Facebook and Instagram, a chronological feed did not significantly change affective polarization over three months. It also increased exposure to untrustworthy sources on Facebook. [moody.utexas.edu](https://moody.utexas.edu/news/socialmediainelections)

That test is not the last word on 2018. It studied a later feed, and critics note that the company made emergency anti-misinformation ranking changes during the study. [science](https://www.science.org/content/article/study-found-facebook-algorithm-didnt-promote-political-polarization-critics-doubt)

**"Lower the comment and reshare weights for political posts, as a random trial."** This is a good match. It acts on link B, which is inferred, and it can be reversed.

**"Open the weights and reach data to outside researchers."** This is a good match for D and E, which are unknown.

### Faded Example

#### The outline

*ClipTide and all its figures are invented.*

ClipTide raised the points for a **reply** from 2 to 10. A **like** stayed at 1. The change arrived the week an election ended. The loudest posts say: "ClipTide is burying news and making us hate each other."

| Measure | Before | After |
| --- | --- | --- |
| Weekly visits to six news outlets from ClipTide | 200,000 | 140,000 |
| Weekly visits to the same outlets from search | 100,000 | 90,000 |
| Share of views going to posts attacking an opposing group | 8% | 11% |

#### Your task

**Worked for you: claim 1, "The change cut news traffic."** ClipTide visits fell 30%, while search visits fell 10%. The difference in changes is 20 percentage points. Search is an imperfect comparison group, so the grade is **inferred, for**.

> [!question] Fill the missing steps  
> **(a) Ranking score.** Per 100 viewers, a news post draws 20 likes and 1 reply. An argument post draws 4 likes and 6 replies. Score both under the old and new weights.
>
> **(b) Grade claim 2:** "The change is making users hate each other."
>
> **(c) Grade claim 3:** "ClipTide is deliberately burying news."
>
> **(d) Name one agenda-setting effect that is possible here, and one persuasion limit.**
>
> **(e) Match these remedies:** (R1) force a time-ordered feed on everyone; (R2) randomly trial a lower reply weight on political posts; (R3) publish the weights and traffic data; (R4) add fact-check labels to attack posts.

> [!check]- Answer & Why  
> **(a) Scores**
>
| Post | Old weights | New weights |
| --- | --- | --- |
| News | 20 + (1 × 2) = **22** | 20 + (1 × 10) = **30** |
| Argument | 4 + (6 × 2) = **16** | 4 + (6 × 10) = **64** |
>
> The order flips. Both scores rose, but ranking depends on which is *higher*. This shows how the rule *could* move reach from news to arguments. It does not measure what anyone felt.
>
> **(b) Unknown.** The 8% to 11% figure is a rise of 3 percentage points in **exposure**. It is not a measure of attitude. It also has no comparison group, and the election is a confounder.
>
> **(c) Unknown.** The weight change can explain the traffic drop without any aim to bury news. Wanting more replies is a plausible objective, but that is an inference too.
>
> **(d) Agenda-setting:** if fewer news stories reach people, some policy issues may lose salience (how important they seem). **Persuasion limit:** people who reply to attack posts may already be strong partisans, so the posts may reinforce views more than convert anyone. Both are possibilities to test.
>
> **(e) Remedies**
>
> - **R1: poor match.** It changes far more than the reply weight, and a related test found no measured polarization benefit.
> - **R2: good match.** It acts on the inferred link from reply weight to reach. Measure exposure, news visits and attitudes separately.
> - **R3: good match.** It addresses what is unknown.
> - **R4: poor match.** An attack can be hostile without containing a false fact. A correction can improve a factual belief, but that does not mean it reverses partisan attitudes.

### Boundary Conditions & Failure Modes

#### Feed experiments answer different questions

| What was changed | What was found |
| --- | --- |
| Facebook and Instagram, 2020: time order replaced ranking | No significant change in affective polarization |
| X, 2024: posts with partisan hostility were moved down or up | Feelings toward the other party shifted |
| X, published 2026: the ranked feed was switched on or off | Switching it on moved some political opinions, not affective polarization |

In the hostility experiment, a 10-day test, showing less of that content made people rate the opposing party more warmly, by over 2 points on a 100-point scale. In the on-or-off study, turning the ranked feed on pushed policy and news opinions in a conservative direction without significantly affecting polarization. [eurekalert](https://www.eurekalert.org/news-releases/1107227)[nature](https://www.nature.com/articles/s41586-026-10098-2)

So neither "algorithms polarize" nor "algorithms do nothing" follows. Ask **which change, on which platform, measuring which outcome**.

#### Where the procedure strains

- **Several changes at once.** An election, a news shock and a rule change can overlap. A before-and-after figure cannot separate them.
- **Slow effects.** A short experiment can miss what persistent exposure builds over years. That possibility is not evidence that such an effect exists.
- **Urgent harm.** If a rumor may trigger violence, waiting for a trial can cost too much. Take a reversible step, say that the evidence is incomplete, and measure as you go.
- **Value disputes.** "Should news get extra reach?" is a choice about priorities. The audit informs it but cannot decide it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the "rigged feed"  
> *Invented case.* Harbor announces that it will show posts with outside links less often. Party A says, "The feed is rigged against us, and it will swing the election."
>
> - Party A's average views per post fell 40%. Party B's fell 35%.
> - 80% of Party A's posts contain links, against 70% of Party B's.
> - Across both parties, link posts lost 50% of their views. Posts without links did not change.
> - Before the change, link and non-link posts averaged the same views.
>
> Audit the claims, apply all three lenses, and match these remedies: (1) order Harbor to give both parties equal reach; (2) let outside auditors test the link rule by party.

> [!check]- Answer & Why  
> **Claim audit**
>
> - "Link posts are shown less": **observed, for** (announced, and visible in views).
> - "The gap shows party targeting": **observed, against**. Link use predicts 0.80 × 50% = 40% for A and 0.70 × 50% = 35% for B, which matches both drops.
> - "Harbor chose the rule in order to hurt A": **unknown**. Equal application does not reveal motive.
> - "It will swing the election": **unknown**. Lost views are not lost votes. A small effect could matter in a very close race, but that has not been shown.
>
> **Lenses**
>
> - **Distribution incentive:** keeping users inside the app protects ad impressions. This motive is inferred.
> - **Agenda-setting:** if news travels mainly as links, some issues may get fewer slots and lose salience. Unknown until measured.
> - **Persuasion limit:** if party posts mostly reach existing supporters, the loss affects reinforcement or mobilization more than conversion. This also needs audience data.
>
> **Remedies**
>
> - **Equal reach: poor match.** It targets party bias that the numbers do not support, and forces Harbor to manage results by party.
> - **Outside audit: good match.** It checks the rule's application and supplies missing data. It can also measure the effect on news publishers, who may be harmed even if neither party is targeted.

> [!question] Novel case: no feed to blame  
> A false message saying a city's tap water is unsafe spreads through a private messaging app. The app has no ranked feed. Traced copies show forwarding chains 12 people deep. An official demands, "Fix the algorithm!" What is your diagnosis and remedy?

> [!check]- Answer & Why  
> **The ranking claim does not fit.** There is no ranked feed to change. The evidence shows **person-to-person chains**.
>
> **Lenses:** the carrier may benefit from easy sharing (inferred). Repeated messages may raise water safety on people's agenda (inferred). Receiving a forward does not show that someone believed it or acted on it.
>
> **Remedies that fit**
>
> - A trial that adds sharing friction, such as a forwarding limit, with a comparison group. It acts on the observed chains, though its effect still needs testing.
> - A prompt correction with water test results from a trusted messenger. It targets a **factual belief**, which correction can often improve. Check whether the improvement lasts and whether behavior changes.

### Retention Anchors

**Decision triggers**

- "The algorithm did X" → split it into links.
- A viral screenshot → ask, "Compared with what?"
- A proposed fix → ask, "Which link does it act on, and what grade is that link?"

**Invariants**

- Loudness measures attention to an account, not its accuracy.
- Exposure, belief, attitude and behavior are four different outcomes.
- "Unknown" means neither true nor false.
- Every diagnosis checks incentive, agenda and persuasion limit.

**Common error traps**

| Trap | Correction |
| --- | --- |
| A proven rule change proves polarization | Each later link needs its own evidence |
| A harmful side effect proves harmful intent | Grade the aim separately |
| One experiment settles every feed question | Compare what was changed and measured |
| Fact-checks will cure partisan hostility | Match corrections to factual errors |
| Ranking is the only driver | Check chains, producers, media, leaders and identity |
