## Unlikely but Unrecoverable

### Advance Organizer

This chapter is about risks that one generation hands to the next. In *A Warning That Must Outlast Our Language*, the danger was already there, and the problem was how to warn people far in the future. This unit steps back to the earlier choice: **should we create the danger at all?**

You already have one tool from *Counting Chances*: the **expected total**, which means multiplying each outcome by its chance and adding the results. From *Today's Safeguard, Tomorrow's Tool*, you also know that what we build for protection can outlive its purpose.

The problem now is a choice that usually turns out fine, but very rarely goes wrong in a way nobody can repair. Three new ideas help:

| New term | Plain meaning |
| --- | --- |
| **Rare catastrophic risk** | A small chance of a very large loss. This unit focuses on losses that are also hard or impossible to undo. |
| **Deep uncertainty** | We know something could happen, but have no trustworthy number for how likely it is. |
| **Precautionary reasoning** | Giving extra weight to preventing serious or irreversible harm, without waiting for full proof. |

> [!question] Entry Prediction  
> A plant disease is destroying rice in a province. A new soil microbe (a living thing too small to see) can stop it. Once released, it **cannot be recalled**. All numbers here are invented.
>
> - **Hold back:** 2,000 farm families lose their farms. Treat this as certain.
> - **Release:** Those farms are saved. But there is a 1 in 1,000 chance the microbe permanently ruins the region's soil, costing 500,000 families their living, many of them not yet born.
>
> What would you choose? Would your answer change if nobody could say whether the chance was 1 in 1,000?

> [!check]- Answer & Why  
> There is no answer that arithmetic alone can force. The expected total favors release: an average loss of 500 families against 2,000. Precaution leans toward holding back, or finding a safer route, because the rare outcome is huge and permanent. The second question matters because without a chance, the figure of 500 disappears. Notice what you gave up with your choice. That loss is the moral remainder.

---

### Intuition to Formalism

#### Concrete: a worked example

**Step 1. List the options, including doing nothing.** Here they are release and hold back. *Why:* holding back has results too, so it needs its own row.

**Step 2. Compute the expected loss.**

$$
\text{Release: } \tfrac{1}{1000} \times 500{,}000 = 500 \text{ families}
$$

$$
\text{Hold back: } 1 \times 2{,}000 = 2{,}000 \text{ families}
$$

*Why:* this counts both how bad each outcome is and how often it happens. It favors release.

**Step 3. Look inside the average.** Imagine 1,000 identical provinces making the same choice.

| Choice | 999 provinces | 1 province | Total families lost |
| --- | --- | --- | --- |
| Release | lose 0 each | loses 500,000, permanently | 500,000 |
| Hold back | lose 2,000 each | loses 2,000 | 2,000,000 |

*Why:* the table shows both sides. Release loses far fewer families overall. But this province makes the choice once, and if it is the unlucky one, it gets no second try.

**Step 4. Name who pays for each choice.** Holding back places a near-certain loss on 2,000 living families. Releasing places a rare, enormous loss on a whole region, including future people who had no say.

#### Representational: now remove the number

Suppose scientists cannot agree on the chance. It might be 1 in a million or 1 in 50. That is deep uncertainty.

You cannot compute an expected loss, but you can find the **flip point**, the chance at which both options have the same expected loss:

$$
\frac{2{,}000}{500{,}000} = \frac{4}{1{,}000}
$$

Below 4 in 1,000, the expected total favors release. Above it, the expected total favors holding back. So the useful question becomes: **can we honestly show the chance is below 4 in 1,000?**

#### Abstract: the invariant rule

Expected totals and precaution tend to **split** when all of these hold:

1. One option has a believable path to a catastrophic loss that cannot be undone.
2. The chance of that loss is small or unknown.
3. The other options carry no comparable danger.
4. The expected total, using the best available chance, favors the dangerous option.

If the chance is unknown, item 4 cannot be checked. The expected total then gives no verdict unless someone assumes a number, while precaution still gives advice.

```mermaid
flowchart TD
    A["Believable path to a very large loss that cannot be undone?"]
    A -->|No| B["Precaution not triggered: weigh options the ordinary way"]
    A -->|Yes| C["Do all other options carry a comparable danger?"]
    C -->|Yes| D["Precaution points both ways: cannot settle it alone"]
    C -->|No| E["Is there a trustworthy chance?"]
    E -->|No| F["No expected total: precaution says avoid or limit the danger"]
    E -->|Yes| G["Does the expected total also favor the safer option?"]
    G -->|Yes| H["They agree"]
    G -->|No| I["They split"]
```

Precaution comes in different strengths. A moderate, well-known version is Principle 15 of the 1992 Rio Declaration, an international statement on environment and development. It says that where serious or irreversible damage threatens, incomplete scientific certainty should not justify delaying cost-effective preventive measures. A much stronger version says: do nothing until it is proven safe. These are different rules, so always ask which one a speaker means. [cbd](https://www.cbd.int/doc/ref/rio-declaration.shtml)

---

### First-Principles Mechanism & Misconceptions

#### Why the two methods can disagree

An expected total puts every outcome into one average. A very large gain spread over many good cases can outweigh one ruined case.

Precaution resists this for irreversible losses, for two reasons:

- **No correction.** After a recoverable mistake, we can learn and repair. After an unrecoverable one, we cannot.
- **No consent.** Future people inherit the result but cannot take part in the choice.

Whether these reasons deserve *extra* weight is a **value claim**. Two councillors may both accept "1 in 1,000" and still disagree, which is a value disagreement. If one says 1 in 1,000 and the other 1 in 100,000, they also have a factual disagreement. More research may settle the second, but it cannot by itself settle the first.

Your earlier work on discounting matters here too. A discount rate with pure time preference shrinks the present value of losses far in the future. That can make a distant catastrophe look small before the comparison even starts.

#### Add a third option

Precaution need not mean "never." The option set can include a sealed greenhouse trial, a small release that can still be cleaned up, or continued monitoring. The response should be **proportionate**, meaning sized to the danger.

> [!question] Faded Example: finish the calculation  
> A 3-year sealed trial is possible. While waiting, 600 families lose their farms. Assume the trial passes, the other 1,400 farms are then saved, and the chance of catastrophe on release is now 1 in 10,000.
>
> 1. Options: release now, hold back, trial then release.
> 2. Expected loss for release now is 500, and for holding back is 2,000.
> 3. Expected loss for trial then release is **____**.
> 4. The expected total favors **____**.
> 5. A precautionary person might still choose **____**, and the price is paid by **____**.

> [!check]- Answer & Why  
> Step 3: $600 + \frac{1}{10{,}000} \times 500{,}000 = 650$.
>
> Step 4: Release now, since 500 is lower than 650.
>
> Step 5: The trial. It makes the catastrophe ten times less likely. The price is paid by the 600 families who lose farms while others wait for reassurance. A decision-maker who chooses the trial should say this openly and consider compensating them.

#### Misconception 1: "No proof of harm means it is safe to proceed"

**Predict:** A company says, "No study shows our microbe damages soil." What is missing?

**Refute:** The unstated premise is "if it did damage soil, a study would have shown it." That fails if nobody ran a study, or if damage takes 20 years and the study lasted one. "We looked carefully and found nothing" is evidence. "We did not look" is not.

**Repair:** Ask, **"Would our checks have caught the harm if it were there?"** The answer also has a limit: a mere scary story should not block everything. Precaution needs a believable chain of causes.

#### Misconception 2: "Holding back is automatically the risk-free option"

**Predict:** A country shuts down a feared technology. Has its risk gone to zero?

**Refute:** After the 2011 Fukushima accident, Japan stopped nuclear power production. A study by Neidell, Uchida and Veronesi found that fossil fuels replaced it, electricity prices rose, people used less energy, and more of them died during very cold weather. Their 2019 working version estimated that these extra deaths exceeded those from the accident itself. [nber](https://www.nber.org/papers/w26395.bib)[iza](https://www.iza.org/index.php/publications/dp12687/1/citations/bibtex)

This is one study's estimate. It measures a cost of stopping, not the size of the future accidents that stopping may have prevented. So it does not prove the shutdown was wrong. It does show that stopping was not free.

**Repair:** Fill in **both columns**: what could go wrong if we act, and what will or could go wrong if we do not. Doing harm and allowing it may differ morally, but that difference does not erase the allowed loss.

The legal scholar Cass Sunstein presses this further. He argues that strong precaution can paralyze, because every step, including doing nothing, can create some risk. A rule saying "be careful" therefore cannot resolve a value conflict when there is danger on both sides. [hls.harvard.edu](https://hls.harvard.edu/bibliography/beyond-the-precautionary-principle)

#### Good intentions can still tilt the decision

`[Inference]` An official may be blamed loudly for harm caused by approving something, but hardly at all for harm caused by refusing it. That incentive can push a sincere official to delay too long. In the other direction, a company that gains now may be tempted by motivated reasoning to call a distant risk negligible. In both cases, ask who is accountable for the loss nobody sees.

---

### Contrasting Cases

| Case | What differs | Result | Why |
| --- | --- | --- | --- |
| **A. Rice microbe**, chance 1 in 1,000 | The starting case | **Split** | Average loss favors release; permanent catastrophe favors caution |
| **B. Same microbe**, chance 1 in 10 | Only the chance | **Agree: hold back** | Expected loss is 50,000, far above 2,000 |
| **C. New school canteen menu**, reaction unknown | Small and easy to reverse | **Not an example** | Being new or uncertain is not enough to trigger precaution |
| **D. City-wide face scanning** against a rare, devastating attack | The protection has its own lasting danger | **Precaution points both ways** | An attack cannot be undone, and function creep and power asymmetry may be very hard to reverse |

Case D connects to *Today's Safeguard, Tomorrow's Tool*. Calling something "a precaution" does not remove it from scrutiny. Ask who controls it, who can misuse it later, and whether it can actually be switched off and dismantled.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why can a choice with the smaller expected loss still be opposed on precautionary grounds? What does that opposition cost?

> [!check]- Answer & Why  
> The average can hide a rare loss that is huge and permanent, often falling on people who had no say. Precaution gives that feature extra weight. The cost is whatever the safer route gives up: benefits lost or delayed, or new dangers, borne by particular people. A complete answer names them.

> [!question] 2. Discrimination  
> A dam upgrade has a known chance of 2 in 1,000 of a failure that permanently destroys the homes of 60,000 families. Refusing the upgrade will certainly cost 300 families their homes and carries no comparable danger. Do the two methods split?

> [!check]- Answer & Why  
> Yes, assuming the failure path is believable. The expected loss from upgrading is $\frac{2}{1{,}000} \times 60{,}000 = 120$ families, below 300, so the expected total favors the upgrade. Precaution leans against it because the failure is catastrophic and permanent. The flip point is $\frac{300}{60{,}000} = \frac{5}{1{,}000}$. A known chance does not remove the reason for precaution. It only removes the deep uncertainty.

> [!question] 3. Novel transfer  
> A water agency wants to inject a new sealing chemical underground to stop a leaking reservoir. It might permanently poison the groundwater, and experts cannot estimate the chance. Without it, 30,000 households face water shortages every dry season. A director says, "No test has found a problem, so go ahead." A critic says, "Do nothing, and nobody can be harmed." Respond to both, then propose a next step.

> [!check]- Answer & Why  
> **To the director:** ask what was tested, for how long, and whether those tests could detect slow poisoning. A lack of findings is only as strong as the search.
>
> **To the critic:** doing nothing leaves 30,000 households short of water. Those with the least money to buy water may suffer most.
>
> **Next step:** widen the option set. Repair the leak by ordinary methods, test in a sealed sample of rock and water, monitor nearby wells, and supply water to affected households meanwhile. Say who pays for the delay, who can stop the project, and what result would stop it. Another sensible plan can pass if it does these things. A one-word "yes" or "no" does not.

> [!question] 4. Spiral link  
> The agency installs permanent sensors to watch the groundwater. They also record how much water each household draws. What should you ask before calling this a safe precaution?

> [!check]- Answer & Why  
> Ask whether household records are needed at all to detect poisoning, who can see them, and whether they could later be used to fine or cut off households. This is function creep. Limit the data to the safety purpose and set rules for deleting it. A precaution can protect future people while placing a new burden on present ones.

---

### Retention Anchors

**Primitives**

- **Rare catastrophic risk:** small chance, very large loss; watch especially for permanence.
- **Deep uncertainty:** no trustworthy chance, so no settled expected total.
- **Precautionary reasoning:** serious, irreversible threats can justify action before full proof.

**Causal edges**

- Averaging lets many good outcomes offset one ruin → methods can split.
- Unknown chance → find the flip point and ask what evidence could place you on either side.
- Precaution delays or blocks a benefit → particular people pay.
- Danger on every side → precaution alone cannot decide.

**Refuted misconceptions**

- No proof of harm ≠ evidence of safety.
- Holding back ≠ zero risk.
- A shared fact about the chance ≠ agreement about what to do.

**One-line test:** *What cannot be undone, how good is our knowledge of the chance, and who pays if we wait?*
