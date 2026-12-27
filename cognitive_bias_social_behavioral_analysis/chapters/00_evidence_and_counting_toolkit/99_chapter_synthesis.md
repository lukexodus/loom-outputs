## Chapter 0 Synthesis: Evidence and Counting Toolkit

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Observed behavior<br/>What did people do?"] --> B["Count it<br/>Of whom? Split, then divide"]
    B --> C["Compare fairly<br/>Compared with what?"]
    D["Confound"] -->|"mixes with the change"| C
    E["Random assignment"] -->|"stops traits steering who gets what"| C
    C --> F["Gap between groups"]
    G["Chance variation"] -->|"can produce or distort"| F
    H["Larger independent sample"] -->|"reduces swings from"| G
    F --> I["Replication<br/>Does it happen again?"]
    I -->|"if it repeats"| J["More confidence about what changed behavior,<br/>in the settings tested"]
    J --> K["Why? Candidate mechanism<br/>versus rival explanation"]
    K --> L["Find a clue they predict differently"]
    L -->|"run a new fair test"| C
    M["Chance-based offer<br/>Probability and expected value"] -->|"describes what people face"| A
    G -->|"one try can differ from the average"| M
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **Observed behavior** vs. **candidate mechanism** | Reporting what was seen or heard | Proposing why it happened | Writing the guess as if you saw it |
| **Rival explanation** vs. **confound** | A different process could produce the same action | Another difference between conditions could move the result | Ruling out one and assuming you ruled out both |
| **Random assignment** vs. **chance variation** | Deciding fairly who gets which version | Asking whether luck could produce the gap | Thinking a coin flip removes all luck |
| **Percentage points** vs. **percent change** | Subtracting one percentage from another | Comparing the gap with the starting value | Calling a rise from 10% to 15% "up 5%" |
| **"Of A, share that is B"** vs. **"Of B, share that is A"** | Your starting group is A | Your starting group is B | Reading a fraction backward |
| **Probability** vs. **expected value** | Asking how often a result happens | Asking the average payout per try | Expecting the average on the next try |
| **Larger sample** vs. **replication** | Reducing chance swings within a study | Checking whether a result returns in a fresh run | Treating one big study as settled |
| **What changed behavior** vs. **why it changed** | A fair test compares versions | Competing mechanisms need separate clues | Letting a successful change "prove" your story |

### Interleaved Practice Set

> [!question] 1. The "Only 3 left!" sign  
> A shop had no sign in week 1, and 20 of 200 visitors bought a bag. In week 2, which included payday, it added "Only 3 left!" and 30 of 200 visitors bought one.
>
> Describe the change in three ways. Then say whether the sign caused it.

> [!check]- Answer & Why
>
> - Purchases rose from 10% to 15%, which is **5 percentage points**.
> - That is a **50% increase**, because 5 is half of 10.
> - It is **10 extra buyers** per 200 visitors.
>
> You can't credit the sign yet. Payday changed along with it, and luck could also contribute to the gap.
>
> A fairer test shows the sign to some visitors and not others during the same period, decided by random assignment. Even if the sign works, you still don't know why. People might fear missing out, or they might infer that the bag is popular.

> [!question] 2. The lucky spin  
> Customers choose a sure $3 coupon or a spin. Out of every 10 spins in the long run, 1 pays $20 and 9 pay nothing. Your friend spins, wins $20, and says, "Spinning is the better deal. Anyone who takes the coupon is just too cautious."
>
> What is wrong with each sentence?

> [!check]- Answer & Why  
> **The deal:** The expected value of a spin is $20 ÷ 10 = **$2 per spin**, which is less than the sure $3. One win does not change the average over all spins.
>
> **The explanation:** "Too cautious" is only a candidate mechanism. A person might need money for certain, distrust the wheel, or have worked out the average.
>
> A higher average also would not settle what every person should choose, since the two offers have very different possible results.

> [!question] 3. The notification warning  
> A savings app has 1,000 users. Of these, 500 turned notifications off and 500 left them on. In total, 50 users quit, and 40 of the quitters had notifications off.
>
> A manager says, "80% of people with notifications off quit!" Fix the claim. Does turning notifications off cause quitting?

> [!check]- Answer & Why
>
| Notifications | Quit | Stayed | Total | Share who quit |
| --- | --- | --- | --- | --- |
| Off | 40 | 460 | 500 | 8% |
| On | 10 | 490 | 500 | 2% |
>
> The 80% means "of those who quit, 80% had notifications off" (40 of 50). Of those with notifications off, only **8%** quit (40 of 500).
>
> Quitting is more common in the off group, by 6 percentage points. But users chose their own setting. Losing interest could lead someone both to turn notifications off and to quit. To test the effect, randomly assign the default setting and compare quitting.

> [!question] 4. The exciting first result  
> A study tests the message "Most neighbors pay on time." All three runs use random assignment.
>
| Run | With message | Without message |
| --- | --- | --- |
| First | 12 of 20 paid | 8 of 20 paid |
| Repeat A | 260 of 500 paid | 250 of 500 paid |
| Repeat B | 255 of 500 paid | 250 of 500 paid |
>
> What should you conclude?

> [!check]- Answer & Why  
> The gaps are **20, 2 and 1 percentage points**.
>
> The first gap is only 4 people, and each person is worth 5 points, so luck could easily matter a lot. The larger repeats suggest that any effect in these settings is probably much smaller than the first run showed.
>
> This does not prove the effect is zero, or tell you what would happen in a different setting. It also does not show whether people respond to social pressure, a reminder to pay, or something else.

### Novel Transfer Challenge

> [!question] The pool float draw  
> A community pool wants more borrowed floats returned. Each return now earns a draw ticket. In the long run, out of every 100 tickets, 1 wins $50, 9 win $5 and 90 win nothing.
>
> - On a Tuesday without the draw, 12 of 20 borrowers returned floats.
> - On a Saturday with the draw, 48 of 60 did.
>
> The manager says, "Returns rose 33%. People overrate small chances, so the draw works. Use it at every pool."
>
> 1. Check the number.
> 2. Find the expected value of a ticket.
> 3. Judge the causal claim and the explanation.
> 4. Design a better test.

> [!check]- Answer & Why  
> **1. The number:** Returns went from 60% to 80%. That is 20 percentage points, or about 33%, so the arithmetic is right. At the Tuesday rate, 36 of 60 would return, compared with the 48 observed.
>
> **2. Expected value:** (1 × $50 + 9 × $5) ÷ 100 = **$0.95 per ticket**.
>
> **3. The claim:** The day changed along with the offer. Saturday may bring different people or more staff. The Tuesday group is also small, with each person worth 5 points.
>
> The explanation is untested too. Staff might remind people when handing out tickets, or borrowers might simply enjoy a draw.
>
> **4. A better test:** On the same days, randomly give each borrower one of three offers:
>
> - no reward
> - the draw
> - a sure $0.95 credit
>
> Explain each offer at borrowing time in the same way. The first comparison tests whether the draw changes returns. The draw versus the sure credit compares two rewards with the same average cost.
>
> If the draw does better, overrating small chances remains a candidate, but enjoying suspense is a rival. You could then test whether showing "90 of 100 tickets win nothing" shrinks the draw's advantage. A shrinking advantage would be a clue about misjudged odds, not proof.
>
> Also watch for unintended effects, such as people returning other borrowers' floats to collect tickets. Repeat the test at another pool before assuming it works everywhere.

**Chapter habit:** *What did they do? Of how many? Compared with what? Could it be luck? Has it repeated? Why might it happen, and what else could explain it?*
