## Chapter 2 Synthesis: Headline Autopsy: What fMRI Can and Cannot Tell You

An fMRI headline sits at the end of a long chain, and each link limits what it can honestly say.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Design: task and control"] --> B["Neural work: input, local processing, output"]
    B --> C["Blood-flow response: delayed and slow"]
    C --> D["BOLD signal in voxels: pooled and blurry"]
    D --> E["Average, then subtract task minus control"]
    E --> F["Test thousands of voxels: correct for false alarms"]
    F --> G["Activation map: differences that pass a cutoff"]
    G --> H["Interpretation"]
    H --> I["Headline"]
    H -.->|"risk: reverse inference"| J["Claim about a feeling or thought"]
    K["Small group or circular voxel picking"] -.->|"unstable or inflated results"| G
    L["EEG: finer timing"] --> M["Converging evidence"]
    N["TMS: test of need"] --> M
    G --> M
    M --> H
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask... | Use the second to ask... | Failure if you mix them up |
| --- | --- | --- | --- |
| **BOLD** vs **neural firing** | Did blood oxygen balance change? | Did neurons send spikes? | Calling a blood signal "neurons firing" |
| **Temporal** vs **spatial resolution** | How close in *time* can two events be told apart? | How close in *space*? | Thinking a sharp-looking picture shows split-second order |
| **Forward** vs **reverse inference** | Given this task, what activity appears? | Given this activity, what was the mental state? | Reading "love activates R" as "R means love" |
| **Multiple-testing correction** vs **independent data** | Could trying many voxels have produced false alarms? | Was the effect measured on data not used to pick the voxels? | Fixing one problem and assuming both are fixed |
| **Group difference** vs **individual detection** | Do the averages differ? | Can one new person be classified accurately? | Saying a scan can "read you" |
| **fMRI** vs **EEG** | Roughly *where* does the signal differ? | *When* does the electrical activity change? | Asking either tool for precision it lacks |
| **fMRI** vs **TMS** | What activity goes with the task? | Does disrupting this area change behavior? | Treating activity as proof of need |

### Interleaved Practice Set

> [!question] 1. The vanishing hotspot  
> A study finds higher signal in area R during social media scrolling than during rest. A second study compares scrolling with reading news and finds no difference in R. A headline based on the first study says, "Social media sends R's neurons into overdrive." What went wrong?

> [!check]- Answer & Why
>
> - **The control matters.** Rest differs from scrolling in many ways, including reading, looking, and moving a thumb. The second result gives no evidence that R's response is special to social media.
> - **No detected difference is not proof of no difference.** The second study may have missed a small effect.
> - **"Neurons in overdrive" was not measured.** BOLD is a blood-based proxy. It can reflect input and local processing, including braking activity.
>
> **Better:** "Signal in R was higher during scrolling than during rest."

> [!question] 2. The impressive number  
> Researchers test 40,000 voxels with a false-alarm chance of 0.001 each and no correction. They find 35 colored voxels, pick the best ones, and report a correlation of 0.85 with "phone craving" in the same 16 people. How much should you trust this?

> [!check]- Answer & Why  
> Very little, for now.
>
> - **Many tries:** if there were no real effects, you would expect about 40,000 × 0.001 = **40** false alarms. Finding 35 does not stand out from that.
> - **Who picked the winners:** the same data chose the voxels and measured the link, which tends to inflate it.
> - **How many people:** 16 is a small group, so correlations can swing widely.
>
> This does not show the link is false. The study has not established it. A corrected analysis and a test in new, larger samples would help.

> [!question] 3. The love detector  
> Imagine 100 scans. People feel love in 20 of them. The insula is active in 16 of those 20, and also in 40 of the other 80. The insula lights up in a new scan from the same setting. What is the chance the person felt love?

> [!check]- Answer & Why
>
> - Active cases: 16 + 40 = **56**
> - Active cases with love: **16**
> - 16 ÷ 56 ≈ **29%**
>
> Belief rises from 20% to about 29%. The activity is a weak clue, and "no love" is still more likely (about 71%). The insula responds in many situations, so it is not selective enough here. These numbers are invented for practice.

> [!question] 4. Who went first?  
> In an fMRI study, the BOLD signal rises slightly earlier in area A than in area B. The headline says, "A tells B what to do." What two problems do you see, and what further studies would help?

> [!check]- Answer & Why
>
> - **Timing:** blood responses are slow, and their lag can differ between areas. BOLD order may not match neural order.
> - **Cause:** even a true "A before B" order would not show that A drives B. A third area could influence both.
>
> **Further evidence:** EEG or a related fast method could help with timing, although locating the source from the scalp is hard. TMS to A, compared with sham, could test whether disrupting A changes B's activity or the behavior. This works only if TMS can suitably reach A, and effects may spread through connected areas.

### Novel Transfer Challenge

> [!question] The leadership scanner  
> A company sells brain scans to find "natural leaders." It scanned 18 managers and 18 non-managers while they viewed faces versus a blank screen. It picked the voxels that best separated the two groups, then reported that in those same 36 people the scan flagged 90% of managers and wrongly flagged 20% of non-managers.
>
> A client expects that 10% of 1,000 applicants have leadership potential. The ad says, "Our scan reveals the leadership center, so you can hire with confidence."
>
> 1. Even if the 90% and 20% figures held up, what share of flagged applicants would have potential?
> 2. Name at least three other reasons the ad overreaches.
> 3. What would be a stronger test?

> [!check]- Answer & Why  
> **1. The base-rate count**
>
> - 100 applicants have potential, and 90% are flagged: **90**
> - 900 do not, and 20% are flagged: **180**
> - 90 ÷ 270 ≈ **33%**
>
> About two of every three flagged applicants would *not* have the potential. This also assumes that "being a manager" matches "having leadership potential," which has not been shown.
>
> **2. Other problems**
>
> - **Circular testing:** the voxels were picked and scored on the same people, so 90% and 20% are likely too optimistic.
> - **Small groups:** the results may change a lot in new people.
> - **Weak design for the claim:** faces versus blank screen changes many things and does not isolate leadership.
> - **Cause is unknown:** managing could change brain responses, or another difference such as age could explain the gap.
> - **"Leadership center":** a group difference does not show that an area is necessary or sufficient for leading.
>
> **3. A stronger test**  
> Fix the voxels and scoring rule in advance. Then apply them to a large, new group of applicants, and follow up on leadership performance judged by people who do not know the scan results. Check whether the scan adds anything beyond cheaper methods, such as work samples. Note that hiring only flagged people would hide how the others would have performed.
>
> **Honest rewrite:** "In a small study, brain responses to faces differed between managers and non-managers. Whether this can predict leadership in new people is untested."

**Final check for any brain headline:** *What was compared, what was measured, who was tested, and how far does the claim jump beyond that?*
