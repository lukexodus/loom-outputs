## First Unaided Diagnosis: A Fix That Only Swaps People

### Advance Organizer

**Goal.** You will take a proposal that fixes a public problem by changing *people* (train them, replace them, punish them harder) and write a critique with three parts:

1. the lens it ignores
2. the constraint most likely to stop it
3. a test that could prove you wrong

**Refresher (ch01.it03).** The four lenses ask what the law permits (**constitutional**), who controls offices (**dynastic**), which places and peoples differ (**regional**), and what money and production allow (**economic**).

**When to use this.** Use it when a proposal's theory is "this failed because the wrong people, or people with the wrong values, were in charge."

**Two new tools**

| Term | Plain meaning | Everyday picture |
| --- | --- | --- |
| **Binding constraint** | The limit that stops the plan *first* | A road with three gates: the first locked one stops you, even if the others are also shut |
| **Disconfirming evidence** | What you would see if your diagnosis were wrong | You blame a dead battery. A new battery goes in and the car still won't start |

> [!question] Entry Prediction  
> A flood wall in a province collapses and is found to be substandard. A bill (invented for this unit) requires all officials handling public works to take a 40-hour integrity course and doubles the penalty for substandard work. Assume the course is excellent and the officials sincerely agree with it. Where could the next wall still fail?

> [!check]- Answer & Why  
> It could fail wherever the steps around the official are unchanged: who picks the site, who wins the contract, who checks the buried parts of the wall, and how likely anyone is to be caught. Sincere agreement changes what a person *wants*. It does not by itself change what that person *can decide, see, or refuse*. The course could still be the right fix if the real gap is that officials do not know how to inspect a wall.

### Conceptual Why + Worked Example

#### Why the steps work

In ch01.it01, "corrupt officials" was only a starting point. The **replacement test** asks whether an honest successor would change the outcome. In ch01.it02, you mapped who decides, who pays, and who can check. This procedure joins those two and adds a way to be wrong.

```mermaid
flowchart TD
    A["1. State the proposal's theory:<br/>it failed because people are ___"] --> B{"2. Replacement test:<br/>would an honest successor<br/>change the outcome?"}
    B -->|"Yes, clearly"| C["People may be the main cause.<br/>Check this with evidence"]
    B -->|"No, or only partly"| D["3. Map who decides,<br/>who pays, who can check"]
    D --> E["4. Run the four lenses.<br/>Find where a good person<br/>gets stopped first"]
    E --> F["5. Name what you would see<br/>if you were wrong"]
    C --> F
    F -->|"Evidence goes against you"| D
```

Step 4 is the key move. A list of everything wrong is not yet a diagnosis. Walk through the plan **in order** and mark the first step where a capable, honest person still cannot deliver.

#### The case

Since 2025, the Philippines has had real investigations into alleged irregularities and misuse of funds in flood-control projects. The case below is **invented**, so it accuses no one. [gmanetwork](https://www.gmanetwork.com/news/topstories/specialreports/967723/the-corruption-of-philippine-flood-control-projects/story/)

> A river town in Bicol, where many residents speak Bikolano, floods after a new wall breaks. The national Department of Public Works and Highways (DPWH) awarded and accepted the project. A district representative had pushed for that site. The winning firm is run by a business partner of the people holding the district's main offices, and it has won most recent flood contracts there. The inspector approved payment mainly from photos and paperwork. The wall was paid in full.
>
> **Proposal:** integrity training and doubled penalties for officials.

**Step 1: State the theory.** "The wall failed because officials lacked integrity or fear."  
*Why:* writing the theory down shows what has to be true for the fix to work.

**Step 2: Replacement test.** An honest inspector might refuse to sign. But the same people still shape the site and the award, and could move the work to another signer. The outcome would change only partly.  
*Why:* "partly" means people matter, but something around them matters too.

**Step 3: Actor map.**

| Question | Answer in this case | Why it matters |
| --- | --- | --- |
| Who decides? | DPWH officials, under pressure from district office holders | The town's barangay captain, an easy target, neither awards nor accepts the wall |
| Who pays? | The national budget | Local residents did not release the money |
| Who can check? | The inspector, and later the Commission on Audit (the government's auditor) | Residents see the wall daily but have no formal role in accepting it |

**Step 4: Run the lenses.**

| Lens | Finding | Does it stop the plan? |
| --- | --- | --- |
| Constitutional | Training and penalty laws can be passed. Art. XI, Sec. 1 already calls public office a public trust | No |
| Dynastic | One network of office holders can influence both the award and who objects | **Yes, early** |
| Regional | A flood-prone town is checked through files by an office that need not live with the result | Yes, at verification |
| Economic | Money was released in full; a shortage of funds is not shown | Not on these facts |

```mermaid
flowchart LR
    S["Choose site"] --> W["Award contract<br/>FIRST STOP: connected firm favoured"]
    W --> Bd["Build"]
    Bd --> V["Verify<br/>second weak point: paperwork only"]
    V --> P["Pay"]
    T["Training and penalties<br/>aim at the person"] -.->|"leave the steps unchanged"| W
```

**Likely binding constraint: dynastic.** The plan is stopped at the award. An honest official further down the line inherits a contractor who may already be protected.

#### Why harsher penalties alone are weak here

Penalties are already heavy at the top end: plunder (very large-scale theft of public money) carries up to 40 years in prison. A penalty only bites if it is likely to arrive.

Here are **made-up** numbers. Skimming gains 10 million pesos. The punishment "costs" the offender the equivalent of 50 million, and the chance of receiving it is 5%.

| Change | Chance × penalty | Compared with gain of 10 million |
| --- | --- | --- |
| Today | $0.05 \times 50 = 2.5$ million | Skimming still pays |
| Double the penalty | $0.05 \times 100 = 5$ million | Still pays |
| Keep the penalty, raise the chance to 30% | $0.30 \times 50 = 15$ million | No longer pays |

Real people do not calculate this neatly. Still, a US Justice Department research summary of crime in general concludes that being caught deters far more than how severe the punishment is. [Inference] The same logic likely applies to public-works fraud, though that summary does not test it in the Philippines. [nij.ojp.gov](https://nij.ojp.gov/redirect-legacy/five-things/pages/deterrence.aspx)

Training is also not new. The 1989 code of conduct for officials (RA 6713) already tells the Civil Service Commission to promote ethical standards through information programs and workshops. A new course should explain what it adds. [landbank](https://www.landbank.com/images/inner_template/1565168991_RA-no-6713.pdf)

**Step 5: Disconfirming evidence.** Compare districts that added *only* training and penalties with similar districts that added neither. Keep award and inspection rules the same in both.

- **I am wrong if** the trained districts show a large, lasting fall in defects found by independent drilling tests and in contracts going to connected firms.
- **My view gains support if** both stay about the same.

#### The finished critique

> The bill treats the failure as weak personal integrity. It ignores the dynastic lens: the people who can shape the award may also discourage objections. The likely binding constraint is control over the award, because an honest inspector downstream cannot undo a rigged choice alone. Training may help, but I would raise it to a main fix if defects and contract concentration fell where only training and penalties changed.

### Faded Example

Now decentralization. The Local Government Code of 1991 began **devolution** (handing national duties to local governments), including much of health care. A 2019 Supreme Court ruling, *Mandanas-Garcia*, later enlarged the local share of national taxes. National Tax Allotments, the main national transfer to local governments, rose 38 percent in 2022. But a government think tank (PIDS) found that the increases brought only modest, insufficient gains in health spending. More local money does not automatically mean better local services. [mb](https://mb.com.ph/2026/06/23/mandanas-garcia-ruling-funding-boost-exposes-lgu-gaps-pids-says)[pids](https://www.pids.gov.ph/publication/discussion-papers/are-philippine-local-governments-spending-enough-on-primary-health-care)

**Invented case.** A Cebuano-speaking island town has 12,000 residents. Its yearly figures:

| Item | Amount |
| --- | --- |
| National transfer | ₱180 million |
| Own-source revenue (money the town raises itself) | ₱12 million |
| Health spending | ₱14.4 million |
| Assumed cost of adequate basic health care | ₱2,500 per resident |

The permanent doctor post has been advertised three times with no applicant at the offered pay. Medicines arrive late by boat. The mayor proposes the budget, and allies hold most of the sanggunian (local council).

**Proposal:** replace the acting health officer and send the mayor to a values seminar.

> [!question] Fill the missing steps
>
> - **Theory (given):** care is poor because local leaders do not care enough.
> - **A. Numbers:** health share of the national transfer = ______ ; health spending per resident = ______ ; share of the transfer needed for adequate care = ______
> - **B. Replacement test:** ______
> - **Actor map (given):** mayor proposes, sanggunian approves, town pays, residents can complain and vote.
> - **C. Ignored lens and likely binding constraint:** ______
> - **D. Disconfirming evidence:** ______

> [!check]- Answer & Why  
> **A.** Share: $14.4 \div 180 = 8\%$. Per resident: $14{,}400{,}000 \div 12{,}000 = 1{,}200$ pesos. Needed: $2{,}500 \times 12{,}000 = 30$ million, and $30 \div 180 \approx 16.7\%$. The extra ₱15.6 million is more than all the town's own-source revenue.
>
> **B.** Mostly no. A new acting officer still faces an unfilled doctor post and late boats. A new officer could improve ordering and scheduling, so "no effect at all" would overstate it.
>
> **C.** The proposal ignores the economic and regional lenses. A strong candidate for the binding constraint is economic: the town cannot, or does not, offer pay that draws a doctor to a remote island. Remoteness raises that price. Without a doctor, the plan stops before attitudes matter. The "does not" is important, because officials may be giving health low priority.
>
> **D.** Find island towns with similar money per resident and similar travel difficulty. If they keep doctors and medicines in stock under the same pay limits, money and distance are probably not binding. Then local choices or management deserve the blame you set aside.
>
> **Why this works:** the numbers show the size of the gap, but they cannot show *why* spending is 8%. The comparison test separates "cannot" from "will not."

PIDS itself points to several limits on devolution: fiscal imbalances, weak institutional capacity, poor enforcement, and political economy factors (the last meaning, roughly, who gains and who holds power). Your task in any one case is to find which of these bites first *there*. [pids](https://pids.gov.ph/publication/research-paper-series/reevaluating-devolution-assessing-functional-assignments-expenditures-and-constraints-in-philippine-local-governance)

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Replacement test says "yes" | You hunt for a system cause that may not exist | Accept that the person may be the main cause; verify it |
| Officials truly lack know-how | You dismiss training that would work | Treat the knowledge gap as the constraint and test skills before and after |
| Two limits stop the same step | Removing one changes nothing | Call them jointly binding; test both |
| One limit is removed | The next one now stops the plan | Diagnose again |
| Key facts are missing | A guess sounds like a finding | Write "provisional" and name the missing fact |
| No result could count against you | It is a belief, not a diagnosis | State something observable that could go either way |
| You treat "system" as an excuse | Wrongdoers appear blameless | Keep personal accountability; say it is not *enough* |

**Do not carry one region's answer to another.** A clinic fix designed around a Tagalog-speaking city may fail in an Ilocano farm town, a Hiligaynon sugar district, or a Maranao community in the Bangsamoro. Language, travel, local authority, and ways of earning can differ. Manila is one place in the country, not a sample of all of it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: land without a working farm  
> *(Invented.)* In a Hiligaynon-speaking sugar province, farm workers received land under agrarian reform (moving farmland to those who work it). Many now rent it back to the former owner. One planting needs ₱80,000 per household, but the most they can borrow is ₱20,000. The former owner offers ₱25,000 a year in rent and controls access to nearby hauling trucks. A proposal would replace the provincial agrarian officer and require a "self-reliance values" seminar for farmers.
>
> Write your critique: ignored lens, likely binding constraint, disconfirming test.

> [!check]- Answer & Why  
> **Ignored lens:** economic. Owning land is not the same as being able to produce on it.
>
> **Likely binding constraint:** planting money. The household is short $80{,}000 - 20{,}000 = 60{,}000$ pesos before the first crop can go in. A motivated farmer and an honest officer still face that gap. Hauling access may bind next, or jointly.
>
> **Disconfirming test:** give enough planting credit to some comparable households and not to others. If both groups keep renting out land at similar rates, credit was not the binding constraint. Then look at hauling, crop risk, pressure from the former owner, or a preference for steady rent.
>
> **Why:** the proposal changes an officer and farmers' attitudes but supplies neither cash nor transport. Renting may be a sensible response to their choices, not a moral failing.

> [!question] Transfer: a foreign-service dilemma  
> *(Invented proposal, real setting.)* China's coast guard repeatedly blocks Filipino fishers near a disputed shoal in the West Philippine Sea. A 2016 international tribunal ruling rejected China's sweeping historic-rights claim, but China rejects the ruling and no body physically enforces it. China has far larger sea forces and is a major trading partner. ASEAN, the Southeast Asian regional association, acts by consensus, so one member can hold back a joint position.
>
> A proposal says to recall the ambassador and give diplomats patriotism training, because "weak diplomats lost our waters." Critique it.

> [!check]- Answer & Why  
> **Actor map first:** the President directs foreign policy and an ambassador carries it out. Swapping the messenger need not change the message. China is an outside actor that can refuse, and ASEAN's consensus rule is a veto point.
>
> **Ignored lenses:** economic (what patrols the country can sustain and what trade it could lose) and regional (fishing communities in places such as Zambales bear costs that a Manila debate may not feel). The dynastic lens shows no clear effect on these facts. You need not force all four.
>
> **Likely binding constraint:** China's ability and will to block access, set against the Philippines' limited means to keep a presence at sea. The economic lens covers the Philippine side well but not the other state's choices, so the four lenses are a checklist, not a complete list.
>
> **Disconfirming test:** if a change of envoy or tone, with no change in national policy, ships, or partners, restores access and it lasts, this diagnosis is wrong.
>
> **Counter-evidence to keep in view:** some Filipino fishers regained access to Scarborough Shoal in late 2016 after a new President shifted policy toward Beijing. Top-level political choices can therefore matter as much as capacity, at least for a time, and may carry trade-offs. That does not show that patriotism training for diplomats would work.

### Retention Anchors

**Decision triggers**

- "Replace them," "retrain them," or "punish them harder" → run the replacement test.
- "Give it to local governments" or "give them more money" → ask who has the staff, authority, and reach to use it.
- "Manila should just..." → ask which place and people actually bear the result.

**Invariants**

- Binding means **stops the plan first**, not "sounds most serious."
- A diagnosis must name what would change your mind.
- "Not sufficient" is different from "useless."

**Error traps**

- Listing all four lenses without choosing one that binds.
- Assuming a harsher penalty raises the chance of being caught.
- Blaming the most visible official who never held the decision.
- Treating your first diagnosis as proven before the test.

**Carry this sentence frame:**

> "This fix changes ___, but even a good person would be stopped at ___ by ___. I would change my view if ___."
