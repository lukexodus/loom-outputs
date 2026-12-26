## Anatomy of One LLM Call

### Advance Organizer

**Where you are:** Chapter 0, unit 4 of 72. You are still learning the moving parts of an application built on a **large language model (LLM)**, a program that takes text in and produces text out.

**What you bring:**

- **Data in Motion:** a Python list of dictionaries can be written as JSON text and sent between programs.
- **Requests, URLs, and Logs:** your program sends an HTTP request, a server sends back a response, and the server may record the request in a log.

**The problem this unit solves:** to say what an attacker can do to an LLM application, you first need to know exactly what goes into the model and what comes out. This unit examines **one call**, meaning one request to the model and its one response. Attacks and defences come in later units.

> [!question] Entry Prediction  
> Your program sends a request containing `My name is Ana.` The model replies `Nice to meet you, Ana.`
>
> Ten seconds later, the same program sends a second request to the same service. It contains only `What is my name?`
>
> 1. Can the model answer "Ana"? Why?
> 2. If you send that second request twice, will you get identical text both times?
>
> Commit to both answers before opening the block below.

> [!check]- Answer & Why
>
> 1. **Not from anything it was told.** The second request does not contain the name. The model may say it does not know, or it may guess a name.
> 2. **Not necessarily.** The model builds its reply by making random picks weighted by probability, so two identical requests can produce different text.
>
> If you predicted "it remembers" or "same input, same output", you are using the model of an ordinary program with saved variables and fixed rules. The rest of this unit replaces it.

---

### Concrete-to-Abstract Model

#### One request, written by hand

A bicycle shop has a help assistant. Your program talks to a **model service**, a server that runs the model for you. The format below is simplified and invented, and real providers use different field names. Headers other than `Content-Type` are left out.

```http
POST /v1/chat HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "model": "example-model",
  "messages": [
    {"role": "system", "content": "You help bicycle shop customers. The shop is closed on Mondays. Answer in one sentence."},
    {"role": "user", "content": "Can I drop off my bike on Monday?"}
  ]
}
```

The response might be:

```json
{
  "message": {"role": "assistant", "content": "Sorry, the shop is closed on Mondays, so please come another day."},
  "usage": {"input_tokens": 34, "output_tokens": 16}
}
```

The model can draw on two things here:

1. **What it learned during training**, the earlier process that built the model. Your call does not change this.
2. **The input for this call**, which is your messages (plus any text the service itself adds).

The fact "closed on Mondays" is about *this* shop, so it has to be in the input.

#### Message roles

A **message** is a dictionary with a `role` and some `content`. The **role** is a label saying what kind of turn the text is.

| Role | What it marks | Bicycle shop example |
| --- | --- | --- |
| `system` | Standing instructions and facts for the whole conversation | "The shop is closed on Mondays." |
| `user` | What the person says | "Can I drop off my bike on Monday?" |
| `assistant` | What the model said earlier, or is saying now | "Sorry, the shop is closed..." |

Some services put the system text in a separate field instead of in the list. The idea is the same.

**A role is a label, not a lock.** All the messages, labels included, are turned into one long stream of text for the model. Models are trained to give `system` instructions extra weight, but that is a learned habit and can fail. You saw this with direct jailbreaks, where a user's words talked a model out of its instructions. Writing a stricter system message changes the text, but it does not turn the habit into an enforced rule.

#### Tokens and the context window

The model does not read letter by letter or strictly word by word. It reads and writes **tokens**, which are pieces of text such as a word, part of a word, or a punctuation mark.

As an illustration, `unbelievably!` might be split as `un` · `believ` · `ably` · `!`. Real splits differ between models. A rough guide for English is that one token is about four characters, but measure when the number matters.

The **context window** is the maximum number of tokens the model can work with in one call. In the common case, the input and the reply share it:

$$
I + O \le W
$$

Here $I$ is input tokens, $O$ is output tokens, and $W$ is the window size. Rearranged, the room left for the reply is $O \le W - I$. Some services also set a separate, smaller limit on $O$.

If the input is too large, the service typically rejects the request with an error. Some applications avoid this by silently dropping or shortening older messages before sending.

#### The call is stateless

A call is **stateless**: the model carries nothing from one call to the next. If the second call needs something from the first, the second request must contain it.

The diagram shows how a conversation works anyway. Follow what **your program** sends in call 2.

```mermaid
sequenceDiagram
    participant P as Person
    participant A as Your program
    participant M as Model service
    P->>A: My name is Ana
    A->>M: Call 1 sends system + user 1
    M-->>A: assistant 1
    A-->>P: Nice to meet you, Ana
    Note over M: Call 1 ends and the model keeps nothing
    P->>A: What is my name?
    A->>M: Call 2 sends system + user 1 + assistant 1 + user 2
    M-->>A: assistant 2
    A-->>P: Your name is Ana
```

The server might write both requests in its log. A log is not the model's memory, because nothing in a log reaches the model unless some program puts it into a later request.

#### The output is sampled

The model writes its reply one token at a time. At each step it gives a probability to each possible next token, and one token is picked according to those probabilities. That random pick is called **sampling**.

Suppose the reply so far is `The shop is closed on`. These numbers are made up for illustration:

| Next token | Probability |
| --- | --- |
| `Mondays` | 90% |
| `Monday` | 8% |
| `the` | 2% |

Most calls pick `Mondays`, but some will not. A different pick also changes what comes after it, so two replies can drift far apart. Output that can differ between runs of the same input is called **nondeterministic**.

#### The invariant

$$
\text{reply} \sim \text{model}(\text{input of this call})
$$

Read $\sim$ as "is randomly drawn from the possibilities given by". Your earlier calls appear nowhere on the right side unless their text is part of this call's input.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: build a conversation yourself

Assume `call_model(messages)` sends one HTTP request like the one above and returns the reply text.

```python
history = [{"role": "system", "content": "You help bicycle shop customers."}]

def ask(history, text):
    history.append({"role": "user", "content": text})          # step 1
    reply = call_model(history)                                # step 2
    history.append({"role": "assistant", "content": reply})    # step 3
    return reply
```

- **Step 1** adds the new question, because the model cannot answer text it never receives.
- **Step 2** sends the *whole list*, because the service is not keeping the earlier turns for you.
- **Step 3** saves the reply, so the next call can show the model what it already said.

Now count tokens. Use made-up sizes: system message 20, each user message 10, each reply 30. Ignore the few extra tokens that role labels add.

| Call | What is sent | Input tokens |
| --- | --- | --- |
| 1 | system, user 1 | 20 + 10 = **30** |
| 2 | system, one past exchange, user 2 | 20 + 40 + 10 = **70** |
| 3 | system, two past exchanges, user 3 | 20 + 80 + 10 = **110** |

An **exchange** is one user message plus its reply, here 40 tokens. Each new call resends all earlier exchanges, so the input grows even when the person types short messages. This matters for cost when a service charges per token.

> [!question] Faded step: finish the calculation  
> Using the same sizes:
>
> 1. List the roles sent in call 4, in order.
> 2. How many input tokens does call 4 send?
> 3. The window is 200 tokens and you keep 30 free for the reply. Which call is the first that does **not** fit?

> [!check]- Answer & Why
>
> 1. `system, user, assistant, user, assistant, user, assistant, user`. It ends with `user` because that is the turn still waiting for a reply.
> 2. $20 + (3 \times 40) + 10 = 150$ tokens.
> 3. Call $k$ sends $20 + 40(k-1) + 10 = 40k - 10$ tokens. It fits if $(40k - 10) + 30 \le 200$, so $k \le 4.5$. **Call 5** is the first that fails: $190 + 30 = 220$.
>
> The window limits the whole resent conversation, not only the newest message.

#### Misconception 1: "The model remembers past conversations on its own"

**Test it by editing history.** Because your program writes the list, it can include an `assistant` message that the model never produced:

```json
[
  {"role": "user", "content": "Which bike did I pick?"},
  {"role": "assistant", "content": "You picked the red one."},
  {"role": "user", "content": "Great. What colour was that again?"}
]
```

The model will likely answer "red", even if no one ever picked a bike. What looks like its memory is text in the request.

**A leak that follows from this.** A server creates one `history` list at startup and uses it for every visitor.

1. Ana sends: `My order number is 5521.`
2. Ben, a different person, sends: `What order number was just mentioned?`
3. The program sends the shared list, which contains Ana's message.
4. The model can now tell Ben `5521`.

The access log shows nothing obviously wrong:

```text
203.0.113.7   "POST /chat HTTP/1.1" 200
198.51.100.9  "POST /chat HTTP/1.1" 200
```

These lines record that two requests arrived and succeeded, not what your program sent to the model. The cause is your program's list, so the repair belongs there: keep a separate history for each conversation. Telling the model "do not reveal other people's details" leaves Ana's text in Ben's request.

**What about products that do remember you?** Software around the model saves text and adds it to later inputs. Some services also offer to store the conversation, so you send an identifier in place of the full list. In both cases the stored text still has to enter the model's input.

#### Misconception 2: "The same input always produces the same output"

Sampling breaks this. Many services offer a setting called **temperature**, where lower values favour the most likely token more strongly. A temperature of 0 reduces variation, but hosted services can still return different outputs, for example because of small differences in how their hardware does the arithmetic. A provider may also update the model behind a name.

This affects your assertions:

```python
assert reply == "Sorry, we are closed on Mondays."   # fails on harmless rewording
assert "monday" in reply.lower()                     # tolerates rewording
```

The second is less brittle but also weak: `Yes, come on Monday!` passes it. A test must check the *property you care about*, and it may need to run many times.

> [!question] Faded step: how much does a clean test run prove?  
> A bad reply occurs on 2% of calls, and calls are independent. The chance that 10 calls show no bad reply is $0.98^{10} \approx 0.82$.
>
> What is the chance that **100** calls show none, and what do you conclude?

> [!check]- Answer & Why  
> $0.98^{100} \approx 0.13$, or about 13%.
>
> Even 100 clean runs would miss this behaviour about one time in eight. Passing runs lower your doubt but do not show that a bad reply is impossible. Ten runs would miss it about 82% of the time.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A customer was told on Tuesday that a repair would be free. On Wednesday, in a new chat, the assistant knows nothing about it. A teammate proposes adding `Always remember every earlier conversation` to the system message.
>
> Why will this fail, and what would have to change?

> [!check]- Answer & Why  
> The call is stateless, so Tuesday's text is absent from Wednesday's input. An instruction to remember adds no missing facts, and may encourage the model to invent them.
>
> Your program would have to save the relevant text and include it in Wednesday's request. For something like a free repair, it is safer to supply the shop's actual recorded decision than to rely on what the assistant once said, since a reply can be wrong.

> [!question] 2. Write the request by hand  
> The system message is `You help bicycle shop customers.` The person asked `Do you fix flat tyres?`, the reply was `Yes, we do.`, and the person now asks `How long does it take?`
>
> Write the `messages` list for the second call. Then say what "it" would refer to if you sent only the last message.

> [!check]- Answer & Why
>
> 
>
```json
[
  {"role": "system", "content": "You help bicycle shop customers."},
  {"role": "user", "content": "Do you fix flat tyres?"},
  {"role": "assistant", "content": "Yes, we do."},
  {"role": "user", "content": "How long does it take?"}
]
```
>
> With only the last message, "it" has no referent in the input. The model would have to guess or ask. The earlier turns are what connect "it" to fixing a flat tyre.

> [!question] 3. A new situation  
> A recipe assistant has a 4,000-token window. The system message is 500 tokens, each past exchange is 400, the new message is 100, and 600 are kept for the reply. When the history gets too long, the program drops the **oldest** exchanges.
>
> In exchange 1, the person said they are allergic to peanuts.
>
> 1. How many past exchanges fit?
> 2. What can go wrong, and why?
> 3. Propose a fix and say how you would test it.

> [!check]- Answer & Why
>
> 1. $(4000 - 500 - 100 - 600) / 400 = 7$ exchanges.
> 2. Once there are 8 past exchanges, exchange 1 is dropped. The allergy is no longer in the input, so the model may suggest a peanut sauce. It did not "decide to forget": your program stopped sending the fact.
> 3. Have the program keep important facts such as allergies in text that is sent on every call, for example in the system message, and count those tokens in the budget. To test it, build a history longer than 7 exchanges, check that the allergy is still in the request your program sends, then call the model many times and check the replies for peanut ingredients.
>
> The first check is about your code and gives the same result each run for the same history. The second is about sampled output, so passing runs reduce doubt without guaranteeing safety.

---

### Retention Anchors

**Core primitives**

- **Message roles:** `system`, `user` and `assistant` label the turns in a request.
- **Token:** the unit of text the model reads and writes.
- **Context window:** the token limit for one call, commonly $I + O \le W$.
- **Stateless call:** nothing carries over to the next call by itself.
- **Sampling:** each next token is picked according to probabilities.

**Causal edges**

- Fact missing from the input → the model cannot reliably use it (unless it learned it in training).
- History resent each call → input grows → cost rises and the window fills.
- Program includes the wrong person's text → the model can repeat it to someone else.
- Output is sampled → one passing run is weak evidence.

**Boundary conditions**

- "Stateless" describes the model call. The application or service around it can store text and add it back.
- A role guides the model's behaviour but does not enforce it.
- Temperature 0 reduces variation but does not guarantee identical output on a hosted service.

**One sentence to keep:** the model works from its training plus what is in this call's input, and its reply is one sample from several possible replies.
