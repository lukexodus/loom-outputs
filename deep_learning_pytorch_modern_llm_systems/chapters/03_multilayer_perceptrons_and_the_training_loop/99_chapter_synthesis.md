## Chapter 3 Synthesis: Multilayer Perceptrons and the Training Loop

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    DS["Dataset: returns one example"] --> DL["DataLoader: shuffles, batches, collates"]
    DL --> X["Input batch and labels"]
    X --> L1["Affine layer"]
    L1 --> R["ReLU: stops two affine layers collapsing into one"]
    R --> L2["Affine layer: produces logits"]
    L2 --> CE["Cross-entropy, softmax inside: one loss number"]
    CE --> Z["zero_grad: clear old gradients"]
    Z --> BP["backward: reverse order, writes .grad"]
    R -. "unit off: no gradient passes through it" .-> BP
    BP --> ST["step: changes the listed weights"]
    MOD["nn.Module: registers parameters"] --> OPT["Optimizer list: fixed at creation"]
    OPT --> ST
    ST -- "next batch" --> DL
    ST -. "between epochs" .-> VAL["Validation: no_grad, weighted by batch size"]
```

The chapter is one chain: the **model** makes scores, the **loss** judges them, **backpropagation** assigns gradients, and the **optimizer** changes weights. When something breaks, find the broken link.

### Side-by-Side Discrimination Table

| Confusable pair | Use or expect A when | Use or expect B when | Failure if confused |
| --- | --- | --- | --- |
| **A:** stacked linear layers **B:** linear, ReLU, linear | One affine map is enough | The classes need a nonlinear boundary | Extra layers add no expressive power |
| **A:** logits **B:** softmax probabilities | Feeding `nn.CrossEntropyLoss` | Reading or reporting class scores | Softmax gets applied twice |
| **A:** `(P - Y)` top gradient **B:** gradient derived from the loss | Softmax followed by cross-entropy | Any other loss | Correct shapes, wrong values |
| **A:** `dOut.sum(0)` for `db` **B:** `dOut.mean(0)` | `dOut` already includes the loss's `/ N` | Not this case | `db` is divided by `N` twice |
| **A:** `backward()` **B:** `step()` | Computing gradients | Changing weights | Gradients exist but nothing moves |
| **A:** zero before each update **B:** accumulate, then step | The batch fits in memory | The batch must be processed in chunks | Stale gradients leak into updates, or chunks are lost |
| **A:** `Dataset` **B:** `DataLoader` | Defining how to get one example | Ordering and grouping examples | Batching logic ends up in the wrong place |
| **A:** training batch loss **B:** validation loss | Watching updates happen | Checking behavior on held-out data | Batch noise or training fit is mistaken for progress |
| **A:** the network *can* represent it **B:** training *finds* it | Arguing about architecture | Looking at measured results | Success is assumed without evidence |

### Interleaved Practice Set

> [!question] Problem 1: It passes the audit  
> A 3-class classifier takes 4 features.
>
> 
>
```python
class Net(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(4, 8)
        self.fc2 = nn.Linear(8, 3)

    def forward(self, x):
        return torch.softmax(self.fc2(self.fc1(x)), dim=1)

loss_fn = nn.CrossEntropyLoss()
```
>
> The parameter count matches the hand count, and every parameter gets a gradient. What is the count? What is still wrong?

> [!check]- Answer & Why  
> **Count:** `fc1` has $4 \times 8 + 8 = 40$, and `fc2` has $8 \times 3 + 3 = 27$. The total is **67**.
>
> **Bug 1: no activation between the layers.** `fc1` followed by `fc2` collapses into one affine map from 4 inputs to 3 outputs. The class boundaries stay linear.
>
> **Bug 2: softmax is applied twice.** The loss expects logits. Here it receives probabilities between 0 and 1, so no two "logits" can differ by more than 1. Even the best output, $[1, 0, 0]$, gives a loss of $-\ln\frac{e}{e+2} \approx 0.55$. The loss can never approach 0.
>
> **Fix:** `return self.fc2(torch.relu(self.fc1(x)))`
>
> **Why it matters:** the two-question audit checks the wiring. It does not check that the math is what you intended.

> [!question] Problem 2: One batch by hand  
> The final layer produces these logits for $N = 2$ examples and 3 classes. Classes are numbered from 0.
>
| Example | Logits | True class |
| --- | --- | --- |
| 1 | $[\ln 2,\ 0,\ 0]$ | 0 |
| 2 | $[1000,\ 1000,\ 1000+\ln 2]$ | 1 |
>
> Using the mean loss, find (a) the loss, (b) `dZ2`, and (c) `db2`. Then say how `b2` changes after one plain SGD step with learning rate 0.4.

> [!check]- Answer & Why  
> **Probabilities.** Row 1 exponentiates to $[2,1,1]$, so $P = [0.5, 0.25, 0.25]$. For row 2, computing $e^{1000}$ directly overflows and gives `nan`. Subtract the maximum, or equivalently subtract 1000, because only differences matter. That gives $P = [0.25, 0.25, 0.5]$.
>
> **(a) Loss:** $\frac{-\ln 0.5 - \ln 0.25}{2} \approx \frac{0.693 + 1.386}{2} \approx 1.040$
>
> **(b)** `dZ2 = (P - Y) / 2`
>
> - Row 1: $[-0.25,\ 0.125,\ 0.125]$
> - Row 2: $[0.125,\ -0.375,\ 0.25]$
>
> Each row sums to 0, as it should.
>
> **(c)** `db2 = dZ2.sum(0)` $= [-0.125,\ -0.25,\ 0.375]$
>
> **Update:** `b2` changes by $-0.4 \times$ `db2` $= [+0.05,\ +0.10,\ -0.15]$. The bias for class 2 goes down because the model gave that class too much probability across the batch.

> [!question] Problem 3: The frozen model  
> The training set has 1000 examples, **sorted by class**.
>
> 
>
```python
train_loader = DataLoader(train_set, batch_size=64, shuffle=False)
opt = torch.optim.SGD(model.parameters(), lr=0.1)

for epoch in range(5):
    for xb, yb in train_loader:
        loss = loss_fn(model(xb), yb)
        loss.backward()
        opt.zero_grad()
        opt.step()
```
>
> Why do the weights never change? After you fix that, what problem remains? How many updates will 5 epochs make?

> [!check]- Answer & Why  
> **Frozen weights:** `zero_grad()` sits between `backward()` and `step()`. It erases the gradient just before the optimizer needs it. The order should be forward → loss → **zero → backward → step**.
>
> **Remaining problem:** with `shuffle=False` on sorted data, most batches contain only one class. Each update pulls toward that class, and the results lean toward whatever came last. Set `shuffle=True`.
>
> **Updates:** $\lceil 1000/64 \rceil = 16$ per epoch, so **80** in total. The last batch of each epoch has 40 examples.

> [!question] Problem 4: Three claims to check  
> A teammate creates the optimizer, *then* assigns a new layer `model.head = nn.Linear(3, 3)` and uses it in `forward`. They report:
>
> 1. "`head.weight.grad` is not `None`, so `head` is training."
> 2. "My three validation batches have sizes 100, 100 and 50, with mean losses 0.4, 0.5 and 1.0. So validation loss is 0.633."
> 3. "The top probability is 0.99, so the model is right 99% of the time."
>
> Correct each claim.

> [!check]- Answer & Why
>
> 1. **`head` is not training.** It is registered in the module and receives a gradient, but it is missing from the optimizer's list. That list was fixed when the optimizer was created. Also, `opt.zero_grad()` does not clear `head`, so its gradient keeps accumulating. Define all layers first, then create the optimizer.
> 2. **Weight by batch size:** $\frac{100(0.4) + 100(0.5) + 50(1.0)}{250} = \frac{140}{250} = 0.56$. A plain average gives the 50-example batch too much influence.
> 3. **A probability output is not a measured accuracy.** Measure reliability on held-out data.

### Novel Transfer Challenge

> [!question] The bakery forecast  
> A bakery wants to predict tomorrow's **number of loaves sold** from 5 features. The model is `Linear(5, 16)` → `ReLU` → `Linear(16, 1)`. The loss is mean squared error:
>
> $$
> L = \frac{1}{N}\sum_i (\hat{y}_i - y_i)^2
> $$
>
> 1. A teammate wants to reuse the classifier recipe: softmax and cross-entropy on the single output, with class index 0. What would happen?
> 2. For predictions $[3, 7]$ and targets $[5, 6]$ (in tens of loaves), find the loss, the top gradient, and `db` for the output layer.
> 3. A batch of 8 does not fit in memory, so the teammate splits it into chunks of 6 and 2. Predictions and targets both have shape `(N, 1)`. What is wrong here?
>
> 
>
```python
loss_fn = nn.MSELoss()
opt.zero_grad()
for xc, yc in [(x[:6], y[:6]), (x[6:], y[6:])]:
    loss = loss_fn(model(xc), yc) / 2
    loss.backward()
opt.step()
```
>
> 4. One hidden unit outputs 0 for every training example. Will plain SGD revive it?

> [!check]- Answer & Why  
> **1. Nothing would be learned.** Softmax over one number is always $\frac{e^z}{e^z} = 1$. The loss is always $-\ln 1 = 0$ and the gradient is 0. Softmax is for choosing exactly one class among several listed. Predicting a quantity needs a different loss.
>
> **2.** The errors $\hat{y} - y$ are $[-2, 1]$.
>
> - Loss: $(4 + 1)/2 = 2.5$
> - Top gradient, derived from *this* loss: $\frac{2(\hat{y} - y)}{N} = [-2,\ 1]$, as a `(2, 1)` column
> - `db = dOut.sum(0)` $= -1$
>
> The familiar `(P - Y)` does not apply. There is no `P`, and the factor of 2 comes from the square.
>
> **3. The chunks are weighted wrongly.** Dividing by the number of chunks treats both chunks as equal. Each example in the chunk of 6 gets weight $\frac{1}{12}$, while each in the chunk of 2 gets $\frac{1}{4}$, three times as much. Weight by chunk size instead:
>
> 
>
```python
loss = loss_fn(model(xc), yc) * len(xc) / len(x)
```
>
> Zeroing once before the loop and stepping once after it are both correct.
>
> **4. No, not on these examples.** The ReLU mask blocks the gradient to the unit's incoming weights and bias. Its output is 0, so its outgoing weight also gets zero gradient. With one hidden layer and fixed inputs, nothing that controls this unit changes. The network might still be *able* to represent a good forecast, but that does not mean training will reach it.
>
> **The transferable idea:** the loop stays the same when the task changes. The output, the loss and the top gradient must be chosen again.
