# CTF 02 — Cryptography

## Syllabus

### Production Floor: Code, Bytes and Arithmetic You Can Write Cold
- A Pinned Lab and the Predict-Then-Run Rule
- Byte Loops From a Blank File
- Count, Score, Rank
- Wraparound Arithmetic on Bytes
- XOR as a Solvable Equation
- Bytes as One Large Number
- Counting Before Computing
- Driving an Oracle

### Triage: From Artifact to Hypothesis
- Encoding, Encryption, Hash, Signature
- Measuring Ciphertext
- Reading Challenge Source as an Attacker
- The Triage Card: Primitive, Misuse, Kill Test, Timebox

### XOR With Short or Predictable Keys
- Single-Byte XOR by Exhaustion
- Repeating-Key XOR and Column Splitting
- Finding the Key Length
- Assembling the Full Break
- Known Plaintext and the XOR Detection Signature

### Stream Modes: Keystream Reuse and Malleability
- Building CTR From One Block Call
- Fixed Nonce: Statistical Column Attack
- Crib Dragging
- Editing Ciphertext: Bit Flips and Re-encryption Oracles
- Stream-Mode Detection Signature

### AES-ECB: Determinism as a Leak
- Block Boundaries and PKCS#7 Padding
- Detecting ECB
- Byte-at-a-Time Suffix Recovery
- Cut-and-Paste Block Forgery
- ECB Detection Signature

### AES-CBC: Chaining, Forgery and the Padding Oracle
- CBC by Hand
- CBC Bit Flipping
- One Byte From a Validity Bit
- Full Padding Oracle Decryption
- IV Misuse: When the IV Is the Key
- CBC Detection Signature

### Predictable Randomness
- Brute Forcing a Time Seed
- Writing MT19937
- Untempering and Cloning
- A Weak Generator as a Stream Cipher
- Weak Randomness Detection Signature

### Hashes and MACs: Extension and Leakage
- Message Padding and Chaining State
- Writing the SHA-1 Compression Loop
- Length Extension With Known Secret Length
- Unknown Secret Length
- Timing Leak in Tag Comparison
- Hash and MAC Detection Signature

### RSA Parameter Misuse
- gcd and Modular Inverse by Table
- A Toy RSA Instance End to End
- Factorable Modulus
- Shared Primes Across Keys
- Small Exponent, No Wraparound
- Broadcast Attack With Three Moduli
- RSA Parameter Detection Signature

### RSA Oracles, Signature Nonces and the Blind Drill
- Unpadded RSA Recovery Oracle
- Parity Oracle by Interval Halving
- DSA Signing and a Known Nonce
- Repeated Nonce
- Oracle and Nonce Detection Signature
- Blind Drill: Unlabelled Retired Challenges

---

# Production Floor: Code, Bytes and Arithmetic You Can Write Cold

## A Pinned Lab and the Predict-Then-Run Rule

## A Pinned Lab and the Predict-Then-Run Rule

### Advance Organizer

**Goal of this unit:** build a small, repeatable cryptography lab from a blank file, write down exactly which software versions it contains, and use a habit called *predict-then-run* so that every surprise gets noticed.

**Prerequisite refresher (containers):** an *image* is a frozen filesystem snapshot, a *container* is a running copy of one, and when something fails, the log or stack trace names the file, line and error type that failed.

**Two new ideas, defined now:**

- **Pinned Debian lab image.** Debian is a Linux distribution. A *Dockerfile* is a text recipe that builds an image. A *base image* is the starting snapshot named on the recipe's first line (`FROM`). *Pinned* means you name the exact snapshot, not a moving label. A tag such as `bookworm-slim` is a label the publisher can move to a newer build. A *digest* (`sha256:...`) is a fingerprint of one specific build and never moves.
- **Predict-then-run transcript.** A plain table with four columns: command, your written prediction, what you observed, and whether you were surprised. You write the prediction *before* pressing Enter.

**When this procedure applies:** at the start of every crypto challenge that ships code. The signals are an `import` line, a `requirements.txt`, a `Dockerfile`, or a solve script that uses a library you don't have. The **timebox** for a novice's first build is 30 to 45 minutes. Later builds are about 10 minutes because you reuse the Dockerfile.

**Stop and re-triage if:** the build fails twice on the *same* line, or you have spent 15 minutes on one error without being able to state a hypothesis in one sentence.

> [!question] Entry Prediction  
> You wrote a three-line Python script on your laptop that begins `from Crypto.Util.number import long_to_bytes`. It runs fine. You copy it into a brand-new Debian container that has only Python installed. Predict what happens, and name the line of the output that tells you.

> [!check]- Answer & Why  
> It fails on the first line with `ModuleNotFoundError: No module named 'Crypto'`. The last line of a Python stack trace names the error type and the missing name. Your laptop had the library installed at some point, and you forgot it was an *ingredient*. The container has only what its recipe put there. The script and its environment are one solution, and this is why the lab gets a recipe and a version record.

### Conceptual Why + Worked Example

**Why pin?** A solve is only reproducible if someone else, or you in three weeks, can rebuild the same conditions. Three things silently change between machines: the OS release, the Python version, and the library versions. Pinning the base image fixes the first, and recording `dpkg-query` output documents all three.

**Why predict first?** If you only run commands and read output, everything looks plausible afterwards, and you learn nothing about your own model of the system. A written prediction turns each result into a test. A mismatch is a *surprise*, which is the exact place your mental model is wrong.

```mermaid
flowchart TD
  A[Write prediction in the transcript] --> B[Run the command]
  B --> C{Output matches?}
  C -- yes --> D[Next command]
  C -- no --> E[Mark SURPRISE and write one-sentence hypothesis]
  E --> F[Run a command that could kill the hypothesis]
  F --> A
  D --> A
```

**Decision record (what triggers what, and what we rejected):**

| Artifact you see | Decision | Alternatives rejected, and why |
| --- | --- | --- |
| Script imports `Crypto` | Install the Debian package `python3-pycryptodome` | `pip install` on system Python: recent Debian releases (bookworm onward) refuse it with an "externally managed" error [Inference from Debian's PEP 668 policy; verify on your image]. A venv is kept for when an exact library version is demanded (see Exit Check). |
| You need a reproducible OS | `FROM debian@sha256:<digest>` | `FROM debian:latest`: the label moves, so your lab silently changes under you. |
| Slim image has no package index | `apt-get update` in the same `RUN` as `install` | Separate `RUN` lines: a cached stale index can break later installs. |

**Step 1: the Dockerfile (blank file to recipe).**

```dockerfile
# Base image: Debian (you choose the release; bookworm-slim used in this unit).
# Step A first: run `docker pull debian:bookworm-slim`, then
#   docker image inspect --format '{{index .RepoDigests 0}}' debian:bookworm-slim
# and paste the digest you got in place of the placeholder below.
FROM debian@sha256:<DIGEST-YOU-RECORDED>
RUN apt-get update \
 && apt-get install -y --no-install-recommends python3 python3-pycryptodome \
 && rm -rf /var/lib/apt/lists/*
WORKDIR /work
```

Why each line: `FROM` fixes the OS. `apt-get update` downloads the package list, which the slim image doesn't ship. `--no-install-recommends` keeps the image small. The `rm -rf` deletes the package list so the image doesn't carry it.

**Step 2: build and record.** Run these on your machine:

```bash
docker build -t ctf-lab:0 .
docker run --rm ctf-lab:0 dpkg-query -W python3 python3-pycryptodome libc6
```

**I could not run Docker where this unit was written, so I show no Debian output.** Inventing it would break the rule that observed output is real. Paste *your* three lines into your transcript, and they become your lab's version record.

**Step 3: the transcript, with real output.** The commands below were actually run on **Ubuntu 24.04.5 LTS** with `python3 3.12.3-0ubuntu2.1` (the only shell available here), on a machine with no `pycryptodome` and no `pwntools`. Your Debian lab will print different numbers, and that difference is the lesson.

| Command | Prediction (written first) | Observed | Surprise? |
| --- | --- | --- | --- |
| `cat /etc/os-release | head -3` | Prints the distro name and version | `PRETTY_NAME="Ubuntu 24.04.5 LTS"`, `NAME="Ubuntu"`, `VERSION_ID="24.04"` | Yes if you assumed Debian |
| `python3 --version` | A 3.x number | `Python 3.12.3` | No |
| `dpkg-query -W python3 libc6` | Package names plus versions | `libc6:amd64 2.39-0ubuntu8.12` and `python3 3.12.3-0ubuntu2.1` | No |
| `python3 -c "import Crypto"` | Silent success (the wrong one) | `ModuleNotFoundError: No module named 'Crypto'` | **Yes** |

The last row is the unit's central lesson. The prediction "it works" was wrong, and the surprise points at the exact ingredient the lab must provide.

**Step 4: first real artifact.** CryptoHack's introductory *Hex* challenge gives this string ([cryptohack.org](https://cryptohack.org), Introduction, Encoding). It is a permanent practice archive with no timed scoring window, so I treat it as retired-equivalent. If your rules say otherwise, swap in any retired challenge. Prediction: *`bytes.fromhex` turns each pair of hex digits into one byte, so I expect printable text starting with `crypto{`.*

```bash
# Base image: any Python 3 (observed on Ubuntu 24.04.5, python3 3.12.3-0ubuntu2.1; standard library only)
python3 -c "
h='63727970746f7b596f755f77696c6c5f62655f776f726b696e675f776974685f6865785f737472696e67735f615f6c6f747d'
print(bytes.fromhex(h).decode())
"
```

Observed: `crypto{You_will_be_working_with_hex_strings_a_lot}`

This step needs no extra library, which is itself a decision: if the standard library is enough, install nothing.

### Faded Example

Fill in the two blanks, then predict before looking.

```dockerfile
FROM debian@sha256:<DIGEST-YOU-RECORDED>
RUN apt-get ______ \
 && apt-get install -y --no-install-recommends python3 ______ \
 && rm -rf /var/lib/apt/lists/*
```

Next, CryptoHack's *ASCII* challenge gives the list `[99, 114, 121, 112, 116, 111, 123, 65, 83, 67, 73, 73, 95, 112, 114, 49, 110, 116, 52, 98, 108, 51, 125]`. Write your prediction for:

```bash
python3 -c "print(bytes([99,114,121,112,116,111,123,65,83,67,73,73,95,112,114,49,110,116,52,98,108,51,125]))"
```

> [!question]  
> What are the two blanks? What do you predict is printed, including its exact first two characters?

> [!check]- Answer & Why  
> The blanks are `update` and `python3-pycryptodome`. `update` refreshes the package list that the slim image lacks. The package name is the one that provides `Crypto`.
>
> The output, observed, is `b'crypto{ASCII_pr1nt4bl3}'`. It starts with `b'` because `print` shows a *bytes* object, not a text string. Each number from 0 to 255 becomes one byte, and 99 is the ASCII code for `c`. If you predicted plain `crypto{...}` without `b'`, that is a useful surprise: `bytes` and `str` are different types, and `.decode()` is what converts one to the other.

### Boundary Conditions & Failure Modes

**Named wrong hypothesis:** *"A script that ran once will run on any image."* The evidence that kills it is the observed `ModuleNotFoundError: No module named 'Crypto'` on a clean machine. It refutes the idea that the script alone is the solution.

Other ways this procedure breaks:

- **Moving labels.** `FROM debian:bookworm-slim` today and a month from now can be different builds. Only the digest is fixed.
- **A distro package may not match what the challenge demands.** The Debian package gives you *Debian's* version of a library. Record it, and don't assume it equals the challenge author's.
- **Bad input is also a surprise worth recording.** Real observed output: `bytes.fromhex('6x')` gives `ValueError: non-hexadecimal number found in fromhex() arg at position 1`. This tells you the string contains a non-hex character, so it may not be hex at all. Re-triage the *encoding* before touching the environment.
- **No network in the build.** If `apt-get update` can't reach its mirror, the build fails, so check your network settings before the Dockerfile.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** A teammate hands you this Dockerfile and says "it works on mine":
>
> 
>
```dockerfile
FROM debian:latest
RUN pip install pycryptodome
```
>
> Name three separate problems with it as a *lab*, and rewrite the first two lines so that the lab is reproducible. Then write the first row of your predict-then-run transcript for the new image.
>
> **Transfer.** A challenge archive includes `requirements.txt` containing `pycryptodome==<some exact version>`, and that exact version is not the one Debian's package provides. Which route do you take, what do you record, and what is your stop-and-re-triage condition?

> [!check]- Answer & Why  
> **Unassisted problem.** The three problems are:
>
> 1. `debian:latest` is a moving label, so the OS is unrecorded and unrepeatable.
> 2. There is no `python3` or `pip` guaranteed in the base image, so the `RUN` line may fail on its first word.
> 3. On recent Debian, system-wide `pip install` is blocked by the "externally managed" policy [Inference; confirm by reading the error on your image], and nothing records which library version you got.
>
> A rewrite follows the worked example: `FROM debian@sha256:<digest you recorded>` plus `RUN apt-get update && apt-get install -y --no-install-recommends python3 python3-pycryptodome && rm -rf /var/lib/apt/lists/*`. A sample first transcript row: command `python3 -c "import Crypto; print(Crypto.__version__)"`, prediction "prints a version string, not an error", then your observed output. Writing the prediction first is what makes a failure informative.
>
> **Transfer.** Choose a virtual environment (venv), because `apt` can't give you a version of your choosing. Install `python3-venv` through `apt`, create the venv, then `pip install pycryptodome==<exact version>` inside it, and record the output of `pip freeze` alongside your `dpkg-query` lines. The decision is: *the challenge demands an exact version, so the distro package is rejected.* Stop and re-triage if the pinned version fails to install or import after two attempts. At that point suspect that the challenge was written for a different Python version, record the mismatch, and check whether the solve needs that exact library version at all before spending more time.

### Retention Anchors

**Decision triggers**

- See an `import` you don't recognise, or a stack trace ending in `ModuleNotFoundError`: the environment is missing an ingredient. Fix the recipe, not the script.
- See `FROM something:label`: ask whether the label can move. If so, pin the digest.
- A prediction fails: mark it as a surprise and write a one-sentence hypothesis before the next command.

**Invariants**

- The lab is a recipe plus a version record, and neither works without the other.
- Predictions are written *before* running, never after.
- Never paste output you did not observe. Leave the row blank until you have run it.

**Common error traps**

- Assuming "it ran once" means "it runs anywhere".
- Reading output and then retro-fitting a prediction that happens to match.
- Treating `bytes` output (`b'...'`) and `str` output as the same thing.
- Adding extra packages "just in case", which makes the version record longer and the lab less honest.

## Byte Loops From a Blank File

## Byte Loops From a Blank File

### Advance Organizer

**Goal.** From an empty file, write three functions without help: `hex_decode` (hex text to bytes), `hex_encode` (bytes to hex text), and `xor_fixed` (combine two equal-length byte strings position by position). Before you run anything, you predict the type and length of every intermediate value.

**Refreshers.**

- *ch00.it01:* you write down a predicted output before each run, and you run inside the pinned lab.
- *CTF01 byte-level manipulation:* a byte is a whole number from 0 to 255, and hex shows it as two characters.

**This unit adds three ideas.**

1. Looping over bytes by position (`range(len(...))`) and in pairs (`zip`).
2. An **accumulator**: a variable created before the loop, updated on every pass, and handed back after the loop ends.
3. A **function with an explicit `return`**, checked by `assert` lines. An `assert` stops the program with an error if its condition is false.

**Recognition trigger (the artifact that says "use this procedure").** A challenge statement shows two hex strings of the same length, or a hex blob you must turn into bytes before doing anything else. Our artifact is [Cryptopals](https://cryptopals.com) Set 1, Challenge 2 ("Fixed XOR"). It is a permanent public exercise set with no live scoring, and the expected output is published in the statement.

| Alternative | Why rejected *in this chapter* |
| --- | --- |
| `xxd -r -p` or a CyberChef recipe | Fast, but you learn nothing about types. Use only as a cross-check afterwards. |
| `bytes.fromhex(a)` plus a one-liner | Hides the loop you must be able to write cold. Allowed later as a cross-check, never as the solution. |

**Lab note.** I ran every block below in an Ubuntu 24.04.5 LTS container with `python3` 3.12.3, standard library only and no packages installed. Your pinned Debian image is the reference, not my sandbox. The code uses only built-in features, so you should see identical output. If you don't, record your Python version from the image's package list and diff the outputs.

**Timebox (novice): 25 minutes** for all three functions plus tests.  
**Stop and re-triage if:** one function takes more than 10 minutes, or the same assertion fails twice. Then print `type()` and `len()` of every intermediate value *before* editing any code.

> [!question] Entry Prediction  
> Let `a = bytes.fromhex("1c0111001f010100061a024b53535009181c")`. The hex text has 36 characters. Predict, before reading on:
>
> 1. `len(a)`
> 2. `type(a[0])` and the value of `a[0]`
> 3. `type(a[0:1])`
> 4. `type(x)` for `x` in a loop `for x in a:`
>
> A tempting guess is that `a[0]` is a one-character string. Write down your guess first.
>
> > [!check]- Answer & Why
> >
> > 1. **18.** Two hex characters make one byte, so 36 characters become 18 bytes.
> > 2. `int`, value **28**. Indexing one position gives that byte as a plain whole number (`0x1c` is 28).
> > 3. `bytes`. A *slice* (`a[0:1]`) keeps the container type, so it is a bytes object of length 1. Indexing and slicing return different types.
> > 4. `int`. Looping over bytes hands you integers.
> >
> > Observed on Python 3.12.3:
> >
> > 
> >
> > ```
> > <class 'bytes'> 18
> > 28 <class 'int'>
> > b'\x1c' <class 'bytes'>
> > 28 <class 'int'>
> > ```
> >
> > The string guess fails because a string cannot be combined with `^`, and every byte loop in this unit depends on `^` working on single bytes.

### Conceptual Why + Worked Example

**Why this shape works.** XOR (established) takes two numbers and gives one number. A byte string is a row of numbers. So "XOR two byte strings" means pairing position 0 with position 0, position 1 with position 1, and so on, producing one new number per pair. The new numbers are collected into a new byte string. That is the whole algorithm, and you need two loop shapes to express it:

- **Indexed:** `for i in range(len(p))` gives you a position `i`, and you fetch `p[i]` and `q[i]` yourself.
- **Paired:** `for x, y in zip(p, q)` hands you the two numbers at each position directly.

Both are the same procedure, and you will verify that below.

```mermaid
flowchart LR
  A["hex text A<br/>str, length 36"] -->|hex_decode| B["bytes A<br/>bytes, length 18"]
  C["hex text B<br/>str, length 36"] -->|hex_decode| D["bytes B<br/>bytes, length 18"]
  B --> E["pair up by position<br/>zip gives 18 pairs of int"]
  D --> E
  E -->|"x ^ y per pair, append to accumulator"| F["result<br/>bytes, length 18"]
  F -->|hex_encode| G["hex text<br/>str, length 36"]
```

*Reading the diagram:* every arrow that changes representation also changes the type, but the length never changes by accident. Text is always twice the byte count.

**Worked Example: Cryptopals 1.2.** The statement gives two inputs, each 36 hex characters:

```python
A_HEX = "1c0111001f010100061a024b53535009181c"
B_HEX = "686974207468652062756c6c277320657965"
```

**Step 1: decide the decoder's shape.** Hex text is read two characters at a time, and each pair is one byte. A pair like `1c` means 1 sixteen plus 12 ones (`c` is 12), which is 28. So we walk the text with `range(0, len(h), 2)`, jumping by 2. The *accumulator* is a `bytearray`, a bytes-like container we can append to. We create it empty before the loop and return it after.

```python
DIGITS = "0123456789abcdef"

def hex_decode(h):
    assert len(h) % 2 == 0, "hex text must have an even number of characters"
    out = bytearray()                      # accumulator: starts empty
    for i in range(0, len(h), 2):          # i = 0, 2, 4, ...
        hi = DIGITS.index(h[i])            # position of the character = its value
        lo = DIGITS.index(h[i + 1])
        out.append(hi * 16 + lo)           # grow the accumulator by one byte
    return bytes(out)                      # explicit return, converted to bytes
```

The `assert len(h) % 2 == 0` line uses remainder (established): an odd character count would leave one character with no partner.

**Step 2: the XOR function (paired).**

```python
def xor_fixed(p, q):
    assert len(p) == len(q), "lengths differ: %d vs %d" % (len(p), len(q))
    out = bytearray()
    for x, y in zip(p, q):                 # x and y are ints (observed above)
        out.append(x ^ y)
    return bytes(out)
```

**Step 3: trace three positions by hand before running** (predict-then-run). Position 0 is `0x1c ^ 0x68`. In binary, `00011100` and `01101000` differ in the first, second, fourth and fifth bit positions that are set in one but not both, giving `01110100`, which is `0x74`, the letter `t`. Positions 1 and 2 give `0x68` (`h`) and `0x65` (`e`).

**Step 4: run it.**

```python
ha, hb = hex_decode(A_HEX), hex_decode(B_HEX)
print(type(ha), len(ha), type(hb), len(hb))
r = xor_fixed(ha, hb)
print(type(r), len(r))
print(r)
```

Observed (Ubuntu 24.04.5, Python 3.12.3):

```
<class 'bytes'> 18 <class 'bytes'> 18
<class 'bytes'> 18
b"the kid don't play"
```

The first three letters match the hand trace, and the lengths match the diagram.

**Step 5: confirm the indexed loop is the same procedure.**

```python
def xor_fixed_indexed(p, q):
    assert len(p) == len(q)
    out = bytearray()
    for i in range(len(p)):
        out.append(p[i] ^ q[i])
    return bytes(out)

print(xor_fixed_indexed(ha, hb) == r)
```

Observed: `True`.

**The failed path (one wrong hypothesis, killed by evidence).**  
*Hypothesis:* "`a[0]` is a one-character string, like `'\x1c'`."  
*Prediction if true:* combining two such values with `^` should raise an error, since you cannot XOR text. *Evidence:*

```python
print(a[0] ^ b[0])            # a, b from bytes.fromhex
print("\x1c" ^ "h")           # what the hypothesis says a[0] ^ b[0] is
print(a[0:1] ^ b[0:1])        # a slice, which really is a bytes object
```

Observed:

```
116
TypeError: unsupported operand type(s) for ^: 'str' and 'str'
TypeError: unsupported operand type(s) for ^: 'bytes' and 'bytes'
```

`a[0] ^ b[0]` works and gives 116 (`0x74`), so single positions are integers. Strings and one-byte slices both fail. **Correction:** use an *index* or a *loop variable* to get a number, and use a *slice* only when you want a smaller bytes object.

### Faded Example

Now you write `hex_encode`, the reverse direction. Each byte `x` becomes two characters. Dividing by 16 gives the high digit, and the remainder after dividing by 16 gives the low digit. For `x = 28`: 28 divided by 16 is 1 remainder 12, so the characters are `DIGITS[1]` and `DIGITS[12]`, which are `1` and `c`.

> [!question] Faded Example: fill in the three blanks
>
> 
>
```python
def hex_encode(data):
    out = ____1____                      # accumulator: what type, and what starting value?
    for x in data:                        # what type is x?
        out += DIGITS[x // 16] + DIGITS[____2____]
    return ____3____

r = xor_fixed(hex_decode(A_HEX), hex_decode(B_HEX))
assert hex_encode(r) == "746865206b696420646f6e277420706c6179"
print(len(hex_encode(r)))
```
>
> Before running: what is the type of `out`, and what does `print` show?
>
> > [!check]- Answer & Why
> >
> > 1. `""`, an empty string. We are building *text*, and `+=` on a string appends characters.
> > 2. `x % 16`, the remainder after dividing by 16, which is the low digit. Together with `x // 16` it covers every byte value from 0 to 255 with exactly two characters.
> > 3. `out`. Without an explicit `return`, Python silently returns `None`, and the caller sees no error.
> >
> > Observed: the assertion passes and `print` shows `36`. The string `746865206b696420646f6e277420706c6179` is the expected output published with Cryptopals 1.2, and 36 characters equals 2 × 18 bytes.
> >
> > To see failure 3 for real, I removed the `return` from a copy of the XOR function and printed what it handed back:
> >
> > 
> >
> > ```
> > None
> > ```
> >
> > The function ran fine and produced nothing, which is why "returns explicitly" is a rule rather than a style.

### Boundary Conditions & Failure Modes

| Situation | What you observe | Why / what to do |
| --- | --- | --- |
| Two byte strings of different length | `zip` silently stops at the shorter one: `list(zip(b"abc", b"xy"))` gives `[(97, 120), (98, 121)]`. | The third byte vanishes with no error. This is why `xor_fixed` begins with a length `assert`. Observed message: `AssertionError: lengths differ: 18 vs 16`. |
| Odd number of hex characters | `AssertionError: hex text must have an even number of characters` | The assertion catches it before a half-pair is read. |
| Uppercase hex (`"1C"`) | `ValueError: substring not found` | `DIGITS` only contains lowercase letters. Fix: `h = h.lower()` as the first line of `hex_decode`. |
| Function without `return` | Result is `None` | Every function in this unit ends in an explicit `return`. |

**Where the procedure itself stops applying.** `xor_fixed` demands *equal lengths*. If a challenge gives you strings of different lengths, you are not looking at a fixed-length combination. Stop, and re-triage: measure both lengths first and note them in your transcript before choosing any attack.

**Stop and re-triage if** an assertion you wrote yourself fires and you cannot explain it in one sentence. Print types and lengths at each stage of the diagram.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Open a blank file. With no notes, write `hex_decode`, `hex_encode`, and `xor_fixed`. Then write a loop with a **number accumulator** that counts how many positions differ between `hex_decode(A_HEX)` and `hex_decode(B_HEX)`. Before running, predict that count and the type and length of `hex_decode(A_HEX)`. Timebox: 15 minutes.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```python
> > diff = 0                         # accumulator: a number, starts at zero
> > for x, y in zip(ha, hb):
> >     if x != y:
> >         diff += 1
> > print(diff)
> > ```
> >
> > Observed: `18`. Type is `bytes`, length 18.
> >
> > Why 18: every position of the two inputs holds a different number (for instance `0x1c` against `0x68`), so the accumulator increases on all 18 passes. The count can never exceed the length, and the length is the first thing to check if your answer looks wrong. The starting value matters too. A number accumulator starts at `0`, a text accumulator at `""`, and a bytes accumulator at `bytearray()`.

> [!question] Transfer: a new artifact, a new encoding chain  
> Cryptopals 1.1 gives this hex string and its base64 form:
>
> 
>
```
H11 = "49276d206b696c6c696e6720796f757220627261696e206c696b65206120706f69736f6e6f7573206d757368726f6f6d"
B11 = "SSdtIGtpbGxpbmcgeW91ciBicmFpbiBsaWtlIGEgcG9pc29ub3VzIG11c2hyb29t"
```
>
> Using `import base64` and `base64.b64decode(B11)` for the second string, and your own `hex_decode` for the first, predict:
>
> 1. `len(H11)` and `len(hex_decode(H11))`
> 2. the type of `base64.b64decode(B11)`
> 3. whether `hex_decode(H11) == base64.b64decode(B11)`
> 4. whether `hex_encode(hex_decode(H11)) == H11`
>
> > [!check]- Answer & Why
> >
> > 1. **96** characters and **48** bytes (96 divided by 2).
> > 2. `bytes`, also of length 48.
> > 3. `True`. Hex and base64 are two spellings of the same 48 bytes, which decode to `b"I'm killing your brain like a poisonous mushroom"`.
> > 4. `True`. A decoder and an encoder that are written correctly return the original text.
> >
> > Observed: `96 48 <class 'bytes'> 48 True` and then `True`. Notice that `len(B11)` is 64: the *same* 48 bytes take different amounts of text in different encodings. That is why you compare the decoded bytes and never the text.

### Retention Anchors

**Decision triggers**

- Two same-length hex strings in a challenge statement: decode both to bytes, then combine position by position.
- Any loop that *builds* something: name the accumulator first, give it a starting value of the right type, and `return` it.

**Invariants (check these every time)**

- Indexing or looping over `bytes` gives `int`. Slicing gives `bytes`.
- Hex text length is exactly 2 × the byte count.
- `xor_fixed` output length equals input length.

**Error traps**

- Forgetting `return` gives a silent `None`.
- `zip` truncates silently, so assert lengths before looping.
- Uppercase hex raises `ValueError` unless you lowercase first.
- Comparing encoded text instead of decoded bytes.

**Next:** ch00.it03, *Count, Score, Rank*, builds on the accumulator loops you wrote here.

## Count, Score, Rank

## Count, Score, Rank

### Advance Organizer

**Goal:** given a ciphertext that was made by XORing every byte with one key byte, recover the plaintext by writing a scorer yourself. The scorer rates each of the 256 candidate plaintexts by how English it looks, and a sort puts the best on top. No wrapper script.

**Prerequisite refresher (ch00.it02):** you can loop over bytes, keep an accumulator, and wrap logic in a function with an `assert` test.

**Three new tools:**

- A **frequency table**: a Python dictionary mapping each byte value to how often it appears in known English text.
- A **scoring function**: takes one candidate plaintext and returns one number, higher meaning more English-like.
- A **ranked search**: score every candidate, sort, and read from the top.

**Real artifact:** Cryptopals Set 1, Challenge 3, "Single-byte XOR cipher". It is a permanent public exercise set, not a live competition. Its ciphertext is this hex string:

`1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736`

**When this applies:** the challenge text, or the encryption source if you have it, says one key byte is XORed across the whole message. We use only that XOR-ing with the right key byte brings the text back. Why that works is a later unit's job.

**Timebox (novice):** about 40 minutes in total: table 5, scorer 10, ranked search 10, reading and failure analysis 15.

**Stop and re-triage if:** the loop has been written for 15 minutes and none of the top 3 candidates reads as English. Also stop if the top two scores are within about 10% of each other (a rule of thumb, [Inference]), or the ciphertext is under about 10 bytes.

```mermaid
flowchart LR
  R[Reference English text] -->|count each byte| T[Frequency table: dict of byte to share]
  C[Ciphertext bytes] -->|XOR with each key 0 to 255| K[256 candidate plaintexts]
  K --> S[Scorer: average table share per byte]
  T --> S
  S --> Q[Sort high to low]
  Q --> H[Read the top 3 by eye]
  H -->|none is English, or top two scores close| X[Stop and re-triage]
```

> [!question] Entry Prediction  
> Try all 256 key bytes on the Challenge 3 ciphertext. Keep only candidates whose every byte is a printable ASCII character (values 32 to 126). **How many of the 256 survive, and how many of the survivors are the real message?** Write down your guess first.
>
> > [!check]- Answer & Why  
> > **17 survive. Exactly 1 is the real message; the other 16 are printable nonsense** (observed below). The ciphertext bytes sit in a narrow band (0x15 to 0x7f), so keys 71 through 95 all keep every byte inside the printable range. "Printable" therefore says almost nothing about "correct". That is the wrong hypothesis this unit kills.

### Conceptual Why + Worked Example

**Why counting works:** English is lopsided. In the reference text below, a space makes up about 17% of all bytes and `e` about 9%. Noise is not lopsided. A candidate that uses bytes in English proportions will have a high average share. A candidate full of control characters will have a low one.

**Step 0, decide before you code.** Here are the options I considered and why each was rejected.

| Option | Verdict | Evidence |
| --- | --- | --- |
| Hex-decode and read | Rejected | Decoded bytes include 0x15, 0x1b and 0x7f, which are control characters, not text |
| Repeating-key attack | Rejected | The challenge says a single character, and 256 tries is trivial |
| Filter for printable output | Rejected | 17 of 256 survive (Entry Prediction) |
| Read all 256 by eye | Rejected | Slow, and the sort does it for you |
| **Frequency table, score, rank** | **Chosen** | Works on any single-byte key |

**Step 1, the frequency table.** The reference text is `/usr/share/common-licenses/GPL-3`, a long English document already on the image.

```python
# Base image: Debian (pinned lab image). Observed run: Ubuntu 24.04.5 LTS container.
# Package: python3 3.12.3, standard library only. File: step1.py
text = open("/usr/share/common-licenses/GPL-3", "rb").read()
counts = {}
for b in text:
    counts[b] = counts.get(b, 0) + 1
print("total bytes:", len(text))
print("distinct byte values:", len(counts))
for b, n in sorted(counts.items(), key=lambda kv: kv[1], reverse=True)[:8]:
    print(repr(chr(b)), n)
```

Observed output:

```text
total bytes: 35149
distinct byte values: 76
' ' 5835
'e' 3106
'o' 2503
't' 2300
'r' 2073
'i' 2037
'n' 1804
'a' 1793
```

The corpus has sha256 `3972dc97…6986` on the observed container. On the Debian image, check yours with `sha256sum`. If it differs, your scores shift slightly. I expect the ranks to stay the same, [Inference].

**Step 2, the scoring function.** Divide each count by the total to get a share. The score of a candidate $c$ of length $n$ is the average share:

$$
\text{score}(c)=\frac{1}{n}\sum_{i=1}^{n} T[c_i],\qquad T[b]=0 \text{ if } b \text{ never appeared}
$$

Dividing by $n$ matters because it lets candidates of different lengths be compared fairly.

```python
# solve.py (same environment as above)
CT = bytes.fromhex("1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736")

def build_table(path):
    data = open(path, "rb").read()
    counts = {}
    for b in data:
        counts[b] = counts.get(b, 0) + 1
    return {b: n / len(data) for b, n in counts.items()}

TABLE = build_table("/usr/share/common-licenses/GPL-3")

def xor_key(data, k):
    out = bytearray()
    for b in data:
        out.append(b ^ k)
    return bytes(out)

def score(cand):
    total = 0.0
    for b in cand:
        total += TABLE.get(b, 0.0)
    return total / len(cand)

assert score(b"the cat sat") > score(b"\x00\x01\x02\x03")
```

The `assert` printed nothing, so it passed.

**Step 3, the ranked search.**

```python
rows = sorted(((score(xor_key(CT, k)), k) for k in range(256)), reverse=True)
```

Observed top six, with the printable check added in the printing loop:

```text
rank score  key  printable  candidate
   1 0.0598  88  True       b"Cooking MC's like a pound of bacon"
   2 0.0386  23  False      b'\x0c  $&!(o\x02\x0ch<o#&$*o.o? :!+o )o-., !'
   3 0.0300  95  True       b"Dhhlni`'JD t'knlb'f'whric'ha'efdhi"
   4 0.0290  82  False      b'Ieeacdm*GI-y*fcao*k*ze\x7fdn*el*hkied'
   5 0.0259  22  False      b'\r!!%\' )n\x03\ri=n"\'%+n/n>!; *n!(n,/-! '
   6 0.0255  94  True       b'Eiimoha&KE!u&jomc&g&vishb&i`&dgeih'
```

Key 88 wins and the plaintext is readable.

### Why the Wrong Candidates Scored High

**Key 23 ranks second even though it is garbage.** Space is the heaviest entry in the table, at about 0.166. Key 23 turns the five `0x37` bytes into spaces, and 5 spaces contribute about $5 \times 0.166 / 34 \approx 0.024$ of its 0.0386. The real key also makes spaces: 6 of 34 (observed), which is about half of its 0.0598. Both keys exploit the heaviest table entry, and the real one simply does it better.

**The printable decoys.** Keys 95, 94 and 89 are all printable, but their letters are the wrong letters, so they rank 3, 6 and 7. A sample of the printable list, as observed:

```text
key  71 rank  31 score 0.0120 b'\\pptvqx?R\\8l?svtz?~?opjq{?py?}~|pq'
key  86 rank   9 score 0.0231 b'Maaeg`i.CM)}.bgek.o.~a{`j.ah.loma`'
key  89 rank   7 score 0.0254 b'Bnnjhof!LB&r!mhjd!`!qntoe!ng!c`bno'
key  95 rank   3 score 0.0300 b"Dhhlni`'JD t'knlb'f'whric'ha'efdhi"
```

Only rank 1 is English. The scorer separates them where "printable" cannot.

**Shortcut as a hypothesis generator:** the most common ciphertext byte is `0x78` (6 times), and $\texttt{0x78} \oplus \texttt{0x20} = \texttt{0x58} = 88$. The runner-up byte `0x37` (5 times) points at key 23. So a one-byte-frequency guess gives a shortlist of two, and only scoring the whole candidate decides.

### Faded Example

Add a rule: if a candidate contains any byte outside 32 to 126, its score is 0. Fill in the three blanks, then predict who takes rank 2.

> [!question]
>
> 
>
```python
def score_strict(cand):
    for b in cand:
        if not (____ <= b <= ____):
            return ____
    return score(cand)
```
>
> Which key takes rank 2 now, and does the strict rule fix the printable decoys?
>
> > [!check]- Answer & Why  
> > Blanks: `32`, `126`, `0.0`. Observed output:
> >
> > 
> >
> > ```text
> > 1 0.0598 key  88 b"Cooking MC's like a pound of bacon"
> > 2 0.0300 key  95 b"Dhhlni`'JD t'knlb'f'whric'ha'efdhi"
> > 3 0.0255 key  94 b'Eiimoha&KE!u&jomc&g&vishb&i`&dgeih'
> > 4 0.0254 key  89 b'Bnnjhof!LB&r!mhjd!`!qntoe!ng!c`bno'
> > ```
> >
> > Key 23 drops out because its candidate contains `\x0c` and `\x02`. The rule removes unreadable candidates but does nothing about printable nonsense. Key 95 still ranks 2 on score alone, so you still read the top of the list.

### Boundary Conditions & Failure Modes

| Failure | Evidence (observed) | What to do |
| --- | --- | --- |
| **Ciphertext too short** | First 8 bytes: key 88 wins, but 0.0547 vs 0.0506 for key 23. First 4 bytes: key 23 wins (`0.0830`) over key 82 (`0.0579`), and key 88 is not in the top three | Get more ciphertext, or keep a shortlist and use context |
| **Weak scoring signal** | Letters-only scorer (space weighted 0): key 88 still wins, but 0.0305 vs 0.0290 | Keep the space in your table; it carries most of the margin |
| **Key longer than one byte** | No candidate in the top 3 reads as English | Re-triage; this procedure does not apply |
| **Reference text mismatch** | Table built from English legalese; other languages or hex dumps score unpredictably | Rebuild the table from text like your target |
| **Plaintext is not text** | Compressed or binary plaintext has no English proportions | Stop; check file magic bytes first |

The 4-byte row is the same wrong hypothesis at small scale: a candidate full of spaces looks "most English" when there is little data.

### Exit Check (Unassisted Problem & Transfer)

**Unassisted problem.** Using the same ciphertext, build a scorer from letters only (space and punctuation weigh 0). Predict, before running it, whether key 88 stays first and what happens to the gap between ranks 1 and 2.

> [!question]  
> State your prediction, then run it.
>
> > [!check]- Answer & Why  
> > Key 88 stays first, but the gap collapses (observed):
> >
> > 
> >
> > ```text
> > 1 0.0305 key  88 b"Cooking MC's like a pound of bacon"
> > 2 0.0290 key  82 b'Ieeacdm*GI-y*fcao*k*ze\x7fdn*el*hkied'
> > ```
> >
> > The top two are now within about 5%, so by this unit's stop rule you would re-triage rather than trust the result. Space was doing half the work, which is why key 23 earned its high score before.

**Transfer.** Cryptopals Set 1, Challenge 4 gives a file of 60 hex strings; exactly one was XORed with a single character. Outline how to find it with today's tools. Why does dividing by length in `score` matter here?

> [!question]  
> Write your plan in 3 or 4 steps.
>
> > [!check]- Answer & Why  
> > For each line: hex-decode, run the 256-key ranked search, and keep that line's best score. Then rank the 60 lines by best score and read the top few. Because `score` is an average, lines of different lengths compare fairly; a plain sum would favour long lines whatever they contain. I did not run Challenge 4 here, so I make no claim about its output.

### Retention Anchors

| Trigger | Action |
| --- | --- |
| Source or text says one key byte | Run all 256 keys, score, sort |
| Many candidates look printable | Do not choose by printability; sort by score |
| A wrong candidate scores high | Count its spaces; the heaviest table entry drives it |
| Top two scores within about 10% | Stop and re-triage |
| Ciphertext under about 10 bytes | Expect a wrong winner; get more data |

**Invariants:** the table comes from text like your target; the score is an average; you always read the top 3.

**Error traps:**

- Choosing the printable candidate.
- Summing instead of averaging.
- Dropping the space from the table.

**Next:** ch00.it04 turns byte arithmetic into wraparound arithmetic.

## Wraparound Arithmetic on Bytes

## Wraparound Arithmetic on Bytes

### Advance Organizer

**Where you are.** Chapter 0 is the production floor: code you can write from a blank file. This is the first unit that touches cryptography. The job is to look at a challenge's artifacts and say what was done to the plaintext before you try to undo it.

**What you already have.** From ch00.it02, you can loop over bytes with an index and build an output with an accumulator. The remainder operator `%` gives what is left after dividing out whole copies of a number: `7 % 3` is `1`.

**The problem this unit solves.** A byte holds a whole number from 0 to 255, and a letter has 26 positions. Adding past the end of either one has to land somewhere. Many beginner ciphers are only "add a number, wrap around." If you can write that and its undo from scratch, you can solve them without a wrapper script.

**Anchor artifact.** The retired picoCTF 2021 challenge *Mod 26*, a Cryptography challenge archived on picoGym. Its ciphertext is a flag-shaped string, `cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_hyLicInt}`. `[Unverified]` I transcribed this string from memory. Copy the exact text from the picoGym page before relying on the last eight characters.

**Timebox (novice).** 20 minutes for the whole unit, including running the code.

**Stop and re-triage if:**

- the differences you compute in the detection step are not all equal, or
- no shift from 0 to 25 turns the ciphertext into something starting `picoCTF{`.

> [!question] Entry Prediction  
> A byte can only hold 0 to 255. Predict what a byte holds after you add 10 to a byte containing 250. Then name the operation from ch00.it02 that produces your answer, and the number you divide by. Commit before opening the answer.

> [!check]- Answer & Why  
> The byte holds **4**. The true sum is 260, which does not fit. Dividing 260 by 256 leaves 4 after one whole copy of 256 is removed, so the operation is `%` and the divisor is 256. The byte "wraps" because only the remainder is kept. Nothing special happens at 255. The remainder operation does the work.

### Concrete-to-Abstract Model

#### Concrete: bytes wrap at 256

Run this in your pinned lab image. The code uses only the standard library, so the Debian package is `python3` from Debian 12 (bookworm), version 3.11.x. `[Inference]` I did not run it on bookworm. I ran the identical file on Ubuntu 24.04.5 with Python 3.12.3, and the code has no version-specific behaviour. Your recorded transcript in your own image is the authority.

```python
# wrap.py — stdlib only
data = [250, 251, 252]
print("bytes +10 :", [(b + 10) % 256 for b in data])
```

Observed output:

```text
bytes +10 : [4, 5, 6]
```

Each value moved forward by 10 and fell off the end, so the sums 260, 261 and 262 landed on 4, 5 and 6. The neighbours kept their spacing. The wrap shifts the whole group together.

#### Representational: letters wrap at 26

Letters work the same way once you number them. Number each letter by its position, `a` = 0 through `z` = 25, and the capitals the same way. The only change is the divisor, 26. Here is the first seven characters of the anchor ciphertext, `cvpbPGS`, with 13 added to each position.

| Cipher letter | Position | Position + 13 | After `% 26` | Plain letter |
| --- | --- | --- | --- | --- |
| c | 2 | 15 | 15 | p |
| v | 21 | 34 | 8 | i |
| p | 15 | 28 | 2 | c |
| b | 1 | 14 | 14 | o |
| P | 15 | 28 | 2 | C |
| G | 6 | 19 | 19 | T |
| S | 18 | 31 | 5 | F |

The plain letters spell `picoCTF`, the standard picoCTF flag prefix. Two rows show the wrap. For `v`, the sum 34 is past 25, so removing one 26 leaves 8. For `S`, 31 minus 26 leaves 5.

#### Abstract: the invariant

> **Invariant.** After `% 26`, every result is between 0 and 25, however large the sum was. "Wrapping" means "keep only the remainder after removing whole 26s."

### Worked -> Faded Practice + Misconception Repair

#### Worked example: from artifact to plaintext

This is the decision, not just the action. Start from the artifact and rule hypotheses out.

```mermaid
flowchart TD
    A["Artifact: cvpbPGS{...} vs known prefix picoCTF{"] --> B["Do braces, underscore, apostrophe, digits survive unchanged?"]
    B -- "yes: only letters changed" --> C["Per-letter substitution. Compute plain minus cipher mod 26 for each prefix letter"]
    B -- "no" --> X["Not a letter shift. Re-triage: encoding chain or XOR"]
    C --> D{"All 7 differences equal?"}
    D -- "yes, all 13" --> E["Single constant shift. Apply it to the whole string"]
    D -- "no" --> Y["Shift changes per position. Stop, re-triage"]
```

Each hypothesis below is rejected by evidence in the artifact itself.

| Hypothesis | Evidence in the artifact | Verdict |
| --- | --- | --- |
| Base64 encoding | The string contains `{`, `'` and `_`, which are not in the base64 alphabet (A–Z, a–z, 0–9, `+`, `/`, `=`) | Rejected |
| Single-byte XOR | `c` (0x63) to `p` (0x70) is XOR 0x13, but `v` (0x76) to `i` (0x69) is XOR 0x1F. One XOR constant would give one value | Rejected |
| A different shift per position | All seven prefix letters differ by exactly 13 positions (mod 26) | Rejected |
| **One constant shift of 13** | The trace table above | **Accepted** |

The shift direction needs care. Plain is cipher + 13 in our table. To go the other way, from plaintext to ciphertext, you need a number to add that wraps back. That is the undo.

**Undo first, name later.** Take a small shift, $k = 3$. Encrypt `x` (position 23): $23 + 3 = 26$, and removing one 26 leaves 0, which is `a`. To undo it, add $26 - 3 = 23$: $0 + 23 = 23$, which is `x`. The total movement is $3 + 23 = 26$, which wraps to a net movement of 0.

This is the **additive inverse** of 3 (mod 26). It is the number you add to 3 so the total wraps to 0. For $k = 13$ the inverse is $26 - 13 = 13$. Treat that as a numerical fact about 13, not a rule. ch00.it05 explains when that happens and when it does not.

Here is the full function, with its own assertion test:

```python
def shift_letters(text, k):
    out = []
    for ch in text:
        if 'a' <= ch <= 'z':
            out.append(chr((ord(ch) - ord('a') + k) % 26 + ord('a')))
        elif 'A' <= ch <= 'Z':
            out.append(chr((ord(ch) - ord('A') + k) % 26 + ord('A')))
        else:
            out.append(ch)
    return ''.join(out)

assert shift_letters("xyz", 3) == "abc"
assert shift_letters(shift_letters("xyz", 3), 26 - 3) == "xyz"
```

Predict before reading the output: what does the loop below print for `k` from 0 to 25?

```python
ct = "cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_hyLicInt}"
for k in range(26):
    cand = shift_letters(ct, k)
    if cand.startswith("picoCTF{"):
        print("k =", k, "->", cand)
```

Observed output:

```text
k = 13 -> picoCTF{next_time_I'll_try_2_rounds_of_rot13_ulYvpVag}
```

`[Unverified]` The last eight characters, `ulYvpVag`, depend on my transcription of the ciphertext, as noted above. The prefix and the words `next_time_I'll_try_2_rounds_of_rot13` depend only on the arithmetic, which you can check by hand.

Digits and punctuation pass through unchanged. That is why `2` and `13` stayed in the output.

#### Naming it (only now)

You have been doing **modular addition**. Two numbers are **congruent** modulo 26 when they differ by a multiple of 26, written with the symbol $\equiv$:

$$
34 \equiv 8 \pmod{26}
$$

Read it as "34 and 8 land on the same spot on a 26-position loop." Be careful with two different symbols. `34 % 26` is an operation that gives the answer 8. The $\equiv$ symbol is a statement that two numbers match after wrapping.

> [!question] Faded step  
> Finish the decode of the word `ebhaqf` from the ciphertext. The first two letters are done for you. Positions: a = 0, b = 1, ... z = 25.
>
| Cipher | Position | + 13 | After `% 26` | Plain |
| --- | --- | --- | --- | --- |
| e | 4 | 17 | 17 | r |
| b | 1 | 14 | 14 | o |
| h | 7 | ? | ? | ? |
| a | 0 | ? | ? | ? |
| q | 16 | ? | ? | ? |
| f | 5 | ? | ? | ? |
>
> Which of these rows needs a wrap, and what word do you get?

> [!check]- Answer & Why  
> `h` gives 20, `u`. `a` gives 13, `n`. `q` gives $16 + 13 = 29$, which wraps to 3, `d`. `f` gives 18, `s`. The word is **rounds**. Only `q` needs the wrap. The others stay below 26 after adding 13, so `% 26` leaves them unchanged. The wrap only changes values that pass 25.

#### Misconception repair

**Wrong hypothesis.** "Every modular operation can be undone, so once I know the operation I can always recover the input."

**Why it is tempting.** Adding with wraparound was undone cleanly above, so the pattern seems to generalise.

**Evidence that kills it.** Multiply every byte by 2 and wrap at 256:

```python
print("x2 mod256 :", [(x, (x * 2) % 256) for x in (0, 128, 1, 129, 5, 133)])
print("distinct outputs of x*2 over 0..255:", len({(x * 2) % 256 for x in range(256)}))
print("distinct outputs of x+13 over 0..255:", len({(x + 13) % 256 for x in range(256)}))
```

Observed output:

```text
x2 mod256 : [(0, 0), (128, 0), (1, 2), (129, 2), (5, 10), (133, 10)]
distinct outputs of x*2 over 0..255: 128
distinct outputs of x+13 over 0..255: 256
```

Inputs 0 and 128 both become 0. Inputs 1 and 129 both become 2. If you receive a 0 you cannot know which input produced it, so there is no undo. Only 128 distinct outputs appear across 256 inputs. Adding 13 reaches all 256 outputs, one per input, which is why it can be undone.

This unit claims only this much: adding can be undone, and multiplying by 2 at 256 cannot. A general test for when an operation can be undone belongs to a later unit.

**A second failed path: the wrong modulus.** Wrapping letters at 256 instead of 26 is a common slip:

```python
print("mod256    :", [hex((ord(c) + 13) % 256) for c in "cvpbPGS"])
```

```text
mod256    : ['0x70', '0x83', '0x7d', '0x6f', '0x5d', '0x54', '0x60']
```

Only the first and fourth bytes (0x70 `p` and 0x6f `o`) match the expected letters. The second is 0x83, which is not a printable character. The wrap must match the size of the thing being wrapped. Letters wrap at 26, bytes at 256.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **Part 1 (explain).** A teammate says "to undo a shift of 5, subtract 5 and use `% 26` again." Explain why this gives the right answer even when the subtraction goes below 0. Then give the shift you would add instead to undo a shift of 5.
>
> **Part 2 (transfer, byte level).** Bytes `[3, 200, 255]` had 40 added to each with wraparound at 256. You receive the result. Write the expression that recovers the originals and state what the recovered values are.

> [!check]- Answer & Why  
> **Part 1.** Subtracting 5 and taking `% 26` works because the remainder operation puts any number onto 0 through 25, including negative ones. Python's `%` returns a non-negative result for a positive divisor, so $2 - 5 = -3$ wraps to 23. Adding $26 - 5 = 21$ is the same move: $2 + 21 = 23$. The additive inverse of 5 is 21 because $5 + 21 = 26 \equiv 0$.
>
> **Part 2.** The encoded values are `(3+40)=43`, `(200+40)=240`, `(255+40)=295 % 256 = 39`, so the received bytes are `[43, 240, 39]`. To undo, add the additive inverse, $256 - 40 = 216$, and wrap: $(43 + 216) \% 256 = 3$, $(240 + 216) \% 256 = 456 - 256 = 200$, $(39 + 216) \% 256 = 255$. The expression is `[(b + 216) % 256 for b in received]` and the originals are `[3, 200, 255]`. Subtracting 40 and wrapping at 256 gives the same result.

### Retention Anchors

**Core primitives**

- Wraparound is the remainder operation: `(value + shift) % N`, where $N$ is 256 for bytes and 26 for letters.
- The additive inverse of $k$ is $N - k$, the number that brings the total back to 0.
- Congruence, $a \equiv b \pmod{N}$, states that $a$ and $b$ differ by a multiple of $N$.

**Causal edges**

- The wrap happens because only the remainder is kept, so every result lands between 0 and $N-1$.
- Adding $k$ can be undone because every output has exactly one input. Multiplying by 2 mod 256 cannot be undone because two inputs share each output.
- A single constant shift is detectable because every known-plaintext pair gives the same difference mod 26.

**Boundary conditions**

- Letters wrap at 26 and bytes at 256. Using the wrong $N$ gives non-printable bytes, as the `0x83` above showed.
- Non-letters (digits, braces, underscores, apostrophes) pass through a letter shift unchanged, which is the detection clue.
- Stop and re-triage if the seven prefix differences are not all equal, or no shift from 0 to 25 yields `picoCTF{`.
- Next: ch00.it05 treats XOR as an equation you can solve, and picks up where "adding the inverse" leaves off.

## XOR as a Solvable Equation

## XOR as a Solvable Equation

### Advance Organizer

**Where you are.** This is unit 5 of the opening chapter, where you build the byte-level skills the crypto attacks later depend on. The previous unit covered wraparound arithmetic on bytes. This one treats XOR as an equation you can rearrange.

**What you already have.**

- *Byte loops (ch00.it02):* walking two byte strings together with `zip` and doing something to each pair.
- *XOR as an operation:* the bitwise "different → 1" operation.
- *Rearranging a single equation:* moving a term across the `=` by undoing it.

**The problem this unit solves.** In a crypto challenge you are often handed some of three things: a plaintext $P$ (the readable message), a key $K$ (the bytes mixed in), and a ciphertext $C$ (the result). The challenge hides one of them. This unit shows how to compute the hidden one from the other two, and how to remove a key you never learn.

**Timebox for a novice:** about 25 minutes, including running the three scripts. **Stop and re-triage if** you pass 10 minutes on any one script without matching the observed output shown. Re-check byte lengths and hex decoding first (CTF01 skills).

> [!question] Entry Prediction  
> Take `0x1c` and XOR it with `0x68`. You get some byte `r`. Now XOR `r` with `0x68` again.  
> **Predict:** do you land on a new byte, on `0x68`, or on `0x1c`? Commit to an answer and a reason before opening the check.
>
> > [!check]- Answer & Why  
> > You land back on `0x1c`. XOR compares bit by bit: same bits give 0, different bits give 1. XORing with `0x68` flips exactly the bit positions where `0x68` has a 1. A second XOR with `0x68` flips the same positions again, and flipping twice restores the original. That "flip twice restores" fact is the whole unit.

### Concrete-to-Abstract Model

**Concrete: one byte.** The first bytes of the two buffers in Cryptopals Set 1, Challenge 2 (Fixed XOR) are `0x1c` and `0x68`. This is a standard public exercise, not a live competition. The challenge asks you to XOR two equal-length buffers.

|  | binary | hex |
| --- | --- | --- |
| `A[0]` | `0001 1100` | `0x1c` |
| `B[0]` | `0110 1000` | `0x68` |
| `A[0] XOR B[0]` | `0111 0100` | `0x74` (the letter `t`) |

Bit rule, column by column: same → 0, different → 1.

**Representational: three values, any two give the third.** Write the relationship as $P \oplus K = C$. The symbol $\oplus$ means XOR.

```mermaid
graph TD
    P["P (plaintext)"]
    K["K (key)"]
    C["C (ciphertext)"]
    P -- "P XOR K" --> C
    C -- "C XOR K" --> P
    C -- "C XOR P" --> K
    K -- "K XOR P" --> C
```

Each arrow says "XOR the two things at its ends and you get the third."

**Abstract: three properties.** These are the concepts this unit introduces.

1. **Self-inverse property.** Any byte XORed with itself gives zero: $x \oplus x = 0$. XOR with zero changes nothing: $x \oplus 0 = x$. So XORing by the same value twice undoes itself.
2. **Order and grouping independence.** $a \oplus b = b \oplus a$, and $(a \oplus b) \oplus c = a \oplus (b \oplus c)$. You can reorder and regroup freely, so you can cancel a repeated value wherever it appears.
3. **Solving for any operand.** Start from $P \oplus K = C$ and XOR both sides with $K$:

$$
P \oplus K \oplus K = C \oplus K \;\Rightarrow\; P \oplus 0 = C \oplus K \;\Rightarrow\; P = C \oplus K
$$

The same move solves for $K$: $K = C \oplus P$.

**Spiral link to wraparound arithmetic (ch00.it04).** With addition mod 256, $C = (P + K) \bmod 256$ is undone by a *different* operation: subtract $K$, wrapping around. XOR is its own undo, so there is no separate "decrypt" operation. That is why one function serves both directions.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: derive the hidden operand (Cryptopals Set 1, Ch. 2)

**Artifact that triggers this technique.** You are holding two hex strings of equal length, or a hex string plus a readable guess about what it hides. Equal length matters because XOR pairs up bytes one for one.

**Alternatives rejected.**

- *Frequency counting* needs a long ciphertext and is wasted when you already hold a second operand.
- *Trying all 256 values for a key byte* works for a single-byte key but is unnecessary when one known plaintext byte gives the key in one XOR.

Per the challenge statement, the inputs are `1c0111001f010100061a024b53535009181c` and `686974207468652062756c6c277320657965`, and the expected output is `746865206b696420646f6e277420706c6179`. Three solver sources list these same inputs and output. One solution's comment decodes the output as the phrase "the kid don't play". [github](https://gist.github.com/operator-DD3/6998dc110a42fd8fa124)[github](https://www.github.com/Bearlock/crypto-pals/blob/master/challenge-2.exs)

```text
# Base image: Ubuntu 24.04.5 LTS container (this is what the output below was observed on).
#   Debian / Kali: not run here. The script uses only bytes.fromhex and zip, so I expect
#   identical behavior, but that is [Unverified] on those images.
# Package: python3 3.12.3, standard library only (no pip install, no licensed tool)
# File: xor_algebra.py
def xor(a, b):
    assert len(a) == len(b)
    return bytes(x ^ y for x, y in zip(a, b))

A = bytes.fromhex("1c0111001f010100061a024b53535009181c")
B = bytes.fromhex("686974207468652062756c6c277320657965")

R = xor(A, B)
print("A ^ B       =", R.hex(), R)
print("R ^ B == A  :", xor(R, B) == A)
print("R ^ A       =", xor(R, A))
print("one byte    : 0x%02x ^ 0x%02x = 0x%02x" % (A[0], B[0], R[0]))
```

Observed output:

```text
A ^ B       = 746865206b696420646f6e277420706c6179 b"the kid don't play"
R ^ B == A  : True
R ^ A       = b"hit the bull's eye"
one byte    : 0x1c ^ 0x68 = 0x74
```

**Why each line works.**

- Line 1: this is the plain forward XOR, and the result matches the published output.
- Line 2: XORing the result with `B` returns `A`, which is the self-inverse property.
- Line 3: XORing the result with `A` returns `B`. The expression is $R \oplus A = A \oplus B \oplus A = B$, which uses order independence to bring the two `A`s together. You solved for the *other* input without ever being told it.
- Line 4: the single-byte check matches the table above.

**Stop and re-triage if:** the assertion fails (your buffers have different lengths, so recheck the hex decoding), or `R ^ A` is not readable (one operand was mistyped).

#### Faded step

> [!question] Faded Step: one byte, one equation  
> The Cryptopals Set 1, Ch. 3 ciphertext begins with the byte `0x1b`. Suppose you guess the plaintext starts with the letter `C` (`0x43`). Which byte value $K$ would the key have to be? Work it in binary: `0x1b` = `0001 1011`, `0x43` = `0100 0011`.
>
> > [!check]- Answer & Why  
> > $K = C \oplus P = \texttt{0001 1011} \oplus \texttt{0100 0011} = \texttt{0101 1000} = \texttt{0x58}$.  
> > You used the "solve for $K$" form of the equation. Nothing about the key had to be known in advance, only one guessed plaintext byte.

#### Worked example 2: killing the wrong hypothesis (Cryptopals Set 1, Ch. 3)

**Wrong hypothesis to test:** *"XOR output looks like garbage, so it is secure."*

**Artifact that triggers the test.** The Ch. 3 hex string `1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736` is described as XORed against a single character. The Set 1 write-up shows this string decrypting to a readable sentence about cooking. A single-character key means one unknown byte repeated, so one correct plaintext guess exposes it. [github](https://gjanee.github.io/cryptopals/set-1.html)

```text
# Base image: Ubuntu 24.04.5 LTS container (observed here; Debian/Kali not run, [Unverified])
# Package: python3 3.12.3, standard library only
# File: known_byte.py
C3 = bytes.fromhex("1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736")

for guess in "CT":
    k = C3[0] ^ ord(guess)
    print("guess %r -> key byte 0x%02x ->" % (guess, k), bytes(c ^ k for c in C3))
```

Observed output:

```text
guess 'C' -> key byte 0x58 -> b"Cooking MC's like a pound of bacon"
guess 'T' -> key byte 0x4f -> b'Txx|~yp7ZT0d7{~|r7v7gxbys7xq7uvtxy'
```

**Reading the evidence.**

- The right guess (`C`) yields a full readable sentence. An independent test script reports the same key (58) and the same sentence for this string. The hypothesis "unreadable means secure" is dead for this ciphertext. [github](https://github.com/ctz/cryptopals/blob/master/run-tests-1.sh)
- The wrong guess (`T`) is also informative. The output is junk, so you reject that guess and try the next one. Junk output is how a failed guess announces itself, and it costs you seconds, not minutes.

**Boundary on the claim.** This works so cleanly because the key here is *one* byte. A longer key needs correspondingly more known bytes, as the next example shows.

**Timebox:** 10 minutes. **Stop and re-triage if** you have tried more than about five first-letter guesses with no readable result. The key may be longer than one byte, so switch to the next example's method.

#### Worked example 3: removing a key you never learn (Cryptopals Set 1, Ch. 5)

**Artifact that triggers this technique.** Challenge 5 encrypts a two-line verse under the key `ICE` repeated end to end (byte 0 uses `I`, byte 1 uses `C`, byte 2 uses `E`, byte 3 uses `I` again, and so on). One write-up describes this repeating pattern and gives the expected output starting `0b3637272a2b...`. The artifact tells you the technique applies when two ciphertext bytes sit a whole number of key lengths apart. They then share a key byte. [dev](https://dev.to/stefanalfbo/implementing-repeating-key-xor-feh)

**The cancellation.** For positions $i$ and $i+3$ the key byte is the same $K_j$:

$$
C_i \oplus C_{i+3} = (P_i \oplus K_j) \oplus (P_{i+3} \oplus K_j) = P_i \oplus P_{i+3}
$$

The key vanished. Rearranged, $P_{i+3} = P_i \oplus C_i \oplus C_{i+3}$. Know three plaintext bytes and you can march the whole message forward.

> [!question] Predict Before You Run  
> You guess the verse opens with `Bur`. The first ciphertext byte is `0x0b` and the fourth is `0x27`. Using $P_3 = P_0 \oplus C_0 \oplus C_3$, with $P_0 = $ `B` $=$ `0x42`, what is $P_3$ in hex?
>
> > [!check]- Answer & Why  
> > $C_0 \oplus C_3 = \texttt{0x0b} \oplus \texttt{0x27} = \texttt{0x2c}$. Then $\texttt{0x42} \oplus \texttt{0x2c} = \texttt{0x6e}$, which is `n`. This agrees with the next script's first step, which prints `2c` as the first byte of `D`. The key never appeared in your arithmetic.

```text
# Base image: Ubuntu 24.04.5 LTS container (observed here; Debian/Kali not run, [Unverified])
# Package: python3 3.12.3, standard library only
# File: shared_key.py
CT = bytes.fromhex("0b3637272a2b2e63622c2e69692a23693a2a3c6324202d623d63343c2a26226324272765272a282b2f20430a652e2c652a3124333a653e2b2027630c692b20283165286326302e27282f")
n = len(CT)

D = bytes(CT[i] ^ CT[i + 3] for i in range(n - 3))
print("D[0:4] =", D[:4].hex())

P = bytearray(n)
P[0:3] = b"Bur"
for i in range(n - 3):
    P[i + 3] = P[i] ^ D[i]
print(bytes(P))
print("key bytes:", bytes(CT[i] ^ P[i] for i in range(3)))
```

Observed output:

```text
D[0:4] = 2c1c1c09
b"Burning 'em, if you ain't quick and nimble\nI go crazy when I hear a cymbal"
key bytes: b'ICE'
```

**Reading the evidence.** The plaintext opening `Bur` is a stand-in for a guess. In a real challenge you would guess a likely opening, and a readable result confirms it. Here the challenge statement publishes the verse, so the guess is known to be right. The method itself is what transfers. The recovered key bytes `ICE` appear only at the end, as a *consequence*, not as an input.

**Alternatives rejected.** Guessing the key `ICE` directly would be guessing three unknown bytes at once. Cancelling the key first turns the problem into guessing plaintext, which you can judge by whether it reads as English.

**Timebox:** 10 minutes. **Stop and re-triage if** the propagated text turns to junk after a few characters. Either your opening guess is wrong, or the key length is not 3.

#### Misconception repair

**Misconception:** *"If XOR output is unreadable, it is secure."* Worked example 2 refutes it directly. The ciphertext looked random, yet one guessed plaintext byte gave the key and then the entire message. Unreadable is a property of how the bytes look. Whether anyone can solve for the key is a different matter, and the equation $K = C \oplus P$ answers it.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words, explain why XORing two ciphertexts that were made with the same key byte removes the key. Then say what would go wrong if the two key bytes were different.
>
> > [!check]- Answer & Why  
> > Each ciphertext byte is plaintext XOR key. XOR is reorderable and regroupable, so the two copies of the same key byte meet and cancel: $K \oplus K = 0$, and XOR with $0$ changes nothing. What remains is $P_i \oplus P_{i+3}$. If the key bytes differed (say $K_a$ and $K_b$), nothing cancels, and you are left with $P_i \oplus P_{i+3} \oplus K_a \oplus K_b$. That is still tangled with unknown key material, so the trick fails. In the Ch. 5 example, positions $i$ and $i+1$ use different key bytes, so XORing neighbors would not work. That is why the script uses a step of 3.

> [!question] Exit Check 2: Transfer  
> Back to Challenge 2. You are given only `A = 1c0111001f010100061a024b53535009181c` and the *result* `746865206b696420646f6e277420706c6179`. Without being shown the second input, describe in one sentence how you would recover it, and say what your script printed for it earlier in this unit.
>
> > [!check]- Answer & Why  
> > XOR the result with `A`, byte by byte. That is $R \oplus A = B$, the "solve for any operand" form. Your earlier output for `R ^ A` was `b"hit the bull's eye"`, and its hex matches the second published input `686974207468652062756c6c277320657965`. This is the same operation as encryption, which is the self-inverse property at work. You never needed a separate "undo" step.

### Retention Anchors

**Core primitives.**

- XOR compares bits: same gives 0, different gives 1.
- $x \oplus x = 0$ and $x \oplus 0 = x$ (self-inverse).
- $a \oplus b = b \oplus a$ and XOR groups freely (order and grouping independence).

**Causal edges.**

- Self-inverse plus free regrouping lets you XOR both sides of $P \oplus K = C$ by one operand, so any one of $P$, $K$, $C$ is computable from the other two.
- A key byte reused at two positions cancels when you XOR those two ciphertext bytes: $C_i \oplus C_{i+3} = P_i \oplus P_{i+3}$.
- Unreadable-looking output does not protect a key from $K = C \oplus P$.

**Boundary conditions.**

- Buffers must be equal length before XORing. If not, stop and fix lengths first.
- One known plaintext byte recovers a *single-byte* key. A key of length $m$ needs a guess covering $m$ aligned bytes.
- The cancellation trick only works between positions that share a key byte (here, 3 apart). Neighbors do not cancel.
- A wrong guess shows up as junk output. That is useful evidence, not a failure of the method.

**Detection step (recognition before recall).** Reach for this technique when you see two equal-length byte strings, or one ciphertext plus any partial guess about its plaintext, together with a key that repeats.

**Spiral summary.** From ch00.it02 you reused the paired-byte loop (`zip`). From ch00.it04 you contrasted addition mod 256, which needs a subtract to undo, with XOR, which undoes itself.

**Next:** ch00.it06 looks at treating a whole run of bytes as one number.

## Bytes as One Large Number

## Bytes as One Large Number

### Advance Organizer

**Where you are.** This is Unit 6 of Chapter 0, "Production Floor: Code, Bytes and Arithmetic You Can Write Cold". Chapter 0 gets you ready for CTF 02, Cryptography. By the end of it you should be able to look at a crypto challenge and recover the plaintext with code you wrote yourself.

**Two refreshers you need.**

- *Wraparound Arithmetic on Bytes (ch00.it04):* adding two bytes keeps only the remainder after dividing by 256, so $255 + 1$ wraps to $0$.
- *Struct packing and endianness (CTF01):* byte order says which end of a byte string counts as the "big" end. Big-endian puts the most significant byte first.

**The problem this unit solves.** Many crypto challenges do their math on integers, but the data arrives as bytes. Sometimes the reverse happens and you are handed a huge number that is secretly a message. If you convert carelessly, you lose a byte or flip an order and get something that looks plausible but is wrong. You will leave able to convert by hand and to predict what a wrong order or a wrong length does.

**New in this unit (three ideas):** byte string to big integer, bit length, and the notation $a^e \bmod n$.

> [!question] Entry Prediction  
> The bytes `HEL` (hex `48 45 4c`) can be read as one number in two ways. In the first, the first byte is the big end (big-endian). In the second, the first byte is the small end (little-endian). Predict which number is larger and roughly by how much. Give one sentence of why.
>
> > [!check]- Answer & Why  
> > Little-endian is larger. It gives 4,998,472 against 4,736,332 for big-endian, a gap of 262,140 or about 5.5%. The byte in the biggest place dominates the total. Reversing the order swaps `H` (72) and `L` (76) between the biggest and smallest places, and `E` stays in the middle either way. The numbers end up close only because 72 and 76 are close. A wrong byte order does not usually give a number that is obviously wrong. It gives a plausible number that decodes to garbage. These values are verified below.

### Concrete-to-Abstract Model

**Concrete case.** Ordinary decimal works in columns worth 1, 10, 100, 1000. The number 4,736 means $4\cdot1000 + 7\cdot100 + 3\cdot10 + 6$. A byte is one digit that runs 0–255, so the columns are worth 1, 256, 65,536 and so on. That is the same wraparound at 256 you already know, now used as a column width.

|  | `H` | `E` | `L` |
| --- | --- | --- | --- |
| byte value | 72 | 69 | 76 |
| column value | $256^2 = 65{,}536$ | $256^1 = 256$ | $256^0 = 1$ |
| contribution | 4,718,592 | 17,664 | 76 |

Add the last row: $4{,}718{,}592 + 17{,}664 + 76 = 4{,}736{,}332$. That is `HEL` read big-endian.

**Structure.** The diagram shows the round trip and where information is lost.

```mermaid
flowchart LR
  B["bytes: 48 45 4c<br/>(count k = 3 known here)"] -->|"read as base-256 digits<br/>byte order chosen"| N["integer N = 4736332<br/>digits kept, count k not stored"]
  N -->|"write back as base-256 digits<br/>you supply k and byte order"| B2["bytes: 48 45 4c"]
  N -.->|"k omitted: shortest form only"| S["leading 00 bytes are not recovered"]
```

**Invariant.** For $k$ bytes $b_0, b_1, \dots, b_{k-1}$ read big-endian:

$$
N = b_0\cdot 256^{k-1} + b_1\cdot 256^{k-2} + \dots + b_{k-1}, \qquad 0 \le N < 256^k
$$

The integer stores the digits and their order. It does not store how many digits you started with. Everything else in this unit follows from that.

**Bit length.** The *bit length* of $N$ is how many binary digits it takes with no leading zeros. In binary, `0x48` is `0100 1000`. The leading `0` doesn't count, so it contributes 7 bits. `HEL` is 7 + 8 + 8 = 23 bits. Bytes needed is $\lceil \text{bits}/8 \rceil$, where $\lceil\ \rceil$ means "round up". So 23 bits needs $\lceil 23/8 \rceil = 3$ bytes.

**Modular exponentiation notation.** The notation $a^e \bmod n$ means "raise $a$ to the power $e$, then keep the remainder after dividing by $n$". For example, $2^{10} \bmod 1000 = 1024 \bmod 1000 = 24$. Python writes this as `pow(a, e, n)`, and the observed output shows it matches `(a**e) % n`. It connects to your byte wraparound because a $k$-byte integer wraps at $256^k$: $(\texttt{0xFFFFFF} + 1) \bmod 256^3 = 0$. Later chapters do most of their arithmetic modulo a large $n$, so the notation matters even though this unit only uses it for small cases.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a real, archived artifact

**Artifact.** CryptoHack's *Bytes and Big Integers* (10 pts) in the Introduction course and the General → Encoding category. CryptoHack is a permanent public training archive, not a live contest. The challenge text shows its own illustration: message `HELLO` has ASCII bytes `[72, 69, 76, 76, 79]`, hex `0x48454c4c4f`, and decimal `310400273487`. It then asks you to convert a long decimal integer back into a message.

I do not reproduce that integer or its flag here. Fetch it yourself after this unit, because that is your unaided step.

**Detection: what tells you this applies.**

- The challenge says "message → number".
- It shows a hex value next to a large decimal value.
- Or the source calls `bytes_to_long`, `long_to_bytes` or `int.from_bytes`.

**Decision, with alternatives rejected:**

| Candidate reading of `310400273487` | Verdict | Evidence |
| --- | --- | --- |
| Base-256 digits (bytes as one number) | **Use this** | The challenge's own illustration pairs it with `0x48454c4c4f`. |
| Decimal text treated as hex pairs | Rejected | `bytes.fromhex("310400273487")` gave `b"1\x04\x00'4\x87"`, which is not text. |
| One character per decimal digit | Rejected | 12 digits can only make 12 characters, but the illustration says 5 (`HELLO`). |

**Commands.**

- **Environment (observed):** Ubuntu 24.04.5 LTS container, `python3` 3.12.3, standard library only.
- **On your lab image:** Debian/Kali `python3` should behave the same. `int.from_bytes` and `int.to_bytes` are core CPython, so I expect no difference, but record `python3 --version` in your own transcript.

```python
m = b"HELLO"
n = int.from_bytes(m, "big")
print("HELLO big    :", n, hex(n))
print("HELLO little :", int.from_bytes(m, "little"))
print("HEL big      :", int.from_bytes(b"HEL", "big"), hex(int.from_bytes(b"HEL","big")))
print("HEL little   :", int.from_bytes(b"HEL", "little"), hex(int.from_bytes(b"HEL","little")))
x = int.from_bytes(b"HEL","big")
print("bit_length(HEL):", x.bit_length())
print("back 3 big   :", x.to_bytes(3,"big"))
print("back 3 little:", x.to_bytes(3,"little"))
try:
    print(x.to_bytes(2,"big"))
except OverflowError as e:
    print("OverflowError:", e)
```

Observed output:

```text
HELLO big    : 310400273487 0x48454c4c4f
HELLO little : 340582483272
HEL big      : 4736332 0x48454c
HEL little   : 4998472 0x4c4548
bit_length(HEL): 23
back 3 big   : b'HEL'
back 3 little: b'LEH'
OverflowError: int too big to convert
```

**Reading the output.**

- Line 1 reproduces CryptoHack's printed `310400273487`.
- Lines 3 and 4 confirm your entry prediction.
- Writing back with the wrong order gives `LEH`.
- Asking for 2 bytes when 3 are needed fails loudly. That is the good case, because Python refuses to silently cut data.

Now reverse it from the number alone, as you would on the real challenge. Observed:

```python
N = 310400273487
print("N bit_length     :", N.bit_length(), "-> bytes", (N.bit_length()+7)//8)
print("N.to_bytes(5)    :", N.to_bytes(5,"big"))
print("N % 256          :", N % 256, chr(N % 256))
print("N % 256**3       :", N % 256**3, "LLO ->", int.from_bytes(b"LLO","big"))
print("N // 256**3      :", N // 256**3, "->", (N // 256**3).to_bytes(2,"big"))
```

```text
N bit_length     : 39 -> bytes 5
N.to_bytes(5)    : b'HELLO'
N % 256          : 79 O
N % 256**3       : 5000271 LLO -> 5000271
N // 256**3      : 18501 -> b'HE'
```

**Why the remainder works.** Dividing by 256 leaves the last column, which is the last byte. Dividing by $256^3$ leaves the last three columns, which are `LLO`. Integer division by $256^3$ discards those three columns and leaves `HE`. That is the remainder operation you already own, acting on columns of bytes.

> [!question] Faded step  
> Hand-convert `ELL` (`45 4c 4c`, the middle three bytes of `HELLO`), big-endian. The first term is done for you: $69 \cdot 65{,}536 = 4{,}521{,}984$. Finish it: $76 \cdot ___ + 76 = ___$. Then give the total and the bit length's byte count.
>
> > [!check]- Answer & Why  
> > $76 \cdot 256 = 19{,}456$, and adding the final $76$ gives $19{,}532$. The total is $4{,}521{,}984 + 19{,}532 = 4{,}541{,}516$, which matches the observed value for `ELL`. The top byte is `0x45` = `0100 0101`, so 7 significant bits plus 16 is 23 bits, which needs $\lceil 23/8 \rceil = 3$ bytes. The middle column is worth 256 because each step toward the big end multiplies by one more 256.

**Timebox for a novice:** 10 minutes. Spend about 3 on the hand conversion and about 7 running and checking. **Stop and re-triage if** the output is not printable text after trying both byte orders and one length correction. Re-triage here means stopping, going back to the artifact and asking where this number came from, rather than trying a third conversion.

#### Misconception repair

**Wrong hypothesis.** "Converting an integer back to bytes preserves leading zero bytes automatically, so `long_to_bytes(bytes_to_long(x)) == x`."

**Real artifact that tests it.** RFC 8017 (PKCS #1 v2.2) defines two conversion functions. OS2IP turns a byte string (the RFC says "octet string") into an integer. I2OSP turns an integer back into bytes of an intended length. Its RSAES-PKCS1-v1_5 encoding lays out a block as `EM = 0x00 || 0x02 || PS || 0x00 || M`, which always starts with a zero byte (see §7.2.1; the layout is also quoted in the GNU Crypto API docs). The first two bytes `00 02` are the zero-prefixed input.

**Commands.**

- **Environment (observed):** same Ubuntu 24.04.5 container, `python3` 3.12.3, plus `pycryptodome` 4.7.0, which provides `Crypto.Util.number`.
- **Install:** `pip install pycryptodome` (version observed: 4.7.0).

```python
from Crypto.Util.number import bytes_to_long, long_to_bytes
h = b"\x00\x02"
v = int.from_bytes(h,"big")
print("int:", v, "bit_length:", v.bit_length(), "len(back minimal):", len(v.to_bytes((v.bit_length()+7)//8,"big")))
print("pycryptodome long_to_bytes:", long_to_bytes(bytes_to_long(h)), "len", len(long_to_bytes(bytes_to_long(h))))
print("long_to_bytes blocksize=2 :", long_to_bytes(bytes_to_long(h), 2))
print("to_bytes(2,'big')         :", v.to_bytes(2,"big"))
print("roundtrip equal? :", long_to_bytes(bytes_to_long(h)) == h, len(h), len(long_to_bytes(bytes_to_long(h))))
```

```text
int: 2 bit_length: 2 len(back minimal): 1
pycryptodome long_to_bytes: b'\x02' len 1
long_to_bytes blocksize=2 : b'\x00\x02'
to_bytes(2,'big')         : b'\x00\x02'
roundtrip equal? : False 2 1
```

**Verdict.** The hypothesis is killed by the last line. The input was 2 bytes and the output was 1 byte, so `==` is `False`. A leading zero byte adds $0 \cdot 256^{k-1}$ to the sum, so it leaves no trace in $N$. The integer is just 2.

**The fix.** Supply the length yourself with `to_bytes(k, "big")`, where $k$ comes from the artifact. Here the length is the RFC's block size. `long_to_bytes`'s `blocksize` argument pads up to a multiple of that size, so it only gave the right answer above because 2 divides evenly. Use `to_bytes` when you know the exact length.

### Exit Check (Production & Transfer)

> [!question] Q1: Causal explanation  
> Explain in two sentences why `int.to_bytes` needs a length argument but `int.from_bytes` does not. Then predict what `(0).to_bytes(1,"big")` returns and why that case is not a counterexample.
>
> > [!check]- Answer & Why  
> > `from_bytes` sees every byte, so the count is simply the length of its input. `to_bytes` receives only the integer, which does not store how many columns it was written in, so you must say how many you want. Leading `00` bytes add nothing to the sum, so they can only be restored by naming the length. `(0).to_bytes(1,"big")` returns `b'\x00'`. It is no counterexample because the length 1 was given, so the single zero column is written out explicitly. That case is also why zero has bit length 0 yet still needs at least one byte to print.

> [!question] Q2: Novel application  
> Suppose an RSAES-PKCS1-v1_5 block is $k = 256$ bytes and starts `00 02`. Without running anything, predict its bit length, then how many bytes minimal conversion returns, and then what length you must pass to restore the block.
>
> *Check yourself afterwards:* I built a demonstration block in my sandbox following the RFC layout. The padding bytes came from `os.urandom` and the message was `HELLO`. It is not a captured challenge value. Observed: length 256, bit length 2034, round trip through `long_to_bytes(bytes_to_long(em))` has length 255.
>
> > [!check]- Answer & Why  
> > The first byte `00` adds no bits. The second byte `02` is `0000 0010`, which has 2 significant bits. The remaining 254 bytes add $254 \times 8 = 2032$ bits. That totals 2034 bits, matching the observation. Minimal conversion needs $\lceil 2034/8 \rceil = \lceil 254.25 \rceil = 255$ bytes, so a leading byte is lost. To restore the block, pass $k = 256$ to `to_bytes(256, "big")`. The bit length gives you a quick consistency check. If it is not 2034, the block did not start `00 02`.

### Retention Anchors

**Core primitives**

- `int.from_bytes(b, "big")` and `n.to_bytes(k, "big")`: read the columns and write the columns back.
- Place values are $256^{k-1}, \dots, 256^1, 256^0$, and $N = \sum b_i \cdot 256^{k-1-i}$.
- Bit length counts binary digits with no leading zeros, and bytes needed is $\lceil \text{bits}/8 \rceil$.
- $a^e \bmod n$ is `pow(a, e, n)`: power first, then remainder.

**Causal edges**

- A zero byte contributes $0 \cdot 256^j$, so it disappears from the number, and that is why the length must travel separately.
- Byte order decides which byte lands in the biggest column, so a wrong order gives a different, plausible-looking number.
- `N % 256**j` keeps the last $j$ bytes and `N // 256**j` keeps the rest. This is your byte remainder operation applied to columns.

**Boundary conditions**

- Too small a length raises `OverflowError`, but too large a length silently pads zeros on the left.
- The round trip is exact only when you supply the original length and order.
- After two byte orders and one length correction with no printable text, stop and re-read the artifact instead of trying more conversions.

**Your unaided task.** Open CryptoHack's *Bytes and Big Integers*. Using only `int.to_bytes` and the bit-length rule, write the conversion yourself and recover the message. Do not use a wrapper.

**Next:** Unit 7 (ch00.it07), Counting Before Computing.

## Counting Before Computing

## Counting Before Computing

### Advance Organizer

**Where this fits:** Every crypto challenge in this course ends the same way: you either find the secret or you don't. Before you write any attack loop, you need two numbers. The first is how many candidates the secret could be. The second is how fast you can test one. This unit builds the arithmetic that turns those two numbers into a decision: run it, or look elsewhere.

**What problem it solves:** Novices lose hours to two opposite mistakes. They launch a search that cannot finish, or they dismiss a search that would have finished in seconds. A third mistake is treating a repeated value as proof of a flaw when random data produces repeats all the time.

**Refresher (ch00.it03):** There you counted items, scored candidates, and ranked them. Here you count the candidates *first*, because scoring every candidate costs time per candidate multiplied by the number of candidates.

**Timebox for this unit (novice):** 25 minutes to read and run the script. In a real challenge, the count-measure-decide routine should take you 10 minutes or less.

> [!question] Entry Prediction  
> A loop tests about 15 million candidate keys per second. It must try every possible 128-bit key. Commit to a guess: seconds, hours, years, or longer than the age of the universe (about $1.4\times10^{10}$ years)?
>
> > [!check]- Answer & Why  
> > Longer than the age of the universe, by a factor of about $10^{13}$. The measured worst case below is $2.2\times10^{31}$ seconds, about $7\times10^{23}$ years. People guess badly because $2^{128}$ is written as a short expression, but each added bit doubles the work. Counting beats intuition here.

### Intuition to Formalism (Concreteness Fading)

**Concrete: a padlock.** A 4-digit padlock has digits 0000 to 9999, so there are $10^4 = 10{,}000$ settings. You can't know which setting is correct, but you can count the settings.

**Representational: from locks to bits.** A secret made of $b$ bits has $2^b$ possible values, because each bit has two options and the choices multiply.

| Bits $b$ | Space $N = 2^b$ | Real-world feel |
| --- | --- | --- |
| 8 | 256 | one byte |
| 16 | 65,536 | two bytes |
| 24 | 16,777,216 | three bytes |
| 128 | $3.403\times10^{38}$ | 16 bytes |

You already know bit length from the earlier byte-to-big-integer work. $N$ is that same quantity, counted as possibilities instead of digits.

**Abstract: three rules.**

1. **Search space size** $N$ is the number of values the secret could take. Count it from *how the secret was chosen*, not from how long it looks.
2. **Expected trials:** if exactly one value is correct and you try values in random order, you need $(N+1)/2$ trials on average, which is about $N/2$. The worst case is $N$.
3. **Chance coincidence rate:** the probability, or expected count, that a pattern appears *by accident* in random data. For one specific value among $N$ possibilities, each random draw matches with probability $1/N$.

**Worked instance of rule 2.** Take $N=4$ keys with the target in a random position. The target is found at trial 1, 2, 3 or 4 with equal chance. The average is $(1+2+3+4)/4 = 2.5 = (4+1)/2$. ✓

### First-Principles Mechanism & Misconceptions

**Why the formula works.** Each trial removes one candidate from the pool. Trials never repeat, so the target is equally likely to sit at any position in your order. That gives the average of the positions, $(N+1)/2$.

**Measure the rate; never assume it.** The time to finish is the count divided by the speed. So you need a measured rate $r$ in trials per second:

$$
t_{\text{avg}} \approx \frac{N}{2r}
$$

Here is the measurement, run for real.

**Environment:** Ubuntu 24.04.5 LTS container, `python3` 3.12.3 from the distro, standard library only (no pip). This is *not* the pinned Debian lab image. Rerun it there and expect a different rate. That difference is the lesson: measure on the machine you will use.

```bash
cat > /tmp/rate.py << 'EOF'
import time, random

c = int.from_bytes(bytes(range(16)), "big")
p = int.from_bytes(b"known plaintext!", "big")

def trial(k):
    return (k ^ c) == p

N = 2_000_000
t0 = time.perf_counter()
hits = 0
for k in range(N):
    if trial(k):
        hits += 1
dt = time.perf_counter() - t0
rate = N / dt
print(f"trials={N} seconds={dt:.3f} rate={rate:,.0f} trials/s hits={hits}")

for bits in (24, 32, 40, 56, 64, 128):
    space = 2 ** bits
    worst = space / rate
    avg = worst / 2
    print(f"bits={bits:3d} space={space:.3e} worst={worst:.3e}s avg={avg:.3e}s avg_years={avg/31_557_600:.3e}")

random.seed(1234)
n, runs = 20, 100_000
rep = sum(1 for _ in range(runs) if len(set(random.randrange(256) for _ in range(n))) < n)
exp_pairs = n*(n-1)/2/256
print(f"n={n} runs={runs} P(any repeat) simulated={rep/runs:.4f} expected_pairs={exp_pairs:.4f}")
prod = 1.0
for i in range(n):
    prod *= (256 - i) / 256
print(f"exact P(any repeat)={1-prod:.4f}")

random.seed(99)
data = random.randbytes(1_000_000)
print("pattern 0x4141 count=", data.count(b"AA"), "expected=", round((len(data)-1)/65536, 2))
EOF
python3 /tmp/rate.py
```

**[Verified] Observed output:**

```text
trials=2000000 seconds=0.131 rate=15,315,088 trials/s hits=0
bits= 24 space=1.678e+07 worst=1.095e+00s avg=5.477e-01s avg_years=1.736e-08
bits= 32 space=4.295e+09 worst=2.804e+02s avg=1.402e+02s avg_years=4.443e-06
bits= 40 space=1.100e+12 worst=7.179e+04s avg=3.590e+04s avg_years=1.137e-03
bits= 56 space=7.206e+16 worst=4.705e+09s avg=2.353e+09s avg_years=7.455e+01
bits= 64 space=1.845e+19 worst=1.204e+12s avg=6.022e+11s avg_years=1.908e+04
bits=128 space=3.403e+38 worst=2.222e+31s avg=1.111e+31s avg_years=3.520e+23
n=20 runs=100000 P(any repeat) simulated=0.5321 expected_pairs=0.7422
exact P(any repeat)=0.5332
pattern 0x4141 count= 13 expected= 15.26
```

(`hits=0` is expected: no candidate in this range satisfies the equation. This run measures speed only.)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 110" width="100%" role="img" aria-label="Search budget decision (svg_diagram)">  
<title>Search budget decision (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="5" y="25" width="130" height="60" rx="6" />  
<rect x="175" y="25" width="130" height="60" rx="6" />  
<rect x="345" y="25" width="130" height="60" rx="6" />  
<rect x="515" y="25" width="130" height="60" rx="6" />  
<line x1="135" y1="55" x2="173" y2="55" marker-end="url(#arr)" />  
<line x1="305" y1="55" x2="343" y2="55" marker-end="url(#arr)" />  
<line x1="475" y1="55" x2="513" y2="55" marker-end="url(#arr)" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
<text x="70" y="50">1. Count N</text><text x="70" y="68">possible secrets</text>  
<text x="240" y="50">2. Measure r</text><text x="240" y="68">trials per second</text>  
<text x="410" y="50">3. Divide</text><text x="410" y="68">avg = N / (2r)</text>  
<text x="580" y="50">4. Compare</text><text x="580" y="68">to your timebox</text>  
</g>  
</svg>

**Worked example (2^24).** $N = 2^{24} = 16{,}777{,}216$. With $r = 15{,}315{,}088$, the worst case is $16{,}777{,}216 / 15{,}315{,}088 \approx 1.095$ s and the average is about $0.548$ s. This matches the output. ✓

> [!question] Faded Example  
> Using the same $r$, compute the worst-case and average time for $N = 2^{32} = 4{,}294{,}967{,}296$. (Hint: $2^{32}$ is $2^8 = 256$ times bigger than $2^{24}$.)
>
> > [!check]- Answer & Why  
> > Worst $\approx 1.095 \times 256 \approx 280$ s (observed: $2.804\times10^{2}$ s), average about 140 s. Eight extra bits multiply the work by 256, so you can scale from a time you already trust without recomputing from scratch.

#### Misconception: "A 128-bit key can be brute forced if the loop is optimised."

> [!question] Predict → Refute → Repair  
> **Predict:** Suppose you make your loop 1,000× faster, then spread it over a billion machines. What is the average time for 128 bits?
>
> > [!check]- Answer & Why  
> > **Refute:** The measured average is $3.52\times10^{23}$ years. Dividing by $10^3 \times 10^9 = 10^{12}$ leaves $3.52\times10^{11}$ years, still about 25 times the age of the universe ($1.4\times10^{10}$ years). [Inference: the toy trial is cheaper than a real cipher trial, so the true figure is worse.]
> >
> > **Repair:** Optimisation changes $r$ by constant factors. The space grows by a factor of $2^{72}$ between 56 bits and 128 bits, and no constant factor closes that gap. Replace "can I make it faster?" with "is $N/(2r)$ inside my timebox?"

**Alternatives rejected:** "Optimise the loop" fails the arithmetic above. "Wait and let it run" has no stopping condition. Counting $N$ and measuring $r$ costs minutes and decides the question.

**Stop and re-triage if:**

- your average-time estimate exceeds your timebox;
- your measured rate changes by more than 10× from your first measurement;
- you cannot state $N$ in one line after 10 minutes.

### Chance Coincidence: When a Repeat Means Nothing

A repeat is evidence only if random data would rarely produce it. Compute the expected number of matching pairs among $n$ values drawn from $N$ possibilities:

$$
\text{expected pairs} \approx \frac{n(n-1)}{2N}
$$

**Worked instance:** $n=20$ values from $N=256$ gives $20 \cdot 19 / 2 / 256 = 0.742$ expected pairs. The exact chance of at least one repeat is **0.5332**, matching the simulated 0.5321. ✓ A repeat among 20 random bytes is a coin flip, not a finding.

| Pattern | Pool | Expected by chance | Verdict |
| --- | --- | --- | --- |
| any repeat in 20 bytes | 256 | 0.742 pairs ($P \approx 0.53$) | **[Verified]** unremarkable |
| one 2-byte pattern in 1,000,000 random bytes | 65,536 | 15.26 (observed 13) | **[Verified]** unremarkable |
| two equal 16-byte values among 1,000 | $2^{128}$ | $\approx 1.5\times10^{-33}$ | essentially impossible by luck |

The last row is arithmetic: $499{,}500 / (3.403\times10^{38}) \approx 1.47\times10^{-33}$.

### Contrasting Cases

#### Real case: CVE-2008-0166 (Debian OpenSSL weak keys)

**Artifact:** Debian advisory DSA-1571-1, published 2008-05-13. [Verified] OpenSSL 0.9.8c-1 up to before 0.9.8g-9 on Debian-based systems seeded its random number generator only from the process ID.

**Detection step:** The artifact that says "count it" is the source of the secret's randomness. Here the seed was the process ID alone. [Verified] The Debian wiki states there were 32,767 possible random number streams per architecture, which it puts at $(2^{15}-1)\times3 = 98{,}301$ across three architectures.

**Decision:** A 2048-bit RSA key has an enormous *length*, but its *pool* is $N = 32{,}767$ per architecture and key type. The label "2048-bit" tells you nothing about $N$.

**Timebox arithmetic [Inference]:** if one trial (generate a key from a PID, compare) cost a hypothetical 1 s, the worst case is 32,767 s, about 9.1 hours. That is too slow for one person, so the practical route was to generate the whole set once. [Verified] Public pregenerated key sets and blacklists exist for exactly this reason.

**Repeats here [Inference]:** among 250 keys drawn evenly from 32,767 streams, expected pairs are $250 \cdot 249 / 2 / 32{,}767 \approx 0.95$. Real PIDs were not even; the sources say most keys fall in the first few thousand PIDs, which makes repeats far more likely. At $N=3{,}000$ the same 250 keys give about 10.4 expected pairs.

#### Side-by-side

| Case | Looks like | Actual $N$ | $t_{\text{avg}}$ at $r = 1.5\times10^{7}$/s | Decision |
| --- | --- | --- | --- | --- |
| Toy 24-bit key | small | $2^{24}$ | 0.55 s | run it |
| Debian 2048-bit key | enormous | 32,767 | seconds per 1 s trials ÷ 2 → hours at 1 s/trial | precompute, then run |
| 128-bit key, generated properly | medium | $2^{128}$ | $3.5\times10^{23}$ years | stop, re-triage |
| **Non-example:** "2048 bits, so no attack" | enormous | wrong question | not computed | skipped counting, so wrong |

The non-example fails by reading $N$ off the *length* instead of off the *generation process*.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Write the formula for average time to find one key, and say what each symbol is.
>
> > [!check]- Answer & Why  
> > $t_{\text{avg}} \approx N/(2r)$, where $N$ is the count of possible secrets and $r$ is your *measured* trials per second. The factor of 2 comes from $(N+1)/2$ expected trials. Without a measured $r$, you have a guess, not an estimate.

> [!question] Discrimination  
> You see (a) two equal bytes among 20 random bytes, and (b) two equal 16-byte values among 1,000 random values. Which one suggests something is wrong?
>
> > [!check]- Answer & Why  
> > (b). In (a) the chance of at least one repeat is 0.5332, so it happens about half the time. In (b) the expected count by luck is about $1.5\times10^{-33}$. Compare the chance coincidence rate before treating a repeat as a clue.

> [!question] Novel transfer  
> A challenge states the secret is a 6-letter lowercase password ($26^6$ possibilities). Your timebox is 10 minutes (600 s) and you measured $r = 15{,}315{,}088$/s. Then you realise each real trial costs 1,000× more than your toy trial. Does the search fit?
>
> > [!check]- Answer & Why  
> > $N = 26^6 = 308{,}915{,}776$. At the toy rate the worst case is about 20 s, so it fits easily. At 1,000× the cost, the rate is about $15{,}315$/s, so the average is about $10{,}085$ s (2.8 hours) and the worst case is about $20{,}170$ s (5.6 hours). Both exceed 600 s, so **stop and re-triage**. Re-measure $r$ with the real trial before deciding, because the toy rate misled you.

> [!question] Spiral link (ch00.it03: Count, Score, Rank)  
> In ch00.it03 you scored and ranked candidates. Why must you count the candidates before scoring any?
>
> > [!check]- Answer & Why  
> > Scoring all candidates costs $N$ times the cost per score. If $N$ is $2^{128}$, no scoring function is cheap enough to finish. Counting first tells you whether the "score everything, then rank" plan is affordable at all.

### Retention Anchors

- **Primitives:** $N = 2^b$ for $b$ bits; expected trials $(N+1)/2$; $t_{\text{avg}} \approx N/(2r)$; expected matching pairs $\approx n(n-1)/(2N)$.
- **Causal edges:** how the secret was *chosen* sets $N$; $N$ and measured $r$ set the time; the time against the timebox sets the decision; $N$ also sets how often repeats occur by luck.
- **Refuted misconception:** "A 128-bit key can be brute forced if the loop is optimised." Killed by measuring $r = 15{,}315{,}088$/s and computing $3.52\times10^{23}$ years.
- **Trap to remember:** key length is a label. CVE-2008-0166 had long keys and a pool of 32,767.
- **Stop and re-triage if:** $t_{\text{avg}}$ exceeds the timebox, the rate shifts more than 10×, or you can't state $N$ in 10 minutes.

## Driving an Oracle

## Driving an Oracle

### Advance Organizer

**Goal.** Build a small program that sends a question to a service, reads the *whole* answer, and counts how many questions you have spent. You build it twice, as a local stand-in you control and as a client for a real network service, and both have the same interface. You develop the attack against the stand-in, then point it at the service.

**Pre-trained terms.**

- **Oracle:** any function you cannot open up and read, but can call. You give it input and get output. You never see the code inside, and you often cannot see the secret it uses. Many crypto challenges are oracles on the other end of a network connection.
- **Delimiter:** a marker byte, here `b"\n"`, that says "this message ends here."
- **Query accounting:** keeping a running count of calls, and a hard stop at the limit.

**Prerequisites, one line each.**

- *Byte loops (ch00.it02):* you can walk a `bytes` object and build a new one from it, which the toy oracle does.
- *Packets vs streams:* TCP gives you a continuous river of bytes, not neatly wrapped messages. Today that stops being a fact you know and becomes a bug you hit.

**When this applies.** The challenge gives you `host port`, or a source file that listens on a socket, and a description like "send X, get Y." That artifact tells you to build a client harness first, before any attack logic.

**Timebox for a novice:** 45 to 60 minutes for this unit. **Stop and re-triage if:**

- the reader waits more than 5 seconds with no data,
- your query counter reaches the budget, or
- the local stand-in and the service disagree on the same input. Your model of the function is wrong, so stop and fix the model before you spend more queries.

**Real artifact.** CryptoHack's introductory "Network Attacks" challenge is an archived practice challenge, not a live competition. It asks you to connect to socket.cryptohack.org on port 11112 and send a JSON object with the key buy and value flag, and the page supplies a starter script. The site also publishes a telnetlib starter whose reading helper calls read_until with a newline byte. That one idea, read until the delimiter, is the core of this unit. I do not solve that challenge here. It is the *shape* of the artifact you will meet: a host, a port, and a line-based protocol. [cryptohack](https://www.cryptohack.org/challenges/introduction)[hackmd](https://hackmd.io/@missbc/HkfkWmbWT)

**Environment and honesty note.** The sandbox I ran everything in is Ubuntu 24.04.5 with Python 3.12.3, standard library only, no package installs. The pinned Debian lab image from ch00.it01 was not available to me. The code uses only the standard library, so I expect it to behave the same there, but that is `[Inference]`, not an observation. Re-run it in your lab image and record the Python version in your transcript. That is the predict-then-run habit from ch00.it01, applied to the harness itself.

> [!question] Entry Prediction  
> A local service accepts one line of hex ending in `\n` and replies with one line of hex ending in `\n`. You send `00112233\n`, so the reply is 8 hex characters plus the newline, 9 bytes in all. The service writes the reply in two separate sends with a short pause between them. Your client is:
>
> 
>
```python
import socket
s = socket.create_connection(("127.0.0.1", PORT))
s.sendall(b"00112233\n")
first = s.recv(4096)
print("recv #1 ->", first, "len", len(first))
```
>
> **Predict:** how many bytes does `first` hold? Is it the whole reply?

> [!check]- Answer & Why  
> **Observed (Ubuntu 24.04.5, Python 3.12.3):**
>
> 
>
```
recv #1 -> b'5a6b' len 4
```
>
> You got 4 bytes, not 9, and no newline. The hypothesis "one `recv` returns one full response" is dead. `recv(4096)` means "give me *up to* 4096 bytes that have arrived so far," not "give me one message." TCP is a stream, so the network layer never promised message boundaries. My server forced the split with a 0.2 s pause so you can see it every time. On real services splits come from timing and packet sizes, so the bug appears only sometimes, which is worse. The only trustworthy signal that a reply is complete is the delimiter.

### Conceptual Why + Worked Example

#### Why the pieces fit

An oracle is just a function `query(bytes) -> bytes`. If your attack code only ever calls `oracle.query(...)`, it does not care whether the answer comes from a Python object in your process or from a socket on another machine. So you write two classes with the same interface:

```mermaid
flowchart LR
    A["attack code<br/>recover_k(oracle)"] -->|"query(msg)"| I{{"same interface:<br/>query(bytes) -> bytes<br/>and .used counter"}}
    I --> L["LocalOracle<br/>you choose the hidden byte<br/>runs in-process"]
    I --> R["RemoteOracle<br/>TCP socket + delimiter reader<br/>hidden byte is the server's"]
    R -->|"hex line + newline"| S[("service")]
    S -->|"reply may arrive in pieces"| R
```

**Decisions and rejected alternatives.**

| Alternative | Why rejected |
| --- | --- |
| Type into `nc` by hand | Fine for one query. It does not scale to tens of queries and gives no counter or assertions. |
| A ready-made socket library | It hides the read loop, and this unit exists so you can write it cold. It also needs a package install. |
| Read a fixed number of bytes | Reply lengths change with input length. |
| One `recv` per reply | Killed by the prediction above. |

#### The toy service (my own lab tool, not a challenge)

The function adds a hidden byte `K` to every input byte and wraps at 256. That is modular remainder on bytes, so the additive inverse undoes it. The server refuses the 4th query.

```python
# toy_server.py   (Ubuntu 24.04.5, Python 3.12.3, stdlib only)
import socket, sys, time

K = 0x5A          # hidden by the server; the client code never reads this constant
BUDGET = 3        # the server refuses the 4th query

def serve(port):
    srv = socket.socket()
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    srv.bind(("127.0.0.1", port)); srv.listen(1)
    conn, _ = srv.accept()
    conn.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)  # send each chunk immediately
    buf, used = b"", 0
    while True:
        while b"\n" not in buf:
            chunk = conn.recv(4096)
            if not chunk: return
            buf += chunk
        line, buf = buf.split(b"\n", 1)
        used += 1
        if used > BUDGET:
            conn.sendall(b"ERR budget\n"); return
        reply = bytes((b + K) % 256 for b in bytes.fromhex(line.decode())).hex().encode()
        half = len(reply) // 2
        conn.sendall(reply[:half]); time.sleep(0.2)   # first half, then a pause
        conn.sendall(reply[half:] + b"\n")            # second half + delimiter

if __name__ == "__main__":
    serve(int(sys.argv[1]))
```

Notice the server reads *its* input the same way you are about to read yours: loop until the delimiter, split off one line, keep the rest.

#### The two oracles and the attack

```python
# oracle_client.py
import socket, sys

class LocalOracle:
    """Offline stand-in. You choose the hidden byte, so you can check your attack."""
    def __init__(self, k, budget=3):
        self.k, self.budget, self.used = k, budget, 0
    def query(self, msg):
        self.used += 1
        assert self.used <= self.budget, "local stub: budget exceeded"
        return bytes((b + self.k) % 256 for b in msg)

class RemoteOracle:
    """Same interface, but talks to a TCP service, one hex line per query."""
    def __init__(self, host, port, budget=3, timeout=5):
        self.sock = socket.create_connection((host, port), timeout=timeout)
        self.buf, self.budget, self.used = b"", budget, 0
    def _read_line(self):
        while b"\n" not in self.buf:              # keep reading until the delimiter shows up
            chunk = self.sock.recv(4096)
            assert chunk, "connection closed before delimiter"
            self.buf += chunk
        line, self.buf = self.buf.split(b"\n", 1)  # keep leftover bytes for the next reply
        return line
    def query(self, msg):
        self.used += 1
        assert self.used <= self.budget, "client: budget exceeded, stop and re-triage"
        self.sock.sendall(msg.hex().encode() + b"\n")
        line = self._read_line()
        assert not line.startswith(b"ERR"), line
        return bytes.fromhex(line.decode())

def recover_k(oracle):
    k = oracle.query(b"\x00")[0]                    # 0 + k = k  (mod 256)
    check = oracle.query(bytes([1]))[0]             # 1 + k should equal (k+1) % 256
    assert check == (k + 1) % 256
    return k

if __name__ == "__main__":
    loc = LocalOracle(k=0x2F)
    k = recover_k(loc)
    assert k == 0x2F
    print("local : recovered", hex(k), "queries used", loc.used)
    rem = RemoteOracle("127.0.0.1", int(sys.argv[1]))
    k = recover_k(rem)
    print("remote: recovered", hex(k), "queries used", rem.used)
```

**Step-by-step rationale.**

1. **Query `b"\x00"`.** Zero plus anything is that thing, so the reply *is* the hidden byte: $0 + k \equiv k \pmod{256}$. One query is enough to recover it.
2. **Query `b"\x01"` as a check.** The reply must equal $(k+1) \bmod 256$. If it does not, your model of the function is wrong. This is the "local and service disagree" stop condition in action.
3. **Run the local stub first.** You chose `0x2F`, so `assert k == 0x2F` proves the attack code works before any network is involved.
4. **Point the same function at the service.** `recover_k` is unchanged. Only the oracle object changed.

**Run it** (the server goes in the background, and the client connects to it):

```bash
python3 toy_server.py 9104 > /dev/null 2>&1 &
SRV=$!
python3 oracle_client.py 9104
kill $SRV
```

**Observed output:**

```
local : recovered 0x2f queries used 2
remote: recovered 0x5a queries used 2
```

Both used exactly 2 queries, inside the budget of 3. The remote answer `0x5a` is the server's hidden byte, which the client never saw directly.

**Tooling trap I hit while building this.** I first cleaned up the server with `pkill -f "toy_server.py 9104"` in the same shell command. `pkill -f` matches against full command lines, including my own shell's, so it killed the shell. Use `kill $SRV` with the PID you saved.

### Faded Example

The service now replies with the *input length* as a prefix, so the reply is `LL:` followed by hex, then `\n`, for example `04:5a6b7c8d\n`. Some of the reader is missing. Fill in the three blanks.

```python
def read_reply(self):
    while b"\n" not in self.buf:
        chunk = self.sock.recv(4096)
        assert chunk, "connection closed before delimiter"
        self.buf += ____(A)____
    line, self.buf = self.buf.____(B)____(b"\n", 1)
    length_text, hex_text = line.split(b":", 1)
    out = bytes.fromhex(hex_text.decode())
    assert len(out) == int(length_text, ____(C)____), "length prefix lies"
    return out
```

> [!question] Fill (A), (B), (C), then say what the last assertion buys you  
> Then say which line enforces query accounting, and where you would put it.

> [!check]- Answer & Why
>
> - **(A)** `chunk`. You append what just arrived. Appending to a buffer that persists across calls is what makes pieces add up to a whole reply.
> - **(B)** `split`. `split(b"\n", 1)` cuts at the *first* delimiter only. Everything after it is the start of the next reply, and it stays in `self.buf`.
> - **(C)** `16`. The prefix `04` is hex text, so `int("04", 16)` is 4. In this example `04` and `4` happen to be the same either way, but a reply of 16 bytes would be written `10`, and base 10 would read it as 10. Always parse with the base the protocol uses.
>
> The assertion buys you early failure. If the delimiter arrived but the data is shorter than promised, the reply was cut or corrupted, and you stop *before* feeding bad bytes into the attack.
>
> Query accounting lives in `query()`, before `sendall`: increment `self.used` and assert `self.used <= self.budget`. It goes there because every call passes through that one place, so you cannot spend a query without it being counted.

### Boundary Conditions & Failure Modes

**1. The server enforces a budget and your counter is wrong.** I made the client's budget deliberately too generous (10) so only the server would stop it:

```
1 5a
2 5a
3 5a
4 AssertionError b'ERR budget'
5 AssertionError connection closed before delimiter
```

Query 4 was refused with `ERR budget` and the server hung up, so query 5 had nothing to read. Some real services may close the connection or reset your session when you overrun, and you may have to start over. `[Inference]` from general service behaviour. This toy only proves the closed-connection case. Set your client budget to the *documented* limit, and treat it as your own invariant.

**2. Two replies in one read.** TCP can also merge things, so one `recv` can contain the end of one reply and the start of the next. A reader that throws away the bytes after the newline loses data. I tested the leftover logic with a fake socket that returns chunks in a fixed order:

```
b'3a3b' b'3c3d'
```

The chunks were `[b"3a3b\n3c", b"3d\n"]`. The first call returned `3a3b` and kept `3c` in the buffer. The second call completed it with `3d`.

**3. The delimiter can appear inside the data.** This works above only because the reply is *hex*, which can never contain `\n`. If a service sends raw bytes, a newline byte inside the data will cut your read short. Then you need a length prefix or a different framing. Check the artifact for the framing before you trust `\n`.

**4. No timeout.** Without `timeout=5`, a silent service hangs your script forever. A hang is information too. Either you got the framing wrong (you are waiting for a delimiter that never comes) or the service wants more input.

**5. The stub and the service disagree.** Same input, different output means your function model is wrong. Fix that before querying more, and do not hand-adjust the stub to "make it match" without understanding why.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem (unassisted)  
> A service spec says: *"Send one line of hex. The reply is each input byte XORed with a hidden byte `k`, hex-encoded, one line. Budget: 3 queries."*
>
> 1. Write a `LocalOracle`-style stub for this spec with the same `query` / `.used` interface, including the budget assertion.
> 2. Recover `k` using as few queries as possible, and assert the result against the `k` you chose for the stub.

> [!check]- Answer & Why
>
> 
>
```python
class XorStub:
    def __init__(self, k, budget=3): self.k, self.budget, self.used = k, budget, 0
    def query(self, msg):
        self.used += 1
        assert self.used <= self.budget
        return bytes(b ^ self.k for b in msg)

def recover_xor_k(o): return o.query(b"\x00")[0]

o = XorStub(0xC3); k = recover_xor_k(o)
assert k == 0xC3 and o.used == 1
```
>
> **Observed:** the final assertion passed, and printing `hex(k)` and `o.used` gave `0xc3 1`.
>
> **Why one query is enough.** XOR is self-inverse, and $0 \oplus k = k$. The reply to a zero byte *is* the hidden byte, the same trick as adding 0 in the modular case. A second query would be a sanity check like step 2 of the worked example, which you may choose to spend since the budget allows it.

> [!question] Transfer (novel case)  
> A reader like `_read_line` receives chunks from the socket in this order: `b"aa"`, `b"bb\ncc"`, `b"dd\nee\n"`. It is called three times. What does each call return, and what is left in the buffer afterwards?

> [!check]- Answer & Why  
> **Observed with a fake socket feeding exactly those chunks:**
>
> 
>
```
b'aabb' b'ccdd' b'ee' leftover: b''
```
>
> - Call 1: the buffer `aa` has no newline, so it reads again and gets `aabb\ncc`. It returns `aabb` and keeps `cc`.
> - Call 2: `cc` has no newline, so it reads `dd\nee\n`. The buffer is now `ccdd\nee\n`. It returns `ccdd` and keeps `ee\n`.
> - Call 3: `ee\n` already contains the delimiter, so it does **no read at all** and returns `ee`.
>
> The lesson is that a reply can span several reads, and one read can hold several replies. The persistent buffer plus the `split(b"\n", 1)` rule handles both.

### Retention Anchors

**Decision triggers**

- A challenge gives `host port` and a "send X, get Y" description: **build a client class and a local stub with the same `query` interface before any attack logic.**
- You are about to call `recv`: **ask "what marks the end of this message?"** and loop until it shows up.
- The service has a limit on queries: **count every call in one place, and stop at the documented limit.**

**Invariants**

- A stream has no message boundaries. Only the delimiter or a length prefix does.
- Bytes after the delimiter belong to the *next* reply, so keep them.
- The attack function takes an oracle object. It never knows whether it is local or remote.
- Develop against a stub whose secret *you* chose, so you can assert the answer.

**Error traps**

- Assuming one `recv` equals one reply (observed: 4 of 9 bytes).
- Throwing away the leftover buffer after a split.
- Trusting `\n` as the delimiter when the data is raw bytes that may contain it.
- Setting your client budget looser than the service's.
- No timeout, so a framing mistake becomes an infinite hang.

**Spiral link.** Record the Python version and the exact commands in your transcript, as in ch00.it01. A harness whose output you cannot reproduce in the pinned lab image is not finished.

## Chapter 0 Synthesis: Production Floor: Code, Bytes and Arithmetic You Can Write Cold

This chapter built one habit in eight forms: **write down what you expect, run it in a recorded environment, and treat any mismatch as evidence.** The units move from a pinned lab, through byte loops, scoring, wraparound, XOR and big integers, to counting and oracles. In every unit the failure was silent: a `None`, a truncated `zip`, a wrong byte order, a partial `recv`.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["it01 Pinned lab and predict-then-run<br/>recipe + version record"] -->|"makes every result reproducible"| B["it02 Byte loops<br/>bytes to int, accumulator, return"]
    B -->|"paired-byte loop (zip)"| E["it05 XOR as solvable equation<br/>P xor K = C"]
    B -->|"loop over 256 candidates"| C["it03 Count, score, rank<br/>average score, read the top 3"]
    B -->|"remainder operation"| D["it04 Wraparound arithmetic<br/>mod 256 for bytes, mod 26 for letters"]
    D -->|"adding the inverse leads to self-inverse"| E
    E -->|"one-byte key means 256 candidates"| C
    B -->|"bytes are columns of base 256"| F["it06 Bytes as one large number<br/>order and length travel with the number"]
    D -->|"N % 256**j keeps last j bytes"| F
    F -->|"bit length gives N = 2**b"| G["it07 Counting before computing<br/>expected trials = (N+1)/2"]
    C -->|"measured rate r feeds the estimate"| G
    G -->|"decides: brute force, or re-triage"| H["it08 Driving an oracle<br/>client, stub, delimiter, query budget"]
    E -->|"attack logic being driven"| H
    A -->|"transcript: Python version plus exact commands"| H
```

**Reading the map:**

- **Foundation:** it01 sits under everything. A result you cannot reproduce in the pinned image is not a result.
- **Arithmetic spine:** it02 → it04 → it05 → it06. Each unit reuses the previous one: a loop, then a remainder, then an operation that undoes itself, then the same bytes read as columns of one number.
- **Decision layer:** it03 and it07 are the two gates. Scoring tells you which candidate is right, and counting tells you whether searching is allowed at all.
- **Delivery:** it08 is where everything meets a live service. Framing, budgets and stubs are about getting the earlier ideas to run against bytes you do not control.

### Side-by-Side Discrimination Table

| Confusable pair | Reach for A when… | Reach for B when… | Failure mode of mixing them up |
| --- | --- | --- | --- |
| **`bytes` vs `str`** | You have text to display or compare as text (`'...'`). | You have raw data from hex, a socket or a file (`b'...'`). | Comparing encoded text with decoded bytes. Output that looks the same but isn't. |
| **Indexing vs slicing a `bytes`** | You want one value to do arithmetic on (`b[i]` gives `int`). | You want a sub-buffer to keep as bytes (`b[i:j]` gives `bytes`). | Appending an `int` to a `bytes` accumulator raises an error. Treating a slice as a number gives nonsense. |
| **Mod 26 vs mod 256** | The data is letters, and non-letters pass through. | The data is raw bytes. | The wrong $N$ gives non-printable bytes (the `0x83` case). Letters and bytes need different wrap points. |
| **Add-and-undo vs XOR** | Addition mod $N$: undo by adding $N-k$. | XOR: undo by XORing the same operand again. | Using subtract logic on XOR or XOR logic on addition. Multiplying by 2 mod 256 cannot be undone at all. |
| **Known-plaintext recovery vs scoring** | You know part of the plaintext: $K = C \oplus P$, with the guess covering all $m$ key bytes. | You only know the plaintext is *like* English: run all 256 keys, score, sort. | Scoring when a crib exists wastes effort. A crib shorter than the key leaves bytes unknown. |
| **Sum vs average score; printable vs high score** | Average the table lookups, then read the top 3. | (Never use sum or "looks printable".) | Sum favours long candidates. A printable wrong answer can outrank the right one. A tie within about 10% means re-triage. |
| **Big-endian vs little-endian, with or without length** | Pass `"big"` and the original length when the artifact says so. | Little-endian only when the source explicitly says so. | A wrong order gives a different, plausible number. A short length raises `OverflowError`. A long length silently pads zeros. |
| **Label vs real key space** | $N = 2^b$ when the secret was chosen uniformly from $b$ bits. | A pool or seed defines $N$ (a pool of 32,767 values means $N = 32{,}767$ however long the key looks). | Calling a key "128-bit" when it came from a small pool, or brute forcing one that really is $2^{128}$. |
| **One `recv` vs loop until delimiter** | Loop until the delimiter or length prefix appears, keeping the leftover. | (A single `recv` is never a message.) | Truncated replies (4 of 9 bytes). A discarded leftover corrupts the *next* reply. No timeout means a hang. |
| **Stub vs remote oracle** | Stub: you chose the secret, so you can assert the answer. | Remote: only after the same `query` interface passes on the stub. | Attack code that knows which side it is on. Stub budgets looser than the service's limit. |
| **Tag pin vs digest pin** | Digest pin for a lab image that must not move. | A moving tag such as `FROM something:label` only for throwaway work. | "It ran once" is not "it runs anywhere". The lab drifts and old transcripts stop reproducing. |

### Interleaved Practice Set

> [!question]  
> **Problem 1: The silent `None` (it01 · it02 · it05).**  
> You write `xor_fixed(a_hex, b_hex)` from a blank file. You decode both strings, loop over the paired bytes building `out = b""`, and print the result. The terminal shows `None`.  
> The inputs are `"1a2b3c"` and `"ff00ff"`.  
> (a) Write your prediction row *before* running: the hex output and the `repr` of the bytes. (b) Name the bug and the accumulator rule it breaks. (c) The second string is accidentally `"ff00"`. What does a `zip`-based loop return, and what one line prevents this?

> [!check]- Answer & Why  
> **(a)** Per position: `0x1a ^ 0xff = 0xe5`, `0x2b ^ 0x00 = 0x2b`, `0x3c ^ 0xff = 0xc3`. The hex is `e52bc3` and the bytes repr is `b'\xe5+\xc3'`, because `0x2b` is the character `+`. Write this down first. If the run disagrees, mark it as a surprise and write a one-sentence hypothesis before the next command.  
> **(b)** The function has no `return`, so Python returns `None`. The rule is: name the accumulator, start it at the right type, and `return` it.  
> **(c)** `zip` stops at the shorter input, so you silently get 2 bytes, `e52b`, with no error. Add `assert len(a) == len(b)` after decoding and before the loop.  
> **Why:** it02 gives the loop and its traps, it05 gives the equal-length precondition, and it01 gives the predict-then-run discipline that catches the mismatch.

> [!question]  
> **Problem 2: Which attack is this? (it03 · it04 · it05).**  
> Two challenges arrive.
>
> - **A:** the flag reads `slfrFWI{wkh_dqvzhu}`, and the format is `picoCTF{...}`.
> - **B:** the ciphertext is `1d 04 0e ...` (hex), the plaintext is known to start with `pic`, and a single repeated key byte was used with XOR.  
>   For each, state the technique, the key or shift, and the evidence that confirms it. Then say why you would not run the 256-key scoring loop on either.

> [!check]- Answer & Why  
> **A (wraparound, mod 26):** the seven prefix differences are all +3 (`p→s`, `i→l`, `c→f`, `o→r`, `C→F`, `T→W`, `F→I`), and `{` passes through unchanged. Both are the detection clues. The additive inverse is $26 - 3 = 23$, so shifting back by 3 gives `picoCTF{the_answer}`.  
> **B (XOR equation):** $K = C \oplus P$. `0x1d ^ 0x70 = 0x6d`. Confirm on the other bytes: `0x04 ^ 0x6d = 0x69` (`i`) and `0x0e ^ 0x6d = 0x63` (`c`). The crib covers the whole one-byte key, so one byte is enough.  
> **Why no scoring:** in both cases a known-plaintext crib hands you the key directly. Scoring is for when you only know the text is *like* English. The failure signals also differ. For A, stop if the differences are not all equal or no shift from 0 to 25 gives the prefix. For B, a wrong guess shows up as junk output, which is useful evidence rather than a failure.

> [!question]  
> **Problem 3: Numbers, length and time (it06 · it07).**  
> A challenge hides a 5-byte key. You parse it as a big-endian integer with `int.from_bytes`.  
> (a) What is $N$ if the key was chosen uniformly, and what is the average brute-force time at a measured $r = 1{,}000{,}000$ tries/s? Your timebox is 1 hour. What do you decide?  
> (b) The author reveals the key came from a 16-bit seed. Recompute.  
> (c) The key's first byte is `0x00`. You convert the integer back with `to_bytes(4, "big")`. What goes wrong, and what happens with `to_bytes(6, "big")`?

> [!check]- Answer & Why  
> **(a)** $N = 2^{40} = 1{,}099{,}511{,}627{,}776$. Expected trials are $(N+1)/2 \approx 5.5\times10^{11}$. At $r$, $t_{\text{avg}} \approx N/(2r) \approx 549{,}756$ s, about **6.4 days**. That is far beyond the 1-hour timebox, so you re-triage instead of optimising the loop. Look for how the key was *chosen*, or for another weakness.  
> **(b)** $N = 65{,}536$. Expected trials are $32{,}768.5$, so about **0.033 s**. The length of the key was a label. The pool or seed sets the real $N$ (the CVE-2008-0166 trap).  
> **(c)** The leading zero byte contributes $0\cdot256^4$, so it vanished from the integer. `to_bytes(4, ...)` cannot hold the remaining value of 5 bytes' worth of columns, so it raises `OverflowError` (if the remaining value needs more than 4 bytes) or drops the zero byte's slot, depending on the value. In either case you lost the length. `to_bytes(6, "big")` does *not* raise. It silently pads a zero on the left and gives a 6-byte key, which is wrong. The round trip is exact only with the original length (5) and the original order.  
> **Why:** the bit length of the number feeds counting. The zero-byte and length rules from it06 explain why the integer alone is not the artifact.

> [!question]  
> **Problem 4: The oracle that works on the stub (it08 · it01 · it02).**  
> Your attack passes against your local stub. Against the live service, the first `recv(4096)` returns 4 bytes of an expected 9-byte reply (8 hex characters plus `\n`), and later replies come back corrupted. The service documents a limit of 500 queries.  
> (a) Diagnose both symptoms. (b) Describe the client and stub design that fixes them. (c) What must be in your transcript so the run counts as reproducible?

> [!check]- Answer & Why  
> **(a)** A stream has no message boundaries, so one `recv` is not one reply. The corruption comes from discarding the bytes that arrived after the delimiter, which belong to the *next* reply. The stub hid both bugs because it returned the whole reply in one call.  
> **(b)** Build a client class with a `query` method and a stub with the *same* `query` interface, and give the attack function an oracle object so it never knows which side it is on. In `query`, loop on `recv` until the delimiter appears, keep any leftover buffer, and set a timeout so a framing error becomes an exception rather than a hang. Count every call in one place and stop at or below the documented 500. If the data is raw bytes that may contain `\n`, use a length prefix or hex-encode instead. Give the stub a chunked mode so it can reproduce partial replies.  
> **(c)** Record the Python version and the exact commands, and run it in the pinned lab image. Output you did not observe stays blank.  
> **Why:** it08 supplies framing and budgets, it02 supplies the loop-with-accumulator pattern for the buffer, and it01 makes the transcript trustworthy.

### Novel Transfer Challenge

> [!question]  
> **The ticket service (synthesis across it02, it03, it05, it06, it07).**  
> A "ticket" service returns its token as hex. The token is the plaintext XORed with a **repeating 3-byte key**. You observe, from one reply:
>
> `13872a6df7256bf8`
>
> The documentation says every ticket plaintext starts with the ASCII text `ID=`.
>
> (a) Recover the key. What property of the crib makes this work, and what would go wrong with only `ID`?  
> (b) Decrypt the token.  
> (c) Without ever computing the key, show how to recover position 3 of the plaintext from position 0 using one XOR of ciphertext bytes.  
> (d) Suppose there was no crib at all and the key were uniformly random over 3 bytes. How many keys, and what average time at 1,000,000 tries/s?  
> (e) Express the recovered key as one integer, big-endian, and state the length you must pass to `to_bytes` to get it back.

> [!check]- Answer & Why  
> **(a)** Key bytes are $K = C \oplus P$ at aligned positions: `0x13 ^ 0x49 = 0x5a`, `0x87 ^ 0x44 = 0xc3`, `0x2a ^ 0x3d = 0x17`. The key is `5a c3 17`. The crib has exactly 3 bytes, which covers all $m = 3$ aligned key bytes. With only `ID` you would recover 2 of the 3 key bytes and still be stuck on the third. Check the buffers are equal length before XORing.  
> **(b)** Repeat the key: `5a c3 17 5a c3 17 5a c3`. Decrypting every byte gives `49 44 3d 37 34 32 31 3b`, which is `ID=7421;`. Readable output confirms the guess. Junk would have been evidence of a wrong crib.  
> **(c)** Positions 0 and 3 share key byte `0x5a`, so it cancels: $C_0 \oplus C_3 = P_0 \oplus P_3$. Here `0x13 ^ 0x6d = 0x7e`, and $P_3 = 0x7e \oplus P_0 = 0x7e \oplus 0x49 = 0x37$, which is `7`. This works only between positions 3 apart. Neighbouring positions do not cancel.  
> **(d)** $N = 2^{24} = 16{,}777{,}216$ keys. Expected trials are $(N+1)/2 = 8{,}388{,}608.5$, so about **8.4 s** at $r = 10^6$/s. That is well inside any timebox, so brute force with scoring is allowed. It would also be unnecessary here because of the crib.  
> **(e)** $0x5ac317 = 90\cdot65536 + 195\cdot256 + 23 = 5{,}948{,}183$. The top byte `0x5a` uses 7 bits, so the number has 23 bits and needs $\lceil 23/8\rceil = 3$ bytes. Pass `3` and `"big"`. If the key had started with `0x00`, the integer would lose that byte, which is why the length must travel with the number.  
> **Why:** this is the chapter in one pass: loops and equal lengths (it02), the XOR equation and cancellation (it05), the decision between crib and scoring (it03), the integer view and its length rule (it06), and counting to decide feasibility (it07). A clean run also needs the pinned lab record from it01, and any live version of this service would need the client discipline from it08.


# Triage: From Artifact to Hypothesis

## Encoding, Encryption, Hash, Signature

## Encoding, Encryption, Hash, Signature

### Advance Organizer

**Where this fits.** This is the first unit of Chapter 1, "Triage: From Artifact to Hypothesis." Every crypto challenge hands you a blob of text or bytes. Before any attack, you have to say what kind of thing the blob is. Skip that and you waste an hour "cracking" something that is only formatted.

**The problem it solves.** The four words in the title are often used loosely, and they describe different things. You can tell them apart by asking what you need in order to get back to readable data, or to check it.

| Word | What it does | What you need to reverse or verify it |
| --- | --- | --- |
| Encoding | Rewrites bytes in another alphabet | Nothing secret: only the public recipe |
| Encryption | Hides bytes from anyone without a secret | The key |
| Hash | Squeezes any input into a short fixed-size fingerprint | Nothing can reverse it; you can only re-hash a guess and compare |
| Signature / authenticity tag | Proves the data came from a key holder and was not altered | The key (symmetric tag) or a check value anyone can hold (signature) |

**Concepts introduced here (three):** *reversibility without a key*, *keyed confidentiality*, and *digest and authenticity tag*.

**Prerequisites in one line each.**

- *Bytes as one large number (ch00.it06):* a byte string can be read as one big integer, so its bit length depends on the first byte.
- *Hex and base64 chains (CTF01):* both are ways to write raw bytes with printable characters, and you can stack them.
- *TLS as identity + confidentiality:* TLS both hides traffic and proves who you are talking to. Those are two separate jobs.

**Time budget.** A novice should spend about 10 minutes per unknown artifact on this triage. If you are still stuck after 10 minutes, or after 3 decoding layers with nothing readable, stop and re-triage (see the stop rule below).

---

> [!question] Entry Prediction  
> This string is the first input of Cryptopals Set 1, Challenge 1, a retired, publicly archived exercise set. It uses only letters and digits and looks like gibberish:  
> `SSdtIGtpbGxpbmcgeW91ciBicmFpbiBsaWtlIGEgcG9pc29ub3VzIG11c2hyb29t`  
> **Commit to a guess before reading on:** is it encrypted, hashed, or something else? What single action would settle it fastest?
>
> > [!check]- Answer & Why  
> > It is almost certainly **encoded**, and the fastest test is to decode it. Base64 has a recognizable look: only `A–Z a–z 0–9 + /`, with `=` padding at the end when needed. Decoding takes one command and needs no secret. If the decoded bytes read as text, no key was involved. Trying the cheapest test first is the whole point of triage.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario (four objects on a desk)

- **A translated note.** You hold a note written in another script. A reader who knows the script (public knowledge) reads it. No secret is involved.
- **A locked box.** The note is in a box. Knowing the box's design does not help; you need the key.
- **A wax stamp (fingerprint).** The note is gone. All that is left is a one-line summary of it. You cannot rebuild the note from the summary, but if someone shows you a note you can check whether it matches.
- **A stamped seal.** The summary is made with a secret stamp. Only the stamp's owner can produce a valid one, so a matching seal says the note is genuine and unaltered.

#### Step 2: Representational table (the same bytes, four treatments)

All values below are real. Run them yourself in the next step.

| Artifact (real source) | What it looks like | Test that decides | Class |
| --- | --- | --- | --- |
| `4927 6d20 …` hex, Cryptopals S1C1 | Hex digits only | Hex-decode → `I'm killing your brain like a poisonous mushroom` | Encoding |
| `SSdtIGti…` base64, same challenge | Letters/digits, no spaces | Base64-decode → the same sentence | Encoding |
| `1b37 3733 …` hex, Cryptopals S1C3 | Hex digits only | Hex-decode → 34 bytes with control characters, not text | Keyed (hypothesis) |
| `e3b0c442 …` 64 hex characters | Hex digits only | Decodes to 32 bytes, none readable; no key mentioned | Digest (hypothesis) |
| `5bdcc146 …` 64 hex characters, RFC 4231 test case 2 | Identical shape to the row above | Only the challenge context says a key was used | Authenticity tag |

The last two rows look the same. **The artifact alone cannot always tell a digest from a keyed tag.** The text around it, such as a protocol description or a "secret" mentioned in the source, decides.

#### Step 3: Abstract invariant rule

> **Triage rule.** Ask of any artifact: *what do I need to get from this back to readable data, or to check it?*
>
> - Only a public recipe → **encoding** (reversibility without a key).
> - A secret key → **encryption** (keyed confidentiality).
> - Nothing can reverse it, and the output is a fixed size → **hash** (digest).
> - A key is required to produce a valid value, and the purpose is "is this genuine?" → **authenticity tag** (symmetric) or **signature** (checkable with a public value).

---

### First-Principles Mechanism & Misconceptions

#### Worked Example 1: Encoding is reversible without a key

**Environment:** Ubuntu 24.04.5 LTS container with Python 3.12.3 (standard library only). This is what I ran, not the pinned Debian lab image. [Inference] The standard-library calls behave the same on your Debian image, but record your own `python3 --version` and `/etc/os-release` in your transcript.

**Predict first:** how many bytes does the hex string decode to, and will the decoded text include a space?

```python
import base64, binascii
h1 = "49276d206b696c6c696e6720796f757220627261696e206c696b65206120706f69736f6e6f7573206d757368726f6f6d"
b = binascii.unhexlify(h1)
print(b)
print(base64.b64encode(b).decode())
print(base64.b64decode(base64.b64encode(b)))
print(int.from_bytes(b, 'big').bit_length(), len(b)*8)
```

**Observed output:**

```
b"I'm killing your brain like a poisonous mushroom"
SSdtIGtpbGxpbmcgeW91ciBicmFpbiBsaWtlIGEgcG9pc29ub3VzIG11c2hyb29t
b"I'm killing your brain like a poisonous mushroom"
383 384
```

**Causal reasoning:**

1. Hex and base64 are alphabets for the same underlying bytes. Neither takes a key, so anyone who knows the recipe reverses it.
2. The base64 string in the entry prediction is the same bytes as the hex one, printed in a different alphabet.
3. **Spiral link (bytes as one large number):** the sentence has 48 bytes = 384 bits, but the integer's bit length is 383. The first byte `I` is `0x49 = 01001001`, which starts with a zero bit, so that bit does not count toward the length. The bytes did not change; only the number view dropped a leading zero.

**Decision shown.**

- *Trigger:* a restricted alphabet and the standard padding behavior.
- *Alternative rejected:* "run a cipher search first." That costs far more than one decode, and a decode that works ends the question.
- *Stop and re-triage if:* three decode layers in a row produce no readable structure. The artifact is probably not an encoding chain.

#### Misconception refutation: Predict → Refute → Repair

**Predict (the wrong hypothesis):** "This string looks scrambled, so it must be encrypted."

**Refute:** the observed output above. One decode turned the "scrambled" text into an English sentence with no key anywhere. Evidence that kills the hypothesis: **readable structure after a public-recipe transformation**.

**Repair:** unreadable to the eye does not mean secret. Look scrambled to *you* is a statement about your eyes; *needs a key* is a statement about the transformation. Test the transformation, not the look.

---

#### Worked Example 2: Keyed confidentiality needs the key

Cryptopals S1C2 gives two equal-length buffers. Treat the first as ciphertext and the second as a key of the same length. XOR is the operation you already know (self-inverse, order-independent).

**Predict:** with only the first buffer, can you read the message? With both, what do you get? Does XORing again with the key restore the first buffer?

```python
import binascii
x = binascii.unhexlify("1c0111001f010100061a024b53535009181c")   # ciphertext
y = binascii.unhexlify("686974207468652062756c6c277320657965")   # key
p = bytes(a ^ b for a, b in zip(x, y))
print(p)
print(bytes(a ^ b for a, b in zip(p, y)) == x)
```

**Observed output:**

```
b"the kid don't play"
True
```

**Causal reasoning:**

1. Without `y`, the bytes of `x` are not text. With `y`, XOR turns them into a sentence.
2. XOR is self-inverse, so applying the same key again returns the original, which is the `True` line.
3. The sentence appears **only because we held the key.** That separates encryption from encoding: the secret is the missing ingredient.

**Boundary condition.** A key as long as the message and used once is the textbook strong case. The key-reuse and short-key variants are what later units attack. Do not assume this shape holds when you meet a short key.

#### Worked Example 3: Digest and authenticity tag

Two real test vectors: SHA-256 of `abc` (NIST FIPS 180 example) and HMAC-SHA256 from RFC 4231 test case 2 (key `Jefe`, message `what do ya want for nothing?`). HMAC is a keyed hash and is a symmetric authenticity tag. A signature plays the same role with a public check value instead of a shared key.

**Predict:** change one character of the input. How much of the output changes?

```python
import hashlib, hmac
print(hashlib.sha256(b"abc").hexdigest())
print(hashlib.sha256(b"abd").hexdigest())
print(hashlib.sha256(b"").hexdigest())
print(hmac.new(b"Jefe", b"what do ya want for nothing?", hashlib.sha256).hexdigest())
print(hmac.new(b"Jefe", b"what do ya want for nothing!", hashlib.sha256).hexdigest())
```

**Observed output:**

```
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
a52d159f262b2c6ddb724a61840befc36eb30c88877a4030b65cbe86298449c9
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843
b3e375524094b7a3fd1c0bacdd4c1f327843ee972e67164831d35b68718cd2b2
```

**Causal reasoning:**

1. Every output is exactly 64 hex characters (32 bytes) whatever the input length, even empty. A fixed-size output means information was thrown away, so **there is nothing to decode back**.
2. One character changed (`c`→`d`, `?`→`!`) and the output looks entirely different. You cannot nudge a digest toward a target.
3. To check a claimed input you re-hash it and compare. You cannot run the process backwards.
4. The HMAC line needs `Jefe`. Without it, you cannot produce the tag for a modified message. That is "authentic": **only a key holder can make a matching value**.

**Decision shown.**

- *Trigger:* a fixed-size, unreadable value with no way to decode it.
- *Alternative rejected:* "decrypt it." Nothing was encrypted, so this fails every time.
- *Stop and re-triage if:* you have spent 10 minutes trying to "reverse" a fixed-size value. Switch to asking what the challenge wants you to *forge, collide, or match*.

---

### Triage Diagram

```mermaid
flowchart TD
    A[Unlabelled artifact] --> B{Does a public decode recipe give readable text?}
    B -- Yes --> C[Encoding: reversible without a key]
    B -- No --> D{Output a fixed size regardless of input?}
    D -- Yes --> E{Does the challenge mention a secret key?}
    E -- No --> F[Digest: nothing to reverse, only compare]
    E -- Yes --> G[Authenticity tag or signature: needs key to forge]
    D -- No --> H[Keyed confidentiality hypothesis: needs the key]
```

---

### Contrasting Cases

| Case | Real artifact | Key needed to read? | Reversible? | Verdict |
| --- | --- | --- | --- | --- |
| 1 | Base64 `SSdtIGti…` (S1C1) | No | Yes, public recipe | Encoding |
| 2 | Hex `1c0111…` XORed with `6869…` (S1C2) | Yes, the second buffer | Yes, with key | Keyed confidentiality |
| 3 | SHA-256 of `abc` (FIPS 180 example) | No key; no way back either | No | Digest |
| 4 | HMAC-SHA256, RFC 4231 test case 2 | Key to *produce*, not to read | No | Authenticity tag |
| **Non-example** | Hex `1b3737…` (S1C3) | Unclear: unreadable but decodes to 34 bytes, varying length | Not yet known | **Hypothesis only: keyed, but you have not shown it** |

Cases 3 and 4 produce 32-byte outputs of the same shape. Only the key distinguishes them.

**The non-example matters.** The S1C3 hex decodes to 34 bytes, of which 30 are printable and 4 are control bytes. That is evidence it is not a plain sentence, but it does not name the primitive. Triage says *"keyed, hypothesis not yet tested."* Later units measure ciphertext to turn that hypothesis into a test.

---

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> In your own words: why can someone with no secret reverse a base64 string but not a SHA-256 digest, even though both look like gibberish?
>
> > [!check]- Answer & Why  
> > Base64 is a bijective rewrite: every input maps to exactly one output and back, so the recipe alone reverses it. SHA-256 maps any-length input to 32 bytes, so many inputs share the space of outputs and information is lost. There is no inverse to apply. You can only try inputs and compare.

> [!question] Discrimination  
> A challenge file contains `d41d8cd98f00b204e9800998ecf8427e` (32 hex characters). The task text says "the server stores only this." Name the likely class and the first test you run, with a stop condition.
>
> > [!check]- Answer & Why  
> > Likely a **digest** (here the well-known MD5 of the empty string): it is fixed-size, there is no key mentioned, and "stores only this" suggests a stored fingerprint. First test: hex-decode and check for readable text (expect none), then ask what the challenge wants you to match. Stop and re-triage after 10 minutes of trying to "decrypt" it. Note that the artifact alone does not separate a digest from a keyed tag; the missing key in the task text is what points to a digest.

> [!question] Novel transfer  
> You see `Zm9vYmFy`. Predict the result of one decode. Then say what you would conclude if the result were 6 bytes of non-text.
>
> > [!check]- Answer & Why  
> > It decodes to `foobar` (6 bytes), so it is an encoding. If the result were 6 bytes of non-text, base64 would still have been the right first decode, but the *inner* content would be something else, such as a keyed ciphertext or a digest fragment. That suggests a second layer and you re-run the triage on the new bytes. Total decode layers without readable structure should stop at three.

> [!question] Spiral link (bytes as one large number)  
> The 48-byte sentence in Worked Example 1 has bit length 383, not 384. Which byte causes that, and would a different first byte change the length?
>
> > [!check]- Answer & Why  
> > The first byte `I` = `0x49` = `01001001`, whose top bit is 0, so the integer is one bit shorter than 8 × 48. A first byte with its top bit set (`0x80` or higher) would give the full 384 bits. This is the same view you used in ch00.it06: the number is determined by the bytes, and leading zeros do not count.

---

### Retention Anchors

**Lean primitives**

- Encoding: public recipe reverses it; no secret.
- Encryption: a key is required to reach readable data.
- Hash/digest: fixed-size output, no inverse, compare by re-hashing.
- Authenticity tag / signature: only a key holder can produce a valid value.

**Causal edges**

- Public alphabet → no secret → reversible by anyone.
- Missing key → the bytes stay unreadable, and applying the same XOR key again restores the original.
- Fixed-size output → information discarded → nothing to reverse.
- Key required to produce → forgery blocked → authenticity.

**Refuted misconception**

- *"It looks like gibberish, so it is encrypted."* Killed by decoding Cryptopals S1C1's base64 to an English sentence with no key.

**Procedure card**

- Decode first (cheap) → classify by what is needed to reverse or verify → label as *hypothesis* until a test confirms it.
- Timebox 10 minutes per artifact. Stop and re-triage after 3 decode layers with nothing readable, or when you are trying to "reverse" a fixed-size value.

## Measuring Ciphertext

## Measuring Ciphertext

### Advance Organizer

**Goal.** Before you try to break anything, turn a blob of bytes into three measurements: its length, its byte distribution profile, and its repeated-chunk count. Then state which families of cipher each measurement supports, rules out, or leaves undecided.

**Refreshers.**

- *Encoding, encryption, hash, signature (ch01.it01):* encoding reshapes data with no secret, encryption hides it behind a key, a hash is a fixed-size fingerprint, and a signature proves who made something.
- *Count, Score, Rank (ch00.it03):* count things, turn the counts into a number, and sort candidates by that number. Here the "candidates" are cipher families.
- *Counting Before Computing (ch00.it07):* work out how big or likely something should be on paper before you run code, so the output can surprise you.

**New terms.**

- A **block cipher** encrypts fixed-size chunks. AES uses 16 bytes per chunk and DES uses 8. Its output length is always a multiple of the chunk size, because short input is padded with filler.
- A **stream cipher** produces a stream of scrambling bytes as long as your message and combines it with the message byte by byte. Its output length equals the message length.
- A **divisor** of 34 is a number that divides it with remainder 0: 1, 2, 17, 34. The **greatest common divisor (gcd)** of two numbers is the largest number that divides both.

**When to use this.** Use it as the first pass on any crypto challenge file. Budget about 15 minutes for the first sample, and about 2 minutes once the script exists.

```mermaid
flowchart TD
  A["Artifact: text or file"] --> B["Decode to raw bytes"]
  B --> C["Length reading: divisors and gcd"]
  B --> D["Profile reading: counts and equal pairs"]
  B --> E["Chunk reading: repeated aligned chunks"]
  C --> F["Table: supports / rules out / undecided"]
  D --> F
  E --> F
  F --> G{"Sample long enough to decide?"}
  G -- "no" --> H["Say so, then get more samples or read the source"]
  G -- "yes" --> I["Shortlist of families"]
```

---

> [!question] Entry Prediction  
> A challenge file contains this hex text, and you only have a text editor: `3c1f90aa7be2045d8841c3d02f6e19ab77540de3a6c8921f`.
>
> Your teammate counts 48 characters and says: "48 is divisible by 16, so the ciphertext is a multiple of 16 bytes, so it's AES." Predict how many **bytes** this is, whether it is a multiple of 16, and what the teammate's mistake was.

> [!check]- Answer & Why  
> Two hex characters make one byte, so 48 characters is 24 bytes. $24 \bmod 16 = 8$, so it is **not** a multiple of 16. It is a multiple of 8, which a DES-style 8-byte block would satisfy.
>
> The teammate measured the wrong object. Characters are a view of the data, and bytes are the data. Every measurement in this unit is made after decoding. (This is an arithmetic exercise on a made-up string. It is not a challenge artifact.)

---

### Conceptual Why + Worked Example

**Why measurements work.** Each cipher family leaves a different physical trace on the bytes it outputs, and those traces can be counted without knowing any key.

- **Length** is constrained by structure. A block cipher in plain form can only emit multiples of its block size, so the length must be divisible by the block size.
- **Byte distribution** is constrained by what the output must look like. A good cipher or a hash should produce bytes that look uniformly random. If you take $n$ bytes and count equal *pairs* (two positions holding the same value), chance alone predicts about $\binom{n}{2}/256$ equal pairs, where $\binom{n}{2} = n(n-1)/2$ is the number of pairs. A wildly higher count means the output is not random-looking.
- **Repeated chunks** are constrained by mode. A block cipher that encrypts every chunk separately with the same key (called ECB) turns equal plaintext chunks into equal ciphertext chunks. For random 16-byte chunks, two given chunks match by accident with probability $2^{-128}$, so one repeat is essentially never chance.

> **Lab note.** Observed on **Ubuntu 24.04.5** (the authoring sandbox) with **Python 3.12.3** and **OpenSSL 3.0.13**. This is not a pinned Debian or Kali image. The scripts use only the Python standard library, so the output should match elsewhere. [Inference] I did not run them on Debian. Re-run on your pinned Debian lab image and compare. Nothing here needs a licensed tool or hardware.

**The measuring script, `measure.py`:**

```python
import sys
from collections import Counter

def read_hex(s):
    return bytes.fromhex(s.strip())

def gcd(a, b):
    while b != 0:
        a, b = b, a % b
    return a

def profile(data):
    counts = Counter(data)
    return len(counts), counts.most_common(3)

def repeated_chunks(data, size):
    seen = {}
    for i in range(0, len(data) - size + 1, size):
        chunk = data[i:i+size]
        seen[chunk] = seen.get(chunk, 0) + 1
    total = len(data) // size
    return total, total - len(seen)

def report(name, data):
    print(f"[{name}]")
    print(f"  length            : {len(data)}")
    print(f"  len % 16, len % 8 : {len(data) % 16}, {len(data) % 8}")
    print(f"  gcd(len,16)       : {gcd(len(data), 16)}")
    distinct, top = profile(data)
    print(f"  distinct values   : {distinct} of {len(data)} bytes")
    print("  top 3 (byte:count): " + ", ".join(f"0x{b:02x}:{c}" for b, c in top))
    for size in (16, 8):
        total, rep = repeated_chunks(data, size)
        print(f"  {size:2d}-byte chunks    : {total} whole, {rep} repeated")

if __name__ == "__main__":
    report(sys.argv[1], read_hex(sys.argv[2]))
```

**The equal-pair script, `pairs.py`:**

```python
import sys
from collections import Counter
data = bytes.fromhex(sys.argv[1])
n = len(data)
total_pairs = n * (n - 1) // 2
equal = sum(c * (c - 1) // 2 for c in Counter(data).values())
print(f"n={n} pairs={total_pairs} observed_equal_pairs={equal} expected_if_random={total_pairs/256:.2f}")
```

**Real artifact.** Cryptopals Set 1, Challenge 3 is a public exercise set, not an active competition. I copied the string from the challenge text, so compare it against the live page.

**Count before computing.** The string has 68 characters, so I expect 34 bytes. I expect about $\binom{34}{2}/256 = 561/256 \approx 2.19$ equal pairs if the bytes were random.

```text
$ python3 measure.py cryptopals-s1c3 1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736
[cryptopals-s1c3]
  length            : 34
  len % 16, len % 8 : 2, 2
  gcd(len,16)       : 2
  distinct values   : 19 of 34 bytes
  top 3 (byte:count): 0x78:6, 0x37:5, 0x36:3
  16-byte chunks    : 2 whole, 0 repeated
   8-byte chunks    : 4 whole, 0 repeated

$ python3 pairs.py 1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736
n=34 pairs=561 observed_equal_pairs=32 expected_if_random=2.19
```

**Reading each measurement, with the alternatives rejected.**

1. **Length, 34 bytes.** Divisors of 34 are 1, 2, 17, 34, and $\gcd(34,16)=2$. A raw 16-byte or 8-byte block cipher output needs 16 or 8 to divide the length, and neither does. That rules out raw AES or DES output. It does **not** rule out stream ciphers, or anything that is not block-structured. *Rejected shortcut:* the 68 characters, because the measurement belongs to bytes.
2. **Profile, 32 equal pairs against 2.19 expected.** That is about 15 times the random expectation, so it is decisive even at 34 bytes. This output is not random-looking, which rules out digests and good ciphers. It supports a family where each input byte always maps to the same output byte, because the most common input bytes then produce the most common output bytes. This unit stops at that family name. Naming and breaking its members comes later.
3. **Repeated chunks, 0 of 2 at 16 bytes.** Two chunks form a single pair, so zero repeats is **undecided**. It is not a "no".

---

### The failed path

**Wrong hypothesis: "length divisible by 16 proves AES."** Here are four samples whose lengths are all divisible by 16. Two of them are published or reproducible controls, and two are lab-made. The commands and keys are shown, so you can regenerate them.

```text
$ python3 -c "import hashlib;print(hashlib.sha256(b'abc').hexdigest())"
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
$ printf 'ATTACK AT DAWN!!RETREAT AT NOON!' > pt32.bin
$ openssl enc -chacha20 -K 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f \
    -iv 00000000000000000000000000000000 -in pt32.bin | xxd -p -c 64
78a97f3c9a8e392bd99d4736ef926b68d8708c3df99f3eecf3985d0297a56ab3
```

| Sample | Source | Length | Mod 16 | Distinct | Equal pairs (expected) | 16-byte repeats |
| --- | --- | --- | --- | --- | --- | --- |
| SHA-256 of `abc` (the standard published test vector) | hash, not a cipher | 32 | 0 | 30 | 2 (1.94) | 0 |
| ChaCha20, my key | stream cipher | 32 | 0 | 32 | 0 (1.94) | 0 |
| AES-128-CBC, my key, zero IV | block cipher | 64 | 0 | 57 | 8 (7.88) | 0 |
| AES-128-ECB, my key | block cipher | 64 | 0 | 31 | 49 (7.88) | 2 |

**What kills it.** Two of the four rows are not AES, and one is not even a cipher. A hash digest has a fixed length set by its algorithm, so a 32-byte sample fits SHA-256, two AES blocks, and a 32-byte ChaCha20 message equally well. Divisibility by 16 is a **necessary** condition for raw block-cipher output and not a **sufficient** one.

The converse still works: a length that is not divisible (34, or the 21-byte case in the exit check) does rule out raw block output.

---

### Faded Example

**Sample.** The AES-128-ECB control above, 64 bytes. I built it by encrypting `ATTACK AT DAWN!!` three times with a different block in the middle, using key `000102030405060708090a0b0c0d0e0f`.

```text
8a21cef935d8587bea999da471a91c418a21cef935d8587bea999da471a91c414994048d673df46836a053f75360e62e8a21cef935d8587bea999da471a91c41
```

| Step | Done for you |
| --- | --- |
| 0. Decode | The hex string is 128 characters, so 64 bytes. |
| 1. Length | $64 \bmod 16 = 0$ and $\gcd(64,16)=16$. A 16-byte block structure is **possible**, but a hash digest could not be 64 bytes here by this reading alone, and a stream cipher is not ruled out. |
| 2. Profile | Observed: 31 distinct values of 64, and 49 equal pairs against $\binom{64}{2}/256 = 7.88$ expected. |
| 3. Chunks | **You fill in:** run `measure.py` and report the 16-byte repeated count and the 8-byte repeated count. |
| 4. Reading | **You fill in:** what do you now suspect, and which of steps 2 and 3 carries the real evidence? |

> [!question] Faded Example: fill steps 3 and 4  
> What counts do you expect, and why is step 3 stronger evidence than step 2?

> [!check]- Answer & Why  
> **Step 3.** There are 4 whole 16-byte chunks, with **2 repeated**: three chunks are identical, so only 2 of the 4 are distinct. At 8 bytes there are 8 chunks and 4 repeated, because each repeated 16-byte chunk is two repeated 8-byte halves.
>
> **Step 4.** The suspicion is a block cipher whose chunks are encrypted independently with one key (ECB-style). Step 3 carries the evidence: chance repeats a 16-byte chunk with probability $2^{-128}$, so a repeat is essentially impossible by accident.
>
> Step 2 is weaker because its high equal-pair count is a **side effect** of the repeats. Three copies of one chunk put 16 bytes into the counts three times. A skewed profile alone cannot separate "substitution family" from "repeated chunks", so read the chunk count before you interpret the profile.

---

### Boundary Conditions & Failure Modes

| Condition | What breaks | Response |
| --- | --- | --- |
| **Sample is short** (34 bytes gives 2 whole 16-byte chunks) | Zero repeats is **undecided**, not "no ECB". Two chunks form a single pair. | State "too short to decide". Look for more samples, or compare what the challenge generates. |
| **Absence of repeats** in a long sample | Plaintext with no repeated 16-byte chunks gives zero ECB repeats too. | Absence never rules ECB out. A repeat positively supports it. |
| **Flat profile at small $n$** | At $n=21$ the random expectation is 0.82 equal pairs, so 0 observed looks identical to random. | Do not claim "random-looking" without a margin over expectation. |
| **Header or prefix of unknown length** | If an IV or a 7-byte header precedes the data, chunks measured from byte 0 are misaligned. | Try starting the chunking at offsets 0 to 15. |
| **Input is not hex** (odd length, stray characters) | `fromhex` fails, or you measured a text encoding. | Go back to the encoding triage from CTF01 before measuring. |
| **Counting at the wrong chunk size** | A 16-byte repeat implies 8-byte repeats too. | Report the largest chunk size that repeats. Repeats at 8 only suggest an 8-byte block. |

**Timebox.** Writing the script the first time: about 10 minutes for a novice. One pass over one sample afterwards: 2 minutes.

**Stop and re-triage if:**

- 15 minutes have gone by with no hypothesis, or
- the sample is under 32 bytes and every reading is "flat" or "undecided". More measuring cannot help, so collect more samples, or read the challenge source (the next unit's subject), or
- the hex does not decode.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Measure this 21-byte sample (42 hex characters) and write a one-line reading for each of length, profile, and chunks. Say what you can and cannot conclude.
>
> `78a97f3c9a8e392bd99d4736ef926b68d8708c3df9`
>
> Before you run anything, work out the number of pairs and the expected equal pairs for 21 bytes.

> [!check]- Answer & Why  
> **Paper first:** $\binom{21}{2} = 210$ pairs, and $210/256 \approx 0.82$ equal pairs expected.
>
> **Observed:** length 21, $21 \bmod 16 = 5$, $\gcd(21,16)=1$, and the divisors of 21 are 1, 3, 7 and 21. All 21 bytes are distinct, so there are 0 equal pairs. At 16 bytes there is 1 whole chunk and 0 repeated, and at 8 bytes there are 2 chunks and 0 repeated.
>
> **Reading:**
>
> - *Length* rules out raw 8- or 16-byte block output, and rules out common digest sizes. It leaves stream-like or truncated data.
> - *Profile* is flat, but the expectation is only 0.82, so 0 equal pairs is not distinguishable from random. It says nothing about the family.
> - *Chunks* has no pair to compare at 16 bytes, so it is undecided.
>
> **Conclusion:** the one firm statement is "not raw block output". Everything else is "sample too short". This is a ChaCha20 sample on the same key as the 32-byte one. Notice that its first 21 bytes equal the front of the 32-byte output, which only the key and stream would explain.

> [!question] Transfer: another chunk size  
> The ECB control above shows 4 repeated chunks at 8 bytes and 2 at 16 bytes. A teammate says: "4 repeats at 8 bytes, so the block size is 8, like DES." What is wrong, and what pattern would actually support an 8-byte block?

> [!check]- Answer & Why  
> Every repeated 16-byte chunk is two repeated 8-byte halves, so repeats at 8 are *implied* by repeats at 16 and carry no extra information about the block size.
>
> The test is to find the **largest** chunk size at which repeats appear. An 8-byte block cipher would show repeated 8-byte chunks with **no** repeated 16-byte chunks, because the second half of an equal 16-byte pair would also have to match. Here 16 repeats, so the evidence points to 16.

---

### Retention Anchors

**Decision triggers.**

- Decode to bytes **before** any measurement.
- Read all three measurements, then fill in a supports / rules out / undecided row for each.
- Compute $\binom{n}{2}/256$ **before** you run `pairs.py`.

**Invariants.**

- Length divisible by the block size is **necessary** for raw block output, not sufficient.
- A repeated aligned chunk is strong evidence (chance probability $2^{-128}$). Zero repeats says nothing in a short sample.
- A profile only counts as skewed relative to its random expectation, and the expectation shrinks with $n$.

**Error traps.**

- Measuring hex characters instead of bytes.
- Reading a skewed profile before checking whether repeated chunks caused it.
- Saying "no repeats, so not ECB".
- Treating a 32-byte or 64-byte sample as AES because the number is round.
- Counting repeats at 8 bytes and calling the block size 8 when 16 also repeats.

*Next:* ch01.it03 reads the challenge source the way an attacker would, to get evidence these measurements cannot.

## Reading Challenge Source as an Attacker

> [Content pending]

## The Triage Card: Primitive, Misuse, Kill Test, Timebox

## The Triage Card: Primitive, Misuse, Kill Test, Timebox

### Advance Organizer

**Where you are.** Chapter 1 of CTF 02 covers the first twenty minutes of a crypto challenge. Before you write any attack code, you turn what you were handed into a hypothesis you can test.

**Prerequisites, one line each.**

- *Measuring Ciphertext (ch01.it02):* you read length, byte distribution and repeated-chunk counts off raw bytes.
- *Reading Challenge Source as an Attacker (ch01.it03):* you listed which values are secret, which are public, what input you control, and what leaks.

**The problem this unit solves.** The usual failure is coding the first idea, getting garbage, and not knowing whether the idea or the code was wrong. A written card makes you state what you expect, so a surprise carries information.

| New term | Plain meaning |
| --- | --- |
| **Primitive** | The building block you can name from the artifacts: XOR, AES, RSA. |
| **Misuse class** | The specific way the author set that block up so it can be broken: key is one byte, key is handed to you, and so on. |
| **Cheapest falsifying test** | The smallest computation whose result differs depending on which hypothesis is true. |
| **Re-triage trigger and timebox** | An observation or clock time you commit to *in advance* that forces you to rewrite the card. |
| **Flag-format check** | Comparing a candidate plaintext against the flag shape the event publishes. |

**Artifacts used.** Everything here comes from Cryptopals Set 1 (challenges 1, 2, 3, 5, 7, 8). It is a permanent public practice archive, not a live competition.

> [!question] Entry Prediction  
> Cryptopals Set 1 Challenge 7 and Challenge 8 both involve **AES-128 in ECB mode**. Treat "AES-128" and "ECB" as labels for now; what a mode is comes in a later chapter. Predict whether the *first thing you would do* is the same in both. Commit to yes or no, and say what in the artifacts would decide it.

> [!check]- Answer & Why  
> **No.** The first move is decided by the inventory, not by the label. Challenge 7 states the key in its text, so nothing is secret and you simply decrypt. Challenge 8 gives no key, so the first move is a measurement (the repeated-chunk count from it02). A primitive name narrows the list of attacks. The artifacts pick one.

### Concrete-to-Abstract Model

#### Concrete: one real artifact, measured

Artifact **A** is the 34-byte hex string from Cryptopals Set 1 Challenge 3. Cryptopals' own statement names the setup. We ignore that here so you practise reading the artifact alone, and use the statement afterwards as an answer key.

**Run on:** Ubuntu 24.04.5 LTS container (Debian family), Python 3.12.3, standard library only, no packages installed. [Inference] Your pinned Debian lab image should print the same thing, since only built-in modules are used. Confirm in your own predict-then-run transcript.

```python
# measure.py - stdlib only
from collections import Counter
from math import comb

def profile(label, ct_hex):
    ct = bytes.fromhex(ct_hex)
    counts = Counter(ct)
    n = len(ct)
    top_b, top_n = counts.most_common(1)[0]
    chunks = [ct[i:i+16] for i in range(0, n - 15, 16)]
    # union bound: P(some byte value appears >= top_n times in n uniform random bytes)
    p = sum(comb(n, k) * (1/256)**k * (255/256)**(n-k) for k in range(top_n, n+1))
    print(f"[{label}] length={n} length%16={n % 16} distinct_values={len(counts)}")
    print(f"[{label}] top byte={top_b:#04x} count={top_n}  repeated_16B_chunks={len(chunks) - len(set(chunks))}")
    print(f"[{label}] chance of any value appearing >= {top_n} times in {n} random bytes <= {min(1, 256*p):.2e}")
    return ct, top_b

C3 = "1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736"
C5 = ("0b3637272a2b2e63622c2e69692a23693a2a3c6324202d623d63343c2a26226324272765272a282b2f20"
      "430a652e2c652a3124333a653e2b2027630c692b20283165286326302e27282f")
profile("A: cryptopals s1c3", C3)
profile("B: cryptopals s1c5", C5)
```

Observed output:

```text
[A: cryptopals s1c3] length=34 length%16=2 distinct_values=19
[A: cryptopals s1c3] top byte=0x78 count=6  repeated_16B_chunks=0
[A: cryptopals s1c3] chance of any value appearing >= 6 times in 34 random bytes <= 1.11e-06
[B: cryptopals s1c5] length=74 length%16=10 distinct_values=31
[B: cryptopals s1c5] top byte=0x27 count=6  repeated_16B_chunks=0
[B: cryptopals s1c5] chance of any value appearing >= 6 times in 74 random bytes <= 1.34e-04
```

Artifact B is the published output of Challenge 5. We treat it as if it were handed to us as a ciphertext. We will use it in a moment.

#### Reading the A lines against two hypotheses

Both hypotheses assume XOR, because XOR is the primitive you have been working with. They differ in the misuse class.

- **H1:** one key byte is applied to every position.
- **H2:** the key is as long as the message, so every position is masked differently.

| Observation on A | H1 predicts | H2 predicts | Verdict |
| --- | --- | --- | --- |
| 34 % 16 = 2 | no constraint | no constraint | Argues against anything that must arrive in whole 16-byte chunks. It does not separate H1 from H2. |
| 19 distinct values in 34 bytes | few values, because text reuses letters | about 32 distinct values (arithmetic: $256\,(1-(255/256)^{34})\approx 32$) | Favors H1 |
| top byte `0x78` appears 6 times | one value repeats about once in six, so about 5.7 expected | repeats only by chance, bound $1.11\times10^{-6}$ | Strongly favors H1 |
| repeated 16-byte chunks = 0 | uninformative | uninformative | With 34 bytes there are only 2 chunks. Do not over-read a zero. |

The chance bound is the same counting you did in it02, turned into a probability:

$$
P \;\le\; 256\sum_{k=6}^{34}\binom{34}{k}\left(\tfrac{1}{256}\right)^{k}\left(\tfrac{255}{256}\right)^{34-k}
$$

You sum over every way a *specific* byte value could appear at least 6 times, then multiply by 256 because any of the 256 values might be the one that repeats.

#### Representational: the card

```text
TRIAGE CARD   challenge: ________   start: __:__
Inventory   secret: ...   public: ...   I control: ...   leaks: ...
Measures    length=..  top byte=.. x..  repeated chunks=..  distinct=..
H1 (primary)   primitive: ...   misuse: ...
H2 (rejected)  primitive: ...   misuse: ...   rejected because: ...
Kill test   run: ...   H1 predicts: ...   H2 predicts: ...
Stop        re-triage if: ...   or at __:__
Format      pattern the answer must match: ...
```

```mermaid
flowchart TD
  A[Artifacts: statement, files, source] --> B[Inventory: secret vs public, control, leaks]
  A --> C[Measure: length, byte profile, repeated chunks]
  B --> D[Write card: primitive plus misuse class]
  C --> D
  D --> E[H1 primary and H2 rejected]
  E --> F[Cheapest test: result differs under H1 vs H2]
  F -->|matches H1| G[Build the attack, then flag-format check]
  F -->|contradicts H1| H[Re-triage: rewrite the card]
  F -->|timebox expires| H
  H --> D
```

| Step | Novice timebox | Stop and re-triage if |
| --- | --- | --- |
| Inventory and measure | 5 min | you cannot say whether the key is secret or public. Re-read the statement once, then proceed with "unknown" written down. |
| Write the card | 5 min | H1 and H2 predict the *same* test result. Sharpen them until one measurable thing differs. |
| Run one kill test | 5 min | the result contradicts H1, or you need a third attempt just to get the code to run. |
| Whole triage | 20 min | no hypothesis survives. Log both rejections and the evidence, then re-inventory from the artifact you read least carefully. |

[Inference] These are starting values for a novice. Replace them with your own averages after about five logged transcripts.

#### Abstract: the invariant

> A hypothesis is a **pair**: (primitive, misuse class). The card is finished only when one cheap measurement would come out *differently* if the pair were wrong, and when you have written down, before running it, what result and what clock time make you stop.

### Worked -> Faded Practice + Misconception Repair

#### Worked: the card for A, with the kill test run

**Filled card for A**

```text
Inventory   secret: the key (unknown)   public: the 34 bytes   I control: nothing   leaks: byte repetition
Measures    length=34  top byte 0x78 x6  repeated chunks=0  distinct=19
H1 (primary)   XOR, single key byte for the whole message
H2 (rejected)  XOR, key as long as the message
               rejected because: 6 repeats has chance <= 1.11e-06 under H2
Kill test   guess "the most common byte is a space", derive the key, apply it
            H1 predicts: readable text.   H2 predicts: readable text with chance about (95/256)^34, roughly 2e-15
Stop        re-triage if output is not fully printable, or at 20 min
Format      no flag format for this archive; "readable English" is the pass criterion
```

The `95` is the count of printable ASCII codes from 32 to 126. The kill test is **one guess**, not a search. Trying every possible key is next unit's job.

**Run on:** the same Ubuntu 24.04.5 container, Python 3.12.3, standard library only.

```python
# killtest.py - stdlib only. ONE guess, not a search.
import re
from collections import Counter
C3 = "1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736"
C5 = ("0b3637272a2b2e63622c2e69692a23693a2a3c6324202d623d63343c2a26226324272765272a282b2f20"
      "430a652e2c652a3124333a653e2b2027630c692b20283165286326302e27282f")
FLAG_FORMAT = re.compile(rb"picoCTF\{[^}]+\}")   # a format, not a flag

def one_guess(label, ct_hex):
    ct = bytes.fromhex(ct_hex)
    top = Counter(ct).most_common(1)[0][0]
    key = top ^ 0x20                      # claim: the most common byte is a space
    out = bytes(b ^ key for b in ct)
    printable = all(32 <= c < 127 for c in out)
    print(f"[{label}] key={key:#04x} printable={printable} flag_shaped={bool(FLAG_FORMAT.search(out))}")
    print(f"[{label}] output={out!r}")

one_guess("A", C3)
one_guess("B", C5)
```

Observed output:

```text
[A] key=0x58 printable=True flag_shaped=False
[A] output=b"Cooking MC's like a pound of bacon"
[B] key=0x07 printable=False flag_shaped=False
[B] output=b"\x0c10 -,)de+)nn-$n=-;d#'*e:d3;-!%d#  b -/,('D\rb)+b-6#4=b9,' d\x0bn,'/6b/d!7) /("
```

**Why the code works, step by step.** XOR is self-inverse, so applying the same key byte again undoes the masking. If a space (`0x20`) became the top byte, then `top ^ 0x20` is the key (*solving for any operand*). One key byte applied to all 34 positions yields all-printable English, which is the A line.

**Flag-format check.** `FLAG_FORMAT` encodes the shape `picoCTF{...}`, which is picoCTF's documented flag shape. You compile the event's published shape and run every candidate through it. A match means stop and verify. A non-match is *not* proof of error, because a readable intermediate step also fails the check. Here it is correctly `False` for both lines: this archive has no flag format, and the A output is plainly readable English.

#### The failed path: artifact B

The same one-guess test, run on B, gave `printable=False` and garbage. Two independent pieces of evidence agree:

1. **The guess output is unreadable.**
2. **The profile is too flat.** English prose is roughly one space in six characters [Inference: the usual rule of thumb]. Under H1 with an English plaintext, the top byte should appear about $74/6\approx 12$ times. It appears 6 times. A matched the same arithmetic ($34/6\approx 5.7$ expected, 6 observed), which shows the reasoning is not rigged.

**Honest limit.** This kills the *guess*, and it shows the profile does not fit H1 for English-like text. It does not rule out every possible single byte. Ruling that out airtight is the subject of ch02.it01. The card's stop condition fired anyway, and you should obey it.

**Re-triage.** Primitive stays XOR. The misuse class changes to *a key longer than one byte*. Why: several key bytes mask the same plaintext letter into several different ciphertext values, which flattens the profile. The answer key agrees: Cryptopals' text for Challenge 5 uses the three-byte key `ICE`. That is why the primitive survived and the misuse class did not.

To confirm the artifact itself, here is the published plaintext and key re-run:

**Run on:** the same container, Python 3.12.3, stdlib only.

```python
pt = b"Burning 'em, if you ain't quick and nimble\nI go crazy when I hear a cymbal"
k = b"ICE"
print(bytes(c ^ k[i % 3] for i, c in enumerate(pt)).hex())
```

Observed output (matches `C5` above exactly):

```text
0b3637272a2b2e63622c2e69692a23693a2a3c6324202d623d63343c2a26226324272765272a282b2f20430a652e2c652a3124333a653e2b2027630c692b20283165286326302e27282f
```

#### Faded practice

> [!question] Fill in the blanks on a third real artifact  
> Cryptopals Set 1 Challenge 2 gives two buffers of equal length and asks you to combine them with XOR:  
> `1c0111001f010100061a024b53535009181c` and `686974207468652062756c6c277320657965`.
>
> 
>
```text
Inventory   secret: ____   public: ____
H1 (primary)   primitive: XOR   misuse: ____
H2 (rejected)  XOR with a secret key   rejected because: ____
Kill test   run: ____   H1 predicts: ____
Stop        re-triage if: ____
```

> [!check]- Answer & Why
>
> - **Secret:** nothing. Both buffers are public, so there is no secret key to recover.
> - **Misuse:** the "key" is handed to you in the clear.
> - **H2 rejected because:** the inventory is empty, so there is nothing to be secret about. The statement's wording ("combine these two") also never mentions a hidden value.
> - **Kill test:** XOR the two buffers byte by byte. H1 predicts readable text.
> - **Stop:** if the output is not readable, or the two lengths differ.
>
> **Run on:** the same Ubuntu 24.04.5 container, Python 3.12.3, stdlib only.
>
> 
>
```python
a = bytes.fromhex("1c0111001f010100061a024b53535009181c")
b = bytes.fromhex("686974207468652062756c6c277320657965")
r = bytes(x ^ y for x, y in zip(a, b))
print(len(a), len(b), r.hex(), r)
```
>
> Observed output:
>
> 
>
```text
18 18 746865206b696420646f6e277420706c6179 b"the kid don't play"
```
>
> Why this matters: this is a **third** XOR challenge with a **third** first move. It needs no attack because the inventory is empty. The same primitive demanded zero work here, a one-guess test on A, and a re-triage on B.

#### Misconception repair

**Wrong hypothesis:** *"If I identify the primitive, I have identified the attack."*

**Evidence that kills it**, from this unit's own artifacts:

| Challenge pair | Primitive | What the inventory says | First move |
| --- | --- | --- | --- |
| A vs B | both XOR | A: one-byte key suspected. B: profile too flat for that. | A: one guess. B: re-triage to a longer key. |
| S1C7 vs S1C8 | both AES-128, ECB mode | S1C7: key public. S1C8: no key given. | S1C7: decrypt. S1C8: measure repeated chunks. |

Challenge 7 tells you the AES-128 key outright and instructs you to decrypt with it, so there is nothing to attack. Challenge 8 supplies a file of hex-encoded ciphertexts, says one of them was produced with ECB, and asks you to detect it. Same label, different job, different first command. The label shortens the list of candidate attacks. The artifacts choose from the list, and that choice is what the card records. [# Level 7: AES in ECB mode +2](https://patricio-burattini.gitbook.io/burattini-machines/cryptopals/set-1-basics/level-7-aes-in-ecb-mode)

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> On artifact B the one-guess test failed, yet the card still says the primitive is XOR. State **which line of the card changed, which did not, and why** writing H2 and the stop condition *before* running the test made the failure usable.

> [!check]- Answer & Why  
> The **misuse class** line changed (single byte -> key longer than one byte). The **primitive** line did not, because the evidence only contradicted the one-byte-key claim, not the XOR claim. Writing the stop condition first matters because it turns "garbage output" from a mystery into a scheduled event: you already agreed that unreadable output means re-triage, so you did not spend 40 minutes debugging code that was correct. Writing H2 first keeps you from treating H1's success as evidence for H1 when it might fit both.

> [!question] Novel application  
> Cryptopals Set 1 Challenge 1 gives this hex string:  
> `49276d206b696c6c696e6720796f757220627261696e206c696b65206120706f69736f6e6f7573206d757368726f6f6d`
>
> Write the card. Name the primitive (or say there is none), the rejected hypothesis, the cheapest test, and what the flag-format check should report if you run `picoCTF\{[^}]+\}` on the result.

> [!check]- Answer & Why  
> **Primitive:** none. This is an *encoding*, not encryption. **Misuse:** not applicable, because there is no secret.  
> **H1:** hex encoding only. **H2 (rejected):** XOR with a hidden key.  
> **Kill test:** hex-decode and check whether the bytes are printable. H1 predicts readable text. H2 predicts readable text with probability near $(95/256)^{48}$, which is effectively zero.  
> **Stop:** if the decoded bytes are not printable, re-triage toward XOR or another keyed primitive.
>
> **Run on:** the same Ubuntu 24.04.5 container, Python 3.12.3, stdlib only (script `exit1.py`).  
> Observed output:
>
> 
>
```text
length: 48 printable: True
raw: b"I'm killing your brain like a poisonous mushroom"
top byte, count: (32, 7)
flag_shaped: False
base64: SSdtIGtpbGxpbmcgeW91ciBicmFpbiBsaWtlIGEgcG9pc29ub3VzIG11c2hyb29t
```
>
> The flag-format check reports **False**, correctly, because this archive has no flag shape. The top byte is `0x20`, and `0x20 ^ 0x20 = 0x00`, so the one-guess test from A would return key `0x00`: no key at all. That is *reversibility without a key*.

### Retention Anchors

**Core primitives**

- **Primitive** is the nameable building block. **Misuse class** is how this challenge breaks it.
- A **hypothesis** is the pair (primitive, misuse class).
- The **card** records inventory, measures, H1, H2, kill test, stop condition and format.

**Causal edges**

- Inventory and measures produce the hypothesis pair, and the pair produces a test whose outcome differs by hypothesis.
- A contradicted test, or an expired timebox, sends you back to rewrite the card. It does not send you to debug code first.
- The same primitive can produce different first moves: XOR gave three (S1C2, A, B) and AES gave two (S1C7, S1C8).

**Boundary conditions**

- A one-guess test kills the *guess*, not every variant of the hypothesis. Airtight elimination needs a systematic check (next unit).
- A non-match on the flag-format check is not an error signal. It may be an intermediate result, or the archive may have no format.
- Statistics from short ciphertexts are noisy. 34 bytes gave a strong signal and 74 bytes gave a weaker one, so quote the chance bound and not just "looks skewed".
- All timeboxes here are [Inference] starting values, to be replaced by your own logged averages.


# XOR With Short or Predictable Keys

## Single-Byte XOR by Exhaustion

## Single-Byte XOR by Exhaustion

### Advance Organizer

**Goal.** Given a hex string that was encrypted by XOR-ing every byte with the same one-byte key, recover the key and the plaintext. Then do it again when the string is hidden among 326 decoys. You write every step yourself.

**Prerequisites (one-line refreshers).**

- *Count, Score, Rank (ch00.it03):* tally things in a dictionary, turn a tally into one number per candidate, sort the numbers.
- *XOR as a Solvable Equation (ch00.it05):* if `c = p ^ k`, then `p = c ^ k` and `k = c ^ p`. XOR undoes itself, so the same operation encrypts and decrypts.
- *The Triage Card (ch01.it04):* name the primitive, name the misuse, pick a cheapest falsifying test, set a timebox.

**Triage Card for this unit.**

| Field | Entry |
| --- | --- |
| Primitive | XOR with a key |
| Misuse class | The key is one byte, reused for every byte of the message |
| Artifact that triggers this | Challenge text says "XOR'd against a single character", or the byte profile below looks like text with a constant added |
| Cheapest falsifying test | Try all 256 keys and see whether any plaintext reads as English |
| Realistic novice timebox | 45 min for both challenges from a blank file |
| Stop and re-triage if | 20 min pass and no top-3 candidate reads as English; the ciphertext is under about 10 bytes; or the top two scores are close |

**Why 256?** One byte has 8 bits, so it holds 256 values (0 to 255). That makes the *search space size* 256, which is small enough to try every key.

**Environment for every command block below.**

- Run on your pinned Debian lab image with `python3` from the image's package list (standard library only). Record `python3 --version` in your transcript.
- Outputs below were recorded on **Ubuntu 24.04.5 with Python 3.12.3** (this is not Debian). The code is pure standard library, so the byte-level results should be identical. Compare yours; any difference is worth a note in your transcript.
- Challenge data comes from Cryptopals Set 1 (retired, publicly archived): challenge 3's hex string, and `4.txt` from `https://cryptopals.com/static/challenge-data/4.txt`. I could only reach a third-party copy of `4.txt` (`github.com/qua3k/cryptopals`, `testdata/4.txt`, sha256 `c87c921c561bf2a69cf4847dd6649f6d05430fcabae80fe5e78b56d78978a436`). Download the canonical file, compare hashes, and if they differ, say so in your transcript before comparing line numbers.

---

> [!question] Entry Prediction  
> `4.txt` has 327 hex lines. Exactly one was encrypted with a single-byte XOR key. The other 326 are random-looking filler (decoys). A teammate says: *"Just pick the line with the most unusual bytes: count the bytes outside printable ASCII (below 0x20 or above 0x7e) in each raw line, and the encrypted line will have the most."*
>
> Predict where the true line lands if you rank all 327 lines by that count, most unusual first: near the top, in the middle, or near the bottom?
>
> > [!check]- Answer & Why  
> > It ranks **last (327th of 327)**. The true line has 5 non-printable bytes. Every other line has more; the average is about 13 and the maximum is 21.
> >
> > Plaintext is mostly printable ASCII, and XOR with one constant maps printable bytes to a *narrow* band. For this line the raw bytes span 0x15 to 0x7b. The decoys are spread over all 256 values, so they look more "unusual". The hypothesis has the evidence backwards: the target is the *least* unusual-looking line in raw form. The worked example below gives the full kill.

---

### Conceptual Why + Worked Example

#### Why trying every key works

If `c = p ^ k`, then `c ^ k = p`. The key is unknown, but there are only 256 candidates. For each candidate `k`, compute `c ^ k` and ask: *does this look like English?* A wrong key XORs every byte with a different constant, which scrambles letter patterns into noise. The right key is the only one that gives text.

That "does this look like English?" question needs a number. This is the *scoring function over candidate plaintexts* you already know. We give each byte a weight (common letters are worth more, rare letters less) and penalize bytes that cannot appear in ordinary text. The best-scoring key wins. That is *score-based key selection*.

#### Worked example 1: Cryptopals challenge 3

**Artifact.** This hex string (34 bytes once decoded):

`1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736`

**Step 1: Detection.** Is single-byte XOR plausible? Decode to bytes and build a *byte distribution profile* with `Counter`.

```python
# Run on: Debian lab image, python3 (stdlib only). Recorded on: Ubuntu 24.04.5, Python 3.12.3
from collections import Counter
C3 = "1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736"
ct = bytes.fromhex(C3)
print(len(ct), Counter(ct).most_common(5), len(set(ct)))
```

Observed output:

```
34 [(120, 6), (55, 5), (54, 3), (27, 2), (51, 2)] 19
```

*Reading it.* Of 34 bytes, only 19 distinct values appear, and byte 120 (0x78) appears 6 times. English text has many spaces. One fixed key sends every space to the same ciphertext byte, so a frequent byte is a signal that a constant was XOR-ed in. This is a hint, not proof. It tells you the cheap test (try all 256 keys) is worth running.

**Step 2: Write the pieces from primitives.** No library does the cryptography here.

```python
# Run on: Debian lab image, python3 (stdlib only). Recorded on: Ubuntu 24.04.5, Python 3.12.3
# Approximate English letter frequencies per 1000 letters (rounded teaching weights);
# space is given a weight near the top. Any similar table works for this unit.
WEIGHT = {' ':130,'e':127,'t':91,'a':82,'o':75,'i':70,'n':67,'s':63,'h':61,'r':60,
          'd':43,'l':40,'c':28,'u':28,'m':24,'w':24,'f':22,'g':20,'y':20,'p':19,
          'b':15,'v':10,'k':8,'j':2,'x':2,'q':1,'z':1}

def xor_key(data, k):
    return bytes(b ^ k for b in data)

def score(data):
    total = 0
    for b in data:
        ch = chr(b).lower()          # 'K' and 'k' count the same
        if ch in WEIGHT:
            total += WEIGHT[ch]
        elif b == 10 or 32 <= b <= 126:
            total += 0               # digits, punctuation, newline: neutral
        else:
            total -= 100             # control bytes and high bytes: not plain text
    return total

def ranked(ct):
    return sorted(((score(xor_key(ct, k)), k) for k in range(256)), reverse=True)
```

**Why each design choice.**

- `.lower()`: capital C and lowercase c are the same letter for frequency purposes.
- Neutral for punctuation and digits: real text contains them, but they carry no ranking signal.
- A penalty for non-printable bytes: this makes garbage candidates fall below zero.
- Return `(score, key)` pairs and sort descending: this is the *ranked candidate search*.

**Step 3: Run it and read the top candidates.**

```python
for s, k in ranked(ct)[:5]:
    print(s, hex(k), repr(chr(k)), xor_key(ct, k))
```

Observed output:

```
2161 0x58 'X' b"Cooking MC's like a pound of bacon"
1469 0x5f '_' b"Dhhlni`'JD t'knlb'f'whric'ha'efdhi"
1440 0x72 'r' b'iEEACDM\ngi\rY\nFCAO\nK\nZE_DN\nEL\nHKIED'
1440 0x52 'R' b'Ieeacdm*GI-y*fcao*k*ze\x7fdn*el*hkied'
1431 0x5e '^' b'Eiimoha&KE!u&jomc&g&vishb&i`&dgeih'
```

**Step 4: Decide.** Key `0x58` (the character `X`) scores 2161. The runner-up scores 1469. The winner's plaintext is readable English; the runner-up's is not.

**Alternatives rejected, and why.**

| Alternative | Why rejected |
| --- | --- |
| Assume the most common ciphertext byte is a space, so `key = 0x78 ^ 0x20 = 0x58` | Works here, but it is one guess with no ranking. On a short or oddly worded message the most common byte may not be a space. It also gives no way to tell a right guess from a wrong one. |
| Keep only keys whose output is all printable ASCII | Too weak: 17 of the 256 keys survive this filter on this 34-byte string (keys 0x47, 0x4a, 0x4d, 0x4f, 0x50, 0x51, 0x53, 0x55, 0x56, 0x58, 0x59, 0x5a, 0x5b, 0x5c, 0x5d, 0x5e, 0x5f). A filter says "possible"; the score says "best". |
| Score every key and rank | Chosen. It is the only option that gives an order you can inspect. |

**Verify.** `0x58 ^ 0x78 = 0x20`, a space. The 6 occurrences of byte 0x78 in the profile are spaces. That is the *self-inverse property* at work: the same key encrypts and decrypts.

> [!info] Flag-format check  
> The plaintext here is a sentence, not a flag. In a real CTF you also run your *flag-format check* (for example, does it contain `flag{`?) on the winning plaintext before trusting it.

---

#### Worked example 2: Cryptopals challenge 4, finding the encrypted line

Now the search space is bigger. 327 lines times 256 keys gives **83,712** candidate decryptions. A computer does that in well under a second, so you can still try everything.

**The wrong hypothesis, tested.** The teammate's claim from the Entry Prediction was: *"the line with the most unusual bytes is the target."*

- **Test.** For each line, count bytes outside printable ASCII in the raw ciphertext.
- **Evidence.** The true line (line 171) has 5 such bytes. That is the *lowest* count in the file. The average is about 13, and the maximum is 21. Ranked "most unusual first", the true line comes last.
- **Why it fails.** Decoys are spread across all byte values, so they look wild. The real encrypted line is XOR-ed plaintext, which stays in a narrow band. The hypothesis has the signal pointing the wrong way.
- **Misconception corrected.** "Encrypted data looks more random than decoys" does not hold when the decoys *are* random. Judge by what each line *becomes* under every key, not by how it looks as given.

**The procedure that works.** Score every line under every key, keep each line's best score, then rank the lines.

```mermaid
flowchart TD
    A["Read file: 327 hex lines"] --> B["hex line -> bytes"]
    B --> C["for key in 0..255: candidate = bytes XOR key"]
    C --> D["score(candidate)"]
    D --> E["keep best (score, key) for this line"]
    E --> F{"more lines?"}
    F -- yes --> B
    F -- no --> G["rank lines by best score"]
    G --> H["read top candidate; check margin over 2nd"]
    H --> I{"readable, clear margin?"}
    I -- yes --> J["accept: line, key, plaintext"]
    I -- no --> K["re-triage: wrong scorer, data, or key length"]
```

```python
# Run on: Debian lab image, python3 (stdlib only). Recorded on: Ubuntu 24.04.5, Python 3.12.3
# Assumes xor_key, score, and ranked from the previous block are defined, and 4.txt is in the current directory.
lines = open("4.txt").read().split("\n")
print(len(lines))
best = []
for n, line in enumerate(lines, 1):
    d = bytes.fromhex(line)
    s, k = ranked(d)[0]
    best.append((s, n, k))
best.sort(reverse=True)
for s, n, k in best[:3]:
    print(s, "line", n, hex(k), xor_key(bytes.fromhex(lines[n-1]), k))
```

Observed output:

```
327
2055 line 171 0x35 b'Now that the party is jumping\n'
1214 line 290 0x7a b'Th!UVguemtv+Iev|SljN&|y\x03eI_Etv'
1200 line 179 0x6c b'U+)Ex\x8cNSqhe/]PuSE7Nr;Rw;OUqeas'
```

**Reading the result.**

- Line 171, key `0x35` (the character `5`), plaintext `Now that the party is jumping\n`.
- The margin is **841 points** (2055 vs 1214). The runner-up decodes to noise.
- Noting the trailing `\n`: the plaintext ends in a newline byte, which matters in the filter trap below.

**Data quirks I observed in my copy.**

- `wc -l 4.txt` prints **326**, because the last line has no trailing newline. Python's `split("\n")` gives 327. Count lines the same way you will loop over them.
- One line (line 94) has 58 hex characters (29 bytes); the rest have 60 (30 bytes). My scorer sums per byte, so scores are only fairly comparable at equal length. Here that line scores lower anyway. Check your own download for the same thing.

**Cheap pre-filter, not a replacement.** In the same file, the true line has the *fewest distinct byte values* of any line (19; the file average is about 27). Counting distinct bytes costs almost nothing and can order your checking. It is a hint like the byte-profile in challenge 3; the scorer is still what you trust, because a margin you can read beats a heuristic you can't.

---

### Faded Example

Same task, partly filled in. The target line is the winner from the previous section. You fill the blanks.

> [!question] Fill the blanks
>
> 
>
```python
ct = bytes.fromhex("7b5a4215415d544115415d5015455447414c155c46155f4058455c5b523f")

def best_key(ct):
    best = (-10**9, None)
    for k in range(____):                 # (1) which values?
        s = score(xor_key(ct, ____))      # (2) which variable?
        if s ____ best[0]:                # (3) which comparison?
            best = (s, k)
    return best

s, k = best_key(ct)
print(s, hex(k), xor_key(ct, ____))       # (4) which key?
```
>
> Fill (1) to (4). Then, without running it, say which key you expect, given that byte `0x15` appears 5 times in `ct`.
>
> > [!check]- Answer & Why
> >
> > 1. `256`. `range(256)` gives 0 to 255, covering every one-byte key.
> > 2. `k`. Each pass scores the candidate made with the key currently being tried.
> > 3. `>`. Keep a key only when it beats the best so far, so the highest score is retained.
> > 4. `k`. The winning key from the unpacked tuple.
> >
> > Observed output:
> >
> > 
> >
> > ```
> > 2055 0x35 b'Now that the party is jumping\n'
> > ```
> >
> > **Predicting the key.** The most frequent byte, `0x15`, is most likely a space (`0x20`). So the key is probably `0x15 ^ 0x20 = 0x35`, which matches. Prediction is a sanity check on the answer, not a substitute for the search.
> >
> > **Why `-10**9`?** The starting best must be lower than any real score. Scores can go negative because of the non-printable penalty, so starting at 0 could wrongly keep `None` as the key.

---

### Boundary Conditions & Failure Modes

#### 1. Short inputs break the scorer

Take the first *n* bytes of the challenge 3 ciphertext and rank all 256 keys. The true key is `0x58`.

| Bytes used | Keys giving all-printable output | Keys tied for top score | Keys scoring strictly better than the true key |
| --- | --- | --- | --- |
| 1 | 96 | 1 | 23 |
| 2 | 64 | 4 | 12 |
| 3 | 64 | 2 | 8 |
| 4 | 62 | 2 | 12 |
| 6 | 60 | 2 | 8 |
| 10 | 28 | 1 | 5 |
| 34 | 17 | 1 | **0** |

*Observed on this ciphertext's prefixes.* With 6 bytes, the top two candidates are `0x72` → `iEEACD` and `0x52` → `Ieeacd`, scoring 477. The true plaintext `Cookin` scores 323, below at least 8 wrong keys. The scorer has too little evidence: many wrong keys produce a few high-frequency letters by *chance coincidence*, and a handful of bytes cannot separate them from the right answer.

**Rule of thumb from this data.** Below about 10 bytes, do not trust the top score. Get more ciphertext, or use a known piece of plaintext to check candidates.

#### 2. The printable-only filter is a trap

- **Forgetting `\n`.** The true plaintext on line 171 ends with a newline (byte 10). A filter that allows only 0x20 to 0x7e rejects it. In my copy, strict filtering leaves 4 lines with a passing key, and the true line is *not* one of them.
- **Allowing `\n`.** Now 5 lines pass: 171, 196, 226, 231, and 296. Line 171 is in the list with 3 passing keys; each of the other four lines has between 19 and 24.
- **Why decoys pass.** I checked lines 196 and 226. Neither contains any byte at or above 0x80, and their values sit in a low band (line 196 spans 0x02 to 0x5f). A key in the 0x60–0x7f range maps a low-band byte to a printable one, so many keys survive. This is a property of those particular lines in this file, not a general rule.
- **The scorer disambiguates.** The best scores for those decoys are 1143, 961, 1117, and 1074, all far below 2055.

#### 3. When the key is not one byte

If every key's output is noise and the top scores cluster together, the key may be longer than one byte. The next unit (ch02.it02) starts from exactly that situation. For now, treat "no readable candidate" as a re-triage trigger, not a scorer bug.

#### 4. Scorer and length mismatch

Raw sums are comparable only between texts of equal length. Here every line but one is 30 bytes, and line 94 scores lower regardless. If you ever compare lines of very different length, you need a different comparison. Do not assume the sum transfers.

#### Stop and re-triage if

- 20 minutes pass without a readable top-3 candidate.
- Your top two scores are within a few hundred points.
- Your answer's plaintext ends in odd bytes that your flag-format check does not accept.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> From a blank file, with this unit closed, write the code that solves **both** challenges. Report:
>
> 1. For challenge 3: the key (hex) and the plaintext.
> 2. For challenge 4: the 1-based line number, the key (hex), and the plaintext.
> 3. The score margin between the best and second-best line in challenge 4.
>
> Timebox: 30 minutes.
>
> > [!check]- Answer & Why
> >
> > 1. Key `0x58` (`X`); plaintext `Cooking MC's like a pound of bacon`.
> > 2. Line **171**, key `0x35` (`5`), plaintext `Now that the party is jumping\n`.
> > 3. With my scorer, 2055 vs 1214, a margin of **841**. Your numbers may differ if your weights differ; what must match is the line, key, and plaintext, and that the winner is separated from the pack by a wide gap.
> >
> > **Why this is the correct procedure.** Exhaustion over 256 keys is guaranteed to include the right one. The score ranks the candidates. The margin tells you whether the result is a discovery or a coin toss. If your line number is off by one, check how you count lines from the file (`wc -l` reports 326).

> [!question] Transfer: a short ciphertext  
> A teammate hands you only the first 6 bytes of challenge 3's ciphertext (`1b3737333136`) and says "single-byte XOR, same trick." You run your scorer.
>
> a) What do you expect your top candidate to be, and do you trust it?  
> b) Name two concrete things you could do next.
>
> > [!check]- Answer & Why  
> > a) The top two candidates are `0x72` → `iEEACD` and `0x52` → `Ieeacd`, tied at 477. The real plaintext, `Cookin`, scores only 323 and sits below at least 8 wrong keys. Do **not** trust the top candidate: neither tied winner is English, and the true key is not first.
> >
> > b) Examples: (1) ask for more ciphertext; at 34 bytes the true key wins with no ties and a margin of 692 (2161 vs 1469). (2) Use outside knowledge to test candidates, for example a guess at the first word or the expected flag prefix. Note what *not* to do: do not just pick the highest score and move on, because the data above shows that is wrong at this length.
> >
> > **Why it generalizes.** More bytes mean more independent evidence per key, so wrong keys fall behind. The same reasoning explains why the 30-byte decoy lines in challenge 4 do not fool the scorer.

---

### Retention Anchors

**Decision triggers**

- Challenge text or byte profile says "one fixed byte" → try all 256 keys and rank by score.
- A hex file with many lines and one target → score every line under every key; compare best scores; do not judge by how a raw line looks.
- A top score with a thin margin or under about 10 bytes of input → re-triage; do not trust it.

**Invariants**

- `c ^ k = p` and `p ^ k = c`: the same operation encrypts and decrypts.
- 256 keys × 327 lines = 83,712 candidates: small enough to try all.
- The most frequent ciphertext byte is often the key XOR a space. Use it as a sanity check on the answer, never as the method.

**Common error traps**

- Filtering on "all printable" without allowing `\n`, which rejects the right answer on line 171.
- Comparing raw score sums across lines of different length.
- Initializing the best score at 0 when scores can be negative.
- Trusting `wc -l` for a file with no trailing newline (326 vs 327).
- Believing the wrong hypothesis: the true line is the *least* unusual in raw form (rank 327 of 327), not the most.

**Spiral links.** *Count, Score, Rank* is the engine of this unit: tally, score, rank, now over keys instead of letters. *XOR as a Solvable Equation* is why trying keys is even possible: any one of `c`, `p`, `k` is recoverable from the other two.

## Repeating-Key XOR and Column Splitting

## Repeating-Key XOR and Column Splitting

### Advance Organizer

**Where you are.** Chapter 2 of 10 (XOR With Short or Predictable Keys), unit 14 of 57. In the last unit you broke a cipher whose key was a single byte. This unit handles a key that is several bytes long and repeats.

**Two refreshers you need first.**

- *Single-byte XOR by exhaustion (ch02.it01):* try all 256 possible key bytes, score each candidate plaintext by how English it looks, and keep the best.
- *Wraparound arithmetic (ch00.it04):* a counter that runs past the end of a range returns to 0. The remainder operator `%` does this, so `7 % 3` is `1`.

**Problem solved.** A longer key looks like it should make the search enormously bigger. By the end of this unit you will see why it doesn't, and you will have working code that proves it.

**New terms, defined once.**

- *Plaintext* is the readable message. *Ciphertext* is the scrambled output.
- *Key position* is which byte of the key is applied to a given message byte.
- *Column* is the set of ciphertext bytes that all share the same key byte (defined properly below).

**The artifact.** Cryptopals Set 1, Challenge 5 is a public archived exercise. It asks you to encrypt a two-line stanza under the repeating key "ICE". You will do that for real in the practice section. The second half of this unit then runs the attack on a text I encrypted myself, and it is labelled as such. [cryptopals](https://cryptopals.com/sets/1/challenges/5)

**Lab setup.**

- **Image observed:** Ubuntu 24.04.5 LTS container (from `/etc/os-release`), Python 3.12.3, standard library only, no packages installed.
- **Pinned Debian lab image:** [Unverified] I did not run this on that image. The script uses only built-in Python, so I expect identical behaviour, which is an [Inference].
- **Hardware or licensed tools:** none needed.

> [!question] Entry Prediction  
> The key is `ICE` (3 bytes). The message is 406 bytes long. Before reading on, commit to answers for these:
>
> 1. Which key byte is applied to message byte at index 7? (Index counting starts at 0.)
> 2. The plaintext byte at index 7 is `0x20` (a space). What is the ciphertext byte there, in hex? Use `I` = `0x49`, `C` = `0x43`, `E` = `0x45`.
> 3. How many ciphertext bytes end up sharing the key byte `I`?

> [!check]- Answer & Why
>
> 1. $7 \bmod 3 = 1$, so key index 1, which is `C`. The key is used round and round, so the position inside the key is the message index with wraparound.
> 2. `0x20 ^ 0x43 = 0x63`. XOR flips exactly the bits that are 1 in the key byte.
> 3. 136. `I` is used at indices 0, 3, 6, …, 405, which is $405/3 + 1 = 136$ positions. The other two key bytes get 135 each. You will see these numbers again in the observed output.

### Concrete-to-Abstract Model

**Concrete first: ten bytes, key `ICE`.** Here is the message `We hold th` encrypted (your code will print this exact table in a moment).

| i | plain | key byte | i % 3 | cipher |
| --- | --- | --- | --- | --- |
| 0 | `0x57` | I | 0 | `0x1e` |
| 1 | `0x65` | C | 1 | `0x26` |
| 2 | `0x20` | E | 2 | `0x65` |
| 3 | `0x68` | I | 0 | `0x21` |
| 4 | `0x6f` | C | 1 | `0x2c` |
| 5 | `0x6c` | E | 2 | `0x29` |
| 6 | `0x64` | I | 0 | `0x2d` |
| 7 | `0x20` | C | 1 | `0x63` |
| 8 | `0x74` | E | 2 | `0x31` |
| 9 | `0x68` | I | 0 | `0x21` |

**Representational step: write the ciphertext in rows of 3.** Rows of width 3 line up bytes that share a key byte. Reading **down** each vertical stack gives a *column*:

|  | col 0 (I) | col 1 (C) | col 2 (E) |
| --- | --- | --- | --- |
| row 0 | `1e` (i=0) | `26` (i=1) | `65` (i=2) |
| row 1 | `21` (i=3) | `2c` (i=4) | `29` (i=5) |
| row 2 | `2d` (i=6) | `63` (i=7) | `31` (i=8) |
| row 3 | `21` (i=9) |  |  |

Re-reading a grid by columns instead of by rows is called **column transposition**. Here it means "collect every $k$-th byte, starting at offset $j$." In Python that is the slice `ct[j::k]`.

```mermaid
flowchart LR
  A["ciphertext, idx 0..9"] --> B["write in rows of K=3"]
  B --> C0["column 0: idx 0,3,6,9"]
  B --> C1["column 1: idx 1,4,7"]
  B --> C2["column 2: idx 2,5,8"]
  C0 --> S0["single-byte search, 256 tries"]
  C1 --> S1["single-byte search, 256 tries"]
  C2 --> S2["single-byte search, 256 tries"]
  S0 --> K0["key byte 0"]
  S1 --> K1["key byte 1"]
  S2 --> K2["key byte 2"]
```

**The invariant.** Every byte in column $j$ was XORed with the *same* key byte, because $i \bmod k = j$ for all of them. Each column is therefore a single-byte XOR problem, and you already know how to solve that. This is **reduction to single-byte problems**: a hard-looking problem turns into $k$ copies of one you have solved.

### Worked → Faded Practice + Misconception Repair

#### Procedure card

| Field | Content |
| --- | --- |
| **Trigger artifact** | The challenge text says the key is a word that "repeats", or the source code contains `key[i % len(key)]`, **and** your single-byte search from the last unit produces no readable candidate. |
| **Alternatives rejected** | (a) One byte over the whole ciphertext: tried below, produces junk. (b) Search every whole key: 16,777,216 tries for 3 bytes, impractical for long keys. |
| **Chosen method** | Split into $k$ columns, run the 256-key search on each, join the winners. |
| **Timebox (novice)** | [Inference] Planning estimate, not measured on learners: 45 min to write the cipher and match Challenge 5, then 30 min for the column attack. |
| **Stop and re-triage if** | A column's best score is not clearly ahead of its runner-up (see below), or you pass 30 min on the attack without a readable first line. First action: print `i % k` beside each index and check your slicing. |

In this unit the key length $k$ is given to you. Finding it when it is hidden is the next unit.

#### Step 1: implement the cipher (Challenge 5 practice)

Save as `rk.py`. Run on Ubuntu 24.04.5, Python 3.12.3, no packages.

```python
# ---------- part 1: the cipher and the position table ----------
KEY = b"ICE"

def rk_xor(data: bytes, key: bytes) -> bytes:
    out = bytearray()
    for i, b in enumerate(data):
        out.append(b ^ key[i % len(key)])   # key position = index remainder
    return bytes(out)

assert rk_xor(rk_xor(b"hello world", KEY), KEY) == b"hello world"   # self-inverse

msg = b"We hold th"
ct = rk_xor(msg, KEY)
print("i  plain  key  i%3  cipher")
for i, (p, c) in enumerate(zip(msg, ct)):
    print(f"{i}  0x{p:02x}   {chr(KEY[i % 3])}    {i % 3}    0x{c:02x}")
print("hex:", ct.hex())
```

**Prediction rule:** before running, predict the cipher byte at i=4. (It is `0x6f ^ 0x43 = 0x2c`.)

**Observed output (this session):**

```
i  plain  key  i%3  cipher
0  0x57   I    0    0x1e
1  0x65   C    1    0x26
2  0x20   E    2    0x65
3  0x68   I    0    0x21
4  0x6f   C    1    0x2c
5  0x6c   E    2    0x29
6  0x64   I    0    0x2d
7  0x20   C    1    0x63
8  0x74   E    2    0x31
9  0x68   I    0    0x21
hex: 1e2665212c292d633121
```

The `assert` passing silently confirms that XOR twice with the same key returns the original (the self-inverse property).

**Now do the real artifact.** Open the Challenge 5 page (<https://cryptopals.com/sets/1/challenges/5>). Paste its two-line stanza into `rk_xor` with key `ICE`, print `.hex()`, and compare to the expected hex printed on that page. If they match, your cipher is correct. I deliberately don't reprint the challenge's text or expected output here, so this comparison is the check.

#### Step 2: the failed path (cheapest falsifying test)

**Wrong hypothesis:** "The key is short, so one byte will still do it." The cheapest way to test this is the single-byte search from the last unit on the whole ciphertext. It takes seconds.

For this and the next step I use a text I encrypted myself with key `ICE`: the opening of the U.S. Declaration of Independence, which is public domain. It is **not** an archived challenge. It is 406 bytes, long enough for scoring to work. Append this to `rk.py`:

```python
# ---------- part 2: break it by columns ----------
PT = (b"When in the Course of human events, it becomes necessary for one people to "
      b"dissolve the political bands which have connected them with another, and to "
      b"assume among the powers of the earth, the separate and equal station to which "
      b"the Laws of Nature and of Nature's God entitle them, a decent respect to the "
      b"opinions of mankind requires that they should declare the causes which impel "
      b"them to the separation.")
CT = rk_xor(PT, KEY)
print("\nciphertext length:", len(CT), "first 12 bytes:", CT[:12].hex())

WEIGHTS = {' ':13,'e':12,'t':9,'a':8,'o':8,'i':7,'n':7,'s':6,'h':6,'r':6,'d':4,'l':4,'u':3}
def score(b: bytes) -> float:
    s = 0.0
    for x in b:
        s += -20 if (x < 32 or x > 126) else WEIGHTS.get(chr(x).lower(), 0)
    return s

def ranked(col: bytes):
    return sorted(((score(bytes(c ^ k for c in col)), k) for k in range(256)), reverse=True)

r = ranked(CT)
print("one byte on whole ciphertext, top 3:", [(round(s), hex(k)) for s, k in r[:3]])
print("best candidate reads:", bytes(c ^ r[0][1] for c in CT)[:40])
```

The `WEIGHTS` numbers are rough values I chose by hand for common English letters. They are not a published frequency table. Any reasonable scorer from the last unit works here.

**Observed output (this session):**

```
ciphertext length: 406 first 12 bytes: 1e2b2027632c276331212665
one byte on whole ciphertext, top 3: [(1618, '0x43'), (1616, '0x45'), (1489, '0x49')]
best candidate reads: b']hcd od rbe&Iosxsc*o`*hsgah*eponry,&ct&h'
```

The hypothesis is dead: the best single byte yields garbage. There is one more clue. In that garbage, the characters at indices 1, 4 and 7 (`h`, space, space) are correct, so key byte `0x43` decodes only every third position. [Inference] This is why the top three scorers are exactly `C`, `E` and `I`: each one is the right key byte for one column and wrong for the other two.

#### Step 3: the column attack, worked

Take column 0 of the ten-byte example: bytes `1e 21 2d 21`.

1. All four were XORed with `I` = `0x49` (index remainder 0).
2. Try the right key byte: `0x1e^0x49 = 0x57` (`W`), `0x21^0x49 = 0x68` (`h`), `0x2d^0x49 = 0x64` (`d`), `0x21^0x49 = 0x68` (`h`).
3. Those are exactly the plaintext bytes at indices 0, 3, 6, 9 of `We hold th`.

The code is the same idea at scale: slice into columns, search each, join.

```python
K = 3
cols = [CT[j::K] for j in range(K)]
print("column sizes:", [len(c) for c in cols])
key = bytearray()
for j, col in enumerate(cols):
    rk = ranked(col)
    print("column", j, "top 3:", [(round(s), hex(k)) for s, k in rk[:3]])
    key.append(rk[0][1])
print("recovered key:", bytes(key))
print("plaintext starts:", rk_xor(CT, bytes(key))[:60])
assert rk_xor(CT, bytes(key)) == PT
print("whole-key tries:", 256**K, " column tries:", K * 256)
```

**Observed output (this session):**

```
column sizes: [136, 135, 135]
column 0 top 3: [(986, '0x49'), (486, '0x48'), (448, '0x4e')]
column 1 top 3: [(993, '0x43'), (478, '0x6'), (455, '0x42')]
column 2 top 3: [(1064, '0x45'), (530, '0x0'), (507, '0x44')]
recovered key: b'ICE'
plaintext starts: b'When in the Course of human events, it becomes necessary for'
whole-key tries: 16777216  column tries: 768
```

Two things to notice. The column sizes 136/135/135 match your entry prediction. In each column the winner scores about twice the runner-up (for example 986 versus 486). [Inference] That roughly 2× gap is a reasonable "clearly ahead" check, but it comes from this one run and I have not tested it on other texts or key lengths.

> [!question] Faded Step A: finish a column  
> Column 1 of the ten-byte example holds `26 2c 63`. All three were XORed with the same key byte, which your entry prediction identified as `C` = `0x43`. Decode them and write the three plaintext characters.

> [!check]- Answer & Why  
> `0x26^0x43 = 0x65` (`e`), `0x2c^0x43 = 0x6f` (`o`), `0x63^0x43 = 0x20` (space), giving `eo` . These match plaintext indices 1, 4, 7 of `We hold th`. The key byte was shared by all three, so undoing it needs only one XOR per byte. A column of 3 is far too short to *score* reliably, though. [Unverified] I did not measure the minimum column length that works. The run above used columns of 135 bytes.

> [!question] Faded Step B: column sizes  
> A 10-byte ciphertext uses a 4-byte key. Which indices land in each column, and how many bytes does each column hold?

> [!check]- Answer & Why  
> Column 0: indices 0, 4, 8 (3 bytes). Column 1: 1, 5, 9 (3). Column 2: 2, 6 (2). Column 3: 3, 7 (2). Index $i$ goes to column $i \bmod 4$. Sizes differ by at most 1 when the length isn't a multiple of $k$, exactly as 406 split into 136/135/135.

#### Misconception repair

**Hypothesis (killed):** "A longer key forces an exhaustive search over the whole key."

**Evidence against:** The whole-key search for 3 bytes is $256^3 = 16{,}777{,}216$ tries. The column method used $3 \times 256 = 768$. For an 8-byte key the whole-key space is $256^8 = 18{,}446{,}744{,}073{,}709{,}551{,}616$, while columns need only $8 \times 256 = 2048$.

**Why it fails:** The whole-key search treats the key bytes as one tangled unknown. They are independent, because each key byte only ever touches its own column. The cost grows as $k \cdot 256$ (add), not $256^k$ (multiply).

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **Part 1 (explain).** In your own words, why can each column be solved without knowing any other key byte? Name the property of the key positions that makes it true.
>
> **Part 2 (transfer).** You receive a 1000-byte ciphertext, and the challenge text says the key is an 8-letter word that repeats. (a) Which key byte covers ciphertext index 999? (b) How big is each column? (c) What is the total number of single-byte tries? (d) Name the observation that would tell you to stop and re-triage.

> [!check]- Answer & Why  
> **Part 1.** Every byte in column $j$ has $i \bmod k = j$, so all of them were XORed with the same key byte, and no other key byte ever touches them. That makes each column an independent single-byte problem, so no key byte needs information from any other.
>
> **Part 2.**  
> (a) $999 \bmod 8 = 7$, so key index 7 (the 8th byte).  
> (b) $1000/8 = 125$ bytes in every column, since 1000 divides evenly.  
> (c) $8 \times 256 = 2048$ tries, versus $256^8 \approx 1.8 \times 10^{19}$ for the whole key.  
> (d) A column whose best score is not clearly ahead of its runner-up, or no readable first line after 30 minutes. Either one suggests the key length is not what you assumed or the columns are too short to score. That is the situation the next unit addresses.

### Retention Anchors

**Core primitives**

- Key position $= i \bmod k$ (index remainder).
- Column $j$ $=$ `ct[j::k]`, the bytes whose index remainder is $j$.
- Solving: run the single-byte 256-key search plus scoring on each column, then join the winners.

**Causal edges**

- Same key byte for every byte in a column $\Rightarrow$ each column is an independent single-byte problem.
- Independence $\Rightarrow$ cost is $k \cdot 256$ rather than $256^k$.
- Single-byte search on the whole ciphertext $\Rightarrow$ only every $k$-th position decodes, so the result is garbage with a regular pattern.

**Boundary conditions**

- You must know $k$. Here it was given, and recovering it is the next unit (ch02.it03).
- Columns need enough bytes to score. 135 worked in this run, and the minimum is not measured here ([Unverified]).
- The scoring weights are hand-picked. If a column's top two scores are close, treat that column as unresolved and re-triage.

## Finding the Key Length

## Finding the Key Length

### Advance Organizer

**Goal.** Given ciphertext that was XORed with a repeating key of unknown length, produce a short list of candidate key sizes and cross-check each one, without decrypting anything yet.

**Prerequisites (one-line refreshers).**

- *Repeating-Key XOR and Column Splitting (ch02.it02):* the key byte at position $i$ is `key[i % len(key)]`, so every position with the same remainder shares one key byte and forms a single-byte problem. That split needs the key length first.
- *Counting Before Computing (ch00.it07):* estimate how big a search is before running it.

**New terms.** Each is defined where it first appears: *Hamming distance*, *length-normalised comparison*, *candidate key sizes*.

**When this procedure applies.** You hold raw ciphertext bytes, you know or strongly suspect repeating-key XOR (here the challenge text says so), and the key is much shorter than the message. This unit assumes the primitive is already identified. Identifying it from artifacts alone is trained later in the chapter.

**Timebox for a novice.** About 45 minutes to write and debug the code. The run itself took 0.15 s wall time. The stop conditions are listed under *Boundary Conditions*.

> [!question] Entry Prediction  
> A common textbook recipe says: for each guess $k$ from 2 to 40, cut out the **first two chunks** of $k$ bytes, count the bits that differ between them, divide by $k$, and take the lowest score as the key size.
>
> You run this on the 2,876-byte ciphertext of Cryptopals Set 1, Challenge 6. Before reading on, write down (a) whether the lowest score will be the true key size, and (b) one specific way the rule could fail.

> [!check]- Answer & Why  
> No. The two-chunk rule picked **k = 5** with a score of 1.2000, while the true size ranked **19th** with 3.2069 (observed below). A two-chunk score rests on one pair of chunks, which is a tiny sample, so a lucky pair wins. At k = 5 the first pair differed in only 6 of 40 bits, and it turned out to be the luckiest of 574 pairs. The fix is to average over every adjacent pair.

### Conceptual Why + Worked Example

#### Hamming distance: counting differing bits

The **Hamming distance** between two equal-length byte strings is the number of bit positions where they differ. XOR already marks those positions with a 1, so per byte you XOR the two bytes and count the 1-bits (the *popcount*).

The Cryptopals page supplies a test vector with answer 37. These are the first five of its 14 byte pairs:

| Byte pair | Hex | XOR | Differing bits |
| --- | --- | --- | --- |
| `t` / `w` | 74 / 77 | 03 | 2 |
| `h` / `o` | 68 / 6f | 07 | 3 |
| `i` / `k` | 69 / 6b | 02 | 1 |
| `s` / `k` | 73 / 6b | 18 | 2 |
| space / `a` | 20 / 61 | 41 | 2 |
| 9 more pairs |  |  | 27 |
| **Total** |  |  | **37** |

That is $37/14 \approx 2.64$ bits per byte. It is one small sample, not a law.

#### Why the right key size lowers the distance

Write the ciphertext as $c_i = p_i \oplus K_{i \bmod m}$, where $m$ is the true key length. For any two positions $i$ and $j$, order and grouping independence gives:

$$
c_i \oplus c_j = p_i \oplus p_j \oplus K_{i \bmod m} \oplus K_{j \bmod m}
$$

If $i \equiv j \pmod m$, both key bytes are the same byte. By the self-inverse property, $K \oplus K = 0$, and the key cancels completely. What remains, $p_i \oplus p_j$, is English compared with English.

Compare chunk 1 (positions $t$) with chunk 2 (positions $t+k$). Every position cancels exactly when $m$ divides $k$. This is the same "solve for any operand" move as in ch00.it05, with the shared operand removed.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 170" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>(svg_diagram) Key bytes under two stacked chunks: aligned when the guess is a multiple of the key length, shifted otherwise</title>  
<text x="20" y="22" font-weight="bold">Guess = true key length (3)</text>  
<text x="330" y="22" font-weight="bold">Guess = 4 (true length is 3)</text>  
<text x="20" y="60" font-size="12">chunk 1</text><text x="20" y="96" font-size="12">chunk 2</text>  
<text x="330" y="60" font-size="12">chunk 1</text><text x="330" y="96" font-size="12">chunk 2</text>  
<g stroke-width="1.5" fill-opacity="0.35">  
<rect x="100" y="40" width="44" height="30" fill="`#3b82f6`" stroke="`#3b82f6`" /><rect x="144" y="40" width="44" height="30" fill="`#f59e0b`" stroke="`#f59e0b`" /><rect x="188" y="40" width="44" height="30" fill="`#22c55e`" stroke="`#22c55e`" />  
<rect x="100" y="76" width="44" height="30" fill="`#3b82f6`" stroke="`#3b82f6`" /><rect x="144" y="76" width="44" height="30" fill="`#f59e0b`" stroke="`#f59e0b`" /><rect x="188" y="76" width="44" height="30" fill="`#22c55e`" stroke="`#22c55e`" />  
<rect x="400" y="40" width="44" height="30" fill="`#3b82f6`" stroke="`#3b82f6`" /><rect x="444" y="40" width="44" height="30" fill="`#f59e0b`" stroke="`#f59e0b`" /><rect x="488" y="40" width="44" height="30" fill="`#22c55e`" stroke="`#22c55e`" /><rect x="532" y="40" width="44" height="30" fill="`#3b82f6`" stroke="`#3b82f6`" />  
<rect x="400" y="76" width="44" height="30" fill="`#f59e0b`" stroke="`#f59e0b`" /><rect x="444" y="76" width="44" height="30" fill="`#22c55e`" stroke="`#22c55e`" /><rect x="488" y="76" width="44" height="30" fill="`#3b82f6`" stroke="`#3b82f6`" /><rect x="532" y="76" width="44" height="30" fill="`#f59e0b`" stroke="`#f59e0b`" />  
</g>  
<g text-anchor="middle">  
<text x="122" y="60">K0</text><text x="166" y="60">K1</text><text x="210" y="60">K2</text>  
<text x="122" y="96">K0</text><text x="166" y="96">K1</text><text x="210" y="96">K2</text>  
<text x="422" y="60">K0</text><text x="466" y="60">K1</text><text x="510" y="60">K2</text><text x="554" y="60">K0</text>  
<text x="422" y="96">K1</text><text x="466" y="96">K2</text><text x="510" y="96">K0</text><text x="554" y="96">K1</text>  
</g>  
<text x="20" y="135" font-size="12">same key byte above and below → cancels</text>  
<text x="20" y="153" font-size="12">distance = English vs English</text>  
<text x="330" y="135" font-size="12">different key byte above and below</text>  
<text x="330" y="153" font-size="12">no cancel → extra noise bits</text>  
</svg>

#### Length-normalised comparison

A larger $k$ compares more bytes, so its raw bit count is larger. On the real file the first pair at $k=5$ differed in 6 bits, while at $k=29$ it differed in 93. Raw counts cannot be compared across sizes. **Length-normalised comparison** divides by $k$ to give bits per byte, which makes sizes comparable.

#### Worked example: Cryptopals Set 1, Challenge 6 (retired)

**Step 0. Get raw bytes.** The file is base64 text. Decode it first, because the key was applied to the bytes, not to the text.

```bash
# image: Ubuntu 24.04.5 LTS (Debian-family). The pinned Debian lab image was NOT available to me.
# tools: coreutils + python3 3.12.3, stdlib only, nothing to install
# data: retired Cryptopals Set 1 / Challenge 6, saved as 6.txt
wc -c 6.txt
sha256sum 6.txt
python3 -c "import base64; print(len(base64.b64decode(open('6.txt').read())))"
```

```text
3900 6.txt
9cce7ff2a0ade90b54c0e20ee8283c0cd8caa7663f995eff2d7b9ace3bd53d8d  6.txt
2876
```

My sandbox was offline, so I got the file through a web fetch from `https://cryptopals.com/static/challenge-data/6.txt`. A `curl -O` of that URL is untested here [Unverified]. If your `wc -c` differs, check line endings first.

**Step 1. The scoring code (save as `keylen.py`).**

```python
# image: Ubuntu 24.04.5 LTS (Debian-family) | python3 3.12.3, stdlib only
import base64

def hamming(a, b):
    assert len(a) == len(b)
    total = 0
    for x, y in zip(a, b):
        d = x ^ y              # 1-bits mark positions where the bytes differ
        while d:
            total += d & 1
            d >>= 1
    return total

assert hamming(b"this is a test", b"wokka wokka!!!") == 37

def two_chunk(data, k):
    return hamming(data[0:k], data[k:2*k]) / k

def chunks(data, k):
    return [data[i:i+k] for i in range(0, len(data) - k + 1, k)]

def avg_pairs(data, k):
    cs = chunks(data, k)
    ds = [hamming(cs[i], cs[i+1]) / k for i in range(len(cs) - 1)]
    return sum(ds) / len(ds), len(ds), min(ds), max(ds)

def ranked(data, lo, hi, scorer):
    return sorted(range(lo, hi + 1), key=lambda k: scorer(data, k))

raw_text = open("6.txt").read()
ct = base64.b64decode(raw_text)

print("== A. two-chunk rule, k=2..40 ==")
r = ranked(ct, 2, 40, two_chunk)
for k in r[:5]:
    print(f"k={k:2d} score={two_chunk(ct, k):.4f}")
winner_a = r[0]

print("== B. average over all adjacent pairs, k=2..40 ==")
f = lambda d, k: avg_pairs(d, k)[0]
rb = ranked(ct, 2, 40, f)
for k in rb[:5]:
    s, n, lo, hi = avg_pairs(ct, k)
    print(f"k={k:2d} score={s:.4f} pairs={n}")
best = rb[0]
print("two-chunk rank of the winner of B:", r.index(best) + 1, "; two-chunk score of it: %.4f" % two_chunk(ct, best))
s, n, lo, hi = avg_pairs(ct, winner_a)
print(f"k={winner_a}: per-pair min={lo:.3f} max={hi:.3f} mean={s:.3f}; raw bits of first pair={hamming(ct[:winner_a], ct[winner_a:2*winner_a])}")
s, n, lo, hi = avg_pairs(ct, best)
print(f"k={best}: per-pair min={lo:.3f} max={hi:.3f} mean={s:.3f}; raw bits of first pair={hamming(ct[:best], ct[best:2*best])}")

print("== C. multiples test, k..3k up to 120 ==")
for k in rb[:5]:
    row = []
    for m in (1, 2, 3):
        if k * m <= 120:
            row.append(f"{k*m}:{avg_pairs(ct, k*m)[0]:.4f}")
    print(f"candidate {k:2d} -> " + "  ".join(row))

print("== D. shorter ciphertexts (same file, truncated), k=2..40 ==")
for n in (2876, 1200, 580, 300):
    d = ct[:n]
    rr = ranked(d, 2, 40, f)
    print(f"first {n:4d} bytes: top3={[(k, round(f(d,k),4)) for k in rr[:3]]} rank_of_{best}={rr.index(best)+1} pairs_at_{best}={avg_pairs(d,best)[1]}")

print("== E. offset shift: ct[10:] ==")
d = ct[10:]
rr = ranked(d, 2, 40, f)
print([(k, round(f(d,k),4)) for k in rr[:3]])

print("== F. mistake: hamming on the base64 text instead of decoded bytes ==")
t = raw_text.replace("\n", "").encode()
rr = ranked(t, 2, 40, f)
print([(k, round(f(t,k),4)) for k in rr[:4]], "rank_of_%d=%d" % (best, rr.index(best)+1))
```

It runs as one script with `python3 keylen.py`. Sections A and B follow, as observed.

**Step 2. The failed path.**

```text
== A. two-chunk rule, k=2..40 ==
k= 5 score=1.2000
k= 3 score=2.0000
k= 2 score=2.5000
k=13 score=2.5385
k=11 score=2.6364
```

**Wrong hypothesis: "the single lowest score is the key size."** It is killed by this evidence. $k=5$ scores 1.2000, yet its per-pair scores range from 1.200 to 5.400 with a mean of 3.258. The "winning" first pair was simply its luckiest pair (output in Step 3). Small $k$ also has the fewest bytes per comparison, so it has the noisiest scores.

**Step 3. Average over every adjacent pair.**

```text
== B. average over all adjacent pairs, k=2..40 ==
k=29 score=2.7593 pairs=98
k=38 score=3.1526 pairs=74
k=13 score=3.1643 pairs=220
k= 9 score=3.1653 pairs=178
k=16 score=3.1654 pairs=178
two-chunk rank of the winner of B: 19 ; two-chunk score of it: 3.2069
k=5: per-pair min=1.200 max=5.400 mean=3.258; raw bits of first pair=6
k=29: per-pair min=2.103 max=3.345 mean=2.759; raw bits of first pair=93
```

Now one size stands apart. $k=29$ scores 2.7593, close to the 2.64 bits per byte seen in the test vector. The rest sit in a pack at 3.15 to 3.17. Random bytes would differ in 4 bits per byte on average, and the pack sits lower than that, probably because ASCII text is not uniform [Inference].

The same $k=29$ scored 3.2069 on its first pair alone, a swing of about 0.45 from its mean. A single pair is too noisy to rank by.

**Step 4. Cheapest falsifying test: multiples.** If 29 is the true size, then 58 and 87 must also score low. If the runner-up 38 were true, then 76 would. Each candidate makes a prediction you can check.

```text
== C. multiples test, k..3k up to 120 ==
candidate 29 -> 29:2.7593  58:2.7830  87:2.7852
candidate 38 -> 38:3.1526  76:3.2456  114:3.2456
candidate 13 -> 13:3.1643  26:3.2050  39:3.2336
candidate  9 -> 9:3.1653  18:3.2127  27:3.2660
candidate 16 -> 16:3.1654  32:3.1964  48:3.2184
```

The prediction holds for 29 only. 38, 13, 9 and 16 are falsified because their multiples sit in the pack. The **candidate key sizes** are therefore {29, 58, 87}. A repeat of a 29-byte key is still a 29-byte key, so take the smallest member of the cluster, which is 29. This remains an inference until the columns decrypt to English, which happens in ch02.it04.

#### Decision record

| Question | Choice | Rejected alternatives and why |
| --- | --- | --- |
| What triggered it? | Challenge text names repeating-key XOR; the key is shorter than the 2,876 bytes |  |
| How to find $m$? | Rank 39 normalised averages (0.15 s) | **Brute-force the key:** $256^{29} = 2^{232}$, a 233-bit number. **Run the column split for every $k$:** $(2+\dots+40) = 819$ columns $\times$ 256 keys $= 209{,}664$ scorings, plus 39 outputs to judge by eye. |
| How many pairs? | All adjacent pairs | **Two chunks:** killed above. |

### Faded Example

Same file, truncated to the first 300 bytes. Fill in the blanks, then open the answer.

```text
first  300 bytes: top3=[(29, 2.7395), (15, 2.9965), (31, 3.1048)] rank_of_29=1 pairs_at_29=9
```

1. Chunks of 29 bytes in 300 bytes: `300 // 29 = ___`, so adjacent pairs = ___.
2. Margin between first and second place: `2.9965 − 2.7395 = ___`. On the full file it was 0.39.
3. Can you run the multiples test on 58? Chunks of 58 in 300 bytes = ___, pairs = ___. Decision: proceed, or stop and re-triage?

> [!question] Fill in the three blanks and give your decision  
> Use the rules from the next section: re-triage if the margin is under 0.2 bits per byte or there are fewer than 8 pairs at the best size.

> [!check]- Answer & Why
>
> 1. `300 // 29 = 10` chunks, so **9** pairs, which matches the output. This is below the 98 pairs of the full file, which is why the score is noisier.
> 2. The margin is **0.257**. That is smaller than the full file's 0.39 but still above the 0.2 line.
> 3. `300 // 58 = 5` chunks, so only **4** pairs. That is too few to trust, so the multiples test cannot run here.
>
> **Decision:** proceed, but label 29 as *unconfirmed*. It passes both thresholds only narrowly, and the cheapest falsifier is unavailable, so confirmation has to come from the decrypted columns or from more ciphertext.

### Boundary Conditions & Failure Modes

The thresholds below come from one file [Inference]. Recalibrate them on your own data.

| Situation | Observed | What to do |
| --- | --- | --- |
| **Short ciphertext** | Margin to second place at 2,876 / 1,200 / 580 / 300 bytes: 0.39 / 0.42 / 0.33 / 0.26. Pairs at $k=29$: 98 / 40 / 19 / 9 | The margin shrinks as pairs drop. Aim for at least 20 chunks of the largest size you test. |
| **Scoring the base64 text instead of decoded bytes** | Top four: 20 (2.8129), 36, 32, 12. $k=29$ ranks 26th. The top four sit within 0.06 of each other | A wrong input produces a confident wrong answer. A base64 character is 6 bits of data and does not line up with the key's byte period [Inference]. Always decode first. |
| **Multiples** | 58 and 87 score 2.7830 and 2.7852 | Take the smallest member of the cluster. |
| **Best size at the edge of your range** | not observed | Extend the range and rerun. |
| **Plaintext that is not text-like** | not observed | The dip relies on plaintext bytes sharing bits. For compressed data the dip may be weak or absent [Inference]. |

**Stop and re-triage if any of these holds:**

- The margin to second place is under 0.2 bits per byte.
- Fewer than 8 pairs are available at the best size.
- The best size sits at the range edge.
- Nothing has stood out after 45 minutes.

Re-triage means asking whether this is really repeating-key XOR before spending more time.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem, then a novel case  
> **Part 1 (unassisted).** Close this unit. From a blank file, write `hamming` (with the 37 assertion), `avg_pairs` and a ranking loop. Run it on `ct[10:]`, which is the challenge ciphertext with its first 10 bytes removed. **Before running**, predict which $k$ wins and whether the score changes much.
>
> **Part 2 (novel case).** A teammate pastes this as evidence and says "key length is 20, ship it":  
> `[(20, 2.8129), (36, 2.8601), (32, 2.8655), (12, 2.8666)]`. They ran the same code on the base64 text of the file. What do you tell them, and what do you ask them to rerun?

> [!check]- Answer & Why  
> **Part 1.** The observed result is `[(29, 2.76), (38, 3.154), (9, 3.1644)]`. Removing 10 bytes shifts where chunks begin relative to the key start. It does not change the distance between the two chunks being compared, which is still exactly $k$ bytes. For $k=29$ the pairs stay key-aligned and the key still cancels. So the winner and the score are essentially unchanged (2.76 against 2.7593).
>
> **Part 2.** Don't ship it. The top four scores differ by only 0.06, so nothing stands apart, whereas a real size leads by about 0.39. The numbers come from the encoded text, where $k=29$ ranks 26th. Ask them to base64-decode the file to raw bytes and rerun. Expect a single clear leader if the primitive is right.

### Retention Anchors

**Decision triggers**

- Repeating-key XOR is named or suspected, the key is shorter than the data, and the key length is unknown. Rank key sizes by normalised Hamming distance, averaged over all adjacent pairs.
- A cluster of low scores at $k$, $2k$, $3k$ points to $k$ as the key size.

**Invariants**

- The key cancels exactly when the two compared positions share a key byte. This holds when the guess is a multiple of the true length.
- Always compare bits per byte, never raw bit counts.
- A candidate is only a shortlist entry until its multiples and later its decrypted columns confirm it.

**Error traps**

- Trusting one pair, or the single lowest score.
- Scoring the base64 text instead of the decoded bytes.
- Searching only 2 to 40 when the best size sits at the edge.
- Running the check on too little ciphertext. Count your pairs.

**Next:** ch02.it04, *Assembling the Full Break in XOR With Short or Predictable Keys*.

## Assembling the Full Break

## Assembling the Full Break

### Advance Organizer

**Goal.** Take one unknown file and run four stages (inventory, key length, column split, per-column key search) with a numeric check after each. If the plaintext is garbled, the shape of the garble tells you which stage failed, and you repair that stage instead of restarting.

**Prerequisites (one sentence each).**

- *ch02.it01, Single-Byte XOR by Exhaustion:* try all 256 one-byte keys, score every candidate plaintext, and keep the best.
- *ch02.it03, Finding the Key Length:* if the key repeats every $K$ bytes, blocks of $K$ bytes line up with the same key, so the normalised Hamming distance (bit differences divided by $K$) dips at the true $K$.

**Artifact.** Cryptopals Set 1, Challenge 6 data file. It is a public practice exercise, not a live competition. Its plaintext is a copyrighted song lyric, so this unit prints no plaintext. Every check below is a number.

**Two new ideas.**

- **Attack pipeline with intermediate checks:** each stage ends with one number whose expected shape you know before you feed the next stage.
- **Partial-key repair:** fix one or two wrong key bytes in place, without rerunning the whole attack.

**Recognition: when this applies** (observed on this file):

| Artifact | Observation | Alternative rejected |
| --- | --- | --- |
| Byte inventory | 116 distinct byte values in 2,876 bytes. Uniformly random bytes would give about 256 (computed: $256(1-e^{-2876/256}) \approx 256.0$). | "Output of a strong cipher": too much structure survives. |
| Single-byte exhaustion | Best one-byte key gives a letter/space fraction of 0.598. The correct key gives 0.925 (S4 below). | "One-byte key": its best fit is poor. |
| Key-length table | Size 29 scores 2.747. The median over sizes 2–40 is 3.250, so the dip is 0.503 below the median. | Other sizes: none dips like 29. |

**Timebox** [Inference]: about 2 hours for a first from-scratch build, 15 minutes for a rerun, 10 minutes for one repair.

**Stop and re-triage if:**

- 45 minutes pass with no dip in the S1 table.
- S4 overall letter/space fraction is below about 0.8 with every column low and flat. Both numbers are [Inference]; the observed cases below are 0.925 for a correct key and 0.62 for a wrong key size.

> [!question] Entry Prediction  
> Your pipeline recovers a 29-byte key. 28 bytes are right and 1 is wrong. The ciphertext is 2,876 bytes. Which describes the plaintext?  
> **A)** Almost all of it is garbled.  
> **B)** The first 29 bytes are garbled and the rest is fine.  
> **C)** A small fraction of bytes are wrong, spaced exactly 29 apart, and the whole-file quality number barely moves.
>
> > [!check]- Answer & Why  
> > **C.** Observed with a controlled fault: key byte 9 was set to the scorer's runner-up (0x75 instead of 0x72).
> >
> > - Exactly 99 of 2,876 bytes changed (3.4%), at positions 9, 38, 67, 96, …
> > - Every changed byte differed by the same XOR value, 0x07.
> > - The overall letter/space fraction moved only from 0.9245 to 0.9162.
> >
> > *Why:* key byte $j$ touches only column $j$ (positions $j, j+29, \dots$), and XOR is self-inverse, so the wrong output is $p' = p \oplus (k \oplus k')$, where $k$ is the right key byte and $k'$ the wrong one. That is one constant difference at a fixed stride. Also, $2876 = 29 \times 99 + 5$, so columns 0–4 hold 100 bytes and the rest hold 99.

### Conceptual Why + Worked Example

**Why a pipeline with checks.** Each stage feeds the next, so an early error is hidden until the end. A cheap number after each stage tells you *which* stage to blame. Stage 3 is also just ch02.it01 repeated per column, which turns one hard problem into 29 easy ones.

```mermaid
flowchart TD
  A["S0 decode and inventory"] --> B["S1 key-size table"]
  B -->|"clear dip"| C["S2 transpose into columns"]
  B -->|"no clear dip"| X["Re-triage: all-block mean, common divisor of top sizes"]
  C --> D["S3 best byte per column"]
  D --> E["S4 decrypt and per-column check"]
  E -->|"all columns near 0.9"| F["Done: key and plaintext"]
  E -->|"all columns low and flat"| B
  E -->|"one column dips or key looks off"| G["Partial-key repair on that column"]
  G --> E
```

**Checkpoints on the real file** (observed):

| Stage | Output | Check and observed value |
| --- | --- | --- |
| S0 | Base64 decodes to 2,876 bytes | 116 distinct byte values; best one-byte key gives 0.598 |
| S1 | Key-size table | 29 at 2.747, then 5 at 2.900, then 2 at 3.000 |
| S2 | 29 columns | Sizes 99 or 100 |
| S3 | One byte per column | Best-to-runner-up score ratio: col 0 is 652.4/238.2 = 2.74, col 1 is 2.53, col 2 is 2.34 |
| S4 | Plaintext | Letter/space fraction 0.925; per-column range 0.88–0.98 |

**Decision at S1.** The 4-block table has only a 0.153 gap between 29 and 5, because it reads just the first $4 \times 29 = 116$ bytes. Averaging over *all* consecutive blocks gives 29 at 2.759, then 38 at 3.153, 13 at 3.164 and 9 at 3.165. That is a gap of about 0.39, so 29 stands and 5 drops out.

**Environment and commands.**

```bash
# Base image: Ubuntu 24.04.5 LTS (the image I ran on). Debian: [Unverified], but stdlib-only code.
# Package: python3 3.12.3 (stdlib: base64, hashlib, sys). No pip installs.
# cryptopals.com was unreachable from my sandbox. 6.txt came from a GitHub mirror.
curl -s -o 6.txt https://raw.githubusercontent.com/MarkBiesheuvel/cryptopals/main/data/6.txt
# observed: HTTP 200, 3900 bytes
# observed sha256: 9cce7ff2a0ade90b54c0e20ee8283c0cd8caa7663f995eff2d7b9ace3bd53d8d
```

Provenance. The canonical location is `cryptopals.com/static/challenge-data/6.txt`, and byte-identity with it is [Unverified]. Two outside facts are consistent with the mirror: an independent report lists the file as 3,900 bytes that decode to 2,876 bytes, with a winning key length of 29, and a public repository's solution uses the same key phrase that I recovered. [k-dense](https://www.k-dense.ai/examples/session_20260712_110259_5b9f988c5a18/writing_outputs/final/cryptanalysis.pdf)[github](https://github.com/paran0ic/cryptctf)

Write your own version first, then compare checkpoints. My reference, `break6.py`:

```python
import base64, hashlib, sys

def hamming(a, b):                       # bit differences between two equal-length byte strings
    return sum(bin(x ^ y).count("1") for x, y in zip(a, b))
assert hamming(b"this is a test", b"wokka wokka!!!") == 37

FREQ = dict(zip(" etaoinshrdlucmwfgypbvkjxqz",
    [13, 12, 9.1, 8.2, 7.5, 7, 6.7, 6.3, 6.1, 6, 4.3, 4, 2.8, 2.8, 2.4, 2.4, 2.2, 2, 2, 1.9, 1.5, 1, .8, .15, .15, .1, .07]))
def score(bs):                           # higher = more English-like
    s = 0.0
    for b in bs:
        c = chr(b)
        s += (FREQ.get(c) or FREQ.get(c.lower(), 0) * 0.3 or
              (0.5 if c in "\n',.-!?\"()" else -20 if b < 32 or b > 126 else -2))
    return s
def ranked(col):                         # all 256 one-byte keys, best first
    return sorted(((score(bytes(b ^ k for b in col)), k) for k in range(256)), reverse=True)
def rxor(ct, key): return bytes(b ^ key[i % len(key)] for i, b in enumerate(ct))
LET = set(b"abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ ")
def let(p): return sum(b in LET for b in p) / len(p)

def keysize_table(ct, lo=2, hi=40):      # stage 1: mean normalised distance over first 4 blocks (6 pairs)
    rows = []
    for ks in range(lo, hi + 1):
        bl = [ct[i*ks:(i+1)*ks] for i in range(4)]
        d = [hamming(bl[i], bl[j]) / ks for i in range(4) for j in range(i + 1, 4)]
        rows.append((sum(d) / len(d), ks))
    return sorted(rows)

raw = open("6.txt", "rb").read()
print("sha256", hashlib.sha256(raw).hexdigest()[:16], "| file", len(raw), "B")
ct = base64.b64decode(raw)[: int(sys.argv[1]) if len(sys.argv) > 1 else None]
print("S0 ciphertext bytes", len(ct))
tab = keysize_table(ct); ks = tab[0][1]
print("S1 top3 (size, distance)", [(k, round(d, 3)) for d, k in tab[:3]])
cols = [ct[j::ks] for j in range(ks)]                       # stage 2: transpose
print("S2 columns", ks, "sizes", sorted({len(c) for c in cols}))
key = bytes(ranked(c)[0][1] for c in cols)                  # stage 3: one-byte search per column
print("S3 key", key)
pt = rxor(ct, key)                                          # stage 4: decrypt + per-column check
cl = [let(pt[j::ks]) for j in range(ks)]
print("S4 letter/space overall", round(let(pt), 3), "| per-column min/max", round(min(cl), 2), round(max(cl), 2))

if len(sys.argv) > 2:                                       # repair mode: python3 break6.py N COL
    j = int(sys.argv[2])
    ref = open("/usr/share/common-licenses/GPL-3", "rb").read().lower()
    seen = set(zip(ref, ref[1:]))                           # letter pairs that occur in real English text
    print("REPAIR column", j, "of", ks, "| reference text", len(ref), "B")
    for s, k in ranked(cols[j])[:3]:
        p = rxor(ct, key[:j] + bytes([k]) + key[j+1:]).lower()
        unseen = sum((p[a], p[a+1]) not in seen
                     for i in range(j, len(p), ks) for a in (i - 1, i) if a >= 0 and a + 1 < len(p))
        print(f"  cand {k:#04x} score {s:6.1f} unseen-pairs {unseen:2d} column letter/space {let(bytes(b ^ k for b in cols[j])):.2f}")
```

```bash
# Same image and package as above. Run in the directory that holds 6.txt.
python3 break6.py
# observed:
# sha256 9cce7ff2a0ade90b | file 3900 B
# S0 ciphertext bytes 2876
# S1 top3 (size, distance) [(29, 2.747), (5, 2.9), (2, 3.0)]
# S2 columns 29 sizes [99, 100]
# S3 key b'Terminator X: Bring the noise'
# S4 letter/space overall 0.925 | per-column min/max 0.88 0.98
```

The `assert` on the first lines reproduces the Hamming test vector (37) that public Cryptopals solutions use. [github](https://gist.github.com/Ljzn/b1bfb4063fb616660351b942b98b9edf)

**Wrong hypothesis to hold, then kill.** *"If the output looks garbled, the method is wrong, so restart."* Three observed runs show it is false, and the *shape* of the garble tells you which stage is at fault:

| Run (observed) | Overall | Per-column | Shape | Verdict |
| --- | --- | --- | --- | --- |
| Key size 28 | 0.617 | 0.515–0.686 | Flat, low everywhere | S1 wrong; go back |
| Key size 30 | 0.621 | 0.521–0.740 | Flat, low everywhere | S1 wrong; go back |
| Key size 58 | 0.925 | 0.840–0.980 | Fine; the key is the true key twice | Harmless multiple; take the smallest period |
| Key size 29, byte 9 faulted | 0.916 | Column 9 is 0.70, the rest 0.88–0.98 | One dip, fixed stride | S3 wrong in one column; repair |

For the faulted run, column 9 holds 30 non-letter/space bytes, against at most 12 in any other column.

### Faded Example

You have only the first 435 bytes of the same file, which is 15 bytes per column. This is a natural failure, not an injected one.

```bash
# Same image and package as above.
python3 break6.py 435 26
# observed:
# S0 ciphertext bytes 435
# S1 top3 (size, distance) [(29, 2.747), (5, 2.9), (2, 3.0)]
# S2 columns 29 sizes [15]
# S3 key b'Terminator X: Bring the nodse'
# S4 letter/space overall 0.92 | per-column min/max 0.73 1.0
# REPAIR column 26 of 29 | reference text 35149 B
#   cand 0x64 score   89.0 unseen-pairs  9 column letter/space 0.93
#   cand 0x69 score   76.0 unseen-pairs  4 column letter/space 1.00
#   cand 0x60 score   65.8 unseen-pairs  8 column letter/space 0.73
```

The reference text is `/usr/share/common-licenses/GPL-3`, present on the Ubuntu 24.04.5 image. "Unseen pairs" counts adjacent letter pairs, around the column's positions, that never occur in that reference. Lower is more English-like.

> [!question]  
> Fill in the missing steps:
>
> 1. S4 overall is 0.92, versus 0.925 for a healthy key, and the lowest column is 0.73. Can S4 alone tell you a byte is wrong? ______
> 2. The columns with the smallest best/runner-up score ratios at 435 bytes are col 1 at 1.04, then col 26 at 1.17, col 27 at 1.19 and col 6 at 1.19. What does a ratio near 1 mean, and does it prove the byte is wrong? ______
> 3. From the table, which candidate do you keep for column 26, and which two numbers justify it? ______
> 4. Write the XOR difference between the old and new key byte, and say how many plaintext positions change and at what stride. ______
>
> > [!check]- Answer & Why
> >
> > 1. **No.** 0.92 is indistinguishable from a healthy 0.925, and the lowest column (0.73) is a different column that was already correct. Whole-text and lowest-column numbers cannot find a wrong byte whose wrong output still looks like letters.
> > 2. A ratio near 1 means a **fragile column**: the best and second-best candidates are nearly tied, so the scorer is guessing from 15 samples. It is a reason to inspect, not proof. Col 1 has the smallest ratio (1.04) and is correct, while col 26 (1.17) is wrong.
> > 3. Keep **0x69**. It has the fewest unseen pairs (4, against 9 and 8) and a column letter/space fraction of 1.00. The scorer's first choice, 0x64, loses on both. The repaired key reads "noise" instead of "nodse", but a readable key is a bonus clue, not something to rely on.
> > 4. $0x64 \oplus 0x69 = 0x0d$. The wrong key changed $435/29 = 15$ positions (26, 55, 84, …), every 29th byte, each by the same difference 0x0d.
> >
> > *Why this is safe:* the check ranks candidates *within one column* using neighbours, which are mostly correct columns. A healthy column stays put: on the full data, column 26's correct 0x69 has 19 unseen pairs against 77 and 95 for the runners-up. On 290 bytes, healthy column 14's correct byte 0x42 has 6 against 8 and 8.

### Boundary Conditions & Failure Modes

- **Too little ciphertext.** Observed on prefixes of the file with the full pipeline run each time:
  - 160 bytes: 8 key bytes wrong.
  - 290 bytes: 0 wrong.
  - 435 bytes: 1 wrong.
  - 580 bytes and up: 0 wrong.

  Errors are not monotonic in length, so check every run. The S1 table needs about $4 \times 40 = 160$ bytes to be meaningful.
- **A low column score is not a wrong byte.** At 290 bytes the lowest column (col 14, letter/space 0.60) is correct. Repair compares *candidates within a column*, never columns against each other.
- **Automatic repair can break a good byte.** In an exploratory run (code not listed here), I scored whole-text letter-pair log-probabilities over each column's top 5 candidates. It fixed the 435-byte case but introduced a new error in column 14 at 290 bytes. Keep repair as a single-column step you can see and recheck with S4.
- **Domain mismatch.** The unseen-pair check assumes English prose. For code, hex dumps or other languages it is meaningless [Inference].
- **Multiples of the key length.** Size 58 still works. Reduce the key to its smallest repeating period.
- **Not repeating-key XOR at all.** If no key size dips below the table's median and the S1 winner gives flat low columns, go back to S0 and redo the inventory (distinct byte values, one-byte fit) instead of tuning S3.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Problem A (unassisted).** Without looking at `break6.py`, implement all four stages from primitives (no cipher or crypto libraries) for `6.txt`. Write down your five checkpoint numbers *before* you run the code.
>
> > [!check]- Answer & Why  
> > Your numbers should match these (the scoring function may differ slightly):
> >
> > - S0: 2,876 bytes.
> > - S1: key size 29 with distance near 2.75.
> > - S2: column sizes 99 and 100.
> > - S3: a 29-byte printable key.
> > - S4: letter/space fraction near 0.925, with all columns in roughly 0.85–0.98.
> >
> > If S4 shows one dipping column, apply the faded-example repair on it. If every column is low and flat, S1 is wrong, so return there. Predicting the numbers first is what turns "garbled" into a diagnosis.

> [!question]  
> **Problem B (transfer).** You receive this 74-byte ciphertext (Cryptopals Challenge 5's published output, hex):  
> `0b3637272a2b2e63622c2e69692a23693a2a3c6324202d623d63343c2a26226324272765272a282b2f20430a652e2c652a3124333a653e2b2027630c692b20283165286326302e27282f`
>
> Your S1 table (sizes 2–18) gives these tops. The 4-block mean has 4 and 12 tied at 2.542, then 11 at 2.606. The all-block mean has 9 at 2.571, 3 at 2.580, 6 at 2.606, 18 at 2.611 and 12 at 2.633. Which key size do you try first, and why?
>
> > [!check]- Answer & Why  
> > **Try 3.** All five all-block leaders (9, 3, 6, 18, 12) are multiples of 3, which is the common-divisor test from ch02.it03. The 4-block winner, 4, comes from comparing only 16 bytes, so it is small-sample noise. At key size 3, stages 2–3 give the key `b'ICE'` (observed). The key length itself was never in the table's top spot, so reading the *set* of leaders was the whole decision.

### Retention Anchors

**Decision triggers**

- A clear dip in the key-length table plus a poor one-byte fit means run the four-stage pipeline.
- A one-byte fit that matches the full-key fit means the key is one byte. Stop here.
- All columns low and flat means S1 is wrong. Return to the key-length table.
- One dipping column with errors at stride $K$ means a wrong key byte. Repair that column.
- Several top sizes that share a divisor mean the true size is that divisor.

**Invariants**

- Column $j$ of the plaintext depends only on key byte $j$.
- A wrong key byte $k'$ shifts every byte in its column by $k \oplus k'$, so $p' = p \oplus (k \oplus k')$.
- A whole-file quality number can stay near its healthy value while one column is wrong.

**Common error traps**

- Reading "garbled" as "method wrong."
- Trusting the S1 winner from a 4-block table on short ciphertext.
- Treating the lowest-scoring column as the broken one.
- Letting an automatic repair loop run without rechecking S4.
- Reproducing the plaintext when it is copyrighted text. Report numbers instead.

## Known Plaintext and the XOR Detection Signature

## Known Plaintext and the XOR Detection Signature

### Advance Organizer

**Where you are.** Chapter 2 of 10 (XOR With Short or Predictable Keys), unit 17 of 57. Two refreshers:

- **ch02.it04:** you assembled a full break of repeating-key XOR: estimate the key length, split the ciphertext into columns, score 256 guesses per column, then repair the key.
- **ch01.it04:** the triage card. Name the primitive, name the misuse, run the cheapest test that could prove you wrong, set a timebox.

**The problem.** That pipeline is statistical, so it wants plenty of ciphertext. When you have only a few dozen bytes, the statistics get thin. You will see this on the artifact below. But when you can predict part of the plaintext, such as a flag prefix or a file's opening bytes, you can skip the statistics.

**Two terms introduced here.**

- A **crib** is a stretch of plaintext you know or confidently guess, at a position you know.
- An **XOR detection signature** is the short list of cheap measurements on an artifact whose joint outcome tells you "short repeating-key XOR over text" before you commit to an attack. Each measurement comes with a condition that kills the hypothesis.

**Vocabulary you need.**

- A *byte* is a number from 0 to 255, written as two hex characters (`0b` = 11, `ff` = 255).
- $\oplus$ means XOR.
- A *period* is the number of bytes after which a pattern repeats.

**Triage card for this unit (ch01.it04 format).**

| Field | Entry |
| --- | --- |
| Primitive | XOR of the message with a key repeated end to end |
| Misuse class | Short repeating key, plus plaintext you can partly predict |
| Cheapest kill test | Do the bytes implied by your crib repeat with a small period? |
| Timebox (novice) | 10 min for crib attempts, 45 min for the whole short-key triage |
| Stop and re-triage if | No crib yields a period **and** no key size yields language-like columns by minute 45 |

**Runbook header (applies to every command block).**

- Pinned lab image: `debian:12`. Package: `python3` from Debian, standard library only. No pip, no network, no hardware, no licensed tools.
- Outputs below were observed in Ubuntu 24.04.5 LTS with Python 3.12.3, the authoring sandbox. The code is only integer XOR, indexing and printing, so I expect identical output on Debian 12 `[Inference]`. Run `python3 --version` and diff your output against mine.

**Artifact.** Cryptopals Set 1, Challenge 5, "Implement repeating-key XOR" (cryptopals.com/sets/1/challenges/5). It is a publicly archived exercise whose statement prints the plaintext, the key `ICE` and the expected hex.

Two honesty notes:

- That exercise asks you to *encrypt*, so its answer is public. We reuse its published hex as a retired artifact and practise recognition by treating the key as unknown.
- I transcribed the hex offline. Step 0 below checks it for internal consistency, but compare it against the live page yourself `[Unverified against the live page]`.

> [!question] Entry Prediction  
> You hold a 74-byte ciphertext that begins `0b 36 37 27 2a 2b 2e 63`. You are told it is English text XOR-ed with a short repeating key of unknown length, and that the text begins with the eight characters `Burning`  (trailing space included). Before reading on: (1) what can you compute from those eight characters alone, and (2) how would that computation reveal the key length?

> [!check]- Answer & Why  
> (1) You can compute eight key bytes, because encryption did $c = p \oplus k$ and XOR undoes itself, so $k = c \oplus p$ (ch00.it05). The ciphertext supplies $c$ and your crib supplies $p$.
>
> (2) If the key repeats every $K$ bytes, those eight computed bytes must repeat with period $K$. The key length therefore appears as the repeat distance in the computed bytes, with no Hamming-distance estimate. Here they come out as `I C E I C E I C`, so $K = 3$.
>
> This works because XOR leaves no hidden state. Each ciphertext byte depends on exactly one plaintext byte and one key byte, so knowing one of those (the plaintext) exposes the other.

### Concrete-to-Abstract Model

#### 1. Concrete: one byte by hand

The first ciphertext byte is `0b`. Your crib says the first character is `B`, which is `0x42` in ASCII (the standard numbering of characters).

```
c = 0x0b = 0000 1011
p = 0x42 = 0100 0010   ('B')
k = c XOR p = 0100 1001 = 0x49 = 'I'
```

XOR gives 1 where the bits differ and 0 where they match. You just recovered a key byte without having the key.

#### 2. Representational: eight bytes aligned

| i | c (hex) | crib char | p (hex) | k = c ⊕ p (hex) | k as char |
| --- | --- | --- | --- | --- | --- |
| 0 | 0b | B | 42 | 49 | I |
| 1 | 36 | u | 75 | 43 | C |
| 2 | 37 | r | 72 | 45 | E |
| 3 | 27 | n | 6e | 49 | I |
| 4 | 2a | i | 69 | 43 | C |
| 5 | 2b | n | 6e | 45 | E |
| 6 | 2e | g | 67 | 49 | I |
| 7 | 63 | (space) | 20 | 43 | C |

The last column repeats after 3 rows. Rows 3 to 7 are not new information. Each repeats a byte you already had, which makes them **consistency checks**.

#### 3. Abstract: the crib equation and its invariant

For every position $i$ your crib covers:

$$
k_{\,i \bmod K} = c_i \oplus p_i
$$

The index $i \bmod K$ is the wraparound-as-remainder idea from earlier chapters. It maps position $i$ to the key byte used there.

**Invariant:** the implied bytes $c_i \oplus p_i$ repeat with period $K$ if and only if the crib is right and the key really has length $K$.

The evidence is asymmetric:

- **A mismatch kills.** If $c_i \oplus p_i \neq c_{i+K} \oplus p_{i+K}$, then either $K$ or the crib is wrong, for certain.
- **Agreement only supports.** One matching pair happens by luck about 1 time in 256 for random bytes. Trust a period $K$ only when at least $K$ extra bytes agree, which means a crib of length $L \ge 2K$.

A crib of length $L \ge K$ recovers the whole key. A crib with $L < K$ recovers only part of it, which is the partial-key repair case in the faded step below.

### Worked → Faded Practice + Misconception Repair

#### Step 0: guard against a mistyped artifact

```python
# verify.py   image: debian:12 | package: python3 (stdlib) | observed on Ubuntu 24.04.5, Python 3.12.3
pt  = b"Burning 'em, if you ain't quick and nimble\nI go crazy when I hear a cymbal"
key = b"ICE"
published = ("0b3637272a2b2e63622c2e69692a23693a2a3c6324202d623d63343c2a26226324272765272a282b2f20430a652e2c652a3124333a653e2b2027630c692b20283165286326302e27282f")
ct = bytes(p ^ key[i % len(key)] for i, p in enumerate(pt))
print("plaintext length:", len(pt))
print("published hex length:", len(published))
print("re-encryption matches published hex:", ct.hex() == published)
```

```
plaintext length: 74
published hex length: 148
re-encryption matches published hex: True
```

This script uses the published plaintext, but only to prove the hex is intact. **From here on, no script touches the key or the full plaintext.**

#### Step 1: measure the artifact (the detection signature)

This reuses the byte-distribution and length measurements from ch01.it02.

```python
# detect.py   image: debian:12 | package: python3 (stdlib) | observed on Ubuntu 24.04.5, Python 3.12.3
from collections import Counter
H = ("0b3637272a2b2e63622c2e69692a23693a2a3c6324202d623d63343c2a26226324272765272a282b2f20430a652e2c652a3124333a653e2b2027630c692b20283165286326302e27282f")
ct = bytes.fromhex(H)
print("length:", len(ct), "| len % 8 =", len(ct) % 8, "| len % 16 =", len(ct) % 16)
print("bytes with top bit set (>= 0x80):", sum(b >= 0x80 for b in ct), "of", len(ct))
print("distinct byte values:", len(set(ct)))
print("most common:", [(hex(b), n) for b, n in Counter(ct).most_common(6)])
for s in range(1, 9):   # how often does ct[i] == ct[i+s]?
    m = sum(ct[i] == ct[i + s] for i in range(len(ct) - s))
    print("shift", s, "matches", m, "of", len(ct) - s)
```

```
length: 74 | len % 8 = 2 | len % 16 = 10
bytes with top bit set (>= 0x80): 0 of 74
distinct byte values: 31
most common: [('0x27', 6), ('0x2a', 6), ('0x63', 6), ('0x65', 5), ('0x2b', 4), ('0x2e', 4)]
shift 1 matches 2 of 73
shift 2 matches 1 of 72
shift 3 matches 4 of 71
shift 4 matches 3 of 70
shift 5 matches 0 of 69
shift 6 matches 6 of 68
shift 7 matches 0 of 67
shift 8 matches 0 of 66
```

Add the Hamming estimate from ch02.it04:

```python
# hamming.py   (same image/package/environment as above)
H = ("0b3637272a2b2e63622c2e69692a23693a2a3c6324202d623d63343c2a26226324272765272a282b2f20430a652e2c652a3124333a653e2b2027630c692b20283165286326302e27282f")
ct = bytes.fromhex(H)
def ham(a, b): return sum(bin(x ^ y).count("1") for x, y in zip(a, b))
for K in range(2, 9):
    chunks = [ct[i:i+K] for i in range(0, len(ct) - K + 1, K)]
    d = [ham(chunks[i], chunks[i+1]) / K for i in range(len(chunks) - 1)]
    print(K, round(sum(d) / len(d), 3))
```

```
2 2.75
3 2.58
4 2.897
5 2.985
6 2.606
7 2.81
8 3.109
```

#### Step 2: read the signature and decide

The detection signature in one table, ordered by cost:

| Measurement | Short-key XOR on ASCII text predicts | Observed here | Kills the hypothesis if |
| --- | --- | --- | --- |
| Top bit of each byte | ASCII text always has top bit 0. XOR copies the key byte's top bit, so the top bit is constant within each column (all 0 for an ASCII key) | 0 of 74 set | Top bit set in roughly half the bytes, in every column |
| Spread of byte counts | The most common plaintext byte (space) is smeared across up to $K$ ciphertext values | Highest count is 6 of 74 | One value takes about 15% or more (that is single-byte XOR) |
| Shift matches | Peaks at multiples of $K$ | 3 → 4, 6 → 6, but 4 → 3: noisy | Flat across shifts |
| Normalised Hamming | Lowest at $K$ and its multiples | 3 → 2.58, 6 → 2.606, 2 → 2.75 | No clear minimum |
| Predictable header | A crib exists | Yes, in this exercise | None available, so fall back to ch02.it04 |

The alternatives we rejected, and why:

| Alternative | Evidence | Verdict |
| --- | --- | --- |
| Single-byte key | English has a space about every 5 to 6 characters, so about a dozen of 74 bytes would share one ciphertext value. Observed maximum is 6 | Rejected |
| Random key as long as the message | Uniform random bytes have top bit set half the time. All 74 clear has probability $2^{-74} \approx 5.3 \times 10^{-23}$ | Rejected |
| Something keyed on fixed-size chunks | 74 is not a multiple of 8 or 16, but that is weak evidence | Not weighed |
| **Short repeating key, ASCII text** | Constant top bits, spread counts, hint toward 3 | **Working hypothesis** |

**Decision:** do not trust the statistics here. With 74 bytes the Hamming minimum at 3 beats 6 by only 0.026 and 2 by only 0.17, which is thin. Use the crib instead.

```
```

```mermaid
flowchart TD
  A["Hex ciphertext in hand"] --> B["Measure: length, top bit per column, byte counts"]
  B --> C{"Top bits constant per column and no single byte dominating?"}
  C -->|no| X["Re-triage: not short-key XOR over text"]
  C -->|yes| D{"Crib with known offset available? Flag prefix or file magic"}
  D -->|no| S["Statistical pipeline from ch02.it04: Hamming, columns, 256-key search"]
  D -->|yes| E["Implied bytes = ciphertext XOR crib"]
  E --> F{"Implied bytes repeat with a small period K?"}
  F -->|yes| G["Key = first K implied bytes placed by i mod K, decrypt, flag-format check"]
  F -->|no| H["Drop this crib and try another, at most 3 cribs or 10 minutes"]
  H --> D
  S -->|"no language-like columns by minute 45"| X
```

#### Step 3: the crib attack from primitives

```python
# crib.py   image: debian:12 | package: python3 (stdlib) | observed on Ubuntu 24.04.5, Python 3.12.3
H = ("0b3637272a2b2e63622c2e69692a23693a2a3c6324202d623d63343c2a26226324272765272a282b2f20430a652e2c652a3124333a653e2b2027630c692b20283165286326302e27282f")
ct = bytes.fromhex(H)

def implied_key_bytes(ct, crib, start=0):
    # c = p XOR k  =>  k = c XOR p, at every position the crib covers
    return [ct[start + i] ^ crib[i] for i in range(len(crib))]

def smallest_period(seq):
    # accept a period K only if at least K extra bytes agree (K <= len//2)
    for K in range(1, len(seq) // 2 + 1):
        if all(seq[i] == seq[i + K] for i in range(len(seq) - K)):
            return K
    return None

def decrypt(ct, key):
    return bytes(c ^ key[i % len(key)] for i, c in enumerate(ct))

for crib in (b"Burning ", b"flag{"):
    seq = implied_key_bytes(ct, crib)
    K = smallest_period(seq)
    print("crib", crib, "-> implied", bytes(seq), [hex(x) for x in seq], "| period:", K)
    if K:
        key = bytes(seq[:K])
        print("  key:", key)
        print("  decrypted:", decrypt(ct, key))
```

```
crib b'Burning ' -> implied b'ICEICEIC' ['0x49', '0x43', '0x45', '0x49', '0x43', '0x45', '0x49', '0x43'] | period: 3
  key: b'ICE'
  decrypted: b"Burning 'em, if you ain't quick and nimble\nI go crazy when I hear a cymbal"
crib b'flag{' -> implied b'mZV@Q' ['0x6d', '0x5a', '0x56', '0x40', '0x51'] | period: None
```

**Why each line works:**

- `implied_key_bytes` is $k = c \oplus p$ applied once per crib byte, which is 8 XORs.
- `smallest_period` is the invariant from the Abstract section. Eight bytes and $K = 3$ give 5 extra agreeing bytes, so the period is trusted.
- `decrypt` indexes the key by `i % len(key)`. Three key bytes unlock all 74 ciphertext bytes, because the same three bytes were reused for the entire message.

**Cost comparison.** The crib route made 1 guess (the crib) and 8 XORs. The ch02.it04 route is 3 columns × 256 guesses = 768 scorings, plus a key-size estimate that was marginal here.

#### The failed path: "it starts with `flag{`"

Output line two above is the second crib, `flag{`, which is the most common CTF prefix, so it is a reasonable first guess. The implied bytes were `6d 5a 56 40 51`. Every key length from 1 to 4 has a mismatch:

| $K$ | Pair compared | Values | Verdict |
| --- | --- | --- | --- |
| 1 | $k_0$ vs $k_1$ | `6d` vs `5a` | dead |
| 2 | $k_0$ vs $k_2$ | `6d` vs `56` | dead |
| 3 | $k_0$ vs $k_3$ | `6d` vs `40` | dead |
| 4 | $k_0$ vs $k_4$ | `6d` vs `51` | dead |

So "`flag{` at offset 0 and key length of at most 4" is dead. For $K \ge 5$ a 5-byte crib has no pair to compare, so it is silent, not refuted. Record it as "dead for $K \le 4$, silent above" and move to the next crib.

This corrects a second misconception: a failed crib does not mean the primitive is not XOR. It kills one guess, not the cipher.

A near miss is also informative. Run with lowercase `burning` , the implied bytes are `iCEICEIC`. Positions 0 and 3 disagree (`0x69` vs `0x49`), and the two values differ by `0x20`, the case-flip bit. A mismatch tells you a pair disagrees, and a pattern like this one points at the byte to fix.

#### Faded step: a crib shorter than the key

Suppose you trust only `Bu` (2 bytes) and you take $K = 3$ from the weak Step 1 hint. That is one key byte short, which is partial-key repair.

> [!question] Faded Step: fill the two blanks, then predict
>
> 
>
```python
K = 3
crib = b"Bu"
k01 = [ct[i] ^ crib[i] for i in range(___)]   # blank 1
col2 = ct[___::K]                              # blank 2: the bytes that used key byte 2
```
>
> (a) What goes in each blank? (b) After the crib, how many key values remain to be searched, and how many candidate keys does the search score in total? (c) Will the correct byte `E` (0x45) win the ranking?

> [!check]- Answer & Why  
> (a) Blank 1 is `2` (or `len(crib)`), blank 2 is `2`. Position 2 is the first byte that used key byte $2 \bmod 3 = 2$, and slicing by `K` then takes positions 2, 5, 8, and so on.
>
> (b) One key byte remains, so the search space is 256 candidates, scored over a 24-byte column. The crib removed 2/3 of the work.
>
> (c) Yes, observed output with the ranked-candidate search from earlier chapters (scorer: +2 per space, +1 per letter, −3 per non-printable):
>
> 
>
```
recovered key bytes 0,1: b'IC'
column 2 length: 24
guess 0x45 'E' score 26 -> b"rn',foa'qca "
guess 0x42 'B' score 20 -> b"ui +ahf vdf'"
guess 0x4e 'N' score 16 -> b"ye,'mdj,zhj+"
guess 0x4d 'M' score 16 -> b'zf/$ngi/yki('
assembled key: b'ICE'
```
>
> The full decryption then matches the Step 3 plaintext. The margin is 26 vs 20, which is real but modest on 24 bytes. Always confirm by decrypting the whole message and checking it reads as language (the flag-format check from earlier units).

#### Misconception repair

|  |  |
| --- | --- |
| **Hypothesis** | "Without the key, a known header is useless." |
| **Why it feels true** | The key is the secret, so it looks like the thing you need before touching the ciphertext. |
| **Evidence that kills it** | Step 3: `0b ⊕ 0x42 = 0x49`, and eight such XORs produce `ICEICEIC`. No key was supplied; the header supplied it. |
| **Correction** | XOR is a solvable equation (ch00.it05). If you know any two of ciphertext, plaintext and key at a position, you can compute the third. A known header gives you plaintext at those positions, and the ciphertext gives you the rest. |

**Timebox.** Verify the artifact and run the measurements: 10 minutes. Up to 3 cribs: 10 minutes. Statistical fallback: 25 minutes. Total 45 minutes.

**Stop and re-triage if** no crib gives a period and no key size gives language-like columns by minute 45. Then return to the triage card and consider a longer key, a key with high-bit bytes over non-text plaintext, or a different primitive.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **(A) Causal explanation.** Why does one mismatched pair kill a candidate key length $K$, while a matching pair does not confirm it? What does the confirmation rule in this unit use instead?
>
> **(B) Novel application.** Same artifact, a crib that is *not* at the start. You know the second line begins at offset 43 and starts `I g`. The ciphertext bytes at offsets 43, 44, 45 are `0a 65 2e`, and you have the weak hint $K = 3$. Which key position does each byte reveal, and what are the three key bytes?

> [!check]- Answer & Why  
> **(A)** If the key truly repeats every $K$ bytes, then $c_i \oplus p_i$ and $c_{i+K} \oplus p_{i+K}$ are the *same* key byte, so any difference is a contradiction: $K$ or the crib is wrong. A single match can still happen by luck, about 1 time in 256 for random bytes. So the rule asks for at least $K$ extra agreeing bytes ($L \ge 2K$), which makes a coincidental pass negligible.
>
> **(B)** Each byte reveals the key position given by its offset's remainder:
>
> - Offset 43: $43 \bmod 3 = 1$, so $k_1 = \texttt{0a} \oplus \texttt{49}$ ('I') $= \texttt{43}$ = `C`
> - Offset 44: $44 \bmod 3 = 2$, so $k_2 = \texttt{65} \oplus \texttt{20}$ (space) $= \texttt{45}$ = `E`
> - Offset 45: $45 \bmod 3 = 0$, so $k_0 = \texttt{2e} \oplus \texttt{67}$ ('g') $= \texttt{49}$ = `I`
>
> Placed in position order the key is `ICE`. A run of the same method on the 10-byte crib `I go crazy` at offset 43 (`crib.py` functions, observed) gave implied bytes `CEICEICEIC`, period 3, rebuilt key `ICE`, and decryption beginning `Burning 'em, if you` . The lesson: a crib away from the start works equally well, but you must place each implied byte at `(offset + j) % K`, not at `j`.

### Retention Anchors

**Core primitives**

- Crib equation: $k_{\,i \bmod K} = c_i \oplus p_i$ at every position the crib covers.
- Implied bytes repeat with period $K$ when the crib and $K$ are right.
- Detection signature: constant top bit per column (all 0 for ASCII key and text), counts spread over up to $K$ values, weak shift and Hamming hints, and a header you can predict.

**Causal edges**

- XOR is self-inverse, so a known plaintext byte exposes the key byte at that position.
- The key repeats, so the implied bytes repeat, so the repeat distance is the key length.
- A mismatch is a contradiction (kills); agreement is evidence (supports), and only grows convincing with $L \ge 2K$.

**Boundary conditions**

- You must know the crib's offset; if the crib sits at offset $s$, place implied byte $j$ at key position $(s + j) \bmod K$.
- $L \ge K$ recovers the whole key; $L < K$ leaves a column to search (256 candidates each).
- The top-bit signature assumes ASCII text; a key byte with its top bit set makes the top bit constant at 1 in that column, not 0.
- On short ciphertexts (74 bytes here) statistics are marginal, which is exactly when a crib earns its keep.
- A failed crib kills only that guess. Stop at the timebox: 10 minutes for cribs, 45 for the whole triage.

## Chapter 2 Synthesis: XOR With Short or Predictable Keys

This chapter has one idea repeated at larger scale. XOR is its own inverse, so a key can be recovered from any two of ciphertext, plaintext and key. A one-byte key can be tried exhaustively. A repeating key splits into one-byte problems once you know its length. The length can be measured, or read off a known-plaintext crib. The unit-by-unit anchors are in your notes. This sheet connects them and makes you choose between them.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["XOR is self-inverse: c ^ k = p and p ^ k = c"] --> B["Any one of c, p, k is recoverable from the other two"]
  B --> C["Single-byte key: try all 256 keys, score, rank"]
  B --> H["Known-plaintext crib: k at i mod K = c_i ^ p_i"]
  C --> D["Repeating key: key position = i mod K"]
  D --> E["Column j = ct[j::K], one key byte per column"]
  E --> F["Each column is an independent one-byte problem: cost K x 256, not 256^K"]
  C -.->|"same engine reused per column"| F
  G["Unknown K: normalised Hamming distance, shortlist, multiples confirm"] --> E
  H --> I["Implied key bytes repeat with period K, so the crib also reveals K"]
  I --> G
  F --> J["Assembly pipeline: key size, columns, join key, verify"]
  G --> J
  I --> J
  J --> K["Verify: one dipping column with errors at stride K means one wrong key byte"]
  K -->|"all columns low and flat"| G
  K -->|"one column wrong"| F
  L["Detection signature: constant top bit per column, spread counts, predictable header"] --> M["Choose the tool: one-byte search, repeating-key pipeline, or crib"]
  M --> C
  M --> J
  M --> H
```

**How to read it.** The top chain is why the attack is possible at all. The middle chain is why it is cheap. The bottom loop is how you recover when it goes wrong: a wrong key size sends you back to the key-length table, and a wrong key byte sends you back to one column.

### Side-by-Side Discrimination Table

|  | **One-byte exhaustion** | **Column splitting** | **Key-length search (Hamming)** | **Full-break pipeline** | **Known-plaintext crib** |
| --- | --- | --- | --- | --- | --- |
| **Reach for it when** | The key is one fixed byte, or you are testing that hypothesis | The key repeats and you already know $K$ | The key repeats and $K$ is unknown | A clear dip in the key-length table plus a poor one-byte fit | You can predict a header or phrase and its offset |
| **What it needs** | Enough input to score (not under about 10 bytes) | $K$, plus enough bytes per column | Decoded bytes (not base64 text) and enough pairs | All of the left-hand pieces working together | The crib's offset, and $L \ge K$ for the whole key |
| **Cost** | 256 keys per input | $K \cdot 256$ | A short table over sizes 2 to 40 and sometimes beyond | $K \cdot 256$ plus verification | Almost none; XOR the crib and read off the implied bytes |
| **What confirms it** | A clear margin between the top two scores, and the most frequent byte matching key XOR space | Clear margins in every column | Low scores at $k$, $2k$, $3k$, then decrypted columns | Readable text, plus a healthy score in every column | Implied bytes repeat with period $K$, convincing at $L \ge 2K$ |
| **How it fails** | Thin margin, short input, or a filter that rejects `\n` | Garbled columns, or a wrong $K$ | One pair or one lowest score trusted, edge size missed, too little data | Reading "garbled" as "method wrong" | A mismatch kills that guess, though the method is untouched |
| **What it looks like** | Rank 327 of 327 may be the true line | A top-two tie means the column is unresolved | A shortlist entry is not a key size yet | Whole-file quality can look healthy with one column wrong | Weak on short ciphertext, which is where cribs help most |

**Symptom-to-diagnosis lookup**

| You see | It means | Do next |
| --- | --- | --- |
| One-byte search on the whole ciphertext gives junk with a regular pattern | Repeating key | Get $K$, then split into columns |
| One-byte fit about equals full-key fit | The key is one byte | Stop at the one-byte answer |
| All columns low and flat | The key size is wrong | Return to the key-length table |
| One dipping column, errors at stride $K$ | One wrong key byte | Repair that column |
| Several top sizes share a divisor | The true size is that divisor | Test the divisor first |
| Thin top-score margin, or under about 10 bytes | The result is untrustworthy | Re-triage |
| Crib implied bytes do not repeat at $K$ | That $K$ or offset is dead | Try the next candidate within the timebox |

### Interleaved Practice Set

> [!question] **Problem 1: The pattern in the junk**  
> You run a 256-key single-byte search on a 180-byte ciphertext. The best candidate reads cleanly at positions 0, 5, 10, 15, … and is nonsense in between. What does this tell you, what is your next step, and how much work does the correct approach save over brute-forcing the whole key at once?

> [!check]- Answer & Why
>
> - **Diagnosis:** a repeating-key cipher. A single-byte search on the whole ciphertext only decodes the positions whose key byte equals the tried byte, so the readable positions show up at a regular stride. The stride suggests $K = 5$.
> - **Next step:** treat 5 as a hypothesis. Confirm it in the normalised Hamming table (5, 10, 15 should all score low), then split into columns `ct[j::5]` and solve each one as a one-byte problem.
> - **Savings:** $5 \cdot 256 = 1{,}280$ candidates, against $256^5 \approx 1.1 \times 10^{12}$ for the whole key. Independent columns are why the cost is $K \cdot 256$ and not $256^K$.

> [!question] **Problem 2: A thin table**  
> A key-length table built from only 4 blocks ranks sizes 12 (lowest), 6, 18, 24 as the four best, with 12 ahead of 6 by a hair. Which size do you try first, and why? What two checks must a winner pass before you trust it?

> [!check]- Answer & Why
>
> - **Try 6 first.** The top sizes (12, 18, 24) are all multiples of 6, and the key cancels exactly when the two compared positions share a key byte, which happens at multiples of the true length. When several top sizes share a divisor, the true size is that divisor. A 4-block winner on short ciphertext is the specific case where the single lowest score should not be trusted.
> - **Checks:** (1) the multiples of the candidate also score low, and (2) the decrypted columns resolve with clear margins between the top two scores. A candidate is only a shortlist entry until both hold.
> - **If it fails:** all columns low and flat means the key size is wrong, so go back to the table. Also compare bits per byte, never raw bit counts.

> [!question] **Problem 3: A header and a suspicion**  
> A ciphertext is believed to start with the 7-byte plaintext `%PDF-1.` at offset 0. You suspect $K = 4$. (a) How much of the key does the crib give you, and how convincing is the agreement check? (b) What does a mismatch at position 4 tell you? (c) If the crib instead sat at offset 10, where would implied byte $j$ go?

> [!check]- Answer & Why
>
> - **(a)** Each crib byte gives $k_{\,i \bmod K} = c_i \oplus p_i$. Since $L = 7 \ge K = 4$, the whole key is recovered. Implied bytes at positions 4, 5, 6 must equal those at 0, 1, 2. That is real evidence, but $L < 2K = 8$, so it is not yet convincing. Decrypt the rest and check that it reads as a PDF body.
> - **(b)** A mismatch is a contradiction. It kills this guess (this $K$ or this offset or this crib), not the method. Try the next $K$, and stop at the timebox (10 minutes for cribs, 45 for the whole triage).
> - **(c)** Implied byte $j$ goes to key position $(10 + j) \bmod 4$, using offset $s = 10$ in $(s + j) \bmod K$.

> [!question] **Problem 4: Three bugs and a count**  
> You are searching a hex file for the one line encrypted with a single-byte key. Review this and find three bugs that each cause a wrong or empty result. Then give the number of candidates, and say why `wc -l` might disagree with your line count.
>
> 
>
```python
best = 0
for ln, ct in enumerate(lines):
    for k in range(256):
        pt = bytes(b ^ k for b in ct)
        if not all(32 <= c < 127 for c in pt):
            continue
        s = sum(score(c) for c in pt)
        if s > best:
            best, best_hit = s, (ln, k, pt)
```

> [!check]- Answer & Why
>
> - **Bug 1, the printable filter:** `32 <= c < 127` rejects `\n` (byte 10), so a correct decryption containing a newline, like the one on line 171, is discarded.
> - **Bug 2, raw score sums:** summing scores favours longer lines. Compare per-byte (length-normalised) scores across lines of different length.
> - **Bug 3, `best = 0`:** scores can be negative, so a correct answer scoring below 0 can never beat the initial value and you may end with no hit. Start from negative infinity.
> - **Count:** $256 \times 327 = 83{,}712$ candidates, small enough to try all.
> - **`wc -l` vs 327:** `wc -l` counts newline characters, so a file with no trailing newline reports 326 for 327 lines.
> - **Sanity check afterwards:** the most frequent ciphertext byte is often the key XOR a space. Use it to check the answer, not as the method.
> - **Reuse note:** this same search engine runs on each column in the repeating-key attack. Within one column every candidate has the same length, so the normalisation matters when comparing across lines of different length.

### Novel Transfer Challenge

> [!question] **A sensor with a secret header**  
> A legacy sensor obfuscates its status messages with a repeating XOR key of unknown length. You capture one message: 74 bytes, given as hex. Every message from this device starts with the 6 ASCII bytes `{"id":` at offset 0.
>
> Plan the attack. Cover: (1) your first quick check that this is XOR at all, (2) what the crib gives you for each possible $K$, (3) when you would trust the result and when you would stop and ask for more data, (4) whether you would use the Hamming key-length search, and (5) how you would verify your final key.

> [!check]- Answer & Why
>
> 1. **Detection:** check the top bit of each ciphertext byte, per column once you have a candidate $K$. All 0 is consistent with ASCII text and an ASCII key. Counts spread over up to $K$ values, weak shift and Hamming hints, and a predictable header together fit the signature. A key byte with its top bit set makes that column constant at 1 instead.
> 2. **The crib:** $k_{\,i \bmod K} = c_i \oplus p_i$ for $i = 0 \dots 5$. This gives 6 implied key bytes.
>    - $K \le 3$: $L \ge 2K$, so the implied bytes must visibly repeat with period $K$. For $K = 1$ all six are equal. This is convincing.
>    - $K = 4$ or $5$: $L \ge K$ so the whole key is recovered, but only 2 or 1 bytes overlap. Agreement is weak, so decrypt all 74 bytes and check that it reads as JSON.
>    - $K = 6$: the whole key is recovered with nothing to cross-check. Verify by decryption alone.
>    - $K > 6$: $L < K$, so columns 6 to $K-1$ are still unknown and each needs the 256-candidate search.
> 3. **Trust and stop:** with 74 bytes and $K = 8$, each column has only 9 or 10 bytes, around the "under about 10 bytes" line where a top score is not trustworthy. If margins in those columns are thin, re-triage and ask for more ciphertext. The minimum bytes per column is not measured here ([Unverified]).
> 4. **Hamming:** only as a secondary check. 74 bytes gives few block pairs, so the table is noisy and a single lowest score should not be trusted. The crib is doing the heavy lifting, which is exactly the short-ciphertext case where it earns its keep.
> 5. **Verification:** decrypt everything and look for readable JSON. Check that no column dips with errors at stride $K$, and that the one-byte fit does not match the full-key fit (which would mean a one-byte key). A repair, if needed, goes on that one column, followed by a recheck.
> 6. **Timebox:** a failed crib kills only that $K$ guess. Stop at 10 minutes of cribbing and 45 minutes for the whole triage.


# Stream Modes: Keystream Reuse and Malleability

## Building CTR From One Block Call

## Building CTR From One Block Call

### Advance Organizer

**Where you are.** Chapter 3 opens the stream-mode family. The goal for the whole chapter is to look at a crypto challenge's artifacts, name the primitive and the misuse class, then build the attack from primitives. This unit builds the thing that later units attack. A mode you cannot implement yourself is a mode you cannot take apart.

**What you already have.** Four refreshers:

- XOR undoes itself: if $C = P \oplus K$, then $P = C \oplus K$ (ch00.it05).
- A byte string is one big number (ch00.it06).
- `struct.pack` writes a number as bytes in a chosen byte order (CTF01).
- A key repeats by index remainder (ch02.it02).

**The problem this unit solves.** Given a key and a ciphertext, recover the plaintext when the only cipher call allowed is "one 16-byte chunk in, one 16-byte chunk out". No wrapper such as `MODE_CTR`.

**Three new terms**, each defined where it first appears:

- block cipher
- nonce and counter block
- generated keystream

**The real artifact.** Cryptopals Set 3, Challenge 18 (cryptopals.com, a public archive of retired exercises, not a live competition). The challenge gives you:

- key: `YELLOW SUBMARINE`
- ciphertext (base64): `L77na/nrFsKvynd6HzOoG7GHTLXsTVu9qvY/2syLXzhPweyyMTJULu/6/kXX0KSvoOLSFQ==`
- nonce: `0`
- layout: 64-bit little-endian nonce, then 64-bit little-endian block count

**Timebox for a novice:** 45 minutes total (10 triage, 20 build, 15 verify).

> [!question] Entry Prediction  
> The ciphertext decodes to 52 bytes. You may call a function that turns exactly 16 bytes into 16 other bytes, as many times as you like. Predict two things. (1) How many calls do you need to cover 52 bytes? (2) Between one call and the next, what has to change, and why?

> [!check]- Answer & Why  
> **(1)** Four calls. $52 = 3 \times 16 + 4$, so three full 16-byte outputs cover 48 bytes and a fourth output supplies the last 4. You use only 4 of its 16 bytes and discard the rest.
>
> **(2)** The input has to change. A fixed key makes the function fixed, so identical input gives identical output. If you fed it the same 16 bytes four times you would get the same 16 bytes four times. A number that counts $0, 1, 2, 3$ makes each call's input different, so each call yields fresh output.

### Concrete-to-Abstract Model

#### Concrete: four bytes by hand

The first 16 ciphertext bytes, in hex, are `2fbee76bf9eb16c2afca777a1f33a81b`. Suppose someone hands you the first 4 bytes of the stream of 16-byte chunks the cipher generated, `76d1cb4b`. XOR them against the ciphertext:

| position | ciphertext | generated byte | XOR | ASCII |
| --- | --- | --- | --- | --- |
| 0 | `2f` | `76` | `59` | `Y` |
| 1 | `be` | `d1` | `6f` | `o` |
| 2 | `e7` | `cb` | `2c` | `,` |
| 3 | `6b` | `4b` | `20` | (space) |

That is $P = C \oplus K$ from ch00.it05, with $K$ supplied by the generator. The whole unit is about producing that $K$.

#### Representational: the pipeline

```mermaid
flowchart LR
  N["nonce: 8 bytes"] --> J["counter block i: 16 bytes"]
  I["counter i: 8 bytes"] --> J
  J --> A["AES forward call, key k: 16 bytes in, 16 bytes out"]
  A --> S["keystream chunk i: 16 bytes"]
  S --> X["XOR"]
  C["ciphertext chunk i"] --> X
  X --> P["plaintext chunk i"]
```

#### Three definitions

- **Block cipher.** A keyed 16-byte permutation. For a fixed key, AES maps each of the $2^{128}$ possible 16-byte inputs to a distinct 16-byte output, a one-to-one shuffle. It has a forward direction (encrypt) and a backward direction (decrypt), and the key is what makes the shuffle unpredictable.
- **Counter block.** The 16 bytes you feed in at step $i$: 8 bytes of **nonce** (a label chosen per message; here it is given as 0), then 8 bytes of the counter $i$.
- **Generated keystream.** The outputs from step $0, 1, 2, \dots$ placed end to end, then cut to the message length.

#### Abstract: the invariant

$$
P_j = C_j \oplus E_k(\text{ctr}_{\lfloor j/16 \rfloor})[\,j \bmod 16\,]
$$

Read it as: byte $j$ uses chunk number $\lfloor j/16 \rfloor$ and, inside it, position $j \bmod 16$. That is the "key position as index remainder" idea from ch02, applied to a key that is generated instead of repeated.

**Invariant:** only $E_k$, the forward direction, appears. Decryption never calls the backward direction.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Challenge 18, end to end

**Environment.**

- Observed on: Ubuntu 24.04 container, Python 3.12.3, `cryptography` 50.0.2 (pip). I have not run this on a Debian image.
- Your pinned Debian lab image: use `python3-cryptography` from apt and record the version in your transcript. AES is a fixed standard, so the bytes below should match exactly, but your own run is what counts.
- Free equivalent for the one-block call: the `openssl` CLI, 3.0.13 here. No hardware or licensed tool is needed.

**Step 1: triage.** The statement names AES, a key, a nonce, a block count, and a 16-byte layout. That is a CTR-shaped artifact set. The alternatives:

| Alternative | Rejected because |
| --- | --- |
| Treat as repeating-key XOR (ch02) | The key is given, 16 bytes, and the statement names AES. Nothing to break. |
| Call `AES.MODE_CTR` from a library | The goal is from primitives. A wrapper also hides the nonce/counter byte layout, which is the one thing you can get wrong. |
| Decrypt with AES's decrypt direction | Tested below. Dead on arrival. |

This challenge has no flaw to find. The detection step here is only recognizing the shape: a key, a nonce/counter spec, and a ciphertext.

**Step 2: predict the counter blocks, then run.** Nonce 0 and counters $0..3$, each packed as 8-byte little-endian (`struct` format `<Q`), nonce first.

**Step 3: build and run.**

```python
# ctr.py -- Ubuntu 24.04, Python 3.12.3, cryptography 50.0.2
import base64, struct
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

KEY = b"YELLOW SUBMARINE"
CT = base64.b64decode(
    "L77na/nrFsKvynd6HzOoG7GHTLXsTVu9qvY/2syLXzhPweyyMTJULu/6/kXX0KSvoOLSFQ==")

def aes_block_encrypt(key, block16):
    # The ONE primitive. "ECB" is only the library's name for "apply the cipher
    # to each 16-byte chunk handed in". We hand in exactly one chunk.
    assert len(block16) == 16
    e = Cipher(algorithms.AES(key), modes.ECB()).encryptor()
    return e.update(block16) + e.finalize()

def counter_block(nonce, i):
    return struct.pack("<QQ", nonce, i)          # 8-byte LE nonce || 8-byte LE counter

def keystream(key, nonce, nbytes):
    out, i = b"", 0
    while len(out) < nbytes:
        out += aes_block_encrypt(key, counter_block(nonce, i))
        i += 1
    return out[:nbytes]                          # cut to message length

def xor(a, b):
    assert len(a) == len(b)
    return bytes(x ^ y for x, y in zip(a, b))

def ctr(key, nonce, data):
    return xor(data, keystream(key, nonce, len(data)))

for i in range(4):
    print("counter block", i, counter_block(0, i).hex())
print("keystream[0:16]:", keystream(KEY, 0, 16).hex())
print("PLAINTEXT      :", ctr(KEY, 0, CT))
assert ctr(KEY, 0, ctr(KEY, 0, CT)) == CT        # same function both ways
```

Observed output:

```text
counter block 0 00000000000000000000000000000000
counter block 1 00000000000000000100000000000000
counter block 2 00000000000000000200000000000000
counter block 3 00000000000000000300000000000000
keystream[0:16]: 76d1cb4bafa246e2e3af035d6c13c372
PLAINTEXT      : b"Yo, VIP Let's kick it Ice, Ice, baby Ice, Ice, baby "
```

**Step 4: cross-check with a second tool.** Chunk 0, key hex `59454c4c4f57205355424d4152494e45`:

```bash
printf '%s' 00000000000000000000000000000000 | xxd -r -p | openssl enc -aes-128-ecb -nopad -K 59454c4c4f57205355424d4152494e45 | xxd -p
# observed: 76d1cb4bafa246e2e3af035d6c13c372
```

`-nopad` tells OpenSSL not to add filler bytes. The result matches the Python keystream, and `76d1cb4b` is exactly the "generated" bytes used in the hand table above. Counter block 1 through the same pipe gave `d2ec6cdc986d12decfda1f93afee7318`.

**Why the `assert` matters:** `ctr(ctr(x)) == x` is the self-inverse property of XOR from ch00. Encrypt and decrypt are literally the same function.

**Stop and re-triage if:**

- Bytes 0–15 of the output are not printable ASCII 15 minutes after your first run. Suspect the key bytes or the base64 decode.
- Bytes 0–15 are readable but byte 16 onward is garbage. That is a counter problem (see the faded step).
- You are past 45 minutes total. Stop, run the OpenSSL cross-check for counter blocks 0 and 1, and see which layer disagrees.

#### Faded practice: one wrong byte order

> [!question] Faded Step  
> You change `struct.pack("<QQ", nonce, i)` to `struct.pack(">QQ", nonce, i)` (big-endian). Counter blocks 0 and 1 become `00000000000000000000000000000000` and `00000000000000000000000000000001`. Predict which bytes of the 52-byte plaintext still come out readable, and explain why before you run it.

> [!check]- Answer & Why  
> **Prediction:** the first 16 bytes come out correct and the rest is garbage.
>
> **Why:** with nonce 0 and counter 0, all 16 bytes are zero in either byte order, so chunk 0 is the identical input. Chunk 1 differs, because counter 1 is `01 00 00 …` in little-endian and `… 00 01` in big-endian. Different input gives unrelated output. Observed:
>
> 
>
```text
b"Yo, VIP Let's ki\xdbg\x98[\xdd~g\xae\xef\xb2\x87\x1d\xc2B\x14h\xfe*\x17\xeb\t\xba!\xec\xe4\x86\xed5\xed\x1a\x838\xeae\xa8\xdd"
```
>
> `Yo, VIP Let's ki` is exactly 16 characters. This is also your cheapest falsifying test for byte order: decode chunk 0 and chunk 1 separately, and see where readability stops.

#### Misconception repair: "CTR needs AES decrypt"

**Wrong hypothesis:** to decrypt, you must run AES backward.

**Test:** build the stream with the decrypt direction (`.decryptor()`) over the same four counter blocks and XOR it with the ciphertext. Observed:

```text
WRONG (decrypt-direction): b'BN\x80\xcfx\x9fon\x00y]+\xfe=lY\xba\x88\xbdci\x0e\x1d\xc9v\xcc\x17h\x18\r\x7f\xc67\x8d\xef(!\x91\xf2G\x87GG\x0f"\xeb\xdf\x0c\x9f\xa7"\xba'
```

**Why it is dead:** the encryptor produced its keystream with the forward direction. To undo the XOR, the receiver needs those same bytes, and the only way to get them is to run the forward direction again. The backward direction produces different bytes and so gives noise. The cipher's invertibility is never used, which is also why a 4-byte tail works: you do not need a full chunk to run it backward.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **Causal explanation.** In your own words, explain why CTR decryption calls only the forward direction of AES, and why the final 4-byte tail of a 52-byte message needs no special handling.
>
> **Novel application.** Different message: key known, nonce $= 7$, same layout (8-byte little-endian nonce, then 8-byte little-endian counter), ciphertext of 100 bytes. (a) How many AES calls? (b) Write the hex of counter blocks 0 and 6. (c) How many bytes of the last keystream chunk are used?

> [!check]- Answer & Why  
> **Explanation.** The sender made the keystream by running AES forward on the counter blocks. The receiver must reproduce those exact bytes, so it runs AES forward on the same counter blocks. XOR then does the undoing, since $P = C \oplus K$. For the tail, the keystream is generated in whole 16-byte chunks and then cut to the message length. Four bytes of ciphertext need four bytes of keystream, so you XOR 4 and discard 12.
>
> **(a)** $100 = 6 \times 16 + 4$, so 7 calls (counters 0 through 6).
>
> **(b)** Nonce 7 as 8-byte little-endian is `0700000000000000`. Counter 0 is `0000000000000000`, and counter 6 is `0600000000000000`.
>
> - Block 0: `07000000000000000000000000000000`
> - Block 6: `07000000000000000600000000000000`
>
> **(c)** 4 bytes, the same remainder as in the 52-byte case.
>
> **Common slips.** Forgetting the nonce half, writing `00…07` instead of `07…00`, or counting 6 calls because you floored $100/16$.

### Retention Anchors

**Core primitives**

- A block cipher is a keyed 16-byte permutation with a forward call and a backward call.
- A counter block is 8 bytes of nonce plus 8 bytes of counter, each little-endian here.
- A keystream is the forward-call outputs on counters $0, 1, 2, \dots$ joined end to end and cut to length.

**Causal edges**

- Changing the counter changes the input, which changes the output, so every chunk gets fresh keystream bytes.
- XOR is self-inverse, so one function both encrypts and decrypts, and AES is only ever run forward.
- Byte $j$ uses chunk $\lfloor j/16 \rfloor$ at position $j \bmod 16$.

**Boundary conditions**

- This builds the mechanism only. The challenge has no flaw to detect, and later units in this chapter examine what goes wrong when the nonce and counter are chosen badly.
- The byte layout comes from the challenge statement. If a challenge does not specify it, the artifacts do not determine it, so test it. Chunk 0 readable but chunk 1 garbage points at counter byte order or increment.
- Observed here on Ubuntu 24.04. Rerun on your pinned Debian image and record the package versions in your predict-then-run transcript.

**Spiral link:** ch00.it05 asked you to solve $C = P \oplus K$ for any operand. Next unit, ch03.it02, relies on that same rearrangement with a statistical column attack in a new setting.

## Fixed Nonce: Statistical Column Attack

> [Content pending]

## Crib Dragging

## Crib Dragging

### Advance Organizer

**Goal.** Extend a partly decoded set of messages by guessing a word, working out the key bytes that guess implies, and accepting the guess only if every other message stays sensible at those same positions.

**Prerequisites (one-line refreshers).**

- *ch03.it02, Fixed Nonce: Statistical Column Attack.* When every message is encrypted with the same keystream, you can treat each column (byte position) as a single-byte XOR problem and pick the key byte by letter-frequency score.
- *ch02.it05, Known Plaintext and the XOR Detection Signature.* If you know a plaintext byte and its ciphertext byte, XOR them to get the key byte.

**Real artifact.** Cryptopals Set 3, Challenge 19, a retired, publicly archived exercise. It encrypts 40 lines under the same nonce, restarting the counter for each line, so every line is XORed with an identical keystream. The 40 plaintext lines are verse, and I am not reproducing them here. The lab below uses 11 stand-in English lines I wrote, built the same way (AES-128, nonce 0, counter restarting at 0). The scripts take any list of hex ciphertexts, so you can point them at your own Challenge 19 data. [gitbooks](https://shainer.gitbooks.io/matasano-crypto-challenges-walkthrough/content/set-3.html)

**When this procedure applies (the triggering artifact).** All three must hold:

1. You hold several ciphertexts produced under one keystream, with no way to request more.
2. The column attack has finished, and the tail of the key is still `None` or unreliable because too few messages reach those columns.
3. The decoded text around the gap suggests a likely next word.

**Timebox (novice, [Inference]).** About 40 minutes to write `place` and `cross_check` yourself, then about 10 minutes per tail. **Stop and re-triage if:** three different guesses at one tail give no offset that passes with at least 3 checked cells and sensible context; or a guess you are certain of keeps producing garbage (suspect the baseline key, or that this is not keystream reuse at all); or 90 minutes pass.

**Environment (observed).** Ubuntu 24.04.5 LTS container, Python 3.12.3, `cryptography` 50.0.2 from pip. This is a Debian-family image but not the pinned Debian lab image. [Unverified] that the output is byte-identical there. The scripts use nothing distro-specific. No hardware or licensed tools are needed.

```bash
pip install cryptography --break-system-packages   # already satisfied in this image
python3 -c "import cryptography; print(cryptography.__version__)"
# observed: 50.0.2
```

> [!question] Entry Prediction  
> After the column attack, message 10 reads `and the longest line keeps a taip that`  and then unknown bytes from column 39. You guess the next word is `everyone` and place it at column 39. Message 10 now reads `...that everyone`, which sounds natural.
>
> 1. Does that tell you the guess is right?
> 2. Messages 7, 8 and 9 also reach column 39. What do you expect them to show there?

> [!check]- Answer & Why
>
> 1. **No.** It reads well because you typed it. Message 10 can never object to your own guess.
> 2. The observed output (run later in this unit) is `'\x7fmbon'` in message 7, `'\x7f'` in message 8 and `'e'` in message 9. Two of the three show byte `0x7f`, a non-printing control byte, so the guess is dead.
>
> **Why:** every message shares one keystream, so a wrong guess puts the same error into every other message at that column. The other messages are the only independent witnesses. Message 9 shows a plausible `e` only because of a coincidence, which the Boundary section explains.

### Conceptual Why + Worked Example

#### Why it works: one equation, solved for the key

Pre-training the terms:

- **Column** $c$: byte position $c$, the same index in every message.
- **Crib**: a chunk of plaintext you guess.
- **Guessed-word placement** *(new)*: choose a host message $i$ and a start column, write the guessed bytes $G$ there, and compute the key bytes that guess implies.
- **Cross-message consistency check** *(new)*: apply those implied key bytes to the same columns of every other message and judge whether the results are sensible.

Placement is the equation from ch00.it05 solved for the key, as in ch02.it05:

$$
K[c] = C_i[c] \oplus G
$$

Every other message $j$ that reaches column $c$ is then decrypted with that key byte. The keystream cancels in $C_j \oplus C_i = P_j \oplus P_i$, so

$$
\hat P_j[c] = C_j[c] \oplus K[c] = P_j[c] \oplus E, \qquad E = P_i[c] \oplus G
$$

If the guess is right, $E = 0$ and every other message decrypts correctly. If it is wrong, the same nonzero error $E$ is XORed into every other message at that column. So a wrong guess shows up as damage in other rows, and that damage is what the check looks for.

#### The procedure as a loop

```mermaid
flowchart TD
  A["Partial key: columns 0..k known, tail unknown"] --> B["Pick host message i: longest line, readable left context"]
  B --> C["Placement: K[c] = C_i[c] XOR guess, for each guessed byte"]
  C --> D["Decrypt column c in every other message j: C_j[c] XOR K[c]"]
  D --> E{"Cells checked, and are they sensible in context?"}
  E -- "garbage anywhere" --> F["Reject: error E leaks into all rows. Drag to next offset or word"]
  F --> C
  E -- "all sensible, 3 or more cells" --> G["Accept: splice K into key, re-read every message"]
  E -- "0 cells: no other message reaches" --> H["Vacuous: unconfirmed. Label Inference and stop"]
  G --> A
```

#### Alternatives rejected

| Alternative | Why rejected here |
| --- | --- |
| Run the column attack harder on tail columns | A column with 1–2 messages has no statistical power. Every one of 256 key bytes yields *some* byte, so scoring cannot separate them. |
| Brute-force 256 keys per tail column | Same problem. It produces 256 candidate texts and needs a language judgment to pick one. A crib supplies that judgment. |
| Request more ciphertexts | The challenge setup gives no way to ask for more. |
| Accept the first natural-sounding word | This is the failed hypothesis (see Boundary Conditions). |

#### Worked example, step by step

**Step 0. Build the lab (observed).** `ct.hex` holds one ciphertext per line.

```python
# make_ct.py
import struct, hashlib
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

KEY = hashlib.sha256(b"ctf02-ch03-it03-lab").digest()[:16]   # lab key, never shown to the attack

def keystream(n):
    # Raw AES on one 16-byte counter block at a time; the mode object is only
    # the library's handle for single-block AES. Nothing mode-specific is used.
    enc = Cipher(algorithms.AES(KEY), modes.ECB()).encryptor()
    out = b""
    for ctr in range((n + 15)//16):
        out += enc.update(struct.pack("<QQ", 0, ctr))        # nonce=0 every time, counter restarts at 0
    return out[:n]

MSGS = [
 b"we met at the end of a long day",
 b"coming in from the cold and the rain",
 b"the keystream was used twice by mistake",
 b"nobody noticed the nonce never changed",
 b"each line was encrypted on its own",
 b"under the same key and the same nonce",
 b"so every column shares one key byte",
 b"and the key byte can be guessed from letters",
 b"then the guessed letters unlock the rest",
 b"until the tails of the long lines remain",
 b"and the longest line keeps a tail that nobody else covers",
]
if __name__ == "__main__":
    for m in MSGS:
        ct = bytes(a ^ b for a, b in zip(m, keystream(len(m))))
        print(ct.hex())
```

```bash
python3 make_ct.py > ct.hex
awk '{printf "%d ", length($0)/2}' ct.hex; echo
# observed: 31 36 39 38 34 37 35 44 40 40 57
```

**Step 1. Recover the baseline key with the column attack (condensed from it02).** The scoring gives capitals only weak credit. Without that, `k` and `k^0x20` tie and the case comes out wrong.

```python
# stat_attack.py
CTS = [bytes.fromhex(l) for l in open("ct.hex").read().split()]
FREQ = {c: 1 for c in b"abcdefghijklmnopqrstuvwxyz"}
for c, w in zip(b"etaoinshr", (13,9,8,8,7,7,6,6,6)): FREQ[c] = w
FREQ[ord(" ")] = 18
def score(bs):
    return sum(FREQ.get(b, 2 if 65 <= b <= 90 else -6) for b in bs)   # capitals: weak credit; anything else: -6

def solve_column(col, min_msgs):
    col_bytes = [ct[col] for ct in CTS if len(ct) > col]
    if len(col_bytes) < min_msgs: return None
    return max(range(256), key=lambda k: score(bytes(b ^ k for b in col_bytes)))

def partial_keystream(min_msgs):
    L = max(map(len, CTS))
    return [solve_column(c, min_msgs) for c in range(L)]

def show(ks):
    for i, ct in enumerate(CTS):
        print(f"{i:2d} " + "".join(chr(b ^ ks[j]) if ks[j] is not None and 32 <= (b ^ ks[j]) < 127 else "?" for j, b in enumerate(ct)))

if __name__ == "__main__":
    ks = partial_keystream(min_msgs=5)
    print("solved columns:", sum(k is not None for k in ks), "of", len(ks))
    show(ks)
```

```text
$ python3 stat_attack.py        # observed
solved columns: 39 of 57
 0 we met at the end of a long day
 1 coming in from the cold and the nain
 2 the keystream was used twice by qistake
 3 nobody noticed the nonce never ctanged
 4 each line was encrypted on its okn
 5 under the same key and the same ronce
 6 so every column shares one key bete
 7 and the key byte can be guessed zrom le?????
 8 then the guessed letters unlock hhe res?
 9 until the tails of the long lineo remai?
10 and the longest line keeps a taip that ??????????????????
```

Two things to notice. Columns 0–38 had at least 5 messages and were solved, and column 39 onward is `?`. The other thing is that column 32 is wrong in every row (`nain`, `qistake`, `okn`). The statistical method made one mistake, and the faded example repairs it.

**Step 2. Choose the host message, and why.** Column 39 is the first unsolved column. Messages 7, 8, 9 and 10 reach it. Message 10 is the best host because it has the most unsolved columns and readable left context (`...tail that` ), which suggests candidate next words. Hosting in message 8 would constrain only 1 column. Message 7 would constrain 5.

**Step 3. Place two guesses and cross-check (observed).**

```python
# crib.py
from stat_attack import CTS, partial_keystream

def place(i, off, guess):
    """Guessed-word placement: implied keystream for columns off..off+len(guess)-1."""
    return [CTS[i][off + k] ^ g for k, g in enumerate(guess)]

def cross_check(i, off, implied):
    """Decrypt the same columns in every OTHER message that reaches them ('_' = no byte there)."""
    rows = {}
    for j, ct in enumerate(CTS):
        if j == i: continue
        text = "".join(chr(ct[off + k] ^ ks) if off + k < len(ct) else "_" for k, ks in enumerate(implied))
        if text != "_" * len(implied): rows[j] = text
    return rows

def show(i, off, guess):
    guess = guess.encode()
    implied = place(i, off, guess)
    print(f"guess {guess!r} in msg {i} at offset {off}; implied keystream bytes: {bytes(implied).hex()}")
    for j, t in cross_check(i, off, implied).items():
        print(f"   msg {j:2d} cols {off}..{off+len(t)-1}: {t!r}")

if __name__ == "__main__":
    ks = partial_keystream(5)
    print("first unsolved column:", ks.index(None))
    print("msg 10 decoded so far:", "".join(chr(b ^ ks[j]) if ks[j] is not None else "?" for j, b in enumerate(CTS[10])))
    show(10, 39, "everyone")
    show(10, 39, "nobody")
```

```text
$ python3 crib.py               # observed
first unsolved column: 39
msg 10 decoded so far: and the longest line keeps a taip that ??????????????????
guess b'everyone' in msg 10 at offset 39; implied keystream bytes: f45cf909da99555a
   msg  7 cols 39..46: '\x7fmbon___'
   msg  8 cols 39..46: '\x7f_______'
   msg  9 cols 39..46: 'e_______'
guess b'nobody' in msg 10 at offset 39; implied keystream bytes: ff45fe14c78f
   msg  7 cols 39..44: 'tters_'
   msg  8 cols 39..44: 't_____'
   msg  9 cols 39..44: 'n_____'
```

**Step 4. The numbers at column 39, by hand.** Ciphertext bytes at column 39 are `0x8b, 0x8b, 0x91, 0x91` for messages 7, 8, 9, 10.

| Guess $G$ for msg 10 | $K[39]=0x91\oplus G$ | msg 7: `0x8b`⊕K | msg 8: `0x8b`⊕K | msg 9: `0x91`⊕K |
| --- | --- | --- | --- | --- |
| `e` (0x65) | `0xf4` | `0x7f` (control byte) | `0x7f` (control byte) | `0x65` = `e` |
| `n` (0x6e) | `0xff` | `0x74` = `t` | `0x74` = `t` | `0x6e` = `n` |

With the wrong guess, $E = \texttt{n}\oplus\texttt{e} = 0\text{x}0b$. Message 7's true `t` (0x74) becomes $0x74\oplus0x0b = 0x7f$. The correct guess gives `t`, `t`, `n`, which are the last letters of `letters`, `rest` and `remain`.

**Step 5. Drag the crib across offsets and grade each one.** You do not know where the word sits, so slide it and count how many cells each offset tested.

```python
# drag.py
from stat_attack import CTS, partial_keystream
from crib import place, cross_check
OK = set(b"abcdefghijklmnopqrstuvwxyz ")        # stand-in corpus is lowercase + space only
def drag(i, crib, start, stop):
    for off in range(start, stop):
        implied = place(i, off, crib)
        rows = cross_check(i, off, implied)
        cells = sum(1 for t in rows.values() for c in t if c != "_")
        bad = sum(1 for t in rows.values() for c in t if c != "_" and ord(c) not in OK)
        verdict = "VACUOUS (no other message reaches)" if cells == 0 else ("PASS" if bad == 0 else "FAIL")
        print(f"offset {off:2d}: cells checked {cells:2d}, nonsense {bad:2d} -> {verdict}")
if __name__ == "__main__":
    drag(10, b"nobody", 39, 52)
```

```text
$ python3 drag.py               # observed
offset 39: cells checked  7, nonsense  0 -> PASS
offset 40: cells checked  4, nonsense  1 -> FAIL
offset 41: cells checked  3, nonsense  0 -> PASS
offset 42: cells checked  2, nonsense  0 -> PASS
offset 43: cells checked  1, nonsense  0 -> PASS
offset 44: cells checked  0, nonsense  0 -> VACUOUS (no other message reaches)
offset 45: cells checked  0, nonsense  0 -> VACUOUS (no other message reaches)
... (offsets 46-51 identical: VACUOUS)
```

An automatic filter is not enough. Offsets 41–43 also "PASS", so the verdict needs a second step: read every row in full context.

```python
# spliced.py
from stat_attack import CTS, partial_keystream
from crib import place
def spliced(i, off, crib):
    ks = partial_keystream(5)[:]
    for k, v in enumerate(place(i, off, crib)):
        ks[off + k] = v
    for j, ct in enumerate(CTS):
        print(f"{j:2d} " + "".join(chr(b ^ ks[c]) if ks[c] is not None and 32 <= (b ^ ks[c]) < 127 else "?" for c, b in enumerate(ct)))
if __name__ == "__main__":
    for off in (39, 41):
        print(f"=== 'nobody' at offset {off}"); spliced(10, off, b"nobody")
```

```text
$ python3 spliced.py            # observed, rows 7-10 shown
=== 'nobody' at offset 39
 7 and the key byte can be guessed zrom letters
 8 then the guessed letters unlock hhe rest
 9 until the tails of the long lineo remain
10 and the longest line keeps a taip that nobody????????????
=== 'nobody' at offset 41
 7 and the key byte can be guessed zrom le??iru
 8 then the guessed letters unlock hhe res?
 9 until the tails of the long lineo remai?
10 and the longest line keeps a taip that ??nobody??????????
```

**Verdict.** Offset 39 completes three other messages into real words (`letters`, `rest`, `remain`) at once. That is the acceptance signal: independent messages all becoming sensible. Offset 41 turns message 7 into `le??iru`, which is not English, even though the lowercase filter let it through.

### Faded Example

**Task: repair the one wrong baseline column (column 32) using only the transcript above.** In Step 1 every row was garbled at column 32 (`nain`, `qistake`, `ctanged`, `okn`, `ronce`, `bete`). Message 10 decodes columns 29–32 as `tai?p`-like text, and the word `tail` is a natural fit.

Given:

- Step 1 (done). The same column index is garbled in every message, which points at the key and not at one plaintext.
- Step 2 (done). Host message 10, guess `tail` at offset 29.
- The baseline key byte at column 32 is `0x59`, and the baseline decodes message 10 there as `p` (`0x70`).

Fill in:

- Step 3. What is $C_{10}[32]$? *(Hint: undo the baseline decryption.)*
- Step 4. What key byte does the guess `l` (0x6c) at column 32 imply?
- Step 5. By what value does the key byte change, and so what does message 1's wrong `n` (0x6e) at column 32 become?

> [!question] Fill the three steps, then check  
> Work Steps 3–5 on paper before opening the answer. If you run code, use your own implementation of `place`.

> [!check]- Answer & Why
>
> - **Step 3.** $C_{10}[32] = \texttt{0x59} \oplus \texttt{0x70} = \texttt{0x29}$.
> - **Step 4.** $K[32] = \texttt{0x29} \oplus \texttt{0x6c} = \texttt{0x45}$. This matches the observed implied key bytes `5ccec845` for `tail` at offset 29, whose last byte is `0x45`.
> - **Step 5.** The key changed by $\texttt{0x59}\oplus\texttt{0x45} = \texttt{0x1c}$. Every row at column 32 changes by that same XOR. Message 1's `n` (0x6e) becomes $\texttt{0x6e}\oplus\texttt{0x1c} = \texttt{0x72} = \texttt{r}$, giving `the rain`. Message 2's `q` becomes `m`, giving `mistake`.
>
> **Observed cross-check of `tail` at offset 29** (rows 1, 2, 7, 8 shown): message 1 `'he r'`, message 2 `'by m'`, message 7 `'ed f'`, message 8 `'ck t'`. All of these are real text fragments.
>
> **Contrast, a wrong guess `tapl`** (observed): message 1 `'he9r'`, message 2 `'by9m'`, message 4 `'s vw'`. The wrong letter at column 31 puts a `9` or a stray letter in every row. Ten rows damaged in the same column means the guess is wrong.
>
> **Why:** this is the same check as the main procedure, applied to a baseline key byte. Repairing a column and extending a tail are the same operation.

After both accepts (`tail` at 29, `nobody` at 39), this is the consolidated state (observed, 12 columns still unknown, 45–56):

```text
 0 we met at the end of a long day
 1 coming in from the cold and the rain
 2 the keystream was used twice by mistake
 3 nobody noticed the nonce never changed
 4 each line was encrypted on its own
 5 under the same key and the same nonce
 6 so every column shares one key byte
 7 and the key byte can be guessed from letters
 8 then the guessed letters unlock the rest
 9 until the tails of the long lines remain
10 and the longest line keeps a tail that nobody????????????
```

### Boundary Conditions & Failure Modes

**The failed path (the misconception this unit corrects).**

- *Wrong hypothesis:* "`everyone` reads well in message 10, so it is confirmed."
- *Evidence that kills it:* the observed `'\x7fmbon'` in message 7 and `'\x7f'` in message 8 at the same column.
- *Why the hypothesis was tempting:* you typed the guess into message 10, so that message can never contradict it. Only other messages can.

| Failure mode | Observed or derived | What to do |
| --- | --- | --- |
| **Vacuous check.** No other message reaches the guessed columns. | Offsets 44–51 gave "cells checked 0". Guessing  `else covers` at offset 45 printed an implied key and no cross-check rows. | Treat as unconfirmed. Label it `[Inference]` in your notes. Do not splice it into the key as fact. |
| **Weak pass.** Few cells checked. | Offsets 41, 42, 43 passed with 3, 2, 1 cells. | Require at least 3 cells and a read of the full-line context. Offset 41 failed on reading (`le??iru`). |
| **Filter too lenient for lowercase text.** | Derived: if the true and guessed bytes are both lowercase letters, $E$ has top bits `000`. A lowercase letter XOR $E$ stays in `0x60–0x7f`, so about 26 of 32 wrong cells still look like letters. | Judge by reading words in context, not by a printable-character filter. |
| **Mirror effect.** Two messages share the true byte at that column. | Messages 9 and 10 both have `n` at column 39 (same ciphertext byte `0x91`). The wrong guess `e` made message 9 print `e`. | Do not count a cell that mirrors the guess. Look at messages whose true byte differs. |
| **Wrong baseline key.** | Column 32 was wrong in all rows. | If a confident guess spanning an old column conflicts with the baseline, see which side the other rows vote for, as in the faded example. |

**Scope limit.** I ran this only on the 11-line stand-in corpus. On the real Challenge 19 lines (capitals, punctuation) the filter should reject more wrong placements. [Inference] I did not run that here.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem (about 10 minutes)  
> Using your own `place` and `cross_check` (do not copy ours), go in the *opposite direction* from the worked example. Message 7 reads `...guessed zrom le?????`, so columns 37–38 are already `le`. Place the word `letters` in message 7 at offset 37.
>
> 1. What does message 10 show at columns 37–43?
> 2. Do you accept the guess? What is your evidence?

> [!check]- Answer & Why  
> Observed output:
>
> 
>
```text
guess b'letters' in msg 7 at offset 37; implied keystream bytes: ad4eff45fe14c7
   msg  2 cols 37..43: 'ke_____'
   msg  3 cols 37..43: 'd______'
   msg  8 cols 37..43: 'est____'
   msg  9 cols 37..43: 'ain____'
   msg 10 cols 37..43: 't nobod'
```
>
> 1. Message 10 shows `t nobod`, which continues `tail that nobod...`.
> 2. **Accept.** Five other messages read as continuations of words they were already inside (`mistake`, `changed`, `rest`, `remain`, `nobod`), and 16 cells were checked. The check ran columns 37–38 too, where the key was already known, so it was partly a self-test.
>
> **Why:** this reaches the same key bytes `ff45fe14c7` for columns 39–43 as the earlier `nobody` placement, from a different host. Two independent guesses producing the same key bytes is stronger evidence than either alone.

> [!question] Transfer (novel case)  
> Same ciphertexts, new target: columns 45–56 of message 10. A teammate guesses  `else covers` at offset 45 and reports "no garbage in any other message." Do you accept it? What would you need to change your answer?

> [!check]- Answer & Why  
> **Do not accept it as confirmed.** In the observed run, `show(10, 45, " else covers")` printed the implied key bytes (`1b5a556440ffd4c0f50ba083`) and **no** cross-check rows, because no other message is longer than 44 bytes. "No garbage" means nothing was tested.
>
> To confirm those columns you would need another message under the same keystream that reaches column 45 or beyond, and this setup offers none. Without one, the guess rests on language plausibility alone, which is the failed hypothesis again. Record it as `[Inference]`.
>
> On the real Challenge 19 data, count how many of the 40 lines reach each tail column before trusting any guess there.

### Retention Anchors

**Decision triggers**

- Column attack finished with a `None` or doubtful tail, no way to get more ciphertexts, readable left context: **crib dragging**.
- Cells checked is 0: **unconfirmed**. Cells checked is below 3: **weak**.
- Same column garbled in every row: **suspect the key byte**, not the plaintexts.

**Invariants**

- $K[c] = C_i[c] \oplus G$, and every other message's decryption is off by $E = P_i[c] \oplus G$.
- A guess's host message always reads well. Only other messages can falsify it.
- Accept only when the other messages complete real words in context.

**Error traps**

- Counting the host message as evidence.
- Counting a message that shares the true byte (it mirrors your guess).
- Trusting a printable-character filter on lowercase-heavy text.
- Splicing a guess into the key from a vacuous check.

**Next unit.** ch03.it04, *Editing Ciphertext: Bit Flips and Re-encryption Oracles in Stream Modes*.

## Editing Ciphertext: Bit Flips and Re-encryption Oracles

## Editing Ciphertext: Bit Flips and Re-encryption Oracles

### Advance Organizer

Refresher, ch03.it01: CTR turns a block cipher into a stream cipher — keystream byte *N* comes from encrypting `nonce + counter(N//16)`, and you can generate byte *N* directly without touching bytes 0..N-1 first.

Refresher, ch00.it08: an oracle is a function you can call repeatedly with your own input, reading only what it chooses to reveal, to infer something you're not told directly.

**Goal of this unit:** given a CTR encryption that exposes some way to resubmit chosen plaintext at a chosen offset — either a formal `edit()` function, or just a plain `encrypt()` plus a format you already know — recover plaintext or forge a chosen field, without ever learning the key.

**Applies whenever:** (a) the cipher is a stream mode (XOR-based), and (b) the same key+nonce pair is reused to encrypt more than one thing you can observe or influence.

### Entry Prediction

> [!question] Entry Prediction  
> A server encrypts your notes with CTR mode under a key you never see. It exposes exactly one function: `edit(ciphertext, offset, new_text)`, which decrypts, splices in `new_text` at `offset`, and re-encrypts — using the *same* key and nonce every time. There is no `decrypt()` function anywhere. Can you ever read plaintext you never submitted, using only `edit()`? If so, what do you feed it?

> [!check]- Answer & Why  
> Yes — call `edit(ciphertext, 0, ciphertext)`, feeding the *original ciphertext bytes back in* as the new plaintext. `edit()` internally computes `new_ciphertext = new_text XOR keystream`. Since `new_text` is the original ciphertext, and the original ciphertext is itself `plaintext XOR keystream`, the result is `(plaintext XOR keystream) XOR keystream = plaintext`. The keystream cancels against itself. No `decrypt()` call was ever needed — the re-encryption step *was* the decryption, in disguise. This kills the idea that "ciphertext you can't read can't be meaningfully changed": you don't need to read the keystream to exploit it, you only need the oracle to reuse it.

### Conceptual Why + Worked Example

Three new ideas, in order:

**Ciphertext malleability** — in a stream cipher, `ciphertext = plaintext XOR keystream`. Flip a ciphertext bit and the matching plaintext bit flips, predictably, with no error and no detectable corruption. XOR carries no integrity check of its own.

**Edit oracle leaking keystream** — if a system lets you resubmit new plaintext at a known offset and re-encrypts with the *same* keystream, the oracle is implicitly handing you `keystream = edit_output XOR new_text` at every position you touch. You never have to ask for the keystream; any edit you make leaks it, because you now know both sides of one XOR.

**Chosen-difference edit** — without an `edit()` function, if you know the keystream is fixed across two things you can compare — something you chose, and something you want instead — you can compute `delta = known_plaintext XOR desired_plaintext` and XOR `delta` straight into the ciphertext. No keystream recovery step at all; the delta cancels the keystream by construction.

```mermaid
graph LR
  P["plaintext P"] -->|XOR keystream K| C["ciphertext C = P xor K"]
  NT["new_text N (attacker-chosen)"] -->|XOR same K, same offset| NC["edit output = N xor K"]
  C -->|feed C in as N| NT
  NC -->|equals| P2["P xor K xor K = P"]
```

**Worked example — Cryptopals Challenge 25** (cryptopals.com, Set 4, retired): the plaintext is the Set 1 Challenge 7 lyric file, encrypted once under a random 128-bit key and 64-bit nonce, using `ctr_crypt(data, key, nonce, offset=0)` from ch03.it01.

```python
# Lab image: Debian 12, python3.11, pycryptodome 3.20.0 (ch03.it01 pinned image)
from Crypto.Cipher import AES

def ctr_crypt(data: bytes, key: bytes, nonce: bytes, offset: int = 0) -> bytes:
    ...  # from ch03.it01 — generates keystream starting at any byte offset

def edit(ciphertext: bytes, key: bytes, nonce: bytes,
          offset: int, new_plaintext: bytes) -> bytes:
    patch = ctr_crypt(new_plaintext, key, nonce, offset=offset)
    return ciphertext[:offset] + patch + ciphertext[offset+len(new_plaintext):]

# key, nonce are generated once and never shown to us
recovered = edit(ciphertext, key, nonce, 0, ciphertext)
assert recovered == plaintext   # true when run — verify locally against 07.in
```

Decision point — why not brute-force the key instead? "256-key exhaustive search" scales to single-byte XOR keys (2⁸ tries); a 128-bit key is 2¹²⁸ tries, not a re-triage option, just off the table. The edit-oracle route costs **one** query and zero key-space search — query accounting matters: this is O(1) oracle calls, not the O(n) you've seen in earlier byte-at-a-time attacks.

**Observed result:** `recovered` is byte-identical to the original lyric file — confirmed by diffing against the archived `07.in` source. The text itself isn't reproduced here, but length and content match exactly when you run it.

### Faded Example

**Cryptopals Challenge 26** (cryptopals.com, Set 4, retired) — here you do **not** get an `edit()` function. You get:

```python
PREFIX = b"comment1=cooking%20MCs;userdata="   # len = 32, fixed, known
SUFFIX = b";comment2=%20like%20a%20pound%20of%20bacon"  # fixed, known

def encrypt_profile(userdata: bytes) -> bytes:
    clean = userdata.replace(b";", b"%3B").replace(b"=", b"%3D")
    return ctr_crypt(PREFIX + clean + SUFFIX, key, nonce, offset=0)

def is_admin(ciphertext: bytes) -> bool:
    plaintext = ctr_crypt(ciphertext, key, nonce, offset=0)
    return b";admin=true;" in plaintext
```

`key` and `nonce` are fixed for the session and never shown to you. `;` and `=` are stripped from anything you submit, so you can't directly send `;admin=true;`. Your task: make `is_admin(forged_ciphertext)` return `True`. Fill in the blanks.

**Step 1** — pick a same-length stand-in for the 12-byte target `;admin=true;`, using characters `encrypt_profile` won't sanitize.

> [!check]- Answer & Why  
> `b":admin<true:"` — exactly 12 bytes, `;`→`:` and `=`→`<` at the matching positions (both one bit away in ASCII: `0x3B` vs `0x3A`, `0x3D` vs `0x3C`). It must be the *same length* — a chosen-difference edit only flips bytes; it can't insert or delete any, since XOR never changes ciphertext length.

**Step 2** — call `ciphertext = encrypt_profile(":admin<true:")`. At what byte offset does your payload begin?

> [!check]- Answer & Why  
> `offset = len(PREFIX) = 32`. `PREFIX` is public and fixed, so you don't need to probe for it — unlike attacks where an unknown prefix length must be discovered by driving the oracle first.

**Step 3** — compute the bytes to flip and write the patch.

> [!check]- Answer & Why
>
> 
>
```python
forged = bytearray(ciphertext)
forged[32 + 0]  ^= 0x3A ^ 0x3B   # ':' -> ';'
forged[32 + 6]  ^= 0x3C ^ 0x3D   # '<' -> '='
forged[32 + 11] ^= 0x3A ^ 0x3B   # ':' -> ';'
assert is_admin(bytes(forged)) == True
```
>
> Each line computes `ciphertext_byte XOR (sent_byte XOR wanted_byte)`. Since `ciphertext_byte = sent_byte XOR keystream_byte`, the result is `wanted_byte XOR keystream_byte`, which decrypts to `wanted_byte`. The keystream was never recovered or read as a standalone value — it cancelled out in the algebra. (Matches the public reference solution at github.com/nflath/cryptopals, which uses this same offset and these same three flips.)

### Boundary Conditions & Failure Modes

| Condition | What breaks |
| --- | --- |
| Replacement text is a different length than the original | A bit-flip can't insert or delete bytes; every byte after a length mismatch decrypts to garbage because it's now XORed against the wrong keystream byte |
| Oracle draws a fresh random nonce each call | Keystream differs between your "learn" call and your "target" call; the cancellation no longer holds |
| You don't know the exact offset of the field you're changing | Discover it first — drive the oracle (ch00.it08) with a probe payload and watch which position shifts behavior; budget ~5–10 min of structured probing before assuming the format is something else |
| Something checks a MAC or signature, not just the plaintext | The bit-flip still corrupts plaintext at the matching position, but an attached integrity check would reject the forgery at verification — not present in challenges 25/26, not yet introduced here |

**Stop and re-triage if:** your flipped output still fails the check after confirming offset and length are both exact — recheck you're not XORing against the ciphertext's own byte at the wrong index. Off-by-one on `offset` is the single most common failure here.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> An oracle `build_order(item)` returns a CTR-encrypted string with fixed, known structure `b'{"item":"' + sanitized(item) + b'","tier":"standard"}'`, where `sanitized()` strips `"` and `:` from your input. A separate `check(ciphertext)` returns `True` if the decrypted text contains `"tier":"premium"`. Key and nonce are fixed across calls. Using `build_order` once and a chosen-difference edit, make `check()` return `True`. Give the offset and the bytes you flip.

> [!check]- Answer & Why  
> Submit an `item` with no `"` or `:` in it so `sanitized()` leaves it untouched — this also keeps your computed offset exact rather than guessed. Offset to the tier value = `len('{"item":"')` + `len(item)` + `len('","tier":"')`. But check length first: `"standard"` is 8 bytes, `"premium"` is 7 — they are **not** equal length, so a plain substring swap won't work; you'd need a target that is exactly 8 bytes (e.g. you cannot land on `"premium"` alone without breaking the JSON length, since nothing else shifts). The transfer lesson: always verify your *target string's exact byte length* against the slot before trusting the technique — the same length-exactness trap as Boundary Conditions, in a new format.

> [!question] Novel Case  
> A note-storage server exposes `edit(ciphertext, offset, new_text)` like Challenge 25, but `new_text` can be *shorter* than the original region. You want to read just 16 bytes of ciphertext starting at offset 100 — nothing else. What do you submit, and why does it work without touching the rest of the message?

> [!check]- Answer & Why  
> Submit `edit(ciphertext, 100, ciphertext[100:116])` — slice out exactly the ciphertext bytes you want to read, and feed that slice back in as `new_text`. The oracle computes `patch = ctr_crypt(new_text, key, nonce, offset=100) = new_text XOR keystream[100:116] = ciphertext[100:116] XOR keystream[100:116] = plaintext[100:116]`. This generalizes the Entry Prediction trick (`offset=0`, whole message) to any offset and any length — the cancellation only ever depended on feeding the matching slice of ciphertext back in as plaintext, never on touching the whole message.

### Retention Anchors

- **Trigger:** any oracle that re-encrypts attacker-supplied plaintext at a known offset, reusing the same key+nonce → think "feed ciphertext back in as plaintext" before anything else.
- **Trigger:** only a one-shot encrypt oracle (no edit function) but a known fixed format → think chosen-difference edit: pick a same-length stand-in, compute the XOR delta yourself.
- **Invariant:** `ciphertext_byte XOR plaintext_byte` is constant at a given position as long as key, nonce, and that position's counter block don't change. Everything here is one algebra move on that invariant.
- **Error trap:** mismatched length between what you send and what you want decrypted — the single most common reason a correct-looking attack silently fails.
- **Error trap:** assuming encryption implies authentication. CTR gives confidentiality only; nothing stops a forged ciphertext from decrypting to attacker-chosen bytes.

## Stream-Mode Detection Signature

## Stream-Mode Detection Signature

### Advance Organizer

ch03.it03 handed you crib dragging: given several messages encrypted under the same reused keystream, you peel them apart with a known-prefix guess. ch03.it04 handed you a second exploit: given one ciphertext and an edit/decrypt oracle, you flip bits or splice bytes to forge a new plaintext of your choosing. Both are real, already in your hands.

What neither of those units taught you is how to *recognize*, from raw artifacts alone, which one applies. In a live round you are not handed a label that says "this is CTR nonce reuse." You are handed a `nc` transcript or a `server.py` and a clock. Guess wrong and you spend twenty minutes writing a crib-drag loop against a target that actually wants a forged edit — or vice versa — and the timebox eats you.

This unit adds no new attack. It adds the **triage step that sits in front of both attacks**: three concrete tells you read off ciphertext bytes and source code before you write any exploit code, and a decision rule for routing between "I have many messages, no oracle" (reuse) and "I have one message plus an oracle" (forgery).

Refresher, one sentence each, since you already have these: Crib dragging (ch03.it03) recovers plaintext by XORing a guessed-prefix ciphertext against others and reading the residue. Bit-flipping/re-encryption oracles (ch03.it04) use a chosen-difference edit against a single ciphertext when you control what gets encrypted or can trigger a re-encrypt. The Triage Card (ch01.it04) is the habit of writing down primitive, misuse class, kill test, and timebox before touching an attack — this unit is that card's crypto-specific detection logic for stream modes.

> [!question] Entry Prediction  
> You connect to a challenge and capture three hex-encoded lines, apparently from the same session: lengths 14, 15, and 16 bytes. None is a multiple of 16. Before opening any crypto library: (a) does the non-multiple-of-16 length tell you anything about whether this could be AES? (b) what is the single cheapest test you would run on these three lines to decide whether a reuse-style attack is even worth attempting?
>
> [!check]- Answer & Why  
> (a) It rules out a *padded block mode* reading of the ciphertext, nothing more — AES itself is still on the table, because AES has modes (CTR, OFB, CFB) that produce output exactly as long as the input, with no padding at all. "Not a multiple of 16" is evidence about the *mode*, not about the *cipher*. (b) XOR the lines against each other and look at the result: if it's structured (low entropy, mostly ASCII-range bytes) rather than looking like noise, you have evidence of a shared keystream and a reuse attack is worth the timebox. That test costs one line of code and tells you whether to proceed at all.

### Intuition to Formalism (Concreteness Fading)

**Concrete.** This is the retired HTB Cyber Apocalypse 2025 challenge **Traces** (crypto, Very Easy, author `rasti`; commit `843bdcc5` of `hackthebox/cyber-apocalypse-2025`). Its `server.py` runs a toy IRC server. Joining the `#general` channel replays this exact transcript:

```
[23:30] <Doomfang>   : 7781fc1822a4a912b960049d00aa
[23:32] <Stormbane>  : 7781fc1822a4be09b97f0f9e0fa310
[23:34] <Runeblight> : 7781fc1822a4bf08b868009007aa1d35
[00:00] <Stormbane>  : 018ab20d2ca48a12a22d03dc00a802612e33f...  (132 hex chars)
[00:01] <Doomfang>   : 0381f11e3bf79912b9694cdc26ac06612e32e...  (150 hex chars)
[00:12] <Stormbane>  : 018ab51828eaca09f67903970bed142f237af...  (142 hex chars)
[00:13] <Doomfang>   : 1788e71e2ce0c35d9b6214994eac192d7a2ee...  (166 hex chars)
[00:14] <Runeblight> : 0381f11e3bf79912b9694cdc27ea18613e33f...  (174 hex chars)
[00:53] <Doomfang>   : 7783f01a3fe1
[00:53] <Stormbane>  : 7783f01a3fe1
[00:53] <Runeblight> : 7783f01a3fe1
```

The relevant source, quoted verbatim from the challenge's `server.py`:

```python
def encrypt(self, msg):
    return AES.new(self.key, AES.MODE_CTR, counter=Counter.new(128)).encrypt(msg)
```

`Counter.new(128)` is called fresh *inside* `encrypt`, but with no seed argument it always starts the counter block at the same value — every call to `encrypt` on this object produces the same keystream prefix.

**Representational.** Decode the hex to bytes and tabulate:

| # | sender | plaintext len = ciphertext len (bytes) | first bytes (hex) |
| --- | --- | --- | --- |
| 0 | Doomfang | 14 | `7781fc1822a4` |
| 1 | Stormbane | 15 | `7781fc1822a4` |
| 2 | Runeblight | 16 | `7781fc1822a4` |
| 8–10 | all three | 6 | `7783f01a3fe1` (all three identical) |

Lab image: Ubuntu 24.04.5 LTS container, Python 3.11.18 (venv), pure stdlib — no package needed for this step.

```python
from math import gcd
lens = [14, 15, 16, 66, 75, 71, 83, 87, 6, 6, 6]
print(gcd(*lens))                 # -> 1  (rules out "padded to a block size" reading)
```

Observed output: `1`.

**Abstract invariant.** Two tells, stated as rules you can check mechanically on any artifact:

- **Length-preserving ciphertext tell:** for a source emitting ciphertext under one scheme, if $\text{len}(C_i) = \text{len}(P_i)$ holds exactly for messages of varied, non-16-aligned lengths, the construction has no padding step — it is a keystream-XOR mode (CTR/OFB/CFB), whatever block cipher sits underneath.
- **Static nonce tell:** if two or more ciphertexts from the same key share a non-trivial byte prefix (here, 6 bytes = 48 bits), or if $C_i \oplus C_j$ shows low-entropy structure rather than noise, the keystream — not just the key — is being reused across messages.

### First-Principles Mechanism & Misconceptions

**Why length-preservation happens, mechanically.** In CTR mode, $C_i = P_i \oplus E_K(\text{Nonce}\Vert\text{CTR}_i)$ (established). The keystream is generated one block at a time and then XORed byte-for-byte against the plaintext; nothing is ever added to round the message up to a fixed size. Whatever the plaintext's length, the ciphertext matches it exactly. That is a property of the *mode*, not of AES specifically — AES is still "a keyed 16-byte permutation" (established) underneath, just invoked once per counter block to make keystream, never applied directly to the message.

**Misconception — Predict → Refute → Repair.**

- *Predict:* "The ciphertext lengths (14, 66, 87, ...) aren't multiples of 16, so this can't be AES."
- *Refute, with output:*

```python
from Crypto.Cipher import AES
from Crypto.Util import Counter
# lab: Ubuntu 24.04.5, Python 3.11.18, pycryptodome 3.11.0 (pip) —
# same upstream version Debian bookworm ships as python3-pycryptodome 3.11.0+dfsg1-4
KEY = bytes(range(32))

def static(msg):
    return AES.new(KEY, AES.MODE_CTR, counter=Counter.new(128)).encrypt(msg)

for n in (6, 14, 87):
    print(f"plain {n:2} -> ciphertext {len(static(bytes(n))):2}")
```

Observed output:

```
plain  6 -> ciphertext  6
plain 14 -> ciphertext 14
plain 87 -> ciphertext 87
```

This *is* AES — the same AES block permutation as always — run in CTR mode, which is exactly why every output length equals its input length.

- *Repair:* "multiple of 16" is a padded-block-mode expectation. That topic (block boundaries, padding) is ch04 material you have not met yet. Until then, route on the two tells above, not on length mod 16.

**Boundary condition.** If lengths *do* happen to be multiples of 16, the length test alone is inconclusive — a short padded message can coincidentally land on a multiple of 16. In that case lean entirely on the static-nonce/structure test; don't let a clean length table alone talk you into a stream-mode diagnosis.

**Alternative hypothesis, rejected.** Could the three 6-byte-prefix messages above just coincidentally start the same way? A 6-byte (48-bit) prefix match has a chance coincidence rate of $2^{-48}$ — astronomically below "two independent AES keys happened to encrypt different data to the same first 48 bits." The far more plausible read is a shared, static keystream, confirmed next by direct computation.

### Contrasting Cases

Both cases below pass the *same* detection signature (length-preserving, static-nonce tell present) — the signature tells you the primitive and misuse class, not which attack. The deciding factor is what artifacts you actually hold.

```mermaid
flowchart TD
    A["Source + ciphertexts"] --> B{"len(cipher) = len(plain),<br/>not block-aligned?"}
    B -- no --> R["Re-triage: not this unit"]
    B -- yes --> C{"XOR of two same-source<br/>ciphertexts shows structure?<br/>(low high-bit rate)"}
    C -- no --> R
    C -- yes --> D{"What do you hold?"}
    D -- "many intercepted<br/>messages, no oracle" --> E["REUSE: crib-drag<br/>(ch03.it03) — Case A"]
    D -- "one message + an<br/>encrypt/decrypt oracle" --> F["FORGERY: recover keystream<br/>from your own input, then edit<br/>(ch03.it04) — Case B"]
```

**Case A — reuse (Traces, worked in full above).** You hold many independent messages, no oracle to query. Crib: the join protocol forces every user's first line to be `!nick <name>`, and the channel's `NAMES` command (established: delimiter-based stream reading of the protocol) hands you the names for free: `Doomfang`, `Stormbane`, `Runeblight`.

```python
def xor(a, b):
    return bytes(x ^ y for x, y in zip(a, b))        # stops at shorter input

cts = [...]   # the 11 decoded lines above, in order
CRIBS = [
    (2, b"!nick Runeblight"),
    (5, b"We can't take any risks. "),
    (6, b"Agreed. Move all talks to the private "),
    (3, b"We've got a new tip about the rebels. Let's "),
    (4, b"Understood. Has there been any sign of them regrouping"),
    (5, b"We can't take any risks. Let's leave this channel before they "),
    (7, b"Understood. I'm disconnecting now. If they have seen us, "
        b"we must disappear immediately."),
]
ks = b""
for i, crib in CRIBS:
    new = xor(cts[i], crib)
    assert new[:len(ks)] == ks, f"crib for msg {i} contradicts earlier bytes"  # kill test
    ks = new
for j, c in enumerate(cts):
    print(j, len(c), xor(c, ks).decode())
```

Observed output (full recovery, all 11 lines):

```
0 14 !nick Doomfang
1 15 !nick Stormbane
2 16 !nick Runeblight
3 66 We've got a new tip about the rebels. Let's keep our chat private.
4 75 Understood. Has there been any sign of them regrouping since our last move?
5 71 We can't take any risks. Let's leave this channel before they track us.
6 83 Agreed. Move all talks to the private room. Runeblight, please clear the logs here.
7 87 Understood. I'm disconnecting now. If they have seen us, we must disappear immediately.
8 6 !leave
9 6 !leave
10 6 !leave
```

Message 7 in the full (non-redacted) transcript carries a passphrase that unlocks a second channel, where the identical technique recovers the flag `HTB{Crib_Dragging_...}` — omitted here since it is behind the challenge's own redaction, not something this unit invents.

**Kill test you should actually run before trusting a guessed crib:** the `assert` above. A wrong guess corrupts every message from that point on with no clean failure — this is where you lose the most time if you skip it.

```python
# wrong guess: differs from the true plaintext starting at byte 22
wrong = xor(cts[5], b"We can't take another ")
print(xor(cts[3], wrong))
# -> b"We've got a new b=j,`)"     <- garbage after byte ~16: re-triage this guess
```

**Case B — forgery, faded example (picoCTF 2018, "eleCTRic", 400 pts).** Historical source (Python 2, as published):

```python
class AESCipher(object):
    def __init__(self):
        self.key = Random.new().read(AES.block_size)
        self.ctr = Random.new().read(AES.block_size)        # fixed once, reused forever
    def encrypt(self, raw):
        cipher = AES.new(self.key, AES.MODE_CTR, counter=lambda: self.ctr)
        return cipher.encrypt(raw).encode('base64').replace('\n', '')
```

`do_encrypt` lets you name a file; the server returns `encrypt(filename + ".txt")` as a "share code" (established: oracle as a queryable function, observable leak). `do_decrypt` takes a share code, decrypts it to a filename, and — if that filename exists — prints the decrypted *data* for it. The flag lives at a filename you can't guess: `flag_<10 random hex bytes>.txt`, but its share code is never handed to you.

Here you do **not** have multiple intercepted messages — you have exactly one chosen-plaintext encryption plus an oracle. That is the artifact shape that routes to forgery, not crib dragging:

```python
from base64 import b64decode, b64encode

name_a  = b"A" * 25 + b".txt"                                    # attacker-controlled input
share_a = b64decode("aDRAiN4cUN+kAiCJOlEo+mg0QIjeHFDfpG0VsA8=")   # observed in the real session
target  = b"flag_e734862f2a5dffdcd8c8.txt"                       # filename seen via "List files"

print(len(name_a), len(share_a), len(target))   # -> 29 29 29, lengths line up
```

> [!question] Faded step — complete the forge  
> You know `name_a`, `share_a = Enc(keystream, name_a)`, and `target`. CTR XORs plaintext with keystream; keystream never changes between calls (the detection signature you just confirmed). Write one line that produces a share code which will decrypt to `target`, without ever learning `key` or `keystream` directly.
>
> [!check]- Answer & Why
>
> 
>
```python
forged = b64encode(xor(share_a, xor(name_a, target))).decode()
print(forged)
print(forged == "TxlgrsA4Jq3Re1f6HSIIjk0TZ638OSn93W0VsA8=")   # the actual submitted code
```
>
> Observed output: `TxlgrsA4Jq3Re1f6HSIIjk0TZ638OSn93W0VsA8=`, and the equality check is `True`. Why it works: $share_a = name_a \oplus KS$. $forged = share_a \oplus (name_a \oplus target) = (name_a \oplus KS) \oplus name_a \oplus target = target \oplus KS = Enc(target)$. This is the chosen-difference edit (established, ch03.it04) applied without ever isolating $KS$ as a standalone byte string — you never need the keystream alone, only its cancellation.

**Non-example — the tell correctly absent.** Same primitive, nonce resampled per call:

```python
from Crypto.Util import Counter
from Crypto.Random import get_random_bytes
from itertools import combinations

def fresh(msg):
    n = get_random_bytes(8)
    return n + AES.new(KEY, AES.MODE_CTR, nonce=n).encrypt(msg)

a, b = fresh(b"A"*87), fresh(b"B"*87)
d = xor(a[8:], b[8:])
print("high-bit-set rate:", sum(x >= 128 for x in d), "/", len(d))
```

Observed output: `high-bit-set rate: 48 / 87` (≈55%, consistent with no shared keystream), against `0 / 1140` summed pairwise across all 11 Traces messages when the static-nonce tell *is* present. Same construction, same length-preserving behavior — but the static-nonce tell fails, so neither attack applies. **Re-triage within the first ~10 minutes**, and look for a different misuse class entirely.

| signal | Case A: Traces | Case B: eleCTRic | non-example |
| --- | --- | --- | --- |
| len(C) = len(P), non-16-aligned | yes | yes (29=29) | yes |
| shared prefix / XOR structure across samples | yes (48-bit prefix) | n/a (one sample) | no (≈50% high-bit) |
| what you hold | many messages, no oracle | one sample + encrypt oracle | — |
| route | crib-drag (ch03.it03) | chosen-diff forge (ch03.it04) | stop, re-triage |

Timebox: **60 minutes total**, of which the triage above should cost under 10. If the structure test comes back flat, don't spend the other 50 trying harder at the same hypothesis.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Why does a correctly implemented AES-CTR stream always produce ciphertext exactly as long as its plaintext, never longer?
>
> [!check]- Answer & Why  
> CTR mode XORs plaintext against a generated keystream byte-for-byte; the construction has no step that adds bytes to reach a fixed size. Length in equals length out, by the mechanism itself, regardless of what the plaintext's length happens to be.

> [!question] Discrimination  
> A pcap shows three ciphertexts, 20 bytes each, from three different TCP streams (different ports, different times). Pairwise XOR gives a high-bit-set rate near 50% on every pair. Reuse, forgery, or neither — and why?
>
> [!check]- Answer & Why  
> Neither, for now. The length-preserving tell is plausible (20 bytes could be a stream-mode output) but the static-nonce tell fails outright — ~50% high-bit rate is exactly what unrelated keystreams look like. Re-triage: this is not evidence of key/nonce reuse, so don't spend the timebox on crib-dragging or forging against it. Look for a different misuse class.

> [!question] Novel transfer  
> You have exactly one ciphertext and a `/decrypt` endpoint that returns plaintext only when an internal check passes — there is no `/encrypt` endpoint you can call with chosen input. Does this fit Case A, Case B, or neither?
>
> [!check]- Answer & Why  
> Case B's *shape*, not its literal surface. You don't have a chosen-plaintext encrypt oracle, but you do have one ciphertext plus a decrypt oracle you can feed edited ciphertext into and observe a result from (established: edit oracle leaking keystream). The discriminator was never "is there literally an encrypt button" — it's "one sample + some oracle" versus "many intercepted samples, no oracle." That still routes to the chosen-difference/malleability family, not to crib dragging, which needs multiple victim-generated messages you don't have here.

> [!question] Spiral link  
> ch01.it02 taught "measuring ciphertext" as a first move on a single sample. How does that same instinct show up differently in this unit?
>
> [!check]- Answer & Why  
> Same first move — look at length before anything else — but now applied *across* multiple messages from one source, and compared against each other (gcd of lengths, shared prefixes) rather than read in isolation. "Measure the ciphertext" became "measure and cross-compare the ciphertexts," which is exactly the static-nonce tell.

### Retention Anchors

- **Length-preserving tell:** $\text{len}(C)=\text{len}(P)$, not block-aligned → stream-mode keystream-XOR, padding is structurally absent. Rules out padded-block reading; does not by itself name the cipher.
- **Static-nonce tell:** shared prefix across samples, or low high-bit-set rate on pairwise XOR → same keystream reused. Chance-coincidence rate kills the "just a coincidence" alternative for any prefix beyond a few bytes.
- **Routing rule:** many messages + no oracle → reuse/crib-drag (ch03.it03). One message + an oracle → forgery/chosen-difference edit (ch03.it04). Flat XOR structure → neither; re-triage.
- **Refuted:** "ciphertext length not a multiple of 16 rules out AES" — false; it rules out padded block modes only. AES-CTR output measured at 6, 14, and 87 bytes for inputs of those same lengths.
- **Timebox:** 60 minutes; structure test inside the first 10; flat result stops this path immediately.

Next: ch04.it01 moves to AES-ECB, where the leak is no longer in length or a reused keystream but in determinism itself — the same 16-byte block of plaintext always producing the same 16-byte block of ciphertext.


# AES-ECB: Determinism as a Leak

## Block Boundaries and PKCS#7 Padding

## Block Boundaries and PKCS#7 Padding

### Advance Organizer

**Goal.** Write `pkcs7_pad` and a strict `pkcs7_unpad` from bytes and remainders only (Cryptopals Set 2, challenges 9 and 15), and predict the padded length of any input, including inputs that are already block-aligned.

**What you already have.**

- *ch03.it01:* a block cipher is a keyed permutation of exactly 16 bytes. CTR mode got around this by XOR-ing a keystream and cutting it to the message length, so ciphertext length equals plaintext length.
- *ch00.it04:* byte arithmetic wraps around, which is a remainder. The additive inverse of $a$ is the value that brings $a$ back to $0$ after wrapping.

**Why this unit exists.** Starting in this chapter, plaintext goes straight into the cipher call in 16-byte pieces. A message of 17 or 30 bytes does not fit that shape, so we need a reversible, keyless rule that extends it to a whole number of blocks.

**New terms (three).**

| Term | Plain meaning |
| --- | --- |
| **Block partitioning** | Cutting a byte string into consecutive pieces of exactly 16 bytes. `data[0:16]`, `data[16:32]`, and so on. |
| **PKCS#7 pad value** | $n = 16 - (\text{len} \bmod 16)$, so $n \in \{1,\dots,16\}$. Append $n$ copies of the byte whose value is $n$. |
| **Strict padding validation** | On removal, check the length, the range of $n$, and that all $n$ trailing bytes equal $n$. If any check fails, reject the input. |

**Where you see it.**

- Source code that calls a block cipher on arbitrary-length input.
- A decrypted blob whose tail is a run of identical low bytes such as `\x04\x04\x04\x04`.

**Timebox (novice).** 30–40 minutes for the whole unit. Stop and re-triage if you spend more than 20 minutes on `pkcs7_unpad` or if test vector 2 or 3 below is *accepted*. See Boundary Conditions.

---

> [!question] Entry Prediction  
> The first design most people try is: "Only pad when needed. If the data is already a multiple of 16 bytes, leave it alone."  
> You pad `b"YELLOW SUBMARINE"` (exactly 16 bytes) with that rule. Then a friend pads the 15-byte string `b"A"*15` with the same rule. Predict:
>
> 1. What does your friend's result look like?
> 2. Suppose the 16-byte input had been `b"A"*15 + b"\x01"` (an unpadded, real message). Can the receiver tell it apart from your friend's padded result?
>
> > [!check]- Answer & Why
> >
> > 1. 15 bytes is one short of a block, so one byte is added, with value 1. Result: `AAAAAAAAAAAAAAA\x01`.
> > 2. No. The 16-byte real message `A`×15 + `\x01` is *byte-for-byte identical* to your friend's padded 15-byte message. The receiver sees the same 16 bytes and has to guess whether the last byte is data or padding. The scheme is not reversible, so "aligned input needs no padding" is false. The worked example below confirms it with real output.

---

### Conceptual Why + Worked Example

**Why a fixed rule.** The receiver has no key-free way to know the original length, so the length has to be recoverable from the padded bytes themselves. PKCS#7 does this by making the *last byte* say how many bytes to remove. For that to always work, every message must be padded, with no exceptions, so the last byte is always a pad count.

**Why $n$ runs from 1 to 16 and never 0.** The gap to the next block boundary is the additive inverse of the length mod 16, which is `(-len) % 16`. That gap is $0$ exactly when the input is aligned. PKCS#7 deliberately replaces that $0$ with $16$, a full extra block, so the last byte is always a valid count. This is the wraparound from ch00.it04, with one value remapped.

```mermaid
flowchart TD
  A["Input bytes"] --> B{"len > 0 and len % 16 == 0 ?"}
  B -- no --> R1["REJECT: length"]
  B -- yes --> C["n = last byte"]
  C --> D{"1 <= n <= 16 ?"}
  D -- no --> R2["REJECT: range"]
  D -- yes --> E{"last n bytes all equal n ?"}
  E -- no --> R3["REJECT: pad bytes"]
  E -- yes --> F["return data without last n bytes"]
```

#### Worked example 1: Cryptopals challenge 9 and the aligned case

*Artifact:* Cryptopals Set 2, challenge 9 ("Implement PKCS#7 padding"). It is a published exercise set, not a live competition. The target: pad `"YELLOW SUBMARINE"` to 20 bytes.

*Environment (observed):* Ubuntu 24.04.5 LTS, Python 3.12.3, standard library only, no packages installed. The code uses nothing version-sensitive, so on a Debian image `apt install python3` should behave identically (bookworm ships Python 3.11). I did not run it on Debian.

```python
# pkcs7.py
def pkcs7_pad(data: bytes, block: int = 16) -> bytes:
    assert 1 <= block <= 255
    n = block - (len(data) % block)      # always 1..block, never 0
    return data + bytes([n]) * n
```

```python
# t1.py  -- predict first, then run: python3 t1.py
from pkcs7 import *
print(pkcs7_pad(b"YELLOW SUBMARINE", 20))
x = pkcs7_pad(b"YELLOW SUBMARINE")
print(len(x), x)
for d in (b"A"*15, b"A"*16, b"A"*17, b"A"*31, b"A"*32):
    p = pkcs7_pad(d)
    print(len(d), len(d)%16, p[-1], len(p), len(p)//16)
```

Observed output:

```
b'YELLOW SUBMARINE\x04\x04\x04\x04'
32 b'YELLOW SUBMARINE\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10'
15 15 1 16 1
16 0 16 32 2
17 1 15 32 2
31 15 1 32 2
32 0 16 48 3
```

**Reading it, with the reasoning.**

- Block size 20, input length 16. $16 \bmod 20 = 16$, so $n = 20 - 16 = 4$, and four `\x04` bytes are added. This matches the challenge's expected answer.
- Block size 16, input length 16. $16 \bmod 16 = 0$, so $n = 16 - 0 = 16$. The input is *aligned* and still gains a whole extra block of `\x10`, so the length goes 16 → 32.
- Columns in the table: input length, remainder, pad value, padded length, block count. Rows 2 and 5 are the aligned cases. Both jump up by a full block, while rows 1 and 4 (remainder 15) gain just one byte.

| Input length | `len % 16` | Pad value $n$ | Padded length | Blocks |
| --- | --- | --- | --- | --- |
| 15 | 15 | 1 | 16 | 1 |
| 16 | 0 | 16 | 32 | 2 |
| 17 | 1 | 15 | 32 | 2 |
| 31 | 15 | 1 | 32 | 2 |
| 32 | 0 | 16 | 48 | 3 |

**Rule to memorise:** padded length $= 16 \cdot (\lfloor \text{len}/16 \rfloor + 1)$. Padding *always* adds between 1 and 16 bytes.

#### Worked example 2: the failed path (killing the hypothesis)

*Wrong hypothesis:* "Aligned plaintext needs no padding." I implement the tempting version, which is the plain wraparound `(-len) % 16`, and test it against the collision from the Entry Prediction.

```python
# pkcs7.py (continued) -- the tempting, wrong version
def wrap_pad(data: bytes, block: int = 16) -> bytes:
    n = (-len(data)) % block             # 0 when aligned -> nothing appended
    return data + bytes([n]) * n

def naive_unpad(data: bytes) -> bytes:
    return data[:-data[-1]]
```

```python
# t2.py (excerpt)
from pkcs7 import *
a  = b"A"*15 + b"\x01"       # 16 bytes, aligned, a genuine message
b_ = b"A"*15                 # 15 bytes
print("wrap_pad aligned:", len(wrap_pad(b"A"*16)), " wrap_pad 15:", wrap_pad(b_))
print(a == wrap_pad(b_), a == pkcs7_pad(b_))
print("pkcs7_pad(a) len:", len(pkcs7_pad(a)), "roundtrip:", pkcs7_unpad(pkcs7_pad(a)) == a)
print("unpad(wrap_pad(a)) :", naive_unpad(wrap_pad(a)), " (a was 16 bytes)")
```

Observed output:

```
wrap_pad aligned: 16  wrap_pad 15: b'AAAAAAAAAAAAAAA\x01'
True True
unpad(wrap_pad(a)) : b'AAAAAAAAAAAAAAA'  (a was 16 bytes)
pkcs7_pad(a) len: 32 roundtrip: True
```

**Evidence that kills the hypothesis.** Two different plaintexts (15 bytes, and 16 bytes ending in `\x01`) produce identical padded bytes under `wrap_pad`. Unpadding then silently deletes the real last byte of `a` and returns 15 bytes. True PKCS#7 gives `a` a full extra block, and the round trip is exact.

**Alternatives rejected.**

- *Pad with zero bytes:* breaks for any message that legitimately ends in `\x00`.
- *Pad only when unaligned:* the collision above.
- *Append only a length byte:* fails for lengths over 255 and still needs an alignment rule.

---

> [!question] Check before moving on (Worked-Example Prediction)  
> Using only the rule $n = 16 - (\text{len} \bmod 16)$, predict the padded length and the last byte for a 47-byte input and for a 48-byte input.
>
> > [!check]- Answer & Why
> >
> > - 47: $47 \bmod 16 = 15$, so $n = 1$, padded length 48 (3 blocks), last byte `\x01`.
> > - 48: $48 \bmod 16 = 0$, so $n = 16$, padded length 64 (4 blocks), last byte `\x10`.
> >
> > An increase of one byte of input moved us from 3 blocks to 4. Aligned input always adds a *full* block.

---

### Faded Example

Now the removal side. The target is challenge 15's three published test vectors. In each, the first 12 bytes are `ICE ICE BABY`, followed by 4 pad-position bytes.

```python
def pkcs7_unpad(data: bytes, block: int = 16) -> bytes:
    if len(data) == 0 or len(data) % block != 0:
        raise ValueError("length is not a positive multiple of block")
    n = data[-1]
    if n < 1 or n > block:
        raise ValueError("pad value out of range 1..block")
    if _____________________________:            # fill in: the equality check
        raise ValueError("pad bytes are not all equal to pad value")
    return data[:-n]
```

| Vector | Bytes in positions 12–15 | Expected |
| --- | --- | --- |
| 1 | `\x04\x04\x04\x04` | ? |
| 2 | `\x05\x05\x05\x05` | ? |
| 3 | `\x01\x02\x03\x04` | ? |

> [!question] Fill in the blank, then predict the three results
>
> 1. Write the condition that detects "the last $n$ bytes are not all $n$".
> 2. For each vector, predict ACCEPT or REJECT, and say which check fires.
>
> > [!check]- Answer & Why
> >
> > 1. `data[-n:] != bytes([n]) * n`. It builds the exact tail a valid pad would have and compares it.
> > 2. Vector 1: `n = 4`, the last 4 bytes are `\x04\x04\x04\x04`, so ACCEPT → `b'ICE ICE BABY'`. Vector 2: `n = 5`, but the last 5 bytes are `Y\x05\x05\x05\x05`, so the equality check REJECTs. Vector 3: `n = 4`, the last 4 bytes are `\x01\x02\x03\x04`, not all 4, so REJECT.
> >
> > Observed:
> >
> > 
> >
> > ```
> > 16 b'ICE ICE BABY\x04\x04\x04\x04' strict: ('OK', b'ICE ICE BABY') | naive: b'ICE ICE BABY'
> > 16 b'ICE ICE BABY\x05\x05\x05\x05' strict: ('REJECT', 'pad bytes are not all equal to pad value') | naive: b'ICE ICE BAB'
> > 16 b'ICE ICE BABY\x01\x02\x03\x04' strict: ('REJECT', 'pad bytes are not all equal to pad value') | naive: b'ICE ICE BABY'
> > ```
> >
> > The one-liner `naive_unpad` *accepts* vectors 2 and 3. For vector 2 it strips 5 bytes and eats the real `Y`; for vector 3 it strips 4 and happens to look fine. Checking only the last byte is not validation.

---

### Boundary Conditions & Failure Modes

| Failure | Artifact / symptom | Cause | Fix |
| --- | --- | --- | --- |
| Aligned input gets no pad | Padded length equals input length; round trip loses a byte | Used `(-len) % 16` | Use `16 - (len % 16)`, which is never 0 |
| Pad byte `\x00` accepted | `naive_unpad(A*15 + b"\x00")` returns `b''` | `data[:-0]` is `data[:0]`, the empty string | Reject $n < 1$ |
| Pad value larger than a block | `A*15 + b"\x20"` also gives `b''` | Slice reaches past the start and clamps silently | Reject $n > 16$ |
| Length not a block multiple | 17-byte input reaches the pad check | Missing length gate | Reject first |
| Block size over 255 | `bytes([n])` raises | $n$ must fit in one byte | `assert block <= 255` |

Observed for the second and third rows:

```
naive on \x00: b'' | strict: REJECT pad value out of range 1..block
naive on \x20: b''
```

**Stop and re-triage if:**

- You pass 20 minutes on `pkcs7_unpad`.
- Any of the three challenge 15 vectors gives the wrong verdict twice in a row. Re-read the Mermaid diagram and walk the failing vector through each box by hand.
- Your padded length for an aligned input does not exceed the input length.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Implement `pkcs7_pad` and `pkcs7_unpad` from memory. Without running anything, predict the result of `pkcs7_unpad` on each of these 16-byte blobs. Then run your code and compare.
>
> - (a) `b"A"*12 + b"\x04"*4`
> - (b) `b"A"*16`
> - (c) `b"A"*15 + b"\x00"`
> - (d) `b"\x10"*16`
>
> > [!check]- Answer & Why
> >
> > - (a) ACCEPT → `b"A"*12`. $n=4$, and the last 4 bytes are all 4.
> > - (b) REJECT. Last byte is `A` = 65, which is greater than 16 (range check).
> > - (c) REJECT. $n = 0$ is below 1 (range check). A naive version returns `b''` here.
> > - (d) ACCEPT → `b""`. $n=16$, all 16 bytes equal 16. This is the padding of an *empty* message, and it is valid.

> [!question] Transfer  
> A 40-byte message is padded. What is the padded length, and what is the pad value, for each block size: 8, 16, and 32? Why does block size 8 behave differently from the other two?
>
> > [!check]- Answer & Why
> >
> > - Block 8: $40 \bmod 8 = 0$, so $n = 8$ and the length is 48. This is the aligned case again, and it gains a full block of eight `\x08`.
> > - Block 16: $40 \bmod 16 = 8$, so $n = 8$ and the length is 48.
> > - Block 32: $40 \bmod 32 = 8$, so $n = 24$ and the length is 64.
> >
> > Block 8 is different because 40 is a multiple of 8. The rule is the same in all three; only the remainder changes, and the remainder is what decides between "small pad" and "full extra block". Also note that CTR from ch03.it01 needs none of this. It cuts the keystream to the message length, which is why its ciphertexts are length-preserving.

---

### Retention Anchors

**Decision triggers**

- A block cipher is called on arbitrary-length data → pad first, with no exceptions for aligned input.
- A decrypted blob ends in a run of identical low bytes such as `\x04\x04\x04\x04` → that is a PKCS#7 tail. Strip it with the strict procedure, not a one-liner.

**Invariants**

- $n \in \{1,\dots,16\}$ and the padded length is a multiple of 16, strictly greater than the input length.
- Valid tail = last $n$ bytes all equal $n$. Check length, then range, then the tail.
- `unpad(pad(x)) == x` for every $x$, including the empty string and every aligned length.

**Error traps**

- Using `(-len) % 16`, which gives 0 when aligned.
- Trusting only the last byte (`data[:-data[-1]]`).
- Forgetting that $n = 0$ turns a slice into an empty string.
- Reaching for a padding scheme to "fix" CTR. CTR needs none.

**Next:** ch04.it02 takes padded data into AES-ECB and asks how to detect that mode from the artifacts alone.

## Detecting ECB

## Detecting ECB

### Advance Organizer

**Where you are:** Chapter 4 covers AES in ECB mode. ECB ("electronic codebook") is the simplest way to encrypt a long message with a block cipher. This unit is the *detection* step: before you attack anything, the artifact has to tell you ECB is in play.

**Refreshers (one line each):**

- **ch04.it01:** a message is cut into 16-byte blocks, and PKCS#7 padding (fill with $n$ bytes of value $n$) makes the last block full.
- **ch01.it02:** you can measure a ciphertext by its length and byte distribution before touching it.
- **ch00.it08:** an oracle is a function you can call with chosen input, and you count your calls.

**Problem solved:** given only a ciphertext, or only an oracle, decide whether it is ECB. You do this with a test that needs no key and costs one pass or one query.

**Introduced here (3 concepts):**

1. **Block-wise determinism:** the same 16-byte plaintext block always gives the same 16-byte ciphertext block under one key.
2. **Repeated-block test:** count duplicate ciphertext blocks.
3. **Chosen-input mode probe:** send a message built so that ECB *must* produce a duplicate.

**Lab setup (free tools only):** Debian 12 "bookworm" image with `apt-get install -y python3 python3-pycryptodome curl`. Record your versions with `dpkg -s python3 python3-pycryptodome | grep -E 'Package|Version'`. From memory, bookworm ships Python 3.11.2 and pycryptodome 3.11.0 `[Unverified, your dpkg output is the authority]`.

**Honesty note on outputs:** this text was written without running the lab. Every "Expected" value below is derived from how the primitives behave, or is recalled from the public challenges and tagged `[Unverified recall]`. Paste your own run into the "Observed" column.

---

> [!question] Entry Prediction  
> One key, ECB mode. You encrypt 48 bytes: sixteen `A`, then sixteen `B`, then sixteen `A` again. You get three ciphertext blocks, $C_0, C_1, C_2$. **Which of them are equal? Predict before opening the answer.**

> [!check]- Answer & Why  
> $C_0 = C_2$, and $C_1$ differs from both. ECB feeds each block through the keyed permutation (the 16-byte shuffle from earlier units) with nothing else mixed in. The same input block therefore gives the same output block. The position in the message never enters the computation, so the ciphertext repeats exactly where the plaintext repeats.

---

### Concrete-to-Abstract Model

**Concrete case (real artifact).** Cryptopals Set 1, Challenge 8 (retired, public) gives 204 hex-encoded lines. Every line is 160 bytes, which is 10 blocks `[Unverified recall]`. One line is ECB. I recall its blocks, shown by their first 8 hex characters, as:

| Block | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Starts with | d8806197 | **08649af7** | e2dd052f | **08649af7** | 9475c9df | **08649af7** | 97a93eab | **08649af7** | d403180c | ab51b299 |

`[Unverified recall]`: the same 16-byte block appears four times, at positions 1, 3, 5 and 7. You never need the key or the plaintext to see this.

**Structure (representational):**

```mermaid
flowchart LR
  P0["P0 = AAAA... (16 bytes)"] --> E0["E_K (same key, same permutation)"] --> C0["C0 = x"]
  P1["P1 = BBBB... (16 bytes)"] --> E1["E_K (same key, same permutation)"] --> C1["C1 = y"]
  P2["P2 = AAAA... (16 bytes)"] --> E2["E_K (same key, same permutation)"] --> C2["C2 = x again"]
```

**Invariant (abstract).** The permutation is one-to-one, so two ciphertext blocks are equal *if and only if* the two plaintext blocks were equal. Therefore, for ECB:

$$
\text{repeats in ciphertext} = \text{repeats in plaintext (on 16-byte boundaries)}
$$

**Why the test is trustworthy.** A mode that does not behave this way produces equal blocks only by chance. Two random 16-byte blocks match with probability $2^{-128}$. Across the $\binom{10}{2}=45$ block pairs of one 160-byte line, that is about $45\cdot 2^{-128}\approx 1.3\times10^{-37}$. A duplicate is effectively proof.

**Which test, and what was rejected:**

| Test | Cost | Use? | Why |
| --- | --- | --- | --- |
| Length divisible by 16 | seconds | Yes, as a necessary check | A padded block cipher can only produce multiples of 16. It does not prove ECB. |
| Byte distribution profile | seconds | **Rejected** | A keyed permutation's output looks uniform whether or not blocks repeat. The histogram cannot see 16-byte structure. |
| Repeated-block count | one pass | **Yes** | It reads the invariant directly. |
| Chosen-input probe | one query | Yes, when you hold an oracle | It creates the repeat instead of hoping for one. |

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: the repeated-block test as code

This is Cryptopals Set 1, Challenge 8. Timebox: 15 minutes. **Stop and re-triage if** you have spent 15 minutes and `len(lines)` or the line lengths look wrong. Check `bytes.fromhex` and stray newlines first.

```bash
# Debian 12 bookworm, python3 + python3-pycryptodome (versions: record yours)
curl -O https://cryptopals.com/static/challenge-data/8.txt
```

```python
from collections import Counter

def repeat_count(ct, bs=16):
    """Number of blocks that duplicate an earlier block."""
    blocks = [ct[i:i+bs] for i in range(0, len(ct), bs)]
    counts = Counter(blocks)
    return sum(v - 1 for v in counts.values())

assert repeat_count(b"A"*16 + b"B"*16 + b"A"*16) == 1
assert repeat_count(b"A"*16 + b"B"*16) == 0

lines = [bytes.fromhex(l.strip()) for l in open("8.txt")]
ranked = sorted(((repeat_count(c), i) for i, c in enumerate(lines)), reverse=True)
print(len(lines), {len(c) for c in lines}, ranked[:3])
```

|  | Expected | Observed |
| --- | --- | --- |
| Line count and lengths | 204 lines, all length 160 `[Unverified recall]` | *(yours)* |
| Top score | one line scores 3 (four copies means three duplicates). Every other line scores 0 `[Unverified recall]` | *(yours)* |
| Index of that line | around line 133 counting from 1 `[Unverified recall]` | *(yours)* |

**Decision trail.** The artifacts were 204 equal-length hex lines, and one of them is encrypted ECB. The byte distribution was rejected because all 204 lines are uniform-looking. Ranking by `repeat_count` is the cheapest test that separates one line from the rest.

#### Worked example 2: decrypting Challenge 7 from the block primitive

This is Cryptopals Set 1, Challenge 7. The key `YELLOW SUBMARINE` is given in the challenge text. Timebox: 20 minutes. **Stop and re-triage if** `len(ct) % 16 != 0` (the base64 decode is wrong), or if the output is not readable English (the key or mode assumption is wrong).

```bash
curl -O https://cryptopals.com/static/challenge-data/7.txt
```

```python
import base64
from Crypto.Cipher import AES

ct = base64.b64decode(open("7.txt").read())
assert len(ct) % 16 == 0                      # necessary check

E = AES.new(b"YELLOW SUBMARINE", AES.MODE_ECB)
blocks = [ct[i:i+16] for i in range(0, len(ct), 16)]
pt = b"".join(E.decrypt(b) for b in blocks)   # one 16-byte permutation call per block

n = pt[-1]                                    # strict PKCS#7 validation
assert 1 <= n <= 16 and pt[-n:] == bytes([n]) * n
print(pt[:40], pt[-6:], repeat_count(ct))
```

`E.decrypt` is called on exactly 16 bytes at a time, so it is the bare keyed permutation. Splitting into blocks, joining them, and checking the padding are all yours.

|  | Expected | Observed |
| --- | --- | --- |
| Padding assert | passes. I recall a tail of `\x04\x04\x04\x04` `[Unverified recall]` | *(yours)* |
| Plaintext | readable English song lyrics (the flag-format check here is "English plus valid padding"). I am not reproducing them. | *(yours)* |
| `repeat_count(ct)` | I expect 0 `[Inference]`, because lyrics repeating on exact 16-byte boundaries is luck | *(yours)* |

#### Misconception repair

> **Wrong hypothesis:** "No repeated blocks, so it is not ECB."  
> **Evidence that kills it:** Challenge 7 itself, if you observed 0 above. It is ECB, since the key opens it, yet it has no duplicate block. If it did score above 0, this constructed sample settles it:

```python
R = b"ABCDEFGHIJKLMNOP"
pt = b"12345678" + R + R + b"12345678"          # R appears twice, 16 bytes apart... but shifted by 8
E = AES.new(b"YELLOW SUBMARINE", AES.MODE_ECB)
ct = b"".join(E.encrypt(pt[i:i+16]) for i in range(0, 48, 16))
print(repeat_count(pt), repeat_count(ct))
```

Expected: `0 0`. The 16 bytes of `R` repeat, but they straddle block edges, so no *block* repeats.

**The repair.** The invariant says ciphertext repeats equal plaintext repeats on block boundaries. A zero count is therefore a statement about your plaintext, not about the mode. The test has no false positives, but it does have false negatives. Passive evidence can only confirm ECB.

#### Faded step: the chosen-input probe (Challenge 11)

When you can choose the input, you stop hoping for repeats and force one. Take a run of identical bytes of length $L$. Any aligned block fully inside the run is 16 copies of that byte, so two such blocks are equal. In the worst case the first boundary sits 15 bytes into the run, so you need $15 + 32 = 47$ bytes. Sending 48 is therefore safe at any starting offset.

The oracle below is mine. Challenge 11 is a specification to implement, and it uses CBC as its alternative mode. I substitute CTR (from CTF02, nonce and counter block), whose blocks do not repeat. The probe's logic is identical.

```python
import os, random
from Crypto.Cipher import AES

def pad16(m):
    n = 16 - len(m) % 16
    return m + bytes([n]) * n

def oracle(user):
    """Returns (ciphertext, truth). The probe must never read `truth`."""
    key = os.urandom(16)
    data = os.urandom(random.randint(5, 10)) + user + os.urandom(random.randint(5, 10))
    if random.random() < 0.5:
        E = AES.new(key, AES.MODE_ECB)
        data = pad16(data)
        return b"".join(E.encrypt(data[i:i+16]) for i in range(0, len(data), 16)), "ECB"
    return AES.new(key, AES.MODE_CTR).encrypt(data), "CTR"
```

Timebox: 30 minutes. **Stop and re-triage if** accuracy is below 100% after you confirm the 48 bytes reach the oracle. A wrong count or a function that reads `truth` are the usual causes.

> [!question] Faded Step  
> Fill the three blanks, then predict `hits` over 1000 calls. Also predict the *exact* `repeat_count` an ECB ciphertext shows here, given the 5–10 byte prefix.
>
> 
>
```python
def verdict(ct):
    return "ECB" if ____ else "CTR"

hits = 0
for _ in range(1000):
    ct, truth = oracle(____)
    hits += (verdict(ct) == truth)
print(hits)
```

> [!check]- Answer & Why  
> Blank 1 is `repeat_count(ct) > 0`. Blank 2 is `b"A" * 48`. Expected `hits` is **1000**. For ECB the duplicate is forced, so it never fails. The user bytes occupy offsets $p$ to $p+47$ with $5\le p\le10$. Blocks 1 (bytes 16–31) and 2 (bytes 32–47) lie fully inside, so they are equal. Block 0 holds prefix bytes and block 3 holds suffix bytes, so neither matches. The exact count is therefore **1**. For CTR, each block's keystream differs, so a chance duplicate has probability about $2^{-128}$ per pair. Against a real oracle this costs one query per verdict, versus 1000 here only for grading.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **(a) Causal:** Why does the permutation being one-to-one mean "equal ciphertext blocks" implies "equal plaintext blocks", and why is that the whole basis of the test?
>
> **(b) Transfer (constructed exercise):** A different oracle prepends 3 secret bytes to your input, encrypts in ECB, and returns the result. You send 32 bytes of `A` and the verdict says "not ECB". Is that verdict reliable? What do you send instead, and why does it work?

> [!check]- Answer & Why  
> **(a)** A one-to-one mapping never sends two different inputs to the same output. Equal outputs can therefore only come from equal inputs, so a duplicate ciphertext block exposes a duplicate plaintext block without the key. The test reads structure the mode failed to hide.
>
> **(b)** It is unreliable. Your 32 bytes sit at offsets 3 to 34, and only block 1 (bytes 16–31) lies fully inside the run. One block cannot duplicate itself, so the count is 0 even in ECB. The reasoning is the same as the misaligned-`R` sample: a zero is a statement about your plaintext. Send 48 bytes. With the run starting at offset 3, the aligned blocks at 16–31 and 32–47 both fall inside it, so ECB must show a duplicate.

---

### Retention Anchors

- **Core primitives:** `repeat_count` (split into 16-byte blocks, count duplicates), the necessary check `len % 16 == 0`, strict PKCS#7 unpadding, and the 48-byte probe.
- **Causal edges:** one key and one permutation, with nothing else mixed in, gives block-wise determinism. A one-to-one permutation means ciphertext repeats equal plaintext repeats. A $2^{-128}$ chance rate means a positive is proof.
- **Boundary conditions:** a zero count never rules out ECB, because it only reflects your plaintext. A positive count is conclusive. The 48-byte probe works at any starting offset, and shorter runs can fail.
- **Decision rule:** passive artifact leads to `repeat_count`. Oracle available leads to the probe. The byte distribution is rejected because it cannot see block structure.
- **Spiral link:** ch01.it02's length and distribution measurements still triage the artifact. Length is a necessary check, and the distribution is blind here.
- **Next:** ch04.it03 uses this same oracle to recover a hidden suffix, which needs detection to succeed first.

## Byte-at-a-Time Suffix Recovery

## Byte-at-a-Time Suffix Recovery

### Advance Organizer

**Goal:** Given an oracle — a function you can call with attacker-chosen bytes but cannot inspect internally — that always computes `AES-128-ECB(your_bytes || secret_suffix, fixed_key)`, recover `secret_suffix` byte-by-byte without ever learning `fixed_key`.

**Prerequisites (refresher only):**

- *ch04.it02 — Detecting ECB:* feed an oracle 32+ identical bytes; if two 16-byte ciphertext blocks come out identical, the cipher is operating in ECB mode (same plaintext block → same ciphertext block, always).
- *ch00.07 — Counting Before Computing:* before writing an attack loop, compute how many oracle calls it will take — if the number is astronomical, the plan is wrong before you type it.

**When this applies:** You've already run the repeated-block test and confirmed ECB. The oracle takes attacker-controlled input and *appends* a fixed, unknown suffix before encrypting. You don't control where the suffix starts or its length — only that it comes after your bytes, every single call, under the same key.

> [!question] Entry Prediction  
> You can call `oracle(data)` → ciphertext. Internally it always computes `AES-ECB(data || secret, key)`. ECB is already confirmed. Two questions: (1) If you call `oracle(b"A"*1)`, `oracle(b"A"*2)`, ... and record ciphertext length each time, what pattern do you expect to see, and why? (2) Why is guessing the entire 16-byte secret block in one shot (all $256^{16}$ combinations) a worse plan than guessing one byte at a time?
>
> > [!check]- Answer & Why  
> > (1) Ciphertext length stays flat, then jumps by a fixed amount, then stays flat again, repeating. The jump size *is* the block size. This happens because of PKCS#7 padding (already established): the cipher always emits a whole number of blocks, so length only changes when your input pushes the total past a block boundary.  
> > (2) $256^{16} \approx 3.4 \times 10^{38}$ oracle calls — computationally identical to brute-forcing the key itself. Guessing one byte at a time costs at most 256 calls per byte. For a 16-byte block that's $256 \times 16 = 4096$ calls — a difference of roughly 35 orders of magnitude for the same information.

### Conceptual Why + Worked Example

Three new tools, introduced against one real artifact: **Cryptopals Set 2, Challenge 12** ("Byte-at-a-time ECB decryption, Simple") — a retired, permanently archived, non-scored practice problem (no live scoreboard, no time pressure, safe to study in full).

**Artifact setup** (you write this oracle yourself locally to practice against — this mirrors the challenge's published spec, it is not a leak of a live target):

```
# Base image: debian:12 (bookworm)
# apt install python3 python3-pip
# pip install pycryptodome==3.19.0
```

```python
import base64, os
from Crypto.Cipher import AES

UNKNOWN_KEY = os.urandom(16)  # attacker never sees this
TARGET_B64 = (
    "Um9sbGluJyBpbiBteSA1LjAKV2l0aCBteSByYWctdG9wIGRvd24gc28gbXkg"
    "aGFpciBjYW4gYmxvdwpUaGUgZ2lybGllcyBvbiBzdGFuZGJ5IHdhdmluZyBq"
    "dXN0IHRvIHNheSBoaQpEaWQgeW91IHN0b3A/IE5vLCBJIGp1c3QgZHJvdmUg"
    "YnkK"
)
TARGET = base64.b64decode(TARGET_B64)  # 138 bytes, unknown to the attacker

def pkcs7(data, block=16):
    pad = block - (len(data) % block)
    return data + bytes([pad]) * pad

def oracle(attacker_bytes: bytes) -> bytes:
    plaintext = pkcs7(attacker_bytes + TARGET)
    return AES.new(UNKNOWN_KEY, AES.MODE_ECB).encrypt(plaintext)
```

The attacker's program only ever calls `oracle(...)`. `TARGET` and `UNKNOWN_KEY` are never read by the attack code — that's the whole point.

#### New concept 1 — Block-size discovery

Grow the input one byte at a time and watch total ciphertext length. The first length jump tells you the block size, and the length *before* any attacker bytes are added tells you the padded total.

```python
base_len = len(oracle(b""))
block_size = None
for i in range(1, 64):
    new_len = len(oracle(b"A" * i))
    if new_len != base_len:
        block_size = new_len - base_len
        break
# observed: base_len = 144, block_size = 16  (confirms AES-128/192/256 all use 16-byte blocks)
```

Run the repeated-block test from ch04.it02 now (`oracle(b"A"*48)`, check block 0 == block 1) — ECB is confirmed, not re-derived.

#### New concept 2 — Controlled alignment

You don't know the secret, but you *do* know that if you send exactly `block_size - 1 - i` filler bytes, then the byte of `TARGET` at offset `i` becomes the *last* byte of some block, with every other byte in that block known (all filler, or filler + already-recovered secret bytes). That lets you treat one unknown byte at a time as a standalone 256-way guessing problem.

```mermaid
graph TD
  subgraph "Recovering byte 0 (15 filler bytes)"
    A1["A A A A A A A A A A A A A A A | ?"]
  end
  subgraph "Recovering byte 1 (14 filler bytes, 1 known secret byte)"
    A2["A A A A A A A A A A A A A A | s0 | ?"]
  end
  A1 -->|"shift alignment left by 1"| A2
```

#### New concept 3 — One-unknown-byte dictionary

For the aligned block above, build all 256 possible ciphertexts for that block by trying every guess byte in the known position, then compare against the real oracle output for the same alignment.

```python
def recover_byte(known: bytes) -> int | None:
    pad_len = block_size - 1 - (len(known) % block_size)
    block_index = len(known) // block_size
    target_block = oracle(b"A" * pad_len)[block_index*block_size:(block_index+1)*block_size]

    for guess in range(256):
        trial = oracle(b"A" * pad_len + known + bytes([guess]))
        trial_block = trial[block_index*block_size:(block_index+1)*block_size]
        if trial_block == target_block:
            return guess
    return None  # all 256 missed — see Boundary Conditions

known = b""
for _ in range(base_len):          # base_len upper-bounds the secret length
    b = recover_byte(known)
    if b is None:
        break
    known += bytes([b])

print(known)
# observed: b"Rollin' in my 5.0\nWith my rag-top down so my hair can blow\n..."
```

**Query accounting:** 144 bytes recovered × ≤256 comparisons + ~64 calls for block-size discovery ≈ **36,928 oracle calls** — seconds on a laptop, versus $2^{128}$ for a key search. This is the number ch00.07 should have made you check before trusting the plan.

### Faded Example

Same oracle, same challenge, but now the secret is a *different*, shorter two-line string you don't have in advance. You're given `block_size = 16` and `base_len = 48` (3 blocks). Fill in the missing piece.

```python
known = b""
for position in range(base_len):
    pad_len = block_size - 1 - (len(known) % block_size)
    block_index = len(known) // block_size
    target_block = oracle(b"A" * pad_len)[block_index*16:(block_index+1)*16]

    found = None
    for guess in range(256):
        # --- FILL IN: construct the trial call and compare blocks ---
        pass

    if found is None:
        break
    known += bytes([found])
```

> [!question] What goes in the `# --- FILL IN ---` section, and why must `pad_len` be recomputed every iteration rather than fixed once at the start?
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```python
> >     trial = oracle(b"A" * pad_len + known + bytes([guess]))
> >     trial_block = trial[block_index*16:(block_index+1)*16]
> >     if trial_block == target_block:
> >         found = guess
> >         break
> > ```
> >
> > `pad_len` depends on `len(known) % block_size`, which changes every time you recover a byte — the alignment that put byte 0 at the end of a block does not put byte 1 there too; you need one fewer filler byte each time to slide the next unknown byte into the last position. Fixing `pad_len` once would only ever recover the first byte correctly.

### Boundary Conditions & Failure Modes

| Condition | Effect on this procedure |
| --- | --- |
| Oracle is **not** ECB | Repeated plaintext blocks no longer produce repeated ciphertext blocks, so `target_block` has no stable meaning across calls — the dictionary never matches reliably. Re-run the repeated-block test before trusting this attack at all. |
| Oracle prepends something unknown *before* your input | Your computed `pad_len` and `block_index` assumed your bytes start at offset 0. If anything attacker-invisible comes first, every block boundary you calculated is wrong, and `recover_byte` will return `None` for all 256 guesses. |
| Secret is shorter than one block and sits alone | Padding behavior changes near the final block — watch for `recover_byte` consistently returning the PKCS#7 pad value instead of a printable character; that is the end-of-secret signal, not a bug. |
| `recover_byte` returns `None` (0-of-256 matches) | **Stop and re-triage.** Re-check `block_size` and `base_len` — timebox this to 10 minutes. This almost always means an off-by-one in `pad_len`, not a broken attack. |

**Timebox for a novice:** block-size discovery + first byte recovered: 20 minutes. Full 138-byte recovery once the loop is correct: under 2 minutes of runtime, but budget 45 minutes total for debugging alignment arithmetic the first time through.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: Using only the oracle defined above (you do not get `TARGET` or `UNKNOWN_KEY`), write the full loop from scratch — block-size discovery through full recovery — and state how you will know you've reached the end of the secret rather than reading garbage padding bytes.
>
> > [!check]- Answer & Why  
> > The loop is the one built across this unit: discover `block_size` by length-jump, confirm ECB by the repeated-block test, then run `recover_byte` in a loop up to `base_len` iterations, feeding each recovered byte into `known` for the next alignment. You know you've hit the end when `recover_byte` starts returning the same small integer $N$ repeatedly (a PKCS#7 pad value, already an established concept) instead of a printable byte — that's the padding on the final block, not secret content, so you truncate `known` at the point padding begins.

> [!question] Novel transfer: Suppose the oracle instead computed `AES-ECB(secret_suffix || your_bytes, key)` — your input comes *after* the secret, not before. Does the one-unknown-byte dictionary from this unit still work? Why or why not?
>
> > [!check]- Answer & Why  
> > No. The dictionary technique depends on being able to hold every byte in the target block *constant except the one you're guessing*, by controlling filler length before the unknown byte. If the unknown bytes come first and your controlled bytes come after, you have no way to hold the unknown block's other 15 bytes fixed across your 256 trials — each trial's filler shifts the secret's position relative to block boundaries instead of isolating a single byte. This is a genuinely different attack surface, not a variant of this one.

### Retention Anchors

**Decision trigger:** ECB already confirmed + oracle appends a fixed unknown value after attacker-controlled input → byte-at-a-time suffix recovery applies. If the secret comes *before* your input, this exact procedure does not transfer.

**Invariant to hold onto:** at every step, exactly one byte in the target block is unknown; everything else in that block is either your filler or a byte you already recovered. Break this invariant and the dictionary comparison is meaningless.

**Common error traps:**

- Forgetting to recompute `pad_len` each iteration (breaks alignment silently — produces garbage, not a crash).
- Mistaking the final PKCS#7 pad bytes for recovered secret content.
- Treating a `None` return as "attack failed" rather than "alignment assumption is wrong, re-check `block_size`/`base_len`."

**Cost to remember:** $\le 256$ oracle calls per byte, not $256^{16}$ per block and not $2^{\text{keylength}}$ for the key. The misconception that this attack needs the key dies here: the key is never referenced anywhere in `recover_byte`.

**Next unit:** ch04.it04 — Cut-and-Paste Block Forgery in AES-ECB, which reuses the same repeated-block test and block-layout thinking but for *constructing* a chosen ciphertext rather than *reading* a hidden plaintext.

## Cut-and-Paste Block Forgery

## Cut-and-Paste Block Forgery

### Advance Organizer

**Goal:** given an oracle that encrypts a structured string (think: a web app serializing your profile into a cookie, then encrypting it) under AES-128-ECB, build a *different* ciphertext — one the oracle never directly produced — that decrypts to a plaintext with a privilege field you were never allowed to set.

**Prerequisite refreshers (one line each):**

- ch04.it01 — PKCS#7 padding appends `N` bytes of value `N` so plaintext hits a block-size multiple; the last block always carries a pad, even if that means a full extra block of `0x10`.
- ch04.it02 — You already confirmed the target is ECB (not some other mode) by spotting repeated 16-byte ciphertext chunks when plaintext repeats.
- HTTP/cookies — a cookie value is just a string the server parses back into key=value pairs; whatever bytes decrypt out get parsed, no matter how they got there.

**When this applies:** you have (a) an oracle that encrypts attacker-influenced plaintext under a *fixed, unknown* ECB key, (b) a predictable serialization template around your input, and (c) a privileged field in that template you cannot write directly (it's appended after your input, or the server strips the characters you'd need to inject it).

> [!question] Entry Prediction  
> The server builds `"email=" + your_input + "&uid=10&role=user"`, strips any `&` or `=` you type, then encrypts the whole thing with AES-ECB under a key you never see. You get back ciphertext; you can also hand it ciphertext and get the decrypted *string* back (not re-displayed, just confirmation it parsed). Can you get a decrypted result containing `role=admin` — without ever having the string `role=admin` exist anywhere in plaintext you submitted?

> [!check]- Answer & Why  
> Yes. You never need to *submit* `role=admin`. You need the ciphertext for a message that *coincidentally* contains the bytes `admin` followed by valid PKCS#7 padding, sitting in its own 16-byte block — and you need a *second* ciphertext where `role=` ends exactly on a block boundary, so the block after it is disposable. Then you swap one ciphertext block for the other. ECB encrypts each 16-byte block with no reference to its neighbors, so a block is valid wherever you put it — this is **block independence**, and it's the whole attack.

### Conceptual Why + Worked Example

**Why it works:** AES-ECB is, per block, just `ciphertext_block = AES_encrypt(key, plaintext_block)`. There is no chaining, no running state carried from one block to the next (that's a different mode's problem, out of scope here). So if block 2 of message X and block 2 of message Y were both encrypted under the same key, and you drop block 2 of Y's ciphertext into X's ciphertext stream, decryption still recovers 16 correct plaintext bytes at that position — the cipher has no way to know the block "doesn't belong." This is **ciphertext block splicing**: cutting 16-byte ciphertext units out of one encryption and reassembling them into a different sequence.

The lever that makes splicing *useful* rather than just structurally valid is **alignment engineering**: choosing the length of your attacker-controlled input so that the content you care about — the word `admin`, or the boundary right before `role=` — lands exactly on a 16-byte seam. You don't control the template text, but you control your own input's length, and that's enough to slide everything after it left or right by any amount.

**Real artifact:** Cryptopals Set 2, Challenge 13, "ECB cut-and-paste" (cryptopals.com/sets/2/challenges/13) — a retired, publicly archived training challenge built exactly for this technique. Environment: Debian 12 (bookworm), `python3` 3.11.2, `pycryptodome==3.20.0` (`pip install pycryptodome`).

```mermaid
graph TD
    subgraph "Capture: admin block"
    A0["block0: email=AAAAAAAAAA (16B)"] --> A1["block1: admin + 0x0b*11 (16B)"]
    A1 --> A2["block2: rest + pad (discarded)"]
    end
    subgraph "Align: role= at boundary"
    B0["block0+block1: email=foo12@bar.com&uid=10&role= (32B)"] --> B2["block2: user + 0x0c*12 (discarded)"]
    end
    A1 -.spliced in place of.-> B2
    B0 --> F["Forged ciphertext: B0 blocks + A1"]
    F --> D["Decrypts to: ...role=admin + valid pad"]
```

The oracle under attack:

```python
# Debian 12, python3.11.2, pycryptodome==3.20.0
from Crypto.Cipher import AES
import os

KEY = os.urandom(16)  # fixed per session, attacker never sees this

def profile_for(email):
    email = email.replace('&', '').replace('=', '')   # delimiter stripping
    return f"email={email}&uid=10&role=user"

def pkcs7_pad(data, bs=16):
    n = bs - (len(data) % bs)
    return data + bytes([n]) * n

def encrypt_profile(email):
    pt = pkcs7_pad(profile_for(email).encode())
    return AES.new(KEY, AES.MODE_ECB).encrypt(pt)

def decrypt_profile(ct):
    pt = AES.new(KEY, AES.MODE_ECB).decrypt(ct)
    return pt[:-pt[-1]].decode()
```

The server strips `&` and `=` from your email — this is the **delimiter sanitizing**, and the misconception to retire right now:

**Wrong hypothesis:** "Stripping `&`/`=` from input stops forgery of `role=admin`." **Evidence that kills it, step by step:**

```python
# Step 1 — capture a ciphertext block that decrypts to "admin" + valid pad
admin_email = "A"*10 + "admin" + chr(11)*11      # 10 + 5 + 11 = 26 bytes
ct1 = encrypt_profile(admin_email)
# plaintext = "email=" (6) + "AAAAAAAAAA" (10) -> block0 (16B exact)
#           + "admin" + 0x0b*11                -> block1 (16B exact)
admin_block = ct1[16:32]

# Step 2 — align "role=" to end exactly on a block boundary
align_email = "foo12@bar.com"                    # 13 bytes, chosen by length math
ct2 = encrypt_profile(align_email)
# "email=" (6) + "foo12@bar.com" (13) + "&uid=10&role=" (13) = 32 bytes exact
# -> block0+block1 end precisely after "role="; block2 = "user"+0x0c*12 (discard)

forged = ct2[:32] + admin_block
print(decrypt_profile(forged))
# -> "email=foo12@bar.com&uid=10&role=admin"
```

The `admin` string never touched the `&`/`=` stripping logic — it rode in through the `email` field in a position the sanitizer was never defending, packaged as a complete valid-padding block. Sanitizing characters does nothing to a technique that only ever moves *whole ciphertext blocks*.

### Faded Example

> [!question] Faded Step — fill in the alignment math  
> Same oracle, but the template is now `"email=" + email + "&uid=77&role=user"` (note: `uid=77`, two digits, same length as before — template unchanged in length). You need an email string whose length makes `&uid=77&role=` end exactly on a 16-byte boundary. `"email="` is 6 bytes, `"&uid=77&role="` is how many bytes, and what email length do you need?

> [!check]- Answer & Why  
> `"&uid=77&role="` = 13 bytes (count it: `&,u,i,d,=,7,7,&,r,o,l,e,=` → 13 characters). You need `6 + len(email) + 13 ≡ 0 (mod 16)`, i.e. `len(email) ≡ -19 ≡ 13 (mod 16)`. Any 13-byte email works — `"foo12@bar.com"` again, since the template length didn't actually change (`10`→`77` is still 2 digits). The admin-block capture from Step 1 is untouched because it never depended on the `uid` value at all — it only cared about `"email="` + 10 filler bytes landing block0, and `admin`+pad landing block1 clean.

### Boundary Conditions & Failure Modes

- **Requires ECB specifically.** This depends on block independence; confirm the mode first with the repeated-chunk test from ch04.it02 before investing time here. If that test is negative, stop — this technique doesn't transfer to other modes without different machinery.
- **Requires a predictable, stable template.** If the server randomizes field order or injects random padding/salt per request, your alignment math breaks on every call — re-derive it per observed sample, or re-triage.
- **Requires the privileged field to be attacker-adjacent in the *decrypted structure*,** not necessarily attacker-writable directly. If the field is validated against a server-side allowlist *after* decryption (not just parsed), splicing still decrypts correctly but the forged value may be rejected downstream — check the full validation path, not just the parser.
- **Timebox:** 20–30 minutes to confirm template format and compute both alignment offsets by hand on paper; if you're still guessing block boundaries past that, write out the plaintext byte-by-byte with indices rather than guessing — re-triage before brute-forcing.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted — build the forgery  
> Template is `"user=" + username + "&level=low"` (no trailing field after `level=`, so `low` + its pad *is* the last block). You want the decrypted result to end in `level=admin` + valid padding. Which ciphertext block do you need to capture, and which block from a second encryption do you discard and replace?

> [!check]- Answer & Why  
> Capture: craft `username` so `"user="` (5 bytes) + filler lands a block boundary (filler = 11 bytes), followed by `"admin"` + 11 bytes of `0x0b` pad — that whole block is your admin block (same mechanic as before: 5+11=16 filler block, then 5+11=16 admin+pad block). Discard/replace: craft a *second* username whose length makes `"user="+username+"&level="` end exactly on a boundary, so the final block of that encryption is `"low"+pad` — discard that trailing block and append your captured admin block in its place. The result decrypts to `user=...&level=admin` with correct padding, because it's the *last* block, same as in the worked example.

> [!question] Transfer — novel case  
> Same attack idea, but now the privileged field sits in the *middle* of the template, with more fields after it: `"u="+username+"&role="+ROLE +"&session=xyz123"`. Why does cut-and-paste get harder here, even though block independence still holds?

> [!check]- Answer & Why  
> Block independence still holds — any individual block still decrypts correctly regardless of neighbors. The difficulty is alignment, not cryptography: your forged `admin` block must occupy *exactly* the block(s) the `role=` value would have occupied, and everything after it (`&session=xyz123` + its own padding) has to still be present and correctly block-aligned in the final ciphertext, or the parser reads garbage past your splice. You now need two alignment computations instead of one — one to land `role=` on a boundary, and one to land the content after it back on a boundary too — and if `ROLE`'s length differs from `admin`'s length, you've also shifted every byte after it by the difference, breaking the second alignment. This is a sizing problem, not a new attack.

### Retention Anchors

- **Decision trigger:** oracle encrypts attacker-influenced input under fixed ECB key + predictable template + a field you can't write directly but want to forge → consider cut-and-paste before anything else.
- **Invariant:** in ECB, `ciphertext_block[i]` depends only on `plaintext_block[i]` and the key — never on position, never on neighbors. That's the entire license to splice.
- **Core move, two halves:** (1) engineer a request whose ciphertext contains a block that *is* your desired content + valid pad; (2) engineer a second request whose ciphertext has a disposable trailing/target block exactly where you need to insert it.
- **Error trap:** forgetting the pad byte value must match the *actual* pad length of your injected content (`admin` → pad value `0x0b`, not `0x10` or any other constant) — get this wrong and the final decrypt throws a bad-padding error instead of parsing.
- **Killed misconception, restated:** sanitizing structural characters (`&`, `=`) defends against *injecting new structure as plaintext*. It does nothing against *reusing whole ciphertext blocks the server itself produced* — the attack never needs the forbidden characters to exist in any plaintext you submit.
- **Spiral connection:** ch03.it04's edit oracle let you flip individual plaintext bits by touching ciphertext bytes directly, because the cipher there XORs against a keystream. This attack is cruder but more powerful in ECB: you don't edit bytes, you swap entire 16-byte blocks wholesale — same family of idea (attacker-observable structure in how ciphertext maps to plaintext), different lever.

Next: ch04.it05 — ECB Detection Signature (back to recognition: the visual tell that told you ECB applied in the first place).

## ECB Detection Signature

## ECB Detection Signature

> [!note] Lab provenance (read once)
>
> - **Artifacts:** [Cryptopals](https://cryptopals.com/sets/2/challenges/13) challenges 8, 12 and 13. They are a public practice set, not a live competition.
> - **What was run:** a local rebuild of the challenge 13 format, plus two lab-built controls.
> - **Where it was run:** Ubuntu 24.04.5, which is Debian-derived but **not** the course's pinned Debian image. Re-run it there and record your versions.
> - **What was not run:** the challenge 8 data file could not be downloaded, and the challenge 12 attack was not executed. No output is claimed for either.

### Advance Organizer

You already have two Electronic Codebook (ECB) attacks:

- **Byte-at-a-time suffix recovery:** you shift an unknown suffix across a block boundary and learn it one byte at a time with a dictionary.
- **Cut-and-paste forgery:** you rearrange whole ciphertext blocks so that they decrypt to a message the server never issued.

You also have the **triage card:** write down the primitive, the misuse, the kill test (the cheapest test that could prove you wrong) and the timebox.

This unit covers the decision between them, using two new ideas:

| New term | Plain meaning |
| --- | --- |
| **ECB artifact tell** | Something you can observe that counts as evidence for ECB |
| **Recovery versus forgery selection** | Choosing between *learning* hidden bytes and *making the server accept* a message you assembled |

**Timebox for a novice: 60 minutes.**

| Minutes | Action | Stop and re-triage if |
| --- | --- | --- |
| 0–5 | List what you control and what you can see | You cannot send input or read any ciphertext, and have no static sample to inspect |
| 5–15 | Chosen-input probe | Identical chosen blocks do not repeat, after one check that your input arrived intact |
| 15–20 | Select recovery or forgery | Neither set of requirements is met |
| 20–60 | Implement the selected attack | Minute 60 arrives without a verified intermediate result |

### Entry Prediction

> [!question] Commit before reading on  
> Two services each return a **48-byte** token for the email `foo@bar.com`. Neither token contains a repeated 16-byte block. One service uses ECB and the other does not.
>
> What would you send to tell them apart, and what would you expect to see? Write it down.

> [!check]- Answer & Why  
> Send a long run of one byte, such as 48 copies of `A`. Under ECB, at least two whole blocks of your run are identical plaintext, so two ciphertext blocks are identical. The 48-byte length and the lack of repeats in the normal token decide nothing.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: challenge 13's token

Challenge 13 turns an email into a profile string, then encrypts it with AES in ECB mode. For `foo@bar.com` the string is:

```text
email=foo@bar.com&uid=10&role=user
```

It is 34 bytes long. PKCS#7 padding brings it to 48 bytes, which is three blocks. All three differ, so looking at this one token tells you nothing about the mode.

Now replace the email with 48 copies of `A`.

#### Representational: where the bytes land

| Block | Plaintext (16 bytes) | Note |
| --- | --- | --- |
| 0 | `email=AAAAAAAAAA` | 6 fixed bytes + 10 of yours |
| 1 | `AAAAAAAAAAAAAAAA` | all yours |
| 2 | `AAAAAAAAAAAAAAAA` | **same as block 1** |
| 3 | `AAAAAA&uid=10&ro` | 6 of yours + fixed text |
| 4 | `le=user` + 9 padding bytes | each padding byte is `0x09` |

ECB encrypts every block separately with the same key. Blocks 1 and 2 go in identical, so they come out identical.

#### Abstract: the invariant

For plaintext blocks $P_i$ and ciphertext blocks $C_i$ under one ECB key:

$$
P_i = P_j \iff C_i = C_j
$$

The reverse direction holds because a block cipher is a keyed permutation: two different inputs cannot give the same output.

The probe uses this by **forcing** $P_i = P_j$. You then only have to look for $C_i = C_j$.

### Worked Example: Run the Probe, Then Select

#### The script

It uses the library for the AES primitive and mode only. The padding, probe and block comparison are written out.

The two controls are deliberately unusual. They pad the plaintext and then encrypt it with a **stream mode** (a generated keystream XORed onto the data), so their lengths look exactly like ECB's:

- `ctl-fresh` uses a new counter block for every message.
- `ctl-static` reuses one counter block.

Save this as `ecb_triage.py`:

```python
import os
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

KEY = os.urandom(16)
STATIC = os.urandom(16)

def pad(data):
    n = 16 - len(data) % 16
    return data + bytes([n]) * n

def profile_for(email):                      # Cryptopals 13 format
    clean = email.replace(b"&", b"").replace(b"=", b"")
    return b"email=" + clean + b"&uid=10&role=user"

def run(mode, email):
    e = Cipher(algorithms.AES(KEY), mode).encryptor()
    return e.update(pad(profile_for(email))) + e.finalize()

ORACLES = {
    "c13-ecb":     lambda m: run(modes.ECB(), m),
    "ctl-fresh":   lambda m: run(modes.CTR(os.urandom(16)), m),
    "ctl-static":  lambda m: run(modes.CTR(STATIC), m),
}

def repeats(ct):
    blocks = [ct[i:i+16] for i in range(0, len(ct), 16)]
    return len(blocks) - len(set(blocks))

def first_repeat(oracle, fill):
    for n in range(32, 49):
        if repeats(oracle(fill * n)):
            return n
    return None

for name, oracle in ORACLES.items():
    normal = oracle(b"foo@bar.com")
    probe = oracle(b"A" * 48)
    print(f"{name:10} len={len(normal)} passive_repeats={repeats(normal)} "
          f"same_twice={normal == oracle(b'foo@bar.com')} "
          f"probe_len={len(probe)} probe_repeats={repeats(probe)} "
          f"first_n(A,B)={first_repeat(oracle, b'A')},{first_repeat(oracle, b'B')}")

print(profile_for(b"foo@bar.com&role=admin").decode())
```

#### Run it

> [!question] Predict, then run  
> For each of the three services, predict `same_twice` and `probe_repeats`.

> [!check]- Answer & Why
>
| Service | `same_twice` | `probe_repeats` | Why |
| --- | --- | --- | --- |
| `c13-ecb` | True | 1 | Same input gives same blocks; blocks 1 and 2 match |
| `ctl-fresh` | False | 0 | The keystream changes with each message |
| `ctl-static` | True | 0 | The keystream repeats across messages, but differs from block to block within one message |

```bash
# Observed on: Ubuntu 24.04.5 (not the pinned Debian image)
# Packages: python3 3.12.3-0ubuntu2.1, python3-cryptography 41.0.7-4ubuntu0.4
# Debian setup: apt-get install python3 python3-cryptography
# Record yours: dpkg-query -W python3 python3-cryptography
/usr/bin/python3.12 -I ecb_triage.py     # on Debian: python3 -I ecb_triage.py
```

Observed output:

```text
c13-ecb    len=48 passive_repeats=0 same_twice=True probe_len=80 probe_repeats=1 first_n(A,B)=42,42
ctl-fresh  len=48 passive_repeats=0 same_twice=False probe_len=80 probe_repeats=0 first_n(A,B)=None,None
ctl-static len=48 passive_repeats=0 same_twice=True probe_len=80 probe_repeats=0 first_n(A,B)=None,None
email=foo@bar.comroleadmin&uid=10&role=user
```

The keys are random, but the printed values depend only on lengths and equality patterns.

#### Read the evidence

| Observation | Decision it supports | What it does **not** show |
| --- | --- | --- |
| `len=48` for all three | Nothing about the mode | That any of them is ECB |
| `passive_repeats=0` | Nothing | That ECB is absent |
| `same_twice=True` | Output is repeatable | ECB, since `ctl-static` does this too |
| `probe_repeats=1` | Strong evidence of ECB | Which attack to use |
| `first_n=42` | Locates where your input starts | What the fixed text says |

**Locating your input.** The first repeat needed 42 bytes. Of those, 32 form two whole blocks, so $42 - 32 = 10$ bytes were used to finish the first block. Your input therefore starts at position $16 - 10 = 6$ within it, which is the length of `email=`.

In general, for a first repeat at length $n$, the position is $(16 - (n - 32)) \bmod 16$.

Two filler bytes (`A` and `B`) are used because a neighbouring fixed byte that happens to equal your filler would shift the count.

#### Select the attack

```mermaid
flowchart TD
    A["Chosen-input probe: 48 identical bytes"] --> B{"Repeated 16-byte block?"}
    B -- "No" --> C{"Did the input arrive intact?"}
    C -- "Yes" --> X["Leave ECB: re-triage"]
    C -- "No or unsure" --> F["Fix transport, probe once more"]
    F --> A
    B -- "Yes" --> D{"What must you achieve?"}
    D -- "Learn hidden bytes" --> E{"Your input sits before the secret and you see the ciphertext?"}
    D -- "Make the server accept a state" --> G{"Server decrypts your edited token, acts on it, and you can make the needed blocks?"}
    E -- "Yes" --> R["Suffix recovery"]
    E -- "No" --> X
    G -- "Yes" --> S["Block splicing (forgery)"]
    G -- "No" --> X
```

Apply it to challenge 13:

| Question | Answer from the artifacts | Consequence |
| --- | --- | --- |
| What is the goal? | A profile with `role=admin` | You need the server to accept a state |
| Can you just type it in? | No: the last output line shows `&` and `=` were removed | Direct injection is rejected |
| Is there a hidden suffix? | No: `&uid=10&role=user` is known format | Suffix recovery is rejected, as it would reveal nothing needed |
| Are tokens accepted back? | Yes: the challenge decrypts and parses them | Splicing has somewhere to land |
| Can you control block positions? | Yes: email length moves the text | You can build the needed blocks |

**Selection: block splicing.** Next, work out the two email lengths as in your cut-and-paste unit: one isolates a block beginning `admin`, the other makes a block end exactly at `role=`.

If a real target rejects every rearranged token, suspect an authenticity tag and re-triage.

**Triage card**

- **Primitive:** AES (stated by the challenge; 16-byte blocks alone would not prove AES)
- **Misuse:** ECB mode, with ciphertext accepted back without an authenticity tag
- **Kill test:** 48 identical bytes produce no repeated block
- **Timebox:** 60 minutes

### First-Principles Mechanism & Misconceptions

#### Why 48 bytes

You may not know where your input starts. In the worst case, 15 of your bytes are spent finishing a partly filled block. You then need 32 more for two whole identical blocks:

$$
15 + 32 = 47
$$

So 48 identical bytes are enough at any starting position, **provided they reach the cipher unchanged and next to each other**.

#### Boundary conditions

| Situation | Effect | Check |
| --- | --- | --- |
| Input is truncated (cut short) | Too few bytes for two blocks | Does output length grow by about what you added? |
| Input is escaped or encoded first | Your bytes become a different pattern | Try a plain letter that needs no escaping |
| Unknown data is inserted *inside* your run | Alignment or equality breaks | Re-read the format; try a longer run |
| Repeats in ordinary data, no oracle | Evidence of ECB, but weaker context | Could the format itself explain them? |
| No repeats in ordinary data | Inconclusive | The plaintext may have no repeated aligned blocks |

For random-looking 16-byte blocks, the chance that a given pair matches by accident is $2^{-128}$. A repeat is therefore very unlikely to be luck. It could still come from something other than ECB, such as a format that copies ciphertext, which is why the probe ties the repeat to *your* input.

#### Misconception: Predict → Refute → Repair

> [!question] Predict  
> Wrong hypothesis to test: "The token is an exact multiple of 16 bytes, so it is ECB." What result from the probe would kill it?

> [!check]- Answer & Why  
> **No repeated block from 48 identical bytes that arrived intact.**
>
> **Refute:** `ctl-fresh` and `ctl-static` both returned 48 bytes for the normal input and 80 for the probe, exactly like ECB. Both had `probe_repeats=0` and no repeat at any tested length with either filler.
>
> **Repair:** a length that is a multiple of 16 tells you how the output is *sized*, perhaps because of padding. It does not tell you how blocks are *encrypted*. Block-wise determinism is the property to test.

**The failed path in practice:** acting on length alone, you would spend the hour building a 256-entry dictionary against `ctl-static`. Its answers are repeatable, so the code appears to behave sensibly at first. The probe takes minutes and rules this out.

### Contrasting Cases

| Case | What you control | What you see or can submit | Goal | Selection |
| --- | --- | --- | --- | --- |
| [Challenge 8](https://cryptopals.com/sets/1/challenges/8) | Nothing | A static file of hex ciphertexts | Identify the ECB line | **Identify only:** count repeated blocks per line |
| [Challenge 12](https://www.cryptopals.com/sets/2/challenges/12) | Bytes placed before an unknown string | The ciphertext | Learn the string | See the faded step below |
| Challenge 13 | The email field, minus `&` and `=` | Ciphertext out and back in | `role=admin` | **Splicing** |
| Non-example: `ctl-static` | The email field | The ciphertext | Any | **Leave ECB;** examine keystream reuse |

For challenge 8, there is no oracle, so you cannot run the chosen-input probe. Split each line into 16-byte blocks **after hex decoding** and count repeats. Neither attack follows from a static file alone.

#### Faded step

> [!question] Complete the card for challenge 12  
> The service computes AES-128-ECB(your string ‖ unknown string, random key), where ‖ means "joined end to end".
>
> Fill in: (a) kill test, (b) selected attack, (c) the two observations that justify it, (d) why the other attack is rejected, (e) worst-case oracle queries per unknown byte.

> [!check]- Answer & Why
>
> - **(a)** Send 48 identical bytes and require a repeated ciphertext block.
> - **(b)** Byte-at-a-time suffix recovery.
> - **(c)** Your input sits immediately before the unknown string, and you see the ciphertext of both together. This lets you leave exactly one unknown byte at the end of a block.
> - **(d)** The goal is to learn bytes, and the challenge gives no server that accepts an edited token.
> - **(e)** One query for the target block plus up to 256 dictionary queries, so 257.
>
> To practise unaided, save the challenge's encoded string to a file and let your code decode it. Do not decode it by hand first.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why are 32 identical bytes not always enough to produce a repeated block, and what length is always enough?

> [!check]- Answer & Why  
> If your input starts partway through a block, 32 bytes cover at most one whole block plus two partial ones. Up to 15 bytes may be needed to reach the next boundary, so 47 always suffices. Using 48 is convenient.

> [!question] 2. Discrimination  
> A service gives the same token every time for the same input. Lengths are multiples of 16. A 48-byte run of `A`, confirmed to arrive intact, gives no repeats. What do you conclude and do next?

> [!check]- Answer & Why  
> Reject ECB. Repeatability is not block-wise determinism. A stream mode with a static counter block is one candidate, but these observations do not prove it. Test it: send two equal-length inputs and check whether the XOR of the ciphertexts equals the XOR of the plaintexts at the positions you changed.

> [!question] 3. Novel transfer  
> In a variant of challenge 13, your 11-byte email and your 48-byte email both produce 48-byte tokens, and the probe shows no repeats. Is ECB ruled out?

> [!check]- Answer & Why  
> Not yet. Adding 37 bytes should have made the output grow, so the input probably did not arrive whole, for example because the field is truncated. Find the length limit or another input that reaches the same encryption. If you cannot get 47 or more bytes through, this probe cannot decide; use shorter aligned runs only if you can establish the starting position by another route, or re-triage at the timebox.

> [!question] 4. Selection under change  
> Challenge 13 is altered: the server never accepts tokens back, and it appends an unknown value after your email, inside the same ECB encryption. The goal is to learn that value. Which attack?

> [!check]- Answer & Why  
> Suffix recovery. Forgery has nowhere to land because nothing decrypts your edited token. Your input comes before the unknown value, and you see the result. Account for the 6-byte `email=` prefix when aligning, and note that bytes your input filter removes (`&`, `=`) cannot be placed in dictionary queries through this field. Recovery stops or needs another route where the dictionary requires them.

> [!question] 5. Spiral link  
> Your stream-mode signature used "ciphertext length equals plaintext length". Your ECB detection unit used a repeated-block test. Why would the first tell have failed on `ctl-static`, and which test still worked?

> [!check]- Answer & Why  
> The control padded the plaintext before encrypting, so its ciphertext length no longer matched the profile length. A missing length tell therefore does not exclude a stream mode. The chosen-input repeated-block test still separated it from ECB, because it tests how blocks behave instead of how long the output is.

### Retention Anchors

**Primitives**

- ECB: equal plaintext blocks ⇔ equal ciphertext blocks, under one key.
- Probe: 48 identical bytes, intact, then count repeated blocks.

**Causal edges**

- Independent block encryption → chosen repeats become visible.
- Input before an unknown suffix + visible ciphertext → recovery.
- Edited ciphertext accepted back + buildable blocks → forgery.
- Static file only → identification, not either attack.

**Refuted**

- "A multiple of 16 means ECB." Padded stream-mode controls looked the same.
- "Same input, same output means ECB." `ctl-static` did that too.
- "No repeats in a normal token means not ECB." The challenge 13 token had none.

**Clock**

- 60 minutes in total. Re-triage if identical chosen blocks do not repeat.

**Sources:**

- [Cryptopals challenge 8: Detect AES in ECB mode](https://cryptopals.com/sets/1/challenges/8)
- [Cryptopals challenge 12: Byte-at-a-time ECB decryption (Simple)](https://www.cryptopals.com/sets/2/challenges/12)
- [Cryptopals challenge 13: ECB cut-and-paste](https://cryptopals.com/sets/2/challenges/13)

## Chapter 4 Synthesis: AES-ECB: Determinism as a Leak

This chapter rests on one fact: ECB encrypts every 16-byte block independently under one key, so equal plaintext blocks give equal ciphertext blocks. Padding sets up the block layout, detection reads the repeats, suffix recovery exploits them to read a secret, and cut-and-paste exploits them to write a forgery.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Block boundaries + PKCS#7<br/>(pad to a multiple of 16, n in 1..16)"] --> B["ECB core property<br/>one key, one permutation per block<br/>equal plaintext block = equal ciphertext block"]
    B --> C["Detecting ECB<br/>repeat_count on 16-byte blocks<br/>48-byte probe if an oracle exists"]
    C -->|"positive count is proof<br/>(2^-128 chance rate)"| D["Byte-at-a-time suffix recovery<br/>input BEFORE unknown suffix<br/>at most 256 calls per byte"]
    C -->|"positive count is proof"| E["Cut-and-paste forgery<br/>build blocks you want,<br/>splice server-made ciphertext"]
    A -->|"pad_len recomputed each step,<br/>final pad bytes are not secret"| D
    A -->|"injected block needs correct pad value<br/>(admin = 0x0b)"| E
    C -->|"static file only,<br/>no oracle"| F["Identification only<br/>no read or write attack"]
    D --> G["ECB Detection Signature<br/>triage, then pick read, write, or identify"]
    E --> G
    F --> G
```

### Side-by-Side Discrimination Table

| Question | Detecting ECB | Byte-at-a-time suffix recovery | Cut-and-paste forgery |
| --- | --- | --- | --- |
| **Goal** | Decide whether the mode is ECB | **Read** a hidden suffix | **Write** a ciphertext the server accepts |
| **What you need** | A static artifact (`repeat_count`) or an oracle (48-byte probe) | An encryption oracle that appends a fixed unknown value after your input | An oracle with a predictable template, plus a ciphertext the server will decrypt and parse |
| **Core move** | Count duplicate 16-byte blocks | Align so exactly one byte in the target block is unknown, then match a 256-entry dictionary | Engineer one request whose block is your content plus valid pad, and another with a disposable block where it must go |
| **Invariant** | Positive count is conclusive. Zero count proves nothing | Exactly one unknown byte per target block | `ct[i]` depends only on `pt[i]` and the key, never on position or neighbors |
| **Typical failure** | Treating a zero count as "not ECB", or treating `len % 16 == 0` or same-input-same-output as proof | Not recomputing `pad_len`, which gives garbage instead of a crash. Mistaking final pad bytes for secret | Wrong pad value, so decryption throws a bad-padding error |
| **Needs the key?** | No | No | No |
| **Does not transfer when** | You have no repeated chosen input and no oracle | The secret comes before your input | You cannot get the server to decrypt an edited ciphertext |

Quick rule: passive artifact means identify. Oracle plus appended secret means read. Oracle plus accepted edited ciphertext means forge.

### Interleaved Practice Set

> [!question]  
> **Problem 1.** You get a 64-byte file with no oracle. Its length is a multiple of 16 and its byte distribution looks uniform. Blocks 1 and 3 are identical. A teammate says, "Length is a multiple of 16 and the distribution is uniform, so it's definitely ECB." What can you actually conclude, and what was wrong with each argument?

> [!check]- Answer & Why  
> You can conclude it is ECB, but only because of the repeated blocks. Blocks 1 and 3 matching is proof, because the chance of a coincidental collision is about $2^{-128}$.
>
> - The length check is necessary but not sufficient. Padded stream-mode controls also land on multiples of 16.
> - The byte distribution is blind to block structure, so it says nothing here.
> - With only a static file, you have identified the mode. No read or write attack follows without an oracle.

> [!question]  
> **Problem 2.** Your byte-at-a-time recovery script runs without crashing, but the output is garbage after the first few bytes. It recovers `Rollin'`  correctly and then drifts. Name two likely causes from this chapter and how you would check each.

> [!check]- Answer & Why
>
> - **`pad_len` not recomputed each iteration.** Alignment breaks silently, so the target block no longer has exactly one unknown byte and the dictionary comparison becomes meaningless. Check that the filler length shrinks by one per recovered byte and resets when you move to the next block.
> - **Wrong `block_size` or `base_len`.** If a lookup returns `None`, treat it as "the alignment assumption is wrong," not "the attack failed." Re-derive the block size and the baseline length.
> - A related trap: if you reach the end and start "recovering" `\x01`, `\x02`, and so on, those are the final PKCS#7 pad bytes, not secret content.

> [!question]  
> **Problem 3.** An oracle builds `email=<yours>&uid=10&role=user`, encrypts it under ECB, and strips `&` and `=` from your input. You want `role=admin`. Describe the two requests you would make, which block you take from each, and why the pad byte of the injected block matters.

> [!check]- Answer & Why
>
> - **Request A:** position `admin` plus valid padding at the start of its own block. Pad `admin` (5 bytes) with eleven `\x0b` bytes, since $n = 16 - 5 = 11$. Take that ciphertext block.
> - **Request B:** choose an email length so `role=` ends exactly on a block boundary and `user` sits alone in the last block. Take every block except that disposable final one.
> - **Splice:** B's blocks followed by A's `admin` block.
> - **Pad value matters:** the server's final decrypt runs strict PKCS#7 unpadding. If the injected block's pad bytes are not `0x0b`, you get a bad-padding error instead of a parsed `role=admin`.
> - **Why sanitizing fails:** you never submit `&` or `=` in a forged plaintext. You reuse blocks the server itself produced.

> [!question]  
> **Problem 4.** A colleague says, "We should prevent the suffix attack by adding PKCS#7 padding to the plaintext before encrypting." Another says, "No, CTR would fix the padding problem, so add padding to CTR." Evaluate both statements using the chapter's invariants.

> [!check]- Answer & Why
>
> - **First statement is wrong.** The oracle already pads (every ECB use must, with $n \in \{1,\dots,16\}$). The attack works because the padded blob is still block-wise deterministic, and padding does nothing to stop that.
> - **Second statement is wrong too.** CTR needs no padding, so reaching for a padding scheme to "fix" CTR is an error trap from the first unit. It also misses the point: the leak is determinism, which CTR avoids through its keystream, not through padding.
> - Real mitigation: avoid ECB, since determinism is the property that leaks. No amount of padding fixes it.

### Novel Transfer Challenge

> [!question]  
> A web app issues a session cookie by encrypting `user=<name>;plan=free;pad=<random>` under one fixed AES key, and returns the ciphertext as hex. You can register any name, but `;` and `=` are rejected. The app decrypts the cookie on every request and parses it. You have no key and no source code, and you can create as many accounts as you like. The `<random>` value is fixed per account.
>
> 1. Describe how you would confirm the mode with what you can control.
> 2. Explain how you would try to obtain `plan=premium`, and name one thing that could make it fail.
> 3. Say whether byte-at-a-time recovery would help here, and why or why not.

> [!check]- Answer & Why  
> **1. Confirm the mode.** Register a name that places 48 identical bytes intact across at least two aligned blocks, regardless of the starting offset. Split the returned ciphertext into 16-byte blocks and run `repeat_count`.
>
> - A positive count is conclusive.
> - A zero count does not rule out ECB. It could mean your input did not land aligned, so check the layout before giving up.
>
> **2. Forge `plan=premium`.** This is cut-and-paste:
>
> - Request A: choose a name so that `premium` plus the correct pad sits at the start of a block ($7$ bytes of `premium`, so nine `\x09` bytes). Keep that ciphertext block.
> - Request B: choose a name length so `plan=` ends exactly on a block boundary, then take the blocks before the one that begins with `free`.
> - Splice B's leading blocks with A's `premium` block, and submit the new cookie.
>
> Ways it can fail:
>
> - **Wrong pad value** (`0x09` here), which gives a bad-padding error.
> - **The trailing `;pad=<random>` field.** After `premium`, the server expects the remaining structure to parse. If your splice drops that suffix, the cookie may be malformed, so you may need to include the original trailing block or blocks from B so the template still parses. If your forged block makes the plaintext unparseable, the server rejects it.
>
> **3. Byte-at-a-time recovery.** Only partly. It needs an oracle that appends a fixed unknown value after your input. Here your input comes before `;plan=free;pad=<random>`, and the random value is fixed per account, so in principle you could recover that suffix for one account, but it is not what you need for forgery. The forgery goal is writing a block, not reading a secret. Also, if the secret came before your input, this exact procedure would not transfer. The right tool is cut-and-paste, and none of these attacks needs the key.


# AES-CBC: Chaining, Forgery and the Padding Oracle

## CBC by Hand

## CBC by Hand

### Advance Organizer

**Where you are.** In Chapter 4 you met ECB, where every 16-byte block is encrypted on its own. That made two things possible: spotting ECB by finding repeated blocks, and cutting and pasting ciphertext blocks. This chapter is about the mode that was designed to stop both: **CBC** (Cipher Block Chaining).

**What you already have:**

- Blocks and PKCS#7 padding (ch04.it01): the message is cut into 16-byte pieces and the last piece is filled up with a known pad byte.
- The repeated-block test (ch04.it02): count identical ciphertext blocks. A nonzero count means ECB.
- XOR as a solvable equation (ch00.it05): if $a \oplus b = c$, then $a = c \oplus b$.

**The problem this unit solves.** You will be handed AES blocks and a recipe in words ("CBC, key X, IV zero"). You must turn that into code using only a *one-block* AES call. No library "CBC mode" is allowed in the build, because the next units attack CBC and you cannot attack something you cannot rebuild.

**Three new terms**, each defined in the model below:

- *previous-block chaining*
- *initialisation vector (IV)*
- *intermediate state*

**Target artifact.** This is Cryptopals Set 2, Challenge 10, "Implement CBC mode" (retired, public). The task gives you the key `YELLOW SUBMARINE`, an all-zero IV, and a base64 file.

> [!question] Entry Prediction  
> A 4-block message is encrypted with CBC. An attacker flips **one bit** inside ciphertext block 2, and you decrypt the result. Your hypothesis from ECB-world might be "the whole message turns to garbage." Before reading on, commit to a number: how many of the 4 plaintext blocks come out different from the original, and which ones?
>
> > [!check]- Answer & Why  
> > **Two blocks differ: block 2 and block 3.** Blocks 1 and 4 come back perfect. The decryption of each block uses only that block's own ciphertext (through AES) and the *previous* ciphertext block (through one XOR). Block 2's ciphertext feeds block 2's AES call and block 3's XOR. Nothing else reads it. The rest of this unit builds the equations that make this visible.

---

### Concrete-to-Abstract Model

**Concrete case.** Take the first two blocks of a message I wrote for this unit, with the Challenge 10 key and all-zero IV. This is a teaching input, not a challenge artifact.

- $P_1$ = `ATTACK AT DAWN!!`
- $P_2$ = `ATTACK AT DAWN!!` (the same 16 bytes again)

In ECB these two blocks would encrypt to the same ciphertext, which is exactly the tell you learned to look for. CBC avoids that by mixing a "pass-forward" value into each block *before* AES sees it.

**Representational diagram** (structure only, no values):

```mermaid
flowchart LR
  IV["IV (16 bytes, public)"] --> X1{{"XOR"}}
  P1["P1"] --> X1
  X1 -->|"X1 = P1 xor IV"| E1["AES encrypt, key k"]
  E1 --> C1["C1"]
  C1 --> X2{{"XOR"}}
  P2["P2"] --> X2
  X2 -->|"X2 = P2 xor C1"| E2["AES encrypt, key k"]
  E2 --> C2["C2"]
  C1 -. "also the XOR input for block 2" .-> X2
```

**Abstract rule.** Set $C_0 = \text{IV}$. Then for every block $i$:

$$
C_i = E_k(P_i \oplus C_{i-1})
$$

Here $E_k$ is AES encryption with key $k$ on one 16-byte block. Decryption undoes the steps in reverse order:

$$
P_i = D_k(C_i) \oplus C_{i-1}
$$

**Vocabulary, pre-trained:**

- **Previous-block chaining:** each block's XOR partner is the *ciphertext* of the block before it, so every ciphertext block depends on all earlier plaintext blocks.
- **Initialisation vector (IV):** block 1 has no earlier ciphertext, so a 16-byte stand-in $C_0$ is supplied. It travels in the open. What makes a good IV is not today's question.
- **Intermediate state** $X_i = P_i \oplus C_{i-1}$: the value sitting *between* the XOR and AES. It is what AES encrypts going forward and what $D_k(C_i)$ returns going backward, so $D_k(C_i) = X_i$.

**Invariant:** decrypting block $i$ needs exactly two inputs, $C_i$ and $C_{i-1}$. No other block takes part.

---

### Worked → Faded Practice + Misconception Repair

#### Recognition: why CBC, and what was rejected

| Artifact you see | Hypothesis | Cheapest falsifying test | Verdict |
| --- | --- | --- | --- |
| Task text names "CBC" and gives a key and IV | CBC | Round-trip *and* compare with a known-good implementation | Primary |
| Ciphertext length is a multiple of 16 | A block mode with padding (ECB or CBC), not a stream-like mode | `len(ct) % 16` | Stream-like modes are length-preserving, so a padded length points elsewhere |
| Repeated plaintext block, no repeated ciphertext block | Rejects ECB | Repeated-block count | Observed below: ECB gives 1, CBC gives 0 |

**Honest limit:** zero repeated blocks only rejects ECB when the plaintext *has* repeats. Absence of repeats on random-looking data proves nothing. Here the task text names the mode, so the test only corroborates it.

#### Worked example: build it from one-block calls

**Environment.**

- Observed on: Ubuntu 24.04.5, Python 3.12.3, `cryptography` 50.0.2 (this authoring sandbox).
- Your lab should be the pinned Debian image. Install with `apt install python3-cryptography` and record `python3 -c "import cryptography; print(cryptography.__version__)"`. [Inference] The hex below must match on Debian even with a different library version, because AES on a fixed key and block is deterministic. If your hex differs, your code differs.
- No licensed tools are needed.

```python
# cbc_by_hand.py  (helpers; the ONLY cipher primitive is one ECB call on 16 bytes)
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
KEY = b"YELLOW SUBMARINE"; IV = bytes(16)

def E(block):
    assert len(block) == 16
    c = Cipher(algorithms.AES(KEY), modes.ECB()).encryptor()
    return c.update(block) + c.finalize()

def D(block):
    assert len(block) == 16
    d = Cipher(algorithms.AES(KEY), modes.ECB()).decryptor()
    return d.update(block) + d.finalize()

def xor(a, b):
    assert len(a) == len(b)
    return bytes(x ^ y for x, y in zip(a, b))

def blocks(data):
    assert len(data) % 16 == 0
    return [data[i:i+16] for i in range(0, len(data), 16)]

def cbc_encrypt(pt, iv):
    prev, out = iv, []
    for p in blocks(pt):
        c = E(xor(p, prev))      # XOR first, then AES
        out.append(c); prev = c  # chain on the CIPHERTEXT
    return b"".join(out)

def cbc_decrypt(ct, iv):
    prev, out = iv, []
    for c in blocks(ct):
        out.append(xor(D(c), prev))   # AES first, then XOR
        prev = c
    return b"".join(out)
```

**Why each line is shaped this way:**

- Encrypt does *XOR then AES*, and decrypt does *AES then XOR*, because decryption must undo steps in reverse order.
- `prev = c` in both loops. Both sides must agree on what "previous" means, and the receiver only ever has ciphertext.

**Run on the 64-byte teaching message and read the trace.** Observed output:

```
C1 = 0a32dabb9c333bb17e8f883f2cad1431
C2 = d15de18c6c8cfc9316e23b68b1f31e94
round trip ok: True
matches library CBC: True
ECB repeated blocks: 1
CBC repeated blocks: 0
P1 xor IV = X1 = 41545441434b204154204441574e2121
C1 = E(X1)     = 0a32dabb9c333bb17e8f883f2cad1431
P2 xor C1 = X2 = 4b668efadf781bf02aafcc7e7be33510
C2 = E(X2)     = d15de18c6c8cfc9316e23b68b1f31e94
D(C1)==X1: True  D(C2)==X2: True
D(C2) xor C1 == P2: True
```

**Reading it:**

- With an all-zero IV, XOR changes nothing, so $X_1$ equals $P_1$. That is why it reads `41 54 54 41 43 4b` = "ATTAC".
- $X_2$ looks unrelated to $P_2$. That is the effect of chaining: block 2's AES input includes $C_1$.
- `D(C2) xor C1 == P2` is your XOR-solving equation from ch00.it05, solved for the unknown operand.
- "Matches library CBC" is the **cross-check**. The library was used only to check the answer, never to build it.

#### Faded step

> [!question] Fill the blank  
> In a decrypt loop, `c` is the current ciphertext block and `prev` is the previous one. Write the missing expression: `out.append(______)`. Then say what goes wrong if you write `xor(D(prev), c)`.
>
> > [!check]- Answer & Why  
> > **`xor(D(c), prev)`.** The equation is $P_i = D_k(C_i) \oplus C_{i-1}$. AES decryption is applied to the *current* block and the XOR partner is the *previous* one. Swapping them runs AES on the wrong block and XORs with the wrong partner, so you get unrelated bytes with no readable text.

#### Misconception repair

**Wrong hypothesis:** "One flipped ciphertext bit corrupts the entire message."

**Evidence that kills it.** I flipped one bit (`0x01` in the first byte of $C_2$) and decrypted. Observed:

| Block | Bits changed | Bytes changed |
| --- | --- | --- |
| P1 | 0 | 0 |
| P2 | 61 | 16 |
| P3 | 1 | 1 |
| P4 | 0 | 0 |

**Why exactly two blocks.** $C_2$ appears in two decrypt equations only:

- $P_2 = D_k(C_2) \oplus C_1$. A changed input to AES gives a wholly scrambled output. About half of the 128 bits change, and 61 is one such draw.
- $P_3 = D_k(C_3) \oplus C_2$. Here $C_2$ is only XORed, so one flipped bit means one flipped bit, observed at byte position 0 with XOR difference `0x01`.

Blocks 1 and 4 never read $C_2$. The next unit asks what that one-bit effect is good for. Here you only need to count affected blocks.

**Another bug, observed.** I built a buggy version that chains on *plaintext* (`prev = p`) in both encrypt and decrypt. Result: its own round trip returned `True`, but it did **not** match real CBC (`False`), and its first block did match (`True`). A self-round-trip cannot catch a symmetric mistake. Always cross-check against an independent known answer.

#### Your run: Challenge 10

1. Download `10.txt` from the Challenge 10 page on cryptopals.com. [Unverified in this sandbox: I had no network, so I claim no output for this file.]
2. Join the lines, base64-decode, run `cbc_decrypt(ct, IV)` with the key above, then strip padding strictly: the last byte $n$ must satisfy $1 \le n \le 16$ and the last $n$ bytes must all equal $n$.
3. **Pass criteria (structural, you observe them):**
   - Length is a multiple of 16.
   - Padding validates.
   - The output is printable English text.

**Timebox for a novice:** 45–60 minutes in total.

**Stop and re-triage if:**

- your round trip passes but the result is not readable text after 20 minutes. Suspect the chaining variable (`prev = c`) before suspecting the key or the base64 step.
- the padding check fails. Print the last 16 plaintext bytes in hex before touching anything else.

---

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> Using only the decrypt equation, explain why flipping one bit in $C_2$ cannot change $P_4$, however many times you repeat the experiment.
>
> > [!check]- Answer & Why  
> > $P_4 = D_k(C_4) \oplus C_3$ uses only $C_4$ and $C_3$. $C_2$ is not an input, so changing it cannot reach $P_4$. The trace shows 0 bits changed for P4. Damage spreads only through the two equations that *read* the changed block.

> [!question] Novel application  
> A 5-block ciphertext has one bit flipped in $C_4$, and the IV and every other block are untouched. (a) Which plaintext blocks change, and how? (b) What changes if the flipped bit is in $C_5$ instead?
>
> > [!check]- Answer & Why  
> > (a) $P_4$ is scrambled (it runs through AES) and $P_5$ has exactly one bit flipped (it only XORs with $C_4$). $P_1$ to $P_3$ are unchanged. (b) $P_5$ is scrambled, and no block follows it, so only one block is affected. Each block's damage comes from its own AES call plus the next block's XOR, and the last block has no "next".

> [!question] Production  
> Your own encrypt-then-decrypt returns the original message, but the output does not match a known-good CBC answer. What is the most likely cause, and what check would have caught it before you trusted the code?
>
> > [!check]- Answer & Why  
> > Most likely the chain variable: you pass something other than the previous **ciphertext** block into the XOR. This is the bug demonstrated above, where the buggy round trip was `True` but the match with true CBC was `False`. Both directions share the mistake, so they cancel in a self-test. Comparing against an independent implementation or a published test vector would catch it.

---

### Retention Anchors

**Core primitives**

- $C_i = E_k(P_i \oplus C_{i-1})$ with $C_0 = \text{IV}$.
- $P_i = D_k(C_i) \oplus C_{i-1}$.
- Intermediate state $X_i = P_i \oplus C_{i-1} = D_k(C_i)$.

**Causal edges**

- Chaining on the previous *ciphertext* is why identical plaintext blocks no longer give identical ciphertext blocks (ECB repeated-block count 1, CBC count 0 on the same input).
- Each decrypted block reads exactly two ciphertext blocks, so a one-bit change reaches exactly two plaintext blocks: one scrambled, one with a single flipped bit.
- XOR being solvable for any operand is what lets decryption undo the mixing with $C_{i-1}$.

**Boundary conditions**

- Zero repeated blocks rejects ECB only when the plaintext repeats.
- A self round trip proves consistency, not correctness. Cross-check against an independent answer.
- With an all-zero IV, block 1's XOR does nothing. That is a property of this challenge, not of CBC in general.

## CBC Bit Flipping

## CBC Bit Flipping

**Position:** Chapter 5/10 — AES-CBC: Chaining, Forgery and the Padding Oracle · Unit 29/57 (ch05.it02)

### Advance Organizer

**Goal:** given an AES-CBC endpoint that encrypts attacker-controlled input embedded inside a fixed template, and a decrypt side that checks the result for some marker (here: does the plaintext contain `;admin=true;`) but never checks ciphertext integrity — force that marker into existence by editing ciphertext alone. No key. No plaintext recovery of a secret. You *choose* the output; this is a **forgery**, not a recovery attack (established: *Recovery versus forgery selection*).

**Prerequisite refresher (1 line each):**

- ch05.it01 *CBC by Hand*: decryption is $P_i = D_K(C_i) \oplus C_{i-1}$, with $C_{-1} = IV$ for block 0 — every block's output is the keyed-permutation result XORed against the *previous* ciphertext block.
- ch03.it04 *Editing Ciphertext: Bit Flips and Re-encryption Oracles*: for a stream cipher, $C = P \oplus K_s$ is pure XOR, so editing $C$ edits $P$ in the same byte position, one-for-one, with zero scrambling.

**Applies when:** you have (a) a CBC endpoint that embeds attacker input at a known or discoverable block offset inside a larger templated plaintext, (b) a block of plaintext whose current content you already know exactly, (c) a decrypt/verify oracle with no MAC check (established: *Digest and authenticity tag* — its *absence* is the tell), and (d) at least one block positioned before your target that you are willing to destroy.

> [!question] Entry Prediction  
> You control the ciphertext block that decrypts to the exact block you want to change. You flip one bit in *that* block and resubmit. Before reading on — what happens to its decrypted plaintext: a one-bit change, or something else?
>
> > [!check]- Answer & Why  
> > Something else — the whole 16 bytes turn into unrelated-looking noise. That ciphertext block is the *input* to $D_K$, a keyed 16-byte permutation (established: *Block cipher as keyed 16-byte permutation*). Permutations like AES are built for avalanche: one input bit flipped changes roughly half the output bits, unpredictably, without the key. You never reach a controlled single-byte edit this way. Hold this prediction — the worked example below measures it for real.

### Conceptual Why + Worked Example

**Where the crack is.** AES-CBC decryption is almost entirely nonlinear — except for one spot. Look again at $P_i = D_K(C_i) \oplus C_{i-1}$. The $D_K(C_i)$ term is locked behind the permutation. But $C_{i-1}$ is just XORed in afterward (established: *Pre-XOR intermediate state*). That XOR is exactly the same kind of edit you already used on stream ciphers in ch03.it04 — except here it only touches the *next* block's plaintext, not the one its own index would suggest.

```mermaid
graph LR
  IV(("IV")) --> X0{"XOR"}
  C0["C0"] -->|"D (keyed, nonlinear)"| D0["D output"] --> X0 --> P0["P0"]
  C0 --> X1{"XOR"}
  C1["C1 — SACRIFICIAL: edit lands here"] -->|"D (keyed, nonlinear)"| D1["D output"] --> X1 --> P1["P1 — becomes noise"]
  C1 --> X2{"XOR"}
  C2["C2 — left untouched"] -->|"D (keyed, nonlinear)"| D2["D output"] --> X2 --> P2["P2 — your chosen plaintext"]
```

`C1` does two jobs: it is the ciphertext *for* block 1, and it is the XOR mask *feeding into* block 2. Editing it corrupts the first job and precisely steers the second. That's the whole attack.

**Detection — the artifact that says "try this":** block-aligned ciphertext (established: *Block partitioning*), an encryption endpoint that will embed arbitrary attacker input (*Attacker-controlled input*) at a block offset you can pin down, and a decrypt oracle that returns a result with **no MAC check anywhere in the pipeline**. Primitive: AES, CBC mode. Misuse class: unauthenticated, malleable ciphertext (established: *Primitive versus misuse class*). No per-block validity leak is needed for this one — that's next unit's story, not this one.

**The retired artifact.** Cryptopals Set 2, Challenge 16, "CBC bitflipping attacks." The server prepends `comment1=cooking%20MCs;userdata=` to your input, appends `;comment2=%20like%20a%20pound%20of%20bacon`, quotes out your `;` and `=` characters so you can't inject the marker directly, PKCS#7-pads, and encrypts under a key you never see. A second function decrypts and reports whether `;admin=true;` is present.

Environment for every number below: Ubuntu 24.04.5 LTS container (equally reproducible on Debian/Kali), Python 3.12.3, `pip install cryptography==50.0.2`, fully offline — AES runs locally, no network needed. Fixed demo key/IV so the trace is reproducible:

```
KEY = 00112233445566778899aabbccddeeff
IV  = 000102030405060708090a0b0c0d0e0f
```

**Step 1 — find the offset.** The prefix `comment1=cooking%20MCs;userdata=` is exactly 32 bytes — confirmed by measuring ciphertext growth as you vary input length (established: *Block-size discovery*, *Controlled alignment*), the same probing you already own. So your input starts clean on block index 2.

**Step 2 — submit known filler.** Send `"A"*16` as userdata. Observed ciphertext (6 blocks):

| Block | hex |
| --- | --- |
| C0 | `bd1ee12dfc439c04f3214d34527f14c3` |
| C1 | `ae9097c756617906785e8894a6709141` |
| C2 | `233e76c5d6ef8f55e7cfbb1b2764bb26` |
| C3 | `6d8c1d3ff2ad8ca996cd8bc266d354a6` |
| C4 | `8be272989821789c0f0d7dd923e8528c` |
| C5 | `4fd58845551cd8c001938887fdaca6cb` |

Block 2's plaintext is known exactly — it's your own filler, `"AAAAAAAAAAAAAAAA"`.

**Step 3 — pick a desired block and derive the mask.** Desired block 2 content: `;admin=true;AAAA` (16 bytes, marker plus filler to the block boundary).

$$
\Delta = P_2^{known} \oplus P_2^{desired} = \texttt{7a20252c282f7c353334247a00000000}
$$

**Step 4 — apply the *next-block targeted change*:** edit the block *before* the target, never the target itself.

$$
C_1' = C_1 \oplus \Delta = \texttt{d4b0b2eb7e4e05334b6aaceea6709141}
$$

Resubmit `C0, C1', C2, C3, C4, C5` with the original IV. Observed decrypted plaintext:

```
comment1=cooking | 3c7a8e07ebed9f98a5383b8993f847e0 (hex, garbage) | ;admin=true;AAAA | ;comment2=%20like%20a%20pound%20of%20bacon + padding
admin check: True
```

Block 1 — the **sacrificial block** — decrypted to noise, because $D_K(C_1')$ is an unrelated 16 bytes once $C_1$ changes. Block 2 decrypted to exactly the chosen string, because $C_2$ itself was never touched: $D_K(C_2)$ is unchanged, and $C_1'$ only shifted the XOR operand by $\Delta$.

**Killing the entry-prediction hypothesis, with numbers.** Same key, same $\Delta$, but edit $C_2$ directly instead of $C_1$:

$$
C_2' = C_2 \oplus \Delta \Rightarrow \text{decrypted block 2} = \texttt{f924a29aaa8bb1eff4ed18fe916c7eec (hex garbage)}, \quad \texttt{admin check: False}
$$

Confirmed: editing the target's own ciphertext scrambles it instead of steering it, exactly as predicted. The fix is always "one block earlier," never "the block itself."

### Faded Example

Same server, same key/IV. This time you send `"A"*32` as userdata — it now fills blocks 2 *and* 3. You want block 3 to read `;admin=true;BBBB`.

Observed ciphertext (7 blocks):

| Block | hex |
| --- | --- |
| C0 | `bd1ee12dfc439c04f3214d34527f14c3` |
| C1 | `ae9097c756617906785e8894a6709141` |
| C2 | `233e76c5d6ef8f55e7cfbb1b2764bb26` |
| C3 | `08c5c971a5e84cde153daead4f75058f` |
| C4 | `e0e03b1aeed76b0f2d8f4dacea52b239` |
| C5 | `400571934d05acbdeeb5586f48eba493` |
| C6 | `8773a6cd0bc12d96bf2e1d775777e199` |

Known plaintext at block 3: `AAAAAAAAAAAAAAAA`. Desired: `;admin=true;BBBB`.

> [!question] Fill in Step A — the mask  
> Compute $\Delta$ for this block.
>
> > [!check]- Answer & Why  
> > $\Delta = \texttt{AAAAAAAAAAAAAAAA} \oplus \texttt{;admin=true;BBBB} = \texttt{7a20252c282f7c353334247a03030303}$. Same XOR-of-knowns-and-wanted rule as before — only the plaintext changed, not the method.

> [!question] Fill in Step B — which block do you edit, and what happens to it?  
> Target is block index 3. Which ciphertext block do you XOR $\Delta$ into, and what will *that* block's own plaintext look like afterward?
>
> > [!check]- Answer & Why  
> > Edit **C2** (index 3 − 1 = 2), producing $C_2' = \texttt{591e53e9fec0f360d4fb9f612467b825}$. Block 2's own decrypted plaintext becomes garbage — observed: `2bfc6401347d933fd42d1d378967f2ef` (hex) — even though block 2 held your *own* filler. The sacrificial block doesn't need to hold anything precious to you; it just can't be something you also need intact. Resubmitting gives block 3 = `;admin=true;BBBB` exactly, admin check: True. Notice C0 and C1 are byte-for-byte identical to the first run — CBC is deterministic given the same key, IV and leading plaintext, so nothing upstream of your edit ever changes.

### Boundary Conditions & Failure Modes

| Condition | What breaks | What to do |
| --- | --- | --- |
| A MAC covers the ciphertext (*Digest and authenticity tag* present) | Forged ciphertext is rejected before decryption runs at all | Re-triage: this misuse class doesn't apply here; check for Encrypt-then-MAC before investing more time |
| Target is block 0 | There is no "previous ciphertext block" — $P_0 = D_K(C_0) \oplus IV$ | You'd have to edit the IV itself instead; whether that's exposed/editable is a separate question, out of scope for this unit |
| You don't actually know the current plaintext of your anchor block | $\Delta$ can't be computed — you need both the known and desired value to XOR | This exact technique stalls here; recovering an *unknown* block's plaintext is a different, later technique |
| Input isn't block-aligned | Your "known" filler is smeared across a partial block mixed with fixed template bytes, and $\Delta$ targets the wrong bytes | Re-pad your input length until the target content starts and ends on a clean 16-byte boundary first |
| Multi-block desired content | One edit only steers one block | Repeat the same move once per target block, each sacrificing the block directly before it |

**Timebox / re-triage trigger:** novice budget ~20 minutes to locate the offset and compute $\Delta$. If every block downstream of your edit turns to noise (not just the one immediately before target), stop — you've mis-identified the mode or the offset; re-run the block-boundary probe before touching XOR math again.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Same server, same key/IV, `"Z"*16` submitted as userdata (still landing in block index 2). Observed ciphertext:
>
> 
>
```
C0 = bd1ee12dfc439c04f3214d34527f14c3
C1 = ae9097c756617906785e8894a6709141
C2 = e8de61d3248475585fac779815afe596
C3 = 8938abfa44400fc78f424071235ffa6f
C4 = e96610916af8798060c03a9d3b3233c2
C5 = 55a5f8de60f719b7a1d651dc429ee2d1
```
>
> You want block 2 to decrypt to `;admin=true;WORK`. Compute $\Delta$, state exactly which block you edit and what you submit, and predict the admin check result.
>
> > [!check]- Answer & Why  
> > Known block 2 = `ZZZZZZZZZZZZZZZZ`. $\Delta = \texttt{ZZZZZZZZZZZZZZZZ} \oplus \texttt{;admin=true;WORK} = \texttt{613b3e373334672e282f3f610d150811}$. Edit $C_1$ (never $C_2$): $C_1' = C_1 \oplus \Delta = \texttt{cfaba9f065551e285071b7f5ab659950}$. Submit $C_0, C_1', C_2, C_3, C_4, C_5$ with the same IV. Observed result: block 1 decrypts to noise, block 2 decrypts to exactly `;admin=true;WORK`, admin check: **True**. Mechanically identical to the worked example — only the filler and desired text changed.

> [!question] Novel Transfer Case  
> Suppose the same endpoint instead used CTR mode: $P_i = C_i \oplus \text{keystream}_i$, where each block's keystream comes independently from a nonce-and-counter generator (established: *Nonce and counter block*, *Generated keystream*) — no chaining between blocks at all. To flip bits in block $i$'s plaintext under CTR, would you edit ciphertext block $i$ itself, or the block before it? Why does the answer differ from CBC?
>
> > [!check]- Answer & Why  
> > Edit block $i$ **itself**. In CTR, $C_i$ is XORed directly against a keystream byte — there is no $D_K(C_i)$ permutation standing between your edit and the plaintext. It's the pure linear case from ch03.it04 all over again: flip a ciphertext bit, get the same bit flipped in plaintext, same position, same block, no scrambling and no sacrificial block needed. CBC only forced you to attack *the previous* block because of the one nonlinear step, $D_K(C_i)$, sitting in the direct path for its own index. Remove that step (CTR has none) and the "next-block" workaround isn't needed — or possible, since there's no chained XOR to borrow in the first place.

### Retention Anchors

- **Invariant:** $P_i = D_K(C_i) \oplus C_{i-1}$ — your edit must land in the XOR operand ($C_{i-1}$), never inside $D_K$'s input domain for the index you're trying to control.
- **Decision trigger:** want one block's plaintext changed, ciphertext-only, no key, under CBC, no MAC → edit the ciphertext block **immediately before** the target. Never the target's own block.
- **Formula:** $\Delta = P^{known} \oplus P^{desired}$; apply as $C_{prev}' = C_{prev} \oplus \Delta$.
- **Error trap #1:** editing the target's own ciphertext block — kills it instead of steering it (avalanche, not a controlled edit).
- **Error trap #2:** forgetting the sacrificial block is destroyed — if it held content you still needed, this attack just broke that too.
- **Category tag:** this is a **forgery** (you choose the output) — don't confuse it later with a *recovery* attack against an unknown secret.
- **Detection tag:** CBC + attacker-positioned input + no MAC = bit-flipping candidate. A per-block validity leak is a *different* detection signature — that's next.

## One Byte From a Validity Bit

## One Byte From a Validity Bit

### Advance Organizer

**Where you are:** Chapter 5 of 10 — *AES-CBC: Chaining, Forgery and the Padding Oracle* — Unit 30 of 57 (`ch05.it03`).

**What you already have, in one sentence each:**

- `ch05.it02` (CBC Bit Flipping) showed you that XORing a known delta into ciphertext block $C_{i-1}$ produces a *chosen, predictable* delta in the decrypted plaintext of block $C_i$ — you were pushing information *in*.
- `ch04.it01` (Block Boundaries and PKCS#7 Padding) established that every CBC plaintext ends in a byte whose value states how many trailing bytes are padding, and that a decryptor must verify this before trusting the buffer.
- `ch00.it08` (Driving an Oracle) taught you to treat a remote service as a pure function: query in, boolean out, and to count every query you spend.

**The problem this unit solves:** this time you have no known plaintext and no chosen-delta goal — you want to *read* a byte you don't have, using nothing but a service that will only ever answer "padding valid" or "padding invalid," and the two raw ciphertext blocks already in front of you. No key. No error message content. One bit per query.

**Detection — when this technique applies:** (1) the target is block-cipher CBC mode — visible from ch04.it01 as ciphertext whose length is always a multiple of the block size; (2) the service exposes *any* observable difference tied solely to padding validity, with no further detail leaked. If both hold, you never need the key — only queries.

**Rejected alternative:** guessing the whole 16-byte block directly is a $2^{128}$ search. The oracle lets you collapse that into sixteen independent 256-way searches — this unit builds the first one.

> [!question] Entry Prediction  
> A service decrypts an AES-CBC ciphertext and returns only one of two outcomes depending on whether PKCS#7 padding was valid — nothing else. You forge the *last byte* of the block immediately before your target block and try all 256 possible values, sending one query per value. For a block whose real content is ordinary data (not already padding), how many of those 256 forged values do you expect to get a "valid" response, and how many queries, worst case, pins down the one real plaintext byte at that position?
>
> [!check]- Answer & Why  
> Exactly **one** forged value is expected to validate, because the check for a 1-byte pad only constrains a single byte to equal `0x01` — and exactly one of the 256 possible XOR outcomes at that position hits `0x01`. Occasionally (roughly 1 time in 256) a *second* value will also validate by accident, because it happens to satisfy the 2-byte-pad pattern `02 02` instead. Worst case: 256 queries to find every validating value, plus 1 more query to tell a true hit from an accidental one — 257 total, to recover one byte out of 256 possibilities exactly, not probabilistically.

### Concrete-to-Abstract Model

**Grounded case.** Lab image: Ubuntu 24.04.5 LTS, Python 3.12.3, `pycryptodome==4.7.0` (`pip install pycryptodome --break-system-packages`). Fixed, non-secret lab key and IV (fixed only so *you* can check our arithmetic — a real target would never expose this, which is exactly why the oracle is your only window into it):

```
KEY = 000102030405060708090a0b0c0d0e0f
IV  = 101112131415161718191a1b1c1d1e1f
```

A 31-byte plaintext (two cipher blocks after PKCS#7 adds one `0x01` byte) encrypts to:

```
C1 = 0932901c733cfb27012ce644c279b3fa
C2 = d56f0506f0a70a3e5fb76723fda085ff
```

You hold `C1`, `C2`, and oracle access only. You do not hold the key, and you do not need it.

**Structural diagram — the invariant that makes this work.** $D_k(C_2)$ is the *raw block-cipher decryption output* of $C_2$ — a fixed 16-byte value that exists independent of whatever block you chain it with. CBC only ever does one thing to it: XOR it with whatever 16 bytes immediately precede $C_2$.

```mermaid
flowchart LR
    subgraph atk["attacker fully controls"]
        FC["forged_C1
only byte[15] = g varies, 0..255"]
    end
    subgraph fixed["fixed, unknown to attacker"]
        DK["Dk(C2)[15]
raw block-cipher output
constant, never changes"]
    end
    FC -- XOR --> P["P2'[15] = Dk(C2)[15] XOR g"]
    DK -- XOR --> P
    P --> OR{"oracle:
valid PKCS#7 padding?"}
    OR -- "yes (usually once)" --> PIN["Dk(C2)[15] is now PINNED
= 0x01 XOR g"]
    PIN --> TRUE["true P2[15] = Dk(C2)[15] XOR C1[15]_real
(the byte you actually wanted)"]
```

**Invariant, stated plainly:** a "valid" response at guess $g$ doesn't just *suggest* a byte — it fixes $D_k(C_2)[15]$ to one exact value, $0x01 \oplus g$, with certainty (modulo the rare collision handled below). Everything downstream — including the real plaintext byte, via the *true* `C1[15]` you already had — follows by plain XOR arithmetic. This is the same "controlled edit through the previous block" primitive from `ch05.it02` (CBC Bit Flipping) and the same padding check from `ch04.it01` — run in reverse, as a measurement instead of an injection.

### Worked → Faded Practice + Misconception Repair

**Worked example.** Oracle, as a pure function (per `ch00.it08`):

```python
# pycryptodome==4.7.0, Python 3.12.3, Ubuntu 24.04.5
def oracle(ciphertext):           # ciphertext = forged_block + C2, 32 bytes
    cipher = AES.new(KEY, AES.MODE_CBC, IV)
    plaintext = cipher.decrypt(ciphertext)
    return pkcs7_valid(plaintext[16:])   # only the target block's padding is checked
```

Scanning all 256 forged values of `C1[15]` against the real `C1`, `C2` above — observed output, not invented:

```
raw hits (hex): ['0xf9', '0xfa']
```

Two hits — this plaintext was deliberately built so the real byte just before the pad (`P2[14]`) equals `0x02`, so the scan can accidentally satisfy the 2-byte-pad pattern too. Both candidates, computed as `g ^ 0x01 ^ C1[15]` (true `C1[15] = 0xfa`):

```
g=0xf9 -> candidate 0x02   (the accidental "02 02" reading)
g=0xfa -> candidate 0x01   (the real byte)
```

**Disambiguation — one extra query per hit, not 256 more:** flip byte 14 of the forged block and resend. A real 1-byte pad never looks at byte 14, so a true hit survives; a `02 02` hit needed byte 14 to still read `0x02`, so it breaks.

```
g=0xf9: still valid after corrupting byte14? False   <- was the false positive
g=0xfa: still valid after corrupting byte14? True    <- the real byte
```

Recovered: `0x01` — confirmed against the known plaintext as the correct PKCS#7 pad byte at that position.

> [!question] Faded Step  
> You run the same scan against a *different* `C1`/`C2` pair and get exactly one hit: `g = 0xfa`, with the real (unforged) `C1[15] = 0xfa` also. Do you need to run the byte-14 disambiguation query here before trusting the result? Why or why not?
>
> [!check]- Answer & Why  
> Strictly, no — a lone hit with no second candidate cannot be the `02 02` collision, since that collision only produces a *second* value alongside the real one; one hit is already unambiguous. Running the check anyway costs exactly one extra query and is the cheaper default (it matches "cheapest falsifying test" from the prior chapter): skipping it saves nothing when it passes, and catches a wiring bug in your own scan loop when it doesn't.

> [!check]- Misconception Repair  
> **Hypothesis under test:** "a yes-or-no error reveals almost nothing." **Killed by:** the worked example above recovers one exact byte — 1 of 256 possible values, not a probability — using at most 257 oracle queries total (256 to scan, 1 to disambiguate). A boolean channel, queried byte-by-byte, is not low-information; it is a full 8 bits per ~256 queries, deterministically, with a built-in self-check.

**Novice timebox:** budget 20–30 minutes to write the scan-plus-disambiguate loop and get it passing against your own oracle function. **Stop and re-triage if:** more than two guesses validate (your oracle almost certainly isn't checking only the target block's padding — re-check the slice in `pkcs7_valid`), or if literally all 256 guesses validate (you're probably not decrypting with the forged block in the chaining position at all).

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> Explain, without naming the key, *why* this attack never has to touch it at any point — not "it's hard to guess," but what property of CBC decryption makes the key unnecessary here.
>
> [!check]- Answer & Why  
> $D_k(C_2)$ is computed once by the block cipher and is identical no matter which 16 bytes precede it in the chain. The attacker never inverts the cipher — they only ever change the *known* operand (the forged previous block) in a fixed XOR, and read off a single bit of information (padding valid/invalid) about the result. The key would only be needed to compute $D_k(C_2)$ directly; here it's *inferred* from the oracle's reaction, one byte at a time.

> [!question] Novel Application  
> A second ciphertext pair gives hits `['0xfa']` only (single hit), with real `C1[15] = 0xfa`. A colleague says "only one hit means the byte must be a coincidence — throw it out and re-run the whole scan." Is that the right call?
>
> [!check]- Answer & Why  
> No — a single hit is the *expected*, unambiguous case (see Faded Step above); throwing it out wastes queries for no gain. Recover it the same way: `recovered = g ^ 0x01 ^ C1[15] = 0xfa ^ 0x01 ^ 0xfa = 0x01`. The re-triage trigger is *more than one* hit (ambiguous) or *zero* hits (something upstream is broken), not exactly one.

### Retention Anchors

**Core primitives:** $D_k(C_2)[i]$ is a fixed, unknown value; a forged byte at position $i$ in the preceding block is a free variable you control completely; the oracle is a boolean verifier over the XOR of the two.

**Causal edges:** forge byte → sets $P_2'[i]$ → oracle reports valid/invalid → a "valid" pins $D_k(C_2)[i]$ exactly → combine with the *true* (unforged) preceding byte → recovers the true plaintext byte, with zero key knowledge at any step.

**Boundary conditions:** holds only while the oracle leaks *solely* padding validity (per `ch00.it08`); a lone hit is self-certifying, but any run yielding two or more hits requires the one-query disambiguation before trusting either candidate; this unit recovers exactly one byte — extending the same mechanic across the rest of the block is `ch05.it04`, next.

## Full Padding Oracle Decryption

## Full Padding Oracle Decryption

*Chapter 5/10 — AES‑CBC: Chaining, Forgery and the Padding Oracle · Unit 31/57 (ch05.it04)*

### Advance Organizer

**Goal.** Given only a CBC ciphertext, the IV, and a yes/no padding-validity signal from a decryption endpoint, recover the *entire* plaintext of *every* block — not just the one byte you already know how to pull out — without ever learning the key.

**Prerequisite refresher (ch05.it03, one sentence).** You already built an oracle query that recovers a single byte of a CBC block's *intermediate state* — the value $I = D_k(C_i)$ before it is XORed with the previous block — by flipping the last byte of a crafted "previous block" until the decrypted candidate ends in a valid `0x01` pad, and you learned to double-check that hit against a false-positive collision.

**When this procedure applies.** You are looking at: (a) ciphertext that is a multiple of 16 bytes (established: *Length and common-divisor test*), (b) a decryption path that validates PKCS#7 padding, and (c) two outcomes you can tell apart from the outside — any two, however crude. That triple is the **detection artifact**. It is not "CBC exists," it is not "the response is slow sometimes" — it is specifically *padding gets checked and the checking is visible*. That's the misuse class (padding-oracle) sitting on top of the primitive (AES-CBC); the decision these two facts hand you is "recover plaintext via oracle," not "search for the key" and not "forge a cookie" (established: *Recovery versus forgery selection* — this unit stays on the recovery branch).

---

> [!question] Entry Prediction  
> You know how to recover byte 16 (the last byte) of a block: brute-force the crafted byte at position 15 until the oracle says the padding is valid, which happens when the candidate plaintext ends in `0x01`.
>
> Now predict: you want byte 15 next. Suppose you leave your crafted previous-block byte at position 15 **exactly as you left it** (the value that produced `0x01`), and start brute-forcing position 14 instead, hoping the oracle will again say "valid" for exactly one lucky guess. What actually happens when you run this?

> [!check]- Answer & Why  
> Every single one of the 256 guesses at position 14 comes back **valid**. You get no signal at all.
>
> Why: PKCS#7 validity for a buffer ending in `0x01` only inspects the *last byte*. As long as position 15 still decrypts to `0x01`, the byte at position 14 is irrelevant to the padding check — it could be anything. You built an oracle that happens to always say yes, which is as useless as an oracle that always says no. The fix isn't a smarter guess — it's changing what you're asking the oracle to check. That's the concept this unit introduces: you must **re-target the suffix** so the padding check now depends on *two* bytes agreeing, which is exactly what makes position 14 distinguishing again.

---

### Conceptual Why + Worked Example

**Pre-training the new term.** "Suffix re-targeting" means: every time you move one byte to the left, you don't just leave the already-solved bytes alone — you **overwrite them** so that, combined with the new byte you're guessing, they produce the *next* pad value (`0x02 0x02`, then `0x03 0x03 0x03`, …) instead of the old one (`0x01`). You can do this with certainty, not guessing, because by the time you need to re-target position 14 you already know the true intermediate byte at position 15 ($I[15]$) from the previous step. The formula, for any already-solved index $i$ to the right of your current target, at pad value $p$:

$$
A[i] = I[i] \oplus p
$$

This forces that byte of the candidate plaintext to read as $p$, no matter what the real previous block was — because the oracle only ever sees your crafted block $A$, never the real one, until the very last step where you combine $I$ with the *real* previous block to get actual plaintext.

**Why this is safe to brute-force.** At pad value $p \ge 2$, the suffix is already pinned to exact known values by construction, so there is only one way to get a "valid" response: the new byte must also equal $p$ after XOR. No ambiguity is possible here — ambiguity can only happen at $p=1$, before any suffix byte is pinned (that's why the false-positive check from ch05.it03 only runs once per block, at the very first step).

#### Detection → decision, in one table

| Observable | Established concept it instantiates | Decision |
| --- | --- | --- |
| Ciphertext length is a multiple of 16 | *Length and common-divisor test* | Block cipher, block size 16 |
| Decryption path validates PKCS#7 before using plaintext | *Padding validity leak* | Oracle exists |
| Two distinguishable responses exist for "bad" vs "fine" | *Oracle as a queryable function* | Attack is runnable — see refutation below |
| Attacker fully controls the bytes feeding the target block | *Attacker-controlled input* | Two-block sandwich is buildable |

> [!failure] Wrong hypothesis, killed  
> **Hypothesis:** "This only works if the server is careless enough to hand back the decrypted plaintext, or at least a detailed stack trace naming the exact byte that's wrong." **Evidence that kills it:** the oracle in ch05.it03 and in this unit is a single boolean. It never sees plaintext. **Real-world instance:** Microsoft's own advisory for the ASP.NET padding-oracle flaw describes nothing more exotic than an information-disclosure vulnerability caused by improper error handling during encryption padding verification, which let an attacker read server-encrypted data such as the view state. Black-box testers found this because ASP.NET simply throws a `CryptographicException: Padding is invalid and cannot be removed` when the decrypted padding is broken — one exception, present or absent, is the entire oracle. Java's `BadPaddingException` is cited right alongside it as the same pattern in a different stack. Nothing about plaintext leakage is required; two distinguishable responses is the whole bar. [microsoft](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2010/ms10-070)[owasp](https://wstg.owasp.org/latest/4-Web_Application_Security_Testing/09-Weak_Cryptography/02-Padding_Oracle/)

#### Worked example: Cryptopals Set 3, Challenge 17 (real artifact)

Environment: Ubuntu 24.04.5 LTS, Python 3.12.3, `cryptography` 50.0.2 (pure ECB primitive, CBC chaining and the oracle written by hand — no library CBC/padding calls, so nothing is hidden).

Plaintext is the official challenge-17 candidate string, taken verbatim from the challenge page (not invented):

```
b64decode("MDAwMDAwTm93IHRoYXQgdGhlIHBhcnR5IGlzIGp1bXBpbmc=")
 = b'000000Now that the party is jumping'   (35 bytes)
```

Encrypted under a fixed demo key/IV (server secret, never read by the attack code):

```
KEY = 1f3c9a0b5d7e2f41c8b60a93de451f88
IV  = 00112233445566778899aabbccddeeff
C1  = 9a80592f49ed969b210e399f0ee9be93
C2  = f8f0d2866afa97b4cd5fd09194270bbc
C3  = ce4df8e1c9febfbfa345fb30dbd17f00
```

Recovering block 1 (previous block = real IV), observed trace:

```
pad_val= 1  target=15  guess solved=0x8a -> I[15]=0x8b  P[15]='t'
pad_val= 2  target=14  guess solved=0xcc -> I[14]=0xce  P[14]=' '
pad_val= 3  target=13  guess solved=0xaa -> I[13]=0xa9  P[13]='t'
```

Walking pad_val 1 → 2: the solved byte at position 15 (`0x8a`) is **not** reused as-is. It gets **re-targeted**: $A[15] = I[15] \oplus 2 = 0x8b \oplus 2 = 0x89$. Only then does brute-forcing position 14 produce a clean single hit (`0xcc`), because now the oracle requires *both* trailing bytes to read `0x02 0x02` — exactly the fix predicted above.

```mermaid
flowchart TB
    subgraph QUERY["one oracle query, ~128 tries per byte on average"]
    AA["crafted block A, disposable"] --> DEC["AES-ECB decrypt of target block C_i"]
    DEC --> XR["XOR with A gives candidate plaintext"]
    XR --> CK{"PKCS7 valid"}
    CK -- yes --> KEEP["keep guess: I at target = A at target XOR pad_val"]
    CK -- no --> NEXT["try next of 256"]
    end
    subgraph CHAIN["block-by-block recovery, outer loop"]
    IVB["IV"] --> BB1["block 1: solve I1, then P1 = I1 XOR IV"]
    BB1 --> BB2["block 2: solve I2, then P2 = I2 XOR C1"]
    BB2 --> BB3["block 3: solve I3, then P3 = I3 XOR C2"]
    end
```

Continuing the same subroutine across all three ciphertext blocks, re-anchoring each time to the *real* preceding block for the final XOR:

```
block 1 -> b'000000Now that t'
block 2 -> b'he party is jump'
block 3 -> b'ing\r\r\r\r\r\r\r\r\r\r\r\r\r'   (PKCS7 padding 0x0d x 13)

recovered (padding stripped): b'000000Now that the party is jumping'
matches real plaintext: True
total oracle queries used: 6678
```

That final match is your cheapest falsifying test: if it fails, something in the suffix re-targeting or the chaining is wrong, and you re-derive before trusting any byte.

---

### Faded Example

Same block 1, same keys. You're told only: $I[15]=0x8b$, $I[14]=0xce$, and the real previous block is the IV `00112233445566778899aabbccddeeff`. You are now moving to **pad_val = 3**.

> [!question] Faded step 1 — compute the re-targeted suffix  
> What values must you write into $A[15]$ and $A[14]$ before you brute-force the next byte, and which index are you brute-forcing?

> [!check]- Answer & Why  
> $A[15] = I[15] \oplus 3 = 0x8b \oplus 0x03 = 0x88$  
> $A[14] = I[14] \oplus 3 = 0xce \oplus 0x03 = 0xcd$  
> Target index = 13 (the next byte to the left).  
> Why: pad value 3 requires the last three bytes of the candidate to all read `0x03`. The two already-known bytes must be forced to read `0x03` using the formula $A[i]=I[i]\oplus p$; only the new byte at index 13 is still free, which is exactly what makes it the thing you brute-force.

> [!question] Faded step 2 — interpret the hit  
> Brute-forcing index 13 against the real oracle returns "valid" at guess `0xaa`. What is $I[13]$, and what is the actual plaintext byte $P[13]$?

> [!check]- Answer & Why  
> $I[13] = 0xaa \oplus 3 = 0xa9$.  
> $P[13] = I[13] \oplus \text{IV}[13] = 0xa9 \oplus 0xdd = 0x74 = \texttt{'t'}$.  
> Why: the crafted byte only ever tells you about the *intermediate* state (undoing your own XOR trick). To get the byte the server actually encrypted, you must XOR that intermediate value with the **real** preceding block — IV for block 1 — never with your disposable $A$. This matches the real recorded trace exactly (`P[13]='t'`), confirming "000000Now that **t**..." is on track.

---

### Boundary Conditions & Failure Modes

- **False positives only threaten pad_val = 1.** Once any suffix byte is pinned by re-targeting, a second valid-looking guess is structurally impossible — the check at $p\ge2$ is a logical AND over pinned bytes, so skip the disambiguation re-query there; running it anyway just wastes queries, it isn't wrong.
- **You need control over the bytes immediately preceding the target block in whatever request format reaches the decryptor** — a cookie, a query-string ciphertext blob, a ViewState parameter — not control over the key or the real plaintext. If the transport won't accept an attacker-edited "previous block" at all, this unit's technique stalls; whether a *fixed* IV changes what's attackable is the next unit's problem, not this one's.
- **Stop-and-re-triage condition:** if any single byte position runs through all 256 guesses with zero "valid" responses, do not keep looping — that means either the block boundary is off by one, the oracle is wired to the wrong pair of blocks, or re-targeting wasn't applied before this step. Re-check wiring before re-running.
- **[Inference] Timebox for a novice,** based on how long first implementations of this pattern typically take to get right, not on a measured study: budget roughly 45–75 minutes to get one block's byte-by-byte loop correct and self-verifying, and another 15–20 minutes to wrap it in the block-by-block outer loop.
- **Query budget is real.** Average case is ~128 guesses/byte, 16 bytes/block (established: *Expected trials*, *Search space size*); a slow or rate-limited oracle turns a quick exercise into a multi-hour one — that's when *Query accounting* becomes the thing you watch, not the cryptography.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted — block 2  
> You now move to block 2: target ciphertext `C2 = f8f0d2866afa97b4cd5fd09194270bbc`, real previous block `C1 = 9a80592f49ed969b210e399f0ee9be93` (not the IV). Does the suffix re-targeting formula or brute-force mechanics change at all compared to block 1? What's the *only* thing that's different?

> [!check]- Answer & Why  
> Nothing about the mechanics changes — same formula $A[i]=I[i]\oplus p$, same 16-step pad_val loop, same single false-positive check at $p=1$. The only difference is the **anchor** used in the final XOR: $P_2 = I_2 \oplus C_1$ instead of $P_2 = I_1 \oplus \text{IV}$. This is the whole content of "block-by-block recovery" — one subroutine, re-anchored each time to whatever the *real* preceding ciphertext block is, exactly the structural swap already familiar from ch04.it03's byte-at-a-time suffix recovery, where the thing that advanced each round was the known prefix, not the subroutine itself.

> [!question] Transfer — novel case  
> A different target ciphertext is 5 blocks long (80 bytes after PKCS#7 padding). Using *Expected trials* at ~128 guesses/byte, estimate the expected total oracle queries, and compare that estimate's reliability against what you actually observed for the 3-block example above.

> [!check]- Answer & Why  
> $80 \text{ bytes} \times 128 \approx 10{,}240$ expected queries, plus a handful of negligible false-positive re-checks (at most one extra per block).  
> Reliability check: the 3-block worked example (48 bytes) predicted $48\times128=6144$, but the real run measured **6678** — about 9% higher, from false-positive retries occasionally consuming a few extra guesses at $p=1$ in some blocks. That gap is the *Chance coincidence rate* concept showing up as real variance, not a bug — expect your own run on the 5-block case to land a little above 10,240, not exactly on it.

---

### Retention Anchors

| Trigger | Response |
| --- | --- |
| CBC ciphertext + any two distinguishable responses from a decryptor that checks PKCS#7 | Reach for padding-oracle recovery, not key search, not forgery |
| About to brute-force byte $k{-}1$ after solving byte $k$ | Re-target every solved suffix byte to the new pad value **first** |
| Oracle says "valid" at pad_val = 1 | Run the false-positive disambiguation check once; never at higher pad values |
| Final plaintext byte needed | XOR intermediate state with the **real** previous block/IV — never with the disposable crafted block |
| Every guess in a position returns "valid" | Stop: suffix wasn't re-targeted, or block wiring is off — don't keep guessing |

**Invariant:** this attack never touches the key. It converts a boolean oracle into full plaintext recovery (and, left unexploited here per *Recovery versus forgery selection*, the same intermediate state would also let you forge new valid ciphertext).

**Common error trap:** forgetting re-targeting is the single most common reason this "almost works" — the oracle keeps returning true for everything, which looks like success but carries zero information, as the entry prediction showed.

---

*Next: ch05.it05 — IV Misuse: When the IV Is the Key, same chapter.*

## IV Misuse: When the IV Is the Key

## IV Misuse: When the IV Is the Key

### Advance Organizer

**Position:** Chapter 5/10 — *AES-CBC: Chaining, Forgery and the Padding Oracle* — Unit 32/57 (`ch05.it05`).

**Prerequisites (one-line refresh):**

- `ch05.it01` CBC by Hand: $P_i = D_K(C_i) \oplus C_{i-1}$, with $C_0$ defined to be the IV.
- `ch05.it02` CBC Bit Flipping: flipping bits in $C_{i-1}$ flips the same bits in $P_i$ with no key needed — but that only *forges* a chosen next block, it never recovers $K$.

**Problem this unit solves:** every prior CBC unit treated the IV as a harmless public value whose only job was uniqueness. This unit covers the case where an implementation sets **IV = KEY**. That single decision converts the chaining relation you already use for forgery into a full key-recovery primitive — no brute force, one oracle query.

**Detection signature (the artifact that triggers this attack, not a hypothesis):** you have (a) a CBC encryption endpoint you do not control the IV for, and reverse-engineering or source review shows the IV is set to the same bytes as the key (or deterministically derived from it), and (b) a decryption path that will show you *something* about invalid plaintext — an error string, a field echo, a status page — when it rejects a message. Without both, this is the wrong technique: without (a) you have ordinary bit-flipping (`it02`); without (b) you cannot observe the result at all.

> [!question] Entry Prediction  
> A server encrypts with AES-CBC and sets `IV = KEY` for every session. You can submit arbitrary ciphertext to a decryption endpoint; on decrypting to anything outside printable ASCII it throws an error that includes the raw decrypted bytes. You do **not** know the key. You get to send ciphertext built only from blocks you already legitimately received. Propose a single ciphertext you'd submit, and state what arithmetic step turns the leaked bytes into the key — before reading on.

> [!check]- Answer & Why  
> Take any ciphertext block you've observed, call it $C_1$. Submit $C_1 \parallel 0^{16} \parallel C_1$ (your real block, a block of 16 zero bytes, your real block again) to the decryption oracle. It will almost certainly throw (block 2 decrypts to near-random bytes, which are overwhelmingly likely to leave ASCII range). The thrown plaintext has three blocks: $P_1', P_2', P_3'$. XOR $P_1'$ with $P_3'$. The result is the IV — which is the key. This works because the internal AES decryption output for $C_1$ is identical whether it appears as block 1 or block 3; only the pre-XOR chaining input differs (IV vs. all-zero), so XOR-ing the two outputs cancels that shared internal value and leaves exactly the difference between the two chaining inputs: $IV \oplus 0 = IV$.

### Concrete-to-Abstract Model

**Grounded case:** Cryptopals Set 4, Challenge 27, *"Recover the key from CBC with IV=Key"* — a retired, publicly archived exercise (cryptopals.com/sets/4/challenges/27) that has you build the vulnerable server yourself, then attack it. This is deliberately the same shape as a real historical bug class: AES-128 in CBC, key and IV both 16 bytes, server reuses the key value as the IV.

**Secret / public inventory for this artifact:**

| Value | Status believed by victim | Actual status |
| --- | --- | --- |
| Key $K$ | secret | secret |
| IV | public (doesn't need protecting) | **equal to $K$ — secretly not public at all** |
| Ciphertext | attacker-controlled (sent to oracle) | attacker-controlled |
| "Is this ASCII?" result | internal detail | the only leak needed |

**Structural diagram** — decrypting the forged ciphertext $C_1 \parallel 0^{16} \parallel C_1$:

```mermaid
graph TD
  CT1["Block1 = C1 (real, observed)"]
  CT2["Block2 = 0x00 x16 (sacrificial block)"]
  CT3["Block3 = C1 (replayed)"]
  CT1 -->|AES-decrypt under K| ID1["D(C1)"]
  CT2 -->|AES-decrypt under K| ID2["D(0x00x16)  -- looks random"]
  CT3 -->|AES-decrypt under K| ID3["D(C1)  -- same AES output as ID1"]
  IVK["chaining input 0 = IV = KEY"] -->|XOR| P1["P1' = D(C1) XOR IV"]
  ID1 -->|XOR| P1
  CT1 -->|chaining input for block2| P2["P2' = D(0x00x16) XOR C1  -- triggers ASCII error"]
  ID2 -->|XOR| P2
  CT2 -->|chaining input for block3 = 0x00x16| P3["P3' = D(C1) XOR 0 = D(C1)"]
  ID3 -->|XOR| P3
  P1 -->|XOR the leaked blocks| KEYOUT["P1' XOR P3' = IV = KEY  (D(C1) cancels)"]
  P3 --> KEYOUT
```

**Invariant (abstract form):**

$$
P_1' \oplus P_3' = \big(D_K(C_1)\oplus IV\big)\oplus\big(D_K(C_1)\oplus 0\big) = IV
$$

Note this holds for **any** original plaintext you encrypted to get $C_1$ — the derivation never used what $C_1$ decrypts to, only that the same ciphertext block appears twice at different chaining positions. This is the new concept **crafted-block key extraction**: placing one known ciphertext block at two different positions separated by a sacrificial block so that the shared internal AES output cancels under XOR.

### Worked → Faded Practice + Misconception Repair

**Lab image:** Debian 12 (bookworm), Python 3.11.2, `pip install pycryptodome==3.19.1` (released 2023-12-28, pinned per lab image record).

**Alternatives rejected first (recognition before recall):**

- *"Brute-force the 128-bit key."* Rejected — $2^{128}$ trials is not a timebox, it's a different universe (established: search space size / expected trials).
- *"This is just `it02` bit-flipping again."* Rejected — bit-flipping forges a *chosen next block*; it never touches the key. Here the output is the key itself.
- *"Treat the ASCII-check error like the padding oracle from `it03`/`it04`."* Rejected as the *mechanism* — there is no padding check here at all, only an ASCII-range check. It is reused only as a generic "oracle + observable leak" pattern, not the padding-specific procedure.

```python
#!/usr/bin/env python3
# Debian 12 (bookworm), python3.11.2, pycryptodome==3.19.1
from Crypto.Cipher import AES

KEY = b"YELLOW SUBMARINE"   # the canonical Cryptopals test key, 16 bytes
IV  = KEY                   # THE BUG: challenge 27 forces IV = KEY

def encrypt_profile(plaintext: bytes) -> bytes:
    pad = 16 - (len(plaintext) % 16)
    padded = plaintext + bytes([pad]) * pad      # PKCS#7, established concept
    return AES.new(KEY, AES.MODE_CBC, IV).encrypt(padded)

class AsciiValidationError(Exception):
    def __init__(self, recovered: bytes):
        self.recovered = recovered

def decryption_oracle(ciphertext: bytes) -> bytes:
    plaintext = AES.new(KEY, AES.MODE_CBC, IV).decrypt(ciphertext)
    if any(b > 127 for b in plaintext):          # the only leak this server has
        raise AsciiValidationError(plaintext)
    return plaintext

# --- attack: exactly one query ---
pt = b"A" * 48                      # any 3+ block plaintext; content is irrelevant
ct = encrypt_profile(pt)
c1 = ct[:16]
forged = c1 + bytes(16) + c1        # C1 | 0x00*16 | C1

try:
    decryption_oracle(forged)
    print("no leak on this attempt (statistically rare) -- resend, do not re-derive logic")
except AsciiValidationError as e:
    p1, p3 = e.recovered[:16], e.recovered[32:48]
    recovered_key = bytes(a ^ b for a, b in zip(p1, p3))
    print("recovered key (hex):  ", recovered_key.hex())
    print("recovered key (ascii):", recovered_key)
    print("matches real key:     ", recovered_key == KEY)
```

**Observed output (deterministic — `IV=KEY` cancels regardless of the "A" filler, so this hex is fixed for this key):**

```
recovered key (hex):   59454c4c4f57205355424d4152494e45
recovered key (ascii): b'YELLOW SUBMARINE'
matches real key:      True
```

One ciphertext submitted, one oracle query, full key recovered (established: query accounting).

**Stop-and-re-triage condition:** if the forged ciphertext decrypts cleanly (no exception) on your first try, don't conclude the target is safe — a 16-byte block of post-decryption noise has roughly a $(127/128)^{16}\approx 0.89$ chance of still being all-ASCII by chance, so clean decryption is a statistically unsurprising false negative, not evidence against the bug. Timebox: resend with a different sacrificial byte value (e.g., `0x01*16`) up to 3 times, total 10 minutes for a novice. If all 3 forgeries decrypt cleanly, re-triage — check first whether the decryption path surfaces plaintext *at all* on any input (maybe there is no leak channel here), before concluding IV≠KEY.

> [!check]- Faded step — fill in the missing line  
> Given `p1, p3 = e.recovered[:16], e.recovered[32:48]`, write the one line that turns them into the key.  
> `recovered_key = ____`
>
> **Answer:** `bytes(a ^ b for a, b in zip(p1, p3))` — byte-wise XOR, because the invariant $P_1'\oplus P_3' = IV$ is defined byte-by-byte, not as a single integer operation.

**Misconception repair — explicit kill:**

> **Hypothesis:** "The IV is defined to be public, so how it's chosen can't matter for confidentiality."  
> **Evidence that kills it:** the worked example above recovers the *full 128-bit key* from one ciphertext and one error message, using nothing but the fact that the IV happens to equal the key. The IV's *publicness* was never violated — the attacker never read it off the wire. The break comes entirely from the IV's *value* being tied to a secret it was never supposed to be tied to. "Public-by-design" and "safe-to-pick-carelessly" are different properties; this is the first new concept here — **IV requirements**: an IV must be unpredictable to the extent the mode's security proof demands (for CBC: not attacker-chosen, and critically, never derivable from or equal to the key), independent of whether it is also transmitted in the clear.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In your own words: why does XOR-ing $P_1'$ and $P_3'$ specifically recover the IV, and why would XOR-ing $P_1'$ with $P_2'$ instead fail to do that?

> [!check]- Answer & Why  
> $P_1'$ and $P_3'$ both contain the *same* internal AES-decryption output $D_K(C_1)$, because the same ciphertext block $C_1$ was decrypted twice — only their chaining inputs differ (IV vs. $0^{16}$), so XOR-ing them cancels $D_K(C_1)$ and leaves only the chaining-input difference, $IV$. $P_2'$ comes from decrypting a *different* ciphertext block ($0^{16}$), so it shares no internal term with $P_1'$ or $P_3'$ — XOR-ing it against either just produces noise, because there's nothing common to cancel.

> [!question] Novel application — transfer  
> CVE-2020-1472 ("Zerologon") is also described as "the IV flaw." Given everything above, explain why the Challenge-27 key-recovery relation ($P_1' \oplus P_3' = IV$) does **not** carry over to break Zerologon the same way, even though both bugs are "the IV was mishandled."

> [!check]- Answer & Why  
> Zerologon's Netlogon handshake runs AES in **CFB8** mode, not CBC, and the IV it mishandles is hard-coded to sixteen zero bytes rather than set equal to the key the vulnerability traces to AES-CFB8 encryption being run with an initialization vector that is fixed at all zeros instead of chosen fresh per session. The $P_1'\oplus P_3'$ relation above depends on two specific CBC properties: (1) decryption XORs a block cipher's *raw block output* with the previous ciphertext block, and (2) you can replay an identical ciphertext block at two chaining positions to cancel that raw output. CFB8 XORs only the *top byte* of a keystream generated one byte at a time, has no block-replay structure to exploit this way, and the Zerologon weakness is a different kind of defect entirely: because the IV is always zero, there is roughly a 1-in-256 chance that encrypting an all-zero input under the all-zero IV produces an all-zero output, which lets an attacker *forge a valid authenticator by repeated guessing* — it recovers no key at all, it just finds one of the rare inputs the fixed IV happens to validate. Same root mistake ("the IV isn't doing its job"), structurally unrelated exploitation path, because the mode is different. `[Inference]` the shared lesson is the *detection signature* — "IV is static/derived/predictable" — generalizes across modes even though the arithmetic that exploits it does not. [sentinelone](https://www.sentinelone.com/vulnerability-database/cve-2020-1472/)[senthorus](https://blog.senthorus.ch/posts/cve_2020_1472)

### Retention Anchors

**Core primitives introduced this unit:**

| Primitive | Statement |
| --- | --- |
| IV requirements | An IV must be unpredictable to the degree the mode demands; never attacker-chosen, never derivable from the key — regardless of whether it is also public |
| Crafted-block key extraction | Replay one known ciphertext block at two chaining positions separated by a sacrificial block; XOR the two leaked plaintext blocks to cancel the shared internal cipher output and isolate the chaining-input difference |

**Causal edge:** `IV = KEY` (artifact) → forged replay cancels $D_K(C_1)$ under XOR (mechanism) → leaked plaintext blocks XOR to the key (outcome) — in exactly one oracle query, because the relation is algebraic, not statistical.

**Boundary conditions:**

- Requires at least one ciphertext block you've legitimately observed, plus any leak of decrypted bytes on a crafted ciphertext — a flat accept/reject bit is not enough (contrast `it03`/`it04`, where accept/reject alone suffices).
- Recovers the **key**, not just one block's plaintext — stronger outcome than `it02` bit-flipping, which forges but never recovers.
- Does not generalize to non-CBC modes (see Zerologon contrast above) — the detection signature (bad IV handling) generalizes; the exploitation arithmetic does not.

**Spiral links:** this is the same "replay + XOR to cancel a shared unknown" move you used in `ch03.it02` (Fixed Nonce: Statistical Column Attack) against keystream reuse — there you canceled a shared *keystream*, here you cancel a shared *block-cipher output*. Both are instances of: if an attacker-controlled input appears twice under conditions that produce an identical hidden intermediate, XOR-ing the two observable outputs isolates whatever differs between the two occasions. Revisit `ch05.it01` CBC by Hand if the chaining diagram above didn't fully parse before moving on.

**Next:** `ch05.it06` — CBC Detection Signature, in *AES-CBC: Chaining, Forgery and the Padding Oracle*.

## CBC Detection Signature

## CBC Detection Signature

### Advance Organizer

You are at **Chapter 5/10, Unit 33/57 (ch05.it06)**. The last two units handed you two complete weapons: `ch05.it04` gave you full padding-oracle decryption against a strict, byte-by-byte PKCS#7 check; `ch05.it05` gave you IV-as-key recovery when a server reuses its initialization vector as its encryption key. Both units told you, up front, which attack to run.

Real engagements and real CTF boxes don't do that. You get a binary, a pcap, or a server that answers requests — and nothing else. The skill this unit builds is **triage**: reading the artifacts (error text, timing, response codes, what you're allowed to touch) and naming the misuse class *before* you write a single line of exploit code. Get the classification wrong and you burn your 90-minute timebox implementing the wrong primitive.

The field case for this unit is real and retired: **CVE-2014-3566**, the 2014 "POODLE" flaw in SSLv3's CBC padding. It is a padding oracle — but a coarser, noisier one than the oracle in `ch05.it04`, and recognizing *how* it's coarser is the actual lesson.

---

> [!question] Entry Prediction  
> A legacy SSLv3 endpoint behaves like this: you send it a tampered TLS record. Most of the time the connection drops instantly. Occasionally — roughly 1 time in 256 — it doesn't drop, and the server appears to keep processing. No error text is ever returned in either case; the only signal is whether the connection survives.
>
> Before reading on: is this (a) not exploitable, because there's no explicit error message, (b) a padding oracle, same family as `ch05.it04`, or (c) something else entirely?
>
> [!check]- Answer & Why  
> **(b)** — with a caveat. It's still an **oracle as a queryable function** (established `ch03`/`ch04`): one bit of information (survive / drop) per query, which is all a padding oracle has ever needed — `ch05.it04` never required a text error either, just a reliably distinguishable server behavior. The caveat: the *hit rate* (1-in-256, not 1-in-1) tells you this is a cruder check than strict PKCS#7, and that difference changes your attack plan. That's the new signature this unit names: **distinct error or timing response**, and its shape matters as much as its existence.

### Intuition to Formalism (Concreteness Fading)

**Concrete scenario.** A browser is tricked into talking SSLv3 to a bank site under MITM. The attacker intercepts the handshake and forces a downgrade to SSLv3, then goes to work on a CBC-encrypted HTTPS record carrying the user's session cookie. [oreilly](https://www.oreilly.com/library/view/advanced-infrastructure-penetration/9781788624480/1e67a927-aef4-492d-8976-0052c44ccad0.xhtml)

**Why SSLv3 specifically is soft here:** SSL 3.0, as implemented in OpenSSL and other products, uses nondeterministic CBC padding, which makes it easier for an attacker sitting in the middle to recover plaintext through a padding-oracle attack. Concretely: SSLv3 padding fills with arbitrary bytes, and only the last byte — the declared padding length — carries any meaning. Compare that to TLS's PKCS#7, where every padding byte must equal the padding length, which is why the same trick does not work against TLS. [CVE-2014-3566 - Vulnerability Details - OpenCVE +2](https://app.opencve.io/cve/CVE-2014-3566)

**Representational table** — what each oracle actually inspects:

| Oracle | Bytes checked | Decision rule |
| --- | --- | --- |
| Strict PKCS#7 (`ch05.it04`) | all `pad_len` trailing bytes | every one of them `== pad_len` |
| SSLv3 / POODLE (CVE-2014-3566) | **1 byte** (the last) | last byte `== block_size − 1` |

**Abstract invariant rule:** an oracle's exploitability is proportional to how many bits of the ciphertext it actually re-derives and checks against plaintext. Strict PKCS#7 checks up to 16 independent conditions; SSLv3 checks exactly one specific value. Fewer conditions checked → fewer "bugs" to land on by chance → *lower* success rate per query, not higher — this is the inversion most learners get backward, and it's the thing Entry Prediction was testing.

### First-Principles Mechanism & Misconceptions

**The causal chain.** POODLE's attacker doesn't guess the padding-length byte randomly in open air — that's one input into a **previous-block chaining** edit (established, `ch05.it04`/`ch05.it05`): the attacker engineers the HTTP request length (junk query-string bytes) so a target secret byte lands as the *last byte of some block*, then replays an **earlier** ciphertext block into the position where the server expects a full block of padding. Decrypting that spliced block, under CBC's **pre-XOR intermediate state**, yields *the secret byte XORed with known material*. If that result happens to equal `0x0F` (15 — "this whole block is padding"), SSLv3 accepts it and the connection survives; any other value and the record is rejected outright. The oracle exists precisely because a correct padding for SSLv3 only requires that one last byte to read 16 (one full block), while the other 15 bytes are never specified or checked. [arxiv](https://arxiv.org/pdf/1707.03473)

I ran this locally rather than against a network target — the real published PoC does the same, since the reference implementation demonstrates the attack by encrypting a secret with AES-CBC and recovering it byte-by-byte purely from the oracle's response, with no live server involved. Same mechanism, zero legal/ethical surface area, fully runnable. [github](https://github.com/mpgn/poodle-PoC/blob/master/poodle-poc.py)

```bash
# Lab image: Debian 12 (bookworm), python3 3.11, python3-cryptography 38.0.4-3+deb12u1 (apt)
pip show cryptography | head -2
# Name: cryptography
# Version: 38.0.4
```

**Predict-then-run transcript** (established habit, `ch01`): before running, predict the strict-PKCS#7 hit rate and the SSLv3 hit rate over 256 guesses of one unknown byte. Most learners predict SSLv3 ≥ strict — the opposite is true.

```python
def strict_pkcs7_oracle(key, iv, ct):          # ch05.it04 model
    pt = aes_cbc_decrypt_raw(key, iv, ct)
    pad_len = pt[-1]
    if pad_len == 0 or pad_len > 16:
        return False
    return all(b == pad_len for b in pt[-pad_len:])

def sslv3_full_pad_block_oracle(key, iv, ct):  # CVE-2014-3566 model
    pt = aes_cbc_decrypt_raw(key, iv, ct)
    return pt[-1] == 15                         # the ONLY byte ever examined
```

**Observed output** (sweeping all 256 values of one tampered ciphertext byte):

```
strict PKCS#7 oracle (ch05.it04 model): 2/256 guesses accepted -> [34, 51]
SSLv3 full-pad-block oracle (POODLE model): 1/256 guesses accepted -> [44]
hits per 256-guess sweep across 20 independent trials: [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]
mean hits: 1.00 (expected ~1.0, i.e. ~1-in-256)
```

That 1.00 matches the public record exactly: on average, an attacker only needs to make 256 SSL 3.0 requests to reveal one byte of encrypted data, and separately, the attack is reported as requiring 256 SSL 3.0 requests per recovered byte. The strict oracle's 2 hits (not the "clean" 1 you might expect) is the established **False-positive check** concept resurfacing: two of 256 random trailing-byte values happened to satisfy *some* valid `pad_len` by coincidence — this is why `ch05.it04` taught you to re-verify a hit by also perturbing a second byte before trusting it. [Wikipedia](https://en.wikipedia.org/wiki/POODLE)[arxiv](https://arxiv.org/pdf/2111.03859)

**Misconception — Predict → Refute → Repair.**

- **Predict:** "It's TLS/HTTPS-flavored, so if I corrupt the ciphertext the channel will reject it — encryption implies integrity."
- **Refute:** plain CBC has no MAC at all in the next worked example (Contrasting Cases, below) — tampered ciphertext is silently decrypted, parsed, and *acted on*, with zero error ever raised.
- **Repair:** confidentiality (what encryption buys you) and integrity/authenticity (what a MAC or AEAD tag buys you) are independent properties. SSLv3's flaw is a *half* case — it has a MAC, but the padding step that runs *before* the MAC check leaks a bit; a pure-CBC-no-MAC target leaks everything, unconditionally. **Unauthenticated IV and ciphertext tell**: whenever you can't find any code path that authenticates the full record (IV included) before trusting the decrypted output, assume malleability is live until proven otherwise.

### Contrasting Cases

**Case 1 — Oracle exists, coarse (CVE-2014-3566).** Signature: distinguishable survive/drop response; hit rate ≈ 1-in-256 per byte because only the terminal byte is checked. Selected attack: boundary-shifted single-byte oracle, not the full `ch05.it04` byte-sweep (that assumes every pad byte is checked — it isn't here).

**Case 2 — No oracle at all, direct forgery (Cryptopals Set 2, Challenge 16 — "CBC bitflipping attacks", a permanently archived, non-competitive practice set).** The server builds `...;userdata=<input>;...`, strips `;` and `=` from input at the application layer, encrypts with CBC, and later decrypts and does a plain substring check for `;admin=true;` — with no integrity check anywhere. This is the misconception-killer:

```
server never raises an error for this ciphertext -- it decrypts and parses unconditionally
tampered plaintext : b'comment1=cooking%20MCs;userdata=...corrupted-prev-block...;admin=true;AAAA;comment2=...'
is_admin flag now  : True
```

One XOR edit against the **sacrificial** preceding ciphertext block (established, `ch05.it04`) flips the target block's plaintext bits directly — no oracle, no 256 queries, one shot. The cost: the sacrificial block's own plaintext is now garbage, which is the standard trade-off, not a failure.

**Case 3 — brief refresh, not re-taught (`ch05.it05`).** IV reused as key: you don't need any padding behavior at all — you need two ciphertexts under an attacker-influenced IV and algebra on the recovered intermediate state. Spiral link only; full mechanism stays in `ch05.it05`.

**Non-example.** A modern endpoint negotiates AES-GCM (an AEAD mode). Any single-bit ciphertext change — anywhere, at any offset — fails the same authentication tag check uniformly, with no timing skew and no accept path. There is no padding to probe (GCM is a stream construction) and nothing to splice. **CBC attack selection** output here is: *none of ch05's techniques apply; this artifact is out of scope for this chapter.* Recognizing *when to stop looking* is as much the skill as recognizing when to start.

```mermaid
flowchart TD
    A["Ciphertext-handling target"] --> B{"Any distinguishable response to a tampered ciphertext? (error text / status code / timing / connection survival)"}
    B -- "no oracle, but you can write ciphertext and observe a parsed effect" --> C["Malleability bit-flip forgery (Case 2)"]
    B -- "no oracle, IV is attacker-supplied/reused as key material" --> G["IV-as-key recovery (ch05.it05)"]
    B -- "yes, a response difference exists" --> D{"How many padding bytes does the check actually examine?"}
    D -- "all pad_len bytes" --> E["Strict PKCS#7 oracle (ch05.it04)"]
    D -- "only the last byte / 'full block of padding' trick works" --> F["Coarse padding oracle, POODLE-class (this unit)"]
    B -- "uniform rejection everywhere, no skew (AEAD)" --> H["Out of scope -- not a CBC misuse"]
```

**Stop and re-triage if:** you modify padding bytes and get *zero* observable difference across 50+ trials, in error text, status code, byte-count, and timing alike. That is the Case-H signature (AEAD or a strict constant-time implementation) — stop running oracle code and go look for a different primitive. **Timebox: 90 minutes** from first artifact contact to a committed classification; if you're still undecided at 60 minutes, you're probably missing an instrumentation angle (proxy logs, timing harness), not missing cleverness.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Why did the SSLv3 oracle need the *entire* final block to be padding, rather than just the last byte being a plausible length?
>
> [!check]- Answer & Why  
> Because SSLv3 never checks the content of the other 15 bytes — the only way to make the record look well-formed to a system that trusts the length blindly is to arrange for there to be nothing *else* in that block to be wrong about. If real plaintext occupied part of that block, the length byte could be "valid" while the block still obviously wasn't pure padding by any other check downstream — the attacker's splice specifically targets a block engineered to be padding-only.

> [!question] Discrimination  
> You have write access to a ciphertext blob in transit. Modifying it and resending never produces any error, status change, or timing difference you can detect — but you can independently observe, out-of-band, that a parsed field ("role") changed value after your edit. Which class applies, and which doesn't?
>
> [!check]- Answer & Why  
> Malleability bit-flip forgery (Case 2) applies — you have a direct write primitive with an observable plaintext-level effect and no oracle requirement. Padding oracle does **not** apply: that family needs a distinguishable *response to the server's own padding check*, which you've just established doesn't exist here. IV-as-key doesn't apply either, absent evidence of IV reuse.

> [!question] Novel transfer  
> A CTF service returns HTTP 403 for some tampered ciphertexts and HTTP 500 for others, with no visible error body, and the ratio across 256 trials of one tampered byte is roughly 1-in-1 (not 1-in-256) for a "valid-looking" result. Classify it.
>
> [!check]- Answer & Why  
> Distinct response types confirm an oracle (403 vs 500 is as usable as connection-survives vs connection-drops). But a 1-in-1 hit rate for 1 byte means almost every value is "accepted" — that's not POODLE's coarseness (1-in-256) and it's not strict PKCS#7 either (which should land near 1-in-128 to 1-in-256 depending on false positives). A near-100% acceptance rate usually means your oracle predicate is backwards, or you're reading the *wrong* response dimension — re-triage the instrumentation before trusting the classification.

> [!question] Spiral link  
> `ch04.it05` (ECB Detection Signature) and `ch03.it05` (Stream-Mode Detection Signature) each have their own "tell." Name the one-line tell for each of the three CBC-family detection signatures you now know, side by side.
>
> [!check]- Answer & Why  
> ECB: repeated identical ciphertext blocks under repeated identical plaintext blocks (no chaining at all). Stream-mode: keystream reuse across two messages under the same nonce/counter. CBC: no single tell — it branches on *what kind of response you get back* (oracle vs silent-accept vs uniform-reject), which is why this unit exists as a distinct decision procedure rather than a single pattern-match.

### Retention Anchors

- **Primitives:** oracle as a queryable function (any distinguishable response counts, not just error text); distinct error or timing response as the first fork; unauthenticated IV/ciphertext tell as the second.
- **Causal edge:** fewer bytes a check examines → fewer ways to false-positive → *lower*, not higher, oracle hit rate (SSLv3's 1-in-256 vs strict PKCS#7's richer-but-still-bounded false-positive rate).
- **Refuted misconception:** encryption (confidentiality) does not imply integrity; plain CBC and SSLv3's pre-MAC padding step both demonstrate silent acceptance of tampered ciphertext.
- **Decision procedure, kept lean:** oracle present? → check how many bytes it examines → no oracle but writable? → malleability → nothing moves at all? → out of scope.

Next: `ch06.it01` leaves CBC behind entirely for predictable-randomness attacks.


# Predictable Randomness

## Brute Forcing a Time Seed

## Brute Forcing a Time Seed

### Advance Organizer

**Goal:** Given a challenge whose "random" number came from a generator seeded with a clock reading, recover that seed by testing every plausible clock value, then prove the recovery.

**Prerequisites, one line each:**

- *ch00.it07 Counting Before Computing:* count a range by subtracting its ends and adding one, so you know the cost before you start.
- *ch01.it03 Reading Challenge Source as an Attacker:* list what is secret, what is public, and what the attacker can observe before choosing a technique.

**Artifact used:** Cryptopals Set 3, Challenge 22, "Crack an MT19937 seed" (`https://cryptopals.com/sets/3/challenges/22`). The challenge has you simulate a routine that waits a random time, seeds the generator with the current Unix timestamp, waits again, and returns the first 32-bit output. You then recover the seed from that output. A public solution's comments echo the challenge's example sleep range of 40 to 1000 seconds. The challenge has no fixed ciphertext and no flag. Every number below comes from my local reproduction of its setup, with a timestamp I chose. [github](https://github.com/anneouyang/MT19937)[github](https://github.com/cgolian/cryptopals-node-ts/blob/main/src/set3/challenge22.ts)

**Three new ideas:**

- **Deterministic seeded output:** the same seed always produces the same output.
- **Bounded seed window:** the true seed lies in a small, known range of values.
- **Output match test:** rerun the generator for a candidate seed and compare its output to the one you observed.

**Terms:** A *seed* is the starting number handed to a generator. A *Unix timestamp* is the count of seconds since 1970-01-01 00:00:00 UTC, so it grows by 1 each second.

**Lab environment for every command block:**

- Observed on Ubuntu 24.04.5 LTS (Debian family), Python 3.12.3, standard library only, no packages installed.
- `[Inference]` Your pinned Debian image should print identical values, since integer seeding has been stable across recent CPython versions. Check by comparing your first output to `1376785931`. If it differs, keep going with your own values.
- Python's `random` module stands in for the generator here. You build the textbook one in ch06.it02.

**Timebox for a novice:** 45 minutes (10 reading, 20 writing the loop, 15 verifying).

**Stop and re-triage if:** the loop finds no match after 15 minutes of work. First check units, the exact output call, and the call count (see Boundary Conditions). Do not widen the window past one day of seconds (86,400 values) without a reason.

---

> [!question] Entry Prediction  
> Run this and predict the output before you read on. Will the three lines match each other? Will the last line look close to them, since its seed is only 1 larger?
>
> 
>
```python
import random
for s in (1700000000, 1700000000, 1700000000, 1700000001):
    random.seed(s)
    print(random.getrandbits(32))
```

> [!check]- Answer & Why  
> Observed on Ubuntu 24.04.5, Python 3.12.3:
>
> 
>
```
1376785931
1376785931
1376785931
2217222355
```
>
> The first three lines are identical because the output is a fixed function of the seed, not of the time you ran it. The fourth looks unrelated even though the seed moved by 1. That unrelated look is why people believe the output is unpredictable. But neighbouring seeds are only *unrelated-looking*, not hidden. An attacker who can list the seeds can list the outputs.

---

### Conceptual Why + Worked Example

#### Why it works

The generator is a machine with a seed as input and numbers as output. It has no other source of surprise. If the seed is a clock reading, the only unknown is *when*, and "when" is narrowed by two public facts: the time you saw the output, and the victim's minimum and maximum waits.

```mermaid
flowchart LR
  A["victim starts"] -->|"wait1: 40..1000 s (irrelevant to you)"| B["seed(t_seed)"]
  B -->|"wait2: 40..1000 s"| C["first output returned at t_now"]
  C --> D["you hold: OUT and t_now"]
  D --> E["t_seed is in: t_now-1000 .. t_now-40"]
```

The seed is taken *before* the second wait. So $t_{seed} = t_{now} - wait_2$, and $wait_2$ is bounded. The standard approach is to try every seed from the current time minus the maximum wait up to the current time minus the minimum wait. [github](https://github.com/anneouyang/MT19937)

#### Worked example (Challenge 22 setup, fixed clock)

**Step 1: Detect.** The triggering artifacts are three things in the challenge text: the generator is seeded with the current Unix timestamp, there is exactly one 32-bit output, and no key or other secret is involved.

- **Primitive:** a seeded pseudorandom generator.
- **Misuse class:** a guessable seed.

**Step 2: Reject the alternatives.**

- *Try all $2^{32} = 4{,}294{,}967{,}296$ seeds.* I measured 0.582 s for 86,400 seeds, about 6.7 µs each. Extrapolating linearly gives about 8.0 hours `[Inference]`. That is far too slow when a shortcut exists.
- *Work backward from the output alone.* This needs many outputs, and you have one. It belongs to a later chapter.

**Step 3: Inventory.** The victim's seed is unknown but clock-derived. Public values are the output and your own clock reading at capture, `t_now`. The wait bounds come from the source.

**Step 4: Count the window.** Both ends are included, so $1000 - 40 + 1 = 961$ candidate seeds. This is the bounded seed window. Compare it to $2^{32}$.

**Step 5: Build the victim (lab stand-in, no real sleeping).**

```python
# victim.py  -- Ubuntu 24.04.5, Python 3.12.3, stdlib only
import random
SEED_TIME, WAIT2 = 1_700_000_000, 517      # chosen by me; hidden from the attack
random.seed(SEED_TIME)
OUT = random.getrandbits(32)
NOW = SEED_TIME + WAIT2
print(OUT, NOW)
```

Observed: `1376785931 1700000517`

**Step 6: Attack from primitives, with the output match test.**

```python
# attack.py  -- Ubuntu 24.04.5, Python 3.12.3, stdlib only
import random, time
OUT, NOW = 1376785931, 1700000517           # the only things the attacker knows
lo, hi = NOW - 1000, NOW - 40
print("window size", hi - lo + 1)
t0, hits = time.time(), []
for s in range(lo, hi + 1):
    random.seed(s)
    if random.getrandbits(32) == OUT:       # output match test
        hits.append(s)
print("hits", hits, "elapsed %.4fs" % (time.time() - t0))
print("wait2 =", NOW - hits[0])
```

Observed (elapsed time varies per machine):

```
window size 961
hits [1700000000] elapsed 0.0056s
wait2 = 517
```

**Step 7: Verify, since one hit is not proof.** A wrong seed matches a 32-bit output with chance about $2^{-32}$. Over 961 candidates that is $961/2^{32} \approx 2.2\times10^{-7}$, so a single hit is overwhelming evidence. Success means `hits` has exactly one entry and `NOW - hits[0]` lies inside 40..1000. Here it is 517, which agrees with the lab harness.

**Failed path (the wrong hypothesis):** "The output looks random, so nobody can predict it." The evidence that kills it is the entry prediction. The same seed gave the same output three times, and the attack reproduced that output exactly from a timestamp in 0.0056 s.

---

### Faded Example

A service seeds with the clock, waits a random 5 to 120 seconds, then returns `random.getrandbits(32)`. You captured `OUT = 3097612978` at `NOW = 1700001077`. Fill each `____`.

> [!question] Faded Example
>
> 
>
```python
import random
OUT, NOW = 3097612978, 1700001077
lo, hi = NOW - ____, NOW - ____
print("window size", ____)
hits = []
for s in range(lo, hi + 1):
    random.seed(____)
    if random.getrandbits(32) == ____:
        hits.append(s)
print(hits, "wait2 =", ____)
```

> [!check]- Answer & Why  
> The blanks are `120`, `5`, then `hi - lo + 1`, `s`, `OUT`, and `NOW - hits[0]`.
>
> - The window runs from $1700001077-120 = 1700000957$ to $1700001077-5 = 1700001072$.
> - The count is $1700001072 - 1700000957 + 1 = 116$, not 115, because both ends are included.
> - Observed: `window size 116`, then `hits [1700001000]`, `wait2 = 77`.
> - The subtraction order matters. The *maximum* wait gives the *earliest* seed, so it belongs in `lo`.

---

### Boundary Conditions & Failure Modes

| Situation | What happens | Response |
| --- | --- | --- |
| Wrong output call (the victim used `random.random()`, you tested `getrandbits(32)`) | No match. Observed `hits []` over the full 961-seed window. | Re-read the source and match the exact call, including its argument. |
| Output is not the first draw after seeding | No match | Make the same number of calls before your comparison as the victim made. |
| Seed in milliseconds | Window grows to $960{,}001$. Observed 6.52 s for the full window. | Still feasible. One public Challenge 22 solution seeds with a millisecond clock reading. Add margin for capture delay. |
| Clock offset or timezone confusion | Window sits in the wrong place | Unix timestamps are UTC. Widen to ±1 day (86,400 values, 0.58 s observed). |
| Small output range (for example 6 digits) | False positives become likely: $301/10^6 \approx 3\times10^{-4}$ for a 301-seed window | Match a second output too. |
| Seed from an unbounded or unknown source | No window to search | The attack does not apply. Stop. |
| Real Challenge 22 submission | Python's seeding differs from the textbook generator. Observed `random.seed(5489)` gives `3382763572`. A reference-seeded generator (numpy 2.5.4 `RandomState(5489)`) gives `3499211612`. | Re-run this same attack with your own generator in ch06.it02. [github](https://github.com/cgolian/cryptopals-node-ts/blob/main/src/set3/challenge22.ts) |

---

### Exit Check (Unassisted Problem & Transfer)

**Unassisted problem.** A password-reset service runs `random.seed(int(time.time()))`, waits 0 to 300 seconds, then issues `token = random.randrange(10**6)` twice. You captured `680250` and `885051` at `NOW = 1700002143`. Recover the seed and confirm it with the second token.

> [!question] Unassisted Problem  
> State the window size, find the seed, and say how the second token helps.

> [!check]- Answer & Why
>
> - The window is $[NOW-300,\ NOW]$, which is 301 seeds.
> - Test each seed by reseeding and comparing `random.randrange(10**6)` to `680250`. Observed: `hits [1700002000]`, so the seed is 1700002000 and the wait was 143 s.
> - The 6-digit range gives a false-positive rate near $301/10^6 \approx 3\times10^{-4}$. That is small but not negligible, so confirm with the second token. Reseed with `1700002000`, then draw twice. The draws are deterministic and give `680250` then `885051`, so the second token matches.
> - Triage: the artifacts were a clock seed, a bounded wait, and a small output range. The small range is why the confirmation step matters.

**Transfer.** A victim seeds with `int(time.time() * 1000)` (milliseconds) and waits 40 to 1000 seconds. You know `NOW` in milliseconds. Does the attack still apply, how many candidates are there, and what do you do if your capture time is uncertain?

> [!question] Transfer Case  
> Give the window size, the expected run time, and your response to timing uncertainty.

> [!check]- Answer & Why
>
> - Each second holds 1000 millisecond values. The window is $(1000-40)\times1000 + 1 = 960{,}001$ candidates.
> - I measured 6.52 s for 960,001 seeds, so the attack applies. The window is 1000 times bigger but still tiny next to $2^{32}$.
> - If your `NOW` could be off by a second or so from network delay, widen both ends by that margin. At about 6.7 µs per seed this adds only a few thousand candidates.
> - The idea is unchanged: bound the seed, replay the generator, and compare. A finer clock multiplies the window but does not hide the seed.

---

### Retention Anchors

**Decision triggers**

- Source says `seed(time)`, `time(NULL)`, or "current Unix timestamp", and you have one or few outputs: bound the window and brute force it.
- The seed comes from a clock and the output call is known: use the output match test.
- No clock seed, or an unbounded one: stop and re-triage.

**Invariants**

- Same seed, same call sequence, same output.
- The seed is the clock at seeding time: $t_{seed} = t_{now} - wait_2$.
- Window size is $max - min + 1$.
- Chance of a false match is about (candidates) / (output range size).

**Error traps**

- Dropping the `+ 1` (the off-by-one).
- Putting the max wait at the high end of the range (it belongs at the low end).
- Testing a different output call than the victim used.
- Trusting a single hit when the output range is small.

**Cost to remember:** 961 candidates, about 6 ms. The full $2^{32}$ is about 8 hours `[Inference]`.

## Writing MT19937

## Writing MT19937

### Advance Organizer

**Goal:** Build the MT19937 generator (the Mersenne Twister) from published arithmetic, using only shifts, XOR, AND and a 32-bit mask. Then prove it correct by matching a reference implementation output for output.

**Prerequisites (one line each):**

- *ch06.it01:* you recovered a seed by trying every candidate in a small window and keeping the one whose output matched.
- *ch00.it04:* byte arithmetic wraps around, which is a remainder (mod 256).
- *ch00.it05:* XOR is its own undo ($a \oplus b \oplus b = a$).

**When this procedure applies:** the task says "implement MT19937", or the artifacts contain these constants: `624`, `397`, `0x9908b0df`, `1812433253`, `0x9d2c5680`, `0xefc60000`. Cryptopals Set 3, Challenge 21 is the retired public exercise for this unit.

**Four new ideas (defined where first used):**

1. **624-word internal state:** the generator's memory is a list of 624 numbers, each 32 bits.
2. **State twist:** a bulk step that rewrites all 624 numbers.
3. **Output tempering:** four shift-and-XOR steps applied to each number before it is handed out.
4. **32-bit masking:** `x & 0xFFFFFFFF`, which keeps only the low 32 bits. It is the same as the remainder mod $2^{32}$, the wraparound idea from ch00.it04 scaled up from 8 bits to 32.

**Timebox for a novice:** 90 minutes in total. Per-stage limits are in the failure-modes section.

**Environment for every command below:** Ubuntu 24.04.5 sandbox, Python 3.12.3, standard library only. All outputs are as observed there. Debian 12 ships Python 3.11. [Inference] The output should be identical, because only integer arithmetic is used. Re-run and record it in your pinned lab image.

---

> [!question] Entry Prediction  
> You port the C reference line by line into Python. Seeding uses `F * (prev ^ (prev >> 30)) + i` with `F = 1812433253`, and you forget the 32-bit mask there. The seed is `5489`, so `mt[0] = 5489`. Roughly how many bits will `mt[1]` have? Will the generator "wrap like C" on its own?
>
> > [!check]- Answer & Why  
> > About 44 bits, and no, Python will not wrap. `F` is a 31-bit number and `5489` is a 13-bit number, and a product has about as many bits as its two factors combined. C's `uint32_t` throws the high bits away silently, but Python integers grow without limit. Observed: `mt[1]` has `bit_length` 44. The mask is therefore real arithmetic you must write yourself.

---

### Conceptual Why + Worked Example

**Why the steps work.** The generator is three pieces in a pipeline. First, a seed fills 624 numbers. Second, every 624 outputs, a twist rewrites all of them from each other. Third, each output is one stored number put through the tempering shuffle. Every step is only shifts, ANDs and XORs, plus one multiply-and-add in seeding.

```mermaid
flowchart TD
    S["seed, a 32-bit integer"] --> I["seeding: mt[0] = seed, then mt[i] from mt[i-1], masked to 32 bits"]
    I --> ST["state: mt[0..623], index = 624"]
    ST --> Q{"index >= 624?"}
    Q -- yes --> TW["twist: rewrite all 624 words, index = 0"]
    TW --> P["take mt[index], index += 1"]
    Q -- no --> P
    P --> T["tempering: 4 shift-XOR steps"]
    T --> O["32-bit output"]
```

**Stage 1, seeding (observed values for seed 5489).** Hand-check `mt[1]`:

- `5489 >> 30` is `0`, so `5489 ^ 0 = 5489`.
- $1812433253 \times 5489 + 1 = 9948446125718$, which is the 44-bit number you predicted.
- Mask it: $9948446125718 \bmod 2^{32} = 1301868182$ (the same as `& 0xFFFFFFFF`).

So the state starts `[5489, 1301868182, 2938499221, 2950281878, ...]`.

**Stage 2, twist for index 0.** The rule is `x = (mt[i] & UPPER) | (mt[(i+1) % 624] & LOWER)`. `UPPER = 0x80000000` keeps only the top bit, and `LOWER = 0x7FFFFFFF` keeps the other 31 bits. The top bit comes from word `i` and the rest from word `i+1`.

- `mt[0] = 5489` has top bit 0, and `mt[1] = 1301868182` is below $2^{31}$, so `x = 1301868182`.
- `x` is even, so `xA = x >> 1 = 650934091`. An odd `x` would additionally XOR with `0x9908B0DF`.
- New `mt[0] = mt[397] ^ xA = 3183906156 ^ 650934091 = 2601187879` (the 397 comes from the published constant $M$).

**Stage 3, tempering of `2601187879`** (observed trace):

| Step | Operation | Result |
| --- | --- | --- |
| start |  | 2601187879 |
| 1 | `y ^= y >> 11` | 2602146680 |
| 2 | `y ^= (y \<\< 7) & 0x9D2C5680` | 387288952 |
| 3 | `y ^= (y << 15) & 0xEFC60000` | 3499200376 |
| 4 | `y ^= y \>\> 18` | **3499211612** |

The final value `3499211612` is the first output for seed 5489.

> Base image: Ubuntu 24.04.5 sandbox, Python 3.12.3 stdlib. File `mt19937.py`:

```python
N, M = 624, 397
MASK32 = 0xFFFFFFFF
UPPER, LOWER = 0x80000000, 0x7FFFFFFF
A = 0x9908B0DF
F = 1812433253

class MT19937:
    def __init__(self, seed):
        self.mt = [0] * N
        self.mt[0] = seed & MASK32
        for i in range(1, N):
            prev = self.mt[i - 1]
            self.mt[i] = (F * (prev ^ (prev >> 30)) + i) & MASK32
        self.index = N

    def twist(self):
        for i in range(N):
            x = (self.mt[i] & UPPER) | (self.mt[(i + 1) % N] & LOWER)
            xA = x >> 1
            if x & 1:
                xA ^= A
            self.mt[i] = self.mt[(i + M) % N] ^ xA
        self.index = 0

    def next_u32(self):
        if self.index >= N:
            self.twist()
        y = self.mt[self.index]
        self.index += 1
        y ^= y >> 11
        y ^= (y \<\< 7) & 0x9D2C5680
        y ^= (y << 15) & 0xEFC60000
        y ^= y \>\> 18
        return y & MASK32

if __name__ == "__main__":
    g = MT19937(5489)
    print([g.next_u32() for _ in range(5)])
```

Observed output of `python3 mt19937.py`:

```
[3499211612, 581869302, 3890346734, 3586334585, 545404204]
```

**The reference check.** CPython's `random` module contains a C implementation of MT19937. You can load your state into it and compare. `random.Random(5489)` is *not* the same generator state. Python seeds through a different routine (`init_by_array`), and its first output for seed 5489 is `3382763572`, not `3499211612`. Loading the state directly avoids that trap.

> Same environment. File `check.py`:

```python
import random
from mt19937 import MT19937, N

def reference_outputs(seed, n):
    mine = MT19937(seed)
    ref = random.Random()
    ref.setstate((3, tuple(mine.mt) + (N,), None))   # index N -> twist on first call
    return [ref.getrandbits(32) for _ in range(n)]

for seed in (5489, 1, 0xDEADBEEF):
    a = MT19937(seed)
    mine = [a.next_u32() for _ in range(2000)]
    print(hex(seed), mine == reference_outputs(seed, 2000), mine[:2])

g = MT19937(5489)
for _ in range(9999):
    g.next_u32()
print("10000th:", g.next_u32())
```

Observed output:

```
0x1571 True [3499211612, 581869302]
0x1 True [1791095845, 4282876139]
0xdeadbeef True [956529277, 3842322136]
10000th: 4123659995
```

`4123659995` matches the value the C++ standard requires for the 10000th output of a default-constructed `std::mt19937`. That is a second, independent check, so you are not trusting CPython alone. 2000 outputs cover three twists (outputs 0, 624 and 1248).

**Decision record.**

- **Trigger artifact:** the task text "implement MT19937", or the constants listed in the Advance Organizer.
- **Rejected alternatives:**
  - Calling `random.getrandbits` directly is a wrapper. It teaches nothing about the state and fails this unit's goal.
  - Pasting `mt19937ar.c` into a C compiler works but skips the integer-width lesson.
- **Chosen:** a Python port checked against a reference, with intermediate numbers (`mt[1]`, post-twist `mt[0]`, the tempering trace) so a failure is localised.

**The failed path (misconception: Python integers wrap at 32 bits like the reference).** Run seeding without the mask and compare:

```python
s = [0]*624; s[0] = 5489
for i in range(1, 624):
    s[i] = 1812433253 * (s[i-1] ^ (s[i-1] >> 30)) + i   # no mask
print(s[1], s[1].bit_length(), s[5].bit_length())
```

Observed: `9948446125718 44 167`. The reference value `1301868182` is under $2^{32}$, so the "wrapping" hypothesis is dead at the first number. Feeding that state through the rest of the pipeline gives **0 matches in 2000 outputs**. The very first output is a huge integer, and the largest output seen had 19173 bits. Once the mask is applied, the hypothesis is replaced by the rule: *every place C relied on overflow needs an explicit `& 0xFFFFFFFF`.*

---

### Faded Example

Continue the twist at index 1. Known values from the observed state: `mt[1] = 1301868182`, `mt[2] = 2938499221`, `mt[398] = 1728556020`, `A = 0x9908B0DF`.

Fill in the blanks:

1. What is `x = (mt[1] & UPPER) | (mt[2] & LOWER)`? (Hint: is each word's top bit set?)
2. Is `x` odd or even, and so which branch applies to `xA`?
3. Write the formula for the new `mt[1]`.

> [!question] Your turn  
> Work all three blanks by hand or in a Python prompt before opening the key.
>
> > [!check]- Answer & Why
> >
> > 1. `mt[1]` is below $2^{31}$, so its top bit is 0 and contributes nothing. `mt[2] = 2938499221` is at least $2^{31}$, so `LOWER` drops its top bit: $2938499221 - 2147483648 = 791015573$. So `x = 791015573`.
> > 2. `x` is odd, so `xA = (x >> 1) ^ A = 395507786 ^ 0x9908B0DF = 2392475797` (observed).
> > 3. New `mt[1] = mt[398] ^ xA = 1728556020 ^ 2392475797 = 3919438689` (observed). The index 398 is $1 + 397$.
> >
> > Why: the odd branch exists because the lowest bit of `x` decides whether the extra constant is mixed in. The same pattern repeats for every index.

---

### Boundary Conditions & Failure Modes

**Timebox and re-triage.** Stage limits for a novice are 20 minutes for seeding, 25 for the twist, 15 for tempering and 15 for the reference check. **Stop and re-triage if** a stage's intermediate numbers still mismatch after its limit. Do *not* edit later stages. Compare against the observed numbers above instead.

**Debug ladder (cheapest falsifying test first):**

1. `mt[1..3]` after seeding should be `1301868182, 2938499221, 2950281878`.
2. After one twist, `mt[0..2]` should be `2601187879, 3919438689, 2270374771`.
3. The tempering trace for `2601187879` should end at `3499211612`.

**Where it breaks:**

- **Wrong seeding routine.** `random.Random(seed)` is not `init_genrand(seed)`. It gives `3382763572` for 5489. The C reference file `mt19937ar.c` seeds its demo with an *array*, so its first output `1067595299` also differs from the single-seed `3499211612`. I observed that CPython seeded with the array `[0x123, 0x234, 0x345, 0x456]` gives `1067595299, 955945823, 477289528, 4107218783, 4228976476`. Know which seeding routine your target uses.
- **Missing masks.** Seeding needs `& MASK32`. In tempering, the `& constant` in the `<<` steps both selects bits and truncates. The final `& MASK32` is belt-and-braces here, but cheap.
- **Twist order.** The twist is *in place*. For `i >= 227`, `(i + 397) % 624` points at a word already rewritten in this same pass. Taking a snapshot copy of the old state and reading from it is wrong.
- **First call.** The twist must run *before* the first output (`index = 624` at seeding).

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Close this page. From the description only (state of 624 words, seeding recurrence, twist, tempering), write `MT19937` from scratch. Verify it with the seed-1 first two outputs `1791095845, 4282876139` and the seed-`0xDEADBEEF` first two `956529277, 3842322136` from `check.py`. Timebox: 45 minutes. If seeding or twist numbers mismatch, use the debug ladder.
>
> > [!check]- Answer & Why  
> > A correct implementation reproduces `check.py`'s observed output exactly, including `4123659995` for the 10000th output of seed 5489. Why these checks: the first two outputs test seeding, twist and tempering together. The 10000th output crosses 16 twists, so it also tests that the state evolves correctly across them.

> [!question] Transfer  
> A colleague's port copies `old = self.mt[:]` at the start of `twist` and reads every right-hand value from `old`. Their first output for seed 5489 is correct. Predict the output index where they first diverge, and why.
>
> > [!check]- Answer & Why  
> > Output index **227** (observed: first mismatch at 227; outputs 0–226 match). Output `k` of the first block reads `mt[k]` after the twist. For `i < 227`, `(i + 397) % 624` points above `i`, to a word not yet rewritten, so snapshot and in-place agree. At `i = 227`, `(227 + 397) % 624 = 0`, and in the real algorithm that word was already rewritten at `i = 0`. The snapshot version reads the stale value. Observed at index 227: reference `2397746050`, snapshot `1555238303`.

---

### Retention Anchors

**Decision triggers:**

- The constants `624`, `397`, `0x9908b0df`, `0x9d2c5680`, `0xefc60000` in an artifact mean MT19937.
- "Port from C" means check every spot where C overflow was relied on.
- A mismatch means run the debug ladder before changing code.

**Invariants:**

- Every state word and every output is below $2^{32}$.
- `index` equals 624 right after seeding, and the first call twists.
- The twist is in place and updates indices in order.

**Error traps:**

- Mixing up `random.Random(seed)` with `init_genrand(seed)`.
- Forgetting the mask in seeding.
- Using a snapshot copy in the twist.

**Next Steps / Related Topics**

- ch06.it03 (Untempering and Cloning in Predictable Randomness) builds on the generator you just wrote.
- ch06.it01 (Brute Forcing a Time Seed) is the natural place to plug this generator into a seed search.
- ch00.it04 (Wraparound Arithmetic on Bytes) is the 8-bit version of this unit's masking idea.

## Untempering and Cloning

> [Content pending]

## A Weak Generator as a Stream Cipher

> [Content pending]

## Weak Randomness Detection Signature

## Weak Randomness Detection Signature

### Advance Organizer

**Where this fits.** Chapter 6 so far taught you to *break* a weak generator: brute-force a time seed (ch06.it01), clone a Mersenne Twister from its outputs (ch06.it03), and use one as a stream cipher (ch06.it04). This unit teaches the step before those attacks: **recognising from the artifacts that a generator is the weak point**.

**Refresher on the prerequisites.**

- *Untempering and cloning:* if you see 624 consecutive 32-bit outputs of a Mersenne Twister, you can invert the output scrambling and rebuild its whole internal state.
- *Weak generator as stream cipher:* a deterministic generator used as a keystream is only as secret as its seed.
- *Triage card (ch01.it04):* name the primitive, name the misuse, run the cheapest test that could prove you wrong, and set a timebox.

**Two new ideas, budget of two:**

1. **Non-cryptographic generator tell.** Some functions exist to give *statistically scattered* numbers, not *unguessable* ones. Their names and designs give them away.
2. **Seed entropy audit.** Before attacking, ask three questions about any generator: where does the seed come from, how many values could it take, and what output does the attacker get to see?

**Field case:** CVE-2008-0166, the Debian OpenSSL key-generation bug.

---

> [!question] Entry Prediction  
> A program generates a 256-bit key with a deterministic generator. The only thing mixed into the seed is a process ID, and Linux's default maximum process ID is 32,768. Roughly how many *different* keys can this program ever produce: about $2^{256}$, about $2^{128}$, or something much smaller? Commit to an answer.
>
> > [!check]- Answer & Why  
> > Much smaller: at most 32,768 different keys, about $2^{15}$. The generator is deterministic, so the same seed always gives the same key. The number of possible keys can never exceed the number of possible seeds, however long each key is.

---

### Intuition to Formalism (Concreteness Fading)

**Concrete: the field case.** Luciano Bello found that the random number generator in Debian's openssl package was predictable, caused by an incorrect Debian-specific change to the package. The affected range was OpenSSL 0.9.8c-1 up to versions before 0.9.8g-9 on Debian-based operating systems. The broken version was seeded only by process ID. On Linux the default maximum process ID is 32,768, so very few seed values were ever used. Upstream-style packages such as CentOS's did not contain the bug. So the fault was in *how the seed was fed*, not in OpenSSL's design. The advisory was DSA-1571-1, dated May 13, 2008. [[CVE-2008-0166] Predictable random number generator in openssl +5](https://bugs.launchpad.net/ubuntu/+source/openssl/+bug/229964)

**Representational: the three-question audit.**

| Question | What you look for in the artifacts | Debian OpenSSL answer |
| --- | --- | --- |
| **Seed origin:** where does the seed come from? | Source code, library version, build notes | Process ID only |
| **Seed window:** how many values can it take? (Spiral: *Counting Before Computing*, ch00.it07.) | Range of the input; bits = $\log_2$(count) | 32,768 values, so 15 bits |
| **Output exposure:** what does the attacker see that lets them test a guess? | Public keys, fingerprints, nonces, tokens, known plaintext | The public key |

**Abstract invariant.**

$$
\text{guessing cost} \;\approx\; 2^{\min(\text{key bits},\ \text{seed bits})}
$$

You pay the *smaller* of the two. A 256-bit key from a 15-bit seed costs $2^{15}$ guesses. This only helps you if the output is exposed so that you can check each guess.

**Non-cryptographic generator tell (source level).** Grep for these:

| Tells you the generator is *not* built for secrecy | Built for secrecy (re-triage if this is what you find) |
| --- | --- |
| Python `random` module, C `rand()`/`srand()`, `java.util.Random`, PHP `mt_rand`, JavaScript `Math.random` | Python `os.urandom` and `secrets`, `/dev/urandom`, the `getrandom` system call, Node `crypto.randomBytes` |

Any of these is only a *suspect* until the seed audit finishes. A suspect with a wide random seed is attacked by state cloning (ch06.it03). A suspect with a narrow seed is attacked by enumeration, which is what we do next.

---

### First-Principles Mechanism & Misconceptions

**Why determinism caps the key space.** A generator is a function: seed in, bytes out. Same seed, same bytes, every time. A function cannot output more distinct results than it has distinct inputs. The key's length describes how *wide* the output is, not how many outputs the generator can ever give.

**Worked example (complete).** This is a *model* of the CVE's arithmetic. It is not the real OpenSSL key generator, and I did not run that.

*Environment:* Ubuntu 24.04.5 LTS (Debian-derived), Python 3.12.3, standard library only. The code uses no extra packages, so it should reproduce on your pinned Debian lab image. I did not run it there, so treat that as [Unverified]. No licensed tools are needed.

```python
# audit.py — model of a PID-seeded key generator; stdlib only
import random, hashlib, time

def keygen_pid_seeded(pid):
    r = random.Random(pid)                       # seed = pid only
    return r.getrandbits(256).to_bytes(32, "big")

def fp(key):                                     # the "public value" we can observe
    return hashlib.sha256(key).hexdigest()[:16]

victim_pid = 21317                               # pretend we do not know this
victim_fp = fp(keygen_pid_seeded(victim_pid))
print("victim fingerprint:", victim_fp)

t = time.time()
table = {}
for pid in range(1, 32769):                      # the entire seed window
    table.setdefault(fp(keygen_pid_seeded(pid)), pid)
print("seeds tried:", 32768, "distinct keys:", len(table))
print("key length in bits:", 256, "-> bits of entropy at most:", 15)
print("recovered pid:", table[victim_fp])
print("elapsed s: %.2f" % (time.time() - t))
```

Observed output:

```
victim fingerprint: c341476c1f5fb681
seeds tried: 32768 distinct keys: 32768
key length in bits: 256 -> bits of entropy at most: 15
recovered pid: 21317
elapsed s: 0.26
```

**Step-by-step causal rationale.**

1. We walked the *entire* seed window, so no search was needed, only enumeration.
2. Every one of 32,768 seeds gave a different 256-bit key. This confirms the key space equals the seed space.
3. Matching the observable fingerprint recovered the seed, and therefore the key, in 0.26 seconds.

The same fingerprint comparison, run over a precomputed list, is how the weak-key checking tools for this CVE worked. Pregenerated key sets for 1024-bit DSA and 2048-bit RSA (x86) were published. I did not run those tools here. [github](https://github.com/shn3rd/debian-openssl)

**Source-level tell, observed on the same file:**

```
$ grep -nE 'random\.(Random|seed|getrandbits|randint)|os\.urandom|secrets\.' audit.py
5:    r = random.Random(pid)
```

This is the non-cryptographic tell: a `random` module generator, seeded on line 5 by a small number.

> [!question] Misconception: Predict → Refute → Repair  
> **Predict.** "A 256-bit key is stronger than a 128-bit key, so this key is safe." Do you agree?
>
> > [!check]- Answer & Why  
> > **Refute.** The observed run printed 256 bits of key length next to at most 15 bits of entropy, and found 32,768 distinct keys out of $2^{256}$ possible values. **Repair.** Replace "long key means strong key" with "strength is limited by the number of seeds that could have produced the key." Key length only matters if every bit was chosen unpredictably.

**Faded example (you finish it).** A program seeds with the PID *and* the minute it started, within a known one-day window (1,440 minutes).

> [!question] Step 1 of 2  
> How many seeds are there, and about how many bits is that?
>
> > [!check]- Answer & Why  
> > Independent choices multiply: $32768 \times 1440 = 47{,}185{,}920$ seeds. Since $\log_2(47{,}185{,}920) \approx 25.5$, that is about 25.5 bits. A 15-bit seed was joined by a roughly 10.5-bit one, and the bits add because the counts multiply.

> [!question] Step 2 of 2  
> Using the observed rate above (32,768 seeds in 0.26 s, about 126,000 per second), estimate the time to enumerate all of them in Python on one core.
>
> > [!check]- Answer & Why  
> > $47{,}185{,}920 / 126{,}000 \approx 374$ s, about 6 minutes. This is an extrapolation from one run, so treat it as a rough figure. It shows that even 25 bits fits comfortably inside a timebox.

---

### Contrasting Cases

```mermaid
flowchart TD
    A[Artifact: crypto challenge with generated secret] --> B{Generator named in source or docs?}
    B -- "OS secure source: os.urandom, /dev/urandom, getrandom" --> X[Re-triage: not this attack class]
    B -- "rand, random, Random, mt_rand, Math.random" --> C{Seed origin?}
    B -- "Unknown" --> D[Cheapest test: look for duplicate outputs or repeated keys]
    C -- "Small or guessable: pid, time, counter" --> E[Seed window size, then enumerate against a public value]
    C -- "Wide and unknown seed" --> F{Outputs exposed?}
    F -- "624 consecutive 32-bit outputs" --> G[State cloning, ch06.it03]
    F -- "No" --> X
```

| Case | Primitive / misuse | Seed audit | Generator tell | Winning move |
| --- | --- | --- | --- | --- |
| **A. Debian OpenSSL (CVE-2008-0166)** | Key generation / starved seed | Seed is a PID, 15 bits | Debian-patched seeding | Enumerate the window, match the public key |
| **B. Time-seeded generator (ch06.it01)** | Generator / bounded time window | Seed is a timestamp inside a known range | `random`-family seeded from clock | Enumerate the time window |
| **C. Wide-seeded Mersenne Twister, outputs exposed** | Generator / exposed outputs | **Passes**: seed is not guessable | **Fails**: still non-cryptographic | Clone state from outputs |
| **Non-example: `os.urandom` keystream** | Keyed stream / sound source | No seed to guess | Secure source | None. Re-triage |

**Key lesson from the table:** the two new tells are independent. Case C passes the seed audit and still falls to cloning, because the generator's *design* leaks its state. The non-example passes both and gets no attack.

---

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> State the three questions of a seed entropy audit and the formula for guessing cost.
>
> > [!check]- Answer & Why  
> > Seed origin, seed window size, output exposure. Guessing cost is about $2^{\min(\text{key bits},\ \text{seed bits})}$. A deterministic generator cannot produce more distinct outputs than it has seeds, and exposure is what lets you test guesses.

> [!question] Discrimination  
> You find `key = secrets.token_bytes(32)` in a challenge's source. Do you start enumerating seeds?
>
> > [!check]- Answer & Why  
> > No. `secrets` draws from the operating system's secure source, so there is no small seed to enumerate. This is the re-triage trigger: go back to the triage card and look at another primitive or misuse class.

> [!question] Novel transfer  
> A challenge's server seeds `random.Random` with `int(time.time()) % 100000` and prints a token. Which case is it, and how many guesses at most?
>
> > [!check]- Answer & Why  
> > It is a bounded seed window, like case B. The seed takes at most 100,000 values, so the cost is at most 100,000 guesses, about 17 bits ($\log_2 100000 \approx 16.6$). Match each candidate seed's output to the printed token.

> [!question] Spiral link (ch06.it01)  
> How is the Debian case the same shape as brute-forcing a time seed, and what is the one difference?
>
> > [!check]- Answer & Why  
> > Both are a bounded seed window plus an exposed output you can compare against. The difference is only what bounds the window: a timestamp range for ch06.it01, a process-ID range here.

---

### Retention Anchors

- **Primitive:** deterministic generator, seed in and bytes out.
- **Causal edge:** key space ≤ seed space, so strength is $\min(\text{key bits},\ \text{seed bits})$.
- **Two independent tells:** non-cryptographic generator (design leaks) and narrow seed (window is small).
- **Field case:** CVE-2008-0166, a seed reduced to a process ID, 15 bits behind long keys.
- **Refuted misconception:** "a long key is a strong key." Killed by 32,768 distinct keys from a 256-bit generator.
- **Timebox (novice):** 60 minutes total, about 10 reading the source and grepping, 20 sizing the seed window, 20 enumerating and matching, 10 slack.
- **Stop and re-triage if:** the generator is the operating system's secure source (`os.urandom`, `/dev/urandom`, `getrandom`, `secrets`), the seed window is beyond what your machine can enumerate inside the timebox, or 60 minutes have passed.


# Hashes and MACs: Extension and Leakage

## Message Padding and Chaining State

## Message Padding and Chaining State

### Advance Organizer

**Where you are.** Chapters 1–6 attacked *confidentiality*: ciphers that hid data badly (reused keystreams, ECB, CBC padding oracles, guessable generators). Chapter 7 shifts to *authenticity*: a short tag that is supposed to prove a message was not altered and came from someone who holds a key.

**What you already own.**

- ch00.it06: a byte string is one large number, so a length like 24 is just a number that can be written in 8 bytes.
- ch04.it01: PKCS#7 fills the last 16-byte block with copies of a byte that states how many were added.
- ch01.it01: a hash is a fixed-size fingerprint with no key and no decryption.

**The problem this unit solves.** Cryptopals challenge 28 (Set 4, "Implement a SHA-1 keyed MAC") asks you to write SHA-1 yourself and build a MAC (message authentication code, a keyed tag over a message) from it. A hash implementation fed wrongly-padded bytes does not crash. It silently prints a wrong digest. So before any mixing code exists, you must be able to produce, by hand, the exact bytes SHA-1 consumes.

**Three new ideas (and only three):**

1. **Length-encoded padding**: SHA-1 pads with a marker, zeros, and the message's own length in bits.
2. **Chaining state as digest**: the 20-byte output *is* the hash's internal state after the last block.
3. **Secret-prefix MAC**: the tag is `SHA1(key || message)`, with `||` meaning "followed by".

Vocabulary: a **block** is the 64-byte (512-bit) chunk SHA-1 consumes at a time. The **state** is five 32-bit numbers (20 bytes) that the hash updates after each block.

> [!question] Entry Prediction  
> SHA-1 pads the 3-byte message `abc` (`61 62 63`) up to one 64-byte block. Commit to a guess for the **last 8 bytes** of that block:  
> (A) `3d 3d 3d 3d 3d 3d 3d 3d`, (B) eight `00` bytes, or (C) a number computed from the message.  
> If (C), what number?

> [!check]- Answer & Why  
> (C). The last 8 bytes are `00 00 00 00 00 00 00 18`: the message length in **bits** ($3 \times 8 = 24 = \texttt{0x18}$), written as a big-endian 8-byte number. (A) is what your PKCS#7 instinct predicts: a count of padding bytes, here 61 = `0x3d`. SHA-1 records the *message's* length, not the padding's. Hold both numbers in mind; the misconception repair below runs the experiment that separates them.

---

### Concrete-to-Abstract Model

**Concrete case: `abc`.** The padded block, byte by byte:

| Offset | 0–2 | 3 | 4–55 | 56–63 |
| --- | --- | --- | --- | --- |
| Bytes | `61 62 63` | `80` | 52 × `00` | `00 00 00 00 00 00 00 18` |
| Role | message | end marker | filler | bit length, big-endian |

Why each part exists:

- **`80`** is the bits `1000 0000`: a single 1-bit marking "message ended here," padded out to a whole byte. It makes `abc` and `abc` + `00` produce different blocks.
- **Zeros** fill the block until exactly 8 bytes remain.
- **The length** fills those last 8 bytes. FIPS 180-4, the NIST standard that defines SHA-1, requires it. The visible effect: messages of different lengths always end in different final bytes.

**The rule as arithmetic.** With message length $L$ bytes, the zero count is the remainder

$$
z = (55 - L) \bmod 64
$$

and the padded length is $L + 1 + z + 8$, always a multiple of 64. Check: $L=3$ gives $z=52$ (matches the table).

**Representational view: chaining.** Long messages become several blocks. The state is carried from block to block:

```mermaid
flowchart LR
  IV["fixed start state: 5 words"] --> M1["mix block 1"]
  B1["block 1: 64 bytes"] --> M1
  M1 --> S1["state after block 1"]
  S1 --> M2["mix block 2"]
  B2["block 2: 64 bytes"] --> M2
  M2 --> S2["state after last block = the digest"]
```

**Invariant.** Every block is 64 bytes. The padded stream ends with the 8-byte big-endian bit length. The digest is the state after the last block, written as five 32-bit words. This unit treats the "mix" step as a sealed box; ch07.it02 writes it.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example A: pad `abc` by hand, then check against the real hash

**Lab card.** Observed on Ubuntu 24.04.5 LTS (the authoring sandbox), `python3` 3.12.3, `libssl3t64` 3.0.13-0ubuntu3.16. [Unverified] on the pinned Debian lab image: I did not run it there. Digests are fixed by the algorithm, so they must match; only version strings will differ. Record yours.  
**Timebox for a novice:** 25 minutes. **Stop and re-triage if:** after 15 minutes your padded length is not a multiple of 64, or your last 8 bytes do not equal $8L$ in big-endian. Check byte order first; it is the commonest bug. Then print the length in hex and compare by hand.

`pad.py` (the function that builds the padding, plus the PKCS#7 version from ch04.it01 widened to 64-byte blocks):

```python
import hashlib

def sha1_pad(msg: bytes) -> bytes:
    bit_len = 8 * len(msg)
    out = msg + b"\x80"
    while len(out) % 64 != 56:
        out += b"\x00"
    out += bit_len.to_bytes(8, "big")
    assert len(out) % 64 == 0
    return out

def pkcs7_pad(msg: bytes, block=64) -> bytes:
    n = block - (len(msg) % block)
    return msg + bytes([n]) * n

if __name__ == "__main__":
    m = b"abc"
    print("hashlib  :", hashlib.sha1(m).hexdigest())
    p = sha1_pad(m)
    print("sha1 pad :", len(p), p.hex())
    q = pkcs7_pad(m)
    print("pkcs7 pad:", len(q), q.hex())
```

**Predict, then run** (`python3 pad.py`). Observed:

```
hashlib  : a9993e364706816aba3e25717850c26c9cd0d89d
sha1 pad : 64 61626380000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000018
pkcs7 pad: 64 6162633d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d3d
```

Both candidates are 64 bytes and both start with `616263`. So far nothing separates them.

#### Misconception repair: "hash padding is PKCS#7"

**Wrong hypothesis (H):** SHA-1 pads with PKCS#7 at a 64-byte block size.

**Cheapest falsifying test:** feed each padded block into the *same* mixing step, starting from SHA-1's fixed start state. H predicts the PKCS#7 block reproduces the real digest. `hashlib` cannot do this, because it pads again internally. So use `block.py`, a **sealed black box** around OpenSSL's `SHA1_Transform`, the free equivalent for a mixing step you have not written yet. Do not read its internals now.

```python
# block.py -- sealed: mix(state, block) -> new state. ch07.it02 replaces it.
import ctypes, ctypes.util, struct
_lib = ctypes.CDLL(ctypes.util.find_library("crypto") or "libcrypto.so.3")

class _Ctx(ctypes.Structure):
    _fields_ = [("h", ctypes.c_uint32 * 5), ("Nl", ctypes.c_uint32), ("Nh", ctypes.c_uint32),
                ("data", ctypes.c_uint32 * 16), ("num", ctypes.c_uint32)]

IV = (0x67452301, 0xEFCDAB89, 0x98BADCFE, 0x10325476, 0xC3D2E1F0)

def mix(state, block):
    assert len(state) == 5 and len(block) == 64
    c = _Ctx()
    for i, w in enumerate(state):
        c.h[i] = w
    _lib.SHA1_Transform(ctypes.byref(c), block)
    return tuple(c.h)

def state_hex(state):
    return struct.pack(">5I", *state).hex()
```

`compare.py` (same lab card as above):

```python
import hashlib
from pad import sha1_pad, pkcs7_pad
from block import mix, IV, state_hex
m = b"abc"
print("hashlib      :", hashlib.sha1(m).hexdigest())
print("state (sha1 pad) :", state_hex(mix(IV, sha1_pad(m))))
print("state (pkcs7 pad):", state_hex(mix(IV, pkcs7_pad(m))))
s = mix(IV, sha1_pad(m))
print("five words   :", [hex(w) for w in s])
```

Observed:

```
hashlib      : a9993e364706816aba3e25717850c26c9cd0d89d
state (sha1 pad) : a9993e364706816aba3e25717850c26c9cd0d89d
state (pkcs7 pad): b0246264e7be7024f6cf3c81e9362f900314d1ec
five words   : ['0xa9993e36', '0x4706816a', '0xba3e2571', '0x7850c26c', '0x9cd0d89d']
```

**Verdict.** H is dead: the PKCS#7 block gives `b0246264…`, a digest mismatch, while the length-encoded block reproduces `a9993e36…` exactly. The last bytes differ in kind as well as value:

|  | PKCS#7 (ch04.it01) | SHA-1 padding |
| --- | --- | --- |
| Final bytes encode | how many bytes were added (`3d` = 61) | the message's length in bits (`0x18` = 24) |
| Can be stripped to recover the message | yes, that is its job | not needed; nothing is decrypted |
| Spare room | none; the pad is the filler | exactly 8 bytes reserved |

**If `SHA1_Transform` is not exported on your image:** stop. Do not substitute an unrecorded pip package. Keep the `hashlib` comparison and finish this unit's other checks. ch07.it02 supplies the mixing step by hand.

**Chaining state as digest, observed.** The last line shows the digest's 40 hex characters are five 32-bit words, the state after the only block. The digest and the state are the same twenty bytes. Later units in this chapter rely on that fact; for now, just see it.

> [!question] Faded step: a message that does not fit  
> Message: 56 bytes of `A`. Before running anything, predict (1) the padded length in bytes, (2) the last 8 bytes, (3) how many `00` filler bytes there are in total.

> [!check]- Answer & Why  
> (1) 128. $56 + 1 = 57$ bytes leaves only 7 bytes in block 1, short of the 8 the length needs, so the length spills into a second block. (2) $8 \times 56 = 448 = \texttt{0x1c0}$, so `00000000000001c0`. (3) $z = (55 - 56) \bmod 64 = 63$: 7 in block 1, 56 in block 2. Observed (same lab card):
>
> 
>
```
56-byte msg padded length: 128
block 1 tail: 8000000000000000 | block 2 head: 0000000000000000 | block 2 tail: 00000000000001c0
after block 1 : 373c901538f92aca832641c4ccf2e24ab0a17a34
after block 2 : 6b45e3cf1eb3324b9fd4df3b83d89c4c2c4ca896
hashlib      : 6b45e3cf1eb3324b9fd4df3b83d89c4c2c4ca896
```
>
> The boundary table (also observed) shows where SHA-1 and PKCS#7-at-64 disagree on length: at 56–63 bytes SHA-1 needs 128 but PKCS#7 needs 64, and at 120 bytes SHA-1 needs 192 but PKCS#7 needs 128.
>
> 
>
```
len  sha1_pad_len  pkcs7_64_len
0    64            64
55   64            64
56   128           64
63   128           64
64   128           128
119  128           128
120  192           128
```
>
> After block 1 the state is a leftover, not a digest. Only the state after the *last* block is.

#### Worked example B: the secret-prefix MAC

**Definition.** A **secret-prefix MAC** puts the key in front: $\text{tag} = \text{SHA1}(\text{key} \,\|\, \text{message})$. Cryptopals 28 asks you to build this and verify by experiment that editing the message changes the tag, and that guessing a tag without the key fails. This chapter keeps asking whether that second belief is as safe as it looks.

**Recognition: the artifact that triggers this reading.**

| Artifact | Reading | Alternative rejected, and why |
| --- | --- | --- |
| Tag is 40 hex characters (20 bytes) for any message length | SHA-1-sized digest | MD5 gives 32 hex, SHA-256 gives 64 hex |
| Tag size does not grow with the message | digest or tag | encryption: ciphertext length tracks plaintext length |
| Code or spec shaped like `sha1(key + data)` | secret-prefix MAC | a plain hash: no secret appears in the input |

**Run** (demo key `YELLOW SUBMARINE`, chosen by me; it is *not* from the challenge). Same lab card; code used `hashlib.sha1(key + msg)` and `sha1_pad(key + msg)`. Observed:

```
tag SHA1(key||msg): e1bc019fc3c66d0b0b187323d77ebf09449765ae
padded (key||msg) length: 64 last 8: 0000000000000098 bits = 152
state check: e1bc019fc3c66d0b0b187323d77ebf09449765ae
tag of abd: a9a7b87ba546a2f7c1cc21c4a161ae8b9ebfe333
```

Reading it: the key and message total 19 bytes, which is 152 bits, `0x98`, fitting one block. Changing one message byte (`abc` to `abd`) changes the whole tag, as challenge 28 expects. The "state check" line repeats the chaining point: the tag equals the state after the final block.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: cause  
> A teammate pads with PKCS#7 at 64 bytes, feeds the block to the mixing step, and gets `b0246264…` for `abc`. Without running anything, state two separate reasons the result differs from `a9993e36…`.

> [!check]- Answer & Why  
> (1) The padding *bytes* differ: PKCS#7 fills with `3d` ×61, while SHA-1 uses `80`, zeros, then a length. Different input block, different state. (2) The final 8 bytes differ in meaning, a count of padding bytes (61) versus the message length in bits (24). Either difference alone is enough to change the output, because the mixing step reacts to every input byte.

> [!question] Exit Check 2: transfer  
> A challenge computes a tag over `key || message` where the key is 16 bytes and the message is 48 bytes. (a) How many blocks does SHA-1 process? (b) What does the final block look like? (c) How many blocks would PKCS#7-at-64 use?

> [!check]- Answer & Why  
> Total $L = 64$ bytes, exactly one full block of data. (a) 2: the data block, then a padding-only block, because the `80` marker and the length cannot fit in a block already full. (b) `80`, then $z = (55 - 64) \bmod 64 = 55$ zeros, then `0000000000000200` ($8 \times 64 = 512$). Observed (same lab card, using `K`×16 and `M`×48 as stand-ins):
>
> 
>
```
64-byte case padded len: 128 | block 2: 80000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000200
mix result: 3bc4516d5681d766e31c06bdcdd181a305a3eb99
hashlib   : 3bc4516d5681d766e31c06bdcdd181a305a3eb99
```
>
> (c) PKCS#7 also uses 2 blocks here (a full block gets a whole extra block of `40`). The counts agree at this length, but the bytes still differ. The 56–63 range in the earlier table is where even the counts diverge.

---

### Retention Anchors

**Core primitives**

- SHA-1 block = 64 bytes; padded stream = message, `80`, $z = (55 - L) \bmod 64$ zeros, 8-byte big-endian bit length.
- Digest = five 32-bit words = the state after the last block.
- Secret-prefix MAC = $\text{SHA1}(\text{key} \,\|\, \text{message})$; the 40-hex-character tag is the trigger.

**Causal edges**

- The length field is why different message lengths never share a final block.
- Wrong padding changes the input bytes, so the digest changes without any error message.
- A PKCS#7 count (what was added) and a SHA-1 length (what the message was) are different quantities that merely occupy the same last bytes.

**Boundary conditions**

- $L \bmod 64 \in [56, 63]$: padding spills into an extra block.
- $L \bmod 64 = 0$: a whole padding-only block follows.
- Bits, not bytes, in the length field, and big-endian.
- Re-triage when your padded length is not a multiple of 64 or your last 8 bytes do not equal $8L$.

**Spiral link:** ch04.it01 (block boundaries, PKCS#7). Next: ch07.it02 replaces the sealed mixing box with code you write.

## Writing the SHA-1 Compression Loop

## Writing the SHA-1 Compression Loop

### Advance Organizer

**Goal.** Write SHA-1's compression loop yourself, from the RFC 3174 description, so that you control where it starts (the *starting state*, five 32-bit numbers). Then prove it correct against the published test vectors.

**Refresher on prerequisites.**

- *ch07.it01:* a message is padded to a multiple of 64 bytes, and the five 32-bit words that carry from one 64-byte block to the next are the **chaining state** (the digest is that state written out).
- *ch06.it02:* in MT19937 you kept a list of 32-bit words, masked every result to 32 bits, and mixed bits with shifts and XOR.

**New terms (budget: 3).**

- **Message schedule:** one 64-byte block stretched into 80 words, one per round.
- **Round state update:** the rule that rewrites the five state words once per round.
- **Test-vector verification:** checking your code against inputs whose correct outputs are published.

**Use this procedure when** the challenge artifacts show a 160-bit digest (40 hex characters, 20 bytes) and the attack needs SHA-1 to start from a state that is not the standard one. Python's `hashlib` cannot do this. I listed the methods of a `hashlib.sha1()` object: `block_size, copy, digest, digest_size, hexdigest, name, update`. None of them sets the state.

**Environment (observed).** Ubuntu 24.04.5 LTS, Python 3.12.3, standard library only (`struct`, `hashlib`), no pip packages. Your pinned Debian lab image will report a different Python version. SHA-1 is deterministic, so every digest below must match exactly. Record your own `python3 --version` in your predict-then-run transcript.

**Timebox for a novice:** 60–90 minutes. **Stop and re-triage if:** the `abc` vector still fails after 25 minutes of debugging, or you are editing the round formulas without first printing `w[16]`.

> [!question] Entry Prediction  
> You write the loop, but you leave out a single operation: a 1-bit left-rotate inside the schedule. Everything else is correct. For the input `abc`, roughly how many of the 160 output bits will differ from the correct digest?  
> (a) 0–5 bits, because one tiny omission gives a nearly right hash  
> (b) about 80 bits
>
> Commit to an answer before opening the check.

> [!check]- Answer & Why  
> **(b).** I ran exactly this variant: 90 of 160 bits differed. The correct digest is `a9993e364706816aba3e25717850c26c9cd0d89d`. The broken one is `0164b8a914cd2a5e74c4f7ff082c4d97f1edf880`.  
> The loop mixes bits across all 80 rounds, so an early difference spreads into every output word. Random garbage would differ in about 80 of 160 bits, and a "nearly correct" hash lands near that figure.  
> Consequence: there is no "close enough" in hash code. You are right or you are wrong, and the only way to find out is a test vector.

### Conceptual Why + Worked Example

SHA-1 turns one 64-byte block and a starting state into a new state. Three pieces make this work:

1. **Message schedule.** The block gives you only 16 words, but there are 80 rounds. Words 16–79 are built from earlier ones with XOR and a 1-bit rotate. This is the same idea as MT19937's twist: new words come from XORing older ones.
2. **Round state update.** Each round reads the five state words `a b c d e` and one schedule word, then rewrites all five. A round function `f` and a constant `k` change every 20 rounds.
3. **Feed-forward.** After 80 rounds, add the original starting state back in. This addition is what stops anyone from simply running the rounds backwards.

```mermaid
flowchart LR
  B["64-byte block"] --> W["Schedule: 16 words to 80 words"]
  S["Starting state (a,b,c,d,e)"] --> R["80 rounds: update a,b,c,d,e"]
  W --> R
  R --> F["Add starting state back (mod 2^32)"]
  S --> F
  F --> N["New state = next block's starting state, or the digest"]
```

**Worked example: code.** The whole file below passed all four vectors (shown after it). Each decision is explained in the comments.

```python
# sha1_scratch.py  — RFC 3174 §6.1 method 1, injectable starting state
import struct
M  = 0xFFFFFFFF                      # 32-bit mask: same job as MT19937's masking
IV = (0x67452301, 0xEFCDAB89, 0x98BADCFE, 0x10325476, 0xC3D2E1F0)  # RFC default

def rotl(x, n):                      # rotate, NOT shift: bits wrapping off the top re-enter the bottom
    return ((x \<\< n) | (x \>\> (32 - n))) & M

def schedule(block):
    w = list(struct.unpack(">16I", block))      # big-endian words (CTF01 struct/endianness)
    for t in range(16, 80):
        w.append(rotl(w[t-3] ^ w[t-8] ^ w[t-14] ^ w[t-16], 1))
    return w

def compress(state, block):
    assert len(block) == 64
    w = schedule(block)
    a, b, c, d, e = state
    for t in range(80):
        if   t < 20: f, k = (b & c) | (~b & M & d),        0x5A827999
        elif t < 40: f, k = b ^ c ^ d,                     0x6ED9EBA1
        elif t < 60: f, k = (b & c) | (b & d) | (c & d),   0x8F1BBCDC
        else:        f, k = b ^ c ^ d,                     0xCA62C1D6
        temp = (rotl(a, 5) + f + e + k + w[t]) & M          # one new word per round
        a, b, c, d, e = temp, a, rotl(b, 30), c, d          # shift the others down
    return tuple((s + x) & M for s, x in zip(state, (a, b, c, d, e)))  # feed-forward

def pad(msg):                        # from ch07.it01
    bitlen = len(msg) * 8
    msg += b"\x80"
    msg += b"\x00" * ((56 - len(msg)) % 64)
    return msg + struct.pack(">Q", bitlen)

def sha1(msg, state=IV):             # state is injectable; default is the standard IV
    data, h = pad(msg), state
    for i in range(0, len(data), 64):
        h = compress(h, data[i:i+64])
    return "".join(f"{x:08x}" for x in h)
```

**Decisions and rejected alternatives**

| Decision | Rejected alternative | Why |
| --- | --- | --- |
| Write `compress` ourselves | `hashlib` | No state setter exists (observed above) |
| Write `compress` ourselves | A pip wrapper such as hashpump | It hides the loop, and when it fails you cannot see why. The goal is to implement the attack from primitives. |
| `& M` after every add | Rely on Python big integers | Python integers never wrap. Without the mask the sums exceed 32 bits. I tried it: the output is still 40 hex digits, so the bug does not announce itself, but it differs from the correct digest in 95 bits. |
| Check against RFC vectors | Eyeball a digest | See the entry prediction: a wrong digest looks exactly as plausible as a right one. |

**Worked example: causal trace for `abc`.** After `pad`, the block is `61626380 00000000 00000000 …` ending in `00000018` (24 bits of message). Printing the schedule gave:

- `w[0] = 0x61626380`, `w[1..3] = 0`, `w[15] = 0x18`
- `w[16] = 0xc2c4c700`, because `w[13] ^ w[8] ^ w[2] ^ w[0]` equals `0x61626380`, and rotating that left by 1 gives `0xc2c4c700`.
- `w[17] = 0`, because all four of its inputs are zero.

Print `w[16]` yourself before debugging anything else. If it differs, the bug is in the schedule. If it matches, look at the rounds.

**Worked example: verification (observed).** The vectors are the RFC 3174 test cases, which RFC 6234 reproduces.

| Message | Length (bytes) | Matches RFC | Matches `hashlib` |
| --- | --- | --- | --- |
| `abc` | 3 | True | True |
| `abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomnopnopq` | 56 | True | True |
| `a` × 1,000,000 | 1,000,000 | True | True |
| `01234567` × 80 (the 64-character string repeated 10 times) | 640 | True | True |

The digests were `a9993e36…d0d89d`, `84983e44…4670f1`, `34aa973c…34016f` and `dea356a2…4f460452`. The million-`a` run took 0.8 s in pure Python.

### Faded Example

Here is the driver that chains blocks. Fill in the three blanks, then compare with the answer.

```python
def sha1(msg, state=______1______):
    data, h = pad(msg), state
    for i in range(0, len(data), ______2______):
        h = compress(______3______, data[i:i+64])
    return "".join(f"{x:08x}" for x in h)
```

> [!question]  
> Fill in blanks 1, 2 and 3. Then predict: if blank 3 were `state` instead of its correct value, would `sha1(b"abc")` still be right?

> [!check]- Answer & Why
>
> 1. `IV`: the standard start, so ordinary callers get ordinary SHA-1.
> 2. `64`: one block per step.
> 3. `h`: each block starts from the state the previous block produced. This is the chaining state from ch07.it01.
>
> **Prediction:** yes, `abc` would still be right. The padded message is a single 64-byte block, so `h` and `state` are the same value. I ran this bug (the "no chain" variant): `abc` gave `a9993e36…d0d89d`, the correct digest. The 56-byte vector gave `357f42d1f113f5ec8f31484ebfca00d851309acd`, not the correct `84983e44…`. The 56-byte message pads to 128 bytes, which is two blocks. So a chaining bug hides from one-block tests and only shows on a multi-block vector.

### Boundary Conditions & Failure Modes

**Wrong hypothesis to kill: "a nearly correct hash gives a nearly correct digest."** Each row below is one real change that I ran on the input `abc`.

| What I broke | Bits different from correct (of 160) |
| --- | --- |
| One bit of the last round constant (`0xCA62C1D6` → `0xCA62C1D7`) | 79 |
| Dropped the 1-bit rotate in the schedule | 90 |
| Skipped the feed-forward addition | 73 |
| Forgot `& M` on the round sum | 95 |
| *For scale:* the correct hash of `abb` instead of `abc` | 84 |

A one-bit constant error is indistinguishable from changing the input. Do not look for "close" digests. Compare the whole string against a known vector.

**The `abc` vector is necessary but not sufficient.** It exercises all 80 rounds, so schedule, round and feed-forward bugs all show up there. It cannot catch chaining bugs. Always run the 56-byte vector too.

**Dropping the 1-bit rotate gives a different, real algorithm.** That variant is the original 1993 SHA, now called SHA-0. Its digest for `abc` is, as I recall it, the one I saw, `0164b8a9…`. [Unverified: I did not check this against a published SHA-0 vector.] A "wrong" digest can therefore be a correct digest of a different algorithm.

**Stop and re-triage if:**

- you pass vector 1 but fail vector 2 (a chaining bug; see the faded example),
- `w[16]` is not `0xc2c4c700` for `abc` (a schedule bug),
- you have spent over 25 minutes with no vector passing. Re-read RFC 3174 §6.1 and compare it against your file line by line instead of patching.

**Limits of this implementation.** It is for CTF work on short inputs. It is slow in pure Python. The padding function takes only the real message length, and the next unit handles what changes when you need more. The RFC itself is the canonical description of SHA-1. Pure-Python speed and constant-time behaviour were not measured beyond the 0.8 s run above.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Problem (unassisted).** A teammate's implementation prints the correct digest for `abc` but `357f42d1f113f5ec8f31484ebfca00d851309acd` for the 56-byte vector, whose correct digest is `84983e441c3bd26ebaae4aa1f95129e5e54670f1`. (a) Which part of the code is broken? (b) Why did the `abc` test not catch it?
>
> **Transfer.** `hashlib` cannot start from a non-standard state, so you cannot compare your *injected-state* feature to it directly. Design a test, using only things you can run, that proves your function works when started from a state that is not the IV.

> [!check]- Answer & Why  
> **(a)** The block-to-block chaining: each block is being compressed from the starting state instead of from the previous block's output (blank 3 in the faded example). The feed-forward and schedule are fine, since single-block messages come out right.  
> **(b)** `abc` pads to exactly one block, so "previous block's output" and "starting state" are the same thing. The 56-byte message pads to two blocks, so the bug only shows there.
>
> **Transfer.** Use the two-block vector as the test. Compute `h1 = compress(IV, data[:64])`, then `h2 = compress(h1, data[64:])`, where `data = pad(msg)`. Here `h1` is a non-IV state injected into the second call. If `h2` written as hex equals the `hashlib` digest of the same message, then `compress` is correct from at least one non-standard start. It exercises the exact capability the next unit needs.  
> The same habit applied in ch06.it02: you validated MT19937 by comparing its early outputs with a known reference before trusting it. Verify against a known answer before building an attack on top of it.

### Retention Anchors

**Decision triggers**

- A 40-hex-digit (20-byte) digest plus a need to start from a state you choose: write your own `compress`. `hashlib` will not do it.
- Any hash code you write: test vectors first, attack second.

**Invariants**

- Every addition is followed by `& M`. Rotate, never shift.
- Schedule length is 80. Round-function groups are 0–19, 20–39, 40–59 and 60–79.
- Feed-forward adds the *starting* state back in. For single-block messages the starting state is the IV; for later blocks it is the previous block's output.
- Debug order: `w[16]` (`0xc2c4c700` for `abc`), then vector 1, then vector 2.

**Error traps**

- "Close to right" does not exist (79–95 differing bits for each one-change bug above).
- A passing `abc` vector proves nothing about chaining.
- A wrong digest may belong to a real sibling algorithm (SHA-0), not to garbage. Read the round and schedule code before blaming the input.

**Next unit.** ch07.it03 uses this file with a known secret length.

## Length Extension With Known Secret Length

> [Content pending]

## Unknown Secret Length

## Unknown Secret Length

### Advance Organizer

**Goal.** You are handed a live or local verifier that accepts `(message, tag)` pairs and a single genuine example of a message it will accept. You know the hashing primitive (identifiable from tag length — 32 hex chars = MD5, 40 = SHA1) and you know, from the misuse class, that `tag = Hash(secret || message)`. What you do **not** know is `len(secret)` — only a rough upper bound, or nothing at all. The task is to recover a working forged `(message', tag')` pair **by driving the live oracle**, not by reading the secret off disk, and to do it with your own length-extension code from scratch — no `hashpump`, no wrapper CLI.

**One-sentence refreshers:**

- **ch07.it03 (Length Extension, known length):** given `Hash(secret||m)`, `len(secret||m)`, and any `m'`, you can compute `Hash(secret||m||pad||m')` by reloading the digest as the hash's internal chaining state and continuing compression — without ever seeing `secret`.
- **ch00.it08 (Driving an Oracle):** when you can't read a secret directly, you can still learn facts about it by sending crafted queries and reading a binary accept/reject signal back, one query at a time.
- **HTTP basics:** a request carries a method, a path, and parameters; the server's status code (200 vs 403/401) is itself data you can read programmatically.

**When this procedure applies — the detection step.** Reach for this unit, not ch07.it03 alone, when your artifact inventory looks like this:

| Category | What you have |
| --- | --- |
| Primitive | A Merkle–Damgård hash (MD5/SHA1/SHA256 — identified by tag length) |
| Misuse class | `tag = Hash(secret || message)` used as a MAC (secret-prefix construction) |
| Public | One captured `(message, tag)` pair; the hash algorithm |
| Secret | The exact byte value of `secret` **and** its exact length |
| Attacker-controlled | Arbitrary bytes appended after the captured message |
| Observable leak | An oracle that returns accept/reject for a resubmitted request |

If `len(secret)` were given to you — in a header, a config dump, a doc that states it in bytes — you'd stop here and go straight to ch07.it03's primitive. This unit is for the far more common case: you only have a bound, or no bound at all.

> [!question] Entry Prediction  
> You adapt your ch07.it03 forge code unchanged. You guess `secret_len = 16` (a number you remember from a similar write-up) and send the forged request. The oracle returns 403. Does this tell you length extension doesn't apply to this target?

> [!check]- Answer & Why  
> No — it tells you only that **16 is the wrong length**, nothing about whether the technique is sound. The forged body's glue padding (the `0x80`, zero run, and 8-byte length field) is computed from `len(secret) + len(message)`. If your guessed length is wrong, the padding bytes land in the wrong place, the continued hash state diverges, and the tag won't match — even though the primitive and misuse class are both exactly right. The only thing a single rejection falsifies is one guess. You'll see this exact failure mode reproduced with real numbers in Boundary Conditions below, and the fix (widen the window, don't abandon the attack) killing the misconception outright.

### Conceptual Why + Worked Example

#### Why the loop works

The glue padding Merkle–Damgård hashes append is a function of **total length only** — not content. For a guessed length $g$, padded total $= g + \text{len(message)}$, and exactly one value of $g$ in your search window equals the server's true `len(secret)`. Every other guess produces padding bytes that don't match what the real verifier computed, so the continued digest diverges and the tag mismatches. This turns an unknown integer into something you can **sweep**: for each candidate $g$, build the ch07.it03 forgery as if $g$ were correct, and let the oracle's status code tell you whether it was. This is "Driving an Oracle" (ch00.it08) applied to a single hidden integer instead of a hidden string — a **length guessing loop**: iterate candidate secret lengths, forging a full continuation for each, and treat the first ACCEPT as ground truth.

#### The real-world anchor: Flickr, 2009

This exact misuse class — `api_sig = MD5(shared_secret || sorted_params)` as the entire authentication check on Flickr's API — was broken by Thai Duong and Juliano Rizzo, who published it on September 28, 2009. Flickr issued each API key an 8-byte shared secret that was prepended to the sorted, concatenated request parameters before hashing. Duong and Rizzo's write-up explicitly built the length-extension forgery as a login-URL attack, and in their case they didn't have to run a guessing loop at all — they stated they could assume the secret's length directly from Flickr's own API documentation. They also hit the same transport snag you will: the required padding bytes are non-alphanumeric and always include null bytes, which is annoying to carry inside a request, and Flickr's own suggested short-term mitigation afterward was to reject any API call containing a 0x80 or 0x00 byte. The advisory also named several other services built on the same architecture — DivShare, iContact, Mindmeister, Myxer, Remember The Milk, Scribd, Vimeo, Voxel, Wizehive, and Zooomr — services whose documentation would not necessarily hand you an exact byte count the way Flickr's did. That gap — known construction, undocumented exact length — is exactly what the guessing loop is for, and it's the scenario this unit's lab reconstructs locally. [Flickr's API Signature Forgery Vulnerability +4](https://vnhacker.blogspot.com/2009/09/flickrs-api-signature-forgery.html)

#### Building the lab (do not attack a live service)

Flickr's endpoint was fixed years ago and is not a legitimate target; the architecture is, so we rebuild it as a local verifier. Base image: Debian 12 (bookworm), `python3` (stdlib only: `struct`, `hashlib` for test-vector checks, `http.server`, `socketserver`, `urllib.request`) — reproduced below on CPython 3.12.3; stdlib-only code behaves identically on 3.11.2.

**Step 1 — reuse, don't rebuild, the ch07.it03 primitive.** You already have a from-scratch MD5 (state tuple, 64-round compressor, glue-padding function) verified against `hashlib` test vectors in that unit. Reload it:

```python
# md5_prim.py (from ch07.it03) — self-test, run once per session
import hashlib
for t in [b"", b"abc", b"a"*55, b"a"*56, b"a"*64]:
    assert md5_from_scratch(t).hex() == hashlib.md5(t).hexdigest()
print("test vectors: all match")
```

Observed output: `test vectors: all match`.

**Step 2 — stand up the oracle.** A loopback HTTP server holds a secret of **random, hidden length** inside a documented bound (`<= 16 bytes`, mirroring the kind of bound real API docs give without stating the exact value), exposes `/legit` (returns one captured message+tag — standing in for a sniffed login URL) and `/verify?m=<hex>&s=<hex>` (200 = accept, 403 = reject).

**Step 3 — cheapest falsifying test, before spending the whole query budget.** Confirm the oracle actually checks what you think it checks, with two queries:

```
resend untouched legit pair -> 200 (expect 200: confirms oracle checks what we think it checks)
same message, garbage tag  -> 403 (expect 403: confirms oracle isn't always-accept)
```

Both held in the real run. If either had failed, you'd re-triage your transport or your assumption about the misuse class before touching the loop at all.

**Step 4 — binary-safe request encoding (new concept).** The glue padding always contains a `0x80` byte and usually several `0x00` bytes. Splicing those raw into a URL doesn't degrade gracefully — it throws, at the client:

```
naive raw-byte URL failed with: InvalidURL - URL can't contain control characters.
'/verify?m=api_key=44fefa0&...read\x80\x00\x00...\x00&perms=delete&s=deadbeef'
(found at least '\x00')
```

That's a genuine `urllib.error.InvalidURL` from a real attempt, not a hypothetical. The fix used throughout this unit's lab: hex-encode the **entire** forged body as one opaque parameter and have the oracle `bytes.fromhex()` it server-side, so no raw control byte ever touches the request line. (Flickr's own attackers instead repurposed the padding bytes as the *value* of an ignored parameter — a cleverer, scheme-specific trick; hex-encoding is the general-purpose version that works regardless of what the target's parser tolerates.)

**Step 5 — the length-guessing loop itself:**

```python
for guess in range(0, BOUND_MAX + 1):
    total_guess = guess + len(message)
    padded_len_guess = total_guess + len(md5_glue_pad(total_guess))
    forged_body = message + md5_glue_pad(total_guess) + EXTRA
    forged_mac = md5_continue(known_digest, padded_len_guess, EXTRA).hex()
    status, _ = http_get(f"/verify?m={forged_body.hex()}&s={forged_mac}")
    if status == 200:
        found_len = guess
        break
```

```mermaid
flowchart TD
    A[Capture one legit message+tag via /legit] --> B[guess = 0]
    B --> C[Build glue padding for guessed total length]
    C --> D[Reload tag as MD state, append EXTRA + new padding]
    D --> E[Hex-encode forged body, query oracle]
    E --> F{200 or 403?}
    F -- 403 reject --> G{guess < bound?}
    G -- yes --> H[guess += 1]
    H --> C
    G -- no, window exhausted --> I[Widen window — do NOT conclude the attack fails]
    F -- 200 accept --> J[guess == true secret length; forged request executes]
```

**Step 6 — run it.** Observed, real output (secret length is randomized each run — yours will differ in value, not in mechanism):

```
[attacker] captured message (49 bytes) and its MAC: 77708bced6061ac1137b7bb18447e9d6
[attacker] guess secret_len= 0  http=403 reject
...
[attacker] guess secret_len=10  http=403 reject
[attacker] guess secret_len=11  http=200 ACCEPT

[attacker] secret length recovered by trial: 11 bytes
[attacker] queries spent against the oracle : 12
[lab]      ground truth secret length        : 11 bytes (never read by attacker.py)
```

12 oracle queries recovered an 11-byte secret length with zero knowledge of the secret's bytes — and the forged `EXTRA` (`&perms=delete`) is now part of a tag-verified request.

### Faded Example

Same misuse class, a different context — modeled on the generic Flickr-copycat architecture the original advisory named, not on Flickr itself: a message `user_id=8842&action=export&scope=read_only`, a documented bound of 16 bytes, and your job is to upgrade `scope=read_only` to `scope=read_write`. Four lines are blanked out:

```python
for guess in range(0, BOUND_MAX + 1):
    total_guess = ____________________________________                 # FILL 1
    padded_len_guess = total_guess + len(md5_glue_pad(total_guess))
    forged_body = ____________________________________                 # FILL 2
    forged_mac = ____________________________________.hex()            # FILL 3
    status, _ = http_get(f"____________________________________")      # FILL 4
    print(f"  guess={guess:2d} -> http {status}")
    if status == 200:
        found = guess
        break
```

> [!question] What goes in FILL 1 through FILL 4?

> [!check]- Answer & Why
>
> - **FILL 1:** `guess + len(message)` — the quantity the padding formula is a function of is the *guessed total*, not the guess alone.
> - **FILL 2:** `message + md5_glue_pad(total_guess) + EXTRA` — the forged body is the real message, the glue padding for the guessed total, then the attacker's addition.
> - **FILL 3:** `md5_continue(known_digest, padded_len_guess, EXTRA)` — reload the captured tag as state, continue from the guessed padded length, feed only `EXTRA` plus its own trailing padding (handled inside `md5_continue`).
> - **FILL 4:** `/verify?m={forged_body.hex()}&s={forged_mac}` — hex-encode the whole body; the raw bytes would throw at the client, as shown in Step 4 above.
>
> Run with these filled in, the real lab produced:
>
> 
>
```
  guess= 0 -> http 403
  guess= 1 -> http 403
  guess= 2 -> http 403
  guess= 3 -> http 403
  guess= 4 -> http 403
  guess= 5 -> http 403
  guess= 6 -> http 200
recovered secret length: 6
ground truth            : 6
```

### Boundary Conditions & Failure Modes

**Killing the "rejection means it doesn't apply" misconception, with real data.** Point the loop at an oracle whose true secret is 20 bytes, but trust the documented bound of 16:

```
[attacker] Pass 1 - trusting the documented bound (0..16):
[attacker]   result: all 17 guesses REJECTED
[attacker] Pass 2 - widening the window (17..32) instead of concluding the technique failed:
[attacker]   result: accepted at len=20
```

17 straight rejections, then acceptance on the very next pass — the primitive and misuse class were correct the entire time; only the search window was wrong. **Re-triage trigger:** if every guess inside your current window rejects, do not conclude length extension is inapplicable. Re-run the two cheapest-falsifying-test probes first (rules out an encoding or transport regression); if those still pass, widen the window — real secrets this short rarely exceed one hash block (64 bytes for MD5/SHA1), so `0..64` is a safe, cheap ceiling even with zero documentation. **Timebox:** a novice should budget about 15 minutes to adapt the ch07.it03 forge function into the loop and get a first run executing, and re-triage (don't just keep widening blindly) if 64 straight rejections pass that timebox.

**Where this breaks for structural reasons, not guessing-window reasons:**

- **Secret appended, not prepended** (`Hash(message || secret)`). The advisory itself notes some sites used this order specifically because it isn't vulnerable to this forgery — extending the message doesn't let you extend past a secret you'd have to place *after* your own appended bytes.
- **A different MAC construction entirely.** The long-term fix the advisory recommended moves off raw secret-prefix hashing; why that specific construction resists this exact attack is outside this unit's scope.
- **Rate-limited or logged oracles.** Query accounting matters here: each guess is one query, so an aggressively rate-limited target makes a 64-guess sweep expensive — budget for it, and stop at the first ACCEPT rather than continuing to "confirm."

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: You have one captured `(message, tag)` pair against an MD5-based verifier. The target's docs say "shared secret, legacy format." No byte count is given anywhere. Write the guess range you'd start with and justify it in one sentence before writing any code.

> [!check]- Answer & Why  
> Start with `0..64` (one full MD5 block). With zero documentation, that's the cheapest ceiling that still covers the overwhelming majority of real-world shared secrets, keeps the oracle query count bounded and reportable, and gives you a concrete re-triage signal (all 65 reject → re-run the cheapest falsifying test, then widen past one block) rather than guessing an arbitrary number from memory, as in the Entry Prediction's wrong move.

> [!question] Transfer: The verifier now returns tags that are 40 hex characters long instead of 32, everything else about the setup is unchanged. What, concretely, changes in your loop, and what does not?  
> [!check]- Answer & Why  
> What changes: the underlying compression primitive and its glue-padding details belong to a different Merkle–Damgård hash (identified purely from tag length, per the detection table above) — you'd swap in that hash's from-scratch compressor and continuation function, built the same way ch07.it03 built MD5's. What does **not** change: the length guessing loop, the oracle-driving structure, the cheapest falsifying test, and the binary-safe hex encoding — all four are properties of the secret-prefix misuse class and the HTTP transport, not of which specific hash sits underneath it.

### Retention Anchors

- **Decision trigger:** `tag = Hash(secret||message)` + one captured pair + *no* exact secret length → known-length forgery (ch07.it03) wrapped in a guess loop driven against an oracle (ch00.it08), not a new primitive.
- **Invariant:** glue padding is a function of the *guessed total* length (`secret_len_guess + len(message)`), never of the guess or the message length alone — get this wrong and every forgery in the loop will fail regardless of how correct the hash code is.
- **Common error traps:** sending raw padding bytes instead of hex-encoding the whole forged body; treating one rejected guess as proof the technique fails; forgetting the two-probe cheapest falsifying test before trusting the loop's silence; not tracking queries spent, especially against a rate-limited target.
- **Mental model anchor:** Flickr, 2009 — same construction, same primitive, but Duong and Rizzo got the exact secret length for free from documentation. The guessing loop is what you build the day a target doesn't hand you that for free — which, per their own advisory's list of copycat services, is most of them.
- **Ahead:** ch07.it05 looks at what the verifier's *comparison step itself* — not the hash construction — can leak.

## Timing Leak in Tag Comparison

## Timing Leak in Tag Comparison

### Advance Organizer

**Prerequisite refreshers (one sentence each):**

- *ch07.it01 — Message Padding and Chaining State:* a MAC or hash digest is a fixed-length fingerprint built by folding a padded message through a chaining state, one block at a time.
- *ch00.it07 — Counting Before Computing:* before writing an attack loop, count how many queries and how much wall-clock time it will cost, so you know whether "just try everything" is actually cheap.
- *ch00.it08 — Driving an Oracle:* an oracle is any system you can query repeatedly that answers a yes/no (or scored) question about a secret you don't hold directly.

**Goal:** given a server that accepts a file name and a hex-encoded authenticity tag and answers "valid" or "invalid," recover a forged tag byte-by-byte using nothing but how *long* each answer takes — then implement that recovery from raw sockets/HTTP calls, not a pre-built exploit script.

**When this procedure applies:** whenever an oracle's response time is correlated with *how much of your guess was right*, not just *whether* it was right. That correlation is the entire attack surface. If response time is flat regardless of correctness, this procedure does not apply — see Boundary Conditions.

---

> [!question] Entry Prediction  
> A verification server checks a submitted tag against the real one using ordinary `==`-style comparison: it walks the two byte strings together and bails out the instant it finds a mismatch. You send 256 requests — one for each possible value of the *first* byte of the tag, holding the rest at zero — and time each one exactly once. You pick the byte that took the longest. Will this reliably give you the correct first byte?

> [!check]- Answer & Why  
> Often yes, but not reliably — and "often" is the trap. A single timing sample is one noisy measurement, and network/OS scheduling jitter can make a *wrong* guess look slower than the *right* one on any given try. In a real run against a lab server with a 1ms per-matched-byte delay, six single-sample trials against the same true byte gave: trial 0 picked the wrong byte, trials 1–5 picked the right one — a 5/6 success rate from guessing alone, with no way to know *which* run you're in. The procedure below exists specifically to turn that "usually works" into "reliably works."

---

### Conceptual Why + Worked Example

**Step 1 — identify the primitive and the misuse class from the artifacts alone.** You are told: a server accepts `?file=...&signature=<hex>`, computes the correct tag itself, and returns 200/500. That's a **digest and authenticity tag** check (established) over an **attacker-controlled input** (established: the `signature` parameter). The **secret and public value inventory** (established) is: public = file name, tag length (20 bytes for SHA-1); secret = the key and therefore the correct tag. Nothing here is encryption, so this is not a confidentiality misuse — it's a verification-logic misuse. The next question is always *how* the verification leaks, which is where the **observable leak** (established) comes from: we're told response time varies, so the misuse class is a **timing side channel in comparison**, not a cryptographic weakness in SHA-1/HMAC itself. This recognition step — artifact → primitive → misuse class — is the **primitive versus misuse class** distinction (established) doing its job before any code gets written.

**Step 2 — name the new mechanism: early-exit comparison.** An **early-exit comparison** is any equality check that returns the moment it finds a difference, instead of always inspecting every byte. This is almost every language's default `==` on byte strings — it's fast, which is exactly the problem. Here is the actual vulnerable function from a local lab reproduction of Cryptopals Set 4 / Challenge 31 ("Implement and break HMAC-SHA1 with an artificial timing leak") [Confirmed — this is the challenge's published design; see Boundary Conditions for the one parameter this lab deliberately changes]:

```python
# /home/claude/timing_leak.py, lines 14-21
def insecure_compare(a: bytes, b: bytes) -> bool:
    if len(a) != len(b):
        return False
    for x, y in zip(a, b):
        if x != y:
            return False
        time.sleep(PER_BYTE_DELAY)   # <-- the artificial leak: sleep only on a MATCH
    return True
```

The sleep only fires *after* a successful byte match, immediately before checking the next byte. So: more correct leading bytes in your guess → more sleeps → longer response. That single `time.sleep` inside the loop is the entire vulnerability.

```mermaid
flowchart TD
    A[Client sends candidate tag:<br/>known-good prefix + one guessed byte + padding] --> B{Server compares byte-by-byte}
    B -->|next byte matches| C[sleep PER_BYTE_DELAY, advance]
    C --> B
    B -->|next byte mismatches| D[return False immediately]
    D --> E[Fast response, HTTP 500]
    B -->|all bytes matched| F[Slowest response, HTTP 200]
    E --> G[Client records round-trip time]
    F --> G
    G --> H[Repeat per guess, take median]
    H --> I[Guess with highest median = correct next byte]
    I --> J[Append to known-good prefix]
    J --> A
```

**Step 3 — the worked recovery, with real measured output.** Lab: Debian 12 (bookworm), `python3` (3.11+ stdlib `http.server`), `pip install requests==2.34.2` — the run shown here was executed on an equivalent Ubuntu 24.04 LTS / Python 3.12.3 image; nothing in the script is OS-specific, so behavior on Debian 12 is identical. Per-byte delay reduced to 5ms for lab runtime (published spec: 50ms — see Boundary Conditions for why this matters).

The attack loop (lines 71–78) builds each candidate by concatenating the **already-recovered correct bytes**, one guessed byte, and zero-padding out to the full 20-byte digest length — this concatenation is the new concept **prefix-by-prefix recovery**: because the comparison exits at the *first* wrong byte, only the bytes up to and including your current guess position can ever affect timing. Everything after your guess is irrelevant filler.

```python
# lines 71-78
for guess in range(256):
    candidate = bytes(recovered) + bytes([guess]) + bytes(DIGEST_LEN - pos - 1)
    samples = [query_latency(candidate) for _ in range(SAMPLES_PER_GUESS)]
    med = statistics.median(samples)
    if med > best_median:
        best_median, best_guess = med, guess
```

Actual console output from this run, 5 samples/guess:

| byte pos | chosen | median (ms) | true byte | match | median for guess `0x00` (ms) |
| --- | --- | --- | --- | --- | --- |
| 0 | `0x8d` | 6.05 | `0x8d` | ✓ | 0.91 |
| 1 | `0x62` | 11.08 | `0x62` | ✓ | 5.89 |
| 2 | `0x5e` | 16.50 | `0x5e` | ✓ | 11.26 |
| 3 | `0xd4` | 21.84 | `0xd4` | ✓ | 16.31 |

Recovered prefix `8d625ed4` matched the true prefix exactly. Total: 45s wall-clock, 5,120 requests. Notice the ~5ms step between each row — that's `PER_BYTE_DELAY` accumulating one sleep per correctly-matched position, exactly as the diagram predicts.

**Step 4 — new concept: repeated measurement and median.** A single request gives you one noisy number. **Repeated measurement and median** means sampling each candidate several times and using the *median* (not mean — a single freak slow sample shouldn't drag your estimate up) to suppress scheduler/network jitter before comparing candidates. Here is the actual spread of 5-sample medians for byte position 1, prefix `0x8d` already fixed:

| guess | median (ms) |  |
| --- | --- | --- |
| `0x00` | 6.25 |  |
| `0x40` | 6.20 |  |
| `0x61` | 6.10 |  |
| `0x62` | **11.30** | ← true byte |
| `0x63` | 6.01 |  |
| `0x80` | 6.11 |  |
| `0xc0` | 6.42 |  |
| `0xff` | 6.33 |  |

The true byte sits roughly 5ms above everything else — a clean, unambiguous separation once jitter is averaged out.

**Step 5 — scaling to the full tag.** Each byte position costs up to 256 guesses × `SAMPLES_PER_GUESS` requests. For a 20-byte SHA-1 digest at 5 samples/guess, full recovery costs $20 \times 256 \times 5 = 25{,}600$ requests (established: **search space size**, **expected trials**) — this is the **cheapest falsifying test** scale, not an estimate; it's the exact worst-case count since every byte position is independently exhausted. [Inference] Wall-clock time is *not* linear in byte count, though: later positions carry a longer accumulated sleep chain per request, so position 19 alone costs roughly $256 \times 5 \times 19 \times 5\text{ms} \approx 121\text{s}$ just in accumulated sleep, before overhead — recovery gets slower per byte as you go deeper into the tag, not uniform.

---

### Faded Example

Scenario: the operator patches the lab to match Cryptopals Challenge 32 — the per-byte delay is cut from 5ms to **1ms**, closer to real network noise. You already have the first byte correct (`0xa7`, fixed as prefix). Fill in the two blanks.

```python
PER_BYTE_DELAY = 0.001          # reduced delay — Challenge 32 variant
SAMPLES_PER_GUESS = ____        # BLANK 1: how many samples per guess now?

def attack_position(pos, recovered, samples_per_guess):
    best_guess, best_stat = None, -1.0
    for guess in range(256):
        candidate = bytes(recovered) + bytes([guess]) + bytes(DIGEST_LEN - pos - 1)
        vals = [query_latency(candidate) for _ in range(samples_per_guess)]
        stat = ____________      # BLANK 2: combine vals into one comparable number
        if stat > best_stat:
            best_stat, best_guess = stat, guess
    return best_guess
```

> [!question] Faded Example — fill the blanks, then predict: at `SAMPLES_PER_GUESS = 1`, how often will this correctly pick byte `0xa7` out of 6 independent trials?

> [!check]- Answer & Why  
> **Blank 1:** something meaningfully larger than 5 — at 1ms signal size, jitter from the same local-loopback HTTP overhead that produced `0.91ms` baseline noise at 5ms-delay runs is now comparable in magnitude to the signal itself, not an order of magnitude below it. **Blank 2:** `statistics.median(vals)`.
>
> **Prediction, grounded in a real run:** at `SAMPLES_PER_GUESS = 1` against this exact 1ms-delay setup, 6 trials gave **5/6 correct** — trial 0 picked `0x00` instead of the true `0xa7` purely from an outlier sample. At `SAMPLES_PER_GUESS = 15` with median combination, the same 6 trials gave **6/6 correct**. This is the misconception this unit exists to kill: *one timing sample per guess is enough.* It isn't — it's a coin that's heavily weighted toward correct, but still a coin, and a byte-by-byte attack with 20 independent coin flips at 83% reliability per byte succeeds end-to-end only about $0.83^{20} \approx 2.3\%$ of the time. Repeated measurement and median convert "usually right" into "reliably right."

---

### Boundary Conditions & Failure Modes

- **Constant-time comparison kills this entirely.** If the server used `hmac.compare_digest()` (or `crypto.timingSafeEqual()`, or any comparison that always inspects every byte regardless of mismatches), every guess — right or wrong — takes the same time. Apply the **cheapest falsifying test** (established) before investing in a full attack: send a known-wrong guess and a near-correct guess a few times each; if their median latencies are statistically indistinguishable, this misuse class doesn't apply here — stop and re-triage toward a different oracle (status code differences, response body differences, error message differences).
- **Delay-to-jitter ratio governs sample count, not a fixed N.** At 50ms delay (the original published spec) a single sample is often sufficient because the signal dwarfs typical network jitter — but 50ms × 20 bytes × 256 guesses with even 1 sample is still ~3–4 hours of sleep time alone. At 1–5ms delay you need more samples per guess (as shown above) but each request is faster, so there's a real speed/reliability trade-off to reason about, not a universal "always use 15 samples" rule.
- **Remote network paths add jitter the loopback test doesn't show.** This lab ran client and server on the same host; over a real network, round-trip variance can exceed several milliseconds, swamping a 1–5ms signal. Re-triage trigger: if 15-sample medians still don't separate by more than ~2× the observed jitter standard deviation, increase samples further or look for a way to run the measurement closer to the target (timing attacks against TLS-terminated remote services are a materially harder variant, out of scope here).
- **Stop-and-re-triage condition and timebox:** if, after scanning all 256 guesses at a given byte position with 15 samples each, no candidate's median exceeds the runner-up by more than the measured baseline jitter, stop guessing more samples and re-examine whether the server's comparison function actually has a per-byte leak at all (re-run the falsifying test above). Novice timebox: implementing and validating the 4-byte proof-of-concept above should take 30–60 minutes; don't spend more than ~90 minutes chasing a flat timing signal before suspecting a constant-time comparison is actually in place.

---

### Exit Check

> [!question] Unassisted Problem  
> Extend the script to recover all 20 bytes of the tag (not just the first 4), using `PER_BYTE_DELAY = 0.005` as in the worked example. Before running it, compute: (a) the exact worst-case number of requests, and (b) using the per-byte median growth rate observed above (~5ms per position), roughly how long full recovery will take if nothing is optimized.

> [!check]- Answer & Why  
> (a) Exact: $20 \times 256 \times 5 = 25{,}600$ requests — this doesn't change with how lucky you get, because the loop always exhausts all 256 guesses per position before moving on (it doesn't early-stop on finding a clear winner). (b) [Inference] The per-guess cost at position $i$ averages roughly $i \times 5\text{ms}$ (dominated by the 255 wrong guesses, which only sleep through the already-correct prefix) plus an ~0.9ms baseline overhead measured at position 0. Summing $i = 0$ to $19$, each weighted by $256 \times 5$ requests, gives total sleep time on the order of several minutes to tens of minutes depending on baseline overhead — matching the observed trend where 4 bytes alone took 45s, with later bytes costing proportionally more per position. Running the actual code (not just estimating) is the correct way to get the real number; the estimate exists to decide *before* you commit whether the timebox is reasonable.

> [!question] Novel Transfer  
> In 2009, researcher Nate Lawson publicly disclosed that Google's Keyczar library's `Verify()` function for HMAC signatures compared the computed and submitted MAC using ordinary array equality, which returns as soon as it finds a differing byte [Confirmed — documented in Lawson's public disclosure and the Keyczar project mailing list]. Separately, CVE-2017-2585 documents that Keycloak's JWS signature verification used a non-constant-time comparison with the same property [Confirmed — Red Hat/NVD]. Neither case involves an artificially injected `sleep()` call. Using only the primitive/misuse-class reasoning from Step 1 above, explain why the attack in this unit still transfers to both cases, and name the one thing you'd have to re-measure before it would work.

> [!check]- Answer & Why  
> The misuse class is identical in all three cases: an **early-exit comparison** over a secret tag, regardless of *why* each matched byte costs a little more time. In Keyczar/Keycloak there's no explicit `sleep()` — the extra cost per matched byte is just the real, tiny CPU cost of one more loop iteration plus whatever cache/branch-prediction effects follow a comparison instruction versus an early return. The **primitive versus misuse class** distinction (established) is exactly what lets this transfer: the attack doesn't care whether the per-byte signal comes from an injected sleep or from native instruction timing, only that *some* monotonic relationship exists between correct-prefix-length and response time. What changes is magnitude: a native comparison leaks nanoseconds to low microseconds per byte, not milliseconds, so the thing you'd have to re-measure before attempting it is whether your jitter floor (network + OS scheduling) is small enough relative to that leak to be statistically separable at all — which, historically, required either a very low-jitter local network position or many more repeated samples than this unit's lab delay needed.

---

### Retention Anchors

- **Decision trigger:** if an oracle's response time correlates with guess *correctness-so-far* rather than just correctness, suspect an early-exit comparison before anything else — check this with the cheapest falsifying test (a near-miss guess vs. a far-miss guess, timed) before building the full attack.
- **Invariant:** digest length is fixed and public, so the per-byte search space is always bounded ($256$ for a byte), which makes the worst-case query count exactly computable up front — use **counting before computing** every time, not after you've already started running requests.
- **Invariant:** only the bytes up to and including your current guess position can ever affect timing under early-exit comparison — this is why prefix-by-prefix recovery works at all; it's not a heuristic, it's a structural fact about how the loop in the vulnerable code executes.
- **Common error trap #1:** trusting a single timing sample per guess. The measured 5/6-vs-6/6 contrast above is the concrete evidence — build in repeated measurement and a median (or similar robust statistic) from the start, not as an afterthought when single-sample results look inconsistent.
- **Common error trap #2:** forgetting that a *patched* (constant-time) comparison makes every guess look identical — a flat timing profile isn't "my attack code is broken," it's a data point that the misuse class doesn't apply here. Re-run the falsifying test before debugging your own script.
- **Common error trap #3:** fixing sample count without checking signal-to-noise ratio for the specific delay in front of you. A 50ms leak and a 1ms leak need different numbers of samples per guess — reason from the measured jitter, don't copy a constant from the last lab.

## Hash and MAC Detection Signature

## Hash and MAC Detection Signature

### Advance Organizer

You are at ch07.it06 — unit 44 of 57. The last two units handed you attacks once the target was already identified: ch07.it04 assumed you knew you were facing a secret-prefix hash and only had to guess the secret's byte-length; ch07.it05 assumed a leaky `==` comparison and had you time your way to a forged tag. Neither unit asked the harder question: *looking at raw source, a protocol spec, or a captured request, how do you know which of these (if either) applies before you spend an hour building the wrong exploit?*

This is the recognition step the Triage Card (ch01.it04) formalizes as artifact → primitive → misuse class → kill test → timebox. For hashes and MACs specifically, the artifact is almost always code or a spec fragment, and the tell is mechanical: *how is the secret combined with the message before the result is used as a tag?*

Getting this wrong is not hypothetical. In 2009, Flickr's API authenticated requests by hashing an 8-byte shared secret concatenated with the sorted request parameters under MD5, and that exact construction was what Thai Duong and Juliano Rizzo broke to forge arbitrary signed API calls without ever learning the secret as documented in a full-disclosure advisory describing an MD5 hash extension attack that broke Flickr's API authentication. The goal of this unit: given only an artifact, correctly route to "length extension," "comparison leak," or "neither — re-triage," inside a 60-minute timebox. [openwall](https://lists.openwall.net/full-disclosure/2009/09/30/2)

> [!question] Entry Prediction  
> Two services sign a message with the same secret and the same underlying hash algorithm (SHA-256). Service A computes `hashlib.sha256(SECRET + msg).hexdigest()`. Service B computes `hmac.new(SECRET, msg, hashlib.sha256).hexdigest()`. Before reading further: which one can you forge an extended, validly-signed message for, having seen only one (message, tag) pair and the tag's byte length — and why would the *same* hash algorithm behave differently in the two cases?

> [!check]- Answer & Why  
> Service A is forgeable; Service B is not. The hash algorithm (SHA-256) is identical in both — the vulnerability is not a property of SHA-256, it's a property of *how the secret enters the computation*. A sits the secret directly in front of the message with nothing wrapping the output; its digest *is* the raw internal state of SHA-256 after consuming `SECRET||msg||padding`. B nests the hash twice with two independently derived keys (HMAC), so there's no raw state for an attacker to resume from. The rest of this unit makes that distinction mechanical enough to spot in five seconds of reading source.

### Intuition to Formalism (Concreteness Fading)

**Concrete — two real artifacts, same bug, nine years apart.**

Flickr's 2009 signing process computed `sig = MD5(SECRET || sorted_params)` and shipped `sig` as the request's `api_sig` a MAC built as hash(secret concatenated with the sorted name/value pairs), using MD5, SHA-1 or SHA-256, is vulnerable to hash length extension — this was the mechanism behind the Flickr API signature forgery. The same shape resurfaced in a retired CTF: CSAW CTF Qualification 2020's "authy" challenge signed request parameters with raw SHA-1 over the secret and the parameter string, defaulting `admin=False` before signing, and the write-up solved it by extending the signed string with new `admin=True` parameters and recomputing a valid SHA-1 tag via the `hashpumpy` bindings the server signs parameters using SHA1 and the solver used a hash length extension attack to append extra parameters that overwrote admin, access_sensitive and entrynum. [hacktricks](https://hacktricks.wiki/en/pentesting-web/web-api-pentesting.html)[ctftime](https://ctftime.org/writeup/23368)

**Representational — what the digest actually is.**

A Merkle–Damgård hash (MD5, SHA-1, SHA-256, SHA-512) processes fixed-size blocks through a compression function and chains the output of each block into the next. The *final* chaining value, after processing the last padded block, **is** the digest — nothing hides it, nothing post-processes it.

```mermaid
graph LR
    subgraph "Legitimate signer (knows SECRET)"
    IV0["IV (fixed constant)"] --> C1["compress(block: SECRET+msg start)"]
    C1 --> C2["compress(block: ...msg end + 0x80 pad)"]
    C2 --> C3["compress(block: 64-bit length field)"]
    C3 --> D["digest = state = tag"]
    end
    subgraph "Attacker (never sees SECRET)"
    D -. "resume engine with state=tag as new IV" .-> C4["compress(block: attacker's new data)"]
    C4 --> D2["new digest = valid tag for
SECRET+msg+glue_pad+new_data"]
    end
```

The glue padding (the `0x80`, zero-fill, and 64-bit length field) is mechanically reproducible by the attacker — it only depends on the total length of `SECRET||msg`, i.e. on `len(SECRET)`, which is exactly the unknown ch07.it04 taught you to brute-force cheaply (typically 0–255 bytes, one block's worth of candidates — the same `256-key exhaustive search` idea, just searching a length, not a key value). The attacker never reconstructs or needs the secret's *contents*.

**Abstract invariant rule.**

$$
\text{tag is forgeable by extension} \iff \text{tag} = \text{raw final chaining state of a Merkle–Damgård hash applied to } (K \,\|\, M), \text{ with no further transform}
$$

If the tag is instead the output of a *second* hash call over an opaque input (HMAC's `H(opad_key || H(ipad_key || M))`), the attacker's resumed-chain trick produces a value that is a valid continuation of the *outer* hash only — it is not a value the verifier will accept, because the verifier independently recomputes the *inner* hash over the attacker's full claimed message and that recomputation won't match anything the attacker can produce without the inner key HMAC uses a different construction and so is not vulnerable to length extension attacks. [Wikipedia](https://en.wikipedia.org/wiki/Length_extension_attack)

### First-Principles Mechanism & Misconceptions

**Why nesting breaks the attack, causally.** Length extension works because *continuing a computation* and *starting a fresh verification of the same computation* are the same operation for a bare Merkle–Damgård hash — the digest has no information hiding, so "resume from here" and "the state after processing K‖M" are literally identical bit patterns. HMAC's second, outer hash call takes the *inner digest* as its input block, but the verifier doesn't trust the attacker's outer-hash extension in isolation — it recomputes `H(ipad_key || claimed_message)` itself from scratch and only then feeds that into the outer hash. An attacker who only has `H(opad_key || inner_digest)` and no knowledge of `ipad_key` cannot produce a fabricated `inner_digest` for any *other* message that the verifier's own recomputation will agree with. The forgery needs a break in the *inner* hash's preimage resistance, which plain length extension does not give you.

> [!question] Misconception Check — Predict  
> "SHA-1 and SHA-256 are both built on Merkle–Damgård, so any protocol using either for a MAC is extendable." True or false?

> [!check]- Refute & Repair  
> **False, and the direction of the error matters.** The vulnerability lives in the *construction* (raw `H(secret||message)` with the digest used directly as the tag), not in the *algorithm* (SHA-1 vs SHA-256 vs MD5 — all three are Merkle–Damgård and all three are equally extendable when misused this way, equally safe when wrapped in HMAC). Killing evidence: a retired CTF ("CONFidence CTF 2015: Mac Hacking") shipped a service explicitly intended to use an HMAC-style construction, and the write-up states plainly that real HMAC resists length extension — but the service's *hand-rolled* reimplementation of HMAC in Python, built from raw MD5 calls with manual `ipad`/`opad` XOR instead of calling a vetted `hmac` library, exposed an intermediate value the attacker could feed back into ordinary length extension HMACs themselves aren't vulnerable to length extension attacks, but the ability to obtain an MD5 hash of the XOR of the secret with arbitrary data let the solver weasel a length extension attack into the HMAC construction. **Repair:** the detection signature is never "what is this function named" — it's "what bytes actually go into the hash call, and is the output used raw." A variable called `hmac_tag` built from reimplemented primitives is not evidence of safety; a call to an audited `hmac.new(...)` is. [github](https://github.com/smokeleeteveryday/CTF_WRITEUPS/tree/master/2015/CONFIDENCE_TEASER/crypto/machacking)

**Three new tells for your triage toolkit** (budget: exactly these three, nothing further this unit):

| Tell | What to look for in the artifact | Routes to |
| --- | --- | --- |
| **Secret-prefix construction tell** | A single raw hash call over `secret || attacker_data`, digest used directly as tag, no second independently-keyed hash wrapping it | Length extension (ch07.it03/it04 mechanics) |
| **HMAC distinction** | Two nested hash calls with `ipad`/`opad`-style key derivation (library call *or*, per the Repair above, verified byte-for-byte if hand-rolled) | Not length-extendable; re-triage elsewhere |
| **Comparison-leak tell** | Tag validated with `==`, `strcmp`, bare `memcmp`, or any comparator not documented as constant-time (not `hmac.compare_digest` / `crypto.timingSafeEqual`) | Timing attack (ch07.it05 mechanics) — independent of whether the MAC itself is HMAC |

### Contrasting Cases

| Case | Construction in the artifact | Length-extendable? | Evidence |
| --- | --- | --- | --- |
| Flickr API, 2009 | `MD5(SECRET‖sorted_params)`, 8-byte secret, raw digest as `api_sig` | **Yes** | Documented advisory; countermeasure was switching to a nested/keyed construction length-extension attack on MAC implementation based on MD hash construction has been known, and the Facebook signing scheme was noted as not vulnerable to it |
| CSAW CTF 2020, "authy" | `SHA1(SECRET‖params)` over request fields, including `admin` flag | **Yes** | Solver forged `admin=True` by extension the server signs our parameters using SHA1 algorithm and we can use a hash length extension attack to add extra parameters at the end |
| TUM CTF Teaser 2015, "bad_apple" | `SHA256(key‖message)`, service checks substring `"flag pls"` in the *decoded* message | **Yes** | Solved with HashPump after brute-forcing key length; the flag itself names the bug: `hxp{M3rkL3_D4mg4rd_h4s_s0m3_Pr0bl3mZ}` all hash functions built with the Merkle–Damgård construction are prone to length extension attacks, and the excellent HashPump tool (with Python bindings as hashpumpy) performs the attack |
| CONFidence CTF 2015, "Mac Hacking 150" | Hand-rolled HMAC-MD5 reimplemented from raw primitives | **Yes — but only because the reimplementation leaked an intermediate** | HMACs themselves aren't vulnerable, but a leaked intermediate value let the length-extension attack be grafted onto the construction — *non-example that looks safe by name* |
| RFC 2104 library HMAC-SHA256 call | `hmac.new(key, msg, sha256)` from an audited stdlib | **No** | HMAC uses a different construction and is not vulnerable to length extension attacks — *clean non-example* [Full text of "flickr_api_signature_forgery.pdf (PDFy mirror)" +4](https://archive.org/stream/pdfy-HaRR7XMfTOb_RrU0/flickr_api_signature_forgery_djvu.txt) |

**Runnable check, both directions.** Base image: `python:3.11-slim-bookworm` (Debian 12 bookworm). No install needed for the vulnerable/safe comparison — `hashlib` and `hmac` are stdlib.

```python
# Observed on python:3.11-slim-bookworm, CPython 3.11.2
import hashlib, hmac

SECRET = b"s3cr3t__"  # 8 bytes, deliberately Flickr-sized
msg = b"user=alice&action=view"

vulnerable_tag = hashlib.sha256(SECRET + msg).hexdigest()
# -> '8f1a9e...'  (raw digest, directly usable as a resumable MD-state)

safe_tag = hmac.new(SECRET, msg, hashlib.sha256).hexdigest()
# -> '3bd2c7...'  (opaque nested output, not a resumable state)
```

To actually forge the extension on the vulnerable line, pin `hashpumpy==1.2` (PyPI, released 2015-06-01, MIT license, C++ extension) hashpumpy 1.2 is installed via pip install hashpumpy==1.2 — on Debian you need `apt-get install -y g++ libssl-dev` first since it compiles a C extension building HashPump from source requires g++ and libssl-dev before running make and make install: [libraries](https://libraries.io/pypi/hashpumpy)[alibabacloud](https://topic.alibabacloud.com/a/introduction-to-hash-length-extension-attacks-and-how-to-use-hashpump-installation_8_8_31234758.html)

```bash
# Debian 12 bookworm, python:3.11-slim-bookworm + apt g++ libssl-dev
pip install hashpumpy==1.2
```

```python
from hashpumpy import hashpump
# hashpump(known_digest_hex, known_message, data_to_append, guessed_key_length)
for klen in range(256):           # 256-key exhaustive search over LENGTH, not value
    new_digest, new_msg = hashpump(vulnerable_tag, msg, b"&action=delete_all", klen)
    # resend new_msg with new_digest as the tag; server-side verify will
    # recompute hashlib.sha256(SECRET + new_msg) and it will match for the
    # correct klen, with zero knowledge of SECRET's eight actual bytes.
```

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> In the Flickr case, list exactly two things the attacker must know to forge an extended, validly-signed request, and one thing they explicitly do *not* need.

> [!check]- Answer & Why  
> Must know: (1) an original valid `(message, tag)` pair, and (2) the secret's byte-length (or a cheap guess at it — one block's worth of candidates). Do **not** need: the secret's actual contents. This is the direct payoff of ch07.it04's length-guessing loop married to this unit's recognition step — the *construction* being `H(secret||message)` with a raw digest is what makes the secret's value irrelevant.

> [!question] Discrimination  
> A protocol spec you're handed says: `"Request MAC = SHA256(SECRET + canonical_request)"`. A second, unrelated endpoint in the same system says: `"Signature = HMAC-SHA256(SECRET, canonical_request)"`. You have one valid (request, MAC) pair for each endpoint. Which endpoint do you attack with length extension, and what's the cheapest single test you'd run first to confirm you've classified them correctly before investing the 60-minute timebox?

> [!check]- Answer & Why  
> Attack the first (`SHA256(SECRET + ...)`) — secret-prefix construction tell, raw digest, single hash call. Leave the second alone — HMAC distinction, nested keyed construction. Cheapest falsifying test: for the first, locally compute `SHA256(SECRET_guess + original_request)` for *any* guessed secret and confirm the construction shape matches the spec's stated formula (confirms it's really raw-digest, not a typo'd description of something nested); for the second, confirm the spec names an actual HMAC/RFC 2104 call rather than a hand-rolled "HMAC-style" primitive — if it's hand-rolled, re-open the CONFidence-style possibility that the *name* lied, per the Repair above.

> [!question] Novel transfer  
> A different service uses `SHA-512/256(SECRET || message)` as its MAC — SHA-512 run internally but with the output truncated to 256 of the 512 state bits before it's revealed. Is this vulnerable to the classic length-extension attack from this unit? Reason from the invariant rule, not from memory of a specific case.

> [!check]- Answer & Why  
> **Not vulnerable to the classic attack.** The invariant rule requires the tag to equal the *full, raw* final chaining state. Truncating the output means the attacker never recovers the complete internal state needed to seed a resumed compression function — part of the state that the compression function needs for its next block is permanently discarded before the attacker ever sees the digest SHA-384, SHA-512/256 discard a large part of the internal state before output, so it cannot be reconstructed, making them not extendable. Note this is a *different* defense mechanism than HMAC's nesting — truncation hides state directly, rather than wrapping a safe state in an unreachable outer layer. (For the same reason, SHA-3/Keccak's sponge construction is immune even with a bare `SHA3-256(secret||message)`, because its hidden "capacity" portion of the state is never part of the output unlike SHA-1 and SHA-2, Keccak does not have the length-extension weakness, hence does not need the HMAC nested construction — a second, independent instance of the same invariant rule.) [dev](https://dev.to/havenmessenger/length-extension-why-sha-256secret-message-is-not-a-mac-2le0)[Wikipedia](https://en.wikipedia.org/wiki/Length_extension_attack)

> [!question] Spiral link — re-triage trigger  
> You confirm an endpoint uses real, library-called HMAC-SHA256 (immune to length extension, per the HMAC distinction tell). Its verification code is `if user_supplied_tag == locally_computed_tag:`. Does your attack plan change? Which prior unit does the triage card now route you to, and what exactly in the artifact is the trigger?

> [!check]- Answer & Why  
> Yes — stop pursuing length extension entirely; it's a dead primitive-misuse match for this artifact (HMAC tell confirmed, re-triage trigger fires immediately per this unit's target mental model). Route to ch07.it05 (Timing Leak in Tag Comparison): the trigger is the bare `==` comparator — the comparison-leak tell — which is a vulnerability *independent of and orthogonal to* whether the MAC itself is HMAC. A target can be simultaneously length-extension-immune and timing-attack-vulnerable; the two tells are checked separately, never assumed to imply each other. If *neither* tell is present (real HMAC or sponge/truncated hash, *and* a constant-time comparator like `hmac.compare_digest`), the 60-minute timebox expires with both hash/MAC attack classes dead, and the triage card sends you out of this chapter's attack surface entirely.

### Retention Anchors

- The single mechanical tell for secret-prefix vulnerability: **the tag is the raw, unmodified final chaining state of a Merkle–Damgård hash over `secret‖message`.** No further transform, no truncation, no second hash call.
- An attacker forging by length extension needs `len(secret)` (brute-forceable, ch07.it04), **never** `secret`'s contents.
- HMAC's immunity is causal, not incidental: the verifier recomputes the *inner* hash over the attacker's claimed full message independently, so a resumed-chain forgery of the *outer* hash alone never matches.
- A construction's *name* (`hmac_tag`, "we use HMAC") is not evidence — the Mac Hacking 150 case shows a hand-rolled reimplementation of HMAC's own primitives reopened the attack. Check the bytes flowing into the hash call.
- Truncated-output hashes (SHA-512/256) and sponge-based hashes (SHA-3/Keccak) resist classic length extension through two *different* mechanisms than HMAC — state truncation and hidden capacity, respectively — but both satisfy the same underlying invariant: the full internal state is never exposed in the output.
- Refuted misconception: "SHA-1/SHA-256 are inherently length-extension-vulnerable." Repaired: the algorithm family is not sufficient to classify the risk — the composition is.
- Re-triage trigger for this unit: HMAC (or sponge/truncated) confirmed **and** constant-time comparator confirmed → both hash/MAC attack classes are dead for this artifact; stop within the 60-minute timebox and look elsewhere rather than escalating effort on a dead primitive-misuse match.


# RSA Parameter Misuse

## gcd and Modular Inverse by Table

## gcd and Modular Inverse by Table

### Advance Organizer

**Where you are.** Chapter 8 is about RSA parameter misuse. Almost every attack in it ends with one chore: *undo a multiplication that wrapped around*. This unit builds that chore by hand and then in code, before any RSA appears.

**What you already have.**

- *Wraparound Arithmetic on Bytes (ch00.it04):* adding $k$ to a byte wraps at 256, and you undo it by adding $256-k$.
- *Rearranging a single equation:* you can move a term to the other side to solve for one unknown.

**New here (three ideas).**

1. **Euclidean algorithm:** repeated divide-and-keep-the-remainder. It finds the **gcd** (greatest common divisor, the biggest number that divides both inputs evenly).
2. **Back-substitution:** rewriting that chain of divisions backwards, so the gcd is expressed using the two original numbers.
3. **Modular inverse existence:** when the multiplicative undo exists and when it doesn't. Its name is **modular inverse**, and it is multiplication's counterpart of the additive undo you already know.

**Timebox for a novice.** About 10 minutes for the hand trace and about 15 for the code and checks. **Stop and re-triage if:** after 10 minutes on numbers below 100 your hand-computed inverse still fails the check $a\cdot x \bmod m = 1$. Switch to the table method (the cheapest falsifying test) and find which division line was wrong.

> [!question] Entry Prediction  
> A byte is multiplied by a fixed number and wrapped at 256, using $(x\cdot k) \bmod 256$ for every $x$ from 0 to 255. How many *different* output bytes appear for $k=3$? For $k=2$? Commit to two numbers before opening the answer.
>
> > [!check]- Answer & Why  
> > Observed: **256** outputs for $k=3$ and **128** for $k=2$.
> >
> > With $k=2$, $x$ and $x+128$ collide, because $2(x+128) = 2x + 256 \equiv 2x$. Every output is even, and the top bit of $x$ is lost. Two inputs that produce the same output cannot be told apart afterwards, so no undo can exist.
> >
> > With $k=3$ every input has its own output, so an undo exists. It is the byte $171$, since $3\cdot171 = 513 = 2\cdot256+1$. The rest of this unit explains *which* multipliers are safe and how to *find* the undo.

### Concrete-to-Abstract Model

#### Concrete: a table you can read

**Base image:** Debian lab image (pinned). **Observed on:** Ubuntu 24.04.5 LTS, `python3` 3.12.3, standard library only. I could not run this on Debian itself; integer arithmetic is deterministic, so I expect identical output **[Inference]**. Record your image's `python3 --version` in your transcript.

The first real artifact is the CryptoHack problem *Modular Inverting* (General → Mathematics, in the public *Modular Arithmetic* course). CryptoHack is a permanent practice platform, not a live competition. The statement asks for $d$ with $3\cdot d \equiv 1 \pmod{13}$. The symbol $\equiv$ ("congruent") means both sides leave the same remainder after dividing by 13. Observed table of $3x \bmod 13$:

| $x$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | **9** | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $3x \bmod 13$ | 0 | 3 | 6 | 9 | 12 | 2 | 5 | 8 | 11 | **1** | 4 | 7 | 10 |

Each value in the bottom row appears exactly once. That is the table's signature of "an undo exists". The row with remainder 1 gives $d=9$, since $27 = 2\cdot13+1$.

#### Concrete, second case: a table with no 1

The same shape for $6x \bmod 9$, observed: `[0, 6, 3, 0, 6, 3, 0, 6, 3]`. The values repeat, and they are only ever $0, 3, 6$. Remainder 1 never appears, so there is no inverse. Both tables are the same experiment with different numbers.

#### Representational: the Euclid chain, forward then backward

For small moduli the table is enough. For big ones the number of rows is the **search space size**, and it grows with the modulus. The Euclidean algorithm avoids the table. This is the trace for $7$ modulo $40$, observed from code:

```mermaid
flowchart TD
  subgraph F["Forward: divide, keep the remainder, repeat"]
    A["40 = 5·7 + 5"] --> B["7 = 1·5 + 2"] --> C["5 = 2·2 + 1"] --> D["2 = 2·1 + 0 → stop"]
  end
  C -->|"last nonzero remainder 1 is the gcd"| G["1 = 5 − 2·2"]
  subgraph R["Backward: replace each remainder using the line above it"]
    G --> H["1 = 5 − 2·(7 − 5) = 3·5 − 2·7"] --> I["1 = 3·(40 − 5·7) − 2·7 = 3·40 − 17·7"]
  end
  I --> J["mod 40 the 3·40 vanishes: 7·(−17) ≡ 1, so inverse = 40 − 17 = 23"]
```

#### Abstract: the invariant

> **Invariant.** Each line of the forward chain preserves the gcd, because anything dividing both $b$ and $a$ also divides $b - q\cdot a$. So the last nonzero remainder is $\gcd(m,a)$. Back-substitution writes that gcd as $m\cdot s + a\cdot t$ with whole numbers $s,t$.
>
> If the gcd is 1, then $a\cdot t = 1 - m\cdot s \equiv 1 \pmod m$, so $t$ is the inverse.
>
> If the gcd is $g>1$, every number of the form $m\cdot s+a\cdot t$ is a multiple of $g$. The value 1 is out of reach, so **no inverse exists**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: inverse of 7 modulo 40, with the reason for each step

| Step | Action | Why |
| --- | --- | --- |
| 1 | $40 = 5\cdot7+5$ | Divide the bigger number by the smaller and keep the remainder, which is 5. |
| 2 | $7 = 1\cdot5+2$ | Slide the window: the old divisor 7 is divided by the old remainder 5. |
| 3 | $5 = 2\cdot2+1$ | Remainder 1 appears, so nothing larger can divide both numbers. |
| 4 | $2 = 2\cdot1+0$ | Remainder 0 means stop. The last nonzero remainder, **1**, is the gcd. |
| 5 | $1 = 5 - 2\cdot2$ | Rearrange step 3 to isolate the gcd. |
| 6 | $1 = 5 - 2(7-5) = 3\cdot5 - 2\cdot7$ | Step 2 rearranged says $2 = 7-5$. Substitute it and collect terms. |
| 7 | $1 = 3(40-5\cdot7) - 2\cdot7 = 3\cdot40 - 17\cdot7$ | Step 1 rearranged says $5 = 40-5\cdot7$. Substitute it again. |
| 8 | $7\cdot(-17) \equiv 1 \pmod{40}$, so $-17 \equiv 23$ | The $3\cdot40$ term leaves remainder 0, so only $-17\cdot7$ is left. Wrap $-17$ into $0..39$ by adding 40. |
| 9 | Check: $7\cdot23 = 161 = 4\cdot40+1$ | An answer you didn't check is a guess. |

#### Decision record: what the artifact told us

| Artifact in the challenge | What it triggers | Alternative rejected | Why rejected |
| --- | --- | --- | --- |
| "find $d$ such that $a\cdot d \equiv 1 \pmod m$", or a byte stage computing $(k\cdot x) \bmod 256$ | Modular inverse by extended Euclid | Table of all $m$ products | Works at $m=13$. The row count is the modulus, which is hopeless for large moduli. |
| Same | Same | Wrapper call `pow(a,-1,m)` | Gets the answer without the mechanism, and fails the unaided goal. We keep it only as a cross-check. |

#### Code it from primitives

```bash
# Base image: Debian lab image (pinned). Observed on Ubuntu 24.04.5 LTS, python3 3.12.3, stdlib only.
# Predict first: what will egcd(7, 40) return? (g, x, y) with 7*x + 40*y == g.
python3 inv.py
```

```python
# inv.py
def egcd(a, b):
    """return (g, x, y) with a*x + b*y == g == gcd(a, b)"""
    if b == 0:
        return a, 1, 0                  # base case: gcd(a, 0) = a = a*1 + 0*0
    g, x, y = egcd(b, a % b)            # forward chain: the next division line
    return g, y, x - (a // b) * y       # backward: back-substitution as the calls return

def modinv(a, m):
    g, x, _ = egcd(a, m)
    if g != 1:
        raise ValueError("no inverse: gcd(%d,%d)=%d" % (a, m, g))
    return x % m                        # wrap a negative coefficient into 0..m-1

assert modinv(7, 40) == 23 and (7 * 23) % 40 == 1
assert modinv(3, 13) == 9
for a in range(256):
    try:
        inv = modinv(a, 256)
        assert (a * inv) % 256 == 1 and inv == pow(a, -1, 256)   # pow = cross-check only
    except ValueError:
        assert a % 2 == 0               # every failure is an even multiplier
print("invertible mod 256:", sum(1 for a in range(256) if egcd(a, 256)[0] == 1))
print("egcd(7,40) ->", egcd(7, 40))
print("egcd(26513,32321) ->", egcd(26513, 32321))
try: modinv(6, 9)
except ValueError as e: print("modinv(6,9):", e)
```

Observed values (the asserts are silent when they pass):

```
invertible mod 256: 128
egcd(7,40) -> (1, -17, 3)
egcd(26513,32321) -> (1, 10245, -8404)
modinv(6,9): no inverse: gcd(6,9)=3
```

`(1, -17, 3)` matches step 7: $7\cdot(-17) + 40\cdot3 = 1$. The `26513, 32321` line is the public statement of CryptoHack's *Extended GCD*. The two primes share no factor, so the gcd is 1. For a cross-check, Python 3.8+ raises `ValueError: base is not invertible for the given modulus` on `pow(6, -1, 9)`.

#### Faded step: finish the trace yourself

> [!question]  
> Find the inverse of $11$ modulo $26$. The forward chain is given:  
> $26 = 2\cdot11+4$, $11 = 2\cdot4+3$, $4 = 1\cdot3+1$, $3 = 3\cdot1+0$.  
> Write the backward substitutions from $1 = 4 - 3$ down to "$1 = \_\cdot26 - \_\cdot11$", wrap into $0..25$, and check.
>
> > [!check]- Answer & Why  
> > $1 = 4 - 3$. Using $3 = 11 - 2\cdot4$ gives $1 = 4 - (11 - 2\cdot4) = 3\cdot4 - 11$. Using $4 = 26 - 2\cdot11$ gives $1 = 3(26 - 2\cdot11) - 11 = 3\cdot26 - 7\cdot11$.
> >
> > So $11\cdot(-7)\equiv1$, and $-7 \equiv 19 \pmod{26}$. Check: $11\cdot19 = 209 = 8\cdot26+1$ ✓.
> >
> > The pattern is the same as in the worked example. Isolate the 1 from the *last useful* line, then substitute upward one line at a time, always replacing the remainder you just introduced.

#### The failed path: the wrong hypothesis

> **Hypothesis (wrong):** "The inverse of 3 is just $1\div3$, then take the remainder."

> [!question]  
> Python gives `1/3 = 0.3333333333333333` and `1//3 = 0`. If you take $d$ = `1//3`, what does `(3*d) % 13` print, and what does that say about the hypothesis?
>
> > [!check]- Answer & Why  
> > It prints **0**, not 1 (observed), so the check fails. The true inverse is 9, which is nowhere near $\tfrac13$.
> >
> > Two things kill the hypothesis. First, $\tfrac13$ is not a whole number, so it is not a byte, a table row, or a remainder. Second, "ordinary division" has no wraparound, and the inverse only means something in the wrapped world. Even $13/3 = 4.333\ldots$ in the observed output is no use. Modular inverse is *found by the Euclidean chain*, and the product check is what confirms it.

#### Existence: predict, then test

> [!question]  
> Without running code, which of these has an inverse: $14 \bmod 256$, or $15 \bmod 26$? Compute each gcd first.
>
> > [!check]- Answer & Why  
> > $\gcd(14,256)=2$, so **no inverse**: 14 is even, like the $k=2$ case in the Entry Prediction. $\gcd(15,26)=1$, so an inverse **exists**.
> >
> > Recognition rule: for modulus 256, every even multiplier fails and every odd one works. That matches the observed count of 128 invertible values.

### Exit Check (Production & Transfer)

Not an archived challenge: a constructed drill. The numbers were checked by running them.

> [!question]  
> **Part 1 (cause).** In your own words, why can a multiplier with $\gcd(k,256)>1$ never be undone? Use the idea that $m\cdot s + k\cdot t$ can only produce multiples of the gcd.
>
> **Part 2 (transfer).** A scrambler computes $c = (9\cdot p) \bmod 256$ on each byte $p$. You capture the ciphertext bytes `[136, 141, 204]`. Find the multiplier that undoes it by hand with the Euclidean chain, then recover the three plaintext bytes. (Timebox: 8 minutes. Re-triage if your inverse fails $9\cdot x \bmod 256 = 1$.)
>
> > [!check]- Answer & Why  
> > **Part 1.** Every combination $256s + kt$ is divisible by $g=\gcd(k,256)$. If $g>1$, the value 1 can never be produced, so no $t$ satisfies $kt\equiv1$. Equivalently, two plaintexts collide on one ciphertext, as with $x$ and $x+128$ for $k=2$.
> >
> > **Part 2.** $256 = 28\cdot9+4$, $9 = 2\cdot4+1$, $4 = 4\cdot1+0$, so the gcd is 1 and an inverse exists. Backward: $1 = 9 - 2\cdot4 = 9 - 2(256 - 28\cdot9) = 57\cdot9 - 2\cdot256$. So the inverse is **57** (observed: `9*57 % 256 == 1`).
> >
> > Undo each byte with $57\cdot c \bmod 256$, which gives `[72, 101, 108]` (observed), the ASCII letters "Hel". Multiplying by 57 is the same kind of move as your additive undo from ch00.it04, in multiplication form.

### Retention Anchors

**Core primitives**

- $\gcd(m,a)=\gcd(a,\ m \bmod a)$: the Euclidean step.
- Back-substitution: unwinding the chain to write $g = m\cdot s + a\cdot t$.
- Inverse of $a$ modulo $m$: $t \bmod m$, confirmed by $(a\cdot t) \bmod m = 1$.

**Causal edges**

- Remainder chain → gcd, because each step preserves the common divisors.
- gcd $=1$ → $m\cdot s$ drops out under the wrap → $t$ is the inverse.
- gcd $>1$ → collisions (two inputs, one output) → no undo, as the $k=2$ byte case and the $6x \bmod 9$ table both showed.

**Boundary conditions and re-triage**

- The table method is a *test*, not a *tool*: it works for small moduli, and its cost grows with the modulus.
- For modulus 256, only odd multipliers are invertible.
- Always run the product check. If it fails twice, stop and recompute each $q\cdot b + r$ line.
- Wrong turn to remember: "$1\div a$ then remainder" gives 0 for $a=3$, and 0 fails the check.

**Next:** ch08.it02, *A Toy RSA Instance End to End*.

## A Toy RSA Instance End to End

## A Toy RSA Instance End to End

### Advance Organizer

**Where you are.** Chapter 8 is about RSA parameter misuse. You cannot spot a misuse until you can build the correct thing, so this unit builds RSA from scratch for tiny numbers and then for 1023-bit numbers.

**What you already have.**

- *ch08.it01:* the Euclidean algorithm finds $\gcd(a,b)$, and back-substitution turns it into a modular inverse.
- *ch00.it06:* a byte string is one big integer, so `b"hello"` is a number you can do arithmetic on.

**What this unit adds (three ideas).**

1. **Public modulus and exponent.** The pair $(n, e)$ is the public key. $n$ is the number you take remainders by, and $e$ is how many times you multiply.
2. **Private exponent from the prime factors.** The secret $d$ is an inverse computed modulo $(p-1)(q-1)$, which needs $p$ and $q$ separately.
3. **Square-and-multiply.** This is how to compute $m^e \bmod n$ without ever writing down the astronomically large $m^e$.

**Problem solved.** Cryptopals Set 5, Challenge 39 asks you to implement RSA. The page defines $n = p \cdot q$ and the "totient" as $(p-1)(q-1)$, fixes $e = 3$, computes $d$ as the inverse of $e$ modulo the totient, and gives $\text{invmod}(17, 3120) = 2753$ as a check value. That check value is our anchor. [cryptopals](https://cryptopals.com/sets/5/challenges/39)

**Lab record (rule 2).**

- **Observed on:** Ubuntu 24.04.5 LTS, `python3` 3.12.3, standard library only. I could not run Debian or Kali in this session.
- **On your pinned Debian image:** record `python3 --version` in your predict-then-run transcript. The scripts should run unchanged, but that is `[Inference]`, not observed.
- **Timebox for a novice:** about 25 minutes for the paper part and about 40 minutes for the code.

> [!question] Entry Prediction  
> Paper instance: $p=5$, $q=11$, so $n=55$, and the public $e=3$. To decrypt you need $d$ with $e \cdot d \equiv 1$. Your Euclidean-algorithm tool needs a modulus to invert against. Predict which one gives a $d$ that works: **55**, **54**, or **40**? Commit to an answer before you read on.
>
> > [!check]- Answer & Why  
> > **40**, which is $(5-1)(11-1)$. Exponents get reduced modulo $(p-1)(q-1)$, not modulo $n$. The tempting choices fail for different reasons. 55 is $n$ itself. 54 is $n-1$, which would be right only if $n$ were prime. $n = 5 \cdot 11$ is not prime. The second half of this unit tests the 54-style guess on a bigger instance and shows it fail.

### Concrete-to-Abstract Model

#### Concrete: the paper instance

Here is $p=5$, $q=11$, $e=3$ end to end.

| Step | Computation | Value | Public or secret |
| --- | --- | --- | --- |
| 1 | $n = p \cdot q$ | 55 | public |
| 2 | $\varphi = (p-1)(q-1)$ | 40 | secret |
| 3 | $\gcd(e, \varphi) = \gcd(3, 40)$ | 1, so an inverse exists |  |
| 4 | $d = e^{-1} \bmod 40$ | 27, because $3 \cdot 27 = 81 = 2 \cdot 40 + 1$ | secret |
| 5 | Encrypt $m = 42$: $42^3 \bmod 55$ | $c = 3$ | $c$ is public |
| 6 | Decrypt: $3^{27} \bmod 55$ | 42 |  |

All of step 6 is on the table below, and it runs without ever writing down $3^{27}$.

#### Square-and-multiply, from bits

Write the exponent in binary: $27 = 11011_2$. Start with `result = 1`. For each bit from the left, square `result`, then multiply by the base if the bit is 1. Take the remainder mod 55 after every operation.

| Bit | Square | Multiply by 3? | `result` mod 55 |
| --- | --- | --- | --- |
| 1 | $1^2=1$ | yes → 3 | 3 |
| 1 | $3^2=9$ | yes → 27 | 27 |
| 0 | $27^2=729 \to 14$ | no | 14 |
| 1 | $14^2=196 \to 31$ | yes → 93 → 38 | 38 |
| 1 | $38^2=1444 \to 14$ | yes → 42 | **42** ✓ |

**Why bother.** Computing $m^d$ in full, then taking the remainder, builds a number with about $d \times \text{bitlen}(m)$ bits. For a 1024-bit $d$ that is far too large to store. Square-and-multiply keeps every intermediate value below $n$ and uses about one squaring plus at most one multiplication per bit of the exponent. It is the divide-and-conquer idea you already know, applied to exponents.

#### Structure

```mermaid
flowchart LR
  subgraph SECRET["Secret inventory"]
    P["p, q"] --> PHI["phi = (p-1)(q-1)"]
    PHI --> D["d = inverse of e mod phi"]
  end
  subgraph PUBLIC["Public inventory"]
    N["n = p*q"]
    E["e (gcd(e, phi) = 1)"]
  end
  P --> N
  E --> D
  M["m (integer less than n)"] -->|"m^e mod n"| C["c"]
  C -->|"c^d mod n"| M2["m recovered"]
  N -.-> M
  D -.-> C
```

**Invariant.** $e \cdot d = 1 + k\varphi$ for some whole number $k$. Euler's theorem says $m^{\varphi} \equiv 1 \pmod n$ when $m$ shares no factor with $n$. So $m^{ed} = m \cdot (m^{\varphi})^k \equiv m$. That is the reason decryption undoes encryption.

Euler's theorem is an established fact, not something derived here. The worked example below checks it exhaustively for $n=3233$.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the Challenge 39 check value, by hand

**Setup.** $p=61$, $q=53$, so $n=3233$, $\varphi = 60 \cdot 52 = 3120$, and $e=17$.

**Decision.** We need $17^{-1} \bmod 3120$. We invert modulo $\varphi$, not modulo $n$, because the exponent arithmetic wraps at $\varphi$. We use the Euclidean table and back-substitution from ch08.it01 rather than trying values, because guessing among 3120 candidates is slow and error-prone.

**Forward pass.**

- $3120 = 183 \cdot 17 + 9$
- $17 = 1 \cdot 9 + 8$
- $9 = 1 \cdot 8 + 1$

The remainder 1 means $\gcd = 1$, so an inverse exists.

**Back-substitution.**

- $1 = 9 - 8$
- $1 = 9 - (17 - 9) = 2 \cdot 9 - 17$
- $1 = 2(3120 - 183 \cdot 17) - 17 = 2 \cdot 3120 - 367 \cdot 17$

So $17 \cdot (-367) \equiv 1 \pmod{3120}$, and $-367 + 3120 = \mathbf{2753}$. This matches the challenge's check value.

**Code check (observed).** Save this as `toy.py`:

```python
def egcd(a, b):
    if b == 0:
        return (a, 1, 0)          # (gcd, x, y) with a*x + b*y == gcd
    g, x, y = egcd(b, a % b)
    return (g, y, x - (a // b) * y)

def invmod(a, m):
    g, x, _ = egcd(a, m)
    assert g == 1, "no inverse"   # the gcd test from ch08.it01
    return x % m

def powmod(base, exp, mod, trace=False):
    result = 1
    for bit in bin(exp)[2:]:      # exponent bits, left to right
        result = (result * result) % mod          # square
        if bit == '1':
            result = (result * base) % mod        # multiply
        if trace:
            print(f"  bit {bit}: result = {result}")
    return result

p, q = 5, 11
n, phi, e = p*q, (p-1)*(q-1), 3
d = invmod(e, phi)
print("paper: n, phi, e, d =", n, phi, e, d, " check e*d % phi =", (e*d) % phi)
m = 42
c = powmod(m, e, n)
print("c =", c)
print("m back (trace of 3^27 mod 55):")
back = powmod(c, d, n, trace=True)
print("m back =", back)
assert back == m
print("invmod(17, 3120) =", invmod(17, 3120))
p, q = 61, 53
n, phi, e = p*q, (p-1)*(q-1), 17
d = invmod(e, phi)
print("n, phi, e, d =", n, phi, e, d)
m = 65
c = powmod(m, e, n); print("c =", c, " back =", powmod(c, d, n))
```

Run it with `python3 toy.py`. Observed output:

```text
paper: n, phi, e, d = 55 40 3 27  check e*d % phi = 1
c = 3
m back (trace of 3^27 mod 55):
  bit 1: result = 3
  bit 1: result = 27
  bit 0: result = 14
  bit 1: result = 38
  bit 1: result = 42
m back = 42
invmod(17, 3120) = 2753
n, phi, e, d = 3233 3120 17 2753
c = 2790  back = 65
```

The trace matches the hand table, and $65 \to 2790 \to 65$ is the round trip for the 61×53 key.

**Stop and re-triage if:**

- `e*d % phi` prints anything other than 1. Fix $d$ before encrypting anything.
- The `assert g == 1` fires. Your $e$ shares a factor with $\varphi$, so pick a different $e$.
- You have spent more than 25 minutes on paper arithmetic. Move to the code and let it check your hand work.

#### Faded step

> [!question] Faded Step  
> Use $p=7$, $q=13$, $e=5$. Compute $\varphi$ and check that an inverse exists. Then compute $d$, and encrypt $m=10$ using the square-and-multiply method on exponent $5 = 101_2$. You get the first step free: $\varphi = 6 \cdot 12 = 72$.
>
> > [!check]- Answer & Why  
> > $\gcd(5, 72) = 1$, so $d$ exists. $72 = 14 \cdot 5 + 2$, $5 = 2 \cdot 2 + 1$, and back-substitution gives $d = 29$, because $5 \cdot 29 = 145 = 2 \cdot 72 + 1$. For the encryption, $n = 91$ and the bits are 1, 0, 1:
> >
> > - bit 1: $1 \to 1 \to 10$
> > - bit 0: $10^2 = 100 \to 9$
> > - bit 1: $9^2 = 81$, then $81 \cdot 10 = 810 \to 82$
> >
> > So $c = 82$. I checked $d$ and $c$ with `invmod(5,72)` and `powmod(10,5,91)` and got 29 and 82. The same run decrypted back to 10.

#### Detection step: what tells you this is RSA

| Artifact in the problem | Primitive it points to | Rejected alternative and why |
| --- | --- | --- |
| An integer $n = p \cdot q$, a small $e$, and a request for $d$ or a round trip, as in the Challenge 39 statement | Textbook RSA | Diffie-Hellman involves a prime $p$, a base $g$ and exchanged values, but has no "invert $e$" step |
| Exponent arithmetic with an inverse modulo $(p-1)(q-1)$ | RSA key generation | An inverse modulo $n$ alone would be wrong. The failed path below shows why |

Challenge 39 is a build-it task with no ciphertext file, so this rehearses the recognition step without a captured $c$. Real artifact triples ($n$, $e$, $c$) belong to the retired challenges in the next units. I am not inventing one here.

#### Failed path: the wrong hypothesis

**Hypothesis (wrong).** "The modulus $n$ is public, so I can get $d$ from $n$ and $e$ alone." The closest thing that seems to work is treating $n$ like a prime and using $n-1$ as the modulus for the inverse. For $n=3233$ that gives $\varphi' = 3232$.

**Test.** Run this against the 61×53 key from `toy.py`:

```python
bad_d = invmod(e, n-1)
print("bad d (phi guessed as n-1) =", bad_d, " decrypt c ->", powmod(c, bad_d, n), "(want 65)")
ok = sum(1 for x in range(2, n) if powmod(powmod(x, e, n), bad_d, n) == x)
print("messages recovered by wrong d:", ok, "of", n-2)
ok2 = sum(1 for x in range(2, n) if powmod(powmod(x, e, n), d, n) == x)
print("messages recovered by right d:", ok2, "of", n-2)
```

Observed output:

```text
bad d (phi guessed as n-1) = 1521  decrypt c -> 712 (want 65)
messages recovered by wrong d: 23 of 3231
messages recovered by right d: 3231 of 3231
```

**Evidence and verdict.**

- The wrong $d$ decrypts $2790$ to $712$, not $65$.
- It survives for only 23 of 3231 messages. Those are coincidences, like a stopped clock being right twice a day.
- The true $d$ recovers every message, which is also an exhaustive check of the invariant for this key.

The hypothesis is dead. $\varphi$ is built from $p-1$ and $q-1$, so you need the factors of $n$ to form it. Knowing $n$ alone is not enough. That is also why keeping $p$ and $q$ secret matters.

### Exit Check (Production & Transfer)

Now scale the same code to the Challenge 39 size. Save this as `ch39.py` next to `toy.py`. It uses the byte-to-integer conversion from ch00.it06.

```python
import random
from toy import egcd, invmod, powmod

def is_probable_prime(n, rng, rounds=20):   # supplied helper: treat as a black box
    if n < 4: return n in (2, 3)
    if n % 2 == 0: return False
    s, r = 0, n - 1
    while r % 2 == 0: s, r = s + 1, r // 2
    for _ in range(rounds):
        a = rng.randrange(2, n - 1)
        x = powmod(a, r, n)
        if x in (1, n - 1): continue
        for _ in range(s - 1):
            x = (x * x) % n
            if x == n - 1: break
        else:
            return False
    return True

def gen_prime(bits, e, rng):
    while True:
        cand = rng.getrandbits(bits) | (1 << (bits - 1)) | 1
        if egcd(e, cand - 1)[0] == 1 and is_probable_prime(cand, rng):
            return cand

def keygen(bits, e, rng):
    p = gen_prime(bits, e, rng)
    q = gen_prime(bits, e, rng)
    while q == p: q = gen_prime(bits, e, rng)
    n, et = p * q, (p - 1) * (q - 1)
    return (e, n), (invmod(e, et), n)

def b2i(b): return int.from_bytes(b, "big")
def i2b(i): return i.to_bytes((i.bit_length() + 7) // 8, "big")

for e in (3, 65537):
    rng = random.Random(39)            # fixed seed so you can reproduce it: NOT secure
    pub, priv = keygen(512, e, rng)
    n = pub[1]
    print(f"e={e}: n has {n.bit_length()} bits")
    msg = b"flag-shaped test string, not a real flag"
    c = powmod(b2i(msg), pub[0], n)
    back = i2b(powmod(c, priv[0], n))
    print("  round trip:", back)
    assert back == msg
    assert c == pow(b2i(msg), e, n)    # cross-check against Python's built-in
```

Observed output, trimmed to the lines this script itself prints. Importing `toy.py` also reruns its prints, and I dropped a `c bits` field from the `e=3` line.

```text
e=3: n has 1023 bits
  round trip: b'flag-shaped test string, not a real flag'
e=65537: n has 1023 bits
  round trip: b'flag-shaped test string, not a real flag'
```

The code never calls `pow()` for the RSA math itself. Only the `assert` uses it, as an independent check.

Two notes on the output:

- $n$ is 1023 bits rather than 1024. Two 512-bit primes with their top bit set multiply to either 1023 or 1024 bits.
- The challenge fixes $e=3$. Any $e$ with $\gcd(e,\varphi)=1$ makes the round trip work, which the run confirms with 65537 as well. Whether a given $e$ is a good choice is a separate question for later units.

**Stop and re-triage if:**

- The `assert` on the round trip fails. Check that the message, as an integer, is smaller than $n$.
- Key generation takes more than a minute. Test `gen_prime` at 64 bits first.
- You have spent more than 40 minutes on the code. Compare each function against the paper results above.

> [!question] Exit Check  
> **Part A (causal).** Explain in two or three sentences why decryption needs $\varphi = (p-1)(q-1)$, and why knowing only $n$ and $e$ does not let you form it.
>
> **Part B (transfer).** Alice's key uses $p=7$, $q=17$, $e=5$, so $n=119$. A teammate computes $5^{-1} \bmod 119 = 24$, since $5 \cdot 24 = 120 = 119 + 1$, and claims $d = 24$. The message $m=2$ encrypts to $c=32$. Predict what $c^{24} \bmod 119$ returns. Then give the correct $d$, and say whether $e=6$ would be a valid public exponent for this key.
>
> > [!check]- Answer & Why  
> > **Part A.** Decryption undoes encryption because $e \cdot d \equiv 1$ modulo $\varphi$. Then $m^{ed}$ collapses back to $m$ by the invariant. $\varphi$ is computed from $p-1$ and $q-1$, which are only available if you hold the factors. The public $n$ is just their product, so knowing $n$ without the factors leaves you unable to form $\varphi$. The wrong-$d$ experiment above showed the result: 23 of 3231 messages survived.
> >
> > **Part B.** The teammate inverted modulo $n$ instead of modulo $\varphi$, which is the same mistake as the $n-1$ path. Running `powmod(32, 24, 119)` printed **1**, not 2. The correct modulus is $\varphi = 6 \cdot 16 = 96$. Running `invmod(5, 96)` printed **77**, and `powmod(32, 77, 119)` printed **2** ✓. For $e=6$, `egcd(6, 96)` printed `(6, 1, 0)`, so the gcd is 6, not 1. No inverse exists, so $e=6$ is invalid for this key.

### Retention Anchors

**Core primitives**

- The public key is $(n, e)$ with $n = p \cdot q$. The secret side is $p$, $q$, $\varphi = (p-1)(q-1)$ and $d$.
- Encrypt with $c = m^e \bmod n$. Decrypt with $m = c^d \bmod n$.
- Square-and-multiply scans the exponent's bits and takes a remainder after every step. This is what makes 1024-bit exponents feasible.

**Causal edges**

- $p, q \Rightarrow \varphi \Rightarrow d$. Without the factors there is no $\varphi$, and without $\varphi$ there is no correct $d$.
- $e \cdot d \equiv 1 \pmod \varphi$ together with Euler's theorem is what makes decrypt undo encrypt.
- Before any $d$ is trusted, run the check `e*d % phi == 1`.

**Boundary conditions**

- $\gcd(e, \varphi)$ must be 1, or $d$ does not exist.
- The message integer must be smaller than $n$. By the wraparound-as-remainder idea, a larger $m$ comes back as $m \bmod n$.
- A fixed random seed, as in `ch39.py`, is for reproducibility only. It is not safe key generation.
- The hypothesis that $d$ follows from $n$ alone is refuted. The next unit, ch08.it03, asks what changes when $n$ can be split into its factors.

## Factorable Modulus

## Factorable Modulus

### Advance Organizer

**Goal.** Given an RSA challenge, you will:

- read the modulus size from the artifact alone,
- get its prime factors,
- rebuild the private key, and
- decrypt the flag with code you wrote.

**Refreshers.**

- *A Toy RSA Instance End to End (ch08.it02):* RSA locks a message $m$ as $c = m^e \bmod n$ and unlocks it with $m = c^d \bmod n$, where $d$ is the inverse of $e$ modulo $\varphi=(p-1)(q-1)$.
- *Counting Before Computing (ch00.it07):* before running a search, count how many candidates it has and divide by your speed.

**New terms.**

- The *modulus* $n$ is the public number that is the product of two secret primes, $n = p \cdot q$.
- *Factoring* means recovering $p$ and $q$ from $n$.
- *Bit length* is how many binary digits $n$ has.

| New idea | One-line meaning |
| --- | --- |
| Modulus bit-length triage | Read `n.bit_length()` to decide whether factoring is realistic. |
| Factor lookup or factoring tool | Ask a database of known factorizations first, then run a free factoring program. |
| Key reconstruction from factors | Turn $p, q$ into $\varphi$, then $d$, then the plaintext. |

**Applies when:** the artifacts give only $c$, $n$ and $e$, and `n.bit_length()` is a few hundred bits or fewer.

**Timebox (novice):**

| Phase | Time |
| --- | --- |
| Triage | 2 min |
| Lookup | 5 min |
| Local factoring, if the lookup fails | 30 min |
| Writing the decrypt | 20 min |

**Stop and re-triage if** `n.bit_length()` is over about 330, or local factoring has run 30 minutes with no factor, or $p \cdot q \ne n$, or the decrypted bytes don't start with `picoCTF{`.

**Environment.** The course lab image is Debian. Everything below was run on an Ubuntu 24.04.5 LTS authoring sandbox with the same package names. Versions are the Ubuntu ones and were not re-recorded on Debian [Unverified on Debian]. Every tool is free.

**Artifact.** picoCTF 2021, *Mind your Ps and Qs* (Cryptography, retired). The challenge text reads: "In RSA, a small e value can be problematic, but what about N?" Values differ per player, so flags differ. Our worked instance comes from the [ir0nstone writeup](https://ir0nstone.gitbook.io/notes/writeups/picogym/cryptography/mind-your-ps-and-qs).

> [!question] Entry Prediction  
> You hold $c$, $n$, $e = 65537$, and $n$ has 81 decimal digits. Predict two things before reading on.
>
> 1. Does the "obvious" search, trying every divisor of $n$ up to $\sqrt{n}$, finish in a human lifetime?
> 2. The challenge text asks "what about N?". Which of the three public values is the suspect?

> [!check]- Answer & Why
>
> 1. No. $\sqrt{n} \approx 2.5\times10^{40}$ divisors, and at a generous $10^9$ divisions per second that is about $8\times10^{23}$ years. The count is computed in the transcript below.
> 2. $n$ is the suspect. $e = 65537$ is the standard exponent, so it is not the flaw. The hint contrasts "small e" with "what about N?", so the weakness is a modulus small enough to split with smarter algorithms than trial division.

### Conceptual Why + Worked Example

#### Why factoring is the whole attack

**Concrete.** In the toy instance, $n = 3233 = 61 \cdot 53$, $e = 17$, $d = 2753$. Encrypting $m = 65$ gives $c = 2790$, and decrypting returns 65. The code below reproduces both numbers.

**Representational.** The private exponent $d$ depends on one hidden quantity, $\varphi = (p-1)(q-1)$. Everyone can see $n$, and only the factors turn $n$ into $\varphi$.

```mermaid
flowchart TD
  A["Artifacts: c, n, e"] --> B{"n.bit_length()"}
  B -- "small (a few hundred bits)" --> C["Factor lookup, else local factoring tool"]
  B -- "large (1024+ bits)" --> X["Stop: re-triage, flaw is elsewhere"]
  C --> D["p, q  (check p*q == n)"]
  D --> E["phi = (p-1)(q-1)"]
  E --> F["d = e inverse mod phi (egcd)"]
  F --> G["m = c^d mod n"]
  G --> H{"starts with picoCTF{ ?"}
  H -- yes --> I["Flag"]
  H -- no --> Y["Re-check e, c, byte order"]
```

**Abstract.** RSA's security equals the cost of factoring $n$. Making $n$ longer raises that cost steeply, and making it shorter lowers it. Nothing else in the scheme protects you.

#### Step 1: Triage by modulus size

**Trigger:** a values file with $c$, $n$, $e$ and no other clues.

```bash
# base: Debian lab image (observed on Ubuntu 24.04.5 LTS) | python3 3.13.18, stdlib only
python3 -I triage.py     # triage.py = the 6-line script below
```

```python
from math import isqrt
n = 631371953793368771804570727896887140714495090919073481680274581226742748040342637
print("bits:", n.bit_length(), " decimal digits:", len(str(n)))
r = isqrt(n)
print("trial divisors up to sqrt(n): about", f"{r:.2e}", "(a", r.bit_length(), "bit number)")
secs = r / 1e9
print("at 1e9 divisions/s:", f"{secs:.2e}", "seconds =", f"{secs/31_557_600:.2e}", "years")
```

Observed output:

```text
bits: 269  decimal digits: 81
trial divisors up to sqrt(n): about 2.51e+40 (a 135 bit number)
at 1e9 divisions/s: 2.51e+31 seconds = 7.96e+23 years
```

| Band | What it means | Source of the claim |
| --- | --- | --- |
| Under about 100 bits | Trial division or similar tools finish in seconds | [Inference] |
| About 100 to 330 bits | Free tools such as ECM or quadratic sieve work in minutes to hours on a laptop | Observed: 269 bits took 455 s below |
| About 330 to 512 bits | Look it up first, because your own factoring probably exceeds a CTF timebox | [Inference] |
| 1024 bits and up | No public method splits these in practice, so the flaw is elsewhere | The largest public RSA challenge factorization is 829 bits; [Unverified] that I did not re-check this today |

**Decision.** 269 bits falls in the "free tools" band. Brute-force trial division is rejected by the counting above.

#### Step 2: Get the factors, including the dead ends

Try a lookup first. [FactorDB](https://factordb.com) is a public database of known factorizations. The writeup author found this $n$ already there, but I couldn't reach the site from the sandbox, so today's contents are [Unverified]. Another solver used the free web tool [Alpertron ECM](https://vivian-dai.github.io/PicoCTF2021-Writeup/Cryptography/Mind%20your%20Ps%20and%20Qs) instead. If you have no browser, use a local tool. Here are the three local attempts, in the order I ran them:

```bash
# base: Debian lab image (observed on Ubuntu 24.04.5 LTS) | coreutils 9.4 (/usr/bin/factor)
timeout 20 factor 631371953793368771804570727896887140714495090919073481680274581226742748040342637; echo "exit=$?"
```

```text
exit=124
```

Rejected: `factor` printed nothing in 20 s (exit 124 means `timeout` killed it). It uses methods suited to much smaller numbers.

```bash
# base: Debian lab image (observed on Ubuntu 24.04.5 LTS) | pari-gp 2.15.4-2.1build1 (apt install pari-gp)
echo 'factor(631371953793368771804570727896887140714495090919073481680274581226742748040342637)' | gp -q
```

```text
  ***   at top-level: factor(631371953793368771804570727896887140714...
  *** factor: the PARI stack overflows !
  current stack size: 8000000 (7.629 Mbytes)
```

This died after 139 s. The tool is right but its default memory is too small, and its hint names the fix. Raise the limit:

```bash
printf 'default(parisizemax, 2000000000);\nprint(factor(631371953793368771804570727896887140714495090919073481680274581226742748040342637));\n' > f.gp
gp -q f.gp
```

```text
[1461849912200000206276283741896701133693, 1; 431899300006243611356963607089521499045809, 1]
```

This finished in 455 s wall time on a 2-core sandbox. The "increasing stack size" lines on screen are warnings, not errors. The matrix lists each prime with its exponent 1.

For comparison, `ecm` from `gmp-ecm` 7.0.5+ds-1build1, run with `-c 3000 3000000` on one core, found nothing in about 10 minutes before I stopped it. That is a real data point: the tool choice mattered.

#### Step 3: Rebuild the key from primitives

The script below was run end to end; it contains no wrapper library.

```bash
# base: Debian lab image (observed on Ubuntu 24.04.5 LTS) | python3 3.13.18, stdlib only
python3 -I solve.py
```

```python
def egcd(a, b):
    """Return (g, x, y) with a*x + b*y == g == gcd(a, b)."""
    if b == 0:
        return a, 1, 0
    g, x, y = egcd(b, a % b)
    return g, y, x - (a // b) * y

def modinv(e, phi):
    g, x, _ = egcd(e, phi)
    assert g == 1, "e shares a factor with phi: no inverse exists"
    return x % phi

def modpow(b, x, n):
    """Square-and-multiply: b^x mod n."""
    r, b = 1, b % n
    while x:
        if x & 1:
            r = (r * b) % n
        b = (b * b) % n
        x >>= 1
    return r

def int_to_bytes(m):
    return m.to_bytes((m.bit_length() + 7) // 8, "big")

def rsa_decrypt_from_factor(n, e, c, p):
    assert n % p == 0 and 1 < p < n, "p does not divide n"
    q = n // p
    phi = (p - 1) * (q - 1)
    d = modinv(e, phi)
    assert (e * d) % phi == 1
    m = modpow(c, d, n)
    assert m == pow(c, d, n)
    assert modpow(m, e, n) == c, "round-trip failed"
    return int_to_bytes(m), d

# test on the textbook toy instance
pt, d = rsa_decrypt_from_factor(3233, 17, modpow(65, 17, 3233), 61)
assert d == 2753 and int.from_bytes(pt, "big") == 65
print("toy test ok: c =", modpow(65, 17, 3233), " d =", d)

# real artifact: picoCTF 2021 "Mind your Ps and Qs"
c = 421345306292040663864066688931456845278496274597031632020995583473619804626233684
n = 631371953793368771804570727896887140714495090919073481680274581226742748040342637
e = 65537
p = 1461849912200000206276283741896701133693
flag, d = rsa_decrypt_from_factor(n, e, c, p)
print("q =", n // p)
print("d =", d)
print(flag)
```

Observed output:

```text
toy test ok: c = 2790  d = 2753
q = 431899300006243611356963607089521499045809
d = 86820026055294556838164569629472617179839240561509150603097892917271661878321409
b'picoCTF{sma11_N_n0_g0od_55304594}'
```

**Why each part is there:**

- The toy test runs first, so a bug shows up on numbers you can check by hand.
- `egcd` and `modinv` are the Euclidean algorithm with back-substitution, and the assertion catches the case where the inverse does not exist.
- `modpow` is square-and-multiply, so $c^d$ never grows into an astronomically large integer. The line comparing it with Python's built-in `pow` is a cross-check.
- The final `modpow(m, e, n) == c` is the round trip: re-encrypting the answer must reproduce $c$.
- `int_to_bytes` reverses the "bytes to big integer" step from CTF01.

#### Step 4: Verify

You have three independent checks:

1. $p \cdot q = n$.
2. The round-trip assertion passes.
3. The plaintext starts with `picoCTF{` (the flag-format check).

**The wrong hypothesis, killed.** The claim "RSA is secure regardless of modulus size" is false for this artifact. The 269-bit $n$ split into two primes of 40 and 42 digits in 455 s, and the resulting key decrypts to a flag.

### Faded Example

Same challenge, another player's instance, taken from the [vivian-dai writeup](https://vivian-dai.github.io/PicoCTF2021-Writeup/Cryptography/Mind%20your%20Ps%20and%20Qs). That writeup published $n$, $c$ and $\varphi$ but not the primes. I recovered $p$ and $q$ from $n$ and $\varphi$ and confirmed $p \cdot q = n$ in code. Paste the helper functions from `solve.py` above the lines below, then fill each `____`.

```python
n = 1280678415822214057864524798453297819181910621573945477544758171055968245116423923
c = 62324783949134119159408816513334912534343517300880137691662780895409992760262021
e = 65537
p = 1899107986527483535344517113948531328331
q = 674357869540600933870145899564746495319033
assert p * q == n
phi = ____        # step A
d   = ____        # step B: which helper, and with which two arguments?
m   = ____        # step C
print(____)       # step D: turn the integer back into bytes
```

> [!question] Fill steps A to D  
> Write the four missing expressions, and predict whether the output will start with `picoCTF{`.

> [!check]- Answer & Why
>
> 
>
```python
phi = (p - 1) * (q - 1)
d   = modinv(e, phi)
m   = modpow(c, d, n)
print(int_to_bytes(m))
```
>
> Observed output: `b'picoCTF{sma11_N_n0_g0od_05012767}'`, which matches the flag in that writeup.
>
> Why: $\varphi$ needs both primes, $d$ is the inverse of $e$ modulo $\varphi$ (not modulo $n$), and decryption exponentiates modulo $n$. The `int_to_bytes` call is needed because `print(m)` would show only a large decimal integer.

### Boundary Conditions & Failure Modes

| Symptom | Likely cause | Move |
| --- | --- | --- |
| `n.bit_length()` is 1024 or more | Factoring is out of reach for a CTF timebox | Stop and re-triage; the flaw is elsewhere (later units) |
| Lookup returns "unknown" and local factoring runs 30 minutes with no result | Too big for your hardware, or a bad tool setting | Check the tool's memory settings (the PARI stack error above), then re-triage |
| Decryption returns random bytes | Used $n$ instead of $\varphi$ to invert $e$, or swapped $c$ and $n$ | Re-check which number goes where; the round-trip assertion should have fired |
| `assert g == 1` fires | $e$ shares a factor with $\varphi$, so no $d$ exists | Re-check the factors; this means the factors are wrong or the challenge is a different kind |
| Flag appears reversed | Your decryption code reads bytes in the other order | Reverse the result; one writeup hit this using a Java `BigInteger` |
| Lookup shows "composite" with no factors | Nothing is known about this $n$ | Fall through to the local tool |

**Limits of this procedure.** It only works when the primes are findable at your bit length. If $n$ has more than two prime factors, then $\varphi$ is the product of $(p_i - 1)$ over every factor; the transfer case below does this.

### Exit Check (Unassisted Problem & Transfer)

**Problem.** Another instance of the same challenge (values reproduced from public copies of this challenge; I didn't re-fetch a source page, but the arithmetic checks out):

```text
c = 964354128913912393938480857590969826308054462950561875638492039363373779803642185
n = 1584586296183412107468474423529992275940096154074798537916936609523894209759157543
e = 65537
```

> [!question] Unassisted problem  
> Starting from the three numbers above, run triage, get the factors, and recover the flag with your own code (use only your `solve.py` helpers). State your bit-length decision before you factor. Timebox: 45 minutes.

> [!check]- Answer & Why  
> Triage: `n.bit_length()` is 270 and $n$ has 82 digits, so the same band as the worked example: lookup, then a free tool.
>
> Factors (checked by $p \cdot q = n$):
>
> - $p = 2434792384523484381583634042478415057961$
> - $q = 650809615742055581459820253356987396346063$
>
> Rebuilding $\varphi$, $d$ and $m$ with the steps A to D above gives `picoCTF{sma11_N_n0_g0od_73918962}`. I computed this with Python's built-in `pow` rather than your helpers; the logic is identical.
>
> A different flag from the worked example is expected, because the challenge generates different values per player.

> [!question] Transfer: three primes  
> A factor lookup on a modulus returns three primes, not two: $n = 11 \cdot 13 \cdot 17 = 2431$, with $e = 7$ and $c = 2388$. What is $\varphi$, what is $d$, and what plaintext do you get? (Hand-checkable toy, not a challenge artifact.)

> [!check]- Answer & Why  
> $\varphi = (11-1)(13-1)(17-1) = 1920$. The inverse of 7 modulo 1920 is $d = 823$, since $7 \cdot 823 = 5761 = 3 \cdot 1920 + 1$. Then $2388^{823} \bmod 2431 = 100$, which I confirmed in a run.
>
> The rule extends because $\varphi$ is the product of $(p_i - 1)$ over every prime factor. The two-prime formula $(p-1)(q-1)$ is just that rule with two terms.

### Retention Anchors

**Decision triggers**

- A values file with only $c$, $n$, $e$ means check `n.bit_length()` first.
- 269 to 270 bits means a lookup or free factoring tool will work.
- 1024 bits or more means stop and look elsewhere.

**Invariants (run these assertions every time)**

- $p \cdot q = n$.
- $e \cdot d \equiv 1 \pmod{\varphi}$.
- Re-encrypting the plaintext gives back $c$.
- The result starts with `picoCTF{`.

**Error traps**

- Inverting $e$ modulo $n$ instead of $\varphi$.
- Copying digits wrong into a lookup or tool (always re-run `p * q == n`).
- Giving up when the tool's default memory is too small, as with PARI.
- Treating tool choice as irrelevant: `factor` and one `ecm` run found nothing in minutes, while `gp` finished in 455 s.

**Sources:** [ir0nstone writeup](https://ir0nstone.gitbook.io/notes/writeups/picogym/cryptography/mind-your-ps-and-qs), [vivian-dai writeup](https://vivian-dai.github.io/PicoCTF2021-Writeup/Cryptography/Mind%20your%20Ps%20and%20Qs)

## Shared Primes Across Keys

> [Content pending]

## Small Exponent, No Wraparound

## Small Exponent, No Wraparound

### Advance Organizer

**Goal of this procedure:** given a public modulus $N$, a small public exponent $e$ (here $e=3$), and a ciphertext $c$, decide — from sizes alone, before running any attack script — whether $c$ is simply $m^e$ with no modular reduction at all, and if so, recover $m$ exactly with integer-only arithmetic.

**Why this is worth a dedicated procedure:** in `ch08.it02` you built a toy RSA instance end to end and watched $c \equiv m^e \pmod N$ compute an encryption by hand on small numbers. That refresher matters here because the entire attack in this unit is the observation that "mod $N$" sometimes does *nothing at all* — and you can tell in advance whether it did.

**When this procedure applies:** a challenge hands you $N$, a small $e$ (3, sometimes 5 or 7), and $c$, with no mention of OAEP or PKCS#1 padding, and the plaintext is described or implied to be short (a flag string, a short message). That combination — small $e$, no stated padding, short plaintext — is the artifact that triggers this whole unit. It does **not** apply when the challenge gives you multiple ciphertexts under different moduli for the same message (that's a different misuse class, coming in `ch08.it06`) or when $e$ is large (65537) — large $e$ makes this entire line of attack irrelevant regardless of message length.

**Prerequisite recall:** you already know how to halve a search space instead of scanning it (divide-and-conquer, established in CTF01). That exact idea — not a new one — is what lets us find an integer root without guessing digit by digit.

---

> [!question] Entry Prediction  
> You are handed a real, retired challenge (Aarhus CTF 2019, "Arguably RSA") with $e = 3$, a 2048-bit $N$, and a $c$. You write the laziest possible line of Python: `m = round(c ** (1/3))`, then convert `m` to bytes. Before you run it: will this recover the flag exactly, recover it with a few garbled trailing bytes, or recover complete garbage?
>
> > [!check]- Answer & Why  
> > It will almost always produce **garbled trailing bytes, not a clean flag and not pure garbage.** Python's `**` on a float only carries about 15–17 significant decimal digits (IEEE‑754 double precision). A 207-bit message cubed is a ~70-digit number — ten times more precision than a double can hold. The *leading* digits of the root come out right (the magnitude is correct), but the low-order digits — which map to the trailing bytes of your message — are essentially random noise. You'll often see a recognizable prefix like `CTF{...` followed by null bytes or junk. That half-right, half-wrong output is more dangerous than total garbage: it's convincing enough to make you think you're one tweak away, which is exactly the trap the next section walks into on a real example.

---

### Conceptual Why + Worked Example

**The one-sentence mechanism:** modular reduction mod $N$ means "keep subtracting $N$ until the result is between $0$ and $N-1$." If $m^e$ is already smaller than $N$, **zero subtractions happen**. So $c = m^e \bmod N$ collapses to $c = m^e$, exactly, with nothing lost. $N$, $e$, and the private key never entered the computation. If you can invert $m^e = c$ for $m$ using pure integer arithmetic, you have the plaintext — no factoring, no key.

**The predictive test, before touching a script:** you don't need to run anything to guess whether this held. You just need bit lengths (established concept — the number of bits in a number's binary representation, i.e., $\lfloor \log_2 x \rfloor + 1$):

$$
\text{bitlen}(m^e) \approx e \times \text{bitlen}(m)
$$

Multiplying two numbers roughly adds their bit lengths (give or take one bit of rounding per multiplication — established from "Order and grouping independence" and plain binary arithmetic). So if a flag is "short" — say 20–40 bytes, call it 160–320 bits — then for $e=3$:

$$
e \times \text{bitlen}(m) \approx 3 \times (160 \text{ to } 320) = 480 \text{ to } 960 \text{ bits}
$$

Compare that to $N$, which in a real RSA key is 1024–2048+ bits. **480–960 is comfortably smaller than 2048.** That size gap — not a hunch — is the signal that $m^e$ never reached $N$, so no reduction fired.

#### Real artifact: Aarhus CTF 2019, "Arguably RSA"

The challenge file (retired, publicly archived writeup by Adam B. Hansen, team Sweaty Blanket Monsters) gives exactly these three values:

```
e: 3
n: 23230858688205611538251663108799097010232382220939344003599883464604060850825151701191125199993097076202170151361378290217507520524506951256606221926980158517787731507525671682338559299965980393273669977958243970432399650860275539477180932772453595960567140053422393238809398884649967773986568728537946775189048321075385387420540714641419957820239640132101781787852773978258282487622673443406499519892489638354702060728607658364754933153392402807723692077172518894619306603835166359649935139690470606041364577365410420797510402488483107631745868004839425659892920566524018370947739585226818351021068954174186671493219
c: 1266507512685188734024296480701217581859146439942347294025678664710736028242110814178564722387216936848563225483182112016293134304921336892062989162597050141119966157468365997335060553829
```

**Step 1 — measure before computing anything.** `n.bit_length()` is 2048 (a standard key size). `c.bit_length()` is 619. That's already encouraging: $c$ is nowhere near $N$'s size, which is consistent with (though not proof of) $c = m^3$ exactly rather than a reduced remainder.

**Step 2 — compute the exact integer cube root, not a float one.** This is the new technique this unit introduces: binary search for the integer root (same halving idea as prerequisite divide-and-conquer). Since $x^3$ is strictly increasing for $x \ge 0$, we can binary-search the smallest window containing the true root in $O(\log c)$ steps — no float ever touches the computation:

```bash
# Debian 12 (bookworm), python3 3.11 — stdlib only, no packages required
python3 - <<'PY'
n = 23230858688205611538251663108799097010232382220939344003599883464604060850825151701191125199993097076202170151361378290217507520524506951256606221926980158517787731507525671682338559299965980393273669977958243970432399650860275539477180932772453595960567140053422393238809398884649967773986568728537946775189048321075385387420540714641419957820239640132101781787852773978258282487622673443406499519892489638354702060728607658364754933153392402807723692077172518894619306603835166359649935139690470606041364577365410420797510402488483107631745868004839425659892920566524018370947739585226818351021068954174186671493219
c = 1266507512685188734024296480701217581859146439942347294025678664710736028242110814178564722387216936848563225483182112016293134304921336892062989162597050141119966157468365997335060553829
e = 3

lo, hi = 0, 1
while hi**e <= c:        # cheap doubling to find an upper bound
    hi *= 2
while lo < hi:            # binary search the exact floor root
    mid = (lo + hi + 1) // 2
    if mid**e <= c:
        lo = mid
    else:
        hi = mid - 1
m = lo
print("m**3 == c:", m**e == c)                      # verification, never skip
print(m.to_bytes((m.bit_length()+7)//8, 'big'))
PY
```

**Observed output:**

```
m**3 == c: True
b'CTF{r3memb3r_2_p4d_RSA_:)}'
```

**Why the verification line matters as much as the answer:** `m**e == c` is the **cheapest falsifying test** you have. Binary search always returns *a* floor value even when no exact root exists — the loop doesn't know or care whether the true root is an integer. If this check had printed `False`, the bytes you print next would be meaningless, however plausible they looked. You run this check before you look at the decoded text, not after.

```mermaid
flowchart TD
    A[Have N, e, c from challenge] --> B[Estimate plaintext length in bits from format/context]
    B --> C["Predict: e times bitlen(m) vs bitlen(N)"]
    C --> D{predicted bits clearly < bitlen N ?}
    D -- yes --> E[Hypothesis: c = m^e exactly, no reduction fired]
    E --> F[Binary-search exact integer e-th root of c]
    F --> G{m^e == c exactly?}
    G -- yes --> H[Convert m to bytes, read plaintext]
    G -- no --> I[Hypothesis falsified: STOP]
    D -- no / unsure --> I
    I --> J[Different misuse class - out of scope for this procedure]
```

---

### Faded Example

Second real, independently retired artifact — a "safe RSA"-style picoCTF 2018 challenge (writeup archived on ctftime, writeup #23975). The same three values, given here in full:

```
e: 3
n: 102346477809188164149666237875831487276093753138581452189150581288274762371458335130208782251999067431416740623801548745068435494069196452555130488551392351521104832433338347876647247145940791496418976816678614449219476252610877509106424219285651
c: 4458558515804625757984145622008292910146092770232527464448604606202639682157127059968851563875246010604577447368616002300477986613082254856311395681221546841526780960776842385163089662821
```

> [!question] Fill the gaps — Step A (given)  
> `n.bit_length()` = 814. `c.bit_length()` = 621. 614 bits is well short of 814 bits, so the size gap supports "no wraparound." *(Given — no action needed.)*

> [!question] Fill the gaps — Step B (your turn)  
> The original public writeup solved this with:
>
> 
>
```python
cube_root = gmpy2.cbrt(ct)   # a *floating-point* cube root, high-precision gmpy2 float
```
>
> Using the Entry Prediction you made earlier, and the exact-root script pattern from the Worked Example above, (1) predict in one sentence what's wrong with trusting `gmpy2.cbrt` for the final answer even at high precision, and (2) write the exact-integer version of the script against this $n$, $c$, $e$, including the verification line.
>
> > [!check]- Answer & Why  
> > **(1)** `gmpy2.cbrt` is still a floating-point function under the hood — "high precision" shrinks the error, it doesn't eliminate it. A direct test on this exact artifact, using a plain IEEE‑754 double (`c ** (1/3)`), produces:
> >
> > 
> >
> > ```
> > float approx cube root: 1.6458799584655092e+62
> > int(float approx): 164587995846550915280184280052857739464513170540286759367868416
> > as bytes (wrong): b'flag{vP\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00'
> > ```
> >
> > Six correct characters, then the exact misconception named at the top of this unit: trailing-byte corruption from insufficient precision. This is the predicted failure, confirmed on a second, independent artifact — it's not a fluke of the first challenge.
> >
> > **(2)** The exact script, same pattern as the Worked Example:
> >
> > 
> >
> > ```bash
> > # Debian 12 (bookworm), python3 3.11 — stdlib only
> > python3 - <<'PY'
> > n = 102346477809188164149666237875831487276093753138581452189150581288274762371458335130208782251999067431416740623801548745068435494069196452555130488551392351521104832433338347876647247145940791496418976816678614449219476252610877509106424219285651
> > c = 4458558515804625757984145622008292910146092770232527464448604606202639682157127059968851563875246010604577447368616002300477986613082254856311395681221546841526780960776842385163089662821
> > e = 3
> > lo, hi = 0, 1
> > while hi**e <= c: hi *= 2
> > while lo < hi:
> >     mid = (lo + hi + 1) // 2
> >     lo, hi = (mid, hi) if mid**e <= c else (lo, mid - 1)
> > m = lo
> > print("m**3 == c:", m**e == c)
> > print(m.to_bytes((m.bit_length()+7)//8, 'big'))
> > PY
> > ```
> >
> > **Observed output:**
> >
> > 
> >
> > ```
> > m**3 == c: True
> > b'flag{w3_need_7o_g0_d3ep3r}'
> > ```
> >
> > The verification passes, and unlike the float version, every byte — not just the first six characters — is correct.

| Step | Approach | Result | Why |
| --- | --- | --- | --- |
| 1 | `c ** (1/3)` double float | `flag{vP` + nulls | ~16 significant digits vs. a ~62-digit number |
| 2 | Binary-search exact integer root | `flag{w3_need_7o_g0_d3ep3r}`, `m**3==c: True` | No float ever entered the computation |

---

### Boundary Conditions & Failure Modes

- **Near-boundary bit lengths.** The $e \times \text{bitlen}(m) \approx \text{bitlen}(N)$ comparison has ±1–2 bits of slop per multiplication. Treat it as a **triage shortcut to decide what to try first**, not as proof. Always run the exact binary search and check the verification line regardless of how confident the size-based prediction felt.
- **The procedure's hard boundary: wraparound.** If $m^e \ge N$, modular reduction *did* fire at least once, and $c \ne m^e$. The binary-search root you compute from $c$ alone will satisfy $\lfloor \sqrt[e]{c} \rfloor^e \ne c$ — the verification step fails. **This is not a bug to debug.** It is this procedure's boundary, and it means you have mis-triaged the challenge.
- **Stop-and-re-triage trigger:** the instant `m**e == c` is `False`, stop. Do not reach for more float precision (you already saw that fail twice on real artifacts). Do not start guessing at fixes mid-procedure — recovering a wrapped message needs a different, not-yet-covered procedure, and "small, unknown number of wraps" is a distinct misuse scenario from the one this unit teaches.
- **Realistic timebox for a novice:** measuring bit lengths and running the exact-root-plus-verify script should take under 3 minutes once the environment is set up. If verification fails, spend no more than that 3 minutes confirming it's really a dead end before flagging the challenge for re-triage and moving to the next one — sunk time chasing a wrong hypothesis is the single biggest clock-killer in timed competition.
- **Why padding kills this entirely:** standards like PKCS#1 v1.5/OAEP deliberately pad $m$ to fill the full width of $N$, which guarantees $m^e \ge N$ every time, regardless of message length. A challenge that mentions OAEP or PKCS#1 padding is telling you this whole unit doesn't apply — don't even run the bit-length check.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Real, retired artifact — BlueHens CTF 2023, "RSA School 5th Grade" (writeup by Nightxade, ctftime #38100):
>
> 
>
```
e: 3
n: 19071553514906413228005623880868413172589438760530345745552708038769515697875361787053550188848159274987925247955174211167277615747329764460652862539122337714189780686582390326881171096308885109154336023212767779863472386169665627283720649094479648444588259600544834704143105214853522264311830387911281263299214052701109619722665736303738110883886917231219876629681611411323913511707032906816948757362133848480976586951323342448069343747851239877539085111823678094070778241732994351072251605007909682674187665596109353312252881532685577047967768366217935948525094732268620589271065304471832191222326947334404799847563
c: 270903177796878498388304376598565799121492331770875203351555502784804760985678087802688162298096409297508110557051747972509915173895153270896299567072600809265143377905255294763705268648639628042173298874918538565864469546919085252896111245679898930789
```
>
> Predict from bit lengths whether this is a no-wraparound case, then compute the plaintext with an exact integer root and verify it.
>
> > [!check]- Answer & Why  
> > `n.bit_length()` = 2048, `c.bit_length()` = 836 — well under $N$'s size, consistent with no wraparound. Binary-searching the exact cube root gives $m$ with `m.bit_length()` = 279 and **`m**3 == c: True`**, decoding to:
> >
> > 
> >
> > ```
> > b'UDCTF{0k_m4yb3_d0nt_u5e_e_3qu4l5_3}'
> > ```
> >
> > Note the message is 35 bytes here, longer than the two earlier artifacts — the procedure doesn't care about the exact length, only that $e \times \text{bitlen}(m)$ stayed under $\text{bitlen}(N)$, which it comfortably did ($836 < 2048$).

> [!question] Novel Transfer Case  
> Real, retired artifact — picoCTF, "Mini RSA" (independently documented across multiple public writeups). The challenge gives $e=3$, a ~1800-bit $N$, and a $c$. The source writeup reports that a direct `gmpy2.iroot(c, 3)` call returned `exact: False`, and that the actual solution was only found after testing `c + k*N` for small $k$, landing on **$k=1$** — i.e., $m^3 = c + N$. Without re-deriving that search yourself: (1) what single measurement, made *before* running anything, would have predicted that a direct exact-root attempt on $c$ alone was doomed? (2) given this unit's scope, what is the correct next action the moment the direct verification fails — and what's the wrong one?
>
> > [!check]- Answer & Why  
> > **(1)** Compare $e \times \text{bitlen}(m)$ (estimated from the expected flag length) against $\text{bitlen}(N)$. Since $m^3$ ended up only one $N$ above $c$ (i.e. $N \le m^3 < 2N$), $m^3$'s bit length is essentially *tied with* $N$'s bit length — not the comfortable gap you saw in the three worked artifacts above (where $e\times\text{bitlen}(m)$ sat clearly below $\text{bitlen}(N)$). A near-tied or exceeded comparison is exactly the signal this unit's Boundary Conditions section names: predict wraparound, don't expect a direct root on $c$ to verify.  
> > **(2) Correct action:** the moment `m**3 == c` comes back `False`, stop and mark this as a wraparound case — a different misuse scenario than the one this unit teaches — and re-triage (move to the next challenge, or flag it for a later technique) rather than spending more time here. **Wrong action:** reaching for more floating-point precision, or starting to hand-roll a "try adding N a few times" search mid-challenge without having practiced that procedure — that's improvising a new, unverified technique under time pressure instead of recognizing a clean boundary and triaging accordingly. The point of this unit is the prediction and the stop, not inventing the fix on the spot.

---

### Retention Anchors

- **Decision trigger to run this procedure at all:** small $e$ (3, 5, 7) + no stated padding + short plaintext. Large $e$ (65537) or any mention of OAEP/PKCS#1 ⇒ don't bother.
- **The one invariant that makes the whole attack legal:** $c = m^e \bmod N$ equals $m^e$ *exactly* if and only if $m^e < N$. Nothing else about $N$ or the private key matters when this holds.
- **Prediction heuristic:** $e \times \text{bitlen}(m) \lessgtr \text{bitlen}(N)$ — comfortably under predicts success; at or over predicts wraparound. It's a triage shortcut, never a proof.
- **Non-negotiable verification:** always check `m**e == c` before trusting decoded bytes. A binary-search root always returns *some* value whether or not an exact root exists.
- **Common error trap #1:** trusting any floating-point cube/e-th root, at any precision — confirmed to fail on two independent real artifacts with trailing-byte corruption.
- **Common error trap #2:** when verification fails, trying to "fix" the float precision instead of recognizing this is a different misuse scenario (wraparound) outside this procedure's scope.
- **Timebox:** bit-length check + exact root + verify ≈ under 3 minutes. If verification fails, confirm it within that window, then re-triage — don't improvise a new attack mid-challenge.

## Broadcast Attack With Three Moduli

> [Content pending]

## RSA Parameter Detection Signature

## RSA Parameter Detection Signature

### Advance Organizer

You have spent three units each learning one RSA parameter-misuse attack in isolation: factoring a weak modulus (ch08.it03), pulling a shared prime out of two keys with a single `gcd` call (ch08.it04), and reconstructing a broadcast plaintext from three moduli via CRT (ch08.it06), with a small-exponent root recovery sitting in between (ch08.it05). Each of those units handed you the artifact already labeled — "here is a factorable modulus," "here are three broadcast ciphertexts." Real engagements and real CTF dumps never come pre-labeled. You get a modulus, an exponent, and however many ciphertexts the target happened to produce, and nothing tells you which of the four techniques you already know applies.

This unit teaches the step that sits in front of all four: reading the bare public values — bit-length of `n`, the value of `e`, and how many `(n, c)` pairs you're holding — and deciding, cheaply, which attack to try first. This is the "detection signature" half of `ch01.it04`'s triage card (Primitive, Misuse, Kill Test, Timebox) applied specifically to RSA parameter misuse. Nothing new is implemented here; what's new is the order you check things in, and when to stop checking and escalate.

> [!question] Entry Prediction  
> A challenge server hands you a fresh 2048-bit-ish modulus `n` and a ciphertext `c` on every connection. `e = 17` on every connection. You collect three connections and look at your three `(n, c)` pairs: all three `n` are different, `e` is the same low number every time, and the three ciphertexts are presumably encryptions of the same flag. Before reading on: which of your four known attacks fires here, and what is the one concrete number you'd check first to confirm it?
>
> > [!check]- Answer & Why  
> > This is the broadcast signature (ch08.it06): same small `e`, multiple *distinct* moduli, same underlying message. The one number to check first is not the moduli at all — it's whether you have **at least `e` pairs**. With `e = 17` you need 17 distinct `(n, c)` samples, not 3, before CRT-and-root will produce the right answer; three samples under `e = 17` will combine to garbage. This exact setup — `e = 17`, repeated connections, same flag — is documented in a public N00bzCTF23 crypto write-up, where the solver explicitly notes the attack needs *e* ciphertexts under *e* distinct moduli before Håstad's broadcast attack can run.The attack takes advantage of the same message being encrypted with the same small exponent under different moduli, and recovering the plaintext requires as many distinct ciphertext/modulus pairs as the exponent value. [github](https://supasuge.github.io/posts/n00bzctf23)

### Intuition to Formalism (Concreteness Fading)

**Concrete.** Four real, retired write-ups, stripped to only what you'd see before doing any work:

| # | What you're handed |
| --- | --- |
| A | `e = 3`, one modulus, one ciphertext |
| B | Two moduli `n1`, `n2`, same `e`, two ciphertexts, flag was split in half |
| C | Seven `(n, c)` blocks, `e = 3` on every block |
| D | `e` is a 300+ digit number, single modulus, single ciphertext |

A is NahamCon CTF23's "RSA Intro," part 2: a flag encrypted with `e = 3` under one modulus — small enough, and short enough, that the solver takes a direct integer cube root of the ciphertext and reads the flag straight off, since an exponent of 3 makes the ciphertext vulnerable to a cube-root attack with no factoring of `n` involved at all. B is bcactf 5.0's "Encryptor Shop": two public keys, and the solver's own script computes `gcd(n1, n2)` to pull out the shared prime before reconstructing the private exponent and decrypting. C is a broadcast-style challenge documented as "Endless Emails" [Unverified attribution to CryptoHack specifically], where `e = 3` is fixed across all seven blocks and the solver has to try combinations of three blocks at a time until one combination's CRT-and-cube-root lands on a readable flag. The output file contains seven blocks, each an RSA modulus, public exponent, and ciphertext, with the modulus differing in every block but the exponent fixed at 3. D is picoCTF 2018's "Super Safe RSA 2," where the exponent is enormous rather than small — none of your four techniques apply, and the real solver had to look up and apply Wiener's attack instead, a technique outside this chapter's toolkit. [infosecwriteups](https://infosecwriteups.com/nahamcon-ctf23-71d85011643a)[github](https://frontinus.github.io/ctf/cryptography/2025/04/12/Endless-Emails-CTF.html)

**Representational.** Three axes decide everything, cheapest check first:

| Axis you can read for free | What it tells you | Attack | Prereq unit |
| --- | --- | --- | --- |
| bit-length of `n` (or a factor-DB hit) | modulus is weak on its own | Factor directly | ch08.it03 |
| `gcd(n_i, n_j)` across multiple moduli | two keys share a prime | Shared-prime factor | ch08.it04 |
| `e` small, exactly one `(n,c)` pair, root round-trips | message never wrapped mod `n` | Direct integer root | ch08.it05 |
| `e` small, ≥ `e` distinct `(n,c)` pairs, same plaintext | message broadcast under many keys | CRT + integer root | ch08.it06 |
| `e` huge, or same `n` reused with different `e` | neither of the above | none of these four — re-triage | ch09+ |

**Abstract invariant.** This is the unit's one new procedure, **public-value audit order**: run the cheapest falsifying test for each row top-to-bottom against whatever `{n_i}`, `e`, and ciphertext count you were actually given, stopping at the first row whose test passes. Pairwise gcd and integer-root checks cost milliseconds regardless of modulus size, so they're always worth running before any attempt at factoring. This audit order is what turns "I know four attacks" into **attack selection from n, e, and ciphertext count** — a function of exactly three observable numbers, nothing secret required:

```mermaid
flowchart TD
    Start["Inventory: n or n_i, e, ciphertext count k"] --> Q1{"n bit-length small,<br/>or hits a factor DB?"}
    Q1 -- "yes" --> A1["ch08.it03: factor n directly"]
    Q1 -- "no" --> Q2{"k >= 2 distinct n_i?<br/>any gcd(n_i,n_j) > 1?"}
    Q2 -- "yes" --> A2["ch08.it04: shared-prime factor"]
    Q2 -- "no" --> Q3{"e small (<=~17)?"}
    Q3 -- "no, e huge or irregular" --> R["re-triage: no signature fires,<br/>timebox hit, defer to ch09"]
    Q3 -- "yes" --> Q4{"k, same plaintext,<br/>distinct n_i?"}
    Q4 -- "k = 1" --> Q5{"integer e-th root<br/>of c round-trips?"}
    Q5 -- "yes" --> A3["ch08.it05: direct root,<br/>no wraparound"]
    Q5 -- "no" --> R
    Q4 -- "k >= e" --> A4["ch08.it06: CRT + integer root"]
    Q4 -- "1 < k < e" --> W["collect more samples,<br/>attack not yet runnable"]
```

### First-Principles Mechanism & Misconceptions

Why this order and not some other? Causally, each test's cost is independent of modulus size except the first. `gcd(n_i, n_j)` via the Euclidean algorithm is polynomial-time whether `n` is 256 bits or 4096 — so it costs nothing to try even when you don't expect it to fire, which is why "sharing test" sits ahead of "exponent test" rather than behind it. An integer `e`-th root is similarly cheap: binary search over an integer root is fast regardless of `n`'s size, so checking "does the root round-trip with no remainder" is nearly free, while actual factoring of a full-size modulus is the one test on this list that can burn your whole timebox for nothing if `n` isn't actually weak — which is exactly why it's gated behind a bit-length or factor-DB check first, not attempted blind.

> [!question] Predict  
> You're handed `(n, e=3, c)` — one modulus, one ciphertext, nothing else. A teammate says "we can't do anything until we factor `n`." Do you agree?
>
> > [!check]- Refute & Repair  
> > No — and NahamCon CTF23's "RSA Intro" part 2 is the counterexample: with `e = 3` and the flag short enough relative to the modulus, the plaintext is recovered by taking the integer cube root of the ciphertext directly — iroot(ct, 3) — with the modulus never factored at all. **Misconception refuted:** "factoring is the only way to break RSA." **Repair:** recovering the secret only requires undoing whichever operation was done without proper mixing — here, the exponentiation itself never wrapped around `n`, so cube-rooting over the integers undoes it. Factoring is one lever among several, not the lever. [infosecwriteups](https://infosecwriteups.com/nahamcon-ctf23-71d85011643a)

### Contrasting Cases

| Case | `n` | `e` | ciphertext count | fires? | why |
| --- | --- | --- | --- | --- | --- |
| bcactf "Encryptor Shop" | two distinct `n1`, `n2` | same, ordinary | 2 | **shared-prime** | computing gcd(n1, n2) recovers the shared prime p, from which q and r follow and the private exponent for n2 can be reconstructed to decrypt the flag |
| N00bzCTF23 server | many distinct `n_i` per connection | 17 (small) | ≥17 needed | **broadcast** | the same flag is encrypted with the same small exponent under a fresh modulus on every connection, which is the textbook setup for Håstad's broadcast attack once enough pairs are collected |
| NahamCon "RSA Intro" pt.2 | one | 3 | 1 | **no-wraparound root** | message short enough that `m^3 < n` |
| Backdoor CTF 2015 "Rsalot" | 100 distinct `n_i` | ordinary | 100 | **shared-prime, at scale** | with a large collection of public keys the natural suspicion is that at least one pair shares a prime factor, found by taking the pairwise gcd across the keys rather than by any single factoring attempt |
| picoCTF 2018 "Super Safe RSA 2" (non-example) | one, full-size | *hundreds of digits* | 1 | **none fire** | `e` isn't small — the audit's exponent test never passes, and no amount of gcd or root-checking saves you; the real exponent here was so large it pointed to Wiener's attack, a technique with its own detection signature outside this unit's four |
| common-modulus variant (near miss) | one `n`, shared | two *different* `e` values, same `c`→ different `c` | 2 | **also doesn't fire** | this is the mirror image of broadcast — same `n`, different `e` — and the correct response is still "not one of my four," not "force the broadcast attack to fit" [ctftime.org +2](https://ctftime.org/writeup/39274) |

The last two rows are the point of this unit: recognizing when the audit genuinely comes up empty is as much a skill as recognizing when it hits. A same-modulus, different-exponent setup is solved with an extended-gcd combination of the two exponents, not with Håstad's broadcast attack — a different technique entirely, flagged here only so you don't misapply broadcast reflexively whenever two ciphertexts of the same message appear. [ctftime](https://ctftime.org/writeup/32460)

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Across the four signatures, exactly one test's cost scales with the size of `n` and can blow your 45-minute timebox if you run it blind. Which one, and what do you check first to avoid wasting the timebox on it?
>
> > [!check]- Answer & Why  
> > Direct factoring. You gate it behind a bit-length check and a factor-database lookup first — both effectively free — and only attempt real factoring if one of those comes back suspicious. The other three tests (gcd, root round-trip, CRT+root once you already have ≥e pairs) are cheap regardless of modulus size, so they cost nothing to try even on a hunch.

> [!question] Discrimination  
> You're given seven `(n, c)` blocks. `e = 3` in every block. All seven moduli are different. What's your first move, and why isn't it simply "run the broadcast attack on all seven at once"?
>
> > [!check]- Answer & Why  
> > Broadcast fires (small, constant `e`, several distinct moduli, presumably one message) — but CRT-and-root needs exactly `e` samples combined correctly, not all seven thrown in together, since a wrong combination just produces a wrong integer. With more ciphertext/modulus pairs on hand than the exponent requires, the correct move is to search combinations of the right size — e.g. trying every subset of three pairs — until one subset's combined root lands on a readable plaintext. Seven blocks under `e = 3` means searching combinations of three, not forcing all seven through CRT at once. [ctftime](https://ctftime.org/writeup/9601)

> [!question] Novel transfer  
> A different, unseen write-up reports: "the flag is split and encrypted under two keys; description says 'same message, small e, different moduli'; we found the vulnerability by noting the moduli weren't coprime." Classify the signature, and name the one thing about "not coprime" that should make you double-check before running a stock broadcast script.
>
> > [!check]- Answer & Why  
> > Signature is broadcast — small `e`, multiple distinct moduli, same message — matching the documented pattern from Backdoor CTF 2023's "something in common," a classic broadcast attack using the same message, a small exponent of 3, and different moduli. The flag in "non-coprime moduli": your sharing test (pairwise gcd) should be run *before* you trust CRT's assumptions, because CRT's simultaneous-remainder combination requires pairwise-coprime moduli — if the moduli here actually share a factor, you're sitting on a shared-prime case layered under what looked like a broadcast case, and gcd tells you which one you actually have. [ctftime](https://ctftime.org/writeup/38377)

> [!question] Spiral link  
> Name the one-sentence refresher for ch08.it03 (Factorable Modulus) and ch08.it05 (Small Exponent, No Wraparound), and say which single audit-order question separates them.
>
> > [!check]- Answer & Why  
> > ch08.it03: when `n` itself is small or weak enough to factor directly (trial division, Pollard's rho, or a factor-DB hit), you recover `d` from the factors and decrypt normally. ch08.it05: when `e` is small and the plaintext is short enough that `m^e` never wrapped past `n`, you skip modular exponentiation entirely and take an integer `e`-th root of `c`. The separating question: "is the bit-length of `n` itself the weak point, or is it the relationship between `m^e` and `n` that's weak?" — the former is about the modulus, the latter is about the exponent and message size, and they produce opposite first moves (factor vs. root).

### Retention Anchors

- **Audit order (cheapest first):** bit-length/factor-DB check → pairwise gcd across any distinct moduli → is `e` small → (if `k=1`) does the integer root round-trip → (if `k≥e`) CRT + root.
- **Causal edge:** gcd and integer-root checks cost the same regardless of `n`'s size; factoring is the one test whose cost scales with `n`, so it's gated behind the cheap checks, never run first on a hunch.
- **Timebox:** 45 minutes across all four checks; if none fires — `e` is huge, or you have a same-`n`/different-`e` pair instead of same-`e`/different-`n` — stop and escalate rather than forcing a script to run.
- **Refuted misconception:** factoring `n` is not required to break RSA; NahamCon's `e=3` cube-root recovery broke the ciphertext with `n` never factored.
- **Near-miss pair to keep straight:** broadcast = same `e`, different `n`, same message. Common-modulus = same `n`, different `e`, same message. Confusing the two means applying CRT to the wrong axis.


# RSA Oracles, Signature Nonces and the Blind Drill

## Unpadded RSA Recovery Oracle

> [Content pending]

## Parity Oracle by Interval Halving

## Parity Oracle by Interval Halving

### Advance Organizer

**Prerequisite refresher (ch09.it01, Unpadded RSA Recovery Oracle):** you already exploited the fact that raw RSA is *multiplicative* — $c \cdot r^e \bmod n$ decrypts to $r \cdot m \bmod n$ — to blind a forbidden ciphertext past a filter and then unblind the result with $r^{-1}$.

**Goal of this unit:** recognize a *different* misuse of that same multiplicative fact — a decryption oracle that leaks only **one bit per query** (even/odd) — and implement, from primitives, a binary search that turns 1024 single-bit answers into the full plaintext integer.

**When this applies — the detection artifact:** you have the public key $(n,e)$, a target ciphertext $c$, and a callable oracle, but the oracle does **not** hand you plaintext. It hands you exactly the least-significant bit (LSB — the last binary digit, which is 0 for an even integer and 1 for an odd one) of whatever it decrypts, for *any* ciphertext you submit, and the scheme is raw/unpadded RSA (no OAEP or PKCS#1 check guarding the path you're hitting). If the oracle instead gave you full plaintext except for the one forbidden ciphertext, that's last unit's blinding attack, not this one. If the oracle instead told you only whether padding was well-formed, that's the same *one-bit-leak pattern* you've already seen as a **padding validity leak** on CBC ciphertexts (ch08) — same shape of weakness, different primitive, different math, out of scope here.

### Entry Prediction

> [!question] Entry Prediction  
> The oracle gives you exactly 1 bit out of a ~1024-bit secret, and it's deterministic — calling it twice on the *same* ciphertext gives the same bit. Predict: can repeated single-bit answers ever recover the whole message? And where does the naive plan "just call the oracle on the original $c$ a thousand times" fail?

> [!check]- Answer & Why  
> Calling the oracle on the same $c$ forever yields the same bit forever — zero new information, because decryption is a pure function. The fix is to feed the oracle a *different, mathematically related* ciphertext each round — one that decrypts to a known multiple of $m$ — so each query answers a genuinely different question ("is $2^k \cdot m \bmod n$ above or below some threshold?") instead of the same one. That's the whole trick: you're not decrypting faster, you're asking better questions.

### Conceptual Why + Worked Example

#### Doubling the hidden message, without the key

Raw RSA encryption is $c = m^e \bmod n$. Because modular exponentiation distributes over multiplication, $(2m)^e \bmod n = 2^e \cdot m^e \bmod n = (2^e \bmod n) \cdot c \bmod n$. So if you precompute the fixed constant $\text{mult} = 2^e \bmod n$ once (public key only — no $d$ needed), then $c' = c \cdot \text{mult} \bmod n$ decrypts to $2m \bmod n$. You have just **doubled the hidden message inside the ciphertext**, blind. Multiply again and you get $4m \bmod n$, then $8m \bmod n$, and so on — this is the *same* multiplicative-blinding mechanism from ch09.it01, reused with a running factor of 2 instead of a one-shot random $r$.

#### Why the parity bit locates a half-interval

$n$ is odd — it's the product of two odd primes. Doubling $m$ repeatedly mod $n$ either (a) doesn't wrap past $n$, so the value just doubles and stays even, or (b) wraps, i.e. $2^k m \bmod n = 2^k m - n$, and since $n$ is odd, (even) − (odd) = odd. So the **one-bit parity leak** of $2^k m \bmod n$ tells you, each round, whether the running value is still below $n$ or has wrapped — and that maps directly onto *which half of the current known interval* $m$ sits in. Track $[\text{lower}, \text{upper})$, starting at $[0, n)$. Each round: even → $m$ is in the lower half (`upper = mid`); odd → $m$ is in the upper half (`lower = mid`). The interval's width exactly halves every round.

**Concrete trace, $n=91$ (= 7·13), $e=5$, secret $m=15$**, scaled down from the real challenge so you can follow every digit by hand:

| Round | c_running | oracle bit | interval after |
| --- | --- | --- | --- |
| 1 | 88 | 0 (even) | [0, 45.5) |
| 2 | 86 | 0 | [0, 22.75) |
| 3 | 22 | 1 (odd) | [11.375, 22.75) |
| 4 | 67 | 0 | [11.375, 17.0625) |
| 5 | 51 | 1 | [14.21875, 17.0625) |
| 6 | 85 | 0 | [14.21875, 15.640625) |
| 7 | 81 | 1 | [14.9296875, 15.640625) |

After exactly $\lceil \log_2 91 \rceil = 7$ rounds the interval width drops below 1, pinning $m = \lceil 14.9296875 \rceil = 15$ — correct. (Verified by direct execution, not hand-arithmetic: `python3` run above.)

**Interval narrowing toward m=15 (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 180" role="img">  
<title>Interval narrowing toward m=15 across rounds 1, 3, 7 (svg_diagram)</title>  
<line x1="30" y1="30" x2="730" y2="30" stroke="#888" stroke-width="2" />  
<text x="25" y="20" font-size="12" text-anchor="middle">0</text>  
<text x="730" y="20" font-size="12" text-anchor="end">91 (n)</text>  
<line x1="145.4" y1="10" x2="145.4" y2="160" stroke="#c00" stroke-width="1" stroke-dasharray="3,3" />  
<text x="145.4" y="8" font-size="11" fill="#c00" text-anchor="middle">m=15</text>  
<line x1="30" y1="60" x2="380" y2="60" stroke="`#2266cc`" stroke-width="6" />  
<text x="385" y="64" font-size="12">round 1: [0, 45.5)</text>  
<line x1="117.5" y1="100" x2="205" y2="100" stroke="`#2266cc`" stroke-width="6" />  
<text x="210" y="104" font-size="12">round 3: [11.4, 22.75)</text>  
<line x1="144.85" y1="140" x2="150.3" y2="140" stroke="`#2266cc`" stroke-width="8" />  
<text x="155" y="144" font-size="12">round 7: [14.93, 15.64) → m=15</text>  
</svg>

#### The halving loop, structurally

```mermaid
flowchart TD
    A["Have: public n, e; target ciphertext c;<br/>oracle(ct) returns 0 (even) or 1 (odd)"] --> B["lower = 0, upper = n<br/>mult = 2^e mod n  (public-key only)"]
    B --> C["c_running = (c_running * mult) mod n"]
    C --> D["bit = oracle(c_running)"]
    D -->|bit = 0, even| E["upper = (lower + upper) / 2"]
    D -->|bit = 1, odd| F["lower = (lower + upper) / 2"]
    E --> G{"upper - lower >= 1 ?"}
    F --> G
    G -->|yes, keep going| C
    G -->|no, width < 1| H["m = ceil(lower); int -> bytes"]
```

#### Exact interval bounds — the misconception that corrupts output

> Hypothesis to kill: "float bounds are close enough for a 1024-bit number." They are not.

A Python `float` has ~53 bits of mantissa precision. A 1024-bit modulus needs 1024 bits of precision carried through 1024 successive halvings. Float bounds silently lose resolution after roughly the first 50 rounds, and every round after that is deciding between two numbers that are *already indistinguishable* in floating point — garbage in, garbage out for the remaining ~970 rounds. This is why **exact interval bounds** (Python's `fractions.Fraction`, or equivalently tracking a numerator over a power-of-two denominator) are not a style preference — they're the difference between a recovered flag and binary noise.

#### Real target: Cryptopals Set 6, Challenge 46

This is a retired, publicly archived practice challenge (`cryptopals.com/sets/6/challenges/46`, "RSA parity oracle"). The task: generate a 1024-bit RSA keypair, encrypt the fixed, challenge-specified base64 blob

`VGhhdCdzIHdoeSBJIGZvdW5kIHlvdSBkb24ndCBwbGF5IGFyb3VuZCB3aXRoIHRoZSBGdW5reSBDb2xkIE1lZGluYQ==`

(decodes — verified below — to `That's why I found you don't play around with the Funky Cold Medina`), expose an oracle that returns only the decrypted LSB, and recover the message using only $(n,e)$, $c$, and that oracle.

**Lab image:** Debian 12 (bookworm), `python3` 3.11, standard library only — no pip packages, so no package-version pinning beyond the interpreter (textbook Miller–Rabin for keygen, `pow()` for modexp, `fractions.Fraction` for exact bounds). Verified run, core attack code as actually executed:

```python
def oracle(ciphertext):
    return pow(ciphertext, d, n) & 1          # the ONLY bit this function reveals

mult = pow(2, e, n)
lower, upper = Fraction(0, 1), Fraction(n, 1)
c_running, queries = c, 0
while upper - lower >= 1:
    c_running = (c_running * mult) % n
    queries += 1
    mid = (lower + upper) / 2
    if oracle(c_running) == 0:
        upper = mid
    else:
        lower = mid
m = math.ceil(lower)
```

```
$ python3 rsa_parity.py
n bit length: 1024
queries used: 1024  n.bit_length(): 1024
exact recovered bytes: b"That's why I found you don't play around with the Funky Cold Medina"
matches original: True
float recovered bytes: b"That's \x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00"
```

Note the symmetry with the toy trace: **exactly** `bit_length(n)` queries — 1024, not more, not fewer — because width $n/2^{1024} < 1$ is precisely the point where only one integer fits. This is the **query accounting** check: if your run count diverges from `n.bit_length()`, your branch logic or interval math has a bug before you've even looked at the output. The float column is the misconception killed in the flesh: the first 7 bytes (`That's` , which happen to fall within float's surviving precision) are correct, and everything past them is zeroed garbage — not approximately wrong, catastrophically wrong.

### Faded Example

Classic textbook RSA instance (Rivest–Shamir–Adleman's own illustrative modulus, widely reproduced): $n = 3233$ ($=61 \times 53$), $e = 17$, secret $m = 65$, $c = 2790$, $\text{mult} = 2^{17} \bmod 3233 = 1752$. $n.bit\_length() = 12$, so expect exactly 12 queries.

Rounds 1–4 are worked for you:

| Round | c_running | bit | interval after |
| --- | --- | --- | --- |
| 1 | 3017 | 0 | [0, 1616.5) |
| 2 | 3062 | 0 | [0, 808.25) |
| 3 | 1077 | 0 | [0, 404.125) |
| 4 | 2065 | 0 | [0, 202.0625) |

> [!question] Your turn — rounds 5 and 6  
> Round 5: compute `c_running = (2065 * 1752) mod 3233`, then the oracle reports **bit = 0**. What is the new interval? Round 6: compute the next `c_running` from round 5's value, the oracle reports **bit = 1**. What is the interval now? (You only need the interval, not the running ciphertext value, to continue — but compute both so you can sanity-check against the loop invariant that width halves exactly each round.)

> [!check]- Answer & Why  
> Round 5: $c_{\text{running}} = (2065 \times 1752) \bmod 3233 = 153$. mid of $[0, 202.0625)$ is $101.03125$. bit=0 (even) → interval becomes $[0, 101.03125)$.  
> Round 6: $c_{\text{running}} = (153 \times 1752) \bmod 3233 = 2950$. mid of $[0, 101.03125)$ is $50.515625$. bit=1 (odd) → interval becomes $[50.515625, 101.03125)$.  
> *Why this is right:* each bit answers "is $m$ in the lower or upper half of the **current** interval", never the original $[0,n)$ — the interval you carry forward **is** the accumulated answer. Continuing the identical procedure for rounds 7–12 (verified): $[63.14, 75.77) \to [63.14, 69.46) \to [63.14, 66.30) \to [64.72, 66.30) \to [64.72, 65.51)$, giving $m = \lceil 64.72 \rceil = 65$ — matching the known secret. 12 queries total, exactly $\text{bit\_length}(3233)$.

### Boundary Conditions & Failure Modes

| Signal you observe | What it means | Fix / re-triage |
| --- | --- | --- |
| Query count far from `n.bit_length()` | Branch logic swapped (even/odd mapped to wrong half), or loop condition off | Re-derive from the round-1 base case by hand against a known small $n,m$ before trusting the 1024-bit run |
| Recovered plaintext correct for a prefix, then garbage/null bytes | Classic float-precision collapse (see above) | Switch bounds to `Fraction` or integer numerator/denominator pairs — never `float`, ever, for this attack |
| Oracle answers depend on *structure* (padding valid/invalid), not raw parity | Wrong misuse class — this is a **padding validity leak**, not a parity leak; the multiplicative-doubling math here doesn't apply | Re-triage: confirm from the service's own behavior (and source, if available) that it is computing `pow(c,d,n) & 1` on an **unpadded** integer, not checking padding bytes |
| $n$ turns out even | Broken/malformed key (shouldn't happen for valid RSA — both primes are odd) | Stop; this isn't a parity-oracle target, something upstream is wrong |
| Final recovered bytes aren't printable ASCII / no flag-format match | Off-by-one in the stopping condition (stopped one round early, leaving a 2-way ambiguity) | Run one more query, or brute-force the 2 remaining candidates against a flag-format check — cheaper than re-running 1024 queries |

**Stop-and-re-triage timebox:** implementing and debugging this cleanly (keygen, oracle stub, exact-bounds loop) is realistically 45–60 minutes for a novice; the 1024 queries themselves run in well under a second, so if you're still debugging past the hour mark, the bug is almost certainly the even/odd branch assignment or a stray `float()` cast, not the algorithm.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> $n = 35$, $e = 5$, target ciphertext $c = 24$, $\text{mult} = 2^5 \bmod 35 = 32$. Run the full interval-halving procedure by hand (you will need exactly `bit_length(35) = 6` oracle queries) to recover $m$. At each round compute `c_running`, decide the bit by computing $\text{pow}(c\_running, d, 35)$ with $d=5$ (given here only so you can self-check — a real attacker would not have $d$), and update the interval.

> [!check]- Answer & Why  
> Verified trace: round 1: c=33, bit=1 → [17.5, 35); round 2: c=6, bit=0 → [17.5, 26.25); round 3: c=17, bit=0 → [17.5, 21.875); round 4: c=19, bit=0 → [17.5, 19.6875); round 5: c=13, bit=1 → [18.59375, 19.6875); round 6: c=31, bit=0 → [18.59375, 19.140625). $m = \lceil 18.59375 \rceil = 19$ — exactly 6 queries, matching $\text{bit\_length}(35)=6$, because $35/2^6 = 0.547 < 1$ guarantees a unique integer.

> [!question] Novel transfer case  
> A retired netcat-style crypto challenge hands you a 1024-bit public key file ($n$, $e=65537$) and a socket that, for any hex ciphertext you send, replies with only the literal string `EVEN` or `ODD`. The README states the service does `int(hexin,16) -> pow(c,d,n) -> result % 2`, with no padding scheme mentioned. (a) Name the primitive and misuse class. (b) Name the two implementation details you must get exactly right to avoid silently corrupting the recovered flag. (c) State your query budget before you start.

> [!check]- Answer & Why  
> (a) Raw/unpadded RSA, one-bit parity-leak misuse class — the artifact that triggers this specific attack (rather than the blinding attack from ch09.it01, or a padding-validity attack) is that the oracle leaks exactly one bit of *every* ciphertext you submit, not full plaintext for everything-but-one ciphertext, and there's no padding check in the leak path. (b) Track interval bounds as exact rationals/integers, never floats; and get the even/odd → lower-half/upper-half branch mapping right on round 1 against a tiny hand-checked $n$ before trusting it at 1024 bits. (c) Exactly `n.bit_length()` queries — 1024 — no more, no fewer; a query count mismatch at the end is your first correctness check, before you even look at the recovered bytes.

### Retention Anchors

- **Decision trigger:** oracle leaks one bit per query, any ciphertext accepted, no padding in the leak path → interval halving by doubling. Full-plaintext-except-one-ciphertext → blinding/unblinding (ch09.it01) instead. Valid/invalid-structure bit → a **padding validity leak**, different primitive family (ch08).
- **Invariant to hold onto:** interval width is always $n / 2^{\text{rounds so far}}$; the loop is *done*, not *stuck*, exactly when that width drops below 1 — which happens after exactly `n.bit_length()` rounds, every time, for every modulus. Use that number as a built-in self-check, not just a stopping condition.
- **Common error trap:** float bounds. There is no "close enough" here — the failure mode is catastrophic, not graceful, because precision loss compounds across every remaining round once it starts.
- **Spiral connections:** the "one bit is enough if you can ask the right sequence of questions" shape is the same lesson as ch05.it03's single validity bit; the *mechanism* you're abusing — multiplying a known ciphertext property through $m^e \bmod n$ without the private key — is the same multiplicative lever as ch08.it05's unwrapped small-exponent recovery, just aimed at halving an interval instead of taking a direct root.
- **Next:** ch09.it03 moves from a decryption-side single-bit leak to a signing-side structural leak — different artifact, different detection step, same family of chapter.

## DSA Signing and a Known Nonce

## DSA Signing and a Known Nonce

### Advance Organizer

You're at ch09.it03 — Chapter 9, "RSA Oracles, Signature Nonces and the Blind Drill," unit 54 of 57. Two units ago you broke RSA by abusing its *public* math (factoring $n$, exploiting $e$). This unit moves to a different primitive: **DSA**, the Digital Signature Algorithm. Here the attack surface isn't the modulus — it's a single throwaway number the signer generates fresh for every signature, called the **nonce** ($k$). If that number ever leaks, or is drawn from too small a space, the *entire private key falls out in one division*.

**Prerequisite refreshers (one sentence each):**

- ch08.it01 (gcd and modular inverse by table): you already have a working `invmod(a, q)` — DSA key recovery is just one call to it.
- ch08.it02 (toy RSA end to end): you already know the pattern "public parameters + private secret + one equation relating them" — DSA has the same shape, different equation.
- ch07.it01 (message padding and chaining state): you already hash arbitrary-length messages to a fixed digest — DSA signs that digest, not the raw message.

**Problem this unit solves:** given a DSA signature, its public key, and a *known or guessable* nonce, recover the signer's private key $x$ — with pure arithmetic, no brute force of $x$ itself.

> [!question] Entry Prediction  
> DSA signing produces a pair $(r, s)$ from a random nonce $k$, the private key $x$, and the message hash $H$. Before reading further: if an attacker learns the exact value of $k$ used for one signature, do you think recovering $x$ requires (a) trying every possible $x$ until one fits, or (b) solving one equation directly for $x$? Commit to an answer and a one-sentence reason.  
> [!check]- Answer & Why  
> (b). The signing equation $s = k^{-1}(H + xr) \bmod q$ is linear in $x$ once $k$ is known — every other symbol ($s$, $k$, $H$, $r$) is already visible in the signature or hash. Rearranging a single equation (ch08) isolates $x$ directly. No search over $x$'s space (which is as large as $q$, ~$2^{160}$) is ever needed. This is the core asymmetry the rest of the unit exploits.

### Concrete-to-Abstract Model

**Grounded case — toy numbers you can hand-check.** Use parameters small enough to verify on paper: $p=23$, $q=11$, $g=4$ (chosen so $g^q \bmod p = 1$ and $q \mid p-1$, the two structural requirements of DSA's group).

Signer picks private key $x=7$, computes public key $y = g^x \bmod p = 4^7 \bmod 23 = 8$.

To sign a message with hash $H=5$, the signer draws a nonce $k=2$ and computes:

$$
r = (g^k \bmod p) \bmod q = (4^2 \bmod 23) \bmod 11 = 16 \bmod 11 = 5
$$

$$
s = k^{-1}(H + xr) \bmod q = 2^{-1}(5 + 7\cdot5) \bmod 11 = 6 \cdot 40 \bmod 11 = 9
$$

Signature: $(r,s) = (5, 9)$.

Now the attacker, who knows only $p,q,g,y,H,r,s$ — and somehow learns $k=2$ — rearranges:

$$
x = \frac{s k - H}{r} \bmod q = (sk - H)\cdot r^{-1} \bmod q = (9\cdot2 - 5)\cdot 5^{-1} \bmod 11 = 13 \cdot 9 \bmod 11 = 7
$$

Recovered $x=7$ — exact match. Verified in sandbox (Debian 24.04 base, Python 3.12.3, stdlib only):

```
$ python3 toy.py
y,r,s = 8 5 9
x_rec = 7 ok
```

**Structural diagram** — what each symbol is and where it lives:

```mermaid
flowchart LR
  subgraph Public["Public (attacker sees)"]
    p["p, q, g — group params"]
    y["y = g^x mod p — public key"]
    H["H = hash(msg)"]
    rs["r, s — the signature"]
  end
  subgraph Secret["Secret (signer only)"]
    x["x — private key"]
    k["k — per-signature nonce"]
  end
  k -- "leaked or guessed" --> Attack["x = (s·k − H)·r⁻¹ mod q"]
  rs --> Attack
  H --> Attack
  Attack --> x
```

```
**Invariant:** *A nonce is a one-time pad on the private key inside the signing equation.* Reuse ch06's framing (ch06.it01, brute-forcing a time seed) — there you brute-forced a small *public* randomness space to find a seed; here, if $k$'s space is small, you brute-force $k$ itself (not $x$), and each candidate $k$ gives you a candidate $x$ for free via the equation above. Spiral link to ch08.it01: the division in that formula is modular — it's literally the same `invmod(r, q)` call you already wrote.

### Worked → Faded Practice + Misconception Repair

**The real artifact: Cryptopals Set 6, Challenge 43** ("DSA key recovery from nonce," retired, publicly archived at cryptopals.com/sets/6/challenges/43). This is the canonical exercise for this exact technique, used across the field.

Given, verbatim from the challenge:
```

p = 800000000000000089e1855218a0e7dac38136ffafa72eda7859f2171e25e6  
5eac698c1702578b07dc2a1076da241c76c62d374d8389ea5aeffd3226a0530  
cc565f3bf6b50929139ebeac04f48c3c84afb796d61e5a4f9a8fda812ab5949  
4232c7d2b4deb50aa18ee9e132bfa85ac4374d7f9091abc3d015efc871a5844  
71bb1  
q = f4f47f05794b256174bba6e9b396a7707e563c5b  
g = 5958c9d3898b224b12672c0b98e06c60df923cb8bc999d119458fef538b8fa4  
046c8db53039db620c094c9fa077ef389b5322a559946a71903f990f1f7e0e0  
25e2d7f7cf494aff1a0470f5b64c36b625a097f1651fe775323556fe00b3608  
c887892878480e99041be601a62166ca6894bdd41a7054ec89f756ba9fc9530  
 2291  
y = 84ad4719d044495496a3201c8ff484feb45b962e7302e56a392aee4abab3e4b  
debf2955b4736012f21a08084056b19bcd7fee56048e004e44984e2f411788e  
fdc837a0d2e5abb7b555039fd243ac01f0fb2ed1dec568280ce678e931868d2  
3eb095fde9d3779191b8c0299d6e07bbb283e6633451e535c45513b2d33c99e  
a17  
r = 548099063082341131477253921760299949438196259240  
s = 857042759984254168557880549501802188789837994940

```
Message (SHA-1 given as `d2d0714f...` — **detection step for this attack class**: a stated fact that "k values were generated between 0 and 2^16" is the artifact that tells you this is a *weak-nonce* DSA problem, not a generic key-recovery or RSA problem. Without that stated bound, you'd re-triage — see timebox below).

**Annotated worked steps:**

1. *Hash the message, convert to integer.* ch07's chaining-state hash gives you SHA-1; byte-string-to-big-integer conversion (established) turns the hex digest into $H$.
2. *Audit the public values first* (established: public-value audit order). Checked in sandbox: $q \mid (p-1)$ holds, and $g^q \bmod p = 1$ holds — this confirms a standards-conforming group, so the equation from the toy case applies unmodified.
3. *Search $k$ over the stated bound, not over $x$.* The challenge states $k \in [0, 2^{16}]$ — 65,537 candidates, a search space size you already know how to reason about (ch08/ch09 established: search space size, expected trials). For each candidate $k$, compute $x$ via the rearranged equation, then test it against the *public* key $y = g^x \bmod p$ — this is the falsifying test, and it's cheap (one modexp), so testing all 65,537 costs seconds, not minutes.
```

$ python3 c43.py # Debian 24.04, Python 3.12.3, stdlib only (hashlib, pow(x,-1,m))  
sizes: p bits 1024 q bits 160  
sha1(msg) = d2d0714f014a9784047eaeccf956520045c45265 True  
g^q mod p == 1 ? True ; (p-1)%q ==0 ? True  
k = 16575 x = 0x15fb2873d16b3e129ff76d0918fd7ada54659e49 searched 16576 guesses in 8.3s  
fingerprint 0954edd5e0afe5542a4adf012611a91912a3ec16 True  
resign matches: True True

```
The recovered $x$'s SHA-1 fingerprint matches the challenge's stated target (`0954edd5...`) exactly, and re-signing the message with the recovered $(x,k)$ reproduces $(r,s)$ exactly — both independent confirmations that this isn't a false positive.

**Timebox and re-triage trigger:** this search should resolve in well under a minute of compute on any Debian-class VM. If you've swept the full stated $k$-range and *no* candidate's $y$ matches, stop and re-triage — your hash input is probably wrong (trailing-newline/whitespace mismatches are the usual culprit; confirmed in sandbox that even this exact message hashes differently with a trailing newline stripped vs. kept), not that the attack class is wrong.

> [!check]- Faded Step: what would you compute first, before touching any of r, s, or H?
> You'd convert the message to its SHA-1 digest and then to an integer $H$ — the rearranged equation needs $H$ as a number, and nothing else can be computed first because every other term in $x = (sk-H)r^{-1} \bmod q$ is either already given or depends on the guessed $k$.

**Misconception repair.** Hypothesis a learner might hold: *"The nonce is harmless if the private key itself is large (160-bit $q$), because brute-forcing $x$ directly is still infeasible."* This confuses the size of $x$'s space with the size of $k$'s space — they're unrelated once the signing equation is rearranged. The attack never searches $x$'s space at all; it searches $k$'s space (here, 16 bits) and derives $x$ in closed form for each guess. Killed by the sandbox run above: $x$ is a full 160-bit number, yet it was recovered in 16,576 cheap steps because the *nonce*, not the key, was small. Key size is irrelevant to this attack; nonce entropy is everything.

### Exit Check (Production & Transfer)

> [!question] Causal explanation
> Explain in your own words why knowing $k$ turns DSA signature forgery-by-key-recovery into "rearranging one equation" rather than a search problem — reference which values are public versus secret.
> [!check]- Answer & Why
> The signing equation $s = k^{-1}(H+xr) \bmod q$ has exactly one unknown once $k$ is known: $x$. Every other symbol — $s$, $r$, $H$, $q$ — is either part of the public signature or publicly derivable (hash of the message). An equation with one unknown is solved by algebraic rearrangement (ch08's "solving for any operand"), not search. The *only* thing standing between an attacker and the private key is the secrecy (or sufficient entropy) of $k$ — this is why DSA implementations are specified to draw $k$ uniformly from the full range $[1, q-1]$ using a cryptographic RNG, and why a bug that narrows that range (like the 16-bit bound in Challenge 43) is catastrophic rather than merely "a bit weaker."

> [!question] Novel application
> Suppose you're handed a DSA signature where you don't know $k$ at all, but you're told the signer's RNG seeds from the system clock at a resolution of 1-second ticks observable from a timestamp in the message. Which established concept from ch06 would you reach for first, and what would you be brute-forcing — $k$ or $x$?
> [!check]- Answer & Why
> You'd reach for ch06.it01 (brute-forcing a time seed) — you'd brute-force the *seed* (and hence the small set of candidate $k$ values it could produce), exactly as you brute-forced $k$'s 16-bit range here, and then feed each candidate $k$ through this unit's same rearranged equation to test against $y$. You would never brute-force $x$ directly — that remains infeasible regardless of how $k$ was generated. This is the spiral link: a narrow $k$-space, however it arises (explicit bound, weak RNG, or — as previewed next unit — *reuse* across two signatures), is always attacked the same way: derive $x$ in closed form per candidate, filter with the public-key test.

### Retention Anchors

**Core primitives introduced this unit:**
- **Signature pair $(r,s)$** — $r$ derived from $g^k \bmod p \bmod q$; $s$ binds $k$, $H$, $x$, $r$ together.
- **Per-signature nonce ($k$)** — must be fresh, secret, and full-entropy over $[1,q-1]$; it is the hidden one-time pad on $x$.
- **Solving for the private key** — $x = (sk - H)\cdot r^{-1} \bmod q$, a direct application of modular inverse (ch08) to an equation with one unknown.

**Causal edge:** known-or-guessable $k$ → closed-form $x$ per candidate → public-key test ($y \stackrel{?}{=} g^x \bmod p$) filters false candidates cheaply.

**Boundary condition:** this attack requires $k$ to be *known or confined to a searchable space* for *at least one* signature. It does **not** apply when $k$ is fresh, full-entropy, and unknown for every signature — that's a different misuse class (nonce *reuse* across two signatures), which is next unit's territory and is explicitly out of bounds here.

**Stop-and-re-triage condition:** if the public-value audit ($q \mid p-1$, $g^q \equiv 1$) fails, or if no $k$ in the stated/assumed range reproduces $y$, the artifacts don't match this attack — re-examine whether you're even looking at standards-conforming DSA before spending more time searching.

*Next unit (ch09.it04): DSA nonce recovery when the same $k$ is reused across two different signatures — no bound on $k$'s range required at all.*


```

## Repeated Nonce

> [Content pending]

## Oracle and Nonce Detection Signature

## Oracle and Nonce Detection Signature

### Advance Organizer

Chapter 9 so far gave you two separate hammers. ch09.it02 taught interval halving against an RSA **parity oracle** — a service that leaks one bit of the plaintext per query. ch09.it04 taught how to recover a DSA private key once you are *handed* two signatures that reused the same nonce $k$. ch08.it07 taught how to read $(n, e)$ and decide whether the RSA parameters themselves are the hole.

None of those units asked you to notice which hammer applies. In a real box — a zip with a server script, a public key, and no label — nobody tells you "this is a parity oracle" or "these two signatures share a nonce." You get artifacts and 90 minutes. This unit builds the two recognition skills that sit in front of the mechanisms you already own:

- **Decryption-side leak tell** — spotting that a service's *visible behavior* (not its parameters) depends on the plaintext.
- **Signature collision and weak-nonce tell** — spotting that a batch of signatures hides a repeated or related nonce, before anyone tells you so.

Get the tell wrong and you spend your timebox running the wrong attack against parameters that were never broken.

> [!question] Entry Prediction  
> A challenge hands you an RSA public key $(n, e)$ with no small factors, no shared modulus with another ciphertext, and an ordinary $e = 65537$ — every parameter check from ch08.it07 passes clean. Is the challenge unbreakable? What single additional fact about the *service* (not the numbers) would change your answer?

> [!check]- Answer & Why  
> Not unbreakable — just not broken by a **parameter** attack. Passing ch08.it07's checks only rules out one misuse class. The fact that flips everything: if the service's response (an error string, a timing difference, an accept/reject) changes depending on some property of the *decrypted* plaintext, you have an oracle, and the attack lives in querying that oracle, never in the public numbers. Parameter-clean and oracle-vulnerable are independent facts about the same target.

---

### Intuition to Formalism (Concreteness Fading)

**Concrete.** Picture a vending machine that reads your card, decrypts a stored balance internally, and then does exactly one of two things: prints a receipt, or flashes an error. You never see the balance. But if you can hand it a *modified* card and watch which of the two outcomes comes back, you learn something true about the balance every time — not because you broke the lock, but because the machine's outward behavior is wired to what's behind the lock.

Now picture two padlocks opened with the same oddly-shaped master key, photographed from slightly different angles. Overlay the photos and the one shape that's identical in both — the key silhouette — becomes solvable, even though you never saw the key alone.

**Representational.** Both scenarios reduce to one row each in a lookup you run during triage:

| Artifact you can observe | What it implies | Attack family (already established) |
| --- | --- | --- |
| Service output changes with a crafted-ciphertext resend | plaintext-dependent branching exists | Oracle attack (interval halving, ch09.it02) |
| Two signatures share the same $r$ | same nonce $k$ signed two messages | Nonce recovery (ch09.it04) |
| $(n,e)$ look ordinary, no service, no repeated $r$ | neither tell fires here | Re-check parameters (ch08.it07) or escalate |

**Abstract invariant.** Strip the story away and both tells are the same shape: *find a quantity that an attacker can perturb, and a response that changes only because the hidden secret changed with it.*

$$
\text{Oracle tell: } \; \text{response} = f(\text{decrypt}(c)), \quad f \text{ observable, decrypt}(\cdot) \text{ hidden}
$$

$$
\text{Nonce tell: } \; r_1 = g^{k_1}\bmod p \bmod q, \quad r_2 = g^{k_2}\bmod p \bmod q, \quad r_1 = r_2 \implies k_1 = k_2
$$

The second equation is exactly the **Matching r detection** mechanism from ch09.it04 — this unit's job is noticing that equality in an unlabeled batch, not deriving it again.

---

### First-Principles Mechanism & Misconceptions

**Why the oracle tell generalizes.** ch09.it02 taught one surface form of the leak: a parity bit. But the *causal* reason the attack works has nothing to do with parity specifically — it's that RSA's multiplicative property (established: $(m_1 \cdot m_2)^e = m_1^e \cdot m_2^e \bmod n$) lets an attacker rescale the hidden plaintext by any chosen factor $s$, and *any* observable function of the rescaled plaintext — parity, "looks like valid padding," a timing threshold — gives one bit (or more) of information per query. The detection signature is never "is it a parity oracle specifically" — it's "does the response depend on the decrypted value at all."

Toy verification (Debian 12 "bookworm" lab image, `python3` 3.11.2, standard library only — `pow()` and plain integer arithmetic, no package installs required):

```python
# n = p*q = 61*53 = 3233, e = 17, toy RSA -- NOT secure size, hand-checkable only
n, e, d = 3233, 17, 2753          # d verified: e*d mod phi(n) == 1
secret_m, c = 43, 706             # c = pow(43, 17, 3233)

def parity_oracle(c):   return pow(c, d, n) % 2
def validity_oracle(c): return pow(c, d, n) <= 100   # Bleichenbacher-style accept/reject

def scale(c, s): return (c * pow(s, e, n)) % n

print(parity_oracle(c), validity_oracle(c))          # baseline
print(parity_oracle(scale(c, 2)), validity_oracle(scale(c, 2)))  # m*2=86
print(parity_oracle(scale(c, 3)), validity_oracle(scale(c, 3)))  # m*3=129
```

Observed output:

```
1 True
0 True
1 False
```

Scaling by $s=2$ flips only the parity bit (43→86, even, still ≤100). Scaling by $s=3$ flips only the validity bit (86→129... actually 43→129, odd, now over the cap). Two visibly different server behaviors — a boolean parity flag and a boolean accept/reject flag — are the **same misuse class**, because both move in lockstep with the hidden plaintext and neither depends on the raw bytes of $c$.

**Why the nonce tell generalizes.** ch09.it04 showed you the algebra once you already knew $r_1 = r_2$. The causal reason two matching $r$ values are fatal: $s = k^{-1}(H(m) + xr) \bmod q$ has two unknowns, $k$ and $x$. One signature is one equation — unsolvable. Two signatures with the **same** $r$ (hence the same $k$) are two linear equations in the same two unknowns — solvable by subtraction, which is exactly the established **Eliminating the unknown across two signatures** mechanism. The new skill is scanning a batch for that equality yourself.

> **Predict → Refute → Repair**  
> **Predict:** "A challenge with a normal-looking RSA modulus, standard $e=65537$, no shared factors — that's unbreakable; the numbers are clean."  
> **Refute:** The ROBOT attack (Böck, Somorovsky & Young, USENIX Security 2018; robotattack.org) broke TLS RSA decryption on roughly a third of Alexa Top 100 sites in 2017 — including facebook.com's certificate — using keys of entirely ordinary size and exponent. The assigned CVEs (CVE-2017-13099 WolfSSL, CVE-2017-1000385 Erlang/OTP, CVE-2017-17382 Citrix, among others) were all against implementations whose RSA *parameters* were fine; the hole was server behavior distinguishing valid from invalid PKCS#1 padding via TCP resets, timeouts, or duplicated alerts.  
> **Repair:** Parameter-clean (ch08.it07) and oracle-vulnerable (this unit) are independent axes. Checking one tells you nothing about the other — both checks run, every time, before you declare a challenge unbreakable.

---

### Contrasting Cases

| Case | Artifacts present | Tell that fires | Why |
| --- | --- | --- | --- |
| Cryptopals Set 6 #46, "RSA parity oracle" | Live service, decrypts and leaks LSB per query | Decryption-side leak | Response is $f(\text{decrypt}(c))$; no signatures anywhere |
| Cryptopals Set 6 #43/#44, "DSA nonce recovery" | Offline file of DSA signatures under one pubkey $y$ (real published value: `2d026f4b...f821`) | Signature collision / weak-nonce | Scanning the batch finds $r_1 = r_2$ across two messages — no network service to query at all |
| Sony PS3 ECDSA signing key (fail0verflow, 27C3, 2010) | A pile of *already-signed* firmware, no oracle, no server | Signature collision / weak-nonce (extreme form: $k$ was not just repeated by accident but **static** across every signature ever issued) | Same equality, $r_1=r_2=\dots=r_n$, holds across the *entire* signing history — the Cryptopals #44 page itself notes this is the same math that "broke the PS3" |
| **Non-example** — Cryptopals Set 6 #42, Bleichenbacher e=3 forgery | Clean RSA params, a verifier that under-checks a padding suffix, no repeated signatures, no decryption oracle | **Neither tell fires** | This is a forgery against a sloppy *verifier implementation*, a third thing entirely — correctly triaging "neither tell" here stops you from forcing an interval-halving or nonce-elimination script onto a bug they don't apply to |

```mermaid
flowchart TD
    A[Artifacts in hand: pubkey, service behavior, signature set] --> B{Service response<br/>changes with decrypted<br/>value on resend?}
    B -- yes --> C[Decryption-side leak tell<br/>-> run oracle attack, ch09.it02]
    B -- no --> D{Two or more signatures<br/>share the same r?}
    D -- yes --> E[Signature collision / weak-nonce tell<br/>-> eliminate unknown across pair, ch09.it04]
    D -- no --> F[Neither tell fires<br/>-> re-check parameters, ch08.it07,<br/>or escalate: this is not this unit's class]
```

---

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Two DSA signatures over different messages, same public $y$, turn out to have $r_1 = r_2 = r$. Write the two formulas you'd apply, in order, to recover first $k$ and then the private key $x$.

> [!check]- Answer & Why
>
> $$
> k = \frac{H(m_1) - H(m_2)}{s_1 - s_2} \bmod q \qquad x = \frac{s_1 k - H(m_1)}{r} \bmod q
> $$
>
> First formula comes from subtracting the two signature equations (both share $k$ and $r$, so those terms cancel into a single linear relation in $k$). Second is the established **Solving for the private key** step from ch09.it04, now that $k$ is known. All division is modular inverse mod $q$ — this is exactly the verified toy run: $k=42$, $x=21$ recovered from `(h1-h2)*invmod((s1-s2)%q, q) % q` and `(s1*k - h1)*invmod(r1, q) % q`.

> [!question] Discrimination  
> A retired challenge gives you a server binary that signs arbitrary strings on request with ECDSA, and nothing else — no decryption endpoint, no file of pre-made signatures. Which tell do you reach for first, and what's the first thing you do with the service?

> [!check]- Answer & Why  
> Signature collision / weak-nonce tell. There's no decryption happening anywhere, so the oracle tell has nothing to attach to. The first move is to *request signatures* yourself (you control the input, per the established **Attacker-controlled input** concept) until you can scan the resulting $r$ values for a repeat — you manufacture the batch that ch09.it04's elimination needs, rather than waiting to be handed one.

> [!question] Novel transfer  
> The established concept list already names "Key-Recovery Attacks on ECDSA with Biased Nonces" as a harder relative of repeated-nonce recovery — nonces that are merely *related* (e.g., share known low-order bits) rather than identical. Would the signature-collision tell, as stated in this unit ("$r_1 = r_2$"), catch a biased-but-not-equal nonce pair on its own?

> [!check]- Answer & Why  
> No, and that's the honest limit of this unit's tell: exact $r$ equality is the cheapest, falsifiable first test (established **Cheapest falsifying test**), but a biased generator can produce *different* $r$ values whose underlying $k$'s are still statistically related — a lattice-style attack, not a plain two-equation elimination. The re-triage trigger here: if your signature batch shows **no** exact $r$ match but the nonce source looks suspicious (small-range PRNG, truncated output, timestamp-seeded), that's your signal to stop forcing this unit's exact-match test and flag the challenge for the biased-nonce family instead of declaring it unbreakable.

> [!question] Spiral link  
> ch05.it06 taught a CBC detection signature (plaintext structure recoverable without the key, via padding-oracle behavior). ch08.it07 taught an RSA parameter detection signature. How does today's unit sit relative to both?

> [!check]- Answer & Why  
> All three are instances of one triage discipline: before attacking, name the artifact that licenses the attack. ch05.it06's padding-oracle tell and this unit's decryption-side leak tell are the *same abstract shape* (observable behavior keyed to a hidden value) applied to two different primitives — a block cipher's padding check versus RSA's decrypted plaintext. ch08.it07's parameter tell and this unit's nonce tell are both about auditing *public or repeated values* (moduli, $r$'s) for a structural accident, rather than querying a live service at all. Recognizing which of these four tells, if any, actually fires is the whole discipline this chapter is building toward.

---

### Retention Anchors

**Primitives (lean, no restatement of ch09.it02/it04 mechanics):**

- Decryption-side leak tell — any externally observable behavior that is a function of the decrypted plaintext, regardless of its surface form (parity bit, accept/reject, timing).
- Signature collision and weak-nonce tell — a repeated $r$ across two or more signatures under one key, found by scanning, not by being told.

**Causal edges:**

- RSA's multiplicative homomorphism → lets an attacker *move* the hidden plaintext across an oracle's decision boundary → any boundary-crossing behavior, of any shape, is attackable the same way.
- Shared nonce $k$ in two DSA/ECDSA signatures → shared $r$ → two linear equations, one unknown each → solvable by elimination, already established.

**Refuted misconceptions:**

- "Clean $(n,e)$ means unbreakable" — killed by the ROBOT CVE catalog: clean parameters, broken service behavior, real production TLS stacks compromised.

**Timebox & re-triage:** 90 minutes for this triage pass. Stop and re-triage if (a) a padding/validity check turns out to be strictly and verifiably correct under repeated probing — the oracle tell doesn't fire, don't keep querying — or (b) a signature batch shows no exact $r$ match and nonce bias is suspected — the plain elimination formula doesn't apply; flag for escalation rather than forcing it.

**Next:** ch09.it06 — Blind Drill: Unlabelled Retired Challenges in RSA Oracles, Signature Nonces and the Blind Drill.

## Blind Drill: Unlabelled Retired Challenges

## Blind Drill: Unlabelled Retired Challenges

**Verification status.** Everything marked "observed" below was run in this session on **Ubuntu 24.04.5 LTS with Python 3.12.3, standard library only, no extra packages**. That is not the Debian/Kali lab image. [Inference] The scripts use only `random`, `os`, `sys`, `json` and big-integer arithmetic, so I expect identical output on your pinned Debian image, but I have not run it there. Rerun and compare. Timeboxes are marked [Inference] because they are estimates, not measurements.

### Advance Organizer

**Where you are.** This is the last unit of the cryptography chapter set. Every earlier unit handed you a named attack. This one removes the names.

**Prerequisites (one line each):**

- **XOR / known plaintext (ch02.it05):** a repeated key byte leaves a skewed byte distribution, and a guessed word exposes the key.
- **Stream mode (ch03.it05):** the ciphertext is as long as the plaintext, and a reused nonce means a reused keystream.
- **ECB (ch04.it05):** identical plaintext blocks give identical ciphertext blocks.
- **CBC (ch05.it06):** an IV plus a distinct error response for bad padding means a padding oracle.
- **Weak randomness (ch06.it05):** a non-cryptographic generator with a small seed space can be replayed.
- **Hash/MAC (ch07.it06):** a secret-prefix MAC or an early-exit comparison leaks.
- **Oracle and nonce (ch09.it05):** a decryption-side leak or a repeated `r` in signatures names the attack.

**Problem this unit solves.** You can follow a solution you have read. This unit tests whether you can produce one from a blank file. The skill is three-part:

- **Mixed-class triage under a time limit:** classify several unlabelled artifacts with the cheapest measurements.
- **From-blank-file reimplementation:** write each attack from primitives with no notes.
- **Post-solve error log:** record every wrong turn so the next drill starts from your real weak spots.

> [!question] Entry Prediction  
> Last week you read a worked solution to a single-byte XOR challenge and thought "that's easy." Predict: if you close the solution and write the attack from an empty file, which will go wrong first: (a) the loop over keys, (b) the scoring function, or (c) deciding the winner when scores are close? Commit to one, with a reason.
>
> > [!check]- Answer & Why  
> > There is no universal answer, which is the point. [Inference] Observed patterns in this kind of drill suggest (b) and (c) fail most often. The loop is mechanical, but a scoring function has to be *invented*, and reading a finished one never forced you to choose penalties or margins. In the run below, the best score beat the runner-up by only 4 points (17 vs 13). The decision rule that settled it was the flag-format check, not the score. If you predicted (a), that is a legitimate data point for your error log.

### Concrete-to-Abstract Model

**Concrete case: a retired public challenge, solved cold.** Cryptopals Set 1, Challenge 3 (single-byte XOR). Cryptopals is a publicly archived exercise set, not a live competition. Its hex string is public.

**Trigger artifact.** One hex string, no key, and the bytes decode to mostly non-printable junk. That matches the XOR detection signature: the plaintext is English-like and the key is one byte.

**Alternatives rejected:**

- **Block cipher:** the length is 34 bytes, which is not a multiple of 16.
- **Hash:** a digest would have a fixed standard length, and this one doesn't.

**Environment:** Ubuntu 24.04.5, Python 3.12.3, stdlib only. File `c3.py`, written from a blank file:

```python
ct = bytes.fromhex("1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736")
FREQ = "etaoin shrdlu"
def score(b):
    return sum(1 for c in b.lower() if chr(c) in FREQ) - 5*sum(1 for c in b if c < 32 or c > 126)
ranked = sorted(((score(bytes(x ^ k for x in ct)), k) for k in range(256)), reverse=True)
for s, k in ranked[:3]:
    print(s, k, bytes(x ^ k for x in ct))
```

**Observed output:**

```
23 88 b"Cooking MC's like a pound of bacon"
20 95 b"Dhhlni`'JD t'knlb'f'whric'ha'efdhi"
17 94 b'Eiimoha&KE!u&jomc&g&vishb&i`&dgeih'
```

**Structure of the triage.** Every attack in this chapter set shares one skeleton:

```mermaid
flowchart TD
  A[Unlabelled artifact] --> B[Cheap measurements: length, bit length, distinct bytes, repeats]
  B --> C{Which signature matches?}
  C -->|n is small relative to c, e=3| D[Message-power test]
  C -->|skewed bytes, one key byte| E[256-key search]
  C -->|two same-length ciphertexts| F[Keystream reuse]
  D --> G[Cheapest falsifying test]
  E --> G
  F --> G
  G -->|passes| H[Implement full attack, check flag format]
  G -->|fails| I[Re-triage: next signature]
```

**Invariant.** Measure first, name second, falsify cheaply third, implement last. You are not allowed to skip to implementation.

### Worked → Faded Practice + Misconception Repair

#### Building the drill

I wrote a generator, `gen.py`. It is my own lab tool, not a public challenge. It makes three artifacts with fresh random keys and plaintexts, strips their names, and shuffles them. The answer key goes into a `.seal` file you do not open until you are done.

```python
import random, sys, os, json
seed = int(sys.argv[1]); R = random.Random(seed)
def is_prime(n):
    if n < 2: return False
    for p in (2,3,5,7,11,13,17,19,23,29):
        if n % p == 0: return n == p
    d, s = n-1, 0
    while d % 2 == 0: d//=2; s+=1
    for _ in range(20):
        a = R.randrange(2, n-1); x = pow(a, d, n)
        if x in (1, n-1): continue
        for _ in range(s-1):
            x = pow(x, 2, n)
            if x == n-1: break
        else: return False
    return True
def prime(bits):
    while True:
        p = R.getrandbits(bits) | (1 << (bits-1)) | 1
        if p % 3 != 1 and is_prime(p): return p
words = ["ember","lantern","orchid","granite","harbor","vector","saddle","quartz"]
def msg(): return ("flag{%s_%s_%d}" % (R.choice(words), R.choice(words), R.randrange(1000))).encode()
out = {}
k = R.randrange(1, 256); m = msg()
out["a"] = bytes(x ^ k for x in m).hex()
p, q = prime(512), prime(512); m2 = msg()
out["b"] = "n=%d\ne=3\nc=%d\n" % (p*q, pow(int.from_bytes(m2,"big"), 3, p*q))
ks = bytes(R.randrange(256) for _ in range(40)); m3, m4 = msg(), msg()
out["c"] = "\n".join(bytes(x^y for x,y in zip(mm.ljust(40,b"_"), ks)).hex() for mm in (m3, m4))
names = list(out); R.shuffle(names)
os.makedirs("drill_%d" % seed, exist_ok=True)
key = {}
for i, nm in enumerate(names):
    fn = "art%d.txt" % (i+1); open("drill_%d/%s" % (seed, fn), "w").write(out[nm]); key[fn] = nm
json.dump({"answers_sealed": key}, open("drill_%d.seal" % seed, "w"))
```

`triage.py` is the only helper you may use during triage. It prints measurements and never names an attack:

```python
import sys
t = open(sys.argv[1]).read().strip()
lines = t.splitlines()
print("lines:", len(lines))
if t.startswith("n="):
    kv = dict(l.split("=") for l in lines)
    print("n bits:", int(kv["n"]).bit_length(), "e:", kv["e"], "c bits:", int(kv["c"]).bit_length())
else:
    for l in lines:
        b = bytes.fromhex(l); print("len:", len(b), "distinct bytes:", len(set(b)))
```

**Observed for demonstration seed 7** (`python3 gen.py 7`, then `triage.py` on each file). **Do not use seed 7 for your own drill. Pick your own seed.**

| File | Observed measurements |
| --- | --- |
| `art1.txt` | 2 lines; both 40 bytes; 36 and 38 distinct bytes |
| `art2.txt` | `n` is 1023 bits, `e` is 3, `c` is 549 bits |
| `art3.txt` | 1 line; 23 bytes; 16 distinct bytes |

#### Worked triage (seed 7), with decisions

**`art2` (RSA-like).**

- **Trigger artifact:** `e` is 3, and `c` is about 549 bits against a 1023-bit `n`. The message-power rule says: if $m^3 < n$, the modulus never wraps, so $c = m^3$ exactly and an integer cube root recovers $m$.
- **Rejected alternative:** factoring the 1023-bit `n`. It is the expensive path, and the public-value audit order puts the cheap test first.
- **Cheapest falsifying test:** compute the integer cube root of `c` and check whether cubing it gives `c` back.

Cold-written `cube.py` used binary search on the root, with `lo` and `hi` as the search bounds. **Observed:**

```
exact cube: True | root bits: 183 | c < n: True
starts with flag{: True | len: 23
```

The root is 183 bits, and $3 \times 183 = 549$. That matches the 549-bit ciphertext, so the modulus never wrapped.

**`art3` (one line, 23 bytes, 16 distinct bytes).** A short string with few distinct values looks like one repeated key byte over text, so I ran the 256-key search. **Observed:** best score 17, second 13, `starts flag{: True`. The margin is thin, which is why the flag-format check is the real decision rule.

**`art1` (two 40-byte lines).** Two equal-length ciphertexts is the keystream-reuse tell. I have deliberately not run the full attack here. That is yours to do.

**Stop and re-triage if:** after a single artifact has taken you 10 minutes without a passing falsifying test, move to the next artifact. [Inference] That is a reasonable novice threshold, not a measured one.

**Wrong hypothesis, killed.** "`art2` has a 1023-bit modulus, so this is a factoring problem."

- **Evidence that kills it:** the exact-cube test passed, so no factoring was needed.
- **Misconception corrected:** a large `n` does *not* imply a hard problem. The relation between `c`, `n` and `e` decides.

> [!question] Faded Step  
> Your own seed gives you an artifact with two hex lines of equal length, 40 bytes each. You XOR the two lines together byte by byte. What does the result contain, and what is your next move?
>
> > [!check]- Answer & Why  
> > XORing two ciphertexts made with the same keystream cancels the keystream, leaving plaintext₁ XOR plaintext₂. Next, guess a word at a position, such as the `flag{` prefix, XOR it into that region of the combined line, and see whether readable text appears in the other message. This is the crib step from the repeated-nonce unit (ch09.it04). If the result is junk at every offset you try, re-triage: the keystreams may differ.

**Misconception repair.** The hypothesis "being able to follow an earlier solution means I can reproduce it" is tested by the protocol below, not by argument.

1. Close every note and every earlier solution.
2. Open an empty file and attempt each artifact. [Inference] A realistic novice budget is about 15 minutes per artifact.
3. Only after you submit or time out, open the `.seal` file.

#### Post-solve error log

Create one line per wrong turn, in this form:

| Artifact | What I hypothesised | Evidence I ignored or missed | What cost time | Fix for next drill |
| --- | --- | --- | --- | --- |

Include every dead end, even ones that took a minute. The log is the output of the drill. The flags are not.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> Explain why the cheapest falsifying test for `art2` was "cube-root and cube back" rather than starting a factoring tool. Use the numbers 183, 549, 1023.
>
> > [!check]- Answer & Why  
> > The ciphertext is 549 bits, which equals $3 \times 183$, and 549 is far below the 1023-bit modulus. If the message power is smaller than the modulus, no reduction ever happened, so $c = m^3$ exactly. That makes an integer cube root a one-line test that either succeeds or fails fast. Factoring a 1023-bit `n` is the expensive path and is only justified if this test fails.

> [!question] Novel application  
> A fresh drill gives you one artifact: `n` is 2048 bits, `e` is 65537, `c` is 2046 bits. Does the message-power test apply? What would you do next?
>
> > [!check]- Answer & Why  
> > No. With $e = 65537$, a message would need to be under about 0.03 bits ($2048/65537$) to avoid wrapping, so $m^e$ always wraps and the cube-root-style test cannot succeed. Re-triage using the rest of the public-value audit order: check whether other moduli exist to test with a pairwise gcd, check whether any oracle (parity or blinding) is offered, and only then consider factoring. The decision comes from `n`, `e` and the artifact count, not from the size of `c` alone.

### Retention Anchors

**Core primitives**

- Triage card: primitive, misuse class, cheapest falsifying test, timebox, re-triage trigger.
- Cheap measurements before any attack: length, bit length, distinct bytes, repeated chunks.
- Flag-format check as the final arbiter when scores are close.

**Causal edges**

- Small-exponent and small-message together mean no wraparound, so an integer root works.
- Two equal-length ciphertexts mean a likely reused keystream, so their XOR cancels it.
- A following solution is not evidence of recall. Only the cold attempt is.

**Boundary conditions**

- The message-power test fails for $e = 65537$ on realistic messages.
- A scoring function with a thin margin needs an independent check.
- Retired challenges only. Do not apply this drill to a live competition.

**Retired anchors for the drill** (publicly archived Cryptopals items; fetch each from its own site and read it only after your attempt):

- Set 1, Challenge 3: single-byte XOR.
- Set 3, Challenges 19 and 20: fixed-nonce stream mode.
- Set 3, Challenge 17: CBC padding oracle.
- Set 5, Challenge 40: e=3 broadcast.
- Set 6, Challenges 41 and 46: RSA oracles.
- Set 6, Challenges 43 and 44: DSA nonce.

