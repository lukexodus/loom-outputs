## Table of Contents: Deep Learning, PyTorch & Modern LLM Systems

### Pre-Training: Code, Math, and Machine Learning from Zero

- Writing Python Functions from a Blank File
- Classes, Objects, and State
- Algebra Moves and Function Composition
- Exponents and Logarithms
- Summation Notation, Indices, and Means
- Bits, Bytes, and Floating-Point Numbers
- Vectors, Matrices, and Matrix Multiplication
- Derivatives as Local Sensitivity
- Derivative Rules and the Chain Rule
- Partial Derivatives, Gradients, and a Downhill Step
- Probability Distributions and Conditioning
- Variance, Sampling, and Estimators
- The Learning Problem: Model, Loss, Generalization

### Tensors, Shapes, and the PyTorch Execution Model

- Tensors, Named Shapes, and Indexing
- Reductions and Broadcasting
- Batched Matrix Multiplication and einsum
- Strides, Views, and Copies
- Dtypes, Devices, and Memory Footprint

### Backpropagation and Autograd

- Computation Graphs and Local Derivatives
- Reverse-Mode Accumulation by Hand
- Build a Scalar Autograd Engine
- Gradients of Matrix Operations
- PyTorch Autograd
- Gradient Checking and Custom Backward

### Multilayer Perceptrons and the Training Loop

- Linear Layers and Nonlinearity
- Softmax and Cross-Entropy
- Backpropagating an MLP Without Autograd
- Mini-Batch SGD and the Canonical Loop
- nn.Module, DataLoader, and Validation

### Training Dynamics and Reproducibility

- Initialization and Signal Propagation
- Momentum, Adam, and AdamW
- Schedules, Clipping, and Debugging Training
- Generalization and Regularization
- Reproducible Runs: Seeds, Checkpoints, Configs

### Convolutional Networks and Residual Design

- Convolution as Weight Sharing
- Convolution Shapes, Channels, and Pooling
- Implement Conv2d and Compare Against an MLP
- Normalization and Residual Connections

### Tokens, Embeddings, and Self-Attention

- Tokenization and Byte-Pair Encoding
- Next-Token Prediction and the Bigram Baseline
- Embeddings and a Fixed-Window Neural LM
- Attention as Soft Lookup
- Scaled Causal Self-Attention
- Multi-Head Attention
- Giving Attention a Sense of Order

### Transformer Language Models, Decoding, and KV-Cache

- The Transformer Block
- Assemble and Train a Mini-GPT
- Decoding Strategies
- KV-Cache: Incremental Attention
- Inference Cost Accounting
- Unaided Rebuild: GPT with Cache and Tests

### Fine-Tuning, Scaling, and Quantization

- Transfer Learning and Freezing
- Supervised Fine-Tuning Data and Loss Masking
- LoRA: Low-Rank Adaptation
- Mixed Precision and Gradient Accumulation
- Training Across Multiple Devices
- Scaling Laws and Compute Budgets
- Quantization Arithmetic
- Quantized Inference and Its Trade-offs

### Reproducible Evaluation and Retrieval-Augmented Generation

- The Evaluation Harness
- Metrics and Scorers
- Confidence Intervals by Bootstrap
- Hypothesis Tests and Decision Rules
- Validity Threats and Error Analysis
- Chunking, Lexical Retrieval, and Retrieval Metrics
- Dense Retrieval with Embeddings
- Assembling a Grounded RAG Pipeline
- Evaluating RAG: Retrieval Versus Generation
- Capstone: Unaided System and Evaluation Report
