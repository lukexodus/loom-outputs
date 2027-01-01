## Chapter 0 Synthesis: Toolkit: Money, Numbers, Networks, Loops, and Cause

### Cross-Unit Mental Model Map

Solid arrows show possible causal routes. Dotted arrows show questions you use to check them.

```mermaid
flowchart TD
    F["Funder pays"] --> I["Incentive: what gets rewarded"]
    R["Platform ranking rule"] --> I
    I --> O["Outlet chooses what to make"]
    O --> M["Message: issue reasons or side cues"]
    M --> P["Platform carries it"]
    R --> P
    P --> N["Network links and hubs"]
    N --> V["Views: message is received"]
    V -->|"shares and recommendations"| L["Reinforcing loop"]
    L -->|"more views"| V
    V -->|"fewer people left unseen"| B["Balancing effect"]
    B -->|"slows new views"| V
    V --> S["Stock left behind: total seen, followers gained"]
    V -->|"may or may not change"| E["Belief, loyalty or action"]

    Q1["Out of how many, of what?"] -.-> V
    Q2["Compared with what? What else could explain it?"] -.-> E
    Q3["Who made, carried, paid and received?"] -.-> M
```

**The chapter in one line:** money and rules shape what gets made, networks and loops shape how far it travels, and only a fair comparison can show whether it changed anyone.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Made** vs **carried** | Asking who wrote or produced it | Asking where it traveled | Treating the platform or resharer as the author |
| **Incentive** vs **proof of intent** | Explaining which choices pay better | You have direct evidence of what someone meant to do | Saying "they profit, so they planned it" |
| **Count** vs **share** | Asking how many | Asking how large a part of a whole | Calling a big number a big fraction |
| **Percentage points** vs **percent change** | Giving the gap between two percents | Comparing that gap with the starting value | Calling 2% to 3% a "1% increase" |
| **Big account** vs **wide reach** | Counting direct outgoing links | Following all routes forward | Ignoring a small account linked to a hub |
| **Reinforcing** vs **balancing loop** | Change feeds more of the same change | Change produces resistance to itself | Expecting growth to continue forever |
| **Flow** vs **stock** | Measuring new views per day | Measuring the total piled up at a moment | Thinking that stopping the flow empties the stock |
| **Reach** vs **persuasion** | Asking who received it | Asking what changed because they received it | Treating views as converts |
| **Base rate** vs **random assignment** | Asking how common something already is | Testing what a message causes | Comparing self-chosen groups as if they started alike |
| **State** vs **government** vs **party** | *State:* the lasting political system | *Government:* who runs it now. *Party:* an organized group seeking office | Treating criticism of a government as an attack on the state |
| **Issue** vs **stance** vs **identity** | *Issue:* the question | *Stance:* an answer. *Identity:* the side you feel part of | Assuming one shared answer makes someone a member |

### Interleaved Practice Set

All names and figures below are invented.

> [!question] 1. The viral ferry video  
> *Harbor Ledger* produces a video about a ferry fee. It appears on the app Loopline, and Mina reshares it. A post says: "40,000 views! The whole town of 200,000 has turned against the fee."
>
> Who made it and who carried it? What does 40,000 tell you, and what does it not?

> [!check]- Answer & Why
>
> - **Made:** *Harbor Ledger*. **Carried:** Loopline, with Mina passing it on. Resharing is not making.
> - **The number:** if every view were a different town resident, that would be 40,000 ÷ 200,000 = **20%** at most. Repeat views and outsiders would lower the share of residents reached.
> - **Opinion:** views do not show that anyone turned against the fee. You would need evidence of opinions and a fair comparison.
> - **Funding:** no payment information was given, so it is unknown.

> [!question] 2. The comment reward  
> Loopline starts ranking posts with many comments higher. An ad-funded outlet had 8 angry posts out of 200 in the month before. In the month after, it had 30 out of 300.
>
> Calculate the change. What explanation is plausible, what is unproven, and would reversing the rule undo everything?

> [!check]- Answer & Why
>
> - **Before:** 8 ÷ 200 = 4%. **After:** 30 ÷ 300 = 10%.
> - **Change:** **6 percentage points**, or a **150% increase** in the share (6 ÷ 4).
> - **Plausible:** if angry posts draw more comments, the new rule makes them pay better through more views and ad revenue.
> - **Unproven:** that the rule caused the whole shift. A heated news event could also explain it. Compare similar outlets or periods not affected by the rule.
> - **Reversal:** it may change future choices, but followers already gained and posts already seen do not vanish at once.

> [!question] 3. Small account, loud cluster  
> Jo's only outgoing link goes to Rami. Rami links to five other people. Kai links to four friends, who link only to Kai and one another. None of these groups overlap.
>
> Kai posts: "Real Dock Party people oppose the ferry fee." Who has more potential reach, Jo or Kai? What kind of appeal is the post?

> [!check]- Answer & Why
>
> - **Jo:** can reach Rami plus five others, for **6**.
> - **Kai:** can reach **4**. The friends may reshare constantly, but no route leaves the group.
> - Kai has more first-step links (4 against 1), while Jo has more total reach.
> - These are ceilings. If Rami does not share, Jo's message stops at 1.
> - **The appeal:** it is a side cue. It says what "my side" thinks and gives no reason about the fee. Someone can agree about the fee without joining the party.

> [!question] 4. Followers and fee support  
> In a survey, 60% of an outlet's followers support the ferry fee, compared with 30% of non-followers. The ferry company funds the outlet. Someone concludes: "The outlet persuaded its followers."
>
> What is wrong with this conclusion, and how could you test it?

> [!check]- Answer & Why
>
> - The 30-point gap shows an association. People who already supported the fee may have chosen to follow the outlet.
> - A **confounder**, such as working for the ferry company, could affect both following and support.
> - The funding is a reason to examine incentives. It does not prove persuasion or a plot.
> - **Test:** randomly assign willing participants to see the outlet's material or unrelated material, then compare their support afterward.
> - With small groups, a small gap could be luck. For example, 26 of 50 against 24 of 50 is only two people's difference.

### Novel Transfer Challenge

> [!question] The bridge voice note  
> A voice note in a river town says: "The bridge will close next week." Its origin and any payment for it are unknown. A private ferry operator would earn more if people believed it.
>
> - The app records 3,000 forwards. The town has 5,000 residents.
> - Weekly ferry trips rose from 200 to 260.
> - Road work also began near the bridge that week.
> - In a survey, 90 of 300 residents who received the note used the ferry that week (30%). Among 100 who did not receive it, 20 used it (20%).
> - The town government then posted a denial.
>
> A neighbor says: "The ferry company made this up, it fooled 60% of the town, and the denial has fixed it."
>
> Test all three claims.

> [!check]- Answer & Why  
> **"The ferry company made this up."** Unproven. A possible benefit gives a reason to investigate, but does not identify the author or a payer.
>
> **"It fooled 60% of the town."** Unsupported.
>
> - 3,000 forwards are not 3,000 different people. One person can forward many times.
> - Receiving a note is not believing it.
> - Ferry trips rose by 60, a **30% increase**. Trips are also not the same as people.
> - Ferry use was **10 points** higher among recipients, which is **50% higher** relative to 20%.
> - The note was not randomly assigned. Frequent commuters might be more likely both to receive it and to use the ferry.
> - Road work could explain some or all of the rise in trips.
>
> **"The denial has fixed it."** Not shown. The denial may not reach the same people, and those it reaches may not believe it. Check who saw it, what they now believe and how they travel.
>
> **What would help:** trace the earliest available copy, look for payment records, survey beliefs directly, and compare similar commuters who did and did not receive the note. To test the denial, you could randomly vary who gets an extra copy first, while making the accurate information available to everyone without delay.
