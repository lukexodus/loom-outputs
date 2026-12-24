# Course Blueprint: Deep Learning, PyTorch & Modern LLM Systems

- **Expertise Level:** `novice`
- **Learning Goal:** Derive and implement backpropagation, neural architectures (MLPs, CNNs, Transformers with self-attention and KV-cache), training/fine-tuning loops, and rigorous LLM evaluation/RAG pipelines in PyTorch — unaided.
- **Assumed Prerequisites:** Integer, fraction, and decimal arithmetic, Rearranging a single linear equation, Reading simple Python code, Running a script or notebook cell, Reading an x-y line graph
- **Detected Pre-Training Gaps:** Writing Python functions and classes unaided, Multi-step algebra, function composition, exponents, and logarithms, Summation notation and index bookkeeping, Binary and floating-point number representation, Vectors, matrices, and matrix multiplication, Limits, derivatives, the chain rule, and line-by-line derivation, Partial derivatives, gradients, and gradient descent, Probability distributions, conditional probability, and expectation, Variance, sampling, estimators, and standard error, Machine-learning framing: parameters, loss, data splits, and generalization

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)
Domain [Systems Thinking | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)
Domain [Machine Learning | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)
Domain [Modern Hebrew | novice]: known=Alef-Bet (22 consonant letters + 5 final letters / sofiot), Basic nikkud vowel marks (reading voweled Hebrew text) (Already reads the Alef-Bet and basic nikkud. Skip baby-step letter introductions; focus Unit 1 on high-leverage phonology/orthography consolidation (begadkefat dagesh, shin/sin, gutturals, stress, and bridging from voweled nikkud to unvoweled ktiv male). Teach grammar, vocabulary, and binyanim from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Writing Python Functions from a Blank File"]
    ch00_it02["ch00.it02: Classes, Objects, and State"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Algebra Moves and Function Composition"]
    ch00_it04["ch00.it04: Exponents and Logarithms"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Summation Notation, Indices, and Means"]
    ch00_it01 --> ch00_it05
    ch00_it03 --> ch00_it05
    ch00_it06["ch00.it06: Bits, Bytes, and Floating-Point Numbers"]
    ch00_it04 --> ch00_it06
    ch00_it07["ch00.it07: Vectors, Matrices, and Matrix Multiplication"]
    ch00_it05 --> ch00_it07
    ch00_it08["ch00.it08: Derivatives as Local Sensitivity"]
    ch00_it03 --> ch00_it08
    ch00_it06 --> ch00_it08
    ch00_it09["ch00.it09: Derivative Rules and the Chain Rule"]
    ch00_it04 --> ch00_it09
    ch00_it08 --> ch00_it09
    ch00_it10["ch00.it10: Partial Derivatives, Gradients, and a Downhill Step"]
    ch00_it07 --> ch00_it10
    ch00_it09 --> ch00_it10
    ch00_it11["ch00.it11: Probability Distributions and Conditioning"]
    ch00_it05 --> ch00_it11
    ch00_it12["ch00.it12: Variance, Sampling, and Estimators"]
    ch00_it11 --> ch00_it12
    ch00_it13["ch00.it13: The Learning Problem: Model, Loss, Generalization"]
    ch00_it10 --> ch00_it13
    ch00_it12 --> ch00_it13
    ch01_it01["ch01.it01: Tensors, Named Shapes, and Indexing"]
    ch00_it07 --> ch01_it01
    ch00_it01 --> ch01_it01
    ch01_it02["ch01.it02: Reductions and Broadcasting"]
    ch01_it01 --> ch01_it02
    ch00_it05 --> ch01_it02
    ch01_it03["ch01.it03: Batched Matrix Multiplication and einsum"]
    ch01_it02 --> ch01_it03
    ch00_it07 --> ch01_it03
    ch01_it04["ch01.it04: Strides, Views, and Copies"]
    ch01_it01 --> ch01_it04
    ch00_it02 --> ch01_it04
    ch01_it05["ch01.it05: Dtypes, Devices, and Memory Footprint"]
    ch01_it01 --> ch01_it05
    ch00_it06 --> ch01_it05
    ch02_it01["ch02.it01: Computation Graphs and Local Derivatives"]
    ch00_it09 --> ch02_it01
    ch00_it10 --> ch02_it01
    ch02_it02["ch02.it02: Reverse-Mode Accumulation by Hand"]
    ch02_it01 --> ch02_it02
    ch00_it10 --> ch02_it02
    ch02_it03["ch02.it03: Build a Scalar Autograd Engine"]
    ch02_it02 --> ch02_it03
    ch00_it02 --> ch02_it03
    ch02_it04["ch02.it04: Gradients of Matrix Operations"]
    ch02_it02 --> ch02_it04
    ch01_it03 --> ch02_it04
    ch01_it02 --> ch02_it04
    ch02_it05["ch02.it05: PyTorch Autograd"]
    ch02_it03 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch01_it04 --> ch02_it05
    ch02_it06["ch02.it06: Gradient Checking and Custom Backward"]
    ch02_it05 --> ch02_it06
    ch00_it06 --> ch02_it06
    ch00_it08 --> ch02_it06
    ch03_it01["ch03.it01: Linear Layers and Nonlinearity"]
    ch01_it03 --> ch03_it01
    ch00_it13 --> ch03_it01
    ch03_it02["ch03.it02: Softmax and Cross-Entropy"]
    ch00_it04 --> ch03_it02
    ch00_it06 --> ch03_it02
    ch00_it11 --> ch03_it02
    ch01_it02 --> ch03_it02
    ch03_it03["ch03.it03: Backpropagating an MLP Without Autograd"]
    ch02_it04 --> ch03_it03
    ch03_it01 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Mini-Batch SGD and the Canonical Loop"]
    ch03_it03 --> ch03_it04
    ch02_it05 --> ch03_it04
    ch00_it12 --> ch03_it04
    ch00_it13 --> ch03_it04
    ch03_it05["ch03.it05: nn.Module, DataLoader, and Validation"]
    ch03_it04 --> ch03_it05
    ch00_it02 --> ch03_it05
    ch04_it01["ch04.it01: Initialization and Signal Propagation"]
    ch03_it05 --> ch04_it01
    ch00_it12 --> ch04_it01
    ch04_it02["ch04.it02: Momentum, Adam, and AdamW"]
    ch03_it04 --> ch04_it02
    ch04_it03["ch04.it03: Schedules, Clipping, and Debugging Training"]
    ch04_it01 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Generalization and Regularization"]
    ch03_it05 --> ch04_it04
    ch00_it13 --> ch04_it04
    ch04_it05["ch04.it05: Reproducible Runs: Seeds, Checkpoints, Configs"]
    ch04_it02 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch00_it12 --> ch04_it05
    ch05_it01["ch05.it01: Convolution as Weight Sharing"]
    ch03_it01 --> ch05_it01
    ch01_it01 --> ch05_it01
    ch05_it02["ch05.it02: Convolution Shapes, Channels, and Pooling"]
    ch05_it01 --> ch05_it02
    ch03_it05 --> ch05_it02
    ch05_it03["ch05.it03: Implement Conv2d and Compare Against an MLP"]
    ch05_it02 --> ch05_it03
    ch02_it04 --> ch05_it03
    ch04_it05 --> ch05_it03
    ch05_it04["ch05.it04: Normalization and Residual Connections"]
    ch04_it01 --> ch05_it04
    ch04_it04 --> ch05_it04
    ch05_it02 --> ch05_it04
    ch06_it01["ch06.it01: Tokenization and Byte-Pair Encoding"]
    ch00_it01 --> ch06_it01
    ch00_it06 --> ch06_it01
    ch06_it02["ch06.it02: Next-Token Prediction and the Bigram Baseline"]
    ch06_it01 --> ch06_it02
    ch03_it02 --> ch06_it02
    ch00_it11 --> ch06_it02
    ch06_it03["ch06.it03: Embeddings and a Fixed-Window Neural LM"]
    ch06_it02 --> ch06_it03
    ch03_it05 --> ch06_it03
    ch06_it04["ch06.it04: Attention as Soft Lookup"]
    ch06_it03 --> ch06_it04
    ch00_it07 --> ch06_it04
    ch03_it02 --> ch06_it04
    ch06_it05["ch06.it05: Scaled Causal Self-Attention"]
    ch06_it04 --> ch06_it05
    ch01_it03 --> ch06_it05
    ch00_it12 --> ch06_it05
    ch06_it06["ch06.it06: Multi-Head Attention"]
    ch06_it05 --> ch06_it06
    ch01_it04 --> ch06_it06
    ch06_it07["ch06.it07: Giving Attention a Sense of Order"]
    ch06_it05 --> ch06_it07
    ch00_it07 --> ch06_it07
    ch07_it01["ch07.it01: The Transformer Block"]
    ch06_it06 --> ch07_it01
    ch06_it07 --> ch07_it01
    ch05_it04 --> ch07_it01
    ch07_it02["ch07.it02: Assemble and Train a Mini-GPT"]
    ch07_it01 --> ch07_it02
    ch06_it02 --> ch07_it02
    ch04_it03 --> ch07_it02
    ch04_it05 --> ch07_it02
    ch07_it03["ch07.it03: Decoding Strategies"]
    ch07_it02 --> ch07_it03
    ch03_it02 --> ch07_it03
    ch07_it04["ch07.it04: KV-Cache: Incremental Attention"]
    ch07_it03 --> ch07_it04
    ch06_it06 --> ch07_it04
    ch06_it07 --> ch07_it04
    ch07_it05["ch07.it05: Inference Cost Accounting"]
    ch07_it04 --> ch07_it05
    ch01_it05 --> ch07_it05
    ch07_it06["ch07.it06: Unaided Rebuild: GPT with Cache and Tests"]
    ch07_it04 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch08_it01["ch08.it01: Transfer Learning and Freezing"]
    ch07_it02 --> ch08_it01
    ch04_it04 --> ch08_it01
    ch08_it02["ch08.it02: Supervised Fine-Tuning Data and Loss Masking"]
    ch08_it01 --> ch08_it02
    ch06_it01 --> ch08_it02
    ch06_it05 --> ch08_it02
    ch08_it03["ch08.it03: LoRA: Low-Rank Adaptation"]
    ch08_it01 --> ch08_it03
    ch00_it07 --> ch08_it03
    ch08_it04["ch08.it04: Mixed Precision and Gradient Accumulation"]
    ch08_it02 --> ch08_it04
    ch01_it05 --> ch08_it04
    ch04_it03 --> ch08_it04
    ch08_it05["ch08.it05: Training Across Multiple Devices"]
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Scaling Laws and Compute Budgets"]
    ch07_it05 --> ch08_it06
    ch00_it04 --> ch08_it06
    ch08_it07["ch08.it07: Quantization Arithmetic"]
    ch01_it05 --> ch08_it07
    ch00_it06 --> ch08_it07
    ch08_it08["ch08.it08: Quantized Inference and Its Trade-offs"]
    ch08_it07 --> ch08_it08
    ch08_it03 --> ch08_it08
    ch07_it05 --> ch08_it08
    ch09_it01["ch09.it01: The Evaluation Harness"]
    ch04_it05 --> ch09_it01
    ch07_it03 --> ch09_it01
    ch09_it02["ch09.it02: Metrics and Scorers"]
    ch09_it01 --> ch09_it02
    ch06_it02 --> ch09_it02
    ch09_it03["ch09.it03: Confidence Intervals by Bootstrap"]
    ch09_it02 --> ch09_it03
    ch00_it12 --> ch09_it03
    ch09_it04["ch09.it04: Hypothesis Tests and Decision Rules"]
    ch09_it03 --> ch09_it04
    ch00_it11 --> ch09_it04
    ch09_it05["ch09.it05: Validity Threats and Error Analysis"]
    ch09_it04 --> ch09_it05
    ch00_it13 --> ch09_it05
    ch09_it06["ch09.it06: Chunking, Lexical Retrieval, and Retrieval Metrics"]
    ch09_it02 --> ch09_it06
    ch06_it01 --> ch09_it06
    ch00_it04 --> ch09_it06
    ch09_it07["ch09.it07: Dense Retrieval with Embeddings"]
    ch09_it06 --> ch09_it07
    ch06_it03 --> ch09_it07
    ch07_it01 --> ch09_it07
    ch09_it08["ch09.it08: Assembling a Grounded RAG Pipeline"]
    ch09_it07 --> ch09_it08
    ch07_it03 --> ch09_it08
    ch09_it09["ch09.it09: Evaluating RAG: Retrieval Versus Generation"]
    ch09_it08 --> ch09_it09
    ch09_it05 --> ch09_it09
    ch09_it10["ch09.it10: Capstone: Unaided System and Evaluation Report"]
    ch09_it09 --> ch09_it10
    ch08_it08 --> ch09_it10
    ch07_it06 --> ch09_it10
```

## Chapter 0: Pre-Training: Code, Math, and Machine Learning from Zero *(Pre-Training)*

Build every term in 'a program adjusts a function's numbers to shrink a measured error' before any deep learning begins.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Writing Python Functions from a Blank File | `procedural` | arguments and return values, loop with accumulator, assert-based self-test | Reading simple Python code, Running a script or notebook cell | If I can follow a function, I can write it; print and return do the same job |
| `ch00.it02` | Classes, Objects, and State | `procedural` | class versus instance, __init__ and self, __call__ method, interface versus implementation | ch00.it01 | b = a makes an independent copy of a list or object; The caller must pass self explicitly |
| `ch00.it03` | Algebra Moves and Function Composition | `procedural` | function as input-output rule, distributing and factoring, function composition | Integer, fraction, and decimal arithmetic, Rearranging a single linear equation, Reading an x-y line graph | (a + b)² equals a² + b²; f(g(x)) and g(f(x)) are interchangeable |
| `ch00.it04` | Exponents and Logarithms | `procedural` | exponent rules, exp and natural log as inverses, log turns products into sums | ch00.it03 | log(a + b) equals log a + log b; A more negative log means a larger input |
| `ch00.it05` | Summation Notation, Indices, and Means | `procedural` | sigma notation, double sums over two indices, mean as a normalized sum | ch00.it01, ch00.it03 | The summation index keeps a value outside its sum; The mean of group means always equals the overall mean |
| `ch00.it06` | Bits, Bytes, and Floating-Point Numbers | `conceptual` | bit and byte, floating-point exponent and mantissa, rounding, overflow, and underflow | ch00.it04 | Computers store decimal numbers exactly; Overflow inside a tensor operation always raises an error |
| `ch00.it07` | Vectors, Matrices, and Matrix Multiplication | `procedural` | vector and matrix, dot product, matrix product, inner-dimension shape rule | ch00.it05 | Matrix multiplication is element-by-element; AB always equals BA |
| `ch00.it08` | Derivatives as Local Sensitivity | `conceptual` | difference quotient, limit, derivative as local slope, finite-difference estimate | ch00.it03, ch00.it06 | A derivative is the function value divided by the input; A smaller h on a computer always gives a better estimate |
| `ch00.it09` | Derivative Rules and the Chain Rule | `procedural` | power, sum, and product rules, derivatives of exp and log, chain rule | ch00.it04, ch00.it08 | The derivative of f(g(x)) is f′(g′(x)); Factors along a chain are added rather than multiplied |
| `ch00.it10` | Partial Derivatives, Gradients, and a Downhill Step | `mixed` | partial derivative, gradient vector, gradient-descent update with learning rate | ch00.it07, ch00.it09 | The gradient points straight at the minimum; Moving along the gradient lowers the output |
| `ch00.it11` | Probability Distributions and Conditioning | `conceptual` | discrete distribution, conditional probability and independence, chain rule of probability, expectation | ch00.it05 | P(A|B) equals P(B|A); The expected value is the most likely outcome |
| `ch00.it12` | Variance, Sampling, and Estimators | `conceptual` | variance and standard deviation, sample versus population, estimator and bias, standard error | ch00.it11 | Doubling the sample size halves the error; A large enough sample removes bias |
| `ch00.it13` | The Learning Problem: Model, Loss, Generalization | `conceptual` | parameterized model, loss function, train/validation/test split, underfitting versus overfitting | ch00.it10, ch00.it12 | Low training loss means the model works; Tuning on the test set is fine if no weights train on it |

## Chapter 1: Tensors, Shapes, and the PyTorch Execution Model

A tensor is a flat block of numbers plus a shape recipe, and you predict the recipe before running the code.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Tensors, Named Shapes, and Indexing | `mixed` | rank and shape, named axis meanings, indexing and slicing | ch00.it07, ch00.it01 | The number of dimensions is the number of elements; x[0] and x[:, 0] select the same data |
| `ch01.it02` | Reductions and Broadcasting | `procedural` | reduction along a dimension, keepdim, broadcasting rules | ch01.it01, ch00.it05 | sum(dim=0) sums within each row; If code runs without error, the shapes were right |
| `ch01.it03` | Batched Matrix Multiplication and einsum | `procedural` | batched matmul, einsum index notation, vectorization | ch01.it02, ch00.it07 | The * operator performs matrix multiplication; einsum letters name tensors rather than axes |
| `ch01.it04` | Strides, Views, and Copies | `conceptual` | contiguous storage and strides, view versus copy, transpose versus reshape, in-place mutation | ch01.it01, ch00.it02 | Transpose and reshape are interchangeable when output shapes match; Slicing always copies data |
| `ch01.it05` | Dtypes, Devices, and Memory Footprint | `mixed` | dtype, device placement, memory footprint arithmetic | ch01.it01, ch00.it06 | Moving one tensor to the GPU moves every tensor it interacts with; float16 has float32's range with fewer digits |

## Chapter 2: Backpropagation and Autograd

Backpropagation is the chain rule walked backward over a graph, computing each intermediate sensitivity once and reusing it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Computation Graphs and Local Derivatives | `conceptual` | computation graph, local derivative, topological order | ch00.it09, ch00.it10 | Each node needs the whole formula to compute its derivative |
| `ch02.it02` | Reverse-Mode Accumulation by Hand | `procedural` | upstream gradient, local-times-upstream rule, summing over multiple paths | ch02.it01, ch00.it10 | A value used twice keeps only the gradient from its last use; Backpropagation is an approximation like finite differences |
| `ch02.it03` | Build a Scalar Autograd Engine | `procedural` | node storing data and grad, closure that remembers its inputs, reverse topological traversal | ch02.it02, ch00.it02 | Gradients can be assigned with = instead of accumulated with +=; Any traversal order works if every node is visited |
| `ch02.it04` | Gradients of Matrix Operations | `procedural` | Jacobian, vector-Jacobian product, gradient takes its variable's shape, summing out broadcast axes | ch02.it02, ch01.it03, ch01.it02 | Backward builds the full Jacobian matrix; Any transpose order that fits the shapes gives the right gradient |
| `ch02.it05` | PyTorch Autograd | `mixed` | leaf tensor with requires_grad, .grad adds across backward calls, no_grad and detach, graph freed after backward | ch02.it03, ch02.it04, ch01.it04 | backward() overwrites .grad; detach() copies the underlying data |
| `ch02.it06` | Gradient Checking and Custom Backward | `procedural` | central-difference check, relative error tolerance, custom autograd Function | ch02.it05, ch00.it06, ch00.it08 | A falling loss proves the gradients are correct; Numerical gradients are cheap enough to train with |

## Chapter 3: Multilayer Perceptrons and the Training Loop

A classifier is linear maps with bends between them, scored by cross-entropy and improved by a five-step loop.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Linear Layers and Nonlinearity | `conceptual` | affine layer, activation function, hidden representation | ch01.it03, ch00.it13 | Stacking linear layers alone adds expressive power; An artificial neuron works like a biological neuron |
| `ch03.it02` | Softmax and Cross-Entropy | `conceptual` | logits, softmax, cross-entropy as negative log-likelihood, log-sum-exp stability | ch00.it04, ch00.it06, ch00.it11, ch01.it02 | nn.CrossEntropyLoss expects probabilities as input; Softmax outputs are trustworthy confidence estimates |
| `ch03.it03` | Backpropagating an MLP Without Autograd | `procedural` | softmax-cross-entropy gradient p − y, layer-by-layer backward pass, mean-reduction scaling | ch02.it04, ch03.it01, ch03.it02 | Sum and mean losses produce identical gradients; A layer's gradient needs no signal from the layer above |
| `ch03.it04` | Mini-Batch SGD and the Canonical Loop | `procedural` | mini-batch gradient as noisy estimator, epoch and shuffling, forward-loss-zero-backward-step cycle | ch03.it03, ch02.it05, ch00.it12, ch00.it13 | optimizer.step() computes the gradients; Every mini-batch gradient matches the full-data direction |
| `ch03.it05` | nn.Module, DataLoader, and Validation | `mixed` | parameter registration, Dataset and DataLoader, validation loop | ch03.it04, ch00.it02 | Layers kept in a plain Python list are registered and trained; nn.Linear(in, out) holds only in × out parameters by default |

## Chapter 4: Training Dynamics and Reproducibility

Treat training as a system you instrument: signal size, step size, generalization gap, and sources of randomness.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Initialization and Signal Propagation | `conceptual` | symmetry breaking, activation variance across depth, vanishing and exploding gradients, Xavier and He scaling | ch03.it05, ch00.it12 | All-zero weights are a neutral starting point; Poor initialization only slows training and never stalls it |
| `ch04.it02` | Momentum, Adam, and AdamW | `procedural` | momentum, per-parameter adaptive scaling, decoupled weight decay | ch03.it04 | Adam removes the need to choose a learning rate; Weight decay and an L2 penalty are identical under every optimizer |
| `ch04.it03` | Schedules, Clipping, and Debugging Training | `procedural` | warmup and decay schedule, gradient-norm clipping, overfit-one-batch test | ch04.it01, ch04.it02 | A stalled loss is fixed by more epochs; Gradient clipping cures every kind of divergence |
| `ch04.it04` | Generalization and Regularization | `conceptual` | generalization gap, dropout, early stopping, train versus eval mode | ch03.it05, ch00.it13 | model.eval() turns off gradient tracking; More regularization always improves validation loss |
| `ch04.it05` | Reproducible Runs: Seeds, Checkpoints, Configs | `procedural` | sources of nondeterminism, full training checkpoint, run configuration record, seed-to-seed variation | ch04.it02, ch04.it04, ch00.it12 | One seed guarantees identical results everywhere; Saving model weights is enough to resume training |

## Chapter 5: Convolutional Networks and Residual Design

A convolution is a small linear layer reused at every position, an assumption about data that buys efficiency and can fail.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Convolution as Weight Sharing | `conceptual` | local connectivity, weight sharing, translation equivariance | ch03.it01, ch01.it01 | CNNs are automatically invariant to shifts, rotations, and scale; Deep-learning convolution flips the kernel like the textbook definition |
| `ch05.it02` | Convolution Shapes, Channels, and Pooling | `procedural` | padding and stride formula, input and output channels, pooling, receptive field | ch05.it01, ch03.it05 | A 3×3 convolution has 9 weights regardless of channel count; Pooling layers learn weights |
| `ch05.it03` | Implement Conv2d and Compare Against an MLP | `procedural` | unfold-based convolution, gradient summed over shared positions, controlled architecture comparison | ch05.it02, ch02.it04, ch04.it05 | A shared weight receives gradient from only one position; Higher accuracy on one seed proves the better architecture |
| `ch05.it04` | Normalization and Residual Connections | `conceptual` | batch normalization, layer normalization, residual connection | ch04.it01, ch04.it04, ch05.it02 | BatchNorm and LayerNorm average over the same axes; Residual connections help mainly by adding parameters |

## Chapter 6: Tokens, Embeddings, and Self-Attention

Turn text into next-token prediction, then let each position gather information from earlier ones by learned similarity.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Tokenization and Byte-Pair Encoding | `mixed` | vocabulary and token IDs, byte-pair merges, special tokens | ch00.it01, ch00.it06 | One token is one word; Numerically close token IDs have similar meanings |
| `ch06.it02` | Next-Token Prediction and the Bigram Baseline | `conceptual` | autoregressive factorization, shifted input-target pairs, perplexity | ch06.it01, ch03.it02, ch00.it11 | Training predicts only the final token of each sequence; Perplexities from different tokenizers are directly comparable |
| `ch06.it03` | Embeddings and a Fixed-Window Neural LM | `mixed` | embedding lookup table, one-hot times matrix equivalence, fixed context window | ch06.it02, ch03.it05 | Embedding vectors are hand-written word definitions; A table lookup cannot receive gradients |
| `ch06.it04` | Attention as Soft Lookup | `conceptual` | query, key, and value, dot-product similarity scores, attention-weighted average | ch06.it03, ch00.it07, ch03.it02 | Attention weights are fixed learned parameters; Attention weights faithfully explain the model's decision |
| `ch06.it05` | Scaled Causal Self-Attention | `procedural` | scaling by the square root of key size, causal mask, batched T×T score matrix | ch06.it04, ch01.it03, ch00.it12 | Zeroing future weights after softmax equals setting their scores to −inf before it; Square-root scaling is cosmetic |
| `ch06.it06` | Multi-Head Attention | `procedural` | head split and merge, output projection, per-head subspaces | ch06.it05, ch01.it04 | Each head processes a different subset of tokens; Doubling heads at fixed width doubles attention parameters |
| `ch06.it07` | Giving Attention a Sense of Order | `conceptual` | permutation symmetry of attention, learned positional embeddings, 2-D rotation, rotary position embedding | ch06.it05, ch00.it07 | Attention knows token order from tensor index alone; Rotary embeddings add a position vector to the token embedding |

## Chapter 7: Transformer Language Models, Decoding, and KV-Cache

Stack attention and feed-forward blocks into a GPT, generate token by token, and cache what would otherwise be recomputed.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | The Transformer Block | `procedural` | pre-norm residual block, position-wise feed-forward network, token mixing versus feature mixing | ch06.it06, ch06.it07, ch05.it04 | The feed-forward sublayer lets tokens exchange information; LayerNorm in a Transformer averages across the batch |
| `ch07.it02` | Assemble and Train a Mini-GPT | `procedural` | vocabulary output head, weight tying, ln(V) initial-loss check, parameter budget | ch07.it01, ch06.it02, ch04.it03, ch04.it05 | Training needs a separate forward pass per target position; The initial loss carries no information |
| `ch07.it03` | Decoding Strategies | `mixed` | autoregressive generation loop, temperature, top-k and nucleus sampling | ch07.it02, ch03.it02 | Temperature changes what the model has learned; Greedy decoding finds the most probable full sequence |
| `ch07.it04` | KV-Cache: Incremental Attention | `procedural` | redundant recomputation, cached keys and values per layer, prefill versus decode, position offset | ch07.it03, ch06.it06, ch06.it07 | The cache stores earlier logits or attention weights; With a cache, each new token costs the same at any context length |
| `ch07.it05` | Inference Cost Accounting | `conceptual` | attention compute versus sequence length, KV-cache memory formula, latency versus throughput | ch07.it04, ch01.it05 | A KV-cache saves memory; Doubling sequence length only doubles full-sequence attention compute |
| `ch07.it06` | Unaided Rebuild: GPT with Cache and Tests | `procedural` | shape contracts as specification, causality and cache-equivalence tests | ch07.it04, ch07.it05 | Fluent generated text proves the implementation is correct |

## Chapter 8: Fine-Tuning, Scaling, and Quantization

Adapt a pretrained model inside a hardware budget and measure what every saving costs.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Transfer Learning and Freezing | `conceptual` | pretrained checkpoint reuse, parameter freezing, catastrophic forgetting | ch07.it02, ch04.it04 | Freezing a layer removes it from the forward pass; Fine-tuning reliably inserts new facts |
| `ch08.it02` | Supervised Fine-Tuning Data and Loss Masking | `procedural` | instruction template, ignored label positions, padding and attention mask | ch08.it01, ch06.it01, ch06.it05 | Padding is harmless without any masking; The prompt template is cosmetic and may change at inference |
| `ch08.it03` | LoRA: Low-Rank Adaptation | `mixed` | matrix rank, low-rank update BA, adapter merging | ch08.it01, ch00.it07 | LoRA shrinks inference memory; Rank r means only r weights change |
| `ch08.it04` | Mixed Precision and Gradient Accumulation | `procedural` | autocast with float16 or bfloat16, loss scaling, gradient accumulation | ch08.it02, ch01.it05, ch04.it03 | bfloat16 is more precise than float16; Gradient accumulation makes training faster |
| `ch08.it05` | Training Across Multiple Devices | `conceptual` | workers and all-reduce, data parallelism, tensor and pipeline parallelism, sharded training state | ch08.it04 | Doubling GPUs always doubles training speed; In data parallelism each worker holds a different slice of the model |
| `ch08.it06` | Scaling Laws and Compute Budgets | `conceptual` | power law on log-log axes, model size versus data trade-off, extrapolation limits | ch07.it05, ch00.it04 | For fixed compute, the biggest model is always best; Scaling fits are laws of nature valid at any scale |
| `ch08.it07` | Quantization Arithmetic | `procedural` | scale and zero-point, symmetric versus asymmetric mapping, rounding and clipping error, per-channel scaling | ch01.it05, ch00.it06 | Int8 quantization just chops off decimal places; An outlier affects only its own value |
| `ch08.it08` | Quantized Inference and Its Trade-offs | `mixed` | weight-only quantization, activation calibration, QLoRA, quality-memory-speed report | ch08.it07, ch08.it03, ch07.it05 | Fewer bits always means faster inference; 4-bit weights cut total inference memory by the same ratio |

## Chapter 9: Reproducible Evaluation and Retrieval-Augmented Generation

A claim about an LLM system is only as strong as its frozen data, pinned configuration, uncertainty estimate, and failure breakdown.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | The Evaluation Harness | `procedural` | versioned evaluation set, run manifest, per-example logging | ch04.it05, ch07.it03 | A score is meaningful without its prompt and decoding settings; Temperature zero guarantees identical outputs on every system |
| `ch09.it02` | Metrics and Scorers | `conceptual` | normalized exact match, precision, recall, and F1, model-graded scoring with human validation | ch09.it01, ch06.it02 | One benchmark number captures model quality; An LLM judge is objective ground truth |
| `ch09.it03` | Confidence Intervals by Bootstrap | `procedural` | paired per-example differences, bootstrap resampling, confidence interval | ch09.it02, ch00.it12 | A computed 95% interval has a 95% chance of containing the truth; Resampling can correct a biased evaluation set |
| `ch09.it04` | Hypothesis Tests and Decision Rules | `conceptual` | null hypothesis with permutation test, p-value, multiple comparisons, practical significance | ch09.it03, ch00.it11 | A p-value is the probability that the two models are equal; A statistically significant gain is automatically worth shipping |
| `ch09.it05` | Validity Threats and Error Analysis | `conceptual` | train-test contamination, dev/test discipline for prompts, slice-based error analysis | ch09.it04, ch00.it13 | Tuning prompts on the test set is fine because no weights change; A high average means every slice is served well |
| `ch09.it06` | Chunking, Lexical Retrieval, and Retrieval Metrics | `procedural` | document chunking, TF-IDF and BM25 scoring, recall@k and mean reciprocal rank | ch09.it02, ch06.it01, ch00.it04 | Keyword search is obsolete once embeddings exist; Larger chunks are always better because they hold more context |
| `ch09.it07` | Dense Retrieval with Embeddings | `mixed` | bidirectional text encoder with pooling, cosine similarity, exact versus approximate nearest neighbors | ch09.it06, ch06.it03, ch07.it01 | The most similar chunk necessarily contains the answer; Embeddings from different models can share one index |
| `ch09.it08` | Assembling a Grounded RAG Pipeline | `procedural` | token-budgeted context assembly, cited grounded prompt, abstention rule | ch09.it07, ch07.it03 | RAG eliminates hallucination; Adding more chunks can only help |
| `ch09.it09` | Evaluating RAG: Retrieval Versus Generation | `mixed` | failure attribution by stage, faithfulness to evidence, no-context and oracle-context ablations | ch09.it08, ch09.it05 | A correct answer proves the system used the retrieved evidence; Every wrong answer is a model problem |
| `ch09.it10` | Capstone: Unaided System and Evaluation Report | `procedural` | pre-specified comparison plan, claim-evidence-limitation report | ch09.it09, ch08.it08, ch07.it06 | A convincing demo is sufficient evidence of quality |
