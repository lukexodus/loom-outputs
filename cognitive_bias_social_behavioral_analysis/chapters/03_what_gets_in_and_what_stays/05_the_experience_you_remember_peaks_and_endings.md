## The Experience You Remember: Peaks and Endings

### Advance Organizer

This chapter has followed what gets in and what stays: attention, working memory, list order, reconstructed memories and familiar-feeling claims. This unit asks what happens when a **whole experience**, such as a clinic visit or a support call, gets squeezed into one verdict afterward. That verdict can shape reviews, complaints and whether someone comes back.

**Refresher (ch03.it02):** in a list studied once, first and last items tend to be recalled better than middle ones, and a delay filled with another task largely removes the last-item advantage.

> [!question] Entry Prediction  
> You hold one hand in painfully cold water, then later do a second trial with the other hand.
>
> - **Short trial:** 60 seconds at 14 °C.
> - **Long trial:** the same 60 seconds at 14 °C, then 30 more seconds while the water warms to about 15 °C (still unpleasant).
>
> You must repeat one of them. Which do you pick? Write down your choice and your reason.

> [!check]- Answer & Why  
> Adding up the discomfort says to pick the short trial, because the long one contains all of it **plus** 30 more unpleasant seconds.
>
> In the experiment (Kahneman and colleagues, 1993), 22 of 32 participants, about 69%, chose to repeat the **long** trial. Its ending was milder. The rest of this unit explains why that can outweigh the extra time. The study was small, so treat the exact percentage with caution.

### Intuition to Formalism

#### Concrete: two dental visits

A patient rates discomfort each minute from 0 (none) to 10 (worst). These numbers are invented to show the pattern.

| Minute | 1 | 2 | 3 | 4 | 5 | Total |
| --- | --- | --- | --- | --- | --- | --- |
| Visit A | 2 | 4 | 8 | (over) | (over) | **14** |
| Visit B | 2 | 4 | 8 | 4 | 2 | **20** |

Visit B contains everything in Visit A, then two milder minutes. Which visit will the patient describe as worse afterward?

#### Representational: the shape of each visit

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 290" width="100%" role="img" aria-label="Bar charts of discomfort by minute for Visit A and Visit B" font-family="sans-serif" font-size="13">  
<title>Discomfort by minute (svg_diagram)</title>  
<text x="50" y="25" fill="currentColor" font-weight="bold">Visit A: total 14 (svg_diagram)</text>  
<text x="345" y="25" fill="currentColor" font-weight="bold">Visit B: total 20</text>  
<line x1="50" y1="230" x2="185" y2="230" stroke="currentColor" />  
<line x1="340" y1="230" x2="555" y2="230" stroke="currentColor" />  
<rect x="55" y="194" width="36" height="36" fill="`#7f96ad`" />  
<rect x="97" y="158" width="36" height="72" fill="`#7f96ad`" />  
<rect x="139" y="86" width="36" height="144" fill="`#e07b39`" />  
<rect x="345" y="194" width="36" height="36" fill="`#7f96ad`" />  
<rect x="387" y="158" width="36" height="72" fill="`#7f96ad`" />  
<rect x="429" y="86" width="36" height="144" fill="`#e07b39`" />  
<rect x="471" y="158" width="36" height="72" fill="`#7f96ad`" />  
<rect x="513" y="194" width="36" height="36" fill="`#e07b39`" />  
<g fill="currentColor" text-anchor="middle">  
<text x="73" y="188">2</text><text x="115" y="152">4</text><text x="157" y="80">8</text>  
<text x="363" y="188">2</text><text x="405" y="152">4</text><text x="447" y="80">8</text><text x="489" y="152">4</text><text x="531" y="188">2</text>  
<text x="157" y="62">peak and end</text><text x="447" y="62">peak</text><text x="531" y="170">end</text>  
<text x="73" y="248">1</text><text x="115" y="248">2</text><text x="157" y="248">3</text>  
<text x="363" y="248">1</text><text x="405" y="248">2</text><text x="447" y="248">3</text><text x="489" y="248">4</text><text x="531" y="248">5</text>  
<text x="290" y="278">Minutes. Orange bars are the moments the later rating leans on.</text>  
</g>  
</svg>

Both visits reach the same worst moment (8). Visit A stops there. Visit B ends at 2.

#### Abstract: the rule

The **peak-end rule** says that a rating given afterward tends to follow the most intense moment (the **peak**) and the final moment (the **end**). A simple working version is:

$$
R \approx \frac{P + E}{2}
$$

Here $R$ is remembered unpleasantness, $P$ is the peak and $E$ is the end. Compare that with total discomfort $T$, which adds up every minute.

**Duration neglect** means that how long the episode lasted gets surprisingly little weight in the overall rating. Notice that length does not appear in the formula for $R$.

|  | Visit A | Visit B |
| --- | --- | --- |
| Total discomfort $T$ | 14 | 20 |
| Peak and end | 8 and 8 | 8 and 2 |
| Predicted remembered unpleasantness $R$ | **8** | **5** |

The prediction is that Visit B is remembered as **better**, although it contains more total discomfort. Use the formula to rank episodes. Do not expect it to give anyone's exact rating.

### First-Principles Mechanism & Misconceptions

#### Why this can happen

```mermaid
flowchart LR
    X["Moment-by-moment experience"] --> P["Most intense moment"]
    X --> E["Final moment"]
    X --> D["How long it lasted"]
    X --> T["Total discomfort endured"]
    P --> R["Overall rating afterward"]
    E --> R
    D -. "little weight" .-> R
    R --> C["Choice to repeat or return"]
```

A candidate mechanism runs like this:

1. After an episode, you do not replay every second. Working memory is limited, and memory is reconstructive.
2. The overall verdict is built from a few standout moments, more like a couple of snapshots than a running sum. `[Inference]`
3. Summarizing snapshots behaves like **averaging**, not adding. An extra mild moment raises the total but can lower the summary.

A rival explanation is that people respond to the **improving trend**, not only to the final level. The cold-water design changes both at once, so it cannot fully separate them.

#### The evidence outside the lab

In a study of 682 colonoscopy patients (a camera examination of the bowel), Redelmeier, Katz and Kahneman (2003) used random assignment. For some patients, the doctor left the instrument resting in place briefly at the end, adding time that was uncomfortable but milder. Those patients rated the whole procedure as less unpleasant than the comparison group did, and were somewhat more likely to return for a later examination.

#### Misconception: "A longer unpleasant episode is always remembered as worse"

> [!question] Predict  
> Two phone calls, rated each minute for frustration:
>
> - **Call 1:** 7, 7
> - **Call 2:** 7, 7, 4, 2
>
> Which contains more total frustration, and which will probably be remembered as worse?

> [!check]- Answer & Why  
> **Refute:** Call 2 has more total frustration (20 versus 14), but Call 1 is predicted to be remembered as worse: $(7+7)/2 = 7$ against $(7+2)/2 = 4.5$.
>
> **Repair:** extra time can make the memory worse, better or about the same. Ask what the extra time does to the **peak** and the **end**.

The opposite shortcut, "longer is remembered better," is also wrong. Extra minutes that end badly do not help.

#### Where the rule stops

- **Many-part events.** For long stretches such as a holiday or a full day, peak and end have often predicted the overall verdict less well than in short, continuous episodes.
- **Duration made obvious.** Length tends to count for more when people compare durations side by side.
- **Time with consequences.** If a delay makes you miss a bus or lose paid work, that outcome can dominate the judgment.
- **Other summaries also work.** A 2022 meta-analysis (a pooling of many studies) by Alaybek and colleagues supported the peak-end pattern and found little role for duration. The plain average of all moments predicted about as well. In the dental example, the average also favors Visit B (4.0 versus about 4.7).

#### Misconception: "Now that I know the name, it won't affect me"

Knowing a label does not give you a record of what happened. `[Inference]` A more useful safeguard is a procedure: note the discomfort and the clock time **during** the episode, then compare total, duration, peak and end before judging.

### Contrasting Cases

#### Worked example: a repair counter

A shop compares two versions of a phone repair visit, rated for annoyance in equal time blocks.

- **Version X:** 3, 7
- **Version Y:** 3, 7, 5, 3, 2

| Step | Version X | Version Y | Why this step |
| --- | --- | --- | --- |
| 1. Add all blocks | 10 | 20 | Shows what was actually endured |
| 2. Find the peak | 7 | 7 | The strongest moment feeds the memory |
| 3. Find the end | 7 | 2 | The final state feeds the memory |
| 4. Average peak and end | 7 | 4.5 | Predicts the later verdict |

**Conclusion:** Y is predicted to be rated better, despite twice the total annoyance. The shop has improved the memory, **not** reduced the time or annoyance imposed on the customer.

#### Faded example 1

> [!question] Complete the comparison
>
> - **Queue M:** 2, 8. Total 10, peak 8, end 8, so $R = 8$.
> - **Queue N:** 4, 8, 6, 4. Find the total, peak, end and $R$. Which is remembered better?

> [!check]- Answer & Why  
> Total 22, peak 8, end 4, so $R = 6$. Queue N is predicted to be remembered better. It shares Queue M's peak but ends lower. Its larger total does not enter the peak-end score.

#### Faded example 2

> [!question] Same minutes, different order
>
> - **Short:** 7, 3
> - **Long, bad finish:** 3, 3, 3, 3, 7
> - **Long, mild finish:** 7, 3, 3, 3, 3
>
> Rank how these will be remembered, and explain what the two long versions show.

> [!check]- Answer & Why  
> Scores are Short $= 5$, Long bad finish $= 7$ and Long mild finish $= 5$. So the bad finish is remembered worst, and the other two are predicted to tie.
>
> The two long versions have the same total (19) and length, but **order** changes the prediction. The mild-finish version ties with Short despite 9 more units of total discomfort.

#### Side by side

| Case | What happens | Does the unit's model apply? |
| --- | --- | --- |
| **Pleasant treat** | In a Halloween study (Do and colleagues, 2008), children were less pleased with a chocolate bar followed by bubble gum than with the chocolate bar alone | Yes. More treats, but a weaker ending |
| **Service recovery** | A tense hotel check-in ends with the problem fully solved | Yes. A better end should improve the verdict, though the earlier peak still counts |
| **Non-example: choosing a queue** | Before joining, a shopper picks the line that looks 10 minutes shorter | No. There is no experience to remember yet |
| **Non-example: word list** | A person recalls the last few words heard | No. This is recall of items (recency), not an overall rating of an episode |

For pleasant episodes, the peak is the **best** moment, and a higher score means a better memory.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the two new ideas and explain how adding discomfort could improve the later rating.

> [!check]- Answer & Why  
> The **peak-end rule**: the later verdict leans on the most intense and final moments. **Duration neglect**: length gets surprisingly little weight. An added stretch that is milder than the ending before it improves the end without raising the peak. Total discomfort rises while remembered unpleasantness can fall.

> [!question] 2. Discrimination  
> A diner calls a slow two-hour meal "great" after a superb dessert. Does this prove peak-end memory caused the rating?

> [!check]- Answer & Why  
> No. It is **consistent** with the model, but a rival explanation is that the whole meal was good, or that the diner did not mind waiting. A stronger test randomly assigns diners to different endings while keeping the food and the wait equivalent.

> [!question] 3. Novel transfer  
> A fitness studio tests three classes, rated for strain in equal blocks:
>
> - **P:** 2, 2, 8
> - **Q:** 6, 6, 6, 4
> - **R:** 9, 1
>
> Rank the remembered unpleasantness, compare it with total strain, and state one caution before the studio changes its classes.

> [!check]- Answer & Why  
> Peak-end scores are P $= 8$, Q $= 5$ and R $= 5$. So P is predicted to be remembered worst, while Q and R tie. Totals are P $= 12$, Q $= 22$ and R $= 10$.
>
> Q has by far the most total strain, yet is predicted to be remembered better than P. Valid cautions include: these are predictions that need a randomized comparison; a pleasant memory does not show the class is safe or effective; and changing the order of exercises may change other things too.

> [!question] 4. Spiral link  
> You add a 10-minute unrelated task before testing (a) recall of a word list and (b) the rating of an unpleasant service visit. Should you assume the ending loses its influence equally in both?

> [!check]- Answer & Why  
> No. In list recall, a filled delay largely removes the recency advantage. An episode rating is a different measure, and an ending's influence on later evaluations should not be assumed to fade the same way. Test it with a delay condition. The shared word "end" does not establish a shared mechanism.

### Retention Anchors

**Primitives**

- **Total:** every moment added together
- **Peak:** the most intense moment
- **End:** the final moment
- **Peak-end rule:** later verdicts lean on peak and end
- **Duration neglect:** length gets little weight, though not always none

**Causal edges**

- Milder ending added → total discomfort rises, remembered unpleasantness may fall
- Harsher ending or higher peak → remembered unpleasantness tends to rise
- Better memory → may increase willingness to return

**Refuted**

- "Longer is always remembered as worse."
- "A better memory means less was endured."
- "Naming the bias protects me."
- "A lab pattern applies equally to every kind of experience."
