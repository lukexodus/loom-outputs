---
deck: Learning::deep_learning_pytorch_modern_llm_systems
tags: [weave, ch00]
status: draft
---

Q: [ch00 / Python Functions] A summing function has `return total` indented inside its loop. What does it return for `[4, 1, 6]`?
A: `4`
Extra: `return` ends the call immediately, so only the first pass runs.

---

Q: [ch00 / Python Functions] `double(x)` only does `print(2 * x)`. After `y = double(3)`, what is `y`, and why?
A: `None`, because the function never returns a value.
Extra: `print` shows a value to a person, while `return` hands it to the calling code.

---

Q: [ch00 / Python Functions] A summing loop's result always equals the last list item. What bug in the loop body explains this?
A: The accumulator is being reset or overwritten on each pass.
Extra: After each pass it should describe every item visited so far.

---

Q: [ch00 / Testing Functions] A maximum function starts with `best = 0` and passes its assert on `[3, 7, 2]`. What kind of input exposes the bug?
A: A list of only negative numbers, such as `[-3, -1]`, which wrongly returns `0`.
Extra: A passing assert covers only the case it tests.

---

Q: [ch00 / Classes and State] After `a = [1]`, `b = a`, `b.append(2)`, what is `a`?
A: `[1, 2]`
Extra: `b = a` adds a second name for the same list and copies nothing.

---

Q: [ch00 / Classes and State] A `__call__` method does `count = 0`, `count += 1`, `return count`. Why does every call return `1`?
A: `count` is a local name that is recreated on each call.
Extra: State that must survive between calls belongs on the object, as `self.count`.

---

Q: [ch00 / Classes and State] `c1` and `c2` are separate counter instances starting at 0. After `c1()`, `c1()`, `c2()`, what are their counts?
A: `c1` holds 2 and `c2` holds 1.
Extra: Each instance keeps its own attributes.

---

Q: [ch00 / Algebra] For which inputs does $(a+b)^2 = a^2+b^2$ hold?
A: Only when $a = 0$ or $b = 0$.
Extra: The two sides differ by $2ab$.

---

Q: [ch00 / Algebra] $x^2$ and $2x$ agree at $x=0$ and $x=2$. What does this establish about whether they are the same function?
A: Nothing conclusive; $x=1$ gives 1 and 2, so they differ.
Extra: One mismatch disproves equality, but a few matches cannot prove it.

---

Q: [ch00 / Function Composition] With $f(x)=x+1$ and $g(x)=2x$, what are $f(g(3))$ and $g(f(3))$?
A: 7 and 8.
Extra: The inner function runs first, so swapping the order usually changes the rule.

---

Q: [ch00 / Logs × Floating Point] Why compute $\ln$ of a product of 1000 probabilities, each 0.1, as a sum of logs?
A: The direct product underflows to 0, while the log sum is a manageable value of about $-2302.6$.
Extra: Take the log of each factor first, because $\ln(0)$ of an already underflowed product is too late.

---

Q: [ch00 / Logarithms] Log-sum A minus log-sum B equals $\ln 3$. How do the two underlying products compare?
A: Product A is 3 times product B.
Extra: A difference of logs is the log of a ratio.

---

Q: [ch00 / Logarithms] $(-2)(-3)$ is positive. Why can't $\ln((-2)(-3))$ be split into two real logs?
A: Each factor must be positive, and both are negative.
Extra: A positive product does not guarantee positive factors.

---

Q: [ch00 / Logarithms] Events have log-probabilities $-2$ and $-5$. Which is more probable, and by what factor?
A: The one at $-2$, by $e^3 \approx 20$.
Extra: A more negative log means a smaller input.

---

Q: [ch00 / Summation] What is $\sum_{i=3}^{7} 2$?
A: 10
Extra: A term that ignores the index is still added once for each of the 5 index values.

---

Q: [ch00 / Summation] Rewrite $\sum_{i=1}^{n}\sum_{j=1}^{i} a_{ij}$ with $j$ as the outer index.
A: $\sum_{j=1}^{n}\sum_{i=j}^{n} a_{ij}$
Extra: The inner limit depends on the outer index, so the limits cannot simply trade places.

---

Q: [ch00 / Means] A group of 2 has mean 10 and a group of 8 has mean 5. What is the combined mean?
A: 6
Extra: Weight by group size; averaging the two means (7.5) over-weights the small group.

---

Q: [ch00 / Bits and Bytes] How many bytes does a $1000 \times 1000$ `float32` array's data occupy?
A: 4,000,000 bytes.
Extra: Memory is element count times bytes per element, and `float32` uses 4.

---

Q: [ch00 / Floating Point] Why does `float32` store $2^{24}+1$ as $2^{24}$?
A: The spacing between neighboring values there is 2, so the integer falls in a gap and is rounded.
Extra: With 23 stored mantissa bits, spacing near $2^{24}$ is $2^{24-23}$.

---

Q: [ch00 / Floating Point] In a floating-point format, what do more exponent bits buy compared with more mantissa bits?
A: Exponent bits buy range; mantissa bits buy precision.
Extra: A format can reach very large values and still space them coarsely.

---

Q: [ch00 / Floating Point] A tensor operation overflows without raising an error. How do you detect it?
A: Check the result with `torch.isfinite`.
Extra: A silent `inf` can later turn into `nan` through `inf - inf` or `inf / inf`.

---

Q: [ch00 / Matrix Multiplication] $X$ is (32 examples × 10 features) and $W$ is (4 outputs × 10 features). Which product gives one row of outputs per example?
A: $XW^{\top}$, with shape $32 \times 4$.
Extra: The summed axis must be "features" on both sides.

---

Q: [ch00 / Matrix Multiplication] For $A=\begin{bmatrix}1&2\quad 3&4\end{bmatrix}$ and $B=\begin{bmatrix}5&6\quad 7&8\end{bmatrix}$, what is $(AB)_{11}$?
A: $1\cdot5 + 2\cdot7 = 19$
Extra: Matrix product pairs a row with a column; elementwise multiplication would give 5.

---

Q: [ch00 / Matrix Multiplication] Two matrices have compatible shapes and the code runs. Why can the result still be meaningless?
A: The shared axis may represent different things, or the same things in a different order.
Extra: Shape checks compare sizes, not meaning.

---

Q: [ch00 / Derivatives] For $f(w)=w+10$ at $w=2$, why is the derivative 1 although output ÷ input is 6?
A: The derivative measures change in output per change in input, and the shift by 10 does not change that.
Extra: It is a local sensitivity, not a ratio of current values.

---

Q: [ch00 / Derivatives] A two-sided finite difference of $|w|$ at 0 returns 0. Why is that not the derivative?
A: There is no derivative there: the slope is $-1$ from the left and $+1$ from the right.
Extra: The symmetric estimate cancels the disagreement and hides the kink.

---

Q: [ch00 / Derivatives × Floating Point] In `float64`, why does $(f(1+h)-f(1))/h$ give 0 for $f(w)=w^2$ and $h=10^{-20}$?
A: $1+h$ rounds to exactly 1, so the numerator is 0.
Extra: Shrinking $h$ reduces formula error only until rounding dominates.

---

Q: [ch00 / Derivatives] Using the tangent of $w^2$ at $w=3$, why is the prediction good for $w=3.1$ but poor for $w=13$?
A: The slope is only a local description, and it changes a lot over a large jump.
Extra: Predictions are 9.6 versus a true 9.61, and 69 versus a true 169.

---

Q: [ch00 / Chain Rule] What is the derivative of $(3x+1)^2$ at $x=1$?
A: $2(4)\cdot 3 = 24$
Extra: Stopping at 8 forgets the inner function's slope.

---

Q: [ch00 / Chain Rule] What is the slope of softplus, $\ln(1+e^w)$, at $w=0$?
A: $\frac{1}{2}$
Extra: The chain gives $e^w/(1+e^w)$, the outer slope times the inner slope.

---

Q: [ch00 / Derivative Rules] When do slopes add, and when do they multiply?
A: They add for terms in a sum and multiply for functions feeding one another in a chain.
Extra: In a chain, each slope is evaluated at the value that link receives.

---

Q: [ch00 / Gradient Step] For $f(x,y)=x^2+3y$ at $(2,1)$ with $\eta=0.1$, what is the next point?
A: $(1.6,\ 0.7)$
Extra: Subtract $\eta$ times the gradient $(4, 3)$, evaluated at the old point.

---

Q: [ch00 / Gradient Step] Why does a small step along $-\nabla f$ lower $f$ when the gradient is nonzero?
A: The predicted change is $-\eta\,\lVert\nabla f\rVert^2$, which is negative.
Extra: This is a local estimate, so it holds only for a small enough step.

---

Q: [ch00 / Learning Rate] For $f(w)=w^2$ at $w=1$, what happens after one gradient step with $\eta=1.5$?
A: $w$ jumps to $-2$ and the loss rises from 1 to 4.
Extra: The right direction with too large a step can still go uphill.

---

Q: [ch00 / Gradients] Why doesn't a zero gradient at the origin of $x^2-y^2$ mean you found a minimum?
A: It is a saddle: the function rises along $x$ and falls along $y$.
Extra: Flatness alone does not tell you the surrounding shape.

---

Q: [ch00 / Conditioning] $P(A,B)=0.1$, $P(A)=0.5$, $P(B)=0.2$. What are $P(A\mid B)$ and $P(B\mid A)$?
A: 0.5 and 0.2.
Extra: Both share the joint in the numerator but condition on different denominators.

---

Q: [ch00 / Independence] $P(A)=0.5$, $P(B)=0.4$, $P(A,B)=0.3$. Are $A$ and $B$ independent?
A: No, because independence would require a joint of 0.2.
Extra: Equivalently, $P(A\mid B)=0.75$ differs from $P(A)=0.5$.

---

Q: [ch00 / Expectation] A fair die has expected value 3.5. Why is that not a contradiction, since no face shows 3.5?
A: Expectation is a probability-weighted average, not a predicted or most likely outcome.
Extra: The average need not be one of the possible values.

---

Q: [ch00 / Probability × Logs] Does switching to log space rescue a phrase probability containing one never-counted word step?
A: No; that factor is truly 0, so its log is undefined (software reports $-\infty$).
Extra: Logs prevent underflow from tiny positive factors, not true zeros.

---

Q: [ch00 / Standard Error] With $\sigma=10$ and 100 independent draws, how many draws halve the standard error of the mean?
A: 400
Extra: SE is $\sigma/\sqrt{n}$, so halving it needs four times the data.

---

Q: [ch00 / Sample Variance] Why divide by $n-1$ when the mean is estimated from the same sample?
A: The sample mean sits closer to the data than the true mean typically does, making squared deviations too small on average.
Extra: Dividing by $n-1$ corrects the bias in the variance, assuming independent draws from one distribution.

---

Q: [ch00 / Bias] A survey's sampling method favors one group. What does collecting far more data the same way achieve?
A: A more stable estimate of the wrong value.
Extra: More data reduces variance but does not remove sampling bias.

---

Q: [ch00 / Generalization] Training loss is very low but validation loss is much higher. What is the diagnosis?
A: Overfitting.
Extra: The model fitted details of the training examples that do not carry over.

---

Q: [ch00 / Generalization] Training and validation loss are both high and close together. What is the diagnosis?
A: Underfitting.
Extra: A small train/validation gap is no success if the model cannot fit even the training data.

---

Q: [ch00 / Test Set] Why is the best test score among three candidate models an optimistic estimate for the chosen one?
A: Selecting the winner also selects favorable luck in that test sample.
Extra: Choose on validation data and keep the test set for the final estimate.

---

Q: [ch00 / Generalization Boundary] A model scores well on held-out daytime photos. What can you claim about night photos?
A: Nothing reliable without evaluating on night photos.
Extra: A held-out score speaks only for data like the held-out set.

---

Q: [ch00 / Estimators × Training] Why does a gradient averaged over 400 random examples fluctuate less than one averaged over 100?
A: Averaging four times as many independent draws halves the standard error.
Extra: A larger batch reduces noise around the full-data gradient but does not fix a biased dataset.
