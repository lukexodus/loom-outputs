## Chapter 5 Synthesis: What a Factory Can Know: Sensing Limits

A factory never sees its process directly. It sees **some** items, through **imperfect** sensors, **a little late**, and then acts on what it saw.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["True state of the process"] --> L["What gets looked at:<br/>which wafers, which spots, how often"]
    L --> S["Sensor reading"]
    L -->|"too few looks"| G["Missed faults<br/>and aliasing"]
    E["Noise, bias, drift"] --> S
    R["Trusted reference"] -->|"reveals bias and drift"| E
    M["Several sensors:<br/>vote or weight"] -->|"limits independent errors"| S
    C["Common cause"] -->|"all agree, all wrong"| M
    S --> F["Averaging filter"]
    F -->|"less independent noise"| D["Decision:<br/>controller or inspector"]
    F -->|"adds lag"| A["Age of information"]
    T["Response time, sample wait,<br/>result wait, computing"] --> A
    A --> D
    G --> D
    I["Inferred values"] -->|"blind to unseen changes"| D
    B["Base rate, catch rate,<br/>false-alarm rate"] --> D
    D --> K["Price of each mistake"]
    D -->|"acts on"| P
```

### Side-by-Side Discrimination Table

| Confusable pair | Think of A when... | Think of B when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Noise **B:** Bias | Readings scatter from one to the next | Readings sit a fixed amount from a trusted reference | You average a bias and get a steady, wrong number |
| **A:** Bias **B:** Drift | The offset stays the same between reference checks | The offset changes between checks | You correct once and assume it stays fixed |
| **A:** Averaging **B:** Reference check | You need to calm independent noise | You need to find an offset | A calm screen gets mistaken for a true one |
| **A:** Filter lag **B:** Aliasing | A real change shows up late | A fast pattern shows up as a false slow one | You shorten the filter when the sampling rate is the problem |
| **A:** Faster sampling **B:** Smoothing before sampling | You need to see the fast detail | You can give up the detail but must stop it disguising itself | You smooth after sampling, when the disguise is already in the data |
| **A:** Median of three **B:** Weighting by $1/\sigma^2$ | One sensor might go badly wrong | Sensors are healthy, with independent noise of known sizes | A weighted average lets an outlier in |
| **A:** Independent errors **B:** Common cause | Sensors fail separately | Sensors share power, mounting, clock, calibration or environment | Agreement gets treated as proof |
| **A:** Measured **B:** Inferred | Something responded to this actual item | A rule estimated it from other data | A new kind of fault leaves no trace in the rule's inputs |
| **A:** Catch rate **B:** False-alarm rate | Asking about the **bad** pile | Asking about the **good** pile | "Fewer false alarms" hides more missed defects |

**Watch the letter $N$:** in a moving average it counts readings averaged. In a sampling plan it means "measure every $N$th wafer".

### Interleaved Practice Set

> [!question] 1. The ramping oven  
> A temperature sensor has independent noise of typical size 2 °C. It is read 4 times per second. You need:
>
> - filtered noise of at most 0.5 °C, and
> - a trail of at most 1 second on a steady ramp.
>
> (a) Can any moving average do both?  
> (b) What if you read 10 times per second, and the noise stays independent?  
> (c) The sensor is later found to read 1.5 °C high. With your 10-per-second design, the oven ramps up at 2 °C per second and then holds. What does the screen show in each phase? Ignore sensor response time.

> [!check]- Answer & Why  
> **(a) No.** Noise requires $2/\sqrt{N} \le 0.5$, so $N \ge 16$. The trail is then at least $(16-1)/2 = 7.5$ readings, or about 1.9 seconds.
>
> **(b) Yes.** The same 7.5 readings now take 0.75 seconds.
>
> **(c) On the ramp, the screen looks almost exactly right.** The filter trails by $0.75 \times 2 = 1.5$ °C, which cancels the +1.5 °C bias (noise aside).
>
> **At the hold, the lag disappears but the bias stays.** A controller that brings the screen to target leaves the oven 1.5 °C **below** target.
>
> **Why it matters:** two errors can hide each other in one operating condition and reappear in another. Check against a trusted reference while conditions are steady.

> [!question] 2. Two sensors, one slow wave  
> A pump shakes a wafer stage 29 times per second. Two identical vibration sensors feed one logger, which reads both 30 times per second. Both show a smooth wave of 1 cycle per second. An engineer says, "They agree, so the slow wobble is real."
>
> What is wrong, and what single change would test it?

> [!check]- Answer & Why  
> **The wave is an alias:** $|29 - 30| = 1$ cycle per second.
>
> **The agreement proves nothing here.** Both sensors share one sampling rate, so both produce the same disguise. This is a common-cause failure.
>
> **Test:** change the sampling rate. At 40 readings per second the pattern jumps to $|29 - 40| = 11$ cycles per second. A real 1-per-second wobble would stay at 1.
>
> Changing the rate to 40 exposes the alias but does not fix it. To show the true 29, sample more than 58 times per second.

> [!question] 3. The every-tenth-wafer plan  
> A tool processes 30 wafers per hour, sending them alternately to chambers A and B (odd-numbered wafers to A). Every 10th wafer is measured, and results take 2 hours. A manager can afford one or both of these:
>
> - measure every 5th wafer;
> - cut the result wait to 30 minutes.
>
> Which would you choose first?

> [!check]- Answer & Why  
> **Today:** wafers 10, 20, 30 and so on all come from chamber B. A fault in chamber A is **never** seen by this plan, so its exposure has no limit. A fault in B has a worst case of $10 + 30 \times 2 = 70$ tool wafers, about half of them from B.
>
> **Every 5th wafer first.** Samples now alternate between chambers. Each chamber is checked every 10 tool wafers, so the worst case for either is $10 + 60 = 70$.
>
> **Then cut the wait.** With both changes the worst case is $10 + 30 \times 0.5 = 25$.
>
> **The trap:** $N + rt$ suggests that cutting the wait matters far more (25 against 65). But that formula assumes the samples can see the fault. Check coverage before speed.

> [!question] 4. The inspector with a backup  
> 1% of parts are defective. A camera inspector catches 90% of defects and falsely flags 5% of good parts. Scrapping a good part costs $40. A human review costs $5 per flag, and assume the reviewer is always right.
>
> (a) How likely is a flagged part to be bad?  
> (b) Should you review flags or scrap them automatically?  
> (c) The vendor offers a second AI model using the same camera and lamp "to catch the misses". What do you ask?

> [!check]- Answer & Why  
> **(a) About 15%.** Out of 10,000 parts, 100 are bad and 9,900 are good. The inspector flags 90 bad and 495 good, or 585 in total. $90/585 \approx 15\%$.
>
> **(b) Review them.** Reviewing 585 flags costs $2,925. Automatic scrapping destroys 495 good parts, costing $19,800. The flip point is a review cost of about $33.85 per flag. The 10 missed defects are the same under both options.
>
> **(c) Ask what the two models share.** A dim lamp, dirty lens or badly placed part can fool both. Ask for their **combined** catch and false-alarm rates on the same real parts, including poor imaging conditions. Do not multiply the two miss rates as if the models were independent.

### Novel Transfer Challenge

> [!question] The fish farm that "cannot miss"  
> A fish farm monitors dissolved oxygen, which fish need to breathe. After an aerator failure, oxygen can become dangerous within 20 minutes.
>
> The vendor's system works like this:
>
> - Three identical probes sit on one bracket in Tank 1, and the median is used.
> - A reading is taken every 30 minutes, and the last 4 are averaged.
> - Software estimates oxygen in Tanks 2 to 8 from Tank 1 and the weather.
> - The brochure says the alarm is "99% accurate". Dangerous events occur in about 1 of every 1,000 monitoring periods.
>
> Would you trust it to protect the fish? Find as many separate weaknesses as you can, and give a fix for each.

> [!check]- Answer & Why  
> **No.** There are four separate problems.
>
> **1. It is far too slow.** After a sudden drop, a 4-reading average moves halfway only after 2 new readings, which can take up to an hour. It takes up to 2 hours to show the full drop. An alarm set at the halfway point is still far beyond the 20-minute limit.  
> **Fix:** read much more often. At one reading per minute, halfway takes about 2 minutes, plus the probe's response time, which you must find out. Then confirm the noise is still acceptable.
>
> **2. The three probes can fail together.** Slime growing on all three, or a fault in their shared power or bracket, could shift them alike. The median would then agree on a wrong value.  
> **Fix:** separate the mountings and power, clean on a schedule, and compare repeatedly with a trusted handheld meter.
>
> **3. Seven tanks are never measured.** An aerator failing in Tank 7 need not change anything in Tank 1 or in the weather. The software cannot report what leaves no trace in its inputs.  
> **Fix:** put a probe in every tank, or at least monitor each aerator directly and state clearly which values are inferred.
>
> **4. "99% accurate" tells you almost nothing.** An alarm that **never** sounds would be 99.9% accurate here.  
> **Fix:** ask for the catch rate, the false-alarm rate and how quickly a real event is caught. Then price a lost tank against a wasted callout.
>
> **The chapter in one line:** ask what was looked at, how true the reading is, how old it is, what the sensors share and what each mistake costs.
