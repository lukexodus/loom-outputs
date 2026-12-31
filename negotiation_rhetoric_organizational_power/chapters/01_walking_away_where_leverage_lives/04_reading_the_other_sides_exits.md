## Reading the Other Side's Exits

### Advance Organizer

**Where you are.** This chapter is about where leverage comes from. You can already find your own reservation point. The new problem is that the other side will not tell you theirs.

**Three refreshers:**

- **Pricing a maybe:** multiply each outcome's money value by its chance, then add the results. This is a weighted average.
- **Said, done, or guessed:** keep what someone *said*, what you *saw happen*, and what you *infer* separate.
- **Zone of agreement:** your reservation point is the worst deal you would still accept, the zone of possible agreement (ZOPA) is where your acceptable deals overlap with theirs, and surplus is how far a deal beats your limit.

**Two new ideas:**

- **Estimated range for the other side's limit:** a low figure and a high figure for their reservation point, built from clues.
- **Bluff versus verifiable alternative:** a *bluff* is a claimed alternative that does not exist, or is much worse than claimed. A *verifiable alternative* is one whose existence and terms you can check through a source the claimant does not fully control.

The cases below are invented, and their figures are simplified.

> [!question] Entry Prediction  
> Lantern Bakery's lease is ending. The landlord's agent says, "The new rent is $4,800 a month. Another tenant will pay it." The most the bakery can pay is $4,600, because above that it does better by moving to a shop two streets away. The owner is about to start packing.
>
> Is a deal (a) impossible, or (b) still possible? Name one fact you would check, and say how it could change your answer.

> [!check]- Answer & Why  
> **(b), still possible.** The $4,800 is something the agent *said*. The landlord's limit depends on what the landlord would actually get if the bakery left. That turns on whether the other tenant is real, when that tenant would start paying, and how long the shop might sit empty.

### Concrete-to-Abstract Model

#### The deadlock, clue by clue

Ask one question first: **what happens to the landlord if the bakery leaves?** Compare over a 24-month lease.

| Possible outcome | What the landlord collects | Average per month |
| --- | --- | --- |
| The other tenant signs at $4,800, after 2 empty months for refitting | 22 months × $4,800 | $4,400 |
| No other tenant: 6 empty months, then someone rents at $4,400 (the going figure for similar shops) | 18 months × $4,400 | $3,300 |

Even if every word the agent said is true, the other tenant is worth $4,400 a month to the landlord, not $4,800.

#### Rating the clues

For each clue, ask three things. Can you check it yourself? Would it be hard to fake? Is it difficult to explain some other way? The more "yes" answers, the stronger the clue.

| What you observed | What it may suggest | Rival explanation | Strength |
| --- | --- | --- | --- |
| Public listing records: the last two empty shops here took 5 and 7 months to rent | Empty shops fill slowly | Those shops were unusual | Strong, for the 6-month estimate |
| A "To Let" sign has been up next door for five months | The same | That shop has an awkward layout | Medium |
| A stranger measured your shop with the agent | Someone is looking | A surveyor or contractor | Medium to weak, for another tenant |
| The agent *says* another tenant will pay $4,800 | Another tenant exists | A bluff, or an early enquiry | Weak |
| The agent wants your signature by month's end | Someone else is waiting | The landlord's year-end paperwork | Weak |

#### Turning clues into a range

You judge the chance that the other tenant really signs at somewhere from 2 in 10 to 5 in 10. These are judgments, not measurements. The visit keeps the chance above zero, and the lack of anything checkable keeps it modest.

$$
\text{Low: } (0.2 \times 4400) + (0.8 \times 3300) = 3520
$$

$$
\text{High: } (0.5 \times 4400) + (0.5 \times 3300) = 3850
$$

Your estimated range for the landlord's limit, the *lowest* rent they would take from you, is **$3,520 to $3,850**.

```mermaid
flowchart TD
  C["Clues: records, signs, visits, claims, deadlines"] --> R["Rate the strength of each clue"]
  R --> V["Value their fallback in each possible outcome"]
  R --> P["Choose a low and a high chance"]
  V --> A["Weighted average at each chance"]
  P --> A
  A --> G["Estimated range for their limit"]
  V --> S["Stress test: their claim is fully true"]
  G --> Z{"Does it overlap your limit?"}
  S --> Z
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 190" width="100%" role="img" aria-label="Number line of monthly rent comparing the landlord's estimated limit with the bakery's limit">  
 <title>Landlord's limit and bakery's limit (svg_diagram)</title>  
 <text x="350" y="22" text-anchor="middle" font-size="14" font-weight="bold" fill="currentColor">Monthly rent in dollars (svg_diagram)</text>  
 <line x1="40" y1="95" x2="660" y2="95" stroke="currentColor" stroke-width="2" />  
 <rect x="157" y="83" width="110" height="24" fill="currentColor" fill-opacity="0.25" stroke="currentColor" />  
 <text x="212" y="65" text-anchor="middle" font-size="13" fill="currentColor">Estimated range: 3,520 to 3,850</text>  
 <circle cx="83" cy="95" r="5" fill="currentColor" />  
 <text x="83" y="130" text-anchor="middle" font-size="13" fill="currentColor">No tenant: 3,300</text>  
 <circle cx="450" cy="95" r="5" fill="currentColor" />  
 <text x="450" y="130" text-anchor="middle" font-size="13" fill="currentColor">Tenant certain: 4,400</text>  
 <line x1="517" y1="78" x2="517" y2="112" stroke="currentColor" stroke-width="4" />  
 <text x="517" y="65" text-anchor="middle" font-size="13" fill="currentColor">Your limit: 4,600</text>  
 <circle cx="583" cy="95" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="590" y="130" text-anchor="middle" font-size="13" fill="currentColor">Claimed: 4,800</text>  
 <path d="M450 145 L450 153 L517 153 L517 145" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="483" y="173" text-anchor="middle" font-size="13" fill="currentColor">Overlap even if tenant is certain</text>  
</svg>

#### The invariant

**Their limit rests on what they would actually get without you, not on what they say they would get.** Value that fallback for each way things could turn out, weigh by chance, and state a range. Then test the outcome in which their claim is completely true.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: should the bakery walk?

**Step 1: Compare the range with your limit.** The range of $3,520 to $3,850 sits below $4,600, so there appears to be a ZOPA. *Why:* rents between the landlord's limit and yours are better for both sides than parting.

**Step 2: Stress-test it.** If the other tenant is certain, the landlord's limit is $4,400. There is still overlap. *Why this step matters:* the landlord may know things you do not. Your weighted average describes *your* uncertainty. It is not a reading of their actual limit.

**Step 3: Choose what to propose.**

| Proposed rent | If the tenant is doubtful | If the tenant is certain | Your monthly surplus if accepted |
| --- | --- | --- | --- |
| $4,000 | Above your estimated range | Refused | $600 |
| $4,450 | Above your estimated range | Still clears their limit | $150 |

*Why:* the lower figure saves more but risks being turned down. Either one is better for the bakery than walking.

**Step 4: Try to verify.** Ask to see the other tenant's signed offer and its start date, and confirm it where you can. If it checks out, plan around $4,400. A refusal to show it is only a weak clue, since the offer may be confidential.

#### Faded step: the reorganization that left one expert

A company merges two support teams, and the reorganization goes badly. Dana, now the only person who understands the billing system, says, "I have an offer for $130,000." You hold sign-off authority, and your reservation point is $123,000 a year.

- **If the offer is real**, it is worth $124,000 to her after a costlier commute.
- **If it is not real**, her best other option is worth $112,000.
- **Chance it is real:** from 4 in 10 to 8 in 10.
- **Also observed:** the other company's public job ad shows pay of $115,000 to $132,000.

The first step is done for you: low estimate $= (0.4 \times 124000) + (0.6 \times 112000) = 116800$.

> [!question] Your turn
>
> 1. Find the high estimate.
> 2. Stress-test the case where the offer is certainly real.
> 3. What should you do before answering Dana?
> 4. What does the job ad verify, and what does it leave open?

> [!check]- Answer & Why
>
> 1. $(0.8 \times 124000) + (0.2 \times 112000) = 121600$. The estimated range is $116,800 to $121,600.
> 2. Her limit would be $124,000, above your $123,000. In that case there is **no ZOPA** on pay alone.
> 3. **Try to verify the offer.** The estimated range fits under your limit, but the certain case does not, so this one fact can flip the decision. Proposing $122,000 without checking would lose her if the offer is real.
> 4. It shows that a job with that pay range was advertised. It does **not** show that Dana was offered it, or at what figure.

#### Two misconceptions to repair

**"Whatever they say their alternative is, it is."** A claim can fail in two ways. It may be false, or it may be true and still worth less than it sounds, as when $4,800 became $4,400. Avoid the opposite error too: *unverified* means unknown, not false.

**"If their limit can't be known exactly, estimating it is pointless."** Compare the bakery's two readings:

| Approach | Landlord's limit taken to be | Decision |
| --- | --- | --- |
| Accept the claim as the limit | $4,800 | Walk away |
| Estimate and stress-test | $3,520 to $3,850, or $4,400 if the tenant is certain | Keep negotiating |

Neither approach has certainty, but only the second examines the fallback. When a range lands on both sides of your limit, as in Dana's case, it tells you which fact to go and find.

### Exit Check (Production & Transfer)

You run a small music festival. Your founder's sneering reply to ticket complaints has just spread widely online. Your drinks sponsor now says, "Another festival will give us the same exposure for $40,000."

Here the sponsor is the **buyer**, so their limit is the *most* they would pay you.

- Even after the blunder, your audience is worth $10,000 more to them than the other festival's. If that other deal is real, the most they would pay you is $50,000.
- If it is not real, their next option is online advertising, and they would pay you up to $65,000.
- Your reservation point is $48,000.
- **Clues:** the sponsor's marketing lead made the claim; the other festival's public page shows its headline sponsor slot as open; the sponsor wants an answer by Friday.

> [!question] Produce and transfer
>
> 1. Rate each clue and say what it cannot show.
> 2. Find the estimated range using chances of 3 in 10 and 7 in 10 that the other deal is real.
> 3. Stress-test it. Is there still a ZOPA?
> 4. Explain why a higher chance of a real rival deal moves their limit *down*, and why your average may not be their actual limit.

> [!check]- Answer & Why
>
> 1. **The claim: weak.** It costs little to say. **The open slot: medium.** You can check it, but it does not show that $40,000 was offered or that the exposure is equal. **Friday: weak.** It could reflect a budget date as easily as a waiting rival.
> 2. At 3 in 10: $(0.3 \times 50000) + (0.7 \times 65000) = 60500$. At 7 in 10: $(0.7 \times 50000) + (0.3 \times 65000) = 54500$. The range is **$54,500 to $60,500**.
> 3. If the rival deal is certain, their limit is $50,000, still above your $48,000. A ZOPA of $48,000 to $50,000 survives. A fee of $54,500 or more depends on the rival deal being less than certain.
> 4. The rival deal is their fallback. The more likely it is to be there, the less they need to pay you. The average reflects what *you* do not know. If they know the deal is real, their limit is $50,000, whatever your average says.

### Retention Anchors

**Core primitives**

- Their limit is estimated from their fallback, not copied from their claim.
- Separate the observation, the inference and the rival explanation for every clue.
- A range has a low and a high figure, followed by a stress test.

**Causal edges**

- Empty months or delays in their fallback → the fallback is worth less than its headline figure.
- Better or likelier fallback → a seller demands more, and a buyer will pay less.
- Stronger clue → more reason to shift your chances or figures.
- Range straddles your limit → verify before deciding.

**Boundary conditions**

- The chances are judgments, so a precise-looking average can still be badly wrong.
- A weighted average assumes they weigh outcomes by their chances. A landlord who dreads an empty shop may accept less.
- They may have constraints you cannot see, such as a lender requiring a minimum rent.
- Verifying that an alternative exists does not verify all its terms or its worth to them.
