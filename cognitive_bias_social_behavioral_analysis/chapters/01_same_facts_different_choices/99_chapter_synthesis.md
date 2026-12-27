## Chapter 1 Synthesis: Same Facts, Different Choices

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Two messages or situations"] --> B{"Same whole, window, parts and counts?"}
    B -->|"No"| C["Changed offer: not a clean framing test"]
    B -->|"Yes"| D["Only the wording differs"]

    D --> E["One feature: favorable or unfavorable side"]
    E --> F["Matching thoughts (candidate mechanism)"]
    F --> G["Item rating shifts: attribute framing"]
    H["Direct experience"] -.->|"can weaken"| G

    D --> I["Reference point suggested"]
    J["History, expectation, goal"] --> I
    I --> K["Result coded as gain or loss"]
    K -->|"gain: group leans to sure"| L["Risky choice shifts"]
    K -->|"loss: group leans to gamble"| L
    M["Very small chances, story size, ambiguity"] -.->|"can weaken or flip"| L

    N["Owning an item to use"] -.->|"Inference"| O["Giving it up coded as a loss"]
    K -.->|"loss weighted more: loss aversion, a candidate"| O
    O -.->|"Inference"| P["Owner asks more than non-owner offers"]
    Q["Held for resale or trading experience"] -.->|"Inference: smaller gap"| P

    D --> R["Audit: flip words, predict first"]
    R --> S["Compare randomly assigned groups"]
    S --> T["Shows whether the change had an effect, not why"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A: Framing effect** vs **B: Changed offer** | Facts and final results match, and responses differ by wording | A price, reward, fine, chance or result differs | Calling a real difference in value a "bias" |
| **A: Attribute framing** vs **B: Risky-choice framing** | One feature of one item is rated ("90% on time") | People choose between a sure result and a gamble | Predicting risk-taking when there is no gamble |
| **A: Gain coding** vs **B: Loss coding** | The result is above the reference point | The result is below the reference point | Assuming the words "save" or "lose" settle the reference point for everyone |
| **A: Risk aversion for gains** vs **B: Risk seeking for losses** | The group leans to the sure gain | The group leans to gambling to avoid a sure loss | Treating a group tendency as a rule for each person, or ignoring very small chances |
| **A: Endowment effect** vs **B: Framing effect** | Owners and non-owners value the same item differently | Equivalent descriptions produce different responses | Calling every high asking price framing |
| **A: Endowment effect** vs **B: Loss aversion** | You are naming the observed owner versus non-owner gap | You are proposing one reason for that gap | Treating the gap as proof of the mechanism |
| **A: Item owned for use** vs **B: Exchange good** | Giving it up may feel like a loss | It was held to be traded all along | Expecting the same price gap for both [Inference] |

### Interleaved Practice Set

> [!question] Problem 1: The Snack Label  
> A shop labels one yogurt "90% fat-free." A second branch labels the same yogurt "contains 10% fat." Customers at the first branch rate it healthier. At a third branch, customers taste it before rating, and the gap between the two labels shrinks.
>
> 1. Are the labels equivalent?
> 2. What kind of framing is this?
> 3. What does the tasting result suggest?
> 4. Can you conclude that the labels caused the first gap?

> [!check]- Answer & Why
>
> 1. **Yes.** Both describe the same product and composition: 90% not fat means 10% fat.
> 2. **Attribute framing.** One feature is described from its favorable or unfavorable side, and a rating changes. There is no gamble.
> 3. Direct experience **can weaken** the effect. It does not follow that tasting always removes it.
> 4. **Not from this alone.** Different branches can have different customers. Randomly assign labels to customers to separate the wording from those differences.

> [!question] Problem 2: The Heat Wave Garden  
> A school garden has 300 seedlings at risk. One group reads:
>
> - **A:** 100 seedlings will survive.
> - **B:** 1/3 chance all 300 survive, 2/3 chance none survive.
>
> Write the loss version, compare the expected values, and predict how group choices will differ. One student in the first group picks B. Does that disprove your prediction?

> [!check]- Answer & Why  
> **Loss version:**
>
> - **A:** 200 seedlings will die.
> - **B:** 1/3 chance none die, 2/3 chance all 300 die.
>
> **Expected survivors:** A = 100. B = (1/3 × 300) + (2/3 × 0) = 100. Expected deaths are 200 for each.
>
> **Prediction:** A larger share will choose the sure option under "survive" than under "die."
>
> **One student:** No. The prediction compares group shares. It does not say what every person will do.

> [!question] Problem 3: The Festival Poster  
> Students are randomly chosen to receive a festival poster or not. Owners ask $12 on average to sell it. Non-owners offer $5 on average to buy it. A classmate says, "This proves loss aversion, and a poster dealer would act the same way."
>
> What can you conclude, and what is wrong with the claim?

> [!check]- Answer & Why  
> **What you can report:** an owner versus non-owner price gap, which is the **endowment effect**. Random assignment supports the idea that receiving the poster affected the response, provided the gap is larger than chance would explain.
>
> **Error 1:** The gap does not by itself prove *why*. Loss aversion is a candidate. Asking and offering are also different tasks, so bargaining habits or profit motives may contribute.
>
> **Error 2:** A dealer holds posters as **exchange goods**. The proposed boundary predicts less reluctance to give them up [Inference]. That needs its own test.

> [!question] Problem 4: The Club Fee  
> A club charges $50 before Friday and $60 afterward. Members are randomly assigned one message:
>
> - "Save $10 by paying before Friday."
> - "Pay a $10 penalty if you miss Friday."
>
> Early payment is 31 of 50 for "save" and 35 of 50 for "penalty." A manager says, "Penalty wording works. Also, raise the late fee to $70 in that message."

> [!check]- Answer & Why  
> **Are the original messages equivalent?** Yes. Both mean $50 early and $60 late. They suggest different reference points: $60 as normal for "save," and $50 as normal for "penalty."
>
> **Does the result settle it?** No. The rates are 62% and 70%, a difference of only four people. With 50 per group, a gap this size could easily arise by chance. It also does not show that the wording has *no* effect.
>
> **What about $70?** That is a **changed offer**. If early payment rose, you could not separate the effect of the wording from the effect of the higher fee. Keep the prices fixed and test with a larger sample.

### Novel Transfer Challenge

> [!question] The Game Server Merge  
> Players each hold 600 coins that they earned over several months. Before a server merge, a studio drafts two messages to assign at random.
>
> **Message K**
>
> - Sure: You keep 200 coins.
> - Spin: 1/3 chance you keep all 600, 2/3 chance you keep none.
>
> **Message L**
>
> - Sure: You lose 400 coins.
> - Spin: 1/3 chance you lose nothing, 2/3 chance you lose all 600. Everyone who spins gets a collector badge.
>
> Then a forum poll about Message L shows 80% choosing the spin. A player announces, "The wording manipulated us."
>
> 1. Audit and repair the messages.
> 2. Predict the result of the repaired test.
> 3. Explain why players' history might weaken the difference.
> 4. Judge the forum claim.

> [!check]- Answer & Why  
> **1. Audit.** The sure options match (keep 200 = lose 400), and so do the coin chances. The **badge** appears only in Message L, so the offers are not equivalent. Remove it, or give it to spinners in both versions.
>
> Expected coins kept are 200 for the sure option and (1/3 × 600) = 200 for the spin.
>
> **2. Prediction.** More players will choose the sure option under K ("keep") than under L ("lose"). Write this down before seeing results.
>
> **3. History.** Players earned the coins and may already treat 600 as their reference point. Some could read "keep 200" as a loss of 400, which would shrink the difference between messages [Inference]. Wording is only one influence on the reference point.
>
> **4. Forum claim.** It is unsupported. The poll has no comparison group for Message K, its voters chose themselves, and Message L included the badge. It cannot show that wording caused the 80%.
>
> Also avoid calling this an endowment effect. Players own the coins, but nothing here compares owners with non-owners.
