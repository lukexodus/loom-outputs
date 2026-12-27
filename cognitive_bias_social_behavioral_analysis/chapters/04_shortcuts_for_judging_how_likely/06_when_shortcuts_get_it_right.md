## When Shortcuts Get It Right

> **[Unverified] This label covers the whole unit:** it mixes cited research with my own explanations and invented practice numbers. Tags such as [Inference] and [Unverified] mark sentences or blocks that are not established by a cited source.

### Advance Organizer

This chapter is about shortcuts for judging how likely something is. You have seen several go wrong. This unit asks a more useful question: **when will a shortcut work, and when will it fail?**

You need four earlier ideas:

- **Availability:** judging how common something is by how easily examples come to mind.
- **Base-rate neglect:** judging by how well something "looks the part" while ignoring how common that kind of thing is to begin with.
- **Conjunction rule:** "A and B together" can never be more likely than A alone.
- **Confirmation bias:** looking for evidence that says yes, and not for evidence that could say no.

We also need one new everyday word first. A **cue** is something you *can* see that you use to guess something you *cannot* see. A price tag is visible and durability is not, so a shopper may use price as a cue for durability.

The path is: **cue → how often the cue is right → whether it suits this setting → how the numbers are shown.**

> [!question] Entry Prediction  
> American students answered "Which of these two cities has more people?" for large US cities and for large German cities. They knew far more about US cities.
>
> On which set did they score higher: US, German, or did US win by a wide margin? Write down your choice and one reason.

> [!check]- Answer & Why  
> They did about as well on both, slightly better on the German set: a median of 71% correct on American cities and 73% on German ones.  
> [warwick](https://warwick.ac.uk/fac/soc/wbs/conf/olkc/archive/oklc3/id393.pdf)  
> **Why:** for German cities they often had heard of one city and not the other. Guessing "the one I've heard of is bigger" is a shortcut, and here it worked well. For US cities they had heard of most of them, so that cue often could not separate the two.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The same cue in two places

The "I've heard of it" shortcut is called the **recognition heuristic**. It worked for German cities because recognition was substantially linked to population. Bigger cities tend to get mentioned more, so having heard of one says something about its size. [cambridge](https://www.cambridge.org/core/product/C72D7B4B4DFDB3D1EF7821AC1C0057DF/core-reader)

Now change the setting. In a later study, people compared real places they recognized with made-up city names, and judged the fictional, unrecognized ones to be larger. [Unverified] As I recall the design (Oppenheimer, 2003), the real places were known to be small or were famous for something other than size. [Wikipedia](https://en.wikipedia.org/wiki/Recognition_heuristic)

So people did not blindly follow "heard of it." [Inference] When they had a reason to think fame did not reflect size, they set the cue aside.

#### Step 2: Counting how good a cue is (worked example)

We need a number for "how well does this cue work here?"

**[Unverified] All shopping figures below are invented for practice.**

A shopper's rule is: *the pricier one lasts longer*. Someone tests pairs of products where both price and lifespan differ.

| Setting | Pairs tested | Pricier lasted longer | Pricier did not |
| --- | --- | --- | --- |
| Kitchen knives | 20 | 16 | 4 |
| Phone cables | 20 | 9 | 11 |

1. **Count only pairs the cue can separate.** If two items cost the same, price makes no guess.
2. **Count hits and misses.** Misses matter as much as hits. Remembering only the times the pricier item won would be confirmation bias.
3. **Divide hits by all guesses.** Knives: $16 \div 20 = 80\%$. Cables: $9 \div 20 = 45\%$.
4. **Compare with a coin flip (50%).** The knife cue helps. The cable cue shows no sign of helping.
5. **Check the sample size.** With only 20 pairs, 45% could easily be chance variation around 50%. It does not show that cheap cables are better.

[Inference] A possible reason for the difference: knife prices might mostly reflect materials, while cable prices might mostly reflect branding. That is a candidate explanation, which the counts alone do not test.

This number is the **cue validity**: among cases where the cue picks one option, the share where it picks correctly.

$$
\text{cue validity} = \frac{\text{right guesses}}{\text{right guesses} + \text{wrong guesses}}
$$

> [!question] Faded Example: finish the last steps  
> [Unverified] Invented data. Rule: *the earbud brand I've heard of has the longer battery life.* You check 30 pairs. In 10 of them you know both brands or neither. In the other 20, the known brand wins 11 times.
>
> What is the cue validity, and would you rely on it?

> [!check]- Answer & Why  
> $11 \div 20 = 55\%$.
>
> **Why 20 and not 30:** in 10 pairs the cue made no guess, so it was neither right nor wrong. Dividing by 30 would punish it for staying silent.
>
> **Rely on it?** Not much. It is barely above a coin flip, and 20 pairs are too few to rule out chance.

#### Step 3: The general rule

A shortcut is not good or bad by itself. Judge the **match between the shortcut and the setting it is used in**. This idea is called **ecological rationality**. "Ecological" here means "about the surroundings," not "environmentally friendly."

```mermaid
flowchart TD
    A["What cue is the person using?"] --> B{"In this setting, does the cue<br/>pick correctly more often than a coin?"}
    B -->|"Yes, clearly"| C["Predict: shortcut helps"]
    B -->|"No, about 50%"| D["Predict: shortcut is no better than guessing"]
    B -->|"Usually points the wrong way"| E["Predict: systematic error"]
    B -->|"Nobody has counted"| F["Verdict: unknown. Go and count"]
```

> [!question] Checkpoint  
> In your own words: why can the same shortcut be smart on Monday and foolish on Tuesday?

> [!check]- Answer & Why  
> Because success depends on whether the cue tracks the truth in the setting where it is used. The mental rule can stay identical while the link between cue and truth changes. If your answer only said "people were careless on Tuesday," return to the knives and cables table.

#### Step 4: How the numbers are shown

A second thing affects success: the **form** of the information.

**Percent version.** [Unverified] Invented case: 2% of reviews on a site are fake. A checker flags 90% of fake reviews and also flags 10% of real ones. A review is flagged. How likely is it to be fake?

Try it before reading on.

**Count version.** Picture 1,000 reviews and follow them.

```mermaid
flowchart TD
    R["1,000 reviews"] --> F["20 fake"]
    R --> G["980 real"]
    F --> FF["18 flagged"]
    F --> FN["2 not flagged"]
    G --> GF["98 flagged"]
    G --> GN["882 not flagged"]
```

Flagged reviews: $18 + 98 = 116$. Fake ones among them: $18$. So $18 \div 116$, about **16 in 100**.

**Why counts help:** the base rate is already inside the numbers. You can *see* that 980 real reviews produce more false alarms than 20 fakes produce true ones.

Presenting information as counts of cases like this is a **frequency format**. The tree you already know draws it.

It helps, but it is no cure. A review of many studies found correct answers rose from 4% with probabilities to 24% with natural frequencies. Most people still missed. [Unverified] Researchers also debate why it helps; one account is that counts make the groups-within-groups structure easier to see. [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6194348/)[epub.uni-regensburg.de](https://epub.uni-regensburg.de/59587/1/s10649-023-10274-5.pdf)

> [!question] Faded Example  
> [Unverified] Invented case: of 1,000 listed sneakers, 100 are fake. A checker flags 80% of fakes and 10% of real pairs. Of the flagged pairs, what share is fake?

> [!check]- Answer & Why  
> Fakes flagged: 80. Real pairs: 900, of which 90 are flagged. Share fake: $80 \div 170$, about **47 in 100**.
>
> **Why higher than the review case:** fakes are more common to begin with (100 in 1,000, against 20 in 1,000). Even so, a flag here is slightly more likely to be on a real pair than a fake one.

### First-Principles Mechanism & Misconceptions

**The causal chain** [Inference]: a shortcut looks at only part of the information. If that part moves together with the truth, little is lost by ignoring the rest. If it moves for some other reason, such as advertising or dramatic news coverage, the guess follows that other reason.

So there are two separate questions:

1. **Cue:** does it track the truth *here*?
2. **Format:** can the person see how many cases out of how many?

A good format cannot rescue a bad cue. Counting 1,000 cases accurately does not make brand fame predict battery life.

Now test four tempting beliefs. Predict each before opening it.

> [!question] Belief 1: "Shortcuts always produce mistakes." True or false?

> [!check]- Answer & Why  
> **False.** The German-cities result is a counterexample: a rule using very little information did about as well as the students managed on cities they knew better.
>
> **Repair:** say "this shortcut fails *when its cue does not track the truth*."

> [!question] Belief 2: "A shortcut that worked, or failed, in a lab study will do the same anywhere." True or false?

> [!check]- Answer & Why  
> **False.** Recognition helped with one set of city comparisons and was set aside or misleading in other setups. The settings, items and people in a study limit what it shows.
>
> **Repair:** ask what linked the cue to the truth in the study, then check whether that link exists in your case.

> [!question] Belief 3: "Once I know a bias has a name, I am protected from it." Think of anchoring: an earlier number pulls your estimate toward it.

> [!check]- Answer & Why  
> **Not reliably.** In experiments by Wilson and colleagues, warning people about the distortion, even its direction, did not shrink it.  
> [hf.uni-koeln.de](https://www.hf.uni-koeln.de/data/dppsenglich/File/PDFSStudien/PsychPr_04.pdf)  
> **Boundary:** this does not mean warnings never work. Later researchers argued that warnings and rewards should help when people adjust from a starting number they came up with themselves, but not when someone else supplies it. [Unverified] My recollection is that their results supported this.  
> [core](https://core.ac.uk/works/16975688)  
> **Repair:** do something, not just name something. [Inference] For example, write your own estimate before looking at the seller's "was" price.

> [!question] Belief 4: "Pay people enough and they will try harder, so they will get it right." True or false?

> [!check]- Answer & Why  
> **False as a general rule.** In a study of 1,236 students in Nairobi, very high rewards raised response times by 40% but improved performance only very mildly or not at all. The tasks included anchoring and base-rate neglect.  
> [tinbergen](https://tinbergen.nl/publication/167571/cognitive-biases-mistakes-or-missing-stakes)  
> Payment does not even always increase effort or performance. In other experiments, some people offered money did worse than people offered none, although among those paid, larger amounts did better.  
> [econpapers.repec.org](https://econpapers.repec.org/RePEc:oup:qjecon:v:115:y:2000:i:3:p:791-810.)[gwern](https://www.gwern.net/doc/economics/2000-gneezy.pdf)  
> **Repair:** more time spent is not the same as using a better method. [Inference] If someone does not know which numbers matter, a reward alone does not tell them.

### Contrasting Cases

[Unverified] These are invented scenarios, and the predictions are inferences from the rule above.

| Case | Cue | Does it track the truth here? | Predicted result |
| --- | --- | --- | --- |
| A repair shop owner guesses the usual fault in a fan from the repairs she remembers | Ease of recall | Likely: her memories come from the same kind of fans | Shortcut helps |
| A parent judges how often a toy breaks dangerously from a widely shared video | Ease of recall | Doubtful: sharing follows drama, not frequency | Likely overestimate |
| Five committee members pick the projector brand all of them have heard of, to get the most reliable one | Recognition | Only if fame goes with reliability; heavy advertising can break that link | Unknown, with a clear risk |
| **Non-example:** a shopper divides price by weight to find the cheaper rice per kilo | None | Not a guess from a cue; it calculates the target directly | Correct if the inputs and arithmetic are correct |

Notice the committee. [Inference] Five people recognizing the same brand may be one advertising campaign counted five times, not five independent checks.

**A counting trap.** "412 people got headaches after this drink!" is a count, but it is **not** enough. Out of how many drinkers? How many similar non-drinkers got headaches? Without a denominator and a comparison condition, you cannot judge the risk.

### Exit Check (Unassisted Production)

Answer from memory before opening anything.

> [!question] 1. Mechanism recall  
> What two things would you check to predict whether a shortcut will succeed? How do you calculate the first?

> [!check]- Answer & Why  
> Check whether the cue tracks the truth in this setting, and whether the information is shown as counts with clear denominators. Cue validity is right guesses divided by all guesses the cue made.
>
> **Why both:** one concerns *what* you rely on; the other concerns whether you can *see* how the cases divide.

> [!question] 2. Discrimination  
> Two people say, "Delays are common on this bus route, because I can easily remember several." One rides it daily. The other has only seen angry posts about it. Whose shortcut would you trust more, and what could change your answer?

> [!check]- Answer & Why  
> The daily rider's, since her memories sample actual trips. The posts are likely to overrepresent bad ones.
>
> **What could change it:** if she remembers only the worst days, or rides only at rush hour and is judging the whole day, her sample is skewed too. A log of late trips out of all trips would settle more.

> [!question] 3. Novel transfer  
> A skincare campaign says, "You've seen us everywhere, so you know we work. 900 happy customers!" A student club then buys it for an event because every officer recognized the name. Diagnose the cue, the problem with the number, and one test.

> [!check]- Answer & Why  
> **Cue:** recognition. Seeing a brand everywhere can result from advertising spend, so it need not track whether the product works.
>
> **Number:** 900 has no denominator. It could be 900 of 1,000 or 900 of 100,000. "Happy" also need not mean improved skin.
>
> **Test:** randomly assign willing people to this product or a comparison product, decide the outcome in advance, and report counts for both groups. To test the *cue*, compare many known and unknown brands and count both hits and misses.

> [!question] 4. Spiral link  
> (a) Earlier, you saw that owning an item can raise the price a person asks for it, but that this has a boundary for goods held only to trade. What habit of thought does that share with this unit?  
> (b) A friend proves his "pricier is better" rule by listing six expensive things that lasted. What is missing?

> [!check]- Answer & Why  
> (a) Both say an effect has conditions. The endowment effect was not a law about every object a person holds, and a shortcut is not good or bad in every setting. Ask *where it applies*.
>
> (b) The misses, and the cheap items he compared against. He needs pairs that differ in price, including cases where the pricier one failed first. Listing only successes is confirmation bias; looking for failures is the disconfirming test.

**Ready to move on?** You should be able to explain cue validity, apply it to a new case, and say when the verdict is "unknown." If one of these is shaky, redo Step 2 first, because the later ideas rest on it.

### Retention Anchors

**Primitives**

- **Cue:** what you see, used to guess what you cannot.
- **Cue validity:** hits ÷ (hits + misses), in a stated setting.
- **Ecological rationality:** judge a shortcut by its fit with the setting.
- **Frequency format:** counts of cases out of a clear total.

**Causal edges**

- Cue tracks truth → shortcut can do well with little information.
- Cue tracks something else → guesses follow that something else.
- Clear counts → base rates are easier to see, though errors remain.

**Refuted beliefs**

- Shortcuts are not always wrong.
- A lab result does not apply everywhere.
- A bias name is not a shield.
- Rewards do not guarantee effort or accuracy.

**One line to keep:** *Which cue, in which setting, checked against how many cases?*
