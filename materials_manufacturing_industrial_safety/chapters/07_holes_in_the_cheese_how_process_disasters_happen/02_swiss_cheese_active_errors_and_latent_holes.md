## Swiss Cheese: Active Errors and Latent Holes

**Refresher:** at Bhopal in December 1984, water got into a tank of methyl isocyanate (MIC, a highly toxic liquid), a runaway reaction followed, and safeguards that could have limited the gas release were switched off, out of service or too weak for the job.

### Advance Organizer

You can already explain how a *part* fails: a crack grows, a wall corrodes thin, a steel turns brittle. This chapter asks how a whole *plant* fails when it has several safeguards meant to stop exactly that.

The problem this unit solves is that accident reports are often tempted to stop at "operator error". You need a way to sort all the causes, including the quiet ones that were in place long before the bad day. Next comes Piper Alpha, where you will use this lens on an offshore oil and gas platform.

> [!question] Entry Prediction  
> A fire starts at a tank of solvent (a liquid used to dissolve things, here one that gives off flammable vapor). The report says: "Caused by the operator leaving a filling job unattended."
>
> You replace him with your most careful worker and change nothing else. **Is the plant now safe from this fire?** Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** Leaving the job was only one of several things that had to be true at once. The others are still there, waiting for the next interruption, illness or honest mistake. If you answered yes because careful people do not walk away, keep that reason in mind as you read on.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one night at the solvent tank

At 2 a.m. an operator starts pumping solvent into a storage tank. He is the only person on shift, because last year the night crew was cut from two to one. A problem elsewhere calls him away. He has left filling jobs like this before, and the high-level alarm always called him back.

Tonight the alarm's float (the part that rises with the liquid and triggers the alarm) is stuck. It has been stuck for three weeks, and the repair keeps being put off.

The tank overflows. It sits inside a **bund**, a low wall built to hold spills, but months ago someone cut a hole through that wall for a pipe and never sealed it. Solvent runs out through the gap to a pump whose ordinary electric motor can spark. The site should have had a motor built so that it cannot ignite vapor, but the cheaper one was bought years ago.

Fuel, air and a spark complete the fire triangle.

#### Representational: slices with holes

Picture each safeguard as a slice of Swiss cheese standing between the hazard and the harm. A hole is any way that safeguard fails to do its job.

<!-- tapestry-visual:start id=ch07.it02.v1 -->
![Four separated slices of holed cheese between a tank and a worker. One arrow passes through aligned holes in all four slices, while another is stopped by a solid part of the third slice. Some holes are shown shifting and changing size.](Attachments/ch07_it02_v1.jpg)
*The hazard gets through only where every slice has a hole on the same path at the same moment.*
<!-- tapestry-visual:end id=ch07.it02.v1 -->

**How the picture maps:** the tank side is the **hazard**, each slice is a **barrier (safeguard)**, each hole is a weakness in it, and the arrow that gets all the way through is the accident. This picture is the **Swiss cheese model**, developed by the psychologist James Reason from around 1990.

**Where the analogy breaks:** you can see holes in cheese, but you usually cannot see them in a safeguard. The drawing is also a frozen instant, while real holes open, close and change size. And real safeguards do not always act in a neat left-to-right order.

#### Worked example: sorting the causes

Reason split the things that make holes into two kinds.

- An **active failure** is an unsafe act by someone in direct contact with the system, such as a slip, a forgotten step or a rule broken. Its effect is felt almost at once.
- A **latent condition** is a weakness built in, or allowed to develop, earlier. It can come from design, purchasing, staffing, building or repair decisions, and it lies quiet until circumstances expose it.

**Step 1. Name the hazard and the harm.** Flammable solvent; fire. *Why first:* you cannot identify a safeguard until you know what it guards against.

**Step 2. List the slices.** Operator watching, level alarm, bund, spark-proof motor. *Why:* every hole must belong to some safeguard.

**Step 3. For each hole, ask "was it already there before tonight's events began?"** *Why:* timing separates a waiting weakness from a front-line act.

| Slice | Hole | When it opened | Sort |
| --- | --- | --- | --- |
| Operator watching | Left the filling job | Tonight | Active failure |
| Level alarm | Float stuck, repair delayed | 3 weeks ago | Latent condition |
| Bund wall | Unsealed pipe hole | Months ago | Latent condition |
| Motor | Can ignite vapor | Years ago | Latent condition |

**Step 4. Check the alignment.** All four holes were open together at 2 a.m. *Why it matters:* any three of them, without the fourth, would not have produced this fire.

**Step 5. Close one hole in your head.** A working alarm brings him back. A sealed bund keeps the liquid away from the motor. A spark-proof motor gives no ignition. *Why:* this tests whether each item really lay on the path. In this story, each did.

#### The holes move in time

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" role="img" aria-label="Timeline of open holes. The motor, bund and alarm holes stay open for long periods. The operator is away only briefly, several times. Fire occurs at the first absence after all the other holes are open.">  
 <title>When each hole was open (svg_diagram)</title>  
 <rect x="0" y="0" width="640" height="260" fill="`#ffffff`" />  
 <g font-family="sans-serif" font-size="13" fill="`#1a1a1a`">  
 <text x="12" y="20" font-weight="bold">When each hole was open (svg_diagram)</text>  
 <text x="12" y="70">Motor can spark</text>  
 <text x="12" y="108">Bund wall gap</text>  
 <text x="12" y="146">Alarm stuck</text>  
 <text x="12" y="184">Operator away</text>  
 <rect x="160" y="57" width="370" height="18" fill="`#d99a1e`" />  
 <rect x="250" y="95" width="280" height="18" fill="`#d99a1e`" />  
 <rect x="440" y="133" width="90" height="18" fill="`#d99a1e`" />  
 <rect x="210" y="171" width="10" height="18" fill="`#2b6cb0`" />  
 <rect x="295" y="171" width="10" height="18" fill="`#2b6cb0`" />  
 <rect x="375" y="171" width="10" height="18" fill="`#2b6cb0`" />  
 <rect x="515" y="171" width="10" height="18" fill="`#2b6cb0`" />  
 <line x1="520" y1="45" x2="520" y2="200" stroke="`#b00020`" stroke-width="2" stroke-dasharray="6 4" />  
 <text x="520" y="40" text-anchor="middle" fill="`#b00020`">All open: fire</text>  
 <line x1="160" y1="212" x2="600" y2="212" stroke="`#1a1a1a`" stroke-width="1.5" />  
 <path d="M600 207 L612 212 L600 217 Z" />  
 <text x="380" y="230" text-anchor="middle">Time (not to scale)</text>  
 <text x="12" y="252">Orange: latent condition. Blue: active failure. Earlier absences met a working alarm.</text>  
 </g>  
</svg>

#### Abstract: the invariant rule

> **Harm gets through only when the hazard is present and, at the same moment, every safeguard on the path has a hole.**

To read any incident report, ask of each cause:

1. **Which safeguard** did it put a hole in?
2. **Was it waiting** before the event (latent), or was it a front-line act with near-immediate effect (active)?
3. **What else had to be open** at the same time for it to matter?

#### Faded example: your turn

> [!question] A compressed-air tank bursts  
> A compressor fills a steel tank. An automatic switch stops the compressor at the set pressure. A relief valve (a spring-loaded valve that lets air out if pressure gets too high) backs it up. On the day of the burst, a worker had wired the switch to keep running to get more pressure.
>
| Slice | Hole | Sort |
| --- | --- | --- |
| Tank wall | Water left undrained corroded it thin over years | Latent condition |
| Relief valve | Rusted shut | ? |
| Automatic switch | Wired to keep running that morning | ? |
>
> Fill the two blanks. Then decide: if the worker had never touched the switch, would the tank be safe?

> [!check]- Answer & Why
>
> - **Relief valve: latent condition.** It seized long before that day and gave no sign, because nothing had asked it to open.
> - **Switch: active failure.** It was a front-line act whose effect followed almost at once.
> - **Not safe for long.** Leaving the switch alone closes *this* route, but the wall keeps thinning. Less metal means more stress at the same pressure, so eventually normal working pressure can be enough to burst it. A latent condition that keeps growing may need no front-line error at all.

### First-Principles Mechanism & Misconceptions

#### Why there are always holes

Safeguards are made of materials and run by people. Metal fatigues and corrodes, floats stick, people get tired or interrupted, and budgets force choices. No slice is perfectly solid, which is why systems use several.

#### Why latent holes hide

Many safeguards are needed only when something else has already gone wrong. On a quiet night, a dead alarm and a working alarm are both silent. The weakness produces no harm, so nothing draws attention to it.

#### Why the front-line person gets blamed

The active failure is recent, visible and attached to a name. Latent conditions are old and spread across many decisions. As you saw with *root cause vs. final trigger*, the last event in the chain is the easiest to find, not necessarily the most important.

Latent conditions can also **set up** the active failure:

```mermaid
flowchart LR
    A["Latent: night crew cut to one"] --> B["One person must cover two problems"]
    B --> C["Active: leaves filling job"]
    D["Latent: alarm repair put off"] --> E["Alarm stays silent"]
    C --> F["Overflow goes unnoticed"]
    E --> F
```

#### Misconception 1: "Accidents are caused by careless operators"

> [!question] Predict, then refute  
> The operator is dismissed. The alarm is still stuck and one person still works nights. What happens at the next urgent interruption during a filling job?

> [!check]- Answer & Why  
> **Predict:** the replacement faces the same choice between two problems, with the same silent alarm.
>
> **Refute:** carelessness cannot explain the stuck float, the open bund or the sparking motor. The operator made none of those holes.
>
> **Repair:** the act still counts, since it was a real hole. But ask what made it likely and what allowed it to matter. An active failure need not be careless at all; it can be a reasonable choice by someone with too little information or help. Fixing latent conditions also protects against slips you have not thought of yet.

#### Misconception 2: "The holes are fixed and visible, so a checklist finds them"

> [!question] Predict, then refute  
> On Monday an inspector ticks "alarm fitted", "bund present" and "operator trained". Can this fire still happen on Tuesday?

> [!check]- Answer & Why  
> **Yes.** "Alarm fitted" does not show that it will sound, and the float could stick an hour after the visit. "Bund present" can be true of a wall with a hole in it.
>
> **Repair:** a tick records the answer to one question at one moment. It cannot report a hole that opens later, or one the question never asked about. A completed checklist is therefore not proof that the hazard cannot get through.

#### Boundary conditions

- The model helps you organise causes. It does not tell you where the holes are or how likely they are to line up.
- If only one safeguard stands in the way, one hole is enough.
- Sort by **delay**, not job title. A front-line welder's hidden bad weld becomes a latent condition, because it waits.
- Several causes usually share responsibility. Do not force the report to pick one.

### Contrasting Cases

| Case | Front-line act | Waiting weakness | Harm got through? | What it teaches |
| --- | --- | --- | --- | --- |
| Wrong valve opened; working alarm sounds; operator closes it | Yes | None on this path | No | An error caught by a sound slice causes no accident |
| Solvent tank fire | Yes | Alarm, bund, motor | Yes | Active and latent holes lined up |
| Shaft with a sharp machined corner and a missing cover snaps in normal running, and a piece strikes a worker | None identified | Stress concentration, no cover | Yes | An accident can occur with no front-line error |
| **Non-example:** "The solvent was flammable" | Not an act | Not a hole | Not applicable | This is the **hazard** that the slices guard against |

The shaft case is your fatigue story seen from one level up: the sharp corner was built in, the crack grew quietly, and the final fracture was sudden. A designer can plant a similar latent condition by choosing a very high-strength steel for a wet, corroding location. Higher strength can bring lower toughness and greater susceptibility to hydrogen embrittlement, so "stronger" may leave a larger hole.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why can a latent condition exist for months without harm, then turn an ordinary slip into a disaster?

> [!check]- Answer & Why  
> Harm needs holes in every safeguard on the path at the same moment. While the other slices are sound, they stop the hazard, so the latent hole produces no signal. It does remove one layer of protection. When a slip then opens another, there may be nothing left in the way.

> [!question] 2. Discrimination  
> Label each as active failure, latent condition or neither:  
> (a) A designer specified a steel that turns brittle in winter for an outdoor bracket.  
> (b) A forklift driver strikes a gas pipe, which leaks at once.  
> (c) A welder left a lack-of-fusion flaw two years ago.  
> (d) The pipe carries flammable gas.

> [!check]- Answer & Why
>
> - **(a) Latent:** built into the design, waiting for cold weather and load.
> - **(b) Active:** a front-line act with immediate effect.
> - **(c) Latent:** a front-line worker made it, but it lay hidden. Delay decides.
> - **(d) Neither:** it is the hazard.

> [!question] 3. Novel transfer  
> A hoist hook breaks and a coil falls, injuring a colleague. The report blames the hoist operator for swinging the load.
>
> Facts: the load was within the hoist's rating. The hook had been replaced 18 months earlier with a harder, non-original one. The broken face shows beach marks (curved ridges left as a crack advances) over about half its area, with a rough zone over the rest. The monthly checklist asked only whether the hook was bent, and was ticked. Floor paint marking the keep-out area had worn away, and the colleague was standing inside that area.
>
> Name the failure mechanism, sort the causes, and judge the report.

> [!check]- Answer & Why  
> **Mechanism:** fatigue. Beach marks show stepwise crack growth over repeated lifts, and the rough zone is the sudden final fracture.
>
> **Latent conditions:** the growing crack, the replacement hook, a check that looked for bending but not cracking, and the worn floor marking.
>
> **Possible active failures:** the colleague standing under the load, and the swing, *if* it was harsher than normal handling.
>
> **Alignment:** a badly cracked hook was still in service, the check could not catch it, and a person was beneath it when it broke.
>
> **Judgment:** "the operator caused it" is not supported. The swing may have been the final trigger, but the crack was there before that lift.
>
> **Still needed:** the hook's hardness and composition against the original, examination at the fracture origin, and evidence about the swing. A harder steel is often less tough, but these facts do not yet show that the replacement caused the crack.

> [!question] 4. Spiral link: Bhopal  
> Sort these: (a) refrigeration for the MIC tank had been switched off; (b) the flare (a flame that burns off escaping gas) was out of service for pipe repair; (c) the water spray could not reach the height of the release. Why is "a worker let water in" an inadequate explanation?

> [!check]- Answer & Why  
> **All three are latent conditions**, because each existed before that night's release began.
>
> How water entered is disputed; a widely reported account is that it got in during pipe washing, while Union Carbide alleged sabotage. Either way, water entry explains how the reaction could start, not why the safeguards failed to limit what followed. The disaster depended on the trigger **and** the holes downstream of it.

### Retention Anchors

**Primitives**

- **Swiss cheese model:** safeguards are slices, weaknesses are holes, and harm gets through when the holes align.
- **Active failure:** a front-line unsafe act whose effect is felt almost at once.
- **Latent condition:** a weakness created earlier that waits to be exposed.

**Causal edges**

- Hazard + holes in every slice on the path → harm.
- Latent condition → fewer effective safeguards → an ordinary slip can get through.
- Latent condition → pressure on a person → active failure.

**Refuted**

- "The careless operator caused it": the operator's act is at most one part of the path, and it may not exist at all.
- "Holes are fixed and visible": they open, close, grow and often hide.
- "All boxes ticked means safe": a tick does not prove a slice is whole.
