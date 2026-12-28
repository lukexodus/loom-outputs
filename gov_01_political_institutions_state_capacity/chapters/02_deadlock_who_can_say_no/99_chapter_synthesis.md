## Chapter 2 Synthesis: Deadlock: Who Can Say No?

**[Unverified] This label covers the whole sheet.** I built it from your unit anchors, added my own links between them and invented all the scenarios. I did not check it against outside sources.

**Check these four ideas before you start.** Say each in your own words. If one is hard, revisit it first, because the later ideas depend on it.

1. **Veto player:** someone whose "yes" is required.
2. **Default:** what happens if a required "yes" is missing.
3. **Range:** the outcomes a player likes at least as much as the default.
4. **Win set:** where all the required players' ranges overlap.

### Cross-Unit Mental Model Map

[Inference] The chapter can be read as one chain: find who can refuse, compare each offer with the default, then see what can pass.

```mermaid
flowchart TD
    R["Rules, laws, interpretations"] --> V["Veto players: who must say yes?"]
    C["Seats and coalitions"] --> V
    L["Levels of government that must agree"] --> V
    V --> O["Overlap of ranges (win set)"]
    W["What each player wants"] --> O
    D["Default if there is no agreement"] --> O
    O -->|"Contains other options"| A["Agenda setter picks the offer closest to its wish"]
    A --> P["Change passes"]
    O -->|"Only the default"| K["Deadlock: default applies"]
    K --> S["Possible costs, such as lost services"]
    S --> B["Whoever can bear them longer gains bargaining strength"]
    B -.->|"May shift positions"| W
    L --> J["High threshold + old arrangement survives"]
    J --> T["Risk of joint-decision trap"]
    K --> T
    L --> G["Shared responsibility allows blame shifting"]
```

**Read it aloud:** "These people must agree. Each compares the offer with no deal. If their ranges share a better option, it can pass. If not, the default applies."

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode | Quick test |
| --- | --- | --- | --- | --- |
| **A: Institutional** vs **B: partisan** veto player | A rule gives a body or office a required consent | A party's votes are needed to reach the threshold | Reading only the constitution | Does the power come from the rule or from the vote count? |
| **A: Veto player** vs **B: loud actor** | Its "no" stops this change | It can pressure but cannot stop it | Treating noise as power | Flip it to "no" and recount |
| **A: Status quo** vs **B: default** | You mean what exists now | You mean what follows failed talks | Assuming failure keeps things as they are | Does anything expire? |
| **A: One range** vs **B: win set** | You ask what one player accepts | You ask what can pass | One player's "acceptable" read as "passes" | Is it inside **every** range? |
| **A: Agenda setter** vs **B: other veto player** | It writes the offer | It accepts or rejects the offer | Assuming the result is the midpoint | Who chose the number being voted on? |
| **A: Ordinary deadlock** vs **B: joint-decision trap** | No current offer gets every required yes | A poor joint policy stays stuck under a high threshold, and the old arrangement survives | Calling every delay a trap | Does the blockage recur, and is the joint rule hard to change? |

### Interleaved Practice Set

For number problems, assume one number line. Each player prefers outcomes closer to its wish, accepts ties and knows the others' wishes.

> [!question] Problem 1: The clinic fund  
> A finance minister writes the funding offer and wants **50**. Her party has 45 of 100 seats. Party X has 10 seats and wants **80**. Party Y has 4 seats and also supports the bill. The other 41 oppose it. Passing needs 51. A large newspaper campaigns against it.
>
> (a) Who among X, Y and the newspaper is a veto player?  
> (b) What does the minister offer if failure means **0** funding?  
> (c) What if failure means funding continues at **100**?

> [!check]- Answer & Why  
> **(a)** Only **X**. Without X there are 49 votes, so the bill fails. Without Y there are still 55. The newspaper has no required consent or votes.
>
> **(b) Default 0:** the minister accepts 0 to 100, and X accepts 0 to 160. The overlap is 0 to 100, so she offers **50**.
>
> **(c) Default 100:** the minister accepts 0 to 100, and X accepts 60 to 100. The overlap is 60 to 100, so she offers **60**.
>
> The wishes and players stayed the same. Changing the default changed the result.

> [!question] Problem 2: One more signature  
> The current fee is **20**, and it stays if talks fail. A wants **40** and B wants **70**. Both must agree.
>
> (a) What can pass?  
> (b) A third veto player, C, wants **50**. What changes?  
> (c) Instead of C, the new player is D, who wants **10**. What changes?

> [!check]- Answer & Why  
> **(a)** A accepts 20 to 60, and B accepts 20 to 120. The win set is **20 to 60**.
>
> **(b)** C accepts 20 to 80. The win set stays **20 to 60**. Adding a veto player need not shrink it.
>
> **(c)** D accepts 0 to 20. Only **20** remains, so there is deadlock. The status quo sits between D's wish and the others' wishes.
>
> Nothing here tells us whether a fee of 20 is good policy.

> [!question] Problem 3: The road formula  
> Changing a road-funding formula needs the national parliament and at least 6 of 9 regions. The old formula continues otherwise. Parliament supports a new one. Five regions gain and four lose. Each level says the other is responsible for the bad roads.
>
> (a) Does the change pass?  
> (b) Does one losing region have a veto by itself?  
> (c) What could unlock it, and what would you check before calling this a trap?

> [!check]- Answer & Why  
> **(a)** No. There are only 5 regional yes votes, assuming gainers vote yes and losers vote no.
>
> **(b)** No. A single "no" would not block if the other 8 agreed. Here the four refusals **together** leave the proposal short.
>
> **(c)** Compensation or a changed term could bring one loser to yes, provided the others still support the package. To call it a trap, check that the old policy is poor, the blockage recurs and the joint rule is hard to change.
>
> The mutual accusations are possible blame shifting. They make responsibility harder to judge but do not show who is right.

> [!question] Problem 4: Friday's lapse  
> A president and a legislature must both approve a budget. Without it, agencies have no legal permission to spend. Rural clinics would close at once, hurting the legislative majority's voters. The president's supporters would feel little for weeks. An agency head says, "We'll just use our reserve account."
>
> (a) Who probably has more bargaining strength?  
> (b) What is wrong with the agency head's claim?  
> (c) Name one change that would alter your answer to (a).

> [!check]- Answer & Why  
> **(a)** [Inference] The **president**, because refusal appears cheaper for him.
>
> **(b)** Having money is not the same as having legal permission to spend it. The claim fails unless a law allows that use of the reserve.
>
> **(c)** An example: the lapse also closes a service the president's supporters need immediately. Another: a law continues old funding automatically, which changes the default and removes the immediate closure.

### Novel Transfer Challenge

> [!question] The fishing quota  
> North, East and South regions share a fishery. Changing any rule about it needs **all three**. The catch limit is **100** and renews automatically. North wants **60**, East **80** and South **110**. Scientists report that the fish stock is falling at 100. Talks have failed for five years, and leaders blame one another.
>
> A reformer proposes a **sunset rule**: the limit expires each year, and without agreement no fishing is legal (**0**).
>
> 1. Why is the quota stuck now?
> 2. Under a sunset rule, what would a chair who wants **60** offer? What about a chair who wants **110**?
> 3. Would the sunset rule itself be adopted?
> 4. Suggest another route and one risk.

> [!check]- Answer & Why  
> **1. Current ranges:** North accepts 20 to 100, East 60 to 100 and South 100 to 120. Only **100** is shared. South's wish and North's wish lie on opposite sides of the status quo.
>
> This fits a joint-decision trap: agreement is joint, the threshold is unanimity, a poor policy survives and the failure recurs.
>
> **2. With default 0:** North accepts 0 to 120, East 0 to 160 and South 0 to 220. The overlap is 0 to 120.
>
> - The chair wanting 60 offers **60**.
> - The chair wanting 110 offers **110**, which is higher than today's limit.
>
> A sunset creates room for change but does not decide its direction.
>
> **3. Adoption:** if everyone foresees these offers, **no** in both cases.
>
> - With the first chair, South rejects a move that leads to 60, since 100 is closer to its wish.
> - With the second, North rejects a move that leads to 110, for the same reason.
>
> The rule that keeps the quota stuck is itself protected by the veto.
>
> **4. Another route:** offer South compensation to accept **80**. It must make up for South moving farther from 110, and whoever pays must still prefer the whole deal. The risk is that South may hold out for more, or the payment may not be delivered.
>
> **What would change the answer:** a different threshold, default, chair or player wish. Recalculate rather than reuse the old result.

**Final checkpoint:** without looking, explain to someone why "more veto players" and "a different default" are separate changes. Then invent one example of each.
