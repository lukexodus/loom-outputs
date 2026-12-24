## Chapter 5 Synthesis: Convolutional Networks and Residual Design

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Grid data: nearby values are related"] --> B["Local connectivity"]
    A --> C["Weight sharing"]
    B --> D["Fewer connections and weights"]
    C --> D
    C --> E["Translation equivariance, within limits"]
    C --> F["Gradients from all positions ADD"]
    F --> G["Implementation: unfold forward, fold for input gradient"]
    G --> H["Check outputs AND gradients against a reference"]

    I["Kernel, stride, padding"] --> J["Output height and width"]
    I --> K["Receptive field and jump"]
    I -->|"stride above 1 or missing borders"| L["Exact equivariance can fail"]
    L -.-> E

    K --> M["More depth: wider theoretical view"]
    M --> N["Deep stacks can be hard to optimize"]
    N --> O["Normalization"]
    N --> P["Residual connection: y = x + f(x)"]
    O --> Q["BatchNorm: train and eval differ"]
    O --> R["LayerNorm: each example on its own"]
    P --> S["Direct gradient path"]
    P -->|"shapes must match"| T["Identity or projection shortcut"]
    J --> T
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or mean the first when | Use or mean the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Equivariance** vs **invariance** | The output should move with the input (locating an edge) | The output should stay the same (is there a cat?) | Expecting a CNN to ignore shifts automatically |
| **CNN** vs **MLP** | Neighbouring positions have meaning | Column order is arbitrary | Imposing neighbourhoods that do not exist, or wasting weights relearning a pattern at each position |
| **Stride** vs **pooling** for downsampling | You want learned filtering while shrinking (strided convolution) | You want a fixed, parameter-free rule | Counting parameters for pooling, or forgetting that both enlarge the jump |
| **BatchNorm** vs **LayerNorm** | Batches are large enough to give stable statistics | Each output must not depend on batchmates | Noisy tiny-batch training, or using the wrong axes |
| **Identity** vs **projection** shortcut | Input and branch output shapes match | Channels or spatial size change | A shape error, or an unnecessary layer that rescales the direct gradient |
| **Parameter count** vs **compute** | You ask how many values are learned | You ask how much work a forward pass takes | Calling two models equally costly when they are not |
| **Theoretical** vs **effective** receptive field | You ask which pixels *can* matter | You ask which pixels *actually* matter much | Assuming every pixel in the field has equal influence |

### Interleaved Practice Set

> [!question] Problem 1: Trace the block  
> An input of shape `(8, 3, 32, 32)` passes through:  
> `Conv2d(3, 16, k=3, stride=2, padding=1, bias=False)` → `BatchNorm2d(16)` → `ReLU` → `MaxPool2d(2, 2)`
>
> Find (a) the final shape, (b) the number of learnable parameters, (c) the final receptive field, and (d) why `bias=False` is reasonable here.

> [!check]- Answer & Why  
> **(a)** Convolution: $\lfloor(32+2-3)/2\rfloor+1=16$, giving `(8, 16, 16, 16)`. Pooling: $\lfloor(16-2)/2\rfloor+1=8$, giving `(8, 16, 8, 8)`.
>
> **(b)** Convolution: $16\cdot3\cdot9=432$. BatchNorm: $16\ \gamma + 16\ \beta = 32$. Total: **464**. ReLU and pooling have none. BatchNorm's running statistics are stored but not learned.
>
> **(c)** Start at $r=1, j=1$. After the convolution, $r=3, j=2$. After pooling, $r=3+(2-1)\cdot2=5$, $j=4$.
>
> **(d)** BatchNorm subtracts each channel's mean right away, which cancels a constant per-channel bias. Its own $\beta$ supplies the shift.

> [!question] Problem 2: The test that passed  
> A hand-written 1D convolution uses `x = [1, 2, 3, 4]`, kernel `[w0, w1]`, stride 1, no bias, and loss = sum of outputs. The forward output matches the reference, but the code returns a kernel gradient of `[3, 4]`.
>
> (a) What is the correct gradient? (b) What is the bug? (c) Why would a test with `x = [1, 2]` miss it?

> [!check]- Answer & Why  
> **(a)** The three windows are `[1,2]`, `[2,3]` and `[3,4]`. Because the kernel is shared, their contributions add:
>
> $$
> \frac{\partial L}{\partial w}=[1+2+3,\ 2+3+4]=[6,\ 9]
> $$
>
> **(b)** The code uses `=` where it needs `+=`, so only the last window survives.
>
> **(c)** With one window there is nothing to accumulate, so `=` and `+=` agree when the gradient starts at zero. Test with several positions and channels, and compare gradients as well as outputs.

> [!question] Problem 3: The shortcut that will not add  
> A residual block's main branch maps `(N, 64, 32, 32)` to `(N, 128, 16, 16)`.
>
> (a) Why does `x + f(x)` fail? (b) Give a shortcut using a 1×1 convolution (no bias) plus BatchNorm, and count its parameters. (c) What changes about the gradient?

> [!check]- Answer & Why  
> **(a)** Addition here needs matching shapes, and both the channel count and the spatial size differ.
>
> **(b)** Use `Conv2d(64, 128, 1, stride=2, bias=False)` then `BatchNorm2d(128)`. The size is $\lfloor(32-1)/2\rfloor+1=16$. Parameters are $128\cdot64=8192$ for the convolution and $256$ for BatchNorm, so **8448**.
>
> **(c)** The shortcut is still a separate route around the main branch, but it is no longer an identity. The upstream gradient is now multiplied by the derivatives of the projection and BatchNorm.

> [!question] Problem 4: Audit the claim  
> A report says: "Our CNN (95%) beats our MLP (93%). They have equal parameter counts. We chose each learning rate by test accuracy and ran each model once." In deployment, the CNN's prediction for one image also changes depending on which other images share its batch.
>
> List the problems and their fixes.

> [!check]- Answer & Why
>
> - **Test-set tuning:** the test score is no longer an unbiased check. Choose learning rates on a validation set.
> - **One run each:** a 2-point gap may come from the seed. Run several seeds and report the spread.
> - **"Equal budget":** also report compute. Shared weights are reused at many positions, so a small parameter count can still mean much work.
> - **Batch-dependent predictions:** BatchNorm was probably left in training mode. Call `model.eval()`. Note that `torch.no_grad()` alone does not switch the mode.
> - **Scope:** even a sound result holds for this data and budget, not for "CNNs versus MLPs" in general.

### Novel Transfer Challenge

> [!question] The factory microphone  
> You must detect a machine "rattle" from spectrograms shaped `(N, 1, 64, 400)`, meaning 64 frequency bins by 400 time frames.
>
> - The rattle can start at any time and lasts about 41 frames.
> - The same shape at a low frequency and at a high frequency means different things.
> - Memory limits you to a batch size of 2.
> - A plain 24-layer CNN has higher **training** loss than an 8-layer one.
>
> Propose a design. Address weight sharing, pooling, receptive field, normalization and depth.

> [!check]- Answer & Why  
> **Weight sharing:** sharing along time fits well. Sharing along frequency is questionable, because convolution gives a pattern the same score at low and high pitch. One remedy is to add a second input channel encoding each bin's frequency. Later layers can then use position.
>
> **Pooling:** pool over time at the end, since you only ask whether a rattle occurred. This gives approximate time-shift invariance. Do not average frequency away at the same stage. For example, turn `(N, C, F, T)` into `(N, C, F)` and classify from that.
>
> **Receptive field:** with 3×3 convolutions at stride 1, $r=1+2L$ along each axis. Covering 41 frames needs $L=20$. Stride or pooling can get there with fewer layers. Since the theoretical field is only an outer limit, some margin is sensible.
>
> **Normalization:** BatchNorm statistics from 2 clips may be unreliable, even though it also averages over frequency and time. LayerNorm over `(C, F, T)` avoids dependence on batchmates and works here because the shape is fixed. It is a candidate to validate, not a guaranteed improvement.
>
> **Depth:** higher *training* loss in the deeper net points to an optimization problem, not overfitting. Add residual connections, with projections wherever shapes change.
>
> **Evaluation:** compare the designs on validation data over several seeds. Keep clips from the same recording in the same split to avoid leakage.
