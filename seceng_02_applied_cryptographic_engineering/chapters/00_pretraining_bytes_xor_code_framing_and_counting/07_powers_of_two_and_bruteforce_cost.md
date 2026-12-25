## Powers of Two and Brute-Force Cost

### Advance Organizer

**Goal.** Take a hidden value in a system, count how many possibilities it really has, and estimate how long trying them all would take.

**What you bring.** One byte is 8 bits, and one hex character stands for 4 bits. Hex and Base64 only rewrite bytes, so they hide nothing and add nothing. You also need division and rearranging one equation.

**When this applies.** Use it whenever something is protected by being hard to guess, such as a private download link, an invite code, or a **token** (a string a server hands out and later accepts as proof of permission).

**Terms for this unit.**

| Term | Plain meaning |
| --- | --- |
| **Guess** | One candidate value, tried and checked |
| **Exhaustive search** (or **brute force**) | Trying candidates one after another until one works |
| **Unpredictable bit** | 0 or 1 with equal chance, where knowing all the other bits tells you nothing about it |

In the code below, `unpredictable_bytes(k)` is a stand-in that returns `k` bytes made entirely of unpredictable bits. Treat it as a black box for now.

> [!question] Entry Prediction  
> A download token is 5 unpredictable bytes. A guesser checking one trillion values per second can try **all** of them in about 1.1 seconds.
>
> A reviewer doubles the token to 10 bytes. About how long does trying all values take now?
>
> (A) 2.2 seconds (B) 1 minute (C) 38,000 years

> [!check]- Answer & Why  
> **(C), about 38,000 years.**
>
> (A) assumes that twice the length means twice the work. In fact, each *single* extra bit doubles the number of possibilities. Going from 5 to 10 bytes adds 40 bits, so the work doubles 40 times in a row. That multiplies it by about 1.1 trillion.

### Conceptual Why + Worked Example

#### Why n bits give that many possibilities

With zero bits there is exactly one possible string, the empty one. Each new bit takes **every** string you already have and makes two from it: one ending in 0 and one ending in 1. All the results are different, so the count doubles.

**Diagram: each added bit splits every branch in two**

```mermaid
flowchart LR
    S["0 bits: 1 string"] --> A0["0"]
    S --> A1["1"]
    A0 --> B00["00"]
    A0 --> B01["01"]
    A1 --> B10["10"]
    A1 --> B11["11"]
    B00 --> C000["000"]
    B00 --> C001["001"]
    B01 --> C010["010"]
    B01 --> C011["011"]
    B10 --> C100["100"]
    B10 --> C101["101"]
    B11 --> C110["110"]
    B11 --> C111["111"]
```

| Bits | Multiplication | Short form | Possibilities |
| --- | --- | --- | --- |
| 1 | 2 | $2^1$ | 2 |
| 2 | 2 × 2 | $2^2$ | 4 |
| 3 | 2 × 2 × 2 | $2^3$ | 8 |
| 8 | eight 2s multiplied | $2^8$ | 256 |

The last row matches what you already know: a byte holds values 0 to 255, which is 256 values.

#### Reading exponents

$2^n$ means "multiply $n$ copies of 2 together." The raised $n$ is the **exponent**. With no bits, $2^0 = 1$.

The collection of all candidates is the **search space**. For $n$ unpredictable bits, its size is $N = 2^n$.

Multiplying powers just counts the copies of 2:

$$
2^a \times 2^b = 2^{a+b}
$$

So doubling the **length** from $n$ to $2n$ bits gives $2^n \times 2^n$ possibilities. The old count is multiplied by *itself*, not by 2.

Two more notations help with large numbers:

- $10^{12}$ is 1 followed by 12 zeros (one trillion).
- $3.4 \times 10^{38}$ means "take 3.4 and move the decimal point 38 places to the right."

A useful shortcut is $2^{10} = 1024$, which is close to 1,000. So $2^{20}$ is about a million, $2^{30}$ about a billion, and $2^{40}$ about a trillion.

#### From a count to a time

The **guess rate** $r$ is the number of guesses checked per second. Trying everything takes:

$$
\text{worst-case time} = \frac{2^n}{r}
$$

Usually the guesser gets lucky before the very end. Picture 4 boxes with a prize equally likely to be in any of them. Opening them in order, you find it on try 1, 2, 3, or 4 equally often, for an average of 2.5 tries. In a large space the average is very close to half:

$$
\text{average time} \approx \frac{2^{n-1}}{r}
$$

To convert units, one day is 86,400 seconds and one year is about $3.15 \times 10^7$ seconds.

#### Worked example: the broken report link

```python
# Ticket note: "Token is 10 characters x 8 = 80 bits. Strong enough."
def make_report_link():
    token = unpredictable_bytes(5).hex()      # e.g. "9f03a1c27e"
    return "https://files.example.com/r/" + token
```

Anyone who presents a valid link gets the report. For this exercise, **assume** $r = 10^{12}$ guesses per second. This is a chosen planning figure, not a measurement of any particular machine or server.

**Step 1: Count only the unpredictable bits.**  
There are 5 bytes × 8 = **40 bits**.  
*Why the ticket is wrong:* each hex character has only 16 choices, which is 4 bits. It takes 8 bits to *store* that character as text, but storage size is not choice. The fixed URL text adds 0 bits because the guesser already knows it.

**Step 2: Find the search-space size.**  
$2^{40} = 1{,}099{,}511{,}627{,}776 \approx 1.1 \times 10^{12}$.  
*Why:* this counts every token the function could have produced.

**Step 3: Divide by the rate.**  
Worst case is about 1.1 seconds, and the average about 0.55 seconds.  
*Why this matters:* the design fails under the stated assumption.

**Step 4: Evaluate a 16-byte replacement.**  
16 × 8 = 128 bits, and $2^{128} \approx 3.4 \times 10^{38}$.

$$
\frac{3.4 \times 10^{38}}{10^{12}} = 3.4 \times 10^{26} \text{ seconds} \approx 1.1 \times 10^{19} \text{ years}
$$

The average is half of that, about $5.4 \times 10^{18}$ years. The universe is about $1.4 \times 10^{10}$ years old.

**Step 5: Compare the two.**

$$
\frac{2^{128}}{2^{40}} = 2^{88} \approx 3.1 \times 10^{26}
$$

The token became 3.2 times longer, but the search became about $3 \times 10^{26}$ times larger.

```python
def make_report_link():
    token = unpredictable_bytes(16).hex()     # 32 hex characters, 128 bits
    return "https://files.example.com/r/" + token
```

| Unpredictable bytes | Bits | Worst-case time at $10^{12}$ per second |
| --- | --- | --- |
| 5 | 40 | about 1.1 seconds |
| 6 | 48 | about 4.7 minutes |
| 10 | 80 | about 38,000 years |
| 16 | 128 | about $1.1 \times 10^{19}$ years |

### Faded Example

```python
def make_invite_code():
    return unpredictable_bytes(6).hex()
```

Assume $r = 10^9$ guesses per second.

> [!question] Fill the missing steps
>
> 1. Unpredictable bits: 6 × 8 = **48** (done for you).
> 2. Search-space size: $2^{48} = 2^{8} \times 2^{40} \approx$ ______
> 3. Average number of guesses: $2$ to the power ______
> 4. Worst-case time: ______ seconds, which is about ______ days
> 5. Changing to 12 bytes multiplies the time by ______

> [!check]- Answer & Why  
> 2. $256 \times 10^{12} \approx 2.6 \times 10^{14}$ using the shortcut. The more exact value is $2.8 \times 10^{14}$.  
> 3. **47**. Half of the space is one factor of 2 removed: $2^{48} \div 2 = 2^{47}$.  
> 4. $2.8 \times 10^{14} \div 10^9 \approx 281{,}000$ seconds. Dividing by 86,400 gives about **3.3 days** (average about 1.6 days).  
> 5. $2^{48}$, about $2.8 \times 10^{14}$. You added 48 bits, so the work doubled 48 times. The new worst case is about $2.5 \times 10^{12}$ years.

### Boundary Conditions & Failure Modes

**Length alone does not tell you the strength.** Look at this 16-byte token:

```python
token = b"RPT-2026" + unpredictable_bytes(8)   # 16 bytes, but only 64 unpredictable bits
```

The first 8 bytes are a known label. The estimate must use $2^{64}$, not $2^{128}$.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Fixed or public parts (label, date, user number) | Total length overstates the space | Count only the unpredictable bits |
| One part copies another | The copy adds no new choices | Count it once |
| Value is not built from free bits, such as a 6-digit code | Bytes × 8 is meaningless | Count choices directly: $10^6$, about $2^{20}$ |
| Some values are more likely, such as human-chosen passwords | A guesser tries popular ones first, so $2^n$ from length is far too hopeful | Do not apply this formula to the length |
| Many values are valid at once and any hit counts | Success comes sooner | With $T$ valid values, divide average guesses by roughly $T$ |
| More or faster machines | Time shrinks in proportion | A 1,000 times higher rate cancels about 10 bits |
| The value leaks, for example into a log file | No guessing is needed | A bit count gives no protection here |

**About the rate.** A server that limits requests can make guessing through it very slow. That limit helps only if the server is the sole place a guess can be checked. If guesses can be checked on the guesser's own computers, use the speed of those computers.

**About the shortcut.** Treating $2^{10}$ as 1,000 gives a result slightly too low. At 40 bits the error is about 10%. At 128 bits the true value is about a third larger than the shortcut's. This is fine for rough sizing, but compute more exactly when a requirement is a close call.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A service issues this token:
>
> 
>
```python
token = "svc_" + unpredictable_bytes(4).hex()
```
>
> A colleague says, "It is 12 characters, so 96 bits." Assume $10^6$ guesses per second.
>
> 1. How many unpredictable bits are there?
> 2. What are the worst-case and average search times?
> 3. If the 4 becomes 8, by what factor does the work grow, and what is the new worst-case time?

> [!check]- Answer & Why
>
> 1. **32 bits.** Only the 4 bytes are unpredictable. `svc_` is fixed, and writing the bytes as 8 hex characters does not add bits.
> 2. $2^{32} = 4{,}294{,}967{,}296$. At $10^6$ per second that is about 4,295 seconds, or **72 minutes**. The average is about **36 minutes**.
> 3. The work grows by $2^{32}$, about **4.3 billion** times. $2^{64} \approx 1.8 \times 10^{19}$, so the worst case is about $1.8 \times 10^{13}$ seconds, or **585,000 years**. Doubling the unpredictable length squared the number of possibilities.

> [!question] Transfer: a webhook callback address  
> A payment partner sends webhook callbacks to `https://shop.example.com/hooks/<segment>`. A developer builds `<segment>` from today's date (8 characters) followed by 4 unpredictable bytes in hex (8 characters), and calls it "128 bits."
>
> The requirement is an **average** guessing time of at least 1,000,000 years at $10^{10}$ guesses per second.
>
> 1. How long does the current design last on average?
> 2. What is the smallest whole number of unpredictable bytes that meets the requirement?
> 3. Name one risk that your calculation does not cover.

> [!check]- Answer & Why
>
> 1. The date is guessable, so count 32 bits. The average is $2^{31} \div 10^{10} \approx$ **0.21 seconds**. "16 characters × 8" counted text storage, not unpredictable choices.
> 2. Rearrange the average-time equation:
>
>    $$
>    2^{n-1} \ge 10^{10} \times 10^{6} \times 3.15 \times 10^{7} \approx 3.15 \times 10^{23}
>    $$
>
>    Since $2^{78} \approx 3.0 \times 10^{23}$ is just too small and $2^{79} \approx 6.0 \times 10^{23}$ is enough, you need $n - 1 \ge 79$, so $n \ge 80$. That is **10 bytes** (20 hex characters). Nine bytes (72 bits) would give only about 7,500 years.
> 3. The address can leak, for example if a server or monitoring tool records full URLs in its logs. HTTPS protects the request while it travels through the pipe, but not what either end writes down. Anyone who reads the address has no guessing to do.

### Retention Anchors

**Decision trigger.** When you see "it's long, so it's safe," ask how many bits are actually unpredictable.

**Procedure.**

1. Count the unpredictable bits, $n$.
2. Compute the search space, $2^n$.
3. State the guess rate, $r$, and where that figure comes from.
4. Compute $2^n / r$ for the worst case, and half of that for the average.
5. Convert to days or years and compare with the requirement.

**Invariants.**

- One more unpredictable bit doubles the work.
- One more unpredictable byte multiplies it by 256.
- Doubling the number of unpredictable bits squares the number of possibilities.

**Error traps.**

| Trap | Correction |
| --- | --- |
| "Twice as long, twice the work" | $2^{2n} = 2^n \times 2^n$ |
| "Each hex character is 8 bits" | It carries at most 4 bits |
| "Encoding made it longer and stronger" | Encoding adds no unpredictable bits |
| "16 bytes means 128 bits of strength" | True only if all 128 bits are unpredictable |

**Numbers to remember.** At an assumed $10^{12}$ guesses per second, 40 bits lasts about one second, while 128 bits lasts about $10^{19}$ years.
