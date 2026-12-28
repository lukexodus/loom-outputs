## Chapter 7 Synthesis: Designing Regulation: Tools, Rulemaking, and Capture

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    H["Observed harm"] --> D{"Why is it left unfixed?"}
    D --> E["Externality: cost falls outside the deal"]
    D --> I["Information asymmetry: a material fact is hidden"]
    D --> F["Diffuse harm: no one finds suing worthwhile"]

    E --> P{"Do private tools work, and is a rule worth its cost?"}
    I --> P
    F --> P
    P -->|"Private tools suffice or rule costs too much"| N["No new rule"]
    P -->|"A rule is justified"| T{"What can be specified and checked?"}

    T --> M["Design mandate: name the method"]
    T --> S["Performance standard: name the result"]
    T --> L["Disclosure: name the information"]
    T --> C["Fee or tradable cap: price the unit of harm"]

    M --> A["Agency uses delegated authority"]
    S --> A
    L --> A
    C --> A

    A --> NC["Notice and comment build a record"]
    X["Concentrated gains, diffuse costs"] --> Q["One-sided participation and information"]
    Q -->|"Raises capture risk"| NC
    V["Independent facts, open records, funded public voice"] -->|"Resists capture"| NC

    NC --> R["Final rule with written reasons"]
    R --> J["Court review if challenged: power, process, reasons, constitution"]
    R --> O["Practice: measurement and enforcement"]
    J -->|"Remedy may change the rule"| O
    O --> Z{"Did the harm fall?"}
    Z -->|"No"| T
```

**Read the map in three passes:** *Should* there be a rule? *Which* rule? *Who shapes it*, and what happens afterward?

### Side-by-Side Discrimination Table

| Confusable pair | Telling question | First concept | Second concept | Failure mode if confused |
| --- | --- | --- | --- | --- |
| **Externality vs. information asymmetry** | Is the harmed person outside the deal, or inside it without a key fact? | Externality: an outsider bears the effect | Asymmetry: one side cannot reasonably learn what the other knows | Adding a label when the harmed person never chooses the product |
| **Design mandate vs. performance standard** | Is it easier and more reliable to check the method or the result? | Mandate: useful when results are hard to measure and a method is known to work | Standard: useful when results can be measured and methods vary | Equipment sits switched off, or a result is tested at the wrong time or place |
| **Disclosure vs. direct limit** | Can the reader understand the fact and act on it? | Disclosure: fits when people have a real alternative | Limit: fits when choice cannot realistically protect them | Treating "posted" as "read, understood, and acted on" |
| **Fee vs. tradable cap** | What must be more predictable, the price or the total? | Fee: fixes the price per unit, total is uncertain | Cap: fixes the total if enforced, permit price is uncertain | Expecting a fee to guarantee a tonnage |
| **Capped total vs. local protection** | Does it matter *where* the harm happens? | Cap: limits the sum | Local limit: protects a particular place | Total falls while one neighborhood stays heavily exposed |
| **Notice and comment vs. court review** | Is the rule being made, or challenged? | Comment: supplies facts and arguments to the agency | Review: tests legality against law and record | Treating comments as votes, or the judge as a second regulator |
| **Lawful vs. effective** | Did it pass legal tests, or did it reduce the harm? | Lawful: power, process, reasons, constitution | Effective: behavior and outcomes changed | Assuming that surviving review means the rule works |
| **Capture vs. industry winning** | Does the evidence serve the public purpose? | Capture: the regulated are served at that purpose's expense | Industry win: may be correct on the merits | Calling every favorable outcome capture |
| **Diffuse harm vs. diffuse costs in capture** | At what stage are people absent? | No one **sues** after harm | No one **participates** while the rule is shaped | Assuming that passing a rule solves the problem of absent people |

### Interleaved Practice Set

> [!question] 1. Two Paint Shops and a School  
> Two paint shops each emit 10 tons of fumes a year. The agency wants a total cut of 8 tons. Each ton cut costs Shop A $200 and Shop B $900. Assume these costs are constant, trading is free to arrange, and the rules are enforced.
>
> a. Compare the cleanup cost of "each cuts 4 tons" with a tradable cap that gives each shop 6 permits.  
> b. Would a $500 fee per ton produce exactly the 8-ton target?  
> c. Shop B is beside a school. What should worry you?

> [!check]- Answer & Why  
> **a. Equal cuts:** (4 × $200) + (4 × $900) = **$4,400**.
>
> **Tradable cap:** A cuts 8 tons and B cuts none, for a cleanup cost of **$1,600**. A keeps 2 permits for its remaining 2 tons and sells 4 to B. B then holds 10. The saving is **$2,800**. A mutually beneficial permit price lies between $200 and $900.
>
> **b. No.** A would cut all 10 tons because $200 is less than the fee. B would pay the fee because $900 is more. The total cut would be **10 tons**. A fee sets a price, not a quantity.
>
> **c.** B cuts nothing, so fumes beside the school do not fall. The cap protects the **total**, not every location. A local limit for B could be added, at a higher cleanup cost.

> [!question] 2. "Results Available on Request"  
> Water refill stations sometimes sell water containing harmful bacteria. Buyers cannot tell by looking. Most illnesses are brief, and proving which station caused one is difficult. A proposed rule requires a small sign: "Laboratory results available on request."
>
> Diagnose the failure, then improve the rule.

> [!check]- Answer & Why  
> **Failure:** information asymmetry, combined with harm that few people will sue over. Proof problems weaken lawsuits further.
>
> **Weak link:** buyers must notice the sign, ask, understand a lab report, care, and have another station to choose. A break anywhere weakens the station's reason to improve.
>
> **Better design:** a bacteria limit (performance standard) with unannounced testing and consequences for failure, plus a simple dated pass/fail sign at the counter. The limit protects buyers who never read, and the sign helps those who can switch.
>
> **Still check:** testing cost, sample timing, and whether small stations can comply. The benefit must justify the burden.

> [!question] 3. The Trap That Was Installed  
> Restaurant grease is blocking a public drain and flooding nearby homes. A rule requires every restaurant to install a grease trap. Inspectors confirm that all have one, but flooding continues. A council member proposes doubling the fine for having no trap.
>
> Will that help?

> [!check]- Answer & Why  
> **Probably not.** Every restaurant already has a trap, so a larger fine for lacking one changes little.
>
> **Gap:** the harm is an externality, and the rule checks **presence** without checking **operation**. Traps may be full, bypassed, badly sized, or never cleaned. The grease might also come from another source.
>
> **Next step:** find the cause first. Then require and check cleaning, or set a measurable limit on grease in each restaurant's outflow. A performance standard allows different methods but needs affordable, reliable sampling.

> [!question] 4. The Battery Exception  
> A statute directs an agency to set fire-safety rules for batteries "used in homes." The agency proposes a rule. Three manufacturers file detailed test data. Few residents comment. A fire department shows that delivery riders' batteries, charged in apartments, cause many fires. The final rule excludes batteries "sold for commercial use" and says nothing about the department's data.
>
> Is this capture? What could an affected person challenge?

> [!check]- Answer & Why  
> **Capture is a concern, not yet proven.** The warning signs are a powerful definition, one-sided technical information, and concentrated stakes. Detailed industry participation is lawful and may be accurate.
>
> **Test the purpose:** the statute speaks of where batteries are **used**, while the exception turns on how they are **sold**. That mismatch can leave the home fire risk in place.
>
> **Possible challenges:**
>
> - **Power:** does the exclusion fit the statute's words and duties?
> - **Reasons:** why did the agency fail to answer a serious, relevant point?
> - **Process:** did the proposal give fair notice that such an exclusion was possible?
>
> **Boundary:** the rule does not cancel itself. Someone must challenge it, and the remedy can vary. A court win would not by itself guarantee fewer fires.

### Novel Transfer Challenge

> [!question] Dead Satellites in a Crowded Orbit  
> Imagine a country with US-style rulemaking. A statute lets its Space Agency license satellites and set conditions to keep orbits safe.
>
> Dead satellites can collide with other operators' equipment, creating debris that endangers many users for years. Tracing damage to one operator is often hard. Two large companies hold most of the tracking data. Small university teams also launch satellites, and removal costs them much more per satellite.
>
> The agency proposes: "Remove every defunct satellite within 5 years." The final rule adds: "A satellite is defunct when its operator declares it defunct."
>
> 1. Why might lawsuits and private deals fail?
> 2. Find the loophole and rewrite it.
> 3. Compare a required removal device, the 5-year standard, and tradable debris permits.
> 4. What evidence and safeguards would you seek before judging capture?

> [!check]- Answer & Why  
> **1. Why private tools may fail:** collision risk is an externality spread across many users. Harm may arrive years later, and proving who caused it is difficult, so a damages claim gives a weak incentive. Bargaining among many current and future operators is costly.
>
> **2. The loophole:** an operator can delay the 5-year clock by never declaring a satellite defunct. One repair: "A satellite is defunct when it can no longer perform controlled maneuvers, or has failed to respond for 90 days, whichever occurs first." The 90 days is an illustrative figure that needs technical evidence. Require status reports and independent tracking.
>
> **3. Tool comparison:**
>
> - **Removal device:** easy to inspect before launch, but it may fail later and may discourage better methods.
> - **5-year standard:** targets the result and allows different methods, but failure appears late, perhaps after an operator has no money left. A bond or deposit paid before launch could help.
> - **Tradable permits:** can shift cleanup to cheaper operators and cap a measured total. They need a credible unit of risk and reliable monitoring. Debris in a crowded orbit may be more dangerous than debris elsewhere, so one-for-one trading could leave hotspots.
>
> A defensible answer is a clear removal standard with a financial guarantee. Another design can also be defended if it explains measurement, enforcement, and cost.
>
> **4. Evidence and safeguards:** ask who proposed the declaration clause, what facts supported it, and whether the agency answered objections. Check independent tracking data, open the record where possible, fund a public-interest voice, and require written reasons. The clause undermines the stated purpose, but that alone does not establish **why** it was adopted.
>
> **Legal test:** an affected person could challenge whether the clause is adequately reasoned, fairly noticed, and consistent with the statute. Differing costs for university teams are a serious policy point, but they do not justify ignoring the risk without explanation.

**Next Steps**

Pick one rule you encounter daily and ask: Who bears the harm? What does the rule require? What is actually checked? Who controls the definitions and exceptions? What evidence would show that it works?
