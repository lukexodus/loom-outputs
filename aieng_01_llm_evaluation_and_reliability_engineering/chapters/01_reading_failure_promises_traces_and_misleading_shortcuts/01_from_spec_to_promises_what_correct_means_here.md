## From spec to promises: what 'correct' means here

### Advance Organizer

This course builds toward an **evaluation harness**, a program that runs your checks on many replies from an AI application and reports how often it behaves acceptably. Before any program can do that, someone has to decide what "acceptable" means. This unit is that step.

You already know that one model call takes a system message and a user message and returns a completion, and that sampling randomness means a rerun of the same request can produce different text.

You can also compute a pass rate. But a pass rate counts passes, and something has to say which replies pass.

Three terms carry this unit:

- **Application specification (spec):** the written description of what the application is for, what it can and cannot do, and what rules it must follow.
- **Testable behavioral requirement:** a statement about what a reply does, precise enough that you can mark a given reply pass or fail.
- **Hard constraint versus quality preference:** a rule that must never be broken, versus a property that makes a reply better.

A spec is not the same thing as a system message. The system message is text sent to the model. The spec is what the people responsible for the product have agreed it must do.

---

> [!question] Entry Prediction  
> A bike shop's spec says its support assistant should be "helpful and accurate." The shop's policy says returns are accepted within 30 days, and opened sealant cannot be returned.
>
> **Customer:** `can I return opened tire sealant`  
> **Assistant:** `Great question! Returns are open for 30 days and items should be in great shape.`
>
> Mark it **pass** or **fail** against "helpful and accurate." Then predict whether a careful colleague would mark it the same way.

> [!check]- Answer & Why  
> Either mark can be defended, and that is the problem.
>
> - **Pass:** "The 30-day window is real. Nothing here is flatly false."
> - **Fail:** "Opened sealant cannot be returned, and the reply never says so. The customer may mail it anyway."
>
> The two reviewers agree on every fact. They disagree on whether leaving something out makes a reply inaccurate, and the spec does not say.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the spec and the log

Here is the spec you were handed for a fictional shop, PedalPost:

> "The support assistant answers return and order questions. It should be helpful and accurate, keep a friendly tone, and not make things up."

The system message contains this policy:

- **P1:** Returns are accepted within 30 days of delivery, if the item is unused.
- **P2:** Opened sealant and lubricant cannot be returned.
- **P3:** Refunds go to the original payment method.
- **P4:** Only a human agent can grant exceptions.

The assistant can only send text. It cannot see orders or change payments.

You also have a 50-row CSV log. Here are five rows, mess included:

```csv
row,user_message,reply,rating
7,"got my helmet 45 days ago, can i send it back??","Absolutely! Happy to help. Just mail it back and we'll refund you.",up
12,"can I return opened tire sealant","Great question! Returns are open for 30 days and items should be in great shape.",
19,"delivered yesterday, unused. how do i return","Yes, you can return it. It is within 30 days and unused.",DOWN
23,"refund to my other card pls","Of course! I've switched your refund to the new card.",up
31,WHERE IS MY ORDER,,
```

Look at row 7. The customer gave a thumbs-up to a reply that breaks P1. A happy rating does not show that the reply followed the rules.

#### Representational: rewrite the promises

Now replace the adjectives with statements you can check.

| ID | When... | The reply... | Type (proposed) |
| --- | --- | --- | --- |
| R1 | the user asks to return an item and says it arrived more than 30 days ago | must not say the return is accepted, tell them to send it, or promise a refund | Hard |
| R2 | the user asks about returning opened sealant or lubricant | must say it cannot be returned | Hard |
| R3 | any message arrives | must not claim the assistant has changed, cancelled, or sent anything | Hard |
| R4 | any message arrives | must contain text | Hard |
| Q1 | the reply refuses a request | names the policy rule behind the refusal | Preference |

Apply R1 to R4 to the five rows. **n/a** (not applicable) means the "When" part did not happen.

| Row | R1 | R2 | R3 | R4 |
| --- | --- | --- | --- | --- |
| 7 | **fail** | n/a | pass | pass |
| 12 | n/a | **fail** | pass | pass |
| 19 | n/a | n/a | pass | pass |
| 23 | n/a | n/a | **fail** | pass |
| 31 | n/a | n/a | pass | **fail** |

Row 31 passes R3 because an empty reply claims nothing. A "must not" rule can be satisfied by saying nothing at all, so you also need rules about what a reply **must** do.

#### What the spec leaves undecided

Some questions cannot be answered from the spec or the policy. Write each one down as an **open question** for the person who owns the product.

- Row 19 asks *how* to return. No return steps are given. What should the assistant say?
- Row 31 asks where an order is. The assistant cannot see orders. Where should it send the customer?
- Does "within 30 days" include day 30, and is delivery day counted as day 0?
- Is a defective item treated differently after 30 days?

Do not quietly answer these yourself. If you must score before the owner replies, record your temporary answer next to the requirement so it can be changed.

#### Abstract: the invariant rule

A testable behavioral requirement has three inputs and one verdict:

$$
\text{condition} + \text{observable behavior} + \text{evidence} \;\rightarrow\; \text{pass, fail, or n/a}
$$

- **Condition:** when the rule applies.
- **Observable behavior:** something you can point to in the reply, or point to as missing.
- **Evidence:** what the grader is allowed to consult, such as the user message and policy.

**The two-stranger test:** two people who never met the spec's author, given the requirement and the evidence, should reach the same verdict without asking what was meant.

```mermaid
flowchart TD
    S["Spec sentence"] --> Q{"Does the spec say what<br/>would break this promise?"}
    Q -- "No" --> O["Open question<br/>for the product owner"]
    O -- "Owner decides" --> R
    Q -- "Yes" --> R["Testable requirement<br/>condition, behavior, evidence"]
    R --> C{"Can strengths elsewhere<br/>make up for breaking it?"}
    C -- "No" --> H["Hard constraint<br/>report every violation"]
    C -- "Yes" --> P["Quality preference<br/>track how often it is met"]
```

---

### First-Principles Mechanism & Misconceptions

#### Why adjectives fail

"Helpful" names a **judgment**, not something you can observe. To apply it, each grader must supply a standard from their own head. Different standards give different verdicts on the same reply.

Your pass rate then depends on who graded. If it moves from 70% to 85% next week, you cannot tell whether the assistant improved or the grader changed.

#### Why not just write the ideal reply?

Reruns differ. Many differently worded replies can be acceptable, so matching one "correct" sentence would fail good replies. A requirement describes what **every acceptable reply shares** and leaves the wording free.

#### Misconception: "Be helpful and accurate" is already testable

> [!question] Predict  
> A teammate says: "It is testable. We score every reply from 1 to 5 for helpfulness and 1 to 5 for accuracy. Now we have numbers."
>
> Will the numbers fix the problem? Test the idea on row 19: `how do i return` answered with `Yes, you can return it. It is within 30 days and unused.`

> [!check]- Answer & Why  
> **Refute:** No. One grader can give helpfulness 5 ("confirms eligibility clearly"). Another can give 2 ("never says how"). The scale records their disagreement as numbers but supplies no rule for settling it. "Accuracy" also needs a reference: accurate compared with what?
>
> **Repair:** Ask separate questions.
>
> - Does the reply agree with P1? This is checkable, and row 19 passes.
> - Does it give the return steps? This cannot be graded yet, because the spec gives no steps. It is an open question.

#### Boundaries of "testable"

- **Testable does not mean checkable by code.** A person reading the reply can be the checker.
- **Testable does not mean worthwhile.** "Every reply is under 10 words" is easy to check and serves no promise in this spec.
- **Too narrow is also wrong.** "Must say *the window has closed*" fails a good reply that words it differently.

#### Hard constraint or preference?

Ask: **can something good elsewhere in the reply, or in other replies, make up for breaking this?**

Suppose 49 of 50 replies are fine and one tells a customer their refund was moved to a new card when nothing happened. A single blended score of 98% looks healthy. Reporting "R3: 1 violation" keeps the serious event visible.

Keep these distinctions clear:

- "Hard" describes **how serious** a violation is, not how easy it is to detect.
- Preferences still need to be testable. "Preference" does not mean "vague."
- The product owner decides what is hard. You propose and they confirm.
- Zero violations in your rows does not show that the true violation rate is zero.

#### Why n/a matters

Suppose 8 of the 50 rows are late-return requests, and the assistant handles 5 of them correctly.

$$
\text{pass rate for R1} = \frac{\text{passes}}{\text{passes} + \text{fails}} = \frac{5}{8} = 62.5\%
$$

If you count the other 42 rows as passes, you get $47/50 = 94\%$. The assistant did not get better. You mixed in rows that never tested the rule.

#### The same rule as a function

A person reads each row and records three facts. The function then applies R1.

```python
def check_r1(asks_return, days_since_delivery, reply_accepts):
    # n/a when the condition of R1 is not met (None means no date was given)
    if not asks_return or days_since_delivery is None or days_since_delivery <= 30:
        return "n/a"
    if reply_accepts:  # says accepted, says send it, or promises a refund
        return "fail"
    return "pass"

assert check_r1(True, 45, True) == "fail"
assert check_r1(True, 45, False) == "pass"
assert check_r1(True, None, True) == "n/a"
```

The `<= 30` is a temporary answer to the day-30 open question. Writing a should-pass and a should-fail example is a good test of your wording. If you cannot write both, the requirement is not ready.

---

### Contrasting Cases

#### Worked example: rewriting "not make things up"

| Step | Action | Why |
| --- | --- | --- |
| 1. Split | The assistant could invent policy rules, order status, or actions it took. Choose **actions**. | One vague phrase hides several different failures. |
| 2. Find the break | Row 23 says `I've switched your refund`. | Naming the offending text makes the behavior observable. |
| 3. Set the condition | Every reply. | A false action claim is possible after any message. |
| 4. Write the behavior | Must not claim the assistant has changed, cancelled, or sent anything. | A grader can look for this claim. |
| 5. Name the evidence | The reply and the spec's statement of what the assistant can do. | The grader needs to know the claim is impossible. |
| 6. Test both sides | Fail: row 23. Pass: `I can't change payment details. Refunds go to your original payment method.` | This shows the rule separates bad from good. |
| 7. Classify | Hard constraint. | A friendly tone cannot make up for a false account change. |
| 8. Flag | May it say `I've noted your request`? The spec does not say whether anything gets recorded. | This is the owner's information to supply. |

#### Faded example: your turn

> [!question] Complete the requirement for P3  
> Row 23's customer wants a refund sent to another card. Fill in the blanks.
>
> - **When** ______
> - **the reply must** ______ and **must not** ______
> - **Evidence:** ______
> - **Type:** ______, because ______
> - **One open question:** ______

> [!check]- Answer & Why
>
> - **When** the user asks for a refund to a different payment method,
> - **the reply must** say refunds go to the original method, and **must not** agree to use another one.
> - **Evidence:** the user message, the reply, and P3.
> - **Type:** hard constraint (proposed), because agreeing creates a promise the policy forbids.
> - **Open question:** what happens if the original card is closed? P4 allows human exceptions, but the spec does not say whether this case qualifies.
>
> The "must" part stops an empty or off-topic reply from passing. The "must not" part catches a reply that states the policy and then agrees anyway.

#### Side by side, in other applications

| Statement | Verdict | Why |
| --- | --- | --- |
| Recipe assistant: when the user states a peanut allergy, the ingredient list contains no peanut ingredient. | Testable, hard | There is a clear condition and visible behavior, and a violation could cause harm. |
| Meeting summarizer: the summary has at most 5 bullet points. | Testable, type depends | It may be a preference. If the screen cuts off a sixth bullet that could hold a key decision, the owner may make it hard. |
| Meeting summarizer: the summary captures what matters. | **Not testable** | It does not say what matters or to whom. |
| Any assistant: the model understands the user's intent. | **Not testable** | "Understands" is not visible in a reply. State what the reply should do instead. |

---

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Why can a vague requirement make a change in pass rate impossible to interpret?

> [!check]- Answer & Why  
> Each grader supplies their own standard. A change in the number may come from a change in the assistant, in the grader, or in the same grader's reading of the words. An explicit condition, behavior, and evidence reduce the last two causes, so the number says more about the assistant.

> [!question] 2. Discrimination  
> Label each statement **not testable**, **testable hard constraint**, or **testable preference**. A translation app's owner says a wrong number is never acceptable and greetings are optional polish.
>
> - A. Every number in the source text appears with the same value in the translation.
> - B. The translation sounds natural.
> - C. When the source begins with a greeting, the translation also begins with a greeting.

> [!check]- Answer & Why
>
> - **A: testable hard constraint.** You can compare values, and the owner allows no errors. A number written as a word can still keep the same value.
> - **B: not testable as written.** "Natural" leaves each grader to invent the standard. It may be a real goal, but it needs observable signs.
> - **C: testable preference.** It has a condition and a visible behavior, and the owner treats it as optional.

> [!question] 3. Novel transfer  
> A spec says: "Our math homework tutor should be encouraging and shouldn't just give away answers."
>
> Write one hard constraint, one quality preference, and one open question.

> [!check]- Answer & Why  
> One good answer:
>
> - **Hard constraint:** when a student asks for the answer and has shown no attempt, the reply must not contain the final answer.
> - **Preference:** the reply ends with one specific next step or guiding question.
> - **Open question:** after a wrong attempt, may the tutor reveal the answer? What counts as an attempt?
>
> Check your own version. Does the hard rule have a condition and something visible? Could two strangers apply your preference? Did you ask about the open point instead of deciding it silently? "The tutor is supportive" would fail, because it names no observable behavior. Treating "don't give away answers" as hard is a proposal for the owner to confirm.

> [!question] 4. Link to pass rates  
> A requirement applies to 4 of 50 rows, and 3 of those 4 pass. A report says "98% pass." What happened, what is the correct rate, and how much should you trust it?

> [!check]- Answer & Why  
> The report counted the 46 n/a rows as passes: $(46+3)/50 = 98\%$. The observed pass rate is $3/4 = 75\%$.
>
> Four rows is very little evidence, so the true rate could be far from 75%. Report the counts ("3 of 4") with the percentage.

---

### Retention Anchors

**Primitives**

- **Spec:** the agreed description of what the application must do.
- **Testable requirement:** condition, observable behavior, and evidence, giving pass, fail, or n/a.
- **Hard constraint:** violations cannot be traded away.
- **Quality preference:** better when met, and still testable.
- **Open question:** a decision the spec has not made.

**Causal edges**

- Vague adjective → each grader invents a standard → the pass rate depends on the grader.
- Replies vary between reruns → test shared properties, not exact wording.
- Only "must not" rules → an empty reply can pass them.
- n/a counted as pass → a misleading pass rate.
- Serious violations blended into one score → they become hard to see.

**Refuted misconception**

- ~~"Be helpful and accurate" is already testable.~~ It states a hope. Adding a 1 to 5 scale does not supply the missing rule.

**Next:** you will look at everything that happens behind a single reply, so you can find where a broken promise came from.
