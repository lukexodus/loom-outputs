## Estimative Language: Likelihood versus Confidence

### Advance Organizer

**Goal.** Write a **key judgment** (the headline conclusion of an intelligence estimate) that says how likely an event is, says separately how solid your basis is, names the main thing you do not know, and can be checked later.

**What you already have**

- **Likelihood as counts:** "60%" means that in about 60 of 100 comparable cases, the event happens.
- **Analysis of Competing Hypotheses:** you set rival explanations side by side and look for evidence that helps tell them apart, especially evidence that counts against one.

**When to use this procedure.** Use it whenever someone must act before the facts are settled: will a challenger move, will a defender resist, will a supplier cut exports.

> [!question] Entry Prediction  
> In 1951, US intelligence analysts assessed whether Soviet-backed states would attack Yugoslavia that year. They agreed to call an attack a "serious possibility."
>
> 1. What percentage do you think this phrase means?
> 2. If each person who agreed on the wording had privately written down a number, how far apart would the numbers have been?
> 3. A different analyst says she has "high confidence" that an attack is "very unlikely." Is she contradicting herself?

> [!check]- Answer & Why  
> 1 and 2. Sherman Kent, who helped produce the estimate, later found that his colleagues' readings ran from 20% to 80%. Kent himself meant about 65 to 35 in favor of an attack, while a senior State Department reader had assumed something considerably lower. The group had agreed on words without agreeing on a judgment.  
> [sto.nato.int](https://www.sto.nato.int/publications/STO%20Meeting%20Proceedings/STO-MP-SAS-OCS-ORA-2019/MP-SAS-OCS-ORA-2019-M-02-1.pdf)[Substack](https://kucharski.substack.com/p/possibly-a-serious-possibility)  
> 3. There is no contradiction. "Very unlikely" describes the **event**. "High confidence" describes the **basis** for saying so.

---

### Conceptual Why + Worked Example

#### Two different questions

Picture two bags of marbles. You are about to draw one marble.

|  | Bag A | Bag B |
| --- | --- | --- |
| What you have seen | All 100 marbles: 70 are red | 10 marbles through a small tear: 7 are red |
| Best estimate of drawing red | 70% | 70% |
| How solid is that estimate? | Very solid | Shaky |
| What could change it? | Almost nothing | Seeing more of the bag |

The estimate is the same, but its foundation is not. One number cannot report both.

The analogy has a limit. A crisis is not a bag you can empty and count. It happens once, the "comparable cases" are a matter of judgment, and the actors can change what is inside while you look.

#### Concept 1: Estimative probability terms

**Estimative probability terms** are a fixed list of words, each tied to a published number range. This is the US intelligence community's scale, from Intelligence Community Directive 203 (ICD 203): [irp.fas.org](https://irp.fas.org/dni/icd/icd-203.pdf)

| Term | Range |
| --- | --- |
| Almost no chance | 1–5% |
| Very unlikely | 5–20% |
| Unlikely | 20–45% |
| Roughly even chance | 45–55% |
| Likely | 55–80% |
| Very likely | 80–95% |
| Almost certain | 95–99% |

**Refuting a common belief: "A phrase like *serious possibility* means the same to every reader."** The 1951 case shows that it did not, even among the people who wrote it. A word carries a shared number only when writer and reader use the same published scale.

Scales also differ between institutions:

- The UK intelligence yardstick places "likely or probably" at about 55% to 75%, and uses "realistic possibility" for about 40% to just under 50%. [app.college.police.uk](https://www.app.college.police.uk/app-content/intelligence-management/analysis/delivering-effective-analysis/)
- The UN climate panel (IPCC) uses "likely" to mean above 66%. [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6469752/)

So name your scale, or print the range beside the word.

#### Concept 2: Analytic confidence

**Analytic confidence** is a rating (usually high, moderate or low) of how sound and stable the foundations of a likelihood judgment are. [tandfonline](https://www.tandfonline.com/doi/full/10.1080/08850607.2026.2708808)

| Ask about the foundation | Raises confidence | Lowers confidence |
| --- | --- | --- |
| Sources | Reliable, credible, independent | One source, or circular reporting |
| Comparison cases | Many, closely similar | Few, loosely similar |
| Key assumptions | Checked and holding | Untested linchpin |
| Competing hypotheses | Evidence separates them | Evidence fits several |
| Situation | Stable | Changing fast |

**Refuting a second belief: "High confidence means high likelihood."** All four combinations exist:

|  | Low likelihood | High likelihood |
| --- | --- | --- |
| **High confidence** | A fair die will show six (about 17%) | A fair die will not show six (about 83%) |
| **Low confidence** | Thin reports suggest a surprise attack is improbable | Thin reports suggest a border closure is probable |

ICD 203 forbids putting a confidence level and a likelihood term in the same sentence, so that readers do not blend them. [archive.dni.gov](https://archive.dni.gov/files/documents/ICD/ICD-203.pdf)

```mermaid
flowchart TD
    Q["Checkable question: who does what, by when"] --> E["Base rate and evidence"]
    E --> A["Which way does it point, and how strongly?"]
    E --> B["How solid and stable is this basis?"]
    A --> L["Likelihood: term and number"]
    B --> C["Confidence: high, moderate or low"]
    B --> G["Main evidence gap"]
    L --> J["Key judgment"]
    C --> J
    G --> J
    J --> S["Record it, then score many judgments"]
    S -. "calibration feedback" .-> A
```

#### Worked example: a strait crisis

*The states and numbers are invented for teaching.*

Veltria (the challenger) disputes Kessan's (the defender's) use of the Sorrel Strait, a chokepoint for Kessan's imports. Veltrian leaders have made angry speeches. A satellite-imagery firm reports that Veltria's navy has moved fuel tankers forward. Three newspapers repeat the report.

**Step 1. Make the question checkable.**  
"Will Veltria's navy stop, board or turn back at least one Kessan-bound merchant ship in the strait on or before 1 March 2027?"

*Why:* "Will tensions rise?" can never be clearly right or wrong. An actor, an action and a deadline can.

**Step 2. Start from the base rate, then update.**  
In 40 comparable past standoffs, ships were stopped in 10. The base rate is 25%. Forward tanker movement appeared as follows:

|  | Ships stopped | Ships not stopped | Total |
| --- | --- | --- | --- |
| Tankers moved forward | 9 | 6 | 15 |
| Tankers did not move | 1 | 24 | 25 |
| Total | 10 | 30 | 40 |

Among cases with the warning sign:

$$
\frac{9}{9+6}=\frac{9}{15}=60\%
$$

*Why:* the sign appeared in 90% of cases with stoppages and only 20% of cases without, so it helps tell them apart. The angry speeches are cheap talk that appeared about equally often in both kinds of case, so they do not move the number.

**Step 3. Convert the number to a term.**  
60% falls in **likely** (55–80%).

*Why:* the evidence picks the word. High stakes may justify acting at a low probability, but they do not make the event more probable.

**Step 4. Rate confidence separately.** The rating is **low**.

*Why:*

- The three newspapers trace to one imagery firm, so there is one source, not four.
- The 40 cases are only loosely comparable.
- The judgment leans on an untested assumption that the tankers are for this dispute.

**Step 5. Name the main evidence gap**, meaning the missing fact most able to change your judgment.  
We do not know whether the movement belongs to an exercise scheduled before the dispute began. If it does, the tankers would have moved regardless of any plan to stop ships. The sign would lose its value, and the estimate would fall back to about 25% ("unlikely").

**Step 6. Write it so it can be scored.**

> **Likelihood:** We judge it likely (55–80%; best estimate 60%) that Veltria's navy will stop, board or turn back at least one Kessan-bound merchant ship in the Sorrel Strait on or before 1 March 2027.
>
> **Confidence:** We have low confidence in this judgment. It rests heavily on a single imagery source and a loosely matched set of past cases.
>
> **Main gap:** We do not know whether the tanker movement is part of a previously scheduled exercise. Confirmation that it is would lower our estimate to about 25%.

#### Concept 3: Calibration

**Calibration** is the match between stated probabilities and what actually happens. Across many judgments given 60%, about 60% of the events should occur.

Suppose the 1 March deadline passes and no ship is stopped. Was "60%" wrong? One case cannot tell you, because a 60% judgment should fail about 4 times in 10. You need a record:

| Stated probability | Judgments | Events that happened | Observed share | Reading |
| --- | --- | --- | --- | --- |
| 20% | 20 | 5 | 25% | Close |
| 60% | 20 | 11 | 55% | Close |
| 90% | 10 | 6 | 60% | Stated far too high |

*Why this helps:* the record shows that this team should be wary when it feels nearly sure. With counts this small, treat the pattern as a prompt to investigate, not proof.

This scoring can be done with real estimates. A study of 1,514 strategic intelligence forecasts from a Canadian unit found very good calibration. The flaws were mainly underconfidence: stated probabilities were more cautious than events warranted. That is one unit's record, not a guarantee for others. [stat.berkeley.edu](https://www.stat.berkeley.edu/users/aldous/157/Papers/mandel-barnes.pdf)[policyoptions.irpp.org](https://policyoptions.irpp.org/2014/11/how-good-are-strategic-intelligence-forecasts/)

---

### Faded Example

Orun and Talesh dispute an empty hilltop post. Orun might seize it in a fait accompli.

**Step 1 (given).** Will Orun troops occupy the post on or before 30 June 2027?

**Step 2.** Occupation followed in 10 of 50 comparable cases. Engineering supplies had been moved nearby in 8 of those 10 cases, and in 8 of the other 40. Supplies have now been moved.  
*You calculate the updated probability: ______*

**Step 3.** *You choose the term: ______*

**Step 4.** A satellite image and a reliable local observer report the supplies independently. However, the same depot has been used before for spring flood repairs.  
*You rate confidence and give reasons: ______*

**Step 5.** *You name the main evidence gap and say which way it could move the estimate: ______*

**Step 6.** *You write the three-part key judgment.*

> [!question] Complete steps 2 through 6  
> Write your answers before opening the key.

> [!check]- Answer & Why  
> **Step 2:** $\frac{8}{8+8}=50\%$. The sign raises the estimate from 20% to 50%.
>
> **Step 3:** Roughly even chance (45–55%). Do not upgrade it to "likely" because a seizure would be serious.
>
> **Step 4:** Moderate confidence. Two independent sources support the observation, but its **meaning** depends on an untested assumption. Good sources for "supplies moved" are not automatically good evidence for "troops will occupy." Low confidence is also defensible if you argue that the flood explanation is a linchpin with nothing yet against it.
>
> **Step 5:** We do not know whether flood repairs are planned this spring. If they are, the supplies become less telling and the estimate moves down toward 20%. If they are ruled out, the estimate could rise above 50%, because some of the innocent cases behind the comparison would no longer apply.
>
> **Step 6:** "There is a roughly even chance (about 50%) that Orun troops will occupy the hilltop post on or before 30 June 2027. We have moderate confidence in this judgment, based on two independent reports of supply movements and an untested reading of their purpose. The main gap is whether flood repairs are scheduled; confirmation would lower our estimate."

---

### Boundary Conditions & Failure Modes

| Where it breaks | Why | What to do |
| --- | --- | --- |
| Vague event ("relations will worsen") | No outcome settles it | State an observable action and a deadline |
| No good comparison cases | The starting number is mostly judgment | Say so, and lower confidence |
| The forecast changes behavior | A defender reads the warning, reinforces, and deters the move | State the condition, such as "if the defender's posture does not change" |
| One dramatic miss or hit | A single outcome cannot show calibration | Review many judgments |
| Always quoting the base rate | It can be well calibrated yet never separate dangerous cases from quiet ones | Also check that higher numbers go to events that actually happen more often |
| Precise-looking numbers | "63%" may suggest knowledge you lack | Round, give the range, and explain the basis |
| "Almost certain" with low confidence | An extreme estimate normally needs a strong basis | Recheck both ratings [Inference] |

The third row matters especially for deterrence. A warning that leads to successful prevention can look like a false alarm afterward. Recording the conditions and the defender's response helps reviewers separate the two, though it cannot always settle what would have happened.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Repair this judgment  
> A draft reads: "We have high confidence there is a serious possibility that Tarvos will cut gas exports to Meren soon."
>
> Your information (invented):
>
> - The deadline that matters is 1 April 2027.
> - Cuts followed in 5 of 50 comparable disputes.
> - A threatening leadership speech appeared in 4 of those 5 cases, and in 36 of the other 45. Such a speech has just occurred.
> - Two independent meter readings show gas flowing normally.
> - You do not know whether Tarvos has found another buyer for this gas.
>
> Write the key judgment.

> [!check]- Answer & Why  
> **Number:** $\frac{4}{4+36}=10\%$. The speech appeared in 80% of both groups, so it does not move the base rate. Normal flows are weak evidence about the future, since gas may flow normally until the day of a cut.
>
> **Judgment:** "It is very unlikely (5–20%; best estimate 10%) that Tarvos will cut gas exports to Meren on or before 1 April 2027. We have moderate confidence in this judgment, which rests mainly on 50 comparable disputes. The main gap is whether Tarvos has another buyer; if it does, a cut would cost it less and we would reconsider the estimate upward."
>
> **Why the draft failed:** "serious possibility" has no agreed number, "soon" cannot be scored, the two ratings share a sentence, and no gap is named. A different confidence rating is acceptable if your reasons concern the basis, such as how well the past disputes match this one.

> [!question] B. Score the record  
> A team gave 30 events a 70% probability, and 12 happened. It gave 20 other events 10%, and 2 happened. Separately, one event rated 90% did not happen.
>
> What can you conclude from each of the three results?

> [!check]- Answer & Why
>
> - **70% group:** only $12/30=40\%$ happened. The stated probabilities were too high, so investigate why.
> - **10% group:** $2/20=10\%$ happened, which matches.
> - **Single 90% miss:** this alone does not show an error in method. Such events should fail about 1 time in 10.
>
> A forecasting researcher might call the 70% pattern "overconfidence." That refers to probabilities compared with outcomes. It is not the same thing as the high, moderate or low rating attached to one judgment.

> [!question] C. New case: trade and war  
> A briefing says: "We are highly confident war between these two states is nearly impossible, because they are major trading partners."
>
> Identify what is wrong, and say what you would need in order to write a sound judgment.

> [!check]- Answer & Why
>
> - There is no deadline and no defined event (does one border clash count as war?).
> - "Nearly impossible" is paired with confidence in one sentence, with no number.
> - The whole judgment hangs on one untested linchpin: that trade will restrain these leaders.
> - **Trade does not by itself prevent war.** Britain and Germany traded heavily with each other before 1914 and still went to war. Trade can raise the cost of fighting, but leaders may accept that cost if the stakes seem high enough or if they expect a short war.
> - The estimate may still turn out to be low. It should come from a base rate and from evidence that separates restraint from preparation, such as the stakes, military movements and crisis communication.
> - A likely main gap is whether each leadership believes the other's dependence on trade will stop it from resisting. If so, trade could encourage a risky challenge.

---

### Retention Anchors

**Decision triggers**

- You see "may," "could," "possible" or "cannot rule out": ask for a number and a range.
- You see "high confidence": ask "Confidence in **what likelihood**, resting on what?"
- You see three reports: ask how many original sources there are.

**Invariants**

- Likelihood is about the **event**.
- Confidence is about the **basis**.
- Calibration is about the **track record**.

**The five-part key judgment**

1. An event that can be checked, with a deadline.
2. A likelihood term with its number range.
3. A confidence rating, with reasons, in a separate sentence.
4. The main evidence gap and which way it could move the estimate.
5. A record that lets someone score it later.

**Common traps**

- Treating high confidence as high likelihood.
- Letting high stakes inflate the probability.
- Using "roughly even chance" to mean "I have no idea." It is a claim of about 45–55%. Thin evidence belongs in the confidence rating.
- Declaring a probability wrong after a single outcome.
