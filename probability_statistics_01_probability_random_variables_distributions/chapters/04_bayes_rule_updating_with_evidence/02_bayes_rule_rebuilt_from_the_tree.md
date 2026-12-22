## Bayes' Rule, Rebuilt From the Tree

### Advance Organizer

**Goal.** A build fails its checks. You want to know which of three computers produced it. By the end, you can answer with a four-column table and derive the formula behind it yourself.

**Words used in this story**

- A **build server** is a computer that turns source code into a finished file.
- That finished file is an **artifact**. A **failed** artifact is one that does not pass its checks.
- A **hypothesis** is a candidate explanation, such as "Server A built this one."
- The **evidence** is what you observed, such as "this artifact failed."

**What you already have**

- **Multiply along the branches (ch03.it03):** the probability of a whole tree path is the first branch times the conditional probability on the next branch.
- **Total probability (ch03.it04):** an overall rate is each group's rate weighted by that group's share, then added up.
- **The rare-condition test (ch04.it01):** the posterior is the share of true cases among all the positive results.

**When to use this procedure.** You have a list of possible explanations. You know how common each one was before the observation, and how often each one produces what you observed. You want the probability of each explanation *after* seeing it.

---

> [!question] Entry Prediction  
> One day's builds are split like this:
>
| Server | Share of all builds | Share of *its own* builds that fail |
| --- | --- | --- |
| A | 60% | 3% |
| B | 30% | 5% |
| C | 10% | 12% |
>
> You pick up one failed artifact. Each failed artifact from that day is equally likely to be the one in your hand.
>
> Which server most likely built it, and with roughly what probability? Write both down before reading on.

> [!check]- Answer & Why  
> **Server A, with probability 40%.**
>
> The tempting answer is C, because C fails most often: 12% of its builds. But C builds very little. A fails rarely, yet it builds so much that it contributes more failed artifacts than either of the others.
>
> A failure rate tells you how often *a server's builds* fail. The question asks how often *failed builds* come from that server. Those have different reference wholes.

---

### Conceptual Why + Worked Example

#### Step 1: Count it out

Imagine exactly 1,000 builds that match the shares and rates. These are natural frequencies, meaning expected counts and not a promise about any particular day.

```mermaid
flowchart LR
    R["1,000 builds"] -->|"0.60"| A["Server A: 600"]
    R -->|"0.30"| B["Server B: 300"]
    R -->|"0.10"| C["Server C: 100"]
    A -->|"0.03"| AF["A and fail: 18"]
    A -->|"0.97"| AP["A and pass: 582"]
    B -->|"0.05"| BF["B and fail: 15"]
    B -->|"0.95"| BP["B and pass: 285"]
    C -->|"0.12"| CF["C and fail: 12"]
    C -->|"0.88"| CP["C and pass: 88"]
    AF --> F["All failed: 45"]
    BF --> F
    CF --> F
```

You are holding a failed artifact, so the 955 passing builds are no longer possible. Your sample space shrinks to the 45 failures.

| Server | Failed artifacts | Share of the 45 |
| --- | --- | --- |
| A | 18 | 18/45 = 0.400 |
| B | 15 | 15/45 = 0.333 |
| C | 12 | 12/45 = 0.267 |
| **Total** | **45** | **1.000** |

That is the whole method. Everything below is a tidier way to write it.

#### Step 2: Check it by simulation

This script creates 100,000 pretend builds and looks only at the failures. A *dictionary*, written with `{ }`, is a small lookup table from a name to a value.

```python
import random

random.seed(7)
fail_rate = {"A": 0.03, "B": 0.05, "C": 0.12}
failed_by = {"A": 0, "B": 0, "C": 0}

for trial in range(100_000):
    draw = random.random()      # first draw: which server?
    if draw < 0.60:
        server = "A"
    elif draw < 0.90:
        server = "B"
    else:
        server = "C"

    if random.random() < fail_rate[server]:   # second draw: fail?
        failed_by[server] += 1

total_failed = sum(failed_by.values())
for server, count in failed_by.items():
    print(server, count / total_failed)
```

The printed shares should land close to 0.40, 0.33 and 0.27. They will not match exactly, because this is a finite run of random trials.

Notice the last line: it divides by **all** failures, from all three servers.

#### Step 3: Name the columns

One new name is needed. The **likelihood** of a hypothesis is the probability of the evidence *if that hypothesis is true*. Here it is $P(F \mid A)$, where $F$ means "the artifact failed."

Be careful: in everyday speech "likelihood of A" sounds like "how probable A is." Here it does **not** mean that. It asks how readily A would produce a failure.

| Hypothesis | Prior $P(H)$ | Likelihood $P(F \mid H)$ | Product $P(H)\times P(F \mid H)$ | Posterior $P(H \mid F)$ |
| --- | --- | --- | --- | --- |
| A | 0.60 | 0.03 | 0.018 | 0.018 / 0.045 = **0.400** |
| B | 0.30 | 0.05 | 0.015 | 0.015 / 0.045 = **0.333** |
| C | 0.10 | 0.12 | 0.012 | 0.012 / 0.045 = **0.267** |
| **Total** | 1.00 | *(do not add)* | **0.045** | 1.000 |

**Why each move works**

1. **Prior:** how common each explanation was before you saw the failure. The priors total 1 because every build has exactly one of these three servers.
2. **Likelihood:** how often that explanation produces the evidence. This column need not total 1, since each entry has a different reference whole.
3. **Product:** multiply along the branches. It gives the share of *all builds* that are both from that server and failed. It matches 18, 15 and 12 out of 1,000.
4. **Add the products:** total probability. It gives $P(F) = 0.045$, the 45 out of 1,000.
5. **Divide each product by that sum:** this changes the reference whole from all builds to failed builds.

Step 5 is called **normalizing**: rescaling the products so they total 1. The proportions between them stay at 18 : 15 : 12.

#### Step 4: Derive the rule from the tree

The event "A **and** failed" can be reached in two orders.

```mermaid
flowchart LR
    S["All builds"] -->|"P(A)"| A["Built by A"]
    A -->|"P(F given A)"| J["A and F"]
    S -->|"P(F)"| F["Failed"]
    F -->|"P(A given F)"| J
```

Both paths describe the same builds (the 18), so they have the same probability:

$$
P(F)\times P(A \mid F) \;=\; P(A \text{ and } F) \;=\; P(A)\times P(F \mid A)
$$

You want $P(A \mid F)$. Divide both outer sides by $P(F)$, which must be greater than 0:

$$
P(A \mid F) = \frac{P(A)\times P(F \mid A)}{P(F)}
$$

This is **Bayes' rule**. Now expand the bottom using total probability:

$$
P(A \mid F) = \frac{P(A)\,P(F \mid A)}{P(A)\,P(F \mid A) + P(B)\,P(F \mid B) + P(C)\,P(F \mid C)}
$$

For any evidence $E$ and a list of hypotheses $H_1, H_2, \dots$:

$$
P(H_i \mid E) = \frac{P(H_i)\,P(E \mid H_i)}{\sum_j P(H_j)\,P(E \mid H_j)}
$$

Here $H_i$ is the one hypothesis you are asking about. The $\Sigma$ loop uses $j$ to visit **every** hypothesis, including $H_i$.

#### Two traps, tested against the numbers

**Trap 1: "The largest likelihood gives the largest posterior."**

False. In this example the ranking is completely reversed.

| Server | Likelihood rank | Posterior rank |
| --- | --- | --- |
| C | 1st (0.12) | 3rd (0.267) |
| B | 2nd (0.05) | 2nd (0.333) |
| A | 3rd (0.03) | 1st (0.400) |

The evidence did count in C's favor: C rose from 10% to 26.7%. That rise was not enough to overtake A's head start.

Skipping the priors is called **base-rate neglect**. It would give C the answer $0.12 / (0.03+0.05+0.12) = 60\%$. That calculation silently assumes all three servers build equal amounts.

**Trap 2: "The denominator only needs the server I am asking about."**

False. That gives $0.018 / 0.018 = 1$ for A. The same move gives 1 for B and 1 for C, so three rival explanations would each be certain. The bottom must count **every way the failure could have happened**.

**Keep the direction straight.** $P(F \mid C) = 0.12$ is the share of C's builds that fail. $P(C \mid F) \approx 0.267$ is the share of failures that C built.

---

### Faded Example

Same three computers, a different day. The evidence is now "the artifact is oversized" (event $O$). Each build comes from exactly one server, and each oversized artifact is equally likely to be the one in your hand.

> [!question] Fill the missing cells
>
| Hypothesis | Prior | Likelihood | Product | Posterior |
| --- | --- | --- | --- | --- |
| A | 0.50 | 0.04 | 0.020 | ① ___ |
| B | 0.40 | 0.10 | ② ___ | ③ ___ |
| C | 0.10 | 0.20 | ④ ___ | ⑤ ___ |
| **Total** | 1.00 |  | ⑥ ___ | ⑦ ___ |
>
> Then explain in one sentence why A and C end up as they do, even though C's likelihood is five times A's.

> [!check]- Answer & Why
>
| Hypothesis | Prior | Likelihood | Product | Posterior |
| --- | --- | --- | --- | --- |
| A | 0.50 | 0.04 | 0.020 | 0.25 |
| B | 0.40 | 0.10 | 0.040 | 0.50 |
| C | 0.10 | 0.20 | 0.020 | 0.25 |
| **Total** | 1.00 |  | 0.080 | 1.00 |
>
> **Why the products:** each is the share of all builds that are from that server *and* oversized.
>
> **Why divide by 0.080:** that is the share of all builds that are oversized, from any server. Your artifact is known to be one of them.
>
> **Why A and C tie:** A builds five times as much as C, while C produces oversized files five times as often. The two effects cancel. Per 1,000 builds, each contributes 20 oversized artifacts.

---

### Boundary Conditions & Failure Modes

The table is trustworthy when the hypotheses **do not overlap** and **leave nothing out** (a partition), and when the priors and likelihoods describe the pool your evidence came from.

#### Failure 1: Hypotheses overlap

Suppose on another day the failure logs list 18 artifacts under A, 15 under B and 12 under C. However, 5 of them passed through both A and C, so they appear twice.

There are only $45 - 5 = 40$ distinct failures. The share that A touched is $18/40 = 0.45$, not $18/45 = 0.40$. The three "touched it" shares are 0.45, 0.375 and 0.30, which total more than 1.

**Repair:** use categories that cannot both be true, such as "A only," "B only," "C only" and "both A and C."

#### Failure 2: The true explanation is missing

Suppose that, besides the 1,000 server builds, a developer's laptop (D) also made 50 builds, and 30% of those failed. That adds 15 failures.

| Source | Failures | True share of 60 | Share when D was left out |
| --- | --- | --- | --- |
| A | 18 | 0.30 | 0.400 |
| B | 15 | 0.25 | 0.333 |
| C | 12 | 0.20 | 0.267 |
| D | 15 | 0.25 | not listed |

The incomplete table still totaled 1. Normalizing **forces** the listed posteriors to total 1, so that total cannot show that your list is complete.

#### Failure 3: Other ways it breaks

- **Zero denominator:** if no listed hypothesis can produce the evidence, yet you saw it, the model is wrong. Do not divide; revise the model.
- **Zero prior:** a hypothesis given prior 0 stays at 0, however well it explains the evidence.
- **Wrong pool:** if your artifact came from a folder that receives only B and C builds, a prior of 0.60 for A does not describe it.
- **Replacing $P(F \mid A)$ with $P(F)$:** this assumes the server makes no difference to failing. The formula would then return $P(A \mid F) = P(A)$. Here the assumption is false, since $P(F \mid A) = 0.03$ and $P(F) = 0.045$.

---

### Exit Check (Unassisted Problem & Transfer)

Close the material above. Use paper and a calculator.

> [!question] Unassisted problem  
> Every artifact is built by exactly one of servers X, Y or Z. Each artifact that crashes on startup is equally likely to be the one you are inspecting.
>
| Server | Share of builds | Share of its builds that crash |
| --- | --- | --- |
| X | 20% | 9% |
| Y | 70% | 1% |
| Z | 10% | 5% |
>
> 1. Fill a prior, likelihood, product and posterior table for a crashing artifact.
> 2. Starting from two ways of writing $P(X \text{ and } K)$, where $K$ means "crashes," derive the formula for $P(X \mid K)$.
> 3. Return to the original servers A, B and C (shares 60%, 30%, 10%; failure rates 3%, 5%, 12%). An artifact **passed**. Find the probability that C built it.

> [!check]- Answer & Why  
> **1.**
>
| Hypothesis | Prior | Likelihood | Product | Posterior |
| --- | --- | --- | --- | --- |
| X | 0.20 | 0.09 | 0.018 | 0.600 |
| Y | 0.70 | 0.01 | 0.007 | 0.233 |
| Z | 0.10 | 0.05 | 0.005 | 0.167 |
| **Total** | 1.00 |  | 0.030 | 1.000 |
>
> Here the largest likelihood does win. That can happen, but you only know it after weighing by the priors.
>
> **2.** $P(X \text{ and } K) = P(X)\,P(K \mid X)$ and also $P(K)\,P(X \mid K)$. Setting them equal and dividing by $P(K) > 0$ gives
>
> $$
> P(X \mid K) = \frac{P(X)\,P(K \mid X)}{P(X)P(K \mid X) + P(Y)P(K \mid Y) + P(Z)P(K \mid Z)}
> $$
>
> The bottom is $P(K)$, built by total probability over all three servers.
>
> **3.** The evidence changed, so the likelihoods change to their complements: 0.97, 0.95 and 0.88.
>
> $$
> P(C \mid \text{pass}) = \frac{0.10 \times 0.88}{0.60\times0.97 + 0.30\times0.95 + 0.10\times0.88} = \frac{0.088}{0.955} \approx 0.092
> $$
>
> C drops slightly from 0.10, because C passes less often than builds do overall.

> [!question] Transfer: a support inbox  
> Each message has exactly one topic. You know these figures:
>
| Topic | Share of messages | Share of that topic containing "refund" |
| --- | --- | --- |
| Billing | 30% | 40% |
| Technical | 45% | 2% |
| Shipping | 15% | 14% |
>
> The remaining 10% of messages have some other topic, and nobody has measured how often those say "refund."
>
> A message contains "refund." Each such message is equally likely to be this one.
>
> 1. A colleague says $P(\text{billing} \mid \text{refund}) = 0.40 / (0.40+0.02+0.14) \approx 0.71$. What went wrong?
> 2. What are the smallest and largest possible values of $P(\text{billing} \mid \text{refund})$?

> [!check]- Answer & Why  
> **1.** The colleague added likelihoods and ignored the topic shares. That is base-rate neglect: it treats the three topics as equally common. It also leaves out the "other" messages.
>
> **2.** The three known products are:
>
> - Billing: $0.30 \times 0.40 = 0.120$
> - Technical: $0.45 \times 0.02 = 0.009$
> - Shipping: $0.15 \times 0.14 = 0.021$
>
> Their sum is 0.150. "Other" adds $0.10 \times r$, where $r$ is its unknown rate, somewhere from 0 to 1.
>
> $$
> P(\text{billing} \mid \text{refund}) = \frac{0.120}{0.150 + 0.10\,r}
> $$
>
> - **Largest** (when $r = 0$): $0.120/0.150 = 0.80$
> - **Smallest** (when $r = 1$): $0.120/0.250 = 0.48$
>
> **Why:** the missing information sits in the denominator. You cannot give one exact value, but you can give an honest range. Dropping "other" would amount to assuming $r = 0$.

---

### Retention Anchors

**Decision trigger.** You know $P(\text{evidence} \mid \text{explanation})$ and you are asked for $P(\text{explanation} \mid \text{evidence})$. Reach for the table.

**The procedure**

1. List hypotheses that do not overlap and leave nothing out.
2. Write each prior.
3. Write each likelihood for the evidence you actually saw.
4. Multiply across each row.
5. Add **all** the products.
6. Divide each product by that sum.

**Invariants**

- Priors total 1, and posteriors total 1.
- Likelihoods across hypotheses have no required total.
- A posterior rises above its prior when its likelihood exceeds $P(E)$, and falls when its likelihood is below it. This assumes the prior is strictly between 0 and 1.

**Error traps**

| Trap | Self-check question |
| --- | --- |
| Picking the largest likelihood | "Did I weigh by how common each one is?" |
| Flipping the condition | "What is the reference whole after the bar?" |
| Short denominator | "Did I count every route to the evidence?" |
| Trusting a total of 1 | "Could something be missing from my list?" |

**One line to remember:** *how common it was, times how readily it produces this, divided by the total over all explanations.*
