## Chapter 0 Synthesis: Pre-training: Code, Counts, and Uncertainty

This chapter follows one path: **get a reply, keep it raw, check it, count the results, then ask how much the count can tell you.** A mistake early in the path carries into every number after it.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Request: system message, user message, settings"] --> B["Model draws tokens by weight"]
    B --> C["Raw reply and stop_reason<br/>reruns can differ"]
    C --> D["Store raw in a variable"]
    D --> E["Log file: CSV rows, JSON cells"]
    E -->|"parse in layers"| F["Records: list of dictionaries"]
    E -->|"cannot read"| R["Rejected, with a reason"]
    F --> G["Check function, tested with assert"]
    G --> H["Loop and count verdicts"]
    H --> I["Observed pass rate"]
    G --> J["2x2 table: verdict vs trusted label"]
    T["Trusted labels"] --> J
    J --> K["Recall, TNR, precision, accuracy"]
    K -.->|"how far to trust the verdicts"| I
    I --> L["Bootstrap: redraw rows with replacement"]
    L --> M["95% percentile interval"]
    M --> N["Conclusion, with stated limits"]
    S["Where the cases came from"] -.->|"which true rate you estimate"| I
    G -->|"bad reply found"| X["Add should-fail example, rerun all"]
    X --> G
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or read A when | Use or read B when | What goes wrong if you mix them |
| --- | --- | --- | --- |
| `=` vs `==` | **`=`**: you store a value | **`==`**: you ask if two values match | A store and a question are confused |
| `print` vs `return` | **`print`**: a person needs to see it | **`return`**: the program needs the value | The caller gets `None` |
| `SyntaxError` vs error while running | **`SyntaxError`**: no line ran | **Running error**: earlier lines did run | You assume work happened, or that none did |
| List vs dictionary | **List**: many items in order | **Dictionary**: labelled facts about one item | Facts get matched by position and drift |
| `csv` module vs `json.loads` | **`csv`**: the outer rows and fields | **`json.loads`**: JSON text inside a cell | Commas inside replies break the fields |
| `None` with a reason vs `False` | **`None`**: the value is missing or unreadable | **`False`**: you know the answer is no | Missing data is counted as failure |
| False alarm vs miss | **False alarm (FP)**: a fine item was flagged | **Miss (FN)**: a bad item got through | You fix the costlier error too late |
| Recall vs precision | **Recall**: "Of the bad, how many did we catch?" | **Precision**: "Of the flagged, how many were bad?" | The wrong denominator gives the wrong claim |
| TNR vs accuracy | **TNR**: behavior on fine items only | **Accuracy**: correct share of all items | Rare failures hide inside high accuracy |
| Rerunning the model vs bootstrap | **Rerun**: see how replies vary for one message | **Bootstrap**: see how a statistic varies across redrawn rows | You think resampling produced new replies |
| Python seed vs temperature 0 | **Seed**: repeats your resampling | **Temperature 0**: usually reduces reply variation | You expect identical model replies |
| Observed rate vs true rate | **Observed**: what this sample showed | **True**: the long run for one fixed setup | A lucky sample looks like an improvement |

### Interleaved Practice Set

Write your answer before opening each one.

> [!question] Problem 1: The count that looks fine  
> These verdicts were read from a CSV file. What does this print? Name every problem, then say what the pass rate should be.
>
> 
>
```python
rows = [
    {"id": "1", "passed": "true"},
    {"id": "2", "passed": "false"},
    {"id": "3", "passed": ""},
    {"id": "4", "passed": "false"},
]

for row in rows:
    count = 0
    if bool(row["passed"]):
        count = count + 1

print(count)
```

> [!check]- Answer & Why  
> It prints `1`, with no error.
>
> - `count = 0` sits inside the loop, so the result describes only row 4.
> - `bool("false")` is `True`, because any non-empty text counts as true.
> - The blank verdict is missing data. It should be recorded as skipped, not counted as a fail.
>
> 
>
```python
passes = 0
graded = 0
skipped = []

for row in rows:
    text = row["passed"].strip().lower()
    if text == "true":
        passes = passes + 1
        graded = graded + 1
    elif text == "false":
        graded = graded + 1
    else:
        skipped.append({"id": row["id"], "reason": "unreadable verdict"})

if graded > 0:
    print(passes / graded)
else:
    print("no graded rows")
```
>
> The pass rate is 1 ÷ 3, about 33%, with 1 row skipped. Report both.

> [!question] Problem 2: The "improved" checker  
> A check **flags bad replies**. A log has 50 rows, and 2 have unreadable truth labels. Of the rest, 8 are truly bad and 40 truly good. The check flags 10, of which 6 are truly bad.
>
> 1. Build the four cells and give recall, TNR, precision and accuracy.
> 2. Version 2 keeps all old flags and adds 5 more, of which 1 is truly bad. Predict which rates rise or fall, then calculate.
> 3. Is version 2 better?

> [!check]- Answer & Why  
> The positive class is **bad**.
>
| Version | TP | FP | FN | TN |
| --- | --- | --- | --- | --- |
| 1 | 6 | 4 | 2 | 36 |
| 2 | 7 | 8 | 1 | 32 |
>
| Rate | Version 1 | Version 2 |
| --- | --- | --- |
| Recall | 6/8 = 75% | 7/8 = 87.5% |
| TNR | 36/40 = 90% | 32/40 = 80% |
| Precision | 6/10 = 60% | 7/15 ≈ 46.7% |
| Accuracy | 42/48 = 87.5% | 39/48 ≈ 81.3% |
>
> Precision falls because the new flags are bad only 20% of the time, below the old 60%.
>
> A check that **never flags** scores 40/48 ≈ 83.3% accuracy, which beats version 2 while catching nothing.
>
> "Better" depends on cost. If a miss is far worse than a false alarm, version 2 may be the right choice. With only 8 bad rows, one verdict moves recall by 12.5 points, so treat the gain with care.

> [!question] Problem 3: 85% beats 70%?  
> A teammate changes the system message. The pass rate goes from 14/20 to 17/20. The bootstrap 95% intervals are about 50% to 90% (old) and 70% to 100% (new). You learn that the 20 cases are 5 questions, each rephrased 4 ways.
>
> What can you conclude, and what would you do next?

> [!check]- Answer & Why  
> You have a promising sign, not a demonstrated improvement.
>
> - Both intervals are wide and share a large range. Overlap alone is not a formal test of the difference, so it does not show "no change" either.
> - Rephrasings of one question tend to pass or fail together. Resampling them as 20 separate cases likely makes the intervals **too narrow**.
> - Five questions cover very little of what users may ask.
>
> Next, collect more distinct questions from the real source, run both versions on the same ones, and break results down by kind of question. With 4 times as many **independent** cases, expect intervals about half as wide. More bootstrap replicates would not help, because they add no data.

> [!question] Problem 4: The reply that stops halfway  
> Your program expects `{"label": "refund"}` or `{"label": "other"}`. One run returns `{"label": "ref` with `stop_reason` equal to `"max_tokens"`. A teammate says, "Set temperature to 0."
>
> What do you do, and what check do you write?

> [!check]- Answer & Why  
> The reply was cut off at the token cap. Keep the raw text and the `stop_reason`, then raise the cap. Lower temperature does not address the cause.
>
> 
>
```python
import json

def check_reply(raw):
    try:
        data = json.loads(raw)
    except json.JSONDecodeError:
        return False
    if not isinstance(data, dict):
        return False
    return data.get("label") in ["refund", "other"]

assert check_reply('{"label": "refund"}') == True
assert check_reply('{"label": "other"}') == True
assert check_reply('{"label": "ref') == False       # cut off
assert check_reply('["refund"]') == False           # wrong shape
assert check_reply('{"Label": "refund"}') == False  # wrong key
```
>
> A silent run means only that these five comparisons were true. The check tests the reply's form, not whether "refund" was the **right** label. That needs a trusted label.

### Novel Transfer Challenge

> [!question] The hotel message screener  
> A hotel uses a model to flag guest messages that need **urgent maintenance**. The team reports: "95% accurate on 200 messages, with a tight confidence interval. Turn off manual reading."
>
> You find the following:
>
> - All 200 messages arrived on weekdays between 9 am and 5 pm.
> - Staff labels show 10 messages were truly urgent.
> - The screener flagged 4 messages, and 2 of them were truly urgent.
>
> Should the hotel turn off manual reading? Support your answer with numbers, and give a plan.

> [!check]- Answer & Why  
> **No.**
>
> **Build the table** (positive class: urgent).
>
|  | Truly urgent | Truly not urgent | Total |
| --- | --- | --- | --- |
| Flagged | 2 | 2 | 4 |
| Not flagged | 8 | 188 | 196 |
| Total | 10 | 190 | 200 |
>
> - Accuracy is 190/200 = 95%.
> - Recall is 2/10 = **20%**, so 8 of 10 urgent messages were missed.
> - TNR is 188/190 ≈ 98.9%.
> - Precision is 2/4 = 50%.
>
> **The headline is empty.** A screener that never flags anything also scores 190/200 = 95%.
>
> **The interval answers the wrong question.** It is for accuracy. An interval for recall rests on about 10 urgent cases and would be very wide. When you bootstrap recall, handle any redraw with no urgent rows as undefined.
>
> **The sample is from the wrong source.** It says nothing direct about nights or weekends, when messages may differ. No amount of resampling can fix that.
>
> **Plan**
>
> 1. Keep manual reading.
> 2. Store every raw message and reply, including failed or cut-off ones.
> 3. Read the 8 misses, add them as should-flag examples, and rerun old and new examples after each change.
> 4. Collect labelled messages from all hours, including many more urgent ones, and check the labels themselves.
> 5. Before testing again, agree on the recall the hotel needs and how many false alarms staff can handle.
>
> Keep some of the new messages aside, unused while you adjust the screener. Passing the examples you fixed it on is weak evidence that it will catch new ones.
