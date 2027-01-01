## Priming: Changing the Yardstick

### Advance Organizer

The last unit, on the Chapel Hill study, showed that the issues the news stresses tend to match the issues voters call important. That is **agenda-setting**: influence over what people think *about*.

This unit takes the next step. Once an issue is on people's minds, **what does it do to their judgment of a leader?** Solving this lets you forecast how a burst of coverage could help or hurt someone, even if it says little about that person.

| Question | Mechanism |
| --- | --- |
| Which stories get the limited news slots? | Gatekeeping, news values |
| Which issues feel important? | Agenda-setting |
| **What do people judge the leader by?** | **This unit** |

Refresher: a *policy issue* is a public question that government could act on, such as jobs or war. Leaders and parties are judged partly on how they handle these.

> [!question] Entry Prediction  
> It is March 1991. US President George H. W. Bush has just won the Gulf War. Most Americans approve of the job he is doing, but only a minority approve of how he handles the economy.
>
> Suppose the news now turns to the economy for a year, and **nobody changes their opinion of his economic handling**. What happens to his overall approval?
>
> (a) It stays high. (b) It falls. (c) It can only fall if economic opinions get worse.
>
> Commit to one answer and a reason.

> [!check]- Answer & Why  
> **(b) is what this model predicts.** People can hold a poor view of his economic record while barely using it to judge him. If the economy becomes the main thing they judge him by, that existing view starts to count. Answer (c) misses that a judgment can change because its *ingredients are weighted differently*.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete case

A *job approval rating* is the percent of people polled who say they approve of how a leader is doing the job. Gallup is a long-running US polling company.

- **Early 1991:** Bush's rating reached 89%, then a record. [news.gallup.com](https://news.gallup.com/poll/10231/Tale-Two-Presidents-Reelection-Bids.aspx)
- **March 1991:** in one poll, 87% approved of him overall, but only 37% approved of his handling of the economy. [news.gallup.com](https://news.gallup.com/poll/10231/tale-two-presidents-reelection-bids.aspx)
- **Later in 1991:** his rating slid as public attention moved from the Gulf to the weak economy. By December, overall approval was about 50% and economic approval 22%. [news.gallup.com](https://news.gallup.com/opinion/gallup/234971/george-bush-retrospective.aspx1)[news.gallup.com](https://news.gallup.com/poll/10231/tale-two-presidents-reelection-bids.aspx)
- **July 1992:** overall approval hit 29%, after the rival Democrats' convention stressed the bad economy. He lost that November. [news.gallup.com](https://news.gallup.com/opinion/gallup/234971/george-bush-retrospective.aspx%7C%7B%7B)

From March to December, economic approval fell 15 percentage points, while overall approval fell 37. `[Inference]` That pattern fits a change in what people judged him by, but it does not prove it. The war's glow was fading, the economy was really struggling, and opponents were campaigning. These all act at once, so they are tangled together.

#### Step 2: A picture with invented round numbers

Take 100 voters. Each already holds two opinions: 90 approve of the leader on war, and 40 approve on the economy. When asked about the leader overall, each answers using whichever issue is on top of their mind. Assume the issue on top is unrelated to which opinions they hold.

|  | Judge by war | Judge by economy | Overall approval |
| --- | --- | --- | --- |
| War fills the news | 80 voters | 20 voters | $0.8(90) + 0.2(40) = 80\%$ |
| Economy fills the news | 20 voters | 80 voters | $0.2(90) + 0.8(40) = 50\%$ |

Approval drops 30 percentage points. The war rating is still 90 and the economic rating is still 40.

```mermaid
flowchart LR
  A["Heavy news coverage of issue X"] --> B["X feels important<br/>(agenda-setting)"]
  B --> C["X comes to mind first<br/>when judging the leader"]
  C -->|"raises the weight of X<br/>(priming)"| E["Overall judgment<br/>of the leader"]
  D["Existing view of the leader<br/>on X"] --> E
  F["Views on other issues"] -->|"now count for less"| E
```

#### Step 3: The general rule

- **Evaluation yardstick:** the issues a person uses to judge a leader, and how much each one counts.
- **Media priming:** heavy news attention to an issue makes people lean more on that issue in their yardstick.

$$
\text{Approval} \approx w\,R_X + (1-w)\,R_{\text{other}}
$$

Here $R_X$ is the leader's rating on the issue in the news, $R_{\text{other}}$ is the rating on everything else, and $w$ is the share of the judgment that rests on issue X. This is a teaching model, not a precise law of minds.

**Priming raises $w$. It does not by itself set $R_X$.** So overall approval is pulled *toward* the leader's rating on the issue in the news.

#### Worked example (invented)

Governor Reyes rates 35% on electricity prices and 75% on other matters. A wave of high-bill stories hits.

1. **Find the issue gaining coverage:** electricity. This is what could be primed.
2. **Find the existing rating on it:** 35%. This is the material priming has to work with.
3. **Set the starting point:** with $w = 0.2$, approval is $0.2(35) + 0.8(75) = 67\%$.
4. **Predict the direction:** 35 is below 67, so approval should fall.
5. **Estimate the size:** if $w$ rises to 0.6, approval is $0.6(35) + 0.4(75) = 51\%$, a 16-point fall.
6. **State the limit:** reweighting alone cannot push approval below 35%. A lower figure would need some opinions to change too.

> [!question] Faded example: you finish it  
> Governor Santos rates 70% on public safety and 40% on jobs (treat jobs as "everything else"). News about a successful rescue operation raises the weight on safety from 0.2 to 0.5.
>
> Give the before and after approval, and name one thing that could make your forecast fail.

> [!check]- Answer & Why  
> **Before:** $0.2(70) + 0.8(40) = 46\%$. **After:** $0.5(70) + 0.5(40) = 55\%$, a rise of 9 points.
>
> It rises because the issue in the news is one where she is stronger than elsewhere. The forecast could fail if few people see the stories, if they do not credit or blame her for public safety, or if their safety rating changes at the same time.

### First-Principles Mechanism & Misconceptions

#### Why it happens

Nobody reviews a leader's whole record before answering a pollster. Attention is limited, so people rely on what comes to mind easily. News has limited slots, and repeated coverage of one issue keeps that issue handy.

Three kinds of evidence support this:

- **Experiment:** researchers inserted extra stories on chosen problems into TV newscasts. Viewers then gave those problems more weight when evaluating the president. With random assignment, the comparison group shows what happens without the extra stories. [drexel](https://drexel.edu/greatworks/Theme/Spring/~/media/Files/greatworks/SP11/WK4_4_Iyengar_1982.ashx)[econpapers.repec.org](https://econpapers.repec.org/RePEc:cup:apsrev:v:76:y:1982:i:04:p:848-858_18)
- **Before and after:** in 1986 it was revealed that US officials had secretly sent money from Iranian arms sales to rebels in Nicaragua (the Iran-Contra affair). Afterwards, views on Central America counted for more in judgments of President Reagan. [cambridge](https://www.cambridge.org/core/journals/american-political-science-review/article/altering-the-foundations-of-support-for-the-president-through-priming/E89811D9A34E35CD6AC8CF43F75AADE0)
- **Surveys around a war:** after the Gulf War, judgments of Bush rested more on the Gulf conflict and less on the domestic economy, which raised his rating. [cambridge](https://www.cambridge.org/core/journals/american-political-science-review/article/impact-of-the-gulf-war-on-the-ingredients-of-presidential-evaluations-multidimensional-effects-of-political-involvement/DFF169857189C10941DD7DB64365609D)

#### Refuting the main misconception

> [!question] Predict  
> A friend says: "The 1991 economic coverage put a bad opinion of Bush into people's heads out of nowhere." What evidence would you check first?

> [!check]- Answer & Why  
> Check what people thought **before** the coverage shifted. In March 1991 only 37% approved of his economic handling, so the doubt already existed.
>
> **Refute:** priming did not need to create that view. **Repair:** priming changes how much a view *counts*. Be careful not to overcorrect, though. Economic approval also fell to 22%, so opinions changed too. Real episodes can contain both.

#### Where the model stops

- **There must be something to weigh.** If people have no view of the leader on an issue, coverage may teach them one. That is learning, not pure priming.
- **Blame or credit must connect.** An issue can feel urgent without people treating the leader as responsible for it.
- **Effects are not automatic.** A repeat of an early experiment, using Japanese students, found no statistically clear priming. That means the effect was not distinguishable from chance there. [cambridge](https://www.cambridge.org/core/product/3079F303E8022B00B275297E66D6EAC3)
- **The cause can run the other way.** Political scientist Gabriel Lenz reanalyzed four cases and found little priming. He argued that coverage taught people where politicians stood, and they then adopted their preferred side's position as their own. A later study of six elections did find clear evidence of priming on issues. How large and how common the effect is remains debated. [econpapers.repec.org](https://econpapers.repec.org/RePEc:wly:amposc:v:53:y:2009:i:4:p:821-837)[cambridge](https://cambridge.org/core/journals/british-journal-of-political-science/article/issue-priming-revisited-susceptible-voters-and-detectable-effects/EFBF48589A54EA3002A643F40F7A5094)

#### Three related shortcuts to drop

**"News injects opinions like a needle."** Priming works through views people already hold, and its strength varies across people and settings.

**"A fact-check will flip a leader's supporters."** In 2016 experiments, fact-checks of Donald Trump's claims made factual beliefs more accurate but did not measurably change attitudes toward him. Correcting a fact and changing a judgment are different outcomes. [link.springer.com](https://link.springer.com/10.1007/s11109-019-09528-x)

**"The ranking algorithm alone causes polarization."** (*Polarization* here means growing hostility between political sides.) In a 2023 experiment on X lasting seven weeks, turning the ranked feed on shifted some political opinions in a conservative direction, but not partisan hostility. Turning it off, in this study and an earlier one on Meta's platforms, showed no such political effects. Ranking can matter, but these results do not support it as the sole cause. Short studies also cannot rule out slower effects. [nature](https://www.nature.com/articles/s41586-026-10098-2)

### Contrasting Cases

Sort any episode by asking two separate questions: did the **issue rating** move, and did the **weight** on that issue move?

|  | Issue rating unchanged | Issue rating moved |
| --- | --- | --- |
| **Weight unchanged** | No effect through this issue | Opinion change (persuasion or learning) |
| **Weight increased** | Priming | Both at once |

| Case | What the news did | Diagnosis |
| --- | --- | --- |
| Iran-Contra, 1986 | Put Central America in the spotlight | Priming: that issue counted for more |
| Bush, 1991–92 | Moved from war to economy | `[Inference]` Likely both, plus other causes |
| Invented: a report reveals hidden costs of a road project already under heavy debate | Added new information | **Non-example:** if ratings on roads drop but their weight does not rise, it is opinion change |
| Invented: people call pollution urgent but do not hold the mayor responsible | Raised importance | **Non-example:** agenda-setting without priming of the mayor |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how approval can fall while no one changes any opinion about any issue.

> [!check]- Answer & Why  
> News attention makes one issue come to mind more readily, so people lean on it more when judging the leader. If the leader was already rated worse on that issue than on others, the overall judgment is pulled down. The weights changed, and the ratings did not.

> [!question] 2. Discrimination  
> In both towns, 40% approve of the mayor's economic record at the start. The figures show **overall** approval within each group.
>
|  | Approve on economy | Economy approvers | Economy disapprovers |
| --- | --- | --- | --- |
| Town A, before | 40% | 80% | 60% |
| Town A, after | 40% | 90% | 30% |
| Town B, before | 40% | 80% | 60% |
| Town B, after | 25% | 80% | 60% |
>
> Which town looks like priming? What rival explanation remains?

> [!check]- Answer & Why  
> **Town A looks like priming.** The economic rating holds at 40%, but the gap between approvers and disapprovers widens from 20 to 60 points. The economy is more tightly tied to the overall judgment. Overall approval goes from 68% to 54%.
>
> **Town B is opinion change.** The economic rating falls while the gap stays at 20 points. Overall approval goes from 68% to 65%.
>
> **Rival explanation for A:** the direction of cause may be reversed. People may have changed their view of the mayor for another reason, then shifted their economic opinion to match, with switches in both directions leaving the total at 40%. Tracking the same people over time, or randomly assigning coverage, would help test this.

> [!question] 3. Novel transfer  
> A hashtag about dry taps is seeded on a video app that earns money per ad impression and ranks posts partly by predicted shares. Its reproduction number R is 1.4, and TV news picks it up. The mayor rates 30% on water service and 70% on other matters, with 62% overall.
>
> Diagnose (a) the distribution incentive, (b) agenda-setting, (c) the priming forecast, and (d) the limits.

> [!check]- Answer & Why  
> **(a)** The app profits from attention, so ranking that rewards predicted shares can amplify posts people pass on. With R above 1, each generation of sharing is larger than the last while that lasts.
>
> **(b)** TV pickup spends limited news slots on water and may raise its salience beyond app users. Check whether the outages actually grew or only the coverage did, and who did the seeding.
>
> **(c)** The water rating (30%) is below overall approval (62%), so the forecast is a **fall**, if people connect water service to the mayor.
>
> **(d)** Views are not attitudes or votes. The campaign may reach few people outside the app, supporters may not budge, and other events may move approval. To claim the campaign caused a drop, you need a comparison group.

> [!question] 4. Spiral link  
> What did the Chapel Hill study measure, what does priming add, and what causal problem should you watch for in both?

> [!check]- Answer & Why  
> Chapel Hill compared the issues the news stressed with the issues undecided voters called important. Priming asks a further question: does an important issue then **count for more in judging a leader**?
>
> Both face the direction-of-cause problem. News may shape the public, or the public's interests and views may shape what gets covered or what people say they think.

### Retention Anchors

- **Evaluation yardstick:** which issues you judge a leader by, and how much each counts.
- **Media priming:** coverage raises the weight of an issue in that yardstick.
- **Causal chain:** heavy coverage → issue salience → comes to mind readily → counts more in judging the leader.
- **Forecast rule:** overall approval is pulled toward the leader's existing rating on the issue in the news.
- **Diagnostic:** check the *rating* and the *weight* separately.
- **Refuted:** priming does not need to plant a new opinion out of nowhere.
- **Limits:** effects vary, may fail to appear, and can be confused with learning or reversed cause.
