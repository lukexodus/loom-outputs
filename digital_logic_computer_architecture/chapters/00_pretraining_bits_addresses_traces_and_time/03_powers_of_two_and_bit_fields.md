## Powers of Two and Bit Fields

### Advance Organizer

**Goal.** By the end of this unit you can do three things without help:

1. Find how many bits are needed to give every one of $N$ things its own pattern.
2. Convert KiB, MiB, and GiB into bytes using powers of two.
3. Slice a binary number into a **high field** and a **low field**, and read them as a quotient and a remainder.

**What you already have.**

- From *Counting with Switches* (ch00.it01): $n$ bits give $2^n$ different patterns, and each place value is double the one to its right.
- From *Hexadecimal and Bytes* (ch00.it02): one hex digit is a group of 4 bits, and a byte is 8 bits.

**When this procedure applies.** Use it whenever you have a collection of things and need to label each one with a bit pattern. It also applies whenever a number is made of a "which group" part and a "which one inside the group" part, and the group size is a power of two (2, 4, 8, 16, 32, 64, ...).

**New words, defined as we go.**

- **High field / low field:** the leftmost bits of a number, and the rightmost bits of a number.
- **KiB, MiB, GiB:** size units built from powers of two (defined below).

---

> [!question] Entry Prediction  
> A building has **64 rooms**, and you want to give each room its own pattern of on/off switches (bits). Then a second building is built with **128 rooms**, which is double the rooms.
>
> 1. How many bits does the 64-room building need?
> 2. Does the 128-room building need double that many bits?

> [!check]- Answer & Why
>
> 1. **6 bits.** Six bits give $2^6 = 64$ patterns, exactly one per room.
> 2. **No. It needs 7 bits, not 12.** Seven bits give $2^7 = 128$ patterns.
>
> *Why:* each extra bit doubles the number of patterns, because every old pattern now appears twice, once with a new leftmost 0 and once with a new leftmost 1. Doubling the number of rooms therefore costs only **one more bit**. The tempting answer "double the items, double the bits" confuses the two sides of the relationship. The *patterns* double per bit, so the *bits* grow by one per doubling.

---

### Conceptual Why + Worked Example

#### Part A: How many bits to name $N$ things?

Here are the first ten powers of two. Each row is the row above it, doubled.

| bits $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| patterns $2^n$ | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 1024 |

**The rule:** the number of bits needed for $N$ things is the *smallest* $n$ such that $2^n \ge N$.

**Worked example: 100 library books.**

1. **Look for the first row whose patterns reach 100.** Rows 1 to 6 give at most 64, which is too few. Row 7 gives 128, which is enough. *Why this step:* we need at least one distinct pattern per book, so patterns must be $\ge 100$.
2. **Answer: 7 bits.** *Why not 6?* Six bits can name only 64 books, so 36 books would be left without a label.
3. **Note the leftover.** $128 - 100 = 28$ patterns go unused. That is normal. The rule only guarantees *enough* patterns, not a perfect fit.

**Edge check: exactly 64 things.** The patterns are numbered from 0, so the labels run $0$ to $63$. The largest label is $63 = 111111_2$, which is 6 bits. So 64 things need 6 bits. Adding one more thing (65 things) pushes you to 7 bits.

**Scaling rule.** Multiplying the number of items by $2^j$ adds exactly $j$ bits. For example, $64 \to 4096$ is a factor of $64 = 2^6$, so the bits go from 6 to 12.

#### Part B: KiB, MiB, GiB

Computer sizes use powers of two, so a size unit that is a power of two is convenient. The binary size units are:

| Unit | Meaning | Power of two | Bytes |
| --- | --- | --- | --- |
| 1 **KiB** (kibibyte) | 1024 bytes | $2^{10}$ | 1,024 |
| 1 **MiB** (mebibyte) | 1024 KiB | $2^{20}$ | 1,048,576 |
| 1 **GiB** (gibibyte) | 1024 MiB | $2^{30}$ | 1,073,741,824 |

Powers multiply by adding exponents: $2^a \times 2^b = 2^{a+b}$. That is why one step up the ladder (KiB to MiB to GiB) adds 10 to the exponent.

**Worked example: a 4 KiB storage area.**

1. **Bytes:** $4 \times 1024 = 4096$ bytes. *Why:* "4 KiB" means four lots of 1024 bytes.
2. **As a power:** $4 = 2^2$, so $4\ \text{KiB} = 2^2 \times 2^{10} = 2^{12}$ bytes. *Why:* adding exponents is faster than multiplying out.
3. **Bits to name each byte:** $2^{12}$ items need exactly **12 bits**. *Why:* the exponent *is* the bit count when the item count is an exact power of two.

> **Misconception refuted: "1 KiB is exactly 1000 bytes."** It is **1024** bytes. Computers count in doubling steps, and $2^{10} = 1024$ is the power of two nearest to 1000. The **kB** (kilobyte) unit is the decimal one, equal to 1000 bytes. Storage makers often advertise in decimal GB. The gap grows with each step. 1 MiB is about 4.9% more than 1,000,000 bytes, and 1 GiB is about 7.4% more than 1,000,000,000 bytes.

#### Part C: Slicing a number into high and low fields

**Anchor: room numbers.** Picture a hotel with **8 rooms per floor**, and all rooms numbered in order from 0. Room number 53 is on floor $53 \div 8 = 6$ remainder $5$. That is **floor 6, room 5**. You read the number as "which floor, then which room on that floor."

The decimal version is the same idea: $537 \div 10 = 53$ remainder $7$. The "floor" is the leading digits (53), and the "room" is the last digit (7).

Now do it in binary. We have 64 rooms, so 6 bits. Eight rooms per floor means $8 = 2^3$, so the **low 3 bits** are the room and the **high 3 bits** are the floor.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 200" role="img" aria-labelledby="bf-title bf-desc">  
 <title id="bf-title">Room 53 as six bits, split into a 3-bit floor field and a 3-bit room field (svg_diagram)</title>  
 <desc id="bf-desc">Six boxes hold the bits 1 1 0 1 0 1 with place values 32, 16, 8, 4, 2, 1. The left three bits, 110, equal 6 and are the high field, the floor. The right three bits, 101, equal 5 and are the low field, the room.</desc>  
 <g font-family="sans-serif" font-size="14" text-anchor="middle" fill="`#111111`">  
 <text x="90" y="40">32</text>  
 <text x="150" y="40">16</text>  
 <text x="210" y="40">8</text>  
 <text x="270" y="40">4</text>  
 <text x="330" y="40">2</text>  
 <text x="390" y="40">1</text>  
 <rect x="60" y="50" width="60" height="50" fill="`#dbeafe`" stroke="`#111111`" />  
 <rect x="120" y="50" width="60" height="50" fill="`#dbeafe`" stroke="`#111111`" />  
 <rect x="180" y="50" width="60" height="50" fill="`#dbeafe`" stroke="`#111111`" />  
 <rect x="240" y="50" width="60" height="50" fill="`#fde68a`" stroke="`#111111`" />  
 <rect x="300" y="50" width="60" height="50" fill="`#fde68a`" stroke="`#111111`" />  
 <rect x="360" y="50" width="60" height="50" fill="`#fde68a`" stroke="`#111111`" />  
 <text x="90" y="84" font-size="22">1</text>  
 <text x="150" y="84" font-size="22">1</text>  
 <text x="210" y="84" font-size="22">0</text>  
 <text x="270" y="84" font-size="22">1</text>  
 <text x="330" y="84" font-size="22">0</text>  
 <text x="390" y="84" font-size="22">1</text>  
 <path d="M60 112 V120 H240 V112" fill="none" stroke="`#111111`" />  
 <path d="M240 112 V120 H420 V112" fill="none" stroke="`#111111`" />  
 <text x="150" y="142">high 3 bits = 110</text>  
 <text x="150" y="162">= 6 = floor (quotient)</text>  
 <text x="330" y="142">low 3 bits = 101</text>  
 <text x="330" y="162">= 5 = room (remainder)</text>  
 <text x="240" y="190">53 = 6 × 8 + 5</text>  
 </g>  
</svg>

**Why the slice equals a division.** Look at the place values. The low three bits are worth 1, 2, and 4, so together they can reach at most $1+2+4 = 7$. The high three bits are worth 8, 16, and 32, which is $8 \times (1, 2, 4)$. So the whole number is

$$
53 = 8 \times \underbrace{(\text{high field})}_{6} + \underbrace{(\text{low field})}_{5}.
$$

Because the low field is always less than 8, this is exactly the "quotient times 8 plus remainder" form of division. No arithmetic is needed. You only draw a line between bits.

**General rule.** For any $k$: the **low $k$ bits** are the **remainder** when dividing by $2^k$, and the **remaining high bits** are the **quotient**. Also, the total patterns split cleanly: $2^{h+k} = 2^h \times 2^k$, which is (number of floors) $\times$ (rooms per floor).

**Hex gives you free slices.** One hex digit is 4 bits, so the last hex digit is the low 4 bits. $\texttt{0x2F}$ has low field $\texttt{F} = 15$ and high field $2$. Check: $47 \div 16 = 2$ remainder $15$.

---

### Faded Example

**Problem.** A card catalog has **1000 cards**, numbered $0$ to $999$. Each drawer holds **32 cards**. (a) How many bits to name every card? (b) For card number **700**, which drawer and which slot in the drawer?

Complete the blanks, then open the key.

| Step | Work |
| --- | --- |
| 1. Find the power of two that reaches 1000 | $2^9 = 512 < 1000$ and $2^{10} = 1024 \ge 1000$, so $n =$ **10 bits** *(given)* |
| 2. Drawer size as a power of two | $32 = 2^{\,\_\_}$, so the low field has $k = \_\_$ bits |
| 3. Divide 700 by the drawer size | $700 \div 32 = __$ remainder $\_\_$ |
| 4. Read off the answer | drawer $=$ __, slot $=$ __ |
| 5. Check in binary: write 700 in 10 bits and cut it | high __ bits $=$ __, low __ bits $=$ __ |

> [!question]  
> Fill in steps 2 to 5 yourself, including the 10-bit binary form of 700, before opening the key.

> [!check]- Answer & Why  
> 2. $32 = 2^5$, so $k = 5$ low bits. *Why:* the low $k$ bits give the position inside a group of $2^k$.  
> 3. $32 \times 21 = 672$ and $700 - 672 = 28$, so $700 \div 32 = 21$ remainder $28$.  
> 4. **Drawer 21, slot 28.**  
> 5. $700 = 512 + 128 + 32 + 16 + 8 + 4$, so in 10 bits (place values 512 down to 1) it is $1010111100_2$. The high $10 - 5 = 5$ bits are $10101_2 = 21$. The low 5 bits are $11100_2 = 28$. Both match step 4.
>
> *Why it works:* the high 5 bits count whole groups of 32, and the low 5 bits count the leftover. That is a quotient and a remainder. The number of drawers needed is at most $2^5 = 32$ for the high field, which is plenty, since $1000 \div 32 \approx 31.25$ and 32 drawers can hold 1024 cards.

---

### Boundary Conditions & Failure Modes

**1. The slicing shortcut needs a power-of-two group size.** Suppose a hotel has **10 rooms per floor** and you take room $53 = 110101_2$.

- Cutting the bits as 3 and 3 gives "floor 6, room 5", which is the *8-per-floor* answer.
- The true 10-per-floor answer is $53 \div 10 = 5$ remainder $3$, which is floor 5, room 3.

No place in the binary number gives groups of 10. Bit cuts only give groups of 2, 4, 8, 16, and so on. For any other group size you must actually divide.

**2. Exactly a power of two versus one more.** 64 items need 6 bits, but 65 items need 7. A single extra item can cost a whole bit, so always test the rule with $2^n \ge N$.

**3. "Doubling items doubles bits" (refuted again).** Going from 1 GiB to 2 GiB of things to label adds **one bit** (30 to 31), not 30 more.

**4. Field widths must add up.** If a number has 13 bits and the low field is 6 bits, the high field is $13 - 6 = 7$ bits. Leading zeros count: the number 5 stored in 13 bits is $0000000000101$, and its high field is $0000000$, not "empty."

**5. Unit labels are ambiguous in the wild.** Some software writes "KB" or "GB" and means the binary size. Others mean decimal. Only **KiB / MiB / GiB** are unambiguous powers of two. If a question names KiB, use 1024.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** A storage area holds **8 KiB**.
>
> (a) How many bytes is that?  
> (b) How many bits are needed to give each byte its own number?  
> (c) The bytes are grouped into blocks of **64**. How wide are the low field and high field of a byte's number, and how many blocks are there?  
> (d) Byte number **1000**: which block, and which position inside the block?

> [!check]- Answer & Why  
> (a) $8 \times 1024 = 8192$ bytes.
>
> (b) $8\ \text{KiB} = 2^3 \times 2^{10} = 2^{13}$, so **13 bits**.
>
> (c) $64 = 2^6$, so the **low field is 6 bits**. The **high field is $13 - 6 = 7$ bits**. There are $2^7 = 128$ blocks, which matches $8192 \div 64 = 128$.
>
> (d) $1000 \div 64 = 15$ remainder $40$ (since $64 \times 15 = 960$). So **block 15, position 40**. In binary, $1000 = 1111101000_2$. Its low 6 bits are $101000_2 = 40$, and its remaining high bits are $1111_2 = 15$.
>
> *Why:* the exponent of a power-of-two size is the bit count, and cutting at bit $k$ is dividing by $2^k$.

> [!question]  
> **Transfer.**
>
> (e) A paint app lets users pick from about **1,000,000** distinct colors. What is the minimum number of bits per color label?  
> (f) The 16-bit number $\texttt{0x3A7C}$ is split into a high 8-bit field and a low 8-bit field. What are the two fields in hex and in decimal? As a quotient and remainder, what is $\texttt{0x3A7C} \div 256$?  
> (g) A parking garage has **12 spaces per level**. A friend says, "I'll read the level from the high bits of the space number." Will that work? Explain.

> [!check]- Answer & Why  
> (e) $2^{19} = 524{,}288 < 1{,}000{,}000$ and $2^{20} = 1{,}048{,}576 \ge 1{,}000{,}000$, so **20 bits**. *Why:* the smallest $n$ with $2^n \ge N$.
>
> (f) Each hex digit is 4 bits, so 8 bits is two hex digits. High field $= \texttt{0x3A} = 58$. Low field $= \texttt{0x7C} = 124$. So $\texttt{0x3A7C} \div 256 = 58$ remainder $124$. Check: $58 \times 256 + 124 = 14848 + 124 = 14972$, which equals $\texttt{0x3A7C}$ in decimal. *Why:* $256 = 2^8$, so the low 8 bits are the remainder.
>
> (g) **No.** $12$ is not a power of two, so no bit boundary gives groups of 12. Space number 30 is level 2, space 6 (since $30 \div 12 = 2$ remainder $6$), but cutting at any bit position would produce groups of 8 or 16. The garage would have to divide by 12, or the owner could round the level size up to 16 and leave 4 spaces per level unused, so that bit slicing works.

---

### Retention Anchors

**Decision triggers.**

- "How many bits to name $N$ things?" Find the smallest $n$ with $2^n \ge N$.
- "How big is this in bytes?" KiB $= 2^{10}$, MiB $= 2^{20}$, GiB $= 2^{30}$. Add exponents when multiplying.
- "Which group, and which one inside it?" If the group size is $2^k$, the low $k$ bits are the position and the high bits are the group.

**Invariants.**

- One more bit means twice the patterns. Twice the items means one more bit.
- $\text{number} = 2^k \times (\text{high field}) + (\text{low field})$, with $\text{low field} < 2^k$.
- High field width $+$ low field width $=$ total bits.

**Common error traps.**

- Doubling the items and doubling the bits.
- Treating 1 KiB as 1000 bytes. It is 1024.
- Saying 64 items need 7 bits. They need 6, because the labels run from 0 to 63.
- Slicing bits when the group size is not a power of two. When it isn't, divide.

**Spiral link.** The "each place is double the one to its right" fact from *Counting with Switches* is what makes both results work: adding a bit doubles the patterns, and the high bits are worth multiples of $2^k$. The next unit, *Memory as Numbered Bytes* (ch00.it04), will use these labels and fields to name the bytes inside a memory.
