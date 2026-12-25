## Failure Case: The Confident Hallucination

A support agent at a fictional company, Lumen Desk Co., asks an AI assistant a question. The assistant has been given no company documents.

> **Agent:** How many days does a customer have to return a standing desk?
>
> **Assistant:** Customers have 30 days from delivery to return a standing desk for a full refund, as outlined in Section 4.2 of the Returns Policy.

The company's actual internal policy reads:

> **R1.** Standing desks may be returned within 21 days of delivery.  
> **R2.** A 15% restocking fee applies to opened standing desks.  
> **R3.** Custom-size desktops cannot be returned.

The number of days is wrong, "full refund" is wrong for an opened desk, and there is no Section 4.2. Yet nothing in the *wording* of the answer warns you.

People often call this a **hallucination**: fluent, made-up content presented as fact. The answers in this unit are examples written for teaching, not recordings of a real model.

---

### Advance Organizer

**Where this fits.** This course builds a system that answers questions from a collection of documents. Chapter 1 starts with four ways such a system fails, and this is the first.

**The problem it solves.** Before building anything, you need to know two things:

1. Why a model needs to be handed source text at all.
2. Why handing it the text is still not enough.

**Refresher (ch00.it10).** A *generator* takes text in and writes text out, one token at a time, while an *encoder* takes text in and returns a vector (an ordered list of numbers), not a sentence.

This unit is about the generator. Here, a person picks the passage and pastes it in by hand. How a program could find the right passage comes later.

---

> [!question] Entry Prediction  
> A model has never seen Lumen's policy. You ask it how long customers have to return a desk. Which of these **can** happen? Commit before opening the answer.
>
> - (A) The program stops with an error because the fact is missing.
> - (B) The model says it does not know.
> - (C) The model states a specific number in the same assured tone it uses for well-known facts.

> [!check]- Answer & Why  
> **Both B and C can happen. A does not happen for this reason.**
>
> A generator does not look up a stored record that could turn out to be missing. It predicts the next token, and there is nearly always some token that fits. Training can make a model more likely to admit it does not know (B), but that is a tendency and not a guarantee. So C remains possible.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. Answering with the book closed

Picture an exam where the textbook stays shut. You answer from whatever stuck in your head.

A model is in a similar position when you send only a question. It has what **training** left behind (training is the earlier process that adjusted the model's internal numbers using large amounts of text). It has no document to consult.

> **Closed-book answering:** the model answers with no source text supplied, relying only on what training left in its internal numbers.

Lumen's policy is private, so assume it was never in the training text. Many *public* return policies probably were. The model has therefore seen the **shape** of such sentences ("return within ___ days") many times, without ever seeing Lumen's value for the blank.

**Where the exam comparison breaks:** a student usually remembers not having read a chapter and may leave the answer blank. A model produces text by the same next-token procedure whether or not it ever saw the fact.

#### Step 2: Representational. Two situations, one procedure

```mermaid
flowchart TD
    subgraph CB["Closed-book: question only"]
        Q1["Question"] --> G1["Generator predicts next tokens"]
        T1["Patterns from training"] --> G1
        G1 --> A1["Fluent answer: '30 days'"]
    end
    subgraph EV["Evidence supplied: question plus passage"]
        Q2["Same question"] --> G2["Same generator, same procedure"]
        T2["Same training patterns, still active"] --> G2
        P["Policy passage in context window"] --> G2
        G2 --> A2["Answer: likely '21', not guaranteed"]
    end
    A2 --> C{"Check outside the generator: does the passage support each claim?"}
    P --> C
    C -->|yes| Y["Grounded claim"]
    C -->|no| N["Ungrounded claim"]
```

Look at two things in the diagram. The training patterns **do not switch off** when you add a passage. And the check sits **outside** the generator.

Here is the same idea at the level of one token. The model has written "Customers can return a standing desk within" and must pick what comes next. These percentages are **invented to illustrate the idea**, not measured.

| Next token | Question only | Question + passage R1–R3 |
| --- | --- | --- |
| "21" | 3% | 93% |
| "30" | 55% | 4% |
| "14" | 25% | 1% |
| anything else | 17% | 2% |
| **Total** | **100%** | **100%** |

The passage changes the percentages a great deal. It does not set "30" to zero. If the system picked tokens in proportion to these numbers, about 4 runs in 100 would still say "30".

#### Step 3: Abstract. The rule

A **claim** is one checkable statement inside an answer. One sentence can carry several claims.

> **Grounding in supplied evidence:** a claim is *grounded* when the text actually placed in the context window supports it. A reader holding only that text could confirm the claim, either directly or by a simple step such as subtraction.

> **Ungrounded claim:** a claim that the supplied text does not support. It may be false, or it may happen to be true.

The invariant to carry forward:

$$
\text{Judge each claim against the supplied text, one claim at a time.}
$$

Do not judge it by how confident it sounds, or by the mere fact that a document was pasted in.

#### Worked example: checking an answer claim by claim

**Setup:** R1–R3 are pasted in. The question is, "A customer opened a standard-size standing desk that cost $400. It was delivered 25 days ago. Can they return it?"

**Answer to check:** "Yes. It is within the 30-day window. After the 15% restocking fee they get back $340."

| Step | What to do | Result | Why this step |
| --- | --- | --- | --- |
| 1 | Split the answer into claims | (a) it can be returned, (b) the window is 30 days, (c) the refund is $340 | A true part can hide a false part |
| 2 | Check (b) against R1 | R1 says 21 days: **ungrounded and contradicted** | Check the fact that (a) depends on first |
| 3 | Check (a) | 25 days is more than 21: **ungrounded and contradicted** | The conclusion rested on the wrong window |
| 4 | Check the arithmetic in (c) | $0.15 \times 400 = 60$, and $400 - 60 = 340$ | Correct arithmetic can sit on a wrong premise |
| 5 | Check whether (c) applies | No return is allowed, so there is no refund: **ungrounded** | A fee rule does not create a right to return |

**Verdict:** the passage was present, and the answer was still wrong.

#### Faded example: your turn

Same passage. The question is, "A customer opened a standard-size standing desk that cost $600, 10 days after delivery. What do they get back if they return it now?"

**Answer to check:** "It can be returned. After the restocking fee they get $510. Lumen also pays return shipping."

Claim (a), "it can be returned", is **grounded**: 10 days is within the 21 days in R1.

> [!question] Faded Step 1  
> Is the $510 claim grounded? Show the steps that decide it.

> [!check]- Answer & Why  
> **Grounded.** R2 applies because the desk is opened. $0.15 \times 600 = 90$, and $600 - 90 = 510$. The number 510 appears nowhere in the passage, but it follows from the passage and the question by simple arithmetic.

> [!question] Faded Step 2  
> Is "Lumen also pays return shipping" grounded?

> [!check]- Answer & Why  
> **Ungrounded.** R1–R3 say nothing about shipping. You cannot call it false from this passage, because Lumen might pay shipping. You can only say the supplied text gives no support for it.

---

### First-Principles Mechanism & Misconceptions

#### Why this happens

The causal chain has four links:

1. A generator writes by repeatedly predicting a token that fits the text so far.
2. "Fits" reflects patterns learned in training and whatever is in the context window now.
3. No step in that loop *requires* a claim to match a document.
4. So a sentence can fit perfectly as language while having no support as fact.

A passage acts on link 2: it gives the model something specific to draw from. It leaves link 3 unchanged. That is why supplying evidence **enables** a correct answer without **forcing** one.

Adding the instruction "answer only from the passage" also acts on link 2. It usually helps, but it is more text for the model to respond to, not a lock on what it can write.

#### Boundary conditions

- Closed-book answers are often correct, especially for widely documented public facts. Closed-book does not mean wrong.
- A passage can only support what it says. If the answer is not in it, pasting it in does not supply the answer.
- A model cannot use text that is not in its context window. A policy file sitting on a company server has no effect by itself.

#### Misconception 1: "A specific, confident answer must come from a real source"

> [!question] Predict  
> The assistant cites "Section 4.2 of the Returns Policy". No policy text was supplied. How much does that section number tell you about whether a source was consulted?

> [!check]- Answer & Why  
> **Nothing.** A section number is also just tokens that fit the pattern of policy writing.

**Refute.** In the failure case, no document was supplied, yet the answer contained a number of days, a refund term and a section reference. All of the detail came without any source.

**Repair.** Specific detail and assured tone are properties of the *writing*. Support is a relationship between a claim and a *text you can open*. Ask, "Which supplied sentence says this?" If none does, the claim is ungrounded.

#### Misconception 2: "Supplying the right passage guarantees a faithful answer"

An answer is **faithful** when it sticks to what the supplied text supports.

> [!question] Predict  
> R1–R3 are pasted in, and they contain everything needed. Name one way the answer could still go wrong.

> [!check]- Answer & Why  
> Any of these counts: stating a familiar value (30) instead of the supplied one (21), skipping a condition (the fee applies to *opened* desks), ignoring an exception (custom-size desktops), making an arithmetic slip, or adding a detail the passage never mentions.

**Refute.** The worked example had the right passage in the context window and still produced a 30-day window.

**Repair.** Treat "the passage was supplied" and "the answer follows the passage" as **two separate facts**. Verify the second one even when you know the first.

---

### Contrasting Cases

All five cases concern the return window. The company's current policy says 21 days.

| Case | What was supplied | Answer | Grounded? | Correct? |
| --- | --- | --- | --- | --- |
| A. Faithful | Current R1 | "21 days from delivery." | Yes | Yes |
| B. Ignores evidence | Current R1 | "30 days from delivery." | No | No |
| C. Lucky guess | Nothing | "21 days from delivery." | No | Yes |
| D. Outdated evidence | Last year's copy saying 14 days | "14 days from delivery." | Yes | No |
| E. Honest gap (non-example) | Only R2 | "The text provided does not state the return window." | Makes no claim about the window | Accurate about the text |

What separates them:

- **A and C** use identical words. Only A has support you can point to.
- **B and C** are both ungrounded, but only B is wrong. Ungrounded and false are different things.
- **A and D** are both grounded, but only A is right. Grounding ties an answer to the supplied text. It cannot repair that text.
- **E** is not an ungrounded claim about the window, because it declines to state one.

Grounded and correct are therefore two separate questions:

|  | Correct | Incorrect |
| --- | --- | --- |
| **Grounded** | Case A: the goal | Case D: fix the source text |
| **Ungrounded** | Case C: luck you cannot rely on | Case B: the answer left the evidence |

---

### Exit Check (Unassisted Production)

Answer each one from memory before opening it.

> [!question] 1. Mechanism recall  
> A coworker asks, "How could the assistant say '30 days' so confidently when it never saw our policy?" Explain in two or three sentences.

> [!check]- Answer & Why  
> A generator predicts tokens that fit, using patterns from training and whatever is in its context window. With no policy supplied, "30 days" fits the familiar shape of return-policy sentences, and nothing in the procedure requires a match with Lumen's document. The assured wording comes from the same patterns, so it is not proof of a source.

Use this new passage for questions 2 and 3:

> **S1.** Quiet hours start at 10 p.m. Sunday through Thursday.  
> **S2.** Guests may park in bays 1 to 6 for up to 48 hours.

> [!question] 2. Discrimination  
> Label each claim grounded or ungrounded.
>
> - (a) "A guest may park in bay 4 for one day."
> - (b) "On Saturday, quiet hours start at 11 p.m."
> - (c) "A guest may park in bay 9 if it is empty."
> - (d) "Quiet hours start at 10 p.m. on Tuesday."

> [!check]- Answer & Why
>
> - (a) **Grounded.** Bay 4 is within 1 to 6, and 24 hours is within 48.
> - (b) **Ungrounded.** S1 does not cover Saturday. The claim could still be true.
> - (c) **Ungrounded.** S2 allows bays 1 to 6 and gives no permission for bay 9.
> - (d) **Grounded.** Tuesday falls between Sunday and Thursday.

> [!question] 3. Novel transfer  
> A resident asks, "When do quiet hours start on Friday?" Write an answer in which every statement is supported by S1 and S2.

> [!check]- Answer & Why  
> "The rules provided give 10 p.m. for Sunday through Thursday. They do not say when quiet hours start on Friday."
>
> "There are no quiet hours on Friday" would also be ungrounded. A passage that is silent about Friday does not show that Friday has no rule.

> [!question] 4. Diagnosis  
> A teammate says, "We paste the current policy into every question, so wrong answers are now impossible." What is the flaw? Give two ways a wrong answer can still appear.

> [!check]- Answer & Why  
> The flaw is treating supplied evidence as enforced evidence. The passage changes which tokens are likely, but the answer is still produced by next-token prediction. The model might swap in a familiar value, drop a condition, miscalculate, add an unsupported detail, or answer a question the policy does not cover.

> [!question] 5. Spiral link: earlier ideas
>
> - (a) Could an *encoder* alone have written the "30 days" sentence?
> - (b) Your pasted passage is an old saved copy of the policy, and the answer repeats it faithfully. Using *source of truth* and *derived copy*, say where the fault is.

> [!check]- Answer & Why
>
> - (a) **No.** An encoder returns a vector, not sentences. The sentence came from a generator.
> - (b) The answer is grounded but wrong. The saved copy is a derived copy that has fallen behind the source of truth (the company's current policy). The fix is to refresh the copy. Checking the answer against the old passage alone would not reveal the problem.

---

### Retention Anchors

**Primitives**

- **Closed-book answering:** no source text is supplied, so the model relies on what training left behind.
- **Ungrounded claim:** the supplied text does not support it, whether or not it happens to be true.
- **Grounding in supplied evidence:** a reader with only that text could confirm the claim.

**Causal edges**

- Next-token prediction with no required match to a document → fluent claims can be invented.
- Supplying a passage → a supported answer becomes more likely, but is not forced.
- Outdated passage → an answer can be grounded and still wrong.

**Refuted misconceptions**

- ~~Specific and confident means sourced.~~ Ask which supplied sentence supports the claim.
- ~~The right passage guarantees a faithful answer.~~ Check each claim, even when the passage is right.

**Next:** the second failure, a table cut in half. There, the text handed to the model is itself damaged.
