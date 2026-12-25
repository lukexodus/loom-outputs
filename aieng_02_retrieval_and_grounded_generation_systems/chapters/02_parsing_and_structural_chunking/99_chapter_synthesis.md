## Chapter 2 Synthesis: Parsing and Structural Chunking

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Mixed file formats"] -->|"one parser per format"| B["Blocks: type, doc_id, source range"]
    B -->|"lost text or scrambled layout"| X["Damaged evidence"]
    B -->|"ignore block types"| C["Fixed-token splitting (baseline)"]
    C -->|"cuts without reading"| D["Boundary damage and orphaned references"]
    B -->|"respect block types"| E["Structure-first packing within budget B"]
    E -->|"oversized table or code"| F["Row groups with headers, or function cuts"]
    E --> G["Child chunks"]
    F --> G
    G -->|"add heading path to searched text"| H["Breadcrumb"]
    H --> I["Records: ID, version, span, tenant, ACLs"]
    I -->|"filter by permission first"| J["Top-k over allowed children"]
    J -->|"expand and deduplicate"| K["Parent sections read by the model"]
    K --> L["Answer cites the exact source span"]
    X --> M["Diagnose: parsing, then intactness, then budget"]
    D --> M
    M -->|"then measure retrieval"| N["Recall@k with delivered tokens"]
    J --> N
```

The chapter follows one idea: **each stage can only work with what the earlier stages preserved.** A retriever cannot find a table header that the parser dropped, and it may not connect a row to a header that the chunker put somewhere else.

### Side-by-Side Discrimination Table

| Confusable pair | First one: use it or suspect it when | Second one: use it or suspect it when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Correct offsets** vs. **correct content** | You need to locate text in the parser's stated input | You need to know the text matches what a reader sees | A citation points precisely at scrambled columns |
| **Boundary miss** vs. **fragmentation** | The evidence could fit in one chunk but was cut apart | The required unit is larger than the budget | You redesign boundaries when the unit can never fit |
| **Overlap** vs. **structure-first chunking** | Patching short spans in a fixed-size baseline | Keeping sections, paragraphs, tables, and code units together | You expect overlap to rescue long tables or distant references |
| **Overlap** vs. **repeated table header** | Neighboring text crosses a cut | Every row group needs the caption, headers, and units | Later rows become numbers with no meaning |
| **Row groups** vs. **row-as-sentence** | Readers need to compare several rows | Queries ask about single items | Comparisons get scattered, or single rows are diluted by others |
| **Breadcrumb** vs. **parent** | *Search* is missing words found in the headings | *Reading* is missing conditions found in the section | You find the right chunk but answer without its exception |
| **Content-hash ID** vs. **version + span** | Asking whether the chunk changed | Asking where the text is in the original | A span is read against the wrong version of the file |
| **Permission filter before top-k** vs. **after top-k** | Always | Not a safe substitute | Forbidden chunks take up slots and users get too few results |
| **Evidence-intact rate** vs. **Recall@k** | Asking whether the chunks *can* hold the evidence | Asking whether retrieval *did* return it | You tune the retriever for evidence that no chunk contains |

### Interleaved Practice Set

> [!question] 1. The wrong upload limit  
> A user asks, "What is the daily upload total on the Team plan?" The answer is wrong. You find that:
>
> - The parsed blocks show a correct table with the caption "Upload limits (MB)", the headers `Plan | Single file | Daily total`, and several rows.
> - The whole table is 90 tokens, and the chunk budget is 300.
> - One indexed chunk starts at the row `Team | 500 | 2000` and has no caption or headers.
>
> Which stage failed? Is this a boundary miss or fragmentation? What is the fix?

> [!check]- Answer & Why
>
> - **Stage:** chunking. The parser output is correct, so do not start by changing the parser, retriever, or prompt.
> - **Type:** a **boundary miss**. The table needs 90 tokens and the budget allows 300, so it could have stayed together.
> - **Fix:** use structure-first packing so the table stays whole. Row groups are unnecessary here.
>
> If the table were larger than 300 tokens, you would split it into row groups and repeat the caption, headers, and units in each one. After the fix, confirm that the evidence is intact and then check that retrieval returns it.

> [!question] 2. The rule that fell between windows  
> A fixed-token splitter uses $S = 200$ and $O = 40$. A 60-token retention rule occupies tokens $[310, 370)$. Its plan name, "Enterprise," appears only in a heading at token 20.
>
> 1. Is the rule intact in any chunk?
> 2. Would $O = 60$ guarantee that every 60-token span is intact?
> 3. Would that also supply the plan name?

> [!check]- Answer & Why
>
> 1. **No.** With $T = 200 - 40 = 160$, the windows are $[0,200)$, $[160,360)$, and $[320,520)$. The second ends too early and the third starts too late. Since $O + 1 < L \le S$, position decides.
> 2. **Yes.** $L = 60 \le O + 1 = 61$. Here the window $[280,480)$ contains the rule. The cost is a smaller step (140), so there is more repeated text and there may be more chunks.
> 3. **No.** The heading is far outside that window. Add the heading path as a breadcrumb, taken from the parsed block structure. Overlap keeps a short span together, while the breadcrumb restores a distant label.

> [!question] 3. Pack, split, and restore  
> Under the document title "Billing," you have these blocks in order:
>
| Block | Tokens |
| --- | --- |
| Heading "Refunds" | 3 |
| Paragraph A | 60 |
| Paragraph B | 70 |
| Heading "Exceptions" | 3 |
| Paragraph C (conditions for the table below) | 40 |
| Table: caption and headers (20) plus 8 rows (20 each) | 180 |
>
> The budget is $B = 150$. Assume token counts simply add, and leave the title and breadcrumbs out of the budget. What are the chunks? What can a matched table row still be missing, and how do you restore it?

> [!check]- Answer & Why
>
| Chunk | Contents | Tokens |
| --- | --- | --- |
| 1 | "Refunds" + A + B | 133 |
| 2 | "Exceptions" + C | 43 |
| 3 | Caption and headers + rows 1–6 | 140 |
| 4 | Caption and headers + rows 7–8 | 60 |
>
> - The heading "Exceptions" forces a cut even though chunk 1 has a little room left.
> - The table exceeds the budget, so it is split **between rows**, with the caption and headers repeated.
> - Chunks 3 and 4 lack Paragraph C's conditions. The breadcrumb `Billing > Exceptions` labels them, but it cannot supply those conditions.
> - Reading the **parent** section restores C. That parent is 223 source tokens, so check that the prompt budget can hold it. If both table chunks are retrieved, include the parent only once.

> [!question] 4. Permissions on the move  
> Document D has six indexed chunks.
>
> - **Monday:** HR removes `contractors` from D's allowed list. The text is unchanged.
> - **Tuesday:** D's text is edited, but the connector returns no permission information.
> - **Also:** users asking for 5 results sometimes get only 1, because permissions are checked after ranking.
>
> What should happen in each case?

> [!check]- Answer & Why
>
> - **Monday:** overwrite all six records with the new permissions and **reuse the vectors**, since the embedded text has not changed. An unchanged content hash does not mean the record is up to date.
> - **Tuesday:** **reject** the update and remove D's old records from search. Missing permission never means public, and stale permissions must not stay active.
> - **Ranking:** apply `can_read` **before** top-k. Then the slots are filled only from chunks the user is allowed to see. Fewer than 5 results is still possible if fewer than 5 eligible chunks exist.

### Novel Transfer Challenge

> [!question] The meeting that decided something  
> You are building retrieval over engineering meeting transcripts, a format you have not handled before. They look like this:
>
> 
>
```text
== Item: Database migration ==
[00:14:02] Priya: I propose we move the billing database in March.
[00:14:20] Sam: Yes, let's do that, but only after the audit.
```
>
> Some speaker turns run very long. An agenda item is sometimes revisited later in the same meeting under the same name. Some meetings are restricted to leadership. A fixed-token baseline often returns Sam's line without Priya's.
>
> Design the parsing, chunking, context, and records. Then say how you would show that your design beats the baseline.

> [!check]- Answer & Why  
> **Parsing**
>
> - Write a new parser that outputs the same block record: agenda markers become headings, and speaker turns become text blocks. Keep speaker and timestamp with each turn.
> - Give each block a `doc_id` and a half-open range, stating what the offsets count and which transcript text they point into. Report lines you could not parse.
>
> **Chunking**
>
> - Cut at agenda items and pack whole turns up to the token budget. This gives Priya's proposal and Sam's "that" a chance to stay together, though a budget boundary can still separate them.
> - Split only an oversized turn, by sentences. Repeat the speaker's name on each piece, much as you repeat a table header. Flag a single sentence that still does not fit.
>
> **Context**
>
> - Prefix the meeting title and agenda item to the searched text. Offsets still point to the source, not the prefix.
> - Use the agenda section as the parent. Number repeated items so two visits do not merge silently.
> - A parent from the first visit will not include a reversal made during the second. Both may need to be retrieved.
>
> **Records**
>
> - Store tenant, document ID, version, span, and both permission lists. Filter before top-k.
> - If an agenda item is renamed, the prefixed text changes, so recompute the vector. An ID that hashes only the chunk body would not reveal this.
>
> **Proof**
>
> - Label the gold evidence: here, **both** turns. Sam's line alone does not say "March."
> - Compare evidence-intact rate, then Recall@k, on the same questions with the same retriever and encoder. Change one variable at a time, so test boundaries first and breadcrumbs or parents separately.
> - Report delivered tokens, and check that no chunk exceeds the encoder's input limit.
> - If the evidence reaches the model and the answer is still unsupported, inspect prompt assembly and generation.
