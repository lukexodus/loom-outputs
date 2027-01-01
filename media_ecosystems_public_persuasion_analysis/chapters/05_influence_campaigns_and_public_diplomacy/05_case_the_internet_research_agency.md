## Case: The Internet Research Agency

### Advance Organizer

**Where you are.** You are in Chapter 5, on influence campaigns and public diplomacy. This unit asks how much a hidden campaign's big headline number really tells you.

**What you already have:**

- **Counts, shares and base rates (ch00.it03):** a count says how many, while a share says how many *out of what*.
- **The outcome ladder (ch02.it02):** exposure, factual belief, attitude and behavior are separate steps, and each needs its own evidence.
- **Source marks (ch05.it02):** a white source is open, a gray source is hidden, and a black source is false.

**The case.** The Internet Research Agency (IRA) was a Russian company in St. Petersburg that ran fake American accounts, often called a "troll farm". Facebook told Congress that about 126 million people may have been served content from an IRA-linked Page over two years. A **Page** is a public Facebook profile that people can follow. **News Feed** was Facebook's name for the scrolling stream of posts. [intelligence.house.gov](https://intelligence.house.gov/UploadedFiles/Prepared_testimony_of_Colin_Stretch_from_Facebook.pdf)

> [!question] Entry Prediction  
> Of everything shown in US News Feeds during that period, about how much came from the IRA?
>
> A. 1 item in 10  
> B. 1 item in 250  
> C. 1 item in 23,000
>
> Also commit to a yes or no: does "126 million" show that the campaign changed the 2016 election result?

> [!check]- Answer & Why  
> **C, and no.** Facebook put the IRA's share at about 0.004% of News Feed content, or roughly 1 in 23,000 items.  
> [intelligence.house.gov](https://intelligence.house.gov/UploadedFiles/Prepared_testimony_of_Colin_Stretch_from_Facebook.pdf)  
> The 126 million counts people who got *at least one* item. It does not say how much they got, whether they saw it, or whether it changed anything. A huge count of people and a tiny share of content can both be true.

### Concrete-to-Abstract Model

#### Concrete: two rallies in Houston

On May 21, 2016, two groups faced off outside the Islamic Center in Houston. One came through a Facebook Page called "Heart of Texas", the other through a Page called "United Muslims of America". The same operation in St. Petersburg ran both. [NPR](https://www.npr.org/transcripts/561427876)[politifact](https://politifact.com/?p=317980)

The people in the street were real. The "local groups" that invited them were not what they claimed to be.

**New term: astroturfing.** This means a hidden sponsor poses as ordinary, independent people so that an organized push looks like it grew on its own. The name comes from AstroTurf, a brand of fake grass: it imitates "grassroots" support.

To spot it, ask three questions:

1. Who *appears* to be speaking? (Texans, American Muslims)
2. Who is *actually* speaking? (a Russian company)
3. Does the disguise suggest independent citizens? (yes)

A labeled state broadcaster fails this test because it does not pose as your neighbors. The Houston Pages pass it, and they are also **black** sources.

#### The distribution path

The IRA bought attention cheaply and then used free sharing:

- It spent about $100,000 on more than 3,000 Facebook and Instagram ads, and half of the ads cost under $3 each. [intelligence.house.gov](https://intelligence.house.gov/UploadedFiles/Prepared_testimony_of_Colin_Stretch_from_Facebook.pdf)
- The ads promoted roughly 120 Pages, which posted more than 80,000 pieces of content. [intelligence.house.gov](https://intelligence.house.gov/UploadedFiles/Prepared_testimony_of_Colin_Stretch_from_Facebook.pdf)
- About 29 million people were served posts directly. Likes, shares and follows carried content onward to the larger total. [intelligence.house.gov](https://intelligence.house.gov/UploadedFiles/Prepared_testimony_of_Colin_Stretch_from_Facebook.pdf)

```mermaid
flowchart TD
  S["Hidden sponsor: IRA"] --> P["Fake American Pages<br/>(astroturfing)"]
  A["Cheap ads"] -->|"win followers"| P
  P --> D["29M served directly"]
  D -->|"likes, shares, follows"| T["About 126M served<br/>at least once"]
  T -.->|"seeing not shown"| E["Exposure"]
  E -.->|"needs evidence"| B["Factual belief"]
  B -.->|"needs evidence"| C["Attitude"]
  C -.->|"needs evidence"| V["Behavior, such as voting"]
```

Solid arrows are the delivery path. Dotted arrows are claims that the delivery numbers cannot support by themselves. "Served" means the platform put an item in a feed, and many people may never have seen it. [PBS](https://www.pbs.org/newshour/nation/ap-report-russia-posts-may-have-reached-126-million-facebook-users)

#### Two more tools

**New term: media diet share.** This is the part of everything a group was served that came from one source.

$$
\text{media diet share}=\frac{\text{items from the source}}{\text{all items served}}
$$

The top and bottom numbers must cover the same people, platform and time period.

**New term: concentrated exposure.** This means a small group receives a large part of all the exposures.

Picture 10 people and 100 posts. One person gets 91 posts and the other nine get 1 each. The average is 10, yet nine of the 10 people saw only 1.

**The invariant (the rule that holds across cases):** a headline reach figure is a starting point. Before judging impact, ask what share of the diet it was, who got most of it, and what changed on the outcome ladder.

### Worked → Faded Practice + Misconception Repair

#### Worked Example: diagnose "126 million"

**Step 1: Read what was counted.** These are people served at least one item between January 2015 and August 2017.

*Why:* a two-year window lets one-time contacts pile up. It also runs about nine months past Election Day. For the ads alone, 56% of impressions came after the election. [intelligence.house.gov](https://intelligence.house.gov/UploadedFiles/Prepared_testimony_of_Colin_Stretch_from_Facebook.pdf)

**Step 2: Find the media diet share.** The share was 1 in 23,000. The average US user was served roughly 220 News Feed items a day. [intelligence.house.gov](https://intelligence.house.gov/UploadedFiles/Prepared_testimony_of_Colin_Stretch_from_Facebook.pdf)

$$
23{,}000 \div 220 \approx 105 \text{ days}
$$

That is about one IRA item every three and a half months, or about 7 items in two years.

*Why:* this turns a tiny percentage into something you can picture. It is an illustration that assumes everyone got an equal dose, which is unlikely.

**Step 3: Ask who got it.** Facebook's total does not tell us. A study of about 1,500 Americans examined **Twitter** from April to October 2016. It found that 1% of users accounted for 70% of exposures to IRA posts. The top 10% accounted for 98%. [nature](https://www.nature.com/articles/s41467-022-35576-9)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" style="width:100%;max-width:640px" font-family="sans-serif" font-size="15">  
<title>Concentrated exposure on Twitter (svg_diagram)</title>  
<text x="20" y="45" fill="currentColor">People in the study (100%)</text>  
<polygon points="20,96 26,96 440,170 20,170" fill="`#c2410c`" opacity="0.25" />  
<polygon points="26,96 80,96 608,170 440,170" fill="`#a16207`" opacity="0.25" />  
<polygon points="80,96 620,96 620,170 608,170" fill="`#64748b`" opacity="0.25" />  
<rect x="20" y="60" width="6" height="36" fill="`#c2410c`" />  
<rect x="26" y="60" width="54" height="36" fill="`#a16207`" />  
<rect x="80" y="60" width="540" height="36" fill="`#64748b`" />  
<text x="350" y="83" fill="`#ffffff`" text-anchor="middle">other 90% of people</text>  
<rect x="20" y="170" width="420" height="36" fill="`#c2410c`" />  
<rect x="440" y="170" width="168" height="36" fill="`#a16207`" />  
<rect x="608" y="170" width="12" height="36" fill="`#64748b`" />  
<text x="230" y="193" fill="`#ffffff`" text-anchor="middle">70%</text>  
<text x="524" y="193" fill="`#ffffff`" text-anchor="middle">28%</text>  
<text x="20" y="226" fill="currentColor">IRA exposures (100%)</text>  
<rect x="20" y="242" width="12" height="12" fill="`#c2410c`" />  
<text x="38" y="253" fill="currentColor">Top 1% of people: 70% of exposures</text>  
<rect x="20" y="260" width="12" height="12" fill="`#a16207`" />  
<text x="38" y="271" fill="currentColor">Next 9%: 28%</text>  
<rect x="20" y="278" width="12" height="12" fill="`#64748b`" />  
<text x="38" y="289" fill="currentColor">Other 90%: 2%</text>  
</svg>

People who identified as strong Republicans saw about nine times as many IRA posts as Democrats or Independents. [nyu](https://www.nyu.edu/about/news-publications/news/2023/january/exposure-to-russian-twitter-campaigns-in-2016-presidential-race-.html)

*Why:* much of the campaign landed on people who already leaned strongly one way. Do not assume the exact Twitter split also applied to Facebook.

**Step 4: Compare with the rest of the diet.** In October 2016, study members were exposed to about 4 IRA posts a day on average, against 106 from national news media and 35 from US politicians. [nature](https://www.nature.com/articles/s41467-022-35576-9.pdf)

Among *those three sources only*, the IRA share was $4 \div 145$, or about 3 in 100. Its share of the whole feed would be smaller, because friends and other accounts are left out.

*Why:* changing the bottom number changes the share. This figure cannot be compared directly with Facebook's 1 in 23,000.

**Step 5: Check the higher rungs.** The researchers surveyed the same people more than once and linked the answers to their Twitter feeds. They found no evidence of a meaningful link between exposure and changes in attitudes, polarization or voting behavior. **Polarization** means how far apart the political sides are. [ideas.repec.org](https://ideas.repec.org/a/nat/natcom/v14y2023i1d10.1038_s41467-022-35576-9.html)

*Why this has limits:* exposure was not randomly assigned, so confounders remain possible. The study covers Twitter, not Facebook or Instagram. One of its lead authors also cautioned that the campaign could still have affected the election in other ways, or faith in American electoral integrity. [tcd](https://www.tcd.ie/news_events/articles/voting-behaviour-in-2016-us-presidential-election-not-affected-by-foreign-disinformation-campaigns-on-twitter/)

**Verdict:** the IRA ran a real astroturfing campaign with wide delivery. The evidence here does not show that it swung the election.

#### Faded Example (invented numbers)

A government's hired firm runs accounts posing as local nurses on a video app. Over 30 days:

- 2,000,000 users were served at least one of its clips.
- It delivered 6,000,000 clip servings to them.
- Those users were served 3,000,000,000 clips in total.
- The most-exposed 40,000 users received 4,000,000 of the campaign's servings.

> [!question] Complete the diagnosis
>
> 1. **Tactic (done for you):** astroturfing from a black source, because a hired firm poses as independent nurses.
> 2. **Diet share:** $6{,}000{,}000 \div \text{\_\_\_\_} = \text{\_\_\_\_}$
> 3. **Concentration:** what percent of *users* got what percent of *servings*?
> 4. **Highest outcome rung shown:** ____

> [!check]- Answer & Why  
> 2. $6{,}000{,}000 \div 3{,}000{,}000{,}000 = 0.002$, which is **0.2%**, or 2 in every 1,000 clips. The bottom number is all clips served to the same users in the same 30 days.  
> 3. $40{,}000 \div 2{,}000{,}000 = 2\%$ of users. They got $4{,}000{,}000 \div 6{,}000{,}000$, about **67%** of servings. That is 100 clips each, while everyone else got about 1. The overall average of 3 describes neither group.  
> 4. **Not even confirmed viewing.** Servings show delivery. You would need viewing data for exposure, then separate evidence for belief, attitude and behavior.

#### Misconception Repair: "Millions reached, so it swung the election"

| The leap | Why it breaks | What you would need |
| --- | --- | --- |
| Served means seen | A feed item can be scrolled past or never loaded | Viewing data |
| Many people means a large dose | One item counts a person once in the total | Diet share and spread across users |
| Seen means persuaded | Seeing a post does not automatically rewrite a mind | A fair comparison of attitudes |
| Persuaded means changed votes | Attitude and behavior are different rungs | Evidence on voting itself |

Avoid the opposite leap too. "No measurable link in one Twitter study" does not prove that the whole campaign did nothing.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain how a campaign can be served to 126 million people and still be a tiny part of what Americans saw.

> [!check]- Answer & Why  
> The 126 million counts anyone served *at least one* item over two years, so brief contacts add up across a very large user base. Each person was also served an enormous number of other items. The count measures how widely something spread, while the share measures how much of the diet it filled.

> [!question] 2. Apply it to a new case  
> A country openly runs a labeled TV channel praising a trade deal. It also secretly runs 400 accounts posing as farmers in a neighboring country who support the deal. A report says the accounts got "8 million views", and a national newscast then runs a story on "farmers backing the deal".
>
> Diagnose (a) the tactic, (b) what 8 million leaves out, and (c) how the newscast changes your analysis.

> [!check]- Answer & Why  
> **(a)** The labeled channel is a white source doing public diplomacy. The fake farmers are astroturfing from black sources. The same sponsor can do both.
>
> **(b)** Views are not people, because one person can view many times. You need the number of different viewers, the media diet share, whether a small group got most views, and whether the viewers already supported the deal. Views alone show no attitude change.
>
> **(c)** This is source agenda-building through story laundering: the fake accounts get a claim into a trusted outlet's limited news slots. That can raise the issue's salience among people who never saw the accounts. It still does not show that they changed their minds about the deal.

### Retention Anchors

**Core primitives**

- **Astroturfing:** a hidden sponsor posing as ordinary independent people.
- **Media diet share:** items from one source divided by all items, for the same people and period.
- **Concentrated exposure:** a few people receive much of the total.

**Causal edges**

- Cheap ads → followers → free posts and shares → wide delivery.
- Wide delivery → *possible* exposure. Each later rung needs its own evidence.
- Fake accounts → news pickup → issue salience, even among people who never saw the accounts.

**Boundary conditions**

- A small average share can hide a heavy dose for a few people.
- Results from one platform and period do not automatically carry to another.
- "Not measured" and "no effect" are different statements.

**Five questions for the next unit (Diagnose a State Campaign):** Who is really speaking? What was counted? What share of the diet was it? Who got it? Which rung has evidence?
