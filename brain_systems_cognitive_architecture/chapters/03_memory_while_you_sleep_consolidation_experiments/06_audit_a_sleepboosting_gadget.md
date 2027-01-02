## Audit a Sleep-Boosting Gadget

### Advance Organizer

**Goal:** Take a sleep product you have never seen and judge two things separately: *could* it work, and does it work *as much as promised*?

**Use this procedure when** an ad, headline or app says that something done during sleep will improve memory, learning or focus.

**What you already have:**

- **Cued reactivation (ch03.it03):** Sounds linked to learning, then replayed quietly in deep sleep, can favor the cued memories.
- **Sleep loss and rival accounts (ch03.it05):** A memory difference after sleep can have more than one explanation, so always ask what was compared with what.

**Two new tools:**

- **Promised versus demonstrated effect size.** An *effect size* is how big a difference is. Compare the size the seller promises with the size a fair test found, in the same units.
- **Plausible-but-unproven verdict.** The idea fits what we know about the sleeping brain, but the claimed benefit has not been shown.

> [!question] Entry Prediction  
> A made-up headband, *LullaLoop*, says: **"Gentle sounds timed to your deep-sleep brain waves. Double your memory! Based on real neuroscience."**
>
> A real lab experiment did find that timed sounds helped overnight memory for word pairs. Suppose people recalled 69 pairs in the morning after a quiet night. How many would you expect after a night with sounds? Write down a number, and say whether the ad is justified.

> [!check]- Answer & Why  
> In the best-known early experiment, the answer was about **78**, not 138. The tempting shortcut is "the science is real, so the benefit is real." That skips a step: evidence that something has *an* effect says nothing yet about *how big* the effect is, or whether *this headband* produces it.

### Why the Audit Works

An ad usually packs several claims into one sentence. Behind "double your memory" is a chain:

sound plays → you stay asleep → it lands at the right moment → deep-sleep activity changes → more is remembered → *twice* as much is remembered

Each early link can be true while the last one is false. So you check the links in order.

| Check | Ask | Warning sign |
| --- | --- | --- |
| **1. Route** | Does the mechanism fit sleep physiology (right sleep stage, right timing, right kind of memory)? | "Learn a new subject from zero while you sleep" |
| **2. Test** | Was *this product* tested against a fair comparison? | Only other people's lab studies are cited |
| **3. Size** | How does the promised size compare with the measured size? | "Double," "3×," or no number at all |
| **4. Scope** | Who was tested, on what memory, how long after, and did it repeat? | A few young adults, one night, one task |

```mermaid
flowchart TD
    A["Claim: this product boosts memory"] --> B{"1. Route fits sleep physiology?"}
    B -- No --> V1["Implausible on current knowledge"]
    B -- Yes --> C{"2. This product fairly tested?"}
    C -- No --> V2["Plausible but unproven"]
    C -- Yes --> D{"3. Measured size near the promise?"}
    D -- No --> V3["Promise overstated: report the measured size"]
    D -- Yes --> E{"4. Repeated, in people and tasks like yours?"}
    E -- No --> V4["Supported only narrowly"]
    E -- Yes --> V5["Supported"]
```

Even if a product stops at check 2, still run check 3 on the study it cites. That tells you the most the ad could reasonably be borrowing.

### Worked Example: LullaLoop, "Double Your Memory"

#### Check 1: Route

Deep slow-wave sleep is a time when memory consolidation and neural replay occur. The cited method uses EEG to detect each slow brain wave and plays a brief click during its rising, active part.

In a 2013 experiment, clicks that were out of step with the slow waves did nothing for memory. [eurekalert](https://www.eurekalert.org/news-releases/488308)

**Why this matters:** That comparison shows timing is important, which is harder to explain away than "sound versus silence." **The route passes.**

#### Check 2: Test

The ad cites the *principle*, not a trial of LullaLoop. A headband must pick up slow waves with its own sensors, in a bedroom, and play sounds without waking you.

**Why this matters:** If any of those steps fails, the chain breaks, even though the lab result stays true. **For this product: unproven.**

#### Check 3: Size

Here are the numbers behind the cited experiment. The team ran 11 adults through one night with sounds and one night without. Before bed, volunteers worked on a list of 120 word pairs and could recall about 56. They were shown the correct answers during that test, so scores could rise by morning. They rose by about 22 pairs after sounds and 13 after quiet. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3679648)[wcas.northwestern.edu](https://faculty.wcas.northwestern.edu/paller/Neuron2013Preview.pdf)

Assuming both nights started near 56:

- Quiet night: $56 + 13 = 69$ pairs
- Sound night: $56 + 22 = 78$ pairs
- Extra memory: $(78 - 69) \div 69 \approx 13\%$
- "Double your memory" would need: $2 \times 69 = 138$ pairs, from a list of only 120

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 250" role="img" font-family="sans-serif" font-size="14">  
<title>Promised versus demonstrated recall (svg_diagram)</title>  
<desc>Quiet night about 69 word pairs, sound night about 78, doubling would need 138, but the list has only 120.</desc>  
<rect x="0" y="0" width="680" height="250" fill="`#ffffff`" />  
<text x="20" y="24" fill="`#111111`" font-weight="bold">Morning recall in word pairs (svg_diagram)</text>  
<text x="180" y="72" text-anchor="end" fill="`#111111`">Quiet night</text>  
<rect x="190" y="54" width="207" height="28" fill="`#8a8f98`" />  
<text x="405" y="73" fill="`#111111`">≈69</text>  
<text x="180" y="122" text-anchor="end" fill="`#111111`">Timed sounds</text>  
<rect x="190" y="104" width="234" height="28" fill="`#2f6fb0`" />  
<text x="432" y="123" fill="`#111111`">≈78 (demonstrated)</text>  
<text x="180" y="172" text-anchor="end" fill="`#111111`">"Double" needs</text>  
<rect x="190" y="154" width="414" height="28" fill="none" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="612" y="173" fill="`#c0392b`">≈138</text>  
<line x1="550" y1="42" x2="550" y2="200" stroke="`#111111`" stroke-width="2" />  
<text x="550" y="220" text-anchor="middle" fill="`#111111`">120 = the whole list</text>  
<line x1="190" y1="42" x2="190" y2="200" stroke="`#111111`" />  
<text x="190" y="220" text-anchor="middle" fill="`#111111`">0</text>  
</svg>

**Why this matters:** The overnight *gain* did nearly double (22 versus 13). Total *memory* did not. Always ask, "Double of what?"

#### Check 4: Scope

The experiment had 11 adults, one kind of material and a next-morning test. Recall noise and lucky hits (ch00.it07): small studies can land high by chance.

Later evidence is mixed:

- A 2023 pooled analysis (a study that combines many studies) covered word-pair experiments and found that reported benefits shrank year after year. [Inference] Early luck is one possible reason, but the analysis did not establish the cause. [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12713896/)
- Another pooled analysis saw a benefit for declarative memory (facts and events) in young adults, but nothing reliable in people over 35. [pubmed](https://www.pubmed.gov/34850995/)
- One experiment strengthened the slow waves yet found no gain in overnight memory. [eprints.whiterose.ac.uk](https://eprints.whiterose.ac.uk/id/eprint/175514/1/Harrington_et_al._Manuscript_R1_CLEAN.docx)

#### Verdict and rewrite (ch02.it07)

**Route plausible. Product unproven. "Double" unsupported.**

> *Broken:* "Headband doubles your memory."
>
> *Repaired:* "Timed sounds helped word-pair memory modestly in some lab studies of young adults; results are mixed, and this headband has not been shown to work."

### Faded Example: The Cue App

*The product and its trial are invented for practice.*

**Claim:** "Our app replays your study sounds during deep sleep. Remember **50% more** Spanish vocabulary!"

**The company's trial:** 200 people learned 40 words, each paired with a sound. They were randomly assigned to hear those sounds in deep sleep or to sleep in silence. In the morning, the silence group averaged 20 words and the app group 22. A second trial found about the same.

**Check 1: Route (done for you).** This is targeted memory reactivation. It can plausibly strengthen words *already studied*. It gives no reason to expect learning of words never studied. **Passes, for studied words.**

**Check 2: Test (half done).** The product itself was tested, with random assignment. That is a real strength.

> [!question] Fill in the rest  
> **A.** What can the silence comparison *not* tell you?  
> **B.** Check 3: How many words would the promise require? What percentage gain was measured?  
> **C.** Check 4 and verdict: Write one honest headline.

> [!check]- Answer & Why  
> **A.** It cannot show that the *matching* cues did the work. Any sound during sleep differs from silence. You need a cue-specificity control, such as unrelated sounds, or cueing only half the words and comparing them with the other half.
>
> **B.** The promise needs $20 \times 1.5 = 30$ words. The trial found 22, which is $(22-20) \div 20 = 10\%$ more. That is one fifth of the promised gain.
>
> **C.** "In two trials, a sleep-cue app added about 2 words out of 40 the next morning; it did not deliver 50%, and whether the specific cues caused the gain is untested." The small size fits wider research: a pooled analysis of 91 experiments found that cueing in non-dreaming sleep helps, with a small to moderate effect overall. Longer-term benefit was not measured here. [psychology.hku.hk](https://www.psychology.hku.hk/scnlab/files/publications/2020/Hu%20et%20al.,%202020,%20Psychological%20Bulletin.pdf)[pubmed](https://www.pubmed.gov/32027149/)

### Boundary Conditions & Failure Modes

| Where the audit can go wrong | What to do |
| --- | --- |
| **No number in the promise** ("supercharge your brain") | Ask what would be counted. With nothing to count, there is no size to verify. |
| **Brain waves offered as proof** | Bigger slow waves are not more remembered words. That is a claim-measurement gap. |
| **Gain ratio sold as memory ratio** | Rebuild the totals, as in check 3. |
| **Sounds disturb sleep** | Check for harm as well as benefit. Poor sleep can impair next-day learning. |
| **"Unproven" read as "false"** | Unproven means the evidence has not settled it. A fair product trial could change the verdict. |
| **"Implausible" read as "impossible"** | It means the claim conflicts with current knowledge. Strong new evidence could revise that. |
| **Medical claims** ("protects against dementia") | A next-morning word test in healthy young adults cannot support this. It needs long trials in the relevant people. |

### Exit Check (Unassisted Problem & Transfer)

*Both cases are invented.*

> [!question] Problem 1: NapCap  
> "Timed sounds during your nap. **Boost recall 40%!**"
>
> The company tested NapCap on 12 students. Each had one nap with sounds and one without. It measured 15 outcomes (word recall, faces, finger tapping, mood and others). Only word recall favored the sounds: 33 versus 30 out of 50.
>
> Run all four checks and give a verdict.

> [!check]- Answer & Why  
> **Route:** Plausible, *if* the nap actually reaches deep slow-wave sleep and the sounds are timed correctly. Ask for the sleep recordings.
>
> **Test:** The product was tested, but on only 12 people, and with 15 outcomes. If each outcome has a 5% false-alarm chance and they are independent, the chance of at least one lucky hit is $1 - 0.95^{15} \approx 54\%$.
>
> **Size:** The promise needs $30 \times 1.4 = 42$ words. The trial found 33, a 10% gain.
>
> **Scope:** Students, one nap, no repeat.
>
> **Verdict:** Plausible but unproven, and "40%" is unsupported. Even the 10% could easily be noise, so don't treat it as the product's true size.

> [!question] Problem 2 (transfer): The Rain Pillow  
> "Brain scans prove our rain-sound pillow fires up your memory center. **Top your exams!**"
>
> Evidence: 20 awake people lay in an fMRI scanner. The signal in the hippocampus was higher during rain sounds than during silence. The pillow plays rain all night, with no timing.
>
> What does this support?

> [!check]- Answer & Why  
> **Very little of the ad.**
>
> - **Wrong state:** The people were awake, so this says nothing direct about consolidation in sleep.
> - **Indirect measure:** fMRI tracks blood-flow changes, not spikes. The signal can reflect input and local processing as much as output firing.
> - **Reverse inference:** Hippocampus activity does not show that memory is being improved. The hippocampus also works with the cortex, not as a stand-alone "memory button."
> - **Missing outcome:** No memory test and no exam score was measured.
> - **Different method:** Nonstop rain is neither timed stimulation nor cueing of studied material, so those studies cannot be borrowed.
>
> **Verdict:** Rain might help some people sleep by covering disruptive noise. That route is **plausible but unproven** here. The evidence offered does not support better memory or grades.

### Retention Anchors

**Run in order: Route → Test → Size → Scope → Verdict.**

| When you see... | Think... |
| --- | --- |
| "Based on neuroscience" | Was *this product* tested? |
| "Doubles" or "3×" | Of what? Rebuild the totals. |
| A brain-wave or scan picture | Was memory itself measured? |
| One small, exciting study | Did it repeat, and did the size hold? |
| A sleep-learning promise | Strengthening studied material, or learning new material? |

**The rule that holds throughout:** a real mechanism, a real benefit and the *promised* benefit are three different things, and each needs its own evidence.
