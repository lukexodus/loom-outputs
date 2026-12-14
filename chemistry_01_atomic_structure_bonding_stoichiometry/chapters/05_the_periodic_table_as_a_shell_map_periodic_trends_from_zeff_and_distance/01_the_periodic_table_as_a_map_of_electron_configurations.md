## The Periodic Table as a Map of Electron Configurations

### Advance Organizer

**Where you are.** In Chapter 4 you learned to write a ground-state electron configuration by filling orbitals from lowest energy upward (Aufbau), at most two electrons per orbital (Pauli), singly with parallel spins in equal-energy orbitals first (Hund). Chapter 5 asks a bigger question: why do elements have the properties they do, and why does the periodic table look the way it does?

**The problem this unit solves.** A configuration like $1s^2 2s^2 2p^6 3s^2 3p^4$ is a long string of symbols. The periodic table compresses that string into a single address. This unit teaches you to convert in both directions, from configuration to address and from address back to configuration, and to split every atom's electrons into two jobs: **core** and **valence**.

**Four things you will build:**

1. **Period** is the row. It tracks the shell number $n$.
2. **Block** ($s$, $p$, $d$, $f$) is the region of the table. It tracks which subshell was filled last.
3. **Group** is the column. Elements in one group share a valence configuration.
4. **Valence versus core** is the split of an atom's electrons into outer and inner.

**What this unit does not do.** It does not yet explain how any property (size, how tightly electrons are held, bonding behavior) changes across the table. That comes in the following units. Here you only learn to read the map.

---

> [!question] Entry Prediction  
> Potassium has $Z = 19$, so a neutral atom has 19 electrons. Using Aufbau, the filling order $1s, 2s, 2p, 3s, 3p, 4s, 3d, \dots$, and what you know about orbital capacity, predict:  
> (a) its configuration, (b) the highest shell number $n$ that holds electrons, and (c) how many electrons sit in that highest shell.  
> Then compare with lithium ($1s^2 2s^1$) and sodium ($1s^2 2s^2 2p^6 3s^1$). What do the *last parts* of the three configurations have in common?
>
> > [!check]- Answer & Why  
> > (a) Fill in order: $1s^2$ (2), $2s^2$ (4), $2p^6$ (10), $3s^2$ (12), $3p^6$ (18), then the 19th electron goes into $4s$ (not $3d$, because $4s$ penetrates closer to the nucleus and ends up lower in energy at this point). So K is $1s^2 2s^2 2p^6 3s^2 3p^6 4s^1$, or $[\text{Ar}]\,4s^1$.  
> > (b) The highest occupied shell is $n = 4$.  
> > (c) One electron.  
> > Li ends in $2s^1$, Na in $3s^1$, K in $4s^1$. Each has a single electron in an $s$ orbital of its outermost shell, and only the shell number changes. That repeating pattern is what a column of the periodic table records.

---

### Concrete-to-Abstract Model

#### Step 1: Concrete cases

Here are the first 20 elements of interest, written with their full configurations. Look for patterns before reading any rule.

| Element | $Z$ | Configuration | Outermost shell $n$ | Electrons in outermost shell |
| --- | --- | --- | --- | --- |
| H | 1 | $1s^1$ | 1 | 1 |
| He | 2 | $1s^2$ | 1 | 2 |
| Li | 3 | $1s^2 2s^1$ | 2 | 1 |
| C | 6 | $1s^2 2s^2 2p^2$ | 2 | 4 |
| F | 9 | $1s^2 2s^2 2p^5$ | 2 | 7 |
| Ne | 10 | $1s^2 2s^2 2p^6$ | 2 | 8 |
| Na | 11 | $[\text{Ne}]\,3s^1$ | 3 | 1 |
| P | 15 | $[\text{Ne}]\,3s^2 3p^3$ | 3 | 5 |
| Cl | 17 | $[\text{Ne}]\,3s^2 3p^5$ | 3 | 7 |
| Ar | 18 | $[\text{Ne}]\,3s^2 3p^6$ | 3 | 8 |
| K | 19 | $[\text{Ar}]\,4s^1$ | 4 | 1 |
| Ca | 20 | $[\text{Ar}]\,4s^2$ | 4 | 2 |

Two patterns stand out:

- **Down a column** (Li → Na → K, or F → Cl → Br): the *tail* of the configuration repeats ($ns^1$, or $ns^2 np^5$), and only $n$ changes.
- **Along a row** (Li → C → F → Ne): $n$ stays the same, but the number of electrons in that outer shell climbs from 1 to 8.

#### Step 2: Representational model: the table is the filling order, unrolled

The order in which subshells fill is $1s \to 2s\,2p \to 3s\,3p \to 4s\,3d\,4p \to 5s\,4d\,5p \to 6s\,4f\,5d\,6p \to \dots$. Each subshell with quantum number $l$ holds $2(2l+1)$ electrons: $s$ holds 2, $p$ holds 6, $d$ holds 10, $f$ holds 14. **Every time a new shell $n$ starts to fill, a new row of the table begins.** The width of each region of the table is the capacity of the subshell.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" aria-labelledby="t1" font-family="sans-serif" font-size="13">  
 <title id="t1">Block widths equal subshell capacities, periods 2 to 4 (svg_diagram)</title>  
 <text x="20" y="20" font-weight="bold">Row = shell n. Width of each block = subshell capacity 2(2l+1). (svg_diagram)</text>  
   
 <text x="20" y="62">Period 2</text>  
 <rect x="100" y="45" width="40" height="30" fill="`#cfe8ff`" stroke="#333" /><text x="104" y="65">2s (2)</text>  
 <rect x="460" y="45" width="120" height="30" fill="`#ffe0b3`" stroke="#333" /><text x="490" y="65">2p (6)</text>  
 <text x="170" y="65" fill="#555" font-size="11">(no d subshell exists in n = 2)</text>  
   
 <text x="20" y="112">Period 3</text>  
 <rect x="100" y="95" width="40" height="30" fill="`#cfe8ff`" stroke="#333" /><text x="104" y="115">3s (2)</text>  
 <rect x="460" y="95" width="120" height="30" fill="`#ffe0b3`" stroke="#333" /><text x="490" y="115">3p (6)</text>  
 <text x="170" y="115" fill="#555" font-size="11">(3d fills later, after 4s: gap stays empty here)</text>  
   
 <text x="20" y="162">Period 4</text>  
 <rect x="100" y="145" width="40" height="30" fill="`#cfe8ff`" stroke="#333" /><text x="104" y="165">4s (2)</text>  
 <rect x="140" y="145" width="320" height="30" fill="`#d9f2d9`" stroke="#333" /><text x="260" y="165">3d (10)</text>  
 <rect x="460" y="145" width="120" height="30" fill="`#ffe0b3`" stroke="#333" /><text x="490" y="165">4p (6)</text>  
   
 <text x="20" y="210">Row lengths: period 2 → 2 + 6 = 8 · period 3 → 2 + 6 = 8 · period 4 → 2 + 10 + 6 = 18</text>  
 <text x="20" y="232">Periods 6 and 7 also insert an f block (14 wide) between s and d: 2 + 14 + 10 + 6 = 32.</text>  
</svg>

#### Step 3: The abstract invariant

> **Invariant.** An element's configuration and its position in the table carry the same information.
>
> - **Period** = the highest shell number $n$ that holds electrons.
> - **Block** = the type of the *last-filled* subshell ($s$, $p$, $d$, or $f$).
> - **Group** (main groups) = determined by the number of valence electrons.

**Core versus valence.** The **valence electrons** of a main-group atom are the electrons in its outermost (highest-$n$) shell. Everything else is **core**: the electrons in inner shells, including any completely filled $d$ or $f$ subshell sitting in a lower shell. Why does this split matter? The core electrons lie, on average, closer to the nucleus and sit *between* it and the valence electrons. That is the shielding you met in Chapter 4: core electrons screen part of the nuclear charge from the electrons outside. Later chapters use the valence electrons to explain how atoms interact. For now you only need to count them correctly.

The reading procedure:

```mermaid
flowchart TD
  A["Full configuration, for example 3s2 3p4"] --> B["Find highest n that holds electrons"]
  A --> C["Find the last subshell that was filled"]
  A --> D["Count electrons in that highest shell"]
  B --> E["Period = that n"]
  C --> F["Block = s, p, d or f"]
  D --> G["Valence electrons"]
  G --> H["Group: 1 or 2 means valence count; 13 to 18 means valence count + 10"]
  A --> I["Everything not counted as valence"]
  I --> J["Core electrons, written as a noble-gas bracket"]
```

**Boundary condition.** "Group number gives the valence count" works for **main groups** only (Groups 1, 2, and 13–18). For Groups 13–18, group number minus 10 equals the valence count (for example, Group 16 has 6 valence electrons). For the $d$ block (Groups 3–12), the outer $s$ and the $d$ electrons just beneath it are both close in energy, and this simple counting does not apply. We do not use it there. **Helium** is the special case: its configuration $1s^2$ is a full shell at only 2 electrons because $n = 1$ has only one subshell. It has 2 valence electrons yet sits in Group 18 (with Ne and Ar), not in Group 2.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: sulfur ($Z = 16$), configuration to address

**Given:** a neutral sulfur atom has 16 electrons.

**Step 1: Write the configuration.** Fill in order: $1s^2$ (2), $2s^2$ (4), $2p^6$ (10), $3s^2$ (12), then 4 more electrons into $3p$: $3p^4$ (16). Check the total: $2+2+6+2+4 = 16$ ✓. Noble-gas form: $[\text{Ne}]\,3s^2 3p^4$, because $[\text{Ne}]$ stands for $1s^2 2s^2 2p^6$ (10 electrons).

**Step 2: Period.** The highest $n$ is 3, so sulfur is in **period 3**. *Why:* a new row starts each time a new shell begins filling, so $n$ equals the row.

**Step 3: Block.** The last subshell filled is $3p$, so sulfur is in the **$p$ block**. *Why:* the table's regions are the subshells; $3p$ is the one being filled across the right-hand six columns of period 3.

**Step 4: Valence versus core.** Valence electrons are those in $n = 3$: $3s^2$ plus $3p^4$, which is $2 + 4 = 6$. The core is $[\text{Ne}]$, 10 electrons. Check: $6 + 10 = 16$ ✓.

**Step 5: Group.** Six valence electrons in a $p$-block element: group number $= 10 + 6 = $ **Group 16**.

**Result:** sulfur is period 3, $p$ block, Group 16, with 6 valence and 10 core electrons.

#### Faded Example 1: bromine ($Z = 35$), configuration to address (you finish it)

Configuration (written in filling order): $[\text{Ar}]\,4s^2 3d^{10} 4p^5$. Check: $18 + 2 + 10 + 5 = 35$ ✓.

- **Period:** highest $n$ is 4, so period 4.
- **Block:** last subshell filled is $4p$, so $p$ block.
- **Valence and core:** *your step below.*

> [!question] Faded Step  
> Bromine's $3d$ subshell is completely full ($3d^{10}$). Decide whether those 10 electrons are valence or core, then give bromine's valence count, its core description, and its group number.
>
> > [!check]- Answer & Why  
> > The $3d$ electrons have $n = 3$, which is *not* the highest occupied shell ($n = 4$). They are therefore **core**, even though $3d$ is written after $4s$. The valence electrons are those in $n = 4$: $4s^2 4p^5$, so $2 + 5 = 7$ valence electrons. The core is $[\text{Ar}]\,3d^{10}$ ($18 + 10 = 28$ electrons), and $28 + 7 = 35$ ✓. Group $= 10 + 7 = $ **Group 17**, the same group as fluorine ($2s^2 2p^5$) and chlorine ($3s^2 3p^5$). All three end in $ns^2 np^5$. The writing order of a configuration does not decide valence; the shell number $n$ does.

#### Faded Example 2: address to configuration (reverse direction)

> [!question] Faded Step  
> An unknown element is in **period 3, Group 13**. Find its valence configuration, its full noble-gas-core configuration, and its atomic number $Z$.
>
> > [!check]- Answer & Why  
> > Group 13 is a main group with $13 - 10 = 3$ valence electrons, and it is in the $p$ block. Period 3 means $n = 3$. Three valence electrons in $n = 3$ fill $3s$ first (2 electrons), then one goes into $3p$: valence configuration $3s^2 3p^1$. The core is everything below $n = 3$, which is $[\text{Ne}]$ (10 electrons). Full: $[\text{Ne}]\,3s^2 3p^1$. Electron count: $10 + 2 + 1 = 13$, so a neutral atom has $Z = 13$ (aluminum). Working backward is the same logic as working forward, just read in reverse: group gives valence count, period gives $n$, the previous noble gas gives the core.

#### Misconception Repair

**Misconception 1: "The periodic table is an arbitrary layout ordered by atomic mass."**

The table is ordered by **atomic number $Z$**, and its *shape* is the filling pattern above. If it were ordered by mass, a few elements would swap. Argon has an average atomic mass of about 39.95 u and potassium about 39.10 u. By mass, K would come before Ar, but by $Z$ (18 versus 19) argon comes first, and its configuration $[\text{Ne}]\,3s^2 3p^6$ correctly places it at the end of period 3 while K's $[\text{Ar}]\,4s^1$ begins period 4. Tellurium ($Z = 52$, about 127.6 u) and iodine ($Z = 53$, about 126.9 u) show the same reversal. Recall that average atomic mass depends on isotope abundances (Chapter 3), but $Z$ is the proton count and fixes the electron count, and electrons, filled in order, make the table's shape.

**Misconception 2: "Elements in the same period have the same number of valence electrons."**

Mix-up: periods share the **shell number**, and **groups** share the valence count. Period 2 runs Li (1 valence electron), Be (2), B (3), C (4), N (5), O (6), F (7), Ne (8): the valence count changes at every step, while $n = 2$ never does. In contrast, the column Li, Na, K shares one valence electron, and only $n$ (2, 3, 4) changes.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> Period 3 contains 8 elements, but period 4 contains 18. Explain *why* from the filling order and subshell capacities, without just stating the numbers.
>
> > [!check]- Answer & Why  
> > A row of the table is the set of elements added while one shell number's subshells fill (in the order the energies dictate). Period 3 adds electrons to $3s$ (capacity 2) and $3p$ (capacity 6): $2 + 6 = 8$. Then $4s$ becomes lower in energy than $3d$ (because $4s$ penetrates nearer the nucleus), so period 4 begins with $4s$ (2), then fills $3d$ (capacity $2(2\cdot 2+1) = 10$), then $4p$ (6): $2 + 10 + 6 = 18$. The extra 10 columns are the $d$ block. Row length is the sum of the capacities of the subshells that fill during that row. (Period 2 stays at 8 because shell $n = 2$ has no $d$ subshell.)

> [!question] Exit Check 2: Novel application (unaided)  
> An element has the configuration $[\text{Kr}]\,5s^2 4d^{10} 5p^4$. Give its period, block, valence electron count, core description, group, and $Z$. ($Z$ for krypton is 36.)
>
> > [!check]- Answer & Why  
> > **Period:** highest $n$ is 5, so period 5. **Block:** last subshell filled is $5p$, so $p$ block. **Valence:** electrons in $n = 5$ are $5s^2 5p^4$, so $2 + 4 = 6$. The $4d^{10}$ electrons have $n = 4$, so they are core, and the core is $[\text{Kr}]\,4d^{10}$ ($36 + 10 = 46$ electrons). **Group:** $10 + 6 = 16$. **$Z$:** $46 + 6 = 52$, which is tellurium, the element from the mass-order exception above. The common error is counting the $4d^{10}$ as valence and getting 16 or Group 26, which doesn't exist for a main-group element; the shell-number rule avoids it.

> [!question] Exit Check 3: Boundary condition  
> Beryllium is $1s^2 2s^2$ and helium is $1s^2$. Both end in a filled $s$ subshell with 2 electrons, yet helium is placed in Group 18 above neon and Be is in Group 2. Explain why helium's placement is consistent with the rule "the table is organized by shells filling", and say what the "group number gives valence count" shortcut would wrongly predict for helium.
>
> > [!check]- Answer & Why  
> > Helium's only shell, $n = 1$, contains just one subshell ($1s$, capacity 2). Filling it with 2 electrons *completes the shell*, which is the same end-of-row situation as Ne ending period 2 ($2s^2 2p^6$, full $n = 2$ shell) and Ar ending period 3. Group 18 collects the elements that finish a row. Beryllium's $2s^2$ does not finish its shell; the $2p$ subshell is still empty. The shortcut "Group 18 means $18 - 10 = 8$ valence electrons" would wrongly give helium 8 valence electrons. Helium has exactly 2, which is why group-number counting is stated for main groups with the helium exception: the shell it fills simply cannot hold more than 2.

---

### Retention Anchors

**Core primitives**

- **Period = highest occupied $n$.** Each new row begins when a new shell starts filling.
- **Block = type of the last-filled subshell** ($s$, $p$, $d$, $f$). Widths are the capacities $2(2l+1) = 2, 6, 10, 14$.
- **Valence electrons** (main group) are those in the outermost shell; **core electrons** are all the rest, including filled inner $d$ or $f$ subshells.
- **Group** (main groups): Groups 1 and 2 → group number = valence count; Groups 13–18 → valence count = group number − 10.

**Causal edges**

- Aufbau order (set by shielding and penetration) → row lengths 2, 8, 8, 18, 18, 32, 32 → the table's shape.
- Same valence configuration ($ns^1$, $ns^2 np^5$, …) → same column.
- $Z$ fixes the electron count → ordering by $Z$ (not mass) puts every element where its configuration says it belongs.

**Boundary conditions and traps**

- Valence counting by group number is valid for **main groups only**; the $d$ block needs a more careful treatment later.
- **Helium** is Group 18 with 2 valence electrons, because $n = 1$ is full at two.
- A filled $d$ subshell in a lower shell (such as $3d^{10}$ in Br) is **core**, not valence.
- Periods share $n$; **groups** share valence count.
- This unit gives the map only. How properties *change* across rows and down columns is the subject of the next unit (ch05.it02, Effective Nuclear Charge Across Periods and Down Groups).
