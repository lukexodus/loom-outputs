## Memory as Numbered Bytes

**Chapter 0, Unit 4 of 55** (ch00.it04)

**Two refreshers**

- **ch00.it02, Hexadecimal and Bytes:** a **byte** is 8 bits, written as exactly two hex digits from `00` to `FF`, and the prefix `0x` marks a number as hexadecimal.
- **ch00.it03, Powers of Two and Bit Fields:** $n$ bits give $2^n$ patterns, and a number's **low bits** are its rightmost bits.

### Advance Organizer

A computer's **processor** (the chip that carries out a program's instructions) works on data that it keeps in **memory**. To fetch or change a piece of data, it has to say *which* piece it means.

This unit answers one question: **where exactly is each piece of data?** Later topics about moving data through a processor, keeping nearby copies of it and translating its location all depend on this answer.

By the end you should be able to:

- name every byte that an array element occupies,
- tell a location apart from what is stored there,
- check whether a multi-byte value starts at a convenient location.

An **array** is a list of same-sized items placed one after another. Each item is an **element**, and its position number is its **index**. In this unit, indexes start at 0.

> [!question] Entry Prediction  
> An array of integers begins at location `0x1000`. Each integer takes 4 bytes. The first integer (element 0) holds the value 7.
>
> Commit to an answer before reading on: **at which locations do element 1 and element 2 begin?**

> [!check]- Answer & Why  
> Element 1 begins at `0x1004` and element 2 begins at `0x1008`.
>
> Each location number names **one byte**. Element 0 uses up four of them (`0x1000`, `0x1001`, `0x1002`, `0x1003`), so the next free one is `0x1004`. The value 7 has no effect on where anything sits.
>
> If you answered `0x1001` and `0x1002`, you counted elements instead of bytes. This unit repairs exactly that.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete picture

Imagine a very long row of mailboxes. Every mailbox has a number painted on it, and every mailbox holds **exactly one byte**.

- The painted number is the **address**. It says *where*.
- The byte inside is the **content** (or **value**). It says *what*.

Memory arranged this way is called **byte-addressable**: every single byte has its own address, and neighboring bytes have addresses that differ by 1.

A 4-byte integer is too big for one mailbox, so it takes four neighboring ones. A group of neighboring bytes handled as one value is a **multi-byte word**. The address of the whole word is the address of its **first (lowest-numbered) byte**.

#### Step 2: The picture as a diagram

Take an array of three 4-byte integers holding 7, 42 and 300, starting at `0x1000`. In hex these values are `0x07`, `0x2A` and `0x12C`, each padded with zeros to fill 4 bytes.

The diagram places the **lowest-value byte first**. This is a choice that depends on the machine, explained under boundary conditions below.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" width="100%" role="img" aria-label="(svg_diagram) Twelve byte slots from 0x1000 to 0x100B grouped into three 4-byte elements">  
<title>(svg_diagram) A 4-byte integer array starting at 0x1000</title>  
<rect x="0" y="0" width="640" height="170" fill="`#ffffff`" />  
<g font-family="monospace" text-anchor="middle" fill="`#111111`">  
<text x="120" y="28" font-size="14">element 0 = 7</text>  
<text x="320" y="28" font-size="14">element 1 = 42</text>  
<text x="520" y="28" font-size="14">element 2 = 300</text>  
<g stroke="`#333333`" stroke-width="1.5">  
<rect x="20" y="50" width="200" height="50" fill="`#dbeafe`" />  
<rect x="220" y="50" width="200" height="50" fill="`#fef3c7`" />  
<rect x="420" y="50" width="200" height="50" fill="`#dcfce7`" />  
<path d="M70 50V100M120 50V100M170 50V100M270 50V100M320 50V100M370 50V100M470 50V100M520 50V100M570 50V100" fill="none" />  
</g>  
<g font-size="16">  
<text x="45" y="81">07</text><text x="95" y="81">00</text><text x="145" y="81">00</text><text x="195" y="81">00</text>  
<text x="245" y="81">2A</text><text x="295" y="81">00</text><text x="345" y="81">00</text><text x="395" y="81">00</text>  
<text x="445" y="81">2C</text><text x="495" y="81">01</text><text x="545" y="81">00</text><text x="595" y="81">00</text>  
</g>  
<g font-size="11">  
<text x="45" y="120">0x1000</text><text x="95" y="120">0x1001</text><text x="145" y="120">0x1002</text><text x="195" y="120">0x1003</text>  
<text x="245" y="120">0x1004</text><text x="295" y="120">0x1005</text><text x="345" y="120">0x1006</text><text x="395" y="120">0x1007</text>  
<text x="445" y="120">0x1008</text><text x="495" y="120">0x1009</text><text x="545" y="120">0x100A</text><text x="595" y="120">0x100B</text>  
</g>  
<text x="320" y="152" font-size="13">top row: byte contents (hex) · bottom row: addresses</text>  
</g>  
</svg>

Read the diagram in two directions. Along the bottom, addresses climb by 1 per byte. Across the colored groups, element start addresses climb by 4: `0x1000`, `0x1004`, `0x1008`.

#### Step 3: The abstract rule

To reach element $i$, you must skip over all the elements before it. There are $i$ of them, and each is $\text{size}$ bytes long.

$$
\text{element address} = \text{base} + i \times \text{size}
$$

- **base** is the address where the array begins (the address of element 0).
- **index** $i$ is the element's position, counting from 0.
- **size** is the number of bytes in one element.

The element then occupies `size` bytes: from its start address up to **start + size − 1**.

```mermaid
flowchart LR
    I["index i<br/>elements to skip"] --> M["i × size<br/>bytes to skip"]
    S["size<br/>bytes per element"] --> M
    M --> A["start = base + bytes to skip"]
    B["base<br/>address of element 0"] --> A
    A --> R["occupies start through<br/>start + size − 1"]
    S --> R
```

#### Worked example A: element 3

Array of 4-byte integers, base `0x1000`. Which bytes hold element 3?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Bytes to skip | $3 \times 4 = 12$ | Elements 0, 1 and 2 come first, 4 bytes each |
| 2. Convert to hex | $12 = $ `0xC` | The base is in hex, so add in one number system |
| 3. Start address | `0x1000 + 0xC = 0x100C` | Move forward from the array's beginning |
| 4. Last byte | `0x100C + 3 = 0x100F` | 4 bytes means the start plus 3 more |

Element 3 occupies `0x100C` through `0x100F`.

#### Worked example B: when the hex digit rolls over

Same array, element 5.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Bytes to skip | $5 \times 4 = 20$ | Five elements come before element 5 |
| 2. Convert to hex | $20 = 16 + 4 = $ `0x14` | One group of 16 and 4 left over |
| 3. Start address | `0x1000 + 0x14 = 0x1014` | Writing `0x1020` here would mix decimal 20 into a hex address |
| 4. Last byte | `0x1014 + 3 = 0x1017` | Start plus size minus 1 |

> [!question] Faded Example  
> Same array (4-byte integers, base `0x1000`). Fill the blanks for element 7.
>
> 1. Bytes to skip: $7 \times$ ____ $=$ ____
> 2. In hex: ____
> 3. Start address: ____
> 4. Last byte: ____

> [!check]- Answer & Why
>
> 1. $7 \times 4 = 28$, because seven 4-byte elements come first.
> 2. $28 = 16 + 12 = $ `0x1C`.
> 3. `0x1000 + 0x1C = 0x101C`.
> 4. `0x101C + 3 = 0x101F`.
>
> A last byte of `0x1020` would claim five bytes, and `0x1020` is really where element 8 begins.

### First-Principles Mechanism & Misconceptions

#### Why the formula works

The elements are **packed back to back** and are **all the same size**. So the distance to element $i$ is just repeated addition of one size, which is multiplication. The processor can jump straight to element 1000 without visiting elements 0 to 999.

#### Alignment: where a word starts

A multi-byte value is **aligned** when its start address divides by its size with remainder 0. For a 4-byte word, the start address must be a multiple of 4.

**Why it matters.** Picture a simplified memory system that can only deliver 4 bytes at a time, in fixed blocks starting at multiples of 4.

| Word starts at | Bytes needed | Blocks touched | Result |
| --- | --- | --- | --- |
| `0x1004` | `0x1004`–`0x1007` | block at `0x1004` | one delivery |
| `0x1006` | `0x1006`–`0x1009` | blocks at `0x1004` and `0x1008` | two deliveries, then stitch the pieces |

Real hardware uses various block sizes, but the underlying problem is the same: a value that **straddles a boundary** takes extra work.

**A hex shortcut.** Since 16 is a multiple of 4, every hex digit above the last one contributes a multiple of 4. Only the last digit matters: a 4-byte word is aligned when that digit is `0`, `4`, `8` or `C`. In bits, those addresses have `00` as their two low bits.

**Worked check.** Is `0x2A3E` aligned for a 4-byte word? The last digit is `E`, which is 14. Then $14 \div 4 = 3$ remainder 2, so it is **not** aligned. It is aligned for a 2-byte value, because $14 \div 2$ leaves remainder 0.

> [!question] Faded Check  
> For each address, say whether a 4-byte word starting there is aligned: `0x3008`, `0x300A`. Fill in: last digit ____, remainder after dividing by 4 ____, verdict ____.

> [!check]- Answer & Why  
> `0x3008`: last digit 8, remainder 0, **aligned**.
>
> `0x300A`: last digit A (10), remainder 2, **not aligned**. It is an even address, which is enough for 2-byte values but not for 4-byte ones.

#### Misconception 1: "Neighboring integers have neighboring addresses"

> [!question] Predict  
> A classmate says three 4-byte integers from `0x1000` sit at `0x1000`, `0x1001` and `0x1002`. If that were true, which bytes would the first two integers use?

> [!check]- Answer & Why  
> **Refute:** the first would use `0x1000`–`0x1003` and the second `0x1001`–`0x1004`. They would share three bytes, so writing one would damage the other.
>
> **Repair:** addresses count **bytes**, not elements. Consecutive indexes (0, 1, 2) are multiplied by the size to give start addresses `0x1000`, `0x1004`, `0x1008`.

#### Misconception 2: "An address and its value are the same thing"

> [!question] Predict  
> Address `0x1000` holds the byte `07`. A program changes element 0 from 7 to 9. What happens to the address `0x1000`?

> [!check]- Answer & Why  
> **Refute:** nothing happens to it. If address and value were one thing, changing the value would move the data somewhere else.
>
> **Repair:** the address is the number on the mailbox and stays fixed. Only the content changes, from `07` to `09`. A stored value may even happen to equal some address, but the two still play different roles: one is *where*, the other is *what*.

#### Boundary conditions: when the model changes

| Point | What holds | What can differ |
| --- | --- | --- |
| Byte order inside a word | The word occupies the same set of addresses | **Little-endian** machines (including x86) put the lowest-value byte at the lowest address. **Big-endian** order puts the highest-value byte there |
| Alignment | Aligned access is the safe, efficient choice | Some processors or instructions stop with an error on a misaligned access. Others, including x86 for most ordinary accesses, complete it, possibly more slowly |
| The name "word" | It means a group of bytes | Its size varies. Here the example is 4 bytes, but x86 manuals call **2** bytes a word and 4 bytes a doubleword |
| The formula | Elements are equal-sized, packed, and indexed from 0 | It does not locate items scattered around memory. With indexes starting at 1, you would skip $i - 1$ elements |

The formula also does not check that $i$ is inside the array. For a 3-element array, $i = 5$ still produces a number, but that location does not belong to the array.

### Contrasting Cases

All four arrays below start at `0x2000`. Only the element size changes.

| Element size | Start of element 3 | Bytes occupied | Start must divide by |
| --- | --- | --- | --- |
| 1 byte | `0x2003` | `0x2003` | 1 (any address) |
| 2 bytes | `0x2006` | `0x2006`–`0x2007` | 2 |
| 4 bytes | `0x200C` | `0x200C`–`0x200F` | 4 |
| 8 bytes | `0x2018` | `0x2018`–`0x201F` | 8 |

The index is 3 every time, yet the address differs. **Index and address are different measurements.**

**Aligned base versus misaligned base** (4-byte elements):

| Base | Element starts | Aligned? |
| --- | --- | --- |
| `0x2000` | `0x2000`, `0x2004`, `0x2008` | all of them |
| `0x2002` | `0x2002`, `0x2006`, `0x200A` | none of them |

Adding multiples of 4 never changes the remainder after dividing by 4. So the base decides the alignment of every element in a 4-byte array.

**Non-example.** Three integers are placed at `0x2000`, `0x2430` and `0x2108`, and each one comes with a note saying where the next one is. They form an ordered list, but they are not packed back to back. `base + 2 × 4` gives `0x2008`, which is not where the third integer is. You would have to follow the notes one by one.

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> Without looking up, write the element address rule. Explain why it **multiplies** by the size, and give the last byte an element occupies.

> [!check]- Answer & Why  
> Start address = base + index × size. Last byte = start + size − 1.
>
> Multiplication is needed because `index` counts elements while addresses count bytes. Each skipped element accounts for `size` addresses. You subtract 1 for the last byte because the start byte is already one of the `size` bytes.

> [!question] 2. Discrimination  
> An array of 2-byte values has base `0x4000`. Someone reports: "Element 4 is `0x4008`."
>
> Is `0x4008` element 4's address or its value? What can you say about the other one?

> [!check]- Answer & Why  
> It is the **address**: $4 \times 2 = 8$, so element 4 starts at `0x4000 + 0x8 = 0x4008` and also includes `0x4009`.
>
> Its **value** cannot be worked out from this information. The rule tells you where to look, not what you will find there.

> [!question] 3. Novel transfer: work backwards  
> An array of 4-byte integers has base `0x1000`. Which element contains address `0x1016`, and which byte within that element is it (counting from 0)?

> [!check]- Answer & Why  
> Distance from the base: `0x16` = $16 + 6 = 22$ bytes.
>
> $22 \div 4 = 5$ remainder 2, so it is **element 5, byte 2**.
>
> The quotient counts the complete elements skipped, and the remainder says how far into the next one you are. Check: element 5 starts at `0x1000 + 0x14 = 0x1014`, and two bytes later is `0x1016`.

> [!question] 4. Novel transfer: new base and size  
> An array of 8-byte values starts at `0x5010`. Give all the bytes of element 4 and say whether it is aligned.

> [!check]- Answer & Why  
> $4 \times 8 = 32 = $ `0x20`. Start: `0x5010 + 0x20 = 0x5030`. Last byte: `0x5030 + 7 = 0x5037`.
>
> It is **aligned**: `0x5030` is $5 \times 4096 + 3 \times 16 = 20528$, and $20528 \div 8 = 2566$ with remainder 0. A quicker route is that any multiple of 16 is also a multiple of 8.

> [!question] 5. Spiral link: hex and bytes  
> Addresses `0x6000` through `0x6003` hold the bytes `34`, `12`, `00`, `00`, in that order. What 4-byte value is this on a little-endian machine? What would the same bytes mean in big-endian order? How many bits do the four slots hold?

> [!check]- Answer & Why  
> **Little-endian:** the lowest address holds the lowest-value byte, so read from the highest address down: `0x00001234`, which is 4660.
>
> **Big-endian:** read from the lowest address up: `0x34120000`.
>
> **Bits:** $4 \times 8 = 32$. The two hex digits inside each byte keep their order. Only the order of whole bytes changes, so `34` never becomes `43`.

**Gate:** move on when you can do questions 1, 3 and 4 without help. If question 3 or 4 failed, redo worked examples A and B using a new index of your choice.

### Retention Anchors

**Primitives**

- One address names one byte.
- Address means *where*. Value means *what*.
- A multi-byte word is located by its lowest address.
- Element address = base + index × size.

**Causal edges**

- Elements are equal-sized and packed → skipping $i$ of them costs $i \times \text{size}$ bytes → the start can be calculated directly.
- A word straddles a fixed boundary → the hardware has more work to do, or reports an error.
- Aligned base in a 4-byte array → every element is aligned.

**Refuted misconceptions**

- ~~4-byte neighbors sit at `0x1000`, `0x1001`, `0x1002`~~ → they start at `0x1000`, `0x1004`, `0x1008`.
- ~~An address is the value stored there~~ → changing the content leaves the address unchanged.

**Depends on the machine:** byte order inside a word, what happens on misaligned access, and how many bytes "word" means.
