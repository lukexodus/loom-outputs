## Autonomy or Capture

### Advance Organizer

The last unit asked how a state gets capable officials. This one asks **whose judgment those officials end up using**.

A safety regulator has to learn things that mostly the regulated firms know. If it listens too little, it regulates blind. If it listens the wrong way, the firms end up steering it.

Three refreshers:

- **Loud winners, scattered losers:** a small group with much at stake usually organizes better than a large group with a little at stake each.
- **Many bosses, more slack:** an agent answering to principals with conflicting aims gains room to pick which aim to serve.
- **Spoils or merit:** hiring on skill, with job protection, builds officials who need not please a patron to keep their jobs.

> [!question] Entry Prediction  
> Inspector A has never worked in the oil business and meets company engineers only on inspection day. Inspector B spent ten years at a drilling firm and still talks with its engineers every week.
>
> Which one is more likely to protect the public? Commit to an answer and name the one extra fact you would most want.

> [!check]- Answer & Why  
> **You cannot tell from the contact alone.** B may spot a dangerous shortcut that A would never recognize. B may also overlook it to protect friends or a future job. The facts that matter are whether the inspector can check what the firm says, can rule against it, and depends on it for any reward.

### Intuition to Formalism

#### The concrete case

On April 20, 2010, the Deepwater Horizon drilling rig in the Gulf of Mexico suffered a **blowout**, an uncontrolled release of oil and gas from a well. Eleven men died. [astro.berkeley.edu](https://w.astro.berkeley.edu/~echiang/bp/GPO-OILCOMMISSION.pdf)

The federal regulator was the Minerals Management Service (MMS), part of the Interior Department. It leased offshore areas to oil firms, collected **royalties** (the government's payment for oil taken), and policed safety.

Its inspection force was thin, with around 60 people responsible for close to 4,000 Gulf facilities. That is about 67 facilities per inspector. A presidential commission later found that close to half of inspectors surveyed felt undertrained. [csmonitor](https://www.csmonitor.com/USA/Politics/2010/0617/BP-oil-spill-MMS-shortcomings-include-dearth-of-regulations)[govinfo](https://www.govinfo.gov/content/pkg/GPO-OILCOMMISSION/pdf/GPO-OILCOMMISSION.pdf)

Now look at one decision. The American Petroleum Institute (API) is the oil industry's main trade association. In 1991 it wanted MMS to hold back on its own safety action while API wrote a standard. MMS said yes and joined the drafting work for roughly two years. A **standard** here means a written technical guide. The one that emerged left out drilling rigs, as well as an important part of managing hazards. [govinfo](https://www.govinfo.gov/content/pkg/GPO-OILCOMMISSION/pdf/GPO-OILCOMMISSION.pdf)

#### Worked example: did the tie inform or steer?

| Step | Question | Answer for this decision | Why ask it |
| --- | --- | --- | --- |
| 1 | What did the public need? | Enforceable safety management, including on drilling rigs | Without a target, you cannot say anything moved away from it |
| 2 | What did the tie supply? | Industry engineering knowledge | Contact may have a real purpose |
| 3 | Could the agency check it and say no? | It had authority to write rules, but it waited for industry's version | Legal power and used power can differ |
| 4 | Did the result move toward industry? | Yes: a voluntary guide with gaps, in place of agency action at that time | This is the shift to be explained |
| 5 | Did industry act to cause it? | Yes: it asked for the delay, and later resisted or slowed stronger rules [govinfo](https://www.govinfo.gov/content/pkg/GPO-OILCOMMISSION/pdf/GPO-OILCOMMISSION.pdf) | A friendly outcome alone proves nothing |
| 6 | What else could explain it? | Borrowing expert standards can be sensible; the agency had limited resources | Rival explanations must be weighed |

**Verdict [Inference]:** this episode is good evidence of capture in rulemaking. Limited resources help explain why MMS leaned on API, but not why the public should accept a guide with those gaps.

#### The pattern as a picture

```mermaid
flowchart LR
    F["Firm knows its own wells"] --> T(["Close working tie"])
    T --> I["Information reaches the regulator"]
    T --> R["Gifts, job prospects, friendships reach the regulator"]
    I --> Q{"Can it check, can it refuse, and are staff rewards independent of the firm?"}
    R --> Q
    Q -->|"Yes to all"| E["Informed and independent"]
    Q -->|"No to any"| C["Open to capture"]
```

#### Now the names

**Bureaucratic autonomy** is an agency's practical ability to form its own judgment and act on it, even when a powerful outsider wants something else. It comes from skill, secure careers, and enough political backing that overruling the agency is costly. A law declaring an agency in charge does not create these by itself.

**Regulatory capture** is what happens when rules are steadily pulled off the public's interest and toward that of the firms being regulated, through those firms' influence. [promarket](https://promarket.org/2016/07/12/challenges-measuring-regulatory-capture)

**Embedded autonomy** is sociologist Peter Evans's term for an internally coherent organization that is also closely linked to society. "Embedded" means connected. "Autonomy" means still able to decide for itself. Evans studied how governments built up industries, so applying the idea to safety regulators is an extension [Inference]. [press.princeton.edu](https://press.princeton.edu/isbn/9780691037363)

|  | Few working ties to industry | Many working ties to industry |
| --- | --- | --- |
| **Strong independent judgment** | Independent but may miss what firms know | **Embedded autonomy** |
| **Weak independent judgment** | Uninformed and easy to push around | **High risk of capture** |

**The rule to carry:** a tie supplies information. It becomes a route to capture when the agency cannot **check** what it hears, cannot **refuse** the source, or its staff look to the source for **rewards**.

### First-Principles Mechanism & Misconceptions

#### Why one tie can do both jobs

The public is the principal, acting through elected officials. The regulator is its agent. The drilling firm knows far more about each well than either one. This is information asymmetry, and it gives the regulator a reason to stay close.

The same closeness changes incentives:

1. **Pay and careers.** If industry pays much more, an inspector may avoid angering a future employer. The commission reported that federal salaries for mid-career engineers were too low to draw experienced hires. [govinfo](https://www.govinfo.gov/content/pkg/GPO-OILCOMMISSION/pdf/GPO-OILCOMMISSION.pdf)
2. **Who shows up.** Firms have concentrated stakes in each rule. Workers, coastal residents and taxpayers are more scattered and attend far less.
3. **What gets rewarded.** A private firm can lean heavily on profit as a score. A regulator has no such single score, and easy-to-count substitutes can take over. At MMS, certain performance bonuses depended on hitting deadlines for leasing and approvals. [govinfo](https://www.govinfo.gov/content/pkg/GPO-OILCOMMISSION/pdf/GPO-OILCOMMISSION.pdf)
4. **What the agency can verify.** An agency without its own engineers must often take the firm's word.

So the problem can involve ignorance **and** incentives. Sending information fixes little if staff are rewarded for not acting on it.

#### Misconception: "Honest agencies cut all contact"

> [!question] Predict  
> Congress bans MMS staff from talking with drillers except during formal inspections, and bans hiring anyone who has worked in oil. What happens to safety oversight?

> [!check]- Answer & Why  
> **Refute:** the ban blocks some favors, but it also removes a main source of knowledge about fast-changing equipment. It adds no engineers, training or ability to verify. An agency that was already undertrained would likely fall further behind.
>
> **Repair:** change the *terms* of contact. Ban gifts. Restrict inspectors from handling firms they are seeking jobs with. Record meetings and include workers as well as managers. Pay and train enough to test industry claims. The goal is contact the agency can learn from and still overrule.

#### Boundary conditions

- **A friendly outcome is not proof.** To call it capture, show three things: what the public interest was, that decisions moved toward industry, and that industry influence helped move them. This test follows the work of Daniel Carpenter and David Moss.
- **Other causes can produce similar results.** Law matters: MMS faced a compulsory 30-day limit for reviewing exploration plans. Conflicting missions are another leading rival explanation, alongside the agency's cooperative stance toward industry. [doi](https://www.doi.gov/news/pressreleases/Abbey-to-Strengthen-Safety-Requirements-for-Exploration-and-Development-Plans-on-Outer-Continental-Shelf)[cambridge](https://www.cambridge.org/core/books/preventing-regulatory-capture/captured-by-disaster-reinterpreting-regulatory-behavior-in-the-shadow-of-the-gulf-oil-spill/BD6D8795B35216D50455DFEB22B595C3)
- **Close ties matter less when the agency can observe the result itself** cheaply and accurately.
- **Autonomy is not automatically good.** An agency free from firms can still drift from the public's aims, so outside oversight remains necessary.

### Contrasting Cases

#### Case A: gifts in Lake Charles

An Interior inspector general (an internal watchdog) examined the MMS district office in Lake Charles, Louisiana. Inspectors there had often taken meals, trips, shooting outings and college football tickets from companies they oversaw. One inspected a company's platforms while discussing a job with that company. [spokesman](https://spokesman.com/stories/2010/may/26/report-slams-oil-regulators)[NPR](https://www.npr.org/transcripts/127118195)

> [!question] Faded Example: finish the diagnosis  
> Fill in the last three steps.
>
> 1. **Public need:** honest, independent inspection.
> 2. **What the tie could supply:** knowledge of the platforms and operators.
> 3. **Which of check, refuse, rewards failed?** ______
> 4. **What would you need to show that inspection decisions actually changed?** ______
> 5. **Can you conclude these gifts caused the 2010 blowout?** ______

> [!check]- Answer & Why  
> 3. **Rewards, clearly, and therefore likely the willingness to refuse.** Inspectors received benefits from the firms they judged.  
> 4. **A comparison.** Did inspectors with gifts or job talks record fewer violations than similar inspectors facing similar platforms without them? This asks the counterfactual question and separates a bad relationship from a changed decision.  
> 5. **No.** The conduct dated from 2000 to 2008, and reporting on the findings noted no direct tie to the Deepwater Horizon explosion. It shows serious vulnerability, not the cause of one particular disaster. [NPR](https://www.npr.org/transcripts/127118195)

#### Case B: Norway's offshore regulator

Norway once placed oil resource management and safety in one directorate. Parliament split them in 2004, giving safety to a new authority. That regulator still works closely with industry, including through a Safety Forum where companies, unions and government take part. [havtil](https://www.havtil.no/en/explore-technical-subjects2/technical-competence/features/2021/two-decades-of-building-trust/)[havtil](https://www.havtil.no/en/about-us/safety-and-responsibility-understanding-the-norwegian-regime/what-is-tripartite-collaboration/)

This design resembles embedded autonomy [Inference]: dense contact, a separate safety mission, and workers present to challenge company accounts. The design alone does not prove that the regulator is free of capture or that accidents cannot occur.

#### Non-example: industry wins on the evidence

*Hypothetical:* a firm proposes a method for finding cracks in pipes. The regulator's own lab tests it against two alternatives. It finds the firm's method catches the most cracks, publishes the results and adopts it.

#### Side by side

| Feature | MMS standard-setting | Norway's design | Crack-test non-example |
| --- | --- | --- | --- |
| Contact with industry | Close | Close, with unions too | Close enough to receive the proposal |
| Independent check | Weak | Intended through a dedicated safety body | Own lab test |
| Industry gets something it wants? | Yes | Sometimes may | Yes |
| Diagnosis | Evidence of capture [Inference] | Resembles embedded autonomy [Inference] | **Not capture** |

The non-example matters because capture is about **why** policy moved and whom it failed, not whether a firm was pleased.

### Exit Check

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Why can the same working relationship both improve a regulator's decisions and corrupt them? What three questions help tell which is more likely?

> [!check]- Answer & Why  
> The relationship carries information the agency lacks, but also friendships, job prospects and favors. Ask whether the agency can **check** the claims, whether it can **refuse** the firm, and whether staff **rewards** are independent of the firm. Contact is the channel; these conditions shape what passes through it with effect.

> [!question] 2. Discrimination  
> Which case gives stronger evidence of capture?
>
> - **X:** An agency meets firms weekly, tests their claims itself and rejects several proposals.
> - **Y:** An agency rarely meets firms, but copies their draft rule without testing it after their lobbying, though its own earlier safety findings opposed the draft.

> [!check]- Answer & Why  
> **Y.** It shows a public aim (the safety findings), movement toward industry (copying the draft) and apparent industry influence (lobbying). You would still check for rival explanations, such as a new law or new evidence. X has more contact but shows independent judgment.

> [!question] 3. Novel transfer  
> *Hypothetical:* a regional dam-safety office has two engineers for 300 dams. It relies on reports written by dam owners. Owners often hire its retiring staff. Serious defects are rarely recorded. Diagnose the risk and propose three fixes. What can you not yet conclude?

> [!check]- Answer & Why  
> **Diagnosis:** information asymmetry is severe, the office has little ability to check, and future jobs may reward leniency.
>
> **Matched fixes:**
>
> - *Cannot verify:* add engineering capacity and random independent inspections.
> - *Job rewards:* require a waiting period before staff join firms they oversaw, and bar them from cases involving a prospective employer.
> - *Missed warnings:* give residents and dam workers a protected way to report defects (fire-alarm oversight).
>
> **Not yet proven:** capture. Few recorded defects could mean safe dams, too few inspections or deliberate leniency. Independent inspections of a random sample would help separate these.

> [!question] 4. Spiral link  
> Congress orders "safe drilling." Why might action fall short of the order, and why might industry's view dominate the details even though many more people bear the risk?

> [!check]- Answer & Why  
> **Order and action:** a broad command still has to be turned into rules, inspections and judgments by agents whose skills and incentives may differ from the order's aim.
>
> **Loud winners, scattered losers:** each firm has a large, direct stake and technical staff to follow every detail. People exposed to harm are dispersed, often learn of the risk late, and face a free-rider problem in organizing.

### Retention Anchors

**Primitives**

- **Bureaucratic autonomy:** the practical ability to judge and act independently.
- **Regulatory capture:** industry influence pulls regulation away from the public interest.
- **Embedded autonomy:** close outside ties combined with a coherent organization that can still decide for itself.

**Causal edges**

- Firm knows more → regulator needs contact.
- Contact → information, and also possible favors and job incentives.
- Weak checking, weak refusal or firm-linked rewards → greater capture risk.
- Contact + skill + independent rewards + outside oversight → better chance of informed independence.

**The proof test:** public aim → shift toward industry → industry influence, with rivals weighed.

**Refuted misconceptions**

- "No contact means honest and effective." Isolation can leave a regulator blind.
- "Legal authority means real independence." An agency can have power to write a rule and still wait for industry's version.
- "Any industry win is capture." A tested proposal can deserve to win.
