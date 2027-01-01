## What Is vs. What Ought to Be

### Advance Organizer

This is the first tool in **Thinking Tools From Zero**. Later units use it on hard cases in hospitals, schools, workplaces, technology and public life.

The problem it solves is that two people can argue "The system is safe!" and "No, it isn't!" for an hour. One is quoting test results, while the other is talking about what people deserve. Before answering a sentence like that, you need to know **what kind of sentence it is**.

*All cases and numbers in this unit are invented for practice.*

### Entry Prediction

> [!question] Entry Prediction  
> A hospital has one free breathing machine (a *ventilator*), and two patients need it tonight. Ana, 78, arrived first. Marco, 30, arrived ten minutes later. Staff members say:
>
> 1. "Ana arrived before Marco."
> 2. "Marco is more likely than Ana to recover if he gets the machine."
> 3. "Whoever arrived first should get the machine."
> 4. "Giving it to Marco would be abandoning Ana."
>
> You may ask for any record, scan or test result you like. Which sentences could that settle: **fully, partly, or not at all**? Write your answers before reading on.

> [!check]- Answer & Why
>
> 1. **Fully, or very nearly.** An arrival log or camera records who came first.
> 2. **Largely, though not with certainty.** It is about what will happen, so scans and records of similar patients can count for or against it.
> 3. **Not by itself.** A log shows who came first. It does not show that coming first *ought* to count.
> 4. **Partly.** Records can show what care Ana would still get. Whether that amounts to *abandoning* her, meaning failing someone you owed help, is not on any scan.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what could change your mind?

Suppose Nurse Cruz believes Marco arrived first. Someone shows her the log, which says Ana did. A sensible person changes her mind.

Now suppose she believes "whoever arrived first should get the machine." Showing her the log again does nothing. What might move her is a reason like this: "Ana lives across the street and Marco lives an hour away. Going by arrival mostly rewards living close."

That reason uses a fact about where they live. It moves her because she also cares whether the way of choosing is **fair**.

#### Representational: sort the four sentences

| Sentence | What could move a mind | Kind |
| --- | --- | --- |
| Ana arrived before Marco. | Log, camera, witness | Factual claim |
| Marco is more likely to recover. | Scans, records of similar patients | Factual claim |
| Whoever arrived first should get it. | Reasons about what makes a fair way to choose | Value claim |
| Giving it to Marco would be abandoning Ana. | Records about her care **and** reasons about what she is owed | Uses a loaded word |

Here are the three ideas by name:

- A **factual claim** says how things are, were or will be. Observing, counting, recording or testing could count for or against it.
- A **value claim** says that something is good, bad, fair or unfair, or that it should or should not be done. Supporting it takes reasons about what matters.
- A **loaded word** bundles fact and value: it *describes* and *judges* at the same time. "Abandoning" is one. Philosophers often call these *thick* words.

```mermaid
flowchart TD
  S["A sentence about a case"] --> L{"Does one of its words both describe and judge?"}
  L -->|Yes| SPLIT["Loaded word: split it"]
  SPLIT --> F["Factual claim<br/>Check by observing, counting, records, tests"]
  SPLIT --> V["Value claim<br/>Weigh reasons about what matters"]
  L -->|No| Q{"What is the sentence doing?"}
  Q -->|"Saying what is, was or will be"| F
  Q -->|"Saying what is good, fair or should be done"| V
```

#### Abstract: the general pattern

> **A sentence's kind depends on what could reasonably change a mind about it, not on how confident, official or technical it sounds.**

#### Worked example: splitting "reckless"

Ben, a warehouse worker, found leaking chemical drums behind the loading dock. That evening he posted online that his supervisor had dumped them. He had not checked who put them there. A coworker says, "Ben was reckless."

| Step | Result | Why this step |
| --- | --- | --- |
| 1. Find the word. | "Reckless" | It tells us how Ben acted and also blames him. |
| 2. Ask what you would have to see for it to fit. | Ben named someone without checking, this could cost her the job, and he could tell that it might. | These are **factual**: each can be investigated. |
| 3. Ask what the word blames. | Putting her job and good name in danger without checking was not justified. | This is **value**: no record displays "not justified". |
| 4. Try keeping the facts but refusing the word. | "He didn't check, but the drums were leaking into drinking water and every hour mattered. That wasn't reckless." | The reply makes sense, so the facts in step 2 did not by themselves force the blame. |
| 5. Say what could move each part. | Fact: evidence that he had checked. Value: reasons about urgency and what is owed to an accused person. | Each part now gets the right kind of answer. |

Step 4 also shows that the reply brings in something new, the drinking water. That is a further factual claim to check, followed by a value claim about whether urgency excuses naming her.

#### Faded example 1: "safe"

> [!question] Finish the split  
> A school installs cameras that recognise faces and flag people who are not enrolled. The principal says, "The system makes the school safe."
>
> - **Word:** safe
> - **Factual part:** with the cameras, fewer outsiders get in and fewer students get hurt.
> - **Value part:** ______
> - **What could move each part:** ______

> [!check]- Answer & Why  
> **Value part:** the danger that remains is small enough to accept, and the harms being counted are the ones that matter. *Why:* counting injuries tells you how many happen, not how few is few enough. It also does not tell you whether being wrongly flagged counts as a harm against "safe".
>
> **What moves them:** for the factual part, records from before and after installation (checking that nothing else changed that could explain the difference). For the value part, reasons about what students are owed, including whether being watched all day harms them.

#### Faded example 2: "efficient"

> [!question] Do the whole split  
> A clinic manager says, "Cutting appointments from 20 minutes to 10 is efficient: a doctor who saw 18 patients a day can now see 36." Give the factual part, the value part, and one thing that could move each.

> [!check]- Answer & Why  
> **Factual part:** in the same working time, the doctor can see twice as many patients, since $18 \times 20 = 360$ minutes and $36 \times 10 = 360$ minutes. Records of actual visits could show this is wrong, for example if short visits run over.
>
> **Value part:** seeing more patients is worth what is lost by making each visit shorter. Reasons about whether patients are owed time to be heard bear on this.
>
> **Why split it:** someone can accept that 36 patients are seen and still call the change "rushed". If many of the 36 are return visits because problems were missed, the factual case for "efficient" weakens too.

### First-Principles Mechanism & Misconceptions

#### Why the two kinds need different support

A factual claim tries to match the world, so the world can push back: you look, count or test.

A value claim is about what should matter or be done. Looking harder tells you more about what happens, but an observation alone does not tell you that it *ought* to happen. Something about what matters has to be added.

Suppose the school's cameras flag 40 people in a month. Of these, 30 are enrolled students flagged by mistake, leaving $40 - 30 = 10$ real outsiders. You can recount and confirm 30 and 10. Whether stopping 30 students by mistake is acceptable in order to catch 10 outsiders is not a third number hidden in the data.

Facts still matter greatly. Many people would judge the cameras differently if none of the flags were mistakes, or if all 40 were. **Facts feed value claims but do not finish them.**

A loaded word can hide this. Because one word carries both parts, agreeing with the facts can feel like agreeing with the judgment. Splitting it puts the judgment where you can ask for its reasons.

#### Where sorting gets tricky

| Case | How to treat it |
| --- | --- |
| "Marco arrived first," when the log says otherwise | Still factual. "Factual" names the kind of claim; it does not mean "true". |
| "These containers will last 60 years." | Factual, even though evidence can support it without proving it. |
| "Most staff think first-come is fair." | Factual claim *about opinions*. It does not show that first-come is fair. |
| "The test results should arrive by noon." | Usually a factual forecast, despite the word "should". |
| "He lied, and that was wrong." | Two claims: one factual, one value. |
| "This helmet passed the national safety test." | Factual. Whether the test demands enough is a further question involving values. |

Philosophers disagree about whether value claims are ultimately a special sort of fact. This tool does not require settling that. It asks only what kind of support a claim needs.

#### Misconception 1: "Value claims are only personal taste"

> [!question] Predict  
> A team lead puts her own name on a trainee's work after promising the trainee credit. She says, "Whether that's wrong is just taste, like preferring mango to pineapple. No reason can bear on it." Name a reason that would test her claim.

> [!check]- Answer & Why  
> **Refute:** she made a promise and the trainee relied on it. She might also object if her own manager did the same to her, in which case she must show what is different or rethink a view. Reasons like these have a grip on the case. No broken promise is involved in liking mango.
>
> **Repair:** value claims can be supported well or badly. Good reasons do not guarantee agreement, but "people disagree" is not the same as "no reason counts".

#### Misconception 2: "Words like 'safe' just report facts"

> [!question] Predict  
> A town buries chemical waste. The containers are expected to last 60 years, and the waste stays harmful for 300 years. An official report says, "Storage is safe." Do these two numbers settle whether it is?

> [!check]- Answer & Why  
> **Refute:** they show that for $300 - 60 = 240$ years the waste is still harmful after the containers' expected life. That is a serious problem for the report. But "safe" also depends on how much could leak (factual) and how much danger is acceptable to leave to people not yet born (value).
>
> **Repair:** ask "Safe for whom, for how long, and how much harm is being accepted?" Some of the answers are measurements and some are judgments.

#### Misconception 3: "If people disagree about right and wrong, someone has a fact wrong"

> [!question] Predict  
> Dr. Lim and Nurse Cruz check the records together. Both now agree that Ana came first and that Marco is more likely to recover. Must they agree about who gets the machine?

> [!check]- Answer & Why  
> **No.** Lim may say, "It should go where it is most likely to save a life." Cruz may say, "Patients must be able to trust that arriving first counts." Both accept the same facts.
>
> **Repair:** check the facts first, because some quarrels do end there. If people still disagree, another copy of the same log will not help. They need to examine their reasons about what matters.

#### Two tempting shortcuts

> [!question] Predict  
> (a) The hospital posts a written instruction: "The machine goes to the patient in greatest need." Does this close the question?
>
> (b) A camera company says, "We built this to protect children, so it cannot be harming them." What has this shown?

> [!check]- Answer & Why  
> **(a) Not necessarily.** "Need" could mean *sickest right now* or *able to gain the most*, which may point to different patients. Choosing between those meanings involves a value claim. Writing down an answer does not remove the need for reasons behind it.
>
> **(b) At most, why they built it**, which is a factual claim about their aims. It does not show how many students are wrongly flagged (factual) or whether that harm is acceptable (value). A system built with good aims can still do harm.

### Contrasting Cases

Joy works in a warehouse. She discovers that her friend Dan has been skipping forklift brake checks.

| Sentence | Kind | What could move a mind |
| --- | --- | --- |
| "Dan's check sheet has 6 blank days this month." | Factual | The sheet, Dan's account, other records |
| "Joy ought to report skipped checks, even by a friend." | Value | Reasons about coworkers' safety and what friendship asks |
| "Reporting Dan would be **betraying** him." | Loaded word | Fact: did she promise silence? Value: would breaking that trust wrong him? |
| "By reporting it, Joy would be **protecting** her team." | Loaded word | Fact: does reporting reduce the danger? Value: is that a danger she should guard them from? |
| **Non-example:** "Most workers here call reporting a friend betrayal." | Factual | A survey. The speaker reports a judgment without making it. |
| **Non-example:** "Dan's check sheet should reach the office by Friday." (meaning it is expected) | Factual | Delivery records |

Rows 3 and 4 can describe **the same act**. "Betraying" and "protecting" each bring a judgment with them, and both might even apply. Choosing one word does not remove the need to look at the other.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can testing tell you more and more about how long waste containers last, yet never by itself show that burying waste in a town is acceptable?

> [!check]- Answer & Why  
> Testing bears on what *will happen*. "Acceptable" says what people *may rightly do*. The test results matter to that judgment, but you also need reasons about what matters, such as what is owed to later residents.

> [!question] 2. Discrimination  
> Sort each sentence about a school phone app.
>
> a. "The app records each student's location every five minutes."  
> b. "A school should not track students after classes end."  
> c. "The app spies on students."  
> d. "Most parents approve of the app."  
> e. "The app should finish updating tonight."

> [!check]- Answer & Why
>
> - **a. Factual:** the app's records can be inspected.
> - **b. Value:** it says what a school should not do.
> - **c. Loaded word:** "spies" suggests facts (watching, perhaps unnoticed or without agreement) and a judgment that the watching is wrong.
> - **d. Factual:** it reports opinions, which a survey could check.
> - **e. Factual:** "should" forecasts timing here.

> [!question] 3. Novel transfer  
> A company uses a program to sort job applications. A manager says: "It is **efficient**: it reads 500 applications in 1 hour, while our staff needed 25 hours. It is **fair**: it applies the same steps to everyone. And we meant well, so nobody is harmed."
>
> Split "efficient" and "fair", say what could move each part, and say what meaning well settles.

> [!check]- Answer & Why  
> **Efficient.** *Factual:* the program does the reading in one twenty-fifth of the time, which timing can check. *Value:* the speed is worth any loss in the quality of the sorting. Reasons about what applicants and the company should get from the process bear on this.
>
> **Fair.** *Factual:* it applies the same steps to everyone, which tests and inspection can check. *Value:* applying the same steps is enough to treat people properly. Someone could challenge this: if the program rejects every applicant with a gap in work history, it treats all alike but may shut out someone who paused to care for a sick parent.
>
> **Meaning well.** It is a claim about the builders' aims. It does not show that nobody is harmed, which needs its own evidence.

> [!question] 4. Spiral link: promises and trust  
> You promise to keep private whatever a coworker is about to say. They reveal that they have been signing off fire-exit checks they never did. Another coworker says, "Telling anyone would be **disloyal**." Split the word, then name one fact and one reason that could affect your view.

> [!check]- Answer & Why  
> **Factual part:** telling would pass on something shared in trust, against your promise, and might get your coworker into trouble. **Value part:** doing that would wrong them, because you owe them your silence.
>
> **A fact that could matter:** whether any exit is blocked right now. **A reason that could matter:** a promise to keep a secret may not reasonably cover hiding a danger to other people.
>
> Sorting does not decide what you should do. It shows what needs checking and what needs reasons.

### Retention Anchors

**Primitives**

- **Factual claim:** what is, was or will be. It may be true or false.
- **Value claim:** what is good, bad or fair, or what should be done.
- **Loaded word:** description and judgment bundled in one word.

**Causal links**

- Observation can count for or against what *is*, so factual claims answer to evidence.
- Observation alone does not say what *ought* to be, so value claims also need reasons about what matters.
- A loaded word can carry a judgment in with a description, so split it.

**Refuted misconceptions**

- "It's only taste." Reasons such as promises and consistency can bear on value claims.
- "'Safe' is just a measurement." It also judges what danger is acceptable.
- "Agree on the facts and the argument is over." People can accept the same facts and still disagree.
- "It's written down, so it's settled." The wording still needs interpreting and defending.
- "We meant well, so no harm was done." Aims and results need separate checking.

**The question to keep:** *What could reasonably change a mind about this sentence?*

**Next:** you will lay out the reasons someone gives for a claim and find what they rely on without saying it.

<append_end_marker></append_end_marker>
