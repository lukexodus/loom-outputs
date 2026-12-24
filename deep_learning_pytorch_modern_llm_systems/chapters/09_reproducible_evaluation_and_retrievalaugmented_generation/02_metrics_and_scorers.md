## Metrics and Scorers

### Advance Organizer

**Where you are.** The evaluation harness (ch09.it01) gave you a versioned evaluation set, a run manifest and per-example logging. So you can record exactly what a model produced. This unit decides **how much credit each output gets**.

**Spiral link.** In ch06.it02, the bigram baseline predicted the next token from the previous one. You judged it by the probability it gave to the true text (loss, perplexity). Here you judge the text a model actually **writes**.

| Term | Plain meaning | Example |
| --- | --- | --- |
| Output (prediction) | What the model wrote | `The capital is Paris` |
| Reference | An answer accepted in advance as correct | `Paris` |
| Scorer | A rule or procedure that gives one output a number | "1 if identical, else 0" |
| Metric | The summary number over all items | the mean score, 0.6 |
| Label | A correct/incorrect verdict on one output | a person marks it "correct" |

> [!question] Entry Prediction  
> Two models answered the same five questions, giving ten outputs.
>
| # | Question | Reference | Model A | Model B |
| --- | --- | --- | --- | --- |
| 1 | Capital of France? | `Paris` | `Paris.` | `The capital is Paris` |
| 2 | Gas plants absorb in photosynthesis? | `carbon dioxide` | `oxygen` | `Carbon dioxide.` |
| 3 | Bits in a byte? | `8` | `8` | `8 bits` |
| 4 | Who developed general relativity? | `Albert Einstein` | `Albert Einstein` | `Einstein` |
| 5 | Layer directly beneath Earth's crust? | `the mantle` | `the core` | `the mantle layer` |
>
> Which model is better? Write down your pick **and** the rule you used to decide "correct".

> [!check]- Answer & Why  
> Reading for meaning, B is right 5 out of 5 and A is right 3 out of 5. A program does not read for meaning unless you build something that tries to. Under strict string comparison, A beats B. **The winner depends on the scorer**, so your rule is part of the result.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the computer is literal

Python says `"Paris." == "Paris"` is `False`. One period turns a right answer into a zero. Scoring by identical strings is **raw exact match**. On the table above, A gets 2/5 = 0.4 and B gets 0/5 = 0.

#### Worked Example 1: normalized exact match

**Normalization** is a fixed cleanup applied to **both** output and reference before comparing. A common recipe for English short answers has four steps, in order:

| Step | Why | B, item 1 | A, item 5 |
| --- | --- | --- | --- |
| Start |  | `The capital is Paris` | `the core` |
| 1. Lowercase | Capitals rarely change the answer | `the capital is paris` | `the core` |
| 2. Remove punctuation | A final period is not content | `the capital is paris` | `the core` |
| 3. Remove `a`, `an`, `the` | Articles rarely change the answer | `capital is paris` | `core` |
| 4. Collapse extra spaces | Removal can leave gaps | `capital is paris` | `core` |
| Normalized reference | Same four steps | `paris` | `mantle` |
| Identical? | All or nothing | No → **0** | No → **0** |

**Normalized exact match (NEM)** is 1 when the two cleaned strings are identical and 0 otherwise. With $n$ standing for the cleanup function:

$$
\text{NEM}(\hat y, y) = \begin{cases}1 & \text{if } n(\hat y) = n(y)\\ 0 & \text{otherwise}\end{cases}
$$

Here $\hat y$ is the output and $y$ is the reference. B's item 1 is correct, yet it scores 0 because of the extra words.

#### Worked Example 2: partial credit with precision, recall and F1

Split each **normalized** string at spaces into words. Scorers often call these "tokens", but they are whole words here, **not** your byte-pair tokens.

For B's item 1, the output is `capital, is, paris` and the reference is `paris`.

1. **Count the shared words:** $c = 1$. This finds the content the two have in common.
2. **Precision** asks how much of what the model *said* is in the reference: $P = 1/3$. Padding lowers it.
3. **Recall** asks how much of the *reference* the model said: $R = 1/1 = 1$. Omissions lower it.
4. **F1** combines them: $F_1 = \dfrac{2PR}{P+R} = \dfrac{2 \cdot \frac13 \cdot 1}{\frac13 + 1} = 0.5$. If $c = 0$, define $F_1 = 0$.

**Why not average $P$ and $R$?** Suppose the reference has 100 words and the output is one correct word. Then $P = 1$ and $R = 0.01$. The plain average is about 0.5, which is far too generous. F1 is about 0.02. F1 (the *harmonic mean*) stays low unless **both** are high.

**A shortcut.** Let $m$ be the number of output words and $n_r$ the number of reference words. Substituting $P = c/m$ and $R = c/n_r$:

$$
F_1 = \frac{2c^2/(m\,n_r)}{c\,(m+n_r)/(m\,n_r)} = \frac{2c}{m+n_r}
$$

**Repeated words** count only as often as they appear in both:

$$
c = \sum_{w} \min\big(\text{count}_{\text{out}}(w),\ \text{count}_{\text{ref}}(w)\big)
$$

#### Faded Example: finish the ten scores

> [!question] Your turn  
> For all ten outputs, give NEM and F1. Two NEM scores are done: B1 = 0 and A5 = 0. B1's F1 is 0.5. Then compute each model's mean NEM and mean F1. Which model wins under each?

> [!check]- Answer & Why
>
| Output (normalized) | Reference (normalized) | NEM | $c, m, n_r$ | F1 |
| --- | --- | --- | --- | --- |
| A1 `paris` | `paris` | 1 | 1, 1, 1 | 1 |
| A2 `oxygen` | `carbon dioxide` | 0 | 0, 1, 2 | 0 |
| A3 `8` | `8` | 1 | 1, 1, 1 | 1 |
| A4 `albert einstein` | `albert einstein` | 1 | 2, 2, 2 | 1 |
| A5 `core` | `mantle` | 0 | 0, 1, 1 | 0 |
| B1 `capital is paris` | `paris` | 0 | 1, 3, 1 | 0.50 |
| B2 `carbon dioxide` | `carbon dioxide` | 1 | 2, 2, 2 | 1 |
| B3 `8 bits` | `8` | 0 | 1, 2, 1 | 0.67 |
| B4 `einstein` | `albert einstein` | 0 | 1, 1, 2 | 0.67 |
| B5 `mantle layer` | `mantle` | 0 | 1, 2, 1 | 0.67 |
>
| Scorer (mean of 5) | Model A | Model B | Winner |
| --- | --- | --- | --- |
| Raw exact match | 0.4 | 0.0 | A |
| NEM | **0.6** | 0.2 | **A** |
| F1 | 0.6 | **0.7** | **B** |
>
> **Why the flip:** four of B's answers carry extra or missing words. NEM gives each of them nothing, while F1 gives each partial credit. A's outputs are either a full match or share nothing, so A's score does not move.
>
> Article removal matters too. Without it, `the core` and `the mantle` share `the`, and a wrong answer would get F1 = 0.5.

#### Abstract: the invariant

For $N$ items with a scorer $s$:

$$
M = \frac{1}{N}\sum_{i=1}^{N} s\big(\hat y_i,\ y_i\big)
$$

A reported number means little unless you also know the **items**, the **scorer** (including its cleanup) and the **way scores are combined**. Put all three in the run manifest, and log each raw output so you can rescore it later.

#### Runnable check

`Counter` counts each word, `&` keeps the smaller of two counts, and `zip` pairs lists position by position.

```python
import re
import string
from collections import Counter

def normalize(text):
    text = text.lower()
    text = "".join(ch for ch in text if ch not in string.punctuation)
    text = re.sub(r"\b(a|an|the)\b", " ", text)   # whole words only
    return " ".join(text.split())

def exact_match(pred, ref):
    return int(normalize(pred) == normalize(ref))

def f1(pred, ref):
    p, r = normalize(pred).split(), normalize(ref).split()
    if not p or not r:                             # an empty side
        return float(p == r)
    c = sum((Counter(p) & Counter(r)).values())
    return 2 * c / (len(p) + len(r))

def mean(xs):
    return sum(xs) / len(xs)

refs = ["Paris", "carbon dioxide", "8", "Albert Einstein", "the mantle"]
a = ["Paris.", "oxygen", "8", "Albert Einstein", "the core"]
b = ["The capital is Paris", "Carbon dioxide.", "8 bits",
     "Einstein", "the mantle layer"]

for preds, want_em, want_f1 in [(a, 0.6, 0.6), (b, 0.2, 0.7)]:
    em = mean([exact_match(p, r) for p, r in zip(preds, refs)])
    score = mean([f1(p, r) for p, r in zip(preds, refs)])
    assert abs(em - want_em) < 1e-9 and abs(score - want_f1) < 1e-9
    print(em, round(score, 3))
```

---

### First-Principles Mechanism & Misconceptions

#### Why scorers disagree

Each scorer keeps some information about an output and discards the rest.

| Scorer | Rewards | Blind to |
| --- | --- | --- |
| NEM | The exact cleaned string | How close a miss was; other correct wordings |
| F1 | Shared words | Word order, negation, synonyms |
| Model judge (below) | Whatever the judge model reads as satisfying the instructions | Its own mistakes |

> [!question] Predict: is one number enough?  
> A report says only "Model B scores 0.7, Model A scores 0.6, so B is the better model." What is missing?

> [!check]- Answer & Why  
> **Misconception:** one benchmark number captures model quality. (A *benchmark* is a fixed set of test items with a scoring rule.)
>
> **Refutation:** on these same outputs, NEM ranks A far above B. The number 0.7 also says nothing about other tasks, such as summarizing or writing code. With five items, one item changing from 0 to 1 moves a mean by 0.2, which is larger than the 0.1 gap.
>
> **Repair:** say "B has higher mean word-level F1 on these five factual questions." Name the scorer, the items and their count.

#### Model-graded scoring

For open-ended answers, a list of accepted strings cannot cover every good wording. In **model-graded scoring**, a second language model, the **judge**, reads the question, the output, usually a reference, and a **rubric** (written grading rules). It then generates a verdict.

Example rubric: *"Answer PASS if the response states the same fact as the reference. Extra correct detail is allowed. A contradiction is FAIL."*

The judge is itself a parameterized model, so its verdict is a **measurement that can be wrong**. Documented tendencies include favoring longer answers, favoring an answer because of its position in a side-by-side comparison, and favoring text resembling its own. Its verdicts can also change with the prompt, model version or sampling settings.

```mermaid
flowchart TD
    I["Question, output, reference"] --> J["Judge model + rubric"]
    I --> H["Human labels, blind to judge and model name"]
    J --> V["Judge verdicts"]
    V --> C["Compare on the same outputs"]
    H --> C
    C -->|"errors acceptable"| U["Use judge on more outputs"]
    C -->|"errors too large"| F["Revise rubric or judge, then check again"]
    F --> J
```

**Human validation** means checking the judge against labels that people assigned independently:

1. Write the rubric first.
2. Sample outputs from **every** model being compared, since a judge may treat writing styles differently.
3. Have people label them without seeing the judge's verdict or the model's name. Two labelers help expose an unclear rubric, because people disagree too.
4. Run the judge on the same outputs and count agreements and errors.
5. Read every disagreement. Recheck after changing the judge model, rubric or task.

#### Worked Example 3: checking a judge

1 means pass and 0 means fail.

| Output | A1 | A2 | A3 | A4 | A5 | B1 | B2 | B3 | B4 | B5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Human | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| Judge | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 1 |

These verdicts are an illustrative example. Treat the human label as the comparison standard and sort each output into one of four cells:

|  | Human pass | Human fail |
| --- | --- | --- |
| **Judge pass** | 7 true positives (TP) | 1 false positive (FP): A2 |
| **Judge fail** | 1 false negative (FN): B4 | 1 true negative (TN): A5 |

- **Agreement:** $(7+1)/10 = 0.8$, the share of matching verdicts.
- **Precision:** $7/(7+1) = 0.875$. Of the judge's passes, this share deserved it.
- **Recall:** $7/(7+1) = 0.875$. Of the deserving outputs, this share was passed.
- **F1:** $2 \cdot 7/(8+8) = 0.875$. It is the same $2c/(m+n_r)$ formula, with $c$ = TP.

> [!question] Predict: is 80% agreement good?  
> A "judge" that passes **everything**, without reading it, is run against the same human labels. Compute its agreement and F1 for the pass label. How many wrong answers does it catch?

> [!check]- Answer & Why  
> There are 8 human passes and 2 fails, so TP = 8, FP = 2, FN = 0, TN = 0.
>
> Agreement is $8/10 = 0.8$. F1 is $16/18 \approx 0.89$, **higher** than the real judge's 0.875. It catches 0 of the 2 wrong answers.
>
> **Why:** when most answers are correct, always saying "pass" agrees often. Like the bigram baseline, a trivial baseline shows the floor a method must beat. Also check the **fail** class: the real judge catches 1 of 2 wrong answers (recall 0.5), and the trivial one catches none.

#### Refuting "the judge is objective ground truth"

| Scorer (same ten outputs) | A | B | Ranking |
| --- | --- | --- | --- |
| NEM | 0.6 | 0.2 | A ahead |
| F1 | 0.6 | 0.7 | B ahead |
| Judge | 0.8 | 0.8 | Tie |
| Human labels | 0.6 | 1.0 | B far ahead |

The judge's two errors raise A's score and lower B's, hiding a 0.4 gap. A judge gives consistent-looking numbers without guaranteeing correct ones. Human labels are a better reference here, though they are also fallible.

---

### Contrasting Cases

#### Where each automatic scorer works or breaks

| Output | Reference | NEM | F1 | Actually correct? | Lesson |
| --- | --- | --- | --- | --- | --- |
| `56.` | `56` | 1 | 1 | Yes | Closed answer: NEM fits |
| `Einstein` | `Albert Einstein` | 0 | 0.67 | Yes, if a surname is acceptable | Partial credit helps |
| `not Paris` | `Paris` | 0 | 0.67 | **No** | F1 ignores negation |

**Non-example: an open-ended explanation.** The question is "Why does the clear daytime sky look blue?" and the reference is `short wavelengths scatter more`.

| Output | NEM | F1 | Correct? |
| --- | --- | --- | --- |
| `air molecules deflect blue light much more than red` | 0 | 0.15 | Yes |
| `long wavelengths scatter more` | 0 | 0.75 | No |

**Boundary:** exact match misjudges open-ended answers, and word F1 does not fix this. Use human grading or a validated judge.

#### Cleanup can change meaning

| Output | Reference | NEM | Problem |
| --- | --- | --- | --- |
| `5` | `-5` | 1 | The minus sign was removed |
| `35` | `3.5` | 1 | The decimal point was removed |
| `vitamin` | `vitamin A` | 1 | "A" was treated as an article |
| `eight` | `8` | 0 | Cleanup does not convert number words |

Choose normalization for the task. For numbers, parse and compare values rather than stripping punctuation. A reference list can also hold several accepted forms, such as `8` and `eight`, scoring the best match.

---

### Exit Check (Unassisted Production)

Work without looking back.

> [!question] 1. Mechanism recall  
> State the four normalization steps. Then compute NEM, $P$, $R$ and F1 for output `New York, New York` against reference `New York`.

> [!check]- Answer & Why  
> Lowercase, remove punctuation, remove articles, collapse spaces.
>
> The output becomes `new york new york` and the reference `new york`. NEM = 0. Each shared word counts at most once, because the reference holds it once, so $c = 2$. $P = 2/4 = 0.5$, $R = 2/2 = 1$, and F1 $= 4/6 \approx 0.67$. Without the minimum-count rule, repetition would earn extra credit.

> [!question] 2. Discrimination  
> Choose a scorer for (a) a multiple-choice letter, (b) a short extracted phrase where near misses deserve credit, (c) a free-form explanation. Name one risk for each.

> [!check]- Answer & Why  
> (a) NEM, because there is one right symbol. Risk: `The answer is B` scores 0 unless you extract the letter first. Also, the article rule deletes the answer `A`, so use a letter-specific cleanup.
>
> (b) F1, because it grades overlap. Risk: `not Paris` gets substantial credit.
>
> (c) A rubric with human grading, or a judge checked against humans. Risk: judge errors and biases.

> [!question] 3. Novel transfer  
> On 20 new outputs, a judge gives TP = 12, FP = 4, FN = 1, TN = 3. Compute agreement, precision, recall, F1 and the share of wrong answers caught. Compare agreement with always-pass. Would you trust the judge's pass rate as the model's accuracy?

> [!check]- Answer & Why  
> Agreement $= 15/20 = 0.75$. Precision $= 12/16 = 0.75$. Recall $= 12/13 \approx 0.92$. F1 $= 24/29 \approx 0.83$. Wrong answers caught $= 3/7 \approx 0.43$.
>
> Humans passed 13 of 20, so always-pass agrees 0.65. The judge beats that floor, but it passes 16/20 = 0.80 while humans pass 0.65. It overstates accuracy by 15 percentage points because false passes (4) outnumber false fails (1). Do not report its pass rate as accuracy without addressing this.

> [!question] 4. Spiral link to next-token prediction  
> Two next-token models are tested on three positions. Model A gives the true tokens probabilities 0.9, 0.9, 0.001, and the true token is its top choice at the first two. Model B gives 0.4 each time, but another token gets 0.5 each time. Compare top-choice exact match and perplexity.

> [!check]- Answer & Why  
> Top-choice exact match: A = 2/3, B = 0, so **A wins**.
>
> Perplexity is $(p_1 p_2 p_3)^{-1/3}$, and lower is better. A: $0.00081^{-1/3} \approx 10.7$. B: $0.064^{-1/3} = 2.5$. So **B wins**.
>
> Exact match sees only whether the top choice was right. Perplexity sees the probability given to the truth, and punishes A's near-zero value heavily. The ranking flips for the same reason as before: the metrics keep different information.

---

### Retention Anchors

**Primitives**

- **NEM:** clean both strings, then require identity.
- **Precision:** shared ÷ produced. **Recall:** shared ÷ expected.
- **F1:** $2c/(m+n_r)$, or 0 when nothing is shared.
- **Judge:** a model that grades outputs against a rubric.
- **Validation:** blind human labels on the same outputs, plus a trivial baseline.

**Causal edges**

- Extra words → NEM drops to 0, while F1 gives partial credit.
- Different scorers keep different information → rankings can flip.
- Mostly correct answers → always-pass can show high agreement.
- Judge errors that differ between models → distorted comparison.

**Refuted misconceptions**

- "One benchmark number captures model quality." It describes particular items under a particular scorer.
- "An LLM judge is objective ground truth." It is a measuring instrument that needs checking.
