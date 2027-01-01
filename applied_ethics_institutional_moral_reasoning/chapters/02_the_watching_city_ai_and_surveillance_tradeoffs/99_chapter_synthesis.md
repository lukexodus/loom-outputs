## Chapter 2 Synthesis: The Watching City: AI and Surveillance Trade-offs

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["System installed for a stated purpose"] --> R["Lasting record"]
    R --> U["Unknown or new viewers"]
    U --> AN["People anticipate being watched"]
    AN --> CB["Behaviour changes"]
    CB --> DET["Deterrence: harmful act held back"]
    CB --> CH["Chilling effect: acceptable act held back"]

    R --> PX["Proxy measure stands in for the real concern"]
    PX --> TH["Threshold turns scores into flags"]
    BR["Base rate"] --> MIX["False alarms and missed cases"]
    TH --> MIX
    DF["Default setting when nobody acts"] --> ACT["Action taken on a flag"]
    MIX --> ACT
    ACT --> BUR["Burden on particular groups"]
    BUR -.->|"if flags create more records"| PX

    R --> FC["Function creep: cheaper new uses"]
    HI["New holder or incentive"] --> FC
    FC --> DEP["Dependence and harder reversal"]
    PA["Power asymmetry"] --> DEP

    DET --> J["Judgement: who gains, who pays, is it acceptable?"]
    CH --> J
    BUR --> J
    DEP --> J
    V["Autonomy, appropriate flow, meaningful consent"] --> J
```

### Side-by-Side Discrimination Table

| A vs B | Use A when asking | Use B when asking | Failure mode if confused |
| --- | --- | --- | --- |
| **Deterrence** vs **chilling effect** | Is harmful conduct being held back? | Is acceptable conduct being held back? | Counting the prevented theft but not the avoided clinic visit |
| **Appropriate flow** vs **meaningful consent** | Do this recipient, content and terms fit the original setting? | Was agreement informed, free and specific? | Treating a click as making every later flow fitting |
| **Flagged if innocent** vs **innocent if flagged** | Of all innocent people, what share get flagged? | Of all flagged people, what share are innocent? | Reading a 1% false alarm rate as "only 1% of flags are wrong" |
| **False alarm** vs **missed case** | Who was singled out wrongly? | Who should have been caught but was not? | Reporting only the error that is easy to see |
| **City-wide total** vs **group-by-group count** | How large is the burden overall? | Who carries it? | A low average hides a heavy load on one group |
| **Proxy** vs **threshold** | What is being measured, and does it match the concern? | How high must the score be before something happens? | Moving the cut-off to repair a measure that tracks the wrong thing |
| **Threshold** vs **default** | What triggers a flag or action? | What happens if nobody actively chooses? | Calling an outcome a human decision when inaction produced it |
| **Function creep** vs **irreversibility** | Is use moving beyond the justifying purpose? | What stays done even if we stop? | Assuming that switching a system off recalls data already shared |
| **Factual dispute** vs **value dispute** | What happens, to whom, how often? | Which burdens are acceptable, and why? | Expecting more data alone to end a disagreement about priorities |

### Interleaved Practice Set

> [!question] Problem 1: The most accurate gate  
> A station's face-matching gate checks 10,000 riders a day. Of these, 100 are on a wanted list. A flag locks the gate until a guard clears the rider.
>
| Setting | Wanted riders caught | Unlisted riders flagged |
| --- | --- | --- |
| A | 90% | 2% |
| B | 70% | 1% |
>
> The director says, "Pick whichever is more accurate. That keeps values out of it." For each setting, find the share of flags that are wrong and the overall accuracy. Is the director right?

> [!check]- Answer & Why
>
| Setting | Caught | Missed | False alarms | Share of flags wrong | Overall accuracy |
| --- | --- | --- | --- | --- | --- |
| A | 90 | 10 | 198 | 198 ÷ 288 ≈ 69% | 97.9% |
| B | 70 | 30 | 99 | 99 ÷ 169 ≈ 59% | 98.7% |
>
> B scores higher on accuracy, but the director is not keeping values out. A gate that flags **nobody** would be 99% accurate, higher than both, while catching no one. Accuracy counts each error equally, and here most riders are unlisted, so false alarms dominate the total.
>
> Moving from A to B spares 99 riders a day a wrongful lock and misses 20 more wanted riders. Whether that trade is acceptable depends on what the wanted riders are wanted for, how long a lock lasts, how publicly it happens, and whether some groups are flagged more often. Repeated wrongful locks could also lead people to avoid the station.

> [!question] Problem 2: The diligent scholar  
> A university installs ID readers at the library to count occupancy for fire safety. Students clicked "agree" to campus data terms at enrolment. Months later, the scholarship office asks for named entry logs and plans to warn any scholar who visits fewer than four times a month. An official says, "Nothing new is being collected, and they already agreed."
>
> What is wrong with this reasoning?

> [!check]- Answer & Why
>
> - **Function creep:** the logs move from fire safety to judging scholars. Reusing existing data is cheap, which is one reason this happens.
> - **Flow:** the recipient, content and terms have changed. A headcount is not a named record used against a student.
> - **Consent:** a broad click at enrolment is not specific. It may be neither informed nor freely given if enrolment required it.
> - **Proxy:** library entries are not diligence. The rule can penalise a student who studies at home or works long hours, and reward one who swipes in and leaves.
> - **Power asymmetry:** the office holds the funding, so a scholar may be unable to refuse or contest.
>
> "Nothing new is collected" answers a question about collection, not about use. A defensible response is to refuse the named transfer, keep only the counts fire safety needs, and require any new use to be justified and agreed separately, with no penalty for refusing.

> [!question] Problem 3: Three percent  
> A street system flags "suspicious lingering", using past police reports to decide which behaviour and places score high. If the operator does not respond within two minutes, a patrol is sent automatically. The city reports that only 3% of innocent passers-by are flagged.
>
| Group | Innocent passers-by | Flagged if innocent |
| --- | --- | --- |
| Day shoppers | 9,000 | 1% |
| Night-shift workers | 1,000 | 21% |
>
> Is the 3% correct? What does it hide, and which settings decide who pays?

> [!check]- Answer & Why  
> The total is correct: 90 + 210 = 300 wrong flags among 10,000 innocent people, or 3%.
>
> It hides that night-shift workers are 10% of innocent passers-by but receive 210 of 300 wrong flags (**70%**). Their false alarm rate is 21 times that of day shoppers.
>
> - **Proxy:** police reports record where and what police noticed or were told, which may differ from where harm occurs.
> - **Possible feedback:** more patrols can produce more records in the same places, which raises later scores.
> - **Default:** inaction sends a patrol, so the designer has largely chosen the outcome for busy operators.
> - **Harsher action:** a patrol stop burdens a person more than a logged note, which strengthens the case for limiting false alarms.
>
> These figures do not show what share of flags is wrong in each group. That needs the number of real cases and the rate at which each group's real cases are caught. Reasonable changes include requiring a person to confirm before dispatch, testing a better measure and publishing errors by group.

> [!question] Problem 4: No complaints  
> After cameras went up in a market, reported thefts fell from 40 to 28 a month. Visits to a free legal-aid desk facing one camera fell from 200 to 140. The council says, "Cameras work and nobody has complained. Sign the ten-year contract and remove the night guard."
>
> What is established, what is missing, and what should be decided?

> [!check]- Answer & Why  
> Both figures fell by 30%. Neither fall alone shows the cameras caused it. Comparison with a similar market, and a check for other changes, would help.
>
> Deterrence and chill are both plausible, and the same watching can produce both. The absent desk visitors may never complain, so silence is weak evidence. Ask them in a way that does not require being recorded or identified.
>
> The contract and the guard's removal add **dependence**, making a later reversal costlier. One defensible choice is a short trial that moves or masks the camera facing the desk, keeps the guard, limits retention and access, and ends automatically unless renewed after an outside review.
>
> Even with firm causal evidence, people may disagree about how many prevented thefts justify how many people going without legal help. That part is a value judgement.

### Novel Transfer Challenge

> [!question] The meter that knows who sleeps over  
> A water utility installs smart meters to find hidden leaks. In a test on 4,000 households, 200 had leaks. The system flagged 80% of the leaking households and 5% of the others. A leak flag sends a text message.
>
> The city now proposes using the same usage data to detect **unregistered boarders**. A flagged household's water pressure would be cut automatically unless it files an objection within 48 hours. The proposal says, "The system is already tested, the data already exists, and honest households have nothing to hide."
>
> 1. What share of leak flags were wrong?
> 2. Can that figure be used for the boarder detector?
> 3. Evaluate the proposal and state what you would require.

> [!check]- Answer & Why  
> **1.** The system catches 160 leaks and raises 0.05 × 3,800 = 190 false alarms. So 190 ÷ 350 ≈ **54%** of leak flags were wrong. For a text prompting a household to check its pipes, that may be tolerable.
>
> **2. No.** The target has changed, so its base rate, catch rate and false alarm rate are all unknown. The leak test says nothing reliable about detecting boarders.
>
> **3.**
>
> - **Proxy:** high water use is not proof of a boarder. Large families, home care or a home laundry business could look similar.
> - **Function creep and flow:** data gathered to protect households from leaks would be used to police who lives in them.
> - **Consent:** accepting a leak meter is not specific agreement to occupancy monitoring, especially if water service leaves no real choice.
> - **Default and harm:** doing nothing for 48 hours cuts an essential service. Someone away, ill or unable to file bears the cost, so even rare false alarms matter.
> - **Chill:** people might bathe less or stop letting relatives stay over.
> - **Reversibility and power:** pressure can be restored, but a missed bath, a disclosed household arrangement or a shared record is not undone. The utility sees and decides; households may struggle to contest it.
> - **"Nothing to hide":** accurate, innocent information can still harm someone in the wrong hands.
>
> A strong position is to reject automatic pressure cuts and keep meter data for leak detection and necessary billing only, with limited retention, restricted access and an enforceable bar on reuse checked by an outside body. If the city still has a serious occupancy concern, it should justify it separately, use evidence suited to that question and give a hearing before any penalty.
>
> Someone could weigh enforcement of occupancy rules more heavily. They would still need to show how well the detector works, who bears its errors and why cutting water is proportionate.
