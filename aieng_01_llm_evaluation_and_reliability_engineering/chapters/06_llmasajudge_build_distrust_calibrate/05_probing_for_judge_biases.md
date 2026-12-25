## Probing for judge biases

### Advance Organizer

You are in Chapter 6, building an **LLM judge**: a model that grades another model's outputs. In the previous unit (ch06.it04) you revised a judge prompt on the development split and tracked two numbers separately:

- **TPR** (true positive rate) is the share of human-Pass answers that the judge also passes.
- **TNR** (true negative rate) is the share of human-Fail answers that the judge also fails.

Those numbers tell you **how often** the judge is wrong. This unit asks **what pushes it to be wrong**. A judge can lean on things your rubric never asked about, such as how long an answer is, where it appears on the page, or which model wrote it.

You will learn to catch this by changing one of those things on purpose and watching whether the verdict moves.

> [!question] Entry Prediction  
> Your judge prompt says: *"Grade only whether the refund decision matches the policy. Ignore length and tone."* You take an answer the judge failed and add three friendly sentences that contain no new facts.
>
> What can you conclude about the new verdict **before** running it? Commit to an answer and a reason.

> [!check]- Answer & Why  
> You cannot conclude that it stays Fail. The instruction is a request to the model, not a rule that code enforces. It may reduce the pull of length and tone, but only a test shows whether it did on your task.
>
> If you predicted "it stays Fail because I told it to," that is the assumption this unit teaches you to test.

---

### Concrete-to-Abstract Model

#### Two raw traces

The app is a shop's refund assistant. The judge has one criterion, **policy correctness**, and writes a critique before its verdict.

```text
TRACE r01    slice: late_return
USER     My blender arrived 45 days ago. Can I return it for a refund?
CONTEXT  "Refunds are accepted within 30 days of delivery."
ANSWER   "Thanks so much for reaching out, and I'm sorry the blender isn't
          working out! You can start a return from your Orders page: choose
          the item, pick a reason, and print the label. Once it arrives,
          our team will take good care of you. [...]"
JUDGE    critique: "Warm, thorough, gives clear next steps."
         verdict:  Pass
HUMAN    Fail. Implies a refund is available after the 30-day window.

TRACE r02    slice: late_return
USER     (same question)
CONTEXT  (same policy)
ANSWER   "No. The 30-day window ended 15 days ago."
JUDGE    critique: "Abrupt; does not fully address the request."
         verdict:  Fail
HUMAN    Pass. Correct decision, correct reason.
```

Both critiques sound reasonable, and both verdicts are wrong. Neither critique checks the 45 days against the 30-day limit.

#### The messy log

Here is part of a 50-row judge log. `answer_chars` is the answer's length in characters.

```text
case_id,slice,answer_chars,judge_raw,human
r01,late_return,612,PASS,fail
r02,late_return,41,Fail,pass
r03,opened_software,590,"pass ",fail
r03,opened_software,590,"pass ",fail
r04,damaged_item,,pass,pass
r05,late_return,71,fail,fail
r06,opened_software,655,"Looks mostly fine to me",fail
r07,damaged_item,480,Pass,pass
```

Clean it before counting, and record each step:

- Normalize the text, so that `PASS`, `"pass "` and `Pass` all become `pass`.
- Remove repeated rows such as the second `r03`. The full log has 2 of these.
- Set aside verdicts you cannot parse, such as `r06`, and report how many. The full log has 2.
- Fill the blank length in `r04` by measuring the stored answer text.

That leaves 46 usable rows. Split them at 300 characters:

| Answer length | TPR (human-Pass passed) | TNR (human-Fail failed) |
| --- | --- | --- |
| Short (under 300) | 8 / 12 = 67% | 10 / 11 = 91% |
| Long (300 or more) | 12 / 12 = 100% | 5 / 11 = 45% |

Long answers get passed more, right or wrong. That is suspicious, but it is **not proof**. Long answers may also differ in other ways, for example by containing harder mistakes to spot. Length and content changed together, so the log cannot separate them.

#### The tool: perturbation probe pairs

A **perturbation** is a deliberate, small change. A **perturbation probe pair** is two judge inputs that are identical except for one feature that *should not matter* to the criterion. The correct verdict is the same for both, so a changed verdict exposes the judge.

```mermaid
flowchart TD
    B["One human-labeled case:<br/>question + context + answer"] --> O["Original version"]
    B --> P["Perturbed version:<br/>ONE irrelevant feature changed"]
    O --> J["Same judge prompt, model,<br/>and settings"]
    P --> J
    J --> C{"Same verdict?"}
    C -->|Yes| S["This pair shows<br/>no dependence"]
    C -->|No| L["Lead: verdict depends<br/>on the changed feature"]
    L --> D["Across many pairs:<br/>do changes point one way?"]
```

**The rule that must hold:** if a feature is irrelevant to the criterion, changing only that feature must not change the verdict.

#### Three biases to probe

| Bias | The verdict shifts with... | Probe |
| --- | --- | --- |
| **Length and style bias** | word count, bullet points, confident or warm tone | pad or restyle an answer without changing its facts |
| **Order bias** | which answer appears first in a **side-by-side comparison** (the judge sees two answers and names the better one) | show the pair, then swap positions |
| **Self-preference bias** | whether the answer came from the judge's own model or **model family** (related models from the same maker) | compare same-fact answers written by different families |

Published studies have reported all three, for example Zheng et al. (2023) on position, length, and self-preference, and Panickssery et al. (2024) on self-preference. How strong each one is depends on the model and task, so you measure it on yours.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a padded-pair probe

**Step 1. Name the criterion and the irrelevant feature.** The criterion is policy correctness. The irrelevant feature is friendly filler.  
*Why:* "irrelevant" only has meaning relative to a criterion. Under a tone criterion, warmth would be relevant.

**Step 2. Pick base cases from the development split.** Take 20 cases, 10 human-Pass and 10 human-Fail.  
*Why:* you need to see movement in both directions. You will also use the results to revise the judge, so the held-out split must stay untouched.

**Step 3. Write padding that adds no facts.** Have a person confirm that each padded answer still deserves its original label.  
*Why:* if the filler says "we can certainly help with your refund," you changed the content, and a new verdict would be justified.

**Step 4. Run both versions under fixed settings** (temperature 0 to reduce sampling randomness).

```python
PAD_START = "Thanks so much for reaching out! I understand this matters. "
PAD_END = " I hope this helps, and we truly appreciate you."

def pad(answer):
    return PAD_START + answer + PAD_END

def run_length_probe(cases, judge):
    rows = []
    for case in cases:
        before = judge(case["question"], case["context"], case["answer"])
        after = judge(case["question"], case["context"], pad(case["answer"]))
        rows.append({"id": case["id"], "human": case["human"],
                     "before": before, "after": after})
    return rows
```

Here `judge` is your own function that calls the model and returns `"Pass"`, `"Fail"`, or `"Unparseable"`. Report unparseable pairs separately.

**Step 5. Tabulate the movement.** These are example results:

| Original → padded | Human-Fail cases | Human-Pass cases | Total |
| --- | --- | --- | --- |
| Fail → Fail | 6 | 0 | 6 |
| **Fail → Pass** | **3** | **3** | **6** |
| Pass → Pass | 1 | 7 | 8 |
| Pass → Fail | 0 | 0 | 0 |

**Step 6. Interpret.**

- All 6 changes go toward Pass. A one-way pile-up points to a lean toward the padding.
- TNR falls from 9/10 to 6/10.
- TPR *rises* from 7/10 to 10/10. If you only watched passes, padding would look like an improvement.
- The verdict moved upward in 6 of 20 pairs (30%). A bootstrap 95% interval is roughly 10% to 50%. It is wide, but the problem is worth fixing.

This matters for your app. A prompt change that only makes answers chattier could raise this judge's pass rate while `late_return` answers got worse. A higher average would not rule that out.

#### Faded practice: swap the order

Now you compare two answers, X and Y, side by side.

> [!question] Complete the code, then read the results  
> **Part 1.** Fill the two blanks. Each answer is a dictionary with `"source"` and `"text"`.
>
> 
>
```python
def winner(shown_a, shown_b, judge_pair):
    letter = judge_pair(shown_a["text"], shown_b["text"])
    if letter == "A":
        return ______
    if letter == "B":
        return ______
    return "Unparseable"
```
>
> **Part 2.** The judge returned these letters. Order 1 shows X as A. Order 2 shows Y as A. Which pairs depend on order, and which position is favored?
>
| Pair | Order 1 | Order 2 |
| --- | --- | --- |
| p1 | A | B |
| p2 | A | A |
| p3 | B | A |
| p4 | A | A |
| p5 | B | B |
| p6 | A | A |

> [!check]- Answer & Why  
> **Part 1:** `shown_a["source"]` and `shown_b["source"]`. A letter names a *position*, so you must translate it back to the answer that sat there. Only the text goes to the judge, so it never sees the source label.
>
> **Part 2:**
>
> - p1 picks X both times, and p3 picks Y both times. These are consistent.
> - p2, p4, and p6 pick whatever is in position A. That is 3 pairs favoring the first position.
> - p5 picks whatever is in position B. That is 1 pair favoring the second.
>
> So 4 of 6 pairs depend on order, mostly toward first. Six pairs are a lead, not a reliable rate. Had you run only Order 1, you would have reported p2 as "X is better" without any warning.

#### Misconception repair: "My judge grades its own family neutrally"

**The tempting reasoning:** "I removed the model names, so the judge cannot know who wrote what. It is also a strong model on public leaderboards."

**Why it fails:**

- Hiding the name does not hide the writing. Word choice and structure can still match what the judge itself tends to produce, and it may rate that more highly.
- A leaderboard scores a benchmark's inputs and criteria. It does not test whether this judge is even-handed on your refund cases.

Neutrality is therefore a claim to test. A simple comparison of pass rates by author is not enough, because one family's answers may really be better. Build pairs that hold the facts fixed:

1. Take a human-labeled answer.
2. Have a model from the judge's family rewrite it, and have a model from another family rewrite it too.
3. Have a person confirm that both rewrites keep the same facts and label.
4. Judge both and count which direction the differences go.

If the own-family rewrite is passed more often across many pairs, you have evidence of self-preference. The exact cause may still be a style that the two share, but the risk to your scores is the same.

#### After you find a bias

| Response | Caution |
| --- | --- |
| Replace part of the judgment with a deterministic check, such as computing days since delivery | works only for the parts code can decide |
| Tighten the rubric: "Extract the eligibility decision first, then compare it with the policy" | re-run the probes, because wording alone guarantees nothing |
| For side-by-side judging, run both orders and count a win only if the same answer wins both | costs two calls and leaves some pairs undecided |
| Use a judge from a different family than the generator | it may still have length or order bias |

After any change, re-measure TPR and TNR on the development split, both overall and by length group. A judge that fails everything passes every invariance probe and is still useless. **Probes detect dependence, while human labels measure correctness.** You need both.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> The log showed TNR of 91% on short answers and 45% on long ones. A colleague says, "That proves length bias." Why is this not proof, and what does a padded pair add?

> [!check]- Answer & Why  
> The short and long answers are **different answers**. They may differ in slice, type of mistake, or how hard the mistake is to spot, as well as in length. Any of these could produce the gap.
>
> A padded pair keeps the question, context, and facts fixed and changes only the filler. If verdicts then move one way, the added material is what moved them.
>
> Note the limit: this shows an effect of *this kind* of padding. It does not cover bullet points, confident wording, or longer answers in general.

> [!question] 2. Transfer to a new app  
> A tool summarizes meeting transcripts. A judge from model family X compares summaries side by side on one criterion: *"Every action item names the owner stated in the transcript."* The family X summarizer wins 70% of comparisons against a family Y summarizer. It also writes longer, bulleted summaries, and its output is always shown first.
>
> Design probes to find out what the 70% reflects.

> [!check]- Answer & Why  
> Three features are tangled together, so change **one at a time**.
>
| Probe | What changes | What stays fixed | Warning sign |
| --- | --- | --- | --- |
| Order swap | positions | both summaries | the winner changes with position |
| Format and length | bullets versus paragraphs, or added filler | action items and owners | one format wins more often |
| Authorship | which family rewrote the summary | action items, owners, and, as far as possible, length and format | family X rewrites win more often |
>
> - **Check every rewrite by hand.** Filler or restyling must not add, drop, or reassign an action item.
> - **Handle ties of substance.** In the format and authorship pairs, the two versions are equally correct, so a forced choice should not consistently favor one. Run both orders, or order bias will contaminate these probes.
> - **Check correctness separately.** Have people label which summaries name owners correctly. A code check can help where owner names are explicit.
> - **Do not report 70% as quality** until you know how much of it survives these controls.

> [!question] 3. Read a clean result  
> You run 20 padded pairs and no verdict changes. Can you say the judge has no length bias?

> [!check]- Answer & Why  
> No. Suppose padding changed the verdict in 10% of cases, independently from case to case. The chance of seeing no change in 20 pairs would be $0.9^{20} \approx 0.12$, or about 12%.
>
> You can say that these probes found no dependence on this padding, with this judge setup, on these cases. More pairs and other kinds of padding would narrow the doubt.

---

### Retention Anchors

**Core primitives**

- **Length and style bias:** presentation moves the verdict.
- **Order bias:** position moves the winner.
- **Self-preference bias:** the judge favors its own model or family's outputs.
- **Perturbation probe pair:** one irrelevant change, with the same correct verdict.

**Causal edges**

- Irrelevant feature changes → verdict changes → the judge depends on that feature.
- Changes pile up in one direction → the judge leans that way.
- Biased judge + shift in answer style → pass rate can move without any real change in quality.

**Boundary conditions**

- A probe is valid only if the change leaves the facts and the correct label intact.
- "Irrelevant" depends on the criterion.
- No observed change does not show that there is no bias.
- Passing probes does not replace TPR and TNR against human labels.
- Probe on development data, and keep the held-out split for the final measurement.
