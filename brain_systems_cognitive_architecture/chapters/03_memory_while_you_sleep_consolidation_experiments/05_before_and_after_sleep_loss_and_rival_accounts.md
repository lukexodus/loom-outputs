## Before and After: Sleep Loss and Rival Accounts

### Advance Organizer

You have seen evidence that sleep after learning can help keep a memory, and that the hippocampus (a fast "notebook") works with the cortex (a slow "library").

This unit solves two problems that headlines often blur:

1. **Timing.** Was sleep lost *before* learning or *after* it? These test different things.
2. **Explanation.** When sleep helps, are connections being boosted, trimmed, or both?

> [!question] Entry Prediction  
> Ana stays up all night, **then** studies a set of pictures. Ben sleeps normally, then studies the same set. Both get two normal nights before a surprise test.
>
> 1. Will Ana's catch-up sleep close the gap?
> 2. Suppose Ana had studied first and stayed up *afterward*. On average, would you expect more damage or less?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **On average, no.** In an experiment like this, the sleep-deprived group still remembered less after recovery sleep. Later sleep cannot easily add what was poorly taken in.
> 2. **Less, on average.** Pooled studies find that a missed night after learning hurts too, but less than a missed night before. "On average" matters: this does not predict every person or every kind of memory.

### Intuition to Formalism

#### Concrete: two ways to lose a lecture

Think of writing in a notebook. A bad night **before** class may mean your pen barely marks the page. A bad night **after** class means the notes were written, but may not be properly reviewed and filed.

**Encoding** means taking something in and forming a new memory in the first place. **Impaired encoding after sleep loss** means that a sleep-deprived brain forms that first memory less well. **Consolidation**, which you already know, is what happens to the memory afterward.

#### Representation: where the sleep loss falls

```mermaid
flowchart LR
    A["Sleep BEFORE study"] -->|"affects readiness to take in"| B["Study: memory is formed"]
    B --> C["Sleep AFTER study"]
    C -->|"affects what is kept"| D["Later test"]
```

| Sleep is lost... | Question being tested | Alternative explanation to watch | Helpful design step |
| --- | --- | --- | --- |
| Before study | Can a new memory be formed well? | The person is still tired at the test | Allow recovery sleep before testing |
| After study | Is an existing memory kept well? | The person is tired at the test, or met more distracting material while awake | Allow recovery sleep; control what happens while awake |

#### Abstract rule

> **First place the sleep change on the timeline. Before learning supports claims about encoding. After learning supports claims about consolidation.**

### First-Principles Mechanism & Misconceptions

#### Before learning: a real experiment

In one study, one group stayed awake about 36 hours before studying pictures, while another slept normally. The test came two days later, after both groups had two nights of normal sleep. The deprived group's recognition score showed a 19% deficit. Brain scans also showed weaker hippocampal activity while the memories were being formed. [bps +2](https://www.bps.org.uk/research-digest/students-its-time-ditch-pre-exam-all-nighter)

Read this carefully:

- The scan used fMRI, which tracks a blood-flow signal. It does not directly count neurons firing.
- The result shows the hippocampus is *involved* in the difference. It does not make it a stand-alone memory module.
- `[Inference]` Lapses of attention could also contribute. Recovery sleep removes much of the tiredness at *test*, not at *study*.
- The study was small, with 28 young adults. [CBS News](https://www.cbsnews.com/news/sleep-deprivation-may-impair-memory-12-02-2007/)

Wider evidence helps. A **meta-analysis** pools many studies. One used a standard score for the size of a gap, where 0 means no gap. Missing a night before learning scored about 0.62. Missing a night after learning scored about 0.28. The two numbers come from different sets of studies, so treat the comparison as a broad pattern. [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8893218/)[nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC8893218/)

#### After learning: the synaptic downscaling account

A **synapse** is a connection between neurons, and its strength can change. If learning while awake mostly strengthens synapses, and nothing ever turns them down, they would grow costly to run and approach their limits.

The **synaptic downscaling account** proposes that sleep weakens the majority of synapses in a selective way. This would restore room to learn and make important traces stand out. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC6612535)

Some animal evidence fits:

- In mouse cortex, the contact area of synapses was about 18% smaller after sleep than after wake. Some large synapses were spared. Size is a stand-in for strength, not strength itself. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/28154076/)
- In another mouse study, blocking sharp-wave ripples during sleep-like states prevented the usual net weakening and impaired new learning. [biomed.reviewer.ly](https://biomed.reviewer.ly/app/publication/87a0a5a0-a958-4475-86f7-bb4a71427500)

So ripples, which you met as carriers of replay, may also take part in trimming.

#### Worked example: standing out without growing

This is a toy model with made-up numbers. A and B store today's lesson. C, D and E store trivia. Assume a connection below 18 has no noticeable effect.

| Rule overnight | A | B | C | D | E | Total |
| --- | --- | --- | --- | --- | --- | --- |
| Before sleep | 100 | 80 | 30 | 20 | 10 | 240 |
| Boost A and B by 20% | 120 | 96 | 30 | 20 | 10 | 276 |
| Cut everything by 20% | 80 | 64 | 24 | 16 | 8 | 192 |
| Spare A and B; cut others by 20% | 100 | 80 | 24 | 16 | 8 | 228 |

1. **Boosting** makes the lesson stronger, but the total load rises.
2. **Cutting everything equally** lowers the load. A is still $100/30 = 80/24$, about 3.3 times C. The ratio has not improved, although D and E now fall below the floor.
3. **Selective cutting** lowers the load, and A rises from 3.3 to about 4.2 times C ($100/24$). The lesson stands out more, **although A did not grow**.

> [!question] Faded Example: finish the calculation  
> P stores a memory and has strength 90. Q has 40 and R has 20. Sleep spares P and cuts Q and R by 25%. Find the new total and the P-to-Q ratio. Did the memory have to get stronger to stand out?

> [!check]- Answer & Why  
> Q becomes $40 \times 0.75 = 30$, and R becomes $20 \times 0.75 = 15$. The total falls from 150 to $90 + 30 + 15 = 135$. P-to-Q rises from $90/40 = 2.25$ to $90/30 = 3$.
>
> **No.** P stayed at 90. It stands out because a competitor shrank.

#### Misconception 1: "Sleep helps memory only by making connections stronger"

> [!question] Predict  
> Someone recalls a word list better after sleeping. Must the relevant synapses have grown stronger?

> [!check]- Answer & Why  
> **Refute:** No. Better recall is a behavior result. It does not show which way any synapse changed. The toy model shows that trimming competitors can also help a trace stand out.
>
> **Repair:** Sleep may protect or boost some connections while weakening many others. The downscaling evidence does not rule out selective strengthening.

#### Misconception 2: "Catch-up sleep fully restores whatever a sleepless night cost"

> [!question] Predict  
> After short or missed sleep, does sleeping in return *every* ability to normal?

> [!check]- Answer & Why  
> **Refute:** Not reliably. In the picture study above, the memory gap remained after two recovery nights. In a study of a week of shortened sleep, three nights with 8 hours in bed did not bring attention-speed performance fully back in the most restricted group.  
> [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/12603781/)  
> **Boundary:** Recovery sleep does help. Another study reported that one 8-hour night restored the alertness and performance measures it tested.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3369235)  
> **Repair:** Ask *what* recovered, after *how much* sleep loss, and *when* the loss happened. "Fully restores whatever was lost" is too broad.

### Contrasting Cases

#### Two experiments and one look-alike

|  | Case A | Case B | Non-example |
| --- | --- | --- | --- |
| **Finding** | Randomly assigned students miss sleep, study, recover, then test | Students study, are randomly assigned to sleep or stay awake, recover, then test | Students who report more sleep get better grades |
| **Timing** | Before learning | After learning | Unclear |
| **Supports** | A claim about encoding | A claim about consolidation | An association only |
| **Does not show** | Which synapses changed | Whether boosting or trimming caused the benefit | That sleep caused the grades |

#### Weighing rival explanations

**Weighing rival explanations** means asking what each account predicts, then finding a result on which they differ. Do not just pick the most exciting story.

| Account | What it readily explains | Useful test or limit |
| --- | --- | --- |
| Shielding from interference | Less new material arrives, so less disrupts the memory | Compare sleep with quiet wakefulness |
| Active consolidation | Replay helps particular memories | Cue some memories during sleep and not others |
| Synaptic downscaling | Broad trimming restores room and reduces clutter | Measure synapses and later new learning |

These accounts can operate together.

```mermaid
flowchart TD
    S["Sleep"] --> I["Less new input"]
    S --> R["Replay of recent memories"]
    S --> T["Broad synaptic trimming"]
    I --> K["Old trace less disrupted"]
    R -->|"proposed: protect or boost selected links"| M["Memory easier to recover"]
    T -->|"proposed: reduce competing strength"| M
    T -->|"proposed: restore room"| N["Readier for new learning"]
    K --> M
```

#### Worked audit

**Claim:** "Words cued during sleep were remembered better, so sleep strengthens synapses."

| Step | Reasoning | Why this step matters |
| --- | --- | --- |
| 1. Place timing | Cues came after learning | This concerns consolidation |
| 2. Check what was measured | Recall of words | No synapse was measured |
| 3. Test the accounts | An advantage for cued words points to selective processing | General shielding alone would not explain why cued words differ |
| 4. Keep rivals alive | Cued links could be boosted, or spared while others are trimmed | Both could produce the same recall result |

**Judgment:** With suitable controls, the study supports *selective memory processing during sleep*. It does not establish that synapses grew stronger.

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> How could broad weakening of synapses help a memory? What extra condition makes it stand out more?

> [!check]- Answer & Why  
> It can reduce load, restore room, and remove some weak effects. To raise the memory's strength *relative to competitors*, the trimming can spare it or cut it proportionally less. Cutting every connection by the same percentage leaves their ratios unchanged.

> [!question] 2. Discrimination  
> Kai learns new vocabulary at 7 p.m., stays awake all night, sleeps normally the next two nights, then takes a test. Is this mainly a test of encoding or consolidation? Why include the recovery nights?

> [!check]- Answer & Why  
> **Consolidation**, because the sleep loss followed learning. Recovery nights reduce tiredness as an explanation for a poor test score. To judge cause, you still need a comparison group that learned the same way and slept that first night, ideally with random assignment.

> [!question] 3. Novel transfer  
> Headline: "Scans prove an all-nighter fills your memory center, so nothing new can get in." The study found a weaker fMRI signal in the hippocampus during study, and poorer later recall. What is supported, and what goes too far?

> [!check]- Answer & Why  
> **Supported:** Sleep loss before study can be linked to weaker encoding and a changed hippocampal blood-flow signal. A causal claim needs a controlled sleep manipulation.
>
> **Too far:** "Full" implies a storage capacity that was not measured. "Nothing new" is contradicted if participants remembered anything new. fMRI did not directly measure firing or synaptic strength, and one region's signal does not mean it works alone.

> [!question] 4. Spiral link: connections and shielding  
> A friend says, "Downscaling is just an inhibitory input, and it is the same as shielding a memory." Correct both parts.

> [!check]- Answer & Why  
> **Inhibitory input** is a signal that makes a neuron less likely to fire. **Downscaling** is a proposed change in connection strength. They are not the same thing.
>
> **Shielding** means less incoming material disrupts a memory. It does not require broad synaptic trimming. Both could happen during sleep.

### Retention Anchors

**Primitives**

- **Encoding:** forming the new memory.
- **Consolidation:** what happens to it afterward.
- **Downscaling:** a proposed broad but selective weakening of synapses during sleep.

**Causal links**

- Sleep loss **before** study → poorer encoding, on average.
- Sleep loss **after** study → poorer retention, on average.
- Selective trimming → less competition and possibly more room to learn.

**Refuted shortcuts**

- Better memory after sleep does not prove stronger synapses.
- Catch-up sleep can help, but does not guarantee full restoration.
- One explanation fitting a result does not eliminate its rivals.

**Audit question:** *When was sleep changed, what was measured, and which accounts predict that result?*

Sources:

- [Newbury et al. 2021, sleep deprivation and memory meta-analyses](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8893218/)
- [Yoo et al. 2007, memory formation without sleep](https://pubmed.ncbi.nlm.nih.gov/17293859/)
- [de Vivo et al. 2017, synapses across wake and sleep](https://pubmed.ncbi.nlm.nih.gov/28154076/)
- [Norimoto et al. 2018, hippocampal ripples and synapses](https://biomed.reviewer.ly/app/publication/87a0a5a0-a958-4475-86f7-bb4a71427500)
- [Tononi and Cirelli, sleep and synaptic down-selection](https://pmc.ncbi.nlm.nih.gov/articles/PMC6612535)
- [Belenky et al. 2003, sleep restriction and recovery](https://pubmed.ncbi.nlm.nih.gov/12603781/)
- [One-night recovery study](https://pmc.ncbi.nlm.nih.gov/articles/PMC3369235)
