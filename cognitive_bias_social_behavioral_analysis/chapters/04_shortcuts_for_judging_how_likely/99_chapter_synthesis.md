## Chapter 4 Synthesis: Shortcuts for Judging How Likely

This chapter has one thread. A hard question ("How likely is it?") can be quietly swapped for an easier one. The swap helps when the easy answer tracks the truth and misleads when it does not.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Hard question: How likely is it?"] --> S["Question substitution"]
    S --> A["How easily does it come to mind?<br/>(availability)"]
    S --> R["Does it look the part?<br/>(representativeness)"]

    V["Vividness, recency, retelling"] --> A
    R --> B["Base rate gets too little weight"]
    R --> C["Detailed story feels likelier<br/>(conjunction fallacy)"]
    R --> G["Short run should look random<br/>(gambler's fallacy, small samples)"]

    A --> J["First judgment"]
    B --> J
    C --> J
    G --> J

    J --> T{"How do you test it?"}
    T -->|"Seek only a yes"| CB["Confirmation bias:<br/>belief survives untested"]
    T -->|"Seek a result that could say no"| D["Disconfirming test"]

    D --> E{"Does the cue track truth<br/>in this setting?"}
    E -->|"Yes, checked by counts"| OK["Shortcut is useful here"]
    E -->|"No"| FIX["Count cases, use base rates,<br/>check for memory in the process"]
```

### Side-by-Side Discrimination Table

| Confusable pair | It is A when... | It is B when... | Failure mode to watch | Repair |
| --- | --- | --- | --- | --- |
| **A:** Availability **B:** Representativeness | Examples come to mind **easily** | The case **resembles** a type | A: memorable looks common. B: matching looks probable. | A: count all cases. B: add the base rate. |
| **A:** Base-rate neglect **B:** Conjunction fallacy | Details crowd out **group size** | "A and B" is ranked above **A alone** | A: forgetting the pool. B: rewarding extra detail. | A: count matches in each group. B: check which claim contains the other. |
| **A:** Small-sample belief **B:** Gambler's fallacy | A few cases are treated as **representative** | An opposite result is expected to **repay** a run | A: a pattern read from noise. B: "it's due." | A: ask how many cases. B: ask whether the process has memory. |
| **A:** Availability **B:** Confirmation bias | What reaches **memory** is lopsided | What you **seek, read or keep** favors your belief | A: poor sample by recall. B: poor test by choice. | A: ask which cases never reached you. B: name the losing result first. |
| **A:** Useful shortcut **B:** Misleading shortcut | The cue **tracks the truth** here | The cue **tracks something else** | Carrying trust from one setting into another | Check hits and misses in *this* setting. |

These can occur together. A vivid story may be easy to recall, look typical, and then be checked only for support.

### Interleaved Practice Set

> [!question] Problem 1: The Lost Parcels  
> Mara has seen three viral posts about Courier X losing parcels. She searches "Courier X lost my parcel," finds dozens more, and concludes X is riskier than Courier Y.
>
> Last month, X lost 100 of 50,000 parcels. Y lost 20 of 2,000.
>
> Which courier lost parcels at a higher rate? What went wrong in Mara's reasoning, and what would have been a better test?

> [!check]- Answer & Why  
> **Y had the higher rate.** X lost 100 ÷ 50,000 = **0.2%**. Y lost 20 ÷ 2,000 = **1%**, five times X's rate.
>
> - **Availability:** viral posts made X's losses easy to recall.
> - **Confirmation bias:** her search could only return complaints about X.
> - **Missing denominator:** more losses can come simply from handling more parcels.
>
> **Better test:** say in advance, "If X does not lose a higher share of parcels than Y, my belief is wrong." One month is still limited evidence, so check several.

> [!question] Problem 2: The Sketching Student  
> Leo is quiet, sketches buildings and loves museums. Rank these from most to least likely:
>
> - (a) Leo studies business.
> - (b) Leo studies architecture.
> - (c) Leo studies architecture and builds models at home.
>
> Leo was picked at random from a university with 200 business students and 20 architecture students. His description fits 10% of business students and 60% of architecture students.

> [!check]- Answer & Why  
> **a, then b, then c** (c could at most tie b).
>
> - Business matches: 10% of 200 = **20 students**.
> - Architecture matches: 60% of 20 = **12 students**.
> - Model-building architecture matches are some or all of those 12, so **12 or fewer**.
>
> The description *is* useful evidence, since it fits architecture students six times as often. That advantage cannot fully offset a group one tenth the size. The added detail in (c) may make the story richer, but it cannot make it likelier.

> [!question] Problem 3: Three Claims at Game Night  
> A die has been rolled 15 times with no six. A separate, well-shuffled 52-card deck has had 10 cards removed, none of them aces.
>
> - Ana: "A six is due."
> - Ben: "An ace is now more likely on the next draw."
> - Cy: "No six in 15 rolls proves the die is loaded."
>
> Who is right?

> [!check]- Answer & Why  
> **Only Ben.**
>
> - **Ana:** if the die is fair, the next chance of a six is still 1 in 6. Past rolls do not change it.
> - **Ben:** cards were not replaced, so the deck changed. The chance of an ace rose from 4/52 (about 7.7%) to 4/42 (about 9.5%).
> - **Cy:** a fair die gives no six in 15 rolls about 6% of the time. That is uncommon but not proof. Roll many more times and count.

> [!question] Problem 4: The Warehouse Rule  
> The rule is: "If a parcel is fragile, it must have a red sticker." For four parcels, you can see only one fact each: **fragile**, **not fragile**, **red sticker**, **no sticker**.
>
> 1. Which parcels must you check?
> 2. A worker guesses "heavy means fragile." In the kitchenware section, 30 of 40 heavy parcels were fragile. In the hardware section, 4 of 40 were. Should the worker use this cue?

> [!check]- Answer & Why
>
> 1. Check **fragile** (it might lack a sticker) and **no sticker** (it might be fragile). These are P and not-Q. A red sticker on a non-fragile parcel would not break this rule.
> 2. **It depends on the section.** Cue validity is 30 ÷ 40 = **75%** in kitchenware and 4 ÷ 40 = **10%** in hardware. The cue may help in the first, although it is still wrong 1 time in 4. It is a poor guide in the second.
>
> A guess from a cue also does not replace checking the rule when mistakes are costly.

### Novel Transfer Challenge

> [!question] The Community Garden Alarm  
> A gardener is sure a new fertilizer causes leaf spots. She remembers several badly spotted tomato plants and has been inspecting only the fertilized beds.
>
> A full count shows:
>
|  | Spotted | Not spotted | Total |
| --- | --- | --- | --- |
| Fertilized | 30 | 120 | 150 |
| Not fertilized | 10 | 40 | 50 |
>
> She then says: "It's more likely that the fertilizer caused the spots *and* was applied too heavily than just that it caused them. And after three bad weeks, next week is due to be better."
>
> What would you tell her? Address the count, her search, both of her last claims, and what to do next.

> [!check]- Answer & Why
>
> - **The count:** spotting is 30 ÷ 150 = **20%** with fertilizer and 10 ÷ 50 = **20%** without. The raw numbers, 30 against 10, differ because more plants were fertilized. This count shows no link between fertilizer and spots.
> - **The search:** vivid plants were easy to recall (**availability**), and inspecting only fertilized beds could not reveal spots elsewhere (**confirmation bias**).
> - **The richer story:** "caused the spots *and* was applied too heavily" cannot be more probable than "caused the spots." This is the **conjunction rule**.
> - **"Due to be better":** bad weeks do not earn a good one. Ask whether the process has **memory**. If the spots come from a spreading disease, this week could make next week *worse*.
> - **Next step:** name a result that would count against each explanation. For example, give similar plants fertilizer or no fertilizer, assigned by chance, under the same watering and light. Also have someone knowledgeable check for disease or pests.
>
> **Do not overclaim.** Equal rates in one count do not prove the fertilizer is harmless. The beds may differ in other ways, and a heavy dose in a few beds could be hidden in the total.

**Chapter check, in four questions:**

1. What easier question might I be answering?
2. Out of how many, including the cases I never saw?
3. What result would show I am wrong?
4. Does this cue work *in this setting*?
