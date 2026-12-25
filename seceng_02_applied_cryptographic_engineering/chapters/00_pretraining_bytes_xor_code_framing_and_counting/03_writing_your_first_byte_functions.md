## Writing Your First Byte Functions

### Advance Organizer

**Goal:** write, from a blank page, a function that XORs two equal-length byte strings, then follow its values line by line.

**What you already have:**

- **Bytes, hex, encodings** (ch00.it01): a byte is a number from 0 to 255, often written as two hex digits, and UTF-8 turns text into bytes.
- **Remainders and XOR** (ch00.it02): XOR adds bits without carrying, and XOR-ing the same value twice undoes it.

**When this procedure applies:** you have two rows of bytes of the same length, and you need a new row made by combining position 0 with position 0, position 1 with position 1, and so on.

This course unit uses **Python 3**.

> [!question] Entry Prediction  
> This function is meant to mask a person's name by XOR-ing its bytes with a row of "mask" bytes. You aren't expected to read code fluently yet. Use the notes after each `#`, which Python ignores.
>
> 
>
```python
def mask_name(name, mask):
    data = name.encode("utf-8")           # turn text into bytes
    result = bytearray()                  # empty row of bytes that can grow
    for i in range(len(name)):            # visit positions 0, 1, 2, ...
        result.append(data[i] ^ mask[i])  # XOR one pair, keep the answer
    return bytes(result)                  # hand the row back

mask = bytes.fromhex("11 22 33 44 55")
mask_name("Lina", mask)   # gives back 4 bytes
mask_name("Peña", mask)   # what happens here?
```
>
> How many bytes come back for `"Peña"`? Is anything lost?

> [!check]- Answer & Why  
> **4 bytes come back, and the final `a` is lost. No error message appears.**
>
> `"Peña"` has 4 characters but 5 bytes, because `ñ` takes two bytes in UTF-8: `50 65 C3 B1 61`. The loop counts **characters** (`len(name)`) but reads **bytes** (`data[i]`), so it stops one byte early.
>
> Names made only of plain English letters work, so quick tests would miss this. The fix is `range(len(data))`.

### Conceptual Why + Worked Example

#### Text and bytes are different things

Text is a row of **characters**. A **byte string** (Python calls it `bytes`) is a row of **numbers from 0 to 255**. XOR works on the bits of numbers, so convert text to bytes first.

| Question | `"Peña"` (text) | `"Peña".encode("utf-8")` (bytes) |
| --- | --- | --- |
| How long is it? (`len`) | 4 | 5 |
| Item at position 0 | `"P"` | `80` (hex `50`) |
| Item at position 2 | `"ñ"` | `195` (hex `C3`) |

Positions start at **0**, and `x[0]` means "the item of `x` at position 0". If you try to XOR a text character with a number, Python stops and prints an error message. The entry snippet was sneakier: it used the right bytes with the wrong count.

#### Concrete: do it by hand

XOR the message `48 69 21` (the text `Hi!`) with the mask `2A 07 FF`.

| Position | Message byte | Mask byte | XOR result |
| --- | --- | --- | --- |
| 0 | `48` = `0100 1000` | `2A` = `0010 1010` | `0110 0010` = `62` |
| 1 | `69` = `0110 1001` | `07` = `0000 0111` | `0110 1110` = `6E` |
| 2 | `21` = `0010 0001` | `FF` = `1111 1111` | `1101 1110` = `DE` |

You did one small action three times. Only the position changed.

#### Picture it

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 260" role="img" style="max-width:100%;height:auto">  
<title>Position-by-position XOR of two byte strings (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="260" fill="`#ffffff`" />  
<g font-family="monospace" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="260" y="22" font-weight="bold">One loop pass handles one column (svg_diagram)</text>  
<text x="70" y="55">position i</text><text x="200" y="55">0</text><text x="310" y="55">1</text><text x="420" y="55">2</text>  
<text x="70" y="89">a[i]</text><text x="70" y="133">b[i]</text><text x="70" y="212">result[i]</text>  
<g fill="`#e8f0fe`" stroke="`#3b6fd4`">  
<rect x="160" y="68" width="80" height="32" /><rect x="270" y="68" width="80" height="32" /><rect x="380" y="68" width="80" height="32" />  
</g>  
<g fill="`#fff4e0`" stroke="`#c98200`">  
<rect x="160" y="112" width="80" height="32" /><rect x="270" y="112" width="80" height="32" /><rect x="380" y="112" width="80" height="32" />  
</g>  
<g fill="`#e6f6ea`" stroke="`#2e8b4a`">  
<rect x="160" y="191" width="80" height="32" /><rect x="270" y="191" width="80" height="32" /><rect x="380" y="191" width="80" height="32" />  
</g>  
<text x="200" y="89">48</text><text x="310" y="89">69</text><text x="420" y="89">21</text>  
<text x="200" y="133">2A</text><text x="310" y="133">07</text><text x="420" y="133">FF</text>  
<text x="200" y="212">62</text><text x="310" y="212">6E</text><text x="420" y="212">DE</text>  
<g stroke="`#111111`" stroke-width="1.5" fill="none">  
<path d="M200 146 V186 M195 179 L200 187 L205 179" />  
<path d="M310 146 V186 M305 179 L310 187 L315 179" />  
<path d="M420 146 V186 M415 179 L420 187 L425 179" />  
</g>  
<text x="222" y="172">^</text><text x="332" y="172">^</text><text x="442" y="172">^</text>  
<rect x="258" y="40" width="104" height="194" fill="none" stroke="`#b00020`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="310" y="252" fill="`#b00020`">second pass: i = 1</text>  
</g>  
</svg>

#### Three ideas you need

- A **variable** is a name attached to a value. `mask = bytes.fromhex("2A 07 FF")` attaches the name `mask` to three bytes.
- A **function** is a named set of steps. It takes **inputs** and hands back a **return value**. `def` creates it, and writing its name with parentheses runs it (a "call").
- A **loop** repeats steps. `for i in range(3):` runs the steps beneath it with `i` set to 0, then 1, then 2.

Lines pushed to the right (**indented**) belong to the line above that ends in `:`. The indentation changes what the program does.

#### The complete worked example

The line numbers in the notes are for tracing.

```python
def xor_bytes(a, b):                  # 1: two inputs, named a and b
    result = bytearray()              # 2: somewhere to collect answers
    for i in range(len(a)):           # 3: every position in a
        result.append(a[i] ^ b[i])    # 4: XOR one pair, add it to the end
    return bytes(result)              # 5: hand back the finished row

message = bytes.fromhex("48 69 21")   # 6
mask = bytes.fromhex("2A 07 FF")      # 7
masked = xor_bytes(message, mask)     # 8: call the function
print(masked.hex())                   # 9: show the bytes as hex
```

| Line | Why it is there |
| --- | --- |
| 1 | `a` and `b` are placeholder names, so the function works for any pair you give it. |
| 2 | `bytes` cannot be changed once made. `bytearray` can grow. It must be created **before** the loop so it survives every pass. |
| 3 | `len(a)` counts the bytes, and `range` turns that count into positions. |
| 4 | `^` is Python's XOR. The same `i` on both sides keeps the positions lined up. |
| 5 | `return` sends the value to whoever called. It is **not** indented under the loop, so it runs after all passes. |

#### Trace it line by line

Python reads line 1 and remembers the function without running its steps. It runs lines 6 and 7, then line 8 jumps into the function with `a` = `message` and `b` = `mask`.

Python gives you each byte as an ordinary number, so the trace shows decimal values.

| Line run | `i` | `a[i]` | `b[i]` | XOR | `result` (hex) |
| --- | --- | --- | --- | --- | --- |
| 2 | none yet |  |  |  | empty |
| 3, then 4 | 0 | 72 | 42 | 98 | `62` |
| 3, then 4 | 1 | 105 | 7 | 110 | `62 6e` |
| 3, then 4 | 2 | 33 | 255 | 222 | `62 6e de` |
| 5 |  |  |  |  | returned |

Line 8 then attaches the name `masked` to the returned bytes, and line 9 prints `626ede`.

**Link to XOR self-cancellation:** `xor_bytes(masked, mask)` gives back `48 69 21`. The same function masks and unmasks.

#### Following is not writing

If the code above made sense, you have shown that you can **read** it. Writing it asks you to produce each line with nothing to look at, which is a separate skill. Practise by answering five questions in order:

1. What goes in? (`def` line)
2. Where do I collect answers? (empty `bytearray`)
3. Which positions do I visit? (`for` line)
4. What happens at **one** position? (XOR and `append`)
5. What do I hand back, and when? (`return`, after the loop)

### Faded Example

> [!question] Fill the four blanks  
> Write a function that XORs **every** byte of `data` with the same single number `k`.
>
> 
>
```python
def xor_with_one(data, k):
    result = ________              # A
    for i in ________:             # B
        result.append(________)    # C
    ________ bytes(result)         # D

out = xor_with_one(bytes.fromhex("10 20 30"), 5)
print(out.hex())
```
>
> Then predict `result` after each pass and the printed output.

> [!check]- Answer & Why
>
> - **A:** `bytearray()`, because you need an empty row that can grow.
> - **B:** `range(len(data))`, because there is one pass per byte of `data`.
> - **C:** `data[i] ^ k`. `data` has positions, so it needs `[i]`. `k` is one number with no positions, so `k[i]` would be wrong.
> - **D:** `return`, so the caller receives the value.
>
> `result` grows as `15`, then `15 25`, then `15 25 35`. The program prints `152535`.

### Boundary Conditions & Failure Modes

`xor_bytes` **assumes** that `a` and `b` have the same length. Nothing in it enforces that.

| Situation | What happens |
| --- | --- |
| `b` is shorter than `a` | Python stops partway with an "index out of range" message. |
| `b` is longer than `a` | It finishes **quietly** and ignores the extra bytes of `b`. |
| Both are empty | The loop runs zero times and an empty byte string comes back. |
| Text is passed instead of bytes | Python stops at the XOR with an error message. |
| You count one thing and index another | Bytes can be silently dropped, as with `"Peña"`. |

The second row is risky because the output looks reasonable. The next unit gives you a way to make a function refuse bad input.

#### Small slips that change the result

| Slip | Effect |
| --- | --- |
| `return` indented inside the loop | Returns after the first pass, so you get 1 byte. |
| `result = bytearray()` inside the loop | Starts over on every pass, so only the last byte survives. |
| `print` used in place of `return` | The caller receives `None`, Python's word for "nothing". |

This function is a building block. On its own it is not a data-protection scheme.

### Exit Check (Unassisted Problem & Transfer)

Scroll no higher while you work. Use paper or an empty file.

> [!question] 1. Blank page  
> Write `xor_bytes(a, b)` from memory. Then trace it for `a` = `0C F0` and `b` = `0A 0F`, listing `i` and `result` after each pass.

> [!check]- Answer & Why
>
> 
>
```python
def xor_bytes(a, b):
    result = bytearray()
    for i in range(len(a)):
        result.append(a[i] ^ b[i])
    return bytes(result)
```
>
| `i` | XOR | `result` |
| --- | --- | --- |
| 0 | `0C ^ 0A = 06` | `06` |
| 1 | `F0 ^ 0F = FF` | `06 ff` |
>
> Your names may differ. What matters: the collector is created before the loop, the same position is read from both inputs, and `return` sits after the loop. If you had to look anything up, rebuild it again later from the five questions.

> [!question] 2. Transfer: a mask that is too short  
> Write `xor_repeat(data, mask)`, where `mask` may be shorter than `data` and starts over from its beginning when it runs out. Assume `mask` has at least one byte.
>
> Predict the output for `data` = `41 42 43 44 45` and `mask` = `FF 00`. Then work out `out[0] ^ out[2]` and explain what you notice.
>
> Hint: use remainder (clock) arithmetic. Python writes "remainder" as `%`.

> [!check]- Answer & Why
>
> 
>
```python
def xor_repeat(data, mask):
    result = bytearray()
    for i in range(len(data)):
        result.append(data[i] ^ mask[i % len(mask)])
    return bytes(result)
```
>
> `i % len(mask)` cycles through 0, 1, 0, 1, 0, like a clock with two hours. The loop still follows `data`, because every data byte needs an output byte.
>
| `i` | `i % 2` | XOR | Output byte |
| --- | --- | --- | --- |
| 0 | 0 | `41 ^ FF` | `BE` |
| 1 | 1 | `42 ^ 00` | `42` |
| 2 | 0 | `43 ^ FF` | `BC` |
| 3 | 1 | `44 ^ 00` | `44` |
| 4 | 0 | `45 ^ FF` | `BA` |
>
> `out[0] ^ out[2]` is `BE ^ BC = 02`, which equals `41 ^ 43`. Both positions used the same mask byte, so it **cancelled itself out**. You learned something about the original data without using the mask at all. Also, a `00` mask byte left its data byte unchanged.

### Retention Anchors

**Decision triggers**

- "Combine two byte rows position by position" means: collector, loop over positions, one operation, return.
- Text going into byte work means: encode it first, then count the **bytes**.

**Invariants (things that must stay true)**

- The output of `xor_bytes` is as long as `a`, and correct use requires `len(a) == len(b)` (`==` means "equals").
- After the pass for position `i`, `result` holds `i + 1` bytes.
- XOR-ing with the same mask twice restores the original.

**Error traps**

- "I followed it, so I can write it." Test yourself on a blank page.
- "Text and bytes are the same." `"Peña"` is 4 characters and 5 bytes.
- "It ran without complaint, so it's right." It may have dropped bytes.
- A misplaced `return` or collector changes the result.
