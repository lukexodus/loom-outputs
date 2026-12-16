## Testing Models: Predictions and Controls

### Advance Organizer

Biology 02 will make many claims about things too small to watch directly, such as which molecule carries heredity and how it gets copied. You need a way to decide which explanation to believe.

This unit gives you that tool. The next unit, on how we know what carries heredity, depends on it.

| Term | Plain meaning |
| --- | --- |
| **Hypothesis** | A proposed explanation that could turn out to be wrong |
| **Model** | A simplified account of how something works, from which hypotheses and predictions follow |
| **Prediction** | What you should observe in a particular test *if* the hypothesis is true |
| **Broth** | Liquid food for growing bacteria |
| **Sterile** | Containing no living cells |

A clear broth that turns **cloudy** tells you the bacteria have multiplied, because many cells scatter light.

> [!question] Entry Prediction  
> Bacteria sit in a basic broth and do not grow. You add the amino acid histidine. By the next day the tube is cloudy. A friend says, "That proves these bacteria needed histidine."
>
> Do you agree? Write down at least one other explanation before opening the answer.

> [!check]- Answer & Why  
> The result fits your friend's idea but does not prove it. The bacteria might only have needed more time. The histidine liquid might have carried in different microbes. Both rivals also produce a cloudy tube, so this one tube cannot choose between the three explanations.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A failing program

A program reads symbols from left to right and looks each one up in this table. You cannot see its code.

| Symbol | Output |
| --- | --- |
| A | sun |
| B | rain |

The input `A B a B` makes it crash (stop with an error). You have two hypotheses:

- **H-case:** it crashes on a lowercase letter.
- **H-length:** it crashes on inputs longer than 3 symbols.

The failing input has a lowercase letter **and** 4 symbols, so the crash fits both.

**Worked trace under H-case:**

| Position | Symbol | Lookup | Program state |
| --- | --- | --- | --- |
| 1 | A | sun | continues |
| 2 | B | rain | continues |
| 3 | a | no entry for lowercase `a` | crashes |
| 4 | B | never reached | stopped |

Under H-length, the program would instead refuse the input because it contains a fourth symbol.

**Choosing a test.** A useful test is one where the two hypotheses disagree.

| New input | Change from `A B a B` | H-case predicts | H-length predicts | Useful? |
| --- | --- | --- | --- | --- |
| `A B A B` | third letter's case only | runs | crashes | Yes |
| `A B a` | last symbol removed only | crashes | runs | Yes |
| `A B A` | case **and** length | runs | runs | No |

Suppose you run `A B A B` and it runs. H-length predicted a crash, so it is ruled out. H-case survives.

The third row shows the danger of changing two things. The program starts working, but you cannot tell which change did it.

#### Step 2: The same logic with bacteria (worked example)

**1. List the rival hypotheses.**

- **H-histidine:** the bacteria cannot grow because they lack histidine.
- **H-time:** they only needed more time.
- **H-contamination:** the histidine liquid carries in other microbes, and those cloud the tube.

**2. Pick what to change.** The question is about histidine, so histidine is what you deliberately vary.

**3. Build comparison tubes.** Each one is there to separate your idea from a rival.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 290" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Three-tube design: each neighboring pair differs in one thing (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="290" fill="`#ffffff`" />  
<g fill="`#eaf2f8`">  
<path d="M80 80 L80 140 A30 30 0 0 0 140 140 L140 80 Z" />  
<path d="M300 80 L300 140 A30 30 0 0 0 360 140 L360 80 Z" />  
<path d="M520 80 L520 140 A30 30 0 0 0 580 140 L580 80 Z" />  
</g>  
<g fill="none" stroke="`#222222`" stroke-width="2">  
<path d="M80 30 L80 140 A30 30 0 0 0 140 140 L140 30" />  
<path d="M300 30 L300 140 A30 30 0 0 0 360 140 L360 30" />  
<path d="M520 30 L520 140 A30 30 0 0 0 580 140 L580 30" />  
</g>  
<g fill="`#222222`">  
<circle cx="98" cy="110" r="3" /><circle cx="118" cy="130" r="3" /><circle cx="106" cy="150" r="3" />  
<circle cx="318" cy="110" r="3" /><circle cx="338" cy="130" r="3" /><circle cx="326" cy="150" r="3" />  
</g>  
<g fill="`#222222`" text-anchor="middle">  
<text x="110" y="20" font-weight="bold">Tube A</text>  
<text x="330" y="20" font-weight="bold">Tube B</text>  
<text x="550" y="20" font-weight="bold">Tube C</text>  
<text x="110" y="195">broth + bacteria</text>  
<text x="110" y="213">+ sterile water</text>  
<text x="330" y="195">broth + bacteria</text>  
<text x="330" y="213">+ histidine in water</text>  
<text x="550" y="195">broth, NO bacteria</text>  
<text x="550" y="213">+ histidine in water</text>  
<text x="220" y="263">A and B differ only in histidine</text>  
<text x="440" y="263">B and C differ only in bacteria</text>  
</g>  
<g fill="none" stroke="`#222222`" stroke-width="1.5">  
<path d="M115 230 L115 240 L322 240 L322 230" />  
<path d="M338 230 L338 240 L545 240 L545 230" />  
</g>  
<text x="330" y="282" text-anchor="middle" fill="`#222222`">All tubes: same total volume, temperature, and incubation time</text>  
</svg>

**4. Write predictions before looking.** Writing them first stops you from bending a hypothesis to fit whatever happens.

| Tube | H-histidine | H-time | H-contamination |
| --- | --- | --- | --- |
| A: water added | clear | **cloudy** | clear |
| B: histidine added | cloudy | cloudy | cloudy |
| C: no bacteria | clear | clear | **cloudy** |

**5. Read the results.** Suppose (illustrative results) A is clear, B is cloudy, and C is clear.

- A stayed clear despite the same waiting time, so **H-time is ruled out**.
- C stayed clear despite receiving the histidine liquid, so **H-contamination is ruled out**.
- **H-histidine survives** all three tubes.

Look at row B: all three hypotheses predicted the same thing. The tube that looked like the whole experiment separates nothing on its own.

#### Step 3: The abstract rule

| Role | Meaning | In the bacteria test |
| --- | --- | --- |
| **Manipulated variable** | The thing you deliberately change | Histidine present or absent |
| **Measured variable** | The outcome you observe | Clear or cloudy |
| **Held constant** | What you keep the same | Broth, volume, temperature, time |
| **Control** | A comparison condition that shows what happens without the proposed cause, or checks a rival explanation | Tubes A and C |

> **Rule:** A test separates two hypotheses only if they predict different results. A difference in outcome can be pinned on one variable only if the compared conditions differ in that variable alone.

#### Step 4: Faded example

A liquid extracted from sprouting seeds is mixed with starch, a polymer of sugar units. After an hour the starch is gone. **Iodine** turns blue-black when starch is present, so you use it to check.

- **H1:** a protein enzyme in the extract breaks down the starch.
- **H2:** starch breaks down by itself within an hour.
- **H3:** some non-protein substance in the extract, unharmed by boiling, breaks it down.

Boiling unfolds most enzymes, which destroys the shape their active sites need.

| Tube (1 hour, same temperature and volume) | H1 | H2 | H3 |
| --- | --- | --- | --- |
| 1: starch + extract | gone | gone | gone |
| 2: starch + water | ? | ? | ? |
| 3: starch + boiled, cooled extract | ? | ? | ? |

> [!question] Faded Step  
> Fill in the six blanks with "gone" or "remains." Then name the result pattern for tubes 2 and 3 that would leave only H1 standing.

> [!check]- Answer & Why
>
| Tube | H1 | H2 | H3 |
| --- | --- | --- | --- |
| 2: water | remains | gone | remains |
| 3: boiled extract | remains | gone | gone |
>
> Only H1 survives if starch **remains in both** tubes 2 and 3 (both turn blue-black with iodine).
>
> Tube 2 tests H2, because it removes the extract entirely. Tube 3 tests H3, because boiling should disable a typical enzyme but leave a heat-stable substance working.

---

### First-Principles Mechanism & Misconceptions

#### Why this works

A hypothesis says that some cause produces some effect. That commits it to saying what happens when the cause is present and when it is absent.

If two rival hypotheses expect the same result, seeing that result gives you no reason to prefer either one. If they expect different results, the outcome counts against at least one of them.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 330" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>How a test eliminates or retains a hypothesis (svg_diagram)</title>  
<rect x="0" y="0" width="540" height="330" fill="`#ffffff`" />  
<g fill="none" stroke="`#222222`" stroke-width="1.5">  
<rect x="160" y="10" width="200" height="40" />  
<rect x="160" y="80" width="200" height="40" />  
<rect x="160" y="150" width="200" height="40" />  
<rect x="20" y="240" width="220" height="60" />  
<rect x="280" y="240" width="220" height="60" />  
<path d="M260 50 L260 80" marker-end="url(#arr07)" />  
<path d="M260 120 L260 150" marker-end="url(#arr07)" />  
<path d="M260 190 L130 240" marker-end="url(#arr07)" />  
<path d="M260 190 L390 240" marker-end="url(#arr07)" />  
<path d="M500 270 L520 270 L520 30 L360 30" stroke-dasharray="5 4" marker-end="url(#arr07)" />  
</g>  
<g fill="`#222222`" text-anchor="middle">  
<text x="260" y="35">Rival hypotheses</text>  
<text x="260" y="105">Written predictions</text>  
<text x="260" y="175">Run test with controls</text>  
<text x="130" y="265">Result contradicts prediction:</text>  
<text x="130" y="285">ruled out, if the setup worked</text>  
<text x="390" y="265">Result matches prediction:</text>  
<text x="390" y="285">survives, not proven</text>  
<text x="440" y="20">try a new rival</text>  
</g>  
</svg>

#### Misconception 1: "A result that fits my hypothesis proves it"

**Predict.** Here is a fourth rival, **H-any-food:** adding *any* amino acid would let these bacteria grow. What does it predict for tubes A, B, and C?

> [!question] Predict  
> Write clear or cloudy for each tube.

> [!check]- Answer & Why  
> A clear, B cloudy, C clear. That is exactly what H-histidine predicts.

**Refute.** Your results matched H-histidine perfectly, and they matched a different explanation just as well. So the match cannot be proof.

**Repair.** Say "H-histidine survived these tests." Then look for a test where the survivors disagree.

> [!question] Repair  
> Design a tube D that separates H-histidine from H-any-food, and state both predictions.

> [!check]- Answer & Why  
> Tube D: the same broth and bacteria, plus a different amino acid, such as leucine, in the same volume of water. H-histidine predicts clear and H-any-food predicts cloudy. The new tube works because it is a case where the two hypotheses disagree.

#### Misconception 2: "A control is just a repeat of the experiment"

> [!question] Predict  
> You set up tube B five times and all five turn cloudy. Which of H-time, H-contamination, or H-histidine have you ruled out?

> [!check]- Answer & Why  
> None. All three predict that tube B turns cloudy, so five cloudy tubes fit all of them.

**Refute and repair.** A repeat (called a **replicate**) keeps the conditions the same. It shows whether a result is consistent or was a fluke. A control changes something specific so that you can see what causes the result. You usually need both: replicates of the test tube *and* replicates of each control.

#### Boundary conditions

- **The setup may be broken.** If every tube stays clear, perhaps the bacteria were dead. A **positive control**, such as the same bacteria in a nutrient-rich broth known to support them, shows that growth was possible. Without it, a "ruled out" verdict is shaky.
- **Chance affects outcomes.** A single tube can be accidentally contaminated. Use replicates, especially when the difference between conditions is small.
- **Two causes may be needed together.** If bacteria lack two nutrients, adding either one alone does nothing. You must also test both together. Changing one thing at a time from a single starting point can miss this.
- **One change can bring others with it.** Adding histidine also adds water. That is why tube A receives the same volume of water.

---

### Contrasting Cases

| Case | What changed | What can you conclude? |
| --- | --- | --- |
| **Good:** `A B a B` versus `A B A B` | Case of one letter | A different outcome can be traced to that case change |
| **Good:** water tube versus histidine tube | Histidine only | A difference in growth can be traced to the histidine addition |
| **Non-example:** old broth at 25 °C versus histidine broth at 37 °C | Histidine and temperature | Nothing about which one caused growth |
| **Non-example:** histidine tube versus a second histidine tube | Nothing | Whether the result repeats, but not what causes it |

The good cases concern software and living cells, yet share one structure: two conditions, one deliberate difference, and predictions stated in advance.

---

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a result predicted by every rival hypothesis cannot help you choose among them.

> [!check]- Answer & Why  
> Evidence separates hypotheses only when it is something one of them expects and another does not. If all expect the same result, seeing it leaves every one of them standing, and you have the same choice you had before the test.

> [!question] 2. Discrimination  
> Hypothesis: salt speeds up a certain enzyme. The test tube holds enzyme, starting material, and salt, at 25 °C for 5 minutes. Which is the right comparison, and what is wrong with each of the others?
>
> - (a) Enzyme, starting material, water in place of salt solution, 25 °C, 5 minutes
> - (b) A second copy of the test tube
> - (c) Enzyme, starting material, water, 37 °C, 5 minutes
> - (d) Starting material and salt, no enzyme, 25 °C, 5 minutes

> [!check]- Answer & Why  
> **(a)** is right because only the salt differs.
>
> (b) is a replicate, so it cannot show what salt does. (c) changes salt and temperature together. (d) is a useful extra control for a different rival, namely that salt converts the starting material without any enzyme, but it cannot show whether salt speeds up the enzyme.

> [!question] 3. Novel transfer  
> Yeast (a single-celled eukaryote) is stirred into warm sugar water, and bubbles appear.
>
> - **H1:** living yeast makes gas using the sugar.
> - **H2:** warm sugar water releases gas by itself.
> - **H3:** dry yeast releases trapped gas when wetted, with or without sugar.
>
> Design the tubes. Before "running" them, state which result would rule out each hypothesis.

> [!check]- Answer & Why  
> Use equal volumes, temperature, time, and amount of yeast wherever yeast is added. Include replicates.
>
| Tube | H1 | H2 | H3 |
| --- | --- | --- | --- |
| 1: sugar water + yeast | bubbles | bubbles | bubbles |
| 2: sugar water, no yeast | none | bubbles | none |
| 3: plain water + yeast | none | none | bubbles |
>
> - No bubbles in tube 2 rules out H2 as stated.
> - No bubbles in tube 3 rules out H3.
> - Bubbles in tube 3, or in tube 2, would count against sugar-dependent gas production by yeast being the *only* source. No bubbles in tube 1 would contradict H1, provided the yeast was shown to be alive.
>
> Tube 2 removes the yeast and tube 3 removes the sugar, one change each from tube 1. A further tube with boiled yeast in sugar water would test whether the yeast must be alive.

> [!question] 4. Boundary  
> Your results are bubbles, none, none for tubes 1 to 3. A classmate writes, "We proved living yeast makes the gas." Rewrite the sentence accurately.

> [!check]- Answer & Why  
> "H1 survived these tests, while H2 and H3 did not." The word "living" has not been tested yet: something in dead yeast that acts on sugar would give the same three results. A boiled-yeast tube would separate these two ideas, although a surviving hypothesis would still be open to later tests.

> [!question] 5. Spiral link: chance and controls  
> Suppose each no-bacteria tube has a 0.05 chance of accidental contamination, independently of the others.
>
> 1. Among 40 such tubes, how many cloudy ones do you expect?
> 2. What is the chance that 3 particular tubes are all contaminated by accident?

> [!check]- Answer & Why
>
> 1. Expected count = opportunities × rate = $40 \times 0.05 = 2$. A couple of cloudy tubes would be unsurprising, though the actual number will vary from run to run.
> 2. By the AND rule for independent events, $0.05^3 = 0.000125$. If all three replicate controls turn cloudy, simple accident is a poor explanation. Suspect a shared source, such as a contaminated liquid.

---

### Retention Anchors

**Primitives**

- **Hypothesis:** an explanation that could be wrong.
- **Prediction:** the result a hypothesis commits to before the test.
- **Manipulated variable:** the one deliberate change.
- **Control:** a comparison that isolates a cause or checks a rival.
- **Replicate:** the same condition run again.

**Causal edges**

- Rivals predict different results → the outcome can eliminate at least one.
- Only one variable differs → an outcome difference can be traced to it, beyond chance variation.
- Positive control succeeds → the setup was capable of showing the effect.
- Result matches the prediction → the hypothesis survives, provisionally.

**Refuted misconceptions**

- ~~A fitting result proves the hypothesis.~~ Other hypotheses may fit it too.
- ~~A control is a repeat.~~ A repeat checks consistency; a control checks cause.
