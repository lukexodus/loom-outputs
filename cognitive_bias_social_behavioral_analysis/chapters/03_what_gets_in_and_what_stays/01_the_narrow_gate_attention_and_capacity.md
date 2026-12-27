## The Narrow Gate: Attention and Capacity

### Advance Organizer

Earlier units asked how a price or choice, once you have it in front of you, gets judged. This unit asks an earlier question: **did the information get in at all, and could the person work with it?**

A campaign can print a fee in plain sight and still have it go unseen. A shopper can see every fact and still compare badly. These are two different failures.

| Question to ask | Limit involved | Typical failure |
| --- | --- | --- |
| Was the person looking *for* something else? | Attention | Never notices it |
| Did the person have to juggle too much? | Holding information in mind | Drops or ignores parts |

One tool from the unit on fair comparisons carries over: to learn what caused a difference, **change one thing and keep the rest the same**.

> [!question] Entry Prediction  
> You watch a short video of two teams passing basketballs, one in white shirts and one in black. Your job is to count the passes made by the white team. Partway through, a person in a gorilla suit walks into the middle of the players, beats their chest, and walks out.
>
> Out of 100 viewers doing the counting job, how many do you think miss the gorilla: about 0, about 5, or about 50? Commit to one and give a reason.

> [!check]- Answer & Why  
> **About 50.** In Simons and Chabris's 1999 study, 46% of observers missed the unexpected event, pooled across several versions of the film (some used a gorilla suit, others a woman with an open umbrella). That is roughly 46 in every 100.
>
> If you said 0 or 5, you probably assumed that eyes work like a camera that records whatever is in front of it. The rest of this unit replaces that picture. If you already knew the video, your knowing is itself covered below.

### Intuition to Formalism (Concreteness Fading)

#### Experiment 1: Same film, different job

Viewers who simply watch the film, with no counting job, find the gorilla hard to miss. Viewers who count passes often miss it. The film is the same; the **job** is what changed.

- **Selective attention** means giving processing to some of the available information (here, white shirts and the ball) while giving much less to the rest.
- **Inattentional blindness** means failing to notice something plainly visible and unexpected because attention is busy with something else.

The first is the filter. The second is one cost of using it.

#### Experiment 2: Same letters, different grouping

Look at each row for five seconds, cover it, and write it down.

| Row | Letters |
| --- | --- |
| 1 | S D M A F T A U N I B A |
| 2 | FBI · USA · DNA · ATM |

Both rows contain the same 12 letters. Row 2 is usually far easier. (Trying both yourself is only a demonstration. A fair test would randomly give different people different rows.)

- **Working-memory capacity** is the limited amount of information you can hold in mind and use at one time.
- A **chunk** is one meaningful unit that packs several pieces together, using something you already know.

Row 1 asks you to hold up to 12 separate units. Row 2 asks for four, if those abbreviations are familiar to you.

#### The picture

```mermaid
flowchart TD
    S["Everything in view or earshot"] --> A{"Gate 1: Is attention selecting it?"}
    A -- "No, and it is unexpected" --> M["May go unnoticed"]
    A -- "Yes" --> C{"Gate 2: Does it fit in about 3 to 5 chunks?"}
    K["Prior knowledge or helpful layout"] -- "packs pieces into chunks" --> C
    C -- "Yes" --> U["Can be held and compared"]
    C -- "No" --> D["Some pieces dropped or ignored"]
```

The diagram is a simplification. Unattended things are not always completely lost, and the two gates interact.

#### The rule

1. **Attention:** A busy viewer *can* miss a plainly visible, unexpected event.
2. **Capacity:** When a comparison requires juggling more than about four unorganized items, expect it to get worse.

"Can" and "about" matter. Neither rule says that every person fails every time.

#### Worked example: two phone plans read aloud

A salesperson quickly *says* two plans to a shopper who uses 8 GB of data a month.

| Fact | Plan A | Plan B |
| --- | --- | --- |
| Monthly fee | $20 | $25 |
| One-time sign-up fee | $90 | $0 |
| Data per month | 10 GB | 15 GB |
| Contract length | 12 months | 12 months |

**Step 1: Count the load.** There are $2 \times 4 = 8$ facts, heard rather than seen. *Why it matters:* this is well above about four, so predict that something gets dropped. A likely slip is "A is cheaper, it's $20," with the sign-up fee left out.

**Step 2: Remove what cannot change the decision.** Both contracts last 12 months. Both data limits cover 8 GB. *Why:* a fact that does not separate the options should not take up space. (This relies on the shopper not valuing the extra data.)

**Step 3: Merge pieces that belong together.** Combine the fees into one yearly cost.

$$
A = 12 \times 20 + 90 = 330 \qquad B = 12 \times 25 + 0 = 300
$$

*Why:* several numbers become one meaningful chunk per plan.

**Step 4: Compare the chunks.** "A costs 330, B costs 300." B is $30 cheaper for the year despite its higher monthly fee.

**Step 5: Redesign.** Show each plan's first-year total in writing, side by side. *Why:* the page now holds the facts, so the shopper's mind does not have to.

#### Your turn: faded example

> [!question] Finish the diagnosis  
> A tired parent hears two TV packages described on the phone. **X:** $8 a month plus a $36 one-time box fee. **Y:** $10 a month with no fee. Both run 12 months and both include the two channels the family watches.
>
> - Step 1 (done for you): there are 8 spoken facts across the two packages.
> - Step 2: Which facts can be set aside, and why?
> - Step 3: What single chunk would you make for each package?
> - Step 4: Which is cheaper, and by how much?

> [!check]- Answer & Why  
> **Step 2:** Set aside contract length and channels. They are the same for both, so they cannot tip the choice.
>
> **Step 3:** Yearly cost. X is $12 \times 8 + 36 = 132$. Y is $12 \times 10 = 120$.
>
> **Step 4:** Y is $12 cheaper for the year, although X has the lower monthly fee. Turning several facts into one number per package brings the comparison within capacity.

### First-Principles Mechanism & Misconceptions

#### Why these limits exist

More information arrives than a person can fully process. Attention gives priority to whatever serves the current goal. That is useful: it is how you count passes among moving bodies. The price is that things outside the goal get less processing, including things you would have cared about.

Capacity is a second limit. To compare options you must hold pieces *together* and relate them. An estimate of about seven items became well known from George Miller's 1956 paper. Later work that made it harder to group items or silently repeat them puts the figure nearer **three to five chunks** (Nelson Cowan's 2001 review). Researchers still debate whether this works like a fixed number of slots or a shared supply that can be spread thinly.

#### Misconception: "Anything in front of my eyes gets noticed"

**Predict.** Experts searching an image carefully will surely see a gorilla drawn on it.

**Refute.** Drew, Võ, and Wolfe (2013) asked 24 radiologists (doctors who read medical scans) to search lung scans for small growths. In the last scan, the researchers inserted a gorilla shape 48 times the size of a typical growth, fading in and out across a few image slices. **20 of the 24 did not report it.** Eye tracking, which records where someone is looking, showed that most of those who missed it had looked right at its location.

**Repair.** Light reaching your eyes is not the same as noticing. Ask what the person's attention was set to find.

#### Three more traps

| Tempting belief | What is wrong with it | Better rule |
| --- | --- | --- |
| "I know about this, so I'm protected." | Simons (2010) found that viewers who knew about the gorilla spotted it, but were no better at spotting *other* unexpected changes in the film. | Knowing the name helps little with the next surprise. Change the task or the display. |
| "Offer a reward and people will catch and hold everything." | A reward may raise effort on the rewarded job. That does not by itself widen the gate, and effort aimed at counting is not aimed at gorillas. [Inference] | Check *what* the reward directs effort toward. Do not assume more effort fixes a limit. |
| "The lab found 46% and four items, so those apply everywhere." | Noticing varies with the task and with how much the surprise resembles what you are tracking. Capacity depends on the material and on what you already know. | Carry over the mechanism, then test the number in the new setting. |

#### Boundary: what counts as a chunk depends on the person

Chase and Simon (1973) briefly showed chess positions to players. A master rebuilt positions from real games far better than a beginner did. With pieces placed randomly, that advantage largely disappeared. The master had familiar patterns to use as chunks, not a generally bigger memory.

Similarly, one student who practised for over 230 hours went from recalling about 7 digits to about 80, largely by treating digit groups as running times. His span for letters stayed ordinary (Ericsson, Chase, and Faloon, 1980).

So count **chunks for this person**, not symbols on the page.

### Contrasting Cases

| Case | What happens | Diagnosis | Why | Redesign |
| --- | --- | --- | --- | --- |
| **A. Shelf** | A shopper hunting for one red cereal box walks past a large new sign about a price change. | Possible inattentional blindness | Visible, unexpected, and attention was set on something else. | Put the notice on the item being searched for. |
| **B. Meeting** | A club hears five venues, each with price, distance, size, and date, all spoken. Members argue about price only. | Likely capacity overload | $5 \times 4 = 20$ loose facts must be related. | Rule out unavailable dates, then show a written table. |
| **C. Expert** | A regular cook hears 10 ingredients and repeats them as "the sauce, the marinade, the garnish." | **Looks like overload, but may not be** | For this person it is three chunks. | None needed unless newcomers must follow. |
| **D. Checkout (non-example)** | A booking site adds a cleaning fee only on the final screen. A shopper did not know about it earlier. | **Not inattentional blindness** | The fee was not visible earlier. This is drip pricing. | Show the full price from the start. |

Before settling on a diagnosis, check rival explanations. Someone who ignores a fee may have seen it and not cared. Someone who picks the worse plan may be reacting to a default, a left digit, or a zero price. A limit of attention or capacity is a **candidate mechanism** until a comparison supports it.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> In your own words, explain how a person can (a) miss something plainly visible and (b) see every fact but still compare poorly.

> [!check]- Answer & Why  
> (a) Attention favours information that serves the current task, so an unexpected thing outside that task may get too little processing to be noticed.
>
> (b) Only about three to five chunks can be held and related at once. More loose pieces than that means some are likely to be dropped or ignored.
>
> A strong answer separates the two: the first is about *selecting*, the second about *holding and relating*.

> [!question] 2. Discrimination  
> Classify each as attention, capacity, or neither.
>
> 1. A driver following a map's blue line does not notice a new shop sign beside the road.
> 2. A customer hears four phone bundles with five features each and then says, "Just give me the first one you mentioned."
> 3. A customer reads a delivery fee aloud, says it is annoying, and pays it.

> [!check]- Answer & Why
>
> 1. **Attention.** The sign was visible and unexpected while the driver was occupied. This assumes it was really in view.
> 2. **Capacity** is a strong candidate: $4 \times 5 = 20$ spoken facts. A rival explanation is that the customer simply did not care and wanted to leave.
> 3. **Neither.** The fee was noticed and held. Paying it may reflect need or effort already spent, which calls for a different analysis.

> [!question] 3. Novel transfer: a group failure  
> Six volunteers proofread a flyer. Each is told to hunt for spelling mistakes. The flyer goes out with the wrong event date in huge type, and nobody caught it. Someone says, "They must have been careless. Next time, pay them." Diagnose this, name one rival explanation, and propose a fix.

> [!check]- Answer & Why  
> **Candidate mechanism:** inattentional blindness. Attention was set on spelling, and a correctly spelled but wrong date was not what anyone was looking for. Large type does not guarantee noticing. Adding more people with the same job repeats the same filter.
>
> **Rival explanation:** they read the date but did not know the correct one. That is missing knowledge, not missed information.
>
> **Fix:** give one person the separate job of checking date, time, and place against the original booking. Paying for spelling accuracy would direct effort at spelling, so it need not help with the date.

> [!question] 4. Spiral link: is the test fair?  
> To show that grouping helps, a company gives one random half of shoppers a loose list of 12 product facts. The other half gets 4 grouped headings containing only 8 of those facts. The second group compares better. What can you conclude?

> [!check]- Answer & Why  
> Random assignment helps make the *people* comparable, so the new design as a whole plausibly caused the difference. But you cannot say grouping did it, because **two things changed**: grouping and the number of facts. The number of facts is a confound.
>
> A fair test gives both halves the same facts and changes only the grouping. To study removing facts, run that as a separate condition.

### Retention Anchors

**Primitives**

- **Selective attention:** processing some information in preference to the rest.
- **Inattentional blindness:** missing a visible, unexpected thing while attention is busy.
- **Working-memory capacity:** the limit on what can be held and used at once, roughly three to five chunks.
- **Chunk:** one meaningful unit built from several pieces.

**Causal edges**

- Busy with one target → less processing for the rest → a plain event can be missed.
- Too many loose pieces → some dropped or ignored → weaker comparison.
- Familiar patterns or grouping → fewer chunks → more can be compared.
- Written totals or tables → less to hold in mind → easier comparison.

**Refuted**

- "If it is in front of me, I will notice it."
- "Naming the bias protects me."
- "A reward will reliably fix it."
- "One lab number fits every setting."

**Two diagnostic questions:** *What was this person looking for? How many chunks did they have to juggle?*
