## Why More Money Is Not Automatically Better Service

**Refresher.** *Own-source revenue* is what a local government raises itself, and the *dependency ratio* is the share of its total income that comes from the National Tax Allotment (NTA). *Patronage* trades aid for political loyalty, often using money an official has freedom to direct.

### Advance Organizer

You have traced what moved down to local governments in 1991, how the NTA is divided, and how much local units depend on it. This unit asks what happens **after the money arrives**.

It solves a common diagnostic problem. Two places receive similar money but deliver very different service. "One mayor is good and one is bad" may be true, but it is only one possibility, and it has to be tested.

> [!question] Entry Prediction  
> Two municipalities get the same NTA per resident. One has a working public clinic. The other's clinic is mostly closed. Before reading on, write down your best explanation, then one fact that would prove you wrong.

> [!check]- Answer & Why  
> No single cause can be chosen yet. Equal transfers do not show equal total income, equal costs, equal health budgets, or equal ability to use them. A strong answer names a possible cause **and** evidence that could sink it. "The mayor is corrupt" with no such evidence is a suspicion, not a diagnosis.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two clinics

A **rural health unit (RHU)** is a municipality's main public clinic. Picture two hypothetical towns, A and B. Town A's RHU has staff on duty and medicines on its shelves. Town B's is shuttered and bare. Each town receives a similar amount per resident.

<!-- tapestry-visual:start id=ch04.it05.v1 -->
![Two matching municipal clinics side by side. One is open, staffed and stocked. The other is shuttered with empty shelves and no staff. Both are marked as receiving similar funding per resident.](Attachments/ch04_it05_v1.webp)
*Similar funding per resident, different service. The scene shows the gap, not its cause.*
<!-- tapestry-visual:end id=ch04.it05.v1 -->

The picture shows the **gap**. It cannot show the **cause**. For that, follow the money.

#### Representational: a worked example

All figures below are invented for teaching. Each town has 30,000 residents and ₱150 million in total income: ₱120 million from the NTA and ₱30 million own-source.

| Step | Town A | Town B |
| --- | --- | --- |
| Total income per resident | ₱5,000 | ₱5,000 |
| Health appropriation | ₱15 million | ₱15 million |
| Health money actually spent | ₱13.5 million | ₱7.5 million |

**Step 1: check that the inputs really match.** NTA per resident is $120{,}000{,}000 \div 30{,}000 = ₱4{,}000$ in both towns. Own-source revenue also matches. Without this check, a difference in income could explain everything.

**Step 2: check the choice.** Health's share is $15 \div 150 \times 100 = 10\%$ in both. On paper, both councils gave health equal weight.

**Step 3: check the follow-through.** A spent $13.5 \div 15 = 90\%$ of its health appropriation. B spent $7.5 \div 15 = 50\%$.

**Step 4: state what this shows and what it does not.** The gap opens between authorizing and spending. That makes weak ability to carry out plans a lead suspect. It does **not** prove it, because a mayor could also be delaying purchases on purpose. And A's 90% does not prove A is clean, since money can be fully spent on overpriced goods.

#### The path from transfer to service

```mermaid
flowchart TD
    N["NTA"] --> I["Total local income"]
    O["Own-source revenue"] --> I
    I -->|"Gate 1: what gets priority"| H["Health appropriation"]
    H -->|"Gate 2: can it be carried out"| S["Money spent"]
    S -->|"Gate 3: who actually benefits"| W["Working clinic"]
    P["Political payoffs"] -.-> H
    P -.-> S
    X["National or provincial help"] -.-> W
    W --> V["Voters assign credit or blame"]
    X -.->|"can blur who is responsible"| V
```

#### Abstract: the invariant rule

$$
\text{health spending per resident}=\frac{\text{total income}}{\text{residents}}\times\text{health share}\times\text{spending rate}
$$

For Town B: $₱5{,}000 \times 10\% \times 50\% = ₱250$. For Town A it is ₱450.

This gives **money spent**, not **service delivered**. Service also depends on what a peso can buy locally and whether it reaches its purpose.

> **Rule:** An equal transfer does not guarantee equal service. Check resources and costs, then choices, ability, diversion, and responsibility.

### First-Principles Mechanism & Misconceptions

#### Why the money does not pass straight through

Under the 1991 Code, municipalities handle primary health care, mother and child care, disease control, and the medicines and equipment these need, while provinces run hospitals as part of their devolved health services. The NTA does not by itself dictate how much each town puts into its clinic. Three ideas explain what can happen next. [pidswebs.pids.gov.ph](https://pidswebs.pids.gov.ph/CDN/PUBLICATIONS/pidsdps1836.pdf)

**1. Administrative capacity** is a government's practical ability to turn authorized money into a working service: planning, hiring, *procurement* (buying through required procedures such as bidding), supervising, and keeping records.

Capacity is partly about rules, not only skill. The Code caps spending on staff pay and benefits at 45 percent for first- to third-class units and 55 percent for fourth-class and lower, where "class" is an income ranking and the percentage is measured against income. Some items are exempted. Check the current budget department circular (No. 171, dated May 2026) before claiming the cap blocked a particular hire. [dbm](https://www.dbm.gov.ph/wp-content/uploads/Issuances/2025/Local-Budget-Circular/LOCAL-BUDGET-CIRCULAR-NO.-163.pdf)[dbm](https://www.dbm.gov.ph/wp-content/uploads/Issuances/2026/Local-Budget-Circular/LOCAL-BUDGET-CIRCULAR-NO.-171-DATED-MAY-18_-2026.pdf)

**2. Local spending priorities and political payoffs** concern what officials choose to fund and what they gain politically from it. A new gym may be easier to show voters than a year of steady medicine supply.

A Philippine study found that municipalities where households reported more vote buying invested less in basic health services for mothers and children and had more severely underweight children. This is an observed association, not an experiment. Politics can also push the other way: a PIDS review (the Philippine Institute for Development Studies, a government think tank) notes research finding that health and education spending can improve politicians' chances of winning. [papers.ssrn.com](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2208343)[pidswebs.pids.gov.ph](https://pidswebs.pids.gov.ph/CDN/PUBLICATIONS/pidsdps1836.pdf)

#### When two levels deliver

**3. Blurred accountability** means citizens cannot easily tell which government should answer for a failure, because more than one supplies parts of the same service.

The Code allows a national or higher local government to provide or add to services assigned to a lower one when these are missing or inadequate. This can fill a real gap. It can also let each side point at the other. A 2006 study, cited by PIDS, described immunization in which the national government supplied vaccines while local governments handled administering them. A child might go unvaccinated because either link failed. [pidswebs.pids.gov.ph](https://pidswebs.pids.gov.ph/CDN/PUBLICATIONS/pidsdps1836.pdf)

This is still a live issue. PIDS research reported in June 2026 found that national agencies and local governments continue to share responsibilities for many basic services. An executive order reported in November 2025 set full devolution of certain functions for fiscal year 2027 for cities and 2028 for provinces and municipalities. [mb](https://mb.com.ph/2026/06/23/mandanas-garcia-ruling-funding-boost-exposes-lgu-gaps-pids-says)[gmanetwork](https://www.gmanetwork.com/news/topstories/nation/965359/devolution-mandanas-marcos/story/)

#### The diagnostic table: rival explanations

[Inference] The evidence tests below are a teaching tool built from the mechanism, not an official audit standard. Several explanations can be true at once.

| Explanation | Evidence that supports it | Evidence that counts against it |
| --- | --- | --- |
| **Money too small or costs too high** | Budget spent well but below what services cost; scattered or hard-to-reach barangays | A place with similar money and costs does much better |
| **Capacity** (cannot carry out) | Repeated failed bidding, late plans, poor records | Difficult projects in the same offices run smoothly |
| **Priorities** (chooses otherwise) | Low health share while more visible items grow | Health share and release decisions match stronger performers |
| **Capture** (a few benefit) | Paid supplies missing; inflated prices; contracts steered to allies | Stock matches receipts; competitive prices; open selection |
| **Blurred accountability** | Missing inputs come from several levels, each blaming another | One level clearly controls every failed input |

Then use the **replacement test**: would an honest successor, facing the same money, rules and staff, change the outcome?

#### Boundary condition: money can still be the binding constraint

The lesson is not "money does not matter." A March 2026 PIDS discussion paper estimated that a basic primary health care package needs about ₱1,800–1,900 per person each year, and that average local health spending was less than half of that. [pids](https://pids.gov.ph/publication/discussion-papers/are-philippine-local-governments-spending-enough-on-primary-health-care)

The same paper found that larger NTA shares brought only modest gains in health spending. So a shortage of health money and a choice not to direct new money to health can exist together. These are estimates from a discussion paper, which is research still open to comment. [pids](https://pids.gov.ph/publication/discussion-papers/are-philippine-local-governments-spending-enough-on-primary-health-care)

#### Misconception 1: closeness guarantees improvement

> [!question] Predict  
> "Mayors live near their voters, so moving services to them must improve those services." True or false, and why?

> [!check]- Answer & Why  
> **False as a guarantee.**
>
> **Refute:** Closeness can help officials learn local needs and help voters watch them. Town B shows that neither effect ensures a budget gets carried out. Vote buying, control by one family, or confusion over responsibility can weaken the voter's check.
>
> **Repair:** Decentralization *can* improve service when local governments have enough resources and skills, have room to decide, and face voters who can trace results to them. PIDS notes that conditions of this kind are more likely in large cities than in small municipalities and rural governments. [pidswebs.pids.gov.ph](https://pidswebs.pids.gov.ph/CDN/PUBLICATIONS/pidsdps1836.pdf)

#### Misconception 2: local failure proves recentralization

> [!question] Predict  
> "Town B's clinic failed. Therefore the national Department of Health should take all clinics back." What is missing from this argument?

> [!check]- Answer & Why  
> **The conclusion does not follow.**
>
> **Refute:** One failure does not show why it happened, or that national management would do better under the same conditions. Town A works under local control. PIDS also points to success stories among local governments.  
> [pidswebs.pids.gov.ph](https://pidswebs.pids.gov.ph/CDN/PUBLICATIONS/pidsdps1836.pdf)  
> **Repair:** Match the remedy to the cause. Options include training and hiring support, clearer duties, cooperation among neighboring towns, or national money tied to health. The 2026 PIDS paper proposes PhilHealth per-person payments for individual primary care, plus targeted national funds for buildings and staffing gaps. These are proposals, not proven cures. Recentralizing remains a possible option, but it needs its own comparison. [pids](https://pids.gov.ph/publication/discussion-papers/are-philippine-local-governments-spending-enough-on-primary-health-care)

#### Faded example: you finish it

> [!question] Towns C and D  
> Invented figures. Each town has 40,000 residents and ₱200 million in total income, with the same NTA.
>
|  | Town C | Town D |
| --- | --- | --- |
| Health appropriation | ₱24 million | ₱8 million |
| Health money spent | ₱22.8 million | ₱7.6 million |
>
> 1. Find each health share.
> 2. Find each spending rate.
> 3. Find health spending per resident.
> 4. Which gate now deserves attention first, and what remains unproven?

> [!check]- Answer & Why
>
> 1. C: $24 \div 200 = 12\%$. D: $8 \div 200 = 4\%$.
> 2. C: $22.8 \div 24 = 95\%$. D: $7.6 \div 8 = 95\%$.
> 3. C: $22.8\text{ million} \div 40{,}000 = ₱570$. D: $7.6\text{ million} \div 40{,}000 = ₱190$.
> 4. **Priorities** (Gate 1). Both carry out almost all they authorize, but D authorizes far less for health.
>
> **Unproven:** why D chose this. It may have an urgent need such as disaster repair, or another government may fund part of its health service. A low share alone does not prove selfish motives. Read the rest of D's budget and find out who else supplies the clinic.

### Contrasting Cases

All five cases are hypothetical.

| Case | What you see | Best first reading | What to check next |
| --- | --- | --- | --- |
| **E** | Health is funded, but medicine bidding fails repeatedly because documents are defective | Capacity | Whether other purchases fail the same way |
| **F** | Health's share falls while a highly visible covered court gets funded before an election | Priorities and political payoff | Budget trend and why health was cut |
| **G** | Records show medicines delivered, but shelves are empty and the supplier is an official's relative | Possible capture | Receipts, stock counts, bidding records |
| **H** | Vaccines arrive late from a national office; the town also lacks staff to give them | Capacity **and** blurred accountability | Who controlled each missed step |
| **Non-example** | Town J has half the income per resident of Town A and a weaker clinic | Not a similar-input comparison | Adjust for resources and costs before judging management |

The non-example does not clear J's officials. It only means this comparison cannot yet isolate their management.

Case G shows why wording matters. A relative as supplier is a reason to investigate. It is not proof that anything was diverted.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain the three gates between local income and a working clinic. Then explain what two-level delivery adds.

> [!check]- Answer & Why  
> **Gate 1:** how much the local government chooses to authorize for health. **Gate 2:** whether it can and does carry out that budget. **Gate 3:** whether spending reaches the intended people or is diverted.
>
> Two-level delivery can blur who controlled the failed step, which weakens voters' ability to reward or punish the right officials. Resources and local costs must be compared first, because the gates cannot create money that is not there.

> [!question] 2. Discrimination  
> A town spends nearly all its health budget. Its books balance, but it pays far more than nearby towns for the same medicines. Is high spending proof of high capacity and good priorities?

> [!check]- Answer & Why  
> **No.** A high spending rate shows money moved, not that it bought good value. Inflated prices could reflect capture, weak purchasing capacity, or higher delivery costs. Compare the number of bidders, delivery distance, quantities and supplier ties before choosing. The health share shows emphasis on paper, not whether patients benefited.

> [!question] 3. Novel transfer  
> Two municipalities receive similar transfers per resident. Farmers in one get regular visits from agricultural technicians. In the other they rarely do, although national seed programs operate there. Give three competing explanations and one piece of evidence for each.

> [!check]- Answer & Why  
> Strong answers include any three:
>
> - **Resources or costs:** total income is lower, or farms are far harder to reach. Compare income and travel costs.
> - **Capacity:** technician posts are funded but hiring and planning stall. Check vacancy and hiring records.
> - **Priorities:** the town gives agriculture a small share. Compare budgets over several years.
> - **Capture:** visits or supplies go mainly to political allies. Compare recipient lists with stated eligibility rules.
> - **Blurred accountability:** the Department of Agriculture and the town each assume the other handles follow-up. Check who was assigned each task.
>
> This works because it applies the same path to a different devolved service instead of memorizing "clinic equals health budget." PIDS reporting also notes that the Department of Agriculture still performs many functions intended for local governments. [mb](https://mb.com.ph/2026/06/23/mandanas-garcia-ruling-funding-boost-exposes-lgu-gaps-pids-says)

> [!question] 4. Spiral link  
> A lawmaker says: "Town B's RHU is closed because its mayor is corrupt. Return health services to Manila." Use the flooded-barangay lesson, the patronage lesson and the 1991 RHU case to test this claim.

> [!check]- Answer & Why  
> **Flooded barangay:** corruption is a possible explanation, but rules, incentives and capacity must also be tested. Ask whether an honest successor could reopen the clinic.
>
> **Patronage:** check whether discretionary spending or clinic access rewards supporters. Evidence of that would support a political explanation.
>
> **1991 RHU case:** the municipality received responsibility for primary care, so it belongs at the center of the actor map. National and provincial inputs may still matter. PIDS also records that local officials and health staff got no capacity building before devolution. That is historical background, not proof of Town B's problem today.  
> [pidswebs.pids.gov.ph](https://pidswebs.pids.gov.ph/CDN/PUBLICATIONS/pidsdps1836.pdf)  
> **Judgment:** neither the accusation nor the remedy is established. Moving control to the national government would not by itself end staff shortages, poor purchasing or favoritism.

### Retention Anchors

**Primitives**

- **Administrative capacity:** the ability to turn authorized money into working service.
- **Priorities and political payoffs:** what gets funded, and who gains politically from funding it.
- **Blurred accountability:** shared delivery that hides who should answer.

**Causal edges**

- Income → health budget → spending → service; no arrow is guaranteed.
- Too little money or high local costs → weak service, even with honest effort.
- Elections → may reward broad service or targeted favors.
- National help → may fill gaps, and may also confuse responsibility.

**Refuted misconceptions**

- "Closer government is automatically better government."
- "Local failure proves recentralization."
- "Money spent means service delivered."

**Diagnostic sentence:** *Same transfer; now compare total resources and costs, choices, capacity, diversion and responsibility, then name the evidence that would change my answer.*
