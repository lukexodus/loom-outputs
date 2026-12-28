## Chapter 1 Synthesis: Rules Meet Behavior: The Three-Question Audit

**The chapter in one line:** a rule's words and the way it places risk shape people's choices, but so do enforcement, beliefs, costs and other motives.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Rule or agreement"] --> B["Wording: bright-line rule or open standard"]
    A --> C["Allocation: who bears a risk or holds a right"]
    P["Purpose: harm to prevent or good to protect"] --> D["Compare words with purpose"]
    B --> D
    D --> E["Gaps: over-inclusion, under-inclusion, loophole"]
    B --> F["How well people can predict the line"]
    C --> G["Expected bill for each person"]
    H["Enforcement: noticed, acted on, carried out, lands"] --> G
    G --> J["Choice: comply, take care, dodge, or quit the activity"]
    E --> J
    F --> J
    K["Cost of complying and other motives"] --> J
    J --> L["Law in action"]
    L --> M{"Purpose achieved?"}
    M -->|"No"| N["Revisit wording, allocation or enforcement"]
    N --> A
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking... | Use the second when asking... | Failure mode |
| --- | --- | --- | --- |
| **Law on the books / law in action** | What does the text require? | What do people and enforcers actually do? | Treating the text as a prediction |
| **Penalty size / chance of enforcement** | How bad is it if the consequence lands? | How often does it land? | Raising a fine that rarely reaches anyone |
| **Cheapest risk avoider / best risk bearer** | Who can reduce the risk at the lowest cost? | Who can best carry what is left? | Loading a loss on an insured party and ignoring who could prevent it |
| **Pays on paper / ends up paying** | Whom does the clause name? | Where does the cost finally land, after prices, deposits and unpaid claims? | Stopping at the named person |
| **Over-inclusion / under-inclusion** | Do the words catch a case the purpose does not target? | Do the words miss a case the purpose does target? | Fixing one and worsening the other without noticing |
| **Under-inclusion / loophole** | Is a targeted harm outside the words? | Are the words met while the purpose is defeated? | Calling every avoidance a loophole |
| **Bright-line rule / standard** | Do people need to know the line in advance? | Do unusual facts need judgment later? | Assuming more precise or more flexible is always better |
| **Owning land / holding a use right** | Who is the owner? | Who may do this particular thing there? | Assuming the owner holds every right |

### Interleaved Practice Set

> [!question] 1. The Morning Delivery  
> A city bans **parking** on a bus route from 7 to 9 a.m. to keep buses moving. The fine is $1,000, and about 1 in 20 violations is fined. A delivery firm saves $200 each time it uses the spot. Its drivers wait in their seats with engines running and say they are not "parked." In this city's rule, "parked" is not defined.
>
> (a) What gap might the firm be using? (b) Would doubling the fine change the money calculation? (c) What else could you change?

> [!check]- Answer & Why  
> **(a)** The drivers may be using a loophole. *If* waiting in the seat does not count as parking, they meet the words while still blocking buses. That "if" matters, because an enforcer or court might read "parked" to include them.
>
> **(b)** The expected fine is now 1/20 × $1,000 = **$50**. Doubled, it is **$100**. Both are below the $200 saving, even if waiting clearly counts.
>
> **(c)** Ban *stopping*, with stated exceptions such as emergencies, and raise the chance of enforcement. At a $1,000 fine, the chance must be above **1 in 5** for the expected fine to exceed $200. A wider ban may also catch harmless stops, such as briefly helping a passenger out.
>
> **Why it matters:** wording and enforcement are separate problems. Fixing only one may leave the behavior unchanged. This calculation also assumes money is the only motive.

> [!question] 2. The Pipe in the Wall  
> A lease says: "Tenant pays for all water damage, whatever the cause." The landlord holds a deposit. An old pipe hidden inside a wall bursts.
>
> Run the audit. Then say how your view changes if the damage came from a tap the tenant left running.

> [!check]- Answer & Why  
> **Who pays on paper?** The tenant.
>
> **Who can cheaply prevent it?** For a hidden old pipe, probably the landlord, who can inspect and replace it. The tenant can still help by reporting stains or drips.
>
> **Who can best carry the rest?** It depends on who has suitable insurance and savings. Don't assume.
>
> **What may happen?** The landlord may keep the deposit, leaving the tenant to challenge that. The landlord may also have a weaker money reason to maintain pipes, although damage to the building or legal repair duties can still motivate repairs.
>
> **Running tap:** the tenant is now clearly the cheap avoider, so placing that loss on the tenant gives a useful reason to take care.
>
> **Limit:** whether the clause is enforceable depends on the local law. "It is written" does not settle that.

> [!question] 3. The Path to the River  
> Ana owns a field. Her neighbor Ben has a right to cross it to reach the river, "on foot only." The aim is to protect crops while giving river access. Ben's mother uses a wheelchair. Ben also wants to drag a heavy loaded sled while walking.
>
> Find one possible over-inclusion and one possible under-inclusion. Would "cross without unreasonable damage" be better?

> [!check]- Answer & Why  
> **Ownership and use:** Ana owns the field, but Ben holds a particular right to use it. Whether his mother may share that right depends on its terms and the local law.
>
> **Possible over-inclusion:** read literally, "on foot only" excludes a wheelchair that may harm no crops. Access or disability rules could affect that reading.
>
> **Possible under-inclusion:** Ben walks, so he meets the words, but the sled flattens crops. If so, he defeats the protective purpose, which makes it a loophole.
>
> **The standard:** it fits both cases better, because it looks at damage. But Ana and Ben must now guess what is "unreasonable," and someone may have to judge it later.
>
> **A middle option:** "Walking and mobility aids are allowed; no dragged loads; other methods must not unreasonably damage crops."

> [!question] 4. The Zero-Injury Bonus  
> A warehouse pays each team a bonus for a month with **zero reported injuries**. Reports fall sharply. What can you conclude?

> [!check]- Answer & Why  
> You cannot yet conclude that work became safer. The bonus checks **reports**, while the purpose is fewer **injuries**.
>
> Teams may take more care. They may also hide injuries or pressure coworkers not to report. An injured worker then bears health costs and possibly lost treatment or pay.
>
> **What would change your answer:** evidence such as clinic visits, anonymous surveys and inspection findings. A better design could reward hazard reporting and completed repairs, while checking that those measures are not padded too.

### Novel Transfer Challenge

> [!question] The Rental Bikes on the Footpath  
> A city lets a company rent out bikes. The aim of its parking rule is to keep footpaths passable.
>
> - The company must move a badly parked bike within **2 hours of a report**, or face a $500 fine.
> - Only about **1 in 10** late removals is actually fined.
> - Sending a worker in time costs $120 per bike.
> - The app's terms say the rider pays **all** fines and damage linked to parking, and the company charges the rider's saved card automatically.
> - Workers often move a reported bike a few meters, where it still blocks wheelchairs.
>
> Audit the system. Who pays, how is it sidestepped, what do you predict, and what would you change?

> [!check]- Answer & Why  
> **1. Who pays?**
>
> - Riders can cheaply avoid careless parking.
> - The company can more cheaply address shortages of parking space, app design and slow removal.
> - A blanket clause also charges riders when someone else moves the bike or a worker is late.
> - Because the company holds the card, the rider must act to dispute a charge. Some may give up.
> - Wheelchair users bear a cost too: blocked passage, even when no money changes hands.
>
> **2. How is it sidestepped?**  
> If the rule only says "move," shifting the bike a few meters may meet the words while defeating the purpose. "Within 2 hours of a report" also misses obstructions nobody reports.
>
> **3. What happens in practice?**  
> The expected fine for being late is 1/10 × $500 = **$50**, below the $120 cost of acting in time. On money alone, delay is attractive. The chance of a fine would need to exceed **24%**. Permit renewal, reputation or staff already nearby could change this prediction.
>
> **4. What would you change?**
>
> - Require bikes to be moved to a **permitted spot that leaves a stated clear width**.
> - Spot-check unreported streets and completed removals.
> - Charge riders only for faults they control, with photo evidence and an easy appeal.
> - Add marked parking where bikes are often left.
>
> **Trade-off:** a clear-width rule is easy to check but may not fit every street. Extra inspections and parking spaces also cost money, so test whether the passage gained is worth it.

**Carry forward:** Who pays, how do they dodge, and what really happens? Then ask which new fact would change your prediction.
