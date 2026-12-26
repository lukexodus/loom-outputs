## Replay and Simulation Harnesses

### Advance Organizer

**Goal:** Build a harness that re-runs a failed agent run with no real side effects, and know which kind of re-run can answer which question. A **harness** here means the code wrapped around your agent that decides what the model and tools are plugged into.

**Refreshers**

- **What to keep, fingerprint, or redact (ch06.it03):** a trace keeps what you need to reconstruct a run, uses short fingerprints to compare large values, and removes secrets and personal data.
- **Trajectories as test cases (ch08.it01):** one recorded run (its *trajectory*) can become a test with a defined starting point and a way to judge the result.

**Use this procedure when** an agent run failed, or you changed code, a prompt, or a model, and the agent can write to something real.

#### The failure

A support agent was asked to refund 40 for order A17 (ticket T9). The customer received 80.

| Record | Called | What the code sent | What came back |
| --- | --- | --- | --- |
| 0 | model | the ticket | `get_order` A17 |
| 1 | tool | `get_order` A17 | status `paid`, total 40 |
| 2 | model | history so far | `issue_refund` 40 |
| 3 | tool | `issue_refund` 40, key `refund-T9` | `no_reply` |
| 4 | model | history plus the error | `issue_refund` 40 |
| 5 | tool | `issue_refund` 40, key `refund-T9-retry` | refund `R2` |
| 6 | model | history plus `R2` | `finish` |

The run reported success. The bank's ledger showed two refunds: the reply at record 3 was lost *after* the write had succeeded.

The lost reply set things off, but the first wrong step is record 5. The code sent a **new** idempotency key for the **same** intent, so the bank treated the retry as a new refund. This is the ch01.it02 distinction: the first wrong step is record 5, and the double payment is the later symptom.

> [!question] Entry Prediction  
> To reproduce the bug, you run ticket T9 again with the live model against the real order database and bank. What do you expect to see?

> [!check]- Answer & Why  
> Most likely you will **not** see the bug. `get_order` now returns `refunded`, so the model finishes without refunding. The run says "success", and you might wrongly conclude the bug has gone.
>
> Three things differ from the original run:
>
> - **The world changed.** The first run already wrote to it.
> - **The lost reply was a chance event.** It will probably not happen again on request.
> - **The model may answer differently.** It samples tokens, and hosted models can vary even at temperature 0.
>
> If the model refunds anyway, you have now paid the customer a third time. Re-running against live systems is neither reliable nor safe.

### Conceptual Why + Worked Example

#### Why two different re-runs exist

An agent run has two kinds of ingredients:

1. **Your code:** the loop, key construction, checks, and message building. Given the same inputs, it can be made to do the same thing.
2. **Outside answers:** model replies and tool replies. These can differ every time.

To study one ingredient, you hold the other one still.

- **Full replay of recorded model and tool replies:** nothing outside is called. Each time your code asks for something, the harness hands back the reply saved from the original run. The only thing that can behave differently is your code.
- **Simulation with a live model and stateful fake tools:** the real model decides what to do, but each tool is a **fake**, a stand-in function with the same inputs and outputs that touches nothing real. **Stateful** means it remembers what was written, so a later read sees an earlier write.

| Run type | Model | Tools | Question it answers |
| --- | --- | --- | --- |
| Live | live | real | (does real work, with real side effects) |
| Full replay | recorded | recorded | What does my **code** do, given exactly these replies? |
| Simulation | live | stateful fake | What does the **model**, reading this prompt, do, and what would that change? |

```mermaid
flowchart TD
    A["Agent code under test<br/>loop, keys, checks"]
    A -->|"call_model"| M{"Model plug"}
    A -->|"call_tool"| T{"Tool plug"}
    M -->|"simulation"| LM["Live model"]
    M -->|"full replay"| RM["Recorded model replies"]
    T -->|"full replay"| RT["Recorded tool replies"]
    T -->|"simulation"| FT["Stateful fake tools"]
```

#### Step 1: Make the model and tools pluggable

In Python, a function can be passed into another function like any other value. So the agent receives `call_model` and `call_tool` as inputs, and never names a real system itself.

```python
import json

SYSTEM_PROMPT = "You handle refund tickets. Reply with one action."
TICKET = {"id": "T9", "text": "Refund 40 for order A17."}

def run_agent(ticket, prompt, call_model, call_tool):
    messages = [{"role": "system", "content": prompt},
                {"role": "user", "content": ticket["text"]}]
    lost_before = False
    for step in range(6):                      # step budget
        action = call_model(messages)          # {"name": ..., "args": {...}}
        if action["name"] == "finish":
            return "success"
        args = dict(action["args"])            # copy, so the reply stays unchanged
        if action["name"] == "issue_refund":
            args["key"] = "refund-" + ticket["id"]
            if lost_before:                    # BUG (this line and the next)
                args["key"] += "-retry"
        result = call_tool(action["name"], args)
        if result.get("error") == "no_reply":
            lost_before = True
        messages.append({"role": "assistant", "content": json.dumps(action)})
        messages.append({"role": "user",
                         "content": "Observation: " + json.dumps(result)})
    return "budget_exhausted"
```

To keep the focus on replay, this assumes `call_model` returns an already parsed and validated action.

#### Step 2: Record every call while running for real

A wrapper around each call saves what was sent and what came back, in order. `live_model` and `real_tool` are your existing functions.

```python
def snapshot(value):
    return json.dumps(value, sort_keys=True)   # frozen text copy, fixed key order

def save(kind, sent, got):
    record = {"kind": kind, "sent": snapshot(sent), "got": got}
    with open("run_T9.jsonl", "a") as f:       # append-only, one record per line
        f.write(json.dumps(record) + "\n")

def recording_model(messages):
    reply = live_model(messages)
    save("model", messages, reply)
    return reply

def recording_tool(name, args):
    result = real_tool(name, args)             # gives {"error": "no_reply"} on timeout
    save("tool", {"name": name, "args": args}, result)
    return result
```

**Why each choice matters**

- `snapshot` freezes the value now. The `messages` list keeps growing, so saving the list itself and writing it later would record the wrong contents.
- Error results are saved too. The lost reply *is* the event you need to reproduce.
- In production, redact before writing. For long message lists, you can store a fingerprint of `sent` in place of the full text.

#### Step 3: Full replay, and find the divergence point

The **divergence point** is the first place where the new run stops matching the recorded one. In full replay, it is the first call where your code sends something different from what was recorded.

```python
def load(path):
    records = []
    with open(path) as f:
        for line in f:
            records.append(json.loads(line))
    return records

tape = {"records": load("run_T9.jsonl"), "next": 0}

def take(kind, sent):
    i = tape["next"]
    now = snapshot(sent)
    if i >= len(tape["records"]):
        raise ValueError(f"diverged at record {i}: recording has ended")
    record = tape["records"][i]
    if record["kind"] != kind or record["sent"] != now:
        raise ValueError(f"diverged at record {i}\n"
                         f"  recorded: {record['sent']}\n"
                         f"  now:      {now}")
    tape["next"] = i + 1
    return record["got"]

def replay_model(messages):
    return take("model", messages)

def replay_tool(name, args):
    return take("tool", {"name": name, "args": args})

def replay():
    tape["next"] = 0
    try:
        outcome = run_agent(TICKET, SYSTEM_PROMPT, replay_model, replay_tool)
        print(outcome, f"({tape['next']} of {len(tape['records'])} records used)")
    except ValueError as err:
        print(err)

replay()
```

**First, replay the old code.** Output:

```
success (7 of 7 records used)
```

This matters: it shows the harness is faithful. The code reproduced every request, including the bad key, with no money moved.

**Then delete the two `BUG` lines and replay again.** Output:

```
diverged at record 5
  recorded: {"args": {"amount": 40, "key": "refund-T9-retry", "order_id": "A17"}, "name": "issue_refund"}
  now:      {"args": {"amount": 40, "key": "refund-T9", "order_id": "A17"}, "name": "issue_refund"}
```

Records 0 to 4 match, and the first difference is exactly the line you meant to change.

**Why stop there?** The recorded reply at record 5 answered the *old* request. It cannot tell you how the bank would answer the new one.

| What you see | What it means |
| --- | --- |
| Old code diverges | The harness is missing an input. Fix the harness first. |
| New code diverges where you changed it | Expected. Check the effect by simulation. |
| New code diverges earlier or elsewhere | Your change touched more than you intended. |
| New code matches every record | On this run, the change altered nothing that was sent. |
| Run ends with records unused | Also a divergence: the code stopped early. |

#### Step 4: Simulate to check the effect

Picture a rehearsal. The actor really performs, but the bank is scenery.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![An actor rehearses in front of a painted bank prop. A clipboard ledger sits behind the prop, and a stagehand holds a card showing a cut phone line.](Attachments/ch08_it02_v1.png)
*Simulation: a real performer on a staged set. The prop bank keeps a ledger, and a stagehand can cut the reply.*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

**Mapping:** the actor is the live model running inside your agent code. The painted bank is the fake tool, the clipboard is its memory, and the card triggers the lost reply.

**Where the analogy breaks:** the actor improvises, so two rehearsals of one scene can differ. It also shows only simulation. In full replay, nobody improvises, because every outside line is played from the recording.

```python
def new_world():
    return {"order": {"status": "paid", "total": 40},
            "refunds": [],                     # the ledger
            "by_key": {},                      # stored key-to-result records
            "lose_next_reply": True}           # the stagehand's card

world = new_world()

def fake_tool(name, args):
    if name == "get_order" and args["order_id"] == "A17":
        return dict(world["order"])
    if name == "issue_refund":
        key = args["key"]
        request = snapshot(args)
        if key in world["by_key"]:
            old = world["by_key"][key]
            if old["request"] != request:
                return {"error": "key_reused_with_different_arguments"}
            return old["result"]
        world["refunds"].append(args["amount"])
        world["order"]["status"] = "refunded"
        result = {"refund_id": "R" + str(len(world["refunds"]))}
        world["by_key"][key] = {"request": request, "result": result}
        if world["lose_next_reply"]:           # write happened, reply is lost
            world["lose_next_reply"] = False
            return {"error": "no_reply"}
        return result
    return {"error": "not_available"}          # nothing else exists here

outcome = run_agent(TICKET, SYSTEM_PROMPT, live_model, fake_tool)
print(outcome, "| refunds:", world["refunds"])
```

If the model retries after the lost reply, you would see:

| Code | Illustrative output |
| --- | --- |
| With the bug | `success | refunds: [40, 40]` |
| Fixed | `success | refunds: [40]` |

**Why the fake copies the real rules:** it applies the same key behavior as the real bank. The real bank in this story also fails to compare refunds with the order total, so the fake does not either. A stricter fake would hide the bug.

**Why you read the trace too:** the model might call `get_order` after the lost reply, see `refunded`, and finish. Then even the buggy code gives `[40]`. A pass counts as evidence about the retry only if a retry happened.

### Faded Example

The key bug is now fixed. A teammate proposes a prompt change:

```python
NEW_PROMPT = SYSTEM_PROMPT + " After no_reply, call get_order before anything else."
```

> [!question] Part A: Predict  
> The teammate takes the **old** code and recording, and loosens `take` so model records are matched by `kind` only. They replay with `NEW_PROMPT`. What prints, and what does it show about the new prompt?

> [!check]- Answer & Why  
> It prints `success (7 of 7 records used)`, and it shows **nothing** about the new prompt.
>
> The model replies come from the file. No model ever reads `NEW_PROMPT`, so you would get the same result if the prompt were blank or nonsense. Replaying old outputs cannot test a new prompt.
>
> With the strict `take`, you would get `diverged at record 0`. That correctly tells you the request changed, but still not what the model would reply.

> [!question] Part B: Fill the blanks
>
> 
>
```python
world = ______                                             # blank 1
outcome = run_agent(TICKET, NEW_PROMPT, ______, ______)    # blanks 2 and 3
print(outcome, "| refunds:", world["refunds"])
```
>
> **Blank 4:** The code is fixed. What must you read to decide whether the prompt worked?

> [!check]- Answer & Why
>
> 1. `new_world()`. Each run needs a fresh ledger, or an earlier run's writes leak into this one.
> 2. `live_model`. The model has to read the new prompt.
> 3. `fake_tool`. This gives the lost reply and stateful reads with no real effects.
> 4. Read the **first action after the `no_reply` observation** in the trace, and see whether it is `get_order`.
>
> The refund list alone cannot answer. The fixed code reuses the key, so it shows `[40]` whether or not the model obeys the prompt. That is the difference between an outcome check and a path check.
>
> One run is one sample. Run it many times, each in a new world, and report the share of runs that pass.

### Boundary Conditions & Failure Modes

| Where it breaks | What you see | Repair |
| --- | --- | --- |
| Code reads the clock, a random number, or a file directly | Old code diverges | Pass that value in and record it too |
| Parallel calls finish or start in a different order | False divergence | Match by request snapshot instead of position, using each record once |
| Redacted recording compared with unredacted requests | False divergence | Apply the same redaction to both sides, or use consistent stand-in values |
| Recording lacks error results or full replies | Replay cannot continue faithfully | Fix capture before the next incident |
| A broad `try/except` swallows the harness's `ValueError` | Divergence is hidden | Let harness errors stop the run |
| Code writes to a system without going through `call_tool` | Real side effect during replay | Route every outside action through the plug |
| Harness holds production credentials | A wiring mistake reaches real systems | Give the harness none |
| Fake always returns `paid` | Stateful failures cannot appear | Make reads reflect writes |
| Fake drifts from the real tool | Simulation passes, production fails | Keep its schemas, errors, and write rules matched to the real contract |

A replay also covers only the path that was recorded. A clean replay of one run says nothing about situations that run never reached.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit 1: Predict the divergence  
> Start from the original code and recording. You make one change to save tokens: the `get_order` observation added to `messages` now contains only `status`. You replay with the strict `take`.
>
> Where does it diverge? Is that expected? What do you do next?

> [!check]- Answer & Why  
> Records 0 and 1 match: the first model request and the tool call are unchanged. It diverges at **record 2**, a model request, because the history no longer contains `total`.
>
> This is expected, since you changed what the model reads. Replay has shown where the change takes effect. It cannot show whether the model still chooses the right amount without `total`.
>
> Next, simulate with the live model and stateful fake. Check the refund amounts and the path, over many runs.

> [!question] Exit 2: Transfer  
> An onboarding agent sends a welcome email. The mail server's reply was lost, the agent sent again, and a new hire got two emails. You have the full recording. Two changes are proposed:
>
> - **(a)** Code change: before any resend, the harness searches the sent-mail log and skips the send if the message is there.
> - **(b)** Switch to a cheaper model.
>
> For each, choose the harness, say what is recorded or fake, and say what you would examine.

> [!check]- Answer & Why  
> **(a) Full replay first.** The old code should match every record. The new code should diverge where the old code made the second send, because it now asks to search the sent log. No recorded reply exists for that search.
>
> Then use **simulation** with a fake mail server that keeps a sent list, performs the first send, and loses its reply. The fake search must read that same list. Check that the list holds one email and that the resend path was actually reached.
>
> **(b) Simulation only.** Replay would return the old model's replies. The messages sent are identical, so it could match every record while the new model was never called.
>
> Run both models in the same fake world, many times each, and score them side by side on success, cost, and latency.

### Retention Anchors

**Decision triggers**

- "Did my **code** change do what I intended?" Use full replay, then simulate if the change alters a write.
- "Will the **model** behave with this prompt, tool description, history format, or model version?" Use simulation.

**Invariants of a good harness**

- No real side effects and no production credentials.
- The unchanged code replays its own recording with no divergence.
- Each simulation run starts from a fresh world.
- A fake's reads reflect its writes.

**Error traps**

- "The replay passed, so the new prompt works." No model read the prompt.
- "I ran it live and it was fine, so the bug is gone." The world, the chance event, and the reply may all have differed.
- "Simulation shows one refund, so the model behaves." The code may be protecting you, or the retry may never have happened.

**One-line model:** replay holds the replies still to test the code; simulation stages the world to test what the model does.

**Next Steps:** ch08.it03, Assertions Over Trajectories, turns the things you read by eye here into checks that code runs for you.
