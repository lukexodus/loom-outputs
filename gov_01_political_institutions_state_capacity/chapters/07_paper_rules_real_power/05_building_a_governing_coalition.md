## Building a Governing Coalition

### Advance Organizer

Belgium voted in June 2010. A new government was not sworn in until 6 December 2011, after 541 days. A temporary "caretaker" government kept things running, but major new choices had to wait on the talks. The largest party held 27 of 150 seats, and it did not end up in government. [Wikipedia](https://www.wikipedia.org/wiki/2010_Belgian_government_formation)[wikiwand](https://wikiwand.com/en/articles/2010%E2%80%932011_Belgian_government_formation)

The politicians knew the seat totals and each other's demands. What they lacked was a combination with enough seats that could also agree.

**Goal.** Given seat counts and party positions, list the possible majority coalitions and argue which is likeliest.

**Refreshers**

- **Counting Who You Need:** find the number of votes a decision requires, then find who can supply them.
- **The Zone of Agreement:** a deal is possible where the sides' acceptance ranges overlap, so each prefers it to no deal.
- **Separated or Fused Powers:** in a parliamentary system the government stays only while the legislature does not vote it out, while a president is usually elected separately for a fixed term.

**When to use this.** Use it when a parliamentary government must be formed and no party has more than half the seats.

**Three terms.** A **cabinet** is the group of senior ministers who run the government. A **portfolio** is one minister's area of responsibility, such as Finance or Health. A **minority government** holds office with less than half the seats.

> [!question] Entry Prediction  
> A parliament has 100 seats. Party A has 45, B has 30, C has 15 and D has 10. Is A certain to lead the government? Which step in "A won, so A governs" fails?

> [!check]- Answer & Why  
> No. B, C and D together hold 55 seats, which is a majority without A. The faulty step treats *most seats* as *enough seats*. Whether B, C and D can actually agree is a second question, so A may still lead. It is not guaranteed.

### Conceptual Why + Worked Example

#### Why the largest party is not automatically in charge

In the United Kingdom, the leader of the largest party has no automatic claim to be Prime Minister. The test is who can best command the support of the House of Commons. [instituteforgovernment](https://www.instituteforgovernment.org.uk/blog/we-need-clarity-about-2015-election)

The formal rule names a test, not a winner. Who passes it depends on seats, positions and which parties are willing to work together. Reading the constitution's text alone will not tell you who holds power.

#### Three ideas

**1. Minimal winning coalition.** This is a group of parties with a majority in which *every* member is needed: remove any one and the majority is gone. The reason to expect it is that each extra partner takes a share of posts and policy, and adds another partisan veto player.

"Minimal" does not mean "smallest total". This also differs from the *winning coalition* in selectorate theory, which means the supporters a leader needs to stay in power.

**2. Policy-connected coalition.** Place the parties on a line by their positions. A coalition is connected if no outside party sits between two of its members. Neighbours tend to have wider zones of agreement.

**3. Portfolio bargaining.** This is negotiation over who gets which ministries and which policy promises. A useful starting guess is that each party gets posts roughly in proportion to the seats it brings (often called *Gamson's law*). Small partners often get a little more. A ministry also matters because its minister can set the agenda in that area.

#### The procedure

```mermaid
flowchart TD
    A["1. Set the majority threshold"] --> B["2. List combinations that reach it"]
    B --> C["3. Remove any with an unneeded party"]
    C --> D["4. Check which are policy-connected"]
    D --> E["5. Test the deal: agreement zone and portfolios"]
    E -->|"Deal fails"| F["Try the next candidate, or minority government"]
    E -->|"Deal works"| G["6. Name likeliest, runner-up, and why"]
```

#### Worked example: United Kingdom, 2010

**Step 1: Threshold.** The House had 650 seats, so a majority was 326.

**Step 2: List the combinations.** The Conservatives had 306, Labour 258 and the Liberal Democrats 57. Check every combination of the three large parties first, so that none is missed. [lse](https://www.lse.ac.uk/assets/richmedia/channels/government/slides/20141218_GV311_2014-15_week10_sl.pdf)

| Combination | Seats | Majority? |
| --- | --- | --- |
| Conservative alone | 306 | No, 20 short |
| Labour alone | 258 | No |
| Lib Dem alone | 57 | No |
| Conservative + Labour | 564 | Yes |
| Conservative + Lib Dem | 363 | Yes |
| Labour + Lib Dem | 315 | No, 11 short |
| All three | 621 | Yes |

Labour and the Lib Dems could reach a majority by adding small parties: the Scottish National Party (6), Plaid Cymru of Wales (3) and Northern Ireland's SDLP (3), for 327. Other small-party mixtures exist. This example keeps to the most discussed ones. [lse](https://www.lse.ac.uk/assets/richmedia/channels/government/slides/20141218_GV311_2014-15_week10_sl.pdf)

**Step 3: Remove the non-minimal.** "All three" goes, because Conservative + Labour still wins without the Lib Dems. Three candidates remain: 564, 363 and the five-party 327.

*Why not stop here?* If you simply picked the smallest total, you would choose 327. That choice needs five parties to agree, and losing any one of them loses the majority. Counting narrows the list but does not finish the job.

**Step 4: Check connection.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 240" role="img" aria-label="(svg_diagram) Labour, Liberal Democrats and Conservatives on a left to right line. Conservative plus Lib Dem are neighbours. Conservative plus Labour skips the Lib Dems.">  
<title>(svg_diagram) Connected and unconnected coalitions, UK 2010</title>  
<rect width="680" height="240" fill="`#ffffff`" />  
<text x="340" y="20" text-anchor="middle" font-size="12" fill="`#555555`">Simplified positions, not to scale</text>  
<line x1="70" y1="110" x2="610" y2="110" stroke="`#333333`" stroke-width="2" />  
<text x="35" y="114" text-anchor="middle" font-size="13" fill="`#111111`">Left</text>  
<text x="645" y="114" text-anchor="middle" font-size="13" fill="`#111111`">Right</text>  
<circle cx="150" cy="110" r="9" fill="`#333333`" />  
<circle cx="340" cy="110" r="9" fill="`#333333`" />  
<circle cx="530" cy="110" r="9" fill="`#333333`" />  
<text x="150" y="142" text-anchor="middle" font-size="14" fill="`#111111`">Labour 258</text>  
<text x="340" y="142" text-anchor="middle" font-size="14" fill="`#111111`">Lib Dem 57</text>  
<text x="530" y="142" text-anchor="middle" font-size="14" fill="`#111111`">Conservative 306</text>  
<path d="M340 98 V65 H530 V98" fill="none" stroke="`#1b6e43`" stroke-width="3" />  
<text x="435" y="52" text-anchor="middle" font-size="14" fill="`#1b6e43`">363: neighbours (connected)</text>  
<path d="M150 154 V195 H530 V154" fill="none" stroke="`#a32a20`" stroke-width="3" stroke-dasharray="7 5" />  
<text x="340" y="220" text-anchor="middle" font-size="14" fill="`#a32a20`">564: skips the Lib Dems (not connected)</text>  
</svg>

Conservative + Labour is not connected, and the two were the main rivals. Conservative + Lib Dem is connected. Labour and the Lib Dems are neighbours too, but their route also needs nationalist parties whose concerns do not fit on a left-right line.

**Step 5: Test the deal.** Suppose speed of budget cuts runs from 0 (none) to 10 (very fast). These numbers are invented to show the method. If the Conservatives accept 6 to 10 and the Lib Dems accept 4 to 7, the zone of agreement is 6 to 7.

The real bargain traded across issues. The Conservatives got their priority on cutting the deficit and limits on immigration. The Lib Dems got a referendum on the voting system, a higher tax-free income allowance and extra school funding for poorer pupils. Their leader, Nick Clegg, became Deputy Prime Minister. [wikiwand](https://www.wikiwand.com/en/articles/2010_United_Kingdom_government_formation)

For posts, the Lib Dems supplied 16% of government MPs and received 18% of departmental ministers, close to proportional. [lse](https://www.lse.ac.uk/assets/richmedia/channels/government/slides/20141218_GV311_2014-15_week10_sl.pdf)

**Step 6: Argue it.** Likeliest: Conservative + Lib Dem, because it is minimal, connected, has two partners and has a comfortable margin. Runner-up: a Conservative minority government, if the talks had failed. The five-party option ranks below both because it is harder to hold together.

This matches what happened. Talks lasted five days, and the coalition took office on 11 May. [Wikipedia](https://en.wikipedia.org/wiki/2010_United_Kingdom_general_election)[Wikipedia](https://www.wikipedia.org/wiki/2010_United_Kingdom_government_formation)

One caution: many observers saw the Lib Dems as closer to Labour on several issues. The line is a judgment, and here the arithmetic did much of the work.

### Faded Example

**New Zealand, 2017.** Parliament had 120 seats: National 56, Labour 46, New Zealand First 9, Greens 8 and ACT 1.

A rough line, which is open to debate, runs: Greens, Labour, NZ First, National, ACT. The Greens were not willing to support a National-led government. [theconversation](https://theconversation.com/what-canada-can-learn-from-new-zealand-on-electoral-reform-125915)

A **confidence and supply** agreement is a promise to support the government on votes that keep it in office and fund it, without being a full coalition partner.

> [!question] Fill the missing steps
>
> 1. Majority threshold: ____
> 2. Which reach it: National + NZ First, Labour + NZ First, Labour + Greens, Labour + NZ First + Greens, National + ACT?
> 3. Which of those are minimal?
> 4. Which are connected?
> 5. NZ First supplies ____% of a Labour + NZ First cabinet coalition's seats. If it gets 4 of 20 cabinet posts, that is ____% of posts.
> 6. Which is likeliest, and how sure are you?

> [!check]- Answer & Why
>
> 1. **61**, the first whole number above half of 120.
> 2. **National + NZ First (65)** and **Labour + NZ First + Greens (63)**. The others reach only 55, 54 and 57.
> 3. **Both.** Removing any party drops either one below 61.
> 4. **Both.** Neither skips a party that sits between its members.
> 5. 9 of 55 is about **16%**, while 4 of 20 is **20%**, a little above proportional.
> 6. **The method leaves two serious candidates.** National + NZ First has fewer parties and two more seats, so these clues lean its way. In fact, NZ First chose Labour. The Labour and NZ First coalition held 55 seats and relied on the Greens' eight through confidence and supply.  
>    [news.yahoo.com](https://uk.news.yahoo.com/jacinda-ardern-zealand-apos-next-062504550.html)  
>    NZ First received four of 20 Cabinet positions, and the Greens took three ministerial positions outside Cabinet. Most observers had expected a deal with National.  
>    [press-files.anu.edu.au](https://press-files.anu.edu.au/downloads/press/n6964/html/ch08.xhtml?page=12)[press-files.anu.edu.au](https://press-files.anu.edu.au/downloads/press/n6964/pdf/ch08.pdf)  
>    **Why this matters:** the procedure finds and ranks candidates. It does not guarantee the choice party leaders will make. Note also that the cabinet coalition itself was a *minority* one, although its support in parliament was a majority.

### Boundary Conditions & Failure Modes

| Where the simple method breaks | Why | What to do |
| --- | --- | --- |
| Some members do not vote | In 2010, Sinn Féin's 5 members did not take their seats and the Speaker did not vote, so the working majority was about 323 | Count actual voters |
| Minority government | Opponents may be unable to unite to remove it | Consider it as a candidate |
| Higher thresholds | Some reforms need more than a simple majority, so extra partners can be useful | Count for the planned agenda too |
| More than one dividing issue | Belgium split on economics and on how much power its regions should have | Draw a separate line for each major issue |
| Divided parties | Weak party discipline means seats overstate reliable votes | Count likely defectors |
| Parties rule each other out | A workable sum may be politically refused | Remove it, and say why |
| Presidential systems | A president usually stays without a legislative majority | Treat coalition-building as a matter of passing laws |

**A ministry is not full control.** A party that wins a portfolio does not acquire it the way a firm acquires a division. Ministers work through career civil servants with tenure protections, legal process duties and often several principals. Delivery can still fail.

**Post counts are a proxy measure.** Five minor ministries may carry less power than one finance ministry. A party that bargains only to raise its *number* of posts can end up with little influence.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An invented parliament has 101 seats. From left to right: Workers 28, Greens 9, Centre 13, Commerce 40, Heritage 11.
>
> On a language law, scored from 0 (expand minority-language rights) to 10 (repeal them), Commerce accepts 3 to 6, Centre accepts 2 to 5 and Heritage insists on 8 to 10. Both sides of any coalition must settle this law.
>
> Which two-party coalitions reach a majority? Which government is likeliest? How would you expect 10 cabinet posts to be split?

> [!check]- Answer & Why  
> **Threshold:** 51.
>
> **Two-party majorities:** Commerce + Workers (68), Commerce + Centre (53) and Commerce + Heritage (51). All are minimal.
>
> **Connection:** Commerce + Workers skips the Greens and Centre. The other two are connected.
>
> **Deal test:** Commerce and Heritage have no overlap on the language law, so the smallest total fails. Commerce and Centre overlap from 3 to 5.
>
> **Likeliest:** Commerce + Centre. A Commerce minority government is a reasonable runner-up if talks fail. Workers + Greens + Centre reach only 50, one short.
>
> **Posts:** Centre brings 13 of 53 seats, about 25%. Expect about 2 or 3 of 10 posts, and Commerce the rest. A small-partner bonus makes 3 plausible.

> [!question] Transfer: the reform that did not arrive  
> Commerce and Centre form a government. Centre gets Education to deliver its promised school meals. Commerce keeps Finance, which releases money every three months and can delay it.
>
> A year later, Education reports that 96% of schools are "enrolled". A random audit finds meals being served in 40%. A commentator says, "The minister simply didn't know how to run a program."
>
> Diagnose the failure. What should be checked before accepting the commentator's explanation?

> [!check]- Answer & Why  
> **Veto player:** if Finance can withhold money and leave the program stalled, Commerce holds an effective veto over delivery. Holding Education did not give Centre full control.
>
> **Proxy measure:** "enrolled" is not "serving meals". The minister has an incentive to show Centre's supporters a high number, which invites Goodhart's Law.
>
> **Principal-agent and delivery gaps:** the ministry depends on schools and suppliers it cannot fully observe. Pair enrolment figures with random audits of meals served.
>
> **Testing the ignorance explanation:** check what the minister was told and when, whether funds arrived, and who gained from delay or from reporting enrolment. Ignorance is possible, but these facts do not show it. The audit shows a gap, not its cause.
>
> **Coalition lesson:** the bargain should have covered funding, its timing and how delivery would be measured, as well as who got the ministry.

### Retention Anchors

**Use this when** no party has a majority and someone says the "winner" must govern.

**The sequence:** threshold, majorities, minimal, connected, deal, ranked answer.

| Invariant | Error trap |
| --- | --- |
| Support in parliament decides who can govern | "The largest party automatically leads" |
| Every member of a minimal winning coalition is needed | "Minimal means the smallest total" |
| Connection depends on where parties stand | "Any numbers that add up will work" |
| A deal must fit within the parties' acceptance ranges | "Enough posts can always buy agreement" |
| Winning a ministry differs from delivering results | "Our minister is in charge, so it will happen" |

**One-line check:** *Who has the numbers, who can agree, what does each get, and who can still stop delivery?*
