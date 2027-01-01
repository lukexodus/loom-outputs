## Measuring what you cannot watch: fab metrology

### Advance Organizer

A film-laying tool starts putting down layers that are too thin. No light flashes, and the wafers look normal. The tool keeps running, and every wafer it touches from that moment may lose dies.

You already have three pieces of this problem:

- **Printing a chip layer by layer:** a chip is built by repeating pattern, etch and deposit steps, so an early mistake gets buried under later layers.
- **Blind spots between samples:** whatever happens between two samples can be missed, or can appear as a false pattern.
- **The yield ramp:** yield climbs as problems are found and fixed, so slow finding means slow climbing.

This unit hangs on three questions to ask of any "we monitor everything" claim:

| Question | What it exposes |
| --- | --- |
| **What was actually looked at?** | how small the sample is |
| **When was the answer known?** | how many wafers ran in the meantime |
| **Measured, or inferred?** | whether anyone looked at all |

> [!question] Entry Prediction  
> A film tool processes 60 wafers per hour. Every 25th wafer is measured, and the result arrives 30 minutes after that wafer leaves the tool. A fault starts just after a measured wafer. **How many wafers can go bad before anyone can know?** Commit to a number.

> [!check]- Answer & Why  
> **55 wafers.** The next measured wafer is 25 wafers later. While its result is pending, the tool runs another $60 \times 0.5 = 30$ wafers. If you answered 25, you counted the gap between samples but not the wait for the answer.

### Chunked Structure & Dual Coding

#### 1. Measurement between process steps

**Metrology** means measurement. **Measurement between process steps** (also called *in-line* measurement) means checking a wafer after one step and before later steps cover the result.

| Question asked | What is checked | Why it matters |
| --- | --- | --- |
| Is the printed line the right width? | Line width | affects switching and leakage |
| Do the layers line up? | Overlay | misalignment can break connections |
| Is the film the right thickness? | Film thickness | affects resistance and capacitance |
| Is something there that should not be? | **Inspection** for particles, breaks, unwanted bridges | killer defects cut yield |

The first three rows measure *a size or position*. The last one searches for *flaws*.

#### 2. Sampled inspection

**Sampled inspection** means checking only some wafers, and often only some places on them, then treating those as stand-ins for the rest.

Wafers travel in groups of 25, called *lots*. Here is an illustrative sampling plan for 100 wafers (real plans vary by step):

| Filter | Kept |
| --- | --- |
| Lots checked | 1 of 4 |
| Wafers checked in that lot | 3 of 25 |
| Spots measured per checked wafer | 13 |

Only $\frac14 \times \frac{3}{25} = 3\%$ of wafers are measured. If a wafer holds 600 dies and each spot is on a different die, size measurements touch at most

$$
0.03 \times \frac{13}{600} = 0.00065 = 0.065\% \text{ of dies}
$$

Within each touched die, only a few of its billions of features are measured.

**So "fabs measure every feature on every chip as it is made" is false.** Inspection tools can scan much more of a wafer's surface than size measurements cover, but usually only on sampled wafers, and very small or buried flaws can slip through.

**Why not measure everything?** Measurement takes time. If a process step handles 120 wafers per hour and one measuring tool handles 30, checking every wafer takes 4 measuring tools for that one check. A chip goes through hundreds of processing steps. Skipping the extra tools lets wafers pile up, making measurement the bottleneck.

**The spatial blind spot:** recall that defects can cluster. A cluster that falls between the 13 spots leaves those readings looking normal.

#### 3. Counting the damage

The picture shows a small case: every 5th wafer is measured, and 4 more wafers run while the result is pending.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 190" role="img" aria-label="(svg_diagram) Timeline of 16 wafers showing 9 bad wafers before a sampled check stops the tool" width="100%">  
<title>(svg_diagram) Bad wafers before a sampled check is noticed</title>  
<rect width="720" height="190" fill="`#ffffff`" />  
<g stroke="`#666666`" stroke-width="1.5" fill="`#e8e8e8`">  
<circle cx="42" cy="90" r="17" /><circle cx="84" cy="90" r="17" /><circle cx="126" cy="90" r="17" /><circle cx="168" cy="90" r="17" />  
<circle cx="210" cy="90" r="17" stroke="`#000000`" stroke-width="3.5" />  
</g>  
<g stroke="`#a23b00`" stroke-width="1.5" fill="`#f4b183`">  
<circle cx="252" cy="90" r="17" /><circle cx="294" cy="90" r="17" /><circle cx="336" cy="90" r="17" /><circle cx="378" cy="90" r="17" />  
<circle cx="420" cy="90" r="17" stroke="`#000000`" stroke-width="3.5" />  
<circle cx="462" cy="90" r="17" /><circle cx="504" cy="90" r="17" /><circle cx="546" cy="90" r="17" /><circle cx="588" cy="90" r="17" />  
</g>  
<g stroke="`#999999`" stroke-width="1.5" stroke-dasharray="4 3" fill="`#ffffff`">  
<circle cx="630" cy="90" r="17" /><circle cx="672" cy="90" r="17" />  
</g>  
<g font-family="sans-serif" font-size="12" text-anchor="middle" fill="`#111111`">  
<text x="42" y="94">1</text><text x="84" y="94">2</text><text x="126" y="94">3</text><text x="168" y="94">4</text><text x="210" y="94">5</text><text x="252" y="94">6</text><text x="294" y="94">7</text><text x="336" y="94">8</text><text x="378" y="94">9</text><text x="420" y="94">10</text><text x="462" y="94">11</text><text x="504" y="94">12</text><text x="546" y="94">13</text><text x="588" y="94">14</text><text x="630" y="94">15</text><text x="672" y="94">16</text>  
<text x="210" y="64">measured</text><text x="420" y="64">measured</text>  
<text x="252" y="30">fault starts</text><text x="588" y="30">result in: tool stops</text>  
<text x="336" y="140">until next sample: N = 5</text>  
<text x="525" y="140">waiting for result: 4</text>  
<text x="420" y="177" font-size="14" font-weight="bold">9 bad wafers</text>  
</g>  
<g stroke="`#111111`" stroke-width="1.5" fill="none">  
<path d="M252 36 V71 M248 65 L252 72 L256 65" />  
<path d="M588 36 V71 M584 65 L588 72 L592 65" />  
<path d="M235 115 v8 h202 v-8" />  
<path d="M445 115 v8 h160 v-8" />  
<path d="M235 150 v8 h370 v-8" />  
</g>  
</svg>

*Orange = bad. Thick ring = measured. Dashed = not yet run.*

Now in symbols. Let $N$ be the sampling interval (one wafer in every $N$), $r$ the wafers processed per hour, and $t$ the hours from a sampled wafer leaving the tool to its result.

$$
\text{Worst case} = N + rt \qquad\qquad \text{Average} = \frac{N+1}{2} + rt
$$

The average is lower because a fault can start anywhere in the gap. The wait for the next sample is then anywhere from 1 to $N$ wafers.

**These formulas assume** that the fault starts suddenly and stays, hits every wafer, shows clearly on the first sampled wafer, and that the tool stops as soon as the result arrives. If noise hides a small change and you need $k$ samples to be sure, add $(k-1) \times N$ more wafers. This is filter lag again.

**Worked example (the entry question)**

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Wafers run during the wait | $60 \times 0.5 = 30$ | the tool does not pause for the answer |
| 2. Worst case | $25 + 30 = 55$ | fault starts just after a sample |
| 3. Average | $13 + 30 = 43$ | fault start point varies |
| 4. Try $N = 13$ | $7 + 30 = 37$ | twice the measuring saves 6 wafers |
| 5. Or halve the delay instead | $13 + 15 = 28$ | a faster answer saves 15 wafers |

Here the delay is the bigger term, so attacking it pays more. That can flip when $N$ is large and results are quick.

> [!question] Faded example: you finish it  
> An etch tool runs 40 wafers per hour. $N = 10$, and results take 1.5 hours.
>
> 1. Wafers run during the wait = ___
> 2. Worst case = ___
> 3. Average = ___
> 4. Which saves more on average: measuring every 5th wafer, or cutting the delay to 1 hour?

> [!check]- Answer & Why
>
> 1. $40 \times 1.5 = 60$
> 2. $10 + 60 = 70$
> 3. $5.5 + 60 = 65.5$
> 4. Every 5th wafer gives $3 + 60 = 63$, saving 2.5. A 1-hour delay gives $5.5 + 40 = 45.5$, saving 20. **Cut the delay.** The waiting term was 60 of the 65.5 wafers.

**When the count breaks completely.** Many tools have two or more *chambers* (separate work areas doing the same job). Suppose wafers alternate A, B, A, B and you measure every 4th wafer. Wafers 4, 8, 12 are **all from chamber B**. A fault in chamber A is never sampled.

This is aliasing's cousin: a regular sampling rhythm locks onto a regular process rhythm. Measuring every 5th wafer alternates between chambers (5 is A, 10 is B), as does deliberately sampling each chamber.

#### 4. Inferred (virtual) measurement

While processing, a tool records its own signals, such as run time, pressure, temperature and electrical power. **Inferred measurement** (often called *virtual metrology*) turns those signals into an *estimate* of the wafer's result, using a rule learned from earlier wafers that were also really measured.

```mermaid
flowchart LR
    S["Process step"] --> W["Finished wafer"]
    S -. "tool signals, every wafer" .-> V["Inferred value: an estimate"]
    W -->|"few wafers"| M["Instrument measures wafer"]
    W -->|"most wafers"| U["Moves on unmeasured"]
    M -. "past readings teach the rule, new ones check it" .-> V
```

The attraction is real: an estimate for every wafer, almost immediately. Here is how it can fail.

The learned rule says film grows at 2.0 nm per second.

| Case | What happens in the chamber | Inferred | Actual |
| --- | --- | --- | --- |
| Normal | 50 s at 2.0 nm/s | 100 nm | 100 nm |
| Timer runs short, and is logged | 45 s at 2.0 nm/s | 90 nm ✅ | 90 nm |
| Growth slows, with no recorded signal changing | 50 s at 1.8 nm/s | **100 nm ❌** | 90 nm |

In the third case the estimate is calmly wrong on every wafer. Only a real measurement can reveal it.

**Distrust an inferred value when:**

1. **The cause would not show in the signals.**
2. **Conditions have changed** since the rule was learned: a replaced part, new material, a new product, or signal values never seen before.
3. **An input sensor may be biased, drifting or noisy.**
4. **No recent real measurement** from that chamber has agreed with it.

Passing all four makes the estimate more believable. It still remains an estimate.

### Discriminative Contrast

| Confusable pair | First | Second | Test to tell them apart |
| --- | --- | --- | --- |
| **Measured vs. inferred** | an instrument examines this wafer | a rule estimates it from tool signals | Did anything look at the wafer? |
| **In-line check vs. final electrical test** | some wafers, soon after a step | usually every die, often weeks or months later | Can it stop the tool early? |
| **Sample more often vs. answer sooner** | shrinks $N$ | shrinks $t$ | Which term is larger? |
| **100% estimated vs. 100% measured** | every wafer gets a number | every wafer gets looked at | Where did the number come from? |

Testing every die at the end tells you *which dies work*. It does not show every feature's size, and it may come far too late to save the wafers that followed.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Count the exposure  
> A tool runs 90 wafers per hour, every 20th wafer is measured, and results take 20 minutes. Give the worst and average number of bad wafers. State one assumption that could make the real number higher.

> [!check]- Answer & Why  
> Wait: $90 \times \frac{20}{60} = 30$ wafers. Worst: $20 + 30 = 50$. Average: $10.5 + 30 = 40.5$.  
> The number is higher if noise means several samples are needed, if the fault is in a chamber the sample rarely or never visits, if it sits between measured spots, or if the tool is not stopped promptly.

> [!question] 2. Find the blind spot  
> Three chambers take wafers in the order A, B, C, A, B, C. The fab measures every 6th wafer. Chamber B develops a fault. What happens, and would every 4th wafer be better?

> [!check]- Answer & Why  
> Every 6th wafer (6, 12, 18) is always from chamber C, so **B's fault is never seen** by this check. Every 4th wafer gives 4 (A), 8 (B), 12 (C), so all chambers are visited. B is then sampled once every 12 wafers. Measuring less often can be worse or better depending on *which* wafers get picked.

> [!question] 3. Judge the pitch  
> "Our virtual metrology covers 100% of wafers, so you can retire your thickness-measuring tools." What is wrong, and what would you propose?

> [!check]- Answer & Why  
> "Covers 100%" means every wafer gets an **estimate**, not a measurement. Without real measurements, nothing shows when the learned rule stops matching the chamber, and causes missing from the signals pass unnoticed. Propose keeping sampled measurement, possibly at a reduced rate once evidence supports it, with extra checks after maintenance or material changes. Ask for volume-production evidence: how large the errors were, on which tools, over how long, and through which changes.

> [!question] 4. Why not wait for final test?  
> A tool runs 60 wafers per hour. A persistent fault is first revealed by electrical test 6 weeks after it starts, with the tool running continuously. How many wafers are exposed?

> [!check]- Answer & Why  
> $6 \times 7 \times 24 = 1{,}008$ hours, and $1{,}008 \times 60 = 60{,}480$ wafers. Compare that with tens of wafers for the in-line examples above. Early measurement buys time to act, and faster learning on the yield ramp.

### Retention Anchors

- **Sampled means most wafers are never measured.** Spots on a wafer are a sample too.
- **Exposure = gap + wait:** worst case $N + rt$, under stated assumptions.
- **A regular sample can lock onto a regular fault.** Check which chamber each sample comes from.
- **Inferred ≠ measured.** A rule cannot report a change that leaves no trace in its inputs.
- **Three questions:** What was looked at? When was it known? Measured or inferred?

Next comes a harder problem: what happens **when a sensor lies**.
