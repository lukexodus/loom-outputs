## Chapter 6 Synthesis: Persuasion Limits

**The chapter in one line:** media can move people, but *who* moves, *how far* and *on what outcome* depend on where they started and what surrounds the message.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    M["Message or channel"] --> R["Reach: who actually encounters it?"]
    R -->|"direct or via opinion leaders"| A["Audience"]

    P["Starting position"] --> A
    T["Trust in messenger"] --> A
    V["Rival sources"] --> A
    W["How firmly the view is held"] --> A

    A --> RE["Reinforce"]
    A --> AC["Activate"]
    A --> CO["Convert"]
    A --> BL["Backlash"]
    A --> NC["Little detectable change"]

    C["Fact-check"] --> FB["Factual belief often improves"]
    FB -->|"time"| D["Gain may decay"]
    FB -.->|"not automatic"| AT["Attitude or behavior"]

    RE --> CMP["Compare with what would have happened anyway"]
    AC --> CMP
    CO --> CMP
    BL --> CMP
    NC --> CMP
    CMP --> EST["Estimated effect"]
    EST --> DEC["Effect x reach vs threshold: did it matter?"]
    R --> DEC

    CL["Claim: X made everyone do Y"] --> Q["Out of how many? Who gains from this version?"]
    Q --> CMP
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A: Reinforcement / B: Activation** | The person already took that side and stays or firms up | The person had a lean but no stated position, then takes that side | Counting either one as a switch |
| **A: Activation / B: Conversion** | An existing lean becomes a position | The person moves from the opposing side | Reading a higher total as many converts |
| **A: Backlash / B: Backfire** | People move against a persuasive push, compared with no push | A *correction* strengthens the false belief it targets | Calling any angry reaction "backfire" |
| **A: Decay / B: Attitude persistence** | A belief gain shrinks over time | A belief moves but the related attitude stays put | Treating "it faded" and "it never reached attitudes" as the same thing |
| **A: Effect size / B: Reach** | Asking how much exposed people changed | Asking how many people were exposed | Applying a local effect to the whole population |
| **A: Selection / B: Causal effect** | Viewers may have differed before viewing | A fair comparison isolates what viewing changed | Comparing viewers with non-viewers and stopping there |
| **A: Winning margin / B: Distance above 50** | Describing the gap between two sides | Asking what shift *in the winner's share* would erase a two-sided win | Comparing a share shift with the full margin |
| **A: Incentive / B: Proof of distortion** | Deciding where to check more carefully | Evidence shows the account is actually distorted | "A rival reported it, so it's false" |

### Interleaved Practice Set

> [!question] 1. The close race  
> A new channel reaches some areas but not others. Party A's share changes from 44.0% to 45.5% where the channel arrived, and from 46.0% to 46.5% where it did not. Areas with the channel cast half of all votes. Party A wins the two-party contest 50.4% to 49.6%.
>
> A commentator says, "The winning margin was 0.8 points, so the channel could not have mattered." Is this right?

> [!check]- Answer & Why  
> **No, not on these numbers.**
>
> 1. Effect in channel areas: (45.5 − 44.0) − (46.5 − 46.0) = **1.0 percentage point**.
> 2. Scale by reach: 1.0 × 0.5 = **0.5 points** across the whole electorate.
> 3. Party A is only **0.4 points above 50**. Without the estimated effect, its share would be 49.9%.
>
> The commentator compared a shift in share with the margin. The conclusion that the channel was decisive is still uncertain: it assumes both sets of areas would otherwise have changed alike, and 49.9% is very close to 50. Ask why the channel arrived where it did.

> [!question] 2. The tap-water scare  
> A newspaper says a rival streaming service's video "sent the whole city into a panic" about tap water. Its evidence is 12 interviews and 2 million views.
>
> In a separate randomized study, 40% of people initially believe the video's false claim. After a fact-check this falls to 28%, and two weeks later it is 35%. A comparison group stays at 40%. Willingness to drink tap water does not change.
>
> What can you conclude about the panic and about the fact-check?

> [!check]- Answer & Why  
> **The panic claim is not established.** Twelve interviews do not say how many, out of how many, compared with what. Views show recorded exposure, not persuasion or even 2 million different people. The newspaper's rival-medium incentive is a reason to check carefully, but it does not prove the story false.
>
> **The fact-check helped partway, then decayed.** The first gain was 12 points and 5 points remained after two weeks. This is not backfire, since belief in the false claim never rose above the comparison group.
>
> **Behavior is a separate outcome.** Willingness to drink did not move. To judge the citywide impact, you would also need to know who saw the fact-check.

> [!question] 3. The ad that "did almost nothing"  
> People are randomly assigned to see a ballot-measure ad or not.
>
| Starting lean | Saw ad: support | No ad: support |
| --- | --- | --- |
| Toward the measure | 64% | 58% |
| Against the measure | 17% | 21% |
>
> Find the average effect for (a) a 50/50 audience and (b) an audience that is 30% toward and 70% against. Did the ad convert anyone?

> [!check]- Answer & Why  
> Subtract **within each group first**: toward = **+6**, against = **−4**.
>
> - (a) 0.5 × 6 + 0.5 × (−4) = **+1 point**
> - (b) 0.3 × 6 + 0.7 × (−4) = **−1 point**
>
> The same group effects give a different average, even a different direction, when the audience mix changes. The −4 is backlash relative to seeing no ad.
>
> **You cannot tell whether anyone converted.** A lean plus a final percentage does not show each person's earlier position. The +6 could involve activation, but you would need before-and-after positions to label it.

> [!question] 4. The clinic broadcast  
> A town has one local radio station. A nurse whom listeners trust discusses a newly proposed clinic schedule, an issue few have thought much about.
>
> - Ana already supported it and now supports it more firmly.
> - Ben leaned yes but had taken no position. He now says yes.
> - Carla opposed it and now supports it.
> - Dina did not listen. Ben explained it to her.
>
> Label each person's path. Why might effects be larger here, and what can't these four people tell you?

> [!check]- Answer & Why
>
> - **Ana:** reinforcement.
> - **Ben:** activation.
> - **Carla:** conversion.
> - **Dina:** two-step flow. This describes how the message reached her, not whether she changed. Ben is acting as an opinion leader here.
>
> Few rival sources, a weakly held issue and a trusted messenger can all make effects **potentially** larger. Four stories cannot tell you how common each path is or how much the broadcast caused. Carla might have changed anyway. You would need a comparison group and counts. One station also does not mean there are no other rivals, such as neighbors or personal experience.

### Novel Transfer Challenge

> [!question] The delivery-app vote  
> Couriers are about to vote on a new pay formula. The delivery company sends an in-app message supporting it to cities containing 40% of voting couriers.
>
> Researchers survey one city that received it and a similar city that did not:
>
| City | Support before | Support after |
| --- | --- | --- |
| Received message | 30% | 42% |
| Did not receive it | 31% | 36% |
>
> The formula later passes with 51.5% of the vote. A critic says, "The app brainwashed the couriers and decided the election." Couriers also share screenshots in group chats.
>
> How much of this claim can you support? What would you check next?

> [!check]- Answer & Why  
> **Estimate the local effect:** (42 − 30) − (36 − 31) = 12 − 5 = **+7 percentage points**.
>
> **Scale by reach:** assuming the other recipient cities responded the same way, 7 × 0.4 = **+2.8 points** overall.
>
> **Compare with the threshold:** the "yes" side is 1.5 points above 50. Subtracting 2.8 gives 48.7%, so the message **could plausibly have been decisive**.
>
> **"Brainwashed the couriers" is not supported.** A 7-point net effect does not mean everyone changed, or changed alike. Some groups may have moved more, and others may have shown backlash. The net figure also does not count converts.
>
> **Check next:**
>
> - **Selection of cities:** Were recipient cities chosen because support was already expected to rise?
> - **Spillover:** Did screenshots carry the message to the other city? If they raised support there, 7 points may understate the effect.
> - **Survey versus ballot:** Did stated support turn into votes, and did turnout differ?
> - **Starting positions and rivals:** Who was undecided, and what did group chats or trusted couriers say?
> - **Accuracy:** Did the message contain a false claim? Persuading and misleading are separate questions.
>
> **Best verdict:** the estimate makes a consequential effect plausible. It does not settle that the message decided the vote, and it does not show brainwashing.
