## Chapter 7 Synthesis: Groups, Crowds, and Viral Spread

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph ROOM["Inside a discussing group"]
        LEAN["Shared leaning"] --> POOL["Lopsided pool of reasons"]
        LEAN --> COMP["Seeing where others stand"]
        POOL --> POL["Polarization: average moves further"]
        COMP --> POL
        HOLD["Shared facts have more holders"] --> DOM["Shared facts dominate talk"]
        DOM --> HP["Hidden profile stays unsolved"]
        LEAD["Early leader opinion"] --> COST["Objecting costs more"]
        COST --> SIL["Doubts stay unvoiced"]
        SIL --> AGREE["Appearance of agreement"]
        AGREE --> SIL
        SIL --> HP
    end

    subgraph CROWD["Across a crowd watching choices"]
        HIST["Visible choice history"] --> CAS["Cascade: own clue no longer changes the choice"]
        CAS --> HIDE["That clue stays hidden"]
        HIDE --> THIN["Crowd grows faster than evidence"]
        EARLY["Chance early lead"] --> SEEN["More visibility"]
        SEEN --> TRIES["More tries"]
        TRIES --> BIG["Bigger lead"]
        BIG --> SEEN
    end

    subgraph STORY["As a story travels"]
        AROUSE["Energizing content"] --> SHARE["More sharing"]
        SHARE --> RECALL["Repetition and easy recall"]
        RECALL --> FREQ["Higher frequency estimate"]
        FREQ --> CONCERN["Visible concern and coverage"]
        CONCERN --> SHARE
    end

    subgraph SIDE["Group identity (inferred chain)"]
        ID["This group is part of me"] --> UNW["Some answers unwelcome"]
        UNW --> SCR["Harder search for flaws"]
        SCR --> TALLY["Lopsided tally that feels fair"]
    end

    TALLY -. "may feed" .-> POOL
    SHARE -. "visible counts may feed" .-> SEEN
    CONCERN -. "may raise" .-> COST
```

Solid arrows summarize links from the units. **Dotted arrows are [Inference]:** plausible bridges between units that the units do not demonstrate.

**The thread to carry:** agreement, popularity and repetition can all grow without any growth in independent evidence.

### Side-by-Side Discrimination Table

| Confusable pair | Think **A** when | Think **B** when | Failure mode |
| --- | --- | --- | --- |
| **A:** Hidden profile **B:** Polarization | Pooled facts favor a different option than each member's partial view does | The group's average moves further toward its starting side | Treating stronger agreement as proof the facts were pooled |
| **A:** Suppressed dissent **B:** Information cascade | A person still doubts but withholds it or drops it under pressure | A person follows because the choice history reasonably outweighs their own clue | Calling every silent follower either fearful or rational |
| **A:** Cascade **B:** Cumulative advantage | The question is whether someone's choice would flip if their clue flipped | The question is whether being ahead raises the chance of gaining more | Reading either one from a popularity chart alone |
| **A:** Cumulative advantage **B:** Stronger appeal | Past popularity reaches new choosers and changes their odds | One item is chosen more even when nobody sees past choices | Assuming it must be only one; both can operate |
| **A:** Availability cascade **B:** Information cascade | Talk makes something easier to recall, so it seems more frequent | Visible choices lead people to set aside private clues | Using "cascade" as if both had the same mechanism |
| **A:** Motivated reasoning **B:** Reasonable prior doubt | The bar rises because the answer is unwelcome | The bar rises for surprising claims, whichever side benefits | Diagnosing bias from disagreement alone |
| **A:** Groupthink claim **B:** Bad outcome | There is process evidence, and rival explanations have been tested | All you know is that the decision turned out badly | Working backward from the ending |

### Interleaved Practice Set

> [!question] 1. The confident panel  
> Three panelists compare candidates A and B. Treat every fact as true and equally important. All three know A's three strengths and one strength of B. Each also knows one *different* extra strength of B.
>
> All three start out preferring A. After discussing mostly A's strengths, their average preference moves from 6.5 to 8.5 (0 = surely B, 5 = neutral, 10 = surely A).
>
> What did each person see, what would pooling show, and what two patterns are present? Suggest one change.

> [!check]- Answer & Why
>
> - **Each person saw:** A with 3 strengths, B with 2.
> - **Pooling shows:** A with 3 strengths, B with 4.
> - **Hidden profile:** the full set favors B, but each partial view favors A.
> - **Polarization:** the average moved further toward its starting side.
> - **One change:** before anyone states a preference, have each person list every fact they hold, then compare the combined list.
>
> Nothing here shows that anyone held back a doubt, so groupthink is not established.

> [!question] 2. The widening gap  
> Two study apps appear in a store that displays download counts.
>
|  | App A | App B |
| --- | --- | --- |
| Total after week 1 | 90 | 10 |
| Total after week 10 | 900 | 100 |
>
> Ana says, "The gap went from 80 to 800, so popularity is feeding itself." Ben says, "No, A is simply better." Who is right?

> [!check]- Answer & Why  
> **Neither claim is established.**
>
> - A held 90% of downloads at both points. A steady advantage in appeal would widen the raw gap with no popularity effect at all.
> - A steady share does not rule out social influence either.
> - Downloads do not directly show quality.
>
> **Test:** randomly assign new users to several separate stores. Some show download counts, others hide them. If visible counts make market shares more lopsided, that supports cumulative advantage. If winners also differ more between visible-count stores, outcomes are less predictable. A's performance with counts hidden tells you about its appeal under those conditions.

> [!question] 3. "It's happening everywhere"  
> A neighborhood chat has 60 posts this month about phone snatching, all tracing to 2 incidents. The same month last year also had 2, with similar recording practices and foot traffic.
>
> The mayor's office releases these figures. Residents who oppose the mayor reject them immediately, though they accepted the chat posts without checking.
>
> What can you conclude, and what two processes might be at work?

> [!check]- Answer & Why
>
> - **Evidence:** 60 mentions are not 60 events. The recorded count did not rise, although numbers this small cannot rule out a modest change in underlying risk.
> - **Possible availability cascade:** repeated posts make incidents easy to recall, concern rises, and more posting follows. To support this, check whether perceived frequency and concern rose along with the talk.
> - **Possible motivated reasoning:** the figures face a higher bar than the posts did.
>
> Questioning official figures can be reasonable, for example if many incidents go unreported. The test is whether the residents would check just as hard if the figures supported their side.

> [!question] 4. The show of hands  
> A manager says, "I think we should launch now." Six staff then vote yes, one after another. The launch fails. Someone says, "Classic groupthink."
>
> What would you ask to separate at least three explanations?

> [!check]- Answer & Why  
> Ask what each person privately knew and thought *before* the manager spoke, and what was actually said.
>
| What you find | Explanation it would support |
| --- | --- |
| Some privately opposed launching but kept quiet | Suppressed dissent |
| Some had a mild doubt, then reasonably took earlier yes votes as stronger evidence | Cascade-like copying |
| Each sincerely favored launching, but their combined facts favored waiting | Hidden profile |
| The facts reasonably favored launching at the time | A sound bet that turned out badly |
>
> These can overlap. Memories gathered after the failure may be colored by hindsight, so records made beforehand are stronger. Next time, collect written views and reasons before the manager speaks.

### Novel Transfer Challenge

> [!question] The rare bird  
> A birdwatching club uses an app where everyone can see earlier identifications and a running "agree" count.
>
> - One member reports a rare bird with a written description and no photo.
> - Within a day, 39 others click "agree."
> - Of those 39, **33 never visited the site**.
> - Of the 6 who visited, **4 read the rare-bird label before looking** and reported seeing it.
> - The other **2 went without knowing the label** and each recorded a common look-alike.
> - One veteran has a doubt about the wing markings but stays quiet because the club president has praised the find.
> - Members are now posting, "Rare birds are really showing up here lately!"
>
> 1. How much support do the 40 rare-bird entries provide?
> 2. Which chapter patterns might apply, and what remains unproven?
> 3. Design a better verification process.

> [!check]- Answer & Why  
> **1. Far less than "40" suggests.**
>
> - There is 1 original observation.
> - The 33 non-visitors add no new observation of the bird.
> - The 4 label-first visitors add some evidence, but it is not fully independent.
> - The 2 label-unaware visitors provide evidence against the rare identification.
>
> This does not prove the report wrong. It shows that the count is a poor measure of its strength.
>
> **2. Possible patterns**
>
| Pattern | Clue | Still unknown |
| --- | --- | --- |
| Copying or cascade | Agreement follows a visible history | Whether anyone's own clue was overridden; social approval could also explain clicks |
| Suppressed dissent | The veteran holds back a doubt | How much it would change others' views |
| Unpooled unique information | The wing-marking concern is not shared | Whether this is a true hidden profile |
| Availability cascade | Excited talk about one claimed sighting spreads | Whether members now estimate rare birds as more frequent |
| Motivated reasoning | The club may want the find to be real | Whether members actually apply a lower bar to it |
>
> **3. A better process**
>
> - Hide the proposed identification and count until an observer submits their own.
> - Offer "cannot tell" as an answer.
> - Ask for observed features and photos, not just agreement.
> - Collect doubts privately before leaders comment.
> - Count separate observations separately from endorsements.
> - Apply the standard you would use if a rival club had made the report.
>
> **Line to keep:** *Before counting heads, ask how many of them actually saw something for themselves.*
