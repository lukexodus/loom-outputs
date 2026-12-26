# Course Blueprint: AIEng 03 — Structured Outputs Tool Use and Agent Architectures

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen multi-step operational workflow with external API and database side effects, architect and implement a bounded, observable agentic system from scratch—selecting workflow vs loop topology, enforcing schema/grammar-constrained outputs, idempotent tool contracts (including MCP-style tool server schemas and read/write permission tiers), structured trace instrumentation, context compaction, step/cost budgets, and trajectory replay evaluation—unaided, without agent frameworks.
- **Assumed Prerequisites:** Reading technical English, Arithmetic with whole numbers, fractions, decimals, and percentages, Rearranging a single linear equation, Basic computer use: creating, editing, and saving plain text files
- **Detected Pre-Training Gaps:** Writing and running small Python programs: values, collections, functions, branches, loops, and exceptions, Request/response APIs, timeouts, database tables, and the difference between reads and writes, How an LLM call works: tokens, next-token choice, message lists, and the context window, JSON syntax and JSON Schema validation mechanics, Finite-state machine notation, Context-free grammar notation and why nested structure needs a stack, Chance arithmetic for chains of steps, reasoned by counting runs

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Code You Will Write: Values, Collections, and Functions"]
    ch00_it02["ch00.it02: Branches, Loops, and Errors"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: APIs and Databases: Requests, Rows, and Side Effects"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: The Model Call: A Next-Token Chooser With No Memory"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: JSON and JSON Schema: Shapes Written as Rules"]
    ch00_it01 --> ch00_it05
    ch00_it06["ch00.it06: Validating by Hand, Then in Code"]
    ch00_it02 --> ch00_it06
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Finite-State Machines: Legal Moves Only"]
    ch00_it02 --> ch00_it07
    ch00_it08["ch00.it08: Context-Free Grammar Notation: Rules That Nest"]
    ch00_it05 --> ch00_it08
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: Chances in a Chain: Counting Runs"]
    ch00_it02 --> ch00_it09
    ch01_it01["ch01.it01: The Bare Tool Loop: The Model Proposes, Your Code Acts"]
    ch00_it02 --> ch01_it01
    ch00_it03 --> ch01_it01
    ch00_it04 --> ch01_it01
    ch00_it05 --> ch01_it01
    ch01_it02["ch01.it02: Reading a Trace: Where Did It First Go Wrong?"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Failure Trace 1: Malformed and Misleading Tool JSON"]
    ch00_it06 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Failure Trace 2: The Infinite Retry Loop"]
    ch00_it02 --> ch01_it04
    ch01_it02 --> ch01_it04
    ch01_it05["ch01.it05: Failure Trace 3: The Silent Duplicate Write"]
    ch00_it03 --> ch01_it05
    ch01_it02 --> ch01_it05
    ch01_it06["ch01.it06: Failure Trace 4: The Unpermissioned Tool-Server Call"]
    ch00_it03 --> ch01_it06
    ch01_it02 --> ch01_it06
    ch01_it07["ch01.it07: Failure Trace 5: Context-Window Rot"]
    ch00_it04 --> ch01_it07
    ch01_it02 --> ch01_it07
    ch01_it08["ch01.it08: Failure Trace 6: Compounding Step Errors"]
    ch00_it09 --> ch01_it08
    ch01_it02 --> ch01_it08
    ch01_it09["ch01.it09: Mixed Triage: Name the Failure and the Missing Mechanism"]
    ch01_it03 --> ch01_it09
    ch01_it04 --> ch01_it09
    ch01_it05 --> ch01_it09
    ch01_it06 --> ch01_it09
    ch01_it07 --> ch01_it09
    ch01_it08 --> ch01_it09
    ch02_it01["ch02.it01: The Parse–Validate–Act Boundary"]
    ch00_it06 --> ch02_it01
    ch01_it03 --> ch02_it01
    ch02_it02["ch02.it02: Bounded Repair Loops"]
    ch01_it04 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: CFG Token Masking: Making Illegal Tokens Impossible"]
    ch00_it04 --> ch02_it03
    ch00_it08 --> ch02_it03
    ch02_it01 --> ch02_it03
    ch02_it04["ch02.it04: Build a Grammar-Guided Generator"]
    ch00_it07 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: From Schema to Grammar: What the Mask Can and Cannot Enforce"]
    ch00_it06 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: When Constraints Still Fail: Truncation, Refusal, and Forced Guesses"]
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: Valid but Wrong: Semantic Checks Against Ground Truth"]
    ch00_it03 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch02_it08["ch02.it08: Designing Decision Schemas"]
    ch02_it07 --> ch02_it08
    ch03_it01["ch03.it01: Who Picks the Next Step?"]
    ch01_it01 --> ch03_it01
    ch01_it08 --> ch03_it01
    ch03_it02["ch03.it02: Chains, Gates, and Routers"]
    ch02_it08 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Finite-State Orchestration"]
    ch00_it07 --> ch03_it03
    ch02_it01 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Budgets: Steps, Tokens, Money, and Time"]
    ch00_it04 --> ch03_it04
    ch01_it04 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Detecting No Progress"]
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: ReAct Versus a Fixed Workflow: Run Both"]
    ch03_it02 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Parallel Steps and Orchestrator–Worker Splits"]
    ch03_it06 --> ch03_it07
    ch03_it08["ch03.it08: Self-Reflection Versus Grounded Verification"]
    ch02_it07 --> ch03_it08
    ch03_it03 --> ch03_it08
    ch03_it09["ch03.it09: Role-Playing Agents Versus One Modular State Machine"]
    ch03_it07 --> ch03_it09
    ch03_it08 --> ch03_it09
    ch03_it10["ch03.it10: Choosing the Simplest Sufficient Topology"]
    ch03_it09 --> ch03_it10
    ch04_it01["ch04.it01: The Tool Contract"]
    ch02_it08 --> ch04_it01
    ch03_it03 --> ch04_it01
    ch04_it02["ch04.it02: Errors as Data"]
    ch02_it02 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Timeouts, Backoff, and Retry Budgets"]
    ch03_it04 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Idempotency Keys: Writes That Are Safe to Repeat"]
    ch01_it05 --> ch04_it04
    ch03_it05 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Closing the Check-Then-Write Gap"]
    ch04_it04 --> ch04_it05
    ch04_it06["ch04.it06: Partial Failure: Journals and Compensation"]
    ch03_it03 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch04_it07["ch04.it07: Unknown Outcomes and Failing Closed"]
    ch04_it06 --> ch04_it07
    ch04_it08["ch04.it08: Preview, Approve, Commit"]
    ch03_it05 --> ch04_it08
    ch04_it07 --> ch04_it08
    ch05_it01["ch05.it01: Why a Tool Protocol: Host, Client, Server"]
    ch00_it03 --> ch05_it01
    ch04_it01 --> ch05_it01
    ch05_it02["ch05.it02: Advertising Capabilities and Schemas"]
    ch00_it05 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Calls, Results, and Two Error Channels"]
    ch04_it02 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: State Handles and Pausing for Input"]
    ch04_it08 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Read and Write Permission Tiers"]
    ch01_it06 --> ch05_it05
    ch05_it03 --> ch05_it05
    ch05_it06["ch05.it06: Annotations Are Claims, Not Guarantees"]
    ch04_it04 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch05_it07["ch05.it07: Prompt Injection and the Confused Deputy"]
    ch05_it06 --> ch05_it07
    ch05_it08["ch05.it08: Build and Attack Your Own Tool Server"]
    ch05_it04 --> ch05_it08
    ch05_it07 --> ch05_it08
    ch06_it01["ch06.it01: From Print Statements to Spans"]
    ch01_it02 --> ch06_it01
    ch03_it03 --> ch06_it01
    ch06_it02["ch06.it02: Instrument the Harness"]
    ch03_it05 --> ch06_it02
    ch05_it03 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: What to Keep, Fingerprint, or Redact"]
    ch04_it06 --> ch06_it03
    ch05_it07 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Per-Tool Latency: Where the Time Goes"]
    ch03_it07 --> ch06_it04
    ch06_it02 --> ch06_it04
    ch06_it05["ch06.it05: Token Efficiency and Cost per Success"]
    ch03_it04 --> ch06_it05
    ch06_it02 --> ch06_it05
    ch06_it06["ch06.it06: Failure Attribution"]
    ch01_it09 --> ch06_it06
    ch06_it04 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: Run-Level Metrics and Alerts"]
    ch01_it08 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch07_it01["ch07.it01: Budgeting the Context Window"]
    ch01_it07 --> ch07_it01
    ch06_it05 --> ch07_it01
    ch07_it02["ch07.it02: Anatomy of Context Rot"]
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Shrink Results at the Source"]
    ch04_it01 --> ch07_it03
    ch05_it04 --> ch07_it03
    ch07_it01 --> ch07_it03
    ch07_it04["ch07.it04: State Lives Outside the Prompt"]
    ch04_it06 --> ch07_it04
    ch07_it02 --> ch07_it04
    ch07_it05["ch07.it05: Compaction That Preserves Commitments"]
    ch07_it03 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Testing Compaction With Probes"]
    ch02_it07 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch07_it07["ch07.it07: Isolating Context With Scoped Calls"]
    ch03_it09 --> ch07_it07
    ch07_it05 --> ch07_it07
    ch08_it01["ch08.it01: Trajectories as Test Cases"]
    ch06_it07 --> ch08_it01
    ch08_it02["ch08.it02: Replay and Simulation Harnesses"]
    ch06_it03 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Assertions Over Trajectories"]
    ch04_it08 --> ch08_it03
    ch05_it05 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Fault Injection"]
    ch02_it06 --> ch08_it04
    ch04_it07 --> ch08_it04
    ch05_it07 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Trials, Pass Rates, and Luck"]
    ch00_it09 --> ch08_it05
    ch08_it03 --> ch08_it05
    ch08_it06["ch08.it06: Model Judges and Their Limits"]
    ch03_it08 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Capstone I: Architect for an Unseen Workflow"]
    ch03_it10 --> ch08_it07
    ch04_it08 --> ch08_it07
    ch05_it06 --> ch08_it07
    ch07_it04 --> ch08_it07
    ch08_it01 --> ch08_it07
    ch08_it08["ch08.it08: Capstone II: Build From a Blank File"]
    ch02_it05 --> ch08_it08
    ch05_it08 --> ch08_it08
    ch06_it03 --> ch08_it08
    ch07_it05 --> ch08_it08
    ch08_it07 --> ch08_it08
    ch08_it09["ch08.it09: Capstone III: Break, Attribute, Fix, Defend"]
    ch06_it06 --> ch08_it09
    ch07_it06 --> ch08_it09
    ch08_it04 --> ch08_it09
    ch08_it06 --> ch08_it09
    ch08_it08 --> ch08_it09
```

## Chapter 0: Pre-Training: Code, Schemas, State Machines, Grammars, and Chance *(Pre-Training)*

Installs the raw materials (runnable code, side effects, model calls, JSON Schema, state machines, grammars, and chained chance) from which every later mechanism is built.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Code You Will Write: Values, Collections, and Functions | `procedural` | Values and variables (text, numbers, booleans), Dictionaries and lists, Functions with inputs and return values, Running a script and reading its output | Basic computer use: creating, editing, and saving plain text files | Printing a value is the same as returning it | - |
| `ch00.it02` | Branches, Loops, and Errors | `procedural` | Conditional branches, Counted and condition-controlled loops, Exceptions and try/except | ch00.it01 | A while loop stops by itself once the job is basically done; try/except also catches wrong results that raise no error | - |
| `ch00.it03` | APIs and Databases: Requests, Rows, and Side Effects | `mixed` | Request and reply with status codes and timeouts, Database tables, rows, and basic queries (read, insert, update), Side effect: a change that persists outside the program | ch00.it02 | A timeout means the server did nothing | - |
| `ch00.it04` | The Model Call: A Next-Token Chooser With No Memory | `mixed` | Tokens, Next-token shares and sampling with temperature, Message list (system, user, assistant) as the only input, Context window limit | ch00.it03, Arithmetic with whole numbers, fractions, decimals, and percentages | The model remembers earlier calls by itself; Temperature zero guarantees identical runs | - |
| `ch00.it05` | JSON and JSON Schema: Shapes Written as Rules | `mixed` | JSON syntax and value types, type, properties, and required, Nested objects and arrays with items | ch00.it01 | Listing a field under properties makes it required; Any valid JSON satisfies the schema | - |
| `ch00.it06` | Validating by Hand, Then in Code | `procedural` | enum constraints, Closed objects (additionalProperties: false), Recursive validation walk (a function that calls itself), Error path to the offending value | ch00.it02, ch00.it05 | Extra fields are rejected by default; A value that passes validation must be true | - |
| `ch00.it07` | Finite-State Machines: Legal Moves Only | `procedural` | States and events, Transition table, Terminal and rejecting outcomes | ch00.it02 | A state machine is just a flowchart, so any step may follow any step | - |
| `ch00.it08` | Context-Free Grammar Notation: Rules That Nest | `conceptual` | Production rules with alternatives, Recursive rules, Stack for matching nested brackets | ch00.it05, ch00.it07 | A fixed pattern or state table can check JSON of any depth | - |
| `ch00.it09` | Chances in a Chain: Counting Runs | `procedural` | Chance as a share of many runs, simulated with random draws, Multiplying shares for steps that do not affect each other, Chance of at least one failure | ch00.it02, Arithmetic with whole numbers, fractions, decimals, and percentages | A chain is as reliable as its weakest single step | - |

## Chapter 1: Watching Agents Fail: Traces Before Theory

Build the smallest model-and-tool loop by hand, then dissect failing runs so that every later mechanism answers a failure the learner has already seen.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The Bare Tool Loop: The Model Proposes, Your Code Acts | `procedural` | Tool call as model-written text, Harness that parses and dispatches, Observation appended to the message list | ch00.it02, ch00.it03, ch00.it04, ch00.it05 | The model itself runs the tool or reaches into the database | `concept_diagram`: A sealed booth (the model) that can only pass paper slips through a slot to a clerk (the harness), who alone holds the keys to the database cabinet and the outside phone line. |
| `ch01.it02` | Reading a Trace: Where Did It First Go Wrong? | `procedural` | Execution trace, Step boundary, First divergence versus later symptom | ch01.it01 | The step that shows the error is the step that caused it | - |
| `ch01.it03` | Failure Trace 1: Malformed and Misleading Tool JSON | `mixed` | Parse failure, Shape failure, Well-formed but wrong arguments | ch00.it06, ch01.it02 | Writing 'reply only in JSON' in the prompt guarantees parseable output | - |
| `ch01.it04` | Failure Trace 2: The Infinite Retry Loop | `mixed` | Blind retry, An unchanged request tends to repeat the mistake, Missing stop condition | ch00.it02, ch01.it02 | The model will notice it is repeating itself and stop | - |
| `ch01.it05` | Failure Trace 3: The Silent Duplicate Write | `conceptual` | Lost reply after a successful write, Retried write, Silent failure with no error raised | ch00.it03, ch01.it02 | No exception means the run was correct | `scene`: A courier has delivered a parcel, but the signed receipt blows away; the sender, seeing no receipt, dispatches an identical second parcel while the first already sits on the recipient's table. |
| `ch01.it06` | Failure Trace 4: The Unpermissioned Tool-Server Call | `conceptual` | Tool server: a separate program that runs actions on request, Instructions hidden in fetched content (prompt injection), Missing permission check on a write | ch00.it03, ch01.it02 | A system-prompt rule is an access control | - |
| `ch01.it07` | Failure Trace 5: Context-Window Rot | `conceptual` | History growth per step, Diluted or truncated constraints, Stale observations | ch00.it04, ch01.it02 | A larger context window removes forgetting problems | - |
| `ch01.it08` | Failure Trace 6: Compounding Step Errors | `procedural` | Per-step success rate, End-to-end success as a repeated product, Step count as a design choice | ch00.it09, ch01.it02 | Ten 95%-reliable steps give a roughly 95%-reliable task; Step failures never influence one another, so the product is exact | - |
| `ch01.it09` | Mixed Triage: Name the Failure and the Missing Mechanism | `mixed` | Failure taxonomy, Failure-to-mechanism mapping | ch01.it03, ch01.it04, ch01.it05, ch01.it06, ch01.it07, ch01.it08 | One better prompt can fix all six failures | - |

## Chapter 2: Output Contracts: Validate, Repair, Constrain

Turn model text into a contract that is checked after generation, enforced during generation by token masking, and still verified against ground truth.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | The Parse–Validate–Act Boundary | `procedural` | Trust boundary between model text and code, Parse, then validate, then act, Typed result: accepted object or structured error | ch00.it06, ch01.it03 | If the text parses as JSON it is safe to use | - |
| `ch02.it02` | Bounded Repair Loops | `procedural` | Feeding the validation error back, Attempt cap, Fallback or human escalation | ch01.it04, ch02.it01 | Each retry is a fresh chance at the average success rate; Retrying enough times is sure to succeed | - |
| `ch02.it03` | CFG Token Masking: Making Illegal Tokens Impossible | `conceptual` | Token mask, Allowed set determined by the position in the grammar, Rescaling the surviving shares | ch00.it04, ch00.it08, ch02.it01 | Constrained decoding means regenerating until the output happens to be valid; Masking teaches the model the format | `annotated_object`: A board of token tiles, each marked with its share, covered by a punched stencil so only grammar-legal tiles show through; the highest-share tile sits hidden under the stencil. |
| `ch02.it04` | Build a Grammar-Guided Generator | `procedural` | Grammar state, Push and pop for nesting, Tokens that span several grammar symbols | ch00.it07, ch02.it03 | Each token corresponds to exactly one JSON symbol | - |
| `ch02.it05` | From Schema to Grammar: What the Mask Can and Cannot Enforce | `mixed` | Schema-to-grammar compilation (state table if non-recursive, stack if recursive), Provider strict-mode keyword subsets, Constraints left for post-validation | ch00.it06, ch02.it04 | Strict mode enforces every JSON Schema keyword | - |
| `ch02.it06` | When Constraints Still Fail: Truncation, Refusal, and Forced Guesses | `conceptual` | Stop reason and truncated output, Refusal replies outside the schema, Explicit abstain option | ch02.it05 | Schema-constrained output is always complete; A required enum makes the model's choice trustworthy | - |
| `ch02.it07` | Valid but Wrong: Semantic Checks Against Ground Truth | `mixed` | Shape validity versus factual validity, Existence and ownership checks against the database, Business-rule invariants | ch00.it03, ch02.it06 | Schema-valid output is correct output | `comparison`: Two identical-looking refund forms, every box neatly filled and stamped as correctly formatted; laid beside the order ledger, one matches a real paid order and the other points at a different customer's order. |
| `ch02.it08` | Designing Decision Schemas | `procedural` | Tagged union of actions, Closed choices with descriptions, Field order: evidence before verdict | ch02.it07 | One large object with many optional fields is flexible and therefore safer | - |

## Chapter 3: Control Topology: Workflows, State Machines, and Bounded Loops

Decide who chooses the next step, code or model, then guarantee that every path terminates and is checked against real evidence.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Who Picks the Next Step? | `conceptual` | Code-defined workflow, Model-driven loop, Set of reachable paths | ch01.it01, ch01.it08 | Giving the model more freedom makes a system better in every way | `metaphor_illustration`: On one side a train on fixed track passing labeled inspection stations; on the other a hiker in open terrain with many possible trails, a cliff edge, and a water bottle running low. |
| `ch03.it02` | Chains, Gates, and Routers | `procedural` | Prompt chain, Programmatic gate between stages, Router over a closed set with a default branch | ch02.it08, ch03.it01 | Adding stages always lowers end-to-end reliability | - |
| `ch03.it03` | Finite-State Orchestration | `procedural` | Orchestrator state held in code, Validated events proposed by the model, Success, failure, and needs-human terminal states | ch00.it07, ch02.it01, ch03.it02 | The model should name the next state and the code should simply obey | - |
| `ch03.it04` | Budgets: Steps, Tokens, Money, and Time | `procedural` | Step budget, Token and cost budget, Wall-clock deadline, Budget-exhausted terminal state | ch00.it04, ch01.it04, ch03.it03 | Cost grows in simple proportion to the number of steps | - |
| `ch03.it05` | Detecting No Progress | `procedural` | Action fingerprint (hash of tool name and consistently ordered arguments), Repeated and alternating action detection, Explicit progress measure | ch03.it04 | A step limit alone is adequate loop control | - |
| `ch03.it06` | ReAct Versus a Fixed Workflow: Run Both | `mixed` | Reason–act–observe (ReAct) loop, Path variance across runs, Side-by-side scoring on success, cost, and latency | ch03.it02, ch03.it05 | An open-ended ReAct loop beats a deterministic workflow because it can adapt | - |
| `ch03.it07` | Parallel Steps and Orchestrator–Worker Splits | `mixed` | Independent subtasks run in parallel, Merge step with its own checks, Write conflicts between branches | ch03.it06 | Separate calls can always run at the same time safely | - |
| `ch03.it08` | Self-Reflection Versus Grounded Verification | `conceptual` | Ungrounded self-critique, External evidence check (test, query, rule), Verification as its own state | ch02.it07, ch03.it03 | Asking the model to double-check reliably catches its errors | - |
| `ch03.it09` | Role-Playing Agents Versus One Modular State Machine | `conceptual` | Information loss at handoffs, Coordination surface, Per-state prompts and tool sets | ch03.it07, ch03.it08 | Splitting work into role-playing agents reduces complexity | `comparison`: A crowded room of costumed 'Manager', 'Researcher', and 'Critic' figures passing sticky notes that pile up and fall to the floor, beside one clerk with a labeled station board and a single shared case folder. |
| `ch03.it10` | Choosing the Simplest Sufficient Topology | `procedural` | Path predictability, Availability of verification and reversibility, Escalation ladder from single call to loop | ch03.it09 | Start with the most flexible agent and tighten it later | - |

## Chapter 4: Tool Contracts Under Side Effects

Make every tool a precise promise about inputs, effects, and failure, so that writes survive retries, crashes, and doubt.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | The Tool Contract | `procedural` | Input and output schemas, Declared side effect and preconditions, Narrow, task-shaped tools | ch02.it08, ch03.it03 | A general run-any-query tool is the most useful tool to give a model | - |
| `ch04.it02` | Errors as Data | `procedural` | Structured error result, Transient, caller-fixable, and permanent classes, Actionable error message | ch02.it02, ch04.it01 | Every error deserves a retry; A raw stack trace is the best feedback for the model | - |
| `ch04.it03` | Timeouts, Backoff, and Retry Budgets | `procedural` | Per-call timeout, Exponential backoff with random jitter, Retry budget | ch03.it04, ch04.it02 | Immediate retries are harmless | - |
| `ch04.it04` | Idempotency Keys: Writes That Are Safe to Repeat | `procedural` | Idempotent operation, Key derived from the intent and stable across retries, Stored key-to-result record, Same key with different arguments is rejected | ch01.it05, ch03.it05, ch04.it03 | A fresh random key on every retry protects the write | `metaphor_illustration`: A deli counter: handing over order slip number 47 a second time gets the already-made sandwich pointed out, while scribbling a new slip for the same order produces a second sandwich. |
| `ch04.it05` | Closing the Check-Then-Write Gap | `procedural` | Race between two workers, Database transaction, Unique constraint | ch04.it04 | Checking that a record is absent before inserting prevents duplicates | - |
| `ch04.it06` | Partial Failure: Journals and Compensation | `procedural` | Durable action journal of intent and outcome, Compensating action, Resume after a crash | ch03.it03, ch04.it05 | A database rollback also undoes emails, payments, and other external calls | - |
| `ch04.it07` | Unknown Outcomes and Failing Closed | `mixed` | Three outcomes: success, failure, unknown, Reconcile by reading before writing again, Fail closed and escalate | ch04.it06 | An unknown outcome can be treated as a failure | - |
| `ch04.it08` | Preview, Approve, Commit | `procedural` | Proposal with no effect (dry run), Approval bound to the exact arguments, Reversible versus irreversible actions | ch03.it05, ch04.it07 | One 'yes' from a user covers whatever the agent does next | `comparison`: A signed blank cheque that anyone can later fill in, beside a signed invoice whose payee and amount are sealed so that any edit visibly breaks the seal. |

## Chapter 5: Tool Servers and Permission Tiers (MCP-Style)

Put tools behind a protocol boundary that advertises what exists and enforces, on the server, who may read or write.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Why a Tool Protocol: Host, Client, Server | `conceptual` | Host, client, and server roles, Process boundary that keeps credentials away from the model, JSON-RPC request, result, and error messages over standard input and output | ch00.it03, ch04.it01 | The protocol is an agent framework that runs the loop; The model talks to the tool server directly | - |
| `ch05.it02` | Advertising Capabilities and Schemas | `procedural` | Capability discovery (server/discover), tools/list entries with name, description, inputSchema, outputSchema, Stateless requests that each carry version and capabilities, Cache lifetime of the tool list | ch00.it05, ch05.it01 | The server remembers each client from an opening handshake (older revisions did; the stateless revision does not); Advertising a schema by itself forces the model to obey it | - |
| `ch05.it03` | Calls, Results, and Two Error Channels | `procedural` | tools/call handler, structuredContent checked against outputSchema, Protocol error versus tool execution error (isError) | ch04.it02, ch05.it02 | Every failure should be a protocol-level error; structuredContent is the same thing as LLM structured output | - |
| `ch05.it04` | State Handles and Pausing for Input | `mixed` | Explicit state handle passed as an argument, A handle names something but grants no permission, input_required result followed by a retried call | ch04.it08, ch05.it03 | Holding a valid handle proves the caller may use it; State echoed back by the client can be trusted as the server wrote it | - |
| `ch05.it05` | Read and Write Permission Tiers | `procedural` | Tiers: read, write, destructive, Least privilege per task, Server-side deny-by-default check on every call | ch01.it06, ch05.it03 | Telling the model not to write is enough; Leaving a tool out of the list stops it from being called | `concept_diagram`: Nested rooms for read, write, and destructive actions, each door with its own lock checked by the building (the server), while a visitor's spoken explanation (the prompt) opens nothing. |
| `ch05.it06` | Annotations Are Claims, Not Guarantees | `conceptual` | Behavior hints (readOnlyHint, destructiveHint, idempotentHint), Server metadata as untrusted input, Cautious client policy when hints are absent or unverified | ch04.it04, ch05.it05 | A readOnlyHint of true prevents the tool from writing | - |
| `ch05.it07` | Prompt Injection and the Confused Deputy | `conceptual` | Tool results and descriptions as untrusted text, Confused deputy: borrowed authority, Private data, untrusted content, and an outbound channel in combination | ch05.it06 | A sufficiently firm system prompt stops injection | `scene`: A trusted assistant holding the office keys opens the morning mail; one letter hidden among the invoices says to send the client file to an outside address, and the assistant is reaching for the outbox. |
| `ch05.it08` | Build and Attack Your Own Tool Server | `procedural` | Server-side input validation, Rate limiting, Audit log of every call | ch05.it04, ch05.it07 | Arguments already validated by the client need no server check | - |

## Chapter 6: Observability: Traces You Can Interrogate

Record every model call, tool call, and decision as structured spans so that failures can be located, measured, and attributed.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | From Print Statements to Spans | `conceptual` | Span with start, end, and status, Trace identifier, Parent and child spans | ch01.it02, ch03.it03 | Logging the final answer is enough to debug a run | - |
| `ch06.it02` | Instrument the Harness | `procedural` | Wrapper around every model and tool call, Required attributes (model, tool, argument fingerprint, tokens, outcome), Append-only log with one record per line, Trace context passed to the tool server | ch03.it05, ch05.it03, ch06.it01 | Only successful calls need to be recorded | - |
| `ch06.it03` | What to Keep, Fingerprint, or Redact | `mixed` | Redaction of secrets and personal data, Capturing enough to replay, Linking spans to idempotency keys and journal entries | ch04.it06, ch05.it07, ch06.it02 | Logging everything verbatim is the safest choice | - |
| `ch06.it04` | Per-Tool Latency: Where the Time Goes | `procedural` | Per-tool latency, Median and 95th percentile found by sorting, Critical path through parallel spans | ch03.it07, ch06.it02 | The average latency describes what users experience | - |
| `ch06.it05` | Token Efficiency and Cost per Success | `procedural` | Input and output tokens by step, Share of re-sent history, Prompt-cache reuse of a stable prefix, Cost per successful task | ch03.it04, ch06.it02 | The cheapest single call gives the cheapest system | - |
| `ch06.it06` | Failure Attribution | `procedural` | Component categories (model, contract, tool, orchestrator, environment), First span that broke its contract, Evidence for a root-cause claim | ch01.it09, ch06.it04, ch06.it05 | The last failing span is the cause; Agent failures are almost always the model's fault | `metaphor_illustration`: A long row of dominoes: a small first tile has been quietly nudged at one end, while every onlooker stares at the loud crash of the final tile knocking over a vase. |
| `ch06.it07` | Run-Level Metrics and Alerts | `mixed` | Task success rate across many runs, Budget-exhaustion and escalation rates, Alert thresholds | ch01.it08, ch06.it06 | One successful demo shows the agent works | - |

## Chapter 7: Working Memory: Budgets, Compaction, and External State

Treat the context window as a small, costly workspace to curate, and keep the truth outside it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Budgeting the Context Window | `procedural` | Allocation across instructions, tool list, history, and results, Reserved room for the reply, Overflow threshold | ch01.it07, ch06.it05 | Everything inside the window is used equally well | `annotated_object`: A small workbench marked into labeled zones (instructions, tool manuals, running notes, latest results, clear space for the answer), with the notes pile starting to slide over the instructions. |
| `ch07.it02` | Anatomy of Context Rot | `conceptual` | Dilution by irrelevant text, Stale facts, Contradicting records | ch07.it01 | Keeping more history always helps the model | - |
| `ch07.it03` | Shrink Results at the Source | `procedural` | Returning only the needed fields, Paging and visible truncation markers, Handle that fetches full data on demand | ch04.it01, ch05.it04, ch07.it01 | Silently cutting a long result is harmless | - |
| `ch07.it04` | State Lives Outside the Prompt | `procedural` | Structured task state (facts, done, pending), Rendering the prompt from state at each step, Journal as the source of truth for writes | ch04.it06, ch07.it02 | The chat history is the agent's memory | - |
| `ch07.it05` | Compaction That Preserves Commitments | `procedural` | Compaction trigger, Must-keep list (constraints, identifiers, completed writes, open questions), Clearing old results versus summarizing | ch07.it03, ch07.it04 | A model-written summary keeps everything that matters | `comparison`: A towering pile of transcript pages beside a one-page case card with pinned items, and a second card missing the pin 'refund already sent' while a hand reaches to send it again. |
| `ch07.it06` | Testing Compaction With Probes | `procedural` | Probe questions with known answers, Invariants that must survive, Behavior comparison before and after compaction | ch02.it07, ch07.it05 | A summary that reads well is faithful | - |
| `ch07.it07` | Isolating Context With Scoped Calls | `mixed` | Fresh call with only task-relevant context, Narrow return contract, Information lost at the boundary | ch03.it09, ch07.it05 | A sub-call automatically knows what the caller knows | - |

## Chapter 8: Trajectory Replay, Evaluation, and the Unaided Build

Turn recorded runs into repeatable tests, then design, build, break, and defend an agent for an unseen workflow.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Trajectories as Test Cases | `conceptual` | Trajectory, Outcome checks versus path checks, Run-to-run nondeterminism | ch06.it07 | Only the final answer needs grading | - |
| `ch08.it02` | Replay and Simulation Harnesses | `procedural` | Full replay of recorded model and tool replies, Simulation with a live model and stateful fake tools, Divergence point | ch06.it03, ch08.it01 | Replaying old model outputs shows whether a new prompt works; Re-running against live systems reliably reproduces the bug | `metaphor_illustration`: A rehearsal stage where a real actor (the agent) performs its moves on a set: the bank is a painted prop with a ledger clipboard behind it, and a stagehand can hold up a card that cuts the phone line. |
| `ch08.it03` | Assertions Over Trajectories | `procedural` | Final-state invariants, Forbidden and required actions, Ordering constraints, Budget limits | ch04.it08, ch05.it05, ch08.it02 | Comparing transcripts word for word is a good test | - |
| `ch08.it04` | Fault Injection | `procedural` | Timeout after a committed write, Malformed or truncated model output, Hostile tool result, Crash and resume | ch02.it06, ch04.it07, ch05.it07, ch08.it03 | Passing the happy path shows that failure handling works | - |
| `ch08.it05` | Trials, Pass Rates, and Luck | `procedural` | Repeated trials per case, Spread of pass rates from chance alone, Comparison against a frozen baseline | ch00.it09, ch08.it03 | Going from 8 of 10 to 9 of 10 proves the change helped | - |
| `ch08.it06` | Model Judges and Their Limits | `mixed` | Code checks before judged checks, Rubric-based model judge, Agreement with human labels, counted by error type | ch03.it08, ch08.it05 | A model judge provides objective ground truth | - |
| `ch08.it07` | Capstone I: Architect for an Unseen Workflow | `procedural` | Side-effect and permission inventory, Architecture decision record | ch03.it10, ch04.it08, ch05.it06, ch07.it04, ch08.it01 | Design decisions can wait until the code works | - |
| `ch08.it08` | Capstone II: Build From a Blank File | `procedural` | Thin end-to-end slice first, Build order: contracts, state machine, traces, budgets, tests | ch02.it05, ch05.it08, ch06.it03, ch07.it05, ch08.it07 | Tracing and budgets are polish to add after the agent works | - |
| `ch08.it09` | Capstone III: Break, Attribute, Fix, Defend | `procedural` | Fault campaign against your own system, Trace-backed attribution report, Each fix frozen as a regression case | ch06.it06, ch07.it06, ch08.it04, ch08.it06, ch08.it08 | A system that passed once is finished | - |
