## Testing Twice and Moving the Cutoff

### Advance Organizer

In **ch01.it04: Same Test, Different Crowd**, you saw that the same test gives a more believable positive in a crowd where the disease is more common.

That raises two practical questions about a weak positive:

1. **Can we test again?** This is called **confirmatory testing**: a further test on people whose first result was positive, to check it.
2. **Can we change what counts as positive?** Many tests give a number, and someone chooses the line above which it is called positive.

Both can help, and both have limits that a health package or screening proposal may not mention.

> [!question] Entry Prediction  
> A disease affects 1 in 100 people. Test A catches 90% of those who have it and wrongly flags 10% of those who don't. Maria tests positive.
>
> Commit to a rough percentage for each case. What is the chance she has the disease if:
>
> 1. Test A is run again and is positive again?
> 2. A different test, equally accurate but working in a different way, is also positive?

> [!check]- Answer & Why  
> After one positive, the chance is only about 8%.
>
> 1. For the same test again, the answer can be anywhere from **about 8% (nothing learned)** upward. It depends on *why* Test A gets things wrong.
> 2. If the second test's mistakes are unrelated to the first test's mistakes, the chance rises to **45%**.
>
> The two accuracy figures alone cannot settle question 1. You also need to know whether the errors repeat.

### Intuition to Formalism

#### Concrete: two ways to be fooled

Many test kits use **antibodies**, which are proteins that stick to one particular target. Suppose Maria's blood contains an unusual substance that sticks to the parts of Test A and produces a signal, although she does not have the disease. Run Test A again and the same substance is still there.

Now suppose instead that the first error was a one-off slip, such as a splash from a neighbouring sample. A repeat with a fresh sample is unlikely to suffer the same accident.

- **Shared error:** whatever fooled the first test tends to fool the second.
- **Independent errors:** knowing that the first test was wrong about a person tells you nothing extra about whether the second will be wrong about that person.

#### Representational: 10,000 people

These numbers are invented for teaching. The crowd has 100 people with the disease and 9,900 without it. Test A gives 90 true positives, 10 false negatives, 990 false positives and 8,910 true negatives.

So the first positive predictive value is $90 / (90 + 990) = 90/1{,}080 \approx 8.3\%$.

```mermaid
flowchart TD
    A["10,000 screened"] --> B["100 have the disease"]
    A --> C["9,900 do not"]
    B --> D["90 positive on test 1"]
    B --> M["10 missed"]
    C --> E["990 false alarms"]
    C --> N["8,910 cleared"]
    D --> F{"Second test on the 1,080 positives"}
    E --> F
    F -->|"Errors independent"| G["81 true + 99 false: 45% have it"]
    F -->|"Errors fully shared"| H["90 true + 990 false: 8.3% have it"]
```

#### Worked example: three versions of the second test

**Version 1: independent errors.** The second test also catches 90% and wrongly flags 10%.

1. Of the 90 true positives, it catches 90%, giving **81**. It gets its own chance to miss.
2. Of the 990 false alarms, it wrongly flags 10%, giving **99**. Being fooled once does not make these people more likely to fool it.
3. Among double positives, $81 / (81 + 99) = 81/180 = 45\%$ have the disease.

The second test removed 891 of 990 false alarms but only 9 of 90 true cases. That imbalance is why confidence rises.

**Version 2: fully shared errors.** Every person gets the same result again. The counts stay at 90 and 990, so the chance stays at **8.3%**. A second piece of paper arrived, but no new information did.

**Version 3: partly shared errors.** Of the 990 false alarms:

1. Suppose 800 come from something stable in the person, so all 800 flag again.
2. The other 190 were chance slips, and 10% of them flag again, giving 19.
3. Assume all 90 true cases flag again.
4. The result is $90 / (90 + 800 + 19) = 90/909 \approx 9.9\%$.

The repeat helped a little, because only the unshared slips could be removed.

#### Faded example: you finish it

> [!question] Complete steps 2 and 3  
> In a crowd of 10,000, 200 people have the disease. Both tests catch 90%, wrongly flag 10%, and have independent errors.
>
> 1. *(Done)* First test: 180 true positives and 980 false positives, so $180/1{,}160 \approx 15.5\%$.
> 2. How many of each are positive on the second test?
> 3. What share of double positives have the disease?

> [!check]- Answer & Why  
> 2. True: $180 \times 90\% = 162$. False: $980 \times 10\% = 98$.  
> 3. $162/(162+98) = 162/260 \approx 62.3\%$.
>
> This is higher than the 45% above because the disease was more common to begin with. The post-test probability after test 1 (15.5%) acts as the pre-test probability for test 2.

#### Abstract rule

$$
\text{chance after two positives} = \frac{TP_1 \times s_2}{TP_1 \times s_2 + FP_1 \times f_2}
$$

- $TP_1$ and $FP_1$ are the true and false positives from the first test.
- $s_2$ is the share of the **true** first positives that flag again.
- $f_2$ is the share of the **false** first positives that flag again.

The second positive adds more when $f_2$ is much smaller than $s_2$. If the two are equal, it adds nothing. With independent errors, $f_2$ is the second test's ordinary false-positive share. With shared errors, $f_2$ is higher than that.

### The Second Problem: Where to Draw the Line

#### Concrete

Think of flagging fever at a clinic door. Set the line low and you stop many healthy people who are merely warm. Set it high and some sick people walk through.

The **cutoff** is the score at or above which a result is called positive. The **cutoff trade-off** is this: on the same test, moving the line to reduce one kind of error tends to increase the other.

#### Representational

Take a blood test that gives a score, used on the same crowd of 100 with the disease and 9,900 without. The numbers are again invented.

| Cutoff | Cases caught | Cases missed | False alarms | Positive predictive value |
| --- | --- | --- | --- | --- |
| Low | 98 | 2 | 2,970 | $98/3{,}068 \approx 3.2\%$ |
| Middle | 90 | 10 | 990 | $90/1{,}080 \approx 8.3\%$ |
| High | 60 | 40 | 99 | $60/159 \approx 37.7\%$ |

**Figure: one cutoff across two overlapping groups (svg_diagram).** Shapes are schematic and not to scale.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 270" width="100%" role="img">  
<title>Cutoff trade-off (svg_diagram)</title>  
<path d="M240,200 C261,200 277,191 290,178 L290,200 Z" fill="`#d9822b`" fill-opacity="0.7" />  
<path d="M290,200 L290,168 C303,187 319,200 340,200 Z" fill="`#3b82c4`" fill-opacity="0.7" />  
<path d="M60,200 C130,200 140,50 200,50 C260,50 270,200 340,200" fill="none" stroke="`#3b82c4`" stroke-width="2.5" />  
<path d="M240,200 C310,200 320,100 380,100 C440,100 450,200 520,200" fill="none" stroke="`#d9822b`" stroke-width="2.5" />  
<line x1="30" y1="200" x2="550" y2="200" stroke="currentColor" stroke-width="1.5" />  
<line x1="290" y1="45" x2="290" y2="200" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<text x="290" y="35" text-anchor="middle" font-size="14" fill="currentColor">cutoff</text>  
<text x="150" y="35" text-anchor="middle" font-size="14" fill="currentColor">without disease</text>  
<text x="440" y="90" text-anchor="middle" font-size="14" fill="currentColor">with disease</text>  
<line x1="210" y1="222" x2="275" y2="194" stroke="currentColor" />  
<text x="190" y="238" text-anchor="middle" font-size="14" fill="currentColor">missed cases</text>  
<line x1="370" y1="222" x2="303" y2="192" stroke="currentColor" />  
<text x="390" y="238" text-anchor="middle" font-size="14" fill="currentColor">false alarms</text>  
<text x="30" y="262" font-size="13" fill="currentColor">← lower score: called negative</text>  
<text x="550" y="262" text-anchor="end" font-size="13" fill="currentColor">higher score: called positive →</text>  
</svg>

Slide the dashed line right and the blue false-alarm area shrinks while the orange missed area grows. Slide it left and the reverse happens.

#### A real example

PSA (prostate-specific antigen) is a protein measured in blood when checking for prostate cancer. In one large US study, cutoffs of 1.1, 2.1, 3.1, and 4.1 ng/mL yielded sensitivities of 83.4%, 52.6%, 32.2%, and 20.5%, and specificities of 38.9%, 72.5%, 86.7%, and 93.8%. [edrn.cancer.gov](https://edrn.cancer.gov/data-and-resources/publications/15998892-1845-operating-characteristics-of-prostate-specific-antigen-in-men-with-an-initial-psa-level-of-30-ngml-or-lower)

In plain counts, raising the cutoff from 1.1 to 4.1 cut false alarms from about 61 to about 6 per 100 men without cancer. It also cut cancers caught from about 83 to about 21 per 100 men with it. The authors concluded that no single cutoff exists that would simultaneously yield both high sensitivity and high specificity. These figures describe the men in that study, so do not assume they hold for every group. [urologytimes](https://urologytimes.com/view/study-no-specific-psa-cutoff-yields-high-sensitivity-specificity-0)

### First-Principles Mechanism & Misconceptions

#### Why these happen

- **Confirmation** works by filtering. A useful second test lets most real cases through and stops most false alarms. It can only stop a false alarm if it is not fooled by the same thing.
- **A cutoff** creates no information. It sorts the same scores differently. Where the two groups have overlapping scores, any line through that region leaves someone on the wrong side.

#### Misconception 1: "Repeating a test always multiplies certainty"

**Predict:** A test with a 10% false-positive share is positive twice. Is the chance of two false alarms $10\% \times 10\% = 1\%$ among healthy people?

**Refute:** Only if the errors are independent. In the fully shared version, it stays at 10%. A real case: a 2000 report described 12 women wrongly diagnosed with a cancer because of persistently positive pregnancy-hormone (hCG) results. Most of the women had been subjected to needless surgery or chemotherapy. The cause was antibodies in their blood interfering with the test, and there were wide variations in results for different hCG assays (an assay is a particular test method). [search.isc.ac](https://search.isc.ac/inventory/10/551131.htm)

**Repair:** Before multiplying, ask: *"What makes this test wrong, and would that still be there the second time?"*

#### Misconception 2: "A better cutoff can shrink both errors"

**Predict:** Can some clever choice of line reduce both missed cases and false alarms, compared with the middle cutoff?

**Refute:** Raising the line can only turn positives into negatives, so it cannot catch more cases. Lowering it can only turn negatives into positives, so it cannot remove false alarms.

**Repair:** To shrink both, you must **change the scores**, not the line. A test that separates the two groups further, or better sample handling or timing, can do that.

#### Boundary conditions

- If there is a stretch of scores where the line passes nobody, moving it there changes nothing. A badly placed line can sometimes be moved to reduce one error at no cost, but one line on the same scores still cannot reduce both.
- "Both tests must be positive" also has a price. In Version 1, missed cases rose from 10 to 19.
- Misses can be shared too. If an infection is too recent for either test to detect, testing twice on the same day can miss it twice.
- A more certain diagnosis does not by itself show that finding the disease improves anyone's health.

### Contrasting Cases

**Case A: deliberately different tests.** For HIV, the World Health Organization recommends three consecutive reactive test results before a positive diagnosis, using different products for each step ("reactive" means the test signalled). The Philippine health department released a rapid-test confirmation policy in January 2019 based on a sequential combination of three immunoassay and/or rapid tests. An immunoassay is an antibody-based test. Check for newer guidance before relying on this as current practice. [tbksp.who.int](https://tbksp.who.int/en/node/2777)[ungm](https://www.ungm.org/Public/Notice/101628)

**Case B: different does not guarantee independent.** A published report described six cases tested during 1994 to 1997 where a three-test strategy would have produced a false positive. These were older tests, but the lesson holds: independence has to be checked, not assumed from different names on the boxes. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC120143)

| Situation | What changes | Likely effect |
| --- | --- | --- |
| Same kit, same sample, cause is in the blood | Almost nothing | Error repeats |
| Same kit, fresh sample, after a handling slip | The accident is gone | Repeat can remove the error |
| Different method with different weak points | The reason for failing | False alarms can fall sharply |
| Higher cutoff, same test | Only the line | Fewer false alarms, more misses |
| **Non-example of a trade-off:** a new test that separates the groups better | The scores themselves | Both errors can fall |

Incentives matter too. Someone paid for each follow-up procedure could gain from a low cutoff, while someone paying for follow-ups could gain from a high one. Ask who chose the line and what each error costs the patient.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, why can a second positive raise the chance of disease a lot, or not at all?

> [!check]- Answer & Why  
> It raises the chance when the second test keeps most true cases but removes most false alarms. If whatever caused the false alarms also fools the second test, they survive together with the true cases. The mix barely changes, so the chance barely changes.

> [!question] 2. Discrimination  
> Which proposal could reduce both missed cases and false alarms?
>
> - (a) Lower the cutoff.
> - (b) Raise the cutoff.
> - (c) Improve sample preparation so that healthy people's scores drop while sick people's scores stay the same.

> [!check]- Answer & Why  
> **(c).** It pushes the two groups further apart. With the groups better separated, a suitably placed cutoff can make fewer errors of both kinds. Options (a) and (b) only move the line across unchanged scores, so they cannot improve both.

> [!question] 3. Novel transfer  
> A laboratory advertises "double-checked results": every positive tube is run again on the same machine. Of 200 first positives, 40 are true and 160 are false. On the rerun, all 40 true ones and 144 false ones are positive. How much did the check add, and what could it still be good for?

> [!check]- Answer & Why  
> Before: $40/200 = 20\%$. After: $40/(40+144) = 40/184 \approx 21.7\%$.
>
> It added very little, because 144 of 160 errors (90%) repeated. It did remove 16 false alarms, probably slips that did not recur. "Double-checked" is true as a description of the process but says little about how much to trust the result. A test with different weak points would be the thing to ask for.

> [!question] 4. Spiral link (ch01.it03: Deriving Predictive Value From the Crowd)  
> Take 100,000 people, of whom 100 have the disease. Use two tests with independent errors, each catching 90% and wrongly flagging 10%. Find the chance of disease after one positive and after two.

> [!check]- Answer & Why  
> **After one:** 90 true and 9,990 false, so $90/10{,}080 \approx 0.9\%$.
>
> **After two:** 81 true and 999 false, so $81/1{,}080 = 7.5\%$.
>
> Confidence rose about eightfold, yet more than 9 in 10 double positives are still false alarms. The same pair of tests gave 45% when 1 in 100 had the disease. A second test does not erase the effect of the starting crowd.

### Retention Anchors

**Primitives**

- **Confirmatory testing:** a further test to check a positive.
- **Independent versus shared errors:** whether being wrong once makes being wrong again more likely, for people with the same true status.
- **Cutoff trade-off:** one line on the same scores exchanges misses for false alarms.

**Causal edges**

- Different reasons for failing → more false alarms filtered out → a second positive means more.
- Same reason for failing → false alarms survive → a second positive means little.
- Higher cutoff → fewer or equal false alarms, more or equal misses.
- Better separation of the groups → both errors can shrink.

**Refuted**

- ~~Two positives are always far stronger than one.~~
- ~~The right cutoff can reduce both errors at once.~~
