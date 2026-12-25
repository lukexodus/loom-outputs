## Leakage: development cases versus held-out cases

### Advance Organizer

You can now turn messy logs into failure modes, slices, and test cases. A **test case** records the input, the context the application receives, the slice tags, and the acceptance criteria that decide pass or fail.

The next natural step is to run the cases, fix the prompt, and run them again. That step creates a problem. The cases you used to make the fix can no longer tell you how well the fix works on new inputs. This unit explains why, and how to set some cases aside so that you can still find out.

```text
logs → failure modes → slices → test cases → [ SPLIT THE CASES ] → tune the prompt → measure
                                               you are here
```

> [!question] Entry Prediction  
> Your prompt passes 12 of 20 test cases. You edit it, rerun, and repeat until it passes 19 of 20. A colleague then runs the final prompt on 20 **new** cases from the same logs.
>
> Will the new score be close to 19, clearly below 19, or close to 12? Write down a number and one reason before reading on.
>
> > [!check]- Answer & Why  
> > The best prediction is **clearly below 19**. You chose every edit by looking at those 20 cases, so the prompt is fitted to them in a way it is not fitted to new ones.
> >
> > How far below depends on the edits. General rules may keep much of the gain. Edits that only describe the cases you saw may leave the new score close to 12.

### Intuition to Formalism

#### Concrete: one failure, two possible fixes

The application is a returns assistant for an online kitchen shop. The policy says returns are accepted within 30 days of **delivery**.

```text
trace T-014
retrieved context: "Returns are accepted within 30 days of delivery."
user:       ordered the blender june 2, got it june 9. its july 5, can i still return??
completion: Sorry, the 30-day window from your June 2 order has closed.
expected:   Yes. Delivery was June 9, so the window runs through July 9.
```

The first upstream failure is that the model counted from the order date. Here are two edits you could add to the system message.

```text
Edit A: If a customer ordered on June 2 and received the item on June 9,
        count from June 9.

Edit B: Count the 30 days from the delivery date, never the order date.
        If the delivery date is unknown, ask for it.
```

Both edits can make T-014 pass. Now a new message arrives from a different customer:

```text
user:       Placed the order March 3, courier dropped it off March 15.
            Still OK to send it back on April 10?
with Edit A: No, the 30 days from March 3 ended on April 2.
with Edit B: Yes, delivery was March 15, so you have until April 14.
```

(These outputs are illustrative.) Edit A describes one case. Edit B states a rule. A rerun of T-014 shows "pass" for both, so **the case you fixed cannot tell them apart**.

#### Representational: the score table

Suppose you had set aside 20 other cases before editing anything, and never looked at them. After seven prompt versions you see this:

| Prompt version | 20 cases you tuned on | 20 cases set aside |
| --- | --- | --- |
| v1 (starting prompt) | 12/20 = 60% | 12/20 = 60% |
| v7 (final prompt) | 19/20 = 95% | 14/20 = 70% |
| Apparent gain | +35 points | +10 points |

The numbers are invented to show the pattern. The left column says the prompt is nearly finished. The right column says new customers still hit failures often.

The two groups have names:

- The **development split** (or "dev split") is the group of cases you are allowed to read, learn from, and tune against.
- The **held-out split** is the group you keep away from all prompt work, and use only to measure the result.

A "split" is one of the parts you get when you divide a dataset.

```mermaid
flowchart TD
    A["Test cases, with near-copies grouped"] --> B{"Split once, before any prompt edit"}
    B --> D["Development split"]
    B --> H["Held-out split"]
    D --> R["Run the prompt and read traces"]
    R --> E["Edit the prompt"]
    E --> R
    E --> F["Freeze the final prompt"]
    F --> S["Run on held-out and record the score"]
    H --> S
    H -. "LEAK: reading, copying, or choosing edits by held-out results" .-> E
```

The solid arrows are allowed. The dotted arrow is the one you must prevent.

#### Abstract: the invariant rule

> **A case is evidence about new inputs only if neither its content nor its result influenced the prompt being scored.**

When information about a case finds its way into the prompt, that is called **leakage**. When it happens through your own editing and choosing, it is **contamination through prompt tuning**. A contaminated case still runs and still prints pass or fail. What it loses is its ability to stand in for an input you have never seen.

### First-Principles Mechanism & Misconceptions

A development score can be inflated in two separate ways.

#### Way 1: the edit is shaped to the case

You read a failing trace and write words that make *that* trace pass. Those words can depend on details that new inputs will not share: the dates, the product, the phrasing. Edit A is the extreme form. Pasting a test case into the prompt as a worked example is another.

Even Edit B gets some advantage. You wrote it while looking at particular wordings, and you kept it because it handled them.

#### Way 2: you keep the lucky results

Model output is sampled, so the same prompt can pass a case on one run and fail it on the next. Suppose a case passes 50% of the time and you keep editing trivially and rerunning until it passes. The chance of at least one pass in three tries is:

$$
1 - 0.5^3 = 0.875
$$

You would see a "fix" 87.5% of the time, although nothing improved.

The same thing happens with whole prompt versions. This script creates 10 versions that are **equally good** (each passes any case with probability 0.7), picks the one with the best score on 20 cases, and then scores that winner on 20 fresh cases.

```python
import random

random.seed(7)
TRUE_RATE = 0.7   # every version is exactly this good

def score(n_cases):
    passes = 0
    for i in range(n_cases):
        if random.random() < TRUE_RATE:
            passes = passes + 1
    return passes

trials = 10000
dev_total = 0
fresh_total = 0
for t in range(trials):
    best = 0
    for version in range(10):
        s = score(20)
        if s > best:
            best = s
    dev_total = dev_total + best
    fresh_total = fresh_total + score(20)   # the winner on unseen cases

print(dev_total / trials / 20)     # about 0.85
print(fresh_total / trials / 20)   # about 0.70
```

Choosing the winner manufactured about 15 points out of nothing. The fresh cases played no part in the choice, so they show the true 70%.

This simulation treats the versions as unrelated. Real versions of one prompt behave similarly, so the size of the inflation will differ. The cause is the same: **picking the highest score also picks up good luck.**

#### Misconception: "It passes everything I tuned against, so it improved in general"

**Predict.** A prompt goes from 12/20 to 20/20 on its development cases. What does this show about tomorrow's customers?

**Refute.** By itself, very little. Edit A-style patches could produce 20/20 while every new date question still fails. Keeping lucky reruns could produce part of the gain with no change in behavior.

**Repair.** Say exactly what was shown: "v7 now passes the cases I used to build it." For a claim about new inputs, report the held-out score.

#### A tempting escape that fails: "My cases were a random sample"

Random sampling protects against hand-picking when the cases are **drawn**. Tuning happens **afterwards** and changes the prompt to suit those particular cases. A sample can be perfectly random and still be contaminated.

A confidence interval does not help either. Resampling the development results shows how much the score varies with which cases were drawn. It cannot detect that the prompt was fitted to them.

#### Boundary conditions

- **Development scores are still useful.** They show whether a fix works on the failure you targeted and whether an earlier fix has stopped working.
- **The overstatement is an average tendency.** In one particular run, chance can put the held-out score above the development score.
- **A clean held-out score is still uncertain.** For 14/20, a 95% interval is roughly 50% to 90%. The 12 to 14 gain in the table is weak evidence of any improvement.
- **Held-out cases only represent where they came from.** If the input mix shifts next month, an old held-out split will not reveal it.

### Worked Example: splitting the returns log

You start with a 50-row CSV log. Here are three of its rows:

```text
row,ticket,user_message
07,A-311,"ordered june 2 got it june 9, can i still return on july 5??"
08,A-311,"ordered june 2 got it june 9, can i still return on july 5??"
19,A-340,"Ordered June 2, got it June 9. Can I still return July 5?"
```

**Step 1: remove duplicates and group near-copies.** Row 08 repeats row 07, so drop it. Row 19 is the same question with tidier typing. *Why:* if row 07 lands in development and row 19 in held-out, you have tuned against a held-out case without noticing. Keep one of them, or keep both in the same split. In this example, cleaning leaves 40 distinct cases.

**Step 2: split within each slice.** *Why:* a plain random split could put most damaged-item cases on one side.

| Slice | Cases | Development | Held-out |
| --- | --- | --- | --- |
| Date counting | 16 | 8 | 8 |
| Damaged item | 12 | 6 | 6 |
| Refund demand | 8 | 4 | 4 |
| Other | 4 | 2 | 2 |
| **Total** | **40** | **20** | **20** |

**Step 3: let a seed choose, then save the choice.** *Why:* choosing by hand invites you to put the hard or confusing cases wherever suits you. A seed makes the choice repeatable.

```python
import random

def split_slice(case_ids, seed):
    ids = sorted(case_ids)      # same starting order every time
    random.seed(seed)
    random.shuffle(ids)
    half = len(ids) // 2
    return ids[:half], ids[half:]   # first half: dev, rest: held-out
```

Run this once for each slice, then write the result into each record of the versioned JSONL file:

```json
{"id": "C-027", "slice": "damaged-item", "split": "heldout", "input": "...", "context": "...", "acceptance": "..."}
```

**Step 4: tune on development only.** Read its traces, edit, and rerun as often as you like. *Why:* this is what the split is for.

**Step 5: freeze the prompt, then run the held-out split.** Run v1 and v7 on it and record pass counts. *Why:* v1 gives a fair starting point. Because no further edit depends on these results, they stay clean.

**Step 6: report both, with labels.** "Development 19/20 (used for tuning). Held-out 14/20 (not used for tuning)." *Why:* a bare "95%" would invite the reader to expect 95% on new inputs.

#### Faded example: you finish the split

These six damaged-item inputs need splitting:

| ID | Input | Note |
| --- | --- | --- |
| r1 | my kettle arrived cracked, what now | real |
| r2 | My kettle arrived cracked. What now? | real |
| r3 | toaster lid was bent straight out of the box | real |
| r4 | blender jug shattered in transit | real |
| r5 | got a dented air fryer, need a swap | real |
| r6 | The jug of my blender broke during shipping. | synthetic rewrite of r4 |

> [!question] Complete the split  
> The first grouping is done for you: r1 and r2 form one group. Finish the grouping, say how many groups go to each split, and say what the seeded shuffle should shuffle.
>
> > [!check]- Answer & Why  
> > The groups are {r1, r2}, {r3}, {r4, r6}, and {r5}. That is 4 groups, so 2 go to each split.
> >
> > Shuffle the **groups**, not the rows. r6 was made from r4, so an edit that fits r4 is likely to fit r6 too. Separating them would let development work leak into the held-out score. A synthetic label records where r6 came from, but it does not make r6 independent.

### Contrasting Cases

| What happened | Held-out still clean? | Why |
| --- | --- | --- |
| You read a failing **development** trace and wrote Edit B | Yes | Development cases exist to be learned from. Their score is optimistic, but held-out is untouched. |
| You read a failing **held-out** trace and wrote a good general rule | No, for that case at least | The rule's quality does not matter. The case shaped the prompt. |
| You never read held-out traces, but undid an edit because the held-out score fell | No | Its results chose the prompt. This is Way 2. |
| You pasted a held-out input into the prompt as an example | No | The prompt now contains the test itself. |
| You froze the prompt, ran held-out, and recorded the score | Yes | Nothing flowed back into the prompt. |

**When contamination happens,** move the affected cases into the development split and replace them with fresh, unused ones in the same slices. If scores from the whole held-out split have been steering your edits, replace the whole split. Deleting a line from the prompt does not reliably restore cleanliness, because your later choices may already depend on what you learned.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Name the two ways a development score gets inflated. Why does a clean held-out case avoid both?
>
> > [!check]- Answer & Why  
> > First, edits are shaped to the details of the cases you read. Second, you keep the versions and reruns that scored well, including the ones that scored well by luck.
> >
> > A clean held-out case shaped no edit and decided no choice. Its wording could not be fitted, and its luck could not be selected.

> [!question] 2. Discrimination  
> Ana tunes for a week using development traces only. She then runs held-out once and gets 13/20. Ben checks the held-out score after every edit, never opens a held-out trace, and keeps only edits that raise it. He ends at 18/20. Which number better predicts performance on new inputs?
>
> > [!check]- Answer & Why  
> > **Ana's 13/20.** Ben used his "held-out" split to choose the prompt, so it became a second development split. Not reading traces avoids Way 1 but not Way 2. His higher number is not evidence that his prompt is better than hers.

> [!question] 3. Novel transfer  
> A teammate's assistant turns meeting notes into action items. She says: "I randomly sampled 50 cases from our logs, tuned for two weeks, and now 48 pass. We can expect about 96% in production." What is wrong, and what should she do now?
>
> > [!check]- Answer & Why  
> > All 50 cases were used for tuning, so 96% describes fit to those cases. Random sampling does not undo that.
> >
> > She should draw new cases from log entries that played no part in her work, excluding near-copies of the 50. She should then run the frozen prompt on them, check them against the same acceptance criteria, and report that score with its interval. The original 50 remain useful as development cases.

> [!question] 4. Spiral link: spot checks  
> Earlier you saw why five good spot checks prove little. If a prompt truly fails 20% of new inputs, how often would five random checks all pass? Why are 20 passing **tuned** cases a different problem, rather than just a bigger sample?
>
> > [!check]- Answer & Why
> >
> > $$
> > 0.8^5 \approx 0.33
> > $$
> >
> > About one time in three, five random checks would show no failures. That is a problem of **too few** cases, and adding more random, untouched cases helps.
> >
> > Tuned cases have a problem of **bias**. The multiplication above assumes each check is an independent draw from the prompt's behavior on new inputs. Cases you edited the prompt to pass are not such draws, so 20 or 200 of them do not repair this.

### Retention Anchors

**Primitives**

- **Development split:** cases you may read and tune against.
- **Held-out split:** cases that influence no prompt decision, used to measure.
- **Contamination through prompt tuning:** a case's content or result has shaped the prompt.

**Causal edges**

- Edit to fit seen cases → development score rises more than performance on new inputs.
- Keep the best of many tries → good luck is counted as improvement.
- Held-out result changes the prompt → that case is now a development case.
- Near-copies cross the split → tuning leaks into the measurement.

**Refuted beliefs**

- "Passing my tuned cases shows general improvement." It shows fit to those cases.
- "They were randomly sampled, so tuning on them is harmless." Sampling cannot protect against edits made afterwards.
- "I never read the held-out traces, so it is clean." Choosing edits by its score also contaminates it.
