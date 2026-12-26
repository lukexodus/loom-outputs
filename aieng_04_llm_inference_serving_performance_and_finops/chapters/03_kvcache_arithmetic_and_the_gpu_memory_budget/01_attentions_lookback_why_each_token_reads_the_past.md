## Attention's Look-Back: Why Each Token Reads the Past

### Advance Organizer

You already know the generation loop: the model reads the tokens so far, picks one more, and repeats. You also know a transformer is a stack of layers doing matrix–vector work with fixed weights.

This unit answers the question between those two facts: **how do earlier tokens influence the next one?** The answer is a step inside the layers called **attention**. You need it before you can reason about what a serving GPU must have on hand for each request.

| You know | This unit adds |
| --- | --- |
| A layer multiplies a vector by a weight matrix | Some of those products make **queries, keys and values** |
| Output tokens are produced one at a time | Each one comes from a step that **looks back** |
| Weights are tensors of fixed size | The conversation is **not** inside them |

Here is an illustrative gateway log (made up, simplified) for one support chat:

```json
{"req":"a1","replica":"gpu-3","messages":["My kettle broke."],"reply":"Sorry to hear that."}
{"req":"a2","replica":"gpu-1","messages":["My kettle broke.","Sorry to hear that.","Can you replace it?"],"reply":"Yes, we can send a new kettle."}
```

> [!question] Entry Prediction  
> Request `a2` landed on `gpu-1`, which never handled `a1`. Both replicas run identical weights. Will `gpu-1` be able to tell that "it" means the kettle?
>
> - **A.** No. Only `gpu-3` heard about the kettle.
> - **B.** Yes. The weights learned about this kettle during `a1`.
> - **C.** Yes. The kettle is among the tokens sent in `a2`.
>
> Pick one and write a one-sentence reason.

> [!check]- Answer & Why  
> **C.** `a2` carries the earlier messages, so "kettle" is part of its input tokens.
>
> **A** assumes `gpu-3` privately holds the conversation in its model. **B** assumes answering `a1` changed the weights. Ordinary serving only *reads* weights. The rest of this unit shows how tokens in the input get used.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what does "it" point to?

Take the tiny token sequence `The` `kettle` `broke` `it`. (Real tokenizers may split text differently.)

The newest token is `it`. Alone, `it` says almost nothing. To continue sensibly, the model needs information from earlier tokens, mostly from `kettle`.

Attention gives each token three short lists of numbers (vectors):

| Vector | Plain-language job | Made by |
| --- | --- | --- |
| **Query** $q$ | "What am I looking for?" | token vector × $W_Q$ |
| **Key** $k$ | "What can I be matched on?" | token vector × $W_K$ |
| **Value** $v$ | "What do I hand over if matched?" | token vector × $W_V$ |

A **token vector** is the list of numbers that currently represents a token inside the model. $W_Q$, $W_K$ and $W_V$ are weight matrices. Making each vector is the matrix–vector product you already know.

The plain-language jobs are teaching labels. Real vectors are long, and their entries usually have no neat meaning.

#### Representational: the flow

```mermaid
flowchart LR
    X["Token vector: it"] -->|"times W_Q"| Q["Query of it"]
    E["Token vectors: The, kettle, broke"] -->|"times W_K"| K["Their keys"]
    E -->|"times W_V"| V["Their values"]
    Q --> S["Score each earlier token"]
    K --> S
    S --> P["Turn scores into shares"]
    P --> B["Blend the values by share"]
    V --> B
    B --> N["Helps predict the token after it"]
```

Note the last box. The query belongs to the newest token we **already have** (`it`). The result helps choose the token that comes **after** it.

#### Worked example, step 1: make the vectors

All numbers are invented and tiny so you can check them by hand.

$$
W_Q=\begin{bmatrix}1&1\\0&1\end{bmatrix}\quad W_K=\begin{bmatrix}1&0\\-1&1\end{bmatrix}\quad W_V=\begin{bmatrix}10&10\\-20&10\end{bmatrix}
$$

| Token | Token vector | Key | Value |
| --- | --- | --- | --- |
| `The` | [0, 0] | [0, 0] | [0, 0] |
| `kettle` | [1, 2] | [1, 1] | [30, 0] |
| `broke` | [−1, 1] | [−1, 2] | [0, 30] |

The token vector of `it` is [1, 1], so its query is $W_Q$ × [1, 1] = **[2, 1]**.

*Why do this first?* Matching needs a query and keys. Passing information along needs values.

(Real models also let `it` score itself. We leave that out to keep the table short.)

#### Worked example, step 2: score each earlier token

A score is a **dot product**: multiply matching entries, then add. It is the same operation as one row of a matrix–vector product.

| Earlier token | Query · key | Score |
| --- | --- | --- |
| `The` | 2×0 + 1×0 | 0 |
| `kettle` | 2×1 + 1×1 | **3** |
| `broke` | 2×(−1) + 1×2 | 0 |

*Why?* A higher score means this token's key matches what the query is looking for.

#### Worked example, step 3: turn scores into shares

We want positive shares that total 100%. Use this rule: give each token a weight of $2^{\text{score}}$, then divide by the total weight.

| Earlier token | $2^{\text{score}}$ | Share |
| --- | --- | --- |
| `The` | 1 | 1 ÷ 10 = 10% |
| `kettle` | 8 | 8 ÷ 10 = **80%** |
| `broke` | 1 | 1 ÷ 10 = 10% |

Real models use the same recipe with the number $e \approx 2.718$ in place of 2. It is called **softmax**. They also shrink the scores by a fixed constant first. We use 2 so the arithmetic stays clean.

#### Worked example, step 4: blend the values

$$
\text{blend} = 0.1\times[0,0] + 0.8\times[30,0] + 0.1\times[0,30] = [24,\ 3]
$$

The blend is mostly `kettle`'s value, with a little of `broke`'s. It is folded into the vector for `it` and passed onward. So `it` now carries information about the kettle.

*Why blend values and not keys?* Keys decide **how much** to take. Values are **what** gets taken.

#### Faded example: your turn

> [!question] Faded Step  
> Now the newest token is `that`, in `The kettle broke that`. Its query is **[−1, 1]**. The keys and values of the three earlier tokens are as in the table above.
>
> The score for `The` is (−1)×0 + 1×0 = 0. Find the other two scores, all three shares, and the blend.

> [!check]- Answer & Why
>
> - `kettle`: (−1)×1 + 1×1 = **0**
> - `broke`: (−1)×(−1) + 1×2 = **3**
> - Weights are 1, 1, 8, so shares are **10%, 10%, 80%**.
> - Blend = 0.1×[0, 0] + 0.1×[30, 0] + 0.8×[0, 30] = **[3, 24]**
>
> The earlier tokens did not change. A different query pulled different information from them, this time mostly from `broke`.

#### Abstract: the invariant rule

For the newest token:

1. **Score:** $\text{score}_i = q_{\text{new}} \cdot k_i$ for every token $i$ it is allowed to see.
2. **Share:** turn the scores into positive shares that total 1.
3. **Blend:** $\text{blend} = \text{share}_1 v_1 + \text{share}_2 v_2 + \dots$

**The rule:** a generation step needs the newest token's query **and** the keys and values of the earlier tokens it can see. Without those, there is nothing to score and nothing to blend.

### First-Principles Mechanism & Misconceptions

#### Why the look-back has to exist

The weights are the same whatever the user typed. So anything specific to *this* conversation must come from *this* request's tokens. Attention is the step that moves information between token positions.

#### Boundary conditions

- **Backward only.** In the text-generating models discussed here, a token sees itself and earlier tokens, never later ones.
- **Prefill obeys this too.** Prompt tokens are processed in parallel, but each one still looks only backward. Parallel does not mean "can see the future."
- **Soft matching.** Attention does not pick one winner. Every visible token gets some share, even if it is tiny.
- **Possible limits.** Some model designs restrict how far back certain layers can look. In those layers, "the past" means the allowed window.

#### Misconception: "The model stores the conversation inside its weights"

> [!question] Predict  
> Our toy attention step has three 2×2 weight matrices in FP16 (2 bytes per element). A user sends a very long message about kettles. How many bytes do these weights occupy before the message, and after it?

> [!check]- Answer & Why  
> **24 bytes both times.** 3 matrices × 4 elements = 12 elements, and 12 × 2 bytes = 24 bytes.
>
> The message adds no weights and changes none. It supplies token vectors, which the fixed matrices turn into queries, keys and values.

**Refute.** Three observations break the idea:

1. In the log, `gpu-1` resolved "it" without having handled turn 1.
2. Two users on one replica share the same weights, yet get answers about their own conversations.
3. Footprint = element count × bytes per element, and neither number changes when someone chats.

**Repair.** Weights are the **recipe**. The request's tokens are the **ingredients**. Queries, keys and values are what you get by applying one to the other.

```mermaid
flowchart TB
    W["One set of weights: W_Q, W_K, W_V"]
    A["Request A tokens: kettle chat"] --> QA["A's queries, keys, values"]
    B["Request B tokens: invoice chat"] --> QB["B's queries, keys, values"]
    W --> QA
    W --> QB
    QA --> RA["A looks back only at A"]
    QB --> RB["B looks back only at B"]
```

Even when A and B share a batched decode step, A's query should never score B's keys.

**Where the idea comes from.** Weights *do* hold general patterns learned in training, such as how pronouns tend to work. Training or fine-tuning changes them. A chat product that "remembers" you across sessions typically stores text outside the model and puts it back into the input.

### Contrasting Cases

| Case | What changes | What stays fixed | Result |
| --- | --- | --- | --- |
| Query of `it` | Query = [2, 1] | Earlier tokens, weights | Mostly `kettle`: [24, 3] |
| Query of `that` | Query = [−1, 1] | Earlier tokens, weights | Mostly `broke`: [3, 24] |
| `toaster` replaces `kettle` | One earlier token | Query of `it`, weights | Blend changes |

For the third row, suppose `toaster` has key [1, 1] and value [20, 10]. The shares stay 10/80/10, and the blend becomes $0.8\times[20,10] + 0.1\times[0,30] = [16, 11]$.

**Non-example: a dictionary lookup.**

|  | Dictionary | Attention |
| --- | --- | --- |
| Matching | Key matches exactly or not | Each key gets a score |
| Result | One stored value | A blend of many values |
| Where entries come from | Whatever the program inserted | Computed from token vectors using weights |

The shared word "key" is helpful only up to a point. An attention query does not need to equal any key.

**Non-example: a plain matrix–vector layer.** Multiplying only the vector for `it` by a weight matrix uses nothing from `kettle`. It transforms one position but does not look back.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking up: explain in three steps how the newest token gets information from earlier tokens. Say what the query, keys and values each do.

> [!check]- Answer & Why
>
> 1. Take the newest token's **query** and dot it with each visible token's **key** to get scores.
> 2. Turn the scores into positive shares that total 1 (softmax).
> 3. Blend the **values** using those shares.
>
> Queries and keys decide how much to take from each token. Values are what gets taken.

> [!question] 2. Discrimination  
> Which are **fixed weights**, and which are **computed for a particular request**?  
> (a) $W_K$ (b) the key of `kettle` (c) $W_Q$ (d) the query of `it` (e) the shares 10/80/10

> [!check]- Answer & Why  
> **Fixed:** (a) and (c). They are loaded with the model and read by every request.
>
> **Per request:** (b), (d) and (e). Each depends on the tokens in this input. Seeing the letter "K" or "Q" is not enough: $W_K$ is a matrix of weights, while a key is the *output* of using it.

> [!question] 3a. Novel calculation  
> A query is [1, 1]. Three tokens have keys [1, 0], [0, 1], [1, 1] and values [8, 0], [0, 4], [2, 6]. Using the $2^{\text{score}}$ rule, find the blend.

> [!check]- Answer & Why
>
> - Scores: **1, 1, 2**
> - Weights: 2, 2, 4 (total 8)
> - Shares: **25%, 25%, 50%**
> - Blend: [2, 0] + [0, 1] + [1, 3] = **[3, 4]**
>
> The third token scores one point higher, so under this rule it gets twice the share of each other token. It does not get everything.

> [!question] 3b. Novel transfer: a fallback incident  
> A primary model times out and your gateway falls back to another replica. The user asked "Can you replace it?" after discussing a kettle. The fallback replies "Replace what?" Its log shows:
>
> 
>
```json
{"route":"fallback","messages":["Can you replace it?"],"status":200}
```
>
> Diagnose the fault and name the fix.

> [!check]- Answer & Why  
> **Fault:** the fallback path dropped the earlier messages. With no `kettle` token in the input, there is no `kettle` key to match and no value to blend. Neither replica's weights hold this chat.
>
> **Fix:** make the fallback route send the required conversation history, and test that follow-up questions survive a failover.
>
> Status 200 only shows that the HTTP request succeeded. It does not show that the model received the right context.

> [!question] 4. Spiral link: matrix–vector product  
> With $W_K$ from the worked example, a new token vector is [2, 3]. Find its key, then its score against the query [2, 1]. About how many FLOPs does making the key take, using two FLOPs per weight?

> [!check]- Answer & Why
>
> - Row 1: 1×2 + 0×3 = 2
> - Row 2: (−1)×2 + 1×3 = 1
> - **Key = [2, 1]**
> - Score: 2×2 + 1×1 = **5**
> - FLOPs: 4 weights × 2 = **8**
>
> Making a key is ordinary layer arithmetic. What is new is what happens next: it gets compared with a query.

### Retention Anchors

**Primitives**

- **Attention:** the step where a token gathers information from itself and earlier tokens.
- **Query:** used to search. **Key:** used to be matched. **Value:** what is passed on.
- **Score → share → blend.**

**Causal edges**

- Token vector × weight matrix → query, key or value
- Query · key → score → share
- Shares × values → context for predicting the next token
- Missing history in the input → nothing from that history to look back at

**Refuted**

- ~~The conversation is stored in the weights.~~ Weights are fixed during ordinary serving. Conversation details come from the request's tokens.
- ~~Attention looks up one matching entry.~~ It blends values from all visible tokens.
