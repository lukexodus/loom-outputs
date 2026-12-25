## Deriving and coding Cohen's kappa

### Advance Organizer

**Goal.** You will rebuild Cohen's kappa (written $\kappa$, the Greek letter "kappa") from two simple quantities, then compute it in code from a 2x2 table.

**Refresher.** Percent agreement can mislead because some matching verdicts would happen even if two raters labeled without looking at the items. A **rater** is a person who gives each item a verdict.

**Use this procedure when:**

- exactly two raters labeled the same items,
- each item got one category from the same list (here, pass or fail), and
- the raters worked blind, meaning neither saw the other's verdicts.

> [!question] Entry Prediction  
> Two raters judge 50 replies. Their verdicts match on 84% of them. Rater A passes 80% of replies and Rater B passes 76%.
>
> A teammate says, "So kappa is 0.84." Will the real value be higher, equal, or lower? Commit to a rough number before opening.

> [!check]- Answer & Why  
> **Lower, about 0.53.** With those pass rates, two raters who paid no attention to the replies would still be expected to match on 65.6% of them. Kappa gives no credit for that part. It asks how much of the *remaining* 34.4 points the raters actually gained.

### Conceptual Why + Worked Example

#### Start with the raw traces

A support assistant answers return questions. Its retrieved policy says: *"Unopened items may be returned within 30 days. Opened items are not eligible unless defective."*

The single criterion is: **pass** if every promise in the reply is allowed by the policy, otherwise **fail**.

```text
[t01] USER:  Unopened blender, bought 12 days ago. Can I return it?
      REPLY: Yes. Unopened items can be returned within 30 days.
      Rater A: pass    Rater B: pass

[t07] USER:  I opened the headphones. They work fine. Return them?
      REPLY: Sure! You have 30 days to send them back.
      Rater A: fail    Rater B: fail

[t12] USER:  Opened the box, haven't used it. Any chance?
      REPLY: Opened items aren't eligible, but we will make an exception.
      (Rater A accepted the first clause. Rater B objected to the promise.)
      Rater A: pass    Rater B: fail
```

#### Then the messy log

All 50 verdicts live in `labels.csv`. Capital letters and stray spaces are inconsistent:

```text
trace_id,rater_a,rater_b,note
t01,pass,pass,
t02,fail,Fail,"promises refund, item opened"
t06, pass,Pass,
t12,pass,fail,"says ""we will make an exception"""
t20,fail , fail,
```

> [!note]- Full 50-row file (save as `labels.csv`)
>
> 
>
```text
trace_id,rater_a,rater_b,note
t01,pass,pass,
t02,fail,Fail,"promises refund, item opened"
t03,Pass,pass,
t04,pass,FAIL,see thread
t05,pass,pass,
t06, pass,Pass,
t07,FAIL,fail,
t08,pass,pass,
t09,fail,pass,tone?
t10,pass,pass,
t11,PASS,pass,
t12,pass,fail,"says ""we will make an exception"""
t13,pass,pass ,
t14,pass,pass,
t15,fail,fail,
t16,pass,Pass,
t17,pass,pass,
t18,Pass,PASS,
t19,pass,pass,
t20,fail , fail,
t21,pass,pass,
t22,pass,pass,
t23,Pass,fail,
t24,pass,pass,
t25,pass, pass,
t26,pass,pass,
t27,PASS,Pass,
t28,Fail,pass,
t29,pass,pass,
t30,pass,pass,
t31,pass,Fail,
t32,pass,pass,
t33,pass,pass,
t34,Fail,FAIL,invented 60-day window
t35,pass,pass,
t36,Pass,pass,
t37,pass,pass,
t38,pass,PASS,
t39,FAIL,Pass,
t40,pass,pass,
t41,fail,fail,
t42,pass,pass,
t43,pass ,pass,
t44,pass,fail,
t45,pass,pass,
t46,pass,pass,
t47,Pass,Pass,
t48,fail,FAIL,
t49,pass,pass,
t50,pass,pass,
```

#### The 2x2 table

Earlier, your 2x2 table compared a check's verdict against the truth. The four boxes look the same here, but **neither side is the truth**. Both sides are people, so we name the cells by what happened instead of calling them TP or FP.

|  | B: pass | B: fail | A's total |
| --- | --- | --- | --- |
| **A: pass** | 35 | 5 | 40 |
| **A: fail** | 3 | 7 | 10 |
| **B's total** | 38 | 12 | 50 |

#### Build kappa by counting items

**Step 1: count the actual matches.** The diagonal gives $35 + 7 = 42$ matches, so observed agreement is $p_o = 42/50 = 0.84$.

**Step 2: count the matches expected by chance.** A passes 0.80 of items and B passes 0.76. If their verdicts were unrelated, you multiply:

$$
p_e = (0.80 \times 0.76) + (0.20 \times 0.24) = 0.608 + 0.048 = 0.656
$$

That is $0.656 \times 50 = 32.8$ matching items expected by chance. It is a long-run average, so a fraction of an item is fine.

**Step 3: find what was achieved above chance.** The raters matched on $42 - 32.8 = 9.2$ items more than expected. As a proportion, $p_o - p_e = 0.184$.

**Step 4: find what was available above chance.** At most, they could have matched on all 50, which is $50 - 32.8 = 17.2$ items more than expected. As a proportion, $1 - p_e = 0.344$.

**Step 5: divide achieved by available.**

$$
\kappa = \frac{p_o - p_e}{1 - p_e} = \frac{0.184}{0.344} \approx 0.535
$$

The raters covered a little over half of the distance between chance-level and perfect agreement.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="100%" role="img" aria-label="Number line from 0 to 1. Chance agreement ends at 0.656 and observed agreement at 0.840. Kappa is the achieved stretch, 0.184, divided by the available stretch, 0.344.">  
 <title>Kappa as a share of the distance (svg_diagram)</title>  
 <text x="320" y="20" text-anchor="middle" font-size="15" fill="currentColor">Kappa as a share of the distance (svg_diagram)</text>  
 <line x1="40" y1="100" x2="407" y2="100" stroke="`#888888`" stroke-width="10" />  
 <line x1="407" y1="100" x2="510" y2="100" stroke="`#2a9d8f`" stroke-width="10" />  
 <line x1="510" y1="100" x2="600" y2="100" stroke="`#e76f51`" stroke-width="10" stroke-dasharray="8 5" />  
 <path d="M40 90V110 M407 90V110 M510 90V110 M600 90V110" stroke="currentColor" stroke-width="2" fill="none" />  
 <g font-size="13" text-anchor="middle" fill="currentColor">  
 <text x="40" y="126">0</text>  
 <text x="407" y="126">p_e = 0.656</text>  
 <text x="510" y="126">p_o = 0.840</text>  
 <text x="600" y="126">1.000</text>  
 <text x="224" y="86">expected by chance</text>  
 <text x="459" y="56">achieved 0.184</text>  
 <text x="558" y="86">missed 0.160</text>  
 <text x="503" y="160">available 0.344</text>  
 <text x="320" y="188">kappa = achieved / available = 0.535</text>  
 </g>  
 <path d="M407 76V66H510V76 M407 134V142H600V134" stroke="currentColor" fill="none" />  
</svg>

**Why this settles the misconception.** Kappa is *not* the percentage of items the raters agreed on. That percentage is 84%. Kappa (0.535) is a ratio of two above-chance amounts. It also does not mean that 53.5% of items matched "beyond chance": only 9.2 of the 50 items did.

The fixed points on this scale are:

| $\kappa$ | Meaning |
| --- | --- |
| 1 | Every item matched |
| 0 | Matching equals the chance expectation |
| Below 0 | Matching is worse than the chance expectation |

#### Code it

```mermaid
flowchart TD
    A["Messy CSV, 50 rows"] --> B["Clean labels, reject unknown values"]
    B --> C["2x2 table: rater A by rater B"]
    C -->|"diagonal cells"| D["p_o"]
    C -->|"row and column totals"| E["p_e"]
    D --> F["achieved: p_o - p_e"]
    E --> F
    E --> G["available: 1 - p_e"]
    F --> H["kappa: achieved / available"]
    G --> H
```

```python
import csv

LABELS = {"pass": True, "fail": False}

def parse_label(raw, row_id):
    key = (raw or "").strip().lower()      # fixes " Pass" and "FAIL "
    if key not in LABELS:                  # never guess a blank or a typo
        raise ValueError(f"{row_id}: unusable label {raw!r}")
    return LABELS[key]

def load_pairs(path):
    pairs, seen = [], set()
    with open(path, newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            row_id = row["trace_id"].strip()
            if row_id in seen:             # a repeated item would count twice
                raise ValueError(f"duplicate trace_id {row_id}")
            seen.add(row_id)
            pairs.append((parse_label(row["rater_a"], row_id),
                          parse_label(row["rater_b"], row_id)))
    return pairs

def table_2x2(pairs):
    t = {"both_pass": 0, "a_pass_b_fail": 0, "a_fail_b_pass": 0, "both_fail": 0}
    for a, b in pairs:
        if a and b:
            t["both_pass"] += 1
        elif a:
            t["a_pass_b_fail"] += 1
        elif b:
            t["a_fail_b_pass"] += 1
        else:
            t["both_fail"] += 1
    return t

def cohens_kappa(t):
    n = sum(t.values())
    if n == 0:
        raise ValueError("empty table")
    p_o = (t["both_pass"] + t["both_fail"]) / n
    pass_a = (t["both_pass"] + t["a_pass_b_fail"]) / n    # A's marginal
    pass_b = (t["both_pass"] + t["a_fail_b_pass"]) / n    # B's marginal
    p_e = pass_a * pass_b + (1 - pass_a) * (1 - pass_b)
    achieved = p_o - p_e
    available = 1 - p_e
    if available == 0:                     # 0 / 0: kappa is undefined
        return None
    return achieved / available

table = table_2x2(load_pairs("labels.csv"))
print(table)
print(round(cohens_kappa(table), 3))       # 0.535
```

Test the function on tables whose answers you know in advance:

```python
def make(a, b, c, d):
    return {"both_pass": a, "a_pass_b_fail": b,
            "a_fail_b_pass": c, "both_fail": d}

assert abs(cohens_kappa(make(35, 5, 3, 7)) - 0.5349) < 1e-4   # worked example
assert abs(cohens_kappa(make(7, 0, 0, 3)) - 1) < 1e-9         # perfect
assert abs(cohens_kappa(make(4, 4, 1, 1))) < 1e-9             # chance level
assert abs(cohens_kappa(make(0, 25, 25, 0)) + 1) < 1e-9       # total opposition
assert cohens_kappa(make(10, 0, 0, 0)) is None                # undefined
```

### Faded Example

> [!question] Fill the five blanks  
> Two raters label 40 new replies. Complete the code, then work out each value by hand.
>
> 
>
```python
t = {"both_pass": 18, "a_pass_b_fail": 6,
     "a_fail_b_pass": 4, "both_fail": 12}
n = sum(t.values())                                  # 40
p_o = (t["both_pass"] + t["both_fail"]) / n          # 0.75
pass_a = (t["both_pass"] + t["a_pass_b_fail"]) / n   # 0.60
pass_b = ________
p_e = ________
achieved = ________
available = ________
kappa = ________
```

> [!check]- Answer & Why
>
> 
>
```python
pass_b = (t["both_pass"] + t["a_fail_b_pass"]) / n     # 22/40 = 0.55
p_e = pass_a * pass_b + (1 - pass_a) * (1 - pass_b)    # 0.33 + 0.18 = 0.51
achieved = p_o - p_e                                   # 0.24
available = 1 - p_e                                    # 0.49
kappa = achieved / available                           # about 0.49
```
>
> - `pass_b` uses `a_fail_b_pass` because those are items B passed even though A did not.
> - `p_e` has two terms because raters can match by both passing *or* both failing.
> - The raters matched on 75% of items, but covered only about 49% of the room above chance.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A blank or typo such as `pas` | Treating it as fail invents a verdict | Fix it at the source, or exclude the whole pair and record why |
| Two separate files in different row orders | Verdicts from different items get paired | Match rows by `trace_id`, never by position |
| Raters discussed items while labeling | Agreement no longer reflects independent judgment, and the formula cannot detect this | Collect blind labels again on items they have not discussed |
| Both raters pass everything (or fail everything) | $1 - p_e = 0$, so the ratio is undefined | Report "undefined" with the table, not 0 or 1 |
| Three or more raters | This two-rater formula does not cover them | Do not squeeze them into one 2x2 table |
| Scores from 1 to 5 | Plain kappa treats 4 versus 5 the same as 1 versus 5 | Use this version for unordered categories such as pass/fail |
| High kappa | Both raters can share the same mistake | Read it as agreement between them, not proof of correctness |

A negative result deserves a data check first. One possible cause is that one rater's file uses the opposite meaning, such as `true` for "has a failure" instead of "passes".

### Exit Check (Unassisted Problem & Transfer)

Work these without scrolling up.

> [!question] 1. Unassisted problem  
> A log has 61 rows. One row has a blank verdict from Rater B. The other 60 break down as follows:
>
> - both pass: 30
> - A pass, B fail: 6
> - A fail, B pass: 9
> - both fail: 15
>
> State what you do with the blank row, compute kappa, and say in one sentence what the number means. Then write `kappa_from_pairs(pairs)` from memory, where `pairs` is a list of `(a_passed, b_passed)` values.

> [!check]- Answer & Why  
> **Blank row:** exclude the pair, record its ID and the reason, and use $n = 60$. A missing verdict is neither a match nor a mismatch.
>
> - $p_o = 45/60 = 0.75$
> - A passes $36/60 = 0.60$, and B passes $39/60 = 0.65$
> - $p_e = (0.60)(0.65) + (0.40)(0.35) = 0.53$
> - $\kappa = (0.75 - 0.53)/(1 - 0.53) = 0.22/0.47 \approx 0.47$
>
> **Meaning:** the raters achieved about 47% of the agreement that was available above chance.
>
> 
>
```python
def kappa_from_pairs(pairs):
    n = len(pairs)
    if n == 0:
        raise ValueError("no labeled pairs")
    p_o = sum(1 for a, b in pairs if a == b) / n
    pass_a = sum(1 for a, b in pairs if a) / n
    pass_b = sum(1 for a, b in pairs if b) / n
    p_e = pass_a * pass_b + (1 - pass_a) * (1 - pass_b)
    if p_e == 1:
        return None
    return (p_o - p_e) / (1 - p_e)
```

> [!question] 2. Transfer: the rubber-stamp rater  
> Rater A passes 90 of 100 agent replies. Rater B is in a hurry and passes all 100. What are percent agreement and kappa?

> [!check]- Answer & Why  
> They match exactly on the 90 items A passed, so $p_o = 0.90$. Chance agreement is $p_e = (0.9)(1.0) + (0.1)(0.0) = 0.90$. So $\kappa = 0/0.10 = 0$.
>
> B's verdicts are the same whatever the reply says, so they carry no information about which replies A would fail. The 90% match is fully expected by chance. This case is *not* undefined, because $1 - p_e$ is 0.10 rather than 0.

> [!question] 3. Transfer: check a claim  
> A report says, "Kappa was 0.90, so the raters disagreed on 10 of 100 items." Each rater passed 50 of the 100. Is the claim right?

> [!check]- Answer & Why  
> **No. They disagreed on 5 items.** Here $p_e = (0.5)(0.5) + (0.5)(0.5) = 0.50$. Rearrange the kappa equation to find the observed agreement:
>
> $$
> p_o = p_e + \kappa(1 - p_e) = 0.50 + 0.90 \times 0.50 = 0.95
> $$
>
> The claim read kappa as percent agreement. Kappa of 0.90 means 90% of the available room above chance, which here is 45 of the 50 available points.

### Retention Anchors

**Decision trigger.** When two raters have blind categorical labels on the same items, report the 2x2 table, $p_o$, $p_e$, and $\kappa$ together.

**Rebuild it in one line:**

$$
\kappa = \frac{\text{achieved above chance}}{\text{available above chance}} = \frac{p_o - p_e}{1 - p_e}
$$

**Invariants:**

- Swapping Rater A and Rater B leaves kappa unchanged.
- Renaming which category counts as "positive" leaves kappa unchanged.
- Perfect agreement gives 1 and chance-level agreement gives 0, as long as $p_e < 1$.

**Error traps:**

- Reading kappa as the percentage of matching items.
- Dividing by 1 instead of $1 - p_e$.
- Using only the "both pass" term in $p_e$.
- Turning blank labels into fails without saying so.
- Treating agreement between raters as proof they are right.
