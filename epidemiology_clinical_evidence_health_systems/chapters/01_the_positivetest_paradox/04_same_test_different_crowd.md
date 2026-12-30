## Same Test, Different Crowd

### Advance Organizer

**Where you are:** Chapter 1, *The Positive-Test Paradox*. You already know how a "99% accurate" test can still be wrong most of the time it says "positive."

**Refresher:** To find predictive value, imagine a crowd, split it into sick and well, split each group by test result, then read *across* one result row.

**Problem solved here:** A test earns a good reputation in one place, and someone proposes using it somewhere else. You will learn to predict what its results will mean in the new crowd.

Two words to know first:

- **Symptoms** are complaints you notice, such as a cough or fever.
- **Screening** means testing people who have no symptoms.

> [!question] Entry Prediction  
> One rapid test is used in two places: a free booth at a shopping mall, and a clinic for people who have a cough and live with an infected person.
>
> Compared with the mall, will a **positive** result at the clinic be more, less, or equally trustworthy? What about a **negative** result? Commit to both answers and give a reason.

> [!check]- Answer & Why  
> A positive is **more** trustworthy at the clinic. A negative is **less** trustworthy there.
>
> The clinic line holds more infected people. More of its positives therefore come from real cases, and there are also more real cases available for the test to miss. If you said "equal because it is the same test," hold on to that thought and check it against the counts below.

### Concrete-to-Abstract Model

#### Concrete: two lines, one test

The test catches 90% of infected people (sensitivity) and correctly clears 90% of uninfected people (specificity). We assume it behaves this way in both places. The infection and the numbers are invented for teaching.

Each line has 1,000 people. At the mall, 10 are infected. At the clinic, 300 are infected.

| Per 1,000 tested | Mall: infected | Mall: not infected | Clinic: infected | Clinic: not infected |
| --- | --- | --- | --- | --- |
| Test positive | 9 | 99 | 270 | 70 |
| Test negative | 1 | 891 | 30 | 630 |
| **Total** | **10** | **990** | **300** | **700** |

Now read across each result row.

| What you want to know | Mall | Clinic |
| --- | --- | --- |
| Positive is right (PPV) | 9 of 108 = **8.3%** | 270 of 340 = **79.4%** |
| Negative is right (NPV) | 891 of 892 = **99.9%** | 630 of 660 = **95.5%** |
| Infected despite a negative | 1 of 892 = **0.1%** | 30 of 660 = **4.5%** |

The mall booth is your "99% accurate test that is usually wrong" again: most of its positives are false alarms. The same test at the clinic is right about 4 positives in 5.

#### Naming what changed

- **Pre-test probability** is the chance that a person has the condition *before* you see the result. If you know only which group they came from, use that group's base rate: 1% at the mall, 30% at the clinic.
- **Post-test probability** is the chance that they have it *after* you see the result.

After a positive, post-test probability equals PPV. After a negative, it equals $1 - \text{NPV}$, because NPV is the chance of **not** having the condition.

| Group | Before testing | After a positive | After a negative |
| --- | --- | --- | --- |
| Mall | 1% | 8.3% | 0.1% |
| Clinic | 30% | 79.4% | 4.5% |

A result **updates** your starting point. It does not erase it.

#### Representational: why both values move

```mermaid
flowchart TD
    A["Same test, higher-risk group"] --> B["Pre-test probability rises"]
    B --> C["More infected people in line"]
    B --> D["Fewer uninfected people in line"]
    C --> E["More true positives"]
    D --> F["Fewer false positives"]
    C --> G["More missed cases"]
    D --> H["Fewer true negatives"]
    E --> I["PPV rises"]
    F --> I
    G --> J["NPV falls"]
    H --> J
```

The same pattern holds across every starting point. The graph below uses our 90% / 90% test.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Predictive values against pre-test probability (svg_diagram)</title>  
<line x1="60" y1="250" x2="460" y2="250" stroke="currentColor" />  
<line x1="60" y1="250" x2="60" y2="50" stroke="currentColor" />  
<line x1="64" y1="250" x2="64" y2="45" stroke="gray" stroke-dasharray="2 4" />  
<line x1="180" y1="250" x2="180" y2="45" stroke="gray" stroke-dasharray="2 4" />  
<text x="64" y="36" text-anchor="middle" fill="currentColor">Mall 1%</text>  
<text x="180" y="36" text-anchor="middle" fill="currentColor">Clinic 30%</text>  
<polyline fill="none" stroke="`#2563eb`" stroke-width="3" points="60,250 64,233.4 80,185.8 100,150 140,111.6 180,91.2 220,78.6 260,70 300,63.8 340,59 380,55.4 420,52.4 460,50" />  
<polyline fill="none" stroke="`#d97706`" stroke-width="3" stroke-dasharray="8 5" points="60,50 100,52.4 140,55.4 180,59 220,63.8 260,70 300,78.6 340,91.2 380,111.6 420,150 440,185.8 456,233.4 460,250" />  
<text x="52" y="254" text-anchor="end" fill="currentColor">0%</text>  
<text x="52" y="154" text-anchor="end" fill="currentColor">50%</text>  
<text x="52" y="54" text-anchor="end" fill="currentColor">100%</text>  
<text x="60" y="268" text-anchor="middle" fill="currentColor">0%</text>  
<text x="260" y="268" text-anchor="middle" fill="currentColor">50%</text>  
<text x="460" y="268" text-anchor="middle" fill="currentColor">100%</text>  
<text x="260" y="286" text-anchor="middle" fill="currentColor">Pre-test probability</text>  
<line x1="90" y1="307" x2="120" y2="307" stroke="`#2563eb`" stroke-width="3" />  
<text x="126" y="311" fill="currentColor">PPV (positive is right)</text>  
<line x1="300" y1="307" x2="330" y2="307" stroke="`#d97706`" stroke-width="3" stroke-dasharray="8 5" />  
<text x="336" y="311" fill="currentColor">NPV (negative is right)</text>  
</svg>

#### Abstract: the rule

> **For the same imperfect test, with sensitivity and specificity unchanged: as pre-test probability rises, PPV rises and NPV falls. As it falls, the reverse happens.**

This gives two ways to deploy a test:

- **Mass testing:** test everyone, whatever their risk. Pre-test probability is usually low when the condition is uncommon.
- **Targeted testing:** test people who have a reason to be tested, such as symptoms or close contact with a case. Their pre-test probability is higher.

Screening can be either one. Screening only a high-risk group, none of whom has symptoms, is still targeted testing.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: from specialist clinic to healthy adults

A test has 80% sensitivity and 95% specificity. In a specialist clinic, 40% of patients have the condition. Someone proposes screening healthy adults, where 2% have it.

| Step | Clinic (40%) | Healthy adults (2%) | Why this step |
| --- | --- | --- | --- |
| 1. Predict direction | Starting point is high | PPV should fall, NPV rise | A prediction catches arithmetic slips |
| 2. Split 1,000 by truth | 400 have it, 600 do not | 20 have it, 980 do not | Pre-test probability sets the crowd |
| 3. Apply 80% to those who have it | 320 caught, 80 missed | 16 caught, 4 missed | Sensitivity acts only on this group |
| 4. Apply 95% to those who do not | 570 cleared, 30 false alarms | 931 cleared, 49 false alarms | Specificity acts only on this group |
| 5. PPV: read across positives | 320 / 350 = **91.4%** | 16 / 65 = **24.6%** | You know the result, not the truth |
| 6. NPV: read across negatives | 570 / 650 = **87.7%** | 931 / 935 = **99.6%** | Same reason, other row |

In the clinic, about 9 positives in 10 are real. Among healthy adults, about 3 in 4 positives are false alarms.

#### Your turn: a middle group

> [!question] Faded step  
> Use the same test (80% sensitivity, 95% specificity) in a walk-in clinic where 10% have the condition.
>
> 1. Before calculating: where should PPV fall compared with 24.6% and 91.4%?
> 2. Of 1,000 people, 100 have it and 900 do not.
> 3. True positives = ____ and false negatives = ____
> 4. False positives = ____ and true negatives = ____
> 5. PPV = ____ and NPV = ____

> [!check]- Answer & Why
>
> 1. **Between them**, because 10% lies between 2% and 40%.
> 2. 80 true positives and 20 false negatives, since sensitivity applies to the 100 who have it.
> 3. 45 false positives and 855 true negatives, since 5% of the 900 who do not have it get a false alarm.
> 4. PPV = 80 / 125 = **64%**. NPV = 855 / 875 = **97.7%**.
>
> NPV also lands between the other two values. Moving up in pre-test probability trades some trust in negatives for more trust in positives.

#### Misconception repair

**The tempting belief:** "This test performs well in a specialist clinic, so it will be just as informative for screening healthy people."

**What is wrong:** Sensitivity and specificity describe how the test responds when the truth is already known. A person holding a result needs predictive value, which also depends on who was in line. In the example, PPV fell from 91.4% to 24.6% although we changed nothing about the test.

**Watch the opposite trap too.** The 99.6% NPV among healthy adults looks impressive, but 98% of them did not have the condition *before* testing. Always compare post-test probability with pre-test probability to see what the result added.

**Does screening always save lives?** These counts cannot show that. They tell you who gets flagged, missed, or falsely alarmed. Whether finding a case earlier changes what happens to that person is a separate question that needs its own evidence. Meanwhile, the 49 false alarms can bring worry, cost, and further procedures.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using a formula, explain to a friend why moving a test from the general public to a high-risk group raises PPV and lowers NPV.

> [!check]- Answer & Why  
> The high-risk group has more people with the condition and fewer without it.
>
> - **Positive results:** more come from real cases and fewer from false alarms, so a positive is more trustworthy.
> - **Negative results:** more real cases are available to be missed and fewer healthy people are being correctly cleared, so a negative is less trustworthy.
>
> A complete answer names **both groups** and **both result rows**. The test itself has not improved or worsened.

> [!question] 2. Judge a new claim  
> A vendor says: "At our specialist clinic, 9 in 10 positives were real. Offer this test to all 10,000 of your employees." The test has 90% sensitivity and 98% specificity. The clinic's pre-test probability was 20%. Your estimate for employees is 1%.
>
> Predict the direction of change, calculate both predictive values for employees, and judge the claim.

> [!check]- Answer & Why  
> **Direction:** pre-test probability falls, so PPV falls and NPV rises.
>
| 10,000 employees | Have it (100) | Do not (9,900) |
| --- | --- | --- |
| Positive | 90 | 198 |
| Negative | 10 | 9,702 |
>
> PPV = 90 / 288 = **31%**. NPV = 9,702 / 9,712 = **99.9%**.
>
> **Judgment:** the clinic figure does not transfer. About 7 in 10 employee positives would be false alarms. The vendor quoted a result from a crowd with a much higher starting point. Before agreeing, you would also want to know what happens to the 288 people flagged and whether finding the condition this way helps them.

> [!question] 3. Judge a negative  
> A person with symptoms and a known close contact tests negative. A colleague says, "This test had a 99.9% NPV at the mall, so this person is almost certainly clear." What is your reply?

> [!check]- Answer & Why  
> The mall figure belongs to a low pre-test probability. This person's starting point is much higher, so NPV is **lower** for them. With our first test at a 30% starting point, 4.5% of negatives were still infected, compared with 0.1% at the mall.
>
> The exact figure depends on this person's test and pre-test probability. The direction of the error is clear: the colleague is too reassured.

### Retention Anchors

**Core primitives**

- **Pre-test probability:** chance of having the condition before the result.
- **Post-test probability:** chance of having it after the result (PPV after a positive, $1 - \text{NPV}$ after a negative).
- **Mass versus targeted testing:** test everyone, or test those with a reason.

**Causal edges**

- Higher pre-test probability → more true positives and fewer false positives → PPV rises.
- Higher pre-test probability → more false negatives and fewer true negatives → NPV falls.

**Boundary conditions**

- The rule compares the same test with unchanged sensitivity and specificity. Real tests can behave somewhat differently between groups, so check where the numbers came from.
- A test with no false positives at all would keep PPV at 100%, and one with no false negatives would keep NPV at 100%, wherever there are results of that kind.
- Pre-test probability is often an estimate. If unsure, calculate a low and a high value and see whether your judgment changes.

**One question to carry with you:** *"Who was in line, and who will be in line now?"*
