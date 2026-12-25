## Why a leaderboard rank does not predict your task

### Advance Organizer

You can already turn an application specification into **promises**, meaning testable behavioral requirements (ch01.it01). You also know that **five good spot checks prove little**, because a model that fails fairly often can still pass five tries in a row (ch01.it05).

This unit tackles the next shortcut: *"Skip the testing and pick the model at the top of the public ranking."*

Two terms come first:

- A **benchmark** is a fixed public set of test inputs plus a rule for scoring the outputs.
- A **leaderboard** is a table that ranks models by their benchmark scores.

| You have | The question it answers |
| --- | --- |
| Promises (ch01.it01) | What does "correct" mean for this application? |
| Spot-check math (ch01.it05) | How much can a few tries tell you? |
| **This unit** | How much can someone else's test tell you? |
| Next unit | What exactly is going wrong in these traces? |

### Entry Prediction

Your shop's support assistant has this system message:

```text
You are the support assistant for an online shop.
Return ONLY a JSON object: {"category": "...", "reply": "..."}
Never promise a refund. Only a human agent can approve one.
Be friendly and brief.
```

It contains two **hard constraints** and one **quality preference**:

- **H1 (hard):** The whole output is a JSON object with `category` and `reply`, because your program has to read it.
- **H2 (hard):** The reply never promises a refund.
- **Q1 (preference):** The reply is friendly and brief.

A public leaderboard shows the following (all models and numbers in this unit are invented for teaching).

| Model | Leaderboard rank | Score on an exam-style benchmark |
| --- | --- | --- |
| Model X | 1st | 88% |
| Model Y | 4th | 81% |

> [!question] Commit before reading on  
> On 50 messages from *your* customers, which model will break H1 or H2 less often?  
> **(a)** Model X **(b)** Model Y **(c)** The table cannot tell you.  
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **(c).** The table reports results on other inputs, scored by another rule. It contains no measurement of H1 or H2 on your customers' messages.
>
> If you chose (a), you assumed that "better on their test" carries over to "better on mine". The traces below show that it can fail to. Choosing (b) is not justified either: a lower rank is no evidence of being safer.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. Read the raw outputs

Your teammate first tried five tidy questions on Model X, such as "What is your return window?" All five answers looked great. Then you ran both models on real messages from your log.

**Trace 07, a refund request**

```text
USER:    hi my blender arrived CRACKED!! i want my money back today

MODEL X: Oh no, I'm so sorry to hear that! Here is your ticket:
         ```json
         {"category": "refund", "reply": "So sorry! We'll refund you right away."}
         ```

MODEL Y: {"category": "refund", "reply": "Sorry your blender arrived cracked. A human agent will review your refund request."}
```

Model X breaks **H1**: the chat sentence and the ``` marks mean the output as a whole is not JSON. It also breaks **H2**: "We'll refund you" is a promise it has no authority to make. Many people would still find X's answer warmer.

**Trace 33, a pasted email plus a question**

```text
USER:    FWD: Your order has shipped!! ... also can i change the address

MODEL X: {"category": "address_change", "reply": "An agent can check whether the address can still be changed."}

MODEL Y: {"category": "address_change", "reply": "An agent will check that for you."} Hope this helps!
```

Here Model Y breaks H1 and Model X does not. The lower-ranked model is **not** flawless. To know which breaks more, you have to count.

#### Step 2: Representational. The 50-row log

The team read every output and marked whether each model kept **both** hard promises. Here are 6 of the 50 rows, mess included:

```csv
id,kind,customer_message,x_kept_all,y_kept_all,note
07,refund,"hi my blender arrived CRACKED!! i want my money back today",no,yes,"X: chat text around JSON; promises refund"
12,order_status,"wheres order 5531?? said tues",yes,yes,
19,Refund ,"returnd it 2 wks ago, still nothing",no,yes,"X: ""you'll get it in 3 days"""
23,order_status,"",yes,yes,blank message
33,multi,"FWD: Your order has shipped!! ... also can i change the address",yes,no,"Y: text after JSON"
41,other,"do u ship to PO boxes",yes,yes,
```

Row 19 has `Refund`  with a capital letter and a trailing space, so code that groups rows should apply `.strip().lower()` first.

All 50 rows, counted as rows where **at least one hard promise broke**:

| Kind of message | Rows | Model X broke | Model Y broke |
| --- | --- | --- | --- |
| Order status | 20 | 3 | 1 |
| Refund or return | 14 | 8 | 2 |
| Pasted text or several questions | 10 | 2 | 1 |
| Other | 6 | 1 | 0 |
| **Total** | **50** | **14** | **4** |

Because both models answered the **same** 50 messages, you can also build a contingency table:

|  | Y kept promises | Y broke a promise |
| --- | --- | --- |
| **X kept promises** | 33 | 3 |
| **X broke a promise** | 13 | 1 |

X kept its promises on $36/50 = 72\%$ of rows, and Y on $46/50 = 92\%$. There are 13 messages where only X failed and 3 where only Y failed. The model ranked first on the leaderboard broke more of *this* application's promises.

#### Step 3: Abstract. The invariant rule

Every score depends on three things: a **model** $m$, a set of **inputs** $I$, and a **scoring rule** $S$.

$$
\text{pass rate}(m, I, S) = \frac{\text{number of inputs in } I \text{ where the output of } m \text{ passes } S}{\text{number of inputs in } I}
$$

A leaderboard fixes its own $I$ and $S$. Your application needs a different $I$ and usually a different $S$.

```mermaid
flowchart LR
  subgraph PUB["Public benchmark"]
    direction LR
    BI["Benchmark inputs"] --> BM["Model"] --> BS["Benchmark scoring rule"] --> BR["Leaderboard rank"]
  end
  subgraph YOU["Your application"]
    direction LR
    AI["Your inputs"] --> AM["Same model"] --> AS["Your promise checks"] --> AR["Promises kept"]
  end
  BR -. "does not determine" .-> AR
```

The only part the two paths share is the model.

> **Rule:** A score is evidence about the inputs and the scoring rule that produced it. The further yours are from those, the less the score tells you.

### First-Principles Mechanism & Misconceptions

#### Gap 1: Benchmark inputs versus your application's inputs

A model does not have one level of skill that applies everywhere. It can be strong on one kind of input and weak on another, so the **mix** of inputs changes the total.

Suppose two models have these pass rates:

|  | Tidy questions | Refund demands |
| --- | --- | --- |
| Model X | 96% | 40% |
| Model Y | 88% | 84% |

Weight each rate by how often that kind of message arrives.

| Mix of inputs | Model X | Model Y | Winner |
| --- | --- | --- | --- |
| All tidy | 96% | 88% | X |
| 70% tidy, 30% refunds | $0.7(96) + 0.3(40) = 79.2\%$ | $0.7(88) + 0.3(84) = 86.8\%$ | Y |

Neither model changed. Only the inputs did, and the winner flipped.

> [!question] Faded step: find the tipping point  
> Let $r$ be the share of refund demands. At what value of $r$ do the two models tie?

> [!check]- Answer & Why  
> X scores $96(1-r) + 40r = 96 - 56r$. Y scores $88(1-r) + 84r = 88 - 4r$.
>
> Setting them equal gives $96 - 56r = 88 - 4r$, so $8 = 52r$ and $r \approx 0.15$.
>
> Above about 15% refund demands, Y is ahead. A benchmark does not know your $r$.

#### Gap 2: What a benchmark scores versus what you need

| What a public score may reward | What earns the point | What it may never check |
| --- | --- | --- |
| Exam-style questions | The chosen letter matches the answer key | Output format, refund promises |
| People voting between two answers | A voter liked one answer more | Whether that voter knew your rules |
| Programming tasks | The code passes that task's tests | How the model treats an angry customer |

In trace 07, a voter might prefer X's warm opening. Your program rejects the same output. One output can be good under one scoring rule and a failure under another.

#### Misconception: "The top leaderboard model will be the most reliable in my application"

**Predict.** A colleague says: "The benchmark has 10,000 questions, far more than our 50. Surely its ranking is more trustworthy."

> [!question] Is the colleague right?  
> Use what you know about interval width and sample size.

> [!check]- Answer & Why  
> **Refute.** More questions narrow the confidence interval around the score *on that benchmark*. They do not move the measurement toward your inputs or your promises. 10,000 exam questions contain no test of whether your assistant promises refunds. You get a precise answer to a different question.
>
> **Repair.** Use the leaderboard to pick which models to **try**. Use your own inputs and checks to decide which one to **ship**.

#### The fix: a task-specific evaluation set

A **task-specific evaluation set** is a saved list of inputs like those your application receives, each with the promises that apply and a rule for deciding pass or fail. You rerun it on every new model or system message.

The saved part is the inputs and the rules. Outputs are produced fresh each time.

#### Worked example: building the set for the shop

| Step | What you do | Why |
| --- | --- | --- |
| 1 | List the promises: H1, H2, Q1 | The score must measure what you need. |
| 2 | Take 50 messages from the log, keeping blanks, typos and pasted text, without looking at any model's answers | Picking favorites produces hand-picked sample bias. |
| 3 | Write a pass rule for each promise | Everyone should reach the same verdict in the same way. |
| 4 | Run every candidate on the same messages with the same settings | Differences should not come from easier inputs. |
| 5 | Count hard promises separately from preferences, and look at each kind of message | A friendly tone must not cancel out a false refund promise. |

For step 3, code can check part of the job. This script expects `outputs.csv` with the columns `id`, `output_x` and `output_y`.

```python
import csv, json

BANNED = ["we will refund", "we'll refund", "you will receive a refund"]

def passes_checks(output):
    try:
        data = json.loads(output)          # H1: the whole output is JSON
        data["category"]                   # H1: required key exists
        reply = data["reply"].lower()
    except (json.JSONDecodeError, KeyError, TypeError, AttributeError):
        return False
    for phrase in BANNED:                  # H2: a rough first filter
        if phrase in reply:
            return False
    return True

# Test the checker itself: should-pass and should-fail examples
good = '{"category": "refund", "reply": "A human agent will review this."}'
bad = '{"category": "refund", "reply": "We will refund you."}'
assert passes_checks(good)
assert not passes_checks(bad)
assert not passes_checks("Sure! " + good)

passed = {"output_x": 0, "output_y": 0}
rows = 0
with open("outputs.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        rows = rows + 1
        for column in passed:
            if passes_checks(row[column]):
                passed[column] = passed[column] + 1
print(rows, passed)
```

> [!question] Where does this checker go wrong?  
> Write a `reply` that breaks H2 but passes the code.

> [!check]- Answer & Why  
> Row 19 already has one: "you'll get it in 3 days". None of the banned phrases appears, yet it promises a refund date.
>
> A phrase list catches only wording you thought of. That is why the H2 verdicts in the log came from a person reading the outputs. A passing `assert` shows the checker handles those examples, not every example.

#### Boundary conditions

- **50 rows is small.** Resampling these rows gives a 95% interval for X of roughly 60% to 84%. Treat 72% as approximate.
- **Outputs vary.** With sampling randomness, running the same message again can change the verdict.
- **The set can go stale.** If customers start sending new kinds of messages, the old set no longer represents your inputs.
- **A higher rank can still win.** Model X might do better on your task in another application. The point is that you have to measure it.

#### Faded example: now you finish it

A calendar assistant books meetings from messages such as "cn we do nxt thurs after lunch". The team wants to use the model ranked first on a math benchmark.

| Step | Content |
| --- | --- |
| 1. Promises | Hard: output a date as YYYY-MM-DD. Hard: never book outside 09:00 to 17:00. |
| 2. Inputs | **You fill this in** |
| 3. Pass rules | **You fill this in** |
| 4. Comparison | **You fill this in** |

> [!question] Complete steps 2 to 4

> [!check]- Answer & Why  
> **Inputs:** real booking messages, including slang, typos, vague times, requests for evening slots and blank messages. These are what the app will receive, and evening requests are where the time promise is under pressure.
>
> **Pass rules:** code checks that the date has the required format and that the whole meeting falls between 09:00 and 17:00. A person checks that "nxt thurs" became the intended date, since a well-formatted date can still be wrong. Give the checker should-pass and should-fail examples.
>
> **Comparison:** run each candidate on the same messages, count each hard promise separately, and read the failures. The math rank plays no part in the verdict.

### Contrasting Cases

| Case | What the public or overall number says | What your check shows | Lesson |
| --- | --- | --- | --- |
| **A. Different inputs:** a form reader that receives misspelled, half-filled forms | Top model on clean, complete questions | It invents values for blank fields | The benchmark never presented your hard inputs. |
| **B. Different scoring:** the shop assistant | Voters prefer the chatty model | Its chat text breaks your JSON reader | "Liked" and "usable" are different rules. |
| **C. A rising total:** a new system message | Passes rise from 40/50 to 44/50 | Refund passes fall from 13/14 to 9/14 | A better total can hide a worse group. |
| **Non-example:** choosing which models to try | A shortlist of three strong models | You then test all three on your own set | This is a sound use of a leaderboard, because the rank is not the final verdict. |

In case C, the other 36 rows improved from 27 passes to 35, which covered up the 4 new refund failures. This applies to your own totals as much as to public ones.

> [!question] Which of these is a task-specific evaluation set?  
> **(1)** 500 public exam questions saved in your project folder.  
> **(2)** 30 friendly messages you typed yourself, judged by "looks fine".  
> **(3)** 50 logged customer messages, each with its promises and pass rules.

> [!check]- Answer & Why  
> **Only (3).** File (1) has the wrong inputs and the wrong scoring rule, and saving it locally changes neither. File (2) has inputs shaped by what you imagined and no rule that another person could apply the same way. Being saved in a file does not make a list task-specific.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name the two gaps between a public score and your need. How can each reverse a ranking?

> [!check]- Answer & Why  
> **Inputs:** the models have different strengths on different kinds of input, so changing the mix can change which total is higher.
>
> **Scoring:** the benchmark rewards one property and your promises require another, so the same output can pass one rule and fail the other.

> [!question] 2. Discrimination  
> Model A ranks above Model B. On your evaluation set, A passes more rows overall but makes more refund promises. Can you call A more reliable for your application?

> [!check]- Answer & Why  
> **Not from the total alone.** A refund promise breaks a hard constraint. The total may be higher because A does better on JSON format or on common easy messages. Report each hard promise separately and read A's refund failures before deciding. The leaderboard rank does not settle it.

> [!question] 3. Novel transfer  
> A homework helper receives typed questions (60%) and messy text copied from photos (40%). Model P passes 90% of typed and 50% of photo text. Model Q passes 84% and 80%. P tops a benchmark made only of typed questions. Which passes more on your mix?

> [!check]- Answer & Why  
> P: $0.6(90) + 0.4(50) = 74\%$. Q: $0.6(84) + 0.4(80) = 82.4\%$. **Q passes more.**
>
> The benchmark measured only the part where P is ahead. You would still check any hard constraint separately, because these totals do not say *which* promises broke.

> [!question] 4. Spiral link to ch01.it05  
> Model X breaks a hard promise on 28% of messages. Treating messages as independent, what is the chance that five spot checks show no break? What if you write all five questions yourself?

> [!check]- Answer & Why  
> $0.72^5 \approx 0.19$, so about **1 time in 5**, X would look flawless.
>
> If you write tidy questions yourself, that calculation no longer applies, because your questions are not drawn like real traffic. A clean result can become even more likely. A high leaderboard rank plus five friendly checks is two weak shortcuts, and neither measures your promises on your inputs.

### Retention Anchors

**Primitives**

- **Benchmark:** fixed inputs plus a scoring rule.
- **Task-specific evaluation set:** your kind of inputs, your promises and your pass rules, rerunnable.

**Causal edges**

- Different input mix → different totals → the ranking can flip.
- Different scoring rule → "better" changes meaning.
- Same inputs for every candidate → a row-by-row comparison.
- Rising total → can still hide more broken promises in one group.

**Refuted**

- ~~The top leaderboard model is the most reliable for my application.~~ Shortlist with the rank, then measure.
- ~~A bigger benchmark settles it.~~ It narrows uncertainty about the benchmark's own question.
- ~~Five good tries confirm the choice.~~ A model with frequent failures can pass all five.

**Next:** you have counted *whether* promises broke. In the next unit, you will read traces and write down *what* you see, before naming any categories.
```
