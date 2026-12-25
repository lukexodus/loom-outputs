## Blocks and Unambiguous Framing

### Advance Organizer

**Position.** SecEng 02, Chapter 0, Unit 5. You are learning how to turn several values into one byte string without losing where each value starts and ends.

**What you already have**

- **Bytes and encodings (ch00.it01):** a byte is a number from 0 to 255, usually written as two hex digits, and UTF-8, hex and Base64 only change representation and hide nothing.
- **Failing closed (ch00.it04):** when input breaks a rule, raise an error and stop instead of guessing.

**The problem.** Programs often have several values, such as a user ID and a document ID, but need one byte string to store, compare or process. If two different sets of values produce the same bytes, every later step that sees only the bytes treats them as identical.

**Scope.** This unit stays at the level of bytes and framing. The course's case studies on broken encryption and verification code depend on ideas that come later.

> [!question] Entry Prediction  
> This code records that user `ann` may open document `a7`. A `Set` is a collection of remembered values, and `has()` asks whether a value is in it.
>
> 
>
```ts
const utf8 = (s: string) => new TextEncoder().encode(s); // text -> bytes
const toHex = (b: Uint8Array) =>                         // bytes -> hex text
  Array.from(b, (x) => x.toString(16).padStart(2, "0")).join(" ");

const grantKey = (userId: string, docId: string) =>
  toHex(utf8(userId + docId));

const approved = new Set<string>();
approved.add(grantKey("ann", "a7"));

const allowed = approved.has(grantKey("anna", "7"));
```
>
> Is `allowed` true or false? Which bytes make it so? Commit to an answer before opening the next block.

> [!check]- Answer & Why  
> `allowed` is **true**. `"ann" + "a7"` and `"anna" + "7"` are both `"anna7"`, which is the bytes `61 6e 6e 61 37`.
>
> The lookup works correctly. The damage happened earlier, when two values were joined and the point where one ended and the next began was thrown away. A different user now matches an approval that was never given to them.

### Concrete-to-Abstract Model

#### Concrete: what joining throws away

A **field** is one separate value, such as a user ID. **Concatenation** means placing byte strings end to end. **Concatenation ambiguity** means that two different field lists concatenate to identical bytes.

| Field list | First field | Second field | Joined bytes |
| --- | --- | --- | --- |
| `["ann", "a7"]` | `61 6e 6e` | `61 37` | `61 6e 6e 61 37` |
| `["anna", "7"]` | `61 6e 6e 61` | `37` | `61 6e 6e 61 37` |

The last column holds no trace of the split. No function can recover it, because a function given identical input cannot know which list you started with.

#### Fixed-size blocks do not restore the split

Many standard tools process bytes in **fixed-size blocks**: chunks of one set length. For example, AES, which you will meet later, works on 16-byte blocks, and SHA-256 reads its input in 64-byte blocks.

For $n$ bytes and 16-byte blocks, divide with remainder:

$$
n = 16q + r, \qquad 0 \le r < 16
$$

You get $q$ full blocks, plus one partial block of $r$ bytes if $r > 0$.

Join `"payroll-2026"` (12 bytes) and `"records-office"` (14 bytes). This gives $26 = 16 \times 1 + 10$ bytes:

| Block | Text inside | Length |
| --- | --- | --- |
| 0 | `payroll-2026reco` | 16 |
| 1 | `rds-office` | 10 |

The block edge falls in the middle of the second field. **Blocks are cut by counting bytes, never by meaning.**

A partial block may need **padding**, meaning extra filler bytes that bring it to full size. A homemade rule such as "add zeros" creates a new ambiguity: the inputs `41` and `41 00` both become `41` followed by fifteen `00` bytes. Standard tools define their own rules for the last block. Those rules do not remember where *your fields* ended.

#### Representation: write each length first

A **length-prefixed field** is the field's length, followed by the field's bytes. Turning a list into one byte string this way is called **framing**.

Our format gives every length exactly 2 bytes, with the 256s byte first:

$$
\text{length} = 256 \times \text{high} + \text{low}
$$

So the largest field allowed is $256 \times 255 + 255 = 65535$ bytes.

| Field list | Framed bytes (lengths in brackets) |
| --- | --- |
| `["ann", "a7"]` | `[00 03] 61 6e 6e [00 02] 61 37` |
| `["anna", "7"]` | `[00 04] 61 6e 6e 61 [00 01] 37` |

The brackets are for your eyes only and are not stored. The reader knows that the first 2 bytes are a length because the format says so.

**Structure: joining versus framing**

```mermaid
flowchart LR
    A["ann , a7"] -->|join| J["61 6e 6e 61 37"]
    B["anna , 7"] -->|join| J
    A -->|frame| FA["00 03 61 6e 6e 00 02 61 37"]
    B -->|frame| FB["00 04 61 6e 6e 61 00 01 37"]
```

#### Abstract: the invariant

An **invariant** is a statement that must hold for every valid input. Let $F$ be a field list. The invariant for framing is:

$$
\text{decode}(\text{encode}(F)) = F
$$

This rules out ambiguity. Suppose two lists $A$ and $B$ give $\text{encode}(A) = \text{encode}(B)$. Decoding the same bytes must give the same result, so:

$$
A = \text{decode}(\text{encode}(A)) = \text{decode}(\text{encode}(B)) = B
$$

Identical encodings can therefore only come from identical lists. If you can write a decoder that always gets the original list back, your encoding is unambiguous.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: the encoder

A `Uint8Array` is TypeScript's byte string.

```ts
const MAX_FIELD = 65535;

function encodeFields(fields: Uint8Array[]): Uint8Array {
  const out: number[] = [];
  for (const field of fields) {
    const n = field.length;
    if (n > MAX_FIELD) throw new Error("field too long"); // step 1
    out.push(Math.floor(n / 256), n % 256);               // step 2
    for (const byte of field) out.push(byte);             // step 3
  }
  return Uint8Array.from(out);
}
```

| Step | What it does | Why it is needed |
| --- | --- | --- |
| 1 | Rejects oversized fields | Without it, $n = 65536$ gives a high value of 256, which wraps to 0 in a byte. The stored length becomes `00 00`, a silent lie. |
| 2 | Writes the length first | The reader must know how far to read **before** reading the field. |
| 3 | Copies the bytes unchanged | Any byte value is allowed, because no value is treated as a boundary. |

#### Worked example 2: decoding by hand

Input, 9 bytes: `00 03 61 6e 6e 00 02 61 37`. Positions start at 0.

| Start position | Read length | Read field | Next position |
| --- | --- | --- | --- |
| 0 | `00 03` → 3 | positions 2–4: `61 6e 6e` (`ann`) | 5 |
| 5 | `00 02` → 2 | positions 7–8: `61 37` (`a7`) | 9 |
| 9 | end of input | stop |  |

Each step uses the length to jump to the next boundary. The decoder never searches the field's contents.

#### Faded practice: you write the guards

> [!question]  
> Write the three missing pieces without looking back at any formula. `data.slice(a, b)` copies positions `a` up to, but not including, `b`. If `b` is past the end, it **silently returns fewer bytes**. The `!` tells TypeScript that the position exists, so your checks must make that true.
>
> 
>
```ts
function decodeFields(data: Uint8Array): Uint8Array[] {
  const fields: Uint8Array[] = [];
  let pos = 0;
  while (pos < data.length) {
    // (1) fail if a complete length is not available
    const n = /* (2) */;
    pos += 2;
    // (3) fail if the promised field is not available
    fields.push(data.slice(pos, pos + n));
    pos += n;
  }
  return fields;
}
```
>
> Then predict the result for each input: empty, `00`, `00 05 41`, `00 00`.

> [!check]- Answer & Why
>
> 
>
```ts
// (1)
if (data.length - pos < 2) throw new Error("truncated length");
// (2)
const n = data[pos]! * 256 + data[pos + 1]!;
// (3)
if (data.length - pos < n) throw new Error("truncated field");
```
>
| Input | Result | Why |
| --- | --- | --- |
| empty | `[]` | There are no fields. |
| `00` | error | Half a length. Guard 1 stops it. |
| `00 05 41` | error | 5 bytes promised, 1 present. Guard 3 stops it. |
| `00 00` | `[empty field]` | One field of length 0, which differs from having no fields. |
>
> Guard 3 matters because `slice` would return the short piece without complaint. The function must fail closed: no partial list and no repaired value.

#### Misconception 1: "Joining preserves where each field ended"

It does not. You remember the split because you can still see two variables in your source code. The joined bytes contain only `61 6e 6e 61 37`.

Encoding the joined result as hex or Base64 afterwards does not help. Identical input bytes give identical encoded text. **Framing must happen while the fields are still separate.**

#### Misconception 2: "Any separator works, even if the data may contain it"

A **separator** is a marker placed between fields. Use `|` (byte `7c`):

| Field list | Joined with a separator | Bytes |
| --- | --- | --- |
| `["a|b", "c"]` | `a|b|c` | `61 7c 62 7c 63` |
| `["a", "b|c"]` | `a|b|c` | `61 7c 62 7c 63` |

The reader cannot tell a separator you added from a `|` that was already in the data. Picking a rarer character only changes which input breaks it. In arbitrary byte data, all 256 values can occur, so no byte is automatically safe.

A separator **can** be made sound in two ways:

- Reject, with an error, every field that contains it.
- **Escape** it, which means rewriting separator bytes inside fields so they look different from real separators. The escape marker must be handled too.

Length prefixes need neither rule.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In two or three sentences, explain why `userId + docId` is ambiguous and why length prefixes fix it. Your explanation must mention what the **reader** of the bytes knows.

> [!check]- Answer & Why  
> Joining removes the boundary, so the reader receives only a run of bytes that several different splits could have produced. A length prefix tells the reader how many bytes belong to each field before the reader reaches them. Each boundary is then determined by the format, not guessed from the contents, so the original list can be recovered.
>
> An answer such as "length prefixes make the bytes look different" is incomplete. The stronger property is that decoding always returns the original list.

> [!question] Novel application  
> A storage system accepts only whole 16-byte blocks. A teammate runs `encodeFields` and then adds `00` bytes up to the next multiple of 16.
>
> 1. Find two different field lists that produce identical stored bytes.
> 2. Write an encoder and decoder, from memory, that remove the ambiguity and reject bad input.

> [!check]- Answer & Why  
> **1.** `["A"]` and `["A", ""]` collide in storage, meaning both become the same 16 bytes:
>
| List | Framed | Padding added |
| --- | --- | --- |
| `["A"]` | `00 01 41` | 13 zero bytes |
| `["A", ""]` | `00 01 41 00 00` | 11 zero bytes |
>
> The decoder cannot tell zero padding from the `00 00` that means "empty field". Length prefixes mark where each field ends, but not where the **list** ends.
>
> **2.** One sound fix is to write the number of fields first.
>
> 
>
```ts
function encodePadded(fields: Uint8Array[]): Uint8Array {
  const count = fields.length;
  if (count > MAX_FIELD) throw new Error("too many fields");
  const out = [Math.floor(count / 256), count % 256];
  for (const byte of encodeFields(fields)) out.push(byte);
  while (out.length % 16 !== 0) out.push(0);
  return Uint8Array.from(out);
}

function decodePadded(data: Uint8Array): Uint8Array[] {
  if (data.length === 0 || data.length % 16 !== 0) {
    throw new Error("not whole blocks");
  }
  const count = data[0]! * 256 + data[1]!;
  const fields: Uint8Array[] = [];
  let pos = 2;
  for (let k = 0; k < count; k++) {
    if (data.length - pos < 2) throw new Error("truncated length");
    const n = data[pos]! * 256 + data[pos + 1]!;
    pos += 2;
    if (data.length - pos < n) throw new Error("truncated field");
    fields.push(data.slice(pos, pos + n));
    pos += n;
  }
  if (data.length - pos >= 16) throw new Error("extra block");
  for (let i = pos; i < data.length; i++) {
    if (data[i] !== 0) throw new Error("bad padding");
  }
  return fields;
}
```
>
> The count tells the decoder when to stop reading fields, so the remaining bytes can only be padding. The last two checks reject extra blocks and nonzero filler, so each list has exactly one accepted stored form.

### Retention Anchors

**Core primitives**

- **Fixed-size block:** a chunk of set length, cut by byte count.
- **Concatenation ambiguity:** different field lists produce identical joined bytes.
- **Length-prefixed field:** a fixed-width length followed by exactly that many bytes.

**Causal edges**

- Join without boundaries → the split is lost → different values are treated as the same.
- Separator that also appears in data → the reader cannot tell marker from content.
- Length first → the reader knows where to stop → the original list is recoverable.
- Missing bounds check → short or wrapped data is accepted → the invariant breaks.

**Boundary conditions**

- Both sides must agree on the length width, byte order and field order.
- A 2-byte length holds at most 65535. Reject anything larger.
- An empty list and a list with one empty field are different.
- If the end of the framed data can be blurred by padding or other following bytes, record the field count or total length.
- A list cut off exactly between two fields still decodes. When the format requires a set number of fields, check that number.
- Framing preserves boundaries only. It does not hide the contents or reveal whether someone changed them.

**Recall test:** can you write `encodeFields` and `decodeFields` on a blank page, with all the failure checks?
