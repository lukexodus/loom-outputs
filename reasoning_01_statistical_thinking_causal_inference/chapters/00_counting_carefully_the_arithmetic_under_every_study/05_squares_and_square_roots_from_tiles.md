## Squares and Square Roots From Tiles

### Advance Organizer

**Goal.** By the end, you will be able to estimate a square root by hand. You will also be able to predict what happens to a square's side when its tile count is multiplied.

**What you need.** You need whole-number arithmetic. For example, $7 \times 7 = 49$ means 7 rows with 7 things in each row. Decimals will appear when we sharpen estimates.

**When this applies.** Use it when something fills a **square** and you know one of these two numbers:

- the **side**: how many tiles lie along one edge
- the **area**: how many same-sized tiles cover the whole shape

> [!question] Entry Prediction  
> A home magazine reports: "The family went from 25 patio tiles to 100, four times as many. Their square patio is now four times as long on each side."
>
> The old patio was 5 tiles along each side. How long is each side now? Commit to a number before opening the answer.

> [!check]- Answer & Why  
> Each side is **10 tiles**, which is twice as long.
>
> A side of 20 (four times as long) would need $20 \times 20 = 400$ tiles, and the family has only 100. The report missed that a square grows in **two directions at once**: longer and wider.

### Conceptual Why + Worked Example

#### Squaring: from side to tiles

Lay 3 rows of 3 tiles. You have built a square containing 9 tiles.

**Squaring** a number means multiplying it by itself:

$$
3^2 = 3 \times 3 = 9
$$

Read $3^2$ as "three squared." The small 2 means "use 3 twice in a multiplication." It does **not** mean $3 \times 2$.

#### Square root: from tiles back to side

Now start with 9 tiles and ask how long each side of the square will be. The answer is 3.

The **square root** of a number is the side length of a square with that area:

$$
\sqrt{9} = 3 \quad \text{because} \quad 3^2 = 9
$$

A **perfect square** is a tile count that makes a complete square from whole tiles. These are worth recognizing:

| Side | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tiles | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 | 81 | 100 | 121 | 144 | 169 |

Read down the table to square a number. Read up to take a square root.

#### Why four times the tiles only doubles the side

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 260" width="100%" role="img" aria-label="A 3 by 3 square beside a 6 by 6 square made of four copies of it">  
<title>Doubling the side makes four copies (svg_diagram)</title>  
<rect x="0" y="0" width="500" height="260" fill="`#ffffff`" />  
<rect x="50" y="130" width="90" height="90" fill="`#8ecae6`" />  
<path d="M50 130H140V220H50Z M80 130V220 M110 130V220 M50 160H140 M50 190H140" fill="none" stroke="`#1d3557`" stroke-width="1.5" />  
<rect x="260" y="40" width="90" height="90" fill="`#8ecae6`" />  
<rect x="350" y="40" width="90" height="90" fill="`#ffd166`" />  
<rect x="260" y="130" width="90" height="90" fill="`#ffd166`" />  
<rect x="350" y="130" width="90" height="90" fill="`#8ecae6`" />  
<path d="M290 40V220 M320 40V220 M380 40V220 M410 40V220 M260 70H440 M260 100H440 M260 160H440 M260 190H440" fill="none" stroke="`#1d3557`" stroke-width="1" />  
<path d="M260 40H440V220H260Z M350 40V220 M260 130H440" fill="none" stroke="`#1d3557`" stroke-width="3" />  
<path d="M160 175H235" stroke="`#1d3557`" stroke-width="2" />  
<polygon points="245,175 233,169 233,181" fill="`#1d3557`" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="95" y="118">9 tiles</text>  
<text x="95" y="242">side 3</text>  
<text x="200" y="164">double side</text>  
<text x="350" y="28">36 tiles = 4 copies of 9</text>  
<text x="350" y="242">side 6</text>  
</g>  
</svg>

*Doubling the side gives 2 copies across and 2 copies down (svg_diagram).*

So $2 \times 2 = 4$ times the tiles. Running this backwards, **4 times the tiles gives 2 times the side**:

$$
\sqrt{4 \times 9} = \sqrt{36} = 6 = 2 \times \sqrt{9}
$$

The tempting rule "4 times the number means 4 times the root" fails this test. It would give $\sqrt{36} = 4 \times 3 = 12$, but a side of 12 needs 144 tiles.

The same reasoning shows that 3 times the side needs $3 \times 3 = 9$ times the tiles.

#### Worked example: estimate $\sqrt{40}$

The question is how long the side of a square holding 40 tiles' worth of area would be.

**Step 1: Trap it between neighbors.**  
$6^2 = 36$ is too small and $7^2 = 49$ is too big, so $\sqrt{40}$ is between 6 and 7.  
*Why:* a bigger square needs a longer side.

**Step 2: Find how far across the gap you are.**  
Growing from 36 to 49 takes $49 - 36 = 13$ extra tiles. You have $40 - 36 = 4$ of them.  
*Why:* this shows how much of the next layer you can fill.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 220" width="100%" role="img" aria-label="A 6 by 6 square with an L-shaped layer of 13 tile spaces, 4 of them filled">  
<title>Four of the thirteen tiles in the next layer (svg_diagram)</title>  
<rect x="0" y="0" width="460" height="220" fill="`#ffffff`" />  
<rect x="30" y="54" width="144" height="144" fill="`#8ecae6`" stroke="`#1d3557`" stroke-width="2" />  
<path d="M54 54V198 M78 54V198 M102 54V198 M126 54V198 M150 54V198 M30 78H174 M30 102H174 M30 126H174 M30 150H174 M30 174H174" stroke="`#1d3557`" stroke-width="1" fill="none" />  
<rect x="30" y="30" width="96" height="24" fill="`#ffd166`" />  
<path d="M30 30H126V54H30Z M54 30V54 M78 30V54 M102 30V54" stroke="`#1d3557`" stroke-width="1.5" fill="none" />  
<path d="M126 30H198V198H174 M150 30V54 M174 30V54 M174 54H198 M174 78H198 M174 102H198 M174 126H198 M174 150H198 M174 174H198 M126 54H174 M174 54V198" stroke="`#1d3557`" stroke-width="1" stroke-dasharray="4 3" fill="none" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="220" y="75">Blue: 6 × 6 = 36</text>  
<text x="220" y="110">Next layer: 6 + 6 + 1 = 13 spaces</text>  
<text x="220" y="145">Orange: 40 − 36 = 4 filled</text>  
</g>  
</svg>

*You have 4 of the 13 tiles needed to reach side 7 (svg_diagram).*

**Step 3: Turn that into a decimal.**

$$
\sqrt{40} \approx 6 + \frac{4}{13} \approx 6.31
$$

The symbol $\approx$ means "is about equal to."  
*Why:* we treat 4/13 of the extra tiles as roughly 4/13 of a step in side length. To stay square, you would slice those 4 tiles thin and spread them along two edges.

**Step 4: Check by squaring, then nudge.**

| Guess | Guess squared | Verdict |
| --- | --- | --- |
| 6.31 | 39.8161 | slightly low |
| 6.32 | 39.9424 | very close |
| 6.33 | 40.0689 | slightly high |

So $\sqrt{40}$ is between 6.32 and 6.33.  
*Why:* squaring undoes a square root, so it tests your answer directly.

**Step 5: Use the four-times rule.**  
Since $160 = 4 \times 40$, we expect $\sqrt{160} \approx 2 \times 6.32 = 12.64$. Check: $12.64^2 = 159.7696$, which is very close to 160.

```mermaid
flowchart TD
    A["Start with a number N"] --> B["Trap N between two neighboring perfect squares"]
    B --> C["Extra = N minus lower square<br/>Gap = upper square minus lower square"]
    C --> D["Guess = lower side + extra divided by gap"]
    D --> E["Square the guess"]
    E -->|"Too low"| F["Nudge guess up"]
    E -->|"Too high"| G["Nudge guess down"]
    F --> E
    G --> E
    E -->|"Close enough"| H["Report the estimate"]
```

### Faded Example

> [!question] Fill in the blanks  
> Estimate $\sqrt{75}$, then use it to estimate $\sqrt{300}$.
>
> 1. $\sqrt{75}$ lies between ___ and ___.
> 2. Extra tiles = ___. Full gap = ___.
> 3. First guess = ___.
> 4. Check: guess squared = ___.
> 5. Since $300 = 4 \times 75$, then $\sqrt{300} \approx$ ___.

> [!check]- Answer & Why
>
> 1. Between **8 and 9**, because $8^2 = 64$ and $9^2 = 81$ surround 75.
> 2. Extra $= 75 - 64 = $ **11**. Gap $= 81 - 64 = $ **17**.
> 3. $8 + 11/17 \approx$ **8.65**, because you are about 65% of the way across the gap.
> 4. $8.65^2 = $ **74.8225**, slightly under 75 and close.
> 5. $2 \times 8.65 = $ **17.30**. Four times the area doubles the side. Check: $17.3^2 = 299.29$.
>
> If you wrote 34.6 for step 5, you multiplied the side by 4. That side would give about 16 times the area of the 75-tile square.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The shape need not stay square | 4 times the tiles could mean one side grows 4 times and the other stays put | Use "double the side" only when both sides grow equally |
| The tile count is not a perfect square, such as 20 | Whole tiles cannot make a full square | Picture cut tiles; the side is a decimal |
| The numbers are small, such as $\sqrt{2}$ | The gap method gives $1 + 1/3 \approx 1.33$, but $1.33^2 \approx 1.77$ | Keep nudging: $1.41^2 = 1.9881$ |
| You add areas | $\sqrt{9 + 16} = 5$, while $\sqrt{9} + \sqrt{16} = 7$ | Add the areas **first**, then take the root |
| The number is between 0 and 1 | The root is **larger** than the number: $\sqrt{0.25} = 0.5$ | Check by squaring: $0.5 \times 0.5 = 0.25$ |
| The area only doubles | The side does not double | The side is multiplied by about 1.41, a rise of about 41% |

The gap method usually lands a little low for numbers between perfect squares. Treat it as a first guess and use the squaring check.

In this unit, $\sqrt{\ }$ means a side length, so we take the answer that is zero or positive.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Estimate $\sqrt{130}$ by hand. Show the two neighboring squares, your guess, and your check.

> [!check]- Answer & Why
>
> - **Neighbors:** $11^2 = 121$ and $12^2 = 144$, so the root is between 11 and 12.
> - **Place it:** extra $= 9$ and gap $= 23$, so the guess is $11 + 9/23 \approx 11.39$.
> - **Check:** $11.39^2 = 129.7321$, slightly low.
> - **Nudge:** $11.4^2 = 129.96$, which is closer. So $\sqrt{130} \approx 11.4$.
>
> The check matters because it shows how close you are without a calculator's square root button.

> [!question] Transfer to a new case  
> A town report says: "Our square park will grow from 400 square meters to 3,600 square meters. Since that is 9 times the area, the fence around it will cost 9 times as much."
>
> A **square meter** is a tile 1 meter on each side. Fencing is priced per meter of length, and that price stays the same. Is the report right?

> [!check]- Answer & Why  
> **No.** The fence will cost **3 times** as much.
>
|  | Old park | New park | Times as large |
| --- | --- | --- | --- |
| Area (square meters) | 400 | 3,600 | 9 |
| Side (meters) | 20 | 60 | 3 |
| Fence, four sides (meters) | 80 | 240 | 3 |
>
> Fence cost follows **side length**, and the side is $\sqrt{\text{area}}$. In relative change, the fence bill rises by 200%, not 800%.
>
> Something priced per square meter, such as grass seed at a fixed rate, **would** cost 9 times as much. Always ask whether a quantity follows the side or the area.

### Retention Anchors

**Decision triggers**

- "How many tiles fill a square with this side?" **Square** the side.
- "How long is the side of a square with this many tiles?" Take the **square root**.
- No perfect match? **Trap, place, check.**

**Invariants**

- $\sqrt{N} \times \sqrt{N} = N$, where $N$ is zero or a positive number.
- Side × 2 means area × 4.
- Side × 3 means area × 9.

**Error traps**

- $6^2$ is $36$, not $12$.
- Four times the number gives **twice** the root.
- Twice the number gives about **1.41 times** the root.
- Roots do not simply add: find the total area first.

**One picture to keep:** a square doubled in side holds four copies of the original.
