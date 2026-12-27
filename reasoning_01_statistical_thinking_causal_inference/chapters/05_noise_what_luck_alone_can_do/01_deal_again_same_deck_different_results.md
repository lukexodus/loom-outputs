## Deal Again: Same Deck, Different Results

### Advance Organizer

A shop shows 10 visitors an old checkout button (A) and 10 others a new one (B). A coin flip decides which button each visitor sees. With A, 4 buy. With B, 6 buy. The report announces: **"New button lifts sales by 50%!"**

The arithmetic is right, because 6 is 50% more than 4. The open question is whether the *button* made the difference.

You already know several rivals to "the button did it": a common cause, reverse causation, and a filter on who got counted. This chapter studies another rival, **luck**.

| What can put a gap in your data? | Where you meet it |
| --- | --- |
| A real causal effect | The claim being tested |
| A confounder (a third thing that affects both) | Earlier units |
| A selection filter (who got into the data) | Earlier units |
| **The luck of who happened to be counted** | **This unit** |

**Two refreshers.** A count means little without its group size: 6 out of 10 and 6 out of 1,000 are very different. A *chance* is the share of times something happens over many, many repeats.

> [!question] Entry Prediction  
> A small deck has 20 cards: **8 red and 12 black**, so 40% are red. You shuffle, deal 10 cards, count the red ones, and put all the cards back. You do this 100 times.
>
> In about how many of the 100 deals will you see **exactly 4 red** (exactly 40%)?
>
> A) Nearly all 100 B) About 90 C) About 35 D) About 5
>
> Write down your choice and one reason before reading on.

> [!check]- Answer & Why  
> **C, about 35.** Four red is the single most common result, yet most deals give some other count. The shuffle decides which 10 cards you see, and many different mixes can land in your hand.
>
> If you chose A or B, you expected a hand to be a small copy of the deck. The rest of this unit replaces that picture.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, the cards on the table

If you have playing cards, take 8 red and 12 black and try it. Here is one illustrative record of 12 deals. All cards went back and were shuffled after every deal.

| Deal | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Red cards (of 10) | 5 | 4 | 3 | 5 | 4 | 4 | 6 | 4 | 5 | 4 | 2 | 3 |
| Percent red | 50 | 40 | 30 | 50 | 40 | 40 | 60 | 40 | 50 | 40 | 20 | 30 |

The deck never changed, yet the hands ran from 20% red to 60% red.

#### Step 2: Representational, stack the results

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 230" role="img" aria-label="Dot plot of twelve deals. One deal gave 2 red cards, two gave 3, five gave 4, three gave 5, and one gave 6. The true value is 4.">  
 <title>Twelve deals from one unchanged deck (svg_diagram)</title>  
 <text x="260" y="20" text-anchor="middle" font-size="14" font-weight="bold" fill="currentColor">Twelve deals, one unchanged deck (svg_diagram)</text>  
 <line x1="260" y1="50" x2="260" y2="170" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
 <text x="260" y="44" text-anchor="middle" font-size="12" fill="currentColor">true value: 4 red</text>  
 <line x1="40" y1="170" x2="480" y2="170" stroke="currentColor" stroke-width="1.5" />  
 <g fill="`#3b82f6`">  
 <circle cx="160" cy="157" r="9" />  
 <circle cx="210" cy="157" r="9" /><circle cx="210" cy="136" r="9" />  
 <circle cx="260" cy="157" r="9" /><circle cx="260" cy="136" r="9" /><circle cx="260" cy="115" r="9" /><circle cx="260" cy="94" r="9" /><circle cx="260" cy="73" r="9" />  
 <circle cx="310" cy="157" r="9" /><circle cx="310" cy="136" r="9" /><circle cx="310" cy="115" r="9" />  
 <circle cx="360" cy="157" r="9" />  
 </g>  
 <g font-size="12" text-anchor="middle" fill="currentColor">  
 <text x="60" y="190">0</text><text x="110" y="190">1</text><text x="160" y="190">2</text><text x="210" y="190">3</text><text x="260" y="190">4</text><text x="310" y="190">5</text><text x="360" y="190">6</text><text x="410" y="190">7</text><text x="460" y="190">8</text>  
 <text x="260" y="215">Red cards in a hand of 10 (each dot is one deal)</text>  
 </g>  
</svg>

The dots **scatter around** the true value. They bunch near it, and they do not all sit on it.

Twelve deals is a short record. Counting every possible hand gives the long-run pattern (you do not need to know how to do that count):

| Red cards in the hand | 2 or fewer | 3 | **4** | 5 | 6 or more |
| --- | --- | --- | --- | --- | --- |
| About how often, per 1,000 deals | 85 | 240 | **350** | 240 | 85 |

#### Step 3: Abstract, name the parts

- The **true value** is the number you are really after, the one for the whole source. Here it is 40% red in the deck.
- An **estimate** is the number one sample gives you. A **sample** is the part you actually looked at, here one hand.
- **Sampling variability** means that different samples from the same unchanged source give different estimates.
- **Noise** is the up-and-down in results that comes from the luck of which cases landed in your sample.

For a fair shuffle, you can write:

$$
\text{estimate} = \text{true value} + \text{luck's miss}
$$

Rearranged, the miss is the estimate minus the true value. Deal 7 gave 60%, so its miss was $60 - 40 = +20$ percentage points. Deal 11 missed by $-20$.

In a real study you see the estimate, but **you usually cannot see the true value**. So you cannot read the miss off the page.

**The rule:** nothing has to change in the world for the number in a study to change.

```mermaid
flowchart LR
    D["Unchanged deck<br/>true value: 40% red"] --> S["Shuffle<br/>(luck)"]
    S --> H1["Hand 1<br/>estimate: 50%"]
    S --> H2["Hand 2<br/>estimate: 40%"]
    S --> H3["Hand 3<br/>estimate: 30%"]
```

### First-Principles Mechanism & Misconceptions

#### Why does the scatter happen?

A hand holds only **part** of the deck. The shuffle decides which part. A different shuffle puts different cards in your hand, so the count can differ even though the deck is identical. No one miscounted and no hidden force acted.

**Where the scatter vanishes (boundary conditions):**

- If you count **all 20 cards**, you get 40% every time. There is no leftover part for luck to choose.
- If every card is red, every hand is all red. With no variety in the source, there is nothing to vary.
- Counting everyone settles only a question about *those* people. If a shop counts every visitor this week but claims something about how the button works *in general*, this week is still one deal.

#### Misconception 1: "The sample result is the true value"

> [!question] Predict  
> A poll of one sample finds that 30% of people like a new bus route. Can you say that 30% of the whole town likes it?

> [!check]- Answer & Why  
> **Refute:** Our deck was 40% red, and deal 3 said 30%. Reading that hand as the truth would have been wrong.
>
> **Repair:** Say "this sample gave 30%". The town's true value may be higher or lower, even if the poll was run fairly.

#### Misconception 2: "A random sample should match almost exactly"

> [!question] Predict  
> A deal from the 40% deck shows 6 red. Does this prove the shuffle was unfair?

> [!check]- Answer & Why  
> **Refute:** A fair shuffle gives 6 or more red about 85 times in 1,000. That is uncommon but entirely possible.
>
> **Repair:** *Random* means no one steers which cards you get. It does not promise a miniature copy of the deck.

#### Noise is not the same as a tilted draw

Suppose someone secretly removes 4 black cards before you deal. Now 8 of the remaining 16 cards are red. Your hands still scatter, but around **50%**, while the deck you care about is 40% red. That is a selection filter.

Recall *Two Million Replies, Wrong Winner*. The 1936 *Literary Digest* poll had over two million replies and still picked the wrong president, because of who was on its lists and who chose to reply. **A larger sample does not remove selection bias.** Dealing more cards through the same filter leaves the filter in place.

| Deal again and ask... | Luck of the draw | Tilted draw or confounder |
| --- | --- | --- |
| Does it push the same way each time? | No, sometimes up and sometimes down | Yes, the same push tends to return |
| Do many repeats center on the true value? | Yes, for a fair draw | Not necessarily |
| Can one study have both? | Yes | Yes |

#### Boundary conditions for stronger-looking studies

No calculation or official-sounding stamp turns one deal into the true value. Study design matters, but each design protects against only certain rivals.

| Study type, in plain words | What it can help with | What can still go wrong |
| --- | --- | --- |
| **Randomized controlled trial (RCT):** a coin flip or similar decides who gets the treatment | People's traits do not steer who is treated | The flip is itself a deal, so groups can differ by luck. Uneven dropout can also break the match. |
| **Natural experiment:** some outside event, not the people themselves, sorts who is exposed | Can reduce self-selection | The sorting may not really be like a coin flip. Luck still acts. |
| **Regression:** a calculation that estimates how an outcome differs with one factor while holding other listed factors fixed | Holds fixed the confounders that were measured and included properly | Unmeasured confounders remain. Its output comes from a sample, so it is also an estimate. |

### Contrasting Cases

#### Case 1: Nothing differs, but the hands do

One 40% deck is dealt twice. The first hand has 4 red and the second has 6. The gap is **20 percentage points**, and nothing caused it except the draw.

This is not rare. About **34 in every 100 pairs** of hands from this deck differ by 2 or more red cards.

#### Case 2: The decks differ, but the hands hide it

Deck A has 8 red of 20 (40%). Deck B has 10 red of 20 (50%). One hand from A shows 5 red, and one hand from B shows 4.

The hands point the **wrong way**. Noise can make a gap look bigger, hide it, or flip it, and you cannot tell which from the direction you hoped for.

#### Non-example: A reversal that luck did not create

A clinic compares two treatments. Doctors mostly give the new one to severely ill patients.

| Patients | New treatment: recovered | Old treatment: recovered |
| --- | --- | --- |
| Mild | 90 of 100 (**90%**) | 720 of 900 (80%) |
| Severe | 360 of 900 (**40%**) | 30 of 100 (30%) |
| **Pooled** | 450 of 1,000 (45%) | 750 of 1,000 (**75%**) |

The new treatment does better in each slice but looks far worse when pooled. This is Simpson's paradox, produced here by an unequal case mix.

```mermaid
flowchart TD
    V["Severity"] --> T["Which treatment"]
    V --> R["True chance of recovery"]
    T --> R
    R --> O["Observed recovery rate"]
    L["Luck of which patients<br/>and outcomes we saw"] --> O
```

Each rate in the table still carries some noise. But if the same doctors treat a new batch of patients, they will again send the severe cases to the new treatment. **Luck reshuffles, while the doctors' habit repeats.**

This also shows why a gap between groups (a *correlation*, or association) does not by itself show causation. Here the pooled gap points against the within-slice comparison.

### Exit Check (Unassisted Production)

#### Worked example first: the checkout button

**Claim:** "The new button raised sales by 50%." A had 4 buyers of 10, and B had 6 of 10. A coin flip assigned buttons, and every visitor was counted.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the samples | Two groups of 10, giving 40% and 60% | These are estimates, not true values |
| 2. Restate the headline | +20 percentage points, or +50% relative change | "50%" sounds large but rests on 2 extra buyers |
| 3. Ask the deal-again question | Could two samples from one unchanged source differ this much? Our deck shows that a 20-point gap in groups of 10 can easily happen. | This puts luck on trial |
| 4. Check other rivals | The coin flip blocks self-choice of button, and no one dropped out | Ruling out one rival does not rule out the others |
| 5. Give a verdict | **Not established.** The button may help, but this result is too easy to get by luck to show it. | "Not shown" differs from "shown to do nothing" |

The deck is a stand-in, not an exact copy of shoppers. Real shoppers are not cards, and their true buying rate is unknown. The deck shows the kind of scatter to expect.

#### Faded example: your turn

> [!question] Complete steps 3 to 5  
> **Claim:** "Our routing app cuts late deliveries by 40%."
>
> 1. Samples: app users were late on 3 of 20 deliveries, and non-users on 5 of 20. Drivers chose whether to install the app.
> 2. Restated: 15% against 25%, which is 10 percentage points lower, or 40% lower in relative terms.
> 3. Deal-again question: ______
> 4. Other rivals: ______
> 5. Verdict: ______

> [!check]- Answer & Why  
> 3. The gap is only 2 deliveries. Two samples from one unchanged source can easily differ by that much.  
> 4. Drivers chose for themselves. More careful or experienced drivers might both install apps and run late less often. That is a possible confounder.  
> 5. **Not established.** Both luck and self-selection are live rivals. The app could still work.

#### Now without support

> [!question] 1. Mechanism recall  
> A friend says, "The deck did not change, so if the red count changed, someone miscounted." Explain what is wrong.

> [!check]- Answer & Why  
> Each hand is only part of the deck, and the shuffle decides which part. Different parts can contain different counts of red. The source stayed the same while the sample changed.

> [!question] 2. Discrimination  
> For each case, name the most prominent concern: luck of the draw, confounding, or selection.
>
> a) Three fair scoops of 20 screws from one large, well-mixed, unchanged bin contain 1, 3, and 0 faulty screws.  
> b) Gym members have lower blood pressure than non-members.  
> c) A survey of people still using an app after a year finds that most love it.

> [!check]- Answer & Why  
> a) **Luck of the draw.** The source is unchanged and each scoop catches different screws.  
> b) **Confounding.** Age or general health habits could affect both gym joining and blood pressure. Reverse causation is also possible, since health may affect who can join. Luck may add to the gap.  
> c) **Selection.** People who disliked the app had likely more reason to leave before the survey.

> [!question] 3. Novel transfer  
> "Reading program raises pass rate by 15 points." At School A, which chose to use the program, 14 of 20 pupils passed. At School B, which did not, 11 of 20 passed. Does the causal claim hold? Give your reasons.

> [!check]- Answer & Why  
> **It is not established.**
>
> - The rates are 70% and 55%, a gap that rests on 3 pupils. Luck of which pupils were in these classes is a live rival.
> - The school chose the program. Funding, teaching, or earlier reading skill could differ between the schools.
> - There is one school per side, so "the program" is tangled with everything else about that school.
>
> A stronger study would let chance decide which of many schools use the program. That addresses self-choice, though results would still carry noise.

> [!question] 4. Spiral link: chance and the *Literary Digest*  
> Imagine repeating the *Digest* poll many times, using the same kind of lists and the same voluntary replies, with voters' opinions unchanged. Thinking of chance as long-run counting, what would vary and what would persist?

> [!check]- Answer & Why  
> The exact percentages would **vary** somewhat, because different people would end up replying. The **tilt would tend to persist**, because the same filter would be at work. The repeats would center on the opinions of those likely to be listed and to reply, which need not match those of all voters.

### Retention Anchors

**Key Points**

- **True value:** what you want to know about the whole source.
- **Estimate:** what one sample says.
- **Sampling variability:** new samples from an unchanged source give different estimates.
- **Noise:** movement in results due to the luck of which cases you saw.

**Causal Edges**

- Source and draw process → what tends to show up in samples
- Luck of the draw → how one estimate misses
- Selection filter → a tilt that tends to return on every repeat
- Confounder → a gap between groups that the treatment did not create

**Refuted Misconceptions**

- "The sample result is the true value." It is one estimate.
- "A random sample matches almost exactly." In our deck, exact matches happen only about 35 times in 100.
- "A bigger sample removes bias." It does not remove a selection filter.
- "A gap between groups shows causation." Luck, confounding, selection, and reverse causation must be considered.

**The question to carry:** *If nothing had changed and we dealt again, could we see a gap like this?*

**Next Steps:** *Coin Steps* examines how the size of luck's misses depends on how many cases you count.
