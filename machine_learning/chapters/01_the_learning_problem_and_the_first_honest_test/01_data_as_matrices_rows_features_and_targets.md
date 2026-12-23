## Data as Matrices: Rows, Features and Targets

### Advance Organizer

Many algorithms in this course consume a grid of numbers, often with a list of answers beside it. Real data arrives as a messy table. This unit is the step between the two: deciding **what goes into the grid, what counts as the answer, and what must be left out**.

```mermaid
flowchart LR
    R["Raw table"] --> Q["Decide: row unit,<br/>prediction moment, target"]
    Q --> M["Inputs X and answers y"]
    M --> F["fit: choose the model's numbers"]
    F --> P["predict: apply to a new row"]
```

**Refresher (ch00.it07):** the matrix product $Xw$ computes one dot product for each row of $X$, so four rows give four numbers in one operation.

You will meet four ideas: the **feature matrix and target vector**, a **model as a function with adjustable numbers**, **supervised versus unsupervised tasks**, and **prediction-time availability**.

---

### Entry Prediction

A food delivery company wants to show an estimated delivery time **at the instant a customer taps "Place order"**. Here is its record of past orders (made-up data).

| order_id | distance_km | items | evening_rush | ordered_at | delivered_at | rating | delivery_min |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A17 | 2 | 1 | 0 | 11:05 | 11:27 | 5 | 22 |
| A18 | 5 | 3 | 1 | 19:10 | 19:55 | 3 | 45 |
| A19 | 1 | 2 | 0 | 15:00 | 15:19 | 4 | 19 |
| A20 | 4 | 6 | 0 | 12:15 | 12:53 | 4 | 38 |

`evening_rush` is 1 if the order was placed during the evening busy period, and 0 otherwise. `rating` is the customer's score for the delivery.

> [!question] Commit before reading on  
> Which columns would you give the model as inputs for estimating `delivery_min`? Write your list and one reason for each column you reject.

> [!check]- Answer & Why  
> A sound first choice is `distance_km`, `items` and `evening_rush`.
>
> - `delivery_min` is the thing being estimated, so it cannot also be an input.
> - `delivered_at` and `rating` do not exist yet when the customer taps the button.
> - `order_id` is only a name tag. A new order gets a new ID that no past row has.
> - `ordered_at` **is** known at that instant, so it is allowed. Here we use the simpler `evening_rush`, which is worked out from it.
>
> If you included `delivered_at` or `rating` because they were filled in, that is the habit this unit repairs. They are filled in only because these orders are already finished.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, a worked example

| Move | Decision for the delivery table | Why this comes now |
| --- | --- | --- |
| 1. Name the row unit | One row is **one order** | Without this you cannot say what a single prediction is about. |
| 2. Fix the prediction moment | The tap on "Place order" | "Already known" means nothing until you say *known when*. |
| 3. Name the target | `delivery_min` | This is the number we want before it happens. |
| 4. Check each other column | Keep `distance_km`, `items`, `evening_rush` | Each is known at the tap and can describe future orders too. |
| 5. Write the numbers | Below | Algorithms work on arrays, with a fixed column order. |

The **target** is the quantity you want to predict. A **feature** is an input column you use to predict it.

$$
X=\begin{bmatrix}2&1&0\\5&3&1\\1&2&0\\4&6&0\end{bmatrix},\qquad y=\begin{bmatrix}22\\45\\19\\38\end{bmatrix}
$$

Row 2 of $X$ and entry 2 of $y$ both describe order A18. If you reorder one, you must reorder the other in the same way.

#### Step 2: Representational, a time line

```mermaid
flowchart LR
    subgraph before["Known by the prediction moment: may enter X"]
        A["distance_km"]
        B["items"]
        C["evening_rush"]
    end
    T(["Prediction moment:<br/>tap on Place order"])
    subgraph after["Known only later: keep out of X"]
        D["delivered_at"]
        E["rating"]
        G["delivery_min, the target y"]
    end
    before --> T --> after
```

#### Step 3: Abstract, the feature matrix and target vector

Let $n$ be the number of rows and $d$ the number of features. Then

$$
X\in\mathbb{R}^{n\times d},\qquad y\in\mathbb{R}^{n}
$$

Read this as: $X$ is a grid of real numbers ($\mathbb{R}$) with $n$ rows and $d$ columns, and $y$ is a list of $n$ real numbers. Here $n=4$ and $d=3$.

- $x_i$ is row $i$: the feature vector of one order.
- $x_{ij}$ is feature $j$ of row $i$. For example, $x_{23}=1$ says order A18 was in the evening rush.
- $y_i$ is the target for that same row.

#### A model is a function with adjustable numbers

Suppose someone proposes this rule:

$$
\hat{y}_i = 4\,(\text{distance}) + 2\,(\text{items}) + 7\,(\text{evening rush}) + 12
$$

The hat in $\hat{y}$ ("y-hat") means **predicted**, as opposed to the recorded $y$. For order A18:

$$
\hat{y}_2 = 4(5)+2(3)+7(1)+12 = 45
$$

The numbers $4, 2, 7$ and $12$ are **parameters**: settings inside the rule that can be changed. The features come from the order. The parameters belong to the model and stay the same from row to row.

$$
\hat{y}_i=f_\theta(x_i)=w\cdot x_i+b,\qquad \hat{y}=Xw+b
$$

Here $\theta$ ("theta") is shorthand for all the parameters together, namely the vector $w$ and the single number $b$. Adding $b$ to $Xw$ uses broadcasting: the same $b$ is added to every entry. The shapes are $(4\times 3)(3\times 1)\to(4\times 1)$.

This matches **fit/predict separation**: `fit` chooses $w$ and $b$ from past data and stores them, and `predict` applies the stored values to new rows. In this unit we set them by hand. The next unit gives a way to compare one choice with another.

```python
import numpy as np

names = ["distance_km", "items", "evening_rush",
         "ordered_at", "delivered_at", "rating", "delivery_min"]
table = np.array([          # times are minutes after midnight
    [2, 1, 0,  665,  687, 5, 22],
    [5, 3, 1, 1150, 1195, 3, 45],
    [1, 2, 0,  900,  919, 4, 19],
    [4, 6, 0,  735,  773, 4, 38],
])

def column(name):
    return table[:, names.index(name)]

# Choose features by name, so the choice is visible and reviewable
features = ["distance_km", "items", "evening_rush"]
X = np.column_stack([column(c) for c in features])
y = column("delivery_min")
assert X.shape == (4, 3) and y.shape == (4,)

def predict(X, w, b):
    return X @ w + b

y_hat = predict(X, w=np.array([4, 2, 7]), b=12)
assert np.array_equal(y_hat, [22, 45, 20, 40])
```

> [!question] Quick check: change one parameter  
> Set $w=(4,2,0)$ and keep $b=12$. Which predictions change? Do $X$ or $y$ change?

> [!check]- Answer & Why  
> Only A18 changes, from 45 to 38, because it is the only row with a nonzero evening-rush value. $X$ and $y$ stay the same: they are recorded data. Changing a parameter changes the **rule**, not what happened.

#### Supervised and unsupervised tasks

A task is **supervised** when you name a target and have its recorded values for past rows. You learn from pairs $(x_i, y_i)$ to predict $y$ for new rows. Delivery time estimation is supervised.

A task is **unsupervised** when there is no target. You have only $X$ and look for structure in it, such as "do these orders fall into a few natural groups?" No recorded column says which group is correct.

The difference comes from **the question you ask**. The same table can serve either kind of task.

#### Faded example

A clinic wants to flag, **at the moment an appointment is booked**, whether the patient will miss it.

| Column | Meaning |
| --- | --- |
| patient_id | Clinic's ID for the patient |
| days_ahead | Days from booking to appointment |
| past_missed | Appointments missed before this booking |
| reminder_reply | Reply to a text sent the day before the appointment |
| arrival_time | When the patient checked in, blank if absent |
| no_show | 1 if missed, 0 if attended |

> [!question] Complete moves 3 to 5  
> Moves 1 and 2 are done: one row is one booked appointment, and the prediction moment is the booking. Now name the target, choose the features, give $d$, and say whether the task is supervised.

> [!check]- Answer & Why
>
> - **Target:** `no_show`. It is recorded as 0 or 1, and a target can be a yes/no answer coded as a number.
> - **Features:** `days_ahead` and `past_missed`, so $d=2$. Both are known at booking.
> - **Excluded:** `reminder_reply` arrives days later. `arrival_time` exists only afterwards, and a blank would give the answer away. `patient_id` is a name tag.
> - **Supervised**, because past appointments come with recorded outcomes.
>
> `past_missed` is safe only if it counts misses **as of that booking**. A count taken from today's records would include later events.

---

### First-Principles Mechanism & Misconceptions

#### Why the prediction moment controls everything

Past rows are complete because time has passed. A new row is incomplete because its future has not happened. A rule built on a later column therefore asks for a number that is not there when you need it.

So write $t_i$ for the prediction moment of row $i$, and $a_{ij}$ for the moment the value $x_{ij}$ becomes available to your program. The **prediction-time availability** rule is:

$$
x_{ij}\text{ may be used only if }a_{ij}\le t_i
$$

Using information that breaks this rule is called **feature leakage**: the answer, or news from the future, leaks into the inputs.

#### Misconception 1: "Every column in the table is a legitimate feature"

> [!question] Predict  
> Someone uses the rule $\hat{y}=\text{delivered\_at}-\text{ordered\_at}$. How closely will it match the four past orders? How useful is it for a new order placed at 19:00?

> [!check]- Answer & Why  
> It matches all four **exactly**, and it gives **no estimate at all** for the new order, which has no `delivered_at` yet.

**Refute** it by running this after the code above:

```python
leaky = column("delivered_at") - column("ordered_at")
assert np.array_equal(leaky, y)             # exact on every past row

new_ordered_at, new_delivered_at = 1140, np.nan   # nan: no value yet
assert np.isnan(new_delivered_at - new_ordered_at)
```

The rule is a perfectly valid function. It fails because one of its inputs is just the answer written another way.

**Repair:** for every column, ask "Would I have this exact value, for this row, at $t_i$?" Passing is **necessary but not sufficient**. `order_id` passes and is still not useful here.

#### Misconception 2: "A model that predicts well has found the cause"

The app shows a "We're busy" banner when many orders are waiting. In this constructed story, the banner does nothing to the kitchen or the riders.

| orders waiting | banner | delivery_min | $\hat{y}=23+18\cdot\text{banner}$ |
| --- | --- | --- | --- |
| 1 | 0 | 22 | 23 |
| 8 | 1 | 40 | 41 |
| 2 | 0 | 24 | 23 |
| 9 | 1 | 42 | 41 |

> [!question] Predict  
> Every prediction is within 1 minute. A manager says, "Hide the banner and deliveries will get 18 minutes faster." What happens to an order when 8 others are waiting?

> [!check]- Answer & Why  
> It still takes about 40 minutes, because the queue is unchanged. The model, now seeing `banner = 0`, would wrongly say 23. The banner was a **signal** of the queue, not the reason for the delay.

```mermaid
flowchart TD
    Q["Many orders waiting"] -->|causes| B["Busy banner shown"]
    Q -->|causes| D["Long delivery time"]
    B -. "helps predict, does not cause" .-> D
```

**Repair:** claim only that "the banner **helps predict** delivery time while the app keeps using it the same way." To claim that changing something changes the outcome, you need more evidence, such as deliberately changing it in a controlled experiment.

The banner is still a legitimate feature, since it is known at the tap. **Availability and causation are separate questions.**

#### Boundary conditions

- **Undefined row unit:** if some rows are orders and others are single items within orders, "one prediction" has no meaning, and large orders may be counted several times. Rebuild the table first.
- **Undefined prediction moment:** you cannot mark columns as available or unavailable, so no evaluation of the model is meaningful.
- **Overwritten values:** a `distance_km` corrected after delivery may differ from the estimate shown at the tap. You need the value as it was at $t_i$.
- **Missing target:** a cancelled order has no delivery time, so it gives no $(x_i,y_i)$ pair. Dropping it narrows your claim to orders that get delivered.

---

### Contrasting Cases

|  | A: at the tap | B: when the rider leaves | C: sorting order types | Non-example |
| --- | --- | --- | --- | --- |
| Question | How long will delivery take? | Same question, asked later | Which orders resemble each other? | "Do something predictive with deliveries" |
| One row | One order | One order | One order | Orders mixed with daily summaries |
| Moment | Tap | Rider departure | Time of the analysis | Not stated |
| Target | `delivery_min` | `delivery_min` | None | Not stated |
| Inputs | Distance, items, rush | Those, plus kitchen waiting time (if logged) | Distance, items | Cannot be decided |
| Type | Supervised | Supervised | Unsupervised | Not yet a task |

Compare A with B: kitchen waiting time is forbidden in one and allowed in the other. **Availability belongs to a column together with a moment**, not to the column alone.

Compare A with C: the rows are the same, but removing the target changes the kind of task. In C, `rating` could be used if the analysis happens after ratings arrive and the question is about finished orders.

---

### Exit Check (Unassisted Production)

Answer all four from memory before opening any key.

> [!question] 1. Mechanism recall  
> A colleague says, "The column has no blanks in our history, so we can use it." Explain the flaw. What must be fixed before you can judge any column?

> [!check]- Answer & Why  
> Historical rows were completed after the fact. What matters is whether the value exists for a new row at its prediction moment ($a_{ij}\le t_i$). First fix **what one row represents** and **when the prediction is made**. You also need to name the target, so that you can keep it and its disguised copies out of $X$.

> [!question] 2. Discrimination  
> An analyst adds `restaurant_avg_min`: each restaurant's average delivery time over **the whole table**. The prediction is made at the tap. Is it legitimate? If not, repair it.

> [!check]- Answer & Why  
> No. For row $i$, the average includes $y_i$ itself and also orders delivered after $t_i$. A column with a harmless name can carry the answer. For a restaurant with only one order, the "average" **is** that order's answer.
>
> Repair: for each row, average only that restaurant's orders **completed before $t_i$**. Decide in advance how to handle a restaurant with no earlier orders, for instance by marking the value as missing.

> [!question] 3. Novel transfer  
> A gym wants to predict, **at sign-up**, whether a new member will cancel within 90 days. Columns: `member_id`, `age`, `plan_price`, `visits_first_30_days`, `rented_locker` (chosen at sign-up), `cancel_reason`, `cancelled_90d`.
>
> (a) Give the row unit, target, features and task type. (b) Lockers turn out to predict staying. The owner wants to give everyone a free locker to stop cancellations. Respond.

> [!check]- Answer & Why  
> **(a)** One row is one new membership. The target is `cancelled_90d`. The features are `age`, `plan_price` and `rented_locker`. The task is supervised. `visits_first_30_days` and `cancel_reason` come after sign-up, and `member_id` is a name tag.
>
> Training rows must be old enough for the 90-day outcome to be known.
>
> **(b)** Prediction does not show cause. Members who already plan to attend often may be the ones who rent lockers, so commitment could drive both. A free locker might do nothing. The owner could offer free lockers to a randomly chosen group and compare cancellations with the rest.

> [!question] 4. Spiral link to matrix multiplication  
> Let $X=\begin{bmatrix}3&1&1\quad 2&2&0\end{bmatrix}$, $w=(4,2,7)$ and $b=12$. Compute $\hat{y}$ by hand. State the shapes. What goes wrong if $w$ has only two entries?

> [!check]- Answer & Why  
> Each entry is one row dotted with $w$, then shifted by $b$:
>
> $$
> \hat{y}_1=12+2+7+12=33,\qquad \hat{y}_2=8+4+0+12=24
> $$
>
> The shapes are $(2\times 3)(3\times 1)\to(2\times 1)$. With two weights, the inner sizes 3 and 2 do not match, so the product is undefined. Each feature column needs exactly one weight, in the same order.

---

### Retention Anchors

**Primitives**

- **Row unit:** the one thing each row, and each prediction, is about.
- **$X$ ($n\times d$) and $y$ ($n$):** features and targets, with rows aligned.
- **Model:** $\hat{y}=f_\theta(x)$. Features vary by row, and parameters define the rule.
- **Supervised:** has a target. **Unsupervised:** looks for structure without one.
- **Availability:** use $x_{ij}$ only if $a_{ij}\le t_i$.

**Causal edges**

- Row unit, moment and target defined → columns can be judged.
- Later information in $X$ → impressive match on the past, unusable or misleading for new rows.
- Shared cause → a column can predict an outcome without affecting it.

**Refuted**

- ~~Every column is a feature.~~ Ask what is known, and when.
- ~~Good prediction reveals the cause.~~ Prediction and intervention are different claims.
