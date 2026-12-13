## Graphs as models: vertices, edges, paths, trees

### Advance Organizer

**Where we are.** Earlier chapters measured the cost of loops, proved loops correct, and solved recurrences. Now we look at a different kind of input: *things that are linked to each other*. Maps, friendships, course prerequisites, and puzzle positions all have this shape. This unit builds the vocabulary and the by-hand skills. Later units will make the questions precise enough for algorithms.

**Two refreshers.**

- *Problems, instances, abstraction levels:* a problem is an input-output specification, an instance is one concrete input, and the same task can be described as a specification, an algorithm, or a program.
- *Sets, functions, sequences:* a set is a collection of distinct members, and a sequence is a function on $0, 1, 2, \dots$ that gives the first item, the second item, and so on.

**The problem this unit solves.** Puzzles that look unrelated (words, rooms, courses) often ask the same question: "starting here, can I get there by following links, and is there a loop?" A *graph* keeps only the things and the links and throws away everything else. Once a puzzle is a graph, "can I get there?" and "is there a loop?" have exact definitions.

> [!question] Entry Prediction  
> **Word ladder rule:** change exactly one letter per step, and every word along the way must be on this list: COLD, CORD, CARD, WORD, WARD, WARM, WORM, GAME, GATE, QUIZ.  
> Commit to answers before reading on:
>
> 1. Can you turn COLD into WARM?
> 2. Can you turn COLD into GATE?
> 3. For (2), what single fact about the list settles the answer without trying every possible sequence of changes?

> [!check]- Answer & Why
>
> 1. **Yes:** COLD → CORD → WORD → WORM → WARM. Each step changes exactly one letter, and every word is on the list.
> 2. **No.**
> 3. GAME and GATE are one change apart from each other, but neither is one change from any of the other eight words. A chain can only step from a word to a one-change neighbor, so a chain that starts at COLD can never enter the GAME/GATE pair. Failing to find a chain by hand proves nothing. What settles it is *which pairs of words are linked*, a fact about the whole list.

### Concrete-to-Abstract Model

#### Step 1: Grounded case, what does the puzzle actually use?

In the word ladder, one instance is a word list plus a start word and a target word. The specification says to output a chain of words or report that none exists. To solve it, you only ever ask two questions:

- *What are the items?* The words.
- *When may I move from one item to another?* When the two words have the same length and differ in exactly one position.

The puzzle never uses what the words mean, their alphabetical order, or how long they are beyond the same-length test. Deciding what the items are and what counts as a link is the *modeling decision*. It is the middle layer between the puzzle statement and any algorithm.

#### Step 2: Structural diagram

Each line below is one allowed one-letter change.

```mermaid
graph LR
    COLD --- CORD
    CORD --- CARD
    CORD --- WORD
    CARD --- WARD
    WORD --- WARD
    WARD --- WARM
    WORD --- WORM
    WORM --- WARM
    GAME --- GATE
    QUIZ
```

Only the lines carry meaning. Where the words are placed on the page carries none.

#### Step 3: The abstract definitions

| Term | Meaning | In the word ladder |
| --- | --- | --- |
| **Graph** | A pair $G = (V, E)$ of two sets | $V$ = the 10 words, $E$ = the 9 links |
| **Vertex** | A member of $V$ | one word |
| **Undirected edge** | An unordered pair $\{u, v\}$ (so $\{u,v\} = \{v,u\}$) | $\{\text{COLD}, \text{CORD}\}$ |
| **Directed edge** | An ordered pair $(u, v)$, drawn as an arrow from $u$ to $v$ | none here (next example) |
| **Path** | A sequence $v_0, v_1, \dots, v_k$ where each consecutive pair is an edge and no vertex repeats. Its *length* is $k$, the number of edges | COLD, CORD, WORD, WORM, WARM has length 4 |
| **Cycle** | A path with at least 3 vertices whose last vertex is joined by an edge back to its first | CORD, CARD, WARD, WORD, then back to CORD |
| **Connected** | For *every* pair of vertices $u, v$, a path from $u$ to $v$ exists | **Not** connected: no path from COLD to GAME |
| **Tree** | A connected graph with no cycle | see below |

**Defaults.** We assume no edge joins a vertex to itself and at most one edge joins any pair. In directed graphs a path must follow the arrows. This unit applies "connected" only to undirected graphs.

**Why a cycle needs 3 vertices.** With only two, the "edge back" is the very edge you just used, so going there and back is not a loop.

**Directed or undirected?** Ask: "if $u$ is linked to $v$, must $v$ be linked to $u$?" "Differs by one letter" is symmetric, so those edges are undirected. "Must be taken before" is not symmetric, so those edges are directed.

**Connectivity and quantifiers.** "Connected" is a for-all claim over pairs. Its negation is *there exists a pair with no path*. So one bad pair, such as (COLD, GAME), refutes connectivity, but confirming it means covering every pair.

#### Step 4: The invariant, trees have exactly one path

> **Claim.** In a tree, any two different vertices $u, v$ are joined by exactly one path.
>
> **Proof.** *Connected* gives at least one path. Suppose two different paths $P$ and $Q$ run from $u$ to $v$. They agree for a while, then first split at some vertex $x$ (their next vertices differ). Follow $P$ beyond $x$ until it first lands on a vertex $y$ of $Q$ that comes after $x$. It must reach one eventually, because $P$ ends at $v$, which is on $Q$. The stretch of $P$ from $x$ to $y$ and the stretch of $Q$ from $x$ to $y$ share only $x$ and $y$, because each path is simple. If both stretches were a single edge, they would be the same edge, which contradicts the split. So one stretch has at least 2 edges. Together the stretches form a cycle with at least 3 vertices. A tree has no cycle, so we have a contradiction. $\blacksquare$

The call trees from recursion are trees in this sense: connected, with no loop.

### Worked → Faded Practice + Misconception Repair

#### Worked example: connectivity and cycles on the word ladder

**Question.** Is the 10-word graph connected? Does it contain a cycle?

1. **Connectivity, find a path from COLD to each other vertex.** *Why: "connected" requires paths between all pairs, and it is enough to check every vertex against one fixed vertex.* (A path from $u$ to $w$ and one from $u$ to $v$ combine into a route from $w$ to $v$ through $u$.)
   - CORD: COLD, CORD
   - CARD: COLD, CORD, CARD
   - WORD: COLD, CORD, WORD
   - WARD: COLD, CORD, WORD, WARD
   - WORM: COLD, CORD, WORD, WORM
   - WARM: COLD, CORD, WORD, WARD, WARM
2. **Find a pair with no path.** *Why: one counterexample refutes a for-all claim.* GAME's only edge goes to GATE, and GATE's only edge goes to GAME. Neither has an edge leading out, so no path from COLD can enter. QUIZ has no edges at all. **Not connected**, with witness pair (COLD, GAME).
3. **Cycle.** *Why: we must check that the definition's three requirements hold.* Take CORD, CARD, WARD, WORD.
   - It is a path: CORD–CARD, CARD–WARD, and WARD–WORD are all edges.
   - No vertex repeats, and it has 4 vertices, at least 3.
   - The last vertex WORD is joined to the first, CORD. **Cycle confirmed.**

#### Faded step 1: from the graph to a tree

> [!question] Faded Step: Making a tree  
> The 7 connected words (COLD, CORD, CARD, WORD, WARD, WARM, WORM) have 8 edges. Delete as few edges as possible so that what remains is still connected but has no cycle. (a) How many deletions are needed? (b) Why can't a single deletion work? (c) Give a valid choice. *Hint: there are two different 4-cycles, and they share exactly one edge.*

> [!check]- Answer & Why  
> (a) **Two.**  
> (b) The two 4-cycles are CORD–CARD–WARD–WORD and WORD–WARD–WARM–WORM. They share only the edge WORD–WARD. Deleting a non-shared edge leaves the *other* 4-cycle intact. Deleting the shared edge WORD–WARD leaves a 6-cycle: CORD, CARD, WARD, WARM, WORM, WORD, back to CORD.  
> (c) For example, delete CARD–WARD and WORM–WARM. To confirm a tree:
>
> - *Connected:* every word is still reachable from COLD, for instance WARM via COLD, CORD, WORD, WARD, WARM.
> - *No cycle:* every vertex on a cycle has at least two edges touching it. COLD, CARD, WARM, and WORM each have exactly one left, so none is on a cycle. Among CORD, WORD, WARD only two edges remain, but a cycle on three vertices needs three.
>
> The result has 6 edges on 7 vertices. That count holds for *every* tree, a fact we use here without proving.

#### Faded step 2: directed edges

An arrow $u \to v$ means "take $u$ before $v$":

```mermaid
graph LR
    Logic --> Prog
    Prog --> Algo
    Logic --> Theory
    Theory --> Algo
```

> [!question] Faded Step: Following arrows  
> (a) Is there a path from Logic to Algo? (b) From Algo to Logic? (c) If you ignore the arrows, Logic, Prog, Algo, Theory looks like a loop. Is there a *cycle* that follows the arrows?

> [!check]- Answer & Why  
> (a) **Yes**, two: Logic, Prog, Algo and Logic, Theory, Algo.  
> (b) **No.** Algo has no outgoing arrow, so a path from Algo cannot leave it. Direction matters: a path from $u$ to $v$ does not give a path from $v$ to $u$.  
> (c) **No.** A cycle that follows arrows must return to its start. From Prog, Theory, or Algo the only way forward ends at Algo, where we are stuck. From Logic you reach those same vertices and also get stuck. The loop you see exists only if you ignore the arrows.

#### Misconception repair

**"The drawing is part of the graph."** The graph is the pair $(V, E)$ and nothing else. Take $V = \{A, B, C, D\}$ and $E = \{\{A,B\},\{B,C\},\{C,D\},\{D,A\}\}$. Drawn with the vertices at square corners in the order A, B, C, D, the lines never cross. Drawn with the vertices in the order A, C, B, D, two lines cross in the middle. These are two pictures of **one** graph, because the sets are identical. Lengths, angles, and crossings carry no meaning. Only which pairs are joined does.

**"Edges always scale with vertices."** Fix 4 vertices. There are $4 \cdot 3 = 12$ ordered pairs, and each unordered pair is counted twice, so 6 possible edges. Graphs on these four vertices can have 0 edges (nothing linked), 3 edges (a tree, A–B–C–D), or all 6. With 5 vertices there are 10 possible pairs. The edge count depends on *which instance* you get, not only on $|V|$. How that affects the cost of working with a graph is the question of the next unit.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words: (a) Why does one counterexample pair prove a graph is *not* connected, while proving it *is* connected takes more work? (b) Why does a tree have exactly one path between two vertices, in terms of what a second path would create?

> [!check]- Answer & Why  
> (a) "Connected" says *for every pair, a path exists*. One pair with no path breaks that claim. To confirm it you must cover all pairs, usually by showing every vertex is reachable from one fixed vertex.  
> (b) Two different paths between the same pair split at some vertex and rejoin at a later one. The two stretches between the split and the rejoin form a cycle with at least 3 vertices. A tree has no cycle, so a second path cannot exist.

> [!question] Exit Check 2: Novel application  
> A 3-bit lock shows a string of three bits such as `010`. One move flips exactly one bit. (a) State what the vertices and edges mean. (b) Is the graph connected? Justify. (c) Is there a cycle? Give one or explain why not. (d) Is it a tree?

> [!check]- Answer & Why  
> (a) Vertices: the $2^3 = 8$ bit strings. Edge $\{s, t\}$: $s$ and $t$ differ in exactly one position. This relation is symmetric, so the edges are undirected.  
> (b) **Connected.** To get from any string $s$ to any string $t$, flip the positions where they differ, one at a time. Each flip is an edge, so that is a path.  
> (c) **Yes:** 000, 001, 011, 010, then back to 000. Each consecutive pair differs in one bit, 000 and 010 differ in one bit, and the four strings are distinct.  
> (d) **No.** A tree has no cycle, and this graph has one.

### Retention Anchors

**Core primitives**

- A graph is the pair $(V, E)$. A vertex is an item, and an edge is a linked pair (unordered if undirected, ordered if directed).
- A path is a sequence of vertices with no repeats where consecutive pairs are edges. Its length is the number of edges.
- A cycle is a path of at least 3 vertices whose last vertex is joined back to its first.
- *Connected* means a path exists for every pair. A *tree* is connected with no cycle.

**Causal edges**

- Modeling choice (what is a vertex, what is an edge) determines everything downstream. The test for direction is "does $u$ linked to $v$ force $v$ linked to $u$?"
- One counterexample pair refutes connectivity. A second path between two vertices forces a cycle, so trees have exactly one path between any two vertices.

**Boundary conditions**

- The drawing carries no meaning. Only the pair $(V, E)$ does.
- The number of edges depends on the instance, not only on $|V|$.
- Direction matters for paths and cycles. A loop you see after ignoring arrows may not be a cycle that follows them.
- Connectivity in this unit means undirected connectivity.
- A two-vertex "there and back" is not a cycle.

**Next:** ch07.it02 asks how to write a graph down for a program, and how to measure input size using $|V|$ and $|E|$.
