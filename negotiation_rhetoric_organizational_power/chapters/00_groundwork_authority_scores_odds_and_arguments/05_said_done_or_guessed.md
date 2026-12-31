## Said, Done, or Guessed?

### Advance Organizer

**Where this sits:** this is the last groundwork step before the course turns to deadlocked deals. In *Taking a Pitch Apart*, you split a pitch into its claim, supporting reason and unstated assumption.

**The problem:** accounts of a stalled deal, a failed reorganization or a public-relations mess mix together what people said, what they did, and what the writer *thinks* they meant. If you treat all three as fact, you can end up solving a problem that does not exist. This unit teaches you to separate them.

> [!question] Entry Prediction  
> Your company is buying from a supplier. Its manager, Rosa, writes: "We can't sign this week. Legal is still reviewing." On Tuesday, your colleague Ben saw her having lunch with a buyer from a competing company. Ben says, "She's stalling while she gets a better offer."
>
> Does the lunch show that Ben is right? Commit to yes or no, and name what you would want to know.

> [!check]- Answer & Why  
> **No.** The lunch is something Ben's explanation can account for, but other explanations can too: they may be old coworkers, or the lunch may concern a separate order. You would want something that turns out *differently* depending on why Rosa has not signed. The next section builds that test.

### Concrete-to-Abstract Model

#### The deal that stalled

| Case line | Tag | What you can take as given |
| --- | --- | --- |
| Rosa wrote, "Legal is still reviewing." | **Quote** | She wrote this. Whether it is true is still open. |
| Friday passed with no signature. | **Observed action** (here, something not done) | No signature by Friday. |
| Ben reports seeing the lunch. | **Quote** reporting an action | Ben says he saw it. |
| "She's getting a better offer." | **Inferred motive** | Nothing yet. This is Ben's guess. |

An **observation** is what someone actually saw or heard, including hearing particular words. An **inference** is a conclusion worked out from observations. A motive (*why* someone acted) is always an inference when you are looking from outside.

Some lines hide both. "Rosa is stalling" sounds like something you could watch, but it contains two parts:

- **Action:** she has not signed.
- **Inferred motive:** she is delaying on purpose.

Words such as *stalling*, *dodging*, *stormed out* and *caved* often carry a guess inside them. Split them before you tag them.

#### Give the guess a competitor

A **rival explanation** is a different cause that could also produce what was said and done. Then look for a **deciding fact**: something you would expect to come out one way under one explanation and another way under the other.

| Possible explanation | What you would expect to see next |
| --- | --- |
| Legal really is reviewing | Changes to the contract wording, or questions about legal terms |
| Rosa is seeking a better offer | Pressure on price or quantity, or mention of another buyer |
| Rosa lacks the sign-off authority | A more senior person appears, or Rosa asks for a summary to pass upward |

These signs are clues, and more than one explanation can be true. Contract changes would show that a review is happening, but would not rule out a second buyer.

```mermaid
flowchart TD
    L["One line of a case"] --> S{"Split it: what is in here?"}
    S -->|"words said or written"| Q["QUOTE: who said what"]
    S -->|"something done or not done"| A["ACTION: who did what, and when"]
    S -->|"why they did it"| M["INFERRED MOTIVE: a guess"]
    Q -.->|"evidence for"| M
    A -.->|"evidence for"| M
    M --> R["Write a rival explanation"]
    R --> F["Name a deciding fact"]
    F --> C{"Can you check it, and does it separate them?"}
    C -->|"yes"| U["Update which explanation you lean toward"]
    C -->|"no"| O["Keep the motive marked open"]
```

**The rule to carry forward:** quotes and actions are your record. A motive is a guess that travels with a rival and a deciding fact.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the reorganization that "didn't take"

A company moves its customer support team under Dev, the sales director. The account reads:

1. The operating chief's memo says, "This puts support closer to customers."
2. The new organization chart shows support's reporting line running to Dev.
3. The ticket log shows that 14 of the last 20 refund requests went first to Mara, support's former head.
4. Two team leads resigned.
5. Dev says, "The staff don't understand the logic. I showed them the numbers."
6. A manager says, "They're staying loyal to Mara and resisting Dev."

**Step 1: Tag the lines.**

| Lines | Tag | Why |
| --- | --- | --- |
| 1, 5 | Quote | They record what was said. Line 5 also contains Dev's guess about the staff. |
| 2 | Quote (a written company statement) | A chart says who *should* report to whom. It does not show who people actually go to. |
| 3, 4 | Observed action | $14 \div 20 = 70\%$ of these requests went to Mara first. |
| 6 | Action plus inferred motive | Going to Mara is visible. "Loyal" and "resisting" are guesses. |

**Step 2: Write the guess and a rival.**

- **Guess:** staff go to Mara out of loyalty.
- **Rival:** the payment system still lets only Mara approve refunds, because Dev was never given that sign-off authority.

The rival matters because it calls for a different repair. Loyalty might call for conversations with the team. A missing permission calls for a system change.

**Step 3: Choose a deciding fact.** Check who the payment system allows to approve refunds. Asking staff, "Are you resisting Dev?" would help much less, since people might answer "no" under either explanation.

**Step 4: Say only what the result supports.** Suppose only Mara can approve. That explains the routing without needing loyalty. It does not prove that staff are happy with Dev. A further check is whether requests move to Dev once he can approve them.

The resignations need their own test. "They quit over the reorganization" competes with "they were already leaving for better pay." A useful fact is whether their job search began before the change was announced.

#### Repair 1: "They told us why, so we know why"

The memo shows that the operating chief *gave* a reason. The real aim could be that one, a different one, or both. This does not mean the chief is lying. Treat the stated reason as one candidate and check it: did anything change that actually brings support closer to customers?

#### Repair 2: "My hidden motive explains everything, so it is true"

In the language of pitches, "she went quiet" is the supporting reason and "she is seeking a better offer" is the claim. The unstated assumption is that silence mostly comes from seeking better offers.

Here are **invented** counts for 100 suppliers:

|  | Went quiet | Replied as usual | Total |
| --- | --- | --- | --- |
| Seeking a better offer | 9 | 1 | 10 |
| Not seeking one | 27 | 63 | 90 |
| **Total** | **36** | **64** | **100** |

The explanation fits well: 9 of the 10 offer-seekers went quiet. But among all 36 quiet suppliers, only 9 were seeking an offer:

$$
9 \div 36 = 25\%
$$

"This motive would produce that behavior" is different from "that behavior came from this motive."

#### Repair 3: three shortcuts that feel like observations

Here, **incentive** means what a person stands to gain or lose, and **identity** means who they see themselves as.

| Shortcut | Rival explanation | Deciding fact |
| --- | --- | --- |
| "The joint plan makes more money for both, so the fight is over." | Both accept the bigger total but disagree over who gets how much. | Does the dispute remain on the clause that splits the money? |
| "Dev is on the chart, so Dev decides." | Someone else's approval controls what happens. | Whose "no" actually stops a decision? |
| "We proved it logically, so objectors must be confused." | They understand, but the plan cuts their bonus or threatens their pride as expert problem-solvers. | Can they restate the argument accurately and still object? |

A larger total does not by itself settle the split. A chart does not by itself show influence. A sound argument does not by itself remove a personal loss. In the third row, an accurate restatement counts against confusion, but you still need to check *which* loss, if any, is driving the objection.

#### Faded step: the public statement

> [!question] Finish the analysis  
> A bakery chain receives a complaint on Thursday about nuts missing from a label.
>
> 1. On Friday, it removes the product from its shelves. *(Action)*
> 2. On Monday, it posts: "Customer safety is our top priority." *(Quote)*
> 3. A reporter writes: "The chain stayed silent all weekend to protect sales."
>
> Tag line 3, splitting it if needed. Then give one rival explanation and one deciding fact.

> [!check]- Answer & Why  
> **Split:** publishing that sentence is the reporter's **quote**. Inside it, "no public statement over the weekend" is a reported **action**, and "to protect sales" is an **inferred motive**.
>
> **One rival:** the chain was waiting for a lab result before making a public statement.
>
> **Deciding fact:** when did the result arrive, and when was a statement ready? A result arriving Monday, with documents showing the chain was waiting for it, would support the rival. A statement ready Friday but held after a discussion about weekend sales would support the reporter.
>
> **Why the other lines are not enough:** removing the product does not explain the public silence, and saying safety comes first does not show what drove the timing.

### Exit Check (Production & Transfer)

> [!question] A paused warehouse move
>
> 1. Lena, head of operations, writes: "We are pausing the move to protect service quality."
> 2. Her email was sent two days after the finance chief asked for a revised moving budget.
> 3. Lena cancelled the moving company's booking.
> 4. A warehouse staff representative says: "Management backed down because of us."
>
> A teammate concludes: "Lena caved to Finance. Service quality is a cover story."
>
> **A. Apply:** tag lines 1–4. Then test your teammate's conclusion with a rival and a deciding fact.
>
> **B. Explain:** why does a good match with the timing not establish the teammate's motive?

> [!check]- Answer & Why  
> **A.** Line 1 is a **quote**. Line 2 records **actions and their timing**. Line 3 is an **action**. Line 4 is a **quote** that contains an inferred motive: the representative's claim about why management changed course.
>
> "Caved to Finance" is also an inferred motive. A rival is that the new warehouse was not ready to ship orders reliably.
>
> A useful deciding fact is whether a readiness problem was recorded *before* the finance request, and what condition must be met to restart the move. An earlier failed shipping test, with restart tied to fixing it, would support the quality explanation. No recorded readiness problem, with restart tied only to budget approval, would favor the finance explanation. Both pressures could also be real.
>
> **B.** Different causes can produce the same timing. The finance request might cause the pause, or Lena might have already been preparing it for another reason. Order in time makes a cause possible but does not single it out.

### Retention Anchors

**Core pieces**

- **Quote:** someone said or wrote it. This does not make its contents true.
- **Observed action:** someone did, or did not do, something.
- **Inferred motive:** a guess about why.
- **Rival explanation:** another cause that could produce the same record.
- **Deciding fact:** a finding that helps tell the explanations apart.

**Cause-and-effect links**

- Loaded wording hides a guess inside an action, so split the line.
- Several causes can produce one behavior, so a good fit is not proof.
- Different causes call for different repairs, so check before acting.

**Limits**

- A stated motive may be true. It still counts as one explanation to check.
- Two explanations may both be true.
- A secondhand account is a report until you check it.
- If no deciding fact is available, write "motive unknown" and prefer a next step that makes sense under either explanation.

**Three-question habit:** *What was said or done? What am I guessing? What would show that another explanation fits better?*
