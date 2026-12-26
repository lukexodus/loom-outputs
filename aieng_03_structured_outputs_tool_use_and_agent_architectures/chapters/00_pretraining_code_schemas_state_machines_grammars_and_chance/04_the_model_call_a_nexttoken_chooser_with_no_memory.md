## The Model Call: A Next-Token Chooser With No Memory

### Advance Organizer

**Where this sits.** You will be building programs that use a language model to carry out multi-step work. A **model** here is a program whose internal numbers were set by training on a very large amount of text, and which continues whatever text you give it. This unit covers one call to it.

**What you bring.**

- From ch00.it03: your program sends a request, gets back a reply with a status code (or times out), and a database insert or update is a side effect that persists.
- From arithmetic: a set of percentage shares adds up to 100%.

**The problem.** This log is a constructed illustration of a script that updates a records table. It is not a captured run.

```text
CALL 1  sent   : "DOC-17 is the Reyes building permit. It is waiting for a
                  signature. Write its status line."
        reply  : 200  "DOC-17: waiting for signature."

CALL 2  sent   : "It has now been signed. Write the new status line.
                  Start with the document ID."
        reply  : 200  "DOC-001: signed."

SCRIPT         : update row DOC-001, status = "signed"    (1 row changed)
```

Both requests succeeded and no exception was raised, yet the wrong document is now marked as signed. A real model might instead reply that it doesn't know which document you mean. This log shows the harmful case.

> [!question] Entry Prediction  
> What did the model receive during call 2? Choose one and give your reason.
>
> - **A.** Both messages, because they came from the same script and the same account.
> - **B.** Only the second message.
> - **C.** The second message, plus what the model saved in its memory during call 1.

> [!check]- Answer & Why  
> **B.** A call receives what that request contains. The script sent only the second message, so "It" pointed to nothing. The model still had to continue the text, and you asked it to start with an ID, so it produced something shaped like an ID. A status code of 200 says the request was handled. It says nothing about whether the content is right.

---

### Concrete-to-Abstract Model

#### 1. Tokens

The model does not read or write letter by letter, or always word by word. It uses **tokens**: small pieces of text such as a short word, part of a word, a space attached to a word, or a punctuation mark.

`unsigned permit.` might be split as `un` · `signed` ·  `permit` · `.`

This split is illustrative, and different models split text differently. Tokens matter because size limits and prices are counted in them.

#### 2. Next-token shares

Suppose the text so far is `The permit is waiting for a`. The model gives each possible next token a percentage **share**. These numbers are made up to keep the arithmetic small.

| Next token | Share |
| --- | --- |
| `signature` | 70% |
| `reply` | 20% |
| `review` | 10% |

Then **one token is drawn**, where a bigger share makes a token more likely to be picked. Think of 100 raffle tickets: 70 say `signature`, 20 say `reply`, 10 say `review`. The drawn token is added to the text, and the model works out **new** shares for the longer text. (The raffle stops matching at this point, because a real raffle drum does not refill with different tickets after each draw.)

```mermaid
flowchart TD
    A["Text so far"] --> B["Model gives each next token a share"]
    B --> C["Draw one token"]
    C --> D{"End token drawn, or length limit reached?"}
    D -- No --> E["Add the token to the text"]
    E --> A
    D -- Yes --> F["Send the finished reply"]
```

The **end token** is a special token meaning "stop here." A whole reply is this loop repeated. There is no separate step where the model checks your database or confirms a fact.

#### 3. Temperature: a dial on the shares

**Temperature** reshapes the shares before the draw.

- **Below 1:** big shares get bigger, so replies vary less.
- **Equal to 1:** shares stay as they are.
- **Above 1:** shares move closer together, so replies vary more.
- **0:** by definition, always take the biggest share.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 270" width="100%" role="img" aria-label="Temperature reshapes next-token shares (svg_diagram)">  
<title>Temperature reshapes next-token shares (svg_diagram)</title>  
<line x1="20" y1="210" x2="600" y2="210" stroke="#888" stroke-width="1" />  
<g fill="`#4c78a8`"><rect x="50" y="46" width="34" height="164" /><rect x="250" y="84" width="34" height="126" /><rect x="450" y="116" width="34" height="94" /></g>  
<g fill="`#f58518`"><rect x="90" y="197" width="34" height="13" /><rect x="290" y="174" width="34" height="36" /><rect x="490" y="160" width="34" height="50" /></g>  
<g fill="`#54a24b`"><rect x="130" y="206" width="34" height="4" /><rect x="330" y="192" width="34" height="18" /><rect x="530" y="174" width="34" height="36" /></g>  
<g fill="#888" font-size="13" font-family="sans-serif" text-anchor="middle">  
<text x="67" y="40">91%</text><text x="107" y="191">7%</text><text x="147" y="200">2%</text>  
<text x="267" y="78">70%</text><text x="307" y="168">20%</text><text x="347" y="186">10%</text>  
<text x="467" y="110">52%</text><text x="507" y="154">28%</text><text x="547" y="168">20%</text>  
<text x="107" y="232">T = 0.5 (sharper)</text><text x="307" y="232">T = 1 (unchanged)</text><text x="507" y="232">T = 2 (flatter)</text>  
</g>  
<g font-size="13" font-family="sans-serif"><rect x="170" y="248" width="12" height="12" fill="`#4c78a8`" /><text x="188" y="259" fill="#888">signature</text><rect x="280" y="248" width="12" height="12" fill="`#f58518`" /><text x="298" y="259" fill="#888">reply</text><rect x="370" y="248" width="12" height="12" fill="`#54a24b`" /><text x="388" y="259" fill="#888">review</text></g>  
</svg>

**You may not be able to turn this dial.** The current Claude documentation says to leave `temperature` out, and that from API version 2026-10-21, sending it gets a 400 error on all models. So you learn the dial here on made-up shares, and the script below does not set it. Other model services may still offer it, so check their documentation. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/working-with-messages)

#### 4. The message list is the input

A request carries text in labelled parts:

| Label | Who it speaks for | Example |
| --- | --- | --- |
| **system** | Your standing instructions | "You write status lines for a records office." |
| **user** | The person or script asking | "DOC-17 is waiting for a signature." |
| **assistant** | The model's earlier replies, sent back by you | "DOC-17: waiting for signature." |

Together these are the **message list**. In Claude's API, `system` is a separate field beside the list, but it is part of the same input.

The model also has general knowledge from training, such as what a permit is. It does **not** get your table, your variables or your earlier calls unless their content is in the request.

```mermaid
sequenceDiagram
    participant S as Your script
    participant M as Model
    S->>M: Call 1 sends user message 1
    M-->>S: Reply 1 about DOC-17
    Note over M: Nothing from call 1 carries over
    S->>M: Broken call 2 sends user message 2 only
    M-->>S: Reply about an unknown document
    S->>M: Fixed call 2 sends user 1, assistant 1, user 2
    M-->>S: Reply can refer to DOC-17
```

#### 5. The context window

The **context window** is the most tokens a model can handle in one call. The system prompt, all the messages and the reply being generated all count toward it. Since you resend the history each time, the input grows with every exchange. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/context-windows)

**The invariant:** *what a call can use = what training put into the model + what this request contains.* The request and its reply must fit in the window.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example A: apply temperature 0.5

Start with 70, 20, 10. At $T = 0.5$, the rule is to square each share and then rescale so the total is 100%.

| Step | signature | reply | review | Why |
| --- | --- | --- | --- | --- |
| Start | 70 | 20 | 10 | The model's shares |
| Square | 4900 | 400 | 100 | Squaring widens the gaps |
| Divide by total, 5400 | 91% | 7% | 2% | Shares must add to 100% |

(At $T = 2$ you would take square roots instead, then rescale the same way.)

> [!question] Faded step  
> The shares are 60, 30, 10. Apply $T = 0.5$. The squares are 3600, 900 and 100. Finish it, and say what happened to the leader.

> [!check]- Answer & Why  
> The total is 4600, giving about **78%, 20%, 2%**. The leader rose from 60% to 78% because squaring rewards larger numbers more. The other tokens are still possible, only less likely.

#### Worked example B: one real call, then a second that keeps context

**Setup.**

1. Create an **API key** (a secret password for your program) in the Claude Console at platform.claude.com. Calls are billed.
2. Install the request library with `pip install requests`.
3. Store the key in an **environment variable**, a named value kept outside your file. On macOS or Linux, type `export ANTHROPIC_API_KEY="your-key"`. In Windows PowerShell, type `$env:ANTHROPIC_API_KEY="your-key"`.
4. Save the code below as `call.py` and run `python call.py` in the same window.

```python
import os
import requests

URL = "https://api.anthropic.com/v1/messages"
HEADERS = {
    "x-api-key": os.environ["ANTHROPIC_API_KEY"],
    "anthropic-version": "2026-10-21",
}
SYSTEM = "You write one-line status updates for a records office."

def call_model(messages):
    body = {
        "model": "claude-haiku-5-5",
        "max_tokens": 1024,
        "system": SYSTEM,
        "messages": messages,
    }
    try:
        response = requests.post(URL, headers=HEADERS, json=body, timeout=30)
    except requests.exceptions.Timeout:
        print("No reply within 30 seconds")
        return None
    if response.status_code != 200:
        print("Request failed:", response.status_code, response.text)
        return None
    return response.json()

def reply_text(data):
    text = ""
    for block in data["content"]:
        if block["type"] == "text":
            text = text + block["text"]
    return text

messages = [
    {"role": "user", "content": "DOC-17 is the Reyes building permit. "
                                "It is waiting for a signature. Write its status line."}
]
first = call_model(messages)

if first is not None:
    print("Reply 1:", reply_text(first))
    print("Stopped because:", first["stop_reason"])
    print("Tokens in:", first["usage"]["input_tokens"])

    messages.append({"role": "assistant", "content": first["content"]})
    messages.append({"role": "user", "content": "It has now been signed. Write the new status line."})
    second = call_model(messages)

    if second is not None:
        print("Reply 2:", reply_text(second))
        print("Tokens in:", second["usage"]["input_tokens"])
```

[Verified] The script's flow was run with a stand-in reply in place of the service. [Unverified] It has not been run against the live service, so your reply wording and token counts will be your own.

| Part | Why it is there |
| --- | --- |
| `headers` | Extra labels on the request: who you are, and which version of the API rules you follow |
| `json=body` / `response.json()` | Sends your dictionary as text, and turns the reply text back into a dictionary |
| `max_tokens` | Caps the output. A reply that hits it is cut off, and `stop_reason` reads `max_tokens` |
| `timeout` and status check | The same protection you used for any request in ch00.it03 |
| Loop over `content` | The reply is a list of blocks. This model may put a `thinking` block (its working-out) first, so pick the text block by its type rather than its position |
| Two `append` lines | They put call 1 into call 2's input |
| `usage` | Reports how many tokens the call used [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/working-with-messages) |

> [!question] Faded step  
> A third request is needed: "Now write the same status in Filipino." After `second` arrives, which lines do you add before calling `call_model` again?

> [!check]- Answer & Why
>
> 
>
```python
messages.append({"role": "assistant", "content": second["content"]})
messages.append({"role": "user", "content": "Now write the same status in Filipino."})
third = call_model(messages)
```
>
> The first line matters because "the same status" refers to reply 2. Without it, the model would see your follow-up questions but not its own latest answer. These lines belong inside `if second is not None:`, since a failed call gives you nothing to append.

**Fixing the opening failure.** Sending the history helps the model refer to DOC-17. For the database write, go further: keep the ID in your own variable, such as `doc_id = "DOC-17"`, and update that row. Your program already knows the ID, so it should not depend on the model to repeat it.

#### Worked example C: will it fit?

Use a tiny made-up window of **1,000 tokens**. The system text is 50, each user message is 100, and each full reply is 150.

| Call | Input | Input + full reply | Result |
| --- | --- | --- | --- |
| 1 | 150 | 300 | Fits |
| 2 | 400 | 550 | Fits |
| 3 | 650 | 800 | Fits |
| 4 | 900 | 1,050 | Reply cut after 100 tokens |
| 5 | 1,100 | (none) | Request rejected |

Each row adds the previous reply and a new user message. Call 5 adds only 200, because reply 4 was cut at 100. The four accepted calls used $150 + 400 + 650 + 900 = 2100$ input tokens in total, because old text is sent and counted again every time.

On current Claude models, an input that is already too big gets a 400 "prompt is too long" error, while a reply that runs into the limit partway stops with the reason `model_context_window_exceeded`. Real windows are far larger: Claude Haiku 5.5 lists 1M tokens. Bigger input is not automatically better, since accuracy and recall can degrade as the token count rises. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/context-windows)[platform.claude.com](https://platform.claude.com/docs/models/haiku-5-5)

> [!question] Faded step  
> The window is 2,000 tokens, the system text 100, each user message 200 and each reply 300. Which is the first call whose reply cannot finish?

> [!check]- Answer & Why  
> **Call 4.** The inputs are 300, 800, 1,300 and 1,800. Call 4 has only $2000 - 1800 = 200$ tokens of room for a 300-token reply. You must count the reply as well as the input.

#### Misconception 1: "The model remembers earlier calls by itself."

It does not. By default the Messages API keeps nothing between requests, so you send the whole conversation each time. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/working-with-messages)

A chat app can seem to remember because the app sends the history for you. Some services can also store history or saved notes on their side. That stored text still has to be supplied to the model as input. The memory belongs to the software around the model.

#### Misconception 2: "Temperature zero guarantees identical runs."

Temperature 0 fixes the **picking rule** (take the biggest share). It does not guarantee that the **shares** come out exactly the same each time. Computers round decimals, so the order of adding can change the result. Run this:

```python
print((0.1 + 0.2) + 0.3)   # 0.6000000000000001
print(0.1 + (0.2 + 0.3))   # 0.6
```

A shared server processes requests from many users in groups. The group size changes with how busy the server is, which can change the order of the arithmetic. If two tokens are nearly tied, a tiny difference can switch the winner, and every later token then follows from a different text. [simonwillison](https://simonwillison.net/random/pytorch/)

On current Claude models you cannot set temperature at all, so plan for wording to vary. In your code, check the facts you need (is the status one you accept?) instead of expecting the same sentence twice.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A script handles 40 complaint letters. For each letter it makes a new call whose only message is "Is this one more urgent than the previous one?" followed by the letter. All 40 calls return status 200. Why are the answers worthless, and what would you send instead?

> [!check]- Answer & Why  
> Each call contains one letter, so there is no "previous one" to compare with. The model will still produce fluent text, because producing likely tokens is what it does, and status 200 only reports that the request was handled.
>
> Put **both letters** in the same user message and label them A and B. Keep the current most urgent letter in your own variable, and compare each new letter with it. Resending all earlier letters would also supply the context, but the input would grow on every call and could eventually overflow the window.

> [!question] 2. Transfer to a new case  
> A teammate builds a room-booking assistant. Turn 1: "I need Room B on Monday." Turn 2: "Make it Tuesday." Their test sets temperature to 0 on some other service and requires the reply to match a saved sentence exactly. Name two problems, and write the message list for turn 2.

> [!check]- Answer & Why  
> **Problem 1:** if turn 2 sends only "Make it Tuesday", the model cannot know what "it" is.
>
> **Problem 2:** temperature 0 does not guarantee identical text, so the exact-match test can fail even when the booking is right. Test the facts instead: the room is B and the day is Tuesday.
>
> 
>
```python
messages = [
    {"role": "user", "content": "I need Room B on Monday."},
    {"role": "assistant", "content": first_reply},
    {"role": "user", "content": "Make it Tuesday."},
]
```
>
> Here `first_reply` holds the earlier reply. With the script above, that is `first["content"]`.

---

### Retention Anchors

**Core primitives**

- **Token:** the piece of text a model reads and writes.
- **Shares and temperature:** one token is drawn at a time, and temperature reshapes the shares.
- **Message list:** system, user and assistant text that you send with each call.
- **Context window:** the token limit for the input and reply together.

**Causal edges**

- Fact missing from both training and the request → the model cannot know it → it may fill the gap with something plausible.
- You resend the history → the model can use it → each call gets larger and costs more.
- Nearly tied shares or a random draw → wording can differ between runs.

**Boundary conditions**

- Status 200 means the request was handled, not that the answer is correct.
- Temperature 0 is not a promise of identical output, and current Claude models do not accept the setting.
- Values your program already knows, such as record IDs, should stay in your program's variables.
