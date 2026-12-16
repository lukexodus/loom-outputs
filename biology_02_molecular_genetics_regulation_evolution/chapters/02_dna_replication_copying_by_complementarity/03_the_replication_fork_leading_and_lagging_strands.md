## The Replication Fork: Leading and Lagging Strands

### Advance Organizer

**Where you are:** You know what a DNA polymerase can and cannot do. Now you put two of those jobs side by side on a DNA molecule that is being pulled open.

**Two refreshers:**

- **Double helix:** the two strands pair A with T and G with C, and they are *antiparallel* (one runs 5′→3′ while its partner runs 3′→5′).
- **Polymerase rulebook:** DNA polymerase can only add nucleotides to an existing free 3′ hydroxyl, so it needs a primer, and new chains grow 5′→3′.

**The problem:** the DNA opens in *one* direction, but its two strands point in *opposite* directions. How can both be copied?

| Word | Plain meaning |
| --- | --- |
| **Replication fork** | The Y-shaped spot where the double helix is being split into two single strands |
| **Parental strand / template** | An old strand, used as the pattern for a new one |
| **Polarity** | Which end of a strand is 5′ and which is 3′ |
| **Continuous / discontinuous** | Made as one growing chain / made as separate pieces |
| **Gap** | A stretch where nucleotides are missing from one strand |
| **Nick** | No nucleotide is missing, but two neighbors are not bonded in the backbone |

> [!question] Entry Prediction  
> A fork moves to the right. One old strand runs 5′→3′ left to right, and the other runs 3′→5′. The same kind of polymerase copies both.
>
> Which do you expect? Commit to one and write a one-sentence reason.
>
> - **A.** Both new strands grow smoothly, following the fork.
> - **B.** One grows smoothly, and the other must be made in pieces.
> - **C.** One grows 5′→3′, and the other grows 3′→5′.

> [!check]- Answer & Why  
> **B.** A new strand is antiparallel to its template. Because the two templates point opposite ways, the two new strands must too. Only one of them can have its growing 3′ end facing the fork.
>
> **A** would require both 3′ ends to face the same way. **C** breaks the polymerase rule. The trace below shows why B leads to *pieces*.

### Concrete-to-Abstract Model

#### Step 1: A real stretch of letters

Here are 24 base pairs from the middle of a long DNA molecule. Spaces are only reading aids.

```text
position      1      7      13     19
top       5′- GACCTA GTTCAG CGATTG ACGTAC -3′
bottom    3′- CTGGAT CAAGTC GCTAAC TGCATG -5′
                      fork moves →
```

The fork enters from the left. In **snapshot 1**, positions 1–12 are open. Primers are shown as `rrr`: three RNA nucleotides whose letters we do not track. Real primers and pieces are much longer than in this toy.

```text
top template    5′- GACCTA GTTCAG -3′
new lagging     3′- CTGGAT CAArrr -5′
                                       → positions 13–24 still paired
new leading     5′- GACCTA GTTCAG -3′
bottom template 3′- CTGGAT CAAGTC -5′
```

- **Lower new strand:** its 3′ end is on the right, facing the fork. When more DNA opens, polymerase just keeps adding. It was primed earlier, off to the left, so it needs no new primer here.
- **Upper new strand:** its 3′ end is on the left, facing *away* from the fork. It starts at a primer near the fork and grows leftward.

In **snapshot 2**, positions 13–24 have opened.

```text
top template    5′- GACCTA GTTCAG CGATTG ACGTAC -3′
new lagging     3′- CTGGAT CAArrr GCTAAC TGCrrr -5′
                    [fragment 1 ] [fragment 2 ]
new leading     5′- GACCTA GTTCAG CGATTG ACGTAC -3′
bottom template 3′- CTGGAT CAAGTC GCTAAC TGCATG -5′
```

The newly exposed upper template lies beside fragment 1's **5′ end**. Polymerase cannot add there. So primase must lay a *new* primer near the fork, and polymerase builds a *new* piece back toward fragment 1.

#### Step 2: The same two snapshots as a picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 470" role="img" aria-label="Two snapshots of a replication fork moving right (svg_diagram)" font-family="sans-serif" font-size="14">  
<rect x="0" y="0" width="720" height="470" fill="`#ffffff`" />  
<text x="20" y="22" font-weight="bold" fill="`#111111`">Snapshot 1: first stretch open (svg_diagram)</text>  
<polyline points="50,48 330,48 380,95 670,95" fill="none" stroke="`#555555`" stroke-width="4" />  
<polyline points="50,172 330,172 380,125 670,125" fill="none" stroke="`#555555`" stroke-width="4" />  
<path d="M400 97V123 M430 97V123 M460 97V123 M490 97V123 M520 97V123 M550 97V123 M580 97V123 M610 97V123 M640 97V123" stroke="`#999999`" stroke-width="2" />  
<g fill="`#111111`"><text x="28" y="53">5′</text><text x="678" y="100">3′</text><text x="28" y="177">3′</text><text x="678" y="130">5′</text><text x="450" y="72">fork moves →</text></g>  
<line x1="74" y1="70" x2="270" y2="70" stroke="`#1f6feb`" stroke-width="5" />  
<line x1="270" y1="70" x2="314" y2="70" stroke="`#d9480f`" stroke-width="5" stroke-dasharray="8 4" />  
<polygon points="74,63 58,70 74,77" fill="`#1f6feb`" />  
<text x="100" y="90" fill="`#1f6feb`">lagging: Okazaki fragment 1</text>  
<text x="310" y="90" fill="`#d9480f`">primer</text>  
<line x1="60" y1="150" x2="300" y2="150" stroke="`#1f6feb`" stroke-width="5" />  
<polygon points="300,143 316,150 300,157" fill="`#1f6feb`" />  
<text x="70" y="139" fill="`#1f6feb`">leading: 3′ end faces the fork</text>  
<text x="20" y="257" font-weight="bold" fill="`#111111`">Snapshot 2: fork has moved right</text>  
<polyline points="50,283 480,283 530,330 670,330" fill="none" stroke="`#555555`" stroke-width="4" />  
<polyline points="50,407 480,407 530,360 670,360" fill="none" stroke="`#555555`" stroke-width="4" />  
<path d="M550 332V358 M580 332V358 M610 332V358 M640 332V358" stroke="`#999999`" stroke-width="2" />  
<g fill="`#111111`"><text x="28" y="288">5′</text><text x="678" y="335">3′</text><text x="28" y="412">3′</text><text x="678" y="365">5′</text><text x="560" y="308">fork moves →</text></g>  
<line x1="74" y1="305" x2="270" y2="305" stroke="`#1f6feb`" stroke-width="5" />  
<line x1="270" y1="305" x2="314" y2="305" stroke="`#d9480f`" stroke-width="5" stroke-dasharray="8 4" />  
<polygon points="74,298 58,305 74,312" fill="`#1f6feb`" />  
<line x1="336" y1="305" x2="420" y2="305" stroke="`#1f6feb`" stroke-width="5" />  
<line x1="420" y1="305" x2="464" y2="305" stroke="`#d9480f`" stroke-width="5" stroke-dasharray="8 4" />  
<polygon points="336,298 320,305 336,312" fill="`#1f6feb`" />  
<text x="120" y="327" fill="`#1f6feb`">fragment 1 (older)</text>  
<text x="340" y="327" fill="`#1f6feb`">fragment 2 (newer)</text>  
<line x1="60" y1="385" x2="450" y2="385" stroke="`#1f6feb`" stroke-width="5" />  
<polygon points="450,378 466,385 450,392" fill="`#1f6feb`" />  
<text x="70" y="374" fill="`#1f6feb`">leading: same chain, now longer</text>  
<line x1="50" y1="448" x2="85" y2="448" stroke="`#555555`" stroke-width="4" />  
<text x="92" y="453" fill="`#111111`">parental</text>  
<line x1="190" y1="448" x2="225" y2="448" stroke="`#1f6feb`" stroke-width="5" />  
<text x="232" y="453" fill="`#111111`">new DNA</text>  
<line x1="340" y1="448" x2="375" y2="448" stroke="`#d9480f`" stroke-width="5" stroke-dasharray="8 4" />  
<text x="382" y="453" fill="`#111111`">RNA primer</text>  
<polygon points="500,441 516,448 500,455" fill="`#1f6feb`" />  
<text x="524" y="453" fill="`#111111`">growing 3′ end</text>  
</svg>

#### Step 3: Name the pattern (the invariant)

- **Leading strand:** the new strand whose 3′ end faces the fork. It is made continuously.
- **Lagging strand:** the new strand whose 3′ end faces away from the fork. It is made discontinuously.
- **Okazaki fragments:** the short pieces of the lagging strand, each started by its own primer.

> **Invariant:** The leading-strand template is the one you read **3′→5′ in the same direction the fork travels**. The other template gives the lagging strand.

#### Step 4: The crew at the fork

A polymerase cannot do this alone. Each helper solves one physical problem.

| Problem | Helper | What it does |
| --- | --- | --- |
| The strands are paired | **Helicase** | Uses energy from ATP to move along the DNA and break the hydrogen bonds between bases |
| Separated strands could re-anneal or fold on themselves | **Single-strand binding proteins** | Coat the exposed strands and keep them usable as templates |
| Unwinding over-twists the DNA ahead | **Topoisomerase** | Cuts the backbone, lets the twist relax, and reseals it |
| Polymerase cannot start a chain | **Primase** | Lays down an RNA primer |
| RNA is left inside the new strand | **Primer-replacing enzymes** | Remove the RNA and fill the space with DNA |
| Neighboring DNA pieces are not joined | **DNA ligase** | Seals the nick; this joining is called **ligation** |

The order of events in the bacterium *E. coli* looks like this:

```mermaid
flowchart TD
    T["Topoisomerase relieves over-twisting ahead"] --> H["Helicase separates the parental strands"]
    H --> S["Single-strand binding proteins hold them apart"]
    S --> L["Leading template: DNA polymerase III keeps extending one chain"]
    S --> P["Lagging template: primase lays a new primer near the fork"]
    P --> E["DNA polymerase III extends it until it meets the previous fragment"]
    E --> R["DNA polymerase I replaces the older primer with DNA"]
    R --> G["DNA ligase seals the nick"]
    G --> C["One continuous lagging strand"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: turning two fragments into one strand

Start with the lagging side from snapshot 2.

```text
template   5′- GACCTA GTTCAG CGATTG ACGTAC -3′
new        3′- CTGGAT CAArrr GCTAAC TGCrrr -5′
```

**1. Fragment 2 grows until it reaches fragment 1.** Its 3′ end is now at position 13, next to fragment 1's primer at position 12.  
*Why it stops being simple:* positions 10–12 are already occupied, but by RNA. The finished chromosome strand must be DNA.

**2. DNA polymerase I replaces that primer.** Starting from fragment 2's 3′ end, it removes RNA ahead of it and adds DNA through positions 12, 11, and 10.  
*Why this direction works:* it is still ordinary 5′→3′ growth from a free 3′ hydroxyl.

```text
template   5′- GACCTA GTTCAG CGATTG ACGTAC -3′
new        3′- CTGGAT CAAGTC GCTAAC TGCrrr -5′
                        ^^
                        nick between positions 9 and 10
```

**3. Ligase seals the nick.** It joins the 3′ hydroxyl at position 10 to the 5′ phosphate at position 9.  
*Why polymerase cannot do this:* polymerase joins an *incoming triphosphate nucleotide* to a chain. At a nick nothing is coming in, and the waiting 5′ end has only one phosphate, so it carries no built-in energy. Ligase spends a separate energy-carrying molecule to make the bond.

**4. The cycle repeats.** Fragment 2's primer stays until fragment 3 arrives and replaces it.

Notice that the nick is at 9|10, where fragment 1's **DNA** begins, not at the 12|13 boundary between the original fragments.

#### Faded example 1: reverse the fork

```text
position      1      7
top       5′- TTGACC GAGTCA -3′
bottom    3′- AACTGG CTCAGT -5′
                    ← fork moves
```

Positions 7–12 open first, then 1–6.

**Done for you:** reading the top strand 3′→5′ takes you leftward, the same way as the fork. So the **top** strand is the leading-strand template.

> [!question] Your turn
>
> 1. Write the new leading strand with its 5′ and 3′ ends.
> 2. Write both Okazaki fragments, using `rrr` for each primer.
> 3. Which fragment is made first?
> 4. After primer replacement, between which positions is the nick that joins these two fragments?

> [!check]- Answer & Why
>
> 
>
```text
top template    5′- TTGACC GAGTCA -3′
new leading     3′- AACTGG CTCAGT -5′
new lagging     5′- rrrACC rrrTCA -3′
bottom template 3′- AACTGG CTCAGT -5′
                    [frg2] [frg1]
```
>
> - The leading strand is antiparallel to the top template, so its 3′ end is on the left, facing the fork.
> - The fragment covering positions 7–12 is made first because that DNA opens first.
> - Each primer sits at its fragment's **5′ end**, now on the left.
> - The fragment covering 1–6 grows rightward and replaces the other's primer at positions 7–9. The nick is between **9 and 10**.

#### Faded example 2: count the joins

The rule is one primer per Okazaki fragment, and removing each primer leaves one nick to seal.

> [!question] Your turn  
> A fork opens 6,000 base pairs. The leading strand is already primed.
>
> 1. With *E. coli* fragments of about 1,500 nucleotides, how many new primers and how many nicks result?
> 2. With human fragments of about 150 nucleotides, how many?

> [!check]- Answer & Why
>
> 1. $6000 / 1500 = 4$ fragments, so **4 primers** and eventually **4 nicks**.
> 2. $6000 / 150 = 40$ fragments, so **40 primers** and **40 nicks**.
>
> The leading strand adds no new primers. The fourth (or fortieth) nick forms only after the *next* fragment arrives. Shorter fragments mean more priming and joining work for the same length of DNA.

#### Misconception 1: "The lagging strand is built 3′→5′ to keep up with the fork"

**Why it feels right:** the lagging strand *as a whole* does spread toward the fork, so its overall progress is in the 3′→5′ direction.

**The repair:** separate the direction of the *whole job* from the direction of *each bond*. In backstitch sewing, each stitch goes backward while the seam advances forward. Likewise, every Okazaki fragment grows 5′→3′, away from the fork, while each *new fragment* starts closer to the fork.

**How you can tell the two ideas apart:** true 3′→5′ growth would give one long lagging chain. The actual model predicts short pieces in freshly made DNA. When Reiji and Tsuneko Okazaki and colleagues briefly labeled new DNA in the 1960s, they found short pieces, and these piled up when ligase was defective.

#### Misconception 2: "One parental strand is the leading-strand template along the whole chromosome"

"Leading" is not a permanent property of a strand. It describes a strand's polarity **relative to the fork copying that spot**.

| Same parental strand | Fork moving right | Fork moving left |
| --- | --- | --- |
| Top (5′→3′ left to right) | Lagging template | **Leading** template |
| Bottom (3′→5′ left to right) | **Leading** template | Lagging template |

So a strand's name or sequence cannot tell you its role. You also need the direction of the fork at that location.

#### Boundary: which details change between organisms?

| Job | *E. coli* (a bacterium) | Eukaryotes (such as humans) |
| --- | --- | --- |
| Helicase | DnaB; travels on the lagging template | CMG complex; travels on the leading template |
| Single-strand binding | SSB | RPA |
| Primer making | Primase (DnaG) | Polymerase α–primase (adds RNA, then a little DNA) |
| Main copying | Polymerase III on both strands | Polymerase ε mainly leading, polymerase δ mainly lagging |
| Primer removal | Mainly polymerase I | Polymerase δ lifts the primer aside; the enzyme FEN1 cuts it off |
| Joining | DNA ligase | DNA ligase I |
| Okazaki fragment length | About 1,000–2,000 nucleotides | About 100–200 nucleotides |

You do not need to memorize these names. What carries over is the logic: antiparallel templates plus 5′→3′ growth give one continuous and one discontinuous strand.

### Exit Check (Production & Transfer)

Close the sections above before you try these.

> [!question] 1. Draw both new strands
>
> 
>
```text
position      1      7
top       3′- TCGAAG CCTATG -5′
bottom    5′- AGCTTC GGATAC -3′
                 fork moves →
```
>
> Positions 1–6 open in snapshot 1, and 7–12 in snapshot 2. Use 3-nucleotide `rrr` primers. The leading strand is already primed.
>
> Draw both snapshots, label all ends, justify which strand is discontinuous, and locate the nick that will join your two fragments.

> [!check]- Answer & Why  
> Snapshot 1:
>
> 
>
```text
top template    3′- TCGAAG -5′
new leading     5′- AGCTTC -3′
new lagging     3′- TCGrrr -5′
bottom template 5′- AGCTTC -3′
```
>
> Snapshot 2:
>
> 
>
```text
top template    3′- TCGAAG CCTATG -5′
new leading     5′- AGCTTC GGATAC -3′
new lagging     3′- TCGrrr CCTrrr -5′
bottom template 5′- AGCTTC GGATAC -3′
```
>
> - The **top** template is read 3′→5′ rightward, with the fork, so it gives the leading strand. Here the *top* leads, unlike in the first trace.
> - The strand on the bottom template has its 3′ end facing left, away from the fork. Newly opened template appears at its older piece's 5′ side, where nothing can be added. It needs a new primer and a new fragment.
> - Fragment 2 replaces the primer at positions 4–6, leaving the nick between **3 and 4**.

> [!question] 2. Diagnose two mutants  
> A *temperature-sensitive* mutant has a protein that works at 30 °C but fails at 42 °C.
>
> Cells are moved to 42 °C and given a radioactive DNA building block for a few seconds (a **pulse**). Then a large excess of unlabeled building block is added (a **chase**), so you can follow what happens to the DNA labeled during the pulse. Before measuring lengths, you separate the DNA strands.
>
| Strain | Right after pulse | After chase |
| --- | --- | --- |
| Normal | Short and long pieces | Label is in long pieces |
| X | Short and long pieces | Short pieces remain short |
| Y | Almost no label taken up | Still almost none |
>
> One strain has faulty ligase and one has faulty helicase. Identify them, explain the cause of each result, and state what X and Y should look like at 30 °C.

> [!check]- Answer & Why  
> **X has faulty ligase.** Helicase still opens DNA and polymerases still copy it, so label enters both strands. Lagging fragments cannot be sealed, so nicked DNA and short pieces accumulate. Strand separation matters because a nicked strand can stay paired to an intact template and look like one long duplex. In the idealized case, about half the labeled DNA (the lagging half) stays short.
>
> **Y has faulty helicase.** Without strand separation the fork stops, and no new template is exposed. Copying of already exposed stretches may finish, but uptake quickly becomes very low. Neither leading nor lagging synthesis can continue.
>
> **At 30 °C**, both should behave like the normal strain. This control shows that the defect depends on the protein failing at 42 °C. You would also run the normal strain at 42 °C, as in the table, to rule out an effect of heat alone.

> [!question] 3. Change one rule  
> Imagine a DNA molecule whose two strands were **parallel** (both 5′→3′ in the same direction), with the same polymerase rules. What would a single fork look like? Explain the cause.

> [!check]- Answer & Why  
> Both templates would have the same polarity relative to the fork, so both new strands would be made the **same way**. If the templates are read 3′→5′ in the fork's direction, both are continuous. If they are read the other way, both are discontinuous.
>
> A fork with one of each therefore comes from **antiparallel** templates combined with **5′→3′-only** growth, all on a fork moving one way. Real DNA is antiparallel; this is a thought experiment.

### Retention Anchors

**Core primitives**

- **Leading strand:** 3′ end faces the fork; continuous.
- **Lagging strand:** 3′ end faces away; made as Okazaki fragments.
- **Helicase** opens, **binding proteins** hold, **topoisomerase** relieves twist, **primase** starts, **ligase** seals.

**Causal edges**

- Antiparallel templates + 5′→3′ growth + one fork direction → one continuous and one discontinuous strand.
- Each Okazaki fragment → a primer to remove → a nick to seal.
- Ligase fails → fragments stay unjoined.
- Helicase fails → no new template → the fork stops.

**Boundary conditions**

- "Leading" and "lagging" are assigned at a particular fork, not permanently to a parental strand.
- Protein names and fragment lengths differ between *E. coli* and eukaryotes; the 5′→3′ constraint is shared.
- The drawings are simplified. In cells, the copying machinery on both strands is linked, and the lagging template loops out so that both can travel with the fork.
- This model describes cellular DNA forks. Some viruses copy DNA by other arrangements.

**One-line test:** Which way does the fork move, and which template is read 3′→5′ in that same direction?
