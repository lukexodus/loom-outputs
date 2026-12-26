## CFG Token Masking: Making Illegal Tokens Impossible

### Advance Organizer

This chapter is about **output contracts**: what your code requires of model text before using it.

| Move | When it acts | What you already know |
| --- | --- | --- |
| Validate | After the reply is written | Parse, then validate, then act |
| Repair | After a failed check | Feed the error back, cap attempts, escalate |
| **Constrain** | **While the reply is being written** | **This unit** |

The problem: a parser can only reject a bad reply after you have paid for all of it. Token masking stops the reply from going wrong in the first place.

Three refreshers:

- **Model call:** the model reads the text so far, gives each possible next token a percentage share, keeps no memory, and one token is then drawn.
- **Context-free grammar:** a set of production rules that say which sequences of symbols are legal. Rules may offer alternatives and may refer to themselves.
- **Parse–validate–act:** model text is untrusted until your code has checked it.

The list of all tokens a model can output is called its **vocabulary**.

### Entry Prediction

> [!question] Commit before reading on  
> A model has written `{"tool":` and must now name a tool as a quoted string. Its shares for the next token are:
>
| Token | Share |
| --- | --- |
| `refund_order` (no quotes) | 40% |
| `"get_order"` | 30% |
| `"refund_order"` | 20% |
| `Sure` | 6% |
| `}` | 4% |
>
> Your code forbids every token that would break the format. What are the new chances of each token? How many whole replies get thrown away?

> [!check]- Answer & Why  
> `"get_order"` has 60%, `"refund_order"` has 40%, and the rest have 0%. No reply is thrown away, because the illegal tokens are removed **before** the draw.
>
> Notice that the model's favorite looked like a refund, yet the most likely legal token is now a lookup. The next sections show why.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a run that fails three times

An agent is asked to refund order 42. The harness expects a JSON tool call. (This trace is illustrative.)

```text
step 1  model   -> Sure! {"tool":"refund_order","id":42}
        harness    PARSE FAIL at character 0: found "S"
step 2  model   -> {'tool':'refund_order','id':42}        (error fed back)
        harness    PARSE FAIL at character 1: single quote
step 3  model   -> {"tool":"refund_order","id":42,}       (error fed back)
        harness    PARSE FAIL: trailing comma
        attempt cap (3) reached -> escalate to human
result  refunds issued: 0     model calls paid for: 3
```

The parse boundary did its job, since nothing unsafe ran. But look for the **first divergence** in step 1: the very first token, `Sure`, was already illegal. Everything written after it was wasted.

#### Representational: write the rules down

Here is the format as a grammar. In this unit's tiny vocabulary, each token is exactly one symbol of the grammar, and we ignore spaces.

```text
call   → {  "tool"  :  name  ,  "id"  :  number  }
name   → "get_order" | "refund_order"
number → 17 | 42
```

Your **position in the grammar** is how far through these rules the text written so far has taken you. That position fixes the **allowed set**: the tokens that may legally come next.

| Written so far | Allowed set |
| --- | --- |
| nothing | `{` |
| `{` | `"tool"` |
| `{"tool"` | `:` |
| `{"tool":` | `"get_order"`, `"refund_order"` |
| `{"tool":"refund_order"` | `,` |
| `…,` | `"id"` |
| `…,"id"` | `:` |
| `…,"id":` | `17`, `42` |
| `…,"id":42` | `}` |
| `…,"id":42}` | only "end the reply" (a special token that means "I am finished") |

#### Representational: one position, step by step

A **token mask** is a yes/no mark on every token in the vocabulary: yes if it is in the allowed set, no otherwise. Think of a stencil laid over a board of tiles.

<!-- tapestry-visual:start id=ch02.it03.v1 -->
![Five token tiles under a translucent stencil. Only the quoted get_order (30%) and quoted refund_order (20%) tiles show through. The unquoted refund_order tile (40%), Sure (6%) and a closing brace (4%) are covered.](Attachments/ch02_it03_v1.png)
*The stencil hides every illegal tile, however large its share. Only the windows can be drawn from.*
<!-- tapestry-visual:end id=ch02.it03.v1 -->

The picture has two limits. A real stencil is one fixed sheet, but the mask is rebuilt at **every** token position. The windows also still show the old numbers, which must now be rescaled.

**Worked example** at `{"tool":`

1. **Find the allowed set from the position.** The rules require a `name` here, so the set is `"get_order"` and `"refund_order"`. You do this first because legality comes from the grammar, not from the shares.
2. **Cross out everything else.** `refund_order` (40%), `Sure` (6%) and `}` (4%) drop to 0%. A large share earns no exemption.
3. **Add up the survivors.** $30 + 20 = 50$. These no longer total 100%, so they are not yet usable chances.
4. **Divide each survivor by that total.** $30/50 = 60\%$ and $20/50 = 40\%$. This is **rescaling the surviving shares**. It restores a total of 100% and keeps the 3-to-2 preference between the survivors.
5. **Draw one token** from the rescaled shares, append it, and call the model again for the next position.

The 40% on the unquoted `refund_order` was **not** handed to the quoted `"refund_order"`. The mask reads only legality, not meaning.

#### Faded example: your turn

> [!question] Complete steps 2 to 5  
> Written so far: `{"tool":"refund_order","id":`
>
| Token | Share |
| --- | --- |
| `"42"` (in quotes) | 45% |
| `42` | 27% |
| `forty-two` | 14% |
| `17` | 9% |
| `}` | 5% |
>
> Step 1 is done: the allowed set is `17` and `42`. Find the new shares. Which tokens can now be chosen?

> [!check]- Answer & Why  
> Only `42` and `17` can be chosen. Their total is $27 + 9 = 36$, so `42` gets $27/36 = 75\%$ and `17` gets $9/36 = 25\%$.
>
> `"42"` is crossed out because it is a string, and this rule requires a number. Also note that `17`, the wrong order, keeps a real 25% chance. A legal reply can still refund the wrong order.

#### Abstract: the invariant rule

Call the model's share for token $t$ $p_t$, and the allowed set at this position $A$. The new share $q_t$ is:

$$
q_t = \begin{cases} \dfrac{p_t}{\text{sum of } p_a \text{ over all } a \text{ in } A} & \text{if } t \text{ is in } A \\[2ex] 0 & \text{if } t \text{ is not in } A \end{cases}
$$

```mermaid
flowchart LR
    A["Text so far"] --> B["Model: share for every token"]
    A --> C["Grammar: allowed set at this position"]
    B --> D["Mask: cross out the rest"]
    C --> D
    D --> E["Rescale survivors to 100%"]
    E --> F["Draw one token"]
    F -->|"append, then repeat"| A
```

### First-Principles Mechanism & Misconceptions

#### Why it works

A token with 0% share cannot be drawn. If every draw comes from the allowed set, the text can never leave the grammar's legal paths. The guarantee comes from your **code**, and holds however badly the model wanted something else.

In real libraries the crossing-out is usually applied to the model's raw scores, before they are turned into percentages. The final shares are the same.

#### Boundary conditions

- **One survivor** gets 100%, even if its original share was tiny.
- **Temperature** can change the balance among survivors, but cannot revive a token at 0%.
- **An empty allowed set** before the reply is finished means your grammar and vocabulary do not fit together. Raise an error.
- **Access is required.** Masking happens between the shares and the draw. If your harness only receives finished text, it cannot mask; the provider or the program running the model must do it.
- **Legal is not correct.** You can still get well-formed but wrong arguments. Keep validation, permission checks and protection against retried writes.

For debugging, it helps to record in your trace the survivors' total at each position (50 in the worked example). A very small total tells you the model was heading somewhere else and the mask forced a detour.

#### Misconception 1: "Constrained decoding regenerates until the output is valid"

> [!question] Predict  
> A model puts 95% of its share on legal tokens at each of the 9 positions in our object. Treat the positions as independent for this estimate. Without a mask, how often is a whole reply legal? With a mask?

> [!check]- Refute & Repair  
> **Without a mask:** $0.95^9 \approx 63\%$. About 37% of replies break somewhere. If three attempts were also independent, all three would fail about $0.37^3 \approx 5\%$ of the time.
>
> **With a mask:** 100% of completed replies follow the grammar, in one pass.
>
> **Repair:** retrying judges a *finished reply*. Masking restricts *each draw*. There is nothing to regenerate because an illegal token is never written.

#### Misconception 2: "Masking teaches the model the format"

> [!question] Predict  
> You run 1,000 masked calls, then turn the mask off. At `{"tool":`, given the same input as in the worked example, what share does unquoted `refund_order` have?

> [!check]- Refute & Repair  
> Still **40%**. The mask edits the list of shares *after* the model produces it. It changes nothing inside the model, and the model keeps no memory between calls.
>
> Within one reply, a forced token does become part of the text so far, so it affects later shares. That is new input, not learning.
>
> **Repair:** the mask is a filter, not a lesson. Still describe the format and the meaning of each tool in your messages, so the model's own shares favor sensible legal tokens.

### Contrasting Cases

#### Same shares, different position

Now use a recursive rule for a list of ids:

```text
idlist → [ items ]
items  → number | number , items
number → 17 | 42
```

To isolate the effect of position, hold the model's shares fixed. (A real model's shares would change too.)

| Token | Model share | After `[ 42` | After `[ 42 ,` |
| --- | --- | --- | --- |
| `]` | 40% | **80%** | 0% |
| `}` | 30% | 0% | 0% |
| `17` | 15% | 0% | **75%** |
| `,` | 10% | **20%** | 0% |
| `42` | 5% | 0% | **25%** |

A trailing comma such as `[42,]` is impossible: right after `,` the rules demand a number, so `]` is crossed out.

#### A forced choice

At the start of a `call`, suppose the shares are `Sure` 70%, a code-fence mark 22%, and `{` 8%. Only `{` is legal, so it goes from 8% to **100%**. The failure in step 1 of the trace can no longer happen.

#### Look-alikes that are not grammar masking

| Technique | Depends on position? | Guarantees the format? |
| --- | --- | --- |
| **Grammar token mask** | Yes | Yes, for completed replies |
| Non-example: retry until it parses | No, judges the whole reply | No, the cap can run out |
| Non-example: "Reply only with JSON" | No filtering at all | No, it only shifts shares |
| Non-example: one fixed banned-token list | No, same ban everywhere | No |

A fixed list cannot prevent a trailing comma. Banning `,` everywhere would also ban the commas you need.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, list what happens between "the model produces shares" and "a token is appended". What determines which tokens survive?

> [!check]- Answer & Why  
> Find the allowed set, set every other token to 0%, divide each survivor by the survivors' total, then draw. The **position in the grammar** determines the survivors. The shares only determine how the legal tokens divide the chance.

> [!question] 2. Discrimination  
> Your code receives a full reply, sees that the tool name is not allowed, deletes it, and asks again. Is this token masking?

> [!check]- Answer & Why  
> No. The illegal token was drawn and the whole reply was written before anything was checked. This is validate and repair. Masking would have given that token 0% before the draw.

> [!question] 3. Novel transfer: nesting  
> Grammar: `batch → { "ids" : [ items ] }`, with `items` and `number` as above. Written so far: `{ "ids" : [ 42`. Shares: `}` 40%, `17` 32%, `[` 20%, `,` 6%, `]` 2%. Give the new shares. Why is `}` treated this way?

> [!check]- Answer & Why  
> Allowed: `,` and `]`, totaling 8%. So `,` gets **75%** and `]` gets **25%**. Everything else gets 0%.
>
> `}` is illegal because `[` is the most recently opened bracket and must close first, as in your stack for matching brackets. Its 40% share is irrelevant. The survivors' total of only 8% is a warning worth recording in a trace.

> [!question] 4. Novel transfer: a read-only session  
> For a user with read permission only, you change the rule to `name → "get_order"`. Using the Entry Prediction shares, what happens? Can you now remove the permission check before writes?

> [!check]- Answer & Why  
> `"get_order"` goes from 30% to **100%**. Do **not** remove the check. The mask only controls text generated through this grammar; the code that performs writes must still enforce permission at the trust boundary.
>
> There is also a silent failure risk: a model heading toward a refund is forced into a lookup, and no error is raised. The reply looks perfectly normal.

> [!question] 5. Spiral link  
> The model has no memory and never sees the grammar through the mask. How does it "know" at the next position that `{` was forced?

> [!check]- Answer & Why  
> It does not know it was forced. The `{` is appended to the text so far, and the next model call reads that text like any other. The grammar supplies the allowed set, the model supplies shares, and your generation code connects the two.

### Retention Anchors

**Primitives**

- **Token mask:** a yes/no mark on every vocabulary token.
- **Allowed set:** the legal next tokens, fixed by the position in the grammar.
- **Rescaling:** divide each surviving share by the survivors' total.

**Causal edges**

- Text so far → position in the grammar → allowed set.
- Illegal token → 0% → cannot be drawn → completed text follows the grammar.
- Fewer survivors → each survivor's share rises or stays the same.
- Legal format ↛ right tool, right id, or permission to act.

**Refuted**

- "It retries until valid." It filters before every draw.
- "It teaches the model." It changes the shares used for the draw, not the model.

**Next:** you will build a grammar-guided generator that runs this loop yourself.
