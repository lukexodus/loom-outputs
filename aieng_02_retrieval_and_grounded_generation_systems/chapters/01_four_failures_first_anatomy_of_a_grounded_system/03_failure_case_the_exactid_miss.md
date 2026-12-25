## Failure Case: The Exact-ID Miss

### Advance Organizer

In *The Confident Hallucination*, a language model answering from memory stated something false. The repair was **grounding**: hand the model text to answer from.

Something now has to choose that text. The part that picks chunks for a question is called the **retriever**. This unit shows one way it can pick the wrong chunk while looking reasonable.

Refreshers:

- **Unit vectors (ch00.it06):** for vectors of length 1, dot product, cosine and distance rank results the same way.
- **Posting lists (ch00.it07):** a posting list maps a term to the IDs of the texts that contain it.
- **Encoders and generators (ch00.it10):** an encoder turns text into a vector, and a generator writes text from a prompt.

> [!question] Entry Prediction  
> A help center has three chunks:
>
> - **A:** "Error E-4012: upload failed because your sign-in token expired. To fix it, sign in again."
> - **B:** "Error E-4021: upload failed because storage is full. Delete old files."
> - **C:** "Invoices are sent on the first day of each month."
>
> A user asks: **"How to fix error E-4021"**
>
> Which chunk comes first if you (1) compare meaning using an encoder, and (2) look up the term `E-4021`? Commit to both answers.

> [!check]- Answer & Why
>
> 1. **The encoder comparison could put A or B first.** You cannot tell without running a particular model. A and B are both about fixing a failed upload, and differ partly in a short code.
> 2. **The term lookup returns B only,** provided the code is stored as written. A and C do not contain it.
>
> If you predicted "B, obviously" for the first, you used your own ability to compare the digits exactly. The vector comparison has no such step.

### Intuition to Formalism (Concreteness Fading)

#### Two ways to choose a chunk

**Dense retrieval** chooses by vector closeness:

1. Encode each chunk into a vector (its **embedding**) and store it.
2. Encode the question the same way.
3. Score each chunk against the question with a dot product.
4. Sort and keep the top $k$.

It is called *dense* because nearly every position in the vector holds a nonzero number.

**Lexical retrieval** chooses by shared **terms**, which are the tokens stored in the posting lists:

1. Split each chunk into terms and record them in posting lists.
2. Split the question into terms the same way.
3. Look up each term's posting list.
4. Rank chunks by the terms they share with the question.

**BM25** is a widely used formula for step 4. You will build it later.

#### Worked Example

The vectors below are **invented** and have only 2 numbers so you can check the arithmetic. Real embeddings have many more, and a real model might well rank B first here. All vectors have length 1.

| Text | Vector |
| --- | --- |
| Question $q$ | (0.8, 0.6) |
| A (E-4012) | (0.6, 0.8) |
| B (E-4021) | (0.96, 0.28) |
| C (invoices) | (−0.6, 0.8) |

**Step 1: score by dot product.** We do this because the score is how dense retrieval measures closeness.

- A: $0.8(0.6) + 0.6(0.8) = 0.960$
- B: $0.8(0.96) + 0.6(0.28) = 0.936$
- C: $0.8(-0.6) + 0.6(0.8) = 0.000$

**Step 2: sort.** The order is A, B, C. The wrong code is first, by only 0.024. C is far behind, so the method did find the right *kind* of chunk.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 270" role="img" style="max-width:580px;width:100%" font-family="sans-serif" font-size="14">  
<title>Question and chunk vectors on the unit circle (svg_diagram)</title>  
<path d="M 20 240 A 200 200 0 0 1 420 240" fill="none" stroke="currentColor" stroke-opacity="0.3" />  
<line x1="20" y1="240" x2="420" y2="240" stroke="currentColor" stroke-opacity="0.3" />  
<line x1="220" y1="240" x2="380" y2="120" stroke="currentColor" stroke-width="3" stroke-dasharray="7 4" />  
<line x1="220" y1="240" x2="340" y2="80" stroke="currentColor" stroke-width="2" />  
<line x1="220" y1="240" x2="412" y2="184" stroke="currentColor" stroke-width="2" />  
<line x1="220" y1="240" x2="100" y2="80" stroke="currentColor" stroke-width="2" />  
<circle cx="380" cy="120" r="5" fill="currentColor" />  
<circle cx="340" cy="80" r="5" fill="currentColor" />  
<circle cx="412" cy="184" r="5" fill="currentColor" />  
<circle cx="100" cy="80" r="5" fill="currentColor" />  
<text x="390" y="118" fill="currentColor">q: asks about E-4021</text>  
<text x="346" y="70" fill="currentColor">A: E-4012 (sibling)</text>  
<text x="422" y="188" fill="currentColor">B: E-4021 (wanted)</text>  
<text x="55" y="68" fill="currentColor">C: invoices</text>  
<text x="20" y="262" fill="currentColor">(svg_diagram) Smaller angle to q means higher score</text>  
</svg>

**Step 3: split the question into terms.** Our rule is to lowercase, split at spaces and punctuation, and keep hyphenated codes whole. This gives `how`, `to`, `fix`, `error`, `e-4021`.

**Step 4: look up the identifier.** The posting list for `e-4021` is {B}. We choose this term because it names exactly what the user wants.

**Step 5: follow the consequence.** With $k = 1$, dense retrieval hands the generator chunk A. The likely answer is "Sign in again." That answer is supported by the supplied text and is still wrong for this user, whose storage is full.

```mermaid
flowchart TD
    Q["Question: How to fix error E-4021"]
    Q --> E["Encoder makes one vector for the question"]
    E --> S["Dot product with each chunk vector"]
    S --> R1["Ranking: A 0.960, B 0.936, C 0.000"]
    Q --> T["Tokenizer makes a list of terms"]
    T --> P["Look up posting list for e-4021"]
    P --> R2["Result: B only"]
```

This failure has a name: **look-alike identifier confusion**. The retriever ranks a chunk about a **sibling** identifier (a different ID that looks similar) above the chunk about the requested one.

#### The abstract rule

Dense retrieval computes a score over $d$ vector positions:

$$
\text{score}(q, c) = \sum_{i=1}^{d} q_i \, c_i
$$

Lexical lookup selects a set of chunks for a term $t$:

$$
\text{matches}(t) = \{\, c : t \text{ is a term in } c \,\}
$$

Here $q$ is the question's vector in the first formula, and $c$ stands for a chunk (its vector in the first formula, its text in the second).

> **Invariant:** a similarity score never guarantees that a particular string is present. A term lookup returns only chunks that contain the term.

#### Faded Example

A parts catalog has two chunks:

- **P:** "Part PX-771: pump seal, fits Model 5."
- **R:** "Part PX-717: pump seal, fits Model 9."

The question is "Which model does PX-717 fit?" The invented vectors are $q = (0.6, 0.8)$, $P = (0.8, 0.6)$ and $R = (0, 1)$.

> [!question] Complete steps 2 to 5
>
> 1. Score of P: $0.6(0.8) + 0.8(0.6) = 0.96$ (done for you)
> 2. Score of R: ____
> 3. Top chunk at $k = 1$: ____
> 4. Posting list for `px-717`: ____
> 5. What goes wrong if only the top dense chunk reaches the generator? ____

> [!check]- Answer & Why  
> 2. $0.6(0) + 0.8(1) = 0.80$.  
> 3. P, because $0.96 > 0.80$. It describes the sibling part.  
> 4. {R}. Only R contains that exact term.  
> 5. The generator reads about PX-771 and may answer "Model 5". The correct answer is Model 9. A buyer could order the wrong seal.

### First-Principles Mechanism & Misconceptions

#### Why the sibling can win

- **One vector summarizes the whole text.** The code shares that summary with every other word. Its tokenizer may also break the code into smaller pieces.
- **The digits carry no readable meaning.** Nothing about "4021" says "storage is full". An in-house code may have been rare or absent in the encoder's training text.
- **The score has no equality test.** It multiplies and adds. It never asks whether `E-4021` appears in the chunk.

The third point follows from the arithmetic. The first two are the usual explanation for why particular codes land close together, but for any one model that explanation is [Inference]. The digits *do* change the vector. Nothing ensures they change it enough, or in the right direction.

#### Misconception: "Embeddings capture meaning, so they replace BM25"

> [!question] Predict  
> A teammate says: "Keyword search only matches words, while embeddings understand meaning. Delete the term index." What single observation would disprove the claim that dense retrieval does everything keyword search does?

> [!check]- Answer & Why  
> **Refute:** one question that the term lookup gets right and dense retrieval gets wrong is enough. In the worked example, the lookup returns B while the dense ranking puts A first. Because those vectors are invented, this shows *how* it can happen. To show that it does happen in your system, run your own encoder on your own identifiers.
>
> Published work points the same way. Sciavolino and colleagues (EMNLP 2021) reported that a dense retriever trailed BM25 badly on simple questions about specific named entities. Names are not error codes, so applying this to codes is [Inference].
>
> **Repair:** dense and lexical retrieval use different evidence. One compares overall vectors and the other matches terms. Neither contains the other, so a system can use both. Combining their results comes later.

#### Where term matching also fails

**Common words can outvote the code.** Count the terms each chunk shares with the whole question:

- A shares `to`, `fix`, `error`: **3**
- B shares `error`, `e-4021`: **2**

Plain counting puts the sibling first too. The exact result came from looking up the identifier. A good ranking formula gives more weight to terms found in few chunks, as BM25 does, though weighting alone is no guarantee.

**The tokenizer decides what "exact" means.**

| Term-splitting rule | E-4021 becomes | E-4012 becomes | Can matching tell them apart? |
| --- | --- | --- | --- |
| Keep code whole | `e-4021` | `e-4012` | Yes |
| Split at hyphen | `e`, `4021` | `e`, `4012` | Yes, by the number |
| Drop digits | `e` | `e` | No |
| One term per digit | `e`, `4`, `0`, `2`, `1` | `e`, `4`, `0`, `1`, `2` | No, if order is ignored |

**Spelling must agree.** If a user types `E4021` and the index holds only `e-4021`, the lookup returns nothing. Apply the same cleanup rule to chunks and questions, and make that rule treat both spellings alike.

**Containing is not explaining.** A chunk saying "this is unrelated to E-4021" also matches the term.

### Contrasting Cases

The paraphrase row uses the question "no room left to put my document", with invented vector (1, 0). Its dense scores are A 0.60, B 0.96, C −0.60.

| Case | Dense retrieval | Term matching | Diagnosis |
| --- | --- | --- | --- |
| **Exact code:** "How to fix error E-4021" | A first (wrong) | Lookup of `e-4021` gives B | Look-alike identifier confusion in the dense ranking |
| **Paraphrase:** "no room left to put my document" | B first (right) | A shares `to`; B shares nothing | Term matching misses different wording |
| **Sibling invoice:** asks for INV-2213, top chunk is INV-2231 | Wrong sibling first | Finds INV-2213 if stored whole | The same confusion in a new domain |
| **Non-example:** B is supplied, but the answer says "error E-4012" | B first (right) | B found | A generation failure: the right chunk arrived and was misreported |

To diagnose a wrong answer, **read the chunks that were handed to the generator before blaming the generator**.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism  
> Why can a chunk about E-4012 outscore the chunk about E-4021 when the question names E-4021?

> [!check]- Answer & Why  
> Each whole text is compressed into one vector, and the score measures how those vectors line up. Two chunks on nearly the same subject can score close together. No step checks that the code matches, so other words can tip the order toward the sibling.

> [!question] 2. Discrimination  
> Classify each incident.
>
> - (a) A question about version 3.1 retrieves the notes for version 3.11 first.
> - (b) The correct price chunk is retrieved, but the answer states a different price.
> - (c) "I can't get into my account" finds no term match for a chunk titled "Sign-in failure".

> [!check]- Answer & Why
>
> - (a) **Look-alike identifier confusion.** A sibling version outranked the requested one.
> - (b) **Generation failure.** The needed evidence arrived, so retrieval did its job.
> - (c) **Lexical wording mismatch.** No identifier is involved. The question and chunk use different words for the same problem.

> [!question] 3. Novel transfer  
> A clinic has 200 almost identical instruction sheets, one for each device code such as `DV-108` and `DV-180`. A teammate proposes dense retrieval with $k = 5$: "The right sheet is bound to be in there." Is it? Propose a better design and a test for it.

> [!check]- Answer & Why  
> **It is not guaranteed.** With many near-identical sheets, five or more siblings can score above the right one. A larger $k$ improves the chance and also hands the generator more wrong sheets to confuse.
>
> **Design:** keep each device code as one term and look it up whenever the question contains one. Keep dense retrieval for questions that describe the device in words.
>
> **Test:** write one question per code with its correct sheet ID. For each method, count how often the correct sheet is ranked first. This tests your actual encoder and tokenizer.

> [!question] 4. Spiral link
>
> - (a) Would switching the worked example from dot product to distance put B first?
> - (b) What does AND over the posting lists of `error` and `e-4021` return?
> - (c) What does AND over *all* the question's terms return?

> [!check]- Answer & Why
>
> - (a) **No.** For unit vectors, squared distance is $2 - 2(\text{dot})$. A gets 0.080 and B gets 0.128, so A is still closer. The ranking is identical; the problem is where the vectors sit.
> - (b) $\{A, B\} \cap \{B\} = \{B\}$.
> - (c) **Nothing.** No chunk contains `how`, so requiring every term empties the result. Requiring the identifier is different from requiring every word.

### Retention Anchors

**Primitives**

- **Dense retrieval:** rank chunks by vector closeness.
- **Lexical retrieval:** find and rank chunks by shared terms.
- **Look-alike identifier confusion:** a sibling ID's chunk outranks the requested one.

**Causal edges**

- One vector per text and no equality test → a sibling can score higher.
- Wrong chunk supplied → an answer can be grounded and still wrong.
- Identifier kept whole as a term → lookup can separate siblings.
- Different wording → term matching can miss what dense retrieval finds.

**Refuted**

- "Dense retrieval replaces keyword search." The two use different evidence.
- "Keyword search is automatically exact." It depends on the tokenizer, spelling and how terms are weighted.
