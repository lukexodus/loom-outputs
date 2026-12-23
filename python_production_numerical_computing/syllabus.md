## Table of Contents: Python Production & Numerical Computing

### Pre-training: Machine, Language Core, and Hand-Tracing

- Run Your First File: Terminal, Paths, Script vs REPL
- Names Point to Objects
- Expressions, Comparisons, and Indented Branches
- Loops and Accumulators, Traced Line by Line
- Functions: Inputs, Return Values, Local Names
- Tracebacks, Hypotheses, and assert
- Imports, Virtual Environments, and Installing Libraries
- Bytes in Memory and Why 0.1 + 0.2 Is Not 0.3
- Grids on Paper: Shape, Indices, Row-Major Order
- Sum, Mean, and Spread by Hand
- Counting Steps: How Work Grows with Input
- Blank-File Gate: Small Programs from Memory

### Core Data Structures from a Blank File

- Lists, Methods, and Slices
- Mutability, Aliasing, and Copies
- Tuples, Unpacking, and Strings
- Dictionaries: Lookup, Counting, Grouping
- Sets, Hashing, and Choosing by Cost
- Pythonic Iteration and Sorting
- Comprehensions and Generator Expressions
- Blank-File Build: Log Summarizer

### Typed, Tested, Packaged Functions

- Function Signatures in Full
- Type Hints and a Static Checker
- Exceptions as Contracts
- Closures and Decorators
- Modules and Imports
- A Package with pyproject.toml
- pytest: From Spec to Failing Test to Code
- Edge Cases, Parametrize, and Fixtures
- Blank-File Build: Typed, Tested Package

### Objects, Protocols, and Lazy Iteration

- Classes, Instances, and self
- Invariants and Properties
- Dunder Methods: Plugging into Python Syntax
- Dataclasses and Value Objects
- Composition, Inheritance, and Domain Errors
- Protocols: Typing by Shape
- Iterators and Generators
- Context Managers and Guaranteed Cleanup
- Blank-File Build: Pluggable Record Pipeline

### Async: Overlapping Waits Safely

- Waiting vs Computing
- Coroutines and the Event Loop
- Tasks and Structured Concurrency
- The Blocked Event Loop
- Timeouts, Cancellation, and Failure
- Bounded Concurrency and Backpressure
- Blank-File Build: Tested Async Ingester

### NumPy Arrays: Memory, Shape, and Indexing

- The ndarray: One Buffer, One dtype
- Creating and Indexing Arrays
- Views, Copies, and Strides
- Boolean Masks and Integer-Array Indexing
- Reshape, Transpose, and Joining Axes
- Shape-Debugging Drills I: Indexing and Reshaping
- Blank-File Build: Loop-Free Grid Toolkit

### Vectorization and Broadcasting

- Why Loops Are Slow: Universal Functions
- Reductions Along an Axis
- Broadcasting Rules
- Adding Axes for Pairwise Computation
- Shape-Debugging Drills II: Silent Broadcast Bugs
- Conditional, Cumulative, and Ordering Operations
- Matrix Multiplication as Many Weighted Sums
- Numerical Correctness: Precision, NaN, and Seeds
- Blank-File Build: Numerical Pipeline Without Loops

### Tabular Pipelines and Shipping

- DataFrames: Named, Typed Columns
- Polars Expressions: Select, Derive, Filter
- Group-By and Windows
- Joins and Row Counts
- Missing Data
- Text and Time Columns Without Loops
- Lazy Queries and Testable Transforms
- Pandas: Index, Alignment, and Assignment
- One Pipeline, Two Libraries, and the NumPy Hand-Off
- Shipping: Command Line, Wheel, Clean Install
- Capstone: Concurrent Ingest to Vectorized Report
