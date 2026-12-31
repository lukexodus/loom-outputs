## Chapter 7 Synthesis: Coalitions and the Failed Reorganization

A change has to pass two tests: **can it be approved, and will the needed work actually happen?** Passing one does not mean passing the other.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Proposed change"] --> T["Trace the work: what must be done differently, and by whom"]
    P --> C["Read the decision rule, default and required signers"]
    T --> L["Score each needed person: gains, losses, fallback"]
    C --> W["List winning and blocking coalitions"]
    W --> V["Find pivotal members"]
    R["Rival-coalition offers"] --> V
    V --> S["Sequence talks and design side payments"]
    L --> S
    S --> A{"Approved?"}
    A -- "No" --> D["The default stays"]
    A -- "Yes" --> F{"Does a needed person's fallback beat complying?"}
    L --> F
    F -- "No" --> I["Work is likely to change: check the goal is met"]
    F -- "Yes" --> O["Voice: openly try to change it"]
    F -- "Yes" --> X["Exit: leave"]
    F -- "Yes" --> Q["Quiet noncompliance: the old way survives"]
    O -- "Real loss repaired" --> I
    O -- "Ignored" --> X
    O -- "Ignored" --> Q
    X --> Z["Step stalls if no replacement exists"]
    Q --> Z["Step stalls if nobody can check or bypass"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when you ask... | Use the second when you ask... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Winning vs blocking coalition** | Who can pass this together? | Who can stop it by withholding support? | You count your supporters but miss who can stop you |
| **Pivotal vs largest member** | Does this coalition stop winning without them? | Who has the most votes or people? | You court size and neglect the member who decides the result |
| **Approval vs implementation** | Does the rule let this pass? | Will the needed people do the work? | You celebrate a vote while the old routine continues |
| **Voice vs quiet noncompliance** | Are they openly trying to change it? | Are they staying silent and not really doing it? | You punish the objector and miss the hidden stall |
| **Exit option vs rival-coalition offer** | Where else can they go if they leave? | Which other winning group wants them to switch? | You answer the wrong alternative |
| **Side payment vs better explanation** | What real loss must be offset, and who pays? | What fact or step do they misunderstand? | You send a memo to someone losing time or money |
| **Success measure vs goal** | What are we counting? | What result did we want? | The number looks good while nothing improves |

### Interleaved Practice Set

> [!question] 1. The One-Vote Department  
> A clinic committee has Nursing (4 votes), Physicians (3), Admin (2) and IT (1). Central scheduling needs 6 votes and the finance director's signature. If it fails, nothing changes. Each group votes as a block. Physicians, Admin and IT have said yes. Nursing, which does most of the booking, is silent.
>
> 1. Can the proposal pass?
> 2. Nursing offers IT help with its backlog if IT votes no. Why does this matter?
> 3. If it passes, is the job done?

> [!check]- Answer & Why
>
> 1. **On votes, yes:** 3 + 2 + 1 = 6. It still needs the finance signature, which has not been reported.
> 2. **IT is pivotal in this coalition.** Without IT, the yes side has only 5. One vote can matter as much as a larger block. Admin has another route, though: Nursing + Admin = 6, so IT is not needed in *every* winning coalition.
> 3. **No.** Nursing does the booking. Ask what Nursing loses, whether old booking methods remain available, and who would notice. Its silence is neither a yes nor proof that it will resist.

> [!question] 2. The Busy New Database  
> Sales representatives must record client contacts so a central team can take over some accounts. One strong representative, who has a job offer elsewhere, objects openly. The others say nothing. Six weeks later, the number of entries is high. The manager says, "Only one person has a problem."
>
> What is wrong with this conclusion, and what would you check?

> [!check]- Answer & Why
>
> - **The objector is using voice.** A believable job offer can make that voice stronger and exit more attractive.
> - **The others' silence is unclear.** It could mean acceptance, waiting, fear of speaking or quiet noncompliance.
> - **Entry counts are a weak check.** Representatives may record routine calls and keep key client knowledge to themselves.
> - **Better test:** ask the central team to handle a sample account using only the record. Success would be evidence against the noncompliance explanation.
> - **Find the loss:** if representatives lose commission or control of client relationships, more training will not offset it. A commission guarantee might help, but only if someone has authority to fund it and its end date is clear.

> [!question] 3. Four Department Heads  
> A principal wants a shared marking day. Three of four department heads must say yes, or nothing changes. Arts is eager, but others rarely follow Arts. Science is undecided because the day would cut lab preparation time; Mathematics and English often follow Science. The principal plans to announce the idea to everyone on Monday.
>
> What would you do instead?

> [!check]- Answer & Why
>
> - **Plan backward:** three yeses are needed, so Arts alone leaves a gap of two.
> - **Speak with Science first,** provided its yes seems attainable. It may help bring Mathematics or English.
> - **Address the real loss:** explore protected preparation time. Confirm who can grant it and who covers the displaced work.
> - **Report honestly:** "Science is considering it" is not "Science supports it."
> - **Expect counter-sequencing:** an opponent may reach Mathematics or English first.
> - **Check the second test:** teachers must still attend and mark, even if their heads approve.

> [!question] 4. The Suddenly Unneeded Partner  
> A council has Blue (4 seats), Red (4) and Green (1). Passing needs 5 votes. Each party votes as a block. Blue and Red are both courting Green, but Green has publicly promised never to side with Red.
>
> 1. How does the promise affect Green's position?
> 2. Blue and Red then agree on a plan to merge two permit offices, passing it 8 to 1. Does that large margin mean it will work?

> [!check]- Answer & Why
>
> 1. By seat count alone, **any two parties can win**, so Green's one seat gives it the same pivotal possibilities as either larger party. The promise makes switching to Red costly. Red's offer becomes less credible as an alternative, which weakens Green's leverage with Blue.
> 2. **Green loses its pivotal position on this plan** because Blue + Red can pass it without Green. The 8 to 1 vote says nothing certain about implementation. Permit staff may lose duties, standing or time, and quietly keep the two old processes running.

### Novel Transfer Challenge

> [!question] The Fishing Cooperative's Single Sales Desk  
> A cooperative has 30 members: 16 small-boat owners, 8 large-boat owners and 6 fish sorters. A new rule would require all catch to be sold through one desk. It needs 20 yes votes; otherwise members keep selling independently. No other approval is required.
>
> - Small-boat owners and sorters firmly support it, and each group votes together.
> - Large-boat owners supply 60% of the fish.
> - A private buyer offers them cash on the dock. The desk would pay two weeks later.
> - Some landing places are rarely checked.
> - The chair will measure success by total kilos sold through the desk.
>
> Can it pass? Where is it likely to fail? Whom would you call first, what might you offer, and how would you measure success?

> [!check]- Answer & Why  
> **Approval:** it can pass with 16 + 6 = **22 votes**, without large-boat owners. Small-boat owners are essential: the other two groups have only 14 votes.
>
> **Implementation:** the desk still depends on large-boat owners for much of its fish.
>
> **Forecast:** at the selling step, large-boat owners will quietly not comply because immediate cash beats delayed payment. Chance: 7 in 10. First sign: sales through the desk fall relative to fishing trips. The 7 is a judgment for planning, not a calculated probability. They might instead object openly or leave the cooperative.
>
> **First call:** a large-boat owner whom other owners trust and who might realistically agree. Do this before the vote, while the terms can still change. Their votes are unnecessary for approval, but their fish is necessary for the plan.
>
> **Possible offer:** faster payment or a partial advance on delivery. Before promising it, check authority, funding and duration. The cooperative may bear borrowing costs, which could upset small-boat owners, so test that their support remains.
>
> **Better measure:** the **share of each boat's catch** sold through the desk, checked against landing records, including at the quieter sites. Total kilos could rise in a good season while side sales also rise. Track payment time and member income too, if better income is the goal.
>
> **What would show the forecast is wrong?** Large-boat owners keep delivering nearly all their catch despite the private offer, and independent landing checks confirm it.

**Carry this forward:** *Who can pass it? Who must carry it out? What happens to them if they do, and what can they do instead?*
