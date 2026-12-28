---
title: 'Getting People Started'
date: 2026-12-27T15:00:00.000Z
summary: 'Rolling AI out to a team is mostly about making space for people to talk, tinker and share, and about putting firm guardrails around non-technical builders.'
draft: false
tags:
- ai
- software-engineering
- software-factory
- leadership
---

> AI-assisted: The ideas and opinions here come from my own notes. Claude drafted the post from those notes and from the podcast transcript linked under Sources.

*Part 2 of 9 in [a series on starting an AI-assisted engineering team](/posts/software-factory-overview/), using Uber's software factory as the reference point.*

Rollout is super important, and also really, really difficult.

The surface-level version is a lunch and learn. Get everyone in a room and show them me typing some words into a prompt and seeing an output. But the return on having 30 people in a room together needs to be really high, and the frustrating thing is that it's a mixed bag. Some of them will say, "duh, I figured that out myself instantly." Others will say, "oh my goodness, I never thought about it that way. That changes how I'm going to do all my stuff."

So it's hard to get right, and there's still a lot of hidden value for the people who need that extra teaching and guidance.

Uber's answer is many channels at once. Uday Kiran Medisetty of Uber described a Slack channel, monthly showcases, newsletters, brown-bag sessions at each site, a hackathon and a yearly tech day. The reasoning is that people often need to hear success stories from engineers they trust before they change how they work. Here is how I'd get the same effect on a smaller team.

## Start with a regular technical review

We have a regular general technical review, a lunch-and-learn or water-cooler chat about tech. It isn't only AI. It might be database migration challenges, tests in CI failing a lot and someone's idea to improve that, or something open-ended. AI demos are just one of the things that typically come up.

It doesn't solve every problem with lunch and learns. The goal is to get people in the same room and much more comfortable talking about deeply technical things. This is a safe space to nerd out about something.

For AI, the difficult part is breaking down barriers and hesitation while also teaching, demonstrating and inviting. An engineer beginning their AI journey and one who's been at it for two years can both share something that caught their eye. Maybe the whole team has already noticed it, or maybe no one had thought about it.

It's about creating the space and giving it time, without forcing it. In my opinion, frequent, open-ended, safe spaces to talk technical give you the same opportunity for championing and teaching. There does need to be some structure and an overarching goal of learning, and as the team lead I've been pushing that along myself.

## Keep it small, then roll it up

The best meetup is as small and informal as it can be. You lose something for that, because no one person can be part of every conversation.

A company can make up for it with a more structured, wider meeting on a regular cadence, like a tech day or a small internal conference, that pulls from the smaller ones. Whoever is running the small meetings keeps note of what should be brought up. They can summarize a bunch of them, or ask the person who had something really interesting to share it more widely.

At whole-company scale you need to create the space and also influence the discussions in it. That could mean having someone visit the smaller groups, or borrowing the keynote and lightning talk model: here's the thing we want everyone to learn, and here are a bunch of smaller things people are talking about. That way there's something relevant for more people.

## Hackathons aren't just for big companies

About 200 teams formed for Uber's hackathon in December 2025, and Medisetty said an event like that changes how people approach their work afterward.

Smaller companies tend not to do them, for the same reason they wouldn't build internal tools: the ROI and the number of engineers make it not worth it. AI changed that script. It's a good reason to lean in regardless of company size. Even with 3 engineers, a small, informal tech review can turn into a company-wide technical all-hands.

## Give people time to tinker

Everyone now has access to AI, technical or not, so they can triage, spike and get a rough proof of concept down a lot sooner. Even if it's only tangentially related to the work, there will always be some learnings.

Pick a rhythm: every Friday, once a month, a cool-down week. Try something new, or see what happens when you have Claude build a little CLI for whatever you were doing. If the whole team knows the first Friday of the month is the day to tinker, my guess is 80% of people will do it and the other 20% will have too much work to do.

That feeds the technical discussions and the all-hands, and it can feed a yearly hack day too. Maybe someone says, "a couple of times this year I tried this thing but could never get it to work. What if we all work together on this?" One person who failed a couple of times can work with a team to get some success, and that might have a pretty huge impact on how the company operates.

## Easy setup, without writing a CLI

Uber has a wrapper that installs its coding tools with sensible defaults, shared skills and plugins. The question for everyone else is whether you want to boil your entire team setup down into one CLI.

Where that has merit is centralizing your team's process, and you can do that by writing things down. Maintain code owners. Keep good, narrowly scoped READMEs in each project.

Makefiles have been really valuable here. Instead of listing process steps in a README, write the Makefile and name each section to say what we do and why we do it. A make command can install plugins or do any other part of the setup.

Between a good knowledge graph of the system, good READMEs and well-built make commands, you give agents the exact blueprint they need. If you say, "hey agent, set me up in this repo," it should have everything it needs to make the right choices.

## Non-engineers as builders

Uber wants everyone to be a builder. It offers non-engineers a cloud environment that's ready in seconds, and an assistant in Slack and on the web for people who don't know Git.

That's a noble, future-looking goal. It's also one of the most dangerous things for a technical team, because of AI slop. There's an old line, "if I had more time, I would have written you a shorter letter." When someone with more expertise, time and stake hands work to another human, it's better thought through. AI makes it easy to produce a bunch of work and hand it off without any of that.

So turning non-technical people into builders needs very, very stiff guardrails. What comes out doesn't necessarily need to be high quality, but it does need to be predictable. I don't mean a file format. I mean the outcomes are gated: these are the kinds of things you can build. The company and the system maintainers have to work out what those are, regardless of size.

With technical teams you typically want to leave people unconstrained, because they often find really good things you want. For non-technical contributors with AI, the direct opposite is true. Go crazy, write down all your ideas, and get your AI to do a bunch of stuff, but we're only going to accept these kinds of things. If you can't get your idea into that shape and be happy with it, the technical team doesn't need to see it yet, and you need to bring it up in a different way.

## Sources

The Uber details come from Uday Kiran Medisetty of Uber, interviewed by Matt Merrill on Software Engineering Daily episode 1984, "Uber's Approach to Running a Software Factory" ([transcript](https://softwareengineeringdaily.com/wp-content/uploads/2026/11/SED1984-Uber-Software-Factory.txt)). They are paraphrased. Times mark where the speaking turn starts.

| Topic | Time |
| --- | --- |
| The setup wrapper | 0:26:14 |
| Non-engineers | 0:40:55, 0:42:43 |
| Rollout | 0:57:01, 0:57:47 |

Next: [Spending Wisely from Day One](/posts/software-factory-3-spending-wisely/)
