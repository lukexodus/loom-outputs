## The Broke Contractor: When Liability Fails to Bite

Benny digs drainage trenches beside other people's houses. Sometimes a trench wall gives way and a neighbor's house wall cracks or falls. The town's law says an excavator **must pay for that harm, careful or not**.

Benny owns very little that a court could take and sell. The excavator outside is rented: he has a right to *use* it but no right to *sell* it, so it cannot be taken to pay his debts. Ownership is a set of separate rights, and a court can reach only what Benny actually holds.

The law says Benny pays. Can it make him?

### Advance Organizer

**Where this fits:** You have asked what reasonable care requires and when someone pays even without fault. This unit asks how much of that bill **actually lands on the person deciding whether to be careful**.

**What you already have:**

- **Risk as counting:** "4 in 100 jobs" lets you turn a chance into an average cost per job.
- **Law on paper vs law in action:** what a rule says and what happens can differ.
- **The fully covered rental car:** protection can change how careful someone is.
- **Strict liability:** the injurer pays for harm caused, even after taking care.

**The problem it solves:** A rule can be well drafted and correctly applied, yet give an injurer little reason to prevent harm.

> [!question] Entry Prediction  
> Each trench job carries a risk of collapse that does $100,000 of harm. **Shoring** (temporary supports that hold the trench walls up) costs $1,200 per job and cuts the chance of collapse from 4 in 100 to 1 in 100. Benny has $10,000 that a court could take.
>
> 1. Will the liability rule lead him to shore?
> 2. Would raising the damages he owes to $200,000 change your answer?

> [!check]- Answer & Why
>
> 1. **Probably not, if money is his only concern.** He can never pay more than $10,000 per collapse, so shoring saves him far less than it costs.
> 2. **No.** A bigger number on a court order does not put more money in Benny's account.
>
> The rule sets a price on harm, but Benny faces only the part of the price he can pay.

### Intuition to Formalism

#### Step 1: Concrete, counted over 100 jobs

The numbers are invented for teaching. Assume every harmed neighbor sues and wins.

| Over 100 jobs | No shoring | Shoring |
| --- | --- | --- |
| Collapses | 4 | 1 |
| Harm to neighbors | $400,000 | $100,000 |
| Cost of shoring | $0 | $120,000 |
| **Harm plus shoring (everyone's cost)** | **$400,000** | **$220,000** |
| Benny pays in damages (at most $10,000 each) | $40,000 | $10,000 |
| **Benny's own cost** | **$40,000** | **$130,000** |

Read the two bold rows. Counting everyone, shoring is much cheaper. Counting only Benny, skipping it is much cheaper.

#### Worked example, step by step

**1. Find the full expected harm per job.** Without shoring it is $0.04 \times 100{,}000 = 4{,}000$. With shoring it is $0.01 \times 100{,}000 = 1{,}000$. *Why:* this is the average harm each job puts on neighbors.

**2. Ask what reasonable care requires.** Shoring costs 1,200 and prevents 3,000 of expected harm, so a careful person shores. *Why:* this is the barge test, comparing the burden of precaution with the harm it prevents.

**3. Find what Benny can pay per collapse.** It is the smaller of the harm (100,000) and his reachable money (10,000), so 10,000. *Why:* a **judgment** (a court's order to pay) cannot collect money that is not there.

**4. Compare from Benny's side.** His expected payment falls from $0.04 \times 10{,}000 = 400$ to $0.01 \times 10{,}000 = 100$. He would spend 1,200 to save 300. *Why:* his choice turns on what changes for **him**.

**5. State how much of the harm reaches him.** Without shoring, $400 / 4{,}000 = 10\%$.

**6. Check how much work he takes on.** Suppose a job is worth $1,500 to Benny and his customer together, before counting shoring or harm.

- Paying in full, with shoring, the job costs $1{,}200 + 1{,}000 = 2{,}200$. It should be turned down.
- Benny, unshored, expects to pay only 400. He takes it.

So we predict **too little care** (no shoring) and **too much activity** (jobs that cost more than they are worth).

#### Step 2: Representational, where the price leaks away

```mermaid
flowchart TD
    A["Collapse causes harm"] --> B{"Claim brought and won?"}
    B -- "No" --> C["Victim bears the loss"]
    B -- "Yes" --> D{"Insurance covers it?"}
    D -- "No" --> E["Injurer pays only what can be collected<br/>Victim bears the rest"]
    D -- "Yes" --> F["Insurer pays up to the policy limit"]
    F --> G{"Does the injurer's own cost<br/>depend on how careful he is?"}
    G -- "Yes" --> H["Money reason for care survives"]
    G -- "No" --> I["Money reason for care is lost"]
```

The diagram shows three ideas:

- **Judgment-proof defendant:** an injurer who cannot pay the full amount a court would order. (A *defendant* is the person being sued.)
- **Claims never brought:** harm for which the victim never sues, so the injurer pays nothing.
- **Liability insurance effects:** *liability insurance* pays what you owe to others. It changes who pays, and it can weaken **or** strengthen the reason to be careful.

#### Why claims go missing

A victim may not realize someone caused the harm, may not know who, may lack proof, may not want a fight with a neighbor, or may miss the time limit for suing. Suing also costs money.

Suppose Benny's neighbor would pay $8,000 in lawyer and engineer fees, and wins 7 cases in 10. All she can collect is $10,000, so her expected recovery is $0.7 \times 10{,}000 = 7{,}000$. That is less than 8,000, so she does not sue, even though her loss is $100,000.

One problem feeds the other: **a defendant who cannot pay is often not worth suing.**

#### Step 3: The abstract rule

With no insurance:

$$
\text{Own expected payment} = P \times s \times \min(L, A)
$$

- $P$ is the chance of the accident.
- $s$ is the share of such accidents that end with the injurer being made to pay. To keep it simple, a claim either succeeds and collects what it can, or yields nothing.
- $L$ is the size of the loss.
- $A$ is the money that can be collected from the injurer.
- $\min(L, A)$ means "whichever is smaller."

The share of expected harm the injurer expects to pay is:

$$
\text{Paid share} = s \times \frac{\min(L, A)}{L}
$$

**Invariant:** A liability rule moves behavior only through the cost the chooser expects to bear, and only if that cost **changes with the choice**. When the paid share is far below 100%, expect too little care, too much activity, or both.

This simple version treats the injurer as caring only about average money cost, and leaves out his own legal fees.

#### Your turn: a faded example

> [!question] Complete steps 2 to 4  
> A small firm fumigates buildings (fills them with pest-killing gas) and is strictly liable for harm. A leak does $300,000 of harm. A $1,500 sealing check cuts the leak chance from 2 in 100 jobs to 1 in 100. Only half of leaks end in a paid claim, and the firm has $60,000 that can be collected. A job is worth $4,000 before counting the check or any harm.
>
> **Step 1 (done):** Full expected harm is $6,000 without the check and $3,000 with it. The check is reasonable, since $1{,}500 < 3{,}000$.
>
> **Step 2:** What is the firm's own expected payment with and without the check?  
> **Step 3:** Will it do the check? What is its paid share?  
> **Step 4:** Will it take a job it should refuse?

> [!check]- Answer & Why  
> **Step 2:** Without: $0.02 \times 0.5 \times 60{,}000 = 600$. With: $0.01 \times 0.5 \times 60{,}000 = 300$.
>
> **Step 3:** No. It would spend 1,500 to save 300. The paid share is $600 / 6{,}000 = 10\%$. Missing claims and limited money **multiply**: $0.5 \times 0.2 = 0.1$.
>
> **Step 4:** Yes. With the check, the full cost is $1{,}500 + 3{,}000 = 4{,}500$, more than the job's $4,000. The firm skips the check, expects to pay 600, and sees a gain of 3,400.

### First-Principles Mechanism & Misconceptions

#### Why it happens

Liability works **after** harm, but care is chosen **before** it. The link between them is the injurer's expectation: "If I skip this step, what extra will it cost me?" Anything that shrinks that extra cost weakens the link.

#### Misconception 1: "The rule is on the books, so it deters"

To *deter* means to discourage. A natural repair for a weak rule is to make it stricter.

> [!question] Predict  
> Now give Benny $35,000. Compare two rules:
>
> - **Negligence:** he pays only if he failed to take reasonable care.
> - **Strict liability:** he pays even if he shored.
>
> Assume every claim is brought, courts judge care correctly, and a careless Benny pays for any collapse. Under which rule will he shore?

> [!check]- Answer & Why  
> **Only under negligence.**
>
| Benny's expected cost per job | No shoring | Shoring | He chooses |
| --- | --- | --- | --- |
| Negligence | $0.04 \times 35{,}000 = 1{,}400$ | $1{,}200 + 0 = 1{,}200$ | Shore |
| Strict liability | $1{,}400$ | $1{,}200 + 350 = 1{,}550$ | Skip |
>
> **Refute:** The "stricter" rule produces *less* care here.
>
> **Why:** Under negligence, shoring removes his **whole** expected bill (1,400). Under strict liability, it removes only **part** of it (1,050), because he still pays for the collapses that happen anyway.
>
> **Repair:** Do not ask how harsh the rule sounds. Ask how much the chooser's expected cost **changes** when he takes care.
>
> **Limits:** With only $10,000, neither rule gets him to shore. A real court might also charge a careless Benny only for harm that shoring would have prevented (the but-for cause test), which would weaken the negligence result.

#### Misconception 2: "Insurance always makes people careless"

> [!question] Predict  
> The town now requires Benny to insure each job for the full harm. The insurer inspects the trench. The **premium** (price of insurance) is $1,000 if it is shored and $4,000 if not. Benny no longer pays damages himself. Will he be more or less careful than with no insurance?

> [!check]- Answer & Why  
> **More careful.** Unshored, the job costs him 4,000. Shored, it costs $1{,}200 + 1{,}000 = 2{,}200$. He shores, and he also turns down the job worth only $1,500.
>
> **Refute:** Insurance here creates a money reason for care that Benny's thin wallet could not.
>
> **Repair:** The harm that might arrive later, which he could not pay, has become a price he **must pay now** to work, and that price changes with his conduct.

The rental car lesson still holds under some conditions:

|  | Insurer does **not** respond to care | Insurer **does** respond (inspection, price, deductible, refusing cover) |
| --- | --- | --- |
| **Injurer could pay in full** | Care tends to fall (moral hazard) | Care can be largely kept |
| **Injurer is judgment-proof** | Care stays low, but victims who claim get paid | Care can rise |

Three boundary conditions matter:

- **A flat price is not useless.** A flat $4,000 *per job* gives no reason to shore, but it does stop Benny taking the $1,500 job. A flat *yearly* fee would not even do that.
- **Voluntary cover may never be bought.** Unshored and uninsured, Benny expects to lose $400 per job. He has little reason to pay $1,000 or more to protect the little he has.
- **Watching costs money.** Insurers cannot check everything, so real premiums may track conduct only roughly.

#### What this does not show

A low paid share does **not** prove someone will be careless. Fear for their own safety, reputation, repeat customers, criminal law and conscience can all still matter. The paid share tells you how much **liability by itself** contributes. A cheap enough precaution can also survive a weak rule: if shoring cost $200, Benny's $300 saving would justify it.

### Contrasting Cases

| Case | Can pay? | Claim likely? | Diagnosis |
| --- | --- | --- | --- |
| **A.** Benny cracks a house wall: $100,000 harm, $10,000 reachable | No | Doubtful, given the cost of suing | Judgment-proof |
| **B.** A wealthy clinic makes an error; the patient believes the illness caused the harm | Yes | No, the patient sees nothing to sue over | Claim never brought |
| **C.** An insured delivery firm's premium rises after each at-fault crash, and it pays a deductible | Yes, with cover | Yes, a visible crash | Liability still bites to a useful degree |
| **Non-example of judgment-proof:** Benny breaks a $2,000 fence; suing costs $8,000 | Yes, $10,000 covers it | No, not worth suing | Claim never brought, although he **can** pay |

"Judgment-proof" is therefore a comparison between **this loss** and **this injurer's reachable money**. It can also be a matter of degree, since some legal systems let a winner collect from later earnings, within limits.

Case B has a real-world counterpart. In a study of New York hospital records from 1984, researchers identified 280 patients injured by medical negligence, and only 8 of them had filed a claim (Localio and colleagues, 1991). This is one older study in one state, so do not treat the rate as universal. The count alone also does not say why each patient did not sue.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A lawmaker raises the damages for Benny's kind of collapse to $1,000,000. Benny still has $10,000. What happens to his incentive to shore, and why?

> [!check]- Answer & Why  
> **Nothing changes.** $\min(1{,}000{,}000,\ 10{,}000)$ is still 10,000, so shoring still saves him only 300. A larger award matters to the injurer only if some of the increase can be collected. It might matter a great deal to a contractor with more money.

> [!question] 2. Discrimination  
> Name the main problem in each.
>
> - (a) A painter with $3,000 starts a fire causing $80,000 of harm.
> - (b) A large plumbing firm causes $900 of water damage; suing would cost the tenant $2,500.
> - (c) A well-funded courier buys cover at a fixed yearly price with no deductible and no checks, and its drivers grow sloppy.

> [!check]- Answer & Why
>
> - (a) **Judgment-proof:** the loss far exceeds what can be collected.
> - (b) **Claim never brought:** the firm can pay, but suing costs more than it returns.
> - (c) **Insurance effect (moral hazard):** the firm could have paid, and the cover removed its own stake. This assumes no other pressure, such as losing customers, keeps drivers careful.

> [!question] 3. Novel transfer: a contract clause  
> A homeowner hires Benny. The contract says: "Contractor shall indemnify Owner against all claims arising from excavation work." (Benny promises to cover those claims.) Assume local law lets the neighbor recover the full $100,000 from the homeowner.
>
> Who really bears the risk? Propose one fix and name a new gap it could open.

> [!check]- Answer & Why  
> **Risk:** On paper, Benny bears it all. In practice he can cover $10,000, so the homeowner is left with $90,000 if the neighbor claims the full amount from her. The promise between owner and contractor does not reduce the neighbor's claim.
>
> **Behavior:** Benny's reachable money has not grown, so the clause gives him no stronger reason to shore.
>
> **Fix:** Require, before digging starts, proof of liability insurance that covers excavation and protects the homeowner, with a price or conditions tied to shoring.
>
> **New gaps:** The policy may lapse mid-job, have a limit below the loss, or exclude unshored trenches. That last exclusion could leave the homeowner exposed exactly when Benny is careless.

> [!question] 4. Spiral link  
> The barge test says Benny should shore. The liability rule says he must pay. Using *law on paper vs law in action*, explain why the trench may still be unshored. Then say how a required policy with a flat price resembles the fully covered rental car.

> [!check]- Answer & Why  
> **Paper vs action:** The test tells us what care is reasonable, and the rule tells us who owes money. Neither guarantees that a claim is brought or that money can be collected. Benny decides using the bill he expects to actually pay.
>
> **Rental car:** With a flat price and full cover, shoring changes neither Benny's premium nor his damages bill, so protection removes his money reason for care. The difference is that Benny's reason was already weak before insurance, and the policy does get money to neighbors who claim.

### Retention Anchors

**Primitives**

- **Judgment-proof defendant:** cannot pay the full loss.
- **Claim never brought:** the harm happens, but no one seeks payment.
- **Liability insurance:** moves the bill to an insurer; its terms decide what incentive remains.
- **Paid share:** the fraction of expected harm the injurer expects to bear.

**Causal edges**

- Less reachable money → smaller expected payment → weaker reason for care.
- Costly or unnoticed claims → fewer payments → weaker reason for care.
- Low paid share → too little care and/or too much activity.
- Insurance cost that tracks conduct → care can be kept or restored.

**Refuted**

- ~~A rule on the books deters by itself.~~ Its cost must reach the chooser and change with the choice.
- ~~A stricter rule always gets more care.~~ For an injurer with limited money, strict liability can yield less than negligence.
- ~~Insurance always makes people careless.~~ It depends on what they could pay before and how the insurer responds to their conduct.

**One question to carry forward:** *If this person skips the precaution, how much more do they really expect to pay?* When the answer is "almost nothing," the next problem is which tool could act **before** the harm happens.
