## Why an Agency Is Not a Firm

### Advance Organizer

You can already trace a problem through a principal (the one giving a task) and an agent (the one doing it). You also know two ways control slips:

- **What you don't measure withers:** when only part of a job is measured and rewarded, effort moves to that part.
- **Many bosses, more slack:** when several principals want different things, the agent gains room to choose.

This unit explains why both problems tend to bite hard in **public agencies**. It also gives you a test for a popular reform idea: *"Run it like a business."*

> [!question] Entry Prediction  
> An invented case. The only driving-licence office in a district has long queues. A reformer says: "Run it like a business. Pay the manager a bonus for every licence issued."
>
> Write down **two** things you expect to happen.

> [!check]- Answer & Why  
> Likely results: more licences and perhaps shorter queues, but also quicker eye tests and document checks, and slow handling of complicated files.
>
> **Why:** the bonus counts licences issued. It does not count whether the right people received them. Effort moves toward the count. A shop also wants more sales, but the rest of this unit shows what a shop has that keeps that wish in check.

### Intuition to Formalism

#### Concrete: two counters, two queues

A **coffee shop** has one owner. Money goes into the **till** (the cash drawer). If the coffee is bad, customers walk next door.

A **licensing office** has a thick rulebook. A transport ministry, a budget committee, auditors and courts can all check or direct it. These are its **overseers**. Applicants who dislike the service have no other office to try.

<!-- tapestry-visual:start id=ch05.it02.v1 -->
![Left, a coffee shop with a single owner, a cash till and a second cafe next door. Right, a licensing office with a thick rulebook, several officials watching from above, and a long queue with no other office nearby.](Attachments/ch05_it02_v1.webp)
*Both counters serve a line of people. Compare what each manager can see, change and lose.*
<!-- tapestry-visual:end id=ch05.it02.v1 -->

> [!question] Spot the missing levers  
> Using **Till**, **Cafe next door** and **One owner**, name what the office manager lacks.

> [!check]- Answer & Why
>
> - **Till:** the office may collect a fee, but a fee fixed by law does not rise or fall with how much people value the service. Money left over does not show that the office did well.
> - **Cafe next door:** applicants cannot leave, so bad service does not cost the office its customers.
> - **One owner:** no single person decides what "success" means. Several overseers can each ask for something different.
>
> **Why it matters:** each missing item is a way the coffee shop finds out it is failing, or decides what to do about it.

#### Representational: where the loop breaks

```mermaid
flowchart TB
  subgraph Shop["Coffee shop: one connected loop"]
    A["Customer chooses and pays"] --> B["Till shows gain or loss"]
    B --> C["Owner changes the service"]
    C --> A
    D["Unhappy customer leaves"] --> B
  end
  subgraph Office["Licensing office: signals do not join up"]
    E["Unhappy applicant cannot leave"] --> F["Complains or appeals"]
    F --> G["Several overseers respond"]
    G --> H["Manager balances loose goals and rules"]
    I["Fee fixed by law"] -. "says little about value" .-> H
  end
```

In the shop, failure reaches the owner through the money. In the office, it has to travel through complaints, appeals, inspections and politics. These are slower, and they may point in different directions.

#### Abstract: the four-question test

Ask what plays the role of each item. A **stand-in** is whatever does that job instead.

| Question | What it does in a firm | If nothing does the job | Concept |
| --- | --- | --- | --- |
| What is the **price**? | Shows what buyers will give up to get the service | Queues and rules decide who gets served, and demand says less about value | **Missing profit signal** |
| What is the **profit** (money left after costs)? | Shows whether the work brings in more than it uses up | Managers reach for a substitute number | **Missing profit signal** |
| Can the customer **exit** (leave)? | Makes bad service costly to the provider | Failure can continue without losing anyone | **Captive clientele** |
| Is there a **single owner**? | Settles what counts as success | Aims pile up, loosely worded | **Multiple vague goals** |

**The invariant rule:** a business method works to the extent that the thing it depends on exists. Before importing the method, name the stand-in and ask what it misses.

A fourth concept completes the picture. **Fairness and process obligations** are duties about *how* the work is done: treat like cases alike, give reasons, keep records, allow appeals and account for public money.

#### Worked example: probation in England and Wales

**Probation** means supervising offenders in the community, either instead of prison or after it. **Reoffending** means committing a new offence.

In a reform begun in 2013, the government broke up 35 local probation trusts. Lower and medium risk cases went to 21 new Community Rehabilitation Companies, and higher risk cases to a public national service. The companies passed mostly into private hands in 2015, and part of their pay was meant to depend on results. [nao](https://www.nao.org.uk/wp-content/uploads/2019/02/Transforming-Rehabilitation-Progress-review-Summary.pdf)

**Step 1. Price.** The person supervised pays nothing and chooses nothing. The government pays. Company income depended heavily on how many cases arrived, and two years in, the numbers were 16% to 48% below what had been expected.  
*Why this step:* it shows the money was tracking case numbers, which say little about the quality of supervision. [nao](https://www.nao.org.uk/wp-content/uploads/2019/02/Transforming-Rehabilitation-Progress-review-Summary.pdf)

**Step 2. Profit.** A company can make a profit without that profit showing public value. The stand-in was payment for less reoffending. But the auditors found it a poor fit: reoffending results take two years to arrive, and housing, jobs and drug services also shape them.  
*Why this step:* a slow, muddy signal cannot steer daily decisions. Cutting costs pays off much sooner. The chief inspector reported that some people were supervised by little more than a phone call about every six weeks. [nao](https://www.nao.org.uk/wp-content/uploads/2019/02/Transforming-Rehabilitation-Progress-review-Summary.pdf)[justiceinspectorates](https://justiceinspectorates.gov.uk/hmiprobation/?p=6938)

**Step 3. Exit.** Offenders could not switch provider. The government could end the contracts, but at a price. Ending them early was part of at least £467 million in extra cost.  
*Why this step:* exit can be blocked for the buyer too. [nao](https://www.nao.org.uk/wp-content/uploads/2019/02/Transforming-Rehabilitation-Progress-review-Summary.pdf)

**Step 4. Owner.** The service's aim includes both keeping the public safe and cutting reoffending, while also carrying out court sentences.  
*Why this step:* "safe" and "rehabilitated" do not convert into one number. [committees.parliament.uk](https://committees.parliament.uk/oralevidence/16853/html/)

**Result.** Only 6 of the 21 companies cut reoffending by a statistically reliable amount (more than chance would easily explain). The contracts were ended early, and the service was reunited in public hands in June 2021. [nao](https://www.nao.org.uk/wp-content/uploads/2019/02/Transforming-Rehabilitation-Progress-review-Summary.pdf)[nao](https://www.nao.org.uk/reports/building-an-effective-and-%20resilient-probation-service/)

**Boundary.** Public ownership did not by itself solve the problem. Auditors reported in 2025 that results had worsened since reunification, alongside serious staff shortages and heavy workloads. The test is not "public good, private bad." [nao](https://www.nao.org.uk/reports/building-an-effective-and-%20resilient-probation-service/)

#### Faded example: your turn

An invented reform: a national passport office is split into regional units. Applicants may apply to any unit. Each unit earns a bonus for every passport issued within 10 days.

**Step 1 (done for you). Price:** the passport fee is fixed by law. It does not tell a unit which work applicants value most.

> [!question] Step 2. What stands in for profit, and what does it miss?

> [!check]- Answer & Why  
> The stand-in is the count of passports issued within 10 days. It misses correctness, fraud checks and the fate of files already past 10 days.
>
> **Why:** once a file is late, finishing it earns no bonus, so it may wait behind fresh, easy ones. This is threshold bunching plus unmeasured output.

> [!question] Step 3. Do applicants now have exit?

> [!check]- Answer & Why  
> Only partly. They can choose a unit, but they cannot choose to go without the passport system if they need to travel abroad.
>
> **Why:** choice among units may reward speed. It may also lead units to favour simple applicants (cream-skimming).

> [!question] Step 4. Who is the single owner, and what duties limit the managers?

> [!check]- Answer & Why  
> There is still no single owner in the shop sense: ministers, lawmakers, auditors and courts may want speed, security, low cost and equal access. Managers must treat applicants equally, protect personal data and justify refusals.
>
> **Why:** a unit cannot drop a hard applicant the way a shop might drop an unprofitable product.

### First-Principles Mechanism & Misconceptions

#### Why the four features arise

1. **Missing profit signal.** Many public services are free, or priced by law, so that access does not depend only on ability to pay. The choice has a cost: payment no longer reports what is worth doing.
2. **Captive clientele.** This means the people served cannot take their business elsewhere, and sometimes cannot refuse service at all, like a prisoner or a taxpayer. Their dissatisfaction does not automatically shrink the agency's income.
3. **Multiple vague goals.** Lawmakers who disagree can still agree on broad words like "safety" or "service." The wording helps a law pass and leaves the trade-offs to the agency. This differs from conflicting mandates: even one principal's goal can be too loose to check.
4. **Fairness and process obligations.** An agency uses public money and legal power over people. Rules limit favouritism and let someone check a decision afterwards.

Together these produce a chain: no clean signal → overseers control **steps** (which they can see) more than **results** (which they struggle to see) → more forms and checks.

#### Misconception 1: "Public agencies can be managed like private firms"

> [!question] Predict  
> Would hiring a brilliant company executive to run the licensing office remove the four features?

> [!check]- Answer & Why  
> **Refute:** no. The executive would still face a fee fixed by law, applicants with nowhere else to go, several overseers and legal duties. Better skills can improve queues and booking systems, but they cannot create a price or an owner.
>
> **Repair:** separate tasks from the whole. Borrow a business method where its ingredient exists, such as timing how long each counter step takes. Do not assume that a method built around profit will work where profit reports nothing.
>
> This is also why "they just don't know better" is often a weak explanation. If a fully informed manager would face the same signals, look at incentives and constraints.

#### Misconception 2: "Red tape exists only because bureaucrats like paperwork"

**Red tape** means forms, steps and checks that slow a task down.

> [!question] Predict  
> The office demands a written reason for every refused licence. A reformer deletes the rule to save time. Who loses something?

> [!check]- Answer & Why  
> **Refute:** the refused applicant loses the information needed to appeal. A court or auditor loses a way to spot favouritism or bribes. The clerk's liking for paper is not needed to explain the rule.
>
> **Repair:** for each rule ask: *What does it protect? Who asked for it? Is there a cheaper way to protect the same thing?* Some red tape really is waste, such as duplicate or outdated forms. The mistake is the word **only**.

### Contrasting Cases

| Test | City swimming pool | Child protection service | **Non-example:** private water company, sole supplier in town |
| --- | --- | --- | --- |
| Price | Ticket price, possibly reduced by the city | None paid by the child | Set or limited by a government body |
| Profit signal | Partial | Missing | Profit exists, but is a weak guide to what users value |
| Exit | Other pools or gyms may exist | Family cannot shop around | Households cannot switch pipes |
| Goals | Fairly clear, plus cheap access | Child safety and keeping families together | Profit, within legal water standards |
| Sensible approach | Many business methods travel well | Case review, fair process and paired measures | Outside checks on quality are still needed |

The pool is public but fairly shop-like. The water company is private but has a captive clientele. **The label "public" or "private" does not settle the question. The working levers do.**

These ratings describe typical versions of each service. A real case needs its own check.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, write the four questions of the test. Then explain why a bonus per case can backfire in an agency.

> [!check]- Answer & Why  
> The questions: What plays the role of price? Of profit? Of customer exit? Of a single owner?
>
> A bonus per case is a proxy measure standing in for profit. It rewards volume and not the unmeasured parts of the job. Staff may skip careful checks or avoid hard cases. With captive clients, poor service may not reduce the count, so the number can look good while the work gets worse.

> [!question] 2. Discrimination  
> A benefits office requires (a) a written reason and a right of appeal for each refusal, and (b) the same home address typed by hand on three forms read by the same clerk. Which would you examine first for removal?

> [!check]- Answer & Why  
> Examine **(b)** first. It appears to add no extra protection, although you should confirm that no law or separate check relies on it. Rule **(a)** serves fairness and process obligations: it lets a person challenge a decision they cannot escape by going elsewhere.

> [!question] 3. Novel transfer  
> A food safety office is told to "treat customers like a business would." Inspectors will be rated by satisfaction scores from the restaurants they inspect. Diagnose the reform.

> [!check]- Answer & Why  
> The word "customer" hides a problem. Restaurants receive the visit, but diners are the ones the inspection protects.
>
> - **Price and profit:** satisfaction scores are standing in for them, and they measure the wrong group's approval.
> - **Exit:** a restaurant cannot choose to skip inspection, and diners cannot easily judge a kitchen they never see.
> - **Owner:** health protection, fair treatment of businesses and local economic aims may pull apart.
> - **Prediction:** inspectors may go easy to protect their scores.
> - **Repair:** keep courtesy and clear explanations as standards, but add random audits and repeat inspections of the same kitchens to check accuracy.

> [!question] 4. Spiral link  
> A lawmaker responds to a vague agency goal by adding one sharp target and two new oversight committees with different priorities. Why might control get worse?

> [!check]- Answer & Why  
> The sharp target draws effort away from unmeasured work (what you don't measure withers). The extra committees add principals whose demands may clash, which can widen the agency's discretion zone (many bosses, more slack). The agency may hit the target while choosing for itself which other demands to satisfy.
>
> This is a risk, not a certainty. Committees that agree, or that check different kinds of failure, could improve oversight.

### Retention Anchors

**Primitives**

- **Missing profit signal:** no price-and-profit reading that reliably shows whether work is worth its cost.
- **Captive clientele:** people served who cannot take their business elsewhere.
- **Multiple vague goals:** several loosely worded aims with no agreed way to trade them off.
- **Fairness and process obligations:** duties governing how decisions are made and checked.

**Causal edges**

- No profit signal → substitute measures → risk of effort moving to what is counted.
- No exit → failure costs the provider less → other feedback is needed.
- Vague goals and several overseers → more room for the agency to choose.
- Legal power and public money → process duties → some necessary paperwork.

**Refuted misconceptions**

- "Manage it like a firm." First check which of the firm's levers exist.
- "Red tape is only paperwork love." First ask what the rule protects.

**One line to keep:** *Price, profit, exit, owner: name each stand-in, then find what it misses.*
