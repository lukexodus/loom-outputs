## Chapter 1 Synthesis: The Positive-Test Paradox

A test result means something only when you know **how the test behaves** and **who was tested**. This sheet connects those two ideas.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    REF["Reference standard and study participants"] -->|"shape how far to trust"| PERF["Sensitivity and specificity"]
    CUT["Cutoff"] -->|"trades misses for false alarms"| PERF
    WHO["Who is in line"] -->|"sets"| PRE["Pre-test probability (starts from prevalence)"]
    PRE -->|"splits crowd into sick and not sick"| BOXES["Four boxes: TP, FN, FP, TN"]
    PERF -->|"splits each group by result"| BOXES
    BOXES -->|"pool all positives"| PPV["PPV: share of positives that are real"]
    BOXES -->|"pool all negatives"| NPV["NPV: share of negatives that are right"]
    PPV --> POST["Post-test probability"]
    NPV --> POST
    POST -->|"if positive, maybe test again"| CONF["Confirmatory test"]
    CONF -->|"independent errors: large update"| NEW["Updated probability"]
    CONF -->|"shared errors: small update"| NEW
    POST --> ACT["Decision and action"]
    NEW --> ACT
    ACT -->|"a separate question needing its own evidence"| BEN["Does testing improve health?"]
```

### Side-by-Side Discrimination Table

| A vs. B | Use A when you ask | Use B when you ask | Failure mode |
| --- | --- | --- | --- |
| **Sensitivity** vs. **PPV** | "Of sick people, how many are flagged?" | "Of flagged people, how many are sick?" | Telling someone with a positive result that the sensitivity is their chance of being sick |
| **Specificity** vs. **NPV** | "Of people who are not sick, how many are cleared?" | "Of cleared people, how many are not sick?" | Assuming high specificity makes a negative reassuring |
| **False positive** vs. **false negative** | A person without the condition is flagged | A person with the condition is cleared | Using (1 − sensitivity) to count false alarms |
| **Pre-test** vs. **post-test probability** | "How likely was it before this result?" | "How likely is it now?" | Ignoring symptoms, history or the reason for testing |
| **Mass** vs. **targeted testing** | You want to look across everyone, including people with no known reason | You want to test people with a higher starting chance | Mass: many false alarms when the condition is rare. Targeted: misses cases outside the target group |
| **Independent** vs. **shared errors** | The second test can fail for different reasons | The second test tends to be fooled by the same thing | Counting a repeated mistake as fresh evidence |
| **Moving the cutoff** vs. **a better test** | You accept trading one error for the other | You need the groups separated more clearly | Expecting a new cutoff to shrink both errors |
| **Detection** vs. **benefit** | "Does it find the condition?" | "Are people better off because it was found?" | Assuming more cases found means more lives saved |

### Interleaved Practice Set

> [!question] 1. Two beeps  
> A condition affects 2% of a screened group. A test has 90% sensitivity and 95% specificity. Use a crowd of 20,000.
>
> (a) What is the PPV of one positive?  
> (b) Everyone who tests positive gets a second test, also 90% sensitive and 95% specific, with errors independent of the first. What share of double positives are real?  
> (c) What changes if the "second test" repeats the first and is fooled by exactly the same things?

> [!check]- Answer & Why  
> **(a)** 400 are sick and 19,600 are not.
>
> - True positives: 90% of 400 = 360
> - False positives: 5% of 19,600 = 980
> - PPV = 360 / 1,340 ≈ **27%**
>
> **(b)** Only the 1,340 positives are retested.
>
> - True positives that remain: 90% of 360 = 324
> - False positives that remain: 5% of 980 = 49
> - PPV = 324 / 373 ≈ **87%**
>
> **(c)** If the errors are completely shared, the same people test positive again, so the PPV stays about **27%**.
>
> **Notice the cost:** requiring two positives in (b) catches 324 of 400 sick people (81%), down from 360 (90%). Fewer false alarms came with more misses.

> [!question] 2. The same "negative"  
> A test is 90% sensitive and 90% specific. At Clinic A, 5% of those tested have the condition. At Clinic B, which sees people with strong symptoms, 60% do. A patient at each clinic tests negative. Who should feel more reassured, and by how much?

> [!check]- Answer & Why  
> Use 1,000 people per clinic.
>
|  | Clinic A | Clinic B |
| --- | --- | --- |
| False negatives | 5 | 60 |
| True negatives | 855 | 360 |
| NPV | 855 / 860 ≈ 99.4% | 360 / 420 ≈ 86% |
| Still sick despite a negative | about 0.6% | about 14% |
>
> The **Clinic A patient** has much more reason for reassurance. At Clinic B, about 1 in 7 negative results is wrong, even though the test is identical. A negative there may well call for further checking.

> [!question] 3. Choose the line  
> In a group of 100 sick and 900 not-sick people, one test can use either of two cutoffs.
>
| Cutoff | Sick flagged | Not-sick flagged |
| --- | --- | --- |
| Low | 95 | 180 |
| High | 70 | 18 |
>
> This is a first screen. Missing a case is dangerous, and positives get a safe, accurate follow-up test. A colleague picks the high cutoff "because its PPV is better." Do you agree?

> [!check]- Answer & Why
>
| Cutoff | Sensitivity | Specificity | PPV | Missed cases |
| --- | --- | --- | --- | --- |
| Low | 95% | 80% | 95 / 275 ≈ 35% | 5 |
| High | 70% | 98% | 70 / 88 ≈ 80% | 30 |
>
> The colleague is right that PPV is higher, but that is the wrong priority here. The **low cutoff** fits better: it misses 25 fewer cases, and the follow-up can sort out many false alarms. The price is 162 more false alarms to follow up.
>
> The answer could change if follow-up were risky, costly or unavailable.

> [!question] 4. The brochure  
> A home test advertises: "In our study, 90% of positive results were correct!" The study used 200 people with advanced disease and 200 healthy students. It found 95% sensitivity and 90% specificity. Buyers are members of the public, of whom about 1% have the disease. What should you challenge?

> [!check]- Answer & Why  
> **The study crowd.** Half of the participants were sick: 190 true positives and 20 false positives give 190 / 210 ≈ 90%. That PPV belongs to the study's mix.
>
> **The buyers' crowd.** In 10,000 buyers, 100 are sick:
>
> - True positives: 95
> - False positives: 10% of 9,900 = 990
> - PPV = 95 / 1,085 ≈ **9%**
>
> **The study participants.** Advanced disease may be easier to detect than early disease, and healthy students may produce fewer look-alike signals than typical buyers. Both sensitivity and specificity could be worse in real use, so even 9% may be optimistic.
>
> Also ask how the study decided who was truly sick, and whether using the test leads to better health.

### Novel Transfer Challenge

> [!question] The essay detector  
> A school buys software that flags AI-written essays. The vendor says it flags **95% of AI-written essays** and clears **98% of human-written ones**. These figures came from comparing essays generated entirely by AI with essays written entirely by people.
>
> Suppose that at this school, 4% of essays are AI-written. A teacher proposes: "If the software flags an essay, run it again. Two flags means we discipline the student."
>
> 1. Taking the vendor's numbers at face value, what share of flags are correct?
> 2. Students with a very plain, formulaic writing style turn out to be cleared only 90% of the time. Assuming the same 4% and 95%, what is the PPV for them?
> 3. What is wrong with the teacher's plan, and what would be better?

> [!check]- Answer & Why  
> **1. All students.** Take 5,000 essays: 200 AI-written and 4,800 human-written.
>
> - True flags: 95% of 200 = 190
> - False flags: 2% of 4,800 = 96
> - PPV = 190 / 286 ≈ **66%**
>
> About 1 in 3 flags points at a student who did not do it.
>
> **2. Plain-style writers.** Take 500 essays: 20 AI-written and 480 human-written.
>
> - True flags: 95% of 20 = 19
> - False flags: 10% of 480 = 48
> - PPV = 19 / 67 ≈ **28%**
>
> Most flags in this group are false. A school-wide figure can hide a much worse result for a subgroup.
>
> **3. The plan.**
>
> - **The errors are shared.** Running the same software on the same essay will probably repeat the same mistake. A second detector built in a similar way may share it too.
> - **The study cases were clear-cut.** Real essays may be partly AI-written or lightly edited. If sensitivity fell to 60% with 98% specificity, the school-wide PPV would be 120 / 216 ≈ 56%.
> - **A flag is not proof.** Treat it as a reason to look further, using evidence that can fail differently: draft history, earlier writing, and a fair conversation in which the student explains the work.
> - **Benefit needs its own check.** Catching more cases does not show that the policy improves learning or treats students fairly. False accusations are a real harm.

**Carry forward:** when you see a result, ask **"Which number, measured on whom, applied to which crowd, and what happens next?"**
