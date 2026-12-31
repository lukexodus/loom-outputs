## Following Public Money

**Refresher (Offices: Who Does What):** Congress makes national laws, the executive branch carries them out, a *sanggunian* (local council) passes local ordinances, and a local chief executive such as the *punong barangay* (barangay captain) runs day-to-day affairs.

### Advance Organizer

You already know *who* holds which office. This unit follows *money* through those offices.

The problem it solves: a barangay health station has no medicine, although someone says "there is a budget for that." You need to know what that sentence proves and what it leaves open.

This unit adds three ideas:

| New idea | Plain meaning | Question it answers |
| --- | --- | --- |
| **Tax revenue versus borrowing** | Money collected and kept, versus money that must be paid back | Where did the government's cash come from? |
| **Appropriation** | Legal permission to spend a sum for a purpose | May this money be spent? |
| **National transfer versus local own-source revenue** | Money sent down by the national government, versus money a local government raises itself | Who raised the money a locality uses? |

> [!question] Entry Prediction  
> In January, the council of a barangay in Iloilo approves ₱120,000 for medicines. Commit to answers before reading on.
>
> 1. Is ₱120,000 of medicine now at the health station?
> 2. Has the approval itself put ₱120,000 of cash in the barangay's hands?
> 3. For a typical rural barangay, does most of its money come from local collections or from the national government?

> [!check]- Answer & Why
>
> 1. **No.** Approval permits buying. Someone still has to order, the supplier has to deliver, and the barangay has to pay.
> 2. **No.** Permission and cash are separate things. Cash arrives through collections and transfers.
> 3. **Usually the national government.** A small rural barangay typically has few things it can tax or charge for. [Inference]

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one peso from a shopper to a health station

Liza, a shopper in Cebu City, buys soap in 2024. The price includes value-added tax (VAT), a national tax on sales. Follow one peso of it toward a medicine purchase in a fictional barangay in Iloilo called Maligaya.

| Step | What happens | Who authorizes it | Why the step exists |
| --- | --- | --- | --- |
| 1. Tax | Liza pays VAT inside the price | Congress, through a Republic Act | Government needs legal authority to take money |
| 2. Collect | The seller remits it to the Bureau of Internal Revenue (BIR), and it enters the National Treasury | Tax law, carried out by the executive | Public cash is recorded and pooled |
| 3. Set the local share | The Department of Budget and Management (DBM) computes each local government's amount | Constitution, Local Government Code, Supreme Court rulings | A formula limits case-by-case favoritism |
| 4. Release | The barangay's amount goes to its treasurer | Constitution (automatic release), DBM processing | The barangay should not have to beg for it |
| 5. Local budget | The *Sangguniang Barangay* (barangay council) passes an ordinance listing purposes and amounts | Council, approved by the punong barangay, reviewed by the municipal council | Arrived money still needs permission to be spent |
| 6. Commit | An order for medicine is signed | Punong barangay, after the treasurer certifies funds | This creates a real promise to a supplier |
| 7. Deliver and pay | Medicine arrives and the supplier is paid | Barangay officials; the Commission on Audit examines the records afterward | Cash should leave only for what was received |

The national transfer to local governments is called the **National Tax Allotment (NTA)**. A 2018 Supreme Court case (the Mandanas-Garcia ruling, an example of judicial review) held that the local share must be computed based on all national taxes, not only those the BIR collects. [Wikipedia](https://en.wikipedia.org/wiki/Mandanas-Garcia_ruling)

The formula looks backward three years. For 2027, the NTA totals P1.319 trillion, computed based on actual national tax collections in 2024. All barangays together get P263.966 billion. [businessmirror](https://businessmirror.com.ph/2026/12/30/dbm-finalizes-lgus-27-nta-shares/)

So Liza's 2024 peso helps set the *size* of the 2027 transfer. The cash paid out in 2027 comes from the Treasury's common pool. **You are tracing a chain of authority, not one physical coin.**

#### Representational: two streams into one barangay

```mermaid
flowchart TD
    T["Taxpayer pays a national tax"] -->|"Tax law from Congress"| C["BIR or Customs collects"]
    C --> NT["National Treasury: pooled cash"]
    LN["Lenders"] -->|"Borrowing: must be repaid"| NT
    NT -->|"NTA: set by law, computed by DBM, released automatically"| BT["Barangay treasurer"]
    LP["Residents and businesses pay local charges"] -->|"National law and local ordinance"| BT
    BT --> AO["Barangay council passes appropriation ordinance"]
    AO --> OB["Punong barangay signs order; treasurer certifies funds"]
    OB --> PAY["Supplier delivers; barangay pays"]
    PAY --> HS["Medicine at the health station"]
```

**Tax revenue versus borrowing.** In the simplest picture (ignoring other income and savings):

$$
\text{borrowing} = \text{spending} - \text{revenue}
$$

If a government plans to spend ₱100 and collects ₱80, it must borrow ₱20. It later repays the ₱20 plus **interest** (the charge for borrowing) out of future money. Borrowing adds cash today, but the NTA formula counts tax collections, not loans.

**National transfer versus own-source revenue.** The NTA is a **national transfer**: Maligaya receives it, but did not raise it. Barangay clearance fees are **own-source revenue**: money raised locally under legal authority.

#### Worked ledger: Barangay Maligaya (illustrative figures)

For the year, Maligaya expects ₱5,000,000 from the NTA and ₱400,000 from its own sources, so ₱5,400,000 in total. Its ordinance sets aside ₱120,000 for medicine. By April:

| Stage | Amount | Still missing |
| --- | --- | --- |
| Appropriated (permitted) | ₱120,000 | Orders, delivery, payment |
| Obligated (promised through an order) | ₱70,000 | ₱50,000 not yet ordered |
| Delivered and paid | ₱45,000 | ₱25,000 ordered but unpaid |

1. $120{,}000 - 70{,}000 = 50{,}000$ is permitted but not committed.
2. $70{,}000 - 45{,}000 = 25{,}000$ is committed but not paid.
3. Only ₱45,000 worth of medicine has arrived, even though "the budget" says ₱120,000.

#### Faded example: you complete the chain

> [!question] A barangay in Albay  
> Its NTA has reached the treasurer. The council has passed an ordinance with ₱90,000 for medicine. An order for ₱60,000 is signed. Delivered and paid so far: ₱20,000.  
> Find (a) the amount permitted but not yet ordered, (b) the amount ordered but unpaid, and (c) who had to act between "cash arrived" and "order signed."

> [!check]- Answer & Why  
> (a) $90{,}000 - 60{,}000 = 30{,}000$ pesos. Permission exists, but no supplier has been promised this money.  
> (b) $60{,}000 - 20{,}000 = 40{,}000$ pesos. A promise exists, but delivery and payment are incomplete.  
> (c) The barangay council had to appropriate, with the punong barangay's approval. The treasurer then had to certify that funds were available. Cash alone gives no permission to spend.

#### Abstract: the invariant rule

> **Public money reaches a service only when permission, cash and action meet.**  
> Permission is the appropriation. Cash comes from revenue or borrowing. Action is ordering, delivering and paying.

A lawful payment cannot exceed what was appropriated, and it cannot happen without cash. The Constitution states the permission half for national funds: no money leaves the Treasury except under an appropriation made by law. Local funds follow the same principle through ordinance or law.

### First-Principles Mechanism & Misconceptions

#### Why split permission from cash?

Those who spend should not be the only ones deciding what may be spent. A written appropriation lets a council or Congress set limits *before* money moves, and lets auditors compare payments with those limits *afterward*.

#### Misconception 1: "Appropriated means spent, or sure to be released"

**Predict:** The 2027 national budget has passed both houses of Congress. Is it an appropriation law on 30 December 2026?

**Refute:** Not yet. Congress ratified the final version on December 23, and the President is expected to sign it on January 4. Until then it is a bill. The government starts 2027 operating on a reenacted budget, meaning the previous year's spending law carries over temporarily. [astig](https://astig.ph/congress-ratifies-p7-2-trillion-2027-budget-marcos-signature-2026/)[newsinfo.inquirer.net](https://newsinfo.inquirer.net/2364270/marcos-expected-to-sign-p7-2-trillion-2027-budget-on-jan-4)

Even a signed budget can contain **unprogrammed appropriations**: standby funds that may only be released when specified legal and revenue conditions are met. [tribune](https://tribune.net.ph/2026/08/11/house-vows-safeguards-on-p112b-unprogrammed-funds-in-2027-budget)

**Repair:** Ask four separate questions. Is it law? Has cash been released? Has it been committed? Has it been delivered and paid?

**Boundary condition:** "Automatic release" of the NTA is strong protection, but it does not fix the amount forever. The Local Government Code allows an adjustment, under stated conditions and with a legal minimum, if the national government faces an unmanageable deficit (spending far above its income). Automatic release also does not make the barangay's own purchase automatic.

#### Misconception 2: "Local governments mainly run on their own taxes"

**Predict:** Which leans more on the national transfer: a province, a municipality or a city?

**Refute:** Bureau of Local Government Finance data for early 2022 showed highest dependency was noted for provinces, then municipalities, with cities far lower. These figures are several years old and do not cover barangays. [blgf](https://blgf.gov.ph/lgus-post-positive-local-collection-growth-in-fy2021-q1-fy2022/)

**Repair:** Do not assume one pattern for all. A city with many businesses and valuable property can raise much more itself. Many provinces and municipalities rely mainly on the transfer.

#### Three limits on what the trail can tell you

- **A larger transfer does not guarantee better service.** The money still has to be budgeted, ordered and delivered. Local governments may also carry more duties handed down from national agencies.
- **An empty shelf does not by itself prove theft.** It may be stuck at appropriation, cash, ordering or delivery. Theft is possible, but you need evidence.
- **One place does not stand for the country.** A budget story from a Metro Manila city may say little about a town in Lanao del Sur.

### Contrasting Cases

| Case | Money path | Who appropriates at the last level? | Lesson |
| --- | --- | --- | --- |
| **A.** Maligaya buys medicine from its own budget | NTA and local collections | Barangay council | The path traced above |
| **B.** A Department of Health program sends vaccines to the same station | National budget for that agency | Congress; the barangay council does not appropriate these supplies | One station can depend on several money paths |
| **C.** The Bangsamoro Government funds its own programs from its annual block grant | A separate national transfer under the Bangsamoro Organic Law | Bangsamoro Parliament | Autonomy adds a distinct budget layer |
| **D.** A city takes a loan to build a hospital wing | Borrowing | City council, which must also authorize the borrowing | Cash now, repayment later |
| **Non-example:** An official announces "₱5 million for our health center!" in a speech | None shown | Nobody, on this evidence | An announcement is not an appropriation |

A **block grant** is a transfer given as one large sum, which the receiving government then budgets. In case C, barangays in the Bangsamoro region still have their own NTA. The block grant does not replace it.

Compare a commercial city in Cebu with a small Maranao-majority municipality in Lanao del Sur. Both operate under the Constitution, but their ability to raise local money can differ greatly. To judge any actual pair, read their revenue records rather than guessing from region or language.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, trace one peso from a national taxpayer to medicine in a barangay health station. Name who authorizes each major step.

> [!check]- Answer & Why  
> Congress passes the tax law. The BIR or Customs collects, and the money enters the Treasury. The Constitution and Local Government Code establish the local share, DBM computes and processes it, and it is released to the barangay treasurer. The barangay council appropriates, with the punong barangay's approval and municipal review. The treasurer certifies funds, the punong barangay commits the order, and payment follows delivery.  
> **Why it matters:** each link answers a different question, so proof of one link is not proof of the next.

> [!question] 2. Discrimination  
> Classify each: (a) a market stall fee collected by a municipality, (b) a municipality's NTA, (c) a bank loan to the national government, (d) a signed ordinance allowing ₱200,000 for a water pump.

> [!check]- Answer & Why  
> (a) **Own-source revenue**, because the municipality raises it.  
> (b) **National transfer**, because the municipality receives it from national taxes.  
> (c) **Borrowing**, because it must be repaid.  
> (d) **Appropriation**, because it gives permission to spend. It does not show that a pump was bought.

> [!question] 3. Novel transfer  
> A spokesperson says: "A patrol boat for the West Philippine Sea is in the budget bill, so our fishers already have better protection." What does the claim establish, and what would you verify?

> [!check]- Answer & Why  
> It establishes, at most, that a **proposal to permit spending** exists. Verify that the bill became law with the item intact, whether the item is subject to special release conditions, whether funds were released, whether a contract was signed, and whether the boat was delivered and paid for.  
> A delivered boat still does not show that it is operating where the fishers are. Protection is a result, and the budget trail alone does not prove it.

> [!question] 4. Spiral link: offices  
> A municipal mayor wants to redirect a barangay's NTA to a town festival. The punong barangay wants to spend it today without a council ordinance. Is either acting properly?

> [!check]- Answer & Why  
> **Neither, on these facts.** The barangay's share is released to the barangay, so the mayor cannot simply treat it as municipal money. The punong barangay is the chief executive, but spending still needs an appropriation from the council or other legal authority. Running an office is different from holding every power over its money.

### Retention Anchors

**Primitives**

- **Tax revenue:** money collected through taxes, with no loan to repay.
- **Borrowing:** cash obtained now and repaid later, usually with interest.
- **Appropriation:** legal permission to spend for a stated purpose.
- **National transfer:** money a local government receives from the national level.
- **Own-source revenue:** money a local government raises itself.

**Causal edges**

- Tax law → collection → Treasury → NTA → barangay treasurer
- Barangay treasurer + appropriation → order → delivery and payment → service
- Revenue short of spending → borrowing → later repayment

**Refuted misconceptions**

- Appropriated does **not** mean released, spent or delivered.
- Local governments do **not** all run mainly on their own taxes.
- More money sent locally does **not** by itself mean better service.

**One-line test:** *Is it permitted, is there cash, was it ordered, and did it arrive?*
