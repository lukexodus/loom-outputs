## Grading Sources and Reports

### Advance Organizer

**Goal.** Given a dossier about a crisis, you will grade each item's **source** and **content** separately, and detect when two apparent confirmations come from one origin.

**Refresher.** An *observation* is what someone directly saw, heard or recorded, an *inference* is a conclusion drawn from it, and an *assumption* is something taken as true without being checked.

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| Dossier | The collection of material on one question |
| Item | One report, message, image or statement in the dossier |
| Source | The person, organization or device that gave you an item |
| Relay | A source that passes on what someone else said |
| Origin | Where the content first came from: who actually saw, recorded or made it up |

**When to use this.** Use it whenever a decision rests on reports you did not witness, especially when someone says a claim is "confirmed."

All countries and dossiers in the examples are invented. The Iraq case near the end is real.

> [!question] Entry Prediction  
> Arvan and Belis dispute Orr Island. A news article says Arvan will seize it within a week. A message from an allied government says the same. An official writes: "Two sources confirm the plan." What could be wrong, and what one question would you ask?

> [!check]- Answer & Why  
> The message may simply be repeating the article, or both may repeat some third account. Ask each source: **"How do you know this?"** Follow the answers back until you reach someone who observed or originated the claim. Counting items tells you how many times you heard something. It does not tell you how many separate origins support it.

### Conceptual Why + Worked Example

#### Two questions, two grades

Every item raises two different questions:

1. **Source reliability:** How far can this source generally be trusted, given its history and competence?
2. **Information credibility:** How believable is this particular claim, given its logic and the other information?

A standard tool for recording the answers is the Admiralty code, also called the NATO system. It tags an item with two characters, one for the source and one for the information. Each is meant to be judged on its own. [Wikipedia](https://en.wikipedia.org/wiki/Admiralty_code)

| Source letter | Meaning | Content number | Meaning |
| --- | --- | --- | --- |
| **A** | Completely reliable | **1** | Confirmed by independent sources, and fits |
| **B** | Usually reliable | **2** | Probably true: unconfirmed, logical, consistent |
| **C** | Fairly reliable | **3** | Possibly true: fits some other information |
| **D** | Not usually reliable | **4** | Doubtful: possible but odd, nothing else on it |
| **E** | Unreliable | **5** | Improbable: illogical and contradicted |
| **F** | Cannot be judged | **6** | Cannot be judged |

**F is not worse than E**, and **6 is not worse than 5**. F and 6 mean you lack a basis to judge. E and 5 are negative judgments.

#### Why a reliable source can still be wrong

A good source can mishear, misread a photo, report something outside its view, or pass on a false story in good faith. A poor source can sometimes be right.

Here are illustrative numbers. Take 1,000 situations like this one, in which a seizure is really planned in 200 (the base rate). A good source reports a plan in 80% of the real cases and in only 10% of the others.

|  | Plan is real | No plan | Share of reports that are right |
| --- | --- | --- | --- |
| All cases | 200 | 800 |  |
| Source reports a plan | 160 | 80 | $160/240 \approx 67\%$ |
| A second, **independent** source also reports it | 128 | 8 | $128/136 \approx 94\%$ |
| A second source only **copies** the first | 160 | 80 | still $\approx 67\%$ |

The first source is good, yet one report in three is false here. An independent second source raises the share sharply. A copy changes nothing, because it appears whether the original is right or wrong.

*Independent* means the second source reached the claim by its own route, so the first source's mistake does not automatically become its mistake. The 94% also assumes that the two sources' errors are unrelated. These percentages are not conversions of the letter grades.

**Circular reporting** happens when information from one origin reaches you by several paths and looks like separate confirmation.

#### The procedure

| Step | Do this | Why |
| --- | --- | --- |
| 1. Split | Write each item as one claim | One report can mix a solid fact with a weak guess |
| 2. Sort | Mark what was observed, inferred or assumed | A sighting does not carry its interpretation with it |
| 3. Grade the source | Give a letter from history and competence | This keeps an exciting claim from raising the source's grade |
| 4. Trace | Ask how each source knows, back to the origin | This exposes copies |
| 5. Grade the content | Give a number, counting only independent origins | Repetition must not count as support |

#### Worked example: the Orr Island dossier

**Question:** Is Arvan preparing a fait accompli, seizing Orr Island before Belis can respond?

| Item | What it says | Source history |
| --- | --- | --- |
| 1 | A Belis radar officer logs 12 Arvan vessels gathering at Port Kade on 3 March | Long record, no known errors |
| 2 | An exile group's newsletter says Arvan will seize the island within a week | Several false claims, a few true ones |
| 3 | A news agency reports that "diplomats say" seizure is planned within a week | Mostly accurate |
| 4 | An allied message from an unnamed informant says the same | No history with us |
| 5 | A commercial satellite image from 3 March shows vessels massed at Port Kade | Mostly accurate provider |

**Steps 1 and 2.** Items 1 and 5 are observations of vessels. "They intend to seize the island" would be an inference. Items 2 to 4 assert a plan, and none says who saw or heard it.

**Step 3.** Item 1 is A, item 2 is D, item 3 is B, item 4 is F, and item 5 is B.

**Step 4.** You ask questions. The agency's reporter says the diplomats had read the newsletter. The allied government says its informant was relying on the agency article.

```mermaid
flowchart LR
    X["Exile newsletter<br/>origin, grade D"] --> D["Diplomats"]
    D --> N["News agency<br/>item 3"]
    N --> L["Allied message<br/>item 4"]
    X --> Y["Your dossier"]
    N --> Y
    L --> Y
    R["Radar log<br/>item 1"] --> Y
    S["Satellite image<br/>item 5"] --> Y
```

Three arrows into your dossier (the newsletter, the agency and the allied message) begin in the same box.

**Step 5.**

| Item | Claim graded | Grade | Reason |
| --- | --- | --- | --- |
| 1 | Vessels are gathering | **A1** | The image supports it by a separate route |
| 5 | Vessels are gathering | **B1** | The radar log supports it |
| 2 | Seizure within a week | **D3** | Fits the gathering, but no independent origin states a plan |
| 3 | Same claim | **B3** | A relay of item 2; its good record adds no new sighting |
| 4 | Same claim | **F3** | A relay of a relay |

In this unit, a relay keeps its own source letter, and you write its origin beside it: "B3, origin: newsletter (D)."

**Finding:** *Vessels are gathering at Port Kade, shown by two independent origins. A plan to seize Orr Island rests on one origin with a poor record and is unconfirmed.*

The gathering shows capability, not intention. Belis could reasonably watch more closely and use a crisis communication channel. A public ultimatum would tie its visible reputation to a claim with thin support.

### Faded Example

Dorra asks its protector to send a tripwire force, saying neighbor Vesk has moved missile launchers to the border.

| Item | Content | Source history |
| --- | --- | --- |
| 1 | Dorra's intelligence service says launchers are at the border, based on a farmer's video | Usually accurate |
| 2 | A television channel airs the farmer's video | Mixed but often accurate |
| 3 | The protector's listening station records an order dated 4 May sending a Vesk missile battery to a training ground near the border | Long, accurate record |

Your analysts have checked that the video shows a road near the border on 5 May. The farmer has never reported before.

> [!question] Fill the missing steps
>
> - Sources: item 1 = B, item 2 = C, item 3 = A, the farmer = ___
> - Origin of items 1 and 2: ___
> - Number of independent origins for "launchers moved toward the border": ___
> - Content number for that claim: ___
> - One conclusion that does **not** follow: ___

> [!check]- Answer & Why
>
> - **Farmer = F.** With no history, you cannot judge reliability. F does not mean the video is false.
> - **Origin of items 1 and 2: the farmer's video.** The service and the channel are both relays.
> - **Two origins:** the video and the intercepted order. They reached you by separate routes.
> - **Content = 1.** An order to move and a checked sighting on the road support each other. The video is therefore **F1**, which is possible because the two grades answer different questions.
> - **Does not follow:** that Vesk intends to attack. The order mentions a training ground. Whether to send a tripwire force is a separate decision that also weighs deterrence, entrapment risk and escalation.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Origin cannot be traced | Unnamed accounts look separate | Do not count them as independent; write "origin unknown" |
| Different observers, shared basis | Both rely on the same sensor or briefing | Count the shared part once |
| Your own claim returns | Your government's briefing comes back as a "foreign report" | Check what you or your partners released earlier |
| Source speaks outside its field | A good shipping source comments on leaders' plans | Ask whether it could have observed this; lower the content grade if not |
| Independent items conflict | Averaging them hides the dispute | Report both and say what each observed |
| Claim fits no grade neatly | For example, logical but contradicted | Choose the cautious number and state why |
| Deadline arrives first | Untraced items get treated as confirmed | Say tracing is incomplete |

Wording is only a clue. Identical odd details suggest a shared origin, but different wording does not prove independence.

The grades also have limits. "B2" is not a percentage, and it does not tell you what an actor will do.

#### A real case: many reports, thin support

Before the 2003 Iraq war, US agencies judged that Iraq had mobile facilities for making biological weapons. A foreign partner service questioned an informant nicknamed Curveball but denied the US direct access to him. Almost 100 US reports on those facilities followed between January 2000 and September 2001. The formal joint assessment cited multiple sources, yet the bulk came from Curveball, while two others contributed a single report each. This made the support look wider than it was. A later presidential commission concluded that he had made his account up. [govinfo](https://www.govinfo.gov/content/pkg/GPO-WMD/pdf/GPO-WMD-1-6.pdf)

A second failure concerned another informant, supplied through an Iraqi exile group. He was formally flagged as a fabricator in May 2002, but his reporting was not withdrawn. It still reached the October 2002 assessment and the US Secretary of State's February 2003 speech at the UN. [govinfo](https://www.govinfo.gov/content/pkg/GPO-WMD/pdf/GPO-WMD-1-6.pdf)

Two lessons follow. A hundred reports from one person are still one origin. This is a close relative of circular reporting: repetition, without the information looping through different relays. Also, a downgrade must travel with every copy of the information.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Marn is under sanctions and borders the Selu Channel, a chokepoint for oil. Grade the items, trace the origins and write a two-sentence finding.
>
> 1. A shipping manager (usually accurate) says his captain saw Marn navy boats turn back one tanker on Tuesday.
> 2. A newspaper (usually accurate), citing that manager, reports that the navy is turning tankers back.
> 3. A new online account posts "Marn has closed the channel," with a photo that turns out to be two years old.
> 4. Ship-tracking data (long, accurate record) shows that tanker reversing on Tuesday, while other tankers passed normally.
> 5. You watch Marn's spokesman say on live television, "We will close the channel if sanctions continue."

> [!check]- Answer & Why
>
| Item | Grade | Why |
| --- | --- | --- |
| 4: the tanker reversed | **A1** | The captain's account supports it independently |
| 1: navy boats turned it back | **B2** | Logical and consistent, but only the captain reports the navy |
| 2: the navy is turning tankers back | **B2 at most, for one tanker only** | Same origin as item 1; the plural claim goes further than the captain saw |
| 3: the channel is closed | **F5** | The source is unknown, the photo is old, and passing tankers contradict the claim |
| 5: the threat was made | Observed by you | You know it was said, not that it will be carried out |
>
> **Finding:** *One tanker reversed on Tuesday, and a single observer attributes this to Marn's navy; the channel was not closed. Marn has publicly threatened closure, but the dossier does not show that it has decided to carry it out.*
>
> **Why it matters:** Confirmation applies claim by claim. Tracking data confirms the reversal but says nothing about its cause. Stopping a single tanker could be a gray-zone step, but that is an inference to examine. The public threat may create an audience cost for Marn, which still does not prove it will act.

> [!question] Transfer: a multilateral body  
> Two member states of a regional organization dispute a ceasefire. The organization's mission reports that Member North's artillery moved into a banned zone. Member South's government says the same, and so does a newspaper. A commentator writes: "Three sources, including a neutral body, confirm it." You find that all three rely on one satellite image, supplied by Member South. The mission did not observe the site itself. How do you revise the claim, and what would count as confirmation?

> [!check]- Answer & Why  
> There is **one origin**: the image supplied by Member South, a party to the dispute. The mission is acting as a relay here, so its institutional name does not add an independent observation. Revise to: *"A single image supplied by Member South appears to show artillery in the banned zone; we have no independent confirmation."*
>
> The image is not therefore false. Check its date and location, and seek a separate route to the same fact, such as the mission's own patrol or imagery collected by someone else. A multilateral body's access to information can depend on what its members provide, so ask this of its reports too.

### Retention Anchors

**Decision triggers**

- "Confirmed by several sources": trace each one to its origin.
- "A highly reliable source says": ask what it observed and what it inferred.
- "Officials," "diplomats" or "sources say": ask where they learned it.

**Invariants**

- The letter grades the source. The number grades the claim.
- Count independent origins, not items.
- A relay can carry information, but it adds no new observation unless it checked for itself.

**Common traps**

| Trap | Correction |
| --- | --- |
| "A reliable source cannot be wrong" | Good history lowers the chance of error without removing it |
| "Matching reports prove confirmation" | Copies match precisely because they share an origin |
| "F means false" | F means the source's reliability cannot be judged |
| "Confirming one detail confirms the story" | Grade each claim separately |
