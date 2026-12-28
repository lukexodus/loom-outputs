## Three Ways a Policy Fails

### Advance Organizer

**Where this sits:** You are in the chapter on why capable governments choose badly. You already know that one decision passes through many hands, that someone else usually has to deliver it, and, from the Crop Board, how to test whether not knowing explains a bad choice.

**The problem this solves:** "The reform failed" can describe very different events. Before asking *why* it failed, you need to find *where* it stopped.

> [!question] Entry Prediction  
> A national government passes a law giving every primary school a grant for each pupil, to pay for books and supplies. The money is budgeted and sent out. A year later, classrooms look no different.
>
> What would you check first: whether books help children learn, whether lawmakers understood schools, or something else? Commit to an answer.

> [!check]- Answer & Why  
> Check **what actually arrived at the schools**. "Passed" and "sent" describe events near the top of the chain. Until you know the money reached classrooms and was spent as intended, you cannot judge whether books help, because the idea may never have been tried.

### Concrete-to-Abstract Model

#### Case 1: The change never became official

In 2013 a proposal to widen background checks on gun buyers came before the US Senate, one of the two houses of the national legislature. It had the President's support, and it won a majority, 54 to 46, but needed 60 votes. The 60-vote bar came from the Senate's own order for that vote. The US Constitution's text does not set it. [PBS](https://www.pbs.org/newshour/politics/senate-blocks-expanded-gun-sale-background-checks)[senate](https://www.senate.gov/legislative/LIS/floor_activity/2013/04_17_2013_Senate_Floor.htm)

The proposal fell $60 - 54 = 6$ votes short, so the status quo stayed. This is an **adoption failure**: a proposed change does not become an official decision.

The label says where the proposal stopped, not whether it deserved to pass. Its supporters saw a failure, while its opponents saw the right result.

#### Case 2: The decision was made, but little arrived

Uganda's central government funded a yearly grant for each primary pupil, meant for school supplies and other non-salary costs. A survey covering 1991–1995 found that schools received on average only 13 percent of the money, and most received nothing. Local officials and politicians captured the bulk of it. [ideas.repec.org](https://ideas.repec.org/a/oup/qjecon/v119y2004i2p679-705..html)

This is a **delivery failure**: the change is adopted, but the promised action does not reach the ground in anything like the intended form.

#### Case 3: The action happened and worked against itself

In 1902, French colonial authorities in Hanoi offered a bounty (a cash reward per item) for killing rats. To avoid handling bodies, they paid for tails. Thousands of tails arrived, and the plan seemed to succeed. Then tailless rats were spotted. People were cutting off tails and letting the rats live to breed, and investigators found rat farms and smuggling into the city. Officials abandoned the scheme. [h-france](https://h-france.net/fffh/reviews/confessions-of-a-rogue-historian-why-i-wrote-a-graphic-history-of-colonial-hanoi)

This is a **backfire**: the policy is carried out, but people's responses to it undermine its own goal.

The bounty also shows **Goodhart's Law**: once a number becomes the target people are rewarded for, they find ways to raise the number without serving the purpose. The goal was fewer rats. The payment was for more tails.

#### The structure

```mermaid
flowchart TD
    A["Proposed change"] --> B{"Did it become an official decision?"}
    B -- No --> F1["ADOPTION FAILURE"]
    B -- Yes --> C{"Did the promised action reach the ground?"}
    C -- No --> F2["DELIVERY FAILURE"]
    C -- Yes --> D{"Did responses to it undermine its goal?"}
    D -- Yes --> F3["BACKFIRE"]
    D -- No --> E["None of the three: check whether it worked, did little, or was overtaken by other events"]
```

**The invariant:** find the **first broken link**, using evidence from that link.

| Type | What to ask | Evidence that helps | Evidence that is not enough |
| --- | --- | --- | --- |
| Adoption failure | Was it officially decided? | Vote records, the official decision or rule text | A speech, a promise, a popular majority |
| Delivery failure | What reached people? | Receipts at the destination, site visits, surveys of users | A passed law, an approved budget, money sent |
| Backfire | What did people do *because of* it? | Proof of delivery, changed behavior, a comparison showing harm to the goal | Things merely got worse afterward |

The last cell matters. A backfire claim needs the **counterfactual question**: what would have happened without the policy? It also needs a check on **rival explanations**, meaning other things that could have produced the same result.

For Hanoi, the breeding and smuggling show a clear self-defeating mechanism. [Inference] Whether the city ended up with more rats than with no bounty at all is harder to establish.

#### Sorting is not yet explaining

The Crop Board's ignorance test asks *why* someone chose as they did. The three labels tell you *where* to aim that test. They do not answer it. A delivery failure, for instance, can come from confusion about the rules or from officials knowingly keeping money.

### Worked → Faded Practice + Misconception Repair

#### Worked example (invented case)

A regional legislature votes to pay clinics a bonus for seeing patients within 30 minutes of check-in. Bonuses are paid. The share of patients recorded as "on time" rises from 60% to 95%. But the average wait from walking in the door to being treated rises from 70 to 90 minutes. Staff now leave people in an outside line and check them in only when a nurse is nearly free.

| Step | Finding | Why take this step |
| --- | --- | --- |
| 1. Adoption | Yes, the legislature voted for it | If there is no decision, later steps have nothing to examine |
| 2. Delivery | Yes, bonuses reached clinics and the timing rule is in use | An untried policy cannot have backfired through its own operation |
| 3. Response | Staff delay check-in to protect the bonus | This links the policy to a change in behavior |
| 4. Goal | Recorded results improved while real waits lengthened | Judge against the purpose (faster care), not the rewarded number |
| 5. Rivals | A flu outbreak could also lengthen waits, so compare similar clinics without the bonus | This separates the policy's effect from other causes |

**Diagnosis:** backfire. The outside line is direct evidence of the mechanism. The comparison would show how much of the extra 20 minutes the bonus caused.

#### Your turn: the faded example (invented case)

A national legislature passes a free school meals law to raise attendance. The ministry reports that 100% of the money was released to districts. A year later attendance is unchanged. Inspectors visit 40 randomly chosen schools and find that 14 serve meals on most school days.

> [!question] Complete the diagnosis  
> Step 1, adoption: **yes**, the law passed.
>
> Now finish it. What share of visited schools served meals regularly? Which type of failure is this? Can you conclude that free meals do not raise attendance?

> [!check]- Answer & Why  
> $14/40 = 35\%$ of visited schools served meals regularly, so $26/40 = 65\%$ did not.
>
> This is a **delivery failure**. "Released to districts" shows that money left the center, not that meals reached children.
>
> You cannot conclude that meals do not work, because most visited schools were not really providing them. Next, trace money and food from district to school to find where they stopped. Comparing attendance at schools with and without regular meals could offer a clue, though those schools may differ in other ways too.

#### Misconception repair: "Once a law passes, the policy has happened"

This is tempting because passing a law is public, dated and easy to check. But a law states what *should* happen. Other people still have to move money, follow procedures and do the work.

Uganda shows the gap: on average, only about 13 of every 100 shillings due reached a school. Later, the government began publishing the monthly grant transfers to districts in newspapers, and by 2001 schools received 80 percent of their yearly entitlements on average. The researchers found that newspaper access helped schools reduce the losses. Other school reforms occurred in the same period, so do not credit the whole rise to newspapers without weighing those rivals. [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/883011468777296898/text/WPS3239.txt)

Notice who gained useful information here: parents and schools, the people able to check on local officials.

**Better rule:** passage is evidence of adoption only.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the causal logic  
> A colleague says, "Forest cover fell after the tree-planting law, so the law backfired." In two or three sentences, explain what is missing.

> [!check]- Answer & Why  
> First, show that the law's actions actually happened. Then show how responses to those actions reduced forest cover, and ask what would have happened without the law. Fire, drought or unrelated logging could explain the fall, so timing alone does not establish a backfire.

> [!question] 2. Sort a new case (invented)  
> A national parliament passes a law to expand tree cover by paying villages for each seedling planted. Regional governments hand out the money.
>
> - **North:** Villages are paid and inspectors confirm planting. Many villages first cut down mature woodland to make room for paid seedlings, and tree cover shrinks.
> - **South:** The regional government records the money as received, but villages report no payments and inspectors find no planting.
> - **Amendment:** A proposal to pay only for trees still alive after three years is debated, but the session ends without a vote.
>
> Sort all three. Name the deciding evidence for each, and one finding that would change your diagnosis of the North.

> [!check]- Answer & Why  
> **North: backfire.** Payment and planting show delivery. Clearing woodland *to claim payments* links the policy to behavior that defeats its goal. Counting seedlings rewards planting even when total tree cover falls, which is Goodhart's Law at work.
>
> **South: delivery failure.** Missing payments and planting show that the action stopped somewhere after the region recorded the money. This does not yet show who is responsible or why.
>
> **Amendment: adoption failure.** Debate is not a decision, so the old payment rule remains. The national law itself *was* adopted: each label applies to a specific change.
>
> **What would change the North diagnosis:** evidence that the woodland was cleared for an unrelated reason, such as a mining project planned before the law, or that similar villages outside the program cleared just as much. Either would weaken the claim that the payments caused the loss.

### Retention Anchors

**Core primitives**

- **Adoption failure:** the change was never officially decided.
- **Delivery failure:** it was decided, but the promised action did not reach the ground.
- **Backfire:** it was carried out, and responses to it undermined its goal.

**Causal chain:** proposal → decision → action → response → result. Find the first break.

**Boundary conditions**

- A bad result alone does not prove a backfire. A policy may simply do too little, or other events may overwhelm it.
- One reform can fail differently in different places or parts, so sort each separately.
- Partial delivery can still produce a backfire where the action did occur.
- The label locates the failure. It does not tell you whether the cause was ignorance, incentives or something else.
