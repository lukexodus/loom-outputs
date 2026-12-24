## Chapter 4 Synthesis: Training Dynamics and Reproducibility

This chapter follows one training run: **start it well, update it well, watch it, judge it, and be able to repeat it.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CFG["Config record and seed"] --> INIT["Initialization: random weights at a suitable scale"]
    INIT --> SIG["Forward signal and backward gradient size"]
    SIG --> GRAD["Raw gradients"]
    GRAD --> CLIP["Clipping: limits global gradient norm"]
    CLIP --> OPT["Optimizer: momentum, Adam or AdamW"]
    SCHED["Schedule: sets the learning rate"] --> OPT
    DECAY["Weight decay"] --> OPT
    OPT --> W["Updated weights"]
    W -->|"next step"| SIG
    DROP["Dropout in training mode"] --> SIG

    DEBUG["One-batch overfit test"] -->|"checks that the pipeline can learn"| W
    W --> TRAIN["Training loss measured in eval mode"]
    W --> VAL["Validation loss measured in eval mode"]
    TRAIN --> GAP["Generalization gap"]
    VAL --> GAP
    VAL --> STOP["Early stopping: save best, restore best"]

    OPT --> CKPT["Full checkpoint: weights, optimizer, schedule, RNG, data position, stopping counters"]
    STOP --> CKPT
    CKPT -->|"resume"| W
    VAL --> SEEDS["Compare methods across several seeds"]
    CFG --> SEEDS
```

Read it as three loops:

- The **step loop** runs from signal to gradients to update and back.
- The **epoch loop** uses validation loss to decide when to stop.
- The **experiment loop** uses saved records and several seeds to decide what you can claim.

### Side-by-Side Discrimination Table

| Confusable pair | Use or suspect A when | Use or suspect B when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **A:** bad weight scale **B:** identical weights | Signal shrinks or grows with depth | Units in a layer stay copies of each other | Rescaling identical values does not break symmetry |
| **A:** Xavier **B:** He | A roughly linear region, such as tanh near zero | ReLU layers | Xavier in a deep, equal-width ReLU stack shrinks the signal |
| **A:** momentum **B:** Adam | Gradients flip direction and you want smoothing | Weights have very different gradient sizes and you want per-weight scaling | Expecting either one to choose $\eta$ for you |
| **A:** L2 penalty in Adam **B:** AdamW | You deliberately want the penalty inside the adaptive gradient | You want weight shrinkage kept separate from adaptive scaling | The same $\lambda$ gives different behavior |
| **A:** clipping **B:** lower learning rate | Occasional gradient spikes | Steps are too large throughout training | Clipping hides a symptom while the cause remains |
| **A:** one-batch test **B:** validation | You ask, "Can this pipeline learn at all?" | You ask, "Does it work on unseen data?" | Memorization gets reported as success |
| **A:** `model.eval()` **B:** `torch.no_grad()` | You need evaluation behavior from layers such as dropout | You do not need gradients recorded | Dropout stays on, or an unneeded graph is built |
| **A:** seed **B:** saved RNG state | Starting a run | Resuming a run partway through | Reseeding replays random draws from the beginning |
| **A:** config record **B:** full checkpoint | You need to know how a result was made | You need to continue a run | Settings alone cannot recover learned weights or optimizer memory |

### Interleaved Practice Set

Commit to an answer before opening each check.

> [!question] 1. The slow starter  
> A network has 12 ReLU layers, each 512 units wide, with zero biases and weights drawn with variance $\sigma^2 = 1/512$. It learns very slowly. A teammate says, "Switch to Adam and train longer." What would you check first, and why?

> [!check]- Answer & Why  
> Check the signal scale. The forward factor per layer is
>
> $$
> \sqrt{\frac{512 \cdot (1/512)}{2}} = \sqrt{0.5} \approx 0.707
> $$
>
> Over 12 layers this is $0.707^{12} = 1/64 \approx 0.016$. The backward factor is also 0.707 here, because $n_{out} = 512$.
>
> Use He initialization, $\sigma^2 = 2/512$, which gives a factor of about 1. Then confirm that weights change and that the model can overfit one batch.
>
> Adam rescales update sizes, but it does not repair the shrunken forward signal. Changing the optimizer and the run length first would also make the cause harder to identify.

> [!question] 2. Clipped, then moved  
> Two weights have gradient $g = (3, 4)$. The global-norm clip limit is 1. SGD uses momentum $\mu = 0.9$, previous buffer $b = (1, 0)$ and $\eta = 0.1$. What is the update? Does it point in the same direction as $g$?

> [!check]- Answer & Why
>
> 1. The norm of $g$ is 5, so clipping multiplies it by $1/5$, giving $(0.6, 0.8)$.
> 2. The new buffer is $0.9(1, 0) + (0.6, 0.8) = (1.5, 0.8)$.
> 3. The update is $-\eta b = (-0.15, -0.08)$.
>
> The update is **not** parallel to $-g$. Clipping keeps the current gradient's direction, but momentum then adds history.
>
> The update length is 0.17, which is larger than $\eta \times 1 = 0.1$. A gradient clip limit is therefore not a limit on the step length.

> [!question] 3. "The resume works"  
> A run uses AdamW, warmup, and dropout. It crashes at step 500. The restart loads only the model weights and calls `torch.manual_seed(42)` again. The loss on a fixed batch in eval mode matches the value before the crash, so your teammate says the resume is verified. Is it?

> [!check]- Answer & Why  
> No. That test shows that the weights needed for the forward pass were restored. It says little about what happens at the next update.
>
> - **Optimizer:** $m$, $v$ and the step count are lost. On the first new Adam step, bias correction makes each nonzero gradient produce an adaptive step of roughly size $\eta$, even if the gradient is tiny.
> - **Schedule:** warmup starts again.
> - **Randomness:** reseeding replays draws from the start of the run instead of continuing from step 500.
> - **Data position and other counters:** these may also restart.
>
> Restore the full state, then compare **several later training losses** and learning rates with an uninterrupted run.

> [!question] 4. The smaller gap  
> Both losses below were measured in eval mode, with one seed per run.
>
| Run | Train loss | Validation loss |
| --- | --- | --- |
| A: no dropout | 0.10 | 0.42 |
| B: dropout 0.3 | 0.25 | 0.40 |
>
> Your teammate says, "B's gap is much smaller, so dropout wins." What can you conclude?

> [!check]- Answer & Why  
> The gaps are 0.32 for A and 0.15 for B. B also has validation loss that is lower by 0.02 **in this one run**.
>
> The smaller gap comes mostly from B's higher training loss, so the gap alone does not pick a winner. One seed also cannot show whether the 0.02 difference is larger than ordinary run-to-run variation.
>
> Run both settings on several seeds, keep everything except dropout the same, record each config, and compare the spread of validation losses.

### Novel Transfer Challenge

> [!question] The computer that sleeps every night  
> You are training a bird-song classifier on a borrowed computer that shuts down after every **2 epochs**. The plan is:
>
> - 30 epochs
> - AdamW
> - 2 epochs of warmup, then decay
> - early stopping with patience 3
>
> The script saves only model weights. On restart it rebuilds everything else, including the best validation loss (set to infinity) and the bad-epoch count (set to 0).
>
| Session | Validation losses for its 2 epochs |
| --- | --- |
| 1 | 0.90, 0.70 |
| 2 | 0.78, 0.72 |
| 3 | 0.80, 0.74 |
>
> 1. Does the learning rate ever decay?
> 2. Can early stopping ever fire?
> 3. What loss belongs to the model in `best.pt` after session 3?
> 4. How would you fix the script and test the fix?

> [!check]- Answer & Why
>
> 1. **No.** Every session replays the 2-epoch warmup and shuts down before decay begins.
> 2. **No.** Each session's first epoch beats infinity, so at most 1 bad epoch can follow before shutdown. The count never reaches 3.
> 3. **0.74.** Session 3 treats 0.80 as a new best and overwrites the file, then overwrites it again with 0.74. The 0.70 model is lost if no other copy exists.
> 4. **Save the full state:** model, AdamW state, scheduler state, completed epoch, RNG states, data-order position if needed, best loss and bad-epoch count. Keep the latest checkpoint separate from `best.pt`: one is for continuing, the other for keeping the best result.
>
> **Test:** run 6 epochs without interruption, then run the same 6 epochs as three resumed sessions. Turn early stopping off for this test so both runs reach epoch 6. Compare later training losses, learning rates, validation losses and stopping counters. Small differences may come from nondeterministic operations, so identify those before blaming the checkpoint.
>
> If an uninterrupted run produced the losses in the table, early stopping would fire after epoch 5 and restore the 0.70 model from epoch 2.
