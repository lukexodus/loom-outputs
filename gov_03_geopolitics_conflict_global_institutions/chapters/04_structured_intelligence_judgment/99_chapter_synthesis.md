## Chapter 4 Synthesis: Structured Intelligence Judgment

The chapter follows one chain: **question → evidence → rival explanations → judgment → watching → review**. Each tool protects a different link, so a strong step in one place cannot repair a weak step elsewhere.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Question with a deadline"] --> H["List rival hypotheses"]
    R["Incoming reports"] --> G["Grade source and claim<br/>Count independent origins"]
    H --> M["Competing hypotheses matrix<br/>Weigh evidence against"]
    G --> M
    K["Key Assumptions Check<br/>Find linchpins"] --> M
    B["Mirror imaging<br/>Confirmation<br/>Anchoring"] -. distort .-> H
    B -. distort .-> M
    B -. distort .-> E
    M --> E["Key judgment<br/>Likelihood and confidence"]
    K --> E
    D["Gaps, denial, deception"] -- weaken --> C["Basis for confidence"]
    G --> C
    C --> E
    E --> I["Indicators and warning threshold"]
    I -- new observations --> R
    E --> P["Post-mortem<br/>Score it, guard against hindsight"]
    P -- lessons --> G
    P -- lessons --> K
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure if you mix them up |
| --- | --- | --- | --- |
| **Source reliability** vs **claim credibility** | How good is this source's record? | How believable is this particular claim? | A trusted source's guess is treated as fact |
| **Mirror imaging** vs **confirmation bias** | Am I giving them *my* priorities? | Am I reading evidence to fit *my* answer? | You fix the reading of reports but keep the wrong picture of their aims |
| **Confirmation bias** vs **anchoring** | Is my answer changing what the evidence means? | Is my first number holding the new one too close? | Evidence is read fairly, yet the estimate still barely moves |
| **Key Assumptions Check** vs **competing hypotheses** | What unobserved belief holds up this answer? | Which explanation has the least evidence against it? | A neat matrix rests on a belief nobody tested |
| **Likelihood** vs **confidence** | How probable is the event? | How solid is the basis for that estimate? | "High confidence" is heard as "it will happen" |
| **Denial** vs **deception** | What true thing might be hidden? | What false thing might be promoted? | You search for missing facts while accepting planted ones |
| **Diagnostic item** vs **indicator** | Does what I have now separate the hypotheses? | What should I watch for that would separate them later? | You keep re-reading old reports and set no watch |
| **Collection gap** vs **untested concept** | What information do I lack? | What explanation have I failed to challenge? | You ask for more reports and then read them the same way |

### Interleaved Practice Set

All countries and events below are invented.

> [!question] Problem 1: Three cables  
> Three reports say Country A will not cross the border before 1 June. All cite "diplomats," and all trace back to one dinner conversation with a single official from A. Your colleague writes: "High confidence. War would wreck their economy, so they would never do it." What is wrong, and how would you rewrite the judgment?

> [!check]- Answer & Why
>
> - **Origins:** there is one independent origin, not three. The official may also be passing on a message that A wants heard.
> - **Mirror imaging:** economic cost changes A's payoffs, but A's ranking of those payoffs decides. Your colleague has assumed that ranking.
> - **Likelihood and confidence:** "never" states an outcome and "high confidence" describes the basis. The basis here is thin.
>
> One defensible rewrite, with an illustrative estimate:
>
> "We judge it unlikely (20–45%) that A will cross the border before 1 June. We have low confidence, because this rests on one official and an untested view of A's priorities. Evidence that A's leaders rank territory above economic loss would raise the likelihood."
>
> Record the judgment and its date so it can be scored later.

> [!question] Problem 2: The matrix  
> Hypotheses: **H1** routine exercise, **H2** pressure to win concessions, **H3** attack preparation. C means consistent and I means inconsistent.
>
| Evidence | H1 | H2 | H3 |
| --- | --- | --- | --- |
| E1: Armor moves near the border | C | C | C |
| E2: Blood supplies move forward | I | I | C |
| E3: An annual exercise is announced | C | C | C |
| E4: A private demand with a deadline is sent | I | C | C |
>
> E2 comes from one source graded C3. A colleague says: "All four items fit H3, so it is proven." Rank the hypotheses and respond.

> [!check]- Answer & Why
>
> - **Count marks against:** H1 has two, H2 has one and H3 has none. The initial ranking is H3, H2, H1.
> - **Drop the non-diagnostic rows from the ranking:** E1 and E3 mark every hypothesis the same. An announced exercise could also be cover.
> - **Test the deciding item:** C3 means a fairly reliable source and a possibly true claim. Without E2, H2 and H3 **tie** with no marks against, while H1 has one.
> - **Response:** consistent does not mean proven. The lead of H3 over H2 depends on one item, so check E2 through an independent route and report all three hypotheses.

> [!question] Problem 3: The quiet fleet  
> Your warning rule is: raise an alarm if five or more new ships arrive in one month. Three arrive each month for five months. Your estimate of a blockade moves from 10% to 12%, then 15%, then 17%. Last week some ships stopped broadcasting their positions. What needs repair?

> [!check]- Answer & Why
>
> - **Threshold:** 15 ships arrived in total, but the rule never fired. Add a running-total threshold to catch salami slicing.
> - **Anchoring:** the small steps may reflect attachment to 10%. Ask what you would estimate if you saw all the current evidence for the first time. The answer may be higher, but it need not be.
> - **Silent ships:** this could be denial. It does not show that the ships left, and it does not by itself prove a blockade. Check by another route, such as imagery.
> - **Indicators:** name signs that a blockade and an exercise would predict differently, and set review dates.

> [!question] Problem 4: The empty photographs  
> Country B hid a weapons site ten years ago. This year, satellite photos of a suspect area show nothing, but cloud covered it on most passes. An analyst says: "B lied before, and we see nothing because they are hiding it. High confidence." A second says: "No photos, no program." Judge both.

> [!check]- Answer & Why
>
> - **First analyst:** past deception raises suspicion but does not establish present conduct. Treating an empty photo as proof of hiding lets any result support the theory, which is confirmation bias.
> - **Second analyst:** a missing sign counts against a hypothesis only if you would probably have seen it. With heavy cloud, you probably would not.
> - **Better approach:** state the collection gap, run a serious test of the "no program" explanation, and name observations that the two explanations predict differently. Keep confidence low unless the basis improves.

### Novel Transfer Challenge

> [!question] The supplier that "cannot fail"  
> You advise a hospital that relies on one overseas supplier of sterile tubing. Last year you put the chance of a supply stoppage at 5%. Now:
>
> - Two news sites report unpaid wages at the factory. Both cite the same union post.
> - A shipping agent you have found dependable says, "Orders are down. I think they'll close."
> - The supplier says all is well.
> - Your director says, "Their government would never let it close. Ours wouldn't."
>
> Build a judgment about a stoppage in the next six months, and a plan for watching it.

> [!check]- Answer & Why
>
> 1. **Grade each claim.** The two news items have one origin. The agent may have seen fewer orders, but "they'll close" is an inference. The supplier has an interest in reassuring you.
> 2. **List rivals before weighing.** For example: normal operations, a temporary cash squeeze, or heading to closure. Falling orders may fit both of the last two.
> 3. **Check the linchpin.** "Their government will rescue the factory" is an unobserved assumption borrowed from your own government. If it is false, closure becomes more likely. Look for that government's past rescues and current statements.
> 4. **Loosen the anchor.** Estimate from today's evidence instead of nudging last year's 5%.
> 5. **State the judgment.** One illustrative version: "A stoppage in the next six months is unlikely (20–45%). Confidence is low because the evidence is thin and the supplier's finances are unseen. Audited accounts could move the estimate either way."
> 6. **Set indicators and thresholds.** Watch for missed shipment dates, new demands for advance payment and further wage arrears. Decide now what combination or running total triggers action, and set a review date.
> 7. **Act on costs as well as odds.** An "unlikely" stoppage can still justify a backup supplier or extra stock, because running out of sterile tubing is costly. The high stakes should change your preparation, not your probability.
> 8. **Plan the review.** Record what you knew and judged today. A later stoppage, or none, would not on its own show that the estimate was wrong.
