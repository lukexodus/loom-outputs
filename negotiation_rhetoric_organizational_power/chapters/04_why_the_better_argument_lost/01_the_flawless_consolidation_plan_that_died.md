## The Flawless Consolidation Plan That Died

### Advance Organizer

A company runs three regional customer support centers: North, South and East. Each has 40 staff and costs $4 million a year. Priya, an analyst, proposes a **consolidation** (merging several units into one): a single center with 90 staff, costing $9.6 million, run by a new manager who reports to Dana, the chief operating officer. The saving is $2.4 million a year.

Her numbers are checked and correct. A committee of five votes: Dana, the finance chief Marco, and the three regional directors. Three yes votes are needed. The plan loses, 2 to 3.

*(The people and figures in this unit are invented for teaching.)*

**Where this fits.** You can already work out what each side does with no deal, and how a manager's personal interest can differ from the firm's. This chapter applies that to persuasion: why a well-supported proposal can still be turned down.

**Two refreshers**

- **Taking a Pitch Apart:** you split a pitch into its claim, supporting reasons and unstated assumptions, and separated observation from inference.
- **The Deal Both Firms Wanted and Nobody Signed:** a deal can help an organization and still die because the people who must approve it stand to lose.

> [!question] Entry Prediction  
> Dana's team concludes that the directors "didn't get the numbers." Priya doubles the data and adds 20 slides. The plan and its terms stay the same. How many votes change? Write down a number and one reason.

> [!check]- Answer & Why  
> The best prediction is **zero**. The new slides give more support to "the company saves money." They do nothing to what each director gives up by saying yes. A vote could change if the slides revealed something new about that loss, or about what happens if the plan fails.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what Lena hears

Priya says, "One center saves $2.4 million." Lena, the North director, can accept every word and still be thinking:

- "My budget drops by $4 million."
- "My 40 support staff stop reporting to me."
- "I become a smaller player in this company."
- "If Northern customers get bad service during the move, they will still blame me."

These are four kinds of loss: **budget** (money you control), **headcount** (the number of staff you manage), **status** (how much weight others give you) and **blame** (being held responsible when something goes wrong).

Together they make up the **cost of agreeing**: what saying yes would take from *this particular listener*, compared with what they would have if the answer were no.

#### Representational: the listener's ledger

A **ledger** is a list of gains and losses. Each score below is an estimated money-equivalent, in points. Bigger means it matters more to that person.

Blame is uncertain, so it is scored as a weighted average. Lena expects trouble in 3 of every 10 moves like this, and trouble would cost her 10 points: $\frac{3}{10} \times 10 = 3$.

| Voter | Budget | Headcount | Status | Blame | Total cost | Gain from yes | Net | Vote |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Dana | 0 | 0 | 0 | 3 | 3 | 8 (meets savings target) | +5 | Yes |
| Marco | 0 | 0 | 0 | 1 | 1 | 6 (lower spending) | +5 | Yes |
| Lena (North) | 2 | 2 | 2 | 3 | 9 | 1 | −8 | No |
| Raj (South) | 2 | 2 | 2 | 3 | 9 | 1 | −8 | No |
| Tomas (East) | 2 | 2 | 2 | 2 | 8 | 1 | −7 | No |

#### Worked example, step by step

1. **List who must say yes.** Start here because only their ledgers affect the outcome.
2. **Fill in the four costs for each person.** Do this separately, since one plan lands differently on each. Count each loss only once: budget and headcount often overlap.
3. **Add what each gains from yes.** A cost alone does not decide a vote.
4. **Subtract.** This gives each person's likely direction.
5. **Count against the voting rule.** Two positive results, three needed: the plan fails.
6. **Only now grade the logic.** It is sound: $\$12\text{M} - \$9.6\text{M} = \$2.4\text{M}$. Soundness was never enough to produce a third vote.

#### Abstract: the invariant rule

Two different questions are in play:

- **Argument quality:** how well do the reasons support the claim?
- **Acceptance:** will this listener say yes and follow through?

For each listener:

$$
\text{net} = \text{gain from yes} - \text{cost of agreeing}
$$

> **Before grading a proposal's logic, list what saying yes would cost each listener in budget, headcount, status or blame, and predict the vote from that.**

```mermaid
flowchart LR
    P["Proposal"] --> Q["Argument quality:<br/>do the reasons support the claim?"]
    P --> L["Each listener's ledger:<br/>gain minus cost of agreeing"]
    Q -.->|"moves a vote if it changes a ledger<br/>or the stakes are nearly even"| L
    L --> V["Each listener's vote"]
    V --> R{"Enough of the needed<br/>people say yes?"}
    R -->|Yes| Y["Accepted"]
    R -->|No| N["Rejected"]
```

### First-Principles Mechanism & Misconceptions

#### Why the better argument can lose

Priya's argument answers, "Is this good for the company?" Each director must also answer, "What happens to me if I agree?" Evidence about the first can leave the second untouched.

The gain is also real while the conflict remains. The company saves $2.4 million, but three people bear much of the loss. **Creating value does not settle who pays for it.**

Nor will a director necessarily state the cost. "I don't want to lose my team" is awkward to say in a meeting. "The data may miss local needs" is easier. That is a stated position, and the interest behind it may be different.

The organization chart can mislead too. Suppose Dana could approve the plan alone because all three directors report to her. The move would still need them to release staff, hand over customer records and keep service running. Sign-off authority is not the same as the power to make something happen.

#### Misconception 1: "Good data persuades reasonable people, whatever their stake"

> [!question] Predict  
> Priya gets an outside auditor to confirm the $2.4 million saving. Which cells in Lena's ledger change?

> [!check]- Answer & Why  
> **None.** The audit can remove doubt about the saving. Lena still loses budget, staff and standing, and still risks blame. Being reasonable does not require someone to ignore those losses.

**Refute:** data can be correct, understood and believed, and the listener can still say no.

**Repair:** ask what a piece of evidence would change. Reliable proof that such moves rarely disrupt service could lower Lena's blame score. Another audit of the saving would not.

#### Misconception 2: "Those who reject evidence did not understand it"

> [!question] Predict  
> Raj explains Priya's calculation accurately, agrees the arithmetic is right and votes no. What does "he didn't understand" now explain?

> [!check]- Answer & Why  
> Very little. His accurate account is **discriminating evidence**: it counts against misunderstanding. It does not yet show whether his reason is personal cost, a real flaw in the plan, or both.

**Repair:** compare rival explanations.

| Explanation | What you might check | What would support it |
| --- | --- | --- |
| Misunderstanding | Ask him to restate the plan | He gets a key point wrong |
| Real flaw | Check his objection independently | The problem exists whoever raises it |
| Cost of agreeing | Imagine the same plan without his loss | He would now be likely to approve |

#### Where the rule stops

- **Cost predicts a vote, not the truth.** Lena may lose from the plan *and* be right that Northern customers need local-language support.
- **Quality still matters.** A serious error can sink a plan that costs voters little.
- **The ledger is an estimate.** People may accept a loss because of duty, rules or an ongoing relationship.
- **The no case matters.** If the loss will happen either way, it is not an extra cost of agreeing.

> [!question] Change the fallback  
> The chief executive says that if the committee rejects the plan, support will be outsourced (handed to another company). The directors believe this. They would lose their support budgets and staff anyway. Does Lena's cost of agreeing stay at 9?

> [!check]- Answer & Why  
> **No.** Her budget, headcount and status losses now occur under either choice, so they drop out of the comparison. Migration blame may remain at 3. If saying yes also spares her blame for forcing outsourcing and gives her a say in the move, her gain could exceed 3 and turn her vote to yes. Priya's original argument has not improved. The no-deal consequence has changed.

### Contrasting Cases

| Case | Argument quality | What yes costs or gives voters | Likely result | Lesson |
| --- | --- | --- | --- | --- |
| Three-center consolidation | Strong | Directors lose a lot | Rejected | A strong case can lose |
| Combine three software contracts; same teams and service, lower price | Strong | Little loss to anyone | Accepted | A strong case can also win |
| Hire one extra assistant in every region "to boost energy" | Weak | Every director gains staff | Accepted | Winning does not prove quality |
| **Non-example:** a plan double-counts its savings, and a director who would benefit catches it | Weak | No significant cost | Rejected | Cost does not explain this rejection |

#### Now you complete one

A technology head wants three teams to adopt one shared system for releasing software. Each team lead must agree to move.

| Lead | Facts | Gain | Cost of agreeing | Net |
| --- | --- | --- | --- | --- |
| Payments | Loses 2 points from staff reassignment and 3 as the local expert; 2-in-10 chance of an outage costing 10 | 1 | $2 + 3 + 2 = 7$ | −6 |
| Mobile | Now releases by hand; 1-in-10 chance of a failed switch costing 10 | 6 | ? | ? |
| Search | Current tool works; 8-in-10 chance the move delays other work, costing 5 | 2 | ? | ? |

> [!question] Faded Example  
> Fill in Mobile and Search. Who is likely to agree? Why is the technology head's support not enough?

> [!check]- Answer & Why
>
> - **Mobile:** cost $= \frac{1}{10} \times 10 = 1$, so net $= +5$. Likely yes.
> - **Search:** cost $= \frac{8}{10} \times 5 = 4$, so net $= -2$. Likely no.
>
> Only Mobile is likely to agree. The technology head may favor the plan, but all three leads must move. Payments and Search carry losses that the overall benefit does not remove.

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Explain why a correct, well-supported proposal can be rejected. Name the four kinds of cost.

> [!check]- Answer & Why  
> Argument quality concerns whether the reasons support the claim. Acceptance also depends on what yes does to each listener. The four costs are budget, headcount, status and blame. If the losses outweigh the gains, compared with what follows from no, a listener can understand a good argument and still reject it.

> [!question] 2. Discrimination  
> Ana can explain a plan accurately and would lose half her team. Ben would gain from it but rejects it because he thinks a yearly saving is a one-time saving. What best explains each rejection, and what would you test?

> [!check]- Answer & Why  
> **Ana:** cost of agreeing is a strong candidate. Check whether she would support it if her team stayed intact, and check her objections for real flaws.
>
> **Ben:** misunderstanding is a strong candidate. Correct the yearly figure and see whether his view changes. The same "no" can have different causes, so it needs different tests.

> [!question] 3. Novel transfer  
> A delivery app double-charges customers. The communications lead drafts an accurate statement: "We released a billing change without the usual test. Refunds will arrive within 48 hours." Four people must approve it:
>
> - Communications, judged on restoring customer trust
> - Customer support, facing angry calls
> - Engineering, whose head allowed the test to be skipped
> - Legal, judged partly on the company's exposure to lawsuits
>
> Predict the votes. What could cause your prediction to fail?

> [!check]- Answer & Why  
> **Likely yes:** communications and support, because a clear explanation helps their work. **Likely no:** engineering, because the statement points blame at its head. Legal is also likely to object to admitting the skipped test.
>
> So the draft is likely to stall despite being accurate. The prediction could fail if the facts are already widely known, if rules require this disclosure, or if engineering's head chooses to accept responsibility. Legal's concern may be about real company risk as well as personal blame. Predicting an objection does not make hiding the cause right.

> [!question] 4. Spiral link  
> Name an unstated assumption in Priya's pitch. Then explain how her case resembles a deal that both organizations want but that nobody signs.

> [!check]- Answer & Why  
> Her pitch assumes that **showing a benefit to the company gives each approver enough reason to agree**. As with the unsigned deal, the organization can gain while the people whose approval is needed lose. A benefit to the whole does not guarantee a set of terms that those people will approve.

### Retention Anchors

**Primitives**

- **Argument quality:** how well the reasons support the claim.
- **Acceptance:** whether the needed people say yes and follow through.
- **Cost of agreeing:** what yes takes from a listener compared with no.

**Causal edges**

- Proposal → gains and losses for each listener → likely vote.
- Changed fallback → changed cost of agreeing → possibly a changed vote.
- Real company gain + uneven personal losses → conflict can remain.

**Refuted shortcuts**

- "More data will win them over." First ask which ledger entry it changes.
- "They rejected it, so they misunderstood." Test understanding, flaws and cost separately.
- "The chart shows who matters." Also ask whose cooperation is needed.
- "The listener has a stake, so the objection is wrong." Check the objection on its merits.

**One-line habit:** ledger first, logic second, then judge both.
