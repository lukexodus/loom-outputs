## One model call: raw request, raw reply, and why reruns differ

### Advance Organizer

**Where you are:** Chapter 0, unit 5 of 72. You will later build a harness, meaning a program that tests another program automatically. The thing it tests is a **model**, a program that takes text in and produces text out. This unit is your first direct contact with one.

**What you bring:** In ch00.it04 you opened a messy 50-row log and read its CSV rows and JSON strings without crashing on missing or malformed values.

**Problem solved:** A teammate says, "I tried it and the answer was right." You will be able to say what that one try shows, and collect more evidence from your own code.

> [!question] Entry Prediction  
> Your code sends a model exactly the same text 10 times. A setting called *temperature*, which controls variation, is at 0, its lowest value. What do you expect?
>
> - **A.** 10 identical replies, guaranteed
> - **B.** 10 different replies, guaranteed
> - **C.** Usually very similar replies, with no guarantee that they are identical
>
> Pick one and write down *why* before opening the answer.

> [!check]- Answer & Why  
> **C.** A low temperature strongly favors the top choice at each step of writing the reply. It does not control everything that happens on the provider's computers, where tiny calculation differences can change which choice comes out on top. The rest of this unit shows the mechanism.

### Concrete-to-Abstract Model

#### The case: one message, several replies

An online shop uses a model to sort customer messages. A program downstream accepts only `billing`, `shipping` or `other`. Here are four rows from its 50-row log. These rows are made up for teaching.

| row | customer message | reply | stop_reason |
| --- | --- | --- | --- |
| 7 | I was charged twice and my parcel still hasn't arrived. | `billing` | end_turn |
| 23 | *(same)* | `shipping` | end_turn |
| 31 | *(same)* | `Billing.` | end_turn |
| 44 | *(same)* | `This message mentions both a double charge and` | max_tokens |

There is one input and there are four behaviors. Row 31 has a capital letter and a period, so an exact match fails. Row 44 ran out of room in mid-sentence. The message also fits two labels, and nothing in the instructions says which should win.

#### Three pieces of text

- The **system message** holds your standing instructions, the same for every customer.
- The **user message** holds the input for this one call.
- The **completion** is the text the model writes back.

#### The raw request and the raw reply

An **API** (application programming interface) is a doorway that lets your program use a service on another computer. You send a **request** and receive a **response**.

A request has three parts: an address, **headers** (labels about the request, including your key) and a **body** (the content, written as JSON). Your **secret key** is a password-like string that says who is calling and who pays.

This is the body for Anthropic's API. Other providers use similar ideas with different field names.

```json
{
  "model": "claude-haiku-4-5-20251001",
  "max_tokens": 20,
  "temperature": 1.0,
  "system": "You label customer messages for an online shop. Reply with exactly one word: billing, shipping, or other.",
  "messages": [
    {"role": "user", "content": "I was charged twice and my parcel still hasn't arrived."}
  ]
}
```

A **token** is a chunk of text, often a word or part of a word. `max_tokens` caps how many the model may write.

A trimmed, illustrative response:

```json
{
  "role": "assistant",
  "content": [{"type": "text", "text": "billing"}],
  "stop_reason": "end_turn",
  "usage": {"input_tokens": 45, "output_tokens": 4}
}
```

- `content` is a **list** of blocks. The completion is in the block whose `type` is `text`.
- `stop_reason` says why writing stopped. `end_turn` means the model finished, and `max_tokens` means it hit your cap.
- `usage` counts the tokens, which is what you pay for.

#### The whole trip

```mermaid
flowchart LR
  S["System message"] --> Q["API request"]
  U["User message"] --> Q
  K["Secret key"] --> Q
  Q --> D["Model draws the next token"]
  D -->|"not finished"| D
  D -->|"finished or cap reached"| R["API response with completion"]
  R --> L["Your log: one row per call"]
```

#### Why reruns differ: the model draws

A calculator computes one result. A model writes one token at a time. At each step it gives every candidate token a weight, and one token is then **drawn** according to those weights. This is **sampling**.

Picture a bag of 100 tickets. If `billing` holds 60 tickets, `shipping` 30 and `Billing` 10, any of the three can come out. **Temperature** reshapes the ticket counts before the draw. Lowering it gives the leaders more tickets.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" width="100%" role="img" aria-label="Ticket shares at temperature 1.0, 0.5 and 0 (svg_diagram)" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Ticket shares at three temperatures (svg_diagram)</title>  
<text x="0" y="18" font-weight="bold">Tickets out of 100 for the first token (svg_diagram)</text>  
<text x="0" y="55">temperature 1.0</text>  
<rect x="130" y="38" width="240" height="26" fill="`#4c78a8`" />  
<rect x="370" y="38" width="120" height="26" fill="`#f58518`" />  
<rect x="490" y="38" width="40" height="26" fill="`#e45756`" />  
<text x="545" y="55">60 · 30 · 10</text>  
<text x="0" y="101">temperature 0.5</text>  
<rect x="130" y="84" width="313" height="26" fill="`#4c78a8`" />  
<rect x="443" y="84" width="78" height="26" fill="`#f58518`" />  
<rect x="521" y="84" width="9" height="26" fill="`#e45756`" />  
<text x="545" y="101">78 · 20 · 2</text>  
<text x="0" y="147">temperature 0</text>  
<rect x="130" y="130" width="400" height="26" fill="`#4c78a8`" />  
<text x="545" y="147">100 · 0 · 0</text>  
<rect x="130" y="180" width="14" height="14" fill="`#4c78a8`" />  
<text x="150" y="192">billing</text>  
<rect x="240" y="180" width="14" height="14" fill="`#f58518`" />  
<text x="260" y="192">shipping</text>  
<rect x="360" y="180" width="14" height="14" fill="`#e45756`" />  
<text x="380" y="192">Billing</text>  
</svg>

The counts are illustrative. Real calls do not show you this bag in the response above; you see only what was drawn. Because each drawn token becomes part of the text the model reads next, one different early draw can send the rest of the reply down another path.

**Invariant:** one call gives you one sample of behavior. The same request can give a different sample next time.

#### Temperature is not available everywhere

This matters before you run any code. In Anthropic's API version `2026-10-21`, sending `temperature` returns a 400 error (a "bad request" rejection), even at its default value. The newer Claude Haiku 5.5 also requires you to remove it. [platform.claude.com](https://platform.claude.com/docs/en/api/migration-2026-10-21)[platform.claude.com](https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide)

The code below therefore uses an older model, Claude Haiku 4.5, with API version `2023-06-01`, so that you can turn the setting. That model was listed as active when this was written. If it has been retired, remove the `temperature` line and use a current model. Sampling still happens at the default setting. [platform.claude.com](https://platform.claude.com/docs/en/about-claude/model-deprecations)

### Worked -> Faded Practice + Misconception Repair

#### Worked example: make one call

First, put your key in an **environment variable**, a named value held by your terminal session so that it stays out of your code. You get a key from the provider's developer console, and each call costs money.

```bash
export ANTHROPIC_API_KEY="paste-your-key-here"      # macOS or Linux
# $env:ANTHROPIC_API_KEY="paste-your-key-here"      # Windows PowerShell
```

Save this as `rerun.py`. Each `import` line loads a toolbox that comes with Python.

```python
import csv
import json
import os
import urllib.request

API_KEY = os.environ["ANTHROPIC_API_KEY"]
URL = "https://api.anthropic.com/v1/messages"
SYSTEM = ("You label customer messages for an online shop. "
          "Reply with exactly one word: billing, shipping, or other.")
MESSAGE = "I was charged twice and my parcel still hasn't arrived."
ALLOWED = ["billing", "shipping", "other"]

def call_model(user_text, temperature):
    body = {
        "model": "claude-haiku-4-5-20251001",
        "max_tokens": 20,
        "temperature": temperature,
        "system": SYSTEM,
        "messages": [{"role": "user", "content": user_text}],
    }
    headers = {
        "x-api-key": API_KEY,
        "anthropic-version": "2023-06-01",
        "content-type": "application/json",
    }
    request = urllib.request.Request(
        URL, data=json.dumps(body).encode("utf-8"), headers=headers)
    with urllib.request.urlopen(request, timeout=60) as response:
        return json.loads(response.read())

def extract_reply(data):
    for block in data.get("content", []):
        if block.get("type") == "text":
            return block.get("text")
    return None

data = call_model(MESSAGE, temperature=1.0)
print(json.dumps(data, indent=2))
print("reply:", extract_reply(data))
```

Run it with `python rerun.py` (on some computers, `python3 rerun.py`).

| Step | What the code does | Why |
| --- | --- | --- |
| 1 | Reads the key with `os.environ` | A key typed into a file gets shared along with the file. |
| 2 | Builds `body` as a dictionary | You can see every input that shapes the reply. |
| 3 | `json.dumps(...).encode("utf-8")` | The request travels as bytes of JSON text. |
| 4 | `urlopen` sends it; `json.loads` reads the answer | You get back a dictionary you already know how to handle. |
| 5 | Looks for the block of type `text` | The first block is not always the answer. |
| 6 | `.get(...)` and `return None` | A missing field gives a visible "no reply" value instead of a crash here. |

Step 5 is practical: on Claude Haiku 5.5, adaptive thinking is on by default, so a response can start with thinking blocks. A thinking block holds the model's working-out and comes before the answer. [platform.claude.com](https://platform.claude.com/docs/models/haiku-5-5/whats-new-haiku-5-5)

If the call itself fails, for example because of a wrong key, `urlopen` raises an error and you get a traceback. No completion was produced.

#### Faded step: rerun, save, count

Replace the last three lines of `rerun.py` with the code below and fill the two blanks. `range(1, 11)` gives the numbers 1 to 10.

> [!question] Fill the blanks
>
> 
>
```python
counts = {}   # reply text -> times seen
bad = 0       # replies the shop program cannot use

with open("reruns.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["run", "reply", "stop_reason", "raw_json"])
    for run in range(1, 11):
        data = call_model(MESSAGE, temperature=1.0)
        reply = extract_reply(data)
        writer.writerow([run, reply, data.get("stop_reason"), json.dumps(data)])
        # BLANK 1: record this reply in counts
        # BLANK 2: if the program cannot use it, add 1 to bad

print(counts)
print("unusable replies:", bad, "of 10")
```
>
> Before running it, predict how many different keys `counts` will have.

> [!check]- Answer & Why
>
> 
>
```python
        if reply in counts:
            counts[reply] = counts[reply] + 1
        else:
            counts[reply] = 1
        if reply not in ALLOWED:
            bad = bad + 1
```
>
> **Why blank 1:** the dictionary groups identical text, so `billing` and `Billing.` show up separately. That is correct, because your program treats them differently.
>
> **Why blank 2:** the check tests what the shop program accepts. `None`, `Billing.` and a cut-off sentence are all counted.
>
> **Why save `raw_json`:** later you can inspect a strange reply without paying for a new call, which might not reproduce it.
>
> **About your prediction:** you may see one key or several. If one option holds nearly all the tickets, 10 identical replies are unsurprising. That result does not show that the 11th will match.
>
> **What `bad` does not catch:** `billing` and `shipping` both count as usable, even if the shop wanted a particular one for this message.

Now change `temperature` to `0`, rename the output file so the first one is kept, and run again. Compare the two `counts`.

#### Misconception repair

**"A model is like a calculator: same input, same answer."** Sampling draws each token from weighted candidates. A repeated answer means that the draws happened to agree, or that one candidate dominated.

**"Temperature 0 guarantees identical outputs."** Temperature 0 asks for the top candidate every time. Anthropic's documentation says that results at temperature 0.0 are still not fully deterministic (deterministic means always giving the same result). [platform.claude.com](https://platform.claude.com/docs/it/api/php/messages/create)

One studied cause is that a provider processes your request in a group with other people's requests. Server load changes, so the size of that group changes too, and on many systems this slightly alters the arithmetic. If two candidates are nearly tied, a tiny difference swaps the winner. [simonwillison](https://simonwillison.net/random/pytorch/)

In one experiment on a large open model, 1,000 runs of one prompt at temperature 0 produced 80 different outputs. These were long replies. A one-word label has far fewer chances to split, but it still carries no guarantee. [webpages.charlotte.edu](https://webpages.charlotte.edu/rbunescu/courses/itcs6101/presentations/april28_p2.pdf)

**"I tried it once and it worked" or "this model tops the public leaderboard."** One try is one draw for one input. A leaderboard (a public ranking of models) scores other inputs under other instructions. Neither shows you what happens to *your* shop's messages. To learn that, you run your messages and read the replies.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate ran the shop message once at temperature 0, got `billing`, and wrote "fixed, it always says billing". In two or three sentences, explain what is wrong with the claim.

> [!check]- Answer & Why  
> One call is one sample, so it shows that `billing` *can* happen, not that it always will. Temperature 0 favors the top candidate, but server-side calculation differences can still change the result, especially between nearly tied candidates.
>
> A complete answer links the observation (one reply) to the mechanism (generation that is not guaranteed to repeat) and limits the claim.

> [!question] 2. Transfer: a new application  
> A library app sends: *"I'm borrowing this today, 25 December 2026, for 14 days."* The system message says to reply with only JSON in the form `{"due": "YYYY-MM-DD"}`.
>
> The app uses a model that rejects `temperature`. A colleague tested once and got `{"due": "2027-01-08"}`.
>
> **(a)** Design a rerun check: what do you send, save and test for each reply?  
> **(b)** One run returns the response below, and the colleague's line `data["content"][0]["text"]` crashes. Why?
>
> 
>
```json
{"content": [{"type": "thinking", "thinking": "", "signature": "..."}],
 "stop_reason": "max_tokens"}
```

> [!check]- Answer & Why  
> **(a)** Send the identical system and user messages many times, without `temperature`. Save the run number, reply, `stop_reason` and raw JSON. For each reply:
>
> 1. Check that text exists.
> 2. Parse it with `json.loads` inside `try/except`.
> 3. Check that the result is a dictionary with a `due` key.
> 4. Check that the value equals `"2027-01-08"`.
>
> Count the failures of each kind. Valid JSON can still hold a wrong date, so parsing alone is not enough. A reply wrapped in extra words or code-block marks fails parsing even if the date inside is right.
>
> You may conclude which behaviors you saw. You may not conclude that unseen behaviors cannot happen, or that other borrowing sentences work.
>
> **(b)** The only block is a thinking block, so it has no `"text"` key. The token cap was used up before any answer was written. Thinking tokens count toward `max_tokens`. Select blocks by `type`, record the missing reply as a failure, and give `max_tokens` more room. [platform.claude.com](https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide)

### Retention Anchors

**Core primitives**

- The system message is the standing instructions, the user message is this input, and the completion is the reply.
- A request is an address, headers with a secret key, and a JSON body. The response holds content blocks and a `stop_reason`.
- Sampling draws tokens according to weights, and temperature reshapes those weights.

**Causal edges**

- Token-by-token drawing → reruns can differ.
- Lower temperature → the leading candidate is favored more strongly → usually less variation.
- One early token differs → the rest of the reply can differ.
- Token cap reached → cut-off or missing answer.

**Boundary conditions**

- Temperature 0 does not guarantee identical replies.
- Some models and API versions reject `temperature` altogether.
- Identical replies in 10 runs do not rule out a different 11th.
- Reruns of one message tell you nothing direct about other messages.
- Never put your secret key in code, logs or screenshots. If it leaks, revoke it in the provider's console.

Next, you will look at what a count from a limited set of reruns can and cannot tell you.
