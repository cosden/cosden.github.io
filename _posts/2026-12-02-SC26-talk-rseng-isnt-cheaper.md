---
layout: post
title: "Software Engineering Didn't Get Cheaper. The First Draft Did."
date: 2026-12-02
tags: [RSE]
---
 
In December 2021 I gave a keynote about research software engineers at a Department of Energy workshop on the Science of Scientific-Software Development and Use.
I ended it with four open questions.
Where do RSEs fit in an institution?
How do we pay for them?
How do people enter the field?
How do they advance and stay?
 
Five years later I went back to those questions for an invited talk at the [RSE-HPC-2026 workshop](https://us-rse.org/rse-hpc-2026/agenda/) at SC26.
At Princeton we had real answers to most of them.
[The group that started in 2016](https://doi.org/10.1109/MCSE.2023.3264113) with two RSEs is now 40 people working with more than 20 departments.
We found a home and [built a career ladder](https://doi.org/10.1016/j.future.2026.108574).
Funding is better than it was, and funding agencies (e.g. [NSF](https://www.nsf.gov/funding/opportunities/training-based-workforce-development-advanced/nsf23-520/solicitation) and [NIH](https://grants.nih.gov/grants/guide/rfa-files/RFA-OD-24-011.html)) now use the term RSE in their solicitations.
There are far [more doors into the field](https://doi.org/10.1109/MCSE.2023.3258630) than there used to be.
 
Heading into 2025, things were looking pretty good.
 
## And then 2025 happened
<!--more-->
In January, [Mark Zuckerberg](https://fortune.com/2025/01/24/mark-zuckerberg-ai-engineer-capex-spend) said AI would soon do the work of a mid-level engineer.
In February, [Andrej Karpathy](https://x.com/karpathy/status/1886192184808149383) gave us the phrase “vibe coding” for writing software without looking at the code.
By April, [Eric Schmidt](https://officechai.com/ai/vast-majority-of-programmers-will-be-replaced-with-ai-in-a-year-eric-schmidt/) was predicting that most programmers would be replaced within a year.
 
By summer the question had reached us at Princeton: so, do we still need RSEs?
 
There were essentially three conversations, with slight variations, that kept coming up that year.
PIs reported that grad students had done in a weekend what would have previously taken three months.
This meant that the bar for a working prototype had dropped to nearly zero.
Another conversation asked the difficult question, “Why should we pay for RSEs if the tools write the code?”
This had me worried that the perceived value of the group was in the lines of code produced.
And many RSEs were openly asking what this all meant for our collective future.
The people best placed to use the tools well were the ones, rightfully so, most unsettled by them.
 
The fourth thing was not a conversation.
It was a silence.
The informal conversations we usually had with PIs about ideas for small new projects went quiet.
PIs weren't pitching us on those projects, they weren't asking for help.
On the small stuff, they were not talking to us at all.
 
## What we did
 
To address this internally, we did three small, lightweight things:
 
- **Special sessions.**
  Whole-group meetings about AI and nothing else: stories, what worked, what did not.
  We gave explicit permission to say “this made me slower,” “this failed,” and “I don’t know.”
- **AI shop talk.**
  A standing five minutes in every group meeting.
  One tool, one trick, one small thing someone learned.
  Almost no preparation.
- **Ask.**
  We polled the group twice, in August 2025 and March 2026, and gave the results back to the group.
These worked for us because of how we are organized.
Forty people embedded across more than 20 departments rarely share a room and the RSE group is the one space everyone is in.
 
## The kitchen got busier
 
In 2019 I [wrote an analogy](https://urssi.us/blog/2019/04/16/why-research-software-engineers/) for what an RSE is.
Almost everyone learns some cooking.
There are books and tutorials to teach you.
A chef is someone who makes it their profession.
Swap cooking for programming and you have the software engineer.
 
AI has changed things.
The 2026 version is that everyone can cook now.
More people are cooking: prototypes appear overnight, and PIs arrive with code already in hand.
That means more dishes to check for correctness and reproducibility.
It also means more fires: code that runs, looks right, and is wrong, with nobody in the lab who understands it when it breaks.
 
The kitchen got busier, not emptier.
And someone still has to run it.
 
AI is useful (our [group blog](https://blog.rse.princeton.edu/) has examples of using it as part of the engineering process), but software engineering isn't just about producing code.
The judgment about what to build, how to scale it, and whether the answer is right lies with the RSEs.
 
That is the whole argument in one line.
Software engineering did not get cheaper.
The first draft did.
 
## Feedback from the HPC crowd
 
In the SC26 talk I compared what a researcher brought us in 2023 with what they bring now.
Then it was an idea and maybe a script.
Now it is a working prototype that nobody fully understands.
Several people told me afterward that this is not new.
It's been their daily work for years.
HPC codes were already bigger and older than any one person can hold in their head.
 
They are right, and we'd seen it too.
I should have addressed it because I think it makes the point stronger.
The problem did not change.
The owner of the problem changed, and so did how fast it shows up.
A legacy code took years, maybe decades, to outgrow its authors.
Now one student can produce a code nobody understands before dinner, and it may never have had an author who understood it.
PIs who never had a codebase now arrive with one.
 
The skills HPC RSEs built on large inherited legacy codes are (a) reading software you did not write, (b) working out what it actually does, and (c) determining whether it is correct.
Those skills are now needed everywhere, all the time.
 
## The questions come back
 
My four questions from 2021 have not gone away.
They have come back in a different form.
 
| 2021 | 2026 |
| --- | --- |
| Where do RSEs fit? | How does the role change with AI? |
| How do we pay for them? | How do we fund RSE time, tools, and training? |
| How do people enter? | How do new RSEs develop judgment? |
| How do they advance and stay? | What expertise do we value, recognize, and reward? |
 
I have to admit I do not have answers to the right-hand column yet.
And I don't think anyone does.
The third one is the one I keep coming back to.
Most of us built our judgment by struggle, failure, and perseverance.
If the first draft is now nearly free, and you don't learn by doing anymore, people entering the field will need another way to build this judgment.
 
A group of us tried to frame the larger picture earlier this year in a [post for the Research Software Alliance](https://www.researchsoft.org/blog/2026-05-28/): same value, changing practice.
What an RSE brings is research understanding, engineering expertise, and responsibility for the result.
The tools and the workflows are what is changing.
 
## Both times
 
In 2016 the hardware got ahead of the code, and RSEs closed the gap.
In 2025 the code got ahead of the understanding.
 
RSEs were the answer both times.
 
*Slides: [Zenodo, doi:10.5281/zenodo.24498190](https://doi.org/10.5281/zenodo.24498190).
Papers behind the first half of the talk: the [career ladder](https://doi.org/10.1016/j.future.2026.108574), [entry points and training gaps](https://doi.org/10.1109/MCSE.2023.3258630), and the [Princeton group model](https://doi.org/10.1109/MCSE.2023.3264113).*
 
*AI disclosure: Claude took my talk slides and created a first draft of the post.
I reviewed, edited, and refined.
The opinions, mistakes, and ideas (good and bad) are all mine.*
 
