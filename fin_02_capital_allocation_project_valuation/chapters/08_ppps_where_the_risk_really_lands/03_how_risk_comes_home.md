## How Risk Comes Home

### Advance Organizer

A **public-private partnership (PPP)** is a long contract in which a private company builds or runs a public asset, such as a road or hospital. It is paid by users, by government, or by both. The private side usually sets up a **project company** that exists only for this one deal. The owners who put money into it are the **sponsors**.

You already have two tools:

- **Allocating risk (ch08.it02):** give each risk to whoever can manage it at the lowest cost.
- **Covenant breach (ch07.it07):** a project company breaks its loan terms when, for example, its cash falls too far below what the lenders require.

This unit asks what happens **after** the bad news. A contract says a risk was "transferred" to the private side. Can the loss still travel back to taxpayers? In *Wreck 3: The Toll Road That Came Back*, you saw that it can. Here you learn the three routes:

1. **Guarantees:** government promises to pay if revenue or debt payments fall short.
2. **Termination compensation:** government pays when the contract ends early.
3. **Renegotiation or rescue:** government changes the deal, or pays, to keep a needed service running.

> [!question] Entry Prediction  
> A private company runs a toll road. Traffic comes in far below forecast. The company still makes **every loan payment on time** and never defaults (never fails to pay what it owes). Could taxpayers be paying for the traffic shortfall anyway? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **Yes.** If the contract promises a minimum level of revenue, government tops up the gap. That payment may be the very reason the company never misses a loan payment. A calm company is not proof that the private side is carrying the risk.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one road, one bad year

**Northgate Road** is an invented example. All amounts are in $ millions, and tax and reserve accounts are left out to keep the paths visible.

- Building cost 1,000: lenders provide 800, sponsors provide 200.
- The loan is **non-recourse**: lenders can claim only the project company's cash and assets, not the sponsors' other wealth.
- Each year the loan needs 80 (interest plus repayment). This is the **debt service**.

The **debt service coverage ratio (DSCR)** is cash available for debt service divided by debt service. Below 1.00, the cash cannot pay the loan.

| Yearly figure | Forecast | Actual |
| --- | --- | --- |
| Toll revenue | 150 | 90 |
| Operating cost | 40 | 40 |
| Cash available for debt service | 110 | 50 |
| Debt service | 80 | 80 |
| DSCR | $110/80 \approx 1.38$ | $50/80 \approx 0.63$ |

The road is short by $80-50 = 30$. Who covers it? Traffic cannot tell you. **The contract can.**

#### Worked Example 1: same road, three contracts

**Contract A: no government promise.**

1. Cash is 50 and the loan needs 80.
2. Lenders go short by 30. Sponsors receive nothing.
3. **Government pays 0.** The risk really did stay private, at least so far.

**Contract B: minimum revenue guarantee of 130.** A **revenue guarantee** says that if revenue falls below a floor, government pays the difference.

1. Top-up $=\text{MAX}(0,\;130-90)=40$. *Why MAX?* Government pays when revenue is under the floor and pays nothing when it is over.
2. Cash for debt service $=90+40-40=90$.
3. DSCR $=90/80\approx1.13$. The loan is paid in full.
4. **Government pays 40**, although nobody defaulted. The 10 left after debt service belongs to the company. If a lock-up rule (no payouts to owners below a set DSCR) is set at 1.20, that 10 stays trapped inside.

**Contract C: 90% debt guarantee.** A **debt guarantee** says that if the company cannot pay its lenders, government pays a stated share of what is missing.

1. Missing debt service is 30.
2. Government pays $0.90 \times 30 = 27$.
3. Lenders lose the other 3. Sponsors receive nothing.

The road and traffic are identical, yet government pays **0, 40 or 27**. Notice that B costs more than C because a revenue floor can protect owners as well as lenders.

#### Representational: the wall and the routes around it

In ch07.it01 you built *A Wall Around One Project*: the project company keeps its debts away from the sponsors. That wall was never built to protect the government.

```mermaid
flowchart LR
  subgraph W["Wall around the project"]
    P["Project company<br/>loss starts here"]
  end
  P -->|first hit| S["Sponsors<br/>limited to money put in"]
  P -->|unpaid debt| L["Lenders"]
  P -->|Route 1: guarantee| G["Government and taxpayers"]
  P -->|Route 2: contract ends| G
  P -->|Route 3: service must continue| R["Renegotiation or rescue"]
  R --> G
  R --> U["Users<br/>higher tolls or longer contract"]
```

The next picture is a memory hook for those routes. A government's **balance sheet** is its list of what it owns and owes. Picture it as the **clean ledger** on a desk, showing no line for the **toll road** or the **hospital**. Yet a **guarantee cord**, a **termination cord** and a **rescue cord** run out of the window to them. When a project pulls, the cord drags an obligation back to the desk.

<!-- tapestry-visual:start id=ch08.it03.v1 -->
![A neat ledger on a desk with three tight cords running out of a window to a toll road and a hospital, labeled as guarantee, termination and rescue.](Attachments/ch08_it03_v1.jpg)
*A clean page does not mean no ties: losses can be pulled back along guarantee, termination and rescue routes.*
<!-- tapestry-visual:end id=ch08.it03.v1 -->

**What maps:** each cord is a way for a distant loss to reach public money. The tighter the promise, the harder the pull.

**Where the picture breaks:** real ties are not all visible cords. A guarantee or termination payment is a clause buried in a contract, and it pulls only when its conditions are met. A rescue may be written nowhere at all.

#### Abstract: the invariant rule

> **A contract cannot make a loss disappear. It can only decide where the loss lands.**

For any bad scenario, ask three questions in order:

1. What do **written guarantees** pay while the contract runs?
2. What does the **termination clause** pay if it ends, and what is government receiving in return?
3. If the company walked away, could government **let the service stop**? If not, what would it give up to keep it going?

### First-Principles Mechanism & Misconceptions

#### Why the routes exist

- **Lenders want protection.** A large loan backed by one uncertain road is risky. A guarantee or termination payment makes lenders willing to lend more, and more cheaply. The debt looks cheap partly because taxpayers stand behind it.
- **Sponsors have a floor.** Their loss usually stops at the money they put in, plus any further support they signed for. They keep the upside.
- **Government cannot always walk away.** An **essential service** is one the public cannot do without, such as water or emergency care.
- **Protected parties watch less.** A lender who will be repaid anyway has weaker reason to check how the company is run.

#### Misconception 1: "A PPP moves all project risk off the public balance sheet"

> [!question] Predict  
> A contract states: "The private company bears all construction and demand risk." Another clause says government repays 95% of the loans if the company fails. Where does a large failure land?

> [!check]- Answer & Why  
> Mostly on government. The broad sentence names who bears risk, but the guarantee names who **pays lenders**. Read every payment clause, not the summary.

**Refute.** London Underground's Metronet deal is a real case. Transport for London guaranteed 95 per cent of Metronet's borrowing. After the company failed, the transport department handed over £1.7 billion to honour that promise. [nao](https://www.nao.org.uk/report/the-department-for-transport-the-failure-of-metronet/)

That cash is not the same as the loss, because the public also had upgrade work to show for money spent. The National Audit Office, the UK's public spending auditor, put the direct loss at between £170m and £410m. A parliamentary committee concluded that the guarantee had undermined the expectation that lenders would keep close watch. [nile.tfl.gov.uk](https://nile.tfl.gov.uk/info-for/media/press-releases/2009/june/transport-for-london-welcomes-key-findings-of-national-audit-office-report-on-failure-of-metronet)[webtest.parliament.uk](https://webtest.parliament.uk/business/news/news-by-year/2010/03/committee-publishe-report-on-failure-of-metronet)

**Repair.** A PPP **can** move real risk to private parties. It moves only what survives the guarantees, the termination clause and the need to keep the service alive.

#### Misconception 2: "If the concession company defaults, the government owes nothing"

A **concession** is the contract giving the company the right to run the asset for a set period.

> [!question] Predict  
> Northgate's company defaults through its own failure. The loan is non-recourse and the road goes back to government. What does government owe the lenders?

> [!check]- Answer & Why  
> **You cannot tell yet.** Non-recourse limits what lenders can take from **sponsors**. It says nothing about what government promised. You need the termination clause.

**Refute, then repair.** **Termination compensation** is the payment set out for ending a contract early. Many contracts pay something even when the company is at fault, partly because government is taking over an asset that someone else financed.

Suppose debt outstanding is 760, sponsors put in 200, and no payouts have reached them. The clause pays **80% of outstanding debt** on company default. A valuer puts the road at 450.

| Party | Calculation | Loss |
| --- | --- | --- |
| Government | pays $0.80\times760=608$, receives road worth 450 | 158 |
| Lenders | owed 760, receive 608 | 152 |
| Sponsors | put in 200, receive 0 | 200 |
| **Total** | $(760+200)-450$ | **510** |

*Why check the total?* $158+152+200=510$. Every unit of loss has a home. Note also that the **payment** (608) differs from government's **loss** (158), because it got an asset back.

A guarantee has limits as a diagnosis too. If there is no promise and the service can stop or continue without public help, government may truly owe nothing.

#### Renegotiation and essential-service rescue

**Renegotiation** means changing the contract after signing. The change might be a cash subsidy, higher tolls, a longer contract or delayed investment. A **rescue** is public support to stop a needed service from collapsing, even where no clause requires it.

This happens often. Latin America's record from 1980 to 2000 is a warning: 55% of transport PPP contracts there were reopened, typically about three years after signing. Not every change is abusive, since no long contract foresees everything. [itf-oecd](https://www.itf-oecd.org/sites/default/files/docs/benitez-slides.pdf)

The danger is that a bidder **plans** on it.

#### Worked Example 2: the low bid

A government awards a road to whoever bids the **lowest toll**. Assume 30 million trips a year at either price. The company needs revenue of 150: operating cost 40, debt service 80, and 30 as the owners' required yearly return.

1. **Honest bidder:** required toll $=150/30=\$5.00$.
2. **Strategic bidder:** bids $4.00. Revenue is $30\times4=120$. After costs and debt, owners get $120-40-80=0$.
3. **It wins**, because $4.00 beats $5.00.
4. **Year 3:** it says the road is "not viable" and asks for $5.50. Revenue becomes 165 and owners get 45, which is 15 above requirement, making up earlier shortfalls over time.
5. **Government's choice:** agree, or face default, a termination payment and disruption.

*Why does this work?* Before signing, rivals keep the bidder in check. After signing, government faces **one** company that already holds the road. The auction rewarded the best renegotiator, not necessarily the best builder.

**Defences:** reverse-solve each bid for the traffic and cost it needs; decide in advance that the company can fail while lenders step in and keep the road open; and set strict rules for reopening the toll.

#### Faded Example: your turn

> [!question] Eastbay Water  
> A water plant has a revenue floor of 200. Actual revenue is 170, operating cost 90, debt service 100.  
> **Step 1 (given):** top-up $=\text{MAX}(0,200-170)=30$.  
> **Step 2:** find cash available for debt service and the DSCR.
>
> Later the company defaults. Debt outstanding is 600 and owners' money in is 150, with no payouts received. The clause pays 70% of debt. The plant is worth 350.  
> **Step 3:** find government's payment and its net loss.  
> **Step 4:** find the other losses and check the total.

> [!check]- Answer & Why  
> **Step 2:** cash $=170+30-90=110$; DSCR $=110/100=1.10$. The top-up counts as cash coming in, which hides weak demand.  
> **Step 3:** payment $=0.70\times600=420$; net loss $=420-350=70$. Subtract the plant because government receives it.  
> **Step 4:** lenders lose $600-420=180$; owners lose 150. Total $=70+180+150=400$, which equals $(600+150)-350$. The loss is fully placed.
>
> This 70 is the loss at termination only. Top-ups already paid are additional public money.

### Contrasting Cases

**Spain's Madrid-area and other toll roads (termination route).** By 2013, nine out of the fourteen toll highways awarded from 1999 to 2006 had sought bankruptcy. A legal backstop left the state answering for land expropriation and construction costs, net of depreciation (wear already charged). The amounts have been fought over for years, including a Supreme Court order to recalculate them. [riubu.ubu.es +2](https://riubu.ubu.es/refworks/handle/10259/6869)

**UK hospitals after Carillion (service route).** Carillion, the builder of two PPP hospitals, collapsed in 2018. Private backers took a heavy hit: investors and insurers were expected to lose at least £603m. Yet the public did not escape. Both hospitals faced several years of delay, and the health department paid £42 million to end the Liverpool contract. These figures come from a 2020 audit, so later costs may differ. [constructionmanagement +2](https://constructionmanagement.co.uk/investors-and-insurers-lose-603m-carillion-pfi-hos/)

**Non-example (invented): a private car park.** Demand disappoints. There is no guarantee or termination payment, and plenty of other parking exists. Lenders take it over and sell at a loss. Government pays nothing.

| Case | What pulled, if anything | Did private parties lose? | Lesson |
| --- | --- | --- | --- |
| Metronet | 95% debt guarantee | Yes, though lenders were largely protected | A guarantee can carry most of the debt risk back |
| Spanish toll roads | Termination backstop | Yes | Default does not end public exposure |
| Carillion hospitals | Need to finish hospitals | Yes, heavily | Transfer can work partly while public harm remains |
| Car park | Nothing | Yes | Risk **can** stay private |

**Boundary:** a guarantee is not automatically bad. It may make sense where government controls the risk, for instance a promise about building a competing free road. It should also lower the price government pays, since the private side is carrying less.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A project loan is non-recourse. Explain why taxpayers can still bear a loss, naming three routes.

> [!check]- Answer & Why  
> Non-recourse limits lenders' claims against the sponsors. It does not cancel government's own promises or its duty to keep services running. The routes are (1) revenue or debt guarantees, (2) termination compensation, and (3) renegotiation or rescue.

> [!question] 2. Discrimination  
> Name the route in each:  
> a) Government pays the gap whenever traffic falls below a floor.  
> b) Government repays all outstanding debt when the contract is cancelled.  
> c) With no clause requiring it, a ministry sends cash so a hospital stays open.  
> d) A contractor on a fixed price absorbs a cost overrun.

> [!check]- Answer & Why  
> a) **Revenue guarantee:** the trigger is low revenue while the contract runs.  
> b) **Termination compensation:** the trigger is the contract ending, even though the amount is tied to debt.  
> c) **Essential-service rescue:** need, not a clause, drives the payment.  
> d) **None:** the loss stayed private. This holds only while the contractor can afford to absorb it.

> [!question] 3. Novel transfer  
> A minister says of a new airport rail link: "All risk is private. We give no revenue or debt guarantees." The contract repays all outstanding debt on termination **for any reason**. It is the only rail link to the airport. The winning fare is 40% below the next two bids. Diagnose the deal and name one change.

> [!check]- Answer & Why
>
> - **The termination clause works like lender protection:** company failure still repays the debt, so lenders have weak reason to challenge forecasts or watch performance. "No guarantees" is misleading.
> - **The only rail link** may be politically impossible to close, which strengthens the company's hand in renegotiation.
> - **The very low fare** is a warning, not proof. Reverse-solve for the ridership and costs it requires, then compare them with similar past projects.
>
> A useful change: pay less than full debt when the company is at fault, so lenders have money at risk. Expect dearer or smaller loans in return.

> [!question] 4. Spiral link  
> Return to the wall around one project and the toll road that came back. Whom does the wall protect? When reviewing a returned toll road, what would you read first?

> [!check]- Answer & Why  
> The wall mainly protects the **sponsors' other assets** from the project's lenders (and keeps the project's cash separate from the sponsors' troubles). It does not protect government from its own contract.
>
> Read the **guarantee and termination clauses** first, because they state what must be paid. Then ask whether the road could be allowed to fail, and what the winning bid assumed.

### Retention Anchors

**Primitives**

- **Revenue guarantee:** government tops up revenue below a floor.
- **Debt guarantee:** government covers a stated share of what lenders are not paid.
- **Termination compensation:** a payment when the contract ends early. Net it against the asset received.
- **Renegotiation or rescue:** the deal changes, or public support arrives, to keep a service going.

**Causal edges**

- Stronger lender protection → easier borrowing → weaker lender oversight.
- Essential service → government finds it hard to walk away → company gains bargaining power.
- Lowest-bid auction + easy renegotiation → reward for unrealistic bids.
- A loss → sponsors, lenders, taxpayers or users. It does not vanish.

**Refuted**

- ~~A PPP moves all project risk off the public balance sheet.~~ Guarantees, termination clauses and rescues can bring it back.
- ~~If the company defaults, government owes nothing.~~ Check the termination clause and whether the service must continue.
