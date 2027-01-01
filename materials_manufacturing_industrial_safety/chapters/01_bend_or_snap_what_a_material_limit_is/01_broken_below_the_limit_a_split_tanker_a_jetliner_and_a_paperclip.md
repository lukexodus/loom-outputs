## Broken Below the Limit: A Split Tanker, a Jetliner and a Paperclip

### Advance Organizer

This course is about judging failures you have never seen: a snapped part, a manufacturing choice, an accident report. The first job is to **sort** a breakage before trying to explain it.

In this unit you sort any breakage with two questions:

1. Was the part asked to carry more than it was meant to?
2. Did it give a warning before it broke?

You will not yet be able to explain *why* every part broke. Knowing exactly what is still unexplained is part of the skill. Here, "broke" means cracked through or came apart.

> [!question] Entry Prediction  
> A brand-new steel tanker is tied up at its dock in calm water. No storm, no collision. With a loud bang, it splits nearly in half.
>
> Which do you bet on? Write down your choice and one reason.
>
> - **A.** Something pushed on it harder than it was built to take.
> - **B.** The push was within what it was built for, and something else was wrong.
> - **C.** This cannot happen to a ship in calm water.

> [!check]- Answer & Why  
> **B.** This happened to the tanker *Schenectady* in 1943. Waves at sea would have asked far more of the hull than a quiet dock did.
>
> If you chose A, you used a very natural rule: "it broke, so it was overloaded." This unit shows where that rule fails.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Three concrete breakages

**The tanker.** On 16 January 1943, the *Schenectady* had just finished its trial runs and was back at its dock in Portland, Oregon. On a cold night, its deck and sides cracked open. Later investigation pointed to a combination of causes: flaws in the welding (joining steel by melting the edges together), a sharp corner in the structure, and a steel that cracked much more readily in the cold.

**The jetliner.** A high-flying passenger cabin is **pressurised**: air is pumped in, so it pushes outward on the metal skin. Designers of the de Havilland Comet aimed for a cabin that could survive about 2.5 times its normal pressure. On 10 January 1954, a Comet broke apart in flight near the island of Elba, killing all 35 people aboard. It had made about 1,290 pressurised flights. Investigators concluded that a crack had grown in the cabin skin with repeated pressurising until the cabin burst at ordinary pressure.

**The paperclip.** Open one out and bend the same spot back and forth until it parts. It survives the first bend, and then breaks after some number of repeats. (The broken ends are sharp, so bend it away from your eyes.)

> [!question] Predict before reading on  
> A paperclip survives one bend and breaks on a later, identical one. Is that a breakage under a load *smaller than the clip was meant for*?

> [!check]- Answer & Why  
> **No.** A paperclip is meant to flex gently around a few sheets and spring back. Forcing it fully back and forth asks far more than that.
>
> What it does show is something different: **a load that a part survives once can still break it when repeated.** "Didn't break the first time" and "within what it was built for" are two separate claims.

#### Step 2: Two terms, then a picture

**Design load:** the largest load a part is *meant* to carry in use. A load may be a force in newtons or a pressure.

The design load is normally *not* the breaking load. Designers aim for parts that can carry more than the design load, leaving a margin. (Some engineering rulebooks use "design load" with a margin already multiplied in, so check what a report means.)

**Failure below the design load:** the part breaks while carrying its design load or less.

The sketch below tracks two different things over time: what the part is being **asked** to carry, and what this particular part **can** carry that day.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" aria-label="Two schematic graphs of load over time. On the left, the actual load rises past the design load until it meets what the part can carry. On the right, repeated loads stay under the design load while what the part can carry falls until the two meet." style="max-width:100%;font-family:sans-serif">  
<rect width="640" height="310" fill="`#ffffff`" />  
<text x="320" y="20" font-size="14" text-anchor="middle" fill="`#111827`">Two routes to a break (svg_diagram)</text>  
<text x="165" y="45" font-size="13" text-anchor="middle" fill="`#111827`">Overload</text>  
<text x="485" y="45" font-size="13" text-anchor="middle" fill="`#111827`">Below the design load</text>  
<path d="M30 55 V230 H300 M350 55 V230 H620" stroke="`#6b7280`" stroke-width="1.5" fill="none" />  
<path d="M30 120 H300 M350 120 H620" stroke="`#b45309`" stroke-width="2" stroke-dasharray="7 5" fill="none" />  
<path d="M30 75 H240" stroke="`#111827`" stroke-width="3" fill="none" />  
<path d="M40 222 L240 75" stroke="`#1d4ed8`" stroke-width="3" fill="none" />  
<path d="M350 75 H400 C470 78 535 112 580 160" stroke="`#111827`" stroke-width="3" fill="none" />  
<path d="M360 222 L380 160 L400 222 L420 160 L440 222 L460 160 L480 222 L500 160 L520 222 L540 160 L560 222 L580 160" stroke="`#1d4ed8`" stroke-width="2.5" fill="none" />  
<text x="240" y="82" font-size="24" text-anchor="middle" fill="`#b91c1c`">✖</text>  
<text x="580" y="168" font-size="24" text-anchor="middle" fill="`#b91c1c`">✖</text>  
<text x="165" y="247" font-size="12" text-anchor="middle" fill="`#374151`">time →</text>  
<text x="485" y="247" font-size="12" text-anchor="middle" fill="`#374151`">time (repeats) →</text>  
<path d="M40 280 H75" stroke="`#111827`" stroke-width="3" />  
<text x="82" y="284" font-size="12" fill="`#111827`">can carry today</text>  
<path d="M235 280 H270" stroke="`#b45309`" stroke-width="2" stroke-dasharray="7 5" />  
<text x="277" y="284" font-size="12" fill="`#111827`">design load</text>  
<path d="M420 280 H455" stroke="`#1d4ed8`" stroke-width="3" />  
<text x="462" y="284" font-size="12" fill="`#111827`">actual load</text>  
</svg>

In the right-hand picture, the loads never get bigger. **The part gets weaker** until an ordinary load is enough. The black line could also start low (a flaw from the first day) or drop suddenly (a cold night).

#### Step 3: The abstract rule

Call the load right now $F_{\text{now}}$, what this part can carry today $F_{\text{today}}$, and the design load $F_{\text{design}}$.

A part breaks when

$$
F_{\text{now}} > F_{\text{today}}
$$

Breaking therefore tells you the load beat **today's part**. It does not tell you the load beat the **design**. If $F_{\text{now}} \le F_{\text{design}}$ and the part still broke, then

$$
F_{\text{today}} < F_{\text{now}} \le F_{\text{design}}
$$

So the part could not do what it was meant to do. That is the thing you must explain.

#### Step 4: The second sort, warning or no warning

- A **warning-giving** (announced) failure shows a sign that **changes as the break approaches** and appears **early enough to act**. Examples are growing sag, spreading fraying, or a lengthening crack.
- A **sudden** failure breaks with no such sign noticed in time.

The danger of a sudden break is that stored energy or pressure can be released before anyone can step back, unload the part or shut it down.

```mermaid
flowchart TD
    A["A part broke"] --> B{"Load at the break,<br/>compared with design load?"}
    B -->|"Above"| C["Overload"]
    B -->|"At or below"| D["Failure below design load"]
    B -->|"Not reported"| E["Load sort unknown"]
    C --> F{"Changing sign,<br/>early enough to act?"}
    D --> F
    E --> F
    F -->|"Yes"| G["Announced"]
    F -->|"No"| H["Sudden"]
    F -->|"Not reported"| I["Warning unknown"]
    G --> J["State what is still unexplained"]
    H --> J
    I --> J
```

---

### First-Principles Mechanism & Misconceptions

#### Why the two questions are separate

The **load question** is about a comparison of sizes: what was asked against what was meant. The **warning question** is about what happens over time: whether the approach to breaking shows. Knowing one answer does not give you the other, so all four combinations exist.

A design load is a promise with conditions attached. It assumes a part made as intended, used as intended, in the expected surroundings. A failure below it points you to check those conditions:

| What to check | Question to ask |
| --- | --- |
| The part as made | Was there a flaw from the start? |
| Surroundings | Was it unusually cold, hot or corrosive (eating away the material)? |
| History | Had it been loaded over and over, or damaged earlier? |
| The design itself | Did the designer's calculation or test miss something? |

These are **leads, not conclusions**. A report has to supply evidence before you pick one.

#### Boundary conditions

- **Find the load that was really on the part.** A weight hanging still pulls with about $9.8$ N per kilogram. A jerk or a drop can pull much harder than that.
- **Above the design load does not mean instant breaking.** The margin may hold it for a while, or for good.
- **A sign that never changes is not a warning.** A paperclip looks bent on the first repeat and on the tenth, so the bend does not tell you the end is near.
- **Hidden is different from absent.** The Comet's crew got no warning, so for them it was sudden. A crack that was growing might still be found by a close enough inspection.

#### Misconception: "If it broke, it must have been loaded past what it was built for"

> [!question] Predict → then check  
> A report says: "The cabin burst in flight. Therefore the pressure inside must have exceeded what the cabin was designed for." Is the "therefore" justified?

> [!check]- Answer & Why  
> **Predict:** The tempting answer is yes, because strong things should not break under gentle loads.
>
> **Refute:** The Comet cabins were meant to withstand far more than normal pressure, yet investigators found that a cabin had burst at normal pressure. The load did not rise. The cabin's ability to hold it had fallen.
>
> **Repair:** "It broke" proves only $F_{\text{now}} > F_{\text{today}}$. To claim overload, you need separate evidence that $F_{\text{now}} > F_{\text{design}}$.
>
> **Why it matters:** If you wrongly blame overload, the fix is "don't load it so much". The weakened part stays in service and can break again under an allowed load.

---

### Contrasting Cases

#### All four combinations

|  | **Announced** | **Sudden** |
| --- | --- | --- |
| **Overload** | A shelf stacked past its limit sags more each day, then collapses | A stick of chalk is stepped on and snaps |
| **Below design load** | A bag strap frays thread by thread, then parts under its usual books | The tanker; the jetliner |

**Non-example.** You use a broom handle to lever up a heavy rock, and it snaps. Your push may have felt ordinary, but the handle was meant for sweeping. The lever use asked far more of it, so this is **not** a failure below the design load.

#### What each opening puzzle leaves open

| Case | Load sort | Warning sort | Still unexplained |
| --- | --- | --- | --- |
| Tanker | Below design load | Sudden | Why could cold and a bad spot let a crack run across so much of a ship? |
| Jetliner | Below design load | Sudden to those aboard | How can a load survived once become deadly after many repeats? |
| Paperclip | Overload (beyond intended use) | Usually little clear warning | What changes inside the wire with each bend? |

#### Worked example: a lifting strap

> **Report:** A strap with a design load of 5,000 N parted while slowly lifting a 400 kg crate. A worker had noticed broken fibres a few days earlier, and more of them the next day.

1. **Put both loads in the same unit.** $400 \times 9.8 = 3{,}920$ N. *Why:* kilograms cannot be compared directly with a design load in newtons.
2. **Check for extra force.** The lift was slow, so the pull was close to the weight. *Why:* a jerk could have pushed the real load much higher.
3. **Compare.** $3{,}920 < 5{,}000$, so this is a **failure below the design load**. *Why:* the strap was meant to manage this lift.
4. **Look for a changing sign with time to act.** The broken fibres increased over days, so the failure was **announced**. *Why:* the warning existed even though it was not acted on.
5. **State the gap.** We do not know what damaged the fibres, or how much load the damaged strap could still carry.

#### Faded example: your turn

> [!question] A warehouse shelf  
> A shelf has a design load of 2,000 N. Workers put 30 boxes of 9 kg each on it. Over a week it sagged visibly more each day, then collapsed.
>
> 1. Total force = ______
> 2. Load sort = ______ because ______
> 3. Warning sort = ______ because ______
> 4. Still unexplained: ______

> [!check]- Answer & Why
>
> 1. $30 \times 9 = 270$ kg, and $270 \times 9.8 = 2{,}646$ N.
> 2. **Overload**, because $2{,}646 > 2{,}000$. The boxes rest still, so their weight is the load.
> 3. **Announced**, because the sag grew over days, leaving time to unload.
> 4. Why did it hold for a week before giving way? The margin explains why it need not break at once, but not what was slowly changing.

---

### Exit Check (Unassisted Production)

Answer each one from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain how a part can break under a load smaller than its design load. Give two different ways this can come about.

> [!check]- Answer & Why  
> A part breaks when the load exceeds what **that part can carry at that time**. This can fall below the design load.
>
> Any two of these work: a flaw from manufacture, damage, repeated loading, unexpected surroundings such as cold or corrosion, or a mistake in the design itself.
>
> A full answer separates what the part was *meant* to carry from what it *could* carry.

> [!question] 2. Discrimination  
> Sort each report on both questions.
>
> - **a.** A tow rope with a design load of 8,000 N snapped during a pull measured at 12,000 N. People watching closely saw no change beforehand.
> - **b.** A balcony rail meant to take a 1,000 N lean gave way under a lean of about 300 N. It had been getting looser and creakier for a month.
> - **c.** A bicycle pedal arm snapped during a gentle flat-road ride. The rider had noticed nothing.
> - **d.** A bracket was found broken on Monday morning.

> [!check]- Answer & Why
>
> - **a. Overload, sudden.** The measured pull exceeds the design load, and no sign appeared.
> - **b. Below design load, announced.** The load was small, and the worsening looseness gave time to act.
> - **c. Below design load, sudden.** This assumes a gentle ride is within what a pedal arm is meant for, which is reasonable. "Noticed nothing" does not prove there was no crack to find.
> - **d. Neither can be sorted.** No load and no history are given. "Broken" alone is not evidence of overload.

> [!question] 3. Novel transfer  
> A compressed-air tank is designed for a gauge pressure of 10 units. It burst while the gauge read 7. No one saw anything unusual beforehand. The draft report says: "The operator must have overfilled it."
>
> Judge that conclusion. Sort the failure, and say what you would check.

> [!check]- Answer & Why  
> **The conclusion is not supported.** If the reading is right, this was a **sudden failure below the design load**.
>
> First check that the gauge was accurate, since a faulty gauge would undo the comparison. Then look for flaws, rust inside the tank, earlier damage, the number of times it had been filled and emptied, and possible design errors.
>
> What remains unexplained is why this tank could no longer hold a pressure below its design value. Blaming overfilling could leave similar weakened tanks in service.

> [!question] 4. Spiral link: load per area  
> A strap has 30 mm² of sound cross-section (the cut face you would see if you sliced across it). Its design load is 900 N. Wear reduces the sound area to 10 mm², and the strap is then loaded with 600 N.
>
> Find the load per area for (i) the sound strap at its design load and (ii) the worn strap at 600 N. What does this show?

> [!check]- Answer & Why  
> (i) $900 / 30 = 30$ N/mm² $= 30$ MPa.
>
> (ii) $600 / 10 = 60$ MPa.
>
> The worn strap carries **less total force** than the design load, but **twice the load per area** the sound strap was meant to see. This is one concrete way a part can be in danger below its design load. It uses the idea from "Why a Stiletto Dents the Floor": less area under the same force means more load on each square millimetre.

---

### Retention Anchors

**Primitives**

- **Design load:** the largest load a part is meant to carry in use.
- **Failure below the design load:** a break at or under that load.
- **Announced vs. sudden:** whether a changing sign appeared early enough to act.

**Causal edges**

- Load now exceeds what the part can carry today → it breaks.
- Flaws, damage, repeats or harsh surroundings → the part may carry less than intended.
- No usable warning → no chance to unload or get clear.

**Misconception refuted**

- ~~"It broke, so it was overloaded."~~ Breaking shows the load beat **that part on that day**. Overload needs its own evidence.

**The three-line habit:** compare the loads, look for a warning, then state what you still cannot explain.

**Next:** *Pulling a Bar* starts building the measurements that let you compare how parts of different sizes and materials respond to loads.
