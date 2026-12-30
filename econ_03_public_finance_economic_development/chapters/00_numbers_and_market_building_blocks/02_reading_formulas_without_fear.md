## Reading Formulas Without Fear

### Advance Organizer

**Goal.** You will turn a sentence about money into equations, substitute one into another a line at a time, and test the result with easy numbers.

**Why it matters.** Tax proposals and support schemes often arrive as sentences. Before you can judge one, you need to rebuild exactly what it claims.

**Refresher.**

- With basic arithmetic, 10% of an amount means $0.10$ multiplied by that amount.
- You can rearrange a simple equation: if $0.5x = 40$, divide both sides by $0.5$ to get $x = 80$.

**When the procedure applies.** Use it when a statement says how one amount is built from another. Money here is in pesos (₱), but the method works in any currency.

| New idea | Plain meaning |
| --- | --- |
| **Time-labelled symbol** | A letter standing for a number, with a small low label saying *when*: $P_{\text{last}}$ is pay last year, $P_{\text{this}}$ is pay this year |
| **Substitution** | Replacing a symbol with something equal to it |
| **Plug-in number check** | Trying an easy number to see whether your formula agrees with the sentence |

> [!question] Entry Prediction  
> A notice says, "Pay this year is 10% higher than pay last year." Ana writes $P = P + 0.10P$. Last year's pay was ₱20,000. If she solves her equation for $P$, what will she get, and why?

> [!check]- Answer & Why  
> Subtracting $P$ from both sides gives $0 = 0.10P$, so $P = 0$. Her equation says pay is zero.
>
> The solving was correct, but the writing was wrong. She used one letter for two different numbers: last year's ₱20,000 and this year's ₱22,000. With labels:
>
> $$
> P_{\text{this}} = P_{\text{last}} + 0.10\,P_{\text{last}}
> $$

### Conceptual Why + Worked Example

#### Why the moves work

- **One symbol names one number.** The letter $P$ says *what* is measured (pay). The label says *which* pay. $P_{\text{last}}$ and $P_{\text{this}}$ may be related, but they are not automatically equal.
- **Equal things can be swapped.** If $P_{\text{this}}$ and $1.10\,P_{\text{last}}$ are the same number, you may write either one.
- **A true rule works for every number it covers.** So you can test it with a convenient one, such as 100.

| Words | Symbols |
| --- | --- |
| "is" or "will be" | $=$ |
| "10% higher than last year's pay" | $P_{\text{last}} + 0.10\,P_{\text{last}}$ |
| "20% of this year's pay" | $0.20\,P_{\text{this}}$ |
| "pay minus tax" | $P - T$ |

#### Worked example: a tax proposal

> "This year's pay is 10% higher than last year's. A tax takes 20% of this year's pay. Take-home pay is pay minus tax."

**Question:** What is this year's take-home pay, written using only last year's pay?

**Start concrete.** If last year's pay was ₱20,000, this year's is ₱22,000. The tax is ₱4,400, leaving ₱17,600.

**Picture the links.** Each step below builds one amount from another.

```mermaid
flowchart LR
    A["P_last<br/>last year's pay"] -->|"× 1.10"| B["P_this<br/>this year's pay"]
    B -->|"× 0.20"| C["T_this<br/>tax"]
    B -->|"starting amount"| D["H_this<br/>take-home pay"]
    C -->|"subtracted"| D
```

**Step 1: Name the numbers.** Use $P_{\text{last}}$, $P_{\text{this}}$, $T_{\text{this}}$ (tax) and $H_{\text{this}}$ (take-home pay). Four different quantities get four names.

**Step 2: Write one equation for each sentence.**

$$
\text{(1)}\quad P_{\text{this}} = 1.10\,P_{\text{last}}
$$

$$
\text{(2)}\quad T_{\text{this}} = 0.20\,P_{\text{this}}
$$

$$
\text{(3)}\quad H_{\text{this}} = P_{\text{this}} - T_{\text{this}}
$$

Equation (1) says one whole of last year's pay plus a tenth of it makes $1.10$ of it.

**Step 3: Substitute one line at a time.**

| Line | Why this is allowed |
| --- | --- |
| $H_{\text{this}} = P_{\text{this}} - T_{\text{this}}$ | Start with what you want |
| $H_{\text{this}} = P_{\text{this}} - (0.20\,P_{\text{this}})$ | Equation (2) replaces the tax |
| $H_{\text{this}} = 0.80\,P_{\text{this}}$ | One whole minus $0.20$ leaves $0.80$ |
| $H_{\text{this}} = 0.80\,(1.10\,P_{\text{last}})$ | Equation (1) replaces this year's pay |
| $H_{\text{this}} = 0.88\,P_{\text{last}}$ | Multiply $0.80$ by $1.10$ |

**Step 4: Check from the words.** Let $P_{\text{last}} = 100$. Pay rises to 110, tax takes 22, and 88 remains. The formula also gives 88. ✓

Follow the original sentence when checking. If you only reuse your equations, a translation mistake will slip through.

**Read the result carefully.** Take-home pay this year equals 88% of last year's *pay*. This does not show that take-home pay fell. Last year's take-home pay, $H_{\text{last}}$, is a different number that the sentence never described.

#### Rebuild the formula instead of memorising it

The $0.88$ belongs only to this proposal. Change one detail and rebuild, again with last year's pay at ₱20,000.

| What changes | Reusing $0.88$ | Rebuilding |
| --- | --- | --- |
| Tax becomes 15% | ₱17,600, wrong | $0.85 \times 1.10 = 0.935$, giving ₱18,700 |
| Pay rise becomes 5% | ₱17,600, wrong | $0.80 \times 1.05 = 0.84$, giving ₱16,800 |

What you should remember is the routine: **name, translate, substitute, check**.

### Faded Example

> "This year's pay is 5% higher than last year's. A tax takes 10% of this year's pay. Each worker also gets a fixed cash support of ₱1,000 this year."

Let $M_{\text{this}}$ be the money in hand this year.

> [!question] Fill the missing steps
>
> 1. $P_{\text{this}} = \square\, P_{\text{last}}$
> 2. $T_{\text{this}} = \square\, P_{\text{this}}$
> 3. $M_{\text{this}} = P_{\text{this}} - T_{\text{this}} + 1{,}000$
> 4. $M_{\text{this}} = \square\, P_{\text{this}} + 1{,}000$
> 5. $M_{\text{this}} = \square\,(\square\, P_{\text{last}}) + 1{,}000$
> 6. $M_{\text{this}} = \square\, P_{\text{last}} + 1{,}000$
> 7. Check from the words using $P_{\text{last}} = 1{,}000$.

> [!check]- Answer & Why
>
> 1. $1.05$, because this is one whole plus $0.05$.
> 2. $0.10$, because the tax is a share of *this* year's pay.
> 3. $0.90$, the share left after tax.
> 4. $0.90\,(1.05\,P_{\text{last}})$, by substituting step 1.
> 5. $0.945$.
> 6. Pay is 1,050, tax is 105, and money in hand is $1{,}050 - 105 + 1{,}000 = 1{,}945$. The formula gives $945 + 1{,}000 = 1{,}945$. ✓
>
> The ₱1,000 is not multiplied because the sentence gives it as a fixed amount. It is not raised by the 5% or reduced by the tax.

### Boundary Conditions & Failure Modes

#### A lost bracket

Suppose a tax takes 20% of *the part of pay above ₱10,000*. For pay above that line:

$$
H = P - 0.20\,(P - 10{,}000) = 0.80P + 2{,}000
$$

The minus sign affects everything inside the bracket, so the ₱2,000 is **added**. At $P = 20{,}000$, tax is ₱2,000 and take-home pay is ₱18,000.

#### A rule used outside its range

Put $P = 5{,}000$ into $T = 0.20\,(P - 10{,}000)$ and you get $T = -1{,}000$. The formula now hands the worker money that nobody promised. No pay is above ₱10,000, so tax is zero and $H = P$.

#### One lucky check

Someone claims that a 20% tax on all pay leaves $H = P - 2{,}000$.

| Pay | Claimed take-home | Correct take-home |
| --- | --- | --- |
| ₱10,000 | ₱8,000 | ₱8,000 |
| ₱20,000 | ₱18,000 | ₱16,000 |

Use at least two different numbers. Also test each range separately when a rule changes at some amount.

#### Percent versus percentage points

Let $r$ be the share of pay taken as tax, with $r_{\text{last}} = 0.20$.

- "Up by 5 percentage points" means $r_{\text{this}} = r_{\text{last}} + 0.05 = 0.25$.
- "Up by 5 percent" means $r_{\text{this}} = 1.05\,r_{\text{last}} = 0.21$.

#### A sentence with missing information

"Tax is 20% of pay" may not say which year's pay. State your assumption or ask for the source wording. "Pay is higher this year" gives no amount, so you cannot calculate a number for this year's pay from it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part A: Unassisted problem  
> This year's pay is 8% higher than last year's. Last year, tax took 10% of last year's pay. This year, tax takes 15% of this year's pay.
>
> 1. Write $H_{\text{last}}$ and $H_{\text{this}}$ using only $P_{\text{last}}$.
> 2. What was the percentage change in take-home pay?
> 3. If this year's take-home pay is ₱18,360, what was last year's pay?
> 4. Check your work with an easy number.

> [!check]- Answer & Why
>
> 1. $H_{\text{last}} = 0.90\,P_{\text{last}}$ and $H_{\text{this}} = 0.85\,(1.08\,P_{\text{last}}) = 0.918\,P_{\text{last}}$.
> 2. $(0.918 - 0.90) / 0.90 = 0.02$, a 2% rise. The pay rise more than made up for the larger tax share.
> 3. $0.918\,P_{\text{last}} = 18{,}360$, so $P_{\text{last}} = 20{,}000$.
> 4. With last year's pay at 1,000, take-home was 900. This year pay is 1,080, tax is 162 and take-home is 918. The change is $18 / 900 = 2\%$. ✓

> [!question] Part B: Transfer, audit a claim  
> A support scheme says: "A workshop has 4 more workers this year than last year. Each worker is paid ₱10,000 a month this year. Monthly support is 15% of this year's total monthly pay."
>
> An officer writes $S_{\text{this}} = 1{,}500\,n_{\text{this}} + 6{,}000$, where $S$ is support and $n$ is the number of workers. Is this right? If not, rebuild it and test it.

> [!check]- Answer & Why  
> It is wrong. Build the links:
>
> $$
> n_{\text{this}} = n_{\text{last}} + 4
> $$
>
>
>
> $$
> S_{\text{this}} = 0.15 \times 10{,}000 \times n_{\text{this}} = 1{,}500\,(n_{\text{last}} + 4)
> $$
>
>
>
> $$
> S_{\text{this}} = 1{,}500\,n_{\text{last}} + 6{,}000
> $$
>
> The officer used $n_{\text{this}}$ where $n_{\text{last}}$ belongs, which counts the 4 new workers twice.
>
> **Check:** If $n_{\text{last}} = 10$, there are now 14 workers. Total pay is ₱140,000 and support is ₱21,000. The rebuilt formula gives ₱21,000, while the officer's gives ₱27,000.

### Retention Anchors

| When you notice... | Do this |
| --- | --- |
| "Last year" and "this year" | Give each quantity its own label |
| "Percent of" | Ask: percent of which amount, in which year? |
| An amount described in an earlier equation | Substitute it, keeping brackets |
| A fixed peso amount | Apply only the operations the sentence applies to it |
| "Above" or "below" some amount | Test each side of that line |
| A finished formula | Check it against the words with at least two numbers |

**Invariant:** each symbol keeps one meaning from the first line to the last.

**Common traps:** dropping year labels, losing brackets, checking only your own equations, and reusing an old answer after the sentence has changed.
