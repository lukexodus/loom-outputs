## The Non-Refundable Deposit: Penalties, Unfair Terms, and Bluff Clauses

### Advance Organizer

**Where you are:** Chapter 3 treats a contract as a machine for deciding who carries which risk. You have seen what a court orders when a promise is broken. Here the parties try to **write the remedy themselves, in advance**.

Three refreshers:

- **Law on paper vs. law in action:** what a rule says and what happens to people can differ.
- **Entire-agreement clause:** a signed paper can shut out promises made outside it.
- **Remedies for breach:** a court can order money, often enough to give you what the kept promise would have (expectation damages), or sometimes order delivery itself.

**Problem solved:** given a harsh clause, you will judge whether a court would **enforce, reduce, or strike** it, and then what it does to people who never go to court.

**Scope:** the main rules here are Philippine, with England as a contrast. Other places differ. This is teaching material, not legal advice.

> [!question] Entry Prediction  
> You book an events venue for ₱80,000 and pay a ₱40,000 "non-refundable deposit." You cancel eight months early. Within a week the venue books the same date at the same price. It spent ₱2,000 on your booking.
>
> 1. If you sue, will the venue keep all ₱40,000?
> 2. Of 100 customers in your position, do most get money back?

> [!check]- Answer & Why
>
> 1. **Probably not all of it.** The sum is far above the harm, so a court has grounds to cut it. It need not cut it all the way to ₱2,000.
> 2. **Probably not.** Most may read "non-refundable," believe it, and never ask. This is a prediction, not a measured figure for venues.
>
> The two answers differ because one is about **what a court would do** and the other is about **what people do**.

### Concrete-to-Abstract Model

#### Why fix the amount in advance?

Proving loss after a cancellation is slow and costly. So the contract can name the figure now. This is **pre-agreed damages** (lawyers say **liquidated damages**): a sum set at signing, payable if a promise is broken. The claimant can then collect without proving that damage happened or how large it was. [nlpdl.nlp.gov.ph](https://nlpdl.nlp.gov.ph/SC01/2007mar/153874.htm)

That can be good for both sides. To test whether a figure is sensible, tally 100 early cancellations (invented numbers):

| Outcome | Cases | Venue's loss each | Total |
| --- | --- | --- | --- |
| Date rebooked | 80 | ₱2,000 | ₱160,000 |
| Date stays empty | 20 | ₱40,000 | ₱800,000 |
| **All cases** | **100** | **₱9,600 on average** | **₱960,000** |

A deposit near ₱10,000 matches the expected loss. A deposit of ₱40,000 is over four times that. A zero deposit is not ideal either, since people would book carelessly and the venue would carry the whole risk.

#### Penalty limits

A **penalty** is a sum set to frighten you into performing, well beyond what the breach would cost. **Penalty limits** are the rules that cap it. They are **mandatory rules**, so the contract cannot switch them off.

In the Philippines:

- Pre-agreed damages, whether meant as compensation or as punishment, are to be fairly reduced if they are grossly unfair (the Code says "iniquitous or unconscionable") (Civil Code, Art. 2227). [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/4/54918)
- A judge must also fairly reduce a penalty when the main duty was partly or badly performed, and may reduce a grossly unfair one even with no performance at all (Art. 1229). [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/4/47647)
- An excessive sum is not void, only open to being reduced. [lawphil](https://lawphil.net/judjuris/juri1957/apr1957/gr_l-10061_1957.html)

England uses a different test. It asks whether the burden is out of all proportion to the innocent side's legitimate interest in having the promise kept. If so, the clause is unenforceable, not merely trimmed. [aoshearman](https://www.aoshearman.com/en/insights/newpenaltytest)

"Legitimate interest" can be wider than money lost. An £85 charge for overstaying free parking was upheld because the interest in managing the car park went beyond recovering any loss. [lawscot](https://www.lawscot.org.uk/news-and-events/legal-news/85-private-parking-charge-upheld-by-supreme-court/)

#### Unfair or unconscionable terms

Some terms fail for **what they do**, whatever the amount. An **unfair or unconscionable term** is one the law refuses to back because it is forbidden or grossly one-sided.

- The starting point is freedom: parties may agree what they like, provided it is not contrary to law, morals, good customs or public order, or public policy (Art. 1306). [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/1/41269)
- One clear ban: giving up in advance the right to sue for fraud is void (Art. 1171). [respicio](https://www.respicio.ph/commentaries/validity-of-waivers-for-future-fraud-in-philippine-law)
- A consumer example: writing "No Return, No Exchange" on receipts is prohibited as a deceptive sales act. The protection concerns defective goods; a mere change of mind is not a basis for a return under it. [dti](https://dti.gov.ph/news/dti-warns-against-establishments-implementing-no-return-no-exchange-policy)[slideshare](https://www.slideshare.net/slideshow/consumer-rights-and-responsibilitiespptx/262642813)

A **bluff clause** is a term that would fail in court but still works because the reader believes it.

#### The structure

```mermaid
flowchart TD
    A["Term in a signed contract"] --> B{"Does a specific law forbid it?"}
    B -- "Yes" --> S["STRIKE: term gets no effect"]
    B -- "No" --> C{"Money paid or kept if you break or quit?"}
    C -- "No" --> F{"Against law, morals or public policy?"}
    F -- "Yes" --> S
    F -- "No" --> E["ENFORCE"]
    C -- "Yes" --> D{"Grossly excessive, or duty partly done?"}
    D -- "Yes" --> R["REDUCE to a fair amount"]
    D -- "No" --> E
    S --> G{"Does the affected person challenge it?"}
    R --> G
    G -- "Yes" --> H["Court result applies"]
    G -- "No" --> I["Term may work as written"]
```

This is a simplified Philippine-style map for study, not a complete legal test.

**Invariant:** ask two separate questions. *What would a court do?* Then: *who will actually make a court (or regulator) do it?*

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the bank that left early

This is a real case, [*Spouses Poon v. Prime Savings Bank* (G.R. No. 183794, 2016)](https://nlpdl.nlp.gov.ph/SC01/2016jun/183794.pdf).

**Facts.** A bank leased a building for 10 years at ₱60,000 a month and paid ₱6,000,000 up front for the first 100 months. If the bank vacated, all advance rent would be forfeited (lost to the owners). About three and a half years in, the central bank shut the bank down. ₱3,480,000 of advance rent was still unused. [nlpdl.nlp.gov.ph](https://nlpdl.nlp.gov.ph/SC01/2016jun/183794.pdf)

**Step 1: Name the term.** The Supreme Court treated the forfeiture as a penalty clause even though it was not labelled one.  
*Why:* the court looks at what a term does. Here it punished leaving early. [nlpdl.nlp.gov.ph](https://nlpdl.nlp.gov.ph/SC01/2016jun/183794.pdf)

**Step 2: Check for an escape.** The bank argued the closure was beyond its control. The court disagreed: the bank was partly responsible for its own closure, and the parties had foreseen the possibility.  
*Why:* this is the force majeure question. A risk you helped cause, or planned for, is hard to hand back. [nlpdl.nlp.gov.ph](https://nlpdl.nlp.gov.ph/SC01/2016jun/183794.pdf)

**Step 3: Enforce, reduce, or strike?** **Reduce.** The penalty was cut by half, so the owners returned ₱1,740,000.  
*Why:* the bank's depositors and creditors stood to lose, and the owners could put the building to other use after getting it back.

**Step 4: Find the limits of the holding.** The court said that in an ordinary contest between the two contracting parties, the tenant would be obliged to abide by its commitment.  
*Why it matters:* the innocent creditors are a **material fact**. A healthy business that simply changed its mind can be distinguished from this case. [nlpdl.nlp.gov.ph](https://nlpdl.nlp.gov.ph/SC01/2016jun/183794.pdf)

#### Faded practice: you finish it

A review center charges ₱24,000 up front for six months (₱4,000 a month). The contract says:

- **Clause A:** "No refunds under any circumstances."
- **Clause B:** "Students waive all claims, including claims for the center's future fraud."

A student quits after one month. Her seat is filled from a waiting list, costing the center ₱1,000.

**Step 1 (done).** Clause A keeps money when a student quits, so test it as a penalty. Clause B is a fraud waiver.

**Step 2 (done).** Across 100 dropouts, 60 seats refill (loss ₱1,000 each) and 40 do not (loss ₱12,000 each):

$$
\frac{60 \times 1{,}000 + 40 \times 12{,}000}{100} = 5{,}400
$$

> [!question] Your steps  
> **Step 3.** What would a court likely do with Clause A? With Clause B?
>
> **Step 4.** All 100 students have ₱20,000 unused. Only 5 challenge, and each gets ₱15,000 back. How much does the center keep, and how does that compare with its expected loss?

> [!check]- Answer & Why  
> **Step 3.** Clause A: **likely reduce.** ₱20,000 kept is far above this seat's ₱1,000 loss and the ₱5,400 average, and the contract was partly performed. The exact figure is the court's judgment. Clause B: **strike** the fraud waiver, because Art. 1171 makes it void.
>
> **Step 4.**
>
> $$
> 100 \times 20{,}000 - 5 \times 15{,}000 = 1{,}925{,}000
> $$
>
> Expected loss across all 100 is $100 \times 5{,}400 = 540{,}000$. The center keeps ₱1,385,000 **more than its loss**, even though it loses every challenge in this example. Its profit depends on the 95 who stay silent.

#### Misconception 1: "Both sides signed, so it is enforceable as written"

In *Poon*, the parties bargained over the price and advance, signed, and made the penalty cut both ways. It was still halved. Signing shows agreement, but agreement cannot override a mandatory rule.

Do not swing to the opposite error. Courts do not rescue every bad bargain: reducing a penalty is the exception rather than the rule. [jur](https://jur.ph/jurisprudence/summary/philippine-economic-zone-authority-v-pilhino-sales-corp)

#### Misconception 2: "An unenforceable term has no effect"

The evidence points the other way:

- In experiments on rental contracts, tenants were significantly more likely to bear costs the law puts on the landlord after reading an unenforceable term than after an enforceable term or a lease that said nothing. [law.harvard.edu](https://laweconcenter.law.harvard.edu/83_Furth-Matzkin_revision/)
- A noncompete is a promise not to work for a rival after leaving a job. These were linked to less job-switching in states that enforce them and in states that do not. [law.umich.edu](https://repository.law.umich.edu/facarticles/2543)
- Informing employees about the law changed their beliefs, but did not appear to remove the unenforceable noncompete as a factor in job decisions. [chicagounbound.uchicago.edu](https://chicagounbound.uchicago.edu/jls/vol53/iss2/6)

These studies are from the United States. **[Inference]** A similar effect is plausible in the Philippines, but these studies do not measure it.

#### Why a ban may not remove the sign

In 2022 the trade department repeated its warning amid reports that some retailers were still enforcing "no return, no exchange." A violation can bring a fine of ₱500 to ₱20,000, imprisonment, or both. [business.inquirer.net](https://business.inquirer.net/?p=370538)[sunstar](https://www.sunstar.com.ph/cebu/business/dti-tells-traders-avoid-no-return-no-exchange-policy)

Suppose, with invented numbers, the sign makes 70 customers give up ₱500 claims. The shop saves ₱35,000. If the chance of being fined is 2%, the expected fine even at the maximum is only $0.02 \times 20{,}000 = 400$. Ignoring other costs such as reputation, keeping the sign pays. A stricter written penalty changes little if the chance of enforcement stays near zero.

#### Loopholes and design choices

- **Rename it.** "Penalty" becomes "reservation fee." *Patch:* judge by effect, as *Poon* did with an unlabelled clause.
- **Recast it as price.** In England the penalty rule targets what follows a breach. Terms classed as main obligations, such as a price adjustment, fell outside it. **[Inference]** This invites drafters to write a punishment as a price. [clydeco](https://www.clydeco.com/en/insights/2016/09/cavendish-square-holding-bv-v-makdessi-parkingeye)
- **Aim high.** **[Inference]** If the worst result of overreaching is being trimmed to a fair sum, a drafter has little reason to start fair. Striking the whole clause deters more, but may leave a side with a real loss to prove.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> **A. Explain.** In two or three sentences, say why a clause that a court would cut can still earn money for its writer.
>
> **B. Judge each term: enforce, reduce, or strike?**
>
> 1. A dorm keeps a ₱16,000 deposit from anyone leaving before the year ends. A student leaves in month five, and the room refills in a week. Rent is ₱8,000 a month.
> 2. The same dorm charges 5% of the rent **per day** for late payment. A resident is 60 days late on one month.
> 3. Residents "give up in advance any claim for money taken through staff fraud."
> 4. A community sports club lets members book its court for free but charges ₱200 for not showing up.
>
> **C. Predict.** For term 1, 100 students leave early. Only 10 challenge, each recovering ₱10,000. What does the dorm keep? Name one change that would make the law work better for the other 90.

> [!check]- Answer & Why  
> **A.** The court acts only if someone brings the dispute. Many people believe the paper, or find that challenging costs more than they would get back, so they pay. The writer collects from them and gives up money only to the few who challenge.
>
> **B.**
>
> 1. **Likely reduce.** A week's empty room is about ₱2,000, far below ₱16,000, and the student performed part of the deal. Other costs the dorm can show would matter.
> 2. **Likely reduce.** The charge is ₱400 a day, or ₱24,000 over 60 days: three times the rent owed. Some late charge is reasonable, so the likely result is a smaller one.
> 3. **Strike.** This waives future fraud, which Art. 1171 forbids. The size of the loss does not matter.
> 4. **[Inference] Likely enforce.** The club loses no money, but it has a real interest in keeping slots used, and the sum is modest. This resembles the parking case by analogy. That case is English, so it is not binding in the Philippines. A ₱20,000 no-show fee would be distinguishable.
>
> **C.**
>
> $$
> 100 \times 16{,}000 - 10 \times 10{,}000 = 1{,}500{,}000
> $$
>
> Good changes raise the chance of enforcement or remove the need to sue: a regulator that checks standard contracts, a required refund once a room refills, a penalty on the drafter for using banned terms, or a cheap complaint process. Each has costs, and a new rule that nobody checks may be ignored like the old one.

### Retention Anchors

**Core primitives**

- **Pre-agreed (liquidated) damages:** a breach price fixed at signing.
- **Penalty limits:** mandatory rules that cut or defeat excessive breach charges.
- **Unfair or unconscionable term:** one the law will not back because of what it does.
- **Bluff clause:** legally weak but still obeyed.

**Causal edges**

- Proving loss is costly → parties fix a sum in advance.
- Sum far above the legitimate interest → pressure not to quit, even when quitting would leave both sides better off.
- Reader believes the term + challenge is costly → the term works without any court.
- Low chance of enforcement → a banned term can remain profitable.

**Boundary conditions**

- A large sum is not automatically a penalty. Compare it with the loss and interest at stake.
- Philippine courts **reduce** excessive pre-agreed sums; English courts refuse to enforce a penalty.
- "Reduced" does not mean "reduced to the actual loss."
- Specific statutes can change the answer for a particular kind of deal.

**Three-question audit:** Who pays? How is the rule sidestepped? What happens when nobody complains?

**Other sources checked:** [Civil Code penalty provisions in case law](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/4/47647) · [*Cavendish v. Makdessi* and *ParkingEye v. Beavis*](https://caselaw.nationalarchives.gov.uk/uksc/2015/67/data.pdf) · [DTI warning on "No Return, No Exchange"](https://dti.gov.ph/news/dti-warns-against-establishments-implementing-no-return-no-exchange-policy) · [Furth-Matzkin experiments](https://laweconcenter.law.harvard.edu/83_Furth-Matzkin_revision/) · [Starr, Prescott and Bishara](https://repository.law.umich.edu/facarticles/2543) · [Prescott and Starr on beliefs](https://chicagounbound.uchicago.edu/jls/vol53/iss2/6)
