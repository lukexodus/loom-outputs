## Bytes per Number: FP32, FP16, BF16, INT8, INT4

### Advance Organizer

A server running a large language model (LLM, a program that generates text) has to hold billions of numbers in **memory**, its working storage. Suppose a log line reads:

```plaintext
values=1,000,000,000   format=BF16
```

To turn that into a memory size, you ask three questions in order.

| Question | What it decides | Skill you already have |
| --- | --- | --- |
| 1. How many values? | The count | Reading large numbers |
| 2. How many bytes for each value? | The **format** (how a number is written in 0s and 1s) | Multiplication |
| 3. In which unit do I report it? | GB or GiB | Division |

> [!question] Entry Prediction  
> One billion numbers are stored as BF16, a "16-bit" format. Write down your guesses:
>
> 1. How many bytes does each number take?
> 2. Is the total exactly 2 GB, exactly 2 GiB, both, or neither?
> 3. Would another 16-bit format, FP16, take more memory, less, or the same?

> [!check]- Answer & Why
>
> 1. **2 bytes.** A byte is 8 bits, and $16 \div 8 = 2$.
> 2. **Exactly 2 GB, but about 1.86 GiB.** GB and GiB are units of different sizes.
> 3. **The same.** Size depends on how many bits each value uses, and both use 16.

### Chunked Structure & Dual Coding

#### Chunk 1: Bits and bytes

| Term | Meaning | Symbol |
| --- | --- | --- |
| Bit | One 0 or 1 | b |
| Byte | A group of 8 bits | B |
| Bit patterns | $n$ bits can form $2^n$ different patterns | 4 bits give 16; 8 bits give 256 |

A format with more bits has more patterns available, so it can tell more values apart. It also takes more space.

#### Chunk 2: The five formats

There are two families. **Floating-point** (FP, BF) works like scientific notation and can hold fractions. **Integer** (INT) holds whole numbers only.

| Family | Format | Bits | **Bytes per value** |
| --- | --- | --- | --- |
| Floating-point | FP32 | 32 | **4** |
| Floating-point | FP16 | 16 | **2** |
| Floating-point | BF16 | 16 | **2** |
| Integer | INT8 | 8 | **1** |
| Integer | INT4 | 4 | **0.5** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 285" width="100%" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Bits per value, by format</title>  
<rect x="0" y="0" width="680" height="285" fill="`#ffffff`" />  
<text x="10" y="22" font-size="14" font-weight="bold" fill="`#111111`">(svg_diagram) Bits per value, by format</text>  
<g fill="`#111111`" font-weight="bold">  
<text x="10" y="67">FP32</text>  
<text x="10" y="107">FP16</text>  
<text x="10" y="147">BF16</text>  
<text x="10" y="187">INT8</text>  
<text x="10" y="227">INT4</text>  
</g>  
<g stroke="`#111111`" stroke-width="1">  
<rect x="80" y="50" width="17" height="26" fill="`#f1948a`" />  
<rect x="97" y="50" width="136" height="26" fill="`#f7dc6f`" />  
<rect x="233" y="50" width="391" height="26" fill="`#aed6f1`" />  
<rect x="80" y="90" width="17" height="26" fill="`#f1948a`" />  
<rect x="97" y="90" width="85" height="26" fill="`#f7dc6f`" />  
<rect x="182" y="90" width="170" height="26" fill="`#aed6f1`" />  
<rect x="80" y="130" width="17" height="26" fill="`#f1948a`" />  
<rect x="97" y="130" width="136" height="26" fill="`#f7dc6f`" />  
<rect x="233" y="130" width="119" height="26" fill="`#aed6f1`" />  
<rect x="80" y="170" width="136" height="26" fill="`#d5d8dc`" />  
<rect x="80" y="210" width="68" height="26" fill="`#d5d8dc`" />  
</g>  
<g fill="`#111111`" text-anchor="middle">  
<text x="88" y="67">S</text>  
<text x="165" y="67">exponent 8</text>  
<text x="428" y="67">fraction 23</text>  
<text x="88" y="107">S</text>  
<text x="139" y="107">exp 5</text>  
<text x="267" y="107">fraction 10</text>  
<text x="88" y="147">S</text>  
<text x="165" y="147">exponent 8</text>  
<text x="292" y="147">fraction 7</text>  
<text x="148" y="187">integer 8</text>  
<text x="114" y="227">integer 4</text>  
</g>  
<g fill="`#111111`" font-weight="bold">  
<text x="632" y="67">4 B</text>  
<text x="360" y="107">2 B</text>  
<text x="360" y="147">2 B</text>  
<text x="224" y="187">1 B</text>  
<text x="156" y="227">0.5 B</text>  
</g>  
<g stroke="`#555555`" stroke-dasharray="4 3">  
<line x1="216" y1="40" x2="216" y2="244" />  
<line x1="352" y1="40" x2="352" y2="244" />  
<line x1="488" y1="40" x2="488" y2="244" />  
<line x1="624" y1="40" x2="624" y2="244" />  
</g>  
<text x="80" y="265" fill="`#111111`">S = sign (+ or −). Dashed lines mark each full byte (8 bits).</text>  
</svg>

In a floating-point number, **exponent** bits set the *range* (how large or small a value can be). **Fraction** bits set the *precision* (how finely nearby values are told apart).

**INT4 packing:** two INT4 values share one byte. Round up to a whole byte, so 5 values need 3 bytes, not 2.5.

Real INT8 and INT4 storage also carries some extra helper numbers. The calculations here count only the values themselves.

#### Chunk 3: Decimal GB and binary GiB

| Decimal (powers of 1,000) | Bytes | Binary (powers of 1,024) | Bytes |
| --- | --- | --- | --- |
| 1 KB | 1,000 | 1 KiB | 1,024 |
| 1 MB | 1,000,000 | 1 MiB | 1,048,576 |
| 1 GB | 1,000,000,000 | 1 GiB | 1,073,741,824 |

A GiB is about 7.4% bigger than a GB. The same pile of bytes therefore gives a **smaller number** in GiB:

$$
\text{GiB} = \frac{\text{bytes}}{1{,}073{,}741{,}824} \qquad\qquad \text{GiB} \approx \text{GB} \times 0.931
$$

Labels are not always careful: some software and hardware listings print "GB" but count in binary. Check which one is meant.

#### The conversion path

```mermaid
flowchart LR
    A["Count of values<br/>1,000,000,000"] --> B["Multiply by bytes per value<br/>BF16 = 2"]
    B --> C["Total bytes<br/>2,000,000,000"]
    C -->|"divide by 1,000,000,000"| D["2 GB"]
    C -->|"divide by 1,073,741,824"| E["about 1.86 GiB"]
```

As one equation:

$$
\text{total bytes} = \text{count of values} \times \text{bytes per value}
$$

#### Worked Example 1: one billion BF16 values

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Find bytes per value | $16 \div 8 = 2$ | Formats are named in bits, but memory is measured in bytes |
| 2. Find total bytes | $1{,}000{,}000{,}000 \times 2 = 2{,}000{,}000{,}000$ | Every value takes the same space |
| 3. Report in GB | $2{,}000{,}000{,}000 \div 10^9 = 2$ GB | GB counts in billions of bytes |
| 4. Report in GiB | $2{,}000{,}000{,}000 \div 1{,}073{,}741{,}824 \approx 1.86$ GiB | GiB is a larger unit, so fewer of them |

#### Worked Example 2: does it fit?

You need to store 12 billion BF16 values, and the memory limit is **23 GiB**.

1. **Total bytes:** $12 \times 10^9 \times 2 = 24 \times 10^9$. This puts the need in the most basic unit.
2. **Convert to the limit's unit:** $24 \times 10^9 \div 1{,}073{,}741{,}824 \approx 22.35$ GiB. You can only compare amounts in the same unit.
3. **Compare:** $22.35 < 23$, so **the values fit**.

Comparing "24" with "23" directly would have wrongly rejected them. The mistake also runs the other way: **24 GiB of data does not fit in 24 GB**, because 24 GiB is about 25.77 GB.

#### Faded Example: you finish it

> [!question] 8 billion INT4 values  
> Step 1 is done: INT4 is 4 bits, which is 0.5 bytes per value.  
> 2. Find the total bytes.  
> 3. Report it in GB.  
> 4. Report it in GiB.

> [!check]- Answer & Why  
> 2. $8 \times 10^9 \times 0.5 = 4 \times 10^9$ bytes. Two values share each byte, so the byte count is half the value count.  
> 3. $4$ GB, because 1 GB is $10^9$ bytes.  
> 4. $4 \times 10^9 \div 1{,}073{,}741{,}824 \approx 3.73$ GiB. The bytes are unchanged; only the unit is bigger.

> [!question] Work backwards  
> How many FP16 values can 16 GiB hold? Start from the total-bytes equation and rearrange it for the count.

> [!check]- Answer & Why
>
> $$
> \text{count} = \frac{\text{total bytes}}{\text{bytes per value}} = \frac{16 \times 1{,}073{,}741{,}824}{2} = 8{,}589{,}934{,}592
> $$
>
> That is about **8.59 billion**. Convert GiB to bytes first, because "bytes per value" is in bytes. Treating 16 GiB as 16 GB would give 8 billion and undercount by about 590 million.

### Discriminative Contrast

| Confusable pair | What is the same | What differs |
| --- | --- | --- |
| **FP16 vs BF16** | 2 bytes, identical memory use | FP16 has more precision; BF16 has far more range |
| **GB vs GiB** | Both measure bytes | $10^9$ bytes vs $2^{30}$ bytes |
| **b vs B** | Both measure amounts of data | 8 b = 1 B |
| **INT8 vs INT4** | Both hold whole numbers | 256 patterns in 1 byte vs 16 patterns in half a byte |

**Misconception: "BF16 takes a different amount of memory than FP16."** It does not. Both have 16 bits, split differently:

| Value to store | FP16 result | BF16 result |
| --- | --- | --- |
| 70,000 | Too large (the maximum is 65,504), so it overflows to "infinity" | Stored as 70,144 |
| 1000.5 | Stored exactly | Rounded to 1000 |

So switching between them saves no space, but it **can change the stored values**.

**Misconception: "GB and GiB are interchangeable for a fit check."** The gap is about 7.4% at this scale. A tight fit can flip from yes to no.

### Exit Check (Retrieval & Discrimination)

Answer each without looking back.

> [!question] 1. Produce  
> Convert 3 billion FP32 values into bytes, GB and GiB.

> [!check]- Answer & Why  
> $3 \times 10^9 \times 4 = 12 \times 10^9$ bytes, which is **12 GB ≈ 11.18 GiB**. FP32 has 32 bits, so each value takes 4 bytes.

> [!question] 2. Discriminate  
> A teammate says, "Switch from FP16 to BF16 and we'll halve the memory." Are they right?

> [!check]- Answer & Why  
> **No.** Both are 2 bytes per value. The switch trades precision for range. To halve the space from FP16, you would need a 1-byte format such as INT8, which holds different kinds of values and so is not a free swap.

> [!question] 3. Fit check  
> Will 16 billion INT8 values fit within 15 GiB? Would 16 GiB of data fit within 16 GB?

> [!check]- Answer & Why  
> **First: yes.** $16 \times 10^9$ bytes $\approx 14.90$ GiB, which is under 15.  
> **Second: no.** 16 GiB is about 17.18 GB. The unit with the "i" is larger.

> [!question] 4. Packing  
> How many whole bytes hold 7 INT4 values?

> [!check]- Answer & Why  
> **4 bytes.** $7 \times 0.5 = 3.5$, rounded up, because the last value still needs a place in a whole byte.

> [!question] 5. Reverse inference  
> A report shows 5 billion values occupying 10 GB. Which of the five formats could it be?

> [!check]- Answer & Why  
> $10 \times 10^9 \div 5 \times 10^9 = 2$ bytes per value, so **FP16 or BF16**. Size alone cannot tell them apart; you need the format label.

### Retention Anchors

- **8 bits = 1 byte.** Divide a format's bit number by 8.
- **4, 2, 2, 1, ½:** FP32, FP16, BF16, INT8, INT4.
- **FP16 vs BF16:** same size; FP16 is finer, BF16 reaches further.
- **GB = $10^9$; GiB = $2^{30}$.** The "i" means binary, and it is bigger.
- **GB × 0.931 ≈ GiB.**
- **Fit check:** bytes first, then one shared unit, then compare.
- **Anchor example:** 1 billion BF16 values = 2 GB ≈ 1.86 GiB.
