## Our Side, Our Facts

> **[Inference] This label covers the whole unit.** Cited findings come from pages I retrieved, some of them abstracts or secondhand summaries rather than full papers. The model, the invented examples, the predictions about them and the answer keys are my own teaching construction, not established fact.

### Advance Organizer

In Chapter 4 you saw how a person can test a belief by looking only for "yes." In Chapter 5 you saw why people go along with a group. This unit joins the two: **what happens when belonging to a group affects how hard you check a claim?**

We need two ideas first, because the new model builds on them:

- **Confirmation bias (ch04.it05):** looking for support for a belief instead of running a *disconfirming test*, one that could show the belief is wrong.
- **Why people agree (ch05.it01):** people may follow others to get the answer right (*informational influence*) or to fit in (*normative influence*), and saying yes in public is not the same as believing it in private.

You will also use *random assignment* (chance decides who gets which version) and *confound* (a second difference that could explain the result).

> [!question] Entry Prediction  
> *Made-up example.* Fans of the Hawks and fans of the Owls watch the same recording of a referee's decisions. Each group may replay any call it likes.
>
> 1. Which calls will Hawks fans replay?
> 2. Can both groups honestly conclude that the referee was against *them*?

> [!check]- Answer & Why  
> **[Inference]** Hawks fans will mostly replay calls *against the Hawks*, and Owls fans will do the reverse. Both can end up feeling cheated. A replay is a search for a mistake, and each group is searching in only one place. The worked example below shows the arithmetic.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

*Made-up numbers.* The referee makes 10 calls against the Hawks and 10 against the Owls. On careful slow-motion replay, **4 calls on each side** look shaky. So the referee was equally shaky toward both teams.

Now each group replays only the calls that hurt its own team.

| Who is looking | Shaky calls found against Hawks | Shaky calls found against Owls | Conclusion |
| --- | --- | --- | --- |
| Neutral viewer, replays all 20 | 4 | 4 | "Shaky both ways" |
| Hawks fans, replay only calls against Hawks | 4 | 0 | "The referee hates us" |
| Owls fans, replay only calls against Owls | 0 | 4 | "The referee hates us" |

Notice that **nobody invented a mistake**. Every complaint is correct. The error is in the total, because one side of the count was never checked.

#### Step 2: Name what you just saw

- **Asymmetric scrutiny:** checking claims more strictly when you dislike where they lead. *Scrutiny* means close checking, and *asymmetric* means uneven.
- **Group identity:** the part of how you see yourself that comes from belonging to a group, so that a mark against the group feels like a mark against you. This is why a Hawks fan cares who fouled whom.
- **Motivated reasoning:** reasoning steered partly by which answer you *want*, not only by which answer is accurate. It is not the same as lying. People still need reasons that seem sound to them, and the pull toward accuracy still limits them to some degree. [fbaum.unc.edu](https://fbaum.unc.edu/teaching/articles/AJPS-2006-Taber.pdf)

A useful shorthand, associated with Thomas Gilovich and colleagues, is that a welcome claim faces the question "*Can* I believe this?" while an unwelcome one faces "*Must* I believe this?" [journals.sagepub.com](https://journals.sagepub.com/doi/10.1177/014616702236869)

#### Step 3: The structure

```mermaid
flowchart TD
    A["Same footage"] --> C{"Does this call hurt my group?"}
    B["Group identity: this team is us"] --> C
    C -->|Yes, unwelcome| D["Must I accept it? Replay and hunt for flaws"]
    C -->|No, welcome| E["Can I accept it? Quick pass"]
    D --> F["Flaws found get counted"]
    E --> G["Flaws missed stay uncounted"]
    F --> H["Lopsided tally that feels fair"]
    G --> H
```

#### Step 4: The rule

**[Inference]** Hold the evidence fixed and change only who it helps. If the strictness of checking moves with the side that is helped, you have evidence of asymmetric scrutiny.

> [!question] Checkpoint (faded example)  
> *Made-up example.* Fans of phone brand A and brand B read 12 battery reviews: 6 favor A and 6 favor B. In each set of 6, **3 used only one phone** (a tiny sample). Brand A fans check sample size only on reviews favoring B, and discard the tiny ones.
>
> How many reviews do they keep for each brand? What would an even-handed reader keep?

> [!check]- Answer & Why  
> Brand A fans keep **6 for A** and $6 - 3 = $ **3 for B**. An even-handed reader keeps **3 and 3**. The sample-size objection is a good one. Using it on only one pile creates a 2-to-1 lead that the evidence does not contain.
>
> If this was hard, go back to the referee table and find which column each group never checked.

---

### First-Principles Mechanism & Misconceptions

#### What real studies show

**Study 1: the football film.** After a rough 1951 game, students from the two colleges watched film of it. Dartmouth students counted about 4.3 rule violations by their own team and 4.4 by Princeton. Princeton students counted 9.8 by Dartmouth and 4.2 by their own side. [psychologytoday](https://www.psychologytoday.com/blog/metacognition-and-the-mind/201406/selective-perception-and-attention-the-world-cup)

Students were not randomly assigned to a college. Also, the Dartmouth viewers saw the film in early December and the Princeton viewers in early January. [Inference] Differences in news coverage or timing are therefore rival explanations. [journal.tinkoff.ru](https://journal.tinkoff.ru/media/smart-people-problems-pdf-1.qnhsyqn5rhfg..pdf)

**Study 2: the protest video.** This design tightens the comparison. All viewers saw a protest video, but half were told it took place at an abortion clinic and half that it was at a military recruitment center. Viewers' cultural values then went with sharp disagreement about facts, such as whether protesters blocked or threatened passersby. The values were not assigned, but the story attached to the video was. [stanfordlawreview](https://www.stanfordlawreview.org/print/article/they-saw-a-protest/)

**Study 3: no team at all.** People took a fake saliva test for a health problem. Those for whom an unchanged paper strip meant bad news kept testing: they left it in longer, dipped it again, shook it and examined it closely. [avantisinvestors](https://www.avantisinvestors.com/avantis-insights/fresh-look-at-confirmation-bias)

[Inference] So uneven checking does not *require* a group. Group identity is one thing that can make an answer unwelcome.

#### Why it happens

[Inference] The causal chain has three links:

1. Membership gives you a stake in the answer.
2. The stake changes where you look for flaws.
3. Real evidence usually has *some* flaw, so a one-sided search tends to pay off.

Link 3 explains why it feels like careful thinking. You did check, and you did find something.

Compare this with Chapter 4. Confirmation bias often concerns *which test you choose*. Asymmetric scrutiny concerns *how strictly you grade a result once it arrives*. A person can do both.

#### Misconception 1: "The same evidence moves opposing sides the same way"

> [!question] Predict  
> Supporters and opponents of the death penalty read the same two studies. One suggests it deters murder and one suggests it does not. How will each side rate the studies?

> [!check]- Answer & Why  
> **Refute:** In the classic 1979 experiment, each side judged the study agreeing with its view as more convincing and better conducted. The same pages did not receive the same grade.  
> [researchgate](https://www.researchgate.net/profile/Lee_Ross/publication/232555483_Biased_Assimilation_and_Attitude_Polarization_The_Effects_of_Prior_Theories_on_Subsequently_Considered_Evidence/links/0fcfd5101570b5afbd000000.pdf)  
> **Repair:** Do not assume equal grading. Do not assume the sides must move in opposite directions either. Grading a study and changing a belief are two different measurements, as the next part shows.

**The important limit.** In many persuasion experiments, people from different groups shift in the same direction and by about the same amount. This is Alexander Coppock's "persuasion in parallel." Both sides can move while still remaining far apart. [isps.yale.edu](https://isps.yale.edu/node/25422)

*Made-up illustration:* support goes from 20 to 25 out of 100 in one group and from 70 to 75 in another. Each gains 5 points, and the 50-point gap stays.

The 1979 study also reported views moving further apart, but that rested on people's own reports of how they had changed. Later attempts using before-and-after measures did not reproduce it. [fbaum.unc.edu](https://fbaum.unc.edu/teaching/articles/AJPS-2006-Taber.pdf)

#### Misconception 2: "Corrections usually make people believe the false claim more"

That outcome is called **backfire**: belief in the false claim ends up *higher* after a correction than before it, or than in an uncorrected comparison group.

> [!question] Predict  
> A fact-check says a popular claim about your side's favorite figure is false. Out of many such corrections on many topics, how often would you expect backfire?

> [!check]- Answer & Why  
> **Refute:** Five experiments with more than 10,100 people and 52 issues found no correction that produced backfire. A later summary says the consensus is that it happens only in limited circumstances.  
> [mediawell.ssrc.org](https://mediawell.ssrc.org/citation/the-elusive-backfire-effect-mass-attitudes-steadfast-factual-adherence-2/)[nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC9283209)  
> **Repair:** [Inference] Expect a correction to help somewhat more often than it harms. "Somewhat" matters: a person can move only partway, or drift back later. Failing to be convinced is not backfire.

#### Misconception 3: "Once I can name this bias, I am protected"

> [!question] Predict  
> Jo learns the term *motivated reasoning* on Monday. On Tuesday a rival fan presents an unwelcome statistic. What might Jo do with the new term?

> [!check]- Answer & Why  
> **[Unverified]** I did not check a study of this exact situation. By the logic of the model, Jo could use the term as one more unevenly applied check: "*You* are reasoning from loyalty." A label does not replay the calls Jo skipped. What changes the count is applying the same check to both piles.

#### Misconception 4: "Add a reward and people will always try harder at the right thing"

In two experiments on political fact questions, small payments for correct or "don't know" answers cut the gap between the parties by about 55% and 60% on average. [nber](https://www.nber.org/papers/w19080.pdf)

These are percent cuts in the gap. A made-up 10-point gap cut by 60% becomes $10 - 6 = 4$ points. It shrinks but does not vanish.

[Inference] The reward has to target accuracy. Paying Hawks fans for *each bad call they report* would invite metric gaming, meaning more complaints without better judgment. Results from quiz answers also may not carry over to judging footage.

#### Limits: when not to expect a clear side gap

- **The setting may matter.** One 2024 paper reported that partisans usually updated in the same direction when not provoked, with resistance appearing more in hostile settings. [resolve.cambridge.org](https://resolve.cambridge.org/core/services/aop-cambridge-core/content/view/F37BB112BDF4A4905F923AA956FEC323/S0007123424000899a.pdf/evidence-can-change-partisan-minds-but-less-so-in-hostile-contexts.pdf)
- **Prior knowledge can look like loyalty.** In many studies, group membership is tangled with what people already believed. People may doubt a claim because it clashes with what they think they know. [nationalaffairs](https://nationalaffairs.com/blog/detail/findings-a-daily-roundup/tribalism)
- **[Inference] Clear evidence leaves less room.** A ball plainly two meters out is harder to dispute than light contact between players.

---

### Contrasting Cases

All four cases are made up.

| Case | What happens | Diagnosis | Deciding feature |
| --- | --- | --- | --- |
| **Gym rivalry** | Members of Gym X question the method of a survey ranking Gym Y first. They share last year's survey, with the same method, that ranked X first. | [Inference] Asymmetric scrutiny, likely fed by group identity | Same method, different strictness |
| **Exam mark** | A student re-adds the points only when the mark is lower than hoped. | [Inference] Asymmetric scrutiny with no group | Checking depends on welcome or unwelcome |
| **Non-example: camera angle** | Two fans disagree, but only one broadcast showed the foot on the line. | Different information | They did not see the same evidence |
| **Non-example: strict shopper** | A loyal customer checks sample size on praise and criticism of the brand alike. | Even-handed checking | Loyalty is present, the unevenness is not |

The last row matters: **having a group identity does not by itself show biased reasoning.** You need to see the checking change.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking up, explain how two honest groups can watch a fair referee and both conclude the referee was against them.

> [!check]- Answer & Why  
> Each group's identity makes calls against its own team unwelcome. Each replays those calls and passes over the others. Both find real mistakes, but only on one side, so each tally looks lopsided. A full answer includes **uneven search**, not just "they are biased."

> [!question] 2. Tell them apart  
> Which shows asymmetric scrutiny?
>
> - (a) A resident dismisses a critical report on her town's program as "only 20 households," then shares a praising report based on 15.
> - (b) A resident doubts both reports because both samples are small.
> - (c) Two residents disagree because one never received the second report.

> [!check]- Answer & Why  
> **(a).** She applies a sample-size standard to the unwelcome report and drops it for the welcome one, even though the welcome one is smaller. In (b) the standard is even. In (c) the information differs.

> [!question] 3. Novel transfer  
> A drink company signs customers up to "Team Citrus" or "Team Berry," with badges and group chats. A taste report then says 60 of 100 people preferred Berry.
>
> Predict what each team will check. Then design a test of whether *team membership* causes the difference.

> [!check]- Answer & Why  
> **[Inference] Prediction:** Citrus members are more likely to ask who paid for the test, whether cups were labeled and whether 100 people is enough. Berry members are more likely to accept "60 of 100" as it stands.
>
> **Test:** Randomly assign new volunteers to a team. Show half of each team "Berry wins" and half "Citrus wins," with identical methods. Count the objections each person raises. The pattern to look for is more objections whenever one's *own* team loses.
>
> **Why it works:** random assignment deals with existing flavor taste as a confound, and swapping the winner shows whether strictness follows the side. If there is no difference, the new badges may be too weak to create a felt group identity.

> [!question] 4. Spiral link to Chapter 4  
> Hawks fans believe the referee is biased. They collect clips of bad calls against the Hawks. What is the disconfirming test, and where does asymmetric scrutiny enter?

> [!check]- Answer & Why  
> **Disconfirming test:** judge a set of calls against *both* teams by the same replay standard, ideally with the team colors hidden. Similar error rates would count against the bias claim. Use rates, since one team may have received more calls.
>
> **Link:** collecting only supportive clips is a confirmation-bias search. If an Owls fan then shows a bad call against the Owls and the Hawks fans suddenly demand three camera angles, that is uneven grading.

---

### Retention Anchors

**Primitives**

- **Group identity:** "this group is part of me."
- **Motivated reasoning:** the wanted answer influences the reasoning.
- **Asymmetric scrutiny:** a higher bar for unwelcome claims.

**Causal edges ([Inference])**

- Group identity → some answers become unwelcome
- Unwelcome answer → harder search for flaws
- One-sided search → lopsided tally that feels fair

**Refuted or limited ideas**

- "Both sides will grade evidence alike." Not necessarily, although both may still shift in the same direction.
- "Corrections usually backfire." Backfire appears to be uncommon.
- "Naming the bias protects me." [Unverified] Treat this as unsafe to assume.
- "Rewards always help." What gets rewarded matters.
- "A lab result applies everywhere." Check the setting, prior knowledge and how clear the evidence is.

**One-line test:** *Would I check this as hard if it helped the other side?*
