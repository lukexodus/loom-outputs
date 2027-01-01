## One Broadcast, Opposite Effects

### Advance Organizer

You have already seen that the **hypodermic-needle model** (a message is "injected" and everyone reacts) is a poor guide. This unit replaces it with a better question: **who is hearing the message, and which way did they lean before it arrived?**

Two refreshers:

- **Would It Have Happened Anyway?** To claim an effect, compare exposed people with a **comparison group** that shows the **counterfactual** (what would have happened without the message).
- **The Panic That Mostly Wasn't:** Dramatic stories about media power need **evidence of scale**.

This lets you examine a state campaign or viral push and ask where it will land hard, where it will do little, and where it may provoke resistance.

The evidence comes from Germany before the Second World War and concerns grave events. These terms appear:

- **Anti-Semitism:** hostility toward Jews.
- **Pogrom:** a mob attack on a community, here on Jews.
- **Deportation:** forced removal, here of Jews to concentration camps.
- ***Der Stürmer*:** a Nazi newspaper devoted to anti-Semitic attacks.

### Entry Prediction

> [!question] Commit before reading on  
> Two German towns in the 1930s receive Nazi radio clearly. Both had Jewish communities in the Middle Ages. **Town A** attacked its Jews during the plague of 1348–1350 (the Black Death). **Town B** did not.
>
> Compared with similar towns with weaker radio signal, what happens to anti-Jewish acts?
>
> 1. Radio raises them about equally in A and B.
> 2. Radio raises them in both, but more in A.
> 3. Radio raises them in A and lowers them in B.
> 4. Radio changes nothing in either.

> [!check]- Answer & Why  
> **Option 3** matches the average pattern researchers found for groups of towns like A and B. The broadcaster was the same, but the local history differed. Option 2 is a tempting guess because it allows audiences to differ, yet still assumes propaganda can only push in its intended direction.

### Intuition to Formalism

#### Concrete: what happened on the air

Economists Adena, Enikolopov, Petrova, Santarosa and Zhuravskaya studied this in the *Quarterly Journal of Economics* (2015). Radio's politics changed sharply. From 1929 to early 1933 it carried pro-government news and kept the Nazis off the air. After Hitler became chancellor in January 1933, it turned into Nazi propaganda. [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp5330.pdf)

Signal strength differed from place to place, so researchers could compare places that could hear radio well with places that could not. Transmitters were not placed at random, which creates a risk of **confounders** (other differences that could explain the result). The authors adjusted for measured differences and checked that signal strength did not predict Nazi voting in 1928, before radio carried campaign politics. These checks strengthen the case, although they cannot rule out every hidden difference. [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp5330.pdf)

On average, stronger Nazi radio signal increased both deportations of Jews and anti-Semitic letters to *Der Stürmer*. That average concealed a split: [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp5330.pdf)

| Places compared | Effect of stronger signal on deportations and letters |
| --- | --- |
| All towns, on average | Increase |
| Towns with a medieval pogrom | Much larger increase |
| Towns with a medieval Jewish community but **no** pogrom | **Decrease** |

In the no-pogrom towns, a typical-sized step up in signal strength went with about 28% fewer deportations and 45% fewer letters. (These figures come from the April 2015 working-paper version. "Typical-sized step" means one standard deviation, a common measure of how much places differ.) [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp5330.pdf)

Deportations count here as a sign of local hostility because, in this period, they often followed neighbours reporting Jews to the authorities, as well as actions by local officials.

#### Representational: same input, different surface

Picture identical rain falling on three surfaces. **Soaked ground floods**, **firm ground barely changes**, and a **taut tarp bounces drops back**.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![Identical rain falls on three surfaces. Soaked ground floods, firm ground barely changes, and a stretched tarp bounces the drops upward.](Attachments/ch06_it02_v1.webp)
*Same rain, different surfaces: the outcome depends partly on what the input lands on.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

**How the picture maps:** rain is the broadcast, the condition of the surface is the audience's prior lean, and what the water does is the effect.

**Where it breaks:** people are not passive surfaces, since they can judge the speaker and choose what to do. One town also contains many kinds of people. And the tarp is not "nothing happening": pushing people the other way is a real effect.

#### Abstract: three new terms

- **Predisposition:** how an audience already leans, *before* the message, toward or against what it says. A medieval pogrom is not a reading of anyone's mind. It is a **proxy** (stand-in measure) for a long-running local lean.
- **Conditional effect:** an effect whose size or direction depends on some feature of who receives the message.
- **Backlash:** exposure moves a group *away* from what the message pushes, compared with its counterfactual.

The working rule is to calculate the effect **separately for each predisposition group**:

$$
\text{effect in a group} = \text{outcome if exposed} - \text{outcome in comparison group}
$$

```mermaid
flowchart LR
    M["Same message"] --> P{"Prior lean of audience"}
    P -->|"toward"| A["Larger push in intended direction"]
    P -->|"weak lean toward"| B["Little detectable change possible"]
    P -->|"against"| C["Backlash possible"]
```

The middle branch also has evidence behind it. Using two other measures of openness to Nazi messages, the authors typically found no radio effect in the lowest quarter of places and the largest effect in the highest quarter. [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp5330.pdf)

#### Worked example (invented numbers)

A government airs one campaign. We count people per 1,000 who sign a petition supporting it.

| Group's prior lean | Heard it | Comparison group |
| --- | --- | --- |
| Toward | 14 | 8 |
| Weak | 6 | 5 |
| Against | 2 | 4 |

1. **Sort by lean measured before the campaign.** Sorting afterward could mistake the campaign's result for the audience's starting point.
2. **Subtract within each group**, so each is compared with its own counterfactual: toward $14-8=+6$, weak $6-5=+1$, against $2-4=-2$ per 1,000.
3. **Read direction and size.** These show a larger push, little change, and backlash.
4. **Only then average.** With equal group sizes: $(6+1-2)/3 \approx +1.7$.
5. **Change the audience mix.** If 70% lean toward, 10% are weak and 20% are against, the average is $4.2+0.1-0.4=+3.9$. If the shares are 10%, 10% and 80%, it is $0.6+0.1-1.6=-0.9$.

The three group effects never changed, yet the overall result flipped sign. An average describes a particular audience mix, not "the power of the message."

#### Your turn

> [!question] Finish the calculation (invented numbers, per 1,000)
>
| District | Heard it | Comparison | Population share |
| --- | --- | --- | --- |
| P | 30 | 18 | 20% |
| Q | 11 | 11 | 50% |
| R | 5 | 9 | 30% |
>
> District P's effect is $30-18=+12$. Find the effects in Q and R, then the overall average. What is the average if the shares become P 60%, Q 20%, R 20%?

> [!check]- Answer & Why  
> Q: $11-11=0$. R: $5-9=-4$ (backlash).
>
> Original mix: $(0.2\times12)+(0.5\times0)+(0.3\times-4)=+1.2$.
>
> New mix: $7.2+0-0.8=+6.4$.
>
> The message works the same way inside each district. Only the weight each district gets has changed.

### First-Principles Mechanism & Misconceptions

#### Why would one message split audiences?

A listener does not receive a claim into an empty space. They check it, deliberately or not, against what they already believe. A claim that fits may seem to confirm a suspicion and make acting on it feel more acceptable. A claim that clashes may be rejected.

The authors propose that listeners who heard messages they knew to be false thought worse of the regime, which then made them harder to influence. This is their explanation of the pattern. The study did not observe listeners' thoughts directly. [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp5330.pdf)

There is also a rival explanation for the increases: radio might simply have signalled that hostile acts would go unpunished, without changing anyone's views. The authors argue that such a signal alone cannot explain why hostile acts *fell* in some places, so at least part of radio's effect likely came through persuading or putting off listeners. [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp5330.pdf)

#### Boundaries on the claim

- **Groups, not individuals.** A town with a pogrom history contained people who rejected the propaganda, and other towns contained people who welcomed it.
- **Signal, not confirmed listening.** Strong signal made listening easier; it does not show who tuned in.
- **Behavior, not attitude.** Letters and deportations are actions. They do not measure each person's private view.
- **Relative, not absolute.** Backlash means fewer hostile acts *than expected without that signal strength*. It does not mean those towns were safe.
- **Circumstances matter too.** Radio's effect was also larger where land had historically been shared very unequally, which the authors link to economic discontent. Think of an **exploited grievance**.

#### Misconception 1: "Propaganda brainwashes everyone alike"

> [!question] Predict  
> A friend says, "The Nazis controlled the radio, so whoever heard it came to believe it." What observation would count against this?

> [!check]- Answer & Why  
> **Refute:** In towns with a medieval Jewish community but no pogrom, stronger signal went with *fewer* deportations and letters. Uniform brainwashing cannot produce opposite directions.
>
> **Repair:** "Radio's effect depended on predisposition. It raised hostile acts on average, by much more in some places, and lowered them in others."

#### Misconception 2: "If effects are conditional, propaganda is mostly harmless"

> [!question] Predict  
> Another friend replies, "So propaganda only works on people who already agree. It changes nothing important." What is wrong with this?

> [!check]- Answer & Why  
> **Refute:** A message that pushes receptive people from hostility toward action can do enormous harm. Here the average effect on deportations was an increase. Elections show consequences too. The authors estimate that without radio, the Nazi vote in March 1933 would have been 41.0% instead of 43.9%, a 2.9 percentage point difference after five weeks of campaigning.  
> [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp5330.pdf)  
> **Repair:** "Conditional" describes *where and how* an effect occurs. It says nothing about the effect being small or safe.

Note also that 1933 had no **ranked feed**. Opposite reactions to one message do not require an algorithm. Ranking can change who sees a message, but audience predisposition is a separate cause to examine.

### Contrasting Cases

| Case | What differs | Diagnosis |
| --- | --- | --- |
| Nazi radio, pogrom-history towns | Audience leans toward | Much larger increase in hostile acts |
| Nazi radio, no-pogrom towns with old Jewish communities | Audience history points away | Backlash |
| Pro-government radio, 1929–1932 | Different message, Nazis off air | An effect in the other political direction: it slowed Nazi electoral growth |
| **Non-example** (invented): North goes from 37 to 40 per 1,000, South from 5 to 8 | Starting *levels* differ | Both effects are $+3$, so **not** conditional |
| **Non-example:** a town sends many letters after broadcasts, with nothing to compare | No counterfactual | No effect established [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp5330.pdf) |

The third row matters: it compares **different messages**, whereas a conditional effect compares **different audiences** receiving a message. The fourth row is the most common trap. A group can behave very differently from another without *responding* differently to the message.

### Exit Check

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Define predisposition, conditional effect and backlash. Why must predisposition be measured before exposure?

> [!check]- Answer & Why  
> **Predisposition** is the prior lean toward or against a message. A **conditional effect** varies in size or direction with a feature of the audience. **Backlash** is movement against the message's direction, relative to a counterfactual.
>
> A lean measured afterward may already include the message's effect, so you could not separate starting point from result.

> [!question] 2. Discrimination (per 1,000 supporting a campaign)  
> East: heard 22, comparison 22. West: heard 6, comparison 10. East has far more supporters. Which shows backlash, and which shows little effect?

> [!check]- Answer & Why  
> East's effect is $0$: high support, but no detectable push. West's effect is $-4$: **backlash**. Low or high support alone tells you neither. You need the difference within each group.

> [!question] 3. Novel transfer  
> The government of the invented country Veltria funds a video series defending its side in a border dispute. It spreads on a ranked video app. Country M has long sympathised with Veltria. Country N has long distrusted it. In N the videos draw 5 million views and many angry comments. An official declares, "Five million views: we are winning N."
>
> Diagnose (a) the distribution incentive, (b) possible agenda-setting, (c) the persuasion limits, and (d) the evidence you need.

> [!check]- Answer & Why  
> **(a)** If the app's ranking rewards comments, angry replies may spread the videos further. This serves the app's need for attention whether or not viewers agree.
>
> **(b)** The series may raise the **issue salience** of the dispute, especially if news outlets pick it up. People may think about it more without siding with Veltria.
>
> **(c)** Predict a larger supportive effect in M, and little change or backlash in N. This is a hypothesis from predisposition, not a finding. Views measure exposure, not attitude or behavior.
>
> **(d)** Measure prior lean, then compare similar exposed and unexposed people *within* M and N on the same outcome, ideally using **random assignment**.

> [!question] 4. Spiral link: Read the Source Mark  
> Nazi radio inside Germany was openly state-controlled. Is it white, gray or black propaganda? Does that label tell you how each audience will respond?

> [!check]- Answer & Why  
> It is **white** propaganda: the source is open. The label describes how visible the sender is, not whether the claims are true, harmless or persuasive. To predict response, also ask what the audience already thinks of the claim and the sender.
>
> [Inference] An openly named source may be easier for an opposed audience to reject, but this study does not test that by comparing open with hidden sources.

### Retention Anchors

**Primitives**

- **Predisposition:** lean before the message.
- **Conditional effect:** effect size or direction differs by audience.
- **Backlash:** movement against the push, relative to the counterfactual.

**Causal edges**

- Message + lean toward it → potentially larger effect.
- Message + weak lean → possibly little detectable change.
- Message + lean against it → possible backlash.
- Same group effects + different audience mix → different average.

**Refuted**

- "Everyone is brainwashed alike." Effects can differ in direction.
- "Conditional means harmless." Effects on receptive groups can be grave.
- "Different levels show different effects." Subtract within each group first.

**One question to carry forward:** *Compared with what would have happened anyway, what did this message do to each audience, given where it started?*
