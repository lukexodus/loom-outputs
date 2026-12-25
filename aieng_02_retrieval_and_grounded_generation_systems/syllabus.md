## Table of Contents: AIEng 02 — Retrieval and Grounded Generation Systems

### Pre-Training: Code, Vectors, Posting Lists, and Cost

- Blank-File Code: Functions, Lists, and Loops
- Dictionaries, JSON Records, and Top-k
- Ratios, Sigma Notation, and Logarithms
- Vectors, Dot Product, and Length
- Cosine Similarity and Unit Normalization
- Why Dot, Cosine, and Distance Agree on Unit Vectors
- Tokens and Inverted-Index Posting Lists
- Counting Cost: Operations, Bytes, and Latency
- Services, Copies, and Staleness
- Two Black Boxes: Generators and Encoders

### Four Failures First: Anatomy of a Grounded System

- Failure Case: The Confident Hallucination
- Failure Case: The Table Cut in Half
- Failure Case: The Exact-ID Miss
- Failure Case: The Silent Permission Leak
- Pipeline Anatomy: Build the Index, Answer the Query
- Gold Evidence and Recall@k
- Unaided Build: The Naive End-to-End Baseline

### Parsing and Structural Chunking

- Heterogeneous Files into One Block Model
- Why Fixed-Token Splitting Breaks Meaning
- Structure-First Chunking with a Token Budget
- Chunking Tables and Code
- Restoring Lost Context: Breadcrumbs and Parents
- Chunk Records: Stable IDs, Versions, and Inherited ACLs
- Unaided: Diagnose and Compare Chunkers

### Lexical Retrieval: BM25 from First Principles

- Analyzers: Deciding What Counts as a Term
- An Index with Counts and Lengths
- Rare Terms Matter: Deriving IDF
- Saturating Term Frequency
- Length Normalization
- Unaided Build: BM25 Top-k Search
- Where BM25 Is Blind: Vocabulary Mismatch

### Dense Retrieval and Exact Search

- How Encoders Learn Closeness
- Encoding Chunks and Queries Correctly
- Exact Nearest-Neighbor Search
- Anatomy of Dense Misses: IDs, Numbers, Negation
- Unaided: BM25 vs Dense Head-to-Head

### Approximate Nearest-Neighbor Indexes: IVF-PQ and HNSW

- The Approximation Bargain and Index Recall
- Carving Vector Space with k-Means
- IVF Search and the nprobe Dial
- Product Quantization: Shrinking Vectors
- IVF-PQ Scoring and Exact Rescoring
- Greedy and Beam Search on a Neighbor Graph
- HNSW: Layers, M, and ef
- Inserts, Deletes, and Tombstones
- Unaided: Choose and Tune a Vector Index

### Hybrid Fusion, Reranking, and Context Assembly

- Why BM25 and Cosine Scores Cannot Simply Be Added
- Deriving Reciprocal Rank Fusion
- Unaided Build: The Hybrid Retriever
- Measuring Order: MRR and NDCG
- Cross-Encoders: Reading Query and Chunk Together
- Retrieve-Then-Rerank and the Recall Ceiling
- Latency Budgets, Timeouts, and Degraded Modes
- Context Assembly Under a Token Budget

### Permission-Aware and Multi-Tenant Retrieval

- Principals, Tenants, and One Authorization Rule
- Measuring Post-Filter Recall Collapse
- How Post-Filtering Leaks
- Pre-Filtering the Lexical Index
- Filtered Vector Search
- Tenant Isolation Designs
- Sharding and Scatter-Gather Search
- Leaks Through Parent Expansion and Caches
- Revocation, Deletion, and Staleness
- Unaided: Enforce, Then Attack Your Filter

### Grounded Generation: Citations and Abstention

- The Evidence Prompt as a Contract
- Faithful, Correct, and Complete Differ
- Mechanical Citation Checks
- Claim-Level Support Verification
- Abstention When Evidence Is Insufficient
- Choosing the Abstention Threshold
- Unaided Build: The Enforcement Loop
- Instructions Hidden in Documents

### Failure Diagnosis, Evaluation, and Capstone

- Workload Slices and a Trustworthy Eval Set
- Answer-Side Metrics and Model Judges
- Isolating Stages by Substituting Perfect Ones
- The Failure-Attribution Decision Tree
- Is the Gain Real? Noise in Small Eval Sets
- Tracing and Regression Gates
- Capstone I: Design from Corpus and Workload
- Capstone II: Build the Pipeline Unaided
- Capstone III: Diagnose Planted Faults
