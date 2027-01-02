## Converging Evidence: Timing Tools and Temporary Disruption

### Advance Organizer

You can now spot several limits of **fMRI** (functional magnetic resonance imaging, the "brain lights up" scanner). Three refreshers set up this unit:

- **Slow and blurry:** fMRI tracks a blood-flow response that arrives seconds late, measured in small blocks of tissue called voxels.
- **Reverse inference:** an active region alone cannot tell you which mental state a person is in, because many states can activate it.
- **Necessary is not "located here":** if damage destroys an ability, the region was needed for it, but the ability need not live entirely there.

**The problem this unit solves:** a headline often claims something that fMRI cannot test well, such as *when* something happens or whether a region is *needed*. You will learn two more tools and a way to combine evidence from several.

> [!question] Entry Prediction  
> Brain scans show that when people blind from early life read Braille (raised dots read by touch), cortex at the back of the head becomes active. That cortex normally handles vision.
>
> Which new study would best test whether they **need** that area to read Braille?
>
> - **A.** Repeat the scan with a sharper scanner
> - **B.** Record fast electrical changes from the scalp while they read
> - **C.** Briefly disrupt that area while they read, and count errors
>
> Pick one and say why before opening the answer.

> [!check]- Answer & Why  
> **C.** "Need" is a claim about cause, so the best test changes the area and watches what happens to the behavior. A sharper scan (A) gives a better picture of *where* activity occurs. Scalp recordings (B) tell you more about *when*. Neither one takes the area's contribution away.

---

### Intuition to Formalism

#### Concrete 1: Is the activity doing any work?

The Braille case is real, and researchers attacked it from different directions.

1. **Imaging** found activity at the back of the head during Braille reading. This shows the area is *involved*. The activity could still be a side effect.
2. **Temporary disruption** came next. Researchers used **TMS (transcranial magnetic stimulation)**: a coil held against the head gives brief magnetic pulses ("transcranial" means "through the skull"). The pulses induce small electric currents in the cortex underneath and disturb its normal activity for a moment.
   - In early-blind readers, TMS over the back of the head caused reading errors and distorted what they felt.
   - In sighted people feeling raised letters, the same kind of stimulation did not hurt performance.
3. **A natural experiment** agreed. A woman blind from early life had strokes damaging this cortex on both sides, and she lost her ability to read Braille although she could still feel the dots.

Each source has a weakness. The scan cannot show need. TMS is brief and its effects can spread. The stroke is a single case with damage the researchers did not choose. Their weaknesses *differ*, yet they point the same way. That is **converging evidence**.

#### Concrete 2: When does it happen?

Suppose the claim is: *"Your brain treats faces differently from objects within a fifth of a second."*

fMRI is too slow to test this. **EEG (electroencephalography)** can. Small sensors on the scalp record tiny voltage changes, thousandths of a second by thousandths of a second. (A thousandth of a second is a *millisecond*.)

Show many face pictures and many object pictures, then average the repeated trials to reduce noise. The two averaged traces differ clearly at about 170 milliseconds, less than a fifth of a second.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" role="img" aria-label="Timeline comparing an EEG difference at 0.17 seconds with a blood response peaking near 5 seconds" width="100%">  
<title>Timing of EEG versus the fMRI blood response (svg_diagram)</title>  
<line x1="60" y1="170" x2="610" y2="170" stroke="currentColor" stroke-width="1.5" />  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="60" y1="170" x2="60" y2="176" /><line x1="195" y1="170" x2="195" y2="176" /><line x1="330" y1="170" x2="330" y2="176" /><line x1="465" y1="170" x2="465" y2="176" /><line x1="600" y1="170" x2="600" y2="176" />  
</g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="60" y="192" text-anchor="middle">0</text><text x="195" y="192" text-anchor="middle">2</text><text x="330" y="192" text-anchor="middle">4</text><text x="465" y="192" text-anchor="middle">6</text><text x="600" y="192" text-anchor="middle">8</text>  
<text x="330" y="212" text-anchor="middle">Seconds after the picture appears</text>  
<text x="80" y="30">EEG: face and object traces differ (about 0.17 s)</text>  
<text x="398" y="70" text-anchor="middle">fMRI blood response peaks (about 5 s)</text>  
</g>  
<line x1="71.5" y1="38" x2="71.5" y2="170" stroke="`#d9480f`" stroke-width="3" />  
<path d="M60,160 C120,160 150,165 190,150 C270,120 330,85 398,85 C470,85 500,165 600,165" fill="none" stroke="`#1c7ed6`" stroke-width="3" />  
</svg>

*Schematic (svg_diagram): the orange line marks the fast electrical difference; the blue curve sketches the slow blood response.*

EEG's weakness is **location**. It tells you *when* much better than *where*.

#### Representation: four windows on one brain

| Method | What it picks up or changes | Best at | Main blind spot |
| --- | --- | --- | --- |
| fMRI | Blood-flow signal linked to neural activity | *Where* activity changes, including deep areas | Slow; does not directly measure spikes; activity alone does not show need |
| EEG | Voltage at the scalp from many neurons' summed activity | *When*, in milliseconds | Coarse location; deep sources are hard to pick out |
| TMS | Briefly disturbs cortex under a coil | *Is it needed* for this task, at this moment? | Mainly reaches outer cortex; effects can spread |
| Lesion (injury) study | Lasting damage | *Is it needed?*, including deep areas | Damage is not chosen or tidy; the brain can reorganize |

#### Abstract rule: test the weakest link

1. **Split** the claim into its links: *where*, *when*, *needed*, and *does it work in real life*.
2. **Find** the link with the least support.
3. **Pick** a method that can actually test that link.
4. **Compare.** If independent methods agree, raise confidence in what they share. If they clash, lower confidence and find out why.

```mermaid
flowchart TD
    C["Brain claim"] --> Q{"Which link is weakest?"}
    Q -->|"Where?"| F["fMRI: map activity changes"]
    Q -->|"When?"| E["EEG: track voltage over time"]
    Q -->|"Needed?"| T["TMS or lesions: disrupt and observe"]
    Q -->|"Does it work?"| B["Behavior trial: random assignment and control"]
    F --> J{"Do independent results agree?"}
    E --> J
    T --> J
    B --> J
    J -->|"Yes"| U["Raise confidence in the shared conclusion"]
    J -->|"No"| D["Lower confidence and investigate the clash"]
```

---

### First-Principles Mechanism & Misconceptions

#### Why EEG is fast but blurry

When many neighboring cortex neurons that are lined up the same way receive input together, their small electric currents add up. The resulting voltage reaches the scalp almost instantly, which gives EEG its fine timing. It mostly reflects this summed input, not individual spikes.

On the way out, the signal spreads through the tissue and skull. Different arrangements of sources inside the head can produce very similar patterns on the scalp. Adding more sensors helps, but does not fully remove this puzzle.

#### Why TMS can test cause

With a scan, you observe activity that the task produced. With TMS, the **experimenter chooses** when and where to interfere, and can randomly order real and comparison trials. This is the fair test you met earlier: change one thing and see what differs.

The comparison matters because TMS makes a click and can twitch scalp muscles, either of which could distract someone. Researchers therefore compare with **sham** stimulation (a fake version that mimics the experience) or with stimulation at another spot.

#### Boundary conditions

- **A TMS effect** supports "this area, or its connected partners, helps and is needed under these conditions." It does not show that the area is sufficient or does the job alone.
- **No TMS effect** does not prove the area is unneeded. The pulse may have missed or been too weak, or another route may have covered for it (redundancy).
- **TMS settings** can also raise activity, so "TMS" does not always mean "switch off."
- **Safety:** TMS carries a small risk of seizure, so trained people screen participants. It is not a home gadget.

#### Misconception 1: "One striking scan proves the region causes the behavior"

> [!question] Predict  
> A colorful scan shows an area strongly active whenever people solve puzzles. If you briefly disrupted that area, would puzzle solving have to get worse?

> [!check]- Answer & Why  
> **No.**
>
> - **Refute:** the scan shows that activity and puzzle solving occur together. The area might be reacting to effort, or to something else that comes with the task.
> - **Repair:** a scan supports *involved*. To support *needed*, look for evidence from disrupting or losing the area. How vivid the colors are adds nothing to the causal claim.

#### Misconception 2: "All brain tools see the same thing at different prices"

> [!question] Predict  
> fMRI shows an area active during a task. TMS over that area leaves performance unchanged. Must one of the studies be broken?

> [!check]- Answer & Why  
> **No.**
>
> - **Refute:** the two methods ask different questions. fMRI asks whether a blood signal changed. TMS asks whether disturbing the area changes behavior.
> - **Repair:** both results can be accurate. The activity may not be needed, another route may compensate, or the TMS may have been too weak or off target. Your confidence in "this area is needed" should go down until someone sorts this out.

---

### Contrasting Cases

#### Worked example (invented headline)

**Claim:** *"Your math spot solves sums in a fifth of a second."* The only evidence is an fMRI contrast: an area was more active during sums than during rest.

| Step | Reasoning | Why this step |
| --- | --- | --- |
| 1. Split | *Where:* this spot. *When:* a fifth of a second. *Needed:* "solves" suggests it does the work. | Each part needs its own evidence. |
| 2. Check the scan | It supports some link between the area and the task. Resting is a weak control, since sums also involve reading and effort. | A contrast is only as good as its control. |
| 3. Test *when* | Use EEG to compare sums with an equally hard non-math task. | The blood response is too slow for this claim. |
| 4. Test *needed* | Use TMS during sums and the comparison task, with sham trials. | This separates a math effect from general distraction. |
| 5. Update | Suppose TMS slows only the sums, but the EEG difference first appears at 0.4 seconds. | Confidence in "helps with sums" goes up. Confidence in "a fifth of a second" goes down sharply. |

Even the good TMS result does not show that this one spot solves sums by itself.

#### Faded example (invented data)

> [!question] Your turn  
> **Claim:** *"A patch near the top of your head keeps you from getting distracted."* The evidence is an fMRI scan showing more activity there when people ignore pop-up messages.
>
> - **Step 1 (done):** the weakest link is *needed*. The scan shows activity only.
> - **Step 2 (yours):** which method and which comparison would you use?
> - **Step 3 (yours):** the results are 18 errors per 100 trials with TMS on the patch, 9 with TMS on another spot, and 8 with sham. What do you conclude, and what can you not conclude?

> [!check]- Answer & Why  
> **Step 2:** TMS during the distraction task, compared with sham and with another spot. This changes the patch's activity while controlling for the click and the scalp sensation.
>
> **Step 3:** errors roughly doubled only when the patch was targeted (18 versus 8 or 9). If trials were randomly ordered and the gap holds up on repetition, confidence that the patch or its network helps people resist distraction should rise. You cannot conclude that it does this alone, that it is sufficient, or that boosting it would improve focus.

#### Different claims, different tools

| Claim to test | Good choice | Reason |
| --- | --- | --- |
| "The brain responds differently to your own name within half a second" | EEG | The weak link is timing. |
| "Cortex at the back of the head is needed about a tenth of a second after a letter flashes" | Timed single TMS pulses | It tests need and timing together. Classic experiments found that pulses around then impaired letter identification. |
| "The hippocampus is needed to form new event memories" | Lesion evidence, supported by fMRI | It lies deep, where standard TMS cannot directly target it and EEG struggles to isolate it. |
| **Non-example:** "Three fMRI studies with the same design all found activity, so the area is proven necessary" | Not converging evidence for *need* | Repeats make the activity finding more trustworthy, but all three share the same blind spot. |

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why is EEG good at *when* but weak at *where*? Why can TMS support a causal claim that a scan cannot?

> [!check]- Answer & Why  
> Voltage from neurons' summed activity reaches the scalp almost instantly, so timing is fine. It spreads on the way, and different sources can give similar scalp patterns, so location is coarse. TMS lets the experimenter *change* activity and compare behavior against a control, while a scan only observes activity that goes along with the task.

> [!question] 2. Discrimination  
> Choose a method for each claim:
>
> - **(a)** "This outer-cortex area is needed for recognizing spoken words."
> - **(b)** "The brain registers a wrong note within a third of a second."
> - **(c)** "This deep structure becomes more active when people expect a prize."

> [!check]- Answer & Why
>
> - **(a)** TMS with a control, plus lesion evidence if available, because the claim is about need.
> - **(b)** EEG, because the claim is about fast timing.
> - **(c)** fMRI, because it can map activity changes in deep tissue. The result would not show that the structure is needed, or that activity there proves a person is expecting a prize.

> [!question] 3. Novel transfer  
> An ad says: *"Our scalp-sensor headband reads the dopamine pleasure surge in your memory center, proving our app makes you learn better."* Name the weak links and the study you would want most.

> [!check]- Answer & Why
>
> - **Wrong signal:** scalp sensors like EEG record voltage, not chemicals such as dopamine.
> - **Wrong shortcut:** dopamine is not a simple pleasure meter. It is a neurotransmitter with several roles, including in learning and motivation.
> - **Weak location:** scalp sensors struggle to isolate deep memory structures, and memory depends on connected areas, not a lone "center."
> - **Untested promise:** "learn better" is a claim about behavior.
>
> The most useful study randomly assigns people to the app or to an equally time-consuming comparison activity, then tests what they remember later. Sometimes the best test of a brain-flavored claim needs no brain tool.

> [!question] 4. Spiral link: fair tests and "located here"  
> A study applies TMS to one spot, sees people speak more slowly, and announces: *"Speech is located here."* There was no comparison condition. Find two problems.

> [!check]- Answer & Why
>
> 1. **Not a fair test:** the click, scalp twitch, discomfort or simple tiredness could have slowed speech. Sham or another-spot trials are needed, in random order.
> 2. **Needed is not "located here":** even with controls, the result would show only that the spot or its connected areas contribute to normal speaking speed. Speech depends on many interacting parts.

---

### Retention Anchors

**Primitives**

- **EEG:** scalp voltages; fine timing, coarse location.
- **TMS:** brief magnetic pulses that temporarily change cortex activity; a controlled test of need.
- **Converging evidence:** independent methods with *different* weaknesses supporting the same conclusion.

**Causal edges**

- Summed neural currents → near-instant scalp voltage → fine timing
- Signal spreading through the head → uncertain source → coarse location
- Controlled TMS → behavior changes compared with sham → evidence of need
- Independent agreement → more confidence in the shared part
- Clash → less confidence → check what each method really measured

**Refuted misconceptions**

- ✗ "One vivid scan proves cause." ✓ A scan shows activity that goes with a task.
- ✗ "All brain tools see the same thing." ✓ They measure or change different things and answer different questions.
- ✗ "fMRI reads neurons firing." ✓ It reads a slower blood signal.
- ✗ "A disruption finds the one module for a job." ✓ Effects can spread, and abilities depend on connected parts.

**One-line habit:** ask *"Which link is weakest, and which method could break it?"*
