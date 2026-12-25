## How Encoders Learn Closeness

### Advance Organizer

In the exact-ID miss, a query naming one code came back with a chunk about a look-alike code. Yet dense retrieval can also match a question to an answer that shares none of its words. This unit explains both behaviours with one cause: **what the encoder was trained to tell apart**.

Two refreshers:

- **Two black boxes:** an *encoder* turns a text into a vector, and a *generator* (the language model) writes text by predicting next tokens. Here we open the encoder a little.
- **Unit vectors:** when vectors have length 1, the dot product equals the cosine, and a higher dot product means a shorter distance, because squared distance $= 2 - 2 \times \text{dot}$.

Every vector in this unit has length 1. The vector an encoder returns is also called an **embedding**, and each position in that list of numbers is a **dimension**.

> [!question] Entry Prediction  
> A help desk uses dense retrieval. Which task do you expect its encoder to handle more reliably, and why?
>
> - **A.** Match "How do I get my money back?" to "Refund requests are filed from the Billing page."
> - **B.** Rank the chunk about error `E-4012` above the chunk about error `E-4021` when the user asks about `E-4012`.

> [!check]- Answer & Why  
> Usually **A**, even though the two sentences share no words and B looks like simple character matching.
>
> An encoder does not compare spellings. It produces vectors whose closeness was shaped by training examples. Different wordings of one request are common in such examples. A need to separate two nearly identical codes may be rare or absent.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: teaching by examples

**Training** means repeatedly adjusting the numbers inside the encoder so that its outputs do better on examples.

One common kind of example is a **training pair**: two texts that someone has marked as belonging together, such as a question and the passage that answers it. The encoder also sees **other texts** that do not belong with that question.

| Role | Symbol | Text |
| --- | --- | --- |
| Query | $q$ | How do I get my money back? |
| Match | $p$ | Refund requests are filed from the Billing page. |
| Other | $n$ | The warehouse closes at 6 pm on Fridays. |

The goal of one training step is simple: make $q \cdot p$ higher and $q \cdot n$ lower. This is **matching pairs pulled together and others pushed apart**. The usual name for it is *contrastive training*.

#### Representational: the loop

```mermaid
flowchart TD
    A["Query, its match, and other texts"] --> B["Encoder turns each text into a vector"]
    B --> C["Compare dot products"]
    C --> D{"Match clearly above the others?"}
    D -- "No" --> E["Adjust encoder's internal numbers to pull the match closer and push others away"]
    E --> F["Next round of examples"]
    D -- "Yes" --> G["Little or nothing to change for this example"]
    G --> F
    F --> B
```

Training does not edit stored vectors by hand. It changes the **encoder**, so the change also affects texts that were not in the example. That is why an encoder can place a new paraphrase (same meaning, different wording) near its partner.

#### Worked example: before and after

Real vectors have hundreds or thousands of dimensions. We use two so you can see them. All numbers are invented for illustration.

**Step 1. Score before training.** Let $q=(1,0)$, $p=(0,1)$, $n=(0.8,0.6)$.

$$
q\cdot p = (1)(0)+(0)(1) = 0 \qquad q\cdot n = (1)(0.8)+(0)(0.6) = 0.8
$$

*Why this matters:* the warehouse sentence outscores the refund answer, so the order is wrong.

**Step 2. Adjust the encoder.** After many small adjustments, it now outputs $q=(0.8,0.6)$, $p=(0.6,0.8)$, $n=(0.8,-0.6)$.

*Why both $q$ and $p$ moved:* the same internal numbers produce every vector, so there is no rule that one side stays fixed.

**Step 3. Score again.**

$$
q\cdot p = 0.48+0.48 = 0.96 \qquad q\cdot n = 0.64-0.36 = 0.28
$$

*Why this is success:* the match now ranks first by a wide gap.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img">  
<title>Closeness before and after training (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<text x="140" y="24" text-anchor="middle" font-size="15" fill="`#111111`">Before training</text>  
<text x="460" y="24" text-anchor="middle" font-size="15" fill="`#111111`">After training</text>  
<circle cx="140" cy="160" r="100" fill="none" stroke="`#999999`" />  
<circle cx="460" cy="160" r="100" fill="none" stroke="`#999999`" />  
<line x1="140" y1="160" x2="240" y2="160" stroke="`#1f5fbf`" stroke-width="3" />  
<line x1="140" y1="160" x2="140" y2="60" stroke="`#1b7f3b`" stroke-width="3" />  
<line x1="140" y1="160" x2="220" y2="100" stroke="`#b3261e`" stroke-width="3" />  
<line x1="460" y1="160" x2="540" y2="100" stroke="`#1f5fbf`" stroke-width="3" />  
<line x1="460" y1="160" x2="520" y2="80" stroke="`#1b7f3b`" stroke-width="3" />  
<line x1="460" y1="160" x2="540" y2="220" stroke="`#b3261e`" stroke-width="3" />  
<text x="246" y="165" font-size="14" fill="`#1f5fbf`">q query</text>  
<text x="146" y="54" font-size="14" fill="`#1b7f3b`">p match</text>  
<text x="226" y="98" font-size="14" fill="`#b3261e`">n other</text>  
<text x="548" y="106" font-size="14" fill="`#1f5fbf`">q query</text>  
<text x="494" y="70" font-size="14" fill="`#1b7f3b`">p match</text>  
<text x="546" y="234" font-size="14" fill="`#b3261e`">n other</text>  
<text x="320" y="288" text-anchor="middle" font-size="12" fill="`#444444`">(svg_diagram) Smaller angle means higher dot product</text>  
</svg>

#### Abstract: the rule

> **Closeness reflects what the training comparisons asked for.** Texts that training treated as belonging together tend to score high. A difference that no comparison depended on has no training pressure protecting it.

### First-Principles Mechanism & Misconceptions

#### Why both pulling and pushing are needed

> [!question] Predict  
> Suppose training only pulled matching pairs together and never pushed anything apart. What is the easiest way for the encoder to get a perfect result?

> [!check]- Answer & Why  
> Give **every text the same vector**. Every matching pair then has a dot product of 1, which is perfect for pulling and useless for search, since every chunk ties with every other. Pushing others apart is what forces the vectors to carry differences.

#### Semantic neighborhood

The **semantic neighborhood** of a text is the group of texts whose vectors score highest against its vector. "Semantic" means "to do with meaning."

Paraphrases tend to share a neighborhood because training rewarded the encoder for giving different wordings of one need similar vectors.

Two limits apply:

- A neighborhood belongs to **one particular encoder**. Another encoder may group the same texts differently.
- It tracks meaning only as far as the training examples did. It is a learned grouping, with no guarantee of correctness.

#### Distinctions that training never rewarded

A **distinction** is any difference between two texts. Training *rewards* a distinction when noticing it improves a comparison.

Consider the query "reset steps for E-4012" with its correct chunk as the match:

| The "other" text in the comparison | Can the encoder win without reading the code? | Is the code distinction rewarded? |
| --- | --- | --- |
| Warehouse closing hours | Yes, the topic alone is enough | No |
| Reset steps for `E-4021` | No, the topic is identical | Yes |

If the other texts are picked at random, most are about something else entirely. The encoder can succeed by separating **topics**, and nothing requires it to keep `E-4012` apart from `E-4021`. Their tokens may also overlap heavily, depending on how the tokenizer splits them.

The same reasoning applies to numbers. "Claims over $500 need approval" and "Claims over $5,000 need approval" may land close together if no training comparison ever depended on the amount.

"Not rewarded" does not mean "always confused." An encoder may still separate such texts for other reasons, including what it learned from large amounts of text before the pair training. You just cannot count on it.

#### Faded example: complete the steps

Invented vectors: query $q=(1,0)$, correct `E-4012` chunk $m=(0.96, 0.28)$, warehouse chunk $r=(0,1)$, `E-4021` chunk $h=(0.96,-0.28)$.

**Step 1 (done for you).** $q\cdot m = 0.96$. The correct chunk scores high.

> [!question] Steps 2 to 4: your turn  
> 2. Compute $q\cdot r$.  
> 3. If $r$ is the only "other" text, how much pressure is there to change anything about the codes?  
> 4. Now compute $q\cdot h$. What happens at top-1, and what training comparison would address it?

> [!check]- Answer & Why  
> 2. $q\cdot r = 0$.  
> 3. Little or none. The match already beats the other text by 0.96, so this comparison is satisfied without looking at the code.  
> 4. $q\cdot h = 0.96$, a **tie** with the correct chunk. Your tie-break rule, which knows nothing about the question, decides which one is returned. Training would need comparisons where `E-4021` text appears as a non-match for an `E-4012` query, so that the tie costs something.

#### Misconception 1: "Each dimension is a readable feature"

> [!question] Predict  
> A colleague says: "The first number must mean *how much this is about billing*." Take the trained $q=(0.8,0.6)$ and $p=(0.6,0.8)$. Turn both a quarter turn using $(x,y)\to(-y,x)$. Does their dot product change?

> [!check]- Answer & Why  
> **Refute:** $q$ becomes $(-0.6,0.8)$ and $p$ becomes $(-0.8,0.6)$. The dot product is $0.48+0.48=0.96$, exactly as before. Turning $n$ too gives $(0.6,0.8)$, and $q\cdot n$ is still $0.28$.
>
> Every coordinate changed, but no score did. Training that judges only dot products cannot prefer one version over the other, so it gives no reason for position 1 to mean "billing."
>
> **Repair:** meaning shows up in **how vectors sit relative to each other**. Some direction in the space may happen to line up with a property, but you cannot assume a single position carries a nameable one.

#### Misconception 2: "0.8 means the same under any model"

> [!question] Predict  
> Two encoders score the same query (invented numbers). Under which one is 0.80 evidence of a good match?
>
| Chunk | Encoder A | Encoder B |
| --- | --- | --- |
| Refund instructions | 0.86 | 0.55 |
| Warehouse hours | 0.80 | 0.08 |

> [!check]- Answer & Why  
> **Refute:** under A, 0.80 is what an **unrelated** chunk gets. Under B, the correct chunk scores only 0.55 yet stands far above the unrelated one.
>
> Many training methods reward the match for scoring *above the others*, not for reaching a particular value. The spread of scores depends on the encoder and how it was trained.
>
> **Repair:** compare scores from the same encoder on the same query. If your pipeline needs a cut-off below which it answers "not found," choose it using queries with known gold evidence, and check it again whenever the encoder changes.

### Contrasting Cases

| Case | What differs | Dense retrieval | BM25 (lexical) |
| --- | --- | --- | --- |
| **1.** "Get my money back" vs "Refund requests" | Wording, not need | Likely close, if training covered such rewording | No shared terms, so zero score |
| **2.** `E-4012` vs `E-4021` | One identifier | May score nearly the same | Separates them when the tokenizer keeps each code whole |
| **Non-example:** identical handbook text owned by two tenants | Owner only, **no text difference** | Identical vectors | Same term matches |

Cases 1 and 2 show why dense retrieval **does not replace** BM25. Dense closeness is learned, while BM25's exact-term match comes from how it is built. Each covers a failure the other can have.

The non-example is *not* a distinction that training failed to reward. The owner is not in the text, so no amount of training on that text can recover it. Permissions must come from ACL metadata applied as part of the search. Vector closeness cannot enforce them, and filtering only after top-k can leave too few permitted results.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> In two or three sentences: why can paraphrases land close while look-alike codes may not stay apart?

> [!check]- Answer & Why  
> Training pulls matching pairs together and pushes other texts apart. When pairs use different wordings for one need, ignoring the wording is rewarded. If no comparison ever required telling two codes apart, nothing pressured the encoder to separate them. A strong answer names the **cause in the training comparisons**, not just the symptom.

> [!question] 2. Discrimination  
> Which claim is justified?
>
> - **A.** "This chunk has 0.9 in dimension 14, so it is about security."
> - **B.** "The new encoder scores this pair 0.72 and the old one 0.85, so the new one is worse."
> - **C.** "For this query, this encoder scores chunk X above chunk Y."

> [!check]- Answer & Why  
> Only **C**. It compares two scores from one encoder on one query. A assumes a single position has a readable meaning. B compares raw values across encoders, whose score spreads can differ. To compare encoders, check where the gold evidence **ranks** under each, for example with Recall@k.

> [!question] 3. Novel transfer  
> An encoder was trained on news headlines paired with their articles, with other articles picked at random. You use it on a corpus holding the 2025 and 2026 travel policies, which differ only in the year and the daily meal limit. A user asks for the 2026 limit. What do you predict, and what two safeguards would you consider?

> [!check]- Answer & Why  
> **Prediction:** both policies may score almost the same. Random articles can mostly be rejected by topic, so the training described gives little pressure to separate texts that differ only in a year or amount. This is a risk to measure, not a certainty.
>
> **Safeguards (any two):**
>
> - Use document-version metadata to restrict the search to the version in force.
> - Add lexical retrieval, so the term "2026" counts, provided it appears in the indexed text.
> - Train with comparisons where the wrong year is a non-match.
>
> Switching from dot product to distance is not a safeguard.

> [!question] 4. Spiral link  
> In an exact-ID miss, the correct chunk and a look-alike both have dot product 0.96 with the query. What are their squared distances? Would ranking by distance instead fix the miss?

> [!check]- Answer & Why  
> Each squared distance is $2-2(0.96)=0.08$. **No fix:** for unit vectors, dot product, cosine, and distance give the same ordering, so a tie stays a tie. The limitation lies in **which vectors the encoder produced**, not in how you compare them.

### Retention Anchors

**Primitives**

- **Pull and push:** training raises scores for matching pairs and lowers them for others.
- **Semantic neighborhood:** the texts that score highest against a given text under one encoder.
- **Unrewarded distinction:** a difference no training comparison depended on.

**Causal edges**

- Varied wordings in matching pairs → rewording is tolerated → paraphrases tend to land close.
- Other texts differ in topic → topic is enough to win → codes and numbers may stay close.
- Look-alike texts used as non-matches → the difference affects the result → pressure to separate them.

**Refuted**

- "Each dimension is a readable feature." Turning all vectors together changes the coordinates but not the scores.
- "0.8 means the same everywhere." A score is read against other scores from the same encoder.
- "Dense retrieval replaces BM25." Learned closeness can miss exact differences that term matching catches.

**Next:** Encoding Chunks and Queries Correctly.
