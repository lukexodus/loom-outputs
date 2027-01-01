## Networks: Nodes, Links, and Hubs

### Advance Organizer

In March 2012 the charity Invisible Children released *Kony 2012*, a half-hour video about a Ugandan warlord. It passed 100 million views in 6 days. To explain a spread like that, you need to know who could pass the message to whom. [znetwork](https://znetwork.org/zmagazine/invisible-children-a-trojan-horse-for-the-religious-right-by-bill-berkowitz)

**Where this fits.** *Who's Who in a Media Story* gave you the roles: an outlet makes a message, a platform carries it and an audience receives it. This unit draws the **routes** between the people and accounts involved.

**The problem it solves.** "It went viral" (it spread quickly from person to person) describes what happened without explaining how. A network sketch lets you ask where the message started, which routes it had and where it could never go.

> [!question] Entry Prediction  
> Someone posts about a lost dog. Here is who follows whom:
>
> - **Sam** has 1 follower: a local community account called **TownPage**.
> - **TownPage** has 4 followers: Ana, Ben, Cal and Dee.
> - **Max** has 2 followers: Nia and Ola.
> - Dee has 1 follower, Eli. Eli has 2 followers, Fay and Gus.
>
> If everyone passes the post on, who can get it to the most people: Sam, TownPage or Max? Commit to an answer before opening the box.

> [!check]- Answer & Why  
> **Sam**, despite having only 1 follower. Sam's one follower is TownPage, so Sam's post can go everywhere TownPage's can, and it also reaches TownPage itself. Max has twice as many followers as Sam, but those two pass it no further.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete picture

Here is the same lost-dog network, plus one more person. **Lou** follows Ana, Ben and Cal but has no followers.

An arrow from A to B means **B sees what A shares**. The arrow points the way the message travels, which is the opposite of the way "following" is usually described.

```mermaid
flowchart LR
    Sam --> TownPage
    TownPage --> Ana
    TownPage --> Ben
    TownPage --> Cal
    TownPage --> Dee
    Ana --> Lou
    Ben --> Lou
    Cal --> Lou
    Dee --> Eli
    Eli --> Fay
    Eli --> Gus
    Max --> Nia
    Max --> Ola
```

Three words describe this picture:

- A **node** is one dot in the network: a person, account or outlet. Sam is a node, and so is TownPage.
- A **link** is one route a message can travel, drawn as an arrow. Sam → TownPage is a link.
- A **hub** is a node with many more outgoing links than is usual in that network. TownPage has 4, while most nodes here have 0, 1 or 2.

#### Step 2: Worked example (count from TownPage)

**Reach**, in this unit, means the number of *other* nodes a message **can** get to from a starting node, by following arrows forward.

| Step | What you do | Newly reached | Running total | Why |
| --- | --- | --- | --- | --- |
| 1 | Follow arrows out of TownPage | Ana, Ben, Cal, Dee | 4 | These see the post directly |
| 2 | Follow arrows out of those four | Lou, Eli | 6 | Lou has three routes in but is **one person**, so count Lou once |
| 3 | Follow arrows out of Lou and Eli | Fay, Gus | 8 | Lou has no outgoing arrow, so only Eli adds anyone |
| 4 | Follow arrows out of Fay and Gus | none | **8** | No new routes, so stop |

There are 13 nodes, so 12 besides the starter. TownPage's reach is 8 of 12, about 67%.

#### Step 3: Your turn (faded examples)

> [!question] Faded Example 1: one account stops sharing  
> Start at Sam. Now Dee decides not to pass the post on, so delete the link Dee → Eli. Fill in:  
> Step 1 reaches ___. Step 2 reaches ___. Step 3 reaches ___. Total reach = ___.

> [!check]- Answer & Why  
> Step 1: TownPage. Step 2: Ana, Ben, Cal, Dee. Step 3: Lou. **Total = 6**, down from 9.
>
> Dee has only one follower, yet the loss is 3 people (Eli, Fay, Gus). Dee's link was their **only** route, so everything beyond it disappeared.

> [!question] Faded Example 2: one new link  
> Put Dee's link back. Now Gus, who had no followers, gains one: Max. What is Sam's reach as a count and as a percent? By how many percentage points did it change?

> [!check]- Answer & Why  
> Sam now reaches the original 9 plus Max, Nia and Ola: **12 of 12, or 100%**. It was 9 of 12, or 75%, so the rise is **25 percentage points**.
>
> One link joined two groups that had no route between them. A link matters for what lies *beyond* it.

#### Step 4: The general rule

> **Reach depends on the whole route ahead of the starting node.** Follow the arrows forward, count each new node once, and stop when no new node appears.

| Starting node | Direct followers | Reach (of 12 others) |
| --- | --- | --- |
| Sam | 1 | 9 |
| TownPage | 4 | 8 |
| Dee | 1 | 3 |
| Max | 2 | 2 |
| Lou | 0 | 0 |

Sam, Dee, TownPage and the rest all have a share button. Their positions are very different.

### First-Principles Mechanism & Misconceptions

#### Why position matters

A message moves only when there is a route **and** someone uses it. Three things follow:

1. **More outgoing links mean more first-step chances.** This is what makes a hub powerful.
2. **Where those links lead matters.** A follower who passes things on is worth more to reach than one who never does.
3. **Every step is a choice.** A person or outlet shares when it has a reason to. For a hub, ask about its incentive: does sharing this help it earn money, keep its audience or look good?

#### Where the sketch stops being reliable

- **"Can reach" is a ceiling.** It assumes everyone passes the message on. Real spread is usually smaller. Industry reports often use "reach" to mean people who actually saw something, so check which is meant.
- **Your map may be missing links.** Group chats, TV coverage and talk over lunch all carry messages. Many apps also show posts to people who don't follow the sender.
- **Reaching is not persuading.** An arrow shows that a message can arrive. It does not show that the person reads it, believes it or acts on it. A message is not an injection that changes whoever it touches.

#### Misconception: "Every account has roughly the same power to spread a message"

> [!question] Predict  
> Sam, Max and Lou each post the same sentence once. Each tapped the same button. Should they expect roughly the same spread?

> [!check]- Answer & Why  
> **Refute:** No. Their ceilings are 9, 2 and 0.
>
> **Repair:** The button is equal, but the links are not. Ask, "Who can see this, and where can *they* send it?"

Real activity can be very uneven too. A study of US registered voters on Twitter around the 2016 presidential election found that 0.1% of the individuals studied accounted for nearly 80% of the sharing of fake news sources. This measures who did the sharing, not how far each share travelled. It still warns against picturing "social media users" as equal spreaders. [networkscienceinstitute](https://networkscienceinstitute.org/publications/fake-news-on-twitter-during-the-2016-u-s-presidential-election)

Avoid the opposite error as well: "only big accounts matter." Sam has one follower and a bigger reach than the hub.

### Contrasting Cases

#### Case A: Kony 2012, many connected supporters plus hubs

A network analysis of early Twitter activity found that groups of young supporters, which the charity had been building for years, were essential to the spread. Much of that early activity came from smaller cities such as Birmingham, Pittsburgh, Oklahoma City, and Noblesville. Supporters were also asked to message celebrities, and Oprah and Justin Bieber chose to amplify the cause, while Lady Gaga, Jay-Z and Stephen Colbert did not. [znetwork](https://znetwork.org/zmagazine/invisible-children-a-trojan-horse-for-the-religious-right-by-bill-berkowitz)[causeglobal.blogspot.com](https://causeglobal.blogspot.com/2012/03/invisible-networks.html)

**Network reading:** the links existed before the video did. Many small nodes pushed first, some of them toward hubs, and the hubs that answered opened large new routes. The analysis covers tweets, so it is not a map of every route the video took.

#### Case B: A busy but closed cluster (hypothetical)

Someone creates 20 fake accounts that follow only each other. All 20 repost a claim, so an observer sees lots of activity.

**Network reading:** each fake account can reach the other 19 fakes and **zero real people**. Activity is not reach. This changes if one real account with followers picks the claim up, so that is the link to look for.

#### Case C: A chain of small accounts (hypothetical)

One person has 3 followers, each of them has 3 new followers, and so on for four steps. The ceiling is 3 + 9 + 27 + 81 = **120**, with no hub at all.

If only one person at each step passes it on, the actual figure is 3 + 3 + 3 + 3 = **12**.

| Case | Where the routes come from | What to check |
| --- | --- | --- |
| A: Kony 2012 | Connected supporters, then hubs | Which hubs actually shared? |
| B: Fake cluster | Links that stay inside | Is there any link out to real people? |
| C: Small chain | Many ordinary links in a row | How many really pass it on? |

**Non-example.** A list of the ten most-followed accounts is **not** a network sketch. It has nodes and follower counts but no links showing who receives from whom, so you can't tell how much their audiences overlap or where a message goes next.

### Exit Check (Unassisted Production)

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Explain how to find a node's reach, and why a person with three routes in is counted once.

> [!check]- Answer & Why  
> Follow arrows forward from the starting node, list each **new** node step by step, and stop when no new ones appear. Leave out the starter. A person with three routes in is counted once because reach counts **who** can get the message, not how many times it could arrive.

> [!question] 2. Discrimination  
> In a network where a typical account has about 20 followers, account X follows 900 accounts and has 12 followers. Account Y follows 3 and has 700 followers. Which is the hub for spreading messages?

> [!check]- Answer & Why  
> **Y.** Its 700 followers are 700 outgoing routes. X's 900 follows are *incoming* routes: X receives a lot but can pass it directly to only 12.

> [!question] 3. New situation  
> A juice company can pay one of two people to post once.
>
> - Rio has 5,000 followers who rarely repost.
> - Kim has 40 followers. One of them is a local news account with 8,000 other followers.
>
> Compare their reach. What would you want to know before choosing, and what can neither number promise?

> [!check]- Answer & Why  
> If Rio's followers pass nothing on, Rio reaches about **5,000**. Kim's ceiling is 40 + 8,000 = **8,040**, assuming no overlap and counting only these steps. If the news account stays silent and the others do too, Kim reaches only **40**.
>
> So Kim has the higher ceiling but depends on one link. Ask how likely the news account is to share and what its incentive would be. Neither figure promises that anyone will believe the post or buy juice.

> [!question] 4. Link back to counts and base rates  
> A network has 1,000 hubs and 99,000 other accounts. Each posts once. Of 100 posts that spread widely, 50 came from hubs and 50 from others. A headline says, "Small accounts are just as likely as hubs to go viral." Is it right?

> [!check]- Answer & Why  
> **No.** The counts are equal but the group sizes are not.
>
> - Hubs: 50 of 1,000 = **50 per thousand**.
> - Others: 50 of 99,000 = **about 0.5 per thousand**.
>
> A hub's post was 99 times as likely to spread widely. Small accounts supplied half the successes because there are so many of them.

### Retention Anchors

**Primitives**

- **Node:** a person, account or outlet in the sketch.
- **Link:** a one-way route a message can travel.
- **Hub:** a node with unusually many outgoing links.
- **Reach:** how many other nodes can be reached by following links forward.

**Cause-and-effect links**

- More outgoing links → more first-step chances to spread.
- A link into a hub → a small account can gain a large reach.
- A broken only route → everyone beyond it is cut off.
- Someone declines to share → actual spread falls below the ceiling.

**Refuted ideas**

- ~~Every account has about the same power.~~ Position in the network differs.
- ~~Only big accounts matter.~~ A small account linked to a hub can outreach it.
- ~~Lots of activity means lots of reach.~~ A closed cluster can be busy and reach no outsiders.
- ~~Reach means persuasion.~~ Arriving is not believing or acting.
