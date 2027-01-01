## Unaided: An Unseen Blackout Post-Mortem

### Advance Organizer

**Where you are:** Chapter 8, unit 69 of 72.

**What you bring:**

- From your second-by-second frequency model: a shortfall pulls frequency down, and response and load shedding can arrest it.
- From your own blackout post-mortem: a trigger differs from a contributing condition, and each defense layer can be audited.

**The new problem:** someone else has written the account. It may be an official report or a news story, and it often ends with a fix. You must decide what is evidence, what is blame, and whether the fix would have worked.

**Two new tools:** the **counterfactual defense test** and the **proportionate remedy**. The exit check is yours to do unaided.

> [!question] Entry Prediction  
> On 28 April 2025, Spain and Portugal lost power. Here is a paraphrase of a common kind of claim: *"Solar panels don't spin. With more heavy spinning machinery, the lights would have stayed on."*
>
> Commit to one answer, and name one measurement you would want.
>
> - A. True
> - B. False
> - C. This sentence alone cannot settle it

> [!check]- Answer & Why  
> **C is the right starting position.** The sentence names a technology but no link in the causal chain. You need to know whether frequency or voltage went wrong first, how fast, and what the spinning machines were set to do.
>
> The later evidence cuts against the simple version of the claim, but not against everything spinning machines can do. The worked example separates the two.

---

### Concrete-to-Abstract Model

#### The concrete case

A European expert panel reported in March 2026. It traced the blackout to many interacting factors. The details below come from trade-press summaries of that report. [entsoe](https://www.entsoe.eu/news/2026/03/20/entso-e-publishes-expert-panel-final-report-on-28-april-2025-blackout-in-spain-and-portugal/)

**Before the collapse**

- Two episodes of **oscillation** (power and voltage swinging back and forth in a rhythm) occurred between 12:03 and 12:22. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)
- Operators calmed them by trimming exports and reconnecting lines. The side effect was higher voltage, since lightly loaded lines tend to push voltage up. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)

**Weak voltage defenses**

- Several large spinning generators often fell short of their required reactive power. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)
- Solar and wind plants ran at **fixed power factor**: their reactive power followed their real power output in a set ratio, so less output meant less voltage-lowering absorption. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)
- **Shunt reactors** are large coils that soak up reactive power to pull voltage down. Spare ones existed, but switching them in by hand took too long. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)
- Spain's rules let the high-voltage grid reach 435 kV, above the 420 kV ceiling used elsewhere in Europe. This left little room before generators were allowed to disconnect. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)

**The collapse**

- 12:32:00: voltage starts climbing.
- 12:32:57: a transformer trips on overvoltage, and 355 MW goes with it. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)
- 12:33:16 to 12:33:18: solar and wind disconnections remove 727 MW and then 928 MW. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)
- 12:33:19: Iberia starts to fall out of step with the rest of Europe.
- 12:33:29: total blackout. [digitalsubstation](https://digitalsubstation.com/en/article/n25-iberian-blackout-entso-e)

#### The structure (voltage and cascades, revisited)

```mermaid
flowchart TD
    O["Oscillations"] --> M["Operator damping actions"]
    M --> V["Voltage rises"]
    W["Weak voltage control"] --> V
    V --> P["Overvoltage trips plants"]
    N["Thin voltage margin"] --> P
    P --> Q["Less reactive power absorbed"]
    Q --> V
    P --> S["Shortfall and loss of synchronism"]
    S --> B["Blackout"]
    L["Frequency-based load shedding"] -. "could not stop it" .-> S
```

The loop **V → P → Q → V** is a reinforcing failure loop: each trip makes the next one more likely. In 2003, the loop you traced ran mainly through overloaded lines passing their flow to neighbors. Here it runs mainly through voltage.

#### The invariant: the counterfactual defense test

A **counterfactual** is a "what if it had been otherwise" claim. History cannot be rerun, so you test the claim against the chain.

First, sort the account's sentences into **observed**, **modeled or inferred**, **blame**, and **proposed fix**. Then put each fix through four questions:

| Check | Question |
| --- | --- |
| **1. Link** | Which arrow in the chain does it cut? |
| **2. Quantity and mode** | Does it act on the thing that failed, and is it set to do so? |
| **3. Speed and size** | Is it fast enough and large enough, in the right place? |
| **4. Remaining paths** | Can the failure still get through another way? |

End with one verdict: **breaks the chain**, **delays or narrows it**, **does not touch it**, or **cannot be judged from this evidence**.

#### The second tool: proportionate remedy

A **proportionate remedy** is aimed at a link that failed and sized to that failure. You compare the cheapest adequate actions first (rules, settings, testing) before large hardware, and you say what risk remains.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: "spinning machines would have saved it"

This news paragraph is **invented for practice**, not quoted from any outlet:

> *"Voltages surged and plants dropped offline within seconds. Reckless energy policy left the grid defenseless. More spinning machinery would have saved it."*

**Step 0: sort the sentences.** This stops the tone of one sentence from lending weight to another.

| Sentence | Type | What would check it |
| --- | --- | --- |
| Voltages surged, plants dropped | Observed | Timed grid recordings |
| Reckless policy | Blame | Names no failed action or link |
| Spinning machinery would have saved it | Proposed fix, counterfactual | The four checks |

**Steps 1 and 2: link and quantity.** "Spinning machinery" bundles two different services, so split the claim.

- **Rotating mass** slows the rate of change of frequency. It acts late in this chain, at the loss of synchronism.
- **Voltage control** by a spinning generator absorbs reactive power. It acts early, on the rising voltage.

**Step 3: speed and size.** For rotating mass, the panel's simulations found that extra inertia would not have preserved synchronism on its own. For voltage control, the simulations indicate that bigger reactive power reserves could have stopped the cascade. These are modeled results, not observations. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)

**Step 4: remaining paths.** Adding machines does not help if they under-deliver, as several did. It also leaves in place protection that was in some cases set too low or with no time delay. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)

**Verdict:**

- "More inertia" would **not have broken the chain**.
- "More voltage control that actually responds" **could have**.

**Proportionate remedy:** first require existing plants to control voltage, test that they do, and attach consequences for failing. Automate reactor switching and correct protection settings. Then buy equipment for whatever gap remains.

#### Faded step: your turn

> [!question] "A large grid battery would have prevented it."  
> Checks 1 and 4 are started for you. Complete checks 2 and 3, give a verdict, and finish check 4.
>
> - **Link:** possibly the rising-voltage arrow.
> - **Quantity and mode:** ______
> - **Speed and size:** ______
> - **Remaining paths:** protection settings, plus ______

> [!check]- Answer & Why
>
> - **Quantity and mode:** the failure was voltage, not a lack of stored energy. A battery's inverter can absorb reactive power only if it is designed, sized and set to control voltage. A battery told only to buy low and sell high does not do this job.
> - **Speed and size:** an inverter can plausibly respond fast enough [Inference]. The claim gives no reactive capacity and no location, and voltage support works mainly near where it is needed.
> - **Remaining paths:** wrong trip settings, and small rooftop solar that disconnected on high voltage while largely invisible to operators.
> - **Verdict:** **cannot be judged as stated.** A well-placed, voltage-controlling battery might help. "A large battery" does not tell you it is one. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)

#### Misconception repair: "One added technology would have prevented it all"

**Why it tempts:** a device is easy to picture and buy. A setting, a rule or an untested obligation is not.

**What is wrong:** a technology's name is not an action on a link. The same inverter can hold voltage steady or ignore it, depending on its settings. And a chain with several weak defenses can have several routes to failure.

**What is also wrong:** the opposite slogan, "no single change could have mattered." One change can break a chain if every route passes through the link it cuts. You have to show that it does.

**Related traps in fix proposals:**

- A battery is not a fuel tank you can count on at any moment. It has a power limit, an energy limit and a state of charge.
- A low levelized cost of electricity (cost per MWh) for any plant does not tell you whether it will hold voltage.
- Rate-of-return regulation does not reward using capital sparingly. It lets a utility earn a return on approved capital in the rate base, so an expensive fix can be more attractive to it than a cheap one.

---

### Exit Check (Production & Transfer)

Work unaided. Write your answer before opening each block.

> [!question] 1. Causal explanation  
> Explain why the same device can be decisive in one blackout and useless in another.

> [!check]- Answer & Why  
> A device matters only if it cuts a link in that event's chain. It must act on the failed quantity (frequency, voltage or line flow), be set to do so, and be fast, large and well placed enough. A battery set for frequency response may stop a frequency fall and do nothing about a line sagging from heat.

#### 2. A new case (invented island grid, 60 Hz)

Demand is 2,000 MW.

| Time | Event |
| --- | --- |
| 0 s | A 400 MW unit, the largest, trips |
| 0 to 8 s | Primary response delivers 250 MW of the 400 MW planned, because two plants had it switched off |
| 8 s | Frequency passes 59.2 Hz, and an old trip setting disconnects 300 MW of rooftop solar |
| Next | At 59.0 Hz, load shedding drops 150 MW of the 300 MW planned |
| About 40 s | Other generators trip to protect themselves, and the island goes dark |

- **Official summary:** *"The cause was operator error. The control room failed to order load shedding."*
- **Newspaper:** *"A 300 MW battery would have saved the island."*
- **Utility filing:** add a $360 million, 300 MW, 1,200 MWh battery to the rate base. Use a 15-year straight-line depreciation life, 50% equity at an 11% allowed return, and a 9% weighted average cost of capital.
- **Alternative (assumed cost):** $6 million, treated as an operating expense, to restore plant response, reset inverters and repair load shedding.

> [!question] 2a. Critique the official summary  
> What is observed, what is blame, and which layer is overlooked?

> [!check]- Answer & Why  
> The timed trips and the shortfalls in response and shedding are recorded events. "Operator error" is a blame judgment. The collapse took about 40 seconds, so relying on a person to order shedding is implausible. **Automatic** shedding was the relevant layer, and it delivered half. Also overlooked are the switched-off response and the solar trip setting. The record shown does not say why any of these happened.

> [!question] 2b. Test the battery claim  
> Run the four checks. Include the MW gap after each event, and judge whether 1,200 MWh matters.

> [!check]- Answer & Why  
> **Gaps without a battery:**
>
> - After the unit trips and response arrives: $400 - 250 = 150$ MW
> - After the solar trips: $150 + 300 = 450$ MW
> - After load shedding: $450 - 150 = 300$ MW
>
> **Link and mode:** the battery must be set to respond to frequency, with spare power and stored energy at that moment. If it is already discharging at 300 MW, it adds nothing.
>
> **Speed and size:** if it covers the 150 MW gap well before 8 s, frequency may stay above 59.2 Hz. The solar trip and everything after it might then never happen. Adding up only the final losses would miss this, because **acting early can remove later links**.
>
> **Energy:** this failure is mainly about power. Even 300 MW held for an assumed half hour, until other reserves take over, is $300 \times 0.5 = 150$ MWh. The filing offers eight times that, and the case shows no need for it.
>
> **Remaining paths:** the old solar setting and the faulty shedding stay in place for the next event.
>
> **Verdict:** a suitably set and available battery **could plausibly break the chain**. The newspaper's sentence does not establish that it would, and the battery is not shown to be necessary.

> [!question] 2c. Choose a remedy and trace the incentive  
> Compute the battery's first-year return plus depreciation (ignore tax and running costs) and the equity earnings. Then recommend a remedy and state what evidence is missing.

> [!check]- Answer & Why
>
> - Return: $0.09 \times 360 = 32.4$ million dollars
> - Depreciation: $360 / 15 = 24$ million dollars
> - Total: **$56.4 million** added to first-year revenue requirement
> - Equity earnings: $360 \times 0.50 \times 0.11 =$ **$19.8 million**
>
> The $6 million program is recovered as an expense and earns no return. The utility therefore has a reason to prefer the battery. This does not prove the battery is wrong, but it does mean the commission should test the cheaper option.
>
> **Remedy:** do all three low-cost repairs first. On simple MW arithmetic, restoring the full 400 MW of response closes the gap. Keeping the solar online, with 150 MW of shedding, would also close it. The three repairs give overlapping protection.
>
> **Missing evidence:**
>
> - A second-by-second simulation showing frequency stays high enough
> - Why response was off and shedding fell short
> - How fast the existing plants actually respond
> - The battery's intended operating mode and reserved headroom
> - Whether a second failure would still justify some storage

---

### Retention Anchors

**Core primitives**

- **Counterfactual defense test:** link → quantity and mode → speed and size → remaining paths → verdict.
- **Proportionate remedy:** aimed at a failed link, sized to it, cheapest adequate options compared first, remaining risk stated.

**Causal edges**

- Rising voltage → overvoltage trips → less reactive absorption → higher voltage.
- Early response → smaller frequency fall → later trips may never happen.
- Capital added to rate base → return earned → possible preference for hardware.

**Boundary conditions**

- Sort evidence from blame before judging any fix.
- A simulated counterfactual is support, not observation.
- "Cannot be judged" is a valid verdict when mode, size or timing is unstated.
- Refuting "one gadget fixes all" does not mean no single change can ever be enough.

**Next:** an unaided storage claim, where power, energy, losses and revenue take center stage.
