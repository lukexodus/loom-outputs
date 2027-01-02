## Prediction Errors: Dopamine as a Teaching Signal

### Advance Organizer

A headline says: *"Brain scan shows chocolate floods your pleasure centre with dopamine. The tastier the treat, the bigger the hit."* By the end of this unit you can test the second sentence with subtraction.

**Goal.** Given a reward, what was expected and a learning history, you will predict whether many dopamine neurons briefly fire **more**, fire **less** or **do not change**, and when.

**Refreshers**

- **Wanting without liking (ch07.it01):** dopamine, a signaling chemical, is tied more closely to *wanting* (pursuit) than to *liking* (the pleasure reaction). Animals with severe dopamine loss can still show liking reactions to sweet tastes while failing to pursue food.
- **Arithmetic:** you need subtraction, including negative results, and multiplying by a fraction.

**Words used here**

| Word | Plain meaning |
| --- | --- |
| Reward | Something worth getting, such as juice for a thirsty animal |
| Cue | A signal, such as a light, that can come before a reward |
| Trial | One round of the experiment |
| Midbrain | A small area deep near the base of the brain, home to many dopamine neurons |
| Baseline | A neuron's usual firing rate when nothing new is happening |
| Burst / dip | A brief rise above, or fall below, baseline |

**When the procedure applies:** brief changes in dopamine firing around rewards and the cues that predict them. It is a model of one well-studied signal, not of everything dopamine does.

> [!question] Entry Prediction  
> A trained monkey is in one of two situations:
>
> - **A:** it receives 10 drops of juice that it fully expected.
> - **B:** it receives 2 drops of juice out of nowhere.
>
> Which produces the bigger dopamine burst at the moment the juice arrives?

> [!check]- Answer & Why  
> **B.** The rule "nicer reward, bigger burst" picks A, and it fails. In A nothing is new: the monkey expected 10 and got 10. In B it expected nothing and got 2. The burst follows the **gap** between what arrived and what was expected, not the size of the treat alone.

### Conceptual Why + Worked Example

#### Start with three recordings

In experiments led by Wolfram Schultz in the 1990s, researchers recorded spikes from single midbrain dopamine neurons in monkeys. A single recording is noisy, so they combined many trials to separate a steady pattern from lucky hits (ch00.it07).

| Situation | When the light comes on | When juice is due |
| --- | --- | --- |
| Juice arrives by surprise, no light | (no light) | Burst |
| After many light-then-juice trials | Burst | Little or no change |
| Trained, but juice is withheld | Burst | Dip |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" width="100%" role="img" font-family="sans-serif">  
<title>Dopamine neuron firing in three cases (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="380" fill="`#ffffff`" />  
<text x="10" y="22" font-size="14" font-weight="bold" fill="`#111111`">Firing over time (svg_diagram)</text>  
<text x="268" y="48" font-size="13" text-anchor="middle" fill="`#111111`">Light time</text>  
<text x="488" y="48" font-size="13" text-anchor="middle" fill="`#111111`">Juice time</text>  
<line x1="268" y1="56" x2="268" y2="340" stroke="`#999999`" stroke-dasharray="4 4" />  
<line x1="488" y1="56" x2="488" y2="340" stroke="`#999999`" stroke-dasharray="4 4" />  
<line x1="190" y1="120" x2="620" y2="120" stroke="`#bbbbbb`" />  
<line x1="190" y1="210" x2="620" y2="210" stroke="`#bbbbbb`" />  
<line x1="190" y1="300" x2="620" y2="300" stroke="`#bbbbbb`" />  
<text x="10" y="116" font-size="13" fill="`#111111`">1. Surprise juice</text>  
<text x="10" y="134" font-size="12" fill="`#555555`">(no light)</text>  
<text x="10" y="206" font-size="13" fill="`#111111`">2. Trained: light, juice</text>  
<text x="10" y="296" font-size="13" fill="`#111111`">3. Trained: light,</text>  
<text x="10" y="314" font-size="13" fill="`#111111`">juice withheld</text>  
<path d="M190 120 L478 120 L486 70 L498 70 L508 120 L620 120" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<path d="M190 210 L258 210 L266 160 L278 160 L288 210 L620 210" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<path d="M190 300 L258 300 L266 250 L278 250 L288 300 L478 300 L488 322 L518 322 L528 300 L620 300" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<text x="508" y="85" font-size="12" fill="`#111111`">burst</text>  
<text x="508" y="195" font-size="12" fill="`#111111`">no change</text>  
<text x="528" y="325" font-size="12" fill="`#111111`">dip</text>  
<text x="190" y="362" font-size="12" fill="`#555555`">Grey line = baseline. Simplified sketch, not measured data.</text>  
</svg>

Compare rows 1 and 2. The juice is the same, but the response at juice time differs. A simple "pleasure meter" cannot explain that.

#### Why subtraction?

We want one number that says how wrong the expectation was. **Expected reward** is what you predicted. **Received reward** is what actually arrived.

| The number should be | When |
| --- | --- |
| Zero | Things go as predicted |
| Positive | Things go better than predicted |
| Negative | Things go worse than predicted |
| Larger in size | The prediction was further off |

Subtraction does all four. This number is the **reward prediction error**:

$$
\text{error} = \text{received} - \text{expected}
$$

A positive error matches a burst, zero matches no change, and a negative error matches a dip.

#### Why move only part of the way?

An error is useful if it improves the next prediction. One outcome might be a fluke, so the model moves the expectation only a **fraction** of the way toward what happened:

$$
\text{new expectation} = \text{old expectation} + \text{fraction} \times \text{error}
$$

The fraction lies between 0 and 1. At 0 you never learn. At 1 you jump to the latest outcome and chase every lucky hit. In between, the new expectation lands between the old one and the latest result.

This is a feedback loop: each correction changes the size of the next error. "Teaching signal" means that the error tells a learner which way, and how far, to correct. This unit does not cover how brain tissue carries out that correction.

#### Why the burst shifts to the cue

Apply the same subtraction to **news**. Let $V$ be the reward that the light has come to predict.

- **When the light appears:** it arrives at an unpredictable time, so just before it you expected about 0. The light raises your outlook to $V$. Error $= V - 0$.
- **When juice is due:** now you expect $V$. Error $= \text{received} - V$.

At first the light predicts nothing ($V = 0$), so all the surprise is at the juice. As $V$ grows, the error at the light grows and the error at the juice shrinks. This is the **signal shift to the predicting cue**.

```mermaid
flowchart TD
    A["Start with V, the reward the light predicts"] --> B["Light appears: error = V minus 0"]
    B --> C["Juice time: error = received minus V"]
    C --> D{"Sign of juice-time error?"}
    D -->|Positive| E["Burst"]
    D -->|Zero| F["No change"]
    D -->|Negative| G["Dip"]
    E --> H["New V = V + fraction × error"]
    F --> H
    G --> H
    H -->|Next trial| A
```

Only the juice-time error updates $V$, because what follows the light is what tests the light's prediction.

#### Worked example: learning from scratch

A light is followed by 10 drops of juice. The starting value is $V = 0$, and the learning fraction is 0.5.

**Trial 1**

1. Light: $0 - 0 = 0$. *Why: the light means nothing yet.*
2. Juice: $10 - 0 = +10$, a large burst. *Why: the juice is a complete surprise.*
3. Update: $0 + 0.5 \times 10 = 5$. *Why: move halfway toward what happened.*

**Trial 2**

1. Light: $5 - 0 = +5$. *Why: the light now promises something.*
2. Juice: $10 - 5 = +5$. *Why: half the juice was already expected.*
3. Update: $5 + 0.5 \times 5 = 7.5$.

| Trial | $V$ before | Error at light | Error at juice | $V$ after |
| --- | --- | --- | --- | --- |
| 1 | 0 | 0 | +10 | 5 |
| 2 | 5 | +5 | +5 | 7.5 |
| 3 | 7.5 | +7.5 | +2.5 | 8.75 |
| 4 | 8.75 | +8.75 | +1.25 | 9.375 |
| Much later | about 10 | about +10 | about 0 | about 10 |
| Then juice withheld | 10 | +10 | **−10** | 5 |

When the juice arrives, the two errors add to 10 on every trial. In this model, the surprise is divided differently between light and juice as learning proceeds.

The numbers are in "drops of juice," not spikes. Use them to predict direction and rough relative size, not exact firing rates.

### Faded Example

The monkey has fully learned that the light means 10 drops ($V = 10$). From now on it gets only **6 drops** every time. The learning fraction is 0.5.

> [!question] Fill in the blanks
>
| Trial | $V$ before | Error at light | Error at juice | $V$ after |
| --- | --- | --- | --- | --- |
| A | 10 | +10 | 6 − 10 = −4 | 10 + 0.5 × (−4) = 8 |
| B | 8 | ___ | ___ | ___ |
| C | ___ | ___ | ___ | ___ |
>
> Then explain: is 6 drops of juice "good news" to these neurons?

> [!check]- Answer & Why
>
| Trial | $V$ before | Error at light | Error at juice | $V$ after |
| --- | --- | --- | --- | --- |
| B | 8 | +8 | −2 | 7 |
| C | 7 | +7 | −1 | 6.5 |
>
> **Why:** the light's error equals the current $V$, and the juice error is $6 - V$. Six drops is still juice, yet the model predicts a **dip** at delivery because it is less than expected. The dips shrink as the expectation moves toward 6.

### Boundary Conditions & Failure Modes

#### Chance rewards

Suppose the light is followed by 10 drops in about 500 of every 1,000 trials and by nothing in the rest. A settled expectation sits around 5. Delivery then gives about +5 and omission about −5, which averages near zero over many trials.

$V$ keeps wobbling because each outcome moves it. A small fraction wobbles less but adapts more slowly to a real change. Recordings broadly fit this pattern: cues that predicted juice more often drew larger bursts, and the juice itself then drew smaller ones.

#### Where the simple model breaks or needs care

| Situation | Why care is needed |
| --- | --- |
| Large negative errors | A firing rate cannot fall below zero, so a dip has less room than a burst |
| The cue is itself predicted by an earlier signal | The surprise moves to the earliest unpredicted signal that reliably predicts reward |
| The cue is unreliable or goes unnoticed | Little or no prediction attaches to it |
| Reward comes early or late | These formulas have no clock, so they cannot fully describe timing surprises |
| "This is all dopamine does" | The rule describes a common pattern in many dopamine neurons, not every role of dopamine |

#### Back to the broken headline

*"The brain's pleasure centre lit up on fMRI, showing a dopamine rush from chocolate."*

| Claim | Problem |
| --- | --- |
| "fMRI showed dopamine" | fMRI measures the BOLD blood-flow signal, not dopamine |
| "Neurons there fired more" | BOLD is not a direct count of output spikes and also reflects input and local processing |
| "This is the pleasure centre" | A region can serve several functions and works within a network |
| "The activation proves pleasure" | This is reverse inference: the same activation can occur for other reasons |
| "Tastier means more dopamine" | For the brief signal in this unit, expectation matters too |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: three surprises  
> A monkey currently expects 8 drops after a light ($V = 8$). The learning fraction is 0.5. On three trials in a row it receives **12**, then **0**, then **8** drops.
>
> For each trial, give the error at the light, the error at the juice and the new $V$. Why does the third trial differ from an ordinary, fully expected 8-drop reward?

> [!check]- Answer & Why
>
| Trial | $V$ before | Error at light | Error at juice | $V$ after |
| --- | --- | --- | --- | --- |
| 1 | 8 | +8 (burst) | 12 − 8 = +4 (burst) | 10 |
| 2 | 10 | +10 (burst) | 0 − 10 = −10 (dip) | 5 |
| 3 | 5 | +5 (burst) | 8 − 5 = +3 (burst) | 6.5 |
>
> **Why:** the omission in trial 2 lowered the expectation to 5. The same 8 drops that once matched expectation are now better than predicted, so they produce a burst.

> [!question] Transfer 1: a signal before the signal  
> After light-then-juice is well learned, a bell starts sounding at unpredictable times, always shortly before the light. What happens on the first bell trial, and after much training? What if the juice is then withheld?

> [!check]- Answer & Why  
> **First trial:** the bell means nothing yet, so there is no error at the bell. The light still produces a burst and the expected juice produces little change.
>
> **After training:** the burst is at the bell. The light and juice are both predicted, so they produce little or no change.
>
> **Juice withheld:** burst at the bell, no change at the light, dip when juice was due. **Why:** each moment is judged against what was expected just before it. (A full calculation would need an extra learned value for the bell, but the logic is the same.)

> [!question] Transfer 2: a new headline  
> *"Your phone's buzz gives a bigger dopamine hit than the message, proving you enjoy alerts more than friends."* The article reports no dopamine measurement. Judge both parts.

> [!check]- Answer & Why  
> **First part: plausible but unproven.** If a buzz arrives unpredictably and reliably signals something rewarding, the model allows a burst at the buzz and a smaller one at an expected message. Messages vary, though, and an unexpectedly good one could still produce a positive error. Without a measurement, none of this is shown for these people.
>
> **Second part: not supported.** A burst at a cue is not a reading of enjoyment. It can reflect a change in expected reward. The claimed-mechanism check and the gap between wanting and liking both block the leap to "enjoy more."

### Retention Anchors

**Decision triggers**

- Someone says "dopamine hit": ask **"compared with what expectation?"**
- A cue predicts a reward: check **two moments**, the cue and the reward.
- A headline shows a brain scan: ask **what was actually measured**.

**Invariants**

- $\text{error} = \text{received} - \text{expected}$
- $\text{new expectation} = \text{old} + \text{fraction} \times \text{error}$
- Better than expected: burst. As expected: no change. Worse: dip.

**Common error traps**

- "Nicer reward, bigger burst": a large expected reward can produce less than a small surprise.
- "No burst, so no pleasure": a fully predicted treat can still be liked.
- "The burst travels to the cue, so the reward stops mattering": a bigger, smaller or missing reward still produces an error.
- "A scan lit up, so dopamine neurons fired": BOLD measures neither.

**Next Steps:** continue to ch07.it03, *Reward Loops: Where Dopamine Meets Plasticity*.
