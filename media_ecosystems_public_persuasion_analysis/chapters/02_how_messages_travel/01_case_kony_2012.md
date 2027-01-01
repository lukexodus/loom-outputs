## Case: Kony 2012

### Advance Organizer

**Where you are.** Chapter 1 asked how media makers earn or lose money. In *LittleThings and the Feed That Moved*, a publisher depended on an audience it reached through a platform it did not control. This chapter asks a new question: how does one message travel from its maker to huge numbers of screens?

**What you already have.** A **network** is a set of nodes (here, accounts) joined by links (who can see whose posts), and a **hub** is a node with far more links than a typical one.

**The case.** In March 2012, a charity called Invisible Children released *Kony 2012*, a 30-minute **advocacy video** (a video made to push for a cause). It called for the capture of Joseph Kony, leader of a rebel group called the Lord's Resistance Army, which was known for abducting children and forcing them to fight.

**The problem this unit solves.** A giant view count looks like proof of a giant movement. You will learn to take that number apart by asking how the message spread and what people then did.

> [!question] Entry Prediction  
> The video passed about 100 million views in under a week. It asked supporters to cover their cities in posters on the night of April 20.
>
> 1. What mainly drove the views: (a) ordinary viewers stumbling on it and passing it friend to friend, or (b) an existing group of supporters plus a few very large accounts?
> 2. Would the April 20 turnout be roughly in proportion to the online excitement, or far smaller?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why  
> **(b), and far smaller.** Friend-to-friend sharing did happen, but it started from a supporter base built beforehand and got a large push from celebrity accounts. Turnout is a different count from views. Watching or clicking costs seconds, while going out at night with posters costs an evening and some nerve.

### Concrete-to-Abstract Model

#### Step 1: The concrete story

A **view** is one counted play. It is not one person, and it does not mean the whole 30 minutes was watched. Kony 2012 reached a combined 100 million views in six days. [blog.witness.org](https://blog.witness.org/2012/03/kony-2012-juggling-advocacy-audience-and-agency-when-using-video4change/)

The group did not start from zero. It had toured its earlier films, and its director put the total audience for those screenings at five million. When researchers at a firm called SocialFlow traced early Twitter activity, they found dense clusters in Dayton, Ohio, and Birmingham, Alabama, two tour stops. [grandfatherclocksblog](https://grandfatherclocksblog.com/kony-2012-10-years-later/)

The group also gave supporters a target list of 20 celebrities and other culture figures, plus 12 policy makers. Its website let them message those celebrities with a single button. [kas](https://www.kas.de/en/web/medien-afrika/laenderberichte/detail/-/content/kony-2012-taking-a-closer-look-at-the-social-media-sensation)[seechangeinstitute](https://seechangeinstitute.com/wp-content/uploads/2019/04/Kony_2012_and_the_Mediatization_of_Child.pdf)

Then a very large account joined. Oprah Winfrey began tweeting about the film on March 6, to 9.6 million followers. By the group's own figures, the video had about 66,000 views on its first day and more than 9 million the next. Other celebrities followed, and by March 8 it was on all three US evening network newscasts. [The Viral Kony 2012 Video +2](https://www.pewresearch.org/?p=95174)

#### Step 2: The picture

```mermaid
flowchart TD
    M["Maker: Invisible Children"] -->|"Seeding: asks its base to share"| S["Supporters in many towns"]
    S -->|"post to own followers"| F["Friends and followers"]
    S -->|"one-button messages"| H["Celebrity hubs"]
    H -->|"Hub amplification: one post, millions of followers"| L["Very large audience"]
    F --> V["View count climbs"]
    L --> V
    V --> N["News coverage"]
    N --> V
    V -.->|"Separate step, weeks later"| A["April 20 street action: far smaller"]
```

The two-way path between views and news is a **reinforcing loop**: more views made a bigger story, and a bigger story sent more people to watch.

#### Step 3: The three new ideas

| Idea | Plain meaning | In Kony 2012 |
| --- | --- | --- |
| **Seeding** | Deliberately placing a message with chosen starting nodes, so it begins in many places at once | Existing supporters were asked to share it |
| **Hub amplification** | A hub passes the message on, putting it in front of a huge number of nodes in one step | Celebrities posted about it |
| **Views-to-action gap** | The distance between how many views a message collects and how many people do what it asks | Huge view count, thin street turnout |

#### Step 4: Why would anyone pass it on?

Seeding and hubs describe the route. **Incentives** explain why each stop on the route might cooperate. These motives are reasonable readings of the case, not measured facts. [Inference]

| Who | Likely gain from passing it on | Cost of doing so |
| --- | --- | --- |
| Supporters | Helping a cause, belonging to a group | A few taps |
| Celebrities | Looking caring, answering many fan requests | One post |
| News outlets | A story people already want | A segment or article |
| Platforms | More attention to sell as ad inventory | Carrying the traffic |

**The rule to carry forward:** how fast a message spreads depends on where it starts and who passes it on. What people do afterward is a separate count, which you must measure separately.

### Worked → Faded Practice + Misconception Repair

#### Worked example: taking Kony 2012 apart

**Step 1. Find the seeds.** Supporters from earlier tours and clubs.  
*Why:* a message posted by thousands of connected people on day one does not depend on a stranger happening to find it.

**Step 2. Size a hub.** Suppose an ordinary account has 200 followers (an assumed round number). Oprah's 9.6 million followers then equal

$$
9{,}600{,}000 \div 200 = 48{,}000 \text{ ordinary accounts}
$$

*Why:* this shows what one hub is worth. It is **possible reach**, not actual views, because not every follower sees a post, and followers of different accounts overlap.

**Step 3. Check the timing, then doubt it.** Views went from about 66,000 to over 9 million, more than 130 times as many.  
*Why doubt it:* the **counterfactual** is what day two would have looked like without Oprah. Supporters were still posting and other accounts were joining, so these are **confounders**. The timing fits a large hub effect but cannot tell us its exact size.

**Step 4. Measure the gap using matching groups.** In Sydney, about 25 people showed up out of 18,700 who had signed up on Facebook. [knowyourmeme](https://knowyourmeme.com/memes/events/kony-2012)

$$
25 \div 18{,}700 \approx 0.0013 \approx 1.3 \text{ per thousand}
$$

In Vancouver, 17 showed up against more than 21,000 who clicked "join", under 1 per thousand. [karenklee](https://karenklee.com/2012/04/)

*Why these groups:* the people who signed up in a city are the ones you would expect at that city's event. Dividing 17 by 100 million worldwide views would mix a local count with a global one.

*Limit:* these are press and local counts from particular cities, not a worldwide rate. Some other places put up more posters.

#### Faded example: you finish it

An invented group, Harbor Watch, asks 400 volunteers to post its cleanup video on the same morning. Each has about 150 followers. A local radio host with 90,000 followers then reposts it. The video gets 250,000 views, 5,000 people sign up online, and 60 come to the cleanup.

**Step 1 (done).** Seeds: the 400 volunteers, with a possible reach of $400 \times 150 = 60{,}000$.

**Step 2 (done).** Hub: the radio host.

> [!question] Your turn  
> **Step 3.** How many volunteers' worth of followers does the host have?  
> **Step 4.** What is the turnout per thousand sign-ups? Why not use views as the bottom number?

> [!check]- Answer & Why  
> **Step 3:** $90{,}000 \div 150 = 600$ volunteers. One hub has more possible reach than all 400 seeds together. That does not make the seeds useless, since they may be how the host heard about the video.
>
> **Step 4:** $60 \div 5{,}000 = 0.012$, or **12 per thousand**. Sign-ups are people who said they would come. Views count plays, which can include repeats, short glimpses and people who live far from the harbor.

#### Misconception repair

**Tempting idea:** "Viral videos spread mostly friend to friend among ordinary viewers. A great video simply catches on."

**What the case shows:** friend-to-friend sharing was part of it, but that story leaves out two engines. The first was a supporter base assembled over earlier years. The second was a planned effort to pull in very large accounts. The group had reportedly aimed for only 500,000 views during 2012, so planning a route did not mean it could predict or control the result. [blog.witness.org](https://blog.witness.org/2012/03/kony-2012-juggling-advocacy-audience-and-agency-when-using-video4change/)

**Do not overcorrect.** "One celebrity did it all" is also too simple. These sources do not show what share of the views came through each route.

**Better habit:** when you see "it just went viral," ask two questions. *Who had it first? Which big accounts passed it on, and when?*

#### Why was the street turnout so thin?

Cheap viewing and costly action are one explanation, but not the only one. Between launch and April 20, critics argued that the video exaggerated the threat, and its director had a public breakdown. There was also a **delay** of more than six weeks, long enough for attention to move on. [knowyourmeme](https://knowyourmeme.com/memes/events/kony-2012)

With no comparison group, we cannot say how much each factor mattered. Nor does a thin turnout mean nothing happened: the campaign is also linked to a US Senate resolution. The gap applies to **one named action**, so always say which one. [wikiwand](https://www.wikiwand.com/en/articles/Kony_2012)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain to a friend why Kony 2012 spread so fast and why that did not guarantee a crowd on April 20. Use **seeding**, **hub amplification** and **views-to-action gap**.

> [!check]- Answer & Why  
> A strong answer: *Invisible Children seeded the video through supporters it had already built up, so it started in many places at once. Those supporters pushed it toward celebrity hubs, whose posts put it before millions in one step, and news coverage added more viewers. A view takes far less effort than a night of postering, so there was a views-to-action gap. Backlash and the weeks of delay may have widened it.*
>
> **Why this works:** it gives a route for the spread, treats turnout as a separate count and does not claim a single proven reason for the gap.

> [!question] 2. Apply it to a new case  
> The foreign ministry of an invented country, Veloria, releases a video asking people abroad to sign a petition backing its position in a border dispute. Its embassies ask 2,000 former exchange students to post it on launch day. Two athletes with 4 million followers each repost it. It gets 12 million views and 30,000 signatures. A spokesperson says, "We persuaded 12 million people."
>
> (a) Name the seeds and the hubs. (b) Calculate signatures per thousand views. (c) What is wrong with the claim? (d) How could the ministry test whether asking alumni to post raises signatures?

> [!check]- Answer & Why  
> **(a)** Seeds: the former exchange students. Hubs: the two athletes. The embassies organized the seeding, and the ministry is the maker and presumably the funder.
>
> **(b)** $30{,}000 \div 12{,}000{,}000 = 0.0025$, or **2.5 per thousand views**.
>
> **(c)** Views are not people, and watching is not agreeing. Even the 30,000 signatures do not show how many signers were persuaded, because some may have supported Veloria already. Signatures per view is also only a rough rate, since one person can watch twice or sign without watching.
>
> **(d)** Use **random assignment**: split the alumni into two groups by chance, ask only one group to post, and give each group its own petition link. Compare signatures through each link per alumnus. Chance assignment makes other differences between the groups less likely to explain the result. Alumni may still see each other's posts, which would blur the comparison.

### Retention Anchors

**Core primitives**

- **Seeding:** choosing where a message starts.
- **Hub amplification:** one well-connected node puts it before very many others.
- **Views-to-action gap:** views are far more numerous than the people who do the requested thing.

**Causal edges**

- Existing supporters → a fast start in many places.
- Supporters' requests → celebrity hubs → a much larger audience.
- More views ↔ more news coverage (reinforcing loop).
- A large view count ⇏ a large turnout (the arrow is crossed out because one does not guarantee the other).

**Boundary conditions**

- Seeds and hubs can raise possible reach, but they do not guarantee spread.
- Follower counts are not viewer counts.
- Timing alone does not prove a hub caused a jump.
- Compare actions with a matching group, and name the action.
- One case cannot tell you how often campaigns like this succeed. That needs a **base rate** from many campaigns, including the ones that went nowhere.
