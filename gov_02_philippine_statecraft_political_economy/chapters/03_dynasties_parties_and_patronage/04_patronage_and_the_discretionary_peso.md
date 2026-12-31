## Patronage and the Discretionary Peso

### Advance Organizer

You have mapped **who holds offices** (dynasties) and seen why **parties have little glue** (ch03.it03: many are built around personalities, and members switch toward the sitting President). This unit asks what flows through those offices, and why families accept it.

It helps with a problem you will meet in bills and budget disputes: "We abolished pork, so why does help still seem to run through politicians?"

| Term | Plain meaning |
| --- | --- |
| Patron / client | Someone who controls help / someone who needs it |
| Discretion | Room to **choose** who gets something, or what gets funded |
| PhilHealth | The national public health insurer |
| Out-of-pocket | Paid directly by the household |
| Guarantee letter | A letter promising a hospital that a fund will cover part of a bill |
| GAA | General Appropriations Act, the yearly national budget law |
| Enactment | The moment the budget becomes law |

> [!question] Entry Prediction  
> Nanay Liza's husband is in a hospital in Albay. She cannot pay the balance. A town politician's office has helped her neighbours. A challenger promises better health coverage for everyone.
>
> Whom is she likely to back? Does that show she misunderstands politics? Commit to an answer before reading on.

> [!check]- Answer & Why  
> She may well back the politician whose office can help now. That alone does not show ignorance. The challenger's promise is later and less certain, while the hospital bill is due today. To judge her choice, you need to know her options, not only her morals.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one bill

All figures for this family are made up for practice.

| Step | Amount | Why it matters |
| --- | --- | --- |
| Hospital bill | ₱90,000 | The shock arrives all at once |
| Less PhilHealth | ₱40,000 | Insurance covers only part |
| Less savings | ₱5,000 | The cushion is small |
| **Gap** | **₱45,000** | $90{,}000 - 40{,}000 - 5{,}000$ |
| Gap in months of income | 3 months | $45{,}000 \div 15{,}000$ per month |

This kind of exposure is not only a story. In 2025, households paid 41.2% of the country's current health spending out of pocket. That is a national figure, so it does not tell you any one family's gap or any one region's. [thephilippineherald](https://thephilippineherald.com/government-records-biggest-share-in-2025-health-care-financing/)

#### Representational: two routes

Multiply **chance × amount** to see what a route is worth on average.

|  | Politician's office | Challenger's program |
| --- | --- | --- |
| Possible help | ₱20,000 | ₱45,000 |
| Assumed chance | 0.8 | 0.25 (must win, pass it, and deliver) |
| Chance × amount | ₱16,000 | ₱11,250 |
| Arrives | This week | Years later, if at all |
| Value for **this** bill | ₱16,000 | ₱0 |

The program offers more on paper. It cannot pay a bill that is due now.

#### The loop

```mermaid
flowchart TD
    A["Medical shock"] --> B["Gap the family cannot cover"]
    B --> C["Asks someone who controls aid"]
    C --> D["Patron chooses whether to help"]
    D --> E["Family returns loyalty: support, attendance, vote"]
    E --> F["Patron keeps office and control of aid"]
    F --> C
    F -. "possible effect" .-> G["Less pressure for coverage by fixed rule"]
    G -.-> B
```

The solid arrows are the exchange. The dotted arrows are `[Inference]`: a plausible way the loop can reproduce itself, which you should test case by case.

#### Abstract: the invariant rule

A **patronage exchange** is help traded, openly or by understanding, for political loyalty. Look for four parts:

1. A benefit the family needs.
2. A person with discretion over who gets it.
3. Insecurity that makes waiting costly.
4. An expectation of loyalty in return.

Remove or weaken one part and the hold weakens. A firm right to the benefit removes part 2. Enough savings or insurance weakens part 3.

### First-Principles Mechanism & Misconceptions

#### Voter choice under economic insecurity

**Economic insecurity** means one bad event can wreck the household's plans. It changes what a sensible choice looks like in three ways.

- **Timing:** help today can matter more than a larger benefit later.
- **Credibility:** a patron has a visible record with neighbours. A program promise is harder to believe when parties have little glue.
- **Relationship:** the family may need help again, so being known as a supporter feels like insurance. A sense of *utang na loob* (a debt of gratitude) can add to this.

The Constitution has Congress protect ballot secrecy (Art. V, Sec. 2), so a patron should not be able to see an individual vote. The exchange can still rest on gratitude, visible support and the fear of being left out next time.

"Reasonable for one family" does not mean harmless or always lawful. Buying **and selling** votes are election offences under the Omnibus Election Code (Sec. 261(a)). Many reasonable private choices can also add up to a poor public result.

#### Misconception 1: "Voters who accept aid are ignorant or morally weak"

**Predict.** If this were the whole cause, teaching Liza about good government should end the exchange.

**Refute.** Give a well-informed person the same ₱45,000 gap, the same deadline and the same two routes. The politician's office is still the only one that helps today.

**Repair.** Ask what she needs, who can supply it, and what alternative exists. Information and ethics can matter, but they do not fill the gap.

This has limits. Not all transactional voting is emergency insurance. A field experiment in Sorsogon City studied cash vote-selling as a temptation. There, asking voters to promise not to sell reduced it, with larger effects where payments were smaller. So diagnose which exchange you are looking at. [econpapers.repec.org](https://econpapers.repec.org/RePEc:eee:deveco:v:131:y:2018:i:c:p:1-14)

#### Discretionary funds and budget insertions

A **discretionary fund** is money whose final use someone can still choose. A **budget insertion** is a project or amount added or enlarged while the budget is being prepared or debated. An insertion is not automatically illegal. Congress holds the power of the purse, within limits such as the bar on raising the President's recommended total (Art. VI, Sec. 25(1)).

The **Priority Development Assistance Fund (PDAF)** was the best-known "pork barrel". In *Belgica v. Ochoa* (19 November 2013), the Supreme Court struck down the 2013 PDAF. It rejected provisions letting legislators take non-oversight roles after enactment in identifying projects, releasing funds and realigning them (moving money to another use). *Oversight* means checking how the law is carried out, not running it. [jur](https://jur.ph/jurisprudence/summary/belgica-v-ochoa-57694)

The causal reasons were these:

- A legislator choosing projects after enactment was in effect exercising the power of appropriation through a personal allocation. [jur](https://jur.ph/jurisprudence/summary/belgica-v-ochoa-57694)
- Choices made later escaped the President's item veto. [jur](https://jur.ph/jurisprudence/summary/belgica-v-ochoa-57694)
- Lawmakers helping spend the money could not properly police that same spending.
- The ₱24.79 billion lump sum (one large amount not broken into specific items) was also flawed in itself. [lawphil](https://lawphil.net/judjuris/juri2019/oct2019/gr_210503_perlas-bernabe.html)

The Court also struck open-ended phrases governing two funds under presidential control. Discretion was never only a Congress problem.

#### Misconception 2: "Striking down one pork fund ended discretionary spending"

**Predict.** If so, you should find no district amounts that lawmakers can influence after 2013.

**Refute.** The Philippine Center for Investigative Journalism (PCIJ) reported that the 2026 budget, enacted after the flood-control scandal, cut flood-control funds sharply but still carried "allocables". These are amounts for district projects over which lawmakers have a say. PCIJ described them as lodged within the President's proposed budget. [pcij](https://pcij.org/2026/07/26/one-year-after-the-flood-control-speech/)[coverstory](https://coverstory.ph/2025/11/30/allocable-funds-are-the-new-pork-barrel/)

**Repair.** A court ruling bars particular legal arrangements. It does not remove the reasons people seek discretion. Trace **every stage** where someone can still choose.

```mermaid
flowchart LR
    A["President's proposal: district amounts can be built in"] --> B["Congress: insertions and realignments"]
    B --> C["President: sign or item-veto"]
    C --> D["Budget is law"]
    D --> E["Legislator picks or moves projects: barred by Belgica"]
    D --> F["Informal endorsements for aid: check the rules"]
    D --> G["Officials who release or approve: check their criteria"]
```

A choice made **before** enactment is not the same legal problem as one made after. It can still reward allies. An item veto works best on a visible item. It cannot easily reveal who privately sponsored it.

#### A live test: medical guarantee letters (status on 30 December 2026)

Congress ratified the 2027 budget bill on 23 December, with signing expected on 4 January 2027. It was therefore **not yet law** on the date above. The readings of its Medical Assistance Program conflict: [newsinfo.inquirer.net](https://newsinfo.inquirer.net/2364325/solon-flags-2027-budget-bill-allowing-govt-backed-medical-assistance)

- Senator JV Ejercito, who defended the provision, said only the Department of Health would assess and issue letters, while politicians could only refer constituents. [bnc.bilyonaryo.com](https://bnc.bilyonaryo.com/ejercito-2027-budget-bars-politicians-from-issuing-medical-guarantee-letters/news/)
- Representative Antonio Tinio objected that a clause gives offices of the President, House and Senate a role in helping applicants. He also said the wording does not expressly bar endorsements or guarantee letters. [newsinfo.inquirer.net](https://newsinfo.inquirer.net/2364325/solon-flags-2027-budget-bill-allowing-govt-backed-medical-assistance)

`[Unverified]` This unit has not checked the ratified text itself. Check the signed law and any veto for four things: who may issue, who may endorse, who affects priority, and whether a patient can apply without any politician.

### Contrasting Cases

#### Same test, different places

These households are illustrations. Language or ethnicity does not predict patronage. Income, access and who controls aid are what you examine.

| Case | Constraint to examine | Likely effect on the exchange |
| --- | --- | --- |
| Bikolano farming family in Albay after a typhoon | Lost harvest and a hospital bill together | Stronger dependence: two shocks, little cushion |
| Cebuano family in Metro Cebu receiving remittances | Money from a relative abroad can fill part of the gap | May be weaker, unless the bill is large or remittances stop |
| Maranao family in Lanao del Sur needing care far from home | Travel cost, access, and regional as well as national and local actors | The gatekeeper may be whoever can actually be reached |
| Tagalog informal worker in Metro Manila | Hospitals are nearer, but income stops when work stops | Proximity to care does not remove insecurity |

Do not treat Manila's access as the country's. Also, moving a fund from a lawmaker to a mayor changes **who** holds discretion. It does not by itself reduce discretion.

#### Example and non-examples

| Situation | Patronage exchange? | Why |
| --- | --- | --- |
| A mayor's office chooses aid recipients and expects them at rallies | Yes | Need, discretion and loyalty are all present |
| A published rule covers every qualifying patient, with no endorsement | No | Entitlement does not depend on a patron |
| A candidate pays cash for votes the night before election | A related but distinct case: vote buying | A direct illegal trade, not continuing help through an office |

#### Worked example: diagnose a claim

**Claim:** "PDAF is gone, so a congressional aid desk cannot create dependence."

| Step | Diagnosis | Why take this step |
| --- | --- | --- |
| 1. Separate the issues | PDAF ruling versus today's aid access | One legal ruling does not answer every factual question |
| 2. Map actors | Patient, hospital, health department, legislator's desk | Dependence sits at a gate |
| 3. Locate discretion | Can the desk affect approval, speed or amount? | Merely giving directions differs from choosing winners |
| 4. Check law | Post-enactment roles face *Belgica*; read the current clause | A label such as "assistance" does not settle legality |
| 5. Check material limits | Family gap, distance, available funds | These determine how much the gate matters |
| 6. Seek disconfirming evidence | Do walk-ins get equal approval, amounts and waiting times? | Equal results would weaken the dependence claim |

#### Faded example

A tobacco-farming family in Ilocos Sur faces a ₱60,000 bill. PhilHealth pays ₱24,000, savings cover ₱6,000, and monthly income is ₱10,000. The mayor's office offers ₱10,000 with an assumed chance of 0.9.

> [!question] Complete the diagnosis  
> (a) What is the gap, in pesos and in months of income? (b) What is the average value of the office route? (c) Does ₱10,000 solve the problem? (d) What one fact would tell you whether discretion is present?

> [!check]- Answer & Why  
> (a) $60{,}000 - 24{,}000 - 6{,}000 = 30{,}000$, which is 3 months of income.
>
> (b) $0.9 \times 10{,}000 = 9{,}000$.
>
> (c) No. Even if the full ₱10,000 arrives, ₱20,000 remains. Partial help can still matter when options are few.
>
> (d) Find out whether published rules fix eligibility and amount, or whether someone in the office can choose. The mayor's involvement alone does not prove a loyalty exchange.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> What did *Belgica* stop legislators from doing, and why did timing matter?

> [!check]- Answer & Why  
> It barred non-oversight roles after enactment, including identifying projects, releasing funds and realigning them. Such choices let legislators decide appropriations outside the law-making process, avoid the item veto and weaken oversight. It did not abolish every form of discretion.

> [!question] 2. Discrimination  
> Office A explains how to file a form, and approval follows published criteria. Office B can move applicants up the line and keeps a list of campaign volunteers. Which needs closer scrutiny for patronage?

> [!check]- Answer & Why  
> Office B. It has power over access and a possible loyalty marker. The list alone is not proof, so compare priority decisions for volunteers and non-volunteers with similar medical need. Office A helps with procedure without choosing who benefits.

> [!question] 3. Novel transfer  
> A hypothetical bill bans legislators from issuing guarantee letters. It lets the health department "prioritize patients referred by public officials". A patient in rural Iloilo is far from the processing office. Diagnose the constitutional, dynastic, regional and economic constraints. Name the binding one and one piece of disconfirming evidence.

> [!check]- Answer & Why  
> **Constitutional:** spending needs an appropriation. A legislator's referral that effectively picks beneficiaries may be open to challenge under *Belgica*. `[Inference]` The wording and actual practice would matter.
>
> **Dynastic:** relatives in local offices could become alternative referrers, so banning one office may not break a family's control.
>
> **Regional:** distance can make a nearby official the practical route.
>
> **Economic:** limited funds make priority valuable, and an uncovered bill makes delay costly.
>
> **Binding (provisional):** for preventing patronage, the referral-priority clause stops the plan first, because it restores the gate the ban tried to close. A different fact pattern could make funding the binding limit.
>
> **Disconfirming evidence:** referred and unreferred patients with similar need get the same approval rates, amounts and waiting times. That would show the clause is not operating as a meaningful advantage.

> [!question] 4. Spiral link: replacement test and the purse  
> An honest representative replaces a self-serving one, but families face the same gaps and the same discretionary aid desk. Does dependence disappear? Could an item veto close the desk's informal role?

> [!check]- Answer & Why  
> Not necessarily. Honesty may reduce abuse, but families still depend on someone's choice, so the structure remains. An item veto acts on an item in a bill before it becomes law. It cannot by itself police informal endorsements afterwards. Clear eligibility rules, limits on political involvement, records and enforcement would be needed.

### Retention Anchors

**Primitives**

- Patronage exchange: needed help, discretion, insecurity and expected loyalty.
- Discretionary money: someone can still choose its use or recipient.
- Budget insertion: an addition during budgeting, not automatically unlawful.

**Causal edges**

- Large shock plus small cushion makes immediate help more valuable.
- Weakly believable programs make a patron's visible record more attractive.
- Control of access can turn public money into personal political credit.

**Refuted shortcuts**

- "Accepting aid proves ignorance." Check the family's real options first.
- "Ending PDAF ended discretion." Trace the proposal, Congress, release and access stages.
- "A local official automatically fixes it." Changing the holder is not the same as limiting the choice.
