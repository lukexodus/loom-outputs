# Course Blueprint: Python Production & Numerical Computing

- **Expertise Level:** `novice`
- **Learning Goal:** Write clean, typed, tested Python from a blank file (data structures, OOP/protocols, async, packaging) and implement vectorized numerical/tabular pipelines in NumPy and Polars/Pandas without slow Python loops — unaided.
- **Assumed Prerequisites:** basic arithmetic, rearranging a single linear equation, saving files and navigating folders, reading technical English
- **Detected Pre-Training Gaps:** Running Python files from a terminal: paths, working directory, REPL vs script, Execution model: objects, name binding, and tracing code by hand, Unaided core syntax: expressions, branches, loops, functions, Reading tracebacks and checking expectations with assert, Imports, virtual environments, and installing libraries, Memory layout and number representation (fixed-width integers, floating point), Grids: shape, zero-based indexing, row-major order, Sum, mean, and standard deviation by hand, without probability formalism, Counting operations to compare how work grows with input size

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Run Your First File: Terminal, Paths, Script vs REPL"]
    ch00_it02["ch00.it02: Names Point to Objects"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Expressions, Comparisons, and Indented Branches"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Loops and Accumulators, Traced Line by Line"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Functions: Inputs, Return Values, Local Names"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Tracebacks, Hypotheses, and assert"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Imports, Virtual Environments, and Installing Libraries"]
    ch00_it01 --> ch00_it07
    ch00_it06 --> ch00_it07
    ch00_it08["ch00.it08: Bytes in Memory and Why 0.1 + 0.2 Is Not 0.3"]
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: Grids on Paper: Shape, Indices, Row-Major Order"]
    ch00_it08 --> ch00_it09
    ch00_it10["ch00.it10: Sum, Mean, and Spread by Hand"]
    ch00_it05 --> ch00_it10
    ch00_it07 --> ch00_it10
    ch00_it11["ch00.it11: Counting Steps: How Work Grows with Input"]
    ch00_it04 --> ch00_it11
    ch00_it07 --> ch00_it11
    ch00_it12["ch00.it12: Blank-File Gate: Small Programs from Memory"]
    ch00_it05 --> ch00_it12
    ch00_it06 --> ch00_it12
    ch00_it10 --> ch00_it12
    ch01_it01["ch01.it01: Lists, Methods, and Slices"]
    ch00_it12 --> ch01_it01
    ch00_it09 --> ch01_it01
    ch01_it02["ch01.it02: Mutability, Aliasing, and Copies"]
    ch01_it01 --> ch01_it02
    ch00_it02 --> ch01_it02
    ch01_it03["ch01.it03: Tuples, Unpacking, and Strings"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Dictionaries: Lookup, Counting, Grouping"]
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Sets, Hashing, and Choosing by Cost"]
    ch01_it04 --> ch01_it05
    ch00_it11 --> ch01_it05
    ch01_it06["ch01.it06: Pythonic Iteration and Sorting"]
    ch01_it03 --> ch01_it06
    ch00_it05 --> ch01_it06
    ch01_it07["ch01.it07: Comprehensions and Generator Expressions"]
    ch01_it05 --> ch01_it07
    ch01_it06 --> ch01_it07
    ch01_it08["ch01.it08: Blank-File Build: Log Summarizer"]
    ch01_it07 --> ch01_it08
    ch00_it06 --> ch01_it08
    ch02_it01["ch02.it01: Function Signatures in Full"]
    ch01_it08 --> ch02_it01
    ch01_it02 --> ch02_it01
    ch02_it02["ch02.it02: Type Hints and a Static Checker"]
    ch02_it01 --> ch02_it02
    ch00_it07 --> ch02_it02
    ch02_it03["ch02.it03: Exceptions as Contracts"]
    ch02_it02 --> ch02_it03
    ch00_it06 --> ch02_it03
    ch02_it04["ch02.it04: Closures and Decorators"]
    ch02_it01 --> ch02_it04
    ch01_it06 --> ch02_it04
    ch02_it05["ch02.it05: Modules and Imports"]
    ch02_it01 --> ch02_it05
    ch00_it07 --> ch02_it05
    ch02_it06["ch02.it06: A Package with pyproject.toml"]
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: pytest: From Spec to Failing Test to Code"]
    ch02_it03 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch02_it08["ch02.it08: Edge Cases, Parametrize, and Fixtures"]
    ch02_it07 --> ch02_it08
    ch02_it04 --> ch02_it08
    ch02_it09["ch02.it09: Blank-File Build: Typed, Tested Package"]
    ch02_it08 --> ch02_it09
    ch03_it01["ch03.it01: Classes, Instances, and self"]
    ch02_it09 --> ch03_it01
    ch01_it02 --> ch03_it01
    ch03_it02["ch03.it02: Invariants and Properties"]
    ch03_it01 --> ch03_it02
    ch02_it03 --> ch03_it02
    ch02_it04 --> ch03_it02
    ch03_it03["ch03.it03: Dunder Methods: Plugging into Python Syntax"]
    ch03_it01 --> ch03_it03
    ch01_it05 --> ch03_it03
    ch03_it04["ch03.it04: Dataclasses and Value Objects"]
    ch03_it03 --> ch03_it04
    ch02_it02 --> ch03_it04
    ch02_it04 --> ch03_it04
    ch03_it05["ch03.it05: Composition, Inheritance, and Domain Errors"]
    ch03_it04 --> ch03_it05
    ch02_it03 --> ch03_it05
    ch03_it06["ch03.it06: Protocols: Typing by Shape"]
    ch03_it05 --> ch03_it06
    ch02_it08 --> ch03_it06
    ch03_it07["ch03.it07: Iterators and Generators"]
    ch03_it03 --> ch03_it07
    ch01_it07 --> ch03_it07
    ch03_it08["ch03.it08: Context Managers and Guaranteed Cleanup"]
    ch03_it07 --> ch03_it08
    ch02_it04 --> ch03_it08
    ch02_it03 --> ch03_it08
    ch03_it09["ch03.it09: Blank-File Build: Pluggable Record Pipeline"]
    ch03_it06 --> ch03_it09
    ch03_it08 --> ch03_it09
    ch04_it01["ch04.it01: Waiting vs Computing"]
    ch00_it11 --> ch04_it01
    ch04_it02["ch04.it02: Coroutines and the Event Loop"]
    ch04_it01 --> ch04_it02
    ch03_it07 --> ch04_it02
    ch04_it03["ch04.it03: Tasks and Structured Concurrency"]
    ch04_it02 --> ch04_it03
    ch03_it08 --> ch04_it03
    ch04_it04["ch04.it04: The Blocked Event Loop"]
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Timeouts, Cancellation, and Failure"]
    ch04_it04 --> ch04_it05
    ch03_it05 --> ch04_it05
    ch04_it06["ch04.it06: Bounded Concurrency and Backpressure"]
    ch04_it05 --> ch04_it06
    ch04_it07["ch04.it07: Blank-File Build: Tested Async Ingester"]
    ch04_it06 --> ch04_it07
    ch03_it06 --> ch04_it07
    ch02_it08 --> ch04_it07
    ch05_it01["ch05.it01: The ndarray: One Buffer, One dtype"]
    ch00_it08 --> ch05_it01
    ch00_it09 --> ch05_it01
    ch01_it01 --> ch05_it01
    ch05_it02["ch05.it02: Creating and Indexing Arrays"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Views, Copies, and Strides"]
    ch05_it02 --> ch05_it03
    ch01_it02 --> ch05_it03
    ch05_it04["ch05.it04: Boolean Masks and Integer-Array Indexing"]
    ch05_it03 --> ch05_it04
    ch00_it03 --> ch05_it04
    ch05_it05["ch05.it05: Reshape, Transpose, and Joining Axes"]
    ch05_it03 --> ch05_it05
    ch05_it06["ch05.it06: Shape-Debugging Drills I: Indexing and Reshaping"]
    ch05_it04 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch00_it06 --> ch05_it06
    ch05_it07["ch05.it07: Blank-File Build: Loop-Free Grid Toolkit"]
    ch05_it06 --> ch05_it07
    ch02_it09 --> ch05_it07
    ch06_it01["ch06.it01: Why Loops Are Slow: Universal Functions"]
    ch05_it02 --> ch06_it01
    ch00_it11 --> ch06_it01
    ch06_it02["ch06.it02: Reductions Along an Axis"]
    ch06_it01 --> ch06_it02
    ch00_it10 --> ch06_it02
    ch06_it03["ch06.it03: Broadcasting Rules"]
    ch06_it01 --> ch06_it03
    ch05_it05 --> ch06_it03
    ch06_it04["ch06.it04: Adding Axes for Pairwise Computation"]
    ch06_it03 --> ch06_it04
    ch06_it02 --> ch06_it04
    ch06_it05["ch06.it05: Shape-Debugging Drills II: Silent Broadcast Bugs"]
    ch06_it04 --> ch06_it05
    ch05_it06 --> ch06_it05
    ch02_it08 --> ch06_it05
    ch06_it06["ch06.it06: Conditional, Cumulative, and Ordering Operations"]
    ch06_it05 --> ch06_it06
    ch05_it04 --> ch06_it06
    ch06_it07["ch06.it07: Matrix Multiplication as Many Weighted Sums"]
    ch06_it03 --> ch06_it07
    ch06_it02 --> ch06_it07
    ch06_it08["ch06.it08: Numerical Correctness: Precision, NaN, and Seeds"]
    ch06_it02 --> ch06_it08
    ch00_it08 --> ch06_it08
    ch06_it09["ch06.it09: Blank-File Build: Numerical Pipeline Without Loops"]
    ch06_it06 --> ch06_it09
    ch06_it07 --> ch06_it09
    ch06_it08 --> ch06_it09
    ch05_it07 --> ch06_it09
    ch07_it01["ch07.it01: DataFrames: Named, Typed Columns"]
    ch05_it01 --> ch07_it01
    ch01_it04 --> ch07_it01
    ch07_it02["ch07.it02: Polars Expressions: Select, Derive, Filter"]
    ch07_it01 --> ch07_it02
    ch06_it01 --> ch07_it02
    ch05_it04 --> ch07_it02
    ch07_it03["ch07.it03: Group-By and Windows"]
    ch07_it02 --> ch07_it03
    ch00_it10 --> ch07_it03
    ch07_it04["ch07.it04: Joins and Row Counts"]
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Missing Data"]
    ch07_it03 --> ch07_it05
    ch06_it08 --> ch07_it05
    ch07_it06["ch07.it06: Text and Time Columns Without Loops"]
    ch07_it05 --> ch07_it06
    ch07_it07["ch07.it07: Lazy Queries and Testable Transforms"]
    ch07_it04 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch02_it08 --> ch07_it07
    ch07_it08["ch07.it08: Pandas: Index, Alignment, and Assignment"]
    ch07_it05 --> ch07_it08
    ch05_it03 --> ch07_it08
    ch07_it09["ch07.it09: One Pipeline, Two Libraries, and the NumPy Hand-Off"]
    ch07_it08 --> ch07_it09
    ch07_it07 --> ch07_it09
    ch06_it09 --> ch07_it09
    ch07_it10["ch07.it10: Shipping: Command Line, Wheel, Clean Install"]
    ch02_it09 --> ch07_it10
    ch07_it11["ch07.it11: Capstone: Concurrent Ingest to Vectorized Report"]
    ch07_it10 --> ch07_it11
    ch07_it09 --> ch07_it11
    ch04_it07 --> ch07_it11
    ch03_it09 --> ch07_it11
```

## Chapter 0: Pre-training: Machine, Language Core, and Hand-Tracing *(Pre-Training)*

Build a runnable, traceable picture of code and of data in memory before any production or numerical work.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Run Your First File: Terminal, Paths, Script vs REPL | `procedural` | Working directory and relative paths, Running a script with python file.py, REPL session vs saved script | saving files and navigating folders, reading technical English | The terminal finds a file by name from any folder; Code typed into the REPL is saved automatically |
| `ch00.it02` | Names Point to Objects | `conceptual` | Object with a type and a value, Name binding with =, Rebinding a name | ch00.it01, basic arithmetic | A variable is a box holding its own copy of a value; x = x + 1 is an impossible equation |
| `ch00.it03` | Expressions, Comparisons, and Indented Branches | `procedural` | Expressions and operators including // and %, Boolean comparisons with and, or, not, if/elif/else blocks defined by indentation | ch00.it02 | Indentation is only cosmetic; Every true condition in an if/elif chain executes |
| `ch00.it04` | Loops and Accumulators, Traced Line by Line | `procedural` | for loop over range, while loop and termination, Accumulator traced in a state table | ch00.it03 | range(5) produces 1 through 5; A while condition is checked continuously, even mid-body |
| `ch00.it05` | Functions: Inputs, Return Values, Local Names | `mixed` | def, parameters, and arguments, return vs print, Local scope and call frames | ch00.it04 | print and return do the same thing; Rebinding a parameter rebinds the caller's name |
| `ch00.it06` | Tracebacks, Hypotheses, and assert | `procedural` | Reading a traceback from the bottom up, Exception type and message, assert as an executable expectation | ch00.it05 | The line that raised is always the line with the mistake; Rerunning after random edits counts as debugging |
| `ch00.it07` | Imports, Virtual Environments, and Installing Libraries | `procedural` | import of standard-library and third-party modules, Virtual environment, Installing with python -m pip | ch00.it01, ch00.it06 | pip install makes a package available to every Python on the machine; A virtual environment is a virtual machine |
| `ch00.it08` | Bytes in Memory and Why 0.1 + 0.2 Is Not 0.3 | `conceptual` | Memory as numbered byte slots, Fixed-width integer range and overflow, Floating-point approximation and tolerance checks | ch00.it07, basic arithmetic | Computers store 0.1 exactly; No number in a Python program can ever overflow |
| `ch00.it09` | Grids on Paper: Shape, Indices, Row-Major Order | `mixed` | Grid shape as (rows, columns), Zero-based (row, column) indexing, Row-major position = row * n_cols + col | ch00.it08, rearranging a single linear equation | Shape (3, 4) means 3 columns and 4 rows; Index 1 is the first element |
| `ch00.it10` | Sum, Mean, and Spread by Hand | `procedural` | Mean as sum divided by count, Deviation from the mean, Standard deviation | ch00.it05, ch00.it07, basic arithmetic | The mean is always a typical or middle value; Averaging the raw deviations measures spread |
| `ch00.it11` | Counting Steps: How Work Grows with Input | `conceptual` | Counting basic operations, Linear vs quadratic growth, Timing with time.perf_counter | ch00.it04, ch00.it07 | Fewer lines of code means faster code; Doubling the input always doubles the runtime |
| `ch00.it12` | Blank-File Gate: Small Programs from Memory | `procedural` | Turning a spec into function headers, Self-checking with assert examples | ch00.it05, ch00.it06, ch00.it10 | Being able to read code means being able to write it |

## Chapter 1: Core Data Structures from a Blank File

Choose and write the right container by predicting its behaviour and its cost.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Lists, Methods, and Slices | `procedural` | Method calls such as items.append(x), Index and slice start:stop:step, In-place methods vs operations returning new lists | ch00.it12, ch00.it09 | items = items.sort() keeps the sorted list; A list slice is a live window onto the original |
| `ch01.it02` | Mutability, Aliasing, and Copies | `conceptual` | Mutable vs immutable objects, Aliasing, Shallow vs deep copy | ch01.it01, ch00.it02 | b = a makes an independent copy; [[0] * 3] * 3 creates three independent rows |
| `ch01.it03` | Tuples, Unpacking, and Strings | `mixed` | Tuple as a fixed record, Sequence unpacking, String split, strip, and f-strings | ch01.it02 | String methods change the string in place; Everything inside a tuple is frozen |
| `ch01.it04` | Dictionaries: Lookup, Counting, Grouping | `procedural` | Key-value mapping, Missing keys with get and in, Count-by-key and group-by-key loops | ch01.it03 | A list can be used as a dictionary key; Looping over a dict yields its values |
| `ch01.it05` | Sets, Hashing, and Choosing by Cost | `conceptual` | Set operations and uniqueness, Hash-based lookup, Selecting a container by operation cost | ch01.it04, ch00.it11 | Sets remember insertion order; x in a_list and x in a_set cost the same |
| `ch01.it06` | Pythonic Iteration and Sorting | `procedural` | enumerate and zip, Functions passed as values (key= and lambda), sorted with tuple keys | ch01.it03, ch00.it05 | Visiting items requires range(len(items)); zip raises by default when lengths differ |
| `ch01.it07` | Comprehensions and Generator Expressions | `procedural` | List, dict, and set comprehensions, Filter clauses, Lazy generator expressions | ch01.it05, ch01.it06 | A generator can be looped over twice like a list; A comprehension handles all items at once instead of one at a time |
| `ch01.it08` | Blank-File Build: Log Summarizer | `procedural` | Reading a text file line by line inside a with block, Decomposing a spec into functions | ch01.it07, ch00.it06 | Code is written top to bottom in its final form; Iterating over a file gives one character at a time |

## Chapter 2: Typed, Tested, Packaged Functions

Turn loose scripts into contracts that a type checker, a test runner, and an installer can verify.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Function Signatures in Full | `procedural` | Keyword and keyword-only arguments, Default values, *args and **kwargs | ch01.it08, ch01.it02 | A default of [] is a fresh list on each call; Keyword arguments must follow definition order |
| `ch02.it02` | Type Hints and a Static Checker | `mixed` | Parameter and return annotations, Container and union types such as list[int] and str | None, Static checking with mypy or pyright | ch02.it01, ch00.it07 | Python raises at runtime when a hint is violated; str | None means the argument may be omitted |
| `ch02.it03` | Exceptions as Contracts | `mixed` | Raising built-in exceptions, try/except/else/finally control flow, Validating input at the boundary | ch02.it02, ch00.it06 | except Exception: pass makes code robust; finally runs only after an error |
| `ch02.it04` | Closures and Decorators | `conceptual` | Closure capturing enclosing names, Function that wraps a function, @decorator syntax | ch02.it01, ch01.it06 | Decorator code runs only when the decorated function is called; A closure stores a snapshot of the captured value |
| `ch02.it05` | Modules and Imports | `conceptual` | Module as a file with its own namespace, Import forms, if __name__ == '__main__' guard | ch02.it01, ch00.it07 | Importing a module runs none of its code; Each import statement re-executes the module |
| `ch02.it06` | A Package with pyproject.toml | `procedural` | src-layout package directory, pyproject.toml metadata and dependencies, Editable install with pip install -e . | ch02.it05 | A file is importable just because it is somewhere on disk; Editing sys.path by hand is the normal way to import project code |
| `ch02.it07` | pytest: From Spec to Failing Test to Code | `procedural` | Test discovery and plain assert, Arrange-act-assert, Expected errors with pytest.raises | ch02.it03, ch02.it06 | Passing tests prove the code is correct; A test that has never failed is trustworthy |
| `ch02.it08` | Edge Cases, Parametrize, and Fixtures | `procedural` | Edge-case selection (empty, one, many, invalid), pytest.mark.parametrize, Fixtures and tmp_path | ch02.it07, ch02.it04 | Many typical inputs cover the edge cases; A fixture value is shared by all tests by default |
| `ch02.it09` | Blank-File Build: Typed, Tested Package | `procedural` | Signature-first, test-first workflow, Quality gate: pytest, type checker, ruff | ch02.it08 | Tests and types are added after the code is finished; If it type-checks, it is correct |

## Chapter 3: Objects, Protocols, and Lazy Iteration

Model state and behaviour behind small interfaces that Python's own syntax and your tests can use.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Classes, Instances, and self | `conceptual` | class and __init__, self and instance attributes, obj.m(x) as Class.m(obj, x) | ch02.it09, ch01.it02 | self refers to the class; A list defined in the class body is separate for each instance |
| `ch03.it02` | Invariants and Properties | `mixed` | Class invariant, @property, Guarding state changes | ch03.it01, ch02.it03, ch02.it04 | A leading underscore makes an attribute inaccessible; Every attribute needs a getter and a setter |
| `ch03.it03` | Dunder Methods: Plugging into Python Syntax | `conceptual` | Special methods invoked by syntax (__repr__, __len__), Equality and hashing (__eq__, __hash__), Container access (__getitem__, __contains__) | ch03.it01, ch01.it05 | == compares contents automatically for any class; is and == are interchangeable |
| `ch03.it04` | Dataclasses and Value Objects | `procedural` | @dataclass generated methods, field(default_factory=...), frozen=True | ch03.it03, ch02.it02, ch02.it04 | @dataclass checks field types; frozen=True also freezes a list stored in a field |
| `ch03.it05` | Composition, Inheritance, and Domain Errors | `conceptual` | Composition (has-a), Inheritance and super() (is-a), Custom exception hierarchy | ch03.it04, ch02.it03 | Inheritance is the default way to reuse code; except ChildError also catches the parent error |
| `ch03.it06` | Protocols: Typing by Shape | `conceptual` | Duck typing, typing.Protocol, Test fakes behind an interface | ch03.it05, ch02.it08 | A class must inherit from a Protocol to satisfy it; A Protocol enforces signatures while the program runs |
| `ch03.it07` | Iterators and Generators | `conceptual` | Iterable vs iterator (iter and next), yield pauses and resumes a frame, Chained lazy pipeline | ch03.it03, ch01.it07 | Calling a generator function runs its body; yield ends the function like return |
| `ch03.it08` | Context Managers and Guaranteed Cleanup | `procedural` | __enter__ and __exit__, contextlib.contextmanager, Cleanup order on failure | ch03.it07, ch02.it04, ch02.it03 | Code after yield in a @contextmanager runs on error even without try/finally; with is only for files |
| `ch03.it09` | Blank-File Build: Pluggable Record Pipeline | `procedural` | Modeling a domain from a spec, Injecting components through protocols | ch03.it06, ch03.it08 | Good design means a class for everything |

## Chapter 4: Async: Overlapping Waits Safely

Simulate one event loop switching between paused coroutines, then bound, cancel, and test that work.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Waiting vs Computing | `conceptual` | I/O-bound vs CPU-bound work, Blocking call, Concurrency vs parallelism | ch00.it11 | async makes any code faster; Concurrency means instructions run at the same instant |
| `ch04.it02` | Coroutines and the Event Loop | `conceptual` | Coroutine function vs coroutine object, await suspension, Event loop started by asyncio.run | ch04.it01, ch03.it07 | Calling an async function runs it; await pushes work into the background and moves on |
| `ch04.it03` | Tasks and Structured Concurrency | `procedural` | create_task scheduling, gather and input-ordered results, TaskGroup with async with | ch04.it02, ch03.it08 | gather returns results in completion order; create_task runs the task before the next line |
| `ch04.it04` | The Blocked Event Loop | `conceptual` | Cooperative scheduling, A blocking call stalls every task, Offloading with asyncio.to_thread | ch04.it03 | time.sleep and asyncio.sleep behave the same in a coroutine; Adding async makes a function non-blocking |
| `ch04.it05` | Timeouts, Cancellation, and Failure | `procedural` | asyncio.timeout, CancelledError at await points, ExceptionGroup and except* | ch04.it04, ch03.it05 | Cancellation stops a task instantly at any line; After a timeout, the rest of the timed block still runs |
| `ch04.it06` | Bounded Concurrency and Backpressure | `procedural` | Semaphore limit, Bounded asyncio.Queue producer-consumer, Async generators and async for | ch04.it05 | More simultaneous tasks always means more throughput; Consumers stop by themselves when the producer finishes |
| `ch04.it07` | Blank-File Build: Tested Async Ingester | `procedural` | Testing coroutines with pytest-asyncio, Deterministic fake async source | ch04.it06, ch03.it06, ch02.it08 | Plain pytest runs async def tests without a plugin; One passing run proves the concurrency is correct |

## Chapter 5: NumPy Arrays: Memory, Shape, and Indexing

See an array as a typed memory buffer viewed through shape and strides, so every selection becomes predictable.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | The ndarray: One Buffer, One dtype | `conceptual` | Homogeneous contiguous buffer, dtype and itemsize, ndarray shape and ndim | ch00.it08, ch00.it09, ch01.it01 | An array is just a faster list that keeps mixed types; Assigning 3.7 into an int array turns it into a float array |
| `ch05.it02` | Creating and Indexing Arrays | `procedural` | Constructors np.array, np.zeros, np.arange, Multi-axis indexing a[i, j], Integer index drops an axis, slice keeps it | ch05.it01 | a[:2][0] selects the first column of the first two rows; a[1] and a[1:2] have the same shape |
| `ch05.it03` | Views, Copies, and Strides | `conceptual` | Strides, Basic slicing returns a view, copy() and np.shares_memory | ch05.it02, ch01.it02 | Array slices are copies, as list slices are; Passing an array to a function gives it a private copy |
| `ch05.it04` | Boolean Masks and Integer-Array Indexing | `procedural` | Boolean mask selection and assignment, Element-wise &, |, ~ with parentheses, Integer-array indexing | ch05.it03, ch00.it03 | a[[0, 1], [0, 1]] returns a 2x2 block; and / or combine masks element by element |
| `ch05.it05` | Reshape, Transpose, and Joining Axes | `mixed` | reshape and -1 inference, Transpose as axis reordering, concatenate vs stack | ch05.it03 | a.reshape(4, 3) equals a.T for a (3, 4) array; Transpose physically rewrites the data |
| `ch05.it06` | Shape-Debugging Drills I: Indexing and Reshaping | `procedural` | Predicting each intermediate shape before running, Reading shape and index errors, Shape assertions at function boundaries | ch05.it04, ch05.it05, ch00.it06 | If no shape error is raised, the axes are right; Trying reshape and .T until it runs is a fix |
| `ch05.it07` | Blank-File Build: Loop-Free Grid Toolkit | `procedural` | np.testing assertions, NDArray type annotations | ch05.it06, ch02.it09 | NDArray[np.float64] guarantees a 2-D input; assert a == b is a valid test for whole arrays |

## Chapter 6: Vectorization and Broadcasting

Replace element loops with whole-array expressions whose shapes you derive before running.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Why Loops Are Slow: Universal Functions | `conceptual` | Per-element interpreter overhead, Universal functions and element-wise operators, Benchmarking with timeit | ch05.it02, ch00.it11 | np.vectorize runs Python functions at compiled speed; Vectorized code is fast mainly because it does less arithmetic |
| `ch06.it02` | Reductions Along an Axis | `procedural` | Reductions sum, mean, std, max, axis names the dimension that collapses, keepdims | ch06.it01, ch00.it10 | axis=0 gives one result per row; keepdims changes the computed values |
| `ch06.it03` | Broadcasting Rules | `conceptual` | Right-aligned shape comparison, Stretching size-1 dimensions, Incompatible-shape errors | ch06.it01, ch05.it05 | Shapes are aligned from the left; Broadcasting first builds full-size copies of the inputs |
| `ch06.it04` | Adding Axes for Pairwise Computation | `procedural` | np.newaxis, All-pairs (outer) pattern, Memory cost of intermediate arrays | ch06.it03, ch06.it02 | (n,) and (n, 1) behave the same in arithmetic; Vectorizing never needs more memory than looping |
| `ch06.it05` | Shape-Debugging Drills II: Silent Broadcast Bugs | `procedural` | Silent wrong-shape broadcasting, Non-square test data, Tiny loop reference for verification | ch06.it04, ch05.it06, ch02.it08 | No exception means the broadcast did what was intended; Testing with square arrays is enough |
| `ch06.it06` | Conditional, Cumulative, and Ordering Operations | `procedural` | np.where, cumsum and diff, argmax and argsort | ch06.it05, ch05.it04 | np.where computes only the branch it picks for each element; Every loop can be vectorized cleanly |
| `ch06.it07` | Matrix Multiplication as Many Weighted Sums | `conceptual` | Dot product, @ and the inner-dimension rule, Element-wise * vs @ | ch06.it03, ch06.it02 | * performs matrix multiplication on arrays; A @ B equals B @ A |
| `ch06.it08` | Numerical Correctness: Precision, NaN, and Seeds | `mixed` | Accumulated rounding error and tolerances, NaN detection and propagation, Seeded np.random.default_rng | ch06.it02, ch00.it08 | x == np.nan finds missing values; Float sums are identical in any order |
| `ch06.it09` | Blank-File Build: Numerical Pipeline Without Loops | `procedural` | Column standardization, Loop-to-array translation workflow | ch06.it06, ch06.it07, ch06.it08, ch05.it07 | One global mean standardizes every column; Speed should be tuned before correctness is checked |

## Chapter 7: Tabular Pipelines and Shipping

Express table transformations as column operations in Polars and Pandas, then ship the whole system as a tested package.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | DataFrames: Named, Typed Columns | `conceptual` | DataFrame as equal-length named columns, Schema with per-column dtypes, Reading CSV with explicit types | ch05.it01, ch01.it04 | A DataFrame has one dtype, like a 2-D array; CSV files store column types |
| `ch07.it02` | Polars Expressions: Select, Derive, Filter | `procedural` | Expressions built from pl.col, select vs with_columns, filter | ch07.it01, ch06.it01, ch05.it04 | with_columns changes the original frame; A row loop is the normal way to compute a column |
| `ch07.it03` | Group-By and Windows | `conceptual` | Split-apply-combine, group_by with agg, Window expressions with over | ch07.it02, ch00.it10 | Groups come back in original row order by default; The mean of group means equals the overall mean |
| `ch07.it04` | Joins and Row Counts | `conceptual` | Join keys, Inner, left, and anti joins, Row multiplication from duplicate keys | ch07.it03 | A left join always keeps exactly the left table's row count; A left join always preserves the left table's row order |
| `ch07.it05` | Missing Data | `mixed` | Polars null vs NaN, Fill and drop decisions, How aggregations treat missing values | ch07.it03, ch06.it08 | NaN and null are the same thing everywhere; Filling gaps with 0 is harmless |
| `ch07.it06` | Text and Time Columns Without Loops | `procedural` | String operations under .str, Date parsing and the .dt namespace, Sorting and rolling over time | ch07.it05 | Dates stored as text sort correctly in any format; A 7-row window always means 7 days |
| `ch07.it07` | Lazy Queries and Testable Transforms | `mixed` | LazyFrame and collect, Reading the optimized query plan, Frame-equality tests for pure transforms | ch07.it04, ch07.it06, ch02.it08 | scan_csv loads the whole file immediately; A lazy query returns rows in input order |
| `ch07.it08` | Pandas: Index, Alignment, and Assignment | `conceptual` | Index-label alignment, .loc vs .iloc, Copy-on-Write assignment | ch07.it05, ch05.it03 | Series arithmetic pairs values by position; df[mask]['col'] = v updates df |
| `ch07.it09` | One Pipeline, Two Libraries, and the NumPy Hand-Off | `mixed` | Pandas groupby, merge, and assign equivalents, to_numpy hand-off for numeric kernels, Library default differences | ch07.it08, ch07.it07, ch06.it09 | DataFrame.apply is vectorized; np.std and a DataFrame's std agree by default |
| `ch07.it10` | Shipping: Command Line, Wheel, Clean Install | `procedural` | Command-line arguments with argparse, Console-script entry point, Building and installing a wheel | ch02.it09 | Working inside the project folder proves an installed copy works; A reusable library should pin every dependency exactly |
| `ch07.it11` | Capstone: Concurrent Ingest to Vectorized Report | `procedural` | Typed data contracts between pipeline stages, Profiling to find the slow stage | ch07.it10, ch07.it09, ch04.it07, ch03.it09 | The slow stage is obvious from reading the code; Converting between libraries is always free |
