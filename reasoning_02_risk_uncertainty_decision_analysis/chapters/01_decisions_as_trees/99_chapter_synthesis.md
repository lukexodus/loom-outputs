## Chapter 1 Synthesis: Decisions as Trees

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    I["Information known or reasonably findable"] --> T["Tree drawn before the ending is known"]
    T --> D["Decision node: a choice we control"]
    D --> C["Chance node: something we do not control"]
    Q["Ask: What else could happen?"] --> C
    C --> L["Leaf: a consequence, even if unknown"]
    C --> N["A number on a branch: 4% of what?"]
    N --> S["Label: well-founded, contestable or indefensible"]
    S --> J["Decision quality: does the choice fit the tree?"]
    T --> J
    L --> O["Outcome quality: how good was the result?"]
    O -.->|"a bad result prompts review, not proof"| J
    M["Model error or missing branch"] -.->|"distorts"| T
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if mixed up |
| --- | --- | --- | --- |
| **Choice** vs **chance event** | Deciding is enough to make it happen | The world or other people settle it | "We will sell out" gets treated as a plan |
| **Decision quality** vs **outcome quality** | Judging the choice against what could be known then | Judging what someone ended up with | Luck gets praised or blamed as judgment |
| **Unlikely** vs **impossible** | It could happen, though rarely | The setup rules it out | A rare branch vanishes from the tree |
| **Opposites in speech** vs **complete branches** | Two words merely sound opposed, so test them | Every case fits exactly one branch | Mixed and in-between cases have no home |
| **Well-founded** vs **contestable** | A solid count or known setup fits this case | Relevant evidence supports more than one number | One figure hides a real disagreement |
| **Contestable** vs **indefensible** | There is evidence to argue from | There is no sound basis for a particular number | A guess looks like a measurement |
| **No number** vs **no branch** | You cannot defend how likely it is | The case cannot happen | Unknown quietly becomes zero |

### Interleaved Practice Set

> [!question] 1. The iced tea stall  
> A club writes: "We will sell iced tea at Saturday's fair. We will sell all 80 cups. It will be either sunny or rainy."  
> Which "we will" is a real choice? Repair the weather split, then sketch the tree.

> [!check]- Answer & Why  
> Offering iced tea is a **choice**. Selling all 80 cups is a **chance event**, because buyers settle it.
>
> "Sunny or rainy" leaves out a cloudy dry day, mixes up a day with both, and ignores a cancelled fair. One repair:
>
> 
>
```plaintext
[Choose: sell iced tea]
└── (Does the fair run Saturday?)
    ├── No  → leaf: no sales at the fair
    └── Yes → (Any rain during fair hours?)
        ├── Yes → (Cups sold: all 80 / fewer than 80)
        └── No  → (Cups sold: all 80 / fewer than 80)
```
>
> Each sales branch ends in a leaf. "Sell something else" or "do not sell" could be added as other choices if the club is still deciding.

> [!question] 2. Two applications  
> A submission page warns that it often fails in the last hour. Ben does not read the warning, submits two minutes before the deadline, and gets through. Carla reads it, submits two days early, and receives a confirmation. The organizer later loses her file. Who decided better?

> [!check]- Answer & Why  
> **Carla**, on the information given. Ben could reasonably have found the warning, so "I didn't know" does not clear him. His good outcome came despite a risk he could have reduced.
>
> Carla's bad outcome is a reason to review, for example whether to check that the file is listed. It does not show that submitting early was a mistake.

> [!question] 3. The "4%" supplier  
> A shop memo says: "Deliveries are late 4% of the time, so ignore lateness. Deliveries are either on time or late." The 4% came from 2 late arrivals in 50 deliveries. The supplier has since changed its route. What is wrong?

> [!check]- Answer & Why
>
> - **4% of what?** Of 50 deliveries on the old route. It may have been a reasonable estimate then. For the new route it is at best **contestable**, and only if there is a reason to think the old record still applies.
> - **Ignoring it** treats a possible event as impossible.
> - **What else?** A delivery might never arrive, arrive partly filled or arrive damaged. Timing and condition are separate questions, so give them separate chance nodes.

> [!question] 4. "Leaving early was useless"  
> Jo left early, hit a road closure and still arrived late. Jo concludes that leaving early made no difference. Test this two ways.

> [!check]- Answer & Why
>
> - **Fix the world, vary the choice:** with the same closure, how late would Jo have been after leaving later? Possibly much later, though we would need the facts.
> - **Fix the choice, vary the world:** with Jo leaving early and the road open, Jo might have been on time.
>
> The result came from the choice **and** the closure. One late arrival does not show the choice contributed nothing. Also ask whether the closure had been announced, since that changes how good the decision was.

### Novel Transfer Challenge

> [!question] The traveling beehives  
> Dev can move his two hives to an orchard for blossom season or leave them home. A helper writes:
>
> "At the orchard we will get more honey. The bees will either thrive or die. There is a 10% chance of pesticide spraying. Nothing else can go wrong."
>
> No source is given for the 10%. The orchard owner has a spray schedule, but nobody asks for it. Dev moves the hives and gets a large harvest. The helper says, "That proves we decided well."
>
> 1. Which claim treats a chance event as controlled?
> 2. Repair "thrive or die."
> 3. Label the 10%.
> 4. Draw the tree and judge the helper's conclusion.

> [!check]- Answer & Why
>
> 1. **"We will get more honey."** Dev controls where the hives go, not how much honey they make.
> 2. A complete split for the two colonies: **neither harmed / some harm, at least one survives / both lost**. This covers weakened bees and the loss of one hive.
> 3. **Indefensible as presented.** There is no trail and no "of what?". The schedule might give a much better basis.
> 4. The tree:
>
> 
>
```plaintext
[Choose a location]
├── Orchard ─┐
└── Home ────┴─ (under each: Is there spraying near the hives this season?)
                ├── Yes → (Harm to colonies) → (Honey amount) → leaf
                └── No  → (Harm to colonies) → (Honey amount) → leaf
```
>
> Home needs its own chance nodes, since staying put is not automatically safe. Harm also stays possible without spraying (disease or theft, for instance).
>
> The large harvest is a **good outcome**, but it does not prove a good decision. The schedule was reasonably findable and could have changed the tree. Moving might still have been a sound choice after checking it, but this process had not established that.
