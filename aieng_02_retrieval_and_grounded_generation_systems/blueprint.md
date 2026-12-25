# Course Blueprint: AIEng 02 — Retrieval and Grounded Generation Systems

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen heterogeneous document corpus with access-control metadata and a query workload, design and implement a hybrid retrieval and grounded-generation pipeline (structural chunking, BM25 + ANN dense indexing, rank fusion, cross-encoder reranking, citation/abstention enforcement) and diagnose whether failures stem from chunking, recall, ranking, or generation unaided, without wrapper frameworks.
- **Assumed Prerequisites:** Arithmetic with whole numbers, decimals, fractions, and percentages, Rearranging a single equation for one unknown, Reading technical English, Creating, editing, and saving a text file on a computer
- **Detected Pre-Training Gaps:** Writing small programs from a blank file: functions, lists, loops, dictionaries, sets, sorting, file and JSON reading, assertions, Ratios, means, summation notation, and logarithms, Vectors, dot product, length, cosine similarity, unit normalization, and distance-ranking equivalence, Tokenization and inverted-index posting lists, Operation counts, memory in bytes, and latency percentiles, Distributed-systems basics: request and response, timeouts, source of truth versus derived copy, staleness, Language models and embedding models as black boxes: next-token generation, context window, text-to-vector encoding

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)
Domain [Systems Thinking | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Blank-File Code: Functions, Lists, and Loops"]
    ch00_it02["ch00.it02: Dictionaries, JSON Records, and Top-k"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Ratios, Sigma Notation, and Logarithms"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Vectors, Dot Product, and Length"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Cosine Similarity and Unit Normalization"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Why Dot, Cosine, and Distance Agree on Unit Vectors"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Tokens and Inverted-Index Posting Lists"]
    ch00_it02 --> ch00_it07
    ch00_it08["ch00.it08: Counting Cost: Operations, Bytes, and Latency"]
    ch00_it02 --> ch00_it08
    ch00_it04 --> ch00_it08
    ch00_it09["ch00.it09: Services, Copies, and Staleness"]
    ch00_it02 --> ch00_it09
    ch00_it10["ch00.it10: Two Black Boxes: Generators and Encoders"]
    ch00_it05 --> ch00_it10
    ch00_it07 --> ch00_it10
    ch00_it09 --> ch00_it10
    ch01_it01["ch01.it01: Failure Case: The Confident Hallucination"]
    ch00_it10 --> ch01_it01
    ch01_it02["ch01.it02: Failure Case: The Table Cut in Half"]
    ch00_it07 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Failure Case: The Exact-ID Miss"]
    ch00_it06 --> ch01_it03
    ch00_it07 --> ch01_it03
    ch00_it10 --> ch01_it03
    ch01_it01 --> ch01_it03
    ch01_it04["ch01.it04: Failure Case: The Silent Permission Leak"]
    ch00_it02 --> ch01_it04
    ch00_it09 --> ch01_it04
    ch01_it02 --> ch01_it04
    ch01_it05["ch01.it05: Pipeline Anatomy: Build the Index, Answer the Query"]
    ch00_it09 --> ch01_it05
    ch01_it02 --> ch01_it05
    ch01_it03 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Gold Evidence and Recall@k"]
    ch00_it03 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch01_it07["ch01.it07: Unaided Build: The Naive End-to-End Baseline"]
    ch00_it02 --> ch01_it07
    ch00_it06 --> ch01_it07
    ch00_it10 --> ch01_it07
    ch01_it06 --> ch01_it07
    ch02_it01["ch02.it01: Heterogeneous Files into One Block Model"]
    ch00_it02 --> ch02_it01
    ch01_it07 --> ch02_it01
    ch02_it02["ch02.it02: Why Fixed-Token Splitting Breaks Meaning"]
    ch01_it02 --> ch02_it02
    ch01_it06 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Structure-First Chunking with a Token Budget"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Chunking Tables and Code"]
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Restoring Lost Context: Breadcrumbs and Parents"]
    ch02_it03 --> ch02_it05
    ch02_it06["ch02.it06: Chunk Records: Stable IDs, Versions, and Inherited ACLs"]
    ch00_it09 --> ch02_it06
    ch01_it04 --> ch02_it06
    ch02_it03 --> ch02_it06
    ch02_it07["ch02.it07: Unaided: Diagnose and Compare Chunkers"]
    ch01_it06 --> ch02_it07
    ch02_it04 --> ch02_it07
    ch02_it05 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch03_it01["ch03.it01: Analyzers: Deciding What Counts as a Term"]
    ch00_it07 --> ch03_it01
    ch01_it03 --> ch03_it01
    ch03_it02["ch03.it02: An Index with Counts and Lengths"]
    ch02_it06 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Rare Terms Matter: Deriving IDF"]
    ch00_it03 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Saturating Term Frequency"]
    ch03_it02 --> ch03_it04
    ch03_it05["ch03.it05: Length Normalization"]
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: Unaided Build: BM25 Top-k Search"]
    ch00_it02 --> ch03_it06
    ch03_it03 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Where BM25 Is Blind: Vocabulary Mismatch"]
    ch01_it06 --> ch03_it07
    ch03_it06 --> ch03_it07
    ch04_it01["ch04.it01: How Encoders Learn Closeness"]
    ch00_it06 --> ch04_it01
    ch00_it10 --> ch04_it01
    ch04_it02["ch04.it02: Encoding Chunks and Queries Correctly"]
    ch02_it06 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Exact Nearest-Neighbor Search"]
    ch00_it02 --> ch04_it03
    ch00_it06 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Anatomy of Dense Misses: IDs, Numbers, Negation"]
    ch01_it06 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Unaided: BM25 vs Dense Head-to-Head"]
    ch03_it07 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch05_it01["ch05.it01: The Approximation Bargain and Index Recall"]
    ch00_it08 --> ch05_it01
    ch01_it06 --> ch05_it01
    ch04_it03 --> ch05_it01
    ch05_it02["ch05.it02: Carving Vector Space with k-Means"]
    ch00_it04 --> ch05_it02
    ch00_it07 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: IVF Search and the nprobe Dial"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Product Quantization: Shrinking Vectors"]
    ch00_it08 --> ch05_it04
    ch05_it02 --> ch05_it04
    ch05_it05["ch05.it05: IVF-PQ Scoring and Exact Rescoring"]
    ch05_it03 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Greedy and Beam Search on a Neighbor Graph"]
    ch00_it02 --> ch05_it06
    ch05_it01 --> ch05_it06
    ch05_it07["ch05.it07: HNSW: Layers, M, and ef"]
    ch05_it06 --> ch05_it07
    ch05_it08["ch05.it08: Inserts, Deletes, and Tombstones"]
    ch00_it09 --> ch05_it08
    ch05_it03 --> ch05_it08
    ch05_it07 --> ch05_it08
    ch05_it09["ch05.it09: Unaided: Choose and Tune a Vector Index"]
    ch05_it05 --> ch05_it09
    ch05_it07 --> ch05_it09
    ch05_it08 --> ch05_it09
    ch06_it01["ch06.it01: Why BM25 and Cosine Scores Cannot Simply Be Added"]
    ch03_it06 --> ch06_it01
    ch04_it05 --> ch06_it01
    ch06_it02["ch06.it02: Deriving Reciprocal Rank Fusion"]
    ch00_it03 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Unaided Build: The Hybrid Retriever"]
    ch00_it09 --> ch06_it03
    ch05_it09 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Measuring Order: MRR and NDCG"]
    ch00_it03 --> ch06_it04
    ch01_it06 --> ch06_it04
    ch06_it05["ch06.it05: Cross-Encoders: Reading Query and Chunk Together"]
    ch04_it04 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Retrieve-Then-Rerank and the Recall Ceiling"]
    ch06_it03 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: Latency Budgets, Timeouts, and Degraded Modes"]
    ch00_it08 --> ch06_it07
    ch00_it09 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch06_it08["ch06.it08: Context Assembly Under a Token Budget"]
    ch02_it05 --> ch06_it08
    ch06_it06 --> ch06_it08
    ch07_it01["ch07.it01: Principals, Tenants, and One Authorization Rule"]
    ch01_it04 --> ch07_it01
    ch02_it06 --> ch07_it01
    ch07_it02["ch07.it02: Measuring Post-Filter Recall Collapse"]
    ch00_it03 --> ch07_it02
    ch01_it06 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: How Post-Filtering Leaks"]
    ch06_it07 --> ch07_it03
    ch06_it08 --> ch07_it03
    ch07_it01 --> ch07_it03
    ch07_it04["ch07.it04: Pre-Filtering the Lexical Index"]
    ch03_it06 --> ch07_it04
    ch07_it01 --> ch07_it04
    ch07_it05["ch07.it05: Filtered Vector Search"]
    ch04_it03 --> ch07_it05
    ch05_it03 --> ch07_it05
    ch05_it07 --> ch07_it05
    ch07_it01 --> ch07_it05
    ch07_it06["ch07.it06: Tenant Isolation Designs"]
    ch07_it04 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch07_it07["ch07.it07: Sharding and Scatter-Gather Search"]
    ch06_it07 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch07_it08["ch07.it08: Leaks Through Parent Expansion and Caches"]
    ch02_it05 --> ch07_it08
    ch07_it01 --> ch07_it08
    ch07_it03 --> ch07_it08
    ch07_it09["ch07.it09: Revocation, Deletion, and Staleness"]
    ch00_it09 --> ch07_it09
    ch05_it08 --> ch07_it09
    ch07_it01 --> ch07_it09
    ch07_it10["ch07.it10: Unaided: Enforce, Then Attack Your Filter"]
    ch06_it08 --> ch07_it10
    ch07_it04 --> ch07_it10
    ch07_it05 --> ch07_it10
    ch07_it08 --> ch07_it10
    ch07_it09 --> ch07_it10
    ch08_it01["ch08.it01: The Evidence Prompt as a Contract"]
    ch00_it10 --> ch08_it01
    ch01_it01 --> ch08_it01
    ch06_it08 --> ch08_it01
    ch08_it02["ch08.it02: Faithful, Correct, and Complete Differ"]
    ch02_it06 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Mechanical Citation Checks"]
    ch08_it01 --> ch08_it03
    ch08_it04["ch08.it04: Claim-Level Support Verification"]
    ch08_it02 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Abstention When Evidence Is Insufficient"]
    ch07_it03 --> ch08_it05
    ch08_it02 --> ch08_it05
    ch08_it06["ch08.it06: Choosing the Abstention Threshold"]
    ch06_it06 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Unaided Build: The Enforcement Loop"]
    ch06_it07 --> ch08_it07
    ch08_it04 --> ch08_it07
    ch08_it06 --> ch08_it07
    ch08_it08["ch08.it08: Instructions Hidden in Documents"]
    ch07_it10 --> ch08_it08
    ch08_it07 --> ch08_it08
    ch09_it01["ch09.it01: Workload Slices and a Trustworthy Eval Set"]
    ch01_it06 --> ch09_it01
    ch07_it01 --> ch09_it01
    ch08_it06 --> ch09_it01
    ch09_it02["ch09.it02: Answer-Side Metrics and Model Judges"]
    ch08_it04 --> ch09_it02
    ch09_it01 --> ch09_it02
    ch09_it03["ch09.it03: Isolating Stages by Substituting Perfect Ones"]
    ch05_it01 --> ch09_it03
    ch06_it06 --> ch09_it03
    ch08_it07 --> ch09_it03
    ch09_it01 --> ch09_it03
    ch09_it04["ch09.it04: The Failure-Attribution Decision Tree"]
    ch02_it07 --> ch09_it04
    ch07_it10 --> ch09_it04
    ch09_it02 --> ch09_it04
    ch09_it03 --> ch09_it04
    ch09_it05["ch09.it05: Is the Gain Real? Noise in Small Eval Sets"]
    ch06_it04 --> ch09_it05
    ch09_it01 --> ch09_it05
    ch09_it06["ch09.it06: Tracing and Regression Gates"]
    ch09_it04 --> ch09_it06
    ch09_it05 --> ch09_it06
    ch09_it07["ch09.it07: Capstone I: Design from Corpus and Workload"]
    ch02_it07 --> ch09_it07
    ch05_it09 --> ch09_it07
    ch07_it06 --> ch09_it07
    ch09_it01 --> ch09_it07
    ch09_it08["ch09.it08: Capstone II: Build the Pipeline Unaided"]
    ch07_it10 --> ch09_it08
    ch08_it08 --> ch09_it08
    ch09_it06 --> ch09_it08
    ch09_it07 --> ch09_it08
    ch09_it09["ch09.it09: Capstone III: Diagnose Planted Faults"]
    ch09_it04 --> ch09_it09
    ch09_it05 --> ch09_it09
    ch09_it08 --> ch09_it09
```

## Chapter 0: Pre-Training: Code, Vectors, Posting Lists, and Cost *(Pre-Training)*

Teach the minimum coding, numeric, geometric, indexing, and service primitives so that no later unit relies on an unexplained idea.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Blank-File Code: Functions, Lists, and Loops | `procedural` | Running a script and reading error messages, Function with arguments and return value, List traversal with a running accumulator | Arithmetic with whole numbers, decimals, fractions, and percentages, Creating, editing, and saving a text file on a computer | Printing a value is the same as returning it; Code that runs without errors is correct |
| `ch00.it02` | Dictionaries, JSON Records, and Top-k | `procedural` | Dictionary lookup by ID, File and JSON record loading, Set intersection, Top-k by sorting with a tie-break | ch00.it01 | A dictionary automatically keeps entries ordered by score; An item's position in a list is a safe permanent ID |
| `ch00.it03` | Ratios, Sigma Notation, and Logarithms | `mixed` | Ratio and mean, Sigma as a loop that adds, Logarithm as a count of repeated multiplications | ch00.it01, Rearranging a single equation for one unknown | A 1,000-times larger input gives a 1,000-times larger logarithm |
| `ch00.it04` | Vectors, Dot Product, and Length | `mixed` | Vector as an ordered list of numbers, Dot product, Length (norm) built from Pythagoras | ch00.it03 | A larger dot product always means two vectors point more alike |
| `ch00.it05` | Cosine Similarity and Unit Normalization | `mixed` | Cosine as a direction-only score, L2 normalization to length 1 | ch00.it04 | Cosine and raw inner product always rank results identically |
| `ch00.it06` | Why Dot, Cosine, and Distance Agree on Unit Vectors | `conceptual` | Squared distance expanded into dot products, Identical ranking for unit vectors, Length bias of raw inner product | ch00.it05 | Normalizing is always harmless, even for a model trained to use raw inner product |
| `ch00.it07` | Tokens and Inverted-Index Posting Lists | `procedural` | Token and tokenizer, Posting list from term to document IDs, Merging posting lists for AND and OR | ch00.it02 | Keyword search rereads every document at query time |
| `ch00.it08` | Counting Cost: Operations, Bytes, and Latency | `conceptual` | Operation count as N and d grow, Bytes per stored vector, Latency percentiles (p50, p95) | ch00.it02, ch00.it04 | Average latency tells you what slow requests feel like |
| `ch00.it09` | Services, Copies, and Staleness | `conceptual` | Request, response, and timeout, Source of truth versus derived copy (index, cache), Staleness window | ch00.it02 | Updating the original instantly updates every copy; A request that timed out never happened |
| `ch00.it10` | Two Black Boxes: Generators and Encoders | `mixed` | Language model as next-token predictor, Prompt and context window, Encoder as a text-to-vector function | ch00.it05, ch00.it07, ch00.it09 | A language model looks facts up in a stored database; An embedding preserves every character of the original text |

## Chapter 1: Four Failures First: Anatomy of a Grounded System

Four concrete breakdowns motivate every later component, and labeled evidence makes each breakdown observable.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Failure Case: The Confident Hallucination | `conceptual` | Closed-book answering, Ungrounded claim, Grounding in supplied evidence | ch00.it10 | A specific, confident answer must come from a real source; Supplying the right passage guarantees a faithful answer |
| `ch01.it02` | Failure Case: The Table Cut in Half | `conceptual` | Chunk as the unit of retrieval, Fixed-size token splitting, Values severed from their headers | ch00.it07, ch01.it01 | Fixed-token chunking is a safe default that a capable model will work around |
| `ch01.it03` | Failure Case: The Exact-ID Miss | `conceptual` | Dense retrieval by vector closeness, Lexical retrieval by shared terms, Look-alike identifier confusion | ch00.it06, ch00.it07, ch00.it10, ch01.it01 | Dense embeddings capture meaning, so they subsume BM25 keyword search |
| `ch01.it04` | Failure Case: The Silent Permission Leak | `conceptual` | Access-control list (ACL) on a document, Tenant as one customer's walled-off data, Post-filtering after top-k, Restricted text reaching a later stage | ch00.it02, ch00.it09, ch01.it02 | Filtering permissions after top-k search preserves both recall and security |
| `ch01.it05` | Pipeline Anatomy: Build the Index, Answer the Query | `conceptual` | Offline ingestion path, Online query path, Stage contract: input, output, invariant | ch00.it09, ch01.it02, ch01.it03, ch01.it04 | Every bad answer is the language model's fault |
| `ch01.it06` | Gold Evidence and Recall@k | `mixed` | Gold evidence span in the source document, Hit rate and Recall@k, Per-stage trace record | ch00.it03, ch01.it05 | Gold labels should be chunk IDs; A few impressive demo queries show the system works |
| `ch01.it07` | Unaided Build: The Naive End-to-End Baseline | `procedural` | Walking-skeleton pipeline, Brute-force vector retrieval, Prompt assembly from retrieved chunks | ch00.it02, ch00.it06, ch00.it10, ch01.it06 | A framework is needed to connect these stages |

## Chapter 2: Parsing and Structural Chunking

Chunk along each document's own structure so every retrievable unit stays intact, interpretable, traceable, and permissioned.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Heterogeneous Files into One Block Model | `procedural` | Typed blocks: heading, paragraph, list, table, code, Extraction loss from PDF and HTML, Source offsets for provenance | ch00.it02, ch01.it07 | Extracted PDF text preserves reading order and table structure |
| `ch02.it02` | Why Fixed-Token Splitting Breaks Meaning | `conceptual` | Boundary damage, Orphaned reference, Overlap as a partial patch | ch01.it02, ch01.it06, ch02.it01 | Adding overlap makes fixed-size chunking safe |
| `ch02.it03` | Structure-First Chunking with a Token Budget | `procedural` | Cuts at structural boundaries, Greedy packing up to a budget, Fallback split for oversized blocks | ch02.it02 | Structural chunking means one chunk per heading whatever its size |
| `ch02.it04` | Chunking Tables and Code | `procedural` | Header repetition across row groups, Row-as-sentence serialization, Code split at function boundaries | ch02.it03 | Raw extracted table text is enough for a model to align values with columns |
| `ch02.it05` | Restoring Lost Context: Breadcrumbs and Parents | `mixed` | Heading-path prefix on indexed text, Match a child, read its parent, Deduplication of shared parents | ch02.it03 | The text you search must be identical to the text the generator reads |
| `ch02.it06` | Chunk Records: Stable IDs, Versions, and Inherited ACLs | `procedural` | Content hash as a stable chunk ID, Document version, Tenant and ACL inheritance | ch00.it09, ch01.it04, ch02.it03 | A chunk with no permission field may be treated as public; Permissions can be worked out later from the chunk text |
| `ch02.it07` | Unaided: Diagnose and Compare Chunkers | `mixed` | Evidence-intact rate, Size trade-off: fragmentation versus dilution, One-variable-at-a-time comparison | ch01.it06, ch02.it04, ch02.it05, ch02.it06 | Smaller chunks always retrieve better; One chunk size is best for every corpus |

## Chapter 3: Lexical Retrieval: BM25 from First Principles

Derive BM25 one requirement at a time on top of posting lists, then locate where exact-term matching succeeds and fails.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Analyzers: Deciding What Counts as a Term | `mixed` | Normalization: case, punctuation, stemming, Identifier-preserving tokenization, Same analyzer at index and query time | ch00.it07, ch01.it03 | BM25 matches identifiers correctly however the text is tokenized; Aggressive stemming always helps |
| `ch03.it02` | An Index with Counts and Lengths | `procedural` | Term frequency stored in postings, Document frequency, Chunk length and average length | ch02.it06, ch03.it01 | Term frequency and document frequency measure the same thing |
| `ch03.it03` | Rare Terms Matter: Deriving IDF | `conceptual` | Informativeness of rare terms, log(N/df) weighting, BM25 smoothed IDF | ch00.it03, ch03.it02 | A word that is frequent across the corpus is therefore important |
| `ch03.it04` | Saturating Term Frequency | `conceptual` | Diminishing-returns curve tf/(tf+k1), Saturation parameter k1 | ch03.it02 | A chunk using a word 20 times is 20 times as relevant |
| `ch03.it05` | Length Normalization | `conceptual` | Long-chunk advantage, Relative length dl/avgdl, Strength parameter b | ch03.it04 | Longer chunks deserve higher scores because they contain more |
| `ch03.it06` | Unaided Build: BM25 Top-k Search | `procedural` | Sum of per-term contributions, Score accumulation over matching postings only, Hand-computed golden test | ch00.it02, ch03.it03, ch03.it05 | BM25 scores are probabilities that can be compared across queries |
| `ch03.it07` | Where BM25 Is Blind: Vocabulary Mismatch | `mixed` | Synonym and paraphrase miss, Zero-overlap failure, Query-type slice | ch01.it06, ch03.it06 | Tuning k1 and b can fix synonym misses |

## Chapter 4: Dense Retrieval and Exact Search

Use encoders correctly, establish exact nearest-neighbor search as a reference, and show that dense and lexical retrieval fail on different queries.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | How Encoders Learn Closeness | `conceptual` | Matching pairs pulled together and others pushed apart, Semantic neighborhood, Distinctions that training never rewarded | ch00.it06, ch00.it10 | Each embedding dimension is a human-readable feature; A similarity of 0.8 means the same thing under any model |
| `ch04.it02` | Encoding Chunks and Queries Correctly | `procedural` | Independent query and chunk encoding (bi-encoder), Model-specific query and passage formats, Silent truncation at the input limit, One model version per vector space | ch02.it06, ch04.it01 | If encoding raises no error, the whole chunk was encoded; Vectors from two models are compatible when their dimensions match |
| `ch04.it03` | Exact Nearest-Neighbor Search | `procedural` | Flat (exhaustive) index, Matrix of vectors scored one row per dot product, Nearest versus relevant | ch00.it02, ch00.it06, ch04.it02 | Exact search returns exactly the relevant chunks |
| `ch04.it04` | Anatomy of Dense Misses: IDs, Numbers, Negation | `conceptual` | Identifier and rare-entity blur, Weak sensitivity to numbers and negation, Minimal-pair probe | ch01.it06, ch04.it03 | A larger or newer embedding model removes the need for lexical search |
| `ch04.it05` | Unaided: BM25 vs Dense Head-to-Head | `mixed` | Per-query-type scoreboard, Retriever-exclusive hits, Union recall | ch03.it07, ch04.it04 | If dense retrieval wins on average, BM25 adds nothing |

## Chapter 5: Approximate Nearest-Neighbor Indexes: IVF-PQ and HNSW

Build each approximation by hand to see what it skips, what it compresses, and how to measure the loss.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | The Approximation Bargain and Index Recall | `conceptual` | Exhaustive-scan cost at scale, Index recall against exact results, Index recall versus relevance recall, Recall-latency trade-off | ch00.it08, ch01.it06, ch04.it03 | ANN recall of 0.95 means 95 percent of relevant documents are found; Every vector search needs an ANN index |
| `ch05.it02` | Carving Vector Space with k-Means | `procedural` | Centroid as a group average, Assign-then-update loop, Inverted file (IVF) from centroid to vector IDs | ch00.it04, ch00.it07, ch05.it01 | k-means discovers meaningful human topics |
| `ch05.it03` | IVF Search and the nprobe Dial | `procedural` | Probing the nearest cells, nprobe trade-off, Cell-boundary miss | ch05.it02 | The true nearest neighbor always lies in the cell of the nearest centroid |
| `ch05.it04` | Product Quantization: Shrinking Vectors | `conceptual` | Splitting a vector into slices, Codebook per slice, Byte codes and compression ratio | ch00.it08, ch05.it02 | Quantization drops some dimensions and keeps the rest exact |
| `ch05.it05` | IVF-PQ Scoring and Exact Rescoring | `procedural` | Lookup-table distance from an exact query to codes, Residual: vector minus its cell centroid, Rescoring a shortlist with full vectors | ch05.it03, ch05.it04 | Rescoring recovers neighbors that never reached the shortlist |
| `ch05.it06` | Greedy and Beam Search on a Neighbor Graph | `procedural` | Proximity graph, Greedy walk and local dead end, Candidate beam of width ef | ch00.it02, ch05.it01 | Always stepping to the closest neighbor reaches the globally nearest point |
| `ch05.it07` | HNSW: Layers, M, and ef | `conceptual` | Sparse upper layers for long jumps, M links per node, efConstruction versus efSearch | ch05.it06 | A well-built HNSW graph returns exact results; Changing efSearch requires rebuilding the index |
| `ch05.it08` | Inserts, Deletes, and Tombstones | `conceptual` | Tombstoned entries, Quality decay under churn, Rebuild and compaction | ch00.it09, ch05.it03, ch05.it07 | Deleting a document immediately removes it from every index structure |
| `ch05.it09` | Unaided: Choose and Tune a Vector Index | `mixed` | Budget: corpus size, memory, p95, recall floor, Parameter sweep with a low-level ANN library, Choice among flat, IVF-PQ, and HNSW | ch05.it05, ch05.it07, ch05.it08 | HNSW is the right choice for every workload |

## Chapter 6: Hybrid Fusion, Reranking, and Context Assembly

Merge lexical and dense candidates by rank, reorder them with a joint model, and pack the survivors into a budgeted context.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Why BM25 and Cosine Scores Cannot Simply Be Added | `conceptual` | Incompatible, query-dependent score scales, Per-query min-max normalization, Rank as a common currency | ch03.it06, ch04.it05 | Scores from different retrievers are directly summable |
| `ch06.it02` | Deriving Reciprocal Rank Fusion | `procedural` | Contribution 1/(k + rank), Damping constant k, Summation across ranked lists | ch00.it03, ch06.it01 | RRF uses the retrievers' raw scores; A chunk ranked first by one retriever is sure to lead the fused list |
| `ch06.it03` | Unaided Build: The Hybrid Retriever | `procedural` | Parallel fan-out to two indexes, Merge and deduplicate by chunk ID, Versioned snapshot with atomic swap | ch00.it09, ch05.it09, ch06.it02 | Two separately built indexes stay in sync on their own |
| `ch06.it04` | Measuring Order: MRR and NDCG | `mixed` | Reciprocal rank of the first hit, Discounted cumulative gain, Normalization by the ideal ordering | ch00.it03, ch01.it06 | High Recall@k means the ranking is good |
| `ch06.it05` | Cross-Encoders: Reading Query and Chunk Together | `conceptual` | Joint query-chunk relevance scoring, No precomputed document side, Truncation of the query-chunk pair | ch04.it04, ch06.it04 | A cross-encoder can replace first-stage retrieval |
| `ch06.it06` | Retrieve-Then-Rerank and the Recall Ceiling | `procedural` | Candidate depth, Final cutoff, Recall ceiling set by the first stage | ch06.it03, ch06.it05 | A strong reranker compensates for poor recall |
| `ch06.it07` | Latency Budgets, Timeouts, and Degraded Modes | `conceptual` | Per-stage latency budget, Timeout with fallback, Skippable versus must-block stages | ch00.it08, ch00.it09, ch06.it06 | Parallel calls take as long as the sum of their latencies; Any slow stage can safely be skipped |
| `ch06.it08` | Context Assembly Under a Token Budget | `procedural` | Near-duplicate removal, Budgeted packing and ordering, ID-labeled evidence blocks | ch02.it05, ch06.it06 | Adding more chunks to the context can only help |

## Chapter 7: Permission-Aware and Multi-Tenant Retrieval

Treat authorization as a hard invariant applied before results are selected and rechecked on every path that touches text.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Principals, Tenants, and One Authorization Rule | `mixed` | Principal: verified user plus groups, Single authorization predicate, Deny by default | ch01.it04, ch02.it06 | A user or tenant ID sent by the client can be trusted as is |
| `ch07.it02` | Measuring Post-Filter Recall Collapse | `mixed` | Filter selectivity, Rough survivor estimate k × selectivity, Limits of over-fetching | ch00.it03, ch01.it06, ch07.it01 | Post-filtering preserves recall if you fetch a few times more than k |
| `ch07.it03` | How Post-Filtering Leaks | `conceptual` | Restricted text in rerankers, logs, and traces, Side channels in counts, timing, and statistics, One forgotten code path | ch06.it07, ch06.it08, ch07.it01 | If the final answer omits restricted text, nothing leaked |
| `ch07.it04` | Pre-Filtering the Lexical Index | `procedural` | Allowed-ID set per request, Filtering during score accumulation, Tenant-scoped term statistics | ch03.it06, ch07.it01 | Corpus-wide term statistics reveal nothing about other tenants |
| `ch07.it05` | Filtered Vector Search | `conceptual` | Filtering during index traversal, Graph fragmentation under selective filters, Exact-search fallback for small allowed sets | ch04.it03, ch05.it03, ch05.it07, ch07.it01 | Adding a filter to HNSW is free and preserves recall |
| `ch07.it06` | Tenant Isolation Designs | `conceptual` | Index per tenant, Partitioned shared index, Noisy neighbors and operating cost | ch07.it04, ch07.it05 | A shared index with a tenant filter isolates as strongly as separate indexes; An index per user scales cleanly |
| `ch07.it07` | Sharding and Scatter-Gather Search | `conceptual` | Shard placement by tenant or hash, Merging per-shard top k, Score comparability across shards, Slowest-shard latency and partial results | ch06.it07, ch07.it06 | Asking each of s shards for k/s results yields the global top k |
| `ch07.it08` | Leaks Through Parent Expansion and Caches | `conceptual` | Re-authorization of every expanded chunk, Permission-scoped cache keys, Index version in cache keys | ch02.it05, ch07.it01, ch07.it03 | Access to a child chunk implies access to its parent; A cache keyed on question text alone is safe |
| `ch07.it09` | Revocation, Deletion, and Staleness | `conceptual` | Permission propagation lag, Query-time check against the source of truth, Second check as defense in depth | ch00.it09, ch05.it08, ch07.it01 | Permissions copied into the index at ingestion stay correct |
| `ch07.it10` | Unaided: Enforce, Then Attack Your Filter | `procedural` | Canary documents, User-by-document permission matrix, Leak assertions at every stage boundary | ch06.it08, ch07.it04, ch07.it05, ch07.it08, ch07.it09 | Passing tests with one admin and one ordinary user proves isolation |

## Chapter 8: Grounded Generation: Citations and Abstention

Turn model output into checkable claims that are either verified against permitted evidence or withheld.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | The Evidence Prompt as a Contract | `procedural` | Separated instructions, evidence, and question, Per-claim citation markers, Parseable output format | ch00.it10, ch01.it01, ch06.it08 | Telling the model to use only the context guarantees it will |
| `ch08.it02` | Faithful, Correct, and Complete Differ | `conceptual` | Faithfulness to evidence, Correctness against reality, Completeness, Conflicting or outdated sources | ch02.it06, ch08.it01 | A grounded answer is necessarily true; The top-ranked chunk is the most current one |
| `ch08.it03` | Mechanical Citation Checks | `procedural` | Cited ID must be in this request's context, Quote and number matching, Uncited-claim detection | ch08.it01 | A citation pointing to a real chunk proves the claim |
| `ch08.it04` | Claim-Level Support Verification | `mixed` | Atomic claims, Support check against cited text only, Verifier error | ch08.it02, ch08.it03 | A second model call is an infallible fact checker |
| `ch08.it05` | Abstention When Evidence Is Insufficient | `conceptual` | Answer, partial answer, or abstain, Unanswerable query cases, Refusals that reveal nothing restricted | ch07.it03, ch08.it02 | Abstaining is always a system failure; Saying that a restricted file exists reveals nothing |
| `ch08.it06` | Choosing the Abstention Threshold | `mixed` | Evidence-sufficiency signal, False answers versus false refusals, Tune and test query split | ch06.it06, ch08.it05 | A retrieval score above a fixed number means the answer is present |
| `ch08.it07` | Unaided Build: The Enforcement Loop | `procedural` | Validation before display, Bounded repair attempt, Fail-closed fallback to abstention | ch06.it07, ch08.it04, ch08.it06 | Retrying until validation passes is safe |
| `ch08.it08` | Instructions Hidden in Documents | `conceptual` | Indirect prompt injection, Retrieved text as untrusted data, Layered containment with least privilege | ch07.it10, ch08.it07 | Delimiters around retrieved text prevent injection |

## Chapter 9: Failure Diagnosis, Evaluation, and Capstone

Localize each failure to a stage with evidence, then design, build, and debug a complete system on unseen material.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | Workload Slices and a Trustworthy Eval Set | `mixed` | Query-type slices, Unanswerable and permission-restricted cases, Label review and tune-test contamination | ch01.it06, ch07.it01, ch08.it06 | Questions generated from chunks represent real user queries |
| `ch09.it02` | Answer-Side Metrics and Model Judges | `mixed` | Citation precision and recall, Correct-abstention and false-refusal rates, Judge agreement with human labels | ch08.it04, ch09.it01 | One end-to-end accuracy number is enough to guide fixes |
| `ch09.it03` | Isolating Stages by Substituting Perfect Ones | `conceptual` | Gold-context generation test, Exact search in place of ANN, First stage where gold evidence disappears | ch05.it01, ch06.it06, ch08.it07, ch09.it01 | A wrong answer when the fact is in the corpus must be a retrieval problem |
| `ch09.it04` | The Failure-Attribution Decision Tree | `procedural` | Chunking or parsing verdict, Recall versus ranking verdict, Generation verdict, Authorization verdict | ch02.it07, ch07.it10, ch09.it02, ch09.it03 | Every bad answer has exactly one cause; A correctly permission-blocked result is a recall bug |
| `ch09.it05` | Is the Gain Real? Noise in Small Eval Sets | `mixed` | Paired per-query comparison, Resampling queries to see the spread, Regressions hidden by averages | ch06.it04, ch09.it01 | A two-point gain on 50 queries proves the new system is better |
| `ch09.it06` | Tracing and Regression Gates | `procedural` | Replayable, redacted request trace, Regression suite as a release gate, Workload drift | ch09.it04, ch09.it05 | Once evaluation passes at launch, quality stays fixed |
| `ch09.it07` | Capstone I: Design from Corpus and Workload | `mixed` | Corpus and workload audit, Design record with rejected alternatives, Acceptance criteria per stage | ch02.it07, ch05.it09, ch07.it06, ch09.it01 | A design that worked on the last corpus transfers unchanged |
| `ch09.it08` | Capstone II: Build the Pipeline Unaided | `procedural` | Module boundaries with testable contracts, End-to-end integration tests | ch07.it10, ch08.it08, ch09.it06, ch09.it07 | Stages that pass their own tests will work together |
| `ch09.it09` | Capstone III: Diagnose Planted Faults | `mixed` | Blind fault diagnosis, Predict-probe-fix loop, Before-and-after evidence report | ch09.it04, ch09.it05, ch09.it08 | Changing several components at once is a faster way to debug |
