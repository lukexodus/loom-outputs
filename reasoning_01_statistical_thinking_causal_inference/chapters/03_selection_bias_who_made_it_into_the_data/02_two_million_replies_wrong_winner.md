## Two Million Replies, Wrong Winner

### Advance Organizer

A study's numbers describe **the people who made it into the data**. Its headline is usually about **some larger group**. This chapter is about the gap between the two.

| You already know | What it asks |
| --- | --- |
| The planes that came back | Which cases are missing because they never returned? |
| Shares and rates | "57%" out of *how many*, and out of *whom*? |
| **This unit** | Who could be asked, and who chose to answer? |

A poll makes a **descriptive claim** (what share of people think X). The same gap can also damage causal claims, so the habit you build here carries over.

> [!question] Entry Prediction  
> In 1936 a magazine, the *Literary Digest*, mailed ballot cards asking Americans how they would vote for president. Millions came back, and they put the challenger, Landon, ahead of President Roosevelt.
>
> Suppose millions **more** cards had arrived, from the same mailing lists, with people deciding whether to reply in the same way. Would the forecast be (a) much closer to the truth, (b) slightly closer, or (c) about the same? Commit to one, with a reason.

> [!check]- Answer & Why  
> **(c), about the same.** A poll reports a share among repliers. Adding more repliers of the same mix makes the top and bottom of that share grow together. If you chose (a) or (b), you are in good company, and the town below shows where that intuition goes wrong.

---

### Intuition to Formalism

#### Concrete: a town with a known answer

In an invented town of 1,000,000 voters, 600,000 back **Rivera** and 400,000 back **Cole**. Rivera truly has **60%**.

A pollster mails cards to members of a shopping club. Here is the complete worked example.

| Step | Rivera | Cole | Rivera's share | Why this step matters |
| --- | --- | --- | --- | --- |
| 1. Everyone we want to know about | 600,000 | 400,000 | **60%** | This is the truth we are after. |
| 2. People on the club's list | 2,000 | 2,000 | **50%** | Only these people can be asked. Club members lean toward Cole more than the town does. |
| 3. Reply rate | 20% | 30% |  | Cole's backers are keener to answer. |
| 4. Cards returned | 400 | 600 | **40%** | Only these reach the result. |

The pollster announces that Cole wins, 60 to 40. The truth is the reverse.

Now mail **100 times** as many cards, with the same kind of list and the same reply habits:

| Cards returned | Rivera | Cole | Rivera's share |
| --- | --- | --- | --- |
| 1,000 | 400 | 600 | 40% |
| 100,000 | 40,000 | 60,000 | **40%** |

#### Name the pieces

- **Target population:** the whole group your claim is about (all 1,000,000 voters).
- **List actually sampled:** the people who had a chance to be asked (the club members). Your **sample** is whoever's answers you end up with.
- **Self-selection:** people decide for themselves whether they end up in the data. Mailing a card back is such a decision.
- **Nonresponse bias:** people who were asked and stayed silent differ, *on the thing being measured*, from people who answered, so the result leans one way.

**Bias** means a lean that pushes the same way each time you repeat the method.

> [!question] Faded Example: you finish it  
> An app company wants to know what share of **all 20,000 users** are satisfied. Only 10,000 gave an email address. On that email list, 7,000 are satisfied and 3,000 are not. Satisfied users reply at 10%, unsatisfied users at 35%.
>
> 1. What is the target population, and what is the list actually sampled?
> 2. What share of replies say "satisfied"?
> 3. How does that compare with the share on the list?
> 4. What would you expect from a list ten times as long, built and answered the same way?

> [!check]- Answer & Why
>
> 1. Target: all 20,000 users. List: the 10,000 with an email address.
> 2. Satisfied replies are $7{,}000 \times 0.10 = 700$. Unsatisfied replies are $3{,}000 \times 0.35 = 1{,}050$. The share is $700 / 1{,}750 = 40\%$.
> 3. The list is 70% satisfied, so silence and replying have moved the answer by 30 percentage points.
> 4. About 40% again. The reply habits that caused the lean are unchanged.
>
> We still don't know how satisfied the other 10,000 users (no email) are. That is a second, separate gap.

---

### Back to 1936

The magazine sent ten million ballots and got almost 2.4 million back, then predicted Landon would win with 54 percent. In fact Roosevelt obtained 61 percent of the vote. [stat.columbia.edu](https://statmodeling.stat.columbia.edu/2021/07/16/literary-digest/)[farwestresearch](http://www.farwestresearch.com/staff/dl/lusinchi-ssh-36(1)-2012.pdf)

The diagram below uses Roosevelt's share counting **only Roosevelt and Landon votes**, so the three figures can be compared fairly.

**Three nested groups (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="Nested boxes showing all voters, the mailing list inside them, and the replies inside the list, with Roosevelt's share falling at each level">  
<title>Three nested groups (svg_diagram)</title>  
<rect x="10" y="10" width="620" height="310" rx="8" fill="currentColor" fill-opacity="0.03" stroke="currentColor" />  
<text x="26" y="36" font-size="15" fill="currentColor">Target population: all voters</text>  
<text x="26" y="58" font-size="15" font-weight="bold" fill="currentColor">Roosevelt 62.5%</text>  
<rect x="40" y="75" width="560" height="228" rx="8" fill="currentColor" fill-opacity="0.05" stroke="currentColor" />  
<text x="56" y="101" font-size="15" fill="currentColor">List actually sampled: about 10 million mailed</text>  
<text x="56" y="123" font-size="15" font-weight="bold" fill="currentColor">Roosevelt 56.6% (estimate)</text>  
<rect x="60" y="145" width="300" height="138" rx="8" fill="currentColor" fill-opacity="0.12" stroke="currentColor" stroke-width="2" />  
<text x="76" y="175" font-size="15" fill="currentColor">Replied: about 2.4 million</text>  
<text x="76" y="202" font-size="15" font-weight="bold" fill="currentColor">Roosevelt 42.9% (the poll)</text>  
<text x="76" y="226" font-size="15" fill="currentColor">Landon 57.1%</text>  
<text x="385" y="175" font-size="15" fill="currentColor">Did not reply</text>  
<text x="385" y="202" font-size="15" font-weight="bold" fill="currentColor">Roosevelt 60.9%</text>  
<text x="385" y="226" font-size="15" fill="currentColor">(estimate)</text>  
</svg>

*Box sizes are not to scale.*

| Step | Roosevelt's share | Points lost | Which gap |
| --- | --- | --- | --- |
| All voters | 62.5% |  |  |
| Mailing list | 56.6% | 5.9 | List differs from target |
| Replies | 42.9% | 13.7 | Repliers differ from the silent |

These estimates come from a historian's reanalysis of a May 1937 Gallup survey that asked people whether they had received and returned a ballot. Nearly one-third of Landon's supporters returned theirs, against only one-fifth of Roosevelt's. [farwestresearch](http://www.farwestresearch.com/staff/dl/lusinchi-ssh-36(1)-2012.pdf)

**A correction to the story often told.** Many textbooks say the magazine drew on phone and car owners, who were rich and backed Landon. The list did lean on those sources, but the 1937 data indicate that voters with telephones and cars backed Roosevelt as a group. The silent majority of the list did the larger damage. [farwestresearch](http://www.farwestresearch.com/staff/dl/lusinchi-ssh-36(1)-2012.pdf)

**How sure can we be?** [Inference] The split between the two gaps is a reconstruction from people's memories, months later, in an imperfect survey. Researchers disagree about how large each part was. The safer conclusion is that both gaps mattered, and that had everyone on the list replied, the magazine could have named the right winner. [farwestresearch](http://www.farwestresearch.com/staff/dl/lusinchi-ssh-36(1)-2012.pdf)

---

### First-Principles Mechanism & Misconceptions

#### Why size cannot help

$$
\text{share}=\frac{\text{Rivera replies}}{\text{all replies}}=\frac{400}{1{,}000}=\frac{400\times 100}{1{,}000\times 100}=40\%
$$

Who replies sets the **mix**. How many reply sets the **count**. A share depends on the mix.

Size does fix a different problem: **chance wobble**, the luck of which particular people you happen to get. Compare a lottery draw from the whole town (everyone has the same chance, and everyone drawn answers) with the club mailing.

| Replies | Lottery draw: Rivera usually lands in | Club mailing: Rivera usually lands in |
| --- | --- | --- |
| 100 | 50% to 70% | 30% to 50% |
| 1,000 | 57% to 63% | 37% to 43% |
| 100,000 | 59.7% to 60.3% | 39.7% to 40.3% |

("Usually" means about 19 times in 20.) Both columns tighten as size grows. The left one tightens around the truth. The right one tightens around **the wrong number**.

#### Predict, refute, repair

> [!question] Predict  
> A friend says: "The mailing list had quirks, sure. But with over two million replies, the quirks must cancel out." What is right or wrong here?

> [!check]- Answer & Why  
> **Refute:** Only quirks that push in *random* directions cancel. A reply habit tied to the answer pushes the same way for card number 10 and card number 2,000,000. In the town, going from 1,000 to 100,000 replies left Rivera at 40%.
>
> **Repair:** "A large sample shrinks chance wobble. It leaves bias where it is. I need to ask who is missing, and whether they would have answered differently."

#### Boundary conditions

**A low reply rate is a warning, not proof of bias.** In the town, if both camps had replied at 20%, the replies would have been 400 and 400, or 50%, matching the list exactly. The damage comes from a *difference* linked to the answer. But when 76% of a list is silent, there is a lot of room for such a difference.

**"More replies" differs from "the missing replies."** Sending more cards the same way adds the same mix. Going back to silent people until they answer changes the mix, and can help.

**Partial repair is possible.** If you know something about everyone, you can re-mix the replies to that common case mix. A later analysis re-mixed the 1936 replies using how people had voted in 1932: Roosevelt would have been projected to win, but the bias stayed very large. Re-mixing corrects only what you re-mix on. [econpapers.repec.org](https://econpapers.repec.org/RePEc:bpj:statpp:v:8:y:2017:i:1:p:65-84:n:4)

**Fancier methods have limits too.**

| Method | What it can help with | What it does not settle by itself |
| --- | --- | --- |
| Randomized trial (a lottery decides who gets the treatment) | Makes the compared groups alike apart from chance | Whether results from people who volunteered apply to everyone |
| Natural experiment (an outside accident, not personal choice, decides who gets what) | Can weaken confounding, if the accident really ignores who people are | Who is affected by the accident, and who shows up in the records |
| Regression (a formula fitted to data that holds listed variables fixed) | Compares cases alike on those variables | People who never entered the data, or differences nobody measured |

A lottery for **who gets asked** and a lottery for **who gets treated** solve different problems.

#### A checklist you can run in your head

```mermaid
flowchart TD
    A["Name the target population"] --> B["Name the list actually sampled"]
    B --> C{"Could left-out people differ<br/>on the thing measured?"}
    C -- "Plausibly yes" --> T["Risk of bias:<br/>more of the same will not fix it"]
    C -- "Good reason to say no" --> D{"Could silent people differ<br/>from repliers on it?"}
    D -- "Plausibly yes" --> T
    D -- "Good reason to say no" --> W["Mainly chance wobble:<br/>more replies help"]
```

"Plausibly yes" means the result is in doubt. It does not tell you the result is certainly wrong.

---

### Contrasting Cases

| Case | Who could be asked? | Who decided to be counted? | Verdict |
| --- | --- | --- | --- |
| A news website's "Vote now!" button on a new traffic rule gets 80,000 clicks. Target: all residents. | Site visitors only | Each clicker | **List gap and self-selection.** No one was chosen. 800,000 clicks of the same kind would not rescue it. |
| A city mails **every** resident about the same rule. 12% reply. | All residents | Each recipient | **No list gap, but high risk of nonresponse bias.** Mailing everyone does not mean hearing from everyone. |
| A researcher draws 500 residents by lottery from a complete register, follows up repeatedly, and 460 answer. | All residents | Mostly the lottery | **Non-example.** Little room for bias. Some chance wobble remains, despite being the smallest of the three. |

Gallup's 1936 poll used far fewer replies than the magazine's and gave Roosevelt 55.7 percent of the two-party vote, against an actual 62.5. It named the right winner and still missed by 6.8 points. A better method beat sheer size, without being perfect. [farwestresearch](http://www.farwestresearch.com/staff/dl/lusinchi-ssh-36(1)-2012.pdf)

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> In two sentences, explain why a Digest poll ten times as large, run the same way, would not have found the truth.

> [!check]- Answer & Why  
> The result is the share among those who reply, and Landon's supporters replied more readily than Roosevelt's, on top of a list that differed from all voters. Ten times the cards multiplies both camps' replies by about ten, so the share barely moves.
>
> A full answer names **who was missing** and **why that is tied to the answer**. "The sample was bad" names neither.

> [!question] 2. Discrimination  
> For each, is the main problem a list gap, nonresponse, or chance wobble? Would more of the same help?
>
> - A. An online-only form asks what share of a country's adults have internet access.
> - B. A firm draws 1,000 of its staff by lottery to ask about workload. Only 300 answer, and the busiest had little time to reply.
> - C. A school draws 10 of its 900 pupils by lottery. All 10 answer a question about lunch.

> [!check]- Answer & Why
>
> - **A: List gap.** People without internet can hardly be reached, and they differ on exactly the thing measured. More of the same does not help.
> - **B: Nonresponse.** The lottery was fair, but replying is tied to workload. Drawing more names with the same habits does not help. Chasing the silent 700 could.
> - **C: Chance wobble.** Everyone had the same chance and everyone answered. Here more pupils drawn the same way **does** help.

> [!question] 3. Novel transfer  
> Headline: "Sleep app works: 82% of 300,000 responding users say they sleep better. We aim for 3 million responses next year." The survey pops up inside the app, and answering is optional. Judge the claim that the app improves sleep.

> [!check]- Answer & Why  
> **The claim is not supported.**
>
> - **Target vs list:** The claim is about people who try the app. The pop-up reaches only those still opening it. People who quit because it did nothing are missing (survivorship).
> - **Self-selection:** Pleased users may be more willing to answer. You can't confirm this from the headline, but nothing rules it out.
> - **Size:** 3 million replies gathered the same way would repeat the problem with less wobble.
> - **Causal gap:** There is no comparison group. Even with every user's answer, you would not know how they would have slept without the app.

> [!question] 4. Spiral link: out of how many?  
> Use these rounded 1936 estimates. Of the mailing list, 24% replied, and 43% of repliers backed Roosevelt (two-party). The whole list was 56.6% for Roosevelt. What share of the **silent** 76% backed him? What was the denominator of the magazine's forecast?

> [!check]- Answer & Why  
> The list's share is a weighted average of the two groups:
>
> $$
> 56.6 = 0.24 \times 43 + 0.76 \times s
> $$
>
>
>
> $$
> s = \frac{56.6 - 10.32}{0.76} \approx 60.9\%
> $$
>
> The silent backed Roosevelt while repliers backed Landon. The forecast's denominator was **cards returned**, not cards mailed and not voters. Asking "out of whom?" exposes the leap.

---

### Retention Anchors

**Primitives**

- **Target population:** whom the claim is about.
- **List actually sampled:** who could be asked.
- **Self-selection:** people choose whether they are counted.
- **Nonresponse bias:** the silent differ from repliers on the thing measured.

**Causal edges**

- List differs from target on the answer → biased result.
- Willingness to reply is linked to the answer → biased result.
- More replies of the same mix → less wobble, same bias.

**Refuted**

- ~~"A big enough sample cancels out bias."~~ It can only make a biased answer look steadier.
- ~~"The 1936 failure was just rich phone owners."~~ The best available evidence points mainly to who replied.

**One question to carry:** *Who is missing, and would they have answered differently?*
