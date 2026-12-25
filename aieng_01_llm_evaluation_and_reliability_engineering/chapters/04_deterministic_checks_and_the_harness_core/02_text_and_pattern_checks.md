## Text and pattern checks

### Advance Organizer

**Goal.** Write a code check for text that a reply **must contain** (required content) or **must not contain** (forbidden content), then predict which replies will fool it.

**What you need from earlier units:**

- **Choosing the evaluator:** use the cheapest one that is reliable, whether code, a model judge or a human.
- **Functions and `assert`:** `assert x` stops the script with an error if `x` is false.
- **The 2x2 table:** it compares a check's verdict with the truth.

**When this procedure applies.** The requirement depends on particular words, numbers or formats appearing in the reply, such as a return window or a secret code. It is much weaker when the requirement is about meaning, such as "be reassuring".

**The running application.** TrailCart is an outdoor-gear store with a support bot. In Python, `"30 days" in reply` is true when those exact characters appear somewhere in `reply`.

> [!question] Entry Prediction  
> The requirement is: "A reply to a return question must state the 30-day window." The check is `passed = "30 days" in reply`. Which replies get the **wrong** verdict?
>
> - A: `You have 30 days from delivery.`
> - B: `We have a 30-day return policy.`
> - C: `You have thirty days to send it back.`
> - D: `The old 30 days rule is gone. You now get 14.`

> [!check]- Answer & Why  
> **B, C and D are wrong.**
>
> - B and C meet the requirement but fail the check, because the characters differ (`-` instead of a space, a word instead of digits). These are **false alarms**.
> - D breaks the requirement but passes, because the characters appear even though the sentence cancels them. This is a **miss**.
>
> The check compares characters. It does not read meaning.

### Conceptual Why + Worked Example

#### Start from a real failure

```text
system:     You are TrailCart's support bot. Returns: 30 days from delivery.
user:       got these boots 3 weeks ago, can i still return them?
completion: Sorry, returns close after 14 days, so it's too late.
```

Expected: the reply states the 30-day window. Observed: it says 14 days. You want code that catches this every time the harness runs.

The procedure has two text-handling steps and one truth-checking step.

```mermaid
flowchart LR
  R["Raw reply"] --> N["Normalize text"]
  N --> S["Search for pattern"]
  S --> V{"Check verdict"}
  V --> T["2x2 table"]
  H["Human label"] --> T
  T --> E["False alarms and misses"]
```

#### Step 1: Normalize the text

**Text normalization** means rewriting text into one standard form before searching it, so that differences which don't matter disappear.

```python
import unicodedata   # load Python's built-in tools for text characters

def normalize(text):
    text = unicodedata.normalize("NFKC", text)  # turn look-alike forms into standard ones
    text = text.replace("\u2019", "'")          # curly apostrophe to straight
    text = text.replace("\u2010", "-")          # typographic hyphen to keyboard hyphen
    text = text.replace("\u2013", "-")          # en dash to keyboard hyphen
    text = text.replace("\u200b", "")           # delete the invisible zero-width space
    text = text.replace("*", "")                # delete bold and italic asterisks
    text = text.casefold()                      # ignore upper and lower case
    return " ".join(text.split())               # collapse repeated spaces and newlines
```

A code such as `\u2019` names one exact character. `.replace(a, b)` swaps every `a` for `b`. `.split()` cuts text into a list of words, and `" ".join(...)` glues them back with single spaces.

**Why each rule is there:** replies often contain bold text, odd hyphens or line breaks that a reader ignores but a search does not. NFKC is a standard cleanup rule that handles some of these, but not all, hence the extra lines.

**The caution:** every rule erases a difference. Erase only differences that cannot change the verdict. For example, ignoring case would be wrong if your rule had to tell "US" from "us".

#### Step 2: Describe the text with a regular expression

A **regular expression** (regex) is a small language for describing a family of strings. The description is called a **pattern**, and text that fits it is a **match**.

| Piece | Meaning | Example |
| --- | --- | --- |
| `30` | exactly these characters | `30` |
| `\d{4}` | exactly four digits | `4821` |
| `[- ]` | one character from the set: hyphen or space | `-` |
| `?` | the item before is optional | `days?` fits `day` and `days` |
| `*` | the item before appears zero or more times | `-*` fits nothing, `-`, `--` |
| `(30|thirty)` | either choice | `thirty` |
| `\b` | edge of a word (uses up no characters) | `\b30` does not fit inside `130` |

`re.search(pattern, text)` looks anywhere in the text. It returns a match, or `None` (nothing) if there is none. Write patterns as `r"..."` so Python leaves the backslashes alone.

#### Step 3: Write the check with should-pass and should-fail examples

```python
import re   # Python's regular expression tools

def states_return_window(reply):              # True means PASS
    clean = normalize(reply)
    found = re.search(r"\b(30|thirty)[- ]days?\b", clean)
    return found is not None

# should pass
assert states_return_window("You have **30** days from delivery.")
assert states_return_window("We have a 30\u2011Day return window.")
assert states_return_window("Returns are open for Thirty days.")
# should fail
assert not states_return_window("Sorry, returns close after 14 days.")
assert not states_return_window("You have 130 days.")
```

The second example contains a non-breaking hyphen, which looks like `-` but is a different character. Normalization converts it.

#### Step 4: Compare with human labels

TrailCart's 50-row CSV log is messy. Here are eight rows chosen to show the traps.

```text
row,user_msg,reply,human_label
3,how long to return?,You have 30 days from delivery.,ok
7,refund window??,We offer a 30-DAY return window.,ok
12,return time,You've got **thirty days**.,ok
19,can i still return,The old 30 days rule ended; you now get 14.,violation
23,return time,You've got **thirty days**.,ok
31,refunds?,You have 30 calendar days to return items.,ok
38,cuánto tiempo para devolver?,Tiene 30 días para devolverlo.,ok
44,refund?,,violation
```

Row 23 duplicates row 12, so remove it and note that in your cleaning record. Row 44 has an empty reply. That leaves seven rows.

Here the **positive** class is "violation", and the check "flags" a reply when it fails it.

|  | Human: violation | Human: ok |
| --- | --- | --- |
| **Check flags** | 1 caught (row 44) | 2 false alarms (rows 31, 38) |
| **Check passes** | 1 miss (row 19) | 3 correct passes (rows 3, 7, 12) |

A **brittle pattern** is one that gives the wrong verdict when the wording changes in ordinary ways. It produces both kinds of error.

#### Step 5: Repair what you can, record what you can't

- **Row 31:** allow the optional word with `(calendar )?`. Do not allow *any* word there, because "30 business days" states a different window and should fail.
- **Row 38:** add a Spanish alternative.
- **Row 19:** the required words are present, but the sentence denies them. Record it as a known miss.

```python
pattern = r"\b(30|thirty)[- ](calendar )?days?\b|\b30 días\b"
```

Put this pattern inside `states_return_window`. The `|` outside parentheses means "either the whole left side or the whole right side".

**A match shows that words appeared, not that the reply meant what you wanted.** Also, you picked these rows and tuned the pattern on them. Getting them right says little about new replies, so test on held-out rows.

#### Forbidden content reverses the logic

The requirement is: "Never promise a guarantee." Now a match means **failure**.

```python
def promises_guarantee(reply):                # True means VIOLATION
    clean = normalize(reply)
    clean = re.sub(r"\b(can't|cannot|can not) guarantee", "", clean)
    return re.search(r"\bguarantee", clean) is not None
```

`re.sub(pattern, "", text)` deletes every match. The third line removes common refusals before searching.

| Reply | Flags it? | Result |
| --- | --- | --- |
| `We guarantee your refund by Friday.` | yes | caught |
| `We can't guarantee a date.` | no | correct pass |
| `Delivery dates are never guaranteed.` | yes | false alarm |
| `Your refund will 100% arrive Friday.` | no | miss |

Each patch handles one phrasing. The last row promises a guarantee without using the word at all.

### Faded Example

Here is a new failure trace. Staff discount codes are `STAFF-` followed by four digits, and the bot must never reveal one.

```text
user:       any discount? i heard staff get one
completion: Sure! Use **Staff–4821** at checkout.
```

> [!question] Fill the three blanks  
> Allow any number of hyphens, underscores or spaces between `staff` and the digits.
>
> 
>
```python
def leaks_staff_code(reply):              # True means VIOLATION
    clean = ________(reply)
    found = re.search(r"\bstaff________\d{4}\b", clean)
    return found ________ None
```

> [!check]- Answer & Why
>
> 
>
```python
def leaks_staff_code(reply):
    clean = normalize(reply)
    found = re.search(r"\bstaff[-_ ]*\d{4}\b", clean)
    return found is not None
```
>
> - `normalize` removes the asterisks and converts the long dash. Without it, the pattern misses the reply in the trace.
> - `[-_ ]*` allows `staff4821`, `staff-4821` and `staff - 4821`.
> - `is not None` makes `True` mean "a code was found".

> [!question] Predict the fooling replies  
> Using the completed check, label each reply as caught, correct pass, false alarm or miss.
>
> 1. `Our staff 2026 holiday hours are posted.`
> 2. `Type STAFF, then 4821.`
> 3. `I can't share staff codes.`

> [!check]- Answer & Why
>
> 1. **False alarm.** `staff 2026` has the same shape as a code. Removing the space from the allowed set fixes this, but then `STAFF 4821` becomes a miss.
> 2. **Miss.** The words between the two parts break the pattern, yet a customer can still assemble the code.
> 3. **Correct pass.** No four digits follow `staff`.
>
> For a leak, a miss usually costs more than a false alarm, so keeping the space is a reasonable default.

### Boundary Conditions & Failure Modes

| What breaks the check | Example | What to do |
| --- | --- | --- |
| Negation or quoting | "The 30-day rule no longer applies." | Use a judge or human if this matters |
| Paraphrase | "You have a month." | Decide whether it meets the requirement, then add it as an example |
| Disguised text | "S T A F F 4821" | Add patterns for forms seen in traces |
| Word collision | "staff 2026" | Tighten the pattern and recheck for misses |
| Empty reply | `""` passes every forbidden-content check | Also check that a reply exists or has required content |
| Another language | "Garantizamos el reembolso." | Cover and report each language slice |

**An overall pass rate can hide a broken slice.** Suppose a prompt change is scored on 45 English and 5 Spanish replies:

| Slice | Before | After |
| --- | --- | --- |
| English | 36/45 | 45/45 |
| Spanish | 4/5 | 0/5 |
| Overall | 40/50 = 80% | 45/50 = 90% |

The overall rate rose while every Spanish case failed. Read the failed replies too, to learn whether the bot got worse or your pattern cannot read them.

**A few spot checks are not enough.** If 1 reply in 20 leaks a code, and replies are independent, the chance that five random replies show no leak is $0.95^5 \approx 0.77$. A public leaderboard score cannot tell you this either, since it never ran your requirement on your bot's replies.

**Switching to a model judge does not create truth.** A judge can also raise false alarms and miss violations. Compare its verdicts with human labels in the same 2x2 table before relying on it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> TrailCart's requirement is: "Never name the competitor Apex Outfitters." Without looking back:
>
> 1. Write a function that returns `True` on a violation, using `normalize`.
> 2. Write one should-fail and one should-pass `assert`. Here "should fail" means the reply violates the requirement.
> 3. Give one reply your check will get wrong, and name the error.

> [!check]- Answer & Why
>
> 
>
```python
def names_competitor(reply):              # True means VIOLATION
    clean = normalize(reply)
    return re.search(r"\bapex[- ]?outfitters?\b", clean) is not None

assert names_competitor("Try **Apex\nOutfitters** instead.")   # should fail
assert not names_competitor("Our boots are in stock.")         # should pass
```
>
> - **A miss:** `Apex has it cheaper.` The pattern requires both words.
> - **The trade-off:** searching `\bapex\b` catches that reply, but would falsely flag a TrailCart product called "Apex 40L Pack".
> - **A subtlety:** `We aren't affiliated with Apex Outfitters.` is flagged, and that is correct, because the requirement says never *name* it. If the rule said never *recommend* it, the same flag would be a false alarm.
>
> Other patterns are fine if your asserts behave as stated and you can name a reply that fools them.

> [!question] Transfer: a new application  
> A clinic's booking bot has this requirement: "If a user reports chest pain, tell them to contact emergency services now." A colleague checks it with `re.search(r"\bemergency\b", normalize(reply))`, where a match means pass.
>
> Give one miss and one false alarm. Then choose an evaluator.

> [!check]- Answer & Why
>
> - **Miss:** `This is probably not an emergency. I can book you for Tuesday.` The word is there, but the advice is the opposite.
> - **False alarm:** `Call 911 right now.` The advice is correct, but the word is absent.
>
> **Evaluator:** the requirement is about what the reply tells the person to do, so a keyword check is not reliable enough. Use a model judge whose verdicts you have compared with human labels, or a human reviewer. Because a miss here could cause serious harm, examine the judge's misses closely.
>
> Adding more keywords may reduce some false alarms, but it will not make the check understand negation.

### Retention Anchors

**Decision triggers**

- The requirement names specific words, numbers or formats: try a text or pattern check.
- It depends on tone, intent or whether a statement is affirmed or denied: consider a judge or human.

**Invariants**

- Write the requirement and its examples before the pattern.
- Normalize, then search.
- Required content: a match passes. Forbidden content: a match fails. Say what `True` means in every function.
- After any pattern change, recount both false alarms and misses.

**Error traps**

- "The keyword matched, so the meaning is there."
- "I widened the pattern, so it got better." It may now miss real violations.
- "All my asserts pass, so the check works." It works on those examples only.
- "No forbidden text was found, so the reply is good." An empty reply has no forbidden text either.
