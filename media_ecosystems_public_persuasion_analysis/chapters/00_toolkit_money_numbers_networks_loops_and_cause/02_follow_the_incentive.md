## Follow the Incentive

### Advance Organizer

The last unit asked **who is who**: the **outlet** makes the content, the **platform** carries it, the **audience** receives it, and the **funder** pays.

This unit asks: **what rewards each of them, and what happens when that reward changes?** This is the first "money" tool in your toolkit. It helps explain why a newsroom drifts toward flashier stories, why a business with grand promises closes, or why strangers abroad start writing about another country's election.

> [!question] Entry Prediction  
> *This example is invented.* The Riverside Lantern is a local news site. Its mission is "calm, careful reporting." It earns money from ads, and it earns more when more people visit.
>
> - A careful school-bus safety investigation takes a week and draws a modest number of visitors.
> - A quick "You won't BELIEVE this parking fight" post takes an hour and draws twice as many.
>
> The staff and the mission stay the same. **What will the site mostly publish a year from now, and does anyone have to decide to abandon the mission?** Write down your guess.

> [!check]- Answer & Why  
> The likely drift is toward more quick posts. Nobody has to vote to drop the mission. Each week an editor with bills to pay makes a small, reasonable choice: "one more quick post, and the investigation can wait."
>
> It is a tendency, not a certainty. Another source of money or a firm newsroom rule could hold it back.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: put numbers on the Lantern

Suppose each visit earns the site 2 cents in ad money.

|  | Careful investigation | Quick parking post |
| --- | --- | --- |
| Visits | 10,000 | 20,000 |
| Money coming in | $200 | $400 |
| Money going out (staff time and so on) | $500 | $50 |
| What is left | **$300 short** | **$350 ahead** |

Now we can name the parts.

- **Revenue** is money coming in. The investigation's revenue is 10,000 × 2 cents = $200.
- **Cost** is money going out to make and deliver something. The investigation costs $500.
- **Profit** is what remains after subtracting cost from revenue. When the result is below zero, we call it a **loss**.

$$
\text{Profit} = \text{Revenue} - \text{Cost}
$$

- An **incentive** is a reward or penalty that depends on what someone does, so it makes some choices more attractive than others. Here the incentive is that more visits bring more money.

#### Representational: the chain from reward to behavior

```mermaid
flowchart TD
    A["Reward rule: paid for each visit"] --> B["Quick posts earn more and cost less"]
    B --> C["Staff make more quick posts"]
    C --> D["Audience sees a different mix"]
    E["Mission: calm, careful reporting"] -. "pushes the other way" .-> C
```

The mission is still in the picture. It is one push, and the reward rule is another.

#### Abstract: the rule you can carry anywhere

> **When what rewards an actor changes, expect behavior to shift toward whatever is now rewarded more, as far as the actor can notice the change and is able to respond.**

An **actor** here means any person or organization that makes choices. Use five questions:

1. **Who** is choosing? (outlet, platform, audience or funder)
2. **What rewards them?** Money, attention, status or access can all count.
3. **What changed** in the reward?
4. **Which choice** now pays better, so what shift do you expect?
5. **What can't this tell you?** For example, what people intended or what readers came to believe.

---

### Worked Example: a media business collapses

**The case.** The Messenger was a US news site launched in May 2023.

**Step 1: Who is choosing?** The outlet's owners and managers. Funders came in two kinds: investors, who supplied about $50 million to start, and advertisers.

*Why start here:* different actors face different rewards, so "the media" is too blurry to analyze.

**Step 2: What rewards them?** The site was free to read, and its business depended mainly on money from advertisers. More visitors generally meant more ad money. [wikipedia](https://wikipedia.com/wiki/The_Messenger_(website))

*Why it matters:* this tells you which behavior would be tempting.

**Step 3: Do the arithmetic.** For 2023, the company reportedly lost $38 million while bringing in $3 million of revenue. [foxbusiness](https://www.foxbusiness.com/media/ambitious-news-startup-the-messenger-shuts-down-after-less-than-year)

Since loss = cost − revenue, cost = loss + revenue:

$$
\$38 \text{ million} + \$3 \text{ million} = \$41 \text{ million}
$$

[Inference] That is a cost of about $41 million, or roughly $14 going out for every $1 coming in.

*Why do this:* it shows how far the business was from paying for itself.

**Step 4: What behavior would you expect?** Pressure to draw more visitors cheaply, and to find more money or cut costs. Both showed up. Reporters and editors objected to a heavy reliance on clickbait (headlines built mainly to get clicks). By January 2024 the company was laying off staff and seeking more investment. [The Daily Beast](https://www.thedailybeast.com/jimmy-finkelsteins-the-messenger-is-shutting-down)[news.yahoo.com](https://ca.news.yahoo.com/messenger-demise-founder-doubled-down-023149276.html)

**Step 5: Outcome and limits.** It shut down about eight months after launch. The numbers show that revenue came nowhere near cost. They do not show that clickbait *caused* the closure, or that any story changed a reader's mind. [news.yahoo.com](https://ca.news.yahoo.com/news-startup-messenger-shutting-down-221742958.html)

---

### Faded Example: a platform changes the reward

Here the reward is not a direct payment. It is **being shown to more people**.

**Given, the actors and the old situation.** Publishers (outlets) relied on Facebook (a platform) to put their posts in front of readers. Facebook uses a **ranking system**, a set of computer rules that decides which posts appear higher in your feed.

**Given, the change.** In January 2018 Facebook announced a new ranking approach. The announced aim was more interaction with friends and family and less with businesses and media. The new rules gave more credit to posts that drew comments and emoji reactions. [cjr](https://www.cjr.org/the_media_today/journal-series-reveals-concerns-inaction-at-facebook.php)[congress](https://www.congress.gov/117/meeting/house/114268/documents/HHRG-117-IF16-20211201-SD012.pdf)

> [!question] Your turn: steps 4 and 5  
> You are a publisher whose income depends on Facebook visitors. **Which kinds of post now pay off better? What shift do you expect? What would this prediction *not* prove?**

> [!check]- Answer & Why  
> Posts that provoke people to comment and react now get shown more, and anger is one reliable way to provoke them. Expect some publishers to make more outrage-driven content.
>
> That matches reporting on internal documents: company researchers found that publishers and political groups were turning toward outrage and sensationalism because it performed well.  
> [congress](https://www.congress.gov/117/meeting/house/114268/documents/HHRG-117-IF16-20211201-SD012.pdf)  
> It does **not** prove that Facebook wanted anger, that every publisher changed, or that ranking is the only reason political camps grow hostile to each other. The company also disputed an outside study linking the change to political effects. [Engadget](https://www.engadget.com/facebook-meaningful-social-interactions-research-republicans-004620735.html)

Notice the chain: **the platform changed a rule, which changed what paid for outlets, which changed what audiences were offered.** The announced aim and the resulting behavior pointed in different directions.

---

### First-Principles Mechanism & Misconceptions

#### Why behavior shifts without a mastermind

Three ordinary processes are enough:

1. **Choosing.** People notice what works and do more of it.
2. **Copying.** Others see a rival succeed and imitate it.
3. **Surviving.** Those who can't cover their costs shrink or close. Those whose habits happen to pay remain.

The third is easy to miss. An entire industry's output can change even if **no single person changes their mind**, because the mix of who is still operating has changed.

#### When the prediction weakens

- The actor **doesn't notice** the reward or misreads it.
- The actor **can't respond**, for instance because it lacks the staff or skills.
- **Another reward or rule is stronger**, such as a funder who pays for careful work, a law, or professional pride.

So an incentive tells you which way the **pressure** points. It does not guarantee what one particular person will do.

#### Misconception 1: "Organizations follow their stated mission, whatever rewards them"

> [!question] Predict  
> A site promises objective, non-partisan news. Its money depends on ads. Is the promise enough to forecast what it will publish?

> [!check]- Answer & Why  
> **Refute:** No. The Messenger promised objective, non-partisan coverage, yet staff objected to its reliance on clickbait. A promise does not pay salaries.  
> [NBC News](https://www.nbcnews.com/news/us-news/startup-news-site-messenger-shutters-less-year-launch-rcna136643)  
> **Repair:** Read the mission *and* the reward. Where they agree, the mission is easy to keep. Where they clash, ask who or what is paying to protect it. This does not mean missions are fake. People can hold them sincerely and still be squeezed.

#### Misconception 2: "If the incentive explains it, someone must have plotted it"

> [!question] Predict  
> In 2016, the town of Veles, in Macedonia, was home to at least 100 sites about US politics, mostly pro-Trump, many publishing false stories. Does that pattern prove a single political plot? [wgbh](https://www.wgbh.org/news/2016-11-16/kids-in-macedonia-made-up-and-circulated-many-false-news-stories-in-the-us-election)

> [!check]- Answer & Why  
> **Refute:** No. A payment rule can draw many people to the same behavior. Each click earned a tiny bit of ad money. One teenager profiled by *Wired* made nearly $16,000 in about four months, where the average monthly pay was $371. Researchers who did fieldwork there concluded that money, more than politics, drove the business.  
> [kids in macedonia made up and circulated many false news stories in the us election +2](https://www.wgbh.org/news/2016-11-16/kids-in-macedonia-made-up-and-circulated-many-false-news-stories-in-the-us-election)  
> **Repair, in both directions:** An incentive does not prove a plot, and it does **not rule one out** either. A later investigation reported that local teenagers were not the whole story, and that strongly partisan American writers were involved. A claim of coordination needs its own evidence, such as instructions, shared accounts or payments between the people involved. [occrp](https://www.occrp.org/en/project/spooks-and-spin-information-war-in-the-balkans/the-secret-players-behind-macedonias-fake-news-sites)

#### What money can't tell you about persuasion

It is tempting to think a viral false story is injected straight into readers' heads, like a needle. But the ad payment arrives when someone **visits**, whether they believe the story, doubt it or laugh at it. **A paid click is not a changed mind.** Economists Allcott and Gentzkow judged it unlikely that fake news handed Trump the 2016 win. [proquest](https://www.proquest.com/docview/2475761564)

Two related shortcuts also fail:

- **"A fact-check will flip loyal supporters."** Studies such as Nyhan and colleagues (2020) found that corrections can improve what people know about a fact while leaving their support for a candidate largely unchanged.
- **"The ranking system alone drives political hostility."** In 2023, published experiments reported that replacing some users' ranked feeds with newest-first feeds for three months did not measurably change their hostility toward the other political side. That was a short test on individual users. It did not test how publishers adapt over time, so it does not show that ranking is harmless.

---

### Contrasting Cases

Hold the question steady: **did a reward change behavior?**

| Case | What is rewarded | Expected pull | Verdict |
| --- | --- | --- | --- |
| Lantern with ads | Each visit | Cheap posts that draw clicks | Incentive at work |
| Lantern with monthly members | Members choosing to keep paying | Work members value | Incentive at work, different pull |
| Hobby forum, no money | Likes and standing | Posts the group applauds | Incentive at work without money |
| Lantern's computers break for two days | Nothing changed | Fewer posts | **Non-example:** ability changed, reward did not |

> [!question] Faded calculation: the member version  
> The Lantern has 1,000 members paying $5 a month, and monthly costs of $4,500. Then 200 members cancel because they dislike a true but unwelcome story. What is the profit before and after, and what temptation follows?

> [!check]- Answer & Why  
> Before: 1,000 × $5 = $5,000 revenue, so profit is $5,000 − $4,500 = **$500**.
>
> After: 800 × $5 = $4,000, so profit is $4,000 − $4,500 = **−$500**, a loss.
>
> The temptation is to avoid stories members dislike. Member payments can reward careful work, but they can also reward telling people what they want to hear. No way of paying is automatically clean.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each box.

> [!question] 1. Recall the mechanism  
> How can the output of a whole group of news sites shift even if no one plans it?

> [!check]- Answer & Why  
> Once the reward changes, some actors **choose** what now pays, others **copy** them, and those who can't cover costs **shrink or close**. The remaining mix looks different without any central plan.

> [!question] 2. Discriminate  
> Which is the clearest case of a reward change shifting behavior?  
> (a) A storm knocks out a studio, so a show is cancelled.  
> (b) A video app starts paying only for videos longer than one minute, and creators stretch their clips.  
> (c) A site announces a new mission statement.

> [!check]- Answer & Why  
> **(b).** What gets paid changed, and behavior moved toward it. In (a) the ability to produce changed. In (c) only the stated aim changed, and we don't yet know whether any reward or behavior did.

> [!question] 3. Transfer to an unseen campaign  
> Suddenly hundreds of video creators post cheerful clips about the same foreign country. You learn that a funder there pays $300 for each upbeat clip, and making one costs a creator $100. A commenter says: "They're all in a secret plot, and viewers are being brainwashed." Analyze it.

> [!check]- Answer & Why  
> **Reward:** profit per clip is $300 − $100 = $200, paid for upbeat content. Expect many creators to make upbeat clips and to leave out complaints.
>
> **Plot?** The funder is deliberately buying a message, which matters and should be disclosed. The payment alone does not show that creators coordinate with each other or share the funder's aims. A claim of secret coordination needs evidence such as shared instructions or hidden payment arrangements.
>
> **Persuasion?** The payment shows why clips get *made*. It shows nothing about whether viewers changed their opinions.

> [!question] 4. Look back to Who's Who  
> In the Facebook case, name an outlet, the platform, the audience and a funder. Who changed whose reward?

> [!check]- Answer & Why  
> **Outlets:** news publishers. **Platform:** Facebook. **Audience:** people reading their feeds. **Funders:** advertisers, who pay Facebook and also pay publishers for ads on their own sites. Facebook, the **platform**, changed the ranking rule, which changed what was rewarded for **outlets**. The one who carries content can shape what gets made without writing any of it.

---

### Retention Anchors

**Primitives**

- **Incentive:** a reward or penalty tied to what an actor does.
- **Revenue:** money in. **Cost:** money out.
- **Profit** = revenue − cost. Below zero is a loss.

**Causal edges**

- Reward changes → some choices pay better → actors choose, copy or close → the mix of content shifts.
- Platform changes its ranking rule → outlets' reward changes → audiences are offered something different.

**Refuted misconceptions**

- A mission alone does not predict behavior. Check what rewards the actor.
- An incentive neither proves nor rules out a plot.
- A paid click is not proof of persuasion.

**Your five questions:** Who chooses? What rewards them? What changed? What shift follows? What can't this tell me?

**Next unit:** how to read the numbers behind claims like the ones you met here, so that a big figure doesn't impress you before you know what it is being compared with.
