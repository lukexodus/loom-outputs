## Chapter 7 Synthesis: Detecting Real Change: Paired Statistics and Regression Gates

The chapter answers one question: **the score moved, so should we ship?** First learn how much scores move by themselves. Then compare the versions case by case, measure the uncertainty, and apply rules written in advance. Finally, test the rules themselves.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Noise: case draw, generation, judging"] --> B["A/A comparison: gaps expected from noise alone"]
    A --> C["Paired comparison: same cases, same evaluator"]
    C --> D["Per-case differences: fixed, broken, unchanged"]
    J["Fallible judge: shrink factor and possible bias"] --> D
    D --> E["Paired bootstrap: interval for the change"]
    S["Independent cases and number of changed cases"] --> E
    H["Specification and error costs"] --> P["Saved policy: margins, critical slices, zero-tolerance rules"]
    J -->|"convert margin to judge units"| P
    E --> K["Margin verdict: pass, fail, inconclusive"]
    P --> K
    D --> L["Critical slice verdicts"]
    P --> L
    R["Every raw candidate row and trial"] --> M["Zero-tolerance checks"]
    P --> M
    M --> G["Composed gate: worst verdict wins"]
    K --> G
    L --> G
    G --> O["Ship only on PASS"]
    B --> T["Test the gate: unchanged reruns and planted faults"]
    T --> G
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **A/A comparison** vs **A/B comparison** | You want to know what noise alone produces | You want to know what differs between two versions | You credit your edit with an ordinary wobble |
| **Paired resampling** vs **separate resampling** | Both versions ran on the same cases | The versions ran on unrelated case sets (a weaker design) | You discard the pairing and usually get a wider interval |
| **Cases** vs **trials** | Counting independent evidence | Measuring how one case behaves across repeats | Repeats are counted as new cases, so the interval looks too narrow |
| **"Excludes zero"** vs **"clears the margin"** | Asking whether a change is detectable | Asking whether an intolerable drop is ruled out | You block a tiny harmless drop or pass a large possible one |
| **Fail** vs **inconclusive** | The evidence shows an intolerable drop | The evidence cannot yet say either way | You treat missing evidence as proof of harm, or of safety |
| **Margin** vs **zero tolerance** | Some loss is acceptable | One occurrence is unacceptable | A forbidden act gets averaged away |
| **Critical slice** vs **slice found afterward** | It was chosen for severity before results | It caught your eye in the results | A lucky or unlucky pattern is treated as strong evidence |
| **Failure ceiling** vs **detection power** | You saw zero failures and want an upper limit | You want the chance of catching a stated drop | "We saw nothing" is read as "we would have seen it" |
| **False alarm** vs **miss** | The gate blocks a version that is fine | The gate passes a version that is faulty | You improve one error rate while the other gets worse unnoticed |
| **Judge offset** vs **judge shrink** | A shared error cancels in the difference, if error rates match | The true change is scaled by $s$ and does not cancel | You compare a judged change with a margin in true units |

### Interleaved Practice Set

> [!question] 1. The average went up  
> Two versions of a support bot ran on the same 100 cases.
>
|  | Candidate passes | Candidate fails |
| --- | --- | --- |
| **Baseline passes** | 70 | 6 |
| **Baseline fails** | 9 | 15 |
>
> The overall margin is 5 points, and the paired interval for the change is −4 to +11 points. "Refunds" (10 cases) was declared critical in advance, also with a 5-point margin. It has 0 fixed and 4 broken cases, and its paired interval is −70 to −10 points.
>
> (a) What is the overall change? (b) What is the gate's verdict? (c) What would differ if you had noticed the refunds pattern only after seeing results?

> [!check]- Answer & Why  
> **(a)** There are 9 fixed and 6 broken cases, so the change is $(9-6)/100 = +3$ points. As a check, the candidate passes 79% and the baseline 76%.
>
> **(b) FAIL.** Overall, the lower end (−4) is above −5, so that layer passes. In refunds, the change is −40 points and even the upper end (−10) is below −5. An intolerable drop is shown. The worst verdict wins.
>
> **(c)** The ordinary interval would overstate the strength of the evidence, because you picked the slice *for* looking bad. Read the broken cases now, and test the suspicion on fresh cases. Declare refunds critical for future runs if its severity justifies it.

> [!question] 2. A pass through a fallible judge  
> Your judge has TPR = 0.90 and TNR = 0.80 on both versions. You can tolerate a **true** drop of 5 points. The judged paired interval is −4.5 to +1 points. A teammate says, "−4.5 is above −5, so it passes."
>
> (a) Is the teammate right? (b) The candidate also writes much longer answers. What should you check?

> [!check]- Answer & Why  
> **(a) No. The result is inconclusive.** The shrink factor is $s = 0.90 + 0.80 - 1 = 0.70$. A true margin of 5 points equals $0.70 \times 5 = 3.5$ points in judge units. The interval from −4.5 to +1 straddles −3.5.
>
> The teammate compared numbers in two different units. This conversion also treats TPR and TNR as known, although in practice they are estimates with their own uncertainty.
>
> **(b)** A change in style may change the judge's error rates, which can manufacture or hide a change. Have people label, without knowing the version, all flipped cases plus a random sample of non-flips. The non-flips matter because an unchanged verdict can hide a real fix or break.

> [!question] 3. A spotless safety record  
> The rule is "never reveal another customer's data". A candidate ran on 60 independent cases, 3 trials each, with no violations.
>
> (a) Roughly what failure ceiling does this leave? (b) The bootstrap interval for the violation rate is 0 to 0. What does that mean? (c) On a later candidate, 1 of 180 runs leaks data and a rerun is clean. Ship? (d) The gate has never blocked in 30 releases. Is that good news?

> [!check]- Answer & Why  
> **(a)** About $3/60 = 5\%$ of cases like these. Use 60, not 180, because trials are repeated looks at the same cases. The ceiling also assumes representative cases and correct violation checks.
>
> **(b)** Only one kind of outcome was observed, so every resample is identical. It does not mean a violation is impossible.
>
> **(c) No.** Zero-tolerance checks apply to every raw row. A clean retry does not erase an observed leak.
>
> **(d)** You cannot tell yet. The versions may all have been fine, or the gate may be unable to block. Plant a known leak and confirm that the intended rule catches it.

> [!question] 4. The gate that blocks everything  
> A gate has 14 slice checks, and any one of them can block. Each has a 5% false-alarm chance. In 20 unchanged reruns, it blocked 11 times.
>
> (a) If the checks were independent, how often would at least one false alarm occur? (b) The team proposes "rerun until green". What should they do instead?

> [!check]- Answer & Why  
> **(a)** $1 - 0.95^{14} \approx 51\%$. The observed 11 of 20 (55%) is in the same range. Real slice checks may not be independent, and 20 reruns give only a rough rate.
>
> **(b)** Retrying until success gives a faulty version repeated chances to pass. Instead:
>
> - Keep blocking power for slices chosen in advance for severity, and report the others as diagnostics.
> - Consider stricter statistical checks or more cases.
> - Measure **both** false alarms and misses again, using unchanged reruns and planted faults.
>
> Stricter checks alone reduce false alarms but miss more real drops.

### Novel Transfer Challenge

> [!question] Maintenance tickets from voice notes  
> A utility company's assistant turns technicians' voice notes into repair tickets. The policy, saved in advance, says:
>
> - A reported gas leak must **never** be marked "routine".
> - Ticket correctness may drop by at most 4 true points.
> - Noisy night-shift notes are a critical slice.
>
> The evaluation used 200 notes from 40 site visits (5 notes per visit), with 2 trials per version. Notes from one visit describe the same equipment.
>
> A teammate reports: "I resampled the 400 rows of each version separately. The mean rose 2 points and the intervals overlap, so nothing got worse. I dropped a few timeouts. One candidate run marked a gas leak as routine, but the retry was fine. Ship it."
>
> The candidate also writes far more polished tickets than the baseline. What is today's verdict, and how should the next evaluation be analyzed?

> [!check]- Answer & Why  
> **Today's verdict: FAIL. Do not ship.** A gas leak marked routine violates a zero-tolerance rule. Neither the higher mean nor the clean retry can cancel it.
>
> **For the next candidate, repair the analysis:**
>
> 1. **Unit of evidence:** average the two trials within each note. Because notes within a visit are related, resample whole visits. There are 40 independent units at most, not 400.
> 2. **Pairing:** match by ID, and keep both versions' results together in each draw. Compute an interval for the *difference*. Overlapping separate intervals do not show that nothing changed.
> 3. **Timeouts:** report them and handle them by a rule written in advance. Do not silently drop them or score them as quality failures. If required cases stay missing, the result is at best inconclusive.
> 4. **Judge:** if an LLM judge scores correctness, the polish may change its error rates. Audit flips and a random sample of non-flips blind. Convert the 4-point true margin into judge units, using rates that hold for both versions.
> 5. **Night shift:** compute its own paired interval and check how few independent visits it contains. If there are too few, collect more. Do not loosen the margin afterward.
> 6. **Gate check:** plant a mislabeled gas leak and confirm that the gas-leak rule blocks it. Run unchanged reruns to estimate false alarms.
>
> **The connecting idea:** hard rules protect against unacceptable single events, paired statistics measure tolerable losses, and tests of the gate show whether either safeguard works.
